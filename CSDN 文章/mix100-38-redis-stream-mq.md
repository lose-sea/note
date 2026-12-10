# Redis Stream 消息队列实战：消费组、ACK 确认与可靠投递

> 把 Stream 当“高级 List”用，跑通 Demo 就以为有了消息队列，结果一上生产就翻车：消费者重启后消息消失，同一笔订单被扣两次款，某个 worker 卡死后消息悬在半空再也无人问津。Stream 真正值钱的不是“能存消息”，而是消费组、PEL 待处理列表与 ACK 确认这三位一体。它交付的是明确的“至少一次投递”语义，以及把失败从静默丢失变成可观测、可重放的能力。本文不讲科普，按生产落地顺序把写入、消费、确认、重试、死信、排障整条链路拆开讲透。

## 一、为何用 Stream

做选型先别急着和 Kafka 比，更该问：现在的 List 或 Pub/Sub 到底哪里不够用？多数“消息丢了”“消息重复了”的事故，根因不是 Redis 不可靠，而是用了不具备投递语义的原语去做需要投递保证的事。把三种做法放在同一把尺子下量一量，Stream 补的到底是哪块就清楚了。

| 能力 | List（LPUSH/BRPOP） | Pub/Sub | Stream + 消费组 |
|---|---|---|---|
| 持久化 | 弹出即删 | 离线即丢 | 追加日志持久留存 |
| 多消费者 | 只能竞争 | 全量广播 | 组内竞争、组间广播 |
| 投递确认 | 无 | 无 | XACK 显式确认 |
| 崩溃恢复 | 弹出未处理即丢 | 无感知 | PEL 保留未确认消息 |
| 历史回溯 | 不支持 | 不支持 | 按 ID 任意重读 |

List 的致命点是“读即删”。BRPOP 把元素移除的那一刻，消息命运就全押在消费者进程上：进程在写库前被 OOM killer 干掉，消息就人间蒸发。你可以用 BRPOPLPUSH 做“处理中”备份，但清理、超时、重试都得自己维护，写着写着就手搓了一个残缺的 Stream。

Pub/Sub 更直接：它是“发后即忘”的实时广播，没有订阅者在线时消息直接丢弃，甚至不告诉你有没有人收到。它适合缓存失效、在线通知这类“错过就错过”的场景，绝不适合承载订单、支付、库存这类业务事件。

Stream 的定位恰好卡在中间：一份**可持久化的追加日志**，并为消费补齐三个能力。其一，消息有唯一 ID 且读取不删除，消费后仍可回溯；其二，消费组让多个消费者协调消费，组内每条消息只投给一个消费者，组间互不干扰；其三，ACK 把“我读到了”和“我处理完了”拆成两个动作，只有显式确认才算完成，否则留在 PEL 里等待重试。三者合起来，才撑得起“至少一次投递”——消息可能重复，但不会在处理失败时悄悄消失。

这里必须先立心智模型：Stream **不承诺恰好一次**，它承诺至少一次。网络中断、消费者崩溃、ACK 前进程退出，都会让同一条消息再次投递。业务侧必须接受“重复是常态”，把幂等当作默认设计而非事后补丁。

什么时候选 Stream？经验上，吞吐在每天百万级以内、消息体小于几 KB、允许至少一次语义、团队不想单独运维 Kafka 集群时，它性价比最高。它跟着 Redis 部署，没有额外组件和 Zookeeper，运维心智负担几乎为零。反过来，要跨机房容灾、TB 级堆积、严格分区顺序和完整流处理生态，就该老实上 Kafka，别把 Stream 当银弹。

## 二、Stream 结构剖析

会用 API 只能算入门，出问题要能定位，就必须知道 Stream 内部长什么样。很多人以为它就是链表，其实是几个结构的精巧组合：radix tree 按 ID 快速定位，listpack 紧凑存储消息，消费组和 PEL 挂在旁边跟踪状态。理解这层，你才明白 XADD 为何快、MAXLEN 裁剪为何有成本、ID 单调递增为何重要。

