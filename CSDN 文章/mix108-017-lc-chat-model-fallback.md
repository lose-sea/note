# LangChain with_fallbacks 多模型降级解析：异常白名单与流式切换限制

> 在大模型推理服务中，单一模型接口不可避免地面临限流、超时与上游节点波动。LangChain Expression Language（LCEL）提供 `with_fallbacks` 机制构建主备切换链路，但在异常范围界定、上下文传递与流式输出场景中存在明确边界，需要结合重试分层、异常白名单与协议补偿进行系统设计。

## 一、多模型降级架构与核心机制定位

生产级大模型应用通常同时面对网络抖动、算力配额耗尽以及服务端临时过载等不确定性。依赖单一模型端点时，任何上游异常都会直接传导为业务请求失败。通过多模型降级机制将请求按优先级路由至备用模型，是保障推理链路可用性的核心手段。

### 1.1 单模型链路的常见故障类型

大模型调用链路的故障可以按持续时间与可恢复性划分为瞬态错误、配额阻断与契约异常三类。瞬态错误包括连接重置、网关 502 响应以及短时请求超时，这类故障往往在数秒内自行恢复。

配额阻断典型表现为 HTTP 429 限流或并发槽位耗尽，单靠短间隔重试容易触发更严厉的退避惩罚。契约异常则源于请求体超长、鉴权密钥失效或输出结构校验失败，此类错误在同一参数下无法通过切换同构模型消除。

### 1.2 降级包装器的执行模型定位

在 `langchain_core.runnables.fallbacks` 模块中，`with_fallbacks` 方法会将当前 `Runnable` 实例及其备用链路封装为 `RunnableWithFallbacks` 对象。该对象本身依然遵循标准 `Runnable` 协议，支持同步、异步、批处理与流式调用接口。

执行过程中，调度器按顺序遍历主模型与备用列表。只要主模型返回有效输出，后续备用节点不会产生任何网络调用开销；仅当主节点抛出符合条件的异常时，控制流才顺延至下一顺位候选节点。

```mermaid
flowchart TD
    A["输入请求 (Input)"] --> B["主模型链路 (with_retry)"]
    B -->|"调用成功"| C["返回正常输出"]
    B -->|"抛出异常"| D{"异常在 exceptions_to_handle 内?"}
    D -->|"否"| E["直接向上抛出异常"]
    D -->|"是"| F{"存在下一备用模型?"}
    F -->|"是"| G["切换备用模型执行"]
    G -->|"成功"| C
    G -->|"失败"| F
    F -->|"否"| H["抛出最终异常"]
```

### 1.3 重试与降级的协同顺序设计

重试包装器 `RunnableRetry`（由 `with_retry` 创建）与降级包装器 `RunnableWithFallbacks` 属于正交能力，组合顺序直接影响请求延迟与容错效率。合理的结构是在内层为单个模型配置有限次数的瞬态重试，再由外层 `with_fallbacks` 负责跨模型切换。

如果将顺序颠倒，即先组装降级链再对外层整体启用重试，单次故障会导致主备整条链路被重复执行多轮。这不仅成倍放大尾部延迟，还可能在备用链路已经成功接管前消耗完整个网关的请求超时预算。

## 二、异常白名单过滤与穿透边界设计

`with_fallbacks` 方法签名中包含关键参数 `exceptions_to_handle`，其默认值为 `(Exception,)`。直接沿用默认配置虽然开发成本最低，但在实际工程运行中极易掩盖致命错误并放大无效调用。

### 2.1 默认异常捕获范围的隐患

当 `exceptions_to_handle` 保持为 `(Exception,)` 时，几乎所有非系统退出类的 Python 异常都会触发降级。例如上游传入了格式错误的字典键名、提示词模板渲染抛出 `KeyError`，或者配置了无效的 API 密钥引发 `AuthenticationError`。

上述错误属于确定性逻辑缺陷或配置事故，切换至备用模型后仍会再次失败甚至产生额外计费。更严重的是，业务层设置的输入校验规则若抛出 `ValueError` 并被降级包装器静默吞没，系统会将非法请求错误地路由给兜底模型，导致故障排查链路失真。

