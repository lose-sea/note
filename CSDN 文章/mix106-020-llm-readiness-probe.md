# LLM 推理服务健康检查实战：就绪探针与显存鉴权

> 凌晨两点 K8s 集群突然持续滚动重启，线上 70B 量化模型服务彻底不可用，原因却是就绪探针没做鉴权检查、存活探针又把瞬时排队误判成死锁。

> 另一次故障更隐蔽：推理 Pod 显存耗尽触发 OOMKill，Service 却还把它挂在负载均衡后端，导致上游网关连续 40 秒把请求打进了僵尸容器。

> 本文总结我在多套 vLLM、TGI 与 SGLang 集群中落地健康检查的经验，把探针分层、显存鉴权探测、优雅摘流和发布前自检一次讲透。

## 一、推理服务探针为何频频误杀

传统微服务习惯复用同一个 `/health` 接口同时挂接存活探针与就绪探针，在 LLM 推理服务上这是最容易埋雷的做法。大模型冷启动往往要加载几十 GB 权重并进行 CUDA 图捕获，耗时动辄 3 到 8 分钟。

如果存活探针针对这个慢启动过程设置 10 秒超时、失败 3 次重启，容器会在模型加载到一半时被 kubelet 反复杀掉，进入典型的 CrashLoopBackOff。我们曾在 72B 模型上线当天见过连续重启 17 次的记录。

另一个常见误杀来自排队等待。高并发时段推理前向队列堆积，请求耗时飙升，如果探针直接调用一次真实 `generate` 或对话接口，探针超时会把仍然健康但正忙的节点踢出就绪列表，反过来加重剩余节点拥塞。

还有一个经常被忽视的现状是，很多团队把探针配置交给通用 Helm Chart 默认值，探针周期 10 秒、超时 1 秒、失败阈值 3 次，完全是照着无状态接口服务抄过来的。

显存申请与释放本身就是毫秒到百毫秒级的抖动源，尤其当节点同时跑着日志采集和监控代理时，单次探针请求偶尔跨过 1 秒并不代表推理进程挂了。我们需要明确区分“忙”与“坏”。

之前有一次夜间流量高峰，某个副本只是排队积压了 9 秒，就被存活探针判定失败并重启。重启后模型冷启动又花了 4 分钟，集群容量瞬间少掉四分之一，最后演变成连环雪崩。

| 误判类型 | 触发场景 | 结果表现 | 正确做法 |
| --- | --- | --- | --- |
| 冷启动被杀 | 模型加载超 5 分钟 | CrashLoopBackOff | 独立配置 startupProbe 宽限 15 分钟 |
| 繁忙期假死 | 队列排队 8 秒 | 误摘流引发雪崩 | 探针只查调度可用，不跑重推理 |
| 显存泄漏未发现 | 碎片率超 95% | 持续 OOM 或请求失败 | 就绪探测加 NVML 显存余量检查 |
| 鉴权失效仍接流 | 密钥轮换未热更 | 上游全量 401 | readiness 校验鉴权配置一致性 |
| 僵尸进程被保留 | 进程存活但事件循环卡死 | 请求超时后才摘除 | 存活探针独立检查心跳与事件循环 |

还有团队喜欢在探针里拼一次数据库或 Redis 心跳，一旦外部依赖抖动就立刻把仍然健康的 GPU 节点摘掉。对推理服务来说，外部依赖故障更应该靠限流降级阈值处理，而不是靠存活探针全量误杀。

因此，推理服务必须把健康检查拆成三个独立维度：启动是否完成、当前能否安全接收流量、以及进程是否仍在响应。三者共用同一路径，几乎一定会在高负载下打架。

## 二、存活就绪与启动探针分工

在 Kubernetes 中，`startupProbe` 拥有最高的保护优先级：只要它还没成功，liveness 与 readiness 都不会启动。这正好适配模型加载耗时长的特点。

