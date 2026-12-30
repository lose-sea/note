# Redis Sorted Set 跳表与哈希表双结构解析：范围查询与内存代价

> 在内存数据库场景中，有序集合同时面临按成员精确查分值、按分值或排名执行区间扫描，以及控制大规模元素内存占用三类诉求。单一结构难以兼顾 $O(1)$ 点查与有序遍历，这是 Redis Sorted Set 采用跳表（Skiplist）与哈希表（Dict）双结构协同设计的根本动因。

## 一、双结构设计的查询复杂度权衡

Redis 中的 Sorted Set（常简称为 ZSet）为每个唯一成员（Member）关联一个双精度浮点型分值（Score），并按分值升序维护全局有序性。

当元素规模超出紧凑编码阈值后，底层编码切换为 `OBJ_ENCODING_SKIPLIST`。顶层结构体 `zset` 同时持有字典 `dict` 与跳表 `zskiplist` 两份索引。

### 1.1 单一结构的性能瓶颈

若底层仅使用哈希表，`ZSCORE` 与成员查重可达到均摊 $O(1)$。但散列存储不具备有序性，执行 `ZRANGE` 或 `ZRANGEBYSCORE` 时必须全表扫描并排序，复杂度退化为 $O(N \log N)$，极易阻塞单线程事件循环。

若底层仅使用跳表，按分值插入、删除与区间扫描均可稳定在 $O(\log N)$ 或 $O(\log N + M)$。但跳表以分值为第一排序键，执行 `ZSCORE` 按成员名查分值时只能退化为 $O(N)$ 顺序扫描。

即便将跳表替换为红黑树，仍无法以成员名在 $O(1)$ 内完成分值点查，且中序区间遍历的回溯开销更高。

### 1.2 双索引协同的读写分工

为兼顾点查与范围扫描，Redis 将 `dict` 与 `zskiplist` 组合维护。`dict` 映射成员到分值，`zskiplist` 维护按分值升序排列的多级索引链表。

```mermaid
flowchart LR
    Z["zset 顶层对象 (OBJ_ENCODING_SKIPLIST)"] --> D["dict 哈希表 (member -> score)"]
    Z --> S["zskiplist 跳表 (按 score 与 member 排序)"]
    D --> E1["dictEntry 节点 (key 指向共享 SDS)"]
    S --> N1["zskiplistNode 节点 (ele 指向共享 SDS)"]
    E1 -. "共享指针" .-> SDS["SDS 成员字符串对象"]
    N1 -. "共享指针" .-> SDS
    E1 -. "val 指向节点内 score" .-> SC["double score (8 B)"]
    N1 --> SC
```

两者通过指针共享避免双份存储开销：`dictEntry.key` 与 `zskiplistNode.ele` 指向同一份 SDS 字符串，而 `dictEntry.v` 直接引用跳表节点内的 `score`，避免额外堆分配。

执行 `ZADD` 更新已有成员分值时，引擎先经 `dict` 以 $O(1)$ 取出旧分值，再携带旧分值与成员名在跳表中执行 $O(\log N)$ 定位与更新。

| 核心命令 | 纯哈希表复杂度 | 纯跳表复杂度 | 红黑树单结构 | Redis 双结构（Dict + Skiplist） |
| --- | --- | --- | --- | --- |
| `ZSCORE` 查分值 | $O(1)$ | $O(N)$ | $O(N)$ | $O(1)$，直接命中 `dict` |
| `ZADD` 写入更新 | $O(1)$ | $O(N)$ 查重 + $O(\log N)$ | $O(N)$ 查重 + $O(\log N)$ | $O(\log N)$，`dict` 查重 + 跳表定位 |
| `ZREM` 删除成员 | $O(1)$ | $O(N)$ | $O(N)$ | $O(\log N)$，`dict` 取分值后删跳表 |
| `ZRANGEBYSCORE` | $O(N \log N)$ | $O(\log N + M)$ | $O(\log N + M)$ | $O(\log N + M)$，定位后线性扫描 |
| `ZRANK` 查排名 | $O(N \log N)$ | $O(N)$ | $O(N)$ | $O(\log N)$，`dict` 取分值 + 累加 `span` |

