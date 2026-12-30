# LLM 推理采样策略数学解析：Temperature、Top-P 与 Min-P 概率截断

> 大语言模型在自回归解码阶段并不会直接输出离散词元，而是针对词表生成一组未归一化的实数向量（Logits）。从连续的 Logits 空间映射到最终采样的离散词元，依赖温度缩放与概率截断算子的协同作用。合理配置 Temperature、Top-P 与 Min-P，实质上是在数学层面对输出分布的信息熵与长尾噪声进行精确调控。

## 一、自回归解码与概率分布变换基础

### 1.1 原始对数几率与归一化

Transformer 解码器在每个时间步通过语言模型头将隐藏状态投影至词表维度 $V$，得到原始对数几率向量 $z \in \mathbb{R}^V$。其分量 $z_i \in (-\infty, +\infty)$ 既非负性未受约束，也不满足总和为 1。

工程实现通常引入 Softmax 完成指数映射与归一化。为防止词表指数运算触发单精度浮点数上溢，标准实现都会预先减去向量最大值。

以下 Python 示例展示了数值稳定的 Softmax 计算过程：

```python
import math


def stable_softmax(logits: list[float]) -> list[float]:
    if not logits:
        return []
    max_z = max(logits)
    exps = [math.exp(z - max_z) for z in logits]
    total = sum(exps)
    return [e / total for e in exps]


# 假设输入 4 个候选词元的原始 logits
sample_logits = [4.0, 2.5, 1.0, 0.0]
probs = stable_softmax(sample_logits)
print([round(p, 4) for p in probs])
```

`max_z` 确保所有指数自变量均不大于 0，输出严格落在 $(0, 1]$ 内，彻底消除溢出风险。在假设输入 `[4.0, 2.5, 1.0, 0.0]` 下，输出分布约为 `[0.7745, 0.1728, 0.0386, 0.0142]`。

### 1.2 采样管线中的算子执行顺序

现代推理引擎在解码单步将重复惩罚、温度缩放、截断过滤与重归一化串联为流水线，各算子所在空间决定了执行顺序不可随意颠倒。

下图展示了一条典型的服务端解码采样管线：

```mermaid
flowchart LR
    A["原始 Logits 向量 z"] --> B["重复/频率惩罚修正"]
    B --> C["Temperature 温度缩放 (z / T)"]
    C --> D["Softmax 归一化得分布 P"]
    D --> E["Top-K 硬截断候选集"]
    E --> F["Top-P 或 Min-P 概率截断"]
    F --> G["保留集合重归一化 P'"]
    G --> H["多项式随机采样输出词元"]
```

温度设为 0 或贪心模式时，管线跳过归一化与截断步骤，直接执行 `argmax` 选取最大值。非零温度下，截断算子裁剪长尾词元后必须执行重归一化。

此外，重复惩罚与词表屏蔽等前置修正必须在温度缩放之前作用于原始向量，防止惩罚后的差值被高温或低温参数意外扭曲。

## 二、温度缩放与信息熵的数学关系

### 2.1 温度系数对指数差值的调节

温度（Temperature，记作 $T > 0$）源自统计物理学中的玻尔兹曼分布概念，作用于 Softmax 的指数项内部，表达式如下：

$$P_i(T) = \frac{\exp(z_i / T)}{\sum_{j=1}^{V} \exp(z_j / T)}$$

观察任意两个候选词元 $i$ 与 $k$ 的概率比值，可以消除分母中的配分函数，直接揭示温度的数学本质：

$$\frac{P_i(T)}{P_k(T)} = \exp\left(\frac{z_i - z_k}{T}\right)$$

当 $T < 1$ 时，分母缩小使差值 $(z_i - z_k)/T$ 的绝对值被放大，高分项与低分项之间的指数倍率呈几何级拉大，分布向头部急剧集中；当 $T > 1$ 时，差值被压缩，不同词元的概率倍率趋于接近，尾部词元获得更多被选中的机会。

