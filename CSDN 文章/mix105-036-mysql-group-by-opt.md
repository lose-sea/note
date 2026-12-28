# MySQL GROUP BY 优化实战：松散索引扫描与临时表消除

> 一张 1800 万行的订单流水表，一条按用户分组的聚合查询平时 120ms，大促期间突然飙到 4.8 秒，监控显示磁盘临时表每秒写入 320MB。
> 切进慢日志才发现执行计划里挂着刺眼的 `Using temporary; Using filesort`，而开发以为建了联合索引就能直接消除排序。
> 我们沿着 B+ 树访问路径重写了索引与聚合语句，最终把松散索引扫描稳定锁进执行计划，P99 压回 18ms，临时表落盘彻底归零。

在业务系统里，`GROUP BY` 是报表、账单汇总、去重计数与排行榜的高频入口。很多开发只要看到慢查询，第一反应就是调大 `tmp_table_size` 或加长 `sort_buffer_size`，结果内存居高不下，临时表落盘的问题反而被掩盖到更糟的并发时段才爆发。

这篇文章记录一次 1800 万行流水表的完整调优过程，讲清楚松散索引扫描（Loose Index Scan）、紧凑索引扫描（Tight Index Scan）与临时表消除的触发机理，并给出可直接复用的索引改写、参数调优、自动巡检与上线验收脚本。

## 一、慢查询现场与执行计划拆解

### 1.1 线上慢查询现象

出问题的表叫 `order_fact`，单表 1836 万行，日均新增 45 万行。慢查询是一条很典型的用户首单时间查询：按 `user_id` 分组取 `MIN(created_at)` 与总笔数，用来做新客回归运营分层。

平时因为查询命中了热数据缓存或走的是少量用户过滤，平均耗时 120ms。大促零点和两点定时任务重叠，成千上万条无过滤条件的汇总请求同时打进来，MySQL 并发会话里同时涌出几十个磁盘临时表，IO 利用率冲到 95%。

现场抓到的原始 SQL 和表结构非常朴素，只有主键 `id` 和一个 `user_id` 单列索引：

```sql
CREATE TABLE order_fact (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  user_id BIGINT UNSIGNED NOT NULL,
  shop_id BIGINT UNSIGNED NOT NULL,
  order_no VARCHAR(32) NOT NULL,
  amount_cents INT UNSIGNED NOT NULL,
  status TINYINT NOT NULL,
  created_at DATETIME NOT NULL,
  PRIMARY KEY (id),
  KEY idx_user (user_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 大促期间触发落盘的慢查询
SELECT user_id, MIN(created_at) AS first_order_at, COUNT(*) AS order_cnt
FROM order_fact
WHERE status = 1
GROUP BY user_id;
```

### 1.2 执行计划定位拆解

先跑 `EXPLAIN` 看表象，`key` 虽然选了 `idx_user`，但 `Extra` 赫然写着 `Using where; Using index; Using temporary; Using filesort`。

很多人看到 `Using index` 就以为走了覆盖索引万事大吉，其实这里的 `Using temporary; Using filesort` 意味着它先把所有满足 `status = 1` 的行按 `user_id` 摊平，再塞进临时表里重排聚合。

更关键的细节藏在 `Handler_read_*` 计数里。我们执行前后各读一次 `SHOW SESSION STATUS LIKE 'Handler_read%'`，发现 `Handler_read_rnd_next` 飙到 1835 万以上。

这说明它几乎把整个二级索引逐条扫了一遍，每一条记录都触发了回表校验 `status = 1`，磁盘临时表的写入量也就是在这一步叠起来的。

如果是 `idx_user(user_id)` 单列索引，二级索引里根本没有 `status` 字段，优化器只能拿着主键回聚簇索引逐行判断 `status = 1`，相当于 1800 万次随机单行回表。这才是大促并发下磁盘临时表和 IO 同时爆掉的真正元凶。

