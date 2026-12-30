# LangChain 结构化输出模式对比解析：Tool Calling 与 JSON Schema 约束

> 大语言模型原生输出以非结构化自然语言为主，在接入下游数据库写入、工作流编排与微服务接口时，字段缺失、类型漂移或额外解释文本会导致解析链路频繁中断。LangChain 通过 `with_structured_output` 统一封装了多种结构化约束机制，其中以 Tool Calling 与原生 JSON Schema 最具代表性。

在工程落地中，这两种模式并非简单的接口别名，而是分别对应“函数调用协议通道”与“推理引擎受限解码”两条差异显著的技术路径。

理解二者在底层协议、约束强度、Pydantic 特性兼容性及计算开销上的边界，是构建高可靠结构化抽取系统的前提。

## 一、结构化输出演进与约束本质

大模型结构化输出的演进核心，在于将“生成后的被动正则修复”前移为“生成中的协议或语法级主动约束”。

### 1.1 正则提取的解析局限

早期结构化方案依赖提示词要求模型返回 JSON 文本，随后在应用层使用正则表达式或 `OutputFixingParser` 剥离 Markdown 围栏并修正语法错误。

这种事后修补机制无法从根本上消除字符串内部未转义引号、括号不匹配、尾随逗号、键名拼写偏移或嵌套结构截断等随机采样误差。

当上下文窗口变长或并发指令复杂时，单靠提示词约束的解析稳定性会急剧下降，迫使下游调用二次大模型进行格式修复。

二次修复不仅使单次业务请求产生双倍推理开销，还会因原始语义在重解析过程中发生二次改写而引入难以察觉的数据失真。

### 1.2 统一接口的路由分发

LangChain Core 定义了 `BaseChatModel.with_structured_output` 抽象接口，用于屏蔽不同模型厂商在底层参数与响应封装上的差异。

调用该方法时，开发框架接收 Pydantic 模型、TypedDict 或原生字典格式的 JSON Schema，并通过 `method` 参数显式指定约束模式。

底层适配层会进一步调用标准转换函数，将统一的模型定义分别映射为工具描述对象或响应格式声明字典。

主流模式包括 `function_calling`、`json_schema` 与 `json_mode` 三类，它们在控制粒度、返回类型与底层依赖上存在明确分工。

| 输出模式 | 底层协议机制 | 约束发生阶段 | 核心适用场景 |
| --- | --- | --- | --- |
| `json_mode` | `response_format` 设为 `json_object` | 词法级 JSON 合法性保证 | 仅需合法 JSON 对象且字段较灵活的场景 |
| `function_calling` | `tools` 与 `tool_choice` 绑定 | 函数签名提示与可选严格校验 | 智能体多工具路由、兼容旧版接口的模型 |
| `json_schema` | `response_format` 携带完整 Schema | 推理引擎采样期词元掩码 | 强类型业务表单、零额外解释文本的数据抽取 |

以下流程图展示了 `with_structured_output` 在不同 `method` 与 `include_raw` 参数组合下的内部路由与解析链路。

```mermaid
flowchart TD
    A["调用 with_structured_output(schema, method)"] --> B{"method 参数分支"}
    B -->|"function_calling"| C["bind_tools 注入函数签名"]
    B -->|"json_schema"| D["response_format 注入严格 Schema"]
    B -->|"json_mode"| E["注入 JSON 系统提示词"]
    C --> F["模型返回 tool_calls 载荷"]
    D --> G["受限解码输出 content JSON"]
    E --> G
    F --> H{"include_raw 状态"}
    G --> H
    H -->|"False"| I["Pydantic 校验后返回模型实例"]
    H -->|"True"| J["返回 raw 与 parsed 及异常字典"]
```

从路由视图可见，`function_calling` 将结构化数据视作一次函数调用的参数生成，而 `json_schema` 直接接管主回复通道的生成语法。

