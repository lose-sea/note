# RAG 检索延迟剖析实战：从 900ms 压到 110ms 的全链路拆解

> 上线初期我们的客服 RAG 助手首字响应慢得像拨号上网，光检索链路 P95 就高达 912ms，还没算大模型生成，用户早关掉对话框了。用两周时间做完分段打点、并行召回、索引重调、精排瘦身和分层缓存后，我们把全链路检索 P95 稳稳压到了 108ms，而且 Recall@10 几乎没掉点。

很多团队一遇到 RAG 慢，第一反应就是“是不是向量库性能不行，要不要换集群或加 GPU？”结果钱花了一倍，延迟只降了 60ms。真正把检索拖进一秒俱乐部的，往往是五六个看起来人畜无害的串行小动作叠加在一起。

这篇文章完整复盘我们把日均 42 万次检索请求的在线 RAG 链路从 **912ms 压到 108ms** 的全过程。不讲空洞概念，每一轮优化都给出基线数字、改动代码、取舍理由以及真实召回率变化，方便你直接拿着尺子量自己的系统。

## 一、先拆清楚九百毫秒花在哪里

### 1.1 不要靠猜优化先画耗时瀑布

改造前，大家在群里各执一词：算法同学怀疑 HNSW 搜太慢，后端同学怀疑 Embedding 服务排队，运维同学觉得是跨可用区网络抖动。谁也说服不了谁，直到我们把一次典型的 P95 请求完整剖开。

下面这张图是优化前（912ms）和优化后（108ms）各阶段耗时的直观对比。一眼就能看出来，向量库检索本身只占了不到四分之一，真正吃掉大头的是**串行改写、冷启动精排和多余的网络往返**。

```mermaid
flowchart LR
  subgraph V0["基线 V0: 912ms (P95)"]
    A1[改写 210ms] --> A2[向量化 135ms]
    A2 --> A3[向量召回 148ms]
    A3 --> A4[BM25 89ms]
    A4 --> A5[精排 286ms]
    A5 --> A6[取正文 44ms]
  end
  subgraph V5["终版 V5: 108ms (P95)"]
    B1[缓存/快改写 14ms] --> B2[并行双路召回 36ms]
    B2 --> B3[截断精排 47ms]
    B3 --> B4[投影直出 11ms]
  end
```

看到这张图，整个团队立刻安静了。原来我们之前花大力气想调的向量库，就算做到 0 毫秒，全链路也还是 764ms！

### 1.2 基线阶段各环节真实账本

为了让后面的每一步优化都有据可查，我们先在固定 1,000 条真实线上 Query 集上锁死基线版本 V0，并同步记录离线标注集的 Recall@10。

| 链路阶段 | V0 P50(ms) | V0 P95(ms) | 占 P95 比例 | 主要耗时根因 |
| --- | --- | --- | --- | --- |
| 查询改写（LLM） | 145 | 210 | 23.0% | 所有短问句也无差别调用小模型改写 |
| Query 向量化 | 88 | 135 | 14.8% | PyTorch 默认单条推理且未开启量化 |
| 向量库 Top50 召回 | 92 | 148 | 16.2% | `ef_search` 过大且带未索引过滤字段 |
| BM25 关键词召回 | 54 | 89 | 9.8% | 与向量检索串行执行，全文索引未瘦身 |
| Cross-Encoder 精排 | 192 | 286 | 31.4% | 70 条候选整批重排，输入未按长度截断 |
| 业务库回表取正文 | 26 | 44 | 4.8% | N+1 查询逐条拉 chunk 文本与权限字段 |
| **合计（不含生成）** | **597** | **912** | **100%** | **纯串行瀑布累加** |

这份账本给我们的第一条工程铁律是：**没有阶段级 P95 和 Recall@10 的双锚点基线，任何优化都只是盲人摸象**。

### 1.3 定义清楚延迟预算分配

业务给 RAG 检索阶段的红线是 **P95 ≤ 150ms、Recall@10 下滑不超过 0.8 个百分点**。我们把 150ms 预算拆成几块硬上限：改写与向量化合计 ≤ 35ms、双路并行召回 ≤ 45ms、精排 ≤ 55ms、拼装与网络 ≤ 15ms。有了预算帽，后面每个阶段超支都要当场做取舍。

