# MySQL 复制过滤规则实战：按库同步与冲突排查

> 很多团队一开始只想要一个“把主库选中几个业务库同步到从库”的需求，结果配完过滤规则后发现数据对不上，甚至从库拉到一半直接报错停摆。
> 我在一次多租户迁移里因为 `replicate-do-db` 的理解偏差，给从库少同步了两张核心订单表，直到报表对账才发现。
> 下面我把 MySQL 复制过滤的语法差异、STATEMENT 与 ROW 格式陷阱、热更新方式以及冲突排查流程，按实战顺序完整讲清楚。

## 一、复制过滤的典型业务场景

不是所有主从复制都需要全库同步。最常见的需求是多个轻量业务共用一套 MySQL 实例，只把其中两三个核心库同步到专门的分析从库或只读从库，减少无关流量。

还有一种场景是主库存在体量巨大的日志库或测试库，审计作业频繁写入大事务，把它排除掉能明显降低从库磁盘与回放延迟。过滤规则确实能省资源，但前提是配对了。

### 1.1 多库共用从库

在同实例多库共用从库时，我通常先跟业务确认清楚三件事：需要同步哪些库、这些库之间是否存在跨库关联、主库是否已经开启 ROW 格式 binlog。

跨库关联尤其容易忽略。比如订单库里的触发器或存储过程会更新用户库里的汇总表，一旦只同步订单库，从库上的汇总数据就会永远落后。

上线前我通常让 DBA 跑一遍 `information_schema` 统计，把跨库引用的存储过程、触发器、事件全部列出来，再决定需要放通的库列表。只靠口头确认几乎一定会漏。

另外还要考虑备份与恢复链路。如果从库承担了部分业务查询，过滤掉某些库后，恢复脚本里也必须显式跳过对应库，否则某天误用全量逻辑回灌会把不一致放大。

### 1.2 过滤并非万能

复制过滤在从库侧生效，主库 binlog 该写多少还是写多少。它不能解决主库 binlog 膨胀，也不能让从库绕过网络传输阶段的 IO 消耗，只能减少 SQL 线程的回放量。

我更倾向于把过滤当作**过渡隔离手段**，而不是架构设计里的长期依赖。真正需要长期拆分时，优先考虑独立实例或按业务拆分通道，而不是堆叠越来越复杂的过滤表。

还有一个容易被忽略的原因是统计监控口径。过滤后某些库的 QPS、慢查询指标在从库为零，报表和告警阈值如果不跟着调整，就会出现告警静默或误报。

我在评审方案时会把过滤规则和监控白名单一并收口，明确记录哪些指标在从库是“设计内缺失”，避免后来的人误以为是采集故障而反复排查。

| 业务需求 | 常见做法 | 过滤生效位置 | 主要代价 |
|---|---|---|---|
| 选中几库做分析从库 | `replicate-do-db` | 从库 SQL 线程 | 跨库写入易丢数据 |
| 排除超大日志库 | `replicate-ignore-db` | 从库 SQL 线程 | 库名拼写错即全量同步 |
| 只同步特定表 | `replicate-do-table` | 从库回放阶段 | 表结构变更易漏同步 |
| 多源汇聚从库 | 通道级过滤规则 | 各自复制通道 | 配置复杂、GTID 需谨慎 |

## 二、基于库与表的过滤规则语法

MySQL 的复制过滤参数主要分为库级与表级两组，支持 `do`（白名单）与 `ignore`（黑名单）两种模式。官方文档里两者通常互斥使用，混用会造成很不直观的结果。

我在评审配置时发现最多的错误不是参数名写错，而是把 `my.cnf` 里的 `[mysqld]` 与 `[mysqld-8.0]` 分组位置放乱，导致参数根本没有加载。

### 2.1 库级过滤参数

`replicate-do-db` 和 `replicate-ignore-db` 是最常用的两个库级参数。它们对一条 SQL 命中哪个库的判断方式，与当前 `binlog_format` 强相关，这是后面冲突排查的核心根源。

