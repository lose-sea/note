# MySQL 大表字段压缩与行格式实战：Dynamic、Compressed 与省空间

> 去年 Q3 凌晨两点，一台主库的磁盘使用率突然冲到 91%，排查后发现不是订单暴涨，而是一张存了 3,200 万条审核快照的日志表独占了 680 GB 空间。
> 里面大半是重复度极高的 JSON 文本和富文本正文，研发同事之前建表没管行格式，默认一路裸跑。
> 经过评估、压测和在线切换后，同一批数据磁盘直接压到 172 GB，省下 500 多 GB SSD 成本，写延迟还控制在可接受范围。

## 一、磁盘告警引出的行格式摸底

很多团队在 MySQL 存储优化上的第一反应都是“加磁盘”或者“上冷热归档”，却忽略了 InnoDB 自带的行格式与压缩能力就能先挤掉一半水分。

要判断一张大表该不该压缩、用哪种行格式压缩，得先弄清楚 InnoDB 在数据页（默认 16 KB）里到底是怎么摆放变长字段的。

### 1.1 四种行格式演进与差异

MySQL 5.7 之后默认行格式已经是 `DYNAMIC`，但如果你是从老库一路升级上来的，库里很可能还躺着一批 `COMPACT` 甚至 `REDUNDANT` 的历史表。

我把线上最常碰到的四种行格式差异整理成一张对照表，排查老库时可以直接拿来对照。

| 行格式 | 默认版本 | 大字段溢出策略 | 单行索引前缀上限 | 压缩能力 |
| :--- | :--- | :--- | :--- | :--- |
| `REDUNDANT` | 5.0 之前 | 页内留 768 字节前缀 + 20 字节指针 | 767 字节 | 不支持 |
| `COMPACT` | 5.1 ～ 5.6 | 页内留 768 字节前缀 + 20 字节指针 | 767 字节 | 不支持 |
| `DYNAMIC` | 5.7 ～ 8.0 | 完全外置，页内仅留 20 字节指针 | 3072 字节 | 仅支持透明页压缩 |
| `COMPRESSED` | 需显式指定 | 完全外置 + zlib 整页压缩 | 3072 字节 | 原生页压缩（KEY_BLOCK_SIZE） |

从这张表就能看出一件关键事实：`COMPACT` 一行只要有两个 `TEXT`/`BLOB` 大字段，就会把 1,500 多字节死死占在主键页里，导致 B+ 树每一页能放的行数暴跌、树高变深。

而 `DYNAMIC` 把溢出的大字段整块移到溢出页，主索引页紧凑得多；`COMPRESSED` 则在此基础上，再按 `KEY_BLOCK_SIZE` 把整个 16 KB 逻辑页压进更小的物理页里。

### 1.2 页溢出机制与空间放大

光看文字很难直观感受到 768 字节前缀和整页压缩的差别，下面这张示意图对比了同一条含 8 KB JSON 字段的记录在三种格式下的落盘布局。

```mermaid
flowchart LR
    subgraph C["COMPACT (16KB 页)"]
      C1["主记录头 + 索引列"] --> C2["768B JSON 前缀"] --> C3["20B 指针 -> 溢出页"]
    end
    subgraph D["DYNAMIC (16KB 页)"]
      D1["主记录头 + 索引列"] --> D2["20B 指针 -> 整块溢出页"]
    end
    subgraph P["COMPRESSED (KEY_BLOCK_SIZE=8)"]
      P1["zlib 压缩数据区"] --> P2["未压缩修改日志区"] --> P3["落盘 8KB 物理页"]
    end
```

`COMPRESSED` 的物理页里并不是全放压缩数据，它还专门留了一小段 `modification log`（修改日志）区，用来暂存对这页的新增和更新，攒满了再触发一次整页重压（`recompress`）。

这个设计解释了为什么**高频随机写的小表千万别开压缩**：修改日志很快塞满，CPU 就会反复把 8 KB 的页解压、合并、再压缩，写性能掉得非常厉害。

## 二、快速盘点线上大表与压缩收益

动手改表之前，千万不要拍脑袋挑最大的表就开压。如果大表里面存的是已经压过的图片、PDF、AES 密文或高熵 UUID，强行开启 `COMPRESSED` 不仅省不了空间，还会白白搭上大量 CPU。

### 2.1 查出行格式与空洞占比

我每次接手一个存储告警库，第一条执行的 SQL 一定是盘点 `TOP 20` 大表的数据量、索引量、碎片空洞（`DATA_FREE`）以及当前真实行格式。

