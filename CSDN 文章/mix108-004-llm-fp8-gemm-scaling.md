# LLM 推理 FP8 矩阵乘缩放机制解析：动态逐张量与逐块量化对比

> 大语言模型推理对显存带宽与计算吞吐存在严苛要求，FP8 低精度矩阵乘（GEMM）已成为主流加速路径。面对激活值离群特征引发的数值截断问题，动态逐张量缩放与细粒度逐块缩放呈现出截然不同的精度保留能力与硬件执行代价。

## 一、FP8 表示范围与矩阵乘缩放需求

低比特量化通过压缩权重与激活值位宽来成倍降低显存占用并提升张量核心算力利用率。然而 FP8 仅有 8 个比特，动态范围远窄于 FP16 或 BF16，直接截断映射极易导致梯度消失或激活值饱和。

### 1.1 E4M3与E5M2特性对比

IEEE 与主流 GPU 硬件定义了两种互补的 FP8 编码规范，分别以牺牲尾数精度或指数范围为代价适配不同张量分布。

E4M3 格式包含 1 位符号位、4 位指数位与 3 位尾数位，最大可表示正数为 448，在有限动态范围内保留更高的有效精度，通常用于前向推理中的权重与激活值存储。

为在 4 位指数下尽可能拓宽可用尾数，标准推理常用 `E4M3FN` 变体，取消无穷大编码并将全 1 指数与全 1 尾数保留给 `NaN`，使 448 成为合法上限。

E5M2 格式包含 1 位符号位、5 位指数位与 2 位尾数位，动态范围对齐 IEEE FP16（最大约 57344），但尾数分辨率较低，多用于对数值跨度敏感的反向传播梯度张量。

### 1.2 离群值导致的精度截断

Transformer 架构的线性层输出常在特定通道出现极端离群值，其绝对值可达常规分布中位数的数十倍甚至上百倍。

当整个张量共享单一全局缩放因子时，最大绝对值决定了缩放松弛度，迫使大量处于零点附近的常规元素落入最小次正规数区间。

这种动态范围被少数极值撑大的现象会导致严重的下溢归零与舍入失真，最终体现为模型困惑度（PPL）上升及长上下文生成逻辑退化。

### 1.3 缩放因子数学定义与推导

FP8 仿射对称量化通常采用纯乘法缩放模式，省去非对称零点偏移以简化矩阵乘累加电路设计。

设原始高精度张量为 $X$，目标格式最大正值为 $Q_{\max}$（E4M3 取 448），则正向缩放因子定义为 $S = \max(|X|) / Q_{\max}$。

量化过程将输入除以 $S$ 并四舍五入至最近可表示 FP8 浮点数；反量化阶段则在矩阵乘累加完成后，将输出乘回激活与权重的缩放因子乘积 $S_x \cdot S_w$。

省去非对称量化中的零点偏移项 $Z$ 后，点积计算无需额外展开交叉补偿项，从而使底层硬件能够直接利用纯乘法累加指令维持满吞吐流水线。

## 二、动态逐张量缩放机制与硬件执行流程

动态逐张量（Dynamic Per-Tensor）缩放是目前早期 FP8 推理框架普遍采用的基线方案，它在算子执行前实时统计张量极值并完成在线量化。

### 2.1 实时绝对最大值归约

在进入 GEMM 核心计算前，GPU 需要启动一个独立的归约核函数（Reduction Kernel），扫描当前激活张量的全部元素以提取全局最大绝对值 `amax`。

计算得到的 `amax` 经由 $S = \text{amax} / 448.0$ 转换为标量缩放因子，随后通过逐元素乘法将 BF16 激活张量就地转换为 FP8 E4M3 格式写入全局显存或共享内存。

在 CUDA 实现层面，全局极值归约通常先在线程束内通过洗牌指令归并局部最大值，再借助共享内存与原子极值操作汇总得到最终标量，从而控制内核启动次数。

以下流程图通过对比两个并行分支，清晰展示了动态逐张量缩放与细粒度逐块缩放在执行链路上的关键分叉：

