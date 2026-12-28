# MySQL 5.7 升级 8.0 避坑实战：认证插件、排序规则与回滚演练

> 去年我们把核心交易库从 MySQL 5.7.36 升级到 8.0.36，实例数据量 2.8TB，晚高峰峰值 QPS 1.2 万，中间踩的坑比预期多了整整三倍。
> 预演环境第一轮就翻车：老版 Python 驱动连不上、跨表关联报排序规则非法混合、业务脚本撞上 8.0 新增保留字，连复制切换都差点卡死主库。
> 这篇完整记录我们的双通改造、字符集治理、GTID 切换步骤与真实回滚演练，希望能帮你在停机窗口前把风险提前拆干净。

## 一、升级前的故障复盘与版本差异

老库跑在 MySQL 5.7.36 已经三年多，主要业务是订单主表与资金流水表，单表最大 1.4 亿行。升级动因很朴素：5.7 即将停止官方支持，8.0 的不可见索引、降序索引和 Hash Join 对复杂报表提速明显。

我们第一次在预演环境直接原地升级，应用刚起 30 秒就迎来一波报错。三个报错同时出现：`Authentication plugin 'caching_sha2_password' cannot be loaded`、`Illegal mix of collations`、以及一条动态任务 SQL 语法报错。

### 1.1 预演环境翻车现场

最让人冒冷汗的是认证问题。8.0 把默认认证插件从 `mysql_native_password` 改成了 `caching_sha2_password`，库里部分老服务用的是 5.7 时代的 Go 与 Python 驱动，启动时直接拒绝握手。

第二个问题是排序规则变了。新建库表默认带上 `utf8mb4_0900_ai_ci`，而老表还是 `utf8mb4_general_ci`，跨表 JOIN 或联合查询立刻触发排序规则冲突。

### 1.2 版本核心破坏性变化

我梳理了目标实例所有依赖点，把 8.0 的破坏性改动分成五类：认证插件变化、默认字符集与排序规则变化、保留字扩充、已移除的语法与系统表变更，以及复制与数据字典升级要求。

提前把这些改动做成检查清单，比升级当天临时翻文档高效十倍。下面先看一眼完整的升级拓扑与回滚节点，再逐项拆解。

```mermaid
flowchart LR
    A["MySQL 5.7 主库"] --> B["新建 8.0 从库 异步追平"]
    B --> C["认证双通与 SQL 兼容检查"]
    C --> D["预演切换 开启 GTID 强一致"]
    D --> E{"灰度验证 15 分钟"}
    E -- "指标正常" --> F["切写入口 保留 5.7 只读 24 小时"]
    E -- "出现严重异常" --> G["Drain 8.0 写入并切回 5.7 主库"]
    G --> H["按 binlog 位点做数据对账补齐"]
```

## 二、认证插件兼容性与双通改造

遇到认证握手报错时，最省事的做法是上线前一刀切把 `default_authentication_plugin` 改回旧的 `mysql_native_password`。但这样等于放弃 8.0 的安全默认策略，而且一旦未来小版本收紧会再次埋雷。

我们最终采用“双轨过渡”：存量老应用账号暂时保留 `mysql_native_password`，新增账号和运维通道全部切到 `caching_sha2_password`，同时要求开启 TLS 连接。

### 2.1 新旧驱动兼容方案

需要连接 8.0 的服务端驱动必须满足最低版本：Python 的 `PyMySQL` 需升级到 1.0.2 以上并安装 `cryptography`；Go 的 `go-sql-driver/mysql` 需升级到 1.7 以上；Java 的 JDBC 驱动需升级到 8.0.13 以上。

老服务无法立刻升驱动的，我们先将对应账号插件降级，并把密码哈希保留兼容。验证阶段用 `SELECT plugin FROM mysql.user` 全量核对，任何非预期账号都不允许漏网。

需要注意的是，很多 Python 运维脚本仍在使用旧版 `mysql-connector-python` 或未安装 `cryptography` 的 `PyMySQL`，虽然应用主服务已经升级驱动，但备份、对账、离线导数等边缘脚本往往被遗漏。我们在升级前把所有内网镜像和宿主机定时任务的依赖清单统一扫了一遍，强制锁定最低驱动版本，并把依赖校验写进了 CI 流水线。

