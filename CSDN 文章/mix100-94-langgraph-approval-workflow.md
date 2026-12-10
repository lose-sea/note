# LangGraph 人工审批工作流实战：中断、恢复与超时

> 审批节点最难的从来不是让它停下，而是停下之后：状态存在哪，谁来恢复，恢复两次怎么办，永远没人理会又怎么办。

把审批做成一个前端弹窗，是 Demo 里最常见的写法。弹窗一关，流程继续，看上去很顺。

生产环境里没有"弹窗"这种东西。审批可能发生在三小时后，可能发生在手机上，也可能发生在审批人换了一台电脑之后。

LangGraph 的 `interrupt()` 提供了挂起能力，但它只解决了一半问题。

另一半是工程问题：检查点存什么、载荷怎么设计、超时怎么推进、重复点击怎么兜住、审计怎么留痕。

本文按一条真实的付款审批链路，把这五件事依次拆开。

---

## 一、什么操作必须人工审批

### 1.1 四类高风险动作

判断标准不是"金额大"，而是三个信号里任意一个成立：不可逆、影响落在系统之外、监管有明文要求。

不可逆最好理解。删表、删账号、退掉一张已经开票的订单，都没有撤销按钮，回滚只能靠备份，而备份往往落后好几个小时。

影响落在系统之外，指的是动作一旦发出就收不回来。发邮件、调外部支付网关、给客户推通知，都属于这一类。

监管要求则和业务逻辑无关。金融、医疗行业里"谁有权做决定"本身就是审计对象，系统必须留下人的痕迹。

| 类别 | 典型动作 | 判定信号 | 审批形式 |
| --- | --- | --- | --- |
| 资金移动 | 转账、退款、额度调整 | 出账且不可撤回 | 双人复核加限额 |
| 破坏性操作 | 删表、批量下线 | 没有软删除兜底 | 单人加冷静期 |
| 外部通信 | 群发邮件、对外公告 | 收件人在租户之外 | 单人加预览 |
| 合规动作 | 数据导出、授权授予 | 命中监管条款 | 双人加全程留痕 |

四类的共同点不是"危险"，而是**出错之后没法用代码修回来**。

能靠重跑修回来的动作，加审批只是拖慢流程；修不回来的动作，不加审批就是在赌。

### 1.2 审批不是确认框

`if input("确认吗") == "y"` 这种写法，把控制面塞进了业务代码里。

真正的审批至少有四个属性：持久化、可超时、可审计、可鉴权。

持久化意味着进程重启后待办还在；可超时意味着没人处理时流程能自己往前走；可审计意味着每一次决定都能回答"谁、在何时、基于什么"；可鉴权意味着不是谁拿到链接都能点。

缺任何一条，它都只是个确认框。

确认框解决的是"用户想确认一下"，审批解决的是"组织需要有人负责"。

---

## 二、中断与恢复的真实机制

### 2.1 中断点如何挂起

`interrupt(payload)` 只能在节点函数内部调用，这一点没有例外。

它的行为是：抛出内部信号，中止当前节点，把此刻的状态写进检查点，然后把这个 `payload` 交给调用方。

恢复时传入 `Command(resume=value)`，图从检查点继续，**同一个节点函数从头再执行一遍**。

这一次 `interrupt()` 不再挂起，而是直接返回 `value`。

最后这句是整个机制里最容易被忽略的地方。

它意味着 `interrupt()` 之前的所有代码会跑两次。如果前半段发了通知、扣了库存、写了日志，恢复时就会重复一次。

正确写法是把副作用推到 `interrupt()` 之后，或者让前半段保持纯函数性质。

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START
from langgraph.types import interrupt

class Transfer(TypedDict):
    amount: int
    payee: str
    decision: dict | None

def approve(state: Transfer):
    # 纯函数区：只组装载荷，不落库、不发通知
    payload = {
        "action": "transfer",
        "amount": state["amount"],
        "payee": state["payee"],
        "blast_radius": "外部资金转出，T+1 不可撤回",
        "expires_in": 1800,
    }
    verdict = interrupt(payload)   # 第一次挂起，第二次拿到人的决定
    return {"decision": verdict}

