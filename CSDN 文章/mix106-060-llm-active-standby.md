# LLM 推理服务热备切换实战：主节点故障自动接管

> 去年双十一前夜，主推理节点的一块 A100 突然报 Xid 79，进程还活着、端口还通着，但请求全部卡死。
> 网关的健康检查只探了 TCP，整整 4 分钟都没把它摘掉，大屏上 P99 从 1.9 秒飙到 38 秒。
> 更尴尬的是备节点虽然开着机，模型却还没加载完，等我们手动切过去又花了 3 分钟。
> 那次事故之后，我重做了整套 LLM 推理热备方案，把接管时间压到 18 秒以内，下面把细节拆开讲。

## 一、主节点显存溢出后的接管危机

我们的推理集群当时是主备两台物理机，每台 2 张 A100 80GB，用 vLLM 跑 Qwen2.5-72B-Instruct 的 AWQ 量化版本，对外提供 OpenAI 兼容接口。

主节点 10.0.3.21 负责全部线上流量，备节点 10.0.3.22 平时只跑一台空壳进程占位。日均请求 48 万次，晚高峰 QPS 在 55 到 65 之间，P99 延迟约 1.9 秒。

故障当晚的请求里混入了大量 28K 以上的长上下文对话，显存水位被打到 96%。21 点 07 分，vLLM 进程没有退出，但 CUDA 上下文已经不可用，所有 generate 请求进入无限等待。

### 1.1 显存泄漏的连锁反应

事后看监控，显存是在 40 分钟内缓慢爬升的，从 71% 涨到 96%，中间没有任何告警。我们只配了进程存活和端口探活，对显存水位没有设阈值。

GPU 报 Xid 79 之后，进程的 /health 接口依然返回 200，因为它只检查 Python 主线程还活着。网关因此认定节点健康，持续把新请求塞进来。

更糟的是，备节点是冷备状态，模型权重还在 NFS 上，现场启动加载权重加预热大约需要 95 秒。运维手工改 VIP 又用了 2 分半，前端累计报了 142 次 504。

### 1.2 单活架构暴露的短板

那次故障把三个短板全部暴露出来：探活只看进程不看业务、备节点没有预热、切换完全依赖人工。三者叠加，把一个本可 20 秒解决的问题拖成了 4 分钟以上的故障。

我算过一笔账，晚高峰每分钟大约承载 3,600 次请求，4 分半的不可用意味着两万多条对话超时，其中约 6% 的用户直接离开。业务侧对这次事故的定级是 P1。

| 故障环节 | 当时表现 | 影响时长 | 改造方向 |
| --- | --- | --- | --- |
| 故障发现 | 仅 TCP 探活，进程假活 | 约 240 秒 | 业务级探活加显存水位 |
| 备节点准备 | 冷备，权重未加载 | 约 95 秒 | 温备常驻权重与预热 |
| 流量切换 | 人工改 VIP 与 upstream | 约 150 秒 | 自动摘流与漂移 |
| 连接排空 | 长连接直接断开 | 约 30 秒 | 优雅排空加重试 |
| 告警通知 | 靠大屏人工发现 | 约 60 秒 | 状态机事件联动告警 |

## 二、主备冷热取舍与架构选型

故障复盘的第一件事，是重新定义「备节点应该热到什么程度」。团队讨论过冷备、温备、热备和双活四种方案，每一种的成本和切换能力差别非常大。

我们的约束很明确：GPU 只有四张卡，业务预算不允许再买机器。所以双活不现实，只能在两机四卡之间做文章，把备节点做成「权重常驻、少量算力预留」的形态。

### 2.1 冷备温备与真热备对比

冷备只保证机器在线，切换时现加载权重，耗时 90 秒以上，只适合离线任务。温备提前把权重从 NVMe 读进主机内存，切换时还要补一轮显存与 CUDA Graph 初始化，实测 34 秒。

