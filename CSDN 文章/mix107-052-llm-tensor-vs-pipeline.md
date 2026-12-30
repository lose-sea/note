# 大模型张量并行与流水线并行对比解析：通信量与气泡占比推导

> 当大模型参数与 KV Cache 超出单卡显存上限时，分布式切分成为推理架构的必选项。张量并行在层内切分矩阵并引入高频集合通信，流水线并行在层间切分深度并产生气泡开销。本文从切分原理、通信量与气泡公式推导及假设场景测算展开解析。

## 一、分布式推理并行范式与内存瓶颈

大模型推理面临显存容量与访存带宽双重制约。当权重与缓存无法容纳于单卡 HBM 时，必须依赖多卡并行分担负载。

### 1.1 单卡显存占用构成拆解

推理显存消耗主要来自静态权重、动态 KV Cache、前向激活与运行时缓冲区。

半精度（FP16/BF16）下每参数占 2 字节。以假设的 70B 稠密模型为例，静态权重即需约 140 GB，超出单张 80 GB 显存上限。

长上下文与高并发下，每层缓存的键与值状态随批量与序列长度线性增长，进一步挤压单卡可用显存。

### 1.2 算力与显存带宽双约束

推理分为预填充与自回归解码两个阶段，硬件瓶颈截然不同。

预填充一次性并行处理全部输入词元，计算密度高，呈算力受限；解码阶段每次仅生成单个词元，算术强度极低，呈显存带宽受限。

| 并行策略 | 切分维度 | 显存削减对象 | 核心通信原语 | 主要开销来源 | 典型拓扑 |
| --- | --- | --- | --- | --- | --- |
| 数据并行（DP） | 样本批次 | 激活与缓存 | AllReduce 或无 | 副本权重冗余 | 跨机 IB/以太网 |
| 张量并行（TP） | 层内张量 | 权重与缓存 | AllReduce | 高频同步延迟 | 机内 NVLink 域 |
| 流水线并行（PP） | 网络层深度 | 权重与缓存 | Send/Recv | 流水线气泡 | 跨机高速网络 |
| 序列并行（SP） | 序列维度 | 长序列激活 | AllGather/RS | 上下文同步 | 机内或高速集群 |

数据并行无法削减单卡静态权重，因此突破单卡容量上限的核心手段集中于张量并行与流水线并行。

## 二、张量并行切分原理与通信原语

张量并行（Tensor Parallelism，TP）基于矩阵分块乘法原理，将单个 Transformer 层内部的线性投影矩阵拆解到多张 GPU 上并行计算。

### 2.1 多头注意力层按头切分

在标准多头注意力（MHA）或分组查询注意力（GQA）模块中，Query、Key、Value 的投影矩阵具备天然的按注意力头（Head）独立计算的数学性质。

若系统配置张量并行度为 $T$，且总注意力头数 $N_h$ 可被 $T$ 整除，则可将 $W_Q$、$W_K$、$W_V$ 按列切分（Column Parallel）至 $T$ 张加速卡，每张卡仅保留 $N_h / T$ 个头对应的权重子块与 KV Cache。

各卡在本地独立完成缩放点积注意力计算后，输出投影矩阵 $W_O$ 采用按行切分（Row Parallel），随后通过一次 AllReduce 集合通信对各卡的部分和执行求和归约，恢复完整隐藏状态输出。

```mermaid
flowchart LR
    X["输入激活 X (b, h)"] --> QKV["列并行投影 W_Q / W_K / W_V"]
    QKV --> ATTN["本地独立计算 N_h / T 个注意力头"]
    ATTN --> WO["行并行输出投影 W_O"]
    WO --> AR1["AllReduce 求和同步"]
    AR1 --> MLP1["列并行升维投影 W_up / W_gate"]
    MLP1 --> ACT["本地逐元素激活 SiLU / GeLU"]
    ACT --> MLP2["行并行降维投影 W_down"]
    MLP2 --> AR2["AllReduce 求和同步"]
    AR2 --> OUT["本层完整输出激活 Y (b, h)"]
```

上述流程表明，无论是多头注意力子层还是前馈网络子层，均遵循“列并行接行并行”的配对设计，从而消除了中间非线性的跨卡通信需求。

### 2.2 前馈网络列行协同切分

