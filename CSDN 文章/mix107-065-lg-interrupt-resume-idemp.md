# LangGraph 中断恢复幂等性设计解析：节点重入与副作用隔离

> 在基于 LangGraph 构建需要人工审批、外部异步回调或长周期等待的智能体工作流时，动态中断与断点恢复是核心运行机制。由于恢复执行采用基于检查点重入原节点的调度模型，任何未经隔离的写操作、非确定性调用或重复恢复请求，都可能在恢复阶段被二次触发并导致状态分裂。

## 一、中断恢复机制与节点重入本质

LangGraph 的运行时构建于 Pregel 超步（Super-Step）执行模型之上。每次状态推进都会在节点边界生成检查点（Checkpoint），用于保存当前通道状态、待处理任务以及节点输出写集合。

理解中断恢复为什么会产生重入行为，是构建高可靠工作流的首要前提。静态断点与动态中断虽然都能暂停图执行，但在调度生命周期与恢复语义上存在本质差异。

### 1.1 静态断点与动态中断模型

LangGraph 提供两种暂停执行流的方式：编译期配置的静态断点（`interrupt_before` / `interrupt_after`）与节点内部调用的动态中断函数（`interrupt(payload)`）。

静态断点由调度器在超步切换的间隙触发，此时前驱节点已经完整返回并完成状态合并，恢复时直接从下一个待执行节点起步，不存在半途重跑问题。

动态中断 `interrupt()` 则嵌入在节点函数内部执行。当工作流需要根据运行时计算出的工具参数或中间结果决定是否等待人工确认时，动态中断具有更高的灵活性。

然而，`interrupt()` 的底层实现依赖于抛出特定控制流异常（`GraphInterrupt`）。异常触发后，当前节点尚未返回增量状态字典，运行时只能将中断载荷写入检查点的待恢复通道并挂起当前线程。

### 1.2 检查点边界与重入执行路径

当外部系统或人工审批完成后，调用方通过 `Command(resume=value)` 携带恢复载荷重新唤醒同一 `thread_id` 的图实例。由于上次执行在节点中途被异常打断，检查点并未记录该节点内部各行代码的执行进度。

因此，调度器加载挂起前的最近一次检查点，将 `resume` 参数注入上下文暂存区（Scratchpad），随后从头重新调用被中断的节点函数。当代码再次运行到 `interrupt()` 时，该函数不再抛出异常，而是直接返回传入的 `resume` 值并继续执行后续逻辑。

```mermaid
flowchart TD
    A["节点入口: 读取当前 State"] --> B["执行前置逻辑 (含潜在副作用)"]
    B --> C{"调用 interrupt(payload)"}
    C -- "首次执行: 抛出 GraphInterrupt" --> D["持久化检查点与中断载荷"]
    D --> E["外部系统接收 Command(resume=val)"]
    E --> F["加载检查点并从节点入口重入"]
    F --> B
    C -- "恢复执行: 返回 resume 值" --> G["执行后续分支并提交节点状态"]
```

这种从头重入（Re-entry）的设计意味着：位于 `interrupt()` 之前的全部代码，在首次挂起与恢复阶段至少会被运行两次。若节点包含多次中断或异常重试，前置代码的执行次数还会叠加。

## 二、节点重入引发的非幂等副作用分类

如果中断节点内部仅包含纯内存计算，重入只会带来极小的 CPU 重复开销，不会破坏业务一致性。但在真实智能体编排场景中，节点内往往耦合了模型推理、数据库持久化与第三方服务调用。

一旦节点在 `interrupt()` 之前产生外部可见的状态变更或非确定性输出，恢复阶段的重入行为就会演化为严重的一致性缺陷。

### 2.1 外部写操作与状态漂移

外部写操作指超出 LangGraph 状态字典范围、直接作用于外部存储或下游系统的动作。典型场景包括数据库插入记录、扣减库存、调用支付网关、向消息队列投递事件以及发送通知邮件。

