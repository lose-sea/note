# MySQL 锁等待诊断实战：锁视图、阻塞链与止血

> 锁等待不是“数据库慢”，而是一条排队链。诊断的关键不是问谁在等，而是找出谁拿着锁不还。

## 一、症状识别：超时还是真忙

### 从报错倒推等待点

线上最常听到的两句话是“接口超时”和“数据库很忙”，它们经常指向完全不同的东西。

应用日志里出现 `Lock wait timeout exceeded; try restarting transaction`，对应错误码 1205，这是 MySQL 明确告诉你：语句在等锁，一直等到了阈值。

如果是 `Deadlock found when trying to get lock`，错误码 1213，那是另一个故事：死锁已被 InnoDB 主动打破，牺牲掉的那个事务被回滚。

这两种报错都不等于数据库整体繁忙。真正的繁忙表现为 CPU 打满、慢查询堆积、`Threads_running` 长期高位。

而锁等待的典型画像是：**CPU 不高，慢日志里几乎看不到长 SQL，但连接池被打满，请求全部卡住**。

原因很朴素——被阻塞的语句不消耗 CPU，它只是睡着，然后把连接占住不放。

### 三处证据交叉验证

判断方向时，先看三个指标，不要一上来就 `top`。

`SHOW STATUS LIKE 'Innodb_row_lock%'` 给出累计等待次数、平均等待时间、当前等待数。

`Innodb_row_lock_current_waits` 大于 0，说明此刻就有人在排队；`Innodb_row_lock_time_avg` 持续上升，说明锁冲突在恶化。

再看 `SHOW PROCESSLIST`，处于 `update` 状态、`State` 显示 `updating` 的会话，往往就是等待方。

最后才去看锁视图，因为它是唯一能告诉你“谁挡住了谁”的来源。

| 现象 | 最先看的指标 | 判断方向 |
| --- | --- | --- |
| 应用报 1205，CPU 平稳 | `Innodb_row_lock_current_waits` | 行锁等待，去查阻塞链 |
| 应用报 1213 | `SHOW ENGINE INNODB STATUS` 里的死锁段落 | 死锁，看两事务加锁顺序 |
| 连接池耗尽，DB 空闲 | `data_lock_waits` 行数 | 会话被锁挂住，连接无法归还 |
| 慢日志有长 SQL，CPU 高 | 语句摘要表中的平均耗时 | 执行慢，不是等锁 |
| 全站突然卡住，含只读请求 | `sys.schema_table_lock_waits` | 元数据锁，通常来自 DDL |

一个容易忽略的细节：锁视图是实时的，不是历史的。

等你收到告警、连上跳板机、再查视图，阻塞往往已经解除，`data_lock_waits` 返回空集。

所以生产环境必须有一个常驻采样器，把等待关系按时间落盘，事后才有得查。

## 二、锁视图：8.0 与 5.7 的断层

### 锁表字段速查

MySQL 8.0 把行锁信息搬进了 `performance_schema`，用两张表配合描述。

`data_locks` 描述“存在哪些锁”，每一行是一个锁对象；`data_lock_waits` 描述“谁在等谁”，每一行是一条等待边。

`LOCK_TYPE` 区分表级锁与记录级锁，表级常见 `IX`，它本身不阻塞行操作，但会参与表锁判定。

`LOCK_STATUS` 只有两个值：`GRANTED` 表示已授予，`WAITING` 表示正在排队。

`LOCK_DATA` 最有信息量：记录锁显示主键值，二级索引锁显示索引键加主键，间隙锁可能显示 `supremum`。

| 列 | 含义 | 诊断价值 |
| --- | --- | --- |
| `ENGINE_TRANSACTION_ID` | InnoDB 事务号 | 与 `innodb_trx.trx_id` 关联 |
| `THREAD_ID` | P_S 线程号 | 关联 `threads.PROCESSLIST_ID` 得到连接号 |
| `OBJECT_SCHEMA` / `OBJECT_NAME` | 库名与表名 | 定位热点表 |
| `INDEX_NAME` | 命中的索引，表锁为 NULL | 判断是否走错索引 |
| `LOCK_MODE` | `X`、`S`、`X,REC_NOT_GAP`、`X,GAP` 等 | 判断锁类型与范围 |
| `LOCK_STATUS` | `GRANTED` 或 `WAITING` | 直接筛出等待方 |
| `LOCK_DATA` | 被锁记录的主键或索引值 | 定位热点行 |

