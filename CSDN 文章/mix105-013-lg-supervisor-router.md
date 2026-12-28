# LangGraph 主管路由多智能体实战：任务委派、交接与防循环

> 上线第一周，我把客服和订单两个子代理挂到一个单 Prompt 主管节点下，凌晨两点半告警炸了：一个「退款且改地址」的工单，在主管和两个子代理之间空转了 47 跳，烧掉 38 万 Token，最后返回了一句「我正在为您转接」。
>
> 多数团队做多智能体失败，不是模型不够聪明，而是把路由当成聊天，把交接当成转发，既没有边界协议，也没有防循环硬护栏。

这篇文档按我们线上真实落地的 LangGraph 主管路由（Supervisor Router）架构，拆解从状态建模、结构化委派、动态交接、子图隔离到预算熔断的全套做法，并附可直接改写上线的代码、配置与压测基线。

## 一、为什么单智能体撑不住复杂业务

### 1.1 工具膨胀带来的误调灾难

当单智能体挂载超过 12 个工具时，函数调用的选型准确率会断崖下跌。我们在内部工单基准集（240 条真实多意图请求）上测过：工具从 6 个扩到 22 个后，首跳选错率从 4.2% 飙升到 21.7%。

更隐蔽的问题是参数串味。订单查询工具和物流拦截工具都有 `order_id` 和 `reason` 字段，单模型在长对话里经常把用户的抱怨原文塞进枚举字段，触发后端 400 重试风暴。

### 1.2 上下文污染拖垮推理质量

单智能体把所有工具返回的原始 JSON 都堆进同一条 `messages` 列表。一次数据库查单可能吐出 2,400 Token 的历史物流轨迹，紧接着再做政策判定，有效指令就被淹没在噪声里。

我们统计过线上失败会话：70% 的幻觉回答出现在上下文超过 18k Token 之后。把领域噪声隔离开，比换更贵的模型更立竿见影。

实际排障时，我最先看的不是模型输出好不好，而是输入里有多少字跟当前子任务完全无关。只要无关文本超过一半，就算换上旗舰推理模型，也经常漏掉用户开头提出的否定条件，比如「先不要取消订单，只帮我算退多少差价」。

多智能体的真正收益并不来自「让多个模型开会」，而是来自上下文边界清晰、工具权限收敛以及可预测的状态收敛路径。当你能把每个子任务的上下文压缩在 2k Token 以内，响应速度和稳定性会同时跳上一个台阶。

### 1.3 四种编排拓扑的工程取舍

不是所有场景都要上多智能体。在动代码前，先用下面这张表把拓扑边界定死，避免为了「多智能体」而多智能体。

| 编排拓扑 | 适用工具规模 | 路由决策点 | 上下文隔离度 | 死循环风险 | 推荐落地场景 |
| --- | --- | --- | --- | --- | --- |
| 单智能体 ReAct | ≤8 个工具 | 模型自身循环 | 低（全量共享） | 中 | 简单问答、单域查询助手 |
| 主管路由 Supervisor | 10～35 个工具 | 中心主管节点 | 高（按子图裁剪） | 高（须强护栏） | 多域客服、工单分拣、研发Copilot |
| 对等网状 Swarm | 8～20 个工具 | 子代理互交接 | 中 | 极高 | 强探索型任务、动态协作白板 |
| 层级主管 Hierarchical | >35 个工具 | 二级域主管 | 极高 | 中高 | 跨部门企业中台、复杂审批流 |

我们选择「主管路由 + 专责子代理」的核心原因只有一个：**审计与收敛路径唯一**。每一步去向都由主管落库记账，出事时能在 3 分钟内还原完整决策树，而不必在网状交接里翻聊天记录。

## 二、主管路由拓扑设计与职责边界

### 2.1 三类角色与硬性职责分离

生产级主管路由不要让主管干杂活。我们严格划分三类节点，并且用权限隔离保证它们无法越界：

- **主管节点（Supervisor）**：只读摘要视图与任务板，输出结构化 `RouteDecision`；不挂任何业务写工具，不直接拼装最终业务数据。
- **专责子代理（Worker）**：如 `order_worker`、`billing_worker`、`policy_worker`，各自持有独立 System Prompt 与 4～6 个原子工具，只解决本域子问题。
- **收口节点（Synthesizer / Guard）**：主管判定 `FINISH` 或触发熔断时统一进入，负责合并结构化结论、脱敏、校验引用并输出最终答复。

