# Redis Pub/Sub 与 Stream 消息模型对比：消费组、ACK 与消息回溯

> 在异步解耦场景中，Redis 提供了 Pub/Sub（发布订阅）与 Stream（数据流）两类截然不同的消息模型。二者在内存存储、持久化、消费组均衡、确认机制（ACK）与历史回溯方面存在本质差异。本文从底层结构与协议语义出发，系统拆解两类模型的机制与选型边界。

## 一、两种消息模型的底层机制与核心差异

Redis 早期消息通信主要依赖 List 阻塞队列与 Pub/Sub 通道，而 Redis 5.0 引入的 Stream 补齐了持久化日志、多消费组与可靠投递能力。厘清二者的底层机制，是完成合理选型的前提。

### 1.1 发布订阅的实时转发模型

Redis Pub/Sub 采用“即发即忘（Fire-and-Forget）”实时推模型。服务端通过字典 `pubsub_channels` 维护频道到在线订阅链表的映射，通过列表 `pubsub_patterns` 维护通配符模式订阅。

执行 `PUBLISH` 时，服务端遍历当前在线订阅者链表，将消息写入各客户端输出缓冲区（Output Buffer），随后立即丢弃载荷。服务端不为频道保留任何历史消息副本。

该模型具备极低转发延迟与零存储开销特性，但可靠性天然受限：只要订阅者离线、网络闪断或进程重启，断连期间发布的全部消息均永久丢失，重连后无法补拉。

### 1.2 数据流模式的持久化日志

Redis Stream 本质上是仅追加（Append-Only）的持久化日志结构。每条消息拥有单调递增的唯一标识（Entry ID），并以字段-值集合形式保存在指定键中。

与纯推送模型不同，Stream 原生支持多播与竞争消费并存的拉取模型。消费者既可通过独立游标顺序读取全量日志，也可加入消费组（Consumer Group）实现组内负载均衡。

同时，Stream 作为标准键对象完整纳入 RDB、AOF 与主从复制体系。配合待确认列表（PEL）与 `XACK` 显式确认，Stream 构建了接近专业消息队列的可靠投递闭环。

```mermaid
flowchart LR
    P1["生产者 (PUBLISH)"] --> PS["Pub/Sub 频道字典"]
    PS -->|"实时推送/无存储"| S1["在线订阅者 A"]
    PS -->|"离线即丢失"| S2["离线订阅者 B (丢消息)"]

    P2["生产者 (XADD)"] --> ST["Stream 追加日志 (Rax + Listpack)"]
    ST -->|"消费组 G1"| C1["消费者 C1 (PEL/ACK)"]
    ST -->|"消费组 G1"| C2["消费者 C2 (PEL/ACK)"]
    ST -->|"独立游标回溯"| C3["回溯任务 (XRANGE)"]
```

### 1.3 核心能力维度综合对比

从架构治理与容错边界审视，传统 Pub/Sub、Redis 7.0 引入的 Sharded Pub/Sub 与 Stream 呈现清晰的演进梯度。下表汇总了三者在核心维度上的差异。

| 对比维度 | 传统 Pub/Sub | Sharded Pub/Sub (Redis 7.0+) | Redis Stream |
| --- | --- | --- | --- |
| 存储机制 | 无存储，发送后即销毁 | 无存储，单分片内实时转发 | 持久化日志，支持 RDB/AOF |
| 投递语义 | 至多一次（At-Most-Once） | 至多一次（At-Most-Once） | 支持至少一次（At-Least-Once） |
| 消费模式 | 全量广播，无竞争消费 | 单槽位广播，无竞争消费 | 多组广播与组内竞争消费并存 |
| 确认与重试 | 无 ACK，无未确认追踪 | 无 ACK，无未确认追踪 | 内置 PEL 追踪与 `XACK` 确认 |
| 历史回溯 | 不支持 | 不支持 | 支持按 ID 区间检索与位点重置 |
| 集群传播 | 全节点广播，扩展受限 | 按频道槽位路由，无全网广播 | 按 Key 哈希槽路由，天然分片 |
| 积压保护 | 输出缓冲区超限断连 | 单节点输出缓冲区超限断连 | 支持 `MAXLEN ~`/`MINID ~` 裁剪 |

若业务仅需低延迟状态通知且容忍丢失，Pub/Sub 更轻量；若涉及任务异步化、状态流转或审计重放，则应优先选用 Stream。

## 二、Pub/Sub 缓冲限制与集群广播

