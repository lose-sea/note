# vLLM 推理加速实战：PagedAttention 与吞吐优化

> 线上服务压测到并发 16，显卡利用率 91%，显存还剩 10GB，p99 却从 1.2s 飙到 8.7s。
> 我以为加并发就能救回来，调大等待队列后直接 OOM，十分钟内挂了两次。
> 后来把推理引擎换成 vLLM，看懂 PagedAttention 的物理块分配，同一张 A10 撑住了三倍流量。
> 这篇把我从第一起事故到最终上线踩过的坑、用过的参数、量出来的数字全部写出来，照着抄能少走一周弯路。

## 一、一次压测事故把我逼进源码

### 1.1 事故当时的现象

那是一次周五下午的例行压测，模型是 Qwen2-7B-Instruct，bf16 权重约 14GB，跑在单卡 A10 24GB 上。推理框架还是老式的 HF Transformers pipeline，带一点手工批处理。

并发 8 时一切正常，单请求约 3.2s，显存占用 15GB 上下。并发翻倍到 16，GPU 利用率冲到 91%，第一眼看上去挺健康。但平均首 token 延迟从 480ms 涨到 2.1s，p99 直接 8.7s，线上监控一片飘红。

我第一反应是并发不够，把 pipeline 的等待队列调大，显存占用以肉眼可见的速度爬到 22.8GB，然后整卡 OOM，服务十分钟内挂了两次。

监控面板上显存曲线是阶梯状爬升的，每来一批请求就跳一截。查代码才发现，框架按 max_length 上限一次性预留，请求一多，预留在同一秒全部落盘，曲线自然像跳崖。

### 1.2 三步定位到显存瓶颈

事后冷静下来，我用三条命令把现场还原了一遍：

```bash
# 第一步：看显存总量与空闲，确认没有别的进程抢卡
nvidia-smi --query-gpu=memory.total,memory.used,memory.free \
  --format=csv,noheader --loop=1

# 第二步：按进程精确定位，排除 CUDA context 之外的内存
nvidia-smi --query-compute-apps=pid,used_memory,name --format=csv

# 第三步：单请求采样，对比稳态与峰值占用
nsys profile --trace=cuda,nvtx -o prof_golden python run_one_request.py
```

复现结果很打脸：基准进程只用了 14.9GB，剩下的约 8GB 是并发压测时动态膨胀出来的。权重 14GB 是死的，涨出来的全是 KV Cache。7B 模型每生成一个 token 就要 128KB 的 KV 缓存，16 路并发、每路 2048 token 上限，HF 一次性按上限预留，膨胀速度比我预期的快一倍。

那一刻我意识到，问题不在业务代码，在推理框架对 KV Cache 的分配策略。

### 1.3 为什么最后选了 vLLM

选型时我对比了四个方案，各有侧重，列成一张表方便决策：

| 方案 | 上手成本 | 吞吐 | 生态贴合度 | 我的结论 |
| HF pipeline | 低 | 基准 | 最高 | 只做原型 |
| vLLM | 低 | 高 | OpenAI 兼容 | 主力选择 |
| TGI | 中 | 高 | HuggingFace 系 | 备选 |
| TensorRT-LLM | 中高 | 最高 | NVIDIA 系 | 深度优化再上 |

决定性的三条理由：vLLM 文档最全，踩坑贴基本都有现成答案；接口是 OpenAI 兼容格式，业务代码一行不用改；prefix caching 对固定 system prompt 的线上场景收益最直接。

TGI 在我们集群的接入成本更高，TensorRT-LLM 编译链太重，留到性能榨汁阶段再考虑。选型文档写了两页，结论一句话：先跑通，再优化，别一上来就背最重的引擎。

## 二、KV Cache 是怎么被吃掉的

### 2.1 传统 KV Cache 的浪费

去读源码之前，我先算了一笔账。HF 的做法是为每个请求在显存里预留一整段连续空间，大小按 max_length 上限一次申请，不管实际生成多少 token。三块浪费就这样产生了：

