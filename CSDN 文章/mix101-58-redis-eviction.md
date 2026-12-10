# Redis 过期策略与内存回收实战

> 线上缓存实例内存吃满，一周内命中率从 94% 滑到 62%，接口 P99 从 80ms 涨到 1.3 秒。
> 监控上 `evicted_keys` 每秒在涨，`expired_keys` 却几乎不动，大家的第一个反应都是「加内存」。
> 这篇我把两年里在过期、淘汰、碎片、雪崩这四件事上踩过的坑和最终落地的参数完整写出来。
> 先给结论：淘汰策略选错，比内存不够更伤人，而且加内存根本解决不了它。

## 一、从一次命中率跌到 62% 说起

### 1.1 故障是怎么被发现的

那次是大促前的全链路压测，21:07 命中率曲线断崖下跌，从 94% 到 78%，两分钟后稳在 62%。

同时 `INFO memory` 的 `used_memory` 顶在 `maxmemory` 上一动不动，`INFO stats` 里 `evicted_keys` 每分钟涨 46 万。

我一开始怀疑键量暴涨，核对后发现 key 数只涨了 8%，`used_memory_dataset` 也基本平稳。

第二个怀疑是 TTL 集中失效，但 `expired_keys` 速率是平的，说明过期不是主因，最后锁定在淘汰上。

这个集群是商品详情缓存，5000 个热点 key 承担 92% 的请求，长尾 300 万 key，策略是 `allkeys-lru`。

而 `maxmemory-samples` 还停在默认的 5，也就是说每次内存吃紧，它都在用 5 个随机样本挑「最旧」的键扔出去。

长尾分布里，「旧」完全不代表「冷」。结果就是热点被随机抹掉，回源放大，DB 压力上来，应用变慢。

### 1.2 现场采集到的三组数字

我把当时面板上的数字记了下来，这张表后来成了我们排查同类问题的模板。

| 指标 | 故障前 | 故障时 | 经验阈值 |
| --- | --- | --- | --- |
| 命中率 | 94% | 62% | 低于 85% 告警 |
| `evicted_keys`（每分钟） | 120 | 465000 | 超过 key 总量 0.1%/分钟 |
| `expired_keys`（每分钟） | 8200 | 8100 | 与写入速率大致匹配 |
| `used_memory / maxmemory` | 71% | 100% | 长期高于 85% 需扩容 |
| `mem_fragmentation_ratio` | 1.12 | 1.09 | 1.0 到 1.5 属正常 |

五组数一排在眼前，结论很清楚：内存是真满、淘汰是主因、碎片完全没问题。

所以那一次的正确动作不是加内存，而是先把策略从 `allkeys-lru` 换成 `allkeys-lfu`，再调采样精度。

### 1.3 我的排查顺序

顺序很重要，顺序错了会浪费几个小时去查一个根本不存在的问题。我固定走这五步：

1. 看 `mem_fragmentation_ratio`，先排除碎片造成的「假涨」
2. 比 `evicted_keys` 与 `expired_keys` 的速率，判断是淘汰还是过期
3. 用 `MEMORY USAGE` 抽 20 个大 key，估真实单键开销
4. 用 `SCAN` 抽样统计 TTL 分布，找集中失效窗口
5. 以上都正常，才进入扩容评估

这套顺序的价值在于「排除法足够便宜」，前两步各一条命令，30 秒内能把 80% 的可能性划掉。

## 二、过期键到底是怎么被清掉的

### 2.1 惰性删除的真实代价

Redis 的过期不是定时器，而是两套机制叠加：惰性删除加定期删除，两者互补但都不保证及时。

惰性删除很直白：命令访问到 key 时先查 `expires` 字典，过期就删掉、返回 nil，并往 AOF 和复制流里写一条 `DEL` 或 `UNLINK`。

代价是「不访问就不释放」。我见过最典型的一次：日志类前缀集合，100 万个 key 全部 7 天 TTL，写完就再没人读。

7 天后 `expired_keys` 确实涨了一波，但 `used_memory` 只降了 12%，剩下 88% 卡在内存里，监控上看就是泄漏。

所以结论很直接：TTL 不是回收保证，只是回收许可。写多读少、TTL 又短的数据，必须靠定期删除兜底。

