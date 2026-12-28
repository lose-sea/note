# MySQL 生成列与虚拟索引实战：加速复杂表达式与 JSON 聚合

> 运营报表上线第三周，核心查询突然从 120ms 恶化到 14 秒。翻开慢日志一看，SQL 里满是 `JSON_UNQUOTE(JSON_EXTRACT(ext, '$.channel'))` 和 `DATE_FORMAT(created_at, '%Y-%m')`，即便表上建了好几个联合索引，优化器也只能乖乖全表扫完 600 万行。后来我把高频表达式和 JSON 路径抽成 MySQL 生成列并挂载虚拟索引，零冗余落盘就把聚合查询压回了 38ms。

这篇文章结合真实订单事件表改造经验，带你彻底搞清 MySQL 生成列（Generated Column）的两种模式、虚拟索引命中条件、8.0 多值索引、在线变更风险以及 ORM 映射实践。文中所有 SQL 与脚本均可直接放到 MySQL 8.0 环境验证。

## 一、慢查询困局与生成列引入动机

业务发展到中期，很多表都会为了扩展性塞进一个 `JSON` 扩展字段，或者在统计查询里频繁对时间、字符串做函数加工。初期数据只有十几万行，CPU 硬扛一下看不出问题；一旦表膨胀到几百万行，问题就会集中爆发。

### 1.1 表达式索引失效现场

在 MySQL 里有一条非常经典的原则：**对索引列做函数计算或复杂表达式转换，B+ 树索引大概率失效**。这是因为 B+ 树只按原始列值有序排列，它并不知道 `LOWER(email)` 或 `amount * discount` 运算后的顺序。

过去为了绕开这个限制，开发团队往往会在业务代码里多维护一个冗余字段，比如 `email_lower` 或 `month_bucket`。但这种「应用层双写」非常脆弱：只要漏改一个入口脚本或临时订正数据时忘了同步，两个字段就会悄悄出现脏数据。

### 1.2 JSON解析拖慢聚合查询

随着灵活业务配置增多，订单扩展信息、风控打标、营销活动参数普遍放进 `JSON` 列。查询时每次都要调用 `JSON_EXTRACT` 或 `->>` 操作符，MySQL 不得不把整行聚簇索引记录读出来，在内存里反序列化 JSON 文档再提取目标键。

如果再叠加上 `GROUP BY` 和 `SUM()` 聚合，即使你的 `WHERE` 条件里带有时间范围，一旦过滤后仍有几十万行候选数据，CPU 和缓冲池 I/O 依然会迅速飙高，甚至连带拖慢线上的正常下单事务。

### 1.3 版本前提与适用边界

生成列从 MySQL 5.7 正式引入，到了 MySQL 8.0 进一步完善了函数索引和多值索引能力。在开始改造之前，建议先确认线上实例版本至少为 5.7.17，更推荐 MySQL 8.0.21 以上，避开早期版本的若干优化器 Bug。

它最适合「读写比高、表达式确定、查询模式稳定」的场景，例如 JSON 常用筛选键、大小写归一化邮箱、时间分桶统计和派生金额。反过来，如果你的表达式里包含 `NOW()`、`RAND()` 或 `UUID()` 等非确定性函数，MySQL 会直接拒绝创建。

## 二、虚拟列与存储列底层机制对比

生成列的核心在于「列值由数据库自动根据表达式推导，禁止业务直接写入」。根据是否真正落盘占用行空间，它被分成 `VIRTUAL`（虚拟列）和 `STORED`（存储列）两种，二者的读写路径差异巨大。

```mermaid
flowchart LR
    subgraph 写入路径
        W[INSERT / UPDATE] --> V1{VIRTUAL 列}
        W --> S1{STORED 列}
        V1 -->|不写聚簇索引| V2[仅在建有索引时写入二级索引B+树]
        S1 -->|计算并落盘| S2[写入聚簇索引与二级索引]
    end
    subgraph 查询路径
        Q[SELECT / GROUP BY] --> I{命中二级索引?}
        I -->|是| R1[直接走索引扫描/覆盖查询]
        I -->|否| R2[回表读取并实时计算或读STORED值]
    end
```

### 2.1 VIRTUAL列运行期计算

`VIRTUAL` 是默认选项。它在聚簇索引的数据页里**不占任何字节**，平时写入或更新主记录时不需要重算并落盘该列；只有当你主动读取它时，MySQL 才在运行期按表达式实时算出结果。

