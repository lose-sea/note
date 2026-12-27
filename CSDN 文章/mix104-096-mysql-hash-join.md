# MySQL 多表 JOIN 算法实战：BNL、Hash Join 与驱动表选择

> 一次常规的 5.7 升 8.0 变更后，运营后台的“订单对账导出”从 1.8 秒骤降到 46 秒，紧接着磁盘临时目录在午高峰被写满 40GB，整个从库 IO 飙到 98%。
> DBA 第一时间把锅甩给了 SQL 写法，但同一条语句在老库跑得好好的；真正拉开差距的，是 MySQL 8.0 用 Hash Join 替代 BNL 后，在驱动表选错和 `join_buffer_size` 偏小叠加时触发了大规模磁盘溢写。

## 一、故障现场：慢查与临时盘暴涨

### 1.1 升级前后的反差数据

这套报表库承载的是电商结算明细，核心是两张千万级大表与一张百万级维度表，平时只跑离线对账和运营后台导出。

升级到 MySQL 8.0.32 当天下午，监控突然连续报出三条异常：单条查询耗时突破 40 秒、`Created_tmp_disk_tables` 与磁盘句柄暴涨、`Handler_read_rnd_next` 每秒飙过百万。

更诡异的是，我把慢查询 SQL 原封不动拎到测试库跑，却只要 1.4 秒。对比两边的 `EXPLAIN` 计划和参数后才发现，核心症结落在多表 JOIN 算法和内存预算的交互上。

### 1.2 复现慢查询与表结构

为了方便后续对比，我把出事的对账 SQL 抽象成下面这组最小复现：两张表都只有主键和业务日期索引，但关联字段 `batch_code` 因为历史遗留字符集不一致导致索引失效。

```sql
CREATE TABLE t_settlement (
  id BIGINT PRIMARY KEY,
  batch_code VARCHAR(32) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci,
  pay_time DATETIME NOT NULL,
  amount DECIMAL(12,2) NOT NULL,
  KEY idx_pay_time (pay_time)
) ENGINE=InnoDB;

CREATE TABLE t_channel_bill (
  id BIGINT PRIMARY KEY,
  batch_code VARCHAR(32) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci,
  bill_date DATE NOT NULL,
  fee DECIMAL(10,2) NOT NULL,
  KEY idx_bill_date (bill_date)
) ENGINE=InnoDB;

SELECT s.id, s.amount, c.fee
FROM t_settlement s
JOIN t_channel_bill c ON s.batch_code = c.batch_code
WHERE s.pay_time >= '2026-12-01' AND c.bill_date >= '2026-12-01';
```

这两张表在过滤后的行数分别是 `18 万行` 和 `95 万行`。因为排序规则不同（`general_ci` vs `unicode_ci`），就算两边都建了 `batch_code` 索引，优化器也无法走等值索引查找，只能退化到缓冲块关联算法。

### 1.3 JOIN算法选型决策路径

在分析具体执行计划前，先用一张决策图理清 MySQL 8.0 优化器到底是怎么在几种 JOIN 算法之间做选择的。

```mermaid
flowchart TD
    A["进入两表 JOIN 评估"] --> B{"被驱动表关联键可用索引?"}
    B -- "是" --> C{"有 Range/二级索引回表需求?"}
    C -- "单次点查快" --> D["Index Nested-Loop Join (INLJ)"]
    C -- "大批量回表" --> E["Batched Key Access (BKA)"]
    B -- "否: 无索引或类型/字符集隐式转换" --> F{"存在等值 JOIN 条件?"}
    F -- "否: 仅 >/< /OR" --> G["退化 Block Hash/BNL 全扫描"]
    F -- "是" --> H["选择 Hash Join"]
    H --> I{"Build 表能否装入 join_buffer?"}
    I -- "能" --> J["内存 In-Memory Hash Join"]
    I -- "不能" --> K["磁盘分片 On-Disk Hash Join"]
```

