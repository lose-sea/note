# 推理服务 CUDA Graph 调优实战：降低 Kernel 启动开销与显存代价

> 低并发大模型推理服务里，GPU 利用率长期卡在 19%，单步 0.8 秒的解码却要发 400 多个 Kernel，光 CPU 调度与显存分配就吃掉近 28% 延迟。
> 上线 CUDA Graph 后 TPOT 从 34.2ms 降到 19.8ms，但第一版全量分桶直接把 80GB 显卡撑爆溢出 17.6GB，被迫回退。
> 下面复盘我如何重做图分桶、静态缓冲与失败隔离，把显存增量压到 1.45GB 并稳定拿到 41% 的加速收益。

## 一、小批量推理的启动开销实测复盘

去年底接手一套 14B 对话与代码补全推理集群，硬件是 L40S 48GB，流量呈现明显的早高峰小批量特征：约 62% 的请求实际并发只有 1～4，最忙时段平均每步 decode 耗时高达 34.2ms。反观 GPU 计算单元利用率只有 19%～26%，明显不是算力不够。

### 1.1 延迟拆解与 Kernel 发射占比

我用 `nsys profile` 抓了 200 个连续 decode 步的时间线，问题立刻暴露：14B 模型 40 层结构，每步要依次发射 RMSNorm、QKV 投影、RoPE、FlashAttention、MLP 激活与残差加等约 460 个细碎 Kernel。

在 Batch=1 场景下，单个 Kernel 真实执行时间往往只有 3～12 微秒，但 CPU 端走一次 PyTorch Dispatcher 加 CUDA Driver 发射本身就要 4.5～6.8 微秒。叠加 Python 层动态分配临时张量触发的 `cudaMalloc` 抖动，纯调度和空泡时间占了整步延迟的 27.6%。

### 1.2 实测基线与业务诉求

业务方给的硬指标很清晰：Batch=4 下 TPOT P99 压到 25ms 以内，首字排队时间不恶化，单卡显存余量至少留出 4GB 给临时请求长上下文峰值。先跑出未改造的 Eager 基线，对比不同并发下的每步延迟：

| Batch Size | Eager TPOT均值 | CUDA Graph TPOT均值 | 降幅 | GPU利用率变化 |
| --- | --- | --- | --- | --- |
| 1 | 31.4ms | 17.6ms | -44.0% | 19% -> 34% |
| 2 | 32.1ms | 18.3ms | -43.0% | 24% -> 42% |
| 4 | 34.2ms | 20.1ms | -41.2% | 28% -> 49% |
| 8 | 36.8ms | 24.6ms | -33.2% | 41% -> 58% |
| 16 | 41.5ms | 34.9ms | -15.9% | 57% -> 66% |

趋势很清楚：并发越低，CUDA Graph 消除发射开销的红利越大；并发涨到 16 以上，Kernel 本身吃满计算单元，调度占比自然缩小，此时还要反过来权衡图分桶带来的显存成本。

进一步拆解流量分布后我们发现，早高峰 8 点到 10 点的请求里有七成是单轮问答或补全，输入长度在 300 到 1200 Token 之间波动。业务对首字延迟很敏感，却对单步几十毫秒的差距感知不强，因此优化目标必须同时照顾 TPOT P99 和显存余量两条红线，不能为了压均值牺牲长尾。

抓取基准指标的标准命令如下，我固定采集 3 个 warmup 请求后的 200 个稳定步，避免首步编译噪声干扰：

```bash
nsys profile \
  --trace=cuda,nvtx,osrt \
  --sample=cpu \
  --force-overwrite=true \
  -o ./profile_eager_b4 \
  python bench_decode.py --model qwen-14b --batch 4 --steps 200

nsys stats --report cuda_gpu_kern_sum,cuda_gpu_trace \
  --format csv ./profile_eager_b4.nsys-rep > eager_kern_sum.csv
```

## 二、CUDA Graph 捕获与重放原理

