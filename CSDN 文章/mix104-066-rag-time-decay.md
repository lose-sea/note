# RAG 时间衰减排序实战：时效性加权与旧文档降权

> 上线两个月后，我们的研发运维 RAG 助手在离线评测集上 Recall@10 高达 0.91，但内部值班工单却逆势涨了 34%。复盘发现，系统频繁召回 2023 年的 Redis 迁移手册和已废除的 2024 年限流阈值，工程师按旧答案操作直接触发了两次线上抖动。

这就是典型的“语义高相关、业务已过期”陷阱。向量模型只理解字面相似度，它根本不知道去年写的架构规范，今年已经被新版本推翻了。

接下来我会结合这次重构的真实过程，把我们如何落地**内容分桶时间衰减、常青文档豁免、意图驱动动态权重**以及完整的混合检索架构拆解清楚。改造上线两周后，过期引用率从 27.4% 降到了 3.1%。

## 一、高相关旧文档为何误导回答

很多团队遇到回答过时，第一反应是给向量库加一个硬条件：`WHERE updated_at >= NOW() - INTERVAL '90 days'`。结果上线不到三天，用户就开始抱怨“怎么基础概念和历史根因全搜不到了”。

要治好这个问题，必须先看清语义分和时效分为什么会打架，而不是粗暴砍掉老文档。

### 1.1 线上误引事故复盘

我们当时抽样了 200 条被点踩的真实问答，把误引原因逐条人工标注了一遍。结果非常扎心：只有 14% 是没召回到新文档，剩下的 **86% 里，新旧文档其实同时进了 Top-15**。

问题出在排序阶段。旧文档往往经过多年反复润色，标题工整、关键词密度高、排比清晰，跟用户提问的余弦相似度经常能打到 `0.86`；而上周刚发布的变更公告措辞简短、充满缩写，相似度只有 `0.79`。

结果就是旧手册稳稳压在新公告头上，LLM 拿到 Top-3 上下文后自然自信满满地输出了错误步骤。这种幻觉最隐蔽，因为每一句都有“真实引用出处”，连用户都很难一眼识破。

### 1.2 语义分与时效分冲突

如果我们用二维视角看待检索结果，文档其实落在四个象限里：高相关且新（理想答案）、高相关但旧（最危险误导源）、低相关但新（噪声更新日志）、低相关且旧（背景噪音）。

单纯靠硬时间过滤，相当于直接切掉左边两块，把“老但仍然正确的常青知识”一起误杀；单纯靠语义分，又会让左上象限反复祸害生产。

因此，时间衰减的真正目标不是**删除旧文档**，而是给出一个平滑且可控的**乘法/加法惩罚系数**，在相关性接近时把新版本顶上来，同时保留唯一高相关老文档的兜底召回能力。

| 策略方案 | 过期引用率 | 常青知识召回 | 调参复杂度 | 适用阶段 |
| --- | --- | --- | --- | --- |
| 纯向量/BM25 语义排序 | 27.4% | 94.2% | 极低 | 无时效要求的静态语料 |
| 硬时间窗口截断（90 天） | 4.8% | 61.5% | 低 | 纯新闻资讯、当日日志 |
| 统一参数时间衰减 | 9.6% | 82.1% | 中 | 文档类型单一的小库 |
| 分桶衰减加意图动态权重 | 3.1% | 93.4% | 中高 | 混合型企业知识库 |

表格里的实测数据已经很清楚了：只有把“内容类型分桶”和“查询意图判断”结合起来，才能同时压低过期引用和保住常青召回。

## 二、时间衰减函数选型与数学直觉

很多人写时间衰减时随手拍一个公式 `score / (days + 1)`，上线后发现发布 3 天的文档和发布 1 天的文档得分差了整整一倍，排序剧烈抖动。工程上选衰减函数，必须先明确曲线在不同时间段上的斜率直觉。

### 2.1 四类衰减曲线对比

