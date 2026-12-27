# MySQL InnoDB 自增主键实战：自增锁模式、空洞与号段耗尽

> 去年某个周日凌晨两点，我们的核心账务流水表突然开始大面积报 `Duplicate entry '2147483647' for key 'PRIMARY'`，整个结算队列瞬间堵死。
> 让人哭笑不得的是，那张表实际只有 1.4 亿行数据，离 `INT` 上限 21 亿还差得远，真正把它推到悬崖边的是几百万次批量回滚和 `REPLACE INTO` 制造的自增空洞。
> 这篇文章从一次真实的撞顶事故出发，把 InnoDB 自增锁三种模式、空洞产生机制、多主步长陷阱和无损扩容方案完整梳理一遍。

## 一、自增主键逼近上限的深夜告警

很多人觉得数据库主键只要设了 `AUTO_INCREMENT`，就属于“建完表再也不用管”的基础设施。我自己早期也是这个心态，总觉得 21 亿行对于中小规模业务来说像个天文数字。

直到那次凌晨事故把值班群彻底炸醒，我们才意识到：自增 ID 增长速度从来不等于表里真实存活的行数。一旦表设计时偷懒用了有符号 `INT`，在高并发写入和频繁异常回滚面前，撞顶只是时间问题。

### 1.1 订单流水表撞顶的故障现场

出事的那张表建于四年前，当时业务日增只有几万条，前任同学顺手写了 `id INT NOT NULL AUTO_INCREMENT PRIMARY KEY`。后来我们接了渠道对账和定时重跑任务，单日尝试写入量飙到了千万级。

故障爆发时，监控图上 QPS 断崖下跌，错误日志清一色报主键冲突。最诡异的是，业务代码里明明没指定 `id`，为什么会报 `2147483647` 重复？

答案其实很简单：InnoDB 的有符号 `INT` 最大值就是 `2147483647`。当自增计数器触顶后，计数器会牢牢卡死在这个最大值上，此后每一次不带 `id` 的 `INSERT` 都会再次尝试分配 `2147483647`，最终全部撞上主键冲突。

### 1.2 为何数据不多却提前耗尽

那张表真实只有 1.4 亿行，为什么自增 ID 却消耗掉了整整 21 亿？我们顺着 binlog 抽样排查了一天，找到了三个元凶。

第一是上游任务每天会执行大量 `INSERT IGNORE` 和 `INSERT ... ON DUPLICATE KEY UPDATE` 去重写入。即便数据最终只是更新或跳过，InnoDB 在执行前依然会预先申请并消耗自增值。

第二是历史上的某个批量同步任务，一次 `INSERT ... SELECT` 会触发 InnoDB 的倍增预分配策略，直接浪费掉成批未使用的 ID 号段。第三则是多轮数据清洗删除了上亿条冷数据，但删除行永远不会把 ID 退回计数器。

下面这张表是 MySQL 常见整数主键类型的真实容量上限，建新表时我强烈建议默认直接上 `BIGINT UNSIGNED`。

| 字段类型 | 字节数 | 有符号最大值 | 无符号最大值 | 1 万 QPS 耗尽耗时（无符号） |
| --- | --- | --- | --- | --- |
| `TINYINT` | 1 | 127 | 255 | 不到 1 秒 |
| `SMALLINT` | 2 | 32,767 | 65,535 | 约 6.5 秒 |
| `MEDIUMINT` | 3 | 8,388,607 | 16,777,215 | 约 28 分钟 |
| `INT` | 4 | 2,147,483,647 | 4,294,967,295 | 约 5 天 |
| `BIGINT` | 8 | 9.22 × 10^18 | 1.84 × 10^19 | 约 5800 万年 |

千万别为了省那 4 个字节去用 `INT`。哪怕你对这张表的未来行数再乐观，一个有 bug 的死循环重试脚本，一个周末就能把 21 亿的 `INT` 号段彻底烧穿。

### 1.3 自增值的持久化演进机制

在 MySQL 5.7 及更早版本中，InnoDB 自增值只保存在内存里。每当实例重启，InnoDB 都会执行一次 `SELECT MAX(ai_col) FROM t FOR UPDATE` 来重新初始化计数器。