## 二、全链路打点与真实瓶颈定位

### 2.1 轻量分段计时上下文管理器

不要一上来就折腾庞大的追踪改造。我们在核心检索管道里先放了一个不到 25 行的异步打点器，用 `time.perf_counter()` 记录每个阶段的毫秒数，随请求汇总进一条结构化日志。

```python
import time
from contextlib import contextmanager

class LatencyTracker:
    def __init__(self, trace_id: str):
        self.trace_id = trace_id
        self.spans: dict[str, float] = {}
        self._t0 = time.perf_counter()

    @contextmanager
    def span(self, name: str):
        s = time.perf_counter()
        try:
            yield
        finally:
            self.spans[name] = round((time.perf_counter() - s) * 1000, 2)

    def summary(self, **extra) -> dict:
        total = round((time.perf_counter() - self._t0) * 1000, 2)
        return {"trace_id": self.trace_id, "total_ms": total,
                "spans": self.spans, **extra}
```

这个小工具最大的好处是**开销几乎为零**，却能让你把每一次慢请求精准拆解到具体阶段，甚至能对比“缓存命中”“是否触发改写”“候选集条数”对尾延迟的真实影响。

### 2.2 一条线上慢请求的结构化日志

打点上线半小时，我们就抓到了典型罪魁祸首。下面是一条脱敏后的线上结构化 JSON 日志，能清楚看到 `rewrite` 和 `rerank` 两段是如何联手吃掉 500 多毫秒的。

```json
{
  "trace_id": "tr_9921af07c4",
  "tenant_id": "t_retail_03",
  "query_len": 14,
  "cache_hit": "miss",
  "rewritten": true,
  "candidates_in": 74,
  "total_ms": 904.6,
  "spans": {
    "rewrite": 208.3,
    "embed": 131.5,
    "vec_search": 142.8,
    "bm25_search": 86.1,
    "rerank": 293.7,
    "hydrate": 42.2
  },
  "degraded": false
}
```

这条日志立刻暴露出一个荒唐的事实：用户只问了一句 **14 个字的短问题**（“退货邮费谁出”），系统依然老老实实花了 208ms 调大模型改写，又花了 293ms 去重排 74 个候选段落。

### 2.3 用固定流量回放脚本锁住复现

每次改动前后，我们用同一套脚本并发回放 1,000 条真实脱敏 Query，避免“凭感觉变快了”。

```bash
#!/usr/bin/env bash
set -euo pipefail
TARGET="http://rag-staging.internal/v1/retrieve"
hey -n 1000 -c 16 -m POST \
  -H "Content-Type: application/json" \
  -D ./bench/sample_query.json \
  "$TARGET" | grep -E "Requests/sec|50%|95%|99%|Average"

# 同步提取服务端 JSON 日志里的各阶段 P95
python3 ./bench/summarize_spans.py --log ./bench/latest_spans.jsonl --p 95
```

固定并发度 `c=16` 很关键。低并发看不出推理排队，过高并发又会把连接池饱和误判为算法耗时；选在线上高峰均值的 1.2 倍最能反映真实体感。

## 三、查询改写与向量化推理提速

### 3.1 改写按条件触发跳过短问句

回顾线上日志，我们发现 **71% 的客服提问是单轮独立完整问句**，根本不需要多轮指代消解。给这类问题强行加一次 LLM 改写，不仅白烧 210ms，有时还会把精准的产品型号改写丢掉。

于是我们加了一条极简的改写门控规则：只有同时满足“存在上轮对话历史”且“问句包含代词（它/这个/上述/刚才）或长度 < 6 字”时，才触发轻量改写模型；其余 70%+ 流量直接跳过。单这一步，就把 P95 的 `rewrite` 阶段从 **210ms 削到了 0ms（触发改写支路仍保留在独立预算内）**。

### 3.2 向量推理迁移至量化运行时

基线版本里，Embedding 服务直接用 Python 加载 HuggingFace `SentenceTransformer` 原生 FP32 模型，遇到 16 并发请求时 GIL 和动态 padding 把延迟拉到 135ms。

我们改用 HuggingFace TEI（或 ONNX Runtime + INT8 动态量化），同时把最大序列长度从默认 512 锁死到 `128`（线上 99.4% 的用户 Query 不超过 78 个 token）。

