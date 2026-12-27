# LLM 多卡张量并行实战：TP 与 PP 切分及 NVLink 通信瓶颈

> 上个月我们把一个 70B 参数的推理服务从测试机搬上生产集群，明明都是 8 张 80GB 显卡，吞吐却直接掉到了预期的三分之一。排查了整整一个下午，才发现调度器把模型跨节点切成了 TP=8，每次前向传播都在吃 PCIe 和以太网的尾延迟。
>
> 多卡并行从来不是把参数改大就能线性加速的魔法。这篇文章结合我们的实测数据，把 TP/PP 切分逻辑、NVLink 拓扑判定、显存配比公式以及 NCCL 通信瓶颈定位一次讲透。

## 一、单卡装不下后的多卡并行困局

### 1.1 一次慢推理故障复盘

我们的基准模型是 70B 级别，按 BF16 权重计算光静态参数就要 140GB 左右，加上激活值和生产 16K 上下文的 KV Cache，单张 80GB A100 或 H100 根本装不下。即使上 INT4 量化，高并发批处理下显存余量依然捉襟见肘。

故障发生那天，运维同事在测试集群验证单机 8×A100 跑得很顺，平均首字延迟（TTFT）稳定在 420ms，解码吞吐接近 1800 tok/s。到了生产环境，因为单台宿主机当时只剩 4 张空卡，平台自动把两个节点的 4 卡拼成了一个逻辑集群。

服务虽然启动成功了，但压测时 GPU 利用率长期停在 28% 到 35% 之间，功耗也远低于正常满载水平。打开 `nccl` 调试日志一看，每生成一个 Token 都要穿过两台机器之间的 TCP 网卡同步数十次张量。

那次事故之后，团队定了一条铁律：多卡部署前必须先画拓扑图、再定并行维度，绝不允许把张量并行盲目跨出高带宽域。如果集群调度平台支持拓扑感知，务必在作业声明里显式锁定同一台高带宽域宿主机。

### 1.2 显存带宽与通信边界

想避开多卡踩坑，得先搞清“为什么卡多了反而更慢”。大模型推理分为 Prefill（计算密集）和 Decode（访存与通信密集）两个阶段。

Decode 阶段每吐出一个新 Token，都要把整层权重读一遍，并把各卡上的局部结果聚合回来。此时如果算子本身只算 0.3ms，但卡间同步花了 1.2ms，显卡有八成时间都在原地干等。

这就是为什么很多团队发现：把 `TP` 从 4 盲目扩到 8，首字计算稍微快了一点，但单用户解码速度（TPOT）甚至不升反降。多卡切分的本质，是在“单卡显存容量、计算并行度、集合通信延迟”三者之间找平衡点。

| 并行方式 | 切分对象 | 通信原语 | 通信频次 | 推荐互联介质 | 主要瓶颈 |
| --- | --- | --- | --- | --- | --- |
| 数据并行 DP | 输入样本批次 | AllReduce(训练)/无(推理) | 低（每步一次或零） | 以太网/IB 均可 | 单卡必须放得下全量模型 |
| 张量并行 TP | 单层矩阵行列 | AllReduce / AllGather | 极高（每层 2 次） | 机内 NVLink / NVSwitch | 卡间同步延迟与小包开销 |
| 流水线并行 PP | 按 Transformer 层 | Send / Recv 点对点 | 低（仅 stage 边界） | IB / RoCE 跨机网络 | 流水线气泡与首尾不均 |
| 专家并行 EP | MoE 专家子网络 | AllToAll | 高（路由层每步触发） | NVLink + 高带宽 IB | 路由负载倾斜拖慢整体 |

看懂这张表，后面所有切分决策就有了锚点：高频同步的放在最快的链路上，低频点对点的才往跨机网络上放。

## 二、张量并行与流水线切分原理

### 2.1 行列切分与同步开销