把执行计划切到 JSON 格式后，问题点一目了然：访问类型是 `ref`，但分组阶段同时标了 `using_temporary_table` 与 `using_filesort`，意味着每行回表后还要再进临时表重排：

```json
{
  "query_block": {
    "cost_info": {"query_cost": "482913.40"},
    "grouping_operation": {
      "using_temporary_table": true,
      "using_filesort": true,
      "table": {"table_name": "order_fact", "access_type": "ref",
                "key": "idx_user", "rows_examined_per_scan": 18352000}
    }
  }
}
```

## 二、松散索引扫描触发条件剖析

### 2.1 三类扫描路径差异

理解 `GROUP BY` 优化，必须把 MySQL 看到的执行路径分成四类：松散索引扫描、紧凑索引扫描、跳跃扫描（8.0.13+）以及临时表加排序。它们对 B+ 树的访问方式完全不同。

松散索引扫描像“跳着读词典”：因为索引已经按分组键有序排列，引擎读完某个 `user_id` 的第一条记录后，看到下一个 `user_id` 变了，就直接把指针跳到下一个分组开头，中间重复的同组记录完全跳过。1800 万行里如果只有 80 万个不同 `user_id`，访问量直接少一个数量级。

紧凑索引扫描则像“顺着读”：当查询里同时包含 `MIN(created_at)` 和 `MAX(created_at)` 这类需要组内两端值的聚合时，优化器无法只读每组的边界，就得把每个分组的所有索引项顺序扫过一遍，但好处是依然保持索引顺序、不需要临时表。

```mermaid
flowchart TD
    Q["GROUP BY 查询解析"] --> W{"WHERE 是否限定分组前缀?"}
    W -- 否 --> T1["无法使用松散扫描"]
    W -- 是 --> A{"聚合函数是否全为 MIN/MAX/COUNT DISTINCT?"}
    A -- 否 --> T2["降级为紧凑扫描或临时表"]
    A -- 是 --> P{"前缀列是否只含等值条件?"}
    P -- 否 --> T3["降级为临时表 + Filesort"]
    P -- 是 --> L["松散索引扫描 Loose Index Scan"]
    L --> R1["按组跳跃读取 B+ 树, 零临时表"]
    T2 --> R2["顺序扫描索引, 零临时表但有全组遍历"]
    T3 --> R3["创建内存/磁盘临时表并排序"]
```

### 2.2 触发松散扫描条件

松散索引扫描并不是优化器心情好就会用的，它有一组非常严格的前置条件。只要有一条不满足，执行计划就会退回临时表或紧凑扫描。下面这张表整理了我在源码和实测中核对的六个关键条件：

| 触发条件 | 具体要求 | 常见反例 | 排查方式 |
| --- | --- | --- | --- |
| 索引前缀对齐 | 索引最左前缀完全匹配 `GROUP BY` 列 | 索引是 `(status, user_id)` 却只按 `user_id` 分组 | 看 `SHOW INDEX` 列顺序 |
| 前缀仅等值过滤 | 前缀预列只能用 `=` 或 `IS NULL` | 左侧列用 `IN (...)` 或范围 `>` | 改写 `WHERE` 条件验证 |
| 聚合函数受限 | 只允许 `MIN`、`MAX`、`COUNT(DISTINCT)` | 混入 `SUM`、`AVG` 或 `COUNT(*)` 需额外扫组 | 对比 `EXPLAIN` 与 `Handler` |
| 无组内非聚合列 | `SELECT` 只能输出分组列或受限聚合 | 多选了 `shop_id` 或表达式列 | 检查 `SELECT` 列表 |
| HAVING 谨慎约束 | 不对非分组列做过滤 | `HAVING SUM(amount) > 100` | 改写为子查询再过滤 |
| 优化器开关开启 | `groupby_loose_scan=on` | 特定 SQL Hint 关闭或成本误判 | `SHOW VARIABLES LIKE 'optimizer_switch'` |

