# GPU MIG 与时间片切分实战：小模型高密度部署与隔离权衡

> 我们曾把 6 个向量模型与 7B 小模型塞进同一张 A100，本想省下半张卡钱，结果一次离线索引突发把在线推理 P99 从 420ms 拖到 9.3 秒。
> 于是团队花三周做了 MIG 与时间片切分对比：既要小模型塞得密，又要邻居互不拖死。
> 下面把卡型规格、显存预算、编排方案和压测数据一次讲透。

## 一、小模型密度化的现实困局

去年我们重构站内知识库推理服务，业务侧同时上来了 Embedding、Reranker、查询改写和意图识别四个小模型，总参数量不到 12 亿。

单看显存，一张 24GB 的老卡似乎都装得下，但真正上到 A100 80GB 混部后，线上拷贝、流量抖动和一次索引全跑直接暴露了问题。

最惨的一次是晚上八点离线补库，Embedding 进程瞬间吃掉 28GB 显存并打满带宽，同卡的 7B 推理请求排队到 9 秒以上。

### 1.1 显存碎片的真实教训

最初我们用单进程多模型加载，用一个推理框架同时挂载四个权重。启动看着很省显存，实际每个模型都要留足临时激活和 CUDA 图缓存。

跑了两周后，显存利用率虽然显示 88%，但根本没有继续扩容的余地；更头疼的是某个模型报错崩溃，整个进程连带让全部接口不可用。

这就是高密度小模型部署的悖论：按峰值给每个模型单独留余量，卡会空一半；按均值硬挤在一张卡上，又极其脆弱。

### 1.2 为什么不能裸跑 MPS

有同事提议直接开 CUDA MPS，让多个进程共享同一张卡。MPS 确实能减少默认时间片切分带来的上下文切换开销，并发也有明显提升。

但 MPS 本质还是共用一个物理 GPU 内存池，只是把流并发做细了，没有硬件级的显存与错误隔离边界。

一旦某个子进程发生内存泄漏或非法访存，整卡上所有客户端都可能跟着阻塞甚至触发 Xid 错误。

所以问题变成：哪些模型可以靠逻辑切分共存，哪些必须用硬件 MIG 划出防火墙，切完之后又如何评估算力与带宽折损。

## 二、MIG 硬件切分与规格对照

要确保服务之间互不拖死，优先考虑 NVIDIA 的 Multi-Instance GPU 能力。它把单个物理 GPU 按 GPC、L2 缓存与显存控制器切成多个独立实例。

每个 MIG 实例拥有独立的显存地址空间、独立计算切片和独立故障域，对上层表现就像一张更小的独立显卡。

但它不是所有卡都支持：只有 A100、A30、H100、H20、H200 这类数据中心卡具备 MIG 能力，A10、L40S、L4 等卡无法开启硬件切分。

### 2.1 不同卡型的 MIG 矩阵

以 A100 80GB SXM 为例，芯片共有 7 个计算切片与 8 个显存切片，可组合出 1g.10gb、2g.20gb、3g.40gb、4g.40gb 和 7g.80gb 等规格。

注意显存切片和计算切片并非严格等比：3g.40gb 用了 3 份算力却拿了 4 份显存（40GB），适合显存吃紧但对算力要求不高的 Embedding 与 Reranker。

H100 80GB 类似，单切片约等于七分之一计算和八分之一带宽；H20 96GB 显存更大但 BF16 算力较低，典型切片按 12GB 显存步进。

实际建实例前必须用 `nvidia-smi mig -lgip` 查看驱动与固件暴露的合法配置，不同固件版本允许的组合可能存在细微差别。

