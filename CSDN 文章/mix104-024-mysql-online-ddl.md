# MySQL 在线 DDL 实战：Online DDL、gh-ost 与 pt-osc 对比

> 去年一个周二上午十一点，有位研发同学觉得给订单表把 `remark` 字段从 `VARCHAR(128)` 扩到 `VARCHAR(512)` 只是个“无害小改动”，直接在生产主库敲下了 `ALTER TABLE`。三分钟后，下单接口大面积 504，活跃连接数从 60 飙到 520，业务停摆了整整 14 分钟。原因很经典：一条 `ALTER TABLE` 碰上了跨字节长度阈值触发表重建，加上一条未提交的报表长事务，瞬间引发了 MDL 元数据锁雪崩。

对 DBA 和后端工程师来说，1 亿行以上大表的结构变更永远是最让人手心冒汗的操作之一。这篇文章结合我们维护 1.8 亿行核心订单库的实战经验，把 MySQL 原生 Online DDL、`pt-online-schema-change`（简称 pt-osc）和 `gh-ost` 三大方案的底层机制、适用边界、生产命令、限流监控和回滚预案彻底讲透。

## 一、大表变更事故与锁等待机理

### 1.1 一条改列语句引发的雪崩

很多同学有个误区，以为 MySQL 8.0 已经支持 `INSTANT` 和 `INPLACE`，只要不锁表就能放心执行。实际上在 utf8mb4 字符集下，一个字符最多占 4 个字节。

`VARCHAR(128)` 最大占 512 字节，只要 2 个字节存长度头；而 `VARCHAR(512)` 最大占 2,048 字节，长度头同样是 2 字节，看似能走原地修改。可当时那张表用的是更老的 `VARCHAR(60)` 扩到 `VARCHAR(100)`，从 240 字节跨过 255 字节阈值，长度头从 1 字节变成 2 字节，直接退化成了必须拷贝整张表的 `COPY` 算法。

偏偏当时主库上有一条后台对账 SQL 执行了 4 分钟还没提交，它持有着订单表的 MDL 读锁。`ALTER TABLE` 申请不到 MDL 写锁，只好在队列里原地等待。

### 1.2 MDL元数据锁排队与放大

MySQL 的元数据锁（MDL）有一个极易杀人的公平队列机制：**一旦有 MDL 写锁在排队，后续所有新进来的普通 SELECT、INSERT、UPDATE 读锁请求都会被堵在这个写锁后面**。

也就是说，真正堵死业务的往往不是 `ALTER TABLE` 正在拷贝数据，而是“它想拿写锁却拿不到”的那几十秒。下面这段排查 SQL 是我们应急预案里的第一反应，必须在 10 秒内定位到源头会话。

```sql
-- 1. 查看正在等待和持有元数据锁的会话
SELECT
  ml.OBJECT_SCHEMA, ml.OBJECT_NAME, ml.LOCK_TYPE,
  ml.LOCK_STATUS, t.PROCESSLIST_ID, t.PROCESSLIST_TIME,
  LEFT(t.PROCESSLIST_INFO, 120) AS sql_text
FROM performance_schema.metadata_locks ml
JOIN performance_schema.threads t ON ml.OWNER_THREAD_ID = t.THREAD_ID
WHERE ml.OBJECT_SCHEMA = 'trade_db' AND ml.OBJECT_NAME = 'orders';

-- 2. 查出运行时间超过 10 秒的未提交长事务
SELECT trx_id, trx_mysql_thread_id, trx_started, trx_state, trx_query
FROM information_schema.innodb_trx
WHERE TIME_TO_SEC(TIMEDIFF(NOW(), trx_started)) > 10
ORDER BY trx_started ASC;
```

应急处置顺序永远是：**先看能否立刻 `KILL` 掉那条 `ALTER TABLE` 释放排队，再评估要不要杀掉长事务**。切忌盲目连杀业务连接，那样只会让连接池重试 storm 进一步放大故障。

