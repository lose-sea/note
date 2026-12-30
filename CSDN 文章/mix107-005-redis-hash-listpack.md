# Redis Hash 底层 listpack 编码解析：内存阈值与转换时机

> 在 Redis 7.0 及之后版本中，Hash 类型的紧凑底层编码由 `ziplist` 演进为 `listpack`。底层编码形态直接决定键空间内存密度、随机访问 CPU 开销与扩容延迟特征。掌握 `listpack` 的字节布局、双阈值触发规则与单向升级机制，有助于在高基数对象缓存场景下精确控制资源成本。

## 一、Hash 底层紧凑编码的演进脉络

Redis 的 Hash 类型对外提供字段与值的映射语义，但在内部并非始终使用标准哈希表。对于字段较少且键值较短的小型对象，标准哈希表的指针元数据与分配器对齐开销往往高于有效数据本身。

为平衡内存占用与访问效率，Redis 为 Hash 设计了双编码机制。当对象规模处于紧凑阈值以内时，底层采用连续内存顺序存放键值对；超出阈值后，再同步升级为标准哈希表（`hashtable`）。

### 1.1 压缩列表的级联更新缺陷

在 Redis 7.0 之前，Hash 的紧凑编码为 `ziplist`（压缩列表）。该结构将节点紧邻排布于连续内存，并在每个节点头部维护 `previous_entry_length` 字段，记录前驱节点长度以支持逆向遍历。

该字段采用变长编码：前驱节点小于 254 字节时占 1 字节，达到或超过 254 字节时扩充至 5 字节。将前驱长度耦合在后继节点的设计，在极端布局下会诱发级联更新。

假设列表中连续存在多个长度处于 250 至 253 字节的节点。若在头部插入超过 254 字节的新节点，后继节点扩展 `previous_entry_length` 后自身总长也会突破 254 字节，进而迫使后续节点连续扩容搬移。

最坏情况下，单次增删操作的时间复杂度退化至 $O(N^2)$。尽管该布局出现概率较低，但不可控的尾延迟上限始终是核心存储引擎的隐患。

### 1.2 紧凑列表的替代设计目标

为根除级联更新，Redis 引入了 `listpack`（紧凑列表）。其核心改进在于解除相邻节点的长度耦合：每个节点仅在自身末尾记录本节点的长度，不再依赖前驱节点。

自 Redis 7.0 起，Hash、ZSet 与 Quicklist 均以 `listpack` 替代 `ziplist`。参数名同步演进为 `hash-max-listpack-entries` 与 `hash-max-listpack-value`，旧参数仅作兼容别名保留。

下表对比了 Hash 三种底层编码的核心结构差异：

| 对比维度 | ziplist（已废弃） | listpack（现行紧凑编码） | hashtable（标准哈希表） |
| --- | --- | --- | --- |
| 内存布局形态 | 单块连续内存 | 单块连续内存 | 分散堆节点与桶数组 |
| 长度元数据位置 | 节点头部存前驱长度 | 节点尾部存自身长度 | 桶数组加 `dictEntry` 指针 |
| 逆向遍历机制 | 偏移减去前驱长度 | 解析前驱尾部 `backlen` | 不支持顺序逆向遍历 |
| 级联更新风险 | 存在 $O(N^2)$ 最坏情况 | 彻底消除级联更新 | 无级联更新问题 |
| 字段查询复杂度 | $O(N)$ 线性扫描 | $O(N)$ 线性扫描 | 均摊 $O(1)$ 哈希查找 |
| 额外内存开销 | 极低 | 极低 | 指针与对齐开销显著 |

借助节点长度内聚设计，`listpack` 在保持同等内存密度的同时，彻底消除了级联扩张带来的延迟毛刺。

## 二、listpack 紧凑内存布局解析

`listpack` 本质上是一块连续分配的字节数组，内部不含内存指针。这种扁平布局既省去 64 位系统下的 8 字节指针开销，也使线性扫描具备优良的 CPU 缓存空间局部性。

### 2.1 头部字段与结束标记结构

完整的 `listpack` 由 6 字节固定头部、顺序排列的节点（`entry`）以及 1 字节结尾标记构成，字节布局如下：

