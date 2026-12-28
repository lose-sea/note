# MoE 稀疏大模型部署实战：专家并行、显存占用与负载均衡

> 很多团队看到“总参数 141B、激活参数仅 22B”就以为单张 80G 卡能轻松放下，真正拉起服务才发现权重、路由缓冲和 KV Cache 把显存吃得干干净净。  
> 更折磨人的是，高峰流量某个意图集中爆发时，少数热门专家把单卡打满，其余卡空转，整机吞吐直接腰斩。  
> 这篇文章复盘我们部署千亿级 MoE 模型的完整踩坑：从显存精算、EP/TP 拓扑切分到 EPLB 动态均衡与压测门禁。

## 一、MoE 稀疏推理到底省在哪

我第一次评估 MoE 模型部署成本时，被“稀疏激活”这个宣传词带偏过。总参数量有 141B，每个 token 只激活 22B，按公式算似乎计算量和访存能砍掉八成。

实际跑起来才发现，稀疏只是把矩阵乘法的 FLOPs 降下来了，并没有凭空少存专家权重。为了应对任意 token 路由到任意专家，8 个专家仍要全部常驻显存，甚至还要预留跨卡通信缓冲。

### 1.1 稀疏激活不等于显存减半

单请求解码阶段通常受显存带宽限制。普通稠密模型每次只读一份 FFN 权重，MoE 虽然只激活 2 个专家，但每次 token 路由目标在不同专家间跳变，频繁拉取碎片化的权重块，实测首 token 延迟未必比同激活量的稠密模型低。

更现实的问题是容量规划。我们实测某 141B MoE 在 BF16 下仅专家与主干权重就占约 282 GB，哪怕加上张量并行切分到 4 张 80G H100，单卡静态显存也到了 75 GB 上下，留给 KV Cache 和路由临时张量的空间已经非常紧张。

从吞吐角度看，MoE 的优势主要体现在预填充阶段和批量并发：多个 token 能同时铺满不同专家，把矩阵乘法吃满。但到了单流解码阶段，专家权重频繁换页读取，带宽效率回落，所以部署时必须同时看 TTFT 与 TPOT 两条曲线，不能只盯峰值 FLOPs。

### 1.2 路由专家与共享专家差异

现在主流 MoE 架构往往会配置 1 到 2 个共享专家以及数十到上百个细粒度路由专家。共享专家每个 token 必走，必须做高并行切分以降低单卡算力延迟；路由专家数量多，更适合做专家并行（EP）跨卡分摊显存。

如果把路由专家按 TP 纵向切得太碎，虽然每卡只留几分之一权重，但每层 AllReduce 通信量剧增；反过来全部做 EP，跨机 All-to-All 又会成为瓶颈。理解这两类专家的通信特征，是后续所有拓扑决策的起点。

还有一个容易被漏算的细节是专家整除问题。如果模型有 128 个路由专家而 EP 设为 12，除以不尽就需要补零权重或触发动态回退，单卡会白白多占 8% 以上显存。上线前一定要确认专家总数能被 EP 和单卡专家槽位数整除。

## 二、专家并行切分策略与拓扑约束

我们把 141B MoE 模型放到两套集群做过对比：一套是单机 8 卡 H100 NVLink 整机，一套是双机 16 卡通过 IB 200Gbps 互联。同样开 TP=8/EP=16，吞吐差了 37%。

瓶颈不在算力本身，而在 All-to-All 通信跨了机间网络。每解码一步，token 都要从本机卡发往其他机器对应的专家，协议开销和拥塞把流水线气泡彻底撕开。

### 2.1 TP 与 EP 组合切分原则

我们的经验法则是：优先把高频通信压在单机 NVLink 域内完成。共享专家和 Attention 权重使用 TP 切分，尽量贴合单机拓扑；路由专家使用 EP 切分，让同层专家尽量均匀落在本地和跨机卡位上。

