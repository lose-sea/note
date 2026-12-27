# DPO 偏好对齐工程实战：正负样本构造与训练稳定性调优

> 去年第一次把 7B 客服模型丢进 DPO 训练，loss 曲线漂亮得像教科书，离线胜率一口气涨了 18 个点。
> 结果灰度上线当天就被业务方打回：模型回答平均长度从 160 字暴涨到 540 字，一句「订单已发货」能先客套三段话。
> 复盘完才明白，DPO 真正考验功力的不是调 `DPOTrainer` 那十行代码，而是正负样本怎么造、长度偏置怎么治、参数漂移怎么控。

相比动辄要同时维护 Actor、Critic、Reward、Reference 四个模型的 PPO，DPO（Direct Preference Optimization）确实把工程门槛砍掉了一大半。但省掉奖励模型不等于省掉对齐纪律，只要数据脏一点或 `beta` 给偏一点，模型很快就会学出各种讨巧的坏习惯。

这篇按我过去一年在 7B、14B 和 32B 业务模型上跑过二十多轮偏好对齐的经验，把数据流水线、长度劫持治理、核心超参协同、显存压榨和灰度验收全拆开复盘。

## 一、线上翻车实录：为什么对齐后反而更啰嗦

那次客服模型灰度上线前，我们用某旗舰模型做盲测裁判，对齐后的版本在 500 条验证集上拿到了 `68%` 的胜率，远高于 SFT 基线的 `50%`。我当时信心满满地切了 10% 流量。

不到 4 小时，两个指标同时报警：首字之后的总生成耗时（TTLT）上涨了 2.3 倍，用户主动中断对话率涨了 14%。抽查 50 条 Bad Case，几乎全是同一种病——结构整齐、满屏加粗小标题、末尾必带「请问还有什么我可以帮您」。

### 1.1 复盘定位出的三大诱因

翻开训练集一统计，真相藏都藏不住：正样本 `chosen` 的平均 token 数是 `312`，负样本 `rejected` 平均只有 `128`，两者长度差高达 `184` 个 token。

再加上我们用了同源高分模型的输出当 `chosen`、旧版短回答当 `rejected`，DPO 根本不用学什么叫「准确解决售后问题」，只要死记「写得长、多用编号列表、语气更殷勤」，就能把隐式奖励差拉得老高。

### 1.2 四种对齐路线工程落地对比

在决定继续死磕 DPO 还是切换其他方案之前，我把团队实际跑过的四种对齐路线拉了张硬对比表，帮你先确认选型没跑偏。

| 对齐算法 | 同时常驻模型 | 显存压力 | 对数据敏感度 | 典型稳定性风险 | 适用业务阶段 |
| --- | --- | --- | --- | --- | --- |
| SFT 监督微调 | 1 个 | 低 | 中 | 学不会「不要什么」 | 冷启动与格式对齐 |
| PPO 强化学习 | 4 个 | 极高 | 中 | 奖励黑客与训练崩盘 | 算力充裕的旗舰模型 |
| DPO 直接偏好优化 | 2 个（可缓存） | 中 | 高 | 长度劫持与正样本掉概率 | 主流业务首选方案 |
| SimPO 无参考优化 | 1 个 | 低 | 极高 | 容易过度自信截断输出 | 显存极紧的探索实验 |

绝大多数企业内部 7B～32B 落地场景，**SFT 打底 + 离线 Ref 缓存的 DPO 精调**依然是投入产出比最稳的组合。前提是你得把下面两章的数据功课做扎实。

## 二、原理映射：DPO 目标函数直觉拆解

不需要死背推导公式，但在调参之前，脑海里必须清楚 DPO 损失函数里每个工程项到底在推拉什么。

它的核心思想很简单：不单独训练奖励模型，而是用当前策略模型与冻结参考模型（SFT）的对数概率比值，直接充当隐式奖励差：

$$r_\theta(x, y) = \beta \log \frac{\pi_\theta(y \mid x)}{\pi_{\text{ref}}(y \mid x)}$$

整个训练目标只做一件事：拉大正样本 `chosen` 相对参考模型的提升幅度，同时压低负样本 `rejected` 相对参考模型的概率。

### 2.1 三个核心观测量的物理意义

训练日志里最该盯紧的不是 `loss` 降没降，而是下面这三个联动指标，它们直接决定了模型是在真变好，还是在钻空子。