这带来了一个经典隐患：如果删掉了尾部最大的几条记录后重启，旧 ID 会被重新复用，一旦外部系统或归档库曾引用过这些 ID，就会出现数据串号。

到了 MySQL 8.0，InnoDB 把每次自增值的变更都写入了 redo log，并同步在检查点写入系统表空间持久化。重启后即使删过尾部数据，自增值也会严格延续重启前的进度，不再倒退回填。

```mermaid
flowchart TD
    A[收到 INSERT 语句] --> B{是否批量/未知行数插入?}
    B -- 否: Simple insert --> C[获取轻量互斥锁分配1个ID]
    B -- 是: Bulk insert --> D{innodb_autoinc_lock_mode}
    D -- 模式0: 传统 --> E[表级AUTO-INC锁 持至语句结束]
    D -- 模式1: 连续 --> F[已知行数用轻量锁<br/>未知行数用表级锁]
    D -- 模式2: 交错 --> G[全程轻量锁 按需倍增预分配]
    C --> H[MySQL 8.0 写入 redo log 持久化]
    E --> H
    F --> H
    G --> H
    H --> I[事务提交或回滚 均不退还已分配ID]
```

理解这张流程图，后面无论是排查锁等待还是解释空洞，都能做到心中有数。

## 二、三种自增锁模式与主从复制权衡

只要业务并发稍微上来一点，`innodb_autoinc_lock_mode` 就是必须搞懂的核心参数。它直接决定了 InnoDB 在插入数据时是锁整张表，还是只抢一把极短时间的内存互斥锁。

### 2.1 三种模式的加锁时机对比

MySQL 官方定义了 `0`、`1`、`2` 三种模式。很多从老版本升级上来的 DBA 容易忽略默认值的变化：MySQL 5.7 默认是 `1`（连续模式），而 MySQL 8.0 默认已经切换为 `2`（交错模式）。

先看三种模式的核心差异，这张表在性能评审和参数变更时非常实用。

| 锁模式 | 参数值 | 加锁方式 | 单条插入并发 | 批量插入 ID 连续 | Binlog 格式要求 |
| --- | --- | --- | --- | --- | --- |
| 传统模式 | `0` | 表级 `AUTO-INC` 锁，语句结束释放 | 差 | 是 | 兼容 Statement |
| 连续模式 | `1` | 简单插入用轻量锁，未知行数用表级锁 | 好 | 单语句内连续 | 兼容 Statement |
| 交错模式 | `2` | 全程轻量互斥锁，不加表级锁 | 极好 | 否（可能交错） | 必须为 `ROW` |

这里要特别区分“表级 `AUTO-INC` 锁”和普通事务锁：即使在模式 `0` 下，这把锁也只持有到**当前 SQL 语句结束**，而不是整个事务结束。即便如此，在一条慢 `INSERT ... SELECT` 运行的 10 秒内，其他所有并发插入依然会被堵死。

### 2.2 并发吞吐与Binlog安全性

为什么 MySQL 8.0 敢大胆把默认值改成模式 `2`？答案在于 Binlog 默认格式也同步全面转向了 `ROW`。

在早年的 Statement 基于语句复制模式下，如果允许两个批量插入交错分配 ID，主库和备库执行顺序稍有不同，就会导致主从同一行数据的自增主键完全不一致，引发灾难性的数据错乱。

而在 `ROW` 格式下，Binlog 直接记录每行修改后的真实 `id` 值，备库照抄即可，根本不依赖自增锁来保证顺序。这样就彻底释放了模式 `2` 的并发潜力。

### 2.3 混合模式下的生产调优

如果你的线上实例已经升级到 MySQL 8.0 且确认 `binlog_format = ROW`，直接使用 `innodb_autoinc_lock_mode = 2` 是最优解。即便偶尔有需要把历史表导入目标表的 `INSERT ... SELECT` 任务，也不会阻塞前台用户的正常下单写入。

下面是一个生产级配置文件的参数节选，我把和自增锁、持久化以及主从安全相关的几项放在了一起：

```yaml
# my.cnf 关键参数（Kubernetes ConfigMap / 配置片段）
mysqld:
  binlog_format: ROW
  binlog_row_image: FULL
  innodb_autoinc_lock_mode: 2
  innodb_lock_wait_timeout: 10
  gtid_mode: "ON"
  enforce_gtid_consistency: "ON"
  # 单实例请保持默认 1，多主双写再显式调整
  auto_increment_increment: 1
  auto_increment_offset: 1
```