### 2.2 账号灰度迁移脚本

切换过程中我还踩了 `ALTER USER` 的坑：5.7 支持 `IDENTIFIED WITH mysql_native_password`，但 8.0 里部分旧写法要加显式密码重设，否则报错无法完成插件迁移。

同时注意 `caching_sha2_password` 在首次缓存未命中时会产生额外 RTT，如果高并发短连接频繁建连，认证延迟会上升 0.5 到 1 毫秒。生产务必配合连接池复用连接。

| 认证插件 | 密码传输与缓存 | 老驱动兼容性 | 安全等级 | 推荐落地方式 |
| --- | --- | --- | --- | --- |
| `mysql_native_password` | SHA1 挑战，无缓存 | 全部 5.7 时代驱动 | 较低，8.4 已弃用 | 仅过渡期老账号临时保留 |
| `caching_sha2_password` | SHA256，支持服务端缓存 | 需较新驱动与 TLS | 高，8.0 默认 | 新账号与内部服务首选 |
| `sha256_password` | RSA 加密或 TLS 传输 | 驱动支持较窄 | 高 | 仅在特殊高敏审计账号使用 |
| TLS + `caching_sha2_password` | 完整加密链路 | 需合法证书与新版驱动 | 最高 | 跨机房公网及核心账务库 |

```sql
-- 1. 盘点库内所有账号及其认证插件
SELECT user, host, plugin,
       password_last_changed
FROM mysql.user
WHERE user NOT LIKE 'mysql.%'
ORDER BY plugin, user;

-- 2. 存量老应用账号过渡期显式指定原生插件
ALTER USER 'legacy_app'@'10.%'
IDENTIFIED WITH mysql_native_password BY 'TempRotate#2026';

-- 3. 新建高版本服务强制使用 SHA2 插件并限定来源网段
CREATE USER 'order_svc_v8'@'10.20.%'
IDENTIFIED WITH caching_sha2_password BY 'StrongPass!9012';
GRANT SELECT, INSERT, UPDATE ON trade_db.* TO 'order_svc_v8'@'10.20.%';

-- 4. 验证客户端默认认证插件配置
SHOW VARIABLES LIKE 'default_authentication_plugin';
SHOW VARIABLES LIKE 'have_ssl';
```

## 三、字符集与排序规则统一治理

8.0 最大的隐形成本来自排序规则。5.7 默认用 `utf8mb4_general_ci`，8.0 改成 `utf8mb4_0900_ai_ci`，这不仅是名字变了，比较算法、权重和性能也完全不同。

跨表关联时，如果两张表排序规则不一致，MySQL 直接抛出 `Illegal mix of collations`，导致原本正常的报表和订单查询全挂。更隐蔽的是，应用代码里写死 `utf8mb4_general_ci` 的建表语句，会在 8.0 混用两类规则。

### 3.1 排序规则冲突根因

我们做了两轮排查，发现 2.8TB 数据里，78% 的表是老规则 `utf8mb4_general_ci`，12% 是新规则 `utf8mb4_0900_ai_ci`，剩余 10% 是历史遗留的 `utf8_general_ci`。

排序规则差异带来的业务隐患比报错更可怕：某些包含生僻字符、重音符号或 emoji 的昵称排序结果会变化；同一索引在两种规则下长度上限也差异明显，8.0 默认必须适配 `innodb_large_prefix` 早已移除后的 3072 字节限制。

### 3.2 存量表批量巡检

我写了一条查询把所有库的表和列排序规则拉出来分组统计。对于核心大表，在线 `ALTER TABLE ... CONVERT TO CHARACTER SET` 会触发重建表，2.8TB 不能一次性全跑完。

我们的策略是：先统一连接字符集 `utf8mb4`，对数据量小于 5GB 的表在维护窗口批量转换；超大表则用在线 DDL 工具按 20GB 切片灰度执行，每批执行完核对主从延迟低于 3 秒。

另外，应用连接串里的字符集参数也不能只看服务端默认值。部分连接池在初始化时会缓存老版本协商的排序规则，服务端完成参数调整后如果未重启连接池，新老会话混用仍会偶发比较报错。切换前后我们分别在业务低峰批量重建连接，并在监控里盯紧字符集切换引发的临时表与排序内存上涨。

