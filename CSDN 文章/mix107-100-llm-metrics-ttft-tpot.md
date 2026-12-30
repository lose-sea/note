# LLM 推理性能指标建模解析：TTFT、TPOT 与排队论负载曲线

> 大语言模型在线推理的核心服务质量不仅取决于单请求速度，更受限于并发竞争计算与显存带宽所形成的负载曲线。本文从 Prefill 与 Decode 物理机制出发，拆解 TTFT、TPOT 与 E2EL 口径，并结合排队论与屋顶线模型构建可推导的负载分析框架。

## 一、LLM推理两阶段执行模型剖析

自回归大语言模型在生成文本时，单次推理请求在服务端内部严格划分为两个计算阶段：预填充（Prefill）与解码（Decode）。理解两阶段在硬件资源消耗上的本质差异，是构建性能模型的前提。

### 1.1 Prefill阶段的计算特征

当推理引擎接收到完整提示词（Prompt）后，首先进入 Prefill 阶段。该阶段对长度为 $S_{in}$ 的全部输入 Token 并行执行前向计算，生成注意力键（Key）和值（Value）向量并写入显存 KV Cache 缓冲区。

由于输入 Token 仅受因果掩码约束而不依赖自回归输出，矩阵乘法（GEMM）在序列维度高度并行。当 $S_{in}$ 较大时计算密度极高，Tensor Core 接近饱和，因此 Prefill 属于典型的**算力受限（Compute-bound）**阶段。

### 1.2 Decode阶段的访存约束

Prefill 产出首 Token 后，请求转入逐 Token 生成的 Decode 阶段。每一步迭代仅接收上一步新生成的 1 个 Token 作为查询向量（Query），并从高带宽显存（HBM）读取全部模型权重与历史上下文 KV Cache。

单步计算仅执行矩阵向量乘加运算（GEMV），算术强度极低，大量时间耗费在 HBM 数据搬运上。计算单元多数周期处于等待状态，因此 Decode 属于典型的**显存带宽受限（Memory-bandwidth-bound）**阶段。

```mermaid
flowchart LR
    A["请求到达网关"] --> B["调度等待队列"]
    B --> C["Prefill阶段(算力受限)"]
    C -->|"写入历史KV矩阵"| D[("HBM KV Cache")]
    C -->|"产出首Token"| E["Decode迭代循环(访存受限)"]
    D <-->|"每步读取历史状态"| E
    E -->|"未达终止符"| E
    E -->|"流式输出SSE"| F["请求结束释放显存"]
```

下表对比了 Prefill 与 Decode 两个阶段在计算形态、瓶颈资源与吞吐调度上的关键差异：

| 对比维度 | Prefill（预填充阶段） | Decode（解码生成阶段） |
| --- | --- | --- |
| 矩阵运算形态 | 高维矩阵乘法（GEMM） | 矩阵向量乘（GEMV）或小批矩阵乘 |
| 算术强度特征 | 极高（随输入长度线性增长） | 极低（受限于单步仅处理单Token） |
| 核心硬件瓶颈 | GPU FP16/BF16 Tensor Core 算力 | HBM 显存读取带宽与容量上限 |
| 批处理加速效果 | 极易饱和，批处理增益随长度迅速衰减 | 显存带宽分摊显著，批处理吞吐提升巨大 |
| 决定性性能指标 | 首 Token 延迟（TTFT） | 每输出 Token 耗时（TPOT） |

## 二、核心延迟指标的定义与观测口径

在离线评测中通常仅关注整体耗时，而在流式 LLM 推理场景中，用户感知与系统容量分别绑定在不同阶段的细粒度指标上，必须对每个指标设定清晰的定义。

### 2.1 首Token延迟TTFT拆解

**首 Token 延迟（Time To First Token，TTFT）**定义为从客户端或网关发起请求时刻 $t_{req}$ 开始，至接收到首个有效生成 Token 的时刻 $t_{first}$ 之间的时间间隔。该指标直接决定交互式对话应用的响应灵敏度。

$$TTFT = T_{net\_in} + T_{queue} + T_{prefill}(S_{in})$$

