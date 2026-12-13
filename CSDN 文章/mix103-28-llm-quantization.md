# LLM 量化部署实战：GPTQ 与 AWQ 的精度对比实验

> 周一早上九点，运维群里弹出一条告警：推理服务 GPU 显存占用 98%，请求开始大量超时。
> 我在 nvidia-smi 里看到那块 24GB 的卡被塞得快溢出来，才第一次认真审视量化方案。
> GPTQ 与 AWQ 到底差多少？网上说法互相打架，我决定自己跑一轮对照实验，用数据说话。
> 这篇文章不是评测汇总，是我三天实验的完整复盘，含故障现场、全部数字与踩坑记录。

## 一、一次显存告警引发的排查

事故主角是一条内部问答助手的线上服务。模型是 Qwen2-7B-Instruct，权重以 FP16 加载，常驻单张 RTX 4090 24GB。

告警当天，并发 batch 从 4 提升到 8，max_new_tokens 从 512 拉高到 1024。日志里开始刷 CUDA out of memory，服务进入重试死循环。

```bash
nvidia-smi --query-gpu=memory.used,memory.total --format=csv
# 23241 / 24576 MiB

grep -E "out of memory|Error" /var/log/serving.log | tail -5
# RuntimeError: CUDA out of memory.
# Tried to allocate 512.00 MiB (GPU 0; 23.65 GiB total capacity)
```

我当时算了一笔账：FP16 权重约 15.4GB，KV cache 按每请求 1.2GB 估算，batch=8 加长上下文必然顶穿 24GB 上限。

详细拆解如下：权重占 15.4GB，激活在 batch=8 长上下文下峰值约 3.5GB，KV cache 按 2048 token 单请求估算约 2.4GB，剩余给 CUDA context 的配额不到 3GB。

排查路径是先排除泄漏再谈扩容。vLLM 进程稳定运行 11 天，重启后显存数值回落，说明不存在内存泄漏，纯粹是容量见顶。

我顺手用 pynvml 每秒采样一次显存，画出 24 小时曲线：白天在 97% 到 99% 之间徘徊，凌晨低谷也只有 60%。结论很清楚：长期贴着上限跑，任何波动都会压垮服务。

也就是说，只要在线接口的 batch 达到 6 以上，显存就没救了。我试着先调低 max_new_tokens 到 512，告警暂时消失，可业务方要求报告一次生成至少 1000 字。

降并发的方案也被否了：业务侧承诺的 QPS 在涨，batch 低于 8 根本扛不住晚高峰。硬抗不行，只能上量化。

期间我还试过 paged attention 与 KV cache 压缩，属于锦上添花，解决不了权重本身的体量问题。真正治本的只有两条路：换小模型或量化权重，换模型要重做评估，量化是性价比更高的选择。

第一反应是先看 PyTorch 官方支持的 load_in_8bit。算了一下：8bit 只把权重压到 7.7GB，节省 7.7GB，依旧碰不到安全线，而且 8bit 反量化 kernel 在旧驱动上偶发精度抖动。

8bit 被否后我把目光放到其它方案上，翻了一晚上 benchmark 与论坛帖子。GPTQ 与 AWQ 的支持面最广，vLLM、transformers、TGI 三套主流推理栈都原生支持，这是选它们的硬理由。

最终目标定成三条：显存占用降到 8GB 以下，单请求速度不降反升，业务指标损失控制在 1 个点以内。

候选方案锁定 GPTQ 与 AWQ。它们的共同点是权重压到 4bit，差异在补偿算法，正好适合做一次真正的对照实验。

约定同一份代码、同一批校准数据、同一张卡，跑完再下结论。所有数字记录在案，谁优谁劣让数据说话。

## 二、量化原理与精度损失根源

量化本质是把 FP16 的连续权重映射到有限整数集合。4bit 下每个权重只有 16 个取值档位，信息量骤减。

权重并不是均匀分布的。大模型里少数极端值（outlier）贡献了不成比例的输出能量，粗暴取整会直接打烂这些通道。

