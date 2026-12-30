# LLM 推理显存容量精确核算模型：权重、KV Cache 与激活值拆分

> 大语言模型推理服务上线前，显存容量误判往往直接引发 OOM 中断或 GPU 算力资源严重闲置。将总显存拆解为模型权重、KV Cache、前向激活值与运行时开销四项独立变量，可建立可复现的容量核算方程。

## 一、推理显存构成与容量核算边界

### 1.1 静态占用与动态增长

在线推理服务的 GPU 显存并非固定常量，而是由启动阶段锁定的静态空间与请求并发驱动的动态空间共同组成。静态部分在模型加载完成时即已确定，动态部分随上下文长度和批处理规模线性或超线性变化。

如果仅依据参数量乘以字节宽度进行粗算，核算结果会严重低估长文本和高并发场景下的显存峰值。精确建模必须区分权重驻留、KV 状态缓存、临时张量以及驱动层基础内存四个正交维度。

```mermaid
flowchart TD
    A["单卡可用显存容量 (VRAM_total)"] --> B["静态常驻显存"]
    A --> C["动态工作显存"]
    A --> D["安全冗余余量 (Headroom)"]
    B --> B1["模型权重与量化元数据 (M_weight)"]
    B --> B2["CUDA 上下文与通信缓冲 (M_runtime)"]
    C --> C1["KV Cache 状态池 (M_kv)"]
    C --> C2["前向激活峰值与临时缓冲 (M_act)"]
```

静态常驻显存在服务生命周期内保持不变，包括分片后的模型参数、量化缩放因子以及框架运行时初始化的内核空间。动态工作显存则受调度器队列深度与单请求 Token 总数支配，决定服务能够承载的并发上限。

在连续批处理调度模式下，新到达的预填充请求与处于解码阶段的存量请求会交错执行。若未明确划分两者的计算与存储边界，突发长序列输入会迅速挤占存量解码请求所需的缓存池，进而引发请求抢占或重计算。

### 1.2 容量规划中的安全余量

在工程容量规划中，目标显存利用率通常不设为物理容量的 100%，而是保留一定比例的缓冲区间。该缓冲区间用于吸收连续批处理过程中的块对齐浪费、算子工作区临时申请以及监控探针触发的瞬时分配。

当模型权重、运行时固定开销和极端并发下的 KV Cache 之和逼近物理显存边界时，内存分配器会频繁触发碎片整理。这种行为不仅显著增加尾延迟，还可能在突发长序列请求到达时直接触发显存溢出。

因此，合法的容量约束不等式必须将各项开销严格累加，并保证其总和不超过显存利用阈值与物理显存容量的乘积。

在容器化多实例混部场景下，安全余量还需覆盖同宿主机上的设备监控采集器、日志代理及健康检查探针带来的零星显存消耗。忽略这类外部进程的基线占用，极易使推理容器在启动阶段正常、进入高负载后意外触及硬件上限。

## 二、模型权重显存拆分与量化系数

### 2.1 参数量与字节精度换算

模型权重显存取决于总参数量、存储精度以及张量并行切分策略。在标准的 Transformer 架构中，权重主要分布在嵌入层、自注意力投影矩阵、前馈网络门控矩阵以及最终的词表输出头。

当系统采用张量并行（TP）将模型切分到多张 GPU 时，线性层权重通常按行或按列均分到各个计算设备。非均分部分（如部分层归一化参数或复制的词表嵌入）体量较小，但在高精度核算中仍需计入每卡基准开销。

| 权重存储格式 | 单参数位宽 | 理论字节系数 | 常见量化分组方式 | 额外元数据占比估算 |
| --- | --- | --- | --- | --- |
| FP32 全精度 | 32 bit | 4.00 Bytes | 无分组 | 0% |
| FP16 / BF16 | 16 bit | 2.00 Bytes | 无分组 | 0% |
| INT8 / FP8 | 8 bit | 1.00 Byte | 按通道或按张量缩放 | 0.5% ～ 1.5% |
| INT4 (AWQ/GPTQ) | 4 bit | 0.50 Bytes | Group Size = 128 | 6.25% ～ 12.5% |