真正的威力来自「在 `VIRTUAL` 列上建二级索引」。一旦建了索引，InnoDB 就会把表达式的计算结果有序存进该二级索引的 B+ 树里。写入主表时仅在索引维护阶段算一次并更新二级索引树；查询时如果只取索引覆盖列，甚至无需回表就能直接完成聚合。

### 2.2 STORED列落盘存储机制

`STORED` 列在每次 `INSERT` 或 `UPDATE` 时立即计算结果，并像普通列一样把真实值写进聚簇索引的数据页。它的读取效率在「未建索引且表达式极其耗 CPU」时略高于 `VIRTUAL`，但在绝大多数加了索引的场景下并无明显优势。

代价却实打实摆在那里：第一，表体积会明显膨胀，降低缓冲池能缓存的记录行数；第二，加减 `STORED` 列通常需要重建整张表，对几千万行的大表非常不友好。因此我的默认选型原则很简单：**九成以上场景优先选 `VIRTUAL`，只有在表达式计算极重且不能建索引时才考虑 `STORED`**。

| 对比维度 | VIRTUAL 虚拟列 | STORED 存储列 | 应用层冗余列 | 8.0 函数索引 |
| --- | --- | --- | --- | --- |
| 聚簇索引空间 | 0 字节 | 占用完整列空间 | 占用完整列空间 | 0 字节 |
| 建索引支持 | 支持普通/联合索引 | 支持普通/联合索引 | 支持所有索引 | 仅隐藏表达式索引 |
| 数据一致性 | 数据库强保证 | 数据库强保证 | 依赖代码双写，易漂移 | 数据库强保证 |
| SELECT 直接可见 | 是，可按列名查询 | 是，可按列名查询 | 是 | 否，需写完整表达式 |
| 加列 DDL 成本 | 极低（元数据级） | 高（常需重建表） | 中高 | 与二级索引相当 |
| 适用推荐度 | 首选 | 少量重计算场景 | 逐步淘汰 | 临时补单一索引 |

从表里能明显看出，MySQL 8.0 的函数索引本质上底层也是自动帮你建了一个隐藏的 `VIRTUAL` 生成列并挂载索引。区别在于显式定义 `VIRTUAL` 列后，业务 SQL、BI 报表和 ORM 可以直接按列名引用，可读性和可维护性好得多。

## 三、JSON字段抽取与虚拟索引实战

下面用一份接近真实电商/SaaS 场景的订单事件表做演示。原始表每天新增约 30 万行，业务需要高频按「租户 + 渠道 + 支付方式 + 月份」统计订单数和成交额。

### 3.1 订单事件表结构设计

假设原始表的扩展字段 `ext` 存放了渠道、设备端、优惠券标签和子商户列表，结构类似下面这份样例 JSON：

```json
{
  "channel": "wechat_mini",
  "pay_method": "wxpay",
  "client_ver": "4.12.0",
  "region": "cn-east",
  "promo_tags": ["vip_discount", "new_year", "free_ship"],
  "discount_cent": 1500
}
```

如果直接在 SQL 里写 `WHERE ext->>'$.channel' = 'wechat_mini' AND ext->>'$.pay_method' = 'wxpay'`，没有虚拟列支撑时，无论表上原本有多少索引，MySQL 都只能退化为全表扫描。

### 3.2 建立虚拟列与联合索引

改造时把筛选频率最高的 `channel`、`pay_method` 和用于计算的 `discount_cent` 抽成 `VIRTUAL` 列，并按「等值条件在前、范围条件在后、聚合值放在末尾做覆盖」的顺序建联合索引：

