# TensorRT-LLM 部署实战：引擎编译、FP8 加速与踩坑复盘

> 上个月做大促压测时，我们线上的 `Qwen2.5-32B-Instruct` 问答服务在并发冲到 48 的瞬间原形毕露：TTFT（首字延迟）从 320ms 一路飙升到 4.8 秒，P99 单字生成间隔掉到 95ms，客服同学直接把告警截图甩到了群里。
> 我们先尝试调高 vLLM 的显存占用比并升级版本，吞吐涨了 18%，但距高峰期目标还差一大截。咬牙把这套服务切到 `TensorRT-LLM + FP8` 之后，同样是两张 `H20 (96GB)`，吞吐翻了 2.15 倍，TTFT P95 稳稳压在 410ms 以内。
> 这篇文章完整复盘我们从版本锁定、FP8 量化校准、Engine 编译参数计算、Triton 编排到上线踩坑的全过程，所有数字与配置均来自真实工程验证。

## 一、从线上瓶颈到引擎编译选型

在决定上 TensorRT-LLM 之前，团队内部其实争论了整整两天。反对的声音很现实：PyTorch/vLLM 生态改个参数重启就行，TensorRT-LLM 编译一次引擎动辄 15～30 分钟，还绑定特定 GPU 架构，值得折腾吗？

答案取决于你的业务处于什么阶段。如果模型一周换三次、并发峰值不到 15，上引擎编译纯属给自己找罪受；但当主力模型基本冻结、每天烧着真金白银的 GPU 租金时，哪怕省下三分之一卡数，这笔账就非常划算。

### 1.1 高峰期的延迟抖动故障

大促预演那天我们跑了真实流量回放：平均输入 2,400 Token（带多轮历史和 RAG 片段），平均输出 380 Token。并发在 24 以内时，BF16 版 vLLM 表现丝滑；可一旦越过 40 并发，KV Cache 频繁触发抢占重算（Preemption），延迟曲线直接垂直抬头。

最扎心的是算了一笔资源账：按 BF16 维持 64 并发且 TTFT P95 < 600ms，我们需要扩到 4 台 2×H20 节点。而算力预算审批早就卡死了，原地扩容根本走不通，只能向推理引擎和低精度量化要性能。

### 1.2 三大推理框架横向对比

为了避免拍脑袋选型，我们在同一台 `2×NVIDIA H20 (96GB, SM90)` 上拉齐了三套主流框架做了初筛评估：

|对比维度|vLLM (BF16)|SGLang (FP8)|TRT-LLM (FP8)|
|---|---|---|---|
|首次上线|15 分钟即用|30 分钟|4～6 小时（含编译）|
|跨卡迁移|极低|低|高（须按 SM 重编）|
|前缀缓存|自动前缀缓存|RadixAttention|支持 KV 复用|
|峰值吞吐|基准 1.0×|1.55×～1.75×|1.95×～2.25×|
|算子融合|Triton/FlashAttn|融合度高|CUTLASS 深度融合|
|排障门槛|低，Python 栈|中低|高（C++ 引擎日志）|

最终我们的策略非常务实：**探索期模型和长尾实验继续留在 vLLM，核心高流量且版本冻结的主干模型迁往 TensorRT-LLM + FP8**。两者统一挂在 OpenAI 兼容网关后面，按模型路由，互不绑架。

### 1.3 何时不建议上引擎编译

踩完一轮坑后，我反而更建议大家先问自己三个问题：主力模型是否至少稳定运行 30 天以上？显卡是否为 Hopper（SM90）或 Ada（SM89）等原生支持 FP8 的型号？团队是否有人愿意维护一套独立的 Engine 构建流水线？

如果这三个问题里有两个答「否」，老老实实用 vLLM 或 SGLang 反而是更高 ROI 的选择。老款 A100/V100（SM80/SM70）压根没有原生 FP8 Tensor Core，强上 FP8 不仅收益有限，还会平白增加量化误差。

## 二、编译环境与模型版本锁定策略

TensorRT-LLM 给新人上的第一课，通常就是无休止的依赖冲突：CUDA 驱动小版本差一点、`tensorrt` 与 `tensorrt-llm` 不匹配、`mpi4py` 链接报错，甚至容器里跑通的引擎换台宿主机就报 `cudaErrorUnsupportedPtxVersion`。

整个构建与上线链路如果拆清楚，其实是一个非常干净的单向流水线，如下图所示：