在实际加载阶段，即便采用半精度格式，若模型配置开启了权重解绑（即输入嵌入与输出 LM Head 不共享矩阵），参数总量也会比共享权重架构多出一整份词表矩阵。

对于词表规模超过十万的大型语言模型，解绑词表层往往会单独引入数亿至十余亿参数的存储开销。此外，部分模型在张量并行切分时会对词表输出头进行副本复制或按词表维度切分，核算单卡权重时需核对框架的具体切分实现。

### 2.2 量化分组元数据开销

低比特量化虽然显著压缩了原始权重体积，但并未以纯粹的整数倍缩减显存占用。以常见的 4-bit 权重量化（如 Group Size 为 128 的 AWQ 或 GPTQ）为例，每 128 个权重元素必须绑定一个 FP16 的缩放因子（Scale）与一个零点偏移（Zero Point）。

假设输入每组包含 128 个 4-bit 参数（共 64 字节），配套的 FP16 缩放因子占用 2 字节，若存在 4-bit 或 16-bit 零点偏移则再增加 0.5 ～ 2 字节。由此推导，4-bit 量化的有效单参数存储体积约为 0.53 ～ 0.56 字节，对应约 6% ～ 12% 的元数据附加率。

```json
{
  "architectures": ["LlamaForCausalLM"],
  "hidden_size": 8192,
  "intermediate_size": 28672,
  "num_attention_heads": 64,
  "num_key_value_heads": 8,
  "num_hidden_layers": 80,
  "vocab_size": 128256,
  "torch_dtype": "bfloat16",
  "quantization_config": {
    "quant_method": "awq",
    "bits": 4,
    "group_size": 128
  }
}
```

解析模型目录下的 `config.json` 可直接获取层数、隐藏层维度、注意力头数与词表规模等关键结构参数。通过上述字段无需加载模型权重文件，即可在部署前完成精准的权重分片显存核算。

还需关注仅权重量化方案在推理计算时的反量化开销。当算子将压缩后的低比特整数实时还原为半精度浮点数进行矩阵乘时，虽不长期持有双份完整权重，但仍会在内核调度瞬间占用额外的寄存器与共享内存缓冲。

## 三、KV Cache 存储结构与增量估算

### 3.1 注意力头与层数映射

自回归解码阶段为避免重复计算历史 Token 的注意力键值向量，需要将每一层的 Key 与 Value 张量缓存在显存中。单 Token 对应的 KV Cache 容量由隐藏层数、KV 头数量、单头维度以及缓存数据类型共同决定。

在传统多头注意力（MHA）中，KV 头数等于查询头数（Query Heads），导致长序列下的 KV Cache 急剧膨胀。现代大语言模型普遍采用分组查询注意力（GQA）或更激进的多头潜注意力（MLA），通过压缩 KV 头数大幅降低单 Token 显存成本。

| 注意力架构类型 | KV 头数关系 | 单 Token 显存缩减趋势 | 代表性计算约束 | 适用部署场景 |
| --- | --- | --- | --- | --- |
| MHA (多头注意力) | `n_kv == n_head` | 基准 1.0x | KV 带宽最易成瓶颈 | 中小模型或短文本 |
| GQA (分组查询) | `1 < n_kv < n_head` | 缩减为 `n_kv / n_head` | 需保证 `n_kv >= TP` 或整除 | 主流 7B ～ 70B 模型 |
| MQA (多查询) | `n_kv == 1` | 缩减为 `1 / n_head` | 跨卡切分时可能需复制 KV | 超长上下文低并发 |
| MLA (多头潜注意力) | 低秩压缩潜向量 | 按压缩维度显著下降 | 依赖特定融合算子实现 | 大规模长序列并发 |

需要注意的是，当张量并行度 `TP` 大于 `num_key_value_heads` 时，单卡无法继续对 KV 头进行均分，推理引擎往往需要复制一份 KV 头到多张卡上，此时每卡的 KV Cache 并不会随 `TP` 增大而继续线性减半。

从架构参数维度观察，层数与单头维度对缓存体积呈严格的线性放大效应，而分组查询注意力则直接把系数压低至分组比例。因此，相同参数规模的不同基座模型，只要 KV 头数配置不同，其长文本并发能力就可能出现数倍差距。

### 3.2 多请求并发与上下文叠加