| 卡型与显存 | 是否支持 MIG | 常见可用切片 | 典型用途 | 关键限制 |
|---|---|---|---|---|
| A100 80GB SXM | 支持 | 1g.10gb / 2g.20gb / 3g.40gb / 7g.80gb | 中小模型高密度混部 | 组合受切片对齐约束 |
| A100 40GB PCIe | 支持 | 1g.5gb / 2g.10gb / 3g.20gb / 7g.40gb | 向量模型与轻量化推理 | 单切片显存偏小 |
| H100 80GB SXM | 支持 | 1g.10gb / 2g.20gb / 3g.40gb / 7g.80gb | 7B 级高并发推理 | 需固件与驱动配合 |
| H20 96GB | 支持 | 1g.12gb / 2g.24gb / 4g.48gb / 7g.96gb | 长上下文 KV 密集场景 | 算力天花板低于 H 系 |
| A30 24GB | 支持 | 1g.6gb / 2g.12gb / 4g.24gb | 边缘与测试环境隔离 | 小切片容纳参数有限 |
| A10 24GB / L40S | 不支持 | 无硬件 MIG | 依赖 MPS 或时间片共享 | 无显存与故障隔离 |

### 2.2 显存带宽与算力折损

别以为 1g.10gb 就是 10GB 显存配十分之一性能。A100 80GB 原始 HBM2e 带宽约 2,039 GB/s，1g 切片只能拿到约八分之一，即 255 GB/s 左右。

这个比值非常关键：对 Embedding、Reranker 这类受带宽与批处理影响明显的模型，单切片吞吐往往按 1/8 线性衰减，而不是按 7 分之一。

计算上 1g 切片大约拥有 1/7 的 SM 数量，但还得扣掉驱动上下文、显存对齐以及频繁小批次带来的调度开销。

我们在 A100 上实测，单 7g.80gb 跑 7B AWQ 模型总吞吐约 2,150 tokens/s；拆成两个 3g.40gb 后，各自约 780 tokens/s，总吞吐下降约 27%。

多出来的损耗主要来自 L2 缓存缩小后访存命中率下降，但因为两个实例完全互不抢占，在线 P99 稳定性反而比混跑高出一个数量级。

## 三、时间片切分与 MPS 机制对比

如果手里是 A10、L40S 或者 L4，硬切 MIG 根本走不通，只能在软件调度层做时间片切分或 MPS 共享。

这两条路都能提高单卡承载的模型数量，但适合的业务形态完全不同，不能只看峰值吞吐选型。

### 3.1 上下文切换与排队效应

默认的 CUDA 多进程时间片模式，是由驱动按时间片轮转各个 CUDA context，通过抢占方式让多个进程共用同一套 SM。

问题在于长推理 kernel 抢占和上下文保存恢复需要微秒到毫秒级开销，高频小请求下会叠出明显的尾延迟抖动。

更致命的是显存不隔离：模型 A 随便启动一个 20GB 权重就可能在加载阶段触发 OOM，连累同卡正在服务的模型 B。

我们做过压测，两个 1.5B 模型时间片共卡，单路 P99 是 180ms；一旦其中一路并发翻倍，另一路 P99 立刻冲到 1.6 秒。

### 3.2 MPS 与 MIG 组合策略

CUDA MPS 把一个 GPU 的上下文做成服务进程，让多个客户端共享同一个 context 并发执行 kernel，显著减少时间片切换损耗。

它还能通过 `CUDA_MPS_ACTIVE_THREAD_PERCENTAGE` 为每个客户端限制 SM 活跃线程比例，把计算配额拆开。

不过 MPS 并不提供 MIG 那样的硬件故障域，显存隔离也主要依赖进程级内存上限，绝不能把它当作强多租户隔离方案。

实际落地我分为三档：内部同信任域的小模型靠 MPS 加调用配额；有独立 SLA 或租户隔离要求的模型上 MIG；既想同实例隔离又要超卖算力，就在 MIG 内部再叠一层下发并发控制。

```mermaid
flowchart TD
    A[新模型上卡需求] --> B{物理卡支持 MIG 且隔离敏感}
    B -- 是 --> C[先建粗粒度 MIG 切片]
    C --> D{单切片仍有显存放不下}
    D -- 是 --> E[升级大切片或 AWQ 量化]
    D -- 否 --> F[每切片单进程 vLLM]
    B -- 否 --> G{是否要求显存故障隔离}
    G -- 是 --> H[直接采购支持 MIG 的 A100/H20]
    G -- 否 --> I[开启 MPS 或时间片切分]
    I --> J[配置进程显存上限与并发准入]
    F --> K[压测混合负载并记录 P99]
    J --> K
    K --> L[灰度接入监控告警]
```

