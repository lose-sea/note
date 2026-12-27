# Redis 延迟队列实战：ZSet 轮询与 Stream 消费组取舍

> 上线第一周的晚高峰，订单超时关单任务突然慢了 14 分钟，还有 37 笔订单被重复释放了库存。
> 复盘日志才发现，我们把“定时触发”和“可靠消费”全塞进了一个单 Key 的 ZSet 里，并用两个应用线程同时拉取。
> 如果你也打算用 Redis 扛住延迟任务，先别急着抄一段 `ZRANGEBYSCORE` 示例，先把这套取舍逻辑跑通。

## 一、为什么订单超时总在深夜失控

做电商、券系统或回调重试时，延迟队列几乎是绕不开的底座。最常见的需求包括：订单 30 分钟未支付自动取消、会员续费前 2 小时提醒、第三方 webhook 失败后按指数退避重试。

我们团队最初图省事，用的是 MySQL 每 10 秒扫一次 `orders` 表。日单量不到 5 万时一切风平浪静，直到一次大促把待支付订单推到 32 万条，联合索引扫表直接把主库 CPU 打到 86%，连正常下单事务都开始抖动。

迁移到 Redis 看起来顺理成章：内存操作、亚毫秒延迟、运维成本远低于新搭一套 RocketMQ 集群。但我们很快踩了第一个大坑——误以为“能存带时间戳的任务”就等于“有可靠的延迟队列”。

### 1.1 业务对延迟队列的四条底线

把 Redis 用进核心交易链路之前，我习惯先和业务方敲定四条硬约束。没有这四条标准，后面讨论 ZSet 还是 Stream 很容易沦为纸上谈兵。

第一是**触发精度**，订单关单能接受 1 到 3 秒抖动，短信限流或风控解封则要求 500 毫秒内触达。第二是**至少一次投递**，工人进程崩溃或发版重启后，已到期的任务不能凭空消失。

第三是**并发安全**，多实例水平扩容时，同一条到期消息不能同时被两台机器当成“自己抢到的”去执行。第四是**可观测与可回放**，堆积了多少、卡在哪一分钟、死信怎么捞出来重试，半夜值班必须一眼看清。

### 1.2 常见延迟队列候选方案对比

在最终敲定 Redis 方案前，我们拉通对比了五种常见实现路径，数据基于团队过往在 1,000 至 5,000 TPS 业务上的实测经验：

| 方案 | 延迟精度 | 可靠性 | 单集群吞吐 | 新增组件 | 适用场景 |
| --- | --- | --- | --- | --- | --- |
| DB 扫表 | 5s～60s | 高 | < 500/s | 无 | 低频运营任务 |
| 纯 ZSet | 100ms～1s | 中 | 5k～15k/s | 无 | 轻量可重投任务 |
| ZSet+Stream | 100ms～500ms | 较高 | 8k～20k/s | 无 | 交易通知与重试 |
| RabbitMQ | 100ms～1s | 高 | 5k～12k/s | RabbitMQ | 复杂路由场景 |
| RocketMQ | 1s 级 | 极高 | 30k+/s | RocketMQ | 金融账务与削峰 |

可以看到，如果公司没有现成的 RocketMQ 5.x，且延迟任务峰值在每秒 1 万条以内，**复用 Redis 6.2/7.x 构建延迟队列**是性价比最高的方案。但具体用纯 ZSet 还是 ZSet 叠加 Stream，取决于你愿不愿意承担消费端崩盘后的补救成本。

## 二、ZSet轮询方案的核心实现

ZSet（有序集合）是 Redis 实现延迟触发的天然容器。成员 `member` 存任务 ID 或轻量 JSON，分值 `score` 存期望执行的 Unix 毫秒时间戳。

每次轮询只需要查询 `score <= now_ms` 的成员，就能在 `O(log N + M)` 复杂度内取出当前已到期的任务。听起来三行代码就能搞定，可一旦流量起来，数据结构设计上的偷懒会立刻变成故障。

### 2.1 千万不要把全量报文塞进成员