如果这类动作写在 `interrupt()` 之前，首次挂起前已完成真实写入，恢复重入时同一动作会被再次下发。

缺乏幂等防护时，数据库会出现重复订单，消息队列会产生双倍消费，下游系统也会触发重复通知。

此外，在节点内部直接修改可变全局对象、本地临时文件或未受状态归约器（Reducer）约束的外部缓存，同样属于状态漂移风险。重入执行时读到的外部状态已非首次运行时的初始快照，容易引发条件分支判断翻转。

### 2.2 随机生成与非确定性分叉

即使节点在 `interrupt()` 之前没有发起任何外部写入，非确定性计算同样会破坏恢复流程的可预期性。常见来源包括未固定种子的随机数生成、直接调用 `uuid.uuid4()`、`datetime.now()` 以及温度系数大于零的大模型采样调用。

以下可复现示例代码展示了将大模型生成与外部记录写入放在 `interrupt()` 之前的非幂等节点结构，其中的计数器和时间戳在恢复阶段会被重复触发。

```python
from datetime import datetime, timezone
from langgraph.types import interrupt

def risky_approval_node(state: dict) -> dict:
    # 风险点1: 每次重入都会生成新的时间戳与请求流水
    req_ts = datetime.now(timezone.utc).isoformat()
    # 风险点2: 首次与恢复阶段将两次执行外部审计日志写入
    append_audit_log(state["order_id"], f"prepare:{req_ts}")

    decision = interrupt({
        "order_id": state["order_id"],
        "prepared_at": req_ts,
    })
    return {"approved": decision["ok"], "prepared_at": req_ts}
```

在上述路径中，首次运行时 `append_audit_log` 写入准备记录并将 `req_ts` 发往审批端。

传入 `Command(resume=...)` 重入后，`req_ts` 被重新计算，审计日志被追加第二条记录，状态时间戳与审批快照随即错位。

| 副作用类别 | 相对中断点的位置 | 重入触发后果 | 典型业务表现 | 核心隔离策略 |
| --- | --- | --- | --- | --- |
| 外部存储写入 | 位于 `interrupt()` 之前 | 写操作被重复下发 | 重复建单、重复扣款、双倍消息 | 拆分为独立前驱节点并配合幂等键 |
| 非确定性计算 | 位于 `interrupt()` 之前 | 中断前后上下文不一致 | 审批内容与落库内容错位、分支漂移 | 前置节点固化输出至 State 后再中断 |
| 高成本推理调用 | 位于 `interrupt()` 之前 | Token 与延迟成倍消耗 | 审批恢复响应缓慢、成本翻倍 | 推理动作独立成节点或使用任务缓存 |
| 外部系统回调 | 位于 `interrupt()` 之后 | 节点异常或并发恢复重放 | 同一审批结果触发多次下游执行 | 事务性 Outbox 与全局唯一业务键 |
| 内存原地变更 | 贯穿节点上下文 | 污染同进程后续任务 | 字典列表意外追加、状态归约异常 | 返回不可变新对象并启用纯函数节点 |

## 三、状态图拆分与纯节点隔离模式

解决节点重入副作用最彻底且符合 LangGraph 架构哲学的方式，是将“产生副作用的动作”与“等待外部输入的中断”解耦到不同的图节点中。通过调整图拓扑结构，可以利用超步检查点天然提供的边界保护机制。

当一个节点内部不再混杂外部写操作与动态中断时，恢复阶段的重入范围被严格压缩在极轻量级的纯逻辑节点之内。

### 3.1 副作用前置与中断点独立

标准拆分模式将原本的单节点拆解为三个职责单一的节点：前置准备节点（负责调用大模型生成方案或写入待处理单据）、纯中断节点（仅读取状态并调用 `interrupt()`）、后续提交节点（根据恢复结果执行最终落库或下游回调）。