### 2.2 精确配置可降级异常元组

工程实践中应当显式收窄 `exceptions_to_handle` 的类型元组，仅允许网络层、传输层与服务端容量相关的可恢复异常触发切换。常见白名单成员包括标准库 `TimeoutError`，以及底层 SDK 抛出的连接超时、限流与服务端 5xx 异常类。

下表对比了常见异常类别在白名单策略中的处理定位与设计依据。

| 异常类别 | 典型代表 | 触发原因 | 建议处理策略 |
| --- | --- | --- | --- |
| 传输超时 | TimeoutError、APITimeoutError | 链路拥塞或首包等待超时 | 先短重试 1 次再触发降级 |
| 速率限制 | RateLimitError (HTTP 429) | 令牌桶或并发配额耗尽 | 立即降级至异构备用厂商 |
| 服务端故障 | InternalServerError (HTTP 503) | 上游推理节点过载或重启 | 加入异常白名单直接降级 |
| 鉴权失效 | AuthenticationError (HTTP 401) | API 密钥过期或权限不足 | 排除出白名单立即穿透告警 |
| 参数非法 | BadRequestError、ValidationError | 上下文超长或 Schema 不合规 | 排除出白名单并终止链路 |

### 2.3 业务校验异常与穿透处理

对于不属于白名单的异常，框架会跳过所有备用节点并立即向调用方抛出。这种“快速穿透”机制确保了提示词注入拦截、输入长度截断告警以及序列化异常能够第一时间暴露在业务日志中。

在同时使用 `with_retry` 与 `with_fallbacks` 时，两者的异常集合也应遵循包含或互补关系。通常令重试白名单仅覆盖瞬态连接中断与 502 错误，而降级白名单在此基础上额外包含 `RateLimitError`，避免在限流状态下原地重试浪费时间窗口。

```python
from langchain_core.runnables import RunnableLambda

class TransientRateLimitError(RuntimeError):
    pass

class InvalidInputSchemaError(ValueError):
    pass

def primary_call(payload: dict) -> str:
    if payload.get("bad_schema"):
        raise InvalidInputSchemaError("invalid field")
    raise TransientRateLimitError("429 quota exceeded")

def backup_call(payload: dict) -> str:
    return f"backup_ok:{payload['query']}"

primary = RunnableLambda(primary_call).with_retry(
    retry_if_exception_type=(TimeoutError,),
    stop_after_attempt=2,
)
chain = primary.with_fallbacks(
    [RunnableLambda(backup_call)],
    exceptions_to_handle=(TransientRateLimitError, TimeoutError),
)
```

## 三、异常上下文注入与提示词动态适配

默认情况下，主模型失败后备用模型会接收到与主模型完全一致的原始输入。然而在部分降级场景中，备用节点需要感知主节点失败的具体原因，以便动态调整生成策略或输出结构化的降级说明。

### 3.1 异常透传键的作用与前提

`with_fallbacks` 提供了 `exception_key` 参数，默认值为 `None`。当将其配置为非空字符串（例如 `"fallback_error"`）时，调度器在捕获白名单异常后会复制原始输入字典，并将异常实例注入该指定键名后传入备用 `Runnable`。

使用 `exception_key` 存在严格的输入契约限制：调用链路接收的输入对象必须是 `dict` 类型。如果直接向接受纯字符串或消息列表的 `ChatModel` 传递 `exception_key`，运行时会因为无法向非字典对象写入键值对而抛出 `TypeError`。

### 3.2 备用链路的上下文消费方式

当备用链路由字典驱动时，前置的提示词模板或转换函数可以读取 `exception_key` 对应的异常对象，提取异常类名与精简状态码。据此，系统能够为备用模型附加约束指令，例如在主模型因输出解析失败降级时提示备用模型严格遵循 JSON 格式。

需要注意的是，应当避免将底层异常的完整堆栈字符串直接拼入给用户的提示词或响应内容中。异常对象中可能携带内部服务端点地址或密钥片段，适配层仅应提取受控的错误类别枚举作为分支判断依据。

