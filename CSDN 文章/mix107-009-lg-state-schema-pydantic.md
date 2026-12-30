# LangGraph 状态图 Schema 设计解析：TypedDict 与 Pydantic 对比

> 在基于 LangGraph 构建多步骤智能体工作流时，状态图（StateGraph）的 Schema 定义决定了节点间的数据契约、归约合并方式、运行期校验强度与检查点兼容性。
> 工程实践中最常用的两种方案为标准库 `TypedDict` 与 `Pydantic BaseModel`，二者在静态检查、校验开销、嵌套表达与序列化还原上存在明显差异。

## 一、状态图核心机制与数据流转架构

LangGraph 底层借鉴 Pregel 超步（Superstep）模型，将智能体工作流抽象为有向状态图。图中每个节点接收当前状态快照，并返回局部增量更新（Partial Update）。

状态图不会直接用全量字典覆盖原状态，而是通过通道（Channel）与归约器（Reducer）完成字段级合并。该设计保证了并行分支的状态一致性，也为中断恢复与时间旅行提供基础。

### 1.1 状态通道与归约器机制

构建 `StateGraph(state_schema)` 时，框架会反射解析 Schema 并为每个字段创建独立状态通道。字段是否带有 `Annotated` 元数据，决定了该通道接收节点更新时的合并方式。

未指定归约函数时，字段默认绑定 `LastValue` 通道。单超步内单节点写入会直接覆盖旧值；若同一超步内多个并行分支同时写入同一 `LastValue` 通道，框架会抛出 `InvalidUpdateError`。

通过 `Annotated[T, reducer_fn]` 声明归约器后，字段绑定 `BinaryOperatorAggregate` 通道。框架按 `reducer_fn(old_value, update_value)` 合并增量，实现消息追加、去重或数值累加。

### 1.2 节点更新与合并流程

一次完整的状态流转包含输入归一化、节点执行、局部更新解析、通道归约、检查点落盘与输出裁剪六个阶段。无论采用 `TypedDict` 还是 `Pydantic`，引擎内部均遵循统一生命周期。

```mermaid
flowchart LR
    A["GraphInput 外部入参"] --> B["StateGraph 输入通道初始化"]
    B --> C["节点函数读取当前 State"]
    C --> D["返回局部更新 Dict"]
    D --> E{"通道是否绑定 Reducer"}
    E -- "是" --> F["BinaryOperatorAggregate 归约"]
    E -- "否" --> G["LastValue 直接覆盖"]
    F --> H["Checkpointer 序列化落盘"]
    G --> H
    H --> I["GraphOutput 输出裁剪"]
```

从流转图可见，Schema 不仅决定节点内的属性读取风格，还介入入口初始化、增量写入与 Checkpointer 反序列化三个关键环节，这也是对比两种方案的核心切入点。

## 二、TypedDict定义与归约器用法

`TypedDict` 来自标准库 `typing`（低版本用 `typing_extensions`），本质上为普通 `dict` 提供静态键值类型标注。因其零第三方依赖且兼容字典协议，成为 LangGraph 最基础的状态定义方式。

### 2.1 类型标注与归约注解

使用 `TypedDict` 时，通常按对话历史、工具日志、路由标签与重试次数划分字段。消息列表常搭配 `add_messages` 归约器，以支持按消息 ID 追加、更新与删除语义。

```python
import operator
from typing import Annotated, Literal
from typing_extensions import TypedDict
from langchain_core.messages import AnyMessage
from langgraph.graph.message import add_messages

class AgentState(TypedDict):
    messages: Annotated[list[AnyMessage], add_messages]
    tool_logs: Annotated[list[str], operator.add]
    next_action: Literal["search", "answer", "stop"]
    retry_count: int

def router_node(state: AgentState) -> dict:
    retries = state.get("retry_count", 0)
    action = "stop" if retries >= 3 else "search"
    return {"next_action": action, "tool_logs": ["router_checked"]}
```

`router_node` 仅返回发生变更的键，无需复制整个 `state`。`tool_logs` 通道自动执行列表拼接，`next_action` 通道则以最新值覆盖旧值。

### 2.2 静态检查与运行时行为

`TypedDict` 的核心特点是“静态检查期强约束、运行期零校验”。开发阶段，`mypy` 与 `pyright` 能精确检查字段拼写与类型不匹配问题，并给出完整补全提示。

