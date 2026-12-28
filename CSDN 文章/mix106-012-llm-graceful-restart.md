# LLM 推理服务优雅重启实战：排水与零丢请求

> 上个月我们连续两次在业务低峰更新推理镜像，每次滚动重启都会让网关冒出一小段 502 和大量被截断的流式回答。
> 用户看到的是文字生成到一半戛然而止，而 GPU 监控在进程被杀前一刻仍然平稳，很容易误判成模型算力不足。
> 本文复盘我如何把 LLM 推理实例的重启改造成真正零丢请求的排水流程，并给出超时预算、客户端约定与验收清单。

## 一、推理服务重启丢请求复盘

我们的推理集群由 8 台 A10 节点组成，每台部署一个 vLLM 实例，对外提供兼容 OpenAI 协议的流式接口，模型是量化后的 32B 模型。请求经 FastAPI 网关按最少连接分发，晚高峰每秒处理约 260 个并发流，平均输出长度 480 token。

和普通短请求接口不同，一条 LLM 请求在服务端是有状态的：Prompt 经过 Prefill 写入 KV Cache，再逐 token 解码，期间客户端一直占着长连接。整个计算过程在 GPU 上不可暂停，所以关闭时必须等它自然结束。

重启前单实例的 P99 首字延迟是 1.6 秒，生成速度约 38 token 每秒，一条典型请求会持续 8 到 15 秒。正因为单条请求很长，我们沿用普通 Web 服务的 30 秒终止宽限期，第一次发版就撞上了麻烦。

### 1.1 模型更新引发的雪崩

第一次事故发生在周四上午十点，我们用 `kubectl rollout restart` 逐个替换实例。旧实例收到 SIGTERM 后，vLLM 进程在 1.4 秒内就释放了引擎并退出，此时它上面还挂着 23 条正在解码的流式请求。

网关只能把连接重置回传给客户端，其中 17 个客户端默认开启自动重试，瞬间把流量压向了剩下的 7 台实例。新实例还在加载权重，旧请求排队时间从 0.2 秒飙到 11.4 秒，最终触发了更多超时重试，形成了一次典型的雪崩。

### 1.2 排空失败的三类开销

复盘时我把损失拆成三类：第一类是已经完成 Prefill、正在逐 token Decode 的活跃批次，强行退出意味着几十秒的 GPU 计算全部作废；第二类是排队等待调度的请求，被直接丢弃且没有明确错误码；第三类是客户端部分输出被截断后触发的重复生成。

这三类损失叠加起来，3 分钟的发布窗口内出现了 74 个 502、210 条截断流，整体错误率升到 1.8%。更隐蔽的是 GPU 利用率反而掉了 12 个百分点，因为大量算力浪费在重复计算同一批提示词的 KV Cache 上。

我按平均每条截断流已解码 6 秒估算，单次发布白白蒸发了 1,260 GPU 秒的算力，相当于一整张 A10 空转 21 分钟。这也让我意识到，优雅重启不是体验优化，而是直接的算力成本问题。

## 二、推理实例生命周期与排水

要解决重启丢请求，先要把推理实例的生死分成几个明确阶段。我的划分是 `STARTING`、`WARMING`、`READY`、`DRAINING` 和 `UNLOADING`，只有 `READY` 阶段允许接收新请求，进入 `DRAINING` 后只服务旧请求，绝不再放新流量进来。

普通 Web 服务可以随时退出，但 LLM 推理进程背后还挂着调度器、KV Cache 块管理器和多个 GPU 工作进程。退出顺序一旦颠倒，轻则请求中断，重则共享内存残留导致新实例初始化失败。

另外，加载权重需要 60 到 90 秒，这段时间服务根本不能接流量。若把就绪探针绑在进程存活上，编排器会不断重启正在初始化模型的新实例，因此启动检查、就绪检查和排水标记必须拆成三套独立逻辑。

### 2.1 三阶段排水状态图

下面是我最终落地的排水时序。网关先收到实例的排水状态并摘除路由，随后实例等待在途请求自然完成，最后才通知引擎卸载模型并释放显存。