注意 `innodb_autoinc_lock_mode` 是一个**只读静态参数**，不支持 `SET GLOBAL` 在线热改，变更必须重启 mysqld 实例。因此新集群初始化时务必一次性配对。

## 三、自增空洞的五类常见产生根因

在排查问题时，经常有开发同学问我：“为什么刚插了几条数据，ID 就从 10 直接跳到了 15？是不是数据库出 bug 了？”其实 MySQL 的自增机制从来不承诺绝对连续，它只承诺**单调递增与唯一性**。

### 3.1 事务回滚与唯一键冲突

第一类空洞来自事务回滚。InnoDB 一旦把 ID 分配给了某个事务，就不会在回滚时把 ID 塞回计数器。这是因为高并发下如果回退计数器，可能会让另一个已经拿到更高 ID 的并发事务产生顺序混乱或锁死。

第二类空洞来自唯一键冲突与 `INSERT IGNORE`。哪怕一条 SQL 因业务唯一索引重复而报错失败，或者因为 `ON DUPLICATE KEY UPDATE` 转去执行了更新分支，它申请到的自增值通常也已经被“消费”掉了。

如果业务里有定时脚本每秒扫一批数据做 `INSERT ... ON DUPLICATE KEY UPDATE` 实现“有则更新、无则插入”，且 99% 的数据都是已存在的老记录，那么你每天都在以百倍于真实增量的速度浪费自增号段。

### 3.2 批量插入的倍增申请机制

第三类空洞最隐蔽，也最容易把 `INT` 表迅速打爆，那就是 `INSERT ... SELECT` 等未知行数批量插入时的 **2 倍递进预分配策略**。

InnoDB 在执行未知行数的批量插入时，为了避免频繁争抢锁，第一次只申请 1 个 ID，不够用时申请 2 个，再不够申请 4 个、8 个、16 个……呈 2 的幂次倍增。语句执行完毕后，最后一次没用完的预留 ID 会直接丢弃，留下大段空洞。

我们可以用一段极短的 SQL 亲眼复现这几种空洞：

```sql
CREATE TABLE demo_gap (
  id BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  uk VARCHAR(32) NOT NULL UNIQUE
) ENGINE=InnoDB;

INSERT INTO demo_gap(uk) VALUES ('a');         -- 分配 id=1
INSERT INTO demo_gap(uk) VALUES ('a');         -- 唯一键冲突，浪费 id=2
BEGIN;
INSERT INTO demo_gap(uk) VALUES ('b');         -- 分配 id=3
ROLLBACK;                                      -- 回滚，浪费 id=3
INSERT INTO demo_gap(uk) VALUES ('c');         -- 实际拿到 id=4
SELECT * FROM demo_gap;
```

此外还有两类常见空洞：第四类是人为 `DELETE` 历史记录或 `TRUNCATE` 之外的批量清理；第五类则是手动显式指定了某个更大的 `id` 插入，直接把表的 `AUTO_INCREMENT` 水位线拉高。

### 3.3 切勿强行追求连续编号

在财务发票号、合同编号、取餐排队号等强业务连续性场景下，**绝对不要直接拿数据库自增主键充当业务编号**。

正确的架构是让 `id` 退居纯技术代理主键，业务连续编号单独建一张发号表，配合悲观锁 `SELECT ... FOR UPDATE` 或按日期分桶的独立序列化服务去生成。强行把自增主键设成模式 `0` 并在业务层做回填，只会同时毁掉并发性能和系统稳定性。

## 四、步长与偏移参数的多主防冲突

在双主热备、多地多活或者单元化架构里，大家最爱用的零改造防冲突方案就是调整 `auto_increment_increment`（步长）和 `auto_increment_offset`（起始偏移）。这招简单有效，但隐藏着扩容陷阱。

### 4.1 步长和偏移的计算公式

在双机房互为主从的部署里，假设机房 A 设置 `increment=2, offset=1`，那么 A 库永远只产生奇数 `1, 3, 5, 7...`；机房 B 设置 `increment=2, offset=2`，则只产生偶数 `2, 4, 6, 8...`。