在高吞吐或 Redis Cluster 集群架构下，Pub/Sub 的输出缓冲区淘汰机制与全节点广播特性会直接制约服务端稳定性，需结合配置参数与流量推导进行评估。

### 2.1 输出缓冲区与慢消费断连

当生产速率持续高于订阅者读取速率时，未发送消息会在该连接的 Output Buffer 中不断堆积。为防止单个慢消费者拖垮整机内存，服务端提供 `client-output-buffer-limit pubsub` 保护策略。

该参数由硬限制、软限制与软限制持续秒数构成，默认值为 `32mb 8mb 60`。缓冲区瞬时达 32 MB，或连续 60 秒超过 8 MB，服务端便强制断开该订阅连接。

此机制以丢弃未读数据换取服务端存活。断连瞬间缓冲区数据会被全部释放，且客户端重连与重新订阅的空窗期内，新消息同样无法找回。

```bash
# 查看 Pub/Sub 输出缓冲区限制配置
redis-cli CONFIG GET client-output-buffer-limit

# 排查订阅客户端缓冲区内存占用 (omem 与 obl/oll)
redis-cli CLIENT LIST TYPE pubsub

# Redis 7.0+ 分片发布订阅，消除 Cluster 全网广播
redis-cli -c SSUBSCRIBE "order:notify:{slot1}"
redis-cli -c SPUBLISH "order:notify:{slot1}" '{"event":"paid"}'
```

### 2.2 集群广播与分片订阅演进

在 Redis Cluster 模式下，传统 `PUBLISH` 不遵循哈希槽单点路由。任一主节点收到消息后，除本地转发外，还会通过 Cluster Bus 将其广播给集群内所有其他节点。

随着集群节点增多，内部网络流量与序列化 CPU 开销线性放大。即便某节点没有任何本地订阅者，仍须接收并丢弃广播帧，挤占正常读写与心跳带宽。

Redis 7.0 新增的 Sharded Pub/Sub（`SSUBSCRIBE`/`SPUBLISH`）将频道按 CRC16 映射至单个哈希槽，消息仅在该槽位主从节点间传递，彻底消除了集群总线广播风暴。

### 2.3 内存溢出边界的推导演示

为量化慢消费触发断连的时间窗口，以下使用假设场景参数进行公式推导（非实测数据）：假设单条消息均长 2 KB，生产速率 1,000 条/秒，即写入带宽 2,000 KB/s（约 1.95 MB/s）。

若某订阅节点因 GC 停顿导致消费降至 200 条/秒（约 0.39 MB/s），输出缓冲区净增长速率约为 1.56 MB/s。按该假设输入计算，触及默认 8 MB 软限制仅需约 5.1 秒，触及 32 MB 硬限制仅需约 20.5 秒。

因此，单纯调大缓冲区上限无法根治突发流量下的断连与 OOM 风险。对存在消费抖动的下游，切换至具备持久化缓冲能力的 Stream 更为稳妥。

## 三、Stream 存储结构与条目编码

Redis Stream 能在有限内存中支撑海量有序消息与高效范围检索，核心依赖基数树（Rax）与紧凑列表（Listpack）的组合布局，以及面向同构字段的增量压缩编码。

### 3.1 基数树与紧凑列表组织

Stream 顶层索引为一棵基数树（Rax），以每段消息块首条目的 128 位大端序 Entry ID 为键，指向底层的 Listpack 连续内存块。

每个 Listpack 头部记录首条消息作为主条目（Master Entry），保存基准时间戳、基准序列号与字段名集合。

后续写入同块的消息若字段名与主条目完全一致，则通过标志位复用字段名，仅存储时间戳差值、序列号差值与字段值。该同构压缩显著降低了固定 Schema 消息的内存开销。

```text
Stream (key: "orders:events")
 └── Rax (按 128-bit Entry ID 前缀索引)
      ├── Node[1735531200000-0] ──> Listpack #1
      │     ├── Master: fields=[order_id, status, amount]
      │     ├── Entry(+2ms,+0): SAMEFIELDS vals=[1001, created, 99]
      │     └── Entry(+5ms,+0): SAMEFIELDS vals=[1002, paid, 199]
      └── Node[1735531201500-0] ──> Listpack #2
            ├── Master: fields=[order_id, status, amount]
            └── Entry(+1ms,+0): SAMEFIELDS vals=[1003, shipped, 99]
```

