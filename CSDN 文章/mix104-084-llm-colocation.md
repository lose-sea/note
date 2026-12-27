# 推理集群弹性混部实战：离线批推理与在线低延迟隔离

> 每周一早九点，我们的 32 张 A100/H800 在线推理卡被打到 92% 显存占用、TTFT（首字延迟）频频报警；但到了凌晨两点，这些昂贵显卡的平均算力利用率竟然跌到了 **11%**。另一边，评测、向量清洗和知识库离线抽取团队却在排队等审批新买卡。买卡老板不批，粗暴把离线任务塞进来又把线上客服机器人卡到超时——这就是我们启动弹性混部改造的起点。

过去八个月，我们把公司核心的在线对话推理和离线批推理跑进了同一套 Kubernetes GPU 集群。在守住在线 P99 TTFT 不退化的前提下，集群全天 GPU 算力利用率从 **23% 提升到 64%**，直接省下了一半的年度算力扩容预算。

下面按工程落地顺序，把混部架构分层、显存与 KV Cache 水位控制、算力抢占、非 GPU 隐形干扰治理、优雅驱逐与压测验收完整拆解一遍。

## 一、为什么单建两套集群越来越贵

### 1.1 夜间谷值与早高峰的错峰现象

大模型推理业务的波峰波谷比传统 Web 服务更极端。我们拉取了连续 30 天的监控曲线：工作日上午 10 点到 12 点、下午 2 点到 5 点是绝对高峰，单卡并发请求数经常冲到 40 以上。

但从晚上 10 点到次日早上 8 点，在线流量直接掉到峰值的 **12%～18%**。为了抗住早高峰突发流量，我们还得在每组副本里预留 25% 的冗余缓冲，这意味着一年里接近一半的 GPU 租金都在买「安静空转」。

与此同时，数据团队每天要跑大量 T+1 离线推理任务：文档结构化摘要、多维度质检打标、RAG 离线评测集跑分、历史工单归因分析。这些任务完全不在乎单条延迟是 500 毫秒还是 8 秒，只在乎第二天上班前能跑完、且单百万 Token 成本越低越好。

### 1.2 一次粗暴混部引发的抖动

第一版尝试混部时，我们犯了一个几乎所有新手都会犯的错：直接让在线 vLLM 和离线批处理 Pod 共用同一张卡，靠 Kubernetes 默认调度器凑显存，以为只要加起来不超过 80GB 就万事大吉。

上线当晚 23 点，一个离线文档抽取任务启动，单条 prompt 长达 12k Token，batch size 直接拉到 64。结果在线服务的 **P99 TTFT 在 15 秒内从 240 毫秒飙升到了 4.6 秒**，TPOT（每 Token 生成延迟）也从 28 毫秒劣化到了 115 毫秒。

事后剖析抓住了三个元凶：第一，离线长 prompt 的 Prefill 阶段直接独占 SM 算力超过 1.2 秒，把在线的 Decode 迭代生生挤停；第二，离线 KV Cache 暴涨触发了在线引擎的频繁换出（Preemption）；第三，两个进程同时通过 PCIe 搬运大权重和激活值，把主机内存带宽打穿了。

那次事故让我们彻底明白：**LLM 混部绝对不是「把两个容器塞到一张卡上」，而是一场围绕显存水位、SM 算力时间片、主机总线和调度退避的精细化资源手术。**

## 二、混部架构分层与资源切片边界

### 2.1 在线离线流量分级模型

在动手写隔离参数前，我们先把集群里所有推理负载按 SLA 和可驱逐性划分成三个清晰等级：`LS`（Latency-Sensitive 在线核心）、`BE`（Best-Effort 离线批量）和 `Near-Line`（准在线异步，如消息推送摘要，允许秒级抖动但不可随时杀）。

混部的基本铁律是单向让路：**无论何时，LS 的 P99 TTFT 与显存安全区拥有绝对优先权；BE 任务必须具备无损中断和断点续跑能力，一旦在线水位越线，BE 在秒级内自动退避让出资源。**

