# Redis 数据结构底层实战：String、Hash 与 ZSet 的编码原理与选型

> 同样是 `SET user:1` 和 `HSET profile:1`，内存占用可能相差 8 倍；同样是有序集合，列表长度过千之后延迟曲线会突然变陡。Redis 的表面 API 极其简单，真正决定性能与容量的，是藏在键背后的那套对象系统与编码切换机制。看懂 `OBJECT ENCODING`，你才算真正开始用 Redis。

## 一、对象系统与编码起点解析

### 1.1 对象结构解析

在 Redis 里，你以为自己存的是字符串、哈希或者集合，实际上每一个键和值都被包装成一个 `redisObject`。它像一个通用的外壳，记录了这个对象是什么类型、内部用什么结构存储、数据放在哪里，以及它被访问的热度和引用情况。

一个简化后的结构可以这样理解：

```text
+-- redisObject ---------------------------------------------+
| type      : STRING / HASH / LIST / SET / ZSET ...          |
| encoding  : int / embstr / raw / listpack / hashtable ...  |
| ptr       : -> SDS / listpack / dict / skiplist / Rax      |
| refcount  : 引用计数，用于对象共享与回收                   |
| lru bits  : 24 位访问热度，供 LRU/LFU 淘汰使用             |
+------------------------------------------------------------+
       |
       +-- 值小且字段短 --> 紧凑编码：省内存，查找 O(N)
       +-- 值大或字段长 --> dict/skiplist：查询 O(1)/O(logN)
```

`type` 是对外暴露的逻辑类型，也就是我们在命令层面看到的东西；`encoding` 是内部实现，同一个 `type` 可以对应多种 `encoding`。比如一个字符串对象可能是整数编码、embstr 编码或者 raw 编码；一个哈希对象可能在 listpack 和 hashtable 之间切换。这种“逻辑类型 + 物理编码”的双层设计，是 Redis 兼顾易用性与高性能的关键。

`ptr` 指向真正承载数据的结构。`refcount` 用于引用计数，早期版本还用它做对象共享；如今更多是为了安全的内存管理。`lru` 字段只有 24 位，却承担了内存淘汰时判断“谁最不常用”的职责，在 allkeys-lru 或 volatile-lfu 策略下，它直接影响哪些键会被优先清理。

理解这个对象系统的意义在于：你调用 `SET`、`HSET`、`ZADD` 时，Redis 并不只是把数据塞进某个固定容器，而是要根据数据的大小、内容和配置，动态选择最合适的底层编码。这个选择一旦发生变化，内存占用、访问延迟、甚至 CPU 缓存命中率都会跟着改变。

### 1.2 编码为何决定性能

很多 Redis 性能问题并不是因为“用错了数据结构”，而是因为“用对了类型，却触发了错误的编码”。比如同样是 Hash，当字段很少且值很短时，Redis 会用一块连续内存 listpack 存所有 field-value，此时一次 `HGET` 是线性扫描，但因为数据量小且缓存友好，速度极快，内存也省。一旦字段数超过阈值，它就会转成 hashtable，查询变成 O(1)，但每个字段都要额外维护字典项、指针和哈希桶，内存开销可能瞬间放大 5 到 10 倍。

再比如 ZSet，元素很少时用 listpack 紧凑存储，元素多了之后转成 skiplist 加 dict 的组合结构。skiplist 让范围查询变得高效，dict 让按 member 查找变成 O(1)。这种组合看似复杂，其实是为了同时满足“按分数范围取数据”和“按成员精确定位”这两类高频需求。

所以，当你面对一个 Redis 延迟毛刺或者内存暴涨问题时，第一反应不应该是“加机器”，而应该是先问一句：这个键现在到底是什么 encoding？它是怎么变成现在这个样子的？

> 面试里很多人会背“String 是 SDS”，但真正生产环境中更常见的问题是：为什么一个看似很小的 Hash 占了几十 MB？答案往往就藏在 encoding 里。