这张图里最致命的分支，就是右下角的“磁盘分片 On-Disk Hash Join”。当它发生时，内存里的一次哈希探查，会被拆成几十上百个磁盘临时文件反复读写。

## 二、从NLJ到BNL的成本演变逻辑

### 2.1 四种核心算法对比一览

很多同学把 `Using join buffer` 简单理解成“慢”，其实不同算法在数据量、索引状态和内存充足时的表现相差两到三个数量级。

| 算法名称 | 是否依赖索引 | 时间复杂度(无索引场景) | 磁盘临时文件 | 典型适用场景 |
| --- | --- | --- | --- | --- |
| INLJ (Index Nested-Loop) | 强依赖被驱动表索引 | $O(N \log M)$ | 无 | OLTP 小表驱动大表高频点查 |
| BKA (Batched Key Access) | 依赖索引 + MRR | $O(N \log M)$ 批量顺序 IO | 无 | 回表比例高的中大型范围关联 |
| BNL (Block Nested-Loop) | 不依赖 | $O(N \times M / B)$ | 无 | 5.7 遗留兜底，大数据极慢 |
| In-Memory Hash Join | 不依赖 | $O(N + M)$ | 无 | 8.0 无索引等值关联，内存够装 |
| On-Disk Hash Join | 不依赖 | $O(N + M)$ 加双倍磁盘 IO | 大量分片文件 | 内存不足时 Grace Hash 分治 |

在 5.7 时代，两表各 10 万行无索引关联，走 BNL 且 `join_buffer_size` 默认 256KB 时，内表可能被完整扫描成百上千遍，耗时长达分钟级。

而 8.0 引入 Hash Join 后，只要小表（Build 阶段）能整块放进 `join_buffer`，内表（Probe 阶段）只需要扫一遍，CPU 哈希比对就把耗时压缩到了秒级。

### 2.2 MySQL版本演进的坑点差异

升级时最容易忽视的是不同小版本对 Hash Join 的开放范围并不一致，拿老博客里的结论套新版本很容易误判。

| MySQL 版本 | BNL 状态 | Hash Join 支持范围 | 关键开关行为 |
| --- | --- | --- | --- |
| 5.7 系列 | 默认开启 | 不支持 | 仅能靠加索引或加大 buffer 硬扛 |
| 8.0.18 | 仍存在 | 仅支持无索引等值 Inner Join | hash_join=on 默认开启 |
| 8.0.20 | 彻底移除 | 扩展到 Outer/Semi/Anti/非等值 | 由 block_nested_loop 控制开关 |
| 8.0.23～8.0.36 | 已移除 | 全场景默认首选（无索引时） | 溢出时自动切 Grace Hash 写盘 |
| 8.4 LTS | 已移除 | 延续 8.0 成熟策略 | 更看重直方图与统计信息准确度 |

特别注意 8.0.20 这个分水岭：以前老脚本里习惯加 `SET optimizer_switch='block_nested_loop=off'` 想禁用慢 BNL，升级到 8.0.20+ 后，这个开关直接把 Hash Join 也一起关掉了，迫使优化器退回最原始的 Simple Nested-Loop，查询直接慢 100 倍。

### 2.3 升8.0后为何反而变慢

回到我们线上的事故：在老库 5.7 里，有人曾经专门写死过 `join_buffer_size = 2M` 配合索引 hint，而且老库因为数据只有现在的三分之一，BNL 侥幸没拖爆 IO。

升到 8.0.32 后，默认开了 Hash Join，但那张被选作 Build 表的 `t_channel_bill` 过滤后有 `95 万行`（约 180MB），远远超出 `2MB` 的 `join_buffer_size`。

于是 8.0 在内存不够的情况下触发了 On-Disk Hash Join，把两张表按哈希值切分成 128 对分片文件写进 `tmpdir`，瞬间打爆磁盘 IOPS。

