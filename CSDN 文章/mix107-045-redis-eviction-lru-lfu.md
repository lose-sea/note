# Redis 内存淘汰策略解析：近似 LRU 与 LFU 频次衰减算法

> 当 Redis 内存达到 `maxmemory` 上限时，系统须在有限 CPU 预算内回收低价值键，避免写入失败或触发 OOM。为规避精确链表与堆的高额指针开销，Redis 依托 24 位对象头复用字段、随机采样候选池及对数频次衰减，实现了内存与精度的平衡。

## 一、内存上限触发机制与八种策略全景

Redis 数据驻留于物理内存。若不限制内存上限，持续写入可能耗尽主机内存，触发 Linux 内核 OOM Killer 强杀进程，或引发磁盘 Swap 导致延迟急剧劣化。

因此，生产环境通常配置 `maxmemory` 并配合 `maxmemory-policy` 指定淘汰行为，使缓存容量保持在可控边界内。

### 1.1 触发时机与主从同步语义

配置非零 `maxmemory` 后，Redis 在每次执行命令前检查内存水位。判定超限时，会扣除主从复制积压缓冲区与 AOF 缓冲区的临时占用，防止同步波动误触发大规模淘汰。

主从架构中，从节点默认开启 `replica-ignore-maxmemory yes`，不主动发起淘汰。所有淘汰均由主节点决策，并向从节点与 AOF 传播 `DEL` 命令以维持数据一致。

```mermaid
flowchart TD
    A["客户端写入命令到达"] --> B{"是否配置 maxmemory 且超限"}
    B -- "否" --> C["正常执行命令并返回"]
    B -- "是" --> D{"策略是否为 noeviction"}
    D -- "是" --> E["拒绝写入并返回 OOM 错误"]
    D -- "否" --> F["按策略范围随机采样填充淘汰池"]
    F --> G{"淘汰池是否存在候选键"}
    G -- "否 (如无 TTL 键)" --> E
    G -- "是" --> H["选取分值最高键执行同步或异步删除"]
    H --> I["向从节点与 AOF 传播 DEL 命令"]
    I --> B
```

上述流程表明，内存淘汰内嵌于命令执行路径，而非独立后台任务。单次写入可能触发多轮采样删除，直至内存回落至 `maxmemory` 以下或耗尽单次时间片。

### 1.2 八种内存淘汰策略分类

Redis 内置八种 `maxmemory-policy` 策略，可按候选键范围与筛选依据两个维度划分。

按范围分为 `allkeys`（全库键）与 `volatile`（含 TTL 的键）；按筛选依据分为 LRU、LFU、Random 与最小 TTL，另有默认不淘汰策略 `noeviction`。

| 策略名称 | 淘汰范围 | 筛选依据 | 无可淘汰键时行为 | 典型适用场景 |
| --- | --- | --- | --- | --- |
| `noeviction` | 无 | 不淘汰 | 拒绝写入并返回 OOM | 持久化状态存储、分布式锁 |
| `allkeys-lru` | 全库所有键 | 近似最近最少使用 | 仅空库时拒绝写入 | 通用热点缓存、时间局部性明显 |
| `volatile-lru` | 含 TTL 的键 | 近似最近最少使用 | 退化为 `noeviction` | 混合存储持久化键与临时缓存 |
| `allkeys-lfu` | 全库所有键 | 近似最低访问频次 | 仅空库时拒绝写入 | 幂律分布热点数据、商品详情 |
| `volatile-lfu` | 含 TTL 的键 | 近似最低访问频次 | 退化为 `noeviction` | 带过期时间的长尾热点缓存 |
| `allkeys-random` | 全库所有键 | 均匀随机选取 | 仅空库时拒绝写入 | 访问分布均匀、无明显冷热差异 |
| `volatile-random` | 含 TTL 的键 | 均匀随机选取 | 退化为 `noeviction` | 仅清理临时键且无需精准排序 |
| `volatile-ttl` | 含 TTL 的键 | 最小剩余 TTL | 退化为 `noeviction` | 优先回收临近过期的数据 |

需关注 `volatile-*` 的退化边界：若全库均无 TTL 或带 TTL 的键已耗尽而内存仍超限，此类策略将退化为 `noeviction` 并返回 `OOM` 错误。

### 1.3 过期清理与内存淘汰差异

键过期清理与内存淘汰触发条件不同，底层路径相互独立。