```text
+---------------+---------------+---------+---------+-----+------+
|  total-bytes  | num-elements  | entry-1 | entry-2 | ... | 0xFF |
|   (4 bytes)   |   (2 bytes)   | (var)   | (var)   |     | (1B) |
+---------------+---------------+---------+---------+-----+------+

单个 entry 内部三段式结构：
+------------------+--------------------+------------------+
|  encoding-type   |    element-data    |  element-tot-len |
|   (1~5 bytes)    |     (0~N bytes)    |   (1~5 bytes)    |
+------------------+--------------------+------------------+
```

前 4 字节 `total-bytes` 为无符号 32 位小端整数，记录整个内存块的总字节数。凭借该偏移量，定位至尾部 `0xFF` 标记只需常量时间。

随后的 2 字节 `num-elements` 为无符号 16 位小端整数。节点数小于 65535 时获取总数为 $O(1)$；达到或超过 65535 时固定写入 `0xFFFF`，需遍历统计精确值。

末尾固定为 1 字节 `LP_EOF`（`0xFF`）。由于合法节点的编码首字节永不等于 `0xFF`，正向遍历遇此字节即终止。

### 2.2 节点三段式编码详解

每个节点依次包含 `encoding-type`、`element-data` 与 `element-tot-len`（源码称 `backlen`）。编码器会优先尝试将字符串解析为整数以压缩空间。

范围为 `0` 至 `127` 的无符号整数直接内嵌于单字节 `0xxxxxxx` 的低 7 位，无独立数据区，配合 1 字节 `backlen` 仅占 2 字节。长度在 0 至 63 字节的短字符串采用 `10xxxxxx` 单字节头记录长度。

不同数据类型的编码分档汇总如下：

| 编码类别 | 首字节位前缀 | 范围或长度上限 | 头部开销 | 典型 Hash 字段场景 |
| --- | --- | --- | --- | --- |
| 7 位无符号整数 | `0xxxxxxx` | 0 至 127 | 1 字节（含值） | 状态码、小计数、布尔标志 |
| 6 位长度字符串 | `10xxxxxx` | 0 至 63 字节 | 1 字节 | 短字段名、短文本值 |
| 13 位有符号整数 | `110xxxxx` | -4096 至 4095 | 2 字节（含值） | 积分、小型业务编码 |
| 12 位长度字符串 | `1110xxxx` | 64 至 4095 字节 | 2 字节 | 调大阈值后的中等文本 |
| 16/24/32/64 位整数 | `11110001`~`11110100` | 对应位宽有符号整数 | 1 字节加值宽 | 时间戳、雪花算法 ID |
| 32 位长度字符串 | `11110000` | 最大 4GB 理论上限 | 5 字节 | 超过 4KB 的长文本载荷 |

这种精细分档使年龄、状态、时间戳等数值无需按 ASCII 字符冗余存放，显著降低了单条键值对的空间开销。

### 2.3 逆向遍历与无级联机制

节点尾部的 `element-tot-len` 记录当前节点 `encoding-type` 与 `element-data` 之和，不含自身长度。该字段占 1 至 5 字节，每字节低 7 位存数值，最高位作连续标志。

为支持从右向左解析，最右侧字节最高位设为 `0`，左侧扩展字节最高位设为 `1`。逆向遍历时向左读取即可还原前驱节点长度，再跳过对应字节精准落至前驱首部。

增删改任意节点时，仅有被修改节点的 `element-tot-len` 可能变动，相邻节点元数据不受波及。内存层面仅需一次 `memmove` 平移，单次修改稳定保持 $O(N)$。

## 三、Hash 键值对的序列化存储模型

`listpack` 本身是一维序列。Redis 在 `t_hash.c` 中通过约定排列顺序与步长扫描，将二维键值映射平滑承载于一维紧凑数组中。

### 3.1 键值交替平铺存储格式

在 `OBJ_ENCODING_LISTPACK` 编码下，每个字段名（field）和字段值（value）均作为独立节点，按“字段在前、值在后”交替平铺存入 `listpack`。

包含 $M$ 对键值的 Hash 在底层对应 $2M$ 个连续节点，逻辑排列为 `[field_1, value_1, ..., field_M, value_M]`。

因此执行 `HLEN` 时，底层函数 `hashTypeLength` 将 `lpLength(lp)` 的结果除以 2，以准确返回业务键值对数量。新增字段时依次调用两次 `lpAppend` 追加至尾部即可，无任何桶指针与负载因子维护成本。

### 3.2 读写删操作的复杂度特征

由于缺少哈希索引，`listpack` 编码下的单字段操作均需先线性定位目标字段。