在前置准备节点执行完毕并返回状态更新后，LangGraph 会自动在超步结束时持久化一次完整的检查点。随后图调度进入纯中断节点并挂起。当人工恢复流程启动时，图引擎直接从纯中断节点重入，前置准备节点完全不会再次运行。

对于无法拆分为独立图节点的细粒度调用（如循环中的局部请求），可使用 `@task` 装饰器封装副作用步骤。运行时会将返回值缓存在检查点写记录中，重入时直接命中缓存。

```python
from langgraph.graph import StateGraph, START, END
from langgraph.types import interrupt
from typing_extensions import TypedDict

class OrderState(TypedDict):
    order_id: str
    draft_plan: str
    approved: bool

def prepare_plan(state: OrderState) -> dict:
    plan = f"plan-for-{state['order_id']}"
    return {"draft_plan": plan}

def await_review(state: OrderState) -> dict:
    # 纯中断节点: 无任何外部写入或随机计算
    ans = interrupt({"order_id": state["order_id"], "plan": state["draft_plan"]})
    return {"approved": bool(ans.get("ok"))}

def execute_commit(state: OrderState) -> dict:
    if state["approved"]:
        commit_downstream(state["order_id"], state["draft_plan"])
    return {}
```

通过上述三段式拆分，即便审批过程持续数小时甚至数天，`prepare_plan` 节点中的大模型推理或数据库预占动作也只会执行一次，彻底消除了中断等待期前后重复执行的隐患。

### 3.2 多阶段状态字段契约设计

节点拆分后，所有原本依赖函数局部变量传递的上下文，都需要提升为 `State` 字典中的显式字段。为此，状态架构（State Schema）必须具备明确的阶段契约与不可变语义。

首先，前置节点生成的随机流水号、时间戳或模型输出文本，应当写入只读过渡字段（如 `proposal_id`、`proposal_payload`），中断节点仅消费这些字段生成中断提示载荷，严禁在中断节点内部对其进行覆写。

对于配置了 `operator.add` 归约器的列表字段（如 `messages`），节点仅需返回增量列表。

只要纯中断节点不向列表重复追加元素，并在恢复后输出独立决策字段（如 `review_decision`），即可避免列表冗余增长。

最后，状态字段应全部采用可 JSON / MsgPack 序列化的基础类型或 Pydantic 模型，避免将数据库连接句柄、线程锁对象或未关闭的文件流放入 `State`，以确保检查点在跨进程恢复时能够无损反序列化。

## 四、幂等键设计与外部副作用防护

图节点拆分能消除 `interrupt()` 触发的前置逻辑重入，但无法覆盖另一类分布式故障：后置提交节点已调用外部接口，却在持久化下一轮检查点前发生进程崩溃或网络超时。

当调度器基于上一检查点重放提交节点时，外部接口仍面临二次调用风险，因此必须引入幂等键防护。

### 4.1 确定性幂等键生成规范

有效的幂等键必须具备全局唯一性与重入确定性：同一线程在同一步骤的多次重放中，计算出的幂等键必须完全一致；而同一线程在不同循环轮次或不同业务单据中，生成的幂等键必须严格区分。

构建确定性幂等键时，禁止在节点内使用 `uuid4()` 或系统时间戳。

可靠做法是从 `RunnableConfig` 提取 `thread_id` 与 `checkpoint_ns`，再拼接动作标识和状态维护的轮次计数 `step_seq`。

```python
import hashlib
from langchain_core.runnables import RunnableConfig

def build_idempotency_key(
    config: RunnableConfig,
    action: str,
    step_seq: int,
) -> str:
    configurable = config.get("configurable", {})
    thread_id = configurable.get("thread_id", "unknown-thread")
    checkpoint_ns = configurable.get("checkpoint_ns", "root")
    raw = f"{thread_id}:{checkpoint_ns}:{action}:{step_seq}"
    return hashlib.sha256(raw.encode("utf-8")).hexdigest()
```