注意 `ENGINE_LOCK_ID` 是字符串，拼接方式随版本变化，不要自己解析它。

需要连接号时，走 `performance_schema.threads`：`PROCESSLIST_ID` 就是 `KILL` 要用的那个数字。

### 5.7 的旧视图代价

5.7 时代，行锁信息在 `information_schema` 里，两张表：`INNODB_LOCKS` 与 `INNODB_LOCK_WAITS`。

它们从 5.7.14 起被标记废弃，到 8.0 被直接移除。

这意味着升级之后，运维脚本、巡检 SQL、甚至某些监控插件的锁面板会同时失效，报“表不存在”。

替代方案不是简单改名，字段结构也变了：旧视图用 `lock_id`、`requesting_trx_id`，新表用 `ENGINE_LOCK_ID`、`REQUESTING_ENGINE_TRANSACTION_ID`。

`sys.innodb_lock_waits` 在两边都存在，但内部实现不同，所以跨版本只认这一层抽象最稳。

实例多、版本杂的时候，最省事的做法是统一走 `sys` 视图，把版本差异关在数据库里，别扩散到每一个巡检脚本。

| 能力 | 5.7 | 8.0 |
| --- | --- | --- |
| 行锁明细 | `information_schema.INNODB_LOCKS` | `performance_schema.data_locks` |
| 等待关系 | `INNODB_LOCK_WAITS` | `data_lock_waits` |
| 事务清单 | `INNODB_TRX` | `INNODB_TRX`（保留） |
| 元数据锁 | 只能靠 `PROCESSLIST` 状态猜 | `performance_schema.metadata_locks` |
| 聚合视图 | `sys.innodb_lock_waits`（旧实现） | `sys.innodb_lock_waits`（新实现） |

这也是为什么诊断手册必须按版本分叉：把一条 5.7 的 SQL 贴给 8.0 实例，只会得到表不存在的报错。

## 三、还原阻塞链：从叶子到根

### 一条 SQL 串起链路

`data_lock_waits` 的每一行就是一条有向边：`REQUESTING_*` 是等待者，`BLOCKING_*` 是阻塞者。

把它和 `data_locks` 按 `ENGINE_LOCK_ID` 关联，就能拿到等待方到底在等哪把锁、那把锁锁住了哪一行。

```sql
-- 边：谁在等谁
SELECT w.REQUESTING_ENGINE_TRANSACTION_ID AS waiter,
       w.BLOCKING_ENGINE_TRANSACTION_ID   AS blocker,
       r.OBJECT_NAME, r.INDEX_NAME, r.LOCK_MODE, r.LOCK_DATA
FROM performance_schema.data_lock_waits w
JOIN performance_schema.data_locks r
  ON r.ENGINE_LOCK_ID = w.REQUESTING_ENGINE_LOCK_ID;

-- 链头：只出现在 BLOCKING 侧的事务，就是根
SELECT DISTINCT BLOCKING_ENGINE_TRANSACTION_ID AS root_trx
FROM performance_schema.data_lock_waits
WHERE BLOCKING_ENGINE_TRANSACTION_ID NOT IN (
  SELECT REQUESTING_ENGINE_TRANSACTION_ID
  FROM performance_schema.data_lock_waits);
```

第一条查询返回的是“边”，不是“链”。要得到完整链，得在应用侧把边接起来，或者用递归 CTE 一路向上走。

链的形状通常很简单：一个根事务持有若干锁，后面挂着三五个等待者，偶尔出现二级等待。

上面第二条查询就是找链头的捷径：根事务只会出现在阻塞侧，永远不会出现在请求侧。

真正麻烦的是环形等待，也就是死锁，那种情况 InnoDB 的检测机制已经替你处理了。

### 锁模式与对象粒度

看到 `X` 不要以为就是行锁，它可能是记录锁、间隙锁或临键锁的组合。

