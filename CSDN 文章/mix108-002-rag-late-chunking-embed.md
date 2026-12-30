# RAG 延迟切分 Late Chunking 原理解析：长上下文编码与池化边界

> 在检索增强生成（RAG）链路中，传统的“先切分文本、再独立编码向量”范式往往会割裂跨段落的指代关系与前置约束，导致局部文本块丢失关键主语。延迟切分（Late Chunking）通过颠倒编码与切分的执行顺序，使长上下文 Transformer 在池化之前先完成全局自注意力交互，从而为每个子块注入完整的文档级语义边界。

## 一、传统先切分后编码的语义断裂

### 1.1 指代消解缺失与上下文孤岛

标准 RAG 索引构建流程通常采用固定字符数或 Token 数对原始文档进行切分，随后将各个独立文本块送入 Embedding 模型生成定长向量。这种前置切分策略在信息密度均匀的独立条目上表现稳定，但在面对结构化技术规范、长篇制度文档或连续叙事时存在明显缺陷。

当某一段落依赖前文定义的主语、缩写或前提条件时，切分边界一旦落在主语与代词之间，后续文本块便会失去上下文锚点。Embedding 模型在编码该孤立片段时，无法得知“该组件”“上述阈值”或“前者”指向何种实体，生成的向量在语义空间中会严重偏离真实主题。

```text
[Chunk 0]
Kubernetes 控制平面中的 kube-apiserver 负责校验并配置 API 对象的状态数据。
（特征明确：包含核心实体 kube-apiserver 与职责描述）

[Chunk 1]
在开启高并发审计日志后，该组件的内存占用会随请求体体积线性增长，需配置独立的速率限制策略。
（语义断裂：孤立编码时，“该组件”缺乏先行词，与“kube-apiserver 内存调优”查询匹配度骤降）
```

在向量检索阶段，当外部提问直接询问“kube-apiserver 开启审计日志后的内存问题”时，检索器计算查询向量与 `Chunk 1` 向量的余弦相似度往往偏低。核心原因在于 `Chunk 1` 中根本未出现目标实体名称，仅靠“审计日志”与“内存占用”等通用词汇难以在百万级向量库中脱颖而出。

### 1.2 滑动窗口重叠的局限性边界

为缓解切分边界处的语义丢失，工程实践中常采用带重叠区域（Overlap）的滑动窗口切分策略，例如按 512 字符切分并保留 64 或 128 字符的重叠。然而，重叠窗口只能弥补紧邻边界处约一至两句话的局部连贯性，无法解决跨度更大的长距离依赖。

如果核心主语位于文档第 1 段，而相关配置参数与异常表现出现在第 4 段或第 5 段，即使将重叠比例提升至 20%，后续文本块依然无法覆盖开头的实体定义。一味增大重叠比例不仅会导致存储向量数量成倍膨胀，还会使检索召回结果中充斥大量高度重复的相邻片段，挤占大模型有限的上下文窗口。

## 二、延迟切分核心流程与架构拆解

### 2.1 先编码后池化的时序反转

延迟切分（Late Chunking）的核心思想在于将“切分边界的生效时机”从模型编码前推迟到词元（Token）级向量生成之后、句向量池化（Pooling）之前。这一机制成立的前提是底层 Embedding 模型具备长上下文编码能力（例如支持 8,192 个 Token 的序列长度），且能够输出未经池化的逐 Token 隐状态矩阵。

在具体执行时，整篇文档或大段连贯文本首先不经切分直接拼接输入长上下文 Embedding 模型。模型内部的自注意力层会遍历全序列 Token，使文档后半部分的代词、术语与限制条件在隐藏层表示中吸收前文实体的语义特征。

```mermaid
flowchart TD
    D["完整文档输入（未切分）"] --> T["Tokenizer 编码与字符偏移映射"]
    T --> M["长上下文 Embedding 模型前向传播"]
    M --> H["输出逐 Token 隐状态矩阵 H（L × d）"]
    D --> C["文本切分器生成字符边界（start, end）"]
    C --> A["对齐边界至 Token 跨度区间（s_k, e_k）"]
    H --> P["按跨度执行 Span Mean Pooling"]
    A --> P
    P --> N["L2 归一化输出各分块语义向量"]
```

