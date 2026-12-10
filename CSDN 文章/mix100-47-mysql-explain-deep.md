# MySQL 执行计划深入实战：EXPLAIN 字段逐项解读与索引选择

> 同一条 SQL，开发说「有索引肯定快」，DBA 却看到全表扫描。差距不在索引建没建，而在优化器怎么算账——执行计划就是它摊开的账本，看懂账本才能谈优化。

## 一、执行计划两种口径对比

### 1.1 估算与实测的根本区别

MySQL 提供两种观察执行计划的方式。最经典的是 EXPLAIN，它只让优化器把选中的方案打印出来，并不真正执行查询。输出里的 rows 是依据抽样统计推算的「预计扫描行数」，filtered 是条件过滤比例的估计值，两者相乘才约等于预计产出行数。整个过程是纯计算的，毫秒级返回，对线上几乎没有侵入。

EXPLAIN ANALYZE 则不同。MySQL 8.0.18 起它真正执行这条语句，然后把每个算子的实际行数、实际耗时、循环次数挂回计划树。你看到的是「估算值 vs 实际值」并排对照：estimated rows 与 actual rows 的偏离，直接告诉你统计信息是否失真；actual time 的区间，也就是首行时间到末行时间，则告诉你瓶颈发生在准备阶段还是数据读取阶段。一句话概括：EXPLAIN 看优化器怎么想，EXPLAIN ANALYZE 看它想得对不对。

### 1.2 何时使用哪种口径

两者的取舍很现实。EXPLAIN 便宜、安全、适合批量筛查，但可能被过时的统计信息误导；EXPLAIN ANALYZE 真实、能暴露算子级耗时，却会真正消耗资源，在生产大表上直接跑一条返回千万行的 ANALYZE 可能把 IO 打满。我的习惯是先用 EXPLAIN 快速定位可疑语句，只在关键慢查询上用 ANALYZE 做实测校验。

还有一个容易忽略的细节：对于包含子查询或 UNION 的复杂语句，EXPLAIN 传统表格输出会用 id 列标明执行次序，而树形输出天然嵌套，阅读体验更接近真实的数据流。无论用哪种口径，都要在业务低峰期操作，并且不要在 ANALYZE 后面直接跟 UPDATE 或 DELETE，除非你能接受它们真的被执行。这一条不是危言耸听：把 `EXPLAIN DELETE FROM orders WHERE status = 9` 手滑写成 `EXPLAIN ANALYZE DELETE ...`，删除就会真实发生，且当会话开启 binlog 时还会同步到从库。

EXPLAIN ANALYZE 还有一类副作用值得提前知道。如果 SQL 里调用了带副作用的存储函数、触发器，或者用了用户变量赋值，ANALYZE 会把它们一并执行。因此在生产环境做实测前，最好先把语句复制到预发库，确认没有这类隐藏行为。另外，ANALYZE 的输出里多出来的 actual time 是累计耗时，包含等待锁、等待 IO 的时间，不是纯 CPU 时间。一次 actual time 飙高但 rows 很小的算子，往往说明锁竞争或 IO 抖动，而不是索引选错，这两个方向的优化手段完全不同。

## 二、执行计划字段逐项拆解

### 2.1 标识与选择类型字段

id 是查询中每个 SELECT 子句的编号。数字越大越先执行；数字相同则从上往下执行；id 为 NULL 通常表示这是一张物化表或派生表的结果集。看到 id 里有重复值，就要意识到可能存在被优化器改写的子查询。

select_type 描述这个 SELECT 的角色。SIMPLE 表示不含子查询和 UNION 的简单查询；PRIMARY 是最外层查询；SUBQUERY 是标量子查询；DERIVED 是 FROM 里的派生表；UNION 和 UNION RESULT 分别代表 UNION 中的第二个及后续查询与最终去重结果。一个常见的误区是把 DEPENDENT SUBQUERY 当成独立的，其实它依赖外层每一行，性能往往极差，应该改写为 JOIN。