```python
from langchain_core.runnables import RunnableLambda

def build_backup_prompt(data: dict) -> str:
    err = data.get("last_error")
    err_name = type(err).__name__ if err else "Unknown"
    return f"[降级原因:{err_name}] 回答问题:{data['question']}"

def unstable_primary(data: dict) -> str:
    raise TimeoutError("primary gateway timeout")

safe_backup = RunnableLambda(build_backup_prompt) | RunnableLambda(
    lambda prompt: f"fallback_answer({prompt})"
)
chain = RunnableLambda(unstable_primary).with_fallbacks(
    [safe_backup],
    exceptions_to_handle=(TimeoutError,),
    exception_key="last_error",
)
```

### 3.3 多阶降级中的键冲突规避

在存在三层及以上模型梯度（例如主模型、次级云端模型、本地兜底模型）的链路中，若采用嵌套调用 `with_fallbacks` 的方式组装链条，各层之间容易产生 `exception_key` 命名冲突。如果内外层使用相同的键名，内层写入的异常会被外层覆盖。

更规范的组织方式有两种：其一是在单次 `with_fallbacks([backup_1, backup_2], exception_key="err")` 调用中平铺传入所有备用节点；其二是确需分层配置独立异常白名单时，为每层分配带层级标识的独立键名，如 `"tier1_err"` 与 `"tier2_err"`。

## 四、流式输出切换限制与首块缓冲方案

流式输出（`stream` 与 `astream`）是交互式对话应用降低首字延迟（TTFT）的核心手段。但在结合 `with_fallbacks` 使用时，流式机制存在一个关键的生命周期约束，若忽略该限制会导致流式中断无法降级。

### 4.1 流式迭代器的两阶段生命周期

调用 `RunnableWithFallbacks.stream()` 时，内部执行分为两个阶段：初始化建连与首块产出阶段、以及后续分块持续迭代阶段。在第一阶段，迭代器尝试从主模型获取首个输出分块（Chunk）。

如果在连接建立、TLS 握手、请求头校验或等待首个令牌返回期间抛出白名单内的异常，此时尚未向外部消费方吐出任何数据。`RunnableWithFallbacks` 会捕获该异常，销毁失效迭代器，并无缝切换至备用模型的 `.stream()` 方法继续迭代。

### 4.2 首块产出后的中断不可逆性

一旦主模型成功吐出第一个有效 Chunk，调用方（如 SSE 网关或前端渲染器）已经开始接收并展示文本流。从这一刻起，流式生命周期进入第二阶段，状态转变为“已部分提交”。

如果在输出到第 20 个令牌时发生网络断连、上游超时或内容审核中断，`RunnableWithFallbacks` **不会**再触发备用模型切换，而是直接将异常抛出给外层。其根本原因在于，系统无法撤销已经发送至客户端的半截文本，若重新从备用模型从头生成，会导致前端内容出现语义拼接错乱。

| 调用方式 | 触发降级的时间窗口 | 首块/部分成功后的异常处理 | 适用场景建议 |
| --- | --- | --- | --- |
| `invoke` / `ainvoke` | 整次请求完成前任意阶段 | 完整回滚并切换备用模型 | 后台任务、结构化抽取、离线摘要 |
| `stream` / `astream` | 仅限首个 Chunk 产出前 | 已产出分块时直接抛出异常 | 实时对话展示（需配合前端错误态） |
| `batch` / `abatch` | 单条元素各自独立判定 | 失败项单独降级，不影响其余项 | 批量文档标注、并发评测任务 |

### 4.3 首块预探测与协议层补偿

针对长文本流式生成中可能出现的早期断流问题，可以在服务网关层引入微小的首块预缓冲策略。即不立即将首个空元信息包下发给前端，而是等待累积 1 至 2 个有效文本令牌确认上游解码器已进入稳定输出状态后，再开启 SSE 推送。

对于首块之后的流中途断连，则必须依赖应用层协议补偿。服务端在捕获迭代异常后向前端发送受控的 `error` 事件帧，由客户端保留已渲染前缀或触发带上下文前缀的续写请求，而不是依赖 `with_fallbacks` 自动兜底。