下面这张图展示了完整的状态流转与防循环闸门位置。注意红色熔断分支并不是事后告警，而是执行链路上的一等公民。

```mermaid
flowchart TD
    U[用户请求入口] --> PRE[前置校验与Redis跳数初始化]
    PRE --> SUP[主管路由节点 Supervisor]
    SUP -->|结构化决策: order| W1[订单子代理 Subgraph]
    SUP -->|结构化决策: billing| W2[账务子代理 Subgraph]
    SUP -->|结构化决策: policy| W3[政策检索子代理 Subgraph]
    SUP -->|hop超限或重复签名| FB[熔断降级节点 Fallback]
    SUP -->|task_done=true| SYN[汇总校验节点 Synthesizer]
    W1 -->|仅回传摘要与fact| SUP
    W2 -->|仅回传摘要与fact| SUP
    W3 -->|仅回传摘要与fact| SUP
    FB --> END([返回答复并转人工])
    SYN --> END
```

### 2.2 子代理粒度怎么切才不碎

子代理切得太细，主管每一轮都要做选择题，延迟成倍放大；切得太粗，又退化回单智能体工具膨胀。我们的经验阈值是：**每个子代理管理 4～7 个同域工具，总量控制在 3～6 个子代理**。

划分依据优先看「后端写权限与数据敏感度」，其次看「Prompt 规则密度」。例如「查物流」和「改地址」虽然都在订单域，但后者涉及风控与幂等校验，拆开或用写审批子图隔离，比混在一个 Prompt 里安全得多。

### 2.3 何时绕过主管做规则直通

并不是每条请求都值得烧一次主管 LLM 调用。我们线上大约 34% 的高频意图（例如「查订单 2026xxx」「开发票」「转人工」）可以在入口做正则或轻量分类器直通。

直通命中的请求直接把 `active_agent` 设为对应子代理，首跳耗时从 1.1s 降到 0.18s。只有低置信度（`< 0.82`）或多意图复合请求才交回主管大模型统筹。

这里有个很实用的上线顺序：先用离线日志聚类出排名前 20 的高频单意图句式，把其中误判率为零的规则做成直通表，再把剩下长尾请求交给主管路由。我们按这个顺序切流后，不仅省掉了三分之一的主管调用费用，还把早高峰网关排队耗时压掉了将近四成。

直通分支同样必须受跳数计数器约束。如果直通命中的子代理发现订单状态异常、需要额外查政策条款，它依然要把摘要交回主管统筹，而不是自己硬猜答案。

## 三、状态建模与结构化委派协议

### 3.1 把状态拆成消息层与事实层

新手写 LangGraph 最容易犯的错，是只留一个 `messages: Annotated[list, add_messages]` 字段。路由逻辑一旦依赖自然语言消息猜测「查完没」，迟早会反复派单。

我们把全局状态拆成「会话视图」「任务板」「事实槽」「路由账本」四块，字段和归并策略如下表。

| 状态字段 | 类型 | 归并策略 | 是否透传子图 | 工程作用 |
| --- | --- | --- | --- | --- |
| `messages` | `list[BaseMessage]` | `add_messages` | 仅最近 2 轮 | 保留用户原话与最终回复 |
| `task_board` | `list[TaskItem]` | 按 `task_id` 合并 | 仅当前分配项 | 记录子任务状态（pending/done/failed） |
| `facts` | `dict[str, Any]` | `merge_dict` | 只读注入 | 存放已确认实体（如订单号、金额、风控码） |
| `hop_count` | `int` | 原子递增 | 否 | 全局路由跳数计数器 |
| `route_history` | `list[RouteEvent]` | append（上限20） | 否 | 记录去向、意图哈希与耗时 |
| `last_error` | `str \| None` | 覆盖写 | 仅同域重试时 | 暴露结构化错误码供主管判断退避 |

把 `facts` 和 `task_board` 独立出来后，主管判断「订单查完没」不再靠通读 5,000 字聊天记录，而是直接看 `task_board` 里有没有 `status == "done"`。

设计 `facts` 时还有一条铁律：**只放不可再分的事实值，不放模型自己写的长篇解释**。例如存放 `refund_eligible: false` 和 `deny_reason: "超出7天无理由窗口"`，而不是存一段三百字的政策原文。这样下游账务子代理和最终汇总节点都能直接做条件判断，不会二次产生歧义。

