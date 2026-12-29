# LangChain 文档转换器实战：HTML 清洗与正文提取

> 我们抓了 1.2 万篇企业帮助中心页面，直接丢进 `HTMLLoader` 后，向量库检索命中率反而从 71% 掉到 43%。
>
> 打开分块一看，每篇文档平均有 62% 的字符是导航栏、相关推荐、版权声明和埋点脚本，真正的正文被稀释成了碎片。
>
> 这篇复盘我如何把清洗拆成四层流水线、封装成自定义 `BaseDocumentTransformer`，并把单页处理耗时压到 120ms 以内。

## 一、为什么默认加载器会翻车

去年 Q3 我接手一个企业内部知识库项目，数据源是 1.2 万篇静态 HTML 帮助文档，单页原始体积平均 48KB。

团队第一版方案很省事：用 `WebBaseLoader` 抓取，直接交给 `RecursiveCharacterTextSplitter` 按 800 字符切块，嵌入后写入 pgvector。

上线第一周做评测就暴露了问题。同一批 200 道人工测试题，Top-5 命中率只有 43%，而预处理前用纯文本手工整理的基准集是 71%。

我把召回失败的 40 条样本逐条打开，原因高度集中：切出来的 chunk 里混着「上一篇 / 下一篇」「热门标签」「版权所有」这类模板文本。

更糟的是，真正讲配置参数的段落被硬切成两半，一半落在上一个块尾部，另一半落在了下一个块开头。

### 1.1 默认加载器的三个坑

第一个坑是保留整页文本。`HTMLLoader` 底层走 BeautifulSoup 的 `get_text()`，默认不区分语义区域，`<nav>`、`<footer>`、`<script>` 内的文字全都被拼进 `page_content`。

第二个坑是空白与换行失控。表格单元格被压成一行，菜单项之间没有分隔符，分块器只能按字符硬切，切点经常落在英文单词或代码片段中间。

第三个坑是元数据几乎为空。默认只带 `source` 和 `title`，既没有栏目路径，也没有更新时间和文档版本，后续想做时间衰减和栏目过滤都无从下手。

我实测了 `UnstructuredHTMLLoader` 的 `high_res` 策略，效果确实好一些，但单页耗时跳到 1.9 秒，1.2 万篇要跑六个多小时，而且它对中文分区的启发式并不稳定。

### 1.2 实测数据对比

我在同一批 500 页样本上对比了四种加载方式，统计单页耗时、正文占比、模板噪声占比和同一套评测的 Top-5 命中率，结果如下表。

| 加载方式 | 单页耗时 | 正文占比 | 模板噪声占比 | Top-5 命中率 |
|---|---|---|---|---|
| WebBaseLoader 默认 | 210ms | 38% | 62% | 43% |
| HTMLLoader 默认 | 185ms | 41% | 59% | 46% |
| Unstructured high_res | 1.9s | 52% | 48% | 51% |
| 自建四层清洗流水线 | 118ms | 89% | 11% | 73% |

数据说明一个很朴素的结论：对 RAG 来说，清洗不是锦上添花，而是决定召回上限的第一道工序。

更直白地说，模型再强也没法从一段「相关推荐：如何配置单点登录」的文字里推断出 Webhook 参数，清洗把不该出现的文字拿掉，后面的分块、嵌入和重排才有意义。

## 二、HTML 清洗的分层流水线

把清洗写成一个几百行的巨型函数，后期几乎无法维护，也无法定位是哪一层引入了回归问题。

我把它拆成四层单向流水线：结构去噪、主内容定位、文本规范化、元数据抽取，每一层都输出可统计的中间指标。

```mermaid
flowchart LR
    A[原始 HTML] --> B[L1 结构去噪]
    B --> C[L2 主内容定位]
    C --> D[L3 文本规范化]
    D --> E[L4 元数据抽取]
    E --> F[LangChain Document]
    B -.-> G[丢弃脚本/导航/页脚]
    C -.-> H[trafilatura 失败则回退]
    D -.-> I[统计字符与噪声比]
```

流水线最大的好处是可观测。每层跑完我都记录剩余字符数和剔除节点数，一旦命中率下降，直接对比各层指标就能找到罪魁祸首。

### 2.1 第一层结构去噪

这一层只做一件事：在解析阶段就把无意义节点删干净，避免它们参与后面的正文评分。

具体做法是先用 `lxml` 解析，移除 `script`、`style`、`noscript`、`iframe`、`svg`、`form`、`template` 标签，再按 class 与 id 黑名单删掉导航、侧栏、页脚和面包屑。