现代大语言模型的前馈网络（FFN/MLP）通常由升维投影、逐元素激活函数以及降维投影构成，典型形式包含门控线性单元（如 SwiGLU）。

升维矩阵 $W_{\text{up}}$ 与门控矩阵 $W_{\text{gate}}$ 按输出列维度切分为 $T$ 份，输入张量广播或已同步存在于各卡，因此每张卡可直接算出对应列分块的激活结果。

由于 SiLU 或 GeLU 属于逐元素（Element-wise）非线性变换，满足分段独立计算条件，无需跨卡同步即可进入行并行的降维矩阵 $W_{\text{down}}$ 计算，最终再执行一次 AllReduce 归约。

```python
import torch
import torch.distributed as dist

def tp_mlp_forward(x, w_up, w_down, group):
    # 列并行升维 (h, d_ff // T)
    hidden = torch.matmul(x, w_up)
    act = torch.nn.functional.silu(hidden)
    # 行并行降维 (d_ff // T, h)
    partial = torch.matmul(act, w_down)
    if dist.is_initialized() and group is not None:
        dist.all_reduce(partial, op=dist.ReduceOp.SUM, group=group)
    return partial
```

该实现片段展示了典型 Megatron-LM 风格前馈层的前向张量并行流转逻辑，单卡仅持有总参数量的 $1/T$。

### 2.3 AllReduce同步点设计

在仅包含前向传播的大语言模型推理过程中，每一个 Transformer 层精确包含两个 AllReduce 同步点：一个位于注意力输出投影之后，另一个位于前馈网络降维投影之后。

需要区分的是，在反向传播训练场景下，前向与反向共轭算子合计会在每层触发 4 次 AllReduce；而在纯推理场景下不存在梯度回传，因此每层严格对应 2 次 AllReduce。

对于包含 $L$ 个 Transformer 层的模型，单次前向推理步（无论处于预填充还是单步解码）总共触发 $2L$ 次全归约集合通信，构成了强同步屏障。

## 三、张量并行通信量精确公式推导

评估张量并行的扩展效率，必须建立从激活张量字节数到硬件链路通信耗时的定量推导模型。

### 3.1 单层激活通信字节计算

设当前前向推理步处理的有效词元总数为 $b$。在预填充阶段，$b = B \times S$（$B$ 为批次大小，$S$ 为序列长度）；在自回归解码阶段，每条请求每次前向仅推进 1 个词元，故 $b = B$。

设模型隐藏层维度为 $h$，每个元素占用的存储字节数为 $p_{\text{bytes}}$（FP16 或 BF16 下 $p_{\text{bytes}} = 2$）。一次 AllReduce 所涉及的逻辑输入输出张量大小 $M_{\text{act}}$ 为：

$$M_{\text{act}} = b \cdot h \cdot p_{\text{bytes}}$$

值得注意的是，需要通信的张量体积仅与当前步词元数 $b$ 和隐藏维度 $h$ 有关，而与权重矩阵本身的庞大体积无关。

### 3.2 环形全归约带宽开销模型

在工业级集合通信库（如 NCCL）采用的环形全归约（Ring AllReduce）算法下，一次完整的 AllReduce 被拆解为 ReduceScatter 与 AllGather 两个对称阶段。

在 $T$ 张卡组成的逻辑环中，每个阶段包含 $T - 1$ 步邻接传输，每步每张卡发送并接收 $\frac{M_{\text{act}}}{T}$ 字节的数据块。因此，单张卡在一次 AllReduce 中实际发送（或接收）的总字节量为：

$$V_{\text{AR}} = 2 \cdot \frac{T - 1}{T} \cdot M_{\text{act}}$$

将其代入单模型 $L$ 层共 $2L$ 次 AllReduce 同步点，可得单张 GPU 在单次前向推理步中承受的张量并行总通信量 $V_{\text{TP}}$ 为：

$$V_{\text{TP}} = 2L \cdot 2 \cdot \frac{T - 1}{T} \cdot b \cdot h \cdot p_{\text{bytes}} = 4L \cdot \frac{T - 1}{T} \cdot b \cdot h \cdot p_{\text{bytes}}$$

当并行度 $T$ 从 2 增至 8 时，系数 $\frac{T-1}{T}$ 从 $0.5$ 上升至 $0.875$，单卡绝对通信量显著增加，而单卡计算量却以 $1/T$ 递减，导致计算通信比急剧收窄。