最简单的做法是 RTN，四舍五入到最近整数，快但精度损失大。GPTQ 与 AWQ 都是在 RTN 基础上做补偿。

```python
# RTN：最朴素的按组量化，作为整个实验的精度下限参照
def quantize_rtn(w, bits=4):
    qmax = 2 ** bits - 1
    wmin, wmax = w.min(), w.max()
    scale = (wmax - wmin) / qmax
    zero = torch.round(-wmin / scale)
    q = torch.clamp(torch.round(w / scale) + zero, 0, qmax)
    return q, scale, zero
```

按组量化把矩阵切成若干小块，每块独立算 scale，块越小误差越低，反量化开销也越大。

group_size=128 是社区实测的甜点：精度与速度兼顾。降到 32 精度更好，但 kernel 效率明显下降。

顺带一提，group 的单位是权重矩阵的行切片。比如 q_proj 的权重形状是 [4096, 4096]，按 128 行切一组，scale 数量随组数线性增长。组越小，存 scale 的开销越大，这也是 group 128 长期霸榜的折衷原因。

量化误差有两个主要来源：一是取整误差本身，二是 scale 的粒度太粗。两者都要靠补偿手段压下去，这也是 GPTQ 与 AWQ 的分歧点。

另一个常被忽略的事实：4bit 权重并不直接参与计算。推理时每一层都要先反量化回 FP16 再做矩阵乘，所以量化方案必须自带高效的反量化 kernel，这决定了它能否在 GPU 上跑出真速度。

### 2.1 GPTQ 的逐层重建

GPTQ 的核心是逐层误差重建。它用海森矩阵近似权重间的相关性，量化一层就补偿一次误差。

残差被分摊到同层其它权重上，所以整层输出能贴住原模型。这带来一个副作用：强依赖校准数据。

校准集与线上分布偏差越大，误差补偿就越失真。这也是后面实验中 GPTQ 对样本量敏感的原因。

补偿机制等效计算量不小，但只在离线阶段发生，不影响线上推理速度，这是它最大的工程价值。

### 2.2 AWQ 的激活感知

AWQ 换了个思路，不做误差重建，改看激活分布。它统计校准数据中每层激活的幅度，找出影响最大的少量通道。

这些敏感通道被单独提高量化精度，其余通道维持 4bit。AWQ 不需要反向传播，也不做逐层迭代。

```mermaid
flowchart LR
    A[FP16 权重] --> B[校准样本]
    B --> C{量化策略}
    C -->|GPTQ| D[逐层重建误差]
    C -->|AWQ| E[激活感知保通道]
    D --> F[4bit 权重]
    E --> F
    F --> G[推理时反量化]
    G --> H[FP16 精度计算]
```

AWQ 对校准集数量更宽容，三四十条样本就能压住损失，代价是离线预处理更慢。

敏感通道的识别依赖激活幅度统计，所以 AWQ 对校准数据分布的敏感度天然低于 GPTQ 的误差重建。

| 对比项 | GPTQ | AWQ |
| --- | --- | --- |
| 核心思想 | 逐层最小化量化误差 | 按激活保护敏感通道 |
| 校准集要求 | 128 条起步，越多越稳 | 32 条即可，64 条更佳 |
| 7B 预处理耗时 | 约 3 分钟 | 约 6 分钟 |
| 已知短板 | 分布偏移时易退化 | 数学推理偶发失准 |

表中耗时是在 4090 上实测 Qwen2-7B 的量产耗时，仅作横向参考，不代表更小模型的相对关系。

## 三、实验环境与基线搭建

环境清单：单张 RTX 4090 24GB，PyTorch 2.1，transformers 4.40，CUDA 12.1，量化库用官方推荐组合。

```bash
pip install auto-gptq==0.7.1 optimum==1.19.1
pip install autoawq==0.2.5 einops
```

依赖最容易翻车的是版本匹配。transformers 一升级，auto-gptq 不跟进就会在导入阶段直接报错。

