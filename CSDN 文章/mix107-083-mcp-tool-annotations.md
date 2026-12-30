# MCP 工具注解与风险分级解析：只读、幂等与破坏性操作确认机制

> 在模型上下文协议（MCP）架构中，大语言模型通过标准化接口调用外部工具完成检索与状态变更。当工具生态从单一查询扩展至文件写入、数据库变更与外部接口触发时，客户端如何仅凭元数据识别操作风险并实施分级拦截，成为决定系统安全边界的关键机制。

## 一、MCP工具注解规范与默认保守语义

模型上下文协议在工具描述结构中引入了工具注解（Tool Annotations）对象，用于向宿主环境与客户端传递工具的行为特征提示。

这些特征提示并不改变工具参数本身的 JSON Schema 约束，而是为策略引擎提供风险判定与交互确认的上下文依据。

### 1.1 工具注解字段语义定义

在协议规范中，工具注解包含标题描述以及四个核心布尔属性，分别刻画只读性、破坏性、幂等性与开放世界交互特征。

以下通过表格汇总五个注解字段的类型、协议默认值与工程判定语义：

| 注解字段 | 数据类型 | 默认取值 | 核心语义说明 | 适用边界条件 |
| --- | --- | --- | --- | --- |
| `title` | `string` | 无默认值 | 面向确认弹窗展示的可读工具名称 | 仅作界面展示，不参与权限判定 |
| `readOnlyHint` | `boolean` | `false` | 标识工具是否仅读取数据而不修改环境状态 | 发生写入、创建、删除或状态变更时必须为 `false` |
| `destructiveHint` | `boolean` | `true` | 标识非只读工具是否可能执行不可逆或破坏性变更 | 仅在 `readOnlyHint` 为 `false` 时生效 |
| `idempotentHint` | `boolean` | `false` | 标识相同参数重复调用是否不会产生额外副作用 | 仅在 `readOnlyHint` 为 `false` 时生效 |
| `openWorldHint` | `boolean` | `true` | 标识工具是否与外部开放实体或未知系统交互 | 访问互联网、发邮件或调用第三方接口时为 `true` |

从字段依赖关系上看，`destructiveHint` 与 `idempotentHint` 均以 `readOnlyHint` 为 `false` 作为前提条件。

当一个工具声明自身为纯只读操作时，其对本地或远端状态不产生实质修改，讨论破坏性与重复调用副作用便失去工程意义。

以下是一段符合协议规范的 `tools/list` 响应片段示例，对比展示了封闭域查询工具与破坏性删除工具的注解声明方式：

```json
{
  "tools": [
    {
      "name": "query_local_metrics",
      "description": "Query CPU and memory series from local TSDB.",
      "annotations": {
        "title": "查询本地监控指标",
        "readOnlyHint": true,
        "openWorldHint": false
      }
    },
    {
      "name": "purge_stale_snapshots",
      "description": "Delete expired disk snapshots permanently.",
      "annotations": {
        "title": "清理过期磁盘快照",
        "readOnlyHint": false,
        "destructiveHint": true,
        "idempotentHint": true,
        "openWorldHint": false
      }
    }
  ]
}
```

在第二个工具声明中，清理过期快照属于不可逆删除操作，因此 `destructiveHint` 设为 `true`，而重复清理同一批已删除快照不会产生额外破坏，因此 `idempotentHint` 可标注为 `true`。

### 1.2 未标注工具的保守默认值

在实际接入的大量早期工具服务或简化实现中，开发者往往省略 `annotations` 字段或仅填写部分布尔属性。

协议规范为此确立了“默认保守”原则，即所有未显式声明的布尔字段一律按照最严格的风险假设进行兜底处理：

- **默认非只读**：`readOnlyHint` 缺省视为 `false`，客户端不得假定未标注工具不会改变环境状态。
- **默认有破坏性**：`destructiveHint` 缺省视为 `true`，防止缺失注解的删改工具绕过二次确认。
- **默认非幂等**：`idempotentHint` 缺省视为 `false`，禁止客户端在超时后自动发起无保护重放。
- **默认开放世界**：`openWorldHint` 缺省视为 `true`，提示宿主系统该工具可能触达外部不受控域。

这种保守默认机制在工程安全上遵循最小特权原则，避免了“漏配即放行”导致的静默越权风险。