消息 ID 格式是 `<毫秒时间戳>-<序列号>`，例如 `1712345678901-0`。时间戳取自生产者，序列号区分同一毫秒的多条消息。ID 严格递增是有序性的根基：消费者按 ID 从小到大读，永远不会读到“过去”的消息。生产环境用 `XADD key * field value`，星号让 Redis 自动生成；自己指定 ID 要极其小心，一旦写入远大于当前时间的 ID，后续自动 ID 都会被它顶住。

存储上，消息放进 listpack——为小数据优化的紧凑连续内存结构，比链表省内存且遍历快。但 listpack 是线性结构，不便随机定位，于是 Redis 套了一层 radix tree（基数树），以 ID 毫秒部分为键映射到对应 listpack 节点。按 ID 范围查询（XRANGE、XREADGROUP）因此走树形索引，而不是从头扫到尾。简单说：radix tree 管“在哪”，listpack 管“是什么”。

```text
  mystream (streamObj)
    +-- radix tree: ID 毫秒部分 -> listpack 节点
    |     1712345678901 -> [1712345678901-0 ...]
    |     1712345678902 -> [1712345678902-0 ...]
    +-- last_assigned_id / length
    +-- group "order-workers"
           +-- last-delivered-id: 1712345678902-0
           +-- consumers: c1, c2, c3
           +-- PEL: 1712345678901-0 -> c1, 投递3次, idle 25s
```

消息会一直堆吗？默认不删，除非主动裁剪。`MAXLEN` 限制最大长度，`MINID` 保留指定 ID 之后的消息，例如 `XADD mystream MAXLEN ~ 10000 * field value`。波浪号 `~` 表示近似裁剪，Redis 按节点批量删除，性能更高，实际长度可能略超；精确裁剪用 `=`，代价是频繁触发节点切分，高吞吐时慎用。

裁剪有个反直觉的坑：若某条消息已进入 PEL 却未 ACK，而流被 MAXLEN 裁掉，PEL 里就留下“指向不存在消息”的记录。XREADGROUP 读它返回 nil，XPENDING 仍看得见，得专门清理。要么给足 MAXLEN 余量，要么在消费逻辑里把“读不到正文的 pending 消息”当异常单独 XACK 掉，别让它变成幽灵记录。

再说时钟回拨。若生产者时间往回调，生成的 ID 可能小于 last_assigned_id，Redis 会自动把序列号加一保证递增。但手动指定一个很小的 ID，`XADD` 会直接报 `ERR The ID specified in XADD is equal or smaller than the target stream top item`。记住：**永远让 Redis 生成 ID**，这条规则能避开一大类诡异问题。

## 三、消费组机制

消费组是 Stream 从“存储结构”变成“消息队列”的分水岭。没有它只能用 XREAD 自己记录读到哪；有了它，Redis 替你维护每个组的游标、每个消费者状态，以及最关键的“已投递但未确认”清单。先把概念讲透，看代码才不会照抄。

每组有三样核心状态。其一，`last-delivered-id`：组内已投递的最大 ID，新消息只从它之后读。注意它不是“已确认 ID”而是“已投递 ID”，这是理解重复投递的钥匙。其二，消费者列表：每个消费者有名字、最后活跃时间和自己名下的 pending 消息。其三，PEL（Pending Entries List）：一张全局表，记录每条已投递未 XACK 消息的 ID、归属消费者、投递次数和空闲时长。

用 `XREADGROUP GROUP g c COUNT 10 STREAMS key >` 读取时发生四件事：找到 last-delivered-id 之后的新消息；把游标推进到最后一条 ID；把这批消息写入 PEL 并标记为归属 c；返回给客户端。推进游标和写入 PEL 是同一个原子操作，不会出现“消息投出去了但 PEL 没记录”的中间态。

而 `"0"` 是另一条路径：`XREADGROUP ... STREAMS key 0` 表示“只读属于我（消费者 c）的、PEL 里未确认的消息”，不推进游标。这技巧极其重要——消费者重启后第一件事应该是用 `0` 把自己名下 pending 捞回来，而不是直接用 `>` 读新消息。很多“重启后消息消失”的假象，就是跳过了这一步。

组内竞争、组间广播是默认行为。同组多消费者抢同一批消息，每条只被组内一个消费者拿到，适合水平扩容；不同组各自维护独立游标和 PEL，同一条消息被每组都读一遍，适合“同一事件触发多个下游动作”，比如订单创建同时通知库存组和积分组。