| 切分方式 | 显存隔离 | 故障域隔离 | 调度开销 | 利用率上限 | 推荐场景 |
|---|---|---|---|---|---|
| CUDA 时间片轮转 | 无 | 无 | 高，上下文切换抖动 | 高但尾延迟差 | 离线批处理、低 SLA 测试 |
| CUDA MPS | 弱，依赖进程配额 | 无 | 低，共享上下文 | 高 | 同团队多个轻量模型 |
| 硬件 MIG 切片 | 强，硬隔离 | 强，独立实例 | 极低 | 中高，随切法变化 | 在线多租户与 SLA 隔离 |
| MIG + 实例内并发控制 | 强 | 强 | 低 | 高 | 生产高密度混部推荐 |

## 四、隔离权衡与容量规划模型

选 MIG 之后，最常见的问题不是“能不能切”，而是“怎么切最省卡且不浪费”。切得太碎，一个 7B 模型都塞不进去；切得太粗，小模型又多出一大块空闲显存。

我的经验是先按模型显存账单倒推切片，再按带宽与延迟 SLA 做校验，最后才看切分密度。

### 4.1 显存预留与 KV 预算

推理服务的显存消耗由三部分组成：模型权重、运行时与激活开销、KV Cache。

权重计算很简单，FP16 每 10 亿参数约 2GB，AWQ 4bit 约 0.65GB 到 0.75GB 含缩放因子；运行时 CUDA 图、分词缓存和框架自身通常预留 0.8GB 到 1.2GB。

真正吃显存的是 KV Cache。以 7B GQA 模型（32 层、8 个 KV 头、头维 128、FP16 存储）为例，单条序列每个 token 占用约 128KB。

32K 上下文的一条请求就要吃掉约 4GB KV Cache。如果切片只有 10GB，扣掉 4.8GB AWQ 权重和 1GB 运行时后只剩 4GB，连一条 32K 序列都兜不住。

所以 10GB 档位更适合配 BGE-M3、Reranker 这类短序列向量模型，以及最大上下文控制在 4K 以内的 1.5B 量化模型。

### 4.2 吞吐密度测算公式

规划容量时，我用一条保守公式快速筛选方案：单实例可承载并发 = (切片显存 - 权重 - 运行时 - 安全余量) ÷ 单请求 KV 峰值。

安全余量建议留 8% 到 10%，因为推理引擎启动阶段显存峰值会比稳态高出 500MB 到 1GB，且碎片化会随运行时长缓慢增长。

吞吐上再用切片带宽估算上界：`理论 token 吞吐 ≈ 有效带宽 ÷ (权重字节数 ÷ 批大小 η)`，其中 η 是实测利用率，常见在 35% 到 65% 之间。

下面这张表是我们在实际业务里沉淀出的四张卡内切片映射，可直接作为初始规划基线。

| 模型与精度 | 权重显存 | 4K 并发 KV 预算 | 推荐 MIG 切片 | 备注 |
|---|---|---|---|---|
| BGE-M3 向量模型 FP16 | 约 1.15 GB | 512 并发约 1.5 GB | 1g.10gb | 高批处理吃带宽，建议每卡切两片 |
| Reranker 0.6B FP16 | 约 1.2 GB | 256 并发约 1.2 GB | 1g.10gb | 适合与 Embedding 分片互不干扰 |
| Qwen2.5 1.5B FP16 | 约 3.1 GB | 64 并发约 2.0 GB | 1g.10gb | 上下文控制 4K 内最划算 |
| 7B 指令模型 AWQ 4bit | 约 4.6 GB | 40 并发 4K 约 6.5 GB | 2g.20gb | 需要更大并发时上 3g.40gb |
| 7B 指令模型 FP16 | 约 15.2 GB | 80 并发 4K 约 13 GB | 3g.40gb | 预留显存后可用吞吐更高 |

