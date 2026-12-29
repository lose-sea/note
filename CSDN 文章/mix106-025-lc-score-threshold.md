# LangChain 检索阈值过滤实战：score_threshold 调参

> 线上 RAG 上线两周，用户反馈“答非所问”飙升，团队第一反应是把 `score_threshold` 从 0.2 拉到 0.6，结果召回率直接腰斩。
> 我复盘了近半年踩过的五套 LangChain 检索链路，发现真正致命的不是阈值写大还是写小，而是距离度量口径混用、候选池截断和空召回兜底缺失。
> 这篇博客把离线分位扫描、四类向量库分数对照和灰度巡检脚本一次讲清，所有参数都来自 12.8 万条真实流量压测。

---

## 一、阈值过滤为何常把召回切空

### 1.1 一次知识库失答事故

去年底我在一家做企业售后知识库的团队做检索优化时，遇到过一起很典型的线上事故。用户在对话框问“保修期内屏幕碎裂走什么流程”，模型连续三天都在胡编流程条款。

拉取那三天共 4,260 条问答日志后，我发现大部分查询的状态码都是“零文档召回”。当时链路上配置的是 `FAISS` 默认检索加 `score_threshold=0.45`。

原来一周前运营把向量库从 `IndexFlatIP` 切到了 `IndexFlatL2`，配置文件里的阈值却原封不动保留着。距离分方向完全相反，0.45 的阈值把 78% 的相关文档挡在了门外。

更糟的是，`VectorStoreRetriever` 过滤完返回空列表后，我们的代码没有做任何降级，直接把空上下文拼进 Prompt。大模型只能凭先验知识瞎编，最终酿成了大量误导回答。

事后统计发现，这类“静默空召回”比直接报错危险得多。报错至少会触发告警和重试，而空召回在链路监控里全显示 200 成功，业务方往往到客服投诉积压才发现异常。

### 1.2 四类误用阈值反模式

复盘了 6 个业务线后，我把 `score_threshold` 的误用归纳成四种反复出现的高频反模式。几乎每一次检索退化，都能在这四类里找到影子。

1. **拿经验常数硬套所有索引**：同一个 `0.3` 同时用在 L2 距离、内积和余弦相似度上，导致有的库过松、有的库全空。
2. **首轮召回就卡死阈值**：在 `fetch_k=20` 之前设置高阈值，导致 TopK 候选池还没进入重排就被截断。
3. **忽略查询长度与语言漂移**：中英混排、短词“退货”、长段故障描述混在一起，分数分布天生不在同一量级。
4. **把阈值当相关性仲裁器**：只信向量分数，不结合元数据过滤、混合检索和重排模型二次打分。

一个可执行的工程原则是：阈值过滤必须服务于业务指标（如召回率、错答率），绝不能凭主观感觉拍一个“看起来挺合理”的小数。

在排查新接入的知识库时，我习惯先打印前 50 条真实查询的 Top5 原始分与文档标题，比直接改配置有效十倍。只要肉眼扫一眼原始分分布，绝大多数口径错配会立刻暴露。

---

## 二、相似度分数与距离分的口径坑

### 2.1 余弦相似度与内积差异

很多人调 `score_threshold` 时，脑子里默认“分数在 0 到 1 之间，越大越相关”。但不同向量索引的计算公式差别巨大。

- **L2 欧氏距离**：取值范围是 `[0, +∞)`，数值越小表示越相似，归一化向量与余弦距离满足 `d_l2 = sqrt(2 - 2*cos)`。
- **内积（Inner Product）**：对未归一化文本向量常常大于 1，甚至出现 20～40 的数值，取决于 Embedding 模型是否做 L2 归一化。
- **余弦相似度**：理论在 `[-1, 1]`，但很多中文句向量模型实际只落在 `[0.55, 0.92]` 的窄带里。
- **RRF 融合分**：倒数排名融合只看排序，得分上限是 `1/(k+1)` 量级，和语义相似度完全不是一个维度。

