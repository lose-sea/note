# LLM 推理 CUDA Graph 捕获原理解析：Decode 阶段内核启动开销消除

> 在大语言模型（LLM）自回归推理的 Decode 阶段，单步仅生成单个 Token，计算强度远低于 Prefill 阶段。当算子执行时间缩短至数微秒级别时，CPU 逐个发射 CUDA Kernel 的调度延迟往往超过 GPU 计算耗时，形成严重空闲气泡。CUDA Graph 通过将多次内核启动录制成静态计算图并整体重放，可将上千次跨总线调度压缩为单次图启动，是消除 Decode 阶段发射瓶颈的核心机制。

## 一、Decode 阶段与内核启动开销根源

在大语言模型服务化部署中，一次完整请求通常划分为两个计算特性截然不同的阶段：Prefill（预填充）与 Decode（自回归解码）。

Prefill 阶段并行处理整段输入提示词，矩阵乘法规模较大，属于计算受限（Compute-Bound）场景，GPU 流式多处理器（SM）负载饱和。

进入 Decode 阶段后，每次前向传播仅处理每个并发序列最新的 1 个 Token，算子退化为矩阵-向量乘（GEMV）或极小批次矩阵乘，任务转变为访存与调度双重受限状态。

### 1.1 自回归生成的低算力密度特征

以主流 Transformer 解码器层为例，单个解码步在每一层都要依次执行 RMSNorm、QKV 线性投影、RoPE 编码、KV Cache 读写与注意力计算、Output 投影、残差连接及 SwiGLU 前馈网络。

包含 32 层至 80 层网络的大模型，单次 Decode 前向传播需顺序触发数百至上千个细粒度 CUDA Kernel；若开启张量并行（TP），每层还需插入两次 AllReduce 通信算子。

### 1.2 CPU 发射延迟与气泡机理

在 Eager（即时执行）模式下，推理框架每执行一个算子，都需要 CPU 主线程解析元数据、计算网格维度，并通过 CUDA Driver API 向命令队列提交启动指令。

单次内核的 CPU 侧发射开销通常在数微秒至十余微秒之间，涵盖 Python 调度、张量形状校验与驱动入队等环节。当 Decode 批次较小时，单个轻量算子在 GPU 上仅需 2 至 5 微秒，GPU 完成后被迫等待下一条指令，时间线上便出现大量空闲气泡（GPU Bubble）。

### 1.3 假设参数下的启动占比推导

为量化发射开销影响，下面构建一组用于推导演示的假设输入，不代表特定硬件实测结果。

假设某 32 层模型在 Decode 单步中顺序发射 640 个 CUDA Kernel，假设平均每个算子的 CPU 发射耗时为 8 微秒，而 GPU 实际计算与访存耗时总计为 3200 微秒。

在 Eager 串行调度下，CPU 发射链路总耗时达到 5120 微秒，完全掩盖了 GPU 计算耗时并使单步总延迟被拉长至 5120 微秒左右，GPU 空闲时间占比接近四成。

以下脚本基于上述假设输入，演示单步启动开销与计算耗时重叠后的理论加速比边界。

```python
def estimate_decode_speedup(
    num_kernels: int,
    launch_us: float,
    gpu_compute_us: float,
    graph_launch_us: float = 25.0,
) -> dict[str, float]:
    # 假设输入推导演示：评估 Eager 与 CUDA Graph 单步耗时差异
    eager_launch_total = num_kernels * launch_us
    eager_step_us = max(eager_launch_total, gpu_compute_us)
    graph_step_us = graph_launch_us + gpu_compute_us
    speedup = eager_step_us / graph_step_us
    return {
        "eager_us": round(eager_step_us, 2),
        "graph_us": round(graph_step_us, 2),
        "speedup": round(speedup, 2),
    }


print(estimate_decode_speedup(640, 8.0, 3200.0))
```