当传入 Pydantic 类时，返回链默认输出强类型对象实例；当传入原始 JSON Schema 字典时，返回链直接产出标准 Python 字典。

## 二、Tool Calling 机制解析

Tool Calling（早期称 Function Calling）最初用于让模型触发外部 API，后续被广泛借用于结构化数据提取。

### 2.1 函数签名序列化流程

在 `method="function_calling"` 模式下，LangChain 会先将传入的 Pydantic 类或字典转换为符合 OpenAI Tools 规范的函数描述对象。

该过程提取类名作为函数名、文档字符串作为函数描述，并将字段名、类型标注与 `Field(description=...)` 映射为 `parameters` 属性树。

随后，框架通过 `bind_tools` 将该虚拟工具挂载到模型请求体中，并将 `tool_choice` 强制锁定为目标函数名。

强制指定 `tool_choice` 为具体函数名而非 `"auto"`，能够防止模型在输入信息不足时直接跳过抽取并输出解释性致歉文本。

```python
from pydantic import BaseModel, Field
from langchain_openai import ChatOpenAI

class InvoiceItem(BaseModel):
    """提取单条发票明细记录"""
    sku_code: str = Field(description="商品标准编码")
    quantity: int = Field(ge=1, description="采购数量")
    unit_price: float = Field(gt=0, description="不含税单价")

llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)
structured_llm = llm.with_structured_output(
    InvoiceItem,
    method="function_calling",
)
result = structured_llm.invoke("采购编码 A102 的零件 5 件，单价 18.5 元。")
```

上述代码中，`InvoiceItem` 并未关联任何实际可执行的 Python 函数，其全部作用仅在于向模型暴露参数结构并触发强制调用。

### 2.2 参数提取与消息回填

模型服务端响应后，返回结果存储在 `AIMessage.tool_calls` 列表中，而 `AIMessage.content` 通常为空字符串。

每条工具调用记录包含函数名 `name`、已解析参数字典 `args` 以及唯一调用标识 `id`，供后续解析与链路追踪使用。

LangChain 内部串联的 `PydanticToolsParser` 会读取第一个工具调用的 `args` 字典，再交由 Pydantic 执行运行时类型校验与实例化。

如果底层模型未开启函数级严格模式，模型仍有可能在 `args` 中遗漏必填键或输出不符合整型范围的值，此时解析器会抛出 `ValidationError`。

此外，由于对话协议要求工具调用必须对应后续的 `ToolMessage` 回执，包含 `tool_calls` 的 `AIMessage` 不能直接当作普通回复写入多轮上下文。

在 LangGraph 等状态图编排场景中，若需将结构化提取结果保留在对话历史里，必须剥离工具元数据或补齐对应的 `ToolMessage(tool_call_id=...)` 占位记录。

## 三、JSON Schema 约束原理

随着推理引擎对结构化生成支持的成熟，基于上下文无关文法（CFG）或有限状态机（FSM）的原生 `json_schema` 模式成为主流约束方案。

### 3.1 严格模式下的词元掩码

当启用 `method="json_schema"` 且配置严格约束时，推理服务端在生成每个词元前都会执行受限解码（Constrained Decoding）。

引擎预先将传入的 JSON Schema 编译为状态转移图，在词元采样阶段实时计算当前状态下允许出现的合法词元集合。

系统随后将所有非法候选词元的对数概率（Logits）掩码为负无穷大，使非法字符在概率分布上的采样概率严格归零。

这种机制从概率采样源头消除了语法错误、键名拼写幻觉与未定义字段，同时可跳过冗余空白字符以压缩输出词元长度。

对于结构稳定的高并发抽取流水线，词元掩码不仅保障了字段零缺漏，还能减少格式修复带来的无效解码轮次，提升整体吞吐确定性。