真热备则是进程常驻、权重进显存、KV 缓存池预先分配，并保持少量并发请求持续自测。我们最后选了真热备，代价是备节点常驻占用约 46GB 显存和 12% 的额外电费。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant G as 接入网关
    participant P as 主节点 10.0.3.21
    participant S as 备节点 10.0.3.22
    participant E as etcd 租约
    C->>G: 推理请求
    G->>P: 转发(主权重100)
    P-->>G: 正常响应
    Note over P: GPU Xid/探活失败
    P--xE: 租约停止续期
    G->>P: 业务探活连续3次失败
    G->>G: 摘除主节点(权重0)
    G->>S: 流量切换(权重100)
    S-->>G: 预热副本秒级接管
    G-->>C: 请求在重试窗口内成功
```

图里最关键的其实是 etcd 租约和网关摘流这两条线。它们互相独立，任意一条失效时另一条仍能兜底，避免单点判断失误导致双写或双断。

### 2.2 双活与主备的成本账

双活并非不好，只是对我们不划算。两台节点各承担 50% 流量，单机故障时只需把权重切到 100%，切换时间可以压到 3 秒以内，但推理吞吐在平时会掉一截。

主计算一下，A100 的推理吞吐在批大小 64 时约 2.4 倍于批大小 32，双活相当于长期损失 17% 的吞吐效率。再考虑 KV 缓存对半拆分后的命中率下降，最终主备热备更合适。

| 方案 | 切换耗时 | 额外硬件成本 | 平时吞吐利用率 | 适用场景 |
| --- | --- | --- | --- | --- |
| 冷备 | 95 秒以上 | 无 | 100% | 离线批处理 |
| 温备 | 34 秒 | 无 | 99% | 可容忍半分钟抖动 |
| 真热备 | 15 到 20 秒 | 备机常驻电费 | 97% | 在线对话服务 |
| 双活 | 3 秒以内 | 需补 1 台整机 | 83% | 极高 SLA 金融场景 |

如果对 5 秒内切换有硬要求，我还是建议直接上双活加多副本，热备再快也快不过已经在跑的副本。

还有一个常被忽视的成本是环境一致性。热备要求主备的驱动版本、CUDA 版本、vLLM 版本和模型量化格式完全一致，否则备节点接管后很容易出现算子回退或精度漂移。

我们后来把推理环境全部容器化，镜像 SHA 写进部署清单，主备启动时比对镜像摘要，不一致直接拒绝注册为备节点。这一条在第二次驱动升级时就拦住了一次漏升级的事故。

## 三、健康探测与故障判定机制

热备能不能快速接管，七成取决于故障判定准不准。判定太松会拖慢切换，判定太紧会频繁误切，备节点刚接流量又被打回去，抖动比故障本身还伤。

我设计了三层探活：进程层的 /health、资源层的 GPU 指标、业务层的合成请求。三层都通过才算健康，任意一层连续失败达到阈值就触发摘除。

### 3.1 三层探活接口设计

进程层每 2 秒检查一次 /health，超时 800ms。资源层从 DCGM exporter 拉取显存使用率、GPU 利用率和 Xid 计数，要求显存低于 92%、Xid 增量等于 0。

业务层每 5 秒发一条 16 token 的合成请求，要求返回 200 且耗时低于 1.5 秒。合成请求走独立的低优先级通道，不会挤占真实用户的排队队列。

```yaml
heat_standby:
  node_id: llm-prod-01
  primary: 10.0.3.21
  standby: 10.0.3.22
  probe:
    process_url: http://127.0.0.1:8000/health
    interval_ms: 2000
    timeout_ms: 800
    fail_threshold: 3
    success_threshold: 2
  resource:
    max_gpu_mem_ratio: 0.92
    max_gpu_temp_c: 82
    xid_delta_limit: 0
  business:
    endpoint: /v1/completions
    prompt: "health ping"
    max_tokens: 4
    interval_ms: 5000
    timeout_ms: 1500
  lease:
    etcd_ttl_s: 15
    renew_interval_s: 5