我们把推理 Pod 的启动探测间隔设为 10 秒，失败阈值放宽到 90 次，合 15 分钟。模型权重从对象存储加载完毕、KV-Cache 初始化完成、预热请求跑通后，`/startupz` 才返回 200。

```mermaid
flowchart TD
    A[Pod 创建启动] --> B[startupProbe 轮询 /startupz]
    B -- 15分钟内未通过 --> C[重启容器]
    B -- 通过 200 --> D[readinessProbe 轮询 /readyz]
    D -- NVML/鉴权/队列均健康 --> E[挂入 Service 接流]
    D -- 显存低或队列满 --> F[返回 503 摘流]
    E --> G[livenessProbe 检查 /livez]
    G -- 连续3次失败 --> C
    G -- 正常 --> E
```

`/livez` 只回答“进程主循环有没有卡死”，绝对不应该触碰 GPU 全矩阵计算或外部 Redis 鉴权中心。我们把存活探针超时设为 2 秒、周期 15 秒、失败阈值 4 次，避免因为瞬时垃圾回收或锁竞争误判。

`/readyz` 则承担“能否接流”的全部业务判断：模型句柄非空、GPU 显存余量大于阈值、推理队列深度未越界、下游依赖可达、鉴权票据有效。任何一项不满足就立刻返回 503。

同时，我们在 Deployment 里配齐 `terminationGracePeriodSeconds` 与 `preStop` 钩子。收到终止信号后，先让 `/readyz` 立即翻转成 503，再等 15 秒让 kube-proxy 与 Ingress 完成路由同步，然后才开始拒绝新连接并排空在途请求。

三个探针的参数取舍也有明确原则：启动探测关注“等得起”，周期可以放慢到 10～15 秒，但失败窗口要足够覆盖冷启动；就绪探测关注“摘得快”，周期控制在 5 秒，连续 2 次失败即摘流；存活探测关注“不误杀”，周期 15 秒、阈值 4 次。

这里有个反直觉的细节：就绪探针周期越短，并不意味着线上体验越稳。过短的 1 秒周期会让单节点每秒承受一次 HTTP 探测，在 200 副本规模下给控制面和本机监听线程增加无谓压力，最终反而放大抖动。

我们后来把就绪探测周期定在 5 秒、超时 3 秒，并配合网关健康检查做二级摘流。实测发现摘流生效时间仍能稳定在 6～8 秒以内，单节点探针 QPS 却降低了 80%。

还要特别关注就绪探针的“返回体大小”。探针响应控制在 1 KB 以内即可，不要把完整模型列表或数百个指标全塞进健康接口，否则 200 个副本每 5 秒一起拉取，控制面带宽和日志采集都会被拖慢。

## 三、显存可用性与碎片率探测实践

LLM 服务最常见的物理杀手不是 CPU 飙高，而是显存悄悄耗尽或碎片化。PyTorch 显存分配器在长跑后可能预留大量碎片块，即便 `nvidia-smi` 看起来还有空间，新请求仍可能直接抛出 OOM。

我在就绪检查里增加了基于 NVML 的轻量探测。每次检查只读设备占用与空闲显存，不触发 CUDA 上下文切换，单次耗时控制在 15 毫秒以内，并设置 3 秒缓存避免高频探针压垮 NVML 驱动。

```python
import time, pynvml

_ready = False
_cache = {"ts": 0.0, "ok": False, "detail": {}}

def check_gpu_vram(min_free_mb=2048):
    global _ready
    now = time.time()
    if now - _cache["ts"] < 3.0:
        return _cache["ok"], _cache["detail"]
    if not _ready:
        pynvml.nvmlInit()
        _ready = True
    handle = pynvml.nvmlDeviceGetHandleByIndex(0)
    mem = pynvml.nvmlDeviceGetMemoryInfo(handle)
    free_mb = mem.free // (1024 * 1024)
    ok = free_mb >= min_free_mb
    _cache.update(ts=now, ok=ok, detail={"free_mb": free_mb, "min_free_mb": min_free_mb})
    return ok, _cache["detail"]
```

