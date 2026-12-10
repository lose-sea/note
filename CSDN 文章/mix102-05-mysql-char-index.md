# MySQL 字符集与索引中文检索实战

> 凌晨一点，客服群炸了：用户搜"华为手机"，页面却一片空白，数据库里明明躺着二十多条华为手机的商品。
> 我第一反应是查数据，翻了一圈才确定问题不在数据，而在字符集——`latin1` 表加上 `utf8` 连接串，索引在中文面前集体"哑火"。
> 这类坑我踩过不止一次，今天把排查路径、参数选择和校验脚本整理出来，希望能帮你少熬夜。

## 一、乱码背后常是字符集选错

### 1.1 乱码的典型症状

乱码通常有三个特征：写入正常但读出来是问号；网页显示正常、命令行里却是 `??`；同一个词，在两个表里查出来的长相完全不同。

遇到这些症状，先别急着改代码。九成字符集问题发生在建库建表那一刻，改应用只是治标，下次新表照样翻车。

我接手过一个电商订单库，`user_name` 字段存的是"王小明"，读出来却变成一串问号。追到根上，是建表时忘了写 `DEFAULT CHARSET`，库继承了服务器的 `latin1`。

那次排查还有个插曲：`SET NAMES utf8mb4` 一执行，新写入的数据立刻恢复正常，但已落库的旧数据还是问号。后来统计，128 万行里坏了 3.7 万行，清洗整整花了一个周末。所以我的原则永远是先改配置、再谈清洗，顺序反了只会越修越乱。

### 1.2 根源是三层配置

MySQL 的字符集分三层：服务器层、库表层、连接层。三层不一致，比较时就要做隐式转换，转换失败就落成乱码，转换"成功"但语义变了就导致索引失效。

连接层最阴险。`character_set_client`、`character_set_connection`、`character_set_results` 三个变量各管一段，任何一个和表字符集对不上，都会出问题。

```sql
SHOW VARIABLES LIKE 'character\_set\_%';
SHOW VARIABLES LIKE 'collation\_%';
SHOW CREATE TABLE order_item\G
```

检查时先看这三行输出。我要求连接三变量和表字符集保持完全一致，直接堵住乱码入口，比事后清洗数据省一百倍力气。

顺便说一句，`SHOW VARIABLES` 里 `utf8` 这个显示值很有迷惑性：MySQL 8.0 中它是三字节 `utf8mb3` 的别名，四字节版本显示成 `utf8mb4`。判断法宝是看默认排序规则，以 `utf8mb4_` 开头的才是真四字节，别被名字骗了。

### 1.3 连接参数也常背锅

连接层不是只有 MySQL 服务端变量，应用连接串同样能制造乱码。JDBC 少写一个参数，中文就可能全线阵亡。

最常见的坑是 `characterEncoding=utf8`：这个参数不会自动升级成 `utf8mb4`，emoji 和生僻字照样存不进去。

```yaml
spring:
  datasource:
    url: jdbc:mysql://127.0.0.1:3306/shop?useUnicode=true&characterEncoding=utf8mb4&connectionCollation=utf8mb4_0900_ai_ci
    hikari:
      connection-init-sql: SET NAMES utf8mb4
```

Python 端同样要显式指定 `charset="utf8mb4"`，不要依赖服务端默认值。连接层统一了，乱码问题就解决了一大半。

连接串参数还有拼写陷阱：有同事把 `characterEncoding` 写成了 `characterSet`，Spring 静默忽略，服务照常跑、中文照常乱，我排查两小时才在启动日志里看到告警。这类参数错误，最好在压测阶段就写一条中文写入用例盯着，别指望上线后肉眼发现。

## 二、排序规则关系索引成败

### 2.1 字符集与排序规则的关系

字符集决定能存哪些字，排序规则决定怎么比较大小、怎么排顺序。索引是按排序规则构建的，规则一换，整棵索引树都要重建。

