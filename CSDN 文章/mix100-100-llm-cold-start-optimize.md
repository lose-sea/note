# 推理服务冷启动优化实战：预热、快照与就绪门控

> 一个 70B 模型从容器拉起，到能稳定吐出第一个 token，我们实测要 4 分半。
> 这 4 分半里 GPU 在烧钱，用户在超时，监控在报警，值班同学在群里问"是不是挂了"。
> 这篇把这段时间拆成六段，一段一段压下去。

## 一、冷启动到底卡在哪一段

先把"冷启动"这个词说清楚。它不是一个动作，而是一串动作的串联。

容器调度、镜像拉取、进程启动、CUDA 初始化、权重读盘、显存分配、图捕获、预热、就绪判定，任何一环慢，整条链路都慢。

串联意味着总耗时是各段之和，也意味着优化必须先测量再动手。凭感觉去调 `--gpu-memory-utilization`，多半是在优化最不痛的那一段。

下面这张表是我们线上 70B FP16 服务（4 张 H100，TP=4）的实测拆解，不是理论估算。

| 阶段 | 典型耗时 | 占比 | 主要瓶颈 | 可压缩空间 |
|---|---|---|---|---|
| 镜像拉取与解压 | 30～90s | 15% | 镜像 8GB，节点本地缓存冷 | 预热镜像 / 懒加载 |
| Python 与 CUDA 初始化 | 10～15s | 5% | import torch、cuInit、NCCL | 冻结依赖、减少插件 |
| 权重读盘 | 90～300s | 45% | 140GB，NVMe 或网络盘 | 页缓存 / 并行分片 |
| 图捕获 / torch.compile | 45～120s | 20% | 每条 shape 都要跑一遍 | 收敛 shape 集合 |
| KV 缓存预分配 | 5～10s | 3% | 显存清零与分块 | 降低预留比例 |
| 首请求 prefill | 5～20s | 5% | 长 prompt、编译未命中 | 预热真实长度 |

看这张表，结论很清楚：权重读盘和图捕获合起来吃掉了 65%，其余都是零头。

所以真正的优化顺序应该是：先把权重加载打下来，再把图捕获收敛，最后才考虑快照和调度层的手段。

```mermaid
flowchart LR
  A["镜像拉取<br/>30s"] --> B["CUDA 初始化<br/>12s"]
  B --> C["权重加载<br/>90s"]
  C --> D["图捕获<br/>75s"]
  D --> E["KV 池分配<br/>8s"]
  E --> F["预热请求<br/>18s"]
  F --> G["就绪<br/>开始接流量"]
```

这张图有个容易忽略的细节：从"容器 Running"到"就绪"之间，Kubernetes 默认是不知道你在干什么的。

如果你的探针只探端口，端口一通就进 Endpoints，流量立刻打进来。而此时权重可能才加载到 60%。

这就是后面要专门讲就绪门控的原因。它不是可选项，是止血带。

## 二、权重加载为什么最拖后腿

权重加载的本质是一次大文件顺序读，加上一次显存拷贝。

70B FP16 是 140GB。这个数字决定了它不可能"快"：即使磁盘能跑到 3GB/s，光读就要 47 秒；网络盘跑 500MB/s，那就是 280 秒。

更糟的是，这段时间 GPU 是空闲的。你已经为它付了钱，它却在等 IO。

所以权重加载优化的核心命题只有一个：**让读盘和显存拷贝尽量重叠，并且尽量少读**。

先看存储介质的差距。这个差距比大多数人以为的大。

| 介质 | 顺序读带宽 | 140GB 耗时 | 备注 |
|---|---|---|---|
| 本地 NVMe（单盘） | 3～7GB/s | 20～47s | 最理想，受限于盘 |
| 本地 NVMe（多盘 RAID0） | 10GB/s+ | 14s | 需按 rank 分盘 |
| 云盘（ESSD PL1） | 200～500MB/s | 280～700s | 常见默认配置 |
| 网络文件系统 NFS | 100～300MB/s | 8～20min | 灾难级，别放权重 |
| 对象存储直读 | 50～150MB/s/流 | 视并发 | 必须多流并行 |
| 节点页缓存（二次启动） | 10GB/s+ | 10～15s | 免费，但不可依赖 |

