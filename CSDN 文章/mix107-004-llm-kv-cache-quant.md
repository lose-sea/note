# LLM 推理 KV Cache 量化原理与显存核算：FP8 与 INT8 权衡

> 在大语言模型长上下文与高并发在线服务场景中，模型权重显存相对固定，而随批处理规模与序列长度线性膨胀的 KV Cache 往往率先触及 GPU 显存容量与显存带宽的双重上限。将 KV Cache 从 FP16/BF16 压缩至 8 位精度（FP8 或 INT8）是兼顾吞吐提升与精度保持的关键工程手段，其核心在于量化格式、粒度开销、硬件指令与长文本分布特征之间的系统权衡。

## 一、自回归解码中的显存增长机制

大语言模型（LLM）基于 Transformer 解码器执行自回归生成。每生成一个新令牌（Token），模型需计算当前令牌与全部历史令牌的自注意力权重。

若不缓存历史结果，每步生成都需对前序序列重复线性投影，计算复杂度随长度呈平方级增长。引入 KV Cache 后，各层历史 Key 与 Value 向量常驻 GPU 高带宽显存（HBM），后续解码仅需计算新令牌并追加至缓存末尾。

### 1.1 预填充与解码阶段特征

LLM 推理包含预填充（Prefill）与解码（Decode）两个阶段。Prefill 阶段并行处理全部提示词，矩阵乘算术强度高，属计算受限任务，决定首字延迟（TTFT）。

Decode 阶段每步仅输入单个新令牌，矩阵乘退化为矩阵-向量乘法（GEMV）。此时计算单元利用率低，主要耗时在从 HBM 读取模型权重与历史 KV Cache，属访存带宽受限任务，决定单令牌生成耗时（TPOT）。

### 1.2 注意力架构对缓存体积的影响

主流大模型已从多头注意力（MHA）演进至分组查询注意力（GQA）与多查询注意力（MQA）。在 MHA 下，每个 Query 头对应独立 KV 头；在 GQA 下，多个 Query 头共享一组 KV 头，可将单令牌缓存缩减至 1/4 甚至 1/8。

尽管 GQA 降低了单令牌基数，但当上下文扩展至 32K～128K 且并发数升高时，KV Cache 仍会迅速超过模型权重本身的显存占用。

### 1.3 访存受限与批处理规模制约

在线服务常采用连续批处理（Continuous Batching）并行推进多条请求。当 KV Cache 耗尽显存时，调度器必须限制并发上限，或触发请求抢占（Preemption），将缓存换出至主机内存或触发重算。

抢占与排队会直接拉高尾延迟并压低有效吞吐。通过 8 位量化将 KV Cache 体积减半，既可扩大并发容量，也能压缩 Decode 阶段的显存读取带宽。

## 二、KV 缓存容量与显存带宽核算模型

在部署量化方案前，需建立精确的容量与带宽数学模型，以量化评估不同上下文长度与并发规模下的显存水位。

### 2.1 单令牌缓存体积推导公式

对于包含 $L$ 层 Transformer 解码器、每层具备 $H_{kv}$ 个 KV 注意力头、单头维度为 $D_h$ 的模型，单个令牌在每层需同时保存 Key 与 Value 两个张量。

设每个数值元素占用的字节数为 $B_p$（FP16/BF16 为 2 字节，FP8/INT8 主数据为 1 字节），则单个令牌的理论 KV Cache 基础字节数为：

$$\text{Bytes}_{\text{token}} = 2 \times L \times H_{kv} \times D_h \times B_p$$

对于批处理规模为 $N$、平均总序列长度（输入加输出）为 $S$ 的并发负载，不含分页碎片与量化元数据时的总缓存容量为：

$$\text{Mem}_{\text{KV}} = N \times S \times \text{Bytes}_{\text{token}}$$

若启用 PagedAttention 分页显存管理，还需计入每条请求末尾物理块（Block）的平均半块内部碎片，以及量化缩放因子（Scale）和零点（Zero-Point）的额外元数据开销。

### 2.2 典型规模下的显存核算演示

以下基于假设输入参数进行推导演示，以便直观对比不同架构与精度下的显存占用。

假设存在三类代表性模型规格：小型 GQA 模型（32 层、8 个 KV 头、头维度 128）、大型 GQA 模型（80 层、8 个 KV 头、头维度 128）以及中型 MHA 模型（40 层、40 个 KV 头、头维度 128），统一设定并发请求数 $N = 32$、单请求总长度 $S = 8192$ 令牌。