注意 `COUNT(*)` 和 `SUM` 会直接破坏松散扫描的“跳跃”特性，因为不做全组遍历就算不出准确总和。很多人误以为 `COUNT(*)` 也能跳跃，实际在 `GROUP BY` 结构里 `COUNT(*)` 必须知道组内总行数，因此 MySQL 在包含 `COUNT(*)` 时不会采用松散扫描。

下面两条对照 SQL 能直观看出差异：仅取每组最小值时优化器可走跳跃读；一旦同时取首尾两端，就只能退回紧凑顺序扫描：

```sql
-- 松散扫描友好: 仅聚集 MIN/MAX, 且前缀列全为等值
SET SESSION optimizer_switch='groupby_loose_scan=on';
SELECT user_id, MIN(created_at) AS first_at
FROM order_fact WHERE status = 1 GROUP BY user_id;

-- 需要组内首尾两端时, 优化器改为紧凑索引扫描
SELECT user_id, MIN(created_at) AS first_at, MAX(created_at) AS last_at
FROM order_fact WHERE status = 1 GROUP BY user_id;
```

## 三、覆盖索引与临时表消除实践

### 3.1 覆盖索引设计原则

回到我们的慢查询，它既需要 `COUNT(*)` 又需要 `MIN(created_at)`，还带了 `WHERE status = 1`。这意味着单靠 `idx_user(user_id)` 肯定没戏，必须从索引结构上一次性满足“等值前缀 + 分组列 + 聚合列”的全覆盖。

我们最终设计的新联合索引是 `INDEX idx_status_user_created (status, user_id, created_at)`。这三个字段把 `WHERE status = 1` 当作最左等值前缀、`user_id` 当作分组列、`created_at` 当作聚合最小列。

整条查询完全走索引覆盖扫描，连一次聚簇索引回表都不需要；对于大促前 1800 万行量级的热表来说，省掉随机回表比调大任何内存缓冲区都更根本。

加上联合索引后，`Handler_read_rnd_next` 降为 0，`Using temporary; Using filesort` 消失了，`Extra` 只剩 `Using where; Using index`。

原因很好理解：B+ 树叶子节点按 `(status, user_id, created_at)` 字典序排列，对于固定 `status = 1` 的区间，记录天生按 `user_id` 有序、组内按 `created_at` 升序，扫到每组第一条就是 `MIN(created_at)`。

### 3.2 隐式排序消除技巧

不少工程师在 MySQL 5.7 时代习惯在 `GROUP BY` 后面加 `ORDER BY NULL` 来消除隐式排序，到了 MySQL 8.0 这个习惯可以退休了，因为 8.0 默认不再对 `GROUP BY` 做隐式排序。

但这不代表排序消失了，如果 SQL 里显式写了 `ORDER BY user_id`，且索引顺序不匹配，照样触发 filesort。因此重点是盯住执行计划里的 `using_filesort`，而不是迷信关键字。

如果业务只需要 `MIN(created_at)` 而不需要 `COUNT(*)`，我们可以把 `COUNT(*)` 拆成两个请求，或者利用 `COUNT(DISTINCT)` 来激活更激进的执行路径。比如“按用户统计不同店铺数”可以直接改写成 `COUNT(DISTINCT shop_id)`，再建映射前缀索引。

不过 `COUNT(DISTINCT col)` 只有在索引包含该列且组内无多余排序时才会走松散扫描。如果 `EXPLAIN` 看不到相关优化，可以用 `optimizer_switch` 临时关闭 `groupby_loose_scan` 做 A/B 对比，确认优化器是因为成本估算误判还是因为语法条件根本不满足。

## 四、紧凑扫描与跳跃扫描取舍

### 4.1 随机回表与顺序扫描

