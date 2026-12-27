# RAG 向量索引量化实战：PQ、SQ8 与内存延迟权衡

> 知识库刚冲过 120 万切片，线上检索容器就在周一早高峰连续 OOM 重启三次。运维把节点内存从 16GB 扩到 32GB 才暂时止血，可财务月底账单直接多出将近一倍——全精度 `FP32` 向量明明只用来做粗排，却吃掉了整个 RAG 集群 78% 的物理内存。

做 RAG 早期大家都爱无脑上全精度 HNSW，毕竟 10 万条切片不到 1GB 内存，延迟漂亮召回也高。一旦文档规模跨过百万甚至千万级，向量索引就会迅速变成集群里最贵的吞金兽，不量化几乎没有办法健康扩张。

这篇文章记录我们在生产环境把 150 万 1024 维 `FP32` 向量压缩降本的完整实战：从内存精算、SQ8 与 PQ 原理取舍、Qdrant 与 Milvus 真实参数配置，到两阶段 `rescore` 挽回召回损失、码本漂移重建和零停机切换验收。

## 一、百万向量内存爆炸：从全精度到量化

很多人估算向量库内存时，只算了“条数 × 维度 × 4 字节”，结果上线后实际占用永远比估算值高出 30%～60%。这部分多出来的开销，主要来自 HNSW 图邻接表、过滤用的 payload 倒排索引，以及操作系统页缓存与段合并时的双份临时内存。

### 1.1 生产集群 OOM 账单复盘

拿我们去年 Q3 刚扩容前的真实账单举例：当时知识库共 150 万条 1024 维中文切片，使用全精度 `FP32` 向量。纯向量本体占用约 5.72GB，加上 HNSW 图结构（`m=16`）约 0.2GB、payload 元数据与副本后，单个主节点常驻内存就吃掉了 11.4GB，双副本直接飙到 23GB 以上。

如果再算上批量建库和段合并（compaction）期间 1.5 倍的峰值内存，16GB 规格的容器根本兜不住。早高峰刚触发一次全量文档同步，RSS 瞬间冲过 cgroup 限制，容器被内核 `OOMKilled`，整条客服问答链路中断了 6 分钟。

为了在后续容量规划里不再拍脑袋，我专门写了一个小脚本，用来按维度、条数、量化方案和图参数精确估算内存水位。

```python
def estimate_mb(n: int, dim: int, mode: str, hnsw_m: int = 16) -> dict:
    raw_bytes = {
        "fp32": dim * 4,
        "fp16": dim * 2,
        "sq8": dim * 1,
        "pq_m64": 64,       # 64 子空间 × 1 byte (nbits=8)
        "pq_m128": 128,
        "bq": dim // 8,     # 1 bit/dim
    }[mode]
    vec_mb = n * raw_bytes / (1024 ** 2)
    graph_mb = n * hnsw_m * 8 / (1024 ** 2)  # 粗略估算邻居指针开销
    peak_mb = (vec_mb + graph_mb) * 1.45     # 留 45% 段合并与 payload 余量
    return {"vec_mb": round(vec_mb, 1), "graph_mb": round(graph_mb, 1), "peak_mb": round(peak_mb, 1)}

for m in ["fp32", "fp16", "sq8", "pq_m128", "pq_m64", "bq"]:
    print(m, estimate_mb(1_500_000, 1024, m))
```

跑完这张表，团队当场达成共识：单靠加内存机器撑下去是无底洞。把 1024 维从 `FP32` 压到 `SQ8` 后，纯向量内存立降 75%；要是压到 `PQ(m=64)`，更是直接从 5.72GB 掉到约 92MB，连一台普通 8GB 节点都能轻松装下数百万向量。

### 1.2 量化本质与误差来源拆解

向量量化的本质其实很简单：**用少量精度损失，换取巨大的存储与带宽收益**。高维语义向量在大多数检索场景里存在明显冗余，决定 Top-10 排序的往往是宏观方向与距离区间，而不是小数点后第六位的细微差别。

