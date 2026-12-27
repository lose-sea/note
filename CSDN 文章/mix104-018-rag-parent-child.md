# RAG 父子文档检索实战：小块召回与大段上下文回填

> 做企业制度和合同问答时，我遇过一种很憋屈的线上 Bug：向量检索的 Top-3 全都精准命中了正确条款，可大模型给出的答案还是缺了前提条件、漏掉了例外情形，甚至把“甲方免责”答成了“甲方赔付”。根源很简单——切片太短，召回变准了，但语义被切碎了。这篇记录我用父子文档检索（小块索引、大块回填）把问答完整率从 64% 拉到 91% 的实战方案。

## 一、召回命中率高但回答却总是残缺不全

### 1.1 一次合同问答的翻车复盘

那是去年做采购合同助手上线评审时发生的一幕。测试同学提问：“供应商延迟交付超过 15 天，我们是否可以直接单方解除合同且不承担违约金？”知识库里清清楚楚写着这条规定，我原本很有信心。

但模型吐出来的回答却只有干巴巴一句：“超过 15 天可以通知对方协商处理，具体违约责任需结合合同约定。”我立刻拉出检索调试日志，结果让我愣住了：向量检索 Top-1 确实命中了第 12.3 条“延迟交付”那句话。

点开召回原文才恍然大悟。因为当时我们统一按 `chunk_size=300` 切分，第 12.3 条的触发条件在上一块末尾，解除权主体在中间这一块，而最关键的“但不可抗力除外且免责”被硬生生切到了下一块里。模型没看到上下文，只能给出保守又残缺的废话。

### 1.2 切片粒度背后的经典两难

几乎每个做 RAG 的团队都会撞上同一个物理矛盾：**Embedding 向量检索喜欢短文本，而大模型生成推理喜欢长上下文**。这两者在单层切片架构里是天然互斥的。

把切片切得很小（比如 150～300 字），每一块的主题都非常聚焦，向量相似度区分度高，用户问一句细节点很容易精准命中。代价是一旦遇到“跨句指代”“前提-结论分离”或“条款-例外”结构，送进 Prompt 的片段就残缺不全。

反过来，如果把切片直接拉大到 1,200～2,000 字，语义确实完整了，但一段长文里同时塞进了四五个子话题。生成出来的向量会被平均稀释，查询某一个具体名词时相似度分值大幅下降，反而经常掉出 Top-K 根本召回不到。

## 二、父子文档检索的核心机制与数据流转

### 2.1 双层索引与键映射关系

父子文档检索（Parent-Child Retrieval，也常叫 Small-to-Big）的核心思路很干脆：**检索层和生成层解耦**。我们不再强求同一份切片同时服务好“找得准”和“答得全”这两个目标。

离线入库时，每份文档先按章节或逻辑段落切成较大的**父块**（Parent Chunk，比如 1,000～1,800 字），存进支持主键查询的文档存储（DocStore）；再把每个父块继续细分成若干**子块**（Child Chunk，比如 180～300 字），写入向量库和 BM25 索引，并在 metadata 里牢牢绑定 `parent_id`。

```mermaid
flowchart TB
    subgraph Offline[离线双层索引构建]
        D[原始文档] --> P[父块 1000-1800字]
        P --> DS[(DocStore 父表)]
        P --> C[子块 180-300字]
        C --> VS[(向量库 + BM25)]
    end
    subgraph Online[在线小块召回与大段回填]
        Q[用户提问] --> VS
        VS --> H[Top-24 子块命中]
        H --> AGG[按 parent_id 去重聚合打分]
        AGG --> DS
        DS --> TB[长度预算裁剪 Top-5 父块]
        TB --> LLM[大模型生成完整回答]
    end
```

在线查询时，问题只去和聚焦精准的子块做相似度匹配。拿到 Top-24 子块候选后，不直接把这些碎片塞给大模型，而是按 `parent_id` 聚合去重、重新打分排序，最后回填完整父块喂给大模型。

### 2.2 为什么不能直接扩窗硬拼

