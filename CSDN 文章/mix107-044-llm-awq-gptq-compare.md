# LLM 权重量化 AWQ 与 GPTQ 对比解析：校准集敏感度与推理吞吐

> 大语言模型在自回归解码阶段高度受限于显存带宽，W4A16（4 位权重、16 位激活）后训练量化（PTQ）是主流降本方案。AWQ 与 GPTQ 分别代表“激活感知通道缩放”与“二阶海森误差补偿”两条路线，在校准集泛化与推理吞吐上差异显著。

## 一、权重量化背景与内存带宽瓶颈

大语言模型推理包含预填充（Prefill）与解码（Decode）两阶段。预填充并行处理全部输入提示词，属于计算受限负载；解码每步仅生成一个新令牌，却需将全部模型权重从高带宽显存（HBM）搬运至片上缓存。

在中小批大小（Batch Size）的在线服务中，GPU 张量核心（Tensor Core）算力利用率偏低，决定单令牌延迟（TPOT）的关键瓶颈是显存带宽与权重搬运体积。

### 1.1 解码阶段的访存受限特征

从屋顶线模型（Roofline Model）看，解码阶段矩阵乘的算术强度近似等于当前并发批大小。当算术强度低于硬件算力带宽比时，降低延迟的直接手段是压缩权重位宽。

将 FP16（每参数 2 字节）压缩为 INT4（每参数 0.5 字节）并保持激活为 FP16/BF16，可将权重体积与单步访存流量缩减至约四分之一。W4A16 既为 KV Cache 腾出显存，又避开了激活值低比特量化引发的精度崩塌。

### 1.2 分组均匀量化数学表达

工业界主流 W4A16 普遍采用分组均匀量化（Group Size 通常为 128 或 64），同组权重共享缩放因子（Scale）与零点（Zero-Point）。非对称 4 位量化的映射公式如下：

- 缩放因子：$s = (\max(W_g) - \min(W_g)) / 15$
- 零点偏移：$z = \text{round}(-\min(W_g) / s)$
- 量化与反量化：$Q_g = \text{clamp}(\text{round}(W_g / s) + z, 0, 15)$，$\hat{W}_g = s \cdot (Q_g - z)$

对称量化将零点固定为常量（无符号表示下为 8），无需逐组存储零点参数，反量化指令更精简，融合内核效率往往更高。

### 1.3 显存占用与带宽推导演示

以下以一组假设输入进行理论推导演示，对比 70B 参数模型在 FP16 与 W4A16 下的单步解码访存下界（仅用于公式推导，非特定硬件实测结果）。

```text
# 假设输入参数（仅用于公式推导演示）
模型参数量 P       = 70B, 有效显存带宽 B = 3.0 TB/s, 分组 G = 128
FP16 权重体积      = 70B * 2 B           = 140.0 GB
W4A16 权重+元数据  = 35.0 GB + 1.37 GB   = 36.37 GB
# Batch=1 单令牌理论访存时间下界（忽略 KV Cache 与调度开销）
FP16 理论下界      = 140.0 / 3000        = 46.67 ms/token
W4A16 理论下界     = 36.37 / 3000        = 12.12 ms/token
```

该推导表明，分组大小 128 的元数据仅增加不足 4% 显存开销，却使单步理论访存下界下降约 74%，并释放超过 100 GB 显存用于提升并发与上下文长度。

## 二、GPTQ 二阶海森误差补偿机制

GPTQ（Accurate Post-Training Quantization for Generative Pre-trained Transformers）源自最优脑量化（OBQ）理论，核心思想是在逐列量化时借助二阶海森（Hessian）矩阵补偿尚未量化的权重，以最小化单层输出重构误差。

### 2.1 从 OBS 到逐层重建目标

给定线性层权重 $W \in \mathbb{R}^{d_{\text{out}} \times d_{\text{in}}}$ 与校准集输入激活 $X \in \mathbb{R}^{d_{\text{in}} \times N}$，逐层重建目标是最小化输出平方误差：

