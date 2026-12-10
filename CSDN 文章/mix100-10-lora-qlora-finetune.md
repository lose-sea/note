# LoRA 与 QLoRA 微调实战：原理拆解、数据集构建与显存优化指南

> 绝大多数大模型微调效果不及预期，根源不在算力不足，而在于把微调当成“外挂知识库”、在脏数据上盲目堆 Epoch，或忽略了 NF4 量化与 LoRA 缩放系数的联动机制。本文从工程落地视角出发，系统拆解微调与 RAG 的选型边界、LoRA/QLoRA 底层原理、高信噪比数据集流水线、核心超参调优，以及一套可直接复用的训练、合并与上线核验方案。

---

## 一、微调、RAG 与提示词的边界

拿到业务需求后，最常见的错误是跳过方案论证直接启动训练。在生产中，提示词工程（Prompt Engineering）、检索增强生成（RAG）和参数微调（Fine-Tuning）解决的是完全不同维度的问题，误用不仅拉高算力与维护成本，还会诱发灾难性遗忘。

### 1.1 三种技术路线的本质差异

从模型内部状态看，提示词是在**上下文窗口**内临时引导注意力分布，不改变任何权重；RAG 是在推理前端挂载**非参数化外部记忆**，将动态事实实时注入输入；而微调通过梯度下降修改或增量叠加**参数化权重**，重塑特定任务模式、输出格式与领域表达的条件概率分布。

简言之，RAG 解决“模型不知道什么”的**知识补充问题**，微调解决“模型不会怎么说、怎么按规矩做”的**行为对齐问题**。试图通过 SFT 向 7B 模型硬塞每日更新的规章或价格表，不仅训练赶不上变更，还会因记忆容量有限产生严重幻觉；相反，若要求模型稳定输出嵌套 JSON、遵循医疗问诊话术，或把长 CoT 能力蒸馏到小尺寸私有模型上，仅靠提示词往往在边界输入下频繁破防，此时微调才是正途。

### 1.2 微调与 RAG 的选型矩阵

架构评审建议对照下表五个核心维度定量评估：

| 评估维度 | Prompt Engineering | RAG（检索增强生成） | LoRA / QLoRA 微调 | 混合路线（RAG + 微调） |
| :--- | :--- | :--- | :--- | :--- |
| **核心目标** | 原型验证、简单格式约束 | 实时事实问答、私有文档溯源 | 固定风格、复杂指令、术语内化 | 既要实时溯源，又要严苛格式 |
| **更新成本** | 零成本，改文本即生效 | 低成本，增量更新向量库 | 高成本，需重洗数据并重训 | 中等，知识走索引、行为低频迭代 |
| **推理延迟** | 随提示词变长增加首字延迟 | 增加检索重排耗时（50–300ms） | 合并后**零额外延迟**，可缩提示词 | 检索开销 + 短提示词节省 Token |
| **格式稳定性** | 复杂 Schema 易格式漂移 | 受召回噪声干扰，稳定性中等 | 极高，DSL/JSON 错误率可压至 <1% | 极高，微调管格式与拒答，RAG 管事实 |
| **数据门槛** | 3–5 条 Few-Shot 示例 | 完成文档切片与元数据治理 | 至少 500–2,000 条高质量样本 | 需同时具备文档库与检索上下文样本 |

在企业知识库中，“RAG + 微调”尤为实用：用“Query + 含噪声检索片段 -> 带 `[1][2]` 引用与无答案拒答”的样本做轻量 LoRA，既能抗检索干扰，又能稳住输出格式。

### 1.3 不适合微调的典型反模式

三类场景在立项阶段应一票否决纯微调：第一，**强时效与精确数值查询**（如库存、实时汇率），参数记忆本质是概率压缩，无法保证数字 100% 不漂移；第二，**数据极度匮乏且高度同质**（几十条拼凑问答），训练几个 Epoch 即退化为复读机；第三，**指望微调突破基座逻辑上限**，若 7B 基座本身无法理解多表 SQL 关联，靠几千条 SFT 无法凭空教出推理能力，必须升级基座或拆解工作流。

---

## 二、LoRA 低秩适配的核心数学原理

全量微调（Full Fine-Tuning）需同步维护所有权重、梯度与 AdamW 优化器状态，7B 模型在混合精度下会吞噬超过 110GB 显存。2021 年微软提出的 LoRA（Low-Rank Adaptation）通过矩阵分解，在不改变推理架构的前提下将可训练参数压缩上千倍。