公式也很直观：当表当前最大值为 `M` 时，下一次分配的值并不是简单的 `M + increment`，而是大于 `M` 且满足 `(x - offset) % increment == 0` 的最小整数。

```sql
-- 在节点 A 上配置（奇数序列）
SET GLOBAL auto_increment_increment = 2;
SET GLOBAL auto_increment_offset = 1;
-- 别忘了同步写入 my.cnf，否则重启失效

-- 验证当前会话可见值（修改 GLOBAL 后需新建连接生效）
SHOW VARIABLES LIKE 'auto_inc%';
```

这里有个小坑：修改 `GLOBAL` 变量后，**已经建立的连接池老连接不会自动生效**，必须重启应用连接池或重连数据库，否则老连接还会按旧步长继续发号，瞬间撞出主键冲突。

### 4.2 扩容时的号段迁移风险

双主变成三主或者五主时，调整步长会变得非常棘手。比如原本两台节点用步长 `2`，如果在线直接改成 `3`，正在同步的延迟事务就可能在新旧步长交界处产生碰撞。

因此我给团队定的规范是：如果规划上未来可能会扩到最多 N 个独立写入节点，**从建库第一天就直接把 `auto_increment_increment` 设为更大的预留值（比如 `10` 或 `16`）**，各节点按 `offset = 1, 2, 3...` 依次领取。哪怕当前只用两个节点，留出的空隙在 `BIGINT UNSIGNED` 下也毫无压力。

### 4.3 批量插入与步长叠加效应

很多人没注意到的是：当 `auto_increment_increment` 设为 `10` 之后，每一次普通写入和批量插入消耗 ID 范围的速度也会同步放大 **10 倍**。

如果这张表恰好还用了有符号 `INT`，本来能撑 21 亿次的计数器，实际上只够插 2.1 亿次就撞顶了。所以**凡是启用了多主步长的集群，所有核心表一律禁止使用 `INT` 主键，必须从一开始就使用 `BIGINT UNSIGNED`**。

## 五、主键耗尽的紧急止血与扩容方案

发现某张表自增主键快耗尽时，千万别等到真的报 `2147483647` 才手忙脚乱。把被动救火变成主动巡检，是我经历了那次凌晨事故后最重要的收获。

### 5.1 水位巡检与剩余天数预估

我每周都会在全量业务库里跑一遍 `information_schema` 巡检脚本，找出所有使用了 `TINYINT`/`SMALLINT`/`MEDIUMINT`/`INT` 作为自增主键且使用率超过 **30%** 的表。

```sql
SELECT
  t.TABLE_SCHEMA, t.TABLE_NAME, c.COLUMN_TYPE, t.AUTO_INCREMENT,
  CASE
    WHEN c.COLUMN_TYPE LIKE 'int%unsigned%' THEN 4294967295
    WHEN c.COLUMN_TYPE LIKE 'int%' THEN 2147483647
    WHEN c.COLUMN_TYPE LIKE 'mediumint%unsigned%' THEN 16777215
    WHEN c.COLUMN_TYPE LIKE 'mediumint%' THEN 8388607
  END AS max_val,
  ROUND(t.AUTO_INCREMENT / 2147483647 * 100, 2) AS pct_signed_int
FROM information_schema.TABLES t
JOIN information_schema.COLUMNS c
  ON t.TABLE_SCHEMA = c.TABLE_SCHEMA AND t.TABLE_NAME = c.TABLE_NAME
WHERE c.EXTRA LIKE '%auto_increment%'
  AND c.COLUMN_TYPE NOT LIKE 'bigint%'
ORDER BY t.AUTO_INCREMENT DESC LIMIT 20;
```

光看使用率百分比其实还不够准确，真正决定紧急程度的是**剩余可用天数（Runway）**。一张已经用了 60% 但每天只涨 1000 行的老配置表可以慢慢改；而一张只用了 35% 但每天暴涨 3000 万行的流水表，留给你的窗口其实只剩不到 45 天。

### 5.2 INT扩为BIGINT方案

对于只有几百万行以内的小表，直接低峰期 `ALTER TABLE ... MODIFY id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT` 通常几秒就能完成。

