# FastAPI SSE 断点续推实战：Last-Event-ID 与消息补发机制

> 深夜十一点，客服系统反馈移动端用户切换 Wi-Fi 到 5G 后，长回答凭空断成两截，刷新页面只能从头重跑大模型。
> 我们用 FastAPI 接入了 SSE 流式输出，却只把它当成了“不关闭的普通接口”，既没保存事件历史，也没处理游标补发。
> 本文复盘那次线上故障的排查过程，拆解一套可落地的 Last-Event-ID 断点续推与消息补发机制，并给出压测与排坑清单。

---

## 一、断点续推失效的现场复盘

### 1.1 移动端切网引发的静默丢包

我们在知识库问答场景中承接了日均 38 万次流式对话，初期直接用 `StreamingResponse` 推送 `text/event-stream`。每个回答平均生成 18 秒，分段吐出 60 到 140 条 Token 事件。

移动端网络并不稳定，实验数据显示约有 11.4% 的会话会在生成中途发生底层 TCP 重置或 IP 切换。此时浏览器自动重连，发起一个全新的 GET 请求，服务端默认当成新对话处理，导致前文断联、逻辑错乱。

最糟糕的是，用户以为模型卡住而反复点击“重新生成”，不仅浪费了 30% 的推理额度，还让部分扣费订单出现状态不一致。我们在前端埋点中看到，失败会话人均重试 2.3 次，体验非常割裂。

### 1.2 网关超时与多进程断链

排查应用日志后，我发现丢包并非全部来自手机端。线上 Nginx 的 `proxy_read_timeout` 沿用了默认值 60 秒，而某些深度推理任务在前 25 秒没有输出任何字符，连接被网关提前掐断。

同时，Uvicorn 以 4 个 Worker 进程部署，前端重连请求被负载均衡打到了另一个进程上。内存中维护的生成队列根本不可见，即便带上 `Last-Event-ID` 也查无此事件。

那晚我们拉出 200 条失败样本逐条比对，发现三类原因几乎平分秋色：网络抖动断连占 42%，网关空闲超时占 31%，多副本切换导致内存丢失占 27%。

### 1.3 业务诉求与架构边界

复盘会上我们明确了三个底线：第一，客户端断线 5 分钟内重连，必须从断点继续推送；第二，生产端后台任务绝不能因为单个浏览器断开而终止；第三，补发机制不能拖慢首包响应。

我对比了三种常见流式交付方案，最终选择了带共享缓冲的 SSE 断点续推方案，而不是轮询或原生 WebSocket。

| 方案类型 | 断线恢复能力 | 网关穿透难度 | 首包延迟 | 适用场景判断 |
| --- | --- | --- | --- | --- |
| 普通 HTTP JSON | 无，只能整体重试 | 低 | 高（需等生成完） | 短耗时接口，不适用长生成 |
| 裸 SSE 流式推送 | 弱，断线即丢上下文 | 中（需关缓冲） | 低 | 单向通知、简单进度条 |
| Last-Event-ID 补发 SSE | 强，按事件序号续推 | 中（需调代理） | 低 | 长文本生成、任务进度追踪 |
| WebSocket 双向通道 | 强，但需自写重连协议 | 高（升级与心跳复杂） | 低 | 强交互协同、语音流 |

最终定稿的架构原则很清晰：SSE 负责单向高效推送，Redis Stream 负责事件持久化与游标回放，FastAPI 后台任务负责持续推进，彻底解耦连接生命周期与计算生命周期。

从工程投入看，这套架构总改动量不到 900 行代码，却把移动端首字重跑率压到了 0.9% 以下，还顺带把重复推理的模型账单降低了两成，性价比远高于引入复杂的双向长连接网关。

---

## 二、协议机制与重连语义梳理

### 2.1 事件头与重连时间

很多同学以为 SSE 只是普通文本流，其实浏览器内置了 `EventSource` 状态机，只要服务端按规范输出字段，断线重连是自动发生的。

服务端推送每条消息时使用四类标准字段：`id` 指定事件游标，`event` 指定事件类型，`data` 承载载荷，`retry` 告诉浏览器重连间隔。空行作为单条事件结束符，缺一不可。