```python
# MIG 切片容量速算：显存预算 + KV Cache + 安全余量
def plan_slice(weight_gb: float, runtime_gb: float = 1.0,
               seq_len: int = 4096, layers: int = 32, kv_heads: int = 8,
               head_dim: int = 128, kv_bytes: int = 2,
               reserve_ratio: float = 0.09) -> dict:
    kv_per_seq_gb = (2 * layers * kv_heads * head_dim * kv_bytes * seq_len) / 1e9
    usable = 10.0 * (1 - reserve_ratio)
    free_kv = usable - weight_gb - runtime_gb
    if free_kv <= kv_per_seq_gb:
        return {"fits": False, "slice": None, "concurrency": 0}
    return {
        "fits": True,
        "slice": "1g.10gb",
        "kv_per_seq_gb": round(kv_per_seq_gb, 3),
        "concurrency": int(free_kv // kv_per_seq_gb),
    }

print(plan_slice(weight_gb=4.6))  # 7B AWQ 放 10GB 切片：并发偏紧需降上下文
```

注意一个隐性约束：MIG 实例不能跨物理切片拼起来当一张更大卡用。想在 1g.10gb 上硬跑 7B FP16 的 15.2GB 权重，启动阶段必然直接 OOM。

也别指望通过 CPU offload 硬省显存，一旦 KV 或权重频繁落到主机内存，延迟会从几十毫秒飙升到秒级，完全违背在线部署初衷。

## 五、推理引擎与显存切分落地

切分规划完，落地到 vLLM、SGLang 或 TGI 时，还有一些容易忽略的引擎限制。

核心原则是：每个 MIG 切片只起一个独立引擎进程，做好显存利用率上限和最大上下文限制，让引擎只看见自己的切片。

### 5.1 推理引擎切分限制点

vLLM 在读取 GPU 时看到的是切片的显存上限，因此 `--gpu-memory-utilization` 会直接按切片总显存计算，0.85 到 0.90 是比较稳妥的区间。

切忌把默认值调成 0.95 以上，因为切片本身显存较小，引擎启动探测和后续 CUDA 图缓存很容易撞上边界直接退出。

Tensor Parallel 方面，单个小模型不应该为了提速跨 MIG 切片拉 TP，虽然驱动支持部分跨实例通信，但延迟与拓扑复杂度得不偿失。

正确姿势是每个切片固定 `--tensor-parallel-size 1`，用多实例水平扩容换总吞吐，配合网关按模型名路由。

### 5.2 多实例共卡启动参数

容器或宿主机启动时，最关键的是通过 `CUDA_VISIBLE_DEVICES` 精准绑定 MIG UUID，而不是按序号 0、1 盲猜。

MIG UUID 是带前缀的字符串，同一张物理卡切出的不同切片拥有各自独立 UUID，重装驱动或调整切法后 UUID 可能变化，需要模板化注入。

我们给每个推理服务封装了独立启动脚本，统一强制设置 `CUDA_DEVICE_MAX_CONNECTIONS=1`、限制线程数并指定日志与指标端口。

```bash
# 查看支持的 MIG 配置并为一张 A100 创建 3 个 1g.10gb + 1 个 4g.40gb
nvidia-smi mig -lgip
nvidia-smi mig -cgi 19,19,19,14 -C
nvidia-smi mig -lgi
nvidia-smi -L | grep MIG

# 绑定单个 MIG UUID 启动 vLLM 实例（7B AWQ）
MIG_ID="MIG-2c8f1a3b-7d4e-5b91-a0c2-1f9e8d7c6b5a"
CUDA_VISIBLE_DEVICES="$MIG_ID" CUDA_DEVICE_MAX_CONNECTIONS=1 \
  vllm serve /models/Qwen2.5-7B-AWQ \
  --quantization awq --tensor-parallel-size 1 \
  --gpu-memory-utilization 0.88 --max-model-len 4096 \
  --max-num-seqs 32 --port 8001
```