```sql
CREATE TABLE orders_event (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  tenant_id INT UNSIGNED NOT NULL,
  amount_cent INT UNSIGNED NOT NULL,
  created_at DATETIME NOT NULL,
  ext JSON NOT NULL,
  ch VARCHAR(32) GENERATED ALWAYS AS
    (JSON_UNQUOTE(JSON_EXTRACT(ext, '$.channel'))) VIRTUAL,
  pm VARCHAR(24) GENERATED ALWAYS AS
    (JSON_UNQUOTE(JSON_EXTRACT(ext, '$.pay_method'))) VIRTUAL,
  disc_cent INT UNSIGNED GENERATED ALWAYS AS
    (IFNULL(CAST(JSON_EXTRACT(ext, '$.discount_cent') AS UNSIGNED), 0)) VIRTUAL,
  PRIMARY KEY (id),
  KEY idx_tenant_ch_pm_dt (tenant_id, ch, pm, created_at, amount_cent, disc_cent)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

留意我刻意把 `amount_cent` 和 `disc_cent` 也挂在了联合索引尾巴上。这样统计成交额和优惠总额时，MySQL 只需要顺着 `idx_tenant_ch_pm_dt` 这棵二级索引扫完目标区间，全程 `Using index`，**零回表**直接算出结果，速度能比普通索引再快一个量级。

| 查询写法 | 是否命中虚拟索引 | 常见踩坑说明 |
| --- | --- | --- |
| `WHERE ch = 'wechat_mini'` | 命中 | 最直接、最推荐的写法 |
| `WHERE ext->>'$.channel' = 'wechat_mini'` | 通常命中 | 优化器支持等价替换，需 `EXPLAIN` 确认 |
| `WHERE JSON_EXTRACT(ext, '$.channel') = 'wechat_mini'` | 容易失效 | 带引号的 JSON 类型与 `VARCHAR` 不匹配 |
| `WHERE JSON_UNQUOTE(ext->'$.channel') = 'wechat_mini'` | 取决于版本与排序规则 | 建议统一改写为直接查生成列名 |

生产实践里不要依赖优化器的「隐式表达式替换魔法」。尽量在 SQL 和 ORM 中**直接引用生成列名 `ch`**，既杜绝跨小版本升级后优化器不再替换的隐患，也让慢查询审计一目了然。

## 四、复杂表达式固化与类型对齐坑

除了 JSON 路径抽取，生成列在普通标量字段的复杂计算里同样非常能打。但这里藏着最容易让新手抓狂的坑：类型精度和字符集排序规则不对齐。

### 4.1 时间分桶与大小写归一

报表最常见的写法是 `GROUP BY DATE_FORMAT(created_at, '%Y-%m')`，或者用户登录时写 `WHERE LOWER(email) = ?`。这两种写法都会让原有时间索引和邮箱唯一索引瞬间失效。

```sql
ALTER TABLE orders_event
  ADD COLUMN ym CHAR(7) CHARACTER SET ascii COLLATE ascii_bin
    GENERATED ALWAYS AS (DATE_FORMAT(created_at, '%Y-%m')) VIRTUAL,
  ADD COLUMN real_cent INT GENERATED ALWAYS AS
    (CAST(amount_cent AS SIGNED) - CAST(disc_cent AS SIGNED)) VIRTUAL,
  ADD KEY idx_tenant_ym (tenant_id, ym, ch);

ALTER TABLE users
  ADD COLUMN email_norm VARCHAR(191)
    CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci
    GENERATED ALWAYS AS (LOWER(TRIM(email))) VIRTUAL,
  ADD UNIQUE KEY uk_email_norm (email_norm);
```

注意给 `ym` 专门指定了 `ascii` 字符集和 `ascii_bin` 排序规则。相比 `utf8mb4`，它能让每个字符从最多 4 字节降到固定 1 字节，联合索引键更紧凑，同一个 16KB 索引页能塞进更多项，树高更矮。

同时在 `real_cent` 的减法里显式用 `CAST(... AS SIGNED)` 转成了有符号整数。如果不转，两个 `UNSIGNED` 列相减万一出现优惠大于原价的异常数据，MySQL 会直接抛 `BIGINT UNSIGNED value is out of range` 报错中断写入！

### 4.2 字符集与类型隐式转换

线上遇到过一次诡异问题：表上明明建了 `ch` 的虚拟索引，业务查询 `WHERE ch = ?` 却走全表扫描。排查半小时才发现，`JSON_UNQUOTE` 返回结果的默认排序规则是 `utf8mb4_bin`（5.7）或 `utf8mb4_0900_ai_ci`（8.0），而应用驱动传参的列排序规则不一致，触发了隐式排序转换。

解决方案很简单：在定义生成列时显式写死 `CHARACTER SET` 与 `COLLATE`，并且确保与业务连接字符集一致；对于数值型 JSON 键，一定要显式 `CAST(... AS UNSIGNED)` 或 `DECIMAL(12,2)`，切忌拿字符串生成列去和数字做比较（例如 `WHERE disc_cent_str = 1500` 会让索引彻底废掉）。

### 4.3 多值索引加速JSON数组

前面的样例 JSON 里还有个数组字段 `"promo_tags": ["vip_discount", "new_year"]`。普通虚拟列只能存标量，面对数组标签统计以前只能 `JSON_CONTAINS` 全表扫。MySQL 8.0.17 之后引入了**多值索引（Multi-Valued Index）**，专门解决 JSON 数组索引难题：

```sql
ALTER TABLE orders_event
  ADD INDEX idx_promo_tags (
    (CAST(ext->'$.promo_tags' AS CHAR(32) ARRAY))
  );