当连接异常断开后，浏览器默认等待 `retry` 毫秒再次请求同一地址，并自动在 HTTP 请求头里附上最后一次成功接收的 `Last-Event-ID`。注意，这个头只有在收到过带 `id` 的事件后才会出现。

```mermaid
sequenceDiagram
    participant B as 浏览器 EventSource
    participant G as Nginx 网关
    participant F as FastAPI 副本
    participant R as Redis Stream
    F->>R: XADD task:101 id=42
    R-->>F: 返回消息
    F-->>B: id: 42 / event: token / data
    B-->>G: 网络切换中断
    Note over B: 浏览器记住 Last-Event-ID=42
    B->>G: 重连 GET /stream (Header: Last-Event-ID: 42)
    G->>F: 转发到另一台副本
    F->>R: XRANGE task:101 (43, +) 及阻塞读取
    R-->>F: 补发 43..60 并续推新事件
    F-->>B: id: 43..60 续推完成
```

### 2.2 事件标识与序号规范

序列号不能随便用 UUID。因为浏览器断线重连时只能回传字符串，我们需要用服务端可比较的顺序游标，例如 Redis Stream 的 13 位毫秒时间戳加序号 `1735200012345-0`。

如果底层换成 MySQL，则直接使用自增 `seq` 整型转字符串，客户端只把它当作不透明令牌透传即可。严禁跨任务复用 `id`，否则重连时可能把别人的回答拼进来。

另外，`retry` 建议设为 2500 到 4000 毫秒并加入指数退避。网络刚闪断时立刻重连往往撞上正在恢复的路由，反而制造雪崩式无效握手。

我们在移动端还额外捕获了 `EventSource` 的 `onerror` 事件，当连续 5 次重连失败或者页面切换到后台超过 3 分钟时主动 `close()`，等回到前台并拿到新令牌后再重新建连，避免弱网兜底重试空耗连接资源。

### 2.3 缓存头与连接心跳

SSE 响应必须显式设置 `Cache-Control: no-cache, no-transform`，防止中间层缓存整段响应或在传输时压缩改写分块，导致事件边界错乱。

为了跨过空闲超时且不污染业务事件，服务端每隔 15 秒发送一次注释心跳 `: ping\n\n`。注释行以冒号开头，浏览器会直接忽略它，但能让 TCP 和反向代理持续感知连接存活。

每次心跳前我都会顺带检查 `await request.is_disconnected()`，一旦发现客户端已经彻底离开，立即释放当前生成器，避免白白占用协程与文件描述符。

需要特别提醒的是，跨域前端若开启了 `withCredentials`，服务端 CORS 配置必须明确放行 `Last-Event-ID` 请求头，同时禁止中间件对响应做压缩改写，否则浏览器在无报错的情况下会静默重发空游标请求。

---

## 三、事件缓冲层与消息补发设计

### 3.1 任务缓冲数据模型

要支持跨副本补发，事件就不能只存在某个 Python 进程的字典里。我们把每个流式任务映射为一个有上限的 Redis Stream，键名采用 `sse:task:{task_id}`，默认保留最近 2,000 条事件。

每条事件同时写入业务元数据表，用于记录任务状态、最终结果和所属用户。这样即便整个缓冲键因 TTL 过期被回收，前端还能通过接口查询终态或触发重同步。

键名里我们强制拼入租户前缀与任务类型，例如 `sse:t1:chat:9f2c8a1b4d7e`，这样既方便按业务维度统计 Redis 内存占用，也能在安全审计时快速定位异常高频写入来自哪条链路，避免不同租户任务互相串号。

下面这张表是我们对比三种存储介质后定下的选型指标，最终生产环境选用了 Redis Stream 为主、MySQL 为备忘。

| 存储介质 | 写入延迟 | 按游标范围补发 | 内存/磁盘成本 | 淘汰策略选择 |
| --- | --- | --- | --- | --- |
| Redis Stream | < 0.5 ms | 支持 `XRANGE` | 纯内存，需设上限 | `MAXLEN` 近似裁剪加 TTL |
| MySQL 事件表 | 2～6 ms | 支持 `WHERE seq > ?` | 磁盘低但写入压力大 | 定时归档清理 |
| 进程内内存队列 | < 0.05 ms | 仅单进程有效 | 极低但重启即失 | 无（多副本不可用） |
| Kafka 分区主题 | 3～10 ms | 支持 offset 重放 | 运维成本高 | 按时间保留 1 小时 |