阈值不是拍脑袋定的。我们的 32B 模型在含 KV-Cache 的稳态下，单并发预填充峰值额外占用约 1.2 GB，因此把 `min_free_mb` 设为 2048 MB 留出安全垫；70B 双卡部署则把阈值上调到每卡 3072 MB。

除了绝对余量，我们还采集 NVML 的 GPU 温度与 ECC 纠错计数。如果某张卡的温度在 5 分钟内持续高于 88 摄氏度，或者出现非零的不可纠正 ECC 错误，就绪探针会提前返回 503 让运维巡检，而不是硬撑到驱动报错。

有一个容易踩的坑是区分“已用显存”和“可分配显存”。部分量化推理框架会预申请接近全卡容量的内存池，即使当前只有 3 个请求在跑，`nvidia-smi` 也会显示占用 95%。如果机械地按“总占用超过 90%”就摘流，所有副本都会在启动后立刻不可用。

我们的判断标准改为“最低可用余量 + 队列水位”联动，并只在探针内读取不耗时统计的 `mem.free`。同时给显存监控单独打埋点，让 Prometheus 能看趋势而不是只看瞬时值。

对多卡模型推理服务，NVML 检查要遍历容器实际可见的所有 GPU 卡号，不能只看第 0 张卡。我们曾遇到第 0 张卡余量充足、第 1 张卡因张量并行碎片爆满的情况，单卡检查让流量持续打进必崩节点，改成全卡取最小值后问题当天就消失了。

```json
{
  "status": "degraded",
  "ready": false,
  "checks": {
    "model_loaded": true,
    "gpu_vram": { "device": 0, "free_mb": 1180, "threshold_mb": 2048, "ok": false },
    "queue_depth": { "waiting": 46, "limit": 64, "ok": true },
    "auth_bundle": { "version": "v2026-12-18", "ttl_ok": true, "ok": true }
  },
  "timestamp": "2026-12-28T12:05:11Z"
}
```

把每项子检查结果写进 JSON 响应，排障时一眼就能看出是显存余量不够还是鉴权配置过期，不用再登容器翻日志。

## 四、模型权重加载与预热校验

`startupProbe` 返回 200 并不代表服务真的可用，只代表进程把权重映射进了内存。如果模型文件损坏、LoRA 适配器缺失或 tokenizer 词表不对，首个真实请求才会返回 500。

我们在启动流程里加了三道轻量校验：文件清单 SHA256 抽检、tokenizer 编码往返自检、以及一条极短提示词的预热推理，限制最大生成 4 个 token。预热既能提前触发 cuBLAS 与 CUDA Graph 初始化，也能验证端到端生成链路畅通。

```text
[00:00:01] loading safetensors shards (14/14) from /models/qwen-72b-awq
[00:02:43] weights mapped, verifying manifest sha256...
[00:02:49] tokenizer roundtrip ok, vocab=152064
[00:03:12] capturing cuda graph batch_sizes=[1,4,8,16]
[00:04:08] warmup decode ok latency_ms=142 first_token_ms=310
[00:04:09] startupz=200, readyz=503(drain_wait disabled)
```

注意预热完成后，我们不会立刻让节点接收线上流量，而是额外留 10 秒抖动观察期，确认显存不再持续上涨、推理线程池所有 worker 都已就绪，再把 `/readyz` 放行。

如果预热推理超时或返回异常 token，进程会主动记录错误并以非零状态退出，让 K8s 拉起干净容器重试，而不是让一个半残状态强行对外提供接口。

预热提示词不是随便写一句问候语就完事。我们固定使用一段约 800 token 的多轮中文提示，让它实际跑完 tokenizer、调度器、attention kernel 和 detokenizer 四个环节，避免只初始化了前半段，线上长输入照样出错。

对使用 LoRA 多租户插件的集群，还要逐一加载每个常驻适配器并做极短推理检查。曾经有个客户上传了缺少配置文件的权重包，服务本身健康，但该租户请求全部报 500；后来把关卡前移到启动预热，坏适配器在发布阶段就被拦了下来。

