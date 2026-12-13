# MySQL 事务与锁：MVCC 原理及隔离级别选型实战

> 周一 01:20，告警群跳出第一条红线：订单库 10 分钟内出现 37 次死锁，连接池从 200 打满到 2100，接口 P99 从 80ms 涨到 1.9s。
>
> 我盯着日志里两条互相等待的 UPDATE 想了很久：事务不是 `BEGIN` 到 `COMMIT` 之间那几行代码，而是一整套「多版本快照 + 锁」的博弈。
>
> 这篇文章拿这次事故当引子，把 MVCC 原理、隔离级别行为和锁选型讲透，文末附可直接抄走的检查清单。

## 一、线上死锁事故完整复盘

### 1.1 故障现场描述

凌晨的订单中心有两条核心链路：用户下单时先扣库存、再写订单、最后发优惠券；对账任务每小时扫描一次库存补差额。

表面上互不相干，其实都落在 `inventory`、`orders`、`coupon` 三张表上。促销把并发拉到平时的 8 倍，冲突在 10 分钟内集中爆发。

下单事务先 `UPDATE inventory` 再写 `orders`，对账任务却先读订单再补库存，两个事务以相反顺序更新同一批行，互相持锁等待。

事故时间线其实很清晰：00:50 促销流量上来，01:05 第一次死锁告警，01:10 连接池打满，01:14 接口大面积超时。从第一条死锁到雪崩只用了 24 分钟。

InnoDB 死锁检测能毫秒级发现环，但回滚一个事务后，客户端乐观重试马上又撞上第二个环。异常堆栈叠加长事务不释放连接，连接池 4 分钟耗尽。

```bash
# 从错误日志里捞死锁关键字，确认发生频率
grep -c "Deadlock found" /data/logs/order-center/error.log
grep -m 3 "Deadlock found" /data/logs/order-center/error.log | tail -5

# 连接 MySQL 看当前阻塞的事务与执行线程
mysql -hrm-bpxxxxx.mysql.rds.aliyuncs.com -uroot -p -e \
  "SELECT trx_id, trx_state, trx_started, trx_mysql_thread_id \
   FROM information_schema.innodb_trx ORDER BY trx_started LIMIT 10;"
```

### 1.2 排查过程与结论

从 `information_schema.innodb_trx` 看到，最长的一个事务已经跑了 47 秒；`SHOW ENGINE INNODB STATUS` 的 LATEST DETECTED DEADLOCK 段落里，锁等待环写得明明白白。

再叠加监控面板：死锁发生的 10 分钟窗口内，`Innodb_row_lock_waits` 从 0 涨到 800 多次，等待队列里全是同一批 `sku_id`。

结论只有三条：加锁顺序不一致、事务范围过大、`innodb_lock_wait_timeout` 默认 50 秒太长导致排队堆积。

为什么没用串行化兜底？临时把隔离级别调成 SERIALIZABLE 试压，吞吐直接掉 63%，排队时间不降反升。根子在代码的加锁顺序，不在数据库配置。

复盘后把告警线定成：`Innodb_row_lock_waits` 每分钟超过 100 就提醒，死锁次数大于 0 即告警。连着两个发版周期压测，再没出现同类事故。

修复动作：把三张表的更新顺序全局统一成「库存 → 订单 → 券」，返券拆到异步 MQ。上线后死锁从 37 次/10 分钟降到 0，P99 回到 85ms。

## 二、事务四大特性快速回顾

### 2.1 原子性与持久性

ACID 是理解后面所有机制的地基。原子性由 undo log 保证，持久性由 redo log 保证，一个管「回滚」，一个管「重放」。

扣库存成功、写订单失败时，整个事务回滚，库存自动还原；如果中途 MySQL 崩溃，已提交的由 redo log 重放，未提交的由 undo log 回滚。

redo log 的写入顺序是：数据先改内存 buffer pool，日志先落 redo log（组提交批量刷盘），数据页由后台慢慢刷。`flush_log_at_trx_commit=1` 时已提交事务零丢失，=2 时最多丢 1 秒，对应不同的可用性预算。