### 3.2 游标推进与幂等补发

重连逻辑的关键在于“先补发、再续读”。服务端拿到请求头里的 `Last-Event-ID`，若有效则将其作为开区间起点 `(last_id, +)`，用 `XRANGE` 一次性读回丢失事件。

补发时如果游标比当前缓冲区最早一条还小，说明中间事件已被 `MAXLEN` 裁掉，此时绝不能静默跳过，而应发送 `event: resync` 让前端拉取全量快照重绘。

若任务已生成完毕且终态事件在游标之后，补发完成后立即发送 `event: done` 并主动结束响应，避免浏览器无休止重连造成连接泄漏。

```sql
CREATE TABLE IF NOT EXISTS sse_task_state (
    task_id       VARCHAR(64) PRIMARY KEY,
    user_id       BIGINT NOT NULL,
    status        VARCHAR(16) NOT NULL DEFAULT 'RUNNING',
    last_event_id VARCHAR(64) DEFAULT NULL,
    final_payload JSON DEFAULT NULL,
    created_at    DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    updated_at    DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)
                  ON UPDATE CURRENT_TIMESTAMP(3),
    KEY idx_user_created (user_id, created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### 3.3 窗口边界与溢出策略

长任务偶尔会出现高频事件，例如前端进度百分比每 50 毫秒刷一次。如果所有进度帧都无脑落缓冲，一个 10 分钟任务就会写出上万条冗余消息。

我的做法是区分关键事件与可合并事件：Token 片段、最终结果、错误码必须永久保留；中间进度号采用节流合并，每秒最多写入 2 条，覆盖旧值即可。

缓冲窗口统一设置 30 分钟 TTL 与 2,000 条硬上限，既覆盖了绝大多数移动端切网重连时间，也防止异常任务把 Redis 内存撑爆。

进度帧合并后，前端也不会觉得卡顿。因为每次更新只刷新当前阶段的百分比与阶段文案，用户视觉上反而是平滑跳变；而真正影响可读性的文本 Token 帧一条不漏全部落盘，既省流量又保住断点续写的完整语义。

---

## 四、流式接口与生成器核心实现

### 4.1 异步生成器与心跳保活

FastAPI 中实现 SSE，底层生成器必须做到三点：精确格式化事件块、定期穿插心跳、检测断连及时退出。任何一处疏漏都会引发连接挂死。

这里我封装了一个辅助函数 `format_sse`，强制把 `data` 序列化为单行 JSON，避免内嵌换行破坏 SSE 帧边界。对于包含换行的纯文本，统一用 JSON 转义处理。

另外，生成器必须把阻塞的 Redis 拉取和心跳超时做成并发调度，我倾向于在拉取方法里直接接受单次等待超时秒数，超时无数据就返回一个空标记，由上层生成器立即吐出一条注释心跳，逻辑集中且易于压测验证。

心跳不能简单放在阻塞读取的后面，必须用 `asyncio.wait_for` 加上短超时等待，否则下游十分钟没消息时，心跳也将十分钟不发出，直接撞上网关超时。

此外，所有生成器内部异常都要在顶层捕获并转成 `event: error` 帧下发，同时把堆栈写进结构化日志。曾经有一次模型服务超时抛错导致协程静默退出，前端收不到结束哨兵只能每隔三秒重连续命，补上统一错误帧后这类重连风暴立刻消失。

### 4.2 断线重连与游标补发

接口同时接受请求头 `Last-Event-ID` 与查询参数 `last_id` 作为兜底。部分老旧代理会剥离自定义头，此时查询参数能显著提高兼容性，且前端只需在重连时拼接参数即可。

下面是我在线上跑了大半年的核心路由实现，重点看游标解析、缓冲区读取以及结束哨兵判断。

```python
import json
from fastapi import FastAPI, Header, Request
from fastapi.responses import StreamingResponse
app = FastAPI()
def f(k, d, i=None):
    return (f"id: {i}\n" if i else "") + f"event: {k}\ndata: {json.dumps(d)}\n\n"