经常有同事问我：“既然都要拿上下文，直接用 `Sentence Window` 前后各拼两句话不行吗，何必多维护一张父文档表？”这个取舍其实取决于文档的结构密度。

对于新闻报道或连续说明文，前后扩窗确实轻量省事，不用额外多建一套 DocStore。但在技术手册、法律合同、制度 SOP 这类强结构文档里，硬性按固定句数前后扩窗容易“跨章节串味”——比如把第 3 条的结尾和第 4 条的开头糊在一起，反而制造新的语义干扰。

父子文档则天然尊重文档边界。同一个父块就是一个完整的语义单元（比如一整节配置说明、一条完整的合同条款加例外项），回填出来的上下文既完整又干净。

## 三、父子块切分比例与窗口参数选型指南

### 3.1 不同语料的切分参数基线

父子块并不是随便配个 `1000 / 200` 就能通吃所有知识库。父子比例太小（如 2:1），增益不明显；比例太大（如 12:1），回填的父块里噪声段落太多，既浪费 Token 费，又容易触发模型“迷失在中间”效应。

根据过去一年在六类真实企业语料上的调优记录，我总结出一套可以直接当基线用的切分参数表，建议子父比例先控制在 **4:1 ～ 6:1** 之间。

| 语料类型 | 父块大小 | 子块大小 | 子块重叠 | 初始召回子块 | 最大回填父块 | 典型 Prompt 消耗 |
| --- | --- | --- | --- | --- | --- | --- |
| 法律/采购合同 | 800～1,200 字 | 180～240 字 | 30 字 | 24 | 4 | 3,600～4,500 tok |
| 运维/产品手册 | 1,000～1,600 字 | 200～280 字 | 40 字 | 20 | 4 | 4,000～5,200 tok |
| API 接口文档 | 600～1,000 字 | 150～220 字 | 20 字 | 20 | 5 | 3,000～4,200 tok |
| 公司制度/SOP | 900～1,400 字 | 180～250 字 | 30 字 | 24 | 4 | 3,500～4,800 tok |
| 会议纪要 | 700～1,100 字 | 160～220 字 | 30 字 | 18 | 4 | 2,800～3,800 tok |
| 客服 FAQ 库 | 单组问答对 | 问题变体句 | 0 字 | 15 | 6 | 1,500～2,600 tok |

从表里也能看出一个实用规律：FAQ 库其实不需要机械切字数，直接把“标准问 + 完整答 + 关联链接”当父块，把用户可能问出的多种同义表达当子块，召回准确度比硬切正文高得多。

### 3.2 按标题结构切分优于定长

很多人做父块时还是直接套一个 `RecursiveCharacterTextSplitter(chunk_size=1200)`，结果一个代码块或者一张参数表被腰斩成两半。更好的策略是**先按 Markdown 标题或章节点结构切父块，超长章节再二级切分，过短小节则向后合并**。

另外，切子块时还有一个极大提升召回率的小技巧：**给每个子块头部注入父块的标题路径前缀**，例如 `【合同 > 违约责任 > 12.3 延迟交付】`。否则正文里如果只写“乙方应于三日内补正”，脱离标题后向量模型根本不知道“乙方”针对的是哪项义务。

## 四、索引构建与双写一致性的工程实现

### 4.1 确定性主键避免重复灌库

在真实系统里，文档会不断修订重传。如果 `parent_id` 和 `child_id` 用随机 UUID 生成，同一份合同传了三遍，向量库里就会静悄悄躺着三套几乎一模一样的子块。在线检索时 Top-10 可能全被同一条条款占满，把其他有效文档挤出去。

下面这段代码展示我在线上使用的双层切分与确定性哈希 ID 生成逻辑，所有 ID 都由 `doc_id`、`version` 和结构序号推导出来，保证天然幂等。