```sql
SELECT
  t.TABLE_SCHEMA,
  t.TABLE_NAME,
  t.ROW_FORMAT,
  ROUND((t.DATA_LENGTH + t.INDEX_LENGTH) / 1024 / 1024 / 1024, 2) AS total_gb,
  ROUND(t.DATA_LENGTH / 1024 / 1024 / 1024, 2) AS data_gb,
  ROUND(t.INDEX_LENGTH / 1024 / 1024 / 1024, 2) AS idx_gb,
  ROUND(t.DATA_FREE / 1024 / 1024, 1) AS free_mb,
  t.CREATE_OPTIONS
FROM information_schema.TABLES t
WHERE t.TABLE_SCHEMA NOT IN ('mysql', 'sys', 'information_schema', 'performance_schema')
ORDER BY (t.DATA_LENGTH + t.INDEX_LENGTH) DESC
LIMIT 20;
```

跑完之后先看 `free_mb`：如果一张 200 GB 的表 `free_mb` 占了 90 GB，说明它主要是频繁 `DELETE` 留下的碎片空洞，压根不用改压缩，一次在线整理就能吐回近百 GB 空间。

确认是真实有效数据偏大之后，再去看它的字段分布和内容重复度。

### 2.2 哪些字段真正值得压缩

不是所有大字段都适合压缩，我按线上实测经验把常见内容分成五类，决定“压不压、在哪一层压”。

| 字段内容特征 | 典型业务场景 | zlib 实测压缩比 | 推荐方案 |
| :--- | :--- | :--- | :--- |
| 重复键名 JSON / XML | 审核快照、接口报文日志 | 4.5 : 1 ～ 8 : 1 | 压缩收益极高，首选行/页压缩或应用层压缩 |
| 中文长文本 / 富文本 | 工单详情、操作说明、公告 | 2.5 : 1 ～ 4 : 1 | 适合 `COMPRESSED(8K)` 或透明页压缩 |
| 英文日志 / SQL 文本 | 审计追踪、慢查询归档 | 3.0 : 1 ～ 5 : 1 | 适合归档压缩，读写比低收益巨大 |
| 紧凑数值 / 定长状态码 | 订单主表、库存流水表 | 1.1 : 1 ～ 1.4 : 1 | 保持 `DYNAMIC`，压缩收益不抵 CPU 损耗 |
| 加密串 / Base64 图片 | 证件缩略图、密文凭证 | 1.0 : 1（甚至膨胀） | 严禁压缩，图片应迁入对象存储 |

如果一张表里有 80% 的空间都集中在一个不参与 `WHERE` 过滤的 `snapshot_json` 字段上，那你既可以考虑表级 `COMPRESSED`，也可以考虑只对这一个列做应用层 Zstd 压缩。

### 2.3 用采样脚本预估压缩比

在做任何 DDL 演练之前，我习惯写一段轻量 Python 脚本从只读从库抽样 2,000 行大字段，直接用 `zlib` 测一下真实压缩率和耗时，避免盲目折腾几个小时结果只省了 8%。

```python
import time, zlib, pymysql

conn = pymysql.connect(host="ro-db.local", user="reader", password="***", db="audit")
with conn.cursor() as cur:
    cur.execute("SELECT snapshot_json FROM audit_snapshot ORDER BY id DESC LIMIT 2000")
    rows = [r[0].encode("utf-8") for r in cur.fetchall() if r[0]]

raw_total = sum(len(r) for r in rows)
for level in (1, 6, 9):
    t0 = time.perf_counter()
    comp_total = sum(len(zlib.compress(r, level)) for r in rows)
    cost_ms = (time.perf_counter() - t0) * 1000
    ratio = raw_total / comp_total if comp_total else 0
    print(f"level={level} raw={raw_total/1024:.1f}KB comp={comp_total/1024:.1f}KB ratio={ratio:.2f}x cost={cost_ms:.1f}ms")
```

这里顺带测了 `level=1`、`6`、`9` 三个档位，因为 MySQL 的 `innodb_compression_level` 默认值是 `6`。

线上经验表明，`level=6` 往往是性价比拐点：从 `6` 调到 `9`，CPU 耗时可能翻倍，但压缩比往往只多赚 3%～5%，完全不划算。

## 三、动态与压缩行格式实测对比

纸上谈兵不如跑一组同构数据压测。我用生产脱敏的 1,000 万行审核快照表（每行含 1 条 1.8 KB 左右的重复键 JSON 与 6 个普通索引列）在 `8C32G` NVMe 节点上跑了四组对比。

