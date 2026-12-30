# LangGraph Send 原语与 Map-Reduce 编排解析：动态扇出与结果归约

> 在多文档摘要、批量代码审查与多路检索等大模型工作流中，子任务数量往往无法在图编译期确定，只能在运行期依据上游规划动态生成。LangGraph 的 `Send` 原语配合状态归约器（Reducer），基于 Pregel 超步调度模型实现了原生动态扇出（Map）与确定性归约（Reduce）。

## 一、动态扇出与静态分支的本质差异

在构建有向状态图时，并发执行可分为编译期静态并行与运行期动态扇出两类。厘清两者的拓扑特征与状态语义，是正确使用 `Send` 原语的前提。

### 1.1 静态并行边的拓扑局限性

静态并行通过 `add_edge` 将上游节点连接至多个预命名下游节点。该拓扑在 `compile()` 之前即已固定，适合分支数确定且职责异构的场景，如并行执行文本审核、情感分类与关键词提取。

当业务输入转化为长度不定的任务列表时，静态拓扑难以应对。若退回到单节点内部手写 `for` 循环或 `asyncio.gather`，则会丧失图引擎原生的节点级观测、单分支重试与检查点断点续跑能力。

此外，静态分支默认共享同一份全局状态视图，并行节点必须自行区分切片索引，既增加状态耦合度，也提高了并发写入冲突的风险。

### 1.2 Send原语的核心定位

LangGraph 在 `langgraph.types` 中提供 `Send` 原语，可在条件边路由函数或 `Command` 返回值中动态派发任务。每个 `Send` 实例显式指定目标节点名与专属输入载荷，将“同节点多实例并发”纳入图引擎原生调度。

借助 `Send`，图定义只需声明一个通用 `map_worker` 节点模板，运行期即可按任务列表扇出任意数量逻辑副本。这些副本由引擎统一限流，并在全部完成后自动汇入下游归约节点。

与节点内手写并发协程相比，`Send` 让每个动态子任务成为 Pregel 调度器的一等公民，单分片的输入、耗时、异常与流式事件均可被追踪系统独立捕获。

## 二、Pregel超步模型与任务调度原理

理解 `Send` 的运行行为，需要回归 LangGraph 底层的 Pregel 执行模型。该模型通过离散的“超步（Superstep）”将异步并发收敛为确定性的状态演进序列。

### 2.1 三阶段超步执行循环

LangGraph 运行时按连续超步推进图执行，每个超步依次经历三个阶段：

- **计划阶段（Plan）**：检查上一超步变更的状态通道与待调度推送队列，确定本超步需激活的节点集合。
- **执行阶段（Execution）**：激活节点基于同一份只读状态快照并发运行，同超步内各分支彼此隔离，互不可见中间结果。
- **更新阶段（Update）**：待当前超步所有并发任务结束后，引擎按通道绑定的归约器统一合并各分支输出。

以下流程图展示了基于 `Send` 动态扇出与归约汇聚的典型三超步拓扑：

```mermaid
flowchart TD
    A["Superstep 1: plan_node (生成任务列表)"] --> B{"条件边 dispatch_tasks"}
    B -->|"Send(map_worker, sub_1)"| C1["Superstep 2: map_worker #1"]
    B -->|"Send(map_worker, sub_2)"| C2["Superstep 2: map_worker #2"]
    B -->|"Send(map_worker, sub_N)"| C3["Superstep 2: map_worker #N"]
    C1 --> D["Update 阶段: Reducer 归约合并"]
    C2 --> D
    C3 --> D
    D --> E["Superstep 3: reduce_node (最终汇总)"]
```

这一模型带来一个关键特征：`recursion_limit` 限制的是超步总数而非扇出任务数。无论 `dispatch_tasks` 返回 5 个还是 50 个 `Send`，这些 Worker 均归属同一超步，单轮 Map-Reduce 仅消耗 3 个超步。

### 2.2 动态任务入队与状态隔离

静态边依赖触发通道唤醒下游，而 `Send` 对象写入系统内置的 `TASKS` 通道（底层标识通常记为 `__pregel_tasks`）。下一超步计划阶段直接消费该队列，为每条记录实例化独立上下文。