### 3.3 通信耗时与计算掩盖边界

依据经典的分布式通信 $\alpha$-$\beta$ 线性延迟模型，单次 Ring AllReduce 的理论耗时 $T_{\text{AR}}$ 由固定协议握手延迟（Latency）与带宽传输延迟（Bandwidth）两部分构成：

$$T_{\text{AR}} = 2(T - 1)\alpha + \frac{2(T - 1)}{T} \cdot \frac{M_{\text{act}}}{BW}$$

其中 $\alpha$ 代表单次点对点通信的软件栈与物理链路启动延迟，$BW$ 代表单卡有效的单向互联带宽。

```python
def estimate_tp_comm(layers, hidden, tokens, tp, bw_gbps, alpha_us):
    """基于假设输入推导 TP 前向通信量与耗时"""
    act_b = tokens * hidden * 2
    ring = 2.0 * (tp - 1) / tp
    calls = 2 * layers
    vol_mb = (calls * ring * act_b) / (1024 ** 2)
    lat_ms = calls * 2 * (tp - 1) * (alpha_us * 1e-3)
    bw_ms = (calls * ring * act_b / (bw_gbps * 1024 ** 3)) * 1e3
    return {
        "vol_mb": round(vol_mb, 2),
        "lat_ms": round(lat_ms, 2),
        "bw_ms": round(bw_ms, 2),
        "total_ms": round(lat_ms + bw_ms, 2),
    }
```

从上述推导函数可以看出关键边界：当 $b$ 较小（典型解码阶段）时，$M_{\text{act}}$ 处于百 KB 量级，此时传输时间可忽略，耗时完全由 $4L(T-1)\alpha$ 的启动延迟主导；而当 $b$ 很大（高吞吐预填充）时，带宽项成为决定性约束。

## 四、流水线并行调度与气泡占比推导

当跨节点高速互联带宽不足以支撑高频率全归约时，流水线并行（Pipeline Parallelism，PP）通过按模型层深度切分来压缩跨设备通信量。

### 4.1 朴素串行执行气泡成因

流水线并行将全部 $L$ 个 Transformer 层均分为 $P$ 个连续阶段（Stage），每张设备仅负责连续 $L / P$ 层的计算与对应的 KV Cache 存储。

与张量并行不同，流水线阶段之间仅在相邻边界处传递中间激活张量，通信原语为轻量级的点对点 `Send` 与 `Recv`。单次边界通信量仅为 $M_{\text{act}} = b_{\mu} \cdot h \cdot p_{\text{bytes}}$，既无全局归约，也与层数 $L$ 无关。

然而，若直接将完整批次作为整体依次流过 $P$ 个阶段，任意时刻仅有 1 个阶段处于有效计算状态，其余 $P - 1$ 个阶段全部处于等待上游激活的空闲状态，此类设备空闲时间片即为流水线气泡（Bubble）。在朴素单批次串行模式下，计算利用率低至 $1/P$。

### 4.2 GPipe调度气泡公式

为提升设备并发利用率，GPipe 调度机制将单步全局批次进一步切分为 $M$ 个更小的微批次（Micro-batch），并让多个微批次在 $P$ 个阶段间以流水线重叠推进。

在纯前向推理场景下，设单个微批次在任一负载均衡阶段的前向计算耗时为 $t_f$，且点对点通信已通过双缓冲与计算部分重叠或耗时极微。第 1 个微批次在经过 $P - 1$ 步启动填充后于第 $P$ 阶段完成，随后其余 $M - 1$ 个微批次以每拍 $t_f$ 的节奏陆续流出。

```mermaid
flowchart TB
    subgraph S1["Stage 1 (Layers 1..L/P)"]
        A1["MB1"] --> A2["MB2"] --> A3["MB3"] --> A4["MB4"] --> AB1["空闲气泡 P-1"]
    end
    subgraph S2["Stage 2"]
        B0["气泡 1"] --> B1["MB1"] --> B2["MB2"] --> B3["MB3"] --> B4["MB4"]
    end
    subgraph S3["Stage 3"]
        C0["气泡 2"] --> C1["MB1"] --> C2["MB2"] --> C3["MB3"] --> C4["MB4"]
    end
    subgraph S4["Stage 4"]
        D0["气泡 3"] --> D1["MB1"] --> D2["MB2"] --> D3["MB3"] --> D4["MB4"]
    end
```