计算整个集群或单卡实例的 KV Cache 总需求时，不能仅按平均请求长度估算，而应区分当前活跃序列的平均有效长度与队列峰值上限。总 KV 显存等于单 Token 字节数、并发序列数以及平均上下文长度（输入提示词与输出生成 Token 之和）的乘积。

```python
def calc_kv_cache_bytes(
    num_layers: int,
    num_kv_heads: int,
    head_dim: int,
    kv_dtype_bytes: float,
    seq_len: int,
    batch_size: int,
    tp_size: int = 1,
) -> float:
    kv_heads_per_rank = max(1, num_kv_heads // tp_size)
    # 2 代表 Key 和 Value 两个独立张量
    per_token_per_rank = 2 * num_layers * kv_heads_per_rank * head_dim * kv_dtype_bytes
    return per_token_per_rank * seq_len * batch_size
```

对于启用 FP8 KV Cache 量化的服务，单元素字节数可从 2 字节（BF16）降为 1 字节，从而在同等可用显存池下将最大并发容量提升接近一倍。但启用 KV 量化时还需同步核算量化缩放因子的存储以及潜在的精度回退风险。

在估算并发容量时，不能简单以业务请求的平均长度替代全部并发槽位的上限。推理引擎在执行请求准入与抢占判定时，依赖的是实时活跃序列的总 Token 分布，长尾分布下的少数超长上下文往往成为触发缓存回收的直接诱因。

## 四、前向激活值峰值与张量并行

### 4.1 预填充阶段的峰值估算

与训练阶段需要保存全网中间输出以支持反向传播不同，推理阶段的激活值仅在当前前向传播算子执行期间瞬时存在，算子完成后即可释放复用。即便如此，在长提示词并发输入的预填充（Prefill）阶段，激活值峰值仍不可忽略。

决定预填充阶段激活峰值的主要因素是单批处理最大 Token 数（`max_num_batched_tokens`）与中间层投影维度。特别是在计算多头注意力分数矩阵或大型词表对数几率（Logits）输出时，若未采用 FlashAttention 分块融合，中间矩阵会呈平方级或按词表尺度急剧膨胀。

```text
[假设推导公式 - 单卡激活峰值 M_act (Prefill)]
Tokens_batch = min(max_num_batched_tokens, batch_prefill * seq_prompt)
M_hidden     = Tokens_batch * hidden_size * dtype_bytes
M_ffn_gate   = Tokens_batch * (intermediate_size / TP) * dtype_bytes * 2
M_logits     = Tokens_batch * vocab_size * 4  # 输出 Logits 常转换为 FP32
M_act_peak   = max(M_hidden + M_ffn_gate, M_logits) + M_attn_workspace
```

在现代推理框架中，通过开启 Chunked Prefill（分块预填充），可将单次前向计算的 `Tokens_batch` 严格限制在 512 或 2048 以内。这一策略能够把长输入场景下的激活值峰值稳定锁死在几百兆字节区间，避免瞬时峰值击穿安全余量。

### 4.2 解码阶段激活内存收敛

进入自回归解码（Decode）阶段后，每个并发请求每次前向传播仅输入 1 个新增 Token。因此，即使并发批处理规模达到 128 或 256，单步前向计算的 `Tokens_batch` 依然远小于预填充阶段。

此时的激活值占用通常收敛在数百兆字节之内，显存主要压力重新回到 KV Cache 的持续读取带宽以及高并发下的状态驻留。不过，若服务同时启用了 CUDA Graph 以消除内核启动开销，框架需要为不同批处理尺寸预先捕获多套静态计算图并固定对应的临时缓冲地址。

这部分由 CUDA Graph 静态锁定的激活与工作区缓冲区，虽然属于临时张量范畴，在生命周期上却表现为常驻显存，必须在容量规划时单独计入开销清单。

静态计算图通常会针对预设的批大小档位分别录制内核序列，档位划分越密集，静态工作区锁定的总显存越多。工程配置中需在低批大小延迟收益与显存冗余开销之间取得平衡，避免盲目扩大图捕获的覆盖上限。

## 五、框架运行时与碎片预留空间

### 5.1 CUDA 上下文与通信区

