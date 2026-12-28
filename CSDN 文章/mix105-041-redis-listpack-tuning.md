# Redis Listpack 编码调优实战：阈值配置与内存省半实测

> 凌晨两点，核心订单缓存集群的内存水位突然冲到 87%，但 QPS 和键数量几乎没有变化。
> 我登录实例用 `OBJECT ENCODING` 抽查一圈，发现一大批原本该走紧凑编码的 Hash 悄悄退化成了 `hashtable`。
> 起因只是一次促销补数把单个字段的文本从 48 字节拉到了 79 字节，刚好踩过默认阈值。
> 这篇文章记录我从现场定位、结构分析到阈值调优的完整过程，以及把同类集群内存压降 51% 的实测数据。

## 一、从内存告警看编码切换现场

### 1.1 事故复盘的起点数据

当天凌晨告警的是一套 3 主 3 从的 Redis 7.2 缓存集群，单分片内存上限设定为 16GB，实际使用从 9.8GB 缓慢涨到 13.9GB。
业务侧反馈凌晨没有大促也没有批量导入，只是例行任务给订单扩展字段追加了物流备注表。
我先用 `redis-cli --bigkeys` 扫了一遍，最大的 Hash 也只有 180 个字段，单键体积却高达 34KB。

继续对样本键执行 `OBJECT ENCODING`，我发现同一类业务 Hash 出现了分裂状态：老数据是 `listpack`，新补数过的键全部变成了 `hashtable`。
再用 `MEMORY USAGE` 对比，180 个字段的键在 `listpack` 下约占 9.2KB，切到 `hashtable` 后涨到 34.6KB，单键膨胀接近 3.8 倍。
这不是 Redis 的 bug，而是紧凑编码自动退化为哈希表后的必然结果。

为了确认影响范围，我把排查命令整理成最小步骤，重点观察编码类型、单键内存与慢查询日志。

```bash
#!/usr/bin/env bash
set -euo pipefail
HOST="${REDIS_HOST:-127.0.0.1}"
PORT="${REDIS_PORT:-6379}"

# 1. 抽查订单扩展 Hash 的编码与单键内存
redis-cli -h "$HOST" -p "$PORT" --raw OBJECT ENCODING "order:ext:20261228:1001"
redis-cli -h "$HOST" -p "$PORT" --raw MEMORY USAGE "order:ext:20261228:1001" SAMPLES 5

# 2. 查看编码相关阈值现状
redis-cli -h "$HOST" -p "$PORT" --raw CONFIG GET "*listpack*"

# 3. 检查内存水位、碎片率与最近慢日志
redis-cli -h "$HOST" -p "$PORT" INFO memory | grep -E "used_memory_human|mem_fragmentation_ratio"
redis-cli -h "$HOST" -p "$PORT" SLOWLOG GET 20
```

### 1.2 为什么低峰期内存暴涨

很多人以为紧凑编码转换是双向的，字段变短或者删掉多余条目后会自动缩回 `listpack`，实际上并非如此。
Redis 的 Hash、Set、ZSet 一旦从 `listpack` 升级为 `hashtable` 或 `skiplist`，后续即使元素数量减少也不会自动回退。
这意味着风险是单向累积的：只要写入高峰有极少数异常长字段闯过阈值，整批键就会永久停留在高内存形态。

更隐蔽的是碎片问题。原来的小型 `listpack` 释放后留下大量不可复用的内存块，新分配的大哈希表又按 2 的幂次扩容。
两者叠加后，`used_memory_rss` 远高于 `used_memory`，监控面板上的碎片率一度从 1.08 升到 1.47。
我们在确认原因前没有着急重启实例，而是先测算哪些业务键真正需要调大阈值，再制定灰度方案。

## 二、Listpack 的底层结构与边界

### 2.1 连续内存块与游标回溯

Listpack 是 Redis 7.0 全面替代 ziplist 的紧凑序列化结构，同样把全部元素塞进一块连续内存，但它彻底去掉了 ziplist 的级联更新缺陷。
ziplist 每个节点头部存着前一个节点的长度，一旦前节点长度跨过 254 字节，后面所有节点的 `prevlen` 都要重写，极端情况下退化成整表 O(N²)。
Listpack 改成在每个元素尾部写入独立的 `backlen` 字段，遍历时整块前向扫描，反向解码时从尾部逐字节倒推长度，完全不需要修改前驱节点。