由此可直接推导出 $M$ 个微批次全部完成前向计算的总墙钟时间为：

$$T_{\text{total}} = (M + P - 1) \cdot t_f$$

单个流水线阶段在整个周期内的有效计算时间与空闲气泡时间分别为：

$$T_{\text{useful}} = M \cdot t_f, \quad T_{\text{bubble}} = (P - 1) \cdot t_f$$

因此，流水线并行在推理前向下的气泡占比（Bubble Fraction）严格等于：

$$R_{\text{bubble}} = \frac{T_{\text{bubble}}}{T_{\text{total}}} = \frac{P - 1}{M + P - 1}$$

该公式清晰揭示出气泡收敛规律：只有当微批次切分数 $M$ 远大于流水线级数 $P$ 时（如工业经验要求 $M \ge 4P$），气泡占比才能压缩至 $20\%$ 以下。

### 4.3 1F1B微批次显存优化

在涉及反向传播的训练或微调任务中，GPipe 需等全部 $M$ 个微批次前向结束后才统一执行反向计算，因此每个阶段必须缓存全部 $M$ 个微批次的中间激活，激活显存随 $M$ 线性膨胀。

1F1B（One Forward One Backward）调度策略通过让各阶段在完成启动填充后交替执行一次前向与一次反向，使前向激活随反向推进即时释放，从而将峰值激活缓存需求从 $O(M)$ 压缩至 $O(P)$。

传统非交错 1F1B 的起停空槽总量并未减少，气泡占比仍为 $\frac{P - 1}{M + P - 1}$。

若要进一步压低训练气泡，需引入交错式 1F1B，为每卡分配 $v$ 个虚拟阶段，将气泡占比降至 $\frac{P - 1}{v \cdot M + P - 1}$，但点对点通信频率会放大 $v$ 倍。

```python
def calc_pipeline_metrics(stages, micro_batches, comp_ms, p2p_ms):
    """基于假设输入推导流水线气泡占比与步长耗时"""
    slot_ms = comp_ms + p2p_ms
    total_slots = micro_batches + stages - 1
    bubble_slots = stages - 1
    ratio = bubble_slots / total_slots
    return {
        "total_slots": total_slots,
        "bubble_pct": round(ratio * 100, 2),
        "total_ms": round(total_slots * slot_ms, 2),
    }
```

而在自回归解码中，生成下一词元严格依赖上一词元输出，单请求必须穿行完整 $P$ 级流水线。部署流水线并行需结合连续批处理维持充足微批次，否则低并发下气泡与尾延迟均会急剧恶化。

## 五、假设场景下的定量对比与边界测算

为直观呈现两类并行模式在不同网络拓扑与负载形态下的数量级差异，以下设定一组假设参数进行定量推导演示，所有数值均仅作为公式对照示例。

### 5.1 假设模型参数与硬件基线

假设稠密模型具备如下规格：总层数 $L = 80$，隐藏维度 $h = 8192$，FP16 精度（$p_{\text{bytes}} = 2$）。权重约 140 GB，需 8 张 80 GB 显卡方能兼顾较大 KV Cache。

通信链路设定两组假设基线：机内 NVLink 有效单向带宽 $BW_{\text{nv}} = 400\text{ GiB/s}$，启动延迟 $\alpha_{\text{nv}} = 5\ \mu\text{s}$。

跨节点 200 Gbps 网络则假设有效带宽 $BW_{\text{net}} = 25\text{ GiB/s}$，单步启动延迟 $\alpha_{\text{net}} = 15\ \mu\text{s}$。

推理负载取两组假设输入：预填充步总词元 $b = 4096$；解码步并发批大小 $b = 32$。

### 5.2 张量并行跨节点延迟估算

将 $L = 80$、$h = 8192$、$T = 8$ 代入第三节公式，即可推导出张量并行在两类网络下的理论通信耗时。

在解码假设输入（$b = 32$）下，单次 AllReduce 体积 $M_{\text{act}} = 32 \times 8192 \times 2 = 0.5\text{ MiB}$。

