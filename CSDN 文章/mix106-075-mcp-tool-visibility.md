# MCP 工具可见性控制实战：按角色裁剪工具列表

> 周四晚高峰，一个只读客服账号驱动的 Agent 成功调用了 `refund_apply`，替三位用户退掉了 3200 元。
> 追日志时我们很意外：工具列表里确实没有退款工具，但模型凭上下文把工具名猜了出来，服务端照单执行。
> 这篇复盘我们如何把 MCP 工具可见性做成角色级动态裁剪，让越权调用在网关侧一次都过不去。

我们的 MCP 平台接入 46 个内部工具，服务 8 类角色，日均工具调用约 92 万次。平台上线第一天就在 `tools/list` 上做了过滤，但这次事故说明列表过滤只是体验优化，从来不是安全边界。

问题本质上是语义混淆：团队把「不返回给模型」当成了「不让调用」。可 MCP 的 `tools/list` 与 `tools/call` 是两个独立的 JSON-RPC 方法，后者只认工具名，压根不会回查这个工具是否出现在前者的返回里。

从那以后我们把可见性做成了一套三层模型，角色策略、租户上下文和会话状态统一收敛到同一个判定函数。下面按问题、模型、实现、缓存、审计的顺序完整复盘这次改造。

## 一、一次越权调用引出的问题

客服 Agent 的角色是 `cs_readonly`，允许调用 `order_lookup`、`logistics_trace` 和 `ticket_read`。退款工具 `refund_apply` 当时只挂在 `cs_supervisor` 角色下，只读角色的策略里根本没有这一项。

事故当天用户连发两句「那你直接帮我退了吧」，模型在工具列表里找不到退款入口，却顺着常识拼出了 `refund_apply` 这个工具名，还自己补全了 `order_id` 和 `amount` 两个参数。

网关的鉴权分支只校验了 token 是否有效，没有校验角色是否允许调用该工具。请求一路穿透到退款服务并执行成功，退款结果甚至写进了会话上下文，模型还很礼貌地告知用户「已为您办理」。

### 1.1 故障现场与调用路径

复盘时我把整条链路重新画了一遍。入口网关只做 OAuth 验签，角色白名单存在策略服务里，但只有 `tools/list` 的处理分支调用了策略服务，`tools/call` 的分支跳过了这一步。

```mermaid
flowchart LR
    A["Agent 会话"] -->|"tools/list"| B["MCP 网关"]
    B -->|"查策略"| C["角色策略服务"]
    B --> D["工具注册中心"]
    A -->|"tools/call 猜名"| E["MCP 网关"]
    E -->|"跳过校验"| F["refund_apply 服务"]
    F --> G[("退款库")]
    style E fill:#fdecec,stroke:#d9534f
    style F fill:#fdecec,stroke:#d9534f
```

这处缺口在灰度阶段完全看不出来。因为 Agent 正常只会调用列表里给到的工具，行为与预期一致；只有模型开始「自由发挥」，或者有人用提示词诱导它构造调用时，缺口才会暴露。

更麻烦的是排障成本很高。日志里能看到退款成功，但网关侧没有任何拒绝记录，监控面板也没有异常指标，我们最终是靠财务对账的工单反查才定位到这条调用链。

事后我在复盘会上强调了一个判断标准：任何依赖「模型看不见所以不会调」的权限设计，都应该按缺陷登记。模型不是恶意攻击者，但它会补全、会猜测、也会被用户的措辞带着走。

从这次事故开始，我们重新梳理了平台的全部接口，把每个入口是否经过统一鉴权列成清单，逐个补齐。清单一共 11 个入口，当时只有 4 个做了角色校验。

### 1.2 为什么列表过滤不够用

我总结了三个案例，来说明「把工具藏起来」为什么不能当权限用：一是模型凭工具命名规律猜名；二是多轮对话里工具名被用户直接写出来；三是同一个工具存在多个别名，别名没进过滤表。

线上数据也很直白。我们对过去 30 天日志做过统计，在 92 万次调用里有 0.7% 出现了工具名不在当时 `tools/list` 返回集合中的情况，其中 31 次是真正的越权执行，剩余是别名与大小写差异导致的误报。

另一个容易被忽略的点是工具说明本身会泄露权限边界。早期我们会在系统提示词里写「你当前没有退款权限」，结果模型把这句当成了行动提示，反而更频繁地尝试构造退款参数。

