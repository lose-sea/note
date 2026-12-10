# Agent 人工接管与权限交接实战

> 凌晨两点十七分，一个退款 Agent 停在审批节点上：金额 7680 元，超出它被授权的 5000 元上限。
> 它没有报错，只是安静地在队列里排队等人。到早上九点，37 个订单已经积压了 9 个小时。
> 那次事故让我明白：接管不是「人能兜底」这么一句话，它是一套必须设计的协议。

复盘时我们才发现，问题不在 Agent 的判断力，而在「交接」这件事根本没有被建模。

Agent 只知道「我不能做」，却不知道「该找谁、多久算超时、找不到了怎么办、做完怎么收尾」。

这篇文章把我后来落地的那套接管协议拆开讲：确认节点怎么判定、上下文怎么打包、权限怎么临时给又怎么收回、状态怎么保持一致、超时怎么升级、审计怎么做。

## 一、为什么接管必须有边界

### 1.1 接管不是人肉兜底的别名

很多团队的第一版方案只有一句话：Agent 拿不准就转人工。听起来安全，实际是把不确定性整包推给了人。

我们第一版就是这样。上线两周，值班同学每天要处理 210 多条「转人工」，其中七成是 Agent 只是懒得多推理一步。

人一旦沦为兜底管道，接管就从安全机制变成了吞吐瓶颈，而且没人愿意承认这一点。

后来我把它定义成一份协议，必须同时满足四个条件才算成立。

| 条件 | 要解决的问题 | 缺失后的典型症状 |
| --- | --- | --- |
| 触发条件可枚举 | 什么时候该停 | 什么都转人工，队列爆炸 |
| 上下文可复现 | 人接手后看得懂 | 人工重新查一遍，耗时翻倍 |
| 权限有租期 | 人拿到多大权、拿多久 | 权限常驻，事后没人回收 |
| 结束可对账 | 交接真的完成了 | Agent 与人工各写一次，数据脏 |

四条里最容易漏的是最后一条。前三条规定了「怎么开始」，没规定「怎么结束」。

### 1.2 三类不可逆动作

我按可逆性把工具调用分成三档，只有第三档强制人工确认。这个分类是整个策略的地基。

第一档是可重试的读操作：查订单、拉日志、读配置。错了重跑一次就行，不需要任何人介入。

第二档是带幂等键的写操作：打标、写草稿、发内部通知。写错了能改回来，只需要事后抽查。

第三档是不可逆或高代价动作：退款、删除数据、调用外部计费、给用户发短信。这一档必须停下来。

判据不是「风险高不高」这种主观词，而是「能不能用一条 SQL 撤销」。撤不掉的，就进第三档。

落地时我们花了两周把 63 个工具逐个过了一遍：47 个进第三档，9 个进第二档，7 个进第一档。

这个比例一开始吓到我了，将近四分之三的工具都要人工确认，流程根本跑不动。后来发现真正问题在工具粒度：很多工具把「查询 + 写入」缝在了一个接口里，拆开后第三档只剩 26 个。

### 1.3 交接的四个状态

接管不是二值状态。我们最终只保留四个状态，多一个都不加，因为状态机每多一个节点，就多一组没人测过的转移路径。

```mermaid
stateDiagram-v2
    [*] --> Running
    Running --> PendingHuman: 命中确认策略
    Running --> Done: 证据充分
    PendingHuman --> Escalated: 超时未接单
    PendingHuman --> HandedOver: 人工接单
    Escalated --> HandedOver: 二线接单
    HandedOver --> Resumed: 人工放行
    HandedOver --> Aborted: 人工终止
    Resumed --> Running
    Aborted --> [*]
    Done --> [*]
```

关键约束是：`HandedOver` 只能由 `PendingHuman` 或 `Escalated` 进入，绝不允许 `Running` 直接跳到人工接管。

这条约束挡住了一类隐蔽事故：Agent 一边执行一边被人抢走控制权，两边同时写同一个订单。

状态机上线三个月，`Running` 直跳人工的请求被拒绝了 214 次，全部来自旧版 SDK 的客户端。

如果没有这条显式约束，这 214 次大概率会变成 214 条脏数据，而且不会有人发现。

## 二、必须人工确认的关键节点

### 2.1 金额与频率阈值

阈值不要拍脑袋定，要按「一次误操作的期望损失」倒推。我们最初的 5000 元是财务同事随口给的，后来算了一遍才改成 2000。