我的建议是容器化锁版本，把 torch、transformers、auto-gptq、autoawq 全部钉死，避免复现时环境漂移。

锁版本后我在构建文件里加了一行注释记录原因，三个月后再看依然知道当初为什么这么选。工程上的每一个决定都该留下理由，不然就是在给后人埋雷。

评测口径分三层：Wikitext-2 测试集算困惑度，C-Eval 看通用能力，另加 50 条内部问答人工打分。

```python
import math
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer

tok = AutoTokenizer.from_pretrained("Qwen/Qwen2-7B-Instruct")
model = AutoModelForCausalLM.from_pretrained(
    "Qwen/Qwen2-7B-Instruct", torch_dtype=torch.float16
).cuda()

def compute_ppl(samples, device="cuda"):
    nll, cnt = 0.0, 0
    for s in samples:
        ids = tok(s, return_tensors="pt")["input_ids"].to(device)
        logits = model(ids)[0]
        shift = logits[:, :-1].log_softmax(dim=-1)
        loss = -shift.gather(-1, ids[:, 1:].unsqueeze(-1)).squeeze(-1)
        nll += loss.sum().item()
        cnt += loss.numel()
    return round(math.exp(nll / cnt), 4)

print("FP16 PPL:", compute_ppl(val_samples))
```

困惑度负责快速淘汰跑偏模型，人工打分负责最终拍板。单看任何一个数字都会被误导。

校准集是我自己拼的领域文本：客服对话、错误日志、API 文档各一批，去掉重复后随机打乱，凑满 256 条备用。

校准集拼装有个细节：每批文本先截断到 512 token 再拼接，避免超长样本把批尺寸撑爆，也防止激活统计被截断污染。

评测脚本也有讲究。困惑度计算我固定相同的 prompt 模板与采样参数，两次实验之间不改任何选项，否则数字没有可比性。

C-Eval 我跑了 5 个并行的子任务取平均，覆盖语文、数学、代码与事实题各一角，避免单科波动主导结论。

FP16 基线的困惑度 8.21，C-Eval 68.6%。这两个数字是后面所有对比的锚点，先复测三次确认稳定再继续。

## 四、GPTQ 与 AWQ 精度实测

### 4.1 同一套数据同台卡

GPTQ 用 auto-gptq 官方接口，统一 4bit、group_size 128，act_order 开启，走 cuda 后端。

```python
from auto_gptq import AutoGPTQForCausalLM, BaseQuantizeConfig

quant_cfg = BaseQuantizeConfig(
    bits=4, group_size=128, desc_act=True, damp_percent=0.01
)
gptq_model = AutoGPTQForCausalLM.from_pretrained(
    base_path, quant_config=quant_cfg
)
gptq_model.quantize(calib_loader, use_triton=False)
gptq_model.save_quantized(gptq_path)
```

校准样本用 128 条领域文本，保证与后面 AWQ 的校准集完全一致，唯一变量是量化算法本身。

首次跑 GPTQ 时我踩过一个坑：triton 后端在 4090 上编译报错，换成 use_triton=False 走 cuda 后端一次通过，速度几乎无损。

AWQ 用相同校准集与相同 group_size，参数只有 zero_point 与位宽。

```python
from awq import AutoAWQForCausalLM

awq_model = AutoAWQForCausalLM.from_pretrained(base_path)
quant_config = {"zero_point": True, "q_group_size": 128, "w_bit": 4}
awq_model.quantize(tok, quant_config=quant_config, calib_data=calib_loader)
awq_model.save_quantized(awq_path)
```

AWQ 跑完大约 6 分钟，输出目录里除了权重还有一份 config.json，量化参数全部落盘。这份配置上线时要原样搬进 vLLM 启动参数，少一个字段就加载失败。

### 4.2 精度数字背后的差异

三种方案的完整指标如下，全部在同一张卡上复测三遍取中位数，避免偶发抖动污染结论。

