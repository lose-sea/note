# MCP 错误语义设计实战：可重试错误与引导模型自修复的报错

> 凌晨两点，订单摘要 Agent 连续重试了 14 次同一个 MCP 工具，却只收到一句“Tool failed”。
> 模型分不清报错是参数缺失、权限不足还是下游超时，只能盲目改写参数，最终把配额烧空。
> 这篇文章复盘我们如何重构 MCP 错误语义，把可重试分类、退避策略和模型可读的修复指引写进报错体。

## 一、故障复盘：含糊报错如何拖垮链路

去年我们在生产环境接入了一套 MCP 工具网关，统一对接订单、库存和开票三个内部系统，日均调用量大约 18 万次。上线第一周，工具层失败率只有 2.7%，但对话任务的最终完成率却掉了 11%，单日账单也涨了 2200 多美元。

### 1.1 第一次线上雪崩复盘

拉取全链路日志后我们发现了根因：网关把所有异常都折叠成了标准 JSON-RPC 内部错误，错误码固定是 `-32603`，描述只有一句 `Tool execution failed`。模型看不到具体是哪个字段校验失败，也看不出下游是限流还是连接池耗尽。

更糟的是，Agent 框架默认对任何工具错误做 3 次自动重试。遇到库存服务限流时，硬重试把 QPS 从 40 顶到了 190，直接触发下游熔断。遇到缺参或枚举写错时，模型又反复编造新的 SKU 编码硬试，单次失败任务平均多消耗 6.8 万输入 token。

当晚复盘时，我们回放了前 200 条失败会话，发现有 73% 的失败根本不需要重跑下游，只要明确告诉模型“哪个参数错了、合法值是什么”，就能在下一轮正确完成。剩下的 27% 里，又有大半是瞬态超时被错误地当成了永久故障放弃。

### 1.2 语义边界的取舍标准

复盘会上我们立下一条硬规矩：报错不是给程序员看堆栈的，而是给调用方和模型看决策依据的。一条合格的 MCP 错误必须同时回答三个问题：谁的问题、能不能重试、下一步改什么。

为了避免把内部堆栈暴露给外部客户端，我们同时划了明确的信息边界。错误体只暴露稳定错误码、简短人类可读说明、字段级定位以及安全范围内的修复建议；数据库连接串、文件路径和 SQL 片段一律留在服务端日志中。

从工程演进来看，这套约定最大的收益是把“故障处理逻辑”从散落在各个 Agent 的提示词里，收敛成了服务端统一契约。新接一个 MCP 工具时，只要照着契约返回错误，客户端无需改一行代码就能正确分流。

落地初期还有一个常见误区：把错误说明写得太技术化，例如直接暴露 Pydantic 校验堆栈或者数据库字段名。模型读完整段英文堆栈后，常常把无关字段一并改写，反而引入新的错误。我们要求面向模型的 `repair_hint` 使用一句不超过 60 字的中文祈使句，只聚焦当前最优先修改的动作。

此外，对外暴露的错误字段名必须映射成 Tool Schema 中真实存在的入参键。早期有同事直接把数据库列名 `warehouse_code` 写进报错，而模型看到的工具参数名其实是 `warehouse_id`，结果模型照着报错硬加字段仍然被拒，白白多耗了一轮重试额度。

## 二、错误码分层与结构化载荷设计

MCP 底层基于 JSON-RPC 2.0，协议层只定义了非常粗粒度的几个标准错误码，比如 `-32700` 解析错误、`-32601` 方法不存在、`-32602` 参数非法。工具业务执行阶段的失败，几乎都落在 `-32000` 至 `-32099` 的服务自定义区间里。

### 2.1 错误对象统一结构

我们在网关层强制约束所有工具返回的 `error` 对象携带 `data` 字段，其中固定包含 `category`、`retryable`、`field_errors` 和 `repair_hint` 四个键。调用端不再解析自由文本，而是直接读取这些结构化字段来分流决策。

同时，我们在 `data.meta` 里补上工具名、追踪号与错误产生阶段（校验期、鉴权期、执行期）。这样无论后续接入的是自研 Agent 还是第三方工作流编排器，都能拿到一致的可观测维度，不必靠正则去猜报错文案。