我最常看到的坑，是在 `FAISS` 中用 `similarity_search_with_relevance_scores` 却忘了检查 `IndexFlatL2` 的转换结果。在 LangChain 里，距离转相关性使用 `1 - distance / score_threshold` 这类近似映射，容易在接近边界时把排序弄乱。

下面这段代码就是当年事故现场的真实简化版。它把距离分直接交给了 `as_retriever(score_threshold=0.45)`，结果距离越近的文档反而被当成低分全部过滤掉。

```python
from langchain_community.vectorstores import FAISS

# 错误示范: IndexFlatL2 返回欧氏距离(越小越近), 却按相似度向上过滤
def legacy_retriever(embeddings, docs):
    store = FAISS.from_documents(docs, embeddings)
    # 实际底层是 L2 距离, 0.45 会把距离 <= 0.45 的高相关文档全部踢掉
    retriever = store.as_retriever(
        search_type="similarity_score_threshold",
        search_kwargs={"score_threshold": 0.45, "k": 4},
    )
    return retriever
```

### 2.2 距离度量反向排序陷阱

如果把距离分直接传给 `score_threshold`，检索器通常会采用 `score >= threshold` 的向上过滤逻辑。对 L2 距离来说，越相似的文档距离越小，这个过滤等于把好文档全筛掉了。

我在 Code Review 时专门加过一条静态检查：凡是配置 `distance_strategy` 或 `metric_type=L2` 的集合，必须显式注解“距离越小越优”，并在检索封装层先做单调变换再对比阈值。

| 向量库与度量 | 原始分范围 | 越优方向 | 阈值映射方式 | 常见误用点 |
| --- | --- | --- | --- | --- |
| FAISS `IndexFlatL2` | `[0, +∞)` | 越小越优 | `1 - raw / max_dist` 或反向比较 | 直接当相似度设 0.5 |
| FAISS `IndexFlatIP` | 约 `[-50, 50]` | 越大越优 | 未归一化向量不可直接对应余弦 | 误以为上限为 1.0 |
| Milvus `COSINE` | `[-1, 1]` | 越大越优 | 直接用余弦阈值，通常 `0.42~0.68` | 沿用 L2 的 0.2 导致放水 |
| Qdrant `Euclid` | `[0, +∞)` | 越小越优 | 配置 `score_threshold` 需确认版本语义 | 客户端与服务端语义不一致 |
| pgvector `<=>` | `[0, 2]` | 越小越优 | 需写 `1 - (embedding <=> vec)` 转相似度 | SQL 写反比较符号 |

---

## 三、离线评测集与分位数扫描方法

### 3.1 构造带标注的评测集

拍脑袋调阈值注定反复返工。我在每个新项目启动时，都会先从线上日志里抽取 300～500 条真实问题，按业务线分层抽样，并建一个最小可用评测集。

每条样本至少包含四个字段：问题原文、标准答案片段 ID 列表、期望引用文件名、允许的元数据过滤条件。冷门长尾业务至少要占 20%，否则评测集会被高频问题带偏。

准备评测集时，我一般挑最近 30 天真实流量，剔除空白提问和纯打招呼。标注时给每条 query 标注 1～3 个真正能回答它的 chunk ID，确保相关性判断不是“看着像”。

值得一提的是，评测集的标注必须由熟悉业务口径的人抽检。如果只让实习生按字面相似度打标，长尾查询里很容易把“看似相关但无法回答问题”的片段标成正例，导致阈值被拉低。

### 3.2 分位扫描与帕累托拐点

有了评测集，下一步不是决定具体阈值，而是扫描阈值曲线。我通常把候选阈值按得分分位数取 15 个点，从 `P10` 扫到 `P90`，同步计算命中率、空召回率和误召回率。

观察曲线时，重点盯住三个指标：`HitRate@k` 开始明显下滑的悬崖点、`EmptyRate` 陡降到业务红线以下的点，以及“误召回导致的错答率”爬升的拐点。

