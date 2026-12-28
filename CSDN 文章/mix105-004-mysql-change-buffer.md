# MySQL Change Buffer 深度实战：写密集场景加速与 SSD 取舍

> 两年前我们把一套老的订单流水库从机械盘迁到 NVMe SSD，本以为写入 TPS 能直接翻三倍，结果压测下来尾延迟反而更抖，关机升级时更是卡在 InnoDB 刷盘整整 18 分钟。
> 排查到底层参数才发现，`innodb_change_buffering` 依然开着默认全量模式，旧时代用来救机械盘的优化，在高速固态盘上反而成了后台合并的拖累。
> 这篇文章从原理、生效条件、参数监控到 HDD 与 SSD 的真实压测取舍，讲清楚 Change Buffer 到底什么时候该开、什么时候该关。

## 一、随机写慢在哪里与核心原理

要理解 Change Buffer 的价值，得先看清 InnoDB 写一条带二级索引的记录时，底层磁盘到底发生了什么。很多人以为 `INSERT` 只是顺序往表尾追加，实际上只有自增主键（聚簇索引）具备顺序特性。

只要业务表上还挂着 `user_id`、`order_no`、`created_at` 这类非聚簇二级索引，写入的键值就是高度随机分散的，对应的数据页大概率不在当前的 Buffer Pool 里。

### 1.1 二级索引随机读写痛点

假设一张 5 亿行的交易流水表有 4 个非唯一二级索引，Buffer Pool 只有 16GB，远小于热索引大小。每次插入新行时，如果要立刻把 4 个二级索引页都从磁盘读进内存、修改后再写回，一次业务写入就要触发 4 次随机磁盘 IO。

在随机 IOPS 只有 150～200 左右的机械硬盘（HDD）上，这种随机读-改-写会把磁头来回折腾到崩溃。即使业务 QPS 只有几百，磁盘 util 也经常顶到 100%，写入延迟动辄几百毫秒。

### 1.2 变更缓冲区的写入路径

Change Buffer（早期叫 Insert Buffer）的设计很聪明：二级索引页不在内存且无需校验唯一性时，先别读盘。

InnoDB 把这次逻辑变更缓存在内存的 Change Buffer 区域（占用 Buffer Pool 空间），同时写 Redo Log 保证持久性，立即向客户端返回成功。

等到后续查询读到该页或后台线程空闲时，再一次性 Merge 合并进数据页，把多次随机读压缩成一次读取加批量修改。

```mermaid
flowchart TD
    A[发起二级索引 INSERT/DELETE/UPDATE] --> B{目标索引页是否在 Buffer Pool?}
    B -- 是 --> C[直接原地修改内存索引页]
    B -- 否 --> D{是否为非唯一索引且允许缓冲?}
    D -- 是 --> E[记录操作到 Change Buffer 与 Redo Log]
    E --> F[立即返回写入成功，省去随机读盘]
    D -- 否 --> G[从磁盘读取索引页到内存再校验修改]
    F --> H[后续读入该页或后台线程触发 Merge 合并]
```

### 1.3 与双写和重做日志区别

初学者很容易把 InnoDB 里几个名字带 Buffer 或 Log 的核心机制混为一谈。其实它们各自守着完全不同的问题：Redo Log 保持久性，Doublewrite 保写页原子性，而 Change Buffer 专门为二级索引省随机读 IO。

| 机制名称 | 主要解决问题 | 作用对象 | 内存/磁盘位置 | 对写性能的影响 |
| --- | --- | --- | --- | --- |
| Change Buffer | 减少非唯一二级索引随机读 IO | 不在内存的普通二级索引页 | Buffer Pool + 系统表空间 | HDD 显著提速，NVMe 可能负收益 |
| Redo Log | 保证崩溃恢复的持久性（WAL） | 所有数据页的物理/逻辑变更 | redo log 环形文件 | 顺序追加写，开销小且必开 |
| Doublewrite Buffer | 防止 16KB 页写一半发生页断裂 | 从内存刷盘的脏页副本 | 独立 dblwr 文件或系统表空间 | 轻微增加顺序写，保数据安全 |
| Undo Log | 提供事务回滚与 MVCC 多版本 | 被修改前的旧行记录 | undo tablespace | 增加额外写入，读多写少影响小 |

