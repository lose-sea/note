# vLLM 推理加速深度剖析：PagedAttention 显存管理、连续批处理与高并发吞吐调优实战

> 把 32B 模型用 HuggingFace 跑起来只需 10 行代码，但要让它在百路并发下把首字延迟压到 1.2 秒内、吞吐翻 10 倍且不 OOM，靠的不是堆显卡，而是把显存碎片、调度空洞和带宽瓶颈一层层剥干净。

许多团队上线 vLLM 时只复制一条 `vllm serve` 命令就投入生产，高峰期却频繁撞上 OOM、流式输出周期性卡顿、或者 QPS 涨不动而 GPU 利用率剧烈抖动。根因高度一致：**大模型自回归推理天然是算力与显存带宽严重撕裂的负载**。本文从硬件瓶颈切入，算清 7B/32B/70B 的 KV Cache 显存账本，拆解 PagedAttention、连续批处理、Chunked Prefill、Prefix Caching 与投机采样，最后落到生产参数调优、压测闭环与 6 个高频深坑。

---

## 一、大模型推理为什么这么慢又吃显存：Prefill 计算瓶颈 vs Decode 显存带宽瓶颈

一次大模型推理在 GPU 上经历两个物理特性截然相反的阶段：

### 1. Prefill（预填充）：计算密集型（Compute-Bound）

用户输入长度为 $S$ 的 Prompt（如 4096 Token）时，模型把全部 Token 拼成矩阵，在各层并行完成 GEMM 矩阵乘和注意力计算，吐出第 1 个 Token 并写入 KV Cache。权重只从 HBM 读一次却服务 $S$ 个 Token，算术强度高达数百至上千 FLOPs/Byte。以 NVIDIA A100-80GB SXM（312 TFLOPS FP16，2039 GB/s 带宽）为例，Roofline 拐点约 **153 FLOPs/Byte**；H100-80GB SXM（989 TFLOPS，3350 GB/s）拐点抬升至 **295 FLOPs/Byte**。只要输入超过几百 Token，Prefill 就能轻松把 Tensor Core 吃满。

### 2. Decode（解码）：显存带宽密集型（Memory-Bandwidth-Bound）

进入逐字生成的 Decode 阶段后，自回归依赖要求每次前向传播只能处理 **1 个新 Token**。线性层从 GEMM 退化为 GEMV：每算 1 个 Token 都必须把几十 GB 的全部权重和历史 KV Cache 从 HBM 完整搬进片上 SRAM，算术强度骤降至接近 **1 FLOP/Byte**。

算一笔硬账：在单卡 A100-80GB（有效带宽按 1800 GB/s 计）上跑 FP16 的 32B 模型（权重约 64 GB），即便算力无限大、计算耗时为 0，单请求仅搬运权重就需要：

$$t_{\text{read}} = \frac{64\text{ GB}}{1800\text{ GB/s}} \approx 35.5\text{ ms}$$

单请求极限生成速度被 HBM 带宽锁死在 **28 tokens/s**，此时 Tensor Core 利用率不足 2%，算力几乎全程空等数据搬运。

### 3. 核心矛盾：批处理与显存墙的正面相撞

把带宽瓶颈转化为算力吞吐的唯一解法是 **Batching（批处理）**：把 $B$ 个并发请求的当前 Token 凑成一批，权重只读一次同时算 $B$ 个请求，算术强度放大 $B$ 倍。当 $B$ 逼近 64～128 时，单卡总吞吐可飙升至 1500+ tokens/s。但现实立刻泼来冷水：**$B$ 还没涨到 32，显存先被随上下文线性膨胀的 KV Cache 撑爆了。** 推理引擎真正的核心命题，就是如何用有限显存装进尽可能大的有效 Batch，同时不让长请求拖垮短请求。

---

## 二、KV Cache 显存账本怎么算：用 7B / 32B / 70B 模型的具体数字算清显存碎片到底浪费了多少

上线前必须先算清 KV Cache 账本。单个 Token 的 KV Cache 占用遵循精确公式：

$$\text{KV}_{\text{per\_token}} = 2 \times L \times n_{\text{kv\_heads}} \times d_{\text{head}} \times \text{sizeof}(\text{dtype})$$

其中 `2` 代表 Key 和 Value 两份张量，$L$ 为层数，$n_{\text{kv\_heads}}$ 为 KV 头数（现代模型普遍采用 GQA 分组查询注意力），$d_{\text{head}}$ 通常为 128，FP16 占 2 字节、FP8 占 1 字节。