### 2.2 定期删除的采样逻辑

`serverCron` 每 `1000/hz` 毫秒跑一次 `activeExpireCycle`，`hz` 默认 10，也就是每 100ms 一轮。

每一轮从当前 DB 的 `expires` 字典里随机采 20 个 key，删掉其中已过期的，然后看这一轮的过期比例。

如果比例超过 25%，就继续下一轮，否则本轮结束。每轮还有时间上限：快速循环 1ms，慢速循环占单次周期的 25%。

于是就有个坑：过期键堆积时，扫描时间总是被打满。`INFO stats` 里两个字段能看出来。

`expired_stale_perc` 表示采样中过期键的比例，`expired_time_cap_reached_count` 表示时间片被打满的次数。

后者持续增长，说明你正处在「过期不完」的状态，此时任何读放大都会被放大成事故。

```bash
R="redis-cli -h 10.0.3.21"
# 过期扫描健康度：三个字段一起看
$R info stats | grep -E "expired_keys|expired_stale_perc|expired_time_cap"
$R config get hz active-expire-effort
# keys 与 expires 的数量差，决定能不能用 volatile 策略
$R info keyspace
$R --scan --pattern "item:detail:*" | head -1000 | xargs -I{} redis-cli ttl {}
```

第三行那个 `keyspace` 输出尤其关键：`db0:keys=3120000,expires=2980000` 说明 96% 的键带 TTL。

如果 `expires` 和 `keys` 差得很远，那这个实例就不适合用 `volatile-*` 策略，后面会细说。

### 2.3 过期扫描的频率参数

Redis 7.0 加了 `active-expire-effort`（1 到 10，默认 1），它独立控制过期循环力度，不用再动 `hz`。

这是我最喜欢的一个改动。`hz` 一提，客户端超时检测、rehash 步进、复制心跳全都跟着变，副作用很难评估。

我的经验值：过期键堆积但不严重时，先把 effort 调到 5 观察 24 小时，别急着动 `hz`。

如果 `expired_time_cap_reached_count` 还在涨，再考虑 `hz=20`；CPU 余量低于 30% 的实例宁肯扩分片。

```mermaid
flowchart TD
    A["SET k v EX 600"] --> B["写入 dict + expires 字典"]
    B --> C{"内存超过 maxmemory"}
    C -- 否 --> D["等待时间自然到达"]
    D --> E{"有客户端访问"}
    E -- 是 --> F["惰性删除: 返回 nil 并传播 DEL"]
    E -- 否 --> G["serverCron 每 100ms 采样 20 个"]
    G --> H{"本轮过期比例 > 25%"}
    H -- 是 --> I["继续下一轮扫描, 受时间片限制"]
    H -- 否 --> J["本轮结束, 等下次 cron"]
    C -- 是 --> K["按 maxmemory-policy 淘汰, 计入 evicted_keys"]
```

图上有三条出口，对应三种完全不同的回收路径，指标也必须分开看。

惰性删除是补刀，定期扫描是主力，淘汰是内存压力下的强制手段，把三者混在一起看就必然误判。

## 三、八种淘汰策略的真实差别

### 3.1 先看八种策略矩阵

`maxmemory-policy` 一共 8 个取值，本质是两个维度的组合：候选范围（allkeys 或 volatile）乘上算法（lru、lfu、random、ttl）。

再加上一个「不淘汰」，凑成 8 个。下面这张表是我贴在工位上的版本。

| 策略 | 候选键范围 | 选择依据 | 适用场景 | 主要风险 |
| --- | --- | --- | --- | --- |
| `noeviction` | 不淘汰 | 写满直接报错 | 队列、不可丢数据 | 写命令全部失败 |
| `allkeys-lru` | 全部键 | 最久未访问 | 通用缓存 | 长尾分布下误伤热点 |
| `allkeys-lfu` | 全部键 | 访问频率最低 | 有明显热点的缓存 | 新键冷启动被秒淘汰 |
| `allkeys-random` | 全部键 | 随机 | 大小均匀、访问均匀 | 命中率不可控 |
| `volatile-lru` | 仅带 TTL | 最久未访问 | 混存但持久键占少数 | 候选集为空时退化 |
| `volatile-lfu` | 仅带 TTL | 访问频率最低 | 带 TTL 的热点缓存 | 低频长尾键占内存 |
| `volatile-random` | 仅带 TTL | 随机 | 临时数据、可丢 | 关键短 TTL 键被删 |
| `volatile-ttl` | 仅带 TTL | 剩余 TTL 最短 | 全键 TTL 一致的离线场景 | 刚写入的键被优先干掉 |

