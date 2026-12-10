# LangGraph 子图状态映射与错误传播实战

> 上周排查一个线上问题：子图明明返回了 3 条检索结果，父图却只读到 0 条。查了两小时才发现，子图输出键叫 `docs`，父图 reducer 等的键叫 `findings`。LangGraph 没有报错，它只是安静地把数据丢了。
> 子图的坑几乎都长这个形状：不抛异常，只让结果悄悄变错。这篇把踩过的六种错法、映射器写法和异常边界整理成一套可执行的规则。

先说结论：子图不是"函数复用"的替代品，它是**一次跨状态契约的调用**。契约两侧 schema 不一致时，框架默认按同名键直接搬运。

同名键能搬，不同名就丢；子图多出来的键丢，父图缺的键补空。三种情况都不报错。

所以子图问题的排查成本高得离谱：日志正常、链路正常、返回值也有，只有业务结果错了。下面按我实际的排查顺序写。

## 一、子图为什么容易出状态错乱

把一个编译好的图传给 `add_node`，它就成了一个普通节点。这是 LangGraph 最省事的设计，也是最容易失守的地方。

节点函数的入参是父图 state，出参合并回父图 state。而子图内部跑的是它自己的 schema，中间的转换是隐式的。

隐式转换只有一条规则：按 key 同名对齐。

这条规则在字段名统一时很好用，一旦有人改了命名风格（`docs` 对 `findings`、`user` 对 `user_id`），数据就在边界上蒸发。

### 1.1 父子状态不是子集

很多人下意识认为子图 state 必须是父图的子集。这是错的，子图完全可以有父图没有的键。

真正的约束只有一条：**被依赖的键必须有来源**。子图要读 `query`，父图或者映射器就得给得出 `query`。

反过来，子图内部的临时变量（`retry_count`、`raw_html`、`cursor`）根本不该进父图 schema。

我现在的写法是把子图 state 拆成两半：对外契约字段放前面，纯内部字段放后面，并在类注释里标明哪些是契约。

```python
from typing import TypedDict, Annotated
from operator import add
from langgraph.graph import StateGraph, START, END
class ParentState(TypedDict):
    topic: str
    plan: list[str]
    findings: Annotated[list[dict], add]

class ChildState(TypedDict):
    topic: str
    query: str            # 契约字段
    findings: list[dict]
    retry_count: int      # 内部

child = StateGraph(ChildState)
child.add_node("search", search_node)
child.add_edge(START, "search")
child.add_edge("search", END)
child_graph = child.compile()

parent = StateGraph(ParentState)
parent.add_node("plan", plan_node)
parent.add_node("research", child_graph)  # 子图当节点
parent.add_edge(START, "plan")
parent.add_edge("plan", "research")
parent.add_edge("research", END)
app = parent.compile(checkpointer=memory)
```

注意 `ParentState.findings` 带 `add` 归约器，`ChildState.findings` 不带。这个不对称是故意的，也是后面第 5 节那个"结果翻倍"事故的伏笔。

子图返回时，`findings` 是一个完整列表；父图把它当成一次增量，追加到自己已有的列表后面。

### 1.2 三种状态隔离级别

子图和父图的关系，实际只有三档隔离，选错一档就多一类故障。我按"能不能互相看见"来分：

| 隔离级别 | 写法 | 优点 | 代价 |
| --- | --- | --- | --- |
| 共享 schema | 父子同用 `AgentState` | 零映射，调试直观 | 任何字段改名全局炸，子图无法复用 |
| 独立 schema | 子图自己的 `TypedDict` | 可复用、可单测 | 需要显式映射，键错会静默丢数 |
| 独立 + 独立检查点 | 子图 `compile(checkpointer=...)` | 子图可单独续跑 | 命名空间嵌套，排查要多看一层 |

绝大多数团队应该停在第二档。第三档只在子图会被别的入口直接调用时才值得。

第一档看起来最省事，但它是"全局状态"的老路：三个月后没人敢动任何字段。

### 1.3 一个真实串状态事故

那次事故的场景很普通：父图负责规划，子图负责检索，子图每轮把结果 `append` 到自己的 `findings`。

子图跑了 3 轮，内部 `findings` 有 9 条（每轮 3 条）。返回父图后，父图变成 9 条，看上去没问题。

问题出在重跑。父图 `research` 节点被重试了一次，子图又从零跑 3 轮，返回第二份 9 条，父图 `add` 归约成 18 条。

两端都没错，错在**契约没写清是"快照"还是"增量"**。修法是把子图输出改成 `{"findings_delta": [...]}`，语义唯一。