### 3.1 测试环境与基准数据表

测试环境为 MySQL 8.0.36，`innodb_buffer_pool_size=16G`，`innodb_page_size=16K`，测试表结构刻意保留了业务真实的联合索引与 `LONGTEXT`/`JSON` 混合字段。

```sql
CREATE TABLE audit_snapshot_cmp (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
  biz_no VARCHAR(32) NOT NULL,
  user_id BIGINT UNSIGNED NOT NULL,
  status TINYINT NOT NULL DEFAULT 0,
  snapshot_json TEXT NOT NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  KEY idx_biz_no (biz_no),
  KEY idx_user_created (user_id, created_at)
) ENGINE=InnoDB
  DEFAULT CHARSET=utf8mb4
  ROW_FORMAT=COMPRESSED
  KEY_BLOCK_SIZE=8;
```

特别注意一点：使用 `ROW_FORMAT=COMPRESSED` 必须依赖独立表空间（`innodb_file_per_table=1`，MySQL 5.6+ 默认已开启），系统共享表空间不支持指定 `KEY_BLOCK_SIZE`。

### 3.2 空间与耗时四组对比数据

在同一套 1,000 万行数据集上灌入并执行“80% 读 + 20% 写”混合压测 15 分钟，得到以下实测数据。

| 方案配置 | 磁盘占用（.ibd） | 节省比例 | 混合 QPS | P99 延迟 | 平均 CPU |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `DYNAMIC`（基准） | 24.8 GB | 0% | 6,420 | 9.2 ms | 31% |
| `COMPRESSED`（KBS=8） | 12.6 GB | 49.2% | 5,180 | 14.6 ms | 52% |
| `COMPRESSED`（KBS=4） | 7.9 GB | 68.1% | 3,150 | 32.8 ms | 76% |
| 透明页压缩（`zlib`） | 8.4 GB | 66.1% | 5,410 | 13.4 ms | 46% |

这组数字非常有代表性：如果你不加区分地把线上核心业务表改成 `KEY_BLOCK_SIZE=4`，虽然磁盘空间直接省掉近 70%，但 CPU 飙升到 76%，P99 延迟直接恶化到基准的 3.5 倍。

反过来看，`COMPRESSED` 配 `KEY_BLOCK_SIZE=8` 在省空间（近一半）和稳性能之间取得了不错的平衡，而**透明页压缩（`COMPRESSION='zlib'`）**在支持打洞的现代文件系统上甚至更香。

### 3.3 为什么别盲选四千字节

很多同学以为 `KEY_BLOCK_SIZE` 设得越小压缩越狠，其实它是一把双刃剑，一旦 16 KB 的逻辑页压缩后塞不进 4 KB 的物理页，InnoDB 就会被迫触发 `page split`（页分裂）并反复重写压缩。

这种现象在指标上表现为 `compress_ops_ok / compress_ops` 成功率大幅跌落（低于 85% 就要高度警惕）。一旦陷入“压缩失败 → 拆页 → 再压 → 再拆”的死循环，磁盘 I/O 和 CPU 会同时炸锅。

所以我的铁律是：**原生行压缩起步一律先试 `KEY_BLOCK_SIZE=8`**，只有确认是几乎纯只读的冷归档表，且采样压缩比超过 4.5:1 时，才考虑下探到 `4`。

## 四、透明页压缩与列级压缩选型

在 MySQL 5.7+ 的生产环境下，原生 `COMPRESSED` 行格式已经不是唯一解法，甚至经常不是最优解法。现在我更多会优先评估“透明页压缩”和“应用层列级压缩”。

### 4.1 透明页压缩的原理前提

透明页压缩（Transparent Page Compression）依赖操作系统的稀疏文件与 `fallocate` 打洞机制（Linux ext4 / XFS 均支持）。MySQL 写入时把 16 KB 页压成比如 5 KB，然后通知文件系统把剩余 11 KB 的空洞还给磁盘。

```sql
ALTER TABLE audit_snapshot_log
  ENGINE=InnoDB,
  ROW_FORMAT=DYNAMIC,
  COMPRESSION='zlib';

OPTIMIZE TABLE audit_snapshot_log;

SELECT NAME, FILE_SIZE, ALLOCATED_SIZE,
       ROUND(1 - ALLOCATED_SIZE / FILE_SIZE, 3) AS saved_ratio
FROM information_schema.INNODB_TABLESPACES
WHERE NAME LIKE '%audit_snapshot_log%';
```

