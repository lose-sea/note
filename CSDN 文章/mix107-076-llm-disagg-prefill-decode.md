# LLM Prefill 与 Decode 分离部署原理解析：KV 传输带宽与算力匹配

> 大语言模型自回归推理包含 Prefill（首字计算）与 Decode（逐词解码）两个特征截然不同的阶段。传统混部模式使两阶段在同一组 GPU 上争抢算力与高带宽显存（HBM）资源，造成 TTFT（首字延迟）与 TPOT（单 Token 生成延迟）相互掣肘。本文系统解析 PD 分离架构的演进逻辑、KV Cache 传输带宽定量模型、异步零拷贝传输通道以及异构算力配比推导方法。

## 一、推理两阶段的计算与访存本质差异

自回归 Transformer 架构的推理过程具有鲜明的阶段分化特性。理解两阶段在硬件利用率上的结构性矛盾，是设计 PD 分离架构的理论前提。

### 1.1 首字计算密集特征解析

Prefill 阶段负责一次性并行处理输入 Prompt 中的全部 Token，计算各层的 Query、Key、Value 矩阵投影并完成完整的自注意力运算，最终输出第一个生成 Token。

由于整段上下文长度 $S_{in}$ 在一次前向传播中同时参与矩阵乘（GEMM）运算，其算术强度（Arithmetic Intensity，即每字节访存对应的浮点运算次数）随批大小与序列长度线性放大。

在现代 GPU 架构下，只要输入序列达到数百 Token，Prefill 阶段即可跨越硬件 Roofline 模型的拐点，进入典型的计算受限（Compute-Bound）区间，Tensor Core 利用率处于高位。

### 1.2 逐词解码访存瓶颈机制

Decode 阶段每次前向传播仅针对新生成的 1 个 Token 计算注意力与前馈网络输出，同时需要从显存中读取此前所有历史上下文的 KV Cache 参与点积运算。

由于单次计算的矩阵维度退化为向量-矩阵乘（GEMV），算术强度极低。GPU 的核心耗时并不在于浮点单元计算，而在于将数十 GB 的模型权重与不断膨胀的 KV Cache 从 HBM 搬运至片上 SRAM。

因此，Decode 阶段属于典型的访存受限（Memory-Bound）负载，单纯堆叠高算力芯片无法按比例缩短 TPOT，决定单步延迟的核心指标是 HBM 显存带宽与互联带宽。

### 1.3 混部模式下的双向干扰

在未分离的传统调度引擎中，即使采用 Continuous Batching（连续批处理）或 Chunked Prefill（分块预填充），同一实例仍需交替或共置执行两种任务。

当长 Prompt 请求进入 Prefill 计算时，会独占 SM（流式多处理器）计算资源，导致同卡上正在进行的 Decode 请求被迫暂停或算力被抢占，引发严重的 TPOT 抖动。

反之，Decode 阶段累积的庞大 KV Cache 长期占据显存容量，直接压缩了新请求执行 Prefill 所需的并发空间，迫使系统在首字响应与吞吐稳定性之间做出艰难妥协。

| 评估维度 | Prefill 阶段（首字计算） | Decode 阶段（逐词解码） | 混部共置的主要冲突 |
| --- | --- | --- | --- |
| 运算形态 | 高维矩阵乘（GEMM） | 向量与矩阵乘（GEMV） | 算子调度抢占 SM 与指令流水线 |
| 硬件瓶颈 | FP16/BF16/FP8 峰值算力 | HBM 显存带宽与容量 | 算力型任务与带宽型任务无法各自满载 |
| 延迟指标 | TTFT（Time To First Token） | TPOT（Time Per Output Token） | 长输入 Prefill 直接拉高同批解码 TPOT |
| 扩缩容诉求 | 随输入长度与并发 RPS 弹性扩容 | 随上下文容量与输出流并发扩容 | 耦合扩容导致冗余 GPU 与显存浪费 |

## 二、PD分离架构的拓扑演进与核心组件

PD 分离（Disaggregated Prefill-Decode）将原本耦合在单一推理引擎中的两个阶段解耦至独立的计算实例池，通过高速网络完成中间状态流转。

### 2.1 控制面请求路由调度机制