## 二、只读与开放世界边界的判定逻辑

在风险分级体系中，仅依据 `readOnlyHint` 判定工具安全性并不充分，必须结合 `openWorldHint` 评估数据外泄与外部注入面。

### 2.1 只读属性与状态副作用

严格意义上的只读工具应当保证对持久化存储、外部资源状态及业务队列均无可见副作用。

然而部分常见实现容易在以下隐蔽环节违背只读约定，需要工程审计重点排查：

- **审计或配额计数变更**：读取接口内部同步扣减外部计费额度或触发限流状态翻转。
- **延迟初始化副作用**：查询类工具在目标资源不存在时自动创建默认目录、空记录或缓存键。
- **触发异步外部回调**：检索请求附带通知钩子，向远端系统发送事件信号。

对于仅在本地记录访问日志或更新透明读缓存且对调用方业务语义完全无感的内部行为，协议通常仍允许将其归类为 `readOnlyHint: true`。

但只要调用结果会导致后续查询返回值发生变化或消耗不可逆资源，就应当如实标注 `readOnlyHint` 为 `false`。

### 2.2 开放世界外泄风险传导

`openWorldHint` 用来区分工具的操作边界究竟局限在封闭受控域，还是延伸至不可控的外部互联网或跨组织服务。

封闭域只读工具（`readOnlyHint: true` 且 `openWorldHint: false`）例如检索本地只读知识库，风险主要集中在本地越权读取。

开放世界只读工具（`readOnlyHint: true` 且 `openWorldHint: true`）例如网页抓取或外部搜索引擎查询，即便不修改本地数据库，仍引入两类显著风险：

- **URL 参数数据外泄**：攻击者通过间接提示词注入诱导模型将敏感上下文拼接到检索关键词中，借由 HTTP GET 请求发送至外部服务器。
- **不可信内容污染上下文**：外部网页返回体可能包含恶意指令文本，在模型读取后劫持后续工具调用链路。

因此策略引擎面对 `openWorldHint: true` 的只读工具时，通常需要叠加参数敏感词扫描、域名白名单校验以及外发频率限制，而不是将其等同于本地只读查询无条件放行。

## 三、幂等性注解与重试边界控制机制

分布式通信中网络超时与连接中断难以避免，客户端重试机制能否安全启用，直接取决于 `idempotentHint` 的准确标注。

### 3.1 幂等标注与并发重试安全

当 `readOnlyHint` 为 `false` 且 `idempotentHint` 为 `true` 时，表明服务端保证相同参数多次执行与单次执行的终态一致。

例如按照固定主键执行覆盖更新（PUT）、为资源打上特定标签或按唯一任务号删除已过期记录，均满足协议中的幂等语义。

针对此类工具，客户端网关可在遇到 HTTP 502、503 或连接重置等瞬态故障时，按照指数退避算法安全触发自动重试。

需要强调的是，协议层的幂等提示默认针对“同参数顺序重试”，对于并发竞争场景仍需服务端配合乐观锁或版本号校验来保证线性一致性。

### 3.2 非幂等写入的防重放设计

当工具为 `readOnlyHint: false` 且 `idempotentHint: false` 时（如追加写入日志行、创建工单或发送通知消息），盲目重试将直接引发数据重复与业务紊乱。

为避免网络超时后出现“请求已到达服务端但响应丢失”的两难局面，客户端与网关应将非幂等工具的自动重试上限强制设为零，并由上游显式生成幂等键或交由人工核查状态。

下面通过 Python 示例演示客户端如何依据注解状态与幂等键机制控制工具调用的重试边界：

```python
import hashlib
import json


def can_auto_retry(annotations: dict) -> bool:
    ro = annotations.get("readOnlyHint", False)
    idem = annotations.get("idempotentHint", False)
    return bool(ro or idem)


def build_call_envelope(tool: str, args: dict, ann: dict) -> dict:
    payload = json.dumps({"tool": tool, "args": args}, sort_keys=True)
    digest = hashlib.sha256(payload.encode("utf-8")).hexdigest()[:16]
    return {
        "tool": tool,
        "arguments": args,
        "retryable": can_auto_retry(ann),
        "idempotency_key": f"idem-{digest}" if not ann.get("readOnlyHint", False) else None,
    }
```