## 三、HashJoin核心流程与内存溢出

### 3.1 构建与探测两阶段流程

理解 Hash Join 不需要啃源码，抓住两个核心动作就够了：

- **Build（构建阶段）**：挑出参与关联的两张表中**预期结果集更小**的那张（理论上是驱动表），逐行读取并按 `join key` 计算哈希值，填入内存中的哈希表。
- **Probe（探测阶段）**：逐行扫描另一张表，用同样哈希函数计算 `join key`，去刚才的内存哈希表里做 $O(1)$ 碰撞查找，命中后返回拼接结果。

如果两张表大小悬殊——比如 A 表 5,000 行、B 表 500 万行——把 A 表拿来 Build，哈希表只占几百 KB，扫描一遍 B 表就能收工，内存和 CPU 都非常优雅。

反过来，如果统计信息过期让优化器误把 500 万行的 B 表拿来 Build，就会瞬间撞穿 `join_buffer_size` 上限。

### 3.2 磁盘分片溢写触发机制

一旦 Build 阶段发现内存哈希表塞不下了，MySQL 8.0 不会直接报错 OOM，而是优雅地退化为 **Grace Hash Join（磁盘分片溢写）**：

1. 把 Build 表剩余数据和 Probe 表全量数据，用第二个哈希函数切分到 $K$ 对临时分片文件中（按 `hash(key) % K`）。
2. 每对分片（Build-i 与 Probe-i）只包含相同哈希桶的记录，因此只需要两两配对加载回 `join_buffer` 做内存哈希关联。
3. 如果某一个分片因为数据倾斜（比如大量 `NULL` 或热点 `batch_code`）依然大于 `join_buffer_size`，还会触发递归分片，磁盘读写次数直接翻倍再翻倍。

最坑的地方在于，这些临时分片文件用的是 `open_files_limit` 里的文件句柄，且每次并发导出都会各自申请一套，午高峰 20 个并发同时触发时，磁盘空间和句柄数几乎是秒满。

### 3.3 数据倾斜对溢写的放大效应

线上排查时我特意统计了 `batch_code` 的分布，发现有接近 11% 的记录因为早期上游未回填，统一写了占位值 `'UNKNOWN'`。

哈希函数再均匀，也挡不住同一个值在磁盘分片里扎堆：装满 `'UNKNOWN'` 的那个分片体积足足是其他分片的 40 倍，导致递归切分深度直接拉满，哪怕调大缓冲池也很难单独靠内存吞掉。

> 凡是涉及无索引 Hash Join 的大表关联，上线前一定要顺手看一眼 `GROUP BY join_key ORDER BY cnt DESC LIMIT 5`。热点空值或默认占位符，是把 O(N+M) 拖回慢查地狱的隐形杀手。

## 四、用EXPLAIN看透真实执行算法

### 4.1 别只看传统表格EXPLAIN

传统表格版的 `EXPLAIN` 在 MySQL 8.0 里表达力很有限，很多时候 `Extra` 列只打印一个 `Using join buffer (hash join)`，你根本看不出它到底走的是纯内存哈希，还是已经掉进了磁盘分片。

实战里我一律用 `EXPLAIN FORMAT=TREE` 先看真实执行树，再在可控范围内用 `EXPLAIN ANALYZE` 拿实际行数和耗时。

```text
-- 反例：误选大表 Build + 触发磁盘溢写（节选）
-> Inner hash join (s.batch_code = c.batch_code)  (cost=198432.10 rows=2100450)
    -> Table scan on s  (cost=0.45 rows=182410)
    -> Hash
        -> Index range scan on c using idx_bill_date  (cost=11203.20 rows=948320)

-- 正例：过滤前置 + 补齐字符集一致 + 小表驱动
-> Nested loop inner join  (cost=64120.55 rows=182410)
    -> Index range scan on s using idx_pay_time  (cost=2810.40 rows=182410)
    -> Index lookup on c using idx_batch_date (batch_code=s.batch_code)
```