### 1. 主流开源模型 KV Cache 实算对比

| 模型规格 | 层/KV头/$d$ | FP16权重 | 单Token KV | 4K KV | 32K KV | 80GB 单卡并发参考（8K） |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Qwen2.5-7B** | 28/4/128 | ~15.2 GB | **56 KB** | 224 MB | 1.75 GB | 理论 ~110 路 |
| **Qwen2.5-32B** | 64/8/128 | ~65.5 GB | **256 KB** | 1.00 GB | 8.00 GB | 仅余 ~6 GB，仅 **2~3 路** |
| **Llama-3.1-70B** | 80/8/128 | ~140 GB | **320 KB** | 1.25 GB | 10.0 GB | 需 2×80G(FP8) 或 4×80G |
| *旧版 MHA 13B* | *40/40/128* | *~26.0 GB* | ***800 KB*** | *3.13 GB* | *25.0 GB* | *无 GQA 膨胀极恐怖* |

以 **Qwen2.5-32B** 为例：权重做 FP8 量化降至 ~33 GB 后，80GB 卡按 `0.90` 利用率扣除激活峰值，净 KV 空间约 38 GB。平均上下文 8K（2 GB/路）理论可跑 **19 路**；拉到 32K（8 GB/路）则物理上限只剩 **4 路**。

### 2. 传统连续显存分配到底浪费了多少？

传统推理框架要求单请求 KV 占据**连续物理显存**，变长生成下滋生三类碎片：
1. **预留碎片**：未知最终生成长度，只能按 `max_model_len` 提前占位，生成前半程大量槽位空置。
2. **内部碎片**：多数对话几百 Token 即遇 `EOS`，按 8K 预分配导致超 90% 显存白占。
3. **外部碎片**：不同长度请求释放后留下零散空洞，总空闲够却拼不出连续大块，提前排队或 OOM。

vLLM 论文（SOSP 2023）实测指出：**传统连续分配下有效 KV 仅占 20%～38%，高达 60%～80% 显存被碎片吞噬**，32B 理论 19 路容量被直接砍到只剩 4～6 路。

---

## 三、PagedAttention 底层原理：借鉴操作系统虚拟内存分页的 Block Table、按需分配与 Copy-on-Write 共享机制

vLLM 把操作系统成熟了半个世纪的**虚拟内存分页**搬进 GPU 显存管理和 Attention 算子，彻底打破 KV Cache 必须物理连续的枷锁。

### 1. 操作系统虚拟内存与 PagedAttention 映射对照

| OS 概念 | PagedAttention 机制 | 核心工程收益 |
| :--- | :--- | :--- |
| 虚拟地址 | 逻辑 KV 序列（Logical Blocks） | 逻辑连续，模型零改动 |
| 内存页 | 固定 KV Block（默认 16 Token） | 物理块等大，外部碎片归零 |
| 物理页帧 | HBM 物理 KV Block 池 | 池化复用，告别高频分配 |
| 页表 | Block Table（逻辑→物理映射） | 极低开销 O(1) 非连续寻址 |
| 写时复制 | 引用计数 + 分叉时按需拷贝 | 多分支采样与前缀零拷贝共享 |

### 2. Block Table 映射与 CoW 共享示意

当两个请求（或 `n=2` 并行采样）共享系统提示词前缀时，映射关系如下：

```text
Req A (逻辑)   Block Table A    GPU 物理 Block 池
[0: Sys ] --> [ Phy #7  ] --> +--------------------+
[1: User] --> [ Phy #12 ] --> | #7  [Sys,  ref=2]  | <--+
[2: GenA] --> [ Phy #3  ] --> | #12 [User, ref=2]  | <-+|
                              | #3  [GenA, ref=1]  |   ||
Req B (共享)   Block Table B   | #5  [Free Pool]    |   ||
[0: Sys ] --> [ Phy #7  ] ----| #19 [CoW B, ref=1] |   ||
[1: User] --> [ Phy #12 ] ----+--------------------+   ||
[2: GenB] --> [ Phy #19 ] (写入发现ref>1，分配#19拷贝) --++
```