需要指出的是，Softmax 具备平移不变性，对所有对数几率同时加减常数不会改变温度缩放后的最终概率，这正是工程上能够安全减去最大值防溢出的理论依据。

### 2.2 极端温度下的分布退化边界

分析温度取值的两个极端极限，有助于理解采样器在不同配置区间内的数学行为边界。

- **低温极限（$T \to 0^+$）**：最大分量与其余分量存在正差值 $\Delta > 0$ 时，$\exp(-\Delta / T)$ 趋近 0，分布退化为独热（One-Hot）脉冲，等价于确定性贪心解码。
- **常值边界（$T = 1$）**：温度算子退化为恒等映射，严格还原模型对齐后的原始概率分布。
- **高温极限（$T \to +\infty$）**：对于有限的 $z_i$，均有 $z_i / T \to 0$，词表分布趋向均匀分布 $1 / V$，输出退化为随机噪声。

### 2.3 温度缩放与香农熵变化推导

香农熵 $H(P) = -\sum_{i=1}^{V} P_i \log_2 P_i$ 用于度量分布不确定性。对于非均匀 Logits 向量，香农熵 $H(P(T))$ 关于温度 $T$ 严格单调递增。

以下 Python 脚本以假设输入 `logits = [4.0, 2.5, 1.0, 0.0]` 为演示对象，计算不同温度下的概率与比特熵：

```python
import math


def temp_entropy_demo(logits: list[float], temp: float) -> tuple[list[float], float]:
    scaled = [z / temp for z in logits]
    max_s = max(scaled)
    exps = [math.exp(s - max_s) for s in scaled]
    total = sum(exps)
    probs = [e / total for e in exps]
    entropy = -sum(p * math.log2(p) for p in probs if p > 1e-12)
    return probs, entropy


demo_logits = [4.0, 2.5, 1.0, 0.0]
for t in (0.5, 1.0, 2.0):
    p, h = temp_entropy_demo(demo_logits, t)
    print(f"T={t}: probs={[round(x, 4) for x in p]}, H={h:.4f} bits")
```

在假设输入演示下，`T = 0.5` 时首位概率为 `0.9500`，熵约 `0.3022 bits`；`T = 1.0` 时首位为 `0.7745`，熵为 `0.9915 bits`；`T = 2.0` 时首位降至 `0.5462`，熵跃升至 `1.6531 bits`。温度通过指数放大连续调控全局信息熵。

当候选分布本身呈现高度集中形态时，低温调整带来的熵减效应较为有限；相反，在原本分布平缓的多义节点上调高温度，信息熵会快速逼近理论最大值。

## 三、核采样动态截断原理与局限性分析

### 3.1 累积概率排序与最小集合定义

仅调节温度无法彻底清除长尾噪声。现代大模型词表常超 10 万词元，即便单个无关词元概率仅 $10^{-5}$，数万项累加仍可能在采样中引发语义崩坏。

Top-K 固定保留前 $K$ 个词元，难以适应分布形态变化。核采样（Top-P）将词表按概率降序排列 $p_{(1)} \ge \dots \ge p_{(V)}$，取满足累积和达标阈值 $p \in (0, 1]$ 的最小前缀集合 $V^{(p)}$：

$$V^{(p)} = \left\{ w_{(1)}, w_{(2)}, \dots, w_{(m)} \right\}, \quad m = \min \left\{ k \;\middle|\; \sum_{j=1}^{k} p_{(j)} \ge p \right\}$$

该定义保证系统至少包含使累积和刚刚跨过 $p$ 的边界词元；若首项已满足 $p_{(1)} \ge p$，则仅保留首项，自动退化为单点选择。

### 3.2 尖峰分布与平坦分布下的行为

在标准温度下，Top-P 展现出良好的尺度自适应能力，在尖峰与平坦两种分布中各具优势。

面对强约束上下文（如语法关键字或固定实体），概率集中在头部 1 至 2 项形成尖峰。Top-P 在跨过阈值后立即截断，避免像固定 Top-K 那样强行引入无关候选。