普通节点读取主图 `OverallState` 完整映射，由 `Send(node, arg)` 激活的节点则直接以 `arg` 作为输入状态。由于 `arg` 可采用独立的私有 TypedDict 或 Pydantic 模型，各 Worker 互不读取无关字段，显著降低大对象序列化开销。

各 Worker 执行完毕后只需返回待写入主图通道的目标键字典。只要目标键声明了合法归约器，引擎便可在更新阶段安全汇总跨分支产出。

## 三、Send对象结构与条件边路由规范

规范构造 `Send` 对象与路由函数，可有效避免运行期类型异常与空列表悬挂问题。工程实践中应把任务分发载荷视为显式接口契约。

### 3.1 Send构造参数与载荷校验

`Send(node, arg)` 仅接收两个参数：`node` 为目标节点名称字符串，`arg` 为注入给目标节点的私有状态载荷。

载荷 `arg` 必须可被检查点序列化器（默认 `JsonPlusSerializer`）编码，严禁夹带数据库连接、文件句柄或闭包对象，否则启用持久化检查点时会立即报错。

建议在每条子任务载荷中显式附带 `task_id` 与顺序序号 `index`。由于外部模型接口响应耗时存在波动，保留显式序号可在归约阶段保证稳定排序并定位失败分片。

以下 Python 代码展示了主图状态、子任务载荷以及条件边路由函数的基本实现：

```python
from typing import Annotated, TypedDict
from langgraph.types import Send

class TaskPayload(TypedDict):
    task_id: str
    index: int
    content: str

class OverallState(TypedDict):
    raw_docs: list[str]
    results: Annotated[list[dict], ...]  # 绑定归约器
    final_report: str

def dispatch_tasks(state: OverallState) -> list[Send] | str:
    docs = state.get("raw_docs", [])
    if not docs:
        return "reduce_node"
    return [
        Send(
            "map_worker",
            {"task_id": f"doc-{i}", "index": i, "content": doc},
        )
        for i, doc in enumerate(docs)
    ]
```

该路由函数专门设置了空列表兜底分支：当 `raw_docs` 为空时直接返回 `"reduce_node"`，避免返回空列表 `[]` 导致流程跳过下游收尾节点。

### 3.2 条件边返回值的类型约束

通过 `add_conditional_edges` 注册动态分发边时，路由函数可返回单个 `Send`、`list[Send]` 或目标节点名字符串，也允许在同一列表中混合指向不同目标节点的 `Send` 实例。

为使 `graph.get_graph().draw_mermaid()` 准确绘制动态目标边，建议传入第三个参数 `path_map`（如 `["map_worker", "reduce_node"]`），以便在编译期暴露节点名拼写错误。

启用持久化检查点后，挂起的 `Send` 任务以结构化形式落盘。以下 JSON 示例展示了待调度任务的典型载荷形态：

```json
{
  "channel": "__pregel_tasks",
  "superstep": 2,
  "pending_sends": [
    {
      "node": "map_worker",
      "arg": {
        "task_id": "doc-0",
        "index": 0,
        "content": "向量索引构建与分段召回规范"
      }
    },
    {
      "node": "map_worker",
      "arg": {
        "task_id": "doc-1",
        "index": 1,
        "content": "混合检索重排阈值与延迟预算"
      }
    }
  ]
}
```

在新版 LangGraph 中，节点内部亦可直接返回 `Command(update={...}, goto=[Send(...), ...])`，从而在同一节点中同时更新主图元数据并触发动态扇出，减少分离规划与路由函数的样板代码。

## 四、状态归约器设计与并发合并机制

在 Map-Reduce 编排中，`Send` 负责任务拆解，状态归约器（Reducer）负责结果收拢。归约器缺失或语义不当是并发状态图最常见的报错根源。

### 4.1 覆写语义与增量归约对比

当状态字段未使用 `Annotated[Type, reducer]` 修饰时，LangGraph 默认分配 `LastValue` 通道。该通道在单超步内仅允许单次写入，多分支同时写回该字段会直接触发 `InvalidUpdateError`。

声明归约器后，通道切换为 `BinaryOperatorAggregate`。更新阶段依次将已有状态 `left` 与分支补丁 `right` 传入 `reducer(left, right)`，输出合并后的新状态。

下表对比了四种常见状态归约方案的并发行为与适用边界：