过期清理针对已到期键，由惰性删除（访问时检查）与 `serverCron` 定期抽检完成，即便内存低于 `maxmemory` 也会持续运行。

内存淘汰则用于解决容量不足。当 `used_memory` 超过 `maxmemory` 时，即便键未过期，系统也会按策略强行驱逐有效键。

## 二、对象头复用结构与低内存开销设计

传统 LRU 与 LFU 依赖双向链表、哈希表或最小堆。在千万级小键驻留场景下，海量辅助指针会大幅压缩有效数据空间。

### 2.1 传统精确 LRU 内存瓶颈

精确 LRU 通常结合哈希表与双向链表。每次读写都需将节点移至链表头部，淘汰时则从尾部摘除。

64 位架构下，单节点仅 `prev` 与 `next` 指针就占 16 字节。假设存在 1,000 万个 32 字节小键，链表指针就需额外耗费约 160 MB 内存。

此外，高频读触发的链表重排会引发随机内存写，破坏 CPU 缓存局部性，并在持久化 Fork 期间放大写时复制开销。

### 2.2 24 位字段的双模式布局

为省去额外指针，Redis 将淘汰元数据嵌入 16 字节的 `redisObject` 结构体中。

该结构体包含 4 位 `type`、4 位 `encoding`、24 位复用字段 `lru`、32 位 `refcount` 与 64 位数据指针 `ptr`。

```text
redisObject (16 Bytes, 64-bit)
+--------+-------+--------------------+-------------+---------+
| type:4 | enc:4 | lru:24 (Shared)    | refcount:32 | ptr:64  |
+--------+-------+--------------------+-------------+---------+
                          |
           +--------------+--------------+
           |                             |
     [LRU: 24 bits]               [LFU: 16 + 8 bits]
+----------------------+      +-----------------+-------------+
| Timestamp (seconds)  |      | ldt:16 (min)    | logc:8      |
| 0 ~ 16,777,215 s     |      | 0 ~ 65,535 m    | Init: 5     |
| Wrap: ~194.18 days   |      | Wrap: ~45.51 d  | Max: 255    |
+----------------------+      +-----------------+-------------+
```

通过复用 `lru` 位域，Redis 在零额外内存字节开销下同时支持 LRU 与 LFU。

LRU 模式下，24 位字段记录秒级访问时钟快照，`2^24` 秒约 194.18 天，足以分辨冷热空闲时长。

LFU 模式下，高 16 位 `ldt` 存储分钟级衰减时间戳（约 45.51 天回绕），低 8 位 `logc` 存储 0～255 的对数频次。

## 三、近似 LRU 采样与候选池设计

放弃全局链表后，Redis 通过随机采样结合固定容量候选池（Eviction Pool）逼近精确 LRU 效果。

### 3.1 随机采样与淘汰池排序

早期版本每次仅抽取少量键并淘汰最老者，丢弃其余样本导致波动较大。Redis 3.0 起引入长度为 16 的有序淘汰池，按空闲时长升序排列。

淘汰时，引擎随机采样 `maxmemory-samples` 个键并计算空闲时间，若池未满或新键空闲大于池首最小值，则插入并挤出最小条目。

```python
LRU_CLOCK_MAX = (1 << 24) - 1
EVPOOL_SIZE = 16


def idle_sec(key_lru: int, now_clock: int) -> int:
    # 处理 24 位秒级时钟回绕
    if now_clock >= key_lru:
        return now_clock - key_lru
    return (LRU_CLOCK_MAX - key_lru) + now_clock


def fill_pool(pool: list, samples: list, now_clock: int) -> list:
    # pool 元素为 (idle, key)，按 idle 升序排列
    seen = {k for _, k in pool}
    for key, klru in samples:
        if key in seen:
            continue
        idle = idle_sec(klru, now_clock)
        if len(pool) < EVPOOL_SIZE or idle > pool[0][0]:
            pool.append((idle, key))
            pool.sort(key=lambda x: x[0])
            if len(pool) > EVPOOL_SIZE:
                seen.discard(pool.pop(0)[1])
            seen.add(key)
    return pool
```

填充完毕后，淘汰逻辑从池尾反向选取首个有效键删除并移出候选池，其余冷键保留至下一轮，显著提升累积近似精度。

全局时钟 `server.lruclock` 由 `serverCron` 按 `hz` 频率刷新（默认 100 毫秒），避免每次读请求调用 `gettimeofday`。

### 3.2 采样数配置与扫描污染