| 方案 | 显存占用 | 困惑度 | C-Eval | 解码速度 |
| --- | --- | --- | --- | --- |
| FP16 基线 | 15.4GB | 8.21 | 68.6% | 28 token/s |
| GPTQ 4bit | 5.9GB | 8.36 | 67.9% | 47 token/s |
| AWQ 4bit | 5.8GB | 8.41 | 67.5% | 49 token/s |

困惑度层面 GPTQ 略优，AWQ 只差 0.05，肉眼完全无感。C-Eval 两者都掉了不到 1 个点，符合预期。

真正拉开差距的是长文本与代码。我拿 20 条千字级内部报告实测，GPTQ 偶发重复段落，AWQ 表现更稳。

反过来，AWQ 在数学应用题上偶发算错，GPTQ 没有这个问题。差异都集中在特定模式，单一指标根本测不出来。

看生成样例要站在业务角度：客服话术、字段抽取要比对结构完整性，不能只盯着连贯度打分。

结构化抽取我额外建了 30 条评测用例，比对 JSON 字段的键是否齐全。FP16 全对，GPTQ 错 1 条，AWQ 错 2 条，差距依旧在误差范围内。

我还单独测了代码补全：GPTQ 生成的缩进与括号更规范，AWQ 在长函数体里偶发缺右括号，两条样本就能复现。

为了排除偶然性，每个样本我重复生成 3 次，总计 60 条输出，由两位同事独立标注，不一致的条目我亲自复看。标注成本高，但换来的结论经得起质疑。

结论没有悬念：量化选型不存在绝对赢家，必须用自己业务的测试集复测一遍，再决定上线哪一版。

## 五、推理加速与显存收益分析

显存收益立竿见影，从 15.4GB 直接掉到 6GB 左右，服务能原地把并发翻一倍。

速度实测我固定输出 256 token，统计端到端解码吞吐，排除首 token 的排队干扰。

```python
import time
from transformers import AutoModelForCausalLM, AutoTokenizer

tok = AutoTokenizer.from_pretrained("Qwen/Qwen2-7B-Instruct")
model = AutoModelForCausalLM.from_pretrained(gptq_path).cuda()

prompt = "请写一段 Python 快速排序，并分析时间复杂度"
inputs = tok(prompt, return_tensors="pt").to("cuda")
t0 = time.time()
model.generate(**inputs, max_new_tokens=256)
print(f"{256 / (time.time() - t0):.1f} token/s")
```

测速前必须预热三次，否则第一个 batch 的 CUDA kernel 编译时间会污染数字，我测过差距能到 30% 以上。

预热之外，测速机与压测机要分开。我的第一版实验在同一容器里又测速又压测，内存被激活占用挤占，吞吐曲线全是毛刺，换成独立容器后数字立刻干净了。

batch=8 压力测试：FP16 在 1024 输出长度下直接 OOM，两个量化版本稳定运行，显存峰值 9.2GB。

提速来自两处：权重变小降低了访存压力，4090 上的反量化 kernel 基本接近零开销。

显存明细也清楚：权重 4.3GB、KV cache 约 3.2GB、激活与 context 约 1.7GB，合计与压测峰值 9.2GB 吻合，24GB 的卡还剩一半余量。

双卡场景我额外跑过一次 tensor parallel 测试，batch 提到 16，延迟只涨 8%，显存压力彻底消失。流量再翻倍时，这是现成的扩容路径。

量化后权重体积从 15.4GB 降到约 4.3GB，PCIe 带宽压力同步下降，这对双卡以下的小规模部署尤其友好。

换 vLLM 上线时只需要在配置里声明量化方式，启动参数写成 JSON 便于版本管理。

```json
{
  "model": "/models/qwen2-7b-awq",
  "quantization": "awq",
  "gpu_memory_utilization": 0.85,
  "max_model_len": 4096,
  "tensor_parallel_size": 1
}
```

vLLM 加载 AWQ 模型时会按配置文件里的 quantization 字段检查权重格式，声明不一致直接拒绝启动，这个坑我在第七节细说。