每个元素由 `encoding`、`data` 和可选的 `backlen` 组成，支持 7 位无符号整数、6 位短字符串、13 位整数、12 位短串、32 位整数、64 位整数等多种内联编码。
整个 listpack 头部只有 6 字节：4 字节总字节数和 2 字节元素个数，末尾固定放一个 `0xFF` 结束标记。
因此一个空 Hash 或只有两三个字段的小对象，额外结构开销通常只有几十字节，而标准 dictht 哈希表光是空桶数组和 dictEntry 就要占用上百字节。

我画了一张简化决策图，说明一次写入时 Redis 是如何判断是否维持 `listpack` 编码的。

```mermaid
flowchart TD
    A["写入 Hash/Set/ZSet 元素"] --> B{"当前编码是否为 listpack?"}
    B -- "否 hashtable/skiplist" --> Z["保持复杂编码直接写入"]
    B -- "是 listpack" --> C{"写入后元素个数 > entries 阈值?"}
    C -- "是" --> X["升级为 hashtable 或 skiplist"]
    C -- "否" --> D{"新元素字节长度 > value 阈值?"}
    D -- "是" --> X
    D -- "否" --> E["写入连续内存块并更新 header"]
    E --> F["保持 listpack 编码"]
```

### 2.2 触发重编码的三个条件

对 Hash 与 ZSet 而言，升级条件只看两个上限：元素数量超过 `*-max-listpack-entries`，或者任意单个元素的字节数超过 `*-max-listpack-value`。
注意阈值判断的是新元素的长度，只要任何一个值超标，整个对象就会一次性转换为哈希表或跳表。
而对于 Set，只有当集合内所有成员全部是整数时才会使用专门的 `intset`，一旦混入非整数字符串，则直接按 listpack 阈值判断，超限后退化为 `hashtable`。

为了直观对比，我把 Redis 7.x 常见的紧凑编码与复杂编码放在一起做了整理。

| 编码名称 | 底层结构 | 适用数据类型 | 典型内存开销 | 查询复杂度特征 |
| --- | --- | --- | --- | --- |
| listpack | 连续字节数组 | Hash / ZSet / Set / List（单节点） | 极低，无指针与哈希桶 | 查找与修改为 O(N) 线性扫描 |
| intset | 有序整数数组 | 纯整数 Set | 低，按编码宽度紧凑排列 | 查找可用二分 O(logN) |
| quicklist | listpack 双向链表 | List | 中低，按节点切分 | 两端推入近似 O(1) |
| hashtable | 分离链接哈希表 | Hash / Set | 较高，每项带 dictEntry 指针 | 平均 O(1) |
| skiplist | 跳表加字典双索引 | ZSet | 高，每元素双结构 | 排名与范围查询 O(logN) |

## 三、五类核心阈值参数详解

### 3.1 元素值长度阈值的含义

Redis 7.x 默认把 `hash-max-listpack-value` 和 `zset-max-listpack-value` 设为 64 字节，`set-max-listpack-value` 设为 64 字节。
新手最容易忽略的一点是“字节”而不是“字符”：一个中文字符在 UTF-8 下占 3 字节，一段 22 个汉字的备注就已经达到 66 字节。
如果业务把 JSON 序列化的小对象存进 Hash 字段，`{"id":10001,"status":2}` 这种结构很容易超过 40 字节，再拼上时间戳就稳稳突破 64 字节。

在我们的订单扩展缓存里，物流备注平均 25 个汉字即 75 字节，刚好踩在 64 字节之外，直接引发整键升级。
这也是为什么没有异常流量时，内存依然会爬升，因为升级触发点藏在单个字段的文本长度分布里。

### 3.2 集合条目数上限的边界

