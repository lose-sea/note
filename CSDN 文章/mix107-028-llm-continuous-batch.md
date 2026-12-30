# LLM 连续批处理调度原理解析：迭代级调度与队列等待模型

> 大语言模型在线推理的核心矛盾在于自回归解码的串行依赖与变长输出特征。静态请求级批处理极易在长短请求混跑时产生大量空转气泡，造成算力与显存带宽闲置。连续批处理通过将调度粒度细化至单次迭代，并结合显存预算准入与排队论等待模型，重塑了高并发场景下的吞吐与尾延迟边界。

## 一、静态批处理的吞吐瓶颈与气泡成因

在大语言模型服务化部署架构中，推理吞吐量与响应延迟受制于硬件计算特性与调度粒度的双重约束。理解连续批处理的演进动机，需先剖析自回归推理两阶段截然不同的硬件负载画像。

### 1.1 自回归生成的两阶段算力特征

Transformer 架构的大语言模型处理单条生成请求时，生命周期严格划分为预填充（Prefill）与解码（Decode）两个阶段。两阶段在运算形态与硬件瓶颈上存在本质差异。

预填充阶段将提示词的全部 Token 一次性并行送入网络，完成注意力计算并写入初始 KV Cache。该阶段以高维矩阵乘法为主，计算强度极高，通常表现为计算密集型（Compute-Bound）。

解码阶段遵循自回归范式，每次前向传播仅基于最新生成的 1 个 Token 预测下一个 Token，同时读取历史累积的全部 KV Cache。由于单步计算量小而访存量随上下文线性增长，解码阶段呈访存带宽密集型特征。

单请求解码时，GPU 绝大部分耗时花在从显存（HBM）搬运权重与 KV Cache，矩阵计算单元长期饥饿。通过批处理合并多条解码序列，可使一次权重读取服务多条请求，从而有效摊薄访存开销。

### 1.2 请求级批处理的木桶效应分析

传统深度学习服务框架普遍采用请求级静态批处理（Static Batching）。调度器按固定时间窗收集一批请求拼装为规则张量，在整批任务全部输出结束符（EOS）或达到长度上限前，批次成员保持锁定。

自然语言生成的输出长度具有显著的长尾分布特征。同一批次中，短问答可能输出 20 个 Token 即结束，而代码生成或长文摘要可能持续解码上千步。

变长输出会引发两类资源浪费。其一是尾部长序列拖累短序列，已完成的槽位无法释放，只能持续填充无效占位符（Padding）参与空算，形成显著的“计算气泡”。

其二是新到达的请求无法插入运行批次，被迫在队列中干等整批结束，引发队列等待时间剧烈抖动。以下 ASCII 时序图对比了两种范式在 4 条变长请求下的槽位利用率差异。

```text
[静态批处理: 整批同步结束, 槽位空转]
槽位1(R1): [P][D][D][E][PAD][PAD][PAD] -> 释放
槽位2(R2): [P][D][D][D][D  ][D  ][E  ] -> 释放
槽位3(R3): [P][D][E][PAD][PAD][PAD][PAD] -> 释放
新请求 R4:  ...等待整批结束后才进入下一轮...

[连续批处理: 迭代级插队, 槽位即时复用]
槽位1: [R1:P][R1:D][R1:D][R1:E]|[R4:P][R4:D][R4:E]
槽位2: [R2:P][R2:D][R2:D][R2:D][R2:D][R2:D][R2:E]
槽位3: [R3:P][R3:D][R3:E]|[R5:P][R5:D][R5:D][R5:E]
图例: P=Prefill, D=Decode, E=EOS结束, PAD=无效填充
```

从时序对比可见，静态批处理中只要存在一条长尾序列，其余槽位的算力与显存都会被无效锁定。下表从五个关键维度对比静态批处理与连续批处理的核心行为差异。