`utf8mb3` 一个字符最多占 3 字节，装不下 emoji 和生僻字；`utf8mb4` 最多占 4 字节，能覆盖整个 Unicode 扩展平面，是现在唯一该选的字符集。

```sql
CREATE DATABASE shop DEFAULT CHARACTER SET utf8mb4
  COLLATE utf8mb4_0900_ai_ci;
CREATE TABLE user (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  name VARCHAR(64) NOT NULL,
  PRIMARY KEY (id),
  KEY idx_name (name)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

注意 MySQL 5.7 没有 `utf8mb4_0900_ai_ci`，那会儿推荐 `utf8mb4_unicode_ci`。跨版本建表语句直接抄，很容易在 5.7 上当场报错。

有人问为什么不能干脆一把 `utf8mb4` 梭到底？我的答复是：能。但主从复制、存储过程、触发器里只要有一处写死 `utf8`，就会悄悄退回三字节语义。所以我们的规范是连注释都写全 `utf8mb4`，不写缩写，从源头杜绝歧义。

### 2.2 排序规则的性能差异

排序规则不是能用就行，它直接决定索引比较的快慢。`general_ci` 走简化规则，速度快但区分粗糙；`unicode_ci` 按完整 Unicode 权重比较，更准但略慢。

MySQL 8.0 默认的 `utf8mb4_0900_ai_ci` 基于 Unicode 9.0，同时带 `ai`（不区分重音）和 `ci`（不区分大小写）两个特性，实测比旧规则还快，属于"又要马儿跑又要马儿少吃草"的理想型。

| 排序规则 | 字符集 | 特性 | 适用场景 |
| --- | --- | --- | --- |
| utf8mb4_general_ci | utf8mb4 | 快、规则宽松 | 存量 5.7 库 |
| utf8mb4_unicode_ci | utf8mb4 | 准、稍慢 | 多语言排序 |
| utf8mb4_0900_ai_ci | utf8mb4 | 8.0 默认、均衡 | 新建库推荐 |

排序规则还影响 `ORDER BY`：`_ai_ci` 会把带声调的字符排在一起，`_bin` 则按码点排。导出报表被吐槽"顺序不对"时，先看看是不是两张表排序规则不一致，这个坑我帮业务排查过三次，每次都花了半小时。

### 2.3 三套排序规则怎么选

新建库直接跟随 8.0 默认值最省事。从 5.7 迁移上来的老库，建议先保持原排序规则，别在迁移当天顺手"升级"，否则全表索引重建加排序行为变化，回滚起来极其痛苦。

排序规则还决定大小写敏感度。业务要求用户名不区分大小写，就选 `_ci` 结尾的规则；要求严格区分，就选 `_bin`。我见过登录校验要求大小写敏感、导出报表又不敏感，最后统一成 `utf8mb4_bin` 才消停。

更细的做法是分列处理：用户名唯一索引用 `utf8mb4_bin`，其他字段继续用 `utf8mb4_0900_ai_ci`，两套规则同库共存完全没问题。别为了省事把全库都改成 `bin`，那样中文排序会变得非常别扭。

## 三、前缀索引与中文模糊查询

### 3.1 前缀索引的失效场景

前缀索引只存字段的前 N 个字符，能大幅压缩索引体积，但中文场景很容易翻车：汉字常用字只有几千个，两个词共用一个前缀是常态，"北京"和"北海"前缀都是"北"。

更致命的是 `LIKE '%关键词%'` 这种首尾通配的写法。前缀索引只能帮你定位"开头是什么"，前后都通配时它毫无用武之地，MySQL 只能全表扫。

前缀索引还有一个通病：字段高频更新时，前缀长度改动就要重建索引，重建期间锁写。所以线上改前缀长度前，我会先在从库跑一遍 `ALTER TABLE ... ALGORITHM=INPLACE, LOCK=NONE` 预演，估算出精确的时间窗口再动手。

### 3.2 复合索引与左前缀原则

想用上索引，`LIKE` 的通配符必须放右边：`LIKE '华为%'` 满足最左前缀，能命中索引。但用户搜词常常在中间，"搜索手机"时 `%手机%` 依旧全表扫，任何普通索引都救不了。

复合索引是一条退路：把 `(category, name)` 建在一起，查询写成 `category = '数码' AND name LIKE '华为%'`，能走 ref/range 而不是全表扫。

```sql
ALTER TABLE product ADD KEY idx_name_pre (name(8));
EXPLAIN SELECT * FROM product WHERE name LIKE '%华为%';
-- type = ALL，rows = 120 万，前缀索引没起作用