记得住一句话就够用：没有 Change Buffer，MySQL 依然 100% 正确，只是机械盘上的随机写入变慢；但关掉 Redo Log 或 Doublewrite，断电时就会面临丢数据或坏页。

## 二、生效前提与四类失效场景

不少同学打开 `innodb_change_buffering = all` 后，觉得二级索引写入一定会变快，但跑完测试发现性能纹丝不动。原因往往是踩中了 Change Buffer 非常严格的生效前提。

### 2.1 非唯一索引硬性约束

Change Buffer 需同时满足三个条件：操作在二级索引上、索引为**非唯一索引**、目标页**不在 Buffer Pool** 里。

此外，全文索引、空间索引（R-Tree）以及某些特殊边界变更也会跳过缓冲，直接读盘修改。

| 索引或操作场景 | 是否支持 Change Buffer | 原因说明 |
| --- | --- | --- |
| 普通二级索引 INSERT | 支持 | 无需做唯一性校验，可延迟合并 |
| 普通二级索引 DELETE 标记 | 支持 | 先记录 delete-mark 动作，合并时生效 |
| 普通二级索引 Purge 清理 | 支持 | 后台清理已删记录同样可缓冲 |
| 唯一二级索引（UNIQUE） | 不支持 | 写入前必须读页校验是否已存在相同键值 |
| 聚簇索引（主键 PRIMARY） | 不支持 | 必须立即定位行位置并处理主键冲突 |
| 目标页已命中 Buffer Pool | 不支持（也无需） | 页已在内存，原地修改最快 |

### 2.2 唯一索引为何不能缓冲

这是面试和线上调优里最高频的问题：为什么 `UNIQUE KEY` 偏偏不能用 Change Buffer？答案很简单，因为**唯一性约束必须当场判定**。

假设你的用户表在 `mobile` 字段上建了唯一索引。当你插入一条新手机号时，数据库必须立刻确定全表里有没有相同的 `mobile`。如果允许先塞进 Change Buffer 返回成功，等到半小时后 Merge 才发现手机号重复了，那条早已提交给用户的事务根本无法回滚。

我们在业务建模时经常因此做一条很实用的取舍：对于账单流水、操作日志这类极度写密集、且上游应用已经通过分布式 ID 或幂等表保住唯一性的表，尽量把非必要的 `UNIQUE KEY` 改成普通 `INDEX`。仅这一项改动，在机械盘或小内存云盘上就能让批量导数快 3～5 倍。

### 2.3 缓存命中与刷盘时机

还有一类常见误区：表和索引总量远小于 Buffer Pool 时，热索引页 99.9% 常驻内存，根本不会触发 Change Buffer。

反之，在重启预热或批量回填冷数据时，Buffer Pool 被其他热页占满，缓冲积压才会迅速升高；若达到 `innodb_change_buffer_max_size` 上限，新记录会被强制同步读盘。

## 三、合并触发机制与后台调度

写进 Change Buffer 里的记录总归是“欠账”，迟早要合入真正的二级索引页。理解它的合并时机，就能明白为什么有时业务写完一阵子了，磁盘 IO 却突然莫名其妙飙高。

### 3.1 四种典型合并触发路径

InnoDB 会在四种情况下触发 Merge 合并动作。第一是**被动读取触发**：当某个 `SELECT` 查询需要访问某张二级索引页，而该页不在内存里时，InnoDB 把它从磁盘读进 Buffer Pool 的瞬间，会顺手把 Change Buffer 里属于这个页的所有待办变更一次性应用上去。

第二是**后台 Master Thread 定期合并**：即使完全没有读请求，后台线程也会每隔 1 秒和 10 秒按一定配额主动把缓冲记录合并进数据页，避免积压无限膨胀。