在分离式拓扑中，外部请求首先抵达全局调度网关（Router / Scheduler）。网关并不直接执行模型计算，而是维护所有 P 实例与 D 实例的实时负载视图。

调度器依据输入长度、前缀缓存命中状态（Prefix Cache Hit）、各节点队列深度以及目标节点剩余显存容量，为当前请求选定一对匹配的 P 节点与 D 节点。

请求路由确立后，Prompt 先下发至 P 节点完成预填充，随后控制面协调 P 节点将生成的 KV Cache 异步推送或由 D 节点主动拉取至解码实例显存。

```mermaid
flowchart LR
    C["客户端请求 (Prompt)"] --> R["全局调度网关 (Router)"]
    R -->|"1. 分配 P 节点"| P["Prefill 实例池 (高算力型)"]
    R -->|"2. 预留显存槽位"| D["Decode 实例池 (高带宽/大显存型)"]
    P -->|"3. 逐层异步写回 KV Cache"| T["高速传输平面 (RDMA / NVLink)"]
    T -->|"4. 零拷贝接收映射"| D
    D -->|"5. 流式返回 Token"| C
```

### 2.2 异构实例池的角色划分

物理拆解后，Prefill 实例池（P 池）专注于高密度浮点计算与较低的通信依赖，通常采用中等张量并行度（TP），优先配置单卡算力密度高的加速卡。

Decode 实例池（D 池）则承担长周期的状态驻留与连续解码任务，对单卡 HBM 带宽与显存总量要求严苛。在超大参数模型场景中，D 池常结合高 TP 或专家并行（EP）以聚合多卡显存带宽。

通过角色解耦，两类实例池可以独立配置不同的并行策略、Batch 调度上限以及弹性扩缩容阈值，消除彼此的显存与算力挤压。

### 2.3 跨节点通信与状态协调

PD 分离引入了额外的跨实例状态同步开销，主要包括元数据握手、显存块句柄（Block Table）映射以及数据传输完成通知。

控制面需要确保 D 节点在接收完某一请求所需的全部 KV Block 之前，不将其调度进入解码批次；同时在传输完成后及时释放 P 节点上的临时 KV 缓冲区。

若缺少轻量级的元数据协调协议，握手延迟本身就可能吞噬架构分离带来的首字收益，因此工业界普遍将控制信令与数据面搬运解耦，采用无锁队列或独立侧车进程处理状态通知。

## 三、KV缓存容量与传输带宽定量建模

部署 PD 分离架构前，必须对单次请求的 KV Cache 体积及跨节点传输所需带宽进行精确建模，以确认网络基础设施不会成为新的系统瓶颈。

### 3.1 单请求缓存体积计算模型

对于采用标准多头注意力（MHA）或分组查询注意力（GQA）的大语言模型，单 Token 在全部网络层中占用的 KV Cache 字节数由层数、KV 头数、头维度及数值精度共同决定。

计算公式为：$M_{token} = 2 \times L \times H_{kv} \times D_{head} \times B_{dtype}$。其中系数 2 代表 Key 与 Value 两个张量，$L$ 为模型总层数，$H_{kv}$ 为 KV 注意力头数，$D_{head}$ 为单头维度，$B_{dtype}$ 为单元素字节数。

对于长度为 $S_{in}$ 的输入上下文，待传输的 KV 数据总量为 $V_{kv} = S_{in} \times M_{token}$。采用 GQA 架构的模型由于大幅缩减了 $H_{kv}$，其跨节点传输压力远低于早期 MHA 模型。

### 3.2 传输带宽与延迟边界推导

为避免 KV 传输拖累用户体验，数据传输耗时 $T_{xfer}$ 必须严格控制在目标 TTFT 预算的一定比例之内，或者能够被计算过程完全掩盖。

若假设网络有效负载利用率为 $\eta$（通常因协议头与拥塞控制折算为 0.80～0.90），链路可用理论带宽为 $BW_{net}$，则单请求纯传输耗时为 $T_{xfer} = \frac{V_{kv}}{BW_{net} \times \eta}$。

以下 Python 脚本用于定量演示不同假设模型规格与输入长度下的 KV 体积及理论传输耗时，全部输入参数均为推导演示用的假设数值：