下面这张图是我现在画每个子图都必画的错误传播路径：

```mermaid
stateDiagram-v2
    [*] --> ParentPlan
    ParentPlan --> ChildResearch: 派发子任务
    ChildResearch --> ChildTool: 调用工具
    ChildTool --> ChildTool: 重试 最多2次
    ChildTool --> ChildFail: 超过上限
    ChildFail --> ParentFallback: 异常冒泡
    ChildResearch --> ParentMerge: 正常返回
    ParentMerge --> [*]
```

图上少画一条"部分成功后继续"，正是最容易漏的边：子图 3 轮里第 2 轮失败，第 1 轮的结果要不要留。

## 二、输入输出映射器的正确写法

映射器不需要复杂，但必须**显式**。我见过太多项目靠"字段名约定"维系，一旦新人进来就断。

我常用两种写法，取哪种看边界是否需要裁剪。

### 2.1 映射器的两种注册位置

第一种是 schema 级：`add_node` 支持传 `input` / `output` 两个 schema，框架按 schema 过滤字段。

它适合"字段多但键名一致"的场景，一行代码解决，缺点是无法做值变换（比如 `plan[0]` 取首项）。

第二种是节点级：自己写一个 wrapper 函数，手动组输入、手动收输出。啰嗦，但完全可控。

跨进程、要裁剪大字段、要做类型转换时，一律用 wrapper。我的经验是：**只要不是纯粹的同名复制，就写 wrapper**。

### 2.2 键名不一致的静默丢数

这是最高频的坑，也是最难查的。做法很简单：在 wrapper 里显式构造输入字典，不要在返回时"顺手返回整个 state"。

```python
def enter_child(state: ParentState) -> dict:
    plan = state.get("plan") or []
    if not plan:
        return {"query": state["topic"]}     # 兜底，别让子图拿空串
    return {"query": plan[0], "topic": state["topic"]}

def leave_child(state: ChildState) -> dict:
    return {"findings": state.get("findings", [])}

def research_node(state: ParentState) -> dict:
    sub_in = enter_child(state)
    sub_out = child_graph.invoke(sub_in)
    return leave_child(sub_out)              # 只交契约字段
```

三个细节值得说：输入用 `get` 加兜底，避免子图收到 `None` 后一路 `TypeError`；输出只返回要交的键，别 `return sub_out` 整个糊回去；`leave_child` 里 `findings` 默认给空列表而不是 `None`，否则父图的 `add` 归约器会崩。

最后一条我踩过：`operator.add([], None)` 直接抛 `TypeError`，而错误位置在父图归约阶段，栈里根本看不到子图。

### 2.3 全量透传的代价评估

有人图省事，wrapper 写成 `return {"findings": sub_out}` 之外还 `state.update(sub_out)`，把子图所有键全灌回父图。

短时间看不出问题，长期会带来三件事：父图 schema 被污染、检查点体积翻倍、字段冲突难定位。

我给过一个项目的量化数据：把全量透传改成白名单输出后，单次检查点从 1.8 MB 降到 240 KB。

检查点小 7 倍，`get_state` 的 p99 从 310 ms 降到 45 ms。这不是优化技巧，是边界纪律的副产品。

下面这份配置是我用在任务编排层的最小映射声明，字段少的时候比写 wrapper 更快：

```json
{
  "subgraph": {
    "name": "research",
    "input_map": { "query": "plan[0]", "topic": "topic" },
    "output_map": { "findings": "findings" },
    "on_error": "bubble",
    "timeout_s": 90
  }
}
```

`on_error` 只有三个值：`bubble`（冒泡）、`degrade`（降级返回空）、`raise_custom`（换自定义异常）。默认必须是 `bubble`。

## 三、参数化复用同一份子图

同一份检索子图，往往要在父图里被调用多次：一次广搜、一次深搜、一次补漏。复用是刚需。

复用有两种时机，选错会带来一类很难复现的 bug。

### 3.1 用闭包注入配置

闭包是最轻的复用方式。`build_research(rounds=2, model="small")` 返回一个新编译的子图，每次调用互不干扰。

好处是编译期就固定了参数，`get_graph().draw_mermaid()` 里能看到差异，排查直观。

坏处是每个参数组合都要编译一次，参数多时会多出一堆编译对象，启动慢几百毫秒。

我的判据：参数是"部署级"的（模型、轮数上限、超时），用闭包；参数是"请求级"的（用户语言、租户），走 state。

### 3.2 编译期与运行期选择

