# LLM 投机解码加速实战：草稿模型选型与吞吐实测

> 上个月做代码助手推理优化，团队盯着 A100 的监控曲线发了半小时呆：batch=1～4 时 GPU 利用率常年趴在 18%，单 token 延迟却死活压不到 25ms 以下。后来接上投机解码，同一个 70B 目标模型在零精度损失的前提下，代码补全吞吐直接从 34 token/s 跳到 91 token/s。

很多人听说投机解码能加速 2～3 倍，第一反应是「挂个小模型就能白嫖」。真上了生产才发现，草稿模型选不对、步长 `K` 乱调、或者高并发硬开，不仅不会变快，反而会把吞吐拉低 30%。

这篇文章结合我在 vLLM 和 SGLang 上的实测与调优经历，从瓶颈本质、草稿选型、步长公式、服务部署、多场景实测到高并发回退机制，完整讲透投机解码怎么落地才稳。

## 一、自回归解码为何卡在显存带宽

想要判断某个业务到底适不适合上投机解码，先得算清楚推理的硬件账。大模型在线服务分为 Prefill（首字计算）和 Decode（逐字生成）两个阶段，两者的瓶颈完全不同。

### 1.1 访存瓶颈与算力浪费账本

Prefill 阶段一次性并行处理整段 Prompt，矩阵乘规模大，属于典型的**算力受限（Compute-bound）**。但到了 Decode 阶段，在低并发下每次只为每个请求生成 1 个新 token，算术强度急剧暴跌。

以 FP16 精度的 70B 模型为例，权重总体积约 140GB。哪怕只吐出 1 个 token，GPU 也必须把这 140GB 权重从 HBM 显存完整读进计算单元一遍。在单卡 HBM 带宽约 2TB/s～3.35TB/s 的条件下，理论极限很快就被显存带宽锁死。

算力却远远没吃满：把权重搬上来只做几行向量矩阵乘，Tensor Core 大部分时间都在空等数据。投机解码的切入点极其聪明——既然搬一次权重那么贵，干脆一次多验证几个候选 token，把白白浪费的算力变现。

### 1.2 投机解码的无损加速原理

投机解码（Speculative Decoding）的核心思路是「小模型先猜，大模型批审」。它让一个参数量小得多、速度飞快的草稿模型连续自回归猜出 `K` 个候选 token，然后把这 `K` 个 token 打包送给目标大模型，做**一次并行前向验证**。

因为目标模型一次并行校验 `K+1` 个位置，搬运 140GB 权重的次数从 `K+1` 次缩减成 1 次，访存耗时几乎不变。只要草稿猜中了一半以上，等效生成速度就能成倍提升。

最关键的是它的数学保证：通过**拒绝采样（Rejection Sampling）**修正分布，目标模型输出的最终 token 概率分布与原始自回归解码**严格一致**。它不是近似加速，而是数学意义上的无损加速。

## 二、草稿验证闭环与拒绝采样流程

很多工程师第一次看论文容易被公式劝退，其实工程实现只有四个固定动作：起草、并行验证、接受/拒绝采样、KV Cache 回滚。

### 2.1 一轮投机步的完整时序

下面用时序图拆解一轮步长 `K=4` 的典型投机步。如果草稿模型猜对前 3 个、在第 4 个被拒绝，目标模型会顺手在拒绝位置重采样出正确 token，这一轮总共净产出 4 个确定 token。

```mermaid
sequenceDiagram
    participant D as 草稿模型(Draft)
    participant T as 目标模型(Target)
    participant KV as KV Cache 管理器
    D->>D: 自回归生成 K=4 个候选 token 与分布 q
    D->>T: 提交 [x1, x2, x3, x4] 及概率 q1..q4
    T->>T: 单次并行前向计算 p1..p5
    loop 逐位校验 i = 1..4
        T->>T: 比较 p_i / q_i 与随机数 r
        alt 接受
            T->>KV: 保留第 i 位 KV
        else 拒绝
            T->>T: 按 norm(max(0, p_i - q_i)) 重采样修正
            T->>KV: 回滚 i 及之后的草稿 KV
        end
    end
    Note over T,KV: 若全部接受，则直接从 p5 额外产出第 5 个 token
```

