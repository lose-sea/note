# MySQL 页分裂与主键选型实战：UUID、雪花 ID 与自增对比

> 去年我们一张日增 300 万的订单明细表突然出现写入延迟尖刺，主从延迟飙到 40 秒，排查半天才发现是业务把无序 UUID 当成了聚簇索引主键。本文结合真实压测与 `innodb_space` 采样数据，系统复盘 InnoDB 页分裂机理与主键选型取舍。

## 一、一次写入抖动背后的页分裂现象

### 1.1 订单表延迟尖刺复盘
那张订单明细表只有 4 亿行左右，硬件是 16 核 64GB 内存加 NVMe SSD，按理说每行 300 字节的写入不该出现抖动。但监控曲线显示，每当并发写入拉高到 1200 TPS，磁盘 `fdatasync` 耗时就会突增到 25ms 以上。

起初团队怀疑是某条慢查询拖垮实例，排查慢日志却一无所获。直到我拉出业务写入 QPS 与磁盘写 IOPS 叠加图，才发现只要写入拉高，InnoDB 后台脏页刷新线程就明显跟不上。

我接着排除了二级索引冲突和行锁竞争，再用 `information_schema.innodb_metrics` 打开页分裂计数器，结果令人意外：单表每分钟居然触发了 1400 多次 `index_page_splits`，完全不符合顺序追加的预期。

### 1.2 监控指标异常定位
自增主键在单调递增写入时，新记录总是追加到 B+Tree 最右侧叶子页，只有在尾页写满时才会顺延分配新页，分裂频率极低。而随机 UUID 每次插入都会落在树中间位置，一旦目标页已满，就必须拆页并迁移一半记录。

```sql
-- 开启 InnoDB 监控并在压测期间采样页分裂与合并计数
SET GLOBAL innodb_monitor_enable = 'buffer_page%';
SET GLOBAL innodb_monitor_enable = 'index_page_splits';

SELECT name, count, status
FROM information_schema.innodb_metrics
WHERE name IN (
  'buffer_page_read_index_leaf',
  'buffer_page_modified',
  'index_page_splits',
  'index_page_merge_successful'
);

SHOW GLOBAL STATUS WHERE Variable_name IN (
  'Innodb_buffer_pool_pages_free',
  'Innodb_buffer_pool_wait_free',
  'Innodb_os_log_fsyncs'
);
```

一旦 `Innodb_buffer_pool_wait_free` 非零且持续增长，说明脏页来不及刷盘，Buffer Pool 被迫淘汰页面等待刷写，紧接着就表现为业务侧写入超时。

那次事故里我们甚至注意到 `Innodb_os_log_fsyncs` 同步抬升，说明随机页修改还顺带拉长了 Redo Log 刷盘周期。换句话说，页分裂带来的绝不仅是 CPU 拷贝开销，而是整条写入链路级联放大的磁盘放大效应。

更要命的是，这些分裂完全属于“永远还不完的技术债”：只要写入模式不改，重建表只是暂时消掉空洞，几分钟后新业务写入又会把叶页重新拆成半空的碎片。这也正是我们在第一天排查时就走错方向的原因。

## 二、InnoDB数据页结构与分裂机制

### 2.1 十六KB页内部布局
InnoDB 默认页大小为 `16KB`（`innodb_page_size=16384`）。页内头部是 38 字节 File Header 与 56 字节 Page Header，中间是 `Infimum`、`Supremum` 与按主键顺序排列的用户记录，尾部包含 8 字节 File Trailer 校验和。

当页内剩余空闲空间不足以放下一条新记录（含事务 ID、回滚指针与页目录槽）时，InnoDB 会触发页分裂。如果插入值是随机分布，新旧两页各分走约 50% 数据，页内平均填充率长期卡在 50%～70%。