```mermaid
flowchart TD
    A["MCP 工具调用请求"] --> B{"参数校验"}
    B -- 失败 --> C["ERR_INVALID_ARGUMENTS<br/>retryable=false"]
    B -- 通过 --> D{"鉴权与配额"}
    D -- 拒绝 --> E["ERR_PERMISSION_DENIED<br/>retryable=false"]
    D -- 通过 --> F{"执行上游依赖"}
    F -- 超时或限流 --> G["ERR_UPSTREAM_UNAVAILABLE<br/>retryable=true"]
    F -- 成功 --> H["返回正常结果"]
    C --> I["回灌字段建议，引导模型修正"]
    E --> J["终止链路，转人工或降级"]
    G --> K{"重试次数小于上限?"}
    K -- 是 --> L["按退避策略重试"]
    L --> A
    K -- 否 --> M["熔断并返回终态错误"]
```

### 2.2 错误码字典与映射

我们把所有业务错误收敛成 8 个稳定错误码，每个错误码绑定唯一的 `retryable` 布尔值和默认退避秒数。新增上游依赖时只允许复用现有错误码，不再随意造新字符串，保证客户端策略不会因为文案微调而误判。

| 错误码 | JSON-RPC 区间 | 是否可重试 | 默认退避 | 典型触发场景 | 模型动作建议 |
| --- | --- | --- | --- | --- | --- |
| `ERR_INVALID_ARGUMENTS` | `-32001` | 否 | 0s | 参数类型错误、枚举越界 | 按 `field_errors` 定点修正 |
| `ERR_RESOURCE_NOT_FOUND` | `-32002` | 否 | 0s | 订单号或 SKU 不存在 | 先调用检索工具确认再试 |
| `ERR_PERMISSION_DENIED` | `-32003` | 否 | 0s | 租户无权访问该字段 | 停止重试并请求授权 |
| `ERR_STATE_CONFLICT` | `-32004` | 否 | 0s | 幂等冲突或状态机冲突 | 刷新状态后重算动作 |
| `ERR_RATE_LIMITED` | `-32005` | 是 | 1.5s 起 | 上游限流、并发配额打满 | 遵守 `retry_after_ms` |
| `ERR_UPSTREAM_TIMEOUT` | `-32006` | 是 | 2.0s 起 | 下游连接或读超时 | 指数退避并携带幂等键 |
| `ERR_UPSTREAM_UNAVAILABLE` | `-32007` | 是 | 3.0s 起 | 依赖服务短暂 5xx | 最多 3 次后降级 |
| `ERR_INTERNAL_INVARIANT` | `-32099` | 否 | 0s | 服务端代码缺陷 | 保留追踪号转人工排查 |

下面是一个符合规范的 JSON-RPC 错误响应样例。`meta.trace_id` 便于串起网关和下游日志，`field_errors` 精确指出 `filters.created_after` 格式不对，而 `suggested_value` 直接给出了合法格式。

```json
{
  "jsonrpc": "2.0",
  "id": "req_8f31c9a2",
  "error": {
    "code": -32001,
    "message": "Invalid tool arguments",
    "data": {
      "category": "ERR_INVALID_ARGUMENTS",
      "retryable": false,
      "field_errors": [{
        "path": "filters.created_after",
        "rule": "iso8601_utc",
        "received": "2026-12-01",
        "suggested_value": "2026-12-01T00:00:00Z"
      }],
      "repair_hint": "请仅修正 filters.created_after 后重试，保留其余参数不变。",
      "meta": {"tool": "crm.search_orders", "trace_id": "tr_9c41d80e"}
    }
  }
}
```

## 三、可重试错误与退避策略边界

很多团队把“能否重试”交给调用端拍脑袋，结果就是不可重试的参数错误被盲目重试，而可恢复的网络抖动却直接放弃。要根治这个问题，服务端必须在报错里给出权威立场，客户端只负责执行。

### 3.1 瞬态与永久错误判定

判定一条错误是否可重试，不能靠猜文案，而要看故障是否具备瞬态性，以及操作是否幂等。参数错误、权限不足和资源不存在属于确定性失败，同一输入重复一百次结果都一样，必须立刻停止并交还模型修正。

超时、限流和 502/503 属于瞬态失败，但前提是工具支持幂等。对于扣款、建单这类写操作，如果缺少幂等键就允许重试，很容易造成重复下单。我们的做法是写工具强制要求 `idempotency_key`，没有幂等键的超时错误标记为不可自动重试。