## 二、OnlineDDL三种算法深度解析

### 2.1 INSTANT秒级变更边界

MySQL 8.0 引入了 `ALGORITHM=INSTANT`，这是所有变更方案里的最高优先级。它只修改数据字典（Data Dictionary）里的元数据，完全不拷贝数据文件，哪怕表有 10 亿行也能在几十毫秒内完成。

但 `INSTANT` 并不是万能的。早期 8.0.12 仅支持在表尾加列；升级到 MySQL 8.0.29 之后才支持在任意位置加列与删列。而且它依然有硬限制：表行格式不能是 `COMPRESSED`，不能包含全文索引，连续 `INSTANT` 修改次数（`total_row_versions`）上限为 64 次，超了必须做一次表重建清零。

实战中最稳妥的习惯，是显式带上 `ALGORITHM=INSTANT` 试跑。如果不支持，MySQL 会瞬间报错退出，绝不会偷偷退化成锁表拷贝。

### 2.2 INPLACE与COPY差异

当操作不支持 `INSTANT` 时，就退到了 `INPLACE`（原地变更）和 `COPY`（整表拷贝）。两者最核心的差别在于是否需要重建临时表并经由 Server 层逐行搬运数据。

`INPLACE` 在 InnoDB 存储引擎层直接完成，例如创建二级索引、修改列默认值、删外键等。虽然名叫“原地”，但重建索引或 `OPTIMIZE TABLE` 依然会消耗大量磁盘空间和 IO，而且在**开始和结束的两个瞬间依然需要短暂获取 MDL 写锁**。

`COPY` 则是老派的锁表大杀器：在 Server 层建一张临时表，持锁期间禁止所有写入，一行行拷完再 rename。在线上核心表，**只要发现必须走 `COPY`，就直接禁止用原生 `ALTER TABLE`**。

| 变更操作类型 | MySQL 8.0.29+ 默认算法 | 阻塞并发 DML 吗 | 推荐执行方式 |
| --- | --- | --- | --- |
| 表尾或任意位置加列 | `INSTANT` | 否（仅瞬间 MDL） | 原生 + `ALGORITHM=INSTANT` |
| 删除普通列 | `INSTANT` | 否（最多 64 次） | 原生 + `ALGORITHM=INSTANT` |
| 新增二级索引 / 联合索引 | `INPLACE` | 否（`LOCK=NONE`） | 小表原生，大表 gh-ost |
| 删除二级索引 | `INPLACE` | 否（几乎瞬时） | 原生 + `LOCK=NONE` |
| `VARCHAR` 扩长不跨 255B | `INPLACE` | 否 | 原生 + `LOCK=NONE` |
| `VARCHAR` 扩长跨 255B | `COPY` | 是（严禁直跑） | 必须用 `gh-ost` 或 `pt-osc` |
| 修改字段数据类型（INT→BIGINT） | `COPY` | 是（严禁直跑） | 必须用 `gh-ost` 或 `pt-osc` |

### 2.3 并发DML与日志缓冲限制

使用原生 Online DDL 时，如果表上并发写入很猛，InnoDB 会把 DDL 执行期间产生的增量 DML 变更先暂存在 `innodb_online_alter_log_max_size` 缓冲区里，等主体完成再回放追平。

这个参数默认只有 **128MB**。在我们一次给 6,000 万行流水表加索引的实战里，早高峰 15 分钟产生的增量日志轻松突破 160MB，直接报错 `ERROR 1799: Creating index 'idx_biz' required more than 'innodb_online_alter_log_max_size' bytes`，白跑了十几分钟。

因此，走原生 `INPLACE` 前，建议显式锁死算法和无锁选项，并在会话级或全局按需评估日志缓冲容量。

