# vLLM 分块 Prefill 实战：消除长输入阻塞与 TTFT 抖动

> 业务方刚接上「上传 PDF 总结」功能，线上普通短问答的 TTFT P99 就从 320 ms 飙到了 4.8 秒，客服群当场炸锅。
> 排查完监控才发现，GPU 利用率曲线几乎贴着 100%，但吞吐却掉了一半——问题出在一批 8K～16K 的长输入把解码请求死死堵在了队列后面。
> 这篇文章记录我用 vLLM 分块 Prefill（Chunked Prefill）治理混合长短流量的完整实战，从原理解剖、参数公式、压测对比到 K8s 监控与六个高频坑。

## 一、长输入拖垮在线问答的现场复盘

做大模型私有化部署时，最怕的不是纯短对话慢，而是「长文档解析 + 实时多轮问答」混跑在同一个推理实例上。均值延迟看着永远岁月静好，但用户的体感差到极点。

### 1.1 一次看似平静的发布

那次故障发生在下午两点，模型是 Qwen2.5-14B-Instruct，单卡 A100-80GB，之前跑短问答时 QPS 稳在 25 左右，首字延迟（TTFT）P95 不到 350 ms。

新功能放量后，每分钟只多了十来个 10K Token 左右的长文档请求。按总量看占比不到 3%，但几乎每半分钟就会出现一次集体卡顿：正在流式吐字的短对话突然停住 1～2 秒，然后才继续往外蹦字。

### 1.2 为何均值正常却投诉多

打开监控复盘，我发现一个很有迷惑性的现象：平均 TTFT 只涨了 180 ms，看起来完全在容忍范围内；但 TTFT P99 和解码间隔（TPOT）P99 却翻了十倍以上。

原因很直接。在未开启分块 Prefill 的默认调度器里，一条长输入进入批处理时，引擎会把它的完整 prompt 一次性算完，期间所有正在生成下一 Token 的短请求只能被迫暂停等待。

用户对「偶尔卡住 3 秒」的厌恶，远大于「每次多等 50 ms」。所以优化目标非常明确：在不显著牺牲总吞吐的前提下，把长输入的计算打碎，让 TTFT 和 TPOT 曲线重新拉平。

## 二、预填充与解码争抢算力的本质

要调好参数，得先看懂 GPU 在 Prefill（预填充）和 Decode（解码）两个阶段的硬件瓶颈完全不同。如果用同一把尺子衡量两者，参数怎么调都会互相打架。

### 2.1 计算密集与访存密集

Prefill 阶段要一次性处理用户输入的成百上千个 Token，矩阵乘法并行度极高，属于典型的 **计算密集型（Compute-Bound）**。一条 8K 的输入往往会吃满 Tensor Core 好几百毫秒。

Decode 阶段每次只算 1 个新 Token，却要把前面所有历史的 KV Cache 从显存搬运一遍，属于典型的 **访存密集型（Memory-Bound）**。单看算力利用率很低，非常依赖把多个请求拼成一个大 Batch 来摊薄显存带宽开销。

传统调度器在这两者之间采取「非此即彼」的切换：要么整步跑长 Prefill，要么整步跑 Decode。于是只要来了一条超长请求，整个实例就进入了数百毫秒的「冻结窗口」。

### 2.2 分块调度的合并机制

vLLM 的分块 Prefill 思路其实很朴素：设置一个单步最大 Token 预算 `max_num_batched_tokens`。每步调度时，优先保障所有正在解码的请求（每个只占 1 个 Token 预算），再把剩余预算切分给排队的 Prefill 请求。

一条 8192 Token 的长输入，如果预算设为 2048，它就会被拆成 4 块依次在不同迭代步里算完。每算完 1 块，正在吐字的短请求都能顺带完成 1 次 Decode，用户肉眼几乎感知不到停顿。

下面这张流程图直观对比了传统阻塞式调度与分块 Prefill 混合调度的执行差异。

```mermaid
flowchart TD
    subgraph Old["传统调度：队头阻塞"]
        A1["短请求 Decode(1 tok)"] --> A2["长请求 Prefill(8192 tok) 霸占整步"]
        A2 --> A3["Decode 被暂停 400~800ms"]
        A3 --> A4["继续短请求 Decode"]
    end
    subgraph New["分块 Prefill：预算切分混合批"]
        B1["单步预算 max_num_batched_tokens=2048"]
        B1 --> B2["优先放入全部 Decode(例如 64 个=64 tok)"]
        B2 --> B3["剩余 1984 tok 分配给长请求分块"]
        B3 --> B4["单次前向同时推进 Prefill 与 Decode"]
    end
    Old -->|"切换开关"| New
```