算法很朴素：单次误判概率 0.8%，退款平均金额 1400 元，一年 12 万次调用，期望损失约 13.4 万元。

加上人工确认的成本（每次 40 秒、折合 0.6 元），只有把阈值压到 2000 元，两边才勉强打平。

```yaml
handoff:
  confirm_when:
    amount_cny_gte: 2000
    irreversible: true
    confidence_lt: 0.82
    same_user_ops_1h_gte: 3
  timeout:
    claim_seconds: 600
    resume_seconds: 1800
    escalate_after_seconds: 300
  grant:
    default_ttl_s: 900
    max_ttl_s: 3600
    require_mfa: true
  on_timeout: escalate_then_abort
```

注意我加了 `same_user_ops_1h_gte`。单笔金额都不大但一小时内反复操作，这是刷单特征，单看金额永远抓不到。

阈值落地后我们做了两周灰度：确认率从 41% 降到 18%，漏放（本该确认却自动放行）只有 1 例，是一笔 1980 元的退款。

1 例漏放的代价是 1980 元现金损失，而当时 41% 的确认率每周消耗约 36 小时人力，折合成本 1.4 万元。这笔账在任何口径下都划算。

我的建议是先把阈值定低，灰度两周，用真实分布反推。凭经验定的阈值，九成会偏高。

### 2.2 外部副作用动作

凡是把消息发给 Agent 控制范围之外的系统，一律进第三档。发短信、发邮件、调支付网关、写对方 OpenAPI，都属于这类。

这类动作的共同点是**没有事务**。你可以回滚自己的库，但回滚不了一条已经发出去的短信。

我在网关层加了一道拦截：所有出站请求必须带 `idempotency_key` 和 `handoff_guard` 两个头，缺一个直接 400。

这道拦截上线后，出现了 11 次 400，全部是新增工具忘了带 guard。如果没有它，这 11 个工具会绕过整个确认策略。

### 2.3 置信度与证据冲突

置信度阈值最容易被滥用。团队里总有人想把阈值调到 0.95，结果转人工率飙到 60%，再被业务方否掉。

我的做法是不用模型自报的置信度做唯一判据，而是看**证据是否互相矛盾**。

比如 Agent 查到「用户近 30 天退款 2 次」但摘要里写「首次申请」，这就是硬冲突，无论置信度多高都必须停。

冲突检测只查三类：时间字段与事件流是否一致、金额字段与明细之和是否相等、用户身份与操作人是否匹配。

三类都过，才允许用置信度做最后一层过滤；任一类冲突，直接进 `PendingHuman`。

冲突检测的代码只有 90 行，但把「不该转人工却转了」的比例从 63% 压到 21%。

它比调阈值有效的多，因为它不是降低灵敏度，而是把判据换成了可验证的事实。

## 三、接管时如何打包上下文

### 3.1 打包的最小字段集

人工接单后最怕的一句话是「这个任务在干嘛」。如果人还要自己翻日志，接管成本会翻三倍。

我们的实测数据：不带上下文包时，人工平均处理 6 分 12 秒；带上结构化包后降到 1 分 48 秒。

差别不在信息量，而在信息组织方式。人需要的是「结论 + 依据 + 下一步候选」，不是 5000 行原始日志。

```python
def build_handoff(task, evidence, policy):
    return {
        "task_id": task.id,
        "trace_id": task.trace_id,
        "blocked_at": task.blocked_node,        # 卡在哪个节点
        "reasons": [r.code for r in task.blocks],
        "summary": evidence.short(400),         # 给人看的四句话
        "artifacts": [a.uri for a in evidence.items],
        "candidates": task.next_options(3),     # 建议动作，不是命令
        "state_version": task.version,
        "deadline": task.deadline_iso(),
    }
```

`candidates` 这一项价值最高。它把「你想让我干什么」变成了「你选一个」，人工决策时间再降 40%。

不过 `candidates` 最多给 3 个。给 5 个以上，人会开始纠结，平均处理时长反而回升到 3 分 05 秒。

另外每个候选必须带一句影响说明，比如「批准 → 立即发起退款 7680 元」，不能只给动作名。

### 3.2 原始证据链保留

摘要必须能下钻。我的规则是：摘要里每一句结论，都要能点回一条原始证据的 URI。