补齐一个常被忽略的事实：Redis 7 的默认值是 `noeviction`，不是很多人以为的 `allkeys-lru`。

云厂商的托管缓存通常默认改成了 `allkeys-lru`，本地自建实例升级后如果没显式配，写满就是 OOM。

### 3.2 近似 LRU 的实现细节

Redis 没有维护真正的 LRU 链表。每个对象头里只有 24 bit 的 `lru` 字段存访问时钟，`lfu` 计数复用同一块空间。

淘汰时从目标 DB 采样 `maxmemory-samples` 个键（默认 5），挑时钟最旧的放进一个大小 16 的候选池。

再从池里挑最旧的淘汰。所以它叫「近似 LRU」，样本数决定了近似的质量，也决定了误伤概率。

5 个样本相当粗糙。我做过对比：300 万键、热点 5000 个的场景，`samples=10` 比 `samples=5` 命中率高 9 个百分点。

而 CPU 差异在 3% 以内。这个参数几乎是白捡的收益，我后来在所有缓存实例上都调到了 10。

LFU 则是 8 bit 计数器，访问时按概率加一，概率随计数值增大而下降，`lfu-log-factor` 默认 10 控制上升速度。

每 `lfu-decay-time` 分钟（默认 1）衰减一次。它能区分「一直被访问」和「刚被访问一次」，这是 LRU 做不到的。

### 3.3 volatile 前缀的陷阱

`volatile-*` 只在带 TTL 的键里淘汰，设计的本意是保护持久数据，但实际用起来很容易踩空。

一个实例里既有缓存也有配置，配置没 TTL，缓存有 TTL。缓存一旦被淘光，候选集就空了。

此时行为直接退化成 `noeviction`，写命令报 `OOM command not allowed when used memory > 'maxmemory'`。

这类问题在监控上特别迷惑：`maxmemory-policy` 明明是 `volatile-lru`，`evicted_keys` 也在涨，业务照样写失败。

所以看到「配了 LRU 还是写不进去」，第一件事就是数一数带 TTL 的键占比，别先怀疑策略没生效。

另一个坑是 `volatile-ttl`：它淘汰剩余 TTL 最短的键。听起来合理，实际上把「刚写入、马上要用」的键优先干掉了。

命中率会掉得比 `random` 还快。我只在「所有键 TTL 一致、允许丢最新数据」的离线统计场景用过它。

## 四、淘汰策略如何吃掉命中率

### 4.1 工作集被淘汰后的连锁反应

命中率不是孤立指标，它本质上是「工作集是否装得下」的结果，装不下就必然掉。

62% 意味着每 100 次读有 38 次回源，而基线是 6 次，DB 侧的读放大是 6.3 倍，这个倍数足以打穿任何容量评估。

更麻烦的是它会形成正反馈：DB 变慢，应用线程阻塞，回填缓存的请求变慢。

新写入的键还没被读到就又被淘汰，命中率再降。所以这类故障不是线性恶化，而是几分钟内塌方。

唯一的止损动作是「先降回源，再谈优化」：临时切到 `allkeys-lfu`，同时给关键前缀加一层本地缓存。

本地缓存哪怕只有 500 个热点，也能把回源量砍掉一半，争取到改配置的窗口。

### 4.2 看淘汰计数定位问题

`INFO stats` 的 `evicted_keys` 和 `expired_keys` 都是累计值，不能直接看，必须做速率。

我的经验阈值：`evicted_keys` 速率超过实例 key 总量的 0.1%/分钟，就说明策略在「洗数据」，命中率一定在掉。

下面这个小脚本我留在每台跳板机上，跑 60 秒就能出一份判断。