- 优化目标：$\arg\min_{\hat{W}} \| W X - \hat{W} X \|_2^2$
- 对应海森矩阵：$H = 2 X X^T$

当第 $q$ 列量化产生误差 $\delta_q = w_q - \text{quant}(w_q)$ 时，未量化列的最优补偿增量为 $\Delta W = -\frac{\delta_q}{[H^{-1}]_{qq}} H^{-1}_{:, q}$。逐行独立执行贪心 OBQ 复杂度过高，GPTQ 引入了三项关键加速改进。

### 2.2 乔列斯基分解与列块更新

首先，GPTQ 让同一权重矩阵的所有输出行遵循统一列序量化，从而全行共享同一个海森逆矩阵 $H^{-1}$，大幅减少求逆开销。

其次，算法采用延迟批量更新（Lazy Batch Updates），按块大小 $B = 128$ 切分列：块内逐列量化并局部更新，待整块结束后通过单次矩阵乘法（BLAS3）批量更新右侧剩余列，有效提升 GPU 利用率。

第三，为消除连续消元的数值漂移，GPTQ 对海森逆矩阵执行乔列斯基（Cholesky）分解，提前预计算上三角系数以保障数值稳定。

### 2.3 激活重排与阻尼系数作用

部分输入通道存在显著激活离群值，较晚量化会累积过多误差。为此 GPTQ 引入 `desc_act`（又称 `act-order`），按海森对角线降序重排通道，优先量化关键列；同时向对角线加入阻尼项 $\lambda I$（常用 `damp_percent = 0.01`）防止矩阵奇异。

以下 Python 片段展示了 GPTQ 单层列块补偿的最小数值逻辑（演示用途，假设输入为双精度张量）：

```python
import torch

def gptq_step(W, H, bits=4, blk=128):
    # W: [out, in], H = 2 * X @ X.T
    n = W.shape[1]
    H = H + 0.01 * H.diag().mean() * torch.eye(n, device=H.device)
    U = torch.linalg.cholesky(torch.cholesky_inverse(torch.linalg.cholesky(H)), upper=True)
    Q = W.clone()
    for i in range(0, n, blk):
        k = min(i + blk, n)
        Wb, E = Q[:, i:k].clone(), torch.zeros_like(Q[:, i:k])
        for j in range(k - i):
            w = Wb[:, j]
            s = (w.max() - w.min()).clamp_min(1e-8) / (2**bits - 1)
            q = ((w - w.min()) / s).round() * s + w.min()
            e = (w - q) / U[i + j, i + j]
            E[:, j], Q[:, i + j] = e, q
            Wb[:, j:] -= e[:, None] * U[i + j, i + j:k]
        Q[:, k:] -= E @ U[i:k, k:]
    return Q
```

可见 GPTQ 通过改写未量化权重主动“吸收”舍入误差。这种强耦合重构机制在同分布测试集上困惑度很低，但在分布偏移时易暴露过拟合风险。

## 三、AWQ 激活感知通道缩放原理

AWQ（Activation-aware Weight Quantization）摒弃了二阶矩阵求逆与权重回写，转而依据激活幅值分布，通过硬件友好的等价通道缩放保护极少数显著权重。

### 3.1 激活离群值与显著权重分布

大语言模型中各权重对精度的贡献极不均衡，仅保留约 0.1%～1% 的显著权重（Salient Weights）为高精度即可显著遏制 4 位量化导致的困惑度恶化。

筛选显著权重的依据并非权重自身绝对值，而是对应输入激活通道的幅值。高频出现大激活值的通道一旦产生量化舍入误差，会在乘加运算中被成倍放大，进而扰动深层特征表示。

### 3.2 等价通道缩放与误差抑制