@app.get("/stream/{t}")
async def stream(t, r: Request, last_event_id=Header("")):
    c = last_event_id or r.query_params.get("last_id")
    b = r.app.state.buf
    async def gen():
        if c and not await b.has(t, c): yield f("resync", "evicted"); c = None
        async for i, k, d in b.tail(t, c):
            if await r.is_disconnected(): return
            yield f(k, d, i)
            if k in ("done", "error"): return
    h = {"Cache-Control":"no-cache","X-Accel-Buffering":"no"}
    return StreamingResponse(gen(), 200, h, "text/event-stream")
```

### 4.3 生产端写入与任务状态

接收用户提问的接口只负责创建任务并立即返回 `task_id`，真正的模型推理和事件写入放到独立后台协程中执行。这样即使浏览器刚连上就断线，生成依然不受影响。

生产端每吐出一段 Token，立即调用缓冲层 `append`，随后再更新 `last_event_id` 和任务状态；只有写出 `done` 事件后才把 `sse_task_state.status` 置为 `SUCCESS`。

```python
import asyncio, uuid
async def run_gen(tid, prompt, buf, repo):
    await buf.init(tid, maxlen=2000, ttl=1800)
    parts = []
    try:
        async for ch in llm.stream(prompt):
            parts.append(ch)
            await repo.touch(tid, await buf.append(tid, "token", {"t": ch}))
        text = "".join(parts)
        await buf.append(tid, "done", {"len": len(text)})
        await repo.finish(tid, "SUCCESS", text)
    except Exception as e:
        await buf.append(tid, "error", str(e))
        await repo.finish(tid, "FAILED", str(e))
async def submit(req, buf, repo):
    tid = uuid.uuid4().hex[:16]
    await repo.create(tid, req.user_id)
    asyncio.create_task(run_gen(tid, req.prompt, buf, repo))
    return {"task_id": tid, "url": f"/api/stream/{tid}"}
```

生产端实现有一个隐藏雷区：别把协程挂在 `BackgroundTasks` 上并试图无限期延迟响应。对于几十秒甚至数分钟的任务，应当放入受控的任务队列或独立 worker，接口层只做调度。

我们在任务落库前还会校验同一用户近 10 秒内的并发任务数，超过 3 个直接拒绝新提交并提示复用正在运行的任务链接，既挡住了恶意刷接口，也顺带消除了多标签页重复触发模型推理的重复扣费。

---

## 五、反向代理与负载均衡适配

### 5.1 代理缓冲与超时调优

FastAPI 写得再对，只要 Nginx 开启默认缓冲，事件就会被攒成 4KB 甚至 8KB 才发给前端，用户看到的依然是“卡很久突然一次性蹦出来”。

线上 Nginx 必须针对 `/api/stream/` 单独关闭代理缓冲，同时把读超时拉长到 3600 秒，否则默认 60 秒静默超时会直接把长推理任务腰斩。

```nginx
location /api/stream/ {
    proxy_pass http://fastapi_upstream;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;

    proxy_buffering off;
    proxy_cache off;
    gzip off;
    chunked_transfer_encoding on;
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
    add_header X-Accel-Buffering no always;
}
```

在上游云厂商负载均衡器上，我也同步排查了空闲连接超时与连接数限制。阿里云 SLB 默认空闲超时 60 秒，调到了 900 秒，并配合 15 秒心跳双保险。

### 5.2 多副本共享消费游标

多进程部署时，绝对不能用 Python 字典存消息。我们把读写全部收敛到 Redis Stream，并利用 `BLOCK 15000` 做阻塞拉取，既支持跨副本重连，又不需要额外消息中间件。

当同一任务有多个旧浏览器标签页重连时，每个连接各自维护独立游标，互不干扰。注意 Redis 读操作要设置单次上限（如 100 条），避免积压过多时一次 `XRANGE` 阻塞事件循环太久。

为了防止单个慢连接把 Redis 连接池占满，我们给每次阻塞拉取设置了 2 秒硬超时并复用独立连接池，池上限按活跃连接数的 1.5 倍配置；一旦 Redis 出现抖动，读取层自动切到短轮询心跳模式并上报熔断状态。

### 5.3 容器部署与资源限额

每个 SSE 长连接在空闲时只占几 KB 栈与少量协程内存，但很怕 Worker 进程设置不当。我放弃 Gunicorn 多同步进程，直接使用单进程多协程 Uvicorn，把扩缩容交给 K8s 副本水平扩展。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sse-gateway
spec:
  replicas: 4
  template:
    spec:
      containers:
        - name: api
          image: registry.local/qa-sse:1.8.2
          args: ["uvicorn", "app.main:app", "--host", "0.0.0.0",
                 "--port", "8000", "--workers", "1", "--timeout-keep-alive", "75"]
          resources:
            requests: { cpu: "500m", memory: "512Mi" }
            limits:   { cpu: "2",    memory: "2Gi" }
          readinessProbe:
            httpGet: { path: /healthz, port: 8000 }
            periodSeconds: 10
```

