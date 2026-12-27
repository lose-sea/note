# 推理服务流式断连与取消实战：Abort 信号释放 GPU 槽位

> 某天晚高峰，我们的对话助手 P99 首字延迟（TTFT）突然从 480 毫秒飙升到 6.2 秒，但监控面板上的前端 QPS 并没有上涨。登上 GPU 节点一看，8 张 A100 显存占用全部顶到 96%，KV Cache 槽位打满，而实际还在前台等待响应的活跃用户还不到并发上限的一半。
> 顺着日志一路追下去，真相让人哭笑不得：大量用户在输出到一半时关掉页面或点下「停止生成」，前端请求明明断了，后端和推理引擎却还在傻傻把剩下的 1,200 个 Token 全部算完。本文复盘我们打通「前端—网关—API—引擎—槽位」五层 Abort 取消链路的实战过程，附完整可落地的代码与压测数据。

## 一、幽灵推理请求如何拖垮整个集群

流式大模型服务和传统短连接接口最大的区别在于：单次请求的资源占用时间长达数秒甚至数十秒，且用户随时可能中途改主意。只要链路里有一层吞掉了断连信号，算力就会被大量无人观看的「幽灵生成」白白烧掉。

我们拉取了事故前 24 小时的网关日志与引擎计数做对账，发现有接近 **29% 的生成 Token 最终没有被任何客户端收到**。这意味着将近三分之一的 GPU 租金，都在给已经关闭的浏览器标签页打工。

### 1.1 客户端断连后的计算黑洞现场

很多人以为只要浏览器调用了 `abort()` 或者用户直接关闭网页，服务端就能自动停下来。其实从浏览器发出的 TCP FIN 包，到推理引擎把某条序列从 Continuous Batching 队列里踢出去，中间至少隔着四五道缓冲层。

在我们的原始架构里，用户点击「停止生成」后发生了三件事：前端立刻收起了光标并允许输入下一句，Nginx 默默保留了与后端的代理连接，FastAPI 的流式生成器则继续把引擎吐出的 Token 往已关闭的缓冲区里丢，直到达到 `max_tokens=2048` 才善罢甘休。

最讽刺的是，很多用户觉得回答慢，会连续点击两次「重试」。老请求没停，新请求又占了一个槽位，单用户瞬间就能锁死 3 个高优并发位。

### 1.2 槽位泄漏引发的级联超时雪崩

幽灵请求一旦积压，破坏力是几何级放大的。随着 KV Cache 被无效序列占满，推理引擎被迫触发抢占式换出（Preemption）或排队等待，正常用户的 TTFT 随之拉长。

TTFT 越慢，用户失去耐心点击关闭或刷新的比例就越高；断连越多，幽灵请求就越多——这就是典型的正反馈雪崩闭环。我们把当时监控里捕获到的几类高频断连场景整理成下表：

| 断连触发场景 | 占比 | 平均中断位置 | 无取消时浪费 Token | 典型引发的次生故障 |
| :--- | :--- | :--- | :--- | :--- |
| 用户点击「停止生成」 | 38% | 第 140 Token | ~980 Token | 立刻重发导致并发倍增 |
| 切换页面/关闭标签页 | 27% | 第 65 Token | ~1,050 Token | 晚高峰隐性显存吃紧 |
| 移动端锁屏/弱网切基站 | 19% | 第 210 Token | ~820 Token | TCP 半开连接滞留超 60s |
| Agent 侧上游超时放弃 | 11% | 第 310 Token | ~790 Token | 自动重试放大 2～3 倍流量 |
| 网关 504 提前返回错误 | 5% | 第 0～40 Token | ~1,120 Token | 慢请求堆满队列拖垮整卡 |

只要能把这五类场景下的中止延迟压缩到 1 秒以内，在不增加一张 GPU 卡的前提下，晚高峰有效吞吐就能直接跃升一个量级。

## 二、端到端取消信号传播链路设计

想要彻底消灭幽灵请求，不能只在某一个框架里加一行 `try...except`，而必须把「取消」当成一等公民，贯穿整个调用链路来设计。

我们定的核心工程目标是：**从客户端断连或点击停止开始，300 毫秒内到达业务服务层，800 毫秒内触发推理引擎 `abort`，1.5 秒内确认并发槽位与 KV Cache 全部归还**。

### 2.1 五层链路上的信号衰减真相