读 `FORMAT=TREE` 一定要记住一个反直觉的细节：在 Hash Join 的缩进树里，**带 `-> Hash` 节点的那一侧才是 Build 表**！上面的反例里，`-> Hash` 下面挂的是 94.8 万行的 `c` 表，说明优化器确实把大表放进了哈希表。

### 4.2 用执行分析拿实测数字

光看估算 `cost` 有时候会被过期统计信息欺骗，确认真正瓶颈必须跑 `EXPLAIN ANALYZE`。不过要小心：它会真实执行整条 SELECT，只建议在从库低峰或限速会话里运行。

```sql
-- 会话级先限制单条执行超时（单位毫秒），防止拖垮从库
SET SESSION max_execution_time = 15000;

EXPLAIN ANALYZE
SELECT s.id, s.amount, c.fee
FROM (
  SELECT id, batch_code, amount
  FROM t_settlement
  WHERE pay_time >= '2026-12-01'
) s
JOIN t_channel_bill c ON s.batch_code = c.batch_code
WHERE c.bill_date >= '2026-12-01';
```

看输出时重点盯住两个数字对比：`estimated rows` vs `actual rows`，以及 `actual time` 的第一段（首行返回）与第二段（全量返回）。

如果预估 1.2 万行、实际 95 万行，差值超过 10 倍，那不要急着加 Hint，第一优先级永远是跑 `ANALYZE TABLE` 刷新采样页，或者检查是否开了直方图。

### 4.3 解读JSON格式中的成本细节

当需要把慢查巡检自动化接入 CI 或审核平台时，`EXPLAIN FORMAT=JSON` 比文本树好解析得多，下面是一个真实脱敏后的核心字段片段。

```json
{
  "query_block": {
    "select_id": 1,
    "cost_info": { "query_cost": "198432.10" },
    "nested_loop": [
      {
        "table": {
          "table_name": "c",
          "access_type": "range",
          "rows_examined_per_scan": 948320,
          "cost_info": { "read_cost": "84102.40", "eval_cost": "94832.00" }
        }
      },
      {
        "table": {
          "table_name": "s",
          "access_type": "ALL",
          "using_join_buffer": "hash join",
          "rows_examined_per_scan": 182410
        }
      }
    ]
  }
}
```

只要自动审核脚本扫到 `"using_join_buffer": "hash join"` 同时伴随 `rows_examined_per_scan > 50000`，就能在 SQL 上线前直接拦截提醒开发补索引或核对字符集。

## 五、驱动表选择与扇出放大误区

### 5.1 小表驱动大表的准确前提

“小表驱动大表”是 MySQL 调优最广为流传的口诀，但很多人背了前半句，却忘掉了后面那个极其关键的前提：**小表指的是经过 WHERE 条件过滤后的有效结果集小，而不是表的总行数小**。

此外在 Hash Join 下，构建表（Build）越小，越容易完整装进 `join_buffer_size` 避免磁盘溢写；而在有索引的 INLJ 下，驱动表越小，外层循环触发内表 B+ 树点查的次数就越少。

但如果两张表都在 `WHERE` 里有条件，千万别凭直觉看 `COUNT(*)` 决定谁排前面。

### 5.2 四类常见选错驱动表场景

在排查过的慢查工单里，优化器或开发者选错驱动表，通常逃不出下面四种诱因。

| 选错诱因 | 典型表现 | 根因诊断 | 推荐改写/修复手段 |
| --- | --- | --- | --- |
| 统计信息陈旧 | 估算 200 行实际 40 万行 | 批量导数据后未更新采样 | ANALYZE TABLE + 调高 persistent sample |
| 列相关性强 | 两条件各自 10%，组合仍 10% | 优化器默认列独立相乘低估 | 建联合索引或 MySQL 8.0 直方图 |
| 左连接误写 | LEFT JOIN 右表带强过滤条件 | 无法随意交换左右表顺序 | 把左连接改写为 INNER JOIN 或子查询 |
| 隐式类型/字符集转换 | 关联列有索引却全表扫 | utf8mb4 混用 general/unicode | 统一字段定义与 COLLATE，杜绝函数包裹 |