### 2.1 本征低秩假设与旁路矩阵

LoRA 基于**本征维度（Intrinsic Dimension）**假说：大模型虽身处高维空间，但适配下游任务时，权重更新量 $\Delta W$ 的有效信息集中在极低维子空间内，具有很低的“内禀秩”。据此，LoRA **完全冻结**原始权重 $W_0 \in \mathbb{R}^{d \times k}$，并联一条由低秩矩阵 $B$ 与 $A$ 构成的可训练旁路：

$$h = W_0 x + \Delta W x = W_0 x + \frac{\alpha}{r} B A x$$

其中 $A \in \mathbb{R}^{r \times k}$、$B \in \mathbb{R}^{d \times r}$，且 $r \ll \min(d, k)$。以 4096 维隐藏层投影矩阵为例，原权重约 1,677 万参数；取 $r = 16$ 时，$A$ 和 $B$ 总量仅为 $4096 \times 16 \times 2 \approx 13.1$ 万，**降至原来的 0.78%**。上线部署时，利用线性分配律将旁路直接加回原权重：

$$W_{\text{merged}} = W_0 + \frac{\alpha}{r} B A$$

合并后模型结构与计算量与原基座**完全一致**，彻底消除推理延迟惩罚。

### 2.2 缩放系数与初始化策略

初始化与缩放系数 $\frac{\alpha}{r}$ 是训练稳定的核心：矩阵 $A$ 采用高斯（或 Kaiming）随机初始化，矩阵 $B$ 全零初始化，确保第 0 步 $\Delta W = BA = 0$，避免随机噪声在起点破坏预训练表征。同时，引入缩放因子 $\frac{\alpha}{r}$（`lora_alpha / r`）能在调整 $r$ 做消融实验时归一化旁路输出方差，避免频繁重搜学习率。工程上通常将 `lora_alpha` 设为 `r` 的 1 到 2 倍（如 `r=16, lora_alpha=32`）。

### 2.3 目标线性层模块的选择

早期仅挂载 `q_proj`、`v_proj` 的做法会限制模型容量。大量消融证明，针对 LLaMA、Qwen、Mistral 等架构，直接覆盖全部 7 个线性投影层效果最优：注意力模块选 `q_proj`、`k_proj`、`v_proj`、`o_proj`，前馈网络（MLP）选 `gate_proj`、`up_proj`、`down_proj`（部分框架简写为 `"all-linear"`）。此时可训练参数仍低于总量的 1%–2%，但损失下降更稳、基准得分显著高于仅训 Attention。除非扩充新语种词表（需配合 `modules_to_save`），否则不要将 `embed_tokens` 和 `lm_head` 纳入微调。

---

## 三、QLoRA 显存压缩与量化机制

标准 LoRA 仍需以 BF16 加载冻结基座，32B/70B 模型依然需要 64GB–140GB 显存。2023 年提出的 QLoRA 通过三项协同创新，在不损失 16-bit 微调精度的前提下，将 7B/14B 训练门槛压至消费级显卡，65B/70B 压至单卡 48GB。

### 3.1 NF4 分位数量化原理

传统 INT4/FP4 采用均匀步长或固定指数位划分，而预训练神经网络权重高度集中在 0 附近的钟形正态分布内，均匀桶会导致 0 附近稠密权重大量碰撞、两端稀有区间浪费比特。**NF4（4-bit NormalFloat）** 是面向正态分布的信息论最优**分位数量化**：先按小块（Blocksize = 64）除以最大绝对值归一化到 $[-1, 1]$，再依据标准正态分布 $N(0, 1)$ 的累积分布逆函数算出 16 个不等距锚点，使每个量化桶落入的权重数量在统计期望上**完全相等**，并保留精确零点 `0`。换句话说，NF4 把有限的 4 比特编码预算优先分配给了权重最密集的中心区域，大幅降低了核心参数的量化重构误差。

在计算流向上，QLoRA 分离**存储精度与计算精度**：冻结权重以 4-bit NF4 驻留显存，前向或反向执行到对应层时，CUDA 算子在片上实时反量化为 BF16 参与矩阵乘，随即释放临时缓存。梯度仅回传至 BF16 精度的 LoRA 旁路，彻底避开 4-bit 权重更新的梯度截断问题。实际部署训练时，如果显卡为 Ampere 及以上架构，务必将计算精度设为 BF16 而非 FP16，因为前者拥有与 FP32 相同的指数位宽，能够有效避免长文本反量化叠加后出现数值上溢。