但对于数千万乃至上亿行的大表，直接改主键列类型属于**必须重建整张表的阻塞型 DDL**（InnoDB 无法 `ALGORITHM=INSTANT` 或完全无锁 `INPLACE` 地把 4 字节整型扩成 8 字节整型）。线上大表必须走 `gh-ost` 或 `pt-online-schema-change` 在线变更工具。

```bash
# 使用 gh-ost 将亿级表 INT 主键无损扩为 BIGINT UNSIGNED
gh-ost \
  --host=10.0.1.25 --port=3306 --user=ddl_ops --ask-pass \
  --database=finance --table=ledger_flow \
  --alter="MODIFY id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT" \
  --max-load=Threads_running=40 --critical-load=Threads_running=80 \
  --max-lag-millis=1500 --cut-over=default --execute
```

执行前务必先在从库或影子环境演练一遍，并把 `--max-lag-millis` 设成合理的复制延迟保护阈值。切换瞬间会有一把极短的元数据锁（MDL），记得提前确认没有长事务挂着查询该表。

### 5.3 业务侧改造与外键联动

扩表之前最容易漏掉的一步，是检查所有关联子表的引用列和上下游代码：

- 查出所有逻辑外键（如 `ledger_id INT`）以及数据仓库同步任务里的字段定义，同步扩容为 `BIGINT UNSIGNED`。
- Java / Go 后端确保用 `Long` / `int64` 或 `uint64` 承接，防止老代码用 `int32` 接收大 ID 发生静默溢出。
- **前端 JavaScript 避坑**：JS 的 `Number.MAX_SAFE_INTEGER` 只有 `2^53 - 1`（16 位数字）。目前自增 ID 通常远小于这个值，但如果未来结合了雪花 ID，JSON 序列化时一定要转成字符串返回。

如果实在来不及等亿级表扩完就要应急止血，且原表是有符号 `INT`，一个临时止血动作是先把 `INT` 改为 `INT UNSIGNED`，这虽然仍需要重建表，但若已有外部依赖暂不能改类型协议，也能先多争取一倍空间（从 21 亿到 42 亿）。不过从投入产出比看，既然都要走一次 `gh-ost`，**一步到位直接上 `BIGINT UNSIGNED` 永远更划算**。

## 六、聚簇索引视角下的自增性能优势

经常有人提议“干脆别用自增主键了，全换成 UUID 省得操心耗尽”。我并不反对分布式场景用 ID 生成器，但必须先算清楚 InnoDB 聚簇索引的底层账单。

### 6.1 顺序写入与页分裂对比

InnoDB 的数据行直接按主键顺序组织在 B+ 树叶子节点的数据页（默认 16KB）里。自增主键每次新插入的记录都严格追加在当前最右侧的页末尾，一页写满就顺手开辟下一页，磁盘 I/O 与页利用率都接近极限。

如果换成完全无序的 UUIDv4，每次写入都可能落到 B+ 树中间某个已经写满的数据页。InnoDB 必须把那一页拆成两页并搬移一半数据，这就是**页分裂**。不仅写放大严重，还会让大量数据页出现 50%～70% 的随机空洞碎片。

下面是我用 4 种常见主键方案做的综合对比，选型时可以直接对号入座。

| 主键方案 | 存储大小 | B+树写入局部性 | 二级索引体积开销 | 分布式唯一性 | 适用场景 |
| --- | --- | --- | --- | --- | --- |
| 自增 `BIGINT UNSIGNED` | 8 字节 | 极好（纯顺序追加） | 最小 | 需配合步长 | 单库核心业务、首选默认方案 |
| UUIDv4（字符串） | 36 字节 | 极差（随机页分裂） | 膨胀 4.5 倍 | 天然全局唯一 | 仅限极小配置表、外部ID映射 |
| UUIDv7（有序二进制） | 16 字节 | 好（时间戳前缀有序） | 适中（2 倍） | 天然全局唯一 | 跨库归并、暴露给外部防遍历 |
| 雪花算法 `BIGINT` | 8 字节 | 好（整体趋势递增） | 最小 | 全局唯一 | 分库分表、高并发分布式写入 |

### 6.2 二级索引的回表体积代价