完成前向传播并获取逐 Token 表示后，系统再依据预设的文本切分边界（如按段落、句号或固定 Token 长度生成的区间）对隐状态矩阵进行切片。对每个切片区间内的 Token 向量求均值并执行 L2 归一化，即可得到既保持细粒度检索定位、又包含全局上下文语义的分块向量。

### 2.2 端到端数据流与张量维度变化

传统编码流程与延迟切分在模型接口调用和张量流转上存在本质差异。普通检索模型封装通常在内部直接完成了均值池化或 `[CLS]` 抽取，对外仅返回形状为 `(batch_size, hidden_dim)` 的二维句向量张量，丢失了内部 Token 级交互细节。

延迟切分必须穿透这一层默认池化封装，直接提取 Transformer 最后一层输出的隐状态张量 `last_hidden_state`，其形状为 `(1, seq_len, hidden_dim)`。随后通过切分器记录的切片坐标，将该三维张量在 `seq_len` 维度上拆分为若干子块张量，最终分别归约为与原始子块一一对应的检索向量。

| 对比维度 | 传统先切分后编码 | 上下文改写增强（LLM 补全） | 延迟切分（Late Chunking） |
| :--- | :--- | :--- | :--- |
| 编码顺序 | 先文本切分，后逐块编码 | 先切分，再调用 LLM 改写，后编码 | 先全文编码，后按边界池化 |
| 注意力覆盖范围 | 仅限单个子块内部 | 依赖额外 LLM 摘要能力 | 覆盖完整模型上下文窗口 |
| 跨块指代解析 | 易丢失先行词与前提 | 通过文本显式补充修复 | 通过自注意力隐状态隐式注入 |
| 额外计算开销 | 无额外开销 | 每块需调用一次生成式大模型 | 仅增加长序列自注意力计算 |
| 文本存储原貌 | 保留原始切分原文 | 检索文本或索引前缀被改写 | 保留原始切分原文与偏移 |

从上表可以看出，利用生成式大模型为每个文本块补全背景前缀虽然也能修复语义断裂，但入库成本与延迟极高。延迟切分完全复用 Embedding 模型自身的表示能力，在不修改原文内容、不引入外部 LLM 推理的前提下，实现了上下文感知的分块编码。

## 三、长上下文编码层的注意力交互

### 3.1 自注意力机制的全局语义注入

理解延迟切分有效性的关键在于审视 Transformer 编码器的自注意力（Self-Attention）计算过程。在单向掩码或双向全可见的注意力矩阵中，位于位置 $i$ 的查询向量 $q_i$ 会与上下文中所有可见位置的键向量 $k_j$ 计算内积，并以 Softmax 权重聚合对应的值向量 $v_j$。

当文档前部的 `kube-apiserver` 与后部的“该组件”处于同一前向传播序列时，经过多层多头注意力的逐层投影与残差叠加，“该组件”对应的最终隐状态向量中不仅包含了词汇本身的通用指代含义，还高比例融合了前文实体及其属性的特征分量。

```python
import torch
from transformers import AutoModel, AutoTokenizer

def encode_full_tokens(text: str, model, tokenizer, device: str):
    inputs = tokenizer(
        text,
        return_tensors="pt",
        return_offsets_mapping=True,
        truncation=True,
        max_length=8192,
    )
    offsets = inputs.pop("offset_mapping")[0].tolist()
    inputs = {k: v.to(device) for k, v in inputs.items()}
    with torch.no_grad():
        outputs = model(**inputs)
    # 提取未池化的逐 Token 隐状态，形状为 (seq_len, hidden_dim)
    token_embeddings = outputs.last_hidden_state[0]
    return token_embeddings, offsets
```

上述代码展示了获取全局 Token 级隐状态的核心步骤。需要注意的是，`tokenizer` 调用时开启了 `return_offsets_mapping=True`，但模型前向传播不接收该字段，因此需要在传入 `model(**inputs)` 前将其弹出并单独保存，供后续边界对齐使用。

### 3.2 双向编码与旋转位置编码约束

并非所有支持长上下文的语言模型都天然适合直接用于延迟切分，模型的注意力掩码方向与位置编码外推机制直接决定了语义注入的充分程度。对于基于双向编码器（Encoder-only）或去除了因果掩码的双向化长上下文 Embedding 模型，文档末尾与开头的 Token 可以互相可见。