g = StateGraph(Transfer)
g.add_node("approve", approve)
g.add_edge(START, "approve")
graph = g.compile(checkpointer=saver)   # saver 必须是持久化实现
```

载荷里只放可序列化的字段。连接对象、游标、临时 token 一旦塞进去，会在挂起那一刻报错。

检查点要能完整序列化 state 与载荷，所以"挂起前清理上下文"是必须的动作，不是可选优化。

还有一个细节：同一个节点里可以有多个 `interrupt()`，它们靠调用顺序匹配恢复值。

这意味着节点内的 `interrupt()` 不能放在会变化的 if 分支里。第一次跑走了两条分支，第二次跑走了三条，后面的值就全错位了。

需要"按条件问不同问题"时，把它拆成多个节点、用条件边路由，而不是在一个节点里写分支。

### 2.2 检查点里存什么

挂起之后，用 `graph.get_state(config)` 读当前快照。

`snap.next` 是尚未执行的节点元组。审批场景里它通常只有一个元素，就是那个调用了 `interrupt()` 的节点。

这也是判断"这个线程是不是正卡在审批"最可靠的方式，比自己在业务表里维护一个 `status` 字段可靠得多。

```python
config = {"configurable": {"thread_id": "transfer-20261210-001"}}

snap = graph.get_state(config)
print(snap.next)   # ('approve',) 说明正卡在审批节点

result = graph.invoke(
    Command(resume={"by": "u_1024", "action": "approve", "token": "d_9f3c"}),
    config,
)
print(result["decision"])
```

| 检查点里有的 | 检查点里没有的 |
| --- | --- |
| 各 channel 的当前值 | 进程内存里的对象 |
| 待执行节点与下一跳 | 数据库连接、游标 |
| 已完成的写（pending writes） | 外部系统的真实副作用 |
| 中断载荷与中断序号 | 用户的登录态与 Cookie |

所以"恢复"不是"从断点继续执行机器指令"，而是"用检查点重建 state，再把这个节点重跑一遍"。

理解了这一句，后面所有的幂等问题都能顺着推出来。

---

## 三、审批载荷应该包含哪些内容

### 3.1 审批人需要的五件事

审批人不是开发者。他要在一分钟内回答一个问题：这个动作该不该放行。

支撑这个判断的信息只有五类：改了什么、影响面多大、谁提的、什么时候过期、不批会怎样。

"改了什么"必须给 diff，不能只给一句总结。总结是人写的，diff 是系统算的，后者不会撒谎。

"影响面多大"要写清爆炸半径：影响几个对象、能不能撤回、撤回要多久。

| 字段 | 作用 | 典型取值 |
| --- | --- | --- |
| `decision_id` | 幂等与审计主键 | `d_9f3c1a` |
| `diff` | 让人看清变化 | 金额 0 到 86400 |
| `blast_radius` | 影响面与可逆性 | 外部转账，T+1 不可撤回 |
| `requester` | 责任归属 | `u_1024` |
| `expires_at` | 时效与紧迫感 | 30 分钟后过期 |
| `payload_hash` | 绑定展示与执行 | `sha256:6b1e...` |

六行里最常被省掉的是 `payload_hash` 和 `expires_at`，而这两个恰好是事后最难补的。

```json
{
  "decision_id": "d_9f3c1a",
  "thread_id": "transfer-20261210-001",
  "action": "transfer",
  "requester": "u_1024",
  "summary": "向 XX 供应商支付 86,400 元，合同号 C-2026-118",
  "diff": {
    "amount": {"from": 0, "to": 86400},
    "payee": {"from": null, "to": "XX 供应商"}
  },
  "blast_radius": "外部资金转出，T+1 不可撤回",
  "expires_at": "2026-12-10T15:30:00+08:00",
  "payload_hash": "sha256:6b1e9c0d...",
  "quorum": {"mode": "all_of", "approvers": ["u_2048", "u_4096"]}
}
```

### 3.2 载荷如何自证

载荷必须带 `payload_hash`，并且执行时要重新校验同一个 hash。

否则存在一个经典漏洞：审批人看到的是 100 元，执行时读到的是 10000 元。

hash 覆盖的应该是"最终要执行的那份参数"，而不是展示文案或摘要。

展示文案可以为了可读性重排，参数不行。

---

## 四、审批状态机与非法迁移

### 4.1 五个状态与守卫

审批不是布尔值，它有五个状态：待审、通过、驳回、过期、升级。

缺了"升级"，超时就只能变成没人管的黑洞；缺了"过期"，线程会无限堆积。

状态迁移必须是单向的，而且每一次迁移都带守卫条件。

```mermaid
stateDiagram-v2
    [*] --> pending: interrupt()
    pending --> approved: 审批人通过
    pending --> rejected: 审批人驳回
    pending --> escalated: SLA 到期升级
    pending --> expired: 升级无人可派
    escalated --> approved: 上级通过
    escalated --> rejected: 上级驳回
    escalated --> expired: 二次超时
    approved --> [*]
    rejected --> [*]
    expired --> [*]