三大硬核收益：
- **碎片压至 4% 以内**：按需以 16 Token 为粒度申块，仅最后未满尾块存在平均 8 Token 损耗，显存利用率跃升至 **96%+**。
- **非连续算子访存**：自研 PagedAttention Kernel（现融合 FlashAttention-2/3 与 FlashInfer）按 Block Table 跳址加载 K/V 做 Online Softmax；`block_size=16/32` 兼顾 Warp 合并访存与低尾块浪费。
- **Copy-on-Write（写时复制）**：`n > 1` 采样或 Beam Search 共享前缀物理块并递增 `ref_count`，仅写入 `ref_count > 1` 的块时才复制尾部，实测额外省 **30%～55%** KV 显存。

### 3. 物理块耗尽时的抢占：Swap vs Recomputation

突发流量掏空 Block 池时，vLLM 按 LIFO 抢占最新请求释放物理块，恢复分 **Swap（经 PCIe 换出 CPU）** 与 **Recomputation（丢弃 KV，空闲时拼回 Prompt 重算 Prefill）**。现代 GPU 默认用 Recomputation：PCIe Gen4 x16 有效带宽仅 ~25 GB/s，2 GB KV 往返需 160 ms+，往往不如直接重算 Prefill 快。注意：**频繁抢占即过载警报，绝非健康常态。**

---

## 四、Continuous Batching（连续批处理）与 Chunked Prefill：告别静态批处理木桶效应，把 TTFT 和 TPOT 同时压下来

解决显存碎片后，吞吐的第二大杀手是**调度空洞**。

### 1. 静态批处理木桶效应 vs 迭代级连续批处理

静态批处理把一批请求打包送进 GPU，必须等最长的那个请求吐出 `EOS`，早结束的短请求只能空占显存做 Padding 陪跑，吞吐被最长木板拖死。

vLLM 落地的 **Continuous Batching（迭代级调度）** 将调度粒度细化到**每生成 1 个 Token 的单步迭代**：每步结束立刻踢出已完成请求、瞬间释放其 KV Blocks，并马上从等待队列补入新请求。借助 PagedAttention，不同进度的序列可在同一 Batch 无缝混跑，将端到端吞吐直接拉高 **5～10 倍**。

### 2. 隐藏杀手：长 Prompt Prefill 引发的流式卡顿毛刺

早期连续批处理采用“Prefill 优先”：新来一个 16K Token 长请求时，调度器暂停所有活跃 Decode，独占 GPU 花 1 秒算完整个 Prefill 再恢复 Decode。在线用户看到的现象就是**打字机正流畅输出，突然僵死 1 秒多再继续刷**——平均 TPOT 看似正常，**P99 ITL（Token 间延迟）却飙到秒级**。

### 3. Chunked Prefill（分块预填充）：Decode 搭便车的双赢设计

vLLM 引入的 **Chunked Prefill**（`--enable-chunked-prefill`，V1 引擎已默认开启）用极巧的预算切分彻底根治了延迟毛刺：

1. **大块拆小**：受 `--max-num-batched-tokens`（如 2048）限制，将 16K Prompt 拆成 8 个 ~2000 Token 的小块分步推进。
2. **Decode 搭便车（Piggybacking）**：每步先给所有活跃 Decode 请求各留 1 Token 预算（如 48 个并发占 48 Token），余下 2000 Token 预算塞给待处理的 Prefill Chunk，**拼在同一个混合 Batch 里一次前向算完**。

从 Roofline 视角看，48 个 Decode Token 搭着 2000 Token Prefill Chunk 的权重读取顺风车，几乎零额外带宽成本就把当步文字吐了出来：**流式输出全程丝滑，P99 ITL 从秒级骤降至 40～60 ms，GPU 算力利用率反而更高。**

> **超大规模演进**：百卡级长文本集群若需极致隔离 TTFT 与 TPOT，可进一步采用 **PD 分离架构（Prefill-Decode Disaggregation）**，用独立高算力节点专跑 Prefill 并经 RDMA/NVLink 传 KV 给 Decode 节点；对绝大多数中小集群，调好单机 Chunked Prefill 即可拿到 90% 红利。

---

## 五、Prefix Caching（前缀缓存）与 Speculative Decoding（投机采样）：多轮对话与 Agent 场景的免费加速红利

### 1. Automatic Prefix Caching（APC 自动前缀缓存）