```mermaid
flowchart TD
    A["输入 BF16 激活张量 X"] --> B{"选择 FP8 缩放策略"}
    B -->|"动态逐张量"| C["全局归约计算标量 amax"]
    C --> D["按单因子缩放为 FP8 激活"]
    D --> E["执行 Tensor Core GEMM"]
    E --> F["核外统一乘以 Sx * Sw"]
    B -->|"细粒度逐块量化"| G["按 1x128 切分激活向量"]
    G --> H["同步提取每块局部 amax"]
    H --> I["片内执行 MMA 累加器"]
    I --> J["CUDA Core 高频树状反缩放"]
```

### 2.2 延迟缩放与动态缩放区别

延迟缩放（Delayed Scaling）依赖历史迭代窗口记录的 `amax` 队列预测当前步缩放因子，从而免去当前步的实时归约扫描开销。

然而在自回归生成阶段，变长序列、不同请求提示词及多模态输入会导致激活分布剧烈跳变，历史统计窗口极易失效并引发瞬时上溢。

动态逐张量缩放牺牲少量归约带宽以换取每一步精确的边界对齐，无需校准数据集即可直接部署，显著降低了离线量化校验门槛。

### 2.3 张量核心累加器精度保持

尽管输入矩阵采用 8 位浮点格式，GPU 张量核心（Tensor Core）内部的乘加指令（MMA）依然采用 FP32 累加器接收点积中间结果。

在动态逐张量模式下，由于行与列维度上所有元素的缩放比例完全一致，缩放因子 $S_x$ 与 $S_w$ 可以从内积求和中完全提取至外部。

硬件只需在整条 $K$ 维度规约结束并将结果写回显存时，执行一次标量反缩放乘法即可恢复正确量级，最大限度维持了 Tensor Core 的流水线吞吐。

## 三、逐块量化缩放机制与细粒度表示设计

为根除全局单缩放因子对常规数值的精度挤压，新一代开源大模型与高性能算子库引入了细粒度逐块（Fine-Grained Block-wise）缩放机制。

### 3.1 激活按行与权重分块划分

逐块量化不再将整张矩阵视为统一整体，而是沿着矩阵乘的内积归约维度 $K$ 实施精细切分，常见配置为激活 `1x128` 与权重 `128x128`。

激活矩阵中每一行内的连续 128 个通道独立维护一个 FP32 缩放因子，这相当于在 Token 维度保持独立的同时于通道维度分块。

权重矩阵则在输出维度 $N$ 与输入维度 $K$ 上同步划分为 $128 \times 128$ 的二维子块，每个子块绑定专属缩放因子并在加载模型权重时预先离线算好。

为配合底层张量核心的连续访存规则，离线导出阶段通常会将二维缩放因子张量按列主序或内积块顺序重新排列，确保推理核函数能够单次合并读取所需元数据。

### 3.2 局部极值对动态范围的隔离

将缩放粒度从数百万元素缩小至 128 或 16384 个元素后，某几个通道内的极端离群值被严格限制在所属数据块内部。

相邻数据块由于不包含该极端峰值，其局部 `amax` 大幅下降，从而获得了更紧凑的缩放因子与更高的尾数有效位数利用率。

这种局部极值隔离效应使 FP8 推理在无需混合精度回退（如将敏感通道保留在 FP16）的前提下，即可逼近原始 BF16 权重推理的语义精度。

### 3.3 高频反缩放的累加树结构

逐块量化改变了内积公式的代数结构：由于每个长度为 128 的子段拥有独立缩放因子，因子无法再被提取至整条 $K$ 维度外部。

Tensor Core 每完成一段长度为 128 的子块乘加计算，就必须将 FP32 局部累加器移交至 CUDA Core（通用浮点单元）执行乘以 $S_{x,i} \cdot S_{w,j}$ 的反缩放修正。

为避免频繁停顿破坏硬件流水线，现代内核设计采用两级累加树结构：Tensor Core 内部累加局部子块，寄存器层面按块周期性缩放后汇入全局 FP32 累加器。

借助 Hopper 架构的异步矩阵指令与双缓冲寄存器分配，核函数可在执行当前块反缩放的同时预取下一块权重与激活切片，有效掩盖跨单元数据搬运延迟。

## 四、两种缩放策略的精度与开销对比分析

选择逐张量还是逐块缩放本质上是数值保真度、元数据显存占用以及硬件计算单元负载均衡三者之间的工程权衡。