经 Ring 系数 $1.75$ 与 $2L = 160$ 次同步点累计后，单卡每步总通信量为 $140\text{ MiB}$。

在机内 NVLink 域中，160 次 AllReduce 累计 2240 步握手延迟约 $11.2\text{ ms}$，而 $140\text{ MiB}$ 传输仅约 $0.34\text{ ms}$，纯通信合计约 $11.54\text{ ms}$。

若强行将 TP=8 跨越 200 Gbps 节点边界部署，握手延迟升至 $33.6\text{ ms}$，传输耗时升至 $5.47\text{ ms}$，纯通信开销即达 $39.07\text{ ms}$，严重拖累解码速率。

在预填充假设输入（$b = 4096$）下，单次 $M_{\text{act}} = 64\text{ MiB}$，单卡总通信量达 $17.5\text{ GiB}$。

该数据量在 NVLink 域传输约需 $43.75\text{ ms}$（总计约 $54.95\text{ ms}$）；而在跨机网络上仅传输即达 $700\text{ ms}$（总计约 $733.6\text{ ms}$）。

### 5.3 流水线并行微批次权衡

作为对照，在相同 8 卡跨节点（$P = 8$，每卡 10 层）假设场景下，考察流水线并行处理 $b = 32$ 解码批的行为。

若切分为 $M = 4$ 个微批次（每微批 $b_{\mu} = 8$），单次边界 P2P 传输仅 $128\text{ KiB}$。全流程 28 次边界传递的总通信量约 $3.5\text{ MiB}$，不足 TP 单卡通信量的 $3\%$。

但在 $P = 8$、$M = 4$ 的假设下，气泡占比高达 $\frac{7}{4 + 7} \approx 63.64\%$。

仅当高并发切分出 $M = 32$ 或 $M = 64$ 个微批次时，气泡占比方可压低至 $17.95\%$ 与 $9.86\%$。

| 假设方案 | 硬件与拓扑假定 | 切分参数 | 通信量 | 耗时或气泡占比 | 瓶颈归因 |
| --- | --- | --- | --- | --- | --- |
| TP=8 机内 | NVLink 400 GiB/s | Decode $b=32$ | 140 MiB/卡 | 通信约 11.54 ms | 握手延迟主导 |
| TP=8 跨机 | RoCE 25 GiB/s | Decode $b=32$ | 140 MiB/卡 | 通信约 39.07 ms | 跨节点握手与带宽 |
| TP=8 跨机 | RoCE 25 GiB/s | Prefill $b=4096$ | 17.5 GiB/卡 | 通信约 733.6 ms | 网络带宽严重瓶颈 |
| PP=8 低并发 | RoCE 25 GiB/s | $b=32, M=4$ | 3.5 MiB 总P2P | 气泡占比 63.64% | 微批次不足致空转 |
| PP=8 高并发 | RoCE 25 GiB/s | $b=64, M=64$ | 448 MiB 总P2P | 气泡占比 9.86% | 单请求延迟拉长 |
| TP=8×PP=2 | 2机×8卡 NVLink | $M=16$ 微批 | 机间 1 次 P2P | 机间气泡 5.88% | 兼顾吞吐与延迟 |

通过上述定量对照可得出清晰结论：张量并行以高频带宽换取极低单请求延迟，适合局限于高带宽节点内；流水线并行以微批次调度换取极低跨机通信量，适合跨节点扩展模型容量。

## 六、推理框架并行配置与部署实战示例

在主流开源推理引擎（如 vLLM、TensorRT-LLM 与 SGLang）中，通常同时暴露张量并行与流水线并行参数，使工程架构能够精确匹配物理硬件拓扑。

### 6.1 节点内张量并行服务配置

针对单节点 8 卡 NVLink 机器部署大模型，应优先设置 `--tensor-parallel-size 8` 而非启用流水线并行，以彻底避免气泡损耗并维持最低首字延迟（TTFT）与词元间隔（TPOT）。

```bash
# 单机 8 卡 NVLink 启用纯张量并行推理服务示例
export CUDA_VISIBLE_DEVICES=0,1,2,3,4,5,6,7
export NCCL_P2P_LEVEL=NVL
export NCCL_IB_DISABLE=1

vllm serve /models/llama-70b-fp16 \
  --host 0.0.0.0 \
  --port 8000 \
  --tensor-parallel-size 8 \
  --pipeline-parallel-size 1 \
  --gpu-memory-utilization 0.90 \
  --max-model-len 8192 \
  --enable-chunked-prefill
```