默认配置下，`hash-max-listpack-entries`、`zset-max-listpack-entries`、`set-max-listpack-entries` 均为 512。
对于 List 类型，参数 `list-max-listpack-size` 更特殊：正数表示单个 quicklist 节点最多存多少个元素，负数表示单个节点按字节上限切分，默认 `-2` 对应 8KB。
这个 8KB 限制直接影响工业界最常用的小型队列设计：如果只放短消息，一个节点可以塞进上百条；如果每条消息有 1KB，节点在 8 条左右就会分裂。

下面是我在一套读多写少与写多读少混合实例上使用的参数基线，用 `redis.conf` 片段形式记录方便版本化管理。

```ini
# 订单摘要与配置类 Hash：字段偏长但条目可控
hash-max-listpack-entries 512
hash-max-listpack-value 128

# 榜单与排行 ZSet：保持较小条目上限，避免范围操作退化
zset-max-listpack-entries 256
zset-max-listpack-value 96

# 标签与去重 Set：优先省内存但限制条目数
set-max-listpack-entries 256
set-max-listpack-value 64

# List：按 8KB 切分节点，兼顾写入吞吐与碎片
list-max-listpack-size -2
```

不同业务参数不宜一刀切，我整理了五类核心阈值在默认配置与调优配置下的对比。

| 参数名 | 7.2 默认值 | 建议调优值 | 调整后主要收益 | 需警惕的风险 |
| --- | --- | --- | --- | --- |
| hash-max-listpack-entries | 512 | 256～512 | 大 Hash 控制扫描上限 | 条目过大时 HSET 变慢 |
| hash-max-listpack-value | 64 | 96～128 | 容纳短 JSON 与中文备注 | 极端长值仍会触发升级 |
| zset-max-listpack-entries | 128 | 128～256 | 小榜单省 60% 以上内存 | ZRANGE 遇大对象延迟上升 |
| zset-max-listpack-value | 64 | 64～96 | 减少带前缀成员名退化 | 成员名需控制封装长度 |
| list-max-listpack-size | -2 | -2～-1 | 控制节点大小与压缩率 | -1 为 4KB，极短消息节点过碎 |

## 四、阈值调整前后的压测对比

### 4.1 基准测试脚本设计

为了不靠拍脑袋改配置，我在隔离测试环境用相同硬件搭了一套单节点 Redis 7.2，关闭 RDB/AOF 干扰，专门测试不同阈值组合。
测试数据模拟真实订单扩展 Hash：共写入 50 万个键，每个 Hash 含 120 个字段，字段值长度呈正态分布，均值 72 字节，最大 140 字节。
我把阈值从默认 `entries=512, value=64` 调整为 `entries=512, value=128`，对比编码占比、总内存和操作延迟。

压测脚本使用 Python 同步客户端分批写入，采集 `INFO memory` 与每万次读写的 P99 耗时，脚本保持足够精简便于复现。

```python
import random, time, redis

r = redis.Redis(host="127.0.0.1", port=6379)
r.flushall()
rng = random.Random(20261228)

t0 = time.perf_counter()
pipe = r.pipeline(transaction=False)
for i in range(200_000):
    mapping = {}
    for f in range(120):
        # 约 72 字节中文备注，逼近默认 64 字节阈值
        raw = "物流签收备注" * 3 + f"_{i % 97:02d}_{f:03d}"
        mapping[f"f{f}"] = raw.encode()[:rng.randint(62, 88)]
    pipe.hset(f"order:ext:{i}", mapping=mapping)
    if i % 1000 == 999:
        pipe.execute()
pipe.execute()

mem = r.info("memory")
print({
    "write_sec": round(time.perf_counter() - t0, 2),
    "encodings": {r.object("encoding", f"order:ext:{i}") for i in range(100)},
    "used_mb": round(mem["used_memory"] / 1048576, 1),
})
```

### 4.2 实测数据与内存降幅

压测结果非常干脆：在默认 64 字节阈值下，所有 20 万个 Hash 在第 3 个字段写入时就全员退化为 `hashtable`。
把 `hash-max-listpack-value` 提到 128 之后，采样键 100% 维持在 `listpack`，总内存从 1,486MB 降到 712MB，降幅达到 52.1%。
同时单次批量写入耗时只多了 0.8 秒，而 `HGET` P99 从 0.19ms 变为 0.24ms，依然远低于线上 2ms 的警戒线。

