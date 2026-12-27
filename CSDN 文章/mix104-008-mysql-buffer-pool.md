# MySQL Buffer Pool 深度调优实战：LRU 冷热分区与预热配置

> 一次凌晨 2 点的全表对账任务上线后，我们核心订单库没有任何慢 SQL 报错，但读写 QPS 却在 40 秒内腰斩，P99 响应从 12 ms 飙升到 680 ms。监控显示 `InnoDB Buffer Pool` 命中率依然高达 97.4%，差一点误导我们去扩容 CPU。直到拉开 `innodb_buffer_pool_pages_data` 和 `old` 区淘汰速率曲线，才看清整片热点索引页已经被一次性扫描冲出了内存。

在 InnoDB 体系里，Buffer Pool 几乎决定了 80% 以上的数据库吞吐表现。很多人调优时只会机械套用“物理内存的 70%”，却很少真正配置冷热分区、实例拆分、刷盘水位和重启预热。

这篇文章结合我过去三年维护多套 64 GB～512 GB 内存 MySQL 8.0 实例的实战经验，从内存结构、LRU 中点插入机制、多实例并发、脏页抖动治理到重启预热，给出一套可直接落地的调优方案与监控脚本。

## 一、缓冲池内存结构与核心指标

调优之前，必须先厘清 Buffer Pool 里到底装了什么，以及哪些监控指标在说真话、哪些指标具有强烈的欺骗性。

### 1.1 四大内部区域职责划分

Buffer Pool 并不是一整块无差别的 byte 数组，而是按 16 KB 为默认单位（`innodb_page_size`）划分为数据页、索引页、Undo 页、自适应哈希索引、Change Buffer 以及锁信息等结构。所有物理页的生命周期都围绕 Free、LRU 和 Flush 三条双向链表展开。

Free List 管理刚启动或刚清空的空闲页框；LRU List 维护所有从磁盘读入的缓存页并负责淘汰决策；Flush List 则追踪已经被修改但尚未刷回磁盘的脏页，支撑崩溃恢复与 Checkpoint 推进。

在 64 位 Linux 环境中，控制块元数据本身大约会占用数据内存的 5% 左右。因此当你把 `innodb_buffer_pool_size` 设成 48 GB 时，InnoDB 实际向操作系统申请的物理内存通常会接近 50.5 GB，预算余量必须把这一块算进去。

### 1.2 命中率失真与真实判据

新手最爱盯的指标是 Buffer Pool 逻辑命中率，算出来的数字往往是 99.5% 甚至 99.9%。问题在于逻辑读基数非常庞大，哪怕每秒多出 5000 次磁盘物理读，只要每秒逻辑读有 100 万次，命中率依然好看得像在度假。

更可怕的是 SSD 时代的一次随机物理读虽然只需 0.1～0.3 ms，但当并发突增时，IOPS 队列深度和互斥锁争用会迅速把延迟放大十倍。所以线上排障我几乎不单看总命中率百分比，而是同时看**物理读页速率**、**old 区淘汰率**和**等待空闲页次数**。

| 指标 | 健康参考 | 异常警戒 | 排查重点 |
| --- | --- | --- | --- |
| 逻辑命中率 | ≥ 99.5% | < 99.0% | 仅宏观参考，结合物理读 |
| `reads/s` | 低位平稳 | 陡增 5 倍 | 穿透内存的磁盘读 |
| `wait_free` | 恒为 0 | > 0 持续涨 | 可用页告急，刷盘慢 |
| `made_young` | 平滑稳定 | `old` 暴涨 | 扫描或预读污染信号 |
| 脏页占比 | 10%～45% | > 70% | 突发 Checkpoint 风险 |

### 1.3 总内存占比与安全余量

业内流传最广的经验值是“物理内存的 60%～75%”，但这只适用于**独占物理机或独占云主机、且没有重型旁路进程**的场景。在实际生产里，我按机器规格分级留余量，而不是一刀切。