直接采用混合精度存储会破坏规整的内存对齐并拖累推理速度。AWQ 对显著通道权重乘以缩放因子 $s > 1$，同时在前置归一化层（RMSNorm/LayerNorm）或前一层投影输出除以相同的 $s$，满足等价恒等式 $(W \cdot s)(s^{-1} \cdot X) = W X$。

引入量化算子后，该通道的相对量化误差变化为：

- 原始通道误差：$|\text{Err}(w \cdot x)| \approx \Delta \cdot |x| \cdot \epsilon$
- 缩放后误差：$|\text{Err}(Q(w \cdot s) \cdot x / s)| \approx \Delta' \cdot \frac{|x|}{s} \cdot \epsilon$

只要放大倍数 $s$ 未导致所在分组的动态范围 $\Delta'$ 同比例扩张，显著通道的量化噪声便近似缩减为原来的 $1/s$。

### 3.3 网格搜索缩放因子的实现

若 $s$ 过大，会抬高同组非显著权重的量化步长。AWQ 将通道缩放向量参数化为平均激活幅值的幂函数 $s = s_X^\alpha$（$\alpha \in [0, 1]$），仅需在 20 个离散网格点上搜索最小化层输出误差的标量 $\alpha^*$。

以下 Python 代码演示了 AWQ 缩放因子网格搜索的核心实现：

```python
import torch

def awq_scale(W: torch.Tensor, X: torch.Tensor, g=128, grid=20):
    # W: [out, in], X: [tokens, in]
    xm = X.abs().mean(0).clamp_min(1e-6)
    ref = X @ W.T
    best_e, best_s = float("inf"), torch.ones_like(xm)
    for k in range(grid + 1):
        s = xm.pow(k / grid)
        s = s / (s.max() * s.min()).sqrt()
        Wg = (W * s[None, :]).view(-1, g)
        mn, mx = Wg.min(1, keepdim=True)[0], Wg.max(1, keepdim=True)[0]
        step = (mx - mn).clamp_min(1e-8) / 15.0
        Wq = (torch.round((Wg - mn) / step) * step + mn).view_as(W)
        err = (ref - (X / s[None, :]) @ Wq.T).pow(2).mean().item()
        if err < best_e:
            best_e, best_s = err, s
    return best_s
```

求得最优缩放向量后，将其乘法折叠入当前权重、除法折叠入前置层。上线推理时模型结构与常规分组 INT4 完全一致，不引入额外运行时缩放开销。

## 四、两类量化算法的数学与工程对比

为清晰把握两条路线在离线压缩与在线推理中的差异，以下先用流程图呈现端到端管线，再从机制、成本与生态维度进行横向对比。

### 4.1 离线量化与推理链路流程

下列 Mermaid 流程图对比了 GPTQ 与 AWQ 从校准采样到在线融合内核执行的完整链路。

```mermaid
flowchart LR
    Calib["校准数据集"] --> Fwd["前向采集激活 X"]
    Fwd --> A["GPTQ 路径"]
    Fwd --> B["AWQ 路径"]
    subgraph GPTQ["GPTQ 离线优化"]
        A --> H["海森求逆与 Cholesky 分解"]
        H --> C["分块量化并回写剩余权重"]
        C --> O["可选 desc_act 重排索引"]
    end
    subgraph AWQ["AWQ 离线优化"]
        B --> S["统计通道均值 s_X"]
        S --> G["网格搜索幂次 alpha"]
        G --> F["缩放系数折叠至前置层"]
    end
    O --> P["INT4 打包落盘"]
    F --> P
    P --> E["vLLM / TensorRT-LLM 融合推理"]
```

二者最终落盘均为分组 INT4 打包权重与 FP16 缩放参数，但离线优化自由度截然不同：GPTQ 允许逐元素修改权重，而 AWQ 将优化严格限制在通道级等价缩放与单标量搜索内。

### 4.2 核心机制与工程维度对比

下表汇总了 GPTQ 与 AWQ 在算法机制、离线构建成本、推理约束及生态支持上的主要差异。