这种混合批还有个隐藏红利：Prefill 负责把 Tensor Core 算力吃满，Decode 顺便搭便车完成访存，算力与显存带宽得到互补，很多场景下整体 GPU 利用率反而比分开跑更健康。

### 2.3 连续批处理边界演化

下表对比了我们在预发集群上验证过的三种调度策略。选择时不必盲目追求最激进的分块，要结合你的业务是偏向「极致交互体验」还是「离线批量吞吐」。

| 对比维度 | 关闭分块 Prefill | 分块 Prefill（保守预算） | 分块 Prefill（激进小块） |
| :--- | :--- | :--- | :--- |
| 典型 Token 预算 | 等于 `max_model_len` | 2048 ~ 4096 | 512 ~ 1024 |
| 短请求 TTFT 稳定性 | 差（易被长文拖死） | 良好（毛刺显著收敛） | 极佳（曲线接近平直） |
| 解码间隔 TPOT 抖动 | 严重（频繁卡顿） | 轻微（基本无感） | 极低（流式非常顺滑） |
| 长输入自身耗时 | 最短（一次算完） | 略增 5% ~ 12% | 增加 20% ~ 40% |
| 系统总吞吐 (tok/s) | 混合负载下较高但波动 | 最高或接近最优 | 下降 10% ~ 20% |
| 适用业务场景 | 纯离线批处理/同构短文 | 在线问答 + 偶发长文 | 语音对话/严控流式延迟 |

需要特别留意版本差异：在 vLLM 旧版 V0 引擎里，你需要显式传入 `--enable-chunked-prefill`；而在新版 V1 引擎中，分块 Prefill 已经作为默认调度行为开启，调优重心直接落在了 `max_num_batched_tokens` 上。

## 三、核心参数拆解与预算公式推导

很多同学照着网上的博客抄了一行启动命令，结果要么 OOM，要么短请求变快了但长文处理慢得像蜗牛。其实只要搞清三个核心参数之间的约束关系，就能算出一组很稳的起步值。

### 3.1 分块预算与并发上限

最核心的两个参数是 `max_num_batched_tokens`（单步批处理总 Token 上限）和 `max_num_seqs`（单步最大并发序列数）。

经验上，单步预算要同时满足下界与上界：下界不能低于 `max_num_seqs`（否则解码请求自己都塞不满一步，被迫排队）；上界则要看显卡单次前向的计算耗时是否还压在可接受的 TPOT 预算内。

在我的实践里，一套通用的起步公式是：先按业务允许的最大 TPOT 反推单步前向时长上限（例如希望 TPOT ≤ 50 ms，就确保整步算完不超过 45 ms），通常在 A100/H100 上对应 14B～32B 模型时，预算落在 `1024` 到 `4096` 之间最甜。

### 3.2 显存块与前缀缓存

另一个常被忽略的参数是 `--gpu-memory-utilization`。默认值 `0.90` 在开启分块后，因为需要为混合批预留少许激活值临时显存（activation memory），如果 `max_num_batched_tokens` 设得很大（如 8192+），容易在压测高峰贴边爆显存。

我习惯把 `gpu-memory-utilization` 先设为 `0.88`～`0.92`，确保 CUDA Graph 捕获档位覆盖日常并发。

如果你部署的是较新的 vLLM（0.7+ 或 V1），还可以同步打开 `--enable-prefix-caching`，把重复 System Prompt 与多轮历史直接跳过重算。

### 3.3 不同硬件的推荐区间

下面是我自己部署过几种主流显卡与模型组合的起步参数清单，你可以直接照着这个基线做压测扫描。

```bash
# vLLM 生产启动示例（A100-80GB 单卡 + Qwen2.5-14B-Instruct）
vllm serve /models/Qwen2.5-14B-Instruct \
  --served-model-name qwen25-14b \
  --dtype bfloat16 \
  --max-model-len 16384 \
  --enable-chunked-prefill \
  --enable-prefix-caching \
  --max-num-batched-tokens 2048 \
  --max-num-seqs 128 \
  --gpu-memory-utilization 0.90 \
  --swap-space 4 \
  --host 0.0.0.0 --port 8000
```

注：部署在 L4 或 RTX 4090 上时，`max-model-len` 与 `max-num-seqs` 需同步下调，并留意量化后的剩余显存。