```text
+------------------+---------------------------------------+
| File Header 38B  | checksum, page_no, prev/next pointers |
| Page Header 56B  | heap_top, free_len, n_recs, level     |
| Infimum / User   | keys sorted by PRIMARY KEY ascending  |
| Supremum / Free  | unused gap for future inserts         |
| Page Directory   | 2B sparse slot pointers, 4~8 records  |
| File Trailer 8B  | old_checksum, low32(lsn), checksum    |
+------------------+---------------------------------------+
```

为什么 InnoDB 默认坚持 16KB 而不是 64KB？因为 OLTP 场景是随机点查和短事务更新，16KB 能让单个 Buffer Pool 页放得下更多索引节点、同时减少每次回表与刷盘的无效搬运字节。

顺带算一笔简单的账：每条记录若占 300 字节，去掉页头尾和槽位后，一个 16KB 叶页大约能放 50 条记录。页内记录并非物理连续排列，而是靠 `next_record` 单向链表串接，因此随机插入无需整体搬移数组，但仍必须重新维护链表指针与页目录槽位。

### 2.2 顺序插入与随机分裂
顺序主键触发的是“追加型分裂”：仅在最右侧叶子页满时，旧页几乎保持 100% 满载，新页承接后续写入，整个过程只涉及右侧局部指针调整，几乎不产生随机脏页扇出。

随机主键触发的是“中位分裂”：删除链表指向、搬移半数记录、更新父节点索引项，再沿树高向上逐层修改父页。若脏页较多，一次分裂可能触发多页级联刷盘，这正是我开头看到的延迟尖刺来源。

在 3 层高的 B+Tree 中，随机插入一条记录往往要改写 2 到 3 个不同数据页，而且这些页面分散在文件各处。当并发写线程一多，缓冲池里的锁等待与刷盘队列就会互相抢资源。

从磁盘视角看，改写一个脏页最终要写回到 `.ibd` 文件；随机分布意味着每次刷盘都对应随机写放大。在双主或高可用集群里，还会把随机的页变更同步到半同步从库，进一步拉大主从延迟。

```mermaid
flowchart TD
    A[向叶子页插入新记录] --> B{页内 Free Space 是否足够?}
    B -- 足够 --> C[直接插入并更新 Page Directory]
    B -- 不足且为顺序追加 --> D[分配右侧新页, 原页保持高填充]
    B -- 不足且为随机中间插入 --> E[新建左/右兄弟页并拆半迁移]
    D --> F[更新 prev/next 双向链表与父页键值]
    E --> G[更新父节点分裂指针, 必要时向上递归]
    G --> H[产生额外随机脏页与 Redo 写入]
```

## 三、自增主键UUID与雪花ID对比

### 3.1 聚合因子与页碎片
衡量主键写入有序性的常用指标是“聚合因子”（Clustering Factor）。自增 BIGINT 与时间趋势递增的雪花 ID 聚合因子接近理想值 `1`，而 `UUIDv4` 往往达到几十，意味着每写入一条新记录，都几乎命中不同数据页。

这会导致 Buffer Pool 频繁发生随机读和脏页回写。在 64GB 内存下，4 亿行宽表本就难以全量常驻内存，无序主键引起的热页抖动会被成倍放大。

更隐蔽的问题是页内碎片会持续拉低整棵树的空间利用率。含空槽的叶页无法合并，导致同样的记录数占用近两倍磁盘容量，备份恢复和从库同步的耗时也会水涨船高。

### 3.2 存储空间与缓存命中
除了插入顺序，主键自身字节大小影响更大。InnoDB 中每张二级索引的叶子节点都会冗余一份主键值，若主键从 8 字节 `BIGINT` 换成 36 字节 `CHAR(36)` UUID，单条二级索引会膨胀 28 字节，百万级索引就能多出近 30MB 额外占位。

我按同一张含 4 个二级索引、500 万行订单表的实测数据，整理出三种主键选型的横向对照：