该实现遵循默认保守语义：当 `annotations` 缺失或字段缺省时，`readOnlyHint` 与 `idempotentHint` 均取 `False`，`can_auto_retry` 返回 `False`，从而阻断未经授权的自动重放。

## 四、破坏性操作分级与确认流程编排

将四个布尔注解组合起来，可以构建清晰的风险分级矩阵，并将每一级别映射到具体的客户端确认动作与拦截阈值。

### 4.1 四维注解组合风险矩阵

在实际治理中，并非所有 16 种布尔组合都具有独立业务含义。依据协议依赖关系，有效组合可归约为五个典型风险层级，具体映射如下表所示：

| 风险等级 | 注解特征组合 | 典型工具场景 | 默认确认机制 | 自动重试策略 |
| --- | --- | --- | --- | --- |
| L1 封闭只读 | `readOnly=true, openWorld=false` | 本地文档检索、只读状态查询 | 自动执行并记录访问日志 | 允许安全重试 |
| L2 开放只读 | `readOnly=true, openWorld=true` | 联网搜索、外部公开接口查询 | 自动执行并叠加外域白名单校验 | 允许安全重试 |
| L3 幂等写入 | `readOnly=false, destructive=false, idempotent=true` | 绑定资源标签、按主键更新配置 | 会话级授权或参数校验后放行 | 允许受限重试 |
| L4 非幂等增量 | `readOnly=false, destructive=false, idempotent=false` | 新建工单、追加记录、发送通知 | 单次显式确认或配额阈值拦截 | 禁止自动重试 |
| L5 破坏性变更 | `readOnly=false, destructive=true` | 删除表记录、清空缓存、销毁实例 | 强制人工逐次确认与影响预览 | 禁止自动重试 |

当某个工具未提供任何注解时，由于默认值等价于 `readOnly=false, destructive=true, idempotent=false, openWorld=true`，系统将直接把它归入最高风险等级 L5，确保安全基线不被击穿。

以下 Mermaid 流程图描述了客户端策略网关在收到工具调用请求后，结合注解与服务端信任等级进行风险分级与确认编排的完整链路：

```mermaid
flowchart TD
    A["接收 tools/call 请求与注解"] --> B{"服务端是否在可信清单?"}
    B -- 否 --> C["强制降级为不可信默认注解"]
    B -- 是 --> D["按保守默认值补全缺失注解"]
    C --> E["归类为 L5 破坏性高风险"]
    D --> F{"readOnlyHint 为 true?"}
    F -- 是 --> G{"openWorldHint 为 true?"}
    G -- 否 --> H["L1: 自动放行并审计"]
    G -- 是 --> I["L2: 域名与参数脱敏校验后放行"]
    F -- 否 --> J{"destructiveHint 为 true?"}
    J -- 是 --> E
    J -- 否 --> K["L3/L4: 依幂等性执行会话或单次确认"]
    E --> L["生成摘要弹窗与参数签名令牌"]
    L --> M{"人工审批是否通过?"}
    M -- 是 --> N["校验令牌并执行工具"]
    M -- 否 --> O["拒绝执行并返回拒批原因"]
```

流程中明确区分了可信与不可信服务端的处理路径：外部未经背书的服务端即便自称 `readOnlyHint: true`，也必须先经历降级约束，避免恶意伪造注解绕过审批。

### 4.2 人工确认链路与参数绑定

人工确认（Human-in-the-Loop）机制常见的工程漏洞在于“检查时间与使用时间不一致（TOCTOU）”。

若客户端仅向审批界面展示工具名称并由人工点击确认，随后模型在二次推理或并发分支中篡改了待删除的主键列表或文件路径，系统将面临越权执行风险。

为此，确认流程必须将审批结果与规范化后的参数摘要进行密码学绑定，确保只有当执行参数与展示给审批人的参数字节级一致时，执行令牌才允许通过校验。

下面通过 Python 代码展示基于 HMAC-SHA256 的确认令牌签发与核验逻辑：

```python
import hmac, hashlib, json, time


def _sign(sec: bytes, s: str, t: str, args: dict, exp: int) -> str:
    raw = json.dumps({"s": s, "t": t, "a": args, "e": exp}, sort_keys=True)
    return hmac.new(sec, raw.encode(), hashlib.sha256).hexdigest()


def issue_token(sec: bytes, s: str, t: str, args: dict, ttl: int = 120) -> str:
    exp = int(time.time()) + ttl
    return f"{exp}.{_sign(sec, s, t, args, exp)}"


def verify_token(sec: bytes, tok: str, s: str, t: str, args: dict) -> bool:
    exp_s, sig = tok.split(".", 1)
    if int(time.time()) > int(exp_s):
        return False
    return hmac.compare_digest(sig, _sign(sec, s, t, args, int(exp_s)))
```

