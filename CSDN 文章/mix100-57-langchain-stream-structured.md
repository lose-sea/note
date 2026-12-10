# LangChain 流式结构化输出实战：边生成边解析与前端渲染

> 结构化输出最折磨人的地方，不是 JSON 写不对，而是用户要盯着空白等完整结果。
> 真正好用的系统，会在字段成型的瞬间就把它送上界面。
> 这篇把“边生成边解析”的后端、事件协议、前端卡片和失败兜底一次讲透。

## 一、等待完整 JSON 的代价

很多团队做结构化输出时，流程都非常相似：调用模型，拼接完整文本，执行 `json.loads`，用 Pydantic 校验，最后返回前端。

这套流程在批处理里没问题，放到聊天产品里却很难受。模型生成一个长报告，可能要 6 到 12 秒。

用户在前 6 秒看不到任何字段，只会觉得系统卡住了。**总耗时没变，但首字段延迟变成了整个生成时间。**

更麻烦的是，结构化结果往往天然适合分块展示。标题、摘要、风险点、建议列表，本来就不需要等最后一项生成完。

如果把完整 JSON 当作最小交付单位，等于主动放弃了渐进呈现的价值。尤其当字段顺序是“标题、摘要、明细、建议”时，前面的信息其实早就可用了。

来看一个真实的时间线对比：

| 阶段 | 非流式等待 | 流式结构化 |
|---|---|---|
| 0.3 秒 | 空白 loading | 标题骨架出现 |
| 1.2 秒 | 空白 loading | 摘要字段开始填充 |
| 3.5 秒 | 空白 loading | 风险卡片逐条出现 |
| 8.0 秒 | 一次性渲染全部 | 只剩少量收尾字段 |

注意，流式并不会让模型更快，它改变的是**用户什么时候能开始消费信息**。

我把这种体验拆成三个指标：首字段延迟、字段稳定时间、最终一致时间。

首字段延迟决定用户是否觉得“系统活了”。字段稳定时间决定界面是否抖动。最终一致时间决定数据什么时候可以落库。

只看总耗时，你永远发现不了“看起来卡死”的问题。一个 8 秒返回的接口，如果 0.3 秒就开始长字段，体验会远远好过 3 秒才开始吐字的接口。

这也是为什么很多产品明明没有优化模型速度，只把输出方式改成流式，用户满意度就明显提升。

## 二、两条流式路线怎么选

LangChain 生态里，实现流式结构化主要有两条路线。

第一条是围绕 `astream_events` 做增量 Pydantic 部分解析。它适合已经有复杂 LCEL 链或 Agent，需要保留中间步骤可观测性的场景。

第二条是绕开结构化封装，直接让模型以 JSON 模式输出 token，再用有状态增量解析器消费文本片段。它更轻，也更容易控制前端协议。

两条路线不是非此即彼。生产系统常见的做法是：用第二条负责字段渲染，用第一条负责步骤提示。

| 对比项 | astream_events 路线 | JSON 模式 token 路线 |
|---|---|---|
| 核心 API | `chain.astream_events()` | `model.astream()` |
| 拥有事件上下文 | 强，能看到链和工具 | 弱，只有模型输出 |
| 解析时机 | 事件流中的 chunk | 原始文本 chunk |
| 接入成本 | 中到高 | 低 |
| 适合场景 | Agent、复杂链 | 单模型字段抽取 |
| 主要风险 | 事件过滤复杂 | 中间态 JSON 非法 |

如果任务只是“从一段文本抽出固定字段”，我优先选 JSON 模式 token 路线。

如果任务包含检索、工具调用、多轮推理，还希望前端展示“正在检索资料”，那就值得上 `astream_events`。

选择时还有一个隐含标准：你是否需要把模型内部步骤暴露给用户。结构化字段只回答“结果是什么”，事件流还能回答“系统正在做什么”。

在 Agent 场景里，后者往往更重要。用户看到“正在检索知识库”，就会理解为什么标题还没出来。

下图是两条路线汇合到统一字段事件的过程：

```mermaid
flowchart LR
    A[用户请求] --> B{链路复杂度}
    B -->|单模型| C[model.astream]
    B -->|多步骤| D[astream_events]
    C --> E[token 缓冲]
    D --> E
    E --> F[增量解析]
    F --> G[字段差异]
    G --> H[SSE 推送]
    H --> I[骨架卡片]
```

