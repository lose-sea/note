# Agent 并行工具调用结果汇聚解析：部分失败处理与顺序一致性

> 当大语言模型在同一推理轮次发出多个并行 `tool_calls` 时，执行层既要通过并发调度缩短等待时间，又要应对超时、限流与参数异常引发的部分失败，同时保证回填给模型的 `tool` 消息与原始调用顺序严格一致。本文围绕协议语义、并发隔离、部分失败分级、槽位对齐、幂等控制及上下文预算展开解析。

## 一、并行工具调用的协议语义与汇聚挑战

在主流函数调用协议（如 OpenAI Tool Calling 与 MCP 工具调用编排层）中，模型可在单条 `assistant` 消息内输出包含多个调用项的 `tool_calls` 数组。这种设计将多跳串行检索压缩为单轮扇出（Fan-out），能够显著降低多工具协作场景下的轮次膨胀。

然而，协议层对响应回填施加了强约束。调度器在并行执行完毕后，必须针对数组中的每一个 `tool_call_id` 生成对应的 `role: "tool"` 结果消息，且不得出现遗漏、孤立 ID 或跨轮次错位，否则多数推理网关会直接返回 `400 Bad Request` 校验错误。

### 1.1 并行调用响应结构解析

并行工具调用在协议层面表现为“单请求多调用、多结果单轮汇聚”的扇出-扇入模型。每个调用对象包含唯一标识 `id`、工具名称 `name` 以及 JSON 序列化参数 `arguments`，调度层据此分发至独立执行协程或工作线程。

下面的流程图展示了从模型输出并行调用清单，到并发执行、异常分类，最终按原始下标回填模型上下文的完整数据流。

```mermaid
flowchart TD
    A["LLM 输出 assistant 消息 (含 N 个 tool_calls)"] --> B["参数解析与槽位预分配 (index 0..N-1)"]
    B --> C["并发调度器 (信号量限流 + 单调用超时)"]
    C --> D1["工具 0: 成功返回"]
    C --> D2["工具 1: 超时或 429 限流"]
    C --> D3["工具 2: 业务参数校验失败"]
    D1 --> E["统一封装 ToolExecutionResult"]
    D2 --> F["部分失败分类器 (重试或结构化降级)"]
    D3 --> F
    F --> E
    E --> G["按原始 tool_calls 顺序汇聚与预算裁剪"]
    G --> H["批量回填 N 条 tool 消息至下一轮推理"]
```

从消息协议结构来看，一次包含两个并行工具调用的交互轮次，其上游请求片段与下游汇聚回填结构如下面的 JSON 示例所示。

```json
{
  "assistant_turn": {
    "role": "assistant",
    "tool_calls": [
      {"id": "call_01", "type": "function", "function": {"name": "get_inventory", "arguments": "{\"sku\":\"A100\"}"}},
      {"id": "call_02", "type": "function", "function": {"name": "get_price", "arguments": "{\"sku\":\"A100\"}"}}
    ]
  },
  "tool_turns": [
    {"role": "tool", "tool_call_id": "call_01", "content": "{\"status\":\"ok\",\"stock\":42}"},
    {"role": "tool", "tool_call_id": "call_02", "content": "{\"status\":\"error\",\"code\":\"TIMEOUT\",\"retryable\":true}"}
  ]
}
```

即便 `call_02` 在执行阶段发生超时，调度层依然必须为 `call_02` 构造一条结构化的错误响应消息并保留在结果序列中。缺少任一条配对消息，都会导致会话历史处于非法状态。

### 1.2 汇聚阶段三类核心风险

将串行工具执行升级为并行扇出后，结果汇聚阶段往往暴露出三类高频工程风险，这些风险在单工具调用路径中不易显现：

- **整体雪崩放大**：若使用未隔离异常的并发汇聚原语（如默认配置的 `asyncio.gather`），任一非关键工具抛出未捕获异常即可能中断整个批次，致使已完成的结果全部丢弃。
- **顺序漂移与上下文不稳定**：按照网络返回先后顺序拼接 `tool` 消息，不仅会打破模型预期的数据对应关系，还会破坏前缀缓存（Prefix Cache / KV Cache）的确定性，使相同输入下的推理行为出现波动。
- **部分副作用不可逆**：当同一批次混合了只读查询工具与状态变更工具时，若因部分失败触发整批重放，缺乏幂等隔离的写操作可能造成重复扣减、重复建单等数据污染。

