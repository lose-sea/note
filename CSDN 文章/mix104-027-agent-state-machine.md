# Agent 多轮状态机设计实战：防跑偏、阶段收敛与退出门禁

> 去年冬天我们把一代 ReAct 自由循环 Agent 推到企业售后工单场景，三天内就收到了两百多次无效转人工。模型要么在查询接口之间原地打转十几轮，要么漏问核心订单号就直接编造退货结论。
>
> 真正救回线上指标的，不是换更大的模型，而是把“自由决定下一步”改成“受控状态机 + 显式退出门禁”。这篇文章复盘我们落地多轮状态机的完整结构、契约字段、门禁阈值和压测数据。

## 一、为什么多轮自由对话必然跑偏

### 1.1 生产客服故障复盘

我们最初用一段 1800 字的系统提示词约束售后 Agent，期望它依次完成意图识别、信息补齐、订单核验、方案协商和结论登记。小流量内测时，30 条黄金用例通过率达到了 90%，团队一度以为可以放量。

上线第二天早高峰，并发刚涨到 120 QPS，监控台就出现两条异常曲线。平均对话轮次从 4.2 飙升到 11.7，单会话 Token 消耗翻了 2.8 倍，工单完结率反而跌破 61%。

抽查 50 条失败轨迹后，问题非常集中。用户只要插一句“顺便帮我查下上个月的发票”，自由循环模型就会立刻丢掉当前退货进度，重新进入查询分支。等它回答完发票问题，再也不记得还要补收货地址和破损照片。

更隐蔽的一类事故是“假成功”。模型在还没拿到物流签收记录时，就输出了礼貌的收尾话术并触发关闭会话工具。用户第二天追问时，工单状态已经被写成已办结。

### 1.2 三类典型失控信号

在复盘会上，我们把自由循环的跑偏行为归成三类可量化信号，方便后续直接做线上监控。

第一类是阶段回跳失控。例如已经拿到核验结果进入方案确认，却因为用户口语化追问“真的能退吗”，又退回重新调用查单接口。同一张订单在一次会话里被查了 6 次。

第二类是槽位漂移与空转。提示词里写了必须收集五个字段，但模型经常在两三个字段之间反复确认，既不推进下一阶段，也不触发澄清上限，导致用户在第 8 轮直接退出。

第三类是越权早退。没有调用必须的写库工具，也没有拿到后端返回的确认回执，模型单凭“应该已经处理好了”的语义惯性就结束了流程。这类故障最伤业务信任。

| 编排方案 | 流程可控性 | 灵活性 | 平均轮次 | 跑偏修复成本 | 适用场景 |
| --- | --- | --- | --- | --- | --- |
| ReAct 自由循环 | 低，依赖提示词自律 | 极高，支持任意跳转 | 8~15 轮易波动 | 高，常引发跷跷板效应 | 开放探索、一次性问答 |
| 固定 DAG 工作流 | 极高，路径完全硬编码 | 低，难处理插话改意 | 固定 3~5 步 | 中，改动需改拓扑代码 | 离线批处理、报表生成 |
| 分层状态机 + 门禁 | 高，允许受控局部回退 | 中高，节点内自由推理 | 稳定在 4~6 轮 | 低，按状态补守卫即可 | 多轮客服、审批、排障 |
| 多 Agent 群聊协商 | 较低，易发生相互礼让 | 高，适合头脑风暴 | 难以预测 | 极高，排障日志分散 | 调研汇总、方案评审 |

从上表能看得很清楚，我们要的不是把 Agent 退化成死板脚本，而是把“宏观阶段迁移”收归代码，“微观语言理解与槽位抽取”留给模型。

## 二、Agent 状态机分层与边界设计

### 2.1 状态节点与职责切分

很多团队第一版状态机写得失败，原因是把状态拆得过细，动不动三十多个节点。结果每增加一条业务话术就要加五条边，维护成本瞬间失控。

我的经验是按“业务里程碑”而不是按“接口数量”切分状态。只要两个动作共同服务同一个用户可见目标，而且失败回退策略一致，就合并到同一个节点里。