表格里最值得盯的是最后一行。同一台机器上第二次启动，如果页缓存还在，权重加载几乎是瞬时的。

这不是玄学，是 Linux 的 page cache。你读过的文件页会留在内存里，只要内存够、没被回收，下次读就是内存速度。

但页缓存有两个前提：节点内存要够大（140GB 权重 + 其他进程），以及调度要尽量把 Pod 放回同一节点。

这两个前提在弹性伸缩场景里经常不成立，所以它只能当"bonus"，不能当架构依赖。

再说文件格式。`.bin` 和 `.safetensors` 在这件事上差别不小。

`safetensors` 支持 mmap，加载时可以不做一次完整的 `read()`，而是把文件映射进地址空间，让缺页中断按需拉取。

这在"只用到部分权重"或者"多个进程共享同一份文件"的场景下非常划算：四个 rank 读同一个文件，页缓存只有一份。

```python
import torch
from safetensors.torch import load_file

# mmap 加载：不复制整份文件，缺页时按需读入
sd = load_file("model.safetensors", device="cpu")
# 逐层搬到 GPU，边搬边释放，峰值内存只有一层
for name, tensor in sd.items():
    module = dict(model.named_parameters())[name]
    module.data.copy_(tensor.to("cuda", non_blocking=True))
    del tensor
torch.cuda.synchronize()
```

注意 `non_blocking=True` 和 `torch.cuda.synchronize()` 的配合。前者让 H2D 拷贝异步，后者保证全部落地。

没有 `synchronize`，你可能在权重还没搬完时就开始跑推理，结果是随机噪声输出——这种 bug 极难查，因为不报错。

多卡场景还有一层：每个 rank 只加载自己那一份分片。

TP=4 时，rank0 只要 35GB，四个 rank 并行读，理论上把加载时间压到四分之一。

但前提是它们不抢同一块盘。四进程同读一个 NVMe，队列深度打满之后总带宽不会变成四倍，只会互相拖慢。

实践做法是把权重按 rank 拆到不同目录、不同盘，甚至不同机器，让 IO 路径真正并行。

```bash
# 把 140GB 权重预热进页缓存：顺序读，丢弃输出，避免污染 GPU
for f in /models/llama70b/*.safetensors; do
  dd if="$f" of=/dev/null bs=8M iflag=direct status=none
done
# 预读后确认缓存命中情况
vmtouch -v /models/llama70b 2>/dev/null | tail -n 5
```

`iflag=direct` 会绕过页缓存，所以它适合测真实盘速，不适合做预热。

预热要去掉 `direct`，让数据真正落进 page cache。这一点很多人抄脚本时抄错，白干。

还有一个更隐蔽的坑：镜像层和权重放在同一块盘上。

镜像解压会产生大量写 IO，权重加载是大量读 IO，两者挤在一起，谁都慢。

把权重挂到独立的数据盘，或者干脆用 initContainer 先把权重拉到本地 NVMe，效果立竿见影。

## 三、图捕获与编译期的收敛

CUDA Graph 能把一次前向的几十个 kernel launch 压成一次提交， decode 阶段收益尤其明显。

但它有代价：捕获时必须用固定的输入 shape、固定的显存地址、固定的控制流。

每多一组 shape，就多一次捕获。捕获本身要跑完整前向，70B 模型一次前向几百毫秒，几十组就是几十秒。

`torch.compile` 同理，第一次遇到新 shape 会触发重新编译，编译期间请求会卡住。

所以这部分优化的关键词不是"更快"，而是"更少"：减少需要捕获的 shape 数量。