执行 `HGET` 或 `HEXISTS` 时，Redis 调用 `lpFind` 并传入 `skip = 1`。该步长参数确保每次比对后跳过紧随的值节点，仅在偶数位匹配字段名，避免字段值误触发命中。

命中后调用 `lpNext` 步进一位即可取出字段值，最坏比较次数为 $M$，复杂度为 $O(M)$。更新已有字段时，若新旧值编码长度一致则原地覆写，否则触发 `realloc` 与内存平移。

执行 `HDEL` 时，定位字段后调用 `lpDeleteRangeWithEntry` 一次性删除连续 2 个节点，并紧缩后续字节与更新头部计数。

## 四、编码转换的双阈值判定机制

线性扫描与连续内存拷贝仅在对象体量受控时具备优势。Redis 通过两个配置阈值严格划定了 `listpack` 升级为 `hashtable` 的边界。

### 4.1 键值对数量上限阈值

首个阈值为 `hash-max-listpack-entries`，默认 `512`。该值限制的是 Hash 内的**键值对数量**，而非底层 `listpack` 的原始节点数。

当已存 512 对键值（1024 个节点）时仍维持 `listpack`；写入第 513 个新字段后，`hashTypeLength(o) > 512` 成立，立即触发转换。覆盖更新已有字段不增加条目数，不会触及该阈值。

若将该参数设为 `0`，任意首次写入均会立刻转为 `hashtable`，等同于全局关闭 Hash 紧凑编码。

### 4.2 单元素字节长度上限阈值

第二个阈值为 `hash-max-listpack-value`，默认 `64` 字节，用于防止大体积载荷进入连续内存导致频繁的大跨度拷贝。

关键细节在于：**该阈值同时校验字段名（field）与字段值（value），并非仅限制字段值**。

在 `hashTypeTryConversion` 中，Redis 会检查待写入的全部参数字节长度。只要任一字段名或值达到 65 字节，即便 Hash 仅存 1 对键值，也会立刻全量升级。`HINCRBY` 与 `HINCRBYFLOAT` 计算后的新字符串同样受此约束。

### 4.3 写入路径上的转换触发点

编码转换同步发生在写入命令执行路径中，遵循“写入前预检长度、写入后校验数量”的顺序：

```mermaid
flowchart TD
    A["接收 HSET / HMSET 命令"] --> B{"当前是否为 listpack"}
    B -- "否 (hashtable)" --> H["直接写入底层 dict"]
    B -- "是" --> C["遍历全部 field 与 value"]
    C --> D{"任一长度 > listpack-value"}
    D -- "是" --> E["调用 hashTypeConvert 升级"]
    E --> H
    D -- "否" --> F["写入或更新 listpack 节点"]
    F --> G{"HLEN > listpack-entries"}
    G -- "是" --> E
    G -- "否" --> I["保持 listpack 返回"]
```

除双配置阈值外，源码还内置了安全容量护栏 `LISTPACK_MAX_SAFETY_SIZE`（默认 1GB），防止 32 位 `total-bytes` 溢出。在多字段 `HSET` 中，长度预检先于插入执行，一旦末位参数超长便提前转换，避免重复搬移。

以下命令序列可在本地 Redis 7.x 中直接验证字段名超长触发转换及删除不降级行为：

```bash
# 1. 64 字节值保持 listpack，65 字节字段名触发 hashtable
redis-cli DEL h:len_test
redis-cli HSET h:len_test f1 "$(printf 'a%.0s' {1..64})"
redis-cli OBJECT ENCODING h:len_test
# 输出: "listpack"

redis-cli HSET h:len_test "$(printf 'k%.0s' {1..65})" "v"
redis-cli OBJECT ENCODING h:len_test
# 输出: "hashtable"

# 2. 删除超长字段后仍维持 hashtable
redis-cli HDEL h:len_test "$(printf 'k%.0s' {1..65})"
redis-cli OBJECT ENCODING h:len_test
# 输出: "hashtable"
```

## 五、单向转换特性与降级限制剖析

明确升级条件后，还需关注编码形态在对象生命周期内的单向性约束，避免出现“字段极少但内存居高不下”的隐蔽问题。

### 5.1 不可逆升级的底层逻辑

Redis Hash 的编码转换严格单向：仅支持从 `listpack` 升级至 `hashtable`，**运行期间绝不会自动降级**。即便删除超长字段或回落至少量键值，底层仍保持哈希表形态。

单向设计旨在避免边界抖动（Thrashing）。若某高频 Hash 在 512 与 513 之间反复增删，双向转换将引发持续的全量重建与 CPU 尖刺。