-- 命中 idx_promo_tags 多值索引的查询写法
SELECT id, tenant_id, amount_cent
FROM orders_event
WHERE tenant_id = 42
  AND 'vip_discount' MEMBER OF (ext->'$.promo_tags');
```

多值索引不支持放在联合索引的前缀位置以外去随意混用，且一张表最多建有限个多值索引；单个数组元素太多（例如上百个标签）会造成显著的索引写放大。建议只在元素个数可控（通常 ≤ 15 个）的标签、类目 ID 列表上开启。

## 五、执行计划核验与聚合压测对比

任何索引优化都不能靠感觉拍脑袋，必须用 `EXPLAIN ANALYZE` 盯住实际执行时间、实际扫描行数和回表情况，再用模拟流量压测验证写放大是否可接受。

### 5.1 看懂EXPLAIN关键字段

升级到 MySQL 8.0.18 之后，我基本不再只看静态 `EXPLAIN`，而是直接跑 `EXPLAIN ANALYZE` 拿到真实算子树与耗时分布。

```sql
EXPLAIN ANALYZE
SELECT ym, ch, COUNT(*) AS cnt, SUM(amount_cent - disc_cent) AS net_cent
FROM orders_event
WHERE tenant_id = 42
  AND ch = 'wechat_mini'
  AND pm = 'wxpay'
  AND created_at >= '2026-10-01'
  AND created_at < '2026-12-01'
GROUP BY ym, ch;
```

判读时重点盯三个信号：`key` 字段是否明确显示 `idx_tenant_ch_pm_dt`；`Extra` 是否出现了梦寐以求的 `Using index`（覆盖索引，零回表）；以及 `actual rows` 与预估 `rows` 的偏差是否控制在数量级以内——如果预估严重偏离，记得先执行 `ANALYZE TABLE orders_event` 刷新统计信息。

### 5.2 五百万行聚合压测数据

为了给团队一个可量化的参考，我在隔离压测库（4C8G、MySQL 8.0.36、InnoDB Buffer Pool 4GB、表数据 500 万行、平均单行 420B）上分别测试了改造前后的读写表现：

```bash
# 并发 16 线程压测聚合查询，累计执行 200 次取均值
mysqlslap --host=127.0.0.1 --user=bench --password="$PASS" \
  --concurrency=16 --number-of-queries=200 \
  --query="SELECT ch, COUNT(*), SUM(amount_cent - disc_cent) \
    FROM orders_event WHERE tenant_id=42 AND ch='wechat_mini' \
    AND created_at>='2026-11-01' GROUP BY ch"