比如 16 GB 的小规格云库，如果硬塞 12 GB 给 Buffer Pool，剩给 OS Page Cache、连接线程栈、排序缓冲（`sort_buffer_size`）、监控 Agent 和日志进程的只剩 4 GB，遇到 500 并发连接很容易触发 OOMKill。此时设 9～10 GB（约 60%）稳妥得多。

而对于 128 GB 或 256 GB 的专用主库，操作系统和连接栈本身只需预留 16～28 GB 就绰绰有余，此时 Buffer Pool 比例反而可以大胆拉高到 72%～78%，把珍贵的内存尽量留给热数据页。

## 二、冷热分区机制与全表扫描防护

理解并调好改进型 LRU 链表，是避免“一条烂 SQL 拖垮整个实例”最划算的手段，零硬件成本却立竿见影。

### 2.1 中点插入策略工作流

如果 InnoDB 使用朴素 LRU，新读进来的数据页直接插到链表头部，那么凌晨一次全表扫描或者 `mysqldump` 逻辑备份就会把所有核心热页挤出尾部。为此 InnoDB 把 LRU 链表切成了两段：**New（Young）热区** 和 **Old 冷区**。

```mermaid
flowchart LR
    D["磁盘数据页读入"] --> M["midpoint 中点插入 Old 区头部"]
    M --> O["Old 区停留观察（默认约占 37%）"]
    O --> C{"再次访问间隔 > old_blocks_time ?"}
    C -- "是（真热点）" --> Y["晋升到 New 区头部（约占 63%）"]
    C -- "否（一次性扫描）" --> T["随新页推进滑向 Old 尾部"]
    Y --> K["仅当位于热区后 1/4 再访问才回头部"]
    T --> E["淘汰驱逐释放页框"]
```

核心玄机在于两个保护动作：新页从 `midpoint` 插入 Old 区头部，而不是直接霸占热区；而且只有同一页在停留超过 `innodb_old_blocks_time` 毫秒后**再次被访问**，才能晋升到 New 区头部。

一次性全表扫描虽会在几十毫秒内连续读同一页的多条记录，但时间远小于默认 1000 ms，因此大表只会在 Old 区打转并迅速淘汰，碰不到热区。

### 2.2 预读与热页污染场景

那为什么有些实例即使没改过 LRU 参数，还是会被扫描污染？我遇到过两类高频原因。第一类是 `innodb_old_blocks_time` 被历史模板误配成 `0`，直接废掉了时间窗口保护，只要扫描一次一页内的两条记录就会立刻把冷页顶进热区。

第二类是**线性预读**（`innodb_read_ahead_threshold`）与**随机预读**（`innodb_random_read_ahead`）。NVMe SSD 环境下，顺序扫描触发 64 页批量预读容易瞬间塞满 Old 区，挤占内存带宽。

在线上 SSD 实例里，我默认关闭 `innodb_random_read_ahead`，并将阈值保持在 56。若 `read_ahead_evicted / read_ahead` 长期大于 30%，说明预读多半在帮倒忙。

### 2.3 三大关键阈值调参经验

围绕冷热分区，真正值得动手调的是下面这三个参数。调优时切忌盲目追求极端值，核心是结合业务冷热比与扫描频率做权衡。

| 参数名 | 默认值 | 推荐调优范围 | 适用场景与取舍 |
| --- | --- | --- | --- |
| `innodb_old_blocks_pct` | 37 | 35～45（高扫描库）；25～30（纯热 OLTP） | 调大增强抗污染能力，但热区可用空间相应缩小 |
| `innodb_old_blocks_time` | 1000 ms | 1000～3000 ms（偶发大查询建议 2000） | 越小越容易晋升，设 0 基本丧失防污染效果 |
| `innodb_lru_scan_depth` | 1024 | 256～1024（按 instance 数折算） | 每实例后台扫描深度；多实例过大易拉高 I/O 尖峰 |

有一点特别容易被忽略：在热区内部为了避免每次高频点查都要抢锁移动链表节点，InnoDB 还设了一个优化规则——只有位于 New 区后 1/4 的页被再次访问时，才会移回头部。这也是热区访问吞吐极高的原因之一。