在这种双向架构下，不仅后文代词能够吸收前文主语信息，前文概述性段落也能感知后文给出的具体参数与异常细节。相反，若底层采用严格单向因果掩码（Causal Mask）的 Decoder-only 模型，位于前部的段落完全无法注意后部内容，只有后文块能单向受益，且模型通常依赖末尾特殊 Token 汇总语义，直接对中间跨度做均值池化往往会出现分布偏移。

此外，长上下文 Embedding 模型普遍采用旋转位置编码（RoPE），并通过调整基频参数或 NTK 缩放来支撑 8K 乃至更长的上下文窗口。

然而，模型训练阶段的微调序列长度分布仍会影响实际有效感知距离。若模型仅在 512 长度的对比学习样本上做过对齐微调，即使推理时强行输入 8,192 个 Token，超过 2,000 个 Token 的注意力权重衰减仍可能削弱远距离指代注入效果。

## 四、Token偏移映射与池化边界计算

### 4.1 字符边界到Token跨度映射

在延迟切分工程实现中，文本切分器（如按标点递归切分器）通常基于原始字符串的字符索引输出边界列表，格式为 `(char_start, char_end)`。而模型输出的 `token_embeddings` 索引对应的是分词后的子词（Subword）序列，两者之间必须通过 `offset_mapping` 建立精确映射。

快速分词器（Fast Tokenizer）返回的每个 `offset` 元组 `(tok_char_start, tok_char_end)` 记录了该 Token 在原文中所占用的字符区间。对于 `[CLS]`、`[SEP]` 或 `<s>`、`</s>` 等特殊控制符，分词器通常将其偏移量标记为 `(0, 0)`，在映射到文本块区间时必须严格剔除这些特殊 Token，防止首尾控制向量污染局部语义。

```python
import torch.nn.functional as F

def pool_chunks_from_tokens(token_embs, offsets, char_spans):
    chunk_vectors = []
    for c_start, c_end in char_spans:
        indices = [
            idx for idx, (t_start, t_end) in enumerate(offsets)
            if t_end > t_start and t_start < c_end and t_end > c_start
        ]
        if not indices:
            continue
        span_embs = token_embs[indices]
        pooled = span_embs.mean(dim=0)
        normalized = F.normalize(pooled, p=2, dim=0)
        chunk_vectors.append(normalized)
    return chunk_vectors
```

在上述跨度过滤条件中，`t_end > t_start` 用于排除偏移量为 `(0, 0)` 的特殊占位符或填充 Token；而 `t_start < c_end and t_end > c_start` 则是标准的半开区间相交判定，能够兼容某些多字节中文标点或连续英文词被 BPE 算法拆分为多个子词时的边界归属问题。

### 4.2 跨度均值池化与L2归一化

当某个英文单词或连续短语恰好横跨切分边界时，上述区间相交判定会将其拆解后的边缘子词纳入对应的块中。在实际应用中，建议将切分器的分割点优先对齐到空白符、换行符或中文句末标点（如句号、分号），使文本块边界与分词器的词元边界自然吻合。

```json
{
  "document_id": "doc_k8s_audit_01",
  "char_spans": [
    {"chunk_index": 0, "char_start": 0, "char_end": 42},
    {"chunk_index": 1, "char_start": 42, "char_end": 96}
  ],
  "token_spans": [
    {"chunk_index": 0, "tok_start": 1, "tok_end": 22, "skipped_special": [0]},
    {"chunk_index": 1, "tok_start": 22, "tok_end": 49, "skipped_special": [50]}
  ]
}
```

对于每个子块内的 Token 隐状态序列，最稳健的聚合方式是 Span Mean Pooling（跨度均值池化），即对区间 `[tok_start, tok_end)` 内所有 Token 向量按维求算术平均。均值池化完成后，必须立刻对子块向量执行 L2 归一化（`p=2`），因为不同切分块包含的 Token 数量存在差异，未经归一化的向量模长波动会直接干扰后续余弦相似度或内积检索排序。

## 五、超长文档的分段编码与边界平滑

### 5.1 窗口溢出时的宏分段机制

尽管现代长上下文 Embedding 模型普遍支持 8,192 个 Token（约合 10,000 至 14,000 汉字），但技术白皮书、大型 API 参考手册或完整审计报告的篇幅仍常常超出单次推理上限。此时若直接开启 `truncation=True`，超出窗口上限的后半部分文档将被静默丢弃，造成严重的检索漏召回。