CREATE INDEX idx_cat_name ON product (category, name);
EXPLAIN SELECT * FROM product
WHERE category = '手机' AND name LIKE '华为%';
-- type = range，rows 从 120 万降到几千
```

复合索引的字段顺序也讲究：区分度高的放前面。`(category, name)` 适合按分类过滤再搜，`(name, category)` 适合热搜词全局精确匹配，两者命中场景完全不同，建之前先用真实查询模板压一遍再定。

### 3.3 前缀长度怎么算

前缀长度不能拍脑袋定。我见过有人统一写 `name(10)`，结果汉字里"北""华"这种高频字一抓一把，`name(10)` 和 `name(2)` 的区分度没差多少，索引却没小到哪去。

正确做法是画区分度曲线：前缀长度从 4 加到 16，每档用 `COUNT(DISTINCT LEFT(name, 8)) / COUNT(*)` 算一遍去重比例，选区分度超过 90% 的最小长度。基数低的中文字段曲线会先陡升再趋平，平台期就是长度下限。

我那个商品表实测：`name(4)` 区分度 62%，`name(8)` 到 91%，`name(12)` 只有 93%。多花四个字符只换 2% 收益，明显不划算，最终选了 `name(8)`，索引占用从 41MB 降到 26MB，查询速度没变化。

### 3.4 覆盖索引兜底方案

首尾通配加超大数据量同时出现时，前缀索引和 LIKE 都救不了，我最终上了"搜索词落表"：把高频词单独抽一张 `product_search` 表，keyword 精确匹配命中主键，再 JOIN 回商品表取详情。

落表结构不复杂：`product_id` 加 `keyword` 建唯一索引，keyword 列再挂 ngram 全文索引兜底；写入由商品服务在更新事务里同步维护，改动加起来不到五十行代码。

这套方案把模糊匹配降维成精确匹配，接口 P99 从 2.1s 压回 380ms。代价是词库会膨胀：日志里出现过 3 万条唯一词，全是带表情符号的拼写变体，我的兜底是给 keyword 加 32 字符长度上限，超长截断并告警，把脏词挡在门外。

## 四、中文全文索引的分词方案

### 4.1 为什么模糊查询撑不住

`LIKE '%词%'` 在百万行上是灾难：每次查询全表扫一遍，CPU 冲到 90%，接口 P99 从 80ms 飙到 3s，慢查询日志每分钟刷几十条。

中文本就没有空格分词，MySQL 默认全文解析器按空格和标点切词，对中文基本失效。想让全文索引干活，必须换 ngram 解析器，它可以按 n 个字符连续切分。

有人改用 `LOCATE`、`INSTR` 代替 LIKE，期望更快。实测在大表上没本质区别——它们同样无法利用普通索引，顶多省掉一次正则解析。真正治本的是换检索结构，而不是换函数。

### 4.2 全文索引的三种模式

全文检索有三种匹配模式：自然语言模式按相关度排序返回；布尔模式支持 `+`、`-`、`*` 操作符精确控制词；查询扩展模式先查一轮再用高频词补查，容易引入噪音，我基本不用。

生产环境我用布尔模式加两字分词，既能保证中文召回，又方便把"手机 -配件"这种排除词写进查询，过滤掉一半垃圾结果。

```sql
SET GLOBAL ngram_token_size = 2;   -- 改完需重启生效
CREATE FULLTEXT INDEX ft_name ON product (name)
  WITH PARSER ngram;