| 假设模型规格 | 注意力架构 | FP16 单令牌字节 | FP16 总缓存 (GiB) | 8 位量化理论缓存 (GiB) | 单卡 80GiB 显存余量压力 |
| --- | --- | --- | --- | --- | --- |
| 8B 级 (32L, 8 KVH, 128D) | GQA | 131,072 B | 32.00 | 16.00 | 中等，量化后可倍增并发 |
| 70B 级 (80L, 8 KVH, 128D) | GQA | 327,680 B | 80.00 | 40.00 | 极高，FP16 仅缓存即占满单卡 |
| 13B 级 (40L, 40 KVH, 128D) | MHA | 819,200 B | 200.00 | 100.00 | 严重超限，必须配合张量并行与量化 |
| 70B 级长文 (S=32768, N=8) | GQA | 327,680 B | 80.00 | 40.00 | 长窗口下与高并发等效承压 |

上表数值为纯公式推导演示结果，未计入模型权重、临时激活张量与框架运行开销。可以看出，在大型 GQA 模型或长上下文负载下，KV Cache 压缩至 8 位是保证单节点可承载合理并发的基础前提。

以下 Python 脚本可依据假设模型参数估算缓存主数据、元数据与总占用。

```python
def kv_gib(L, kvh, hd, B, S, bpe, g=0, meta=0):
    """基于假设输入推导 KV Cache 显存占用（GiB）。"""
    elems = 2 * L * kvh * hd * B * S
    data = elems * bpe
    extra = (elems / g) * meta if g > 0 else 0
    return round(data / 2**30, 2), round(extra / 2**30, 2), round((data + extra) / 2**30, 2)

# 假设输入：80层、8个KV头、头维度128、并发32、长度8192
print("FP16:", kv_gib(80, 8, 128, 32, 8192, 2.0))
print("FP8 :", kv_gib(80, 8, 128, 32, 8192, 1.0))
print("INT8:", kv_gib(80, 8, 128, 32, 8192, 1.0, 64, 4))
```

### 2.3 显存带宽与生成速度关系

Decode 阶段每生成一令牌均需从 HBM 搬运权重与活跃 KV Cache 至片上缓存。设有效带宽为 $BW_{\text{eff}}$，权重与活跃缓存字节数为 $W_{\text{bytes}}$ 与 $KV_{\text{bytes}}$，理论单步访存下界为：

$$T_{\text{step}} \approx \frac{W_{\text{bytes}} + KV_{\text{bytes}}}{BW_{\text{eff}}}$$

以假设输入推导为例：设 4 卡张量并行承载 70B 模型（FP16 权重约 140 GB），总有效带宽假设为 8,000 GB/s。小并发下若活跃缓存仅 4 GB，量化收益微弱。

当活跃缓存增至 120 GB 时，8 位量化将其压至 60 GB，总访存由 260 GB 降至 200 GB，理论单步耗时可缩减约 23%，释放的 60 GB 显存还可继续扩大并发批大小。

## 三、KV 缓存量化的核心数学原理分析

与静态的模型权重量化不同，KV Cache 属于运行时动态生成的激活张量，且随着每个解码步不断追加写入，因此无法完全依赖离线静态压缩流程，必须在计算精度、离群值容忍度与在线反量化延迟之间取得平衡。

### 3.1 键值张量离群值分布特征

大量针对 Transformer 中间激活张量的统计研究表明，Key 张量与 Value 张量在数值分布上存在显著不对称性。

Key 张量往往在特定特征通道（Channel）维度上呈现出极端的离群值（Outliers），即同一通道在不同令牌位置上的数值幅值持续显著高于其余通道。

这一现象与旋转位置编码（RoPE）及 LayerNorm 后的隐状态投影特性密切相关，导致 Key 张量在通道间方差极大，但在单一通道沿序列维度变化相对平滑。

相比之下，Value 张量的数值分布更加均匀，通道间极端离群值较少，其幅值波动主要体现在不同令牌（Token）维度之间，例如句首汇聚令牌（Attention Sink）与普通语义令牌的幅值差异。

### 3.2 量化粒度与缩放因子开销

量化粒度决定了共享同一个缩放因子（Scale）的张量范围，直接影响重建误差与额外元数据体积。

常见粒度由粗到细依次为：