```python
from typing import Iterator
from langchain_core.runnables import RunnableLambda

def flaky_stream(query: str) -> Iterator[str]:
    yield "已输出的首个词元，"
    raise ConnectionResetError("mid-stream reset")

def stream_with_guard(chain, query: str) -> Iterator[str]:
    emitted = False
    try:
        for chunk in chain.stream(query):
            if chunk:
                emitted = True
                yield chunk
    except Exception as exc:
        if not emitted:
            yield "[错误] 首包建立失败"
        else:
            yield f"\n[中断:{type(exc).__name__}]"
```

## 五、并发批处理与异构模型契约对齐

在离线文档解析或大规模评测任务中，通常使用 `batch` 与 `abatch` 并发处理大量请求。同时，主备模型往往来自不同厂商或属于不同参数规模，若缺乏统一的契约对齐层，降级后的输出将破坏下游解析逻辑。

### 5.1 批处理模式的单条独立降级

当对 `RunnableWithFallbacks` 调用 `batch(inputs)` 或 `await abatch(inputs)` 时，框架内部通过线程池或 `asyncio.gather` 并发分发每条输入。关键特性在于，降级判定是以单个输入元素为粒度独立进行的。

假设批量列表包含 10 条数据，其中第 3 条因主模型限流触发降级，仅第 3 条会路由至备用模型，其余 9 条仍由主模型高速完成。如果某条输入在主模型与所有备用模型上均告失败，传入 `return_exceptions=True` 可将该位置的结果替换为异常对象，避免单条坏数据拖垮整批任务。

```python
import asyncio
from langchain_core.runnables import RunnableLambda

def primary_item(x: int) -> str:
    if x == 2:
        raise TimeoutError("item timeout")
    return f"p:{x}"

def backup_item(x: int) -> str:
    if x == 3:
        raise RuntimeError("backup fail")
    return f"b:{x}"

batch_chain = RunnableLambda(primary_item).with_fallbacks(
    [RunnableLambda(backup_item)],
    exceptions_to_handle=(TimeoutError,),
)

async def run_batch() -> list:
    return await batch_chain.abatch(
        [1, 2, 3],
        config={"max_concurrency": 4},
        return_exceptions=True,
    )
```

### 5.2 主备模型参数与输出对齐

主模型与备用模型在能力边界和响应结构上常存在显著差异。例如主模型支持原生工具调用（Tool Calling）与严格 JSON Schema 输出，而轻量级备用模型可能仅支持提示词约束下的纯文本 JSON 生成。

构建降级链时，应当将输出解析器绑定在每个独立的模型节点之后，或者在降级包装器外层接入统一的标准化转换器。这样可以确保无论最终由哪一级模型返回结果，下游节点接收到的都是类型一致的 Pydantic 对象或标准消息结构。

### 5.3 异构厂商配额与超时预算

主备节点应当优先选择跨云厂商或跨可用区部署的异构模型，避免主备共享同一张推理网关或同一账号下的全局 TPM 配额池。若主模型因账号级并发打满触发 429，同账号的同系列模型往往也会同步限流。

下方的声明式配置片段演示了一组包含跨厂商路由与单阶段超时预算的策略定义（其中超时与并发数值为架构配置示例输入）。

```yaml
fallback_policy:
  chain_name: "qa_synthesis_v1"
  exceptions_to_handle:
    - "TimeoutError"
    - "RateLimitError"
    - "APIConnectionError"
  tiers:
    - role: "primary"
      provider: "vendor_a"
      model: "model-flagship"
      timeout_seconds: 8.0
      max_retries: 1
    - role: "secondary"
      provider: "vendor_b"
      model: "model-balanced"
      timeout_seconds: 10.0
      max_retries: 0
    - role: "local_guard"
      provider: "self_hosted"
      model: "model-compact-7b"
      timeout_seconds: 6.0
      max_retries: 0
```

## 六、降级延迟推导与容量冗余预算模型

