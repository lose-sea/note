# LLM 推理 Prefill 与 Decode 分离实战：PD 分离架构与显存调度

> 去年双十一前，我们把 70B 对话模型和长文档总结服务混部在同一个 8×H800 vLLM 集群里，结果早上十点流量刚一上来，TTFT（首字延迟）就从 320ms 飙到了 4.8 秒，正在流式输出的老用户肉眼可见地“一卡一卡”。
> 更扎心的是，监控面板上 GPU 显存占得满满当当，SM 利用率却在 35%～85% 之间剧烈锯齿抖动——不是卡不够多，而是计算密集的 Prefill 和访存密集的 Decode 在抢同一批算力和 KV 显存。
> 这篇文章把我们落地 PD（Prefill-Decode）分离架构的完整实操过程、显存调度建模、实例配比公式、踩过的坑和最终压测对比全部整理出来。

## 一、混部集群的TTFT抖动与显存困局

在传统的单池混部（Colocated）推理集群里，每一张卡或者每一组 TP（张量并行）实例同时承担 Prefill（预填充）和 Decode（解码）两个阶段。流量平稳、输入输出长度都短时，这套模式简单省心。

可一旦业务里同时存在“8K～32K 长 Prompt 摘要”和“低延迟多轮客服对话”，混部集群的脾气就会瞬间变坏。只要同时进来 3 个 16K 上下文的 Prefill 请求，正在做 Decode 的 40 个用户就会立刻被拉长单步耗时。

### 1.1 长短请求互相拖拽的真实场景

我们当时开了 Chunked Prefill（分块预填充），把 `max_num_batched_tokens` 设到了 4096，本以为能平滑抖动。实际压测却发现了一个两难局面：

把 chunk 调小到 1024，Decode 的 TPOT（每输出 Token 延迟）是稳了，可长文档的 TTFT 直接涨了 2.6 倍，业务方投诉“发完问题干瞪眼 5 秒才出第一个字”。

把 chunk 调大到 8192，Prefill 吞吐好看不少，可每隔几百毫秒就插进一次高算力计算，流式吐字出现明显的顿挫感，TPOT P99 突破了 95ms（正常阅读舒适区在 30～50ms 以内）。

### 1.2 为什么要彻底拆开 P 与 D

问题的根源不是调参不够仔细，而是混部架构强行用同一套并行度、同一套批处理节奏去伺候两种物理特性截然相反的负载。

拆成独立的 Prefill 池和 Decode 池后，好处非常直接：Prefill 池可以放心拉高算力利用率、使用更小的 TP 度降低通信开销；Decode 池则可以专心扩充 batch size、优化显存带宽和 KV Cache 复用，互不干扰。

## 二、两阶段计算与显存瓶颈的本质差异

做 PD 分离之前，必须先算清一笔硬件账，否则很容易“为了分离而分离”，结果跨节点传 KV Cache 的网络开销比混部省下来的时间还长。

### 2.1 算力密集与访存密集的物理鸿沟

Prefill 阶段一次性并行处理整段 Prompt（假设长度 `L = 8192`），核心是大规模矩阵-矩阵乘（GEMM）。它的算术强度（FLOPs / Bytes）随序列长度线性攀升，很快撞上 GPU 的 Tensor Core 算力天花板（Compute-bound）。

Decode 阶段每次自回归只生成 1 个新 Token，核心是矩阵-向量乘（GEMV）。模型权重和历史 KV Cache 每次都要从 HBM 搬运一遍，但只算 1 个 Token 的点积，绝大多数时间卡在显存带宽上（Memory-bound）。

下面这张对比表把两个阶段的关键工程差异摆在一起：

| 对比维度 | Prefill 阶段（首字生成） | Decode 阶段（逐字吐出） | 混部冲突后果 |
| :--- | :--- | :--- | :--- |
| 计算特征 | 矩阵乘矩阵（GEMM），算力密集 | 矩阵乘向量（GEMV），访存密集 | 互相抢占 SM 与 HBM 带宽 |
| 核心 SLA 指标 | TTFT（首字延迟） | TPOT / ITL（字间延迟） | Chunk 大小调参顾此失彼 |
| 理想 Batch 规模 | 小～中（受 `max_tokens` 限制） | 尽可能大（摊薄权重读取开销） | Decode 被长 Prefill 抢占槽位 |
| 推荐 TP 并行度 | 较小（如 TP=2/4，少通信） | 适中偏大（聚拢更多 HBM 带宽） | 无法针对阶段独立调优 TP |
| 显存主要压力 | 中间激活值（Activation）瞬时峰值 | 持久化 KV Cache 长期驻留 | 激活值峰值挤占 KV 池触发抢占 |