```

`approved` 不能再变 `rejected`。如果业务上确实需要撤回，那是一次新的动作，应该生成新的 `decision_id`。

用 `UPDATE` 直接改状态是最常见的破坏方式：绕过守卫、绕过审计、也绕过了图的检查点。

### 4.2 非法迁移要报错

守卫要写在数据库层，不能只写在服务层。

两个 worker 同时处理，服务层的 `if` 是拦不住的，只有 `WHERE state = 'pending'` 能拦住。

| 当前状态 | 允许的下一步 | 触发者 |
| --- | --- | --- |
| pending | approved / rejected | 审批人 |
| pending | escalated | 扫描器 |
| pending | expired | 扫描器 |
| escalated | approved / rejected | 上级 |
| approved | 无 | 只能新建 decision |

迁移失败要显式抛错，而不是静默 `UPDATE 0 rows`。

静默失败最坏的地方在于：UI 显示"已通过"，图还卡在 pending，两边永远不会再对上。

---

## 五、超时升级与自动驳回机制

### 5.1 SLA 计时怎么落地

不要用 `asyncio.sleep(1800)` 等审批。

进程会重启，Pod 会被驱逐，部署会滚动更新，sleep 会一起消失。

正确做法是把 `expires_at` 写进库，由一个周期扫描器推进状态。扫描器可以是 cron，可以是 Celery beat，也可以是一个每分钟跑一次的 Job。

```yaml
approval:
  sla:
    high:   {ttl: 900,   escalate_to: finance_director, on_expire: reject}
    medium: {ttl: 3600,  escalate_to: team_lead,        on_expire: reject}
    low:    {ttl: 86400, escalate_to: null,             on_expire: auto_approve}
  quorum:
    mode: all_of
    approvers: [u_1024, u_2048, u_4096]
    min_approvals: 2
  sweep:
    interval_seconds: 60
    batch_size: 200
```

`on_expire` 必须是配置项，不能写死在代码里。

有的动作超时该驳回（付款），有的动作超时该放行（低风险的内容审核），这两种策略必须能在不改代码的前提下切换。

### 5.2 升级与自动驳回

升级不是简单地换一个审批人，而是**换一组人、重置计时、同时保留原始 deadline**。

保留原始 deadline 是为了算"总共拖了多久"。这个数字会进季度复盘，也会进审计。

自动驳回必须带 reason。没有 reason 的 expired，事后无法向业务方解释，只会变成一次扯皮。

```python
def sweep_once(now):
    rows = db.query("""
        SELECT id, thread_id, escalate_to
        FROM approval_decision
        WHERE state = 'pending' AND expires_at <= %s
        ORDER BY expires_at
        LIMIT 200
        FOR UPDATE SKIP LOCKED
    """, (now,))
    for r in rows:
        nxt = "escalated" if r.escalate_to else "expired"
        db.execute(
            "UPDATE approval_decision SET state=%s, reason=%s WHERE id=%s",
            (nxt, "SLA_TIMEOUT", r.id),
        )
        resume(thread_id=r.thread_id, decision={"action": "expire", "reason": "SLA_TIMEOUT"})
```

扫描器本身必须幂等。同一行被两个 worker 扫到，也只能推进一次。

这靠 `FOR UPDATE SKIP LOCKED` 加状态守卫双保险，单靠任何一个都不够。

---

## 六、多审批人与法定人数规则

金额越大，越不该一个人说了算。

但"多人"有三种完全不同的语义，混用会出事。

| 模式 | 判定 | 适用场景 | 主要代价 |
| --- | --- | --- | --- |
| any_of | 任一人通过即通过 | 值班池、轮值 | 谁点谁负责，容易变成随手点 |
| all_of | 所有人通过才通过 | 双人复核、防作弊 | 一人休假即阻塞 |
| quorum | N 人中 M 人通过 | 委员会、大额审批 | 需要维护成员与席位 |

### 6.1 任一通过还是全部通过

`any_of` 追求响应速度，代价是责任分散。

`all_of` 追求制衡，代价是延迟和可用性——它把一个分布式系统的问题变成了人事问题。

`quorum` 是两者的折中，适合"必须凑够人"而不是"必须每一个人"的场合。

选错的典型症状：把 `all_of` 用在值班池上，结果一个人休假，全公司付款停摆一周。

### 6.2 法定人数的边界

法定人数要按**有效票**计算。撤销票、过期票、代理票都要有明文规则。

同一个人不能投两次，这靠唯一索引保证，不靠应用层判断。

申请人自己不能计入 quorum。否则 `all_of` 两人里塞一个自己，制衡就没了。

`min_approvals` 也不该等于成员总数，否则任何一人离职都会让流程永久阻塞。

```sql
SELECT
  count(*) FILTER (WHERE vote = 'approve') AS approvals,
  count(*) FILTER (WHERE vote = 'reject')  AS rejections