我们在线下评测集上对比了四类最常用的衰减函数，分别是线性衰减、指数半衰期衰减、高斯钟形衰减和有理分式衰减。它们的公式都足够简单，可以无痛翻译成 SQL 或搜索引擎 DSL。

设 `Δt = max(0, (now - effective_at) / 86400)` 为文档距今有效天数，下面这张对比表总结了它们的核心差异。

| 函数类型 | 核心公式特征 | 前期衰减速度 | 长尾保留能力 | 推荐业务场景 |
| --- | --- | --- | --- | --- |
| 线性衰减 | `max(f, 1 - Δt / W)` | 匀速下降 | 超过 `W` 直接归底 | 活动公告、临时排班表 |
| 指数半衰期 | `f + (1-f) × 0.5^(Δt/H)` | 前快后慢，平滑 | 永远大于保底 `f` | 运维手册、API 变更、默认首选 |
| 高斯衰减 | `f + (1-f) × exp(-0.5×(Δt/σ)²)` | 近期平缓，中期陡降 | 尾部趋近保底 `f` | 宽容近期更新、ES 原生支持 |
| 有理分式 | `f + (1-f) / (1 + Δt/k)^p` | 极快下降 | 极长尾，老经典仍留分 | 社区问答、热门贴排序 |

实际落地时，**指数半衰期（Exponential Half-life）**是最容易跟业务方沟通的函数。你不用解释什么标准差 `σ`，只需要问一句：“这类文档大概隔多少天可信度减半？”对方立刻就能拍出 30 天、90 天还是 1 年。

```python
import math
from datetime import datetime, timezone

def time_decay(
    effective_at: datetime,
    now: datetime | None = None,
    method: str = "exp",
    half_life_days: float = 90.0,
    floor: float = 0.25,
    is_evergreen: bool = False,
) -> float:
    if is_evergreen:
        return 1.0
    now = now or datetime.now(timezone.utc)
    age_days = max(0.0, (now - effective_at).total_seconds() / 86400.0)
    if method == "exp":
        raw = math.pow(0.5, age_days / half_life_days)
    elif method == "gauss":
        raw = math.exp(-0.5 * (age_days / half_life_days) ** 2)
    elif method == "linear":
        raw = max(0.0, 1.0 - age_days / (half_life_days * 2))
    else:
        raw = 1.0 / (1.0 + age_days / half_life_days)
    return floor + (1.0 - floor) * raw
```

这段函数里有两个防翻车细节：`max(0.0, ...)` 用来兜住脏数据里的未来时间戳，避免出现大于 1 的离谱加权；`is_evergreen` 直接返回 `1.0`，给常青文档一条明确的豁免通道。

### 2.2 半衰期与保底值设定

保底值 `floor`（我们设在 `0.20 ~ 0.35` 之间）往往比半衰期更容易被忽视。如果 `floor = 0`，一篇三年前写的“HTTPS 握手原理”得分会被压成 `0.001`，永远输给昨天一篇只提了两个字的新周报。

设了合理保底后，我们可以算一笔简单的账。假设语义分范围在 `[0, 1]`，采用乘法融合 `final = rel × decay`，半衰期 90 天，`floor = 0.30`：

- 新发布的变更公告（`rel = 0.79`，`age = 3d`）：`decay ≈ 0.98`，综合分 `0.774`。
- 两年前的旧手册（`rel = 0.86`，`age = 730d`）：`decay ≈ 0.303`，综合分 `0.261`。
- 唯一命中的老方案（`rel = 0.88`，其他文档 `rel < 0.25`）：老方案综合分 `0.267`，依然能稳稳胜出。

这组数值直观地验证了平滑衰减的优势：**有新替新，无新留旧**。

## 三、分桶策略与常青文档豁免机制

企业知识库从来不是同质的。把“昨天的线上故障通告”和“分布式事务 TCC 理论”套进同一条半衰期曲线，无论参数怎么调，最终都是两头不讨好。

### 3.1 按内容类型分半衰期

我们在入库 Pipeline 里为每个文档打上了 `doc_type` 标签，把全库知识拆成六大桶。不同桶走独立的半衰期 `H` 和保底值 `floor`，配置外置在 YAML 文件里方便按季度微调。