| 归约方案 | 实现方式 | 并发冲突表现 | 去重与幂等性 | 典型适用场景 |
| --- | --- | --- | --- | --- |
| 默认覆写（LastValue） | 无 `Annotated` 修饰 | 多分支同写直接报错 | 不支持并发追加 | 单路径产出的最终报告或标量配置 |
| 列表拼接（operator.add） | `Annotated[list[T], operator.add]` | 安全并发追加 | 无去重，重跑易重复 | 简单日志收集或一次性只读批处理 |
| 按键合并（ID 幂等归约） | 自定义 `merge_by_id` 函数 | 按 `task_id` 覆写合并 | 天然幂等且支持排序 | 支持重试、断点续跑的 Map-Reduce 任务 |
| 消息归约（add_messages） | `Annotated[list, add_messages]` | 按消息 ID 更新或追加 | 支持同 ID 替换删除 | 多轮对话历史与工具调用轨迹汇总 |

虽然 `operator.add` 写法最简洁，但在支持断点续跑或局部重放的系统中，单纯拼接容易引入重复分片并打乱原始顺序。

### 4.2 幂等去重与乱序归约实现

生产级归约器应满足三项约束：输入输出结构一致、支持轮次重置信号、按 `task_id` 实现幂等覆盖与确定性排序。

将 `existing` 与 `incoming` 映射为以 `task_id` 为键的临时字典，完成覆写后再按 `index` 升序排列，即可同时解决重试去重与异步乱序问题。

以下 Python 代码实现了一个兼顾幂等去重、稳定排序与重置信号的归约器：

```python
from typing import Any

RESET_TOKEN = "__RESET__"

def merge_map_results(
    existing: list[dict[str, Any]],
    incoming: list[dict[str, Any]] | str,
) -> list[dict[str, Any]]:
    if incoming == RESET_TOKEN:
        return []
    merged: dict[str, dict[str, Any]] = {
        item["task_id"]: item for item in existing
    }
    for item in incoming:
        merged[item["task_id"]] = item
    return sorted(merged.values(), key=lambda x: x["index"])
```

该实现时间复杂度为 $O(N \log N)$，且不原地修改 `existing` 列表。在多轮反思或迭代检索图中，规划节点返回 `{"results": "__RESET__"}` 即可清空旧分片并开启新一轮扇出。

## 五、完整Map-Reduce工作流代码实现

将异构状态定义、动态扇出、幂等归约与结构化结果封装组合，即可形成高内聚的端到端 Map-Reduce 编排图。

### 5.1 异构状态图与子任务映射

Map 节点常涉及外部大模型或检索接口调用。为防止单个脏分片导致整批失败，子任务宜采用“结果信封（Result Envelope）”结构，显式区分成功摘要与错误码。

主图 `OverallState` 与子任务 `TaskPayload` 相互解耦，`map_worker` 仅依赖自身分片数据，便于独立单测与复用。以下 Python 代码展示了 Map 与 Reduce 节点的实现：

```python
from typing import Any

def map_worker(state: TaskPayload) -> dict[str, Any]:
    text = state["content"].strip()
    ok = bool(text)
    item = {
        "task_id": state["task_id"],
        "index": state["index"],
        "ok": ok,
        "summary": f"[{state['task_id']}] {text[:24]}" if ok else "",
        "error": None if ok else "empty_content",
    }
    return {"results": [item]}

def reduce_node(state: OverallState) -> dict[str, Any]:
    ok_list = [r["summary"] for r in state["results"] if r["ok"]]
    fail_cnt = sum(1 for r in state["results"] if not r["ok"])
    return {"final_report": "\n".join(ok_list) + f"\nfail={fail_cnt}"}
```

上述实现遵循“私有输入、公共归约输出”的契约：`map_worker` 只消费 `TaskPayload`，并以单元素列表形式把结果信封交由 `merge_map_results` 合并。

### 5.2 节点编译与流式事件观测

构建拓扑时，通过 `add_conditional_edges` 绑定分发函数，再通过 `add_edge("map_worker", "reduce_node")` 建立汇合边。超步屏障机制保证全部 Worker 结束后才触发 `reduce_node`。

使用 `stream(..., stream_mode="updates")` 可逐条观测每个 Worker 的增量产出。以下 Python 代码完成了图组装、检查点挂载与并发受控执行：