如果使用模型文件共享存储，还需确认文件系统只读性能达标。曾遇到首次 mmap 权重时存储抖动导致 `startupProbe` 超时，后来我们把权重预先拉取到节点本地 NVMe 缓存，冷启动时间从 5 分 40 秒缩短到 2 分 15 秒。

预热产生的首个推理结果和耗时还会写入启动日志与指标，作为版本基线留档。新镜像发布时如果预热首字延迟比上一版高出 40% 以上，发布脚本会自动拦截，避免带着性能回退的配置流入线上。

## 五、鉴权链路与最小权限探针

很多人以为鉴权是网关层的事，推理 Pod 内部不需要关心。可一旦发生 API Key 轮换、mTLS 证书过期或环境变量漏注入，Pod 表面上完全健康，却会让所有请求集中返回 401。

我们把鉴权校验纳入就绪探针：探针携带只读的探针专用凭据，访问本机的 `/v1/models` 或内部鉴权校验端点，确认签名校验中间件加载正常、密钥文件可读且未过期。

这里有两个关键约束：第一，探针凭据必须与真实业务凭据隔离，只允许调用模型列表与健康接口，不能消耗推理额度更不能触发推理；第二，探针日志里必须脱敏鉴权头，严禁打印完整密钥。

```bash
# 外部探测与鉴权验证（使用独立只读探针 Token）
TOKEN=$(cat /run/secrets/probe-token)

curl -fsS --max-time 2 http://127.0.0.1:8000/livez

curl -fsS --max-time 4 \
  -H "Authorization: Bearer ${TOKEN}" \
  http://127.0.0.1:8000/readyz

curl -fsS --max-time 4 \
  -H "Authorization: Bearer ${TOKEN}" \
  http://127.0.0.1:8000/v1/models | jq -r '.data[0].id'
```

除了本机鉴权，还建议在网关侧检查推理实例与 Token 的映射关系。我们曾遇到一个新扩容节点挂了旧镜像，业务网关侧路由表还没来得及给它下发新密钥，结果该节点 `/readyz` 自检通过，却对真实流量全部 401。

解决办法是增加 `expected_key_version` 注入机制：通过 ConfigMap 挂载版本号，Pod 启动时读取本地环境变量并上报到就绪指标，Ingress 控制器只有在版本号匹配后才允许把该节点加入上游池。

另一种更隐蔽的鉴权故障是时间源偏差。如果短期票据只允许 30 秒时钟漂移，而某台 GPU 宿主机因为时钟同步服务异常慢了 45 秒，探针自检可能因为仍命中旧缓存而通过，真实网关请求却大面积验签失败。

因此就绪探针必须实际走一遍完整的中间件验签，不能复用提前算好的布尔变量。我们直接带着只读探针凭据访问本机模型列表接口，只要验签中间件、TTL 缓存与公钥刷新有任何一环失效，立刻 503 摘流。

在网关侧也做了双层防线：Ingress 上游健康检查同样探测 `/readyz` 并透传内部探针头，这样即使 K8s 的 Service 端点列表还没同步完，流量也不会打向过期节点。

另外，探针凭据文件挂载采用原子软链更新，避免密钥轮换瞬间读到半截文件。我们在轮换脚本里加了 3 秒双份共存窗口，确认新密钥验签成功后再清理旧文件，实现零停顿切换。

## 六、优雅摘流与滚动发布排空

大模型推理与普通 Web 服务有一个巨大差异：单个长上下文请求可能需要持续生成 20 到 60 秒。滚动更新时如果 Pod 收到终止信号就直接退出，在途请求会直接断流，客户端只能重试。

我们给每个 Pod 加了 `preStop` 脚本：向本地管理端口发送摘流指令，让 `/readyz` 立刻返回 503，同时在途计数器停止接收新请求。随后睡眠 15 秒等待所有上游网关刷新端点，再检查在途请求数归零。