## 三、多实例与切片大小并发调优

当 Buffer Pool 从几 GB 涨到几十甚至上百 GB 时，单实例下所有读写线程都要竞争同一把 LRU 锁和 Flush 锁，多核 CPU 很快会卡在 mutex 上空转。

### 3.1 实例拆分降低锁争用

`innodb_buffer_pool_instances` 可以把大缓冲池切分成多个完全独立的子缓冲池，各自拥有独立的 Free/LRU/Flush 链表和互斥锁。InnoDB 通过页号哈希将请求分散到不同实例，显著降低高并发下的锁冲突。

但在配置时要守住三条底线：第一，单个实例大小至少保留 **1 GB**（否则收益抵不过调度与内存碎片开销）；第二，如果总池小于 1 GB，InnoDB 会强制只用 1 个实例；第三，**不要**无脑跟 CPU 核数 1:1 对齐，128 核机器设 128 个实例会导致单池碎片严重、后台刷盘线程过度切分。

我们的实践标尺如下：8～16 GB 设 4～8 个实例；32～64 GB 设 8 个实例；128 GB 以上设 8～16 个实例（通常封顶 16，极高并发再评估 24～32）。

### 3.2 切片粒度与扩容对齐

MySQL 5.7+ 支持通过 `innodb_buffer_pool_size` 在线扩缩容，背后靠的是 `innodb_buffer_pool_chunk_size`（默认 128 MB）切片分配机制。总大小必须是 `chunk_size × instances` 的整数倍，否则 MySQL 启动或在线扩容时会自动向上对齐，可能导致实际申请内存超出容器 cgroup 上限。

举个真实踩过的坑：一台 64 GB 的实例，`instances=16`，有人手动把 `chunk_size` 改成了 1 GB，算下来对齐粒度变成 **16 GB**。后来尝试把缓冲池从 40 GB 调到 48 GB，没有问题；但另一次小库把 10 GB 对齐成了 16 GB，直接撑爆宿主机内存。所以中小规模库保持 `chunk_size=128M` 最稳，大内存（≥256 GB）想缩短启动分配时间再考虑 256M 或 512M。

### 3.3 大页内存与抖动权衡

在 64 GB 以上的大内存物理机上，开启 OS **Transparent Huge Pages（THP）** 往往对数据库是负优化。内核后台 `khugepaged` 合并内存页时容易引起几百毫秒甚至秒级的 STW 抖动，线上 MySQL 实例应默认关闭 THP（设为 `never`）。

如果有专职 DBA 精细维护，可以考虑静态标准 HugePages（需配合 `large-pages` 参数并精确预留 `vm.nr_hugepages`），可以减少 TLB Miss 带来 2%～5% 的 QPS 收益。但对大部分云主机和小团队而言，关闭 THP + 合理控制 `instances` 已经是性价比最高的组合。

下面是一份经过多套 64 GB 专用 OLTP 生产库验证的 `my.cnf` 参数基线（Buffer Pool 相关核心段）：

```ini
[mysqld]
# 64GB 专用机基线：预留约 16GB 给 OS/连接栈/排序缓冲
innodb_buffer_pool_size = 48G
innodb_buffer_pool_instances = 8
innodb_buffer_pool_chunk_size = 128M

# LRU 冷热分区防护
innodb_old_blocks_pct = 37
innodb_old_blocks_time = 2000
innodb_lru_scan_depth = 512
innodb_random_read_ahead = OFF

# 脏页与刷盘控制（NVMe SSD 参考）
innodb_io_capacity = 4000
innodb_io_capacity_max = 8000
innodb_max_dirty_pages_pct = 75
innodb_max_dirty_pages_pct_lwm = 10
innodb_flush_neighbors = 0

# 重启预热配置
innodb_buffer_pool_dump_pct = 40
innodb_buffer_pool_dump_at_shutdown = ON
innodb_buffer_pool_load_at_startup = ON
```

注意在 SSD 环境下务必将 `innodb_flush_neighbors` 设为 `0`。关闭相邻脏页捆绑刷盘后，写延迟尖峰通常会明显收敛，也不会在高峰期平白无故多刷一堆非必要的邻页。

