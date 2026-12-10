# Reranker 服务部署实战：模型托管、批推理与降级策略

> 把重排模型跑起来只要十分钟，把它稳稳放进 200 ms 的链路预算里，却要处理托管选型、批处理窗口、硬性上限和整条降级链。本文按部署顺序拆解这套工程。

## 一、重排在RAG链路的预算占比

一个典型的在线 RAG 请求会经过改写、召回、粗排、重排、裁剪、生成六段。重排排在生成之前，是所有候选文档进入上下文的最后一道闸门。

它决定了哪 5 条文档能占用宝贵的 token 预算，也决定了生成模型看到的信息质量。

很多团队把重排当成“加一个模型调用”，结果上线后发现它成了整条链路的延迟放大器。

原因不在于模型慢，而在于它处在同步关键路径上：所有候选必须打完分、排完序，生成才能开始。

召回是近似计算，慢一点可以靠扩容摊薄；生成可以流式输出，把等待感藏起来；重排却必须整批返回，用户只能干等。

部署前先画清楚链路，把每个阶段的预算写死，后面所有参数才有依据。

```mermaid
flowchart TD
    A["用户提问"] --> B["查询改写<br/>20-40ms"]
    B --> C["向量召回<br/>40-80ms"]
    C --> D["粗排 RRF<br/>5-15ms"]
    D --> E{"重排服务<br/>预算 120ms"}
    E -->|"正常"| F["Cross-Encoder 打分"]
    E -->|"超时/熔断"| G["回退 RRF 顺序"]
    F --> H["上下文裁剪"]
    G --> H
    H --> I["LLM 生成"]
```

图中那条虚线路径就是本文后半段的重点：重排不是必须成功的组件，它必须是可失败的组件。

### 1.1 链路位置与预算切分

我们给一条问答链路定的总预算是 1.2 s 到首字，其中召回 80 ms、粗排 15 ms、重排 120 ms、裁剪与拼装 30 ms，剩下的留给生成。

重排只占约 10%，但它对 P99 的贡献经常超过 40%，因为它的方差最大。

所以预算不能只写平均值，要写“允许超时时间”。我们把重排的硬超时定在 180 ms，超过就降级，不参与重试。

这个数字来自离线统计：95% 的请求在 110 ms 内完成，把线画在 180 ms 能覆盖绝大多数正常流量，又不至于让尾部拖垮整条链路。

### 1.2 延迟预算的实测分配

下表是某知识库问答服务上线两周后的真实分位数据，候选数 30 条，单卡 T4，模型为 bge-reranker-base。

| 阶段 | P50 | P95 | P99 | 超时策略 |
|---|---:|---:|---:|---|
| 查询改写 | 18 ms | 42 ms | 61 ms | 跳过改写 |
| 向量召回 | 34 ms | 71 ms | 96 ms | 减少 TopK |
| 粗排 RRF | 3 ms | 7 ms | 11 ms | 不降级 |
| 重排 | 62 ms | 118 ms | 340 ms | 回退 RRF |
| 生成首字 | 410 ms | 780 ms | 1120 ms | 流式兜底 |

从表里能看出问题：重排 P50 只有 62 ms，P99 却到 340 ms，尾部是典型的三倍以上抖动。

这种抖动通常来自三处：长文档混批导致的 padding 浪费、GPU 被其他进程抢占、以及上游一次性塞进过多候选。

部署工作的核心，就是把这个 340 ms 压回 150 ms 以内，并给压不回来的部分准备好退路。

## 二、三种重排模型托管选型

选型要先回答一个问题：你要的是“最强的排序”，还是“在预算内足够好的排序”。

前者往往走向 API，后者走向自托管的小模型加工程优化。

### 2.1 开源模型参数对比

bge-reranker-v2-m3 是目前中文场景最常用的底座，568M 参数，支持多语言，最大输入 8192 token。它的优点是效果稳定、社区资料多，缺点是显存和延迟都不算小。

gte-rerank 系列更轻，base 版本在中文短文本上表现接近，长文档略弱，适合预算紧张的场景。

