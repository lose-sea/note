# LangGraph Checkpoint 状态膨胀治理解析：历史裁剪与摘要压缩

> 在基于 LangGraph 构建的多轮对话与复杂工具编排智能体中，Checkpoint 持久化机制为断点续跑、人工介入与状态回溯提供了基础保障。然而，随着交互轮次累积与工具返回载荷增大，状态通道按超步全量序列化写入存储层，极易引发 Token 费用攀升、数据库体积呈二次方扩张以及反序列化延迟上升。本文从持久化底层结构、容量增长模型、消息裁剪、滚动摘要、载荷外置与冷热归档六个维度，系统剖析 LangGraph 状态膨胀的治理方案与工程落地边界。

## 一、检查点持久化机制与状态膨胀成因

LangGraph 借鉴 Pregel 计算模型，以超步（Superstep）为粒度推进状态图执行。每次超步结束后，检查点管理器都会将当前线程的状态快照写入持久化后端，以便在进程重启或流程中断后精确恢复现场。

### 1.1 超步快照与状态归约流程

在默认消息图（如基于 `MessagesState` 构建的图结构）中，`messages` 字段通常绑定 `add_messages` 归约函数（Reducer）。节点返回的增量消息不会覆盖旧记录，而是按消息 ID 追加或合并到完整列表中。

当启用 `PostgresSaver`、`SqliteSaver` 等持久化检查点后端时，系统并不会只记录状态变更差量。只要 `messages` 通道的版本号在当前超步发生递增，序列化器便会将该通道的最新完整列表编码为二进制对象并落盘。

```mermaid
flowchart TD
    A["用户请求或工具返回输入"] --> B["节点执行并输出增量状态"]
    B --> C["归约函数合并消息通道 (add_messages)"]
    C --> D{"是否触发治理策略"}
    D -->|"未超阈值"| E["全量序列化当前通道状态"]
    D -->|"触发裁剪或摘要"| F["生成摘要并附带 RemoveMessage"]
    F --> G["更新消息列表与摘要通道"]
    G --> E
    E --> H["写入检查点与通道大对象表"]
    H --> I["进入下一超步或结束本轮"]
```

上述流转链路决定了检查点存储具有典型的写放大特征。单次对话轮次往往包含用户提问、模型决策、工具调用与最终回答多个超步，每个修改消息通道的超步都会产生一份新的完整通道快照。

### 1.2 状态体积失控的四类诱因

在实际工程架构中，Checkpoint 状态膨胀通常并非由单一因素引起，而是以下四类机制叠加所致：

- **归约通道全量版本化**：`checkpoint_blobs` 表按 `(thread_id, checkpoint_ns, channel, version)` 存储通道值。每次追加一条消息都会生成新版本，导致历史消息被反复重复序列化。
- **高频超步产生冗余快照**：多工具串联调用或循环反思架构会在单轮业务请求内触发 5 至 15 个超步，检查点记录数远高于用户可见的对话轮数。
- **大体积工具载荷直接入状态**：检索增强生成（RAG）返回的数十段文档切片、数据库查询结果集或网页抓取原文若直接写入 `ToolMessage`，会使单条消息体积达到数十 KB。
- **缺少历史快照生命周期策略**：默认配置下，持久化存储不会自动清理已完成会话的中间检查点，导致过期的草稿快照长期占据磁盘与索引内存。

理解这四类诱因后可以明确：仅靠缩短模型调用时的输入上下文无法解决数据库膨胀，必须同时在状态层与存储层实施治理。

## 二、状态增长模型与存储开销定量推导

为准确评估状态膨胀对模型上下文预算与持久化存储的双重影响，需要建立可复现的定量增长模型，并在明确假设输入的前提下进行容量推导演示。

### 2.1 多轮交互体积叠加模型

假设单个会话线程累计经历 $N$ 轮完整交互，每轮平均包含 $s$ 个修改 `messages` 通道的超步，每轮净增消息序列化体积为 $\Delta b$ 字节。