第三是**数据库正常关闭（Slow Shutdown）**：执行 `SET GLOBAL innodb_fast_shutdown = 0` 或正常关库时，MySQL 会强制把所有 Change Buffer 全部 merge 干净再退出。第四种则是**空间快满时强制刷出**，防止继续挤占 Buffer Pool 正常工作区。

### 3.2 后台主线程合并节奏

后台合并不是随心所欲的，它受限于 `innodb_io_capacity` 参数。在空闲时期，Master Thread 会根据当前的 IO 能力估算每秒能做多少次随机读与刷盘，按比例推进合并。

很多老云主机把 `innodb_io_capacity` 留在了默认值 `200`，明明底层挂的是能跑 10000 IOPS 的 SSD 云盘。结果白天写高峰积压了几十万条变更，到了晚上合并节奏依然像蜗牛爬，第二天业务读取一碰冷页，就会在查询线程里临时做 Merge，拖高用户读延迟。

### 3.3 关机刷盘与慢合并风险

开头提到的那个 18 分钟升级事故，正是踩中了“慢合并”这个坑。当时我们在高写入结束后直接切流量做小版本升级，MySQL 收到关闭信号后发现 Change Buffer 里还躺着几个 GB 的未合并二级索引记录。

为了保证干净退出，它必须一边逐页从磁盘读出冷索引页，一边应用成千上万条延迟变更，再把脏页刷回盘。由于我们此前把 `innodb_change_buffer_max_size` 调到了 50%，整个关停窗口被拉长到了业务无法接受的程度。

因此，在大变更或计划内停机前，务必提前观察 Change Buffer 剩余页数。如果积压过大，先限流或等待后台合并收敛，比盲目重启强得多。

## 四、关键参数详解与监控指标

管理 Change Buffer 不需要记几十个晦涩开关，线上 95% 的控制集中在三个参数和一组状态输出上。

### 4.1 三个核心开关与上限

第一个核心参数是 `innodb_change_buffering`，它决定了哪些操作允许走缓冲。常见取值有 `all`（默认，8.0 旧版本及 5.7）、`none`（彻底关闭）、`inserts`、`deletes`、`changes`（inserts+deletes）和 `purges`。

第二个参数是 `innodb_change_buffer_max_size`，表示 Change Buffer 最多允许占用 Buffer Pool 总大小的多大比例（单位是百分比，默认 `25`，最大可设 `50`）。如果你的 Buffer Pool 是 64GB，默认上限就是 16GB。

第三个协同参数是 `innodb_io_capacity` 和 `innodb_io_capacity_max`，虽然它们管的是整个 InnoDB 后台刷盘节奏，但直接决定了 Change Buffer 欠账的偿还速度。

```sql
-- 查看 Change Buffer 与 IO 容量相关核心参数
SHOW VARIABLES WHERE Variable_name IN (
  'innodb_change_buffering',
  'innodb_change_buffer_max_size',
  'innodb_io_capacity',
  'innodb_io_capacity_max',
  'innodb_buffer_pool_size'
);

-- 线上写密集且已切至 NVMe SSD 时，可动态平滑关闭缓冲（避免重启）
SET GLOBAL innodb_change_buffering = 'none';
```

这里有个很实用的运维知识点：`innodb_change_buffering = 'none'` 是支持**在线动态修改**的。改为 `none` 后，新写入不再进入缓冲区，而之前已经躺里面的历史记录依然会被后台和读取操作安全地逐步 merge 清空，不会丢失任何一条数据。

| 参数名称 | MySQL 5.7/8.0 默认值 | MySQL 8.4 默认值 | 取值范围 | 调优建议 |
| --- | --- | --- | --- | --- |
| `innodb_change_buffering` | `all` | `none` | none/inserts/deletes/changes/purges/all | HDD 用 `all`，高 IOPS NVMe 用 `none` |
| `innodb_change_buffer_max_size` | `25` | `25` | `0` ~ `50`（占 Buffer Pool %） | 写读混合建议 `15~25`，慎设 `50` |
| `innodb_io_capacity` | `200` | `200` | `100` ~ 无硬上限 | 按实际存储 IOPS 的 40%~60% 配置 |
| `innodb_io_capacity_max` | `2000` | `2000` | ≥ `io_capacity` | 突发刷盘保底，通常为 capacity 的 2~3 倍 |