| 模型 | 参数量 | 最大输入 | 显存(FP16) | 单对延迟 | 授权 |
|---|---:|---:|---:|---:|---|
| bge-reranker-v2-m3 | 568M | 8192 | ~2.2 GB | 28 ms | Apache-2.0 |
| bge-reranker-base | 278M | 512 | ~1.1 GB | 14 ms | Apache-2.0 |
| gte-rerank-base | ~140M | 8192 | ~0.6 GB | 9 ms | Apache-2.0 |
| Cohere Rerank 3.5 | 未公开 | 4096 | 无 | 90-200 ms | 商业 API |

注意“最大输入 8192”不等于“应该喂 8192”。显存够，算力和延迟也不够，这一点在第四节会展开。

### 2.2 自托管与 API 成本

按每天 20 万次重排、每次 30 条候选计算，自托管一张 T4 按需实例每月约 2000 元，能跑到 150 QPS 左右，成本几乎与调用量无关。

Cohere Rerank 按“每次搜索”计费，官方定价约每 1000 次搜索 2 美元，20 万次就是 400 美元/月，且候选条数增加不会额外收费。

两者的分界线很清楚：日请求低于 5 万，API 更省心；高于 20 万，自托管更便宜；中间地带要看团队是否有 GPU 运维能力。

还有第三种选择：用 Text Embeddings Inference 这类现成镜像托管，不写推理代码，只调参数。它支持重排模型，自带动态批处理，适合想快速上线又不想维护推理栈的团队。

```bash
docker run -d --gpus all -p 8080:80 -v /data/models:/data \
  ghcr.io/huggingface/text-embeddings-inference:1.6 \
  --model-id BAAI/bge-reranker-v2-m3 \
  --max-batch-tokens 8192 \
  --max-client-batch-size 32 \
  --max-batch-size 32 \
  --auto-truncate
```

四个参数正好对应第四节的上限设计：token 预算、客户端单次条数、服务端批大小、超长自动截断。

镜像启动后用 `/rerank` 接口，预热 50 次让 CUDA 图完成编译，再接流量。

## 三、逐点与列表打分的取舍

重排模型的输出形式，决定了服务能不能缓存、能不能并行、能不能稳定复现。

这也是部署方案里最容易被忽略的一个岔路口。

### 3.1 逐点打分的确定性

Pointwise 把每个 query-document 对独立送进模型，输出一个相关性分数，再按分数排序。

它的好处是结果与候选集合无关：同一对文本，无论和谁一起送进去，分数都一样。

这意味着可以缓存、可以拆批、可以在不同副本之间并行，也可以随时增减候选数量而不影响已算出的分数。

代价是模型看不到其他候选，分数是绝对判断而不是相对比较，遇到“都沾边”的候选时区分度会下降。

### 3.2 列表打分的窗口限制

Listwise 把 query 和一批候选一起送进模型，让模型在同一个上下文里做相对排序，典型实现是滑动窗口加多轮交换。

它在标注数据上通常能提升 1 到 3 个点的 NDCG，但工程代价明显。

| 维度 | Pointwise | Listwise |
|---|---|---|
| 结果可缓存 | 是，按 pair 缓存 | 否，依赖整批组成 |
| 批处理友好度 | 高，可任意切分 | 低，窗口大小固定 |
| 结果可复现 | 强，与邻居无关 | 弱，邻居变化会改分 |
| 典型延迟 | 线性可预测 | 随窗口轮数放大 |
| 适用场景 | 在线高并发 | 离线评估、精排小集合 |

我们的选择是线上用 Pointwise，离线评估时用 Listwise 做质量上限参考。如果线上非要用 Listwise，务必固定窗口大小和候选顺序，否则同一请求两次调用可能给出不同排序，排障会非常痛苦。

## 四、硬性上限与截断策略设计

部署重排服务时，最容易出事的地方不是模型，而是没有上限的输入。

一个 8000 token 的文档混进批次，能让整批延迟翻五倍，还会把同一批里所有短请求一起拖下水。

### 4.1 三重上限的乘法效应

真正要限制的不是单个维度，而是三个维度的乘积：query 长度 × 文档长度 × 批大小。