图里最关键的是“字段差异计算”。解析器给出的通常是整份部分对象，前端真正需要的是哪个字段开始了、哪个字段变了、哪个字段完成了。

如果没有这一步，前端只能每收到一个 chunk 就重画整个 JSON。那样既浪费带宽，又会造成严重闪烁。

## 三、结构化封装为何不流式

`with_structured_output` 是 LangChain 里最省心的结构化入口。它能直接返回 Pydantic 对象，也能处理工具调用或 JSON Schema 约束。

但它的设计目标是**返回一个可信的最终对象**，不是逐字段推送中间状态。

因此，很多模型配置下它内部会缓冲完整结果，再做一次解析和校验。你调用 `.stream()` 时，常常只能拿到最后那一个对象，或者拿到碎片化但不适合直接渲染的原始块。

这不是 bug，而是抽象层级不同。框架为了保证“拿到的就是合法的”，必然要牺牲中间的可见性。

| 能力 | with_structured_output | astream 原始文本 |
|---|---|---|
| 最终类型安全 | 强 | 需自行校验 |
| schema 强约束 | 取决于 method | 取决于模型配置 |
| 首字段延迟 | 通常较高 | 可做到很低 |
| 中间态可观测 | 弱 | 强 |
| 失败修复控制 | 框架托管 | 完全自定义 |

我的建议很直接：**需要最终对象时用结构化封装，需要渐进 UI 时自己接管 token 流。**

如果一定要兼顾，就保留两条通道：流式通道负责体验，最终校验通道负责落库。两者使用同一份 schema，但生命周期不同。

下面这段模型初始化展示了 JSON 模式的位置。它不是 schema 强约束，只保证尽量输出 JSON 对象。

```python
from langchain_openai import ChatOpenAI

MODEL = ChatOpenAI(
    model="gpt-4o-mini",
    streaming=True,
    model_kwargs={"response_format": {"type": "json_object"}},
)

SYSTEM = """只输出一个 JSON 对象，不要前言和代码块。
字段顺序固定：title, summary, risks, actions。
未知信息填空字符串或空数组。"""
```

这里的字段顺序约定很重要。增量解析器面对“按 schema 顺序生成”的文本时，中间态更稳定。

我还会把提示词里的字段顺序和 Pydantic 模型保持一致。模型并不是严格的状态机，但稳定的顺序能显著降低部分解析抖动。

## 四、部分解析到底在做什么

部分解析不是魔法。它做的事情可以概括为：把尚未闭合的 JSON 文本补全成合法结构，再交给标准解析器。

例如，模型当前输出了 `{"title":"缓存","summary":"命中率下`，标准 `json.loads` 一定失败。

部分解析器会尝试补上引号和右括号，得到 `{"title":"缓存","summary":"命中率下"}`，再解析成可用对象。

这个“补全”过程并不总是正确。字符串里的引号、数组中的逗号、嵌套对象的闭合顺序，都可能让补全结果偏离模型真实意图。

LangChain 自带的 `parse_partial_json` 可以完成基础工作。第三方库如 `partialjson` 更偏向增量状态维护，`jsoniter` 系列库则常用于更激进的容错和流式场景。

| 库或工具 | 优势 | 边界 |
|---|---|---|
| `parse_partial_json` | 与 LangChain 集成顺手 | 复杂嵌套可能抖动 |
| `partialjson` | 明确面向部分 JSON | 仍需最终校验 |
| `jsoniter` 类库 | 容错强、速度快 | 语言生态差异大 |
| 自写状态机 | 协议完全可控 | 维护成本高 |

我通常先用 LangChain 自带实现跑通链路，再按真实日志决定要不要换更专门的库。

关键原则是：**中间态只负责渲染，最终态才负责落库。**

### 4.1 识别字段边界

前端不应该每来一个 token 就重画整个页面。后端最好能把“整份部分对象”转换成字段级差异事件。

这一步需要维护上一次快照，对比每个字段是否出现、是否变化、是否已经定型。

当字段第一次出现时，发送 `field_start`。当值发生变化时，发送 `field_delta`。当流结束或连续稳定时，发送 `field_done`。

这种生命周期设计还有一个好处：前端不需要理解 JSON，它只要理解字段事件即可。

### 4.2 解析非法中间态

模型可能先输出代码块标记，也可能在中途产生截断字符串。直接把全部缓冲喂给解析器，会把界面卡在空状态。