首 token 延迟也测了：量化后从 620ms 降到 480ms，主要收益来自 KV cache 计算路径更短。

长上下文场景收益更大：输入 2048 token 时，预填充阶段耗时下降 32%，压测曲线整体右移。

如果只看单 token 生成，量化收益没那么显眼；但线上负载是混合长度混合并发的，综合下来平均延迟下降四成以上，这是业务侧能直接感知的变化。

首 token 延迟受调度影响大，我按 P50 与 P95 两个分位分别记录，避免单次冷启动样本骗人。量化在两种分位下都稳定快于 FP16，这才敢写进结论。

## 六、校准集质量与敏感层分析

### 6.1 校准样本量实验

我把校准样本量从 32 拉到 256，控制其它条件不变，观察两个方案的困惑度曲线。

| 校准样本数 | GPTQ 困惑度 | AWQ 困惑度 |
| --- | --- | --- |
| 32 条 | 8.59 | 8.45 |
| 128 条 | 8.36 | 8.41 |
| 256 条 | 8.34 | 8.39 |

AWQ 的曲线很平，32 条就能用；GPTQ 对样本量明显敏感，低于 128 条时误差补偿明显失真。

这个实验解释了网上争论：有人说 GPTQ 好有人说 AWQ 好，大概率是校准集数量不同。

顺带记一笔，128 条时 AWQ 的校准耗时已经超过 GPTQ 一倍；样本量翻倍后差距进一步拉大。若追求最短交付链路，AWQ 的低数据成本优势会被时间成本吃掉一部分。

校准集质量同样关键。我曾经把带 HTML 标签的爬虫文本混进去，两个模型同时输出乱码。

去重和打乱也不能省。重复样本会让激活统计偏斜，敏感通道识别跟着跑偏。

字符串处理同样要留意：统一去 BOM、统一换行符、过滤空行与纯标点行。有一轮我把 Windows 导出的样本直接喂进去，BOM 字符混进首行，激活统计被污染，排查半天才定位。

为保证结论可复现，我把校准集导出成 JSON 打了哈希，实验记录里随时能还原当时的每一批样本。

样本来源配比也有记录：客服对话 120 条、错误日志 60 条、API 文档 40 条、通用问答 36 条。错误日志占比不能太高，否则模型过度学习异常语料，推理语气明显偏冷。

### 6.2 敏感层定位方法

排查精度问题时，我用逐层替换法找最敏感的网络层：把量化权重逐层换回 FP16，看困惑度变化。

```python
def sensitivity_map(q_state, fp_state, layer_names):
    result = {}
    for name in layer_names:
        backup = q_state[name].clone()
        q_state[name].copy_(fp_state[name].data)   # 换成 FP16
        result[name] = compute_ppl(q_state, tok, val)  # 变化越大越敏感
        q_state[name].copy_(backup)                # 恢复量化权重
    return sorted(result.items(), key=lambda x: -x[1])
```

逐层替换法看着慢，但 7B 模型跑完也就 20 分钟，得到的是整张敏感性热力图，比猜几层省心得多。

实测最敏感的是模型深层的 mlp 投影层，注意力层反而皮实。这解释了 AWQ 保通道策略为何有效。

定位结果还有一个用法：如果必须退到 3bit，优先给敏感层分配 4bit，整体损失能压住一半。

注意混合精度只在支持 per-layer 位宽的框架下可用，比如 GPTQ 的 custom 位宽表。AWQ 生态目前不支持这种粒度，动手前先确认推理端是否接得住。

我把敏感性得分按层号画成曲线，深层的两个波峰与 AWQ 识别出的高影响通道高度重合，交叉验证了两套方法的一致性。

敏感性分析还能指导混合精度。我手动把前 10 名敏感层提到 8bit，其余保持 4bit，困惑度从 8.41 回到 8.29，显存只多占 0.3GB，接近白捡的精度。

## 七、六个高频坑的复盘总结

