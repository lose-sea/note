# Redis 键空间通知实战：过期回调丢消息根因与可靠替代

> 凌晨三点，值班群突然炸出一连串退款投诉。几百笔本应 15 分钟自动取消的订单，在用户早已关掉页面后依然锁着库存，直到早上运营对账才发现系统一夜之间漏掉了上百个 Redis 过期回调事件。
>
> 当初为了省事，我们直接订阅了 `__keyevent@0__:expired` 做超时关单。上线前功能自测一切正常，一遇大促高峰和主从切换就彻底失灵。这篇文章复盘我亲历的排查过程，把丢消息的五个根因、性能风险以及能真正扛住生产流量的可靠替代方案一次讲透。

## 一、一次订单超时未关单的排查现场

### 1.1 凌晨三点的异常告警

去年双十一预售夜，我们一套面向社区团购的抢购服务刚放量两小时，监控面板上就出现了一个诡异现象：可用库存曲线持续走低，但支付成功数远低于预期。

起初我们怀疑是防超卖 Lua 脚本有漏洞，或者下游支付网关回调延迟。排查数据库后发现，问题出在另一端：整整 412 笔处于「待支付」状态的订单，创建时间早已超过 15 分钟阈值，却没有一笔触发自动关单。

有意思的是，这些订单对应的 Redis 键 `order:ttl:<id>` 在库里已经查不到了。也就是说，Redis 确实把键删掉了，但监听过期事件的关单消费者压根没收到通知。

### 1.2 现场日志与指标对账

我先拉取了消费服务当晚的日志，按分钟统计收到的过期事件数，再和数据库里实际超时的订单数做比对。结果触目惊心：平时低峰期漏单率不到 0.2%，而在 22:10 到 22:40 的流量尖峰期间，漏单率直接飙升到了 14.8%。

更要命的是，在 22:18 左右发生过一次短暂的容器滚动重启，消费端 Pod 断开重连用了约 11 秒。就在这 11 秒内到期的 83 笔订单，事后无论怎么查消费日志，都没有留下任何痕迹。

```json
{
  "window": "2025-11-10 22:10~22:40",
  "expired_orders_in_db": 2784,
  "received_keyevent_count": 2372,
  "missed_count": 412,
  "miss_rate": "14.8%",
  "pod_restart_gap_sec": 11,
  "gap_missed_orders": 83,
  "max_callback_delay_sec": 427
}
```

除了漏单，延迟也远超业务预期。有几十笔订单在创建后第 22 分钟才收到回调，而我们设置的 TTL 明明是 900 秒。从那一晚起，团队决定彻底拆掉用键空间通知驱动核心状态机的写法。

## 二、键空间通知机制与配置参数详解

### 2.1 两类频道与事件格式

Redis 的键空间通知（Keyspace Notifications）本质上是复用了 Pub/Sub 发布订阅机制。每当某个键发生修改、删除或过期等动作时，服务端会向特定频道推送一条消息。

它提供两种订阅视角：Keyspace 频道关注「某个键发生了什么事」，消息体是事件名；Keyevent 频道关注「某类事件发生在哪些键上」，消息体是键名。绝大多数业务做超时回调时，监听的都是 `__keyevent@<db>__:expired`。

需要特别留意的是，这个功能在 Redis 默认配置中是完全关闭的，因为开启后会带来额外的 CPU 与内存开销。配置参数是 `notify-keyspace-events`，它由一串单字母标志拼接而成，下表整理了生产中常见标志的实际含义。

| 配置标志 | 含义说明 | 对应事件或频道 | 生产建议 |
| --- | --- | --- | --- |
| `K` | 开启 Keyspace 事件 | `__keyspace@<db>__:<key>` | 仅调试单键时使用 |
| `E` | 开启 Keyevent 事件 | `__keyevent@<db>__:<event>` | 过期监听通常只开此项 |
| `x` | 键过期事件 | `expired` | 配合 `E` 组成 `Ex` |
| `g` | 通用命令事件 | `DEL`、`EXPIRE`、`RENAME` | 慎开，消息量极易失控 |
| `$` | 字符串命令事件 | `SET`、`INCR` 等写操作 | 严禁在核心库全开 |
| `A` | 所有写事件简写 | 等价于 `g$lshztxe` | 生产环境禁止直接配置 |

### 2.2 最小化开启参数策略