| 对比维度 | MySQL 5.7 默认 | MySQL 8.0 默认 | 业务影响 | 应对策略 |
| --- | --- | --- | --- | --- |
| 默认排序规则 | `utf8mb4_general_ci` | `utf8mb4_0900_ai_ci` | 混合关联报错、排序变化 | 存量表统一或兼容转换 |
| 索引最大长度 | 3072 字节（需大前缀） | 默认 3072 字节 | 超长索引旧表单可能失败 | 建表前测算 utf8mb4 列宽 |
| 字符比较性能 | 较基础权重 | Unicode 9.0 更准确 | 某些索引选择性变化 | 压测确认执行计划走索引 |
| 别名解析规则 | 宽松匹配 | 严格遵循标准 | 模糊列别名可能报错 | SQL 显式写全表名与别名 |

```sql
-- 1. 统计各库表排序规则分布
SELECT table_schema, table_collation,
       COUNT(*) AS table_cnt,
       ROUND(SUM(data_length + index_length) / 1024 / 1024 / 1024, 2) AS size_gb
FROM information_schema.tables
WHERE table_schema NOT IN ('mysql', 'sys', 'information_schema', 'performance_schema')
GROUP BY table_schema, table_collation
ORDER BY size_gb DESC;

-- 2. 查找跨规则或非 utf8mb4 列
SELECT table_schema, table_name, column_name, character_set_name, collation_name
FROM information_schema.columns
WHERE collation_name IS NOT NULL
  AND collation_name NOT IN ('utf8mb4_general_ci', 'utf8mb4_0900_ai_ci')
LIMIT 100;

-- 3. 小表批量转换示例（大表需用 gh-ost 或 pt-online-schema-change 切片）
ALTER TABLE trade_db.small_config
  CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
```

## 四、保留字冲突与隐式行为变化

除了认证和字符集，8.0 新增了一批保留字，最常撞车的是 `rank`、`groups`、`lead`、`function`、`system`、`window`、`rows`、`cube`。我们报表服务里一张历史表就用了 `rank` 做列名，虽然在 5.7 非保留字里跑得好好的，升级 8.0 后直接语法报错。

另外 `GROUP BY ... ASC/DESC` 这种 5.7 已弃用的语法在 8.0 被彻底移除，`VALUES()` 函数在 `ON DUPLICATE KEY UPDATE` 里也标记弃用，而 `sql_mode` 默认包含了 `STRICT_TRANS_TABLES`、`ONLY_FULL_GROUP_BY` 与 `NO_ZERO_DATE`。

### 4.1 保留字与语法报错

为了不漏掉藏在代码库和定时任务里的 SQL，我写了一个简单 Python 扫描脚本，把近半年的慢日志、应用 SQL 常量与存储过程全量提取出来，扫描 8.0 新增保留字与已移除语法。

扫描一共命中 14 条语句，其中 6 条是未加反引号的 `rank`、`groups` 字段，5 条是过时的 `GROUP BY col DESC`，3 条依赖旧版隐式类型转换。发版前全部完成加反引号与改写。

### 4.2 排序分组与隐式行为变化

8.0 的优化器比 5.7 更激进，某些原本走索引的查询在统计信息不准时可能改成全表扫描或 Hash Join。特别要注意 `utf8mb4_0900_ai_ci` 下，带前导空格和尾部空格的比较行为与 5.7 有细微差别。

我们在预演库跑完所有核心定时任务的 SQL 后，用新索引做好了统计信息刷新，并保留 `sql_mode` 与 5.7 一致的兼容列表，避免大小写或零日期历史脏数据触发表级写入失败。