很多入门教程喜欢把整段业务 JSON 直接作为 ZSet 的 `member`。这样做有两个致命隐患：一是 JSON 字段顺序稍有变化就无法去重或取消任务；二是 100 万条 1KB 报文会吃掉超过 1GB 内存，且每次 `ZRANGEBYSCORE` 都在反复搬运大字符串。

更稳妥的做法是“索引与载荷分离”。ZSet 里只存精简的唯一任务 ID（例如 `ord:20261225:9918231`），完整消息体单独存进 Hash 或 String，键名带业务前缀并设置安全 TTL（例如过期时间 `delay + 7d`）。

下面这段 Python 代码展示了一个规范的延迟任务投递封装，包含分片计算、载荷写入与有序集合入队，写入过程用 `pipeline` 合并为一次网络往返：

```python
import json, time, zlib
from redis import Redis

def enqueue_delay(r: Redis, biz_id: str, payload: dict,
                  delay_sec: int, shards: int = 16) -> str:
    exec_ms = int(time.time() * 1000) + delay_sec * 1000
    shard = zlib.crc32(biz_id.encode()) % shards
    zkey = f"dq:zset:{shard}"
    pkey = f"dq:payload:{biz_id}"
    body = json.dumps({"biz_id": biz_id, "attempt": 0, **payload},
                      ensure_ascii=False)
    pipe = r.pipeline(transaction=False)
    pipe.set(pkey, body, ex=delay_sec + 86400 * 3)
    pipe.zadd(zkey, {biz_id: exec_ms})
    pipe.execute()
    return zkey
```

这段实现还有一个隐性好处：**取消延迟任务变得极简**。用户如果在 30 分钟内主动完成支付，只需执行 `ZREM dq:zset:<shard> <biz_id>` 并删除对应载荷即可，不需要遍历队列或维护额外的黑名单集合。

### 2.2 分片数与轮询参数的经验取舍

单 Key 的 ZSet 什么时候会成为瓶颈？在我们压测 Redis 7.2 单主节点时，成员数在 10 万以内一切平稳；一旦超过 40 万条，哪怕单次只拉 100 条，过期清理和 skiplist 层级跳跃加上 AOF 重写，也会让毛刺明显变长。

同时，如果你起了 8 个调度线程高频轮询，无任务时的空转 QPS 同样不容忽视。下面这张表是我们在生产压测后沉淀下来的参数基准：

| 参数项 | 推荐默认值 | 压测安全区间 | 调小了会怎样 | 调大了会怎样 |
| --- | --- | --- | --- | --- |
| 分片数 `shards` | 16 | 8～64 | 单 Key 过大，p99 抖动 | 空轮询次数成倍放大 |
| 活跃轮询间隔 | 100ms | 50ms～200ms | 无谓增加 Redis CPU | 触发延迟明显变差 |
| 空闲退避上限 | 500ms | 300ms～1s | 半夜低峰仍持续空扫 | 首条新任务多等半秒 |
| 单批拉取 `LIMIT` | 100 | 50～200 | 吞吐上不去，往返太多 | 单次阻塞 Redis 主线程 |
| 载荷 TTL 冗余 | 3 天 | 1 天～7 天 | 消费延迟时报文已过期 | 内存回收变慢 |

如果你的 Redis 是集群版（Cluster），请务必给分片 Key 加上合理的 HashTag 或者按槽位独立分发，并确保单次 Lua 脚本只操作**同一个分片**内的 Key，避免触发 `CROSSSLOT` 报错。

### 2.3 消息载荷字段的标准约定

不管是单 ZSet 还是后续对接 Stream，统一的消息信封结构都能极大降低排查难度。特别是 `trace_id` 和 `attempt`，出问题时顺着日志一查就能串起上游下单和下游关单的完整链路。

```json
{
  "msg_id": "ord_20261225_88201944",
  "biz_type": "order_timeout_close",
  "shard": 7,
  "execute_at_ms": 1798189200000,
  "attempt": 0,
  "max_attempt": 5,
  "trace_id": "4b9c1e2a7f8041d2",
  "payload": {"order_id": "9918231", "user_id": "55012"}
}
```