### 4.1 数值误差与信噪比推导演示

假设一组用于推导演示的输入场景：某长度为 256 的隐藏层向量中，前 255 个元素服从标准正态分布且绝对值不超过 2.0，第 256 个元素为离群值 400.0。

在动态逐张量模式下，全局缩放因子 $S = 400.0 / 448.0 \approx 0.8929$。此时普通元素 0.05 缩放后为 $0.056$，在 3 位尾数的 E4M3 中量化步长约为 $0.0156$，相对误差高达 15% 以上。

若切换为 `1x128` 逐块量化，前 128 个元素构成的独立块内极值为 2.0，局部缩放因子降至 $S_1 = 2.0 / 448.0 \approx 0.00446$，有效分辨率提升约 200 倍，信噪比（SQNR）获得显著改善。

### 4.2 缩放元数据显存占用核算

细粒度分块要求存储大量额外缩放因子，工程实现中需精确核算其引入的元数据存储与访存带宽膨胀。

以一个形状为 $(4096, 4096)$ 的权重矩阵为例，在 `128x128` 分块下共有 $32 \times 32 = 1024$ 个缩放因子；若采用 FP32 存储，元数据仅占 4 KB，相对 16 MB 权重本体增加约 0.024%。

对于动态生成的激活张量 $(M, 4096)$，`1x128` 分块会使每个 Token 多出 32 个 FP32 缩放值，即每行额外占用 128 字节；当批量较大时，读写该元数据需通过高带宽共享内存优化合并。

以下对比表从量化粒度、元数据体积及硬件指令协同特征等维度，汇总了主流 FP8 缩放粒度的核心约束：

| 缩放策略 | 激活量化粒度 | 权重量化粒度 | 元数据开销 | 典型硬件执行特征 |
| :--- | :--- | :--- | :--- | :--- |
| 静态/延迟逐张量 | 全局单标量 | 全局或按通道 | 极低（字节级） | 纯 Tensor Core 连续累加，无反缩放停顿 |
| 动态逐张量 | 实时全局标量 | 按通道或逐张量 | 极低 | 需前置归约 Kernel，计算阶段流水线饱满 |
| 逐 Token/逐通道 | 按行向量 | 按输出列向量 | 低（线性于 M+N） | 仅在 K 维度结束时执行一次向量外积反缩放 |
| 细粒度逐块量化 | 按 1x128 分块 | 按 128x128 分块 | 中等（随 K/128 增长） | 需 Tensor Core 与 CUDA Core 交替流水协同 |

### 4.3 算力密度与带宽瓶颈权衡

当推理处于解码（Decode）阶段且批量较小时，算子受限于 HBM 显存带宽，动态逐张量的前置归约核函数会引入不可忽视的内核启动延迟与额外读盘操作。

通过将激活量化与前置层归一化（RMSNorm）算子融合，可以在写入显存前直接完成局部极值计算，从而消除单独归约的访存往返。

相反，在预填充（Prefill）等算力受限阶段，逐块量化带来的高频 CUDA Core 乘加操作若未经过指令交叠隐藏，可能占用高比例的流处理器周期，使峰值利用率低于逐张量模式。

因此，当算术强度高于芯片计算访存比拐点时，算子设计的核心矛盾由 HBM 带宽转移为寄存器压力与指令发射调度平衡，需要针对特定矩阵形状自动调优分块流水深度。

## 五、PyTorch 缩放原型代码实现

在编写底层定制 CUDA 算子之前，通过 PyTorch 构建高保真数值模拟原型有助于快速验证缩放逻辑与误差边界。

### 5.1 动态逐张量量化函数设计

以下代码展示了动态逐张量 E4M3 量化逻辑。函数通过全局极值计算标量缩放因子，并在反量化后还原原始量纲以便与高精度基线比对：

```python
import torch

FP8_MAX = 448.0

def quantize_dynamic_per_tensor(x: torch.Tensor):
    """动态逐张量对称量化至 FP8 E4M3 格式"""
    amax = x.abs().max().clamp(min=1e-12)
    scale = amax / FP8_MAX
    x_scaled = (x / scale).clamp(-FP8_MAX, FP8_MAX)
    x_fp8 = x_scaled.to(torch.float8_e4m3fn)
    return x_fp8, scale.to(torch.float32)

def dequantize_per_tensor(x_fp8: torch.Tensor, scale: torch.Tensor):
    """标量反量化回 FP32 空间"""
    return x_fp8.to(torch.float32) * scale
```