对于单机 8 卡集群，常见组合是 TP=8、EP=8，或者 TP=4、EP=8 配合两份数据副本。若必须跨双机部署 141B，我们宁可选择 TP=8、EP=16，通过开启 DeepEP 低延迟内核和双缓冲通信隐藏部分延迟。

### 2.2 跨节点拓扑与卡位规划

跨节点部署时最忌讳混布。如果同一台机器装了两个不同 EP rank 分片，又同时跑部分 TP 分片，很容易出现某两张卡既走 NVLink 又走网卡，调度器争抢队列导致尾延迟飙升。

我们的做法是把同一 EP rank 组按节点紧耦合摆放，先用 NCCL 拓扑检测工具抓出实际 NUMA 与 PCIe 落位，确认每张 GPU 的亲和性后再固定 rank 顺序，避免操作系统随机分配导致跨 CPU Root Complex 绕路。

双机部署时还要开启 GPUDirect RDMA 并核对容器权限。有次镜像升级漏挂 `/dev/nvidia_peermem`，进程虽然能起，但流量全部悄悄退回主机内存拷贝，单请求延迟多出了将近 40 毫秒，直到查拓扑日志才定位到问题。

| 并行策略 | 切分对象 | 主通信模式 | 适用场景 | 典型风险 |
| --- | --- | --- | --- | --- |
| 纯 TP=8 | Attention + 全部专家 | AllReduce | 单机 8 卡小规模 MoE | 显存利用率偏低 |
| 纯 EP=8 | 仅路由专家 | All-to-All | 追求高吞吐在线推理 | 局部热点专家倾斜 |
| TP8 + EP16 | 主干 TP、专家 EP | AllReduce + A2A | 双机千亿 MoE | 跨机通信尾延迟高 |
| EP32 多机 | 专家分散到 4 机 | 跨机 All-to-All | 单卡显存吃紧大模型 | 网卡拥塞与超时 |
| PD 分离 + EP | Prefill 与 Decode 分池 | KV 传输 + A2A | 长上下文高并发 | 缓存调度复杂度高 |

## 三、单卡与整机显存占用精算模型

部署前不做真实显存精算，只凭经验拉服务，最后一定在 OOM 和吞吐不足之间反复横跳。我在每次立项前都会写一段估算脚本，把每一项显存预算列成一张表。

估算时千万别只看模型文件体积。真正把显存压爆的往往是中间激活张量、NCCL 通信缓冲、CUDA Graph 捕获内存，以及专家负载不均时卡死在某一张卡上的毛刺分配。

### 3.1 权重分布与激活显存估算

以 141B BF16 模型为例，总权重约 282 GB，按 EP=16 均摊后单卡权重约 17.6 GB；但 Attention 和非专家层通常按 TP=8 切，多出来的部分会让单卡静态权重升到约 20.5 GB。

真正的大头是 KV Cache。在最大上下文 32K、并发 64 时，用 GQA 配置算下来单卡 KV Cache 可占到 38 GB；如果还开 CUDA Graph 且 batch 上限设得过于保守，光捕获池和 Workspace 就能再吃掉 12 GB。

### 3.2 专家元数据与通信缓冲

除了权重和激活，EP 通信需要大块连续显存作为收发缓冲区。All-to-All 底层默认会按最大潜在发包量预分配，若按最坏情况高估 2 倍 buffer 尺寸，单卡直接多占 8 到 14 GB，很容易让原本够用的配置闪退。

我们把这部分显式调成按平均 token 数乘安全系数 1.35 预分配，同时用 `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True` 抑制碎片化。改完后同样 64 并发下，单卡峰值显存下降了 16%。

连续批处理模式下，最大并发槽位会直接拉高静态激活与 Workspace 的占地上限。我们曾把 `max_num_seqs` 从 128 降到 96，吞吐只掉了 4%，却一口气释放了约 5.2 GB 显存，把这部分余量留给更多 KV Cache 反而让长上下文吞吐提升了 11%。