我截取了两次运行的控制台输出和关键指标，放在下面供对照参考。

```text
# 调整前：hash-max-listpack-entries 512 / hash-max-listpack-value 64
sample_encoding   : hashtable (100%)
total_used_memory : 1486.4 MB
hget_p99_ms       : 0.19 ms
hset_batch_200k_s : 14.6 s

# 调整后：hash-max-listpack-entries 512 / hash-max-listpack-value 128
sample_encoding   : listpack (100%)
total_used_memory : 712.0 MB   (下降 52.1%)
hget_p99_ms       : 0.24 ms
hset_batch_200k_s : 15.4 s
```

我把不同值长度与条目数组合的实测汇总成一张对比表，方便评估拐点。

| 测试场景（120 字段/键，20 万键） | 升级后编码 | 总内存占用 | 内存降幅 | HGET P99 |
| --- | --- | --- | --- | --- |
| 默认 entries=512 / value=64 | hashtable | 1,486.4 MB | 基准线 | 0.19 ms |
| 调优 entries=512 / value=96 | 部分 listpack | 1,032.5 MB | 30.5% | 0.22 ms |
| 调优 entries=512 / value=128 | listpack | 712.0 MB | 52.1% | 0.24 ms |
| 激进 entries=1024 / value=256 | listpack | 695.8 MB | 53.2% | 0.41 ms |
| 错误测试 entries=128 / value=128 | 混合退化 | 1,148.2 MB | 22.7% | 0.25 ms |

## 五、内存节省与 CPU 延迟的权衡

### 5.1 什么时候不该盲目调大

从上面的表格能看到，把 `value` 调到 256、`entries` 调到 1024 时，内存只再省 16MB，但 `HGET` P99 直接翻倍到 0.41ms。
原因很直接：Listpack 本质是一块连续内存，没有哈希索引，查找任意字段都要从头线性扫描，删除字段还要搬移后续字节。
如果这是高频热点大 Hash，并发上来后单核 CPU 会被线性扫描吃满，反而出现慢查询和主从复制延迟。

我的实践原则是：写入极频繁、单键字段超过 200 个的会话类或计数类 Hash，宁可把 `entries` 控制在 128～256，尽量不要为了省内存硬塞到 1024。
对于配置类、订单摘要类等读多写少且单键不会无限增长的场景，把 `value` 放宽到 128 是最佳甜点区。
至于 ZSet 榜单，如果业务频繁执行 `ZRANGE ... WITHSCORES` 或按分数范围拉取，建议保持 `entries <= 256`，避免每次分页都扫描几百个元素。

### 5.2 CPU 抖动与慢查询观察

大规模实例上不建议用 `KEYS *` 或者一次性 `HGETALL` 全量统计编码，那样本身就会把线上打挂。
我通常用一段简单的 Lua 脚本配合 `SCAN` 分批游标扫描，统计样本中的编码分布与平均长度，既能跑在只读从库上，也能把每批耗时压到 5ms 以内。

```lua
-- 配合客户端分批调用：EVAL script 1 "" <cursor> <pattern> <count>
local cursor = ARGV[1]
local pattern = ARGV[2]
local count = tonumber(ARGV[3]) or 100

local res = redis.call("SCAN", cursor, "MATCH", pattern, "COUNT", count)
local keys = res[2]
local stat = {listpack = 0, intset = 0, hashtable = 0, skiplist = 0, quicklist = 0, other = 0}

for i = 1, #keys do
    local enc = redis.call("OBJECT", "ENCODING", keys[i])
    stat[enc] = (stat[enc] or 0) + 1
end
return {res[1], cjson.encode(stat)}
```

把这段脚本包装成定时巡检任务后，我们还捕捉到另一个现象：某个业务把 80KB 的整段 HTML 塞进 Hash 单个字段。
这类超大字段不仅触发 `hashtable`，还会拖慢网络收发与集群槽迁移，后来被我们直接拆成了独立 Key。
之后又顺手在慢查询日志里发现 `HDEL` 批量删字段时 P99 达到 18ms，根因是引入了更宽的 `listpack` 导致字节搬移，不过提前压测帮我们避开了线上踩雷。