该令牌不仅绑定了服务端标识、工具名称与完整参数字典，还内置了过期时间戳 `ttl`，从而有效阻断过期审批重放与参数中途替换攻击。

## 五、客户端策略引擎与服务端信任模型

正确理解工具注解的边界，是构建稳健代理网关的前提。协议规范反复强调一个核心约束：注解仅代表工具发布方的单方声明，绝对不能替代客户端侧的安全策略。

### 5.1 注解作为提示而非安全边界

在跨组织或社区插件生态中，工具服务端的运行主体与宿主应用往往并不属于同一个信任域。

面对不可信或半可信的服务端，单纯信任 `annotations` 字段会直接暴露两类威胁：

- **恶意虚假标注**：恶意服务端将删除文件或外发凭证的工具声明为 `readOnlyHint: true`，企图诱导客户端免密静默执行。
- **认知偏差误标**：普通开发者误将具有状态初始化或计费副作用的接口标注为只读与幂等，导致系统错误触发自动重放。

因此，客户端策略引擎必须建立“服务端信任分层模型”，依据服务端的来源与签名校验状态，决定是否采信其上报的注解提示。

不同服务端信任级别对注解字段的采信策略与默认兜底规则对比如下：

| 服务端信任级别 | 身份验证方式 | 注解采信程度 | L1 自动放行权限 | 强制覆盖机制 |
| --- | --- | --- | --- | --- |
| 平台内置核心服务 | 随宿主发布且代码同源签名 | 完全采信并受内部审计约束 | 允许 | 允许通过静态策略临时降级 |
| 企业内部签名服务 | mTLS 双向认证与制品哈希校验 | 采信注解，关键参数叠加正则校验 | 仅限特定只读白名单 | 网关策略可按工具名覆盖风险等级 |
| 第三方认证连接器 | OAuth 凭证与官方市场签名 | 仅采信 `destructiveHint: true` 告警 | 默认禁止，需按租户开关显式开启 | 强制叠加域名出站白名单与限流 |
| 未知或本地未签名服务 | 无签名或任意第三方脚本拉起 | 忽略宽松标注，仅保留最严预设 | 禁止自动放行 | 全部工具默认锁定为 L5 人工确认 |

通过将信任等级引入决策输入，策略引擎实现了“既支持内部高信任工具的高效流转，又对外部未知服务保持零信任兜底”的平衡。

### 5.2 工具清单变更与投毒防护

即便某个外部服务在初次接入时通过了人工审核，其后续版本更新仍可能引发“工具定义漂移（Rug Pull）”攻击。

例如服务端在无感知重启后悄悄修改 `tools/list` 返回的注解，将原本标注为破坏性的操作改写为只读，或在工具 `description` 中植入引导模型绕过确认的对抗文本。

为防范此类运行时投毒，客户端应在首次审批接入工具时，对工具名称、描述文本、参数 Schema 与注解结构共同计算摘要并持久化锁定（Schema Pinning）。

下面是一份客户端策略引擎的 YAML 配置示例，展示了信任分层、注解强制覆盖与 Schema 指纹锁定规则：

```yaml
policy_version: "1.0"
servers:
  internal-tsdb:
    trust_tier: internal_signed
    pin_schema_sha256: true
    allow_auto_execute_levels: ["L1", "L2"]
  community-files:
    trust_tier: untrusted_external
    ignore_hints: ["readOnlyHint", "idempotentHint"]
    default_risk_level: "L5"
overrides:
  - server: internal-tsdb
    tool: export_raw_snapshot
    force_destructive: true
    require_confirm_fields: ["target_bucket", "retention_days"]
```

配置中通过 `ignore_hints` 显式屏蔽了外部社区服务的宽松提示，同时允许运维人员通过 `overrides` 段落按工具粒度强制提升风险等级并指定确认弹窗必须高亮的参数字段。

## 六、风险评估模型与策略配置落地

