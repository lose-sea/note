# MySQL 自适应哈希索引实战：AHI 命中率监控与锁争用关闭时机

> 有一次做大促压测，一台 64 核的 MySQL 8.0 从库 CPU 刚跑到 55%，P99 点查延迟却突然从 2ms 飙升到 180ms。排查发现不是磁盘 IO 饱和，而是大量并发线程死死堵在 `btr_search_latch` 读写锁上抢自适应哈希索引。这篇把 AHI 的工作机制、区间命中率算法、锁争用定位方法以及何时果断关闭的判断依据全部讲清楚。

## 一、高并发点查毛刺背后的锁争用现场

### 1.1 午间秒杀时的响应时间毛刺

那次故障发生在一次常规的优惠券核销活动前夕。业务模型很简单：核心表 `coupon_record` 有 4,000 万行，热数据 15GB 全都能放进 64GB 的 InnoDB Buffer Pool，按 `user_id + coupon_id` 联合索引做等值点查和状态更新。

按理说这种全内存命中的高并发点查应该是 InnoDB 的舒适区。但压测 QPS 刚突破 28,000，监控就出现非常典型的锯齿状毛刺：每隔七八秒，`Threads_running` 从 25 骤冲到 160，慢查询日志里突然冒出一批执行时间 150ms～300ms 的极简 `SELECT ... WHERE user_id = ?`。

我第一时间登机抓取 `SHOW ENGINE INNODB STATUS` 和 `performance_schema` 等待事件，并没有看到行锁等待或磁盘读。真正把几十个线程串行排队的元凶，是 `btr0sea.cc` 里的自适应哈希索引读写锁，也就是大家常说的 AHI latch 争用。

### 1.2 为何加内存反而更卡顿

很多同学对 AHI 有个直觉误区：既然它是为了把 B+ 树 3～4 层的查找加速成 $O(1)$ 哈希查找，那给机器多加内存、打开 `innodb_adaptive_hash_index`，性能肯定只涨不跌。

其实恰恰相反。Buffer Pool 越大、CPU 核数越多，并发读写同一批热点页时，维护哈希表本身产生的共享/排他锁竞争就会被急剧放大。尤其是遇到混合了二级索引更新、范围扫描、甚至后台 DDL 清理的工作负载，线程一边查哈希、一边因为页修改不断淘汰旧哈希项，最后 CPU 全花在等锁和重建哈希上。

| 工作负载特征 | 对 AHI 友好度 | 典型表现 | 调优优先方向 |
| --- | --- | --- | --- |
| 纯内存、极高频固定等值点查 | 高 | 命中率 > 80%，几乎无锁等待 | 保持开启，按需调分区 |
| 长前缀 `LIKE 'abc%'` 与大范围扫描 | 低 | 哈希几乎不命中，空耗维护开销 | 评估关闭 AHI |
| 高并发写入 + 频繁更新索引列 | 极低 | 频繁失效重建，X-lock 争用剧烈 | 优先关闭 AHI |
| 频繁 `DROP/TRUNCATE` 与大表 DDL | 极低 | 全表扫哈希桶引发全实例抖动 | 必须关闭 AHI |
| 64 核以上大规格多连接混合库 | 中偏低 | 分区少时 S/X 锁排队成毛刺 | 调大分区或直接关闭 |

## 二、自适应哈希索引的构建与淘汰原理

### 2.1 触发阈值与哈希键生成

InnoDB 并不需要人工执行 `CREATE INDEX ... USING HASH`。它会在后台持续观测每个索引页的访问模式，当某个数据页满足两个条件时，自动为其上的记录构建内存哈希表：第一，连续被相同查询模式访问达到一定次数（源码里默认连续命中 100 次，或单页被 17 次以上相同模式查询且满足记录数阈值）。

哈希键并不是整行数据，而是查询所命中的索引最左前缀组合。它直接映射「索引字段前缀 → 数据页内具体记录地址」，跳过了从根节点、中间节点一路二分查找的过程。