任何一个进程初始化 GPU 设备时，CUDA 驱动都会为其分配基础上下文（Context）内存、内核指令缓存以及算子库（如 cuBLAS、cuDNN、FlashInfer）的内部工作区。该部分消耗与模型参数规模无关，在主流计算卡上单进程通常稳定占用 0.6 ～ 1.5 GB。

在多卡张量并行架构下，各推理工作进程还必须建立集合通信通道（NCCL），为 `AllReduce` 或 `AllGather` 同步操作预留发送与接收环形缓冲区。张量并行度越高、节点拓扑越复杂，NCCL 初始化所锁定的显存缓冲和内核空间也相应增长。

| 运行时组件类别 | 典型单卡占用区间 | 影响占用的主导因素 | 可调控手段 |
| --- | --- | --- | --- |
| CUDA 驱动上下文 | 0.5 GB ～ 1.2 GB | GPU 架构型号与 CUDA 版本 | 合并同卡多进程以减少上下文数 |
| 算子库工作区 | 0.2 GB ～ 0.8 GB | cuBLAS / Triton 编译缓存 | 限制最大批处理 Token 规模 |
| NCCL 通信缓冲区 | 0.3 GB ～ 1.0 GB | TP 并行度与通信通道数 | 调整 `NCCL_BUFFSIZE` 环境变量 |
| CUDA Graph 捕获池 | 0.4 GB ～ 1.8 GB | 捕获的批大小档位数量 | 缩减 `max_capture_size` 或关闭图捕获 |
| 块表与碎片冗余 | 剩余空间 3% ～ 8% | 显存分配器策略与块大小 | 启用 PagedAttention 并配置碎片整理 |

忽视这些底层组件开销是导致“按理论数值恰好能装下模型，实际启动却报显存不足”的最常见原因。

### 5.2 分页管理与显存碎片率

传统的连续显存分配策略需要为每个请求预先分配 `max_seq_len` 长度的连续 KV 空间，这不仅引发严重的内部碎片（已申请未使用的预留尾部），还会在不同长度请求交错释放时造成外部碎片，实际显存有效利用率往往低于 40%。

```bash
# 查看当前 GPU 物理显存总额与基线进程占用
nvidia-smi --query-gpu=index,name,memory.total,memory.used,memory.free --format=csv

# 配置 PyTorch 显存分配器启用可扩展段以抑制外部碎片
export PYTORCH_CUDA_ALLOC_CONF="expandable_segments:True,max_split_size_mb:128"

# 约束 NCCL 通信缓冲大小，防止多卡初始化阶段过量预占显存
export NCCL_BUFFSIZE=8388608
```

引入 PagedAttention 分页机制后，KV Cache 被切分为固定大小（例如每个 Block 存储 16 个 Token）的离散物理块。通过页表映射，外部碎片几乎归零，仅在每个活跃序列的最后一个物理块内存在平均半个 Block 大小的内部尾部浪费，碎片率可被压低至 4% 以内。

当服务进一步开启自动前缀缓存（APC）特性时，不同请求共享的系统提示词物理块会通过引用计数被多序列复用。该机制虽显著降低重复前缀的显存总需求，但空闲物理块可能因进入哈希缓存池而延迟释放，监控体系需区分已分配块与可驱逐缓存块。

## 六、完整显存核算模型与算例演示

### 6.1 假设输入下的算术推导

为完整展示核算方程的应用流程，以下设定一组用于推导演示的假设输入参数，严禁将其视为特定硬件的实测结果。假设部署一个 70B 规模的 GQA 模型，单卡物理显存为 80 GiB，采用 4 卡张量并行（TP=4）。

假设模型结构参数为：`num_hidden_layers = 80`，`hidden_size = 8192`，`num_attention_heads = 64`，`num_key_value_heads = 8`，`head_dim = 128`，总参数量取 70.6 × 10^9。

同时，假设服务目标为同时承载 32 个并发请求，每个请求平均占用上下文长度为 4096 Tokens，Chunked Prefill 上限设为 2048 Tokens。