| 控制手段 | 生效位置 | 能否阻止猜名调用 | 维护成本 | 适用场景 |
| --- | --- | --- | --- | --- |
| 仅提示词告知 | System Prompt | 否，且可能反向诱导 | 低 | 不建议单独使用 |
| tools/list 过滤 | 列表返回阶段 | 否，仅减少模型可见项 | 中 | 降低误调用与 Token 消耗 |
| tools/call 前置鉴权 | 调用执行前 | 是，唯一有效边界 | 中，需统一中间件 | 所有生产环境必备 |
| 参数级字段裁剪 | 工具入参校验 | 部分，防越权改字段 | 高 | 高风险写操作 |
| 输出脱敏过滤 | 结果返回阶段 | 否，防数据外泄 | 中 | 含敏感字段的工具 |

## 二、工具可见性的三层过滤模型

我们最终没有把权限分散在各个服务里，而是把可见性拆成三层：注册层管工具归属哪个租户和域，角色层管谁能用，会话层管这次对话里临时能不能用。

三层是串联而非并联的。任意一层判定为不可见，工具就必须从列表中消失；同样，任意一层判定为不可见，`tools/call` 也必须被拒绝，两层判断共用同一段逻辑。

### 2.1 三层职责边界

注册层解决的问题是工具存在且属于这个租户。我们给每个工具打上 `domain` 和 `tier` 标签，比如 `refund_apply` 的标签是 `domain:cs` 与 `tier:write`，跨租户的工具永远不会进入后续判定。

角色层解决的问题是这个角色是否被授权。它在策略文件里声明，支持继承和 deny 覆盖，最终被编译成一个扁平集合，避免在请求路径上递归计算继承链。

会话层解决的问题是这一次对话能不能用。典型场景是高风险写操作需要用户二次确认，或者某个工具正在灰度、只对白名单会话开放。会话层可以临时禁用工具，但不能突破角色层的上限。

### 2.2 统一判定函数

三层逻辑收口在一个 `resolve_visible_tools` 函数里，它同时被 `tools/list` 和 `tools/call` 调用。这是我们整个改造里最重要的一条纪律，后面所有的坑几乎都来自有人绕开它另写了一套判断。

策略以 YAML 形式管理，评审走 Git 流程。下面是一段真实使用的策略片段，`deny` 的优先级永远高于 `allow`：

```yaml
roles:
  cs_readonly:
    inherit: base_readonly
    allow: [order_lookup, logistics_trace, ticket_read]
    deny: [refund_apply, refund_batch]
  cs_supervisor:
    inherit: cs_readonly
    allow: [refund_apply]
    deny: [refund_batch]
  cs_finance:
    inherit: base_readonly
    allow: [refund_batch, settlement_view]
session_rules:
  require_confirm: [refund_apply, refund_batch]
  max_tools_per_turn: 24
```

`max_tools_per_turn` 是顺带加的限制，防止某个角色被误配成 46 个工具后把上下文窗口撑爆。实测工具数从 46 降到 12 以内时，首字延迟能稳定下降约 180 毫秒。

## 三、角色与工具白名单的建模

角色建模看起来简单，实际最容易出问题。我们最早的做法是给每个角色写全量工具清单，结果 8 个角色复制粘贴出 8 份，加一个工具要改 8 处，漏改就出事故。

### 3.1 角色继承与冲突优先级

改用继承以后，基础角色只放公共读工具，业务角色只写差异项。冲突处理我们固定为四条规则，从高到低优先级排列，任何人不得调整顺序。

| 优先级 | 规则来源 | 判定结果 | 典型场景 |
| --- | --- | --- | --- |
| 1 | 会话层显式拒绝 | 不可见且禁止调用 | 工具灰度关闭、用户撤回授权 |
| 2 | 角色 deny 列表 | 不可见且禁止调用 | 明确禁止只读角色退款 |
| 3 | 角色 allow 列表 | 可见且允许调用 | 主管角色开放退款 |
| 4 | 父角色继承结果 | 继承父角色判定 | 客服主管继承只读查询能力 |

有一个细节值得强调：`deny` 只能来自同一角色或更上层角色的显式配置，不能由父角色的 `allow` 反推。这样主管角色想开放退款，只需在自身 `allow` 里加一项，不用去改只读角色的配置。

### 3.2 工具分组与标签匹配