### 2.2 表与访问类型字段

table 列显示当前访问的表名或别名，偶尔会显示 <union1,2> 这类标签，代表 UNION 结果的临时表。partitions 列在分区表场景会告诉你命中了哪些分区，如果明明按分区键过滤却扫描了全部分区，说明分区裁剪失效。

type 是整行里最该先看的字段，它表示访问方法，从优到劣大致是 system、const、eq_ref、ref、range、index、ALL。要求至少达到 range，最好 ref 以上；出现 ALL 未必是错，小表全扫可能比索引回表更便宜，但大表上的 ALL 几乎一定是问题。后面第三节会逐档展开。

### 2.3 索引与行数字段

possible_keys 列出理论上可用的索引，key 是优化器最终选中的索引，key_len 是实际用到的索引字节长度。key_len 非常有用：联合索引 (a,b,c) 只用到 a 时，key_len 往往只等于 a 字段的长度，说明后面的列没参与过滤。通过 key_len 可以反推索引是否被完整利用，比肉眼猜可靠得多。

ref 列显示与索引比较的值来自哪里，可能是常量 const、某个库的列名，或 func 表示函数结果。rows 是预计需要检查的行数，注意它是估算值，不是结果行数。filtered 表示经过条件过滤后剩余行的百分比，比如 rows=10000、filtered=10，意味着预计输出约一千行。把 rows 乘以 filtered 再和其他表比较，才能判断驱动表选得是否合理。

### 2.4 过滤与附加信息字段

Extra 列承载了大量「言外之意」。Using index 是好事，表示覆盖索引，不用回表；Using where 表示在存储引擎返回后还要在 server 层再过滤；Using filesort 和 Using temporary 通常是排序和分组造成的额外开销；Using join buffer 说明连接没走索引，只能靠缓冲区暴力匹配。这些信号在第四节会作为告警项重点讲。

需要强调的是，这些字段必须组合起来读。单看 key 有索引就放心，是新手最常犯的错。一个真实场景：某订单表有 idx_user 索引，查询 user_id 加 status 加 create_time 范围，key 显示用了 idx_user，但 rows 高达几十万、Extra 里还有 Using filesort。此时索引虽然存在，选择性却不够，优化器依然要扫大量行再排序。只有把 type、rows、filtered、Extra 串成一条因果链，才能得出正确结论。

再给一个 key_len 的实际算法。假设某张表有联合索引 (user_id, status, created)，其中 user_id 是 BIGINT 占 8 字节，status 是 TINYINT 占 1 字节，created 是 DATETIME 占 5 字节，且三列都允许为 NULL，那么每列会额外占 1 字节的 NULL 标记位。如果计划里 key_len 显示 9，说明只用到 user_id；显示 10，说明用到了 user_id 加 status；显示 16，才是三列全部参与。 varchar 类型还要把字符集的最大字节数算进去，utf8mb4 下每个字符最多 4 字节，一个 varchar(32) 的 key_len 可能高达成 132 左右。这个数字不需要精确到个位，但它的量级能立刻告诉你联合索引有没有被截断使用。

ref 列也藏着信息。值为 const 代表和常量比较；显示为 db.table.column 代表被驱动表的关联列；显示为 func 则说明右边是函数计算的结果，这种场景通常没法利用索引下推。当你看到 ref 是 NULL 而 type 却是 ref，先怀疑条件里是不是写了 `col = col + 0` 这类表达式，优化器会认为它无法用于索引查找。

## 三、访问方法代价层级解读

### 3.1 常量与唯一访问

system 是 const 的特例，表里只有一行时才会出现，实际业务中很少见。const 表示通过主键或唯一索引一次定位，最多匹配一行，MySQL 把它当作常量对待，速度极快。例如按主键查用户，type 就是 const。