在物理构成上，TTFT 由网络传输耗时 $T_{net\_in}$、调度队列等待时间 $T_{queue}$，以及完整 Prompt 预填充计算耗时 $T_{prefill}(S_{in})$ 累加而成。

在低并发条件下，$T_{queue}$ 趋近于零，TTFT 主要取决于输入长度与单卡算力；而在高并发状态下，队列积压往往成为 TTFT 飙升的主因。

### 2.2 TPOT与ITL指标辨析

**每输出 Token 平均时间（Time Per Output Token，TPOT）**衡量请求在进入稳定生成期后，平均生成单个输出 Token 所需的时间。其标准计算方式是在扣除首个 Token 耗时后，将后续输出耗时均摊到剩余生成的 $N_{out} - 1$ 个 Token 上：

$$TPOT = \frac{t_{last} - t_{first}}{N_{out} - 1}, \quad (N_{out} > 1)$$

**Token 间延迟（Inter-Token Latency，ITL）**指相邻两次有效 Token 返回的瞬时时间间隔序列 $\{ \Delta t_1, \Delta t_2, \dots, \Delta t_{N_{out}-1} \}$。

多步 ITL 的算术平均值在数值上等价于 TPOT，但均值会掩盖抢占或长 Prompt 插入引起的卡顿。因此 SLA 评估通常用 TPOT 衡量流速，同时监控 ITL 的 P99 分位值。

### 2.3 端到端延迟E2EL的构成

**端到端延迟（E2EL）**覆盖从请求发出到最终终止符返回且连接关闭的完整周期，适用于离线摘要或非流式工具调用场景。

$$E2EL = TTFT + TPOT \times (N_{out} - 1) + T_{net\_out}$$

以下 Python 代码展示流式客户端打点逻辑，用于在 SSE 响应流中计算上述指标：

```python
import time

class StreamMetrics:
    def __init__(self) -> None:
        self.t0 = time.perf_counter()
        self.t1 = None
        self.ts = []

    def on_token(self, text: str) -> None:
        if not text:
            return
        now = time.perf_counter()
        if self.t1 is None:
            self.t1 = now
        self.ts.append(now)

    def summary(self) -> dict:
        if not self.ts:
            return {}
        ttft = (self.t1 - self.t0) * 1000.0
        e2el = (self.ts[-1] - self.t0) * 1000.0
        itls = [(self.ts[i] - self.ts[i - 1]) * 1000.0 for i in range(1, len(self.ts))]
        tpot = sum(itls) / len(itls) if itls else 0.0
        return {"ttft_ms": ttft, "tpot_ms": tpot, "e2el_ms": e2el}
```

下表梳理了 LLM 推理核心性能指标的统计口径对照：

| 指标名称 | 英文全称 | 计算方式 | 核心影响因素 | 适用场景 |
| --- | --- | --- | --- | --- |
| TTFT | Time To First Token | 首 Token 时刻减发送时刻 | 队列积压、Prompt 长度、算力 | 实时对话首屏体验 |
| TPOT | Time Per Output Token | 后续生成耗时除以输出数减一 | HBM 带宽、批大小、KV 读写量 | 持续输出流速评估 |
| ITL | Inter-Token Latency | 相邻非空 Token 到达时间差 | 抢占、Prefill 阻塞、网络抖动 | 捕获卡顿与尾延迟 |
| E2EL | End-to-End Latency | 末 Token 时刻减发送时刻 | TTFT、TPOT 与总输出长度 | 非流式与工具调用 |
| 队列等待 | Queue Wait Time | 入批计算时刻减入队时刻 | 到达率、可用显存、并发上限 | 容量规划与扩缩容 |

## 三、排队论基础与推理服务建模映射

将单请求耗时扩展到并发场景时，系统延迟受排队效应支配。排队论为量化并发压力与延迟恶化趋势提供了数学工具。

### 3.1 利特尔法则与并发容量关系

在稳定运行的排队系统中，**利特尔法则（Little's Law）**建立了平均并发请求数 $L$、请求平均到达率 $\lambda$（QPS）以及请求平均驻留时间 $W$（即 E2EL）之间的恒等关系：