```mermaid
sequenceDiagram
    participant LB as 推理网关
    participant P as 推理实例
    participant Q as 请求队列
    participant G as GPU 工作进程
    LB->>P: /ready 置为 503 开始排水
    LB-->>Q: 停止路由新请求
    P->>Q: 等待已分配 token 预算请求完成
    Q-->>P: 在途请求逐步归零(预算 60s)
    P->>G: 停止接收新 batch 并卸载模型
    G-->>P: 释放 KV Cache 与显存
    P->>LB: 进程优雅退出 返回码 0
    LB->>P: 下一实例完成预热后重新加入
```

### 2.2 模型卸载前的等待点

等待点一共有三个，缺一不可：先停止 HTTP 入口接收新请求并把 `/ready` 置为 503；再等待排队队列清空与正在生成的请求写完最后一个 token；最后才调用引擎的关闭接口释放显存并回收工作进程。

我专门验证过一件事：不同推理框架的信号默认行为差异很大，有的把 SIGTERM 直接映射为立即中断，有的会等当前 batch 跑完但不管排队请求。因此我没有依赖默认行为，而是在应用层显式接管信号并执行统一关闭流程。

预发验证时，我单独观察了引擎 `shutdown` 调用的耗时：32B 模型在满负载下要 6 到 12 秒，主要是等待最后一次 CUDA 同步和释放显存块。于是我把这段耗时计入关闭预算，避免把排水和卸载混在一起估算。

```python
# engine_lifecycle.py
import asyncio, signal

class InferenceNode:
    def __init__(self, app, engine, drain_sec=90):
        self.app, self.engine = app, engine
        self.drain_sec = drain_sec

    async def shutdown(self):
        self.app.state.ready = False  # /ready 立即 503
        left = self.drain_sec
        while self.engine.has_unfinished() and left > 0:
            await asyncio.sleep(0.5)
            left -= 0.5
        await self.engine.shutdown()  # 停调度并释放 KV Cache
        await self.app.shutdown()

def install_handlers(node):
    loop = asyncio.get_running_loop()
    for s in (signal.SIGTERM, signal.SIGINT):
        loop.add_signal_handler(s, lambda: asyncio.create_task(node.shutdown()))
```

## 三、负载均衡摘流与长流保护

LLM 服务的摘流不能只看连接数，因为一条流式响应可能持续几十秒，而且后端请求队列里往往还压着尚未开始计算的请求。我最初只摘掉了新 HTTP 连接，结果旧实例队列里还睡着 14 条请求，等到引擎关闭时全部断掉。

所以网关在执行排水前，必须先切走新流量，再确认「运行中请求数 + 排队数 + 活跃流数」三项同时归零，才允许实例卸载引擎。这 14 条请求的教训，直接催生了我写的那套轮询等待脚本。

所以在编排流程里，我先通过管理接口把实例标记为排水，再等网关把新流量切走，最后才让 K8s 删除 Pod。这个顺序把排水控制权放在网关侧，同时避免传播延迟期间新请求刚进实例就撞上退出流程。

### 3.1 连续失败摘除阈值

网关对实例做主动健康检查时，我设置了连续 3 次 5xx 标记摘除、冷却 30 秒；但排水期间返回的 503 是计划内信号，必须单独识别，不能计入异常失败次数，否则健康检查会把排水误判成节点故障并延迟重新加入。

另外，我用 `least_conn` 配合 3 次上限与 15 秒失败窗口，避免单台慢实例把新请求吸进去。每次发布前脚本会主动调用网关注入排水标记，再轮询实例状态直至三项计数全部清零。

网关日志也要区分计划内 503 与真实故障。前者响应头带 `X-Drain: 1`，不计入熔断统计；后者没有该标记，连续三次就触发摘除。否则一次正常发版可能让网关误以为整组节点都在抖动，反过来把健康实例也摘掉。

```bash
#!/usr/bin/env bash
set -euo pipefail
GW="http://llm-gateway:8080"
POD="$1"
curl -sf -X POST "$GW/admin/drain/$POD" >/dev/null
for i in $(seq 1 90); do
  body=$(curl -sf "$GW/instances/$POD/status")
  queued=$(echo "$body" | jq -r '.queued_requests')
  running=$(echo "$body" | jq -r '.running_requests')
  streams=$(echo "$body" | jq -r '.active_streams')
  echo "t=${i}s running=${running} queued=${queued} streams=${streams}"
  if [[ "$running" == "0" && "$queued" == "0" && "$streams" == "0" ]]; then
    exit 0
  fi
  sleep 1
done
echo "drain timeout after 90s" >&2
exit 2
```