还有一个容易忽略的边界是“半成功错误”。比如批量导入 50 条记录时前 30 条已落库、后 20 条因校验失败中止，此时绝不能简单返回一个泛化的 5xx 让客户端整批重放，而要明确给出已成功条数与失败索引，提示客户端只补提交缺失项。

| 错误类型 | 故障性质 | 幂等要求 | 最大重试次数 | 退避与抖动策略 | 终止条件 |
| --- | --- | --- | --- | --- | --- |
| 参数校验失败 | 确定性 | 无需 | 0 | 不重试 | 交给模型修改参数 |
| 上游限流 429 | 瞬态 | 读操作或带幂等键 | 4 | 优先读 `retry_after_ms`，加 20% 抖动 | 超过总等待 15s |
| 网络超时 | 瞬态 | 带幂等键 | 3 | 1s、2s、4s 指数退避 | 连续 3 次超时 |
| 下游 503 不可用 | 瞬态 | 带幂等键 | 3 | 2s、5s、10s 线性加指数 | 熔断器打开即停 |
| 状态机冲突 | 业务态 | 不适用 | 0 | 不重试 | 要求先查最新状态 |
| 服务端内部不变量 | 缺陷 | 不适用 | 0 | 不重试 | 告警值班介入 |

### 3.2 幂等门控与退避上限

我们在工具网关侧统一注入重试中间件，默认开启 `max_attempts=3`，并且把总退避窗口锁死在 12 秒以内，防止单个慢请求拖垮整个对话轮次。同时每次重试都附带 20% 到 30% 的随机抖动，避免上百个并发会话在同一毫秒冲击恢复中的下游。

当调用端收到服务端返回的 `retry_after_ms` 时，必须优先遵守它，而不是套用本地固定的指数退避。否则下游刚发出“30 秒后再来”的信号，客户端却在 1 秒后再次重试，限流桶永远无法回血。熔断器打开后，后续请求应直接返回 `ERR_UPSTREAM_UNAVAILABLE` 并携带 `circuit_open_until_ms` 提示。

```yaml
error_policy:
  default_max_attempts: 3
  total_budget_ms: 12000
  jitter_ratio: 0.25
  retryable_categories:
    - ERR_RATE_LIMITED
    - ERR_UPSTREAM_TIMEOUT
  idempotency:
    required_for_write_tools: true
    ttl_seconds: 86400
  circuit_breaker:
    window_seconds: 30
    min_samples: 20
    failure_rate_threshold: 0.5
    open_duration_seconds: 20
```

## 四、引导模型自修复的错误契约

当错误判定为不可重试，且属于可修正输入时，报错信息就不能只写“格式不对”，而要把模型拉到正确的修复轨道上。经验表明，模糊报错会让模型进入自由发挥模式，越改越偏；给出结构化线索则能把修复成功率拉到 85% 以上。

### 4.1 自修复提示四要素

我们在服务端约定了一条自修复提示规范，要求 `repair_hint` 和 `field_errors` 尽量覆盖四个要素：出错字段路径、当前收到的值、期望约束规则，以及一个最小可行动作。模型拿到这些信息后，只需要做局部替换，不需要重写整段工具调用。

例如查询工单工具支持 `status` 枚举 `open`、`pending`、`closed`，模型误传了 `running`。如果只回 `invalid enum`，模型大概率会再猜 `in_progress` 或 `processing`，白费两轮。如果回传 `allowed_values: ["open", "pending", "closed"]`，一次修正就能命中。

除了内容本身，回灌上下文的方式也很关键。我们在执行器里把上一轮失败的工具调用和错误体成对回填给模型，并附上一句“仅重新生成本次工具调用参数”，同时截断更早的冗余历史，避免模型被前几轮的旧参数干扰。

```python
from typing import Any, Dict, List

def arg_error(tool: str, tid: str, errs: List[Dict[str, Any]], hint: str) -> Dict[str, Any]:
    data = {"category": "ERR_INVALID_ARGUMENTS", "retryable": False,
            "field_errors": errs, "repair_hint": hint,
            "meta": {"tool": tool, "trace_id": tid}}
    return {"jsonrpc": "2.0",
            "error": {"code": -32001, "message": "Invalid arguments", "data": data}}

payload = arg_error(
    "crm.search_orders", "tr_9c41d80e",
    [{"path": "filters.status", "received": "running",
      "allowed_values": ["open", "pending", "closed"], "suggested_value": "open"}],
    "请仅修正 filters.status 后重试，保留其余参数不变。",
)
```