CUDA Graph 的本质是把一长串按固定依赖顺序执行的 CUDA Kernel、内存拷贝与流操作录制成有向无环图，提交时用一次 Host API 调用整图回放。理解它的生命周期，才能避开后面一长串崩溃和静默错误。

### 2.1 三段式捕获生命周期

实际接入必须严格经历三个阶段：预热、捕获、重放。预热至少在当前尺寸对应的 bucket 上跑 2～3 步，把 cuBLAS workspace、FlashAttention 内核和自定义融合算子全部初始化完毕；随后切到独立捕获流录图；线上请求只做静态张量写入与 `graph.replay()`。

图对象一旦录好，内部绑定的张量地址和显存池就被冻结，执行路径也固定不可变。只要线上遇到动态控制流分支（例如某个 batch 里部分请求提前出现 EOS 退出），就不能随意改写图内分支，只能在外层按桶调度或者回退 Eager。

```mermaid
flowchart TD
  R[Request Batch & SeqLen] --> B{Bucket Hit?}
  B -- No --> W[Run Warmup Eager on Capture Stream]
  W --> C[Capture Fn into CUDA Graph]
  C --> P[Store Graph in Bucket Pool]
  B -- Yes --> P
  P --> Cpy[Copy TokenIds / Positions / KV Metadata]
  Cpy --> Rep[Single graph.replay Call]
  Rep --> Out[Return Logits / Next Token]
  W -- Unsupported Op --> Fb[Fallback Eager Path]
  Fb --> Out
```

### 2.2 静态内存池约束条件

捕获期间所有中间激活都必须落在图专属的私有内存池里，PyTorch 默认会给每个捕获图分配独立的 graph memory pool。如果你按 1、2、4、8、16 和 32 个序列长度随便笛卡尔积建桶，几百张图各自占池子，几秒就能把显存吃干。

更隐蔽的是，图外代码如果拿到图内 pool 分配的引用，图回放后那块内存可能被下一次图外分配复用，表现为偶发数值乱码。因此我在工程里强约束：凡进入图的输入输出缓冲，全部由外层预分配并注册到静态张量表，绝不在捕获区间里新建临时持久化对象。

## 三、显存代价模型与分桶尺寸规划

很多教程只讲怎么录出一张图，不讲怎么控制显存上限。我在灰度上线当天就是因为桶表设计过密，单进程捕获 96 张图，KV 与激活池直接暴涨 17.6GB 触发 OOM，服务启动失败率飙到 41%。

### 3.1 显存占用估算公式

捕获前必须做显存预算闸门，不能等跑完第 60 个桶才撞墙。我的经验估算模型分三块：KV Cache 预留区在启动时已按最大并发算定；激活图池增量约等于 `单桶激活字节 * 桶数 * 0.85`；再加上 CUDA Graph 节点与私有池对齐碎片约 120MB。

以 14B 模型、BF16 精度、4096 上下文为例，Batch=8 单桶激活工作区大约 370MB。原本我设计了 6 档 Batch × 8 档 SeqLen 共 48 桶，光激活池就要 15GB；改为共享层级受限的 12 个复合桶后，激活池只增了 1.45GB。

```python
def estimate_graph_vram_mb(buckets: list[tuple[int, int]], per_batch_act_mb: float = 46.0, seq_factor: float = 1.0) -> dict:
    graph_pool_mb = 0.0
    for bsz, seq_len in buckets:
        eff_seq = min(seq_len, 2048) / 2048.0
        graph_pool_mb += per_batch_act_mb * bsz * eff_seq * seq_factor
    overhead_mb = len(buckets) * 18.0 + 120.0
    return {
        "bucket_count": len(buckets),
        "graph_pool_mb": round(graph_pool_mb, 1),
        "total_extra_mb": round(graph_pool_mb + overhead_mb, 1),
    }

BUCKETS = [(b, s) for b in (1, 2, 4, 8) for s in (512, 2048, 4096)]
print(estimate_graph_vram_mb(BUCKETS))
```

### 3.2 批量与序列分桶策略