松散扫描看起来最快，但它有一个隐藏代价：每次从一个分组跳到下一个分组，在 B+ 树里都是一次新的查找定位。如果分组基数极高（比如 1800 万行里有 1700 万个不同 `user_id`），每次分组只含一行，那么松散扫描几乎没有“跳过”收益，反而放大了索引树定位开销。

在这种情况下，紧凑扫描反而是更优解。比如统计每个用户的 `MIN(created_at)` 和 `MAX(created_at)`，优化器会顺着 `(status, user_id, created_at)` 叶子节点连续顺序读取，CPU 缓存命中率高，且不会产生任何临时表。

我们在测试库里构造了低基数（只有 200 个用户、2000 万行）和高基数（1500 万用户、2000 万行）两组对照数据。低基数组里松散扫描把 2000 万行降到 200 次索引定位，快 12 倍；高基数组里松散扫描与紧凑扫描相差不到 4%，此时再强行 `FORCE INDEX` 走松散路径反而容易抖动。

用会话级状态计数器对照优化前后的扫描开销，`Handler_read_rnd_next` 和归并排序轮次的变化最能说明问题：

```text
-- 优化前: 单列索引 idx_user(user_id)
Handler_read_next     : 13420881
Handler_read_rnd_next : 18352040
Sort_merge_passes     : 19

-- 优化后: 联合覆盖索引(status,user_id,created_at)
Handler_read_next     : 1420316
Handler_read_rnd_next : 0
Sort_merge_passes     : 0
```

### 4.2 跳跃扫描适用边界

有些分组查询无法满足最左前缀等值条件，比如只有二级索引 `(status, user_id, created_at)`，但查询写的是 `WHERE status > 0 GROUP BY user_id` 或者直接按 `shop_id` 分组。

MySQL 8.0.13 引入了索引跳跃扫描（Index Skip Scan），允许跳过缺失前缀列，在非前缀列上做类似松散扫描的跳跃读取，给不规则条件留了一条优化通道。

跳跃扫描的生效条件是：索引前缀列基数必须很低（比如 `status` 只有 0、1、2 三个枚举值），否则优化器会拆成太多区间导致规划耗时暴涨。

同时需要配合 `optimizer_switch='skip_scan=on'`，必要时用优化器提示 `/*+ SKIP_SCAN(t idx_status_user_created) */` 强制指定，避免优化器误判成本。

我们可以用一张表横向比较五种 `GROUP BY` 访问路径的特征与适用边界：

| 访问路径 | 是否建临时表 | 是否排序 | 最优数据特征 | 风险点 |
| --- | --- | --- | --- | --- |
| 松散索引扫描 | 否 | 否 | 分组前有等值前缀、基数目适中 | 高基数跳跃开销增大 |
| 紧凑索引扫描 | 否 | 否 | 聚合需扫组内、索引全序匹配 | 无法跳过重复组内值 |
| 跳跃扫描 | 否 | 否 | 缺少最左低基数前缀列 | 前缀基数高会规划超时 |
| 覆盖索引 + 内存临时表 | 是（内存） | 常伴随 | 聚合含 SUM/AVG 等复杂函数 | 超内存阈值瞬间转磁盘 |
| 磁盘临时表 + Filesort | 是（InnoDB 盘） | 是 | 无法覆盖、条件打乱索引序 | 并发高时 IO 抖动严重 |

## 五、表达式分组与临时表引擎

### 5.1 函数索引改写方案

业务里几乎所有按天、按月的 `GROUP BY` 都长这样：`GROUP BY DATE_FORMAT(created_at, '%Y-%m-%d')` 或 `GROUP BY DATE(created_at)`。在历史开发习惯里，只要列上套了函数，优化器就认定它无法利用索引顺序，只能老老实实扫完所有行再建临时表。

MySQL 8.0.13 支持函数索引（Functional Key Parts），我们可以直接定义 `INDEX idx_day_status ((DATE(created_at)), status)`。