从推导公式可以看出，当内核数量较多且单算子耗时较短时，消除逐个发射延迟带来的理论收益非常可观；而当批次极大、GPU 计算耗时远超 CPU 发射总耗时时，CUDA Graph 带来的端到端加速比例则会相应收敛。

## 二、CUDA 计算图原理与流捕获流程

CUDA Graph 将工作流定义与执行彻底解耦，本质上是一个有向无环图（DAG）：节点代表 GPU 操作（内核启动、内存拷贝、Memset、事件同步或子图），边代表执行先后依赖。

### 2.1 逐算子发射与计算图重放差异

Eager 模式下每个算子都要经历“框架派发—驱动校验—指令入队—硬件执行”完整周期；采用 CUDA Graph 后，拓扑结构与参数指针在初始化阶段编译为紧凑执行对象（`cudaGraphExec_t`）。

后续推理循环中，CPU 仅需调用一次 `cudaGraphLaunch` 即可将整张计算图提交至 CUDA Stream，单步 CPU 调度开销降为数十微秒级别的常数。

```mermaid
flowchart LR
    subgraph Eager["Eager 逐算子模式"]
        E1["CPU 发射 K1"] --> E2["GPU 执行 K1"]
        E1 --> E3["CPU 发射 K2"]
        E2 --> E4["空闲气泡等待"]
        E3 --> E4
        E4 --> E5["GPU 执行 K2"]
    end
    subgraph Graph["CUDA Graph 重放模式"]
        G1["一次性流捕获与实例化"] --> G2["单次 cudaGraphLaunch"]
        G2 --> G3["GPU 连续执行 K1 -> K2 -> Kn"]
    end
```

### 2.2 流捕获状态机与图实例化

构建 CUDA Graph 主要有显式构图与流捕获（Stream Capture）两种方式，工业界推理框架普遍采用无需修改算子代码的流捕获机制。

调用 `cudaStreamBeginCapture` 后，目标流进入捕获状态（`cudaStreamCaptureStatusActive`），后续异步操作将被拦截并记录为图节点，事件同步自动转化为有向边。

调用 `cudaStreamEndCapture` 后得到图模板 `cudaGraph_t`，再通过 `cudaGraphInstantiate` 编译为可执行对象 `cudaGraphExec_t`。

### 2.3 捕获期禁令与同步屏障限制

由于流捕获仅录制指令拓扑而未实际驱动 GPU 执行，任何试图在捕获期读取设备结果或阻塞等待的操作都会破坏状态机一致性。下表对比了不同执行方案的约束边界。

| 维度 | Eager 即时模式 | 算子融合编译 | CUDA Graph 捕获重放 |
| --- | --- | --- | --- |
| CPU 发射开销 | 随算子数量线性增长 | 中等，融合后算子减少 | 极低，单次图启动为常数级 |
| 动态张量形状 | 原生支持任意尺寸 | 需触发重编译或符号推导 | 需静态地址与预先分桶 |
| 控制流分支 | 原生支持 Python 条件分支 | 受限于图追踪可见性 | 禁止依赖设备值的动态分支 |
| 主机设备同步 | 允许任意 `.item()` 同步 | 仅限图外边界 | 捕获期内严禁任何同步调用 |
| Decode 阶段收益 | 无额外优化 | 减少访存与部分调度 | 显著消除小算子间发射气泡 |

具体而言，捕获期间严禁调用 `cudaDeviceSynchronize`、`cudaStreamSynchronize`、张量的 `.cpu()` 或 `.item()` 取值操作，因为这些操作要求 CPU 等待 GPU 算出结果，而在捕获期 GPU 并未实际执行指令，强行同步会直接导致状态机报错。

此外，在捕获期间也不允许使用默认同步流（Legacy Default Stream）发起跨流隐式同步，通常需要将推理引擎的所有捕获逻辑隔离在新建的非阻塞专用流中完成。

## 三、静态地址约束与图形内存池管理

CUDA Graph 能够实现极低开销重放的关键前提，在于图中所有内核节点读取和写入的显存虚拟地址在实例化时就已经完全固化。