特别是第三条：只要你写了 `A LEFT JOIN B`，即便 `WHERE` 里明明写了 `B.status = 1`，虽然优化器有时会尝试转为 Inner Join，但在复杂多表关联下仍常被锁死为 `A` 驱动 `B`，一旦 `B` 过滤后只有 50 行而 `A` 有 80 万行，耗时直接起飞。

### 5.3 扇出放大导致后续表全线崩溃

在三表、四表连查时，比单表扫全量更凶险的是**扇出放大（Fan-out）**：如果 A 和 B 关联后，平均每行匹配出 5 行，那么 10 万行驱动表过完 B 就变成了 50 万行；再连一张 1:N 的 C 表，中间结果集直接飙到 250 万行。

此时哪怕 C 表上有主键索引，优化器也要做 250 万次随机点查。解决思路很简单：先在子查询或 CTE 里把不需要展开的明细按关联键聚合（`GROUP BY` 或去重 `EXISTS`），把扇出系数压回 1 以下，再去做后续关联。

## 六、缓冲池大小与溢写参数调优

### 6.1 缓冲大小不是越大越好

知道内存不够会触发磁盘溢写后，很多人的第一反应是去 `my.cnf` 里一把把 `join_buffer_size` 拉到 `256M`。这在生产 OLTP 库上非常危险，因为 **`join_buffer_size` 是会话级甚至单次 JOIN 独占分配的**！

如果一条 SQL 里连了 4 张表，极端情况下可能同时申请 3 个 join buffer；若此时并发 80 个会话，内存瞬间就被吃掉几个 GB，直接引发宿主机 OOM。

| 单次 join_buffer_size | 单表每查询最大占用 | 50 并发理论峰值(假设2个JOIN) | 适用实例规格与场景 |
| --- | --- | --- | --- |
| 256KB (默认) | 256KB | 约 25MB | 高并发纯 OLTP 点查，严禁无索引 JOIN |
| 2MB | 2MB | 约 200MB | 通用混合库，兼顾偶发小表 Hash Join |
| 8MB | 8MB | 约 800MB | 32GB+ 内存的读从库，中小型报表 |
| 32MB～64MB | 32MB～64MB | 3.2GB～6.4GB | 仅限会话级临时 SET，跑完即断开 |

我的铁律是：**全局 `join_buffer_size` 保持在 `2M` 到 `4M` 就够了**；真正需要大内存跑离线对账时，只在那个报表任务的专用会话里 `SET SESSION join_buffer_size = 33554432`，用完关闭连接立即归还，绝不污染线上全局池。

### 6.2 推荐的关键参数组合

下面这份配置片段是我在 32GB 内存的 8.0.32 报表从库上稳定跑了半年的参数取舍，重点兼顾了 Hash Join 吞吐与溢写安全。

```yaml
# my.cnf ([mysqld] 节关键参数，YAML 格式仅作规范对照)
mysqld:
  join_buffer_size: 4M              # 全局克制，防多表多并发打爆内存
  sort_buffer_size: 4M              # 与 join_buffer 保持同量级
  read_rnd_buffer_size: 4M          # 提升 BKA/MRR 顺序回表效率
  tmp_table_size: 64M               # 内存临时表上限，与 max_heap 保持一致
  max_heap_table_size: 64M
  open_files_limit: 65535           # 防止 Grace Hash 分片打满句柄
  innodb_stats_persistent_sample_pages: 64  # 提升大表统计采样精度
  optimizer_switch: "mrr=on,mrr_cost_based=off,batched_key_access=on"
```

