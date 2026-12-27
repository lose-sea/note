# Redis ZSet 排行榜实战：亿级分值更新、同分排序与内存压降

> 去年双十一预热刚过八点，我们的游戏全服战力榜把 64GB 的 Redis 主节点打到 99% CPU，接口 P99 延迟从 3ms 飙到 480ms。更致命的是，因为浮点数精度悄悄吃掉了同分玩家的秒级时间戳，活动结算时前排十几位氪金玩家的名次当场错位。这篇复盘不讲教科书上的 `ZADD` 入门，只拆我们在亿级分值更新、同分稳定排序、分片聚合和内存压降上的真实工程做法。

## 一、线上事故复盘：晚高峰榜单卡顿的根源

那次事故复盘下来，并不是 Redis 性能突然变差，而是我们把三件本来不该塞进同一个热键里的事情全压在了一起：高频增量写入、全量范围查询、以及未经压缩的冗余成员数据。

晚高峰期间，单个全服总榜的 Key 里塞进了约 1,850 万条记录，单 Key 占用内存高达 2.7GB。每秒约有 4.2 万次 `ZINCRBY` 写入和 1.8 万次 `ZREVRANGE` 查询同时砸向同一个主节点单线程。

### 1.1 大热键与慢查询连锁雪崩

业务侧为了展示“我附近的前后十名”，在每次榜单页刷新时顺带调用了一次 `ZREVRANK`，再根据排名拼接 `ZREVRANGE`。原本单次 `O(logN)` 看起来很轻量，但在 1.8 万 QPS 的并发下，加上后台运营脚本误跑了一条不带限制的 `ZREVRANGE key 0 -1 WITHSCORES`，事件循环直接卡死超过 600ms。

更糟糕的是，上游微服务配置的超时时间只有 150ms，而且开启了自动重试。一次慢查询触发了三倍重试风暴，连接池在 4 秒内全部耗尽，最终连带登录和背包接口一起雪崩。

### 1.2 内存暴涨触发逐出告警

卡顿刚恢复半小时，监控又爆出内存使用率超过 92% 的红灯。排查发现，除了总榜本身，活动还按天、按周、按战队衍生出上百个中间榜单，部分榜单压根没有配置 `EXPIRE`。

再加上我们的成员字符串直接存了 `user_rank_profile:{uuid36}` 这种 54 字节的长串，外加 `skiplist` 节点和哈希表双份指针开销，平均每条记录实际吃掉了接近 156 字节。1,850 万条就是实打实的 2.8GB，一旦触发 `bgsave` 写时复制，宿主机内存瞬间见底。

## 二、数据结构透视：跳跃表与紧凑列表取舍

要压降延迟和内存，第一步必须吃透 `ZSet` 在 Redis 内部的两种底层编码：`listpack`（Redis 7.0 之前是 `ziplist`）和 `skiplist + dict`。同一条逻辑命令，落在不同编码上，内存占用和 CPU 曲线差出好几个量级。

`listpack` 把成员和分值紧凑连续地排布在同一块内存里，几乎没有额外指针开销，查询时做线性扫描，适合小榜单。而 `skiplist + dict` 靠哈希表保证 `O(1)` 查分值，靠跳跃表保证 `O(logN)` 范围检索，代价是每条元素要多挂好几个 64 位指针和多层前向索引。

### 2.1 双索引结构的读写代价

很多人误以为 `ZSet` 只用了一棵跳跃表，实际上一旦切到 `skiplist` 编码，Redis 会同时维护一个 `dict` 和一个 `zskiplist`。`member` 到 `score` 的映射走 `dict`，按 `score` 排名的顺序检索走 `zskiplist`。

正因如此，同一个成员字符串虽然在两者之间共享指针（`sds` 对象复用），但 `dictEntry`、`zskiplistNode` 以及平均 1.33 层的 `level` 数组加起来，每条元素光结构元数据就要吃掉约 96 字节。理解这笔固定税，才知道为什么成员键名越短、分片越合理，内存收益越明显。

### 2.2 编码转换阈值实测对比