张量并行（TP）的核心思想，是把单个 Transformer 层里庞大的线性投影矩阵拆成多块，每张卡各算一部分。

在 FFN（前馈网络）里最经典的是“先列切、再行切”。第一层 Linear 按输出列切分，每张卡独立完成激活函数（如 SiLU/GeLU）而无需通信；第二层 Linear 按输入行切分，各卡算出局部结果后再做一次 `AllReduce` 求和。

Attention 层也是类似套路：按注意力头（Head）切分 Q、K、V 投影，多头结果拼回后经过 O 投影再做一次 `AllReduce`。注意这里有一个硬约束：切分度 `TP` 必须能整除模型的 `num_key_value_heads`，否则像 GQA 模型就会出现头分配不均甚至直接报错。

算下来，一个 80 层的 70B 模型，每生成一个 Token 光 `AllReduce` 就要触发 160 次。只要每次同步多耗 50 微秒，单 Token 延迟就会凭空多出 8 毫秒。

### 2.2 层级切分与气泡损耗

流水线并行（PP）的思路温和得多：不拆单个矩阵，而是把 80 层按顺序切成几段。例如 `PP=2` 时，Stage 0 负责第 0~39 层，Stage 1 负责第 40~79 层。

两段之间不需要全员同步，只需要在边界处把隐藏状态激活值通过 `Send/Recv` 发给下一段。通信量比 TP 小一个数量级，而且只发生在少数几个切分点上。

但 PP 也有自己的阿喀琉斯之踵，就是“流水线气泡”（Pipeline Bubble）。如果同时来的请求不够多（微批次数量 `M` 太小），当 Stage 0 算完把数据交给 Stage 1 时，Stage 0 就只能闲着等下一批；在推理低并发场景下，气泡占比会直接拉高单请求延迟。

此外，如果只做了简单平均切层（比如 80 层对半切），别忘了 Stage 0 还要承担 Embedding 词表查表，Stage 1 要承担最后的 LM Head 输出投影，往往导致两段显存和耗时并不完全对称。

在我们的线上实践中，遇到首尾负载失衡时，通常不会机械地对半切分，而是给包含词表或输出头的那一段少分两层。比如 80 层模型在两段流水线下改为前段 39 层、后段 41 层，或者按实测单层耗时微调，让两段的显存峰值尽可能接近。

同时还要关注推理框架的调度策略。传统静态批处理在流水线并行下气泡非常刺眼，而连续批处理配合分块预填充之后，后续请求能持续填满前序阶段留下的空隙，流水线利用率才会真正贴近理论上限。

## 三、卡间互联拓扑与通信路径解析

### 3.1 带宽实测与拓扑差异

同样写着“8 卡服务器”，不同机型内部的走线差异巨大。SXM 模组通过 NVLink/NVSwitch 全互联，卡间点对点带宽动辄几百 GB/s；而便宜的 PCIe 卡很多只能走 CPU Root Complex 或 PCIe Switch，跨 NUMA 节点时还要绕行 QPI/UPI 链路。

每次接手一台新机器，我第一件事不是跑模型，而是先看拓扑矩阵。下面这条命令能直接暴露所有卡之间的真实通道类型。

```bash
nvidia-smi topo -m
nvidia-smi nvlink --status | head -n 20
python3 -c "import torch; print([torch.cuda.can_device_access_peer(0,i) for i in range(torch.cuda.device_count())])"
```

在输出矩阵里，最值得警惕的是 `SYS`、`NODE` 和 `PHB` 这三个标记。只要看到两张卡之间标着 `SYS`，就说明通信必须绕过跨 CPU 互联，延迟往往比 `NV12` 高出一个数量级。

```text
        GPU0    GPU1    GPU2    GPU3    GPU4    GPU5
GPU0     X      NV12    NV12    NV12    SYS     SYS
GPU1    NV12     X      NV12    NV12    SYS     SYS
GPU2    NV12    NV12     X      NV12    SYS     SYS
GPU3    NV12    NV12    NV12     X      SYS     SYS
GPU4    SYS     SYS     SYS     SYS      X      NV12
GPU5    SYS     SYS     SYS     SYS     NV12     X
```

