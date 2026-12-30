# LangChain 流式输出解析器原理解析：增量块拼装与 JSON 补全策略 

> 在大语言模型应用开发中，流式传输（Streaming）是降低首字延迟（TTFT）的核心手段。当下游不仅需要纯文本展示，还要求以结构化 JSON 驱动界面渲染或函数调用时，输出解析器必须在字符流尚未结束时完成增量块拼装、语法补全与状态差异计算。本文从 LangChain 解析器类体系出发，拆解其流式调度机制、栈式 JSON 补全算法与工程边界。

## 一、流式解析的核心诉求与数据流特征

在传统同步调用模式下，模型生成完整响应文本后才进入解析阶段。这种模式虽然保证输入文本语法完整，但用户界面必须等待全部 Token 生成完毕才能呈现结构化数据，导致交互响应明显滞后。

引入流式解析后，解析器不再面对静态字符串，而是持续接收异步或同步迭代器推送的碎片化输出单元。如何在不完整的上下文中维持状态一致性，成为流式输出解析器的核心挑战。

### 1.1 批处理与流式解析差异

批处理解析器只需要实现单一的 `parse(text)` 方法，其假设前提是输入字符串已经包含完整的结束符与闭合括号。一旦出现截断，标准解析器直接抛出语法异常即可。

流式解析器则将“解析”拆分为连续的状态转移过程。每一次迭代输入一个微型文本块，解析器需要即时判断当前积累的内容是否足以构造出有效的高层数据结构，或者仅输出与上一帧相比的增量变化。

| 解析模式 | 核心接口 | 缓冲状态 | 输出粒度 | 典型适用场景 |
| --- | --- | --- | --- | --- |
| 批处理解析 | `parse` / `aparse` | 无状态，单次传入全文 | 完整最终对象 | 离线批处理、后台异步任务 |
| 无状态流式转换 | `BaseTransformOutputParser` | 仅局部切片或无缓冲 | 逐块文本或片段 | 对话气泡逐字输出、日志流 |
| 累积增量解析 | `BaseCumulativeTransformOutputParser` | 维护全量消息累加器 | 完整快照或 Patch 差异 | 流式表单填充、实时看板渲染 |
| 严格模式校验 | `PydanticOutputParser` | 依赖累积结果延后校验 | 强类型数据模型实例 | 最终入库持久化、API 强契约 |

如上表所示，不同解析模式在缓冲开销与输出实时性之间存在明确取舍。架构选型时需依据前端消费方式决定采用逐块透传、快照覆盖还是差异补丁。

### 1.2 增量消息块的基本结构

模型接口在流式模式下返回的数据单元通常不是裸字符串，而是封装了角色、内容与附加元数据的消息块对象（如 `AIMessageChunk`）。在多模态或工具调用场景下，单个增量块的文本字段甚至可能为空字符串。

解析器在消费上游迭代器时，必须先统一归一化处理原始类型。无论是 `str` 类型还是携带 `content` 属性的 `BaseMessageChunk`，都应通过标准提取逻辑转化为可拼接的文本或结构化片段，避免后续逻辑频繁进行类型分支判断。

```mermaid
flowchart TD
    A["模型流式迭代器 (AIMessageChunk / str)"] --> B{"解析器类型判定"}
    B -->|"无状态转换 (StrOutputParser)"| C["提取文本 content 直接透传"]
    B -->|"累积解析 (JsonOutputParser)"| D["累加器合并历史块 (chunk_prev + chunk_curr)"]
    D --> E["剥离 Markdown 围栏并执行栈式补全"]
    E --> F{"调用 json.loads 解析"}
    F -->|"解析成功"| G{"是否启用 diff 模式"}
    F -->|"仍无法解析"| H["等待下一增量块到达"]
    G -->|"diff=False"| I["若与上一帧不同则产出完整字典"]
    G -->|"diff=True"| J["计算 JSON Patch 并产出增量操作"]
```

上述流程图描述了 LCEL（LangChain Expression Language）管道中流式数据进入输出解析器后的两条核心分发路径。左侧分支面向纯文本低延迟透传，右侧分支则承担状态累积与结构化修复职责。

## 二、流式解析器基类体系与接口契约

LangChain 核心库通过多层抽象类将“单次文本解析”与“流式迭代转换”解耦。理解继承链路中的职责划分，有助于定位解析异常发生的准确阶段。