在我们的售后 Agent 中，主状态收敛成了 7 个：接入分流、信息补齐、后台核验、方案生成、用户确认、执行登记和结束收尾。另外保留 2 个全局兜底状态：人工接管和异常中止。

每个状态节点必须写死四件事：入口前置条件、本阶段最大轮次、允许调用的工具白名单、以及未达成时的出口方向。少写任何一项，后面都会变成隐藏的自由循环。

| 状态节点 | 入口条件 | 最大轮次 | 工具白名单 | 超时或失败去向 |
| --- | --- | --- | --- | --- |
| INTAKE | 会话新建 | 1 轮 | classify_intent | FALLBACK_HUMAN |
| SLOT_FILL | 意图已锁定 | 3 轮 | check_address_fmt | FALLBACK_HUMAN |
| VERIFY | 必填槽位齐全 | 2 轮 | query_order, query_logistics | SLOT_FILL 或 HUMAN |
| PROPOSE | 核验状态已回写 | 2 轮 | calc_refund_policy | FALLBACK_HUMAN |
| CONFIRM | 已生成候选方案 | 2 轮 | 无外部写工具 | PROPOSE 或 HUMAN |
| EXECUTE | 用户明确同意 | 1 轮 | create_rma, notify_user | ABORT_ALERT |
| EXIT_GATE | 执行回执已入库 | 1 轮 | read_ticket_receipt | EXECUTE 或 HUMAN |

这张表落地之后，新同学看一眼就能回答“当前为什么卡在这里”。以前翻 2000 字提示词猜原因的日子彻底结束了。

### 2.2 转移边与守卫条件

状态机里最关键的设计原则是“默认拒绝”。也就是说，任何未在边表中声明的跳转请求，无论模型输出多自信的理由，引擎都直接拦截并记录一次非法迁移告警。

我们还把“用户插话”单独抽成旁路事件，而不是强行把所有节点两两连线。比如用户在 SLOT_FILL 阶段突然问运费政策，引擎先挂载一个只读子问答，回答完毕后把指针原样放回 SLOT_FILL。

这种主干状态 + 只读旁路的设计，既保留了对话体验的自然感，又避免主状态被临时问题冲散。线上实测下来，插话后的主流程恢复率从 48% 提到了 96.4%。

## 三、阶段收敛拓扑与状态流转设计

### 3.1 主干链路与回退通道

为了让整个团队对阶段推进有一致心智，我们在代码仓库里直接维护了一份状态拓扑图，每次改动状态边都要同步更新评审。

```mermaid
stateDiagram-v2
    [*] --> INTAKE
    INTAKE --> SLOT_FILL: 意图置信度 >= 0.75
    INTAKE --> HUMAN: 低置信度或投诉词
    SLOT_FILL --> VERIFY: 必填槽位齐全
    SLOT_FILL --> HUMAN: 连续补问超 3 轮
    VERIFY --> PROPOSE: 订单核验通过
    VERIFY --> SLOT_FILL: 订单号无效(最多 1 次)
    PROPOSE --> CONFIRM: 方案符合风控上限
    CONFIRM --> EXECUTE: 用户明确确认
    CONFIRM --> PROPOSE: 请求调整方案(最多 1 次)
    EXECUTE --> EXIT_GATE: 拿到后端回执号
    EXIT_GATE --> [*]: 三重门禁全部通过
    EXIT_GATE --> HUMAN: 回执缺失或校验失败
```

注意图里的两个细节。第一，所有回退边都必须带计数上限，比如 VERIFY 退回 SLOT_FILL 最多 1 次，防止两个节点之间形成乒乓死循环。

第二，EXECUTE 节点禁止直接连向结束态，中间必须横着一道 EXIT_GATE。这道门禁虽然只多花 40 毫秒左右的本地校验和一次只读查询，但能把“假成功”几乎清零。

### 3.2 超时熔断与人工接管

单靠节点级轮次上限还不够，因为极端情况下用户会在每个节点都恰好压线通过。如果 6 个节点全跑满上限，总轮次依然会超过 12 轮，用户耐心早就耗光了。

因此我们叠加了三层熔断计数器：单节点最大轮次、全局最大轮次（默认 9 轮）、以及连续无进展轮次（连续 2 轮槽位集合没有任何新增或修正）。