解决窗口溢出的标准工程方案是引入双层切分架构，即“宏窗口切分（Macro-Chunking）+ 微子块池化（Micro-Pooling）”，有时也被称为 Long Late Chunking。具体做法是先将超长文档按略小于模型最大长度的容量（如 7,600 个 Token）拆分为若干个宏观上下文窗口，在每个宏窗口内部独立执行完整前向编码与微子块池化。

### 5.2 宏窗口重叠与边界权重融合

如果宏窗口之间完全首尾相接而不留重叠，那么宏窗口交界处附近的微子块依然会退化为“单侧上下文缺失”的状态——前一个宏窗口末尾的微子块看不到后文，后一个宏窗口开头的微子块又看不到前文的主语定义。

为消除宏窗口边界处的语义断层，需要在相邻宏窗口之间保留一定比例的缓冲重叠区（例如 512 个 Token）。同一批处于重叠区内的微子块会在相邻两个宏窗口中各生成一次池化向量，系统可通过“中心优先丢弃边缘”或“边界向量加权融合”两种策略完成去重。

```python
def filter_safe_macro_chunks(macro_windows, safe_margin_tokens: int):
    final_records = []
    total_w = len(macro_windows)
    for w_idx, win in enumerate(macro_windows):
        left_bound = safe_margin_tokens if w_idx > 0 else 0
        right_bound = (win["tok_len"] - safe_margin_tokens) if w_idx < total_w - 1 else win["tok_len"]
        for chunk in win["chunks"]:
            mid_tok = (chunk["tok_start"] + chunk["tok_end"]) / 2.0
            if left_bound <= mid_tok < right_bound:
                final_records.append(chunk)
    return final_records
```

上述代码演示了“中心安全区保留”策略：假设宏窗口重叠区宽度为 `2 * safe_margin_tokens`，则非首尾窗口在左右两侧各预留 `safe_margin_tokens` 作为上下文缓冲带，仅保留中心点落在安全区间内的微子块向量。这样既保证了每个保留下来的微子块前后都具备充足的上下文参照，又天然避免了向量库中出现重复片段。

```yaml
late_chunking_pipeline:
  encoder:
    model_name: "jinaai/jina-embeddings-v3"
    max_context_tokens: 8192
    use_flash_attention: true
    precision: "bf16"
  macro_splitter:
    window_tokens: 7680
    overlap_tokens: 512
    safe_margin_tokens: 256
  micro_splitter:
    target_chars: 320
    boundary_separators: ["\n\n", "\n", "。", "；"]
    pooling: "mean"
    l2_normalize: true
```

在配置层面，宏窗口步长由 `window_tokens - overlap_tokens` 决定，而 `safe_margin_tokens` 通常设为 `overlap_tokens` 的一半，从而确保相邻宏窗口的安全区间无缝衔接、不漏不错。

## 六、显存复杂度与吞吐参数推导演示

### 6.1 注意力显存与KV开销估算

从算法复杂度来看，标准 Transformer 自注意力层的时间与理论空间复杂度随序列长度 $L$ 呈平方级 $O(L^2)$ 增长。以下通过一组**假设输入（用于数学推导演示，非实测数据）**分析传统切分与延迟切分在计算量上的直观差异。

假设某篇文档总长度为 $L = 8192$ 个 Token，嵌入维度 $d = 1024$，模型共 $N = 24$ 层、每层 $h = 16$ 个注意力头，采用半精度（FP16，每元素占 2 字节）。若采用传统先切分方式将其均分为 $16$ 个长度为 $512$ 的独立文本块，每层单头注意力矩阵元素总数合计为：

$$16 \times 512^2 = 4,194,304$$

若改用延迟切分将 $8192$ 个 Token 一次性送入编码器，则单层单头完整注意力矩阵的元素数量上升至：

$$8192^2 = 67,108,864$$

在未启用分块算子融合的朴素注意力实现下，仅单层全部 $16$ 个头的注意力分数矩阵（FP16）就需要占用约 $2.15\text{ GB}$ 显存（即 $67,108,864 \times 16 \times 2\text{ Bytes}$），极易引发显存溢出。

因此，生产级延迟切分流水线必须开启 FlashAttention-2 等 IO 感知分块注意力算子，将显存开销由 $O(L^2)$ 压缩至 $O(L)$，仅保留线性增长的激活值缓存。