运行阶段 `AgentState` 仍是原生 `dict`。若调用方误将字符串 `"three"` 传入 `retry_count`，或节点返回未声明的多余键，运行期不会自动抛出类型校验异常。

对于未声明的多余键，LangGraph 会在通道分发时静默忽略；而对已声明字段的类型错误，往往延迟到下游算术比较或模型接口调用阶段才触发异常。

### 2.3 字典合并的边界条件

`TypedDict` 支持 `total=False` 与 `NotRequired[T]` 标记可选字段，以适配分支路径下的局部赋值。节点读取可选字段时应统一使用 `state.get("field", default)`，避免触发 `KeyError`。

此外，`TypedDict` 无法在类定义中声明默认值工厂。若调用方未传入基础计数字段，须在入口初始化节点补齐缺省值，或在消费节点中显式兜底。

## 三、Pydantic模型校验与状态封装

在复杂多智能体协作或外部 API 直连场景中，仅靠静态检查难以拦截脏数据渗入。LangGraph 支持将 `pydantic.BaseModel` 子类传入 `StateGraph`，利用 Pydantic v2 的 Rust 校验核心提供运行期类型保障。

### 3.1 字段约束与自定义校验

`BaseModel` 支持字段级范围、长度、正则以及跨字段校验。在图入口初始化及每次通道合并重建状态时，LangGraph 都会重新验证模型，保证状态始终满足业务不变量。

```python
import operator
from typing import Annotated, Literal
from pydantic import BaseModel, Field, field_validator

class ToolAudit(BaseModel):
    tool_name: str = Field(min_length=1, max_length=64)
    latency_ms: int = Field(ge=0, default=0)

class WorkflowState(BaseModel):
    query: str = Field(min_length=2, max_length=2000)
    audits: Annotated[list[ToolAudit], operator.add] = Field(default_factory=list)
    route: Literal["rag", "sql", "fallback"] = "rag"
    retry_count: int = Field(default=0, ge=0, le=5)

    @field_validator("query")
    @classmethod
    def clean_query(cls, v: str) -> str:
        if not v.strip():
            raise ValueError("empty query")
        return v.strip()
```

上述模型将 `retry_count` 约束在 `0` 到 `5` 之间，`clean_query` 校验器自动裁剪空白并拦截纯空查询。数据防御逻辑内聚在 Schema 层，大幅减轻了节点函数的判空负担。

### 3.2 默认值工厂与嵌套模型

`BaseModel` 通过 `Field(default_factory=list)` 为每次图运行初始化独立容器，避免了可变默认参数共享引用的缺陷。

节点接收的 `state` 是完整的模型实例，可直接通过属性链访问嵌套字段（如 `state.audits[-1].tool_name`），无需层层嵌套 `.get()`，在多层结构中可读性更高。

### 3.3 节点返回值的强制转换

即便图 Schema 为 `Pydantic BaseModel`，节点仍推荐返回普通 `dict` 表示局部更新。框架先执行通道归约，再将合并结果传入 `BaseModel` 构造函数完成重建与校验。

在 Pydantic v2 默认非严格模式下，兼容值（如字符串 `"2"` 赋给 `int` 字段，或原始字典赋给嵌套子模型）会自动强制转换。若需关闭隐式转换，可配置 `ConfigDict(strict=True)`，但需先确认检查点反序列化与模型输出能匹配严格类型。

## 四、两种Schema方案的多维度对比分析

选择 `TypedDict` 还是 `Pydantic BaseModel` 并非绝对优劣之争，而是开发约束、运行期性能预算、团队类型习惯与数据边界复杂度的综合权衡。以下从机制差异、性能推导与工程体验三个维度展开拆解。

### 4.1 类型安全与校验时机对比

下表汇总了 `TypedDict` 与 `Pydantic BaseModel` 在 LangGraph 状态图中的核心特性差异，便于在架构评审阶段快速对照评估。