你会发现一轮投机步的产出下限是 1（哪怕第 1 个就全猜错，目标模型也会兜底修正出 1 个正确 token），上限是 `K+1`（全部猜中还能白赚目标模型多算出来的那 1 个）。

### 2.2 无损分布保持与回滚边界

工程上最容易出错的是两处细节。第一处是采样精度一致：在 `temperature=0` 的贪心解码下，验证退化为精确比对 `argmax(p_i) == token_i`；而在有温度采样时，必须同时保存草稿和目标模型经过完全相同 `top_p`、`top_k`、`temperature` 过滤后的概率分布。

第二处是 KV Cache 回滚：被拒绝位置之后的候选 token 对应的草稿和目标 KV 必须彻底丢弃或覆盖指针。如果采用 PagedAttention 块管理，逻辑指针回退非常快；但若草稿模型与目标模型共用槽位索引且没对齐偏移量，就会立刻导致后续输出胡言乱语。

## 三、主流加速方案与草稿模型选型

决定投机解码成败的 70% 权重在于草稿策略选型。不同场景下，盲目追求「独立小模型」往往不是最优解，甚至可能带来多余的显存与部署负担。

### 3.1 四类草稿策略横向对比

目前生产环境主流方案大致分为四类：独立小模型、Eagle 类特征头、Medusa 多头预测、以及无需额外模型的 N-gram / Prompt Lookup 检索草稿。

| 草稿方案 | 额外显存开销 | 训练/适配成本 | 典型接受率(代码) | 典型接受率(闲聊) | 最适合的业务场景 |
| --- | --- | --- | --- | --- | --- |
| 独立同族小模型 | 中（1～8GB） | 低（开箱即用） | 72%～84% | 55%～68% | 通用部署、多任务混合 |
| Eagle-2/3 特征头 | 极低（0.3～1GB） | 中（需对齐权重） | 80%～88% | 66%～76% | 固定主力模型极限提速 |
| Medusa 多预测头 | 低（0.5～2GB） | 高（需微调头） | 70%～79% | 56%～66% | 内部自研微调模型 |
| N-gram / PLD 检索 | 零额外权重 | 极低（改参数即用） | 60%～82% | 30%～45% | RAG 摘要、文档改写、JSON |

选型时我的经验顺序很明确：先测 **N-gram**（零显存成本、5 分钟就能跑通）；若业务是 RAG 引用或代码编辑，单靠 N-gram 就常能白捡 1.6×～2.1× 提速；需要覆盖更广的通用问答时，再上 **Eagle 权重**或**同族小模型**（如 70B 配 1B/3B 或 72B 配 1.5B/7B）。

### 3.2 词表对齐与分布匹配准则

选独立草稿模型时，踩得最多的坑就是跨家族乱配。比如给 Qwen 72B 配一个 Llama 3 1B，哪怕两个模型单独都很强，词表 ID 对不上也没法直接跑；即便强行做词表映射，tokenizer 分词切法不同也会让接受率跌到 25% 以下。

合格的草稿模型必须满足三条硬约束：tokenizer 词表完全一致（含特殊控制符）、预训练/对齐阶段与目标模型同族、且草稿单步延迟最好控制在目标单步延迟的 **5%～12%** 以内。

在花 GPU 跑完整压测前，我会先用一段 20 行的小脚本，把离线抽样测得的单 token 接受率 `α` 和草稿耗时比 `c` 代进去，算一下理论加速上限和最优步长 `K`。

```python
def expected_tokens(alpha: float, k: int) -> float:
    if abs(1.0 - alpha) < 1e-6:
        return float(k + 1)
    return (1.0 - alpha ** (k + 1)) / (1.0 - alpha)

def speedup(alpha: float, k: int, cost_ratio: float) -> float:
    # cost_ratio = draft_step_ms / target_step_ms
    return expected_tokens(alpha, k) / (1.0 + k * cost_ratio)

for a in (0.50, 0.65, 0.80):
    best_k, best_s = max(
        ((k, speedup(a, k, 0.08)) for k in range(1, 9)),
        key=lambda x: x[1],
    )
    print(f"alpha={a:.2f} -> best_K={best_k}, speedup={best_s:.2f}x")
```