在排查原系统时，我们逐层抓包验证了断连信号的衰减情况，发现最容易被遗漏的其实不是推理引擎，而是中间看起来最无害的代理层与异步包装层：

```mermaid
sequenceDiagram
    participant C as 前端 / SDK
    participant G as Nginx / 网关
    participant A as FastAPI 流式层
    participant R as Redis 槽位租约
    participant E as 推理引擎 (vLLM)
    C->>G: POST /v1/chat/completions (X-Request-Id)
    G->>A: 透传长连 (buffering off)
    A->>R: 申请槽位租约 (TTL=15s)
    A->>E: 启动流式生成 (req_id)
    C--xG: 用户点停止 (Abort / FIN)
    C->>G: POST /v1/cancel (兜底显式取消)
    G-->>A: 关闭上游连接 (ignore_abort off)
    A->>E: 调用 engine.abort(req_id)
    E-->>A: 释放 KV Cache 块
    A->>R: Lua 原子归还槽位
```

这张时序图里藏着一个关键双保险设计：除了依赖 TCP 连接断开（隐式信号），我们还为「停止生成」按钮额外配了一条 `POST /v1/cancel` 的显式控制通道。这样即使中间某层 CDN 或企业透明代理吞掉了 FIN 包，引擎也能在百毫秒内收到明确的终止指令。

### 2.2 统一请求标识与双向心跳设计

跨五层精准取消的前提，是每一层都认同一个唯一的 `request_id`。我们强制要求所有流式接口在响应头和首帧 SSE 事件中回传同一个 `X-Request-Id`（如 `req_01j8x9...`），且直接复用它作为推理引擎内部的调度 ID 和 Redis 租约归属标识。

如果中途经过多层网关或微服务编排，任何一层都不允许私自重新生成 UUID 覆盖原有 ID。否则 `cancel` 接口传进来的 ID 和引擎里跑的 ID 对不上，取消信号就会石沉大海。

在模型思考或长 Prefill 期，常有 2～5 秒没有新 Token 吐出。

我们开启了每 **2 秒一次的 SSE 注释心跳**（`: ping\n\n`），靠实际写字节更快暴露对端已断开的连接。

## 三、前端与网关层的断连感知改造

很多后端同学改了半天异步代码，上线压测却发现压根收不到断开事件。原因十有八九出在 Nginx、Ingress 或云厂商七层负载均衡上——它们为了「保护后端稳定」，默认把代理层做成了连接隔断墙。

### 3.1 避免代理层吞掉断连事件

Nginx 中最臭名昭著的一个默认值就是 `proxy_buffering on`，它不仅会让 SSE 流式输出变成一坨一坨往外蹦，还会延迟断连感知。另一个经常被忘掉的参数是 `proxy_ignore_client_abort`，如果某些模板里误设成了 `on`，客户端断了 Nginx 照样会替你把后端读完。

下面这份是我们线上 SSE 推理路由使用的 Nginx 核心配置，重点关闭缓冲、打开客户端断连透传，并明确区分建连超时与流式空闲超时：

```nginx
location /v1/chat/completions {
    proxy_pass http://llm_api_pool;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_set_header X-Request-Id $request_id;
    proxy_buffering off;
    proxy_request_buffering off;
    proxy_ignore_client_abort off;
    proxy_cache off;
    chunked_transfer_encoding on;
    proxy_connect_timeout 3s;
    proxy_read_timeout 60s;
    proxy_send_timeout 15s;
}
```

如果你的服务前面还挂着 Kubernetes Ingress-Nginx，记得用注解同步关闭缓冲；如果前端到 Nginx 之间有阿里云 ALB、Cloudflare 等七层代理，务必做一次真机拔网线测试——有些云网关出于连接池复用考虑，不会立刻把客户端 RST 传导到源站。

### 3.2 显式取消接口与双重信号兜底

因为公网环境里的中间代理不可控，我们在前端 SDK 层把 `AbortController` 和显式 `/v1/cancel` 绑定成了一套标准动作。用户点击停止、页面触发 `pagehide` 事件或单次请求总超时时，SDK 会同时触发本地中断并发送带超时保护的取消信标。