```python
import re
from pathlib import Path

RESERVED = ("rank", "groups", "lead", "function", "system", "window", "rows")
REMOVED = [
    re.compile(r"group\s+by\s+[^;]*\b(asc|desc)\b", re.I),
    re.compile(r"\bvalues\s*\([^)]*\)\s*\)\s*on\s+duplicate", re.I),
]

def scan_sql_file(path: Path) -> list[str]:
    hits = []
    for i, ln in enumerate(path.read_text("utf-8-sig", errors="ignore").splitlines(), 1):
        low = ln.lower()
        for w in RESERVED:
            if re.search(rf"\b{w}\b", low) and f"`{w}`" not in low:
                hits.append(f"{path.name}:{i} reserved:{w}")
        if any(r.search(ln) for r in REMOVED):
            hits.append(f"{path.name}:{i} removed_syntax")
    return hits
```

## 五、GTID 复制与主从升级切换

原集群是 5.7 主从结构，为了降低切换复杂度，我们在搭建 8.0 从库前先在 5.7 主库打开了 `enforce_gtid_consistency=ON` 与 `gtid_mode=ON_PERMISSIVE`，观察 24 小时确认无隐蔽 MYISAM 事务隐式提交。

这一步非常关键：从 5.7 到 8.0 做复制搭桥，如果只用 binlog 文件名加位点，一旦中途切流出错很难平滑回滚；启用 GTID 后，主从切换可以直接按 `auto_position=1` 对齐。

### 5.1 主从拓扑升级顺序

我们采用“原地新建从库、逻辑校验、切主、反向复制”的顺序，全程保留 5.7 老主在只读待命状态 24 小时。切记不要直接对 5.7 主库原地 `in-place upgrade` 做首次切换，一旦失败回退窗口极长。

具体流程是：先从离线热备恢复搭建一台 8.0 从库，开启 GTID 追平后，在低峰期将流量入口指到 8.0；同时把老 5.7 改成 8.0 的反向从库，用于紧急回滚追数据。

### 5.2 复制参数关键核对

8.0 的复制参数命名有两处容易踩坑：5.7 里的 `expire_logs_days` 被弃用，8.0 用 `binlog_expire_logs_seconds`；如果还写老参数，日志轮转可能不按预期工作，把磁盘撑爆。

此外，8.0 默认 `binlog_format=ROW`、`binlog_row_image=FULL`，如果存在无主键大表，从库回放时锁扫描会非常严重。我们在升级前专门跑了无主键表巡检，给三张大表补了自增主键。

并行复制参数在 8.0 里也发生过命名迁移，老配置里的 `slave_parallel_workers` 与 `slave_parallel_type` 在 8.0.26 以后逐步改用 `replica_` 前缀，混写虽能兼容一段时间但会在日志里刷出大量弃用告警，容易掩盖真正需要处理的错误。我们把主从配置模板统一清洗成新命名，并同步复核了 `sync_binlog` 与刷盘策略，避免切换瞬间 IO 冲高拖慢写入。

```yaml
# MySQL 8.0 从库与主库关键配置核对（my.cnf 片段）
[mysqld]
server_id = 10802
log_bin = mysql-bin
binlog_format = ROW
binlog_row_image = MINIMAL
binlog_expire_logs_seconds = 604800
sync_binlog = 1

gtid_mode = ON
enforce_gtid_consistency = ON
replica_parallel_workers = 8
replica_preserve_commit_order = ON
replica_parallel_type = LOGICAL_CLOCK

innodb_redo_log_capacity = 4G
innodb_flush_log_at_trx_commit = 1
default_authentication_plugin = caching_sha2_password

# 兼容过渡期（若存在老客户端连接从库核查）
sql_mode = "STRICT_TRANS_TABLES,NO_ENGINE_SUBSTITUTION"
```

## 六、备份回滚演练与双写切流验证

升级核心库最忌讳“只准备升级脚本，没准备回滚脚本”。我们在正式窗口前专门做了一个 8 小时回滚演练：模拟 8.0 主库在切流 15 分钟后发现数据写入错误，把业务切回 5.7 主库并补齐差异。

实测纯依赖物理恢复回滚耗时 47 分钟，远超真实业务能接受的停机窗口。后来通过“保留 5.7 老主 + 8.0 同步写反向 binlog”的方案，把回滚 RTO 压到了 3 分钟以内。

### 6.1 时间点回滚方案

正式切流前，我们对 5.7 老主做了一次全量物理备份并记录精确 GTID 点位；切流后 8.0 的 binlog 持续归档到异地对象存储。一旦触发回滚，直接切回 5.7 并将 8.0 增量 binlog 回放至 5.7，保证不丢已成交订单。