```json
{
  "type": "json_schema",
  "json_schema": {
    "name": "InvoiceItem",
    "strict": true,
    "schema": {
      "type": "object",
      "properties": {
        "sku_code": { "type": "string" },
        "quantity": { "type": "integer" },
        "unit_price": { "type": "number" }
      },
      "required": ["sku_code", "quantity", "unit_price"],
      "additionalProperties": false
    }
  }
}
```

如上所示，严格模式载荷通常要求每个对象显式声明 `"additionalProperties": false`，并将全部属性键名写入 `"required"` 数组中。

### 3.2 跨模型后端兼容边界

不同大模型供应商对 `json_schema` 约束的语法支持度存在明显差异，这是跨模型迁移时最易触发运行时异常的环节。

OpenAI 系列模型要求根节点必须为 `object` 类型，且不支持 `minimum`、`maximum`、`minLength`、`pattern` 等数值范围或正则校验关键字直接进入编译图。

Anthropic 与 Google Gemini 等平台虽各自提供工具定义或 `response_schema` 参数，但对 `$defs` 引用深度与联合类型展开的支持程度各不相同。

开源推理引擎（如 vLLM 搭配 Outlines 或 xgrammar、llama.cpp 搭配 GBNF）虽支持更丰富的正则与数值语法，但首次编译复杂嵌套 Schema 时会引入编译耗时。

对于尚未实现受限解码的第三方兼容接口，强行传入 `json_schema` 可能被网关静默降级为普通文本生成，或直接返回 HTTP 400 参数不支持错误。

## 四、两种模式核心差异深度对比

在实际架构选型中，需要从协议通道、约束刚性、流式增量组装以及生态兼容四个维度评估两种模式的适用边界。

### 4.1 协议通道与载荷差异

`function_calling` 依赖工具调用协议栈，输出承载于 `tool_calls` 元数据字段；`json_schema` 则依托 `response_format` 参数，输出直接作为模型主文本内容返回。

当业务场景要求模型在“直接回复自然语言”与“调用结构化输出”之间自主切换时，只有 Tool Calling 能够通过调整 `tool_choice="auto"` 实现动态路由。

相反，如果流水线明确要求每一次推理都必须返回确定格式的业务实体，原生 `json_schema` 能够省去工具回执历史管理，并减少函数签名模板带来的系统提示词干扰。

在流式响应处理方面，`function_calling` 会通过 `tool_call_chunks` 增量推送 JSON 参数片段，而 `json_schema` 直接通过 `content` 文本流逐片输出并由解析器实时拼装。

| 对比维度 | Tool Calling (`function_calling`) | 原生 JSON Schema (`json_schema`) |
| --- | --- | --- |
| 请求参数位置 | `tools` 列表与 `tool_choice` 字段 | `response_format.json_schema` 字段 |
| 响应数据位置 | `AIMessage.tool_calls` 数组 | `AIMessage.content` JSON 字符串 |
| 默认约束刚性 | 依赖指令遵循（除非显式开启 `strict=True`） | 推理引擎采样期词元级硬约束 |
| 多工具并行支持 | 支持单轮返回多个并行的工具调用 | 仅支持单一顶层结构化输出对象 |
| 自由文本切换 | 可通过 `tool_choice="auto"` 退回文本回复 | 强制全量输出符合 Schema 的 JSON |
| 历史对话兼容 | 需配对 `ToolMessage` 才能继续多轮对话 | 作为普通助手消息直接追加历史记录 |

### 4.2 嵌套深度与类型支持

在复杂嵌套结构与严格模式校验下，两种模式对 Schema 关键字与递归引用的容忍度同样存在分化。

未开启 `strict` 的 Tool Calling 允许在 Schema 中保留任意默认字段、可选参数以及数值边界注解，模型会将其作为语义提示参考。

开启严格模式的 `json_schema` 则要求所有可选字段必须改写为联合空类型（例如 `["string", "null"]`），且不支持动态键值对字典（如 `dict[str, Any]`）。