| 策略 | 捕获组数 | 冷启动耗时 | 风险 |
|---|---|---|---|
| 全动态 shape | 0 | 最短 | decode 慢 15～30% |
| 固定 bucket（如 128/512/1024/2048） | 4～8 | 45～90s | 超长 prompt 回退 eager |
| 每请求动态捕获 | 不可控 | 抖到不可用 | 显存碎片、OOM |
| 启动时穷举 + 运行时兜底 | 8～16 | 90～150s | 需要严格兜底逻辑 |

我们的选择是第三列那套：启动时捕获一组覆盖 95% 流量的 bucket，超出的走 eager 并打点。

这样冷启动可控，长尾也不至于直接 500。

即使如此，仍有一个必须先解决的问题：捕获要在权重加载完成后做，且要在 KV 池分配之后做。

顺序错了，捕获出来的图会指向错误的显存地址，运行时表现为输出乱码或者直接 illegal memory access。

```python
BUCKETS = [128, 512, 1024, 2048]

def capture_graphs(model, kv_pool):
    graphs = {}
    for seq_len in BUCKETS:
        # 用假数据跑一遍，确保分支、显存都稳定
        ids = torch.randint(0, 32000, (1, seq_len), device="cuda")
        with torch.cuda.graph(graphs.setdefault(seq_len, torch.cuda.CUDAGraph())):
            out = model(ids, kv_pool.slice(seq_len))
        assert out.shape[-1] > 0
    return graphs
```

这段是示意，真实实现还要处理 warmup、随机性算子（dropout 要关）、以及 CUDA graph pool 复用。

一个经验值：捕获前至少跑 3 次 eager 前向做 warmup，让 cuBLAS 的 handle、cuDNN 的算法选择都稳定下来。

warmup 次数不够，第一次捕获就可能因为惰性初始化而失败，报的错还特别莫名其妙，比如某个 kernel 在 graph 里找不到对应的实现。

warmup 之后要调一次 `torch.cuda.empty_cache()`。这一步会产生一些临时分配，不清掉的话捕获时可能因为碎片而 OOM。

OOM 报在捕获阶段而不是加载阶段，很容易被误判成权重太大，实际只是碎片没回收。

还有一点：捕获期间要关掉所有随机性算子。dropout、采样温度、top-p 抖动，这些在 graph 里会被固化成常量。

推理服务的采样通常放在 graph 外做，就是为了避开这个限制。

## 四、快照恢复能省多少时间

如果权重加载和图捕获都已经压到极限，还想再快，就只剩一条路：别重新做，直接恢复。

思路是：选一个已经就绪的进程，把它的内存、显存、文件描述符整体 dump 下来，下次直接从镜像恢复。

CUDA 侧有 `cuda-checkpoint`，系统侧有 CRIU，两者配合可以做到"进程级休眠"。

我们在实验环境里测到的数字是：dump 约 40s（一次性），restore 12～18s，而完整冷启动是 270s。

收益巨大。但它的约束同样巨大，而且大多是"不满足就静默失败"的那种。

| 约束项 | 要求 | 不满足的后果 |
|---|---|---|
| GPU 型号与数量 | 必须完全一致 | restore 直接失败 |
| 驱动 / CUDA 版本 | 必须一致 | 句柄失效，进程崩 |
| 拓扑（NVLink/PCIe） | 建议一致 | NCCL 通信异常 |
| 容器运行时 | 需支持 checkpoint | 无法 dump |
| 显存占用 | 恢复时地址空间要够 | OOM |
| 网络连接 | dump 前需断开或重建 | 半开连接、请求丢失 |
| 时钟与随机种子 | 需固定 | 输出不可复现 |

最后一行容易被忽略，但对推理服务影响不大——我们不需要可复现，只需要不崩。

真正致命的是前两行。灰度升级驱动、换一批 GPU、或者节点池混用型号，快照就用不了了。