该实现清晰体现了逐张量方案的核心特征：仅需返回单个零维缩放标量 `scale`，且可通过 `clamp(min=1e-12)` 避免全零输入引起的除零异常。

### 5.2 逐块二维缩放算子实现

逐块量化需对输入矩阵进行维度重塑（Reshape），将待分块的通道轴拆分为块数与块长两个子维度后再求局部极值：

```python
def quantize_block_1d(x: torch.Tensor, blk: int = 128):
    """按 1x128 对激活张量执行逐块量化"""
    m, k = x.shape
    xv = x.view(m, k // blk, blk)
    amax = xv.abs().amax(dim=-1, keepdim=True).clamp(min=1e-12)
    scales = amax / FP8_MAX
    q = (xv / scales).clamp(-FP8_MAX, FP8_MAX)
    return q.to(torch.float8_e4m3fn).view(m, k), scales.squeeze(-1)

def quantize_block_2d(w: torch.Tensor, blk: int = 128):
    """按 128x128 对权重执行逐块量化"""
    n, k = w.shape
    wv = w.view(n // blk, blk, k // blk, blk)
    amax = wv.abs().amax(dim=(1, 3), keepdim=True).clamp(min=1e-12)
    scales = amax / FP8_MAX
    q = (wv / scales).clamp(-FP8_MAX, FP8_MAX)
    return q.to(torch.float8_e4m3fn).view(n, k), scales.squeeze((1, 3))
```

若矩阵维度未能整除 128，工程代码中应在进入 `view` 操作前对其尾部执行零填充（Zero Padding），并在累加完成后裁剪回原始有效输出列数。

### 5.3 假设输入下的误差对比脚本

下面通过构造带有强离群值的假设输入张量，演示两种缩放机制在矩阵乘重构任务中的均方误差（MSE）与信噪比差异：

```python
def demo_scaling_error():
    """假设输入下的逐张量与逐块 GEMM 误差演示"""
    torch.manual_seed(42)
    x = torch.randn(16, 512) * 0.5
    x[:, 0] = 350.0
    w = torch.randn(256, 512) * 0.1
    ref = x @ w.t()

    xt, sxt = quantize_dynamic_per_tensor(x)
    wt, swt = quantize_dynamic_per_tensor(w)
    out_t = (xt.float() @ wt.float().t()) * (sxt * swt)

    xb, sxb = quantize_block_1d(x, 128)
    wb, swb = quantize_block_2d(w, 128)
    xd = xb.float().view(16, 4, 128) * sxb.unsqueeze(-1)
    wd = wb.float().view(2, 128, 4, 128) * swb[:, None, :, None]
    out_b = xd.view(16, 512) @ wd.view(256, 512).t()
    return (ref - out_t).pow(2).mean().item(), (ref - out_b).pow(2).mean().item()
```

在该推导演示中，逐块方案通过将离群值 350.0 隔离在首个 `1x128` 区块内，使剩余 384 个通道得以保留更高分辨率，从而大幅压低整体乘积误差。

## 六、推理引擎配置与服务编排规范

现代 LLM 推理引擎针对不同 GPU 架构封装了底层 FP8 内核调度逻辑，部署阶段需确保服务配置、镜像基础库与权重元数据三者严格匹配。

### 6.1 推理服务量化参数定义

在容器编排或推理引擎启动配置中，必须显式声明量化后端类型及内存分配参数。以下 YAML 片段展示了典型推理服务的关键量化字段：

```yaml
model_deployment:
  model_name: "llm-fp8-blockwise-serving"
  tensor_parallel_size: 4
  dtype: "bfloat16"
  quantization: "fp8"
  kv_cache_dtype: "fp8_e4m3"
  max_model_len: 32768
  gpu_memory_utilization: 0.90
  compilation_config:
    use_inductor: true
    enable_fp8_block_gemm: true
```

当模型权重自身未携带逐块缩放元数据而强行开启逐块算子时，引擎会在初始化阶段触发格式校验失败并拒绝拉起进程；反之若权重为逐块格式却配置为逐张量后端，则会回退至低效反量化路径。