```mermaid
flowchart LR
    A["HF 原始权重 (BF16)"] --> B["生产 Prompt 校准集"]
    A --> C["quantize.py (FP8 量化)"]
    B --> C
    C --> D["FP8 Checkpoint"]
    D --> E["trtllm-build 编译引擎"]
    E --> F["model_repository (.engine)"]
    F --> G["Triton + Inflight Batching"]
    G --> H["精度门禁与灰度切流"]
```

记住这个铁律：**权重、量化脚本版本、TRT-LLM 镜像版本、宿主机 CUDA 驱动最低要求、目标 GPU 的 SM 架构**，这五要素必须作为一个不可变制品（Immutable Artifact）绑定发布。

### 2.1 驱动与镜像版本对齐规则

最省事的方法绝对不是自己 `pip install tensorrt_llm` 硬凑环境，而是直接锁定 NVIDIA 官方发布的 NGC / TRT-LLM Release 镜像标签。下面是我们在常见卡型上的版本与架构对照备忘：

|GPU 型号|架构/SM|FP8 核心|推荐量化|驱动底线|
|---|---|---|---|---|
|H100/H200|Hopper/SM90|支持 e4m3|W8A8+FP8 KV|>=535.x|
|H20 (96GB)|Hopper/SM90|支持 e4m3|W8A8+FP8 KV|>=535.x|
|L20/L40S|Ada/SM89|支持 e4m3|W8A8+FP8 KV|>=535.x|
|A100/A800|Ampere/SM80|不支持|AWQ/FP16|>=525.x|

注意：每次升级镜像大版本后，**必须重新执行量化和编译**。旧版本生成的 `.engine` 文件没有跨版本 ABI 兼容保证，启动时直接报 `deserializeCudaEngine failed` 是常态。

### 2.2 跨卡型不可移植的硬约束

我们早期犯过一次低级错误：开发机是两张 `L20 (SM89)`，图省事在开发机把引擎编好打包塞进镜像，推到生产 `H20 (SM90)` 集群直接启动崩溃。原因很简单，`trtllm-build` 会在编译期把 kernel 针对当前卡的 SM 架构与共享内存容量深度特化。

所以我们的 CI 规定：**编译节点必须与目标推理节点同 GPU 型号、同张量并行度（TP）**。在执行量化或编译之前，流水线强制先跑一遍环境自检脚本：

```bash
#!/usr/bin/env bash
set -euo pipefail
nvidia-smi --query-gpu=name,compute_cap,memory.total,driver_version --format=csv
python3 -c "import torch, tensorrt_llm as trt; \
  print('torch:', torch.__version__, 'cuda:', torch.version.cuda, \
        'trtllm:', trt.__version__, 'gpus:', torch.cuda.device_count())"
python3 -c "import torch; caps = set(torch.cuda.get_device_capability(i) for i in range(torch.cuda.device_count())); \
  assert len(caps) == 1 and next(iter(caps)) >= (8, 9), f'FP8 需要 SM89+ 且同卡型: {caps}'"
```

别小看这短短几行断言，它帮我们拦截过混插卡宿主机和老旧驱动节点两次上线事故。

### 2.3 多阶段构建的缓存规划

生产镜像千万别把编译缓存、原始 BF16 权重和几十 GB 的 `.safetensors` 中间文件全塞进去，那样单镜像体积会飙到 140GB，拉取一次要 20 分钟。我们采用的做法是：**基础运行镜像锁定版本 + 独立制品仓存放 `.engine`**，启动时通过对象存储或共享只读 PVC 挂载。

下面是一个精简版的运行时 `Dockerfile` 示例，只固化依赖版本和系统调优变量，不打包超大模型文件：

```dockerfile
FROM nvcr.io/nvidia/tritonserver:24.10-trtllm-python-py3
LABEL maintainer="llm-infra" trtllm.target_sm="sm90"

ENV DEBIAN_FRONTEND=noninteractive \
    PYTHONUNBUFFERED=1 \
    TRTLLM_LOG_LEVEL=WARNING \
    OMPI_ALLOW_RUN_AS_ROOT=1 \
    OMPI_ALLOW_RUN_AS_ROOT_CONFIRM=1

RUN pip install --no-cache-dir \
    "prometheus-client==0.21.0" \
    "tiktoken==0.8.0" \
    "datasets==3.0.1" \
    && rm -rf /tmp/* /var/tmp/*

WORKDIR /opt/serving
```

把镜像和 `.engine` 拆开之后，运行时镜像控制在 18GB 以内，遇到引擎参数微调时只需重传对应目录的引擎文件，回滚时间从 20 分钟压缩到了 90 秒。