```python
def calc_kv_transfer_cost(
    layers: int, kv_heads: int, head_dim: int,
    dtype_bytes: int, prompt_tokens: int,
    link_gbps: float, efficiency: float = 0.85
) -> dict:
    # 计算单 Token 的 KV 字节数（2 表示 K 和 V）
    bytes_per_tok = 2 * layers * kv_heads * head_dim * dtype_bytes
    total_bytes = bytes_per_tok * prompt_tokens
    total_mb = total_bytes / (1024 ** 2)
    eff_bytes_per_s = (link_gbps * 1e9 / 8) * efficiency
    xfer_ms = (total_bytes / eff_bytes_per_s) * 1000
    return {
        "kv_per_tok_kb": round(bytes_per_tok / 1024, 2),
        "total_kv_mb": round(total_mb, 2),
        "xfer_ms": round(xfer_ms, 2),
    }

# 假设输入：80层、8个KV头、128维、BF16(2B)、4096长度、400Gbps链路
print(calc_kv_transfer_cost(80, 8, 128, 2, 4096, 400.0))
```

### 3.3 量化压缩对带宽的缩减

当业务请求普遍包含万级以上长上下文，或集群跨机仅具备 100Gbps 以太网时，原始 BF16 精度的 KV Cache 传输将成为显著瓶颈。

通过在线将 KV Cache 量化至 FP8（E4M3/E5M2）或 INT8 配合分组缩放因子（Per-Group Scaling），可将单 Token 的 KV 体积直接压缩约 50%。

此外，部分框架支持在 P 节点端完成高精度计算后，于写入传输缓冲区前就地执行 KV 量化编码，并在 D 节点执行注意力算子时直接融合反量化（Dequantize），兼顾传输带宽减负与显存容量节省。

| 假设场景（推导演示输入） | 层数 / KV头 / 精度 | 输入长度 | 单请求 KV 体积 | 100Gbps (85%效率) 耗时 | 400Gbps (85%效率) 耗时 |
| --- | --- | --- | --- | --- | --- |
| 轻量 GQA 模型 | 32 层 / 8 头 / BF16 | 4,096 | 512.0 MB | 50.56 ms | 12.64 ms |
| 70B 级 GQA 模型 | 80 层 / 8 头 / BF16 | 4,096 | 1,280.0 MB | 126.40 ms | 31.60 ms |
| 70B 级超长上下文 | 80 层 / 8 头 / BF16 | 32,768 | 10,240.0 MB | 1,011.20 ms | 252.80 ms |
| 70B 级启用 FP8 量化 | 80 层 / 8 头 / FP8 | 32,768 | 5,120.0 MB | 505.60 ms | 126.40 ms |

## 四、跨节点KV传输通道与零拷贝实现

仅靠提升物理网卡速率并不足以实现低延迟切换，传输通道的设计核心在于避免 CPU 内存中转并实现计算与通信的深度重叠。

### 4.1 逐层异步流水线传输机制

若等待 P 节点将模型全部 $L$ 层的计算彻底完成后再统一发起 KV 发送，网络链路在 Prefill 计算期间处于闲置状态，传输延迟会完整叠加到 TTFT 上。

逐层异步（Layer-wise Pipelining）传输策略利用各层依赖顺序：第 $i$ 层的 Key 与 Value 刚计算落盘至显存，立即在独立 CUDA Stream 上触发异步 RDMA Write。

在此同时，计算流继续执行第 $i+1$ 层的注意力与 MLP 算子。只要单层网络传输耗时小于单层计算耗时，绝大部分 KV 搬运时间即可被计算过程掩盖。

```text
计算流 (Compute Stream): [Layer 0] -> [Layer 1] -> [Layer 2] -> ... -> [Layer N-1]
                                |          |          |                    |
传输流 (Xfer Stream)   :        +->[RDMA L0]+->[RDMA L1]+-> ...             +->[RDMA L(N-1)]
                                                                               |
Decode 触发时机        :                                                       +-> 首字接续解码
```

### 4.2 RDMA与NVLink选型

