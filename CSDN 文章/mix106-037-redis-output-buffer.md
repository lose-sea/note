# Redis 输出缓冲区治理实战：client-output-buffer 调优

> 凌晨两点半，主库突然告警内存飙升，几十秒后业务读写全部超时。登上机器一看，根本不是业务数据暴涨，而是几个 `client-output-buffer` 把这台 32G 的 Redis 吃空了。
>
> 更气人的是，重启后日志里只留下一句冷冰冰的 `Client ... scheduled to be closed ASAP for overcoming of output buffer limits`，没有告诉我们到底是哪类客户端、从什么时候开始堆积、下次该如何提前兜住。
>
> 这篇文章我把过去一年在线上排查、调优和反复回滚的完整经验一次性摊开，从内核机制、参数取值、监控告警到六个高频坑，全部给你可落地的参数与脚本。

实际运维中，大多数团队第一次遇到输出缓冲区问题，都是被 OOM 或主从断开逼着上场的。我也不例外，最初以为调大 `client-output-buffer-limit` 就能一劳永逸，结果反而拖垮了整台实例。下面先复盘那次故障，再顺着机制把配置边界一层层拆开。

## 一、缓冲区溢出的真实故障复盘

### 1.1 故障现场与表象误判

那晚的业务表象非常迷惑：应用报错 `READONLY You can't write against a read only replica` 和大量连接超时，主库 CPU 却只有 18%，磁盘 IO 也正常。第一时间排查慢查询和大 Key，用了 `SLOWLOG GET 50` 和 `--bigkeys`，结果都没发现异常。

真正露馅的是 `INFO memory` 里的 `used_memory_human` 冲到 31.8G，而 `used_memory_dataset` 只有 4.2G，中间将近 27G 全是 `mem_clients_normal` 与 `mem_clients_slaves` 吃掉的。

也就是说，业务数据不到 5G，客户端的输出队列把整台主机撑爆了。

### 1.2 根因叠加与日志证据

我顺着 `CLIENT LIST` 一看，问题源头有两拨：一拨是 6 个监控采集端订阅了一个每秒 4000 条消息的 `pubsub` 频道，但因为网络抖动读取变慢；另一拨是某个报表任务对 12 个从库连发 `MONITOR` 命令，把主库每一笔写命令全镜像出去，从库消费跟不上，主库的 replica 缓冲区持续膨胀。

下面是从故障现场抓到的关键日志片段，第一行就是典型的软限制触发日志：

```text
20614:M 28 Dec 2026 02:17:41.204 # Client id=48211 addr=10.18.4.92:51302
 name=monitor-sub-03 age=4822 idle=0 flags=S db=0 sub=1 psub=0
 multi=-1 qbuf=0 qbuf-free=0 argv-mem=98 obl=0 oll=1284 omem=4128654304 tot-mem=4128654504
 events=r cmd=psubscribe user=default redir=-1 resp=2 lib-name=
20614:M 28 Dec 2026 02:17:41.205 # Client id=48211 scheduled to be closed ASAP
 for overcoming of output buffer limits.
20614:M 28 Dec 2026 02:17:42.918 # Asynchronous AOF fsync is taking too long
20614:M 28 Dec 2026 02:18:03.116 # Background saving terminated by signal 15
```

事后我统计了造成事故的三个条件叠加：第一，`pubsub` 通道瞬时吞吐 4000 msg/s，单条消息平均 1.2KB，慢消费者每秒只消费 150 条；第二，`normal` 和 `pubsub` 的硬限制都保留了默认 `32mb` 甚至被前任调成 `256mb`；第三，整机内存只剩 6G 余量，没有任何缓冲队列的预警指标。

更隐蔽的是，日志里虽然打印了 `scheduled to be closed ASAP`，但这只是“计划关闭”，Redis 要等事件循环下一次写事件才真正断开；在这几十秒的空窗里，积压仍按每秒数兆的速度往上涨。所以事后复盘时，我把“日志出现即处置”改成了“指标到阈值前预警”，这比等日志刷屏靠谱得多。