| 硬件配置 | 模型规模（精度） | `max_model_len` | `max_num_batched_tokens` | `max_num_seqs` | 调优侧重 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1×L4 (24GB) | 7B/8B (AWQ/FP8) | 8192 | 1024 | 48 | 严控激活值与防抖动 |
| 1×A10 (24GB) | 7B/8B (INT4/FP8) | 8192 | 1024 | 32 | 显存紧凑保首字延迟 |
| 1×A100 (80GB) | 14B (BF16) | 16384 | 2048 | 128 | 延迟与吞吐黄金平衡 |
| 1×A100 (80GB) | 32B (AWQ/FP8) | 16384 | 2048 | 96 | 兼顾并发与 KV 容量 |
| 2×H100 (80GB) | 72B (FP8, TP=2) | 32768 | 4096 | 192 | 吃满算力兼顾长文 |

## 四、混合负载压测与关键指标观测

只用全短文跑出来的压测报告没有任何参考价值。调分块 Prefill，必须构造一套比例贴近真实线上的混合流量，并且把 P99 尾延迟而不是平均值放在第一优先级。

### 4.1 构造真实的混合流量

我一般按真实生产日志采样近七天的 prompt/output 长度分布。如果冷启动没有历史数据，可以按这个经典配比构造：80% 短对话（输入 300～800，输出 200）、15% 中长 RAG（输入 2K～4K，输出 300）、5% 超长文档（输入 8K～12K，输出 400）。

压测时务必打开 `stream=True` 并按真实到达率（例如泊松分布或固定 RPS）发压，不要用「发完一波再等下一波」的闭环压测，因为闭环会掩盖队列堆积和队头阻塞。

下面是我常用来摸底的轻量 Python 异步压测核心片段，直接记录首字时间（TTFT）与平均每 Token 间隔（TPOT）。

```python
import time, json

async def send_one(cli, prompt: str, max_tok: int):
    t0, first, last, n = time.perf_counter(), None, 0.0, 0
    body = {"model": "qwen25-14b", "stream": True, "max_tokens": max_tok,
            "messages": [{"role": "user", "content": prompt}]}
    async with cli.stream("POST", "http://127.0.0.1:8000/v1/chat/completions", json=body) as r:
        async for ln in r.aiter_lines():
            if ln.startswith("data: {"):
                if json.loads(ln[6:])["choices"][0]["delta"].get("content"):
                    now = time.perf_counter()
                    first = first or now
                    last, n = now, n + 1
    return ((first - t0) * 1000, (last - first) / max(n - 1, 1) * 1000) if first else (0.0, 0.0)
```

### 4.2 重点盯防五个延迟指标

看压测结果时，我只盯五个硬指标，缺一个都可能误判调优效果：

- **短请求 TTFT P99**：判断用户发问后多久看到第一个字，最容易被长文阻塞拖垮。
- **TPOT P99（每 Token 间隔）**：判断吐字是否一卡一顿，流式阅读体验的命门。
- **长请求总耗时 E2E P95**：防止预算切得太小，把长文档任务饿死。
- **系统总输出吞吐（output tok/s）**：评估单卡成本效率，确保没有用腰斩吞吐换延迟。
- **KV Cache 峰值使用率与抢占次数**：如果 `num_preemptions` 频繁增长，说明并发打爆了显存而非算力。

### 4.3 吞吐与尾延迟的帕累托

我在一台 A100-80GB 测试机上，用 Qwen2.5-14B（BF16）按「80% 短 + 15% 中 + 5% 8K 长」的 6 RPS 混合流做了四组对照，摘要输出如下：

```text
[bench] hardware=1xA100-80G model=Qwen2.5-14B rps=6 mix=80/15/5
mode=off          ttft_p50=210ms  ttft_p99=4680ms  tpot_p99=118ms  long_e2e=9.2s   out_tps=1180
chunk_bt=512      ttft_p50=195ms  ttft_p99=610ms   tpot_p99=28ms   long_e2e=15.4s  out_tps=940
chunk_bt=1024     ttft_p50=202ms  ttft_p99=790ms   tpot_p99=34ms   long_e2e=12.1s  out_tps=1095
chunk_bt=2048     ttft_p50=208ms  ttft_p99=1020ms  tpot_p99=43ms   long_e2e=10.3s  out_tps=1240
chunk_bt=4096     ttft_p50=225ms  ttft_p99=2140ms  tpot_p99=71ms   long_e2e=9.5s   out_tps=1265
```

