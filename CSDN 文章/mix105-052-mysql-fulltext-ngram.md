# MySQL ngram 全文索引实战：中文分词配置、相关性与边界

> 在 2800 万行的商品详情表上，`LIKE '%机械键盘%'` 把主库 CPU 拉到 98%，接口耗时从 30ms 飙升到 1.7 秒。
> 切到 Elasticsearch 要新增整套同步链路与运维人力，团队最终用 MySQL 原生 `ngram` 全文索引先扛住第一波流量。
> 下面梳理分词参数、相关性排序、写入锁竞争与混合查询边界，把踩过的坑和可执行结论一次讲透。

## 一、中文检索踩坑与选型背景

### 1.1 一次慢查询引发的改造

上周晚高峰，搜索接口突然引发慢查询风暴。一条 `LIKE '%无线%'` 统计扫描了 180 万行，平均耗时 1.7 秒，把两台只读实例的 CPU 全部打满。

我们曾尝试在 `title` 上建普通前缀索引，但业务里 70% 的搜索词位于标题中后段。例如用“静音机械键盘”查“罗技 G 系列静音机械键盘”，前缀索引完全失效，仍要回表扫描。

最终我们把方案转回 MySQL 5.7.6 之后原生内置的 `ngram` 全文解析器。只要表结构、分词长度与查询模式配合得当，单次检索可稳定压到 15ms～45ms。

### 1.2 常见中文检索方案对比

评审时团队对比了 `LIKE`、MySQL `ngram` 与 Elasticsearch 三套路线。工程上没有绝对银弹，只有数据体量、一致性要求与运维预算之间的取舍。

我们当时的主力搜索表约 2800 万行，日均查询 220 万次，其中八成是两字到六字的关键词加租户和状态过滤，这恰好落在 MySQL `ngram` 最擅长的区间。

| 方案 | 中文分词能力 | 典型查询延迟 | 数据一致性 | 运维与同步成本 | 适用数据规模 |
| --- | --- | --- | --- | --- | --- |
| `LIKE '%关键词%'` | 无分词，纯字符匹配 | 百万行以上常超 1s | 强一致 | 极低 | 小于 20 万行 |
| MySQL ngram 索引 | 固定滑窗 n-gram | 百万至数千万行 10～80ms | 与主表事务强一致 | 低，无外部组件 | 百万至 5000 万行 |
| Elasticsearch | 词典、同义词与拼音 | 10～30ms | 最终一致，需补偿同步 | 高，需维护管道集群 | 亿级或复杂检索 |
| Redis 倒排或外部缓存 | 依赖业务自建分词 | 亚毫秒至数毫秒 | 易漂移，需定时校准 | 中高，内存成本敏感 | 热词榜单与极热前缀 |

评审结论并非盲目追捧原生索引，而是按流量分层落地。主站核心商品搜索先用 `ngram` 承接高并发短词检索，把接口延迟从秒级压回毫秒级；真正复杂的语义扩展、拼音纠错与跨类目推荐，则作为下一阶段专项目标拆分推进，不在本次故障止血范围内强行塞进来。

## 二、中文分词器安装与参数调优

### 2.1 分词长度参数权衡

`ngram_token_size` 是最核心的静态参数，默认值为 `2`，只能在实例启动前写入配置文件，运行期无法通过 `SET GLOBAL` 动态修改，修改后还必须重建全部全文索引。

当取值为 `2` 时，四字词“数据库优化”会被切成“数据、据库、库优、优化”三个连续二元组，索引体积适中、召回率高；改成 `3` 后，两字词如“耳机”将完全无法命中。

生产经验里，面向中文商品与内容标题几乎都选 `2`。即便团队难以忍受双字噪声，也不要直接切到 `4`，更合理的办法是保留 `2` 并在业务层做停用词过滤与二次重排。

另需明确，使用 `ngram` 解析器时 `innodb_ft_min_token_size` 和 `innodb_ft_max_token_size` 不再起作用，索引切分粒度完全由 `ngram_token_size` 决定。

