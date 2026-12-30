# Redis jemalloc 内存碎片与 ActiveDefrag 解析：碎片率计算与扫描节流

> Redis 在长期高频读写、键过期淘汰与变长对象更新后，常出现操作系统视角内存占用持续攀升而有效数据量并未增长的现象。该现象的核心诱因在于底层分配器 jemalloc 的页内空洞与内存页滞留。本文从物理成因、指标口径、在线迁移原理、占空比节流公式及上线边界五个维度展开系统解析。

## 一、内存碎片的物理成因与分配机制

内存碎片并非 Redis 数据结构自身的逻辑冗余，而是操作系统虚拟内存页管理与用户态内存分配器对齐策略共同作用的结果。理解碎片演化必须先厘清 jemalloc 的分级分配模型。

### 1.1 分级尺寸与内存页对齐

Redis 在 Linux 环境下默认使用 jemalloc 作为内存分配器，而不直接频繁调用系统级 `brk` 或 `mmap`。jemalloc 通过预申请大块内存空间（Extent/Arena），再按固定尺寸等级（Size Class）切分给上层对象使用。

对于小对象请求，jemalloc 将内存划分为若干离散梯度（如 8B、16B、32B、48B、64B 等），并将同一规格的槽位组织在连续的 4KB 物理内存页（Run/Slab）中。这种设计消除了每次分配时的锁竞争与元数据搜索开销。

当上层申请 19 字节的 SDS 字符串时，jemalloc 会向上取整分配一个 32 字节的槽位；多出的 13 字节在对象生命周期内无法被其他对象复用，这构成了第一层空间损耗。

### 1.2 内部碎片与外部碎片差异

从空间归属角度，内存损耗可拆解为内部碎片与外部碎片两类形态。两者在产生位置、统计归属与回收难度上存在本质区别。

- **分配器内部碎片**：由尺寸等级向上取整引起，存在于单个已分配槽位内部，随该键的释放而自动消失，ActiveDefrag 无法也不需要消除此类开销。
- **页内空洞外部碎片**：同一个 4KB 内存页原本承载了 128 个 32 字节槽位，若其中 120 个键被删除或过期，仅剩 8 个长生命周期键仍驻留在该页中，操作系统便无法回收这整页 4KB 物理内存。
- **页级滞留开销**：即使某个内存页内所有槽位已全部释放，若 jemalloc 的脏页衰减定时器尚未触发 `madvise(MADV_DONTNEED)`，这部分干净或脏页仍计入进程 RSS。

当大量业务键遵循幂律分布或存在大批短周期缓存混杂少量永久配置键时，极易在海量 4KB 内存页中形成“每页残存少数孤立键”的稀疏分布，推动外部碎片率快速走高。

### 1.3 键删除与值扩容的碎片演化

除了随机删键外，变长数据结构（如 String 追加、Hash 增删字段、List 频繁推入弹出）的原地重分配也是碎片扩大的关键路径。

在 Redis 中修改一个已存在的长字符串或扩容哈希表桶数组时，若原槽位所在的尺寸等级无法容纳新长度，Redis 会向 jemalloc 申请更大梯度的新槽位，随后释放旧槽位。旧槽位所在的内存页若仍被相邻键占用，便直接留下不可合并的空洞。

以下流程展示了键更新与删除如何逐步演变为需要在线整理的稀疏页，以及 ActiveDefrag 的介入路径：

```mermaid
flowchart TD
    A["高频读写与键过期删除"] --> B["旧 4KB 内存页出现大量空槽位"]
    B --> C{"同页是否仍存在活跃键"}
    C -- "否（整页空闲）" --> D["jemalloc 衰减后归还 OS"]
    C -- "是（稀疏驻留）" --> E["OS 无法回收该物理页"]
    E --> F["allocator_active 显著高于 allocated"]
    F --> G{"满足 ActiveDefrag 触发阈值"}
    G -- "是" --> H["复制对象至紧凑新页并更新指针"]
    H --> I["旧页彻底清空并触发异步归还"]
    G -- "否" --> J["维持现状等待自然淘汰或重启"]
```

