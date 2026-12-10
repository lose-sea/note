# Agent 计划-执行-反思三循环实战

> 上线第三周，我们的 Agent 成功率从 78% 掉到 51%，日志里却没有一条异常。
> 翻完 300 多条轨迹我才承认：它每一步都做对了，只是从第一步起方向就错了。
> 补上反思循环后成功率回到 86%，token 只涨 19%。这笔账值得算清楚。

## 一、只执行不规划的短视陷阱

最早那版 Agent 只有一个 while 循环：解析意图、选工具、执行、看回执、再来一轮。代码不到 80 行，两天上线，演示效果很好。

问题在第三周集中爆发。用户说「把 staging 的订单表同步到分析库」，它第一步就选了 `DELETE FROM ods_orders`，然后一路正确地把我那张表删空了。

这里面没有一步是错的。工具没选错，参数没填错，回执也正常返回。错的是它从来没有停下来问一句：这条路径到底通往哪里。

```python
def run_short_sighted(task, tools, max_steps=12):
    ctx = {"task": task, "history": []}
    for _ in range(max_steps):
        step = llm_choose_next(ctx)          # 只看下一步，不看全局
        result = tools[step["name"]](**step["args"])
        ctx["history"].append((step, result))
        if step.get("done"):
            return result
    return {"error": "step_budget_exhausted"}
```

这段代码平均跑 9.4 步、耗时 11 秒、花掉 2,100 token。看上去效率不低，但它没有任何一处能表达「整件事该怎么做」，所以也就没有任何一处能被纠错。

### 1.1 短视的三类典型表现

第一类是局部最优。每一步都挑当下打分最高的工具，整体路径却绕远甚至反向，典型现象是连续 3 步都在查同一张表的元数据。

第二类是不可逆动作前置。删表、发通知、调外部计费接口，这些动作被排在验证之前，一旦错就没有回头路。

第三类是目标漂移。跑到第 6 步时上下文里全是中间结果，最初那句用户诉求被稀释得只剩一个模糊影子。

三类表现共用一个根因：Agent 没有一份显式的、可被审视的计划对象。全部意图都藏在隐式上下文里，既检查不了，也回滚不了。

### 1.2 一次方向性错误的复盘

我把删表事故的完整轨迹拉出来，按步骤标了时间戳和 token 消耗，逐条对。

前 4 步花了 11 秒、2,300 token，全部用于「确认表是否存在」。第 5 步执行删除，用时 0.8 秒。

也就是说，99% 的算力花在了一件无关紧要的事上，而真正该确认的「这张表是不是源表」一次都没查过。

这是短视循环最典型的特征：它对「下一步做什么」极度敏感，对「整件事该怎么做」完全无感，而后者才是事故的真正来源。

从那以后我给规划加了一条硬约束：凡是涉及 `DELETE`、`DROP`、全表 `UPDATE` 的步骤，前面必须存在一个状态为成功的校验步骤，否则整个计划判为非法。

### 1.3 规划阶段只做三件事

后来我把规划阶段压到极简，只做三件事，多一件都不加。

一是写目标，用一句话复述诉求，必须包含对象、动作、期望终态三个要素。

二是列步骤，3 到 7 步，每步显式标注 `reversible` 布尔值，不可逆的步骤必须带验证前置。

三是定验收，每步给一个可机械判定的成功条件，禁止写「看起来正常」「没有报错」这类描述。

规划产物不是给人看的文档，它是后面反思阶段用来比对的基准线。没有基准线，反思就退化成复读日志。

## 二、计划执行反思三阶段状态机

三阶段不是三段代码，而是一个显式状态机：状态可枚举，迁移可审计，每个状态都有进入条件和退出条件。

我坚持用状态机而不是纯函数链，唯一的理由是故障排查。函数链出事只能靠日志猜，状态机出事能直接从 `phase` 字段定位到卡在哪一环。

### 2.1 三个状态与四条迁移

主干只有三条边：Plan 到 Execute、Execute 到 Reflect、Reflect 回到 Execute。旁路两条：Reflect 到 Replan、Execute 到 Escalate。

```mermaid
stateDiagram-v2
    [*] --> Plan
    Plan --> Plan: 计划校验失败(<=2次)
    Plan --> Execute: 校验通过
    Execute --> Reflect: 单步结束
    Reflect --> Execute: 继续下一步
    Reflect --> Replan: 偏离或失败
    Reflect --> Done: 全部验收通过
    Replan --> Plan: 预算未耗尽
    Replan --> Escalate: 超出上限
    Execute --> Escalate: 硬性策略拦截
    Done --> [*]
    Escalate --> [*]
```