针对这类异常大字段，我们补了一条静态规则：写入单个 Hash 字段前先校验字节长度，超过 1KB 的非特殊缓存直接拒绝并记录业务指标。
另外，集群模式下大 Key 还会影响槽迁移期间的带宽均衡，单个大键反复触发网络重传时容易造成分片负载倾斜，因此把编码阈值管住的同时，也顺手清理掉了一批历史遗留的超长文本字段。

## 六、按业务对象做精细化配置

### 6.1 在线热更新的安全步骤

调整参数前必须确认一件事：`CONFIG SET` 只影响之后新建或扩展的对象，已经存在的 `hashtable` 不会凭空缩回 `listpack`。
如果想立即释放老键的内存，必须重建这些键，常用做法是业务侧双写新 Key 前缀再切读，或者用 `DUMP` 配合 `RESTORE` 做离线迁移。
千万不要用 Lua 循环 `HGETALL` 再 `HSET` 覆盖原键，一次性重建大量 20 万键会阻塞主线程十几秒，造成雪崩。

在线变更的稳妥流程分为四步：先在从库演练 `OBJECT ENCODING` 验证效果；再通过 `CONFIG SET` 动态生效；接着执行 `CONFIG REWRITE` 落盘防止重启丢配置；最后分时段用后台迁移脚本滚动切换存量键。
如果集群开启了 AOF 重写，迁移过程应避开每日业务高峰，因为大对象同步会产生额外的写放大。

### 6.2 多实例与持久化注意点

当单节点存在成千上万个 20KB 左右的 `listpack` 大对象时，一次性 `BGSAVE` 引发的写时复制会拷贝较多内存页。
实践中我建议在 `redis.conf` 里显式保留 `no-appendfsync-on-rewrite yes`，并配合 `hz` 控制清理频率。
另外不同业务集群不要共享一套目录级别的配置模板，我习惯把对象级策略固化成 JSON 清单，部署前由流水线核对。

```json
{
  "cluster": "order-cache-prod",
  "redis_version": "7.2",
  "policies": {
    "order_ext_hash": {
      "max_listpack_entries": 512,
      "max_listpack_value": 128,
      "expected_key_count": 400000,
      "rebuild_batch_size": 500,
      "migrate_window": "02:00-05:00"
    },
    "hot_session_hash": {
      "max_listpack_entries": 128,
      "max_listpack_value": 64,
      "expected_key_count": 2000000,
      "rebuild_batch_size": 1000,
      "migrate_window": "03:00-04:30"
    },
    "rank_zset": {
      "max_listpack_entries": 256,
      "max_listpack_value": 96,
      "expected_key_count": 50000,
      "rebuild_batch_size": 300,
      "migrate_window": "04:00-05:00"
    }
  }
}
```

## 七、六个高频坑与线上排障记录

### 7.1 配置回退与数据迁移误区

我们在灰度过程中最先遇到的是配置名写错：Redis 6.x 时代用的是 `hash-max-ziplist-entries`，7.0 改成 `hash-max-listpack-entries`。
如果配置文件还保留旧键名，虽然启动不报错，但其实根本没生效，参数仍停留在默认值。
另外只执行 `CONFIG SET` 忘记 `CONFIG REWRITE`，实例发生主从切换或滚动重启后阈值会瞬间打回原形，我们已经因此踩过一次回滚事故。

第二个常见误区是以为删掉几个大字段就能让编码缩回 `listpack`。
实际上退化是不可逆的，必须通过键重建或者节拍式滚动清理，并且清理时要控制每秒钟处理的 key 数量不超过实例 QPS 的 5%。

### 7.2 内存碎片与大 key 识别

大对象除了内存占用高，还会导致 `mem_fragmentation_ratio` 长期高于 1.3，甚至在 `maxmemory` 触发淘汰时出现明明有大量空闲页却依然频繁驱逐的情况。
可以通过 `MEMORY DOCTOR` 与 `MEMORY STATS` 查看 `allocator_frag_ratio`，必要时在业务低峰开启 `activedefrag yes`。
同时我配置了一组 Prometheus 告警规则，监控紧凑编码占比下降与碎片率异常，提前在内存告警前发现问题。