| 对比维度 | GPTQ（二阶海森误差补偿） | AWQ（激活感知通道缩放） |
| --- | --- | --- |
| 优化机制 | 基于 $H = 2XX^T$ 逆矩阵迭代回写未量化权重抵消误差 | 按通道激活均值搜索等价缩放因子，保护约 1% 显著通道 |
| 权重改动 | 逐元素改写权重矩阵，优化自由度极高 | 仅等价缩放与局部裁剪，保持权重原始几何结构 |
| 离线耗时 | 较长，涉及大规模求逆、乔列斯基分解与分块更新 | 较短，仅需激活统计与 20 步网格搜索 |
| 校准过拟合 | 相对较高，样本少或跨领域偏移时精度退化较明显 | 显著更低，激活离群通道具有较强跨领域稳定性 |
| 索引开销 | 开启 `desc_act=True` 需维护 `g_idx`，拖累部分内核 | 无重排索引，内存访问连续规整，利于内核融合 |
| 主流生态 | GPTQModel、AutoGPTQ、ExLlamaV2、vLLM | AutoAWQ、LLM Compressor、vLLM、TensorRT-LLM |

### 4.3 对称与非对称量化取舍

GPTQ 与 AWQ 均可配置对称（`sym=True`）或非对称（`sym=False`）量化。非对称模式增加 4 位零点参数（`qzeros`），能更贴合偏斜权重分布，在低位宽或小分组下略有精度优势。

从 GPU 内核指令效率看，对称量化省去零点读取与减法指令，更契合 Marlin 等高速内核的寄存器位运算反量化流水线。对于 7B～70B 主流模型，对称量化配 `group_size=128` 往往在极小精度损失下取得更佳吞吐。

## 五、校准集分布偏移与过拟合敏感度

后训练量化通常依赖 64～256 条校准样本估计输入分布。当线上流量涵盖多语言、代码生成、工具调用或指令对话时，校准集与真实请求的分布偏移会直接考验量化模型的泛化能力。

### 5.1 权重更新带来的过拟合风险

GPTQ 直接最小化校准集上的层输出误差 $\| W X_{\text{cal}} - \hat{W} X_{\text{cal}} \|_2^2$ 并改写未量化权重，实质等同于在极小样本上对每层执行无正则化二阶微调。

若校准集仅取单一英文百科语料，GPTQ 生成的补偿项会高度绑定该语料的协方差结构。上线处理中文对话、代码库或结构化 JSON 输出时，激活协方差发生偏移，原有补偿项可能与新激活同向叠加，诱发困惑度上升或输出复读。

AWQ 不利用校准集拟合新权重，仅提取每通道的平均激活幅值。大语言模型的激活离群通道具有架构内生性，跨语言与任务高度重合，因此 AWQ 对校准集分布偏移的敏感度显著更低。

### 5.2 校准样本规模与领域覆盖

下表从跨领域偏移、样本规模、序列长度与对话模板四个维度，对比两类算法的校准敏感度与工程缓解策略。

| 校准敏感维度 | GPTQ 表现特征 | AWQ 表现特征 | 工程缓解措施 |
| --- | --- | --- | --- |
| 跨领域偏移（百科→代码/中文） | 误差补偿易过拟合源域协方差，目标域退化较显著 | 离群通道跨领域高度一致，目标域精度衰减较小 | 按线上流量配比构造多领域混合校准集 |
| 样本数偏少（如 < 32 条） | 海森矩阵易秩亏，依赖阻尼项稳定求逆，波动大 | 通道均值收敛快，较少样本即可识别显著通道 | GPTQ 建议 128～256 条，AWQ 建议 64～128 条 |
| 序列长度过短（如 < 512） | 长程注意力激活覆盖不足，长文本表现受影响 | 位置敏感度低，但仍需覆盖中等上下文长度 | 校准序列长度保持 1024～2048 令牌 |
| 对话微调模板（ChatML） | 缺少真实模板时特殊控制符激活统计易缺失 | 扰动较小，但带模板校准仍更稳妥 | 使用 `apply_chat_template` 拼接真实多轮样本 |