- **逐张量（Per-Tensor）**：整层或整个 KV 缓存块共享单一缩放因子。元数据开销几乎为零，反量化速度最快，但遇到单点离群值时会拉大整体步长，导致大量普通小值被量化为零。
- **逐注意力头（Per-Head）**：每个注意力头的 Key 与 Value 各自维护缩放因子，兼顾低元数据开销与跨头动态范围差异。
- **逐令牌（Per-Token）**：每个令牌的向量单独计算缩放因子，非常契合流式追加写入的解码模式，且高度匹配 Value 张量的分布特征。
- **逐通道或分组（Per-Channel / Per-Group）**：沿特征维度或按固定块大小（如 64、128 元素）切分计算缩放因子。能有效隔离 Key 张量的通道离群值，但流式解码下每追加新令牌均可能更新历史通道极值，工程实现复杂度较高，通常需要搭配固定长度残差窗口缓冲。

以下 Python 代码构造了一组包含假设通道离群值的合成 Key 张量，用于演示逐张量量化与逐通道量化在均方误差（MSE）上的数量级差异。

```python
import numpy as np

rng = np.random.default_rng(42)
# 假设张量形状：(seq_len=256, head_dim=128)，含4个高幅值通道离群值
k_tensor = rng.normal(0.0, 0.5, size=(256, 128)).astype(np.float32)
k_tensor[:, [3, 19, 64, 111]] *= 25.0

def quant_dequant_int8(x: np.ndarray, axis=None) -> np.ndarray:
    scale = np.max(np.abs(x), axis=axis, keepdims=True) / 127.0
    scale = np.maximum(scale, 1e-8)
    q = np.clip(np.round(x / scale), -127, 127)
    return q * scale

mse_tensor = np.mean((k_tensor - quant_dequant_int8(k_tensor, None)) ** 2)
mse_channel = np.mean((k_tensor - quant_dequant_int8(k_tensor, axis=0)) ** 2)
print(f"Per-Tensor MSE: {mse_tensor:.6f}")
print(f"Per-Channel MSE: {mse_channel:.6f}")
```

### 3.3 在线量化与反量化流水线

在高性能推理引擎（如 vLLM、SGLang、TensorRT-LLM）中，KV Cache 量化并非作为独立算子在显存中反复读写，而是深度融合进 PagedAttention 写入算子与 FlashAttention / FlashDecoding 读取算子中。

```mermaid
flowchart LR
    A["当前令牌投影输出 (FP16/BF16)"] --> B["应用 RoPE 位置编码"]
    B --> C["在线缩放与类型转换 (FP8/INT8)"]
    C --> D["写入 PagedAttention 物理块 (HBM)"]
    D --> E["解码步按页读取 8 位 KV 与 Scale"]
    E --> F["片上寄存器反量化融合计算"]
    F --> G["Softmax 与注意力加权输出 (FP16/BF16)"]
```

上述融合流水线确保 HBM 与计算核心之间仅传输 8 位压缩数据与少量缩放因子，反量化操作在 GPU 寄存器与共享内存（Shared Memory）内即时完成，避免了中间 FP16 张量落盘导致的额外显存带宽浪费。

## 四、FP8 浮点格式结构与动态范围特性

FP8（8 位浮点数）由硬件与生态标准（OCP 8-bit Floating Point 规范）推动普及，其核心优势在于以 8 位宽保留浮点数的指数动态范围，从而以更粗的量化粒度兼容激活值中的长尾分布。

### 4.1 E4M3与E5M2格式对比

FP8 存在两种主流位宽布局：E4M3（1 位符号、4 位指数、3 位尾数）与 E5M2（1 位符号、5 位指数、2 位尾数）。

在 OCP 规范中，E4M3 牺牲了无穷大（Inf）编码并将指数全 1 的非全 1 尾数状态用于扩展正规数值，从而将最大有限正数提升至 448，仅保留全 1 编码作为 NaN。

E5M2 则遵循与 IEEE 754 半精度浮点（FP16）一致的 5 位指数域，支持 Inf 与 NaN，最大有限正数达到 57,344，但其尾数仅有 2 位，相邻可表示数值间的相对间隔明显大于 E4M3。