建议把单条 JSON 控制在 512 字节以内。真遇到大字段（如完整商品快照或对账明细），只传主键 ID，由消费者回查数据库或对象存储，这样 100 万条在途任务的总内存可以稳稳压在 180MB～300MB 之间。

## 三、Lua脚本保证原子抢占与防重

开头提到的“37 笔订单重复释放库存”，根因其实低级得让人脸红。当时开发同事在 Python 里先执行 `ZRANGEBYSCORE` 拿到 200 个订单号，再循环调用 `ZREM` 删除，两步之间隔了接近 3 毫秒的网络往返。

晚高峰 20:15，四个 Worker 同时扫到了同一个分片，其中两个几乎在同微秒拿到同一批订单。尽管 `ZREM` 只有先到的那个返回了 `1`，但那段旧代码根本没检查 `ZREM` 返回值，直接把列表丢进了线程池执行关单。

### 3.1 Lua原子完成查删投递

在 Redis 单线程模型下，一段短小、无阻塞的 Lua 脚本可以保证整个执行过程不被其他命令插队。更重要的是，Lua 不但能把“查 + 删”合并成原子操作，还能在同一个脚本里把到期任务顺手 `XADD` 推进 Stream，彻底消除进程在“刚删完 ZSet、还没发到消费者”之间崩溃导致的丢任务窗口。

```lua
-- KEYS[1]: dq:zset:{s}  KEYS[2]: dq:stream:{s}
-- ARGV[1]: now_ms  ARGV[2]: batch_size  ARGV[3]: max_len
local items = redis.call('ZRANGEBYSCORE', KEYS[1], '-inf',
                         ARGV[1], 'LIMIT', 0, tonumber(ARGV[2]))
local moved = 0
for _, id in ipairs(items) do
    local removed = redis.call('ZREM', KEYS[1], id)
    if removed == 1 then
        redis.call('XADD', KEYS[2], 'MAXLEN', '~',
                   tonumber(ARGV[3]), '*', 'msg_id', id)
        moved = moved + 1
    end
end
return moved
```

这段脚本只有 13 行，务必注意两点细节。第一，**一定要用 `LIMIT 0 batch_size` 限流**，哪怕积压了 10 万条到期任务，单次也只搬运 50～100 条，把 Redis 单次执行耗时压在 1 毫秒以内，绝不拖慢线上正常请求。

第二，`XADD` 带上 `MAXLEN ~ 200000` 近似裁剪，波浪号 `~` 表示按内部宏节点整块回收，比精确裁剪省 CPU 得多。当然前提是 Stream 的消费进度远快于 `max_len`，如果出现长时间消费者宕机导致堆积接近上限，务必触发 P0 告警而不是让裁剪把未消费数据吞掉。

### 3.2 为什么还要给失败任务做退避

任务一旦到期进入消费环节，下游依赖照样可能超时：数据库抖动、库存服务发版、第三方回调返回 502。如果消费者直接抛异常或者立刻丢回队头无限重试，瞬间就会把下游打成雪崩。

我们的经验是维护一套明确的指数退避梯队，第 1 次失败延迟 10 秒，第 2 次 30 秒，第 3 次 2 分钟，第 4 次 10 分钟，第 5 次 30 分钟，超过 5 次直接转入死信队列并推钉钉群告警。

```lua
-- KEYS[1]: dq:zset:{s}  KEYS[2]: dq:dlq  KEYS[3]: dq:attempt:{id}
-- ARGV[1]: id  ARGV[2]: now_ms  ARGV[3]: max_attempt  ARGV[4]: backoff_ms
local tries = redis.call('INCR', KEYS[3])
redis.call('EXPIRE', KEYS[3], 604800)
if tries >= tonumber(ARGV[3]) then
    redis.call('XADD', KEYS[2], 'MAXLEN', '~', 50000, '*',
               'msg_id', ARGV[1], 'tries', tries)
    return -1
end
redis.call('ZADD', KEYS[1], tonumber(ARGV[2]) + tonumber(ARGV[4]), ARGV[1])
return tries
```

把重试计数独立放在带 7 天 TTL 的 Key 里，也能防止任务反复失败导致 `attempt` 计数在异常切换时被重置。每次 Lua 脚本返回 `-1` 时，业务监控就把 `dlq_total` 指标加一，值班同学白天就能集中复盘这批顽固任务。