在 Redis 7.2 环境下，我们对 50 条、128 条、500 条元素的小榜单做了实测，重点对比两种编码的内存占用和写入延迟。小规模场景（如房间榜、单局战绩榜、好友小圈子榜）能留在 `listpack` 就绝不要升到 `skiplist`。

| 对比维度 | `listpack` 编码 | `skiplist + dict` 编码 | 工程选型建议 |
| :--- | :--- | :--- | :--- |
| 元素数量上限 | 默认 `128`（可调至 `256`） | 无硬上限（建议单键 `<= 100w`） | 小圈子榜调大阈值留守紧凑编码 |
| 单元素字节限制 | 默认 `64` 字节 | 受 `sds` 与内存上限约束 | 成员用短整数 ID，勿塞 JSON |
| 单条额外开销 | 约 `2～4` 字节头信息 | 约 `88～104` 字节结构元数据 | 千万级场景先控成员长度 |
| 点查分值耗时 | `O(N)` 线性扫 | `O(1)` 哈希查找 | 元素超 `512` 必切跳跃表 |
| 范围检索耗时 | `O(N)` 线性扫 | `O(logN + M)` 跳跃定位 | 翻页深度建议限制在 `Top 1000` |

实操中，如果业务里有大量几十到几百人的班级榜或公会榜，把 `zset-max-listpack-entries` 适当调到 `256`、`zset-max-listpack-value` 保持 `64` 字节，实测整库内存能直接下降 38% 以上，而 P99 延迟变化不到 0.2ms。但千万别盲目调到几千，否则线性扫描会在高并发下拖垮主线程。

## 三、同分排序设计：时间戳与复合分值编码

榜单业务里最容易翻车的不是性能，而是“同分怎么排”。几乎所有产品都会要求：分数相同时，先达到该分数的用户排在前面；如果按降序展示，`ZREVRANGE` 下先达成的用户应该拥有更大的 `score`。

这个需求听起来简单，但 Redis `ZSet` 的 `score` 本质上是 IEEE 754 双精度浮点数（`double`），它只有 **53 位**有效尾数（十进制大约 15 到 17 位有效数字）。超过 `9,007,199,254,740,992`（即 $2^{53}$）后，最低位就会被静默舍入。

### 3.1 浮点数精度丢失实战教训

我们早期图省事，直接写出了 `score = points + (MAX_TS - now_ts) / 1e10`。当业务分值只有几千分时相安无事，可双十一期间策划放出了千万级积分膨胀活动，分值冲到了 `8.5e7`。

这时 `points` 加上小数部分一共占掉了 18 位十进制数字，直接突破 `double` 的 53 位精度边界。小数点后面的时间戳末位被强行抹零，导致相差几十秒的两个玩家算出来的 `score` 完全相等，Redis 转而按 `member` 的字典序去排，结算榜单瞬间乱套。

### 3.2 整数高位低位位拼接方案

彻底杜绝浮点舍入误差的做法只有两条：要么控制总整数不超过 53 位做位拼接，要么放弃数值 `score` 全塞 0、改用 `ZRANGEBYLEX` 字典序排序。对于分值跨度可控的业务，我们首选 **53 位安全整数位拼接**。

核心思路是把 53 个有效比特切给“业务分值”和“反向时间差”：比如低 30 位存“基准截止时间减去当前秒级时间戳”（足够覆盖约 34 年），高 23 位存业务分值（上限约 838 万）。如果你需要支持十亿级甚至百亿级分值，那就必须走 `score=0` 加定宽字符串 `member` 的字典序方案，不再依赖浮点数。

```python
# 53 位安全整数复合分值编解码（Redis double 精确表示上限 2^53 - 1）
# 高 23 位: 业务分值 (0 ~ 8,388,607)
# 低 30 位: 反转秒级时间差 (覆盖 ~34 年，先达成者值更大)

EPOCH_END = 2000000000          # 2033-05-18 基准终点秒
TS_BITS = 30
TS_MASK = (1 << TS_BITS) - 1
MAX_POINTS = (1 << (53 - TS_BITS)) - 1

def encode_score(points: int, event_ts: int) -> int:
    if not (0 <= points <= MAX_POINTS):
        raise ValueError(f"points out of range: {points}")
    rev_ts = max(0, min(TS_MASK, EPOCH_END - event_ts))
    return (points << TS_BITS) | rev_ts

def decode_score(composite: float) -> tuple[int, int]:
    val = int(composite)
    points = val >> TS_BITS
    event_ts = EPOCH_END - (val & TS_MASK)
    return points, event_ts
```