```

### 3.2 抖动过滤与判定阈值

只看单次失败就切换肯定不行。我们实测一次性抽风导致的偶发超时占比约 0.7%，所以连续失败 3 次才摘除，按 2 秒间隔算最快 6 秒发现，误切率降到每月 0.1 次以下。

显存水位单独设了 92% 的预警和 95% 的强制切换线。95% 连续保持 30 秒就直接进入降级流程，主动把长上下文请求路由到备节点，不等真正 OOM。

```python
async def check_primary() -> str:
    r = await http_get(PROC_URL, timeout=0.8)
    gpu = dcgm.get(PRIMARY_NODE)
    if gpu.mem_ratio >= 0.95 and gpu.high_since > 30:
        return "degrade"
    if r.status != 200 or gpu.mem_ratio >= 0.92 or gpu.xid_delta > 0:
        return "fail"
    t = time.perf_counter()
    b = await synth_completion(timeout=1.5)
    if b.status != 200 or time.perf_counter() - t > 1.5:
        return "fail"
    return "ok"

async def watch():
    fails = 0
    while True:
        st = await check_primary()
        fails = fails + 1 if st == "fail" else 0
        if st == "degrade":
            await shunt_long_context()
        if fails >= 3:
            await trigger_failover("probe_failed")
            break
        await asyncio.sleep(2)
```

这段探活逻辑上线后，我特意用 chaos 工具注入过三次假超时，前两次都没有误切，第三次连续 7 秒超时才触发，行为符合预期。

## 四、模型权重预热与显存常驻

备节点接不住流量的常见原因不是没启动，而是启动了但没热。vLLM 启动后如果首次请求才做 CUDA Graph capture 和显存池分配，首请求耗时能到 8 秒。

我的要求是备节点必须完成完整预热，并且在状态机上显示为 warm 之后才允许承接流量。预热包括权重加载、KV 缓存池预分配、CUDA Graph 捕获和合成请求自测。

### 4.1 权重加载与预热步骤

我们把 AWQ 权重从 NFS 同步到了本机 NVMe，实测读盘速度从 1.3GB/s 提到 6.8GB/s，加载 40GB 权重从 28 秒降到 6 秒。备节点开机后先跑预热脚本，全程约 42 秒进入 warm。

```bash
# 备节点启动并完成权重预热，日志出现 Ready 才允许注册
nohup vllm serve /data/models/qwen2.5-72b-awq \
  --tensor-parallel-size 2 \
  --gpu-memory-utilization 0.90 \
  --max-model-len 32768 \
  --max-num-seqs 128 \
  --enable-prefix-caching \
  --disable-log-requests \
  --port 8000 > /var/log/vllm-standby.log 2>&1 &

for i in $(seq 1 60); do
  grep -q "Application startup complete" /var/log/vllm-standby.log && break
  sleep 2
done

curl -sf http://127.0.0.1:8000/v1/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"qwen2.5-72b-awq","prompt":"预热","max_tokens":8}' \
  && echo "WARM_OK"