先把每 token 的 KV 开销算清楚：7B 共 32 层，每层一组 KV heads，共 8 组、每组 head_dim 128，bf16 每元素两字节，单个 token 就要 32 × 8 × 128 × 2 = 128KB。2048 token 的长请求就是 256MB 一路，并发一放大，这个数乘起来非常吓人。

| 浪费类型 | 传统做法 | 典型后果 |
| 内部碎片 | 按 max_len 预留连续区间 | 平均利用率不足一半 |
| 外部碎片 | 空闲显存零散分布 | 想扩容凑不齐整块 |
| 预留浪费 | beam search 也按整条算 | 并发稍大就 OOM |

三块加起来，实测显存浪费超过五成。也就是说我那张 A10 里，真正干活的只有一半内存，另一半在排队等机会。

### 2.2 分页表与物理块

vLLM 的做法像操作系统管理内存：把 KV Cache 切成固定大小的物理块，每块装 16 个 token，随用随分。逻辑上连续、物理上散落，每个请求维护一张 block table，记录逻辑位置到物理块的映射。

这个设计在论文里叫 PagedAttention，核心就一句话：显存分配从「一口价预定」变成「按需按块」。请求写满一块再申请下一块，生成几个 token 就占几个块，不再有预留浪费。

### 2.3 三个层面的收益

收益体现在三个层面，我都量化过：

- 显存按需分配，内部碎片几乎清零，同等显存能放进两倍多的请求
- 多请求共享前缀：system prompt 相同的请求复用同一批物理块，写时才拷贝
- 相同的显存能跑更大的 batch，GPU 利用率更满，单位时间完成更多请求

完整流程串起来是这么走的：

```mermaid
flowchart LR
    A["请求进入调度器"] --> B{"物理块充足?"}
    B -- "是" --> C["直接写入空闲物理块"]
    B -- "否" --> D["从显存池申请新块"]
    C --> E["更新 block table"]
    D --> E
    E --> F["Prefill 整段计算"]
    F --> G["Decode 逐 token 流式输出"]
```

换引擎后的第一组对比数据：同样 200 条日志离线推理，HF 耗时 13 分钟，vLLM 4 分 20 秒，吞吐提升约 3.2 倍，显存峰值反而低了 2GB。

### 2.4 块表映射的直观例子

看一个具体例子。某请求已生成 40 个 token，块大小 16，它在显存里占 3 个物理块，但这些块散落在整卡不同角落，物理上并不连续。

块表把逻辑位置和物理位置縫在一起，长这样：

| 逻辑块号 | 物理块号 | 装载内容 |
| 逻辑块 0 | 物理块 7 | token 0 ~ 15 |
| 逻辑块 1 | 物理块 3 | token 16 ~ 31 |
| 逻辑块 2 | 物理块 12 | token 32 ~ 39 |

decode 每生成一个 token，先查块表定位物理块，写满 16 个再从空闲池申请新块，表里补一行。旧数据从头到尾不需要搬动。

这跟操作系统分页是同一个思路。我调试显存问题时把块表长度当探针：请求很多但块表很短，说明分配紧凑、显存健康；块表快速增长而空闲池见底，说明该降并发上限了。

### 2.5 显存账本的记账经验

权重和 KV Cache 六四开是一条健康线。权重占比超过六成，说明长度或并发给得太小，显存白白闲着；KV 超过四成，说明配置太激进，长尾请求一来就可能打穿池子。

我线上挂了一条采样监控，每两小时记一次 KV cache 使用率，超过 85% 就告警，连续三次告警就把并发上限调低两成。别等 OOM 才反应，KV 分配是动态的，从吃紧到打穿往往不到一分钟。

## 三、三步装好 vLLM 环境

### 3.1 版本与显存匹配

装环境第一课是版本对齐。我踩过的坑：vLLM 0.5.x 配 CUDA 11.8 的镜像跑 7B 没问题，换 34B 就报 flash-attn 版本冲突。后来固定成 vLLM 0.6.3 + CUDA 12.1 + PyTorch 2.3.1 这一套组合，再没出过兼容问题。