在不执行任何状态裁剪或摘要压缩的情况下，第 $k$ 轮结束时当前活跃状态体积约为 $k \cdot \Delta b$。由于每个修改超步都需要写入一次最新完整列表，前 $N$ 轮在持久化层累计写入的总字节数 $S(N)$ 近似满足等差数列求和规律：

$$S(N) \approx s \cdot \Delta b \cdot \frac{N(N + 1)}{2}$$

该公式清晰揭示了存储体积的 $O(N^2)$ 二次方扩张特性。当会话轮次扩大 10 倍时，底层检查点存储占用将扩大接近 100 倍，同时每次恢复现场所需的读取与反序列化成本呈线性增长。

### 2.2 假设场景下的容量推导演示

以下给出一段可复现的 Python 推导脚本，使用显式设定的假设输入参数模拟长会话的 Token 消耗与检查点累计存储体积（以下数值均为假设输入，仅用于公式推导演示）：

```python
def estimate_checkpoint_growth(
    turns: int,
    steps_per_turn: int = 3,
    avg_turn_bytes: int = 4096,
    avg_turn_tokens: int = 850,
) -> dict:
    """基于假设输入推导检查点累计存储与单次推理 Token。"""
    active_bytes = turns * avg_turn_bytes
    total_blobs = turns * steps_per_turn
    # 近似按每轮等步长线性增长求和
    cumulative_bytes = steps_per_turn * avg_turn_bytes * turns * (turns + 1) // 2
    prompt_tokens = turns * avg_turn_tokens
    return {
        "turns": turns,
        "blobs": total_blobs,
        "active_kb": round(active_bytes / 1024, 1),
        "cumulative_mb": round(cumulative_bytes / (1024 * 1024), 2),
        "prompt_tokens": prompt_tokens,
    }

for t in (10, 30, 60, 100, 200):
    print(estimate_checkpoint_growth(t))
```

在假设每轮净增 4 KB 序列化数据（含工具调用元数据与 JSON 结构开销）、每轮 3 个写入超步、每轮消耗 850 Token 的输入条件下，不同会话轮次的理论推导结果如下表所示：

| 会话轮次（假设输入） | 检查点写入次数 | 当前活跃状态大小 | 累计落盘体积（推导值） | 单次模型输入 Token（推导值） |
| --- | --- | --- | --- | --- |
| 10 轮 | 30 次 | 40.0 KB | 0.64 MB | 8,500 |
| 30 轮 | 90 次 | 120.0 KB | 5.45 MB | 25,500 |
| 60 轮 | 180 次 | 240.0 KB | 21.45 MB | 51,000 |
| 100 轮 | 300 次 | 400.0 KB | 59.18 MB | 85,000 |
| 200 轮 | 600 次 | 800.0 KB | 235.55 MB | 170,000 |

根据上述推导表可以观察到两个关键拐点。首先，当轮次超过 60 轮时，单次模型调用的上下文已突破常见 32K 窗口上限；其次，若 1,000 个并发线程均达到 200 轮交互，仅单一消息通道的累计落盘体积理论上就会达到约 235 GB，极易触发数据库磁盘告警与 I/O 瓶颈。

## 三、消息列表窗口裁剪与移除语义设计

控制状态膨胀的第一道防线是消息窗口裁剪。在 LangGraph 中，裁剪分为“仅裁剪推理输入视图”与“持久化状态硬删除”两种语义，二者在成本收益与可追溯性上存在本质区别。

### 3.1 仅裁剪模型输入上下文

视图级裁剪通过在调用大模型前使用 `trim_messages` 工具对 `state["messages"]` 进行切片，仅将符合 Token 预算的近期消息发送给模型，而不修改检查点中保存的完整历史。

这种方案的优势在于实现极简、不破坏历史审计记录，且完全兼容状态回放。但其局限也十分明显：检查点数据库中的消息列表仍然持续增长，无法缓解序列化延迟与存储膨胀。