如果因为历史原因暂时还不能下线键空间通知，至少要把范围收紧到 `Ex`。千万不要图省事写成 `KEA` 或 `Eg$`，否则每一次普通的缓存写入都会在内部组装并投递一条 Pub/Sub 消息，在高 QPS 实例上白白吃掉 10%～20% 的单核 CPU。

排查线上是否误开了过宽事件，可以直接用 `redis-cli` 查看运行期配置，并临时用 `psubscribe` 观察频道消息频率。下面这组命令适合在维护窗口或从库低峰期快速验证。

```bash
# 查看当前运行期配置（空字符串表示关闭）
redis-cli -h 10.0.1.12 -p 6379 CONFIG GET notify-keyspace-events

# 仅开启 db0 过期事件的最小配置
redis-cli -h 10.0.1.12 -p 6379 CONFIG SET notify-keyspace-events Ex

# 抓包观察 10 秒内的过期事件速率
timeout 10 redis-cli -h 10.0.1.12 -p 6379 \
  --csv PSUBSCRIBE '__keyevent@0__:expired' | head -n 20
```

在云托管 Redis 环境下，部分厂商会禁用 `CONFIG SET`，必须到控制台的参数模板里修改并重启或热加载生效。修改后记得同时确认 `redis.conf` 已持久化该参数，否则实例重启后会悄悄回退为关闭状态。

## 三、过期回调丢失消息的五大根因

### 3.1 懒惰删除引发的延迟

很多人误以为 Redis 键一到过期时间，服务端就会精准地推送 `expired` 事件。其实完全不是这样，Redis 官方文档明确指出，过期通知只在键被真正删除的瞬间发出，而不是在过期时间到达的瞬间。

Redis 删除过期键采用两种策略配合：惰性删除和定期删除。惰性删除是在客户端下次访问这个键时才判断并删掉它；定期删除则是每隔 100ms 从设置了 TTL 的键集合里随机抽取 20 个键检查，若过期占比超过 25% 就继续抽查。

这意味着，如果一个订单键在到期后没有任何读请求碰它，且实例里带 TTL 的键多达几百万个，定期抽样可能过好几分钟才扫到它。我们现场遇到的 427 秒超大延迟，根源就在这里。

### 3.2 发布订阅无持久化特性

比延迟更致命的是消息本身压根没有落地。Redis 的 Pub/Sub 是典型的「发后即忘（Fire and Forget）」模型，服务端既不把事件写入磁盘，也不为离线消费者保留队列积压。

只要在事件发出的那一毫秒，消费者没有处于活跃的订阅连接上，这条消息就永远蒸发了。无论是容器发版重启、Full GC 卡顿、网络闪断 200ms，还是订阅端还没来得及完成握手，结果都是彻底丢失。

更糟糕的是，它没有 ACK 确认机制，也没有消费位点。消费者拿到消息后如果刚执行一半数据库事务就 OOM 崩溃，Redis 不会重试，业务侧没有任何补救入口。

### 3.3 集群分片与断线重连坑

当业务规模扩大到 Redis Cluster 或开启了代理层时，问题会进一步放大。Pub/Sub 的普通广播虽会在集群节点间转发，但键空间通知属于节点本地事件，并不会在所有节点之间自动跨分片广播，客户端如果只连了一个节点或代理策略不支持，就会漏收其他分片上的过期事件。

此外，还有两个常被忽略的隐藏陷阱：一是多实例水平扩容时，所有订阅了同一个频道的消费 Pod 都会收到**同一份**消息，必须自己额外加分布式锁抢占；二是 Redis 客户端 SDK 的自动重连往往需要显式重新订阅，如果漏了回调钩子，连接恢复后看起来健康，其实已经是个「哑巴」消费者。

下面这张流程图对比了键空间通知为什么必然丢消息，以及引入可靠延迟队列后的完整消息生命周期。

```mermaid
flowchart LR
    subgraph Bad["脆弱方案：键空间通知"]
        A1["写入 order:ttl 键"] --> B1["随机抽样/惰性删除"]
        B1 --> C1["Pub/Sub 瞬时广播"]
        C1 -->|"断线/重启/无ACK"| D1["消息永久丢失"]
    end
    subgraph Good["可靠方案：ZSET + Stream + 兜底"]
        A2["写入 ZSET score=到期时间"] --> B2["Lua 原子拉取到期成员"]
        B2 --> C2["投递 Redis Stream / MQ"]
        C2 --> D2["消费组 ACK + 幂等关单"]
        E2["DB 扫表补偿任务"] -.->|"兜底对齐"| D2
    end
```