### 4.2 修复重试熔断机制

模型自修复也不能无限循环。我们在 Agent 执行器层加了“同类修复最多 2 轮”的熔断规则：如果同一工具连续两次返回相同的 `ERR_INVALID_ARGUMENTS`，或者连续三次错误路径完全一致，就立刻停止自修复，把错误摘要和候选示例交给人或切换到兜底流程。

| 数值类型 | 具体写法 | 模型执行结果 | 修复成功率 | 平均轮次消耗 |
| --- | --- | --- | --- | --- |
| 纯自由文本 | `参数校验失败` | 反复猜测枚举值 | 31% | 2.8 轮 |
| 带字段路径 | `filters.status 字段非法` | 针对该字段改写 | 58% | 1.9 轮 |
| 带字段与枚举候选 | `filters.status 仅支持 open/pending/closed` | 一次替换命中 | 86% | 1.2 轮 |
| 带候选与示例片段 | 附带最小合法 JSON 片段 | 极少改坏其他字段 | 93% | 1.05 轮 |

## 五、工具参数校验与修复提示实践

错误语义真正落地，靠的是网关层和工具层共用同一套 Schema 校验器。我们在 Python 服务里使用 Pydantic 加自定义校验映射，把底层校验异常翻译成结构化的 `FieldError`，彻底告别异常堆栈直出。

### 5.1 校验失败定位到字段

需要注意，参数可能是多层嵌套对象或数组，定位路径必须稳定。我们统一采用点号加下标格式，比如 `items[0].warehouse_id`，不要混用斜杠或自然语言描述。这样前端高亮和模型定位才能对齐。

另外，一次校验发现多个字段出错时，不要只抛出第一个错误。模型往往会在改完第一个错误后才碰到第二个错误，来回拉扯三四轮非常浪费额度。我们默认收集全部字段错误，但限制单次最多返回 5 条，既给足信息又防止提示词膨胀。

还有一个容易被忽略的细节是校验顺序。如果写工具同时存在参数格式错误和业务幂等冲突，应当先做语法与字段类型校验，再做业务状态校验；这样模型不会在参数都没填对的情况下去查库，既减少无谓的数据库压力，也能给出最直观的修复路径。

```python
from typing import Any, Dict, List

STATUS = {"open", "pending", "closed"}

def validate_query(args: Dict[str, Any]) -> List[Dict[str, Any]]:
    errs: List[Dict[str, Any]] = []
    st = args.get("status")
    if st is not None and st not in STATUS:
        errs.append({"path": "status", "received": st,
                     "allowed": sorted(STATUS), "suggested": "open"})
    dt = args.get("created_after")
    if isinstance(dt, str) and "T" not in dt:
        errs.append({"path": "created_after", "received": dt,
                     "suggested": dt + "T00:00:00Z"})
    limit = args.get("limit", 20)
    if not isinstance(limit, int) or not 1 <= limit <= 100:
        errs.append({"path": "limit", "received": limit, "suggested": 20})
    return errs[:5]
```

### 5.2 枚举候选与示例回灌

有些参数存在隐式关联关系，单字段校验通过，组合起来却违反业务约束。比如按 `created_after` 查失败工单时，如果时间跨度超过 90 天，SQL 会直接扫爆全表。这类组合错误同样要归类到 `ERR_INVALID_ARGUMENTS`，并在提示里写清允许的最大跨度。

```json
{
  "jsonrpc": "2.0",
  "id": "req_2a7b11d0",
  "error": {
    "code": -32001,
    "message": "Query window exceeds limit",
    "data": {
      "category": "ERR_INVALID_ARGUMENTS",
      "retryable": false,
      "field_errors": [{
        "path": "created_after",
        "rule": "max_window_days",
        "received": "2026-06-01T00:00:00Z",
        "suggested_value": "2026-09-25T00:00:00Z"
      }],
      "repair_hint": "单次查询跨度不得超过 90 天，请缩小时间范围或按 30 天分片。",
      "meta": {"tool": "ticket.search", "trace_id": "tr_51f0b23c"}
    }
  }
}
```