```sql
-- 会话 A：扣库存 + 写订单，第二步异常则整体回滚
START TRANSACTION;
UPDATE inventory SET stock = stock - 1 WHERE sku_id = 'SKU-A001';
-- 假设金额校验不通过抛了异常，下面的语句不会执行
ROLLBACK;

SELECT stock FROM inventory WHERE sku_id = 'SKU-A001';
-- 结果仍是 100：失败的操作被原子性拦下，没有扣成
```

### 2.2 一致性与隔离性

一致性不能只靠数据库，外键、唯一约束和业务校验是应用侧的约定，数据库只负责「要么全做、要么全不做」。

隔离性由 MVCC 和锁配合实现，这也是本文的主角。接下来先看数据库是怎么把「一行数据」保存成「一串版本」的。

## 三、MVCC 多版本并发控制原理

### 3.1 版本链的诞生

MVCC 全称 Multi-Version Concurrency Control。InnoDB 给每行记录维护两个隐藏字段：`DB_TRX_ID` 记录最近修改它的事务 id，`DB_ROLL_PTR` 是指向旧版本的回滚指针。

每次 UPDATE 不会直接覆盖旧值，而是把旧值写进 undo log，新值通过回滚指针指向旧版本，形成一条版本链。

链头永远是最新值，链尾是最早的历史版本。多版本不是把数据复制很多份，而是一条「差异链」。

除了这两个隐藏字段，没定义主键时 InnoDB 还会补一个 6 字节的 `DB_ROW_ID`，版本链查找只能顺着它走。这就是 InnoDB 表必须显式主键的原因：隐藏主键不可控，回滚遍历更慢，聚簇索引还多占内存。

```sql
CREATE TABLE inventory (
  sku_id   VARCHAR(32) PRIMARY KEY,
  stock    INT NOT NULL,
  version  INT NOT NULL DEFAULT 0
) ENGINE=InnoDB;

-- 会话 A：开启事务并更新，未提交
BEGIN;
UPDATE inventory SET stock = stock - 1 WHERE sku_id = 'SKU-A001';

-- 会话 B：此刻执行同一条语句会阻塞，
-- 直到 A 提交或回滚才继续，这就是行锁
UPDATE inventory SET stock = stock - 2 WHERE sku_id = 'SKU-A001';
```

### 3.2 快照读与当前读

读分成两种：快照读是普通 `SELECT`，不加锁，顺着版本链挑一个可见版本返回；当前读包括 `UPDATE` / `DELETE` / `INSERT` 和 `SELECT ... FOR UPDATE`，必须读最新已提交版本并加锁。

快照读是 MVCC 的舞台：读不阻塞写、写不阻塞读，并发能力全部来自这里。代价是「读到的可能是旧数据」，什么时候算旧，由 ReadView 决定。

一致性读的语义可以理解为「读事务开始那一刻数据库的样子」，看不到启动之后才提交的数据。因此读多写少的查询永远别写 `FOR UPDATE`，那是在白白把并发让出去。

还有个让很多人踩过的坑：`SELECT COUNT(*)` 这类聚合在大表上同样走快照读，看到的是「某个时刻的行数」，不是实时行数。运营后台凌晨导数据时发现行数对不上，追了两小时才发现是长报表会话把整个库的可见性都「冻」住了。

## 四、版本链与 undo log 详解

### 4.1 undo log 的结构

undo log 分两类：insert undo 在事务提交后直接清理；update undo 要等所有读它的快照都结束，由后台 purge 线程回收。

版本链越长，一次快照读要回溯的节点就越多。正常业务版本链长度是个位数，长事务能把链拉长到几千甚至几万。

想判断业务有没有在制造长版本链，凌晨错峰跑一次 `SHOW ENGINE INNODB STATUS`，看 HISTORY LIST LENGTH。超过 2000 就该查长事务和慢 SQL 了。