| 对比维度 | 静态批处理（Request-Level） | 连续批处理（Iteration-Level） | 工程影响分析 |
| --- | --- | --- | --- |
| 调度触发粒度 | 整批请求全部结束后触发一次 | 每次前向迭代步结束立即触发 | 细粒度调度消除长尾等待气泡 |
| 槽位生命周期 | 同批所有请求绑定相同生命周期 | 单条序列独立进入与即时退出 | 短请求无须等待同批长请求完成 |
| 张量拼接方式 | 依赖右填充对齐固定二维矩阵 | 配合变长注意力与分页显存管理 | 彻底避免无效 Padding 计算损耗 |
| 显存碎片率 | 按最大允许长度预留连续空间 | 按物理块动态按需分配与回收 | 同等显存容量下并发度显著提升 |
| 调度器复杂度 | 逻辑简单，按时间窗收集队列 | 需维护多状态机与显存准入决策 | 需严格控制每步 CPU 调度开销 |

## 二、迭代级调度核心机制与执行闭环

连续批处理（Continuous Batching，亦称 Orca 提出的 Iteration-Level Scheduling）的核心在于打破批次与请求的强绑定，将调度决策下沉至每一次前向传播（Iteration）边界。

### 2.1 单步前向传播的动态重组逻辑

在迭代级调度下，推理引擎不再把多个请求的完整生成周期打包为不可分割的单元。调度器在每个时间步仅挑选当前就绪的序列，动态组装本步需要前向推理的 Token 集合。

单步前向传播结束并采样出新 Token 后，引擎立即检查各序列的终止条件，包括命中 EOS 标记、触发自定义停止词（Stop Sequences），或生成长度达到 `max_tokens` 上限。

满足终止条件的序列在迭代末尾即刻移出运行队列（Running Queue），其占用的 KV Cache 物理块同步归还空闲块池，结果流式返回至前端网关。

在下一步启动前，调度器扫描等待队列（Waiting Queue）。只要剩余显存块与单步计算预算允许，新请求便立即填补空槽，与未完成序列共同进入下一轮 GPU 执行。

为合并不同历史长度的序列，底层算子需配合变长序列打包（Sequence Packing）。线性层将活跃 Token 展平为一维批次 `[total_tokens, hidden_size]` 执行矩阵乘，注意力层则依据页表调用 PagedAttention 内核实现零填充计算。

### 2.2 调度循环与状态机流转设计

在显存受限且流量波动的环境中，现代推理引擎（如 vLLM、TensorRT-LLM、SGLang）通常围绕 Waiting、Running 与 Swapped 三个队列构建请求状态机。

请求接入后进入 Waiting 队列。调度器每步按优先级检查 Swapped 与 Waiting 队列，结合可用 KV Block 数量与单步 Token 上限执行准入；若显存耗尽则触发抢占（Preemption）。

以下 Mermaid 流程图描绘了连续批处理单次迭代周期内的调度闭环与状态迁移路径。

```mermaid
flowchart TD
    A["新请求到达网关"] --> B["进入 Waiting 队列"]
    B --> C{"调度器启动单步周期"}
    C --> D{"检查 Running 追加块"}
    D -->|"显存充足"| E["分配新 KV 块"]
    D -->|"显存不足"| F["触发抢占: 换出或重算"]
    F --> D
    E --> G{"存在剩余显存与预算?"}
    G -->|"是"| H["从 Swapped/Waiting 准入"]
    G -->|"否"| I["组装变长输入 Batch"]
    H --> I
    I --> J["执行单次 GPU 前向与采样"]
    J --> K{"检测 EOS 或长度上限"}
    K -->|"完成"| L["释放 KV 块并输出"]
    K -->|"继续"| M["保留在 Running 队列"]
    M --> C
```

调度器通常运行在 CPU 主线程，因此单步决策必须极度轻量。若调度耗时过长，就会在两次 GPU 内核发射之间引入气泡，抵消批处理带来的吞吐收益。

以下 Python 代码展示了迭代级调度器在单步循环中的状态回收与动态准入逻辑（省略底层张量拷贝与异步流同步）。

```python
from collections import deque

class Scheduler:
    def __init__(self, max_seqs: int, max_tokens: int):
        self.max_seqs, self.max_tokens = max_seqs, max_tokens
        self.waiting, self.running = deque(), []

    def step(self):
        self.running = [s for s in self.running if s["gen"] < s["max"]]
        budget = self.max_tokens - len(self.running)
        while self.waiting and len(self.running) < self.max_seqs:
            if self.waiting[0]["prompt"] <= budget:
                s = self.waiting.popleft()
                self.running.append(s)
                budget -= s["prompt"]
            else:
                break
        for s in self.running:
            s["gen"] += 1
        return [s["rid"] for s in self.running]
```