| 对比指标（基于 $L=8192$ 假设输入推导） | 传统切分（16 块 × 512） | 延迟切分（1 块 × 8192） | 工程应对手段 |
| :--- | :--- | :--- | :--- |
| 单头注意力计算总格数 | $4.19 \times 10^6$ | $6.71 \times 10^7$ | 启用 FlashAttention 算子 |
| 朴素 FP16 单层注意力显存 | 约 134 MB（理论估算） | 约 2.15 GB（理论估算） | 强制 BF16 与算子融合 |
| 组批填充（Padding）浪费 | 仅短尾块存在少量填充 | 混合短文档时填充剧增 | 按文档长度分桶组批 |
| 最终生成向量条数 | 16 条 | 16 条 | 向量存储容量完全一致 |

虽然编码阶段的计算量有所增加，但延迟切分最终写入向量数据库的记录条数与传统切分完全相同，不会额外增加在线检索阶段的内存占用与 HNSW 索引检索延迟。

### 6.2 批处理长度均衡与向量存储

在实际入库批处理中，不同文档的长度差异极大（从 300 Token 的短通知到 8,000 Token 的长报告并存）。如果将一篇 8,000 Token 的长文档与 7 篇 400 Token 的短文档强行组成一个批次（Batch=8），其余 7 篇短文档均需填充超过 7,500 个无意义的 Pad Token，造成高达 80% 以上的无效算力空转。

因此，延迟切分服务端需要实现基于 Token 长度排序的动态组批（Length-Sorted Dynamic Batching）：将待入库文档按 Token 长度降序排列，再按固定“总 Token 上限（如 `max_batch_tokens = 16384`）”而非固定文档条数切分批次。

同时，在向量库表结构设计上，应显式持久化文本块的字符偏移区间，以便检索命中后快速回溯原文或拼接相邻上下文。

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE kb_late_chunks (
    id BIGSERIAL PRIMARY KEY,
    doc_id VARCHAR(128) NOT NULL,
    chunk_idx INT NOT NULL,
    char_start INT NOT NULL,
    char_end INT NOT NULL,
    content TEXT NOT NULL,
    embedding VECTOR(1024) NOT NULL,
    UNIQUE (doc_id, chunk_idx)
);

CREATE INDEX idx_kb_late_chunks_hnsw
ON kb_late_chunks USING hnsw (embedding vector_cosine_ops)
WITH (m = 16, ef_construction = 128);
```

借助上述包含 `char_start` 与 `char_end` 的表结构，检索层不仅能直接返回命中的子块文本，还可在需要扩展阅读窗口时按 `doc_id` 与 `chunk_idx` 高效定位前后段落，实现精准的上下文兜底。

## 七、主流切分与编码方案综合对比

### 7.1 与上下文增强及父子索引对比

在提升 RAG 跨块上下文召回率的技术路线中，除了延迟切分外，业界还广泛使用父子索引（Parent-Child / Small-to-Big）与大模型上下文检索增强（Contextual Retrieval）。三者在索引阶段成本、检索阶段返回粒度与依赖组件上各有侧重。

父子索引通过小块向量做精确检索，命中后再关联返回包含该小块的完整大父块文本。这一方案虽然改善了喂给生成模型的上下文完整性，但在检索匹配那一刻，小块向量本身依然是孤立编码的，面对代词指代或隐含前提时仍然容易漏召回。

| 评估维度 | 传统固定切分 | 父子索引（Small-to-Big） | LLM 上下文增强 | 延迟切分（Late Chunking） |
| :--- | :--- | :--- | :--- | :--- |
| 检索匹配上下文感知 | 弱（孤立块编码） | 弱（子块孤立编码） | 强（显式文本补全） | 强（全局注意力隐式注入） |
| 生成阶段上下文完整性 | 仅限于当前块 | 强（扩展至父块） | 强（保留前缀与原文） | 可按需扩展邻接块 |
| 索引构建阶段延迟 | 低 | 低 | 极高（依赖 LLM 生成） | 中（单次长序列前向） |
| 额外组件与外部依赖 | 无 | 需父子映射存储 | 需高并发 LLM API | 需长上下文双向编码器 |
| 多语言与术语保真度 | 原样保留 | 原样保留 | 存在 LLM 改写幻觉风险 | 原样保留，无改写风险 |

上下文增强方案通过在入库前调用生成式大模型为每个切分块撰写一段 50～100 字的背景摘要前缀，确实能够获得极高的检索精度，但其吞吐受限于外部 LLM 的并发配额与 Token 计费成本。延迟切分则处于性价比极佳的平衡区间：仅凭本地或私有化部署的 Embedding 模型，即可在零生成式模型开销下修补指代断裂问题。

### 7.2 适用场景与反模式识别

延迟切分并非适用于所有文本形态的银弹，在技术选型时必须区分语料结构特征。当文档内部存在大量代词回指、跨段落因果推导、缩写在前定义在后等强耦合结构时（例如法律合同条款、系统架构设计文档、医疗指南、技术手册），延迟切分带来的语义对齐收益最为突出。

相反，在以下三类典型反模式场景中，引入延迟切分不仅难以提升召回率，反而会徒增编码耗时与长序列噪声：

1. **高独立性的碎片化语料**：如客服 FAQ 问答对集合、商品 SKU 参数卡片、独立新闻短讯列表。每条记录自身已经完整包含实体名称与结论，将多条无关 FAQ 拼在一起做长上下文编码，反而可能使无关条目在注意力层相互干扰。
2. **结构化日志与纯表格数据**：当文本由大量扁平键值对或流水日志构成时，段落间缺乏自然语言指代逻辑，更适合通过结构化字段过滤或专门的表格解析工具处理。
3. **短上下文底座强行外推**：若所选用的开源 Embedding 模型原生最大训练长度仅为 512 个 Token，强行通过位置编码插值扩展至 8,192 长度后直接运行延迟切分，其高层注意力分布往往已退化，池化出的子块向量质量甚至不如常规 512 长度的独立编码。

在模型升级或入库脚本改造阶段，建议构建一组包含明确代词与跨段实体约束的对照评测集，利用脚本批量对比同一文本块在两种模式下的向量余弦相似度变化。

```bash
python eval_late_chunking.py \
  --model "jinaai/jina-embeddings-v3" \
  --dataset "./fixtures/anaphora_pairs.jsonl" \
  --max-context 8192 \
  --macro-overlap 512 \
  --compare-naive