## 二、碎片率指标拆解与口径辨析

运维监控中最常被引用的指标是 `mem_fragmentation_ratio`，但单一比值极易掩盖真实问题来源。必须结合 `INFO memory` 输出的分配器细粒度字段进行交叉定界。

### 2.1 RSS 与已用内存差值

在标准定义中，全局碎片率计算公式为 `mem_fragmentation_ratio = used_memory_rss / used_memory`。其中 `used_memory` 代表 Redis 内部统计的逻辑分配总量，而 `used_memory_rss` 是操作系统视角下该进程实际占用的物理内存页（VmRSS）。

当 `mem_fragmentation_ratio > 1.0` 时，超出 1.0 的部分包含 Redis 进程自身代码段开销、主从复制缓冲区或 jemalloc 碎片；若该比值长期处于 `1.5` 以上且伴随物理内存紧张，通常意味着存在严重内存碎片。

相反，若 `mem_fragmentation_ratio < 1.0`，往往表明物理内存已经严重不足，操作系统将部分 Redis 内存页换出到了磁盘 Swap 分区，此时系统读写延迟将急剧恶化，而非“内存利用率更高”。

### 2.2 分配器统计的三大核心字段

为区分碎片究竟卡在 jemalloc 内部页空洞，还是卡在已释放但未归还操作系统的页缓存，Redis 4.0 及以上版本在 `INFO memory` 中暴露了三组精细化计数器：

```text
# Memory
used_memory:1073741824
used_memory_rss:1610612736
mem_fragmentation_ratio:1.50
mem_fragmentation_bytes:536870912
allocator_allocated:1074266112
allocator_active:1449551462
allocator_resident:1584398336
allocator_frag_ratio:1.35
allocator_frag_bytes:375285350
allocator_rss_ratio:1.09
rss_overhead_ratio:1.02
```

上述示例数值为用于口径解析的构造样本。可以看到，`allocator_allocated` 接近 `used_memory`；`allocator_active` 则反映包含活跃对象所在全部 4KB 内存页的总字节数；`allocator_resident` 进一步囊括了 arena 中尚未被 OS 回收的空闲滞留页。

下表汇总了 `INFO memory` 中核心碎片相关字段的数学口径与物理归因：

| 指标名称 | 计算表达式 | 核心物理含义 | 异常排查方向 |
| --- | --- | --- | --- |
| `mem_fragmentation_ratio` | `used_memory_rss / used_memory` | OS 物理页与逻辑分配量总比值 | 大于 1.5 查碎片，小于 1.0 查 Swap |
| `allocator_frag_ratio` | `allocator_active / allocator_allocated` | 活跃页内空洞率（外碎片核心） | 偏高时适合开启 ActiveDefrag |
| `allocator_rss_ratio` | `allocator_resident / allocator_active` | jemalloc 保留未归还页比例 | 偏高时检查 `jemalloc-bg-thread` |
| `rss_overhead_ratio` | `used_memory_rss / allocator_resident` | 分配器之外的进程基础开销 | 偏高时检查共享库或堆栈膨胀 |
| `mem_fragmentation_bytes` | `used_memory_rss - used_memory` | 物理与逻辑占用的绝对字节差 | 用于过滤小实例的百分比噪音 |

### 2.3 低内存场景下的虚高假象

在实例数据量极小时，单纯依赖 `mem_fragmentation_ratio` 阈值触发告警会产生大量误报。Redis 进程启动后，即便尚未写入任何业务键，代码段、基础字典与事件循环结构也会占用数 MB 物理内存。

例如，当 `used_memory` 仅为 5 MB 而 `used_memory_rss` 为 15 MB 时，计算得出的碎片率高达 `3.0`，但绝对差值仅有 10 MB。这属于固定底噪带来的分母效应，此时即使强制执行碎片整理也无法释放有价值的物理空间。

## 三、在线碎片整理原理与迁移机制

传统解决碎片的方式依赖主从切换与实例重启，但在高吞吐长连接架构下，全量重启或切换会触发连接重建与缓存预热压力。ActiveDefrag 提供了无需停机的在线局部搬迁能力。