注意 `Plan --> Plan` 这条自环。计划校验失败允许原地重写两次，这是最便宜的纠错位置，比跑到第 5 步再重规划省 4 倍 token。

### 2.2 状态如何持久化

状态必须落库，不能只存在内存里。原因很朴素：Agent 跑一次动辄 40 秒，进程重启、超时重试、人工介入都会打断它。

```python
from enum import Enum

class Phase(str, Enum):
    PLAN = "plan"
    EXECUTE = "execute"
    REFLECT = "reflect"
    REPLAN = "replan"
    ESCALATE = "escalate"
    DONE = "done"

TRANSITIONS = {
    Phase.PLAN:    {Phase.EXECUTE, Phase.REPLAN},
    Phase.EXECUTE: {Phase.REFLECT, Phase.ESCALATE},
    Phase.REFLECT: {Phase.EXECUTE, Phase.REPLAN, Phase.DONE},
    Phase.REPLAN:  {Phase.PLAN, Phase.ESCALATE},
}
```

每次写状态前先查 `TRANSITIONS`，非法迁移直接抛异常而不是静默写入。这条校验帮我抓到过一次「Reflect 直接跳 Done」的逻辑漏洞，那会让未验收的计划被标记成功。

### 2.3 为什么不用纯函数链

纯函数链 `plan(execute(reflect(...)))` 写起来漂亮，但它把「第几次反思」这个关键计数丢进了递归栈，取不出来。

而重规划上限、反思频率、预算熔断，全都依赖这个计数。计数不可见，限额就无法执行。

状态机的代价是多一张表、多一次读写，约 8ms 开销。换来的是任意时刻都能回答「它现在在哪、还剩几次机会」，我认为非常值。

## 三、反思触发条件与频率控制

最贵的错误是把反思做成每一步都跑。我最早那版每步反思一次，token 直接翻了 2.4 倍，成功率只提升 6 个百分点。

反思必须稀疏。只在信号出现时触发，而不是按步轮询。

### 3.1 五类触发信号

我最终只保留五类信号，其他全部删掉，因为它们要么噪声太大，要么与已有信号高度重合。

| 信号 | 判定依据 | 实测命中率 | 是否保留 |
| --- | --- | --- | --- |
| step_failed | 工具返回错误或超时 | 31% | 保留 |
| confidence_low | 模型自评置信度 < 0.62 | 44% | 保留 |
| cost_overrun | 已花 token 超预算 75% | 12% | 保留 |
| irreversible_next | 下一步不可逆且本轮未反思 | 9% | 保留 |
| loop_detected | 连续 2 步同名工具同参数 | 4% | 保留 |

`confidence_low` 命中率最高，但也最容易误报。它能救的多数是「参数半猜」的场景，所以我把阈值卡在 0.62 而不是 0.5。

### 3.2 阈值参数的取值范围

参数不能凭感觉定，我给每个参数划了安全区间，超出区间必然出问题。

```yaml
reflect:
  triggers:
    step_failed:      {enabled: true, threshold: 1}
    confidence_low:   {enabled: true, threshold: 0.62}
    cost_overrun:     {enabled: true, ratio: 0.75}
    irreversible_next:{enabled: true, threshold: 1}
    loop_detected:    {enabled: true, repeat: 2}
  limits:
    max_reflect_per_run: 3
    max_reflect_per_step: 1
    max_replan_per_run: 1
  budget:
    reflect_token_ratio_cap: 0.25
    wall_clock_ms: 45000
```

`max_reflect_per_run: 3` 是硬经验值。设 1 太钝，设 5 以上基本等于放任模型自我聊天，中间结果越聊越偏。

另外两个参数容易被忽略。`wall_clock_ms: 45000` 卡的是整轮墙钟上限，不是单次调用超时；`reflect_token_ratio_cap` 卡比例而不是绝对值，因为任务预算差异能到 20 倍，绝对值根本定不准。

### 3.3 防止反思上瘾

模型有个讨厌的倾向：一旦允许反思，它会把反思本身当成任务，反复输出「让我们再想想」。

三种止血手段我都用过，最后同时保留前两种。

一是 `max_reflect_per_step: 1`，同一步骤第二次反思请求直接返回缓存结论。

二是 `reflect_token_ratio_cap: 0.25`，反思消耗超过总预算 25% 就强制进入 Execute 或 Escalate。

三是输出格式约束，反思节点只允许输出三行结构化文本，不给自由发挥空间。