| 故障阶段 | 触发现象 | 当时误判方向 | 事后验证根因 | 正确处置动作 |
|---|---|---|---|---|
| T+0 至 T+40s | 写请求超时、内存冲 31G | 怀疑大 Key 与 RDB 阻塞 | `omem` 单连接 4.1G | 立刻限流慢消费者并 `client kill` |
| T+40s 至 T+2m | 从库断连重连风暴 | 怀疑主从网络丢包 | replica client buffer 破 6G | 临时扩大 `repl-backlog` 前先降载 |
| T+2m 至 T+8m | 客户端反复重试打满连接 | 怀疑连接池泄漏 | 订阅端断线后全量重连 | 应用侧加退避重连与消费水位检查 |
| T+8m 后 | 内存回落至 6.8G | 误以为修好了 | 慢消费者被踢出后重连又堆积 | 切换为硬限 128mb 并补监控告警 |

## 二、三类输出缓冲区的机制差异

### 2.1 三类缓冲区的归属差异

很多人把 Redis 的输出缓冲区当成一个整体来看，实际上它按客户端类型分成三本账：普通客户端 `normal`、发布订阅 `pubsub`、主从复制 `slave`。三者的内存归属、释放时机和风险特征完全不同，调参之前必须先分清。

普通客户端缓冲区用于缓存命令执行结果，主要包含协议回复数据 `omem`，正常情况下命令返回后立刻发走，很快回落到零。但一旦客户端用 `MULTI/EXEC` 返回超大列表、大范围的 `LRANGE` 或 `HGETALL`，响应数据在网卡拥塞时会先堆在 `omem` 里。

发布订阅和主从复制缓冲区则不同，它们挂载的是“推送型流量”。`pubsub` 将频道消息不断推给订阅者，主库不关心消费者读得多快；`repl` 缓冲区则保存已写入主库但尚未同步给从库的命令流，一旦从库网络抖动或执行跟不上，`repl` 缓冲区就会持续增长。

### 2.2 发布订阅与监控流陷阱

此外还有一个容易被忽略的成员：`MONITOR` 客户端实际上是作为普通客户端连接的，只是它收到的回复是主库全部执行命令的镜像流。因此排查 `normal` 缓冲区异常时，一定要同时检查是否存在 `cmd=monitor` 的连接，否则你会百思不得其解：明明没执行大查询，`omem` 却一直涨。

| 缓冲区类型 | 对应配置项 | 默认受限策略 | 常见增长原因 | 未控制住的后果 |
|---|---|---|---|---|
| normal 普通客户端 | `client-output-buffer-limit normal` | 默认不限制（0 0 0） | 大结果集、`MONITOR`、网络慢 | 单连接吃光内存引发 OOM |
| slave 从库连接 | `client-output-buffer-limit slave` | `256mb 64mb 60` | 从库网络差、主库写入过快 | 主库强制断开从库并全量同步 |
| pubsub 发布订阅 | `client-output-buffer-limit pubsub` | `32mb 8mb 60` | 消费者处理慢、消息突发 | 订阅者被踢出且积压消息丢失 |
| 复制积压缓冲区 | `client-output-buffer-limit` 不涵盖 | `repl-backlog-size` 默认 1mb | 从库短暂闪断期间写入量大 | 从库重连后触发全量 RDB 同步 |

理解差异之后，原则就很清晰了：`normal` 面向同步请求，可以通过客户端超时与命令规范从根上约束；`slave` 关系到主从断连成本，阈值要结合带宽与全量同步耗时算；`pubsub` 则必须假定消费者随时会变慢，用较紧的软限提前发现、用适中的硬限兜底。

## 三、输出缓冲区参数配置详解

### 3.1 软硬限制的触发顺序