### 3.1 指针重定位与无锁迁移思路

ActiveDefrag 的本质是“主动搬迁稀疏页中的幸存对象”。底层借助 jemalloc 提供的非标准扩展接口 `je_get_defrag_hint`，Redis 能够在不遍历底层页表的前提下，以 O(1) 时间复杂度判断某块内存指针是否处于低利用率的老旧 Run 中。

一旦判定某个指针满足搬迁条件，整理逻辑会重新执行一次 `zmalloc` 申请相同长度的新内存。由于 jemalloc 倾向于从当前活跃且紧凑的 Run 中分配空间，新对象会被集中安置到新物理页。

随后，Redis 将新内容完整拷贝至新地址，更新上层容器（如全局字典条目、SDS 引用或跳跃表节点）中的指针指向，最后调用 `zfree` 释放旧指针。当旧页中最后一个幸存对象迁出后，该页即被彻底释放。

### 3.2 四类高频对象的扫描覆盖

为了确保碎片整理不会破坏数据一致性，Redis 针对核心数据结构编写了专门的重分配函数，确保内部多层指针能够同步更新：

- **String 与全局键名**：直接对 SDS 字符串缓冲区和 `dictEntry` 结构体进行重定位，同步刷新哈希桶链表指向。
- **Hash 与 Set 集合**：针对紧凑编码（listpack/ziplist）直接整块搬迁；针对哈希表编码，则逐条重分配内部的 `dictEntry` 及其键值 SDS。
- **List 列表结构**：遍历 `quicklist` 的每一个双向链表节点，对节点头部及底层连续压缩块分别向 jemalloc 查询碎片提示并重定位。
- **ZSet 有序集合**：同时覆盖用于按成员名查找的哈希字典与用于按分值排序的 `zskiplistNode` 节点及其各层前向指针数组。

若遇到包含数十万字段的超大 Hash 或 ZSet，单次完整扫描会直接阻塞事件循环。因此 Redis 设计了游标暂停机制，超出单步字段上限后将剩余游标压入 `defragLater` 延迟队列，留待后续时间片继续消化。

### 3.3 主线程时间片与后台归还页

需要严格区分一个常见认知偏差：ActiveDefrag 本身运行在 Redis 主线程的事件循环钩子（`beforeSleep`）中，并非由独立后台线程并发执行。由于主线程直接修改字典与对象指针，无需引入额外的互斥锁即可保证原子性。

真正异步在后台运行的组件是 jemalloc 的后台清理线程（由 `jemalloc-bg-thread` 参数控制，Redis 6.0 及以上默认开启）。当主线程通过 ActiveDefrag 搬空旧物理页并调用 `zfree` 后，这些空白页的 `madvise` 操作系统归还操作会由 jemalloc 后台线程按衰减周期异步执行，避免阻塞主线程业务请求。

## 四、触发阈值与扫描节流控制模型

将对象搬迁放在主线程运行，意味着整理操作与客户端命令处理共享同一套 CPU 时间片。若缺少精准的节流阀，高频内存拷贝将直接推高命令尾延迟。

### 4.1 启停双阈值与防抖设计

Redis 并未在 `activedefrag yes` 开启后便持续空转扫描，而是设置了一套结合绝对字节量与相对碎片率的“双门限”防抖机制。

首先，实例的内部碎片绝对字节数（`allocator_active - allocator_allocated`）必须大于等于 `active-defrag-ignore-bytes`（默认 100 MB）。这一前置条件直接过滤掉了小内存实例的低价值整理任务。

其次，当前内部碎片百分比（`allocator_frag_ratio - 1` 换算为百分数）必须达到 `active-defrag-threshold-lower`（默认 10，即 10%）。唯有同时满足字节下限与比例下限，主线程才进入整理状态；一旦整理完成使比例回落至下限以下，扫描自动休眠。

### 4.2 占空比的线性插值公式