purge 的回收进度受制于最老快照，也就是史上最早那个没提交的事务。我们把这条监控做成了巡检项：每天凌晨统计 `History list length 峰值`，连续三天超阈值就自动建工单，把长事务按连接维度定位到具体服务。

### 4.2 回滚段与长事务

回滚段（rollback segment）里的 undo 页会不断消耗磁盘。那次事故里，报表事务跑了 47 秒，期间 3.2 万行被重复更新，`ibdata1` 从 22GB 涨到 39GB，磁盘告警 80%。

根因是一个会话长时间不提交，被它「看见」的旧版本一个都不能清，purge 线程干等，undo 只增不减。

purge 线程可以调到 4 个，但线程多了也救不了「会话挂起不提交」。真正有效的是应用层兜底：连接归还前检查事务是否关闭，超时连接一律回收重建。

教训很直接：事务要短，会话要勤提交，长查询不要和写事务混在同一个连接池。

## 五、ReadView 可见性判断

### 5.1 ReadView 四个字段

ReadView 是生成快照那一刻的「视力表」，记录四个关键信息：`m_ids` 是瞬间仍活跃的事务 id 列表，`min_trx_id` 是其中最小值，`max_trx_id` 是下一个待分配 id，`creator_trx_id` 是当前事务自己的 id。

拿版本链上每个 `trx_id` 依次过这张表，就能决定某行旧版本「能不能看见」。判定逻辑用 Python 描述只剩几行：

```python
def visible(trx_id, read_view):
    if trx_id < read_view.min_trx_id:
        return True          # 比所有活跃事务都老，必然已提交
    if trx_id == read_view.creator_trx_id:
        return True          # 自己写的数据，永远可见
    if trx_id in read_view.m_ids:
        return False         # 还在活跃列表里，属于未提交
    if trx_id >= read_view.max_trx_id:
        return False         # 快照之后才产生的事务，不可见
    return True              # 已提交且不在活跃列表
```

ReadView 什么时候生成？RC 下每条 SELECT 都重新拿一张，RR 下只在事务第一次快照读时拿。中途开始的报表事务，永远看不到它启动后别的会话提交的数据——这是快照读最容易被误解的地方。

### 5.2 可见性判定规则

规则浓缩成一句话：早于快照的已提交数据可见，晚于快照或仍在进行中的数据不可见，不可见就沿回滚指针往版本链深处再查一次。

很多资料把这条规则说成「查 undo log」，其实更准确的说法是「沿着回滚指针走版本链」。undo 只是存放旧值的地方，真正决定走几步的是每条记录的 `DB_ROLL_PTR`。理解到这个粒度，看死锁排查工具的输出就不再头大了。

```mermaid
flowchart TD
    S["发起快照读 拿到ReadView"] --> Q{"取版本链头部trx_id 逐个比对"}
    Q -->|"小于min_trx_id 或等于自己id"| V["可见 直接返回"]
    Q -->|"在活跃列表m_ids中 或大于等于max_trx_id"| I["不可见"]
    I --> U["沿DB_ROLL_PTR 回退到上一版本"]
    U --> Q
    V --> E["结束"]
    U -->|"版本链已到尽头"| N["返回NULL 记录不存在"]
    N --> E
```

RC 与 RR 的分水岭就在这里：RC 每条语句都重新生成 ReadView，所以两次查询可能读到不同结果；RR 只在第一次快照读时生成一次，整个事务复用同一张视力表。

举个具体的例子：事务 A 的 ReadView 生成时，活跃列表是 `[18, 20]`，`min_trx_id = 18`，`max_trx_id = 21`。

版本链头部 `trx_id = 22`，大于等于 21 不可见；回退到 `trx_id = 19`，不在活跃列表里、小于 21，可见。亲手走一遍回溯，比背结论有用得多。

快照读与当前读的差异，用一张表说清楚：

