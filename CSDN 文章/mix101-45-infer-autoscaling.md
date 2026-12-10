# 推理服务自动扩缩容实战：指标与冷启动

> 大促前夜，推理集群的 CPU 利用率稳稳停在 32%，HPA 一次都没有触发；网关侧排队请求已经涨到 470 条，P99 首字延迟从 800ms 涨到 6.4 秒。
> 事后复盘只用一句话就说清了：我们一直拿一个和瓶颈完全无关的指标在做扩缩容决策。
> 下面是把它推倒重做的全过程，包括换指标之后才暴露出来的抖动、冷启动和 GPU 回收问题。

## 一、按 CPU 扩容为何全线失效

### 1.1 一次真实的雪崩时间线

那天晚上 20:14 开始，监控上出现了一个非常典型的错位现象。

QPS 从 1,800 涨到 3,100，CPU 只从 28% 涨到 34%，而 HPA 的阈值设在 60%，于是它一动不动。

真正的瓶颈在 GPU 侧的 batch 队列，vLLM 的 `num_requests_waiting` 从 12 涨到 470，但这个数字当时没有任何告警在看。

直到 20:41 网关超时率突破 5%，值班同学才手动把副本从 6 调到 14，延迟在 4 分钟内回落。

```text
20:14  qps=1800  cpu=28%  waiting=12   ttft_p99=0.8s
20:22  qps=2400  cpu=31%  waiting=95   ttft_p99=1.9s
20:33  qps=2900  cpu=33%  waiting=260  ttft_p99=3.8s
20:41  qps=3100  cpu=34%  waiting=470  ttft_p99=6.4s  timeout=5.1%
20:45  scale 6 -> 14 (manual)
20:49  qps=3100  cpu=71%  waiting=8    ttft_p99=0.9s
```

请注意最后一行：副本扩上去之后，CPU 才从 34% 跳到 71%。

这说明 CPU 不是扩容的原因，而是扩容的结果——它始终跟在真实负载的后面跑。

复盘会上有人问，能不能把 HPA 阈值从 60% 调到 30% 让它早点动。

答案是不能。阈值调低只会让它在正常波峰时乱扩，故障时依然扩不动，因为 34% 到 30% 之间的距离本就不代表负载翻倍。

### 1.2 CPU 利用率为什么天生滞后

CPU 在推理服务里扮演的是「搬运工」：收请求、做 tokenize、组 batch、把结果写回 socket。

这些工作的增长速度远小于 GPU 上矩阵乘的增长速度，所以 QPS 翻倍时 CPU 可能只涨几个点。

更糟的是 CPU 指标被平均了。一个 8 核 Pod 里通常只有 1～2 个线程在真正干活，`container_cpu_usage` 除以 limit 得到的百分比天然偏低。

| 观测项 | 故障时数值 | 是否反映瓶颈 | 说明 |
|---|---|---|---|
| CPU 利用率 | 32% → 34% | 否 | 与 QPS 弱相关，被多核平均稀释 |
| GPU SM 利用率 | 88% → 97% | 部分是 | 高利用率下仍可能因 batch 未满而降效 |
| 排队请求数 | 12 → 470 | 是 | 最直接反映供给不足 |
| TTFT P99 | 0.8s → 6.4s | 是 | 用户可感知的最终结果 |

### 1.3 GPU 推理的瓶颈到底在哪

LLM 推理的耗时由两段组成：prefill 处理整段 prompt，decode 逐 token 生成。

prefill 是计算密集型，decode 是显存带宽密集型，两者的资源画像完全不同，却共享同一张卡。

并发上来之后，decode 阶段每个请求都要读一遍 KV Cache 和权重，显存带宽被打满，单 token 延迟上升，队列开始堆积。

结论很直接：**扩缩容要盯的是队列和延迟，不是算力占用率。**

补一句量化经验：在 A100 上跑 7B 模型，batch 从 8 提到 32，吞吐能涨两倍多，但单 token 延迟也会涨一倍。