不能下钻的摘要比没有摘要更危险，因为它会让人产生「我已经确认过了」的错觉。

```json
{
  "task_id": "rf-20261210-8842",
  "state_version": 17,
  "blocked_at": "order.refund.approve",
  "reasons": ["amount_gt_2000", "evidence_conflict"],
  "context": {
    "order_id": "O-7734581",
    "amount_cny": 7680,
    "user_tier": "v4",
    "refund_30d": 2,
    "first_claim_flag": true
  },
  "evidence": ["oss://trace/8842/step-12.json"],
  "grant": {"scope": "refund.approve", "ttl_s": 900}
}
```

注意 `context.refund_30d` 是 2，而 `first_claim_flag` 是 true。这两个字段一放，冲突一眼就能看出来。

把冲突显式并排放进包里，比在摘要里写「疑似冲突」有效得多。

### 3.3 打包体积与脱敏

包体积我卡在 8 KB 以内。超过 8 KB，前端渲染就慢，人又回去翻日志了。

脱敏只做必要字段：手机号留后四位、身份证不留、地址只留到城市。但**金额和次数绝不脱敏**，那是判断依据。

还有一个坑：不要脱敏 `trace_id` 与 `task_id`。它们是审计链路的主键，脱了就查不到源头。

体积超标时不要删字段，要换表示方式。我们最常用的一招是把长文本字段换成摘要哈希加 URI。

比如把 12 KB 的模型输入压缩成 `sha256:9f2c...` 加一条 OSS 链接，包体积立刻降到 2 KB 以内，需要时还能下钻。

## 四、权限的临时提升与回收

### 4.1 临时授权的三段式

接管时最危险的动作是「给人一个更大的账号」。正确做法是发放一个绑定任务的临时授权，三段式：申请、批准、生效。

授权对象不是角色，是 `task_id + scope` 的组合。人离开这个任务，权限自动失效。

```bash
# 接单：把任务取到自己名下，TTL 30 分钟
agentctl handoff claim rf-20261210-8842 --as uid:1042 --ttl 1800

# 提升临时权限，绑定任务而非角色
agentctl grant issue --task rf-20261210-8842 \
  --scope refund.approve --ttl 900 --reason amount_gt_2000

# 放行并释放权限
agentctl resume rf-20261210-8842 --decision approve --release-scope
```

实测数据：改成任务绑定授权后，长期有效的高危权限从 34 个降到 3 个。

剩下的 3 个都是运维应急账号，单独走季度复审。

### 4.2 回收失败的兜底

人手一忙就会忘记点「释放」。所以回收绝不能依赖人的自觉，必须有两层兜底。

第一层是 TTL。授权写进 Redis 时带过期时间，到点自动失效，不依赖任何回调。

第二层是任务终态触发。任务进入 `Resumed` 或 `Aborted`，系统无条件清掉该任务的全部 scope。

```lua
-- 授权 TTL 到期自动回收，避免"忘记 revoke"
local key = KEYS[1]           -- grant:<task_id>:<scope>
local ttl = tonumber(ARGV[1])
if redis.call('EXISTS', key) == 1 then
  return 0                    -- 已存在，拒绝重复发放
end
redis.call('HSET', key, 'state', 'active')
redis.call('EXPIRE', key, ttl)
return 1
```

这个脚本返回 0 的分支很重要。它挡住了「人反复点授权」导致的 TTL 被不断续期。

我见过一次事故：授权接口每点一次就 `EXPIRE` 一次，一个人点了 40 分钟，权限续了 40 分钟。

### 4.3 提升不等于继承

最后一条原则：临时权限不能被继承给子任务。人工放行后，Agent 继续跑时用的是它自己的原始权限。

如果允许继承，人为了做完一件事提了权限，Agent 后面所有步骤都会带上这个权限，等于给 Agent 开了永久后门。

我们的实现是在 `resume` 时强制重置 token，把 `grants` 字段清空后再签发新 token。

## 五、交接完成后的状态一致性

### 5.1 幂等键的设计

人工接管期间，Agent 可能还在重试；人工放行后，Agent 又可能重复消费同一条消息。两次写就产生两条退款。

幂等键的组成我给了一个固定公式：`task_id + step_seq + decision_hash`。

三个部分都要有。只用 `task_id` 会把同一任务的多次合法操作折叠成一次；只用 `decision_hash` 则无法区分不同任务。