所以快照恢复的正确姿势是：**当作加速手段，而不是唯一路径**。恢复失败要能自动回退到完整冷启动。

```bash
# 恢复失败必须回退，不能让 Pod 卡在 CrashLoop
if ! criu restore --images /snapshot/img --shell-job; then
  echo "restore failed, fallback to cold start" >&2
  exec python -m vllm.entrypoints.openai.api_server \
    --model /models/llama70b --tensor-parallel-size 4
fi
```

这段脚本很土，但它体现了工程上最重要的一点：降级路径要和主路径一样被测试。

我们曾经遇到过一次驱动小版本升级，快照全部恢复失败，而回退脚本因为长时间没跑过，路径里的模型目录早改了名。

结果整个集群起不来，最后是手动改配置救回来的。教训是：降级路径每月至少演练一次。

## 五、预热池与弹性扩容的赛跑

很多人把"冷启动优化"理解成"让 Pod 起得更快"。但用户感知的是"请求等多久"。

这两件事之间差着一个调度反应时间。HPA 从指标超阈值到真正扩容，通常要 30 秒到 2 分钟。

指标采集有周期，扩容决策有冷却，调度要等节点，镜像要拉，模型要加载。加起来就是"流量已经涨完了，新副本才刚就绪"。

| 方案 | 首次可用延迟 | 成本 | 适用场景 |
|---|---|---|---|
| 纯 HPA 扩容 | 4～6min | 最低 | 流量平缓、可排队 |
| HPA + 快照恢复 | 40～90s | 低 | 驱动版本稳定的集群 |
| 常驻热池（1～2 副本） | 0s | 中 | 有明显波峰的业务 |
| 热池 + 预扩容（定时） | 0s | 中高 | 波峰时间可预测 |
| 全量预留 | 0s | 最高 | 延迟敏感的核心链路 |

热池的本质是拿钱换时间：你养着 1～2 个空闲副本，任何时候都有"已经加载完、图也捕获好"的进程在等。

关键是这个副本要真的"热"，而不是"起了但没预热"。这就是下一节的就绪门控要解决的问题。

定时预扩容则适合可预测的波峰。电商大促、早高峰、日报推送，这些时间点是可以写进 Cron 的。

提前 15 分钟把副本拉起来，比任何冷启动优化都有效，因为它把冷启动挪到了没有用户的时间窗。

```yaml
# 定时预扩容：把冷启动挪到波峰之前
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata: { name: llm-preheat }
spec:
  scaleTargetRef: { name: llm-inference }
  minReplicaCount: 2          # 热池下限，永远有热的
  maxReplicaCount: 20
  advanced:
    horizontalPodAutoscalerConfig:
      behavior:
        scaleUp:
          stabilizationWindowSeconds: 0
        scaleDown:
          stabilizationWindowSeconds: 600   # 缩容要慢，别刚热就杀
```

注意 `scaleDown` 的 600 秒。缩容太快会把刚预热好的副本干掉，下一个波峰又要重新冷启动。

这个参数的意义不是省钱，是保护已经付过的预热成本。

## 六、就绪门控的正确设计方式

就绪探针回答的问题是"能不能给它发流量"，而不是"进程还活着"。

这两件事必须用两个探针，混在一起就会出现"进程活着但模型没准备好"的窗口。

liveness 只该判断进程是否需要重启：HTTP 端口能响应、事件循环没死锁。它绝不该检查模型是否加载完。

如果 liveness 去检查模型，启动慢的副本会被 kubelet 反复杀掉，永远起不来。这个事故非常经典。

readiness 则可以严格：模型加载完、图捕获完、预热请求通过 N 次，才返回 200。

| 探针 | 检查内容 | 失败后果 | 建议参数 |
|---|---|---|---|
| startupProbe | 进程是否起来 | 重启容器 | failureThreshold 60，period 5s |
| livenessProbe | 事件循环 / 端口 | 重启容器 | period 10s，timeout 3s |
| readinessProbe | 预热是否达标 | 摘除流量 | period 5s，timeout 30s |
| minReadySeconds | 就绪后稳定观察 | 延迟入 Endpoints | 15～30s |