### 4.2 解读状态输出与命中率

想要看清 Change Buffer 到底有没有在干活，最直接的办法是看 `SHOW ENGINE INNODB STATUS\G` 里的 `INSERT BUFFER AND ADAPTIVE HASH INDEX` 段落。

```text
-------------------------------------
INSERT BUFFER AND ADAPTIVE HASH INDEX
-------------------------------------
Ibuf: size 1284, free list len 8920, seg size 10205, 482193 merges
merged operations:
 insert 1842903, delete mark 91234, delete 8102
discarded operations:
 insert 0, delete mark 0, delete 0
```

读懂这几行就能做出准确判断：`size` 是当前待合并的数据页数量，`seg size` 是 Change Buffer 占用的总页数（每页 16KB），上面示例里 `10205 × 16KB ≈ 160MB`。

最关键的收益比率在于 **`merged operations` 与 `merges` 的比值**：上面插入加删除一共约 194 万次操作，但只触发了 48.2 万次合并，平均每读取 1 个索引页顺便合并了约 4 条记录，省下了将近 75% 的随机读 IO。如果这个比值长期接近 1.0，说明每次合并只抵消了 1 条记录，完全是在白白多绕一道弯。

### 4.3 识别积压与合并风暴

除了肉眼看 `INNODB STATUS`，还可以直接查询 `information_schema.INNODB_METRICS` 获取结构化计数器，方便接入监控系统算增量速率。

```sql
-- 启用 ibuf 相关指标并查询累计值（适合写进监控采集脚本）
SELECT NAME, COUNT, COMMENT
FROM information_schema.INNODB_METRICS
WHERE NAME LIKE 'ibuf_%'
ORDER BY NAME;

-- 快速估算当前缓冲未合并量（MB）与占 Buffer Pool 比例
SELECT
  VARIABLE_VALUE AS pages_in_ibuf,
  ROUND(VARIABLE_VALUE * 16 / 1024, 2) AS approx_mb
FROM performance_schema.global_status
WHERE VARIABLE_NAME = 'Innodb_ibuf_size';
```

监控上要重点盯两个异常模式：一是 `ibuf_size` 在业务低谷期仍然单边上涨不回落，说明 `innodb_io_capacity` 给得太低或磁盘已经瓶颈；二是 `ibuf_discarded_inserts` 大于 0（通常是表或索引被 DROP 了，属正常现象，但突增需确认是否误删索引）。

## 五、机械盘与固态盘压测取舍

“Change Buffer 在 SSD 上该开还是该关”，是数据库社区争论了很多年的经典话题。脱离存储介质、内存比和读写模型谈最佳实践，都是耍流氓。

### 5.1 机械盘下的收益实测

在随机 IOPS 只有 150～300 的传统 SATA HDD 或低配网络云盘上，Change Buffer 依然是当之无愧的神器。我们用一张 1 亿行、含 3 个非唯一二级索引的订单表，把 Buffer Pool 限制在 4GB 做过随机写入压测。

在 HDD 环境下，关闭缓冲（`none`）时每秒仅能处理约 420 次写入，磁盘 util 常年 100%，P99 延迟高达 380ms；开启 `all` 后，写入 TPS 直接跃升到 1850，P99 降到了 62ms，收益超过 4 倍。

### 5.2 高速固态盘为何反而慢

但同样的表结构和压测模型搬到本地 NVMe SSD（随机 4K 读 IOPS 超过 15 万、延迟仅 0.08ms）上后，剧情完全反转了。我们用 `sysbench` 复现了这组对比。

```bash
# 使用 sysbench 模拟 16 并发、高随机二级索引写入负载（表大小远超 Buffer Pool）
sysbench oltp_insert \
  --db-driver=mysql --mysql-host=127.0.0.1 --mysql-port=3306 \
  --mysql-user=bench --mysql-password=bench --mysql-db=sbtest \
  --tables=8 --table-size=20000000 --threads=16 \
  --time=180 --report-interval=10 run
```