为了方便排查和团队对齐认知，我把生产里最容易遇到的五类丢消息根因整理在下表中，线上遇到类似症状可以直接对照定位。

| 根因类型 | 触发条件 | 典型业务症状 | 能否通过调参彻底根除 |
| --- | --- | --- | --- |
| 订阅端断线闪断 | 发版重启、网络抖动、GC 停顿 | 重启窗口内订单集体失联 | 不能，Pub/Sub 无缓存 |
| 定期抽样滞后 | 带 TTL 键数百万级且无人访问 | 回调延迟数十秒到数十分钟 | 不能，只能缓解 |
| 集群分片漏订 | Redis Cluster 单节点订阅 | 固定比例订单永远收不到 | 需全节点订阅，维护重 |
| 消费异常无重试 | 下游 DB 超时或进程崩溃 | 日志有收到但状态未变更 | 不能，需自行落库重放 |
| 参数配置回退 | 重启实例后配置未持久化 | 全站过期回调突然归零 | 可靠配置管理避免 |

## 四、高频事件带来的性能抖动与风险

### 4.1 大量键同时过期的风暴

除了不可靠，键空间通知在整点活动或缓存批量预热场景下还会反向拖垮 Redis 本身。假设凌晨零点有一批 5 万张优惠券同时设置了一小时过期，到期后即使定期删除有时间片限制（默认单次不超过 25ms），仍会集中触发大量 `expired` 事件拼装与广播。

更隐蔽的影响在主从复制链路。当主库大量键集中过期时，Redis 会把对应的 `DEL` 命令连同通知开销压进主线程事件循环。若此时还有多个订阅连接，客户端输出缓冲区 `client-output-buffer-limit pubsub` 一旦被打满，Redis 会直接主动断开订阅者连接，形成「越忙越断、越断越丢」的恶性循环。

### 4.2 内存与网络带宽开销评估

我们在压测环境用 4C8G 的 Redis 6.2 单节点做过对比测试：维持 2 万 QPS 混合读写时，关闭键空间通知的平均响应延迟 P99 为 1.8ms；开启 `Ex` 且每秒约 1500 个键过期时，P99 涨到 3.4ms；一旦误开 `KEA`，P99 直接飙到 9.7ms，网卡出向流量翻了近 3 倍。

如果在生产上确实要过渡性保留 `Ex`，至少需要在配置文件或 ConfigMap 里明确约束 Pub/Sub 缓冲区上限与 `hz` 频率，防止一个消费端卡住拖垮整个实例。

```yaml
# redis-guardrail.yaml（K8s ConfigMap 中的核心配置片段）
apiVersion: v1
kind: ConfigMap
metadata:
  name: redis-order-conf
data:
  redis.conf: |
    # 过渡期仅允许过期事件，禁止全量通配符
    notify-keyspace-events Ex
    # 适度提高后台定期检查频率（默认10，建议不超过50）
    hz 20
    # 严格限制 pubsub 输出缓冲区：硬限64mb，软限16mb持续60秒断连
    client-output-buffer-limit pubsub 64mb 16mb 60
    # 开启慢查询阈值，及时捕获集中删除毛刺
    slowlog-log-slower-than 5000
    slowlog-max-len 1024
```

需要提醒的是，`hz` 参数不是越大越好。调到 100 虽然能让过期检测更勤快，但空闲 CPU 占用会明显上涨；生产里一般维持 10～30，不要指望靠调高 `hz` 来代替可靠的延迟调度机制。

## 五、可靠替代方案的选型与边界对比

### 5.1 四种替代方案横向对比

把核心定时回调从键空间通知迁走时，工程上主要有四条路：Redis ZSET 延迟队列、Redis Stream + 定时搬运、专业消息队列延迟消息（如 RocketMQ / RabbitMQ 插件），以及数据库定时扫表。

没有哪一种方案能通吃所有场景，核心权衡点在于业务吞吐量、允许的延迟误差、已有中间件栈以及运维成本。下表是我结合几个线上系统做过的横向对比。

