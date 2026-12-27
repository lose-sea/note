# Redis 读写分离踩坑实战：主从复制延迟与脏读治理

> 订单支付成功后立刻跳转到详情页，用户却看到“待支付”；大促晚高峰后台报表刚改完库存配置，运营刷新三次看到三种旧值。我们把读流量切到 Redis 从库的第一周，线上工单涨了四倍。问题并不在 Redis 本身，而是主从异步复制的几十毫秒窗口，以及业务把所有读请求一刀切路由到了从库。

这篇文章复盘我们在电商交易、配置中心与 Feed 流三个业务线落地 Redis 读写分离的全过程。我会拆解主从复制延迟放大的真实机理，给出可落地的诊断脚本、参数基线、客户端路由代码与压测对照数据，帮助你在扩容读 QPS 的同时，不再被脏读和全量重同步拖垮。

## 一、读写分离上线后为何频发脏读

### 1.1 一次支付回跳工单的复盘

去年双十一前，我们把商品和订单缓存从单主切换为一主三从架构，主库只接写请求，三个从库分担每秒 6.4 万的读流量。上线当晚 20:15，客服群连续弹出 17 条用户截图：支付宝已经扣款成功，跳回订单页却仍提示“支付中”。

拉取链路日志后，我们看到了标准的时间轴错位。支付回调在 `20:15:02.110` 写入主库 `order:status:90812 = PAID`，返回前端成功跳转；前端在 `20:15:02.138` 发起查询，负载均衡选中了跨可用区的从库 B。

当时从库 B 正在处理一次慢查询和后台 AOF 重写，复制延迟短暂飙升到了 180 ms。前端拿到的是 `20:15:02.110` 之前的快照 `UNPAID`，用户以为扣款失败又点了一次支付。

### 1.2 三类被忽视的读写失配场景

很多团队以为“延迟平时只有 1 ms，用户根本感知不到”，但线上故障从来发生在 P99 尖刺而不是平均值。总结下来，读写分离最容易踩中三类场景。

第一类是 **写后立即读（Read-Your-Writes）**，典型如登录写会话、支付更新状态、改完资料立刻刷新。哪怕主从延迟只有 20 ms，只要客户端重连或网关跳转速度足够快，就一定会撞上旧值。

第二类是 **状态机条件更新**，比如先读库存或优惠券状态，再决定是否放行后续流程。如果读到旧快照，业务可能重复发券、重复触发通知，造成真实的资损。

第三类是 **跨从库回退读**，用户连续刷新两次页面，第一次命中已同步的从库 A，第二次命中落后的从库 C，界面状态来回横跳。这种“状态倒退”比单纯延迟更容易引发用户恐慌和工单升级。

| 场景类别 | 典型业务链路 | 延迟容忍阈值 | 读到旧值的直接后果 | 推荐路由去向 |
| --- | --- | --- | --- | --- |
| 强一致写后读 | 支付状态、登录态、余额校验 | 0 ms | 重复支付、登录失效、校验绕过 | 强制走主库 |
| 会话级单调读 | 资料修改回显、工单状态更新 | < 50 ms（不回退） | 界面状态反复横跳 | 粘性主读窗口 |
| 弱一致展示读 | 商品详情、榜单、社区评论 | 100 ms～3 s | 短暂显示旧热度或旧标题 | 随机读从库 |
| 离线统计扫描 | 后台汇总、缓存巡检、导出 | 5 s～30 s | 统计口径轻微滞后 | 专用分析从库 |

## 二、主从复制链路与延迟放大机理

### 2.1 从写主库到从库可见的时序

Redis 主从复制默认是 **异步非阻塞** 的。主库执行完写命令并把结果返回客户端后，才会异步把命令字节流写入从库对应的输出缓冲区，再经内核 TCP 协议栈发往从库，最后由从库主线程解析执行。

只要这条链路上的任意一环出现排队，主从偏移量 `master_repl_offset` 和 `slave_repl_offset` 就会拉开差距。下面是我们梳理的完整复制与脏读时序图。