```python
from langgraph.checkpoint.memory import MemorySaver
from langgraph.graph import END, START, StateGraph
from langgraph.types import RetryPolicy

g = StateGraph(OverallState)
g.add_node("plan_node", lambda s: {"results": RESET_TOKEN})
g.add_node("map_worker", map_worker, retry_policy=RetryPolicy(max_attempts=3))
g.add_node("reduce_node", reduce_node)
g.add_edge(START, "plan_node")
g.add_conditional_edges("plan_node", dispatch_tasks, ["map_worker", "reduce_node"])
g.add_edge("map_worker", "reduce_node")
g.add_edge("reduce_node", END)

app = g.compile(checkpointer=MemorySaver())
cfg = {"configurable": {"thread_id": "job-101"}, "max_concurrency": 4}
for ev in app.stream({"raw_docs": ["文档A", "文档B"]}, cfg):
    print(list(ev.keys()))
```

运行期间，`map_worker` 按文档数并发执行两次，而 `reduce_node` 仅触发一次，并直接获取已排序去重的归约列表。

## 六、并发限流、容错重试与状态检查点

将动态扇出推向生产环境时，核心难点集中于速率控制、瞬态错误隔离与长耗时任务的断点续跑。

### 6.1 并发度控制与速率限制

无节制的动态扇出极易触碰大模型网关的 RPM 或 TPM 限流，进而引发级联超时。LangGraph 在 `RunnableConfig` 中提供 `max_concurrency` 参数，用于约束单超步内并行执行的任务窗口上限。

假设规划阶段派发了 60 个 `Send` 子任务且设置 `max_concurrency=8`。这些任务仍属同一超步，但底层通过信号量维持至多 8 个活跃窗口，每完成一个即补充下一个，直至全部结束。

对于多进程或多副本共享同一 API 密钥的部署架构，进程内 `max_concurrency` 无法跨实例协调，需叠加分布式令牌桶或外部速率配额构成双层限流。

### 6.2 节点重试策略与局部降级

网络抖动、429 限流与 503 服务暂不可用属于瞬态故障。为 `map_worker` 绑定 `RetryPolicy` 后，引擎可对可重试异常执行指数退避重试，且不中断同超步其他分支。

重试配置必须区分瞬态错误与确定性业务错误。鉴权失败、Schema 校验异常或输入超长不应盲目退避，而应快速失败或封装为降级结果信封返回，避免拉长整批尾延迟。

以下 YAML 配置文件给出了一套典型的运行参数声明，便于通过配置中心统一管理护栏阈值：

```yaml
workflow:
  name: doc-mapreduce-pipeline
  recursion_limit: 25
  max_concurrency: 8
  max_fanout_items: 100
worker_policy:
  timeout_seconds: 30
  retry:
    max_attempts: 3
    initial_interval_sec: 1.0
    backoff_factor: 2.0
    jitter: true
    retry_on:
      - TimeoutError
      - RateLimitError
checkpoint:
  backend: postgres
  ttl_hours: 72
```

其中 `max_fanout_items` 用于限制单次扇出规模上限，防止上游规划模型出现幻觉输出数千条拆分项，引发内存膨胀与调用预算失控。

### 6.3 检查点持久化与断点续跑

当单超步包含大量高耗时模型调用时，若第 19 个 Worker 崩溃而前 18 个已完成，传统批处理脚本往往需全量重跑。LangGraph 借助检查点的“待提交写入（Pending Writes）”机制解决了该问题。

挂载 `PostgresSaver` 或 `SqliteSaver` 后，同超步内每个完成的 Worker 会把补丁写入 `checkpoint_writes` 表。即便其他分支崩溃导致超步未提交完整快照，已完成分片的写入仍被安全落盘。

故障恢复后，以相同 `thread_id` 传入 `None` 唤醒图执行，引擎会自动读取 `checkpoint_writes`，跳过已成功的 18 个分片并仅重跑剩余任务。下表对比了四种容错机制的覆盖边界：