因此，并行工具汇聚的目标是在延迟收益、故障隔离、顺序确定性与状态安全之间建立可验证的工程边界。

## 二、执行器并发模型与超时边界设计

调度层需要同时处理 I/O 密集型外部接口与局部 CPU 密集型任务。合理拆分执行模型与设置分级超时，是防止尾延迟拖垮整个推理链路的前提。

### 2.1 异步协程与线程池分工

在 Python 运行时中，推荐以 `asyncio` 事件循环作为编排骨架，对异步客户端（如 `httpx.AsyncClient`、`asyncpg`）直接并发协程调度；对阻塞式 SDK 或本地计算任务，则通过 `asyncio.to_thread` 下沉至有界线程池执行。

这一分工避免阻塞操作卡死事件循环，同时允许调度层使用 `asyncio.Semaphore` 实施全局并发上限控制，防止单次扇出打满下游连接池。

### 2.2 分级超时与并发限流计算

并行调度的端到端延迟取决于批次中最慢子任务的耗时，即长尾效应。以下用一组假设输入进行推导演示：假设模型单轮发起 4 个独立工具调用，各工具在正常状态下的假设耗时分别为 120ms、260ms、380ms、450ms，且无资源竞争。

- **串行执行总耗时推导**：4 个任务依次执行，累计耗时为 `120 + 260 + 380 + 450 = 1210ms`。
- **并行执行总耗时推导**：若并发上限大于等于 4，理论汇聚耗时约等于最大单项耗时 `max(120, 260, 380, 450) = 450ms`（不计协程调度开销）。
- **单点异常场景推导**：若第 4 个工具因下游拥塞卡顿且未设单调用超时，仅依赖上游 15,000ms 的整体网关超时，则整批结果将被迫等待 15,000ms，并发收益完全丧失。

为此，超时控制必须采用“单工具软超时 + 批次硬截止时间（Deadline）”两级结构。单工具超时负责及时止损并转入降级，批次截止时间则保证 Agent 整体响应不突破交互 SLA。

下面展示一个基于 `asyncio.Semaphore` 与 `asyncio.wait_for` 的有界并发执行器核心实现，确保单个工具超时或抛出异常不会取消同批次其他协程。

```python
import asyncio, time
from dataclasses import dataclass

@dataclass
class ToolCallSpec:
    index: int
    call_id: str
    name: str
    args: dict
    timeout_s: float = 2.0

async def run_single_safe(spec: ToolCallSpec, fn, sem: asyncio.Semaphore) -> dict:
    t0 = time.monotonic()
    async with sem:
        try:
            data = await asyncio.wait_for(fn(spec.args), timeout=spec.timeout_s)
            res = {"ok": True, "data": data}
        except asyncio.TimeoutError:
            res = {"ok": False, "code": "TIMEOUT"}
        except Exception as exc:
            res = {"ok": False, "code": type(exc).__name__, "msg": str(exc)[:120]}
    return {"idx": spec.index, "id": spec.call_id, "ms": int((time.monotonic() - t0) * 1000), **res}
```

该实现将所有异常吸收在单任务边界内并转为结构化字典，上层调用 `asyncio.gather` 时不会因单点失败丢失同批成功结果。

在多工具工程实践中，各类工具的延迟分布与重要级别差异较大，不宜硬编码统一超时阈值。通常借助声明式 YAML 配置按工具维度定义超时、并发额度、重试次数与依赖级别。

```yaml
batch_policy:
  max_concurrency: 6
  batch_deadline_ms: 4500
  fail_fast_on_critical: false

tools:
  get_inventory:
    criticality: required
    timeout_ms: 1500
    max_retries: 1
    retry_backoff_ms: 200
    side_effect: read_only
  get_price:
    criticality: required
    timeout_ms: 1200
    max_retries: 1
    retry_backoff_ms: 150
    side_effect: read_only
  fetch_recommendation:
    criticality: optional
    timeout_ms: 800
    max_retries: 0
    side_effect: read_only
```