每次调用 `replay()` 时，GPU 会直接按照录制时锁定的指针地址访问显存，既不会重新执行 `cudaMalloc`，也不会动态解析新的张量偏移量。

### 3.1 固定指针读写与输入拷贝约定

静态地址约束要求推理引擎遵循“预分配静态缓冲区 + 异步拷入 + 重放 + 拷出”的固定范式。捕获启动前需为 `input_ids`、`positions` 等张量申请固定显存空间。

收到新批次时，CPU 在图外通过 `static_input.copy_(real_input)` 原位覆写数据并触发 `graph.replay()`，计算结果固定写入 `static_output` 供后续采样读取。

```python
import torch

static_x = torch.zeros((4, 1024), device="cuda", dtype=torch.float16)
static_w = torch.randn((1024, 1024), device="cuda", dtype=torch.float16)
static_y = torch.empty((4, 1024), device="cuda", dtype=torch.float16)

# 预热一次以完成 cuBLAS 工作区与 CUDA 上下文初始化
for _ in range(3):
    torch.matmul(static_x, static_w, out=static_y)
torch.cuda.synchronize()

g = torch.cuda.CUDAGraph()
with torch.cuda.graph(g):
    torch.matmul(static_x, static_w, out=static_y)

# 重放阶段：仅原位刷新静态缓冲区内容，指针地址保持不变
new_input = torch.ones((4, 1024), device="cuda", dtype=torch.float16)
static_x.copy_(new_input)
g.replay()
```

需要特别注意的是，在进入 `with torch.cuda.graph(g):` 上下文之前，必须先执行若干轮预热（Warmup），以触发 cuBLAS、cuDNN 或自定义算子库的懒加载句柄初始化与临时工作区（Workspace）分配，避免初始化动作被误捕获进图节点中。

### 3.2 图专用内存池生命周期管理

除输入输出张量外，模型前向传播还会产生大量中间激活值。若依赖常规分配器临时申请空间，指针变动将导致重放读写错乱甚至非法访存。

PyTorch 与 CUDA 为此提供图专用内存池（Graph Memory Pool）：捕获期开启独立内存区块记录中间地址；只要 `CUDAGraph` 对象未销毁，底层便锁定这些地址不被常规流抢占，同时允许图内生命周期不重叠的算子安全复用虚拟地址。

### 3.3 多图共享内存池配置方法

为适配不同批次大小，引擎通常需要提前捕获十余张至数十张图。由于同一时刻 GPU 仅重放其中一张图，其余图处于静默状态，因此可通过 `pool = torch.cuda.graph_pool_handle()` 让多张图共享同一内存池句柄，使多图切换的额外中间显存开销收敛至单一图的峰值占用。

## 四、动态形状适配与批次分桶机制

在连续批处理（Continuous Batching）调度下，相邻 Decode 步的活跃批次大小实时波动，而 CUDA Graph 在捕获时已锁定张量维度与网格参数，无法在单张静态图中直接适配任意 `batch_size`。

### 4.1 离散批次档位与序列填充设计

推理框架普遍采用“离散批次分桶 + 右侧空槽填充（Padding）”机制：启动阶段预设一组离散捕获档位，运行时向上匹配大于等于实际批大小 `B` 的最小档位 `B_cap`。

多出的 `B_cap - B` 个空槽填入无效占位符（如 `token_id = 0` 且 KV Cache 写入槽位指向哑元块），重放结束后仅截取前 `B` 行有效结果返回采样器。以下为典型 YAML 配置示例。

```yaml
cuda_graph_config:
  enabled: true
  enforce_eager: false
  max_capture_batch: 64
  capture_sizes:
    - 1
    - 2
    - 4
    - 8
    - 12
    - 16
    - 24
    - 32
    - 48
    - 64
  share_memory_pool: true
  pad_dummy_slot: -1
  warmup_iters: 2
```

### 4.2 多图缓存查找与路由调度逻辑