看这里的一个经典陷阱：`ALTER TABLE ... COMPRESSION='zlib'` 只是修改了元数据属性，不会自动重写已有历史数据页，必须再配合 `OPTIMIZE TABLE` 重建，历史数据才会真正被打洞压缩。

而且校验省空间不能再用 `ls -lh`（它显示的是逻辑 `FILE_SIZE`），必须用 `du -sh` 或者查 `INNODB_TABLESPACES.ALLOCATED_SIZE` 才能看到真实落盘占用。

### 4.2 应用层压缩的权衡取舍

如果表里只有一两个超大 `TEXT` / `JSON` 列（比如 95% 的空间都在 `detail_json`），而且业务几乎从不按该字段做 SQL 模糊搜索，那在应用层直接用 `zstd` 压缩后存成 `MEDIUMBLOB` 往往比数据库层压缩更彻底。

这样做最大好处是**把压缩 CPU 算力从昂贵且难水平扩展的数据库主库，卸载到廉价的业务无状态容器上**，连内网传输带宽和 Binlog 体积也一起省掉了。

```json
{
  "table": "audit_snapshot",
  "target_column": "snapshot_json",
  "storage_type": "MEDIUMBLOB",
  "codec": "zstd",
  "level": 3,
  "min_compress_bytes": 512,
  "fallback_prefix": "ZST1:",
  "dual_read_legacy": true
}
```

建议像上面配置一样保留一个版本魔数前缀（如 `ZST1:`）和 `min_compress_bytes` 阈值：短文本不压避免倒亏，读取端先识别魔数再决定解压，后续平滑切换压缩算法或做双读灰度都极其轻松。

### 4.3 三种压缩路线适用边界

最后把三种路线放在一起对比，项目评审时可以直接按业务特征对号入座。

| 对比维度 | 行压缩（`COMPRESSED`） | 透明页压缩（`COMPRESSION`） | 应用层列压缩（`zstd`） |
| :--- | :--- | :--- | :--- |
| 业务代码改造 | 零改造 | 零改造 | 中（需读写加解密/编解码层） |
| 压缩算力位置 | MySQL 节点 | MySQL 节点 | 无状态业务容器（可横扩） |
| Binlog 与备份体积 | 无缩减（明文记录） | 无缩减（物理文件需留意打洞） | 同步大幅缩减（极省网络与备份） |
| SQL 字段检索能力 | 完整支持 | 完整支持 | 仅支持精确哈希或外置索引 |
| 迁移与备份坑点 | 高写下易页分裂 | 需确认备份工具与文件系统支持打洞 | 跨语言排查需解压工具 |
| 最推荐适用场景 | 中小归档表、老版本 MySQL | 现代 Linux + NVMe 大表原位减容 | 超大 JSON/快照且无 SQL 过滤 |

可以看到，如果业务允许少量改代码，**“应用层列压缩 + `DYNAMIC` 行格式”**其实是综合成本最低的终极方案，连主从延迟和 Binlog 磁盘占用都能一并治好。

## 五、内存缓冲池与写放大调优参数

数据库压缩不是打开一个开关就完事了，尤其是原生 `COMPRESSED` 表，如果没看懂它的双缓冲机制，线上极易出现“磁盘省下来了，缓冲池却变相缩水一半”的反常现象。

### 5.1 压缩页双缓冲机制解析

对于 `COMPRESSED` 表，InnoDB 的 Buffer Pool 里可能同时存在两份数据：一份是磁盘上读进来的 **8 KB 压缩页**，另一份是为了加速 SQL 访问而解压出来的 **16 KB 非压缩页**。

也就是说，如果热点数据读频率极高，你的缓冲池实际有效容量不仅没变大，反而可能比 `DYNAMIC` 时更紧张。当内存吃紧时，InnoDB 会在解压页和压缩页之间频繁驱逐、重新解压，CPU 曲线就会像锯齿一样剧烈抖动。

相比之下，透明页压缩只在磁盘 I/O 边界做加解压，Buffer Pool 里始终只放 1 份正常的 16 KB 非压缩页，内存利用率反而更健康。

### 5.2 关键内核参数配置模板

如果你决定在生产库启用原生 `COMPRESSED` 行格式，下面这组 `[mysqld]` 基线参数是我压测后固定保留下来的，专门用来抑制失败重压和缓冲抖动。