当确认进入整理周期后，Redis 依据当前碎片严重程度动态调节主线程让渡给 ActiveDefrag 的 CPU 时间占比，其调度强度在 `cycle-min` 与 `cycle-max` 之间呈线性插值分布。

设 `frag_pct` 为当前分配器内部碎片率百分比，`lower` 与 `upper` 为上下限阈值，`c_min` 与 `c_max` 为对应占空比上下限。当 `frag_pct >= upper` 时，直接以最大占空比 `c_max` 执行扫描；当介于两者之间时，计算公式如下：

`cpu_pct = c_min + (frag_pct - lower) * (c_max - c_min) / (upper - lower)`

以下 Python 脚本用于演示在假设输入参数下，不同碎片率水平对应的 CPU 占空比及每 100ms 周期内的单次微秒级预算：

```python
def calc_defrag_budget(
    frag_pct: float,
    lower: int = 10,
    upper: int = 100,
    c_min: int = 1,
    c_max: int = 25,
    cycle_ms: int = 10,
) -> tuple[float, float]:
    """根据假设输入演示占空比与单周期预算计算。"""
    if frag_pct < lower:
        return 0.0, 0.0
    if frag_pct >= upper:
        cpu_pct = float(c_max)
    else:
        cpu_pct = c_min + (frag_pct - lower) * (c_max - c_min) / (upper - lower)
    budget_us = (cpu_pct / 100.0) * cycle_ms * 1000.0
    return round(cpu_pct, 2), round(budget_us, 1)

# 假设输入仅作公式推导演示
for pct in (8, 10, 28, 55, 100, 140):
    print(pct, calc_defrag_budget(pct))
```

在上述推导演示中，默认 `cycle-min=1` 与 `cycle-max=25` 决定了整理负载在轻度碎片时极度克制，仅在碎片翻倍时才放大至四分之一时间片。

### 4.3 扫描时间片与大键避让约束

获得本轮周期的微秒级时间预算后，ActiveDefrag 调用 `dictScan` 遍历主字典，并在每次批处理少量键后检查已消耗的系统单调时钟 `ustime()`。一旦耗时逼近预算上限，函数立即保存当前字典游标并退出，将控制权交还给网络事件分发器。

除总时间预算外，`active-defrag-max-scan-fields`（默认 1000）构成了单对象级熔断护栏。若遇到包含 50 万个字段的巨型 Hash，扫描器在检查完 1000 个字段后即刻中止对该键的深度遍历，防止单个大键内部扫描耗尽甚至数倍击穿单次时间预算。

## 五、不同版本下的核心参数与默认值演进

自 Redis 4.0 首次引入 ActiveDefrag 以来，社区在 5.0、6.0 及 7.0 版本中对扫描算法与默认节流边界进行了多次重构，直接沿用旧版调优经验可能导致配置失衡。

### 5.1 核心配置项的阈值与边界

生产环境中控制碎片整理行为的参数共有七项，除开关本身外均支持通过 `CONFIG SET` 在线热修改，无需重启服务。下表列出了各配置项的适用边界与 Redis 7.x 默认基线：

| 参数名称 | 默认值（7.x） | 生效语义与控制边界 | 调优建议范围 |
| --- | --- | --- | --- |
| `activedefrag` | `no` | 控制在线碎片整理总开关 | 碎片持续高于 1.3 时开启 |
| `active-defrag-ignore-bytes` | `100mb` | 触发整理的最小碎片绝对字节数 | 100mb ～ 512mb |
| `active-defrag-threshold-lower` | `10` | 启动整理的最小内部碎片百分比 | 10 ～ 20 |
| `active-defrag-threshold-upper` | `100` | 触发最高 CPU 占空比的碎片百分比 | 80 ～ 100 |
| `active-defrag-cycle-min` | `1` | 达到下限时的最小 CPU 占比（%） | 1 ～ 5（高并发从低值起） |
| `active-defrag-cycle-max` | `25` | 达到上限时的最大 CPU 占比（%） | 15 ～ 30（避免超 40） |
| `active-defrag-max-scan-fields` | `1000` | 大集合单次扫描的最大字段数上限 | 500 ～ 1000 |