通过该分工，双结构以额外的指针与哈希槽内存，换取了点查、更新、排名与范围扫描全链路的可预测延迟。

## 二、跳表节点布局与随机层高机制

Redis 对标准跳表进行了工程化改造，增加了底层后退指针、每层跨度计数、同分值字典序二级比较，以及 32 级最大层高上限。

### 2.1 节点字段与跨度span

在 Redis 源码（`server.h`）中，`zskiplist` 表头记录头节点 `header`、尾节点 `tail`、元素总数 `length` 与当前最大层高 `level`。

每个 `zskiplistNode` 包含成员指针 `ele`、双精度 `score`、前驱指针 `backward` 以及柔性数组 `level[]`。数组每项为 `zskiplistLevel`，由前进指针 `forward` 与跨度 `span` 构成。

```text
zskiplistNode (64位平台字段布局)
+---------------------------+ offset 0
| sds ele           (8 B)   | -> 共享成员字符串
+---------------------------+ offset 8
| double score      (8 B)   | -> IEEE 754 双精度分值
+---------------------------+ offset 16
| *backward         (8 B)   | -> Level 0 前驱指针
+---------------------------+ offset 24
| level[0]: *forward (8 B)  | -> 第 1 层前进指针
|           span     (8 B)  | -> 跨越的底层节点数
+---------------------------+ offset 40
| level[1]: *forward (8 B)  | -> 第 2 层前进指针(按需)
|           span     (8 B)  | -> 对应跨度计数
+---------------------------+
```

`backward` 仅存在于最底层（Level 0），构成双向链表，使逆序范围查询可直接从 `tail` 或区间右边界向前线性回溯。

`span` 记录当前层从本节点跳至 `forward` 所跨越的底层步数（`forward` 为空时置 0），它是 $O(\log N)$ 排名定位的算法基础。

在插入或删除节点时，跳表会先通过 `update[]` 数组记录每一层的前驱节点，并借助 `rank[]` 数组同步记录搜索路径上各层的累计位次，从而在调整前进指针的同时完成所有受影响层跨度值的增量修正。

### 2.2 幂律分布与层高随机算法

跳表以概率分布替代严格旋转平衡。插入新节点时，`zslRandomLevel` 依据 `ZSKIPLIST_P = 0.25` 与 `ZSKIPLIST_MAXLEVEL = 32` 确定层高：初始为 1，每次以 25% 概率加 1，直至失败或达到上限。

层高 $L$ 服从几何分布 $P(L=k) = (1-p)p^{k-1}$。当 $p=0.25$ 时，75% 的节点仅有 1 层，18.75% 有 2 层，平均层高期望为 $E[L] = \frac{1}{1-p} \approx 1.333$。相较于 $p=0.5$（期望 2.0），该参数可节省约 33% 的索引层内存。

以下脚本以假设输入 100,000 个节点为样本，演示 `zslRandomLevel` 的分布与平均层高：

```python
import random
from collections import Counter

MAX_LEVEL, P = 32, 0.25

def zsl_random_level(rng: random.Random) -> int:
    level = 1
    while rng.random() < P and level < MAX_LEVEL:
        level += 1
    return level

# 假设输入：固定种子生成 100,000 个节点用于概率推导演示
rng = random.Random(42)
n = 100_000
counts = Counter(zsl_random_level(rng) for _ in range(n))
avg = sum(k * v for k, v in counts.items()) / n
print(f"假设样本={n}, 平均层高={avg:.4f}, 理论期望=1.3333")
for lv in range(1, 6):
    print(f"Level {lv}: {counts[lv] / n:.4%}")
```

上述推导演示表明，绝大多数节点的 `level[]` 长度仅为 1 或 2，高层指针稀疏分布，既保持对数级查找深度又抑制了指针膨胀。

### 2.3 同分值元素的字典序比较