配置中的 `criticality` 与 `side_effect` 字段为后续的部分失败决策与重试安全校验提供了元数据基础。

## 三、部分失败分类模型与降级决策机制

并行工具调用中最常见的状态既不是全成功，也不是全失败，而是“部分成功、部分失败”的混合态。若对所有失败一刀切地中止会话，会显著拉低任务完成率；反之，若盲目吞掉错误，模型可能基于残缺信息编造结论。

### 3.1 四类工具失败语义界定

建立清晰的部分失败分类体系，有助于调度器判断应当即时重试、静默降级还是将精确错误信息交还模型进行参数修正。常见失败可按根因划分为四类：

- **瞬时传输与资源受限类**：包括连接超时、读取超时、TCP 重置以及 HTTP `429` / `503` 限流。此类错误通常具备可恢复性，可在预算允许的剩余截止时间内进行有限次退避重试。
- **模型入参契约违背类**：包括 JSON 反序列化失败、必填字段缺失、枚举值越界或类型不匹配（HTTP `400` / `422`）。重试无法修复此类问题，必须将清晰的参数校验摘要回传给模型，促使其在下一轮修正参数。
- **权限与业务前置条件类**：包括鉴权失效（`401`/`403`）、目标资源不存在（`404`）或业务状态不允许操作（`409`）。此类失败同样不可盲目重试，需如实告知模型当前缺失的权限或状态冲突。
- **执行器内部与输出异常类**：包括下游服务 `500` 内部错误、响应体过大截断或非结构化异常。此类错误应进行脱敏摘要，禁止将完整堆栈直接注入模型上下文。

下表汇总了五种典型失败场景在重试判定、降级处理与批次阻断维度上的工程规范对比：

| 失败类型 | 典型信号 | 是否允许自动重试 | 汇聚层降级动作 | 回传模型内容要点 | 是否阻断整批汇聚 |
| --- | --- | --- | --- | --- | --- |
| 瞬时网络超时 | `TimeoutError` / `504` | 仅只读工具允许 1 次 | 超出预算则转错误封装 | 标注超时阈值与未获取字段 | 仅关键依赖可配置阻断 |
| 下游触发限流 | HTTP `429` / 限流码 | 在剩余截止时间内退避 | 降级为缓存快照或提示稍后 | 附带建议重试窗口 `retry_after` | 否，保留同批成功结果 |
| 参数契约校验失败 | `ValidationError` / `400` | 禁止重试 | 直接封装字段级校验提示 | 返回缺失字段名与期望类型 | 否，交由模型下轮纠偏 |
| 权限或资源缺失 | HTTP `403` / `404` | 禁止重试 | 标记不可访问状态 | 说明资源不可用及原因码 | 否，禁止模型猜测数据 |
| 内部错误或超长截断 | HTTP `500` / 长度越界 | 只读工具最多 1 次 | 脱敏错误码或保留头部摘要 | 声明数据已截断与总条目数 | 否，维持会话连续性 |

### 3.2 关键依赖与可选依赖分离

并非批次中所有工具对最终答复都具有同等权重。例如在电商导购或运维诊断 Agent 中，库存与订单状态查询属于关键依赖（`required`），而相似商品推荐或历史趋势补充属于可选依赖（`optional`）。

当可选依赖部分失败时，汇聚层标注 `status: "degraded"` 并正常回填，模型依据其余结果生成答复并客观说明该补充信息暂不可用。

当关键依赖失败且无缓存时，汇聚层附带 `missing_required_data: true` 标签，约束模型不得臆造关键数值，而应转向澄清或降级应答。

下面的 Python 代码实现了统一的结果信封（Envelope）与异常分类逻辑。