```python
import hashlib
from langchain_core.documents import Document

hid = lambda *s: hashlib.sha256("|".join(s).encode()).hexdigest()[:24]

def build_pc(doc_id, ver, md, h_split, c_split):
    ps, chs = [], []
    for i, p in enumerate(h_split.split_text(md)):
        pid = hid(doc_id, ver, f"p{i}")
        path = " > ".join(p.metadata.values()) or doc_id
        ps.append({"parent_id": pid, "doc_id": doc_id, "path": path, "text": p.page_content})
        for j, t in enumerate(c_split.split_text(p.page_content)):
            m = {"parent_id": pid, "child_id": hid(pid, f"c{j}")}
            chs.append(Document(page_content=f"【{path}】\n{t}", metadata=m))
    return ps, chs
```

注意给子块注入 `【{path}】` 的细节：这行前缀只影响子块用于 Embedding 和检索的文本，而父表里存的依然是纯净原始章节 `p.page_content`，不会在最终送给大模型时产生多余的重复标签。

### 4.2 双写失败与孤儿块清理策略

引入父子双层存储后，最容易被忽略的运维坑就是**一致性漂移**。向量库和 DocStore 通常不是同一个存储引擎，无法走单一数据库事务。如果写入父表成功、写向量库失败，或者删文档时删了父表却漏删了向量，线上很快就会出现“查到子块却回填为空”的孤儿块。

我采用的做法是：**在关系型数据库里保存父文档权威状态与版本号，先写父表（状态置为 `staging`），再写向量库，全部成功后原子切换 `is_active=true` 并异步清理旧版本**。

```sql
CREATE TABLE rag_parent_docs (
    parent_id    CHAR(24)     PRIMARY KEY,
    doc_id       VARCHAR(64)  NOT NULL,
    version      VARCHAR(32)  NOT NULL,
    heading_path VARCHAR(256) NOT NULL,
    token_count  INT          NOT NULL,
    content      TEXT         NOT NULL,
    is_active    BOOLEAN      NOT NULL DEFAULT FALSE,
    updated_at   TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_rag_parent_active ON rag_parent_docs (doc_id, is_active);
```

对应到应用层的发布与清理函数，关键在于“先就绪、再切流、最后删旧”，即使中间任意一步挂掉，线上查询依然只命中旧的完整版本，不会返回空父块。

```python
def commit_version(db, vs, doc_id: str, ver: str, parents: list, children: list):
    # 1. 先批量写入父块，标记为未激活
    db.upsert_parents(parents, is_active=False)
    # 2. 写入向量库（使用确定性 child_id 幂等覆盖）
    ids = [c.metadata["child_id"] for c in children]
    vs.add_documents(children, ids=ids)
    # 3. 原子切换版本可见性，并读取需清理的旧版本 ID
    stale_pids = db.activate_version_and_list_stale(doc_id, ver)
    # 4. 清理旧版本向量与父记录，消除孤儿块
    if stale_pids:
        vs.delete(filter={"parent_id": {"$in": stale_pids}})
        db.delete_parents(stale_pids)
```

这套四步流程跑上线后，就算 Embedding 接口在步骤 2 抖动超时，线上用户也丝毫不受影响，重试任务只需要重跑一次即可覆盖补齐，彻底告别了“半新半旧、回填空字符串”的脏状态。

## 五、召回聚合、去重排序与令牌预算控制

### 5.1 多子块命中同一父块怎么打分

子块召回回来后，绝不能简单地“谁先出现就取谁的父块”。举个反例：一篇 1,800 字的综述章节切成了 8 个子块，其中 4 个子块都弱相关拿了 0.61 分；而另一条真正解答问题的短条款只有 1 个子块命中了 0.88 分。

如果用简单的 `sum` 求和，长章节靠“人多势众”反而把 0.88 分的核心条款挤下去了；反过来如果只取 `max`，又浪费了“多处同时命中说明相关性更稳”的信号。下面这张对比表总结了我实测过的五种聚合策略。

| 聚合打分策略 | 计算公式思路 | 精确度表现 | 长文档刷榜风险 | 适用场景 |
| --- | --- | --- | --- | --- |
| `Max-only` | 仅取父块下最高子块分 | 高 | 无 | 精确定点条款查询 |
| `Mean` | 所有命中子块取平均 | 中 | 低（可能惩罚长文） | 主题高度均一文档 |
| `Sum` | 所有命中子块直接相加 | 偏低 | 极高（严禁直接用） | 不推荐线上使用 |
| `Max + log` | `max + α * log1p(hits - 1)` | 最高（均衡） | 低（边际递减） | 通用企业 RAG 首选 |
| `RRF-Parent` | 按子块倒数排名融合 | 较高 | 中 | 多路向量+BM25 融合 |