演练时我们特意压测了一次主库瞬间写入 200 条并发订单的断点续追，确认补数据脚本幂等、无主键冲突，且耗时仅 92 秒。

### 6.2 流量灰度与校验脚本

切换当天先将报表与分析类只读流量切到 8.0 观察 20 分钟，确认慢查询和连接数平稳后，再切写流量。写入后每 5 分钟对比核心订单表与流水表的行数、金额汇总校验和。

因为 8.0 的排序规则让逐行 `CHECKSUM TABLE` 在两张混合排序规则表上偶尔异常，我们统一改用按自增主键分片的聚合校验脚本，确保结果确定可复现。

| 演练项目 | 预计耗时 | 实际耗时 | 发现风险点 | 优化后结论 |
| --- | --- | --- | --- | --- |
| 物理备份还原回滚 | 40 min | 47 min | 2.8TB 解压与日志恢复偏慢 | 仅作灾备，不作为常规回滚 |
| 切回老主 + binlog 追平 | 5 min | 3 min | 写冲突重放需手动幂等处理 | 修改补丁脚本支持 REPLACE IGNORE |
| 只读流量灰度 20 分钟 | 20 min | 20 min | 两条旧报表报 collation 冲突 | 提前统一连接排序规则已消除 |
| 核心表分片汇总对账 | 8 min | 6 min | 长事务导致主从延迟短时升高 | 限制单批 5 万行并限速执行 |

```bash
#!/usr/bin/env bash
set -euo pipefail
BACKUP_DIR="/data/backup/mysql80_rollback_drill"
mkdir -p "${BACKUP_DIR}"

# 1. 记录切流前主库精确 GTID 点位，作为回滚锚点
mysql -h10.20.5.11 -uroot -p"${MYSQL_PWD}" -Nse \
  "SHOW MASTER STATUS\G" > "${BACKUP_DIR}/gtid_anchor.txt"

# 2. 演练导出增量 binlog 并校验可读性
mysqlbinlog --stop-never \
  --base64-output=DECODE-ROWS -v \
  -h10.20.5.12 -P3306 -uroot -p"${MYSQL_PWD}" \
  --raw --result-file="${BACKUP_DIR}/binlog_" \
  mysql-bin.000128 &
PID=$!
sleep 15
kill -9 "${PID}" || true

# 3. 检查从库延迟与复制状态
mysql -h10.20.5.12 -uroot -p"${MYSQL_PWD}" -e \
  "SHOW REPLICA STATUS\G" | grep -E "Replica_IO_Running|Replica_SQL_Running|Seconds_Behind_Source|Auto_Position"
```

```text
# 正式切流与回滚决策门槛（文字版值班速查）
T+00:00 开启写暂停窗口，核对 replication lag = 0s，8.0 从库状态为 ON
T+00:03 切写入口至 8.0，放行 5% 写流量，观察错误率 < 0.05%
T+00:08 放行 100% 写流量，锁定 5.7 老主为 read_only=ON
T+00:15 执行核心表金额聚合对账，差异必须为 0
回滚触发线：出现不可逆写入错乱、主从延迟 > 30s 且持续 2 分钟、或核心接口错误率 > 1%
```

## 七、六个高频坑与现场补救经验

复盘整个升级窗口，真正浪费了我们两小时值班时间的并不是技术深水区，而是几个没提前检查的“小细节”。现在把它们整理出来，每条都给出明确补救动作。

尤其要注意备份恢复脚本与老客户端参数缓存的交互，切勿以为改了服务端参数就万无一失，必要时必须重启连接池才能彻底生效。

### 7.1 六个高频坑清单

下面六条来自我们两轮预演加一轮正式升级，最容易被漏掉的往往是监控脚本和自动化备份，因为它们平时跑得好好的，升级后报错也不会直接打断主链路。

如果在灰度阶段就撞到其中任何一条，先按表里的“立即修复方式”止血，不要一边改代码一边在线做 DDL 放大风险。