`X,REC_NOT_GAP` 是纯记录锁，只锁这一行；`X,GAP` 只锁间隙不锁记录；单独的 `X` 在 RR 下通常是临键锁。

`X,INSERT_INTENTION` 表示插入意向锁在等待，典型场景是两个事务往同一个间隙里插数据。

表级 `IX` 一般无害，但它与 `ALTER TABLE` 请求的排他表锁互斥，这就是 DDL 被卡住的根源之一。

```mermaid
flowchart LR
    A["请求 UPDATE t_order"] --> B["等待 X 锁"]
    B --> C["被会话 218 挡住"]
    C --> D["事务 5121 已开 180s"]
    D --> E["根因：事务内有 RPC"]
    E --> F["止血：KILL 218 连接"]
```

图里那条链的读法是：从最下方的等待者往上找，直到遇到一个不被任何人阻塞的事务，那就是根。

止血动作应该落在根上，而不是落在离报警最近的那片叶子上。

| 锁模式 | 典型来源 | 常见误判 |
| --- | --- | --- |
| `X,REC_NOT_GAP` | 按主键或唯一索引等值更新 | 以为只锁一行，忽略表级 `IX` |
| `X` | RR 下非唯一索引范围更新 | 误认为只锁命中行，实际锁了间隙 |
| `X,GAP` | 范围条件、唯一键冲突检查 | 以为没锁数据就没加锁 |
| `X,INSERT_INTENTION` | 并发插入同一间隙 | 误判为死锁，其实是插入排队 |
| `S` | `LOCK IN SHARE MODE` 才加，快照读不加 | 混淆快照读与当前读 |
| MDL `SHARED` / `EXCLUSIVE` | DML 与 DDL | 用行锁视图查 MDL，永远查不到 |

最后一行值得单独强调：元数据锁不在 `data_locks` 里，查错视图只会得出“没有任何锁”的错误结论。

## 四、事务画像：sys 视图速查

### 三列看清长事务

`sys.innodb_lock_waits` 已经把等待信息与事务信息拼好了，日常排查优先用它。

三个字段决定处置方式：`wait_age_secs` 是等龄，`blocking_trx_age` 是阻塞者的事务年龄，`blocking_query` 是阻塞者当前语句。

如果 `blocking_query` 是 `NULL` 而 `blocking_trx_age` 很大，说明阻塞者处于“事务开着但没在执行”的状态。

这几乎总是应用层的问题：事务里做了远程调用、发了消息，或者代码忘了提交。

如果 `blocking_pid` 是 0 或指向后台线程，那可能是 InnoDB 内部线程或复制线程，处置方式完全不同。

顺带一提，`trx_query` 只显示当前正在执行的语句，事务里已经跑完的语句不会保留。

所以它为空，不代表这个事务什么都没做，只代表它此刻闲着，而闲着的事务照样持锁。

```sql
SELECT w.wait_age_secs, w.locked_table, w.waiting_pid,
       LEFT(w.waiting_query, 40) AS wait_sql,
       w.blocking_pid, w.blocking_trx_age,
       LEFT(w.blocking_query, 40) AS blocker_sql,
       w.sql_kill_blocking_connection AS fix
FROM sys.innodb_lock_waits w
ORDER BY w.wait_age_secs DESC;
```

### 视图组合查询

光看等待关系不够，还要看事务本身背了多重的东西。

`innodb_trx` 里的 `trx_rows_locked` 是锁住行数的估计值，`trx_rows_modified` 是已修改行数。

两个数字的比例很有诊断价值：修改 1 行却锁了 8 万行，基本可以断定 WHERE 条件没走索引。

```sql
SELECT trx_id, trx_state, trx_mysql_thread_id AS pid,
       TIMESTAMPDIFF(SECOND, trx_started, NOW()) AS age_s,
       trx_rows_locked, trx_rows_modified,
       trx_isolation_level, LEFT(trx_query, 60) AS sql_now
FROM information_schema.innodb_trx
WHERE trx_state <> 'BACKGROUND'
ORDER BY age_s DESC;
```

再补一个按事务聚合锁数量的查询，用来快速找出“锁大户”。