```mermaid
flowchart TD
    A["收到等值查询 / 索引查找"] --> B{"AHI 开关是否开启"}
    B -->|否| C["直接走 B+ 树检索"]
    B -->|是| D{"匹配当前索引哈希模式?"}
    D -->|是| E["申请对应 AHI 分区 S-lock"]
    E --> F{"哈希表是否命中"}
    F -->|命中| G["直达页内记录 (O1)"]
    F -->|未命中| H["释放 S-lock，回退 B+ 树"]
    D -->|否| C
    C --> I["统计该页连续访问次数"]
    I --> J{"达到构建阈值?"}
    J -->|是| K["申请 X-lock 写入哈希条目"]
    J -->|否| L["结束本次查询"]
```

从图里能一眼看清代价所在：哈希命中确实快，但**一旦未命中或需要更新、删除、分裂数据页**，线程不仅要承担回退 B+ 树的开销，还可能升级去拿排他锁 `X-lock` 来清理或重建哈希条目。读写线程撞在一起时，吞吐量就会呈断崖式下跌。

### 2.2 哪些查询不会受益于它

在日常评审慢 SQL 时，很多人误以为所有 `WHERE` 条件都能吃上 AHI 红利。实际上以下几类查询几乎无法触发或受益于自适应哈希索引：

- `WHERE` 条件使用非等值范围过滤，例如 `BETWEEN`、`>`、`<` 或模糊匹配 `LIKE '%foo'`，它们无法生成固定的等值哈希前缀。
- 每次请求的查询列组合高度随机（例如动态拼接筛选条件的后台管理列表），导致同一数据页无法累积足够多的「相同查询模式」。
- 热点表本身存在大量 `TEXT` / `VARCHAR` 长前缀或大字段更新，哈希键计算成本高且极易因记录移位触发整页哈希失效。
- 涉及大批量 `DELETE`、`TRUNCATE TABLE` 或 `DROP TABLE` 时，InnoDB 必须遍历清理关联该表的所有 AHI 条目，容易卡住前台业务 SQL。

了解这些边界后，下次在 OLAP 混合查询库或后台报表库看到 `innodb_adaptive_hash_index = ON`，就不要再盲目迷信「默认参数是最优解」了。

## 三、AHI 命中率与收益计算方法

### 3.1 拒绝看累计值的均值陷阱

排查 AHI 是否有效，大家最先打开的是 `SHOW ENGINE INNODB STATUS\G` 里的 `BUFFER POOL AND MEMORY` 和 `INSERT BUFFER AND ADAPTIVE HASH INDEX` 段落。里面会印出类似 `hash searches/s` 和 `non-hash searches/s` 两组数字。

但很多人直接用这两个值做一次快照计算，以为就是当前业务的健康度。其实这里藏着一个隐蔽陷阱：`hash searches/s` 统计的是**上一次打印 status 到这一次之间**的平均速率，如果监控间隔长达几小时或者实例刚跑过凌晨批量任务，峰值和低谷早就互相抹平了。

而且单纯看累计 `status` 指标很容易被历史数据误导。比如白天高峰期业务早就变成写入主导、命中率跌到 10%，但因为凌晨跑了几十万次点查报表，累计值看起来还停留在 65% 左右。要判断真实收益，必须自己做**短周期（如 10～30 秒）差分采样**。

下面先放一段我在线上排查时常用的 SQL，用来确认当前实例的 AHI 开关、分区数，以及查看实时锁等待和系统表里的全局计数器：