```python
import time, redis
r = redis.Redis(host="10.0.3.21", socket_timeout=2)

def snap():
    s, m = r.info("stats"), r.info("memory")
    hits, miss = s["keyspace_hits"], s["keyspace_misses"]
    return dict(hit=hits / max(hits + miss, 1), evict=s["evicted_keys"],
                expire=s["expired_keys"], used=m["used_memory"],
                max=m["maxmemory"], frag=m["mem_fragmentation_ratio"])

a = snap(); time.sleep(60); b = snap()
print(f"hit={b['hit']*100:.1f}% evict/min={b['evict']-a['evict']} "
      f"expire/min={b['expire']-a['expire']} "
      f"used/max={b['used']/max(b['max'],1)*100:.1f}% frag={b['frag']:.2f}")
```

如果 `evict/min` 是几千而 `expire/min` 是个位数，方向和结论都没跑了。

要看趋势就查监控库，小时粒度的 SQL 比单点采样更能说明问题。

```sql
-- 最近 7 天命中率与淘汰速率，看拐点是否和变更时间重合
SELECT date_trunc('hour', ts)                 AS hour,
       round(avg(hit_rate) * 100, 1)          AS hit_pct,
       sum(evicted_delta)                     AS evicted,
       sum(expired_delta)                     AS expired,
       round(max(used_memory / maxmemory), 3) AS mem_ratio
FROM   redis_instance_metrics
WHERE  cluster = 'item-detail' AND ts > now() - interval '7 day'
GROUP  BY 1
ORDER  BY 1 DESC
LIMIT  168;
```

我们那次就是靠这张图确认的：命中率拐点比策略变更晚了 11 分钟。

说明是策略导致的内存行为变化，而不是发布本身的抖动，这个时间差是判定的关键证据。

### 4.3 在线切换策略的安全路径

`CONFIG SET maxmemory-policy allkeys-lfu` 是热生效的，不需要重启，也不影响已有 TTL。

但切换瞬间淘汰候选池会重建，前几秒可能出现一小波集中淘汰，所以不建议在流量高峰动手。

我的灰度节奏是：先 5% 流量的实例，观察 10 分钟，再 30% 观察 10 分钟，最后 100%。

每一档只看三个数：命中率是否回升、`evicted_keys` 速率是否下降、DB QPS 是否回落。

三个数里有两个改善就推进，只有一个改善就停下来查，别硬推。

补一句：切换策略不会改 `maxmemory`，也不会触发 `active defrag`。碎片高的话，这是两件独立的事。

## 五、内存碎片与 defrag 实践

### 5.1 碎片率的正确读法

`mem_fragmentation_ratio = used_memory_rss / used_memory`，1.0 到 1.5 是正常区间。

大于 1.5 说明分配器手里有大量不可复用的空闲页；小于 1 反而最危险，那意味着进程被换出到 swap。

swap 场景下延迟会飙到几十毫秒，比碎片严重得多。看到比值小于 1，先查机器的 swap 用量，别查 Redis。

Redis 7 的 `INFO memory` 还有 `allocator_frag_ratio` 和 `allocator_frag_bytes`，只看 jemalloc 自身。

它们比笼统的 `mem_fragmentation_ratio` 更能定位问题，因为排除了 RSS 里那些非数据页的干扰。

一个容易误判的场景：主从切换后碎片率从 1.1 突然涨到 1.8。那不是碎片，是 `repl-backlog` 和输出缓冲在膨胀。

等全量同步结束它会自己回落，这时候开 defrag 纯属浪费 CPU。

### 5.2 defrag 参数怎么配

`activedefrag yes` 打开后，Redis 会在空闲时把数据搬到连续内存再释放旧页，增量执行，不阻塞主线程。

但它吃 CPU，而且消耗量跟碎片分布强相关，所以参数要保守起步。

```bash
redis-cli config set activedefrag yes
redis-cli config set active-defrag-ignore-bytes 100mb   # 浪费不到 100MB 不折腾
redis-cli config set active-defrag-threshold-lower 10   # 碎片率 10% 起开始搬
redis-cli config set active-defrag-cycle-min 1          # 最低占 1% CPU
redis-cli config set active-defrag-cycle-max 20         # 最高 20%，生产别超 25
redis-cli memory stats | grep -E "fragmentation|defrag"
```