`minReadySeconds` 是个被低估的参数。它让"刚变 Ready"的副本再观察一段时间才接流量，能挡掉一批"刚起来就崩"的情况。

预热请求本身也有讲究。用 `"hello"` 预热是自欺欺人：它只覆盖了最短的 prefill 路径。

要按真实流量的分位数来预热：至少一条 2K token 的 prompt，至少一次 512 token 的生成，最好再混一条带 function call 的。

```python
WARMUP_PASS = 0

@app.post("/internal/warmup")
def warmup():
    global WARMUP_PASS
    cases = [
        {"prompt": "hi", "max_tokens": 1},
        {"prompt": LONG_PREFIX, "max_tokens": 8},   # 2K token 真实前缀
        {"prompt": "用三句话解释一致性哈希", "max_tokens": 128},
    ]
    for c in cases:
        t0 = time.perf_counter()
        list(engine.generate(**c))
        log.info("warmup case done in %.3fs", time.perf_counter() - t0)
    WARMUP_PASS += 1
    return {"pass": WARMUP_PASS}

@app.get("/readyz")
def readyz():
    if engine.state != "running" or WARMUP_PASS < 3:
        return JSONResponse({"ready": False, "pass": WARMUP_PASS}, status_code=503)
    return {"ready": True}
```

三遍是下限，不是教条。判断标准是：连续三轮的耗时方差收敛到 10% 以内，说明该初始化的都初始化了。

探针配置要把 `timeoutSeconds` 放大。预热接口要跑几十秒，默认 1 秒超时会直接把刚热好的副本判死。

```yaml
readinessProbe:
  httpGet: { path: /readyz, port: 8000 }
  initialDelaySeconds: 10
  periodSeconds: 5
  timeoutSeconds: 30       # 必须大于单轮预热耗时
  failureThreshold: 3
  successThreshold: 1
startupProbe:
  httpGet: { path: /healthz, port: 8000 }
  periodSeconds: 5
  failureThreshold: 60     # 给足 5 分钟启动窗口
```

这两个探针的分工要写进 runbook，否则下一次改配置的人一定会把它们合并。

## 七、灰度发布如何保住热副本

滚动更新是冷启动的隐形杀手。它会把集群里仅有的热副本一个个换掉，换来一批冷的。

默认的 `maxUnavailable: 25%` 在 4 副本时意味着 1 个副本先死。如果此时另外 3 个也在预热，服务就等于挂了。

正确做法是 `maxUnavailable: 0` 加 `maxSurge: 1`：先起新的，等它就绪且预热通过，再杀旧的。

对应的配置只有四个关键字段：`maxSurge: 1`、`maxUnavailable: 0`、`minReadySeconds: 20`、`progressDeadlineSeconds: 1800`。

再加上 `terminationGracePeriodSeconds: 120` 和 `preStop: sleep 25`，让副本先被摘出 Endpoints，再从容退出。

`progressDeadlineSeconds` 必须调大。默认 600 秒对 4 分钟冷启动来说太紧，Rollout 会被判失败然后自动回滚。

回滚又会触发新一轮冷启动，形成"越滚越慢"的死循环。这个坑我们在 70B 服务上线第一周踩过。

`preStop` 的 25 秒是为了等 kube-proxy 把 Endpoints 更新完。这段时间里副本还在处理存量请求，不能立刻退出。

另一条经验：**不要在流量高峰期做滚动更新**。

发布窗口应该避开波峰，或者干脆用"先扩容一批新的、再切流、最后缩容旧的"这种方式，让热副本数量始终不减少。

## 八、用首百请求量出 TTFT

优化必须可验证。最直接的指标是首 token 延迟（TTFT），但要分冷热两段看。

前 100 个请求的 TTFT 和稳态的 TTFT 是两个分布，混在一起算平均值，什么都看不出来。