| 显存拆分项 | BF16 权重方案 (假设推导) | INT4-AWQ 方案 (假设推导) | 计算公式与假设条件说明 |
| --- | --- | --- | --- |
| 单卡权重显存 | 32.88 GiB | 9.21 GiB | 总参数 × 字节系数(2.0 或 0.56) ÷ 4 ÷ 1024^3 |
| 并发 KV Cache | 10.00 GiB | 10.00 GiB | 32 并发 × 4096 长 × 80 层 × 2 KV头 × 128 维 × 2B × 2 ÷ 1024^3 |
| 激活峰值工作区 | 1.35 GiB | 1.35 GiB | 假设分块 2048 Tokens 下的 FFN 与 FP32 Logits 峰值估算 |
| 运行时与图捕获 | 2.40 GiB | 2.40 GiB | 假设包含 CUDA Context、NCCL 缓冲与 CUDA Graph 池 |
| 单卡总需求合计 | 46.63 GiB | 22.96 GiB | 四项直接累加，不含预留安全余量 |

在上述假设推导演示中，BF16 方案下 4 卡即可装入 70B 权重并支持 32 并发；若将目标上下文翻倍或并发扩展到 128，BF16 方案的 KV Cache 将涨至 40 GiB，总需求达 76.6 GiB，逼近 80 GiB 物理极限并极易 OOM，而 INT4-AWQ 方案则能稳定提供充足的 KV 缓冲池。

若需在不更换硬件的前提下进一步提升 BF16 方案的并发上限，可结合上文的假设输入推导两条优化路径：其一为启用 FP8 格式存储 KV Cache，可将 128 并发下的缓存需求从 40 GiB 折半至 20 GiB；其二为将张量并行度扩展至 8 卡，以分摊权重与状态缓存压力。

### 6.2 自动化容量计算脚本

在多模型、多规格 GPU 选型评审阶段，可将上述拆分逻辑封装为可复现的 Python 核算函数，批量输出不同并行度与并发档位下的安全余量。

```python
def estimate_per_gpu_vram_gib(
    params_b: float, weight_bytes: float, tp: int,
    layers: int, kv_heads: int, head_dim: int, kv_bytes: float,
    batch: int, seq_len: int, max_batched_tokens: int,
    vocab_size: int, runtime_gib: float = 2.4,
) -> dict:
    gib = 1024 ** 3
    w_gib = (params_b * 1e9 * weight_bytes / tp) / gib
    kv_per_rank = max(1, kv_heads // tp)
    kv_gib = (2 * layers * kv_per_rank * head_dim * kv_bytes * batch * seq_len) / gib
    act_gib = (max_batched_tokens * vocab_size * 4) / gib + 0.35
    total_gib = w_gib + kv_gib + act_gib + runtime_gib
    return {"weight": round(w_gib, 2), "kv": round(kv_gib, 2), "total": round(total_gib, 2)}
```

脚本中对权重字节数传入 0.56 即可模拟包含分组缩放因子的 INT4 量化方案；激活估算部分结合词表 Logits 的 FP32 缓冲需求与 0.35 GiB 固定中间张量基线，便于快速校核临界容量配置。

## 七、主流部署参数与引擎配置对比

### 7.1 推理引擎显存策略配置

完成理论容量核算后，必须将其精确映射到推理引擎的启动参数中，防止引擎默认预分配比例与系统守护进程或同机多实例发生冲突。以下给出适用于 vLLM 推理服务在 Kubernetes 环境下的资源配额与引擎参数配置模板。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: llm-inference-vllm
spec:
  template:
    spec:
      containers:
        - name: vllm-server
          args:
            - "--model=/models/llama-70b-awq"
            - "--tensor-parallel-size=4"
            - "--quantization=awq_marlin"
            - "--gpu-memory-utilization=0.90"
            - "--max-model-len=8192"
            - "--max-num-batched-tokens=2048"
            - "--enable-chunked-prefill"
            - "--kv-cache-dtype=fp8"
          resources:
            limits:
              nvidia.com/gpu: "4"
```

其中 `--gpu-memory-utilization=0.90` 指令会在模型权重和激活分析完成后，将单卡总显存的 90% 减去已占用基线，全部切分为 PagedAttention 的空闲 KV Block 池，剩下的 10% 则留作运行时与通信不可预见开销的缓冲带。

为了确保多节点调度时底层的 CUDA 与显存分配策略完全一致，容器镜像构建阶段应显式固定环境变量与基础依赖版本。

```dockerfile
FROM nvidia/cuda:12.4.1-runtime-ubuntu22.04

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PYTORCH_CUDA_ALLOC_CONF="expandable_segments:True,max_split_size_mb:128" \
    VLLM_ATTENTION_BACKEND="FLASH_ATTN"