但量化一定会引入近似误差，误差主要来自三个地方：一是动态范围截断（例如极少数离群维度拉宽了整体分桶间距）；二是码本分布失配（训练样本和线上新增文档领域偏移）；三是内积计算时的累加漂移。只要理解这三点，后面做参数调优和重排补救就全部有章可循。

## 二、三大主流量化方案核心原理与选型

市面上的向量量化名词五花八门，但在生产 RAG 里真正高频落地、生态成熟且踩坑可控的，其实就是 `SQ8`（标量量化）、`PQ`（乘积量化）和 `BQ`（二值量化）这三类。下面拆开讲各自最适合的战场。

### 2.1 标量量化与精度区间

`SQ8` 的做法非常直观：把每一维的 32 位浮点数线性映射到 1 个字节的 `int8` 或 `uint8`（共 256 个离散桶）。为了防止少数极端异常值把正常区间挤扁，工程上通常会用 `quantile` 分位点裁剪——比如把 `0.99` 之外的值截断到边界，再做均匀量化。

它最大的优点是**几乎不需要复杂训练、增量写入友好、召回损失极小**。在我们多数中文企业知识库上，`SQ8` 不加任何重排也能保住 `95%～98%` 的原始 Recall@10，而且因为数据量缩为四分之一，CPU 缓存命中率大幅提升，查询延迟反而比全精度更快。

### 2.2 PQ 乘积量化与码本训练

当数据规模奔向千万级、或者内存预算卡得极死时，4 倍压缩的 `SQ8` 就不够看了，这时就得请出 `PQ`（Product Quantization）。它把 `D` 维向量切成 `m` 个等长子向量（比如 1024 维切成 64 段，每段 16 维），然后在每个子空间内独立做 K-Means 聚类得到 `2^nbits` 个中心点（常用 `nbits=8`，即 256 个中心点）。

存储时，原本每段 16 个浮点数（64 字节）只需要存 1 个字节的聚类编号即可。如果算成压缩比，`1024×4=4096` 字节直接压成 `64` 字节，压缩比高达 **64 倍**！检索时借助预计算的查询距离查找表（ADC，非对称距离计算），连向量解压都省了。

代价也很明确：一是**必须先有代表性样本训练码本**，冷启动阶段数据少时直接练出来会失真；二是单靠 PQ 初筛的召回率通常会跌到 `80%～88%`，几乎必须搭配过采样和全精度重打分（rescore）一起使用。

### 2.3 Binary 与混合量化对比

`BQ`（Binary Quantization）更激进，直接把每个维度按正负号压成 1 个 bit，1024 维只要 128 字节，距离计算退化成 CPU 原生支持的 `XOR + POPCNT` 位运算，速度快到飞起。不过它对嵌入模型分布非常挑剔：通常要求向量中心化良好、维度 ≥ 1024（如 OpenAI `text-embedding-3-large` 或 `bge-m3` 适配场景），否则单阶段召回会掉得很惨。

| 量化方案 | 1024维单条字节 | 压缩比 | 训练依赖 | 单阶段召回率 | 搭配 Rescore 后 | 典型适用规模 |
| --- | --- | --- | --- | --- | --- | --- |
| `FP32`（基线） | 4096 B | 1× | 无 | 100% | 100% | `< 50 万` 或重金融精排 |
| `FP16` | 2048 B | 2× | 无 | 99.8% | 99.9% | `50 万～150 万` 预算宽裕 |
| `SQ8`（q=0.99） | 1024 B | 4× | 仅分位统计 | 96%～98% | 99.1%～99.6% | `100 万～1,000 万` 首选 |
| `PQ`（m=128） | 128 B | 32× | 强（K-Means） | 85%～90% | 96.5%～98.2% | `1,000 万～5,000 万` |
| `PQ`（m=64） | 64 B | 64× | 强（K-Means） | 78%～84% | 94.0%～96.5% | `5,000 万+` 极度省内存 |
| `BQ`（1-bit） | 128 B | 32× | 无/需中心化 | 72%～86% | 95.5%～97.8% | 大维度（≥1536）超低延迟 |