### 2.2 核算KV体积与传输耗时

判断是否适合上 PD 分离，第一件事是算清楚单条请求的 KV Cache 有多大，以及你的集群互联带宽（NVLink / IB RDMA / RoCE / 万兆 TCP）传一次需要几毫秒。下面这段 Python 脚本可以直接拿去套用自家模型参数：

```python
def estimate_kv(
    num_layers: int,
    num_kv_heads: int,
    head_dim: int,
    seq_len: int,
    dtype_bytes: int = 2,
    bw_gbps: float = 200.0,
) -> dict:
    # 2 represents K and V tensors
    total_bytes = 2 * num_layers * num_kv_heads * head_dim * seq_len * dtype_bytes
    total_mb = total_bytes / (1024 ** 2)
    eff_bw_mbs = (bw_gbps * 1000 / 8) * 0.72 / 1.048576  # 72% 有效带宽估算
    transfer_ms = (total_mb / eff_bw_mbs) * 1000
    return {"seq_len": seq_len, "kv_mb": round(total_mb, 2), "xfer_ms": round(transfer_ms, 2)}

for L in (2048, 4096, 8192, 16384):
    print(estimate_kv(80, 8, 128, L, dtype_bytes=2, bw_gbps=400.0))
```

以 Llama-3-70B 级别（80 层、GQA 8 个 KV 头、head_dim=128、FP16）为例，一条 `4096` token 的请求，KV Cache 约 `1.25GB`。在 400Gbps InfiniBand RDMA 网络（有效吞吐约 34GB/s）下，传输耗时约 `36ms`；如果走普通 25Gbps TCP，传输就要将近 `600ms`，那就完全得不偿失了。

这也解释了为什么 PD 分离**对 GQA/MLA 架构模型极其友好**，而对老式 MHA 大模型或千兆/万兆普通以太网集群，必须先核算 `传输耗时 < 混部节省的 TTFT/TPOT 收益`。

## 三、PD分离整体拓扑与KV传输链路

一套能稳定跑在生产环境的 PD 分离架构，至少包含四个核心组件：**智能路由调度器**、**Prefill 计算池**、**Decode 计算池**和**高速 KV 传输/存储平面**。

### 3.1 PD集群请求生命周期

下面这张流程图展示了一条推理请求从进来到流式返回的全过程：

```mermaid
flowchart LR
    C[客户端请求] --> R[PD智能调度器\n前缀亲和+队列感知]
    R -->|1. 发送Prompt| P[Prefill实例池\nTP=2/4 高算力]
    P -->|2. 计算KV + 首Token| K[KV传输平面\nNVLink/RDMA/NIXL]
    K -->|3. 异步推/拉KV块| D[Decode实例池\nTP=4/8 高带宽]
    P -.->|直吐首个Token\n降低TTFT| C
    D -->|4. 流式输出后续Token| C
```

工程里很容易忽略一个小优化点：图中第 2 步之后，**首个 Token 完全可以由 Prefill 节点计算完成后立刻回传给路由器/客户端**，而不必死等整份 KV Cache 跨节点落盘后再由 Decode 吐出。配合 KV 传输的逐层流水线（Layer-wise Streaming），能把额外传输延迟再压掉一半以上。

### 3.2 传输模式选型对比

在 KV 传输实现上，主流有“Prefill 主动 Push”、“Decode 按需 Pull”以及“共享远端 KV 池（如 Mooncake / LMCache）”。三者在可靠性与延迟上的取舍如下：

| 传输模式 | 典型实现 | 端到端延迟 | 背压控制难度 | 故障影响面 | 推荐场景 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| P2P Push | P 算完直接写入 D 显存 | 最低 | 较难（D 满时易阻塞 P） | 单对实例 | 机内 NVLink 或极低延迟 IB |
| P2P Pull | P 暂存显存，D 就绪后拉取 | 低（多一次握手） | 容易（D 按空闲槽位拉） | 单对实例 | 通用 RDMA 集群（首选稳妥） |
| 共享池中转 | P 写 RDMA 内存/SSD，D 读取 | 中 | 极易（彻底解耦） | 依赖中心池可用性 | 多轮对话/高前缀复用场景 |