上面这种矩阵在双路 PCIe 混插或部分云厂商切分实例里特别常见。如果你看到 GPU0~3 是 `NV12`、GPU4~5 也是 `NV12`，但两组之间是 `SYS`，正确的切法一定是组内做 TP、组间做 PP 或独立起两个实例，而不是强行拉成 TP=6 或 TP=8。

### 3.2 跨机跨节点瓶颈定位

为了方便心里有数，我整理了一张常见互联介质的理论单向带宽与实战延迟量级表。

| 互联介质 | 单向峰值带宽(约) | 实测有效带宽 | 典型通信延迟 | 是否适合跨卡 TP |
| --- | --- | --- | --- | --- |
| PCIe Gen4 x16 | 32 GB/s | 22~26 GB/s | 15~25 us | 仅勉强支持 TP=2~4 |
| PCIe Gen5 x16 | 64 GB/s | 45~52 GB/s | 12~18 us | 适合轻负载 TP=2~4 |
| NVLink 3 (A100) | 300 GB/s(双向600) | 220~260 GB/s | 2~5 us | 极佳，机内 TP=8 首选 |
| NVLink 4 (H100) | 450 GB/s(双向900) | 340~390 GB/s | 1.5~3 us | 极佳，机内 TP=8 首选 |
| IB HDR/NDR (跨机) | 25~50 GB/s | 18~42 GB/s | 3~8 us(+协议栈) | 不建议 TP，适合 PP/DP |
| 普通万兆以太网 | 1.25 GB/s | 0.9~1.1 GB/s | 50~150 us | 严禁 TP，仅勉强做 PP |

这张表能解释八成以上的“配置没问题但速度不对”。只要把一次 `AllReduce` 的实际流量除以上表的有效带宽，再乘以层数，就能大致算出理论通信下限。

```mermaid
flowchart LR
    subgraph NodeA["节点 A (NVLink 高带宽域)"]
        G0["GPU 0 (TP0)"] <-->|"NVLink 450GB/s"| G1["GPU 1 (TP1)"]
        G1 <-->|"NVLink"| G2["GPU 2 (TP2)"]
        G2 <-->|"NVLink"| G3["GPU 3 (TP3)"]
    end
    subgraph NodeB["节点 B (NVLink 高带宽域)"]
        G4["GPU 4 (TP0)"] <-->|"NVLink 450GB/s"| G5["GPU 5 (TP1)"]
        G5 <-->|"NVLink"| G6["GPU 6 (TP2)"]
        G6 <-->|"NVLink"| G7["GPU 7 (TP3)"]
    end
    NodeA ==>|"PP Send/Recv (IB/RoCE)"| NodeB
```

图里画出的 `TP=4, PP=2` 是跨机推理的黄金范式：高频的 `AllReduce` 被死死关在各自机器的 NVLink 域内，跨节点网线只传极少次数的隐藏状态激活值。

如果是以太网环境下的 RoCE 跨机部署，还要额外确认交换机已经正确开启无损流控与拥塞标记。否则一旦遇到多租户抢占带宽，偶发丢包重传就会让流水线边界的激活值等待时间突然拉长几倍，直接反映为用户端的输出卡顿。

## 四、混合并行切分与显存配比策略

### 4.1 显存拆解与配比计算

定并行数之前，一定要先拿纸笔算清三块显存：模型权重、运行时激活与框架开销、以及留给 KV Cache 的并发空间。

经验上，推理引擎启动后会预留约 10% 的安全余量（对应 vLLM 的 `gpu-memory-utilization=0.90`）。如果模型权重已经吃掉单卡显存的 80%，留给 KV Cache 的空间就只剩 10%，稍微来几条长上下文请求就会频繁触发抢占和换出，吞吐反而断崖式下跌。