## 四、Stream消费组的可靠投递

搞定了“到期原子移交”，接下来轮到真正的重头戏：消费端如何确保**每条消息被处理且在崩溃后能自愈**。很多人误以为 Redis Stream 自带延迟能力，其实不是——它更像是精简版的 Kafka，强项在于持久化日志、多消费组隔离以及 `PEL`（Pending Entries List，已投递未确认列表）。

当你的消费者在 `XREADGROUP` 拿到一条消息、正准备调支付网关查单时，如果容器突然被 OOM Kill 或发版强杀，这条消息不会丢失，它会安静地躺在对应消费组的 PEL 里，等待其他存活节点接管。

### 4.1 正常拉取与死尸消息接管流程

在 Redis 6.2 及以上版本中，官方提供了 `XAUTOCLAIM` 命令，彻底取代了过去繁琐的 `XPENDING` 加 `XCLAIM` 组合调用。每个 Worker 线程除了拉取新消息 `>`，还每隔几秒扫一次空闲超过 `min_idle_ms`（比如 30 秒）的滞留消息。

下面这段 Python Worker 骨架展示了真实线上常用的双通道消费逻辑：

```python
def poll_once(r: Redis, stream: str, group: str, consumer: str):
    # 1. 先接管超过 30s 未 ACK 的遗留消息
    _, claimed, _ = r.xautoclaim(
        stream, group, consumer, min_idle_time=30000,
        start_id="0-0", count=20
    )
    for entry_id, fields in claimed:
        handle_and_ack(r, stream, group, entry_id, fields)

    # 2. 再阻塞读取新到期消息
    resp = r.xreadgroup(group, consumer, {stream: ">"},
                        count=50, block=500)
    for _, entries in (resp or []):
        for entry_id, fields in entries:
            handle_and_ack(r, stream, group, entry_id, fields)
```

这里有一个极其容易踩坑的细节：**`block=500` 不要设得太长**。如果设成 `block=0` 永久阻塞，当你想优雅停机发版时，线程可能死等在 socket 读取上，直到宿主机 `SIGKILL` 强杀；设为 500ms～1000ms，既不会产生高频空请求，又能让进程在 1 秒内响应停机信号。

### 4.2 业务幂等锁是最后一道防线

即便 ZSet 抢占和 Stream 接管都做到了原子化，分布式系统里依然不存在绝对的“恰好一次”。比如 Worker A 已经调通了关单接口并提交了数据库事务，但在准备执行 `XACK` 前网络闪断了 35 秒，Worker B 的 `XAUTOCLAIM` 就会把这条消息再投递一次。

所以我在代码评审时一直坚持一条铁律：**消费者必须天生幂等**。要么利用数据库状态机条件更新（如 `UPDATE orders SET status='CLOSED' WHERE id=? AND status='UNPAID'`），要么在执行副作用前抢占一层短期 Redis 去重标记。

```python
def process_with_guard(r: Redis, msg_id: str, biz_fn, metrics):
    done_key = f"dq:done:{msg_id}"
    if r.exists(done_key):
        metrics.inc("dup_skipped")
        return True
    if not r.set(f"dq:lock:{msg_id}", "1", nx=True, ex=60):
        return False  # 交由 PEL 下轮重试，避免并发重入
    try:
        biz_fn(msg_id)
        r.set(done_key, "1", ex=86400)
        return True
    finally:
        r.delete(f"dq:lock:{msg_id}")
```

注意上述 `done_key` 设为 24 小时只是辅助去重，真正决定资金与库存安全的一定是业务表自身的乐观锁或唯一约束。两层防线叠加，哪怕 Redis 发生罕见的主从切换回滚，订单状态也不会被打乱。

## 五、ZSet与Stream全维度对比

聊完了各自的原理与代码，我们来正面算一笔账：什么时候只用纯 ZSet 轮询就够了，什么时候值得上 ZSet 叠加 Stream 的组合架构？