这段编码有个特别舒服的副作用：`encode_score` 输出的是精确整数，在 Redis 内部依然用 `double` 存储但完全零精度丢失。而且每次更新分数时，不要用 `ZINCRBY` 盲目叠加，而是通过 Lua 先解码出旧分值、累加新分、再用新时间戳重新编码后 `ZADD` 写回。

### 3.3 正序倒序与并列排名语义

同分排序一共有四条主流路线，我在不同量级和业务规则的项目里都踩过坑。下表把适用边界和致命隐患一次性列清楚，方便选型时直接对照。

| 方案名称 | 支持分值上限 | 时间戳精度 | 并发原子性 | 适用场景与隐患 |
| :--- | :--- | :--- | :--- | :--- |
| 整数加小数拼装 | 约 `10^5` | 秒级 | 可配合 Lua | 仅适合极小分值，大分数必丢精度 |
| 53 位安全位拼接 | `8.38 × 10^6`（23 位） | 秒级 | Lua 解码重写 | 中大分数首选，注意不可直接 `ZINCRBY` |
| `ZRANGEBYLEX` 字典序 | 几乎无限 | 毫秒/微秒 | 需删旧插新 | 超大分数或需多字段排序，占内存更多 |
| 外部 DB 精排 + 缓存 | 无限 | 任意精度 | 事务强一致 | 结算期最终权威榜，实时性差几秒 |

切记一点：如果你需要严格遵循体育赛事里的“并列排名”（两个 100 分都算第 1 名，下一个人算第 3 名），`ZREVRANK` 本身做不到。它只返回严格有序的 0-based 下标位置，必须在 Top-N 查询结果返回业务层后，按真实解码出的 `points` 做一次并列 rank 归并。

## 四、亿级更新架构：分片榜单与异步聚合流

当总用户量跨过千万、峰值写入突破 5 万 QPS 时，单键 `ZSet` 的单线程天花板是物理规律，靠升配 CPU 主频也顶不住。此时必须把“写路径”和“读路径”彻底解耦，同时把大榜单拆成可水平扩展的小桶。

我们最终落地的架构是“**写入走异步聚合、热榜走分桶粗排、全局 Top-N 走定时合并**”。整套链路下来，高峰期 Redis 主节点 CPU 从 99% 直接降到了 24%，而且读写完全不再互相踩踏。

```mermaid
flowchart LR
    A[业务写入事件] --> B[Kafka 削峰分区]
    B --> C[聚合消费器 500ms微批]
    C --> D[Redis 哈希分片 ZSet 0..15]
    C --> E[分桶计数直方图 Hash]
    D --> F[定时任务 ZUNIONSTORE 合并]
    F --> G[只读全局 Top-1000 榜单]
    G --> H[本地 Caffeine 缓存 2s]
    H --> I[C 端高并发查询请求]
```

### 4.1 流量削峰与多级缓冲设计

业务端在玩家完成对局、下单或点赞后，不再直连主榜单执行 `ZADD`，而是先写入本地内存汇总或直接投递到 Kafka。消费端以 500ms 为窗口做一次微批聚合：如果同一个用户在 500ms 内触发了 12 次加分，在内存里合并成 1 次最终分值变更，写放大直接砍掉 70% 以上。