- **Reward Margin（奖励间隔）**：`r_chosen - r_rejected`。健康区间是前期稳步抬升，后期平缓收敛在 `1.5～4.0`；若一路冲到 `10+`，说明正负样本太容易区分或发生过拟合。
- **Logp Chosen（正样本对数概率）**：很多新手忽略的致命指标。DPO 存在经典的「双双下降（Likelihood Displacement）」现象：只要 `rejected` 掉得比 `chosen` 更快，loss 照样暴跌，但真实回答质量却开始胡言乱语。
- **隐式 KL 散度近似**：反映新模型偏离 SFT 参考模型的程度。业务场景里一旦漂移过猛，原本在 SFT 阶段训好的工具调用 JSON 格式和拒答边界就会崩坏。

### 2.2 端到端闭环架构图

把偏好对齐当成一个持续迭代的流水线，而不是一次性脚本，整套工程闭环可以拆成六个环节。

```mermaid
flowchart LR
    A[SFT 基线模型上线] --> B[线上日志与多版本采样]
    B --> C[偏好对构造: On/Off Policy]
    C --> D[质检去偏: 长度/泄露/重复]
    D --> E[预计算 Ref logp 缓存]
    E --> F[DPO 训练与曲线监控]
    F --> G{盲测胜率与长度验收}
    G -- 通过 --> H[灰度放量并回流 Bad Case]
    G -- 未过 --> D
```

这个闭环里最值钱的资产不是 GPU 卡时，而是你不断从线上抽出来的真实 `prompt` 和同分布负样本。

## 三、正负样本构造：偏好对六步流水线

很多人以为 DPO 数据越多越好，一口气买了 10 万条开源英文/翻译偏好对往业务模型里灌。实测下来，**3,000～8,000 条高质量同分布业务偏好对，效果远超 50,000 条泛化开源数据**。

原因在于偏好对齐本质上是在 SFT 分布边界上做微雕刻。如果你的 `chosen` 根本不是自己模型会说出来的表达（纯 Off-policy），梯度会把模型往陌生概率空间里硬拽，极易触发正样本概率同步下跌。

### 3.1 五种样本来源渠道对比

不同渠道的样本在分布一致性、构造速度和噪声率上差别很大，我通常按 60% On-policy + 40% 强纠错的比例混配。

| 样本来源渠道 | 分布契合度 | 构造速度 | 标注成本 | 常见隐患 | 推荐配比 |
| --- | --- | --- | --- | --- | --- |
| 线上同题双采样+人工标 | 极高 | 慢 | 高 | 采样间差异太小拉不开分 | 20% |
| SFT 多温度采样+规则校验 | 极高 | 快 | 低 | 仅适合代码/JSON/数学题 | 25% |
| SFT 翻车稿 vs 强模型改写 | 中高 | 快 | 中 | 强模型风格和长度严重偏置 | 30% |
| 业务人员真实编辑对比 | 极高 | 极慢 | 极高 | 口语化标点与错别字噪声 | 15% |
| 公开通用偏好集精选 | 低 | 极快 | 零 | 领域漂移冲淡业务规范 | 10% |

注意第三项「SFT 翻车稿 vs 强模型改写」。如果一定要让强模型写 `chosen`，**必须在 Prompt 里强制要求强模型基于 SFT 原回答做最小改动纠错，并锁死字数波动在 ±15% 以内**，否则马上重演我第一章的啰嗦翻车案。

### 3.2 六步构造流水线实战

我在实际项目中固定跑这六个步骤，少一步都容易把脏 pair 漏进训练：

1. **按业务意图分层抽题**：覆盖高频简单题、多轮追问、工具调用和拒答边界，单类占比不超过 `35%`。
2. **控制负样本「错得像真的」**：别用乱码或全错回答当 `rejected`，要专挑「事实少了一步、参数漏了字段、格式偏了一点」的近失样本（Hard Negative）。
3. **成对去重与题干归一**：按 `prompt` 相似度去重，同一题最多保留 `2` 组偏好对，防止高频 FAQ 绑架全局梯度。
4. **最小编辑对齐风格**：统一 Markdown 标题层级、数字格式和结尾礼貌语，让模型只能靠内容对错而非排版偏好拿分。
5. **交叉双盲抽检**：每批至少抽 `200` 条人工看，正负样本一致性低于 `88%` 直接打回重标。
6. **保留结构化元数据**：记录来源渠道、长度比、裁判分差和错误类型标签，出问题时能按切片秒级排查。