这意味着同样的卡，调度策略不同能差出一倍容量，扩缩容必须和调度策略一起调，否则算出来的阈值没有意义。

## 二、排队长度与 TPOT 扩容信号

### 2.1 三个候选信号的取舍

我们把候选信号压缩到三个：QPS、排队长度、TPOT。

QPS 的问题是它不区分请求大小，一个 8K prompt 和一个 200 token 的请求在 QPS 上完全等价，但资源消耗差二十倍。

TPOT 最贴近用户体验，但它依赖服务端埋点，而且对长尾请求过于敏感，容易放大噪声。

排队长度是折中方案：推理引擎直接暴露，几乎零采集成本，并且与「还差多少算力」近似线性相关。

还有一个隐形的信号是显存占用。它不随流量瞬间变化，但能告诉你距离 OOM 还有多少空间，适合做保护而不是扩容。

| 信号 | 采集成本 | 对长 prompt 敏感 | 适合做 | 不适合做 |
|---|---|---|---|---|
| QPS | 低 | 否 | 容量规划 | 扩容触发 |
| 排队长度 | 低 | 是 | 扩容触发 | 缩容判断 |
| TPOT P95 | 中 | 是 | 扩容触发 + SLO 告警 | 单实例决策 |
| KV Cache 占用 | 低 | 是 | 缩容判断 | 扩容触发 |

最终配置：**扩容看排队长度加 TPOT，缩容看 KV Cache 占用与低负载持续时长。**

### 2.2 排队长度怎么采才准

vLLM 在 `/metrics` 暴露了 `vllm:num_requests_waiting`，直接拿它当阈值会踩两个坑。

第一，多副本时这个指标是 per-pod 的，必须先聚合再判断，否则单副本抖动会误触发。

第二，排队长度和副本数是耦合的，10 个副本各排 30 条与 2 个副本各排 150 条，总排队一样但前者健康得多。

所以阈值要写成「每副本平均排队数」，而不是绝对值。

```python
# 把 per-pod 排队数聚合成「每副本平均排队」，再做阈值判断
import requests

def avg_waiting(prom: str, deploy: str) -> float:
    q = (f'sum(vllm:num_requests_waiting{{deployment="{deploy}"}})'
         f' / count(vllm:num_requests_waiting{{deployment="{deploy}"}})')
    r = requests.get(f"{prom}/api/v1/query", params={"query": q}, timeout=3)
    res = r.json()["data"]["result"]
    return float(res[0]["value"][1]) if res else 0.0

for d in ("qwen-chat", "embed-svc"):
    v = avg_waiting("http://prom:9090", d)
    print(f"{d} avg_waiting={v:.1f} need_scale={v > 25}")
```

这段代码每 15 秒跑一次，把结果写回一个自定义指标，供控制器读取。

还有个细节：采集超时必须设得比 polling 间隔短，否则 Prometheus 抖动一次就会让控制器拿到空值，把副本数当成 0 处理。

### 2.3 两个延迟口径对齐

TTFT 和 TPOT 的口径必须先对齐，否则跨团队永远对不上账。

我们的定义是：TTFT 从网关收到请求算起，到第一个 token 写回客户端；TPOT 是首 token 之后每个 token 的平均间隔。

注意 TTFT 必须包含网关排队时间，否则扩容决策会漏掉最前面那一段，而这恰恰是大促时最长的一段。

```sql
-- 从请求明细表算 p95，窗口 5 分钟，按模型分组
SELECT model,
       quantile(0.95)(ttft_ms)  AS ttft_p95,
       quantile(0.95)(tpot_ms)  AS tpot_p95,
       countIf(queue_wait_ms > 200) AS slow_admit
FROM inference_request_log
WHERE ts >= now() - INTERVAL 5 MINUTE
GROUP BY model
HAVING ttft_p95 > 1200 OR tpot_p95 > 80
```

这条 SQL 同时服务两个用途：扩容判据，以及每日 SLO 复盘的依据。