在 NVMe SSD 上，随机读一个 16KB 页本身只需几十微秒，根本不是瓶颈；反而是维护 Change Buffer B+Tree、额外写一份 `IBUF_BITMAP` 页和 Redo Log、再等后台线程或读请求去锁页合并，引入了显著的 **CPU 开销、锁争用（ibuf mutex）以及额外写放大**。

| 存储介质与场景 | `none` 写入 TPS | `all` 写入 TPS | 尾延迟 P99 变化 | 后台合并 CPU 占用 | 推荐配置 |
| --- | --- | --- | --- | --- | --- |
| HDD 机械盘（写远大于内存） | ~420 | ~1,850 | 从 380ms 降至 62ms | 低，IO 为主瓶颈 | 开启 `all` |
| 低配云盘（<3000 IOPS） | ~1,100 | ~2,600 | 从 140ms 降至 45ms | 中等 | 开启 `inserts` 或 `all` |
| SATA SSD（中低并发读写） | ~4,800 | ~5,100 | 基本持平，偶有毛刺 | 中等 | 按业务实测二选一 |
| NVMe SSD（高并发写密集） | ~14,200 | ~11,600 | 从 18ms 升至 54ms | 明显上升，伴随毛刺 | 推荐关闭 `none` |
| 全内存热库（索引常驻内存） | ~18,500 | ~18,400 | 无差异 | 可忽略 | 关闭 `none` 省心 |

### 5.3 新版本默认关闭原因

正是基于大量现代硬件的实测数据以及社区长期反馈（包括部分极端崩溃场景下 ibuf 损坏难以修复的历史隐患），MySQL 官方在 **8.4 LTS** 中正式把 `innodb_change_buffering` 的默认值从 `all` 改为了 `none`。

这并不代表 Change Buffer 被淘汰了，而是说明“假设用户跑在机械盘上”的默认前提已经过时。如果你用的是老云盘或本地 SAS 盘，依然可以显式打开它；如果是新购的 NVMe SSD 或云原生高性能实例，默认关掉反而更稳、更快、更省事。

## 六、写密集业务线上调优实践

理论和基准测试清楚之后，落到真实业务库里，往往还要面对导数、DDL、读写波峰交替等复杂场景。下面分享我们线上用得最顺手的三套配置模板。

### 6.1 订单与日志库配置方案

很多团队不管什么业务都套同一份 `my.cnf`，这非常浪费。在我们的规范里，主交易库（NVMe SSD、强实时读写混合）和历史归档日志库（大容量 HDD/低配云盘、纯写极少读）会使用截然不同的两套参数。

```ini
# 模板 A：NVMe SSD 核心交易库（追求低尾延迟与稳定关机）
[mysqld]
innodb_change_buffering = none
innodb_io_capacity = 4000
innodb_io_capacity_max = 8000
innodb_flush_neighbors = 0

# 模板 B：低 IOPS 云盘/HDD 归档日志库（追求吞吐上限）
[mysqld]
innodb_change_buffering = all
innodb_change_buffer_max_size = 25
innodb_io_capacity = 600
innodb_io_capacity_max = 1500
innodb_flush_neighbors = 1
```

注意模板里顺带配合了 `innodb_flush_neighbors`：机械盘设为 `1` 可以把相邻脏页顺带刷盘节省寻道，NVMe SSD 设为 `0` 避免无谓的多余写入。参数调优永远要成组看，不要只改孤零零一个开关。

### 6.2 批量导数与重建索引

如果你的业务需要一次性灌入几千万行历史账单，即便是在 NVMe SSD 上，也**不要盲目带着 4 个二级索引硬灌**，更不要指望开 Change Buffer 就能拯救所有慢导数。

更高效的标准动作是：导入前先检查并暂缓非必要二级索引的维护（或者导入空表后再统一 `ALTER TABLE ... ADD INDEX`，利用 InnoDB 的排序批量建索引机制），同时在导数前后核对缓冲池状态。