我们线上最终选了 **P2P Pull + 本地前缀缓存亲和**的组合。原因很现实：在晚高峰 Decode 池显存逼近 92% 水位时，Push 模式经常把 Prefill 节点卡在发送队列里，导致整条链路雪崩；而 Pull 模式让 Decode 按自己的显存余额节奏拉取，天然自带背压保护。

## 四、跨节点KV传输与显存池化调度

把 P 和 D 拆成两个独立的 Deployment 并不难，真正难啃的骨头是**显存碎片、跨节点传输卡死以及前缀缓存（Prefix Caching）命中率骤降**。

### 4.1 vLLM双角色启动参数

以基于 vLLM 的 KV Connector（如 NIXL / PyNccl / LMCache 连接器）为例，我们在 K8s 中通过环境变量和角色参数把两个池分开拉起。

Prefill 实例侧启动命令重点控制 `kv_role="kv_producer"` 并适度调低冗余显存预留，把更多空间留给高并发瞬时激活值：

```bash
CUDA_VISIBLE_DEVICES=0,1,2,3 vllm serve /models/qwen2.5-72b-fp8 \
  --port 8100 \
  --tensor-parallel-size 4 \
  --gpu-memory-utilization 0.88 \
  --max-model-len 32768 \
  --max-num-batched-tokens 16384 \
  --enable-prefix-caching \
  --kv-transfer-config '{"kv_connector":"NixlConnector","kv_role":"kv_producer","kv_buffer_size":10737418240}'
```

Decode 实例侧则设定 `kv_role="kv_consumer"`，尽量把显存利用率拉高到 `0.94`，并把并发槽位 `max-num-seqs` 放大以喂饱显存带宽：

```bash
CUDA_VISIBLE_DEVICES=4,5,6,7 vllm serve /models/qwen2.5-72b-fp8 \
  --port 8200 \
  --tensor-parallel-size 4 \
  --gpu-memory-utilization 0.94 \
  --max-model-len 32768 \
  --max-num-seqs 256 \
  --kv-transfer-config '{"kv_connector":"NixlConnector","kv_role":"kv_consumer","kv_buffer_size":8589934592}'
```

注意两个池子的 `block_size`、模型权重量化格式（如 FP8）和 KV dtype 必须严格一致。如果 P 节点开了 `kv-cache-dtype fp8` 而 D 节点忘了开，传输校验要么直接拒收，要么出现灾难性的乱码输出。

### 4.2 显存水位与传输缓冲区调度

在 PD 分离架构下，Decode 节点的 KV 显存要同时承载三块占用：**活跃生成请求块**、**待拉取的预分配块（Reserved Slots）**、**Prefix Cache 复用的空闲热块**。

我们曾经踩过一个隐蔽的死锁坑：Decode 节点允许接单时，忘记扣减“已在途传输但尚未完成”的预留显存，结果瞬间涌入 20 条长 Prompt，显存彻底打满，已拉到一半的 KV 块无处安放，旧请求又因为等待新请求释放缓冲而卡住，整个实例直接 Hang 死。

修复办法非常简单粗暴但有效：**严格执行两阶段显存预留**。路由器在向 P 转发前，先向目标 D 申请 `prompt_tokens + reserve_output_tokens` 的逻辑额度；D 端通过原子计数扣减，超时（如 3 秒）未收到传输信号则自动回收，彻底杜绝半开显存泄漏。

### 4.3 K8s 网络与拓扑部署片段

跨机 RDMA 部署时，千万别忘了给 Pod 声明对应的 InfiniBand 资源和主机共享内存 `/dev/shm`（默认 64MB 会在多卡通信时直接报错崩溃）：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: llm-prefill-pool
spec:
  replicas: 4
  template:
    spec:
      containers:
        - name: vllm-prefill
          image: registry.internal/vllm-pd:0.8.5-cu124
          resources:
            limits:
              nvidia.com/gpu: "4"
              rdma/rdma_shared_device_a: "1"
          volumeMounts:
            - { name: dshm, mountPath: /dev/shm }
      volumes:
        - name: dshm
          emptyDir: { medium: Memory, sizeLimit: 16Gi }