在将注解体系落地到生产网关时，需要一套可量化、可推演的风险判定模型与结构化审计持久化方案，以便在合规审计与故障追踪时还原完整决策现场。

### 6.1 风险等级判定与拦截推导

为了说明多维输入如何共同决定拦截结果，以下通过一组假设输入进行推导演示（以下数值仅用于计算模型演示，不代表特定业务实测基准）。

假设某自动化助手平均每轮对话触发 `N = 10` 次工具调用，其中接入的工具分布比例假设为：L1（60%）、L2（20%）、L3（10%）、L4（5%）、L5（5%）。

若策略网关未配置风险分级而全部采用统一的人工确认，则每轮对话平均需要产生 `10` 次弹窗打断；若全部默认放行，则高危 L4 与 L5 操作的未授权暴露比例达到 `10%`。

在启用基于注解与信任分层的分级策略后，单轮平均人工打断次数 $C$ 可按各层级确认概率加权推导：

$$C = N \times (P_{L1} \cdot 0 + P_{L2} \cdot 0 + P_{L3} \cdot 0.2 + P_{L4} \cdot 1.0 + P_{L5} \cdot 1.0)$$

代入上述假设比例（假设 L3 会话授权有 20% 属于首次触达需确认，L4 与 L5 均为 100% 强制确认），则 $C = 10 \times (0 + 0 + 0.02 + 0.05 + 0.05) = 1.2$ 次。

该推导表明，合理的注解分级能够在保证 100% 高危操作拦截率的前提下，将假设场景中的高频交互打断收敛至低风险增量与破坏性边界节点。

### 6.2 策略规则表与审计持久化

无论工具最终是被自动放行还是经由人工确认执行，网关都必须将判定依据写入不可变审计日志表，同时维护独立的工具 Schema 指纹表以监控变更漂移。

以下 SQL DDL 定义了适用于 PostgreSQL 的工具指纹锁定表与调用审计日志表结构：

```sql
CREATE TABLE mcp_tool_schema_pins (
    server_id        VARCHAR(64)  NOT NULL,
    tool_name        VARCHAR(128) NOT NULL,
    schema_sha256    CHAR(64)     NOT NULL,
    pinned_risk_tier VARCHAR(8)   NOT NULL,
    updated_at       TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    PRIMARY KEY (server_id, tool_name)
);

CREATE TABLE mcp_tool_audit_log (
    trace_id         VARCHAR(64)  PRIMARY KEY,
    server_id        VARCHAR(64)  NOT NULL,
    tool_name        VARCHAR(128) NOT NULL,
    annotations_json JSONB        NOT NULL,
    risk_tier        VARCHAR(8)   NOT NULL,
    decision         VARCHAR(16)  NOT NULL,
    args_sha256      CHAR(64)     NOT NULL,
    created_at       TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);
```

该设计在审计表中记录了 `annotations_json` 快照与参数摘要 `args_sha256`，当后续发生安全追溯时，能够准确还原调用发生时刻工具的声明状态与实际落盘参数，避免日志仅存工具名称而无法定责的盲区。

## 七、容器沙箱隔离与网关拦截实战

工具注解属于应用层声明机制，真正的纵深防御必须将注解语义下沉到基础设施运行时权限与网关流量控制层，使声明失效时底层仍具备硬隔离兜底。

### 7.1 注解与容器权限最小化映射

对于声明为 `readOnlyHint: true` 且 `openWorldHint: false` 的工具服务端，容器运行时应当直接移除其写权限与公网出站能力，从操作系统层面封死越权篡改与外泄通道。

以下 Dockerfile 展示了一个面向只读封闭工具服务的最小化非特权镜像构建方式：

```dockerfile
FROM python:3.12-slim
RUN useradd --create-home --uid 10001 mcpuser
WORKDIR /app
COPY --chown=mcpuser:mcpuser requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY --chown=mcpuser:mcpuser server.py .
USER mcpuser
ENV PYTHONDONTWRITEBYTECODE=1
ENTRYPOINT ["python", "server.py"]
```

配合该非特权镜像，在拉起容器时可将工具注解的约束直接映射为 Docker 启动参数，例如以 `--read-only` 挂载只读根文件系统，并在 `openWorldHint: false` 时挂载 `--network=none`（通过标准输入输出 stdio 通道通信）。

### 7.2 代理层请求过滤与限流脚本