而在自由度极高的生成步中，固定较小的 Top-K 又可能过早砍掉原本合理的同义替换词，限制句式表达；Top-P 则能通过累积和阈值动态放宽候选上限。

面对开放性分支（如同义表达并存），多个合理词元持有相近概率形成平坦分布。此时 Top-P 自动扩大候选集尺寸 $m$，维持生成多样性。

### 3.3 高温长尾分布下的核膨胀缺陷

当 Top-P 与较高温度（$T \ge 1.2$）配合或处于高不确定性步骤时，会出现“核膨胀（Nucleus Bloat）”缺陷。

高温压平了指数曲线，使尾部大量低概率噪声词元的权重集体抬升。为凑满固定的累积概率质量（如 `0.90`），Top-P 被迫不断向尾部延伸，吞入海量与上文无关的词元。

以下 Python 代码实现了一个保留原始索引的 Top-P 过滤函数，用于观察截断边界：

```python
def apply_top_p(probs: list[float], top_p: float) -> list[float]:
    if top_p >= 1.0:
        return list(probs)
    indexed = sorted(enumerate(probs), key=lambda x: x[1], reverse=True)
    cum = 0.0
    kept_indices = set()
    for idx, p in indexed:
        kept_indices.add(idx)
        cum += p
        if cum >= top_p:
            break
    filtered = [p if i in kept_indices else 0.0 for i, p in enumerate(probs)]
    norm = sum(filtered)
    return [p / norm for p in filtered] if norm > 0 else filtered


# 假设高不确定性 5 词元分布演示
flat_p = [0.28, 0.25, 0.22, 0.15, 0.10]
print([round(x, 4) for x in apply_top_p(flat_p, 0.90)])
```

在该假设演示中，前 3 项累加 `0.75`，为达 `0.90` 必须纳入第 4 项 `0.15`。若尾部拆分为上千个极小项，Top-P 将吞入大量无效候选，这正是高温下输出语无伦次的根源。

## 四、最小概率阈值自适应截断机制详解

### 4.1 相对主峰比例的动态阈值公式

为克服 Top-P 的核膨胀难题，llama.cpp 与 vLLM 等推理引擎广泛采纳了 Min-P 策略。它不再依赖累积概率之和，而是以最大概率 $p_{\max} = \max_j p_j$ 为基准锚点设置动态下界。

给定超参数 $p_{\text{base}} \in (0, 1]$（即 `min_p`，常见区间 `0.05 ~ 0.10`），截断阈值与保留集合定义如下：

$$\tau = p_{\text{base}} \cdot p_{\max}, \quad V^{(\text{min\_p})} = \left\{ w_i \;\middle|\; p_i \ge \tau \right\}$$

该公式要求任意入选词元的概率至少达到当前主峰概率的指定比例。由于 $p_{\max} \ge \tau$ 恒成立，保留集合天然非空，无需额外判空兜底。

### 4.2 尖峰与平坦场景自适应对比

阈值 $\tau$ 随模型每步的自信度自动缩放，在尖峰与平坦形态下表现出高度符合直觉的截断精度。

- **高自信度尖峰场景**：若主峰概率 $p_{\max} = 0.92$、次优项仅 `0.03`，在 `min_p = 0.10` 时阈值升至 $\tau = 0.092$，直接滤除所有不足主峰十分之一的候选，确保输出精准。
- **低自信度平坦场景**：若主峰 $p_{\max} = 0.22$ 且另有四项概率为 `0.20, 0.18, 0.16, 0.12`，阈值自动降至 $\tau = 0.022$，五项合理表达全部保留，仅剔除 `0.005` 级别的尾部噪声。

以下 Python 实现演示了 Min-P 的截断与重归一化过程：