## 四、脏页刷盘与毛刺抖动治理

如果说 LRU 污染导致的是“读慢”，那脏页刷盘失控导致的就是“读写一起卡死”，在监控上表现为周期性的 0 QPS 跌坑毛刺。

### 4.1 水位线双阈值触发逻辑

Buffer Pool 中的脏页主要通过两个比例阈值调节：`innodb_max_dirty_pages_pct_lwm`（低水位线，MySQL 8.0 默认 10%）和 `innodb_max_dirty_pages_pct`（高水位线，默认 90%）。

当脏页比例低于低水位线时，后台基本保持静默；超过低水位线后，刷盘线程开始按自适应速率平滑吐脏页，避免拖到最后一刻集中爆发；而一旦超过高水位线或 Redo Log 接近写满（Sharp Checkpoint），用户线程就可能被迫停下来同步刷脏，直接引发线上卡顿。

我习惯在写偏重的 OLTP 库上把高水位线略微压到 `75`，同时保留低水位线 `10`（或更高吞吐下调至 `20`），再搭配合理的 `innodb_io_capacity`，让脏页曲线尽量平直，绝不出现“平时攒到 88% 然后猛跌到 40%”的锯齿波形。

### 4.2 读写比例与磁盘吞吐

`innodb_io_capacity` 和 `innodb_io_capacity_max` 决定了 InnoDB 以多快的速度把脏页刷回磁盘。曾经有个云上实例明明买了 20,000 IOPS 的增强型 SSD，参数模板却沿用了默认 `200 / 2000`，大促写入一上来，脏页堆积到 89% 触发同步刷盘，监控上磁盘利用率和 IOPS 却只有 10%。

经验上，把 `innodb_io_capacity` 设为磁盘实测随机写 IOPS 的 40%～60%（一般 SSD 可取 2000～4000），`innodb_io_capacity_max` 设为 75%～85%（如 4000～8000）。同时别忘了检查 `innodb_redo_log_capacity`（MySQL 8.0.30+），过小的 Redo Log 同样会比脏页比例更早触发剧烈刷盘。

### 4.3 刷盘阻塞排查三步法

线上突然出现每隔 10 秒卡顿 1 秒的毛刺时，按以下三步快速确认是不是 Buffer Pool 刷盘导致的：

第一步看 `Innodb_buffer_pool_wait_free` 是否持续递增，同时观察 `Innodb_log_waits` 是否同步增长；第二步查 `SHOW ENGINE INNODB STATUS\G` 中的 `BUFFER POOL AND MEMORY` 与 `LOG` 段，对比 `Modified db pages` 与 `Total large memory allocated` 的比值以及 checkpoint age；第三步看 OS 层 `iostat -x 1` 的 `await` 与 `%util`，判断到底是“参数限速导致磁盘闲着但脏页爆了”，还是“磁盘真被打满了”。

## 五、重启预热与冷启动雪崩防护

生产库最危险的时刻之一不是高并发白天，而是**主从切换或故障重启后的前 10 分钟**。一台 64 GB 内存的数据库刚重启时 Buffer Pool 是空的，如果瞬间接进全量线上流量，几千并发的物理随机读会直接把磁盘打成 100% `%util`，服务甚至可能雪崩无法恢复。

### 5.1 导出比例与加载时机

MySQL 5.6+ 提供的 `dump/load` 机制并不会把几十 GB 的数据页完整写盘，而是只把热页的 `(space_id, page_no)` 索引清单导出到数据目录下的 `ib_buffer_pool` 小文件（通常只有几 MB～几十 MB），重启时再由后台线程按顺序异步批量读回。

`innodb_buffer_pool_dump_pct` 控制导出每个实例 LRU 链表中热页的百分比，默认是 25%。对于热点极其集中的交易库，我常调到 **40%～50%**，既能覆盖白天核心索引和热数据，又避免把夜间低频扫描的页也全塞进来拉长加载时间。