```yaml
# 切片路由与并发配角色：把不同模型绑定到独立 MIG UUID
instances:
  - name: bge-m3-a
    mig_uuid: MIG-1a2b3c4d-0001-4000-8000-000000000001
    profile: 1g.10gb
    max_concurrency: 64
    max_batch_tokens: 8192
  - name: reranker-a
    mig_uuid: MIG-1a2b3c4d-0001-4000-8000-000000000002
    profile: 1g.10gb
    max_concurrency: 48
  - name: qwen7b-awq
    mig_uuid: MIG-1a2b3c4d-0001-4000-8000-000000000004
    profile: 4g.40gb
    max_concurrency: 32
    max_model_len: 8192
```

```json
[
  {
    "card": "00000000:1B:00.0",
    "pci_bus": "0000:1b:00.0",
    "mig_devices": [
      {"index": 0, "profile": "1g.10gb", "uuid": "MIG-1a2b...0001", "vram_mb": 9728},
      {"index": 1, "profile": "1g.10gb", "uuid": "MIG-1a2b...0002", "vram_mb": 9728},
      {"index": 2, "profile": "1g.10gb", "uuid": "MIG-1a2b...0003", "vram_mb": 9728},
      {"index": 3, "profile": "4g.40gb", "uuid": "MIG-1a2b...0004", "vram_mb": 40128}
    ]
  }
]
```

实测这个组合很有意思：一个 4g.40gb 跑 7B AWQ 吃下全部在线对话流量，三个 1g.10gb 分别跑 Embedding、Reranker 和查询改写，整卡利用率比单大实例高出约 1.7 倍。

不过每加一个切片，服务发现与健康检查就多一份，必须用配置文件或声明式编排统一管理，禁止人工在机器上随手起脚本。

## 六、集群调度与容器编排落地

单机验证通过后，下一步是把 MIG 切片纳进 Kubernetes 集群，让业务按资源名申请而不必关心物理卡编号。

我们用的是 NVIDIA GPU Operator 加 MIG Manager，核心目标是把每块切片变成独立可调度的扩展资源。

### 6.1 MIG 设备发现与标签

GPU Operator 会根据配置的 profile 自动探测或按策略切分 MIG 实例，再由设备插件上报成 `nvidia.com/mig-<profile>` 这类资源名。

如果集群里不同厂商或不同卡型混在一起，建议用节点标签明确标记卡型、显存和可用切片 profile，避免调度器把 7B 任务误派到只有 1g 切片的节点。

对于非 MIG 卡（比如 A10 或 L40S），可以在设备插件里下发时间片配置，把单卡虚拟成 2 到 4 份逻辑 GPU。

要特别提醒：K8s 里的时间片复制数不会在宿主机层隔离显存，调度器认为有 4 份，宿主机仍然共用一块显存池，OOM 风险要靠应用配额兜底。

### 6.2 推理容器资源配额

Pod 申请资源时不能只写 `nvidia.com/gpu: 1`，那样拿到的是整张物理卡或者默认虚拟设备，既浪费又破坏映射。

正确写法是按 profile 申请，例如 `nvidia.com/mig-1g.10gb: 1`，并在容器启动时校验实际可见显存与预期一致。

同时要把 `max_concurrency`、队列长度和请求超时写进服务配置，防止单租户突发打爆自己的切片后把上游网关一起拖垮。

```yaml
# GPU Operator 启用 MIG Manager（mixed 模式兼容整卡与切片）
apiVersion: v1
kind: ConfigMap
metadata:
  name: mig-parted-config
  namespace: gpu-operator
data:
  config.yaml: |
    version: v1
    mig-configs:
      default-mixed:
        - devices: all
          mig-enabled: true
          mig-devices:
            "1g.10gb": 3
            "4g.40gb": 1
```