## 六、幂等键与状态冲突的报错处理

读工具的报错相对简单，真正容易引发资损和脏数据的是写工具。最常见的两类问题是重复执行创建订单，以及并发修改同一单据导致的乐观锁冲突。

### 6.1 幂等键透传与重放

我们要求所有写工具在入参或 metadata 里必须携带 `idempotency_key`，格式为“会话 ID + 动作步骤号”。网关在数据库以 `(tool_name, idempotency_key)` 建唯一索引，首次执行成功后缓存 24 小时结果，重试命中时直接返回相同结果，不再重复调用下游。

如果上游超时触发重试，而首次请求其实已经在后台落库，第二次请求到达时就会命中缓存。为了便于排查，返回结果里的 `meta.replayed` 会标记为 `true`，模型看到后不需要再做额外确认。如果同一个幂等键携带了不同请求体，网关会直接返回 `ERR_STATE_CONFLICT` 并提示修改参数，防止覆盖语义冲突。

### 6.2 锁冲突与状态机拒绝

遇到并发修改同一订单时，下游返回版本号不匹配。我们绝不能把它归类成可重试的瞬态错误，否则两个 Agent 会话会互相覆盖对方的修改。正确做法是返回 `ERR_STATE_CONFLICT`，可重试设为 `false`，并在 `repair_hint` 里明确要求先读最新版本。

针对状态冲突，我们还在提示里附带当前最新版本号 `current_version` 与更新时间，但不替模型自动覆盖提交。这样执行器可以判断是否允许自动发起一次只读刷新并重新规划动作，而不是盲目重放写请求；在涉及订单金额变更的场景里，这一步人工确认或二次复核能直接避免资损事故。

```sql
CREATE TABLE mcp_idempotency_ledger (
    tool_name TEXT NOT NULL,
    idempotency_key TEXT NOT NULL,
    request_hash TEXT NOT NULL,
    status_code INT NOT NULL,
    response_body JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (tool_name, idempotency_key)
);

SELECT tool_name, error_category, COUNT(*) AS fail_cnt,
       SUM(CASE WHEN retry_attempt > 1 THEN 1 ELSE 0 END) AS retried_cnt
FROM mcp_tool_error_audit
WHERE created_at >= now() - interval '1 hour'
GROUP BY tool_name, error_category
ORDER BY fail_cnt DESC;
```

## 七、错误观测指标与链路追踪落盘

错误语义设计得好不好，不能靠主观感觉，必须靠指标证明。上线两周后，我们重点盯住四个指标：可重试错误占比、自修复首次成功率、无效重试浪费率以及同类错误重复率。

### 7.1 核心观测指标定义

无效重试浪费率是我们最看重的指标，计算方式是“被策略或模型无意义重试的失败请求数”除以“总失败请求数”。改造前这个指标高达 64%，改造后压到了 9% 以下，单日 token 成本直接回落到原来的六成。

另一个指标是字段级定位覆盖率，用来衡量服务端报错质量。只要 `field_errors` 为空且错误属于 `ERR_INVALID_ARGUMENTS`，我们就记为低质量报错并持续补校验规则。两个月内覆盖率从 52% 提到了 97%。

在线监控面板上，我们给每个工具单独配了两条告警线：自修复首次成功率连续 10 分钟低于 70%，或者无效重试率超过 20%，就立刻通知值班研发检查提示词与契约映射，避免等到账单异常才发现退化。

为了让告警真正可归因，我们在每次工具报错里同时记录调用端版本号和提示词哈希。实测中有一次某业务团队升级了 System Prompt，把原本要求参考报错建议的规则删掉了，导致自修复率骤降 18 个百分点；靠版本号对比，我们 15 分钟内就定位到了提示词变更，而不是盲目怀疑网关故障。

### 7.2 结构化日志与脱敏

所有错误事件必须打印一行结构化 JSON 日志，包含追踪号、租户 ID、工具名、错误分类和耗时。禁止把完整入参原样打进日志，因为很多订单参数带手机号和地址，我们会统一走脱敏中间件，只保留字段名和长度摘要。