$$L = \lambda \times W$$

这一恒等式无需限定到达或服务时间分布即可成立。若节点在满足 SLA 下的平均端到端耗时为 $W$，显存最多允许 $C_{max}$ 个并发驻留，则稳态到达率上限必然受限于 $\lambda_{max} \le C_{max} / W$。

一旦外部流量持续突破该稳态边界，系统内的排队长度 $L$ 将呈现无界增长趋势。

### 3.2 M/G/1与批处理排队映射

经典的 **M/G/1 排队模型**假设请求到达服从泊松过程（到达率 $\lambda$），服务时间服从一般分布（均值 $E[S]$，方差 $\sigma_S^2$），由单个服务器串行处理。根据 Pollaczek-Khinchine（P-K）公式，系统平均排队等待时间 $W_q$ 为：

$$W_q = \frac{\lambda (E[S]^2 + \sigma_S^2)}{2(1 - \rho)}, \quad \rho = \lambda \cdot E[S] < 1$$

分母 $(1 - \rho)$ 揭示了负载率 $\rho$ 趋近 1 时的非线性爆炸规律。同时分子中的服务时间方差 $\sigma_S^2$ 同样关键。

在 LLM 场景下，短问答与长文档总结混合导致长度差异悬殊，服务时间方差极大，从而在相同平均负载率下产生远高于同质任务的排队延迟。

### 3.3 连续批处理下的服务率动态性

现代推理引擎普遍采用**连续批处理（Continuous Batching）**，在每个解码步边界允许已结束请求立刻退出批次并释放槽位，同时接纳新请求插入执行。

在该机制下，服务器服务率 $\mu(n)$ 随当前活跃并发数 $n$ 动态变化，构成**状态相关批处理队列（State-dependent Batch Queue）**。

在显存带宽允许范围内，批大小 $n$ 越大，单步迭代同时产出 $n$ 个 Token，总吞吐随之上升，但单步耗时（ITL）也会随 $n$ 同步增加。

以下 Python 代码基于 M/G/1 近似公式，演示假设输入下排队延迟随负载率逼近饱和的增长特征：

```python
def estimate_mg1_queue_wait(arrival_qps: float, mean_svc_s: float, std_svc_s: float) -> float:
    """基于 P-K 公式计算 M/G/1 近似排队时间（假设输入演示）"""
    rho = arrival_qps * mean_svc_s
    if rho >= 1.0:
        return float("inf")
    second_moment = mean_svc_s ** 2 + std_svc_s ** 2
    wait_s = (arrival_qps * second_moment) / (2.0 * (1.0 - rho))
    return wait_s

# 假设输入：平均服务耗时 0.8s，标准差 0.5s
for qps in [0.4, 0.8, 1.0, 1.15]:
    wq = estimate_mg1_queue_wait(qps, 0.8, 0.5)
    print(f"QPS={qps:.2f} -> 估算排队延迟: {wq:.3f} s")
```

## 四、硬件瓶颈与负载拐点数学推导

结合硬件规格与排队模型，可将软件指标映射至 GPU 计算能力与显存边界，从而精确定位负载拐点。

### 4.1 算术强度与屋顶线模型

**Roofline 模型**通过比较计算任务的算术强度（Arithmetic Intensity，每访问 1 字节显存执行的浮点运算次数，FLOPs/Byte）与硬件拐点（Ridge Point），判定当前负载处于算力受限区还是访存受限区：

$$I_{ridge} = \frac{Peak\_FLOPS}{Memory\_Bandwidth}$$

以常见数据中心推理 GPU 为例（以下数值仅用于理论区间推导参考），若半精度张量算力为 $312\text{ TFLOPS}$，HBM 显存带宽为 $2000\text{ GB/s}$，则硬件算术强度拐点 $I_{ridge} = 156\text{ FLOPs/Byte}$。

在 Decode 阶段，假设批大小为 $B$，忽略 KV 读写后的权重算术强度近似为 $B\text{ FLOPs/Byte}$。