# 同步观察 Buffer Pool 脏页与写入 TPS 变化
mysql -e "SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool_reads';"
```

压测汇总结果如下（测试环境为同机本地回环，仅用于横向对比相对收益）：

| 压测指标（500 万行） | 优化前（直查 JSON） | 优化后（VIRTUAL + 覆盖索引） | 变化幅度 |
| --- | --- | --- | --- |
| 单次聚合查询 P50 | 4820 ms | 26 ms | 下降 99.5% |
| 单次聚合查询 P99 | 14100 ms | 41 ms | 下降 99.7% |
| 实际扫描行数 | 5,000,000 行 | 68,420 行 | 减少 98.6% |
| 物理读次（冷热混压） | 高（频繁挤出热页） | 极低（索引覆盖命中） | 显著缓解 |
| 单表写入 TPS（无批量） | 2,840/s | 2,610/s | 下降 8.1% |
| 磁盘占用增量 | 基准 2.1 GB | + 310 MB（仅二级索引） | 增长 14.8% |

可以看到，虽然多了一个联合二级索引让单行写入吞吐轻微下降约 8%，磁盘增加 310MB，但换来的是查询耗时两个数量级的压缩以及缓冲池抖动消失，这笔交易在读写比高于 5:1 的业务表上稳赚不赔。

## 六、大表在线变更与回滚安全方案

理论再漂亮，在线上千万级大表上敲错一条 `ALTER TABLE` 也可能直接锁死生产。加生成列和加索引是两种完全不同的 DDL 行为，务必拆成两步执行并提前评估算法。

### 6.1 ALGORITHM选型与锁表

在 InnoDB 中，单纯新增一个 `VIRTUAL` 生成列只需要改数据字典（`INSTANT` 或元数据级），几乎不耗时也不拷贝表。但如果同时顺手加了 `STORED` 列，往往会退化为 `COPY` 算法，拷贝整张表并长时间持有写入限制。

更稳妥的操作是**先加 `VIRTUAL` 列，再单独挂二级索引**。这样第一步毫秒级完成；第二步使用 `ALGORITHM=INPLACE, LOCK=NONE` 在线构建索引，业务读写全程不断流。

| DDL 操作 | 常见 Algorithm | 锁行为 | 千万行级风险 | 推荐做法 |
| --- | --- | --- | --- | --- |
| 新增 `VIRTUAL` 列 | INSTANT / INPLACE | 短暂 MDL | 低（仍需避开长事务） | 直接执行，设超时 |
| 新增 `STORED` 列 | COPY | 阻塞写入 | 高（耗时久、占满 IO） | 必须走 gh-ost / pt-osc |
| 给 `VIRTUAL` 列加索引 | INPLACE | 仅首尾 MDL | 中（耗 IO 与复制延迟） | 拆开执行并盯主从延迟 |
| 删除 `VIRTUAL` 列（无索引） | INSTANT | 短暂 MDL | 低 | 先删引用代码再删列 |

如果线上表已经超过 2000 万行，或者主从复制延迟已经超过 10 秒，建议直接上 `gh-ost` 工具来做无锁影子表切换，并通过下面的参数控制对业务库的冲击：

```yaml
gh_ost_policy:
  table: "orders_event"
  max_load: "Threads_running=40"
  critical_load: "Threads_running=80"
  critical_load_interval_millis: 1000
  max_lag_millis: 3000
  chunk_size: 1000
  nice_ratio: 0.2
  concurrent_rowcount: false
  exact_rowcount: false
```

这组参数的核心思想是「宁可慢一点，绝不抢线上命」：只要活跃线程数超过 40 或从库延迟大于 3 秒，变更自动限速甚至暂停，等业务低峰过去再继续推进。

### 6.2 灰度校验与无损回滚

大表加完虚拟列与索引后，先别急着把所有读流量切过去。第一步执行抽样对账脚本，随机取 10000 条记录对比「原 JSON 表达式」与「新生成列值」是否完全一致；第二步在业务层加配置开关，按 10% → 50% → 100% 灰度放量，持续盯住慢查询数和 CPU 曲线。

回滚同样要留后手。由于原有 JSON 字段和业务写入逻辑都没有删除，万一新索引引入了计划外执行偏差或写入抖动，只需把读开关切回旧 SQL，必要时用 `ALTER TABLE ... DROP INDEX`（INPLACE）瞬间摘掉新增索引，业务在 30 秒内就能无损退回起点。

## 七、业务查询改写与ORM映射实践

数据库层准备好了，最后一步是让应用代码优雅地用上生成列，避免后续新来的同事误把值传进 `INSERT` 语句引发报错。

### 7.1 ORM生成列映射写法

在 Python 后端生态里，SQLAlchemy 1.4 / 2.0 原生支持通过 `Computed` 声明生成列。这样 ORM 在生成 `INSERT` 和 `UPDATE` 语句时会自动跳过该列，绝不会触发 MySQL 的 `The value specified for generated column is not allowed` 错误。

```python
from sqlalchemy import Computed, Integer, JSON, String, select
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

class Base(DeclarativeBase):
    pass

class OrderEvent(Base):
    __tablename__ = "orders_event"
    id: Mapped[int] = mapped_column(primary_key=True)
    tenant_id: Mapped[int] = mapped_column(Integer)
    amount_cent: Mapped[int] = mapped_column(Integer)
    ext: Mapped[dict] = mapped_column(JSON)
    ch: Mapped[str] = mapped_column(
        String(32),
        Computed("JSON_UNQUOTE(JSON_EXTRACT(ext, '$.channel'))", persisted=False),
    )