### 3.2 长流式响应不断链

Nginx 层的默认配置对 SSE 很不友好。我们之前没有关闭代理缓冲，导致逐 token 的增量事件被攒在缓冲区里，不仅增大首字延迟，也容易在实例切换时造成假超时；同时默认 60 秒的读超时会把长回答直接掐断。

调整之后我关闭了 `proxy_buffering` 与 `proxy_cache`，启用 HTTP 1.1 长连接，并把读写超时统一抬到 600 秒。这样只要流已经开始返回，代理就不会在解码途中擅自断开，配合实例侧排水窗口，长回答可以完整走完。

云上负载均衡器还有另一层空闲超时，比如部分 ALB 默认 60 秒无数据就断开。我们的解码流每 500 毫秒到 2 秒就有增量 token，一般不会触发，但极长思考延迟的模型必须靠心跳事件保活，不能只依赖生成间隔。

```nginx
upstream llm_backend {
    least_conn;
    server 10.20.3.11:8000 max_fails=3 fail_timeout=15s;
    server 10.20.3.12:8000 max_fails=3 fail_timeout=15s;
    keepalive 64;
    keepalive_timeout 65s;
}

server {
    listen 8080;
    location /v1/chat/completions {
        proxy_pass http://llm_backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_buffering off;
        proxy_cache off;
        chunked_transfer_encoding on;
        proxy_connect_timeout 5s;
        proxy_read_timeout 600s;
        proxy_send_timeout 600s;
    }
}
```

## 四、流式请求与客户端重试约定

服务端做得再稳，如果客户端盲目重试，依然会造成重复计算和雪崩。我和客户端团队约定了一条硬规则：只有还没收到首 token 之前，才允许透明重试；一旦首个增量事件已经下发，断流必须显式报错，绝不静默重放。

这条规则之所以重要，是因为 LLM 生成带有明显的状态性。对于展示型对话，中间截断后悄悄从头重跑会让用户看到内容跳变；对于触发工具调用的流程，重跑甚至会产生重复副作用。

服务端同时要遵守事件帧约定：所有流都以 `data: [DONE]` 作为正常结束标记。实例排水时，已经在生成的流必须把剩余 token 推完并补上结束标记，绝不能在自定义事件后直接断开，客户端只需判断是否收到收尾帧。

### 4.1 首包前重试才安全

我在客户端 SDK 里把流式请求分成两个阶段：收到首条有效数据前，遇到连接重置、502 或 503 可以在最多 2 次内退避重试；收到首条数据后，任何读取异常都直接抛给上层，由业务决定是否提示用户重新生成。

退避时间设为 250 毫秒起步、指数增长并加随机抖动，避免多个客户端在同一时刻集体重连。实测这套策略把发布期间的无效重试降低了 94%，网关峰值连接数也回到了正常波动区间。

```python
# stream_client.py
import asyncio, httpx

async def stream_with_retry(url, payload, idem_key):
    for attempt in range(3):
        seen = False
        try:
            async with httpx.AsyncClient(timeout=120.0) as c:
                async with c.stream("POST", url, json=payload,
                                    headers={"Idempotency-Key": idem_key}) as r:
                    r.raise_for_status()
                    async for line in r.aiter_lines():
                        seen = True
                        yield line
            return
        except (httpx.ReadError, httpx.RemoteProtocolError):
            if seen:
                raise RuntimeError("interrupted after first token")
            await asyncio.sleep(0.25 * (2 ** attempt))
```

### 4.2 请求幂等与去重键

客户端每个请求都会带一个 `Idempotency-Key`，网关将其与用户会话哈希后写入 Redis，有效期 10 分钟。如果同一个键在首 token 前重试到另一台实例，网关直接复用已经生成的初始响应，不再重复排队计算。

对于确实需要重试的写工具场景，我们要求任务号在进入模型前就生成并落库，即使流中断，重新生成也能查到已完成的外部调用结果。这份幂等表在两个月内拦下了 38 次潜在重复扣费和重复建单。

Redis 的去重键保留 10 分钟是有意取舍的。TTL 太长会占用内存，还会把用户主动修改参数后的重新生成误判成重试；我们只对相同会话、相同请求体和相同参数做去重，并用哈希前缀区分环境，避免预发和线上串键。

## 五、显存释放与进程退出顺序

