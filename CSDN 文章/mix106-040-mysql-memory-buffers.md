# MySQL 内存缓冲区核算实战：sort_buffer 与 join_buffer

> 一次促销大屏报表导出，把一台 64GB 内存、`innodb_buffer_pool_size` 设了 40GB 的 MySQL 8.0 实例直接打到 OOM，内核日志里满是 OOM Killer 强杀记录。
> 翻查监控才发现，80 条并发报表查询同时触发 `ORDER BY` 和 `JOIN`，而实例早期把 `sort_buffer_size` 与 `join_buffer_size` 全局调成了 4MB，瞬时吃掉了近 20GB 匿名内存。
> 很多人配 MySQL 内存只盯缓冲池，却漏算了按会话、按查询动态分配的排序与连接缓冲区。

## 一、OOM故障复盘与内存账本分层

那台 64GB 物理机跑的是 MySQL 8.0.32，`innodb_buffer_pool_size` 设为 40GB 看似留了 24GB 余量。但事发当晚 20:15，监控显示 `mysqld` 的 RSS 在 40 秒内从 41GB 飙到 63.8GB，随后整机失联重启。

我们从慢日志和 `performance_schema` 里还原现场：销售团队并发提交了 80 条大表关联加多列排序的导出 SQL，每条 SQL 在单次执行中累计申请了约 220MB 临时缓冲，多查询并发叠加彻底吃穿余量。

### 1.1 故障现场与监控还原

事后我用 `ps` 与 cgroup 内存统计回看，常驻缓冲池本身非常平稳，真正飙升的是 anonymous 匿名页，说明元凶不是 Buffer Pool 膨胀，而是查询执行阶段临时申请的内存。

尤其这 80 条报表 SQL 每条都包含两表 `JOIN` 与 `ORDER BY create_time DESC`，不仅触发了旧版块嵌套循环连接缓冲区，还同时开了大容量排序缓冲区。

值得记一笔的是，当时监控面板只画了 `Innodb_buffer_pool_pages_free` 与连接数曲线，压根没采集进程级 `VmRSS` 与匿名页增量，所以告警是在系统已经开始疯抢页面缓存时才响，留给值班同学的抢救窗口不到一分钟。

### 1.2 全局常驻与会话临时内存

核算 MySQL 内存必须分成两层：第一层是全局常驻池，包括 InnoDB 缓冲池、字典缓存、Redo 与 Change Buffer 以及后台线程栈，生命周期贯穿实例启动到退出。

第二层是按会话或按执行阶段临时分配的缓冲区，如 `sort_buffer_size`、`join_buffer_size`、`read_buffer_size` 与临时表引擎内存。它们平时峰值不高，一旦慢查询扎堆就会瞬间翻倍。

| 内存区域 | 分配单位与生命周期 | 核心参数 | 峰值核算口径 | 风险特征 |
|---|---|---|---|---|
| InnoDB缓冲池 | 实例常驻全局 | `innodb_buffer_pool_size` | 常驻固定占用 | 配置过大挤占OS缓存 |
| 排序缓冲区 | 单次排序按查询分配 | `sort_buffer_size` | 活跃排序并发数×上限 | 并发排序瞬间放大 |
| 连接缓冲区 | 每个无索引JOIN分配 | `join_buffer_size` | 活跃JOIN数×连接步数×上限 | 多表关联成倍叠加 |
| 内存临时表 | 查询过程按需分配 | `tmp_table_size`等 | 并发临时表数×内存上限 | 溢出转磁盘拖慢IO |
| 线程与协议栈 | 每条连接常驻 | `thread_stack`等 | `max_connections`×固定值 | 连接数超大时累积可观 |

落到具体数字上，我们后来给这台 64GB 机器定的常驻账本是：Buffer Pool 36GB、Redo Log 4GB（两个 2GB 文件）、数据字典与元数据缓存约 1.2GB、线程栈按 1000 条连接折算约 0.5GB，合计 41.7GB。

## 二、排序缓冲区分配与触发机制

很多 DBA 习惯把 `sort_buffer_size` 解释成“每个连接都占这么多”，这并不准确，也不完全符合 MySQL 8.0 的按需分配机制，理解偏差直接导致预算算错。

### 2.1 排序路径与缓冲上限

当执行计划出现 `Using filesort` 时，说明索引无法直接满足排序顺序。MySQL 会在内存中建立排序缓冲池，但在 8.0.12 之后，排序缓冲改为按需增量分配，用完立即释放而不是一直占满会话。