我习惯在部署前跑一小段 Python 预算脚本，把不同 `TP × PP` 组合下单卡还能剩多少 KV 显存算出来。

```python
def estimate_kv_per_gpu(params_b: float, bytes_per_p: float, tp: int, pp: int,
                        vram_gb: float = 80.0, util: float = 0.90, act_gb: float = 4.5):
    weight_per_gpu = (params_b * bytes_per_p) / (tp * pp)
    usable = vram_gb * util
    kv_budget = usable - weight_per_gpu - act_gb
    return {
        "tp": tp, "pp": pp, "gpus": tp * pp,
        "weight_gb": round(weight_per_gpu, 1),
        "kv_gb": round(kv_budget, 1),
        "ok": kv_budget >= 12.0,
    }

for tp, pp in [(2, 1), (4, 1), (4, 2), (8, 1)]:
    print(estimate_kv_per_gpu(70, 2.0, tp, pp))
```

这段脚本把 `kv_budget >= 12.0` 设成健康底线。如果算出单卡可用 KV 不到 12GB，在高并发长文本场景下就应该果断增加卡数或启用 FP8/INT4 量化。

### 4.2 不同模型规模选型表

结合我们过去一年在 A100-80G、H100-80G 和 L20-48G 上的线上部署经验，总结出下面这份常见配比速查表。

| 模型规模(BF16) | 目标卡型 | 推荐并行配比 | 是否跨机 | 选型理由 |
| --- | --- | --- | --- | --- |
| 7B / 8B | A100 / L20 | TP=1, PP=1 (多副本 DP) | 否 | 单卡放得下且吞吐最高，零通信开销 |
| 14B / 32B | L20-48G | TP=2 或 TP=4, PP=1 | 否 | 同 NUMA 域内切分，保留充足 KV 空间 |
| 70B / 72B | 8×A100-80G (NVLink) | TP=4, PP=1 (开双副本) | 否 | 双副本吞吐常优于单实例 TP=8 |
| 70B / 72B | 2×4×A100 (跨机) | TP=4, PP=2 | 是 | TP 锁死机内 NVLink，跨机仅走 PP |
| 405B (FP8) | 2×8×H100-80G | TP=8, PP=2 | 是 | 单机放不下，用 2 机 NVSwitch 组合 |

特别提醒第三行：很多工程师拿到一台 8×A100 机器跑 70B BF16，本能地就设 `TP=8`。但我们实测发现，如果是高并发中等上下文（输入 2K、输出 512），起两个 `TP=4` 副本配合负载均衡，往往比单个 `TP=8` 吞吐高出 18% 以上，因为 `AllReduce` 规模减半且单机调度更灵活。

还有一点经常被忽略，就是量化精度与并行度的联动关系。当你把 70B 模型从全精度半浮点换成八位浮点后，静态权重直接砍半，原先必须八卡才能装下的服务，现在四卡就能留出非常充裕的键值缓存空间，通信损耗也会同步下降一半。

不过量化并不总是稳赚不赔。如果模型本身很小或者并发极低，解量化算子的额外开销反而可能抵消访存带宽节省；因此每次切换量化格式时，都要连同切分度一起做端到端基准对比，不要想当然地只改一个参数就上线。

## 五、推理引擎与集合通信参数调优

### 5.1 启动参数与亲和绑定

选好切分配比后，启动命令里的细节参数决定你能不能跑满理论带宽。下面是一组我们在 vLLM 跨双机（每机 4 卡）场景下稳定运行的参数模板。

```bash
vllm serve /models/qwen2.5-72b-instruct \
  --tensor-parallel-size 4 \
  --pipeline-parallel-size 2 \
  --gpu-memory-utilization 0.90 \
  --max-model-len 16384 \
  --max-num-batched-tokens 8192 \
  --max-num-seqs 128 \
  --distributed-executor-backend ray \
  --enable-chunked-prefill \
  --port 8000
```