工程实现中还会引入异步输出处理与多步调度（Multi-Step Scheduling），通过重叠 CPU 调度准备与 GPU 计算执行，进一步压低调度链路延迟。

## 三、预填充与解码混部及分块调度机制

虽然连续批处理允许新请求随时插入，但直接将包含数千 Token 的 Prefill 请求与单 Token 的 Decode 批次混跑，会引发显著的阶段干扰（Phase Interference）问题。

### 3.1 预填充抢占导致的尾延迟毛刺

在未启用分块的 Prefill 优先引擎中，一旦等待队列出现 4096 Token 的长提示词请求，调度器为降低首字延迟（TTFT），可能会暂停当前解码批次，优先执行整段 Prefill。

由于长文本预填充计算量极大，单次前向耗时可达数百毫秒。在此期间，所有运行队列中的流式解码请求被迫停顿，造成单字生成间隔（TPOT）出现剧烈毛刺。

反之，若采取严格的 Decode 优先机制，高负载下新请求将在 Waiting 队列中长期积压，导致 TTFT 不可控地攀升。

两难的本质在于：Prefill 属于计算密集型重操作，Decode 属于访存密集型轻操作，二者的理想并发度与单步耗时不在同一数量级。

### 3.2 分块预填充的算力与显存权衡

为兼顾吞吐与平稳的 TPOT，主流引擎引入了分块预填充（Chunked Prefill）。该机制将长提示词切分为固定大小（如 512 或 1024 Token）的分片，分散到多个连续迭代步中完成。

每个迭代步内，调度器先为所有在跑解码序列各保留 1 个 Token 预算，再用 `max_num_batched_tokens` 的剩余额度塞入 Prefill 分片。

这种混合打包带来双重收益。第一，Decode 阶段本身无法填满算力，捎带适量 Prefill 分片可将计算单元推近屋顶线拐点，以极小延迟代价换取高吞吐。

第二，由于单步总 Token 数被硬性封顶，每次迭代的前向耗时被限制在可控常数范围内，消除了长提示词引发的解码停顿毛刺。

分块预填充也伴随额外访存代价。长提示词切分为多块后，后续分片计算注意力时需重复读取前置分片的 KV Cache；因此分块尺寸不宜过小。

以下 YAML 示例展示了连续批处理引擎的调度配置，明确指定并发序列上限、单步 Token 预算与分块预填充开关。

```yaml
engine:
  model: "meta-llama/Llama-3-8B-Instruct"
  dtype: "bfloat16"
  gpu_memory_utilization: 0.90
  block_size: 16

scheduler:
  scheduling_policy: "fcfs"
  max_num_seqs: 128
  max_num_batched_tokens: 2048
  enable_chunked_prefill: true
  preemption_mode: "recompute"
  delay_factor: 0.0
```

在超大规模集群中，架构还可进一步演进为 PD 分离（Prefill-Decode Disaggregation），通过独立集群分别执行两阶段，并经由 RDMA 传输 KV Cache。下表对比了四种调度模式的适用边界。

| 调度模式 | 核心执行方式 | TTFT 表现 | TPOT 平稳度 | 典型适用场景 |
| --- | --- | --- | --- | --- |
| Prefill 优先 | 优先清空等待队列的新请求预填充 | 极低，新请求响应迅速 | 较差，长输入阻塞流式解码 | 短文本问答或非流式离线推理 |
| Decode 优先 | 保障在跑解码，空闲时准入新请求 | 高负载下易积压排队 | 良好，在跑请求很少被打断 | 严控流式输出速率的交互场景 |
| Chunked Prefill | 长输入切分并与 Decode 按预算混批 | 均衡可控，随分块线性增长 | 优秀，单步耗时具备硬上界 | 通用在线混合负载与单机多卡 |
| PD 分离架构 | Prefill 与 Decode 物理节点解耦 | 极优，两阶段互不抢占算力 | 极优，彻底消除跨阶段干扰 | 超大规模集群与高速 RDMA 网络 |

## 四、显存预算约束下的准入与抢占机制

连续批处理不仅受限于单步计算预算，更受制于 GPU 显存中 KV Cache 块池的动态容量。由于输出长度事先未知，单条请求的最终显存占用在准入时刻无法精确预判。