```sql
SELECT l.ENGINE_TRANSACTION_ID AS trx_id,
       COUNT(*) AS locks_held,
       SUM(l.LOCK_STATUS = 'WAITING') AS waits,
       MAX(l.OBJECT_NAME) AS tbl
FROM performance_schema.data_locks l
GROUP BY l.ENGINE_TRANSACTION_ID
ORDER BY locks_held DESC
LIMIT 10;
```

`locks_held` 远大于 `trx_rows_modified`，是缺索引最直观的指纹。

| 事务特征 | 可能的根因 |
| --- | --- |
| `blocking_query` 为 NULL，事务年龄数百秒 | 事务内有远程调用，或连接泄漏 |
| `trx_rows_locked` 上万，`trx_rows_modified` 很小 | WHERE 未命中索引，全表扫描加锁 |
| 等待者都在插入，锁模式含 `GAP` | 间隙锁冲突，常见于 RR 下的范围插入 |
| `trx_state` 为 `ROLLING BACK` 且持续很久 | 大事务正在回滚，锁尚未释放 |
| 只有只读请求卡住，行锁视图为空 | 元数据锁，转查表锁视图 |

## 五、止血阶梯：先叶子后根

### 两种 KILL 的边界

`KILL QUERY` 只终止当前语句，事务仍然活着，它持有的锁一个都不会释放。

所以用它去杀阻塞者通常无效：语句没了，锁还在，等待者继续排队。

`KILL CONNECTION` 会断开连接并触发事务回滚，锁才真正释放。

代价是回滚需要时间，尤其是改过大量行的写事务，回滚期间锁依然被持有，IO 也会明显上升。

对等待者用 `KILL QUERY` 反而有意义：让应用尽快拿到错误、释放连接，把雪崩止住。

执行 `KILL` 需要 `CONNECTION_ADMIN` 权限，旧版本是 `PROCESS`。临时提权要走审批，别等到事故现场才发现账号没权限。

```bash
# 1) 只杀语句：事务仍在，锁不会释放，通常解决不了阻塞
mysql -e "KILL QUERY 218"
# 2) 杀连接：回滚事务并释放锁，才是真正止血
mysql -e "KILL CONNECTION 218"
# 3) 确认等待是否清零，而不是只看进程列表
mysql -e "SELECT COUNT(*) FROM performance_schema.data_lock_waits"
# 4) 大事务回滚需要时间，观察状态是否为 ROLLING BACK
mysql -e "SELECT trx_id, trx_state FROM information_schema.innodb_trx"
```

### 处置顺序与回滚风险

推荐的顺序是固定动作，不要临场发挥。

第一步，确认链：谁在等、谁在挡、根是哪个事务号。

第二步，估算影响面：根事务改了多少行，回滚大概要多久，业务能否接受这段降级。

第三步，对根连接执行 `KILL CONNECTION`，不要杀等待者。

第四步，观察 `trx_state` 是否进入 `ROLLING BACK`，以及等待行数是否下降。

第五步，确认等待清零后，再看应用侧连接池是否恢复。

第六步，把现场落盘：表名、索引、事务年龄、SQL 文本，这些是后续复盘的唯一依据。

```sql
-- 生成待处置清单：先看，再执行，绝不盲杀
SELECT CONCAT('KILL ', t.trx_mysql_thread_id, ';') AS stmt,
       t.trx_state, w.wait_age_secs, w.locked_table
FROM sys.innodb_lock_waits w
JOIN information_schema.innodb_trx t
  ON t.trx_id = w.blocking_trx_id
ORDER BY w.wait_age_secs DESC;
```

一个反直觉的点：如果根事务自己在等别人，它就不是根。

链上可能有多个事务互相咬住，这时要顺着阻塞事务号一直往上走，直到某个事务不出现在任何请求侧。

还有一条纪律：不要在业务高峰执行大范围 `KILL`。

一次杀掉几十个连接，等于人为制造一次连接风暴，重连、缓存重建、鉴权风暴会接着来。

## 六、根因分类：五类高频现场