```mermaid
flowchart TB
    G["统一推理网关 / 路由器"] -->|"高优先级 SLA"| LS["LS 在线推理池 (高优 Pod)"]
    Q["离线任务队列 (Kafka / DB)"] -->|"按水位拉取"| AC["混部准入控制器"]
    AC -->|"查询实时指标"| M["DCGM + vLLM Metrics"]
    AC -->|"许可 / 降速 / 暂停"| BE["BE 离线批推理池 (低优 Pod)"]
    subgraph NODE["单台 8×GPU 混部节点"]
      LS ---|"MIG / MPS 切片隔离"| GPU["GPU 显存与 SM 资源池"]
      BE ---|"严格上限配额 + 可驱逐"| GPU
    end
```

从整体拓扑看，我们在节点上同时部署了一个轻量级混部准入控制器（Sidecar/DaemonSet），直接读取本地 DCGM 与引擎指标，**决策闭环控制在 1 秒以内**，完全不依赖中心化调度器慢吞吞的 30 秒同步周期。

### 2.2 硬件隔离方案选型与取舍

GPU 隔离没有银弹，不同卡型和模型大小适合完全不同的切分手段。我们在 A100 80GB 和 H800 上把五种主流方案全部压测了一遍：

| 隔离方案 | 显存隔离强度 | 算力/SM 隔离强度 | 弹性伸缩速度 | 适用场景与主要限制 |
| --- | --- | --- | --- | --- |
| MIG 硬件切分 | 硬隔离（故障不扩散） | 硬隔离（物理切 SM） | 慢，重配需清空实例 | 适合 7B/14B 小模型高确定性场景；70B 大模型切不动 |
| CUDA MPS | 软上限（需显式约束） | 百分比硬上限 | 中，重启 Worker 生效 | 适合中大型模型同卡混部，注意单进程崩溃可能波及同 MPS 域 |
| GPU 时间片 | 无硬隔离（易 OOM） | 轮转软隔离 | 快 | 仅适合极轻负载开发测试，**严禁核心生产在线混部** |
| 单引擎多队列 | 统一池化共享 | Continuous Batching 调度 | 极快（毫秒级） | 最省显存，但长 prompt 仍会拖慢在线 Prefill |
| 整卡潮汐驱逐 | 绝对隔离（整卡独享） | 绝对隔离 | 15～40 秒（冷启/预热） | **70B+ 超大模型首选**，按时段与水位整卡借还 |

最终我们的生产策略是「**分层组合**」：小模型（≤14B）优先用 **MIG** 或 **CUDA MPS + 独立显存上限** 做单卡混部；32B～70B 大模型主要走 **整卡潮汐弹性混部**（白天 6 卡在线 2 卡离线，夜间反过来 2 卡在线 6 卡离线），并辅以同一 vLLM 实例内的 **Chunked Prefill + 优先级队列** 吃掉白天剩余的碎片算力。

## 三、显存预算与KV缓存水位隔离

### 3.1 显存静态预留与安全余量

在单卡混部模式下，最致命的风险不是变慢，而是离线任务一个大 Batch 触发 `CUDA out of memory`，直接拖垮同卡上的在线服务进程。

因此，我们在任何同卡混部节点上都严格执行「静态预算公式」：假设单卡物理显存 80GB，必须先扣除 **4GB CUDA 上下文与驱动缓冲**，剩下 76GB 按硬上限分配。在线 Pod 的 `gpu-memory-utilization` 锁死在 `0.62`（约 49.6GB，含权重 + 固定 KV 池），离线 Pod 严格限制在 `0.30`（约 24GB），留出 **约 2.4GB 的防爆安全垫**。

如果是单引擎多队列共享显存，千万不要把 `gpu_memory_utilization` 直接设到 `0.95`。因为遇到超长上下文并发高峰或激活值瞬间膨胀时，余量过小会触发频繁的 KV 块抢占重算，实际吞吐反而比设在 `0.88` 更低。

### 3.2 离线批大小动态背压控制