档位设计需要在“图捕获数量”与“填充计算浪费”之间寻找平衡点，不同分桶策略在工程实践中呈现出明显的权衡特征。

| 分桶策略类型 | 批次档位分布 | 需捕获图数量 | 填充冗余率 | 适用业务场景 |
| --- | --- | --- | --- | --- |
| 密集小步长分桶 | 小批次步长 1 至 4 | 较多（30 至 50 张） | 极低（通常低于 10%） | 低延迟敏感型在线对话服务 |
| 指数倍增分桶 | 按 2 的幂次递增 | 极少（6 至 10 张） | 最高可达接近 50% | 显存极度紧张或冷启动受限场景 |
| 混合分段分桶 | 小批次密、大批次疏 | 适中（15 至 25 张） | 中等可控（约 10% 至 20%） | 通用高吞吐连续批处理服务 |
| 纯 Eager 退避 | 无捕获档位 | 0 张 | 0% | 调试校验或超大 Batch 计算受限场景 |

在混合分段分桶策略下，1 到 8 之间通常按步长 1 或 2 细粒度捕获，因为小批次时多算几个空槽对算力影响极小但对单用户延迟敏感；32 以上则按步长 8 或 16 放宽间隔，因为此时算子本身已趋向计算密集，少量填充或直接回退至 Eager 模式对总延迟影响微乎其微。

以下 Python 逻辑演示了基于 `bisect_left` 的捕获档位匹配与回退判断过程。

```python
from bisect import bisect_left


class GraphBucketRouter:
    def __init__(self, capture_sizes: list[int]) -> None:
        self.sizes = sorted(capture_sizes)

    def select_bucket(self, actual_batch: int) -> int | None:
        if actual_batch <= 0 or not self.sizes:
            return None
        idx = bisect_left(self.sizes, actual_batch)
        if idx >= len(self.sizes):
            # 超出最大捕获批次时直接回退至 Eager 模式
            return None
        return self.sizes[idx]


router = GraphBucketRouter([1, 2, 4, 8, 16, 32, 64])
print(router.select_bucket(5), router.select_bucket(80))
```

### 4.3 图显存开销的量化估算模型

尽管多个档位可以共享同一套中间激活内存池，但每一张已实例化的 `cudaGraphExec_t` 自身仍会在驱动层与设备端占用一定的结构开销，主要包括内核节点描述符、持久化常量参数缓冲区以及未对齐的静态 IO 张量副本。

假设某场景下共享中间激活池的峰值显存为 420MB，每张实例化图对象额外占用约 18MB 驱动元数据与独立参数缓冲（假设估算值，随模型层数线性上升），当捕获 24 个档位时，总静态显存成本约为 420 + 24 * 18 = 852MB。

因此，现代推理引擎在启动阶段通常会在 KV Cache 显存探测（Profile Run）之后或预留明确预算后再执行图捕获，并在触发最大 `max_capture_batch` 限制时自动停止向上扩展档位，以防挤占过多的 KV Cache 块数导致并发容量下滑。

## 五、注意力后端与分段图捕获工程实践

Decode 阶段除线性层外，最复杂的算子是结合了 PagedAttention 的增量注意力计算。由于请求历史长度与物理块表在每步均发生变化，直接全图捕获常面临元数据维度不匹配障碍。

### 5.1 变长元数据与元信息张量更新

要让注意力内核进入捕获区间，需将序列状态元数据全部转化为“最大容量预分配张量”上的原位读写，主要包括以下三类静态张量：

1. `seq_lens` 张量：记录每个槽位累计序列长度，填充槽设为 0 或 1；
2. `block_tables` 张量：存储逻辑块到 KV Cache 物理块 ID 的二维映射表；
3. `slot_mapping` 张量：指示新生成的 Key/Value 向量写入 KV Cache 的一维物理偏移。

只要算子内部能安全跳过哑元槽位，并在重放前通过 `.copy_()` 覆写本步元数据，注意力模块即可纳入 CUDA Graph 体系。