需要补充的是，分词粒度不仅影响召回，也直接决定索引体积与写入吞吐。二元组虽然会把长文本切成更多词元，但在中文商品标题这种平均长度二三十字的场景里，膨胀倍数完全可控，反倒是改成三元组后两字品牌词整体失效，代价远大于收益。

### 2.2 停用词表与空白清洗

默认停用词表偏向英文常见虚词，对中文二元组几乎没有过滤效果。像“我们”“怎么”“这个”这类高频组合若不处理，会抬高无效词频并稀释真正关键词的相关性得分。

我通常在业务库建一张独立 InnoDB 停用词表，把高频无意义二元组写入其中，再通过 `innodb_ft_user_stopword_table` 指定给当前租户库，避免影响同实例其他业务。

修改停用词表后不会自动刷新已有词位，必须重建全文索引才能生效。写入正文前，应用层还应统一全角半角符号并压缩连续空白，防止跨空格拼接出虚假词组。

```ini
# /etc/mysql/conf.d/ngram.cnf
[mysqld]
ngram_token_size = 2
innodb_ft_cache_size = 134217728
innodb_ft_total_cache_size = 1073741824
innodb_ft_result_cache_limit = 500000000
innodb_ft_num_word_optimize = 5000
innodb_ft_enable_stopword = ON
innodb_parallel_read_threads = 4
```

```sql
CREATE TABLE search_stopwords (
  value VARCHAR(30) CHARACTER SET utf8mb4 NOT NULL PRIMARY KEY
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

INSERT IGNORE INTO search_stopwords (value) VALUES ('我们'), ('怎么'), ('这个'), ('可以');

SET GLOBAL innodb_ft_user_stopword_table = 'shop/search_stopwords';
-- 变更完成后需对相关表执行 OPTIMIZE TABLE 或重建 FULLTEXT 索引
```

## 三、建表语法与全文索引生命周期

### 3.1 建表添加与重建索引

`FULLTEXT` 索引只能创建在 `CHAR`、`VARCHAR` 或 `TEXT` 列上，且必须显式声明 `WITH PARSER ngram`。漏写解析器时 MySQL 会退回默认按空白分词，中文整段被当成超大 token，结果完全不可用。

在千万级存量表上直接执行 `ALTER TABLE ... ADD FULLTEXT`，InnoDB 会选择原地重建与 `SHARED` 锁，期间阻塞写入。线上建议低峰期使用 `pt-online-schema-change` 或灰度新表双写切换。

全量重建前记得核对字符集。业务表统一使用 `utf8mb4` 与 `utf8mb4_0900_ai_ci`，否则容易出现隐式字符集转换导致全文索引失效，执行计划退回全表扫描。

上线切换前，我们还在预发环境用一份三千万行的脱敏快照做了一次完整演练。重点核对两件事：一是 `ALTER TABLE` 期间主从延迟会拉高多少秒，二是主键回表顺序对缓冲池命中率的影响。演练确认锁阻塞峰值在可接受范围后，才选在周日凌晨执行正式切换。