静态切显存解决了不 OOM，但如果离线任务在夜间借走了整卡，到了早晨在线流量爬坡时怎么优雅还回去？靠的是**基于水位的连续背压控制器**，而不是等到爆了再强杀。

我们为在线服务的 KV Cache 使用率定义了三档水位线：

- 绿色区（`< 55%`）：算力和显存都很富余，离线任务放开并发，批大小跑到最优吞吐值（如 `batch=32`）。
- 黄色区（`55%～75%`）：在线开始爬坡，离线 Worker 立即将 `batch_size` 减半，并把单条输入最大长度切片控制在 2k Token 以内，禁止继续领取新长文本。
- 红色区（`> 75%`）：在线进入高峰，离线停止拉取任何新任务；正在跑的批处理完成后主动退出或挂起检查点，把显存完整还给在线池。

下面是我们部署在混部控制器里的核心水位判定逻辑：

```python
from dataclasses import dataclass

@dataclass
class Policy:
    kv_warn: float = 0.55
    kv_crit: float = 0.75
    ttft_warn: float = 420.0
    ttft_crit: float = 650.0
    max_batch: int = 32

def decide_budget(kv: float, ttft: float, p: Policy) -> dict:
    if kv >= p.kv_crit or ttft >= p.ttft_crit:
        return {"mode": "PAUSE", "batch": 0, "max_len": 0}
    if kv >= p.kv_warn or ttft >= p.ttft_warn:
        return {"mode": "THROTTLE", "batch": max(4, p.max_batch // 4), "max_len": 2048}
    return {"mode": "FULL", "batch": p.max_batch, "max_len": 8192}
```

这套控制器每 1 秒评估一次，但实际切换时我们额外加了**迟滞保护（Hysteresis）**：从 `FULL` 降到 `PAUSE` 只需连续 2 秒越线（快速保命）；但从 `PAUSE` 恢复到 `FULL` 必须连续 **20 秒** 维持在低水位以下，彻底杜绝流量临界点上的反复震荡。

### 3.3 推理引擎与优先级配置示例