此外，针对树形目录等自引用递归数据结构，部分后端的有限状态机编译器在展开深层 `$ref` 引用时会因状态空间爆炸而拒绝请求，此时需将树结构扁平化为带有父节点标识的列表。

```python
from langchain_openai import ChatOpenAI
from pydantic import BaseModel

class RiskAudit(BaseModel):
    risk_level: str
    reason: str | None

model = ChatOpenAI(model="gpt-4o-mini", temperature=0)
runner = model.with_structured_output(
    RiskAudit,
    method="json_schema",
    strict=True,
    include_raw=True,
)
resp = runner.invoke("接口响应正常，未发现异常权限提升。")
```

通过设置 `include_raw=True`，调用方会收到包含 `raw`、`parsed` 与 `parsing_error` 三个键的字典，既可获取完整词元统计元数据，又能在类型校验失败时保留原始报文。

## 五、Pydantic 模型定义与校验

无论底层采用何种生成模式，Pydantic v2 模型都是 LangChain 结构化输出体系中连接模型推理与业务代码的核心契约层。

### 5.1 字段描述与校验规则

模型生成的准确性高度依赖 `Field(description=...)` 提供的语义锚点，简短且边界清晰的字段描述可显著降低歧义抽取率。

使用 `Annotated[type, Field(...)]` 写法能够将类型标注与语义说明解耦，便于多个业务模型复用同一套基础字段定义。

由于严格模式编译器会过滤或拒绝部分 JSON Schema 校验关键字，数值边界（`ge`、`le`）与自定义 `@field_validator` 实际上在客户端反序列化阶段生效。

同时，带有默认值的可选字段在严格模式下仍须保留在 `required` 列表中，避免因字段缺席导致服务端编译器拒绝请求。

```python
from typing import Literal
from pydantic import BaseModel, Field, field_validator

class TicketRoute(BaseModel):
    category: Literal["billing", "technical", "account"]
    priority: int = Field(description="工单优先级，取值 1 至 5")
    summary: str = Field(description="不超过 50 字的客观问题摘要")

    @field_validator("priority")
    @classmethod
    def check_priority_range(cls, value: int) -> int:
        if not 1 <= value <= 5:
            raise ValueError("priority 必须位于 1 到 5 之间")
        return value
```

这种“解码层保证结构合法 + Pydantic 层保证业务规则合法”的双层架构，兼顾了受限解码的稳定性与领域逻辑的灵活性。

### 5.2 联合类型与枚举约束

多态抽取场景常需使用 `Union` 或 `Literal` 表达互斥分支结构，不同约束模式对此类语法的还原能力差异明显。

| Pydantic 特性 | Tool Calling（非严格） | JSON Schema（严格模式） | 工程处理建议 |
| --- | --- | --- | --- |
| `Literal` 枚举 | 作为提示参考，偶发越界值 | 编译为精确词元枚举分支 | 优先使用 `Literal` 替代开放字符串 |
| `Optional[T]` | 键名可能被直接省略 | 需保留键名并允许 `null` 值 | 显式声明 `T \| None = None` |
| `dict[str, T]` | 支持动态扩展键名 | 禁止 `additionalProperties` 为真 | 改写为 `list[KeyValueItem]` 列表 |
| `Union[A, B]` | 复杂嵌套易出现字段混写 | 编译为 `anyOf` 状态分支 | 尽量附加显式判别字段 `kind` |

在定义多态联合体时，推荐为每个子模型增加固定的 `Literal` 判别字段并声明 `Field(discriminator=...)`，帮助解码状态机在进入分支首字段时即刻锁定唯一子模式。

针对动态键值对需求，工程上普遍将 `dict[str, str]` 重构为包含 `key` 与 `value` 两个固定属性的对象列表，从而在不牺牲严格模式的前提下表达任意长度映射。

## 六、容错降级与重试链路设计

即便启用了原生 `json_schema` 约束，网络截断、`max_tokens` 触顶导致的 JSON 不完整，以及 Pydantic 业务校验异常仍可能在运行期发生。