## 二、String 编码与 SDS

### 2.1 SDS 的核心优势

String 是 Redis 最基础的数据类型，但它的底层并不是 C 语言原生的 `char*`，而是一种叫 SDS（Simple Dynamic String）的结构。SDS 在原生字符串外面包了一层元信息，记录当前长度和已分配容量。

它的核心优势有四点：

第一，长度获取是 O(1)。C 字符串要遍历到 `\0` 才知道长度，SDS 直接读 `len` 字段。

第二，二进制安全。C 字符串遇到 `\0` 就认为结束，SDS 靠长度判断边界，所以图片、序列化对象、Protobuf 数据都能安全存储。

第三，动态扩容。SDS 在拼接字符串时会检查剩余空间，不够就按策略预分配，通常小于 1MB 时翻倍，大于 1MB 时每次多分配 1MB。这种“以空间换时间”的做法减少了频繁分配内存带来的系统调用。

第四，惰性回收。字符串缩短后，Redis 不一定立刻缩小底层数组，而是等待后续复用或真正释放，避免反复分配。

这意味着，当你用 String 存 session、token、短 JSON、计数器或者限流状态时，Redis 实际上在用一种经过精心优化的动态字符串容器来承载数据。

### 2.2 三种编码的选择

String 对象有三种常见编码：

- `int`：当字符串内容可以解析为 64 位有符号整数时，Redis 会把值直接存在指针位置，连 SDS 都不用创建。这是最省内存、访问最快的一种。
- `embstr`：当字符串长度小于等于 44 字节时，Redis 会把 `redisObject` 和 SDS 连续分配在一块内存里。这样分配和释放都只需要一次操作，而且两个结构在内存中相邻，缓存局部性更好。
- `raw`：当字符串超过 44 字节时，`redisObject` 和 SDS 分开分配，适合较大的字符串、二进制数据或者需要频繁修改的长文本。

embstr 的 44 字节阈值不是拍脑袋定的，而是和 `redisObject` 的大小、SDS 头部大小以及 jemalloc 的内存分配档次有关。它本质上是在“一次分配带来的缓存优势”和“过长对象导致内存浪费”之间取的平衡点。

这里有一个容易被忽略的细节：embstr 编码的字符串是只读的。一旦你对它执行 `APPEND` 或某些修改操作，Redis 会把它转换成 raw 编码。而编码转换通常是单向的，缩短之后不会再变回 embstr。

### 2.3 一个最小可复现实验

下面的命令可以快速观察 String 编码随内容变化的过程：

```bash
redis-cli SET counter 2026
redis-cli OBJECT ENCODING counter              # int

redis-cli SET short_str "redis-embedding-demo"
redis-cli OBJECT ENCODING short_str            # embstr

redis-cli SET long_str "$(python -c \"print('x'*64)\")"
redis-cli OBJECT ENCODING long_str             # raw

redis-cli APPEND short_str "-extended"
redis-cli OBJECT ENCODING short_str            # raw，修改后不再回退
```

这个实验揭示了两件事：第一，数字字符串会被自动优化为 int 编码；第二，embstr 在修改后会升级为 raw，而且不会降级回去。如果你在热点键上频繁 `APPEND`，它很早就脱离了最省内存的状态。

工程上更重要的建议是：能用整数计数器就别存字符串数字；能用短 key 和短值就控制在 44 字节以内；大对象尽量拆分或压缩，避免 raw 字符串在内存中反复扩容。

## 三、Hash 编码与升级

### 3.1 小 Hash 为什么省内存

Hash 是业务代码里用得最多的数据结构之一，尤其适合存对象属性，比如用户资料、商品信息、设备状态。Redis 对 Hash 做了一个非常重要的优化：当字段数量少、字段和值的长度都不长时，使用 listpack 作为底层编码。

listpack 可以理解为一种紧凑的连续内存列表。它把多个 field-value 对顺序编码在一块内存里，没有为每个字段维护独立的节点对象和指针。这种布局的最大好处是缓存友好：一次内存访问可以把多个字段一起带进 CPU 缓存，分配次数也少。