在传输介质选择上，单机多卡或超节点内部署的 P/D 实例优先通过 NVLink（结合 NVSwitch 与 P2P Memory Access）直接互写显存，单向带宽可达数百 GB/s。

当 P 池与 D 池跨物理服务器扩展时，必须依赖基于 InfiniBand 或 RoCEv2 的 GPUDirect RDMA（GDR），确保数据在显存与网卡（NIC）之间直接通过 PCIe 总线 DMA 传输。

若集群缺乏 GDR 硬件支持而退化为传统 TCP Socket 或经由主机 DRAM 拷贝，PCIe 往返带宽折损与内核协议栈开销将使传输耗时翻倍甚至引发严重的尾延迟毛刺。

### 4.3 显存预注册与零拷贝路径

RDMA 传输要求内存区域预先完成锁页与地址转换注册（Memory Registration，即 `ibv_reg_mr`）。若每次请求动态申请并注册显存块，微秒级甚至毫秒级的内核注册开销会破坏流水线节奏。

因此，高性能推理引擎会在启动阶段将整个 PagedAttention 物理显存池（KV Block Pool）一次性注册为全局固定 Memory Region，后续按离散页表（Block ID 列表）直接拼接散列表达（Scatter-Gather List）发起零拷贝传输。

以下 YAML 片段展示了一种典型分布式传输引擎（参考 NIXL / Mooncake 等设计理念）在 P/D 实例间的传输通道配置结构：

```yaml
kv_transfer:
  role: "kv_producer"
  engine: "nixl_ucx"
  transport:
    protocol: "rdma_write"
    devices: ["mlx5_0", "mlx5_1"]
    enable_gdr: true
  memory_pool:
    pre_register_mr: true
    block_size_tokens: 16
    async_layer_flush: true
    max_inflight_ops: 64
  handshake:
    control_plane: "zmq_tcp"
    timeout_ms: 1500
```

## 五、首字与解码节点算力配比推导

PD 分离虽然消除了阶段间干扰，但也改变了集群资源的静态分配方式。若 P 实例与 D 实例数量配比失衡，必然导致一侧算力空转而另一侧请求积压。

### 5.1 吞吐与延迟双约束方程

确定合理的 $N_P : N_D$（Prefill 实例数与 Decode 实例数之比）需同时满足流量守恒与双端 SLO（服务等级目标）约束。

假设系统到达请求率为 $\lambda$（Req/s），平均输入长度 $S_{in}$，平均生成输出长度 $S_{out}$。单台 P 节点在满足 $\text{TTFT} \le \text{SLO}_{ttft}$ 约束下的稳态处理能力为 $C_P$（Tokens/s）。

单台 D 节点在满足 $\text{TPOT} \le \text{SLO}_{tpot}$ 约束下的并发 Token 吐出能力为 $C_D$（Tokens/s），则理论最小节点需求满足：$N_P \ge \frac{\lambda \cdot S_{in}}{C_P}$ 且 $N_D \ge \frac{\lambda \cdot S_{out}}{C_D}$。

以下 Python 代码基于假设的业务输入输出长度与假设硬件吞吐基线，演示了不同输入输出比例下的理论实例配比推导过程：

```python
import math

def estimate_pd_ratio(
    rps: float, s_in: int, s_out: int,
    p_tok_per_s: float, d_tok_per_s: float
) -> dict:
    # 推导演示：依据流量守恒计算 P 与 D 最小实例数
    need_p = (rps * s_in) / p_tok_per_s
    need_d = (rps * s_out) / d_tok_per_s
    n_p = math.ceil(need_p)
    n_d = math.ceil(need_d)
    ratio = round(need_p / need_d, 2)
    return {
        "raw_p": round(need_p, 2), "raw_d": round(need_d, 2),
        "nodes_p": n_p, "nodes_d": n_d, "p_to_d_ratio": ratio
    }

# 假设输入：20 RPS，输入2048，输出512，假设单P吞吐12000 tok/s，单D吞吐2400 tok/s
print(estimate_pd_ratio(20.0, 2048, 512, 12000.0, 2400.0))
```

### 5.2 异构硬件选型匹配逻辑

从硬件经济性角度出发，PD 分离允许两类实例池采用完全不同的芯片型号与单机拓扑，实现成本与性能的最优匹配。