更实用的是建组合函数索引 `INDEX idx_day_user ((DATE(created_at)), user_id)`，只要查询里写的表达式与索引定义完全一致，优化器就能识别它走覆盖扫描并按日有序输出，不需要落地临时表。

```sql
-- 函数索引: MySQL 8.0.13+ 直接对表达式建索引
ALTER TABLE order_fact
  ADD INDEX idx_day_user ((DATE(created_at)), user_id),
  ADD INDEX idx_status_user_created (status, user_id, created_at),
  DROP INDEX idx_user,
  ALGORITHM=INPLACE, LOCK=NONE;

-- 按天按用户汇总, 命中 idx_day_user 且无需临时表
EXPLAIN FORMAT=TREE
SELECT DATE(created_at) AS day_key, user_id, COUNT(*) AS cnt
FROM order_fact
WHERE created_at >= '2026-12-01' AND created_at < '2026-12-08'
GROUP BY DATE(created_at), user_id;

-- 聚合含函数时确认 GROUP BY 表达式与索引完全一致
-- 注意若写成 DATE_FORMAT(created_at, '%Y-%m-%d') 不会匹配 DATE(created_at)
```

### 5.2 内存临时表与落盘

即便索引已经极致覆盖，仍有一类查询绕不开临时表，比如跨维度漏斗统计、`GROUP BY` 包含来自多张表拼接的表达式，或者 `HAVING` 对聚合结果做复杂过滤。这时重点就从“消除临时表”转为“让临时表留在内存里且不拖垮并发”。

MySQL 8.0 默认内存临时表引擎是 `TEMPTABLE`（独立于以前老旧的 MEMORY 引擎，支持变长列且不浪费固定行宽），由 `temptable_max_ram` 控制总上限（默认 1GB）。

一旦某个会话的临时表累计超过上限，就会转成 mmap 文件由 `temptable_max_mmap` 控制，继续超限后才落成 InnoDB 磁盘临时表，容量越小越容易触发磁盘写入。

我们踩过一次坑：有人把 `tmp_table_size` 设成 512M，以为临时表全在内存，结果 MySQL 8.0 里 `TEMPTABLE` 引擎并不受 `tmp_table_size` 管。

落盘依旧发生，白白浪费调参时间。排查时必须同时看 `Created_tmp_disk_tables` 和 `innodb_temp_data_file_path` 的增长曲线，别只盯着单个参数。

## 六、核心参数调优与监控落地

### 6.1 会话缓冲与临时表参数

数据库参数最忌讳只看单会话表现就全局拉满。`sort_buffer_size` 是会话级分配，如果配成 64MB，500 个连接同时排序就会瞬间吃掉 32GB 内存，直接把实例打 OOM。我的建议是保持较小值（如 1MB～2MB），优先靠索引消除排序，只在确实无法消除的少量报表会话里单独 `SET SESSION`。

下面整理了我们经过压测验证的参数基线，作为调优参考：

| 参数名 | MySQL 8.0 默认值 | 生效级别 | 风险提示 | 建议基线 |
| --- | --- | --- | --- | --- |
| `groupby_loose_scan` | `on` | 全局/会话 | 关闭会直接退化临时表 | 保持 `on` |
| `skip_scan` | `on` | 全局/会话 | 低基数索引才划算 | 保持 `on`，按需 Hint |
| `sort_buffer_size` | `256KB` | 会话 | 属于每连接独占内存 | 1MB~2MB，勿设 64MB+ |
| `tmp_table_size` | `16MB` | 会话 | 仅与 `max_heap_table_size` 取小值 | 64MB，避免盲目拉大 |
| `temptable_max_ram` | `1GB` | 全局 | 所有连接共享总池 | 2GB~4GB 按实例规格 |
| `internal_tmp_mem_storage_engine` | `TEMPTABLE` | 全局 | 不应退回旧 `MEMORY` 引擎 | 保持 `TEMPTABLE` |

### 6.2 性能视图自动巡检