```sql
-- 1. 导数前查看目标表索引类型，识别是否有非必要 UNIQUE 索引
SHOW INDEX FROM trade_archive;

-- 2. 大批量导数完成后，如处于旧机械盘且启用了缓冲，观察是否仍在合并
SELECT NAME, COUNT
FROM information_schema.INNODB_METRICS
WHERE NAME IN ('ibuf_merges', 'ibuf_merged_inserts', 'ibuf_size');

-- 3. 确认计划内停机升级前 Change Buffer 积压趋近 0
SHOW GLOBAL STATUS LIKE 'Innodb_ibuf_size';
```

### 6.3 写读混合场景动态切换

遇到电商大促这种“凌晨批量回填活动数据、白天高频用户查询”的波峰业务，如果跑在中等性能云盘上，可以通过一个轻量的采集脚本持续盯着 `ibuf_size` 与合并比，必要时在低峰期动态把 `innodb_change_buffering` 切换回 `none` 提前消化积压。

```python
import time
import pymysql

def sample_ibuf(conn):
    with conn.cursor() as cur:
        cur.execute("SHOW GLOBAL STATUS LIKE 'Innodb_ibuf_%'")
        data = {k: int(v) for k, v in cur.fetchall()}
    size_mb = data.get("Innodb_ibuf_size", 0) * 16 / 1024
    merges = max(1, data.get("Innodb_ibuf_merges", 1))
    ops = data.get("Innodb_ibuf_merged_inserts", 0)
    print(f"ibuf_size={size_mb:.1f}MB  avg_ops_per_merge={ops/merges:.2f}")

conn = pymysql.connect(host="127.0.0.1", user="mon", password="pwd")
for _ in range(3):
    sample_ibuf(conn)
    time.sleep(5)
```

如果脚本连续几分钟打印出 `ibuf_size` 超过 2GB 且 `avg_ops_per_merge` 跌到了 1.2 以下，那就是非常明确的信号：Change Buffer 正在空转增加读放大，直接评估切到 `none` 或扩容 IOPS。

## 七、变更缓冲与崩溃恢复安全

每次谈到“延迟写入内存”，大家心里最担心的还是同一个问题：万一机房突然断电，还没合并进二级索引页的记录会不会丢？备份恢复时主从数据会不会不一致？

### 7.1 系统表空间持久化机制

Change Buffer 并不是一块“纯易失”的临时内存。从结构上讲，它本身是一棵真正的 B+ 树，物理数据持久化在系统表空间 `ibdata1` 中，并由缓冲池里的 `IBUF_BITMAP` 页记录每个数据页是否有待合并记录。

每次写入 Change Buffer 的动作都会先写 Redo Log。如果服务器突然掉电，重启后 InnoDB 会先重放 Redo Log 把 Change Buffer B+ 树恢复到断电前的准确状态，之后再由后台线程和读请求继续执行 Merge，完全满足 ACID 的持久性要求。

### 7.2 崩溃恢复与双写协同

不过，正因为 Change Buffer 和 `ibdata1`、业务表空间 `.ibd` 之间存在跨页的逻辑联动，历史上 MySQL 确实出现过极少数因 Bug 或底层存储异常导致的 `ibuf` 树损坏（常见表现为启动报 `Unable to find a record` 或断言崩溃）。

遇到这种极端的异常恢复场景，DBA 往往比普通脏页损坏更头疼，因为损坏记录散落在全局缓冲树里，单表重建都未必能绕过。这也是我们推荐：**在现代 SSD 上若无压测证明显著正收益，优先关闭 `innodb_change_buffering`** 的另一个重要安全考量。

```yaml
groups:
  - name: mysql_change_buffer_alerts
    rules:
      - alert: MySQLIbufBacklogHigh
        expr: mysql_global_status_innodb_ibuf_size * 16384 > 2147483648
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "MySQL Change Buffer 积压超过 2GB"
          description: "实例 {{ $labels.instance }} 存在严重合并滞后，关注读尾延迟与关机耗时。"
      - alert: MySQLIbufFreeSpaceLow
        expr: mysql_global_status_innodb_ibuf_free_list < 10
        for: 3m
        labels:
          severity: critical
        annotations:
          summary: "MySQL Change Buffer 空闲列表耗尽"
          description: "即将触发强制同步合并，可能引发写入毛刺。"
```