```mermaid
sequenceDiagram
    participant C as 业务客户端
    participant M as Redis 主库
    participant N as 网络与缓冲区
    participant S as Redis 从库
    C->>M: SET order:90812 PAID
    M-->>C: OK (此时尚未同步完)
    M-)N: 异步写入 client-output-buffer
    C->>S: GET order:90812 (28ms 后)
    S-->>C: UNPAID (命中旧快照/脏读)
    N-)S: 投递命令流并执行
    Note over S: 延迟窗口结束后状态才一致
```

从图里可以直观看出一个残酷事实：客户端收到 `OK` 的那一刻，数据甚至还没有离开主库的用户态缓冲。任何基于“等 5 ms 再读从库”的经验主义写法，在抖动面前都只是赌概率。

### 2.2 四大延迟放大元凶

我们在压测和线上抓包中确认，日常 1 ms 的复制延迟之所以会突然跳到 500 ms 甚至数秒，通常不是带宽真的打满了，而是以下四类因素叠加。

一是 **主库大 Key 写入与批量删除**。一次 `HSET` 写入几十 KB 或一次 `DEL` 释放包含 50 万成员的 Set，主库虽然只返回一次响应，但同步命令流或阻塞主线程的耗时会被原样传递到每一台从库，甚至让从库单核瞬间打满。

二是 **从库自身执行慢查询或 RDB/AOF 阻塞**。很多团队在从库上放任 `KEYS *`、大范围 `HGETALL` 或 `ZRANGE`，导致从库主线程无暇处理主库发来的复制流，延迟迅速堆积成“虚假网络拥塞”。

三是 **跨可用区抖动与复制积压区溢出**。跨 AZ 专线哪怕只抖动 2 秒，如果主库写 QPS 高达 3 万，每秒产生 15 MB 复制流量，默认的 `repl-backlog-size 1mb` 不到 0.1 秒就会被写穿，重连后直接退化为 **全量重同步（Full Resync）**。

四是 **高并发下 TCP 与输出缓冲区限流**。当 `client-output-buffer-limit replica` 配得过小，网络抖动稍久主库就会主动断开从库连接，重连后又触发新一轮全量 RDB 传输，形成“断线—全量—再满—再断线”的死循环。

### 2.3 全量重同步为什么会引发雪崩

全量重同步的杀伤力远大于普通延迟。主库需要 `fork()` 子进程生成 RDB 快照，写时复制（COW）会吃掉额外内存，高写入场景下内存占用甚至直接翻倍触发 OOM。

RDB 传完后，从库还必须清空旧数据并加载新快照。在这几秒到几十秒内，如果运维没有隔离该从库的读流量，所有落到这台从库的请求要么直接报错 `LOADING Redis is loading the dataset in memory`，要么全量超时并把重试风暴甩回主库和数据库。

## 三、复制延迟与脏读的定量诊断

### 3.1 五分钟摸清现场的基线命令

排查读写分离问题时，我习惯先在主库和每台从库同时抓三组指标：复制偏移量、缓冲区占用和网络往返延迟。不要只看 `master_last_io_seconds_ago`，那个字段只代表心跳多久没来，并不反映复制流滞后了多少字节。

下面这组命令可以在不打扰线上业务的前提下，快速拿到主从同步健康快照。

```bash
# 1. 主库查看角色、全局偏移量与从库实时 lag
redis-cli -h 10.0.1.10 -p 6379 INFO replication | grep -E "role|connected_slaves|master_repl_offset|slave[0-9]"

# 2. 检查全量与部分重同步计数，判断是否发生雪崩
redis-cli -h 10.0.1.10 -p 6379 INFO stats | grep -E "sync_full|sync_partial_ok|sync_partial_err"

# 3. 检查复制缓冲区是否接近上限，以及是否存在慢查询
redis-cli -h 10.0.1.10 -p 6379 INFO memory | grep -E "used_memory_human|mem_replication_backlog"
redis-cli -h 10.0.1.10 -p 6379 SLOWLOG GET 10

# 4. 采样从库与主库之间的应用层延迟抖动
redis-cli -h 10.0.1.11 -p 6379 --latency -i 1
```