```python
import time
import redis.asyncio as aioredis

SHARDS = 16

async def flush_and_merge(r: aioredis.Redis, updates: dict[str, float]):
    pipe = r.pipeline(transaction=False)
    for uid, score in updates.items():
        pipe.zadd(f"rank:s26:s:{hash(uid) % SHARDS}", {uid: score})
    await pipe.execute()

    pipe = r.pipeline(transaction=False)
    for i in range(SHARDS):
        pipe.zrevrange(f"rank:s26:s:{i}", 0, 999, withscores=True)
    rows = await pipe.execute()

    merged = {m: s for chunk in rows for m, s in chunk}
    if merged:
        stage = f"rank:s26:top:{int(time.time())}"
        await r.zadd(stage, merged)
        await r.zremrangebyrank(stage, 0, -1001)
        await r.rename(stage, "rank:s26:top1000")
```

注意最后三步：**先写临时 Key `stage_key`，裁剪到只留 Top 1000，再执行原子 `RENAME` 覆盖线上读键**。这样读请求永远不会看到半残或者瞬时清空的榜单，真正做到零抖动热切换。

### 4.2 全局粗排与桶内精排协同

拆完 16 个分片后，全局 Top-1000 的展示解决了，但还有一个高频需求：排在第 380 万名的普通玩家，怎么毫秒级算出自己的精确全局排名？

答案是 **分数值段分桶（Bucket Histogram）**。我们把分值按区间切分（比如每 100 分一个桶），另外维护一个轻量的 Redis `Hash` 记录每个分值桶里有多少人。想查某个玩家排第几，只需把比他分值桶更高的桶计数全部加起来，再加上他在当前桶内的 `ZREVRANK`，一次 `HMGET` 加一次 `ZREVRANK` 就能算出精确或误差极小的全球排名。

| 架构方案 | 峰值写入 QPS | 单键内存 | 查询个人排名耗时 | 工程复杂度与适用阶段 |
| :--- | :--- | :--- | :--- | :--- |
| 单体大 ZSet | 约 `2w～3w` | 易超 `2GB` | `O(logN)` 约 `1ms` | 极简，适合总人数 `< 200w` |
| 哈希分片 + 定时合并 | `15w+` | 单片 `< 150MB` | 全局精确排名略难 | 中等，适合 Top-N 主导业务 |
| 分值区间分桶直方图 | `10w+` | 桶内可控 | `O(桶数 + log桶大小)` | 中高，兼顾全局精确排名与高写 |
| 活跃榜 + 历史冷榜分层 | `20w+` | 省 `60%～80%` | 热用户毫秒级，冷用户降级 | 推荐，适合亿级历史累计规模 |

这套直方图方案有个极佳的弹性：如果榜单分值分布严重偏斜（比如 80% 玩家挤在 0～500 分的新手区），就把低分区桶宽设为 10 分，把高分区桶宽设为 1000 分，做不等宽分桶，确保每个桶内元素均匀落在 1 万到 5 万之间。

### 4.3 窗口滑动与榜单冷热分离

真正压垮内存的往往不是今天活跃的 200 万玩家，而是过去两年注册后就再没登录过的 9,800 万僵尸账号。这些冷数据占了 90% 的 `ZSet` 内存，却贡献不到 0.1% 的查询流量。

我们在线上引入了“热冷双榜”策略：近 30 天有活跃行为的用户留在 Redis 活跃 `ZSet` 里参与实时排名；超过 30 天未登录的账号由离线任务迁出到 MySQL/ClickHouse，只保留一个“历史分段快照表”。如果老玩家回归登录，先从 DB 异步拉回分数插回活跃榜，再正常参与实时竞争。

## 五、内存压降实战：成员键瘦身与冷数据淘汰

把架构拆顺之后，下一步就是向每字节要利润。在 Redis 里，内存就是真金白银，尤其是主从加哨兵三副本部署时，业务上省出 10GB 内存，账单上省的是 30GB。

### 5.1 键名与成员编码压缩实践

我们的第一刀砍向成员字符串。原来存的是 `player_server1_000847291038`，足足 26 字节，还经常因为跨过 `listpack` 单值上限被迫切换编码。改造后只存纯粹的数字型全局自增 `uid`（如 `84729103`），8 字节以内搞定，顺带把 Redis 内部整型字符串优化（`int` 编码）的红利也吃满。