引入多层重试与降级机制后，系统的可用性上限得以提升，但最坏情况下的请求耗时与备用节点并发压力也会随之改变。在系统上线前，需要基于假设输入完成延迟上界与冗余容量的定量推导。

### 6.1 串联超时叠加的边界估算

当链路同时配置了主节点重试与多级降级时，单次请求的最坏总延迟等于各阶段超时时间与退避等待时间之和。为演示推导过程，设定如下假设输入参数：主模型单次调用超时为 `8s`，重试次数为 `1`（即最多尝试 2 次，退避间隔 `1s`），一级备用模型超时为 `10s`，二级本地兜底超时为 `6s`。

在该假设输入下，主阶段耗尽预算需要 `8 + 1 + 8 = 17s`。若随后依次经过一级备用失败并最终在二级兜底返回，理论最坏响应耗时上界达到 `17 + 10 + 6 = 33s`。

如果业务网关（如 Nginx 或 API Gateway）的全局读超时设置为 `20s`，请求将在进入一级备用阶段后被网关提前掐断。因此，上游网关超时阈值必须严格大于链路各阶段预算总和，或主动缩减单层重试次数。

### 6.2 假设参数下的并发容量推导

备用模型平时处于低负载状态，但在主模型发生大面积降级时，备用节点会瞬间承接突发流量。假设目标业务系统稳定峰值流量为 `60 QPS`，正常情况下假设降级触发比例为 `2%`，此时备用模型仅需承担 `1.2 QPS` 的日常流量。

当主模型完全不可用导致触发比例跃升至 `100%` 时，假设备用模型单次推理平均耗时为 `2.5s`。依据排队论中的利特尔法则推导，备用节点需要瞬间提供的并发槽位数为 `60 * 2.5 = 150` 个并发连接。如果备用厂商分配的并发上限仅配置为 `30`，大量请求将在排队等待中再次超时，从而引发级联雪崩。

| 链路策略组合（基于假设参数） | 正常延迟估算 | 最坏延迟上界 | 备用节点突发并发需求 | 核心风险点 |
| --- | --- | --- | --- | --- |
| 单模型无降级 (`8s` 超时) | 1.5s | 8.0s | 0 | 主节点波动即全部报错 |
| 主(`8s`×2+`1s`) + 备1(`10s`) | 1.5s | 27.0s | 按 `100%` 故障流量估算 | 容易击穿 `20s` 网关读超时 |
| 主(`6s`×1) + 备1(`8s`) + 兜底(`4s`) | 1.5s | 18.0s | 需预留全量峰值并发池 | 兜底节点语义质量需可接受 |
| 熔断直连备1 (`8s` 超时) | 2.5s | 8.0s | 持续满载运行 | 消除主节点无效等待开销 |

### 6.3 熔断阈值与快速失败保护

串联超时叠加带来的“长尾阻塞”可以通过外置熔断器进行截断。当监控窗口内主模型的失败率超过预设阈值（例如假设最近 50 次请求中连续失败率超过 `60%`）时，路由层应进入半开或熔断状态。

处于熔断期内的请求不再尝试耗时数秒的主模型探测，而是直接跳过主节点由备用模型受理。这相当于将上述推导表中的最坏延迟上界从 `27s` 压缩回备用节点自身的 `10s` 以内，同时保护上游线程池不被大量挂起请求占满。

## 七、降级链路可观测性与状态审计落地

缺乏监控的降级链路会掩盖主模型持续恶化的事实。表面上业务接口依然返回 200 状态码，但背后可能已经长时间运行在成本更高或效果更弱的备用模型上，因此必须建立完整的切换追踪体系。

### 7.1 回调处理器捕获切换轨迹

LangChain 的回调系统（`BaseCallbackHandler`）会在每次子 `Runnable` 启动与出错时触发钩子函数，并传递唯一的 `run_id` 与 `parent_run_id`。

通过为每个模型节点挂载携带节点名称标签的自定义回调，或利用 `RunnableConfig` 中的 `tags` 与 `metadata` 字段，可以准确还原单次请求的执行路径。