### 6.1 解析异常捕获与回退

高可用抽取链路不应将 `with_structured_output` 视作单点绝对可靠调用，而应按异常类型区分瞬时故障与结构性错误，编排多层容错策略。

对于连接超时或服务端限流等瞬时异常，适宜在模型层直接挂载 `.with_retry(...)` 进行指数退避重试，避免上层业务逻辑被网络抖动中断。

对于 Pydantic 校验失败或后端不支持 `json_schema` 触发的参数异常，重复发送相同请求往往无效，此时应通过 `.with_fallbacks(...)` 自动切换至 `function_calling` 模式或备用模型实例。

```python
from langchain_core.runnables import RunnableLambda

primary_chain = model.with_structured_output(
    TicketRoute, method="json_schema", strict=True, include_raw=True
)
backup_chain = model.with_structured_output(
    TicketRoute, method="function_calling", include_raw=True
)

def ensure_parsed(bundle: dict) -> TicketRoute:
    if bundle["parsing_error"] is not None or bundle["parsed"] is None:
        raise ValueError(f"结构化解析失败: {bundle['parsing_error']}")
    return bundle["parsed"]

safe_pipeline = (primary_chain | RunnableLambda(ensure_parsed)).with_fallbacks(
    [backup_chain | RunnableLambda(ensure_parsed)]
)
```

该编排模式利用 `include_raw=True` 暴露底层异常，并通过 `RunnableLambda` 显式抛出异常以激活 `with_fallbacks` 回退分支，避免静默返回空对象。

### 6.2 原始报文审计与追踪

当主备链路均发生解析异常时，仅捕获 Python 异常堆栈往往无法还原模型当次究竟输出了何种截断文本或越界枚举。

将 `raw` 原始 `AIMessage`、选用的 `output_mode` 标识、模型名称及词元消耗持久化至结构化审计表，是定位提示词歧义与 Schema 兼容缺陷的关键依据。

```sql
CREATE TABLE structured_output_audit (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    trace_id VARCHAR(64) NOT NULL,
    output_mode VARCHAR(32) NOT NULL,
    schema_name VARCHAR(128) NOT NULL,
    raw_payload JSONB,
    parsed_valid BOOLEAN NOT NULL DEFAULT FALSE,
    error_message TEXT,
    prompt_tokens INT NOT NULL DEFAULT 0,
    completion_tokens INT NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

通过对 `structured_output_audit` 表按 `output_mode` 与 `schema_name` 进行聚合统计，工程人员能够客观评估不同约束模式在特定业务语料下的有效产出率与单位词元成本。

## 七、上下文开销与延迟推导分析

结构化输出模式不仅影响解析成功率，还会直接改变单次请求的输入词元规模、首字编译延迟与整体吞吐特征。

### 7.1 提示词开销推导演示

以下通过一组假设输入参数进行推导演示，说明不同模式下的词元占用与首字延迟特征（以下数值仅用于计算模型展示，不代表特定商用接口实测数据）。

假设某业务抽取模型包含 10 个字段，序列化后的精简 JSON Schema 占 320 个词元，用户输入文本占 500 个词元，模型预期输出占 120 个词元。

在 `function_calling` 模式下，推理框架通常会在系统提示词中自动注入工具调用协议模板，假设该固定模板占用 80 个词元，则总输入词元达到 `320 + 500 + 80 = 900` 个。

在 `json_schema` 严格模式下，若推理后端支持独立的 `response_format` 语法编译而无需追加冗长工具引导词，假设协议注入降至 30 个词元，则总输入为 `320 + 500 + 30 = 850` 个。

若假设每千输入词元单价为 `C_in`，单日请求量为 `100,000` 次，则在此假设输入下两种模式的日均输入词元差额为 `(900 - 850) * 100,000 = 5,000,000` 个词元，体现出精简封装的规模效益。

在延迟维度上，假设首次请求未缓存的复杂 Schema 需要 150 毫秒完成状态机编译，随后请求命中缓存后编译开销归零，仅保留逐词元掩码运算耗时；因此高并发业务应尽量复用固定的 Schema 版本，避免动态拼接属性名导致缓存频繁失效。

### 7.2 网关路由与部署配置

针对多模型并存的生产环境，建议将结构化输出模式策略外置为声明式配置文件，由网关或初始化工厂依据模型标识动态装配。

通过集中维护策略文件，可以在升级底层模型版本或切换推理网关时平滑调整 `method` 与 `strict_mode` 开关，无需逐一修改业务代码。

```yaml
structured_output_policies:
  default_method: "json_schema"
  strict_mode: true
  max_retries: 2
  providers:
    openai-gpt4o:
      method: "json_schema"
      strict: true
      timeout_ms: 8000
    legacy-compat-v1:
      method: "function_calling"
      strict: false
      timeout_ms: 12000