## 三、FP8 量化校准与精度门禁设计

很多人对量化的印象还停留在 INT4 掉点严重，不敢碰线上问答模型。实际上在 Hopper 架构上，FP8（尤其是 `E4M3` 动态范围配合合理的缩放因子校准）对 32B 以上指令微调模型的损伤极小，往往在肉眼几乎无感的水平。

前提是：**校准数据集不能随便抓几百条英文维基百科敷衍**，必须贴合你的真实业务分布。

### 3.1 权重与 KV 缓存分开量化

量化不是一刀切，我们可以分别决定权重（Weight）、激活值（Activation）和 KV Cache 的精度。以 `Qwen2.5-32B-Instruct` 跑在 `2×H20 (96GB)` 为例（64 层，GQA `kv_heads=8`，`head_dim=128`），单 Token BF16 KV 占 256 KB，FP8 KV 仅占 128 KB：

|精度组合|单卡权重|万 Token KV|有效 KV 容量|相对吞吐|
|---|---|---|---|---|
|BF16 全精度|~32.5 GB|~2.50 GB|~40 万 Token|1.00×|
|FP8 W+BF16 KV|~16.5 GB|~2.50 GB|~52 万 Token|1.48×|
|FP8 W8A8+KV|~16.5 GB|~1.25 GB|~106 万 Token|2.15×|
|AWQ+BF16 KV|~9.0 GB|~2.50 GB|~58 万 Token|1.72×|

数据非常直观：对显存带宽和容量双受限的长上下文场景来说，**把 KV Cache 也压到 FP8 是收益放大器**。总容量直接从 40 万 Token 翻到 106 万 Token（2.6× 以上），高峰期再也不用靠频繁抢占重算苟活。

### 3.2 校准集抽样与防漂移

我们第一次做 FP8 校准时图省事，直接用了官方默认示例里的 `cnn_dailymail` 英文新闻集。结果上线评测发现：中文日常对话没问题，但涉及我们内部 JSON 工具调用与财务表格抽取时，字段漏填率升高了 3.7%。

后来我们改为从近 7 天脱敏生产日志里按长度分桶分层抽样 **512 条**，覆盖短问句、多轮 RAG 长文、代码与严格 JSON Schema 输出。脚本逻辑很简单，关键是控制好各桶比例：

```python
import json, random
from pathlib import Path

def build_calib(src: str, dst: str, n_total: int = 512, seed: int = 42):
    rng = random.Random(seed)
    bk = {"short": [], "mid": [], "long": [], "tool": []}
    for ln in Path(src).read_text("utf-8").splitlines():
        r = json.loads(ln)
        k = "tool" if r.get("is_tool_call") else ("short" if len(r["prompt"]) < 600 else ("mid" if len(r["prompt"]) < 2400 else "long"))
        bk[k].append(r)
    out = []
    for k, q in {"short": 128, "mid": 192, "long": 112, "tool": 80}.items():
        rng.shuffle(bk[k]); out.extend(bk[k][:q])
    Path(dst).write_text("\n".join(json.dumps(x, ensure_ascii=False) for x in out[:n_total]), "utf-8")
```

准备完校准集后，用 TensorRT-LLM 自带的 `quantize.py` 执行 FP8 导出，同时开启 `kv_cache_dtype fp8` 和 `tp_size 2`（直接在量化阶段按目标并行度切分，避免二次转换出错）：

```bash
python3 /opt/TensorRT-LLM/examples/quantization/quantize.py \
  --model_dir /models/Qwen2.5-32B-Instruct \
  --dtype bfloat16 \
  --qformat fp8 \
  --kv_cache_dtype fp8 \
  --calib_size 512 \
  --calib_dataset /data/calib_prod_512.jsonl \
  --calib_max_seq_length 4096 \
  --tp_size 2 \
  --output_dir /models/qwen25-32b-fp8-tp2
```

注意 `--calib_max_seq_length` 别设得太小（比如默认 512），否则长文本激活值的极端离群点校准不到，上线处理 8K 上下文时容易出现偶发乱码或重复输出。

### 3.3 精度回归评测的三道门禁

量化完千万别只看一眼 `ppl`（困惑度）就发版。我们给每个 FP8 引擎定了三道硬门禁，全部通过才允许进入 Triton 编译验收：