```python
from dataclasses import dataclass
from enum import Enum

class ErrorClass(str, Enum):
    TRANSIENT = "transient"
    INVALID_ARGS = "invalid_args"
    AUTH = "auth_or_not_found"
    INTERNAL = "internal"

@dataclass
class ToolEnvelope:
    index: int
    call_id: str
    name: str
    status: str
    criticality: str
    payload: dict
    err: str | None = None

def classify_error(code: str, http: int | None = None) -> tuple:
    if code == "TIMEOUT" or http in (429, 502, 503, 504):
        return ErrorClass.TRANSIENT, True
    if http in (400, 422) or code == "ValidationError":
        return ErrorClass.INVALID_ARGS, False
    if http in (401, 403, 404):
        return ErrorClass.AUTH, False
    return ErrorClass.INTERNAL, False
```

通过将底层异常统一收敛为有限枚举，上层汇聚器与提示词契约只需面向稳定字段协作，大幅降低了长尾异常对推理稳定性的冲击。

## 四、工具结果回填的顺序一致性保障

在并行执行模式下，各工具的完成时刻受网络抖动、下游负载与缓存命中率影响，几乎必然呈现乱序返回。若汇聚层直接按“先完成先追加”的方式组装消息列表，会引发协议兼容性与模型注意力分布的双重隐患。

### 4.1 协议映射与索引槽位绑定

多数模型 API 要求：紧随 `assistant(tool_calls)` 之后的一组 `tool` 消息，必须完整覆盖全部 `call_id`，且严格引擎还会校验其排列顺序与 `tool_calls` 一致。

最稳健的做法是**槽位预分配（Slot Pre-allocation）**：分发任务前依据 `enumerate(tool_calls)` 分配固定索引 `0 .. N-1`，并初始化定长数组 `slots = [None] * N`。

协程完成后不向共享列表 `append`，而是按 `index` 写入 `slots[index]`。并发结束后线性遍历 `slots`；因硬截止被取消的空槽位，自动补填 `BATCH_DEADLINE_EXCEEDED` 占位错误。

下面的定长槽位汇聚器实现可确保无论协程以何种顺序完成或超时，最终消息数组始终与原始调用顺序逐一对齐。

```python
import json

def merge_ordered_results(specs: list[ToolCallSpec], raw: list[dict]) -> list[dict]:
    slots: list = [None] * len(specs)
    for item in raw:
        idx = item.get("idx")
        if type(idx) is int and 0 <= idx < len(specs):
            slots[idx] = item

    msgs = []
    for sp, r in zip(specs, slots):
        if r is None:
            body = {"status": "error", "code": "BATCH_DEADLINE_EXCEEDED"}
        elif r.get("ok"):
            body = {"status": "ok", "data": r["data"]}
        else:
            body = {"status": "error", "code": r.get("code", "UNKNOWN")}
        body["tool"] = sp.name
        msgs.append({"role": "tool", "tool_call_id": sp.call_id, "content": json.dumps(body, ensure_ascii=False)})
    return msgs
```

该结构天然消除了竞态写入导致的下标错位，并且将“缺槽补齐”与“顺序归一化”收敛在单一纯函数中，便于开展确定性单元测试。

### 4.2 上下文漂移与确定性排序

即使下游推理网关放宽了对 `tool` 消息排列顺序的语法校验，保持顺序一致性依然具有两项关键价值：

1. **降低位置偏差带来的推理漂移**：大语言模型对长上下文中不同位置的信息敏感度并不均匀。如果两次相同工具调用因网络波动导致结果排列顺序互换，即使内容完全一致，模型生成结论的稳定性也会下降。
2. **提升前缀 KV Cache 复用率**：当系统启用多轮对话缓存或重放评估时，固定的槽位排序能够确保历史上下文序列在字节层面保持稳定，避免无意义的缓存失效。

不同业务场景下常见的三种汇聚排序方案各有边界，对比如下表所示：