| 对比项 | 快照读 | 当前读 |
| --- | --- | --- |
| 实现机制 | MVCC 版本链 | 读最新版本并加锁 |
| 是否加锁 | 不加锁 | 加 S 锁或 X 锁 |
| 典型语句 | 普通 SELECT | FOR UPDATE / UPDATE / DELETE |
| 幻读防御 | RR 下靠快照定版 | 靠间隙锁（RR） |
| 典型用途 | 报表、列表查询 | 扣减、资金操作 |

## 六、四种隔离级别行为对照

### 6.1 读已提交 RC

RC 每条 SELECT 都生成新 ReadView，所以同一事务两次查询可能读到不同的已提交数据，即不可重复读。这是现在业务选型最常用的级别。

RC 下间隙锁基本关闭（只保留外键与唯一索引检查），锁范围小，死锁概率显著低于 RR。我们订单库切到 RC 后，慢查询数掉了 37%。

切 RC 有个必须同步的动作：`binlog_format` 改成 ROW。statement 格式下主从各自按不同顺序重放加锁语句，结果可能不一致，隐患比间隙锁还隐蔽。

切完记得顺手清一遍慢查询缓存，看有没有计划依赖 RR 快照语义的 SQL。我们迁移时发现一张报表 SQL 在 RC 下同一页出现金额跳变，最后给报表会话单独开了 RR，业务库保持 RC，两套级别共存也完全可行。

### 6.2 可重复读 RR

RR 是 InnoDB 默认级别：快照读在事务第一次 SELECT 时定版，之后一直读同一份快照，天然免疫不可重复读，快照读层面也看不到幻读。

代价是间隙锁加临键锁，锁范围变大。那次 37 次死锁里，有 20 次是两个间隙锁互相等待造成的，根因就是 RR。

```sql
-- 会话 A：RR 下同一事务两次快照读结果一致
SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;
BEGIN;
SELECT stock FROM inventory WHERE sku_id = 'SKU-A001';   -- 100

-- 会话 B：另外的事务提交了扣减
UPDATE inventory SET stock = stock - 2 WHERE sku_id = 'SKU-A001';
COMMIT;

-- 会话 A：再次查询，RR 下仍读到 100（快照定版）
SELECT stock FROM inventory WHERE sku_id = 'SKU-A001';
-- 换成 READ-COMMITTED 再跑一遍，这里会读到 98
```

RR 还有个隐蔽行为：插入唯一索引冲突时会给记录加 S 锁，并发插相同唯一键会出现「插入意图锁 + 间隙锁」互等，表现为偶发 1213。能幂等的写用 `INSERT IGNORE` 或 `ON DUPLICATE KEY UPDATE` 规避。

### 6.3 串行化与读未提交

READ-UNCOMMITTED 允许读到未提交数据，脏读风险大，除了调试基本不用；SERIALIZABLE 把普通 SELECT 也转成当前读，并发能力最差，只有资金对账这类强一致场景才考虑。

曾经有团队为了「绝对安全」把主库设成 SERIALIZABLE，结果大促时读请求全部排队，最后拆分成了「RC 主库 + 定时对账补偿」才救回来。级别调高解决不了业务逻辑问题。

四种级别的行为差异，是面试和选型的必考题：

| 隔离级别 | 脏读 | 不可重复读 | 幻读 | 适用场景 |
| --- | --- | --- | --- | --- |
| READ-UNCOMMITTED | 可能 | 可能 | 可能 | 临时调试 |
| READ-COMMITTED | 不会 | 可能 | 可能 | 订单/库存等业务主选 |
| REPEATABLE-READ | 不会 | 不会 | 快照读不会 | InnoDB 默认、批量对账 |
| SERIALIZABLE | 不会 | 不会 | 不会 | 资金、强一致对账 |

## 七、当前读与三种行锁机制

### 7.1 行锁的两种分类

InnoDB 行锁分共享锁（S，读锁）和排他锁（X，写锁）。S 与 S 相容，S 与 X 互斥，X 与 X 互斥。