```yaml
spec:
  replicas: 4
  strategy:
    rollingUpdate: { maxUnavailable: 1, maxSurge: 1 }
  template:
    spec:
      terminationGracePeriodSeconds: 120
      containers:
        - name: vllm
          readinessProbe:
            httpGet: { path: /readyz, port: 8000 }
            periodSeconds: 5
            timeoutSeconds: 3
            failureThreshold: 2
          livenessProbe:
            httpGet: { path: /livez, port: 8000 }
            periodSeconds: 15
            failureThreshold: 4
          startupProbe:
            httpGet: { path: /startupz, port: 8000 }
            periodSeconds: 10
            failureThreshold: 90
          lifecycle:
            preStop:
              exec: { command: ["sh", "-c", "curl -sm2 -XPOST localhost:8000/drain; sleep 15"] }
```

`terminationGracePeriodSeconds` 至少应大于“最长单请求耗时 + 30 秒”。我们的 P99 生成耗时为 55 秒，因此设为 120 秒；如果历史上出现过 90 秒的超长输出请求，还要在网关侧同步下调单请求最大时长上限。

滚动发布期间，`maxUnavailable` 设为 1、`maxSurge` 设为 1 是显存容量与可用性的平衡点。若 GPU 节点池显存吃紧，扩容新 Pod 时必须确认有整卡剩余，否则新旧 Pod 抢卡反而导致双端同时 OOM。

在排空过程中，本地还要维护一个原子在途计数器与 `draining` 状态位。收到摘流指令后立刻把 `/readyz` 置 503，同时在 60 秒内拒绝新请求但继续流式返回已受理请求，直到计数器归零或等待超时。

很多团队漏配了 `PodDisruptionBudget`。当节点自动缩容或 GPU 坏卡驱逐时，如果没有 PDB 约束，调度器可能一次性驱逐两个副本，直接让整个模型服务不可用。我们按副本数的 75% 设置 `minAvailable` 并允许执行驱逐。

```python
import threading

class DrainState:
    def __init__(self):
        self._lock = threading.Lock()
        self._inflight = 0
        self.draining = False

    def enter(self) -> bool:
        with self._lock:
            if self.draining:
                return False
            self._inflight += 1
            return True

    def exit(self):
        with self._lock:
            self._inflight = max(0, self._inflight - 1)

    def start_drain(self):
        with self._lock:
            self.draining = True
            return self._inflight
```

这套计数器让优雅下线不再依赖盲猜睡眠时间，排空完成时能够立刻释放 GPU 显存，缩短滚动发布总窗口近一半。

在滚动发布前，我们还会检查集群剩余算力是否支持“新 Pod 先就绪、旧 Pod 后排空”。如果显存只够跑满现有副本数，`maxSurge` 必须设为 0，发布窗口就只能整体错峰执行，而这些策略都应提前写进发布检查单里。

## 七、告警分级与故障自愈闭环

探针只负责摘流与重启，真正减少平均修复时间还要靠分级告警。我们把指标分成三级：L1 瞬时抖动仅记录不告警；L2 连续 30 秒未就绪触发值班群通知；L3 同一节点 5 分钟内两次 OOMKill 直接标脏并隔离出调度池。

```sql
CREATE TABLE inference_probe_events (
  id BIGSERIAL PRIMARY KEY,
  pod_name TEXT NOT NULL,
  node_name TEXT NOT NULL,
  check_name TEXT NOT NULL,
  status TEXT NOT NULL,
  free_vram_mb INT,
  queue_depth INT,
  detail JSONB,
  created_at TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_probe_pod_time
  ON inference_probe_events (pod_name, created_at DESC);
```

排障时我们直接按 Pod 查最近 50 条未就绪的原因分布。前阵子一次缓存雪崩，SQL 查出来 80% 失败来自队列深度超限，而显存检查完全正常，很快就把矛头指向了上游突发流量而不是 GPU 故障。