`client-output-buffer-limit` 的语法是 `<class> <hard limit> <soft limit> <soft seconds>`。硬限制一旦超过立刻断连；软限制则是“连续在软限之上超过给定秒数”才断连，两个条件都满足才生效。注意软限是按持续时间累计判断的，并不是瞬时触发。

很多同学疑惑软限和硬限的先后关系，其实标准配置思路是让软限小于硬限：比如 `256mb 64mb 60` 表示队列涨到 64MB 后开始计时，如果 60 秒内没降回 64MB 以下，就立刻踢掉客户端，不管有没有碰到 256MB。这样既给了短时突发的缓冲窗口，又不会把慢消费者留太久。

但我在实际压测里踩过一个坑：把 `pubsub` 软限设成 `8mb`、软秒数设为 `10`，结果一次正常的批量广播持续 12 秒、瞬时积压 12MB，直接误杀了 40 多个健康订阅者。后来在报表频道与实时风控频道分别做了压测，才把软限和软秒数调到既不误杀又能早发现的位置。

### 3.2 配置片段与取值取舍

下面是我目前在线上 8G 至 16G 规格实例使用的核心配置片段，对应业务包含实时消息推送和订单缓存查询：

```conf
# redis.conf 输出缓冲区治理配置片段
maxmemory 12gb
maxmemory-policy volatile-lru

# normal 用紧软限抓大结果集，硬限作为最后防线
client-output-buffer-limit normal 512mb 64mb 30
# slave 兼顾网络抖动窗口与全量同步成本
client-output-buffer-limit slave 1gb 256mb 120
# pubsub 按单频道峰值与消费速率设定
client-output-buffer-limit pubsub 128mb 32mb 60

# 复制积压区扩大，减少抖动触发全量同步
repl-backlog-size 256mb
# 客户端空闲超时，默认 0 容易积攒僵尸连接
timeout 3600
# 保护模式与监控采集连接上限
tcp-keepalive 60
```

至于 `normal` 类要不要开启限制，业内曾有争论：设得太小会把 `KEYS`、`DEBUG` 类运维工具直接踢掉，设得太大又失去保护作用。

我的经验是，生产实例一定要设硬限，通常在 4 倍最大单条响应预估以上，例如业务最大 `MGET` 返回 20MB，就把硬限放到 256MB 至 512MB，同时靠慢日志和客户端超时去治根。

还有一个细节值得强调：Redis 7.0 以后客户端协议升级为 `RESP3`，输出缓冲计算里新增了 `tot-mem` 字段，不再只统计 `omem`。如果你沿用老监控脚本只读取 `omem`，在高版本上会严重低估真实占用，务必在采集脚本里兼容 `tot-mem`、`omem` 和 `oll` 三个字段。

## 四、监控指标采集与告警阈值设计

事故之后，我给自己立了一条铁律：任何缓冲区参数上线前，必须对应配置至少两条监控曲线——内存水位和连接维度占用。只有把问题从“内存总数”下钻到“单连接队列”，才能在用户感知前定位到具体机器和客户端。

### 4.1 三层指标采集体系

第一层是全局指标，主要看 `INFO memory` 中的 `mem_clients_normal`、`mem_clients_slaves` 占 `maxmemory` 的比例，以及 `used_memory` 减去 `used_memory_dataset` 的差值。

这个差值如果长时间超过总配额的 25%，就说明元数据或客户端连接已经异常偏重。

第二层是实例级告警，用 `INFO clients` 里的 `client_recent_max_output_buffer` 和 `client_recent_max_input_buffer`。这两个字段反映最近一个周期内出现过的最大缓冲区峰值，非常适合捕捉“瞬间尖峰但没留痕”的慢消费者，不需要高频轮询每条连接。

第三层才是连接级采集，通过 `CLIENT LIST TYPE normal|pubsub|slave` 统计每个连接的 `omem/tot-mem`、`oll` 和 `cmd`。这一步开销略大，不建议每秒全量扫，通常以 15 秒或 30 秒的周期做聚合，单实例连接数控制在 5000 以内时耗时不到 15ms。