另一个高频混淆点是 `--replicate-wild-do-table`。它虽然名字带 `table`，但支持用通配符匹配 `db_prefix%.table_prefix%`，按库批量过滤时有时比 `replicate-do-db` 更贴近直觉。

需要注意通配符里的 `_` 和 `%` 在 `LIKE` 语义下有特殊含义，如果库名恰好含下划线，建议显式转义或者改成精确表规则，否则很容易意外匹配到其他库。

另外，库名大小写敏感性与操作系统参数有关。Linux 下 `lower_case_table_names=0` 时，`Shop_Order` 与 `shop_order` 会被视为两个库，规则写错大小写同样会造成漏同步。

### 2.2 表级过滤参数

表级规则包括 `replicate-do-table`、`replicate-ignore-table`、`replicate-wild-do-table` 与 `replicate-wild-ignore-table`，它们匹配的是完整的 `库名.表名`。

要注意表级规则对 DDL 同样生效，但像 `RENAME TABLE a TO b` 这种跨表操作，只有同时命中规则才会执行。我曾经遇到只同步新表却漏掉重命名语句，结果从库迟迟没有新表，业务查询直接报错。

```ini
[mysqld]
server-id = 102
log_bin = mysql-bin
binlog_format = ROW
gtid_mode = ON
enforce_gtid_consistency = ON

# 只同步核心业务库与指定表
replicate-wild-do-table = shop_order.%
replicate-wild-do-table = shop_user.%
replicate-ignore-table = shop_order.audit_log

# 推荐开启从库只读与异步提交校验
read_only = ON
super_read_only = ON
replica_parallel_workers = 8
```

上面的配置故意没有同时写 `replicate-do-db`，就是为了避免库级与表级规则叠加时产生歧义。经验上，**同一套过滤尽量只用一种粒度**，排查时才不会互相打架。

表级参数在 8.0 版本还可以通过性能模式直接查询生效列表，比翻配置文件可靠。建议把配置文件与运行态做一次比对，任何不一致都要当成告警处理。

如果确实需要库级与表级同时存在，比如白名单选库再用黑名单排除其中某张大表，务必在测试库写三条不同路径的 SQL 验证：默认库命中、全限定表名未命中、被忽略表不写入。

| 参数名 | 匹配粒度 | 支持通配符 | 典型用途 |
|---|---|---|---|
| `replicate-do-db` | 当前默认库 | 否 | 简单整库白名单 |
| `replicate-ignore-db` | 当前默认库 | 否 | 排除日志或测试库 |
| `replicate-do-table` | `库.表` 精确匹配 | 否 | 少量核心表同步 |
| `replicate-wild-do-table` | `库.表` 模式匹配 | 是 | 按库前缀批量同步 |

## 三、语句与行模式的差异陷阱

同样一条 `UPDATE` 语句，在 STATEMENT 格式和 ROW 格式下经过过滤规则，结果可能完全不同。理解这一点，才能解释为什么“配置一模一样，主从却少了一半数据”。

在 ROW 格式下，事件记录的是每一行变更，过滤判断看的是**这条行事件所属的库名**，与你 `USE` 了哪个库无关；而 STATEMENT 格式看的是语句执行时的默认库。

### 3.1 默认库判定差异

举个真实例子：会话当前在 `default` 库，执行 `UPDATE shop_order.t_order SET status = 1 WHERE id = 9`。如果配置了 `replicate-do-db = shop_order`，STATEMENT 格式下因为默认库是 `default`，这条更新会被直接忽略。

ROW 格式下则不同，行事件自带表映射信息，过滤按 `shop_order` 判断，因此能正常同步。这个差异在维护老系统时非常致命，因为老代码大量使用带库名前缀的全限定 SQL。

### 3.2 跨库更新行为

跨库事务和跨库存储过程会让问题更隐蔽。一个存储过程 `shop_order.close_order` 内部先更新订单表，再更新 `shop_user.balance`，在 STATEMENT 格式下整个调用块的默认库判断仅看调用入口那一条。

我把这个处理链路画成了流程图，排查误过滤时建议对照事件写入与路由阶段逐段核对：