很多人忽略了主键宽度对整张表所有二级索引的乘法放大效应。在 InnoDB 里，每个二级索引叶子节点存储的都不是物理地址，而是**主键值本身**。

如果一张 1 亿行的订单表建了 5 个二级索引，把 8 字节的 `BIGINT` 换成 36 字节的 UUID 字符串，光二级索引就会多吃掉超过 **14GB** 的内存与磁盘空间，连带缓冲池（Buffer Pool）命中率也会跟着下降。

### 6.3 替代方案的适用边界

如果你的业务需要防爬虫遍历（例如不想让别人从 `/orders/1001` 猜出总单量），完全不需要牺牲内部主键性能。标准做法是：**内部聚簇主键继续用自增 `BIGINT UNSIGNED`**，另外加一列带唯一索引的 `order_no` 对外暴露（使用雪花 ID、UUIDv7 或加密混淆串）。

这样既保住了 InnoDB 极致的写入与回表效率，又兼顾了业务安全和未来的分库分表扩展性。

## 七、生产监控告警与压测验证实践

与其等故障爆发后复盘，不如用一段轻量脚本把自增水位和锁等待变成日常监控指标。

### 7.1 自动化巡检与采集脚本

下面这段 Python 脚本是我挂在巡检 CronJob 里的简化版，它每天定时采样各表 `AUTO_INCREMENT` 当前值并结合本地历史记录估算剩余天数，一旦发现水位异常立刻推送告警。

```python
import time, pymysql

MAX_MAP = {
    "int": 2_147_483_647,
    "int unsigned": 4_294_967_295,
    "mediumint": 8_388_607,
}

def calc_risk(table: str, col_type: str, cur_id: int, prev_id: int, days: float):
    key = col_type.lower().replace("(10)", "").replace("(11)", "").strip()
    limit = MAX_MAP.get(key)
    if not limit:
        return None
    ratio = cur_id / limit
    daily_rate = max((cur_id - prev_id) / max(days, 0.01), 0)
    runway = (limit - cur_id) / daily_rate if daily_rate > 0 else 99999
    if ratio >= 0.30 or runway <= 90:
        return {"table": table, "ratio": round(ratio, 4), "runway_days": round(runway, 1)}
    return None
```

采集时我特意没有在生产高峰期对业务表做 `SELECT COUNT(*)`，而是直接读元数据表 `information_schema.TABLES` 的 `AUTO_INCREMENT` 列。单库几百张表扫下来耗时通常不到 50 毫秒，对业务零压力。

### 7.2 锁等待指标与慢查询排查

如果是排查并发插入抖动，可以重点观察 `performance_schema.data_locks` 或 `SHOW ENGINE INNODB STATUS` 中是否出现 `TABLE LOCK table ... lock mode AUTO-INC waiting`。

一旦在监控里频繁看到 `AUTO-INC` 等待，先检查三件事：当前 `innodb_autoinc_lock_mode` 是不是误配成了 `0` 或 `1`；是否有超长 `INSERT ... SELECT` 语句没加分批 `LIMIT`；以及有没有把自增表当成了分布式队列在疯狂 `INSERT`/`DELETE`。

告警通道里推送的 JSON 结构体我会强制带上剩余天数和建议变更命令，方便值班同事不用翻文档就知道下一步该做什么。

```json
{
  "alert": "MySQLAutoIncExhaustionRisk",
  "severity": "warning",
  "instance": "prod-fin-mysql-01",
  "table": "finance.ledger_flow",
  "column_type": "int(11)",
  "current_id": 1395864371,
  "usage_ratio": 0.65,
  "daily_growth_avg": 18200000,
  "estimated_runway_days": 41.3,
  "action": "schedule gh-ost widen to BIGINT UNSIGNED"
}
```

### 7.3 批量写入压测的参数对照

在把旧库从模式 `1` 切到模式 `2` 之前，我在同规格测试机（16 核 32G，NVMe SSD）上做过一次对照压测：同时启动 1 个执行 50 万行 `INSERT ... SELECT` 的大任务，外加 32 个并发单行 `INSERT` 线程。

结果非常震撼：在模式 `1` 下，大任务运行的 12 秒内，32 个前台写入线程几乎完全卡死，QPS 跌到接近 `0`，P99 延迟飙升至 **11.8 秒**；切换到模式 `2` 后，前台并发写入基本保持平稳，QPS 维持在 **1.4 万左右**，P99 延迟稳定在 **8 毫秒以内**。