我的取值逻辑：`cycle-max` 给 20% 是留业务抖动的余量。配到 25% 时我在压测里见过 P99 抬高 6ms。

`threshold-lower` 设 10% 是保守起点，碎片率长期在 1.3 以下的实例属于正常水位，不值得开。

`ignore-bytes` 那 100MB 也很重要，小实例上几十 MB 的碎片是常态，让它天天搬反而伤性能。

### 5.3 什么时候该重启而不是整理

defrag 搬不动大 key。一个 200MB 的 Hash 在 jemalloc 里跨多个 arena 分配，搬移成本极高。

实测效果往往只有几个百分点，还可能带来持续的 CPU 抖动，不值当。

我的判断线：碎片率长期高于 2.0，且 `used_memory` 只有 RSS 的一半，说明内存已经被分配器「拿走」了。

这时候主从切换或滚动重启比 defrag 干脆，成本也更可控，停机窗口还能提前排。

但重启有前提：`maxmemory` 必须留足余量。RDB fork 后写操作触发 COW，最坏情况额外占用接近一倍内存。

水位线在 75% 以上时切主从，很容易在新实例上直接撞 `maxmemory`，从一次重启变成一次事故。

## 六、过期雪崩的成因与拆解

### 6.1 同一秒写入的批量键

预热脚本一次性把 60 万个 key 用 `SET key val EX 3600` 灌进去，1 小时后它们在同一秒全部过期。

命中率 3 秒内从 96% 掉到 11%，DB QPS 从 2000 冲到 14000。这是我最不愿意复盘的一类故障。

它不属于缓存穿透（穿透是查不存在的数据），也不属于击穿（击穿是单个热点键失效）。

它叫雪崩：大量键同时失效，流量同时回源，下游没有任何缓冲。

定期删除还会加剧它。60 万个键同秒过期，`activeExpireCycle` 按 25% 规则反复循环。

`expired_time_cap_reached_count` 直接飙满，扫描线程长时间占用 CPU，而客户端同时在等回源，两件事叠在一起。

### 6.2 TTL 抖动与逻辑过期

抖动最省事：真实 TTL 等于基础 TTL 加随机偏移，偏移窗口取基础 TTL 的 10% 到 20%。

这样 60 万个键的过期时间会摊到 6 到 12 分钟的窗口里，尖峰被削平到原来的十几分之一。

```python
import random, redis
r = redis.Redis(host="10.0.3.21")

def set_with_jitter(key: str, value: str, base_ttl: int, window: float = 0.15) -> int:
    """基础 TTL 加 0~15% 随机偏移，避免批量键在同一秒过期。"""
    ttl = int(base_ttl * (1 + random.uniform(0, window)))
    r.set(key, value, ex=ttl, nx=True)   # nx 防止把线上新值刷回旧值
    return ttl

ttls = [set_with_jitter(f"item:detail:{i}", "{}", 3600) for i in range(10)]
print(min(ttls), max(ttls))   # 实测落在 3600 ~ 4140 之间
```

逻辑过期更平滑：value 里带 `expireAt`，物理 TTL 设成 2 倍，读到逻辑过期就先返回旧值，再异步刷新。

它的代价是「必然有一段时间返回旧数据」，适合商品详情、榜单这类对一致性要求不高的场景。

取舍很清楚：抖动改造几乎零成本，但有上限，窗口太大会让冷数据待太久，白占内存。

逻辑过期平滑，但要写重建逻辑和并发保护，代码复杂度高一个量级，还得处理「刷新失败怎么办」。

### 6.3 重建锁与降级兜底

一旦雪崩发生，第一道闸是单飞（singleflight）：同一个 key 只允许一个请求回源，其余等待或返回旧值。

进程内单飞解决不了多实例问题，跨实例还是得靠 Redis 锁，而锁最容易写错。

三条纪律：`SET key token NX PX 3000`，不带 `NX` 就是覆盖别人的锁；锁超时必须小于回源超时。

释放时必须比对 token，直接 `DEL` 会删掉别人的锁，然后两个请求同时回源，单飞白做。