| 对比维度 | TypedDict 方案 | Pydantic BaseModel 方案 | 架构选型参考要点 |
| --- | --- | --- | --- |
| 校验生效时机 | 仅静态分析期（mypy/pyright） | 静态分析期 + 每次状态重建运行期 | 需拦截脏数据选 Pydantic |
| 节点内访问方式 | 字典下标 `state["k"]` 或 `.get()` | 属性访问 `state.k` | 深层嵌套对象选 Pydantic |
| 默认值与工厂 | 不支持类级默认值声明 | 原生支持 `default` 与 `default_factory` | 多可选字段选 Pydantic |
| 字段约束与清洗 | 需在节点内手工编写逻辑 | 内置 `Field` 约束与 `@field_validator` | 强业务规则内聚选 Pydantic |
| 嵌套结构校验 | 运行期不递归校验子字典 | 运行期递归校验嵌套子模型 | 多层结构化载荷选 Pydantic |
| 高频更新开销 | 仅字典浅合并与归约，开销极低 | 每次超步重建模型并执行全字段校验 | 极高频微节点循环选 TypedDict |
| 外部接口集成 | 需额外编写 OpenAPI 描述 | 原生支持 `model_json_schema()` 导出 | 对接前端与网关选 Pydantic |

由对照表可见，`TypedDict` 赢在轻量、透明与极低运行时负担；`Pydantic` 赢在运行时防线、声明式默认值与跨系统契约导出能力。

### 4.2 序列化开销的推导演示

在高频节点跳转或大体积消息列表场景中，部分团队会担忧 `Pydantic` 在每个超步重建模型带来的 CPU 开销。为客观量化这一差异，以下采用一组**假设输入参数**进行计算推导演示（非线上实测数据，实际耗时取决于硬件、字段数量与嵌套深度）：

- 假设单次状态图执行包含 `N = 20` 个超步（例如多轮检索、工具调用与反思重写）。
- 假设状态中包含 `M = 40` 条消息与若干元数据字段；在某开发机基准环境下，假设 `TypedDict` 单次超步通道合并耗时为 `0.05 ms`，而 `Pydantic BaseModel` 每次重建并校验全量字段耗时为 `0.45 ms`。
- 假设其中包含 `K = 4` 次大语言模型网络推理调用，单次推理延迟按假设值 `1200 ms` 计。

基于上述假设输入进行线性叠加计算：`TypedDict` 方案在 20 个超步的状态合并总开销约为 `20 × 0.05 = 1.0 ms`；`Pydantic` 方案对应的状态校验总开销约为 `20 × 0.45 = 9.0 ms`。二者在纯状态处理层面的相对倍数虽达 9 倍，但相对于总推理延迟 `4 × 1200 = 4800 ms` 而言，9.0 ms 仅占端到端耗时的约 `0.19%`。

然而，若工作流属于不含远程模型调用的纯内存高频规则引擎（例如单请求执行 `N = 2000` 次局部状态迭代，且单次迭代状态内含数千条嵌套对象），`Pydantic` 的重复全量校验开销则会按 `O(N × 字段规模)` 显著放大。此时应通过以下本地可复现微基准脚本在目标环境中获取真实数据，再做决策。

```python
import time
from typing import TypedDict
from pydantic import BaseModel

class DictState(TypedDict):
    step: int
    tags: list[str]

class ModelState(BaseModel):
    step: int = 0
    tags: list[str] = []

def bench_updates(rounds: int = 10000) -> dict[str, float]:
    t0 = time.perf_counter()
    d: DictState = {"step": 0, "tags": ["a", "b"]}
    for i in range(rounds):
        d = {**d, "step": i}
    t1 = time.perf_counter()
    m = ModelState(step=0, tags=["a", "b"])
    for i in range(rounds):
        m = ModelState(step=i, tags=m.tags)
    t2 = time.perf_counter()
    return {"typed_dict_ms": (t1 - t0) * 1000, "pydantic_ms": (t2 - t1) * 1000}
```

该脚本可在目标部署容器内直接运行，通过调整 `tags` 长度与嵌套层级，快速验证具体业务数据结构下两种方案的耗时边界。

### 4.3 嵌套结构与IDE提示体验

在包含多层嵌套的业务场景中（例如“工单对象 -> 子任务列表 -> 执行证据对象”），`TypedDict` 要求开发者在多个层级上连续使用方括号索引，且一旦某个中间字段被声明为可选，静态检查工具会强制要求在每一层进行 `if x is not None` 缩窄判断，代码样板迅速膨胀。

相比之下，`Pydantic` 支持在模型中提供默认值、辅助计算属性（`@computed_field`）以及受控的领域方法，使节点函数聚焦于控制流编排而非繁琐的字典解包。不过也需注意，当 `Pydantic` 模型与 LangChain 的消息对象（本身也是 Pydantic 子类）嵌套组合时，应避免混用 Pydantic v1 与 v2 的导入路径，统一从 `pydantic`（v2）导入以防校验器不兼容。

## 五、多Schema拆分与接口边界隔离方案