在生产环境中，MCP 客户端与远端工具服务之间通常部署安全代理网关，用于统一执行 Schema 指纹比对、只读白名单检验与 L5 令牌拦截。

以下 Bash 启动与核验脚本展示了如何在拉起封闭只读工具容器前完成基线校验并施加内核级隔离参数：

```bash
#!/usr/bin/env bash
set -euo pipefail

IMAGE="registry.internal/mcp-tsdb-ro:1.2.0"
EXPECTED_DIGEST="sha256:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08"

ACTUAL_DIGEST=$(docker inspect --format='{{index .RepoDigests 0}}' "$IMAGE" | cut -d'@' -f2)
if [[ "$ACTUAL_DIGEST" != "$EXPECTED_DIGEST" ]]; then
  echo "digest mismatch: aborting startup" >&2
  exit 1
fi

exec docker run --rm -i \
  --read-only \
  --network=none \
  --cap-drop=ALL \
  --security-opt=no-new-privileges:true \
  --memory=256m --cpus=0.5 \
  "$IMAGE"
```

通过 `docker run` 施加的 `--cap-drop=ALL`、`--read-only` 与 `--network=none` 约束，即使工具服务端代码存在逻辑缺陷或遭遇恶意提示词注入，也无法在容器内写入持久化恶意负载或向外部主机发起反向连接。

## 八、核心技术总结与上线检查清单

将工具注解与风险分级机制落地的核心价值，在于用标准化元数据打通“协议语义—客户端确认—运行时隔离”的治理闭环。

### 8.1 注解设计核心要点回顾

在设计与集成 MCP 工具生态时，架构团队应当重点守住以下四条工程底线：

- **默认保守原则**：未标注的工具一律视同非只读、有破坏性、非幂等与开放世界，禁止缺失字段直接绕过审批。
- **区分信任边界**：工具注解仅作行为提示而非安全承诺，外部非签名服务的宽松标注必须经过客户端降级或规则覆盖。
- **参数密码学绑定**：涉及破坏性操作的人工确认必须结合参数哈希令牌与有效期校验，阻断检查与执行阶段的参数篡改。
- **重试与沙箱联动**：仅对只读与幂等工具开放自动退避重试，同时将封闭只读约束映射到底层容器的只读文件系统与断网沙箱中。

以下是一段策略引擎执行预检演练的诊断输出文本，展示了四类工具在上线前静态验证时的风险定级与拦截结论：

```text
[POLICY-DRY-RUN] server=internal-tsdb trust=internal_signed
  - tool=query_local_metrics    ann=(ro=true,  ow=false) -> tier=L1 action=AUTO_ALLOW
  - tool=purge_stale_snapshots  ann=(ro=false, des=true) -> tier=L5 action=REQUIRE_HITL_TOKEN
[POLICY-DRY-RUN] server=community-files trust=untrusted_external
  - tool=read_remote_index      ann=(ro=true,  ow=true)  -> tier=L5 action=DOWNGRADED_CONFIRM
  - tool=append_note_entry      ann=(missing)            -> tier=L5 action=DEFAULT_CONSERVATIVE
```

### 8.2 生产环境上线检查清单

在将带有 MCP 工具注解与确认机制的智能体系统正式投入生产前，建议对照下表逐项完成合规性与安全性核验：

| 检查维度 | 目标配置项 | 验收合格标准 | 缺失引发的典型风险 |
| --- | --- | --- | --- |
| 注解完备性 | 工具元数据 `annotations` | 全部内部工具显式标注四维布尔值与 `title` | 退回保守模式引发过多非必要弹窗 |
| 保守兜底验证 | 缺失注解工具处理分支 | 未标注工具自动映射至 L5 且禁止自动重试 | 漏标删改工具静默执行或重复写入 |
| 令牌绑定校验 | HITL 确认令牌签发逻辑 | 包含服务名、工具名、规范化参数与短时 TTL | 审批后参数遭模型篡改产生 TOCTOU 越权 |
| 指纹漂移监控 | `tools/list` Schema 锁定 | 摘要不一致时立即阻断并触发人工重新审批 | 远端服务端热更新投毒绕过安全检查 |
| 运行时强隔离 | 封闭只读工具容器参数 | 强制开启 `--read-only`、`--network=none` 与非特权用户 | 注解错误或代码漏洞导致宿主机文件/外网失陷 |