将计算得到的 64 位十六进制摘要作为请求头（如 `Idempotency-Key`）传递给支持幂等的下游 HTTP 接口，或写入本地数据库的唯一约束字段，即可在协议层拦截同一超步内的重复重试。

### 4.2 数据库唯一约束与状态机锁

当下游依赖不原生支持 `Idempotency-Key` 请求头时，需要在工作流所属的服务端数据库中建立幂等台账表（Idempotency Ledger），通过数据库唯一索引与行级状态机锁兜底。

提交节点触发外部动作前，先在本地短事务插入 `IN_PROGRESS` 状态记录。

若发生主键冲突，则按既有状态分支处理：已为 `SUCCEEDED` 时直接返回缓存结果，仍为 `IN_PROGRESS` 时抛出可重试异常等待前序完成。

```sql
CREATE TABLE workflow_idempotency (
    idem_key     CHAR(64) PRIMARY KEY,
    thread_id    VARCHAR(128) NOT NULL,
    action_name  VARCHAR(64)  NOT NULL,
    status       VARCHAR(16)  NOT NULL,
    result_json  JSONB,
    created_at   TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    updated_at   TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

INSERT INTO workflow_idempotency (idem_key, thread_id, action_name, status)
VALUES ($1, $2, $3, 'IN_PROGRESS')
ON CONFLICT (idem_key) DO NOTHING
RETURNING idem_key;
```

若外部调用属于“本地数据库更新 + 外部通知”复合操作，则应采用事务性发件箱模式（Transactional Outbox）：在同一个数据库事务中完成业务表状态跃迁与待发送事件落表，再由独立中继器投递消息，从而在架构层面彻底根除部分成功引发的状态撕裂。

## 五、多中断循环与并行扇出重入处理

在基础的线性审批流程之外，复杂智能体系统常常涉及单节点内的连续多轮确认、嵌套子图（Subgraph）中断以及基于 `Send` API 的并行扇出（Fan-out）执行。在这些高阶拓扑下，节点重入与恢复路由的匹配规则更为精细。

如果未能准确把握运行时对中断索引与并行写缓存的绑定方式，恢复阶段极易出现值错位或分支覆盖。

### 5.1 单节点多中断索引匹配机制

LangGraph 允许在同一个节点函数内部按顺序调用多次 `interrupt()`，或者通过 `for` 循环分批请求人工输入。在恢复执行时，运行时内部按调用顺序为同一节点内的每次 `interrupt()` 分配从 `0` 开始的递增索引。

首次执行到第 1 个 `interrupt()` 时挂起。传入第一次 `Command(resume=val_0)` 后，节点从头重入并消费索引 `0` 的恢复值，随后推进至第 2 个 `interrupt()` 再次挂起。

再次传入 `Command(resume=val_1)` 时，节点再次重入并依次匹配索引 `0` 与 `1`。多轮恢复期间，节点内各中断的调用顺序必须保持严格一致。

因此，在包含多个中断点的节点内部，严禁依据非确定性条件动态改变 `interrupt()` 的调用顺序或跳过其中某个中断调用。如果确认逻辑存在条件分支，应当将其拆分为独立条件边（Conditional Edge）与多个纯中断节点，以图的显式拓扑替代节点隐式索引。

### 5.2 并行分支中断的重放边界

在并行扇出（例如通过 `Send` 同时调度分支 A 与分支 B）场景下，若分支 A 顺利完成而分支 B 在同一超步调用了 `interrupt()`，检查点必须保留已完成分支的局部进度。

在检查点结构中，同一超步内已完成任务（如分支 A）的输出会写入 `pending_writes` 并关联 `task_id`。恢复时调度器直接复用写缓存，仅重放挂起的分支 B。