ZSet 允许多个成员拥有相同 `score`。节点比较时优先对比 `score` 数值；当 `score` 相等时，调用 `sdscmp` 对成员字节序列执行二进制字典序比较。

由于 `dict` 保证成员唯一，联合键 `(score, ele)` 构成严格全序。当所有元素分值均设为 0 时，跳表即表现为按成员字典序排列的索引，这正是 `ZRANGEBYLEX` 成立的前提。

## 三、范围查询与排名定位的执行路径

无论是按分值、位次还是字典序切片，ZSet 底层均遵循“高层跨步逼近起点，底层连续收集结果”的两阶段执行模型。

### 3.1 按分值区间的定位与遍历

执行 `ZRANGE key min max BYSCORE` 时，引擎先以 `zslIsInRange` 检查 `[min, max]` 与跳表首尾分值是否有交集。若无交集，则在 $O(1)$ 内直接返回空集。

存在交集时，搜索从 `header` 的最高有效层 `level - 1` 出发：在当前层只要 `forward` 仍位于 `min` 左侧即向右推进；否则下降一层继续探测，直至落地到 Level 0 首个满足下界的节点。

```mermaid
flowchart TD
    A["开始: zslFirstInRange(min, max)"] --> B{"zslIsInRange 检查交集"}
    B -- "无交集" --> Z1["O(1) 返回空集"]
    B -- "有交集" --> C["从 header 最高层 level-1 出发"]
    C --> D{"forward 仍在 min 左侧"}
    D -- "是" --> E["水平右移并累加 span"]
    E --> D
    D -- "否" --> F{"当前层 > 0"}
    F -- "是" --> G["层高减 1 向下逼近"]
    G --> D
    F -- "否" --> H["命中 Level 0 首个满足 min 节点"]
    H --> I["沿 forward 顺序收集至越过 max 或达 LIMIT"]
```

定位起点耗时 $O(\log N)$。随后引擎沿 Level 0 的 `forward` 线性收集 $M$ 个元素直至越界或命中 `LIMIT`，总复杂度为 $O(\log N + M)$。

### 3.2 跨度累加实现快速排名计算

执行 `ZRANK key member` 时，引擎先通过 `dict` 以 $O(1)$ 查得 `score`，再调用 `zslGetRank` 在跳表中检索 `(score, member)`。

每当在某一层沿 `forward` 水平移动一步，算法便将对应 `span` 累加至 `rank` 变量。命中目标节点时，累计 `rank - 1` 即为 0 起始排名。

同理，`ZRANGE key start stop` 调用 `zslGetElementByRank(start + 1)`，依据累计跨度在 $O(\log N)$ 内直接跳转至第 `start` 个节点，避免了深分页时的前序线性跳过。

### 3.3 倒序遍历与字典序范围检索

对于带 `REV` 修饰的倒序查询，引擎调用 `zslLastInRange` 在 $O(\log N)$ 内定位区间右边界，随后沿 `backward` 逆向遍历收集元素，复杂度同为 $O(\log N + M)$。

若仅需统计分值区间内的元素总数，应优先使用 `ZCOUNT`。该命令通过计算区间首尾节点的位次差，在 $O(\log N)$ 内完成统计，无需遍历中间元素。

以下命令演示了 Redis 7.x 中范围查询、排名检索与底层编码观测方式：

```bash
# 写入示例数据并检查底层编码
redis-cli ZADD rank:game 1200 "u:1001" 1580 "u:1002" 1580 "u:1003" 2100 "u:1004"
redis-cli OBJECT ENCODING rank:game

# 按分值区间正序查询并限制返回条数
redis-cli ZRANGE rank:game 1200 2000 BYSCORE WITHSCORES LIMIT 0 10

# 倒序取前 3 名、查精确排名与区间计数
redis-cli ZRANGE rank:game 0 2 REV WITHSCORES
redis-cli ZRANK rank:game "u:1003"
redis-cli ZCOUNT rank:game 1200 2000

# 观测单 Key 内存占用（生产大 Key 应保留默认采样）
redis-cli MEMORY USAGE rank:game SAMPLES 0
```