### 3.2 条目编号生成与时钟回拨

Entry ID 格式为 `<millisecondsTime>-<sequenceNumber>`，由 64 位无符号毫秒时间戳与同毫秒递增序列号拼接。调用 `XADD` 传入 `*` 时，服务端自动生成单调递增 ID。

面对 NTP 校时或宿主机时钟回拨，Stream 维护全局最大历史编号 `last_id` 以保证单调性。

当系统当前毫秒值小于 `last_id` 时间戳时，服务端不生成倒退编号，而是沿用 `last_id` 时间戳并将序列号加 1。这确保了范围查询与消费游标推进在时钟抖动时依然严格有序。

### 3.3 队列裁剪策略与内存估算

Stream 不会在消费确认后自动删除条目，必须通过裁剪策略（Trimming）控制队列上限，防止内存无限膨胀。

Redis 支持按条数（`MAXLEN`）与按最小时间戳（`MINID`，Redis 6.2+）裁剪，生产环境应搭配近似符 `~`。精确裁剪（`=`）会拆解重写边界 Listpack，而近似裁剪（`~`）仅在整块超限时整体释放，CPU 开销远低。

```bash
# 近似按条数裁剪：保留约 100,000 条，单次最多回收 100 节点防阻塞
XADD orders:events MAXLEN ~ 100000 LIMIT 100 * order_id "10086" status "paid"

# 近似按时间窗口裁剪：清理指定毫秒时间戳之前的历史数据
XADD orders:events MINID ~ 1735444800000 LIMIT 100 * order_id "10087" status "paid"

# 区间检索与宏观元信息查看
XRANGE orders:events - + COUNT 5
XREVRANGE orders:events + - COUNT 5
XINFO STREAM orders:events
```

容量规划可基于假设输入估算：假设单条消息 4 个固定字段共 200 字节，保留 500,000 条，计入索引与结构头开销（假设放大系数 1.25），单条流约占 125 MB。配合 `LIMIT` 可避免单次大规模裁剪引发主线程延迟毛刺。

## 四、消费组语义、游标隔离与均衡分配

消费组（Consumer Group）是 Stream 区别于 List 与 Pub/Sub 的关键抽象，它将消息的逻辑多播与组内负载均衡解耦。

### 4.1 多消费组独立维护游标

同一 Stream 可挂载多个独立消费组，例如订单流可同时驱动库存扣减、积分入账与风控审计。每个消费组在服务端对应独立 `streamCG` 结构，各自维护 `last_id` 交付游标与全局 PEL。

各组游标完全隔离。某个下游消费缓慢引发积压，不会阻塞其他消费组实时拉取新消息，从而在单份存储上实现了可靠的逻辑多播。

### 4.2 特殊标识符的读取语义

Stream 命令包含多个语义迥异的保留符号，误用常导致漏读或死循环。下表归纳了核心命令与特殊标识符的精确行为。

| 命令或场景 | 特殊 ID / 参数 | 语义与执行效果 | 典型适用场景 |
| --- | --- | --- | --- |
| `XGROUP CREATE` | `$` | 游标指向流尾部，仅消费创建后的新消息 | 新业务上线，跳过历史存量 |
| `XGROUP CREATE` | `0` 或 `0-0` | 游标指向流头部，从首条有效消息消费 | 全量初始化、离线重建索引 |
| `XGROUP CREATE` | `<具体ID>` | 从指定 ID 之后的首条消息开始交付 | 精确断点续传、按时间恢复 |
| `XREADGROUP` | `>` | 拉取未分配给组内任何成员的新消息 | 常规在线消费主循环 |
| `XREADGROUP` | `0` 或 `<具体ID>` | 仅读取当前消费者名下未 ACK 的 PEL 条目 | 进程重启后重放未完成任务 |
| `XRANGE` / `XREVRANGE` | `-` 与 `+` | 代表当前 Stream 最小与最大边界 ID | 按区间排查或导出样本数据 |

需注意 `XREADGROUP` 传入 `0` 与 `>` 的差异：传入 `>` 无新数据时可阻塞等待；传入 `0` 则直接遍历当前消费者 PEL 而不阻塞，返回空列表即表示历史未确认任务已重放完毕。

### 4.3 消费者竞争与分区均衡

同一消费组内可运行多个命名消费者（如 `worker-01`、`worker-02`）。当并发执行 `XREADGROUP ... >` 时，Redis 单线程按到达顺序将连续新消息互斥分配给不同消费者。