加载本身是后台异步进行的，不会阻塞 MySQL 接收连接。可通过状态变量实时观察预热进度，确认读入页数基本稳定后再切回读写流量。

### 5.2 主动预热与流量爬坡

在线变更冷热参数或观察预热进度，可以用下面这组 SQL 完成，全部支持在线操作无需重启。

```sql
-- 在线调整抗扫描阈值（注意同步写入 my.cnf 持久化）
SET GLOBAL innodb_old_blocks_time = 2000;
SET GLOBAL innodb_old_blocks_pct = 37;

-- 查看当前 dump/load 预热状态与进度
SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool_dump_status';
SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool_load_status';

-- 业务低峰期或计划重启前手工触发一次热页快照导出
SET GLOBAL innodb_buffer_pool_dump_now = ON;
-- 如发现预热占满磁盘影响应急恢复，可随时中止加载
-- SET GLOBAL innodb_buffer_pool_load_abort = ON;
```

如果是新建的只读从库或者磁盘刚换过、没有历史 `ib_buffer_pool` 文件怎么办？此时不要干等用户打流预热，可以提前写一个轻量 SQL 预热脚本，只针对 top 5 核心业务表做 `SELECT COUNT(*) FROM t FORCE INDEX(PRIMARY)`（限速分批执行），并在接入负载均衡前开启 10% → 30% → 60% → 100% 的流量爬坡，每次间隔 3 分钟观察 `Innodb_buffer_pool_reads/s` 是否平稳收敛。

### 5.3 宕机恢复与备份干扰

这里藏着一个隐蔽陷阱：如果服务器是硬断电或 `kill -9` 崩溃，MySQL 根本来不及执行 `dump_at_shutdown`，重启后加载的还是上一次正常关机（可能半年前）留下的过期 `ib_buffer_pool` 快照。

所以我在生产库上加了一个定时任务：每周或每天低峰期（避开全量备份窗口）主动执行一次 `SET GLOBAL innodb_buffer_pool_dump_now = ON`。这能保证万一发生意外宕机，快照也是相对新鲜的。

## 六、监控脚本与线上压测验证

纸上调参百遍，不如真实跑一遍监控和对照数据。下面给出一套我日常巡检和接入告警的标准工具集。

### 6.1 核心状态指标采集SQL

这条 SQL 可以直接查出 Buffer Pool 容量、脏页比例、冷热分区占比、真实物理读和淘汰情况：

```sql
SELECT
  ROUND(@@innodb_buffer_pool_size / 1024 / 1024 / 1024, 2) AS bp_gb,
  @@innodb_buffer_pool_instances AS instances,
  @@innodb_old_blocks_pct AS old_pct,
  @@innodb_old_blocks_time AS old_time_ms,
  MAX(IF(VARIABLE_NAME='Innodb_buffer_pool_pages_total', VARIABLE_VALUE, 0)) AS pages_total,
  MAX(IF(VARIABLE_NAME='Innodb_buffer_pool_pages_free',  VARIABLE_VALUE, 0)) AS pages_free,
  MAX(IF(VARIABLE_NAME='Innodb_buffer_pool_pages_dirty', VARIABLE_VALUE, 0)) AS pages_dirty,
  MAX(IF(VARIABLE_NAME='Innodb_buffer_pool_pages_data',  VARIABLE_VALUE, 0)) AS pages_data,
  MAX(IF(VARIABLE_NAME='Innodb_buffer_pool_wait_free',   VARIABLE_VALUE, 0)) AS wait_free
FROM performance_schema.global_status;
```

想知道具体是哪几张表霸占了缓冲池，可以查 `sys.innodb_buffer_stats_by_table`（大表较多、实例繁忙时慎用，低峰期执行）：

```sql
SELECT object_schema, object_name, allocated, data, pages, pages_hashed, pages_old
FROM sys.innodb_buffer_stats_by_table
ORDER BY pages DESC
LIMIT 15;
```

同时，登录宿主机检查内存、Swap 和透明大页状态也是必备动作：