`UPDATE` / `DELETE` / `INSERT` 与 `SELECT ... FOR UPDATE` 拿 X 锁，`SELECT ... LOCK IN SHARE MODE` 拿 S 锁。加行锁前还会自动给表加意向锁，用来协调后续的表级操作。

意向锁为什么必须存在？表级 DDL 和行级 DML 混跑时，数据库得先知道「有没有人在锁行」，否则 `ALTER TABLE` 每来一次都要扫全表判断。IS/IX 用两个互补的位标记，把这个判断从 O(n) 降成 O(1)。

### 7.2 间隙锁与临键锁

间隙锁锁的是「记录之间的区间」，防止其他事务往区间里插入新行，专门防御幻读；临键锁等于记录锁加间隙锁，是 RR 下默认的区间锁策略。

范围条件加锁读时，命中行数越少锁得越窄。条件走了全表扫描，行锁就会退化成表锁，这是并发掉落的头号幕后黑手。

```sql
-- 悲观锁：锁定一行直到提交，适合扣减类操作
BEGIN;
SELECT * FROM inventory WHERE sku_id = 'SKU-A001' FOR UPDATE;
-- 业务计算后
UPDATE inventory SET stock = 98 WHERE sku_id = 'SKU-A001';
COMMIT;

-- 间隙锁示例：范围条件会锁住整个区间（RR 下生效）
BEGIN;
SELECT * FROM orders
 WHERE amount BETWEEN 500 AND 1000 FOR UPDATE;
-- 区间内（含边界附近）的插入都会被阻塞
```

| 锁类型 | 锁定范围 | 目的 | 典型触发 |
| --- | --- | --- | --- |
| 记录锁 record lock | 单行索引记录 | 保护一行 | UPDATE 命中唯一索引 |
| 间隙锁 gap lock | 索引记录之间的区间 | 防幻读插入 | 范围查询（RR） |
| 临键锁 next-key lock | 记录 + 前一个区间 | 防插入 + 防修改 | 范围加锁读（RR） |
| 意向锁 | 表级标记 | 协调表锁 | 加行锁前自动获取 |

### 7.3 死锁的检测与处置

`innodb_deadlock_detect` 默认开启，检测到等待环后回滚 undo 最少的事务，抛 1213 错误。业务侧必须捕获 1213 并带退避重试。

我们压测时给的参数是重试 3 次，退避 0.1s / 0.3s / 1s，加上 8% 的随机抖动，避免「重试风暴」再次形成环。代码直接做成装饰器，所有写接口统一挂：

```python
import random, time
from pymysql.err import OperationalError

def retry_on_deadlock(times=3, base=0.1):
    def wrap(fn):
        def inner(*args, **kwargs):
            for i in range(times):
                try:
                    return fn(*args, **kwargs)
                except OperationalError as e:
                    if e.args[0] != 1213 or i == times - 1:
                        raise
                    delay = base * (2 ** i) * random.uniform(0.9, 1.1)
                    time.sleep(delay)
        return inner
    return wrap
```

死锁检测本质是每来一个等待就全链扫一遍，复杂度接近 O(n²)。600 并发压测时检测线程吃掉约 11% CPU；极端情况下有人关检测靠超时兜底，那是险棋，日常不推荐。

## 八、隔离级别选型与参数调优

### 8.1 隔离级别选型矩阵

选型没有银弹，核心是回答三个问题：能否接受读到旧数据、能否接受重试、写入冲突有多频繁。给一组可复用的结论：

| 业务类型 | 推荐隔离级别 | 理由 |
| --- | --- | --- |
| 订单/库存/营销 | READ-COMMITTED | 锁小、死锁少、吞吐高 |
| 多行批量对账 | REPEATABLE-READ | 快照定版，结果可复现 |
| 资金账户操作 | 行锁 + 1213 重试 | 宁可慢，不可错 |
| 报表分析 | RC + 只读副本 | 长事务不打扰主库 |