我的个人选型口诀很干脆：**百万级先无脑上 `SQ8 + rescore`；千万级内存扛不住再评估 `PQ(m=128)` 或 `BQ + 4× oversampling`；永远不要在没有全精度兜底的情况下裸跑激进量化。**

## 三、量化精度与硬件资源全景基准测试

纸上谈兵很容易被理论压缩比忽悠，真正拍板前必须用自己业务领域的真实向量跑一遍基准测试。下面是我用内部技术文档切片做的离线和在线双维度压测记录。

### 3.1 压测语料与评估口径说明

这次测试集取自我们真实的中文客服加研发知识库，共 **100 万条** 1024 维 `bge-m3` 向量，评估查询集为 1,000 条经过人工标注的标准问题。之所以不用公开英文数据集，是因为中文技术文档经常混杂报错码、型号和缩略语，距离分布比英文新闻更“尖锐”，量化掉点往往更明显。

离线侧我们用 FAISS 跑精确基线和各量化索引，对比代码非常精炼，核心就是把训练集与全量集严格拆开，避免数据泄漏美化指标。

```python
import faiss, numpy as np, time

# xb: (1_000_000, 1024) float32 归一化向量; xq: (1000, 1024)
train_idx = np.random.default_rng(42).choice(len(xb), 50_000, replace=False)
xtrain = xb[train_idx]

sq8 = faiss.IndexScalarQuantizer(1024, faiss.ScalarQuantizer.QT_8bit)
sq8.train(xtrain); sq8.add(xb)

quantizer = faiss.IndexFlatIP(1024)
pq = faiss.IndexIVFPQ(quantizer, 1024, 1024, 64, 8, faiss.METRIC_INNER_PRODUCT)
pq.train(xtrain); pq.add(xb)
pq.nprobe = 32

t0 = time.perf_counter()
_, I_pq = pq.search(xq, 10)
print(f"IVFPQ QPS={len(xq)/(time.perf_counter()-t0):.1f}")
```

评估口径固定三个指标：以 `IndexFlatIP` 精确检索结果为金标准算 `Recall@10`，结合人工相关性标算 `MRR@10`，同时记录单线程/并发下的 P99 延迟与常驻内存 RSS。

### 3.2 内存延迟召回率实测数据

在同一台 16 核 32GB 的压测机（AVX-512 指令集开启）上，100 万条 1024 维向量的实测结果如下。每一组都跑了 3 轮预热取稳态值。

| 方案配置 | 内存占用 | P50 延迟 | P99 延迟 | Recall@10 | MRR@10 |
| --- | --- | --- | --- | --- | --- |
| `HNSW FP32`（ef=128） | 4.82 GB | 4.2ms | 11.8ms | 0.992 | 0.871 |
| `HNSW SQ8`（无 rescore） | 1.38 GB | 2.9ms | 8.4ms | 0.964 | 0.848 |
| `HNSW SQ8` + `rescore 2×` | 1.41 GB（磁盘原向量） | 3.7ms | 10.2ms | 0.991 | 0.869 |
| `IVF_PQ(m=64,nprobe=32)` | 0.24 GB | 3.1ms | 9.5ms | 0.826 | 0.742 |
| `IVF_PQ(m=64)` + `rescore 4×` | 0.29 GB（磁盘原向量） | 5.8ms | 17.6ms | 0.958 | 0.843 |
| `HNSW BQ` + `rescore 4×` | 0.31 GB（磁盘原向量） | 2.6ms | 8.9ms | 0.969 | 0.854 |