升级版本务必先读 release notes。vLLM 有大版本改过参数名，旧教程写法会直接报参数不存在，我升 0.7 时被 --swap-space 改名坑了一个晚上。

### 3.2 启动命令与参数

```bash
# 方式一：官方镜像，最省心
docker pull vllm/vllm-openai:v0.6.3

# 方式二：pip 安装，先把 CUDA 版本对齐
pip install vllm==0.6.3 torch==2.3.1 \
  --index-url https://download.pytorch.org/whl/cu121
```

启动 OpenAI 兼容服务：

```bash
vllm serve Qwen/Qwen2-7B-Instruct \
  --gpu-memory-utilization 0.90 \
  --max-model-len 8192 \
  --max-num-seqs 64 \
  --dtype bfloat16 \
  --port 8000
```

启动日志里出现 Engine driver 就绪字样才算真正起来，启动一般 30 秒到两分钟。卡在 Load model 超五分钟，先查权重下载与磁盘 IO，再回来动参数。

几个关键参数的分工，我做了个速查表：

| 参数 | 默认值 | 作用域 | 我的建议 |
| --gpu-memory-utilization | 0.90 | 留给权重与 KV 的比例 | 单卡 0.92，多卡 0.88 |
| --max-num-seqs | 256 | 连续批处理的并发上限 | 按权重与 KV 实测调整 |
| --max-model-len | 模型原生长度 | 单请求长度上限 | 业务实际长度的 1.2 倍 |
| --enable-prefix-caching | false | 前缀复用开关 | 固定 system prompt 时打开 |

起服务之前先想清楚要 8K 还是 32K 上下文，这直接决定 KV Cache 能分多少并发。

### 3.3 健康检查与最小试跑

服务起来先别急着上压测，一条最小请求验证链路，五分钟能定位七成的问题：

```bash
curl -s http://127.0.0.1:8000/v1/models
curl -s http://127.0.0.1:8000/v1/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"Qwen/Qwen2-7B-Instruct","prompt":"你好","max_tokens":16}'
```

第一跳看 /v1/models 返回的模型 id 对不对，第二跳看输出是不是合法中文。输出乱码查 tokenizer 与 dtype，请求 500 查 KV 空间与队列上限，连接超时查端口与防火墙。

三步排除掉搭建问题再进压测，否则性能数据里混着环境噪音，白白折腾一晚上。

## 四、离线批量推理的正确姿势

### 4.1 离线批处理三写法

离线批处理我试过三种写法：最朴素的循环逐条请求、线程池并发、以及 vLLM 自带的 LLM.generate。前两种不是慢就是容易把显存挤爆，最终稳定用的是官方批量接口：

```python
from vllm import LLM, SamplingParams

llm = LLM(
    model="Qwen/Qwen2-7B-Instruct",
    gpu_memory_utilization=0.90,
    max_model_len=8192,
)

# 400 条日志一次喂进去，内部自动做连续批处理
prompts = [
    "把这条日志归类并给处理建议：%s" % line.strip()
    for line in open("logs.txt", encoding="utf-8").read().splitlines()[:400]
]
params = SamplingParams(temperature=0.2, top_p=0.9, max_tokens=256)

outputs = llm.generate(prompts, params)
for out in outputs[:3]:
    print(out.outputs[0].text[:60])
```

实测 400 条日志、7B bf16、单卡 A10，总耗时 260 秒，解码吞吐 92.4 tokens/s。同样的数据旧框架跑了 13 分钟，差距就是快三倍的原因。

为什么不用线程池并发？线程池同时起多个 prefill，等于把显存当共享变量抢，OOM 只是时间问题。官方批量接口在引擎内部统一调度，不会超分也不会打锁，这是我踩过 32 线程并发跑到一半整卡 OOM 之后才得出的结论。

### 4.2 日志与指标解读

跑完引擎会打印一份 JSON 指标，别只扫一眼就关掉，里面全是诊断信息：