```text
[mysqld]
# 确保独立表空间与默认动态行格式
innodb_file_per_table = 1
innodb_default_row_format = DYNAMIC

# zlib 压缩等级：6 为均衡点，高并发写可尝试降到 4
innodb_compression_level = 6

# 动态失败率自适应填充因子（范围 0~50），减少页分裂
innodb_compression_failure_threshold_pct = 5
innodb_compression_pad_pct_max = 30

# 写入时优先把日志刷到空闲区，减少重压次数
innodb_log_compressed_pages = OFF
```

特别要说明最后一行的 `innodb_log_compressed_pages = OFF`：当表以高写为主且压缩页重压频繁时，关闭它会显著减少 redo log 写入放大。但如果主从实例的 zlib 版本存在差异（极少见），则需要保持默认 `ON` 防止崩溃恢复异常。

### 5.3 压缩失败率与告警指标

上线压缩表后，绝对不能“改完收工”，必须持续盯着 `INFORMATION_SCHEMA.INNODB_CMP` 里的真实压缩耗时和成功率。

```sql
SELECT
  page_size,
  compress_ops,
  compress_ops_ok,
  ROUND(compress_ops_ok / NULLIF(compress_ops, 0) * 100, 2) AS ok_rate_pct,
  compress_time AS comp_sec,
  uncompress_ops,
  uncompress_time AS uncomp_sec
FROM information_schema.INNODB_CMP
WHERE compress_ops > 0 OR uncompress_ops > 0;
```

把这条查询接进 `mysqld_exporter` 的自定义采集或 Prometheus 告警规则，可以提前几天发现性能退化。下面是一条我线上在用的告警规则片段。

```yaml
groups:
  - name: mysql_compression
    rules:
      - alert: InnodbCompressFailRateHigh
        expr: |
          (1 - rate(mysql_info_schema_innodb_cmp_compress_ops_ok[10m])
             / clamp_min(rate(mysql_info_schema_innodb_cmp_compress_ops[10m]), 1)) > 0.15
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "InnoDB 页压缩失败率超过 15%（可能发生严重页分裂）"
```

一旦触发这条告警，通常只有两个原因：`KEY_BLOCK_SIZE` 选得太小，或者业务把随机性极高的字段写进了压缩表。这时先把 `KEY_BLOCK_SIZE` 升一档（如 4→8），或者改回 `DYNAMIC` 止血。

## 六、在线变更行格式与回收表空间

对几百 GB 的生产大表做 `ALTER TABLE` 改行格式，如果直接裸跑原生 SQL，即便 MySQL 8.0 支持部分 INSTANT/INPLACE DDL，改变 `ROW_FORMAT` 依然需要重建整张表并拷贝全部数据，过程中还可能撞上元数据锁（MDL）堵塞。

### 6.1 锁表风险与在线变更工具

超过 10 GB 的核心表变更行格式，我一律使用 `pt-online-schema-change`（或者 `gh-ost`）走影子表 + 增量追平 + 原子切换流程，确保业务写入全程无长阻塞。

执行前必须先确认磁盘剩余空间至少大于**“新压缩表预估大小 + 20 GB 安全缓冲”**，否则影子表写到一半把磁盘塞爆，整库直接只读。

```bash
# 1. 使用 pt-osc 在线把大表切换到 COMPRESSED (KBS=8)
pt-online-schema-change \
  --alter "ROW_FORMAT=COMPRESSED KEY_BLOCK_SIZE=8" \
  --max-load "Threads_running=40" \
  --critical-load "Threads_running=80" \
  --chunk-time 0.5 \
  --execute \
  D=audit,t=audit_snapshot

# 2. 若走透明页压缩，核验真实物理占用（勿只看 ls -lh）
du -sh /var/lib/mysql/audit/audit_snapshot.ibd
ls -lh /var/lib/mysql/audit/audit_snapshot.ibd

# 3. 确认旧影子表已清理后，再复核表空间元数据
df -h /var/lib/mysql
```

如果主库磁盘空间已经超过 85%，连一份压缩后的影子表都放不下，千万不要硬跑原地变更。应该先在空间充足的新从库上完成重建和压缩，验证一致后再做主从切换（Switchover）。

### 6.2 变更前后的磁盘验证流程

变更完成后，不要光盯着 `df -h` 傻乐，一定要同步核对三组数字：一是总行数是否与原表一致（含 `pt-table-checksum` 抽样核对），二是 `du -sh` 真实磁盘占用下降了多少，三是业务高峰期主从延迟是否仍稳定在 1 秒以内。