eq_ref 出现在多表连接中，被驱动表通过主键或唯一索引与驱动表关联，对驱动表的每一行最多返回一行匹配。这是连接场景里最理想的访问方法。ref 则用于普通非唯一索引的等值匹配，可能返回多行。区分 eq_ref 和 ref 的关键在于索引是否保证唯一性，而不是返回行数恰好是多少。

### 3.2 范围与全扫描

range 是索引上的范围扫描，适用于 BETWEEN、大于小于、IN 等条件，比逐行回表高效。index 表示全索引扫描，它遍历整个索引树而不是数据行，如果查询只需要索引列，就能避免回表；但如果还要其他列，代价就不一定比全表扫描低。

ALL 是全表扫描。优化器选择 ALL 并非总是失误：表里只有几百行时，读聚簇索引的顺序 IO 可能比「索引扫描加随机回表」更快。但如果一张百万级表出现 ALL，就要立刻检查 WHERE 条件是否对索引列使用了函数、隐式类型转换，或者字符集校对规则不一致，这些都会让索引失效。典型例子是 VARCHAR 类型的 phone 列写成 `WHERE phone = 13800138000`，MySQL 会把数字转成字符串比较，索引直接作废；反过来给索引列套上 `DATE(create_time)` 函数，也会让索引失效，正确写法是 `create_time >= '2026-01-01' AND create_time < '2026-02-01'`。下面的决策图概括了优化器从条件到访问方法的大致路径。

还有一个中间档位叫 index Merge，严格说它不是访问类型而是多种索引扫描结果的合并。当 WHERE 条件里有 `user_id = 1 OR status = 2` 这种 OR 关系，而且两列各有一个索引时，优化器可能分别扫描两个索引再取并集。计划里 type 会显示 index_merge，Extra 里出现 Using union。它看起来聪明，实际往往不如一个设计良好的联合索引，因为多次索引扫描加回表的随机 IO 并不便宜。看到 index_merge 时，优先想的是「能不能把这两个条件合成一个联合索引」，而不是庆祝优化器用了两个索引。

```text
SQL 条件 / 排序需求
        |
        +-- WHERE 等值且唯一索引 ──→ const / eq_ref
        +-- WHERE 等值且普通索引 ──→ ref
        +-- WHERE 范围条件 ───────→ range
        +-- 只需索引列即可覆盖 ───→ index (免回表)
        +-- 无可用索引或代价更高 ─→ ALL (全表扫描)
                 |
        代价 = rows × 页IO + CPU排序 + 回表成本
                 ↓
        选代价最低者，而不是「有索引就用」
```

## 四、额外信息告警信号识别

### 4.1 排序与临时表告警

Using filesort 并不真的意味着写文件，它表示 MySQL 无法利用索引顺序，需要在排序缓冲区或磁盘上额外排序。出现它就该检查 ORDER BY 的列能否和 WHERE 条件一起构成联合索引的最左前缀。例如 WHERE status=2 ORDER BY create_time，建 (status, create_time) 联合索引通常能消除 filesort。

Using temporary 表示需要创建临时表，常见于 GROUP BY 与 DISTINCT 无法走索引、或者多表连接的排序条件跨表。临时表先落在内存，超过 tmp_table_size 会转磁盘，性能断崖式下降。处理思路是让分组列与过滤列尽量落在同一联合索引上，或者改写 SQL 把聚合提前到子查询里减少中间结果集。

### 4.2 条件与反向扫描信号

Using where 出现在 Extra 里说明存储引擎返回行后，server 层还要用 WHERE 条件再过滤一遍。它本身不一定坏，但如果 rows 很大而 filtered 很低，就说明索引没有充分利用过滤条件，应该考虑调整索引列顺序或补全联合索引。这里要区分两种情况：如果索引列只用来定位但条件里还有非索引列，Using where 是必然的；如果所有过滤列都在索引里却仍出现 Using where，那多半是范围条件截断了后续列的使用，比如联合索引 (a,b,c) 中 a 用了范围条件，b 和 c 就没法继续走索引查找，只能在已定位的行里再过滤。