在标准实现中，所有输出解析器均继承自 `RunnableSerializable`，天然具备 `invoke`、`stream`、`transform` 以及对应的异步方法。但默认继承的流式行为并不具备增量解析能力，必须由专门的基类覆写转换逻辑。

### 2.1 转换型解析器基类职责

基类 `BaseOutputParser` 在未重写 `transform` 时，直接复用 `Runnable` 的默认行为：内部先将输入流全部聚合为单一结果，再调用一次 `parse`。这意味着普通解析器接入 `.stream()` 链路后仍会退化为阻塞等待。

`BaseTransformOutputParser` 填补了这一空白。该基类覆写了 `transform` 与 `atransform` 方法，将输入流交由抽象的 `_transform` 协程或生成器处理，从而允许子类在每个切片到达时立即产出结果，无需等待流结束标志。

```python
from typing import Iterator, Union
from langchain_core.messages import BaseMessage
from langchain_core.output_parsers import BaseTransformOutputParser

class UpperStrTransformParser(BaseTransformOutputParser[str]):
    """将流式消息块逐片提取并转为大写的无状态解析器。"""

    def parse(self, text: str) -> str:
        return text.upper()

    def _transform(
        self, input: Iterator[Union[str, BaseMessage]]
    ) -> Iterator[str]:
        for chunk in input:
            content = chunk.content if isinstance(chunk, BaseMessage) else chunk
            if isinstance(content, str) and content:
                yield self.parse(content)
```

上述自定义解析器演示了 `BaseTransformOutputParser` 的最小实现契约。每次上游模型产出一个 `AIMessageChunk`，`_transform` 循环即刻提取文本并调用 `parse`，将处理延迟控制在单块级别。

### 2.2 累积型与增量型分支对比

对于 `StrOutputParser` 这类无状态文本解析器，单块之间相互独立，逐片转换不会破坏语义。但对于 JSON、XML 或列表等依赖上下文括号匹配的结构化格式，孤立的片段无法独立解析。

因此 LangChain 在 `BaseTransformOutputParser` 之下进一步派生出 `BaseCumulativeTransformOutputParser`。该基类在 `_transform` 循环内部维护历史消息累加器，并引入 `diff` 布尔参数控制下游接收的是完整对象快照还是增量补丁。

当 `diff=False` 时，每次解析出更完整的新字典，解析器都会向下游推送完整的最新字典快照；当 `diff=True` 时，解析器对比上一帧对象与当前帧对象，仅推送标准的 RFC 6902 JSON Patch 操作列表，大幅削减网络传输载荷。

## 三、增量文本块的拼装与缓冲模型

流式消息块在网络传输或模型解码器切分过程中，往往在任意字节或字符边界断开。中文多字节字符通常由底层 SSE（Server-Sent Events）解码器保证完整性，但语法符号与键值对仍会被任意切碎。

拼装机制需要同时兼顾消息元数据的保留与文本缓冲区的线性拼接效率，避免在长文本生成场景下出现平方级时间复杂度退化。

### 3.1 消息块拼接与缓冲机制

在 LangChain 消息模型中，`AIMessageChunk` 重载了加法运算符（`__add__`）。两个消息块相加不仅会拼接 `content` 字符串，还会合并 `additional_kwargs`、`tool_call_chunks` 与 `usage_metadata` 等结构化元数据。

在累积型解析器的循环体内，首块到达时初始化累加变量 `acc_gen`，后续每到达一个新块便执行增量合并。这种基于消息块对象的累加方式，使解析器能够统一兼容纯文本输出与模型原生的工具调用流。

```python
from langchain_core.messages import AIMessageChunk

chunks = [
    AIMessageChunk(content='{"service": '),
    AIMessageChunk(content='"order-api", '),
    AIMessageChunk(content='"replicas": 3}'),
]

acc_chunk = None
for item in chunks:
    acc_chunk = item if acc_chunk is None else acc_chunk + item

# 累加后可统一读取完整文本与合并后的元数据
merged_text = acc_chunk.content if acc_chunk else ""
print(merged_text)
```

上述代码展示了消息块累加的基本行为。实际运行时，模型每返回一个新切片，`acc_chunk.content` 即线性增长一次，随后将当前全量文本片段传递给部分结果解析函数。

### 3.2 字符流切片与状态推进