P 池核心诉求是极致的 Tensor Core 算力与足够大的显存带宽以支撑短时并发，高算力密度加速卡配合低 TP 切分能够避免跨卡 AllReduce 通信损耗，提升首字吞吐上限。

D 池核心诉求是单位价格下的 HBM 总带宽与显存容量。某些算力相对适中但 HBM 容量充沛或访存带宽突出的推理卡，在 Decode 池中的性价比往往显著高于旗舰训练卡。

### 5.3 并发度波动与弹性配比

线上业务的工作负载并非恒定不变，例如代码补全场景呈现高 $S_{in}$、低 $S_{out}$ 特征，而长文生成或深度思考（Reasoning）模型则呈现极高的 $S_{out}$ 占比。

固定死板的 $N_P : N_D$ 静态划分在昼夜流量形态切换时会出现利用率低谷。成熟的部署架构会在实例池边界保留部分“混合弹性节点”（Elastic / Hybrid Nodes）。

当监控检测到 P 池排队深度持续超过安全水位而 D 池显存富余时，编排控制器可将弹性节点动态切换为 P 角色并重载路由权重，从而平滑吸收突发长上下文洪峰。

| 假设业务负载模型 | 假设 $S_{in}$ / $S_{out}$ | 假设单 P / 单 D 吞吐 (tok/s) | 20 RPS 理论需求 ($N_P$ / $N_D$) | 推荐异构配比与硬件倾向 |
| --- | --- | --- | --- | --- |
| 短问短答对话 | 512 / 512 | 15,000 / 2,500 | 0.68 / 4.10（1 : 5） | 少量高算力 P 节点，多台高带宽 D 节点 |
| RAG 长文档摘要 | 8,192 / 512 | 12,000 / 2,000 | 13.65 / 5.12（14 : 6） | P 池占比大幅上升，需优先扩容计算卡 |
| 深度推理长输出 | 1,024 / 4,096 | 14,000 / 1,800 | 1.46 / 45.51（2 : 46） | 极度偏向 D 池，需大显存聚合与高批处理 |
| 代码仓库级分析 | 16,384 / 1,024 | 11,000 / 1,600 | 29.79 / 12.80（30 : 13） | 双池均高负载，依赖 FP8 KV 压缩传输 |

## 六、请求调度路由与前缀缓存协同设计

若仅将请求随机均衡分发至 P 节点和 D 节点，不仅会浪费宝贵的前缀计算结果，还可能导致 D 节点因单点显存碎片化而拒收新迁移来的 KV Cache。

### 6.1 上下文感知路由选择算法

PD 调度器需要具备状态感知能力，在为新请求匹配实例组合时综合考量 P 节点队列等待时间、前缀缓存匹配度以及 D 节点的可用空闲 Block 数量。

具体而言，针对 P 节点的选路以“最小化预期 TTFT”为目标，综合预估计算排队时长与前缀命中省去的冗余计算时长，而非简单的轮询（Round-Robin）。

针对 D 节点的选路则以“显存余量均衡与低迁移冲突”为核心，优先把短输出预期或低剩余显存占用的节点分配给即将迁入的大体积 KV 请求，防止触发抢占驱逐（Preemption）。

### 6.2 分布式前缀缓存复用机制

在多轮对话、Agent 工作流或共用 System Prompt 的高频场景中，不同请求的开头数千个 Token 往往高度一致。

若各 P 节点仅维护本地显存级 Prefix Cache（如 Radix Tree），路由失衡会导致大量重复计算；更高效的方案是引入全局 KV 索引目录（Global KV Directory）。

当新请求命中外部分布式缓存池（例如基于 CPU DRAM 或 NVMe SSD 构建的 L2 缓存层）时，D 节点可直接从共享存储异步拉取已缓存的 KV Prefix，甚至完全跳过 P 节点的重复预填充阶段。

以下 JSON 配置示例展示了一种路由网关的策略参数定义，用于协同控制前缀亲和性与队列溢出保护：