### 5.3 校准敏感度验证脚本构造

离线验收应采用多域混采校准集，并与单域校准对照组一同在代码、中文问答和指令遵循验证集上评估困惑度增量（$\Delta \text{PPL}$）。以下 Python 脚本演示多领域分层校准采样构造方式：

```python
from datasets import load_dataset

def build_calib(tok, n=128, max_chars=8192):
    # 假设配比：通用 40% + 代码 30% + 对话 30%
    specs = [
        ("wikitext", "wikitext-2-raw-v1", "train", int(n * 0.4), "text"),
        ("code_search_net", "python", "train", int(n * 0.3), "whole_func_string"),
        ("HuggingFaceH4/ultrachat_200k", None, "train_sft", int(n * 0.3), "messages"),
    ]
    out = []
    for ds_name, cfg, sp, k, col in specs:
        cnt = 0
        for r in load_dataset(ds_name, cfg, split=sp, streaming=True):
            t = tok.apply_chat_template(r[col], tokenize=False) if col == "messages" else str(r[col])
            if len(tok.encode(t)) >= 256:
                out.append(t[:max_chars]); cnt += 1
            if cnt >= k: break
    return out
```

通过固定随机种子与多域验证集对比，可在上线前量化评估目标模型在 GPTQ 与 AWQ 下的跨领域精度边界。

## 六、推理内核实现与硬件吞吐边界

算法精度优势最终必须通过底层 CUDA 内核转化为吞吐（Tokens/s）与尾延迟（P99 TPOT）收益。位打包格式、重排索引及内核流水线设计往往比算法本身对吞吐的影响更直接。

### 6.1 解包融合与张量核心利用率

早期两阶段反量化需将解压后的 FP16 权重写回显存再调用 cuBLAS，未减少全局访存流量。现代高性能内核（Marlin、AWQ-GEMM/GEMV、ExLlamaV2）均采用融合反量化：在寄存器内通过位操作将 INT4 权重即时转为 FP16/BF16，直接送入 Tensor Core 执行乘加指令。

若 GPTQ 开启 `desc_act=True`，输入通道顺序被打乱，推理时须借助 `g_idx` 进行非连续缩放查找或预先重排激活张量，不仅增加延迟，还会导致部分不支持重排分支的高速内核无法触发。

### 6.2 不同批大小下的吞吐拐点

W4A16 并非在全并发区间均优于 FP16 或 FP8，随着批大小上升，负载会从访存受限过渡至计算受限：

- **小批大小（Batch 1～16）**：受限于权重读取带宽。W4A16 削减近四分之三权重访存量，单步解码延迟大幅降低，GEMV 类内核在极小批下优势显著。
- **中等批大小（Batch 16～128）**：需切换至流水线化分块 GEMM 内核（如 Marlin），反量化指令能否被异步显存预取掩盖决定了吞吐上限。
- **超大批与长预填充（Prefill）**：算术强度远超硬件拐点，进入计算受限区。W4A16 仍走 FP16 算力单元且额外承担寄存器解包开销，吞吐可能略低于原生 FP16，明显弱于硬件原生 W8A8（FP8/INT8）。

### 6.3 推理内核与硬件适配对比

下表汇总主流 W4A16 推理内核对 AWQ 与 GPTQ 权重的适配特性及硬件要求。