### 3.2 双重量化与分页优化器

- **双重量化（Double Quantization）**：NF4 按每 64 个权重存一个 FP32 缩放因子，平均每个权重仍占 $32 / 64 = 0.5$ bit 额外开销。双重量化对缩放因子再执行一次 8-bit 块级量化（Blocksize = 256），把额外开销压至 $8 / 64 + 32 / (64 \times 256) \approx 0.127$ bit，在 65B 模型上直接省下约 3GB 显存。
- **分页优化器（Paged Optimizers）**：依托 NVIDIA Unified Memory，当超长序列触发激活显存尖峰时，自动将部分 AdamW 优化器状态页换出到主机内存（CPU RAM），波峰过后再按需换回 GPU。注意必须同步开启 Gradient Checkpointing，否则激活张量本身会提前 OOM。

### 3.3 主流模型显存账本对比

基于 `max_seq_length=2048`、`micro_batch_size=1`、`r=16` 并开启 Gradient Checkpointing 的实测对比：

| 模型规模 | 全量微调（BF16 + AdamW） | 标准 LoRA（BF16 基座） | QLoRA（NF4 + 双重量化 + 分页） | 推荐单卡配置 |
| :--- | :--- | :--- | :--- | :--- |
| **7B / 8B** | 约 115–130 GB | 约 20–24 GB | **约 8–10 GB** | RTX 3090/4090 (24GB) 或 16GB 卡 |
| **14B** | 约 230–260 GB | 约 36–42 GB | **约 13–16 GB** | RTX 4090 (24GB) 充裕跑满长序列 |
| **32B** | 约 520+ GB | 约 76–85 GB | **约 24–28 GB** | A100/A800 (40GB/80GB) 或 L40S |
| **70B / 72B** | 约 1,100+ GB | 约 155–175 GB | **约 44–48 GB** | 单卡 A6000/L40S (48GB) 或 A100-80G |

24GB 显卡跑 14B QLoRA 是性价比极高的甜点区间；若序列长度拉到 4096–8192，激活显存成倍增长，需预留至少 10GB 余量并开启 FlashAttention-2。需要额外留意的是，分词器词表大小同样影响峰值显存：例如部分多语种大词表模型（词表超过 15 万）在计算交叉熵损失时会瞬时分配巨型 Logits 张量，此时应配合支持分块交叉熵（Chunked Cross-Entropy）或开启 Liger Kernel 来压低输出层显存尖峰。

---

## 四、高质量微调数据集的工程构建

LIMA 论文证实，1,000 条结构规范、逻辑自洽的高质量样本效果远胜 50,000 条噪声数据。数据工程直接决定微调上限。

### 4.1 指令格式与对话模板对齐

最隐蔽的致命 Bug 是**对话模板（Chat Template）错位**。各开源基座（如 Qwen2.5 的 ChatML `<|im_start|>...<|im_end|>`，LLaMA-3 的 `<|begin_of_text|>...<|eot_id|>`）均有专属控制符。数据应统一存为标准 `messages` 列表（`system / user / assistant`）并调用 `tokenizer.apply_chat_template()`，严禁手动拼接字符串。同时严守两条 Label Masking 铁律：第一，**只对 `assistant` 回复计算损失**，`system` 和 `user` token label 置为 `-100`，防止模型学会自问自答；第二，**结束符（EOS）必须参与损失计算**，否则模型失去停机意识，一直生成到截断上限。

### 4.2 数据清洗与语义去重流水线

原始日志或合成数据进训前应过四道清洗流水线：1）**规则硬过滤**：校验非空、清理 HTML 残留与控制字符，对 JSON/SQL 目标跑解析器剔除语法坏样本，过滤过短敷衍回复与超长异常样本；2）**拒绝模板清洗**：剔除包含“作为人工智能助手，我无法回答……”的泛用拒答废话，避免线上装傻拒答；3）**近似语义去重**：先用 MinHash LSH 去字面重复，再用句向量（如 `bge-small-zh`）按余弦相似度 `> 0.92` 聚类去重，消除局部梯度偏置；4）**隐私擦除**：正则与 NER 脱敏手机号、身份证与内部密钥，防训练记忆泄露。

### 4.3 混合配比与灾难性遗忘预防