第一道是 **客观基准集**：用内部 600 道业务选择题与 RAG 问答集对比 BF16，准确率下降绝对值必须 ≤ 0.8%。第二道是 **结构化格式率**：200 条函数调用/JSON 输出用例里，严格合法 JSON 占比下降不得超过 0.5%。第三道是 **长文稳定性**：构造 8K 与 16K 长度的大海捞针检索测试，避免 FP8 KV 在超长位置出现注意力坍塌。

实测下来，`Qwen2.5-32B-Instruct` 配合业务校准集后，客观准确率只波动了 `-0.23%`，JSON 合法率甚至保持一致（99.0% vs 99.0%），完全达到替换 BF16 的标准。

## 四、Engine 构建参数与显存预算

进入 `trtllm-build` 阶段后，最容易让人晕头转向的是几十个参数。其实真正决定性能和生死线的核心参数不到 8 个。编译一次 32B 模型大约要 14 分钟，提前算好显存账能省掉无数次重编返工。

### 4.1 上下文与批大小上限计算

很多新手一上来就把 `--max_seq_len` 设到模型标称的 `32768`，同时 `--max_batch_size 256`、`--max_num_tokens 32768`。编译期虽然侥幸通过，运行期却因为临时激活缓冲区（Activation Workspace）把显存吃掉大半，真正留给 KV Cache 的空间少得可怜。

正确的做法是从业务分布 P99 倒推硬上限：如果 99.5% 的请求输入 ≤ 6,144、输出 ≤ 2,048，那把 `--max_seq_len` 卡在 `8192`（而不是盲目开满 32K）能显著压缩工作空间并提速。下面这段是我们实际跑稳的构建命令：

```bash
trtllm-build \
  --checkpoint_dir /models/qwen25-32b-fp8-tp2 \
  --output_dir /engines/qwen25-32b-fp8-tp2-8k \
  --gemm_plugin fp8 \
  --gpt_attention_plugin auto \
  --paged_kv_cache enable \
  --remove_input_padding enable \
  --context_fmha enable \
  --use_fp8_context_fmha enable \
  --max_batch_size 128 \
  --max_input_len 6144 \
  --max_seq_len 8192 \
  --max_num_tokens 16384 \
  --workers 2
```

注意 `--max_num_tokens` 这个极其关键的参数：它控制单个 Inflight 批次里同时处理的 Prefill + Decode 总 Token 数。设太大容易在突发长 Prompt 时触发 OOM 或拖垮正在 Decode 的请求首字延迟；在 `2×H20` 上设为 `16384`（开启 chunked context）是我们压测后甜点位。

### 4.2 张量并行与通信拓扑选择

有人问：FP8 权重只有 32.5GB，单张 96GB 的 H20 明明放得下，为什么还要上 `TP=2`？我们实测对比过 `TP=1` 和 `TP=2`：

虽然 `TP=1` 没有卡间 AllReduce 开销，但在并发 48 以上时，单卡计算算力和显存带宽很快触顶，TTFT P95 会劣化到 780ms。而两张 H20 之间走 900 GB/s NVLink，做 `TP=2` 几乎感受不到通信瓶颈，反而把显存带宽与计算核心翻倍，TTFT 直接压到 380ms。

核心参数取舍汇总如下，建议编译前对照自己的卡型微调：

|参数名|推荐取值|影响维度|副作用说明|
|---|---|---|---|
|`--gemm_plugin`|`fp8`|矩阵乘加速|误设可能回退 FP16|
|`--remove_input_padding`|`enable`|消变长填充浪费|不开算力浪费超 40%|
|`--paged_kv_cache`|`enable`|分页显存管理|支撑高并发动态调度|
|`--use_fp8_context_fmha`|`enable`|Prefill 阶段加速|TTFT 降约 22%，须 SM89+|
|`--max_num_tokens`|`16384`|单批 Token 预算|过大挤占 KV 显存|
|`--workers`|等于 `tp_size`|并行编译线程|耗时缩短近半|

### 4.3 动态批处理显存分配

Engine 编好只是第一步，真正上线运行时决定是否 OOM 的，往往是 Triton 里 `kv_cache_free_gpu_mem_fraction` 这个参数。默认 `0.90` 在有些机器上非常激进：当多并发突然涌入长 Prompt 时，如果 NCCL 通信缓冲区或 CUDA 上下文临时扩了一两 GB，就会立刻报 `CUDA out of memory`。

我们线上的保守黄金值是 **`0.85`**（给 CUDA 运行时与临时峰值留出约 14GB/卡的安全垫）。同时打开 `enable_chunked_context: true`，允许把一个 6,000 Token 的超长 Prefill 拆成多块穿插在 Decode 中间算，彻底根治「一个长请求进来、所有短请求集体卡顿 1 秒」的毛病。