| 推理内核 / 引擎 | 适配量化格式 | 优势批大小区间 | `desc_act` 影响 | 硬件架构与特点 |
| --- | --- | --- | --- | --- |
| Marlin（vLLM 内置） | GPTQ、AWQ（重排后） | 中小批至高并发（1～128+） | 无重排最优；开启重排需额外激活置换 | 需 Ampere（SM80+），异步拷贝与指令重排逼近双屋顶 |
| AWQ-GEMM | AWQ 专属布局 | 中批大小（8～64） | 不涉及（AWQ 无重排索引） | 兼容 Turing（SM75+），高并发下弱于 Marlin |
| AWQ-GEMV | AWQ 向量布局 | 极小批（1～4） | 不涉及 | 针对低延迟单流优化，批大小增大后吞吐衰减快 |
| ExLlamaV2 | GPTQ（支持混合位宽） | 单卡中小批（1～32） | 原生优化 `desc_act` 查找 | 消费级单机部署表现佳，支持动态位宽分配 |
| TensorRT-LLM | AWQ、GPTQ（引擎构建） | 全区间（连续批处理） | 建议关闭以匹配最优融合路径 | 编译期锁定分块策略，生产吞吐稳定 |

推理引擎启动时依据 `quantize_config.json` 自动路由内核。以下 JSON 展示可稳定触发 vLLM Marlin 加速的典型配置字段：

```json
{
  "awq_marlin": {
    "quant_method": "awq", "bits": 4, "group_size": 128,
    "zero_point": true, "version": "gemm"
  },
  "gptq_marlin": {
    "quant_method": "gptq", "bits": 4, "group_size": 128,
    "sym": true, "desc_act": false, "checkpoint_format": "gptq"
  }
}
```

对于 GPTQ 权重，需重点核验 `sym: true` 与 `desc_act: false`；若确需开启 `desc_act: true`，必须在目标版本推理引擎中验证是否仍命中高速融合分支，避免静默回退至慢速内核。

## 七、离线量化流程与服务部署实践

将预训练或微调模型转化为可上线的 W4A16 服务，需标准化打通离线导出、基准压测与容器编排三个关键环节。

### 7.1 离线量化导出关键参数

不论采用 `AutoAWQ`、`llm-compressor` 还是 `GPTQModel`，均应显式固定 `group_size`、对称性开关并跳过输出词表头 `lm_head`。以下 Python 骨架演示标准 AWQ 离线导出流程（需安装对应版本 `autoawq` 与 `transformers`）：

```python
from awq import AutoAWQForCausalLM
from transformers import AutoTokenizer

src, dst = "/models/Qwen2.5-14B-Instruct", "/models/Qwen2.5-14B-AWQ"
qcfg = {"zero_point": True, "q_group_size": 128, "w_bit": 4, "version": "GEMM"}

tok = AutoTokenizer.from_pretrained(src, trust_remote_code=True)
model = AutoAWQForCausalLM.from_pretrained(src, low_cpu_mem_usage=True)
# calib_data 来自前文多域采样函数 build_calib
model.quantize(tok, quant_config=qcfg, calib_data=calib_data)
model.save_quantized(dst)
tok.save_pretrained(dst)
```

执行 GPTQ 离线量化时，优先以 `sym=True, desc_act=False, group_size=128` 建立基线；仅当多域验证精度不达标时，再依次评估 `group_size=64` 或开启 `desc_act=True`。

### 7.2 推理服务启动与压测脚本

量化导出后，应在同一宿主机固定上下文长度与显存占比，分别挂载 AWQ-Marlin 与 GPTQ-Marlin 服务采集 TTFT、TPOT 与总吞吐。以下 Bash 命令提供可复现的部署与压测参考（并发与长度参数均为示例输入）：

```bash
# 启动 vLLM AWQ-Marlin 服务
python -m vllm.entrypoints.openai.api_server \
  --model /models/Qwen2.5-14B-AWQ --quantization awq_marlin \
  --dtype half --gpu-memory-utilization 0.90 --max-model-len 8192 --port 8000

# 阶梯请求速率压测（建议依次测试 rate=1,4,8,16）
python benchmarks/benchmark_serving.py --backend vllm \
  --model /models/Qwen2.5-14B-AWQ --dataset-name random \
  --random-input-len 1024 --random-output-len 256 \
  --num-prompts 200 --request-rate 8 --port 8000
```