这组数据里有两个特别反直觉、但实际很有用的结论。第一，`HNSW SQ8` 在内存里跑得比 `FP32` 还快了近 30%——因为单个向量体积降为四分之一，CPU L3 缓存能同时装下更多候选节点，距离计算不再被内存带宽卡死。

第二，`PQ` 加上 `4× oversampling` 和磁盘全精度 `rescore` 后，虽然 P99 从 9.5ms 升到了 17.6ms，但换来了 **94% 的内存节省** 和依然可用的 0.958 召回率。对于后面本来还要跑 80ms 重排模型（Reranker）的 RAG 链路来说，多出来的 8ms 几乎可以忽略不计。

```text
[bench] dataset=cn_kb_1m dim=1024 queries=1000 topk=10 metric=ip
[bench] fp32_hnsw     rss=4.82GB  p50=4.2ms  p99=11.8ms  recall=0.992  mrr=0.871
[bench] sq8_raw       rss=1.38GB  p50=2.9ms  p99=8.4ms   recall=0.964  mrr=0.848
[bench] sq8_rescore2x rss=1.41GB  p50=3.7ms  p99=10.2ms  recall=0.991  mrr=0.869
[bench] pq64_rescore4 rss=0.29GB  p50=5.8ms  p99=17.6ms  recall=0.958  mrr=0.843
[bench] bq_rescore4x  rss=0.31GB  p50=2.6ms  p99=8.9ms   recall=0.969  mrr=0.854
```

看完这份压测输出，决策瞬间变得毫无悬念：只要业务机器有 NVMe SSD 承载原始全精度向量做重打分，就完全没必要把 `FP32` 傻傻常驻在昂贵的内存里。

## 四、两大向量库量化参数配置实战

理解了离线指标，落到线上向量数据库时，各个引擎的配置字段和默认行为差异很大。踩错一个参数（比如忘了把原始向量 `on_disk` 打开，导致内存里反而多存了一份量化副本），内存不降反升的笑话我们在评审会上见过不止一次。

### 4.1 Qdrant 量化配置

Qdrant 开启量化的姿势非常清爽，最关键的避坑点是同时设置 `vectors.on_disk: true` 和 `quantization_config.scalar.always_ram: true`。只有这样配，内存里才只放压缩后的 `int8` 向量，原始 `FP32` 向量乖乖躺在磁盘上供 `rescore` 按需读取。

```json
{
  "vectors": {
    "size": 1024,
    "distance": "Cosine",
    "on_disk": true
  },
  "quantization_config": {
    "scalar": {
      "type": "int8",
      "quantile": 0.99,
      "always_ram": true
    }
  },
  "hnsw_config": {
    "m": 16,
    "ef_construct": 128,
    "on_disk": false
  }
}
```

这里还要留心 `hnsw_config.on_disk`：我刻意保留为 `false`。因为图邻接结构本身不大（150 万条约 200MB），把它锁在内存里能避免检索跳转时触发大量随机磁盘 I/O。线上查询请求里，记得带上 `"quantization": {"rescore": true, "oversampling": 2.0}` 即可触发两阶段重打分。

### 4.2 Milvus 关键参数调优

如果你团队用的是 Milvus，跑大规模 `IVF_PQ` 时最常纠结三个参数：`nlist`、`m` 和 `nprobe`。经验上 `nlist` 取 `4 × sqrt(N)` 到 `8 × sqrt(N)` 之间（100 万条取 `4096` 或 `2048` 都比较稳）；`m` 必须能整除向量维度 `dim`，1024 维常用 `64` 或 `128`；线上 `nprobe` 初始建议设 `nlist` 的 1%～2%。

```yaml
milvus_index:
  collection: kb_chunks_v3
  index_type: IVF_PQ
  metric_type: COSINE
  build_params:
    nlist: 4096
    m: 128            # 必须整除 1024，每段 8 维
    nbits: 8          # 每子空间 256 个聚类中心
  search_params:
    nprobe: 48
    oversample: 3.5   # 初筛拉取 3.5×top_k 再送精排
  mmap:
    enabled: true
    raw_vectors_on_disk: true
```