### 4.1 块级缓存分配与准入水位控制

基于分页注意力（PagedAttention），引擎启动时按 `gpu_memory_utilization` 预先划拨显存，切分为数千个定长物理块（例如每块存放 16 个 Token 的 KV 张量）。

运行中的序列每填满当前最后一个物理块，调度器就须从空闲块池申请 1 个新块并追加至页表。并发序列越多，单步消耗空闲块的速度越快。

若准入过于激进，将空闲块全部分配给新进入的 Prefill 请求，系统会在随后的 Decode 步中瞬间陷入“无块可分”的显存死锁。

因此，准入控制必须预留安全显存水位线（Watermark）。准入新请求时不仅校验其初始提示词所需块数，还需结合当前运行序列数预留增量缓冲，避免高频触发抢占。

### 4.2 换出重计算与饥饿防护机制

当运行序列耗尽全部空闲物理块时，调度器必须触发抢占（Preemption）释放显存，确保高优先级序列得以推进并释放块池，从而打破死锁。

主流抢占恢复模式分为重计算（Recomputation）与显存换出（Swapping）。二者在恢复代价与硬件带宽依赖上各有取舍。

重计算模式直接丢弃被抢占序列的 KV 物理块，将已生成 Token 拼回原提示词放回 Waiting 队首，待显存充裕后重新 Prefill。在 PCIe 带宽有限且算力富余时，重计算往往比重载拷贝更快。

换出模式通过 PCIe 将被抢占序列的 KV Cache 异步拷贝至主机内存（Swap Space），待显存空闲后再换入恢复。该模式避免了重复计算，适合超长上下文与高带宽互联环境。

高负载下若始终抢占最新序列，可能导致部分请求反复被抢占而饥饿。工程实现通常结合老化权重（Aging Priority）或临时冻结准入，直至换出队列清空。

以下 Python 代码演示了显存不足时的抢占目标排序与重计算/换出分支决策逻辑。

```python
def handle_oom_pressure(
    running, free_blocks: int, reserve: int,
    pcie_gbps: float, swap_min_blocks: int
):
    actions = []
    while free_blocks < reserve and running:
        # 保留等待更久的请求, 倾向抢占较新且占块少的序列
        running.sort(key=lambda s: s["age"] * 0.5 - s["blocks"])
        victim = running.pop(0)
        mode = (
            "swap_out"
            if victim["blocks"] >= swap_min_blocks and pcie_gbps >= 32
            else "recompute"
        )
        free_blocks += victim["blocks"]
        actions.append((victim["rid"], mode, victim["blocks"]))
    return actions, free_blocks
```

在运行期观测中，频繁抢占是系统过载的直接信号。若 `num_preemptions_total` 持续增长，通常表明并发上限过高或水位预留不足，系统已陷入无效的抖动循环。

## 五、连续批处理的队列等待数学建模

为在容量规划与 SLA 评估中避免经验拍脑袋，可借助排队论对连续批处理引擎的队列等待时间、有效吞吐与端到端延迟建立解析模型。

### 5.1 排队论视角下的服务率与稳定域

连续批处理引擎可视为状态依赖服务率的批处理排队系统。设外部到达率为 `λ`（req/s），平均输入与输出长度分别为 `L_in` 与 `L_out`。

稳态下，利特尔法则（Little's Law）给出平均并发请求数 `L`、到达率 `λ` 与平均驻留时间 `W` 的恒等关系：

- 系统总平均驻留数：`L = λ × W`
- 拆分排队与运行两段：`L = L_q + L_r = λ × (W_q + W_r)`

其中 `L_q` 与 `W_q` 分别对应 Waiting 队列长度与排队等待时间；`L_r` 对应 Running 队列的有效并发批大小 `B_eff`，`W_r` 为运行态平均处理时长。

在访存受限区，单步耗时主要由读取模型权重决定，近似常数 `T_0`；随着并发度 `B` 增大，KV 访存与计算边际开销按斜率 `α` 上升，单步耗时可近似写为 `T_step(B) ≈ T_0 + α × B`。

据此可得解码吞吐率 `Throughput_tok(B) = B / T_step(B)`，对应的请求级服务速率为 `μ(B) = Throughput_tok(B) / L_out`。