```sql
-- 1. 查看 AHI 开关与分区配置
SHOW VARIABLES LIKE 'innodb_adaptive_hash_index%';

-- 2. 查看 Performance Schema 中 AHI 相关 rwlock 等待汇总（需提前开启 wait/synch 采集）
SELECT EVENT_NAME,
       COUNT_STAR AS waits,
       ROUND(SUM_TIMER_WAIT / 1000000000, 2) AS total_ms,
       ROUND(MAX_TIMER_WAIT / 1000000000, 2) AS max_ms
FROM performance_schema.events_waits_summary_global_by_event_name
WHERE EVENT_NAME LIKE '%btr_search%'
   OR EVENT_NAME LIKE '%hash_table%'
ORDER BY SUM_TIMER_WAIT DESC
LIMIT 10;

-- 3. 查看 AHI 内存占用（MB）
SELECT SUBSTRING_INDEX(EVENT_NAME, '/', -1) AS mem_type,
       ROUND(CURRENT_NUMBER_OF_BYTES_USED / 1024 / 1024, 2) AS used_mb
FROM performance_schema.memory_summary_global_by_event_name
WHERE EVENT_NAME LIKE '%adaptive%' OR EVENT_NAME LIKE '%btr_search%';
```

### 3.2 区间命中率计算与脚本

判断 AHI 值不值得开着，我通常同时看两个硬指标：**区间命中率** 和 **锁等待耗时占比**。公式很简单：

`AHI 命中率 = hash_searches / (hash_searches + non_hash_searches)`。

不过要注意，`non_hash_searches` 的计数包含了部分不走哈希的索引扫描，因此就算命中率只有 50%～60%，也不能立刻拍板关闭，还要结合锁等待一起看。反之，如果连续 3 个高峰采样周期里命中率都低于 **25%**，或者单次 `rw-lock` 等待时长频繁超过 10ms，那它大概率已经从加速工具退化成了纯开销。

我平时会用下面这段小脚本在高峰期每隔 5 秒采样一次，连续采 12 次看波动曲线：

```bash
#!/usr/bin/env bash
set -euo pipefail
HOST="${1:-127.0.0.1}"
OUT="/tmp/ahi_sample_$(date +%H%M%S).log"

for i in $(seq 1 12); do
  echo "=== SAMPLE $i $(date '+%F %T') ===" >> "$OUT"
  mysql -h"$HOST" -Nse "SHOW ENGINE INNODB STATUS\G" \
    | grep -E "hash searches/s|RW-shared|RW-excl|RW-sx|btr0sea\.cc|Adaptive hash index" \
    >> "$OUT" || true
  sleep 5
done
echo "Saved to $OUT"
```

拿到日志文件后，直接用几十行 Python 把区间命中率、内存变化和 `btr0sea.cc` 锁等待行数汇总出来，比肉眼翻几百行文本快得多：

```python
import re, sys

text = open(sys.argv[1], encoding="utf-8").read()
pat_search = re.compile(
    r"([\d.]+)\s+hash searches/s,\s+([\d.]+)\s+non-hash searches/s"
)
pat_mem = re.compile(r"Adaptive hash index\s+(\d+)")
pat_lock = re.compile(r"btr0sea\.cc")

samples = text.split("=== SAMPLE ")[1:]
for idx, blk in enumerate(samples, 1):
    m = pat_search.search(blk)
    mem = pat_mem.search(blk)
    locks = len(pat_lock.findall(blk))
    if not m:
        continue
    hs, nhs = float(m.group(1)), float(m.group(2))
    rate = hs / (hs + nhs) * 100 if (hs + nhs) > 0 else 0.0
    mem_mb = int(mem.group(1)) / 1024 / 1024 if mem else 0.0
    print(f"#{idx:02d} hash={hs:8.1f}/s non={nhs:8.1f}/s "
          f"hit={rate:5.1f}% mem={mem_mb:6.1f}MB btr0sea_waits={locks}")
```

## 四、读写锁争用监控与瓶颈定位步骤

### 4.1 识别读写锁热点与堆栈

当你怀疑实例正在被 AHI 锁拖慢时，最直接的证据就在 `SHOW ENGINE INNODB STATUS` 的 `SEMAPHORES` 区域。我把一次真实故障时的脱敏输出和恢复后的正常状态放在一起对比，你一眼就能认出那种熟悉的信号：