运行期参数必须放进 state，并且要在子图 schema 里显式声明，否则父图传进来也读不到。

这点很反直觉：父图 state 里有 `locale`，子图没声明 `locale`，子图节点里 `state["locale"]` 就是 `KeyError`。

不是"能透传"，而是"声明了才能透传"。

所以复用的正确姿势是：结构用闭包固定，数据用 state 传递，两者不要混。

### 3.3 复用带来的状态污染

同一个编译后的子图对象被并发调用时，有一个隐含前提：子图内部不能有实例级可变状态。

我见过有人在 `build_xxx()` 里塞了一个模块级 `cache = {}` 做缓存，单测全绿，压测 200 并发时缓存串了租户。

LangGraph 本身是无状态的，状态都在检查点里。但你的节点函数、工具类、闭包捕获的 dict 都是有状态的。

规则很简单：**子图构建函数里不允许出现可变的模块级变量**。需要缓存就显式传 client。

## 四、子图异常如何冒泡到父图

异常这块，LangGraph 的行为比很多人想的更"直接"，也更粗糙。

子图节点抛异常，除非你捕获，否则一路冒到父图的 `invoke`，父图整个失败，检查点停在失败前。

### 4.1 默认冒泡与中断差异

要区分两类"中断"：异常和 `interrupt`。

异常是失败语义，冒泡后父图 `invoke` 抛，你可以 `try/except` 接住。

`interrupt` 是暂停语义，它会以 `GraphInterrupt` 的形式穿透父图，必须由父图编译时带 checkpointer 才能恢复。

把 `interrupt` 写在子图里、父图没 checkpointer，是最典型的一类"永远恢复不了"。

我在 code review 里加了条硬规则：子图里出现 `interrupt`，父图 `compile()` 必须显式传 `checkpointer`，且要有对应的恢复测试。

### 4.2 全局异常处理器兜底

我不建议在每个节点写 `try/except`。位置太散，最后没人说得清哪些失败被吞了。

做法是分层：节点只负责抛**带语义的异常**，父图边界统一处理。

```python
class ChildFailure(Exception):
    def __init__(self, step: str, retryable: bool, detail: str = ""):
        super().__init__(f"{step}:{detail}")
        self.step, self.retryable = step, retryable

def research_node(state: ParentState) -> dict:
    try:
        return leave_child(child_graph.invoke(enter_child(state)))
    except ChildFailure as e:
        if e.retryable:
            raise                     # 交给外层重试策略
        return {"findings": [], "error": str(e)}   # 降级
```

`retryable` 这个字段是整个设计的关键。工具超时、限流、5xx 可重试；参数非法、鉴权失败、schema 不符不可重试。

判断错了会怎样？可重试的当不可重试，任务直接降级成空结果，用户看到"没找到"；不可重试的当可重试，白重试 3 次再失败，还多烧 3 倍 token。

### 4.3 重试边界该放在哪层

三个候选位置：子图内部、父图节点外、任务编排层。我全试过。

子图内部重试的问题是会重跑整个子图，包括已经成功的步骤，浪费大且容易重复副作用。

父图节点外重试粒度合适，但父图 state 里的中间结果会残留，重跑时容易叠加。

编排层（外层 worker）重试最干净，但反馈最慢，用户要等更久。

我的最终选择是**两层**：工具级在子图内重试 2 次（只重试单个工具调用），子图级在父图节点外重试 1 次（整体重跑）。

再往上不再重试，直接进人工/兜底队列。超过两层重试，延迟和成本都不可控。

## 五、部分失败时的状态一致性

子图跑到一半失败，父图拿到的 state 是什么？答案取决于你怎么写，而不是框架怎么定。

这是最需要自己想清楚的一块。

### 5.1 归约器与并发写入

父图有并行分支时，多个分支同时写同一个键，没有归约器就是 `InvalidUpdateError`。有归约器则按归约函数合并。

归约函数必须满足两条：可交换、幂等友好。`list.append` 可交换但不幂等，重跑一次就重复。

下面是我常用的三种归约与其适用场景：

| 归约器 | 写法 | 幂等性 | 适用 |
| --- | --- | --- | --- |
| 追加列表 | `Annotated[list, add]` | 差，重跑会重复 | 日志、事件流 |
| 按键覆盖 | 自定义 `merge_dict` | 好 | 检索结果、工具产物 |
| 取最大 | `Annotated[int, max]` | 好 | 进度、轮次、分数 |

检索结果用"按键覆盖"最稳：以 `doc_id` 为键，重跑多少次结果都一样。这一条让我把重复率从 7.3% 降到 0。