下面给出一份用于容器化或托管环境的标准配置片段，展示安全节流基线的声明式写法：

```yaml
# redis.conf 核心碎片治理片段（适用于 Redis 6.2 / 7.x）
activedefrag: "yes"
jemalloc-bg-thread: "yes"
active-defrag-ignore-bytes: "200mb"
active-defrag-threshold-lower: 15
active-defrag-threshold-upper: 100
active-defrag-cycle-min: 2
active-defrag-cycle-max: 20
active-defrag-max-scan-fields: 1000
```

### 5.2 版本演进中的默认策略差异

在 Redis 4.0 初期版本（ActiveDefrag v1）中，`active-defrag-cycle-min` 默认高达 `5`，且 `active-defrag-cycle-max` 默认设为 `75`。这导致当碎片率达到上限时，主线程可能将四分之三的算力消耗在内存搬迁上，极易引发请求超时。

Redis 5.0 引入了 ActiveDefrag v2 架构，改进了 `je_get_defrag_hint` 的精确度并引入延迟补偿调度，将默认占空比大幅收紧至 `cycle-min=5` 与 `cycle-max=25`。

进入 Redis 6.0 与 7.0 时代后，官方进一步将 `active-defrag-cycle-min` 下调至 `1`，使常态化开启该特性的 CPU 抖动降至最低，同时默认启用 `jemalloc-bg-thread yes` 来加速空闲页异步回收。

## 六、碎片诊断与模拟推导计算示例

在决定是否启用整理或评估内存释放效果时，需要通过标准指令提取多维状态并建立可量化的评估模型。

### 6.1 采集命令与指标交叉核对

日常巡检过程中，可通过标准客户端读取内存摘要、jemalloc 内部统计及当前整理任务累计命中情况，相关诊断命令如下：

```bash
# 1. 查看内存全局与分配器细粒度碎片率
redis-cli -h 127.0.0.1 -p 6379 INFO memory | grep -E "used_memory|allocator|frag|defrag"

# 2. 获取结构化内存诊断报告（含碎片率、大键统计与分配器开销）
redis-cli -h 127.0.0.1 -p 6379 MEMORY STATS

# 3. 输出 jemalloc 底层各 Arena 分布与脏页详细状态（耗时极短但输出较长）
redis-cli -h 127.0.0.1 -p 6379 MEMORY MALLOC-STATS
```

在关注 `INFO memory` 时，需同步核对 `active_defrag_hits` 与 `active_defrag_misses` 计数器。hits 增长且 `allocator_active` 收敛说明搬迁有效；misses 远高于 hits 则表明页尚未达到搬迁条件。

### 6.2 假设场景下的碎片率算例

为了直观区分不同阶段的回收潜力，以下构造一段可复现的 Python 推导脚本，基于假设输入演示如何识别“真碎片”与“假碎片”。

```python
def diagnose_frag(used_mb, rss_mb, active_mb, alloc_mb, res_mb):
    """基于假设输入计算多维碎片率并输出处置建议。"""
    os_frag = round(rss_mb / used_mb, 2)
    in_frag = round(active_mb / alloc_mb, 2)
    ret_ratio = round(res_mb / active_mb, 2)
    hole_mb = round(max(0.0, active_mb - alloc_mb), 1)
    if os_frag < 1.0:
        advice = "Swap risk"
    elif in_frag >= 1.20 and hole_mb >= 100:
        advice = "Enable ActiveDefrag"
    elif ret_ratio >= 1.25:
        advice = "Check bg-thread"
    else:
        advice = "Normal"
    return os_frag, in_frag, ret_ratio, hole_mb, advice

# 假设输入：逻辑内存 4096MB，活跃页 5734MB，RSS 6144MB
print(diagnose_frag(4096, 6144, 5734, 4100, 5950))
```

在该假设算例中，逻辑分配为 4100 MB，但活跃页占用了 5734 MB，`internal_frag` 为 `1.40` 且可整理页空洞高达 1634 MB，明确指向适合通过 ActiveDefrag 治理的场景。