| 对比维度 | FP8 (E4M3) | FP8 (E5M2) | INT8 (有符号整型) |
| --- | --- | --- | --- |
| 位宽分配 (符号/指数/尾数) | 1 / 4 / 3 | 1 / 5 / 2 | 1 位符号 + 7 位定点值 |
| 最大有限数值范围 | [-448, 448] | [-57344, 57344] | [-127, 127] 或 [-128, 127] |
| 数值网格分布特征 | 非均匀对数分布，零点附近极密 | 非均匀对数分布，动态范围极宽 | 全局等间距均匀分布 |
| 相对量化精度特征 | 中小幅值相对误差低（约 6.25% 内） | 尾数仅 2 位，相对量化噪声较大 | 接近满量程时精度高，小值截断严重 |
| KV Cache 典型定位 | 主流首选，兼顾动态范围与注意力精度 | 仅用于极端大动态范围或梯度场景 | 适合无原生 FP8 硬件的旧代际 GPU |

对于推理阶段的 KV Cache，E4M3 是行业事实标准。原因在于注意力点积对中等及小幅值分量的相对精度十分敏感，E4M3 多出 1 位尾数能将量化步长减半，同时 448 的动态上界配合单张量或逐头缩放因子已足以覆盖绝大多数常规激活分布。

### 4.2 非均匀精度分布与动态范围

浮点格式的本质在于量化网格随数值大小呈指数级自适应伸缩。

在零值附近，FP8 E4M3 的最小次正规数步长精细至 $2^{-9}$ 级别；当数值进入几十至数百的离群区间时，其步长自动放宽以覆盖更大范围。

这种非均匀特性带来一个关键工程红利：即使存在幅值超出均值十余倍的通道离群值，逐张量（Per-Tensor）FP8 量化也能在不发生严重小值归零的前提下同时保留主体分布与离群峰值的相对大小。

因此，FP8 KV Cache 在多数场景下无需维护细粒度的逐通道或逐分组元数据，仅凭离线校准得到的静态缩放因子（Static Scale）或极轻量的动态缩放因子即可维持接近 FP16 的注意力输出分布。

以下 JSON 示例展示了推理引擎加载离线校准后的 FP8 KV Cache 静态缩放因子配置清单结构（数值为假设示例，用于演示字段组织方式）。

```json
{
  "kv_cache_dtype": "fp8_e4m3",
  "scale_granularity": "per_layer_tensor",
  "calibration_method": "percentile_99.95",
  "layers": {
    "model.layers.0.self_attn": {
      "k_scale": 0.0412,
      "v_scale": 0.0285
    },
    "model.layers.1.self_attn": {
      "k_scale": 0.0537,
      "v_scale": 0.0319
    }
  }
}
```

### 4.3 硬件原生指令与计算支持

FP8 的运行效率高度依赖底层 GPU 架构的硬件指令集支持。

在 NVIDIA Hopper（如 H100/H200）、Ada Lovelace（如 L40S）及更新架构中，硬件原生提供 FP8 Tensor Core 与单周期级 FP8/FP16 类型转换指令，融合注意力核函数可直接以 FP8 格式执行矩阵乘累加或低开销反量化。

而在 Ampere（如 A100/A10）或更早架构上，GPU 缺乏原生 FP8 计算单元。虽然推理框架可通过位运算软件模拟将 FP8 缓存解包为 FP16/BF16 后再执行注意力计算，但软件解包会引入额外的整数移位与掩码指令周期。

当批次极大或上下文极长、显存带宽瓶颈远高于指令开销时，Ampere 架构启用软件解包 FP8 仍可获得净吞吐收益；但在短序列、小并发负载下，其延迟表现可能不及原生支持的 INT8 方案。

## 五、INT8 对称与非对称量化实现路径

INT8（8 位定点整数）是跨代际硬件兼容性最广的 8 位格式，从 Turing、Ampere 到 Hopper 乃至各类国产加速卡与边缘端 NPU 均具备成熟的整数运算与内存读写支持。

### 5.1 逐通道与逐令牌量化差异

由于 INT8 的 256 个离散刻度在整个区间内严格均匀分布，若直接对含通道离群值的 Key 张量执行粗粒度逐张量 INT8 量化，极少数大值会迫使缩放因子急剧放大，导致占绝大多数的普通数值全部坍缩到有限的几个整数刻度内。

因此，高性能 INT8 KV Cache 方案通常采用更精细的量化策略，常见工程路径包括：