### 5.2 补偿动作的落点

子图里有外部副作用（写库、发消息、扣额度）时，失败必须补偿。补偿代码放哪？

放子图的 `except` 里最直观，但子图会被复用，补偿逻辑跟着绑定，换个父图就错。

放父图节点里稍好，但父图不知道子图做到第几步，没法精确补偿。

我的做法是让子图输出一份 `side_effects` 列表，父图按列表倒序补偿。子图只记录，不执行补偿。

好处是补偿策略集中在父图，可测、可灰度、可关掉。代价是子图要多维护一个字段，且必须保证"记录即执行"的顺序。

### 5.3 断点续跑的幂等键

检查点让续跑成为可能，但续跑不等于幂等。同一个节点被恢复执行两次，副作用就发生两次。

幂等键的构造我试过三版，最终用的是 `thread_id + checkpoint_ns + node + 输入哈希`。

`checkpoint_ns` 必须带上，因为子图的检查点命名空间是嵌套的，只带 `thread_id` 会让父子节点撞键。

下面这张审计表是我每个带副作用的项目都会建的，落库后再重试就能查到"这个键做过没有"：

```sql
CREATE TABLE run_step (
  thread_id     text NOT NULL,
  checkpoint_ns text NOT NULL,
  node          text NOT NULL,
  step_key      text NOT NULL,
  status        text NOT NULL,          -- started / done / failed
  payload       jsonb,
  created_at    timestamptz DEFAULT now()
);
CREATE UNIQUE INDEX run_step_key ON run_step (step_key);
CREATE INDEX run_step_thread ON run_step (thread_id, checkpoint_ns, created_at);
```

注意是 `UNIQUE INDEX` 而不是普通索引。重复插入直接冲突，比"先查后写"可靠，也省一次往返。

## 六、独立测试与集成测试分层

子图的测试如果只跑父图，覆盖率会虚高：父图一条 happy path 就能把子图的所有分支"跑过一遍"。

实际上子图的分支一条都没被断言。

### 6.1 先测子图再测父图

我的顺序是：子图单测 → 映射契约测试 → 父图集成测试 → 端到端。

子图单测不需要 checkpointer、不需要真实模型，直接 `child_graph.invoke({...})`，毫秒级。

映射契约测试是重点，也是最少人写的一层：只测"父图给什么、子图收什么、回来变什么"。

```python
def test_mapping_contract():
    parent = {"topic": "rag", "plan": ["向量库怎么选"], "findings": []}
    sub_in = enter_child(parent)
    assert set(sub_in) <= {"topic", "query"}          # 不多传
    out = child_graph.invoke(sub_in)
    assert set(leave_child(out)) == {"findings"}       # 只交一个键
    assert all("doc_id" in d for d in out["findings"]) # 契约字段在
```

这三条断言能拦住我 80% 的映射类回归。特别是第一条，`<=` 而不是 `==`，允许以后加字段。

### 6.2 用假模型压测映射

真实模型太慢也太不稳，映射测试必须用假模型。假模型只做两件事：返回固定结构、按需抛异常。

我准备了三档假模型：正常、返回空、超时。三档跑一遍，映射和降级路径基本全覆盖。

关键是假模型要返回**真实形状**的数据，包括 `None` 字段和超长字段。我见过假模型返回完美 dict，真模型返回带 `None` 的 dict，上线第一天就崩。

### 6.3 断言轨迹而非文本

不要断言最终生成的文本内容，模型一升级就全红。要断言的是节点执行轨迹和 state 变化。

`graph.get_state_history(config)` 能拿到每一步的快照，取节点名和关键字段做断言，稳定得多。

```bash
.venv/Scripts/python.exe -m pytest tests/test_subgraph.py -q -k "mapping or error"
.venv/Scripts/python.exe -m pytest tests/test_parent.py -q -k "retry or degrade"
```

两条命令分别跑映射层和传播层，CI 里分开跑，失败时一眼看出是边界问题还是编排问题。

## 七、可观测性与线上排障手段

子图出问题时，最痛的是"看不见里面"。父图日志只有一行"research 节点耗时 12.4s"，没有中间过程。

补观测的成本不高，但要在设计时留位置。

### 7.1 给每条边打标签

我给每个 `add_edge` 和 `add_node` 都带 `name` 和一段 tag，tag 里写 `layer=parent` 或 `layer=child:research`。

这样在 trace 里可以直接按 `layer` 过滤，父子两层的耗时、token、错误率能分开统计。