我每次变更还会把旧的 `_old` 表（如果用了 `--no-drop-old-table`）保留 2 小时观察，确认慢查询和 CPU 都健康后再手动 `DROP` 彻底释放空间。

### 6.3 大字段外置与归档方案

当单表超过 500 GB 之后，单纯靠行格式压缩往往只能帮我们再争取 1～2 年的缓冲期。更彻底的治理是把冷数据按季度或按月迁到 ClickHouse / 对象存储（如 OSS、S3 的 Parquet 格式），在线 MySQL 热表只保留最近 90 天或 180 天。

很多时候，“先压缩把告警压下去 + 再推进冷热归档”是最稳的组合拳：前者见效快、零业务侵入，后者才是治本的长期架构。

## 七、压缩落地六个高频坑与解法

下面是我在十多次大表压缩实战里踩过的六个高频坑，几乎每一个都曾在测试或线上制造过惊吓。

| 编号 | 典型现象 | 根因定位 | 推荐解法 |
| :--- | :--- | :--- | :--- |
| 1 | 压缩后 `ls -lh` 体积没变化 | 透明页压缩产生稀疏文件，显示的是逻辑大小 | 使用 `du -sh` 或查 `INNODB_TABLESPACES.ALLOCATED_SIZE` |
| 2 | 执行 `ALTER` 后空间纹丝不动 | 只改了 `COMPRESSION='zlib'` 元数据未重建历史页 | 必须跟进 `OPTIMIZE TABLE` 或走 `pt-osc` 重建 |
| 3 | CPU 飙升且写入 P99 翻三倍 | 盲选 `KEY_BLOCK_SIZE=4` 引发频繁重压与页分裂 | 起步一律用 `8`，监测失败率超过 15% 立刻升档或回退 |
| 4 | 备份恢复后体积突然膨胀几倍 | `cp` 或老备份工具未保持稀疏文件打洞特性 | 核验备份链路参数（如 `rsync --sparse`）或用应用层压缩 |
| 5 | 内存命中率下跌、IO 变多 | `COMPRESSED` 双缓冲同时存压缩页与解压页 | 评估适当扩容 Buffer Pool，或优先采用透明页压缩 |
| 6 | 大表原地变更直接把盘写满 | 没预留影子表空间且未关注 `innodb_file_per_table` | 磁盘 > 85% 改走从库重建切换，执行前核算安全余量 |

这里面第 4 条最容易在灾备演练时暴雷：平常用透明页压缩省得特别开心，结果真到物理迁移或恢复那一天，老工具把所有空洞全填成零写入新盘，瞬间爆盘。

## 八、上线前检查清单与回滚方案

如果你打算本周就给线上大表做行格式优化或压缩改造，请务必把下面这份 8 项检查表过一遍。

| 序号 | 检查项 | 验收动作 | 合格标准 |
| :--- | :--- | :--- | :--- |
| 1 | 碎片空洞排查 | 查 `information_schema.TABLES` 的 `DATA_FREE` | 确认不是单纯 `DELETE` 碎片导致虚胖 |
| 2 | 真实压缩比采样 | 抽样 2,000 行运行 `zlib` 脚本预估 | 压缩比 ≥ 2.0:1 再立项推进 |
| 3 | 独立表空间确认 | 检查 `SHOW VARIABLES LIKE 'innodb_file_per_table'` | 必须为 `ON` |
| 4 | 写入频率与负载评估 | 核对目标表读写比及高峰 QPS | 非超高随机写核心交易热表 |
| 5 | 磁盘与备库余量 | 核算 `df -h` 与影子表预估大小 | 剩余空间 ≥ 新表预估 + 20 GB |
| 6 | 在线工具与限速 | 配置 `pt-osc` 或 `gh-ost` 负载熔断阈值 | 低峰期先在从库或影子环境演练 |
| 7 | 监控指标就绪 | 接入 `INNODB_CMP` 失败率与耗时采集 | 成功率告警阈值（≥ 85%）已生效 |
| 8 | 快速回滚预案 | 保留原行格式 DDL 与 `--no-drop-old-table` 策略 | 发现 CPU/延迟异常能按表快速切回 |

最后补一条个人经验：压缩优化本质是用**可控的 CPU 算力**去换**稀缺的 SSD 空间与 I/O 带宽**。动手之前先用采样脚本算出账，动手之后盯紧压缩成功率，这套组合拳就能帮你稳稳榨出大表里一半以上的冗余空间。