很多团队为了“技术选型一步到位”，连一个 50 QPS 的邮件提醒任务也要架起 16 个分片加 16 个 Stream 消费组，结果代码多写三倍、监控告警配了一堆。反过来，也有团队硬拿纯 ZSet 扛核心对账重试，结果一次容器重启丢了 400 多条任务，排查了整整两天。

### 5.1 两种主流形态的硬核对比

下面这张表从七个工程维度对比了“纯 ZSet + Lua 弹出”与“ZSet + Lua + Stream 消费组”两种落地形态：

| 对比维度 | 纯 ZSet + Lua 弹出 | ZSet + Lua + Stream 消费组 |
| --- | --- | --- |
| 投递语义 | 至多一次（删后崩盘即丢） | 至少一次（PEL 未 ACK 可接管） |
| 延迟触发能力 | 原生支持毫秒级 `score` | 仍需 ZSet 承担定时，Stream 负责消费 |
| 消费端宕机恢复 | 需另维护 processing ZSet | 原生 `XAUTOCLAIM` 自动接管 |
| 多业务订阅扇出 | 不支持（一条消息仅弹一次） | 支持多 Consumer Group 独立进度 |
| 内存开销（10万条） | 约 18MB～30MB | 约 35MB～55MB（含索引与 PEL） |
| 排查堆积便捷度 | 需查 ZSet 分值与自定义日志 | 自带 `XINFO GROUPS` 与 `XPENDING` |
| 代码与运维复杂度 | 低（约 150 行可落地） | 中（需管理组初始化、裁剪与死信） |

如果你的任务属于**可丢失或有外部兜底扫表**的场景（例如“刷新热门榜单缓存”、“预热优惠券库存”），纯 ZSet 配合一个轻量 Lua 弹出脚本就足够清爽。如果任务**没有兜底对账表**、或者需要多个下游服务共同消费同一批到期事件，多写 200 行接入 Stream 绝对物有所值。

### 5.2 如何做零痛苦的渐进式演进

其实没必要一开始就二选一押死。只要你在业务层定义好统一的 `DelayProducer` 与 `DelayConsumer` 接口，前期完全可以只用一个带 `ack` 语义的接口包装 ZSet；等单日任务量超过 50 万或遇到强一致性要求时，再把底层投递通道平滑切到 Stream。

如果有一天 Redis 单主节点的内存或 CPU 逼近瓶颈（例如待触发任务稳定超过 500 万条、每秒写入超 2 万），那就说明业务体量已经跨过 Redis 延迟队列的舒适区，果断迁移到 RocketMQ 5.x 定时消息或专用的时间轮调度集群，别在错误的工具上死磕。

## 六、组合架构与分片扩容实践

把前面讨论的所有部件拼起来，一套抗住每秒 1 万级写入、能自愈且易排查的生产级 Redis 延迟队列，整体数据流转其实非常清晰。

```mermaid
flowchart LR
    P["业务生产者"] -->|"1. 写载荷 + ZADD"| Z["ZSet 分片 0..15"]
    D["Dispatcher 调度器"] -->|"2. Lua 原子搬运"| Z
    D -->|"3. XADD 到期消息"| S["Stream 分片 0..15"]
    S -->|"4. XREADGROUP / XAUTOCLAIM"| C["Consumer 消费组"]
    C -->|"5. 幂等执行 + XACK"| DB["业务库与下游"]
    C -->|"失败退避"| Z
    C -->|"超限落盘"| DLQ["DLQ 死信 Stream"]
```

这张架构图里有一个关键的角色拆分：**把 `Dispatcher`（搬运工）和 `Consumer`（干活的）拆开**。搬运工是无状态的轻量协程，只管按 100ms 节奏把到期 ID 从 ZSet 推进 Stream，耗时极稳；干活的消费者哪怕遇到慢 SQL 或第三方接口超时，也绝不会堵住后续到期任务的触发时钟。

### 6.1 分片布局与 Key 命名规范

一个清晰的分片命名规范，能让你在故障现场 10 秒内定位热点。下面是我推荐在 Redis 中落地的 Key 结构（以 16 分片为例）：