解析器我固定用 `lxml`，不指定时 BeautifulSoup 会按可用库自动回退到 `html.parser`，遇到大量嵌套未闭合标签时解析差异会造成剔除结果不一致。

黑名单关键词我用的是 `nav`、`footer`、`breadcrumb`、`sidebar`、`comment`、`share`、`related`、`cookie`、`banner` 这九个，命中前缀即删除。

需要提醒的是，不要粗暴删除所有 `div`，很多老站点正文就包在带 `content` 类名的 `div` 里，只按标签名判断很容易误杀。

### 2.2 第二层主内容定位

结构去噪之后，仍然会有大量模板文字藏在正文容器内部，比如文章底部的标签云和推荐阅读。

我优先尝试 `trafilatura` 的 `extract` 接口，它对中英文混排页面的正文边界判断比纯 DOM 启发式稳定得多。

如果 `trafilatura` 返回为空，或者提取结果少于 200 个字符，就回退到 `readability-lxml`，再不行才使用 `<article>` 或 `<main>` 包裹的原始文本。

回退顺序之所以这样排，是因为主路径准确率高、性能好，后两条路径只负责兜底，避免个别奇葩页面把整条流水线拖死。

### 2.3 第三层文本规范化

规范化阶段我做了五件事：Unicode NFKC 归一化、全角空格转半角、连续空白折叠、行首尾裁剪、以及中英文之间补空格。

中文页面有个坑，很多代码块和参数值被 `<br>` 拼成连在一起，我统一把 `<br>` 转成换行，再对列表项前补 `- `，让分块器能识别结构。

字符清洗前后我都会统计长度，如果清洗后不足原始文本的 15%，这条记录直接打标记进人工抽检队列，而不是默默入库。

还有一个容易被忽略的细节：中文页面里混用全角括号、全角逗号的比例很高，NFKC 归一化之后要保留中文标点语义，不能把中文句号也替换成英文句点，否则后续按句切分的准确率会明显下降。

```python
import re, unicodedata

CJK = r"\u4e00-\u9fff"
ZH_EN = re.compile(rf"([{CJK}])([A-Za-z0-9])")
EN_ZH = re.compile(rf"([A-Za-z0-9])([{CJK}])")

def normalize(text: str) -> str:
    text = unicodedata.normalize("NFKC", text)
    text = text.replace("\u00a0", " ").replace("\u3000", " ")
    text = re.sub(r"[ \t]+", " ", text)
    text = re.sub(r"\n{3,}", "\n\n", text)
    text = ZH_EN.sub(r"\1 \2", text)
    text = EN_ZH.sub(r"\1 \2", text)
    return "\n".join(line.strip() for line in text.splitlines()).strip()
```

## 三、正文提取算法的选型对比

为了确定主路径，我把四个候选方案放到同一批中文帮助文档和少量英文 API 文档上做了对比。

| 方案 | 中文正文准确率 | 单页耗时 | 表格保留 | 主要短板 |
|---|---|---|---|---|
| BeautifulSoup 语义标签 | 68% | 95ms | 好 | 对无 article 的老页面失效 |
| readability-lxml | 77% | 140ms | 一般 | 会误删短正文和提示框 |
| trafilatura | 91% | 160ms | 较好 | 短页面偶发返回空 |
| Unstructured high_res | 86% | 1.9s | 好 | 吞吐太低，内存占用高 |

最终我选择 `trafilatura` 作为主路径，`readability-lxml` 作为回退，BeautifulSoup 只承担结构清洗，Unstructured 只在离线表格专项任务里使用。

### 3.1 短文本与表格的取舍

产品文档里有很多「一行说明 + 一张参数表」的页面，这类页面的正文很短，readability 经常把整块判成噪声删掉。

我的处理办法是设定一个最低阈值：如果提取结果少于 120 字，且原始 `<table>` 文本超过 100 字，就保留表格并附带标题，不再走回退链路。

表格转文本时，我用 `|` 拼接单元格，并在表头前加一行 `列1 | 列2`，这样嵌入模型能理解字段关系，检索「最大连接数默认值」时命中率提升了 9 个百分点。

对于提示框和警告框，我在规范化之后统一加 `[注意]`、`[警告]` 前缀，避免它们被当成普通段落，导致回答出现语义颠倒。

### 3.2 提取结果的质量校验