### 2.1 核心命令对照

| 命令 | 作用 | 推进游标 |
|---|---|---|
| `XREADGROUP ... >` | 读本组从未投递的新消息 | 是 |
| `XREADGROUP ... 0` | 重捞本消费者 pending | 否 |
| `XACK` | 确认并从 PEL 移除 | 否 |
| `XPENDING` | 查看 PEL 概览或明细 | 否 |
| `XCLAIM` | 转移 pending 消息归属 | 否 |

### 2.2 建组与消费

下面用 redis-py 演示建流、建组、消费新消息与重捞 pending，注意 `groupname`、`consumername` 和 `ID` 参数的写法，这是与命令行最容易对不上的地方。

```python
import redis, json
r = redis.Redis(decode_responses=True)
STREAM, GROUP = "order:created", "order-workers"

def publish(oid, amount):
    body = json.dumps({"order_id": oid, "amount": amount})
    return r.xadd(STREAM, {"payload": body}, maxlen=100000, approximate=True)

try:
    r.xgroup_create(STREAM, GROUP, id="0", mkstream=True)
except redis.ResponseError as e:
    if "BUSYGROUP" not in str(e):
        raise

def consume(name):
    # '0' 重捞本消费者 pending，不推进游标
    for _, msgs in r.xreadgroup(GROUP, name, {STREAM: "0"}, count=10):
        for mid, f in msgs:
            handle(mid, f)
    # '>' 读新消息并推进 last-delivered-id
    for _, msgs in r.xreadgroup(GROUP, name, {STREAM: ">"}, count=10, block=2000):
        for mid, f in msgs:
            handle(mid, f)

def handle(mid, f):
    print("processing", mid, json.loads(f["payload"]))
    r.xack(STREAM, GROUP, mid)
```

高频陷阱：`BLOCK` 与 `>` 一起用时，阻塞读取返回后要重新进入循环；若永远不主动读 `0`，消费失败的消息就不会被同组其他消费者看到——它们属于原消费者的 PEL。更稳的做法是启动时先跑一次 `0` 清空自己的 pending，再进入 `>` 常驻循环，同时另起巡检任务用 XCLAIM 接管“消费者已死”的消息。

关于 `NOACK`：这是性能开关，加上后 XREADGROUP 读出的消息**不会**进 PEL，也不需要 XACK，省一次往返。但代价是彻底放弃崩溃恢复——消息读出即视为投递完成，消费者挂掉就是真丢。建议很明确：只有指标打点、日志采集这类丢了无所谓的场景才用；任何涉及钱、库存、状态流转的消息，老实走 ACK。省下的那点延迟，远不够赔一次数据事故。

## 四、ACK 语义

“至少一次投递”不是口号，由 XACK、XPENDING、XCLAIM 三个命令共同兑现。理解它们各解决什么问题，你就能自己推导出绝大多数可靠性方案，而不是死记配置。

XACK 是确认：`XACK mystream group id1 id2`，告诉 Redis“这些消息处理完了”，它从 PEL 移除对应记录。注意 XACK 只删 PEL 记录，**不删流中消息本体**，本体靠 MAXLEN/MINID 或 XDEL 清理。这个分离设计很重要：同一条消息可被多个消费组确认，各组 PEL 独立。

XACK 的时机决定语义。若在业务处理**之前** ACK，消费者一确认就崩溃，消息再也不会投递，退化成“最多一次”并丢数据；若在业务处理**之后** ACK，处理成功但 ACK 前崩溃，消息会被重投，成为“至少一次”并可能重复。Stream 默认且推荐后者——宁可重复不可丢失，重复由幂等兜底。绝不是“读完就 ACK”，那是把可靠性交给运气。

XPENDING 是体系的“仪表盘”。不带参数给概览：`XPENDING mystream group` 返回 pending 总数、最小/最大 ID 及各消费者数量；带范围给明细：`XPENDING mystream group - + 10`，每条含消息 ID、归属消费者、空闲毫秒数和投递次数。投递次数尤其关键：它告诉你这条消息被重投过几次，是判断“真失败”还是“暂时抖动”的依据。