```

这里有两个小细节：备节点把 gpu-memory-utilization 设成 0.90，比主节点低一点，为预热和突发流量留出余量；max-num-seqs 只有主节点的一半，等接管后再动态调大。

### 4.2 显存水位与并发配额

热备态下备节点虽然不接正式流量，但依然会把 KV 缓存池按 max-num-seqs 预分配，因此显存常驻在 46GB 左右。这个值必须和接管后的配置保持一致，否则切换瞬间显存不够就会二次 OOM。

接管时我们用 vLLM 的管理端口动态把 max-num-seqs 从 128 提到 224，整个过程 0.6 秒完成，不需要重启进程。实践下来，动态扩并发比直接让备节点按满配常驻能省下约 12GB 显存。

| 阶段 | 显存占用 | 并发上限 | 预估吞吐 | 说明 |
| --- | --- | --- | --- | --- |
| 冷备 | 0 GB | 0 | 0 tok/s | 仅进程占位 |
| 温备 | 12 GB | 4 | 约 180 tok/s | 权重在内存 |
| 热备待命 | 46 GB | 128 | 约 2,100 tok/s | 完整预热可接管 |
| 接管全速 | 72 GB | 224 | 约 3,400 tok/s | 动态扩并发 |

## 五、流量切换与连接排空策略

探测到故障只是开始，真正的接管发生在网关和连接层。这里最怕的是两个极端：切太慢用户继续打在坏节点上，切太快把主节点上还没返回的正常请求直接掐死。

我们的接入网关是 Envoy 加自研控制面，两个推理节点分别作为两个上游集群，权重由控制面动态下发，默认主 100 备 0。

### 5.1 摘流权重与租约协同

主节点健康时不断续约 etcd 租约，TTL 15 秒。控制面每 1 秒对比网关记录与 etcd 租约，发现租约过期或者探活失败达到阈值，立刻把主权重置 0、备权重置 100。

权重变更通过 xDS 推送，线上实测从控制面决策到网关生效平均 1.2 秒，P99 为 2.4 秒。为了避免脑裂，主权重归零会同时下发连接拒绝，备节点在租约确认后才开始放量。

### 5.2 长连接排空与超时控制

LLM 请求普遍在 1.5 到 6 秒之间，流式输出甚至能到 30 秒。直接断连接会让用户侧看到半截回答，因此我们先把新请求摘掉，再给旧连接 8 秒的排空时间。

网关的 upstream 配置里，每个请求允许重试 1 次，且只对尚未收到首个 token 的请求重试。对于已经吐出部分 token 的连接，宁可回一条错误提示也不重放，避免重复计费和内容错乱。

流式场景还有两个容易漏的配置：一是必须关闭网关缓冲，否则首 token 延迟会被 proxy_buffering 拖高；二是 keepalive 空闲连接要在摘流时主动通知关闭，不然客户端复用旧连接会持续打到已摘除的主节点。

我们在排空阶段会先向主节点发一次连接排空信号，让 keepalive 连接在两秒内自然结束，再等待 8 秒让在途的生成请求收尾。两次演练对比下来，这套顺序比直接硬断少了 37 次半截响应。

```nginx
upstream llm_primary {
    server 10.0.3.21:8000 max_fails=3 fail_timeout=6s;
    keepalive 128;
}
upstream llm_standby {
    server 10.0.3.22:8000 backup;
    keepalive 64;
}
map $http_x_route $llm_pool {
    default llm_primary;
    "standby" llm_standby;
}
server {
    listen 8080;
    location /v1/ {
        proxy_pass http://$llm_pool;
        proxy_read_timeout 60s;
        proxy_connect_timeout 2s;
        proxy_next_upstream error timeout http_502;
        proxy_next_upstream_tries 2;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
    }
}
```

这段 nginx 配置适合小规模过渡期，backup 只负责兜底。正式切换时我们靠控制面把主 upstream 整体摘掉，因为 backup 在 nginx 里有个坑：主节点只要还能连上端口，就永远不会走备。

## 六、自动接管脚本与状态机实现

最早我们的接管脚本是一堆 if-else，出过一次主备同时认为自己是主的脑裂，也出过一次备节点预热没完成就被切流。后来我把它重写成显式状态机。

状态机有五种状态：primary、degraded、handover、standby_active、manual_hold。每次状态迁移都必须写事件日志，带上触发原因、耗时和操作人。

### 6.1 集群状态迁移规则

正常时主节点处于 primary，备节点 standby；探活达到失败阈值后迁移到 handover，先摘主流量再等排空；备节点确认 warm 且承接成功率达到 99% 后迁移到 standby_active。

如果备节点没有 warm，状态机不会强行切换，而是停到 manual_hold 并立即高优告警。这条规则看起来保守，但避免了把流量切到一个还没准备好的节点上。

```python
class FailoverSM:
    def __init__(self, lease, gateway, standby):
        self.lease, self.gw, self.standby = lease, gateway, standby
        self.state = "primary"

    async def on_probe_failed(self, reason: str):
        if self.state != "primary":
            return
        self.state = "handover"
        await self.gw.set_weight(primary=0, standby=0)
        await self.gw.drain(primary, timeout_s=8)
        if not await self.standby.wait_warm(timeout_s=5):
            self.state = "manual_hold"
            await alert("standby_not_warm", reason)
            return
        await self.standby.scale_seqs(224)
        await self.gw.set_weight(standby=100)
        self.state = "standby_active"
        await audit("failover_done", reason=reason, cost=self.elapsed())