压测对比期间须确保 FP16、AWQ 与 GPTQ 对照组使用相同的随机种子与输入输出分布，以便准确绘制不同并发下的延迟-吞吐曲线并定位算力拐点。

### 7.3 容器化资源编排配置参考

在 Kubernetes 集群上线量化服务时，需为启动阶段的权重重排预留充足的就绪探针延迟，并合理限制 GPU 与主机内存配额。以下 YAML 提供最小可用部署模板：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: llm-w4a16-serving
spec:
  replicas: 1
  selector:
    matchLabels: {app: llm-w4a16}
  template:
    metadata:
      labels: {app: llm-w4a16}
    spec:
      containers:
        - name: vllm
          image: vllm/vllm-openai:v0.6.4
          args: ["--model", "/models/target-awq", "--quantization", "awq_marlin", "--max-model-len", "8192"]
          ports: [{containerPort: 8000}]
          resources:
            limits: {"nvidia.com/gpu": "1", memory: "32Gi"}
          readinessProbe:
            httpGet: {path: /health, port: 8000}
            initialDelaySeconds: 45
            periodSeconds: 10
```

采用多卡张量并行（如 `--tensor-parallel-size 2` 或 `4`）时，需提前核验线性层列维度除以并行度后能否被 `group_size` 整除，防止切分不对齐引发启动断言异常。

## 八、生产选型要点与上线检查清单

综合算法原理、校准集敏感度与内核吞吐边界，AWQ 与 GPTQ 各自对应明确的工程适用区间。

### 8.1 典型业务场景选型建议

生产选型可遵循以下客观技术准则：

- **优先采用 AWQ**：业务涵盖多语言、代码、工具调用或开放域对话；缺少充分同分布校准语料；微调迭代频繁需缩短离线量化耗时；期望稳定命中 `awq_marlin` 或 TensorRT-LLM 高速内核。
- **优先采用 GPTQ**：垂直领域封闭且具备高质量同分布校准集；需尝试 3-bit 极限压缩；或面向依赖 ExLlamaV2 混合位宽能力的单机本地部署。
- **谨慎使用 W4A16**：负载以超长输入预填充或超高并发批处理为主且具备 Hopper/Ada 架构 GPU 时，应将原生 FP8（W8A8）纳入基线对比，避免计算受限区的反量化指令拖累吞吐。

### 8.2 量化模型上线检查清单

正式切流前，建议逐项核验下表中的六类核心检查项：

| 检查类别 | 验收检查项 | 核验标准与做法 | 潜在风险 |
| --- | --- | --- | --- |
| 精度基线 | 多域任务与困惑度回归 | 覆盖通用、中文、代码与 JSON 输出，对比 FP16 基线退化幅度 | 单一英文 PPL 掩盖业务指令失效 |
| 校准合规 | 领域配比与模板一致 | 对话模型套用真实 `chat_template`，长度覆盖 1024～2048 | 控制符统计偏差诱发输出复读 |
| 内核路由 | 引擎启动日志核验 | 确认命中 `Marlin` / `ExLlamaV2` 融合内核，未静默回退 | 回退慢速实现导致吞吐低于 FP16 |
| 并行对齐 | 分片维度与分组整除 | 校验线性层维度 / TP 度可被 `group_size` 整除并完成冒烟 | 多卡切分启动报错或跨卡异常 |
| 吞吐拐点 | 阶梯并发延迟压测 | 采集多并发下 P50/P99 的 TTFT 与 TPOT，识别计算拐点 | 仅看单并发速度忽略高并发抖动 |
| 显存冗余 | 峰值 KV Cache 预算 | 按峰值并发与 `max-model-len` 预留显存水位防抢占与 OOM | 长请求突增打满权重腾出的显存 |

遵循“多域混合校准—全量精度回归—融合内核确认—阶梯并发压测”的闭环验证流程，可在保障业务质量的前提下稳定兑现 W4A16 权重量化的显存与吞吐收益。