此外，在压测输出里还可以顺便核对一下当前实例与表的自增状态摘要，确保每次变更前后基线清晰可追溯。

```text
[Before] mode=1 | binlog=ROW | bulk_task=12.4s | fg_qps=18    | fg_p99=11820ms
[After ] mode=2 | binlog=ROW | bulk_task=11.9s | fg_qps=14260 | fg_p99=7.8ms
[Check ] SHOW CREATE TABLE ledger_flow -> AUTO_INCREMENT=1395864371
```

## 八、六个高频坑与上线前检查清单

最后把这几年我在 MySQL 自增主键上真实踩过的六个高频坑汇总成一张表，并附上一份建表与变更前都能直接打勾的核对清单。

### 8.1 生产踩过的六个高频坑

| 坑号 | 典型现象 | 真实根因 | 正确修复方案 |
| --- | --- | --- | --- |
| 1 | 只有 1 亿行表却报 `2147483647` 冲突 | 使用了有符号 `INT`，加上去重与回滚空洞耗尽上限 | 建表默认一律 `BIGINT UNSIGNED`；存量用 `gh-ost` 扩容 |
| 2 | 批量导入时前台下单全部卡死 | `innodb_autoinc_lock_mode` 仍为 `0`/`1`，加了表级锁 | 确认 `binlog_format=ROW` 后改用模式 `2`（重启生效） |
| 3 | 高频 `ON DUPLICATE KEY` 飞速吃光号段 | 冲突走更新路径前仍会预先消耗自增值 | 先批量查询过滤已存在记录，或使用 `BIGINT UNSIGNED` |
| 4 | 改完双主步长后新老数据仍然撞 ID | 只改了 `GLOBAL` 未重启旧连接池，或未落盘 `my.cnf` | 写入配置文件并滚动重启应用连接池 |
| 5 | 误以为删除记录能释放自增 ID | 删行永不回退计数器，8.0 重启后也持久化递增 | 按剩余天数而非 `COUNT(*)` 监控水位 |
| 6 | 强行用自增 ID 当发票或订单连续号 | 回滚与异常必然产生空洞，破坏业务连续性 | 代理主键与业务编号分离，连续号走独立发号表 |

### 8.2 上线前逐项核对清单

| 检查项 | 验收标准 | 验证方式 |
| --- | --- | --- |
| 主键类型规范 | 新建业务表自增主键一律 `BIGINT UNSIGNED` | SQL 审核规则拦截 `INT` 自增 |
| 自增锁模式 | `innodb_autoinc_lock_mode = 2` 且 `binlog_format = ROW` | `SHOW VARIABLES` 核对并固化至配置 |
| 持久化版本 | 生产核心库运行 MySQL 8.0，防重启 ID 回退 | 演练删尾行重启验证自增值不倒退 |
| 多主步长预留 | 启用步长时按未来最大节点数 N 预留，全表禁 `INT` | 检查各节点 `offset` 无重叠且落盘 |
| 水位巡检告警 | 使用率 `>= 30%` 或预计剩余 `<= 90 天` 自动告警 | 运行元数据巡检脚本验证推送链路 |
| 在线扩表方案 | 千万级以上表严禁直接 `ALTER`，统一走 `gh-ost` | 影子库验证复制延迟与 MDL 切换耗时 |
| 外键与上下游 | 子表引用列、数仓字段、Java/Go 类型同步升级 | 全局检索目标表主键名做影响面清单 |
| 批量写入拆批 | `INSERT ... SELECT` 单批控制 1000～5000 行 | 压测确认前台 P99 不受批量任务拖累 |
| 连续编号隔离 | 财务与合同连续号独立维护，不依赖 `AUTO_INCREMENT` | 模拟事务回滚确认业务编号无断号 |

说到底，自增主键本身是个非常成熟可靠的设计，绝大多数线上事故并不是 MySQL 的缺陷，而是早期偷懒省那 4 个字节、默认参数没随版本升级以及缺少水位告警叠加出来的结果。把这几条规范提前落进 SQL 审核和日常巡检里，半夜两点就再也不用起来救火了。