```json
{
  "requests": 400,
  "avg_prefill_throughput": 5120,
  "avg_decode_throughput": 92.4,
  "num_generation_tokens": 68211,
  "elapsed_seconds": 260,
  "tokens_per_second": 262.4
}
```

我判断是否合格的顺序：先看 tokens_per_second 是否接近同卡型社区基准，再看 decode 吞吐有没有掉到个位数。如果 decode 只有 20 出头，八成是 batch 没打满，或者 max_tokens 给得太长。

### 4.3 失败重试与结果落盘

批量生成整体保序，单条失败会拖累整片。我的做法是分片重试：每片 100 条，失败重试三次，退避按 5 秒起、倍数递增，三次仍失败就把这批 prompt 单独写进 failed.txt，不与成功结果混在一起。

落盘用逐条追加而不是整体覆盖。批量任务一跑就是十分钟，中途断电或手动重跑，append 模式至少保住已完成的部分，文件名带时间戳方便对账。重试间隔别设成 0，连续失败时显存池还没回收完，立刻重跑只会再挂一次。

## 五、在线服务的吞吐怎么压

### 5.1 压测脚本怎么写

在线服务上线前必须压测。我写了个 60 行不到的轻量脚本，满足三件事：可控并发、可控总量、能出 p99：

```python
import json, time, threading, urllib.request

URL = "http://127.0.0.1:8000/v1/completions"

def call(sem, lat):
    body = json.dumps({
        "model": "Qwen/Qwen2-7B-Instruct",
        "prompt": "讲一个数据库索引失效的例子，200 字",
        "max_tokens": 300,
    }).encode()
    req = urllib.request.Request(URL, data=body,
        headers={"Content-Type": "application/json"})
    t0 = time.time()
    urllib.request.urlopen(req, timeout=60).read()
    lat.append(time.time() - t0)
    sem.release()

sem, lat = threading.Semaphore(32), []
for _ in range(300):        # 总量 300
    sem.acquire()
    threading.Thread(target=call, args=(sem, lat)).start()
while len(lat) < 300:
    time.sleep(0.5)
lat.sort()
print("p99=%.2fs avg=%.2fs" % (
    lat[int(299 * 0.99)], sum(lat) / len(lat)))
```

压测结果要分档记录：8、16、32、48 并发各跑一轮，别只报一个数。我实测从 8 到 48 并发，QPS 从 4.1 涨到 9.2，但 TTFT 的 p99 从 420ms 涨到 3.4s，这条曲线直接决定要不要扩容。

读结果别只看平均值，平均值会把长尾藏得干干净净。我固定记录 p50、p95、p99 三个分位点：p99 比 p50 高四倍以上，说明某个环节在排队，最常见的元凶是 prefill 与 decode 抢调度权。

### 5.2 TTFT 与 TPOT 指标

吞吐不是唯一指标，线上体验看两个延迟指标：

| 指标 | 含义 | 我压测时的红线 |
| TTFT | 首 token 延迟 | 并发 16 时 p99 小于 800ms |
| TPOT | 每个输出 token 间隔 | p95 小于 50ms |
| QPS | 每秒完成请求数 | 作为横向扩容依据 |

TTFT 差通常是排队太久，TPOT 差通常是 batch 过大或量化过狠。两个都差，先怀疑显存没给够。

### 5.3 压测曲线怎么读

压测报告读法比写法重要。我画四条曲线：QPS 随并发、TTFT p99 随并发、TPOT p95 随并发、显存占用随 batch。

判断规则很朴素：QPS 还在涨且 TTFT 稳，说明有裕量，继续加并发；QPS 见顶而 TTFT 暴涨，说明排队到了拐点，加并发没意义，要么扩卡要么限长度。

我调优后 32 并发进入平台期，QPS 稳定在 11 左右，TTFT 却悄悄抬头。查日志发现 prefix caching 命中率掉到 40%，原来是不同请求的前缀并不一致。把公共 system prompt 抽进模板层、去掉时间戳这类易变字段后，命中率回到 92%，TTFT 曲线重新躺平。

### 5.4 监控面板怎么搭