| 容错机制 | 作用层级 | 保护已完成分支 | 需自定义状态字段 | 适用故障类型 |
| --- | --- | --- | --- | --- |
| RetryPolicy 退避重试 | 单节点单次调用 | 是（不中断同伴） | 否 | 网络抖动、429/503 瞬态错误 |
| 结果信封局部降级 | 节点业务逻辑内部 | 是（失败转为数据） | 是（`ok`/`error`） | 脏数据、解析失败、超时兜底 |
| Checkpoint 待提交写入 | Pregel 超步调度层 | 是（跳过已完成分片） | 否（需幂等归约器） | 进程崩溃、宿主重启、硬中断 |
| 分批窗口迭代扇出 | 图拓扑编排层 | 按批次落盘快照 | 是（游标 `offset`） | 数百条以上超大规模分片任务 |

排查断点续跑异常时，可直接查询持久化库的 `checkpoint_writes` 表定位挂起分片。以下 SQL 用于检索指定线程最近检查点的待提交记录：

```sql
SELECT
    thread_id,
    checkpoint_id,
    task_id,
    channel,
    idx
FROM checkpoint_writes
WHERE thread_id = 'job-101'
  AND checkpoint_ns = ''
ORDER BY checkpoint_id DESC, idx ASC
LIMIT 50;
```

观察 `channel` 列是否存在未消费的 `__pregel_tasks` 及各 `task_id` 写入记录，即可准确判断流程停滞于分发阶段、单个 Worker 还是归约节点。

## 七、成本延迟推导与多方案选型权衡

动态并发并非在所有任务下都具备净收益。评估是否引入 `Send` Map-Reduce 编排，需结合延迟、令牌成本与并发瓶颈进行定量权衡。

### 7.1 假设输入下的延迟吞吐推导

以下推导全部基于明确给定的**假设输入参数**，仅用于展示并发度与理论延迟的数学关系，不代表特定环境的实测结果。

假设某批量文档分析任务的参数设定如下：

- 分片总数 $N = 24$，单分片模型调用平均耗时 $t_{\text{map}} = 2.5\text{ s}$，单批最慢分片附加长尾耗时 $\Delta t_{\text{tail}} = 1.5\text{ s}$。
- 规划节点耗时 $t_{\text{plan}} = 0.6\text{ s}$，归约汇总耗时 $t_{\text{reduce}} = 1.8\text{ s}$。
- 单分片基础耗时对应 $800$ 令牌，重复系统提示词额外开销 $200$ 令牌，归约汇总消耗 $3,200$ 令牌。

在单节点串行循环模式下，总延迟为各阶段耗时累加：

$$T_{\text{serial}} = t_{\text{plan}} + N \cdot t_{\text{map}} + t_{\text{reduce}} = 0.6 + 24 \times 2.5 + 1.8 = 62.4\text{ s}$$

采用 `Send` 扇出并设置并发上限 $C = 6$ 时，24 个分片分 4 波完成（$\lceil N / C \rceil = 4$），计入屏障长尾后的估算总延迟为：

$$T_{\text{mapreduce}} \approx t_{\text{plan}} + \left\lceil \frac{N}{C} \right\rceil \cdot t_{\text{map}} + \Delta t_{\text{tail}} + t_{\text{reduce}} = 13.9\text{ s}$$

在该假设输入下，端到端延迟由 $62.4\text{ s}$ 降至约 $13.9\text{ s}$，理论加速比约 $4.49\times$。但同时需要正视两类典型代价：

- **屏障长尾效应**：超步更新阶段必须等待最慢的 Worker 返回，单个分支的重试耗时将直接决定整轮进入归约节点的时刻。
- **提示词重复开销**：每个分片独立携带系统提示词，按假设输入计算，24 个分片会额外产生 $4,800$ 个提示词令牌以及 $3,200$ 个汇总令牌。

为在本地验证不同并发窗口下的调度表现，可执行以下 Bash 命令运行合成延迟脚本，复现信号量控流与尾延迟现象：

```bash
python -c "
import time, asyncio
async def worker(i):
    await asyncio.sleep(0.2 + (0.05 if i % 7 == 0 else 0.0))
    return i
async def bench(n=24, conc=6):
    sem = asyncio.Semaphore(conc)
    async def run(i):
        async with sem: return await worker(i)
    t0 = time.perf_counter()
    await asyncio.gather(*(run(i) for i in range(n)))
    print(f'n={n} conc={conc} elapsed={time.perf_counter()-t0:.2f}s')
asyncio.run(bench())
"
```