| 方案名称 | 消息可靠性 | 精度与延迟 | 集群复杂度 | 适用吞吐量 | 主要短板 |
| --- | --- | --- | --- | --- | --- |
| Redis 键空间通知 | 低（易丢） | 差（秒～分钟） | 高（需全分片） | 低 | 无持久化、无 ACK |
| ZSET + Stream 组合 | 高（可 ACK） | 优（1 秒内） | 中 | 中～高（万级/秒） | 需防大 Key 与持久化策略 |
| RocketMQ 延迟消息 | 极高 | 优（5.x 支持任意） | 低（托管省心） | 极高 | 引入外部 MQ 运维成本 |
| DB 索引扫表补偿 | 极高 | 中（10～60 秒） | 极低 | 中（千级/秒） | 高并发易带来库表 IO 压力 |

### 5.2 不同业务规模选型建议

结合落地成本，我的经验选型原则非常直接：如果团队已经有 RocketMQ 5.x 或 RabbitMQ 延迟插件，优先直接用 MQ 的原生延迟能力，少写轮子。

如果不想新增中间件、手上只有 Redis 和 MySQL，那么 **「Redis ZSET 延迟队列 + 数据库低频扫表兜底」** 是性价比最高的黄金组合。Redis 负责把 99.9% 的正常订单在到期后 1 秒内精准关单，MySQL 扫表每分钟跑一次，专门捞那些因极端故障（如 Redis 宕机丢内存）遗漏的超时记录。

至于键空间通知本身，它唯一的合理定位只剩两个：本地开发调试观察缓存命中，以及对丢失完全无感的旁路非核心逻辑（比如实时大屏统计近似在线人数）。凡是涉及库存、资金、合同、订单状态机的流程，一律禁绝。

## 六、延迟队列与补偿扫表落地实现

### 6.1 有序集合延迟队列脚本

用 Redis `ZSET` 做延迟队列的关键，在于「读取到期元素」和「从集合移除」这两步必须原子完成。否则多个消费实例同时拉取时，会反复把同一笔订单塞进下游队列，白白增加锁冲突。

最好的做法是把 `ZRANGEBYSCORE` 与 `ZREM` 放进一段短小的 Lua 脚本里，利用 Redis 单线程执行 Lua 的原子性，一次最多捞取 100 条已经到期的任务并立即搬运或返回。

```lua
-- KEYS[1]: delay_zset_key
-- KEYS[2]: target_stream_key
-- ARGV[1]: now_unix_ts, ARGV[2]: batch_limit
local items = redis.call('ZRANGEBYSCORE', KEYS[1], '-inf', ARGV[1], 'LIMIT', 0, ARGV[2])
if #items == 0 then
    return 0
end
for _, order_id in ipairs(items) do
    redis.call('XADD', KEYS[2], 'MAXLEN', '~', 100000, '*', 'order_id', order_id)
    redis.call('ZREM', KEYS[1], order_id)
end
return #items
```

这段脚本把搬运目标设成了 Redis Stream，而不是直接返回给进程内存。这样就算搬运完消费进程下一秒突然被 OOM 杀掉，消息依然稳稳躺在 Stream 的消费者组 PEL（Pending Entries List）里等待重试或 `XCLAIM` 接管。

### 6.2 消费者幂等与死信处理

为了彻底杜绝并发抢占和重试导致的重复关单，我把生产写入、定时搬运和消费端 ACK 串成了一套最小可用模板。下面先看基于 `redis-py` 的延迟投递与搬运调度代码。

```python
import time
import redis

rdb = redis.Redis(host="10.0.1.12", port=6379, decode_responses=True)
DELAY_KEY = "order:delay:cancel"
STREAM_KEY = "order:stream:cancel"

with open("move_due.lua", "r", encoding="utf-8") as f:
    MOVE_SCRIPT = rdb.register_script(f.read())

def schedule_cancel(order_id: str, ttl_seconds: int = 900) -> None:
    due_ts = int(time.time()) + ttl_seconds
    rdb.zadd(DELAY_KEY, {order_id: due_ts})

def dispatch_once(batch_size: int = 100) -> int:
    return int(MOVE_SCRIPT(keys=[DELAY_KEY, STREAM_KEY],
                           args=[int(time.time()), batch_size]))
```

当大促订单数达到百万级时，建议按订单 ID 哈希拆成 16 或 32 个分片键（例如 `order:delay:cancel:0` ～ `order:delay:cancel:15`），既能避免单个 `ZSET` 演变成大 Key 拖慢主线程，也能让多台调度实例自然分片并发搬运。