注意 `optimizer_switch` 里我并没有动 `block_nested_loop`，在 8.0.20+ 里保持它默认开启，才能正常使用 Hash Join；同时按需开启 `batched_key_access=on`，当回表量很大时配合 `read_rnd_buffer_size` 能把随机 IO 显著压成顺序 IO。

### 6.3 线上持续观测临时文件与句柄

调完参数后，不能凭感觉说“应该好了”，要盯着三个核心状态指标，尤其是 `Select_full_join` 和临时文件创建量。

```bash
# 1. 每 5 秒采样一次全表 JOIN 与临时盘创建增量
mysqladmin -uroot -p ext -i 5 -r | grep -E "Select_full_join|Created_tmp_disk_tables|Sort_merge_passes|Handler_read_rnd_next"

# 2. 查看当前仍在跑的 Hash Join 慢查询
mysql -e "SELECT id, time, state, LEFT(info, 80) FROM information_schema.processlist WHERE command='Query' AND time > 3 ORDER BY time DESC;"

# 3. 核对 tmpdir 磁盘剩余空间与临时文件数
df -h /data/mysql_tmp
ls -la /data/mysql_tmp | head -n 20
```

在健康的 OLTP 主库里，`Select_full_join` 的 5 秒增量应该稳定为 `0`；一旦它开始跳动，哪怕当时 QPS 还不高，也要立刻抓出对应 SQL 去查是不是少了索引或者发生了字符集隐式转换。

## 七、索引下推与执行计划固化实战

### 7.1 根治线上46秒对账SQL

回到开头那条 46 秒的对账查询，我最后并没有靠把 `join_buffer_size` 调到 256MB 硬扛，而是分三步做了根治：

1. **统一字符集排序规则**：在低峰期用在线 DDL 把 `t_channel_bill.batch_code` 的排序规则统一改为 `utf8mb4_general_ci`，消除隐式转换。
2. **补齐覆盖联合索引**：给 `t_channel_bill` 加上 `KEY idx_batch_date_fee (batch_code, bill_date, fee)`，让关联查找直接走索引覆盖，连回表都省掉。
3. **显式过滤热点空值与固化顺序**：业务确认对账不统计 `'UNKNOWN'` 占位行，过滤后结合 `STRAIGHT_JOIN` 固定由行数更小的 `t_settlement` 驱动。

```sql
-- 1. 统一字符集并补覆盖索引（生产请用 pt-osc 或 gh-ost 执行）
ALTER TABLE t_channel_bill
  MODIFY batch_code VARCHAR(32) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci,
  ADD INDEX idx_batch_date_fee (batch_code, bill_date, fee);

-- 2. 改写对账 SQL：剔除热点占位符并固化小表驱动
SELECT /*+ MAX_EXECUTION_TIME(10000) */ s.id, s.amount, c.fee
FROM t_settlement s
STRAIGHT_JOIN t_channel_bill c
  ON s.batch_code = c.batch_code
WHERE s.pay_time >= '2026-12-01'
  AND s.batch_code <> 'UNKNOWN'
  AND c.bill_date >= '2026-12-01';
```

上线后实测：执行计划彻底切回 `Nested loop inner join` + 覆盖索引查找，磁盘临时文件归零，单次查询耗时从 `46.2 秒` 跌到了 `0.38 秒`，连 5.7 时代的 `1.8 秒` 都快了将近 5 倍。

### 7.2 确实没法加索引时的保底方案

如果面对的是只读分析库、或者短期内确实来不及改表结构，还有两个低成本止血招数：

- **只查必要列再 Build**：在派生子查询里提前把 `TEXT`、大 `VARCHAR` 裁剪掉，只留关联键和聚合字段，往往能让原本 `180MB` 的 Build 数据瞬间缩水到 `18MB`，直接装进会话级 `join_buffer`。
- **拆批按时间窗口跑**：把一个月的一次性关联拆成按天或按半天循环执行，单次 Build 数据量缩小 30 倍，全程稳稳停在内存 Hash Join 区间。