```text
# [异常] 高并发核销高峰期（AHI 开启，默认 8 分区）
----------
SEMAPHORES
----------
OS WAIT ARRAY INFO: reservation count 1984321
--Thread 140192837412608 has waited at btr0sea.cc line 1256 for 0.14 seconds
  the semaphore:
S-lock on RW-latch at 0x7f82a10042c0 created in file btr0sea.cc line 154
a writer (thread id 140192801122048) has reserved it in mode exclusive
RW-shared spins 842190, rounds 9104210, OS waits 215044
RW-excl spins 310294, rounds 5041200, OS waits 182910
12410.22 hash searches/s, 48920.50 non-hash searches/s

# [正常] 关闭 AHI 后同等 QPS 压测
RW-shared spins 11204, rounds 41209, OS waits 920
RW-excl spins 4021, rounds 18204, OS waits 410
0.00 hash searches/s, 0.00 non-hash searches/s
```

注意看两个极具辨识度的特征：一是 `btr0sea.cc` 频繁出现在等待线程列表里，且模式是 `S-lock` 等待 `exclusive` 写锁释放；二是 `RW-shared OS waits` 和 `RW-excl OS waits` 飙升得非常夸张，说明 CPU 自旋已经抢不到锁，被迫陷入操作系统内核态挂起调度。

为了把这类问题提前拦截在故障爆发前，我把核心阈值整理成了一张日常巡检表：

| 监控指标 | 健康区间 | 预警阈值 | 严重/动作阈值 |
| --- | --- | --- | --- |
| AHI 区间命中率 | ≥ 70% | 30% ～ 50% | < 25%（评估关闭） |
| `btr0sea.cc` 同时等待线程 | 0 ～ 2 | 3 ～ 10 | > 10（持续 30s） |
| `RW-excl OS waits/s` 增量 | < 50/s | 50 ～ 300/s | > 300/s |
| `hash_table_locks` 平均等待 | < 0.2 ms | 0.2 ～ 2 ms | > 2 ms |
| AHI 占 Buffer Pool 比例 | < 5% | 5% ～ 10% | > 12% |
| 大表 DDL 执行时毛刺时长 | < 100 ms | 100 ～ 500 ms | > 500 ms |

### 4.2 关联业务大事务与 DDL

有时候 `btr0sea.cc` 突然冲高，根源并不是点查流量变了，而是后台跑了一个看似无害的脚本。最常见的是两类操作：一是定期清理历史分区的 `DELETE` / `TRUNCATE`；二是某个索引列发生高并发热点 `UPDATE`（比如抢购库存扣减或订单状态流转）。

可以通过下面这组 SQL 把正在执行的大范围修改、长事务和异常索引元数据拉出来交叉印证，往往能直接抓到诱发哈希大面积失效的 SQL：

```sql
-- 1. 排查当前运行超过 2 秒的活跃线程与语句
SELECT p.ID, p.USER, p.HOST, p.TIME, p.STATE,
       LEFT(p.INFO, 180) AS sql_head
FROM information_schema.PROCESSLIST p
WHERE p.COMMAND <> 'Sleep' AND p.TIME >= 2
ORDER BY p.TIME DESC LIMIT 20;

-- 2. 按平均耗时和扫描行数找高频大范围写/回表热点（需 sys 库）
SELECT query, exec_count, rows_examined_avg, rows_affected_avg,
       avg_latency, first_seen
FROM sys.statement_analysis
WHERE rows_examined_avg > 1000 OR rows_affected_avg > 500
ORDER BY total_latency DESC LIMIT 15;
```

## 五、分区调优与版本差异参数对照

### 5.1 调整分区数的边际收益

在 MySQL 5.7 之前，整个 InnoDB 只有**一把**全局的 `btr_search_latch`，稍微有点并发就堵死。从 5.7 开始引入了 `innodb_adaptive_hash_index_parts` 参数，默认把哈希表切成 **8 个分区**，每个分区各配一把读写锁，按 `index_id` 取模分流。