这里 `cost_ratio = 0.08` 意味着草稿模型走 1 步只花目标模型 8% 的时间。你会惊讶地发现，一旦接受率低于 `0.55` 或耗时比超过 `0.20`，再盲目加大 `K` 反而会拖累整体加速比。

## 四、步长调优与显存带宽数学预算

很多人上线投机解码后，会把步长 `K` 死硬写成一个玄学数字（比如 `5`）。其实最优 `K` 直接受接受率 `α` 和草稿相对成本 `c` 约束，偏离太大就会产生大量无效起草开销。

### 4.1 理论加速比与临界接受率

假定草稿和目标每步耗时稳定，且每次验证 `K` 个 token 的开销约等于目标模型跑 1 步。那么一轮投机步的预期净产出是 `(1 - α^(K+1)) / (1 - α)`，总耗时是 `1 + K * c`。两者相除就是理论加速比。

| 接受率 α | cost_ratio=0.05 最优K/加速比 | cost_ratio=0.08 最优K/加速比 | cost_ratio=0.15 最优K/加速比 |
| --- | --- | --- | --- |
| 0.45 | K=3 / 1.45× | K=2 / 1.32× | K=1 / 1.15× |
| 0.60 | K=5 / 1.88× | K=4 / 1.66× | K=2 / 1.33× |
| 0.75 | K=7 / 2.66× | K=5 / 2.26× | K=3 / 1.72× |
| 0.85 | K=8 / 3.41× | K=6 / 2.86× | K=4 / 2.09× |

这张表能直接指导生产决策：假设你给 72B 配了一个 7B 草稿（`cost_ratio ≈ 0.14～0.18`），在创意写作场景下接受率只有 `0.48`，理论最高才 1.18×，扣除 Python 调度和 KV 回滚开销后基本等于零收益甚至负加速。

而同样是 72B 模型，换成 1.5B 同族草稿或 Eagle-2 头，`cost_ratio` 压到 `0.04～0.07`，即使在 `α=0.65` 的普通问答场景下，依然能稳定拿到接近 2× 的收益。

### 4.2 动态步长与显存余量测算

在线上流量里，用户任务五花八门，固定 `K=6` 在代码补全上很香，但在开放闲聊上第 4～6 步大概率全部浪费。如果所用推理框架支持自适应步长（Dynamic Speculative Length），强烈建议打开。

显存预算也要提前抠细。除了草稿模型本身权重，还要算上**草稿模型的 KV Cache** 以及验证阶段多出的 `K` 个临时槽位。经验上，如果原始部署的 KV Cache 利用率已经超过 85%，接入独立草稿模型后极易出现抢占重算，建议把 `gpu_memory_utilization` 控制在 `0.90` 并重新核定最大并发序列数。

下面是一份我们在生产验证过的配置样例，同时保留了参数约束与安全阈值，方便通过部署平台做模板化下发。

```yaml
speculative_service:
  target_model: /models/Qwen2.5-32B-Instruct
  draft_model: /models/Qwen2.5-1.5B-Instruct
  method: draft_model
  num_speculative_tokens: 5
  draft_tensor_parallel_size: 1
  use_v2_block_manager: true
  gpu_memory_utilization: 0.90
  max_model_len: 16384
  enable_prefix_caching: true
  enable_chunked_prefill: false
  fallback:
    min_accept_rate: 0.45
    max_running_reqs: 24
```

特别注意 `draft_tensor_parallel_size: 1` 这个参数。如果目标模型开了 2 卡或 4 卡张量并行，而草稿只有 1.5B，盲目跟着切 4 卡只会白白增加每一步的 AllReduce 通信延迟；让小草稿跑单卡，耗时通常还能再降 25%～40%。

## 五、推理框架部署与服务化配置

选好模型和参数之后，部署层的几个开关如果没配合好，实际跑出来的加速比会比理论值打六折。这部分总结我们在 vLLM 上最常用的启动姿势与容器环境设定。

### 5.1 启动参数与前缀缓存联动