```python
def resume(task_id, step_seq, decision, idem_key):
    with tx() as cur:
        row = cur.lock("SELECT state_version, status FROM task WHERE id=%s", task_id)
        if row is None or row.status in ("done", "aborted"):
            return {"ok": True, "replayed": True}
        if cache.get(idem_key):
            return {"ok": True, "replayed": True}
        apply_decision(cur, task_id, step_seq, decision, row.state_version)
        cur.execute("UPDATE task SET state_version=state_version+1 WHERE id=%s", (task_id,))
        cache.set(idem_key, 1, ttl=86400)
    return {"ok": True, "replayed": False}
```

这段代码上线后，重复退款从每周 2.3 起降到 0 起。成本是每次 `resume` 多一次 Redis 读，约 1.2 毫秒。

### 5.2 乐观锁与版本号

`state_version` 是我最看重的一个字段。所有写操作都必须带上读到的版本号，不匹配就拒绝。

它解决的是「人和 Agent 同时改」这个经典问题，而且比分布式锁便宜得多。

写法很简单：`UPDATE task SET state = ?, state_version = state_version + 1 WHERE id = ? AND state_version = ? AND state IN ('pending_human','handed_over')`。

影响行数为 0 就说明有人抢先改了。这时不要重试写，而是重新拉一次上下文再让人确认。

必须强调「不要重试写」，因为它违反直觉。大多数工程师看到更新失败的第一反应是重试，而重试在这里恰好等于覆盖别人的结论。

我们最早的版本就是自动重试 3 次，结果人工明明点了拒绝，Agent 重试两次又把状态写回了通过。这类 bug 在日志里看不出来，只能靠对账发现。

版本号还必须随上下文包一起发给人工：包里写 `state_version: 17`，人提交时回传 17，服务端才知道这中间有没有人插队。

### 5.3 双写对账兜底

即使有幂等和版本号，我还是加了一层对账。原因很简单：副作用发生在系统外，本地事务保证不了它。

对账任务每 10 分钟跑一次，比对三类数据：Agent 侧的动作流水、人工侧的操作记录、外部系统的实际结果。

三者不一致就生成一条 `drift` 记录，进当天的人工复核队列。实测每月能抓到 3～5 条，都是网络超时导致的状态漂移。

## 六、超时判定与升级策略设计

### 6.1 分层超时预算

超时不能用一个大数字统一配。我按节点重要性分了四层，每层独立计时。

| 层级 | 场景 | 认领超时 | 处理超时 | 超时动作 |
| --- | --- | --- | --- | --- |
| L1 | 低额退款确认 | 600s | 1800s | 转二线 |
| L2 | 高额退款审批 | 300s | 900s | 转二线并电话 |
| L3 | 数据删除确认 | 180s | 600s | 直接中止 |
| L4 | 外部计费调用 | 120s | 300s | 中止并告警 |

L4 只有 120 秒是有意的。这类动作等久了也没意义，过期数据反而会做出错的决定。

一个原则：超时时间要和数据的有效期挂钩，而不是和人的工作节奏挂钩。

### 6.2 升级路径与值班

升级不是「发个告警等人来」。我们做了三级：任务队列提醒、值班群 @、电话。

触发条件要写死在配置里，不要让人判断。判断就意味着延迟，延迟就意味着积压。

```text
seq  event    actor          at                    note
12   blocked  agent:planner  2026-12-10T02:14:07Z  amount_gt_2000
13   claimed  human:1042     2026-12-10T02:19:41Z  ttl=1800s
14   granted  human:1042     2026-12-10T02:20:03Z  scope=refund.approve
15   resumed  human:1042     2026-12-10T02:26:12Z  decision=approve
16   revoked  system         2026-12-10T02:26:12Z  auto_release
```

第 13 行到第 14 行隔了 22 秒，人只花了 22 秒就把权限提上去了。这个数字应该被监控。

如果它变成 5 分钟，说明授权流程变复杂了，那是流程退化的最早信号。

### 6.3 静默失败识别

最危险的不是超时告警，是根本没人收到告警。我们那次 9 小时积压就是静默的。

现在监控四个指标：`pending_human` 队列长度、最长等待时长、认领率、平均处理时长。

只要队列长度连续 3 个采样点上升，或最长等待超过 20 分钟，就发 P2 告警。