以下为隔离实验环境的 Lua 模拟脚本，先批量写入变长键再按比例删除，用以观察 `allocator_frag_ratio` 变化：

```lua
-- 在隔离测试实例中批量写入后删除 70% 键以构造页内稀疏空洞
local prefix = KEYS[1] or "frag_test:"
local total = tonumber(ARGV[1]) or 10000
for i = 1, total do
    local payload = string.rep("x", (i % 120) + 24)
    redis.call("SET", prefix .. i, payload)
end
for i = 1, total do
    if i % 10 < 7 then
        redis.call("DEL", prefix .. i)
    end
end
return redis.call("DBSIZE")
```

### 6.3 延迟抖动与内存回收监控

开启 ActiveDefrag 期间，运维体系需要同时盯紧内存回收进度与主线程响应延迟。可以将定期采集的指标写入可观测性系统，或通过统一的 JSON 告警规则映射进行阈值联动：

```json
{
  "rules": [
    {
      "name": "HighInternalFrag",
      "expr": "redis_allocator_frag_ratio > 1.35 and redis_allocator_frag_bytes > 209715200",
      "for": "15m",
      "action": "evaluate_activedefrag"
    },
    {
      "name": "DefragLatencySpike",
      "expr": "redis_latency_spike_ms > 20 and redis_active_defrag_running > 0",
      "for": "2m",
      "action": "throttle_cycle_max"
    }
  ]
}
```

对于已接入时序或关系型巡检库的平台，也可通过如下 SQL 查询筛选出符合“高内碎片且达到绝对字节门槛”的待治理实例清单：

```sql
SELECT
    instance_id,
    ROUND(used_memory_rss / 1048576.0, 1) AS rss_mb,
    ROUND(allocator_active / NULLIF(allocator_allocated, 0), 2) AS frag_ratio,
    ROUND((allocator_active - allocator_allocated) / 1048576.0, 1) AS hole_mb
FROM redis_memory_snapshots
WHERE collected_at >= NOW() - INTERVAL '1 hour'
  AND (allocator_active - allocator_allocated) >= 209715200
ORDER BY hole_mb DESC;
```

## 七、常见配置误区与高危边界限制

ActiveDefrag 并非无副作用的通用开关，若忽略底层依赖条件与运行期并发约束，可能出现配置失效甚至触发严重资源争抢。

### 7.1 编译分配器与容器限制

ActiveDefrag 强依赖 jemalloc 提供的定制化指针探测函数。若当前运行的 Redis 二进制文件在编译时指定了 `MALLOC=libc`（即使用系统 glibc malloc），则执行 `CONFIG SET activedefrag yes` 会直接返回错误，提示分配器不支持该特性。

可通过 `INFO memory` 的 `mem_allocator` 确认分配器为 `jemalloc-5.x`。在容器环境下，若只配置容器 Limit 而未设置 Redis `maxmemory`，碎片升高时仍可能先触发 OOM Killer。

### 7.2 盲目调高占空比引发卡顿

在业务高峰期出现内存告警时，部分运维策略会将 `active-defrag-cycle-max` 直接拉高至 `60` 甚至 `80`，期望尽快压低 RSS。这种操作存在极高风险。

因为 ActiveDefrag 与客户端请求共享单线程事件循环，当占空比过高且实例内存在大量复杂集合对象时，单次整理循环耗时将挤压正常读写请求的处理窗口，导致客户端批量出现超时抖动与连接池重试雪崩。

线上动态调整应遵循“小步慢跑”原则，通过 `redis-cli` 逐步调节占空比并即时观测延迟：

```bash
# 动态开启整理并设定保守节流上限（不重启实例）
redis-cli CONFIG SET active-defrag-ignore-bytes 209715200
redis-cli CONFIG SET active-defrag-threshold-lower 15
redis-cli CONFIG SET active-defrag-cycle-min 1
redis-cli CONFIG SET active-defrag-cycle-max 15
redis-cli CONFIG SET activedefrag yes

# 观测慢查询与事件循环延迟事件是否上升
redis-cli LATENCY LATEST
```