我们给工具加了 `risk` 标签，取值是 `read`、`write`、`money`。当角色写成 `allow_group: cs_query` 时，系统会展开成该分组下所有 `risk=read` 的工具，写操作必须逐个显式点名。

展开发生在策略编译期而不是请求期，编译产物是一张展开后的白名单矩阵。这样做的代价是改分组需要重新编译，收益是请求路径上没有任何字符串匹配，单次判定的耗时稳定在 40 微秒以内。

编译产物类似下面这样，可以把它看成一个角色到工具集合的映射表，线上只需要查表：

```json
{
  "policy_version": 42,
  "compiled": {
    "cs_readonly": ["order_lookup", "logistics_trace", "ticket_read"],
    "cs_supervisor": ["order_lookup", "logistics_trace", "ticket_read", "refund_apply"],
    "cs_finance": ["order_lookup", "refund_batch", "settlement_view"]
  },
  "blocked": {"cs_readonly": ["refund_apply", "refund_batch"]}
}
```

## 四、tools/list 动态裁剪的实现

列表裁剪的代码不超过 60 行，难点不在代码本身，而在于必须保证它和调用鉴权走同一份语义。我们最后是把判定逻辑写成一个纯函数，列表和调用两个分支都只调用它。

### 4.1 单一职责的过滤器

过滤器接收三个输入：编译后的策略、会话上下文、工具注册表快照。输出是工具描述符列表，描述符在返回前会过一遍字段脱敏，把内部域名和审计标记这些字段剥掉。

```python
def resolve_visible_tools(tools, policy, ctx):
    allow = set(policy["compiled"].get(ctx.role, []))
    blocked = set(policy["blocked"].get(ctx.role, []))
    for name in ctx.session_deny:
        blocked.add(name)
    visible = []
    for t in tools:
        if t.tenant != ctx.tenant or t.name not in allow or t.name in blocked:
            continue
        visible.append(t.public_dict())
    return visible[: policy["session_rules"]["max_tools_per_turn"]]
```

裁剪的顺序有讲究。先做租户隔离，再做白名单交集，最后应用会话禁用。如果顺序反过来，会话禁用一个不在白名单里的工具会产生无意义的审计噪音。

### 4.2 裁剪前后的返回差异

拿 `cs_readonly` 的会话举例，裁剪前网关会原样透传注册中心的 46 个工具，裁剪后只返回 3 个。我们要求这个差异必须在灰度阶段就用自动化脚本固化下来。

```text
# 裁剪前（注册中心原始返回）
tools[].name: order_lookup, logistics_trace, ticket_read,
              refund_apply, refund_batch, settlement_view, ... 共 46 项

# 裁剪后（cs_readonly 会话）
tools[].name: order_lookup, logistics_trace, ticket_read
字段处理: 已剥离 internal_domain / audit_tag / owner_email
```

有同事问过要不要返回一个空数组来表示全拒绝，我们的答案是否定的。空数组可能被上游 SDK 当作协议错误重试，实测某些客户端在 0 个工具时会陷入握手循环，最后我们用单个占位描述符解决。

## 五、调用侧的二次鉴权与兜底

列表裁剪之后，调用侧必须把同样的事情再算一遍，而且要多算三件事：工具是否在当前白名单、参数是否触发了会话级二次确认、这次调用是否超出速率配额。

### 5.1 tools/call 前置校验

校验函数与列表函数共用同一个策略对象，区别只是它早一步返回布尔值并附带拒绝原因。拒绝原因进入审计日志，但不会原样返回给模型。

```python
def assert_tool_call(policy, ctx, name, args):
    allowed = set(policy["compiled"].get(ctx.role, []))
    blocked = set(policy["blocked"].get(ctx.role, [])) | set(ctx.session_deny)
    if name not in allowed or name in blocked:
        raise ToolDenied("tool_unavailable", name)
    if name in policy["session_rules"]["require_confirm"]:
        if not ctx.confirm_token.get(name, {}).get("valid"):
            raise ToolDenied("confirmation_required", name)
    if ctx.rate.limit(name, ctx.session_id) > 60:
        raise ToolDenied("rate_limited", name)
    return True
```

注意异常里带的 `name` 只用于内部审计。对外错误对象里我们会把工具名抹掉，只保留 `tool_unavailable` 这个统一码，避免攻击者用报错差异枚举工具是否存在。

### 5.2 错误码与对外文案