```yaml
decay_buckets:
  incident_notice:
    half_life_days: 14
    floor: 0.10
    description: 线上故障通告、临时封禁名单
  release_note:
    half_life_days: 45
    floor: 0.20
    description: 版本发布说明、参数变更公告
  ops_runbook:
    half_life_days: 90
    floor: 0.25
    description: 运维操作手册、扩容迁移 SOP
  api_reference:
    half_life_days: 120
    floor: 0.35
    description: 接口规范、SDK 调用文档
  architecture_rfc:
    half_life_days: 365
    floor: 0.60
    description: 系统架构评审、容量规划基线
  core_concept:
    evergreen: true
    floor: 1.00
    description: 基础原理、安全红线、术语字典
```

实际维护时不需要把分类搞得太细。超过 8 个桶之后，运营和研发自己都会标错；控制在 **5～6 个高区分度桶**，覆盖 95% 以上的文档就足够了。

此外，我们还给旧版本文档加了一个显式元数据字段 `superseded_by`。只要文档已经被标注为“被某新文档替代”，它的衰减系数直接乘以 `0.15` 并打上 `[已废弃]` 警告，不需要傻等半衰期自然下降。

### 3.2 生效时间与修订字段

踩坑最多的地方往往不是公式，而是**用错了时间字段**。很多系统默认拿文件 `mtime` 或数据库 `updated_at` 算衰减，结果每次批量迁移格式、统一改错别字或刷新版权年份，几千篇 2021 年的老文档瞬间全部“返老还童”冲上了第一页。

因此，我们定义了严格的时间优先级链：`effective_at`（内容实际生效时间）> `reviewed_at`（人工复审通过时间）> `published_at`（首次发布时间）> `created_at`（仅作兜底）。

同时，所有写文档的模板里都增加了“下次复审日期”字段。当某篇老规范依然有效时，负责人点一下“复审确认”，只更新 `reviewed_at`，不用去无意义地改动正文。

## 四、混合检索与衰减融合架构设计

时间衰减放在链路哪一步，直接决定了召回质量与计算延迟。如果把它塞得太靠前，容易误删高价值候选；放得太靠后，又容易浪费重排模型的 Token 预算。

### 4.1 召回阶段与重排分工

我们最终收敛出的架构如下图所示：在召回层坚持**双路宽召回**，在融合层做**归一化与时间衰减**，最后把 Top-25 交给 Cross-Encoder 重排并做过期提示注入。

```mermaid
flowchart LR
    Q[用户提问] --> IC[意图分类: 时效敏感度]
    Q --> D[向量召回 Top-50]
    Q --> B[BM25 召回 Top-50]
    D --> M[RRF/Min-Max 归一化融合]
    B --> M
    M --> TD[分桶时间衰减加权]
    IC --> TD
    TD --> RR[Rerank 重排 Top-25 -> Top-8]
    RR --> G[过期警示注入与引用校验]
    G --> LLM[生成最终回答]
```

这里有一个极其关键的细节：**绝对不要把未归一化的 cosine 分和 BM25 原始分直接相加后再乘时间衰减**。BM25 分数可能动辄 12～35，而 cosine 分在 0.4～0.9 之间，不先做 Min-Max 或 RRF（倒数排名融合），衰减权重就会完全失效。

另外，我们也故意**没有**在 Rerank 之后直接用时间衰减一刀重排。而是让 `alpha` 控制衰减对融合分的影响，再把 Top-25 交给交叉编码器精排，最后保留小权重时效 tie-breaker（权重 0.15～0.25）。这样既防了新文档字面跑题，又压住了旧手册霸榜。

### 4.2 查询意图驱动动态权重

并不是所有问题都该狠压老文档。对比这两句提问：

- “Redis 集群现在默认的限流阈值是多少？”——强时效敏感，必须拉满衰减权重。
- “2024 年 6 月那次支付网关超时事故的根因是什么？”——明确回溯历史，如果还狠扣时间分，简直是在跟用户作对。