### 6.2 容器镜像与内核环境构建

高效执行 FP8 矩阵乘依赖特定版本的 CUDA 工具链与架构算力指令集（如 Hopper 的 `wgmma` 或 Ada 的 `mma.sync`）。以下 Dockerfile 固化了所需的运行环境基线：

```dockerfile
FROM nvidia/cuda:12.4.1-devel-ubuntu22.04

ENV DEBIAN_FRONTEND=noninteractive \
    CUDA_ARCH_LIST="8.9;9.0" \
    TORCH_CUDA_ARCH_LIST="8.9;9.0"

RUN apt-get update && apt-get install -y --no-install-recommends \
    python3.11 python3-pip git ninja-build \
    && rm -rf /var/lib/apt/lists/*

RUN pip3 install --no-cache-dir \
    torch==2.5.1 vllm==0.6.4 triton==3.1.0

WORKDIR /workspace
ENTRYPOINT ["python3", "-m", "vllm.entrypoints.openai.api_server"]
```

明确指定 `CUDA_ARCH_LIST` 为 `8.9` 与 `9.0` 可在编译扩展算子时确保生成对应的 FP8 硬件指令，避免运行期出现不支持指令集的非法操作异常。

### 6.3 模型权重元数据描述规范

离线导出的量化权重检查点通常在 `config.json` 中内嵌 `quantization_config` 节点，用于指导推理引擎自动路由至对应的 GEMM 内核：

```json
{
  "quantization_config": {
    "quant_method": "fp8",
    "activation_scheme": "dynamic",
    "fmt": "e4m3",
    "weight_block_size": [128, 128],
    "modules_to_not_convert": [
      "lm_head",
      "model.embed_tokens",
      "model.layers.*.mlp.gate"
    ]
  }
}
```

配置中的 `modules_to_not_convert` 清单至关重要，词表投影头（`lm_head`）与 MoE 路由门控网络（`gate`）对微小数值扰动极为敏感，通常强制保留在 BF16 精度。

下表从硬件算力代号、原生指令集及逐块内核适配角度，总结了主流 GPU 架构与推理框架的支持现状：

| 硬件架构 / 引擎 | 算力代号 | 硬件原生 FP8 指令 | 逐块缩放内核适配 | 推荐部署模式 |
| :--- | :--- | :--- | :--- | :--- |
| NVIDIA Ampere | SM80 | 无原生指令 | 不支持原生加速 | 建议保留 BF16 或改用 INT8/W4A16 |
| NVIDIA Ada | SM89 | mma.sync (E4M3) | 需 Triton/Cutlass 定制 | 适合动态逐张量或通道级量化 |
| NVIDIA Hopper | SM90 | wgmma 异步指令 | 原生 DeepGEMM/Cutlass | 优先采用 1x128 与 128x128 逐块量化 |
| NVIDIA Blackwell | SM100 | 第五代 Tensor Core | 硬件支持微缩放 MXFP8 | 支持超细粒度 1x32 块级硬件反缩放 |

## 七、生产可观测性监控与排障排查路径

FP8 量化模型上线后可能因长尾请求触发数值异常或算子回退，建立针对性的可观测性指标与快速诊断路径尤为关键。

### 7.1 监控指标采集与阈值校验

推理集群应定期将算子执行耗时、量化缩放因子分布及数值溢出计数上报至时序或分析型数据库，以便实时识别异常漂移。

需要重点关注的信号包括：`amax` 逼近或触及 448 上界的频次、KV Cache 量化后的注意力熵突变，以及单个请求的首字延迟（TTFT）异常毛刺。

当检测到连续多个批次中 `scale` 波动超过历史基线 3 个标准差时，监控系统应触发预警，提示可能存在异常输入序列或特定层的缩放参数失真。

此外，线上服务可配合周期性发送固定种子探针请求，比对逐块 FP8 输出分布与离线 BF16 参考分布的余弦相似度，在用户侧感知之前及时拦截潜在数值退化。

### 7.2 精度漂移与溢出查询分析

对于已落盘的推理遥测流水表，可通过分析型 SQL 统计不同量化策略下的异常率与算子延迟分位数，辅助定位特定层或特定分块尺寸的性能瓶颈：