```javascript
async function streamChat(payload, signal) {
  const reqId = `req_${crypto.randomUUID()}`;
  const ctrl = new AbortController();
  const stop = (r) => {
    ctrl.abort(r);
    navigator.sendBeacon("/v1/cancel", JSON.stringify({ request_id: reqId }));
  };
  signal?.addEventListener("abort", () => stop("user"), { once: true });
  const res = await fetch("/v1/chat/completions", {
    method: "POST",
    headers: { "Content-Type": "application/json", "X-Request-Id": reqId },
    body: JSON.stringify(payload),
    signal: ctrl.signal,
  });
  return { reqId, res, cancel: () => stop("manual") };
}
```

使用 `navigator.sendBeacon` 很关键：用户关闭标签页时普通 `fetch` 会被浏览器杀掉，而 `sendBeacon` 能在卸载期可靠投递。

取消接口必须校验 `session/token` 与 `request_id` 归属，防止他人遍历 ID 恶意中断正常对话。

## 四、服务端监听断开与任务取消实现

信号好不容易穿透网关来到了 FastAPI / ASGI 服务层，但这里依然有两个很容易踩空的深坑：一是生成器没在静默期轮询断开状态，二是清理资源的代码被二次取消打断，反而造成槽位永久泄漏。

### 4.1 正确捕获异步生成器取消异常

在 FastAPI 的 `StreamingResponse` 中，Starlette 底层通过并行监听 `http.disconnect` 消息和响应体迭代来感知断连。但是，如果推理协程正卡在等待下一个 Token 的 `await anext(gen)` 上，某些情况下断连取消会延迟到下一帧才触发。

更稳妥的做法是把「消费推理流」与「监听 `request.is_disconnected()`」拆成两个并行 Task，谁先结束就立刻取消另一方，并把引擎中止逻辑牢牢放进 `finally` 块里：

```python
import asyncio
from fastapi import Request
from fastapi.responses import StreamingResponse

async def stream_with_abort(req: Request, req_id: str, eng, prompt: str):
    async def gen_sse():
        gen = eng.generate(prompt, request_id=req_id)
        try:
            async for chunk in gen:
                if await req.is_disconnected():
                    break
                yield f"data: {chunk}\n\n"
            yield "data: [DONE]\n\n"
        except asyncio.CancelledError:
            raise
        finally:
            await safe_abort(eng, req_id)
    return StreamingResponse(gen_sse(), media_type="text/event-stream",
                             headers={"X-Request-Id": req_id})
```

当首字 Prefill 超过 3 秒还没产出首个 `chunk` 时，`async for` 循环不会触发 `is_disconnected()`。

生产里应另起一个每 200ms 检测断开状态的监听 Task，一旦断连立刻 `cancel` 生成任务，提前掐断 Prefill。

### 4.2 防止清理协程被二次取消写法

Python `asyncio` 有个极易漏掉的坑：**任务被 `cancel()` 后，在 `finally` 里直接 `await` IO 操作可能再次抛 `CancelledError`，导致清理被跳过。**

因此要用 `asyncio.shield`（或 `anyio.CancelScope(shield=True)`）配合短超时保护清理：

```python
import asyncio, logging

log = logging.getLogger("llm.abort")

async def safe_abort(eng, req_id: str, slots) -> None:
    async def _clean():
        for name, coro, t in [
            ("abort", eng.abort(req_id), 2.0),
            ("slot", slots.release(req_id), 1.5),
        ]:
            try:
                await asyncio.wait_for(coro, timeout=t)
            except Exception as e:
                log.warning("%s failed req=%s err=%s", name, req_id, e)
    try:
        await asyncio.shield(_clean())
    except asyncio.CancelledError:
        pass
```

`asyncio.shield` 会让 `_clean()` 继续在后台跑完，建议把 Task 存进全局 `set` 并在 `done_callback` 移除，避免被 GC 回收。

硬超时 `2.0s` 也能防止底层引擎卡死时清理任务无限堆积。

## 五、推理引擎侧中止与显存槽位回收

应用层发出了 `abort(req_id)`，不代表 GPU 显存块立刻就腾出来了。不同推理引擎对取消信号的处理时机、调度延迟和 KV Cache 释放策略差异很大，如果盲目假设「调完函数就可用」，很容易在并发计费和槽位统计上出现偏差。

### 5.1 并发槽位与显存块回收时机