每次发生降级时，记录系统应当采集触发切换的原始异常类型、主节点耗时、接管成功的备用模型标识以及当前所处的调用阶段（非流式、流式首包前或批处理索引）。

```json
{
  "trace_id": "tr_9f82c1a04e",
  "chain_name": "qa_synthesis_v1",
  "call_mode": "astream",
  "stream_phase": "pre_first_chunk",
  "primary_model": "vendor_a/model-flagship",
  "fallback_model": "vendor_b/model-balanced",
  "exception_class": "RateLimitError",
  "primary_latency_ms": 420,
  "total_latency_ms": 2180,
  "fallback_succeeded": true
}
```

### 7.2 审计事件结构化落库查询

将上述结构化事件写入日志库或时序数据库后，运维与研发体系可以通过标准化查询语句评估各模型的健康度与降级成本占比。当特定异常类在短时间内急剧攀升时，可自动联动告警通道。

```sql
SELECT
    primary_model,
    fallback_model,
    exception_class,
    COUNT(*) AS switch_count,
    ROUND(AVG(primary_latency_ms), 1) AS avg_fail_ms
FROM llm_fallback_audit_logs
WHERE created_at >= NOW() - INTERVAL '1 hour'
  AND fallback_succeeded = TRUE
GROUP BY primary_model, fallback_model, exception_class
ORDER BY switch_count DESC;
```

### 7.3 离线回归测试与故障注入

降级逻辑不能等到线上真实故障发生时才首次验证其正确性。在持续集成（CI）流程中，应当利用可编程的模拟 `Runnable` 对主节点注入各类异常，系统性覆盖四类核心用例：白名单内异常是否成功切换、非白名单异常是否准确穿透、字典输入下的 `exception_key` 是否正确填充、以及流式首包产出后抛错是否符合预期边界。

```bash
pytest tests/test_model_fallback.py \
  -k "whitelist or exception_key or stream_boundary" \
  -v --tb=short
```

## 八、核心技术要点总结与上线检查清单

多模型降级不是简单的异常兜底包装，而是涉及异常分类、流式协议边界、并发配额预算与可观测性建设的链路工程。

### 8.1 架构设计与容错要点回顾

1. **分层结构清晰**：重试包装器（`with_retry`）应作用于内层单个易抖动节点，外层再通过 `with_fallbacks` 实现跨节点、跨厂商切换，避免整链重复重试。
2. **严格异常白名单**：始终显式指定 `exceptions_to_handle`，只接纳超时、限流与服务端 5xx 异常，坚决放行鉴权错误、参数校验错误与业务约束异常。
3. **流式边界认知**：`stream` 与 `astream` 仅支持在首个有效分块产出之前切换备用节点；首块产出后的流中断必须依靠网关预缓冲或应用层断点补偿协议兜底。
4. **超时与容量联动**：网关全局超时阈值必须留足主节点重试与备用节点执行的串联总和，同时确保备用厂商配额足以承接极端情况下的全量突发并发。

### 8.2 上线前配置核验检查清单

- [ ] **异常白名单核验**：确认未将 `exceptions_to_handle` 留空为默认 `(Exception,)`，且已覆盖底层 SDK 的限流与超时异常类。
- [ ] **透传键契约检查**：若启用了 `exception_key`，确认链路入口输入为字典格式，且多层嵌套降级未发生键名覆盖。
- [ ] **异构输出一致性**：确认主备模型之后均挂载了统一的输出解析器或格式标准化适配器，返回数据结构完全等价。
- [ ] **流式异常前端联调**：确认流式接口在首块产出后遇到服务端报错时，能够下发规范的错误事件帧而非导致连接静默挂起。
- [ ] **超时预算对齐**：确认单次调用 `timeout`、重试次数、备用链路长度与 API 网关读超时之间满足不等式约束。
- [ ] **备用配额与告警**：确认备用模型拥有独立账号或异构厂商配额池，且降级事件已接入指标监控与异常阈值告警。
- [ ] **故障注入测试通过**：在离线测试环境中通过模拟 `RateLimitError`、`ValidationError` 与流中途断连用例验证链路行为。