```mermaid
flowchart LR
    A[主库执行 SQL] --> B{binlog_format 判断}
    B -- STATEMENT --> C[读取执行时默认库]
    C --> D{命中 do-db 白名单}
    D -- 否 --> Z[从库跳过该语句]
    D -- 是 --> Y[SQL 线程回放]
    B -- ROW --> E[解析行事件所属表库名]
    E --> F{命中表或库过滤规则}
    F -- 否 --> Z
    F -- 是 --> Y
    Y --> G[提交并推进 GTID 或位点]
```

为了验证默认库判定行为，我通常会在测试实例上专门建一个最小复现脚本，用两条写法相反的 SQL 观察从库数据：

```sql
-- 会话默认库为 test_db，以下更新在 STATEMENT 下易被误过滤
USE test_db;
UPDATE shop_order.t_order SET status = 2, updated_at = NOW() WHERE id = 1001;

-- 切换到目标库后再执行，STATEMENT 与 ROW 结果趋于一致
USE shop_order;
UPDATE t_order SET status = 2, updated_at = NOW() WHERE id = 1001;

-- 查看从库当前过滤规则与线程状态
SHOW REPLICA STATUS\G
SELECT @@global.replicate_do_db, @@global.replicate_wild_do_table;
```

实测结论很明确：只要业务涉及跨库写入，就坚持使用 `ROW` 格式并配合表级或库级过滤，同时禁止在同一个复制通道里混用两种库判定规则。

在 ROW 格式下还有一个细节容易忽略：`row` 镜像默认记录全部列值，改成 `minimal` 虽能减小 binlog，但部分依赖旧行值的下游消费工具会受影响，过滤规则本身不受镜像模式影响。

从性能角度看，ROW 格式配合过滤会让从库只回放命中的行变更，CPU 与磁盘写入压力明显更小。只要主从版本一致且工具链兼容，它几乎总是更稳妥的选择。

## 四、复制过滤规则热更新实战

很多运维同学以为修改过滤规则必须重启从库实例，其实 MySQL 早已支持通过 `CHANGE REPLICATION FILTER` 在线调整，不需要重启进程。

不过热更新有严格的限制条件，草率执行同样会把复制通道搞停。我的操作原则是先停 SQL 线程，再变更规则，核对后再启动并观察错误日志。

### 4.1 动态修改过滤器

在线修改时，先执行 `STOP REPLICA SQL_THREAD`，再执行 `CHANGE REPLICATION FILTER`，最后重新启动 SQL 线程。整个过程 IO 线程可以继续拉取 binlog，中断窗口通常只有几秒。

需要注意，该语句会把指定的过滤维度整体覆盖，而不是追加。比如原本有两条 `REPLICATE_WILD_DO_TABLE`，新语句只写了一条，剩下那条就会被清掉，所以务必一次写全。

### 4.2 重启与持久化

热更新只作用于当前运行实例，一旦重启，配置会回退到 `my.cnf` 或复制通道表里持久化的定义。我习惯把最终规则同步写回配置文件，并在变更单里附上 diff，避免下次重启出现“规则凭空消失”的事故。

下面这段 Shell 脚本用于变更前后抓取当前规则并写入备份，方便快速回滚：

```bash
#!/usr/bin/env bash
set -euo pipefail

DB_HOST="${DB_HOST:-127.0.0.1}"
DB_PORT="${DB_PORT:-3306}"
BACKUP="/var/backups/mysql-filter-$(date +%Y%m%d%H%M).txt"

mysql -h"$DB_HOST" -P"$DB_PORT" -uroot -p"$MYSQL_ROOT_PWD" -e "
  STOP REPLICA SQL_THREAD;
  SHOW REPLICA STATUS\G
  SELECT CHANNEL_NAME, FILTER_NAME, FILTER_RULE
  FROM performance_schema.replication_applier_filters\G
" > "$BACKUP"

mysql -h"$DB_HOST" -P"$DB_PORT" -uroot -p"$MYSQL_ROOT_PWD" -e "
  CHANGE REPLICATION FILTER
    REPLICATE_WILD_DO_TABLE = ('shop_order.%', 'shop_user.%')
    FOR CHANNEL 'group_replication_applier';
  START REPLICA SQL_THREAD;
"
echo "filter updated, backup at $BACKUP"
```