只喂单一领域工单数据常引发**灾难性遗忘**：任务指标涨了，通用推理与基础问答却大幅滑坡。标准解法是**多源混合配比**：**核心业务数据占 60%–75%**（覆盖主流程、异常边界、多轮追问与合理拒答），**通用指令与推理锚点数据占 25%–40%**（从高质量开源通用集中抽样逻辑、代码与百科样本作为梯度压舱石）。此外，对同一任务的 System Prompt 应准备 5–10 套等价表述随机采样，避免模型对固定前缀形成机械条件反射。

### 4.4 训练集与验证集的科学划分

切忌全量随机切分（`random_split`）。当存在同一文档多切片或同题改写变体时，随机切分会把相似样本同时分进训练集与验证集，制造**数据泄露**假象。正确做法是按**文档源、会话 ID 或语义簇做分组隔离（Group Split）**，保留 5%–10%（至少 150–300 条）覆盖全子任务的样本作为固定验证集，持久化留作后续实验公平对比基准。此外，若业务包含多轮对话，建议把每一轮的历史上下文连同当前回复完整打包为一条样本并单独掩码前序轮次，避免模型只在单轮问答上表现良好、一到三轮以上追问就丢失上下文约束。

---

## 五、核心超参数配置与显存调优

QLoRA 对超参数组合比全量微调更敏感，多数“不收敛”或“输出乱码”只需调整几个关键旋钮即可解决。

### 5.1 秩大小与缩放系数配比

| 秩大小 `r` | `lora_alpha` 建议 | 适用场景 | 经验说明 |
| :--- | :--- | :--- | :--- |
| **`8`** | `16` | 简单分类、固定格式抽取、语气微调 | 参数极少，抗过拟合强，复杂任务容量偏紧 |
| **`16` / `32`** | `32` / `64` | **绝大多数业务 SFT 首选甜点** | 兼顾多意图指令遵循、RAG 忠实度与术语适配 |
| **`64` / `128`** | `64` / `128` | 代码专精、多语种迁移、大批量风格重塑 | 需数万条高质量数据支撑，小数据集易过拟合 |

盲目将 `r` 设到 256 不仅吃显存，还会削弱低秩正则化效果；当 `r >= 64` 时建议把 `lora_alpha` 设为与 `r` 相等（缩放比 `1.0`）以防初期梯度震荡。小数据集（< 3,000 条）可设置 `lora_dropout=0.05` 增强正则化。

### 5.2 学习率调度与预热策略

LoRA 可训练参数少，学习率需比全量微调高一个量级：7B–14B 模型在 QLoRA 下推荐 **`1e-4` ~ `2e-4`**，32B/70B 下调至 **`5e-5` ~ `1e-4`**；若前 50 步 Loss 剧烈震荡或报 `NaN`，立即减半。调度器统一用 `cosine`（余弦退火），配合 `warmup_ratio=0.05` 与 `max_grad_norm=0.3` 梯度裁剪，保护随机初始化的 $A$ 矩阵与刚起步的 AdamW 动量。训练轮数通常 **`2 ~ 3` Epoch** 即可，样本超过 2 万条时 1–2 个 Epoch 往往已达最优泛化点。

### 5.3 序列长度与梯度累积折中

全局有效批大小等于 `micro_batch_size × gradient_accumulation_steps × num_gpus`，SFT 阶段建议控制在 **16 到 64** 之间。单卡跑 `per_device_train_batch_size=2` 时，配 `gradient_accumulation_steps=16` 即得 32 有效批大小。`max_seq_length` 应按训练集 Token 长度的 **P99 分位数**设定（如 2048），而非盲目开 8192；搭配 FlashAttention-2 与序列打包（Packing），既可把注意力显存从 $O(N^2)$ 压至 $O(N)$，又能消除 Padding 空转。

---

## 六、QLoRA 训练与权重合并实战

下面通过精简架构图与 `PEFT + bitsandbytes + TRL` 实战脚本，展示从量化训练到无损合并的完整链路。

### 6.1 整体架构与数据流图解

```text
Input X (BF16)
  |--[Frozen W0: 4-bit NF4 + Double Quant]
  |     `-->(片上反量化->BF16)--> W0_bf16 @ X
  |                                    \
  `--[LoRA A(BF16)]-->[LoRA B(BF16)]*(alpha/r)
                                        \
                                      (+)--> Y
[显存保护] Gradient Checkpointing + Paged AdamW
```

### 6.2 QLoRA 训练核心代码