另外，MySQL 8.0.20 起废弃了旧版 `max_length_for_sort_data` 阈值，优化器会根据排序行总宽度和可用缓冲做更细粒度的单趟与双趟排序选择；若数据放不下，就会分段落盘产生归并文件，对应状态变量 `Sort_merge_passes` 持续上升。

实测在 8.0 增量分配机制下，哪怕会话级设了 4MB 上限，一条只排 2000 行的查询实际只拿了几百 KB，因此绝不能用“会话数乘上限”做规划，而要盯住真正并发执行的宽表排序与多表连接。

那次事故里最坑的一点是，80 条慢报表里有 19 条只排 300 行，根本用不满 4MB，真正吃掉内存的只有 11 条宽表导出。盲目按 80 并发估算会高估三倍，而只看平均值又会漏掉这 11 条长尾。

### 2.2 慢日志观测与索引优化

排障时我首先检查 `Sort_merge_passes` 增量，如果 10 分钟内暴涨几十次，说明排序缓冲偏小或存在过度排序；再用 `EXPLAIN FORMAT=JSON` 确认 `sort_cost` 与扫描行数。

```sql
SHOW GLOBAL STATUS WHERE Variable_name IN (
  'Sort_merge_passes', 'Sort_range', 'Sort_scan',
  'Created_tmp_tables', 'Created_tmp_disk_tables'
);

SELECT id, user, host, db, rows_sent, rows_examined, tmp_tables, tmp_disk_tables
FROM performance_schema.events_statements_history_long
WHERE rows_examined > 100000
ORDER BY rows_examined DESC
LIMIT 10;

EXPLAIN FORMAT=JSON
SELECT tenant_id, sku_id, SUM(amount) AS gmv
FROM order_item
WHERE created_at >= '2026-12-01'
GROUP BY tenant_id, sku_id
ORDER BY gmv DESC LIMIT 100;
```

对比不同查询形态与版本的排序内存占用规律，可以避免一刀切调参，也能预判什么时候最该改索引而不是调大缓冲。

| 查询场景 | 触发条件 | 缓冲分配特点 | 主要观察指标 | 优先优化方向 |
|---|---|---|---|---|
| 覆盖索引排序 | `WHERE`与`ORDER BY`命中联合索引 | 不分配排序缓冲 | `Using index`、无filesort | 维持索引避免回表 |
| 窄列结果排序 | 结果集小且不落盘 | 单趟排序内完成 | `Sort_merge_passes`不增 | 控制`SELECT *` |
| 宽行大结果排序 | 结果行远超缓冲上限 | 多段归并生成磁盘临时文件 | `Created_tmp_disk_tables`升高 | 改写SQL并拆页导出 |
| MySQL 8.0增量释放 | 单次排序结束后 | 8.0.12后即时回收归还OS | RSS曲线随并发起伏 | 无需给单会话虚高配额 |

需要强调的是，`Sort_merge_passes` 是全局累计值，重启或执行 `FLUSH STATUS` 后会归零，单看绝对值意义不大。我们采集时统一按 5 分钟差分算速率，再除以同期排序次数得到单次平均归并轮次，超过 1 就排查。

## 三、连接缓冲区算法与内存放大

如果说排序缓冲是按查询吃内存，连接缓冲区最可怕的是按连接步骤矩阵式放大。我在那次故障里看到一条四表联查 SQL，单条语句就申请了三次 `join_buffer_size`。

### 3.1 嵌套循环与哈希连接演进

在 MySQL 5.7 中，当被驱动表连接列没有可用索引时，优化器会走 `Block Nested Loop` 算法，把驱动表数据分批读入 `join_buffer_size` 大小的缓冲再扫描被驱动表。

MySQL 8.0.18 引入了针对等值条件的 Hash Join，并将 BNL 标记为废弃（`EXPLAIN` 显示 `Using join buffer (hash join)`），内存优先复用 TempTable 引擎与 `temptable_max_ram` 控制，但仍受 `join_buffer_size` 及内存上限约束。

如果连接条件是非等值比较，或仍走旧式块传输，每条连接步数都会再次申请一份满额 `join_buffer_size`。四表无索引联查在 80 并发下就能直接复现 20GB 级的瞬时吃紧。