很多同学以为容器退出后显存自然会被驱动回收，这话只对了一半。如果容器里只有一个主进程直接退出，GPU 上下文确实会释放；但在推理部署里，常见的是 API 进程、引擎主进程和多个 worker 并存，主进程先死而 worker 滞留，就会让显存迟迟不归还。

另一个现实约束是节点容量。GPU 节点不像 CPU 那样可以随便超卖，一台 A10 节点上动态批处理已经把显存吃到 55GB 以上，滚动更新期间新旧实例必须错开，否则新 Pod 会卡在调度阶段。

我在压测环境里复现过一次：重启后新实例启动时报 `CUDA out of memory`，检查发现旧实例的一个 Ray worker 还活着，占着 18GB 显存和一组共享内存段。从那以后，关闭步骤里加了严格的子进程组回收。

### 5.1 工作进程逐出与回收

正确的退出顺序是：先停调度新请求，再等待引擎内 batch 完成，接着销毁分布式通信组并关闭引擎，然后向整个进程组发送 SIGTERM，3 秒后仍有残留就发 SIGKILL，最后才刷新日志并退出主进程。

子进程还要在启动时设置 `prctl(PR_SET_PDEATHSIG, SIGTERM)`，让内核在父进程意外消亡时自动补发终止信号。双保险之下，即使主进程因为段错误崩溃，GPU worker 也不会长期滞留，避免整张卡被一个看不见的进程占死。

我对比过几种常见推理框架的退出行为，发现没有任何一个能自动覆盖「网关排水加队列清空」这一层。它们能保证的是引擎级收尾，而 HTTP 层队列、SSE 流保活和编排探针联动，必须由业务封装补上。

| 推理框架 | 默认信号响应 | 是否等待队列清空 | 显存释放风险 | 我的改造要点 |
|---|---|---|---|---|
| vLLM 异步引擎 | 退出并关闭引擎 | 否，需业务层排水 | 多 worker 残留 | 接管信号并循环检查在途数 |
| Triton 推理服务 | 进入优雅关闭窗口 | 仅等待已执行请求 | 模型卸载较慢 | 显式配置退出超时与探针 |
| Text Generation Inference | 停止服务进程 | 否，流可能截断 | 引擎进程被强杀 | 外层增加排水与长流等待 |
| SGLang 运行时 | 退出调度器与工作进程 | 部分版本有限支持 | 分布式组超时 | 补进程组回收与日志落盘 |
| 自研封装服务 | 取决于实现 | 无 | 容易产生僵尸进程 | 统一生命周期与审计日志 |

### 5.2 僵尸显存排查手法

排查残留显存时，我通常先执行 `nvidia-smi` 查到占用 PID，再核对它是否属于已退出的进程组。

如果容器已经销毁但显存未归零，重点排查挂载的 `/dev/shm` 和外部 sidecar。我们后来在容器入口脚本里加入退出钩子，清理临时共享内存段，并在节点级设置告警，发现游离进程超过 30 秒立即人工介入。

每次排水结束，我都会输出一条结构化日志，把请求完成数、中止数、截断流数和释放前后的显存写清楚。这样出现异常时，不用去翻几十万行运行日志，直接查这一条就能定位到底是哪一个阶段漏了。

```json
{
  "event": "inference_drain_complete",
  "pod": "llm-qwen32b-5f8d7c",
  "model": "qwen2.5-32b-instruct-awq",
  "engine": "vllm-0.6.4",
  "drain_seconds": 18.42,
  "completed_requests": 147,
  "aborted_requests": 0,
  "truncated_streams": 0,
  "queued_at_drain": 6,
  "kv_cache_blocks_freed": 3891,
  "gpu_mem_before_mb": 61240,
  "gpu_mem_after_mb": 0,
  "exit_code": 0
}
```

## 六、零丢请求的发布编排策略

编排参数是整个过程的地基。我们模型加载加预热大约需要 95 秒，最大在途请求的 P99 约 42 秒，最坏情况下还有 6 个排队请求。把这些数字摊开后，宽限期和探针参数就不再是拍脑袋的常数。

我最终采用 `maxSurge: 1`、`maxUnavailable: 0` 的滚动策略，先拉起一台新实例，等预热和探针都通过后再摘除一台旧实例。这要求 GPU 节点池预留至少一卡的冗余容量，如果没有冗余，就必须接受短暂的并发能力下降。