```yaml
# redis.conf 核心榜单调优参数（Redis 7.2 实测基准）
zset-max-listpack-entries: 256
zset-max-listpack-value: 64
hash-max-listpack-entries: 512
hash-max-listpack-value: 64
activedefrag: yes
active-defrag-ignore-bytes: 100mb
active-defrag-threshold-lower: 10
active-defrag-threshold-upper: 100
lazyfree-lazy-expire: yes
lazyfree-lazy-server-del: yes
```

同时打开 `lazyfree-lazy-expire` 和 `activedefrag` 是非常重要的保命配置。以前周期性日榜过期时，几十万条元素的 `ZSet` 在主线程同步释放，会直接造成 200ms 以上的毛刺；开启惰性释放后，删除大键会丢到后台 BIO 线程异步回收。

### 5.2 截断窗口与周期重建策略

很多业务其实根本不需要保留第 10 万名之后的精确榜单。比如“本月热门投稿榜”，产品前端最多只展示 Top 5,000，超过 5,000 名一律显示“未上榜”。这种场景下，每次批量写入后顺手执行一条 `ZREMRANGEBYRANK key 0 -5001`，让 Key 的大小永远锁死在 5,000 条以内。

但要警惕一个边界坑：如果你对**累计型总榜**直接做了截断，第 5,001 名的玩家一旦被删掉，下次再加 10 分就会误判成“从 0 分开始”。所以，只允许对“全量覆盖写（`ZADD` 传入绝对分值）”的榜单做硬截断，对增量累加型榜单必须保留全量事实源在数据库里。

## 六、并发一致性：Lua脚本原子更新与幂等

高并发榜单最怕两种账目事故：一是网络抖动导致的重复加分（同一笔订单加了两次），二是分值突然变小时榜单没法正确回滚（比如玩家退货扣除积分）。只靠应用层“先 `GET` 再计算再 `ZADD`”必然存在并发竞态覆盖。

### 6.1 防重放与分值回滚保护

我们的做法是把“幂等去重 + 旧分解码 + 新分重编码 + 写入限制”打包进一段短小的 Lua 脚本，保证在 Redis 单线程内一次性原子完成。同时控制脚本里只做定长操作，耗时稳定在 30 微秒以内。

```lua
-- KEYS[1]: rank zset key, KEYS[2]: idempotency set/hash key
-- ARGV[1]: member, ARGV[2]: delta, ARGV[3]: event_id, ARGV[4]: now_ts, ARGV[5]: epoch_end
if redis.call('HEXISTS', KEYS[2], ARGV[3]) == 1 then
    return -1  -- 重复事件直接幂等跳过
end
local old = redis.call('ZSCORE', KEYS[1], ARGV[1])
local old_pts = 0
if old then
    old_pts = math.floor(tonumber(old) / 1073741824)
end
local new_pts = math.max(0, old_pts + tonumber(ARGV[2]))
local rev_ts = math.max(0, math.min(1073741823, tonumber(ARGV[5]) - tonumber(ARGV[4])))
local new_score = new_pts * 1073741824 + rev_ts
redis.call('ZADD', KEYS[1], new_score, ARGV[1])
redis.call('HSET', KEYS[2], ARGV[3], '1')
redis.call('EXPIRE', KEYS[2], 3600)
return new_pts
```

如果并发极大，`KEYS[2]` 的去重 Hash 不要和榜单无限绑死，按小时分桶或使用带 TTL 的独立 String 键，防止幂等日志反客为主吃光内存。另外 Lua 5.1 里没有原生 bitwise 运算符，这里用乘除 `2^30 = 1073741824` 替代位运算，在 `double` 精度范围内完全准确。

### 6.2 跨分片迁移双写对账流程

每当活动结束结算前，或者做完 Redis 大版本迁移与分片扩容后，绝不能闭着眼睛直接发奖励。我们固定会跑一段 MySQL 事实流水表与 Redis 榜单的双向对账 SQL，重点核查 Top-500 用户的总分是否一分不差。