| 汇聚排序方案 | 协议严格兼容性 | 上下文与缓存确定性 | 首批结果可见延迟 | 实现与排障复杂度 | 典型适用场景 |
| --- | --- | --- | --- | --- | --- |
| 原始 `tool_calls` 槽位对齐 | 高，兼容全部主流接口 | 高，顺序与输入严格绑定 | 等于批次最慢非超时项 | 低，定长数组易验证 | 绝大多数标准并行工具调用 |
| 按完成时间动态追加 | 中，部分网关校验不通过 | 低，受网络抖动随机影响 | 理论最低，可流式观察 | 中，日志复现困难 | 仅限内部非标准流式展示面板 |
| 依赖 DAG 拓扑分层排序 | 高，层内保持原始下标 | 高，由静态依赖图唯一决定 | 介于串行与全并行之间 | 高，需维护图解析器 | 工具间存在显式读写依赖的复杂编排 |

对于绝大多数由单轮模型输出的独立并行 `tool_calls`，原始下标槽位对齐是综合成本最低、兼容性最高的默认选型；仅当工具调用之间存在跨步骤因果依赖时，才引入 DAG 拓扑分层。

## 五、重试幂等性与副作用隔离控制路径

并发汇聚与自动重试结合后，最危险的隐患在于副作用重复触发。若未对只读操作与写操作进行显式隔离，单次局部超时后的重试或会话恢复重放，都可能使外部系统产生不可逆的数据不一致。

### 5.1 只读查询与写操作边界

工具注册表（Tool Registry）在声明每个工具的 Schema 时，应当强制要求标注副作用属性，通常细分为三个等级：

- **`read_only`（纯只读）**：如文档检索、天气查询、库存读取。此类工具无外部状态变更，可自由并发，并在瞬时错误下安全自动重试。
- **`idempotent_write`（幂等写）**：如基于唯一业务单号的设置标签、更新配置或带幂等键的创建草稿。此类工具允许并发执行，但在重试时必须携带同一幂等令牌。
- **`non_idempotent_write`（非幂等写）**：如发送外部邮件、触发扣款、追加不可撤回消息。此类工具禁止自动重试；当同一轮次同时包含非幂等写工具与其他工具时，调度器应将其降级为串行确认或独立审批阶段执行。

通过在调度器入口拦截 `non_idempotent_write` 的自动重试权限，可以从机制上阻断“超时未知状态引发双写”的经典分布式陷阱。

### 5.2 幂等键生成与状态持久化

对于允许重试的 `idempotent_write` 或高成本计费工具，调度层需要维护一张轻量级工具调用账本（Tool Call Ledger），在执行前记录状态并在完成后落盘结果摘要。

幂等键按 `SHA-256(session_id + turn_id + tool_name + canonical_json(args))` 生成，参数序列化须开启 `sort_keys=True` 消除键序差异。

当同轮次因上游超时重放时，调度器命中账本已完成记录即可直接复用历史结果，避免重复调用外部写接口。

下面的 SQL 定义了一张适用于 PostgreSQL 或 MySQL 的工具调用幂等账本表结构，通过唯一约束保障并发竞争下的单次生效语义。

```sql
CREATE TABLE agent_tool_call_ledger (
    id              BIGSERIAL PRIMARY KEY,
    trace_id        VARCHAR(64) NOT NULL,
    turn_id         INT NOT NULL,
    tool_call_id    VARCHAR(64) NOT NULL,
    tool_name       VARCHAR(128) NOT NULL,
    idempotency_key CHAR(64) NOT NULL,
    status          VARCHAR(16) NOT NULL, -- pending | succeeded | failed
    error_class     VARCHAR(32),
    result_json     TEXT,
    duration_ms     INT NOT NULL DEFAULT 0,
    created_at      TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at      TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT uk_tool_idempotency UNIQUE (idempotency_key),
    CONSTRAINT uk_trace_call UNIQUE (trace_id, turn_id, tool_call_id)
);
```

在多实例水平扩展部署中，数据库唯一索引 `uk_tool_idempotency` 承担了跨节点分布式锁与状态判重的双重职责，同时 `trace_id + turn_id + tool_call_id` 索引也为事后审计与顺序回放提供了精确检索入口。

## 六、汇聚结果裁剪与上下文预算分配