消费者真挂了，pending 谁接？XCLAIM。它“改变 pending 消息的归属”：把空闲超阈值的消息从原消费者名下转到当前消费者名下，投递次数加一，重新处理。典型用法是巡检 worker 周期扫描 PEL 里 idle 超 60 秒且投递次数小于 5 的消息，认领后重走业务逻辑。

### 3.1 巡检与接管

下面的例子把 ACK、pending 巡检和 XCLAIM 接管串成完整链路，是生产上最常用的骨架。

```python
import time

def inspect():
    print("summary:", r.xpending(STREAM, GROUP))
    return r.xpending_range(STREAM, GROUP, min="-", max="+",
                            count=20, idle=60000)

def claim(name, min_idle=60000, max_retry=5):
    stuck = r.xpending_range(STREAM, GROUP, min="-", max="+",
                             count=100, idle=min_idle)
    ids = [d["message_id"] for d in stuck if d["times_delivered"] < max_retry]
    if not ids:
        return
    for mid, f in r.xclaim(STREAM, GROUP, name, min_idle_time=min_idle,
                           message_ids=ids, force=True):
        handle(mid, f)   # 成功则 XACK，超限则转 DLQ 后 XACK

def janitor(name):
    while True:
        inspect()
        claim(name)
        time.sleep(30)
```

易忽略的点：XCLAIM 只改变归属和投递次数，**不会自动 ACK，也不会自动重试业务**，重试逻辑还得写在 `handle` 里。很多人以为“用了 XCLAIM 就高可用”，结果认领出的消息没人处理，或在 PEL 里绕圈直到次数爆表。每次认领必须有明确归宿：成功则 ACK，超限则转死信队列后 ACK，绝不让消息在 PEL 里无限漂浮。

另外，XCLAIM 的 `min_idle_time` 与 XPENDING 的 `idle` 是两道闸：前者认领时只挑空闲超时的，后者查询时只看空闲超时的。配合起来能避免误抢正在正常处理的消息——阈值太小，两个 worker 可能来回抢同一条，投递次数暴涨反而制造抖动。经验值是设成“业务 P99 处理耗时的 3 倍”。

### 3.2 重复的代价

至少一次意味着必须接受重复，这不是缺陷而是契约。重复来自三个时刻：业务成功但 ACK 前进程退出；消费者处理超时被 XCLAIM 认领，而原进程其实还在慢慢跑；网络分区导致 ACK 丢失，Redis 仍保留 PEL 记录。每一种都无法靠“更小心地写代码”消除，只能靠幂等抹平。承认这点后架构反而简单：不再追求“绝不重复”，而是确保“重复无害”。

## 五、可靠性实践

ACK 和 XCLAIM 解决“消息别丢”，生产还要求“失败可控、重复无害”。这一节讲三块硬功夫：退避重试、死信队列（DLQ）和幂等消费。它们不是可选项，而是把“至少一次”从理论变成可用的必要手段。

先说重试。遇到接口超时、数据库短暂不可用这类瞬时故障，立刻重试只会加重故障，正确做法是带退避：`delay = base * 2^retry`，再加随机抖动（jitter）避免惊群。但 Stream 里有个特殊之处：**不要在同一条消息上原地 sleep 重试**，那会阻塞整个消费循环、降低吞吐，还让消息看起来“一直被同一个消费者占用”，干扰 XCLAIM 判断。更稳的做法是 ACK 掉这条消息，再重新 XADD 到带延迟标记的重试流，由单独的延迟消费者按时间扫描；或直接重投回主流，让消息带着递增的 retry 计数重新排队。

重试计数必须写在消息体里，不能只依赖 PEL 的 delivery count。因为后者在“消费者主动重投”和“崩溃被接管”两种场景下混在一起，语义不纯。建议在 payload 放 `retry` 字段，每次重投加一，超阈值就转 DLQ。

再说死信队列。消息重试 N 次仍失败（数据本身非法、下游接口永久下线），继续重试只是浪费资源，这时送进 DLQ：`XADD order:dlq * payload ... error ... original_id ...`，然后 ACK 原消息。DLQ 不是垃圾堆，而是**待人工介入的隔离区**：要有告警、查询界面和重放工具。一条消息进了 DLQ，必须能回答三件事：为什么失败、谁来处理、修好后怎么重新注入主流。没有配套，DLQ 就只是“把问题藏起来”的遮羞布。