| 根因类别 | 锁表现 | 一条验证 | 修法 |
| --- | --- | --- | --- |
| 缺索引 | 锁行数远大于修改行数 | `EXPLAIN` 看访问类型与扫描行数 | 补索引，改等值条件 |
| 长事务 | 事务年龄大，阻塞语句为空 | 按事务年龄排序 | 缩小事务，移出远程调用 |
| 无索引 UPDATE | 大量记录锁加表级 `IX` | `trx_rows_locked` 上万 | 加索引，分批更新 |
| 间隙锁范围 | 等待 `X,GAP` 或插入意向锁 | 看锁模式与被锁数据 | 调隔离级别或改访问模式 |
| DDL 的 MDL | 行锁视图为空，只读也卡 | 查表锁等待视图 | 缩窗口，让 DDL 快速失败 |

### 缺索引放大锁范围

InnoDB 的锁加在扫描到的索引记录上，不是加在最终结果上。

WHERE 走不到索引，优化器只能全表扫，扫过的每一行都要加锁。

于是“更新一条订单”实际锁住了几十万行，并发请求瞬间排队。

这类问题的特征是 `trx_rows_locked` 与 `trx_rows_modified` 严重失衡。

修复不是调大超时，而是补上合适的索引，并确认更新条件真的能命中它。

### 间隙锁与 MDL 阻塞

RR 隔离级别下，范围条件会锁住记录之间的间隙，用来防止幻读。

两个事务往同一间隙插入，第二个会拿到插入意向锁等待，严重时形成死锁。

把隔离级别调到 RC 可以去掉大部分间隙锁，但外键检查与唯一键冲突检查仍可能加锁，不能一概而论。

另外，死锁检测默认开启，环形等待会被立刻打破，真正把小问题拖成事故的，往往是没人处理的长事务。

MDL 是另一类：`ALTER TABLE` 需要排他元数据锁，它一旦排队，后续 DML 会被挡在它后面，形成插队效应。

表现是整张表突然不可用，而 `data_locks` 干干净净。

遇到这种情况，先查表锁等待视图，再决定是杀 DDL 还是杀长事务。

## 七、超时对齐：两边别互相甩锅

### 两个超时的语义

`innodb_lock_wait_timeout` 只管 InnoDB 行锁，默认 50 秒。

`lock_wait_timeout` 管元数据锁，默认 31536000 秒，也就是一年。

一个管行，一个管表结构，混为一谈是排查中最常见的错误。

应用侧还有第三个超时，而且经常被误解：连接池的 `connectionTimeout` 是“借连接”的超时，不是语句执行超时。

当所有连接都被锁等待占住，应用会在借连接这一步超时，报出来的错和 SQL 完全无关。

这就是为什么会出现“数据库没报错，应用却超时”——数据库还在安静地等，应用已经放弃。

| 参数 | 作用对象 | 默认值 | 建议 |
| --- | --- | --- | --- |
| `innodb_lock_wait_timeout` | InnoDB 行锁 | 50 秒 | OLTP 设 5-10 秒，略小于应用语句超时 |
| `lock_wait_timeout` | 元数据锁 | 31536000 秒 | DDL 会话设 3-5 秒，快速失败 |
| `max_execution_time` | 只读 SELECT | 0（不限） | 报表类查询设 3-10 秒 |
| `connectionTimeout` | 连接池借连接 | 各池不同，常见 30 秒 | 小于接口整体超时 |
| `innodb_rollback_on_timeout` | 等锁超时后的行为 | OFF | 视业务决定，ON 会回滚整个事务 |

### 参数该设多少

原则只有一条：数据库先报错，应用后报错。

如果应用 10 秒就放弃，数据库却在 50 秒后才抛 1205，那 40 秒里锁一直没释放、连接一直被占用，故障被放大。

把行锁超时设成比应用语句超时小一两秒，让错误先在数据库侧出现，日志里才有准确原因。

```sql
-- 会话级收紧等待，让数据库先于应用报错
SET SESSION innodb_lock_wait_timeout = 8;
-- DDL 会话：拿不到元数据锁就快速失败，不要排队堵住后续 DML
SET SESSION lock_wait_timeout = 5;
SELECT @@innodb_lock_wait_timeout, @@lock_wait_timeout;
```

还要注意 `innodb_rollback_on_timeout` 默认是 OFF。

这意味着等锁超时只回滚当前语句，事务依然开着，锁依然拿着。