很多 DBA 发现锁争用后的第一反应是：既然 8 分区不够，那我调到 64 甚至 128 不就行了？这里有个非常容易忽略的坑：**哈希分区是按 `space_id + index_id` 路由的，而不是按数据行主键路由的**。如果你的业务流量 90% 都压在同一张热点订单表的同一个二级索引上，那么就算你把分区调到 512，所有读写线程依然会全部挤在**同一把分区锁**上排队。

而且调大分区数还会把内存切片变碎，在频繁清理大表时增加遍历负担。我的经验是：多表均匀高并发点查可以把分区从 8 调到 16 或 32；但如果是单表热点争用，调分区基本治标不治本，应该直接评估关闭。

### 5.2 主流版本参数与默认值

做跨版本升级或巡检老库时，必须清楚不同 MySQL 大版本对 AHI 的默认值和底层行为差异。我把常见四个版本的要点整理成表：

| MySQL 版本 | 默认开关 | 分区参数默认值 | 可否动态调整 | 关键行为变化 |
| --- | --- | --- | --- | --- |
| MySQL 5.6 | `ON` | 无（全局单锁） | 仅开关动态 | 单把 `btr_search_latch`，高并发极易瓶颈 |
| MySQL 5.7 | `ON` | `8`（最大 512） | 仅开关动态，分区需重启 | 引入分区锁，缓解多表并发争用 |
| MySQL 8.0 | `ON` | `8`（最大 512） | 仅开关动态，分区需重启 | 优化 `TRUNCATE/DROP` 清理路径，仍存在单索引热点 |
| MySQL 8.4 LTS | `ON` | `8`（最大 512） | 仅开关动态，分区需重启 | 社区与云厂商对高写核库愈发推荐默认评估关闭 |

顺带提醒：修改 `innodb_adaptive_hash_index_parts` 必须**重启实例**才会生效；而切换 `innodb_adaptive_hash_index = OFF/ON` 支持在线动态修改，但在高并发高峰期动态关闭时，InnoDB 依然需要逐桶释放已有哈希内存，可能触发一次持续几百毫秒到数秒的短暂停顿，一定要挑低峰期操作。

## 六、何时必须果断关闭 AHI 开关

### 6.1 果断关闭的五类典型信号

很多人不敢关 AHI，总觉得「关了会不会性能腰斩」。实际上经过大量云数据库与自建集群的实测，现代 SSD + 充足 Buffer Pool + 良好 B+ 树索引下，**关闭 AHI 对纯点查的平均延迟影响通常只有 0.1～0.3ms，但能彻底消掉 P99 上百毫秒的锁争用毛刺**。

只要业务满足以下五类信号中的任意两项，我建议直接将其列入关闭清单：

1. **区间命中率长期低于 25%**：哈希查不到的次数是查到的 3 倍以上，留着纯属浪费 CPU 和内存。
2. **明确观测到 `btr0sea.cc` 排队**：高峰期持续出现超过 10 个线程等在同一把 `RW-latch` 上。
3. **写多读少或单表热点更新**：比如库存扣减、计数表、消息状态流转表，每秒数千次 `UPDATE` 同一批二级索引页。
4. **存在定期大表清理任务**：每天凌晨 `DROP/TRUNCATE` 大分区表导致线上业务抖动超时。
5. **宽表、长字符串及模糊查询主导**：大部分 SQL 走范围扫描或返回大量列，本来就不具备等值哈希复用价值。

下面是一个分场景的 `my.cnf` 配置模板，方便在新集群初始化时直接参考，而不是全量抄同一套默认参数：

```ini
# 场景 A：高并发纯内存点查集群（多表均衡，极少 DDL）
[mysqld]
innodb_adaptive_hash_index = ON
innodb_adaptive_hash_index_parts = 32
innodb_buffer_pool_size = 48G
innodb_buffer_pool_instances = 16

# 场景 B：混合读写 / 单表热点更新 / 频繁 DDL / SaaS 多租户大库（推荐默认）
[mysqld]
innodb_adaptive_hash_index = OFF
# 关闭后省下的 Buffer Pool 内存自然归还给数据页与索引页缓存
innodb_buffer_pool_size = 48G
innodb_buffer_pool_instances = 16
```