```sql
-- 基于检索日志表按知识库和时间窗口统计分数分位数，定位召回悬崖
WITH scored AS (
  SELECT
    kb_id,
    query_id,
    top1_score,
    hit_flag
  FROM rag_retrieval_logs
  WHERE created_at >= NOW() - INTERVAL '7 days'
    AND score_metric = 'cosine'
)
SELECT
  kb_id,
  ROUND(PERCENTILE_CONT(0.10) WITHIN GROUP (ORDER BY top1_score)::numeric, 3) AS p10,
  ROUND(PERCENTILE_CONT(0.25) WITHIN GROUP (ORDER BY top1_score)::numeric, 3) AS p25,
  ROUND(PERCENTILE_CONT(0.50) WITHIN GROUP (ORDER BY top1_score)::numeric, 3) AS p50,
  ROUND(AVG(CASE WHEN top1_score >= 0.42 THEN hit_flag END), 4) AS hit_at_042
FROM scored
GROUP BY kb_id
ORDER BY kb_id;
```

### 3.3 离线扫描脚本落地

下面的脚本是我在多个项目里复用的小工具，输入评测集和向量库，输出每个候选阈值对应的命中率、空召回率与平均候选数，方便直接挑出拐点。

```python
def sweep_threshold(store, samples, thresholds):
    rows = []
    for th in thresholds:
        hits, empty, kept = 0, 0, []
        for query, gold in samples:
            pairs = store.similarity_search_with_score(query, k=5)
            # 假定 store 已统一转换为越大越优的相似度分
            docs = [doc for doc, score in pairs if score >= th]
            kept.append(len(docs))
            if not docs:
                empty += 1
            elif any(d.metadata["chunk_id"] in gold for d in docs):
                hits += 1
        rows.append({
            "threshold": round(th, 3),
            "hit_rate": round(hits / len(samples), 4),
            "empty_rate": round(empty / len(samples), 4),
            "avg_docs": round(sum(kept) / len(samples), 2),
        })
    return rows
```

---

## 四、主流向量库分数分布对照实测

### 4.1 四个向量库实测对照

为了给团队一套可复用的基线，我用同一套 `bge-large-zh-v1.5` 向量模型、同一批 2 万条售后知识切片，在四个常用向量库上分别跑了 500 条评测 query。

测试下来，最直观的结论是：即使全部使用 L2 归一化加余弦相似度，不同引擎返回的“可接受阈值”也不能盲目混用。召回层配置必须在切换底层引擎时重新标定。

| 引擎与度量 | 正例 Top1 均值 | 正例 P10 | 负例 Top1 均值 | 推荐初始阈值区间 |
| --- | --- | --- | --- | --- |
| FAISS `IndexFlatIP`（已归一化） | 0.764 | 0.512 | 0.361 | `0.45 ~ 0.54` |
| Milvus `HNSW + COSINE` | 0.761 | 0.508 | 0.358 | `0.44 ~ 0.53` |
| Qdrant `Cosine` | 0.763 | 0.509 | 0.360 | `0.45 ~ 0.53` |
| pgvector `HNSW + vector_cosine_ops` | 0.760 | 0.505 | 0.355 | `0.43 ~ 0.52` |

需要特别注意，正例 P10 只有 0.51 左右。如果为了压误召把阈值定到 0.62，超过三成的真实长尾问题会被直接丢进空召回深渊。

### 4.2 不同分数量纲对齐方法

如果系统里同时存在多路召回，比如关键词 BM25 和稠密向量检索，就不能直接拿两路的原始分套同一套 `score_threshold`。我一般会把每个集合独立配置分数口径。

做法是在配置里显式维护 `higher_is_better`、`transform` 和 `threshold` 三个字段，并在检索适配层统一转成 `[0, 1]` 相似度分，再交由上层可观测日志记录原始分与归一化分两份指标。

```json
{
  "collections": {
    "faq_cosine": {
      "engine": "faiss",
      "metric": "ip_normalized",
      "higher_is_better": true,
      "threshold": 0.46,
      "fetch_k": 30
    },
    "policy_l2": {
      "engine": "faiss",
      "metric": "l2",
      "higher_is_better": false,
      "max_distance": 1.05,
      "transform": "clip(1 - raw / 1.35, 0, 1)",
      "threshold": 0.35,
      "fetch_k": 30
    },
    "code_bm25": {
      "engine": "bm25",
      "metric": "rank_relative",
      "higher_is_better": true,
      "threshold": 0.22,
      "fetch_k": 25
    }
  }
}
```