```sql
-- 结算前 30 分钟导出权威榜单 Top 500，与 Redis 快照表核对差异
SELECT
    m.user_id,
    m.mysql_points,
    COALESCE(r.redis_points, -1) AS redis_points,
    (m.mysql_points - COALESCE(r.redis_points, 0)) AS diff
FROM (
    SELECT user_id, SUM(delta) AS mysql_points
    FROM score_ledger
    WHERE season_id = 's2026_q4' AND status = 1
    GROUP BY user_id
    ORDER BY mysql_points DESC, MAX(created_at) ASC
    LIMIT 500
) m
LEFT JOIN rank_redis_snapshot r ON m.user_id = r.user_id
WHERE r.redis_points IS NULL OR m.mysql_points <> r.redis_points;
```

任何出现 `diff <> 0` 的行都会直接阻断自动发奖脚本并触发企业微信告警，人工确认重放漏掉的事件后再放行。这道防线在过去一年帮我们拦下了两次消费延迟导致的错发事故。

## 七、压测与可观测：延迟分位与慢日志巡检

调优不能靠体感，上线前一定要做贴近真实流量分布的混合压测，并把线上慢查询与大热键排查做成日常 SOP。

### 7.1 读写混合场景压测数据

我们在 4 核 16GB 独立 Redis 7.2 实例上，模拟了 1,000 万初始成员、70% 写（`ZADD`）+ 30% 读（`ZREVRANGE` Top 50）的混合压测。下面这组实测对比最能说明架构改造的价值：

```text
[压测基线对比 - 10M 总成员, 70% 写 / 30% 读, 持续 5 分钟]
方案 A (单大 ZSet, 长成员串 32B):
  QPS: 28,400 | Avg: 3.8ms | P95: 19.4ms | P99: 84.2ms | Mem: 1.92 GB

方案 B (单大 ZSet, 数字短 ID 8B + 惰性释放):
  QPS: 34,100 | Avg: 2.9ms | P95: 12.6ms | P99: 46.8ms | Mem: 1.18 GB (-38.5%)

方案 C (16 分片 + 500ms 微批合并 + 只读 Top1000 + 本地 2s 缓存):
  QPS: 148,000 | Avg: 0.7ms | P95: 2.1ms | P99: 5.4ms | Mem: 0.94 GB (-51.0%)
```

数据非常直观：仅仅把成员键改成短数字 ID，内存直接少了将近 40%；加上分片微批和读缓存后，吞吐量翻了 5 倍多，P99 从 84ms 压到了 5.4ms。

### 7.2 核心监控指标与告警阈值

线上排查大键和慢日志时，最常用的是下面这组零侵入诊断命令。记住：**生产主节点严禁执行 `KEYS *`、`HGETALL` 大键或无边界 `ZRANGE`**，排查统一优先在从节点跑 `--bigkeys` 或 `--hotkeys`。

```bash
# 1. 在从节点低开销扫描大键（每 100 次操作休眠 1ms）
redis-cli -h 10.0.1.12 -p 6379 --bigkeys -i 0.001

# 2. 抽样查看单个排行榜 Key 的真实编码与序列化内存占用
redis-cli -h 10.0.1.12 -p 6379 OBJECT ENCODING rank:s2026:shard:0
redis-cli -h 10.0.1.12 -p 6379 MEMORY USAGE rank:s2026:shard:0 SAMPLES 10

# 3. 检查最近 20 条慢查询（定位误跑的全量 ZREVRANGE）
redis-cli -h 10.0.1.12 -p 6379 SLOWLOG GET 20
```

把诊断经验固化成 Prometheus + Alertmanager 规则，重点盯住延迟分位、内存水位、淘汰次数和单键规模。下面这份核心告警 JSON 模板可以直接改吧改吧用进监控体系：

```json
{
  "rank_alert_rules": [
    { "metric": "redis_memory_used_ratio", "warn": 0.70, "crit": 0.85, "window": "3m" },
    { "metric": "rank_cmd_p99_ms", "warn": 8, "crit": 25, "window": "1m" },
    { "metric": "redis_evicted_keys_rate", "warn": 1, "crit": 50, "window": "1m" },
    { "metric": "rank_single_zset_card", "warn": 500000, "crit": 1500000, "window": "5m" },
    { "metric": "kafka_rank_consumer_lag", "warn": 5000, "crit": 30000, "window": "2m" }
  ]
}
```