如需将长期回落的小 Hash 重新压缩，只能由业务读取后删键重写，或借 AOF 回放按新阈值重构。RDB 文件会记录精确编码标签（`RDB_TYPE_HASH_LISTPACK` 或 `RDB_TYPE_HASH`），重载后原样维持 `hashtable`，不会自动压缩。

### 5.2 删除元素后的内存留存

升级至 `hashtable` 时，底层 `dict` 按不小于当前条目数的最小 2 的幂次分配桶数组。第 513 个字段触发升级时，初始桶容量即达 1024 槽位（64 位下仅桶指针便占 8KB）。

后续执行 `HDEL` 删除大量字段虽会释放节点与 SDS，但哈希桶缩容受周期检查及 10% 负载因子门槛制约（且在持久化子进程期间暂停）。因此曾短暂越界的 Hash 会长期留存冗余桶开销。

### 5.3 字段过期特性的编码影响

Redis 7.4 引入了 Hash 字段级过期能力，支持通过 `HEXPIRE`、`HPEXPIRE` 与 `HSETEX` 为单个字段独立设置 TTL。

由于 `listpack` 未预留字段级过期时间戳区域，对 `listpack` 编码的 Hash 执行字段过期命令时，Redis 会先**强制将其升级为 `hashtable`**。

因此，在 Redis 7.4+ 中即使字段数和长度均远低于阈值，只要启用了字段级 TTL，对象便立刻丧失紧凑编码的内存红利，选型时需明确权衡。

## 六、内存占用与访问性能的量化推演

为避免经验主义调参，可通过底层字节模型量化推演空间收益与扫描延迟。以下数值均基于 64 位架构、jemalloc 常见分箱尺寸及假设输入推导，用于容量建模演示。

### 6.1 两种编码的内存模型对比

在 64 位系统中，`hashtable` 存储每对键值需承担三层固定开销：

- **节点结构开销**：每对键值分配一个 `dictEntry`（含 `key`、`val`、`next` 指针共 24 字节，演示中按常见 32 字节分箱估算）。
- **SDS 头与分箱对齐**：字段名与值各自封装为 `sds`，短串使用 3 字节 `sdshdr8` 头加 1 字节 `\0`，再向上对齐至 jemalloc 分箱。
- **桶数组开销**：每槽位占 8 字节，容量按 2 的幂次向上取整；渐进式 Rehash 期间新旧双表共存会进一步放大瞬时占用。

反观 `listpack`，无指针与独立 SDS 头开销，每条短串仅附加 1 字节编码头与 1 字节 `backlen`。不同阈值配置档位的权衡特征如下：

| 阈值配置档位 | entries / value 设定 | 理论内存效率 | 单次 HGET 最大步数 | CPU 抖动风险 | 适用业务特征 |
| --- | --- | --- | --- | --- | --- |
| 默认平衡档 | 512 / 64 | 高 | 512 次比较 | 低 | 通用业务对象、会话属性 |
| 紧凑小对象档 | 1024 / 64 | 极高 | 1024 次比较 | 中低 | 海量用户画像分桶、短键值缓存 |
| 宽值容纳档 | 512 / 128 | 较高 | 512 次比较 | 中 | 含中等长度 URL 或短 JSON |
| 过度放大档 | 4096 / 512 | 边际递减 | 4096 次比较 | 高 | 不推荐，易引发内存拷贝阻塞 |

### 6.2 内存节省幅度的公式推导

设定一组理论演示输入：缓存 100 万个 Hash，每键含 100 对键值；假设字段名固定 10 字节、字段值固定 20 字节（均属 6 位长度字符串编码）。

在 `listpack` 下，单对键值占 `(1+10+1) + (1+20+1) = 34` 字节。100 对加 7 字节首尾共 `3407` 字节，按 jemalloc 4096 字节分箱对齐后单键底层数据区约占 `4096` 字节。

在 `hashtable` 下，单对含 1 个 `dictEntry`（32B）、10B 键 SDS（14B 对齐 16B）、20B 值 SDS（24B 对齐 24B），合计 `72` 字节。100 对共 `7200` 字节，叠加 128 槽位桶数组（`1024` 字节）与 `dict` 头（约 96 字节），单键合计约 `8320` 字节。

在该假设输入下，`listpack` 单键可节省约 50.8% 空间；100 万键理论差额约 4.0 GB。以下 Python 脚本可用于代入自定义假设参数快速估算：