```python
def should_reflect(step, plan, spent):
    signals = []
    if step.status == "failed":
        signals.append("step_failed")
    if step.confidence < cfg["confidence_low"]["threshold"]:
        signals.append("confidence_low")
    if spent.tokens / plan.budget_tokens >= cfg["cost_overrun"]["ratio"]:
        signals.append("cost_overrun")
    if plan.next_is_irreversible and spent.reflect_count == 0:
        signals.append("irreversible_next")
    if step.name in spent.recent_names[-2:]:
        signals.append("loop_detected")
    return signals
```

这个函数返回空列表就继续执行，返回非空才进 Reflect。逻辑简单到不需要单测覆盖复杂分支，上线半年没出过判定错误。

## 四、失败后重规划的边界判定

重规划是最危险的动作。它意味着推翻已有计划，前面花的 token 直接沉没，而且新计划未必更好。

所以我给它设了硬边界：能重规划的场景极少，绝大多数失败应该走「局部补步」而不是「整体重来」。

### 4.1 可重规划与不可重规划

| 失败类型 | 处理方式 | 理由 |
| --- | --- | --- |
| 工具参数错误 | 局部补步 | 计划骨架没问题，改参数即可 |
| 外部接口临时 5xx | 重试 2 次后补步 | 属于环境抖动，不该动计划 |
| 目标理解偏差 | 重规划 | 方向错了，补步只会越走越远 |
| 前置条件缺失 | 重规划 | 计划假设不成立，骨架失效 |
| 权限或策略拒绝 | 直接升级 | 任何重规划都绕不过策略层 |

判定入口只有一句：问自己「计划的假设还成立吗」。成立就补步，不成立才重规划。

### 4.2 重规划次数与预算

`max_replan_per_run: 1`。只允许一次，第二次必须升级。

这个 1 不是拍脑袋。我统计过 240 次重规划，第二次重规划的成功率只有 14%，而它平均多花 3,100 token 和 22 秒。

```python
MAX_REPLAN = 1
HARD_BLOCK = {"policy_block", "permission_denied"}

def replan_guard(state, cause):
    if state.replan_count >= MAX_REPLAN:
        return state.escalate("replan_budget_exhausted", cause)
    if cause in HARD_BLOCK:
        return state.escalate("policy_block", cause)
    if state.tokens_used > state.budget * 0.8:
        return state.escalate("budget_guard", cause)
    state.replan_count += 1
    state.plan_version += 1
    return state.to_plan()
```

注意顺序：先查次数，再查策略，最后查预算。顺序反了会出现「预算够但策略已拦」的错误升级原因，排查时会被误导。

### 4.3 降级收尾的正确姿势

升级不是失败，它是把不确定性交还给人类。但交还的方式必须带信息。

我要求 Escalate 状态必须产出三样东西：已完成步骤清单、失败原因归类、以及一个「最小可用结论」。

哪怕任务没做完，也要给出「已经确认了 A 和 B，C 卡在权限」这样的半成品结论。纯甩一句「执行失败」等于把排查成本全转嫁给用户。

## 五、成本与收益的真实实测数据

不谈数字的架构讨论都是空话。我在同一个 200 条任务集上跑了三组配置，每条任务跑 3 次取均值。

任务集覆盖读类（查库、读文档）、写类（改配置、建表）、混合类各三分之一，全部是真实工单脱敏而来。

### 5.1 三组对照实验设计

A 组只有 Execute 循环，B 组加 Plan，C 组加 Plan 与 Reflect。三组用同一个模型、同一套工具、同一个超时。

| 配置 | 成功率 | 平均步数 | token/任务 | P95 延迟 |
| --- | --- | --- | --- | --- |
| A：纯执行 | 61% | 9.4 | 2,100 | 14.2s |
| B：计划+执行 | 79% | 7.1 | 2,650 | 18.6s |
| C：计划+执行+反思 | 86% | 7.6 | 2,520 | 21.3s |

有意思的是 C 组的 token 比 B 组还低。原因是反思提前终止了错误路径，省下的重试比反思本身的开销更多。

### 5.2 成本拆解与边际收益

把 C 组的 2,520 token 拆开看：规划 310、执行 1,780、反思 430。反思只占 17%。

延迟从 18.6 秒涨到 21.3 秒，多出的 2.7 秒里，反思模型调用占 2.1 秒。这个溢价换来 7 个百分点的成功率，按每单人工兜底 4 分钟算，非常划算。

但边际收益有明显拐点。反思预算占比从 17% 提到 35% 时，成功率只从 86% 升到 88%，延迟却涨到 29 秒。