### 3.3 偏好对 JSON 存储规范

不要只存干巴巴的 `prompt / chosen / rejected` 三个字段，多带一个 `meta` 对象，后面做过滤和归因会省掉无数返工。

```json
{
  "id": "pref-cs-202612-00412",
  "prompt": "用户订单号 88321 已签收 3 天，申请退货但系统提示超出时效，如何答复？",
  "chosen": "订单 88321 签收 3 天仍在 7 天无理由退货期内。建议先核实商品是否完好及是否属定制类目，若符合条件请提交售后工单转人工解锁入口，预计 2 小时内处理。",
  "rejected": "您好！非常抱歉给您带来不便。订单 88321 签收 3 天提示超时可能是系统原因，您可以联系客服为您核实，感谢您的耐心等待！",
  "meta": {
    "source": "sft_vs_min_edit",
    "error_type": "missing_policy_action",
    "len_ratio": 1.19,
    "score_gap": 2.1,
    "verified_by": "qa_team_b"
  }
}
```

## 四、数据质检去偏：长度劫持与泄漏治理

如果只让我给准备跑 DPO 的团队留一条忠告，那就是：**宁可把训练时长压一半，也要多花两天把数据质检脚本写狠。**

除了长度偏置，还有两类非常隐蔽的「伪特征」经常骗过 DPO：一是**格式泄漏**（正样本总带加粗和编号列表，负样本总是纯文本）；二是**开头套话泄漏**（正样本总以「好的，」开头，负样本总以「抱歉，」开头）。

### 4.1 质检核心维度与建议阈值

下面这套阈值是我们在客服、法务和代码助手三个业务线上反复踩坑定下来的硬门禁，任何一项不达标直接踢进隔离区。

| 质检维度 | 计算口径 | 放行阈值 | 触发后的风险 | 处理动作 |
| --- | --- | --- | --- | --- |
| 长度比 `len_ratio` | `len(chosen) / len(rejected)` | `0.70 ～ 1.40` | 严重长度劫持越写越长 | 超限截断或重采样配平 |
| 全集平均长度差 | `avg(chosen) - avg(rejected)` | 绝对值 `<= 15%` | 系统性输出膨胀或过度简略 | 按长度分桶下采样平衡 |
| 首句雷同泄漏 | 正样本高频起手词占比差 | `< 10%` | 靠固定客套话骗取高分 | 随机剥离或双边统一前缀 |
| 字符重合度 | Jaccard / 编辑相似度 | `0.15 ～ 0.92` | 太近无梯度，太远易漂移 | 丢弃两端极端样本 |
| Markdown 密度差 | 标题/加粗/列表符计数差 | `<= 2` 处 | 模型学会堆砌排版凑分 | 统一格式后重新入库 |

### 4.2 自动化清洗脚本示例

下面这段清洗代码会作为训练前 CI 关卡自动执行，筛完直接打印各维度拦截统计，避免把残次数据静默带进显卡集群。

```python
import re
from collections import Counter

MD = re.compile(r"(^|\n)#{1,3}\s|\*\*|^-\s")

def check_pair(row, lo=0.70, hi=1.40):
    c, r = row["chosen"].strip(), row["rejected"].strip()
    if not c or not r or c == r:
        return "empty_or_equal"
    if not (lo <= len(c) / len(r) <= hi):
        return "len_ratio_out"
    if abs(len(MD.findall(c)) - len(MD.findall(r))) > 2:
        return "markdown_leak"
    cs, rs = set(c), set(r)
    if len(cs & rs) / max(len(cs | rs), 1) > 0.94:
        return "too_similar"
    return "ok"

def filter_dataset(rows):
    stats, kept = Counter(), []
    for row in rows:
        tag = check_pair(row)
        stats[tag] += 1
        if tag == "ok": kept.append(row)
    return kept, dict(stats)
```

顺手再补一招：清洗完之后，把所有通过的样本按 `len(chosen) > len(rejected)` 和 `len(chosen) <= len(rejected)` 分成两组打印数量。如果前者占比超过 `58%`，直接随机丢弃部分长正样本或补一批短而精的正样本，把全局均长差牢牢按在 `10%` 以内。

## 五、训练稳定性：beta 与学习率协同

数据过关后，DPO 训练翻车 80% 集中在三个旋钮：`beta`、学习率 `lr` 和训练轮数 `epochs`。它们之间不是独立变量，而是强烈的耦合关系。