```sql
CREATE TABLE product_detail (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
  tenant_id BIGINT UNSIGNED NOT NULL,
  title VARCHAR(255) NOT NULL,
  brand VARCHAR(80) NOT NULL,
  summary TEXT NOT NULL,
  status TINYINT NOT NULL DEFAULT 1,
  updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  FULLTEXT KEY idx_ft_title_summary (title, summary) WITH PARSER ngram,
  KEY idx_tenant_status_time (tenant_id, status, updated_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

### 3.2 字段类型与索引限制

InnoDB 会为带全文索引的表隐式维护 `FTS_DOC_ID` 列及唯一索引。因此主键应尽量使用短整型，避免无谓放大聚簇索引体积，同时也减少回表开销。

一个联合全文索引包含哪些列，查询时的 `MATCH(...)` 参数就必须按完全一致的顺序列出全部列。如果索引建在 `(title, summary)` 上，只写 `MATCH(title)` 会直接报错或找不到可用索引。

如果后续调整了 `ngram_token_size` 或启用了新的停用词表，老索引不会自动重算。必须依次执行 `OPTIMIZE TABLE` 或删除并重新创建索引，否则新旧文档分词粒度混杂，召回结果会随机波动。

还有一点容易被忽略：在线加索引期间，全文缓存会随着存量数据回填不断占用内存，如果实例同时跑着其他大表更新，很容易把缓冲池挤干净。我们后来固定把重建操作安排在凌晨低峰，并在开始前把并发导入任务临时降速，避免磁盘持续满负荷拖垮主库。

## 四、布尔模式与自然语言查询实战

### 4.1 自然语言模式与阈值

`IN NATURAL LANGUAGE MODE` 适合不带运算符的普通搜索框，MySQL 会按词项命中并返回浮点相关性得分。注意单字如“屏”在二元组配置下无法切出完整词元，自然语言模式会直接返回空集。

早期 MyISAM 存在出现超过 50% 行即忽略的硬阈值，InnoDB 已经取消这一限制。但它仍会给全表泛滥的高频组合极低权重，因此在生产接口里我始终显式使用布尔模式。

自然语言模式误命中较多，因为只要含任意一个二元组就会返回结果。例如搜“无线鼠标”时，只出现“无线”的耳机也会被召回，需要靠相关度阈值截断或改用布尔短语。

为了让接口返回更符合用户直觉，我们在服务层额外加了一层词项覆盖率判断：先计算命中词元占查询总词元的比例，再过滤掉只沾边一两个字的结果。这样既保留了自然语言模式的宽松召回，又不会把八竿子打不着的商品推到首屏。

### 4.2 布尔模式操作符边界

布尔模式支持 `+`（必须存在）、`-`（必须排除）、`"..."`（连续短语）、`()`（分组）及 `*`（前缀通配）。所有核心词项都应显式补齐 `+`，防止零散噪声挤占结果。

短语搜索 `"静音机械键盘"` 会校验二元组在文档中的相邻位置，精确度远高于普通词项匹配，但大结果集下位置校验代价更高，应配合 `LIMIT` 使用。

操作符不能直接把用户原始输入拼进 SQL。用户输入里的 `+`、`-`、`*` 或双引号会被解析为布尔语义，必须由服务端白名单过滤后再组装查询串。

此外，布尔短语对分词后的位置依赖极强，一旦正文夹杂大量标点或空格，相邻校验就可能拆断。我们在入库清洗阶段会把连续符号折叠成单个空格，再统一交给解析器，这比在查询端反复补规则要稳定得多，也减少了线上结果忽多忽少的投诉。

```sql
-- 1. 查看当前实例分词粒度与缓存配置
SHOW VARIABLES LIKE 'ngram_token_size';

-- 2. 自然语言模式：获取排序分并限制候选
SELECT id, title, MATCH(title, summary) AGAINST('数据库优化' IN NATURAL LANGUAGE MODE) AS score
FROM product_detail
WHERE MATCH(title, summary) AGAINST('数据库优化' IN NATURAL LANGUAGE MODE)
ORDER BY score DESC
LIMIT 20;

-- 3. 布尔模式：短语锁定 + 排除词过滤
SELECT id, title, price
FROM product_detail
WHERE tenant_id = 1001
  AND status = 1
  AND MATCH(title, summary) AGAINST('+"机械键盘" +静音 -二手' IN BOOLEAN MODE)
ORDER BY MATCH(title, summary) AGAINST('+"机械键盘" +静音 -二手' IN BOOLEAN MODE) DESC
LIMIT 20;
```

| 查询写法 | 模式 | 单字“屏”行为 | 词序要求 | 典型适用场景 |
| --- | --- | --- | --- | --- |
| `AGAINST('机械键盘')` | NATURAL | 返回空集 | 不要求 | 简单搜索框、无过滤条件 |
| `AGAINST('+机械 +键盘')` | BOOLEAN | 按二元组包含 | 不要求 | 多词同时满足筛选 |
| `AGAINST('+"机械键盘"')` | BOOLEAN | 返回空集 | 严格要求相邻 | 精准品名与型号定位 |
| `AGAINST('+键盘 -二手')` | BOOLEAN | 二元组匹配 | 不要求 | 排除二手或禁用类目 |

把分词、倒排索引与查询过滤串起来看，整体执行链路并不复杂。下图展示了从用户输入到最终排序结果的完整流转节点。

```mermaid
flowchart TD
  Q[用户搜索词 机械键盘] --> S[服务层符号过滤与停机词剔除]
  S --> B{查询模式}
  B -->|自然语言| N[ngram 二元组切分: 机械 械键 键盘]
  B -->|布尔模式| X[解析 + - 星号 引号 运算符]
  N --> I[InnoDB 倒排索引 FTS_INDEX_TABLE]
  X --> I
  I --> R[BM25 相关性打分与词位校验]
  R --> F[租户 状态 价格过滤与业务重排]
  F --> O[返回前十页候选结果]