| 主键方案 | 主键占位 | 分裂压力 | 索引总体积 | 运维与分库适配 |
|---|---|---|---|---|
| `BIGINT AUTO_INCREMENT` | 8 字节 | 极低（仅尾页） | 约 2.1 GB | 单库佳，分库需步长或号段 |
| `UUIDv4 CHAR(36)` | 36 字节 | 极高（随机分裂） | 约 3.8 GB | 客户端可生成，但碎片严重 |
| `UUIDv4 BINARY(16)` | 16 字节 | 高（随机分裂） | 约 2.9 GB | 缩短体积但未解顺序问题 |
| `Snowflake BIGINT` | 8 字节 | 低（趋势递增） | 约 2.2 GB | 天然适合分布式分库分表 |
| `UUIDv7 BINARY(16)` | 16 字节 | 低（前缀时间有序） | 约 2.8 GB | 无中心节点，适合对外防枚举 |

如果单库业务没有跨机房无中心发号诉求，自增主键依然是性能和空间双优解。担心单点瓶颈的团队，用数据库多实例号段或带步长的自增配置就能低成本平滑过渡。

```sql
CREATE TABLE order_uuid_char (
  id CHAR(36) NOT NULL,
  user_id BIGINT UNSIGNED NOT NULL,
  amount DECIMAL(12,2) NOT NULL,
  PRIMARY KEY (id),
  KEY idx_user (user_id)
) ENGINE=InnoDB ROW_FORMAT=DYNAMIC;

CREATE TABLE order_uuid_bin (
  id BINARY(16) NOT NULL,
  user_id BIGINT UNSIGNED NOT NULL,
  amount DECIMAL(12,2) NOT NULL,
  PRIMARY KEY (id),
  KEY idx_user (user_id)
) ENGINE=InnoDB ROW_FORMAT=DYNAMIC;
```

实测 500 万行写入后，`CHAR(36)` 表的主索引页数与数据文件大小比 `BIGINT` 方案高出近 70%，而且二级索引体积同步放大了约 80%。

需要特别提醒的是 `utf8mb4` 字符集下 `CHAR(36)` 的隐式长度计算容易让人低估实际占用。即便把 UUID 改成 `BINARY(16)` 减少一半体积，只要版本是随机分布的 `UUIDv4`，页分裂率仍会居高不下。

很多团队换主键时还会忽略 `AUTO_INCREMENT` 回滚间隙与多库步长配置。合库或分库时若没有统一号段，主键冲突排查的成本往往比性能优化还要高，所以上线前一定要把发号唯一性纳入自动化回归测试。

## 四、雪花ID有序化与分库分表实践

### 4.1 时间回拨与位宽分配
如果业务必须分布式生成 ID，雪花 ID 是比 UUID 更均衡的选择：1 位符号位 + 41 位毫秒时间戳 + 5 位机房 + 5 位机器 + 12 位序列号，总计 64 位，刚好落进 MySQL `BIGINT`。

注意两点：第一，41 位时间戳从自定义纪元起算可用 69 年，时间回拨超过 5ms 必须抛错或切换备位，严禁静默生成重复键；第二，12 位序列只支持单节点每毫秒 4096 个 ID，并发极高时要结合号段模式或滚钟处理。

```python
import time, threading
EPOCH = 1704067200000
class Snowflake:
    def __init__(self, w, dc=0):
        self.w, self.dc = w & 31, dc & 31
        self.seq, self.last, self.lock = 0, -1, threading.Lock()
    def next_id(self):
        with self.lock:
            now = int(time.time() * 1000)
            if now < self.last:
                if self.last - now > 5: raise RuntimeError("rollback")
                time.sleep((self.last - now + 1) / 1000)
                now = int(time.time() * 1000)
            same = now == self.last
            self.seq = (self.seq + 1) & 0xFFF if same else 0
            while same and self.seq == 0: now = int(time.time() * 1000)
            self.last = now
            return ((now - EPOCH) << 22) | (self.dc << 17) | (self.w << 12) | self.seq
```