在大型 LangGraph 应用中，将外部入参、中间推理缓存、工具原始响应与最终展示字段全部塞进同一扁平 Schema，易导致接口耦合与敏感数据泄漏。LangGraph 提供的多 Schema 机制支持清晰的分层契约拆分。

### 5.1 输入输出与私有状态解耦

`StateGraph` 初始化时支持分别指定总状态（`state_schema`）、入口契约（`input_schema`）与出口契约（`output_schema`；旧版参数名为 `input`/`output`）。图启动时只接收入口字段，结束时只输出出口字段。

单个节点还可在签名中声明私有状态（Private State），仅在相邻内部节点间传递临时检索片段或调试指标，避免污染主状态定义，降低多团队协作的维护成本。

### 5.2 混合模式的分层落地范式

兼顾运行期防线与内部流转效率的工程实践是“外严内宽”混合模式：在 `input_schema` 与 `output_schema` 采用 `Pydantic BaseModel` 执行入参校验与契约控制；内部高频流转的 `InternalState` 采用 `TypedDict` 配合归约器降低重复校验开销。

```python
import operator
from typing import Annotated
from typing_extensions import TypedDict
from pydantic import BaseModel, Field
from langgraph.graph import StateGraph, START, END

class GraphInput(BaseModel):
    user_query: str = Field(min_length=2, max_length=1000)
    top_k: int = Field(default=5, ge=1, le=20)

class GraphOutput(BaseModel):
    answer: str
    sources: list[str]

class InternalState(TypedDict, total=False):
    user_query: str
    top_k: int
    raw_docs: Annotated[list[str], operator.add]
    answer: str
    sources: list[str]

builder = StateGraph(
    InternalState,
    input_schema=GraphInput,
    output_schema=GraphOutput,
)
```

上述混合设计带来了双重收益：第一，入口非法参数（如 `top_k=999` 或空查询）在进入第一个节点前即被拦截，且不会触发无意义的模型 Token 消耗；第二，内部检索与重排节点可以自由传递非标中间文档集合，同时确保 `raw_docs` 等内部原始数据绝不会泄露到最终对外响应中。

借助入口与出口的 `BaseModel` 定义，服务层还可以直接导出标准 JSON Schema，用于前端表单校验、API 网关入参过滤或 LangGraph Studio 的可视化调试面板。

```json
{
  "title": "GraphInput",
  "type": "object",
  "properties": {
    "user_query": {
      "minLength": 2,
      "maxLength": 1000,
      "title": "User Query",
      "type": "string"
    },
    "top_k": {
      "default": 5,
      "maximum": 20,
      "minimum": 1,
      "title": "Top K",
      "type": "integer"
    }
  },
  "required": ["user_query"]
}
```

当上游业务方或 API 网关消费该 JSON Schema 时，前后端契约能够自动保持单一事实来源（Single Source of Truth），无需手工同步维护多份接口文档。

## 六、检查点持久化与跨版本演化治理

智能体工作流往往涉及人工审批中断（Human-in-the-loop）、多轮长对话记忆以及失败断点续跑，这些能力均依赖 LangGraph 的 Checkpointer（如 `PostgresSaver`、`SqliteSaver` 或 `RedisSaver`）。状态 Schema 一旦进入持久化存储，其序列化行为与版本向后兼容性就成为不可忽视的治理议题。

### 6.1 序列化协议与类型还原

LangGraph Checkpointer 默认采用 `JsonPlusSerializer`（底层支持 msgpack 与 JSON 编码），能够自动识别常见内置类型、`LangChain` 消息对象以及 `Pydantic BaseModel`。当状态中包含 `BaseModel` 时，序列化器会记录模型的模块路径与类名元数据，以便在反序列化恢复线程状态时重新实例化对应对象。

这一机制隐含了一个重要的工程约束：若已持久化的 `Pydantic` 模型被重命名、移动到其他 Python 模块路径，或删除了原类定义，历史检查点在反序列化还原时可能因找不到对应类路径而报错。相比之下，`TypedDict` 落盘后仅是纯键值映射结构，不绑定具体类导入路径，在代码重构移动模块时具有更高的天然容错性。

### 6.2 字段增删与历史兼容方案

当线上存在存活数天甚至数周的长生命周期线程（`thread_id`）时，代码发版修改状态 Schema 必须遵循向后兼容原则。下表梳理了六类常见 Schema 变更在两种方案下的恢复影响与安全演进策略。