我们的做法是给每个请求打标：`cold=true` 表示该副本收到的前 100 个请求，然后分别出 p50/p95/p99。

```python
COLD_LIMIT = 100
COUNTER = collections.Counter()

def record_ttft(instance_id, ttft_ms, total_ms):
    COUNTER[instance_id] += 1
    cold = COUNTER[instance_id] <= COLD_LIMIT
    COLD_TTFT.labels(cold=str(cold).lower()).observe(ttft_ms / 1000)
    log.info("ttft ms=%.1f total=%.1f cold=%s", ttft_ms, total_ms, cold)
```

有了这个标签，你会看到一条很典型的曲线：前 20 个请求的 p95 可能是 3 秒，第 100 个之后掉到 400 毫秒。

这条曲线的形状就是预热是否充分的证据。如果第 100 个请求还在 2 秒以上，说明图捕获没覆盖到真实 shape。

```json
{
  "instance": "llm-7f9c-2",
  "started_at": "2026-12-10T08:12:03Z",
  "ready_at": "2026-12-10T08:16:31Z",
  "cold_start_ms": 268000,
  "breakdown_ms": {
    "image_pull": 31000,
    "cuda_init": 12400,
    "weight_load": 96500,
    "graph_capture": 74000,
    "kv_alloc": 8100,
    "warmup": 21000
  },
  "warmup_pass": 3,
  "first_100_ttft_p95_ms": 1180,
  "steady_ttft_p95_ms": 430
}
```

这份 JSON 建议每次启动都打到日志里。它是复盘冷启动问题的唯一可靠证据，比事后猜有用得多。

指标之外还要看业务侧：超时率、排队长度、5xx。冷启动期间这些会同时抬头，它们才是用户真正感知到的东西。

## 九、六个常见坑与上线清单

前面散着讲了不少坑，这里集中列一下。每一条都是我们自己踩过的，不是转述。

| 坑 | 现象 | 根因 | 处理 |
|---|---|---|---|
| 端口通就算就绪 | 首批请求 12s 超时 | 探针没等预热 | 独立 readiness |
| 预热用短 prompt | 长 prompt 仍慢 | shape 未覆盖 | 按分位数预热 |
| 图捕获 shape 太少 | 长尾回退 eager | bucket 覆盖不足 | 打点 + 兜底 |
| 快照跨驱动恢复 | CrashLoop | 版本不一致 | 启动自检 + 回退 |
| 缩容太快 | 波峰重新冷启动 | 没保护热副本 | 延长 scaleDown 窗口 |
| 滚动更新占满 | 5xx 尖刺 | maxUnavailable 太大 | 0 不可用 + surge |

还有一个不算坑但很常见的误区：把冷启动优化当成一次性项目。

模型会换、驱动会升、流量分布会变，任何一次变更都可能让原来的预热策略失效。

所以预热脚本和探针阈值应该跟模型版本一起纳入发布流程，每次换模型都重新测一遍。

最后给一份上线清单，按顺序过一遍，能挡住大部分事故。

| 检查项 | 通过标准 |
|---|---|
| 冷启动分段计时 | 六段都有数据，误差 <10% |
| 权重路径 | 独立 NVMe，非网络盘 |
| 预热用例 | 覆盖 p50/p95 prompt 长度 |
| readiness | 3 轮预热通过才返回 200 |
| liveness | 不检查模型状态 |
| PDB / 策略 | maxUnavailable=0，progressDeadline 足够 |
| 首百 TTFT | 有 cold 标签，可单独查询 |
| 降级路径 | 快照失败能回退，且演练过 |

清单本身不长，难的是每次发布都真的走一遍。

冷启动这件事没有银弹。它是一串串联的等待，你只能一段一段地砍。

砍完之后还要守住：守住就绪门控、守住热副本、守住可观测性。否则优化成果会在某次发布里悄悄还回去。