```

通过对照验证同一查询句与目标指代块在传统模式和延迟模式下的相似度得分差值，可以直观确认当前选用的长上下文 Embedding 模型是否在目标语种与领域上具备有效的跨段落注意力穿透能力。

## 八、核心技术要点与上线检查清单

### 8.1 关键设计原则回顾

延迟切分（Late Chunking）在不改变下游向量检索架构和存储成本的前提下，通过反转“切分”与“编码”的流水线位置，从表征学习底层缓解了 RAG 切片带来的语义孤岛问题。其核心机制可概括为“长窗输入、全局交互、偏移对齐、边界池化、归一输出”五个连贯环节。

工程实现中必须明确区分“长上下文编码窗口”与“最终检索块粒度”两个概念：前者决定语义感知半径，后者决定向大语言模型供给的证据精度。通过合理组合宏窗口重叠策略与基于长度分桶的动态批处理，可以在 FlashAttention 支持下以可控的显存预算覆盖超长文档全量入库。

### 8.2 工程上线前检查清单

在将延迟切分流水线部署至生产环境前，建议逐项核查以下工程条件：

1. **模型架构与长窗验证**：确认所用 Embedding 模型支持双向注意力（或经过专门的长上下文对比微调），且 `max_position_embeddings` 大于单次宏窗口长度设置。
2. **分词器偏移对齐单测**：针对包含中英文混排、全角标点、特殊符号及换行符的文本，验证 `offset_mapping` 过滤 `(0, 0)` 控制符及半开区间相交逻辑未遗漏或错位字符。
3. **跨度归一化一致性**：确认所有微子块在 Span Mean Pooling 后均执行了 L2 归一化，且与在线检索阶段 Query 向量的距离度量方式（Cosine 或 Inner Product）完全匹配。
4. **宏窗口安全边界去重**：对于超出模型上下文上限的超长文档，核实宏窗口重叠区内的微子块仅在中心安全区保留一次，避免向量库写入重复记录。
5. **显存防护与动态组批**：确认推理服务已启用 BF16 与 FlashAttention 算子，并按 `max_batch_tokens` 实施长度排序分桶，防止长短文档混排导致的 Padding 算力浪费与 OOM 异常。
6. **索引元数据可追溯性**：确保向量表结构保存了 `doc_id`、`chunk_idx`、`char_start` 与 `char_end`，支持检索命中后的原文高亮与前后邻接块扩展拼接。