特别提醒一点：在 Milvus 里给一个刚建好的空集合插第一批数据时，先别急着建 `IVF_PQ` 索引，或者确保至少攒够 `39 × nlist`（或者至少 10 万条以上）有代表性的向量再触发训练。样本太少强行聚类，码本里会出现大量空簇，上线后召回率直接腰斩。

## 五、两阶段重排挽回量化损失实战策略

单独谈量化，永远绕不开“省内存还是保召回”的死结。真正把量化用出花来的工程实践，都离不开下面这条多级漏斗架构：把量化当成低成本粗筛器，让重打分和语义重排负责最终精度。

### 5.1 过采样与全精度重打分

来看我们线上 RAG 检索引擎的实际流水线。一次查询进来，先在纯内存量化索引里一口气捞出 `top_k × oversampling` 个候选 ID，再用这些少量 ID 去 SSD 上批量读取原始 `FP32` 向量重算精确余弦分数，最后把 Top-25 交给 Cross-Encoder 精排输出最终 Top-6。

```mermaid
flowchart LR
    Q[用户查询向量] --> S1[阶段1: SQ8/PQ 粗排\n全内存高速检索]
    S1 -->|Top 80 候选 ID| S2[阶段2: FP32 Rescore\nNVMe 按需读原向量]
    S2 -->|Top 25 候选切片| S3[阶段3: Cross-Encoder\n语义精排 + 业务过滤]
    S3 -->|Top 6 上下文| LLM[大模型生成回答]
```

算一笔 I/O 账就能明白为什么它快：全量 150 万条原向量 5.72GB 读不起，但按 80 个候选 ID 去 NVMe SSD 随机读，每次总共才 `80 × 4KB ≈ 320KB`。哪怕并发 50 QPS，磁盘读带宽也就 16MB/s，现代云盘随便扛。

### 5.2 动态重打分参数取舍

并不是所有查询都需要一样的 `oversampling` 倍数。我们在检索网关里配了简单的分级策略，不同量化档位和延迟要求对应不同的过采样配置，避免为低价值查询浪费磁盘 IOPS。

| 业务场景 | 量化底座 | `oversampling` | 重打分候选数 | 目标 Recall@10 | 实测 P99 增量 |
| --- | --- | --- | --- | --- | --- |
| 精准客服问答 | `SQ8` | `2.0` | `20～40` | `>= 0.985` | `+1.8ms` |
| 研发代码/报错检索 | `SQ8` | `3.0` | `60` | `>= 0.990` | `+2.9ms` |
| 海量文档探索 | `PQ(m=128)` | `4.0` | `80～120` | `>= 0.955` | `+7.4ms` |
| 极速智能补全 | `BQ` | `3.0` | `30` | `>= 0.950` | `+2.1ms` |

这里还有一个很容易忽略的细节：如果你的业务查询自带高选择性的 metadata 过滤（例如按 `tenant_id` 或 `product_line` 过滤后只剩 500 条候选），当过滤后比例小于 1% 时，很多向量库会自动退化为暴力精确扫描，根本用不上量化近似——这时候务必把 `rescore` 关掉，免得白读一遍磁盘。

## 六、码本漂移与冷启动增量更新治理

量化索引不是一劳永逸的静态资产。`SQ8` 的分位点统计和 `PQ` 的 K-Means 码本，都高度依赖训练那一刻的数据分布。随着公司不停接入新产品线、新术语甚至更换微调版 Embedding 模型，早期学出来的码本会慢慢“失焦”。

### 6.1 分布漂移触发重建阈值

去年年底我们上线了一条全新的海外合规文档线，导入 18 万条英文与葡语混合切片后，发现 `PQ` 索引下英文查询的 Recall@10 在两周内从 `0.956` 悄悄跌到了 `0.871`。根本原因就是初始码本几乎全是用中文语料聚出来的，新语种全挤进了边缘的几个簇里。