以下脚本针对单卡 24GB 显存（以 Qwen2.5-7B-Instruct 为例），开启 NF4 双重量化、全线性层挂载与 BF16 混合精度：

```python
import torch
from datasets import load_dataset
from transformers import AutoModelForCausalLM, AutoTokenizer, BitsAndBytesConfig
from peft import LoraConfig, prepare_model_for_kbit_training
from trl import SFTConfig, SFTTrainer

MODEL = "Qwen/Qwen2.5-7B-Instruct"
bnb = BitsAndBytesConfig(
    load_in_4bit=True, bnb_4bit_quant_type="nf4",
    bnb_4bit_use_double_quant=True, bnb_4bit_compute_dtype=torch.bfloat16,
)
tok = AutoTokenizer.from_pretrained(MODEL, use_fast=True)
model = AutoModelForCausalLM.from_pretrained(
    MODEL, quantization_config=bnb, device_map="auto",
    torch_dtype=torch.bfloat16, attn_implementation="flash_attention_2",
)
model = prepare_model_for_kbit_training(model, use_gradient_checkpointing=True)
lora = LoraConfig(
    r=16, lora_alpha=32, lora_dropout=0.05, bias="none", task_type="CAUSAL_LM",
    target_modules=["q_proj", "k_proj", "v_proj", "o_proj", "gate_proj", "up_proj", "down_proj"],
)
ds = load_dataset("json", data_files={"train": "train.jsonl", "eval": "eval.jsonl"})
args = SFTConfig(
    output_dir="./out/qwen-qlora", max_seq_length=2048,
    per_device_train_batch_size=2, gradient_accumulation_steps=16,
    learning_rate=1.5e-4, lr_scheduler_type="cosine", warmup_ratio=0.05,
    num_train_epochs=3, bf16=True, optim="paged_adamw_8bit", max_grad_norm=0.3,
    logging_steps=10, eval_strategy="steps", eval_steps=50,
    save_strategy="steps", save_steps=50, save_total_limit=3, load_best_model_at_end=True,
)
trainer = SFTTrainer(
    model=model, args=args, train_dataset=ds["train"], eval_dataset=ds["eval"],
    processing_class=tok, peft_config=lora,
)
trainer.train()
trainer.save_model("./out/qwen-qlora/adapter")
```

偏好零代码配置的团队可使用 **LLaMA-Factory** 或 **ms-swift**，通过 YAML 固化 `quantization_bit: 4` 与 `lora_target: all` 即可直接调度。注意若使用 `messages` 列，新版 `TRL` 会自动应用 `chat_template` 并遮蔽非 Assistant 损失，旧版本则需显式配置 `DataCollatorForCompletionOnlyLM`。

### 6.3 权重合并与量化导出实现

严禁在训练态 4-bit 模型对象上直接调用 `merge_and_unload()`，否则会引发精度坍塌且无法被推理引擎加载。**必须以未量化的 BF16 重载原始基座，再合并 Adapter**：

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer
from peft import PeftModel