分桶并非越细越好，也不是越粗越省。太粗会导致强行 Padding 到 4096，做大 Batch 时多算近 3 倍无效 Token；太细则图数量爆炸、显存翻倍、冷桶首次触发延迟毛刺。

我实测对比了四种典型分桶方案：连续整数桶、2 的幂次桶、按线上流量 P95 裁剪的稀疏桶，以及将 Batch 与长序列解耦的复合桶。最终选定了“小批量细、大批量粗、短上下文优先”的稀疏分桶表。

| 分桶方案 | 图数量 | 显存增量 | 填充浪费率 | 实测命中率 | 结论 |
| --- | --- | --- | --- | --- | --- |
| 全枚举笛卡尔积 | 48 | 15.8GB | 6.4% | 99.1% | 显存超标淘汰 |
| 仅固定 Batch=1..8 | 8 | 1.1GB | 31.5% | 92.0% | 长上下文浪费大 |
| 纯 2 的幂次方桶 | 16 | 3.6GB | 24.8% | 96.4% | 中段流量填充偏高 |
| 稀疏复合桶（最终） | 12 | 1.45GB | 9.8% | 97.3% | 显存与延迟平衡最佳 |

把分桶策略写成配置文件后，线上可以按流量统计隔天滚动回刷，不用改推理主代码：

```yaml
cuda_graph:
  enabled: true
  warmup_iters: 3
  max_capture_buckets: 14
  decode_buckets:
    - [1, 512]
    - [1, 2048]
    - [2, 512]
    - [2, 2048]
    - [4, 512]
    - [4, 2048]
    - [4, 4096]
    - [8, 1024]
    - [8, 4096]
    - [12, 512]
  fallback_on_miss: eager
  graph_pool_fraction: 0.85
```

## 四、静态缓冲与输入拷贝低开销改造

录好图还没完，很多团队接完 CUDA Graph 只快了 10%，一查原因竟是每次回放前重新 `torch.tensor(token_ids).to(device)`，新张量地址和图里录死的地址对不上，干脆退回了 Eager 或重拷整块显存。

### 4.1 预分配静态输入输出缓冲

正确的姿势是在建桶时就为每个桶预分配固定形状的静态缓冲：`static_input_ids`、`static_positions`、`static_attn_mask` 与 `static_logits`。线上请求到来时，只把有效 Token 写进对应行的前 `real_len` 位置，剩余槽位复用上一轮或填 pad，并确保输入显存地址全程不变。

拷贝动作尽量走 `copy_` 并避免触发 Python 侧临时列表构造。对 `past_key_values`，我们直接把静态 KV 切片视图传入图内，图外更新只覆写尾部 1 个位置，每步省去约 0.9ms 的显存整理时间。

```python
class StaticDecodeBuffer:
    def __init__(self, device, max_batch: int, max_seq: int, vocab_size: int):
        self.input_ids = torch.zeros((max_batch, 1), dtype=torch.long, device=device)
        self.positions = torch.zeros((max_batch, 1), dtype=torch.long, device=device)
        self.out_logits = torch.empty((max_batch, vocab_size), dtype=torch.bfloat16, device=device)

    def fill(self, token_ids: torch.Tensor, positions: torch.Tensor) -> None:
        bsz = token_ids.shape[0]
        self.input_ids[:bsz].copy_(token_ids.unsqueeze(-1), non_blocking=True)
        self.positions[:bsz].copy_(positions.unsqueeze(-1), non_blocking=True)
```

### 4.2 异步拷贝与图重放封装

图重放本身只负责 GPU 工作，但它前面如果夹着不必要的 `torch.cuda.synchronize()` 或 `.item()` 日志取值，就会把异步流水线打断。我把每步路径彻底改成：H2D 异步写缓冲，单流 `graph.replay()`，再对输出只取下一个 Token 索引并在独立 CUDA Stream 上发起采样。

封装层还会做两件事：一是捕获前把 RNG 状态固定或托管，避免采样随机流冲突；二是对回放后数值做低频抽检，防止静默 NaN 上线无人察觉。