命令中启用了分块预填充（Chunked Prefill），可将超长 Prompt 拆解为固定词元预算的微块与解码请求混批，从而平衡张量并行的计算与通信周期。

### 6.2 跨节点流水线容器编排

当模型规模进一步翻倍（如 160B 以上权重或需要支持超大规模并发 KV Cache）而跨越两台 8 卡节点时，标准工程实践是将单机内配置为 `TP=8`，跨节点配置为 `PP=2`。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: llm-hybrid-tp8-pp2
spec:
  replicas: 1
  template:
    spec:
      containers:
        - name: vllm-worker
          image: registry.internal/vllm:v0.6.4
          env:
            - { name: TP_SIZE, value: "8" }
            - { name: PP_SIZE, value: "2" }
            - { name: NCCL_NET_GDR_LEVEL, value: "5" }
          resources:
            limits:
              nvidia.com/gpu: "8"
              rdma/roce_gdr: "1"
```

配合 Ray 分布式集群运行时，主节点与工作节点各自承载 8 卡张量并行组，两台节点之间仅在层间边界执行单次 P2P 激活传输，通信量缩减两个数量级。

此外，在推理系统可观测性配置中，需预先定义合理的通信延迟与气泡占比告警基线阈值，便于自动化巡检。

```json
{
  "parallel_topology": {
    "tensor_parallel_size": 8,
    "pipeline_parallel_size": 2,
    "intra_node_link": "NVLink",
    "inter_node_link": "RoCEv2-200G"
  },
  "sla_thresholds": {
    "max_allreduce_wait_ratio": 0.25,
    "max_pipeline_bubble_ratio": 0.15,
    "max_tpot_ms": 45.0,
    "min_kv_cache_free_ratio": 0.12
  }
}
```

### 6.3 推理指标监控与SQL分析

分布式推理上线后，可通过采集各工作节点的算子剖析日志（Trace Log）写入分析型数据库，定期统计张量通信等待与流水线空转占比。

```sql
-- 统计各拓扑下的计算、AllReduce与气泡占比
SELECT
    service_topology,
    COUNT(DISTINCT step_id) AS steps,
    ROUND(AVG(compute_ms), 2) AS avg_comp_ms,
    ROUND(AVG(nccl_allreduce_ms), 2) AS avg_tp_ms,
    ROUND(AVG(pp_idle_bubble_ms), 2) AS avg_pp_ms,
    ROUND(AVG(pp_idle_bubble_ms) / NULLIF(AVG(total_step_ms), 0) * 100, 2) AS bubble_pct