## 三、控制器参数与扩缩容步长

### 3.1 KEDA 触发器怎么写

HPA 的 `external` 指标类型能用，但 KEDA 的 Prometheus scaler 在表达式和容错上更好写。

关键是 `threshold` 的含义：它是「每个副本的目标值」，不是全局阈值，这一点写错会直接把副本数算成十倍。

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata: {name: qwen-chat}
spec:
  scaleTargetRef: {name: qwen-chat}
  minReplicaCount: 4
  maxReplicaCount: 40
  pollingInterval: 15
  cooldownPeriod: 300
  advanced:
    horizontalPodAutoscalerConfig:
      behavior:
        scaleUp:
          stabilizationWindowSeconds: 30
          policies: [{type: Percent, value: 100, periodSeconds: 30}]
        scaleDown:
          stabilizationWindowSeconds: 600
          policies: [{type: Pods, value: 1, periodSeconds: 120}]
  triggers:
    - type: prometheus
      metadata:
        serverAddress: http://prom:9090
        query: sum(vllm:num_requests_waiting) / count(vllm:num_requests_waiting)
        threshold: "25"
```

### 3.2 稳定窗口与容忍度

`stabilizationWindowSeconds` 是抑制抖动最有效的旋钮，代价是响应变慢。

我们的取值是扩容 30 秒、缩容 600 秒。差距二十倍是有意的：扩容慢了会掉 SLO，缩容慢了只是多花点钱。

窗口不能凭感觉设。我们是在压测里用不同窗口各跑十轮，看副本曲线的方差和 SLO 达成率，才定下这组数。

| 参数 | 初值 | 调优后 | 作用 | 调错的后果 |
|---|---|---|---|---|
| 扩容稳定窗口 | 300s | 30s | 抑制扩容抖动 | 太大会错过突发 |
| 缩容稳定窗口 | 300s | 600s | 抑制缩容抖动 | 太小会反复伸缩 |
| 每副本排队阈值 | 50 | 25 | 触发灵敏度 | 太大响应迟钝 |
| 单次扩容比例 | 100% | 100% | 步长 | 太小追不上突发 |
| 冷却时间 | 60s | 300s | 两次伸缩间隔 | 太小产生震荡 |

### 3.3 扩容决策的完整链路

从指标到 Pod Ready，中间有四个串行环节，任何一个卡住，表现都是「扩容没生效」。

排查时不要只看副本数，要看这四个环节各自的耗时，否则会把冷启动慢误判成控制器失灵。

```mermaid
flowchart LR
    A[指标采集 15s] --> B{每副本排队 > 25?}
    B -- 否 --> A
    B -- 是 --> C[KEDA 写 desiredReplicas]
    C --> D[HPA 调整 ReplicaSet]
    D --> E{预热池有空闲?}
    E -- 有 --> F[直接绑定 30s]
    E -- 无 --> G[拉起新 Pod 4~9min]
    F --> H[Ready 并接入]
    G --> H
    H --> A