```python
import torch.nn.functional as F

def replay_graph(graph, buf, token_ids, positions, stream) -> torch.Tensor:
    with torch.cuda.stream(stream):
        buf.fill(token_ids, positions)
        graph.replay()
        return buf.out_logits[: token_ids.shape[0]]

def try_dispatch(pool, token_ids, positions, stream):
    bsz, real_seq = token_ids.shape
    for (cap_b, cap_s), entry in pool.items():
        if bsz <= cap_b and real_seq <= cap_s:
            if cap_b > bsz:
                pad = (0, 0, 0, cap_b - bsz)
                token_ids = F.pad(token_ids, pad)
                positions = F.pad(positions, pad)
            out = replay_graph(entry.graph, entry.buf, token_ids, positions, stream)
            return out[:bsz]
    return None
```

## 五、图捕获失败的典型陷阱与隔离

CUDA Graph 最折磨人的地方在于报错现场经常远离真正病因：有时是捕获结束才抛 `capture_error`，有时是在第一次 `replay` 后才出现结果错位。上线初期我遇到过三种高频异常，后来总结成一套捕获护栏。

### 5.1 捕获期算子与同步陷阱

第一类是捕获期调用带 CPU 同步的算子，比如 `cudaMemcpy D2H`、`tensor.item()`、条件判断依赖 GPU 数值的动态 if 分支；这类操作在 `capture_stream` 里会直接报非法操作。

第二类是第三方自定义算子内部偷偷做隐式 `cudaStreamSynchronize` 或调用默认流。即使捕获侥幸通过，回放时也会串流导致数据脏读。解决办法是把所有自定义 Kernel 统一审核流参数，禁止硬编码 `nullptr` 默认流。

### 5.2 预热步数与流隔离规范

我踩过最疼的一次坑是预热步数不够：自定义量化算子首次执行会做 JIT 编译并分配 workspace，捕获录进去的是一个尚未初始化的空壳，回放时偶发输出全零。现在强制要求 `warmup_iters >= 3`，且预热必须跑在与捕获完全相同的前向路径上。

捕获过程也要放到独立 `torch.cuda.Stream()` 中执行，前后统一定位 `graph.capture_begin()` 与 `graph.capture_end()`，严禁在默认流混跑其他请求。任何单桶捕获异常都应该被隔离并记录原因，自动降级到 Eager，而不是让整个 Worker 进程起不来。

在工程落地中我们还加了一条兜底超时机制：单桶捕获如果超过 800 毫秒仍未完成，就主动中止并标记为不可用，避免某个异常算子卡死整个服务启动流程。同时把建图过程放到后台预热线程，主进程先以 Eager 模式承接流量，等所有桶全部捕获完毕再原子切换开关，这样发版期间既不丢请求也不拉长启动时间。

```text
[cuda-graph-init] model=qwen-14b device=L40S(48GB) total_buckets=10
[bucket 0: 1x512]  warmup=3 capture=4.2ms pool=14.8MB status=OK
[bucket 6: 4x4096] warmup=3 capture=11.7ms pool=342.1MB status=OK
[bucket 7: 8x1024] warmup=3 capture=cuBLAS workspace sync detected -> FALLBACK_EAGER
[summary] captured=9 fallback=1 est_vram_delta=1.45GB startup_sla=18.2s/20s
```

## 六、动态维度与投机解码图管理策略

推理服务上线后不可能永远静态。新会话 Prefill 阶段长度动态、流式输出步数递增、开启投机解码后每步验证 Token 数在 1～5 之间变化，这些都会冲击静态图假设。

### 6.1 Padding 浪费与分桶粒度

对于流式解码中的动态 Batch，我们维护一个 5ms 微批聚合窗口，把当前排队请求凑成接近整桶的批次，再向上吸附到最近的 Batch 桶。当真实并发只有 5 时，若硬凑到 8 会导致 37.5% 算力浪费，这时宁可退一档到 6 或 8 的动态小桶，配合按流量波动动态微调。