```json
{
  "thread_id": "order-8842",
  "checkpoint_id": "1ef9c0a1-7b2e-6000-8002-112233445566",
  "pending_writes": [
    {
      "task_id": "task-branch-a",
      "channel": "branch_results",
      "value": {"step": "risk_check", "passed": true}
    }
  ],
  "interrupts": [
    {
      "task_id": "task-branch-b",
      "ns": ["await_manual:9f31"],
      "value": {"prompt": "确认人工复核金额"}
    }
  ]
}
```

若挂起期间外部修改了分支 A 依赖的共享行，或存在多个并行中断点，则需通过 `Command(resume={interrupt_id: value})` 按中断 ID 显式映射恢复值，防止标量覆盖。

| 拓扑与中断形态 | 恢复重入范围 | 恢复载荷匹配依据 | 常见错位或重复风险 | 推荐防护手段 |
| --- | --- | --- | --- | --- |
| 单节点单中断 | 仅当前中断节点从头重入 | 线程最近一次挂起任务 | 中断前存在写库或非确定逻辑 | 拆分前置节点与纯中断节点 |
| 单节点多中断 | 节点从头重入并按序消费 | 节点内 `interrupt()` 执行序索引 | 条件分支变动导致索引偏移 | 拆分为多节点加条件边路由 |
| 子图内部中断 | 父图路由节点至子图目标节点 | 检查点命名空间 `checkpoint_ns` | 子图状态未映射导致恢复丢失 | 保持子图编译绑定同一检查点器 |
| 并行分支中断 | 仅重放挂起分支，已完成分支复用写缓存 | 显式 `interrupt_id` 映射字典 | 多分支同时中断时标量覆盖 | 使用 `{id: val}` 字典恢复并加业务键 |

## 六、检查点持久化与并发恢复方案

单机调试常用的 `MemorySaver` 仅将检查点驻留内存，服务重启即丢失恢复上下文。进入多实例生产部署后，后端选型与并发恢复控制直接决定系统可靠性。

即使图内部实现了完全的节点隔离与幂等键设计，服务入口层如果缺乏并发串行化保护，两个几乎同时到达的恢复请求依然可能穿透防线。

### 6.1 持久化后端选型与事务边界

生产环境通常采用 `PostgresSaver` 或 `AsyncPostgresSaver`，分别存储检查点快照、通道 Blob 与任务写集合（`checkpoint_writes`）。

高并发下检查点写入频率随超步放大，若连接池过小或超时过紧，超步提交失败会导致状态回退至上一个完整检查点并引发全节点重放。

```yaml
langgraph_runtime:
  checkpointer:
    backend: postgres_async
    pool_min_size: 8
    pool_max_size: 32
    statement_timeout_ms: 5000
    serializer: msgpack_strict
  resume_guard:
    lock_backend: redis
    lock_ttl_seconds: 30
    acquire_timeout_ms: 1500
    verify_checkpoint_id: true
```

此外，工作流代码迭代升级时应遵循向后兼容的 Schema 演化原则。对于仍在中断等待期的旧版本线程，新增的状态字段必须具备安全默认值，切忌直接删除或重命名已被挂起检查点依赖的状态键，否则反序列化或节点读取键时将直接抛出 `KeyError`。

### 6.2 重复恢复请求与线程锁控制

在 Web 接入层中，前端连击或网关超时重试可能针对同一 `thread_id` 并发发起两次 `ainvoke(Command(resume=...), config)`。

未加并发控制时，两个协程会同时读取相同的挂起检查点并在各自内存中唤醒节点，导致提交动作被并发执行两次。

为此，恢复入口必须施加两层防护：先通过基于 `thread_id` 的分布式互斥锁（如 Redis `SET NX EX`）强制串行，再校验请求的 `checkpoint_id` 与最新检查点是否一致。