```python
def estimate_moe_vram(total_b=141.0, ep=16, tp=8, kv_gb=38.0):
    total_w = total_b * 2.0          # BF16 权重总 GB
    expert_share = 0.86
    dense_share = 1.0 - expert_share
    weights = total_w * expert_share / ep + total_w * dense_share / tp
    activation, comm_buf, runtime = 9.5, 11.0, 8.0
    peak = weights + kv_gb + activation + comm_buf + runtime
    return {
        "weights_gb": round(weights, 2),
        "peak_gb": round(peak, 2),
        "headroom_80g": round(80.0 - peak, 2),
        "safe": peak <= 72.0,
    }
```

| 显存项 | 141B EP16/TP8 估算 | 是否可优化 | 常见优化手段 |
| --- | --- | --- | --- |
| 路由专家权重 | 15.2 GB | 是 | FP8 KV/权重、EP 扩容 |
| 主干与注意力权重 | 3.9 GB | 是 | FP8 量化、TP 内重分布 |
| KV Cache（64×32K） | 38.0 GB | 是 | FP8 KV、前缀缓存复用 |
| 中间激活与 Workspace | 9.5 GB | 是 | 限制最大 batch、分块预填充 |
| All-to-All 通信缓冲 | 11.0 GB | 是 | 双缓冲精简、动态预分配 |
| 运行时与 CUDA Graph | 8.0 GB | 部分 | 调整捕获 batch 档位 |
| 碎片化与峰值毛刺预留 | 8.0 GB | 否 | 预留 10% 安全水位 |

## 四、分布式启动配置与通信优化

显存算清楚后，真正决定线上延迟的是启动参数和通信重叠配置。我见过太多团队直接把稠密模型的 vLLM 启动命令复制过来，只改模型名，结果首字延迟翻倍。

MoE 推理框架里对 EP、专家放置、All-to-All 后端和专家并行模式非常敏感，不同版本默认行为也不一样，必须显式写死在编排配置里。

### 4.1 主流引擎关键启动参数

我们线上主推 SGLang 与 vLLM 双栈对比测试。对 141B MoE，关键参数是 `tp-size`、`ep-size`、`enable-ep-moe` 以及限制并发批处理的 `max-running-requests`。

在双机 16 卡场景下，我们把 `chunked-prefill-size` 设为 4096 防止超长输入瞬间打爆激活显存，同时禁用无约束自动调优，避免服务在半夜被自主动态拉高并发从而触发 OOM。

```bash
# 8 卡单机启动示例（vLLM 专家并行模式）
vllm serve /models/moe-141b-bf16 \
  --tensor-parallel-size 8 \
  --enable-expert-parallel \
  --max-model-len 32768 \
  --max-num-seqs 64 \
  --gpu-memory-utilization 0.90 \
  --enable-chunked-prefill \
  --compilation-config '{"cudagraph_mode":"FULL_AND_PIECEWISE"}'

# SGLang 双机 EP16 对照组关键参数
python -m sglang.launch_server \
  --model-path /models/moe-141b-bf16 \
  --tp-size 8 --ep-size 16 \
  --nnodes 2 --node-rank 0 \
  --max-running-requests 96 \
  --kv-cache-dtype fp8_e4m3
```

### 4.2 跨卡通信重叠与超时重试

MoE 并不像稠密模型那样只等一次 LayerNorm 后的 AllReduce，它是在每层 FFN 里穿插 All-to-All 分发与汇总。如果串行等通信结束再算激活，GPU 利用率会长期卡在 55% 以下。

我们开启双层通信重叠：在上一层专家计算完成的同时，提前为下一层准备 token 路由索引；使用 DeepEP 通信内核后，小包延迟从 1.8 毫秒降到 0.9 毫秒。同时把 NCCL 超时从默认 30 分钟收紧到 120 秒，防止单卡故障让整池卡死半小时。

```mermaid
flowchart LR
    A["推理网关"] --> B["Prefill 池 TP8"]
    B -->|KV 传输| C["Decode 池双机 EP16"]
    C --> D["Router 计算 Top-K"]
    D --> E["DeepEP All-to-All 分发"]
    E --> F["节点A 本地专家 EP0-7"]
    E --> G["节点B 远端专家 EP8-15"]
    F --> H["汇总输出与残差"]
    G --> H
    H --> I["EPLB 监控器"]
    I -->|热专家倾斜| D
```