- **统一逐令牌（Per-Token）INT8**：在 LMDeploy 等推理框架中广泛应用。每次解码生成新令牌时，按头维度独立统计当前令牌 Key 与 Value 的极值并写入 1 字节整数及对应 FP16 缩放参数。该模式与流式追加写入天然契合，无需回溯修改历史块。
- **非对称差异化粒度（K 逐通道 + V 逐令牌）**：以 KIVI 等算法为代表，针对 Key 的通道离群特性沿通道维度分组量化，同时对 Value 沿令牌维度量化。为了适配流式生成，系统在显存中保留长度固定的高精度残差缓冲区（如最近 64 或 128 个令牌），待填满后再批量打包压缩至历史量化池。

### 5.2 零点偏移与反量化融合算子

INT8 量化分为对称量化（Symmetric）与非对称量化（Asymmetric）两种数学映射。

对称量化将浮点 0 固定映射到整数 0，仅需存储单个缩放因子 $s$：

$$q = \text{clamp}\left(\text{round}\left(\frac{x}{s}\right), -127, 127\right), \quad \hat{x} = q \cdot s$$

非对称量化引入零点偏移 $z$，将张量实际区间 $[x_{\min}, x_{\max}]$ 紧密映射至完整整型区间 $[-128, 127]$（或 $[0, 255]$）：

$$s = \frac{x_{\max} - x_{\min}}{255}, \quad z = \text{round}\left(-\frac{x_{\min}}{s}\right) - 128, \quad \hat{x} = (q - z) \cdot s$$

当激活张量经激活函数或位置编码后呈现明显单侧偏斜分布时，非对称量化可避免浪费近一半的整型编码空间，显著降低重建误差，但代价是每组元数据需额外存储零点值，且融合算子反量化时需多执行一次减法或乘加（FMA）变换。

以下 Python 代码演示对称与非对称 INT8 量化在假设偏置 Value 切片上的重建误差差异。

```python
import numpy as np

def sym_i8(x):
    s = np.maximum(np.max(np.abs(x), axis=-1, keepdims=True) / 127.0, 1e-8)
    return np.clip(np.round(x / s), -127, 127) * s

def asym_i8(x):
    lo, hi = np.min(x, axis=-1, keepdims=True), np.max(x, axis=-1, keepdims=True)
    s = np.maximum((hi - lo) / 255.0, 1e-8)
    z = np.round(-lo / s) - 128.0
    return (np.clip(np.round(x / s + z), -128, 127) - z) * s

# 假设含偏置的合成 Value 张量
v = np.random.default_rng(7).normal(2.5, 0.8, size=(64, 128)).astype(np.float32)
print("Sym MSE :", round(float(np.mean((v - sym_i8(v)) ** 2)), 6))
print("Asym MSE:", round(float(np.mean((v - asym_i8(v)) ** 2)), 6))
```

### 5.3 离群值平滑与分组压缩方案

若需在无 FP8 硬件前提下压低 INT8 误差，可结合分组量化与正交旋转平滑。分组量化将头维度拆为 64 或 32 元素的子组并独立存储缩放与零点，但会增加元数据体积。

以分组大小 32、每组保存 FP16 缩放与零点（共 4 字节）为例，等效位宽会升至 9 位，额外增加 12.5% 显存与带宽。正交旋转变换（如 QuaRot 思路）则离线将通道离群值均匀打散至全通道，在不增加元数据的前提下改善逐令牌 INT8 精度。

## 六、FP8 与 INT8 精度吞吐权衡

在工程选型中，FP8 与 INT8 并非绝对的替代关系，而是各自对应明确的硬件生态、精度边界与运维成本。

### 6.1 显存压缩率与吞吐收益核算

FP8 与 INT8 均将 16 位元素压缩至 8 位，理论基础压缩率同为 50%，实际有效压缩率差异主要来自元数据开销：

- 逐张量或逐头静态缩放的 FP8 E4M3 元数据可忽略不计，实际显存缩减接近 50%。
- 分组大小 64 的非对称 INT8（每组 4 字节元数据）额外占用 6.25%，等效压缩率约 46.9%；分组 32 时降至 43.8%。

两者均可通过释放显存倍增并发上限；但在原生 FP8 Tensor Core 架构上，FP8 与融合注意力核函数的协同度更高，端到端延迟转化更充分。

### 6.2 长上下文下的精度退化机制

在 2K 以内短对话中，FP8 E4M3 与精细 INT8 的困惑度变化极小；但上下文延伸至 32K～128K 且涉及大海捞针检索、多跳推理或严格 JSON 抽取时，误差会在两处放大：