当到达率 `λ` 逼近最大可持续服务率 `μ_max` 时，系统利用率 `ρ = λ / μ_max` 趋近于 1，排队等待时间 `W_q` 将按 `1 / (1 - ρ)` 的非线性规律急剧发散。

### 5.2 首字延迟与生成间隔的分解模型

在线推理 SLA 通常拆解为首字延迟（TTFT）与平均单字生成间隔（TPOT）：

- 首字延迟分解：`TTFT = W_q + T_prefill(L_in, B_eff)`
- 生成间隔分解：`TPOT = T_step(B_eff)`
- 端到端总延迟：`E2E = TTFT + (L_out - 1) × TPOT`

该分解揭示了核心权衡：增大并发上限 `max_num_seqs` 可提高吞吐上界 `μ_max`，从而压缩队列等待时间 `W_q`；但更大的 `B_eff` 也会拉高单步耗时 `T_step(B_eff)`，使流式输出变慢。

以下构造一组**明确标注为假设输入**的演示参数进行推导：假设基础权重读取耗时 `T_0 = 18 ms`，单序列边际耗时 `α = 0.6 ms`，平均输出 `L_out = 200 tokens`，且暂不计分块重叠损耗。

在该假设输入下，若有效并发批大小 `B_eff = 32`：

1. 假设单步耗时（TPOT）：`18 + 0.6 × 32 = 37.2 ms`（约合单路 26.9 tokens/s）。
2. 系统总解码吞吐率：`32 / 0.0372 ≈ 860.2 tokens/s`。
3. 请求级最大服务能力：`860.2 / 200 ≈ 4.30 req/s`。

进一步假设外部到达率 `λ = 3.44 req/s`（利用率 `ρ = 0.80`），且输出长度变异系数平方假设为 `C_s^2 = 1.0`。

套用 M/G/1 近似公式 `W_q ≈ (ρ / (1 - ρ)) × (1 + C_s^2) / (2 × μ)`，可推导出平均队列等待时间 `W_q` 约为 `0.8 / 0.2 × 1 / 4.30 ≈ 0.93 s`。

若假设到达率仅微增至 `λ = 4.08 req/s`（`ρ = 0.95`），系数 `ρ / (1 - ρ)` 将从 4 跃升至 19，排队等待时间增至约 `4.42 s`。这解释了系统接近吞吐拐点时 TTFT 断崖式恶化的数学根源。

以下 JSON 结构展示了容量规划工具中的队列建模输入假设与稳态推导输出，所有数值均明确标识为假设演示。

```json
{
  "model": "continuous_batch_queue_estimation",
  "mode": "assumed_inputs_for_derivation",
  "assumptions": {
    "arrival_rate_rps": 3.44,
    "avg_output_tokens": 200,
    "effective_batch_size": 32,
    "base_step_ms": 18.0,
    "per_seq_marginal_ms": 0.6,
    "service_cv_squared": 1.0
  },
  "derived_outputs": {
    "tpot_ms": 37.2,
    "system_tps": 860.2,
    "max_service_rps": 4.30,
    "utilization_rho": 0.80,
    "avg_queue_wait_s": 0.93
  }
}
```

借助该模型，架构评审阶段即可由目标 TPOT 反推最大安全批大小，再将稳态利用率 `ρ` 约束在 0.70～0.80 区间，从而核算出单副本安全 QPS 与集群规模。

## 六、请求长度异构下的优先级调度算法

基础连续批处理默认采用先来先服务（FCFS）。在多租户混合推理网关中，请求长度跨度极大，单纯按到达顺序调度往往无法实现平均等待时间最优。

### 6.1 先来先服务引发的队头阻塞问题

在 FCFS 模式下，若队头是一条 32K 上下文的长文档总结请求，其占据大量空闲 KV 物理块后，后续紧跟的数十条短对话请求也会因显存不足被阻塞在 Waiting 队列中。

排队论称此现象为队头阻塞（Head-of-Line Blocking，HoL）。长请求的资源占用与驻留时间远高于短请求，导致短请求承受极不对称的等待代价。

在混合交互式对话与长文摘要的服务平台上，队头阻塞会直接破坏交互用户的首字体验，使 P50 与 P95 延迟指标同步劣化。

### 6.2 最短剩余时间与多级反馈队列