在 listpack 模式下，一次 `HGET` 需要线性扫描，但因为字段数通常很少，这种线性扫描的实际耗时非常低。更重要的是，内存占用可能只有 hashtable 模式的十分之一。对于几千万个小型用户对象来说，这个差距足以决定一台机器能不能装下全量数据。

Redis 7 之后，原先的 ziplist 编码逐渐被 listpack 替代，配置项也从 `hash-max-ziplist-entries` 改成了 `hash-max-listpack-entries`，`hash-max-ziplist-value` 改成了 `hash-max-listpack-value`。但很多线上配置还保留着旧名字，升级后如果不调整，实际阈值可能和你以为的不一样。

### 3.2 阈值触发的编码升级

Hash 从 listpack 升级到 hashtable 的条件有两个，满足任意一个就会触发：

- 字段数量超过 `hash-max-listpack-entries`，默认通常是 512；
- 任意一个 field 或 value 的长度超过 `hash-max-listpack-value`，默认通常是 64 字节。

升级之后，每个字段都会变成哈希表中的一个 entry，需要额外维护键指针、值指针、哈希桶位置以及冲突链信息。查询从线性扫描变成平均 O(1)，但内存开销会明显上升。

这里有一个非常典型的误区：很多开发者觉得“Hash 比 String 省内存”，于是把所有对象都拆成 Hash 存。但如果对象字段超过阈值，或者某个字段值特别长，Hash 转成 hashtable 后反而可能比直接存一个 JSON String 更费内存。

### 3.3 用命令看清编码差异

下面这组命令可以直观看到 Hash 编码的变化：

```bash
redis-cli CONFIG GET hash-max-listpack-*
# 1) "hash-max-listpack-entries"  2) "512"
# 3) "hash-max-listpack-value"    4) "64"

redis-cli HSET user:1 name "Alice" city "Hangzhou" level "VIP3"
redis-cli OBJECT ENCODING user:1                 # listpack

redis-cli HSET user:1 bio "这是一段超过六十四字节的长简介，用来触发编码升级与内存结构变化"
redis-cli OBJECT ENCODING user:1                 # hashtable

redis-cli MEMORY USAGE user:1                    # 观察内存跳变
```

实测中，一个只有几个短字段的 Hash 可能只占几百字节，而同样字段转成 hashtable 后可能上升到数千字节甚至更多。当数量级放大到千万级，这就是几十 GB 内存的差距。

我的建议是：用户基础资料、配置项、设备状态这类字段数量固定且字段很短的对象，优先用 Hash 并控制在 listpack 阈值内；如果对象字段很多、某些字段是大文本或者 JSON，考虑拆分成多个 Hash，或者直接用压缩后的 String。

## 四、ZSet 编码：跳表与字典

### 4.1 组合结构的价值

ZSet 是 Redis 最有特色的结构之一。它既要支持按 member 精确查找分数，又要支持按 score 范围遍历，比如排行榜前 100、某个时间窗口内的任务、优先级队列。单一数据结构很难同时高效完成这两件事，于是 Redis 选择了组合方案：dict 加 skiplist。

dict 负责建立 member 到 score 的映射，让 `ZSCORE user:123` 可以在 O(1) 时间内返回分数。skiplist 负责按 score 排序并维护一个多层索引结构，让 `ZRANGEBYSCORE` 这类范围查询可以快速定位起点并顺序扫描。

这种组合的代价是同一个 member 会存两份：一份在 dict 里，一份在 skiplist 节点里。但换来的是两类操作都很快，这在排行榜、延迟队列、时间窗口排序等场景里非常划算。

### 4.2 跳表的关键字段

skiplist 的核心思想是“多层链表”。最底层是一条完整的有序链表，越往上节点越稀疏，相当于给底层链表建立了多级索引。查找时从最高层开始，沿着当前层能跳多远就跳多远，然后下降到下一层继续，直到找到目标位置。