没有这个标签，一次请求的 20 个 span 会平铺在一起，你根本分不清哪个是子图的第 2 轮。

### 7.2 状态快照的留存策略

检查点不是日志，不能无限留。我的策略是三级：全量保留 7 天、失败样本保留 90 天、聚合指标永久。

失败样本的判定条件是 `status in (failed, degraded)`，只存 state 的摘要（去掉大字段，保留键名和长度）。

这样单条从 1.8 MB 降到 12 KB，90 天的量能塞进一张普通表。

```yaml
observability:
  span_tags:
    layer: "parent|child:{name}"
    step: "{node}"
  checkpoint:
    keep_full_days: 7
    keep_failed_days: 90
    summarize_failed: true
    drop_fields: ["raw_html", "embeddings", "tool_output_raw"]
  alert:
    child_error_rate: 0.05        # 超过 5% 告警
    degrade_rate: 0.02
    p99_latency_s: 45
```

`degrade_rate` 这个指标比错误率更有用。错误率是被接住的异常，降级率才是"用户实际感知到的失败"。

## 八、六个高频坑与上线清单

前面七节是方法，这一节是清单。以下六条按我遇到的实际频次排序。

### 8.1 六个高频坑对照表

| 坑 | 现象 | 根因 | 修法 |
| --- | --- | --- | --- |
| 键名不一致 | 子图有结果，父图为空 | 默认同名复制，异名静默丢 | 写 wrapper，显式映射 |
| 双端归约器 | 结果条数翻倍 | 子图已聚合，父图再 `add` | 输出改 delta 或去掉一侧归约 |
| 子图未声明字段 | `KeyError: locale` | 父图有键 ≠ 子图能读 | 契约字段在子图 schema 显式声明 |
| `interrupt` 无法恢复 | 流程卡住不前进 | 父图未传 checkpointer | 父图 `compile(checkpointer=...)` |
| 并行写同键 | `InvalidUpdateError` | 缺归约器 | 加归约器或用 `Command` 合并 |
| 全量透传 | 检查点暴涨、字段污染 | `state.update(sub_out)` | 白名单输出，只交契约字段 |

第六个坑最隐蔽，因为它在短任务里完全无害，只在会话变长后才爆。

### 8.2 上线前检查清单

清单我不写成长文档，写成一段可执行的自检脚本，跑不过就不许上线。下面这段检查映射契约和 schema 一致性：

```python
def assert_contract(parent_schema, child_schema, in_map, out_map):
    missing_in = [k for k, src in in_map.items() if k not in child_schema]
    assert not missing_in, f"子图未声明输入键: {missing_in}"
    missing_out = [k for k in out_map if k not in parent_schema]
    assert not missing_out, f"父图缺输出键: {missing_out}"
    for k in parent_schema:
        assert k in child_schema or k in out_map or True  # 未映射键需显式确认
    return True
```

最后那行 `or True` 是故意的占位，实际项目里要换成一个显式的 `unmapped_keys` 白名单，否则这行等于没写。

配套的人工检查项我列成表，每次上线对照打勾：

| 检查项 | 通过标准 |
| --- | --- |
| 契约字段双向声明 | 输入键在子图 schema、输出键在父图 schema |
| 归约器语义 | 快照型不加 `add`，增量型字段名带 delta |
| 异常语义 | 每个异常都标了 `retryable` |
| 重试层数 | 全局最多两层，总次数 ≤ 3 |
| 检查点体积 | 单条 < 300 KB，超了先裁剪 |
| 降级可观测 | `degrade_rate` 有指标有告警 |
| 续跑幂等 | 副作用表有唯一索引 |

七项里我要求全部通过。有一次跳过了第三项，结果不可重试的鉴权失败被重试了 3 次，触发对方风控封了 2 小时。

### 8.3 小结与迁移顺序

如果手上已经有共享 schema 的老代码，别一次性重构。我推荐的顺序是三步。

第一步，给子图独立 schema，只声明它真正读写的字段，其余靠映射器补齐。这一步不改任何业务逻辑，风险最低。

第二步，把输出改成白名单，逐个确认每个键是快照还是增量。这一步会暴露所有隐藏的重复累加。

第三步，才动重试和补偿。前两步做完，你会发现异常路径已经自然收敛了。

三步之间各留一周观察期。我那个 210 万行检查点的项目，走完三步用了 19 天，期间零故障。

最后提醒一句：子图的复杂度上限是"一个人能在脑子里画出它的状态流向"。超过这个上限，就该拆成两个父图，而不是继续加映射。