线上我默认采用 **`Max + log`**，把系数 `α` 设为 `0.04`。这样同一父块命中 2 个子块只微弱加 0.028 分，命中 5 个子块最多加 0.064 分，既照顾了证据密度，又绝不会让弱相关长章节反超强相关核心条款。

### 5.2 相邻父块合并与长度裁剪

回填父块后还有两道护栏必须加上：第一是**去重与相邻合并**，防止重复内容占满上下文；第二是**严格的 Token 总预算控制**，防止 5 个超长父块拼在一起直接突破模型的上下文舒适区或拉高延迟。

```python
import math
from collections import defaultdict

def aggregate_parents(hits, fetch_fn, max_p=5, budget=4500, alpha=0.04):
    grp = defaultdict(list)
    for d, s in hits:
        grp[d.metadata["parent_id"]].append(s)
    ranked = sorted(
        ((pid, max(ss) + alpha * math.log1p(len(ss) - 1), len(ss)) for pid, ss in grp.items()),
        key=lambda x: x[1], reverse=True,
    )
    pmap = fetch_fn([x[0] for x in ranked[: max_p * 2]])
    out, used = [], 0
    for pid, sc, n in ranked:
        p = pmap.get(pid)
        if not p or used + p["token_count"] > budget:
            continue
        out.append({**p, "score": round(sc, 4), "child_hits": n})
        used += p["token_count"]
        if len(out) >= max_p:
            break
    return out
```

注意代码里 `fetch_fn` 一次多取了 `max_parents * 2` 个候选父块。这样做是为了避免排第 2 的父块特别长、放进预算后直接触发跳过时，手里没有顺位候选可补位。

为了让不同业务线不用改代码就能热调参数，我把整套检索聚合开关统一收口到了配置文件里：

```yaml
retriever:
  child_top_k: 24
  hybrid_weights: { dense: 0.65, bm25: 0.35 }
  score_agg: max_plus_log
  hit_bonus_alpha: 0.04
  max_parents: 5
  parent_token_budget: 4500
  min_child_score: 0.52
  rerank_enabled: true
  docstore_cache_ttl_sec: 86400
```

同时在线上日志里记录每次“子块收拢为父块”的折叠 trace，遇到用户反馈答偏时，打开这条日志三秒钟就能看清到底是子块没召回、聚合被挤掉，还是被 Token 预算截断了。

```json
{
  "trace_id": "qa_55f9e2c1",
  "query": "延迟交付超15天能否单方解除合同",
  "child_hits": 24,
  "unique_parents": 9,
  "selected_parents": [
    { "parent_id": "9a1c8f...", "path": "12.3 延迟交付", "hits": 3, "score": 0.9041, "tokens": 920 },
    { "parent_id": "4e7b10...", "path": "14.1 不可抗力", "hits": 1, "score": 0.7812, "tokens": 680 }
  ],
  "total_tokens": 3420,
  "docstore_ms": 14
}
```

看到 `12.3 延迟交付` 和 `14.1 不可抗力` 同时被完整回填进来、总耗时只有 14 毫秒，大模型最终给出的回答自然既点出了解除权，也补齐了免责例外前提。

## 六、父文档存储选型与缓存加速实践

### 6.1 单机内存到分布式存储迁移

很多团队跑通第一个 Demo 时，会顺手用 LangChain 自带的 `InMemoryByteStore` 存父文档。本地验证很香，但只要一上多副本 Kubernetes 部署，或者服务重启一次，所有父块瞬间消失，只剩向量库里孤零零的子块在空转。

下面是我对六种常见 DocStore 后端的工程选型对比，基本按“小团队快速起步 → 生产高可用”排列：