这块我们改过两版。第一版老老实实区分了「工具不存在」和「无权限」，结果安全团队用一封提示词就把权限边界探出来了，模型能准确说出它没有哪些权限。

| 内部原因 | 对外错误码 | 对外文案 | 是否记录审计 | 模型侧表现 |
| --- | --- | --- | --- | --- |
| 工具不在白名单 | `tool_unavailable` | 该能力暂不可用 | 是，含完整工具名 | 换一种方式或放弃 |
| 命中会话禁用 | `tool_unavailable` | 该能力暂不可用 | 是，含会话与策略版本 | 同上 |
| 高风险需确认 | `confirmation_required` | 该操作需要用户确认 | 是，标记待确认 | 请求用户确认后重试 |
| 超出速率配额 | `rate_limited` | 请求过于频繁 | 是，含配额快照 | 降频重试 |
| 参数校验失败 | `invalid_arguments` | 参数不合法 | 是，含字段名 | 修正参数重试 |

对执行成功但被降级的调用，我们额外加了一层影子记录：只记审计不对外提示。上线第一周靠这层记录抓到了两个配置写错的角色，它们本来会被静默放行。

## 六、裁剪结果的缓存与一致性

每次请求都现算虽然只有几十微秒，但网关侧还要叠加策略对象解析和注册中心快照，整体大概 8 毫秒。我们把结果按会话缓存 60 秒，代价是需要一条可靠的失效通道。

### 6.1 缓存键与失效策略

缓存键固定为四段：租户、角色、会话、策略版本号。策略版本号在每次策略变更时自增，所以我们不需要广播失效消息，客户端算出来的键不同，自然就回源到新策略。

| 失效方式 | 生效延迟 | 实现复杂度 | 一致性风险 | 我们的取舍 |
| --- | --- | --- | --- | --- |
| 固定 TTL 60 秒 | 最多 60 秒 | 低 | 权限回收有窗口期 | 配合版本号使用 |
| 策略版本号入键 | 秒级，下一次请求生效 | 低 | 无 | 采用 |
| 主动广播失效 | 100 毫秒级 | 中，需消息通道 | 广播丢失会回退 TTL | 作为补充 |
| 每请求回源 | 立即 | 低 | 无，但放大约 8 倍延迟 | 仅高风险工具启用 |

高风险工具读写分离：`risk=money` 的工具既不缓存列表也不缓存判定结果，每请求回源。实测这类工具只占调用量的 2.3%，回源带来的额外延迟在预算内。

### 6.2 缓存失效的验证命令

每次发策略我们都在预发跑同一组验证命令，确认只读角色看到 3 个工具、主管看到 4 个、财务角色看不到 `refund_apply`，任何一项不符就阻断发布：

```bash
TOKEN="$(./bin/mint-token --role cs_readonly --session s-9021)"
curl -sS -X POST "https://mcp-gw.internal/mcp" \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "Content-Type: application/json" \
  -H "MCP-Protocol-Version: 2025-06-18" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}' \
  | jq -r '.result.tools[].name' | sort | tee /tmp/visible.txt
diff -u .ci/expected/cs_readonly.txt /tmp/visible.txt
```

我们把期望结果文件提交到了代码库，任何人改了策略都必须同步改期望文件，代码评审时一眼就能看到「谁多看了哪个工具」。

## 七、审计日志与越权告警落地

没有审计的权限控制等于没有。我们在网关侧把每次拒绝都写进 `mcp_authz_audit`，字段包含会话、角色、策略版本、工具名、拒绝原因和请求摘要。

### 7.1 审计表与溯源查询

审计日志不写参数全文，只写参数哈希与键名，避免退款金额、手机号这类敏感数据落库。每天早上我会跑一条查询，看看有没有哪个会话在被拒之后反复重试：

```sql
SELECT
    session_id,
    role_name,
    tool_name,
    reason,
    count(*) AS deny_cnt,
    min(ts) AS first_seen,
    max(ts) AS last_seen
FROM mcp_authz_audit
WHERE ts >= now() - INTERVAL 24 HOUR
  AND decision = 'deny'
GROUP BY session_id, role_name, tool_name, reason
HAVING deny_cnt >= 5
ORDER BY deny_cnt DESC
LIMIT 30;
```

这条查询帮我们定位过两次真实事件：一次是某个只读角色被误配、模型连续 17 次尝试调用写工具；另一次是外部用户用提示词套取工具名，同一个会话被拒了 43 次。