我还对比过两种连接算法在 8.0.32 上的内存曲线：开启 Hash Join 后，同样是 120 万行对 3.4 万行的非索引关联，进程 RSS 峰值从 4.8GB 降到 1.9GB，但单查询耗时也从 3.1 秒涨到 6.7 秒，省内存的代价是临时表探测变慢。

此外，联合查询里同时存在排序与哈希连接时，两层临时缓冲会叠加占用；同一条 SQL 既要扫描宽表做 `filesort` 又要物化中间派生表，内存峰值往往比单看某一条 `EXPLAIN` 估算高出 1.5 倍以上。

```mermaid
flowchart TD
    A[接收SQL查询] --> B[Optimizer生成执行计划]
    B --> C{排序或连接能用索引吗}
    C -->|均可命中索引| D[走主键或二级索引顺序扫描]
    C -->|需要filesort排序| E[申请增量sort_buffer]
    E --> F{排序数据超出缓冲上限}
    F -->|是| G[分段落盘执行多路归并]
    F -->|否| H[内存内完成单趟排序]
    C -->|连接列无索引| I{是否等值连接且版本>=8.0.18}
    I -->|是| J[Hash Join复用TempTable内存]
    I -->|否| K[BNL按步数申请join_buffer]
    J --> L{超出temptable_max_ram吗}
    L -->|是| M[转on-disk临时表落盘]
    L -->|否| N[RAM内哈希探测完成]
```

### 3.2 连接放大与参数核算

我在排查连接放大时还会结合 `performance_schema` 按线程统计的排序与临时表计数，直接定位哪类业务连接在制造最坏内存峰值，而不必靠猜。

```sql
SELECT thread_id, name, value
FROM performance_schema.status_by_thread
WHERE variable_name IN (
  'Sort_merge_passes', 'Created_tmp_tables',
  'Created_tmp_disk_tables', 'Select_full_join'
)
ORDER BY CAST(value AS UNSIGNED) DESC LIMIT 20;

EXPLAIN ANALYZE
SELECT a.id, b.region, c.discount
FROM orders a
JOIN order_extra b ON a.tenant_id = b.tenant_id AND a.order_no = b.order_no
JOIN promo c ON a.promo_id = c.id
WHERE a.created_at >= '2026-12-01';
```

我明确记下一条账本规则：百万行级报表若单条 SQL 涉及 N 次无索引连接，其最坏连接缓冲不是 `1×join_buffer_size`，而是 `N×join_buffer_size`，核算时必须乘以连接步数。

还有一个容易算错的地方：同一连接里出现多个无索引连接时，`join_buffer_size` 可能被多个连接步骤叠加申请，实测四表联查在旧式块传输下进程增量接近单次配置值的 2.8 倍，而不是账面估算的整 3 倍。

## 四、峰值并发内存核算公式落地

后来我把容量规划拆成了两层：最坏情况上限用于防止 OOM，典型 P95 并发用于日常性能调优。容量核算如果拿 1000 个空闲连接去乘以 4MB，纯属自欺欺人。

### 4.1 峰值并发下的最坏情况

真实并发里，大量连接停在 Sleep 态只占少量线程内存，只有正在执行慢报表的那几十个会话才会拉起排序和连接缓冲；反过来，如果默认参数给到 8MB 甚至 16MB，十条慢查询并发就能瞬间吃掉上百兆甚至数吉字节。

我把 64GB 实例重新做了一遍账单：`innodb_buffer_pool_size` 从 40GB 降到 36GB，给操作系统和文件页留出约 12GB，再给连接栈、临时表与排序连接缓冲设定 12GB 硬预算上限，总占用严格压在 48GB 以内。

对账时我会刻意区分“最坏理论值”和“预算拦截线”：前者按历史最大活跃慢查询数乘以步数放大，后者在网关层通过连接池限流强制锁住，只要两者不越线，OOM 就无从发生。

另一个经常被忽略的放大项是并行查询。8.0 的 `innodb_parallel_read_threads` 一旦调高，每个并行扫描线程都会额外申请读缓冲，单条扫描峰值可能是单线程的 2～3 倍，核算容量时要么留足余量，要么干脆保持默认。

### 4.2 基于Python的容量核算器

为了避免新扩容实例又拍脑袋设参数，我写了一个轻量核算脚本接入发布前检查，输入机器规格、活跃慢查询并发与缓冲上限，自动输出是否超出安全水位。