在生产环境中对百万级大 Key 执行 `MEMORY USAGE` 时，应避免将 `SAMPLES` 设为 `0`，以防全量遍历所有节点阻塞主线程。

## 四、紧凑编码与双结构的阈值转换

若仅含十余个元素的小型集合也分配哈希表与多层跳表节点，指针元数据将远超有效数据。因此 Redis 为小规模 ZSet 引入了紧凑编码。

### 4.1 紧凑编码的连续内存布局

Redis 7.0 起全面以 `listpack`（`OBJ_ENCODING_LISTPACK`）替代早期 `ziplist`，彻底消除了因前驱长度字段变动引发的连锁更新（Cascade Update）隐患。

在 `listpack` 中，成员与分值成对交替存放于一块连续字节数组内并按分值有序排列。条目仅记录自身类型头、载荷与长度尾标，完全不保存 8 字节内存指针。

连续布局带来极佳的 CPU 缓存行命中率。元素较少时，顺序扫描紧凑字节数组的耗时往往低于跳表的离散指针跳转。

### 4.2 编码升级的触发条件与单向性

新建 ZSet 默认使用 `listpack` 编码，每次写入均检查以下两项阈值：

- 集合元素数不超过 `zset-max-listpack-entries`（默认 `128`）。
- 任意成员字节长度不超过 `zset-max-listpack-value`（默认 `64`）。

一旦任一条件被突破，Redis 立即调用 `zsetConvert` 分配 `dict` 与 `zskiplist`，迁移全部元素并释放原 `listpack`。

**该编码升级是单向不可逆的**。即便后续删除元素使基数回落至阈值以内，底层仍保持 `OBJ_ENCODING_SKIPLIST` 编码，不会自动退回 `listpack`。

这种单向设计避免了元素数在临界点上下频繁波动时触发反复的编码来回重建与抖动。若某业务键曾经历突发峰值写入而后长期仅保留少量元素，需在低峰期通过重命名或重建新键的方式重新回收紧凑编码带来的内存收益。

以下 YAML 片段展示了容器化部署中调整紧凑编码阈值与异步释放参数的常见配置：

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: redis-zset-tuning
data:
  redis.conf: |
    # listpack 升级为 skiplist 的双阈值
    zset-max-listpack-entries 256
    zset-max-listpack-value 64

    # 启用异步释放，避免大跳表删除阻塞主线程
    lazyfree-lazy-eviction yes
    lazyfree-lazy-expire yes
    lazyfree-lazy-server-del yes
    activedefrag yes