每个跳表节点包含几个关键属性：

- `score`：排序依据；
- `member`：唯一标识；
- `backward`：后退指针，用于反向遍历；
- `level[]`：每层的前进指针和 span。

`span` 表示当前层指针跨越了多少个底层节点。这个字段看起来不起眼，却是 `ZRANK` 能够高效计算排名的关键。查找过程中把沿途跨越的 span 累加起来，就能得到目标元素在底层链表中的位置。

`level` 是节点随机生成的层数，通常通过类似抛硬币的方式决定。层数越高，出现概率越低。Redis 把最大层数限制在 32 左右，既能保证期望查找复杂度接近 O(log N)，又避免维护过多索引带来的内存浪费。

### 4.3 listpack 小集合

当 ZSet 元素数量少且 member 较短时，Redis 会用 listpack 存储。它会按 member 和 score 的顺序紧凑排列，节省内存，但查找和插入是线性操作。

触发升级的条件与 Hash 类似，由 `zset-max-listpack-entries` 和 `zset-max-listpack-value` 控制。超过阈值后，ZSet 会转换成 skiplist 加 dict 的组合结构。转换是单向的，删除元素后不会自动退化回 listpack。

这意味着，如果你的排行榜只有几十个元素，listpack 完全够用；但如果你把它当成全站实时榜单，几万甚至几十万 member 都塞进去，skiplist 才是正确形态。不要把 ZSet 当成只能存前几名的轻量结构，一旦它承接实时全量排序，节点里的双向指针、多层索引和 dict 映射都会成为真实成本。反过来，也不要为了“看起来高级”把一个只有十几个元素的榜单提前拆成复杂结构，小数据量下紧凑编码的缓存收益往往比理论复杂度更重要。

排查 ZSet 时，我通常先看编码，再看元素数量和 member 长度，最后才看 ZRANGEBYSCORE 的耗时。如果一个小榜单已经变成 skiplist，往往不是元素太多，而是某个 member 太长或历史数据没有清理；这时先压缩 member、拆分榜单或设置过期时间，比盲目加内存更划算。

在真实业务里，我会把 ZSet 用在三类场景：排行榜与热度榜、延迟任务调度、时间窗口内事件排序。共同点是都需要“按分数取区间”或“按分数推进处理”，这正是 skiplist 的主场。

## 五、Set 与 Stream 编码

### 5.1 Set 编码切换

Set 看起来简单，其实也有编码优化。当所有元素都是整数，并且元素数量不超过 `set-max-intset-entries` 时，Redis 使用 intset。intset 是一块连续的整数数组，支持不同位宽，比如 16 位、32 位、64 位。它非常省内存，而且遍历时缓存友好。

一旦加入非整数元素，或者元素数量超过阈值，Set 就会转成 hashtable。hashtable 支持任意字符串元素，查询平均 O(1)，但内存开销更大。

一个常见场景是用 Set 做标签去重、黑名单、共同好友。如果你的成员都是数字 ID，比如用户 ID 或商品 ID，intset 能让小集合非常紧凑。但要注意，插入一个字符串 ID 就会让整个集合升级为 hashtable，而且不会降级。

### 5.2 Stream 底层结构

Stream 是 Redis 5 引入的数据类型，常用于轻量消息队列。它的底层并不是单一结构，而是 listpack 加 Rax 树的组合。

每个 Stream 由多个 listpack 节点组成，每个节点保存若干条消息，消息里包含 ID 和 field-value 对。为了根据消息 ID 快速定位到具体 listpack，Redis 使用 Rax 树作为索引。Rax 是一种压缩前缀树，适合存储有序且前缀相似的 key，消息 ID 这种单调递增的序列正好契合它的特性。

Stream 的设计体现了 Redis 一贯的思路：用紧凑结构存数据，用索引结构提升查询能力。它既不像 Kafka 那样追求海量吞吐，也不像普通 List 那样只能简单收发，而是在两者之间提供了一个足够轻量的中间方案。