```sql
-- 严格禁止静默降级为 COPY 或锁表：若不支持则立即报错
ALTER TABLE trade_db.orders
  ADD INDEX idx_user_created (user_id, created_at),
  ALGORITHM=INPLACE,
  LOCK=NONE;

-- 高写入表执行 INPLACE 前临时检查/评估缓冲上限（默认 128MB）
SHOW VARIABLES LIKE 'innodb_online_alter_log_max_size';
SET GLOBAL innodb_online_alter_log_max_size = 1073741824; -- 1GB

-- 优先试探秒级 INSTANT 变更
ALTER TABLE trade_db.orders
  ADD COLUMN channel_code VARCHAR(32) NOT NULL DEFAULT '' COMMENT '渠道编码',
  ALGORITHM=INSTANT;
```

还有个大坑：原生 Online DDL **无法在执行过程中动态暂停或限流**，也没有原生的从库延迟保护。一旦主库 IO 被打满、从库延迟飙到几分钟，你除了 `KILL` 掉重头再来别无选择。

## 三、pt-osc触发器原理与风险

### 3.1 影子表与三触发器工作流

为了解决原生 DDL 无法限流和 `COPY` 锁表问题，Percona 推出的 `pt-online-schema-change` 流行了十几年。它的思路非常直白：用空间换可用性，在旁路建一张新结构的影子表。

具体分四步走：第一，创建 `_orders_new` 空表并应用新 DDL；第二，在原表 `orders` 上创建三个触发器，分别拦截 `INSERT`、`UPDATE`、`DELETE` 同步写入影子表；第三，按 chunk 分批把历史老数据 `INSERT LOW_PRIORITY IGNORE INTO` 拷进影子表；第四，执行原子的 `RENAME TABLE orders TO _orders_old, _orders_new TO orders`，完成后删触发器和旧表。

下面是一条带完整安全阈值的 `pt-osc` 标准执行命令模板。

```bash
pt-online-schema-change \
  --host=10.20.30.10 --port=3306 --user=ddl_ops --ask-pass \
  D=trade_db,t=orders \
  --alter="MODIFY COLUMN remark VARCHAR(512) NOT NULL DEFAULT ''" \
  --chunk-size=1000 \
  --max-load="Threads_running=40" \
  --critical-load="Threads_running=80" \
  --max-lag=3 \
  --check-slave-lag="h=10.20.30.11,P=3306" \
  --check-interval=1 \
  --lock-wait-timeout=3 \
  --dry-run
```

注意一定要先跑 `--dry-run` 看清校验结果，确认无误后再改成 `--execute`。同时强烈建议加上 `--lock-wait-timeout=3`，避免在切表或挂触发器那一刻拿不到 MDL 锁就把主库堵死。

### 3.2 级联锁竞争与主库压力

`pt-osc` 最大的硬伤就在那三个触发器上。每一次业务写入订单表，现在都要在**同一个事务里额外执行一次影子表写操作**，这意味着主库的写事务耗时几乎翻倍、InnoDB 行锁和自增锁争用明显加剧。

更麻烦的是，如果在变更高峰期遭遇并发死锁，触发器和主业务 SQL 互相咬住，业务代码会直接收到莫名其妙的 `Deadlock found` 或锁超时报错。如果原表本身已经存在业务触发器，`pt-osc` 更是直接罢工，因为 MySQL 同一时机不支持冲突的多触发器。

另外，`pt-osc` 只能“整体限速”，一旦决定中止，触发器会残留在原表或清理阶段需要拿锁。这也是为什么我们后来逐步把核心大表从 `pt-osc` 迁到了 `gh-ost`。

## 四、gh-ost无触发器机制与优势

### 4.1 基于binlog的异步回放

GitHub 开源的 `gh-ost` 换了一条彻底优雅的架构路线：**完全不用触发器**。它把自己伪装成一台 MySQL 从库，挂载到主库或某台从库上拉取 `ROW` 格式（RBR）的 binlog。

这样一来，业务对原表的每一次增删改完全零感知，主库写事务不会多出半点同步触发器开销。`gh-ost` 在独立的 Go 进程里按序解析 binlog 事件，和存量行拷贝协程汇合后，统一以单线程受控速率回放到影子表 `_orders_gho` 中。