SELECT id, name FROM product
WHERE MATCH(name) AGAINST('手机 华为' IN BOOLEAN MODE);
```

注意 `ngram_token_size` 是全局参数，只能写入配置文件后重启，不能在线改。线上库想调分词粒度，得走维护窗口。

ngram 按字符切而不是按词切："华为手机"会被切成"华为""为手""手机"三个 token。"手机"能命中，但搜"华手"也能命中，召回宽、精度低，这是字符级分词的代价，业务上得接受"宁可多召回、不可漏召回"的取向。

### 4.3 实测中文检索效果

我压测过一张 120 万行的商品表，数据完全相同：`LIKE '%手机%'` 全表扫单条 2.4s；换成 ngram 全文索引后单条 18ms，快了 130 多倍。

代价是索引体积膨胀。VARCHAR(64) 的中文名按两字切分，全文索引约占原表数据量的 40% 到 60%，写入放大和磁盘成本都要提前测算。

| 方案 | 单条耗时 | 支持通配 | 索引体积 | 维护成本 |
| --- | --- | --- | --- | --- |
| LIKE 全表扫 | 2.4s | 任意位置 | 无 | 无 |
| 前缀索引 | 30ms | 仅后缀 | 小 | 低 |
| ngram 全文索引 | 18ms | 任意位置 | 较大 | 中 |

部署时还有个冷知识：ngram 的停用词表基本形同虚设，两字 token 很难撞上英文停用词。想过滤"的""是"这类高频虚词，只能靠业务侧二次过滤，别指望 MySQL 帮你省这步。

## 五、字符集不一致导致连接失效

### 5.1 隐式转换导致全表扫描

两张表 JOIN，一边 `utf8mb4`、一边 `latin1`，MySQL 会先把 latin1 转成 utf8mb4 再比较。转换发生在比较那一刻，另一边的索引直接失效，这是最隐蔽的性能炸弹。

结果就是两张表都有索引，`EXPLAIN` 却显示 `ALL`，慢查询日志里堆满这种"看起来没毛病"的 SQL，DBA 查半天都定位不到根因。

```sql
-- user 表是 latin1，orders 表是 utf8mb4
SELECT COUNT(*) FROM orders o
JOIN user u ON o.buyer = u.name;   -- 隐式转换，u.name 索引失效

SELECT COUNT(*) FROM orders o
JOIN user u ON o.buyer = CONVERT(u.name USING utf8mb4);
-- 显式转换后，索引恢复命中
```

检测手段其实很笨但有效：把 JOIN 条件和两列字符集列出来肉眼比对，凡是 `CHARACTER_SET_NAME` 不同的标红。我每周巡检一次，标红数量从最初的 14 处一路降到 0，慢查询数量也肉眼可见地掉了下来。

### 5.2 联表查询的字符集对齐

显式 `CONVERT` 能救一时，但写在每一条 SQL 里既丑又容易漏。真正的解法是把表结构统一成 utf8mb4，一劳永逸。

上个月我把订单域 6 张老表从 latin1 转成 utf8mb4，慢查询数量当天降了 31%，好几个常年挂着的隐式转换告警直接消失。改法就是一条标准的 `ALTER TABLE`，把目标列显式指定成 `CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci`，一次到位。

转换前记得先评估列的长度限制：VARCHAR(255) 的 latin1 列转 utf8mb4 后可能超出行大小限制（767 字节前缀索引上限），这类列要么缩小长度，要么改前缀索引，转换脚本里要提前写好例外清单。

### 5.3 排序规则不一致也会翻车

字符集相同、排序规则不同，JOIN 时 MySQL 照样做转换，只是没有 latin1 那么显眼。`utf8mb4_general_ci` 和 `utf8mb4_unicode_ci` 联表，照样掉索引。

排查别一张张表翻，直接扫 `information_schema`，一次列出全库所有目标字符集之外的列，按库分组看分布，十分钟看清全局。排序规则不一致的列 `SHOW CREATE TABLE` 看起来不明显，九成人第一眼发现不了，脚本扫描最靠谱。

```sql
SELECT TABLE_NAME, COLUMN_NAME, CHARACTER_SET_NAME, COLLATION_NAME
FROM information_schema.COLUMNS
WHERE TABLE_SCHEMA = 'shop'
  AND (CHARACTER_SET_NAME <> 'utf8mb4'
       OR COLLATION_NAME <> 'utf8mb4_0900_ai_ci')