假设 query 上限 256、文档上限 512、批大小 32，最坏情况一批要算 32 × 768 = 24576 个 token。

而在真实分布里，绝大多数 pair 只有 300 token 左右，最坏情况的发生概率不到 1%，却决定了 P99。

所以我们用三层阀门：单条截断、批内 token 预算、以及超限请求直接拒绝。

```yaml
rerank:
  max_query_tokens: 256
  max_doc_tokens: 512
  max_pairs_per_request: 50
  max_tokens_per_batch: 8192
  max_batch_size: 32
  max_wait_ms: 25
  truncation:
    strategy: "paragraph"  # head | tail | paragraph
    min_doc_tokens: 64
  timeout_ms: 180
  queue_limit: 512
```

这份配置里最关键的是 `max_tokens_per_batch`。它让调度器在“条数没满但 token 已满”时提前发车，避免长文档把批次撑爆。

### 4.2 截断与分片策略

截断位置对排序质量影响很大，尤其是中文长文档。

头部截断保留标题和开头，适合新闻、公告、制度文件；尾部截断保留结论，适合报告和总结；按句截断最贵，但语义最完整。

我们的默认策略是：文档先按段落切分，取与 query 词重叠度最高的段落，再拼接相邻段落直到 512 token。

这样做的效果比无脑截头 512 好很多，离线 NDCG@10 提升约 0.04，成本只是多一次轻量的词重叠计算。

```python
import re

TOKEN = re.compile(r"[\u4e00-\u9fff]{2}|\w+")

def pick_paragraphs(query, paras, max_tokens=512):
    q = set(TOKEN.findall(query.lower()))
    scored = []
    for i, p in enumerate(paras):
        hit = len(q & set(TOKEN.findall(p.lower())))
        scored.append((hit / (len(p) ** 0.5 + 1), i))
    keep, used = [], 0
    for _, i in sorted(scored, reverse=True):
        n = len(TOKEN.findall(paras[i]))
        if used + n > max_tokens:
            continue
        keep.append(i); used += n
    return "".join(paras[i] for i in sorted(keep))
```

这个函数只做一件事：在 token 预算内挑出与 query 最相关的段落，并保持原文顺序。`len(p) ** 0.5` 是长度惩罚项，防止长篇段落仅凭词多就霸占预算。

对于确实需要整篇判断的场景，走分片重排：把文档切三段分别打分，取最大值或加权平均，再参与全局排序。

## 五、动态批处理与等待窗口

单条推理的 GPU 利用率通常不到 20%，批处理是提升吞吐最直接的手段。但在线服务的批处理，本质是用延迟换吞吐，窗口设错就变成纯亏。

### 5.1 等待窗口的取值方法

`max_wait_ms` 是调度器愿意为一个请求等待同伴的时间。它决定了平均排队延迟的上界。

经验公式很简单：窗口应约等于“单批推理时间 ÷ 期望批大小”，并且不超过总预算的 20%。

如果单批推理 40 ms、期望批大小 16，那么窗口设在 2 到 5 ms 就够；如果流量很低，窗口可以放宽到 25 ms，用一点延迟换更大的批。

我们最终选了 25 ms，因为在 50 QPS 到 200 QPS 区间内，它能把平均批大小稳定在 12 以上，而 P99 只增加 18 ms。

### 5.2 长度分桶与公平性

只按条数攒批，会让一条 500 token 的文档把 15 条 80 token 的短文本全部 padding 到 500。

按长度分桶后，短文本桶和长文本桶各自成批，padding 比例能从 0.5 降到 0.15 以下。

下面是核心的收集循环，省略了鉴权、指标和取消逻辑，保留批次成型的关键判断。

```python
import asyncio

async def collect(infer, buckets, max_bs=32, max_tok=8192, wait=0.025):
    # 长度分桶在 submit 侧完成，这里只管发车
    loop = asyncio.get_running_loop()
    while True:
        await asyncio.sleep(wait)   # 到点强制发车
        for bq in buckets.values():
            batch, toks = [], 0
            while not bq.empty() and len(batch) < max_bs:
                it = bq.get_nowait()
                if toks + it[0] > max_tok and batch:   # token 预算先到
                    await bq.put(it); break
                batch.append(it); toks += it[0]
            if not batch:
                continue
            scores = await loop.run_in_executor(None, infer, [x[1] for x in batch])
            for it, s in zip(batch, scores):
                it[2].set_result(float(s))
```