生产环境中大量前缀高度重复：Agent 每次调用都要带 3K～6K Token 的固定 System Prompt 与 JSON Tool Schema；多轮对话第 10 轮与第 9 轮历史重合率超 90%；文档问答对同一份长材料连续追问。

开启 `--enable-prefix-caching` 后，vLLM 对每个满块计算链式哈希：

$$\text{Hash}(\text{Block}_i) = \text{SHA256}\big(\text{Hash}(\text{Block}_{i-1}) \;\Vert\; \text{TokenIDs}(\text{Block}_i)\big)$$

它最精妙之处在于**零额外显存占用**：请求结束释放物理块时并不清零，而是保留哈希挂入空闲链表；新请求命中哈希直接零毫秒复用跳过 Prefill，显存紧张时按 LRU 自动覆盖最久未用块。

> **头号避坑点**：不少团队开了 APC 监控命中率却是 **0%**，九成是因为在 System Prompt **最开头**拼了动态时间戳或 `request_id`！链式哈希只要第 1 块变了一个字，后面全盘失效。务必把静态规则与 Tool Schema 置顶，动态信息挪到末尾或 User Message。

### 2. Speculative Decoding（投机采样）：打破低并发带宽墙

连续批处理拉高的是高并发总吞吐，而投机采样专治中低并发下的单请求龟速：先由极小草稿模型（如 0.5B/1.5B）、EAGLE/Medusa 预测头或零额外显存的 **N-gram Prompt Lookup** 快速连猜 $k$ 个 Token，再交由大模型**单次前向并行验证**。在低并发带宽受限时，验证 5 个 Token 与生成 1 个 Token 搬运权重耗时几乎相同，配合严格拒绝采样可在**数学 100% 无损输出分布**前提下实现 **1.8～2.5x** 提速。

**生产铁律**：代码补全、文档改写、RAG 引用（N-gram 命中率极高）及低并发 VIP 对话强烈推荐开启；但**高并发算力打满的场景切勿盲开**，额外校验草稿 Token 会反噬有效算力导致总吞吐倒退。

---

## 六、生产部署核心参数逐项拆解与量化（AWQ / FP8）选型表

### 1. 六大核心参数实战解析

- **`--gpu-memory-utilization`（默认 `0.90`）**：启动加载权重并 Profiling 最大批量激活峰值后，将 `总显存×比例 - 权重 - 激活峰值` 全划为 KV 池。文本建议 **`0.88～0.92`**，多模态 `0.82～0.85`；忌设 `0.98`，易因 PyTorch/NCCL 缓冲爆 OOM。
- **`--max-model-len`**：**上线必改！** 业务上限 8K/16K 却留默认 128K 会导致激活 Profiling 白吃数 GB 显存，按 P99.9 长度加 20% 余量封顶即可。
- **`--max-num-seqs` 与 `--max-num-batched-tokens`**：分别限制并发请求数与单步前向总 Token 预算。开 Chunked Prefill 后，低延迟交互设 `1024～2048` 稳住 P99 ITL；离线高吞吐设 `4096～8192` 吃满算力。
- **`--tensor-parallel-size`（TP）vs 多副本（DP）**：TP 每层两次 `AllReduce`，无 NVLink 的 PCIe 卡通信损耗达 30%～40%。**黄金原则：单卡装得下且 KV 够用坚决跑单卡多副本 + 网关负载均衡；仅单卡装不下或具 NVLink 且追极速才开 TP。**
- **`--kv-cache-dtype fp8`**：Hopper/Ada 卡上将 KV 压为 FP8（E4M3）可令 **KV 容量翻倍**，常规对话精度几乎无损；数学或超长精准检索上线前建议先跑评测集验证。
- **CUDA Graph 与 `--enforce-eager`**：默认 CUDA Graph 消除小 Batch Kernel 启动开销提速 15%～30%，`--enforce-eager` 仅排错应急用，生产勿开。

### 2. 生产量化方案选型对比表