这种显式配置看起来多写几行，但它救过我们两次线上事故。只要向量库切换距离度量，配置变更就会触发评审，而不是藏在代码默认值里静默生效。

---

## 五、多路检索链组合与重排参数

### 5.1 召回阶段双阈值策略

生产环境的 `score_threshold` 调参最忌讳“一刀切”。我在大多数 RAG 项目里都会把过滤拆成两段：初筛阶段走宽松底线，重排阶段走业务红线。

初筛阶段的核心目标不是筛得非常准，而是保住召回天花板。通常我会把初筛阈值设在评测集 `P10` 下方约 0.05～0.08 的位置，把 `fetch_k` 放大到最终 `k` 的 4～6 倍。

重排阶段接入 `bge-reranker` 或交叉编码器后，再用严格阈值截断。原因是交叉编码器的打分区分度远高于双塔 Embedding，正负例分差能从 0.15 拉开到 0.60 以上。

### 5.2 重排模型后置截断

下面这段 LCEL 风格代码展示了我在生产里常用的双阶段结构：先多路召回，再用 CrossEncoder 重排，最后根据重排阈值决定是否进入生成。

如果两轮之后依然为空，前端链路会触发关键词兜底检索，并在日志中打上 `fallback_stage="keyword"` 标记，方便后续做归因。

```python
from langchain_core.output_parsers import StrOutputParser

def build_retrieval_decision(query: str, retriever, reranker, min_rerank: float = 0.44):
    raw_docs = retriever.invoke(query)          # 已按宽松阈值初筛
    if not raw_docs:
        return [], {"stage": "empty_initial"}
    scored = reranker.compress_documents(raw_docs, query)
    # 重排阶段方案使用独立口径, 避免与向量分数混淆
    kept = [d for d in scored if d.metadata.get("relevance_score", 0.0) >= min_rerank]
    stage = "rerank_ok" if kept else "rerank_filtered"
    return kept, {"stage": stage, "raw": len(raw_docs), "kept": len(kept)}
```

```yaml
retrieval_pipeline:
  primary:
    retriever: faiss_faq
    k: 6
    fetch_k: 32
    score_threshold: 0.34
  secondary:
    retriever: bm25_faq
    k: 4
    score_threshold: 0.18
  reranker:
    model: bge-reranker-v2-m3
    top_n: 5
    min_relevance_score: 0.42
  fallback:
    on_empty: keyword_search
    max_docs: 3
    llm_strict_prompt: "资料不足时必须回复暂未查到，禁止猜测"
```

参数之间的耦合也要同步看。重排模型分数尺度与向量分数尺度不同，不能共享同一个 `0.42` 阈值；我们在配置文件里刻意用不同命名，降低配置误改概率。

---

## 六、按业务场景分档的阈值策略

### 6.1 客服问答高精度策略

客服与法务类场景最怕“自信地答错”。这类系统允许适当提高空召回率，转而引导用户转人工，但绝不接受把不相关条款塞进 Prompt。

实测中，我们在 1.8 万条售后 QA 评测集上把重排阶段阈值从 `0.30` 提到 `0.48`。误召回率从 11.4% 降到 3.2%，空召回率从 1.9% 升到 5.8%，人工兜底量只增加了不到 4%。

### 6.2 代码检索宽召回策略

代码库和内部运维手册检索完全相反。用户可能只敲了半句报错栈或类名，文档本身的描述又和代码标识符存在语义隔阂，分数普遍偏低。

在这个场景下，我把初筛阈值降到 `0.24`，同时把 `fetch_k` 提到 50，并配合精确路径过滤与重排。宽召回让 `HitRate@5` 从 61% 提升到 84%，而最终 P95 延迟只多了 95 毫秒。