## 五、Triton 编排与动态批处理调优

TensorRT-LLM 官方生产级服务通常配合 Triton Inference Server 使用。初次接触 `model_repository` 的同学往往被四个子目录搞懵，其实职责划分很清晰，而且千万别把 `tokenizer` 逻辑硬写进客户端。

### 5.1 模型仓库目录与模板约定

下面就是我们线上 `Qwen2.5-32B-FP8` 的标准 Triton 仓库结构与关键配置说明：

```text
model_repository/
├── preprocessing/          # Python Backend：分词与模板拼接
│   ├── config.pbtxt
│   └── 1/model.py
├── tensorrt_llm/           # TRT-LLM Backend：加载引擎与 KV
│   ├── config.pbtxt        # decoupled=True, inflight_fused_batching
│   └── 1/                  # rank0.engine, rank1.engine, config.json
├── postprocessing/         # 流式 detokenize 与 stop_words
│   └── 1/model.py
└── ensemble/config.pbtxt   # 串联 pre -> trtllm -> post
```

这里重点盯住 `tensorrt_llm/config.pbtxt` 里的三项设置：`gpt_model_type` 设为 `inflight_fused_batching`；`decoupled` 设为 `true`（否则不支持流式逐 Token 返回）；`max_tokens_in_paged_kv_cache` 通常留空，让运行时根据 `kv_cache_free_gpu_mem_fraction: 0.85` 自动算最大值。

### 5.2 调度队列与超时保护设置

如果外部流量突然打来 300 并发，没有排队上限的服务会把所有请求全塞进内存，最终要么超时雪崩、要么拖死健康检查。我们在 K8s Deployment 里严格限定了 `/dev/shm` 共享内存（多卡 NCCL 通讯极其依赖它）、启动探针容忍窗口与优雅停机时间：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: qwen32b-trtllm-fp8 }
spec:
  replicas: 2
  template:
    spec:
      terminationGracePeriodSeconds: 60
      containers:
        - name: triton
          image: registry.internal/llm/triton-trtllm:24.10-v2
          resources:
            limits: { nvidia.com/gpu: "2", memory: "160Gi" }
          volumeMounts:
            - { name: dshm, mountPath: /dev/shm }
            - { name: engines, mountPath: /engines, readOnly: true }
          startupProbe:
            httpGet: { path: /v2/health/ready, port: 8000 }
            periodSeconds: 10
            failureThreshold: 36
      volumes:
        - name: dshm
          emptyDir: { medium: Memory, sizeLimit: "16Gi" }