调度理论表明，已知服务时间时，最短剩余处理时间优先（SRTF）可最小化平均等待时间与平均作业完成时间。但大模型输出长度在生成前不可预知，因此衍生出两类改进方案。

第一类引入轻量级长度预测器预估输出长度，再按近似最短作业优先（SJF）排序。其局限在于预测误差可能引发误排，且增加前置推理延迟。

第二类采用多级反馈队列（MLFQ，如 FastServe 方案）。新请求一律进入最高优先级队列并分配短时间片；短请求在片内迅速结束退出，长请求耗尽配额后自动降级，并辅以周期性提权防止饥饿。

下表对比了四种排队优先级调度算法的核心机制、阻塞缓解能力与落地复杂度。

| 调度算法 | 排序依据 | 队头阻塞缓解 | 饥饿风险 | 实现复杂度 |
| --- | --- | --- | --- | --- |
| FCFS（先来先服务） | 请求到达时间戳先后顺序 | 弱，长请求易阻塞短请求 | 无饥饿风险 | 低，主流引擎默认内置 |
| 长度预测 SJF/SRTF | 提示词长度与预测输出长度 | 强，压低平均完成时间 | 中，需防饥饿老化项 | 高，需维护预测模型 |
| MLFQ（多级反馈队列） | 已消耗解码步数动态降级 | 强，自然分离长短流 | 低，周期性提权兜底 | 中高，需协同抢占换出 |
| SLA 感知优先级 | 剩余超时裕度与租户权重 | 中强，优先保障交互流 | 可控，配额隔离兜底 | 中，需网关透传优先级 |

为量化评估业务受队头阻塞的影响，可对调度器离线追踪日志（Trace Log）执行分桶统计。以下 SQL 模板展示了按提示词长度分桶排查排队等待与抢占分布的查询方式。

```sql
SELECT
  CASE
    WHEN prompt_tokens < 512 THEN 'short_lt_512'
    WHEN prompt_tokens < 4096 THEN 'medium_512_4k'
    ELSE 'long_ge_4k'
  END AS length_bucket,
  COUNT(*) AS total_reqs,
  ROUND(AVG(queue_wait_ms), 2) AS avg_wait_ms,
  ROUND(PERCENTILE_CONT(0.95) WITHIN GROUP
        (ORDER BY ttft_ms), 2) AS p95_ttft_ms,
  SUM(preempted_count) AS total_preemptions
FROM llm_scheduler_trace
WHERE created_at >= CURRENT_TIMESTAMP - INTERVAL '1 hour'
GROUP BY 1
ORDER BY 1;
```

若查询结果显示 `short_lt_512` 桶的 `avg_wait_ms` 与 `long_ge_4k` 桶同步攀升且伴随高抢占，则说明系统存在明显队头阻塞，应启用分块预填充、长度路由隔离或优先级调度。

## 七、推理引擎调度参数配置与观测实践

将连续批处理原理转化为稳定的生产服务，需要规范的容器化参数配置、核心指标观测以及可复现的局部基准验证流程。

### 7.1 容器化部署与核心调优参数

部署连续批处理推理容器时，以下四个核心参数的协同设定直接决定吞吐与尾延迟边界：

- `--max-num-batched-tokens`：单步最大打包 Token 数。开启分块预填充时决定单步算力上界，常见取值 1024～4096。
- `--max-num-seqs`：Running 队列最大并发序列数。需受限于 KV Cache 块池容量与目标 TPOT。
- `--gpu-memory-utilization`：模型权重与 KV 块池的显存占比。常规设为 0.85～0.90，为 CUDA Graph 与激活值保留余量。
- `--enable-chunked-prefill`：混合长短文本负载下建议默认开启，用于平滑流式解码间隔。

以下 Dockerfile 给出了参数显式可控的最小化推理服务镜像模板，便于跨环境保持一致的调度行为。

```dockerfile
FROM vllm/vllm-openai:v0.6.3

ENV MODEL_NAME="Qwen/Qwen2.5-7B-Instruct" \
    MAX_NUM_SEQS="128" \
    MAX_BATCHED_TOKENS="2048" \
    GPU_MEM_UTIL="0.88"

EXPOSE 8000

ENTRYPOINT ["sh", "-c", \
  "python3 -m vllm.entrypoints.openai.api_server \
   --model ${MODEL_NAME} \
   --max-num-seqs ${MAX_NUM_SEQS} \
   --max-num-batched-tokens ${MAX_BATCHED_TOKENS} \
   --gpu-memory-utilization ${GPU_MEM_UTIL} \
   --enable-chunked-prefill \
   --port 8000"]
```