阅读输出时要盯住两个隐藏细节。第一，`sync_partial_err` 只要不为 0 且持续增长，就说明 `repl-backlog-size` 太小，网络闪断一定会退化为全量同步。第二，从库 `lag` 默认只在每秒心跳时更新，对于毫秒级脏读排查不够细，必须结合字节偏移差和写速率换算。

### 3.2 偏移差换算延迟脚本

为了在晚高峰定位到底是哪台从库拖后腿，我们写了一个轻量采样脚本，每秒拉取一次主从 `INFO replication` 并计算偏移差与预估时间延迟。它只依赖 `redis-py`，放在跳板机上就能直接跑。

```python
import time, redis

m = redis.Redis(host="10.0.1.10", socket_timeout=1)
slaves = {
    "s1": redis.Redis(host="10.0.1.11", socket_timeout=1),
    "s2": redis.Redis(host="10.0.1.12", socket_timeout=1),
}
p_off = m.info("replication")["master_repl_offset"]
p_ts = time.monotonic()

for _ in range(5):
    time.sleep(1.0)
    ts = time.monotonic()
    m_off = m.info("replication")["master_repl_offset"]
    bps = max((m_off - p_off) / (ts - p_ts), 1.0)
    p_off, p_ts = m_off, ts
    for k, c in slaves.items():
        s = c.info("replication")
        diff = m_off - s["slave_repl_offset"]
        print(f"{k}: diff={diff}B lag={diff/bps*1000:.1f}ms {s['master_link_status']}")
```

这里有一个工程细节值得提醒：如果当前主库写入速率突然掉零（例如低峰期），`diff` 仍为正数时，`bps` 接近 0 会把估算延迟放大失真。线上采集脚本建议叠加一个滑动 10 秒平均写速率，或者直接在业务侧定期写一个 `repl:probe:ts` 毫秒时间戳 Key，从库直接读回计算端到端差值。

### 3.3 区分复制慢与消费慢

诊断时最容易走弯路的地方，是看到 `est_lag` 飙升就急着查网络和主库。其实我们线上超过一半的延迟告警，根因都在从库自身。

快速甄别的方法很简单：在延迟尖刺期间同时查看主库 `client_list` 里从库连接的 `omem`（输出缓冲占用），以及从库自身的 CPU 使用率和 `instantaneous_ops_per_sec`。如果主库 `omem` 接近 0 而从库 CPU 已经跑到 95% 以上，说明瓶颈是从库单线程消化慢；反之如果主库 `omem` 持续膨胀到几十 MB，则是网络带宽或跨机房 RTT 出了问题。

## 四、服务端参数调优与防积压策略

### 4.1 复制积压区与输出缓冲区怎么算

调优服务端参数最忌拍脑袋抄网上的“万能配置”，一定要拿自己的峰值写入字节速率乘以容忍断线时长来算账。假设晚高峰主库峰值复制流量是 25 MB/s，你希望机房网络闪断 15 秒内重连都能走 **部分重同步（PSYNC2）**，那安全下限至少是 `25 MB/s × 15 s × 2（冗余系数）= 750 MB`。

我们最终在内存为 64 GB 的主库上给了 512 MB～1 GB 的积压缓冲，同时拉高了从库输出缓冲区阈值。下面是一份经过生产验证的核心参数基线。

```text
# 复制积压环形缓冲区：建议峰值写速率(MB/s) * 容忍断线秒数 * 2
repl-backlog-size 512mb
repl-backlog-ttl 3600

# 从库输出缓冲区：硬上限 2gb，持续 60 秒超过 512mb 才断开
client-output-buffer-limit replica 2gb 512mb 60

# 开启无盘复制，避免全量同步期间主库磁盘 IO 被 RDB 打爆
repl-diskless-sync yes
repl-diskless-sync-delay 5

# 断线或正在全量同步时，从库直接返回错误而非吐出陈旧数据
replica-serve-stale-data no

# 降低主从空闲心跳盲区，避免瞬断迟迟未被感知
repl-ping-replica-period 5
repl-timeout 60
```