| 监控指标 | 采集方式 | 预警阈值 | 严重阈值 | 建议动作 |
|---|---|---|---|---|
| `mem_clients_normal` 占比 | `INFO memory` | >10% | >20% | 排查大结果集与 MONITOR |
| `mem_clients_slaves` 占比 | `INFO memory` | >8% | >15% | 检查从库延迟与带宽 |
| `client_recent_max_output_buffer` | `INFO clients` | >32mb | >128mb | 定位连接并限流慢消费者 |
| 单连接 `omem` | `CLIENT LIST` | >16mb | >64mb | 记录 `id/name/addr` 并告警 |
| 输出缓冲区拒连次数 | `INFO stats` | 首次出现 | 5 分钟内 >3 | 触发值班应急与降级预案 |

### 4.2 告警规则与压测演练

配合采集，以下 Prometheus 规则是我在 Kubernetes 和虚拟机环境统一使用的告警模板，重点抓“比例型”和“增长型”两类风险，避免单一绝对值在不同规格实例上误报：

```yaml
groups:
  - name: redis-output-buffer.rules
    rules:
      - alert: RedisClientOutputBufferHigh
        expr: |
          (redis_memory_used_bytes - redis_memory_dataset_bytes)
          / redis_config_maxmemory_bytes > 0.25
        for: 3m
        labels: { severity: warning }
        annotations:
          summary: "Redis 客户端缓冲占比过高 {{ $labels.instance }}"
      - alert: RedisReplicaBufferHigh
        expr: redis_memory_clients_slaves_bytes > 512 * 1024 * 1024
        for: 1m
        labels: { severity: critical }
        annotations:
          summary: "从库输出缓冲超过 512MB，可能触发全量同步"
      - alert: RedisPubsubOmemHigh
        expr: max_over_time(redis_client_max_output_buffer_bytes{type="pubsub"}[5m]) > 64 * 1024 * 1024
        for: 2m
        labels: { severity: warning }
```

测试告警规则时，千万别只靠 `curl` 改配置文件然后等业务自然触发。我会在预发环境用脚本持续往测试频道推送 2KB 消息、再以极慢速度消费，制造 50MB 至 80MB 的 `omem` 峰值，验证指标上送、规则触发、告警路由与自动降级脚本整条链路都能跑通。

## 五、慢消费者定位与排查流程

线上告警响起后，排查顺序必须固定，否则越查越乱。我总结的流程是：先看总量确认是不是输出缓冲，再看类型确认账本归属，然后抓连接明细定位具体 IP 和命令，最后才决定是杀连接、调参数还是改业务。

### 5.1 连接级排查脚本实操

为了避免手动解析 `CLIENT LIST` 的文本格式出错，我写了一个轻量 Python 脚本，直接连上目标实例拉取各类型连接，按 `omem` 或 `tot-mem` 排序输出前五大慢消费者，并标出 `cmd` 和 `oll` 队列深度。脚本只依赖 `redis-py`，现场 3 秒就能给出结论。

```python
import redis

def parse_clients(raw: str):
    for ln in raw.splitlines():
        d = {k: v for k, v in (t.split("=", 1) for t in ln.split() if "=" in t)}
        used = int(d.get("tot-mem") or d.get("omem") or 0)
        yield used, int(d.get("oll") or 0), d.get("type"), d.get("addr"), d.get("cmd")

def top_slow(host: str, port: int, limit: int = 5):
    r = redis.Redis(host=host, port=port, socket_timeout=3, decode_responses=True)
    rows = sorted(parse_clients(str(r.execute_command("CLIENT LIST"))), reverse=True)
    for used, oll, ctype, addr, cmd in rows[:limit]:
        print(f"{ctype:7s} {cmd:10s} {addr:22s} buf={used/1048576:6.1f}MB oll={oll}")

if __name__ == "__main__":
    top_slow("10.18.2.11", 6379)
```

### 5.2 安全踢出与流程闭环