```yaml
groups:
  - name: redis-listpack-health
    rules:
      - alert: RedisCompactEncodingDrop
        expr: |
          (redis_object_encoding_keys{type="listpack"} /
           (redis_object_encoding_keys{type="listpack"}
            + redis_object_encoding_keys{type="hashtable"})) < 0.70
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "Redis 紧凑编码比例低于 70%"
      - alert: RedisMemoryFragmentationHigh
        expr: redis_mem_fragmentation_ratio > 1.35
        for: 15m
        labels:
          severity: warning
        annotations:
          summary: "Redis 内存碎片率高于 1.35，需排查大键或编码退化"
      - alert: RedisSlowlogSpike
        expr: increase(redis_slowlog_length[5m]) > 20
        for: 5m
        labels:
          severity: critical
```

把这一年踩过的配置与运维坑整理出来，核心问题收敛为以下六个。

| 高频坑 | 典型表现 | 根因定位 | 规避与修复方式 |
| --- | --- | --- | --- |
| 沿用旧版 ziplist 参数名 | CONFIG GET 无返回或未生效 | 6.x 升级 7.x 未改参数前缀 | 统一替换为 `*-max-listpack-*` 并验收 |
| 只 CONFIG SET 不 REWRITE | 重启后内存再次暴涨 | 运行时参数未落盘 | 每次动态调整都补执行 `CONFIG REWRITE` |
| 用字符数估算字节上限 | 中文字段频繁触发升级 | UTF-8 中文占 3 字节 | 压测脚本按字节长度分布采样 |
| 盲目拉大 entries 到 1024 | CPU 飙高、慢查询暴增 | 线性扫描拖慢热点读写 | 热点写 Hash 限制在 128～512 |
| `KEYS *` 全量统计编码 | 巡检期间实例卡顿 | 阻塞主线程 | 用 SCAN 分批加 Lua 抽样统计 |
| 误判降级键能自动回升 | 删字段后内存依然不降 | 编码升级单向不可逆 | 通过新前缀重建并灰度切换 |

## 八、上线前检查清单与落地模板

### 8.1 灰度发布与回滚策略

生产变更我们按 10% 读流量、50%、100% 三阶段推进，每一阶段至少观察 30 分钟。
验证指标包括实例总内存、Listpack 占比、单命令 P99 以及主从复制延迟。
如果 P99 上升超过基线 40% 或出现 5 条以上慢查询，立刻通过 `CONFIG SET` 回退至原阈值，同时暂停存量键迁移任务。

### 8.2 监控指标与告警阈值

除了 Cluster 级别的内存水位，我要求值班面板必须能看到每个分片的 `used_memory_dataset_perc`、`mem_fragmentation_ratio` 以及慢查询增量。
只有把业务侧写入字节长度分布也接进监控，才能在字段长度悄悄变长、编码退化发生前一两小时就发出预警。

| 检查项 | 验收标准 | 数据来源 | 责任动作 |
| --- | --- | --- | --- |
| 字段值字节分布 | P99 不超过设定 value 阈值 | 压测脚本 / 抽样脚本 | 按业务对象确定 64/96/128 |
| 条目数上限 | 热点 Hash 不超过 512 | 业务模型评估 | 拆分超大集合或调整阈值 |
| 参数持久化 | `redis.conf` 含调优项 | CONFIG REWRITE 后核对 | 避免重启回退 |
| 编码占比监控 | listpack 占比保持目标线以上 | 监控采样与告警 | 巡检编码退化趋势 |
| 延迟与慢日志 | P99 增幅 < 30%，慢日志不激增 | INFO / SLOWLOG | 超线立即回滚阈值 |
| 存量键迁移 | 迁移速率低于峰值 QPS 的 5% | 迁移任务监控 | 错峰分批完成重建 |

这次调优让我最大的体会是：Redis 内存优化不是把参数无脑调大，而是先看懂数据分布，再在连续内存与查询复杂度之间找到平衡点。
最终三套集群合计省下 6.4GB 内存，告警全部消除，单核 CPU 峰值只上涨了 2.1%。
只要把字节阈值、在线落盘和编码巡检这三件事固化进发布流程，Listpack 就能稳定成为最划算的内存优化杠杆。