分库分表时，雪花 ID 天然满足全局唯一，但要注意不能把机器位硬编码成随机数，否则重启后极易撞号。建议把 `worker_id` 和 `datacenter_id` 托管到配置中心或注册中心自动租约分配，停机重启时自动换位。

另外对于按用户维度分表的业务，虽然雪花 ID 保证了主键有序，但查询路径仍应设计成“业务主键 + 分片键”组合，避免仅按全局 ID 查表时需要广播全部分表。

### 4.2 UUIDv7与二进制落库
很多团队既想避免中心发号器依赖，又不想被 UUIDv4 的随机性坑，其实 RFC 9562 的 `UUIDv7` 是更干净的解：前 48 位存 Unix 毫秒时间戳，后 74 位填入随机位，天然按时间递增。

落库一定要用 `BINARY(16)` 而不是 `CHAR(36)`，在应用层统一做 16 字节转换；如果业务普通查询以主键定位为主、写多读少，雪花 ID 依然比 16 字节的 UUIDv7 更省二级索引空间。

不过 UUIDv7 依赖客户端或生成节点的时钟单调性，多机房时钟偏差超过几秒时，跨节点生成的 ID 会局部乱序。因此如果对跨区全局写入顺序有严格要求，还是优先选带中心时间源校准的方案。

把 UUIDv7 转成十六进制展示给前端时也要注意，展示层字符串与落库排序要解耦，应用代码里必须统一通过二进制转换函数写入 `BINARY(16)` 列，不要在 SQL 里临时做 `UNHEX(REPLACE(...))` 导致全表索引失效。

```python
import os, time, uuid

def uuid7() -> bytes:
    ts = int(time.time() * 1000) & 0xFFFFFFFFFFFF
    rnd = int.from_bytes(os.urandom(10), "big")
    rand_a = (rnd >> 68) & 0xFFF
    rand_b = rnd & ((1 << 62) - 1)
    val = (ts << 80) | (7 << 76) | (rand_a << 64) | (2 << 62) | rand_b
    return val.to_bytes(16, "big")

def hex16(b: bytes) -> str:
    return uuid.UUID(bytes=b).hex
```

## 五、二级索引放大与回表性能影响

### 5.1 主键长度放大效应
InnoDB 所有二级索引的叶子节点存的是 `主键列值 + 索引列值`，而不是行物理指针。主键越宽，二级索引页的扇出率越低，同样的内存能缓存的二级索引页就越少。

当主键是 36 字节字符串时，若二级索引共有 5 个、总行数 4000 万，仅拷贝主键就会多消耗约 5.6GB 的索引空间，不仅增大磁盘占用，也直接挤压了热索引在 Buffer Pool 里的驻留比例。

很多人只盯着主键索引本身，却忘了二级索引数量往往比主键多好几倍。如果一个业务表有 6 个二级索引，主键多出的 28 字节相当于被无谓复制了 6 遍，空间与内存代价极其惊人。

有人会说那就建覆盖索引把二级查询需要的字段全塞进索引，其实这反而会让单条索引更宽。只要聚簇主键本身已经占了 36 字节，任何二级索引的叶页有效载荷都会被先吃掉一大块，再多覆盖字段只会加速页分裂。

### 5.2 辅助索引页分裂排查
无序主键还会连累每一个二级索引，因为二级索引尾部同样携带主键排序。当主键随机时，即便二级索引前导列（如 `user_id`）分布均匀，末尾主键仍会随机落位，加剧二级索引叶页分裂。

我排查二级索引膨胀时，会同时观察 `information_schema.tables` 的 `DATA_FREE`（碎片空闲空间）与页平均填充度。若 `DATA_FREE` 超过总数据体积的 30%，基本可以确认存在严重随机分裂或大批量删除残留。