对于中小规模异步任务、日志缓冲、简单事件流，Stream 是一个非常务实的选择。但如果你的场景需要严格的分区、超长消费历史和复杂回溯，还是应该考虑专业消息中间件。

## 六、编码诊断命令与实用工具

### 6.1 把编码变成可观测指标

很多团队把 Redis 当黑盒，只看 QPS、命中率和内存总量，却从来不看单个 key 的编码。这就像开车只看速度表不看油表，出问题只能靠猜。

`OBJECT ENCODING key` 能直接告诉你某个键当前的底层编码。`MEMORY USAGE key` 能估算单个键占用的内存字节数。把这两个命令结合起来，你就能定位“哪些 key 看起来很小却占了大量内存”。

```bash
# ZSet 小编码与范围查询验证
redis-cli ZADD rank:small 100 "u:1" 200 "u:2" 300 "u:3"
redis-cli OBJECT ENCODING rank:small                 # listpack
redis-cli ZRANGEBYSCORE rank:small 150 250 WITHSCORES
redis-cli ZRANK rank:small "u:2"

# 批量抽样检查热点 key 的编码和内存
redis-cli --scan --pattern "user:*" | head -n 2000 | while read key; do
  enc=$(redis-cli OBJECT ENCODING "$key")
  mem=$(redis-cli MEMORY USAGE "$key")
  echo "$enc $mem $key"
done | sort -k2 -nr | head -n 30

# 统计前缀编码分布并测量单键内存
redis-cli --scan --pattern "profile:*" | while read key; do
  redis-cli OBJECT ENCODING "$key"
done | sort | uniq -c
redis-cli MEMORY USAGE rank:small
```

这类脚本不需要常驻，只在排查问题时跑一下，就能快速发现异常。例如你发现大量 `profile:*` 已经是 hashtable，但业务上每个用户只有十几个短字段，那么很可能是某个长文本字段把 Hash 撑爆了。

### 6.2 关键指标对照表

下面的表格总结了常见编码的内存与延迟特征，适合做设计阶段的快速参考：

| 数据类型 | 小数据编码 | 大数据编码 | 内存特征 | 延迟特征 | 典型场景 |
|---|---|---|---|---|---|
| String | int / embstr | raw | int 最省，embstr 单次分配 | 基本 O(1) | 计数器、token、短 JSON |
| Hash | listpack | hashtable | 小 Hash 可省 5–10 倍 | 线性扫描 vs O(1) | 用户属性、设备状态 |
| ZSet | listpack | skiplist + dict | 小数据紧凑，大数据双份存储 | 范围查询 O(log N + M) | 排行榜、延迟队列 |
| Set | intset | hashtable | 整数集合极省 | O(1) 查询 | ID 去重、标签 |
| Stream | listpack + Rax | 多 listpack + Rax | 紧凑存储加索引 | 按 ID 定位快 | 轻量消息队列 |

这张表的核心结论是：没有绝对“更好”的编码，只有在特定数据规模和访问模式下更合适的编码。选型时要同时估算元素数量、单个值大小、读写比例和是否需要范围查询。

## 七、选型权衡与工程落地建议

### 7.1 按访问模式选型

如果你只需要按 key 读写一个整体对象，String 是最直接的选择，尤其是值可以压缩成短 JSON 或二进制时。它的优势是 API 简单、编码高效、网络往返少。

如果你需要频繁读写对象的部分字段，Hash 更合适。比如用户资料里经常只改头像或等级，用 Hash 可以避免每次传输整个 JSON。前提是字段数量和字段长度能控制在 listpack 阈值内。

如果你需要按分数排序、取 TopN 或按时间窗口扫描，ZSet 几乎是唯一合理的内置选择。不要试图用 List 加应用层排序来替代，那会把复杂度从 O(log N) 拉到 O(N log N)。