相比 Kafka 的静态分区绑定，Redis Stream 呈现动态拉取式均衡：处理更快的节点会更快发起下一轮拉取，无需经历 Rebalance 停顿。

但动态竞争也意味着单组内不保证全局严格有序。若需按订单号局部保序，可将业务键哈希路由至多条独立 Stream（如 `orders:{0..15}`），每条流由单消费者串行处理。

## 五、PEL 列表与 ACK 确认机制

消费进程可能在拉取消息后、落库前发生崩溃或 OOMKill。Stream 通过 PEL（Pending Entries List）与 `XACK` 显式确认，构建至少一次（At-Least-Once）投递保障。

### 5.1 至少一次投递与双层追踪

未开启 `NOACK` 时，执行 `XREADGROUP ... >` 会原子完成两步：推进消费组 `last_id`，同时将消息元数据写入两层 PEL 基数树。

这两层结构分别是消费组全局 PEL（`cg->pel`）与消费者局部 PEL（`consumer->pel`）。二者共享 `streamNACK` 对象，记录最后投递时间、累计投递次数与归属消费者。

仅当业务逻辑处理成功后再发送 `XACK`，服务端才会从两层 PEL 中移除该条目，完成消费状态闭环。

### 5.2 故障接管与自动认领流程

若某消费者永久宕机，其名下 PEL 条目会长期悬空，不会被 `XREADGROUP ... >` 重新派发。因此必须配套超时接管巡检。

Redis 6.2 提供的 `XAUTOCLAIM` 可单次原子扫描空闲超过 `min-idle-time` 的 PEL 条目，将所有权转移至健康节点并返回消息体，替代旧版 `XPENDING + XCLAIM` 组合调用。

```mermaid
sequenceDiagram
    participant C1 as "消费者 C1 (异常节点)"
    participant R as "Redis Stream (PEL)"
    participant C2 as "消费者 C2 (巡检接管)"
    participant DLQ as "死信 Stream (DLQ)"

    C1->>R: "XREADGROUP ... > (拉取 ID-1)"
    R-->>C1: "返回 ID-1 并写入 C1 PEL (count=1)"
    Note over C1: "处理途中崩溃，未发送 XACK"
    C2->>R: "XAUTOCLAIM ... min-idle-time 30000"
    R-->>C2: "转移 ID-1 至 C2 PEL (count=2)"
    alt "重做成功且 count <= 阈值"
        C2->>R: "XACK ID-1 (移除 PEL)"
    else "超过重试上限 (毒丸消息)"
        C2->>DLQ: "XADD 写入死信流"
        C2->>R: "XACK ID-1 (解除主队列积压)"
    end
```

常规消费主循环应在启动时先读取 `0-0` 消化自身历史 PEL，再切换为 `>` 阻塞拉取新消息。以下为基于 `redis-py`（`redis>=5.0`）的标准实现：

```python
import redis

r = redis.Redis(host="127.0.0.1", port=6379, decode_responses=True)
STREAM, GROUP, CONSUMER = "orders:events", "billing-group", "worker-01"

def consume_loop(handler):
    next_id = "0-0"  # 启动优先重放本消费者历史未确认条目
    while True:
        resp = r.xreadgroup(GROUP, CONSUMER, {STREAM: next_id}, count=20, block=2000)
        if not resp:
            next_id = ">"
            continue
        _, entries = resp[0]
        if not entries and next_id != ">":
            next_id = ">"
            continue
        for msg_id, fields in entries:
            handler(msg_id, fields)
            r.xack(STREAM, GROUP, msg_id)
```

### 5.3 毒丸消息与死信队列隔离

引入 `XAUTOCLAIM` 后需防范“毒丸消息”导致无限重放。若某条载荷格式异常或触发确定性错误，反复认领将持续消耗算力并拉高 PEL 积压。

标准方案是读取 `XPENDING` 中的 `times_delivered`（累计投递次数），设定重试上限（例如假设设为 5 次）。超限后将其连同原 ID 与错误摘要通过 `XADD` 写入死信流（如 `orders:events:dlq`），并对原条目执行 `XACK` 释放积压。

## 六、历史消息回溯、重放与幂等控制

线上故障修复或数据补算常涉及位点回退、积压认领与历史重放。Stream 的日志模型天然支持回溯，但要求消费端具备严格幂等能力。

### 6.1 消费位点重置与全量重放