```python
def apply_min_p(probs: list[float], min_p: float) -> list[float]:
    if min_p <= 0.0 or not probs:
        return list(probs)
    p_max = max(probs)
    threshold = min_p * p_max
    filtered = [p if p >= threshold else 0.0 for p in probs]
    norm = sum(filtered)
    return [p / norm for p in filtered] if norm > 0 else filtered


# 假设主峰绝对优势与主峰平缓两组概率对比
peaked = [0.92, 0.04, 0.03, 0.01]
flat = [0.24, 0.21, 0.19, 0.015]
print("peaked:", [round(x, 4) for x in apply_min_p(peaked, 0.10)])
print("flat:  ", [round(x, 4) for x in apply_min_p(flat, 0.10)])
```

从逻辑可见，`peaked` 分布仅首项保留并归一化为 `1.0`；`flat` 分布保留前 3 项，仅末尾低于阈值 `0.024` 的 `0.015` 被裁除。

### 4.3 与绝对概率截断的本质差异

固定绝对阈值（如 `p >= 0.02`）缺乏尺度不变性。当高温使分布极度分散、主峰 $p_{\max}$ 仅剩 `0.015` 时，固定阈值会清空整个词表，引发除零或强制回退异常。

将 $p_i \ge p_{\text{base}} \cdot p_{\max}$ 代入 Softmax 指数形式并取自然对数，可得等价的 Logits 空间约束：

$$\ln\left(\frac{p_i}{p_{\max}}\right) = \frac{z_i - z_{\max}}{T} \ge \ln(p_{\text{base}})$$

Min-P 实质是在缩放后的 Logits 空间划定与最大值差值不超过 $-T \ln(p_{\text{base}})$ 的硬边界。该特性免除了词表排序，复杂度降至线性 $O(V)$。

从式子还可以看出，当温度升高时，允许保留的最大对数几率落差随 $T$ 等比例放宽；而在概率空间中，这恰好维持了主峰相对比例的严格一致性，不会因为温度改变而破坏截断比例。

| 采样策略 | 核心数学条件 | 复杂度 | 高温长尾抗噪能力 | 尖峰分布表现 | 典型工程参数区间 |
| --- | --- | --- | --- | --- | --- |
| Temperature | 缩放对数几率差 $(z_i - z_k)/T$ | $O(V)$ | 弱，高温会放大长尾概率 | 低温迅速收敛至单点 | `0.0` ～ `1.5` |
| Top-K | 固定保留降序前 $K$ 个词元 | $O(V \log K)$ | 弱，固定窗口易引入低质词 | 仍强制保留 $K$ 个候选 | `20` ～ `100` |
| Top-P | 最小前缀累积概率 $\sum p_{(j)} \ge p$ | $O(V \log V)$ | 较弱，易出现核膨胀现象 | 自适应收缩至少数词元 | `0.80` ～ `0.95` |
| Min-P | 相对主峰比值 $p_i \ge p_{\text{base}} \cdot p_{\max}$ | $O(V)$ | 强，有效阻断尾部噪音词 | 高置信度下自动收窄 | `0.05` ～ `0.15` |

## 五、多采样算子叠加顺序与数值稳定性

### 5.1 缩放与截断的先后顺序影响

主流推理引擎（如 Transformers、vLLM 与 llama.cpp）通常遵循“先温度缩放，后概率截断”的约定。算子顺序的改变会直接影响最终保留的候选集合。

若先在 $T=1$ 下截断再施加高温，原本具探索价值的次级词汇会被提前抹除；反之，先执行温度缩放再计算 Softmax 与截断，温度才能真正调节候选核宽窄。

当同时启用多项截断算子时，通常按 `Top-K -> Min-P -> Top-P` 顺序执行。先通过 Top-K 将词表缩减至头部数十项，可大幅削减后续累积排序的计算量。

### 5.2 重归一化与浮点数下溢防护

截断丢弃部分概率质量后，送入多项式采样器前必须执行重归一化：

$$P'_i = \frac{P_i \cdot \mathbb{I}(i \in V_{\text{kept}})}{\sum_{j \in V_{\text{kept}}} P_j}$$

在 FP16 或 BF16 推理中，直接对 Softmax 概率清零再累加极易触发下溢归零，导致分母为零并产生 `NaN` 异常。