```json
{
  "routing_policy": "prefix_aware_least_load",
  "prefix_cache": {
    "min_match_tokens": 256,
    "affinity_weight": 0.65,
    "enable_l2_kv_offload": true
  },
  "admission_control": {
    "max_prefill_queue_tokens": 65536,
    "min_decode_free_kv_ratio": 0.12,
    "kv_transfer_timeout_ms": 2000,
    "fallback_strategy": "local_colocated_pool"
  }
}
```

### 6.3 排队防饥饿与超长上下文

在生产流量中，偶尔出现的 32K 或 64K 超长输入请求如果直接整块送入 P 节点，会造成长达数秒的排队阻塞，进而触发高并发短请求的 TTFT 超时。

因此，即便在 PD 分离架构下，P 节点内部仍建议开启 Chunked Prefill 机制，将超长上下文切分为固定尺寸（如 2,048 Token）的微批次逐段计算。

在计算每段微批次的同时即可将其对应的 KV 分块提前通过 RDMA 推送给 D 节点，实现流式预填充与分段传输的双向叠加，避免单条慢请求阻塞整组 P 节点。

为持续追踪上述调度与传输环节的实际表现，可通过以下 SQL 语句对推理遥测日志表进行分桶聚合分析，验证各阶段延迟占比：

```sql
SELECT
    DATE_TRUNC('minute', created_at) AS metric_min,
    CASE
        WHEN prompt_tokens < 2048 THEN 'short_lt_2k'
        WHEN prompt_tokens < 8192 THEN 'medium_2k_8k'
        ELSE 'long_ge_8k'
    END AS prompt_bucket,
    COUNT(*) AS req_cnt,
    ROUND(PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY ttft_ms), 2) AS p95_ttft_ms,
    ROUND(PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY kv_xfer_ms), 2) AS p95_kv_xfer_ms,
    ROUND(AVG(kv_xfer_ms / NULLIF(ttft_ms, 0)) * 100, 1) AS xfer_ratio_pct
FROM llm_inference_telemetry
WHERE created_at >= NOW() - INTERVAL '1 hour'
GROUP BY 1, 2
ORDER BY 1 DESC, 2;
```

## 七、容器编排部署与可观测性指标体系

PD 分离架构涉及跨容器 RDMA 设备透传、大页共享内存以及细粒度分布式追踪，在 Kubernetes 集群编排与运维监控层面需要专项配置。

### 7.1 集群网络与容器资源配置

在 Kubernetes 环境下部署 P/D 实例 Pod 时，必须显式申请 RDMA 硬件设备资源（如 Mellanox Device Plugin 暴露的 `rdma/roce_gdr`），并开启 `IPC_LOCK` 能力以允许进程锁定显存与物理页。

同时，多卡实例内的张量并行进程依赖 `/dev/shm` 进行进程间状态协调，默认 64MB 的容器共享内存上限极易引发 NCCL 或分布式 KV 引擎初始化崩溃，必须挂载大容量 `emptyDir`（`medium: Memory`）。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: llm-decode-pool
spec:
  template:
    spec:
      containers:
        - name: decode-worker
          image: registry.example.internal/llm/vllm-pd:0.8.2
          securityContext:
            capabilities:
              add: ["IPC_LOCK"]
          resources:
            limits:
              nvidia.com/gpu: 4
              rdma/roce_gdr: 1
          volumeMounts:
            - name: dshm
              mountPath: /dev/shm
      volumes:
        - name: dshm
          emptyDir:
            medium: Memory
            sizeLimit: 16Gi
```

### 7.2 关键延迟拆解与监控告警

在传统监控体系中，TTFT 常被视为单一黑盒指标。在 PD 分离环境下，必须将 TTFT 精细拆解为：网关排队耗时（Queue）、P 节点纯计算耗时（Prefill Compute）、元数据握手耗时（Handshake）以及 KV 跨节点传输耗时（KV Transfer）。

若观测到 `kv_xfer_ms` 占比异常攀升而计算时间稳定，通常指向 RDMA 拥塞（ECN/PFC 触发频繁）、网卡 PCIe 降速或 GDR 未生效退化为 CPU 路径。

发布前可通过以下 Bash 命令组合快速核验宿主机拓扑、InfiniBand/RoCE 链路速率及 GPUDirect RDMA 挂载状态：

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "=== 1. 检查 GPU 与网卡 PCIe 拓扑亲和性 ==="
nvidia-smi topo -m

echo "=== 2. 检查 RDMA 网卡物理端口速率与状态 ==="
ibstat | grep -E "State:|Physical state:|Rate:"

echo "=== 3. 检查 GPUDirect RDMA 内核模块 ==="
lsmod | grep -E "nvidia_peermem|nv_peer_mem" || echo "WARN: peermem未加载"

echo "=== 4. 检查 RDMA 设备链表 ==="
rdma link show
```