这里有三个容易被忽略的开关。第一是 `--enable-chunked-prefill`，它把超长输入拆成小块和 Decode 混批算，能显著缓解 PP 模式下的流水线气泡和尾延迟尖刺。

第二是 `--max-num-batched-tokens`，别盲目拉到 32768，否则一个长请求就会把整个 stage 的算力占满，拖垮同批所有短请求。第三是在 Kubernetes 环境里一定要配齐共享内存 `/dev/shm` 和拓扑亲和策略。

```yaml
apiVersion: v1
kind: Pod
spec:
  containers:
    - name: vllm-worker
      resources:
        limits: { nvidia.com/gpu: "4" }
      volumeMounts:
        - { name: dshm, mountPath: /dev/shm }
      env:
        - { name: NCCL_DEBUG, value: "WARN" }
        - { name: NCCL_IB_DISABLE, value: "0" }
        - { name: NCCL_P2P_LEVEL, value: "NVL" }
  volumes:
    - name: dshm
      emptyDir: { medium: Memory, sizeLimit: 16Gi }
```

容器默认 `/dev/shm` 只有 64MB，NCCL 和 PyTorch 多进程通信经常启动时直接报 `Bus error` 崩掉，挂载 16GB 内存盘能省掉一半诡异的启动故障。

### 5.2 环境变量避坑指南

排查完硬件拓扑后，再检查 NCCL 环境变量。很多线上服务变慢，是因为镜像里遗留了开发机调试时加的 `NCCL_P2P_DISABLE=1` 或 `NCCL_IB_DISABLE=1`，悄悄把高速 NVLink 和 RDMA 关掉了。

```bash
# 仅在排障期开启 INFO，压测与生产务必改回 WARN 避免日志拖慢延迟
export NCCL_DEBUG=INFO
export NCCL_DEBUG_SUBSYS=INIT,NET
# 明确指定高速网卡名，避免误走 docker0 或管理口
export NCCL_SOCKET_IFNAME=eth0
# 强制关闭错误绕行时使用前先确认 IB 驱动健康
export NCCL_IB_HCA=mlx5_0,mlx5_1
export NCCL_IB_GID_INDEX=3
# PyTorch 显存碎片优化
export PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True
```

特别提醒一点：`NCCL_DEBUG=INFO` 只允许在排障窗口打开。它每次初始化和通信报错都会同步打印大量日志，长期开在生产环境里容易抖动延迟并撑爆磁盘。

除了集合通信环境变量，宿主机层面的内存页与进程亲和绑定同样值得关注。如果推理进程被操作系统随意调度到远端处理器核心，跨内存控制器的频繁拷贝也会把原本紧俏的首字延迟再拖慢几十毫秒，绑核启动在大型多卡节点上几乎是零成本优化。

## 六、通信瓶颈诊断与火焰图定位

### 6.1 集合通信测试基线

当推理速度不及预期时，不要急着改模型参数，先用 `nccl-tests` 把“是不是网络和卡间链路拖后腿”单独测出来。

```bash
# 单机 4 卡 AllReduce 基准（覆盖 Decode 小包到 Prefill 大包）
mpirun -np 4 --allow-run-as-root \
  ./build/all_reduce_perf -b 512K -e 128M -f 2 -g 1 -n 50
# 跨双机 8 卡通信带宽测试（确认走的是 IB 而非 TCP）
mpirun -np 8 -H nodeA:4,nodeB:4 --allow-run-as-root \
  -x NCCL_IB_DISABLE=0 -x NCCL_DEBUG=WARN \
  ./build/all_reduce_perf -b 2M -e 256M -f 2 -g 1 -n 50
```

重点盯住 `busbw`（总线带宽）这一列。在 A100 NVLink 机内跑 64MB~128MB 消息时，`busbw` 正常应落在 200 GB/s 以上；如果只有十几 GB/s，说明一定退回到了 PCIe 或者共享内存路径，根本不用再测上层模型。