```bash
# 查看可用内存与 Swap 使用情况（MySQL 主机建议 vm.swappiness=1）
free -h
sysctl vm.swappiness

# 检查透明大页 THP 是否已关闭，期待看到 [never]
cat /sys/kernel/mm/transparent_hugepage/enabled

# 查看持久化预热索引文件大小与最近更新时间
ls -lh /var/lib/mysql/ib_buffer_pool
```

如果 `free -h` 里看到 Swap 持续增长哪怕只有几百 MB，也要立刻警惕：操作系统把 Buffer Pool 内存页换出到磁盘比缓存未命中还要致命得多。

### 6.2 压测对比基线与回滚

仅看单次快照容易误判，我常用一个小脚本以 5 秒为间隔连续采样 1 分钟，看真实变化速率（delta）：

```python
import time, pymysql

KEYS = (
    "Innodb_buffer_pool_read_requests",
    "Innodb_buffer_pool_reads",
    "Innodb_buffer_pool_pages_made_young",
    "Innodb_buffer_pool_pages_old",
)

def snap(cur):
    ph = ",".join(["%s"] * len(KEYS))
    cur.execute(f"SHOW GLOBAL STATUS WHERE Variable_name IN ({ph})", KEYS)
    return {k: int(v) for k, v in cur.fetchall()}

cur = pymysql.connect(host="127.0.0.1", user="mon", password="***").cursor()
p = snap(cur)
for _ in range(12):
    time.sleep(5)
    n = snap(cur)
    dq, dp, dy = n[KEYS[0]] - p[KEYS[0]], n[KEYS[1]] - p[KEYS[1]], n[KEYS[2]] - p[KEYS[2]]
    hit = 100.0 * (1 - dp / dq) if dq else 100.0
    print(f"hit={hit:.2f}% phy/s={dp/5:.1f} yng/s={dy/5:.1f} old={n[KEYS[3]]}")
    p = n
```

下面是一次线上对账任务隔离 + 参数调优后的实测对比快照（64 GB 主库，并发 200 模拟读写混合压测）：

```json
{
  "scenario": "OLTP 200c + 并发 1 亿行全表扫描干扰",
  "before": {
    "old_blocks_time_ms": 0,
    "old_blocks_pct": 20,
    "hit_ratio_pct": 97.42,
    "phy_reads_per_sec": 3180,
    "p99_latency_ms": 684,
    "made_young_per_sec": 4920
  },
  "after": {
    "old_blocks_time_ms": 2000,
    "old_blocks_pct": 37,
    "hit_ratio_pct": 99.68,
    "phy_reads_per_sec": 215,
    "p99_latency_ms": 14.6,
    "made_young_per_sec": 46
  }
}
```

可以看到，仅仅把 `old_blocks_time` 从 0 改回 2000 并恢复 `old_blocks_pct=37`，全表扫描期间的物理读速率下降了 93%，P99 从 684 ms 直接拉回到 14.6 ms，甚至没有增加一分钱硬件投入。

### 6.3 夜间任务隔离与限流

在告警体系里，建议基于 `mysqld_exporter` 配置以下核心 Prometheus 告警规则，做到在业务感知之前先捕获内存异常：

```yaml
groups:
  - name: mysql_buffer_pool
    rules:
      - alert: BPWaitFree
        expr: rate(mysql_global_status_innodb_buffer_pool_wait_free[5m]) > 0
        for: 2m
        labels: { severity: critical }
        annotations: { summary: "空闲页等待，刷盘滞后" }
      - alert: BPDirtyHigh
        expr: mysql_global_status_innodb_buffer_pool_pages_dirty / mysql_global_status_innodb_buffer_pool_pages_total > 0.72
        for: 5m
        labels: { severity: warning }
        annotations: { summary: "脏页比例长期高于 72%" }
      - alert: BPPhyReadSpike
        expr: rate(mysql_global_status_innodb_buffer_pool_reads[5m]) > 1500
        for: 3m
        labels: { severity: warning }
        annotations: { summary: "物理读飙升，排查扫描" }
```

此外，对所有离线统计、对账、导出和大批量历史数据归档任务，最佳实践始终是路由到专用只读从库执行。即便有 LRU 冷热分区兜底，主库依然不应该承受无索引大扫描带来的 I/O 与锁竞争。