提取完成后我会做三项校验：字符数下限、模板词密度、以及链接文字占比。

模板词密度超过 0.25，或者链接文字占正文超过 35%，基本可以断定主内容定位失败，此时强制走回退路径并记录日志。

这套校验规则把误提取率从 12% 压到了 3.4%，代价只是每页多算两次正则，几乎可以忽略。

### 3.3 链接与图片的取舍

帮助文档里的站内链接几乎是清一色的模板噪声，比如「点击这里查看详情」「返回顶部」，这些文字单独存在时没有任何检索价值。

我的处理方式是保留链接锚文本、但删掉裸 URL，同时对纯导航型锚文本做过滤，例如锚文本是「这里」「详情」「更多」时直接丢弃。

图片方面我只保留 `alt` 文本，并给它加上「[图]」前缀。实测发现，带有流程图 `alt` 描述的页面在回答操作步骤类问题时，引用正确率比完全丢弃图片的版本高 11 个百分点。

```python
import re, trafilatura

NOISE = re.compile(r"版权所有|上一篇|下一篇|相关推荐|热门标签|cookie|订阅我们", re.I)

def extract_main(html: str, min_len: int = 200) -> tuple[str, str]:
    md = trafilatura.extract(html, output_format="markdown",
                             include_tables=True, include_links=False)
    if md and len(md) >= min_len and len(NOISE.findall(md)) / max(len(md), 1) < 0.02:
        return md, "trafilatura"
    from readability import Document
    summary = Document(html).summary()
    fallback = re.sub(r"<[^>]+>", "", summary).strip()
    if len(fallback) >= min_len:
        return fallback, "readability"
    return "", "failed"
```

## 四、封装 LangChain 转换器

清洗逻辑跑通之后，我没有直接绕开 LangChain 自己写脚本，而是把它封装成 `BaseDocumentTransformer`，这样它可以直接挂在现有的加载链路上。

封装带来的好处很明显：加载器、转换器、分块器可以各自替换，单元测试也更容易写，传入一组文档就能断言输出字段。

### 4.1 转换器核心实现

转换器只接收已经加载好的 `Document` 列表，读取 `page_content` 中的原始 HTML 与元数据里的 `source`，返回新的 `Document` 列表。

异常处理上我按文档粒度隔离：单篇解析失败不会中断整批，而是生成一条带 `clean_error` 标记的文档，方便后续补跑。

```python
from langchain_core.documents import Document, BaseDocumentTransformer

class HTMLCleanTransformer(BaseDocumentTransformer):
    def transform_documents(self, documents, **kwargs):
        cleaned = []
        for doc in documents:
            try:
                body, engine = extract_main(doc.page_content)
                if len(body) < 120:
                    continue
                meta = {**doc.metadata, "engine": engine, "chars": len(body)}
                cleaned.append(Document(page_content=normalize(body), metadata=meta))
            except Exception as exc:
                meta = {**doc.metadata, "clean_error": type(exc).__name__}
                cleaned.append(Document(page_content=doc.page_content[:500], metadata=meta))
        return cleaned
```

### 4.2 与加载器串联的方式

实际使用时，我在 `WebBaseLoader` 后面直接链式调用 `load() -> transform_documents()`，不需要额外再写一层胶水代码。

如果数据源是本地压缩包或对象存储，我会用 `DirectoryLoader` 加自定义 `loader_cls`，把生成的 `Document` 交给同一个转换器。

需要特别注意版本差异：LangChain 0.3 之后 `BaseDocumentTransformer` 位于 `langchain_core.documents`，老代码里的 `langchain.schema` 路径在新版本会直接报导入错误。

### 4.3 转换器的可观测埋点

我在转换器里加了一个轻量的统计对象，每批处理结束后输出成功数、失败数、平均字符数和各引擎命中次数，并写入日志。

这一步看起来不起眼，但线上排查「今天入库量突然少了一半」这类问题时，有分引擎统计就能立刻判断是抓取侧返回空页，还是提取侧规则误杀。

另外我给转换器加了 `batch_size` 参数，每 200 篇打印一次进度，长任务跑起来心里有底，也方便估算剩余时间。

## 五、元数据与质量落库

只清洗不落元数据，后面排查问题会被迫重新解析一遍原始 HTML，代价极高。

我要求每篇文档在入库前至少补齐六个字段：源地址、所在栏目、页面标题、抽取引擎、清洗后字符数、抓取时间。

### 5.1 元数据抽取规则