FROM llm_step_traces
WHERE trace_time >= CURRENT_TIMESTAMP - INTERVAL '1 hour'
GROUP BY service_topology
ORDER BY bubble_pct DESC;
```

借助该聚合视图，可快速定位导致吞吐未随卡数线性扩展的真实瓶颈究竟来自机间 AllReduce 带宽不足，还是微批次并发不够引起的流水线空闲。

## 七、混合并行架构选型决策与反模式

在真实集群硬件约束下，单一并行模式往往难以同时满足容量、延迟与吞吐指标，必须遵循硬件拓扑匹配原则构建混合并行架构。

### 7.1 NVLink与跨机拓扑匹配

硬件互联带宽的分层结构决定了并行策略的映射边界：同一物理节点内部通过 NVLink 或 NVSwitch 互联，具备数百 GB/s 级别双向带宽与极低握手延迟；跨物理节点通常依赖 InfiniBand 或 RoCE 网卡，带宽低一个数量级。

因此，架构选型应当严格遵循“机内优先张量并行，机间优先流水线并行，多副本横向扩展优先数据并行”的三级层次结构。当单台 8 卡机器足以通过 `TP=8` 容纳模型与目标并发 KV Cache 时，横向扩展 QPS 应直接部署多组独立 `TP=8` 实例配合负载均衡器（即 DP），而非强行跨机组建更大规模的模型并行。

### 7.2 常见并行配置反模式剖析

工程实践中存在若干典型反模式，会显著拉低 GPU 利用率或恶化服务可用性。

第一类反模式是在无 NVLink 的纯 PCIe 机型上强行开启 `TP=8`。PCIe Gen4/Gen5 拓扑常需跨越 CPU Root Complex 或 NUMA 节点，单步 AllReduce 延迟陡增，实操中往往导致推理速度反而不如 `TP=4` 甚至 `PP=2 × TP=4`。

第二类反模式是在极低并发请求场景下盲目堆叠深层流水线（如 `PP=8`）。当线上同时活跃请求数长期低于微批次阈值（如并发仅 2~4 条）时，流水线将长期处于 $60\%$ 以上的气泡空转状态，同时单请求端到端延迟被无谓拉长。

第三类反模式是忽略层数整除与阶段负载均衡。若在流水线并行中将带有词表嵌入层（Embedding）与输出投影层（LM Head）的权重不加调整地均分网络层，首尾阶段往往率先触发显存溢出（OOM），迫使中间阶段被动等待。

| 硬件集群与业务场景 | 推荐并行组合 | 关键前提条件 | 需规避的反模式 |
| --- | --- | --- | --- |
| 单机 8 卡 NVLink（70B 模型） | `TP=8, PP=1` | 注意力头数可被 8 整除 | 混用 PP 引入多余气泡 |
| 单机 8 卡 PCIe 节点（无 NVLink） | `TP=2/4 × PP=4/2` | 同 NUMA 根下开启 P2P | 跨 CPU 插槽强开 TP=8 |
| 2 机 16 卡高速网络（超大模型） | `TP=8 × PP=2` | 机内 TP，机间仅 PP 边界 | 跨节点运行 TP=16 |
| 多机集群追求高吞吐（单机可装下） | 多副本 `TP=8` + DP 路由 | 网关支持前缀缓存亲和 | 跨机拉长单实例 PP |

## 八、核心技术要点总结与上线检查清单

张量并行与流水线并行的本质差异，源于二者对模型计算图的不同正交切分方向及其伴随的资源置换关系。

### 8.1 通信与气泡权衡要点归纳

张量并行在层内切分矩阵维度，每层前向固定引入 2 次 AllReduce 同步，单卡通信量正比于 $4L \cdot \frac{T-1}{T} \cdot b \cdot h \cdot p_{\text{bytes}}$。

它在单请求低延迟方面表现优异且无气泡开销，但对互联带宽与同步延迟极度敏感，解码阶段尤受启动延迟 $\alpha$ 制约。

流水线并行在层间切分网络深度，仅需在阶段边界传递单次激活张量，通信总量与模型层数 $L$ 解耦。它突破了跨机互联带宽限制，但引入了占比为 $\frac{P-1}{M+P-1}$ 的空闲气泡，且依赖足够多的微批次并发来摊薄空转损耗。

### 8.2 生产环境上线前核查清单

在将分布式大模型推理服务正式投入生产流量前，建议逐项核验以下基础设施与参数配置指标：

1. **硬件拓扑校验**：通过 `nvidia-smi topo -m` 确认所有参与同一张量并行组（TP Group）的 GPU 之间处于 NVLink（NV#）直连或同 NUMA 根下，禁止无意识跨 QPI/UPI 总线执行高频 AllReduce。
2. **整除性约束核查**：确认模型的注意力头数（`num_attention_heads`）以及分组查询键值头数（`num_key_value_heads`）能够被 `TP_SIZE` 整除，且隐藏层总层数能够合理分配给 `PP_SIZE` 各阶段，首尾阶段预留词表与输出头显存余量。
3. **跨机网卡与 RDMA 状态**：当配置 `PP_SIZE > 1` 跨节点部署时，确认 NCCL 环境变量正确绑定高速网卡且 GPUDirect RDMA 处于激活状态，防止通信回落至普通 TCP 套接字导致激活传递阻塞。
4. **微批次与连续批处理匹配**：评估业务峰值与低谷并发分布，确保 `max_num_seqs` 与分块预填充参数足以在流水线并行下维持 $M \ge 4P$ 的有效微批次深度，避免系统长期处于高气泡空转区间。
5. **降级与熔断基线**：在监控面板配置 `AllReduce` 耗时占比、单步 `TPOT` 尾延迟与显存利用率阈值告警，当网络链路抖动触发降速时能够及时摘除异常节点。