很多人习惯直接拿 SFT 的学习率 `2e-5` 往 DPO 里填，跑半个 epoch 就会看见 `logp_chosen` 和 `logp_rejected` 一起跳崖，模型输出开始无限复读或者满嘴乱码。

### 5.1 关键超参取值与调优对照表

我把在 7B～32B 模型上验证稳妥的参数区间整理在下面，记住一个原则：**DPO 的学习率通常是同规模 SFT 的 1/10 到 1/20**。

| 超参名称 | 全量微调建议 | LoRA 建议 | 偏大表现 | 偏小表现 | 联动提示 |
| --- | --- | --- | --- | --- | --- |
| `beta` | `0.10 ～ 0.20` | `0.10 ～ 0.15` | 欠拟合学不动 | 过度偏离 SFT 崩溃 | 脏数据偏多时上调至 `0.3` |
| `learning_rate` | `5e-7 ～ 2e-6` | `5e-6 ～ 2e-5` | 双概率暴跌复读 | margin 几乎不动 | 用 cosine 衰减 + `0.1` warmup |
| `num_train_epochs` | `1`（最多 `2`） | `1 ～ 2` | 严重过拟合背答案 | 胜率涨幅未收敛 | 强行建议从 `1` 轮看曲线 |
| `global_batch_size` | `64 ～ 128` | `32 ～ 64` | 显存吃紧步数过少 | 梯度震荡 margin 锯齿 | 用梯度累积凑足等效 batch |
| `max_length` | `2048 ～ 4096` | `2048` | 显存翻倍吞吐骤降 | 尾部截断破坏 EOS | 截断前先过滤超长样本 |
| `label_smoothing` | `0.0 ～ 0.1` | `0.05` | 边界模糊增益变弱 | 噪声标签放大震荡 | 人工众包数据建议 `0.05` |

### 5.2 生产级 DPO 训练配置模板

用 YAML 把核心参数固化进版本库，每次实验只改 1～2 个变量并绑实验号，方便后续回溯。

```yaml
model:
  base_path: /models/cs-qwen25-14b-sft-v4
  dtype: bfloat16
  attn_impl: flash_attention_2
dpo:
  loss_type: sigmoid
  beta: 0.15
  label_smoothing: 0.05
  rpo_alpha: 0.25
  max_length: 2048
  max_prompt_length: 1024
  precompute_ref_log_probs: true
optim:
  learning_rate: 1.0e-6
  lr_scheduler_type: cosine
  warmup_ratio: 0.1
  weight_decay: 0.01
  max_grad_norm: 1.0
  per_device_train_batch_size: 2
  gradient_accumulation_steps: 8
  num_train_epochs: 1
```

配置里藏着一个实战救命参数：`rpo_alpha: 0.25`。它在 DPO 损失里混入一小项正样本的 NLL/SFT 交叉熵损失，专门用来锁死「正样本概率不能同步下滑」，对于防止 JSON 工具调用格式退化和专业术语漂移有奇效。

### 5.3 训练期异常曲线告警 hook

别傻坐着盯终端刷屏，在 Trainer 回调里挂一个简单的哨兵，一旦出现正样本掉概率或奖励间隔爆炸，立刻发告警甚至提前停机保卡。

```python
from transformers import TrainerCallback

class DPOHealthGuard(TrainerCallback):
    def on_log(self, args, state, control, logs=None, **kwargs):
        if not logs or state.global_step < 20:
            return
        margin = logs.get("rewards/margins", 0.0)
        chosen_lp = logs.get("logps/chosen", 0.0)
        acc = logs.get("rewards/accuracies", 0.0)
        if margin > 8.0:
            print(f"[WARN] step={state.global_step} margin={margin:.2f} too high, risk overfit")
        if chosen_lp < -220.0:
            print(f"[ALERT] step={state.global_step} logp_chosen={chosen_lp:.1f} collapsing")
        if state.global_step > 80 and acc > 0.96:
            print(f"[WARN] step={state.global_step} acc={acc:.3f}, consider early stop")
```

我习惯把 `eval_steps` 设成总步数的 `10%`～`15%` 之间，存齐 6～8 个中间 checkpoint。DPO 最优模型往往出现在 `0.6 ～ 1.0` 个 epoch，而不是最后一个 step，留足中间权重能省下重跑一次的卡费。