```python
import math

def align_jemalloc(n: int) -> int:
    bins = [8, 16, 24, 32, 48, 64, 80, 96, 128, 160, 192,
            256, 320, 384, 512, 1024, 2048, 4096, 8192]
    for b in bins:
        if n <= b:
            return b
    return math.ceil(n / 4096) * 4096

def estimate(pairs: int, k_len: int, v_len: int):
    # 假设输入均 <= 63B 字符串，仅作理论空间演示
    lp = align_jemalloc(7 + pairs * (k_len + v_len + 4))
    buckets = 1 << (pairs - 1).bit_length()
    entry = 32 + align_jemalloc(k_len + 4) + align_jemalloc(v_len + 4)
    ht = 96 + buckets * 8 + pairs * entry
    return lp, ht, round((1 - lp / ht) * 100, 2)

print(estimate(pairs=100, k_len=10, v_len=20))
```

当单字段值增大至数百字节后，有效数据占比提高，固定指针开销被稀释，紧凑编码的相对省内存幅度会自然收窄。

### 6.3 阈值调大引发的延迟代价

盲目将 `hash-max-listpack-entries` 调大至数千级别会直接触发两类单线程性能瓶颈：

- **线性查找吞吐衰减**：当容纳 4000 对键值（8000 节点）时，单次 `HGET` 平均遍历 2000 个字段，显著拉长命令耗时并压缩实例 QPS 上限。
- **连续内存拷贝阻塞**：更新节点长度变化需触发 `realloc` 与 `memmove`。假设 4000 对键值每对 200 字节，单块体积达 800KB，高频写入头部字段会造成明显的事件循环抖动。

综合空间与延迟约束，建议将 `hash-max-listpack-entries` 控制在 **512～1024**，`hash-max-listpack-value` 控制在 **64～128 字节**，单块内存上限不超过 64KB～128KB。

## 七、参数调优与可观测性验证方案

调整编码参数时需同步考量持久化一致性、存量键兼容行为以及运行期的编码可观测性。

### 7.1 配置参数动态调整方式

可通过 `CONFIG SET` 热更新双阈值而无需重启实例，但变更后需同步执行 `CONFIG REWRITE` 或更新声明式配置模板，防止重启回滚：

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: redis-hash-tuning-conf
  namespace: cache-prod
data:
  redis.conf: |
    maxmemory 8gb
    maxmemory-policy allkeys-lru
    # 兼顾紧凑度与单线程扫描延迟的推荐阈值
    hash-max-listpack-entries 1024
    hash-max-listpack-value 64
    slowlog-log-slower-than 5000
    slowlog-max-len 256
```

需注意热更新的生效边界：调高阈值不影响已升级的 `hashtable` 存量键；调低阈值也不会立即批量转换存量 `listpack` 键，而是在下次写入该键时惰性判定升级。

### 7.2 编码状态与内存诊断命令

上线前可借助轻量 Redis 7.2 容器加载目标配置并导入脱敏样本进行验证：

```dockerfile
FROM redis:7.2-alpine
RUN mkdir -p /usr/local/etc/redis
COPY redis.conf /usr/local/etc/redis/redis.conf
EXPOSE 6379
CMD ["redis-server", "/usr/local/etc/redis/redis.conf"]
```

样本写入后，使用以下内省命令核查实际编码与占用：

- **`OBJECT ENCODING <key>`**：查看实时编码状态（`listpack` 或 `hashtable`）。
- **`MEMORY USAGE <key> SAMPLES 0`**：计算键及底层全部字段的精确内存字节数。
- **`DEBUG OBJECT <key>`**（仅测试环境）：检查序列化长度与编码元数据。

### 7.3 巡检脚本与告警阈值规范

生产巡检严禁使用 `KEYS *`，应通过 `SCAN` 分批抽样并结合轻量 Lua 脚本一次采集编码、条目数与内存占用：

```lua
-- KEYS: 由 SCAN 分批传入的候选 Hash 键列表
local res = {}
for _, key in ipairs(KEYS) do
  if redis.call("TYPE", key).ok == "hash" then
    local enc = redis.call("OBJECT", "ENCODING", key)
    local hlen = redis.call("HLEN", key)
    local mem = redis.call("MEMORY", "USAGE", key, "SAMPLES", 5)
    table.insert(res, {key, enc, hlen, mem})
  end