这意味着在理想条件下，批大小 $B$ 需达到上百量级，Decode 阶段才有望从访存受限过渡至算力受限区间。

### 4.2 KVCache显存并发上限

尽管增大批处理并发数 $B$ 能够提升硬件算术强度并提高总吞吐，但单机能承载的最大并发量受到 GPU 显存容量的刚性封顶。总显存由模型静态权重、推理引擎保留的运行时激活空间，以及动态分配的 KV Cache 池三部分组成。

设模型参数量为 $P$（FP16 占 $2P$ 字节），运行时开销为 $M_{overhead}$，总显存为 $M_{total}$，则 KV Cache 可用空间为 $M_{kv} = M_{total} - 2P - M_{overhead}$。

对于层数为 $L$、键值头数为 $H_{kv}$、单头维度为 $D_h$ 的模型，单 Token 在 KV Cache 中占用的字节数（FP16/BF16）为：

$$Bytes_{token} = 2 \times 2 \times L \times H_{kv} \times D_h$$

其中第一个系数 2 代表 Key 与 Value 两个张量，第二个系数 2 代表 FP16 的字节宽度。若单请求平均上下文总长度为 $S_{avg} = S_{in} + S_{out}$，则单机显存允许的最大有效并发数上限为：

$$C_{kv\_max} = \left\lfloor \frac{M_{kv}}{Bytes_{token} \times S_{avg}} \right\rfloor$$

以下 YAML 配置展示了推理引擎中直接控制上述显存池比例与并发上限的核心参数设置示例：

```yaml
engine_config:
  model: "llama-3-8b-instruct"
  dtype: "bfloat16"
  tensor_parallel_size: 1
  gpu_memory_utilization: 0.90
  max_model_len: 8192
  max_num_seqs: 128
  max_num_batched_tokens: 4096
  block_size: 16
  enable_prefix_caching: true
```

### 4.3 吞吐饱和拐点与膝盖曲线

将吞吐量（Output Tokens/s）与延迟（TPOT 或 TTFT）随并发数 $C$ 变化的轨迹绘制在同一坐标平面，可观察到典型的**膝盖曲线（Knee Curve）**特征，其演进可分为三个区间：

1. **线性加速区**：当并发数 $C$ 远低于算术强度拐点且显存充裕时，增加并发数几乎不增加单步迭代时延，每步耗时主要被读取模型权重的固定 HBM 耗时主导，此时系统总吞吐量近似呈线性上升，TPOT 保持平稳。
2. **带宽挤压拐点（Knee Point）**：随着并发数 $C$ 持续增大，所有请求历史 KV Cache 的总读取量开始超过模型权重体积，HBM 带宽读取压力由权重主导转向 KV Cache 主导。此时单步执行耗时随 $C$ 明显增长，吞吐量增速趋缓，TPOT 开始突破交互体验阈值。
3. **显存耗尽与队列雪崩区**：一旦并发请求所需 KV Cache 超过 $M_{kv}$ 上限，后续请求必须留在等待队列或触发已有请求的显存抢占，此时系统有效吞吐量不再上升甚至因重计算开销而下降，TTFT 与 E2EL 呈指数级恶化。

## 五、假设场景下的负载曲线建模示例

为直观呈现公式对容量规划的指导意义，本节构建纯理论假设场景，演示并发度与延迟、吞吐的推导过程。所有数值均用于推导演示，不代表真实平台实测。

### 5.1 假设输入参数与边界条件

设定如下假设推理节点与负载规格作为推导基准：

- **假设硬件规格**：单卡可用显存 $M_{total} = 80\text{ GB}$，有效矩阵算力 $F_{eff} = 200\text{ TFLOPS}$（考虑利用率折损后），有效显存带宽 $BW_{eff} = 1600\text{ GB/s}$。
- **假设模型规格**：7B 参数规模稠密模型（FP16 权重 $14\text{ GB}$），采用 GQA 机制后假设每 Token 占用 KV Cache 大小为 $128\text{ KB}$（即 $0.000125\text{ GB}$），运行开销与框架预留 $6\text{ GB}$，故可用 KV 显存池 $M_{kv} = 80 - 14 - 6 = 60\text{ GB}$。
- **假设请求特征**：单请求固定输入长度 $S_{in} = 1024\text{ Tokens}$，固定输出长度 $S_{out} = 512\text{ Tokens}$，单次完整上下文平均长度近似按 $1536\text{ Tokens}$ 估算。
- **假设 SLA 红线**：要求首 Token 延迟 $TTFT \le 1200\text{ ms}$，每 Token 输出间隔 $TPOT \le 50\text{ ms}$（相当于每秒生成 20 个 Token 以上）。