拿到候选连接后，再结合 `INFO clients` 的 `blocked_clients` 和 `INFO stats` 的 `rejected_connections` 判断是否出现了被动堆积。如果是网络层面导致消费慢，我通常会看主机网卡的 `tx_dropped` 和容器限速，而不会一上来就怀疑业务代码。

一个很容易忽略的点是：`client kill` 按 IP 或 `ID` 杀连接前，必须确认它是慢消费者而不是核心写入客户端。

为了降低误伤概率，我们在每台业务机的 Redis 客户端连接名里注入了 `app=xxx;env=prod` 的 `CLIENT SETNAME` 标识，这样 `CLIENT LIST` 里一眼就能分清来源。

```bash
# 1. 查看实例级缓冲峰值与各类连接数
redis-cli -h 10.18.2.11 -p 6379 INFO clients | grep -E "connected_clients|max_output|blocked"
# 2. 筛选 pubsub 连接，观察 omem 与 oll
redis-cli -h 10.18.2.11 -p 6379 CLIENT LIST TYPE pubsub
# 3. 按 CLIENT SETNAME 标识查看特定业务连接
redis-cli -h 10.18.2.11 -p 6379 CLIENT LIST TYPE normal | grep "app=report"
# 4. 确认连接名无误后单独踢出指定 id（示例：48211）
redis-cli -h 10.18.2.11 -p 6379 CLIENT KILL ID 48211
# 5. 连续两次采样确认 omem 是否仍在增长
sleep 3 && redis-cli -h 10.18.2.11 -p 6379 INFO memory | grep -E "used_memory_human|clients"
```

如果排查发现是 `MONITOR` 连接或某个临时调试会话，直接踢出即可；如果是核心业务的订阅端或从库，则要先切流或降级，再处理连接，绝不能直接杀掉引发重连风暴。那晚事故后我们加了一条团队规范：生产环境禁止通过 `MONITOR` 做长时间排查，单次执行不超过 30 秒且必须提前通知值班。

```mermaid
flowchart TD
    A[收到内存或延迟告警] --> B{mem_clients 占比 > 20%?}
    B -- 否 --> C[转向 OOM 与淘汰策略排查]
    B -- 是 --> D[检查 INFO memory 区分 normal 与 slave]
    D --> E{slave 占比高?}
    E -- 是 --> F[查主从延迟与带宽, 评估扩大 repl-backlog]
    E -- 否 --> G[执行 CLIENT LIST 定位高 omem 连接]
    G --> H{连接类型与业务归属}
    H -- 临时/MONITOR --> I[直接 CLIENT KILL 并记录审计]
    H -- 订阅慢消费者 --> J[应用侧降级限流后重连]
    H -- 大查询结果集 --> K[拆分 MGET/LRANGE 并限制单次返回条数]
    F --> L[复核缓冲区参数与告警规则]
    I --> L
    J --> L
    K --> L
```

这套流程走顺之后，第二次类似告警仅用 4 分钟就完成定位与隔离，业务侧无感。关键不在于工具多花哨，而在于把 `omem`、`oll` 和连接类型三个信号固化成了肌肉记忆。

## 六、分级治理策略与容量取舍实践

输出缓冲区治理不能只靠 Redis 单方面“扛”或“杀”，线上稳定的做法是按业务重要程度做分级：核心交易链路享受更宽松的缓冲与独立实例，查询和报表类通道则严格收紧限制，允许失败后重试。

### 6.1 内存预算与预留占比

具体到容量规划，我会按 `maxmemory` 预留 20% 给客户端缓冲与碎片，剩下 80% 给业务键值与淘汰空间。

举个实测例子：16GB 内存实例配置 `maxmemory 12gb`，业务数据稳定在 7.2GB，剩余 4.8GB 中约 1.5GB 留给 `repl-backlog-size` 和主从缓冲，2.5GB 留给 `clients_normal` 尖峰，再留 1GB 给 RDB fork 期间的写时复制余量。