为此，我们在入口加了一层极轻量的规则意图路由器（平均耗时 < 1 毫秒，无需额外调用大模型），根据关键词把查询分成三档：`realtime`（实时最新）、`normal`（常规技术）、`historical`（历史溯源）。

```python
import re

HIST_PAT = re.compile(r"(202[0-5]年?|去年|前年|历史|当初|为什么当初|复盘)")
NOW_PAT = re.compile(r"(最新|当前|现在|目前|今年|刚刚|本周|最近|默认|新版)")

def route_recency_intent(query: str) -> dict:
    if HIST_PAT.search(query):
        return {"mode": "historical", "decay_weight": 0.0}
    if NOW_PAT.search(query):
        return {"mode": "realtime", "decay_weight": 0.45}
    return {"mode": "normal", "decay_weight": 0.25}
```

这套规则看起来朴素，却精准消除了历史查询被误降权的全部投诉。对于 `decay_weight`，我们采用线性插值融合：`final_score = rel_norm * (1.0 - w + w * decay_score)`。

这个公式非常优雅：`w = 0` 时完全退化为纯相关性排序；`w = 0.45` 时，旧文档即使触底（`decay = 0.2`）也会损失 36% 的综合分，而最新文档几乎零损耗。

## 五、索引字段清洗与向量库落地

方案设计得再漂亮，落到真实数据库和清洗脚本时，脏数据总会第一时间给你上强度。我们在回填全库 42 万篇分块时，就一次性挖出了 6,800 多条“来自未来”和“缺失时间”的异常记录。

### 5.1 时间戳回填与异常值

常见异常有三类：解析 Word/PDF 元数据时把 `1970-01-01` 当默认值写进库；前端表单填错把截止有效期当成发布时间（写成了 `2029-12-31`）；以及爬虫抓取时拿到了抓取当天时间而不是原文发布时间。

我们在回填脚本里专门做了兜底与告警：任何早于 `2018-01-01` 或晚于 `now + 7d` 的记录一律标记 `date_quality='suspect'`，先按保守默认值 `decay=0.6` 处理，同时导给知识运营人工核修。

```python
from datetime import datetime, timedelta, timezone

MIN_TS = datetime(2018, 1, 1, tzinfo=timezone.utc)

def pick_effective_ts(meta: dict, now: datetime) -> tuple[datetime | None, str]:
    max_ts = now + timedelta(days=7)
    for key in ("effective_at", "reviewed_at", "published_at", "created_at"):
        raw = meta.get(key)
        if not raw:
            continue
        ts = datetime.fromisoformat(raw.replace("Z", "+00:00"))
        if MIN_TS <= ts <= max_ts:
            return ts, f"ok:{key}"
    return None, "suspect:missing_or_out_of_range"
```

把这批 1.6% 的脏数据清洗干净后，光“异常老文档误排第一”的占比就掉了整整 5 个百分点。数据卫生永远比换个花哨的数学公式更管用。

### 5.2 向量库与搜索引擎实现

不同技术栈的衰减下推写法略有差异。如果你的知识库跑在 PostgreSQL + pgvector 上，可以直接把衰减计算写进 SQL 检索层，避免把几百条数据拉回 Python 循环算分。

```sql
WITH ranked AS (
  SELECT id, title, doc_type, is_evergreen,
         1 - (embedding <=> $1::vector) AS cos_sim,
         GREATEST(0, EXTRACT(EPOCH FROM (NOW() - effective_at)) / 86400.0) AS age_d,
         half_life_days, floor_val
  FROM kb_chunks
  WHERE tenant_id = $2 AND status = 'active'
  ORDER BY embedding <=> $1::vector
  LIMIT 60
)
SELECT id, title, cos_sim,
       CASE WHEN is_evergreen THEN cos_sim
            ELSE cos_sim * (1 - $3 + $3 * (
              floor_val + (1 - floor_val) * POWER(0.5, age_d / half_life_days)
            ))
       END AS final_score
FROM ranked
ORDER BY final_score DESC
LIMIT 15;
```