```

特别注意 `dshm` 共享内存给了 `16Gi`：默认 Docker/K8s 的 `/dev/shm` 只有 **64MB**，双卡跑起 TensorRT-LLM 的 Python Backend + NCCL 后几分钟就会触发 `Bus error` 崩进程。还有 `startupProbe` 给足了 360 秒，因为把 32GB 的引擎从磁盘读进显存加初始化 CUDA Graph 大约需要 45～90 秒。

### 5.3 流式输出与中断回收机制

线上对话业务几乎全是 SSE 流式输出。一个容易忽视的隐患是：用户在网页上点了「停止生成」或者直接关掉标签页，如果网关没有把取消信号往下透传到 Triton 的 `decoupled` 响应流，GPU 还会傻乎乎继续把剩余 1,000 个 Token 算完。

我们在前置 OpenAI 兼容代理层做了连接关闭监听：一旦客户端断开 TCP 连接，立即向 Triton gRPC 流发 `cancel` 并清理请求槽位。上线后单这一项优化，就替我们省下了约 9% 的无效 Decode 算力。

## 六、基准压测结果与成本收益账本

工程优化不能靠体感吹牛，必须拉同一套压测流量、同一批硬件做背靠背对比。压测工具我们用 `genai-perf` 结合内部真实回放脚本，每档并发预热 20 个请求后连续压测 5 分钟取稳态值。

### 6.1 压测场景与指标口径统一

所有数据统一基于输入正态分布均值 2,400 Token（P99 5,600）、输出均值 380 Token（`ignore_eos=false`）、流式模式测量。门禁阈值提前写成 JSON 配置文件固化在仓库里，避免每次升级「挪球门」：

```json
{
  "model": "Qwen2.5-32B-Instruct",
  "hardware": "2x NVIDIA H20 96GB (SM90, NVLink)",
  "workload": { "input_mean": 2400, "output_mean": 380, "concurrency": 64 },
  "gates": {
    "ttft_p95_ms_max": 600,
    "tpot_p95_ms_max": 45,
    "min_total_tok_per_sec": 1800,
    "max_eval_acc_drop_pct": 0.8,
    "max_json_invalid_delta_pct": 0.5
  },
  "result_fp8_pass": true
}
```

### 6.2 BF16 与 FP8 对比

下面这张表记录了同一台 `2×H20` 节点在 32、64、96 并发下的硬核实测数据，你可以清楚看到 TensorRT-LLM + FP8 在中高并发区间的碾压优势：

|方案与并发|吞吐(tok/s)|TTFT P50|TTFT P95|TPOT P95|抢占次数|
|---|---|---|---|---|---|
|vLLM BF16 @32|890|285ms|510ms|38.2ms|0|
|vLLM BF16 @64|1,045|940ms|3,420ms|74.5ms|27|
|TRT BF16 @64|1,410|420ms|860ms|46.8ms|4|
|TRT FP8 @64|2,248|215ms|408ms|28.4ms|0|
|TRT FP8 @96|2,612|310ms|575ms|33.9ms|0|

64 并发下，`TRT-LLM FP8` 相比原来的 `vLLM BF16`：**总输出吞吐提升 2.15 倍，TTFT P95 从 3.42 秒砍到 408ms（降幅 88%），抢占重算直接归零**。哪怕把并发拉到 96，依然稳稳跑在 SLO 绿线以内。

### 6.3 单百万 Token 成本测算

按企业包月租用一台双卡 H20 节点折合小时成本约 28 元、高峰低谷综合有效利用率 55% 估算：迁移前每输出 100 万 Token 的 GPU 硬件成本约 13.5 元；迁移到 TensorRT-LLM + FP8 并合并掉一半冗余节点后，单百万 Token 硬件成本降到了约 **6.2 元**。

这一项改动一年替部门省下小几十万 GPU 租金，也终于让当初嫌「编译太麻烦」的同事闭嘴真香了。

## 七、线上常见的六个高频坑与复盘

下面这六个坑都是我们拿线上告警和熬夜重编换来的，按出现频率从高到低整理成复盘表：

|编号|高频坑现象|真实根因|修复方案|
|---|---|---|---|
|坑 1|启动报 `Bus error` 崩掉|`/dev/shm` 仅 64MB|挂载内存盘设为 `16Gi`|
|坑 2|开发机引擎上生产崩溃|SM89 与 SM90 不通用|同卡型编译 + SM 断言|
|坑 3|长文乱码或 JSON 漏字段|英文校准集且长度过小|业务 512 条，长度 4096|
|坑 4|突发长文报 `CUDA OOM`|KV 比例 0.90 过高|调至 `0.85` 开分块|
|坑 5|短请求被大请求拖卡 1s|未开 chunked context|开分块，预算 `16384`|
|坑 6|客户端停止后仍烧算力|断连未透传 cancel|网关触发 gRPC cancel|

排查启动报错只吐一行 `FAILED` 时，先把 `TRTLLM_LOG_LEVEL` 调成 `INFO`，90% 原因都在倒数二十行里。

## 八、上线前检查清单与回滚预案

|序号|检查项|推荐标准|验证手段|
|---|---|---|---|
|1|架构镜像匹配|同 SM、同版本标签|CI 断言|
|2|校准集留痕|512 条含工具/长文|元数据|
|3|精度门禁|准确率≤0.8%，JSON≤0.5%|评测报告|
|4|显存分块|比例 `0.85` 开分块|零 OOM|
|5|共享内存探针|shm>=16Gi 探针 360s|YAML 审|
|6|取消透传|断连 1s 内停 Decode|抓包监控|
|7|SLO 达标|64 并发 TTFT<=600ms|压测报告|
|8|灰度回滚|留 vLLM，30s 切回|演练记录|

我们的灰度节奏是先切 5% 非核心流量跑满 24 小时，重点盯两样东西：**业务 Badcase 反馈率**和**连续 24 小时显存水位曲线**（排除缓慢泄漏）。确认无异样后再按 20% → 50% → 100% 放量，老的 vLLM 节点至少保留热备 7 天不急着销毁。

回到开头那个问题：TensorRT-LLM 确实比 vLLM 重不少，编译链和版本锁定都需要老老实实下功夫。但只要把这套标准流程固化进 CI，它就是目前在 Hopper/Ada 卡上把单位算力榨干最稳妥的武器之一。