对于 `task_board` 里的每个条目，我们约定统一包含四个状态：`pending`、`running`、`done`、`failed`。一旦某项任务标为 `failed`，必须同时写入可机读的 `error_code`，供主管决定是换工具兜底还是立刻升级人工。

### 3.2 结构化委派契约定义

主管节点禁止返回自由文本再靠正则 `if "order" in text` 解析。必须使用 `with_structured_output` 绑定 Pydantic 模型，强制输出枚举路由、任务指令和退出理由。

```python
from typing import Literal, Optional
from pydantic import BaseModel, Field

AgentName = Literal["order_worker", "billing_worker", "policy_worker", "FINISH", "FALLBACK"]

class RouteDecision(BaseModel):
    next_agent: AgentName = Field(description="下一跳目标节点")
    task_id: str = Field(description="稳定任务ID，重复派发必须复用")
    objective: str = Field(max_length=120, description="给子代理的单步清晰指令")
    reason_code: Literal["NEED_DATA", "NEED_ACTION", "VERIFY", "COMPLETE", "ESCALATE"]
    expected_fact_keys: list[str] = Field(default_factory=list, max_length=4)
    confidence: float = Field(ge=0.0, le=1.0)
    final_summary_hint: Optional[str] = Field(default=None, max_length=200)
```

这里最关键的两个字段是 `task_id` 和 `expected_fact_keys`。前者用来做防重入签名检测；后者让系统能在子代理返回后做程序化验收——如果它承诺填回 `refund_eligible` 却空手而归，主管立刻知道这一步没真完成。

### 3.3 委派契约的归并器实现

为了避免并行分支覆盖 `facts`，我们在 `State` 上自定义浅合并 reducer，并给 `route_history` 设滑动窗口，防止 checkpoint 体积随长会话失控膨胀。

```python
from typing import Annotated, TypedDict, Any
from langgraph.graph.message import add_messages

def merge_facts(left: dict[str, Any], right: dict[str, Any]) -> dict[str, Any]:
    merged = dict(left or {})
    for k, v in (right or {}).items():
        if v is not None:
            merged[k] = v
    return merged

def cap_history(left: list[dict], right: list[dict]) -> list[dict]:
    items = list(left or []) + list(right or [])
    return items[-20:]

class SupervisorState(TypedDict):
    session_id: str
    messages: Annotated[list, add_messages]
    facts: Annotated[dict[str, Any], merge_facts]
    task_board: list[dict[str, Any]]
    hop_count: int
    route_history: Annotated[list[dict], cap_history]
```

## 四、动态交接机制与子图上下文隔离

### 4.1 动态交接替代静态边

早期 LangGraph 版本需要同时维护主管输出字段和一大串 `add_conditional_edges` 映射字典。改节点名时经常漏改一处，报错要到运行期才暴露。

用 `Command(goto=..., update=...)` 把「状态更新」和「下一跳路由」收拢到同一个返回对象里，既直观又便于做熔断拦截。下面是一个精简后的主管节点核心实现。

```python
from langgraph.types import Command

MAX_HOPS = 6

def supervisor_node(state: SupervisorState) -> Command:
    hops = state.get("hop_count", 0) + 1
    if hops > MAX_HOPS:
        return Command(goto="fallback", update={"hop_count": hops})
    d = router_llm.invoke(build_prompt(state))
    sig = f"{d.next_agent}:{d.task_id}"
    recent = [e["sig"] for e in state.get("route_history", [])[-3:]]
    if sig in recent and d.next_agent not in ("FINISH", "FALLBACK"):
        return Command(goto="fallback", update={"hop_count": hops})
    ev = {"hop": hops, "sig": sig, "code": d.reason_code}
    dest = {"FINISH": "synthesizer", "FALLBACK": "fallback"}
    to = dest.get(d.next_agent, d.next_agent)
    return Command(goto=to, update={"hop_count": hops, "route_history": [ev]})
```

注意 `sig in recent` 这个校验。它不需要模型自己反省「我是不是刚来过这里」，而是由确定性代码直接截断最近 3 跳内重复派发的同构任务。

线上我们还遇到过一种变种循环：主管每次都会微调 `task_id` 的后缀，比如从 `check_order_1` 变成 `check_order_v2`，试图绕过精确签名去重。解决办法很朴素，在业务层对 `task_id` 做归一化前缀提取，或者直接约束它只能从 `task_board` 已有枚举或预生成模板里选择，彻底封死模型「自造新任务名」的口子。

### 4.2 子图隔离与摘要回传契约