FROM approval_vote
WHERE decision_id = :decision_id
  AND revoked = false;
-- any_of: approvals >= 1
-- all_of: rejections = 0 AND approvals = :required
-- quorum: approvals >= :min_approvals
```

三种模式落在同一条 SQL 上，只是最后的比较条件不同。

把判定放在一处，比散落在三个 handler 里好维护得多。

---

## 七、重复审批如何做到幂等

### 7.1 幂等键从哪里来

双击是最常见的重复来源，其次是网络重试、邮件链接被点两次、Slack 按钮被点两次。

这些重复必须在同一层拦掉，这一层就是数据库唯一约束。

幂等键选 `(decision_id, approver_id)`，不要选 `(decision_id, action)`。

区别在于：同一个人改主意是合法的业务行为，重复提交不是。前者要允许，后者要拦。

需要"改主意"时用"撤销旧票 + 新增新票"两条记录，而不是原地覆盖。

覆盖会丢掉"他原来怎么想的"，而审计恰恰要的就是这个。

```sql
CREATE UNIQUE INDEX uq_vote_once
  ON approval_vote (decision_id, approver_id)
  WHERE revoked = false;

INSERT INTO approval_vote (decision_id, approver_id, vote, client_token, decided_at)
VALUES (:decision_id, :approver_id, :vote, :client_token, now())
ON CONFLICT DO NOTHING
RETURNING id;
```

`RETURNING id` 为空，就说明这次是重复提交，直接返回"已处理"即可。

### 7.2 双击与并发恢复

两个请求同时到达，唯一索引只放行一个，另一个走空返回。

真正危险的不是数据库，是图。

两个请求都通过了校验、都去调 `invoke(Command(resume=...))`，就会在同一线程上并发恢复。

检查点写入本身是原子的，但**两次恢复会产生两条分支**，图可能被推进两次。

所以线程级锁是必需的，不是可选的优化项。

锁的粒度是 `thread_id`，不是 `decision_id`。同一个线程上只能有一个恢复者。

---

## 八、跨进程恢复与线程归属

### 8.1 线程归属与租约

审批挂起之后，原进程可能早就没了。

恢复不依赖原进程，只依赖两样东西：`thread_id` 和检查点后端。

任何一台有数据库权限的 worker 都能恢复，这正是把状态外置的价值。

但"能恢复"和"该恢复"是两件事。线程锁就是租约：谁拿到锁，谁有写权。

```python
lock = redis_client.lock(f"approval:{thread_id}", timeout=30)
if not lock.acquire(blocking=False):
    raise AlreadyDeciding(thread_id)   # 别的 Pod 正在写

try:
    snap = graph.get_state(config)
    if "approve" not in snap.next:
        return "already_resumed"       # 幂等出口
    graph.invoke(Command(resume=decision), config)
finally:
    lock.release()