同时也要看小包（512KB~2MB）的耗时。Decode 阶段批大小不大时，单次 `AllReduce` 的载荷往往只有几百 KB，此时瓶颈不是带宽上限，而是每次通信的启动延迟（Latency Bound）。

### 6.2 算子重叠与耗时拆解

如果硬件带宽没问题，第二步就是用 Nsight Systems（`nsys`）或 PyTorch Profiler 拉一条时间轴，看看“纯计算 Kernel”和“NCCL 通信 Kernel”谁占大头。

```python
import csv

def analyze_profile(csv_path: str):
    compute_ms = comm_ms = 0.0
    with open(csv_path, encoding="utf-8") as f:
        for row in csv.DictReader(f):
            name = row["Name"].lower()
            dur_ms = float(row["Duration (ns)"]) / 1e6
            if "nccl" in name:
                comm_ms += dur_ms
            else:
                compute_ms += dur_ms
    total = compute_ms + comm_ms
    print(f"compute={compute_ms:.1f}ms comm={comm_ms:.1f}ms "
          f"comm_ratio={comm_ms / max(total, 1e-6) * 100:.1f}%")
```

我们在实践中总结了一套经验阈值：Decode 阶段通信占比小于 20% 属于健康；落在 20%~35% 说明需要排查批大小或改用 TP=4 双副本；一旦超过 40%，继续堆同域 TP 几乎毫无收益，必须减少 TP 或升级互联。

## 七、压测吞吐对比与成本收益分析

### 7.1 四种配比实测数据

我们在相同型号的 8×A100-80G 硬件上，固定 70B BF16 模型、输入均值 2048 tokens、输出均值 512 tokens、并发 64，对比了四种切分和通信路径。

| 部署配比 | 互联路径 | TTFT P95(ms) | TPOT P95(ms) | 总吞吐(tok/s) | 通信耗时占比 |
| --- | --- | --- | --- | --- | --- |
| TP=8, PP=1 (单实例) | 机内 NVLink3 | 490 | 28.4 | 1,860 | 27.5% |
| TP=4, PP=1 (双副本) | 机内 NVLink3 | 440 | 26.1 | 2,210 | 16.2% |
| TP=4, PP=2 (跨双机) | 机内 NVLink + IB | 560 | 31.8 | 1,940 | 21.8% |
| TP=8, PP=1 (误走 PCIe) | PCIe + 跨 NUMA | 1,420 | 79.5 | 640 | 64.1% |

为了方便自动化回归，我们把每次压测结果统一归档成 JSON，并在发布流水线里做基线比对。

```json
{
  "model": "qwen2.5-72b-bf16",
  "cluster": "8xA100-80G-SXM",
  "config": { "tp": 4, "pp": 1, "replicas": 2 },
  "workload": { "in_tokens": 2048, "out_tokens": 512, "concurrency": 64 },
  "metrics": {
    "ttft_p95_ms": 440,
    "tpot_p95_ms": 26.1,
    "throughput_tok_s": 2210,
    "nccl_comm_ratio": 0.162,
    "gpu_mem_peak_gb": 70.8
  }
}
```

数据非常诚实：同是 8 张卡，选错通信路径会让吞吐蒸发掉七成；而在同样健康的 NVLink 机内，把单个 `TP=8` 拆成两个 `TP=4` 副本，总吞吐直接多赚 18.8%，还换来了单副本故障只影响一半流量的高可用收益。

### 7.2 延迟与成本取舍建议

实际拍板时，不要只盯着总吞吐一个数字。如果业务是实时语音对话，单用户要求 TPOT 稳定压在 20ms 以内，这时哪怕总吞吐略低，也可以考虑 `TP=8` 甚至上 FP8 量化换极致的单流延迟。