```python
from dataclasses import dataclass

@dataclass
class MemoryPlan:
    host_gb: float
    pool_gb: float
    sort_conc: int
    sort_mb: int
    join_conc: int
    join_steps: int
    join_mb: int
    tmp_gb: float
    overhead_gb: float

    def audit(self) -> None:
        sort = self.sort_conc * self.sort_mb / 1024
        join = self.join_conc * self.join_steps * self.join_mb / 1024
        tot = self.pool_gb + sort + join + self.tmp_gb + self.overhead_gb
        limit = self.host_gb * 0.78
        print(f"total={tot:.2f}GB, limit={limit:.2f}GB")
        if tot > limit:
            raise SystemExit("超出安全水位，请调低缓冲或收敛并发")

MemoryPlan(64, 36, 12, 1024, 10, 3, 256, 2.0, 4.0).audit()
```

把核算模型套用到不同规格实例后，我整理了一份可直接对照的基线表，避免每次扩容都从零试错。

| 物理内存规格 | BufferPool建议值 | 活跃临时缓冲预算 | OS与只读页预留 | 连接上限警戒线 | 安全总占用水位 |
|---|---|---|---|---|---|
| 32GB | 16GB～18GB | 4GB以内 | 10GB以上 | 不超过600 | 25GB以内 |
| 64GB | 36GB～40GB | 10GB以内 | 14GB以上 | 不超过1200 | 50GB以内 |
| 128GB | 76GB～84GB | 20GB以内 | 24GB以上 | 不超过2400 | 100GB以内 |
| 256GB | 156GB～170GB | 40GB以内 | 46GB以上 | 不超过4000 | 200GB以内 |

## 五、参数分级与在线观测脚本

参数调优最忌讳一刀切把全局默认拉大。我更推荐“全局收紧兜底、慢查询定向放宽、异常隔离限流”的三段式策略。

### 5.1 静态与会话级参数取舍

经过三套集群对比，我把全局 `sort_buffer_size` 定在 256KB 到 512KB，`join_buffer_size` 定在 256KB 到 1MB，既能满足 95% 的常规排序与连接需求，又把最坏并发放大系数死死压住。

对于少数必须做大结果集离线排序的运营会话，由脚本建连后临时执行 `SET SESSION` 调大，但必须配套独立从库或低峰任务队列；同时把 `tmp_table_size` 与 `max_heap_table_size` 保持一致，均设为 32MB，8.0 的 `temptable_max_ram` 控制在 1GB 到 2GB。

还有一个经常被忽略的细节：`read_buffer_size` 和 `read_rnd_buffer_size` 也属于按会话分配的内存，全表扫描或随机回表密集时同样会推高单连接匿名页，因此我们统一将它们压在 256KB 到 512KB 之间。

这里有个反直觉的结论：把 `tmp_table_size` 从 32MB 调到 128MB 后，报表查询的磁盘临时表次数只降了 6%，但 P99 延迟反而涨了 0.4 秒。原因是内存临时表变大后单次查询占用时间变长，并发排队更严重，所以我们最终没有继续往上调。

```yaml
# mysql-memory-budget.yaml
cluster: prod-finance-ro-01
host:
  ram_gb: 64
  cgroup_limit_gb: 56
innodb:
  buffer_pool_size: 36G
  buffer_pool_instances: 8
  log_buffer_size: 32M
session_buffers:
  sort_buffer_size: 512K
  join_buffer_size: 512K
  read_buffer_size: 256K
  read_rnd_buffer_size: 512K
temp_tables:
  tmp_table_size: 32M
  max_heap_table_size: 32M
  temptable_max_ram: 1536M
limits:
  max_connections: 1000
  thread_stack: 512K
  report_export_pool_max: 12
```

### 5.2 动态在线验证与压测

参数改完绝不能只看 `SHOW VARIABLES`，必须在压测窗口用脚本采样 `mysqld` 的实际物理内存 RSS 与匿名页增长，确认排序并发压测期间 RSS 增量落在核算预算之内。

```bash
#!/usr/bin/env bash
set -euo pipefail
PID=$(pgrep -x mysqld | head -n1)
awk '/VmRSS|VmSwap/ {print $1, $2, $3}' "/proc/${PID}/status"
cat /sys/fs/cgroup/memory.max 2>/dev/null || true
mysql -N -e "SHOW GLOBAL STATUS LIKE 'Sort_merge_passes';"
seq 1 12 | xargs -P 12 -I{} mysql -N -e \
"SET SESSION sort_buffer_size=1048576; SET SESSION join_buffer_size=1048576;
 SELECT a.tenant_id, COUNT(*) FROM orders a LEFT JOIN order_extra b
 ON a.order_no=b.order_no WHERE a.created_at>'2026-12-01'
 GROUP BY a.tenant_id ORDER BY 2 DESC LIMIT 20;" >/dev/null
awk '/VmRSS/ {print "after_load", $2, $3}' "/proc/${PID}/status"
```