选型的最终标尺是「业务能不能接受重试」。能接受就选 RC，冲突交给指数退避；不能接受就选 RR，让数据库多持锁替你挡风险。资金类再叠加悲观行锁和操作审计，绝不依赖隔离级别单点防御。

### 8.2 参数与规范建议

线上参数我们沉淀成了一份模板，全部来自事故后的复盘：

```json
{
  "transaction-isolation": "READ-COMMITTED",
  "innodb_lock_wait_timeout": 5,
  "innodb_deadlock_detect": "ON",
  "innodb_rollback_on_timeout": "ON",
  "autocommit": 1,
  "binlog_format": "ROW",
  "rule": "单事务 UPDATE 行数不超过 5000"
}
```

几个参数背后的理由值得记住：`innodb_lock_wait_timeout` 默认 50 秒太长，排队事务挂满连接；压测后我们定在 5 秒，让请求快速失败、立即重试。`innodb_rollback_on_timeout` 必须开，超时回滚整个事务，否则只回滚单条语句会留下半截状态。

锁范围跟着索引走：`WHERE amount > 0` 全表扫描，行锁退化成表锁；`WHERE sku_id = 'A'` 走唯一索引就只锁一行。分页加锁千万别 OFFSET 大翻页，用 id 游标逐页取，每一页持锁的时间都尽量短。

监控脚本每周跑一次巡检，把长事务和锁等待直接喂给告警系统：

```bash
# 每分钟抓一次超过 5 秒的长事务并记录
mysql -N -e "
  SELECT trx_id, TIMESTAMPDIFF(SECOND, trx_started, NOW())
  FROM information_schema.innodb_trx
  WHERE TIMESTAMPDIFF(SECOND, trx_started, NOW()) > 5;" |
awk '{print $1, $2"s"}' >> /var/log/long_trx.log

# 锁等待超阈值时告警
mysql -N -e "SHOW GLOBAL STATUS LIKE 'Innodb_row_lock_waits';"
```

规范上还有四条铁律：单事务控制在 1 秒以内；所有事务加锁顺序全局一致；事务里禁止调用 RPC 和外部接口；读多写少的查询走从库，绝不进事务。

这条规范上线三个月，我们把「事务内调用外部接口」从 11 处压到 0。做法是在提交点做耗时断言：事务代码里埋了 AOP 切面，提交耗时超过 800ms 就打 ERROR 日志并带上调用栈，谁写的谁负责，靠机制比靠自觉稳定得多。

**六个高频坑**

| # | 坑 | 现象 | 对策 |
| --- | --- | --- | --- |
| 1 | 忘了关 autocommit 的长事务 | undo 膨胀、连接占满 | 显式提交 + 5 秒告警 |
| 2 | 加锁顺序不一致 | 频繁报 1213 死锁 | 全局统一顺序 |
| 3 | 事务里查全表 | 行锁退化成表锁 | 索引过滤，限定行数 |
| 4 | 快照读当最新数据用 | 库存显示不准 | 关键路径改用 FOR UPDATE |
| 5 | 间隙锁范围过大 | 并发插入全阻塞 | RR 改 RC 或缩小条件 |
| 6 | 不处理 1213 重试 | 用户直接看到报错 | 捕获后指数退避重试 |

**上线前检查清单**

| 检查项 | 动作 | 达标线 |
| --- | --- | --- |
| 隔离级别符合预期 | `SELECT @@transaction_isolation` | RC 或 RR 明确选定并记录 |
| 无长事务 | 查询 `information_schema.innodb_trx` | 连续 10 分钟无 5 秒以上事务 |
| 死锁接近零 | 压测后查 `Innodb_row_lock_waits` | 峰值小于 5 |
| 加锁顺序统一 | 代码评审逐链路核对 | 全链路一致 |
| 1213 重试逻辑 | 故障注入演练 | 自动恢复、无人工介入 |
| binlog 格式 | `SELECT @@binlog_format` | ROW，与 RC 匹配 |