```python
from langchain_core.messages import trim_messages
from langchain_core.messages.utils import count_tokens_approximately

def call_model_with_view_trim(state: dict, llm):
    """仅裁剪传入模型的消息视图，不改动持久化状态。"""
    trimmed = trim_messages(
        state["messages"],
        strategy="last",
        token_counter=count_tokens_approximately,
        max_tokens=4000,
        start_on="human",
        end_on=("human", "tool"),
        include_system=True,
        allow_partial=False,
    )
    response = llm.invoke(trimmed)
    return {"messages": [response]}
```

调用 `trim_messages` 时需重点配置 `include_system=True` 与 `start_on="human"`。前者确保核心系统指令不会被误裁，后者保证裁剪后的消息序列以合法的用户轮次起始，避免破坏对话角色交替约束。

### 3.2 持久化历史消息硬删除

当业务既需要控制 Token 成本，又需要遏制单次检查点快照的体积增长时，必须在状态图节点中显式返回 `RemoveMessage` 指令。

`add_messages` 归约函数在接收到 `RemoveMessage(id=target_id)` 后，会从当前最新状态的 `messages` 列表中移除对应 ID 的消息。后续超步生成的新检查点仅包含裁剪后的活跃列表，从而将活跃状态体积锁定在常量级窗口内。

需要注意一个常见误区：`RemoveMessage` 仅影响当前及后续超步的状态快照，不会自动删除数据库中已经落盘的历史版本记录。彻底释放历史磁盘空间仍需配合后文所述的数据库归档清理任务。

### 3.3 工具调用对完整性保护

在包含工具调用（Function Calling）的智能体中，直接按固定索引截断消息列表存在较高风险。主流大模型接口均强制校验消息合法性：包含 `tool_calls` 的 `AIMessage` 必须紧跟对应的 `ToolMessage`，且孤立的 `ToolMessage` 会直接触发 HTTP 400 参数校验错误。

因此，无论是视图裁剪还是 `RemoveMessage` 硬删除，都必须以“原子轮次”为边界，确保切割点落在干净的 `HumanMessage` 之前，绝不拆散任何一组工具调用与结果消息。

```python
from langchain_core.messages import HumanMessage, RemoveMessage

def build_safe_prune_ops(messages: list, keep_turns: int = 6) -> list:
    """按用户消息边界定位安全切割点，保护工具调用对完整性。"""
    human_indices = [
        idx for idx, msg in enumerate(messages)
        if isinstance(msg, HumanMessage)
    ]
    if len(human_indices) <= keep_turns:
        return []
    # 选取保留窗口内最早的 HumanMessage 作为安全起点
    cut_idx = human_indices[-keep_turns]
    return [
        RemoveMessage(id=m.id)
        for m in messages[:cut_idx]
        if getattr(m, "id", None) is not None
    ]
```

上述辅助函数只保留最近 `keep_turns` 个完整用户轮次及其衍生出的所有助手回复与工具交互记录。由于每轮工具调用均发生在某条 `HumanMessage` 之后，以 `HumanMessage` 索引作为切割边界可以从根本上杜绝孤立 `ToolMessage` 的产生。

## 四、滑动摘要压缩与增量状态归并架构

硬删除能够严格控制状态体积，但会丢失早期对话中的关键约束、用户偏好与前置事实。对于长周期任务型智能体，采用“滑动摘要压缩 + 近期原文保留”的混合记忆架构是更为平衡的工程解法。

### 4.1 滚动摘要节点触发机制

滚动摘要架构需在状态结构中新增一个独立字段（例如 `summary: str`），该字段采用默认的覆盖更新语义，不参与列表追加。

在图拓扑设计上，通常在主响应节点之后或对话入口之前挂载条件边：当活跃消息条数超过预设上限（如假设阈值 16 条）或估算 Token 超过预算时，路由至专门的 `summarize_node`；未超阈值则直接结束本轮，避免每轮都产生额外的摘要推理开销。