我们在压测里对比过不做微批聚合与开启 5ms 聚合窗口的差异：虽然聚合会让平均首字时间多等约 2.5ms，但整体吞吐提升接近两成，整桶命中率从 84% 升到了 97% 左右。对于交互型对话接口，我们只在排队长度超过阈值时才触发聚合，避免空闲时段平白引入额外等待。

序列维度上，只有超过 2048 的长上下文会话才吸附到 4096 桶；绝大多数 512 以内的会话永远留在轻量短桶，实测把整体 Padding 浪费压到 9.8%。对超过最大桶的突发超长请求，直接走 Eager 兜底避免被迫重录超大图。

### 6.2 投机解码与前缀图复用

启用投机采样后，Verifier 每步要同时校验 Draft 模型提议的 `K+1` 个候选 Token，常见 K 取值有 3、4、5。我分别为 `K=3` 与 `K=5` 建立独立验证桶，而不再试图用同一张图拼动态掩码，因为动态掩码在 PyTorch 中极易触发图断裂。

另外，Prefill 阶段虽然输入长度千差万别，但固定块或前缀公共部分的图复用依然有效。我们只对高频系统提示词长度的几个公共前缀实现分块捕获，收益不大就果断放弃 Prefill 图化，把显存预算全部让给 Decode 阶段。

分桶表还需要随模型与业务流量滚动演进。我们每周会离线汇总一次最近七天的 Batch 与序列长度分布，把命中率低于 1% 的冷桶删掉，把突增的新高峰补进候选列表，再通过灰度节点验证显存占用与首步时延。整个更新流程只改 YAML 配置，不需要重新发版，回滚也只需切回上一版配置。

```python
SPEC_BUCKETS = {3: None, 5: None}

def build_spec_buckets(model, sample_batch, sample_pos, stream):
    for draft_k in (3, 5):
        bsz, seq = sample_batch.shape
        dummy_toks = sample_batch.repeat_interleave(draft_k + 1, dim=0)
        dummy_pos = sample_pos.repeat_interleave(draft_k + 1, dim=0)
        for _ in range(3):
            _ = model(dummy_toks, dummy_pos)
        g = torch.cuda.CUDAGraph()
        with torch.cuda.stream(stream):
            torch.cuda.synchronize()
            with torch.cuda.graph(g, stream=stream):
                out = model(dummy_toks, dummy_pos)
        stream.synchronize()
        SPEC_BUCKETS[draft_k] = (g, dummy_toks, dummy_pos, out)
    return SPEC_BUCKETS
```

## 七、六个高频坑与线上排障对照

CUDA Graph 调优没有银弹，真正的故障大多出在“图外环境变了但图内还以为没变”。下面六个坑全部来自我们两轮线上事故复盘，每一项都配了监控和快速止损方案。

我最深的体会是：只要发现 CUDA Graph 带来偶发数值错误或显存泄漏，先查两件事——有没有对象跨 pool 生命周期引用、有没有在捕获前漏掉某条预热分支。超过 80% 的诡异问题都在两分钟内可定位。

还有一点别忽视监控指标：故障往往先表现为“命中率正常但输出困惑度突变”或“图回放耗时某小时突然跳涨 3ms”。必须把命中率、回放耗时和精度抽检一起放进灰度门禁。

### 7.1 六个高频坑排障表

| 坑位 | 线上症状 | 根因定位 | 处理动作 | 恢复效果 |
| --- | --- | --- | --- | --- |
| 1. 输入地址变化 | 自动回退 Eager 无加速 | 回放前新建张量地址不匹配 | 改造为预分配静态缓冲原地 copy | 命中率升至 97.3% |
| 2. 桶过多爆显存 | 启动阶段 OOM 退出 | 48 桶独立池叠加超 48GB | 裁剪为 12 稀疏复合桶 | 显存增量降至 1.45GB |
| 3. 预热不足空壳图 | 首次请求输出全零或 NaN | JIT 算子在工作区未就绪前捕获 | 强制 warmup>=3 并预编译算子 | 零值异常清零 |
| 4. 隐式同步串流 | 偶发乱序与延迟飙升 | 自定义 Kernel 写默认流 | 全部算子显式传入 capture_stream | 串流脏读消失 |
| 5. Padding 过高 | 高并发吞吐反降 11% | 请求长度短却吸附到 4096 桶 | 增设短桶并做 5ms 微批凑整 | 吞吐回升 19% |
| 6. 未监控回退率 | 升级后性能悄悄退化 | 新算子触发捕获失败静默降级 | 增加 fallback 率与告警看板 | 异常 2 秒内告警 |