```

链路里最长的环节是 G，也就是冷启动，第五章专门拆解。

排查时我们的固定顺序是：先看 KEDA 有没有写出 desiredReplicas，再看 ReplicaSet 有没有创建 Pod，最后看 Pod 卡在哪一段启动。

三层里任何一层断了，表象都是「副本没变」，但修复动作完全不同，不要一上来就怀疑指标。

## 四、缩容保守策略与抖动抑制

### 4.1 缩容为什么必须比扩容慢

扩容是补资源，最坏结果是慢；缩容是撤资源，最坏结果是正在服务的实例被摘掉，请求直接失败。

GPU 实例还有一个额外约束：摘掉之后想再拉起来要几分钟，抖动一次的成本远高于多留十分钟。

所以缩容只有一条原则：**宁可多留，不可误摘。**\n\n我们算过一笔账：40 个副本多留 10 分钟，成本约等于两杯咖啡；而一次缩容误摘导致的批量超时，赔偿和工单成本是它的上百倍。

### 4.2 滞回区间与双重条件

单一阈值必然抖动，因为负载在阈值附近波动时判断会来回翻转。

我们的做法是设置滞回区间：扩容阈值 25，缩容阈值 8，中间 17 的宽度作为死区。

同时要求缩容必须满足两个条件：每副本排队小于 8，且该状态持续 10 分钟。

### 4.3 优雅摘流与在途请求

Kubernetes 的 `terminationGracePeriodSeconds` 默认 30 秒，对长文本生成远远不够。

一个 2,000 token 的输出在 decode 阶段可能要 60～90 秒，30 秒的宽限期会直接把连接切断。

```bash
# 摘流前的自检：在途请求清零才允许删除
POD=$1
while true; do
  inflight=$(curl -s "http://$POD:8000/metrics" \
    | awk '/vllm:num_requests_running/{print $2}')
  echo "inflight=$inflight"
  [ "${inflight%.*}" -eq 0 ] && break
  sleep 2
done
echo "drained, safe to delete $POD"
```

我们把宽限期调到 180 秒，并在 `preStop` 里先调 `/drain` 让实例停止接收新请求，再等排队清零。

这一步做完之后，缩容导致的 5xx 从每天 30～50 次降到了 0。

| 配置项 | 默认值 | 我们的值 | 原因 |
|---|---|---|---|
| terminationGracePeriodSeconds | 30 | 180 | 覆盖最长生成时间 |
| preStop 动作 | 无 | /drain + 轮询 | 先摘流再退出 |
| 缩容稳定窗口 | 300s | 600s | 避免毛刺触发 |
| 最小副本数 | 2 | 4 | 保底容量 + 预热 |

## 五、冷启动延迟的六段拆解

### 5.1 六段耗时实测

「冷启动要五分钟」是一个笼统说法，拆开看每一段的优化手段完全不同。

我们在一台 A100 80G 节点上，用 7B 模型、bf16 权重、vLLM 0.6 实测了 30 次取中位数。

| 阶段 | 耗时中位数 | 占比 | 主要瓶颈 |
|---|---|---|---|
| 调度到节点 | 8s | 3% | GPU 资源碎片 |
| 拉取镜像 | 95s | 26% | 镜像 14GB，跨区拉取 |
| 容器启动 | 12s | 3% | 依赖初始化 |
| 权重加载到显存 | 150s | 41% | 磁盘读 + H2D 拷贝 |
| CUDA Graph 捕获 | 55s | 15% | 编译耗时 |
| 健康检查通过 | 42s | 12% | 探针间隔过长 |

六段加起来 362 秒，和值班同学感知的「五六分钟」对得上。

拆完之后优先级很清楚：先把 150 秒的权重加载和 95 秒的镜像拉取干掉，剩下的零碎加起来不到两分钟，不值得再投人力。

### 5.2 权重加载才是真正的大头

镜像拉取看起来慢，但它可以靠预热节点和 P2P 分发解决；权重加载是硬耗时，只能靠缩短数据路径。

从网络存储读 14GB 权重，实测吞吐 210MB/s，光读就要 68 秒；再经 PCIe 写入显存又是 40 多秒。

换成节点本地 NVMe 之后，读吞吐提到 1.8GB/s，这一段从 150 秒压到 22 秒。

再往下一步是让多个 Pod 共享同一份权重文件的内存页，但这需要改引擎的加载逻辑，投入产出比不高，我们暂时没做。

### 5.3 模型缓存与探针调优

`initialDelaySeconds` 设成 300 是一种偷懒做法，它让每个 Pod 白等五分钟。

正确做法是暴露一个真实的 `/ready` 接口，在权重加载和 CUDA Graph 捕获都完成之后才返回 200，探针间隔 5 秒。

```bash
# 冷启动分段打点，定位到底卡在哪一段
start=$(date +%s)
curl -sf -o /dev/null http://$POD:8000/ready && echo "ready at $(( $(date +%s) - start ))s"
kubectl logs $POD | grep -E "load_weight|graph_capture" | while read -r l; do
  echo "$(( $(date +%s) - start ))s  $l"