在 Kubernetes 侧，必须用 `PriorityClass` 明确在线与离线 Pod 的生死次序，避免节点资源吃紧时 kubelet 误杀了高价值在线服务。同时给在线引擎打开 `enable-chunked-prefill` 并调小单步 Token 预算，从源头杜绝长文本独占 GPU：

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: llm-online-critical
value: 100000
globalDefault: false
preemptionPolicy: PreemptLowerPriority
---
# 在线 vLLM 关键启动参数（搭配 MPS 场景示例）
# vllm serve /models/Qwen2.5-32B-Instruct \
#   --gpu-memory-utilization 0.62 \
#   --enable-chunked-prefill \
#   --max-num-batched-tokens 2048 \
#   --max-num-seqs 64 \
#   --enable-prefix-caching
```

把 `--max-num-batched-tokens` 从默认的大值收紧到 `2048` 后，哪怕同时进来几条 8k 的长 prompt，也会被自动切成 4 块交错穿插在在线 Decode 步骤之间。实测中，在线 TPOT 的 P99 尖刺直接降掉了 **63%**。

## 四、算力抢占与首字延迟保障机制

### 4.1 预填充与解码阶段分离策略

大模型推理里有两个计算特征截然不同的阶段：**Prefill（预填充）是计算密集型**，容易吃满 Tensor Core；**Decode（逐字解码）是访存密集型**，对延迟极度敏感。

混部场景下最大的杀手，就是离线批任务的超大 Prefill 与在线 Decode 撞在同一个前向传播步里。除了启用 Chunked Prefill，我们在多卡节点上还实践了轻量化 PD 隔离思路：把专门负责长文档批量预填充的离线任务优先路由到「夜间整卡池」，白天同卡混部的离线任务严格只接收 prompt ≤ 2048 的短任务（如打标、分类、抽取实体）。

这个「按 prompt 长度分道行驶」的小改动收益大得惊人。原本我们以为要把所有离线任务强行塞进白天碎片时间，后来发现只要把 15% 的超长文档任务推迟到凌晨整卡池，白天混部时在线 TTFT 的毛刺就几乎消失了。

### 4.2 令牌桶限速与批任务退避

即便限住了并发和 prompt 长度，如果离线任务一口气发来 100 个请求，还是会在调度队列里形成短时洪峰。我们在混部网关上给离线队列挂了一层**自适应令牌桶（Token Bucket）**：令牌按「每千 Token 消耗 1 个令牌」计量，而不是按「请求个数」计量。

为什么要按 Token 计费而不是按请求数？因为 1 条 4,000 Token 的总结请求，对 Prefill 算力的消耗约等于 20 条 200 Token 的分类请求。按请求数限流根本挡不住长文本突刺。

下面是经过线上验证的一组混部策略压测对比数据（硬件为单台 8×H800，Qwen2.5-32B 模型，在线目标 SLA 为 P99 TTFT ≤ 500ms）：

| 混部调度策略 | 在线 P50 TTFT | 在线 P99 TTFT | 离线有效吞吐 (tok/s) | 整卡 GPU 平均利用率 |
| --- | --- | --- | --- | --- |
| 基线（仅在线独享，夜间空转） | 128 ms | 286 ms | 0（需另购卡） | 24.5% |
| 粗暴同卡混部（无任何隔离） | 312 ms | **2,480 ms（违约）** | 4,820 | 76.2% |
| 开启 Chunked Prefill + 固定限速 | 154 ms | 492 ms | 2,950 | 57.8% |
| **本文双层策略（水位+迟滞+PD分道）** | **141 ms** | **388 ms** | **4,110** | **64.6%** |

这张表直观地说明了工程取舍：**如果不做隔离，表面上 GPU 利用率高达 76%，但在线 P99 TTFT 违约接近 5 倍，完全不可用**。加上本文的水位背压、迟滞与长度分道后，在线 P99 稳稳压在 388ms（远低于 500ms 红线），同时离线吞吐只比粗暴模式少了 14%，却换来了极高的业务稳定性。

### 4.3 迟滞状态机与路由规则实现

下面补齐带有迟滞防抖的准入控制器类，可以直接和上面的水位函数组合运行：

```python
import time

class HysteresisGate:
    RANK = {"FULL": 0, "THROTTLE": 1, "PAUSE": 2}

    def __init__(self, down_s=2.0, up_s=20.0):
        self.down_s, self.up_s = down_s, up_s
        self.mode, self.pending, self.since = "FULL", None, 0.0

    def update(self, target: str) -> str:
        now = time.monotonic()
        if target == self.mode:
            self.pending = None
            return self.mode
        if self.pending != target:
            self.pending, self.since = target, now
            return self.mode
        hold = self.down_s if self.RANK[target] > self.RANK[self.mode] else self.up_s
        if now - self.since >= hold:
            self.mode, self.pending = target, None
        return self.mode