为了把图命中率和延迟收益量化到小时粒度，我们在推理观测库中加了一张明细表，用 SQL 直接对比 Eager 与 Graph 路径：

```sql
SELECT
  date_trunc('hour', ts) AS hour_bucket,
  path_mode,
  count(*) AS req_cnt,
  round(avg(tpot_ms), 2) AS avg_tpot_ms,
  round(quantile(0.99)(tpot_ms), 2) AS p99_tpot_ms,
  round(sum(latency_saved_ms) / 1000.0, 1) AS saved_sec
FROM llm_decode_metrics
WHERE ts >= now() - INTERVAL '24 hours'
GROUP BY 1, 2
ORDER BY 1 DESC, 2;
```

## 八、上线前检查清单与压测收益验证

整套改造跑了三周，从最初的 96 桶翻车到最后 10 桶稳定上线，我们总结出一套发布前必须逐条核对的检查表。任何修改模型结构、更换推理框架版本或新增算子包的发布，都得重新走一遍。

### 8.1 上线前检查清单

- [ ] 用 `nsys` 确认目标 Batch 的 Kernel 发射间隙占比确实大于 15%，否则优先调优融合算子。
- [ ] 跑完显存估算脚本，确保所有桶的激活池增量加预留缓冲不超过剩余显存 65%。
- [ ] 确认所有输入输出张量均为建桶预分配的静态缓冲，线上路径无临时张量分配。
- [ ] 确认每个桶预热步数不少于 3 步，且预热与捕获处于同一计算路径。
- [ ] 确认捕获与回放使用显式流隔离，禁止任何算子隐式同步默认流。
- [ ] 确认分桶表覆盖线上 P95 Batch 与序列分布，Padding 浪费率低于 12%。
- [ ] 确认单桶捕获失败可隔离降级到 Eager，且启动耗时不超过 SLA 上限。
- [ ] 确认监控大盘同时上报图命中率、回退率、TPOT P99 与显存私有池占用。
- [ ] 确认抽检对比 Eager 与 Graph 的 Top-1 输出一致率高于 99.95%，排除数值漂移。
- [ ] 确认压测覆盖 Batch=1、4、8 与突发长上下文场景，回滚开关可一键关闭 CUDA Graph。

### 8.2 吞吐延迟与显存收益

最终上线版本只捕获了 10 个 Decode 桶，显存增量仅 1.45GB，比初版方案的 15.8GB 缩减了 90.8%，给长上下文突发流量留出 5.2GB 安全余量。在早高峰真实流量回放压测中，Batch=4 场景的 TPOT P99 从 36.4ms 降到 21.3ms，降幅达 41.5%。

单卡 QPS 从 28.6 提升到 39.4，整集群等效扩容 37.7%，省下的 6 张 L40S 节点预算远超两周研发投入。负责人最关心的首字延迟也没有因为启动建图变差，通过后台异步预热，服务就绪时间稳定在 18.2 秒以内。

另外有一个容易被忽略的细节是图对象的生命周期管理。当推理引擎动态重载 LoRA 权重或切换模型版本时，旧图里录制的指针会立刻失效，必须按先排空在途请求、再释放旧桶、最后重建新桶的顺序操作。我们在灰度环境反复演练过这套热更新流程，确保线上扩缩容和权重切换期间不会出现半途重放旧图的脏数据。

回头看，CUDA Graph 不难写，难的是克制“把所有尺寸都录成图”的冲动。先量化调度开销，再用预算约束分桶，最后用静态缓冲和失败隔离兜底，这套组合拳在任何主流 LLM 推理框架里都能复用。