### 7.3 脚本自动拦截风险SQL

为了不让同类隐患在下次发版悄悄混进来，我写了一段 25 行左右的巡检脚本，在发布流水线里把高频 SQL 的 `EXPLAIN FORMAT=JSON` 过一遍。

```python
import json, pymysql

def inspect_hash_join(conn, sql: str) -> list[dict]:
    with conn.cursor() as cur:
        cur.execute(f"EXPLAIN FORMAT=JSON {sql}")
        plan = json.loads(cur.fetchone()[0])
    warns = []
    def walk(n):
        if isinstance(n, dict):
            t = n.get("table")
            if t and "hash join" in str(t.get("using_join_buffer", "")).lower():
                r = t.get("rows_examined_per_scan", 0)
                if r >= 50000:
                    warns.append({"tbl": t["table_name"], "rows": r})
            for v in n.values():
                walk(v)
        elif isinstance(n, list):
            for x in n:
                walk(x)
    walk(plan)
    return warns
```

只要扫出 `hash join` 且扫描行数超过 5 万行，流水线就会在评论区标黄提示：要么核对字符集与索引，要么确认这段逻辑只跑在隔离报表库上。

## 八、六个高频坑与上线前检查清单

### 8.1 多表JOIN优化的六个高频坑

| 序号 | 高频坑 | 典型故障后果 | 正确做法 |
| --- | --- | --- | --- |
| 1 | 升级 8.0.20+ 仍设 block_nested_loop=off | 连 Hash Join 一起关掉，性能暴跌百倍 | 保持默认开启，用索引与统计信息引导 |
| 2 | 全局猛调 join_buffer_size 到 128M+ | 多表多并发瞬间吃空主机内存 | 全局控在 2M～4M，大任务会话级临时调 |
| 3 | 两表关联列 COLLATE 或类型不一致 | 索引静默失效，误触发磁盘溢写 | 建表规范强校验字符集与类型完全一致 |
| 4 | 只看表格版 EXPLAIN 不看 TREE | 看不出哪张表被选作 Build 节点 | 用 EXPLAIN FORMAT=TREE 盯 -> Hash 侧 |
| 5 | 忽略关联列 NULL 或热点占位值 | 单分片极端倾斜导致递归写盘 | 提前过滤占位值，必要时拆批处理 |
| 6 | 用“总行数小”代替“过滤后小” | 选错驱动表引发百万级扇出放大 | 比较 WHERE 后结果集大小并更新统计信息 |

### 8.2 上线前检查清单

| 类别 | 检查项 | 合格标准 | 确认状态 |
| --- | --- | --- | --- |
| 字段规范 | 关联字段类型、长度、字符集与 COLLATE | 两端定义 100% 一致，无隐式转换 | 待核对 |
| 索引覆盖 | 被驱动表关联列与过滤列是否建联合索引 | 无非预期的 Select_full_join | 待核对 |
| 执行计划 | EXPLAIN FORMAT=TREE 是否出现大表 -> Hash | Build 侧小于当前会话 join_buffer | 待核对 |
| 数据倾斜 | 高频 JOIN 键 Top5 值占比是否异常 | 无占比超 5% 的异常空值/占位符 | 待核对 |
| 参数边界 | 全局 join_buffer_size 与 tmpdir 容量 | 全局 <=4M，临时盘余量 >= 50GB | 待核对 |
| 超时兜底 | 报表查询是否加 MAX_EXECUTION_TIME | 慢查询可自动中断，不拖垮从库 | 待核对 |

总结一句实战心得：**Hash Join 是 MySQL 8.0 留给无索引关联的救命稻草，而不是替代索引的万能药**。看懂 `-> Hash` 节点、管住字符集一致性、守住会话级 `join_buffer_size` 边界，多表关联基本就能告别半夜临时盘爆满的噩梦。