```

适当提高 `zset-max-listpack-entries` 可显著压缩中小集合内存，但通常不建议超过 512，否则每次写入触发的连续内存重分配与字节搬移会拉高写延迟。

| 对比维度 | `OBJ_ENCODING_LISTPACK`（Redis 7.0+） | `OBJ_ENCODING_SKIPLIST`（Dict + Skiplist） |
| --- | --- | --- |
| 内存布局 | 单块连续字节数组，成对交替存储 | 离散堆节点，哈希槽与多层指针互联 |
| 元数据开销 | 极低，无 8 字节指针 | 较高，含节点结构体、柔性层与哈希槽 |
| 读写复杂度 | $O(N)$ 线性扫描与内存搬移 | $O(1)$ 点查，$O(\log N)$ 定位写入 |
| 缓存局部性 | 极高，连续访问友好 | 较低，随机指针跳转易发生缓存未命中 |
| 转换方向 | 超阈值自动升级为 skiplist | 单向不可逆，删减元素不回退 |

## 五、双结构内存代价的定量拆分模型

在 64 位系统与 jemalloc 分配器下，双结构的真实内存远高于“成员长度 + 8 字节分值”。指针元数据、分配器档位对齐与哈希桶冗余共同构成显著的内存放大。

### 5.1 单节点与哈希槽的字节拆解

在 64 位 Redis 7.x 中，`OBJ_ENCODING_SKIPLIST` 的每个元素主要对应四块动态内存：

1. **共享 SDS 字符串**：常见短 ID 使用 `sdshdr8`，含 3 字节头、字符串主体与 1 字节 `\0`。
2. **跳表节点 `zskiplistNode`**：固定部分 24 字节（`ele`、`score`、`backward` 各 8 字节），柔性数组 `level[]` 每层 16 字节（`forward` 与 `span` 各 8 字节）。
3. **哈希节点 `dictEntry`**：含 `key`、`v`、`next` 三个 8 字节字段，共 24 字节。
4. **哈希桶数组 `dictht.table`**：长度为不小于元素数的最小 2 的幂次，每槽占 8 字节指针。

### 5.2 内存分配器对齐与指针放大

jemalloc 按预定义档位（8、16、24、32、48、64、80、96 字节等）向上取整分配内存。

对 `zskiplistNode` 而言：1 层节点原始为 40 字节，对齐至 **48 字节**；2 层节点原始为 56 字节，对齐至 **64 字节**；3 层节点原始为 72 字节，对齐至 **80 字节**。按 $p = 0.25$ 的几何分布加权期望为：

$$E[\text{Node}] = 48 \times 0.75 + 64 \times 0.1875 + 80 \times 0.046875 + \dots \approx 53.33\text{ B}$$

对于 16 字节成员（如 `user:00000123456`），`sdshdr8` 原始占 $3 + 16 + 1 = 20$ 字节，对齐至 **24 字节**档位；若成员增至 29 字节（原始 33 字节），则会直接跃升至 **48 字节**档位。

### 5.3 假设规模下的总内存估算

以下基于明确标注的**假设输入**执行容量推导演示：假设单个 ZSet 存放 `1,000,000` 个元素，每个成员固定 16 字节，运行于 64 位 Redis 7.x（jemalloc）且处于非扩容稳态。

容纳 100 万元素的最小 2 的幂次哈希桶为 $2^{20} = 1,048,576$，桶数组占 $8.00\text{ MiB}$（均摊约 8.39 字节/元素）。

| 内存组成项（假设输入：100 万元素、16B 成员） | 原始估算 | jemalloc 对齐后单元素 | 100 万元素小计 | 占比 |
| --- | --- | --- | --- | --- |
| 共享成员 SDS（`sdshdr8`） | 20.00 B | 24.00 B | 22.89 MiB | 21.87% |
| 跳表节点（期望 1.33 层） | 45.33 B | 53.33 B | 50.86 MiB | 48.61% |
| 哈希节点 `dictEntry` | 24.00 B | 24.00 B | 22.89 MiB | 21.87% |
| 哈希桶数组（$2^{20}$ 槽） | 8.39 B | 8.39 B | 8.00 MiB | 7.65% |
| **稳态合计** | **97.72 B** | **109.72 B** | **104.64 MiB** | **100.00%** |

该假设输入下，纯有效载荷仅 $(16 + 8) \times 10^6\text{ B} \approx 22.89\text{ MiB}$，而双结构稳态总内存达 **104.64 MiB**，**内存放大倍数约 4.57 倍**。

当元素数跨过 $2^{20}$ 触发渐进式 Rehash 时，新旧两张桶数组并存，仅桶数组瞬时占用便会额外增加 16 MiB。容量评估工具可输出如下结构化估算模型：

```json
{
  "model_type": "hypothetical_capacity_estimate",
  "assumptions": {
    "arch_bits": 64,
    "allocator": "jemalloc",
    "cardinality": 1000000,
    "member_bytes": 16,
    "skiplist_p": 0.25
  },
  "per_element_bytes": {
    "raw_payload": 24.0,
    "sds_aligned": 24.0,
    "zskiplist_node_expected": 53.33,
    "dict_entry_aligned": 24.0,
    "hash_bucket_amortized": 8.39,
    "total_steady_state": 109.72
  },
  "total_mib_steady": 104.64,
  "rehash_peak_extra_mib": 16.0,
  "amplification_ratio": 4.57
}
```

由此可见，短成员场景中跳表节点占近半数内存；若将冗长 JSON 直接写入成员字符串，SDS 档位放大效应将进一步推高总体内存成本。

## 六、跳表与B+树及红黑树的工程对比

有序索引常见选型包括红黑树、B+ 树与跳表。Redis 在纯内存环境下选用跳表，是对范围扫描效率、空间密度与实现复杂度的综合取舍。

### 6.1 范围扫描的局部性差异

B+ 树通过大扇出降低树高，核心目的是减少磁盘页随机 I/O。但 Redis 数据常驻内存，B+ 树节点页内数组在插入分裂时需频繁搬移字节，且对变长 SDS 成员的页内空间管理较为复杂。

相较于红黑树依赖父指针或栈进行中序回溯，跳表定位起点后只需沿 `level[0].forward` 单向推进，范围扫描路径更直接，代码分支更少。

以下 SQL 对照了关系型数据库在 B+ 树联合索引上执行深度分页时的典型行为：

```sql
-- 关系型数据库基于 B+ 树索引 (score, member) 的深分页
-- OFFSET 越大，存储引擎扫描并丢弃的前序记录越多
SELECT member, score
FROM game_leaderboard
WHERE score BETWEEN 1200 AND 2000
ORDER BY score DESC, member ASC
LIMIT 20 OFFSET 50000;