done
```

探针从 300 秒初始等待加 10 秒间隔，改成 5 秒间隔加真实就绪判断，平均省下 280 秒。

## 六、预热池与镜像加速实践

### 6.1 常驻预热池的容量

冷启动即使压到 60 秒以内，也追不上秒级突发，所以必须有预热池。

预热池的本质是用钱换时间：常驻 N 个已加载权重、但不接流量的实例，扩容时直接绑定。

我们的容量公式是「日常峰值副本数乘以 15%」，40 副本的集群常驻 6 个预热实例。\n\n这个比例在大促前一周会临时提到 30%，大促结束当天再降回去，避免平时白烧显卡。

### 6.2 镜像分层与预热脚本

14GB 的镜像里，12GB 是权重。把权重从镜像里剥出来放到宿主机目录，镜像能降到 1.9GB。

```dockerfile
FROM vllm/vllm-openai:v0.6.3
# 权重不打进镜像，运行时从宿主目录挂载
ENV HF_HOME=/models
ENV VLLM_WORKER_MULTIPROC_METHOD=spawn
COPY entrypoint.sh /usr/local/bin/entrypoint.sh
RUN chmod +x /usr/local/bin/entrypoint.sh
ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]
```

镜像瘦身之后，拉取时间从 95 秒降到 14 秒，跨区扩容的成功率也明显上升。

宿主机目录用 DaemonSet 预热：每个节点在空闲时段把权重拉到本地盘，Pod 启动时直接读。

### 6.3 预热实例如何接入流量

预热实例不接流量，但必须被 Service 的 Endpoint 排除，否则流量会打到未就绪的实例上。

做法是给预热 Pod 打 `warm=true` 标签，Service 的 selector 只匹配 `warm=false`。

扩容时由控制器把标签改掉并触发就绪探针，这个过程是秒级的，比新拉 Pod 快两个数量级。

要注意预热实例的显存是被占住的，空闲时它不产生任何吞吐，所以比例不能拍大，否则日常成本会难看到解释不清。

| 方案 | 扩容耗时 | 成本 | 适用场景 |
|---|---|---|---|
| 纯冷启动 | 4～9 分钟 | 最低 | 离线批处理 |
| 预热池 15% | 20～40 秒 | +15% GPU | 在线对话 |
| 预热池 30% | 20～40 秒 | +30% GPU | 大促保底 |

## 七、GPU 申请回收与配额治理

### 7.1 节点池与型号隔离

不同 GPU 型号的显存和算力不同，混部会让调度器把 7B 模型塞进 24G 卡，然后 OOM。

我们按型号拆了三个节点池：A100-80G 跑主模型，L20-48G 跑小模型和 embedding，T4 跑离线任务。

节点池之间用 taint 隔离，只有声明了对应 toleration 的 Pod 才能调度进去。

隔离的副作用是碎片变多，所以每个池都要留出 10% 的余量，否则大促时会卡在「有卡但型号不对」这种最难受的状态。

### 7.2 回收顺序与资源碎片

缩容时先回收哪些 Pod，直接影响碎片率。

优先回收「同节点上剩余实例最少」的 Pod，这样能尽快腾空整台机器，让节点缩容器把机器退掉。

如果反着来，每个节点都剩一两个 Pod，机器一台也退不掉，账单照付。

| 回收策略 | 节点腾空率 | 月度 GPU 成本 | 说明 |
|---|---|---|---|
| 随机回收 | 38% | 100% | 最差，机器长期半空 |
| 按创建时间 | 52% | 91% | 简单但碎片多 |
| 按节点剩余数最少 | 79% | 74% | 我们的选择 |
| 剩余数最少 + 打散 | 84% | 71% | 需要额外调度约束 |

### 7.3 配额与优先级抢占

多团队共用集群时，配额必须显式声明，否则一个训练任务能把推理的卡全占满。

推理命名空间用 `inference-critical` 优先级，训练任务用 `batch-low`，资源紧张时训练被抢占、推理不受影响。

```json
{
  "namespace": "llm-infer",
  "resourceQuota": {
    "requests.nvidia.com/gpu": "64",
    "limits.nvidia.com/gpu": "64"
  },
  "priorityClass": "inference-critical",
  "preemption": {
    "enabled": true,
    "victimPriority": "batch-low"
  }
}
```

## 八、压测验证与上线检查清单

### 8.1 压测脚本与到达率控制

扩容策略不上压测就等于没做，因为阈值和步长基本都是拍出来的。

压测的关键是控制「到达率」而不是「并发数」：固定并发在服务变慢时会自动降低 QPS，测不出雪崩。

```python
import asyncio, time, aiohttp