- **注意力分数漂移**：Key 通道微小偏差在极长序列 Softmax 归一化中累积，易稀释关键令牌权重。
- **跨层误差级联**：前层注意力偏差经残差连接进入深层网络，逐层放大后续 Key 与 Value 偏离。

工程缓解手段包括：使用领域长文本样本离线校准静态缩放因子（避免默认 `scale=1.0` 截断），以及保留句首汇聚令牌与尾部局部窗口为 FP16/BF16 高精度状态。

### 6.3 不同硬件代际的适配权衡

下表从六个工程维度汇总了 FP8 E4M3 与 INT8 KV Cache 方案的综合取舍，便于结合集群异构现状做出决策。

| 评估维度 | FP8 (E4M3) KV Cache | INT8 (逐令牌/分组) KV Cache |
| --- | --- | --- |
| 典型量化粒度 | 逐张量静态校准或动态逐张量/逐头 | 逐令牌或逐分组（常需非对称零点） |
| 元数据显存开销 | 极低（近似 0%） | 中等（分组 64 时约增加 6.25%） |
| 离群值容忍能力 | 高，浮点对数分布天然吸收长尾值 | 较敏感，强依赖分组细化或平滑变换 |
| 校准流程复杂度 | 静态缩放需离线校准集；动态缩放免校准 | 动态逐令牌免校准，部署接入直接 |
| 主流推理框架支持 | vLLM、TensorRT-LLM、SGLang 原生优先 | LMDeploy、TensorRT-LLM、定制内核完善 |
| 硬件代际适配建议 | H100/H200/L40S/B200 优先选用 | A100/A10/L4 及无 FP8 硬件集群首选 |

## 七、主流推理引擎配置与监控指标设计

将 KV Cache 量化落入生产环境，不仅需要正确开启引擎启动参数，还需配套容器运行环境、离线校准机制及可观测性监控闭环。

### 7.1 vLLM 引擎量化启动参数

在主流开源推理引擎 vLLM 中，启用 FP8 KV Cache 需配合对应注意力后端（如 FlashInfer 或支持 FP8 的 FlashAttention 内核），并根据是否具备静态校准参数决定是否开启运行时动态缩放计算。

若未提供校准文件且未开启 `--calculate-kv-scales`，引擎可能默认采用 1.0 作为缩放因子，遇到超出 E4M3 上界（448）的激活值时会直接发生饱和截断，造成严重乱码或重复输出。

以下 Bash 启动命令演示了在支持 FP8 的 GPU 节点上配置 vLLM 启用动态缩放 FP8 KV Cache 的典型参数组合。

```bash
VLLM_ATTENTION_BACKEND=FLASHINFER \
vllm serve /models/Llama-3.1-70B-Instruct \
  --tensor-parallel-size 4 \
  --dtype bfloat16 \
  --kv-cache-dtype fp8_e4m3 \
  --calculate-kv-scales \
  --gpu-memory-utilization 0.90 \
  --max-model-len 32768 \
  --max-num-seqs 128 \
  --enable-prefix-caching \
  --port 8000
```

若集群采用容器化标准化交付，应在镜像构建阶段明确锁定 CUDA 工具链与推理引擎版本，避免因底层驱动与融合核函数不匹配导致自动回退至低效实现。

```dockerfile
FROM vllm/vllm-openai:v0.6.4

ENV VLLM_ATTENTION_BACKEND=FLASHINFER \
    VLLM_USE_V1=0 \
    CUDA_DEVICE_ORDER=PCI_BUS_ID \
    NCCL_IB_DISABLE=0

EXPOSE 8000
ENTRYPOINT ["vllm", "serve"]
```

### 7.2 校准缩放因子配置与存储

相比运行时每步动态统计最大值的 `--calculate-kv-scales`，离线静态校准（Static Calibration）可消除运行时归约同步带来的微小延迟开销，是追求极致低延迟场景的常用优化。

离线校准流程通常借助 AutoFP8 或 LLM Compressor 工具，选取 128～512 条覆盖线上典型长度与领域分布的校准样本（涵盖长文档、代码与多轮对话），前向推理统计各层 Key/Value 的 99.9%～99.99% 分位数，生成缩放因子并随权重检查点保存。