| 存储方案 | 持久化与重启 | 多副本共享 | P99 回填耗时 | 单块大小上限 | 运维成本与建议 |
| --- | --- | --- | --- | --- | --- |
| `InMemoryByteStore` | 否（重启丢） | 否 | <1 ms | 受内存限制 | 仅限本地单测 |
| `LocalFileStore` | 是 | 需挂载 NAS | 8～25 ms | 基本无 | 小规模单机可用 |
| Redis (`String/Hash`) | AOF/RDB | 是 | 2～5 ms | 建议 <64 KB | 适合热数据加速层 |
| PostgreSQL | 强一致 | 是 | 6～18 ms | 极高（TOAST） | 生产权威存储首选 |
| MongoDB | 强一致 | 是 | 8～22 ms | 16 MB | 文档结构多变可选 |
| Elasticsearch | 是 | 是 | 12～35 ms | 较大 | 已用 ES 混合检索可复用 |

最终我采用的是最稳妥的组合架构：**PostgreSQL 作权威事实源，Redis 作热父块只读缓存**。每次批量 `mget` 查 Redis，未命中的少部分 ID 再回源 PG 批量补查并异步回填缓存，TTL 设 24 小时。

### 6.2 冷热分层缓存与批量回填

在上线后的压测里，高频被问到的制度与核心手册往往集中在不到 15% 的父块上，Redis 缓存命中率稳稳停在 **88% 以上**。而且一定要注意使用 `MGET` 批量拉取，不要写 `for pid in pids: redis.get(pid)`，避免网络 RTT 随父块数量线性叠加。

平时巡检 Redis 和数据库一致性时，我常跑两段短脚本，一段看缓存命中与大 Key，一段在 PostgreSQL 里核对父块 Token 分布和未清理的旧版本堆积。

```bash
# 检查 Redis 父块缓存键数量、平均大小与 TTL 抽样
redis-cli --scan --pattern "rag:p:*" | head -n 5 | while read k; do
  echo "$k len=$(redis-cli STRLEN "$k") ttl=$(redis-cli TTL "$k")"
done
# 快速查看父块缓存整体命中率
redis-cli INFO stats | grep -E "keyspace_hits|keyspace_misses"
```

```sql
-- 统计活跃父块 Token 分位数，及时发现异常超长章节
SELECT
  COUNT(*) AS active_parents,
  PERCENTILE_CONT(0.50) WITHIN GROUP (ORDER BY token_count) AS p50_tok,
  PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY token_count) AS p95_tok,
  PERCENTILE_CONT(0.99) WITHIN GROUP (ORDER BY token_count) AS p99_tok,
  MAX(token_count) AS max_tok
FROM rag_parent_docs
WHERE is_active = TRUE;
```

如果哪天看到 `p99_tok` 突然冒到 3,000 以上，八成是某份 PDF 或 Word 转换时漏掉了二级标题，导致整篇文档被当成了一个巨大父块，赶紧修解析规则而不是硬扩模型窗口。

## 七、离线评测数据与六个高频踩坑复盘

### 7.1 评测集收益与成本账本

为了量化父子文档检索到底值不值得多加一套表和维护成本，我用业务团队手工标注的 260 道真实问题（覆盖合同、运维手册、SOP 三类场景）做了五组对照实验，统一使用同一 Embedding 与生成模型。

```text
平铺切片 vs 父子回填 检索窗口示意
平铺 300字 : [条款前段] | [命中句] | [例外条款被切丢!] -> 答复残缺
父子回填   : 检索命中 [命中句(240字)] -> 回填整节 [前段+命中+例外(1100字)] -> 答复完整
```

| 方案对比 | Recall@10 | 上下文完整率 | 答案准确率 | 忠实度 | 平均 Prompt tok | P95 检索耗时 |
| --- | --- | --- | --- | --- | --- | --- |
| 平铺 300 字 | 89.2% | 58.5% | 64.2% | 83.1% | 1,680 | 112 ms |
| 平铺 1,000 字 | 76.4% | 84.0% | 71.9% | 85.4% | 4,150 | 118 ms |
| 平铺 300 + 前后扩窗 | 88.6% | 78.3% | 79.6% | 86.2% | 2,940 | 124 ms |
| 父子文档（1200/240） | 90.8% | 91.5% | 88.1% | 91.8% | 3,620 | 139 ms |
| 父子 + 重排（BGE） | 92.4% | 93.2% | 91.2% | 93.6% | 3,480 | 246 ms |