按 6 台常驻实例计算，同时多拉 1 台相当于临时增加 16.7% 推理容量，发版期间整体吞吐反而略有提升。真正的瓶颈是显卡库存，因此我们给节点池额外挂了一台按量计费节点，发版结束自动归还，成本比业务受损低得多。

### 6.1 滚动更新的并发控制

我把 `terminationGracePeriodSeconds` 设为 180 秒，其中 10 秒 preStop 摘流、90 秒排水上限、30 秒引擎清理与子进程回收，剩余 50 秒是安全垫。`startupProbe` 给到 200 秒，只用于覆盖模型加载与预热，绝不会干扰就绪判断。

需要特别说明的是，宽限期从 Pod 删除时间开始倒计时，preStop 的 10 秒包含在内。如果沿用早期 60 秒宽限期，一旦遇到长回答，系统会在第 60 秒直接发 SIGKILL，前面所有排水努力都会前功尽弃。

preStop 的 10 秒也不是随便拍的。它正好覆盖网关刷新上游列表的 2 到 3 秒延迟，以及少量已建立但尚未发送请求体的连接；等 SIGTERM 真正送达容器时，新流量基本已经停干净，后续 170 秒全部留给排水与引擎卸载。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: llm-qwen32b
spec:
  replicas: 6
  strategy:
    rollingUpdate: { maxSurge: 1, maxUnavailable: 0 }
  template:
    spec:
      terminationGracePeriodSeconds: 180
      containers:
        - name: vllm
          image: registry.local/llm/qwen32b:v1.12.0
          ports: [{ containerPort: 8000 }]
          startupProbe:
            httpGet: { path: /health, port: 8000 }
            periodSeconds: 5
            failureThreshold: 40
          readinessProbe:
            httpGet: { path: /ready, port: 8000 }
            periodSeconds: 3
            failureThreshold: 2
          lifecycle:
            preStop:
              exec: { command: ["sh", "-c", "sleep 10"] }
```

### 6.2 预热与灰度验证阶段

新实例通过权重加载并不等于可以接流量。我们会在启动阶段先用 8 条长短不一的合成提示词跑一遍，触发 CUDA Graph 捕获和算子编译，避免首个真实用户吃到 7 到 8 秒的首字延迟。

预热完成后，实例先进入金丝雀分组接收 5% 流量，持续 5 分钟。期间我用审计表核对每个实例的退出码、截断流数和排空耗时，只要有一条记录不干净，发布脚本就暂停后续替换并告警。

合成提示词覆盖短问答、长文续写、结构化输出和工具调用四类，每一类跑两条，确保不同解码路径的算子都被触发。灰度阶段还会对比新旧版本的生成速度，低于基线 5% 就自动回滚，避免把量化精度下降或内核兼容问题带到全量。

```sql
-- 每次滚动重启后的零丢请求核对
SELECT
  rollout_id,
  model_version,
  count(*) AS pods,
  sum(completed_requests) AS ok_req,
  sum(aborted_requests) AS aborted_req,
  sum(truncated_streams) AS cut_streams,
  round(avg(drain_seconds)::numeric, 2) AS avg_drain_s,
  max(drain_seconds) AS max_drain_s,
  bool_and(exit_code = 0) AS clean_exit