### 5.2 分段图捕获与非图算子隔离

随着 FlashAttention、FlashInfer、MLA（Multi-Head Latent Attention）以及混合精度量化算子等新型注意力后端的普及，部分算子在执行前可能需要依赖 CPU 根据序列长度列表动态计算分段归约规划（如 Split-K 切分计划或归约缓冲区索引）。

此类包含主机端动态分支或需要临时内存重排的规划步骤无法直接被流捕获拦截。针对这类场景，主流引擎演化出了分段图捕获（Piecewise CUDA Graph）架构。

分段图捕获将完整模型前向计算按注意力层界限拆分为若干个“图段”与“非图算子段”：

- 所有计算形态规则的线性层、Norm、激活函数与量化投影被切分成独立子图进行捕获与重放；
- 注意力算子本身及其动态元信息规划则留在图外以常规方式流式发射；
- 在运行 Mixed Batch（同时包含 Prefill 与 Decode 切片）或 Speculative Decoding（投机采样验证）时，分段图甚至能够保证公共的投影网络依然享受图重放加速，仅对变长部分保留动态调度能力。

以下 Python 伪代码结构演示了分段图模式下线性投影子图与图外注意力算子的交替调度方式。

```python
def run_piecewise_layer(
    hidden_states,
    attn_metadata,
    pre_attn_graph,
    post_attn_graph,
    attn_backend,
):
    # 1. 重放 QKV 投影与 RoPE 子图（静态输入输出缓冲）
    pre_attn_graph.replay()
    # 2. 图外执行支持变长 Split-K 规划的注意力算子
    attn_out = attn_backend.forward(
        hidden_states, attn_metadata
    )
    # 3. 写入静态输入缓冲并重放 Output 投影与 MLP 子图
    post_attn_graph.static_in.copy_(attn_out)
    post_attn_graph.replay()
    return post_attn_graph.static_out
```

### 5.3 张量并行通信与图捕获适配

在多 GPU 张量并行部署中，每一层 Transformer Block 都包含跨卡的 `AllReduce` 或 `ReduceScatter` 通信调用，使得通信算子与 CUDA Graph 的兼容性成为多卡加速的关键环节。

自 NCCL 2.9 及以上版本起，NCCL 通信库正式支持在流捕获窗口内录制通信操作节点，前提是参与通信的所有 Rank 必须以完全一致的通信顺序进入和退出流捕获，且所使用的 NCCL Communicator 必须在捕获前完成初始化。

在工程配置上，还需特别注意部分集合通信后端或自定义 P2P 内核（如 Custom AllReduce）依赖基于共享信号量标志位的自旋等待机制。

若自定义的跨卡通信内核在首次运行和后续重放之间使用了基于动态递增计数器（Step Counter）的主机侧校验，直接捕获会导致信号量状态错位；因此只有采用设备侧自增原子计数器或纯静态环形通信缓冲区的实现，才能安全进入 CUDA Graph 捕获区间。

## 六、推理引擎图捕获与重放实现

将 CUDA Graph 集成到生产级 LLM 推理框架中，需要把生命周期状态机、多批次图字典、显存池复用以及动态回退逻辑严密封装，避免与调度器或 KV Cache 管理器产生耦合漏洞。

### 6.1 捕获上下文与预热执行流程

引擎在权重加载与 KV Cache 划分完成后，通常按从大到小逆序遍历 `capture_sizes`。最大批次所需中间激活峰值最高，最先捕获可使共享内存池一次性扩张至全局峰值水位，后续小档位直接复用，避免碎片化。

每轮捕获前需填充含哑元槽位的静态输入并执行预热，确保算子库句柄与工作区初始化完成。

### 6.2 图重放封装与并发流隔离

并发推理环境下若图流与其他流隐式共享全局同步，极易引发竞争或报错。规范的 `CUDAGraphRunner` 会绑定专属非阻塞流，重放前先完成静态缓冲区原位更新，再执行 `graph.replay()`。以下 JSON 展示图注册表结构示例。