```

## 五、P与D实例配比建模与弹性扩缩容

PD 分离上线后，运维问得最多的第一个问题永远是：“我手里一共有 64 张卡，到底该分多少给 Prefill，多少给 Decode？”拍脑袋写 `1:1` 是最容易翻车的做法，因为最佳比例完全取决于业务的**输入输出长度比（Input/Output Ratio）**。

### 5.1 离线配比计算模型

假设单张/单组 Prefill 实例稳态输入吞吐为 `T_p`（tokens/s），单组 Decode 实例稳态输出吞吐为 `T_d`（tokens/s），业务平均输入长度为 `L_in`，平均输出长度为 `L_out`。为了不让任一池子成为木桶短板，理论配比必须满足：

`N_p / N_d ≈ (L_in / T_p) / (L_out / T_d)`

下面这段 Python 工具脚本可以根据压测测得的单实例吞吐，直接算出推荐的 P:D 实例配比及预期瓶颈点：

```python
def solve_pd_ratio(total_instances: int, l_in: float, l_out: float, tp: float, td: float) -> dict:
    # 所需 P 与 D 负载比例
    demand_ratio = (l_in / tp) / (l_out / td)
    n_p = max(1, min(total_instances - 1, round(total_instances * demand_ratio / (1 + demand_ratio))))
    n_d = total_instances - n_p
    cap_p = (n_p * tp) / l_in   # 支撑的 RPS 上限
    cap_d = (n_d * td) / l_out
    return {
        "ratio": f"{n_p}:{n_d}",
        "p_rps_cap": round(cap_p, 2),
        "d_rps_cap": round(cap_d, 2),
        "bottleneck": "Prefill" if cap_p < cap_d else "Decode",
    }

print(solve_pd_ratio(8, l_in=3500, l_out=450, tp=18000, td=2600))
print(solve_pd_ratio(8, l_in=800,  l_out=1200, tp=18000, td=2600))
```

看一眼典型场景的直观差异就明白了：
- **长文档摘要/RAG 场景**（`L_in=3500, L_out=450`）：Prefill 吃掉大量算力，配比往往偏重 `2:1` 甚至 `3:1`。
- **代码生成/深度推理场景**（`L_in=800, L_out=1200`）：输出极长，Decode 显存长期被占满，配比必须反过来，偏向 `1:2` 甚至 `1:3`。

### 5.2 基于双池水位的弹性扩缩策略

如果业务白天做文档问答、晚上做批量报告生成，写死静态配比依然会浪费卡。我们把 P 池和 D 池的 HPA 指标拆开绑定：Prefill 池盯 `queued_prefill_tokens` 和 TTFT P95；Decode 池盯 `kv_cache_usage_ratio` 和 TPOT P95。

同时，我们在集群里保留了 15% 的**弹性角色卡（Swing Nodes）**：当某一池连续 5 分钟处于高水位、另一池利用率低于 40% 时，控制器会自动摘除闲置节点的流量，完成热切换或快速重启拉起为另一角色。切记冷却窗口（Cooldown）至少设到 15 分钟，避免流量毛刺引发频繁震荡。

## 六、路由层调度策略与前缀缓存亲和

PD 分离之后，路由器的智商直接决定整个集群的上限。普通 Nginx 轮询（Round-Robin）在长对话场景下会把同一用户的多轮请求打散到不同 Prefill 节点，导致 Prefix Cache 命中率从 68% 暴跌到不足 15%，白白多算几倍的 Prompt。

### 6.1 前缀亲和与负载路由

我们自己写了一个轻量级 PD-aware Router，核心逻辑很简单：先用系统提示词加首段消息计算前缀哈希（Prefix Hash），在一致性哈希环上找 2 个候选 Prefill 节点，再比对它们的排队 Token 数；如果最亲和节点已经过载，就果断溢出到负载最低的备选节点：

```python
import hashlib

class PDRouter:
    def __init__(self, p_nodes: list[str], d_nodes: list[str]):
        self.p_nodes, self.d_nodes = p_nodes, d_nodes

    def pick_pair(self, prefix: str, p_q: dict, d_kv: dict) -> tuple[str, str]:
        h = int(hashlib.blake2b(prefix.encode(), digest_size=8).hexdigest(), 16)
        primary = self.p_nodes[h % len(self.p_nodes)]
        # 保留前缀亲和，但排队超阈值则主动溢出到最空 Prefill
        p = primary if p_q[primary] < 12000 else min(self.p_nodes, key=p_q.get)
        avail_d = [d for d in self.d_nodes if d_kv[d] < 0.90]
        if not avail_d:
            raise RuntimeError("DECODE_POOL_SATURATED")
        return p, min(avail_d, key=d_kv.get)