以 vLLM 为例，启动独立草稿模型或 N-gram 非常直观。建议顺手开启 `--enable-prefix-caching`，这样系统提示词和多轮对话历史的 KV 都能复用，不会让 Prefill 拖慢整体感知延迟。

```bash
# 方案 A：独立小草稿模型部署（32B 目标 + 1.5B 草稿）
python -m vllm.entrypoints.openai.api_server \
  --model /models/Qwen2.5-32B-Instruct \
  --speculative-config '{"model":"/models/Qwen2.5-1.5B-Instruct","num_speculative_tokens":5,"draft_tensor_parallel_size":1}' \
  --tensor-parallel-size 2 \
  --gpu-memory-utilization 0.90 \
  --enable-prefix-caching \
  --max-model-len 16384 \
  --port 8000
```

在容器编排层，务必固定推理镜像版本与 CUDA / NCCL 关键变量。投机解码对 kernel 版本极度敏感，我就遇到过一次小版本升级导致 `flash_attn` 掩码维度对不上，接受率直接从 0.78 掉到 0.12 且不报错的隐蔽回归。

### 5.2 显存预算与批处理策略

容器镜像里建议显式锁死环境参数并关闭不必要的后台多线程争抢，保证验证阶段的 GPU kernel 调度尽量干净稳定。

```dockerfile
FROM vllm/vllm-openai:v0.7.3
ENV CUDA_DEVICE_MAX_CONNECTIONS=1 \
    NCCL_IB_DISABLE=0 \
    VLLM_ATTENTION_BACKEND=FLASH_ATTN \
    OMP_NUM_THREADS=4 \
    TOKENIZERS_PARALLELISM=false
COPY ./configs/speculative.yaml /etc/vllm/speculative.yaml
EXPOSE 8000
ENTRYPOINT ["python3", "-m", "vllm.entrypoints.openai.api_server"]
```

如果业务里同时跑着超长 Prompt 的离线摘要任务，切记不要把长 Prefill 和投机 Decode 混在同一批高并发队列里。长 Prefill 抢占调度会让草稿与目标的验证节奏严重抖动，最佳实践是拆池隔离，或者在夜间离线任务走独立的非投机实例。

## 六、基准测试脚本与多场景吞吐实测

纸上谈兵没用，所有参数都要用贴近真实业务的 Prompt 分布压一遍。千万不要只拿「写一篇春天的作文」跑一遍就宣布加速 2.5 倍——那和线上流量差得太远。

### 6.1 压测样本设计与指标口径

我们评估投机解码只盯五个核心指标：**TTFT**（首字延迟）、**TPOT**（每输出 token 平均耗时）、**Total TPS**（系统总吞吐）、**平均接受长度（Mean Accept Length）** 以及 **输出分布一致性抽检**。

这里用一段轻量异步 Python 脚本，按固定并发度向 OpenAI 兼容接口发流式请求，精准记录 TTFT、TPOT 和吞吐量。

```python
import asyncio, time, json, httpx

async def hit_one(client, url, payload):
    t0 = time.perf_counter()
    first = None
    chunks = 0
    async with client.stream("POST", url, json=payload, timeout=60) as r:
        async for line in r.aiter_lines():
            if not line.startswith("data: ") or line.endswith("[DONE]"):
                continue
            data = json.loads(line[6:])
            delta = data["choices"][0]["delta"].get("content")
            if delta:
                if first is None:
                    first = time.perf_counter()
                chunks += 1
    end = time.perf_counter()
    return (first - t0), (end - first) / max(chunks - 1, 1), chunks
```

注意在对比测试前先预热 20 条请求，让 CUDA Graph 和 KV Cache 池完成初始化；同时把 `ignore_eos` 关掉、按真实输出长度统计，否则草稿在 EOS 附近的接受行为会被失真放大。

### 6.2 五类业务场景的实测数据

我们在双卡 A100-80GB 上用 `Qwen2.5-32B-Instruct` 搭配 `1.5B` 同族草稿（`K=5`，`concurrency=4`），分别用 200 条真实线上脱敏样本测了五类业务场景。