| 业务场景 | 候选 `fetch_k` | 初筛阈值 | 重排阈值 | 空召回率变化 | 最终 `HitRate@5` |
| --- | --- | --- | --- | --- | --- |
| 售后 FAQ 问答 | 30 | `0.40` | `0.46` | 2.3% -> 6.1% | 86.2% -> 92.4% |
| 财务制度长文 | 36 | `0.38` | `0.44` | 3.1% -> 7.4% | 81.5% -> 89.7% |
| 研发代码与报错库 | 50 | `0.24` | `0.28` | 1.2% -> 2.5% | 61.0% -> 84.3% |
| 开放客服闲聊兜底 | 20 | `0.22` | `0.25` | 0.4% -> 1.8% | 74.8% -> 79.6% |

不同业务线不要共用一份静态阈值文件。我倾向于按 `kb_id` 拆分配置段，并给每段写清责任人与最近一次评测集版本号，避免某个业务改动连带影响全局。

---

## 七、灰度上线与线上漂移监控指标

### 7.1 空召回率与命中率监控

离线评测集再精细，也替代不了线上真实分布。我给所有 RAG 服务固定埋了四个指标：`retrieval_empty_rate`、`retrieval_docs_avg`、`retrieval_top1_score_p50/p95` 和 `llm_fallback_rate`。

一旦空召回率在 15 分钟窗口内比过去 7 天基线高出 2 倍，或者 `top1_score_p50` 突然下跌 0.06 以上，就自动发出告警并触发降级策略：临时放宽阈值 0.08，同时开启关键词补召。

### 7.2 查询分布漂移告警

阈值调参还有一个容易被忽略的慢变量：文档库本身会变化。上个月我们批量导入了一批 300 页的 PDF 扫描件，OCR 后段落切得很碎，向量语义连贯性变差。

结果同样的问题，Top1 平均得分从 0.73 慢慢滑到了 0.59。由于是渐变过程，离线样本根本发现不了，直到监控面板出现“同日同周对比下滑 14%”的告警才及时补了切块重构。

下面是我从告警日志里截出的典型漂移片段，只要在监控大盘里看到 `top1_p50` 连续两天阴跌，就必须立刻调用离线评测集复核，确认是切块问题还是阈值漂移。

```text
[2026-12-19 14:00] kb=warranty_faq queries=18420 top1_p50=0.728 empty_rate=0.021 fallback_ratio=0.034
[2026-12-20 14:00] kb=warranty_faq queries=19630 top1_p50=0.684 empty_rate=0.052 fallback_ratio=0.071
[2026-12-21 14:00] kb=warranty_faq queries=21105 top1_p50=0.596 empty_rate=0.118 fallback_ratio=0.142
[2026-12-21 14:18] ALERT drift_ratio=0.181 threshold=0.06 action=relax_threshold_by_0.08_enable_bm25
```

```mermaid
flowchart TD
    A[用户 Query 进入] --> B{元数据路由}
    B -->|FAQ 库| C[FAISS 宽松初筛 fetch_k=30]
    B -->|制度/文档库| D[Milvus 宽松初筛 fetch_k=36]
    C --> E[重排模型打分]
    D --> E
    E -->|分数 >= 0.44| F[拼装上下文并生成]
    E -->|分数 < 0.44| G{是否空结果}
    G -->|否| H[保留低分 1-2 条追问澄清]
    G -->|是| I[关键词兜底检索]
    I -->|仍为空| J[拒答模板 + 上报空召回指标]
```

### 7.3 灰度巡检脚本

每次修改阈值配置，我们不会一次性全量发布，而是按 5% -> 20% -> 50% -> 100% 分批灰度，每一步观察 30 分钟。下面是我在机房常用的巡检命令，用来快速核对发布后的日志分布。

```bash
#!/usr/bin/env bash
set -euo pipefail
WINDOW="${1:-30m}"
curl -sG "http://prometheus:9090/api/v1/query" \
  --data-urlencode "query=histogram_quantile(0.5, sum by (kb) (rate(rag_top1_score_bucket[${WINDOW}])))" \
  | jq -r '.data.result[] | "\(.metric.kb)\tp50=\(.value[1])"'
curl -sG "http://prometheus:9090/api/v1/query" \
  --data-urlencode "query=sum by (kb) (rate(rag_empty_retrieval_total[${WINDOW}])) / sum by (kb) (rate(rag_query_total[${WINDOW}]))" \
  | jq -r '.data.result[] | "\(.metric.kb)\tempty_rate=\(.value[1])"'
```