| 量化方案 | 精度 | 显存压缩 | 最佳硬件 | 低并发表现 | 高并发表现 | 选型建议 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **BF16/FP16** | W16A16 | 1.0x | 全系列 | 基准 | 基准 | 零精度损失，显存充裕或强合规首选 |
| **FP8（推荐）** | W8A8 | ~2.0x | H100/H20/L40S/4090 | 优秀 | **极佳（原生FP8核）** | **现代 GPU 首选**，近乎无损且高低并发通吃 |
| **AWQ** | W4A16 | ~3.5x | A100/A10/3090/4090 | **极佳（1/4搬运）** | 一般（反量化开销） | **老架构卡或单卡塞大模型首选**，精度优于 GPTQ |
| **GPTQ (Marlin)** | W4A16 | ~3.5x | A100/A10/4090 | 优秀 | 一般 | 社区权重多，务必确认命中 Marlin 核 |
| **GGUF** | 混合量化 | 2~4x | 本地单卡/CPU | 一般 | 较差 | 留给 `llama.cpp`，**勿用于 vLLM 高并发生产** |

注意一个反直觉物理规律：**AWQ（W4A16）低并发快、高并发反而输给 FP8（W8A8）**——因为 W4A16 计算前须先反量化回 FP16，低并发省带宽大赚，高并发撞上算力墙后反量化反而成了拖油瓶，而 FP8 原生 W8A8 可吃满双倍 Tensor Core 算力。

---

## 七、高并发压测指标体系与调优闭环

不要被“总吞吐 3000 tokens/s”的假象迷惑——如果此时 TTFT 已飙到 10 秒，在线业务早已不可用。

### 1. 五大核心监控指标

1. **TTFT（首字延迟）**：对话类建议 P95 ≤ 1.5s，长文本 RAG ≤ 3s。
2. **TPOT（平均单字耗时）**：人类阅读约 15～25 tokens/s，TPOT 控在 **40～65 ms** 即流畅。
3. **P99 ITL（相邻 Token 间隔）**：**比 TPOT 更诚实**，专门抓流式输出中“突然卡 1 秒”的顿挫毛刺。
4. **Goodput（有效吞吐）**：同时满足 TTFT 与 TPOT SLO 的达标 QPS，容量规划唯一准绳。
5. **Prometheus 内部水位（`/metrics`）**：死盯 `vllm:kv_cache_usage_perc`（常态 < 85%）、`vllm:num_requests_waiting`、`vllm:num_preemptions_total`（理想为 **0**）和前缀缓存命中率。

### 2. 生产级启动命令（单卡 H20/H100 部署 Qwen2.5-32B FP8）

```bash
vllm serve /models/Qwen2.5-32B-Instruct-FP8 \
  --served-model-name qwen2.5-32b --host 0.0.0.0 --port 8000 \
  --dtype auto --kv-cache-dtype fp8 --gpu-memory-utilization 0.90 \
  --max-model-len 16384 --max-num-seqs 128 --max-num-batched-tokens 2048 \
  --enable-chunked-prefill --enable-prefix-caching --disable-log-requests
```

用 `--max-num-batched-tokens 2048` 守住流式延迟，`--kv-cache-dtype fp8` 翻倍并发空间，`--disable-log-requests` 避免高 QPS 日志阻塞事件循环。

### 3. 流式压测脚本（采集 P95 TTFT 与 P99 ITL）

压测首选 `vllm bench serve`，或用贴合真实长短分布与公共前缀的异步脚本：

```python
import asyncio, json, time, aiohttp

async def req(sem, s, url, body):
    async with sem:
        t0, first, last, itls = time.perf_counter(), None, None, []
        async with s.post(url, json=body) as r:
            async for raw in r.content:
                line = raw.decode().strip()
                if not line.startswith("data:") or line == "data: [DONE]":
                    continue
                if json.loads(line[5:])["choices"][0]["delta"].get("content"):
                    now = time.perf_counter()
                    if first is None: first = now
                    else: itls.append(now - last)
                    last = now
        return (first - t0 if first else -1), itls

async def bench(url, model, conc=32, n=160):
    sem = asyncio.Semaphore(conc)
    body = {"model": model, "stream": True, "max_tokens": 256, "messages": [
        {"role": "system", "content": "你是资深架构师。" * 80},
        {"role": "user", "content": "对比 TCC 与 SAGA 选型。"}]}
    async with aiohttp.ClientSession() as s:
        res = await asyncio.gather(*[req(sem, s, url, body) for _ in range(n)])
    ttfts = sorted(x[0] for x in res if x[0] > 0)
    itls = sorted(t for x in res for t in x[1])
    print(f"P95 TTFT={ttfts[int(len(ttfts)*.95)]*1e3:.1f}ms | P99 ITL={itls[int(len(itls)*.99)]*1e3:.1f}ms")

asyncio.run(bench("http://127.0.0.1:8000/v1/chat/completions", "qwen2.5-32b"))
```