这里重点解释一下 `replica-serve-stale-data no` 的取舍。默认值为 `yes`，意味着主从断开后从库依然乐呵呵地返回几分钟甚至几小时前的旧数据。对于缓存穿透保护要求极高的弱一致场景可以保留 `yes`，但在大多数混合读场景里，我更倾向于设成 `no`，让代理层或客户端感知错误后快速降级或摘除该从库，而不是静默返回脏数据。

### 4.2 关键参数默认值与生产推荐对照

为了方便团队评审和上线前核对，我把七个最容易引发事故的复制参数整理成了对照表，每一项都标注了调错后的典型副作用。

| 参数名称 | Redis 默认值 | 生产推荐值 | 调错后的典型副作用 |
| --- | --- | --- | --- |
| `repl-backlog-size` | `1mb` | `256mb`～`1gb` | 瞬断 0.1 秒即触发全量重同步 |
| `client-output-buffer-limit replica` | `256mb 64mb 60` | `2gb 512mb 60` | 同步稍有抖动即断开陷入死循环 |
| `repl-diskless-sync` | `yes`（7.x）/ `no`（旧版） | `yes` | 磁盘 IO 被 RDB 拖垮导致主库延迟 |
| `replica-serve-stale-data` | `yes` | `no`（核心库） | 断链后持续吐出严重过期数据 |
| `min-replicas-to-write` | `0` | `1`（视可用性） | 脑裂期间旧主继续接收孤立写入 |
| `min-replicas-max-lag` | `10` | `3`～`5` | 全部从库严重落后时主库无感知 |
| `repl-ping-replica-period` | `10` | `5` | 故障检测过慢，长尾超时放大 |

### 4.3 从库持久化的物理分层

还有一个常被争论的问题：从库究竟要不要开 RDB/AOF？如果从库只承担只读加速、不参与高可用晋升主库，关掉从库 RDB/AOF 确实能彻底消除 `bgsave` 和 `bgrewriteaof` 带来的主线程抖动。

但如果从库也配了 Sentinel 或 Cluster 自动 failover，关掉持久化就意味着主库挂掉后，刚升上去的新主重启时数据会全部丢失。我们折中的做法是 **物理分层**：同一主库下挂 2 台开持久化、权重更高的候选主从库，另挂 2 台关持久化、只做读扩展并设 `replica-priority 0` 的纯读从库，这样既保住了读延迟稳定，又不牺牲容灾能力。

## 五、客户端读写路由与一致性分层

### 5.1 不要把读写分离压在单点代理上

服务端把延迟压到了 5 ms 以内，业务仍然可能撞上脏读。根本原因在于：只要复制协议还是异步的，延迟就只能逼近 0，永远不可能真正等于 0。想彻底治本，必须在客户端或接入层引入 **一致性分层路由**。

我们先看一段 Sentinel 配合连接池的典型配置，明确主库与纯读从库的健康摘除边界，避免异常从库继续接收业务读请求。

```yaml
redis:
  mode: sentinel
  master_name: mymaster
  sentinels:
    - host: 10.0.1.21
      port: 26379
    - host: 10.0.1.22
      port: 26379
  rw_split:
    read_policy: prefer_replica
    max_replica_lag_ms: 200
    sticky_master_ttl_sec: 3
    fallback_to_master_on_error: true
  pool:
    max_connections: 64
    socket_timeout_ms: 150
    socket_connect_timeout_ms: 200
```

这份配置里有两个细节非常关键。第一，`max_replica_lag_ms: 200` 配合探活线程，一旦某台从库延迟超阈值，立刻将其移出读候选池，流量暂切回健康从库或主库。第二，`socket_timeout_ms` 必须显式收紧到 150 ms，防止个别假死从库拖慢整个应用线程池。

### 5.2 写后短窗口粘性主读

在三种常用强一致读方案里——全走主库、每次写带 `WAIT`、写后粘性主读——我们实际线上采用最多的是 **写后粘性主读**。思路非常简单：某个用户或订单在写操作成功后，往本地线程上下文或轻量的路由标记里记录一个 `3 秒` 的过期窗口；在这 3 秒内，同一实体的读请求直接路由回主库。