```

状态机每次迁移前都会检查幂等锁，确保并发告警不会触发两次切换。我还在 standby_active 状态下加了一个 60 秒稳定期，期内不允许自动切回原主，防止抖动。

### 6.2 接管事件落库与追溯

每次切换都写一条事件到 PostgreSQL，字段包括触发原因、探测耗时、排空耗时、预热耗时和最终切换总时长。每周我拉一次报表，看切换耗时的 P50 和 P95 有没有退化。

```sql
CREATE TABLE llm_failover_event (
  id           BIGSERIAL PRIMARY KEY,
  cluster      TEXT NOT NULL,
  old_primary  TEXT NOT NULL,
  new_primary  TEXT NOT NULL,
  trigger      TEXT NOT NULL,
  detect_ms    INT NOT NULL,
  drain_ms     INT NOT NULL,
  ready_ms     INT NOT NULL,
  total_ms     INT NOT NULL,
  created_at   TIMESTAMPTZ DEFAULT now()
);

SELECT date_trunc('week', created_at) AS wk,
       count(*) AS cut_cnt,
       percentile_cont(0.95) WITHIN GROUP (ORDER BY total_ms) AS p95_ms
FROM llm_failover_event
GROUP BY 1 ORDER BY 1 DESC;
```

## 七、演练数据与切换参数调优

热备方案最怕纸面好看、实战拉胯。上线前我们做了三次演练，分别模拟进程崩溃、GPU 假活和网络分区，每次都在生产同配置的预发环境里跑真实压测流量。

压测流量是晚高峰回放的 60 QPS，持续 10 分钟，故障注入选在第 3 分钟。第一轮总切换耗时 41 秒，第二轮 24 秒，第三轮压到 17 秒。

### 7.1 三次演练的实测数据

第一轮慢在排空等待设了 20 秒，而实际在途请求最慢 6 秒就结束了；第二轮发现预热完成判定写错，多等了一轮自测；第三轮把探测阈值、排空和并发调整串好，才拿到 17 秒。

| 演练轮次 | 故障类型 | 发现耗时 | 排空耗时 | 总切换耗时 | 失败请求数 |
| --- | --- | --- | --- | --- | --- |
| 第一轮 | 进程 kill -9 | 8 秒 | 20 秒 | 41 秒 | 38 |
| 第二轮 | GPU 假活 | 7 秒 | 20 秒 | 24 秒 | 9 |
| 第三轮 | 网络分区 | 6 秒 | 6 秒 | 17 秒 | 0 |
| 优化后复测 | GPU 假活 | 6 秒 | 5 秒 | 16 秒 | 0 |

### 7.2 切换时长与请求体验取舍

我们最后定的目标是 20 秒内完成接管，用户侧通过网关重试和排队最多感知到 1 次 2 秒左右的尾延迟，而不是直接报错。这个目标低于大模型加载的物理下限，所以必须靠热备预热来达成。

重试窗口也要克制。如果无脑放宽重试，备节点会在切换后瞬间被打满，排队时间反而拉长。我们把网关重试上限设为 2 次、总预算 12 秒，并在备节点加了一层 1.2 倍限流保护。

### 7.3 降级与回切策略

接管完成后不能马上放松。我们让备节点全量运行，同时在后台拉起原主节点并重新预热，等原主连续 5 分钟探活通过后，才在低峰窗口人工确认回切。

回切采用灰度和权重递进，先 10% 观察 5 分钟，再 50% 观察 10 分钟，最后 100%。回切过程中任一项指标异常立即回到 standby_active，不反复折腾。

每次演练结束，我都会核对一遍业务侧的真实成功率，而不是只看网关层的 200 数量。出现过一次网关返回 200 但响应体是空串的情况，原因是备节点在并发扩到 224 后排队超时，前端把空流当成了成功。

所以回切后还要补一条端到端校验：连续发 50 条真实长度请求，确认首 token 延迟、总耗时和输出长度分布都在基线范围内，再摘掉演练标记。

```text
故障接管 Runbook（值班版）
1. 收到 FailoverTriggered 告警，先看网关面板 standby 权重是否已到 100
2. 若 60 秒仍未完成，执行 scripts/force_failover.sh --cluster llm-prod-01
3. 核对 llm_failover_event 最新记录，确认 total_ms 与失败请求数
4. 备节点接管后检查显存水位 < 85%、P99 < 2.5s，否则限流到 0.8
5. 原主节点恢复后只做预热，禁止自动回切；回切需在 02:00 后人工审批
6. 事后 24 小时内补齐事件复盘，重点看 detect_ms 与 drain_ms
```

## 八、六个高频坑与上线检查清单

热备不是配个 backup 就完事，节点、网关、租约和连接四层任何一层考虑不周，都会让切换变慢甚至切换失败。下面六个坑是我自己踩过或踩在别人坑里的真实教训。

### 8.1 六个高频坑复盘

第一个坑是把进程存活当健康，vLLM 卡死在 CUDA 上时端口照样通。第二个坑是备节点没预热就切流，结果首请求直接超时。

第三个坑是 nginx backup 只有在连接失败时才生效，端口能连就永远不切。第四个坑是网关探活和 etcd 租约双重判定没有合并，导致脑裂。第五个坑是流式请求排空时直接断开，用户看到半截内容。第六个坑是切完不回切，备节点长期满负载最后也挂了。

| 高频坑 | 典型成因 | 实际后果 | 防护手段 |
| --- | --- | --- | --- |
| 假活节点不摘除 | 只探 TCP 或进程健康 | 请求无限挂起 | 业务合成探活加显存阈值 |
| 备节点未预热 | 冷备直接接流 | 首请求 8 秒超时 | warm 状态门禁 |
| backup 不生效 | 主节点端口仍可连 | 永远不切备节点 | 控制面主动摘流 |
| 主备脑裂 | 探活与租约各自为政 | 双写与数据错乱 | 单一租约加幂等锁 |
| 流式连接被硬断 | 切换时未做排空 | 用户收到半截回答 | 只重试未首 token 请求 |
| 回切策略缺失 | 一次切换后不回收 | 备节点过载再故障 | 后台预热加灰度回切 |

### 8.2 上线前检查清单

正式上线前，我要求每个检查项都有可复现的验证步骤，而不是配置了就算完。下面这张清单已经救过我们两次，其中一次就是发现备节点自测实际上走了缓存直出、根本到不了 GPU。

| 检查项 | 通过标准 | 验证方法 | 备注 |
| --- | --- | --- | --- |
| 全链路探活 | 三类探活全部接入 | 注入假死验证摘流 | 假活必测 |
| 备节点预热 | 显示 warm 且自测通过 | 重启后计时等待 | 目标 45 秒内 |
| 租约一致性 | 主备只有一个有效租约 | 断网分区演练 | 防脑裂 |
| 网关权重切换 | 控制面生效 3 秒内 | 查看 xDS 推送日志 | 定期巡检 |
| 连接排空 | 在途请求不中断 | 60 QPS 压测下切流 | 重试预算 12 秒 |
| 显存水位保护 | 95% 连续 30 秒降级 | 构造长上下文压测 | 不等 OOM |
| 回切流程 | 灰度 10/50/100 通过 | 演练一次回切 | 人工审批 |
| 告警与看板 | 切换 10 秒内出告警 | 模拟完整故障 | 含事件落库 |

整套方案跑了半年，线上又发生过一次 GPU 异常和一次显存打满，两次都在 18 秒内自动切到备节点，用户侧只看到极少量尾延迟，没有出现报错潮。

复盘下来，LLM 热备的本质其实和传统服务高可用一样：把故障检测做扎实、把备用容量保持热态、把切换动作交给状态机。只要这三件事都做到位，主节点挂了也能平稳把业务接过去。