最后是幂等，这是“至少一次”能上线的前提。重复投递下，消费者对同一条消息处理多次和处理一次效果必须相同。常用手段有三：其一，用消息 ID 做去重键，建 `processed_message(message_id PRIMARY KEY)` 表，处理前先插入，唯一键冲突即已处理，直接 ACK；其二，用业务幂等键，比如订单号加操作类型，靠条件更新或数据库唯一索引；其三，把业务操作本身设计成幂等，例如用“设置状态为已支付”而不是“余额加 100”，前者重复执行无副作用，后者重复就出事。

重试是“ACK + 重投”，DLQ 是“先存后 ACK”，幂等检查在业务动作之前——这条顺序不能乱，下一节给出可直接改造的完整骨架。

这里提醒一个幂等实现的坑：用 `SETNX processed:{message_id}` 去重时，过期时间必须**大于消息可能被重投的最大窗口**。若设成 1 小时，而消息因消费者宕机 3 天后才被 XCLAIM 认领，去重键早过期，就会重复处理。稳妥做法是用业务库事务表永久记录，或让去重键永不过期并定期归档。另外，`already_done` 必须在业务动作**之前**原子执行，否则两个并发消费者同时通过检查，还是会双写。

监控也要跟上，至少盯三个指标：PEL 总量（持续上涨说明有消息处理不完）、最长 idle（超阈值说明有消费者卡死）、DLQ 入队速率（突增说明下游出问题）。把 XPENDING 概览做成定时采集，异常直接告警，比等用户投诉强得多。

## 六、Kafka Rabbit 对比

最常被问：“既然有 Kafka/RabbitMQ，为什么还用 Stream？”答案不是“Stream 更好”，而是“很多场景根本不需要 Kafka 的复杂度”。把三者差异摊开看，边界就清楚了。

Kafka 是分布式日志系统，主打高吞吐、分区并行、多副本容灾和完整流处理生态。它的消费者组和 Stream 概念相似，也用 offset 记录进度。但 Kafka 要独立部署 broker 集群、依赖 Zookeeper（新版本逐步移除），运维成本高。它靠磁盘顺序写、页缓存和网络传输，吞吐能到每秒十万甚至百万。Stream 跑在 Redis 里，吞吐在每秒几万到十几万（取决于消息体和硬件），但部署零负担。已有 Redis 且消息量没到 Kafka 门槛时，用 Stream 能省下一整套集群。

RabbitMQ 是传统 AMQP 代理，强项在灵活路由（exchange/routing key）、复杂确认模式（publisher confirm、consumer ack）和成熟管理界面。但同样要独立部署，且内部模型与 Stream 的“持久日志 + 消费组游标”不是一回事：RabbitMQ 消息被消费后即从队列移除，不保留历史；Stream 的消息一直留在流里直到裁剪。需要“回头重读某段历史”时，Stream 的 XRANGE 天然支持，RabbitMQ 做不到。

### 5.1 什么时候够用

Stream 够用的信号很清晰：系统规模中小、消息不需要跨机房复制、允许至少一次语义、团队已重度使用 Redis、希望快速上线。比如订单创建后的异步通知、缓存刷新任务、用户行为埋点、延迟重试队列，都很适合。

### 5.2 什么时候不够用

需要消息保留数天供多个独立系统重放、按 key 严格分区保证局部顺序、每秒几十万吞吐，或需要 Kafka Connect、Flink 生态集成，那 Kafka 更合适。需要精细路由规则、优先级队列、延迟消息插件、完善 Web 后台，RabbitMQ 更顺手。还有硬指标：**数据不能丢且不能接受“至少一次”带来的重复**时，Kafka 的事务消息和幂等生产者提供更完整的答案，Stream 得自己补齐幂等层。一句话：Stream 不是 Kafka 的替代品，而是“已有 Redis、想要一个够用的消息队列”时的最优解。把它用在合适边界内会非常省心，硬扛超大规模迟早要付迁移代价。

## 七、完整代码骨架

前面分散讲了各命令，这里给一份能直接改造上线的骨架：生产、消费、幂等、重试、死信串在一起，只保留可靠性主干，业务细节用占位函数代替。