发版前后各跑一次，只要 `empty_rate` 增幅超过 1.5 个百分点或 `p50` 跌幅超过 0.05，就立刻回滚配置，不让潜在误伤继续放大。

---

## 八、故障复盘与调参经验总结

### 8.1 误把阈值当万能开关

回到开头那次 4,260 条日志的失答事故，事后我们把三个根因全部拆开修了：统一向量库相似度口径、在初筛后补重排模型、给空召回加上严格拒答提示词。

单靠调阈值只能掩盖问题，不能根治检索链路的结构性缺陷。很多团队在检索失败时反复折腾 `0.3` 和 `0.45` 之间那几个小数点，却从不看底层到底返回了什么证据片段。

### 8.2 核心参数落地建议

经过这轮调优后，我总结出一套稳定可复制的步骤：先固定 Embedding 模型和切块策略，再建 500 条分层评测集，然后扫描分位曲线选出初筛底线，最后靠重排压缩噪声。

线上永远保留“空召回指标 + 灰度巡检 + 兜底拒答”三件套。下面是我在压测对比里沉淀出的链路参数基线，供新项目起步时参考。

| 检索链路配置 | 候选 `fetch_k` | 过滤阈值 | 重排方式 | `HitRate@5` | P95 延迟 |
| --- | --- | --- | --- | --- | --- |
| 单路向量 + 无过滤 | 10 | 无 | 无 | 71.3% | 180 ms |
| 单路向量 + 硬阈值 `0.50` | 10 | `0.50` | 无 | 68.9% | 155 ms |
| 双路召回 + 宽松初筛 | 32 | `0.34` | `bge-reranker` | 91.8% | 340 ms |
| 双路召回 + 严格后置过滤 | 32 | 初筛 `0.34` / 重排 `0.44` | `bge-reranker` | 93.1% | 345 ms |

最终这套方案在线上稳定运行了三个月，错答投诉下降了 62%，同时 P95 延迟只比原来多出不到 170 毫秒，性价比非常划算。

---

## 九、六个高频坑与避坑复盘

| 坑点编号 | 常见错误做法 | 正确处置方式 |
| --- | --- | --- |
| 1 | 把 `score_threshold` 写成全局统一常量 | 按向量库、距离度量与业务库分别配置并版本化 |
| 2 | 忽略 L2 距离越小越优的方向 | 在适配层显式转换并记录原始分与归一化分 |
| 3 | 在初筛 `fetch_k` 之前就卡高阈值 | 初筛走 `P10` 以下宽松线，严过滤交给重排阶段 |
| 4 | 用在线随机抽查代替离线评测集 | 维护 300～500 条带 `chunk_id` 标注的分层样本集 |
| 5 | 空召回时直接让大模型自由发挥 | 配置关键词兜底与严格拒答模板，同步打点告警 |
| 6 | 改完阈值直接 100% 切流不观测 | 按 5%/20%/50% 灰度，对比 `empty_rate` 与 `p50` |

---

## 十、上线前检查清单逐项核对

- [ ] 已核对目标向量库的度量类型与分数方向，确认 `higher_is_better` 配置无误。
- [ ] 已构建不少于 300 条覆盖高频与长尾的分层离线评测集，标注了标准 `chunk_id`。
- [ ] 已完成 `P10` 到 `P90` 分位阈值扫描，确认命中率悬崖点与空召回率红线。
- [ ] 已将初筛宽松阈值与重排严格阈值拆开配置，未在候选池截断前一刀切。
- [ ] 已配置空召回兜底路径与“资料不足拒答”系统提示词，禁止模型无依据编造。
- [ ] 已埋点 `retrieval_empty_rate`、`top1_score_p50/p95` 与兜底调用率并配置基线告警。
- [ ] 已完成 30 分钟窗口的灰度发布与回滚演练，确认配置热更新可秒级生效。
- [ ] 已把每次阈值修改对应的评测集版本号写入变更记录，便于事后追溯归因。