为了不再后知后觉，我们在元信息库里记录每个分片的向量范数、平均最近邻距离与重建基线，用 SQL 定期检查新批次相对旧码本的分布偏移程度。

```sql
SELECT
  kb_batch,
  count(*) AS chunks,
  round(avg(quant_err)::numeric, 4) AS avg_l2_err,
  round(percentile_cont(0.95) WITHIN GROUP (ORDER BY quant_err)::numeric, 4) AS p95_l2_err,
  round((avg(quant_err) / nullif(max(base_err), 0))::numeric, 2) AS drift_ratio
FROM vector_chunk_audit
WHERE created_at >= now() - interval '7 days'
GROUP BY kb_batch
HAVING avg(quant_err) / nullif(max(base_err), 0) > 1.25
ORDER BY drift_ratio DESC;
```

我们的治理红线定得很明确：只要每周抽样 `quant_err` 相对于基线增长超过 **25%**（即 `drift_ratio > 1.25`），或者离线金标准集的 `Recall@10` 跌超 **2 个百分点**，就自动排期触发码本重训与索引重建。

### 6.2 双写切换零停机重建索引

在线上重建千万级量化索引时，最忌讳原地停服务删旧建新。标准做法是**集合别名（Alias）+ 双写增量追平 + 影子流量比对 + 原子切换**。

```bash
# 1. 在线预热新量化集合 kb_chunks_v4 期间双写增量，完成后做召回抽检
curl -sf "http://qdrant:6333/collections/kb_chunks_v4" | jq '.result.status'

# 2. 原子切换线上别名 kb_chunks_live，零停机零丢查询
curl -sf -X POST "http://qdrant:6333/collections/aliases" \
  -H "Content-Type: application/json" \
  -d '{
    "actions": [
      {"delete_alias": {"alias_name": "kb_chunks_live"}},
      {"create_alias": {"collection_name": "kb_chunks_v4", "alias_name": "kb_chunks_live"}}
    ]
  }'
```

切换后不要立刻删掉 `kb_chunks_v3`。让旧集合保持只读观察 24 小时，确认新集合的 P99 延迟、磁盘 IOPS 和业务端“未找到答案”比例都平稳，再释放旧集合占用的内存和磁盘。

## 七、线上量化集群监控与压测验收脚本

很多团队做完量化上线觉得内存降下来了就万事大吉，直到两个月后业务方反馈“答案变水了”才急忙回溯。把内存水位和召回回归同时盯起来，才能确保省钱不翻车。

### 7.1 内存水位与召回回归监控

我们把关键指标分成资源线和质量线两组，通过 Prometheus 规则文件统一告警，避免只盯 CPU/内存漏掉静默的精度退化。

```json
{
  "alerts": [
    {
      "name": "VectorMemoryHigh",
      "expr": "container_memory_working_set_bytes{pod=~'qdrant-.*'} / container_spec_memory_limit_bytes > 0.80",
      "for": "5m",
      "severity": "warning"
    },
    {
      "name": "QuantRecallRegression",
      "expr": "rag_eval_recall_at_10{mode='quant'} < rag_eval_recall_at_10{mode='exact'} - 0.025",
      "for": "10m",
      "severity": "critical"
    },
    {
      "name": "RescoreDiskIopsSpike",
      "expr": "rate(node_disk_reads_completed_total{device='nvme0n1'}[2m]) > 4500",
      "for": "5m",
      "severity": "warning"
    }
  ]
}
```

这里面最值得配的是第二条 `QuantRecallRegression`。每天凌晨用 200 条黄金问题分别跑一遍精确基线（离线只读或小采样副本）和线上量化别名，差值超过 `0.025` 直接发告警，能最早发现量化参数失效或新语料漂移。

### 7.2 自动化召回对比验收流程