## 六、显存优化：缓存与 LoRA 实战

跑 14B 或 32B 全量 DPO 时，工程同学最先撞到的墙一定是 OOM。毕竟每一步都要同时前向计算 `chosen` 和 `rejected` 两条序列，还要额外占着一份同样大小的 Reference 模型权重。

最立竿见影的省显存手段不是急着加机器，而是把 **Reference 模型的 `log_probs` 提前算一遍落盘缓存**。因为训练全程 `ref_model` 完全冻结，重复算 1～2 遍没有任何意义。

### 6.1 预计算参考概率降载逻辑

开启 `precompute_ref_log_probs: true` 后，训练期直接少常驻一份模型权重，在 4×A100 80G 机器上，14B 全量 DPO 的峰值显存可以从 `76GB/卡` 降到 `52GB/卡`，单步吞吐提升约 `38%`。

```python
import torch

@torch.no_grad()
def precompute_pair_logp(model, tokenizer, prompt: str, response: str, max_len: int = 2048):
    full_text = prompt + response
    p_ids = tokenizer(prompt, add_special_tokens=False)["input_ids"]
    f_ids = tokenizer(full_text, truncation=True, max_length=max_len, return_tensors="pt").to(model.device)
    logits = model(**f_ids).logits[:, :-1, :]
    labels = f_ids["input_ids"][:, 1:]
    logp = torch.log_softmax(logits.float(), dim=-1)
    tok_lp = logp.gather(-1, labels.unsqueeze(-1)).squeeze(-1)
    mask = torch.zeros_like(tok_lp)
    start = max(len(p_ids) - 1, 0)
    mask[:, start:] = 1.0
    return float((tok_lp * mask).sum().item())
```

### 6.2 LoRA 与全量微调怎么选

当手里只有单机 8×4090 或 2×A100 时，LoRA + DPO 是最现实的路线。实测在 `3,000～10,000` 条领域偏好对规模下，rank 设 `r=32, alpha=64`，全覆盖 `q/k/v/o/gate/up/down` 线性层，效果能追平全量微调的 `92%～96%`，同时几乎不触发灾难性遗忘。

而且 LoRA 还有个天然工程福利：基座模型本身就充当 Reference 模型，只要 `disable_adapter()` 就能复用同一份权重，连缓存磁盘空间都省了。

### 6.3 多卡分布式训练启动命令

全量微调 14B 建议优先上 ZeRO-2（比 ZeRO-3 通信开销小得多，只要显存装得下就别强上 ZeRO-3），配合 bf16 和 gradient checkpointing 稳跑。

```bash
#!/usr/bin/env bash
set -euo pipefail
export CUDA_VISIBLE_DEVICES=0,1,2,3
export NCCL_P2P_DISABLE=0
accelerate launch \
  --num_processes 4 \
  --config_file configs/ds_zero2_bf16.yaml \
  train_dpo.py \
  --config configs/dpo_cs_14b_v4.yaml \
  --output_dir outputs/dpo-cs-14b-v4-run03 \
  --save_steps 120 \
  --logging_steps 10 \
  --report_to tensorboard
```

## 七、评测与灰度验收：离线指标与盲测闭环

前面吃过的大亏告诉我们：**只信 LLM-as-a-Judge 胜率，迟早会在线上翻车。** 现代裁判模型普遍带有严重的位置偏置（偏好选项 A）和长度偏置（偏好更长更有格式的答案）。

上线前我强制执行「三维验收」：结构化硬回归、去偏双盲裁判、以及小流量真实业务指标。

### 7.1 去偏评测 SQL 报表

每次跑完评测把结果写入汇总表，用一条 SQL 直接对齐 SFT 基线，同时盯住胜率、平均长度变化率和格式合规率三个硬数字。

```sql
SELECT
  model_tag,
  COUNT(*) AS eval_n,
  ROUND(AVG(CASE WHEN win_flag = 1 THEN 1.0 ELSE 0.0 END) * 100, 1) AS win_rate_pct,
  ROUND(AVG(resp_chars), 1) AS avg_chars,
  ROUND(AVG(CASE WHEN json_valid THEN 1.0 ELSE 0.0 END) * 100, 1) AS format_ok_pct,
  ROUND(AVG(CASE WHEN safety_hit THEN 1.0 ELSE 0.0 END) * 100, 2) AS safety_err_pct
FROM dpo_eval_results
WHERE eval_suite = 'cs_holdout_500_v3'
GROUP BY model_tag
ORDER BY win_rate_pct DESC;
```