消费端拿到 Stream 消息后，最重要的不是追求「绝不重复投递」，而是保证业务逻辑**天然幂等**，同时对连续失败超过阈值的异常消息转入死信队列并告警，绝不让一条毒消息卡住整个分片。

```python
GROUP = "cancel_workers"
DLQ_KEY = "order:stream:cancel:dlq"

def consume_batch(consumer_name: str, handler, max_retry: int = 5):
    resp = rdb.xreadgroup(GROUP, consumer_name, {STREAM_KEY: ">"}, count=50, block=1000)
    for _, messages in resp or []:
        for msg_id, payload in messages:
            order_id = payload["order_id"]
            try:
                handler(order_id)  # 内部执行 WHERE status='PENDING' CAS 更新
                rdb.xack(STREAM_KEY, GROUP, msg_id)
            except Exception:
                tries = rdb.hincrby("order:cancel:retry", order_id, 1)
                if tries >= max_retry:
                    rdb.xadd(DLQ_KEY, {"order_id": order_id, "orig_id": msg_id})
                    rdb.xack(STREAM_KEY, GROUP, msg_id)
```

实际工程里，别忘了再起一个后台协程定期调用 `XAUTOCLAIM`（Redis 6.2+），把那些因为消费 Pod 崩溃而滞留在 PEL 中超过 60 秒的「孤儿消息」重新分配给健康节点。

### 6.3 定时扫表兜底补偿任务

哪怕用了 Redis AOF 每秒刷盘和主从哨兵，极端情况下仍可能出现内存故障导致少量未到期任务丢失。因此我们必须保留一条低频、轻量的数据库扫表补偿任务，把它当作最后一道安全网。

扫表最怕全表扫描压垮业务库。务必在 `orders` 表上建立 `(status, expire_at)` 联合索引，每次仅拉取「状态仍为待支付」且「超过预期关单时间额外缓冲 2 分钟」的记录，避免和正常的 1 秒级延迟队列抢活干。

```sql
-- 需预先建立索引: KEY idx_status_expire (status, expire_at)
SELECT order_id, expire_at
FROM orders
WHERE status = 'PENDING'
  AND expire_at <= DATE_SUB(NOW(), INTERVAL 2 MINUTE)
ORDER BY expire_at ASC
LIMIT 200;

-- 业务关单原子状态机更新（天然幂等）
UPDATE orders
SET status = 'CANCELLED', cancel_reason = 'TIMEOUT', updated_at = NOW()
WHERE order_id = ?
  AND status = 'PENDING';
```

这组补偿任务每 30 秒执行一次，正常情况下查回来的结果永远是 **0 行**，数据库几乎无感；一旦哪天 Redis 抖动或延迟队列滞后，监控指标 `compensate_repaired_total` 会立刻跳升，不仅帮你把漏掉的订单无损救回来，还能第一时间吹响故障哨声。

## 七、监控告警与灰阶演练方案设计

### 7.1 关键监控指标阈值设计

替换掉键空间通知后，可观测性要同步跟上。以前用 Pub/Sub 几乎是「瞎子摸象」，丢了消息只能等用户投诉；现在整条链路上的积压、延迟、重试与兜底数全部都能精确量化。

我在 Prometheus 中重点采集下面五类指标，并配了清晰的告警分级。

| 监控指标名称 | 指标含义 | 告警阈值建议 | 对应排查方向 |
| --- | --- | --- | --- |
| `delay_queue_oldest_lag_sec` | ZSET 最老到期任务滞后秒数 | > 10s 警告，> 60s 严重 | 搬运线程是否卡死或 Redis 慢查询 |
| `stream_pending_entries` | Stream PEL 未确认积压数 | > 500 警告，> 5000 严重 | 下游 DB 慢或消费组 Pod 挂掉 |
| `cancel_dlq_length` | 死信队列新增消息数 | > 0 立即告警 | 业务数据异常或状态机 Bug |
| `compensate_repaired_total` | 扫表补偿捞回订单数/分钟 | > 5 警告，> 30 严重 | 主链路延迟队列可能已中断 |
| `redis_pubsub_buffer_drop` | 因输出缓冲满被踢连接数 | > 0 立即告警 | 是否残留高频 Pub/Sub 监听 |