3 秒后，主从复制大概率早已追平，后续读流量重新平滑落回从库。下面是我们线上使用的简化版路由器核心实现。

```python
import time, redis

class RWRouter:
    def __init__(self, m, s, ttl=3.0):
        self.m, self.s, self.ttl = m, s, ttl
        self.sticky = {}

    def write(self, eid, key, val, wait=0):
        self.m.set(key, val)
        if wait and self.m.execute_command("WAIT", wait, 100) >= wait:
            return
        self.sticky[eid] = time.monotonic() + self.ttl

    def read(self, eid, key, strong=False):
        if strong or self.sticky.get(eid, 0) > time.monotonic():
            return self.m.get(key)
        try:
            return self.s.get(key)
        except redis.RedisError:
            return self.m.get(key)
```

生产环境多实例部署时，不要只存进程内字典，否则下一次请求落到另一台 Pod 上就失效了。更稳妥的做法是：把 `sticky_until` 放进用户 JWT/Cookie 头、网关会话，或者由前端跳转 URL 携带一个 `r=m` 标记位，只在刚完成写操作的 1～2 次页面跳转里穿透到主库。

### 5.3 版本号拦截旧快照覆写

除了路由到主库，针对异步消息触发的回查或定时对账任务，我们还加了一层 **单调版本号** 兜底。每次状态变更都在主库通过 Lua 脚本原子递增版本字段 `ver`，消费端拿到从库读出的结果时，如果版本号小于消息体自带的期望版本，就直接触发回源主库重试。

```lua
-- KEYS[1]: 状态哈希 key，ARGV[1]: 新状态，ARGV[2]: 新版本号
local cur_ver = tonumber(redis.call("HGET", KEYS[1], "ver") or "0")
local new_ver = tonumber(ARGV[2])
if new_ver <= cur_ver then
    return 0
end
redis.call("HSET", KEYS[1], "status", ARGV[1], "ver", new_ver)
redis.call("EXPIRE", KEYS[1], 86400)
return 1
```

这段脚本解决了“旧事件乱序抵达”和“从库短暂落后”双重问题。哪怕下游偶尔误读了从库，只要对比版本号就能立刻察觉数据不够新，而不是傻傻地把订单从 `PAID` 覆盖回 `UNPAID`。

### 5.4 接口级一致性策略配置表

不要把路由判断硬编码散落在几十个业务 Service 里。我们抽了一张声明式策略 JSON，随配置中心热更新，发版前就能评审每个核心接口的一致性级别和异常降级动作。

```json
{
  "routes": {
    "order.detail.after_pay": {
      "level": "strong",
      "target": "master",
      "on_error": "fail_fast"
    },
    "user.profile.get": {
      "level": "session_monotonic",
      "target": "sticky_master_3s",
      "on_error": "fallback_master"
    },
    "catalog.item.detail": {
      "level": "eventual",
      "target": "replica_pool",
      "max_lag_ms": 200,
      "on_error": "fallback_db_limited"
    }
  }
}
```

把四种常见一致性方案放在一张表里对比，方便你在架构评审时做量化取舍，而不是一味追求所谓“强一致”。

| 治理方案 | 一致性保证 | 读 QPS 分流收益 | 额外延迟开销 | 改造与运维成本 |
| --- | --- | --- | --- | --- |
| 全部读写走主库 | 强一致 | 无（0%） | 0 ms | 最低，但扩容受限于单主 |
| 写操作附带 `WAIT 1 100` | 近似同步复制 | 高（85%+） | +2～100 ms | 低，但抖动会拖慢写接口 |
| 写后粘性主读（3s 窗口） | 会话级读己之写 | 较高（75%～85%） | 写后 0 ms，读无感 | 中，需跨实例传递标记 |
| Lua 版本号校验 + 回源 | 防乱序与旧值 | 高（85%+） | 命中旧值时多 1 RTT | 中，需改造数据模型 |

## 六、压测与演练验证延迟治理效果

### 6.1 注入网络抖动做演练