-- 常见优化：改写为游标分页（Keyset Pagination）避免深 OFFSET
SELECT member, score
FROM game_leaderboard
WHERE (score < 1580) OR (score = 1580 AND member > 'u:1003')
ORDER BY score DESC, member ASC
LIMIT 20;
```

标准 B+ 树二级索引通常不在非叶子节点维护子树精确计数（高并发下易引发父节点锁热点），因而难以像 Redis 跳表那样借助 `span` 在 $O(\log N)$ 内直接跳转至指定排名。

### 6.2 并发改造与实现复杂度取舍

从工程维护看，支持范围查询与排名的跳表实现仅需数百行代码，远比维护子树大小与旋转重平衡的顺序统计红黑树简洁。

在指针开销上，支持排名的红黑树节点需保存左右子指针、父指针、颜色位及子树计数，单节点占用并不低于 $p=0.25$ 的跳表。同时，跳表局部修改的特性使其在并发引擎中更易扩展细粒度锁或无锁结构。

需要补充的是，跳表的查询路径虽然依赖随机数生成器，但在大样本统计意义下出现极端退化层高分布的概率极低；相较于平衡树每次插入删除可能引发自底向上的多级旋转，跳表的写入操作仅修改局部有限层数的前驱链接，整体尾延迟表现更平稳。

## 七、高频业务场景与内存优化实践

将双结构特性转化为工程实践，核心在于控制成员体积、限制单 Key 基数、隔离慢查询风险并确保多步操作原子性。

### 7.1 排行榜与延迟队列的设计要点

实时排行榜应仅在 `member` 中保存短 ID，将昵称、头像等扩展属性拆分至独立 Hash 缓存，把单成员 SDS 控制在 16～24 字节档位内。

若同分值需按先到达者优先排序，可将时间戳编码进复合分值。需注意 IEEE 754 双精度浮点数仅保证 **53 位二进制有效整数精度**（上限 $2^{53}-1 \approx 9 \times 10^{15}$），拼接高位分值与低位时间戳时超限会导致低位截断与排序错乱。

### 7.2 大Key拆分与非阻塞清理

单 ZSet 膨胀至数百万级会在主从同步、槽位迁移与过期回收时触发明显延迟抖动。建议按时间窗口（如按天/小时）或业务维度分桶拆分，中小分桶还可留在 `listpack` 编码内节省空间。

清理大型 ZSet 严禁直接执行同步 `DEL`。应使用 `UNLINK` 交由后台线程异步释放，或通过 `ZREMRANGEBYRANK` / `ZREMRANGEBYSCORE` 按每次 500～1,000 条分批裁剪。

在多键聚合计算场景中，使用 `ZUNIONSTORE` 或 `ZINTERSTORE` 对多个大型有序集合执行交并集运算同样具有较高计算复杂度。为避免阻塞在线请求，建议将聚合结果缓存至独立目标键并设置合理过期时间，或在只读副本节点分担离线统计查询。

### 7.3 原子出队与分桶控容方案

使用 ZSet 构建延迟队列时，以到期毫秒时间戳作为 `score`。若客户端拆分执行 `ZRANGEBYSCORE` 与 `ZREM`，多消费者并发下会出现重复消费竞态。

借助 Lua 脚本可将拉取与移除合并为单次原子操作（单条弹出场景也可评估 `ZPOPMIN`）：

```lua
-- KEYS[1]: 延迟队列 ZSet Key
-- ARGV[1]: 当前毫秒时间戳 (max_score)
-- ARGV[2]: 单次批量拉取上限 (limit)
local tasks = redis.call(
    'ZRANGEBYSCORE', KEYS[1], '-inf', ARGV[1], 'LIMIT', 0, tonumber(ARGV[2])
)
if #tasks > 0 then
    redis.call('ZREM', KEYS[1], unpack(tasks))