如果子代理直接把自己的工具调用消息（`AIMessage(tool_calls=...)` 和 `ToolMessage`）塞回全局 `messages`，不但 Token 爆炸，而且很多模型厂商的 API 会因为跨角色 `tool_call_id` 不连续直接报 400。

正确的做法是：**子代理运行在独立子图或局部消息列表中，回到主管时只提交一份结构化简报和增量 `facts`**。

```python
def run_order_worker(state: SupervisorState) -> Command:
    task = next(t for t in state["task_board"] if t["status"] == "pending")
    msgs = [("system", ORDER_PROMPT),
            ("user", f"任务：{task['objective']}\n事实：{state['facts']}")]
    res = order_subgraph.invoke({"messages": msgs})
    summary = res["structured_summary"][:400]
    board = mark_task(state["task_board"], task["task_id"], "done", summary)
    return Command(goto="supervisor",
                   update={"facts": res.get("extracted_facts", {}), "task_board": board})
```

我们把这段回传摘要硬截断在 400 字符以内，同时把真实字段（订单状态、退款金额、物流单号）写入 `facts`。这一改动让单会话平均输入 Token 从 29,400 降到 6,850，省了超过 76%。

### 4.3 人类在环中断与交接恢复

涉及资金退款、权限变更或风控解锁的子代理，不应该默默执行完再汇报。我们在写操作节点前挂载 LangGraph `interrupt()`，把待确认参数挂起到 PostgreSQL Checkpointer。

客服专员在工单后台点「批准」或「驳回」后，服务带着同一 `thread_id` 调用 `Command(resume={"approved": True})` 继续走完后续节点。即使中间服务发版重启，状态也不会丢失。

在多副本 Kubernetes 环境下跑人工审批恢复时，务必把待确认动作的幂等键一并落进 Checkpointer。这样即便运维重放了回调事件，后端退款接口也只会真实扣款一次，不会因为状态恢复触发重复写操作。

同时建议给挂起工单设置过期 TTL，比如超过 24 小时未处理的写审批自动进入超时关闭流，并向用户推送一条明确的进度提醒，避免大量僵尸 checkpoint 长期占用数据库存储。

## 五、防死循环护栏与预算熔断策略

### 5.1 五层防循环护栏矩阵

单靠设置 `recursion_limit=25` 是最偷懒的做法——等到撞上 25 步抛异常时，用户已经等了半分钟，Token 账单也早已烧穿。我们上线了五层联动护栏，前四层都在业务层优雅收敛。

| 护栏维度 | 生产阈值 | 触发动作 | 误杀风险 | 兜底出口 |
| --- | --- | --- | --- | --- |
| 全局跳数 `hop_count` | ≤6 跳（复合工单≤8） | 强制跳转 `fallback` | 低 | 输出已完成结论+转人工 |
| 重复签名 `(agent, task_id)` | 近 3 跳出现 ≥2 次 | 拒绝再次派发 | 极低 | 标记任务阻塞并换路 |
| 单代理连续失败 | 同域 `error` 连续 2 次 | 冷却该代理并降级 | 低 | 切换 FAQ 兜底或人工 |
| Token 预算上限 | 单会话累计 ≤24k Token | 停止新派发直进汇总 | 中低 | 基于已有 `facts` 尽力回答 |
| 墙钟超时 Deadline | 总耗时 ≤18s，单跳 ≤6s | 取消在途调用并熔断 | 低 | 返回分段进度+工单编号 |

### 5.2 集中管理路由策略配置

把阈值写死在 Python 代码里，遇到促销高峰想临时把 `max_hops` 从 6 收紧到 4，还得走一遍发版流程。我们统一抽成策略文件并热加载。

```yaml
supervisor:
  max_hops: 6
  max_total_tokens: 24000
  session_deadline_sec: 18
  per_hop_timeout_sec: 6
  allow_fast_path: true
  fast_path_min_conf: 0.82

anti_loop:
  repeat_signature_window: 3
  repeat_signature_limit: 1
  max_worker_consecutive_errors: 2
  fallback_queue: "human_tier2"

workers:
  order_worker:
    allowed_tools: ["get_order", "get_shipment", "check_cancelable"]
    max_internal_steps: 4
  billing_worker:
    allowed_tools: ["get_invoice", "calc_refund", "get_payment_status"]
    max_internal_steps: 3
```

### 5.3 原子跳数防并发重入

用户连点两次「发送」，或者前端弱网重传，可能让同一 `session_id` 的两个请求同时跑进主管图，各自把 `hop_count` 从 0 算到 1，直接绕过内存计数。