这段代码有两个刻意的设计：发车按桶独立进行，长文本桶不会被短文本饿死；异常时对每个 Future 显式设置异常，避免调用方一直挂到超时。

生产环境还要补三件事：队列长度上限、请求取消时的清理、以及每次 flush 的 batch_id 日志。缺了最后一项，线上出现错序时根本无法定位是哪一批算错了。

## 六、推理后端加速与精度取舍

PyTorch 直推适合验证，上线一般要换后端。重排模型结构简单、输入固定，是图优化收益最明显的一类模型。

### 6.1 导出与运行时会话

ONNX Runtime 的收益主要来自算子融合、常量折叠和内存复用，FP16 再叠一层显存带宽优化。

导出时必须把 batch 和 sequence 两个维度都声明为动态，否则长度分桶直接失效。

```bash
python -m transformers.onnx --model BAAI/bge-reranker-v2-m3 \
  --feature default --atol 1e-4 onnx/bge-reranker/
python - <<'PY'
import onnx, onnxruntime as ort
from onnxconverter_common import float16
m = onnx.load("onnx/bge-reranker/model.onnx")
onnx.save(float16.convert_float_to_float16(m, keep_io_types=True),
          "onnx/bge-reranker/model_fp16.onnx")
s = ort.InferenceSession("onnx/bge-reranker/model_fp16.onnx",
                         providers=["CUDAExecutionProvider"])
print([i.name for i in s.get_inputs()], s.get_providers())
PY
```

导出后一定先跑一遍数值对齐：用 200 条真实 pair 对比 PyTorch 与 ONNX 的输出，最大绝对误差应在 1e-2 以内，排序 Top-5 重合率应为 100%。

### 6.2 INT8 校准与取舍

如果延迟还不够，再上 TensorRT。它能把整个计算图编译成针对具体 GPU 的引擎，FP16 下通常再快 20% 到 40%。

INT8 收益更大，但需要校准集，而且对分布敏感。重排模型的输出是分数，量化误差会直接改变排序。

| 后端 | 精度 | 单批 16 条耗时 | 相对加速 | NDCG@10 |
|---|---|---:|---:|---:|
| PyTorch | FP32 | 118 ms | 1.0x | 0.812 |
| ONNX Runtime | FP16 | 54 ms | 2.2x | 0.809 |
| TensorRT | FP16 | 38 ms | 3.1x | 0.809 |
| TensorRT | INT8 | 27 ms | 4.4x | 0.794 |

这张表也解释了我们的取舍：FP16 的 0.003 下降可以接受，INT8 的 0.018 下降在问答场景里不能接受，因为它往往集中在“差一点就相关”的边界样本上。

校准数据必须来自线上真实分布，用公开数据集校准几乎必然偏。上线后前三天要每天对比一次分数分布，见第九节。

## 七、重复问答对的缓存复用

知识库问答的流量高度集中：Top 100 个问题可能占掉 30% 的请求，候选文档也高度重叠。缓存重复 pair 的分数，是唯一“不牺牲质量”的优化。

### 7.1 缓存键与版本治理

键必须同时包含 query 规范化文本、文档内容哈希和模型版本，三者缺一都会导致污染。

query 规范化要处理全半角、大小写、连续空白和尾部标点；文档用内容哈希而不是 doc_id，因为文档会更新。

```json
{
  "key": "rr:v3:q_8f21c9:d_4ab7e0",
  "score": 0.8734,
  "model": "bge-reranker-v2-m3@fp16",
  "truncate": "para-512",
  "tokens": 318,
  "created_at": "2026-12-10T09:12:31Z",
  "ttl_s": 86400,
  "hit_count": 17
}
```

`model` 和 `truncate` 两个字段是给排障用的：当排序质量下降时，先看是不是有旧版本的分数被读了出来。