### 6.2 替代优化路径与索引设计

关闭 AHI 之后，如果你确实在意那零点几毫秒的点查收益，正确的补偿手段不是再把它开回来，而是从业务访问路径和索引结构入手：

- **优化联合索引实现覆盖索引**：让高频点查直接在二级索引叶子节点拿到所需列，减少一次聚簇索引回表开销，这比依赖 AHI 稳定得多。
- **热点读前置到 Redis 或本地缓存**：对于 QPS 超过 5,000 的单行配置/优惠券模板查询，用本地短 TTL 缓存（如 3～5 秒）直接拦截 95% 流量。
- **拆分热点单行与高频状态字段**：把更新极快的计数/状态列拆到独立窄表或用 Redis 原子计数异步落库，保护主表热页不被频繁打碎。

为了持续守住底线，我也给运维监控补了一组 Prometheus + `mysqld_exporter` 告警规则，重点盯紧 `innodb_metrics` 暴露的哈希查找与锁等待增量：

```yaml
groups:
  - name: mysql-ahi-alerts
    rules:
      - alert: MySQLAHIContentionHigh
        expr: rate(mysql_global_status_innodb_os_log_written[1m]) >= 0
          and increase(mysql_info_schema_innodb_metrics_adaptive_hash_searches_total[2m])
              / (increase(mysql_info_schema_innodb_metrics_adaptive_hash_searches_total[2m])
                 + increase(mysql_info_schema_innodb_metrics_adaptive_hash_searches_btree_total[2m]) + 1) < 0.25
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "实例 {{ $labels.instance }} AHI 区间命中率持续低于 25%"
          description: "若业务存在明显写多读少或 btr0sea.cc 锁等待，建议低峰评估关闭 AHI。"
```

## 七、业务压测对比与灰切操作流程

### 7.1 四组压测指标横向对比

回到开头那台 64 核、64GB Buffer Pool 的优惠券核销从库，我们在等价压测环境（40,000 并发连接池、70% 点查 + 30% 状态更新、热数据全内存）下，完整对比了四种配置组合的真实表现：

| 配置方案 | 稳态 QPS | P95 延迟 | P99 延迟 | 最大毛刺 | CPU 利用率 |
| --- | --- | --- | --- | --- | --- |
| 默认 `ON` + 8 分区 | 28,400 | 14.2 ms | 178.0 ms | 312 ms | 58%（锁等待卡住） |
| `ON` + 调大 64 分区 | 29,100 | 13.6 ms | 164.0 ms | 285 ms | 61%（单表热点依旧） |
| `OFF`（纯 B+ 树检索） | 39,800 | 4.8 ms | 11.2 ms | 28 ms | 79%（平滑吃满） |
| `OFF` + 覆盖索引优化 | 44,600 | 3.6 ms | 8.4 ms | 19 ms | 76%（回表归零） |

这组数字非常直观地打脸了「开着一定更快」的经验主义。在单表高并发读写混合模型下，关闭 AHI 后稳态 QPS 反而从 28,400 跃升到了 39,800（提升 **40%**），P99 从 178ms 骤降到 **11.2ms**，毛刺几乎完全消失。再配合补齐一个联合覆盖索引，吞吐量进一步突破 44,600。

### 7.2 低峰灰度切换与回滚步骤

虽然 `innodb_adaptive_hash_index` 是动态参数，但我绝对禁止直接在主库业务高峰期敲 `SET GLOBAL`。最稳妥的灰度操作步骤是：先在一台**非核心只读从库**低峰切换观察 24 小时 → 对比同机房其他从库的 QPS/P99/CPU → 再逐台推到所有从库 → 最后在业务低谷窗口切主库并同步落盘 `my.cnf`。