```mermaid
flowchart LR
    App[业务写入请求] --> Master[(MySQL 主库原表)]
    Master -->|ROW 格式 binlog| Binlog[binlog 事件流]
    Binlog --> GhostProc[gh-ost Go 进程]
    Master -.->|低速分批读取存量行| GhostProc
    GhostProc -->|单线程受控写入| GhostTbl[(影子表 _orders_gho)]
    Replica[(监控从库延迟)] -.->|心跳探测与限流| GhostProc
    Flag[panic / postpone 文件] -.->|人工暂停与切表开关| GhostProc
    GhostProc -->|最终原子 RENAME| Cutover[无损切表完成]
```

这张图里最值得注意的组件是虚线右侧的两个开关文件。它们让整个 DDL 过程从“黑盒祈祷”变成了“随时可刹车、可审计、可定点切表”的受控工程操作。

### 4.2 原子切换与可暂停特性

`gh-ost` 的切表（cut-over）同样是教科书级设计：它默认使用两阶段原子切换协议，通过 `_orders_del` 哨兵表确保不会丢失哪怕一条 binlog 增量，同时避免旧连接误写入空窗表。

更重要的是它的运维友好度。变更过程中随时可以通过 Unix socket 在线修改 `chunk-size`、`max-lag-millis`、`max-load`，或者直接敲 `throttle` 暂停回放。哪怕做到 90% 突然赶上业务秒杀，敲一行暂停命令，主库压力一秒归零，秒杀结束再 `no-throttle` 无缝接着跑，不用像原生 DDL 那样前功尽弃。

当然 `gh-ost` 也有前置门槛：必须开启 `binlog_format=ROW` 与 `binlog_row_image=FULL`；不支持带外键约束的表；会多占用一份与原表同级的磁盘空间，并且切表瞬间依然需要极短暂的 MDL 锁。

## 五、三种方案核心维度横向对比

### 5.1 锁影响与主库开销对比

选型最怕凭感觉，把三个方案拉到同一张对比表里看清各自的物理边界，决策就会非常清晰。

| 对比维度 | 原生 Online DDL | `pt-osc` | `gh-ost` |
| --- | --- | --- | --- |
| 实现机制 | 存储引擎内部重建 | 影子表 + 3 个触发器 | 影子表 + binlog 异步解析 |
| 对业务写入额外开销 | 极低（缓冲回放） | 高（写放大约 2 倍，同事务） | 低（异步脱离业务事务） |
| 锁影响与风险 | `COPY` 全锁；`INPLACE` 首尾 MDL | 挂/删触发器与切表需 MDL | 仅切表瞬间需 MDL |
| 动态暂停与在线调参 | 不支持 | 有限支持（依赖重启/阈值） | 原生支持（Unix socket 秒控） |
| 主从延迟保护 | 无 | 支持（`--max-lag`） | 支持且极灵敏（心跳表探测） |
| 人工控制切表窗口 | 不支持 | 不支持 | 支持 `--postpone-cut-over` |
| 外键与已有触发器 | 原生支持外键 | 不支持已有触发器 | 不支持外键（默认拒跑） |
| Binlog 格式要求 | 无特殊要求 | 无特殊要求 | 必须 `ROW` + `FULL` |
| 磁盘空间开销 | 重建类约 1x 原表 | 约 1x 原表 + undo/binlog | 约 1x 原表 + 额外 binlog |

### 5.2 不同表规模的选型矩阵

我们团队内部把数据库变更做成了分级规范，研发提单时直接对号入座，不需要每次开评审会吵架。