`maxmemory-samples` 默认值为 `5`，用于权衡淘汰精度与采样耗时。假设输入 100 万个键并叠加 16 槽位候选池：

- `maxmemory-samples = 3`：CPU 开销最低，适合写入极高频且对命中率波动不敏感的场景。
- `maxmemory-samples = 5`：经候选池跨轮累积后贴近精确 LRU，为多数场景的默认平衡点。
- `maxmemory-samples = 10`：更接近精确 LRU，但哈希桶采样耗时翻倍，通常无需设更高。

近似 LRU 仍存在“缓存污染”缺陷：若热点键 A 一小时内访问万次但最近闲置 30 秒，而冷键 B 仅 5 秒前被全表扫描读取 1 次，LRU 会优先驱逐 A，导致命中率骤降。

## 四、LFU 对数计数器与概率递增推导

LFU 以历史访问频次为依据。在仅 8 位（0～255）空间内同时区分百次与百万次访问，是 LFU 实现的核心难点。

### 4.1 概率递增公式与饱和曲线

若直接线性计数，键访问 255 次即饱和，无法区分普通热点与百万级热点。

Redis 采用类似 Morris 的对数概率递增算法：先求 `baseval = max(0, counter - LFU_INIT_VAL)`，再以概率 $p$ 决定是否加 1：

$$p = \frac{1}{\text{baseval} \times \text{lfu\_log\_factor} + 1}$$

每次访问取 $[0, 1)$ 均匀随机数 $r$，仅当 $r < p$ 时递增，直至 255。计数值越大递增越难，与访问量呈对数关系。

假设无衰减且初始值为 `LFU_INIT_VAL = 5`，升至目标值 $C$（令 $n = C - 5$）的期望访问次数推导如下：

$$E(C) = \sum_{k=0}^{n-1} (k \cdot f + 1) = f \cdot \frac{n(n-1)}{2} + n$$

其中 $f$ 为 `lfu-log-factor`。以下 Python 脚本用于复现不同因子下的期望访问次数：

```python
LFU_INIT_VAL = 5


def expected_hits(target_counter: int, log_factor: int) -> int:
    # 假设无时间衰减，计算从初始值 5 增至目标值的数学期望访问次数
    if target_counter <= LFU_INIT_VAL:
        return 0
    n = target_counter - LFU_INIT_VAL
    return log_factor * (n * (n - 1) // 2) + n


if __name__ == "__main__":
    targets = [10, 20, 50, 150, 255]
    for factor in [0, 1, 10, 100]:
        row = {c: expected_hits(c, factor) for c in targets}
        print(f"factor={factor:>3}: {row}")
```

将上述推导结果整理为下表（均为无衰减假设下的数学期望演示）：

| `lfu-log-factor` | 达到 `counter=10` | 达到 `counter=20` | 达到 `counter=50` | 达到 `counter=150` | 饱和 `counter=255` |
| --- | --- | --- | --- | --- | --- |
| `0`（线性计数） | 5 次 | 15 次 | 45 次 | 145 次 | 250 次 |
| `1` | 15 次 | 120 次 | 1,035 次 | 10,585 次 | 31,375 次 |
| `10`（默认值） | 105 次 | 1,065 次 | 9,945 次 | 104,545 次 | 311,500 次 |
| `100` | 1,005 次 | 10,515 次 | 99,045 次 | 1,044,145 次 | 3,112,750 次 |

由表可见，默认 `lfu-log-factor = 10` 在数百至数十万次访问区间均保持了清晰区分度，约 31 万次连续访问后才趋于饱和。

### 4.2 初始保护值与因子调优

新写入键若将 `logc` 设为 0 或 1，在高压淘汰期间极易“刚写即删”。因此 Redis 将新键初始值固定设为 `LFU_INIT_VAL = 5`。

该保护值赋予新键生存缓冲，使其优于长期未访问且计数值已衰减至 0～4 的陈旧键。调优 `lfu-log-factor` 时可参考以下原则：

- 业务整体 QPS 较低、热点总访问在数千至数万量级时，调小因子（如 `1` 或 `5`）有助于拉大冷热计数梯度。
- 存在秒杀或头部热搜等百万级超高并发热点时，调高因子（如 `50` 或 `100`）可避免次热键过早封顶于 255。

## 五、LFU 时间衰减机制与统一淘汰池