```yaml
deployment:
  model: moe-141b-bf16
  nodes: 2
  gpus_per_node: 8
  parallelism:
    tp_size: 8
    ep_size: 16
    enable_ep_moe: true
    eplb_group: "group-a"
  kv_cache:
    dtype: fp8_e4m3
    max_context: 32768
  comm:
    all2all_backend: deepep_low_latency
    overlap_shared_expert: true
    nccl_timeout_sec: 120
  guardrails:
    max_running_requests: 96
    chunked_prefill_tokens: 4096
    gpu_memory_watermark: 0.90
```

```dockerfile
FROM nvcr.io/nvidia/pytorch:24.10-py3
WORKDIR /workspace
ENV NCCL_IB_DISABLE=0 \
    NCCL_NET_GDR_LEVEL=5 \
    PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True \
    TOKENIZERS_PARALLELISM=false

COPY wheels ./wheels
RUN pip install --no-cache-dir ./wheels/vllm_moe*.whl deep_ep*.whl

COPY entrypoint.sh /workspace/entrypoint.sh
RUN chmod +x /workspace/entrypoint.sh
CMD ["/workspace/entrypoint.sh"]
```

## 五、路由热偏斜与动态负载均衡

MoE 最有趣也最坑人的地方，是路由器的学习分布会和业务流量耦合。离线合成均匀 token 压测时，各卡显存和计算非常均衡，一上真实业务立刻露馅。

我们上线第三天就遇到一次典型故障：某新版提示词让大量请求集中走同一个“合同审查”意图，导致前两个专家分片延迟飙到 8 秒，其余 14 张卡利用率只有 30%。

### 5.1 专家倾斜度与热点监测

为了把倾斜量化，我们在引擎内每 500 毫秒采集一次各 expert 的接收 token 量与执行耗时，计算每层最大/平均热度的比值，记为 `expert_skew_ratio`。

当某层倾斜度连续 30 秒超过 2.5，或者最热卡的队列等待时间超过全局均值 2 倍时，系统立即触发告警。这样比等到客户端报 504 超时提前了将近 40 秒发现异常。

### 5.2 冗余专家与动态重排策略

单纯靠告警只能止损，不能自动恢复。后来我们开启了 EPLB（专家负载均衡）并在每组预留 2 个冗余专家槽位：监测到热点专家后，不在运行时搬动原权重，而是把热点专家的副本放到空闲卡上并改写路由映射表。

这相当于用少量显存换极致弹性。实测在流量倾斜 3 倍的高峰下，开启 EPLB 重排后集群 P99 延迟从 9.4 秒压回到 2.1 秒，吞吐提升 43%，代价只是单卡显存多占了约 2.3 GB。

重组也不宜过于频繁。我们给重排加了 5 分钟冷却和最小持续倾斜时长限制：只有热点连续稳定超过 2 分钟才真正迁移副本，否则来回拷贝权重既占带宽，也会让路由表锁冲突拖慢正常请求。

```json
{
  "cluster": "moe-prod-a",
  "timestamp": "2026-12-28T09:30:15Z",
  "layers_hot": [
    {"layer": 12, "expert_id": 3, "tokens_500ms": 18420, "latency_ms": 41.2},
    {"layer": 19, "expert_id": 27, "tokens_500ms": 17905, "latency_ms": 39.8}
  ],
  "expert_skew_ratio": 2.87,
  "redundant_slots_free": 2,
  "eplb_action": "replica_migrate",
  "target_gpu": [4, 11]
}
```

```python
def detect_skew(max_tokens: int, layer_tokens: list[int]) -> dict:
    if not layer_tokens:
        return {"skew": 0.0, "action": "noop"}
    avg = sum(layer_tokens) / len(layer_tokens)
    skew = max_tokens / max(avg, 1e-6)
    if skew >= 2.5:
        action = "eplb_rebalance"
    elif skew >= 1.9:
        action = "warn_shift"
    else:
        action = "normal"
    return {"skew": round(skew, 2), "avg": round(avg, 1), "action": action}
```