我们在单机 4×A100（80GB）上用同一套 7B/32B 模型压测了四种常见推理服务框架，重点观测在 `decode` 中途（约第 150 Token）发送取消信号后，剩余无效 Token 产出数以及槽位真正回到空闲池的耗时：

| 推理框架 / 服务 | 原生取消入口 | 中止生效时机 | 平均尾部冗余 Token | KV Cache 回收延迟 | 常见踩坑点 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| vLLM（AsyncLLM） | `engine.abort(id)` | 下一迭代 Step | 1～3 Token | 40～180 ms | 断开 HTTP 代理未必传给引擎 |
| SGLang | `abort_request` | 调度器 Tick 边界 | 1～4 Token | 35～150 ms | 前缀缓存引用计数需等 Step 结束 |
| TensorRT-LLM | `cancel_request` | 当前 Batch 结束后 | 2～6 Token | 80～260 ms | 需正确配置 In-flight Batching |
| TGI | 客户端断连自动触发 | 流写出失败时 | 3～12 Token | 150～450 ms | 静默 Prefill 期感知偏慢 |

数据很清晰：在 Continuous Batching 架构下，取消并不是瞬间硬中断 CUDA Kernel（那样代价过高），而是把请求标记为 Finished 并阻止它进入下一轮 Step，然后在调度器统一回收其占用的 PagedAttention Block。

因此我们在做容量规划时，预留了 **约 5% 的瞬时回收缓冲余量**。不要把网关并发槽位配置成和 GPU 理论极限一模一样的数字，否则几十个同时断连的请求在 200ms 回收窗口里叠加新请求，依然会偶发 OOM。

### 5.2 基于租约的心跳与孤儿清理

就算有了 `finally` + `shield`，也不能假设进程永远正常执行——如果 API 容器被操作系统 OOM Killer 直接 `kill -9`，或者宿主机掉电，内存里的 `finally` 块根本没机会运行，Redis 里的并发槽位计数就会永久加一。

所以我们抛弃了简单的 `INCR / DECR` 计数器，改成基于 **Sorted Set + 租约过期时间** 的分布式槽位池。每个请求申请槽位时写入 `ZADD slots <expire_ts> <req_id>`，生成期间每 5 秒续期一次，TTL 设为 15 秒。

当请求正常结束或取消时，通过以下 Redis Lua 脚本做原子归还，同时顺带剔除已经过期的孤儿租约：

```lua
-- KEYS[1]: slots_zset, ARGV[1]: req_id, ARGV[2]: now_ts
local removed = redis.call("ZREM", KEYS[1], ARGV[1])
local expired = redis.call("ZREMRANGEBYSCORE", KEYS[1], "-inf", ARGV[2])
local active = redis.call("ZCARD", KEYS[1])
return {removed, expired, active}
```

这套租约设计最舒服的地方在于它的自愈能力：即使某个节点彻底宕机失联，最多 15 秒后它的所有孤儿槽位就会在下一笔请求进来时被自动回收，彻底杜绝「跑一周就需要人工重启清 Redis」的运维噩梦。

## 六、背压保护与优雅停机时的取消收敛

除了「用户主动不想看了」，生产环境里还有两类容易诱发槽位堆积的被动场景：一是客户端网络极慢导致的发送缓冲堵塞（慢消费者），二是 K8s 滚动发版缩容时对存量流式长连接的处置。

### 6.1 慢消费者识别与主动断开策略

有些弱网移动用户或者脚本客户端，虽然保持着 TCP 连接不断，但读取速度只有每秒 1 个字节。引擎这边却以每秒 80 Token 的速度狂吐，如果不加背压控制，数据会全部堆积在 API 网关内存里，最终把网关进程撑爆 OOM。

我们在 API 流式层给每个请求挂了一个容量为 32 帧的有界队列。当往客户端写入单个 chunk 连续阻塞超过 3 秒，或者队列积压满 32 帧仍未被消费时，主动判定为慢消费者，下发取消信号并释放 GPU 槽位。

下表汇总了我们线上验证稳定的一套全链路超时与背压参数基准，新服务上线可以直接照抄起步：