```

进入 MySQL 8.0 后，可以借助 `EXPLAIN FORMAT=JSON` 检查是否真正命中 `idx_ft_title_summary`。若优化器改走时间辅助索引，说明统计信息或查询条件分布出现了偏移。

```json
{
  "query_block": {
    "select_id": 1,
    "table": {
      "table_name": "product_detail",
      "access_type": "fulltext",
      "possible_keys": ["idx_ft_title_summary"],
      "key": "idx_ft_title_summary",
      "key_len": "1032",
      "rows_examined_per_scan": 184,
      "filtered": 100.0,
      "message": "Using where; Ft_hints: no_ranking"
    }
  }
}
```

## 五、相关性打分与排序权重调优

### 5.1 相关性打分公式拆解

InnoDB 全文检索的相关性源自改进的 BM25 思路，核心由词频、逆文档频率以及文档长度归一化三部分决定。同一个关键词出现次数越多、在全库越罕见，得分就越高。

由于 `ngram` 会把四字词切成三个二元组，词项之间存在高度重叠。如果标题很短且字面集中，得分会被明显拉高，而长摘要里偶尔命中的精准商品反而排在后面。

此外，`MATCH` 返回的得分是相对值，不是百分制相似度。不同查询词之间的绝对分值没有可比性，不能用固定阈值如 `score > 5` 当作全局过滤条件。

实际排障时，我常把 `EXPLAIN` 与得分明细同时打印，尤其关注长文本表里 `avgdl` 变化带来的偏移。一旦某次批量导入拉高了全表平均文档长度，原本靠前的短标题商品可能整体下沉，提前用离线样本集做回归就能发现这类漂移。

### 5.2 权重调优与截断策略

有些团队想给标题更高权重，于是试图在单列上单独写 `MATCH(title)`。但在 InnoDB 里联合全文索引要求查询列清单完全一致，想要分列加权只能拆建两个 `FULLTEXT` 索引。

拆成标题索引与摘要索引后，写入端索引维护成本几乎翻倍，高并发更新场景反而更容易撞上全文缓存锁。因此在 3000 万行以内的业务里，我更倾向于保持单联合索引。

折中方案是把全文召回与精细排序分层处理：数据库按相关度拉回 200 条候选，服务层结合销量、租户权重和标题精确包含加分做二次重排，既稳又省数据库算力。

| 调优手段 | 改动位置 | 性能影响 | 维护成本 | 推荐优先级 |
| --- | --- | --- | --- | --- |
| 自定义停用词表 | MySQL 配置与索引重建 | 降低索引体积、提纯得分 | 中，变更需重建索引 | 高 |
| 拆建双全文索引 | 表结构与 DDL | 写入开销翻倍、锁竞争升高 | 高 | 低 |
| 候选集截断二次排序 | 应用层代码 | 减少数据库浮点排序压力 | 低 | 高 |
| 开启扩展查询模式 | SQL 子句 | 结果集膨胀、延迟不可控 | 低但风险高 | 不建议生产使用 |

二次重排的候选数量也要结合实例配置来定。最初我们直接拉回 1000 条候选，结果数据库侧浮点排序和临时表拷贝占了近四成耗时；收缩到 200 至 300 条后，相关度排名前二十的命中基本没有损失，接口 P99 反而下降了约 35 毫秒。

## 六、缓存锁竞争与高并发写入避坑

### 6.1 缓存锁与批量写入卡顿

全文索引不是零成本的查询设施。写入端涉及 `FTS_DOC_ID` 分配、全文缓存页刷新以及辅助表锁，事务提交时若缓存满溢还会触发同步刷盘。

我们曾在批量导入 12 万条商品时沿用默认 8MB 缓存，结果每次提交都触发 `FTS_AUX` 锁等待，线上扣减库存延迟瞬间冲到 400ms，监控里却只看得到磁盘 IO 偏高。

把 `innodb_ft_cache_size` 提到 128MB、`innodb_ft_total_cache_size` 提到 1GB 后，批处理写锁等待下降约 78%。同时把单批事务控制在 2000 行以内，避免长事务持锁过久。

高频删除和更新会在 `INNODB_FT_DELETED` 中不断堆积失效文档编号。查询虽然会过滤已删文档，但仍要遍历旧词位，碎片积到一定规模后搜索延迟就会缓慢抬升。

### 6.2 延迟变更与灰度双写

搜索页对字段实时性的要求其实并不一致。价格和库存必须读主表强一致，标题、卖点和关键词才是全文索引真正关心的内容，没必要每次库存扣减都去刷新整段文本。

对于 3000 万行以上且写入频繁的商品表，我建议拆出独立的搜索宽表，只保留 `product_id`、`title`、`brand`、`keywords` 等少量列，由业务更新事件异步追平或在关键字段变化时同步维护。

读路径先从检索宽表拿主键集合，再回主表取实时库存和价格。这样全文索引表体积大幅缩小、缓存命中率高，遇到价格波动也能保持强一致。

异步追平并不是无条件接受延迟。订单类强检索场景里，新上架商品如果五秒内搜不到会直接引发商家咨询，因此我们在关键字段变更时走事务内同步更新宽表，只把描述、卖点补充等低频字段放到消息队列里异步补齐，两边职责划分清楚后故障面小了很多。

## 七、混合检索架构与常规索引边界

### 7.1 前缀过滤与短词兜底

MySQL 优化器对 `WHERE tenant_id = ? AND MATCH(...) AGAINST(...)` 的索引选择并不总是理智。若某个租户数据占比极低，优化器可能先走普通索引再逐行过滤全文条件。

上线前必须对典型租户执行 `ANALYZE TABLE` 并对比真实 `EXPLAIN`。一旦发现偏离 `fulltext`，应把查询拆成两步：先从全文索引召回主键，再按主键批量回表过滤状态与租户。

单字查询是最典型的边界漏洞。二元组配置下自然语言模式搜“屏”一定为空，布尔模式也极不稳定，服务层必须显式识别长度小于 `ngram_token_size` 的词项并走兜底逻辑。

```python
import re