手动敲 `EXPLAIN` 只能发现你已知的慢查询，线上真正可怕的往往是代码里动态拼接出来的隐藏临时表。

我们在巡检脚本里利用 `performance_schema.events_statements_summary_by_digest` 定位高耗时 SQL 指纹，再用 `EXPLAIN FORMAT=JSON` 自动判断是否含 `using_temporary_table` 或 `using_filesort`。

下面这个 Python 脚本还会同步读取处理器扫描计数做二次确认，在发版前和每日巡检时都会跑一遍，发现目标查询退回临时表就直接抛出告警：

```python
import json
import pymysql

def check_groupby_plan(sql: str) -> dict:
    conn = pymysql.connect(host="127.0.0.1", user="ro_user",
                           password="secret", db="trade",
                           charset="utf8mb4", autocommit=True)
    try:
        with conn.cursor() as cur:
            cur.execute("EXPLAIN FORMAT=JSON " + sql)
            raw = json.dumps(json.loads(cur.fetchone()[0]), ensure_ascii=False)
            cur.execute("SHOW SESSION STATUS LIKE 'Handler_read%'")
            h = {k: int(v) for k, v in cur.fetchall()}
            return {"temp": "using_temporary_table" in raw,
                    "filesort": "using_filesort" in raw,
                    "rnd_next": h.get("Handler_read_rnd_next", 0)}
    finally:
        conn.close()
```

## 七、压测对比与灰度发布验证

### 7.1 压测指标前后对比

我们把新索引与新 SQL 在脱敏后的 1836 万行测试库上做 40 并发压测，分别采集优化前单列索引与优化后联合覆盖索引的表现。对比结果如下，数据全部来自 5 分钟稳态采样的平均值与 P99：

| 观测指标 | 优化前（单列索引） | 优化后（联合覆盖索引） | 变化幅度 |
| --- | --- | --- | --- |
| P50 响应耗时 | 1.42s | 7.8ms | 下降 99.5% |
| P99 响应耗时 | 4.83s | 18.4ms | 下降 99.6% |
| 扫描行数 / 次 | 1835 万 | 142 万 | 下降 92.3% |
| `Created_tmp_disk_tables` | 12/s | 0/s | 彻底归零 |
| InnoDB 磁盘临时表写带宽 | 320MB/s | 0MB/s | 磁盘压力消除 |

不过要注意，扫描行数从 1835 万降到 142 万，是因为加了 `status = 1` 过滤后只有约 72% 的订单是已支付状态，并且索引覆盖避免了整表回表。更本质的收益是把随机回表变成顺序叶子扫描，CPU 与 IO 抖动同时大幅收窄。

### 7.2 在线加索引与回滚

线上大表加索引绝不能直接 `ALTER TABLE ADD INDEX` 阻塞业务。我们用 `ALGORITHM=INPLACE, LOCK=NONE` 在低峰期加索引，1836 万行耗时约 6 分 40 秒，期间读写不阻塞，但必须盯紧 innodb 临时排序文件空间与主从延迟。

灰度落地分三步：先在从库执行并对比主从延迟；再把读流量切 10% 到从库并验证 `EXPLAIN` 确实选中新索引；最后把应用层 SQL 推到全量并撤下临时冗余索引。配套的监控告警和回滚校验脚本如下：

```bash
#!/usr/bin/env bash
set -euo pipefail
MYSQL="mysql -h127.0.0.1 -uroot -p${DB_PASS} trade"

# 1. 核对新索引是否已生效
$MYSQL -e "SHOW INDEX FROM order_fact WHERE Key_name='idx_status_user_created';"

# 2. 复核执行计划不含临时表与排序
PLAN=$($MYSQL -N -e "EXPLAIN SELECT user_id, MIN(created_at), COUNT(*) \
  FROM order_fact WHERE status=1 GROUP BY user_id;")
echo "$PLAN" | grep -q "Using temporary" && { echo "STILL TEMP!"; exit 1; } || true

# 3. 记录回滚 DDL（仅在确认新索引导致写入抖动时使用）
echo "ROLLBACK: ALTER TABLE order_fact ADD INDEX idx_user (user_id), \
  DROP INDEX idx_status_user_created, ALGORITHM=INPLACE, LOCK=NONE;"
```