其中 `$3` 是由意图路由器传进来的 `decay_weight`。注意我们先用 HNSW 索引粗召回 60 条再套衰减公式，这样查询耗时能稳稳压在 **18 毫秒以内**，完全不会破坏向量索引的扫描效率。

如果你的主力检索是 Elasticsearch 或 OpenSearch，那么直接用原生的 `function_score` 配合 `gauss` 衰减即可，无需把所有文档拉回应用层。

```json
{
  "query": {
    "function_score": {
      "query": { "match": { "content": "Redis 集群限流阈值" } },
      "functions": [
        {
          "filter": { "term": { "is_evergreen": false } },
          "gauss": {
            "effective_at": {
              "origin": "now",
              "scale": "90d",
              "offset": "14d",
              "decay": 0.5
            }
          }
        }
      ],
      "score_mode": "multiply",
      "boost_mode": "multiply"
    }
  }
}
```

这里非常推荐用好 `offset: "14d"` 参数：它相当于给两周内的最新文档一个免衰减保护带，避免“昨天发布”和“五天前发布”因为微小时间差产生没必要的名次翻滚。

## 六、离线评估线上灰度与效果复盘

只看常规 Recall@10 很容易在时间衰减优化上产生幻觉，因为老静态评测集里根本没有“同一问题的新旧冲突对”。要想科学调参，必须先改造评测指标。

### 6.1 构造带时间切片评测集

我们从历史工单里挑出 300 条“发生过规范变更”的真实提问，手工标注了两类标签：`expected_latest_id`（当前唯一正确的最新版）和 `forbidden_stale_ids`（已经废弃、严禁再被引用进 Top-3 的旧文档）。

此外，为了防止矫枉过正，我们又补了 150 条纯基础概念题和 50 条历史复盘题，凑成一套 500 条的混合回归集。每次改动 `half_life_days` 或 `decay_weight` 都跑一遍下面的脚本。

```bash
# 运行时间切片回归评测并对比基线结果
python scripts/eval_time_decay.py \
  --dataset eval/time_sliced_500.jsonl \
  --policy configs/decay_buckets.yaml \
  --compare eval/baseline_metrics.json \
  --out eval/report_latest.json
```

我们还给生成阶段加了一条极其实用的**兜底提示**：当最终喂给 LLM 的片段里，即使经过衰减仍包含发布超过 180 天的非高保真文档时，在片段头部显式拼一行元信息提示，让大模型自觉标注时效风险。

```python
def format_chunk_with_age(chunk: dict, age_days: int) -> str:
    warn = ""
    if not chunk.get("is_evergreen") and age_days > 180:
        warn = f"[时效提示：该文档生效距今已 {age_days} 天，请提醒用户核实]\n"
    header = f"【来源：{chunk['title']} | 类型：{chunk['doc_type']} | 生效：{chunk['effective_at'][:10]}】\n"
    return header + warn + chunk["text"]
```

这一招的用户体感特别好。即便库里真的暂时只有一篇两年前的旧指南，回答也会坦诚注明“以下内容基于 2024 年 10 月手册，建议与最新配置核对”，信任感比硬装全知高得多。

### 6.2 灰度两周核心指标变化

我们在 20% 流量上灰度跑了两周，最终把四组方案拉在同一张表里对比，结果非常具有说服力。

```text
=== Time-Sliced Eval (500 queries) & 14-day Online A/B ===
Strategy              | NDCG@5 | Fresh@3 | StaleCite | EvergreenR@5 | P95
----------------------|--------|---------|-----------|--------------|-----
Baseline (no decay)   | 0.712  | 0.618   | 27.4%     | 94.2%        | 82ms
Hard Filter (90d)     | 0.648  | 0.902   |  4.8%     | 61.5%        | 76ms
Uniform Exp (H=90d)   | 0.761  | 0.814   |  9.6%     | 82.1%        | 85ms
Bucketed + Intent     | 0.834  | 0.931   |  3.1%     | 93.4%        | 88ms
```