业务逻辑修复后如需重算历史事件，可通过 `XGROUP SETID` 重置消费组游标。设为 `0-0` 将从保留起点全量重放；设为目标时间戳 ID（如 `1735527600000-0`）则可回溯指定时间窗口。

回退前需核查两点：首先通过 `XINFO STREAM` 的 `first-entry` 确认目标区间尚未被 `MAXLEN`/`MINID` 裁剪；其次评估重放对下游幂等的影响。若仅做只读审计，直接使用 `XRANGE` 分页检索即可，不干扰消费组位点。

### 6.2 未确认积压巡检与认领

多实例部署中，后台守护协程应定期扫描 PEL 并执行 `XAUTOCLAIM`。同时，弹性缩容下线的僵尸消费者应在其 PEL 清空后通过 `XGROUP DELCONSUMER` 及时清理，避免元数据泄露。

以下 Python 函数演示了带重试上限校验与死信流隔离的巡检认领逻辑：

```python
def reclaim_pel(r, stream, group, consumer, idle_ms=30000, max_retry=5):
    dlq, cursor = f"{stream}:dlq", "0-0"
    while True:
        cursor, entries, _ = r.xautoclaim(stream, group, consumer, idle_ms, cursor, count=50)
        if not entries:
            break
        for mid, fields in entries:
            pend = r.xpending_range(stream, group, min=mid, max=mid, count=1)
            tries = pend[0]["times_delivered"] if pend else 1
            if tries > max_retry:
                r.xadd(dlq, {"orig_id": mid, "reason": "max_retry", **fields})
            else:
                process_idempotent(mid, fields)
            r.xack(stream, group, mid)
        if cursor == "0-0":
            break
```

### 6.3 消费端幂等去重脚本实现

在至少一次投递与重放场景下，重复消费属于必然常态。若业务状态落盘于关系型数据库，建议依托业务唯一索引在本地事务内保证幂等。

若状态直接保存在 Redis 中，可用 Lua 脚本将“去重判重、状态更新与 `XACK`”合并为单次原子操作，彻底消除执行成功但未确认的中间态分裂窗口。

```lua
-- KEYS[1]: 幂等键前缀  KEYS[2]: 业务状态 Hash  KEYS[3]: Stream 键
-- ARGV[1]: 业务事件ID  ARGV[2]: 消费组  ARGV[3]: Entry ID  ARGV[4]: TTL(秒)
local dedup_key = KEYS[1] .. ":" .. ARGV[1]
if redis.call("SET", dedup_key, "1", "NX", "EX", tonumber(ARGV[4])) then
    redis.call("HINCRBY", KEYS[2], "processed_total", 1)
    redis.call("XACK", KEYS[3], ARGV[2], ARGV[3])
    return 1  -- 首次执行并确认
else
    redis.call("XACK", KEYS[3], ARGV[2], ARGV[3])
    return 0  -- 重复事件，幂等跳过并确认
end
```

该脚本借助单线程原子语义，确保同一业务事件在 TTL 窗口内仅更新一次状态，同时及时释放 PEL 条目。

## 七、持久化、主从复制与选型边界权衡

即便具备消费组与 `XACK`，Redis 本质仍为内存数据库。其刷盘机制与异步复制特性决定了它与磁盘型消息中间件之间的清晰边界。

### 7.1 刷盘策略与异步复制风险

Stream 持久性受制于实例 RDB/AOF 配置。默认 `appendfsync everysec` 模式下，内核崩溃或断电可能丢失最近 1 秒未刷盘消息；若改用 `always`，吞吐量会受磁盘 IOPS 显著制约。

在 Sentinel 或 Cluster 架构中，主从同步默认异步。主节点写入成功但尚未同步至从节点时发生宕机切主，新主节点将丢失未同步条目，且 `XACK` 进度可能回退引发局部重复消费。

尽管 `WAIT` 命令可阻塞等待从节点复制确认，但这会显著增加写延迟，且在极端网络分区下仍不具备 Raft/Paxos 共识协议的强一致持久性。

### 7.2 典型业务场景与选型矩阵

工程选型应依据业务容错等级、数据留存周期与内存成本综合权衡。下表给出典型场景的分层决策参考。