end
return tasks
```

脚本通过 `LIMIT` 限制单次弹出规模（如假设每次上限 50 条），既避免重复领取，也防止海量任务同时到期导致脚本执行超时。对于滑动窗口类 Key，写入后应同步裁剪过期成员并刷新 `EXPIRE`，防止僵尸数据无限累积。

## 八、核心技术要点与上线检查清单

### 8.1 双结构机制核心结论汇总

- **读写分工互补**：`dict` 保证 $O(1)$ 点查，`zskiplist` 保证 $O(\log N + M)$ 范围扫描与 $O(\log N)$ 排名计算，两者共享 SDS 指针降低冗余。
- **概率与跨度设计**：$p = 0.25$ 使期望层高收敛至 1.33 层，平衡查询深度与指针体积；`span` 跨度字段消除排名查询的线性遍历开销。
- **紧凑编码单向升级**：小集合依托 `listpack` 获得高缓存命中率与低元数据占用，越过阈值升级为双结构后删减元素不会自动降级。
- **内存放大需纳入预算**：64 位 jemalloc 环境下，短成员双结构稳态占用约为有效载荷的 4～5 倍，且需为渐进式 Rehash 预留桶数组峰值余量。

### 8.2 生产环境上线检查清单

在核心业务上线前，可对照以下检查清单逐项核验配置与容量基线：

| 检查维度 | 核查指标与配置项 | 风险阈值与处理建议 | 推荐验证手段 |
| --- | --- | --- | --- |
| 编码阈值 | `zset-max-listpack-entries` / `value` | 建议 entries 保持 128～256、value ≤ 64B，防写抖动 | `OBJECT ENCODING` 抽检 |
| 成员与精度 | 成员字节数与 `score` 整数位数 | 仅存短 ID（尽量 ≤ 24B）；复合分值不超 $2^{53}-1$ | 代码评审与边界单测 |
| 基数与分桶 | 单 Key 元素数（`ZCARD`） | 单 Key 控制在 10 万级内，超百万优先分片分桶 | `ZCARD` 与 `--bigkeys` |
| 慢查询防护 | 无界范围扫描与全量拉取 | 禁用大 Key `ZRANGE 0 -1`；强制 `LIMIT` 或 `ZSCAN` | `SLOWLOG GET` 审计 |
| 容量与扩容 | 稳态放大倍数与 Rehash 峰值 | 按假设模型预留 ≥ 5 倍载荷并叠加 20%～30% 余量 | `MEMORY USAGE` 与 `INFO` |
| 非阻塞清理 | `lazyfree-lazy-*` 与删除方式 | 开启异步释放；大 Key 用 `UNLINK` 或分批裁剪 | 核对 `redis.conf` |