| Schema 变更类型 | TypedDict 恢复影响 | Pydantic 恢复影响 | 安全演化治理策略 |
| --- | --- | --- | --- |
| 新增可选字段（含默认值） | 无报错，旧快照缺失该键 | 无报错，自动填充默认值 | 优先采用的安全演进方式 |
| 新增必填字段（无默认值） | 恢复无报错，节点索引抛 KeyError | 反序列化重建直接抛 ValidationError | 禁止直接新增，须先设为可选并附默认值 |
| 字段重命名 | 旧键残留，新键读取为空 | 新键缺失抛错，旧键被忽略或报错 | 先双写兼容过渡，或配置 Pydantic `validation_alias` |
| 字段类型收窄（如 str 改 int） | 恢复无报错，下游运算异常 | 旧数据无法强制转换时抛 ValidationError | 新增版本号字段，在入口或校验器中兼容转换 |
| 删除已废弃字段 | 历史快照中仍保留旧键（被忽略） | 默认 `extra="ignore"` 时静默丢弃 | 避免设为 `extra="forbid"`，防止旧检查点加载失败 |
| 更改通道归约器逻辑 | 仅影响后续新增超步的合并行为 | 仅影响后续新增超步的合并行为 | 保持归约输出结构与历史快照元素类型一致 |

对于采用 PostgreSQL 持久化检查点的生产环境，在执行重大 Schema 升级前，可通过只读 SQL 抽样检查活跃线程中历史检查点的状态键分布与版本号，提前评估存量数据迁移范围。

```sql
SELECT
    thread_id,
    checkpoint_ns,
    checkpoint_id,
    metadata ->> 'step' AS step_num,
    metadata ->> 'source' AS write_source,
    (checkpoint -> 'channel_values' ->> 'schema_version') AS schema_ver
FROM checkpoints
WHERE checkpoint_ns = ''
ORDER BY checkpoint_id DESC
LIMIT 20;
```

为了将 Schema 变更纳入团队规范化治理，建议在项目仓库中维护一份显式的状态治理配置策略文件，统一声明当前状态版本号、检查点保留周期、消息窗口上限与兼容性约束，配合 CI 流水线自动门禁拦截破坏性变更。

```yaml
state_governance:
  graph_name: "customer_support_agent"
  schema_version: "v2.1"
  boundary_mode: "pydantic_strict_io_typeddict_internal"
  compatibility:
    allow_extra_fields_on_load: true
    forbid_removing_active_keys: true
    require_default_for_new_fields: true
  persistence:
    backend: "postgres"
    checkpoint_ttl_days: 30
    max_history_messages: 60
```

通过在状态中显式携带 `schema_version` 字段并结合治理配置文件，团队可以在灰度发布期间准确区分新旧版本线程，并在需要时执行受控的状态迁移函数。

## 七、常见设计陷阱与工程排查命令

即便选定了合适的 Schema 方案，若对 LangGraph 状态更新机制理解存在偏差，仍可能在联调或运行期遇到难以定位的状态丢失、异常中断或数据串扰问题。以下归纳三类高频工程陷阱及对应的排查验证手段。

### 7.1 归约器缺失导致状态覆盖

最常见的缺陷是在定义列表类型字段（如 `messages`、`retrieved_docs`、`tool_errors`）时遗漏了 `Annotated[..., reducer]` 声明。此时框架按 `LastValue` 通道处理，后执行节点返回的局部列表会直接覆盖前序节点积累的全部历史记录。

排查此类问题时，应重点核查两点：一是确认 `Annotated` 的第二个参数确实是可调用的二元归约函数（而非普通注释字符串）；二是在使用 `Pydantic BaseModel` 时，确认 `Annotated` 写在字段类型标注外层，且 `Field(default_factory=list)` 放在等号右侧或正确嵌套，以免静态或运行期解析丢失归约元数据。

### 7.2 校验异常阻断图执行路径

采用 `Pydantic` 作为内部状态时，若某大语言模型节点生成的结构化字段偶发越界（例如置信度返回 `1.05` 而字段限制为 `le=1.0`），状态合并阶段会直接抛出 `ValidationError` 并导致整个图执行中断，跳过后续的降级兜底节点。

针对此类可恢复的外部输出偏差，不建议直接放任原始模型输出撞击主状态校验红线。更稳健的做法是在节点内部先通过局部 `try...except ValidationError` 完成候选输出校验与自动修正或重试计数递增，再向主状态提交合法的局部更新字典，从而把校验错误转化为可控的条件边路由。