```python
import redis, json, time, random
r = redis.Redis(decode_responses=True)
STREAM, GROUP, DLQ = "order:created", "order-workers", "order:dlq"

def handle(mid, fields, biz):
    p = json.loads(fields["payload"])
    if not r.set(f"done:{mid}", 1, nx=True, ex=7*86400):  # 幂等
        r.xack(STREAM, GROUP, mid); return
    try:
        biz(p)
        r.xack(STREAM, GROUP, mid)
    except Exception as e:
        retry = int(p.get("retry", 0)) + 1
        if retry > 5:  # 死信：先存后 ACK
            r.xadd(DLQ, {"body": json.dumps({"origin": mid,
                    "payload": p, "error": str(e)})})
        else:  # 退避后重投
            p["retry"] = retry
            time.sleep(min(0.5 * 2**retry, 30) + random.random() * 0.3)
            r.xadd(STREAM, {"payload": json.dumps(p)})
        r.xack(STREAM, GROUP, mid)  # 原消息必有归宿

def consume(name, biz):
    while True:
        for _, msgs in r.xreadgroup(GROUP, name, {STREAM: ">"},
                                    count=10, block=2000):
            for mid, f in msgs:
                handle(mid, f, biz)
```

骨架的价值在于“语义闭环”：每条消息要么成功 ACK，要么重投后 ACK，要么进 DLQ 后 ACK，永远不会有“读出去就没人管”的状态。可按业务增加批量处理、流水线并行或延迟队列，但别破坏这个闭环——可靠性就藏在这个朴素循环里。

## 八、踩坑与清单

最后把生产上最常见的六个坑集中列出，并配上线前检查清单。这些坑大多不是 API 用错，而是语义理解偏差，值得反复对照。

**坑一：把 `>` 和 `0` 用反。** `>` 读新消息并推进游标，`0` 重捞自己的 pending。重启后不先跑 `0`，pending 就永远沉在 PEL 里。记住：启动先 `0` 后 `>`。

**坑二：读完就 ACK。** 业务处理前 ACK 等于承认“最多一次”，消费者崩溃就丢消息。必须业务成功后再 ACK，重复交给幂等兜底。

**坑三：忽略 PEL 膨胀。** 只盯队列长度不看 XPENDING，消息会在 PEL 里悄悄堆积。要有巡检定期 XCLAIM，超限消息转 DLQ，并给 PEL 总量设告警。

**坑四：XCLAIM 阈值太小。** idle 设成几秒，会把正常处理中的消息误抢，投递次数暴涨、反复重投。阈值应大于业务 P99 耗时的 3 倍。

**坑五：NOACK 用在关键消息上。** NOACK 省一次往返的代价是放弃崩溃恢复。资金、库存、状态流转类消息一律显式 ACK，别为微小性能提升赌数据完整性。

**坑六：MAXLEN 裁掉 pending 消息。** 流被裁后 PEL 可能留下幽灵记录，XPENDING 看得见却读不到正文。要么留足长度余量，要么在消费逻辑里识别并清理。

上线前逐条核对这份清单，能挡掉大部分事故：

- 消费者启动是否先 `0` 重捞 pending，再 `>` 读新消息？
- XACK 是否放在业务成功之后，每条消息都有归宿（成功/重投/DLQ）？
- 消费逻辑是否幂等？去重键过期窗口是否覆盖最大重投周期？
- 是否部署 XCLAIM 巡检，idle 阈值是否按 P99 耗时设定？
- DLQ 是否有告警、查询和重放工具，而不是只写不读？
- XPENDING 总量、最长 idle、DLQ 速率是否接入监控告警？
- MAXLEN/MINID 是否留足余量，避免裁掉未确认消息？
- 关键消息是否禁用 NOACK，全部走显式确认？

Redis Stream 的魅力，在于用一套轻量机制把“持久化、消费组、确认重试”三件事做齐了。它不追求 Kafka 那种极致吞吐和生态，却把中小规模业务最需要的可靠性交到你手上。真正决定系统是否可靠的，从来不是选了哪个中间件，而是你有没有把“重复是常态、失败要可见、消息有归宿”三条原则贯彻到每一行代码里。把消费组、ACK 和 PEL 吃透，再配上幂等和 DLQ，你就能用 Redis 撑起一条经得起故障考验的消息链路。