### 5.3 什么场景不划算

三类任务我直接关掉反思。

一是单步任务，比如「查一下这个订单状态」。规划都嫌重，反思纯属浪费。

二是强幂等的读操作，错了重读就行，反思的纠错价值接近零。

三是延迟敏感的同步接口，用户等 300ms 就给答案，多 2 秒等于产品不可用。这类走异步反思，事后补偿。

判断标准很简单：任务最少 5 步、且至少一步不可逆，才值得开反思。少一条就关掉。

读类任务占我们工单的六成，全部关掉反思后延迟回到 12 秒以内。省下的预算集中投给写类和混合类，整体成功率反倒又涨了 2 个百分点。

## 六、与人工审批环节的衔接设计

Agent 的自主边界不是技术问题，是责任问题。凡是不可逆且影响外部系统的动作，我都要求过审批闸门。

但闸门位置放错会让流程彻底瘫痪。放在每次工具调用前，人会被淹没；放在最后一步，事故已经发生。

### 6.1 审批闸门放在哪一层

我把闸门放在「步骤组」边界，而不是单步边界。

一个步骤组是 2 到 4 个原子的连续动作，比如「备份表 → 校验行数 → 清空 → 导入」。组内自动执行，组间检查。

判定规则：只要组内包含 `irreversible=true` 的动作，整个组就进审批队列。这样人一次能审完一个语义完整的动作，而不是审 4 个碎片。

### 6.2 审批单的信息密度

审批单最容易犯的错是给得太多。人看 40 行 diff 就会开始盲签。

我给审批单定了硬限制：摘要不超过 60 字，diff 只给行数和涉及的表，附上计划摘要哈希。

```json
{
  "approval_id": "apr_20261210_0041",
  "run_id": 88213,
  "risk": "irreversible_write",
  "plan_digest": "3f9a1c",
  "summary": "将 staging.orders 全量覆盖至 ods.orders",
  "diff": {"rows": 1284410, "tables": ["ods.orders"]},
  "deadline_utc": "2026-12-10T12:20:00Z",
  "on_timeout": "abort"
}
```

`plan_digest` 是给审计用的。同一份计划被重复提交时，摘要相同，系统可以直接复用上次决策，避免人重复签同一件事。

### 6.3 超时与默认动作

超时必须是 `abort`，不能是 `approve`。这条我改过一次，代价是一次误删预发库。

超时时长按风险分级：写操作 30 分钟，删除类 10 分钟，涉及计费或外发通知 5 分钟。

分级依据是回滚成本，不是业务重要性。一条误发的对账邮件比一次误删索引更难收拾，所以前者给 5 分钟，后者给 10 分钟。

超时后状态机进 Escalate，附带已完成清单。用户回来后可以一键「按原计划续跑」，不需要重新描述需求。

## 七、六个高频坑与对应规避手法

下面六个坑全是我们踩过的，按出现频率排序，每条都给了具体规避手法。

| 坑 | 典型现象 | 规避手法 |
| --- | --- | --- |
| 反思当成任务 | 反复输出「让我们再想想」 | 输出严格三行 + 每步 1 次上限 |
| 计划粒度过细 | 14 步计划，跑 3 步就废 | 步骤数硬限 3～7 步 |
| 状态不落库 | 重启后从头再来 | `phase` 字段落库，迁移先校验 |
| 重规划无上限 | 连续重规划烧穿预算 | `max_replan_per_run: 1` |
| 审批单过载 | 人盲签，闸门形同虚设 | 摘要 ≤60 字，diff 只给行数 |
| 验收条件模糊 | 「看起来正常」被标记成功 | 验收条件必须可机械判定 |

### 7.1 前三个高频坑

第一条最普遍。允许反思不等于要求反思，模型会把「可以反思」理解成「应该反思」，于是每步都想反思一次。

第二条的诱因是模型天生喜欢拆细。14 步的计划看起来很严谨，实际跑到第 3 步就会发现第 4 步的前提不成立，整个后半段报废。

第三条属于工程疏忽。很多人以为进程不会重启，实际上超时重试和人工介入都会触发重启，内存态一丢就前功尽弃。

### 7.2 后三个高频坑

第四条最烧钱。没有上限的重规划会形成「重规划 → 失败 → 再重规划」的正反馈，我见过一次跑掉 11,000 token 才超时。

第五条是流程设计问题。审批单里塞进完整 trace，人前三次会认真看，第五次就开始点通过，闸门反而制造了虚假安全感。