更稳的做法是提取第一个 `{` 到当前末尾之间的片段，并保留一个“最后可用快照”。

即使某次解析失败，界面仍然展示上一次可信的部分结果，而不是突然清空。

```python
import json
from langchain_core.utils.json import parse_partial_json

# 中间态解析：提取 JSON 起点，失败时保留最后可用快照
def parse_buffer(buffer, last_good):
    start = buffer.find("{")
    if start < 0:
        return last_good
    candidate = buffer[start:]
    try:
        value = parse_partial_json(candidate)
        return value if isinstance(value, dict) else last_good
    except Exception:
        return last_good

# 字段差异：把整份部分对象转换为字段级事件
class FieldDiff:
    def __init__(self):
        self.prev = {}

    def diff(self, current):
        events = []
        for key, value in current.items():
            old = self.prev.get(key)
            if key not in self.prev:
                events.append({"type": "field_start", "field": key, "value": value})
            elif old != value:
                events.append({"type": "field_delta", "field": key, "value": value})
            self.prev[key] = value
        return events

# SSE 帧：每帧必须以空行结束，中文不做 Unicode 转义
def sse(event, payload):
    body = json.dumps({"event": event, **payload},
                      ensure_ascii=False, separators=(",", ":"))
    return f"data: {body}\n\n"
```

注意这里返回的是“最后可用快照”。这比每次失败都抛出错误更适合流式界面。

不过也要防另一个极端：如果解析器长期返回旧快照，前端会误以为系统停止了。你可以记录连续失败次数，超过阈值后切换降级路径。

## 五、统一事件协议设计

后端不要把原始 token 直接丢给前端。更好的协议是围绕字段生命周期设计事件。

我用了三类字段事件：`field_start`、`field_delta`、`field_done`。

`field_start` 表示某个字段第一次解析出来，前端可以创建卡片或骨架。

`field_delta` 表示字段值仍在变化，前端只更新对应区域，不重排整页。

`field_done` 表示这个字段已经稳定，前端可以取消闪烁动画或标记完成。

| 事件 | 触发条件 | 前端动作 |
|---|---|---|
| `field_start` | 字段首次出现 | 创建骨架卡片 |
| `field_delta` | 字段值变化 | 局部更新文本 |
| `field_done` | 字段稳定或流结束 | 固化样式 |
| `error` | 最终校验失败 | 展示降级提示 |
| `done` | 全字段完成 | 关闭连接 |

事件 JSON 要尽量小，同时带足调试信息。下面是一个可直接作为契约的示例。

```json
{"event":"field_delta","run_id":"run_7f3a",
 "field":"summary","value":"缓存命中率下降",
 "seq":42,"ts":1765340000}
```

`seq` 用来发现乱序和重复，`run_id` 用来把同一轮生成聚合到一起。

前端拿到事件后，不要直接相信顺序。网络层可能重放，SSE 重连也可能带来重复事件。

字段值建议保持“当前完整值”，而不是只发增量文本。这样前端即使丢了一帧，也能靠下一帧恢复到正确状态。

如果字段是数组，建议发当前数组快照，并给元素带稳定 ID。否则前端无法判断某一项是新增还是修改。

### 5.1 SSE 帧格式

SSE 的每一帧都必须以空行结束。`data:` 后面放完整 JSON 字符串，中文不需要额外转义成 Unicode。

如果字段值里包含换行，交给 `json.dumps` 处理即可，不要自己拼接字符串。服务端也不要在中间加额外的日志文本，否则事件解析会失败。



### 5.2 推送骨架

服务端生成器里最重要的不是“推得快”，而是“推得有序”。

我会在流结束时做一次最终 Pydantic 校验，然后为每个已知字段补发 `field_done`。

这里还要设置响应头，关闭缓存和代理缓冲。否则你代码里明明是流式，浏览器却要等整个响应结束才收到内容。

服务端接口要声明 `text/event-stream`，并设置 `Cache-Control: no-cache`。如果前面挂了 Nginx，还要加 `X-Accel-Buffering: no`，否则代理层会攒够一批数据再吐，浏览器看到的就不是流式。

样式层只要表达三种状态即可。等待态降低透明度，更新态用蓝色边框，完成态换成绿色边框，用户就能直观看出字段是否稳定。

```css
[data-state=field_start] { opacity: .55; background: #f6f7f9; }
[data-state=field_delta] { opacity: .9; border-left: 3px solid #409eff; }
[data-state=field_done]  { opacity: 1; border-left: 3px solid #67c23a; }
```