并非所有流式接口都只返回单一的文本字符串，部分多模态模型会将 `content` 组织为字典列表（如包含 `type` 与 `text` 字段的块）。在拼装前，解析器需抽取文本节点或借助 `parse_result` 接收 `Generation` 对象列表。

每次状态推进时，解析器遵循“幂等去重”原则。若新到达的切片只是空白字符、换行符，或者尚不足以改变当前已解析对象的键值结构，解析器应比较新旧解析结果是否相等，仅在对象发生实质变化时才执行 `yield`。

该去重策略能够防止下游前端框架因接收到重复的相同字典而触发无效的组件重渲染，在高刷新率的流式界面中尤为关键。

## 四、半成品 JSON 的自动补全算法

当模型正在输出一段 JSON 对象时，缓冲区在 99% 的时间里处于语法不完整状态。直接调用标准库 `json.loads()` 必然触发 `JSONDecodeError`。LangChain 的 `JsonOutputParser` 依赖核心工具函数 `parse_partial_json` 实现无报错的增量修复。

该算法本质上是一个轻量级单遍扫描状态机，无需构建复杂的抽象语法树（AST），即可在线性时间复杂度内推导出最合理的合法 JSON 闭合形式。

### 4.1 半成品 JSON 语法特征

半成品 JSON 的截断位置具有高度随机性，可能发生在键名中间、冒号之后、字符串引号内部，或是嵌套数组与对象的逗号末尾。不同的截断位置对应截然不同的合法化修复动作。