每次调整 `quantile`、`m`、`oversampling` 或者升级嵌入模型版本，合并上线前都必须跑一遍下面这个轻量验收函数，输出 `Recall@10` 和 `MRR@10` 对比报告留档。

```python
def eval_ranking(exact_ids: list[list[int]], quant_ids: list[list[int]], k: int = 10) -> dict:
    recalls, mrrs = [], []
    for gt, pred in zip(exact_ids, quant_ids):
        gt_set = set(gt[:k])
        hit = len(gt_set.intersection(pred[:k]))
        recalls.append(hit / max(len(gt_set), 1))
        rr = 0.0
        for rank, doc_id in enumerate(pred[:k], start=1):
            if doc_id == gt[0]:
                rr = 1.0 / rank
                break
        mrrs.append(rr)
    return {
        "recall_at_k": round(sum(recalls) / len(recalls), 4),
        "mrr_at_k": round(sum(mrrs) / len(mrrs), 4),
    }
```

有了这份脚本，以后再也不用争论“我觉得 `SQ8` 好像没差多少”或者“调高 `nprobe` 感觉变慢了”。一切用真实业务集的数字说话，上线评审五分钟就能过。

## 八、六个高频坑与上线前检查清单

最后把我们踩过、修过、验证过的六个高频坑整理成速查表，连同上线前检查清单一起留给你。

### 8.1 向量量化六个高频坑

| 序号 | 高频坑现象 | 根因定位 | 推荐修复方案 |
| --- | --- | --- | --- |
| 1 | 开启量化后内存不降反升 | 未把原始向量设 `on_disk: true`，双份常驻内存 | 设 `vectors.on_disk=true` + 量化 `always_ram=true` |
| 2 | `PQ` 上线后召回率直接腰斩 | 训练集样本太少或非随机，导致大量空簇 | 至少采样 `39×nlist` 且覆盖全语种/业务域再训练 |
| 3 | 中文报错码检索明显掉点 | 仅用默认 `quantile=1.0`，离群维度压缩了正常区间 | `SQ8` 改用 `quantile=0.99` 裁剪异常值 |
| 4 | 开 `rescore` 后 P99 突然抖动 | 使用普通低 IOPS 云盘，或 `oversampling` 开太大 | 原始向量放本地 NVMe SSD，按场景控制 `2×～4×` |
| 5 | 接入新业务线后召回悄悄下跌 | 码本或分位统计发生分布漂移且未监控 | 监控 `quant_err` 偏移率，`>1.25×` 自动排期重建 |
| 6 | 切换新量化集合导致短暂报错 | 原地删旧建新或硬编码集合名 | 走 Alias 双写追平 + 原子切换，旧集留观 24 小时 |

### 8.2 生产上线前检查清单

- **内存水位精算**：已按“量化向量 + HNSW 图结构 + 1.45× 合并余量”核算容器限制，确保 RSS 低于上限 75%。
- **磁盘配置核对**：已确认原始 `FP32` 向量落 NVMe SSD、量化索引与 HNSW 图常驻内存（除非内存极端受限）。
- **金标准回归达标**：已在至少 500 条真实业务问题上验证，`Recall@10` 相对全精度跌幅 `≤ 2%`。
- **重打分与过滤联动**：已配置分级 `oversampling`，确认高选择性过滤走精确扫描不触发无效磁盘读。
- **漂移监控就位**：已接入 `VectorMemoryHigh`、`QuantRecallRegression` 与磁盘 IOPS 三条核心告警。
- **回滚演练完成**：生产流量通过集合 Alias 访问，旧版集合至少保留 24 小时，一键回切脚本已验证可用。

说到底，向量量化从来不是“越压缩越高级”的炫技题，而是围绕内存预算、磁盘 IOPS、召回底线和运维复杂度找全局最优解。先把 `SQ8 + rescore` 稳稳跑通拿到那 70% 的降本红利，等规模真正逼近千万级再平滑切向 `PQ` 或 `BQ`，你的 RAG 架构每一步都会踩得非常踏实。