顺便说一个常被混淆的信号 Using index condition。它代表索引条件下推生效，也就是 InnoDB 在索引树里就先过滤一部分条件，减少回表次数。这是 MySQL 5.6 引入的优化，看到它是好事，不要和 Using where 混为一谈。判断标准很简单：Using index condition 说明过滤发生在引擎层、索引访问阶段；Using where 说明过滤发生在 server 层、行已返回之后。前者省掉的是回表 IO，后者省掉的只是网络或上层处理，代价完全不同。

Backward index scan 是 MySQL 8.0 对 InnoDB 的增强，表示优化器决定反向扫描索引来满足 ORDER BY DESC，这是好事，不需要再加反向索引。相反，如果看到 Using join buffer 且连接表数据量都很大，基本可以断定缺少合适的连接索引，需要优先在驱动列的关联字段上建索引。把这些信号按「是否产生额外工作」分类，排查效率会高很多。

## 五、优化器选错索引的原因

### 5.1 统计信息过时的影响

优化器依赖统计信息估算代价，而统计信息并非实时更新。一张频繁写入的订单表，删除了几百万行历史订单后，SHOW INDEX 里的 Cardinality 可能还停留在旧值。优化器据此认为某个索引选择性很好，结果选出一条实际要扫全表的计划。这类问题在批量删除、数据归档之后尤其高发。

触发更新的手段是 ANALYZE TABLE。MySQL 8.0 默认采样统计，innodb_stats_persistent 打开后统计会持久化。执行 ANALYZE TABLE 会重新采样，但也可能带来短暂的元数据锁和统计抖动，所以不要在业务高峰对超大表贸然执行。另一个办法是用 SET GLOBAL innodb_stats_auto_recalc 让系统在变更超过阈值时自动重算。

### 5.2 基数与排序偏好

低基数列是另一大诱因。status 只有几个取值，即使建了索引，优化器也可能判断走索引加回表不如全表扫描划算。更隐蔽的是 LIMIT 与 ORDER BY 的组合：优化器为了尽快返回前 N 行，可能放弃选择性更好的索引，转而选择能直接提供有序结果的索引，即使它要扫描更多行。这不是优化器错了，而是它的目标是「最快返回第一行」而不是「总扫描行数最少」。

当 WHERE 条件里有多个候选索引时，优化器还会参考索引的区分度和回表成本。一个看似更「精准」的索引，如果每次命中都要随机回表几万次，总代价可能高于一个顺序扫描的次优索引。理解这一点，就不会每次看到「没用我以为会用的索引」就急着加 hint。

### 5.3 统计更新与直方图

MySQL 8.0 引入的直方图能改善非索引列的估算。对 status 这类列建直方图后，优化器能知道每个取值的真实比例，而不只是依赖索引的粗略基数。语法是 ANALYZE TABLE orders UPDATE HISTOGRAM ON status WITH 100 BUCKETS；删除直方图用 DROP HISTOGRAM。直方图适合取值分布倾斜、又不在索引里的过滤列，是不改动索引结构的前提下提升估算精度的利器。

排查这类问题有一套固定动作。先用 `SHOW INDEX FROM orders WHERE Key_name = 'idx_status'` 看 Cardinality，把它和 `SELECT COUNT(DISTINCT status) FROM orders` 的真实值对比；偏差明显就在低峰期执行 `ANALYZE TABLE orders` 重新采样。如果倾斜列的分布特别不规则，比如 status=2 占 90%、其余状态共占 10%，索引基数依然给不出准确比例，这时就该补直方图：`ANALYZE TABLE orders UPDATE HISTOGRAM ON status WITH 100 BUCKETS`。直方图不改动表结构和索引，只是额外存一份列的分布快照，MySQL 8.0 才会用到它。随后再跑一次 `EXPLAIN SELECT * FROM orders WHERE status = 2`，看 rows 有没有向真实值靠拢。