BOOLEAN_SYNTAX = re.compile(r"[+\-<>()\"~*@:]+")

def build_boolean_query(raw: str, min_len: int = 2) -> str:
    text = re.sub(r"\s+", " ", raw.strip())
    terms = []
    for part in text.split(" "):
        safe = BOOLEAN_SYNTAX.sub("", part).strip()
        if len(safe) >= min_len:
            terms.append(f"+{safe}")
    return " ".join(terms)

# 若返回空串，说明全是短词或纯符号，需由上层降级到类目前缀或 LIKE 兜底
```

### 7.2 检索与业务过滤分流

`FULLTEXT` 索引的核心定位是候选召回，不适合承担复杂条件计算。价格排序、近 30 天销量排序、多标签交集筛选，都不应全压在单条 `MATCH` 语句里完成。

当业务开始要求同义词扩展、拼音容错、摘要高亮或跨亿级数据实时排序时，固定滑窗分词就会显得笨拙。此时应把复杂站内大搜收敛到 Elasticsearch，用 `product_id` 回查 MySQL 获取实时事实数据。

即便上了 ES，MySQL 侧的 `ngram` 也不必立刻废弃。后台管理搜索、租户级低量检索以及补数校验仍可继续复用原生全文索引，降低整条链路对单一组件的依赖。

迁移过程中还有一个折中细节：灰度初期不要一次性把全部流量切向新引擎，而是按类目和租户分批放量，同时保留双路比对日志。只要两边的召回主键重合率低于约定基线，告警就会自动暂停放量，让团队有足够时间回头修正分词词典或字段映射。

```sql
-- 两阶段混合检索：全文索引召回候选 -> 主表实时过滤与重排
SELECT p.id, p.title, p.price, p.sales_30d,
       MATCH(p.title, p.summary) AGAINST('+"机械键盘" +静音' IN BOOLEAN MODE) AS rel