```sql
SELECT
  table_name,
  ROUND(data_length / 1048576, 1) AS data_mb,
  ROUND(index_length / 1048576, 1) AS index_mb,
  ROUND(data_free / 1048576, 1) AS free_mb,
  ROUND(data_free / NULLIF(data_length + index_length, 0) * 100, 1) AS free_pct
FROM information_schema.tables
WHERE table_schema = 'shop_prod'
  AND table_name LIKE 'order_%'
ORDER BY data_free DESC;
```

如果线上只是偶尔冷数据的延迟抖动，有时 `OPTIMIZE TABLE` 跑完第二天又恢复碎片，根本原因不消除，表面整理只是治标不治本。

在排查碎片时我还习惯结合 `innodb_space` 抽样几个叶页查看填充率分布。若大量叶页填充率集中在 50% 到 65% 区间，说明随机分裂特征非常典型；若填充率接近满载但 `DATA_FREE` 仍很高，则可能是整表删除大块历史数据后未回收空闲页导致的。

另外需要留意：重建表本身会额外占用一份表大小的临时磁盘空间，线上大表动辄 200GB 以上，开工前务必先确认数据盘剩余空间不低于表体积的 1.5 倍。

## 六、填充因子与在线表结构优化

### 6.1 页填充因子配置
对于无法立刻替换主键、但又必须接受非单调写入的表，可以显式设置 `innodb_fill_factor` 或在 `ALTER TABLE` 预留分裂余量。常规配置下 InnoDB 默认建索引填充因子是 100%，这在顺序写入时很好，但随机写入时会立刻触发分裂。

需要明确的是，填充因子只能缓解新建索引前期的页分裂，并不能改变随机写入的长期分布。因此我一般把它当作平滑迁移期的缓冲手段，最终还是要回到主键本身是否单调递增的根本判断上。

更务实的做法是评估“是否真有必要全局改 `innodb_fill_factor`”。它是实例级参数，且仅对新建索引生效；对历史大表要结合在线工具重建，新建后树节点会按设定比例预留空闲槽位，牺牲 10%～15% 存储换近一半页分裂下降。

```yaml
# my.cnf 关键参数调优示例（高并发 OLTP 写入场景）
[mysqld]
innodb_page_size = 16K
innodb_fill_factor = 85
innodb_autoinc_lock_mode = 2
innodb_buffer_pool_size = 48G
innodb_buffer_pool_instances = 8
innodb_io_capacity = 4000
innodb_io_capacity_max = 8000
innodb_flush_neighbors = 0
innodb_max_dirty_pages_pct = 75
innodb_max_dirty_pages_pct_lwm = 10
binlog_format = ROW
sync_binlog = 1
```

注意 `innodb_flush_neighbors=0` 在 SSD/NVMe 环境下非常重要。机械盘时代连续刷相邻页能利用磁道寻道，但在 SSD 上随机刷脏页反而更省带宽并降低尾延迟。

同样地，`innodb_autoinc_lock_mode=2` 能消除自增主键批量插入时的表级 AUTO-INC 锁竞争，但必须确认 `binlog_format=ROW`，否则主从复制的自增序列可能不一致导致数据错乱。

### 6.2 在线重建碎片表
当历史大表已因无序主键积累大量碎片，可在业务低峰使用 `gh-ost` 无触发器在线切换，把表重建成按有序主键排序的结构，控制限流阈值在主库负载可承受范围内。

```bash
gh-ost \
  --host=10.0.1.20 --port=3306 --user=ghost \
  --password-env=GHOST_PASS --database=shop_prod --table=order_detail \
  --alter="ADD COLUMN seq_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY" \
  --max-load=Threads_running=35 --critical-load=Threads_running=80 \
  --chunk-size=2000 --throttle-control-replicas=10.0.1.21 --execute
```

切表前务必先检查从库延迟，并用只读压测环境模拟切表瞬间的元数据锁等待，防止意外锁住长事务。同时提前给核心表配好主键迁移方案和回滚脚本。