```sql
-- 第一步：低峰期先查看当前 AHI 占用与活跃线程
SHOW GLOBAL STATUS LIKE 'Threads_running';
SHOW GLOBAL VARIABLES LIKE 'innodb_adaptive_hash_index%';

-- 第二步：动态关闭 AHI（此时会触发旧哈希结构回收，低峰执行）
SET GLOBAL innodb_adaptive_hash_index = OFF;

-- 第三步：等待 60 秒观察是否无异常堆积，确认生效后写入 my.cnf 持久化
SHOW GLOBAL VARIABLES LIKE 'innodb_adaptive_hash_index';
SHOW GLOBAL STATUS LIKE 'Threads_running';

-- 回滚命令（仅当确认关闭后点查 P95 明显恶化且无锁争用时使用）
-- SET GLOBAL innodb_adaptive_hash_index = ON;
```

记住，**动态执行 `SET GLOBAL` 不会自动改写配置文件**。很多故障复盘里出现过「半年后机器重启，AHI 悄悄变回 ON 又引发老毛刺」的尴尬事件，切完一定要同步更新配置中心和 `my.cnf`，并做好配置漂移巡检。

## 八、六个高频坑与上线前检查清单

### 8.1 六个高频误判与踩坑复盘

这六个坑是我在调优 MySQL AHI 时最常看到团队踩中的误区，逐条核对能省下大量排错时间：

| 序号 | 高频坑 | 典型误判表现 | 正确做法与根因 |
| --- | --- | --- | --- |
| 1 | 盲信默认配置 | 认为官方默认 `ON` 适合所有高配大库 | 大核混合读写库务必实测对比开关差异 |
| 2 | 只看累计命中率 | 拿刚重启后的平均比例拍板保留 | 用 5～10 秒差分采样看高峰区间真实命中率 |
| 3 | 单表猛调分区数 | 把 `parts` 调到 256 后单表争用没缓解 | 分区按 `index_id` 哈希，单索引热点需直接关 |
| 4 | 高峰期动态关闭 | 业务高峰敲 `OFF` 引发数秒级抖动 | 销毁哈希表需占锁，必须挑低峰先切从库 |
| 5 | 忘记改写配置 | 重启或主从切换后参数回弹变回 `ON` | 动态修改后立刻同步更新 `my.cnf` 与模板 |
| 6 | 忽略 DDL 连带影响 | 只查业务 SQL 却漏看夜间 `TRUNCATE` 抖动 | 对频繁分表清理的实例默认强制关闭 AHI |

### 8.2 变更评审与上线前检查

每次准备在生产集群调整 AHI 参数或上线新实例模板时，按这张检查表过一遍再执行变更单：

| 分类 | 检查项 | 达标标准 |
| --- | --- | --- |
| 基准采样 | 高峰期 12 组差分采样 | 已记录 `hash/non-hash` 比例与 `btr0sea.cc` 等待 |
| 负载画像 | 读写比与热点表分布 | 明确是否为单表高并发更新或频繁 `TRUNCATE` |
| 从库灰度 | 非核心只读从库观察 | 切换后稳定运行 ≥ 24 小时，P99 无劣化 |
| 变更窗口 | 切换时间段选择 | 选在低峰窗口，且无大表 DDL 或全量备份并行 |
| 内存规划 | Buffer Pool 容量核对 | 关闭后回收的内存可自然回流数据页缓存 |
| 监控覆盖 | 锁等待与延迟告警 | `btr0sea.cc` 等待、P99、`Threads_running` 已入监控 |
| 持久化 | 配置中心与 `my.cnf` | 已同步固化，防止重启或 HA 切换后参数回弹 |
| 回滚预案 | 一键回退验证 | 明确恶化判定阈值（如 P95 涨 > 30%）及恢复命令 |

说到底，自适应哈希索引并不是「过时废柴」，也不是「万能加速器」。它更像一把锋利的手术刀：只有纯内存、固定模式、多表均衡的点查集群才配得上它；对于绝大多数 64 核起步、混合读写、高频迭代的业务主库，学会在正确的时机果断关掉它，往往才是性价比最高的稳定之道。