## 六、量化压缩与缓存显存治理

如果显存精算后的安全余量不足 8 GB，最先考虑的从来不是加卡，而是做有边界的精度压缩。我们对比过 FP8 权重、FP8 KV Cache 和激活量化三块效果。

实测 FP8 KV Cache 对生成质量几乎无感，却在长上下文里省出 35% 缓存空间；而把路由门控层也粗暴量化成 FP8，会导致专家分配准确率掉点，必须保留门控计算在 FP16。

### 6.1 FP8 量化与精度回退边界

我们的量化准入标准是拿 300 条业务评测集做对比：任务准确率下降不得超过 0.5%，且每个意图簇的 KL 散度偏移不能超过阈值上限。

一旦发现某个专家层的输出分布漂移过大，支持按层回退 FP16 混合保留，而不是整模型重新量化。宁可牺牲 1.5 GB 显存，也别让模型在长尾业务上悄悄胡说。

### 6.2 PD 分离下 KV 显存水位

开启预填充与解码分离后，Prefill 池吃的是高算力与瞬时激活，Decode 池吃的是高 KV Cache。我们给两套池子分别设置了不同的显存水位线：Prefill 到 86% 开始限流，Decode 到 90% 触发驱逐陈旧前缀。

解码池必须避免缓存盘被长会话占满导致正常短请求进不来。我们按会话优先级设了 TTL 与 LRU 双淘汰，实测缓存命中率保持在 61% 以上，同时零 OOM 重启。

纯 LRU 在多轮客服会话里经常误伤共享前缀。后来我们把淘汰策略改成前缀树感知：优先清理叶子节点上最久未用的分叉，尽量保留多条会话共用的系统提示词祖先块。仅这一项改动就把长对话的首字命中率抬高了 18%，P95 重算开销明显下降。

| 优化选项 | 显存节省（单卡） | 质量影响 | 适用建议 |
| --- | --- | --- | --- |
| FP8 KV Cache | 约 13 GB | 极小（≤0.2%） | 32K 长上下文首选 |
| MoE 专家权重 FP8 | 约 8 GB | 需按层校验 | 保留门控层 FP16 |
| 关闭冗余 Graph 档位 | 约 4 GB | 无 | 仅捕获高频 batch 档 |
| 限制最大并发 seq | 与并发线性相关 | 延迟略升 | 按 SLA 压测后定 |
| 前缀缓存 LRU 淘汰 | 约 6 GB 峰值 | 偶发重算 | Decode 池必开 |

```sql
SELECT date_trunc('hour', ts) AS hour_bucket,
       COUNT(*) AS req_cnt,
       ROUND(AVG(ttft_ms), 1) AS avg_ttft_ms,
       ROUND(percentile_cont(0.99) WITHIN GROUP (ORDER BY tpot_ms), 1) AS p99_tpot,
       ROUND(MAX(expert_skew_ratio), 2) AS max_skew,
       SUM(CASE WHEN eplb_triggered THEN 1 ELSE 0 END) AS eplb_cnt
FROM moe_runtime_metrics
WHERE ts >= NOW() - INTERVAL '24 hours'
GROUP BY 1
ORDER BY 1 DESC;
```

## 七、可观测指标与线上压测方案

MoE 服务上线后不能只盯着 GPU 利用率和 QPS 两条线。真正能提前预警的是路由倾斜度、All-to-All 等待占比、KV 驱逐率和尾延迟抖动。

我们在压测环境专门构造了三类流量：均匀短问答、长上下文风暴、单意图倾斜洪峰。只有三类都跑过，才敢把单机并发上限写进生产限流规则。

### 7.1 关键监控指标与告警线

监控面板上我们固定挂六张图：各卡显存水位、每层专家倾斜比、All-to-All 耗时 P99、KV Cache 命中率、请求吞吐、以及重传/超时错误率。