线上我盯着三块区域：GPU 利用率、KV 池水位、请求分位点。三块缺一不可，单看任何一块都会被错觉欺骗。

GPU 利用率高不代表健康，它可能是在给一堆注定超时的长请求烧电；KV 水位低也不代表安全，也许只是还没到流量高峰。真正出问题的信号，往往藏在两个指标背离的时刻。

我搭了一套五分钟粒度的看板，告警规则就三条：KV 使用率持续超 85%、TTFT p99 连续三分钟超 800ms、解码吞吐掉到峰值的六成以下。每条告警都带当时的并发与命中率快照，省去半夜起来翻日志。

## 六、连续批处理与抢占调度

### 6.1 连续批处理原理

传统批处理是整批同进同出，最慢的一个拖住整批人，末尾 GPU 算力白费三成。vLLM 的连续批处理每轮 iteration 都重新盘点，生成完的请求立刻腾位置，新一轮 prefill 马上补进来，GPU 永远在跑。

预填充与解码是两个世界：prefill 计算密集，整段 prompt 一次性算完；decode 访存密集，一次只吐一个 token。连续批处理的好处，是把两种特征的请求混在一轮 iteration 里跑，算力与带宽同时被填满，空闲窗口被削平。

三种策略放一起对比更清楚：

| 策略 | 调度动作 | 特征 |
| 静态批处理 | 整批同进同出 | 末尾算力浪费约三成 |
| 流式批处理 | 完成的先走 | 平均延迟降四成 |
| 连续批处理 | 每轮动态增删 | 吞吐最高，需要抢占兜底 |

### 6.2 抢占的两张底牌

batch 太满总有人排队，显存不够时引擎要赶人。赶人分两种：swap 是把 KV Cache 挪到 CPU 内存，回来再搬；recompute 是直接丢掉缓存，重新算 prefill。前者省算力费带宽，后者省带宽费算力。

我的配置长这样：

```yaml
# vllm serve 对应参数的 yaml 形态（离线脚本也可用）
scheduler:
  max_num_seqs: 64             # 单轮最多并行序列
  max_num_batched_tokens: 4096 # 单轮最多处理的 token 数
  preemption_mode: recompute   # 缺显存先淘汰再重算
  swap_space_gb: 4             # CPU 换出预留空间
  enable_prefix_caching: true  # 相同前缀只 prefill 一次
```

swap_space_gb 别贪大。我试过 16GB，结果是 CPU 先成瓶颈，换入换出反而把 TPOT 拉高一倍。recompute 对短前缀场景更划算。

### 6.3 从日志判断抢占发生

引擎日志里出现 preempt 字样就说明在抢占。连续批处理本来就要排队，偶尔抢占正常；一秒钟出现多次，说明 max-num-seqs 开太大，或者 swap 空间给得太小。

我的调参规则是看抢占频率：每小时超过 10 次，就把并发上限降 8 路，直到回到个位数。日志里出现 shrink 同样要警惕，它意味着批次被折半，对长上下文请求的分位数影响比想象中大。

## 七、把吞吐提上去的三个参数

### 7.1 最大并发数的计算

三个参数里最核心的是并发上限，它不是拍脑袋定的，是按显存账算出来的：

```python
gpu_mem = 24 * 1024**3             # A10 24GB
weight = int(7.5 * 1024**3)        # 7B bf16 权重加开销约 7.5GB
kv_budget = int(0.90 * gpu_mem) - weight   # 约 13.6GB 给 KV
per_token = 2 * 32 * 8 * 128 * 2   # 层 32、KV heads 8、head_dim 128
                                   # bf16 两字节，得 128KB/token
max_len = 8192
max_seq = kv_budget // (per_token * max_len)
print("并发上限约", max_seq)        # 按 7B 算出 13，实测对上了
```

注意这个公式算的是理论上限。我最后没开满，留了两成余量给长尾请求，防止某路长文把池子打穿。业务侧再给一个 max tokens 上限，防止单请求无限生成。