很多团队做完参数调优就以为万事大吉，直到下一次机房光线被挖断才发现 `repl-backlog-size` 根本不够用。我们在预发环境搭建了与生产同规格的一主两从拓扑，直接用 Linux `tc netem` 给从库网卡注入延迟和丢包，同时用压测工具模拟真实读写比例。

```bash
# 1. 给从库网卡注入 60ms±20ms 抖动与 1% 丢包，观察偏移差与脏读率
sudo tc qdisc add dev eth0 root netem delay 60ms 20ms loss 1%

# 2. 在主库持续产生混合写入压测（约 2.5 万写 QPS）
redis-benchmark -h 10.0.1.10 -p 6379 -t set -n 1000000 -d 512 -c 100 -r 500000

# 3. 演练 30 秒瞬断后恢复，验证是否走 partial resync
sudo tc qdisc change dev eth0 root netem loss 100%
sleep 5
sudo tc qdisc del dev eth0 root

# 4. 核对主库是否出现新的全量同步计数
redis-cli -h 10.0.1.10 -p 6379 INFO stats | grep sync_
```

演练中要特别留意一个现象：注入 100% 丢包 5 秒后撤掉规则，如果 `sync_partial_ok` 加 1 而 `sync_full` 不变，说明你的积压缓冲区和输出缓冲上限经受住了考验；一旦 `sync_full` 跳涨，立刻回头按峰值写入字节重算 `repl-backlog-size`。

### 6.2 调优前后的核心压测数据对比

我们在 8 核 64 GB 规格节点、2.5 万写 QPS + 6.0 万读 QPS 的复合流量下，完整跑了三轮各 10 分钟的故障演练，前后数据差异非常明显。

| 监控指标 | 治理前（默认配置+盲切从库） | 治理后（调优+分层路由） | 变化幅度 |
| --- | --- | --- | --- |
| 正常态 P99 复制延迟 | 18 ms | 4.2 ms | 下降 76.7% |
| 60ms 抖动下脏读报错率 | 3.42% | 0.02% | 下降 99.4% |
| 5 秒闪断后全量重同步次数 | 2 次（触发雪崩） | 0 次（全走部分重同步） | 清零 |
| 主库 `used_memory` 峰值 | 41.2 GB（含 COW） | 24.8 GB | 下降 39.8% |
| 订单支付回跳状态异常工单 | 17 单/晚高峰 | 0 单 | 清零 |

注意治理后主库 CPU 相比盲切从库略微升高了约 6%，因为粘性主读把大约 12% 的热点写后读留在了主库。这个代价非常划算：用 6% 的主库余量换掉了几乎全部脏读故障，远比后期不断补锅和人工对账便宜得多。

## 七、六个高频坑与排查定位方法

在三个业务线的落地过程中，几乎所有翻车都可以归结到下面六个高频坑里。这里按“症状—根因—修正动作”列成一张速查表，方便你上线后对着排查。

| 编号 | 高频坑点 | 典型线上症状 | 真实根因 | 正确修正动作 |
| --- | --- | --- | --- | --- |
| 1 | 跨机房盲目读就近从库 | 跨 AZ 调用偶发大面积脏读 | 未区分读写延迟预算，跨城专线抖动放大滞后 | 强一致读强制回主，跨 AZ 从库仅接容灾或离线读 |
| 2 | 默认 `1mb` 复制积压区 | 机房闪断 1 秒后全集群卡死 | 积压区被瞬间写穿，重连全部退化为全量 RDB | 按峰值写速率 × 容忍断线秒数 × 2 配置到 512MB+ |
| 3 | 从库混跑重型管理查询 | 业务没涨流量但复制延迟飙升 | 运营脚本执行 `KEYS *` 或大 `HGETALL` 阻塞从库主线程 | 禁用高危命令，导出扫描切到专用隔离从库 |
| 4 | 写后直接 `WAIT` 无降级 | 抖动期写接口 P99 突然破秒 | `WAIT` 阻塞主库客户端连接直到超时 | 控制 `WAIT` 超时在 50～100ms，失败自动退化为粘性主读 |
| 5 | 从库开启过期键淘汰错觉 | 读到“明明过期却还在”的旧值 | Redis 从库不主动删过期键，等主库发 `DEL`（3.2+ 会过滤） | 升级到 5.0+ 版本，核心校验不依赖键是否存在作状态判断 |
| 6 | 忘配 `replica-serve-stale-data no` | 主从断开数小时仍返回正常 200 | 默认配置允许断链从库继续吐出历史快照 | 核心库设为 `no`，并配合连接池错误自动摘除机制 |