告警线取压测基线的 1.6 倍裕度，例如单卡显存连续 2 分钟高于 92% 触发 P1，倾斜比高于 2.5 持续 30 秒触发自动均衡，All-to-All P99 超过 18 毫秒触发网络拓扑巡检。

### 7.2 压测流量倾斜与容量定档

合成均匀压测容易高估容量。我们的定档方法是把倾斜系数从 1.0 逐步拉到 3.0，观察 TPS 下降斜率；一旦倾斜 2.0 下 P99 超过 3.5 秒，说明冗余专家或单卡并发上限还没到位。

最终生产限流按“倾斜 2.5 场景下的 70% 吞吐”设死，并保留 15% 实例冗余给突发流量。实际半年运行下来，大促期间峰值仅为限流的 84%，没有再出现雪崩。

上线阶段同样分灰度。每次换权重或升级引擎版本，我们先把 10% 在线流量导入新实例组，连续盯 10 分钟的倾斜比、All-to-All 延迟和 TPOT；只要任意指标越过红线，网关自动把流量切回旧池并冻结发布，不用等人半夜起来手动止血。

```bash
#!/usr/bin/env bash
set -euo pipefail

# 倾斜系数 2.5 洪峰压测（目标 120 并发，持续 180 秒）
python bench/moe_bench.py \
  --endpoint http://moe-gateway:8000/v1/completions \
  --concurrency 120 \
  --duration 180 \
  --input-tokens 2048 \
  --output-tokens 256 \
  --intent-skew 2.5 \
  --report out/skew_2p5.json

jq '{tps: .throughput_tps, p99_ttft: .latency.ttft_p99_ms, p99_tpot: .latency.tpot_p99_ms, oom: .errors.oom_count}' out/skew_2p5.json
```

## 八、六个高频坑与上线前检查清单

回头看这两年部署 MoE 的经历，真正造成线上事故的几乎不是算法多复杂，而是显存预留不足、通信配置照抄稠密模型、或者低估了路由分布的偏斜程度。

### 8.1 六个高频踩坑实录

| 高频坑 | 线上症状 | 常见误判 | 处置方案 |
| --- | --- | --- | --- |
| 用激活参数算显存 | 启动即 OOM | 以为稀疏能省一半显存 | 全专家权重按 EP 精算 |
| 忽略通信缓冲峰值 | 高并发偶发闪退 | 误判为显存泄漏 | 显式限制 buffer 并留 10% 水位 |
| 照抄稠密 TP 配置 | 首字延迟翻倍 | 怪模型本身太慢 | 主干 TP + 路由专家 EP 组合 |
| 未测流量倾斜 | 高峰只有少数卡跑满 | 误以为流量不够大 | 压测加 2.5 倍路由倾斜 |
| 门控层粗量化 | 某类业务准确率掉点 | 认为 MoE 不适合 FP8 | 门控保 FP16、按层回退 |
| NCCL 超时过长 | 单卡故障拖死整机池 | 等待自动恢复 | 收紧超时 + 健康探针摘除 |

### 8.2 上线前检查清单

- 已按 EP/TP 实际拓扑跑通显存精算脚本，单卡峰值留出至少 8 GB 余量且低于 90% 水位。
- 已完成 NCCL 拓扑检测，确认跨卡走 NVLink、跨节点走 IB，无 PCIe 错误绕路。
- 已实测单意图倾斜 2.5 倍压测，验证 EPLB 重排或冗余专家能自动接管热点分片。
- 已验证 FP8 KV Cache 与混合精度层在 300 条核心业务集上准确率降幅不超过 0.5%。
- 已核对 Chunked Prefill、最大并发数、CUDA Graph 档位与限流阈值，并写死配置不依赖默认值。
- 已配置显存水位、专家倾斜比、All-to-All P99、KV 驱逐率四条核心监控告警与回滚脚本。
- 已完成节点单卡故障演练，确认收窄 NCCL 超时后健康摘除不会引发整池级联雪崩。