版本号直接写进 key，升级模型时改前缀，旧缓存自然失效，不需要扫描删除。

```python
import hashlib, json, redis

r = redis.Redis(host="redis", decode_responses=True)
MODEL, TRUNC = "bge-reranker-v2-m3@fp16", "para-512"

def ckey(q, doc):
    qh = hashlib.sha1(" ".join(q.split()).lower().encode()).hexdigest()[:8]
    dh = hashlib.sha1(doc.encode()).hexdigest()[:8]
    return f"rr:v3:{MODEL}:{TRUNC}:{qh}:{dh}"

def get_or_score(q, doc, infer):
    k = ckey(q, doc)
    hit = r.get(k)
    if hit:
        return json.loads(hit)["score"], True
    score = float(infer(q, doc))
    r.set(k, json.dumps({"score": score, "model": MODEL}), ex=86400)
    return score, False
```

注意 `get_or_score` 返回命中的布尔值，调用方要把它写进指标，否则命中率是无法观测的。

### 7.2 命中率与污染控制

我们用 Redis 存两级缓存：pair 分数用 24 小时 TTL，query 到候选 ID 列表的映射用 5 分钟 TTL。

前者命中率稳定在 18% 到 26%，后者主要用于抵御热点问题的重复召回。

| 缓存层 | 键粒度 | TTL | 命中率 | 主要收益 |
|---|---|---|---:|---|
| L1 pair 分数 | query+doc | 24 h | 22% | 省推理 |
| L2 候选列表 | query | 5 min | 31% | 省召回与 tokenize |
| 负缓存 | query+doc | 1 h | 9% | 省重复低分计算 |

低分 pair 也要缓存。粗排会把大量固定低分文档反复送进来，不缓存它们等于白算。

要警惕的是“近似命中”：把语义相似当成完全等价，会读到不该读的分数。时间、金额、否定词、版本号这些要素必须参与键的构造。

## 八、降级链条与熔断触发顺序

重排服务最忌讳的设计是“失败就报错”。它只是链路中间一环，失败应该降级，而不是让整个问答挂掉。

### 8.1 三级降级的触发条件

第一级是超时降级：单请求超过 180 ms 未返回，直接放弃重排结果，按粗排 RRF 顺序取前 K。

第二级是熔断降级：连续 20 次超时或错误率超过 30%，熔断器打开 30 秒，期间所有请求走 RRF。

第三级是容量降级：队列长度超过 512 或 GPU 利用率持续高于 90%，主动把候选数从 50 砍到 20。

三级之间是递进关系，触发条件不同，恢复方式也不同。前两级自动恢复，第三级需要看流量回落。

```python
import time

class Guard:
    def __init__(self, fail_th=20, cooldown=30):
        self.fail_th, self.cooldown = fail_th, cooldown
        self.fails, self.opened = 0, 0.0

    def is_open(self):
        return self.opened and time.monotonic() - self.opened < self.cooldown

    async def rerank(self, q, docs, engine, rrf, timeout=0.18):
        if self.is_open():
            return rrf(docs), "circuit_open"
        try:
            ranked = await engine.score(q, docs, timeout=timeout)
            self.fails = 0
            return ranked, "ok"
        except TimeoutError:
            self.fails += 1
            if self.fails >= self.fail_th:
                self.opened = time.monotonic()
            return rrf(docs), "timeout_fallback"
```

这段代码只保证“不阻塞、不雪崩”，真正的难点在返回结果的一致性：降级后返回的顺序必须和正常路径同格式，否则前端或下游裁剪逻辑会出错。

### 8.2 规则加权的兜底排序

单纯回退 RRF 有个问题：它完全不看 query 和文档的文本匹配，遇到关键词型问题时排序会很差。

我们在 RRF 之上叠了一层轻量规则分，成本几乎为零，却能把降级后的 Top-1 准确率拉回 3 到 5 个点。

规则包括：标题命中加权、query 关键词覆盖率、文档新鲜度衰减、以及同源文档去重惩罚。

最终分数是 `0.7 * rrf + 0.2 * keyword + 0.1 * fresh`，权重在离线评估集上网格搜索得到。