```

在网关侧，我们还把 QoS 策略抽成了热加载 JSON 配置，无需重启即可临时收紧某条离线业务线的配额：

```json
{
  "qos_profiles": {
    "online-chat": { "priority": 100, "max_ttft_ms": 500, "evictable": false },
    "async-summary": { "priority": 50, "token_rps": 8000, "max_prompt": 4096, "evictable": false },
    "offline-eval": { "priority": 10, "token_rps": 16000, "max_prompt": 2048, "evictable": true }
  },
  "daytime_window": { "start": "08:30", "end": "22:00", "tz": "Asia/Shanghai" },
  "night_max_offline_gpus_per_node": 6
}
```

## 五、CPU与内存及带宽的隐形干扰治理

### 5.1 绑定核心与大页内存隔离

解决完 GPU 显存和 SM 争抢后，我们以为已经高枕无忧。没想到某天压测又出现了诡异现象：GPU 利用率才 60%，但在线服务的延迟却每分钟固定抖动一次。

用 `perf` 和 `numastat` 顺藤摸瓜后才抓出真凶：**离线任务的 Tokenizer 预处理和 JSON 序列化吃光了与 GPU 0 号卡同属一个 NUMA 节点的 CPU 核**。在线服务虽然 GPU 有空闲，却因为 Python 事件循环抢不到 CPU 时间片而卡住了请求分发与 SSE 回包。

非 GPU 资源干扰在混部环境里极易被忽视，我们整理了五类实测踩过的隐形干扰源及隔离手段：

| 干扰资源 | 典型故障症状 | 定位排查命令 | 生产隔离手段 |
| --- | --- | --- | --- |
| CPU 核心与调度 | GPU 不忙但 TTFT/回包毛刺 | `mpstat -P ALL 1`、`perf top` | `cpuset` 隔离，在线独享 NUMA 绑核 |
| 主机内存（Host RAM） | 频繁缺页/触发 OOMKill | `free -m`、`dmesg -T` | 离线严控 `memory.max` 并禁 Swap |
| PCIe / NVLink 带宽 | 离线加载权重时在线卡顿 | `nvidia-smi dmon -s t` | 权重预缓存到本机 NVMe，错峰拉起 |
| 磁盘 I/O（读模型） | 节点冷启拉模型拖慢同机容器 | `iostat -x 1` | 按 cgroup 限制 `io.max` 读取带宽 |
| 网卡 egress 带宽 | 离线吐海量 JSON 抢占流式回包 | `sar -n DEV 1` | 离线走内网专用限速网卡或 TC 限流 |

### 5.2 节点级MPS与绑核命令

在一台双路 CPU、8 张 GPU 的混部宿主机上，启动前务必确认 GPU 与 NUMA 节点的亲和拓扑，避免跨 QPI/UPI 总线绕远路。以下是我们在初始化脚本里固化的检查与配置命令：

```bash
# 1. 查看 GPU 与 CPU NUMA 拓扑亲和性（在线与离线绑核前必看）
nvidia-smi topo -m

# 2. 启动 CUDA MPS 控制守护进程（同卡受控混部场景）
export CUDA_MPS_PIPE_DIRECTORY=/tmp/nvidia-mps
export CUDA_MPS_LOG_DIRECTORY=/tmp/nvidia-log
nvidia-cuda-mps-control -d

# 3. 为离线 worker 限制仅使用 SM 的 35% 算力与 24GB 显存上限（示例环境变量）
export CUDA_MPS_ACTIVE_THREAD_PERCENTAGE=35
export CUDA_MPS_PINNED_DEVICE_MEM_LIMIT="0=24G"

# 4. 校验 cgroup v2 离线任务组 CPU/IO 限额是否生效
cat /sys/fs/cgroup/kubepods/burstable/pod*/cpu.max
nvidia-smi dmon -s pucvmet -d 2 -c 5
```

使用 MPS 切分时有一条血泪经验：**一定要监控 MPS server 进程本身，并给所有同卡任务配齐异常退出隔离**。另外在容器里使用 `CUDA_MPS_PINNED_DEVICE_MEM_LIMIT` 之前，务必先在测试机确认驱动与 CUDA 版本是否支持该变量（建议驱动 ≥ 525、CUDA ≥ 12.0），以免变量静默失效导致显存无上限膨胀。

## 六、弹性扩缩容与优雅驱逐流程

### 6.1 潮汐水位与冷启动预热池

整卡潮汐混部最大的挑战在于「切换延迟」。一个 32B 模型权重高达 64GB，如果早晨 8 点半在线流量突然起来，才现杀离线 Pod、拉取镜像、从网络存储加载权重并做 CUDA Graph 预热，整个过程需要 **90～180 秒**，根本来不及救火。

我们通过三项优化把「整卡从离线还给在线」的切换耗时压到了 **28 秒以内**：

1. **镜像与权重本地 NVMe 驻留**：所有推理节点强制通过 DaemonSet 预拉常用镜像，并把模型权重缓存在本机 RAID0 NVMe 盘（顺序读 ≥ 5GB/s），64GB 权重加载仅需 13 秒。
2. **预测式潮汐提前量**：不等早高峰真打进来，每天 `08:15` 准时启动「在线预热」，逐步将白天配额卡从离线池收回；晚上 `22:15` 再确认连续 15 分钟低水位后释放给离线池。
3. **保留最小热备余量**：即使在凌晨，每组关键在线服务至少保持 2 个跨可用区热备副本，确保任何瞬间突发流量都有现成显卡承接。

下面是一个精简后的离线批推理 Pod 驱逐与优雅退出清单：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: llm-offline-batch
spec:
  template:
    spec:
      priorityClassName: llm-offline-evictable
      terminationGracePeriodSeconds: 45
      containers:
        - name: worker
          lifecycle:
            preStop:
              exec:
                command: ["/bin/sh", "-c", "touch /tmp/drain && sleep 15"]
          resources:
            limits:
              cpu: "8"
              memory: 48Gi
```