如果你只关心成员是否存在、去重和集合运算，Set 更自然。成员都是数字 ID 时，它还能享受 intset 的紧凑存储。

### 7.2 按数据规模选型

数据规模决定编码，编码决定成本。一个实用的判断顺序是：先估计单键元素数量，再估计单个 value 的字节长度，最后对照默认阈值判断会落在哪种编码上。

例如一个用户对象有 8 个字段，每个字段平均 20 字节，用 Hash 很可能停留在 listpack；如果突然新增一个 `bio` 字段存 200 字简介，整个 Hash 就会升级为 hashtable。此时更好的做法是把长字段拆到单独的 String key，而不是让整个对象被迫换编码。

再比如一个排行榜只有前 100 名用户，ZSet 用 listpack 很划算；但如果业务要求保存全站百万用户的积分，skiplist 的内存开销必须提前纳入容量规划。

### 7.3 按内存预算选型

当内存成为瓶颈时，优先考虑以下手段：

- 缩短 key 和字段名，避免无意义前缀；
- 控制 Hash、ZSet、Set 的元素数量和值长度，尽量停留在紧凑编码；
- 对大 JSON、长文本使用压缩后再存 String；
- 为不同前缀的键设置差异化的淘汰策略；
- 定期用 `MEMORY USAGE` 抽样，找出异常大 key。

这些手段看起来琐碎，但在千万级键空间里，每一个字节的节省都会被放大成可观的容量收益。

## 八、高频坑与上线检查清单

### 8.1 六个高频陷阱

**坑一：升级后阈值配置失效。** Redis 7 把很多 ziplist 相关配置改名为 listpack，旧配置名可能不再生效。升级后务必用 `CONFIG GET` 重新确认实际阈值。

**坑二：巨大 ziplist/listpack 带来 CPU 灾难。** 紧凑编码在小数据时很快，但如果阈值被调到几千甚至上万，一次 `HGET` 或 `ZRANGE` 的线性扫描会吃掉大量 CPU，延迟曲线会明显恶化。

**坑三：编码转换单向不可逆。** int 变 raw、embstr 变 raw、listpack 变 hashtable、intset 变 hashtable、ZSet 变 skiplist 之后，即使数据量减少也不会自动退回。想恢复紧凑编码，通常需要删除键并重建。

**坑四：误以为 Hash 一定比 String 省内存。** 一旦 Hash 升级为 hashtable，每个字段都有额外的字典开销，可能比一个压缩 JSON String 更费内存。

**坑五：ZSet 的 member 重复存储。** skiplist 加 dict 的结构决定了 member 会存两份。member 越长，额外内存越多。长用户 ID、长 UUID 会显著放大成本。

**坑六：只看总内存，不看单键编码。** 总内存正常不代表结构合理。一个大 key 或一批错误编码的 key，可能成为延迟毛刺和扩容失败的根源。

### 8.2 上线检查清单

在把新结构投入生产前，建议按下面清单过一遍：

1. 这个键的 `type` 和预期一致吗？
2. `OBJECT ENCODING` 是紧凑编码还是字典/跳表编码？
3. 单键元素数量和最大 value 长度是否接近阈值？
4. 是否存在会长大的字段，导致未来必然升级编码？
5. 是否需要范围查询？如果需要，ZSet 的 skiplist 开销是否已纳入预算？
6. 是否有大 key 风险？有没有拆分或压缩方案？
7. 内存淘汰策略是否会误删热点键？
8. 监控里是否包含慢查询、编码分布和大 key 告警？

如果把这套检查和前面几节的编码原理结合起来，你会发现 Redis 不再是一个“设置即忘”的缓存，而是一个可以被精确调优的内存数据库。

最后再强调一次：Redis 的性能差距往往不是 API 调用写得不优雅，而是底层编码选得不合时宜。下次遇到内存不够、延迟升高或者容量规划做不下去时，先别急着加节点，打开 `redis-cli`，敲一行 `OBJECT ENCODING`，答案通常就已经摆在那里了。