第六条最难改，因为它涉及提示词工程。我的做法是把验收条件写成断言式语句，比如 `row_count(after) == row_count(before)`，让模型无从模糊。

```text
你是反思节点，只做判断，不执行任何动作。

输入：目标、当前计划、已完成步骤、最近一步回执。
输出严格三行，不加标题、不加寒暄：
1) verdict: continue | replan | stop
2) reason: 一句话，必须引用具体步骤编号
3) next_hint: 若为 replan，给出被替换的步骤编号与替换理由

禁止复述输入，禁止给出多条备选建议。
```

这套提示词把反思输出从平均 190 token 压到 45 token，反思成本直接降了七成。

## 八、上线前检查清单与灰度节奏

最后一个问题：怎么安全地把它推上线。我的答案是小流量灰度加可回滚开关，绝不全量首发。

### 8.1 灰度四个阶段

第一阶段 canary 2% 流量，跑 1 小时，只看有没有崩。这个阶段不看成功率，样本太小没有统计意义。

第二阶段 20% 流量跑 2 小时，重点看 `reflect_count` 分布是否异常，均值应该稳定在 0.8 到 1.4 之间。

第三阶段 50% 跑 2 小时，盯 P95 延迟和 Escalate 比例。Escalate 超过 8% 说明阈值太激进，要回调。

第四阶段全量，但保留 `PLAN_REFLECT_MODE=off` 开关，出问题 30 秒内可整体降级回纯执行。

```bash
set -euo pipefail
STAGE="${1:-canary}"
case "$STAGE" in
  canary) PCT=2;   WINDOW=3600 ;;
  ramp)   PCT=20;  WINDOW=7200 ;;
  half)   PCT=50;  WINDOW=7200 ;;
  full)   PCT=100; WINDOW=0    ;;
esac
kubectl set env deploy/agent-core PLAN_REFLECT_MODE=on
kubectl annotate deploy/agent-core rollout-stage="$STAGE" --overwrite
sleep "$WINDOW"
kubectl rollout status deploy/agent-core --timeout=300s
```

脚本里 `sleep` 不是偷懒，是给监控留出积累样本的窗口。灰度最容易犯的错是切完立刻看指标，2% 流量 5 分钟可能只有 3 个样本。

### 8.2 上线前检查清单

以下 9 条全部打勾才允许推全量，缺一条就退回上一阶段。

- 状态落库：`phase`、`replan_count`、`reflect_count` 三个字段可查
- 迁移校验：非法状态迁移会抛异常而非静默写入
- 反思上限：每轮 ≤3 次、每步 ≤1 次已生效
- 预算熔断：反思 token 占比超 25% 自动降级
- 重规划上限：`max_replan_per_run: 1` 且第二次必升级
- 审批闸门：所有不可逆动作组都进队列，超时默认 abort
- 降级开关：`PLAN_REFLECT_MODE=off` 可在 30 秒内生效
- 观测看板：成功率、平均反思次数、Escalate 比例三条曲线
- 回放能力：任意 `run_id` 可完整重放轨迹并定位失败步骤

最后补一条经验：把「六个高频坑」做成发布前的评审问题，让每个改这块代码的人都先回答一遍。比写多少文档都管用。

```sql
CREATE TABLE agent_run (
  run_id        BIGSERIAL PRIMARY KEY,
  task_key      TEXT NOT NULL,
  plan_version  INT  NOT NULL,
  phase         TEXT NOT NULL,
  reflect_count INT  NOT NULL DEFAULT 0,
  tokens        INT  NOT NULL DEFAULT 0,
  latency_ms    INT  NOT NULL DEFAULT 0,
  verdict       TEXT,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

SELECT date_trunc('day', created_at) AS d,
       count(*) FILTER (WHERE verdict = 'ok')::float / count(*) AS success_rate,
       avg(reflect_count) AS avg_reflect,
       sum(tokens) / count(*) AS token_per_run
FROM agent_run
GROUP BY 1 ORDER BY 1 DESC LIMIT 14;
```

这张表是整个方案的观测底座。没有它，上面所有阈值都只是猜的；有了它，每次调整都能在两天内看到效果。

三个月后回看，这套结构真正的价值不在成功率，而在可解释性。现在任何一个失败任务，我都能在 90 秒内回答三个问题：卡在哪个阶段、还剩几次重规划机会、为什么没触发反思。

下一步我打算把反思从「事后判定」改成「事前预演」，在 Execute 前用小模型做一次轻量沙盘推演。成本大约再涨 6%，如果能换回 3 个百分点成功率就值得。