RUN pip install --no-cache-dir vllm==0.6.4

ENTRYPOINT ["python3", "-m", "vllm.entrypoints.openai.api_server"]
```

通过将注意力后端与可扩容分配器写入镜像默认环境，能够避免不同宿主节点因环境差异引发的显存分配行为偏移。

### 7.2 核算记录与监控指标库

在多业务共享 GPU 集群的治理体系中，建议将离线显存核算模型与运行时观测指标入库关联。当实际运行的 KV Cache 水位长期偏离核算模型预测值时，运维系统可及时告警并触发 `max_num_seqs` 参数调优。

```sql
CREATE TABLE llm_vram_capacity_audit (
    id              BIGSERIAL PRIMARY KEY,
    model_name      VARCHAR(128) NOT NULL,
    tp_size         SMALLINT NOT NULL,
    weight_gib      NUMERIC(6, 2) NOT NULL,
    kv_pool_gib     NUMERIC(6, 2) NOT NULL,
    act_peak_gib    NUMERIC(6, 2) NOT NULL,
    runtime_gib     NUMERIC(6, 2) NOT NULL,
    gpu_limit_gib   NUMERIC(6, 2) NOT NULL,
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

SELECT model_name, tp_size,
       (gpu_limit_gib - weight_gib - kv_pool_gib - act_peak_gib - runtime_gib) AS headroom_gib
FROM llm_vram_capacity_audit
WHERE (weight_gib + kv_pool_gib + act_peak_gib + runtime_gib) > gpu_limit_gib * 0.92;
```

该查询语句定期筛选出预测总占用超过物理显存 92% 警戒线的部署条目，作为容量扩容或开启量化压缩的决策依据。

## 八、技术要点总结与上线检查清单

### 8.1 显存核算核心要点回顾

大语言模型推理显存的精确容量规划应当遵循“静态基线定下限，动态并发定上限，余量边界保稳定”的原则，避免依赖单一倍数经验公式估算。

- **权重核算需计入非纯数据开销**：除了参数量与比特宽度的乘积，低比特量化必须加上 6% ～ 12% 的分组缩放因子与零点偏移元数据，并核对词表输出头是否与输入嵌入层共享权重。
- **KV Cache 受注意力机制与 TP 约束**：GQA 架构下需关注 `num_key_value_heads` 与张量并行度 `TP` 的整除关系，防止出现 `TP` 大于 KV 头数时触发的多卡重复缓存。
- **激活值峰值可通过分块策略锁定**：启用 Chunked Prefill 并将 `max_num_batched_tokens` 限制在合理窗口，可将原本随长文本暴涨的激活值与临时 Logits 缓冲收敛至可控区间。
- **运行时环境是不可忽略的固定税**：CUDA 上下文、NCCL 集合通信缓冲及 CUDA Graph 捕获池合计可消耗 2 GB 以上的显存空间，必须从可用物理容量中先行扣除。

### 8.2 生产部署上线检查清单

1. **模型结构核对**：读取目标权重根目录下的 `config.json`，核实层数、隐藏维度、KV 头数及量化配置参数（Bits 与 Group Size）。
2. **并行策略验证**：确认张量并行度 `TP` 能够整除 `num_attention_heads`，并评估 `num_key_value_heads` 切分后是否存在跨卡 KV 复制膨胀。
3. **批处理与长度限幅**：配置 `--max-model-len` 阻断超长畸形请求，并通过 `--max-num-batched-tokens` 与 `--enable-chunked-prefill` 封顶预填充激活峰值。
4. **显存利用率设定**：依据同卡是否部署其他附属服务，将 `--gpu-memory-utilization` 设定在 `0.85 ～ 0.92` 区间，保留足够缓冲应对碎片与 CUDA Graph 内存。
5. **指标告警配置**：接入推理引擎暴露的 `gpu_cache_usage_perc` 与 `num_requests_waiting` 监控指标，验证 KV Cache 池在高负载下的可用余量符合模型预期。