FROM (
  SELECT id
  FROM product_detail
  WHERE tenant_id = 1001
    AND status = 1
    AND MATCH(title, summary) AGAINST('+"机械键盘" +静音' IN BOOLEAN MODE)
  LIMIT 300
) AS hit
JOIN product_detail AS p ON p.id = hit.id
WHERE p.price BETWEEN 100 AND 800
ORDER BY rel DESC, p.sales_30d DESC
LIMIT 20;
```

## 八、六个高频坑与上线前检查清单

### 8.1 六个高频坑汇总

从第一版灰度到全量运行，下面六个问题在线上出现频率最高。它们通常不会在功能测试暴露，而是在数据量上涨或并发导入后突然放大。

| 高频坑 | 触发原因 | 线上故障表现 | 修复与预防方案 |
| --- | --- | --- | --- |
| 漏写 `WITH PARSER ngram` | 按普通全文索引建表 | 中文整串切分，几乎搜不到 | DDL 模板强制校验解析器 |
| 运行期调整分词长度 | 误以为可在线动态修改 | 参数未生效或新旧索引混杂 | 启动前定稿，变更走重建索引 |
| 单字直接查自然语言 | 未处理短于 ngram 的输入 | 页面无报错却零结果 | 服务层拦截短词并降级兜底 |
| 大量更新不做整理 | `INNODB_FT_DELETED` 堆积 | 搜索延迟逐步抬升 | 低峰期执行全文整理回收碎片 |
| 全文缓存过小 | 沿用默认 8MB 缓存 | 批量写入触发锁等待飙升 | 调大缓存并把事务分批提交 |
| 误用扩展查询 | 盲目加 `WITH QUERY EXPANSION` | 结果集膨胀、接口超时 | 禁用扩展模式，改用受控加权 |

这六个问题里，最隐蔽的往往是碎片膨胀和缓存过小，因为它们在低负载测试时几乎无感，直到大促前批量上架才集中爆发。我们后来把 `INNODB_FT_DELETED` 的占比和写锁等待时长纳入日常巡检面板，超过警戒线就提前在夜间触发整理，不再等到用户投诉才开始排查。

### 8.2 上线前检查清单

每次改表结构、升级小版本或调整分词配置前，我都会对照下面清单逐项确认，避免一个隐藏参数引发全站搜索回归。

- 确认 `ngram_token_size` 已持久化到配置文件，且全库所有 `FULLTEXT` 索引都声明 `WITH PARSER ngram`。
- 核对停用词表为独立 InnoDB 表，变更后已重建索引并抽样校验召回率与误命中率。
- 检查核心搜索 SQL 的 `EXPLAIN`，确保访问类型为 `fulltext` 且没有全表扫描或隐式转换。
- 针对单字词、纯符号、超长输入和布尔运算符注入做边界测试，确认查询不报错也不失控。
- 压测模拟高并发写入与批量导入，观察写锁等待、`INNODB_FT_DELETED` 增量及 P99 延迟。
- 配置低峰期维护任务，定期执行全文整理并监控采集器内存与索引碎片水位。

```bash
# 1. 查看全文索引配置、缓存状态与已删除文档数
mysql -e "SET GLOBAL innodb_ft_aux_table = 'shop/product_detail';
SELECT COUNT(*) AS deleted_docs FROM information_schema.INNODB_FT_DELETED;
SELECT * FROM information_schema.INNODB_FT_CONFIG;"

# 2. 仅整理全文索引碎片，避免整表重建带来额外 IO 抖动
mysql -e "SET GLOBAL innodb_optimize_fulltext_only = 1;
OPTIMIZE TABLE shop.product_detail;
SET GLOBAL innodb_optimize_fulltext_only = 0;"
```