脚本最后那行 `FOR CHANNEL` 在多源复制场景里不能省。之前有同事漏写通道名，规则只加到了默认通道，导致另一个租户通道仍然全量回放，白白多消耗了双倍磁盘。

热更新完毕后的五分钟是观察窗口。我会盯住 `Seconds_Behind_Source`、`Last_SQL_Errno` 和 `performance_schema` 里的过滤规则三项，确认新规则已生效且没有意外跳过业务事务。

如果从库开启了并行回放，变更规则前最好等延迟降到一秒以内再停 SQL 线程。在堆积大量事务时强行改规则，重启后容易出现回放顺序与旧规则预期不一致的风险。

## 五、主从数据冲突排查路径

复制过滤配置错误引发的故障，表现出来的症状五花八门：有的是从库缺数据，有的是直接 `1032` 找不到行，还有的是 `1062` 主键冲突停库。

### 5.1 定位报错事件

遇到 `Last_SQL_Error` 非空时，第一件事不是盲目跳过，而是把报错前后几条 relay log 事件导出，确认问题 SQL 是否属于被过滤的库或表。

我会同时查 `performance_schema.replication_applier_status_by_worker` 看并行回放里具体哪个 worker 失败，以及 `SHOW REPLICA STATUS` 中的 `Retrieved_Gtid_Set` 与 `Executed_Gtid_Set` 差值，快速判断落后事务量。

### 5.2 跳过事务风险评估

`SOURCE_POS_WAIT` 和跳过单个 GTID 能救急，但会造成永久性的数据缺失，谁也无法保证后续 UPDATE 不会因此报错。我的原则是：**只有确认该事务来自被排除库或可安全丢弃时，才允许跳过**。

如果被过滤掉的是业务表，正确动作是暂停从库、从主库补数并校准位点，而不是硬跳。很多时候错误日志里的一行报错，就足以还原过滤规则生效前后的边界。

下面是一段真实的从库错误日志片段，报错里的表名和最后执行的 SQL 是定位过滤遗漏最快的入口：

```text
2026-12-28T03:41:09.512Z 14 [ERROR] [MY-010584] [Repl] Slave SQL for channel '':
 Worker 1 failed executing transaction 'a7f2c1d9-...:10482' at master log mysql-bin.000318,
 end_log_pos 882104; Could not execute Update_rows event on table shop_order.t_order;
 Can't find record in 't_order', Error_code: 1032; handler error HA_ERR_KEY_NOT_FOUND;
 the event's master log mysql-bin.000318, end_log_pos 882104
```

看到 `HA_ERR_KEY_NOT_FOUND` 且表名正是核心订单表时，优先怀疑前面某个事务被过滤跳过，导致从库缺少这条订单记录，再叠加后续更新就立刻触发 1032。

下面的 YAML 是一份我配给 Prometheus 的复制过滤告警规则示例，用来提前发现延迟与规则漂移：

```yaml
groups:
  - name: mysql-replication-filter
    rules:
      - alert: ReplicaSQLThreadStopped
        expr: mysql_slave_status_slave_sql_running == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "从库 SQL 线程停止，请检查是否由过滤冲突导致"
      - alert: ReplicaFilterLagHigh
        expr: mysql_slave_status_seconds_behind_master > 120
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "复制延迟持续超过 120 秒，排查大事务或过滤规则"
```

配好告警只能缩短发现时间，真正解决问题还是要靠清晰的排查路径。我习惯把冲突分为四个维度确认：规则是否生效、格式是否匹配、数据是否一致、事务是否被跳过。