并行调用一次可能同时拉回多个接口的完整 JSON 响应。若 5 个工具各自返回数万字符的原始数据，直接拼接回填极易撑爆模型上下文窗口，甚至淹没系统提示词与近期对话意图，引发严重的信息遗忘。

### 6.1 动态字符预算按权重分配

结果汇聚层不应采用“先到先占满、后到全丢弃”的粗放截断方式，因为那样会导致排在数组末尾的关键工具内容完全丢失。合理的做法是为单轮工具汇聚设置总预算上限，并根据槽位状态与工具权重进行动态配额分配。

以下用一组假设输入进行预算分配推导演示：假设单轮所有 `tool` 消息的总预算上限设定为 4,000 Tokens，本轮共发起 4 个并行工具调用，结果如下：

1. 工具 0（`required`，权重 3）成功返回，原始长度 2,800 Tokens。
2. 工具 1（`required`，权重 3）成功返回，原始长度 1,900 Tokens。
3. 工具 2（`optional`，权重 1）成功返回，原始长度 2,200 Tokens。
4. 工具 3（`optional`，权重 1）执行超时失败，结构化错误信封仅需 100 Tokens。

按动态规则先扣除失败槽位开销（100 Tokens），剩余预算为 `4,000 - 100 = 3,900` Tokens。再按成功工具权重和 `3 + 3 + 1 = 7` 比例分配：工具 0 与工具 1 各约 `1,671` Tokens，工具 2 约 `557` Tokens。

如果某个工具原始返回长度小于其分得配额，其未用完的余量可自动回流给其余超长工具做二次分配。这种水填充（Water-filling）式预算策略既避免了预算浪费，又保障了每个成功槽位都能保留核心信息。

### 6.2 失败摘要格式化与引用保真

当某个工具发生部分失败或结果触发预算裁剪时，回填给模型的文本格式必须具备自解释能力。仅仅返回空字符串或模糊的 `"error"`，往往会诱发模型自行补全不存在的数据。

推荐在汇聚输出中显式声明状态码、是否可重试、裁剪比例及原始数据引用标识（如外部存储键 `artifact_ref`），使模型能够准确识别信息边界。以下为标准化的部分失败与裁剪提示模板示例：

```text
{
  "tool": "get_price",
  "status": "error",
  "criticality": "required",
  "error_class": "transient",
  "code": "TIMEOUT",
  "retryable": true,
  "hint": "下游价格接口在 1200ms 阈值内未返回结果。禁止估算或虚构具体价格，应告知当前价格暂不可用并建议稍后重试。",
  "truncation": {
    "applied": false,
    "retained_chars": 0,
    "original_chars": 0
  }
}
```

对于被裁剪的长文本，应在 JSON 结构或列表条目边界切分，避免截断在半个键名或 UTF-8 多字节字符中间，并附带 `retained_items / total_items` 计数。

## 七、可观测性指标追踪与故障复现验证

并行工具汇聚横跨异步调度、外部网络与上下文组装，任意环节退化都会表现为“回复质量变差”或“延迟毛刺”。建立细粒度可观测体系与确定性故障注入测试，是稳定运行的关键。

### 7.1 批次元数据与尾延迟归因

在 OpenTelemetry 追踪中，可为单次扇出建父 Span（`agent.tool_batch`），为各工具建子 Span（`agent.tool_call`），并打标 `batch_size`、`slot_index`、`criticality`、`retry_count` 与 `error_class`。

通过对比父级耗时与子级最大耗时（`batch_duration - max(child_duration)`），可快速区分延迟瓶颈源自外部慢响应，还是调度层排队或序列化阻塞。

下表列出了并行工具汇聚模块的核心监控指标与假设演示告警阈值（实际阈值需结合具体业务 SLA 校准）：