有人会问，为什么不在主库把 `client-output-buffer-limit` 全设成 `0 0 0` 让它无限涨？我踩过这个坑：无限涨的代价不是内存慢慢变多，而是在某个瞬间切到 OOM，Redis 开启 `noeviction` 后所有写入直接报错，损失比踢掉几个慢消费者大得多。

限流断连本质上是一种故障隔离，用局部失败换取全局存活。

### 6.2 复制窗口与碎片监控

再看主从复制场景。跨机房复制带宽通常在 200Mbps 左右，峰值写入 30MB/s，如果从库网络抖动 20 秒，积压就会接近 600MB。

这时把 `slave` 软限设成 256MB/120s、硬限 1GB，就比默认 `64mb 60` 宽容得多，同时把 `repl-backlog-size` 调到 256MB，可以把短暂断连后的同步方式从全量 RDB 降级为部分重同步，节省至少 6 分钟恢复时间。

不过放宽参数前一定要做压测验证：连接缓冲占用过大时，内存碎片率 `mem_fragmentation_ratio` 会超过 1.5，反而让 `used_memory_rss` 远高于逻辑内存，触发宿主机 OOM Killer。

因此每次调整上限，我都会在压测环境观察 `used_memory_rss`、`mem_fragmentation_ratio` 和 `INFO stats` 中的 `evicted_keys` 三项是否同时恶化。

| 业务分级 | 实例规格 | normal 限制 | pubsub 限制 | 预留缓冲占比 | 降级策略 |
|---|---|---|---|---|---|
| 核心交易 | 16GB 独享 | 512mb 64mb 30 | 128mb 32mb 60 | 20% | 拒绝报表并发、保护写入 |
| 订单查询 | 8GB 独享 | 256mb 32mb 15 | 64mb 16mb 30 | 15% | 关闭慢查询扫描与 MONITOR |
| 实时推送 | 8GB 独享 | 128mb 32mb 15 | 64mb 16mb 45 | 25% | 慢订阅断连并丢弃旧消息 |
| 报表统计 | 4GB 共享 | 64mb 16mb 10 | 不承载 pubsub | 10% | 只允许只读副本访问 |

容量取舍的核心，是承认没有任何参数能同时做到零断连和零 OOM。我们能做的是给每一类流量设定明确的淘汰顺序：先限流，再踢慢连接，最后才触发内存淘汰和主从切换，且每一步都有对应的指标确认。

## 七、六个高频坑与线上应急手册

### 7.1 六类高频坑对照表

过去一年里，我们在不同团队中间推行这套治理方案，发现大家踩的坑惊人地一致。下面这六个高频坑几乎占了输出缓冲故障的九成，我按排查频率从高到低列出，并在表后补上应急动作。

| 序号 | 高频坑 | 典型现象 | 根因解析 | 规避与修复办法 |
|---|---|---|---|---|
| 1 | 只改 `normal` 忽略 `pubsub` | 内存仍飙高、日志报订阅断连 | `pubsub` 有独立限流配置 | 两类限制分开调，覆盖分频道压测 |
| 2 | `MONITOR` 遗留长连接 | 无大查询却持续涨 `omem` | 监控脚本复用了普通连接类型 | 禁用长期 MONITOR，用 `CLIENT NAME` 识别 |
| 3 | 把软限设得比硬限还大 | 缓冲撞硬限秒断，无预警窗口 | 误解软限为累计总量而非持续时长 | 保持软限约为硬限的 1/4 至 1/2 |
| 4 | 忽略 `RESP3` 的 `tot-mem` | 老采集脚本漏记一半占用 | Redis 7+ 新增字段未纳入统计 | 采集优先读 `tot-mem` 再回退 `omem` |
| 5 | 直接 `CLIENT KILL` 全 IP | 引发应用重连雪崩 | 慢消费者与正常客户端混部同机 | 按连接 ID 精准踢出并加退避重连 |
| 6 | 放宽 `slave` 却不调积压区 | 断连后仍走全量同步 | `repl-backlog-size` 默认仅 1MB | 同步扩大 `repl-backlog-size` 至 256MB |