### 7.3 持久化叉分期间的资源争抢

Redis 执行 RDB 快照（`BGSAVE`）或 AOF 重写（`BGREWRITEAOF`）时，会通过 `fork()` 系统调用创建子进程，并依赖操作系统的写时复制（Copy-on-Write，CoW）机制共享内存页。

若此时主线程同时运行 ActiveDefrag 大规模搬迁旧对象并释放原内存页，会导致父进程高频修改内存页映射，从而强制操作系统为共享页分配大量全新物理副本，瞬间放大额外内存消耗。

为此，Redis 源码在调度逻辑中内置了保护机制：当检测到存在活跃的持久化子进程时，主循环会自动暂停 ActiveDefrag 扫描任务，待子进程退出后再恢复执行。因此，在频繁触发 RDB 备份或主从全量同步的节点上，碎片整理的实际有效时间窗口会相应缩短。

## 八、核心技术总结与上线检查清单

针对 Redis 内存碎片的治理，核心在于区分“页内空洞”、“页级滞留”与“底层底噪”，在保护主线程延迟的前提下渐进回收物理内存。

### 8.1 碎片治理的核心技术要点

下表对常见碎片表现与标准工程处置路径进行了归类对照，可作为日常故障定位参考：

| 观察到的异常特征 | 根本技术归因 | 首选处置动作 | 预期效果与边界 |
| --- | --- | --- | --- |
| `allocator_frag_ratio > 1.3` 且字节差大 | 大量删除或变长更新造成 4KB 页空洞 | 开启 ActiveDefrag 并设温和占空比 | 活跃页数逐步下降，耗时数分钟至数小时 |
| `allocator_rss_ratio > 1.25` 但内碎片低 | jemalloc 空闲页未及时归还 OS | 核查 `jemalloc-bg-thread` 或手动 `MEMORY PURGE` | 快速释放冗余 RSS，注意 `MEMORY PURGE` 为同步阻塞 |
| `mem_fragmentation_ratio < 1.0` | 物理内存耗尽导致进程页被换出至 Swap | 立即扩容或清理冷数据，关闭 Swap 倾向 | 避免磁盘 I/O 拖拽引发服务彻底假死 |
| 开启整理后延迟毛刺明显抬升 | 占空比过高或存在巨型集合键阻塞 | 调低 `cycle-max` 与 `max-scan-fields` | 平滑 CPU 消耗，延长总整理完成时间 |
| `fork` 期间 RSS 依然短暂飙升 | CoW 机制叠加常规写入导致页分裂 | 错峰执行备份，预留至少 30% 物理内存余量 | 防止峰值期间被 cgroup OOM Killer 终止 |

### 8.2 生产变更前的上线检查清单

在生产环境正式启用或调整 ActiveDefrag 参数前，建议逐项核对以下技术清单：

1. **分配器与版本核验**：确认 `INFO memory` 中 `mem_allocator` 为 `jemalloc`（建议 5.1 及以上），且实例版本处于 Redis 5.0+（具备完善的 v2 延迟节流特性）。
2. **内碎片归因验证**：确认 `allocator_frag_ratio >= 1.25` 且 `allocator_active - allocator_allocated >= 200 MB`，排除小实例底噪或未归还干净页导致的误判。
3. **占空比保守基线**：初始启用阶段将 `active-defrag-cycle-min` 设为 `1`～`2`，`active-defrag-cycle-max` 限制在 `15`～`20`，严禁在业务峰值直接设置大于 `40` 的上限。
4. **大键扫描护栏确认**：确认 `active-defrag-max-scan-fields` 保持在 `500`～`1000` 区间，防止单个百万级元素集合拖慢事件循环。
5. **物理内存余量兜底**：确认宿主机或容器可用内存相对 `used_memory` 留有充足余量（应对整理期间瞬时重分配与持久化 `fork` 写时复制峰值），并配置 `LATENCY MONITOR` 阈值告警以便异常时即时回滚关闭（`CONFIG SET activedefrag no`）。