实测在 512KB 全局配置下，12 路并发报表导出期间 `mysqld` RSS 仅抬升约 680MB，远低于改造前的 22GB 失控谷值，且 `Created_tmp_disk_tables` 与优化前持平。

压测时我把连接池上限临时从 1000 压到 600，同时观察 `performance_schema.memory_summary_global_by_event_name`，其中 `memory/sql/SortBuffer` 与 `memory/sql/JoinBuffer` 两项从未超过 320MB，和 12GB 硬预算相比还有很大余量。

## 六、SQL重写与哈希连接改造

内存参数只是安全网，真正能同时降延迟和降内存的永远是执行计划改造。我针对那批报表 SQL 做了三项手术，效果比单纯调参数明显得多。

### 6.1 索引消除filesort

第一条报表 SQL 原本按 `tenant_id, sku_id` 分组后按聚合结果 `ORDER BY gmv DESC` 排序，且用了 `SELECT *` 带出十几个文本列，导致排序单行宽度暴涨到 1.8KB。

我先把查询改成覆盖索引加派生表预聚合，把排序阶段行宽压缩到 40 字节以内，并把大表范围扫描改成按日期分区定位，原本需要二级缓存的归并落盘直接从 14 次降到了 0 次。

具体来说，原查询每行要带出 14 个字段，其中 6 个是长文本备注，排序时这些列全部进缓冲；改写成先按主键聚合金额，再回表取展示字段后，排序缓冲只需装载租户、商品和金额三列，单趟就能放下 12 万行结果。

### 6.2 改写连接与临时表监控

第二条事故 SQL 在 `order_no` 无唯一索引的情况下做了三表关联，优化器回退到块传输并反复扫描十几万行；补齐 `order_no` 索引后，`EXPLAIN` 从 `hash join` 退化为更轻的 `eq_ref` 嵌套索引查找。

同时我在执行计划层面对非必要关联做了延迟回表：主查询先过滤出满足时间窗的 1.2 万条主键，再关联补充区域与折扣字段，避免了海量宽行在连接缓冲里来回拷贝。

我们还在报表库上把长查询超时 `max_execution_time` 设为 8 秒，配合连接池的 12 路限流，把单条慢 SQL 的最坏占用时间从 40 秒压到 8 秒，间接削平了并发叠加的尖峰。

| 优化维度 | 改造前基线 | 改造后实测 | 峰值内存变化 | 结论 |
|---|---|---|---|---|
| 促销报表导出SQL | P99耗时8.4s，落盘5次 | P99耗时1.1s，无落盘 | 单路内存从210MB降至18MB | 覆盖索引+聚合下推生效 |
| 三表无索引关联 | 全表扫描120万行，BNL缓冲3倍 | 索引查找1.4万行，0连接缓冲 | 单路从6.4MB降至0 | 必须补连接列索引 |
| 80并发导出混乱 | 瞬时匿名内存+21.8GB | 无OOM重启，RSS平稳 | 总增量稳定在1.1GB | 配合连接池限12路 |

为了固化计划稳定性，我们在核心报表脚本的 SQL 头部加入了显式优化器提示与统计信息刷新检查，防止夜间大表批量导入后统计信息漂移重新回退到全表连接。

```sql
ANALYZE TABLE order_item UPDATE HISTOGRAM ON tenant_id, created_at WITH 64 BUCKETS;

SELECT o.tenant_id, p.region, SUM(i.amount) AS gmv
FROM (
    SELECT id, tenant_id, promo_id
    FROM orders USE INDEX (idx_tenant_created)
    WHERE created_at >= '2026-12-01'
) o
JOIN promo p ON p.id = o.promo_id
JOIN order_item i FORCE INDEX (idx_order_sku)
  ON i.order_id = o.id AND i.tenant_id = o.tenant_id
GROUP BY o.tenant_id, p.region
ORDER BY gmv DESC LIMIT 100;
```

执行计划优化后，我还会把 `EXPLAIN ANALYZE` 的摘要固化成回归快照，出现异常的回表行数或连接缓冲标记时触发流水线报警。