```python
from langgraph.graph import MessagesState
from langchain_core.messages import HumanMessage, RemoveMessage

class AgentState(MessagesState):
    summary: str

def summarize_node(state: AgentState, llm):
    """将早期轮次归并为增量摘要并移除已归并消息。"""
    msgs = state["messages"]
    ops = build_safe_prune_ops(msgs, keep_turns=4)
    if not ops:
        return {}
    remove_ids = {op.id for op in ops}
    older = [m for m in msgs if m.id in remove_ids]
    prev = state.get("summary", "")
    prompt = (
        f"已有摘要：\n{prev}\n\n新增历史对话：\n{older}\n\n"
        "请合并输出精炼的事实摘要，保留关键实体、参数与未完成事项。"
    )
    new_summary = llm.invoke([HumanMessage(content=prompt)]).content
    return {"summary": new_summary, "messages": ops}
```

通过在一个节点内同时返回更新后的 `summary` 与对应的 `RemoveMessage` 列表，LangGraph 会在同一个超步内以原子方式完成摘要替换与旧消息清理，防止出现“摘要未写入但原文已删除”的中间不一致状态。

### 4.2 摘要与近期消息分层拼接

在业务主节点调用大模型时，应将持久化的 `summary` 字段注入系统提示词末尾或作为前置上下文块，再拼接保留下来的近期原始消息列表。

在提示词工程实践中，建议为摘要设定明确的结构化模板与长度上限（例如按假设约束控制在 600 字或 500 Token 以内），包含以下四个核心槽位：

- **目标与约束**：当前会话的总体任务目标、输出格式要求与业务边界。
- **已确认事实**：历史轮次中提取的实体标识、参数取值与工具核验结论。
- **已完成步骤**：已执行的关键操作及其产出结果，避免智能体重复调用相同工具。
- **待处理事项**：尚未闭环的子问题或等待进一步确认的分支条件。

采用槽位化增量更新可以有效抑制多次迭代摘要带来的信息漂移（Summary Drift），防止早期关键编号或配置参数在反复重写过程中被过度泛化。

### 4.3 并发分支与时间旅行兼容

在包含人工审批中断（`interrupt`）或多子图并行扇出（Fan-out）的复杂工作流中，触发摘要压缩必须格外审慎。

第一，**禁止在未决工具调用或中断挂起期间执行摘要删除**。如果当前图正处于等待人类确认工具参数的断点状态，贸然移除包含 `tool_calls` 的 `AIMessage` 会导致恢复执行时状态机报错。因此，条件边应检查最新一条消息不含待执行工具调用后再路由至摘要节点。

第二，**评估时间旅行（Time-Travel）回溯需求**。虽然 `RemoveMessage` 不会抹去数据库里的历史检查点，但一旦调用 `update_state` 从历史分支分叉执行，分支上的 `summary` 与 `messages` 必须取自同一个历史 `checkpoint_id`，才能保证语义连贯。

第三，**选用轻量低延迟模型执行摘要**。摘要属于后台辅助任务，与主推理节点解耦后可单独配置参数量更小、响应更快的模型实例，并设置超时回退策略：若摘要模型调用超时，可先降级为视图裁剪保证主链路可用，待下一轮再补做归并。

## 五、工具调用载荷剥离与外置存储模式

在数据查询、文档检索与代码分析类智能体中，真正造成检查点单条记录暴涨的往往不是自然语言对话，而是工具返回的原始数据载荷。

### 5.1 大体积工具响应引用化

当某次检索工具返回 50 KB 的 JSON 文档列表或 SQL 原始表数据时，如果直接将其序列化为 `ToolMessage.content`，即便后续只保留 4 轮原文，这 50 KB 载荷仍会在接下来的十余个超步中被反复写入 `checkpoint_blobs`。

工程上的标准解法是采用“声明检查（Claim-Check）”外置引用模式：在工具包装层设定字节阈值（例如假设阈值 4 KB），超限载荷自动写入对象存储（如 S3/MinIO）、Redis 缓存或 LangGraph 的跨线程持久化存储（`BaseStore`），而在状态通道的 `ToolMessage` 中仅保留精简的元数据指针与前序摘要。