| 指标名称 | 统计口径与含义 | 假设演示告警阈值 | 主要定位的问题方向 |
| --- | --- | --- | --- |
| `tool_batch_partial_fail_rate` | 含至少 1 个失败槽位的批次占比 | 连续 5 分钟高于 8% | 下游局部不稳定或单工具超时过紧 |
| `tool_slot_timeout_ratio` | 单工具超时次数占总调用次数比例 | 单工具连续 5 分钟高于 5% | 目标接口性能退化或连接池耗尽 |
| `tool_order_mismatch_total` | 汇聚输出与原始 `tool_calls` 顺序不一致次数 | 严格为 0，大于 0 即告警 | 槽位索引映射缺陷或并发竞态漏洞 |
| `tool_idempotency_hit_rate` | 幂等账本命中并跳过重复执行的比例 | 突发高于 15% 时关注 | 上游重试风暴或网关超时配置错配 |
| `tool_context_truncation_rate` | 触发预算裁剪的工具结果占比 | 连续 10 分钟高于 20% | 工具返回字段冗余或预算配额过低 |

### 7.2 故障注入与确定性回归验证

异步并发与部分失败逻辑极难依靠人工抽检覆盖所有竞态分支，必须在持续集成阶段引入确定性故障注入测试。通过可控的 Mock 工具延时器，人为构造“后发先至”、“单项超时”、“429 限流重试后成功”以及“批次硬截止强制取消”四类核心场景。

在回归验证中，断言清单应当覆盖四项核心不变量：输出数组长度恒等于输入 `tool_calls` 长度、每条消息的 `tool_call_id` 与原始下标完全一致、非幂等写操作在异常路径下的调用计数不超过 1、以及所有回填内容均为合法 UTF-8 JSON 字符串。

以下命令示例展示了如何在本地测试环境中通过环境变量注入随机逆序延迟与单点超时，批量运行顺序一致性与部分失败回归用例：

```bash
# 启用故障注入模式：槽位 1 模拟超时，槽位 0 与槽位 2 采用逆序延迟返回
export AGENT_TEST_REVERSE_LATENCY_MS="400,2500,80"
export AGENT_TEST_FAIL_SLOTS="1:TIMEOUT"
export AGENT_TEST_BATCH_DEADLINE_MS="1500"

pytest tests/test_parallel_tool_merge.py \
  -k "test_order_preservation or test_partial_failure or test_idempotency" \
  --count=20 -q --tb=short
```

通过重复执行（如 `--count=20`）配合逆序延迟注入，能够在毫秒级耗时内暴露未加槽位绑定的乱序隐患与协程取消泄漏问题。

## 八、核心设计要点总结与上线检查清单

Agent 并行工具调用的结果汇聚本质上是一个微型分布式扇出-扇入协调器，其设计核心在于协议契约、失败语义、顺序确定性与副作用边界的约束。

### 8.1 架构取舍核心要点回顾

- **异常隔离优先于快速失败**：在单工具边界捕获超时与异常并转为标准信封，避免非关键工具拖垮同批已完成的并行结果。
- **槽位预分配保证顺序一致**：按原始 `tool_calls` 下标分配定长槽位并线性输出，满足协议校验并保持上下文确定性。
- **副作用分级约束自动重试**：隔离只读、幂等写与非幂等写工具，借助持久化幂等账本消除重试与重放双写风险。
- **按权重水填充分配预算**：为错误信封预留固定配额，按工具关键级别分配剩余预算并在结构边界安全裁剪。

### 8.2 生产上线前静态检查清单

投入生产前，需逐项完成以下静态与自动化核查：

1. **协议完整性**：无论出现超时、异常还是批次取消，回填的 `tool` 消息数量与 `tool_call_id` 顺序均须与上游 `tool_calls` 一一对应。
2. **两级超时配置**：所有工具均须配置单调用超时上限，且单调用超时加最大重试退避总时长须小于批次硬截止时间。
3. **并发度对齐**：调度器 `max_concurrency` 须小于下游连接池最大连接数，避免并发扇出反噬引发连接饥饿。
4. **失败防幻觉**：关键依赖失败时，回填信封须明确包含不可用状态与禁止臆造提示，且剥离敏感堆栈。
5. **幂等账本校验**：所有 `non_idempotent_write` 工具须关闭自动重试，`idempotent_write` 工具须接入唯一索引账本。
6. **告警与回归**：`tool_order_mismatch_total` 等核心指标须接入告警，逆序延迟与部分失败回归测试在 CI 中稳定通过。