# 查询时直接用 OrderEvent.ch，自动命中虚拟索引
stmt = select(OrderEvent.id, OrderEvent.amount_cent).where(
    OrderEvent.tenant_id == 42, OrderEvent.ch == "wechat_mini"
)
```

上面把 `persisted=False` 对应到 MySQL 就是 `VIRTUAL` 列；若设为 `persisted=True` 则对应 `STORED` 列。如果你团队用 Django 或 MyBatis，同样记得在模型或 Mapper XML 里把生成列排除出写入字段清单（Django 5.0+ 已内置 `GeneratedField`）。

### 7.2 定时巡检与索引健康度

生成列建得多以后，最怕随着业务迭代变成「无人引用的僵尸索引」，白白拖慢写入速度。我习惯每月跑一次巡检脚本，查 `sys.schema_unused_indexes` 与 `performance_schema.table_io_waits_summary_by_index_usage`，列出连续 30 天读计数为 0 的虚拟索引，和对应负责人确认后及时下线。

同时建议把 `information_schema.COLUMNS` 里 `EXTRA LIKE '%GENERATED%'` 的列清单导出到文档库，在 PR 评审规则里加上一条：**新增 JSON 字段筛选需求前，优先查现有生成列是否可复用，不要重复建语义相同的虚拟列**。

## 八、六个高频坑与上线前检查清单

为了帮你上线少走弯路，这里整理了团队实战中踩痛过的六个高频坑，以及每次改造前的核对清单。

### 8.1 最易踩的六个高频坑

| 编号 | 高频坑现象 | 真实根因 | 修复与规避方案 |
| --- | --- | --- | --- |
| 1 | 业务 `INSERT` 突然报 3105 错误 | 代码或 `INSERT INTO t VALUES (...)` 显式给生成列赋值 | 显式列出写入列名，ORM 用 `Computed(..., persisted=False)` |
| 2 | 建了虚拟索引但 `EXPLAIN` 仍全表扫 | 生成列字符集/类型与查询参数不一致触发隐式转换 | 显式指定 `CHARACTER SET`/`COLLATE` 并对齐数值类型 |
| 3 | 减法表达式偶发报错导致写入中断 | 两个 `UNSIGNED` 字段相减得到负数触发溢出 | 表达式内先 `CAST(... AS SIGNED)` 再做差值运算 |
| 4 | 加 `STORED` 列直接把主库写入堵死 | 未评估 DDL 算法，触发全表 `COPY` 锁写 | 默认用 `VIRTUAL`；必须用 `STORED` 时走 `gh-ost` |
| 5 | 升级小版本后 JSON 写法索引失效 | 依赖了优化器隐式替换 `ext->>'$.k'`，未直接写列名 | 所有高频查询一律直接引用生成列名 |
| 6 | JSON 数组多值索引拖垮写入吞吐 | 往数组里塞了上百个元素，引发严重索引写放大 | 仅在元素数 ≤ 15 的标签字段上建多值索引 |

### 8.2 上线前逐项检查清单

动手改生产库之前，逐条过完下面这份清单：

- [ ] **版本与确定性**：确认 MySQL 版本 ≥ 5.7.17（推荐 8.0.21+），且生成列表达式不含 `NOW()`、`RAND()` 等非确定性函数。
- [ ] **默认选型检查**：优先使用 `VIRTUAL` 列；若选用 `STORED`，必须书面说明不能建索引的原因与空间预算。
- [ ] **字符集与类型对齐**：字符串列显式声明 `CHARACTER SET` / `COLLATE`；JSON 数字键显式 `CAST`；无符号减法转 `SIGNED`。
- [ ] **联合索引顺序**：确认满足最左前缀，高频等值过滤在前、范围在后，聚合字段酌情挂尾部实现覆盖索引。
- [ ] **执行计划核验**：在预发真实数据量上跑通 `EXPLAIN ANALYZE`，确认命中目标索引且预估行数无数量级偏差。
- [ ] **分步无锁变更**：拆开「加 `VIRTUAL` 列」和「加二级索引」两步执行，大表或高延迟场景统一走 `gh-ost`。
- [ ] **ORM 与全列写入排查**：全局搜索该表的 `INSERT INTO ... VALUES`、`SELECT *` 导出及 ORM 模型，确认未给生成列赋值。
- [ ] **灰度对账与回滚预案**：准备新旧写法对比脚本与 `DROP INDEX` 回滚语句，保留原 JSON 列不删至少两周。

生成列与虚拟索引并不是什么黑科技，但用对了位置就是性价比极高的「手术刀」。在盲目考虑分库分表或引入 ClickHouse 之前，先把热表达式和 JSON 高频键用 `VIRTUAL` 覆盖索引理顺，往往花一下午时间就能把报表延迟降下两个数量级。