| 截断位置类型 | 典型残缺输入示例 | 直接补全括号结果 | 正确补全策略 |
| --- | --- | --- | --- |
| 字符串值内部 | `{"name": "al` | `{"name": "al}`（非法） | 先补全双引号 `"`，再闭合 `}` |
| 转义字符末尾 | `{"path": "C:\` | 末尾反斜杠吞掉闭合引号 | 剔除孤立尾部反斜杠后闭合引号与 `}` |
| 键值对冒号后 | `{"name": "a", "age":` | `{"name": "a", "age":}`（非法） | 剥离未赋值的 `"age":` 残余项后闭合 `}` |
| 尾部多余逗号 | `{"items": [1, 2,` | `{"items": [1, 2,]}`（非法） | 移除末尾逗号后闭合 `]` 与 `}` |
| 残缺键名引号内 | `{"id": 1, "na` | `{"id": 1, "na"}`（缺冒号） | 补全引号后若无冒号则补充 `: null` 或丢弃 |

上表总结了五类高频截断场景。可以观察到，简单的括号配对计数无法解决字符串内部括号干扰、孤立冒号以及尾随逗号等问题，必须引入上下文状态追踪。

### 4.2 栈式引号与括号补全流程

为了准确区分结构控制符号与字符串字面量内部的普通字符，补全算法在从左至右遍历字符时维护三个核心状态变量：`is_inside_string`（是否处于双引号内部）、`escaped`（前一个字符是否为反斜杠转义符）以及 `stack`（记录待闭合的 `{` 或 `[` 栈）。

当遍历遇到未转义的双引号 `"` 时，切换 `is_inside_string` 标志位。只有当 `is_inside_string` 为 `False` 时，遇到 `{` 或 `[` 才压入对应期望闭合符（`}` 或 `]`）到栈中，遇到闭合符则执行出栈匹配。

```python
def repair_partial_json(raw: str) -> str:
    """基于状态栈补全半成品 JSON 的引号与括号。"""
    stack, in_str, esc = [], False, False
    for ch in raw:
        if esc:
            esc = False
            continue
        if in_str:
            if ch == "\\":
                esc = True
            elif ch == '"':
                in_str = False
        elif ch == '"':
            in_str = True
        elif ch == "{":
            stack.append("}")
        elif ch == "[":
            stack.append("]")
        elif ch in ("}", "]") and stack and stack[-1] == ch:
            stack.pop()

    fixed = raw[:-1] if (in_str and esc) else raw
    if in_str:
        fixed += '"'
    return fixed + "".join(reversed(stack))
```

上述代码展示了栈式扫描的核心骨架。通过逆序弹出 `stack` 中的闭合符号并拼接到尾部，算法能够确保多层嵌套的对象与数组严格按照后进先出（LIFO）顺序闭合。

### 4.3 尾部残缺键值的剥离规则

仅完成引号和括号闭合还不足以通过标准 JSON 解析器校验。当截断恰巧发生在对象属性的冒号之后（如 `{"status": "ok", "code":`）或数组元素逗号之后（如 `[10, 20,`），单纯追加 `}` 或 `]` 会产生语法错误。

因此，在执行 `fixed + "".join(reversed(stack))` 之前，补全器需要配合一个回退重试或尾部分析逻辑：对于已经处于 `in_string=False` 状态的尾部，依次剥离空白符、`null`/`true`/`false` 残片、孤立的冒号以及末尾逗号。

部分实现采用在调用 `json.loads()` 失败时逐步修剪尾部残余的策略，也有实现在状态机中记录最后一个有效值的结束偏移量。无论采用哪种方式，目标都是在保证已完整解析的键值对不丢失的前提下，安全舍弃末尾尚未形成完整赋值的半截键名。

## 五、结构化增量与模型校验机制

在获得可被 `json.loads` 成功反序列化的字典对象后，流式解析器还需解决两个高阶问题：如何向调用方高效传达增量变更，以及如何与 Pydantic 等强类型校验体系协同工作。

### 5.1 增量解析器的状态差异输出

当生成的 JSON 体积较大（例如包含数十条明细的数组或嵌套文档）时，每次到达新 Token 都向下游广播整个完整字典会带来显著的序列化与渲染开销。启用 `JsonOutputParser(diff=True)` 后，解析器内部引入 `jsonpatch` 库计算两帧之间的最小结构变更。

每当新的半成品字典 `next_parsed` 与上一帧 `prev_parsed` 存在差异时，解析器生成一组符合 RFC 6902 规范的操作指令（`add`、`replace`、`remove`），以列表形式产出。

```json
[
  {"op": "add", "path": "/title", "value": "流式"},
  {"op": "replace", "path": "/title", "value": "流式解析"},
  {"op": "add", "path": "/tags", "value": []},
  {"op": "add", "path": "/tags/0", "value": "LangChain"}
]
```

上述 JSON 片段展示了前四帧增量切片合并产生的典型 Patch 操作序列。前端或状态管理库只需按顺序执行 `apply_patch`，即可在本地重建完整的结构化视图，同时天然具备针对变更路径的局部动画或高光能力。

### 5.2 模型流式验证的边界条件

在实际业务系统中，开发者常将 `PydanticOutputParser` 接入 LCEL 链以约束输出字段类型。然而，流式场景下的部分 JSON 补全与 Pydantic 的强类型校验之间存在天然张力。

若模型设计了三个必填字段，在流式生成第一个字段期间，补全后的字典必然缺少后两个字段。若每一帧都强制执行 `model_validate`，将会持续抛出 `ValidationError`，导致流式输出完全中断或被迫回退为 `None`。

```python
from pydantic import BaseModel, Field, ValidationError
from langchain_core.output_parsers import JsonOutputParser

class AnalysisResult(BaseModel):
    summary: str = Field(description="摘要内容")
    confidence: float = Field(description="置信度")

parser = JsonOutputParser(pydantic_object=AnalysisResult)

# 假设流式中间帧与最终帧依次到达
frames = ['{"summary": "初步结论"', '{"summary": "初步结论", "confidence": 0.92}']
for idx, raw in enumerate(frames):
    partial_dict = parser.parse(raw)
    try:
        validated = AnalysisResult.model_validate(partial_dict)
        print(f"帧 {idx} 校验通过:", validated.model_dump())
    except ValidationError:
        print(f"帧 {idx} 尚不完整，保留字典态:", partial_dict)
```

如上述代码所示，在流式过程中通常分为两个阶段处理：中间帧保持字典形态以支持界面即时预览，待流式迭代结束且最后一个完整块到达后，再触发一次完整的 Pydantic 模型校验以确立强类型契约。若必须在流式过程中即获取模型实例，则需将模型字段全部声明为带有默认值的 `Optional` 类型。

## 六、容错边界与非规范输出清洗

大语言模型在生成 JSON 时并不总是严格遵守指令，常见干扰包括在 JSON 前后附带 Markdown 代码围栏标记、输出前导解释语，或误用单引号与未转义换行符。流式解析器必须在数据抵达的早期阶段执行轻量级清洗，防止污染后续状态机。

### 6.1 混合输出与围栏剥离

即便在提示词中明确禁止修饰符，许多大模型仍习惯以代码块标识包裹 JSON 响应，甚至在末尾追加总结说明。批处理模式下可以通过正则表达式 `re.search` 提取围栏内部文本，但在流式模式下，结束标记尚未生成，正则全匹配会直接失效。

为此，`parse_partial_json` 采取前向边界定位策略：在扫描文本前，先查找首个出现的 `{` 或 `[` 字符（或跳过起始的代码围栏标识行），将解析起点锚定在首个合法 JSON 起始定界符处。

```python
def extract_json_stream_prefix(buffer: str) -> str:
    """在流式缓冲中剥离前导解释文本与代码围栏头。"""
    stripped = buffer.lstrip()
    fence_prefix = chr(96) * 3
    if stripped.startswith(fence_prefix):
        first_newline = stripped.find("\n")
        if first_newline != -1:
            stripped = stripped[first_newline + 1 :]
        else:
            # 尚处于首行围栏声明阶段，等待换行符到达
            return ""

    start_obj = stripped.find("{")
    start_arr = stripped.find("[")
    candidates = [idx for idx in (start_obj, start_arr) if idx != -1]
    return stripped[min(candidates) :] if candidates else ""
```

上述辅助逻辑能够安全越过诸如“以下是生成的配置：”之类的自然语言前导词以及开头的围栏标记行。在首行围栏尚未出现换行符前返回空字符串，可避免将 `json` 语言标识误认为有效内容。

### 6.2 异常恢复与降级解析方案

除了前导字符干扰外，流式生成还可能遇到模型内部输出的非法控制字符、数字前导零或尾部被最大输出长度（`max_tokens`）硬截断的情况。下面梳理几类高频异常及其对应的解析器边界。

| 非规范输出类型 | 表现特征 | 默认解析器处理结果 | 建议工程降级策略 |
| --- | --- | --- | --- |
| 前导围栏与解释语 | 含 `json` 围栏头及说明文字 | 定位首个 `{` 或 `[` 后正常解析 | 开启结构化输出模式或前置剥离 |
| 字符串内裸换行符 | 双引号内部出现未转义 `\n` | `json.loads` 报错 `Invalid control character` | 传入 `strict=False` 放宽控制字符校验 |
| 尾部附加总结文本 | 闭合 `}` 后仍有自然语言文字 | 状态栈提前归零后剩余文本破坏解析 | 栈归零时记录结束偏移并截断尾部 |
| 达到最大 Token 上限 | 流在任意位置强制终止 | 补全函数兜底闭合出已生成字段 | 校验 `finish_reason` 决定是否触发续写 |

针对上述边界情况，生产服务通常需要在配置层声明解析容错策略，而非在业务代码中硬编码大量兜底分支。以下给出一个典型的流式解析管线配置结构示例。

```yaml
stream_parser:
  mode: cumulative_json
  emit_diff: true
  allow_partial_validation: false
  json_repair:
    strip_leading_text: true
    strict_control_chars: false
    max_nesting_depth: 32
  buffer_guard:
    max_buffer_bytes: 1048576
    idle_chunk_timeout_ms: 8000
  fallback:
    on_final_parse_error: return_raw_with_alert
```

通过将最大嵌套深度、控制字符严格度与缓冲区上限显式配置化，可在面对异常模型响应时快速调整解析宽容度，防止畸形输出拖垮整个异步工作进程。

## 七、流式解析开销分析与调度优化

随着生成文本长度增加，每到达一个 Token 就对累积全量字符串执行一次从头扫描与 `json.loads`，其总计算量呈现近似平方级增长特征。在高并发场景下，这一隐藏的 CPU 消耗可能演变为异步事件循环的阻塞源。

### 7.1 缓冲大小与延迟权衡模型

为量化分析解析频率对 CPU 时间的占用，下面基于假设输入进行理论推导演示。假设一次模型流式响应共生成 $N = 1000$ 个字符，每次增量推送 $k$ 个字符，且单次全量补全与反序列化的时间近似与当前缓冲区长度 $L$ 成正比，记为 $c \cdot L$（其中 $c$ 为单位字符解析开销系数）。

若每到达 1 个字符（$k = 1$）即触发一次解析，总解析字符扫描量为等差数列求和：

$$S_1 = \sum_{i=1}^{N} i = \frac{N(N+1)}{2} \approx 500{,}500\text{ 字符次}$$

若引入微批节流机制，每累积 $k = 20$ 个字符或间隔固定时间窗口才执行一次部分解析，触发次数降至 $N / k = 50$ 次，此时总扫描量变为：

$$S_{20} = \sum_{j=1}^{50} 20j = 20 \times \frac{50 \times 51}{2} = 25{,}500\text{ 字符次}$$

在该假设推导演示下，将解析步长从 1 字符调整为 20 字符，累计扫描计算量下降约 94.9%，而单次推送带来的视觉延迟增量通常不超过数十毫秒。合理设置微批步长或基于时间片的防抖（Debounce），是平衡实时性与吞吐量的关键手段。

### 7.2 高并发场景下的内存控制

在异步 Web 框架（如 FastAPI 配合 SSE）中，若同时维持数千条并发流式连接，每个连接持有的历史累加缓冲区 `acc_chunk` 与上帧对象副本 `prev_parsed` 都会长期驻留内存，直到整条流式会话结束才会被垃圾回收器释放。

此外，当下游客户端中途断开网络连接时，若上游模型生成器与解析器的异步迭代器未能及时捕获 `GeneratorExit` 或取消信号，缓冲区会持续膨胀直至触发 `max_tokens` 限制，造成严重的算力与内存浪费。

```bash
# 使用标准本地回环命令验证 SSE 流式解析器在长连接与中断时的资源释放行为
python -m pytest tests/test_stream_parser.py -k "partial_json or client_disconnect" -v --tb=short
```

如上所示，在工程验证阶段应当专门针对“半途断连”与“超长 JSON 流”编写自动化测试，确认迭代器的 `aclose()` 钩子能够正确向下游及模型客户端传播取消信号，并及时清空局部累加器引用。

## 八、技术要点总结与上线检查清单

流式输出解析器并非单纯的字符串切割工具，而是融合了增量消息拼装、有限状态机语法修复、结构差异计算与异步资源治理的复合组件。在构建面向生产环境的 AI 应用时，需要从协议契约、容错清洗与性能防抖三个层面协同把关。

### 8.1 核心技术要点汇总

第一，区分基类语义是架构正确性的前提。无状态文本透传应继承 `BaseTransformOutputParser`，需要上下文闭合的结构化解析则必须依托 `BaseCumulativeTransformOutputParser` 维护累积状态，避免普通解析器退化为阻塞等待。

第二，半成品 JSON 补全依赖状态栈与尾部修剪协同工作。状态机必须精确追踪双引号内部态与反斜杠转义态，在括号配对闭合前妥善处理孤立冒号、残缺键名与尾随逗号。

第三，合理运用差异补丁与分阶段校验。大对象流式渲染建议开启 `diff=True` 以减少载荷体积，而强类型 Pydantic 校验应在流式中间帧保持字典兼容态，待最终帧完整抵达后再执行严格模型验证。

### 8.2 生产环境上线检查清单

| 检查项 | 验收标准 | 未达标风险 | 建议验证方式 |
| --- | --- | --- | --- |
| 流式基类继承确认 | 确认解析器重写了 `_transform` 或继承转换基类 | `.stream()` 退化为全量阻塞，TTFT 失效 | 检查首个 Chunk 到达后解析器是否立即产出 |
| 围栏与前导清洗 | 正确剥离起始代码围栏与自然语言前导语 | 流式全程无法解析出 JSON，直到结束报错 | 构造含围栏头与说明语的模拟切片集测试 |
| 强校验阶段隔离 | 中间帧不因缺少必填字段抛出 `ValidationError` | 流式推送在首个字段未完成前直接崩溃 | 在流式循环中注入仅含首字段的半成品块 |
| 增量解析防抖节流 | 长文本输出配置了字符步长或时间窗口节流 | 高并发下 `parse_partial_json` 耗尽事件循环 CPU | 基于假设长度构造 10KB 长 JSON 流评估 CPU 耗时 |
| 客户端断连回收 | 客户端取消订阅时同步中止上游模型流与缓冲 | 产生孤儿生成任务，消耗多余 Token 与内存 | 触发 SSE 连接主动中断并监测生成器关闭回调 |

遵循上述检查清单逐项核验后，即可在保障结构化数据准确性的同时，稳定释放大模型流式输出带来的低延迟交互体验。