### 7.2 应急停损与审计归档

应急操作还要有明确的停损顺序。一旦 `mem_clients_slaves` 或 `mem_clients_normal` 占比突破 25%，第一步不是重启，而是关闭上游大查询或发布流量；第二步通过脚本导出高占用连接清单；第三步按连接 ID 逐一清理；第四步核对复制状态后恢复流量。

如果需要事后做审计报表，可以把每次慢消费者事件写入运维库，用 SQL 统计高频故障业务与平均恢复时长。下面是我维护的一张简化审计查询，用来判断某个应用是否需要拆实例：

```sql
SELECT app_name,
       COUNT(*) AS incident_cnt,
       ROUND(AVG(recovered_at - detected_at), 1) AS avg_recover_sec,
       SUM(peak_omem_mb) AS total_peak_mb,
       GROUP_CONCAT(DISTINCT cmd_type) AS hot_cmds
FROM redis_buffer_incidents
WHERE occurred_at >= NOW() - INTERVAL 30 DAY
  AND severity IN ('warning', 'critical')
GROUP BY app_name
ORDER BY total_peak_mb DESC
LIMIT 10;
```

把每次处置结果归档成结构化事件也很重要，方便平台侧统一看板。下面是一条实际上报到日志平台的 JSON 事件样本，字段已经精简到最适合检索的几项：

```json
{
  "event": "redis_output_buffer_spike",
  "cluster": "order-cache-prod",
  "instance": "10.18.2.11:6379",
  "client_type": "pubsub",
  "client_id": 48211,
  "client_name": "app=push-gateway",
  "omem_mb": 842.6,
  "oll": 1284,
  "soft_limit": "128mb 32mb 60",
  "action": "rate_limit_then_kill",
  "cost_seconds": 48
}
```

## 八、上线前检查清单与长期观测

### 8.1 发布前准入门禁表

缓冲区调优不是一次性项目，每次实例扩容、Redis 大版本升级或者业务新增订阅频道，都需要把参数重新过一遍。为了避免依赖个人记忆，我们团队把下面这张上线前检查清单放进了发布流水线，缺一项就不允许变更生效。

| 检查项 | 验收标准 | 验证方式 | 责任角色 |
|---|---|---|---|
| 三类缓冲限制均已显式配置 | 不存在 `0 0 0` 的裸奔项 | 启动参数与配置 diff 检查 | 运维 |
| 软限与硬限比例合理 | 软限为硬限 1/4 至 1/2 | 审阅 `redis.conf` 并压测 | 架构 |
| 缓冲内存预留充足 | 非数据内存占比 ≤ 20% | 容量报告与 RSS 实测 | 运维 |
| 监控覆盖连接级峰值 | `CLIENT LIST` 采集周期 ≤ 30s | 告警演练验证 | SRE |
| 慢消费者自动隔离生效 | 超阈值 3 分钟内完成降级 | 预发注入慢消费者演练 | 开发 |
| 复制积压区与缓冲匹配 | `repl-backlog-size` ≥ 128MB | 主从断网恢复验证 | 运维 |

### 8.2 两周基线观测重点

上线之后，我建议至少连续观察两周的基线数据，重点盯三个指标：`client_recent_max_output_buffer` 的周峰值是否稳步抬升、`rejected_connections` 是否异常归零或暴涨、以及 `INFO stats` 中因为缓冲超限断连的次数。

只有基线清楚了，后续再遇到突发流量，你才能一眼分辨是容量天花板到了，还是某个业务客户端出了 bug。

最后留一句我自己的经验总结：Redis 输出缓冲区治理的胜负手不在参数调得多激进，而在于你是否能把“连接慢”翻译成“队列涨”，再把“队列涨”翻译成“提前限流”。把这三者串成可观测、可回滚的闭环，哪怕半夜再来一次订阅端卡顿，你也能在十分钟内从容收场。