标准防护做法是将未入选词元的 Logits 置为 `-inf`，随后统一提升至 FP32 精度执行一次 Softmax。该方式在数学上等价于重归一化，且彻底消除了低精度下溢风险。

在实现随机抽取时，部分框架采用基于指数分布扰动的 Gumbel-Max 采样替代显式累积分布二分查找，同样需要保证对数空间运算与随机数生成处于高数值精度区间。

### 5.3 常见推理引擎中的默认组合

不同推理框架的默认采样参数存在差异。若客户端传入参数时未显式禁用冲突默认值，线上输出往往偏离预期。下表总结了常见的算子交互风险：

| 交互场景 / 边界情况 | 潜在数值或语义风险 | 推荐工程处理规范 |
| --- | --- | --- |
| `temperature = 0` 且同时传 `top_p` | 除零异常或无意义的截断计算 | 检测到 `temperature <= 1e-6` 时直接走 `argmax` 贪心分支 |
| `top_p` 与 `min_p` 同时启用 | 双重截断导致候选集过度收窄 | 创意场景仅保留 `min_p` 并将 `top_p` 设为 `1.0` |
| FP16 张量直接计算累积和 | 尾部累加精度损失或总和不足 `1.0` | Logits 传给采样核前强制转换为 `float32` |
| `repetition_penalty` 位置靠后 | 惩罚后未重算主峰导致 Min-P 基准漂移 | 惩罚算子必须在温度缩放与截断之前作用于原始 Logits |

以下 YAML 配置示例定义了推理网关的三类典型采样策略模板：

```yaml
sampling_profiles:
  deterministic_json:
    temperature: 0.0
    top_k: -1
    top_p: 1.0
    min_p: 0.0
    repetition_penalty: 1.0
  balanced_rag:
    temperature: 0.3
    top_k: 40
    top_p: 0.90
    min_p: 0.05
    repetition_penalty: 1.05
  creative_high_temp:
    temperature: 1.3
    top_k: -1
    top_p: 1.0
    min_p: 0.08
    repetition_penalty: 1.10
```

在 `creative_high_temp` 中，将 `top_k` 设为 `-1` 且 `top_p` 设为 `1.0`，把长尾约束完全交由 `min_p: 0.08` 承担，防止高温下产生核膨胀。

## 六、典型推理场景参数推导与实验对比

### 6.1 假设输入下的算子数值对比

为定量对比高温下 Top-P 与 Min-P 的差异，假设某步解码存在 6 个候选词元 $T_1 \sim T_6$，原始 Logits 为 `[5.0, 4.2, 3.8, 2.0, 1.5, 0.2]`，在 `T = 1.5` 条件下进行推导演示。

经 `(z_i - 5.0) / 1.5` 缩放并计算 Softmax（配分函数约 `2.3090`），得到概率分布如下：

- $T_1$：`0.4331`（累积 `0.4331`）
- $T_2$：`0.2540`（累积 `0.6871`）
- $T_3$：`0.1946`（累积 `0.8817`）
- $T_4$：`0.0586`（累积 `0.9403`）
- $T_5$：`0.0420`（累积 `0.9823`）
- $T_6$：`0.0177`（累积 `1.0000`）

对比两组截断方案：采用 `top_p = 0.90` 时，前 3 项累积 `0.8817` 尚未达标，系统必须纳入 $T_4$（仅 `0.0586`），候选集扩至 $\{T_1, T_2, T_3, T_4\}$。

改用 `min_p = 0.15` 时，动态阈值为 `0.15 * 0.4331 = 0.0650`。$T_4$（`0.0586 < 0.0650`）被自动裁除，候选集精准收敛为 $\{T_1, T_2, T_3\}$，重归一化概率为 `0.4912`、`0.2881`、`0.2207`。

### 6.2 代码生成与结构化输出调参

代码补全、SQL 与 JSON 提取等强约束任务对语法符号极为敏感，采入低概率噪声词元会导致解析直接报错。