```python
import subprocess, json

def inspect_replica(host: str, port: int, user: str, password: str):
    sql = (
        "SHOW REPLICA STATUS\\G; "
        "SELECT FILTER_NAME, FILTER_RULE "
        "FROM performance_schema.replication_applier_filters;"
    )
    out = subprocess.check_output(
        ["mysql", f"-h{host}", f"-P{port}", f"-u{user}", f"-p{password}", "-e", sql],
        text=True,
    )
    for key in ("Relay_Log_File", "Exec_Master_Log_Pos", "Last_SQL_Error",
                "Retrieved_Gtid_Set", "Executed_Gtid_Set"):
        for line in out.splitlines():
            if line.strip().startswith(key):
                print(line.strip())
    return out

if __name__ == "__main__":
    inspect_replica("127.0.0.1", 3306, "root", "secret")
```

我一般先跑这段检查脚本确认位点和错误信息，再对照业务表行数，避免一上来就在线上执行跳过命令。

| 冲突类型 | 典型错误码 | 常见诱因 | 正确处理方式 |
|---|---|---|---|
| 从库缺行 | `1032` | 过滤规则漏掉某表更新 | 暂停回放，主库补数后校准 |
| 主键冲突 | `1062` | 误写从库或规则不一致 | 比对差异行，修复后继续 |
| 表不存在 | `1146` | DDL 被表级过滤忽略 | 手工补表结构并记录规则 |
| GTID 缺失 | 事务提示缺失 | 过滤导致事务未执行 | 评估影响后再补事务或重建从库 |

## 六、GTID 模式下过滤注意事项

开启 `gtid_mode=ON` 后，复制过滤从单纯的“跳过事件”升级成了“有些 GTID 虽然被接收却没有真正执行”，会带来新的约束。

### 6.1 事务缺失风险

在 GTID 模式下，如果从库执行了过滤规则，对应事务的 GTID 仍会写入 `mysql.gtid_executed`，表面看位点连续，主从校验却可能发现数据不一致。

更麻烦的是当过滤规则前后不一致时，后续依赖该行数据的 UPDATE 可能直接报错，或者切换主库时新主库缺少这些事务记录导致数据丢失。因此任何过滤变更都要纳入严格变更管理。

### 6.2 多源复制约束

多源复制里每个通道都可以有自己的过滤规则，但不同通道写入同一张表极易冲突。我的建议是不同通道必须严格隔离库名，并在配置时给每个通道显式声明 `FOR CHANNEL`。

如果主从两端 GTID 模式不一致，或者主库存在匿名事务，过滤规则往往无法按预期生效。上线前必须用 `SELECT @@gtid_mode` 两侧核对，确认都是 `ON` 或都是 `OFF`。

```sql
-- 检查 GTID 模式与已执行事务区间
SELECT @@global.gtid_mode, @@global.enforce_gtid_consistency;
SELECT @@global.server_uuid, @@global.gtid_executed;

-- 定位被跳过或缺失的事务（需打开 GTID 一致性检查）
SELECT * FROM performance_schema.replication_applier_status_by_worker
WHERE LAST_ERROR_NUMBER <> 0\G

-- 校验目标库与主库表行数差异（抽样示例）
SELECT COUNT(*) AS order_cnt FROM shop_order.t_order;
SELECT COUNT(*) AS user_cnt FROM shop_user.t_account;
```

我会把最后两条行数核验写进每日巡检任务，一旦三分钟内差异超过阈值就立刻告警，因为过滤型事故常常是“静默少数据”，不会马上触发报错。

除了行数，我还会定期对核心表做 `CHECKSUM TABLE` 比对。主从数据量上亿时全表校验代价太高，通常选择按主键区间抽样，或者按时间分区检查最近七天的数据。

另一个容易被跳过的问题是主从参数一致性。过滤场景下我要求 `binlog_row_image`、`gtid_mode`、字符集、时区四项在主从完全一致，任意一项不同都可能让本应命中的事件被误判。

## 七、线上误过滤事故复盘记录

前面提到的那次少同步事故，值得完整复盘一下。当时是从一个 12 库共用实例迁移到分析从库，业务方只要求同步订单与用户库。

### 7.1 整库未同步后果

开发同事在 `my.cnf` 里写了 `replicate-ignore-db = test`，却把另一条 `replicate-do-db = shop_order` 误放到了 `[mysqld-5.7]` 分组下，升级到 8.0 后参数被静默忽略。