如果是离线文档总结、知识库批量抽取，吞吐每高 10% 就是实打实的 GPU 账单节省。此时优先用“最小能装下且 KV 余量够用的 TP”起多副本 DP，或者跨机用 `TP=机内满域 + PP=跨机层切`。

在容量规划上，我还建议给线上集群额外保留一份冷启动与故障演练记录。多卡实例每次拉起都要经历权重加载、分片校验和通信环握手，如果单副本切得过大，不仅故障波及面翻倍，遇到节点宕机后的恢复耗时也会让人非常难受。

反观拆分后的多副本架构，即便其中一组显卡出现硬件错误或显存掉卡，网关在几秒内摘除异常后端，另一组副本依然可以继续承接核心流量，把业务中断风险降到最低。这也是为什么我们在同等吞吐甚至略优时，始终优先推荐小粒度多副本的原因。

## 八、六个高频坑与上线前检查清单

### 8.1 六个高频故障踩坑

下面六个坑我们在多机多卡迁移中几乎都踩过，建议贴在部署规范的第一页。

| 序号 | 高频坑点 | 线上现象 | 根因分析 | 修复动作 |
| --- | --- | --- | --- | --- |
| 1 | TP 跨机或跨 SYS | GPU 利用率不足 35%，吞吐暴跌 | 高频 AllReduce 压垮低速链路 | TP 锁死 NVLink 域，跨机改走 PP |
| 2 | 头数不能整除 TP | 启动报维度不匹配或性能倾斜 | GQA 模型 KV 头数小于或除不尽 TP | 核对 `num_key_value_heads` 后选 TP |
| 3 | 容器 `/dev/shm` 过小 | NCCL 初始化阶段报 Bus error | 默认 64MB 共享内存不足 | 挂载 16Gi 以上内存卷 |
| 4 | 残留调试环境变量 | 明明有 NVLink 却走慢速 TCP | `NCCL_P2P_DISABLE=1` 等未清 | 上线前校验容器 env 并指定高速网卡 |
| 5 | 长期开启 INFO 日志 | P99 延迟周期性抖动、磁盘打满 | `NCCL_DEBUG=INFO` 同步刷盘 | 生产固定设为 `WARN` |
| 6 | 盲目拉满权重显存 | 高并发长文本频繁抢占与重算 | 留给 KV Cache 的余量不足 12GB | 提升切分度或量化，保证 KV 空间 |

### 8.2 上线前检查清单

每次把新的多卡 LLM 服务推向生产前，按这张表做一遍 10 分钟体检，能拦掉九成以上低级事故。

| 检查维度 | 检查项 | 验收标准 | 负责人 |
| --- | --- | --- | --- |
| 硬件拓扑 | 执行 `nvidia-smi topo -m` 确认 TP 域 | 同组 TP 卡间全为 `NV*`，无 `SYS` | SRE/平台 |
| 通信基线 | 运行 `all_reduce_perf` 校验总线带宽 | 64MB 包 `busbw` 达标机型理论 70%+ | 平台/推理 |
| 显存预算 | 计算单卡权重 + 激活 + KV 空间 | 单卡可用 KV Cache ≥ 12GB | 推理研发 |
| 容器配置 | 核对 `/dev/shm`、NCCL env 与亲和策略 | 共享内存 ≥ 16Gi，无禁用 P2P/IB 项 | SRE/K8s |
| 压测对比 | 对比单副本 TP=8 与多副本 TP=4 | 记录 TTFT/TPOT P95 与通信占比 | 测试/推理 |
| 监控与回滚 | 采集 GPU 利用率、显存、抢占率与延迟 | 显存 > 95% 或 TPOT 超阈即告警 | SRE/值班 |

多卡并行的调优顺序其实非常朴素：先看清卡间物理拓扑，再用 `nccl-tests` 验证裸带宽，最后才调整 TP/PP 配比和推理引擎参数。只要顺序不错，绝大多数“明明卡很多却跑不快”的悬案都能在一小时内水落石出。