对应的 Prometheus 告警配置也会同时盯住磁盘临时表和主从延迟，避免单看应用 QPS 掩盖底层风险：

```yaml
groups:
  - name: mysql-groupby-guard
    rules:
      - alert: MySQLTmpDiskTableHigh
        expr: rate(mysql_global_status_created_tmp_disk_tables[5m]) > 5
        for: 3m
        labels:
          severity: warning
        annotations:
          summary: "MySQL 磁盘临时表创建速率过高，请排查 GROUP BY 索引"
      - alert: MySQLFilesortSpike
        expr: rate(mysql_global_status_sort_merge_passes[5m]) > 2
        for: 2m
        labels:
          severity: crit
        annotations:
          summary: "多路归并排序激增，sort_buffer_size 溢出"
```

## 八、六个高频坑与上线前检查清单

### 8.1 六个高频踩坑复盘

在实际优化大表 `GROUP BY` 时，最容易白忙活半天的往往不是 SQL 语法，而是下面六个隐藏细节。每条都对应我们真实踩过的坑：

| 高频坑 | 现象表现 | 根因定位 | 正确做法 |
| --- | --- | --- | --- |
| 只看 `Using index` 忽略 `Using temporary` | 以为全走索引却依然极慢 | 覆盖索引没按分组序排列 | 要求 `Extra` 无 temporary 与 filesort |
| 索引列顺序放反 | 加了索引但执行计划不选 | 等值条件未放最左前缀 | 高频等值过滤列放最左 |
| `WHERE` 里用了范围或函数 | 松散扫描凭空失效 | 非等值前缀打破分组有序性 | 改写范围条件或补函数索引 |
| 把 `GROUP BY` 当去重表全量扫 | 高基数随机跳跃反而变慢 | 误判松散扫描绝对优于紧凑扫描 | 对比 `Handler` 与真实基数 |
| 盲目拉大 `tmp_table_size` | 内存涨了但落盘仍存在 | 8.0 `TEMPTABLE` 不看该值 | 调 `temptable_max_ram` 并查 mmap |
| 线上高峰期直接加索引 | 磁盘吞吐打满引发抖动 | DDL 构建阶段写入合并放大 IO | 低峰 `LOCK=NONE` 并限速监控 |

### 8.2 上线前检查清单

每次把 `GROUP BY` 优化方案推上生产，逐项打勾确认，能过滤掉九成以上的假优化：

| 检查项 | 验证方法 | 合格标准 |
| --- | --- | --- |
| 执行计划复核 | 对真实参数跑 `EXPLAIN FORMAT=JSON` | 临时表与 filesort 均消失或可控 |
| 行扫描量核对 | 读 `Handler_read_rnd_next` 与 `rows_examined` | 相比优化前下降一个数量级 |
| 参数不越界 | 核对 `sort_buffer_size` 与连接数乘积 | 峰值排序内存不超实例 20% |
| 函数索引一致性 | 确认 SQL 表达式与 `SHOW INDEX` 相同 | 不存在隐式转换或格式差异 |
| DDL 与回滚预案 | 预演 `ALGORITHM=INPLACE, LOCK=NONE` | 构建时长与备用回滚命令已记录 |
| 观测告警生效 | 压测触发磁盘临时表阈值 | 告警能在 3 分钟内送达值班群 |

`GROUP BY` 优化本质上是尊重 B+ 树的有序结构，能跳就跳、能覆盖就覆盖，实在跳不过去也要把临时表稳稳留在内存里。把执行计划检查、索引顺序核对与临时表落盘监控做成固定流程，大促前就不必再靠临时救火赌运气。