```yaml
# 推理服务按 MIG 切片粒度申请资源
apiVersion: apps/v1
kind: Deployment
metadata:
  name: bge-m3-embedding
spec:
  replicas: 3
  selector:
    matchLabels:
      app: bge-m3
  template:
    metadata:
      labels:
        app: bge-m3
    spec:
      nodeSelector:
        gpu.clickhouse.com/mig: enabled
      containers:
        - name: server
          image: registry.internal/vllm-embed:0.7.2
          args: ["--model", "/models/bge-m3", "--max-model-len", "2048"]
          resources:
            limits:
              nvidia.com/mig-1g.10gb: 1
            requests:
              nvidia.com/mig-1g.10gb: 1
```

如果业务方自己写了 `nvidia.com/gpu: 1` 且节点是 MIG 节点，调度可能失败或者落到整卡节点，导致显存碎片立刻出现。

我们在准入 webhook 里加了校验：申请 GPU 的 Deployment 必须声明具体 profile，且单 Pod 不能跨多个 MIG 切片。

## 七、可观测指标与故障隔离演练

切分方案上生产后，真正决定稳定性的不是静态配置，而是你能否第一时间看清每个切片是在正常干活还是在被邻居拖累。

我们按物理卡和切片两层建了监控面板，并定期做一次混合负载隔离演练。

### 7.1 关键延迟与抢占指标

延迟侧盯四个指标：首 token 延迟、单 token 生成延迟、排队等待时间和请求超时率。vLLM 原生暴露的 TTFT 与迭代延迟直方图要按实例维度开。

利用率侧同时看节点级与切片级指标：SM 活跃率、显存占用率、显存带宽利用、KV Cache 使用比例，以及调度队列长度。

在 MIG 环境下，传统整卡 GPU 利用率容易掩盖单切片排队，必须结合每实例 `num_waiting_reqs` 与 KV 命中率一起看。

一旦发现某个切片的 P99 突然抖动而本实例显存与队列都正常，就要排查同卡其他切片是否触发了带宽打满或 PCIe 拷贝风暴。

### 7.2 压测脚本与隔离验证

上线前我们固定跑一场 30 分钟的混压：切片 A 持续注入 Embedding 突发流量，切片 B 跑 7B 对话稳态请求。

判定标准很明确：A 切片吞吐打满自己的算力配额时，B 切片 P99 增幅不能超过 10%，且不能出现 OOM 或进程重启。

在时间片共享方案下，同样测试 B 切片 P99 往往放大 5 到 12 倍，这就是必须上 MIG 的硬证据。

灰度切换期间，我还用一张月度统计 SQL 核对各切片吞吐与成本，避免为了高密度把每百万 token 成本反而做高了。

```python
# 混压：向量突发与对话稳态并发
import asyncio, statistics as st, time, httpx

async def bench(base):
    out = {"emb": [], "chat": []}
    case = (("/embeddings", {"input": "测试" * 16}, 100, "emb"),
            ("/chat/completions", {"max_tokens": 64,
             "messages": [{"role": "user", "content": "总结"}]}, 40, "chat"))
    async def hit(c, k, p, b):
        t = time.perf_counter()
        await c.post(base + p, json=b)
        out[k].append((time.perf_counter()-t)*1000)
    async with httpx.AsyncClient(timeout=30) as c:
        await asyncio.gather(*(hit(c, k, p, b) for p, b, n, k in case for _ in range(n)))
    for k, xs in out.items():
        xs.sort()
        print(k, round(st.median(xs)), round(xs[int(len(xs)*.99)-1]))

asyncio.run(bench("http://gw:8000/v1"))
```

```sql
-- 按 MIG 切片核算月度吞吐密度与单位成本
WITH req AS (
  SELECT date_trunc('day', ts) AS d,
         mig_uuid,
         model_name,
         count(*) AS calls,
         sum(output_tokens) AS out_tokens,
         percentile_cont(0.99) WITHIN GROUP (ORDER BY latency_ms) AS p99_ms
  FROM vllm_request_log
  WHERE ts >= date_trunc('month', now())
  GROUP BY 1, 2, 3
)
SELECT model_name,
       mig_uuid,
       sum(calls) AS total_calls,
       round(sum(out_tokens) / 1e6, 2) AS million_tokens,
       round(avg(p99_ms), 1) AS avg_daily_p99_ms,
       round(sum(out_tokens) / 3600.0, 1) AS tokens_per_hour
FROM req
GROUP BY 1, 2
ORDER BY million_tokens DESC;
```