关于第 5 个坑多补一句：很多人测试时觉得“给 Key 设了 TTL 就高枕无忧”，其实如果是旧版 Redis 或者业务误把主从时间差当成严格定时触发器，依然可能出现状态错位。**业务层绝对不要依赖 Redis 键自然过期来保证强一致状态流转**。

## 八、上线前检查清单与监控告警

### 8.1 核心监控告警规则配置

监控如果只盯着主库内存和连接数，读写分离出事时往往已经用户投诉半小时了。我们把复制延迟、偏移差和全量重同步单独抽成了三条核心告警规则，阈值都经过线上降噪。

```yaml
groups:
  - name: redis-rw-split
    rules:
      - alert: RedisReplicaLagHigh
        expr: redis_master_repl_offset - on(instance) group_left redis_connected_slave_offset_bytes > 52428800
        for: 30s
        labels: { severity: warning }
        annotations: { summary: "从库复制积压超 50MB" }
      - alert: RedisFullResyncSpike
        expr: increase(redis_sync_full_total[5m]) > 0
        for: 10s
        labels: { severity: critical }
        annotations: { summary: "发生全量重同步" }
      - alert: RedisReplicaDown
        expr: redis_master_link_up == 0
        for: 15s
        labels: { severity: critical }
        annotations: { summary: "从库复制链路中断" }
```

如果使用了 `redis_exporter`，建议额外在业务侧上报一个轻量级指标 `redis_probe_lag_ms`（主库每 500 ms 写时间戳，各从库读回作差），这样告警面板能直接看到真实的毫秒级端到端延迟曲线。

### 8.2 上线前检查清单

每次把新的业务库切换为读写分离架构前，我都会让研发和 DBA 一起逐项勾完下面这张清单。任何一项标红都不允许直接放全量流量，先灰度 5% 观察过一个晚高峰再扩。

| 检查维度 | 检查项说明 | 通过标准 | 状态 |
| --- | --- | --- | --- |
| 接口分级 | 核心写后读、余额、支付、登录态是否已标为 `strong` | 100% 强制走主库 | [ ] |
| 粘性窗口 | 资料变更、状态跳转是否配置粘性主读标记 | 覆盖 3 秒跨实例窗口 | [ ] |
| 积压容量 | `repl-backlog-size` 是否满足峰值 15 秒闪断 | ≥ 峰值 MB/s × 30 | [ ] |
| 输出缓冲 | `client-output-buffer-limit replica` 是否调大 | ≥ 2GB / 512MB / 60s | [ ] |
| 断链策略 | `replica-serve-stale-data` 是否与业务对齐 | 核心业务为 `no` | [ ] |
| 无盘复制 | 主库是否启用 `repl-diskless-sync yes` | 避免 RDB 写盘抖动 | [ ] |
| 命令管控 | 从库是否禁用 `KEYS`、无限制 `SCAN`/`HGETALL` | `rename-command` 生效 | [ ] |
| 故障摘除 | 客户端/代理层是否按延迟自动剔除慢从库 | 阈值 ≤ 200ms 且可回主 | [ ] |
| 演练验收 | 预发是否做过 `tc netem` 瞬断演练 | `sync_full` 保持为 0 | [ ] |
| 告警闭环 | 延迟、偏移差、全量同步、链路断开告警是否就绪 | 演练触发可送达值班群 | [ ] |

读写分离从来不是“加两台从库改个连接串”那么轻松。想清楚哪些数据允许迟到、给足缓冲扛住瞬断、用分级路由和版本号兜住底线，你才能既享受到从库扩容带来的吞吐红利，又在晚高峰睡得安稳。