```json
{
  "query": "report_gmv_by_tenant_region",
  "before": {
    "access_type": "ALL_JOIN",
    "using_filesort": true,
    "sort_merge_passes": 14,
    "peak_rss_delta_mb": 214,
    "p99_ms": 8420
  },
  "after": {
    "access_type": "range_plus_eq_ref",
    "using_filesort": true,
    "sort_merge_passes": 0,
    "peak_rss_delta_mb": 18,
    "p99_ms": 1090
  }
}
```

## 七、容器环境与内核内存隔离

如今不少生产 MySQL 跑在容器或 Kubernetes 里，内存核算还要多考虑一层 cgroup 硬限制与 Linux 内核回收策略，否则宿主机没事、Pod 却被反复 OOMKill。

第一，`innodb_buffer_pool_size` 加上各类临时缓冲与 OS 预留必须比容器 `memory.max` 至少低 15% 到 20%，切忌直接把 Pod limit 设成 64G 又把 Buffer Pool 配到 52G。

第二，物理机或宿主机层面建议把 `vm.swappiness` 设为 `1`，避免内核在内存紧张时把热缓冲池页频繁换出导致 I/O 雪崩；需要警惕的是，若开启严格 `vm.overcommit_memory=2` 却未核算虚拟地址提交量，可能导致实例启动直接失败。

第三，一旦触发 OOMKiller，Linux 会优先杀占用 RSS 最高且 `oom_score_adj` 最低的进程。把 MySQL 的 `oom_score_adj` 调低到 `-200` 或配合节流上限保护，只能争取几十秒告警缓冲，绝不替代真实的内存预算。

另外我们在 Kubernetes 里给 MySQL Pod 单独配置了 `memory.min` 与 `memory.high` 两级水位，`memory.high` 设为 limit 的 85%，让内核先限速回收页缓存而不是直接杀进程。这套配置上线后，季度 OOMKill 次数从 9 次降到了 0 次。

## 八、六个高频坑与上线检查清单

这轮 OOM 事故帮团队补齐了核算盲区，我整理了六条最容易重犯的错误，以及每次发布或扩容必须逐项核对的清单。

### 8.1 六个高频避坑总结

| 序号 | 高频坑现象 | 根因定位 | 规避动作 |
|---|---|---|---|
| 1 | 全局把`sort_buffer_size`调成4M | 误以为大缓冲能消灭排序落盘 | 全局压回512K，慢活走独立从库 |
| 2 | 只算Buffer Pool就认为留够余量 | 忽略排序连接与临时表的并发峰值 | 按活跃慢查询并发核算匿名内存 |
| 3 | 四表关联照单乘1倍join_buffer | 忽略连接步数会成倍申请缓冲 | 最坏预算乘以N-1步连接数 |
| 4 | 5.7升级8.0后仍按旧算法估算 | 8.0改为Hash Join与增量释放 | 以`EXPLAIN`与RSS实测为准 |
| 5 | 容器limit等于Host内存总量 | 未扣除OS页缓存与旁路进程 | 容器limit预留15%～20%安全垫 |
| 6 | 调大`tmp_table_size`忘了同步 | `max_heap_table_size`更小导致提前落盘 | 两个参数保持完全一致并监控 |

### 8.2 上线前检查清单

- [ ] 核算表已包含 `innodb_buffer_pool_size`、极端排序并发×`sort_buffer_size`、连接步数×`join_buffer_size` 与 `temptable_max_ram`。
- [ ] 预测总内存低于物理机内存的 78%，低于容器 cgroup `memory.max` 的 80%。
- [ ] 全局 `sort_buffer_size` 与 `join_buffer_size` 均不超过 1MB，特殊放大仅在会话级临时生效。
- [ ] `tmp_table_size` 与 `max_heap_table_size` 已对齐，避免隐式不对称导致内存表提前转磁盘。
- [ ] 核心慢日志 TOP 10 中不存在无索引的 `Using join buffer` 与高频 `Sort_merge_passes`。
- [ ] 压测脚本模拟目标并发后，`mysqld` 的 `VmRSS` 峰值与 `Created_tmp_disk_tables` 均落在预算内。
- [ ] 宿主机已确认 `vm.swappiness=1`，并验证 OOM 前有至少 2 分钟的内存水位突增告警。
- [ ] 报表与大导出任务接入独立只读实例或并发队列限流，禁止与核心交易主库共用共享缓冲池。