### 6.2 断点续跑与检查点设计

离线任务随时可能因为在线流量突发而被 `preStop` 或 kubelet 驱逐。如果任务跑了 40 分钟、刚处理到第 9,800 条时被杀掉，下次重头再来，那混部省下的钱全被重复计算烧光了。

所以我们在离线流水线里强制推行了**微批级检查点（Micro-batch Checkpoint）**：每处理完 64 条数据就异步提交结果并推进游标。收到 `SIGTERM` 信号时，Worker 不再拉新批次，只把当前手里的 64 条算完写库即可安全退出，最大重复计算损耗被锁定在 **1 个微批（约 10～20 秒）以内**。

```sql
CREATE TABLE llm_batch_checkpoint (
  job_id       VARCHAR(64)  NOT NULL,
  shard_id     INT          NOT NULL,
  status       VARCHAR(16)  NOT NULL, -- pending | running | paused | done
  cursor_id    BIGINT       NOT NULL DEFAULT 0,
  total_rows   BIGINT       NOT NULL,
  done_rows    BIGINT       NOT NULL DEFAULT 0,
  worker_pod   VARCHAR(128),
  lease_until  TIMESTAMPTZ,
  updated_at   TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
  PRIMARY KEY (job_id, shard_id)
);
```

## 七、混部可观测与压测验收标准

### 7.1 四类黄金指标与告警规则

混部环境最怕「各自看起来都还行，合并起来却互相暗算」。我们在 Grafana 大盘上把在线与离线指标画在了**同一条时间轴**上，上下对照排障效率翻倍：

- **在线体验指标**：TTFT（P50/P95/P99）、TPOT、首包超时率、KV Cache 使用率、Preemption（抢占重算）次数。
- **离线进度指标**：有效吞吐（output tok/s）、队列积压时长、驱逐后平均恢复耗时、断点重复计算比例。
- **混部干扰指标**：在线/离线 CPU cgroup throttling 时间、`nvlink` / PCIe 吞吐峰值、节点内存回收速率。
- **成本收益指标**：按天统计的集群 GPU 有效利用率（拆解在线占比与离线占比）、单位百万 Token 综合硬件成本。

以下 Prometheus 告警规则是我们上线混部的最低安全底线：

```yaml
groups:
  - name: llm-colocation-sla
    rules:
      - alert: OnlineTtftP99Breach
        expr: histogram_quantile(0.99, rate(vllm_time_to_first_token_seconds_bucket{pool="online"}[2m])) > 0.5
        for: 1m
        labels: { severity: critical }
      - alert: OnlineKvPreemptionSpike
        expr: increase(vllm_num_preemptions_total{pool="online"}[2m]) > 5
        labels: { severity: warning }
      - alert: OfflineEvictionStorm
        expr: increase(kube_pod_status_phase{namespace="llm-offline",phase="Failed"}[10m]) > 6
        labels: { severity: warning }
```

### 7.2 阶梯混部压测与成本收益

混部切上线前，我们绝不直接全量打开，而是按 **10% → 25% → 50% → 100%** 四个阶梯逐步注入离线流量，同时叠加真实录制回放的在线高峰流量，持续跑满 72 小时观察内存泄漏和长尾延迟。

运行整整一个季度后，财务和技术团队一起核算了这套 32 卡 H800 集群的真实账本：