| 业务场景 | 平均接受长度 | 基线 TPOT | 投机 TPOT | 基线吞吐(tok/s) | 投机吞吐(tok/s) | 实际加速比 |
| --- | --- | --- | --- | --- | --- | --- |
| 代码补全与重构 | 4.35 | 29.4ms | 11.2ms | 136 | 357 | 2.62× |
| JSON 结构化提取 | 4.62 | 28.8ms | 10.6ms | 139 | 378 | 2.72× |
| RAG 文档技术问答 | 3.48 | 30.1ms | 14.3ms | 133 | 279 | 2.10× |
| 多轮客服对话 | 2.76 | 29.6ms | 18.2ms | 135 | 219 | 1.62× |
| 开放式创意写作 | 1.82 | 29.5ms | 26.8ms | 135 | 149 | 1.10× |

数据非常诚实：在结构强、可预测性高的 **JSON 提取和代码补全**上，投机解码几乎是降维打击，实测拿到 2.6×～2.7× 加速；在 **RAG 问答**上也能稳稳翻倍。

但在**开放式创意写作**里，平均接受长度掉到 1.82，实际只快了 10%。如果线上主营业务就是小说续写或头脑风暴，硬上独立草稿模型不仅省不到几张卡，还平白增加了一套监控与维护成本。

下面是一份压测脚本落盘后的标准 JSON 汇总样本，建议每次发版或换模型后留档，方便做纵向回归对比。

```json
{
  "run_id": "spec-qwen32b-1p5b-k5-c4",
  "scenario": "code_completion",
  "samples": 200,
  "concurrency": 4,
  "ttft_p50_ms": 118.4,
  "tpot_p50_ms": 11.2,
  "tpot_p95_ms": 14.9,
  "total_tps": 357.2,
  "mean_accept_length": 4.35,
  "baseline_tps": 136.0,
  "speedup_ratio": 2.62,
  "kv_cache_peak_pct": 63.8
}
```

## 七、并发拐点分析与线上监控回退

投机解码在工程落地里最反直觉、也最容易翻车的现象叫做**高并发负加速**。低并发时风光无限的配置，到了晚高峰大并发往往会悄悄拖垮服务。

### 7.1 高并发下负加速的拐点

原因一点也不神秘：前文说过，投机解码赚的是「Decode 阶段算力空闲、卡在显存带宽」的差价。一旦并发 batch size 拉大到 32 或 64，目标模型本身就已经从访存受限变成**算力受限**了。

此时再强行一次验证 `K+1` 个位置，算力矩阵乘规模暴增数倍，GPU 从「等显存」变成「算不过来」，单步耗时直接飙升，加上草稿开销，总吞吐反而低于普通自回归。

| 并发数(BS) | 基线 TTFT | 基线 TPOT | 投机 TPOT | 基线总吞吐 | 投机总吞吐 | 净加速比 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 72ms | 21.5ms | 8.1ms | 46 tok/s | 123 tok/s | 2.67× |
| 4 | 94ms | 29.4ms | 11.2ms | 136 tok/s | 357 tok/s | 2.62× |
| 16 | 168ms | 44.2ms | 26.8ms | 362 tok/s | 597 tok/s | 1.65× |
| 32 | 295ms | 63.0ms | 59.5ms | 508 tok/s | 538 tok/s | 1.06× |
| 64 | 540ms | 104.5ms | 131.0ms | 612 tok/s | 488 tok/s | 0.80× |

这张表简直是金标准：在我们的双卡 A100 压测条件下，**BS=32 是盈亏平衡点，到了 BS=64 净加速比掉到 0.80×（反而慢了 20%）**。如果你的服务常年运行在 50+ 高并发批处理下，最优解要么是动态关闭投机，要么是拆出「低延迟交互池（开投机）」和「高吞吐批处理池（关投机）」。

### 7.2 线上指标监控与自动降级

上线后绝不能放任它裸奔。我们在监控库里定时统计每小时的平均接受率、TPOT P95 和运行中并发数，一旦发现流量漂移（比如突然涌入大量创意写作请求），立刻触发告警或把路由切回基线池。