```json
{
  "status": "offloaded",
  "artifact_id": "art_20261230_9f3a8c12",
  "storage_uri": "s3://agent-artifacts/t-8841/art_9f3a8c12.json",
  "content_type": "application/json",
  "byte_size": 148320,
  "sha256": "e3b0c44298fc1c149afbf4c8996fb924",
  "record_count": 240,
  "preview": "前 3 条记录字段含 order_id, status, amount；全量已外置。",
  "retrieval_tool": "fetch_artifact_slice"
}
```

当模型确实需要检查外置数据的特定明细时，可通过专用的分页读取工具（如 `fetch_artifact_slice`）按 `artifact_id` 与偏移量按需拉取小片段。该设计将大对象的生命周期与高频更新的检查点状态彻底解耦。

### 5.2 治理策略声明式参数配置

为避免裁剪阈值、摘要预算与载荷外置上限硬编码在业务节点中，建议通过统一的 YAML 配置文件管理状态治理参数，便于不同场景的智能体按需覆写与灰度调整：

```yaml
checkpoint_governance:
  view_trim:
    enabled: true
    max_input_tokens: 6000
    include_system: true
    start_on: "human"
  state_summarization:
    enabled: true
    trigger_message_count: 16
    trigger_estimated_tokens: 8000
    keep_recent_turns: 4
    max_summary_tokens: 500
    fallback_on_error: "view_trim"
  artifact_offload:
    enabled: true
    threshold_bytes: 4096
    preview_chars: 300
    ttl_hours: 72
  db_retention:
    keep_latest_per_thread: 5
    expire_inactive_days: 30
    batch_delete_size: 1000
```

通过声明式配置，运维与研发团队可以根据不同模型上下文窗口与存储成本预算，在不修改图拓扑代码的情况下完成治理策略切换。

## 六、数据库检查点表归档与冷热分层方案

前端状态裁剪与摘要压缩解决了单份快照的体积上限问题，但随着运行时间推移，数据库中累积的历史检查点行记录仍会持续增长。必须在存储层建立定期归档与回收机制。

### 6.1 检查点元数据表结构解析

以生产环境最常用的 PostgreSQL 检查点后端（`PostgresSaver`）为例，底层核心由三张表协同工作：

- **`checkpoints` 表**：存储检查点元信息，核心列包括 `thread_id`、`checkpoint_ns`、`checkpoint_id`、`parent_checkpoint_id`、`checkpoint`（JSONB，含各通道版本号映射）以及 `metadata`（JSONB，记录超步序号与来源）。
- **`checkpoint_blobs` 表**：存储实际的大体积通道序列化二进制数据（`blob BYTEA`），主键由 `(thread_id, checkpoint_ns, channel, version)` 构成。该表通常是磁盘空间占用的绝对主力。
- **`checkpoint_writes` 表**：存储超步执行过程中的中间挂起写入，用于节点部分失败时的细粒度断点重放；当检查点彻底落稳且无需回溯中间任务时，早期记录具备安全清理条件。

特别需要关注 `checkpoint_blobs` 与 `checkpoints` 之间的版本引用关系：如果某个未变动的通道（如静态配置通道）在多个检查点间复用了同一个 `version`，清理时绝不能误删仍被保留检查点引用的 `blob` 版本，否则会导致线程恢复反序列化失败。

### 6.2 历史检查点定期清理作业

安全清理的核心原则是：**按 `(thread_id, checkpoint_ns)` 分组，保留最新 $K$ 个检查点及其在 `channel_versions` 中引用的所有通道版本，分批清理超出保留窗口的历史快照与孤立大对象**。

以下示例 SQL 演示如何在 PostgreSQL 中安全识别并清理单线程保留最近 5 个版本之外的历史 `checkpoints` 与孤立 `checkpoint_blobs`（生产执行前需在测试库验证索引覆盖与锁粒度）：