只要命中任意一层，状态机不再请求模型生成挽留话术，而是直接带着结构化摘要流转到 HUMAN。摘要里包含已收集槽位、已调用工具回执、失败原因码，坐席接手时不用让用户重复说一遍。

很多产品经理担心熔断太严会推高转人工率。我们的实测刚好相反：无效死循环砍掉后，真正能自助完成的用户更愿意配合补信息，总体人工接管率反而从 31.5% 降到了 22.8%。

## 四、声明式状态定义与字段契约

### 4.1 槽位约束与版本字段

我们早期把转移逻辑写死在 Python 的一大串 if-else 里，后来业务线扩到退款、换货、补发三条线，代码很快膨胀到难以评审。换成 YAML 声明式配置后，逻辑与规则终于解耦。

下面这段配置是我们生产里裁剪后的骨架示例，把每个节点的轮次上限、工具白名单、必填槽位和退回上限都显式写出来。

```yaml
version: "2.3"
global_guards:
  max_total_turns: 9
  max_stagnant_turns: 2
  max_rollback_per_edge: 1
states:
  SLOT_FILL:
    max_turns: 3
    required_slots: [order_id, reason_code, photo_url]
    allowed_tools: [check_address_fmt]
    next_on_ready: VERIFY
    on_exceed: HUMAN
  VERIFY:
    max_turns: 2
    allowed_tools: [query_order, query_logistics]
    next_on_ready: PROPOSE
    fallback_edge: SLOT_FILL
  EXIT_GATE:
    max_turns: 1
    require_receipt: true
    allowed_tools: [read_ticket_receipt]
    next_on_ready: DONE
    on_exceed: HUMAN
```

配置里最容易被忽略的是 `version` 字段。线上长会话可能跨越一次发版周期，如果老会话按 v2.2 结构存进数据库，新代码按 v2.3 规则推进，就会因为缺字段直接报错。

我们的做法是每条会话绑定创建时的 `graph_version`，直到它完结前都由对应版本的只读配置解释执行。老版本最多保留 7 天自动过期，兼顾平滑升级和代码整洁。

### 4.2 工具权限白名单设计

不要指望提示词里一句“现在不要调用创建工单工具”能防住误操作。真正可靠的做法是在工具调度层做物理拦截：模型请求的 `tool_name` 必须同时满足全局注册表和当前节点的 `allowed_tools`。

同时，模型在每一轮推理中不能只返回自然语言，必须输出受 Schema 校验的结构化决策信封。下面是一份典型输出示例。

```json
{
  "current_state": "VERIFY",
  "proposed_state": "PROPOSE",
  "confidence": 0.88,
  "extracted_slots": {
    "order_id": "SO202612018842",
    "reason_code": "DAMAGED_BOX"
  },
  "missing_slots": [],
  "evidence_ids": ["tool:query_order:9f12a", "tool:query_logistics:3c08b"],
  "user_reply": "已核验您的订单和签收记录，当前符合极速换货条件。"
}
```

这里有一个很实用的约束：`evidence_ids` 必须是由运行时注入的真实工具调用 ID，而不是模型自己编的字符串。引擎会逐个查表核对这些 ID 是否属于本会话且状态为成功。

只要模型企图凭空捏造一句“已核验通过”，校验器在本地就能一秒抓包，直接拒绝状态推进并触发重试或降级。

```python
from pydantic import BaseModel, Field
from typing import List, Dict

class TransitionEnvelope(BaseModel):
    current_state: str
    proposed_state: str
    confidence: float = Field(ge=0.0, le=1.0)
    extracted_slots: Dict[str, str]
    missing_slots: List[str]
    evidence_ids: List[str]

def check_transition(env: TransitionEnvelope, cfg: dict, real_ev: set) -> tuple[bool, str]:
    state_cfg = cfg["states"][env.current_state]
    allowed = {state_cfg.get("next_on_ready"), state_cfg.get("fallback_edge")}
    if env.proposed_state not in allowed:
        return False, "illegal_edge"
    if not set(env.evidence_ids).issubset(real_ev):
        return False, "forged_evidence"
    return True, "ok"
```