### 7.3 容错降级与连接故障隔离

分离式架构将单次推理的故障面从单节点扩展到了“P 节点 + 网络链路 + D 节点”的协同链条，任何一环中断都会导致状态丢失。

当 D 节点在接收 KV Cache 过程中发生超时或异常重启时，控制面必须快速中止本次传输并清理 P 节点中尚未释放的残留显存块，避免产生隐性显存泄漏。

针对网络链路抖动或 RDMA 队列对（QP）重连异常场景，建议在网关层保留少量全功能混部实例作为兜底池，当检测到跨节点传输失败率跨越阈值时自动触发降级回退，保障核心业务连续性。

| 监控指标名称 | 所属阶段 | 建议关注方向 | 常见异常根因排查线索 |
| --- | --- | --- | --- |
| `pd_prefill_queue_wait_ms` | 路由与排队 | 上升斜率与 P99 尖刺 | P 池算力不足、长上下文阻塞或未开启分块预填充 |
| `pd_kv_transfer_duration_ms` | 跨节点传输 | 占 TTFT 比例及带宽利用率 | GDR 未启用退化为 TCP、RoCE 流控拥塞或网卡跨 NUMA |
| `pd_decode_kv_cache_usage` | D 池驻留 | 显存水位及抢占驱逐次数 | D 池并发过大、长输出积压或传输失败未回收残余 KV |
| `pd_kv_handshake_fail_total` | 控制面协调 | 单位时间增量及超时计数 | D 节点 OOM 重启、ZMQ/gRPC 心跳断连或版本协议不匹配 |

## 八、核心技术要点总结与上线检查清单

PD 分离架构通过物理拆解算力密集与访存密集两个阶段，从根本上解决了 LLM 推理中首字延迟与解码平稳性难以兼顾的难题，其落地收益高度依赖网络底座与算力配比的精细协同。

### 8.1 架构选型与边界条件总结

1. **适用边界清晰**：对于极短输入与短输出（如百字以内的简单分类）或单机可轻松消化的低并发场景，KV 跨节点传输与协调开销可能抵消分离收益，此时优先使用单机 Chunked Prefill 混部方案。
2. **带宽决定上限**：GQA 与 FP8 KV 量化能够成倍降低单请求传输体积；在长上下文（≥ 8K）且高并发场景下，必须配备具备 GPUDirect RDMA 能力的 200Gbps/400Gbps 高速无损网络并启用逐层异步传输。
3. **配比动态演化**：P 池与 D 池的最佳数量比并非固定常数，直接取决于业务真实输入输出 Token 比例以及两端硬件的峰值算力与 HBM 带宽比值，需配合自动化扩缩容与弹性节点机制。

### 8.2 生产上线前分阶段核查项

- **硬件与内核核验**：确认所有 P/D 节点均已正确加载 `nvidia_peermem` 内核模块，GPU 与对应高速网卡位于同一 PCIe Switch 或同一 NUMA 域下，无跨 Socket 流量绕行。
- **网络与传输基线**：在启用容器调度前，完成节点间 RDMA 双向带宽与延迟基准测试，验证 RoCEv2 ECN/PFC 流控配置一致性，确认大页内存与显存预注册机制正常生效。
- **容错与显存保护**：验证单侧节点故障时对端 KV Block 的超时回收逻辑，确认网关层已配置传输超时熔断及混部兜底路由，防止故障扩散引发全局雪崩。
- **可观测性闭环**：确认 TTFT 拆解指标（排队、计算、握手、传输）及 D 池 KV Cache 抢占计数已接入监控大盘与告警规则，上线初期依据真实流量特征动态微调 $N_P : N_D$ 配比。