```sql
WITH ranked AS (
    SELECT thread_id, checkpoint_ns, checkpoint_id,
           ROW_NUMBER() OVER (
               PARTITION BY thread_id, checkpoint_ns
               ORDER BY checkpoint_id DESC
           ) AS rn
    FROM checkpoints
),
expired AS (
    SELECT thread_id, checkpoint_ns, checkpoint_id
    FROM ranked
    WHERE rn > 5
    LIMIT 1000
)
DELETE FROM checkpoints c
USING expired e
WHERE c.thread_id = e.thread_id
  AND c.checkpoint_ns = e.checkpoint_ns
  AND c.checkpoint_id = e.checkpoint_id;
```

在清理完过期的 `checkpoints` 与 `checkpoint_writes` 之后，可结合 `checkpoints.checkpoint -> 'channel_versions'` 提取所有仍在引用中的 `(thread_id, checkpoint_ns, channel, version)` 集合，再通过 `NOT EXISTS` 精准回收无引用的 `checkpoint_blobs` 记录。

如果业务涉及父子图嵌套（即 `checkpoint_ns` 非空），建议按整个 `thread_id` 的不活跃时间维度执行整线程归档与删除，避免局部清理子图命名空间破坏父图的恢复一致性。

### 6.3 线程级数据保留与回收脚本

对于已归档或超过保留期限（如假设阈值 30 天无更新）的非活跃线程，可以通过定时维护脚本执行只读预检、分批删除及空间回收分析，避免大事务阻塞在线读写流量：

```bash
#!/usr/bin/env bash
set -euo pipefail

DB_URL="${CHECKPOINT_DB_URL:?missing CHECKPOINT_DB_URL}"
RETENTION_DAYS="${RETENTION_DAYS:-30}"

# 1. 预检过期检查点规模与表物理占用
psql "$DB_URL" -c "
SELECT relname,
       pg_size_pretty(pg_total_relation_size(relid)) AS total_size
FROM pg_stat_user_tables
WHERE relname LIKE 'checkpoint%';"

# 2. 对已完成清理的表执行非阻塞统计更新与空闲空间标记
psql "$DB_URL" -c "VACUUM (ANALYZE) checkpoints, checkpoint_blobs, checkpoint_writes;"
```

在 PostgreSQL 中，常规 `DELETE` 仅标记死元组而不立即向操作系统归还磁盘空间。合理配置 `autovacuum` 阈值并定期执行 `VACUUM (ANALYZE)`，可以使空闲页面被后续写入复用，防止表膨胀（Table Bloat）引发查询计划退化。对于极高写入吞吐场景，还可考虑按月对归档日志表分区，通过直接卸载历史分区实现毫秒级空间回收。

## 七、状态治理方案选型与边界条件对比

不同业务形态的智能体对上下文保真度、审计合规性与响应延迟的敏感度各不相同，状态治理方案应依据场景边界进行组合搭配，而非一刀切采用最复杂架构。

### 7.1 四类主流治理策略横评

将前文分析的四类核心治理手段按六个工程维度进行横向对比，有助于架构设计阶段明确取舍边界：

| 治理策略 | 降低推理 Token | 抑制单快照体积 | 语义保真度 | 时间旅行兼容性 | 额外推理延迟 | 适用场景边界 |
| --- | --- | --- | --- | --- | --- | --- |
| 视图裁剪 (`trim_messages`) | 高 | 无 | 中（窗口外截断） | 完全兼容 | 无 | 短会话、强审计留痕、快速止血 |
| 物理删除 (`RemoveMessage`) | 高 | 高 | 低（历史不可见） | 仅保留历史快照 | 无 | 无长期记忆诉求的工具流水线 |
| 滚动摘要压缩 | 高 | 高 | 高（提炼核心事实） | 需对齐同检查点 | 中（触发时增加 1 次 LLM） | 长周期多轮问答、复杂任务助手 |
| 工具载荷外置引用 | 极高 | 极高 | 极高（可按需回查） | 依赖外置对象 TTL | 低（仅存储 I/O） | RAG 检索、SQL 分析、大文档处理 |