async def one(session, url, sem):
    async with sem:
        t0 = time.monotonic()
        async with session.post(url, json={"prompt": "x" * 2000}) as r:
            await r.content.read(1)   # 读到首字节即视为首 token
        return time.monotonic() - t0

async def main(rate, dur, url):
    sem, out = asyncio.Semaphore(400), []
    async with aiohttp.ClientSession() as s:
        for _ in range(rate * dur):
            out.append(asyncio.create_task(one(s, url, sem)))
            await asyncio.sleep(1 / rate)
        return await asyncio.gather(*out, return_exceptions=True)

res = asyncio.run(main(40, 600, "http://gw/v1/chat"))
lat = sorted(r for r in res if isinstance(r, float))
print("ok", len(lat), "p95_ttft", round(lat[int(len(lat) * .95)], 2))
```

用 40 QPS 持续 10 分钟，观察扩容是否在 90 秒内完成、首字延迟 P95 是否守住 1.2 秒。

压测还要跑一轮「断崖」：从 40 QPS 在 30 秒内掉到 2 QPS，看缩容会不会误摘实例，以及摘流期间有没有 5xx。

### 8.2 六个高频踩坑

下面六条都是我们真实踩过、并且每条都造成过线上影响的。

| 坑 | 现象 | 根因 | 处理 |
|---|---|---|---|
| 用 CPU 做扩容指标 | 高负载不扩容 | 指标与瓶颈无关 | 换排队长度 + TPOT |
| 缩容没有滞回区间 | 副本数反复震荡 | 单阈值判断 | 扩容 25 / 缩容 8 |
| 宽限期沿用默认 30s | 缩容时 5xx 突增 | 长生成被强杀 | 调到 180s + drain |
| 探针初始等待过大 | 每个 Pod 白等五分钟 | 固定等待代替真实就绪 | 真实 /ready 接口 |
| 权重打进镜像 | 拉取要 95 秒 | 镜像 14GB | 权重外挂 + 分层 |
| 缩容随机挑 Pod | 节点腾不空 | 资源碎片化 | 优先回收剩余最少节点 |

### 8.3 上线前检查清单

清单按「指标、控制器、冷启动、资源」四组排列，每条都要有明确证据，不接受口头确认。

我们的做法是把它做成发布前的阻塞项：任何一条拿不出截图或查询结果，发布流水线就卡在那里。

- **指标**：排队长度已按副本数归一化；TPOT P95 已接入告警；采集间隔不超过 15 秒。
- **控制器**：扩容稳定窗口不超过 60 秒；缩容稳定窗口不低于 600 秒；最小副本不少于 4。
- **冷启动**：六段耗时已分段打点；权重走本地盘；就绪探针为真实判断。
- **资源**：节点池按型号隔离；缩容回收按节点剩余数排序；配额与优先级已声明。

最后一条经验：这套配置上线后我们把它固化成了一个 ConfigMap 模板。

新服务接入时只需要改三个数字——最小副本、每副本排队阈值、预热池比例，其余全部复用。