```python
from langgraph.types import Command

async def safe_resume(graph, lock, thread_id: str, exp_ckpt: str, data: dict):
    async with lock.acquire(f"lg:lock:{thread_id}", ttl=30):
        cfg = {"configurable": {"thread_id": thread_id}}
        snap = await graph.aget_state(cfg)
        cur_ckpt = snap.config["configurable"].get("checkpoint_id")

        if cur_ckpt != exp_ckpt:
            return {"status": "already_resumed", "ckpt": cur_ckpt}
        if not snap.next:
            return {"status": "completed", "values": snap.values}

        res = await graph.ainvoke(Command(resume=data), config=cfg)
        return {"status": "resumed", "values": res}
```

结合分布式锁与 `checkpoint_id` 乐观校验后，即便外部回调在网络抖动下重推十次，图引擎也只推进一次，其余请求均在入口拦截。

## 七、容错开销估算与压测验证设计

引入纯节点拆分、幂等台账表以及分布式线程锁后，系统获得严格一致性的同时，也会增加额外的存储体积、网络往返与单线程串行等待开销。在架构评审阶段，应当基于清晰的假设前提对额外成本进行量化推导，并设计可复现的故障注入实验加以验证。

以下定量对比均基于明确的假设输入参数推导得出，用于辅助工程选型与容量规划，不代表特定硬件环境下的通用运行指标。

### 7.1 假设场景下的幂等开销推导

假设某业务系统日均处理 10,000 条审批类工作流线程，每条线程平均包含 4 个超步与 1 次人工动态中断；单次模型推理调用平均耗时 1,800 ms、单次外部写入耗时 40 ms；单份检查点快照平均体积为 18 KB，单条幂等台账记录占用 0.5 KB 存储空间，Redis 线程锁单次加锁与释放耗时合计 2 ms。

在此假设输入下，分别推导三种架构方案的资源与延迟变化：

- **方案一（单节点混写、无幂等键）**：每次中断恢复都会导致前置推理与外部写入完整重跑一次。每日 10,000 条线程恢复将额外产生 10,000 次无效大模型推理与 10,000 次重复外部写请求，不仅造成双倍算力支出，还将恢复响应的固有等待时间拉长 1,840 ms。
- **方案二（仅拆分纯中断节点、无幂等台账）**：由于前驱节点在挂起前已提交检查点，恢复时彻底消除了 10,000 次无效推理。假设多拆出 2 个超步导致检查点存储增量约为 `10,000 × 2 × 18 KB ≈ 351.6 MB/天`（按 7 天归档保留约 2.46 GB），恢复阶段零重复推理。但若提交阶段发生 0.5% 的进程崩溃或网关重试，每日仍有约 50 笔业务处于重复写入风险敞口。
- **方案三（拆分节点 + 幂等台账 + 线程锁）**：在方案二的基础上，每日新增 10,000 条幂等台账记录仅增加 `5 MB/天` 数据库容量；每次恢复仅增加约 `2 ms`（线程锁）与一次本地主键写入约 `3 ms` 的固定延迟，总计额外耗时约 `5 ms`，却能将可预见的重入与并发重复执行风险降至零。

| 架构方案 | 假设恢复额外延迟 | 假设日增存储开销 | 推理重入次数 | 并发恢复安全度 | 故障重放重复写风险 |
| --- | --- | --- | --- | --- | --- |
| 单节点混写无防护 | +1,840 ms | 基准线（无拆分增量） | 每次恢复重入 1 次 | 无锁易并发穿透 | 极高（100% 重入触发） |
| 仅拆分纯中断节点 | +0 ms（仅内存调度） | 约 +351.6 MB/天 | 0 次 | 依赖业务端串行 | 存在（提交崩溃时暴露） |
| 拆分加幂等键加锁 | 约 +5 ms | 约 +356.6 MB/天 | 0 次 | 锁与乐观校验双防 | 极低（受唯一约束兜底） |
| 函数式任务缓存方案 | 约 +3 ms（写缓存读取） | 约 +360.0 MB/天 | 0 次（命中写缓存） | 仍需入口线程锁 | 极低（需配合外部键） |