ORDER BY TABLE_NAME;
```

## 六、迁移前后必须做字符集校验

### 6.1 全库扫描与转换步骤

迁移不能一把梭。先把只读从库整体转换，压测通过再切主库。我固定的顺序是：全量备份、从库转换、数据校验、压测、切换、观察，六步一步都不能省。

导出导入时两个 `--default-character-set=utf8mb4` 都要写，漏掉一个，导入端就按会话默认值解读文件，等于白转。

```bash
mysqldump --default-character-set=utf8mb4 --single-transaction \
  --routines --triggers shop > shop_bak.sql
mysql --default-character-set=utf8mb4 shop < shop_bak.sql
```

转换耗时有上限，别等迁移窗口才测。我在开发环境用同样的 120 万行数据预演过三次，第一次裸 ALTER 47 分钟，换成 `pt-online-schema-change` 后 3.2 分钟，相差 15 倍。这笔账不提前算清楚，上线那天必然抓瞎。

### 6.2 回归校验的三板斧

转换完不校验等于白干。我的三板斧：随机抽样查乱码、对账关键表行数、重放近三天慢查询看索引命中率。

抽样不能只查前 100 条，要按主键哈希采样，覆盖到数据中段和尾部。行数对账用 `COUNT(*)` 双层对：一层对库内总数，一层按分区对，光看导出日志里上报的行数容易漏报。

还有一个便宜好用的脚本：连上库直接查 `information_schema.COLUMNS`，统计 `CHARACTER_SET_NAME` 不等于 utf8mb4 的列数，再按主键随机抽几条中文记录打出来肉眼核对。脚本用 Python 写的，连接时传 `charset="utf8mb4"`，跑一次不到十秒，每次迁移后必跑。

```python
import pymysql
conn = pymysql.connect(host="127.0.0.1", user="root", charset="utf8mb4")
cur = conn.cursor()
cur.execute("SELECT COUNT(*) FROM information_schema.COLUMNS "
            "WHERE CHARACTER_SET_NAME <> 'utf8mb4'")
print("非 utf8mb4 列数:", cur.fetchone()[0])
cur.execute("SELECT name FROM shop.product WHERE id = 5201314")
print("中文抽查:", cur.fetchone())
```

### 6.3 转换窗口与回滚预案

大表 ALTER 会锁写。120 万行的表转字符集，直接 ALTER 实测约 45 分钟，业务得停窗口；用 `pt-online-schema-change` 可以降到 3 分钟以内且不锁写，代价是磁盘要预留 1.5 倍空间。

回滚预案提前写好：备份文件保留 7 天，转换脚本里留一个回滚开关，出问题五分钟内把主库切回，别让迁移事故叠加生产事故。

```mermaid
flowchart TD
    A[全量备份] --> B[从库转换 utf8mb4]
    B --> C{乱码抽样校验}
    C -- 不通过 --> Z[回滚备份]
    C -- 通过 --> D[慢查询重放压测]
    D -- 不达标 --> Z
    D -- 达标 --> E[切换主库]
    E --> F[观察一周]