Kubernetes 滚动更新时也要避免粗暴杀连接，我们在容器里监听 `SIGTERM`，先停止接收新流，再给已有任务最多 90 秒优雅退出时间。

---

## 六、慢客户端背压与资源治理

### 6.1 队列水位与限流策略

SSE 最怕的不是高并发，而是“连接在线但消费极慢”的僵尸客户端。一个 4G 弱网用户每次只能收 2KB/s，如果上游每秒生产 60KB，内存和 Redis 很快就被拖垮。

我们在两层设背压：Redis Stream 用 Lua 脚本保证 `XADD` 与 `XTRIM MAXLEN ~ 2000` 原子执行；应用内存读取层则限制单连接在途缓冲不超过 64 条，超出时只保留最新进度帧。

```lua
-- KEYS[1]: stream key, ARGV[1]: field1, ARGV[2]: value1, ARGV[3]: maxlen
local maxlen = tonumber(ARGV[3]) or 2000
local id = redis.call('XADD', KEYS[1], 'MAXLEN', '~', maxlen, '*', ARGV[1], ARGV[2])
redis.call('EXPIRE', KEYS[1], 1800)
return id
```

### 6.2 断连探测与连接回收

SSE 是单向推送，服务器对端拔网线时，内核可能很久都收不到 FIN 包。如果不做主动探测，死连接会一直占着生成器直到超时。

我在发送循环里结合两个信号回收连接：一是 `request.is_disconnected()`，二是每次心跳写出后检查 `X-Request-Start` 超过 35 分钟强制结束。实测连接回收延迟从 12 分钟降到 30 秒内。

### 6.3 缓冲淘汰与容灾降级

如果 Redis 发生短暂抖动，断点续推降级为“直连转推、关闭历史补发”，并上报降级指标，优先保新请求能拿到实时输出，不能因为补发组件异常把整个问答链路拖死。

对于缓存窗口超长但又至关重要的合同审核任务，我们在任务终态落地时把完整结果写入对象存储，前端收到 `resync` 后直接拉取结果文件。

前端弹窗文案也要明确区分两种降级：缓存临时过期提示“正在恢复最新内容，预计两秒刷新”，而底层存储也缺失时则提示“会话已超时请新建任务”。清晰的降级提示能把客服工单咨询量压下去一大半，不会让用户反复刷新怀疑系统崩溃。

```json
{
  "event": "resync",
  "reason": "cursor_evicted_or_ttl_expired",
  "task_id": "9f2c8a1b4d7e",
  "fallback": {
    "snapshot_api": "/api/tasks/9f2c8a1b4d7e/result",
    "poll_interval_ms": 1500,
    "retry_after_ms": 3000
  }
}
```

---

## 七、压测数据与性能损耗评估

### 7.1 补发延迟与吞吐基线

我们在 2 核 4G 容器上做了对照测试：单条事件写入 Redis Stream 平均耗时 0.38 毫秒，客户端断线补发 1～50 条事件的端到端首字节延迟 P99 为 16.4 毫秒。

与不加持久化的裸 SSE 相比，整体 P90 首包延迟从 118 毫秒上升到 126 毫秒，仅增加 8 毫秒，换取完整的断点续传能力，这笔账非常划算。

我还专门做了 WebSocket 双向通道对照实验：相同并发下 SSE 网关内存占用低 27%，Nginx 配置与权限穿透链路也简单得多；对于本场景这种百分之百单向输出的流式问答，SSE 的运维成本明显更可控。

### 7.2 内存占用与连接上限

压测结果显示，单副本维持 1,500 条活跃 SSE 连接时，Python 进程常驻内存稳定在 640MB 左右，单连接平均占用约 42KB 协程上下文。