### 7.2 故障注入与重放验证方法

架构落地后，需通过自动化集成测试验证中断恢复链路的幂等边界，重点覆盖三类异常场景：节点重入隔离性测试、并发重复恢复竞争测试、提交后检查点落盘前崩溃测试。

对于并发恢复竞争，可通过命令行工具向同一个挂起线程并发投递多组携带相同 `expected_ckpt` 的恢复请求，核对 HTTP 响应状态码分布以及下游幂等台账表中的实际写入行数。

```bash
#!/usr/bin/env bash
set -euo pipefail

THREAD_ID="order-test-001"
CKPT_ID="1ef9c0a1-7b2e-6000-8002-112233445566"
URL="http://127.0.0.1:8000/workflows/${THREAD_ID}/resume"

seq 1 5 | xargs -P 5 -I {} curl -s -X POST "${URL}" \
  -H "Content-Type: application/json" \
  -d "{\"expected_ckpt\":\"${CKPT_ID}\",\"ok\":true}"
echo ""
```

执行上述并发请求后，5 个请求中仅 1 个返回 `resumed` 并推进状态，其余 4 个被线程锁串行后在 `checkpoint_id` 校验处拦截。

检查 `workflow_idempotency` 与下游业务表，目标记录数应严格保持为 1 条。

对于提交后检查点落盘前崩溃场景，可通过 Mock 让 `PostgresSaver.aput` 首次抛出连接异常并重试，验证幂等摘要一致且 `ON CONFLICT DO NOTHING` 成功阻断二次写入。

## 八、技术要点总结与上线检查清单

LangGraph 的动态中断能力本质上是以“检查点回溯 + 节点从头重入”换取状态编排的灵活度。理解这一底层运行机制后，幂等性设计的核心目标便十分清晰：尽量缩短重入路径，并为不可避免的重放动作建立确定性边界。

### 8.1 核心设计原则汇总

- **节点职责单一化**：严格隔离高成本推理、外部写操作与 `interrupt()` 等待逻辑，确保包含动态中断的节点本身保持纯函数或轻量状态读取语义。
- **状态传递显式化**：所有非确定性结果（随机标识、时间戳、外部查询快照）均应在前置节点固化到持久化 `State` 字段中，避免重入时重新生成导致前后上下文撕裂。
- **重放防护双保险**：图内依赖检查点与纯节点隔离减少重入面，图外依赖基于 `thread_id`、`checkpoint_ns` 与步序派生的确定性幂等键及数据库唯一约束兜底。
- **入口并发串行化**：针对同一 `thread_id` 的恢复请求必须经过分布式锁与 `checkpoint_id` 乐观状态校验，防止竞争条件穿透检查点边界。

### 8.2 生产环境上线检查清单

- **检查项 1（中断节点纯净度审计）**：全量扫描调用 `interrupt()` 的节点函数，确认其上游代码段不存在数据库写入、消息投递、HTTP 变更请求或 `uuid4()` / `datetime.now()` 调用。
- **检查项 2（多中断与并行路由合规性）**：确认不存在依赖易变条件控制调用次序的单节点多 `interrupt()` 逻辑；涉及并行分支中断时，确认恢复入口传入 `{interrupt_id: value}` 字典格式载荷。
- **检查项 3（外部副作用幂等台账）**：所有不可逆外部调用均已绑定基于配置参数生成的确定性 `Idempotency-Key` 或接入 `workflow_idempotency` 唯一键台账表。
- **检查项 4（持久化与 Schema 兼容性）**：生产配置已切换至 `PostgresSaver` / `AsyncPostgresSaver` 并开启严格连接池超时保护；所有挂起兼容的历史状态键均已设置默认值。
- **检查项 5（入口线程锁与并发测试）**：恢复接口已接入基于 `thread_id` 的分布式锁与 `expected_ckpt` 校验，并通过了并发重放及异常中断重跑自动化验收测试。