| 序号 | 高频坑表现 | 根因定位 | 立即修复方式 |
| --- | --- | --- | --- |
| 1 | 应用启动报 2059 认证失败 | 老驱动遇到 `caching_sha2_password` | 过渡期账号指定原生插件或升级驱动 |
| 2 | 查询报排序规则非法混合 | 5.7 老表与 8.0 新表规则不一致 | 统一连接规则并分批转换大表 |
| 3 | 动态报表 SQL 语法报错 | 字段名撞上 8.0 新增保留字 `rank` | 扫描全部 SQL 并加反引号或重命名 |
| 4 | 升级后发现老 binlog 日志暴涨 | 仍在用弃用参数 `expire_logs_days` | 改用 `binlog_expire_logs_seconds` |
| 5 | 从库回放延迟飙升到数百秒 | 业务表缺主键导致行锁扫描扩大 | 给无主键表补主键并开启并行复制 |
| 6 | 备份脚本报系统表字段缺失 | 8.0 移除 `mysql.plugin` 等旧表结构 | 改用 `mysqlsh util.dumpSchemas` 备份 |

## 八、上线前检查清单与灰度收尾

完成全部改造与演练后，我们在凌晨 2 点用 3 分钟完成写切换，全程核心接口 P99 从老库的 41 毫秒降到 29 毫秒，磁盘 InnoDB 写放大也随 8.0 redo log 动态管理有所改善。

升级完成并不意味着收工，真正的收尾是确认监控、备份、只读分析、定时任务全部切到新版本，并至少连续观察 72 小时没有隐藏异常。

### 8.1 上线前检查清单

- [ ] 所有应用驱动版本满足 8.0 认证要求，账号插件盘点表已签字确认。
- [ ] 全库表与列排序规则完成统计，跨表 JOIN 路径在预演环境 100% 通过。
- [ ] SQL 扫描脚本近半年日志检出零残留 8.0 保留字与已移除语法。
- [ ] 5.7 主库已开启 GTID 一致性并稳定运行超过 24 小时。
- [ ] 无主键大表已完成主键补齐，`binlog_expire_logs_seconds` 与 redo 容量已核对。
- [ ] 备份与回滚脚本至少完成一次真实演练，RTO 控制在 5 分钟以内。
- [ ] 应用连接池已支持自动重连，切流前确认无长事务锁住 DDL 或权限变更。
- [ ] 仅开放必要网段访问 3306，生产启用 TLS 且禁用匿名账号与空密码账号。

### 8.2 灰度观察与收尾加固

切换后我保留老 5.7 实例只读待命整整 48 小时，确认没有任何回滚需求后，再逐台下线并回收资源。期间每天早晚各跑一次分片对账脚本，确保新老库数据完全一致。

另外把升级后的关键监控项沉淀成自动巡检脚本，重点盯复制延迟、连接数、慢日志新增项和 InnoDB 缓冲池命中率，避免小参数在峰值流量下才暴露。

监控之外，我们在灰度观察期还准备了按表粒度对比的延迟告警。新版本优化器在统计信息未及时更新时，个别大表的执行计划可能从索引范围扫描退化为全表扫描，高峰期就会把 CPU 拉满。为此我们提前对核心表完成了 `ANALYZE TABLE` 刷新，并把慢查询阈值收紧到五百毫秒，确保一旦出现计划跳变能在分钟级发现并回退。

```bash
#!/usr/bin/env bash
set -euo pipefail
HOST="10.20.5.12"
USER="monitor"

mysql -h"${HOST}" -u"${USER}" -p"${MYSQL_PWD}" -e "
SELECT VERSION() AS version,
       @@gtid_mode AS gtid_mode,
       @@binlog_expire_logs_seconds AS binlog_ttl,
       @@innodb_redo_log_capacity AS redo_bytes;

SHOW REPLICA STATUS\G
" | awk '/version|gtid_mode|binlog_ttl|redo_bytes|Replica_IO_Running|Replica_SQL_Running|Seconds_Behind_Source/ {print}'
```

回头看 MySQL 5.7 升级 8.0 这件事，技术难点其实都摆在明面上：认证插件、排序规则、保留字、复制与回滚。真正决定成败的是把每一条风险提前落到检查项和演练脚本里，用可量化门槛替代“看着应该没问题”的侥幸心理。