我们用一小段 Redis Lua 脚本做原子自增和熔断判定，顺便把单会话并发锁也做了。

```lua
-- KEYS[1]: hop counter key, KEYS[2]: session lock key
-- ARGV[1]: max_hops, ARGV[2]: ttl_seconds, ARGV[3]: request_id
if redis.call("EXISTS", KEYS[2]) == 1 then
  return {-1, "CONCURRENT_SESSION"}
end
local hops = redis.call("INCR", KEYS[1])
if hops == 1 then
  redis.call("EXPIRE", KEYS[1], ARGV[2])
end
if hops > tonumber(ARGV[1]) then
  return {hops, "HOP_LIMIT_EXCEEDED"}
end
redis.call("SET", KEYS[2], ARGV[3], "EX", 25)
return {hops, "OK"}
```

这段脚本返回 `-1` 时网关直接回 429 提示「上一条请求仍在处理中」，彻底杜绝并发撕裂状态。

## 六、生产环境可观测性与压测基线

### 6.1 路由决策事件日志契约

排障时最怕日志里只有一句「LLM 调用完成」。我们在每次主管决策和子代理交接后，向结构化日志总线写一条固定契约的 JSON 事件，字段对齐 TraceID，方便串起全链路。

```json
{
  "trace_id": "tr_9f3c2a81d4",
  "session_id": "sess_20261225_0842",
  "hop": 2,
  "from_node": "supervisor",
  "to_node": "billing_worker",
  "task_id": "calc_refund_8821",
  "reason_code": "NEED_DATA",
  "confidence": 0.91,
  "input_tokens": 1120,
  "output_tokens": 86,
  "latency_ms": 640,
  "guard_triggered": null
}
```

### 6.2 每日巡检异常路由跳数

日志落进 PostgreSQL 分区表后，每早定时跑一条 SQL，能提前抓出那些「没炸报警但悄悄多绕了两跳」的亚健康路由。

```sql
SELECT
  to_node,
  reason_code,
  COUNT(*) AS calls,
  ROUND(AVG(hop)::numeric, 2) AS avg_hop,
  PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY latency_ms) AS p95_ms,
  SUM(CASE WHEN guard_triggered IS NOT NULL THEN 1 ELSE 0 END) AS guard_hits,
  SUM(input_tokens + output_tokens) AS total_tokens
FROM agent_route_events
WHERE created_at >= NOW() - INTERVAL '24 hours'
GROUP BY to_node, reason_code
ORDER BY guard_hits DESC, p95_ms DESC
LIMIT 20;
```

### 6.3 压测与优化前后实测对比

我们在 240 条多意图真实工单回放集（并发 20）上做了三轮阶梯压测，结果非常诚实。每一步改进都能对应到清晰的收益数字。

| 实验版本 | 多意图准确率 | 平均跳数 | P95 延迟 | 单会话平均 Token | 死循环触发率 |
| --- | --- | --- | --- | --- | --- |
| 基线：单智能体 22 工具 | 68.3% | 5.4 | 11.8s | 28,900 | 6.7% |
| V1：主管路由（全量透传） | 81.2% | 4.1 | 9.6s | 29,400 | 3.8% |
| V2：结构化契约+子图裁剪 | 86.7% | 3.2 | 5.4s | 6,850 | 0.4% |
| V3：加直通规则+Redis熔断 | 87.1% | 2.4 | 3.7s | 5,120 | 0.0% |

下面是用 Bash 在预发环境一键触发回放并校验熔断零漏网的脚本片段。

```bash
set -euo pipefail
python -m eval.replay_suite \
  --dataset data/tickets_240.jsonl \
  --concurrency 20 \
  --config configs/supervisor_policy.yaml \
  --out reports/v3_run.json

jq -e '.summary.loop_rate == 0 and .summary.p95_sec <= 4.5' reports/v3_run.json
echo "Gate passed: loop_rate=0, p95<=4.5s"
```

把 `jq -e` 接进 CI 门禁后，任何一次 Prompt 改动如果把循环率推高哪怕 0.1%，或者把 P95 拉过 4.5 秒，流水线会直接拦住不让上线。

为了保证离线回放结果可信，我们还单独固定了一份「边界难例集」，里面专门塞入了用户中途改口、单句同时包含退款与开票、子接口随机返回 503 超时以及恶意提示词注入四类场景。每次大促前我们都会把这份难例集跑满十遍，确认降级路径没有出现静默白屏或重复派单。