```json
{
  "model_id": "llama-3-8b-instruct",
  "graph_pool_id": "pool_0x7f4a20",
  "capture_mode": "full_decode_graph",
  "registered_buckets": [
    {"batch_size": 1, "nodes": 642, "status": "ready"},
    {"batch_size": 2, "nodes": 642, "status": "ready"},
    {"batch_size": 4, "nodes": 642, "status": "ready"},
    {"batch_size": 8, "nodes": 642, "status": "ready"}
  ],
  "fallback_policy": "eager_on_overflow_or_prefill"
}
```

### 6.3 混合模式调度器与回退开关

在启用 Chunked Prefill（分块预填充）或并发混部场景下，同一个推理步的批处理队列里往往既包含新到达的 Prefill 长序列，也包含正在生成的 Decode 短序列。

由于 Prefill 序列涉及数百至数千个 Token 的变长输入，且其自身计算密度极高、不依赖图重放消除发射延迟，混合调度器通常将 CUDA Graph 严格限定在“纯 Decode 批次”或“特定小 Token 预算内”。

一旦调度器检测到当前批次中包含 Prefill 请求、总 Token 数超出 `max_capture_batch`，或配置中显式启用了 `enforce_eager=true`，执行路径便会无缝切换回 Eager 模式直接计算，不占用静态填充开销。

## 七、性能剖析验证与异常故障排查方法

引入 CUDA Graph 后，不能仅凭配置开关已开启就默认性能达标，必须借助专业性能剖析工具验证时间线上的发射气泡是否真实消失，并对各类捕获失败问题建立精准的排查路径。

### 7.1 Nsight 系统时间线分析

NVIDIA Nsight Systems（`nsys`）是验证 CUDA Graph 是否生效的直接工具。Eager 模式下 CUDA API 轨道呈现密集的 `cudaLaunchKernel` 短脉冲，GPU 硬件执行轨道存在大量空白间隙。

开启重放后，零碎的 `cudaLaunchKernel` 消失并替换为每隔数毫秒一次的 `cudaGraphLaunch`，GPU 硬件轨道内各算子紧密首尾相接执行。以下指令用于采集图节点级时间线。

```bash
nsys profile \
  --trace=cuda,nvtx,osrt \
  --cuda-graph-trace=node \
  --capture-range=cudaProfilerApi \
  --output=decode_graph_trace \
  python -m engine.benchmark_decode --enable-graph
```

在命令行参数中，`--cuda-graph-trace=node` 能够让 Nsight Systems 展开计算图内部的各个独立节点耗时，便于定位图内部具体哪一层或哪一个注意力内核成为新的瓶颈；若仅关注整体图启动开销，则可保持默认的 `graph` 粒度以降低 trace 文件体积。

### 7.2 捕获失败常见报错定位路径

在自定义算子接入或升级底层驱动、推理框架版本时，流捕获阶段常会抛出捕获中止异常，下表汇总了工程实践中最常见的几类异常及其定位与修复方式。

| 报错特征与错误码 | 触发环节 | 核心根因分析 | 工程修复路径 |
| --- | --- | --- | --- |
| `cudaErrorStreamCaptureUnsupported` | 算子内部执行期间 | 捕获窗口内调用了同步 API 或 `.item()` | 将同步取值移出图外或改用设备侧条件逻辑 |
| `cudaErrorStreamCaptureInvalidated` | 跨流交互或异常中断 | 非捕获流隐式依赖了正在捕获的流 | 统一所有子模块在同一个专用流上执行操作 |
| `Illegal Memory Access` | 图重放执行阶段 | 捕获期引用的临时张量在图外被垃圾回收 | 持久化保存所有静态输入输出与权重引用 |
| NCCL 捕获挂起或超时 | 多卡集合通信算子 | 各 Rank 进入捕获的算子顺序不一致 | 对齐多卡张量并行同步逻辑并升级 NCCL 版本 |
| 重放结果全零或精度异常 | 多批次复用输入时 | 未使用 `.copy_()` 原位刷新而直接更换引用 | 严格校验重放前仅覆写静态缓冲内容不换指针 |