end
return res
```

采集结果可汇总为监控指标并配置告警规则，重点捕获“小规模但已升级”的异常前缀：

```json
{
  "cluster": "redis-profile-01",
  "sample_hash_keys": 5000,
  "encoding_distribution": {
    "listpack_ratio": 0.86,
    "hashtable_ratio": 0.14
  },
  "alert_rules": [
    {
      "name": "unexpected_hashtable_upgrade",
      "condition": "encoding == 'hashtable' && hlen <= 512",
      "severity": "warning",
      "hint": "排查超 64B 字段名/值、历史删除残留或 HEXPIRE 调用"
    },
    {
      "name": "oversized_listpack_latency_risk",
      "condition": "encoding == 'listpack' && memory_bytes > 131072",
      "severity": "warning",
      "hint": "单块 listpack 超 128KB，评估收紧阈值"
    }
  ]
}
```

当某前缀频繁命中 `encoding == 'hashtable' && hlen <= 512` 时，通常可快速定位到三类原因：个别字段名或值突破 64 字节、曾越界后经 `HDEL` 删除未降级，或使用了 Redis 7.4+ 字段过期命令。

## 八、典型业务场景建模与上线清单

充分释放 `listpack` 的空间优势，离不开业务侧合理的数据建模与上线前的规范核验。

### 8.1 键值分桶与拆分的建模方法

缓存数千万条短键值映射（如 `user_id -> short_tag`）时，直接用顶层 String 键会导致全局字典元数据占比极高。

采用 **Hash 二级分桶**可将整数 ID 按固定桶宽（如 500，小于 `hash-max-listpack-entries`）取整作为 Hash 键名，余数作为字段名，将海量小键稳定收敛到 `listpack` 中：

```mermaid
flowchart LR
    A["业务 ID (如 104857623)"] --> B["桶号: ID / 500"]
    A --> C["字段: ID % 500"]
    B --> D["Hash Key: u:tag:209715"]
    C --> E["Field: 123 (7位整数编码)"]
    D --> F["写入 listpack (每桶 <= 500)"]
    E --> F
```

落地分桶架构时需评估三项边界约束：

- **过期粒度权衡**：分桶后仅支持整桶 TTL，若改用 `HEXPIRE` 又会强制转为 `hashtable`，故更适用于按统一时间窗淘汰的数据。
- **字段名精简**：尽量用短整型或紧凑缩写作为字段名，既能命中整数内嵌编码，也避免字段名超过 64 字节触发意外升级。
- **热点均衡控制**：桶宽不宜过大，防止高频访问集中于单桶引发单分片 CPU 倾斜与扫描阻塞。

### 8.2 核心技术要点与上线清单

围绕 Redis Hash 底层 `listpack` 编码的机制要点归纳如下：

1. **无级联紧凑结构**：`listpack` 将节点长度内聚至尾部 `backlen`，兼顾高内存密度与缓存局部性，彻底消除 `ziplist` 的 $O(N^2)$ 级联更新。
2. **双阈值同步判定**：字段名与字段值均受 `hash-max-listpack-value` 写入前预检约束，条目总数受 `hash-max-listpack-entries` 写入后校验约束。
3. **单向升级不可逆**：转为 `hashtable` 后删除字段、短值覆盖或 RDB 重载均不降级；Redis 7.4+ 调用 `HEXPIRE` 也会强制升级。
4. **空间与延迟平衡**：推荐阈值区间为 `entries` 512～1024、`value` 64～128 字节，单块体积宜控制在 128KB 以内。

生产环境落地 Hash 紧凑编码优化前，可逐项核对以下上线检查清单：

- [ ] **版本确认**：集群已升级至 Redis 7.0+，配置使用 `hash-max-listpack-*` 标准参数。
- [ ] **UTF-8 字节审计**：按字节数而非字符数校验所有字段名与值的上限，防多字节中文突破 64 字节。
- [ ] **字段 TTL 冲突核查**：确认目标键不依赖 `HEXPIRE`/`HSETEX`，或已按 `hashtable` 口径规划容量。
- [ ] **主从配置一致**：动态 `CONFIG SET` 后已持久化至配置模板，确保主从与重启后参数统一。
- [ ] **样本编码抽验**：预发导入真实分布样本，用 `OBJECT ENCODING` 与 `MEMORY USAGE` 确认命中率。
- [ ] **巡检监控就绪**：配置慢日志阈值与低频 `SCAN` 抽样脚本，持续追踪异常升级与超大 `listpack`。