可以看到，最终方案只增加了 **6 毫秒** 的 P95 延迟，却把 NDCG@5 提升了 0.122、Freshness@3 提升了 0.313，同时把常青知识召回稳稳守在 93.4%。

线上反馈同样诚实：全量切流后的下一个月，与“文档误导操作”相关的内部值班工单下降了 71%，用户主动点赞率从 64% 涨到了 81%。

## 七、六个高频坑与参数调优指南

把这套机制推到更多业务线时，我发现大家踩的坑高度重合。下面六个坑几乎每换一个团队都要重演一遍，提前对照能省下不少弯路。

| 序号 | 典型症状 | 根因定位 | 正确做法 |
| --- | --- | --- | --- |
| 1 | 批量排版后老文档全冲回第一名 | 用文件 `mtime` 或库 `updated_at` 算衰减 | 启用 `effective_at` > `reviewed_at` > `published_at` 优先级链 |
| 2 | 搜基础概念时总返回无关新周报 | 保底值 `floor` 设为 0 或过低，压死老经典 | 保留 0.25～0.60 保底，并把基础原理标记为 `is_evergreen` |
| 3 | 硬过滤 90 天导致大量回答说不知道 | 知识库更新不均，长尾冷门文档被直接截断 | 改用软衰减加保底分，确保“有新替新、无新留旧” |
| 4 | 加了时间衰减后排序几乎没变化 | 直接拿 0～30 的 BM25 分跟 0～1 的衰减值混算 | 先做 RRF 或 Min-Max 归一化，再按 `w` 乘性融合 |
| 5 | 某篇异常文档得分高出正常值 10 倍 | 脏数据里存在未来日期，指数函数算出正幂 | 衰减前强制 `max(0, age_days)`，清洗阶段拦截未来超 7 天记录 |
| 6 | 问“去年事故复盘”却召回了今年周报 | 未识别历史溯源意图，对时间敏感词一视同仁 | 增加轻量意图路由，`historical` 模式把 `decay_weight` 动态归零 |

如果只记一句话，那就是：**先洗干净时间字段和分类标签，再去调衰减曲线**。在脏时间戳上做微积分调参，只会把问题越调越隐蔽。

## 八、上线前检查清单与监控项

每次把时间衰减推广到新知识库上线前，我们都按这张清单逐条过筛，全部确认无误才允许放量。

| 检查项 | 验收标准 | 验证方式 | 负责人 |
| --- | --- | --- | --- |
| 时间字段质量 | `suspect` 异常日期占比 < 2%，无未来 > 7d | 跑回填质检脚本看报告 | 数据工程 |
| 分桶与常青标签 | 覆盖 ≥ 95% 活跃分块，核心红线已豁免 | SQL 分组统计 `doc_type` 分布 | 知识运营 |
| 归一化校验 | 融合前 Dense 与 BM25 已统一量纲 | 单元测试断言分值区间 `[0,1]` | 检索研发 |
| 历史回溯保护 | 含年份/复盘类问题 `decay_weight = 0` | 50 条历史查询回归集验证 | 检索研发 |
| 废弃链替代 | `superseded_by` 非空文档已降权并打标 | 抽样 10 对新旧文档实测 Top-3 | 后端研发 |
| 过期提示注入 | 引用 > 180 天非豁免文档时显式提示 | 端到端 Prompt 断言测试 | 应用研发 |
| 延迟预算评估 | 叠加衰减与意图路由 P95 增量 ≤ 15ms | 预发千级 QPS 压测 | SRE |
| 线上指标看板 | 监控过期引用率、点踩率与空召回率 | 灰度 7 天对比基线阈值 | 产品+SRE |

时间衰减不是一次性的算法炫技，而是把“知识有生命周期”这个常识诚实地写进检索系统里。当你把分桶规则、常青豁免和过期提示都搭顺之后，RAG 才真正具备在持续迭代的企业环境里长期服役的底气。