```yaml
services:
  embedder:
    image: ghcr.io/huggingface/text-embeddings-inference:cpu-1.5
    command:
      - --model-id
      - /models/bge-base-zh-v1.5-onnx-int8
      - --max-batch-tokens
      - "2048"
      - --max-client-batch-size
      - "32"
      - --max-concurrent-requests
      - "64"
    environment:
      - OMP_NUM_THREADS=4
      - TOKENIZERS_PARALLELISM=true
```

不要迷信必须上 A100 才快。在这个配置下，4 核 CPU 跑 INT8 量化后的 `bge-base-zh-v1.5`，单条 Query 向量化 P95 直接从 **135ms 降到了 18ms**，向量余弦相似度均值误差小于 0.004，对最终 Recall@10 几乎零影响。

### 3.3 批处理与长度分桶避免长尾拖累

如果你还在用混合了在线 Query 和离线建库文档的同一个 Embedding 实例，立刻把它们拆开。一篇 512 token 的文档 chunk 插进 batch，会把同批里 10 条 16 token 的在线问句全部拖慢 6 倍以上。

物理隔离成 `embed-online`（低延迟优先、小 batch、短 max_len）和 `embed-ingest`（高吞吐优先、大 batch）两个实例后，在线向量化的 P99 抖动瞬间消退了三分之二。

## 四、混合召回并行化与索引调优

### 4.1 向量召回与关键词召回必须并行

基线代码里先 `await vector_search()` 等 148ms，再 `await bm25_search()` 等 89ms，两者明明毫无数据依赖。改成 `asyncio.gather` 并行发起后，召回阶段总耗时直接由“求和”变成“取最大值”。

同时我们顺手消除了最后的回表 N+1 查询：在索引 payload 里冗余存好前端展示必需的 `title`、`snippet`、`doc_url`、`acl_group`，命中后直接投影输出，省掉 44ms 的 Postgres 往返。

```python
import asyncio

async def hybrid_recall(query: str, q_vec: list[float], tenant: str,
                        timeout_s: float = 0.065) -> list[dict]:
    vec_task = asyncio.create_task(
        vec_store.search(q_vec, tenant=tenant, top_k=30, ef=64)
    )
    bm25_task = asyncio.create_task(
        bm25_store.search(query, tenant=tenant, top_k=30)
    )
    done, pending = await asyncio.wait(
        {vec_task, bm25_task}, timeout=timeout_s
    )
    for t in pending:
        t.cancel()  # 任一路超时则优雅降级，保留另一路结果
    results = [t.result() for t in done if not t.exception()]
    return rrf_merge(results, k=60, limit=24)
```

注意这里用 `asyncio.wait(..., timeout=0.065)` 而不是裸 `asyncio.gather`。它的妙处在于：万一 BM25 集群短暂抖动超过 65ms，系统不会陪它干等超时，而是直接用已返回的高质量向量结果先往下跑，把局部故障隔离在毫秒级。

### 4.2 过滤字段索引避免全表扫描

排查向量库 148ms 的根因时，我们发现了一个极其典型的低级错误：所有查询都带了 `tenant_id` 和 `is_active` 过滤条件，但我们**没在过滤字段上建倒排/组合索引**，也没有限制 HNSW 的 `ef_search`。

如果在 PostgreSQL + pgvector 方案里，同样要确保元数据过滤索引和部分索引建对位置，否则过滤后的向量召回会退化成扫描大量无效行。

```sql
-- 仅对生效文档建 HNSW 局部索引，大幅缩小图规模与内存占用
CREATE INDEX CONCURRENTLY idx_chunks_emb_active
  ON kb_chunks USING hnsw (embedding vector_cosine_ops)
  WITH (m = 16, ef_construction = 128)
  WHERE is_active = true;

-- 多租户与权限组合 B-Tree 索引，避免过滤条件回表慢扫
CREATE INDEX CONCURRENTLY idx_chunks_tenant_acl
  ON kb_chunks (tenant_id, acl_group, updated_at DESC)
  WHERE is_active = true;

-- 运行期按延迟预算设置 ef_search（替代默认过大值）
SET hnsw.ef_search = 64;
```