```sql
SELECT
  date_trunc('hour', ts) AS hour_bucket,
  model_group,
  round(avg(mean_accept_length), 2) AS avg_accept_len,
  round(quantile(0.95)(tpot_ms), 1) AS tpot_p95_ms,
  round(avg(running_reqs), 1) AS avg_batch,
  countIf(running_reqs >= 32) AS high_batch_ticks
FROM llm_spec_metrics
WHERE ts >= now() - INTERVAL 24 HOUR
GROUP BY hour_bucket, model_group
ORDER BY hour_bucket DESC;
```

为了把回退动作固化下来，我们还写了三条非常简单的运维判定规则，直接挂在告警与网关流量调度器上。

```text
RULE_1: mean_accept_len < 1.8 for 10m -> WARN, 考虑下调 K 至 2 或切 N-gram
RULE_2: running_reqs >= 28 for 5m     -> ROUTE 溢出流量至非投机基线池
RULE_3: tpot_p95_ms > baseline * 1.15 -> TRIP 自动回退开关并保留现场指标
```

靠着这三条规则，上线两个月里无论遇到流量突增还是 Prompt 模板改版，我们都没有再出现过一次投机解码引发的尾延迟事故。

## 八、六个高频坑与上线前检查清单

最后把我们踩过的所有深坑和上线前核对清单汇总成表格与勾选表，新模型要接投机解码时直接照着过一遍即可。

### 8.1 落地过程中的六个高频坑

| 编号 | 踩坑现象 | 根本原因 | 解决方案 |
| --- | --- | --- | --- |
| 1 | 加速比只有 1.0× 甚至负加速 | 跨家族配错词表，或业务本身熵过高 | 强制同族对齐 tokenizer；先测 α 再决定是否上线 |
| 2 | 高峰期吞吐比基线还低 20% | 并发超过算力受限拐点仍硬开投机 | 压测摸清拐点，超阈值分流至非投机池或动态关 |
| 3 | 输出质量出现细微漂移乱码 | 草稿与目标未同步采样参数或 KV 回滚错位 | 对齐 top_p/temp；升级修复版 block manager |
| 4 | 加了草稿后反而频繁 OOM 抢占 | 忽略草稿 KV Cache 与验证临时槽位显存 | 留足 10%～15% 显存余量并下调最大并发数 |
| 5 | 小草稿模型拖慢了每步验证 | 跟着目标模型开了多卡 TP，通信开销大 | 设 `draft_tensor_parallel_size=1` 单卡跑草稿 |
| 6 | 升级框架后接受率突然腰斩 | 注意力掩码或采样 kernel 存在小版本回归 | 锁定镜像 tag，CI 固定跑 200 条回归基线样本 |

### 8.2 灰度发布前检查清单

- [ ] 已确认草稿模型与目标模型 tokenizer 完全一致，含特殊 token 与 chat template。
- [ ] 已按真实业务分布抽样测出平均接受率 `α` 与草稿耗时比 `c`，确认理论加速比 > 1.4×。
- [ ] 已针对代码、JSON、RAG、闲聊等子场景分别测出收益，高熵创意流量已准备分流策略。
- [ ] 步长 `K` 已通过扫描测试选定（建议 `K=3～6`），或已启用框架自适应步长。
- [ ] 小草稿模型的并行度已独立设为 `draft_tensor_parallel_size=1`，避免无谓通信。
- [ ] 显存水位测试覆盖最大上下文长度，峰值 KV 利用率控制在 85% 以内。
- [ ] 已跑完 `BS=1 / 4 / 16 / 32 / 64` 并发扫描，明确标出负加速拐点并配置分流阈值。
- [ ] 已在 `temperature=0` 与非零温度下抽检输出分布和困惑度，确认无损一致性。
- [ ] 已锁定推理引擎容器镜像版本，保留一套非投机基线池用于紧急一键回退。
- [ ] Prometheus / 日志看板已接入 `mean_accept_length`、TTFT、TPOT P95 与并发队列深度告警。

投机解码不是银弹，但在低中并发、强结构输出的大模型交互服务里，它是少有的「不用牺牲精度、不用换更贵显卡、就能把速度拉快两倍多」的硬核手段。先把自己的业务场景和并发拐点测清楚，收益自然稳稳落袋。