| 告警层级 | 判定条件 | 自动动作 | 人工介入要求 |
| --- | --- | --- | --- |
| L1 观察级 | 单次 readyz 返回 503 | 仅记日志与指标 | 无需介入 |
| L2 预警级 | 连续 30 秒未就绪 | 摘流并拉取堆栈诊断 | 值班群通知，15 分钟响应 |
| L3 故障级 | 2 次 OOMKill 或全线 401 | 节点打污点、回滚上一版本 | 立即呼出并排查显存 |
| L4 容灾级 | 可用副本低于 50% | 触发限流保底与扩容预案 | 升级至架构负责人 |

自愈闭环的重点是防止“反复重启打死集群”。当同一个副本集在 10 分钟内重启超过 4 次，我们会让控制器先熔断扩容事件，保留旧版本副本兜底，等人工确认显存参数或镜像变更后再继续滚动。

另外，探针事件表不能无限膨胀。我们的清理任务每小时归档 7 天前的明细记录，只保留聚合后的分位指标；同时禁止在 `detail` 字段里写入请求体与凭据信息，防止排障库变成敏感数据泄漏口。

```yaml
# 指标导出器侧的关键告警规则片段
groups:
  - name: llm-probe-alerts
    rules:
      - alert: LLMReadyDegraded
        expr: min_over_time(llm_ready{job="llm-infer"}[2m]) == 0
        for: 30s
        labels: { severity: warning }
      - alert: LLMOomQuarantine
        expr: increase(llm_oom_kills_total[5m]) >= 2
        for: 0s
        labels: { severity: critical }
```

把规则和隔离脚本联动后，过去需要人工盯着终端处理的显存泄漏，现在能在 90 秒内完成摘流、保留日志证据并自动隔离故障节点。

值得注意的是，隔离名单必须带自动解除条件。如果节点只是短暂网络抖动被标脏，却永远不再接收新 Pod，集群容量会越跑越少。我们统一在节点重启且连续 30 分钟探针正常后自动解除污点。

## 八、高频踩坑与发布检查清单

### 8.1 六个高频坑与排障

在很多次凌晨排障之后，我把最容易让团队花冤枉时间的**六个高频坑**整理成了对照表，方便新同事上线前逐项核对。

| 高频坑 | 典型故障现场 | 根因剖析 | 正确修复方案 |
| --- | --- | --- | --- |
| 存活与就绪混用 | 加载中被反复重启 | 未分离 startupProbe | 单独配置启动探针 90 次宽限 |
| 探针调用推理接口 | 高并发误摘流雪崩 | 探针受排队影响超时 | 探针只查状态与 NVML |
| 忽略显存碎片 | 日志报 CUDA OOM | 仅看容器内存不看 GPU | 接入 NVML 剩余显存与队列判断 |
| 鉴权探针不校验 | 网关全量返回 401 | 密钥过期或版本不匹配 | 探针校验只读凭据与密钥版本 |
| 无 preStop 排空 | 发布时大量连接中断 | 终止信号立即断在途请求 | 先翻 503 再等 15 秒排空 |
| 探针日志泄密 | 日志明文出现密钥 | 未对请求头脱敏 | 统一日志过滤器掩码鉴权头 |

### 8.2 上线前检查清单

1. 确认 Deployment 已同时配置 `startupProbe`、`readinessProbe`、`livenessProbe`，且三者路径完全隔离。
2. 核对 `startupProbe` 的周期乘以失败阈值大于模型冷启动 P99 耗时至少 2 倍。
3. 验证 `/livez` 不依赖外部网络与 GPU 重计算，单次响应时间稳定低于 50 毫秒。
4. 验证 `/readyz` 包含 NVML 显存余量、队列深度、模型加载与鉴权版本四项核心检查。
5. 使用独立只读探针凭据测试 401 场景，确认日志已脱敏且不合格节点会被立即摘流。
6. 在预发集群模拟长请求运行时触发滚动发布，确认发布期间 0 个 5xx 断流错误。
7. 核对 `terminationGracePeriodSeconds` 大于最长生成耗时 30 秒以上，并验证 OOMKill 连续次数触发隔离熔断。