```lua
-- 原子获取锁：成功返回 1，失败返回剩余 TTL（负数），调用方据此决定等待还是降级
-- KEYS[1]=lock:item:1001   ARGV[1]=token   ARGV[2]=ttl_ms
local ok = redis.call("set", KEYS[1], ARGV[1], "nx", "px", ARGV[2])
if ok then
  return 1
end
return -redis.call("pttl", KEYS[1])
```

释放则用「比对再删」的 Lua 脚本，`GET` 和 `DEL` 必须原子，否则中间被插入就是误删。

第二道闸是兜底：回源失败或超时就返回旧值或空对象，别让异常穿透到 DB。

我们给详情页设的兜底是「旧值 5 分钟 + 空对象 30 秒」。空对象必须单独设短 TTL，否则会把「暂时没有」缓存成「长期没有」。

## 七、容量规划与水位线设定

### 7.1 从内存指标到真实容量

`used_memory` 是 Redis 自己统计的分配量，含数据、对象开销、复制缓冲、AOF 缓冲。

`used_memory_rss` 才是进程实际占的物理页。规划容量看 RSS，只盯 `used_memory` 会系统性低估 10% 到 30%。

单键开销也不能按裸数据估。一个 100 字节的 String，在 64 位 Redis 7 上 `MEMORY USAGE` 实测 128 到 160 字节。

差异来自 key 长度和 jemalloc 的 size class，10 万个小 key 的实际占用往往比预期多 40%。

我常用的估法是抽样 100 个代表性 key 求平均 `MEMORY USAGE`，乘键量，再乘 1.25 的碎片与缓冲系数。

它比任何理论公式都准，因为每一步都是实测的，换版本也能快速重算一遍。

### 7.2 水位线定在哪个百分比

`maxmemory` 不该设成实例内存的 100%，至少要留三块：fork 的 COW、AOF rewrite 缓冲、客户端输出缓冲。

下面的分档是我们线上稳定跑了两年的版本，可以直接拿去对照。

| 场景 | maxmemory 占实例内存 | 余量用途 | 风险提示 |
| --- | --- | --- | --- |
| 纯缓存、无持久化 | 75% | 客户端输出缓冲 | 大 key 突发写会短时冲顶 |
| 有 RDB 快照 | 60% | fork COW 峰值 | 水位超过 70% 切主从易 OOM |
| 主从加 AOF | 65% | rewrite 缓冲与 backlog | 重写期间内存会短暂上浮 |
| 混存持久键 | 55% | 不可淘汰数据的增长 | 只能用 volatile 策略 |

纯缓存能放到 75%，因为它的内存增长可预测，最坏情况就是淘汰，不影响正确性。

只要开了 RDB 或 AOF rewrite，就必须压到 65% 以下，fork 的 COW 峰值和 `aof_rewrite_buf` 都是不可控的。

### 7.3 一份可执行的规划台账

容量规划不是一次性动作。我按季度做一份台账，记录每个前缀的键量、均值大小、增长率和 TTL 策略。

有了台账，扩容就从「拍脑袋翻倍」变成「按增长率算」，评审时也有据可依。

```json
{
  "cluster": "item-detail",
  "quarter": "2024Q2",
  "maxmemory_gb": 21,
  "prefixes": [
    {"name": "item:detail:", "keys": 3120000, "avg_bytes": 148, "growth_pct": 12, "ttl": "3600+jitter"},
    {"name": "item:stock:",  "keys": 210000,  "avg_bytes": 96,  "growth_pct": 3,  "ttl": "60"},
    {"name": "cfg:static:",  "keys": 4200,    "avg_bytes": 2048, "growth_pct": 1,  "ttl": "none"}
  ]
}
```

台账里 `ttl: none` 的前缀要单独标出来，它们不可淘汰（在 `volatile-*` 下），也不该和缓存混部。

按这份台账算：312 万乘 148 字节约 460MB 裸数据，乘 1.25 系数是 575MB，增长 12% 后仍在 21GB 的 75% 水位内。

算完这一遍我才敢确认「不需要扩容」，否则任何人一句「内存不够」都能让评审卡住。

## 八、六个高频坑与上线清单

### 8.1 六个高频坑的成因

下面六条，是我在四五个团队里反复见到的同一批问题，每一条都真实引发过线上事故。