把 `ef_search` 从 200 调到 64 后，向量检索 P95 从 **148ms 压到了 34ms**，而 100 万级切片规模下的 Recall@10 只从 0.914 微降到 0.909，这笔账闭着眼睛都划算。

### 4.3 去掉冗余字段让索引常驻内存

还有个容易忽略的物理细节：向量库性能悬崖通常发生在“图索引放不进 OS PageCache”。把大段正文、历史版本 HTML 放进向量索引的 payload 里，会把真正热乎的 HNSW 图挤到磁盘上。把向量库瘦身到只留向量 + 过滤标签 + 短摘要（< 400 字），换来的是稳定如平线的 30ms 内读盘零缺页。

## 五、精排阶段瘦身与预算式熔断

### 5.1 精排为何吃掉三分之一时间

经过前面的优化，向量+BM25 已经压到了 36ms，但 **Cross-Encoder 精排依然稳坐头号瓶颈**。基线版本里，我们把向量 Top50 和 BM25 Top50 去重后的约 70 条候选全部送进 `bge-reranker-large`，而且每条文档长达 600～900 token，单次请求就要吞下近 5 万个 token！

解决精排慢靠的不是硬扛算力，而是三刀精准瘦身：

- **刀一（剪枝候选数）**：用 RRF 融合分数预先截断，只把 **Top 24** 送入精排（实测 Top24 与 Top70 的最终 Top5 重合率达 96.8%）。
- **刀二（截断输入长度）**：拼成 `[query, title + 前 256 字核心段落]`，把平均输入长度砍掉 62%。
- **刀三（模型降级 + 批量并行）**：把 `large` 换成蒸馏后的 `base`/`mini` 量化版本，并在 8 条/批做微批推理，超过 60ms 硬熔断直接回退 RRF 排序。

### 5.2 带硬超时降级的精排封装

在线系统里精排永远应该是“**锦上添花的加分项，而不是拖垮全局的单点瓶颈**”。我们在代码里给精排加了严格的预算熔断和异常回退。

```python
import asyncio

async def rerank_with_budget(query: str, cands: list[dict],
                             top_n: int = 8, budget_s: float = 0.06) -> list[dict]:
    if len(cands) <= top_n:
        return cands
    pairs = [[query, f"{d['title']} {d['snippet'][:240]}"] for d in cands[:24]]
    try:
        scores = await asyncio.wait_for(
            reranker_client.score_batch(pairs, batch_size=8),
            timeout=budget_s,
        )
        ranked = sorted(zip(cands[:24], scores), key=lambda x: x[1], reverse=True)
        return [doc for doc, _ in ranked[:top_n]]
    except (asyncio.TimeoutError, Exception):
        # 熔断降级：直接返回 RRF 融合顺序，保住 SLA
        metrics.inc("rerank_fallback_total")
        return cands[:top_n]
```

上线这套代码后，精排阶段 P95 从 **286ms 直接掉到 47ms**；即使精排节点偶尔滚动发版或瞬时拥堵，线上用户也只会感知到排位微调，而绝不会遇到整条检索请求超时报错。

### 5.3 每轮优化收益与召回率权衡

下面这张表记录了我们从 V0 一路走到 V5 的每一轮真实实验数据，没有注水，也能看出哪一步投入产出比最高。

| 版本 | 核心改动内容 | P50(ms) | P95(ms) | Recall@10 | 单步收益 |
| --- | --- | --- | --- | --- | --- |
| V0 | 原始基线（全串行） | 597 | 912 | 0.914 | — |
| V1 | 改写门控（跳过 71% 短问句） | 462 | 702 | 0.912 | **-210ms** |
| V2 | ONNX INT8 + max_len=128 向量化 | 390 | 585 | 0.911 | **-117ms** |
| V3 | 并行双路召回 + HNSW/过滤索引 + 去回表 | 246 | 398 | 0.909 | **-187ms** |
| V4 | 候选 70→24 + 截断 240 字 + 精排量化熔断 | 112 | 158 | 0.907 | **-240ms** |
| V5 | L1 精确规范化缓存 + 连接池长连接调优 | **68** | **108** | **0.907** | **-50ms** |