直方图不是越多越好。每个桶都占数据字典空间，列值变更频繁时直方图也会过期，需要重新 ANALYZE。它最适合的是「取值少但分布歪」的列，比如状态码、渠道码、地区编码；对于主键、时间戳这种均匀分布且已有索引的列，直方图带来的收益几乎为零。还有一点要注意：优化器是否采信直方图，取决于它认为查询条件能否从中受益，所以建完直方图后一定要用 EXPLAIN ANALYZE 验证实际行数是否贴近估算，别把「建了」当成「生效了」。

## 六、连接顺序与提示兜底策略

### 6.1 优化器重排连接顺序

多表连接时，优化器会根据估算行数决定驱动表和连接顺序，不会老老实实按 FROM 后面的书写顺序执行。驱动表越小、被驱动表关联索引越高效，整体代价越低。EXPLAIN 输出里靠前的行通常是驱动表，但要注意 nested loop 的实际执行顺序可能和 id 的编号不完全一致，复杂语句建议用树形输出确认。

当优化器估错行数导致选错驱动表时，可以先尝试改写 SQL：把过滤条件更强、结果集更小的表放在前面，或者用派生表提前收敛数据。很多情况下不需要任何 hint，只要让统计信息更准确、让过滤条件更明确，优化器自己就能回归正轨。

### 6.2 提示语法的克制使用

STRAIGHT_JOIN 强制按 FROM 中的表顺序连接，FORCE INDEX 强制使用指定索引，它们都是最后手段。hint 的问题在于把当时的统计状态写死进 SQL：数据分布一变，原本正确的 hint 就可能变成枷锁。更推荐使用 MySQL 8.0 的优化器提示注释，例如 /*+ JOIN_ORDER(u, o) */，语义更清晰，也便于集中管理。

使用 hint 前务必确认三件事：统计信息已更新、索引确实比当前选择更优、并且压测数据证明性能提升。上线后还要定期复查，因为业务增长会让「最优」过期。有些团队把 hint 集中写在视图或应用层 SQL 模板里统一管理，这比散落在代码各处要好，至少改起来只需要动一处。还有一条经验：STRAIGHT_JOIN 只解决驱动表顺序，不解决被驱动表的访问方式，两者经常要配合 FORCE INDEX 使用，但每多一个 hint，SQL 对数据分布的适应性就弱一分，务必克制。下面是一段索引提示的示例，注意 FORCE INDEX 只影响单表访问，STRAIGHT_JOIN 则作用于连接顺序。

```sql
-- 优化器默认选了 idx_created，高峰时段更该走组合索引
SELECT o.id, o.amount
FROM orders FORCE INDEX (idx_user_status)
WHERE o.user_id = 10086 AND o.status = 2
ORDER BY o.created DESC LIMIT 20;

-- 连接顺序兜底：按 FROM 书写顺序执行
SELECT /*+ SET_VAR(sort_buffer_size=8388608) */ u.name, o.id
FROM users u STRAIGHT_JOIN orders o ON o.user_id = u.id
WHERE u.city = 'Hangzhou';
```

## 七、树形执行计划实战解读

### 7.1 树形计划结构解读

MySQL 8.0.16 起 EXPLAIN FORMAT=TREE 输出树形计划，8.0.18 起 EXPLAIN ANALYZE 同样以树形呈现。树形结构把算子之间的父子关系直接画出来，每个节点标注estimated cost 与 estimated rows，一眼就能看出数据从叶子节点向上流动的层次。相比传统表格，它在复杂查询上的可读性优势非常明显。

FORMAT=JSON 则适合程序化处理，它把 cost_info、access_type、index_condition 等字段结构化输出，方便接入监控平台做计划漂移检测。cost_info 里的 query_cost 是优化器的代价估算，单位近似于一次随机页读取的成本，它本身没有绝对意义，但同一条 SQL 在两周内 cost 翻了十倍，基本可以断定数据分布或索引结构发生了变化。把 JSON 计划做每日快照，比对 access_type 和 key 是否变化，是一种很轻量的回归防护。下面这段 JSON 摘录展示了一个范围扫描的关键信息，注意 using_filesort 为 true，说明排序没有被索引消除，这正是需要优化的点。