调整参数 `n` 与 `conc` 并结合异步图接口 `ainvoke` 进行对照，可直观确认并发窗口设置是否匹配下游接口配额。

### 7.2 编排模式对比与适用边界

构建多步骤智能体时，并非所有并行需求都应套用 `Send`。下表对比了四种常见并行编排方案的特征与适用边界：

| 编排方案 | 分支数决定时机 | 状态隔离与落盘粒度 | 水平扩展能力 | 最佳适用边界 |
| --- | --- | --- | --- | --- |
| 静态并行边（Static Fan-Out） | 图编译期固定 | 共享主图状态，节点快照 | 单进程线程或协程 | 固定 2～5 个异构评估与抽取分支 |
| Send Map-Reduce 编排 | 运行期动态生成 | 私有载荷隔离，分片级落盘 | 受单机 `max_concurrency` 约束 | 5～100 个同构子任务且需统一归约 |
| 嵌套子图（Compiled Subgraph） | 可与 Send 组合动态调用 | 独立状态与多层命名空间 | 与父图执行器一致 | 单 Worker 内含多轮反思与工具调用循环 |
| 外部任务队列（Celery / Temporal） | 运行期完全动态 | 依赖外部数据库与消息队列 | 跨多节点弹性扩缩容 | 数千级超大离线作业、跨小时长周期批处理 |

当单个 Map 分片本身包含“检索—生成—校验”的多步循环时，应将其封装为编译子图（Subgraph），再由父图通过 `Send("worker_subgraph", payload)` 扇出，兼顾顶层拓扑简洁与子状态隔离。

若单批次需处理数千条高内存文档且总时长跨数十分钟，则不宜塞入单次超步的 `Send` 列表，应采用外部分布式队列或图内“游标分批 + 固定窗口扇出”循环阶段性落盘。

## 八、核心技术要点与上线前检查清单

把基于 `Send` 的 Map-Reduce 工作流推向稳定运行，关键在于将并发护栏、状态幂等与异常隔离固化为工程规范。

### 8.1 常见设计误区与排错指引

工程落地阶段，以下四类问题最为常见，排错时可逐一核对：

- **误区一：遗漏归约器引发 `InvalidUpdateError`**。多路 `Send` 写回同一主图字段时，必须使用 `Annotated[T, reducer]` 声明归约函数，禁止依赖默认覆写通道。
- **误区二：空列表分支导致下游失活**。上游未拆出任何子任务时，路由函数不可直接返回 `[]`，应显式导向降级节点或收尾节点以维持流程闭环。
- **误区三：`Send` 载荷透传冗余大文本**。将整份原文集合塞入每个分片载荷会造成 $O(N^2)$ 级检查点膨胀，应仅传递当前分片文本或对象存储引用 ID。
- **误区四：异步图内混用同步阻塞 I/O**。使用 `astream` 或 `ainvoke` 驱动并发扇出时，若 Worker 内部调用阻塞式 `requests`，事件循环将被锁死并退化为串行执行。

### 8.2 生产环境上线检查清单

在动态扇出工作流上线前，建议逐条完成以下核验：

1. **状态与归约契约**：所有多分支写入字段均绑定幂等、按序排列的自定义归约器，并通过重复提交同 `task_id` 的去重单元测试。
2. **载荷可序列化性**：验证 `Send` 载荷可通过持久化检查点（如 `PostgresSaver`）的序列化往返测试，无不可序列化句柄混入。
3. **扇出与并发护栏**：规划节点强制校验 `max_fanout_items` 上限，运行配置显式声明 `max_concurrency` 与 `recursion_limit`。
4. **超时与重试隔离**：为 `map_worker` 配置独立超时与 `RetryPolicy`，区分瞬态异常与确定性错误，并用结果信封兜底单条脏数据。
5. **边界路径验证**：覆盖空输入列表与全部分片失败（`ok=False`）两类极端场景，确认 `reduce_node` 输出清晰且不发生空值或除零异常。
6. **断点续跑演练**：在持久化检查点测试环境中模拟单个分片异常中断，随后以同 `thread_id` 传入 `None` 恢复，确认已完成分片未被重复调用且结果无重复。