这组数字很好地解释了工程取舍：**纯靠把单层切片调大（1,000 字）反而会让 Recall@10 暴跌 12.8 个百分点**；而父子文档方案在几乎不增加检索延迟（仅多 27 ms）的前提下，把上下文完整率从 58.5% 拉到了 91.5%，答案准确率直接跳升近 24 个百分点。

如果对响应延迟不是极致敏感（允许再多 100 ms），在父块回填后叠加一层 Reranker 重排，还能把平均 Prompt Token 略微压下来一点，同时把准确率稳稳推过 91%。

### 7.2 六个高频坑与避坑方案

汇总上线以来真正踩过或者在评审里拦截掉的六个高频坑，建议接入前对照排雷：

| 编号 | 高频坑现象 | 触发原因 | 避坑方案 |
| --- | --- | --- | --- |
| 1 | 回填父块突然大面积返回空 | 删文档或重传只改了向量库，没同步维护父表 | PG 状态机“先写父表→再写向量→切换激活→删旧” |
| 2 | 上下文动辄炸掉模型窗口 | 源文档缺少标题层级，生成了上万字的巨型父块 | 强制二次切分上限（如 ≤1,600 字）并加 Token 预算 |
| 3 | 长章节霸占 Top-5 挤掉短条款 | 使用 `sum` 简单累加子块分数 | 改用 `max + 0.04 * log1p(hits - 1)` 边际递减加权 |
| 4 | 重复上传导致召回全是同条款 | 用随机 UUID 当 `parent_id` / `child_id` | 基于 `sha256(doc_id|ver|idx)` 确定性生成主键 |
| 5 | 重启或扩容后全部“失忆” | 生产环境误用了 `InMemoryByteStore` | 切换 PG 权威存储 + Redis 只读缓存层 |
| 6 | 跨条款指代依旧答错 | 子块没带章节标题前缀，失去归属上下文 | 给子块嵌入文本注入 `【h1 > h2 > h3】` 路径头 |

## 八、上线前检查清单与进阶演进路线

### 8.1 上线前检查清单逐项核对

准备把父子文档检索推上生产前，逐项勾选确认这 8 个硬指标：

- [ ] DocStore 已迁移至持久化分布式存储（PG/MongoDB/Redis），彻底移除 `InMemoryByteStore`。
- [ ] `parent_id` 与 `child_id` 均为确定性哈希生成，重传同一版本文档验证无重复向量。
- [ ] 已按语料特征设置父子切分基线（默认推荐 4:1～6:1），且父块有硬上限（如 ≤1,600 字）。
- [ ] 子块向量文本已注入标题路径前缀，且不会重复污染回填给大模型的父块原文。
- [ ] 双写流程已实现“未激活写入→向量落库→原子切流→清理旧版”，模拟中途失败无孤儿块。
- [ ] 聚合函数已启用去重、边际递减打分和 Token 总预算（如 4,500 tokens）三重控制。
- [ ] Redis/DocStore 回填使用批量 `MGET`，并记录 `docstore_ms` 与 `orphan_hit_count` 告警。
- [ ] 已在 ≥100 道真实问题评测集上完成平铺与父子对照，确认召回与完整率双升。

### 8.2 三层树形索引与进阶演进

当知识库规模继续膨胀到十万份级、而且越来越多用户开始提“总结整份方案亮点”“对比三个季度的指标变化”这类宏观问题时，单纯的两层父子结构可能还不够用。届时可以在父块之上再抽象一层“文档/大章摘要节点”，形成“摘要 → 父块 → 子块”的三层树形检索。

但千万别一上来就堆满复杂架构。对于 80% 的企业问答系统来说，老老实实把两层父子文档的标题切分、确定性双写、去重打分和 Token 预算做好，就已经能拿到绝大多数的准确率红利。