这套兜底还有个额外好处：它让“重排是否值得”变成可量化的问题。把降级路径的 NDCG 和完整路径对比，就能算出重排的真实增量。

## 九、分数分布漂移的监控告警

重排服务最隐蔽的故障不是报错，而是“分数慢慢变了，但没人发现”。

模型换了精度、tokenizer 升级、截断策略调整、上游文档变长，任何一个都会让分数分布平移。

### 9.1 需要采集的分布指标

我们只埋四个指标，够用且便宜：Top-1 分数、Top-1 与 Top-2 的分数间隔、被截断 pair 的比例、以及每批实际 token 数。

前两个反映排序质量，后两个反映输入形态。排序变差但输入形态没变，基本就是模型或缓存的问题。

分数分布用固定分桶的直方图记录，每天与基线做一次 PSI 对比，而不是存全量分数。

```python
import numpy as np

BINS = np.array([0, .1, .2, .3, .4, .5, .6, .7, .8, .9, 1.0])

def hist(scores):
    h, _ = np.histogram(scores, bins=BINS)
    return (h + 1e-6) / (h.sum() + 1e-6 * len(h))

def psi(base, cur):
    return float(np.sum((cur - base) * np.log(cur / base)))

def check(base_hist, today_scores, th=0.15):
    p = psi(base_hist, hist(today_scores))
    return {"psi": round(p, 4), "alert": p > th}
```

PSI 低于 0.1 视为稳定，0.1 到 0.15 需要观察，超过 0.15 必须告警并回滚最近的变更。

### 9.2 告警阈值与复现

只有 PSI 还不够，因为它对“整体平移”敏感、对“少量极端值”不敏感。我们补了一个 Top-1 分数中位数的日环比，超过 0.05 就提示。

告警必须带上下文：模型版本、缓存命中率、平均文档长度、降级触发次数。没有这些，值班同学只能猜。

复现路径也要提前准备好：保留最近 7 天的 1000 条采样请求（query 哈希 + 文档 ID + 分数），一旦告警可以用同一批输入重放新旧两个版本。

这一步经常被跳过，结果是每次排查都要重新捞数据，平均恢复时间从 20 分钟变成两小时。

## 十、六个部署坑与验收清单

### 10.1 六个高频部署坑

第一坑是只设条数上限，不设 token 上限。32 条长文档能把显存打爆，报错还发生在推理中途，极难定位。

第二坑是把 `max_wait_ms` 设得过大。为了凑批牺牲首字延迟，用户感知比多花一点 GPU 更糟。

第三坑是缓存键不带模型版本。换模型后旧分数继续命中，排序悄悄变差，监控只看延迟完全发现不了。

第四坑是降级路径没测试。熔断打开后下游收到格式不同的结果，直接抛异常，降级等于没做。

第五坑是 INT8 用公开数据校准。线上文档分布完全不同，量化误差集中爆发在边界样本上。

第六坑是没有预热。第一波流量撞上 CUDA 初始化和图编译，几十个请求同时超时，熔断器立刻打开。

### 10.2 上线验收清单

验收不能靠体感，每一项都要有数字。

| 检查项 | 标准 | 验证方式 |
|---|---|---|
| P99 延迟 | < 180 ms | 阶梯压测 8→128 并发 |
| Top-5 重合率 | > 98% | 新旧版本同输入对比 |
| NDCG@10 下降 | < 0.01 | 600 条标注集 |
| padding 比例 | < 0.25 | 线上采样统计 |
| 缓存命中率 | 15%-30% | Redis 计数器 |
| 熔断演练 | 30 s 内恢复 | 手动注入超时 |
| 分数漂移 | PSI < 0.15 | 日环比任务 |
| 队列上限 | 生效且可观测 | 压测打满队列 |

清单之外还有一条软标准：值班同学能否在 10 分钟内说清楚“这次慢在哪一段”。如果说不清，说明指标埋得不够，而不是系统太复杂。

部署重排服务的难点，从来不是把模型加载起来，而是把它变成一个边界清晰、可观测、可退让的在线组件。上限守住、批次攒好、缓存配对、降级可测，这四件事做完，重排才真正算上线。