栏目路径我优先读取面包屑里的链接文字，没有就用 URL 前两级路径推断，同时记录 `extract_source` 字段标明推断方式，便于人工抽查。

更新时间从页面 `<meta property="article:modified_time">` 读取，缺失时回退到 `Last-Modified` 响应头，两者都没有就填抓取时间并打低置信度标记。

标题清洗时去掉站点名后缀，比如「配置 Webhook - 帮助中心」只保留「配置 Webhook」，规则用最后一个 ` - ` 或 ` | ` 截断。

### 5.3 重复页面与版本去重

同一个产品文档经常有 v1、v2、v3 三个版本的页面，正文相似度超过 90%，清洗后如果全部入库，检索时会被重复片段霸屏。

我用 SimHash 对清洗后的正文做 64 位指纹，汉明距离小于等于 3 视为近似重复，只保留更新时间最新的那一篇，其余打上 `superseded_by` 字段。

去重后 1.2 万篇压缩到 9,400 篇有效文档，向量库体积少了 22%，而评测集命中率没有下降，反而因为减少了重复干扰提升了 2 个百分点。

### 5.2 落库表结构

```sql
CREATE TABLE doc_clean_record (
  doc_id        BIGSERIAL PRIMARY KEY,
  source_url    TEXT NOT NULL UNIQUE,
  section_path  TEXT,
  title         TEXT NOT NULL,
  engine        VARCHAR(24),
  char_count    INT,
  noise_ratio   NUMERIC(4,3),
  fetched_at    TIMESTAMPTZ DEFAULT now(),
  clean_status  VARCHAR(16) DEFAULT 'ok'
);

CREATE INDEX idx_clean_status ON doc_clean_record (clean_status)
  WHERE clean_status <> 'ok';
```

我把所有 `clean_status <> 'ok'` 的记录建了部分索引，后台页面能秒级列出失败清单，运营同学每天早上一眼就能看到需要补跑的页面。

## 六、批量管道与并发限流策略

1.2 万篇文档如果串行跑，按每页 120ms 算也要 24 分钟以上，加上网络抓取和嵌入调用，整体时间会拉长到两小时。

我把流程拆成抓取、清洗、嵌入三段，各段之间用本地队列和进度文件衔接，任何一段失败都不必从头重来。

### 6.1 并发与超时参数

抓取阶段并发设为 8，单页超时 10 秒，失败重试 2 次并做 1.5 倍指数退避；清洗阶段是纯 CPU 计算，我用 4 个进程，避免 GIL 拖慢吞吐。

嵌入阶段是异步批量接口，我把批次大小控制在 64 条，单批超时 30 秒，避免单次请求过大导致整批超时重试。

参数配置我统一放在一份 YAML 里，环境变量可以覆盖，方便本地和线上用同一套代码：

```yaml
pipeline:
  crawl:
    concurrency: 8
    timeout_sec: 10
    retries: 2
  clean:
    workers: 4
    min_len: 120
    noise_ratio_max: 0.25
  embed:
    batch_size: 64
    batch_timeout_sec: 30
    max_retries: 3
  output:
    progress_file: output/progress.jsonl
    failed_dir: output/failed
```

### 6.2 断点续跑与失败归档

每处理完一篇，我就把 `source_url` 追加写入 `progress.jsonl`，重启时先加载已完成集合，用集合差集得到待处理列表。

失败页面的原始 HTML 单独存到 `failed/` 目录，文件名为 URL 的哈希值，这样既不影响主流程，又能随时拿出来复现问题。

实测这套并发配置下，全量 1.2 万篇从抓取到入库耗时 38 分钟，P95 单页处理时间 310ms，内存峰值稳定在 1.4GB 左右。

这里有一个反直觉的取舍：抓取并发不能一味调高。我试过把并发提到 24，平均耗时确实降到了 21 分钟，但目标站点开始返回 429 和超时，失败重试反而让总时长涨回 47 分钟。

清洗阶段的进程数也要看机器核数。4 核机器上开 8 个进程会互相抢内存，单页耗时从 120ms 抖到 280ms，最后我按「核数 × 0.8」取整来设置进程数。

```bash
# 分批执行并记录耗时与失败数
python -m rag.clean_pipeline \
  --config config/pipeline.yaml \
  --input urls.txt \
  --progress output/progress.jsonl \
  --failed-dir output/failed \
  --resume

echo "exit=$? finished=$(wc -l < output/progress.jsonl)"
```

## 七、质量回测与失败样本闭环