这种视觉反馈看起来很小，但它把“系统还在工作”变成了可观察事实。相比一个转圈图标，字段从灰变蓝再变绿，更能降低用户的焦虑感。

样式只依赖 `data-state`，不依赖字段名。以后增加新字段，只要前端注册容器，不需要重写样式规则。

## 六、前端卡片如何渐进渲染

前端的目标不是“把文字贴上去”，而是让骨架随着字段到达逐渐变成结果卡片。

我建议先定义固定字段集合，再为每个字段建立独立 DOM 容器。这样后端事件只更新对应节点，避免整页重排。

列表字段尤其要注意。不要每次都 `innerHTML = ...` 重画列表，而要按元素 ID 做增量更新，否则用户输入过的局部状态会被冲掉。

```javascript
const FIELDS = ["title", "summary", "risks", "actions"];
const state = Object.fromEntries(FIELDS.map(f => [f, ""]));
const seen = new Set();

function apply(msg) {
  if (seen.has(msg.seq)) return;
  seen.add(msg.seq);
  state[msg.field] = msg.value;
  const el = document.querySelector(`[data-field="${msg.field}"]`);
  if (!el) return;
  el.textContent = Array.isArray(msg.value) ? msg.value.join(" · ") : msg.value;
  el.dataset.state = msg.event;
}

const es = new EventSource("/stream-report?q=" + encodeURIComponent(query));
es.onmessage = (e) => {
  if (e.data === "[DONE]") return es.close();
  const msg = JSON.parse(e.data);
  if (msg.event.startsWith("field_")) apply(msg);
  if (msg.event === "error") showDegrade(msg.reason);
};
```

`seen` 集合用于丢弃重复 `seq`。如果事件量很大，可以只保留最近几百个序号。

生产环境还要把 `run_id` 带到前端，避免上一次请求的迟到事件污染当前页面。

### 6.1 骨架到成卡的过渡

CSS 不需要复杂。给容器一个 `data-state` 属性，就能区分“等待”“更新中”“完成”三种视觉状态。

这个细节很值钱：用户看到边框从蓝变绿，会明确感知“这一块已经稳定了”。

```css
[data-state=field_start] { opacity: .55; background: #f6f7f9; }
[data-state=field_delta] { opacity: .9; border-left: 3px solid #409eff; }
[data-state=field_done]  { opacity: 1; border-left: 3px solid #67c23a; }
```

### 6.2 渲染节的奏控制

字段更新太频繁也会变成问题。人类阅读速度远低于 token 生成速度，没必要把每个中间态都画出来。

前端可以做 30 到 80 毫秒的节流。后端也可以对字符串字段做长度阈值，只有变化超过一定字符数才发事件。

这样既保留“正在生成”的感觉，又不会让页面像乱码一样闪。

## 七、失败重试与降级策略

流式结构化最大的风险，是前面渲染得很顺，最后完整 JSON 却没通过 schema 校验。

这时候千万别假装成功。你需要提前设计两条兜底路径：重试和降级。

重试适合偶发格式错误，例如模型多输出了一段解释，或者最后少了一个右括号。

降级适合连续失败，例如模型始终无法给出合法 JSON。此时可以把已解析字段作为草稿展示，并明确提示“部分字段未通过校验”。

| 失败类型 | 典型表现 | 推荐策略 |
|---|---|---|
| 截断 | 最后一个字段缺右括号 | JSON Repair 后重试校验 |
| 前言污染 | JSON 前有解释文字 | 截取 `{` 后重试 |
| 类型错误 | `score` 变成字符串 | 一次纠错重试 |
| 字段缺失 | 少一个必填字段 | 降级为草稿 |
| 连续失败 | 多次输出仍非法 | 停止流并提示 |

最终校验必须独立于部分解析。下面这些代码把修复、校验、有状态循环和状态重置放在一起。