```sql
SELECT
    scaling_mode,
    layer_type,
    COUNT(*) AS total_calls,
    SUM(CASE WHEN overflow_count > 0 THEN 1 ELSE 0 END) AS overflow_events,
    ROUND(AVG(kernel_duration_us), 2) AS avg_kernel_us,
    MAX(max_abs_activation) AS peak_amax
FROM llm_inference_gemm_telemetry
WHERE log_timestamp >= CURRENT_TIMESTAMP - INTERVAL '1 hour'
GROUP BY scaling_mode, layer_type
HAVING overflow_events > 0 OR avg_kernel_us > 150.0
ORDER BY overflow_events DESC, avg_kernel_us DESC;
```

该查询能够迅速暴露出发生数值上溢的高风险网络层，以及因反缩放指令未充分流水化而导致耗时超标的算子实例。

### 7.3 算子回退与诊断命令参考

在部署调试阶段，若发现模型吞吐未达预期或显存占用异常升高，往往意味着底层未命中高性能 FP8 矩阵乘路径而是静默回退到了 BF16 模拟计算。

通过以下命令行脚本可以核查当前节点 GPU 架构算力、验证已注册的 FP8 算子符号，并追踪真实调度执行的核函数名称：

```bash
# 1. 查询 GPU 算力版本确认是否 >= 8.9
nvidia-smi --query-gpu=name,compute_cap,memory.total --format=csv

# 2. 检查当前 PyTorch 环境 FP8 GEMM 后端可用性
python3 -c "import torch; print(torch.cuda.get_device_capability()); print(hasattr(torch, '_scaled_mm'))"

# 3. 使用 Nsight Systems 捕获单次推理核函数调用栈
nsys profile -t cuda,nvtx -o fp8_trace --force-overwrite=true \
  python3 -m vllm.entrypoints.openai.api_server --model ./fp8-model --quantization fp8
```

若在捕获的核函数轨迹中观测到大量 `cutlass_bf16` 或 `dequantize_fp8_to_bf16` 独立内核而非融合的 `fp8_gemm` 或 `wgmma` 内核，则需回溯检查维度对齐条件（如 $K$ 是否为 16 或 128 的倍数）。

## 八、技术要点总结与上线检查清单

全面理解动态逐张量与逐块量化的机制差异，有助于在不同硬件平台与业务延迟约束下做出合理的工程取舍。

### 8.1 缩放策略选型核心结论

第一，动态逐张量缩放实现简单且能够充分释放 Tensor Core 的持续累加吞吐，但面临通道离群值挤压普通数值有效位宽的结构性缺陷。

第二，细粒度逐块量化通过将激活按 `1x128`、权重按 `128x128` 隔离缩放，在几乎不增加权重显存体积的前提下极大提升了量化信噪比，是 Hopper 及更新架构上的优选方案。

第三，逐块方案的性能发挥高度依赖硬件层面的指令交叠优化（如 TMA 异步搬运与双累加器隐藏 CUDA Core 反缩放开销），在缺乏专用内核支持的旧款 GPU 上强行启用反而可能引发性能倒挂。

### 8.2 上线前配置核验检查清单

在将 FP8 量化推理服务正式推向生产流量前，建议逐项对照下表完成配置与运行时环境核验：

| 检查维度 | 核验项目 | 预期合规标准 | 异常应对措施 |
| :--- | :--- | :--- | :--- |
| 硬件环境 | GPU 算力代号校验 | 必须为 SM89 / SM90 / SM100 及以上 | 回退至 W4A16 或 BF16 推理镜像 |
| 权重规范 | 元数据字段完整性 | `quantization_config` 明确标注 `weight_block_size` | 重新校准导出或切换对应加载器 |
| 敏感层保护 | 非量化白名单检查 | `lm_head` 与 MoE `gate` 保留在高精度格式 | 在导出配置中补充忽略模块正则 |
| 维度对齐 | 矩阵 $N, K$ 整除约束 | 张量切片维度满足分块尺寸（128）对齐 | 确认算子内置填充逻辑或调整 TP 度 |
| 算子命中 | Kernel 轨迹审计 | 确认执行 `wgmma`/`scaled_mm` 而非显式反量化 | 升级 Cutlass/Triton 后端并核对环境变量 |