### 7.3 可变对象原地修改隐患

在 `TypedDict` 或未开启不可变配置的 `Pydantic` 模型中，节点若直接对 `state["items"].append(x)` 或 `state.context["flag"] = True` 原地修改，会破坏状态图的函数式不可变假设。

在内存检查点或并行分支共享引用时，原地修改会篡改历史快照，导致时间旅行与分支隔离失效。节点应坚持“只读当前状态、构造新对象并返回增量字典”，必要时为只读子模型启用 `ConfigDict(frozen=True)`。

本地开发与 CI 阶段，可通过以下命令组合执行静态检查、单元测试与 JSON Schema 破坏性变更审查。

```bash
# 1. 对状态定义与节点签名执行严格静态类型检查
mypy --strict src/graph/state.py src/graph/nodes/

# 2. 运行归约器、校验边界与检查点还原单元测试
pytest -v tests/test_state_schema.py -k "reducer or checkpoint"

# 3. 导出入口 Pydantic JSON Schema 供版本 diff 审查
python -c "import json; from src.graph.state import GraphInput; print(json.dumps(GraphInput.model_json_schema(), indent=2))" > /tmp/input_schema.json
```

将上述命令接入合并前门禁，能在进入联调环境前提前拦截键名拼写错误、类型失配与非兼容契约变更。

## 八、技术选型要点与上线检查清单

回到最初的架构决策问题，`TypedDict` 与 `Pydantic BaseModel` 并不是非此即彼的替代关系，而是分别对应不同约束层级的工具。合理的设计应根据数据所处的信任边界、嵌套复杂度与性能敏感度动态组合。

### 8.1 典型业务场景选型矩阵

- **快速原型与线性对话流**：字段数量少于 8 个、无复杂嵌套约束时，优先选用 `TypedDict`，结构直观且启动成本最低。
- **对外暴露 API 与多团队协作平台**：存在明确入参校验、权限字段清洗与 OpenAPI 契约导出需求时，优先采用 `Pydantic BaseModel` 作为 `input_schema` 与 `output_schema`。
- **复杂领域模型与多智能体工作流**：推荐采用混合模式，以 `Pydantic` 守住输入输出与关键子任务契约，以 `TypedDict` 承担内部高频流转与中间缓存。
- **超高频纯内存状态迭代**：当单次请求包含上千次无 IO 节点跳转时，内部状态应坚持使用 `TypedDict`，并控制单个超步内的对象拷贝规模。

### 8.2 生产上线前核心检查清单

在将 LangGraph 状态图推向生产环境前，建议逐项核对下表中的关键检查项与验收标准，确保状态管理在正确性、性能与可演进性上均达到上线要求。

| 检查维度 | TypedDict 专项检查项 | Pydantic 专项检查项 | 上线验收标准 |
| --- | --- | --- | --- |
| 归约器绑定 | 核对列表/集合字段均绑定 `Annotated` 归约器 | 确认 `Annotated` 与 `Field` 组合声明生效 | 并行分支更新无覆盖且无 `InvalidUpdateError` |
| 边界隔离 | 区分内部字段与对外响应字典 | 显式声明 `input_schema` 与 `output_schema` | 内部推理缓存与调试日志不泄露给调用方 |
| 缺省与校验 | 入口节点补齐全部非必填字段初始值 | 核查 `default_factory` 与字段范围约束 | 缺失可选参数或非法入参均可平稳拦截处理 |
| 不可变纪律 | 禁止对状态内列表/字典执行原地修改 | 子模型酌情启用 `frozen=True` | 历史检查点快照回放结果与执行时一致 |
| 版本兼容 | 新增字段消费处全部使用 `.get()` 兜底 | 配置 `extra="ignore"` 且新字段带默认值 | 历史 `thread_id` 检查点在发版后可正常恢复 |
| 静态与单测 | 通过 `mypy` 检查无 `Any` 滥用 | 覆盖边界值与 `ValidationError` 降级单测 | CI 门禁全绿且本地微基准耗时符合延迟预算 |

综上，设计 LangGraph 状态图 Schema 时，核心原则在于明确区分“外部不可信边界”与“内部高频计算通道”。借助 `TypedDict` 的轻量灵活性、`Pydantic` 的强校验与契约表达力，以及多 Schema 拆分和版本兼容治理，可构建出兼具运行效率与长期可维护性的智能体状态架构。