当并发推高到 2,200 条时，GC 暂停时间开始抬头，P99 包间隔抖动超过 150 毫秒。因此我们在网关层把单实例连接受限到 1,400 条，并触发自动扩容。

### 7.3 压测验证与观测指标

验收阶段我写了简单的并发流校验命令，既不依赖图形界面，也能在流水线里自动核对首包时间、事件数量与关闭状态。

| 压测场景 | 并发连接 | 写入 QPS | 平均首包(ms) | P99 补发(ms) | 单实例内存 |
| --- | --- | --- | --- | --- | --- |
| 裸 SSE 无缓冲 | 500 | 3000 | 42 | 不支持 | 210 MB |
| 缓冲 SSE 正常流 | 500 | 3000 | 48 | 14.2 | 265 MB |
| 缓冲 SSE 高并发 | 1500 | 9000 | 55 | 16.4 | 640 MB |
| 30% 断线抖动补发 | 1500 | 9000 | 61 | 29.8 | 690 MB |
| 超限压测 | 2200 | 13200 | 84 | 156.0 | 980 MB |

```bash
# 弱网断连与 Last-Event-ID 补发验收（先创建任务再带游标重连）
curl -N -H "Accept: text/event-stream" \
     -H "Last-Event-ID: 1735200012345-0" \
     "http://127.0.0.1:8000/api/stream/9f2c8a1b4d7e?last_id=1735200012345-0" \
     --max-time 30 | head -n 40
```

线上监控重点盯四个指标：活跃 SSE 连接数、重连率（重连请求/初始请求）、`resync` 触发比例、以及事件写入 P99 延迟。重连率突增往往先于用户投诉暴露网络或网关异常。

---

## 八、六个高频坑与上线检查清单

### 8.1 六个高频踩坑复盘

落地这套机制的两个月里，我们踩了不少坑，其中六个最隐蔽、最容易在代码评审时被放过，整理成表供团队对照。

| 坑点编号 | 典型现象 | 根本原因 | 规避与修复动作 |
| --- | --- | --- | --- |
| 坑 1 | 事件一次性整段蹦出 | Nginx 默认缓冲未关闭 | 流式 location 显式关闭 `proxy_buffering` 与 `gzip` |
| 坑 2 | 重连后从第一条重发 | 游标解析漏掉请求头大小写 | 统一读取 `Last-Event-ID` 并兼容 query 参数 |
| 坑 3 | 短任务导致无限重连 | `done` 事件后未主动结束流 | 监听到终态事件立刻返回关闭生成器 |
| 坑 4 | 心跳未送达仍死握连接 | 仅在有新事件时才输出 | 使用异步超时阻塞读，每 15 秒发 `: ping` |
| 坑 5 | 数据换行导致前端解析报错 | 多行文本直接写入 `data:` | 统一 JSON 序列化为单行字符串 |
| 坑 6 | Redis 内存突增引发 OOM | 未给 Stream 设 `MAXLEN` 与 TTL | Lua 原子写流并配置 `XTRIM` 与过期时间 |

### 8.2 上线前逐项检查

每次改造 SSE 链路前，我都会拿着下面这份清单逐项勾选，尤其是涉及网关和容器配置的环节，绝不靠口头确认。

| 检查项 | 验证方式 | 通过标准 |
| --- | --- | --- |
| 响应头与缓存 | 抓包查看响应头 | 含 `text/event-stream`、`no-cache`、`X-Accel-Buffering: no` |
| 断点续推闭环 | 手动中断后带游标重连 | 无重复帧、无漏帧，连续至 `done` |
| 游标过期降级 | 清理缓冲键后重连 | 收到 `resync` 并正确触发快照拉取 |
| 多副本负载均衡 | 轮询打到不同实例 | 补发结果一致且不因切换中断 |
| 慢客户端背压 | 限速模拟弱网 2KB/s | 队列有界，服务端内存平稳无暴涨 |
| 优雅关闭与回收 | 触发滚动发布与拔网 | 旧连接终止可控，失联连接 30 秒内回收 |
| 监控告警覆盖 | 注入写延迟与高重连 | 看板告警在 1 分钟内触发 |

把连接和计算彻底拆开、把游标交给共享存储、把边界降级写进代码，SSE 才能从“能用”升级为“敢在移动弱网和大模型长文本场景下长期稳定运行”。