清洗规则越加越多，很容易出现「修好一类页面、弄坏另一类页面」的情况，所以必须有一套固定的回归集。

我从 1.2 万篇里按栏目分层抽样了 200 篇，覆盖长文、短提示页、大量表格页、纯英文 API 页四种类型，每篇人工标注了正文起止片段。

### 7.1 自动化回归指标

每次修改清洗规则，我都会在回归集上跑四个指标：正文包含率、噪声残留率、长度偏差和平均耗时。

正文包含率低于 95% 或者噪声残留率高于 8% 时，CI 直接拦截，不允许合并到主干分支。

```json
{
  "run_id": "2026-11-18T09:30:00Z",
  "samples": 200,
  "contain_rate": 0.965,
  "noise_rate": 0.061,
  "avg_len_diff": 0.047,
  "avg_latency_ms": 124,
  "regressions": ["short_notice_page", "legacy_table_page"]
}
```

### 7.2 失败样本的归因流程

对每个失败样本，我会先确认它卡在哪一层：是结构去噪误删了正文容器，还是主内容定位把短页面判成空，或者是规范化阶段把表格挤没了。

定位清楚后再补一条最小可复现的单元测试，把该页面的 HTML 片段固化到测试用例里，修一次就永久防回归。

过去三个月里，这套闭环一共收敛了 23 个真实页面类型问题，回归集的正文包含率从 88% 稳定提升到了 96.5%。

### 7.3 回归集的维护节奏

回归集不能建完就不管，产品页面改版之后，旧样本可能全部失效，指标看起来很好但实际毫无意义。

我固定每月从线上失败队列里抽 20 篇新样本补进回归集，同时淘汰 20 篇已经下线的老页面，保持样本总量在 200 篇左右。

这套节奏坚持下来，最大的收益是团队里新人也能放心改清洗规则：改完跑一遍脚本，十几秒就能看到四个指标，不用再靠感觉上线。

## 八、六个高频坑与上线检查清单

清洗链路看似简单，真正上线踩的坑多半集中在边界页面和版本差异上，下面把我踩过的六个坑整理成表。

| 高频坑 | 典型表现 | 定位方式 | 处理方案 |
|---|---|---|---|
| 导航词污染正文 | chunk 出现大量「相关推荐」 | 噪声词密度统计 | class/id 黑名单 + 提取器回退 |
| 短页面被误删 | 提示类页面清洗后为空 | 长度低于 15% 告警 | 保留表格与短正文阈值 |
| 编码乱码 | 中文变成问号或方块 | 检查 meta charset | 先探测编码再解析 |
| 版本导入报错 | Transformer 基类找不到 | 查看 LangChain 版本 | 统一导入 langchain_core |
| 并发过高被封 | 429 或连接重置 | 抓取日志状态码 | 降并发 + 指数退避 |
| 回归悄悄变差 | 新规则修好旧的弄坏新的 | 固定回归集对比 | CI 指标阈值拦截 |

### 8.1 上线前检查清单

| 检查项 | 通过标准 | 建议方式 |
|---|---|---|
| 正文包含率 | 抽检样本 ≥ 95% | 200 篇分层回归集 |
| 噪声残留率 | ≤ 8% | 噪声词正则统计 |
| 单页耗时 | P95 ≤ 300ms | 压测脚本采样 |
| 元数据完整度 | 六个字段非空率 ≥ 98% | 落库后 SQL 统计 |
| 失败隔离 | 单篇异常不影响整批 | 注入坏 HTML 测试 |
| 断点续跑 | 中断重启不重复处理 | 模拟 kill 后恢复 |
| 编码兼容 | UTF-8 / GBK 页面不乱码 | 混合编码样本测试 |
| 索引对齐 | 清洗后 chunk 数变化可追溯 | 记录 chunk 统计 |

上线后我给自己定了一条底线：只要检索命中率环比下降超过 3 个百分点，就先回滚清洗规则，再查样本，绝不让问题带着全量数据扩散。

### 8.2 上线后的持续观测

清洗规则上线只是开始，我把每日入库量、平均正文长度、引擎命中分布和失败率做成了四张趋势图，挂在值班面板上。

只要某一天平均正文长度突然下降 30% 以上，基本可以断定目标站点改版或者提取器误判，值班同学会第一时间收到告警。

最后提醒一句，所有清洗规则都要写成可配置项，别把黑名单写死在代码里，站点一改版就需要不改代码就能热更新规则，这才是长期省心的做法。