| 表体积 / 写 QPS 场景 | 操作类型 | 首选方案 | 备注说明 |
| --- | --- | --- | --- |
| 任意大小（MySQL 8.0.29+） | 加列 / 删列 | 原生 `ALGORITHM=INSTANT` | 优先检查 `total_row_versions < 64` |
| < 1,000 万行且 < 10GB | 加索引 / 改默认值 | 原生 `INPLACE, LOCK=NONE` | 低峰期执行，显式禁降级 COPY |
| 1,000 万～1 亿行，中低写入 | 改列类型 / 跨 255B | `gh-ost`（从库读流） | 优先避开业务早晚高峰 |
| > 1 亿行或高写入核心表 | 加索引 / 改列 / 回收碎片 | `gh-ost` + 定点切表 | 必挂 `postpone` 人工确认切表 |
| 存在外键且暂无法解耦 | 复杂表重建 | `pt-osc` 或停机窗口 | 先评估是否能下线历史外键 |

下面再分享一次我们用 1.8 亿行（约 96GB）订单表在预发压测环境（持续 1,200 写 QPS）加联合索引的实测数据。

| 实测指标（1.8 亿行 / 96GB） | 原生 `INPLACE` | `pt-osc` | `gh-ost` |
| --- | --- | --- | --- |
| 总耗时 | 41 分钟 | 68 分钟 | 79 分钟 |
| 业务写接口 P99 延迟波动 | +18% | +92%（偶发死锁） | +9% |
| 从库延迟峰值 | 14 秒（结束回放尖刺） | 2.6 秒 | 1.1 秒 |
| 是否可随时暂停避开高峰 | 否 | 否 | 是 |

可以看到，**`gh-ost` 虽然总耗时最长，但它换来的是几乎贴地的业务延迟和极度平稳的主从复制曲线**。对核心交易库来说，慢 30 分钟远比线上抖 30 秒划算得多。

## 六、生产级gh-ost变更参数与流程

### 6.1 变更前基线与容量核查

每次大表变更前，我们禁止手敲命令行盲跑，必须先跑一遍前置预检脚本，核查磁盘水位、主从复制健康度、长事务和外键约束。

```python
import pymysql

def preflight(cfg, db, tbl):
    conn = pymysql.connect(**cfg)
    with conn.cursor() as c:
        c.execute("SHOW VARIABLES LIKE 'binlog_format'")
        assert c.fetchone()[1] == "ROW"
        c.execute(
            "SELECT (DATA_LENGTH+INDEX_LENGTH)/1073741824 FROM "
            "information_schema.TABLES WHERE TABLE_SCHEMA=%s AND TABLE_NAME=%s",
            (db, tbl),
        )
        gb = float(c.fetchone()[0])
        c.execute(
            "SELECT COUNT(*) FROM information_schema.KEY_COLUMN_USAGE "
            "WHERE TABLE_SCHEMA=%s AND TABLE_NAME=%s AND REFERENCED_TABLE_NAME IS NOT NULL",
            (db, tbl),
        )
        assert c.fetchone()[0] == 0, "含外键"
        print(f"OK {gb:.1f}GB need>={gb*2.5:.1f}GB")
```

磁盘预留标准是原表体积的 **2.5 倍**：一份影子表、一份临时 binlog/undo 膨胀缓冲、再留一点安全余量防止触发 `ENOSPC` 只读锁定。

### 6.2 gh-ost标准执行模板

下面这组参数是我们在几十次亿级表实战后固化下来的生产模板，先不加 `--execute` 试跑一次，核对完所有打印日志后再正式拉起。

```bash
gh-ost \
  --max-load=Threads_running=35 \
  --critical-load=Threads_running=70 \
  --chunk-size=500 \
  --max-lag-millis=1500 \
  --throttle-control-replicas="10.20.30.11:3306,10.20.30.12:3306" \
  --host=10.20.30.10 --port=3306 --user=ddl_ops --password="$DB_PASS" \
  --database=trade_db --table=orders \
  --alter="ADD INDEX idx_merchant_status (merchant_id, status, created_at)" \
  --assume-rbr \
  --exact-rowcount \
  --concurrent-rowcount \
  --postpone-cut-over-flag-file=/tmp/gh-ost.orders.postpone \
  --panic-flag-file=/tmp/gh-ost.orders.panic \
  --serve-socket-file=/tmp/gh-ost.orders.sock \
  --cut-over-lock-timeout-seconds=5 \
  --default-retries=60 \
  --execute
```