阈值为什么是 20 分钟？因为我们承诺的 SLA 是 15 分钟响应，留 5 分钟缓冲。

## 七、审计链路与可追责证据

### 7.1 事件流水不可变

审计表只允许 `INSERT`，不允许 `UPDATE` 和 `DELETE`。这一点要在数据库权限层强制，不能只靠代码约定。

```sql
CREATE TABLE handoff_event (
  id           BIGSERIAL PRIMARY KEY,
  task_id      TEXT NOT NULL,
  seq          INT  NOT NULL,
  event        TEXT NOT NULL,   -- blocked/claimed/granted/resumed/revoked
  actor        TEXT NOT NULL,   -- agent:planner 或 human:1042
  reason_code  TEXT,
  payload_hash TEXT NOT NULL,
  created_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (task_id, seq)
);
```

`UNIQUE (task_id, seq)` 是一个低成本的一致性保证。它挡住了并发写入造成的序号重复。

`payload_hash` 用来证明「当时看到的内容没被改过」。出事时，它的价值远超任何口头说明。

### 7.2 谁批准了什么

审计最容易做成「有日志但查不出结论」。关键是把批准行为本身也当成一条事件。

我在 `granted` 事件里存三个字段：批准人、批准范围、批准依据。第三个字段最重要。

没有依据的批准，事后无法判断是滥用还是合理。有了依据，就能反过来审核策略阈值定得对不对。

### 7.3 复盘查询范例

出事时第一个问题永远是：这批订单是 Agent 做的还是人做的。一条 SQL 就该能回答。

```sql
SELECT h.task_id,
       h.actor,
       min(h.created_at) FILTER (WHERE h.event = 'blocked')  AS blocked_at,
       min(h.created_at) FILTER (WHERE h.event = 'resumed')  AS resumed_at,
       max(h.reason_code)                                    AS reason
  FROM handoff_event h
 WHERE h.created_at >= '2026-12-10'
 GROUP BY h.task_id, h.actor
HAVING min(h.created_at) FILTER (WHERE h.event = 'resumed') IS NULL
 ORDER BY blocked_at
 LIMIT 100;
```

`resumed_at IS NULL` 就是「卡住没做完」的任务。这条查询我们做成了看板，每天早上八点推给值班。

## 八、六个坑与上线检查清单

### 8.1 六个高频坑复盘

| 坑 | 现象 | 根因 | 修法 |
| --- | --- | --- | --- |
| 静默积压 | 队列 37 条无人知 | 只告警错误，不告警等待 | 监控队列长度与最长等待 |
| 权限常驻 | 34 个高危权限长期有效 | 授权绑角色不绑任务 | 绑 `task_id`，双层兜底回收 |
| 重复执行 | 一周 2.3 起重复退款 | 幂等键只用 `task_id` | 加 `step_seq` 与决策哈希 |
| 覆盖写 | 人工结论被 Agent 冲掉 | 写操作不带版本号 | 乐观锁 + 影响行数校验 |
| 包太大 | 人工又去翻原始日志 | 摘要没做结构化裁剪 | 卡 8 KB，结论必可下钻 |
| 无法追责 | 有日志查不出谁批的 | 批准依据没入库 | `granted` 事件存三段 |

六个坑里有四个不是技术难题，是「一开始没想到要设计」。这也是接管协议最容易被低估的原因。

### 8.2 上线前检查清单

- 确认节点已按可逆性分档，第三档全部强制人工确认
- 策略阈值写成配置，且每个阈值有推导依据（不是拍的）
- 上下文包 ≤ 8 KB，`candidates` 与 `evidence` 字段非空
- 授权绑定 `task_id + scope`，TTL ≤ 900s，且有两层回收兜底
- `resume` 幂等键包含 `task_id`、`step_seq`、决策哈希
- 所有状态写操作带 `state_version`，影响行数为 0 时禁止重试写
- `handoff_event` 表只开放 `INSERT`，`(task_id, seq)` 唯一
- 队列长度、最长等待、认领率、处理时长四个指标已接入告警
- 升级路径三级可达，且触发条件写死在配置里
- 已演练一次「超时未接单」，确认任务会正确升级而非静默

最后一条最容易被跳过，但它恰恰是那次 9 小时事故唯一能提前发现的方式。

接管协议的价值不在于让 Agent 更聪明，而在于让它的停摆是可观测、可恢复、可追责的。