把这组数据摊到表格里看，帕累托拐点非常明显。

| 调度参数配置 | 短请求 TTFT P50 | 短请求 TTFT P99 | TPOT P99 | 长请求 E2E | 输出吞吐 (tok/s) | 结论 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 关闭分块 | 210 ms | 4680 ms | 118 ms | 9.2 s | 1180 | 尾延迟彻底失控 |
| `max_num_batched_tokens=512` | 195 ms | 610 ms | 28 ms | 15.4 s | 940 | 延迟极稳但长文变慢 67% |
| `max_num_batched_tokens=1024` | 202 ms | 790 ms | 34 ms | 12.1 s | 1095 | 严控卡顿的交互优先档 |
| `max_num_batched_tokens=2048` | 208 ms | 1020 ms | 43 ms | 10.3 s | 1240 | 综合最优推荐档位 |
| `max_num_batched_tokens=4096` | 225 ms | 2140 ms | 71 ms | 9.5 s | 1265 | 吞吐略升但毛刺抬头 |

最后我们选了 `2048` 上线：TTFT P99 直接砍掉了 78%，TPOT P99 稳稳压在 45 ms 以内（相当于每秒超过 22 个 Token 的流畅阅读速度），总吞吐反而比关闭分块还高了 5%。

## 五、前缀缓存与路由策略协同优化

单靠分块 Prefill 解决的是「算力切碎不阻塞」，但如果能从源头少算一半 Prefill，延迟和成本还能再降一个台阶。这就是前缀缓存、长度分池和排队保护的组合拳。

### 5.1 开启前缀缓存省掉重算

在 RAG 和多轮对话场景里，同一批请求的 System Prompt、工具定义乃至同一份 PDF 的原文往往高度重合。开启 `--enable-prefix-caching` 后，命中前缀 KV Block 的部分完全不用再跑 Prefill，直接进入 Decode。

这里要顺带确认你的网关路由策略：如果前端有 4 个 vLLM 副本却用随机轮询，同一用户的第 2 轮对话有 75% 概率打到没有缓存的副本上。改成按 `session_id` 或文档哈希做一致性哈希路由，前缀缓存命中率能轻松从 15% 拉到 70% 以上。

### 5.2 按输入长度做分池调度

当线上超长输入（比如 32K～64K 合同审查）占比超过 10% 时，哪怕开了分块 Prefill，长请求持续占满 KV Cache 也会挤占短请求的并发槽位，触发抢占回退。

这时我会在网关层做一层简单的物理分池：按粗估 Token 数分流，`< 8K` 的进在线快池（预算 `1024`～`2048`，严控 SLA），`>= 8K` 的进长文慢池（预算 `4096`～`8192`，优先吃满吞吐）。两池各自独立扩容，互不拖累。

### 5.3 流式超时与排队保护

生产 K8s 部署里还有两个细节容易踩坑：一是忘记给容器挂载足够大的 `/dev/shm`，导致多卡张量并行（TP≥2）时 NCCL 通讯报错或抖动；二是 `readinessProbe` 误配成高频重接口，在长计算繁忙时把正常 Pod 摘流引发雪崩。

下面是一份经过生产打磨的 Deployment 关键片段，重点保留了共享内存挂载、优雅下线和轻量健康检查。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: vllm-qwen25-14b }
spec:
  template:
    spec:
      terminationGracePeriodSeconds: 60
      volumes:
        - { name: shm, emptyDir: { medium: Memory, sizeLimit: 16Gi } }
      containers:
        - name: vllm
          image: registry.internal/vllm-prod:0.8.4
          resources:
            limits: { nvidia.com/gpu: 1, memory: 64Gi }
          volumeMounts:
            - { name: shm, mountPath: /dev/shm }
          readinessProbe:
            httpGet: { path: /health, port: 8000 }
            periodSeconds: 10
            failureThreshold: 6
```

同时我会在镜像构建阶段固定 vLLM 与依赖版本，并关闭不必要的遥测与随机升级，确保灰度与生产完全一致。

```dockerfile
FROM vllm/vllm-openai:v0.8.4
ENV VLLM_NO_USAGE_STATS=1 \
    DO_NOT_TRACK=1 \
    NCCL_DEBUG=WARN \
    PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True
WORKDIR /workspace
EXPOSE 8000
HEALTHCHECK --interval=15s --timeout=5s --retries=3 \
  CMD python3 -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=3)"