看整张账本会发现一个反直觉的事实：**全链路 Recall@10 只掉了 0.007（0.7 个百分点），但 P95 延迟砍掉了 88.2%**。这背后没有黑魔法，全部来自把浪费掉的无效计算切干净。

## 六、分层缓存设计与热点预热策略

### 6.1 精确规范化缓存优先于语义缓存

很多教程一讲 RAG 缓存就推向量语义缓存，但我们在客服场景实测发现，直接上语义缓存容易出现**“一字之差、答案全错”**的翻车案例——比如“会员 A 退款规则”和“会员 B 退款规则”向量余弦相似度高达 0.96，误命中会造成严重客诉。

所以我们把缓存分成安全可控的两层：

- **L1 进程内 / Redis 精确规范化缓存**：先做去标点、转小写、去停用词归一化，Key 必须强制绑定 `tenant_id + acl_group + index_version`，命中率稳定在 **28%～34%**，耗时仅 **1.5ms**。
- **L2 Embedding 向量缓存**：只缓存 `query_norm -> float32[]` 向量，不缓存最终答案或权限结果；既省掉 18ms 推理，又绝对不会越权泄露文档。

### 6.2 缓存失效靠版本号而不是挨个删

知识库每天都会更新几十上百篇文档。如果你在更新一篇政策时去 Redis 里 `KEYS` 扫描删除所有关联缓存，很快就会把 Redis 主线程堵死。

我们的做法是在缓存 Key 里嵌一个轻量的 `tenant_kb_version`（整数）。文档发生变更时只执行一次 `INCR kb_ver:{tenant_id}`，老缓存自然失活并靠 TTL 回收，完全零扫描、零并发删 Key 竞态。

### 6.3 核心调优参数与生产阈值对比

不同业务规模的参数不能照搬，下表列出我们从基线调到稳态的参数前后对比与选型逻辑。

| 参数项 | 基线默认值 | 生产稳态值 | 调整依据与副作用提示 |
| --- | --- | --- | --- |
| `hnsw.ef_search` | `200` | `64` | 降 68% 延迟，Recall@10 仅降 0.005 |
| `hybrid top_k`（每路） | `50` | `30` | 足够支撑 RRF 融合，减少网络反序列化 |
| 精排候选上限 | `70+` | `24` | 尾部 40 条几乎进不了 Top5 |
| 精排单段字符截断 | `全量 800+` | `240` | 覆盖标题+首段核心信息，砍掉六成 token |
| 精排熔断超时 | `无` | `60ms` | 超时降级 RRF，保住全局 SLA |
| `L1` 缓存 TTL | `无` | `600s` | 配合 `kb_version` 秒级逻辑失效 |
| 单路召回超时 | `2000ms` | `65ms` | 另一路先回直接响应，隔离局部抖动 |

## 七、连接复用与长尾抖动治理

### 7.1 隐藏耗时来自新建网络连接

压到 150ms 以内后，我们偶尔还是能看到 P99 莫名其妙窜到 320ms。抓包才发现，某个工具函数每次检索都在函数体内部 `with httpx.AsyncClient() as client:` 新建客户端，导致每次都要重新做 TCP 三次握手和 TLS 协商。

把所有下游客户端（Embedding、向量库、BM25、Reranker）改成**应用启动时初始化的单例连接池**，并调好 `max_keepalive_connections=64`、`keepalive_expiry=60`，单这一处改动就让 P99 从 320ms 稳稳回落到 176ms。

### 7.2 减少跨区调用与长尾尖峰

把均值压低很容易，把 P99 压平才考验工程细节。我们在最后的抖动治理中只做了两件小事，效果却立竿见影：

- **同可用区亲和部署**：把 RAG 编排服务、Embedding、向量库与 Redis 锁在同一 AZ 内，跨 AZ 网络往返从 2.8ms×4 降到 0.3ms×4，长尾尖峰大幅收敛。
- **监控慢阶段占比告警**：除了看总耗时，我们专门给 `rerank_fallback_total` 占比和各阶段 P95 设了阈值，一旦精排降级率超过 2% 或向量库 P95 超过 60ms，值班群立刻能收到精准定位告警。

### 7.3 演进账本速查

最后把从 V0 到 V5 的排查节奏压缩成一张终端速查账本，方便后续新人接手性能压测时按顺序走一遍。