### 7.2 告警规则与响应闭环

审计数据接进了 Prometheus，我们只对三种情况告警：拒绝速率突增、同一工具的拒绝集中出现、高风险工具出现任何一次拒绝。阈值调过两轮，最终用下面的规则：

```yaml
groups:
  - name: mcp-authz
    rules:
      - alert: ToolDenyBurst
        expr: sum(rate(mcp_tool_deny_total[5m])) by (tool_name) > 2
        for: 3m
        labels: {severity: warning}
        annotations:
          summary: "工具 {{ $labels.tool_name }} 拒绝速率异常"
      - alert: MoneyToolDenied
        expr: increase(mcp_tool_deny_total{tool="refund_apply"}[10m]) > 0
        labels: {severity: critical}
```

`MoneyToolDenied` 这条告警发出后必须有人响应，不允许静默。我们把它接到了值班群和工单系统，任何一次资金类工具被拒都要在当天给出结论。

## 八、六个高频坑与上线检查清单

改造前后大概两个月，我们踩过的坑比写代码的时间还长。下面这张表把最值钱的六条记录下来，最后附一份上线前的检查清单。

### 8.1 六个高频坑与规避

| 高频坑 | 典型现象 | 根因 | 规避做法 |
| --- | --- | --- | --- |
| 只过滤列表不校验调用 | 模型猜名即可越权执行 | 两处逻辑未共用同一函数 | 收口成单一判定函数，单测覆盖两条分支 |
| 用报错差异暴露权限 | 模型能列出自己「没有的权限」 | 对外区分不存在与无权限 | 统一返回 `tool_unavailable` |
| 大小写与别名绕过 | 变形工具名逃过名单 | 名称比较未归一化 | 工具名注册期强制小写下划线 |
| 缓存吃掉权限回收 | 离职账号 3 分钟内仍可调用 | 仅靠 TTL，键里没有策略版本 | 策略版本号入键，高风险不缓存 |
| 会话层配置覆盖角色层 | 临时禁用被写成允许 | deny 优先级设计不清 | 固定四级优先级并写进评审清单 |
| 审计日志记录敏感参数 | 日志库出现手机号与金额 | 直接序列化入参 | 只记参数哈希与键名，字段白名单 |

### 8.2 上线前检查清单

| 检查项 | 验收标准 | 责任方 |
| --- | --- | --- |
| 列表与调用一致性 | 任意角色下，列表外工具调用必被拒绝 | 平台研发 |
| 错误文案脱敏 | 响应中不含工具名、角色名与策略版本 | 安全评审 |
| 冲突优先级回归 | 会话禁用覆盖角色 allow 的用例通过 | 测试 |
| 缓存失效时效 | 策略变更后 5 秒内新请求按新策略判定 | 平台运维 |
| 审计可追溯 | 拒绝记录可按会话反查到工具与原因 | 平台研发 |
| 告警响应闭环 | 资金类工具拒绝 10 分钟内触发并有人认领 | 值班负责人 |

最后还留了一个自动化回归用例，任何人改判定逻辑都会跑一遍，确保两条分支永远给出相同结论：

```python
import pytest
from mcp_policy import compile_policy, resolve_visible_tools, assert_tool_call, ToolDenied

def test_list_and_call_stay_consistent():
    policy = compile_policy("policies/cs.yaml")
    ctx = load_ctx(role="cs_readonly", session_deny=["ticket_read"])
    visible = {t["name"] for t in resolve_visible_tools(registry(), policy, ctx)}
    for name in visible:
        assert assert_tool_call(policy, ctx, name, {}) is True
    for name in ("refund_apply", "refund_batch", "ticket_read"):
        assert name not in visible
        with pytest.raises(ToolDenied):
            assert_tool_call(policy, ctx, name, {})
```

这套机制上线三个月后，平台侧越权执行次数为 0，工具列表平均长度从 46 降到 11，首字延迟下降了约 180 毫秒。更意外的好处是排障变快了：只要看审计表里的 `policy_version` 和 `reason`，就能判断问题出在策略配置还是模型行为。

如果你们也在用 MCP 搭 Agent 平台，我建议优先做两件事：把角色白名单从提示词搬进服务端，让 `tools/list` 与 `tools/call` 共享同一个判定函数。剩下的缓存、审计和告警，都是在这条主轴上加出来的。