| 业务场景 | 推荐方案 | 核心选型依据 | 关键风险与规避措施 |
| --- | --- | --- | --- |
| 缓存失效广播、配置热刷新 | Pub/Sub / Sharded Pub/Sub | 需节点秒级感知，偶发丢失可由 TTL 兜底 | Cluster 环境用 `SPUBLISH` 防广播风暴 |
| 实时在线通知、大屏状态推送 | Sharded Pub/Sub | 低延迟无状态转发，离线走独立查询接口 | 监控输出缓冲区，防慢消费断连 |
| 轻量异步任务、Webhook 回调 | Redis Stream | 支持消费组均衡、PEL 重试与回溯，复用设施 | 必配 `MAXLEN ~`、死信流与幂等逻辑 |
| 中低量审计流、轻量削峰 | Redis Stream | 内存低延迟读写，支持多组独立消费解耦 | 评估峰值内存上限，启用 AOF 与主从监控 |
| 金融清算、核心账务、TB 级留存 | Kafka / RocketMQ | 强磁盘持久化、多副本同步确认、低成本积压 | Redis 受内存与异步复制限制，不宜承接 |

### 7.3 服务端关键参数配置基线

稳定运行两类消息模型需对缓冲区、宏节点阈值、持久化与告警指标建立基线。以下 YAML 模板汇总了关键参数（数值为通用参考基线，部署时需按业务峰值与内存预算调整）。

```yaml
redis_messaging_baseline:
  pubsub:
    client_output_buffer_limit: "64mb 16mb 60"
    prefer_sharded_pubsub: true          # Redis 7.0+ Cluster 启用
  stream:
    stream_node_max_bytes: 4096          # 单 Listpack 宏节点最大字节
    stream_node_max_entries: 100         # 单 Listpack 宏节点最大条数
    trim_strategy: "MAXLEN ~ 200000 LIMIT 100"
  persistence:
    appendonly: "yes"
    appendfsync: "everysec"
    aof_use_rdb_preamble: "yes"
  alerts:
    stream_pel_pending_max: 5000         # 消费组 PEL 积压告警阈值
    stream_consumer_idle_ms_max: 60000   # 条目空闲超时告警阈值
    pubsub_client_omem_mb_max: 12        # Pub/Sub 缓冲区水位告警
```

其中 `stream-node-max-bytes` 与 `stream-node-max-entries` 决定 Listpack 分裂粒度，默认 `4096` 与 `100` 通常已在内存压缩率与随机定位开销间取得平衡。

## 八、核心技术要点总结与上线检查清单

在工程实践中用好 Redis 消息能力，核心在于严守模型语义边界，并将容量裁剪、超时接管与消费幂等作为强制前置条件落地。

### 8.1 架构设计核心要点回顾

- **语义边界清晰划分**：Pub/Sub 适合容忍丢失的实时内存广播；Stream 适合需消费组均衡、可靠投递与历史回溯的轻量异步解耦。
- **集群扩展与缓冲防护**：Cluster 下发布订阅优先采用 Sharded Pub/Sub 消除全网广播；持续观测订阅端输出缓冲区水位防慢消费踢断。
- **可靠消费三件套**：Stream 消费端必须闭环实现“启动重放历史 PEL + 处理后显式 `XACK` + 后台 `XAUTOCLAIM` 接管与死信隔离”。
- **容量与持久性底线**：所有生产 Stream 须配置近似裁剪与 `LIMIT` 防内存溢出；严格零丢失的金融账务主链路应交由磁盘型消息中间件。

### 8.2 生产上线前核查清单

- [ ] **模型与容量评审**：确认所选模型匹配容错等级，已按峰值速率与留存窗口完成内存上限估算。
- [ ] **队列裁剪配置**：所有 Stream 均已配置 `MAXLEN ~` 或 `MINID ~` 并附带 `LIMIT` 防主线程阻塞。
- [ ] **消费组初始化规范**：明确 `XGROUP CREATE` 起始位点（`$` 或 `0`），正确处理 `MKSTREAM` 与 `BUSYGROUP` 异常。
- [ ] **PEL 与死信治理**：已部署后台 `XAUTOCLAIM` 巡检，设置合理 `min-idle-time` 与重试上限，超限消息转入死信流并确认。
- [ ] **消费端幂等验证**：业务落库或 Lua 脚本已完成重复投递测试，确保主从切换与重放不产生脏数据。
- [ ] **僵尸消费者清理**：容器弹性缩容场景已配置定期清理离线且 PEL 为空的僵尸消费者。
- [ ] **可观测性告警接入**：已采集 `XPENDING` 积压、最大空闲时长、`XLEN`、死信流增量与 Pub/Sub 缓冲区水位指标。