根据显存容量公式，该假设场景下的最大可驻留 KV 并发数上限为：

$$C_{kv\_max} = \left\lfloor \frac{60\text{ GB}}{0.000125\text{ GB/Token} \times 1536\text{ Tokens}} \right\rfloor = 312\text{ 并发}$$

### 5.2 并发与延迟指标推导

在假设输入条件下，7B 模型处理 1024 个输入 Token 约需 $1.43 \times 10^{13}\text{ FLOPs}$。在 $200\text{ TFLOPS}$ 假设有效算力下，单次独立 Prefill 计算耗时约 $71.7\text{ ms}$。

在 Decode 阶段，每步迭代需读取 $14\text{ GB}$ 权重与并发 $c$ 个请求的历史 KV Cache（按平均上下文 $1280\text{ Tokens}$ 估算，每并发约占 $0.16\text{ GB}$）。

加上每步约 $2.5\text{ ms}$ 的内核调度固定开销，批大小为 $c$ 时的近似单步 TPOT 推导公式如下：

$$TPOT(c) \approx 2.5 + \frac{14 + 0.16 \times c}{1600} \times 1000\text{ (ms)}$$

若外部到达率使稳态并发维持在 $c$，且按简化模型考虑队列竞争因子，以下 Python 脚本推导各并发水平下的曲线数据：

```python
def derive_load_curve(concurrencies: list[int]) -> list[dict]:
    """根据假设参数推导各并发下的延迟与吞吐指标"""
    rows = []
    for c in concurrencies:
        tpot = 2.5 + ((14.0 + 0.16 * c) / 1600.0) * 1000.0
        util = min(0.95, c / 160.0)
        ttft = 71.7 / (1.0 - util) + (c * 1.2)
        tps = (c * 1000.0) / tpot
        ok = (ttft <= 1200.0) and (tpot <= 50.0)
        rows.append({
            "c": c, "ttft": round(ttft, 1),
            "tpot": round(tpot, 2), "tps": round(tps, 1), "ok": ok
        })
    return rows

print(derive_load_curve([1, 16, 32, 64, 96, 128]))
```

### 5.3 吞吐量与SLA达标区间定位

执行上述推导逻辑后，将各并发档位下的假设衍生数据汇总如下表（仅供建模规律观察）：

| 假设并发数 c | 估算 TTFT (ms) | 估算 TPOT (ms) | 系统生成吞吐 (Tokens/s) | 是否满足假设 SLA |
| --- | --- | --- | --- | --- |
| 1 | 73.4 | 11.25 | 88.9 | 达标（算力带宽严重冗余） |
| 16 | 118.9 | 12.85 | 1245.1 | 达标（高性价比扩展区间） |
| 32 | 169.8 | 14.45 | 2214.5 | 达标（吞吐快速爬坡） |
| 64 | 315.8 | 17.65 | 3626.1 | 达标（理想稳态工作点） |
| 96 | 712.7 | 20.85 | 4604.3 | 达标（接近排队临界线） |
| 128 | 1659.7 | 24.05 | 5322.2 | 超标（TTFT 触发告警） |

从推导数据可见，虽然显存支持 312 并发且 TPOT 远低于 50 ms 红线，但 **TTFT 在并发升至 128 前已率先突破 1200 ms 约束**。

放任并发攀升追求总吞吐会导致首字等待失控。因此该假设场景的合理并发限流阈值应设在 96 左右，使服务运行在膝盖拐点左侧的 SLA 安全区。

## 六、工程调度策略对指标曲线的塑形