| 参数名称 | 推荐初始值 | 所属层级 | 调大风险 | 调小风险 |
| :--- | :--- | :--- | :--- | :--- |
| SSE 心跳间隔 | 2 s | API 服务层 | 断连探测延迟上升 | 微增少量无效带宽 |
| 断连轮询周期 | 200 ms | API 服务层 | 增加无效推理耗时 | 轻微增加事件循环负载 |
| 单帧写入超时（背压） | 3 s | API 服务层 | 慢消费撑爆内存 | 弱网用户易被误断 |
| 槽位租约 TTL / 续期 | 15 s / 5 s | Redis 租约层 | 宕机后恢复变慢 | 抖动误清活跃请求 |
| 引擎 `abort` 超时 | 2 s | 清理协程层 | 清理任务堆积 | 误报未回收告警 |
| Nginx `proxy_read_timeout` | 60 s | 网关层 | 半开长连滞留更久 | 误杀长思考首字请求 |

### 6.2 容器缩容与滚动发布的排空流程

每次模型迭代或发版，如果 Pod 直接收到 `SIGTERM` 就暴力退出，当时正在跑的几百条流式请求会瞬间全部断开，引发前端集中报错和重试风暴。

我们在 K8s Deployment 里配置了「先摘流量、再排空、超时批量 Abort」的三步优雅停机方案。下面这份 YAML 关键配置确保 `preStop` 留出足够时间让 Service/Ingress 移除端点，随后应用层只等 25 秒排空存量短流，对仍未完成的超长流统一触发取消释放并退出：

```yaml
spec:
  terminationGracePeriodSeconds: 45
  containers:
    - name: llm-api
      lifecycle:
        preStop:
          exec:
            command: ["sh", "-c", "sleep 8"]
      env:
        - name: DRAIN_TIMEOUT_SEC
          value: "25"
        - name: ABORT_ON_SHUTDOWN
          value: "true"
      readinessProbe:
        httpGet: { path: /readyz, port: 8000 }
        periodSeconds: 3
        failureThreshold: 2
```

注意不等式关系：`terminationGracePeriodSeconds (45s)` 必须大于 `preStop (8s) + DRAIN (25s) + 余量 (5s)`。

否则还没来得及给引擎批量发 `abort`，容器就会被 Kubelet 直接 `SIGKILL`。

## 七、压测验证方案与关键监控告警指标

取消逻辑属于「平时风平浪静、高峰期一炸就是大事」的防御性代码，绝不能靠人工在网页上点两下停止按钮就算验收通过。我们为每次网关或推理镜像升级都保留了一套自动化断连混沌压测。

### 7.1 模拟高比例断连的压测脚本

压测思路很简单：并发发起 60 路请求，其中 50% 在正常跑完，另外 50% 随机在 0.8～2.5 秒之间人为强断连接（模拟用户关页面与点停止），持续压 10 分钟后检查 GPU 活跃槽位、Redis 租约数和 `vllm:num_requests_running` 是否能迅速归零。

```bash
#!/usr/bin/env bash
set -euo pipefail
URL="https://llm-staging.internal/v1/chat/completions"
for i in $(seq 1 30); do
  REQ_ID="chaos-${i}-$(date +%s%N)"
  timeout --signal=INT 1.2s curl -sN -X POST "$URL" \
    -H "Content-Type: application/json" -H "X-Request-Id: $REQ_ID" \
    -d '{"model":"qwen-32b","stream":true,"max_tokens":1024,
         "messages":[{"role":"user","content":"写一段1000字架构综述"}]}' \
    > /dev/null || true &
done
wait
sleep 3
curl -sf http://llm-staging.internal:8000/metrics | grep -E "active_slots|num_requests_running"
```

验收红线非常明确：30 个被强断的并发请求结束 3 秒后，`active_slots` 和引擎的 `num_requests_running` 必须双双归零，且 `ghost_tokens_ratio` 保持在 2% 以下。如果任何一个指标挂着不归零，说明链路中一定还藏着漏网之鱼。

### 7.2 槽位泄漏与幽灵比例告警规则

光靠压测不够，线上必须持续把「断连取消健康度」可视化。我们在每次请求进入 `finally` 落盘审计记录时，区分了 `finish_reason` 的五种状态：`stop`、`length`、`client_abort`、`explicit_cancel`、`slow_consumer`。

借助下面的 SQL 归因查询，我们每天都能一眼看出哪个业务线贡献了最多取消、平均省下了多少无效算力：