FROM llm_restart_audit
WHERE created_at >= now() - interval '30 days'
GROUP BY 1, 2
HAVING sum(aborted_requests) > 0 OR sum(truncated_streams) > 0
ORDER BY max_drain_s DESC
LIMIT 20;
```

## 七、六个高频坑与踩坑复盘要点

从第一次事故到稳定零丢请求，中间走了将近三周。我复盘出六个最容易反复踩中的坑，它们分布在探针、网关、框架和客户端四层，单独修某一层都无法彻底止血。

这些坑有一个共同点：都不会在空载演练中暴露，只在真实并发与长输出叠加时触发。因此每次修改关闭逻辑，我们都用混合了短请求、长流和排队请求的压测脚本跑满 10 分钟，而不是简单发个健康检查就收工。

### 7.1 六个高频坑对照表

| 高频坑 | 典型现象 | 根因定位 | 修复动作 | 验证方式 |
|---|---|---|---|---|
| 宽限期沿用普通服务值 | 长回答被 SIGKILL 截断 | 未计入加载与排空总时长 | 按模型规格重算 TGPS | 看退出码与强杀计数 |
| 预热未完成就放流量 | 首批请求首字延迟飙升 | 权重加载后未触发编译 | 启动探针加合成提示词预热 | 观测 TTFT 分位数 |
| 网关未关闭代理缓冲 | 逐字输出攒包后断流 | Nginx 默认缓冲 SSE | 关闭 buffering 并调长超时 | 抓包看事件间隔 |
| 只查运行中不查排队数 | 关停瞬间丢排队请求 | 摘流只看活跃连接 | 运行中、排队、流三项归零 | 排水脚本日志核对 |
| 流开始后自动重试 | 重复计费或内容重复 | 未区分首 token 前后 | 仅在首 token 前重试 | 注入断连查重复率 |
| Worker 未随主进程退出 | 新实例报显存不足 | 孤儿进程占住 GPU 上下文 | 进程组两级回收 | 重启后查 nvidia-smi |

还有一类隐蔽问题值得补充：动态批处理参数在排空期间会改变请求完成速度。如果网关只给固定 20 秒等待，高峰期容易误杀正在收尾的批次；我们的做法是根据当前运行批次估算剩余耗时，并在排空期间停止新 batch 形成，让旧请求加速收口。

## 八、上线前检查清单与观测指标

经过多次演练，我把上线前的核验动作固化成清单，并把关键验收指标接入实时看板。这样每次模型换版本或升级推理引擎，发布负责人对照跑一遍，就能判断是否具备全量条件。

清单最好落进持续集成流水线，而不是只写在文档里。发布脚本会在创建新版本前先做静态检查，确认探针路径、宽限值和排水开关都存在，缺少任何一项就直接拒绝部署，减少人为漏配的概率。

### 8.1 上线前核验项目清单

| 检查项 | 合格标准 | 验证方法 |
|---|---|---|
| 信号接管 | 收到 TERM 后先排水再卸载 | 手动发信号看状态日志 |
| 排水三计数 | 运行中、排队、活跃流均归零 | 回放 40 秒长输出请求 |
| 宽限期预算 | 覆盖预热、排水与回收 | 逐项累加并留 30% 余量 |
| 代理长流配置 | 600 秒不断开且无缓冲延迟 | 实测 2000 token 输出 |
| 客户端重试规则 | 首 token 后不静默重放 | 中途断连注入测试 |
| 显存回收 | 退出后显存与共享内存归零 | 对比排水前后 GPU 指标 |
| 租户配额保护 | 重试不触发并发雪崩 | 灰度压测观察排队长度 |

### 8.2 发布后核心监控指标

发布期间我会盯紧四组指标：5xx 增量、流式截断率、排水耗时以及强制终止次数。其中截断率我设为千分之一红线，只要滚动重启期间超过 0.1%，发布脚本就自动暂停并通知值班同学。

除了应用侧指标，节点侧还会关注显存释放延迟和 GPU 利用率骤降。最终验收结果是：6 台实例滚动替换耗时 9 分 40 秒，发布窗口内 502 为 0，截断流为 0，客户侧重试率维持在 0.02% 以下，真正实现了用户无感的零丢请求更新。

告警阈值也留出了合理噪音空间：生产流量每分钟两万余次请求，短时间允许极少量偶发错误，但一旦 5 分钟内截断率超过千分之一就立即中断发布。相比追求绝对零误差的噪声告警，这套阈值能让我们在真正异常出现的第一分钟就踩下刹车。

```promql
# 1. 排水期间不应出现新增 5xx
sum(rate(http_requests_total{job="llm-serving",status=~"5.."}[1m])) > 0

# 2. 流式响应截断率突增告警
sum(rate(llm_stream_truncated_total[5m]))
  /
sum(rate(llm_stream_started_total[5m])) > 0.001

# 3. 实例排空耗时接近预算上限
max(llm_drain_duration_seconds) > 120

# 4. 实例异常命中强杀
increase(pod_forced_kill_total[10m]) > 0
```

这套方案落地后，我们又顺带把实例巡检和每日低峰换镜像统一走同一套排水接口。以前每次发版需要人工盯十几分钟看板，现在只要发布脚本顺利通过三项计数清零校验，线上几乎不会再出现与重启相关的告警，团队也终于敢在白天进行模型热更新了。