几个关键参数的取舍值得单独交代。第一，把 `--chunk-size` 控制在 500～1,000，单批小一点对主库 IO 抖动更友好。第二，一定要配置 `--cut-over-lock-timeout-seconds=5`，万一碰上长查询拿不到 MDL 锁就自动回退等下次重试，而不是无限期堵死业务。

第三，在 **RDS 云数据库环境**或只读从库压力允许时，也可以改用 `--allow-on-master` 配合 `--throttle-control-replicas` 直连主库（部分托管 RDS 限制从库 binlog 拉取），但切记先在测试实例验证权限。

### 6.3 切表窗口与回滚预案设计

加上 `--postpone-cut-over-flag-file` 后，`gh-ost` 拷贝完 100% 数据并不会贸然切换，而是原地低频消费增量 binlog，安静等待人工指令。我们可以选在凌晨业务低谷、且确认没有长事务的窗口，直接删除该文件触发秒级切换：

```text
# 1. 在线查看实时进度、剩余时间、当前限流状态
$ echo status | nc -U /tmp/gh-ost.orders.sock
Copy: 142800000/180000000 79.3%; Applied: 92410; Backlog: 12/1000; Time: 1h04m; ETA: 16m

# 2. 高峰临时降速或彻底暂停
$ echo "chunk-size=200" | nc -U /tmp/gh-ost.orders.sock
$ echo "throttle" | nc -U /tmp/gh-ost.orders.sock

# 3. 业务恢复后继续执行
$ echo "no-throttle" | nc -U /tmp/gh-ost.orders.sock

# 4. 确认低谷无长事务，删 postpone 文件触发切表（保留 _orders_del 24 小时备回滚）
$ rm -f /tmp/gh-ost.orders.postpone
```

千万记住不要一上来加 `--initially-drop-old-table`。我们统一要求切表完成后保留 `_orders_del` 旧表至少 24 小时，万一新索引或新列导致业务 SQL 执行计划跑偏，还能秒级评估回滚或核对数据，最后再由人工低峰清理。

## 七、主从延迟控制与可观测告警

### 7.1 限流阈值与心跳探针配置

线上 DDL 最怕“悄无声息把读库拖垮”。很多报表和查询流量走从库，一旦变更引发主从延迟超过 10 秒，用户刚下完单刷新页面却查不到订单，客诉立马就来了。

我们的保护网有两层。第一层是 `gh-ost` 自带的双重限流：`--max-lag-millis=1500` 监控所有从库心跳延迟，`--max-load=Threads_running=35` 监控主库活跃并发。任意一项越线，自动暂停拷贝等待恢复；如果碰到 `--critical-load=Threads_running=70` 并持续一段时间，进程直接安全退出，绝不恋战。

第二层是独立于 `gh-ost` 的 Prometheus 外部告警，避免变更进程本身卡死或网络抖动时无人知晓。

```yaml
groups:
  - name: mysql-online-ddl-guard
    rules:
      - alert: MySQLSlaveLagHighDuringDDL
        expr: mysql_slave_status_seconds_behind_master > 5
        for: 30s
        labels:
          severity: critical
        annotations:
          summary: "DDL 变更期间从库延迟超过 5s，立即 throttle"
      - alert: MySQLMDLWaitPileup
        expr: increase(mysql_perf_schema_events_waits_total{event_name="wait/lock/metadata/sql/mdl"}[1m]) > 20
        for: 15s
        labels:
          severity: page
        annotations:
          summary: "检测到 MDL 元数据锁等待激增，请排查长事务"
```

### 7.2 进度监控与异常熔断策略

每一场核心大表变更，我们都会配套一份轻量级 JSON 变更审计记录，在启动前、运行中和完成后自动落库归档，方便复盘和审计追责。