```text
[V0 -> V1] 砍掉多余决策: 非指代短问句跳过 LLM 改写       (912ms -> 702ms)
[V1 -> V2] 压缩模型算力: ONNX INT8 + max_len=128          (702ms -> 585ms)
[V2 -> V3] 消除串行与扫盘: gather并行 + HNSW过滤索引       (585ms -> 398ms)
[V3 -> V4] 精排预算治理: Top24 + 240字截断 + 60ms熔断      (398ms -> 158ms)
[V4 -> V5] 压平网络与热键: 单例连接池 + 规范化L1缓存        (158ms -> 108ms)
[Recall@10] 0.914 -> 0.907 (仅 -0.007，业务侧无感知)
```

## 八、六个高频坑与上线前检查清单

### 8.1 延迟优化中最容易踩的六个坑

这六个坑都是我们在调优路上真实翻过车的，比“最佳实践”更值得提前记下来。

1. **一慢就怪向量库、盲目扩容**：很多链路里向量检索只占 15%～20%，不先做分段打点直接买更贵的集群，钱花了 P95 纹丝不动。
2. **语义缓存不加租户和阈值护栏**：把相似度 0.92 误当“同一问题”，不仅答非所问，还可能跨租户/跨权限泄露内部知识库内容。
3. **在线 Query 与离线建库共用推理池**：建库时一条长文本 batch 会把同池子里的在线短问句堵出 400ms 长尾抖动，必须物理隔离。
4. **HNSW 带过滤条件却不建元数据索引**：随着文档量突破百万，带租户过滤的向量查询会悄悄退化成慢扫描，延迟随数据量线性恶化。
5. **精排不设长度截断与硬熔断**：偶发一篇超长文档挤进候选集就能拖垮整批推理，没有超时降级 RRF 会把局部拥堵放大成全站超时。
6. **只盯延迟不盯 Recall@10 锚点**：靠把 `top_k` 砍到 5、`ef_search` 砍到 10 虽然数字漂亮，但答准率崩盘很快会被用户投诉打回来。

### 8.2 上线前逐项核对清单

每次准备把新一轮 RAG 性能改动推向生产前，对照下表逐条验收通过再放量灰度。

| 序号 | 检查领域 | 核对内容 | 验收标准 |
| --- | --- | --- | --- |
| 1 | 基准锚点 | 是否同步跑完延迟基准与离线召回集 | 1,000 Query P95 与 Recall@10 双达标 |
| 2 | 分段打点 | 每个核心阶段是否输出独立 span 耗时 | 慢请求能 10 秒内定位具体阶段 |
| 3 | 改写门控 | 无指代短问句是否默认跳过改写 | ≥ 65% 单轮短问句不触发 LLM 改写 |
| 4 | 推理隔离 | 在线 Embedding 与离线建库是否拆分 | 建库期间在线 P99 波动 < 15% |
| 5 | 索引健康 | HNSW 与多租户过滤条件是否均有索引 | 百万切片下向量召回 P95 < 45ms |
| 6 | 并行容错 | 向量与 BM25 是否并行且单路带超时 | 模拟 BM25 故障时仍可在 70ms 内降级返回 |
| 7 | 精排预算 | 候选数、字符截断与 60ms 熔断是否生效 | 模拟精排超时时自动回退 RRF 不报错 |
| 8 | 缓存安全 | 缓存 Key 是否绑定租户、权限与版本号 | 变更文档后秒级失活，零越权命中 |
| 9 | 连接复用 | 下游 HTTP/DB 客户端是否全局长连接单例 | 压测下无频繁 `TIME_WAIT` 或 TLS 建连 |
| 10 | 告警完备 | 精排降级率与分阶段 P95 告警已上线 | 降级率 > 2% 或总 P95 > 150ms 即通知 |

回顾从 912ms 到 108ms 的整个过程，真正起决定作用的其实不是某个神奇的向量数据库，而是一种克制的工程习惯：**先用打点看清每一毫秒的去向，砍掉不需要算的，并行互不依赖的，给可能变慢的套上预算帽，再用版本号缓存稳住热流量**。当你按这个顺序推一遍自己的链路，往往不用多花一分钱机器预算，就能拿到五倍以上的体感提速。