```

`PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True` 能明显缓解混合变长场景下的显存碎片。

## 六、监控大盘构建与异常告警配置

分块 Prefill 上线后，绝不能只盯着 `nvidia-smi`。GPU 显存看起来还剩 10%，但业务可能已经在疯狂排队或者发生 KV 抢占了。

### 6.1 指标抓取与分桶设计

vLLM 原生在 `/metrics` 暴露 Prometheus 推理指标，重点抓四条曲线：TTFT 分位、TPOT 分位和等待队列（`vllm:num_requests_waiting`）。

KV Cache 使用率也要盯紧，不同版本指标名可能是 `vllm:gpu_cache_usage_perc` 或 `vllm:kv_cache_usage_perc`，接入时先查一次 `/metrics` 确认。

下面是我线上实际配置的一组 PrometheusRule 告警，兼顾及时性和防误报。

```yaml
groups:
  - name: vllm-chunked-prefill
    rules:
      - alert: VllmTtftP99High
        expr: histogram_quantile(0.99, sum by (le) (rate(vllm:time_to_first_token_seconds_bucket[5m]))) > 1.8
        for: 5m
        labels: { severity: warning }
      - alert: VllmTpotP99High
        expr: histogram_quantile(0.99, sum by (le) (rate(vllm:time_per_output_token_seconds_bucket[5m]))) > 0.06
        for: 5m
        labels: { severity: warning }
      - alert: VllmQueueBacklog
        expr: avg_over_time(vllm:num_requests_waiting[3m]) > 20
        for: 3m
        labels: { severity: critical }
```

### 6.2 定位队头阻塞的曲线

排查抖动时，我有一套省时的三步读图法。先看 `waiting` 队列和 TTFT 是否同步飙升，如果是，多半是预算不够或算力打满。

再看 KV Cache 是否顶到 95% 以上且 `num_preemptions_total` 上升，说明并发爆显存。如果前两者平静但 TPOT 拉高，通常是超长请求未分池或预算配太大。

下面这段 JSON 是我们 Grafana 看板里最常用的四个 PromQL 查询定义，直接导入面板即可联动观测。

```json
{
  "panels": [
    { "title": "TTFT P99", "expr": "histogram_quantile(0.99, sum by (le) (rate(vllm:time_to_first_token_seconds_bucket[5m])))" },
    { "title": "TPOT P99", "expr": "histogram_quantile(0.99, sum by (le) (rate(vllm:time_per_output_token_seconds_bucket[5m])))" },
    { "title": "KV Usage", "expr": "avg by (instance) (vllm:gpu_cache_usage_perc)" },
    { "title": "Waiting", "expr": "sum by (instance) (vllm:num_requests_waiting)" }
  ]
}
```

## 七、离线回放调优与线上灰度方案

参数不是一拍脑袋定死的，随着业务从「纯客服问答」演变成「长报告 + Agent 工具调用」，最佳分块预算也会悄悄偏移。

### 7.1 用日志重放校准参数

我每个月都会抽一个小时的高峰期匿名长度分布，离线跑一遍 `512 / 1024 / 2048 / 4096` 四档参数扫描，然后用下面这个小脚本自动筛选满足延迟 SLA 且吞吐最高的那一档。

```python
import json

SLA_TTFT_P99 = 1200.0
SLA_TPOT_P99 = 50.0

def pick_best(results_path: str) -> dict:
    rows = json.loads(open(results_path, encoding="utf-8").read())
    valid = [
        r for r in rows
        if r["ttft_p99_ms"] <= SLA_TTFT_P99 and r["tpot_p99_ms"] <= SLA_TPOT_P99
    ]
    if not valid:
        raise RuntimeError("no config satisfies SLA; consider adding replicas or length pool")
    best = max(valid, key=lambda r: r["out_tps"])
    return best