### 7.2 故障注入与演练验收

上线前我们专门做了一轮等价流量的压测与故障注入。演练脚本在维持 1000 单/秒下单速率的同时，手动 kill 了 2 个消费 Pod、并制造了 15 秒的搬运服务暂停。

下面是从真实压测报告里节选出的改造前后数据对照，差异非常直观。

```text
=== 压测条件: 1000 订单/秒，持续 20 分钟，中途注入 15s 重启故障 ===
[旧方案: notify-keyspace-events Ex]
  应关单总数: 48,200 | 实关单总数: 41,763 | 丢单数: 6,437 (13.35%)
  关单延迟 P50: 14.2s | P95: 89.4s | P99: 312.6s

[新方案: ZSET 分片 + Stream + 30s DB 补偿]
  应关单总数: 48,200 | 实关单总数: 48,200 | 丢单数: 0 (0.00%)
  其中主链路完成: 48,142 | 兜底补偿救回: 58 | 关单延迟 P99: 2.1s
```

看到 `丢单数: 0` 和 `P99: 2.1s` 的那一刻，整个值班组终于能睡个安稳觉了。迁移完成后，我们按灰度开关放量了 7 天确认无误，才正式把 Redis 生产实例的 `notify-keyspace-events` 改回空字符串。

## 八、六个高频坑与上线前检查清单

### 8.1 生产六个高频坑总结

回看整个排查与重构过程，下面这六个坑几乎每个接入 Redis 过期事件的团队都会踩中，建议直接作为评审对照项。

| 序号 | 高频坑描述 | 真实后果 | 规避动作 |
| --- | --- | --- | --- |
| 1 | 误把 `Ex` 配成 `KEA` 或 `Eg$` | 写 QPS 高时 Redis CPU 暴涨、P99 翻倍 | 若必须开启仅限 `Ex`，迁完彻底置空 |
| 2 | 用键空间通知承载订单/支付状态机 | 断线、重启、抽样滞后必丢单且无痕 | 改用 ZSET+Stream 或原生延迟 MQ |
| 3 | 多个消费 Pod 同时订阅同一过期频道 | 重复触发关单或扣减逻辑，竞态报错 | 使用消费组与数据库 `WHERE status=...` CAS |
| 4 | Lua 搬运后不写 Stream 直接内存处理 | 搬运服务崩溃瞬间丢掉整批到期任务 | 先原子 `XADD` 落 Stream 再 `ZREM` |
| 5 | `ZSET` 不拆分导致单键百万成员 | `ZRANGEBYSCORE` 阻塞主线程触发慢查询 | 按业务 ID 哈希拆分 16～32 个分片键 |
| 6 | 兜底扫表没加 `(status, expire_at)` 索引 | 每分钟扫表演变成全表扫描拖垮主库 | 上线前必须 `EXPLAIN` 验证命中联合索引 |

### 8.2 上线前检查清单

如果你正准备把遗留的键空间通知迁移到可靠延迟队列，上线前请逐项核对以下 8 条检查项。

| 序号 | 检查项 | 验收标准 | 是否通过 |
| --- | --- | --- | --- |
| 1 | 核心状态机解耦 | 已无核心流程依赖 `__keyevent@*:expired` | [ ] |
| 2 | 分片与大 Key 防护 | 单个延迟 ZSET 峰值成员数控制在 10 万以内 | [ ] |
| 3 | 搬运脚本原子性 | `ZRANGEBYSCORE`、`XADD`、`ZREM` 已封装进 Lua | [ ] |
| 4 | 消费者幂等性 | 重复投递同一 `order_id` 3 次不产生副作用 | [ ] |
| 5 | PEL 孤儿消息接管 | 已部署 `XAUTOCLAIM` 定期回收超时未 ACK 消息 | [ ] |
| 6 | 死信队列与重试上限 | 超过 5 次失败自动入 DLQ 并触发告警 | [ ] |
| 7 | DB 补偿索引验证 | `EXPLAIN` 确认扫表语句 `type=range` 无全表扫 | [ ] |
| 8 | 历史配置清理 | 全量切流稳定 7 天后关闭 `notify-keyspace-events` | [ ] |

技术选型里没有银弹，但有一条底线永远不会错：**任何承诺不了持久化与确认机制的通知通道，都不配承载业务真相**。把键空间通知请出核心链路，你的凌晨三点会安静得多。