在 Kubernetes 编排配置中，可通过 ConfigMap 或只读卷挂载量化参数文件，并设置显式资源限制与启动探针，防止长上下文模型加载超时触发循环重启。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: llm-kv-fp8-serving
spec:
  replicas: 2
  template:
    spec:
      containers:
        - name: vllm
          image: registry.internal/llm/vllm-fp8:0.6.4
          args:
            - "/models/llama3-70b"
            - "--kv-cache-dtype=fp8_e4m3"
            - "--quantization-param-path=/etc/kv/scales.json"
            - "--gpu-memory-utilization=0.90"
          resources:
            limits:
              nvidia.com/gpu: "4"
              memory: "128Gi"
```

### 7.3 推理监控指标与容量告警

量化 KV Cache 上线后，必须通过持续采集核心指标来验证显存压力缓解效果并及时捕获退化风险。

重点观测指标分为资源水位与服务质量两类：

- **缓存水位与抢占率**：监控 `vllm:gpu_cache_usage_perc`（KV 物理块占用率）、`vllm:num_requests_waiting`（排队请求数）以及 `vllm:num_preemptions_total`（换出/重算抢占次数）。健康负载下缓存占用率应稳定在 75%～88% 区间且抢占率趋近于零。
- **延迟分位数与输出异常**：分长度区间（如 0～4K、4K～16K、16K+）拆解 TTFT 与 TPOT 的 P50/P95/P99，同时抽样统计异常截断率、重复循环率与结构化 JSON 解析失败率。

以下 SQL 查询示例用于从推理网关观测明细表中按上下文长度分桶统计缓存压力与单令牌延迟变化，便于量化灰度前后的对照分析。

```sql
SELECT
  kv_dtype,
  CASE
    WHEN prompt_tokens < 4096 THEN '0-4K'
    WHEN prompt_tokens < 16384 THEN '4K-16K'
    ELSE '16K+'
  END AS ctx_bucket,
  COUNT(*) AS req_count,
  ROUND(AVG(gpu_kv_usage_pct), 2) AS avg_kv_pct,
  ROUND(PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY tpot_ms), 2) AS p95_tpot_ms,
  SUM(preempted_flag) AS total_preemptions
FROM llm_inference_metrics
WHERE created_at >= CURRENT_TIMESTAMP - INTERVAL '24 hours'
GROUP BY kv_dtype, ctx_bucket
ORDER BY kv_dtype, ctx_bucket;
```

## 八、选型决策边界与上线前核查清单

KV Cache 8 位量化并非无条件的默认开关，其投入产出比取决于负载特征、硬件能力与业务容错阈值。

### 8.1 核心技术结论与选型矩阵

综合原理推导、显存核算与硬件特性，选型边界可归纳为三类情形：

- **优先 FP8 E4M3**：适用于 Hopper、Ada Lovelace 及更新架构 GPU、中大型模型或 16K 以上长上下文高并发场景；优先搭配离线静态校准或动态缩放开关。
- **优先 INT8 逐令牌/分组**：适用于 Ampere 等无原生 FP8 单元的 GPU 集群，配合具备成熟 INT8 融合解包核函数的推理框架使用。
- **维持 FP16/BF16**：适用于低并发短文本且显存充裕的场景，或对极长文档代码审计、多步数学推理精度零容忍的业务。

### 8.2 生产环境上线前核查清单

推入全量生产流量前，建议逐项落实以下核查项：

1. **显存与并发容量核算**：代入目标模型参数与峰值并发数，确认权重、8 位缓存与工作区总占用预留不少于 10% 安全余量。
2. **缩放因子有效性校验**：FP8 模式必须核对与权重版本严格匹配的静态校准 `scales.json` 或启用 `--calculate-kv-scales`，严禁隐式使用默认 `1.0`。
3. **融合核函数路径验证**：核查引擎启动日志，确认已命中 FlashInfer 或 FlashAttention 量化内核，未静默回退至高延迟实现。
4. **分长度区间质量评测**：覆盖短、中、长上下文对比 FP16 基线，重点核验大海捞针检索、JSON 格式合法率、代码通过率与困惑度波动。
5. **前缀缓存协同测试**：若同时开启 Prefix Caching 与 Chunked Prefill，需验证多轮命中缓存时的数值一致性与显存回收稳定性。
6. **灰度发布与回退预案**：按 5% → 20% → 100% 梯度切流，配置抢占率、P99 TPOT 与异常输出告警，确保故障时可在分钟级切回 FP16 基线池。