这段守卫代码虽然不到二十行，但上线首周就拦截了 137 次非法跳转和 19 次伪造核验引用，证明模型在高并发长对话里确实会出现“惯性抢跑”。

## 五、退出门禁与防提前终止策略

### 5.1 三重校验与证据闭环

退出门禁（Exit Gate）是整套状态机里性价比最高的一道防线。它的目标非常单一：确保任何被标记为“已完成”的会话，在事实层、业务层和话术层都站得住脚。

我们把退出门禁拆成三级规则，只有三级全部通过，状态机才允许落库 DONE 并释放会话。

| 门禁层级 | 检查维度 | 判定规则与阈值 | 未通过动作 |
| --- | --- | --- | --- |
| L1 事实门禁 | 必填槽位与回执 | 必填字段非空且存在真实 receipt_id | 退回 EXECUTE 或转人工 |
| L2 政策门禁 | 金额与风控边界 | 退款金额 <= 订单实付，超 500 元需复核 | 强制切入 HUMAN 审批 |
| L3 一致性门禁 | 话术与库状态对齐 | 回复中声明的动作与数据库状态一致 | 丢弃草稿并重写收尾语 |
| L4 安全门禁 | 敏感信息与越权 | 不含他人订单号、内部错误栈和密钥 | 截断输出并触发告警 |

L3 一致性门禁是最容易被低估的。我们曾经遇到后端创建换货单成功了，但模型在收尾话术里顺嘴说成“已为您全额退款”，引发了用户投诉。加了一层轻量的正则加小模型校验后，此类口径冲突降到了千分之一以下。

```python
def evaluate_exit_gate(ctx: dict, max_auto_refund: float = 500.0) -> tuple[bool, str]:
    missing = [k for k in ctx["required_slots"] if not ctx["slots"].get(k)]
    if missing:
        return False, f"missing_slots:{','.join(missing)}"
    receipt = ctx.get("receipt")
    if not receipt or receipt.get("status") != "COMMITTED":
        return False, "missing_committed_receipt"
    refund = float(ctx.get("refund_amount", 0.0))
    if refund > float(ctx.get("paid_amount", 0.0)):
        return False, "refund_exceeds_paid"
    if refund > max_auto_refund and not ctx.get("human_approved"):
        return False, "need_human_approval"
    if ctx.get("reply_action") != receipt.get("action_type"):
        return False, "reply_state_mismatch"
    return True, "pass"
```

注意函数里的金额和状态判断全是确定性 Python 代码，不把判断权交给大模型。经验上，凡是涉及金钱、权限和数据库终态的门禁，宁可写十行硬规则，也别写一百字提示词。

### 5.2 拒答与补问门禁阈值

除了防止提前结束，还要处理另一种极端：用户输入高度模糊或者明显不在业务范围内，Agent 还在硬着头皮补问。

我们在 INTAKE 和 SLOT_FILL 之间设了两个置信度区间。意图置信度 ≥ 0.75 直接进入主流程；落在 0.45 到 0.75 之间允许发一次二选一澄清问题；低于 0.45 连续两次则直接拒答或转人工。

对于必填槽位里的图片类证据（如破损照片），如果用户明确表示“没拍照，现在也不方便拍”，模型必须立刻识别出“拒绝补齐”，切入降级规则或人工审核，而不是像复读机一样继续索要第三遍。

## 六、持久化快照与断点恢复机制

### 6.1 幂等事件表设计

多轮对话经常遇到网络抖动、网关超时和用户连点发送。如果状态只放在内存里，服务一重启，几十个正在确认方案的会话全丢了。

我们采用“当前快照表 + 追加事件流”的双表结构。快照表用于毫秒级读取当前状态和槽位，事件表按 `session_id + turn_id` 建唯一索引，天然拦住重复请求。