在线重建期间还要限制复制速度与分块大小，建议把 `chunk-size` 控制在 1000 到 5000 之间，并设置当从库延迟超过 2 秒时自动暂停复制，等延迟归零后继续追赶，避免白天拖慢线上查询。

## 七、六个高频坑与线上故障复盘

主键选型不是一劳永逸的架构决定，它在分库分表、历史数据迁移、批量归档和主从延迟上都会反复暴露耦合问题。下面是我遇到频率最高的六个坑。

### 7.1 六个高频坑对照表

| 故障现象 | 根因定位 | 修复策略 |
|---|---|---|
| 主从延迟突增到数十秒 | 随机 UUID 触发高并发页分裂 | 改为雪花 ID 或自增 BIGINT |
| 二级索引体积暴涨一倍 | 主键用 `CHAR(36)` 膨胀每页 | 改 `BINARY(16)` 或 8 字节雪花 ID |
| 定时任务批量导入打满 IO | 每批重新生成随机 UUID | 按时间排序分批写入并整饰顺序 |
| 分库分表后号段冲突 | 多库自增起始值未错开 | 使用步长 `auto_increment_increment` |
| 时钟回拨产生重复 ID | 雪花算法未校验回拨阈值 | 限制 5ms 并引入序列锁 |
| `OPTIMIZE` 后又碎片化 | 事后碎片整理未变写入方式 | 优先换有序主键再重建表 |

## 八、上线前检查清单与压测验证

上线前我会固定用“自增 BIGINT、雪花 BIGINT、UUIDv4 CHAR(36)、UUIDv7 BINARY(16)”四组主键，在同一台 MySQL 8.0 实例上跑 500 万行混合读写压测，重点盯住页分裂次数、索引文件体积和 P99 响应时间。

```lua
-- sysbench 自定义压测片段：高并发写入主键压测
local driver = require("sysbench").sql
local tbl = os.getenv("SBTEST_TABLE") or "sbtest_order"

function event(thread_id)
  local id = tonumber(os.getenv("ORDER_ID_SALT") or "0") * 100000 + thread_id
  driver.query(([[
    INSERT INTO %s (user_id, amount, created_at)
    VALUES (%d, %.2f, NOW())
  ]]):format(tbl, id % 5000000, math.random(10, 99999) / 100.0))
end
```

压测阶段要同时记录写入 TPS、P99 延迟和 `index_page_splits` 增量，而不是只看平均值。平均值很容易掩盖随机插入造成的毛刺，只有对照 P99 和碎片增长率才能看出真实代价。

最后别忘了把压测结论沉淀成表结构评审规范：每张千万级核心表建表前必须写明主键生成方式、每日增量、预期二级索引数量，以及是否跨机房分库。评审阶段挡住一次错误主键，比上线后重建亿级大表划算百倍。

### 8.1 上线前检查清单

| 检查项 | 验收标准 | 验证方式 |
|---|---|---|
| 页分裂速率 | 压测期 `index_page_splits/写入行数` 低于 0.05 | `innodb_metrics` 采样 |
| 碎片占比 | `DATA_FREE` 占比小于 15% | 查询 `information_schema.tables` |
| 二级索引放大 | 总索引体积较基准涨幅低于 20% | 对比建表后数据目录尺寸 |
| 并发主键唯一性 | 64 并发写入零重复主键 | 压力脚本后执行 `COUNT DISTINCT` |
| 时钟回拨兜底 | 回拨模拟 10ms 时明确拒绝而非复用 | 单测注入假时钟 |
| 主从延迟 | 峰值写入期间从库延迟始终低于 1 秒 | 监控 `Seconds_Behind_Master` |

归根结底，选主键不能只看“唯一性方便”，而要把 InnoDB 的物理存储顺序、二级索引冗余成本和分布式扩展一起放进模型里算账。能单库单调递增就别盲目换 UUID，必须分布式发号时优先 8 字节有序雪花 ID，对外接口需要防遍历再叠加无业务含义的随机编码列即可。