此类场景适合使用 `0.0 ~ 0.2` 的低温度配合严格截断。若需通过多候选采样提升算法题通过率，可将温度提至 `0.6 ~ 0.8` 并配置 `min_p = 0.05 ~ 0.10`，将随机探索限定在合法语法路径内。

提高温度虽然降低了单次输出的确定性，但在多次独立采样下能够扩大解空间覆盖范围，避免所有生成路径同时卡死在相同的逻辑误区中。

以下 JSON 请求体展示了结构化推理任务的采样参数结构：

```json
{
  "model": "qwen2.5-32b-instruct",
  "messages": [
    {"role": "system", "content": "Output valid JSON only."},
    {"role": "user", "content": "Extract entity fields from record."}
  ],
  "temperature": 0.15,
  "top_p": 1.0,
  "min_p": 0.10,
  "max_tokens": 512,
  "seed": 42
}
```

### 6.3 开放式文本与多轮对话调参

文案创作与开放式对话注重表达多样性，过低温度容易引起句式单调或局部重复循环。

工程配置中通常将温度调至 `0.8 ~ 1.2`，同时将 `top_p` 放宽至 `1.0` 并引入 `min_p = 0.05 ~ 0.08`。该组合允许模型在多义分支充分发散，并在确定性语法节点及时截断尾部乱码。

下表汇总了四类业务负载的基准参数组合与数学考量：

| 业务场景 | Temperature | Top-P | Min-P | 核心数学考量与预期效应 |
| --- | --- | --- | --- | --- |
| JSON / SQL 提取 | `0.0` ～ `0.15` | `1.0` | `0.10` | 压低分布香农熵，保护语法括号与键名确定性 |
| 通用代码生成 | `0.2` ～ `0.4` | `0.90` | `0.05` | 保留少量等效实现路径，同时阻断非法关键字 |
| 知识库问答（RAG） | `0.2` ～ `0.3` | `0.85` | `0.08` | 抑制长尾发散，降低脱离检索上下文的编造风险 |
| 创意写作与头脑风暴 | `0.9` ～ `1.2` | `1.0` | `0.06` | 依赖高温拉平头部差异，靠 Min-P 拦截尾部乱码 |

## 七、推理服务采样性能与可观测性设计

### 7.1 排序算子开销与核融合优化

解码阶段每生成 1 个词元都需处理 `[batch_size, vocab_size]` 维度的 Logits 张量。当批大小为 128、词表超 15 万时，单步采样张量接近 2000 万元素。

Top-P 需要全局排序或直方图二分，显存带宽与同步开销大；Min-P 仅需两趟归约（求最大值与重归一化求和），极易与 Softmax 融合成单个 GPU Kernel。

在多卡张量并行推理架构下，融合后的采样核减少了跨流处理器块的同步次数，大幅降低了逐词元解码阶段的尾延迟抖动，在高并发吞吐场景中优势尤为突出。

针对同批次异构参数请求，推理引擎通常按算子类型分组或采用向量化参数张量统一调度，避免循环启动 CUDA Kernel。

### 7.2 采样分布熵与重复率监控指标

线上采样调优需依赖量化遥测而非主观体感。采样器后处理钩子可采集**平均有效候选数**、**采样前香农熵**、**截断质量丢弃比**及 **N-gram 重复率**。

若有效候选数长期退化为 `1`，表明截断过严；若香农熵飙升且频现异常符号，则反映温度过高或 `min_p` 偏小。

以下 SQL 查询按采样配置聚合上述核心遥测指标：

```sql
SELECT
    sampler_profile,
    count() AS request_count,
    round(avg(mean_step_entropy), 3) AS avg_entropy_bits,
    round(avg(mean_kept_tokens), 2) AS avg_candidates,
    round(countIf(finish_reason = 'length') / count(), 4) AS length_trunc_rate
FROM llm_inference_telemetry
WHERE event_time >= now() - INTERVAL 1 HOUR
GROUP BY sampler_profile
ORDER BY request_count DESC;
```