max-num-seqs 调大不等于一定更快，还要看单轮 token 预算。4096 的预算里塞 64 路短请求绰绰有余，换成清一色长请求就会互相挤压。我以监控里的 avg_decode_throughput 为准做反馈微调，涨不动了就回头砍并发。

我的调参是增量式的，一次只动一个参数，别同时改三四个。某次我把并发从 32 提到 64，又把前缀缓存打开，同时换了量化，出了问题时根本不知道是哪个改动惹的祸。单变量实验虽然慢，但每次都能留下干净结论，一周下来参数表就有了完整地图。

### 7.2 三个参数的组合拳

最终上线的参数组合：gpu-memory-utilization 0.90、max-num-seqs 64、enable-prefix-caching 打开。调整前后的对比我都留着：

| 配置 | QPS | TTFT p99 | 显存峰值 |
| 旧框架 | 3.2 | 2.1s | 22.8GB |
| vLLM 默认 | 8.7 | 610ms | 18.2GB |
| vLLM 调优 | 11.4 | 480ms | 19.5GB |

调优之后同样的流量，vLLM 这版只占了一卡的一半资源，另一张卡腾出来接别的业务。这不是玄学，是 KV Cache 按需分配加前缀复用带来的实打实的空间换时间。

### 7.3 量化与分块预填充的取舍

显存不够时第一个想到量化没有错，但别无脑上。AWQ 4bit 能把 7B 权重压到 4.5GB，代价是精度损失加解码吞吐约 8% 的下滑，对代码补全类任务影响明显，QA 类任务基本无感。

另一个容易忽略的是 chunked prefill：把长 prompt 的 prefill 切成小块，插进 decode 的间隙执行，长请求不再堵住大流量通道。代价是单请求 TTFT 变慢，适合离线长文，不适合低延迟小请求。我线上保持关闭，离线长文任务才开。

## 八、高频坑位与上线检查清单

### 8.1 六个高频坑避雷

开始列坑之前交代一句：下面六条我都是真金白银踩过的，每条对应一次线上告警或一个通宵。先看坑位，再看清单，最后才谈优化。

半年下来踩过的坑整理成一张表，每条都对应一次线上事故或一个通宵：

| 坑号 | 高频坑 | 症状 | 解法 |
| 1 | 权重 dtype 算错显存 | 一启动就 OOM | 按 bf16 记账，别按 fp32 |
| 2 | max-model-len 拉满 | KV 空间被占光 | 按业务长度的 1.2 倍设置 |
| 3 | 忘了开前缀缓存 | 同 prompt 反复 prefill | 打开 enable-prefix-caching |
| 4 | 压测只看 QPS | 首 token 抖到 5 秒 | 盯 TTFT 与 TPOT 分位点 |
| 5 | 多卡不加并行参数 | 单卡爆显存直接挂 | 配合 tensor-parallel-size |
| 6 | 升级不看 changelog | 参数名变了启动报错 | 先读 release notes 再升级 |

### 8.2 上线前检查清单

上线前我按这个清单过一遍，每一项都要有证据，不是口头的没问题：

| 检查项 | 通过标准 |
| 启动日志 | engine 就绪，无 CUDA OOM |
| 长上下文样例 | 8K 输入输出完整不截断 |
| TTFT p99 | 并发 32 时小于 800ms |
| TPOT p95 | 小于 50ms |
| 30 分钟连续压测 | 无 OOM、无明显掉速 |
| 回滚预案 | 旧镜像随时可拉起 |

PagedAttention 解决的从来不是单个请求的快，而是整卡资源怎么不浪费。把显存账算清楚，把并发控制住，vLLM 的吞吐提升是水到渠成的事。

回看这几次事故，最贵的教训不是参数选错，而是没有把显存分配当成头等指标来监控。引擎换对了，监控跟上了，剩下的就是把每天的量测数据存下来，下次压测直接跟历史基线比。

最后留一句给运维同学：vLLM 不是银弹，换引擎前先把自己的请求特征统计明白，平均长度、并发峰值、前缀重复率这三个数，决定你能从这篇优化里拿走多少收益。