结果复制通道刚开始正常，因为没有任何有效过滤；上线两天后清理配置时，另一名同事只保留了 `replicate-ignore-db`，订单库瞬间停止同步。报表端当天跑了 14 个小时才发现数据停在两天前。

### 7.2 回补与校验方案

事故处理分四步：先停掉分析端定时任务，再把从库 GTID 点位对齐到切规则前的边界，接着用 `mysqldump --single-transaction` 补齐缺失库，最后逐表做校验和比对。

下面这段 Python 脚本用于比对主从指定表的行数与主键最大值，适合在补齐数据后做回归验证：

```python
import pymysql

PAIRS = [
    ("shop_order", "t_order"),
    ("shop_user", "t_account"),
]

def table_fingerprint(conn, db: str, tbl: str):
    with conn.cursor() as cur:
        cur.execute(f"SELECT COUNT(*), COALESCE(MAX(id), 0) FROM `{db}`.`{tbl}`")
        return cur.fetchone()

def compare(master_cfg: dict, replica_cfg: dict):
    m = pymysql.connect(**master_cfg)
    r = pymysql.connect(**replica_cfg)
    for db, tbl in PAIRS:
        a, b = table_fingerprint(m, db, tbl), table_fingerprint(r, db, tbl)
        status = "OK" if a == b else "DIFF"
        print(f"{status} {db}.{tbl} master={a} replica={b}")
    m.close(); r.close()
```

上线之后，我们把所有过滤规则统一收口到配置管理平台，并在从库启动脚本里增加了规则加载自检，防止再次出现“配置写了但没生效”的静默事故。

补数完成也不能立刻恢复，还要观察一个完整业务周期，特别是凌晨批量任务和月末结账脚本。批量任务往往含大事务与跨库更新，是暴露过滤遗漏的放大镜。

那次事故之后我们增加了巡检脚本，每天早上自动比对主从核心表行数并把结果推送到值班群。连续三个月没有再出现静默少数据，排查历史也变得可追溯。

## 八、六个高频坑与上线检查清单

复盘完几起事故，我把最容易造成主从不一致的问题整理成下表。每一条都是实打实踩过的坑，修改过滤规则前请逐条对照。

| 序号 | 高频坑点 | 后果 | 规避办法 |
|---|---|---|---|
| 1 | 未确认 `binlog_format` 就配库过滤 | STATEMENT 下跨库语句漏同步 | 统一 ROW 格式并复测 |
| 2 | `do` 与 `ignore` 规则随意混用 | 规则互斥，行为难预期 | 同一通道只用一种粒度 |
| 3 | 热更新只写部分通配表名 | 旧的其余规则被整体覆盖 | 先查全集，再整批提交 |
| 4 | 多源复制漏写 `FOR CHANNEL` | 规则只生效于默认通道 | 每条语句显式指定通道 |
| 5 | 报错不评估直接跳过 GTID | 隐性缺数据、后续更新报错 | 先查事件来源，再决定 |
| 6 | 把过滤当作长期架构隔离 | 跨库依赖与 DDL 持续踩坑 | 中长期拆分独立实例 |

### 上线前检查清单

任何涉及复制过滤的变更，包括新增库、排除表、调整通道，我都会在发布前逐项核对：

- [ ] 已确认主从两侧 `binlog_format` 均为 `ROW`，且 `gtid_mode` 一致。
- [ ] 已梳理目标库是否被触发器、视图或存储过程跨库引用。
- [ ] `my.cnf` 中过滤参数位于正确分组，重启后能自动加载。
- [ ] 动态变更前已备份 `replication_applier_filters` 与当前位点。
- [ ] 多源复制场景下每条 `CHANGE REPLICATION FILTER` 均带通道名。
- [ ] 变更后检查 `SHOW REPLICA STATUS` 无错误，延迟在正常区间。
- [ ] 抽查核心表行数与主键最大值，确认主从一致。
- [ ] 监控告警覆盖 SQL 线程停止、错误码与延迟突变。
- [ ] DDL 变更流程已通知 DBA，避免过滤导致表结构不同步。
- [ ] 已记录本次规则变更人与回滚命令，归档到变更单。