```bash
#!/usr/bin/env bash
set -euo pipefail
LOG_FILE="${1:-/var/log/mcp-gateway/error.jsonl}"

echo "=== 低质量错误检查 ==="
grep '"category":"ERR_INVALID_ARGUMENTS"' "$LOG_FILE" \
  | grep -v '"field_errors":\[{' | head -n 10

python3 - <<'PY'
import collections, json
cnt, retry = collections.Counter(), collections.Counter()
for line in open("/var/log/mcp-gateway/error.jsonl", encoding="utf-8"):
    row = json.loads(line)
    k = row.get("error_category", "UNKNOWN")
    cnt[k] += 1
    if row.get("attempt", 1) > 1:
        retry[k] += 1
for k, v in cnt.most_common(6):
    print(f"{k:26s} total={v:6d} retried={retry[k]:6d}")
PY
```

## 八、六个高频坑与上线前检查清单

过去半年我们在四套 Agent 项目里落地 MCP 错误语义，踩过的坑高度相似。把经验整理成固定检查项之后，新接入的工具平均一周就能达到生产可用标准。

### 8.1 六个高频踩坑实录

最隐蔽的坑是依赖上游把 HTTP 状态码透传成错误码，结果 404 和 429 混用导致重试策略错乱。另一个常见问题是报错文案里夹带动态数据但未限制长度，模型把整段原始响应重新拼进下一轮参数，瞬间触发上下文超限。

为了验证错误语义是否真正生效，我们专门写了一套故障注入测试集，覆盖参数缺失、枚举越界、权限拒绝、429 限流、读超时以及版本冲突六种场景，每次改动网关错误映射都跑一遍端到端 Agent 回归。

| 高频坑 | 现场表现 | 根因分析 | 修复动作 |
| --- | --- | --- | --- |
| 全量折叠成 `-32603` | 模型乱试参数耗尽配额 | 网关未细分业务错误类别 | 强制映射 8 类标准错误码 |
| 不可重试错标成可重试 | 403 请求被重放 4 次 | 仅按 4xx/5xx 粗判定 | 以错误码字典的 `retryable` 为准 |
| 写操作缺少幂等键 | 超时重试产生重复订单 | 网关未拦截无键写请求 | 写工具强制校验 `idempotency_key` |
| 报错缺少字段定位 | 修复轮次高达 3 轮 | 只返回笼统中文说明 | 所有入参错误输出 `field_errors` |
| 报错正文泄露内部路径 | 安全审计拦截上线 | 直接捕获异常 `str(e)` | 统一脱敏映射，不输出堆栈 |
| 无自修复次数熔断 | 模型死循环重试同一字段 | 执行器缺少重复错误计数 | 同路径连续 2 次失败即终止 |

### 8.2 上线前检查清单

发布前必须确认每个错误响应都能在无需查看源码的前提下指导调用方行动。下面这份清单已经集成到我们的发布流水线，任何一项不通过都会阻断 MCP 服务镜像推向生产。

- 所有工具错误都使用约定的 8 类标准错误码，不出现临时拼接字符串。
- 每条错误都携带 `retryable`、`category`、`trace_id` 与安全过滤后的 `repair_hint`。
- 入参校验错误全部输出精确到路径的 `field_errors`，枚举错误附带 `allowed_values`。
- 写工具强制校验幂等键，且重放返回一致的 `idempotency_key` 追踪标记。
- 限流与上游不可用错误带上建议退避毫秒数，客户端总退避不超过 12 秒。
- 服务端通过本地测试覆盖参数错、权限错、超时、限流和状态冲突五类故障注入。
- 日志落盘不含手机号、地址等敏感明文，且能按 `trace_id` 关联上下游耗时。

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY pyproject.toml uv.lock ./
RUN pip install --no-cache-dir uv && uv sync --frozen --no-dev
COPY mcp_gateway ./mcp_gateway

ENV PYTHONUNBUFFERED=1 \
    MCP_ERROR_POLICY_PATH=/app/config/error_policy.yaml \
    MCP_MAX_REPAIR_ROUNDS=2

EXPOSE 8080
HEALTHCHECK --interval=15s --timeout=3s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/healthz', timeout=2)"
CMD ["python", "-m", "mcp_gateway.server", "--host", "0.0.0.0", "--port", "8080"]
```