```

在持续集成流水线中，应对所有注册的 Pydantic 模型执行静态 Schema 预检，提前暴露违反严格模式规范的动态字典或根联合类型定义。

```bash
python -c "
import json
from app.schemas import TicketRoute
schema = TicketRoute.model_json_schema()
assert schema.get('type') == 'object', 'Root must be object'
print(json.dumps(schema, ensure_ascii=False, indent=2))
"
pytest tests/test_structured_schemas.py -q --tb=short
```

将 Schema 合法性断言纳入前置测试脚本，能够在代码合入阶段阻断不兼容结构上线，降低生产期触发 HTTP 400 的风险。

## 八、技术要点总结与上线核查清单

LangChain 结构化输出的核心价值，在于通过统一抽象将异构模型的结构控制能力转化为可验证的强类型代码契约。

### 8.1 核心选型要点回顾

纯数据抽取与强格式表单生成场景，在目标模型支持的前提下优先选用 `method="json_schema"` 并开启 `strict=True`，借助受限解码消除结构畸变。

涉及多工具自主决策、需要模型在文本回复与结构化调用间动态切换，或对接仅支持传统函数调用协议的兼容网关时，选用 `method="function_calling"` 更为稳妥。

在多轮对话与状态图编排中，若使用 `function_calling` 进行结构化提取，须注意清理或配对 `ToolMessage`，防止破坏后续轮次的协议完整性。

无论采取哪种模式，均应保留 Pydantic 运行时校验以兜底业务数值规则，并通过 `include_raw=True` 衔接异常捕获、审计入库与回退链路。

同时建议对所有核心数据模型实施版本化管理，每次字段调整均同步更新回归测试集，以防止结构变更破坏既有下游消费方。

### 8.2 生产上线检查清单

在将基于 `with_structured_output` 的服务推向生产环境前，建议逐项完成以下静态与链路核查：

| 核查编号 | 核查维度 | 具体核查标准 | 对应处理动作 |
| --- | --- | --- | --- |
| CHK-01 | 模型契约兼容 | 确认无动态 `dict` 键与非法根联合类型 | 改写为对象列表或单根包装模型 |
| CHK-02 | 参数严格性 | 确认 `additionalProperties: false` 已生效 | 开启 `strict=True` 并检查生成 Schema |
| CHK-03 | 业务边界校验 | 数值范围与正则逻辑未仅依赖模型遵守 | 补充 Pydantic `@field_validator` |
| CHK-04 | 容错与回退 | 覆盖 `max_tokens` 截断与解析失败场景 | 配置 `include_raw=True` 与 `with_fallbacks` |
| CHK-05 | 审计与可观测 | 记录失败模式、原始报文与词元开销 | 接入 `structured_output_audit` 持久化表 |

通过上述分层约束、协议适配与容错设计，结构化输出链路能够在保障字段完整性的同时，维持跨模型后端的长期可维护性。