```json
{
  "change_id": "DDL-20261209-018",
  "target": "trade_db.orders",
  "tool": "gh-ost",
  "table_size_gb": 96.4,
  "free_disk_gb": 340.0,
  "binlog_format": "ROW",
  "max_lag_ms_threshold": 1500,
  "postpone_cutover": true,
  "drop_old_table_after_hours": 24,
  "rollback_owner": "dba-oncall"
}
```

另外，明确规定三条**无条件熔断红线**：第一，核心下单/支付接口错误率上升超过 0.5%；第二，主库活跃线程持续高于基线 2 倍超过 60 秒；第三，剩余可用磁盘低于总空间的 15%。一旦命中任一条，值班人无需请示，直接 `touch /tmp/gh-ost.orders.panic` 立即中止并清理现场。

## 八、六个高频坑与上线前检查清单

### 8.1 生产环境六个高频踩坑

总结我们过去三年数十次亿级大表变更踩过的坑，下面六个出现频率最高，务必贴在团队运维手册首页。

| 编号 | 高频坑现象 | 根本原因 | 推荐修复动作 |
| --- | --- | --- | --- |
| 坑 1 | 以为 `VARCHAR` 扩长永远不锁表 | 字节数跨过 255B 阈值触发 `COPY` | 变更前核对字符集字节数并禁用隐式降级 |
| 坑 2 | `ALTER` 瞬间卡死整库读写 | 碰上未提交长事务导致 MDL 写锁排队 | 变更前清查 `innodb_trx`，设置 `lock_wait_timeout` |
| 坑 3 | 原生 `INPLACE` 跑到一半报错退出 | 增量写超 `innodb_online_alter_log_max_size` | 提前评估日志写入量或直接改用 `gh-ost` |
| 坑 4 | 磁盘被打满导致实例变只读 | 未按 2.5 倍表空间预留影子表与 binlog | 预检脚本强制校验，监控剩余空间 < 15% 熔断 |
| 坑 5 | 切完表立刻删旧表无路可退 | 加了 `--initially-drop-old-table` 参数 | 统一保留 `_del` 旧表 24 小时验证后再清理 |
| 坑 6 | `gh-ost` 在有外键的表直接失败 | 主流云环境及默认配置禁止外键级联风险 | 提前评审解耦外键，或改走受控维护窗口 |

### 8.2 在线变更上线前检查清单

每次把大表 DDL 变更发到生产之前，务必逐项走完下面十条检查，一项不过都不许点执行。

| 序号 | 检查项 | 验收标准 |
| --- | --- | --- |
| 1 | 算法预验 | 已确认能否走 `INSTANT`，或明确禁用 `COPY` 降级 |
| 2 | 磁盘水位 | 主库与所有监控从库可用磁盘 >= 原表体积 × 2.5 |
| 3 | 长事务核查 | `information_schema.innodb_trx` 无执行 > 10s 的活跃事务 |
| 4 | Binlog 校验 | 确认 `binlog_format=ROW` 且 `binlog_row_image=FULL` |
| 5 | 约束检查 | 核实无业务触发器（pt-osc）及无外键约束（gh-ost） |
| 6 | 限流阈值 | 已设置 `max-lag`、`max-load`、`critical-load` 合理值 |
| 7 | 切表控制 | 核心大表已挂载 `--postpone-cut-over-flag-file` 与 `panic` 文件 |
| 8 | 锁超时保护 | 已设置 `--cut-over-lock-timeout-seconds=5` 防 MDL 堵塞 |
| 9 | 告警与值班 | 主从延迟与 MDL 等待告警已就绪，值班研发与 DBA 在线 |
| 10 | 保留与回滚 | 禁用自动删旧表，确认 `_del` 保留 24 小时及人工清理日程 |

大表 DDL 从来不是比谁敲命令快，而是比谁把退路铺得稳。当你能把每一次亿级变更都变成“有预检、可限流、可暂停、能回滚”的标准动作时，周五下午不再心惊肉跳，半夜的手机也自然会安静下来。