```python
from pydantic import BaseModel, Field, ValidationError

class Report(BaseModel):
    title: str = Field(min_length=1)
    summary: str = Field(min_length=1)
    risks: list[str]
    actions: list[str]

def final_check(raw):
    try:
        return Report.model_validate_json(raw), None
    except ValidationError as exc:
        return None, str(exc)

def new_state():
    return {"buffer": "", "last_good": {}, "diff": FieldDiff(), "seq": 0}

async def generate_report_events(query):
    state = new_state()
    messages = [("system", SYSTEM), ("human", query)]
    async for chunk in MODEL.astream(messages):
        state["buffer"] += chunk.content or ""
        current = parse_buffer(state["buffer"], state["last_good"])
        for item in state["diff"].diff(current):
            state["seq"] += 1
            yield sse(item["type"], {**item, "seq": state["seq"]})
        state["last_good"] = current

    report, error = final_check(state["buffer"])
    if report is None:
        yield sse("error", {"reason": "final_validation_failed"})
        yield sse("done", {})
        return
    for field in report.model_dump():
        state["seq"] += 1
        yield sse("field_done", {"field": field, "seq": state["seq"]})
    yield sse("done", {})
```

这段代码没有把原始 token 推给前端，而是推字段事件。这样前端复杂度会低很多。

重试最关键的是重置所有状态。否则旧快照会让新流误判为“没有变化”。我见过不少“重试后字段不更新”的 bug，根因都是复用了上一轮的 diff 对象。

### 7.1 何时停止重试

重试不是越多越好。每次重试都要重新消耗 token，用户也愿意等更久。

我一般限制一次纠错重试。第一次失败后，把校验错误压缩成几条规则，追加到系统提示里再试一次。第二次仍失败就降级。

同时要把失败样本记录下来。很多 schema 问题不是随机的，而是提示词表述不清造成的。看几条真实失败输出，往往比盲目调参更有效。

### 7.2 降级时的用户表达

降级不是简单弹一个“失败”。更好的表达是告诉用户哪些内容可用、哪些内容不可信。

例如：“已生成标题和摘要，风险列表未通过校验，可重新生成。”这种提示既诚实，又不会让用户觉得前面白等了。

## 八、六个坑与上线清单

流式结构化看起来只是“多推几个事件”，真正上线后，坑几乎都藏在状态管理里。

### 8.1 部分解析抖动

中间态字符串会被反复补全和截断。比如标题从“缓存优化”短暂变成“缓存”，然后再变回来。

解决方法是给字段设置稳定窗口：只有连续 N 次解析值相同，才发 `field_done`。

### 8.2 schema 变化

模型有时会在 JSON 里新增字段，或者改变数组元素结构。前端若按固定位置渲染，就会错位。

做法是只允许白名单字段进入事件协议，未知字段记录日志但不渲染。

### 8.3 双重统计 token

同时使用 `astream_events` 和 `astream` 时，很容易把同一个 token 统计两次。

计费和埋点应该只绑定一个来源，建议用 `run_id` 去重。

### 8.4 前端重复重排

每个 token 都更新整个列表，会让页面剧烈抖动。列表字段要按元素 ID 增量更新，而不是整体替换。

### 8.5 断连后继续烧钱

用户关闭页面后，服务端生成器可能仍在跑。要监听取消事件，及时停止模型流。

### 8.6 把中间态当真值

部分解析结果只能展示，不能直接落库。落库必须等最终 schema 校验通过。

| 上线检查项 | 是否必须 | 验证方法 |
|---|---|---|
| 首字段延迟小于 1 秒 | 建议 | 前端打点 |
| 字段事件 seq 单调 | 必须 | 服务端日志 |
| 最终 Pydantic 校验 | 必须 | 单元测试 |
| 断连取消 | 必须 | 手动关闭页面 |
| 未知字段过滤 | 建议 | 注入异常输出 |
| 重试状态重置 | 必须 | 连续失败模拟 |

最后再给一个端到端验收顺序，适合直接贴到团队 checklist 里：单 token 输出不崩溃，半截字符串显示最后可用快照，完整 JSON 让所有字段进入完成态，非法 JSON 触发错误与降级，网络重连丢弃重复序号，客户端关闭后服务端停止生成。

流式结构化的价值，不在于炫技，而在于让用户尽早看到可信的进展。

把解析、事件和渲染拆开之后，你会得到一套更稳的系统：后端负责正确性，前端负责节奏感，失败路径也终于有地方安放。

最后要记住一句话：部分解析负责“先看见”，最终校验负责“可信任”。只要这两条边界不混在一起，流式结构化就不会失控。

字段事件让界面有了呼吸感，严格校验让结果有了底线。两者配合，才是真正能上线的技术方案。

当你的前端卡片能在几百毫秒内长出来，而数据库里落下的数据仍然完整可靠，这套设计就已经达到了它的目标。