验收红线非常明确：相对 SFT 基线，**交换 A/B 位置后的对称胜率 ≥ `56%`**，平均输出字符膨胀率 **`<= +18%`**，JSON/工具调用格式合规率**不低于基线 `0.5%`**，且核心事实抽查零新增幻觉。

### 7.2 异常曲线快速诊断决策树

训练跑偏了不用瞎猜，对照下面这张速查树，看 30 秒日志就能锁定下一步该动哪个旋钮。

```text
DPO 异常曲线速查树
├─ loss 几乎水平不动、margin < 0.3
│  └─ 学习率偏小 或 正负样本太相似 -> lr 上调 2x 并筛掉高重合 pair
├─ loss 骤降趋零、margin > 8.0
│  └─ 过拟合/样本泄密 -> 检查格式/起手词泄漏，beta 升至 0.25 或提前早停
├─ logp_chosen 与 logp_rejected 双双暴跌
│  └─ 严重 Likelihood Displacement -> 开 rpo_alpha=0.25，lr 降半，缩至 1 epoch
└─ 离线胜率高但线上嫌啰嗦
   └─ 隐式长度劫持 -> 统计 len_ratio，把均长差压进 ±10% 后重训
```

## 八、六个高频坑与上线前检查清单汇总

最后把这一年调 DPO 最容易踩的六个大坑和上线前必过的检查清单整理成表，贴在团队 Wiki 上每次实验前照着勾一遍就行。

### 8.1 六个高频坑汇总

| 序号 | 高频坑 | 典型翻车现象 | 根治手段 |
| --- | --- | --- | --- |
| 1 | 正样本系统性长于负样本 | 裁判胜率虚高但线上输出暴涨变啰嗦 | 硬卡 `len_ratio 0.70~1.40`，均长差 `<=15%` |
| 2 | 直接沿用 SFT 的高学习率 | 前半 epoch 双概率暴跌、回答乱码复读 | 降到 SFT 的 `1/10~1/20`，配合 `0.1` warmup |
| 3 | 只看 `loss` 不看 `logp_chosen` | 损失漂亮下降但事实与格式全面退化 | 挂 `DPOHealthGuard` 并加 `rpo_alpha=0.25` |
| 4 | 盲灌海量异构开源偏好集 | 覆盖掉原本 SFT 的业务术语和工具规范 | 优先 `3k~8k` 同分布业务 On-policy 数据 |
| 5 | 裁判评测不做 A/B 位置交换 | 位置偏置制造虚假 `+10%` 胜率涨幅 | 正反双向各评一次，取双向一致胜率 |
| 6 | 训练默认跑满 3 个 epoch 且不留中间权重 | 后期严重过拟合背答案且无法回退 | 首轮固定 `1~2` epoch，每 `12%` 存一次权重 |

### 8.2 上线前检查清单

| 编号 | 检查项 | 放行标准 | 负责人 |
| --- | --- | --- | --- |
| D1 | 正负样本分布与规模 | 同分布业务对占比 `>=60%`，单意图 `<=35%` | 数据/算法 |
| D2 | 长度与格式去偏报告 | `avg_len_diff <= 15%`，Markdown 差 `<=2` | 算法 |
| D3 | 人工盲检一致性 | 随机抽 `200` 条双盲一致率 `>=88%` | 业务 QA |
| D4 | 训练稳定性红线 | `margin` 收敛 `1.5~4.0`，无正样本塌缩 | 算法 |
| D5 | 显存与续训演练 | Ref 缓存生效，断点恢复可完整续跑 | 工程/SRE |
| D6 | 去偏对称胜率验收 | 交换 A/B 后胜率 `>=56%`，膨胀 `<=+18%` | 评测 |
| D7 | 硬格式与安全回归 | JSON/工具调用率不掉点，高危误答为 `0` | 测试/安全 |
| D8 | 灰度切流与回滚 | 10% 灰度观测 24h，TTLT 与中断率达标 | SRE |

做完二十多轮对齐实验，我最大的感受是：**DPO 从来不是一个「堆算力换奇迹」的算法，而是一个放大镜——你喂进去的是克制、准确、同分布的偏好信号，它就能帮你把模型磨得像老员工；你喂进去的是偏置、凑字数和风格噪声，它就会用十倍效率把坏毛病刻进权重里。**