### 7.2 指标采集与可复现基准验证

调度参数变更上线前，应构建可复现基准测试并重点观测引擎暴露的四类 Prometheus 指标：

1. **队列积压指标**（`num_requests_waiting`、`num_requests_running`）：核验系统是否逼近过载排队区。
2. **显存水位指标**（`gpu_cache_usage_perc`）：长期贴近 95% 以上即意味着逼近显存抢占红线。
3. **抢占异常指标**（`num_preemptions_total`）：稳态下增速应趋近于零，持续跳涨需立即降载。
4. **延迟分位指标**（`time_to_first_token_seconds`、`time_per_output_token_seconds`）：分别验证 TTFT 与 TPOT 是否满足 SLA。

以下 Bash 脚本演示了本地拉取调度核心指标并执行可复现流式探测的标准命令流程。

```bash
#!/usr/bin/env bash
set -euo pipefail

ENDPOINT="http://127.0.0.1:8000"

# 拉取调度队列、KV 显存占比与抢占计数指标
curl -sS "${ENDPOINT}/metrics" | grep -E \
  "num_requests_(running|waiting)|gpu_cache_usage_perc|num_preemptions_total"

# 发起固定分布的可复现流式并发基准测试
python3 benchmark_serving.py \
  --backend vllm \
  --base-url "${ENDPOINT}" \
  --model "Qwen/Qwen2.5-7B-Instruct" \
  --dataset-name random \
  --random-input-len 1024 \
  --random-output-len 256 \
  --request-rate 4.0 \
  --num-prompts 200
```

参数调优实验须固定随机种子、长度分布与到达率，每次仅变更单一调度参数，绘制吞吐与 P99 延迟的帕累托前沿曲线，据此确定最优生产工作点。

## 八、核心技术要点总结与上线检查清单

连续批处理将 LLM 推理从批次锁定解放至迭代级动态流水线，是高并发大模型服务的核心基石。结合调度闭环与排队论模型，可在算力成本与交互延迟间建立可量化平衡。

### 8.1 调度原理解析与常见认知误区

回顾全文核心机制，架构评审中需重点辨析以下四项常见认知误区：

- **误区一：并发上限越大吞吐必然越高**。突破显存容量墙会触发高频抢占重算，过高并发也会拉爆 TPOT，反而降低有效吞吐。
- **误区二：开启连续批处理即可消除长文干扰**。基础迭代调度无法阻止长 Prefill 抢占单步算力，必须配合分块预填充或 PD 分离。
- **误区三：显存利用率越高越理想**。KV Cache 长期超过 98% 会丧失弹性缓冲，突发长输出易引发级联抢占。
- **误区四：仅凭平均延迟做容量规划**。利用率超过 0.85 后排队等待非线性发散，必须以 P95/P99 TTFT 与队列深度作为红线。

### 8.2 生产环境上线前检查清单

将连续批处理推理服务推向生产环境前，可对照下表逐项完成配置核验、告警配置与兜底机制检查。

| 检查维度 | 核心核验项 | 异常风险与缓解建议 |
| --- | --- | --- |
| 调度参数配置 | 已按目标 TPOT 与显存容量设定 `max_num_seqs` 与 `max_num_batched_tokens` | 防止单步耗时失控或过度准入触发高频抢占 |
| 阶段干扰治理 | 混合长短文本场景已启用 Chunked Prefill 或长度路由隔离 | 避免长输入预填充导致在线解码出现停顿毛刺 |
| 显存与抢占告警 | 已配置 `gpu_cache_usage_perc` 与 `num_preemptions_total` 监控告警 | 抢占率升高时及时触发降载或自动水平扩容 |
| 队列积压熔断 | 网关层已设定最大排队长度限制与超时快速失败机制 | 防止过载期排队雪崩导致超时请求仍空耗算力 |
| 基准复现验收 | 已在固定分布与到达率下完成吞吐-延迟帕累托曲线回归 | 确保参数选型具备可复现依据并留存基线记录 |