```sql
CREATE TABLE agent_session_snapshot (
    session_id   VARCHAR(64) PRIMARY KEY,
    graph_ver    VARCHAR(16) NOT NULL,
    state        VARCHAR(32) NOT NULL,
    version      INT NOT NULL DEFAULT 0,
    turn_count   INT NOT NULL DEFAULT 0,
    stagnant_cnt INT NOT NULL DEFAULT 0,
    slots_json   JSONB NOT NULL,
    updated_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE UNIQUE INDEX uk_event_idem ON agent_session_event (session_id, client_msg_id);
```

每次工具调用成功返回后，系统先把 `tool_call_id` 和摘要结果写入事件表，再推进快照表。即便进程在调用结束后瞬间 OOM 重启，恢复时也能直接复用已有回执，不会重复创建两张退货单。

### 6.2 并发冲突与乐观锁

用户在移动端经常一秒钟连发两条消息：“订单号是 123”“不对，是 124”。如果两个 Worker 同时读到 `version = 3` 并各自推进，先写完的那条会被后写完的静默覆盖，导致槽位错乱。

我们在更新快照时统一加上 `WHERE version = old_version` 乐观锁条件。更新影响行数为 0 时，不直接报错给用户，而是短暂退避后重新拉取最新快照合并处理。

```python
def commit_state(conn, sid: str, old_ver: int, new_state: str, slots: dict) -> bool:
    sql = """
        UPDATE agent_session_snapshot
        SET state = %s, slots_json = %s, version = version + 1,
            turn_count = turn_count + 1, updated_at = NOW()
        WHERE session_id = %s AND version = %s
    """
    with conn.cursor() as cur:
        cur.execute(sql, (new_state, slots, sid, old_ver))
        return cur.rowcount == 1
```

配合网关层的 `session_id` 轻量互斥锁（TTL 设 15 秒），我们把并发乱序引发的状态覆写故障压到了零。

## 七、压测观测指标与线上调优实践

### 7.1 核心收敛指标基线

只看大模型离线评分很容易误判生产表现。上线前后我们用 2000 条脱敏历史工单做了回放压测，其中故意混入了 15% 的插话、改口、缺字段和工具超时用例。

| 核心指标 | 改造前(自由循环) | 改造后(状态机+门禁) | 变化幅度 | 线上告警阈值 |
| --- | --- | --- | --- | --- |
| 工单真完结率 | 61.2% | 84.7% | +23.5% | < 80% 告警 |
| 假成功早退率 | 6.8% | 0.2% | -97.1% | > 0.5% 阻断 |
| 平均对话轮次 | 11.7 轮 | 5.1 轮 | -56.4% | > 7.5 轮预警 |
| 单会话 Token 均值 | 14,600 | 5,900 | -59.6% | > 8,500 排查 |
| 非法状态转移拦截 | 无统计 | 1.4% 拦截并恢复 | 可观测化 | > 3.0% 告警 |

这里最具欺骗性的是 Token 均值变化。很多人以为引入状态机、每轮都要加结构化校验会变慢变贵，实际上砍掉重复查单和原地打转后，总成本反而省了近六成。

下面是一段真实的线上拦截回放日志，展示门禁如何在最后一步挡住一次误判收尾。

```text
[2026-12-18 14:22:09] sid=s_9081 state=EXECUTE tool=create_rma status=TIMEOUT
[2026-12-18 14:22:10] sid=s_9081 model_proposed=DONE reply="已为您提交退货单"
[2026-12-18 14:22:10] sid=s_9081 EXIT_GATE BLOCK reason=missing_committed_receipt
[2026-12-18 14:22:10] sid=s_9081 action=RETRY_TOOL idemp_key=rma_s_9081_01
[2026-12-18 14:22:11] sid=s_9081 tool=create_rma status=COMMITTED receipt=RMA77410
[2026-12-18 14:22:11] sid=s_9081 EXIT_GATE PASS -> state=DONE
```

如果当时没有 EXIT_GATE，这条日志里已经把一句“已为您提交”发给了用户，后端其实根本没有生成退货单。

### 7.2 灰度放量与回滚演练

我们没有一次性全量切流，而是按 5% → 20% → 50% → 100% 四档推进，每档至少观察两个早晚高峰。放量前还要用命令行跑一轮混沌回放，专门验证工具超时和乱序输入时的收敛性。