```json
{
  "query_block": {
    "select_id": 1,
    "cost_info": { "query_cost": "284.60" },
    "ordering_operation": {
      "using_filesort": true,
      "table": {
        "table_name": "orders",
        "access_type": "range",
        "possible_keys": ["idx_user_status", "idx_created"],
        "key": "idx_created",
        "rows_examined_per_scan": 4120,
        "rows_produced_per_join": 4120,
        "filtered": "100.00",
        "index_condition": "created >= '2026-01-01'"
      }
    }
  }
}
```

### 7.2 实际时间定位瓶颈

EXPLAIN ANALYZE 的价值在于 actual time。它的格式是「首行耗时..末行耗时 loops 次数」。首行耗时大，说明准备或下推阶段慢；末行耗时长，说明数据读取是瓶颈；loops 大于一，则表明该算子被重复执行，常见于嵌套循环连接的被驱动表。把 actual rows 和 estimated rows 对比，偏离一个数量级就值得重新收集统计信息。

下面是一组对照。传统 EXPLAIN 只给出估算，而 ANALYZE 揭示了真实情况：条件过滤后实际只返回 98 行，估算却是 4120 行，说明 status 列的选择性被严重高估，直方图或统计更新应该提上日程。

```text
传统 EXPLAIN:  rows=4120  filtered=100.00  (纯估算)

EXPLAIN ANALYZE (MySQL 8.0):
-> Filter: (o.status = 2)  (cost=284.60 rows=4120)
    (actual time=0.031..3.842 rows=98 loops=1)
    -> Range scan on orders using idx_created
       (cost=244.60 rows=4120)
       (actual time=0.028..3.610 rows=4120 loops=1)
```

## 八、六大陷阱与落地验收清单

### 8.1 六个高频陷阱

第一，盲目相信 rows。它是估算值，受统计信息影响，大表上偏离几十倍都很常见，必须用 ANALYZE 校验。第二，无视 filtered。rows 大而 filtered 很低时，真正的产出可能很小，单看 rows 会误判驱动表。第三，滥用 hint。把临时最优写死进 SQL，数据一变就反噬。第四，只用 EXPLAIN 不用 ANALYZE，导致「计划看起来完美、线上依旧慢」。第五，看到 Using filesort 就慌，其实小结果集排序可以忽略，关键是看排序的数据量。第六，忽略 key_len，以为用了联合索引就万事大吉，实际可能只用到最左一列。

### 8.2 上线前验收清单

每次性能优化上线前，建议按这份清单逐项打勾。先在预发环境用 EXPLAIN 确认 type 达到 range 以上，key 是预期索引，key_len 覆盖预期列数。再用 EXPLAIN ANALYZE 核对 actual rows 与 estimated rows 的量级，偏差超过一个数量级就先更新统计或补直方图。确认 Extra 里没有 Using temporary，Using filesort 有索引支撑或结果集足够小。最后用慢查询日志验证优化后的真实耗时，并保留优化前后的计划快照，方便日后回滚或对比。

清单里还可以加两条容易被漏掉的检查。一是确认查询在数据量增长十倍后仍然可控，可以用造数脚本把测试表扩到目标量级再跑一次计划；二是确认索引本身有存在的必要，用 `sys.schema_unused_indexes` 查看长期未使用的索引，避免优化一个查询却拖慢所有写入。优化从来不是单点动作，索引、统计、SQL 写法、数据量四者互相牵制，只有把整条链路都验一遍，才算真正交付。

执行计划不是一次性的答案，而是一份需要持续维护的病历。业务数据在变，统计信息会漂移，索引的收益也会随数据量反转。把解读执行计划变成日常习惯，比记住某一条优化技巧更重要。下次再遇到「有索引却很慢」，愿你先打开计划，而不是先怀疑数据库。