```

把这段逻辑接进季度压测流水线，就能及时发现「虽然代码没动，但用户越问越长，现有参数已经快扛不住了」的趋势。

### 7.2 金丝雀切流与回滚条件

真正切生产时，我习惯先在 1 个副本上改参数，切 10% 真实流量观察 24 小时，重点比对灰度 Pod 与基线 Pod 的 TTFT P99、TPOT P99、错误率和 OOM 重启次数。

一旦出现任何一项退化——例如 TPOT P99 高出基线 20% 持续 10 分钟、或者 5xx 错误率超过 0.5%——立即摘流回滚到上一个稳定的预算档位，不在高峰期盲调。

下表总结了四个典型业务场景的推荐策略，方便你在不同项目间快速迁移。

| 业务场景 | 典型输入长度 | 推荐预算档位 | 前缀缓存 | 是否分池 | 核心优化目标 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 实时语音/数字人 | 200 ~ 1K | 512 ~ 1024 | 开启 | 视情况 | 极低 TTFT 与 TPOT |
| 在线客服 + 轻量 RAG | 500 ~ 4K | 1024 ~ 2048 | 强烈开启 | 否（混跑即可） | 平衡首字抖动与吞吐 |
| 企业知识库（含 PDF） | 300 ~ 16K | 2048 | 强烈开启 | 建议按 8K 分池 | 消除长文队头阻塞 |
| 离线批量总结/打标 | 4K ~ 32K | 4096 ~ 8192 | 按需 | 独立慢池 | 压低单 Token 推理成本 |

## 八、六个高频坑与上线前检查清单

为了帮你少走弯路，我把团队在多个推理集群上踩过的六个高频坑，连同发版前的检查清单整理在最后。

### 8.1 生产踩过的六个高频坑

| 坑位 | 线上现象 | 根本原因 | 修复做法 |
| :--- | :--- | :--- | :--- |
| 1. 预算设得比并发还小 | 解码请求被拆批排队 | `max_num_batched_tokens < max_num_seqs` | 保证预算 ≥ `max_num_seqs` 且留余量 |
| 2. 盲目调小到 256/512 | 长文慢一倍、总吞吐骤降 | 每步算力吃不满，调度开销放大 | 用混合压测找 P99 与吞吐拐点 |
| 3. 照搬旧版冲突经验 | 误关前缀缓存白算几倍 | 忽略新版本 vLLM 已兼容两者 | 按实际部署版本核验并开启缓存 |
| 4. 只看均值不看 P99 | 大盘全绿但用户天天投诉 | 短请求均值掩盖长文毛刺 | 核心告警统一绑定 P99 尾延迟 |
| 5. 忽略 `/dev/shm` 与碎片 | 多卡运行几天后突发 OOM | 共享内存不足 + 变长显存碎片 | 挂载 16G shm 并开 `expandable_segments` |
| 6. 网关随机轮询 | 前缀缓存命中率不到 15% | 同会话打散到不同副本重算 | 按会话/文档做一致性哈希粘性路由 |

### 8.2 发布前十二项检查清单

| 维度 | 检查项 | 目标阈值 | 验证方式 |
| :--- | :--- | :--- | :--- |
| 启动配置 | 分块 Prefill 生效 | V0 显式开启 / V1 默认确认 | 启动日志检索 Scheduler 参数 |
| 启动配置 | 预算与并发关系合理 | `max_num_batched_tokens >= max_num_seqs` | 核对启动参数公式 |
| 启动配置 | 前缀缓存与路由匹配 | 同会话命中率 > 50% | 压测观察 prefix cache 指标 |
| 启动配置 | 显存比例留足余量 | 高峰峰值稳定不触发 OOM | `gpu-memory-utilization` 设为 0.88~0.92 |
| 压测验收 | 混合流量回放达标 | 含 5%+ 长文比例压测 15 分钟 | 执行流式压测脚本 |
| 压测验收 | TTFT P99 符合 SLA | 在线问答 ≤ 1.2s（视模型而定） | 统计压测 JSON 分位值 |
| 压测验收 | TPOT P99 流畅不卡顿 | ≤ 50 ms（约 ≥20 tok/s） | 观察流式输出间隔分位 |
| 压测验收 | 抢占次数可控 | `num_preemptions` 无持续攀升 | 核对 Prometheus 计数器 |
| 部署底座 | 共享内存与探针合理 | shm ≥ 8~16Gi，`/health` 轻探针 | 审查 K8s Deployment YAML |
| 监控告警 | 核心指标全部入盘 | TTFT/TPOT/Queue/KV 齐备 | 检查 Grafana 面板数据 |
| 灰度策略 | 支持快速回滚参数 | 保留上一版稳定配置与副本 | 确认 Deployment 滚动策略 |
| 边界保护 | 超长请求分池或限长 | 超过阈值走慢池或直接 413 拒绝 | 网关构造 32K 测试请求验证 |

分块 Prefill 不是什么玄学黑魔法，本质就是把昂贵的 Prefill 计算切成小片，让计算密集与访存密集任务在同一迭代步里握手言和。只要坚持用真实混合流量说话、盯住 P99 尾延迟、配齐前缀缓存与监控告警，在线问答和长文档完全可以在同一套集群上和平共处。