从对比结果可以看出，单一手段很难覆盖全部风险点。生产级长会话智能体通常采用组合架构：默认启用“工具载荷外置 + 视图裁剪兜底”，当会话轮次突破阈值后触发“滚动摘要 + `RemoveMessage` 清理”，最后在数据库侧叠加“线程级冷热归档”。

### 7.2 典型业务场景参数基线

以下给出三类典型智能体架构的治理参数参考基线（均为工程配置起步假设值，落地时应结合实际模型窗口、单轮平均体积与业务 SLA 调整）：

- **轻量客服与问答助手**：启用视图裁剪（假设预算 4,000 Token）配合超 20 轮触发滚动摘要，保留最近 4 轮原文；数据库侧每个线程保留最近 3 个检查点，非活跃 14 天清理。
- **数据分析与代码执行智能体**：优先强制开启工具载荷外置（假设阈值 4 KB），将 SQL 查询结果与执行日志转存对象存储；启用滑动摘要保留最近 6 轮推理上下文，确保多步纠错链路完整。
- **合规审批与人工介入工作流**：严禁在流程结束前触发 `RemoveMessage` 破坏过程证据，推理期仅使用视图裁剪控制成本；待审批流程彻底进入终态后，再将完整检查点导出至冷存储（如 Parquet/JSONL 归档）并清理热库记录。

## 八、核心技术要点总结与上线检查清单

LangGraph Checkpoint 状态膨胀的本质是“归约通道全量版本化写入”与“无边界上下文累积”共同作用的结果。治理工作必须贯通应用层与存储层，才能在记忆连续性、推理成本与系统稳定性之间取得长期平衡。

### 8.1 关键架构设计与取舍要点

- **区分视图裁剪与状态缩容**：`trim_messages` 仅节省模型调用 Token，不缩减数据库检查点体积；降低快照大小必须配合 `RemoveMessage` 或通道覆写语义。
- **严守工具调用对原子边界**：任何裁剪或归并逻辑均须以 `HumanMessage` 或完整工具交互块为切割单元，防止孤立 `ToolMessage` 导致模型接口报错。
- **摘要与删除同超步提交**：将新摘要写入与旧消息移除封装在同一节点返回值中，并配置超时降级为视图裁剪，保障主链路高可用。
- **大载荷与状态通道解耦**：超过数 KB 的工具输出应通过引用指针外置存储，避免大对象在每个超步被重复序列化放大。
- **数据库清理须保护引用完整性**：分批清理 `checkpoints` 与 `checkpoint_blobs` 时，必须校验仍在保留检查点 `channel_versions` 中被引用的通道版本，并配合 `VACUUM` 维持表空间健康。

### 8.2 生产环境上线检查清单

在将状态治理逻辑部署至生产环境前，建议逐项核对下表中的关键验收基线：

| 检查维度 | 检查项 | 验收基准 | 验证方式 |
| --- | --- | --- | --- |
| 状态结构 | 自定义摘要通道与消息归约器定义 | 摘要字段覆写更新，消息通道支持 `RemoveMessage` | 单元测试校验多轮归并后字段类型与值 |
| 裁剪边界 | 工具调用与结果消息完整性保护 | 任意轮次裁剪后无孤立 `ToolMessage` 或悬空 `tool_calls` | 构造含连续多工具调用的回放用例校验 |
| 中断兼容 | `interrupt` 挂起与恢复期间不误删状态 | 挂起态跳过摘要节点，恢复后可准确续跑 | 模拟人工审批中断并重启进程恢复验证 |
| 载荷外置 | 大体积工具输出触发引用化与回查 | 超阈值载荷写入外置存储，回查工具可按 ID 读取 | 注入大体积模拟 JSON 响应检查快照字节数 |
| 存储回收 | 定时清理 SQL 不破坏活跃线程恢复 | 清理后保留检查点可正常 `get_state` 与续聊 | 在预发库执行清理脚本后遍历抽检活跃线程 |
| 监控告警 | 快照体积、摘要耗时与数据库表大小监控 | 单快照体积、摘要失败率与表增长速率均设阈值告警 | 检查指标采集看板与模拟超限告警触发 |