当遇到较为隐蔽的非法访存或指针失效问题时，可借助环境变量开启同步调试模式或 PyTorch 调度日志，先在非图模式下确认算子本身行为正确，再逐步缩小流捕获的包裹范围进行二分定位。

```text
[Diagnostic Checklist]
1. Verify eager execution correctness with TORCH_LAUNCH_BLOCKING=1
2. Isolate custom kernel out of capture window using piecewise mode
3. Inspect tensor.data_ptr() before capture and before graph.replay()
4. Confirm all ranks share identical bucket size during TP capture
```

### 7.3 图更新与节点参数修改边界

在某些高级推理场景（如 LoRA 多适配器动态路由或投机采样草稿树掩码微调）中，仅靠静态缓冲区内容拷贝可能不足以覆盖部分内核标量参数的变化。

CUDA 提供了 `cudaGraphExecUpdate` 与 `cudaGraphExecKernelNodeSetParams` 接口，允许在不销毁整张计算图、不重新经历完整流捕获的前提下，原地更新特定内核节点的传入参数或局部拓扑。

然而，只要图拓扑结构发生了节点增删（例如条件控制流跳过了整层网络），`cudaGraphExecUpdate` 便会返回拓扑不兼容状态（`cudaGraphExecUpdateErrorTopologyChanged`），此时必须重新实例化新图。

因此，在工程架构设计上，应优先通过固定图拓扑加静态缓冲区数据更新（如传入动态掩码数组或适配器权重偏移索引表）来消化业务变化，尽量避免在请求处理热路径上频繁触发图重建。

## 八、核心技术要点与上线检查清单

在将基于 CUDA Graph 的 Decode 加速方案正式推向生产环境前，架构设计与运维部署人员需系统梳理核心原理边界并逐项完成上线前验证。

### 8.1 关键设计权衡要点汇总

第一，CUDA Graph 解决的核心矛盾是 CPU 发射延迟与 GPU 小算子耗时不匹配的问题，在中小批次 Decode 阶段收益最为显著；算力饱和的 Prefill 或超大批次应通过混合调度回退至 Eager 模式。

第二，静态地址约束要求输入、输出及 KV Cache 元信息张量拥有全生命周期固定的设备指针，并通过共享内存池句柄消除多档位带来的激活显存倍增。

第三，针对变长注意力与动态调度元信息，应结合填充对齐与分段图捕获方案，在保持线性层与 MLP 高密度图重放的同时保留注意力后端动态规划能力。

### 8.2 生产部署前上线检查清单

- **基线对比验证**：使用 Nsight Systems 在开启 `cuda-graph-trace=node` 条件下对比 Eager 与 Graph 模式的时间线，确认 `cudaLaunchKernel` 密集碎片已替换为单次 `cudaGraphLaunch` 且算子间无明显发射气泡。
- **内存池共享核查**：确认不同批次档位初始化时传入了同一个 `graph_pool_handle`，并检查从大到小逆序捕获后 KV Cache 剩余可用块数仍在服务并发容量安全线以上。
- **多卡通信对齐**：在张量并行部署环境下，确认所有 GPU 进程使用的 `capture_sizes` 完全一致、NCCL 版本支持流捕获，且自定义集合通信内核无基于主机侧动态状态机的校验逻辑。
- **边界填充安全**：验证当请求批次包含未填满的哑元槽位时，注意力内核与采样器对无效槽位的屏蔽逻辑准确无误，不会污染 KV Cache 物理块或引发越界写。
- **异常回退机制**：在服务启动脚本与运行配置中保留 `enforce_eager` 一键回退开关，确保在面对超长上下文突发或算子库热更新异常时能够快速降级恢复服务可用性。