```

`snap.next` 的检查是第二道闸。锁可能因为超时被误释放，这一句能兜住。

两道闸都过不去的时候，宁可返回"已处理"，也不要重放。

### 8.2 版本漂移的风险

检查点里存的是旧版图的状态。

如果发版时改了节点名、删了 state 字段，恢复会失败，或者更糟——静默错位。

处理方式是给图打 `graph_version`，和检查点里记录的版本比对。

不匹配就走迁移脚本或转人工，不要硬恢复。

超过一天的长挂起审批几乎一定会撞上版本漂移，因为发版节奏永远比审批快。

---

## 九、通知渠道与签名动作链接

### 9.1 三通道如何取舍

审批通知不是群发消息，它要能把人带到"能动手"的位置。

| 通道 | 到达率 | 交互能力 | 适合场景 |
| --- | --- | --- | --- |
| 邮件 | 高，但延迟大 | 只有链接 | 正式留痕、跨组织 |
| Slack | 中，打扰大 | 原生按钮 | 内部高频、值班 |
| Webhook | 取决于对接方 | 取决于对方 | 接入客户自有系统 |

三者不冲突，常见组合是"Slack 提醒 + 邮件留痕 + Webhook 同步"。

但同一个动作只能有一个权威入口，否则会出现"在邮件里批了，Slack 还显示待办"。

### 9.2 签名链接怎么签

链接里带 `decision_id`、`approver_id`、`exp`、`nonce` 四项。

签名用 `HMAC-SHA256(secret, f"{decision_id}:{approver_id}:{exp}:{nonce}")`，服务端重算比对。

签名要覆盖"谁、对什么、做什么、到什么时候"，少任何一项都能被改。

`nonce` 一次性，用过即失效，用来防重放。

不要把签名 token 放进 path，它会被网关日志和浏览器历史各存一份。放 query 同样会进日志，折中是短 TTL 加一次性。

校验失败时，统一返回"链接已失效"，不要区分"签名错"和"已过期"。

区分得越细，攻击者拿到的信息越多。

---

## 十、审计记录与不可否认性

### 10.1 审计表的结构

审计表只追加，不更新，不删除。

任何 `UPDATE approval_audit` 的代码都应该在 Code Review 阶段被拦下来。

```sql
CREATE TABLE approval_audit (
  seq          bigserial PRIMARY KEY,
  decision_id  uuid        NOT NULL,
  thread_id    text        NOT NULL,
  actor        text        NOT NULL,
  on_behalf_of text,
  action       text        NOT NULL,
  payload_hash text        NOT NULL,
  prev_hash    text        NOT NULL,
  this_hash    text        NOT NULL,
  created_at   timestamptz NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_decision ON approval_audit (decision_id, seq);
```

`prev_hash` 与 `this_hash` 构成哈希链。篡改任何一行，后面的链就断了。

校验时按 `seq` 顺序重算，第一个不匹配的位置就是被改过的地方。

审计不能只写应用日志。日志会被轮转、会被采集系统采样、会在半年后过期，而审计要的是三年后还能拿出来。

日志是给排障用的，审计是给举证用的。两者可以复用管道，但不能共用保留策略。

### 10.2 不可否认的三要素

身份、时间、完整性，缺一不可。

身份要落到具体的人，不能只记 `admin` 这种共享账号。

时间要用数据库时间，不能用客户端时间——客户端时钟可以随便改。

完整性靠 `payload_hash` 加哈希链，保证"你批的就是它执行的"。

再加一条：`on_behalf_of` 字段，用来记录代理人。

现实中大量审批是"我替领导点的"，没有这个字段，事后追责会追错人。

---

## 十一、六个坑与上线检查清单

第一个坑：把副作用写在 `interrupt()` 之前。

恢复时整个节点重跑，通知发两遍、库存扣两次，而且日志看起来完全正常。

第二个坑：生产环境用 `MemorySaver`。

Pod 一重启，所有待办凭空消失，图永远停在 pending，还没有任何报错。

第三个坑：`thread_id` 复用或随机生成。

复用会让两个审批串号，随机生成会让"恢复"找不到线程，等于把审批做成一次性。

第四个坑：条件式调用 `interrupt()`。

节点内 `interrupt()` 的调用顺序必须稳定，靠 if 分支改变顺序，恢复值就会错配到另一个中断上。

第五个坑：绕过图直接改审批表。

表里显示"已通过"，图还卡在 pending，两边都以为对方会推进。

第六个坑：没有过期与升级。

线程无限堆积，检查点表一个月涨到几十 GB，最后连查询都变慢。

| 检查项 | 通过标准 |
| --- | --- |
| 检查点后端 | 生产用 Postgres 或 Sqlite 持久化，不用内存 |
| 副作用位置 | 全部在 `interrupt()` 之后，或已做幂等 |
| 线程锁 | 恢复路径上有 `thread_id` 级分布式锁 |
| 幂等约束 | `(decision_id, approver_id)` 唯一索引存在 |
| 超时推进 | 有扫描器，`expires_at` 有索引 |
| 审计链 | 只追加，`prev_hash` 连续，可校验 |

清单之外还有一条经验：**审批的默认值应该是"不推进"**。

系统出故障、队列积压、扫描器挂掉时，正确的结果是"还在等人批"，而不是"自动放行"。

自动放行只能作为显式配置的例外，永远不该是兜底行为。