### 7.3 离线对比与灰度验证脚本

变更默认采样参数前，需固定 `seed` 在标准测试集上开展多组离线对照，剥离随机波动并核验输出格式合法率。

以下 Bash 脚本循环调用本地推理接口，对比不同 `min_p` 阈值的输出差异：

```bash
#!/usr/bin/env bash
set -euo pipefail

ENDPOINT="http://127.0.0.1:8000/v1/chat/completions"
for min_p in 0.02 0.05 0.10 0.15; do
  echo "=== testing min_p=${min_p} ==="
  curl -sS -X POST "$ENDPOINT" \
    -H "Content-Type: application/json" \
    -d "{
      \"model\": \"qwen2.5-32b-instruct\",
      \"messages\": [{\"role\": \"user\", \"content\": \"列举三种分布式锁方案\"}],
      \"temperature\": 1.0,
      \"top_p\": 1.0,
      \"min_p\": ${min_p},
      \"seed\": 1024,
      \"max_tokens\": 128
    }" | jq -r '.choices[0].message.content' | head -c 200
  echo ""
done
```

固定 `seed` 配合确定性调度可复现相同采样路径，便于研发团队精确评估阈值变更的影响边界。

在多轮对比评测中，建议同时统计输出长度分布、格式解析成功率与高频词元重复比例，避免仅凭单一样本得出片面结论。

## 八、采样策略技术要点与上线检查清单

### 8.1 采样数学机制核心技术总结

- **温度缩放调节指数差**：`Temperature` 在 Softmax 前缩放 Logits 差值，单调改变香农熵，高温在拉平头部的同时会抬升尾部基线。
- **Top-P 易发生核膨胀**：核采样按固定累积和截断，在高温长尾场景下会吸纳海量低质词元。
- **Min-P 兼具线性与自适应性**：以 `min_p * p_max` 划定对数几率固定差值边界，免排序且兼容高温探索。
- **算子顺序与 FP32 防护**：严格执行先惩罚缩放、后截断及 FP32 重归一化，杜绝低精度下溢与零温度除零异常。

### 8.2 生产环境发布上线检查清单

上线调整后的采样策略前，需逐项核验下表中的关键安全检查项：

| 检查维度 | 具体核查标准与目标约束 | 推荐验证方式 | 风险等级 |
| --- | --- | --- | --- |
| 零温度分支路由 | `temperature <= 1e-6` 时绕过随机采样直走 `argmax` | 单元测试传入 `T=0.0` 验证确定性与无除零报错 | 高 |
| 浮点计算精度 | Logits 进入采样核前转换为 `float32`，防止 FP16 下溢 | 检查推理引擎采样算子源码或张量 `dtype` 日志 | 高 |
| 截断参数互斥 | 启用 `min_p` 进行高温探索时，将 `top_p` 显式置 `1.0` | 审查网关 `sampling_profiles` 配置模板 | 中 |
| 兜底非空约束 | 任意截断后候选集至少保留 `argmax` 词元，分母不为零 | 构造极端尖峰与极端均匀 Logits 向量执行单测 | 高 |
| 遥测埋点覆盖 | 上报每步平均香农熵、有效候选数与异常中断原因 | 灰度环境查询遥测聚合表确认字段非空且数值合理 | 中 |

以下文本展示服务启动自检通过后的配置审计日志格式：

```text
[SAMPLER_AUDIT] status=OK dtype=float32 greedy_bypass=enabled
[SAMPLER_AUDIT] profile=balanced_rag temp=0.30 top_k=40 top_p=0.90 min_p=0.05
[SAMPLER_AUDIT] profile=creative_high_temp temp=1.30 top_k=-1 top_p=1.00 min_p=0.08
[SAMPLER_AUDIT] boundary_test: zero_temp=PASS underflow_guard=PASS nonempty_mask=PASS
```

通过将数学原理、算子顺序约束与可观测性指标纳入统一的工程规范，LLM 推理服务能够在控制幻觉与保留创造力之间取得可预期、可复现的平衡。