```text
dq:zset:{0..15}    # 定时索引 ZSet, member=msg_id, score=exec_ms
dq:stream:{0..15}  # 到期消费流 Stream, MAXLEN ~ 200000
dq:payload:<id>    # 任务载荷 JSON, TTL=delay+3d
dq:attempt:<id>    # 重试计数, TTL=7d
dq:done:<id>       # 幂等去重, TTL=24h
dq:dlq             # 全局死信 Stream, MAXLEN ~ 50000
```

注意大括号 `{0}` 这样的 HashTag 写法。当未来从单主哨兵迁移到 Redis Cluster 时，同一分片的 `dq:zset:{7}` 和 `dq:stream:{7}` 会被强制哈希到同一个 Slot，前面写的搬运 Lua 脚本一行都不用改就能直接运行。

### 6.2 生产配置参数与持久化基线

很多团队抱怨“Redis 延迟队列一重启就全丢”，查配置一看 `appendonly no` 没开持久化。下面这份 YAML 是我们部署专用延迟队列实例与 Worker 服务的参考基线：

```yaml
redis_instance:
  version: "7.2"
  maxmemory: "4gb"
  maxmemory_policy: "noeviction"   # 严禁 LRU 误删在途延迟任务
  appendonly: "yes"
  appendfsync: "everysec"          # 折中性能，最多丢 1 秒写入
  lazyfree_lazy_expire: "yes"      # 异步释放过期载荷，减少卡顿

worker_pool:
  shards: 16
  dispatcher_batch: 100
  poll_active_ms: 100
  poll_idle_max_ms: 500
  stream_maxlen: 200000
  claim_min_idle_ms: 30000
  max_attempt: 5
```

请特别盯紧 **`maxmemory_policy: noeviction`** 这一行。线上曾经有兄弟组把延迟队列和热点缓存混放在一个 `allkeys-lru` 的 Redis 里，大促缓存一打满，Redis 直接把还有 20 分钟到期的待支付订单任务悄悄淘汰掉了，这种无声丢数据比直接报错可怕十倍。

## 七、生产监控指标与压测基准

上线不配监控，等于闭着眼睛开夜车。延迟队列平时安静得很，一旦出事往往是悄无声息地停摆或堆积，等客服反馈“用户没收到取消通知”时，可能已经积压了十几万条。

### 7.1 压测环境与关键性能数据

我们在 4 核 8G 云主机、同可用区 Redis 7.2 单主节点（`appendfsync everysec`）下，对 16 分片 ZSet + Stream 方案做了连续 20 分钟混合压测（载荷约 360 字节）：

- **稳态写入与触发**：每秒写入 8,000 条（随机延迟 1s～30s），Dispatcher 4 线程、Consumer 16 并发，吞吐稳定跑满 7,980 条/秒，端到端触发 p50 为 135ms，p99 为 412ms。
- **Redis 节点开销**：在途任务维持 30 万条时，Redis 进程 CPU 占单核约 42%，内存峰值 176MB，单条 Lua 搬运脚本平均耗时 0.28ms，p99 为 1.1ms。
- **强杀自愈验证**：模拟 `kill -9` 干掉一半 Consumer 节点，`min_idle_time=30000` 配置下，遗留 PEL 消息在 32～38 秒内全部被存活节点 `XAUTOCLAIM` 接管并完成，最终零丢失、重复投递率 0.3%（均被业务幂等拦截）。

### 7.2 日常排查常用命令清单

半夜收到延迟告警时，先别急着重启服务，用下面几条 `redis-cli` 命令可以在 30 秒内摸清现场是“没人搬运”、“没人消费”还是“Redis 卡顿”：

```bash
# 1. 查看分片 0 到期积压数量
redis-cli ZCOUNT dq:zset:{0} -inf 1798189200000
# 2. 查看消费组 lag 与 pending
redis-cli XINFO GROUPS dq:stream:{0}
# 3. 抽样查看最老 5 条滞留消息
redis-cli XPENDING dq:stream:{0} cg-order - + 5
# 4. 排查慢 Lua 与大 Key
redis-cli SLOWLOG GET 10
```