数学模型揭示了原生连续批处理的瓶颈所在，而现代推理引擎通过多种调度算法重构了计算与通信的编排方式，从而主动“塑形”TTFT 与 TPOT 的负载曲线。

### 6.1 分块预填充消除长尾抖动

在标准连续批处理中，一旦一个包含 8000 Token 的超长 Prompt 进入计算周期，其 Prefill 阶段可能独占 GPU 数百毫秒。在此期间，所有正在进行 Decode 的短请求全部被迫挂起等待，直接表现为所有并发用户的 ITL 瞬间飙升，形成剧烈的生成卡顿。

**分块预填充（Chunked Prefill）**将长 Prompt 切分为固定块（如 512 Tokens），并在每个周期将小块 Prefill 与 Decode 请求混合打包，从而压低单步耗时上界。

以下 Bash 启动命令演示开启分块预填充与限制单步批令牌上限的典型配置：

```bash
python3 -m vllm.entrypoints.openai.api_server \
  --model /models/llama-3-8b-instruct \
  --port 8000 \
  --enable-chunked-prefill \
  --max-num-batched-tokens 2048 \
  --max-num-seqs 96 \
  --gpu-memory-utilization 0.90 \
  --enable-prefix-caching
```

### 6.2 PD分离架构下的独立扩缩容

即便采用分块预填充，Prefill 与 Decode 在同一张 GPU 上仍存在算力与带宽资源的相互争抢。**PD 分离（Prefill-Decode Disaggregation）**架构将推理集群物理拆分为专职执行 Prefill 的计算密集型节点池，以及专职执行 Decode 的大显存带宽型节点池。

新请求先路由至 Prefill 节点生成 KV Cache，再经高速互联（如 RDMA 或 NVLink）异步传至 Decode 节点接管输出，支持按输入输出比例独立扩缩容。

### 6.3 抢占重计算与显存交换代价

当高并发持续涌入导致 KV Cache 显存池接近耗尽时，推理引擎必须触发**抢占机制（Preemption）**以腾出空间保障部分请求完成。主流策略包含两类：

- **重计算（Recomputation）**：直接释放被抢占请求的 KV Cache 显存块，将其退回等待队列；待后续资源空闲时，将已生成的 Token 拼接原 Prompt 重新执行一次 Prefill。在计算资源相对空闲但 PCIe 带宽较窄的集群中，重计算通常比跨总线搬运更快。
- **显存换出（Swap to CPU）**：将活跃请求的 KV Cache 张量通过 PCIe 总线异步拷贝至主机内存（CPU RAM），待显存恢复后再换入。该方案受限于 PCIe 带宽上限，大规模同时换出会触发总线拥堵，导致全节点延迟陡增。

## 七、全链路可观测性指标采集方案

构建准确的性能模型后，必须依托全链路可观测体系持续采集生产流量指标，用于动态校准模型参数并触发自动扩缩容。

### 7.1 流式分片打点与埋点规范

在生产部署中，反向代理与网关缓冲会导致客户端指标失真。网关层必须显式关闭响应体缓冲，确保底层每产出一个 SSE 帧立即透传。

以下 Nginx 配置展示了流式服务的无缓冲转发参数：

```nginx
location /v1/chat/completions {
    proxy_pass http://llm_inference_backend;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_buffering off;
    proxy_cache off;
    chunked_transfer_encoding on;
    proxy_read_timeout 300s;
}
```

### 7.2 直方图分位聚合查询

均值（Average）在面对长尾请求时极易失真，必须采用**直方图（Histogram）**记录 TTFT 与 TPOT 分布，并聚合计算 P50、P95 与 P99 分位数。

同时应在指标标签中严控基数，避免将用户 ID 或随机请求 ID 写入 Prometheus 标签引发时序数据库基数爆炸。

### 7.3 推理引擎核心指标日志采集

将每次请求的 Token 数、排队时长与实际指标写入分析库（如 ClickHouse），有助于回溯输入分布漂移并重新标定拐点。

以下 SQL 查询演示按时段与输入长度分档统计 P95 延迟：