如果某个 1g.10gb 切片长期只跑出 20% 利用率且 QPS 极低，说明规划偏保守，应该把它跟相邻小切片合并成 2g.20gb，减少碎片和运维实例数。

反过来，如果 3g.40gb 切片 KV 使用率长期超过 85%，别急着调到 0.95，优先降 `max-model-len` 或调低单实例并发上限，留出突发缓冲。

## 八、六个高频坑与上线前检查清单

MIG 本身机制清晰，但把 MIG、推理框架和 Kubernetes 拼在一起时，一个小参数没对齐就会让整套隔离设计失效。

我把项目里踩过的六个高频坑和上线检查项列在下面，方便团队对照排查。

### 8.1 六个高频坑复盘

| 序号 | 高频坑 | 典型表现 | 后果 | 落地修正 |
|---|---|---|---|---|
| 1 | 把时间片当显存隔离 | 以为分 4 个副本就互不影响 | 一个进程 OOM 拖垮整卡 | 强隔离场景改用硬件 MIG |
| 2 | 忽略显存切片不对称 | 硬在 10GB 片里跑 7B FP16 | 启动阶段直接 OOM | 按权重加 KV 预算倒推切片 |
| 3 | 切分顺序未对齐 | 先切多个小片导致大块无法分配 | 碎片化浪费整块算力 | 先建最大切片再补小切片 |
| 4 | 低估带宽折损 | 把高并发向量任务塞进 1g 切片 | 带宽打满拖慢自身与邻居 | 按 1/8 带宽估算批处理上限 |
| 5 | K8s 资源名写错 | Pod 申请通用 GPU 而非 MIG 名 | 调度失败或占满整卡 | 准入校验强制声明具体 profile |
| 6 | 跨切片硬拉 TP 并行 | 试图用小切片拼出大算力 | NCCL 通信反拖慢延迟 | 每切片 TP=1，水平扩实例 |

另外还有两个隐蔽细节：容器镜像的基础 CUDA 版本如果低于驱动要求，MIG UUID 可能识别失败；重切实例后旧 UUID 会失效，必须同步刷新配置与监控标签。

如果使用的是不支持 MIG 的 A10 或 L40S，也别灰心。把每个小模型做成独立进程，配合 MPS 线程百分比与严格的 `max_num_seqs` 限流，仍然能把整卡利用率拉高，只是必须接受没有硬隔离这一前提。

### 8.2 上线前检查清单

| 检查项 | 通过标准 | 责任人 | 验证方式 |
|---|---|---|---|
| 卡型与 MIG 能力核对 | 目标节点 `nvidia-smi mig -lgip` 列出合法 profile | 平台运维 | 节点巡检脚本覆盖全部 GPU |
| 显存与 KV 预算复核 | 权重+运行时+并发 KV 小于切片显存 91% | 模型工程 | 公式核算与启动日志比对 |
| 切片绑定验证 | 进程拿到的 UUID 与路由配置一一对应 | 部署开发 | 容器内打印设备映射核对 |
| 混合负载隔离压测 | 突发模型注入时邻居 P99 增幅不超过 10% | 性能测试 | 30 分钟混压测试报告 |
| 调度配额准入校验 | 禁止无 profile 的通用 GPU 申请进入 MIG 池 | 集群管理 | 准入 webhook 拦截测试 |
| 监控与告警闭环 | 切片级显存、队列与 P99 全部上屏并设阈值 | 可观测团队 | 模拟慢请求触发告警验证 |

通过这六项检查后，我们才把这套 MIG 切分方案正式切到生产主流量，并在灰度期保留一张非 MIG 的时间片节点作为对比兜底。

最后给一个血泪建议：先拿最吵的那两个模型做一周混压，确认带宽峰值与 P99 曲线稳住，再逐步把其余模型迁进切片，千万别一次性全量搬进去。