如果应用捕获异常后没有显式回滚就把连接还回池子，下一个请求会继承一个带锁的事务，故障会以更诡异的形式复发。

## 八、防复发：告警、窗口与坑位

### 事务体积红线

治理锁等待，最终治理的是事务边界。

一条硬规则：事务内不做网络调用，不发消息，不读缓存，不 sleep。

第二条：更新必须按主键或唯一键定位，批量更新带 `LIMIT`，循环分批提交。

第三条：给事务设预算，比如单事务修改行数不超过五千、持锁时间不超过两百毫秒，超了就拆。

第四条：连接归还前必须有明确的提交或回滚，框架的自动回滚不能当作唯一保障。

### 告警脚本怎么写

锁等待的告警不能只看“有没有等待”，要看“等了多久”和“有多少人在等”。

单看数量会被瞬时抖动淹没，单看时长会漏掉大面积排队，两个阈值一起用才稳。

采样周期建议十到十五秒，采样本身要轻，一条聚合查询就够。

```python
import time, mysql.connector

SQL = "SELECT COUNT(*), COALESCE(MAX(wait_age_secs), 0) FROM sys.innodb_lock_waits"

def probe():
    conn = mysql.connector.connect(host="127.0.0.1", user="mon",
                                   password="***", database="sys")
    try:
        cur = conn.cursor()
        cur.execute(SQL)
        waits, longest = cur.fetchone()   # 等待条数 + 最长等龄
        return int(waits), int(longest)
    finally:
        conn.close()

while True:
    try:
        waits, longest = probe()
        # 双阈值：既要有量，也要有时长，压掉瞬时噪声
        if waits >= 3 and longest >= 10:
            print(f"ALERT lock_waits={waits} longest={longest}s")
    except Exception as exc:
        # 采不到数据本身也必须可见，静默比报错更危险
        print("probe failed:", exc)
    time.sleep(15)
```

采样结果建议落到一张历史表里，按分钟聚合，事后就能回答“当时等了多久、卡在哪个索引上”。

脚本里那个 `except` 不是为了容错，而是为了让“采不到数据”这件事本身可见。

监控静默比监控报错危险得多。

### DDL 窗口怎么排

DDL 要单独排窗口，不要和业务高峰抢时间。

优先用在线变更工具，把一次大改拆成多段小改，避免长时间持有元数据锁。

必须直连执行时，给会话设小 `lock_wait_timeout`，拿不到锁就立刻失败退出。

失败也要告警，因为“排队中的 DDL”比“失败的 DDL”危险得多，它会挡住后面所有 DML。

变更前后各查一次元数据锁，确认没有残留的长事务。

### 六个典型坑位

| 坑 | 表现 | 正解 |
| --- | --- | --- |
| 用 `KILL QUERY` 止血 | 语句没了，锁仍在 | 杀根连接，用 `KILL CONNECTION` |
| 只看进程列表 | 一堆 `updating`，不知道谁挡谁 | 查等待视图拿阻塞关系 |
| 超时后不复位事务 | 连接回池仍持锁，故障转移 | 捕获 1205 后显式回滚 |
| 认为 RC 没有间隙锁 | 唯一键与外键检查仍会加锁 | 看实际锁模式，别靠推断 |
| 用行锁超时管 MDL | 改参数无效，DDL 照样卡 | 用 `lock_wait_timeout` 与表锁视图 |
| 事后才查视图 | 现场已清空，返回空集 | 常驻采样，落盘留证 |

### 上线检查清单

发布前把这几条过一遍，能挡掉大部分锁事故。

- 新增或修改的 SQL，`EXPLAIN` 必须命中索引，禁止全表更新。
- 事务内禁止远程调用与批量循环，单事务行数有明确上限。
- 行锁超时小于应用语句超时，两边都有写死的数值。
- 连接池归还前保证事务已结束，异常分支也要回滚。
- DDL 走窗口与在线工具，会话级 `lock_wait_timeout` 已收紧。
- 锁等待采样与告警已接入，阈值是“时长 + 数量”双条件。
- 值班手册里有阻塞链查询 SQL 与 `KILL` 处置顺序。

最后一句经验：锁等待的现场只存在几分钟，能救你的不是更聪明的分析，而是提前埋好的采样。