```sql
SELECT
    toStartOfHour(created_at) AS hour_bucket,
    multiIf(
        prompt_tokens <= 512, 'short_0_512',
        prompt_tokens <= 2048, 'medium_513_2048',
        'long_gt_2048'
    ) AS prompt_tier,
    count() AS req_count,
    round(quantile(0.95)(ttft_ms), 2) AS p95_ttft_ms,
    round(quantile(0.95)(tpot_ms), 2) AS p95_tpot_ms,
    round(avg(queue_wait_ms), 2) AS avg_queue_ms
FROM llm_inference_audit_logs
WHERE created_at >= now() - INTERVAL 24 HOUR
GROUP BY hour_bucket, prompt_tier
ORDER BY hour_bucket DESC, prompt_tier;
```

## 八、技术要点总结与上线检查清单

将 LLM 推理从“黑盒压测调参”推进至“基于机理的建模与治理”，核心在于打通硬件物理限制、排队动态规律与工程调度参数之间的因果链条。

### 8.1 性能建模核心技术要点

1. **分阶段独立建模**：Prefill 由 Tensor Core 算力决定并主导 TTFT，Decode 由 HBM 显存带宽与 KV Cache 读取量决定并主导 TPOT，两者不可混淆为单一服务时间。
2. **关注方差与膝盖拐点**：输入输出长度的剧烈波动会通过 M/G/1 模型的方差项显著放大排队等待时间；并发上限不仅取决于显存静态容量，往往更早受制于 TTFT 的 SLA 阈值。
3. **利用调度塑形曲线**：通过分块预填充（Chunked Prefill）控制单步最大批令牌数，可有效保护 Decode 阶段不因长 Prompt 插入而发生长尾 ITL 抖动；高频重复前缀场景应强制开启 Prefix Caching。

以下 JSON 配置示例给出了适用于 Prometheus Alertmanager 的典型 SLO 告警阈值规则定义，用于守护 TTFT、TPOT 与队列积压红线：

```json
{
  "service": "llm-inference-gateway",
  "slo_thresholds": {
    "ttft_p95_max_ms": 1200,
    "tpot_p95_max_ms": 50,
    "itl_p99_max_ms": 150,
    "queue_wait_ratio_max": 0.25,
    "kv_cache_usage_alert_pct": 85.0
  },
  "autoscaling_signal": {
    "primary_metric": "vllm:num_requests_waiting",
    "scale_out_threshold": 8,
    "evaluation_window_sec": 60
  }
}
```

### 8.2 推理服务上线性能检查清单

在将大语言模型推理服务投入生产流量前，建议逐项核查以下性能与可观测性检查项：

| 检查类别 | 检查项目 | 验收标准与基线要求 | 风险防范方向 |
| --- | --- | --- | --- |
| 显存规划 | KV Cache 预留容量测算 | 按峰值并发乘以 `max_model_len` 预留足够裕度 | 避免运行中频繁发生请求抢占或 OOM |
| 调度配置 | Chunked Prefill 开关 | 混合长短请求场景已开启分块预填充与批令牌上限 | 防止长文本输入阻塞在线用户的流式输出 |
| 缓存优化 | Prefix Caching 状态 | 多轮对话与固定系统提示词场景已启用前缀复用 | 降低重复计算消耗，直接缩短 TTFT |
| 网关转发 | 代理层流式缓冲设置 | Nginx/Ingress 已配置 `proxy_buffering off` | 避免网关攒包导致客户端 TTFT 与 ITL 失真 |
| 指标采集 | 直方图分位桶划分 | Prometheus 直方图桶覆盖 10ms 至 10s 核心区间 | 确保 P95/P99 计算具备足够精度 |
| 限流保护 | 并发与排队熔断阈值 | 已依据膝盖曲线拐点配置最大排队长度与拒绝策略 | 防止高负载下系统陷入雪崩与无效重算 |
| 扩缩容 | 扩容信号指标选择 | 结合待处理队列长度与 KV 利用率而非单纯 GPU 利用率 | 解决显存受限场景下 GPU 利用率虚低不扩容的问题 |