## 七、真实复盘汇总：六个高频坑

以下六个坑均来自真实线上故障或迁移踩坑记录，建议在变更前逐一对照避雷：

| 编号 | 高频坑点 | 典型线上现象 | 根因分析 | 推荐修复方案 |
| --- | --- | --- | --- | --- |
| 1 | 盲目迷信命中率 98% | 延迟飙高但误判内存充足 | 逻辑读基数太大掩盖物理读激增 | 同时盯 `reads/s`、`wait_free` 与 `made_young/s` |
| 2 | `old_blocks_time` 误设为 0 | 一条全表扫描拖垮热索引 | 关闭时间窗口保护导致冷页直晋热区 | 生产固定 ≥ 1000 ms（混合负载推荐 2000 ms） |
| 3 | 小规格实例硬塞 75% 内存 | 高并发连接触发 OOMKill | 忽略控制块 5% 开销与线程栈内存 | 小库控在 55%～65%，大库控在 72%～78% |
| 4 | SSD 沿用默认刷盘容量 | 脏页堆积到 89% 定时卡顿 | `io_capacity=200` 远远跑不满 SSD | 按磁盘实测 40%～60% 调大并关闭邻页刷盘 |
| 5 | `chunk_size × instances` 过粗 | 在线扩容后内存超预期对齐 | 对齐粒度达 8～16 GB 导致超额申请 | 常规库保留 `chunk_size=128M` |
| 6 | 崩溃重启后加载陈旧快照 | 故障恢复后物理读暴增难恢复 | 硬宕机未触发关机 dump 快照 | 低峰期定时执行 `dump_now=ON` 刷新快照 |

回看每一次调优，本质上都是在“内存利用效率”和“突发抖动安全性”之间找平衡点。先保证参数没有硬伤，再靠监控指标说话，比一味追求极致参数要可靠得多。

## 八、发布前必看：上线前检查清单

在把 MySQL Buffer Pool 调优参数推送到生产或完成主库升级前，按以下清单逐项核对：

- [ ] **内存余量**：已计入控制块约 5% 开销、连接线程栈及 OS 缓存，确认不会触碰容器或物理机 OOM 红线。
- [ ] **Swap 与大页**：`vm.swappiness` 已设为 `1`（或 `0`），透明大页 THP 状态确认 `[never]`。
- [ ] **LRU 防护**：`innodb_old_blocks_pct` 在 35～40 之间，`innodb_old_blocks_time` ≥ 1000 ms，`innodb_random_read_ahead=OFF`。
- [ ] **实例拆分**：单实例大小 ≥ 1 GB，且 `instances` 不盲目等于 CPU 核数（常规 8～16 封顶）。
- [ ] **切片对齐**：确认 `innodb_buffer_pool_size` 严格为 `chunk_size × instances` 的整数倍。
- [ ] **刷盘匹配**：SSD 环境 `innodb_flush_neighbors=0`，`io_capacity` 与 `io_capacity_max` 与云盘/NVMe 实际能力匹配。
- [ ] **水位保护**：设置 `innodb_max_dirty_pages_pct_lwm=10`、`innodb_max_dirty_pages_pct=75`，规避高水位毛刺。
- [ ] **预热闭环**：开启 `dump_at_shutdown` 与 `load_at_startup`，设置 `dump_pct=40`，并配置低峰期定时 `dump_now`。
- [ ] **监控告警**：已接入 `wait_free`、脏页比例、物理读速率三类核心告警，不再单独盯逻辑命中率。
- [ ] **持久化同步**：所有 `SET GLOBAL` 在线变更已同步写回 `my.cnf`，避免下次重启参数回退。

调优 Buffer Pool 不需要玄学公式。把冷热分区护栏筑牢、把实例与刷盘水位配平、把预热和监控脚本挂好，哪怕是凌晨突然跑起一个重型对账查询，你的核心业务依然可以稳稳站在 99.6% 以上的热缓存里平稳运行。