```

换字符集最怕触发器里写死的函数：`CHAR_LENGTH` 返回字符数，`LENGTH` 返回字节数，utf8mb4 下两者结果完全不同。迁移后凡是用 `LENGTH` 做长度校验的逻辑，全部改成 `CHAR_LENGTH`，这个坑我审计时一次抓出过 6 处。

## 七、六个高频坑要引以为戒

### 7.1 六个坑逐个拆解

下面六个坑按出现频率排序，都是我踩过、或者同组同学踩过找我背锅的，可复制性极强：

| 坑位 | 典型现象 | 正确做法 |
| --- | --- | --- |
| 建库沿默认 latin1 | 写中文变问号 | 建库显式指定 utf8mb4 |
| 连接串漏字符集参数 | 页面乱码、接口正常 | 显式写 utf8mb4 参数 |
| LIKE 前置通配 | 慢查询堆积成山 | 改 ngram 全文索引 |
| JOIN 隐式转换 | 有索引却全表扫 | 统一字符集与排序规则 |
| 前缀索引长度拍脑袋 | 区分度不足仍全扫 | 区分度曲线定长度 |
| 排序规则混用 | 同表字段比较失效 | 全库统一 0900_ai_ci |

这张表我打印出来贴在工位侧面，新同学入职第一周就要求背下来。有同事问为什么没有"索引碎片"这一条？因为碎片是 DELETE 造成的，和字符集无关，混进来只会干扰排查思路。

### 7.2 出现告警先看哪里

再遇到字符集告警，按固定顺序排查：先看连接参数，再看建表语句，最后全库扫 `information_schema`。三步顺序别换，换了大概率弯回第一步重查。

按我的经验，八成问题在连接层，两成在表结构，剩下的是排序规则混用。连接层用 `SHOW VARIABLES LIKE 'character\_set\_%'` 看那三个变量；表结构用 `SHOW CREATE TABLE`；全库用 `information_schema.COLUMNS` 一列列比对字符集与排序规则。

别一上来就改代码，先跑这三条诊断定位，改对地方一步到位。我见过最离谱的一次，是同事把整条 SQL 都套上 `CONVERT`，结果根因只是连接串少写了一个参数，白忙了一下午。

顺手推荐两个便宜工具：`pt-query-digest` 能按执行次数和耗时给慢查询排序，字符集相关的全表扫一眼就露头；`pt-online-schema-change` 前面提过，专治大表改结构。这两个工具都是 Percona Toolkit 里的，装一次能用好几年，比手工比对列字符集省力得多。

最后提醒一点：排查时把 `EXPLAIN` 的输出截图归档。同样的慢查询两周后再现，翻出上次的截图一对比，`type` 从 ALL 变 range 还是没变，结论当场就能下，不用重新回忆整个排查过程。

## 八、上线前检查清单与总结

### 8.1 上线前必做五件事

检查项固化进发布流程，比临时抱佛脚靠谱。我每次新库上线都过一遍这张清单，过了才敢点发布：

- [ ] 全库扫描：非 utf8mb4 列数为零
- [ ] 连接池参数全部显式指定 utf8mb4
- [ ] 慢查询重放：JOIN 无隐式转换
- [ ] 中文搜索接口压测：P99 小于 200ms
- [ ] 备份脚本与回滚开关就绪

清单之外还有一个习惯：发布当天盯紧监控大盘两小时。字符集问题往往在流量上来之后才显形，白天低峰跑得溜，晚上大促一压就露馅。我吃过一次亏，从那以后上线必蹲点。

### 8.2 运维期的长效监控

字符集问题不会自己消失，新同学建表、老脚本连库都可能重新引入。长效监控比事后救火重要得多，我建了下面三条：

| 检查项 | 频率 | 告警阈值 |
| --- | --- | --- |
| 非 utf8mb4 列扫描 | 每天 | 出现 1 列即告警 |
| ngram 索引命中率 | 每周 | 低于 95% 告警 |
| 慢查询 LIKE 占比 | 实时 | 连续 10 分钟超 30% 告警 |

最后给新人一个建议：遇到乱码先写三条 SQL 自证，再动代码。`SHOW VARIABLES`、`SHOW CREATE TABLE`、`information_schema` 扫描这三条跑完，问题的答案通常已经写在输出里了。

一句话总结：字符集是地基，索引是楼层。地基歪了，楼层再漂亮也白搭。把本文的诊断 SQL、参数表和校验脚本放进团队手册，下次凌晨的告警就是演练，而不是事故。