| 监控指标 | 警告阈值 | 紧急阈值 | 首要排查与止血动作 |
| :--- | :--- | :--- | :--- |
| 内存使用率 | `70%` | `85%` | 扫描无过期历史活动榜，按需迁冷或扩容 |
| `ZSet` 命令 P99 | `8ms` | `25ms` | 查 `SLOWLOG GET` 是否有全量拉取或大键 `DEL` |
| 单键元素数 (`ZCARD`) | `50 万` | `150 万` | 启动分片拆分或只保留活跃用户窗口 |
| `evicted_keys` 增量 | `1/s` | `50/s` | 立即检查是否误配 `allkeys-lru` 误删榜单 |
| 异步聚合消费堆积 | `5,000` | `30,000` | 扩容消费实例并调大微批聚合窗口 |

## 八、避坑与验收：六个高频坑与上线前清单

最后把我们在这两年迭代中交过学费的六个高频坑，以及每次大型活动排行榜上线前的必检项整理成表。发布前花十分钟逐条打勾，基本能挡掉九成以上的线上事故。

### 8.1 六个高频踩坑复盘对照

| 序号 | 高频踩坑现象 | 根本原因 | 正确做法与止血方案 |
| :--- | :--- | :--- | :--- |
| 1 | 同分玩家名次错乱 | `score` 拼小数超 53 位精度丢尾数 | 改用 53 位安全整数位拼接或 `ZRANGEBYLEX` |
| 2 | 榜单重启或内存满消失 | 配了 `allkeys-lru` 淘汰掉无过期榜单 | 榜单独立实例并用 `noeviction` 或 `volatile-lru` |
| 3 | 翻页越往后越卡 | 运营或前端调用 `ZREVRANGE 0 -1` | 强制限制最大翻页深度，如仅开放前 1000 名 |
| 4 | 删旧榜单瞬间主线程假死 | 对百万元素大键直接同步 `DEL` | 改用 `UNLINK` 并开启 `lazyfree-lazy-expire` |
| 5 | 重复加分导致账目虚高 | 消费端无幂等保护，重放消息直调 `ZINCRBY` | Lua 脚本配合 `event_id` 去重表做原子更新 |
| 6 | 截断后普通玩家分数归零 | 对增量型总榜误用了 `ZREMRANGEBYRANK` | 仅对全量覆盖榜硬截断，增量榜留全量事实源 |

### 8.2 上线前核查与回滚清单

| 检查阶段 | 检查项 | 验收标准 / 量化阈值 | 负责人 |
| :--- | :--- | :--- | :--- |
| 编码与精度 | 同分边界单元测试 | 极值分值 + 同秒/跨秒用例 100% 通过 | 后端研发 |
| 内存评估 | 预估峰值容量与副本 | 含 `bgsave` COW 余量，水位 `< 65%` | 架构/DBA |
| 淘汰策略 | 核对 `maxmemory-policy` | 排行榜专用实例严禁误删正式榜单 Key | DBA |
| 慢查询防护 | 接口分页与参数校验 | 所有 `ZREVRANGE` 强制上限 `<= 200` 条/页 | 后端研发 |
| 幂等与对账 | Lua 幂等与结算前 SQL | 重复消费压测零多加，对账 `diff == 0` | 后端/QA |
| 应急预案 | 读降级与快照回滚 | 支持一键切到上一分钟静态只读快照 Key | 运维/值班 |

做好这六层防线，Redis `ZSet` 排行榜就不再是个一到晚高峰就让人提心吊胆的黑盒热键，而是一套可以稳定扛住亿级更新、精度严丝合缝、内存成本清晰可控的核心基础设施。如果你正在重构旧榜单，建议先从“成员短 ID 化 + 53 位整数编码 + `UNLINK` 惰性释放”三步开始，往往不用大动干戈就能先拿回四成内存和一半延迟收益。