```

注意 Decode 端选节点时的策略刚好相反：**Decode 几乎不看前缀哈希，优先挑当前 KV 显存最空、活跃 batch 最均衡的节点**。这样才能避免热点会话把单台 Decode 卡死，同时让所有卡的显存水位整齐划一。

### 6.2 调度监控指标与告警规则

为了第一时间发现 P/D 失衡、KV 传输卡顿或局部热点，我们在 Prometheus 里配置了四条核心告警：

```yaml
groups:
  - name: llm-pd-disagg
    rules:
      - alert: PDKvTransferStall
        expr: histogram_quantile(0.95, rate(vllm_kv_xfer_duration_ms_bucket[2m])) > 180
        for: 3m
        labels: { severity: critical }
      - alert: PDDecodeKvSaturation
        expr: avg(vllm_gpu_cache_usage_perc{role="decode"}) > 0.92
        for: 2m
        labels: { severity: warning }
      - alert: PDPoolImbalance
        expr: abs(avg(vllm_num_requests_waiting{role="prefill"}) - avg(vllm_num_requests_waiting{role="decode"})) > 25
        for: 5m
        labels: { severity: warning }
```

另外，我们在 Router 的 `/health/pd` 接口里暴露了实时的池状态快照，方便值班排查和故障演练时快速核对：

```json
{
  "prefill_pool": {"healthy": 4, "avg_queue_tokens": 3840, "prefix_hit_rate": 0.64},
  "decode_pool": {"healthy": 4, "avg_kv_util": 0.71, "avg_tpot_ms": 26.4},
  "kv_transfer": {"p50_ms": 18.2, "p95_ms": 44.7, "failed_last_5m": 0},
  "fallback_mode": "disabled"
}
```

## 七、压测对比数据与故障降级回退方案

架构改得再漂亮，最终还是要拿同一批卡、同一套真实流量回放说话。我们在 16×H800（双机 400Gbps IB RDMA）上部署 Qwen2.5-72B-FP8，混合回放了“70% 短对话（1K/300）+ 30% 长文档摘要（8K/400）”的真实线上流量。

### 7.1 混部与PD分离压测对比

| 评估指标 | 混部基线（4×TP4, Chunk=4096） | PD 分离（2P×TP4 + 2D×TP4） | 变化幅度 |
| :--- | :--- | :--- | :--- |
| 稳态最大 QPS（满足 SLA） | 11.2 req/s | 16.8 req/s | **+50.0%** |
| TTFT P50 / P99 | 490ms / 2,840ms | 285ms / 860ms | **P99 降 69.7%** |
| TPOT P50 / P99 | 31.2ms / 88.5ms | 24.1ms / 37.8ms | **P99 降 57.3%** |
| Decode 池平均显存利用率 | 79%（频繁触发抢占） | 88%（零抢占） | **更稳且利用率更高** |
| KV 跨节点传输 P95 | - | 46.5ms | 可控（< 6% 总延迟） |

下面是突发 2 倍长 Prompt 脉冲压测时，监控采样的原始摘要日志，对比非常直观：

```text
[BURST_TEST 16xH800, mix=70% 1K/300 + 30% 8K/400, duration=10m]
mode=colocated  qps=14.0  ttft_p99=4620ms  tpot_p99=112.4ms  preemptions=143  sla_ok=false
mode=pd_2p_2d   qps=14.0  ttft_p99=920ms   tpot_p99=41.2ms   preemptions=0    sla_ok=true
mode=pd_2p_2d   qps=16.8  ttft_p99=1080ms  tpot_p99=48.7ms   preemptions=2    sla_ok=true
```

可以看到，真正拉开差距的不是空载或轻载的均值，而是**突发长文档脉冲来袭时的 P99 尾部延迟和零抢占稳定性**。混部集群一撞上脉冲就出现 143 次 KV 抢占重算，越忙越慢；而 PD 分离靠物理隔离直接稳住了阅读体验。

### 7.2 降级与无感回退设计

PD 分离比混部多了一条 KV 网络传输依赖，因此必须设计可靠的降级兜底路径。我们在路由器层内置了三条降级策略：

第一，**超短请求旁路（Bypass）**：当 `prompt_tokens < 256` 且 Prefill 队列繁忙时，路由器可以直接把短请求扔给具备本地独立推理能力的备用混部槽位，避免为了 80ms 的计算付出 20ms 的传输握手。

第二，**传输熔断降级**：如果连续 10 秒内 KV 传输失败率超过 5% 或 P95 超过 250ms（比如某张 IB 网卡丢包抖动），路由器自动将故障节点摘除，并把剩余流量切回预留的 1 组同构混部实例保命。

第三，**重试不重复扣费与幂等**：传输超时发生在首 Token 尚未发给客户端之前时，路由器可安全在另一对 P/D 实例上重试一次；一旦首个 Token 已流出，就绝不盲目重算，直接返回截断错误码给上游处理。

## 八、六个高频坑与上线前检查清单

把 PD 分离从实验室 Demo 推到双十一级别流量承接，我们也交了不少学费。下面这六个高频坑几乎每个首次落地的团队都会踩中至少一半：

| 序号 | 高频坑位 | 线上现象 | 根本原因 | 修复与规避方案 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 网络带宽不足强上分离 | TTFT 不降反升，传输占比超 40% | 仅千兆/万兆普通以太网跑大模型 KV | 上线前用脚本核算传输耗时；无 RDMA/NVLink 慎用 |
| 2 | P/D 量化与块参数不一致 | 传输报错或输出完全乱码 | P 开 FP8 KV / 不同 `block_size`，D 未对齐 | 通过同一 ConfigMap 统一下发模型与 KV 规格 |
| 3 | Decode 预留显存未扣减在途块 | 突发长请求时实例死锁 Hang 住 | 并发准入未计入正在拉取的 KV 缓冲区 | 引入两阶段显存额度预留 + 超时自动回收 |
| 4 | 忽视 Prefix Cache 亲和 | Prefill 算力耗尽，命中率暴跌 | Router 纯轮询打散同一用户多轮对话 | Prefill 侧一致性哈希 + 队列超限溢出 |
| 5 | 静态 `1:1` 配比硬扛流量切换 | 白天 P 排队、晚上 D 显存爆满 | 输入输出长度比随业务时段大幅波动 | 按公式建模配比，结合双池水位与冷却期扩缩 |
| 6 | 容器 `/dev/shm` 与 RDMA 未配置 | 多卡启动崩溃或性能退化到 TCP | 默认 64MB shm 溢出 / 漏挂 InfiniBand 驱动 | 挂载 16Gi 内存盘并校验 `NCCL_DEBUG=INFO` 日志 |

准备把这套 PD 分离架构推上生产前，请照着下面这份**上线前检查清单**逐项复核：

- [ ] **带宽与收益核验**：已用实际模型的 `num_layers/kv_heads/head_dim` 核算 KV 大小，确认目标网络下 P95 传输耗时 ≤ 总 TTFT 预算的 20%。
- [ ] **配置强一致校验**：CI 发布检查已强制锁定 Prefill 与 Decode 池的模型版本、量化格式、`block_size`、`kv-cache-dtype` 完全一致。
- [ ] **背压与死锁演练**：在压测中把 Decode 池显存推到 95%，验证 Pull 模式下 Prefill 不会被阻塞死锁且准入控制能优雅排队或快速返回 429。
- [ ] **首 Token 直吐验证**：抓包确认首个 Token 由 Prefill 直接回传或流水线并行，而非傻等全量 KV 传输完成才开始计时。
- [ ] **短请求与故障降级**：已验证 RDMA 闪断或单节点宕机时，熔断器能在 10 秒内切流到健康节点或兜底混部实例。
- [ ] **前缀缓存命中率验收**：真实多轮会话回放下，检查 Prefill 池 `prefix_hit_rate` 达到基线混部的 90% 以上。
- [ ] **RDMA 通信自检**：检查启动日志确认走的是 `NET/IB` 或 `NVLink` 高速路径，无悄悄回退到 `Socket/TCP` 的告警。
- [ ] **监控面板齐备**：TTFT、TPOT、P/D 各自排队长度、KV 传输延迟分布、抢占次数及 P:D 实际配比均已接入大盘并绑定告警。

PD 分离从来不是“换个启动参数就能白捡 2 倍性能”的银弹，它本质上是用**高速互联带宽和更精细的调度复杂度**，去换取高吞吐场景下极致的 P99 稳定性与显卡利用率。先算清带宽和长度比这笔账，把 Pull 背压和路由亲和做扎实，再放量切流，你才能真正吃透这套架构的红利。