```bash
python -m eval.replay_fsm \
  --dataset data/aftersales_2000.jsonl \
  --graph configs/aftersales_v2_3.yaml \
  --inject-tool-timeout 0.08 \
  --max-false-done 0.005 \
  --report reports/fsm_gate_check.json
```

监控规则同样要提前配进 Prometheus。我们重点盯紧非法转移率、连续无进展熔断率和假成功抽检率三条线，避免出现“静默降级两天没人发现”。

```yaml
groups:
  - name: agent_fsm_alerts
    rules:
      - alert: AgentInvalidTransitionHigh
        expr: rate(agent_fsm_invalid_transition_total[5m]) / rate(agent_fsm_turns_total[5m]) > 0.03
        for: 5m
        labels: { severity: warning }
      - alert: AgentExitGateBlockSpike
        expr: rate(agent_exit_gate_block_total[5m]) > 0.5
        for: 3m
        labels: { severity: critical }
```

配好这组规则后，每次更新提示词或微调小模型，只要输出格式偏了或者开始抢跑，五分钟内值班群就能收到精准报警。

## 八、六个高频坑与上线前检查清单

### 8.1 六个高频故障踩坑

下面这六个坑都是我们真金白银踩出来的，几乎每个都会让多轮状态机在上线第一周翻车。

| 序号 | 高频坑点 | 线上现象 | 根因分析 | 修复动作 |
| --- | --- | --- | --- | --- |
| 1 | 状态拆分过细 | 边数量爆炸，改一句话动五处 | 按接口粒度而非业务里程碑建模 | 收敛至 6~9 个主状态，旁路处理问答 |
| 2 | 回退边无次数上限 | 两节点间无限乒乓烧光 Token | 未给 `fallback_edge` 设独立计数器 | 每条回退边限 1 次，超限直转人工 |
| 3 | 只信模型自报证据 | 伪造核验结果绕过门禁 | `evidence_ids` 未做运行时查表 | 由执行层注入真实 ID，逐个比对集合 |
| 4 | 忽视配置版本隔离 | 发版瞬间在途老会话大面积报错 | 快照未绑定 `graph_ver` 字段 | 多版本并行解释，保留 7 天自动退役 |
| 5 | 缺写操作幂等键 | 门禁重试导致重复生成两张工单 | 工具超时后未带唯一幂等键重发 | 事件表建唯一索引，透传 `idemp_key` |
| 6 | 话术与终态未对账 | 办了换货却回复“已全额退款” | EXIT_GATE 只查库不查收尾草稿 | 增加 L3 一致性校验，不符即重写 |

### 8.2 上线前检查清单

在把任何多轮 Agent 状态机推上生产之前，建议按下面这张清单逐项打勾验收，少一项都不要急着放量。

| 检查维度 | 检查项 | 验收标准 | 负责人 |
| --- | --- | --- | --- |
| 拓扑与守卫 | 默认拒绝未知跳转边 | 所有未声明边 100% 被拦截并告警 | 后端开发 |
| 收敛边界 | 单节点、全局、无进展三层熔断 | 任意异常用例 ≤ 9 轮必退出 | 后端开发 |
| 权限隔离 | 节点级工具白名单物理校验 | 非白名单工具调用拦截率 100% | 安全/平台 |
| 退出门禁 | L1~L4 门禁覆盖所有终态出口 | 压测集假成功早退率 ≤ 0.5% | 测试/算法 |
| 并发与恢复 | 快照乐观锁 + 幂等键 + 版本字段 | 强杀进程与连点压测零丢状态 | SRE/后端 |
| 观测与回滚 | 指标大盘、告警阈值与一键切流开关 | 5 分钟内可回退至上一稳定版本 | SRE/值班 |

把这套“分层状态机 + 声明式契约 + 硬编码退出门禁”搭起来之后，你会发现大模型的角色彻底变了：它不再是无人看管的实习生，而是在明确护栏内高效发挥语言优势的专业协作者。

如果你手里的多轮 Agent 还在靠不断往系统提示词里加“千万不要……”来打补丁，不妨今天就先抽出一张状态图、写死一个 EXIT_GATE。往往这一步改完，线上稳定性和 Token 账单就会同时给你惊喜。