BASE, ADAPTER, OUT = "Qwen/Qwen2.5-7B-Instruct", "./out/qwen-qlora/adapter", "./out/merged-bf16"
tok = AutoTokenizer.from_pretrained(BASE)
base = AutoModelForCausalLM.from_pretrained(BASE, torch_dtype=torch.bfloat16, device_map="cpu")
merged = PeftModel.from_pretrained(base, ADAPTER).merge_and_unload()
merged.save_pretrained(OUT, safe_serialization=True, max_shard_size="4GB")
tok.save_pretrained(OUT)
```

导出完整 BF16 权重后，若线上显存受限，可基于该合并模型再做一次 **AWQ / GPTQ 4-bit 校准量化**后交由 vLLM 部署，“QLoRA 训练 -> BF16 合并 -> AWQ 部署”的精度远优于训练态量化直出。

---

## 七、效果评估与过拟合诊断方法

Train Loss 降至 0.2 并不代表业务最优，上线前必须通过损失曲线诊断与双轨离线评测确认泛化能力。

### 7.1 训练与验证损失曲线诊断

重点比对 Train Loss 与 Eval Loss 的相对走势：1）**理想收敛**：两者同步平滑下降并趋稳，Eval Loss 略高 0.05–0.15，取 Eval 最低点存档；2）**典型过拟合（剪刀差扩大）**：第 1–2 轮两者同降，第 3 轮后 Train Loss 跌破 0.1 而 Eval Loss 触底反弹，须立即回退到拐点前 Checkpoint，并加高 Dropout、扩充通用锚点比例或降学习率；3）**震荡不收敛**：多因学习率过高（> `3e-4`）、未加 Warmup、有效批过小或存在自相矛盾的标注；4）**瞬间跌零假收敛**：最初几十步即接近 0，往往是数据大量重复或 Label Masking 失效把高频模板词算进了主体损失。如果条件允许，建议同时记录每 50 步的梯度范数（Grad Norm）：健康训练的梯度范数应当平稳维持在 `0.2`–`0.8` 之间，一旦出现持续飙升或归零，往往预示着混合精度溢出或数据坏块。

### 7.2 领域基准与通用能力留存

Loss 只是代理指标，交付前须跑通两套评测：第一，**领域留存测试集（Held-out Benchmark）**，用 150–300 条未见真实边界样本校验 Schema 解析率、SQL 通过率或关键字段 F1，并辅以交换位置盲测的 **LLM-as-a-Judge** 评估相对原基座的胜率；第二，**通用能力防退化回归**，抽取 CMMLU、GSM8K、HumanEval 固定子集共 200 题对比微调前后得分，若通用能力暴跌超 10% 以上，说明灾难性遗忘已发生，需调高通用混比数据重训。

---

## 八、生产微调避坑指南与上线清单

理论跑通后，真实上线往往死在工程细节。以下总结六大高频深坑与上线前标准化核查清单。

### 8.1 生产微调六大高频深坑

1. **训练与推理 Chat Template 不一致**：训练手拼字符串而线上 vLLM 走默认 ChatML 模板，直接导致输出乱码或复读 Prompt。**训练、评估、推理三端必须共享同一份 `tokenizer_config.json`。**
2. **FP16 下的梯度溢出（NaN）**：老款 T4 或部分高激活基座在无法开启 `bf16` 时使用 `fp16=True` 极易溢出，Ampere（RTX 30/A100）及以上显卡应强制使用 `bf16=True`。
3. **误把 `eos_token` 当作 `pad_token` 一起掩码**：随手写 `pad_token = eos_token` 后若粗暴将所有等于 `pad_token_id` 的位置置 `-100`，会把句末真正的结束符一并屏蔽，导致模型永不停机！应使用独立填充符或显式保留末尾最后一个 EOS 参与损失。
4. **在 4-bit NF4 权重上强行合并**：会导致严重的反量化误差叠加与回答碎片化，务必先还原 BF16 基座再合并。
5. **用几十条样本硬训复杂推理**：样本过少只会死记模板；应先用强模型配合人工校验做数据扩增至 800–1,500 条以上再启动训练。
6. **多业务场景重复部署整份权重**：若各场景 LoRA 秩不大且模板统一，可在 vLLM 开启 `--enable-lora` 共享一份基座显存，按请求动态切换不同业务 Adapter，成倍节省 GPU 成本。

### 8.2 微调模型上线前检查清单

| 序号 | 检查项 | 验收标准与排查方法 |
| :--- | :--- | :--- |
| **1** | **数据隔离与去重** | 确认验证集与训练集无同源文档或语义相似度 > 0.92 的泄露样本 |
| **2** | **Loss Mask 抽检** | 打印前 2 条分词 `labels`，确认 User 部分全为 `-100` 且末尾 EOS 有效 |
| **3** | **停机与长度控制** | 用 50 条常规/边界测试集验证均能自然停止，无无限复读 |
| **4** | **合并前后一致性** | 对比“BF16 基座 + LoRA”与“Merged 模型”在同批输入下的输出一致性 |
| **5** | **业务盲测胜率** | Held-out 测试集格式解析率与盲测胜率显著高于原基座及纯 Prompt |
| **6** | **通用能力红线** | 通用基准子集（逻辑/代码/问答）退化幅度控制在 5% 安全阈值以内 |
| **7** | **越权与异常拒答** | 针对乱码、提示词注入与超范围提问验证能否按预期兜底拒答 |
| **8** | **推理模板对齐** | 确认线上 vLLM/SGLang 启动参数、Stop Tokens 与训练端完全一致 |

---

微调不是一锤子买卖的玄学炼丹，而是标准化的工程闭环：**用选型矩阵划清边界，靠 QLoRA 压低算力门槛，把核心精力投入数据清洗、配比与掩码对齐，再用双轨评测与上线清单守住交付底线**。跑通这套流水线后，每一次模型迭代都将有迹可循、稳步增效。