```sql
SELECT
    app_id,
    finish_reason,
    count() AS req_cnt,
    round(avg(abort_latency_ms), 1) AS avg_abort_ms,
    sum(prompt_tokens + completion_tokens) AS total_tokens,
    sum(if(finish_reason != 'stop' AND engine_aborted = 0, completion_tokens, 0)) AS ghost_tokens
FROM llm_stream_audit
WHERE ts >= now() - INTERVAL 1 DAY
GROUP BY app_id, finish_reason
ORDER BY ghost_tokens DESC;
```

这套监控和整条五层取消链路全量上线后，我们在相同 8×A100 集群规模、相同晚高峰业务 QPS 条件下对比了核心指标，收益非常直观：

| 核心观测指标 | 改造前（无完整取消） | 改造后（五层 Abort 链路） | 改善幅度 |
| :--- | :--- | :--- | :--- |
| 晚高峰 P99 TTFT | 6,200 ms | 540 ms | 下降 91.3% |
| 幽灵生成 Token 占比 | 29.1% | 1.4% | 下降 95.2% |
| 断连到引擎中止延迟（P95） | > 18,000 ms（跑完） | 420 ms | 提速 40 倍以上 |
| 孤儿槽位 24h 累计泄漏 | 17～40 个/天 | 0 个（15s 租约自愈） | 彻底归零 |
| 单卡有效吞吐（Output tok/s） | 610 tok/s | 845 tok/s | 提升 38.5% |
| OOM 触发重启次数（周） | 5 次 | 0 次 | 清零 |

在告警配置上，我们只保留了三条最能反映真问题的规则：一是 `ghost_tokens_ratio > 5%` 持续 5 分钟；二是 `slot_active - engine_running > 8`（差值持续增大说明清理链路挂了）；三是 `abort_latency_p95 > 1.5s` 持续 3 分钟。

## 八、六个高频坑与上线前检查清单

为了方便大家直接落地排查，我把我们踩过最深、最容易重复犯错的六个坑以及每次流式服务上线前必核对的清单汇总在下方。

### 8.1 流式取消六个高频踩坑实录

| 编号 | 高频坑现象 | 根本原因 | 修复标准 |
| :--- | :--- | :--- | :--- |
| 1 | 点停止仍跑满 `max_tokens` | Nginx 缓冲或忽略断连 | 显式设 `off` 并抓包核验 |
| 2 | 静默 Prefill 期断连不取消 | 仅在 chunk 循环内轮询 | 独立 200ms 监听 Task |
| 3 | `finally` 释放仍夜里漏光 | 取消态 `await` 被二次打断 | `shield`+短超时+存引用 |
| 4 | Pod 强杀后槽位永久占死 | 简单 `INCR/DECR` 无 TTL | ZSet 租约 15s + Lua 清理 |
| 5 | `/v1/cancel` 找不到请求 | 中间层覆盖了 `X-Request-Id` | 全链路透传同一 ID |
| 6 | 慢客户端拖死网关内存 | 无背压缓冲无限堆积 | 32 帧队列，阻塞 >3s 断开 |

### 8.2 生产上线前十二项检查清单

| 类别 | 检查项 | 验收标准 |
| :--- | :--- | :--- |
| 网关 | 关缓冲与忽略断连 | `buffering` / `ignore_abort` 均为 `off` |
| 契约 | 透传 `X-Request-Id` | 各层与引擎调度 ID 一致 |
| 前端 | 双路径发取消信号 | `AbortController` + `sendBeacon` |
| 鉴权 | 取消接口校验归属 | 跨用户取消稳返 `403` |
| 心跳 | 静默期 SSE 注释 | 每 2s 发 `: ping` |
| 异步 | 清理包 `shield` 超时 | `abort` ≤2s，释放 ≤1.5s |
| 租约 | ZSet 租约与 Lua 释放 | `kill -9` 后 15s 内自愈 |
| 容量 | 预留回收缓冲余量 | 比理论上限低 5% |
| 背压 | 有界队列与写熔断 | 阻塞 >3s 主动断开 |
| 停机 | 优雅停机时间达标 | `grace > preStop+drain+5s` |
| 压测 | 50% 强断混沌回归 | 3s 后槽位与队列归零 |
| 监控 | 三条取消健康告警 | 幽灵率、差值、`abort` 延迟 |

大模型降本除了量化与 Prefix Cache，最被低估的一招就是把「不该算的 Token 及时停掉」。一次扎实的五层 Abort 改造，往往比多加两张卡更能稳住晚高峰 P99。