如果 `ZCOUNT` 很高但 Stream 里的 `lag` 很低，说明挂掉的是 Dispatcher 搬运工；如果 `ZCOUNT` 接近 0 而 `pending` 持续飙升，说明问题出在 Consumer 阻塞或下游接口超时；如果死信队列 `dq:dlq` 突然暴涨，直接 `XRANGE dq:dlq - + COUNT 20` 就能拿到报错订单样本。

### 7.3 核心监控指标与告警阈值

把下面六个指标接进 Prometheus 和 Grafana，能覆盖 95% 以上的线上故障前兆：

| 监控指标 | 采集来源 | 警告阈值（Warning） | 严重阈值（Critical） |
| --- | --- | --- | --- |
| 到期未搬运积压 | 定时 `ZCOUNT(-inf, now)` | 连续 1m > 5,000 | 连续 1m > 30,000 |
| Stream `lag` 积压 | `XINFO GROUPS` | > 10,000 | > 50,000 |
| PEL 未确认滞留 | `XPENDING` | > 2,000 | > 10,000 |
| 最老消息延迟偏差 | `now - oldest_exec_ms` | > 5s | > 30s |
| 死信队列增量 | `dq:dlq` 新增速率 | > 10/min | > 100/min |
| Redis 内存水位 | `used_memory / maxmemory` | > 70% | > 85% |

## 八、六个高频坑与上线检查清单

这一套系统在线上平稳跑了将近一年，回头盘点我们和兄弟团队踩过的雷，其实来来回回就那么几个典型失误。

### 8.1 生产六个高频坑速查

| 序号 | 高频坑现象 | 根本原因 | 一句话根治方案 |
| --- | --- | --- | --- |
| 1 | 同一订单被两个实例重复处理 | `ZRANGEBYSCORE` 与 `ZREM` 分两步执行 | 合并进 Lua 脚本，校验 `ZREM == 1` |
| 2 | 大促晚高峰 Redis 毛刺飙升 | 全量任务堆单 Key，单次拉取过大 | 按 `crc32 % 16` 分片并加 `LIMIT 0 100` |
| 3 | 半夜无任务时 Redis CPU 偏高 | 多 Worker 死循环零延迟轮询 | 引入 100ms～500ms 自适应空闲退避 |
| 4 | Stream 内存持续暴涨不释放 | 异常分支漏掉 `XACK` 或未配 `MAXLEN` | `try/finally` 闭环 ACK 并加近似裁剪 |
| 5 | 在途延迟任务莫名消失 | 与缓存混部且开启 `allkeys-lru` | 独立实例并强制 `noeviction` + AOF |
| 6 | 网络闪断导致重复关单扣库存 | 误信队列能做到恰好一次 | 数据库状态机条件更新做最终幂等 |

### 8.2 灰度上线前检查清单

每次上线新的延迟任务业务或调整分片参数前，建议对照下面八项逐一勾核：

- [ ] **实例隔离**：独立 Redis 实例，`maxmemory_policy` 为 `noeviction`，开启 `appendonly yes`。
- [ ] **索引载荷分离**：ZSet 仅存短 `msg_id`，报文 TTL 大于 `max_delay + 72h`。
- [ ] **分片兼容**：Key 带 `{shard}` HashTag，Lua 脚本内 Key 同槽位。
- [ ] **原子限流**：查删投递走 Lua 脚本并带 `LIMIT 0 50~100`。
- [ ] **退避死信**：配齐指数退避与 `max_attempt`，超限落 `dq:dlq` 并告警。
- [ ] **接管停机**：`block` 设 500ms～1000ms，启动定时 `XAUTOCLAIM` 接管。
- [ ] **幂等演练**：手动重放同一 `msg_id` 两次，验证状态机与库存无误。
- [ ] **压测回滚**：完成 2 倍峰值压测，备好应急开关与死信重放脚本。

用好 Redis 延迟队列的秘诀，从来不是把所有黑科技堆进一个脚本，而是清楚地划定它的边界：**ZSet 管何时触发，Lua 管原子搬运，Stream 管不丢不漏，业务表管最终幂等**。把这四道防线各司其职地搭稳，哪怕深夜流量翻倍，你也能睡个安稳觉。