仅有递增的 LFU 会导致“历史热点僵化”：过时的高频键即使不再被访问，仍会长期霸占内存而阻碍新热点进入。

### 5.1 惰性衰减计算与周期回绕

Redis 通过 `lfu-decay-time`（单位分钟，默认 `1`）控制衰减速率：每闲置该时长即扣减 1 次计数，设为 `0` 则关闭衰减。

为避免后台全库扫描开销，Redis 采用惰性衰减，依托高 16 位 `ldt` 在两个时机动态扣减：

1. 客户端访问该键时：先依 `ldt` 与当前分钟差值完成衰减扣减，再执行概率递增并写回新时间戳与计数。
2. 淘汰采样命中该键时：实时计算衰减后的有效频次用于排序，防止过期高分键逃避淘汰。

由于 `ldt` 仅 16 位（约 45.51 天回绕），计算经过时长须兼容整数回绕。核心逻辑如下：

```python
LFU_LDT_MASK = 0xFFFF


def lfu_time_elapsed(ldt: int, now_minutes: int) -> int:
    # 计算 16 位分钟级时间戳的差值（兼容 45.51 天回绕）
    now = now_minutes & LFU_LDT_MASK
    if now >= ldt:
        return now - ldt
    return LFU_LDT_MASK - ldt + now


def lfu_decr_and_return(ldt: int, counter: int, now_min: int, decay_time: int) -> int:
    if decay_time <= 0:
        return counter
    elapsed = lfu_time_elapsed(ldt, now_min)
    num_periods = elapsed // decay_time
    if num_periods >= counter:
        return 0
    return counter - num_periods


def unified_eviction_score(decayed_counter: int) -> int:
    # 转换为与 LRU 空闲时间同向的淘汰优先级分值（越大越优先淘汰）
    return 255 - decayed_counter
```

若某键满值 `counter = 255` 后不再被访问，默认 `lfu-decay-time = 1` 时需连续闲置 255 分钟（约 4.25 小时）归零。

若业务呈现昼夜周期特征，将 `lfu-decay-time` 设为 `2` 或 `5` 可使热点记忆维持约 8.5 至 21 小时。

### 5.2 统一分值与淘汰池复用

Redis 将近似 LRU、近似 LFU 与 `volatile-ttl` 统一映射为单调递增的“淘汰紧迫度分值”，共同复用 16 槽位候选池：

- **LRU 策略**：直接采用近似空闲时长，越久未访问分值越大。
- **LFU 策略**：采用 `255 - decayed_counter`，有效频次越低则分值越大。
- **volatile-ttl 策略**：采用 `ULLONG_MAX - ttl`，剩余时间越短分值越大。

统一分值映射简化了核心淘汰分支，使跨轮保留与去重逻辑在不同策略间保持完全一致。

## 六、惰性释放与淘汰延迟抖动治理方案

淘汰选中目标键后的内存释放方式，直接影响单线程事件循环的尾延迟稳定性。

### 6.1 大键同步释放的阻塞风险

默认配置 `lazyfree-lazy-eviction no` 下，淘汰逻辑调用 `dbSyncDelete` 在主线程内同步释放键及其底层节点。

普通小键耗时仅在微秒级，但若淘汰了包含数十万元素的 Hash、List 或 ZSet 大键，主线程可能被阻塞数十毫秒乃至数秒，引发请求集体超时。

### 6.2 异步释放与淘汰韧性配置

Redis 4.0 起提供 Lazy Free 异步释放机制。开启 `lazyfree-lazy-eviction yes` 后，主线程调用 `dbAsyncDelete` 先以 $O(1)$ 将键从字典摘除。

对于释放代价超过阈值（默认 64 个元素）的集合大键，主线程将其投递至后台 `bio_lazy_free` 线程异步回收，自身立即恢复请求处理。

Redis 6.2 新增 `maxmemory-eviction-tenacity`（0～100，默认 `10`），用于限制单次淘汰循环时间预算：

- 设为 `0` 时最低延迟容忍，仅执行极少淘汰尝试。
- 设为默认 `10` 时，单次循环上限约数百微秒，兼顾回收速度与低抖动。
- 设为 `100` 时持续淘汰直至内存回落，适合严控内存峰值且容忍写入毛刺的场景。