| 核心核算指标 | 改造前（双池独立部署） | 改造后（弹性混部集群） | 变化幅度与业务影响 |
| --- | --- | --- | --- |
| 所需 GPU 总卡数 | 48 张（含拟增购 16 张） | 32 张（零增购） | **节省 33.3% 资本开支** |
| 全天平均 GPU 利用率 | 23.8% | 64.2% | 提升 +40.4 个百分点 |
| 在线 P99 TTFT（全月均值） | 342 ms | 369 ms | +27 ms，远低于 500ms SLA |
| 离线日均完成 Token 量 | 2.1B（排队严重） | 4.9B | 夜间+碎片吞吐翻倍有余 |

算力省钱之外，还有个意外收获：由于在线和离线共享了本地权重缓存与统一监控链路，模型升级发版和故障排障的运维人数反而减少了三分之一。

## 八、六个高频坑与上线前检查清单

### 8.1 生产环境六个高频踩坑

混部是一个细节决定成败的活儿，我们把半年里真金白银换来的六个教训列在下面：

| 编号 | 高频踩坑现象 | 根因分析 | 推荐解法 |
| --- | --- | --- | --- |
| 坑 1 | 离线启动瞬间拖垮在线 TTFT | 长 prompt Prefill 独占 SM 时间片 | 开启 Chunked Prefill，白天离线限长 ≤2k |
| 坑 2 | 显存看似够用却偶发 OOMKill | 没扣除 CUDA 上下文、碎片与激活峰值 | 单卡预留 ≥4GB 驱动缓冲，两池加和 ≤92% |
| 坑 3 | 在线流量临界点疯狂暂停恢复 | 水位线没有迟滞窗口（Hysteresis） | 快速降级（2s）、慢速恢复（20s） |
| 坑 4 | 按请求数限流防不住长文本突刺 | 1 条长请求耗时等于 20 条短请求 | 改用 **Token 维度** 令牌桶限速 |
| 坑 5 | 驱逐一次白跑半小时离线任务 | 没有做微批检查点与 `preStop` 排空 | 每 64 条落库游标，优雅退出窗口 45s |
| 坑 6 | GPU 闲着但在线接口却明显变慢 | 离线抢光 NUMA CPU 核或磁盘 I/O | `cpuset` 绑核隔离并限死 `io.max`/内存 |

另外再补一句实用建议：**不要追求 90% 以上的账面 GPU 利用率**。对于带严格在线 SLA 的推理集群，60%～70% 是性价比与稳定性的甜蜜点；一旦长期顶在 85% 以上，任何一点突发重试或硬件降频都会立刻演变成全链路雪崩。

### 8.2 正式上线前检查清单

在把第一批离线任务真正放进生产在线节点前，请和运维、算法负责人一起逐项核对：

- [ ] **分级与优先级**：Kubernetes 已创建 `llm-online-critical` 与 `llm-offline-evictable` 两个 `PriorityClass`，禁止默认同级竞争。
- [ ] **显存硬预算**：已实测并锁定各池显存上限，扣除驱动缓冲与峰值激活后留有至少 2.4GB～4GB 安全垫。
- [ ] **引擎开关校验**：在线引擎已打开 `enable-chunked-prefill` 与 `max-num-batched-tokens` 约束；同卡 MPS 已验证驱动支持显存限制环境变量。
- [ ] **背压与迟滞**：混部控制器已接入 KV 使用率与 P95 TTFT 双信号，确认具备快降（2s）慢升（20s）的迟滞保护。
- [ ] **非 GPU 隔离**：在线与离线 Pod 已配置 CPU 绑核 / NUMA 亲和性、Host 内存上限以及权重读取磁盘限流。
- [ ] **优雅中断演练**：已实际触发 `kubectl delete pod` 验证离线任务能在 45 秒内写完检查点并从断点无损续跑。
- [ ] **联合监控与一键开关**：大盘同轴展示在线 TTFT 与离线吞吐；准备好了**一键暂停全部离线队列**的急停开关，确保 10 秒内可彻底隔离保命。