| 坑 | 典型现象 | 根因 | 修法 |
| --- | --- | --- | --- |
| 默认策略没改 | 写满后所有写命令报 OOM | Redis 7 默认就是 `noeviction` | 上线前显式设置策略 |
| volatile 加无 TTL 键 | 配了 LRU 还是写不进去 | 候选集为空，退化为不淘汰 | 缓存与持久数据分实例 |
| maxmemory 设 100% | 切主从时新实例 OOM | fork COW 没有余量 | 水位压到 65% 以下 |
| 预热不做 TTL 抖动 | 命中率周期性归零 | 批量键同一秒过期 | TTL 加 10% 到 20% 偏移 |
| samples 保持默认 5 | 热点被随机淘汰 | 近似 LRU 精度不足 | 调到 10 或用 LFU |
| 大 key 直接 DEL | 主线程卡几百毫秒 | 同步释放内存 | 用 `UNLINK` 加 lazyfree |

第四条我到今天还在强调：预热脚本只要加一行 `random.uniform`，就能省掉一次 P1 故障。

第六条配套的配置是 `lazyfree-lazy-eviction yes`、`lazyfree-lazy-expire yes`，让淘汰和过期也走异步释放。

### 8.2 上线前检查清单

这份清单我做成脚本跑，不靠人记。八项全绿才允许挂流量。

| 检查项 | 命令 | 通过标准 |
| --- | --- | --- |
| 淘汰策略 | `CONFIG GET maxmemory-policy` | 缓存场景非 `noeviction` |
| 内存水位 | `INFO memory` 算 used/max | 不高于 75%，持久化实例 65% |
| 带 TTL 键占比 | `INFO keyspace` 看 expires/keys | `volatile-*` 下高于 95% |
| 碎片率 | `INFO memory` 的 frag_ratio | 1.0 到 1.5 之间 |
| 过期积压 | `INFO stats` 的 cap_reached | 长期不增长 |
| 淘汰速率 | 速率化 `evicted_keys` | 低于 key 总量 0.1%/分钟 |
| 大 key 分布 | `redis-cli --bigkeys` | 没有超过 10MB 的单键 |
| 慢查询 | `SLOWLOG GET 20` | 无超过 10ms 的缓存命令 |

第七项容易被忽略，但一个 200MB 的 Hash 足以让主线程在删除时卡上几百毫秒。

而这次卡顿恰好落在流量高峰，就会表现成「偶发超时」，查一周也未必能定位到它。

### 8.3 变更后的观察窗口

发布后 30 分钟内只看五个指标：命中率、`evicted_keys` 速率、`expired_keys` 速率、水位、碎片率。

1 小时后看命中率是否回到基线正负 2 个百分点，回不去就说明参数还没调对。

告警要提前配好，不然等业务报障就已经晚了。下面这份是我常驻的规则集。

```yaml
groups:
  - name: redis-eviction
    rules:
      - alert: RedisHitRateLow
        expr: redis_hits_total / (redis_hits_total + redis_misses_total) < 0.85
        for: 5m
        labels: { severity: warning }
      - alert: RedisEvictingFast
        expr: rate(redis_evicted_keys_total[5m]) > 200
        for: 3m
        labels: { severity: critical }
      - alert: RedisFragHigh
        expr: redis_mem_fragmentation_ratio > 1.5
        for: 30m
```

巡检命令我一般贴在工单里，交接时新人照着跑一遍就能出一份现状报告。

```bash
R="redis-cli -h 10.0.3.21 -a $REDIS_PASS"
$R info memory | grep -E "used_memory_human|used_memory_rss_human|fragmentation_ratio|maxmemory_human"
$R info stats  | grep -E "evicted_keys|expired_keys|keyspace_hits|keyspace_misses"
$R config get maxmemory-policy maxmemory-samples active-expire-effort
$R slowlog get 10
$R --bigkeys 2>/dev/null | head -20
```

写到这里，回头看那次 62% 的故障，真正修好它的只改了三行配置。

策略从 `allkeys-lru` 换成 `allkeys-lfu`，`maxmemory-samples` 从 5 调到 10，水位从 100% 压到 65%。

这件事之后我对「扩容」这件事的态度彻底变了：先确认策略、TTL、碎片这三件事都做对了，再谈加机器。