以下 YAML 模板展示了缓存型实例的推荐淘汰与异步释放配置：

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: redis-cache-config
data:
  redis.conf: |
    maxmemory 8gb
    maxmemory-policy allkeys-lfu
    maxmemory-samples 5
    lfu-log-factor 10
    lfu-decay-time 1
    lazyfree-lazy-eviction yes
    lazyfree-lazy-expire yes
    lazyfree-lazy-server-del yes
    maxmemory-eviction-tenacity 10
    replica-ignore-maxmemory yes
```

开启 `lazyfree-lazy-eviction yes` 后，因后台释放存在微小延迟，高吞吐大对象写入时已用内存可能短暂小幅超过 `maxmemory`。

因此，规划 `maxmemory` 时通常应控制在可用内存的 70%～75% 以内，为异步队列、复制缓冲区与持久化 Fork 预留余量。

## 七、业务场景选型对比与运行时切换约束

策略选型必须紧贴业务键空间的访问分布特征与数据持久性要求，不存在普适的单一最优解。

### 7.1 典型缓存模式的策略映射

下表从判据、扫描抗性、退潮速度与适用业务等六个维度对比四种主流淘汰策略：

| 对比维度 | 近似 LRU | 近似 LFU | 随机淘汰（Random） | 最小 TTL（volatile-ttl） |
| --- | --- | --- | --- | --- |
| 核心筛选判据 | 最近一次访问空闲时长 | 衰减后的对数访问频次 | 均匀伪随机抽样 | 距离过期剩余时间 |
| 突发扫描抗性 | 弱，易被全量扫描污染 | 强，单次扫描难以超越热点 | 中，无状态区分 | 无关访问模式 |
| 热点退潮响应 | 快，无访问即拉长空闲时间 | 受 `lfu-decay-time` 控制 | 无感知 | 仅受固定 TTL 控制 |
| 新建键保护机制 | 天然视为最新访问 | 依赖 `LFU_INIT_VAL = 5` | 无保护 | 依赖初始 TTL 长度 |
| 元数据与计算开销 | 24 位时钟 + 采样排序 | 16+8 位运算 + 概率生成 | 最低，无需排序 | 读取过期字典比较 |
| 典型业务场景 | 会话状态、近期活跃时间线 | 商品详情、热点资讯、配置缓存 | 均匀哈希访问、压测打底 | 明确分层生命周期的临时数据 |

选型时可遵循三条清晰边界：

1. **纯缓存选 `allkeys-*`，混存慎选 `volatile-*`**：数据可由下游重建时优先 `allkeys-*`，避免漏设 TTL 引发 OOM；混存场景选用 `volatile-*` 并监控无 TTL 键占比。
2. **强幂律选 LFU，强时间局部性选 LRU**：商品详情等二八热点且伴随定时扫描的场景宜用 `allkeys-lfu`；会话等时效贬值数据宜用 `allkeys-lru`。
3. **关键状态严禁自动淘汰**：分布式锁、限流计数与队列状态须物理隔离并保持 `noeviction`。

### 7.2 在线切换策略的隐性风险

通过 `CONFIG SET maxmemory-policy` 可在线热切策略，但 LRU 与 LFU 互切存在底层位域语义冲突风险。

因 `redisObject.lru` 编码格式完全不同，从 LRU 切至 LFU 时，存量键原有的 24 位秒级时间戳不会重置，而是会被误解码为“16 位分钟时间戳 + 8 位频次”。

该错位会引发短期淘汰顺序紊乱（反之亦然），直至存量键被重新访问刷新或自然汰换后才会逐步收敛。

排查切换后的冷热分布时，可用 Lua 脚本配合 `OBJECT FREQ` 或 `OBJECT IDLETIME` 无侵入抽检（不会刷新访问统计）：

```lua
-- KEYS: 无; ARGV[1]: 模式("lfu"或"lru"), ARGV[2]: 采样游标, ARGV[3]: 扫描步长
local mode = ARGV[1]
local cursor = ARGV[2] or "0"
local count = tonumber(ARGV[3]) or 50
local scan_res = redis.call("SCAN", cursor, "COUNT", count)
local next_cursor = scan_res[1]
local keys = scan_res[2]
local report = {}

for _, k in ipairs(keys) do
    local metric = (mode == "lfu")
        and redis.call("OBJECT", "FREQ", k)
        or redis.call("OBJECT", "IDLETIME", k)
    local ttl = redis.call("TTL", k)
    table.insert(report, k .. ":" .. tostring(metric) .. ":ttl=" .. tostring(ttl))