另一个值得投入的小工具是「单会话决策树回放器」。它读取上表的 `agent_route_events` 后，用缩进树形把每一跳的理由码、输入 Token 和耗时打印出来，值班同学再也不用在一堆混杂日志里肉眼拼时间线了。

## 七、多智能体路由六个高频坑复盘

这六个坑我们在灰度期间几乎全踩了一遍，每一条都对应真实的工单事故或账单异常，按排查优先级整理如下。

| 序号 | 高频坑点 | 线上典型症状 | 真实根因 | 止血与根治方案 |
| --- | --- | --- | --- | --- |
| 1 | 主管与子代理双向客套 | 来回互夸「谢谢补充信息」直到超跳 | 无 `task_id` 签名与 `expected_fact_keys` | 强制结构化契约+近3跳签名去重 |
| 2 | 全量消息透传子图 | 延迟陡增、模型 API 报 `tool_call_id` 错 | 跨子图混塞原始工具消息 | 子图独立消息栈，仅回传摘要与 `facts` |
| 3 | 依赖自然语言判完成 | 已查过订单又反复派单查订单 | 状态只存 `messages` 没建 `task_board` | 把完成态落到确定性字段，代码先判 |
| 4 | 错误信息被吞成空白 | 子代理查库超时后主管一直重试 | 异常捕获返回空字符串，主管以为没查到 | 暴露结构化 `last_error`，连续2次熔断 |
| 5 | `recursion_limit` 当唯一保护 | 报错前用户苦等 30 秒且烧光预算 | 缺乏业务层跳数与 Token 预算闸门 | 五层护栏前置，超限优雅跳转 `fallback` |
| 6 | 并发请求撕裂内存状态 | 连点两次发送绕过跳数上限 | 计数只存在单请求图状态中 | Redis Lua 原子计数+会话级短锁 |

补充一条很容易忽略的细节：**主管节点的温度必须设为 `0`**。曾有同学为了「语气更自然」把主管温度调到 `0.6`，结果同样的状态回放十次出现三种路由路径，彻底没法复现线上 bug。语气自然那是 `synthesizer` 节点该干的事，路由决策只求稳定和可复现。

除此之外，我们还在子代理结束返回前增加了一层「输出契约校验」。只要子代理声明任务完成却没有填回任何预期的事实键，适配器会立刻记为 `partial_done`，由主管决定是否改走知识库兜底或转交人工，绝不让「看起来查完了、其实啥也没拿到」的空结果悄悄流入最终回复。

## 八、主管路由架构上线前检查清单

发版前对照这张清单逐项勾完，少一项都建议推迟放量，尤其是涉及写工具和资金类子代理的场景。

| 检查项 | 验收标准 | 负责人 | 状态 |
| --- | --- | --- | --- |
| 主管工具零写权限 | 主管节点未挂载任何修改业务数据的工具 | 后端 | 待勾 |
| 路由温度锁死 | 主管 LLM `temperature=0` 且启用结构化输出 | 算法 | 待勾 |
| 子图消息隔离 | 子代理工具消息不回灌全局 `messages` | 后端 | 待勾 |
| 摘要长度硬截断 | 子代理回传摘要 ≤400 字，实体落 `facts` | 后端 | 待勾 |
| 五层护栏全开 | 跳数/签名/连续失败/Token/墙钟超时均实测触发 | QA | 待勾 |
| Redis 并发锁生效 | 连发双请求时第二个稳定返回 429 或排队 | 运维 | 待勾 |
| 断点恢复演练 | 在 `interrupt()` 挂起期重启 Pod 后可继续执行 | 运维 | 待勾 |
| CI 回放门禁 | 240 条基准集 `loop_rate == 0` 且 P95 ≤4.5s | 算法 | 待勾 |

如果你的系统目前还在「单智能体挂 20 个工具」的阶段，建议先抽 2 个边界最清晰的高频域做主管路由灰度，跑通契约、子图裁剪和五层护栏后再扩到第 3～5 个子代理。稳住收敛路径，比盲目堆叠智能体数量重要十倍。

等灰度流量连续两周稳定、死循环拦截为零且 P95 延迟满足 SLO 后，再逐步迁移剩余长尾域，并保留一键切回直连或人工的灰度开关。多智能体架构真正的成熟标志，不是它能自主发挥多少轮，而是它在任何异常场景下都能体面、可控、低成本地停下来。