### 7.3 备份恢复与主从差异

还有一个容易忽略的运维细节：Change Buffer 的内容是**只针对本实例物理表空间的**，它不会通过 Binlog 复制给从库。主库和从库各自根据自己的 Buffer Pool 大小、存储介质和查询负载独立决定是否缓冲二级索引写入。

因此，在混合存储架构里，完全可以给“配了 NVMe SSD、承担核心实时查询”的主库设为 `none`，同时给“配了便宜大容量机械盘、专门跑归档写入”的离线备份从库设为 `all`。两者数据严格一致，成本却省了一大半。

物理备份工具（如 XtraBackup）在执行 `--prepare` 阶段时也会把系统表空间里的 Change Buffer 一并考虑并保证一致性，但务必在备份后定期做恢复演练，尤其检查从 5.7/8.0 升级到 8.4 时是否存在未合并干净的遗留变更。

## 八、六个高频坑与上线前检查清单

最后把我们在线上迁移、压测和日常值班中总结的六个高频坑与上线检查清单整理在下面，方便你在下次调优 MySQL 或升级磁盘前逐项核对。

### 8.1 必须避开的六个高频坑

| 序号 | 高频坑点 | 线上真实后果 | 正确修复方案 |
| --- | --- | --- | --- |
| 1 | 迁到 NVMe SSD 后仍保留 `all` | 写尾延迟升高、ibuf 锁争用加剧 | 实测对比后将配置切为 `none` |
| 2 | 指望 Change Buffer 加速 `UNIQUE` 索引 | 唯一校验强制读盘，性能毫无提升 | 非必要唯一索引改为普通索引 |
| 3 | 把 `max_size` 盲目拉满到 `50` | 挤占热数据 Buffer Pool 且关机极慢 | 保持 `15~25`，配合监控看积压 |
| 4 | 忽视 `innodb_io_capacity` 仍用默认 `200` | 后台 Merge 过慢，读请求临时合并拖高延迟 | 按实际存储 IOPS 的 40%~60% 调整 |
| 5 | 积压未清零直接做主库停机升级 | 关机阶段卡死十余分钟，拉长维护窗口 | 升级前限流或动态置 `none` 等 `ibuf_size` 收敛 |
| 6 | 只看 `ibuf_size` 不看单次合并操作数 | 无法分辨缓冲究竟在省 IO 还是空转 | 同步追踪 `merged_ops / merges` 比值 |

### 8.2 上线前逐项检查清单

| 检查项 | 验收标准 | 核对方式 |
| --- | --- | --- |
| 存储介质匹配 | HDD/低 IOPS 云盘开 `all` 或 `inserts`；NVMe SSD 用 `none` | 检查 `my.cnf` 与实际 IOPS 基线 |
| 版本默认值确认 | 明确 5.7/8.0（默认 `all`）与 8.4（默认 `none`）差异 | 执行 `SELECT @@innodb_change_buffering` |
| 索引结构审查 | 高频写入表已剔除非必要 `UNIQUE KEY` 与冗余二级索引 | 导出表结构逐表 Review |
| IO 容量匹配 | `io_capacity` 与 `io_capacity_max` 贴合实际盘性能 | 核对压测期间磁盘 util 与刷盘曲线 |
| 监控告警就绪 | 采集 `Innodb_ibuf_size`、`free_list`、`merges` 并配告警 | Prometheus 查询与告警规则验证 |
| 关机收敛演练 | 了解线上实例慢停机耗时，升级前检查积压趋近 0 | 在从库或预发演练平滑关闭流程 |
| 备份恢复校验 | 物理备份 `--prepare` 后主从及大版本升级无 ibuf 告警 | 定期自动化恢复演练并检查 error log |

说到底，Change Buffer 是存储硬件演进的一面镜子：机械盘时代它能带来数倍写收益，但在 NVMe SSD 成标配的今天，敢于用压测数据说话、及时关掉它，才是扎实的工程判断。