### 4. 看监控对症下药的四步调优闭环

按阶梯并发（16 → 32 → 64 → 128）压测后，依监控特征精准动作：
1. **TTFT 飙升 + 排队上升 + KV 水位 > 92%**：**显存瓶颈** → 收紧 `--max-model-len` → 开 `--kv-cache-dtype fp8` → 查前缀缓存命中率 → 权重量化。
2. **TTFT 正常但 P99 ITL 冒出 300ms+ 毛刺**：**Prefill 挤占** → 确认开启 Chunked Prefill，将 `--max-num-batched-tokens` 下调至 `2048` 或 `1024`。
3. **KV 水位 < 50% 且算力未满但 QPS 涨不动**：查 `--max-num-seqs` 是否过小、PCIe TP 是否拖后腿（换单卡多副本），及高 QPS 下 CPU Tokenizer 瓶颈。
4. **`num_preemptions_total` 持续增长**：已过 Goodput 拐点 → 立刻在入口网关按实测安全并发加**硬限流排队**，防雪崩。

---

## 八、线上最容易踩的 6 个 OOM 与延迟毛刺坑 + 生产上线检查清单

### 1. 高频深坑实战复盘

- **坑 1：运行两小时后长上下文峰值 OOM**。变长张量易致 PyTorch 分配器碎片，多模态大图易触激活暴涨。**解法**：文本利用率控 `0.88～0.90`（多模态 `0.82～0.85`），加 `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True`。
- **坑 2：Prompt 头部拼时间戳/TraceID 废掉 Prefix Caching**。链式哈希首块一变全盘失效。**解法**：静态指令与 Tool 置顶，动态变量放末尾，监控命中率告警。
- **坑 3：未开 Chunked Prefill，一条 20K 摘要拖死全站聊天**。**解法**：开启分块预填充控预算；量大时网关按输入长度隔离长短实例池。
- **坑 4：无脑开跨 PCIe/跨 NUMA 的 `TP=4`**。跨 NUMA 同步延迟翻倍。**解法**：必跑 `nvidia-smi topo -m`，优先多副本，用 TP 必绑同 NVLink/PCIe Switch 连续卡。
- **坑 5：无限流导致 KV 抢占雪崩**。突发流量掏空 KV 池致反复踢出重算，GPU 100% 满载但输出归零。**解法**：网关按 Goodput 拐点硬限流 + 超时断开（触发 vLLM 释放 KV）。
- **坑 6：K8s 探针杀掉 CUDA Graph 预热实例**。加载加捕获常需 90～180s，过紧 `livenessProbe` 致无限重启。**解法**：配宽裕 `startupProbe`（如 300s）并本地高速盘缓存权重。

### 2. 生产上线 10 项必查清单

- [ ] **显存账本**：算清目标并发与上下文 KV 占用，常态水位留 ≥ 15% 余量。
- [ ] **长度封顶**：`--max-model-len` 按业务上限收紧，未裸奔默认 128K。
- [ ] **拓扑亲和**：核对 `nvidia-smi topo -m`，优先多副本，TP 严防跨 NUMA。
- [ ] **调度开关**：开启 Chunked Prefill 与 Prefix Caching，单步预算匹配 SLO。
- [ ] **前缀合规**：静态指令与 Tool 置顶，动态时间/ID 移至尾部，核验命中率。
- [ ] **量化回归**：FP8/AWQ 及 FP8 KV 已过核心业务与 JSON 工具调用稳定性评测。
- [ ] **日志环境**：配 `--disable-log-requests` 与 `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True`。
- [ ] **网关限流**：按压测 Goodput 拐点设并发保护与超时熔断，杜绝抢占雪崩。
- [ ] **告警闭环**：Prometheus 接入 P95 TTFT、P99 ITL、KV 水位 > 90% 与抢占告警。
- [ ] **冷启探针**：K8s 配齐 `startupProbe` 与 `readinessProbe`，防预热期被误杀。

把推理引擎从“能跑”做到“稳跑”，靠的不是死记参数，而是脑中始终装着 **Roofline 算力-带宽图** 和 **KV 物理块显存池**。当你看到毛刺能直觉定位是 Prefill 挤占还是 PCIe AllReduce，看到 OOM 能秒判是激活余量不足还是上下文失控，vLLM 才算真正为你所用。