end
return {next_cursor, report}
```

若业务对短期命中率波动敏感，建议在低峰期切换或通过双写新集群平滑迁移，避免高峰期直接翻转位域语义。

## 八、关键指标监控体系与上线检查清单

缺少可观测性护航时，隐性内存淘汰可能造成命中率持续滑坡与下游负载攀升，而无明显接口报错。

### 8.1 核心内存与命中率观测

运维排查可通过 `redis-cli` 提取核心运行时指标与生效参数，快速定位内存压力来源：

```bash
# 1. 查看内存使用、上限与碎片率
redis-cli INFO memory | grep -E "used_memory_human|maxmemory_human|maxmemory_policy|mem_fragmentation_ratio"

# 2. 查看累计淘汰键数与缓存命中统计
redis-cli INFO stats | grep -E "evicted_keys|expired_keys|keyspace_hits|keyspace_misses"

# 3. 核对当前生效的淘汰与 LFU 参数
redis-cli CONFIG GET "maxmemory*"
redis-cli CONFIG GET "lfu*"
redis-cli CONFIG GET "lazyfree-lazy-eviction"

# 4. 动态微调采样参数并回写配置文件
redis-cli CONFIG SET maxmemory-samples 8
redis-cli CONFIG REWRITE
```

监控告警应重点跟踪四个衍生维度：

- **内存水位**：`used_memory / maxmemory` 持续高于 85% 预示进入淘汰区，需评估扩容或减容。
- **淘汰速率**：`rate(evicted_keys)` 陡增通常源自突发写入、异常重试或大键膨胀。
- **缓存命中率**：`keyspace_hits / (keyspace_hits + keyspace_misses)` 随淘汰上升而下滑，说明工作集超出容量，须横向分片或扩容。
- **内存碎片率**：`used_memory_rss / used_memory` 持续大于 1.5 时，可评估开启 `activedefrag yes`。

以下 JSON 演示四类 Prometheus 基础告警阈值定义（数值为通用假设输入，上线前需按基线校准）：

```json
{
  "alert_group": "redis_memory_eviction",
  "rules": [
    {
      "name": "RedisMemoryHighUsage",
      "expr": "redis_memory_used_bytes / redis_memory_max_bytes > 0.85",
      "for": "5m",
      "severity": "warning"
    },
    {
      "name": "RedisEvictionSpike",
      "expr": "rate(redis_evicted_keys_total[5m]) > 100",
      "for": "3m",
      "severity": "warning"
    },
    {
      "name": "RedisHitRateDrop",
      "expr": "rate(redis_keyspace_hits_total[5m]) / (rate(redis_keyspace_hits_total[5m]) + rate(redis_keyspace_misses_total[5m])) < 0.85",
      "for": "5m",
      "severity": "critical"
    },
    {
      "name": "RedisFragmentationHigh",
      "expr": "redis_mem_fragmentation_ratio > 1.5",
      "for": "15m",
      "severity": "warning"
    }
  ]
}
```

### 8.2 核心要点总结与检查清单

Redis 内存淘汰体系的设计要点可归纳为四项：

1. **零额外指针**：利用 `redisObject` 24 位复用字段，省去传统链表与堆结构的庞大指针开销。
2. **采样加候选池**：`maxmemory-samples` 配合 16 槽位有序池及统一分值映射，兼顾低 CPU 开销与近似精度。
3. **对数计数与衰减**：LFU 以概率递增压缩频次至 8 位，以 `LFU_INIT_VAL = 5` 保护新键，并以 16 位时钟惰性衰减。
4. **延迟协同治理**：结合 `lazyfree-lazy-eviction` 与 `maxmemory-eviction-tenacity`，抑制大键回收引发的主线程毛刺。

上线或变更淘汰策略前，建议逐项核对以下检查清单：

- **容量余量**：`maxmemory` 已显式设值且不超过可用内存 70%～75%，为复制与持久化预留安全余量。
- **策略边界**：纯缓存用 `allkeys-*`，关键状态用 `noeviction` 隔离；`volatile-*` 须确保可淘汰键均设 TTL。
- **延迟治理**：启用 `lazyfree-lazy-eviction yes` 与 `lazyfree-lazy-expire yes`，配置合理时间片并定期治理大键。
- **参数与持久化**：LFU 因子与衰减周期匹配业务模型，且已执行 `CONFIG REWRITE` 防止重启配置回退。
- **告警闭环**：内存水位、淘汰速率、命中率与碎片率均已接入监控告警，并具备扩容及降级预案。