本轮实验踩过的坑不少，挑影响最大的六个记录下来，防止下次重蹈覆辙。

| 坑位 | 现象 | 根因与对策 |
| --- | --- | --- |
| 1 | 量化后输出乱码 | 校准集混入 HTML 标签，换领域文本后恢复 |
| 2 | 推理反而变慢 | 位宽过低搭配大 group，改回 g128 后提速 |
| 3 | triton 编译失败 | 4090 上使用 use_triton=False 走 cuda 后端 |
| 4 | 长文本无限重复 | 输出长度超限叠加重复惩罚，两者需同时调整 |
| 5 | PPL 合格业务崩 | 单测指标不敏感，必须补任务级测试集 |
| 6 | vLLM 拒绝加载 | group size 与 desc_act 声明不一致，统一后恢复 |

第 2 条值得展开。我图省事把 group_size 开到 256，位宽压到 3bit，精度确实没崩，但速度比 FP16 还慢。

原因不难理解：位宽越窄反量化计算量越大，访存节省被计算开销吃掉了，阈值就在 4bit 附近。

第 3 条是环境坑。triton 后端在 4090 上编译经常报错，换 cuda 后端后一次通过，速度几乎没有差别。

第 4 条与系统设计相关：我的服务默认 repeat_penalty 1.0，长输出时退化成重复循环，量化只是放大暴露了它。

修复时我把 repeat_penalty 调到 1.15，同时把输出上限从 2048 收到 1536，重复率从 35% 降到 2% 以下，两个参数缺一不可。

第 5 条最值钱。我一度看到 PPL 只差 0.15 就准备上线，结果内部问答命中率掉了整整 2 个百分点。

从那以后我定了一条铁律：PPL 只做初筛，上线与否必须看任务级指标，且要保留人工抽样的复核环节。

还有一个隐蔽的坑：量化产物是 safetensors 格式，有人习惯用 pickle 加载，直接报不兼容。统一走 from_pretrained 或对应量化库的加载入口，不要自己反序列化。

## 八、上线前必做的检查清单

看完全部数据，我的选型结论是：显存紧、batch 大选 AWQ；追求上限精度选 GPTQ；两者都想要就各存一份轮询。

轮询方案听起来奢侈，实际成本很低：同一份校准集多跑一次离线量化，多占用几百 MB 磁盘，换来的是随时切换的弹性。

切换成本也不高：vLLM 启动时带上新的模型路径即可，服务编排里加一个环境变量位。线上最终配置是默认 AWQ、预留 GPTQ 镜像，两条路随时可切。

上线前我按下面这张清单逐项过，缺一项都不允许发版。

| 检查项 | 验收标准 | 验证方式 |
| --- | --- | --- |
| 显存峰值 | 小于 8GB | 压测中记录 nvidia-smi |
| 业务指标 | 掉点不超过 1% | 50 条标注集回归 |
| 长文本稳定性 | 无重复循环 | 千字输出人工抽检 |
| 并发回归 | batch=8 无 OOM | 压测脚本跑 30 分钟 |
| 量化参数 | 与推理端声明一致 | 打印 quant_config 核对 |
| 回滚预案 | FP16 镜像就绪 | 标记版本可一键切换 |

还有两个容易被忽略的点：监控要加显存与推理延迟两条曲线，灰度放量按 10%、50%、100% 三档走。

灰度观察期我建议不少于两天，覆盖一个完整的业务周期。周末与节假日的流量形态差异大，代表不了平时，这一点在量化验证上同样适用。

灰度期间我盯着延迟分位数，P95 一度从 1.1s 跳到 1.4s，查下去是偶发 CPU 抢占，与量化无关，但差点误杀方案。

预算核对更直观：量化前单实例月成本约 2600 元，量化后同一张卡扛住全部流量，每月省 1300 元以上，反复实验的人力开销四十天就赚回本。

量化不是玄学，是工程。先定指标，再跑对照，最后由业务数据拍板。这条路我替你们先踩了一遍。