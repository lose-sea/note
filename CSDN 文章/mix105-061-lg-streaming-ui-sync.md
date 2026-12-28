# LangGraph 节点进度流式推送实战：中间态渲染与前端断连恢复

> 线上 Agent 工作流平均执行 40 秒，一次 Nginx 60 秒空闲超时把长链路拦腰截断：前端界面停在“正在分析”，用户刷新页面后进度归零，甚至重复触发整条图重跑，凭空烧掉 1.8 万 Token。更糟的是，多步工具调用之间长达 20 秒没有 token 输出，SSE 长连接早被中间代理悄悄断开。这篇复盘记录我如何把 LangGraph 的节点级中间态稳定推到浏览器，并实现断连零丢帧、断点可续传。

---

## 一、线上断连事故与架构重构

### 1.1 事故现场还原

去年四季度我们把一条包含 9 个节点的合同审查 Agent 迁到 LangGraph 后，灰度第一天就收到大量用户反馈：任务点下去转圈三十秒，界面突然报错断开，但后台其实还在跑。

翻看网关日志才发现，问题出在三处叠加。其一，多步检索与重排节点之间没有向流里写任何字符，SSE 连接空闲超过 60 秒被反向代理主动掐断。其二，前端只监听了最终 token 流，拿不到节点开始、工具回调等中间态，用户完全不知道后台卡在哪一步。

其三，用户遇到网络抖动或切回微信再切回来，浏览器原生 `EventSource` 自动重连时没有携带事件序号，服务端只能从头推或干脆丢弃，导致界面出现“已完成的步骤突然变回进行中”的跳变。恢复一次失败任务后统计，单次重跑平均多消耗 18,400 Token，耗时增加 47 秒。

### 1.2 重构后的四层链路

这次重构的核心原则很明确：**流式推送只负责低延迟感知，状态真相永远以持久化检查点和事件日志为准**。我们把链路拆成控制面与数据面四层，彻底解耦推送与执行。

浏览器侧建立 SSE 连接并携带 `Last-Event-ID`；网关层关闭缓冲并放宽空闲超时；边车服务用独立事件日志承接每个节点事件帧；执行器则通过 LangGraph 的 `astream` 定时把中间状态与检查点落库。

当推送链路断掉时，LangGraph 图执行本身不受影响。前端重连后先拉取最新快照，再按序号补齐缺失的事件片段，不需要重跑整个状态机。下面先看整条链路的结构与事件流转。

```mermaid
flowchart LR
    A[LangGraph 执行器] -->|astream 多模式| B[事件归一化器]
    B -->|seq 编号| C[(Redis Stream 事件日志)]
    B -->|哈希落盘| D[(Postgres Checkpoint)]
    C --> E[SSE 边车服务]
    E -->|心跳 15s| F[网关 Nginx]
    F -->|Last-Event-ID| G[浏览器 UI]
    G -->|断连重连| H[快照接口 /snapshot]
    H --> D
```

---

## 二、LangGraph 状态流与事件协议

### 2.1 多模式流采集方式

LangGraph 的 `graph.astream` 支持同时订阅多种 `stream_mode`，这是做中间态推送最省心的入口。`updates` 适合在节点完成时告诉你哪些 channel 发生了变化，`custom` 允许节点内部通过 `get_stream_writer()` 推送自定义进度，`messages` 则承载 LLM 的逐 token 增量。

实战里我们绝不再把 `values` 当作前端主推送源，因为每一轮节点执行它都会吐出整份全局 State 快照，包含历史消息和中间检索文档，单帧有时高达 12KB，10 个节点连续推下来流量直接翻倍。前端渲染只需要增量，不关心大对象全量序列化。

采集层在每个节点外包一层轻量装饰器，统一记录 `node_started` 和 `node_completed` 的时间戳与 `trace_id`。如果节点内部有外部 API 调用，再额外发 `tool_progress` 心跳，保证 15 秒内必有可见业务事件输出。

```python
# 采集层：合并 LangGraph 多模式流并封装事件信封
async def stream_graph_events(graph, state, config):
    run_id = config["configurable"]["run_id"]
    seq = 0
    async for mode, chunk in graph.astream(
        state, config, stream_mode=["updates", "custom", "messages"]
    ):
        seq += 1
        if mode == "updates":
            node = next(iter(chunk.keys()))
            yield {"seq": seq, "run_id": run_id, "type": "node_done",
                   "node": node, "payload": {"keys": list(chunk[node])}}
        elif mode == "custom":
            seq += 1
            yield {"seq": seq, "run_id": run_id, "type": "tool_progress", **chunk}
```

### 2.2 统一事件信封设计

前后端一旦直接绑定 LangGraph 内部结构，后续升级或换图就会全员改代码。因此我们在中间加了极薄的事件信封，所有帧强制包含五个字段：`run_id`、`thread_id`、`seq`、`type` 和 `ts`。

其中 `seq` 在单次 `run_id` 内严格单调递增，既是 SSE 的 `id:` 字段，也是前端去重的幂等键。同一会话下可能并发跑多个工作流实例，带 `run_id` 就能避免多标签页之间串消息。

节点内部如果调用外部工具，我们用 `get_stream_writer()` 每完成一批子任务就上报一次进度，而不是等工具全跑完才说话。这样界面能看到“已检索 3/5 份文档、正在重排”，用户对长耗时的容忍度明显提高。

```json
{
  "event": "tool_progress",
  "id": "run_8f2c#142",
  "data": {
    "seq": 142,
    "run_id": "run_8f2c",
    "thread_id": "thr_1024",
    "node": "retrieve_contracts",
    "stage": "rerank",
    "done": 3,
    "total": 5,
    "message": "已完成 3/5 份文档重排",
    "ts": 1798421934120
  }
}
```

---

## 三、中间态渲染事件分片与合并

### 3.1 事件分类与节流合并

最初我们把 LangGraph 的 `updates` 与 `messages` 原样推给浏览器，结果在复杂节点里，一个循环一次吐出几十条状态变更，React 组件每收到一条就重渲染整棵消息树，页面肉眼可见卡顿，主线程掉帧到 22fps。

后来我们把事件收敛为四类：`node_start`、`node_done`、`partial_delta` 和 `tool_progress`。对文本 token 使用 80 毫秒时间窗缓冲，或者攒满 32 个字符就立即刷新一次，`requestAnimationFrame` 合并渲染，既保持打字机观感又不会触发高频重排。

对中间状态则采用“状态覆盖而非消息堆砌”的渲染策略：同一节点的多次 `tool_progress` 只更新对应卡片的进度条，不追加新气泡。只有达到终态或带业务语义的里程碑才进入对话时间线。

| stream_mode | 典型帧体积 | 推送时机 | 前端用途 | 是否做主渲染源 |
| --- | --- | --- | --- | --- |
| `updates` | 0.3～2KB | 节点结束时 | 驱动步骤条终态 | 否，转卡片状态 |
| `custom` | 0.2～1KB | 节点内部主动发 | 工具进度与阶段提示 | 否，转进度条 |
| `messages` | 0.05～0.4KB | 每生成 token | 逐字输出与打字机 | 是，节流合并后渲染 |
| `values` | 4～12KB | 每步状态合并 | 调试与最终快照 | 否，仅落检查点 |

### 3.2 SSE 反向代理调优

SSE 在生产环境翻车，八成不是 Python 代码的锅，而是中间网关默认开启响应缓冲与过短读超时。我们的服务跑在 Kubernetes 内网，前面有两层链路：Ingress Nginx 和业务网关，两层都必须显式透传流式响应。

Nginx 侧必须关闭 `proxy_buffering` 和 `gzip`，否则字节流会被攒在缓冲区凑满 4KB 才吐出，原本 50ms 的首字延迟能飙到好几秒。同时把 `proxy_read_timeout` 调到 1800 秒，并把 `X-Accel-Buffering: no` 由后端响应头下发。

客户端还要求禁用连接复用池里的缓冲，并显式允许 `text/event-stream` 不被压缩转换。下面这段就是我们线上收敛后的 Nginx 关键片段，灰度后首字抖动从 2.4 秒降到 110 毫秒。

```nginx
location /api/agent/stream {
    proxy_pass http://agent-sse-upstream;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_set_header Host $host;
    proxy_set_header X-Accel-Buffering no;
    proxy_buffering off;
    proxy_cache off;
    gzip off;
    chunked_transfer_encoding on;
    proxy_read_timeout 1800s;
    proxy_send_timeout 1800s;
    add_header Cache-Control "no-cache, no-transform";
}
```

---

## 四、SSE长连接保活与背压控制

### 4.1 心跳保活与连接排空

即便代理层放宽到 1800 秒，移动网络下的运营商 NAT 网关常在 90 到 120 秒静默回收空闲 TCP 连接。因此服务端必须主动发保活信号，我们约定每 15 秒发一条 SSE 注释帧 `: heartbeat\n\n`，这类帧不会被浏览器派发成业务消息，只用于刷新链路活跃度。

此外，边车进程发布重启时不能直接硬杀连接。我们让边车监听 `SIGTERM` 后进入优雅排空状态，先向所有在线客户端补发一条 `retry: 1200` 提示，再等 3 秒让客户端主动切换节点，随后关闭旧监听句柄。

如果某些内部长节点确实超过 15 秒无法产生业务事件，执行器装饰器会自动派发一条 `node_alive` 事件，同时把当前节点的已耗时和阶段名带上，方便前端展示“正在等待模型响应（已等待 18s）”。

### 4.2 慢消费场景背压取舍

流式系统最怕慢消费者把服务端内存吃满。最初我们用无界 `asyncio.Queue` 写给 SSE 生成器，结果一个用户挂着页面不关、网络又极慢时，单个连接积压了上千条 token 事件，内存涨到 140MB。

后来我们给每个连接分配固定容量为 256 的队列，并给事件分级。可覆盖型中间态（`tool_progress`、`partial_delta`）在队列满 70% 时执行合并折叠，只保留最新进度与合并后的文本；不可丢弃型事件（`node_done`、`checkpoint`、`run_end`）则优先入队或直接走事件日志补拉。

这里有个关键取舍：宁可丢弃旧的 token 片段，让其重连后从 Redis 日志补全，也绝不阻塞 LangGraph 主执行协程。一旦主协程被 `await queue.put()` 卡住，整个图的状态推进都得停摆，这比少几个前端帧严重得多。

我们在线上还给队列加了水位联动策略：当队列占用超过 180 条时，合并器先把待发文本按节点聚合为单条 `partial_delta` 快照，再尝试入队。实测在千兆内网模拟 200KB/s 慢消费时，主执行协程等待耗时稳定在 1 毫秒以内，慢端恢复后靠事件回放片段即可补齐完整输出。

另外，节点级进度卡片往往带有耗时计时器，我们在前端心跳空档期不会伪造进度的百分比，而是只让计时器继续走秒。这样用户既知道后台仍然存活没有卡死，又不会误以为某个工具已经执行完了。

```python
# SSE 端点：15s 心跳保活 + Last-Event-ID 回放
import asyncio
from fastapi.responses import StreamingResponse

async def sse_endpoint(req, run_id: str):
    last = int(req.headers.get("Last-Event-ID") or 0)
    q = asyncio.Queue(maxsize=256)

    async def gen():
        yield "retry: 1500\n\n"
        if last:
            async for f in replay_from_stream(run_id, last):
                yield format_sse(f)
        while not await req.is_disconnected():
            try:
                yield format_sse(await asyncio.wait_for(q.get(), 15.0))
            except asyncio.TimeoutError:
                yield ": heartbeat\n\n"

    hdr = {"X-Accel-Buffering": "no", "Cache-Control": "no-cache"}
    return StreamingResponse(gen(), media_type="text/event-stream", headers=hdr)
```

---

## 五、断连恢复与事件回放机制

### 5.1 事件日志与序号定位

要让断连恢复真正可靠，仅靠在内存里留队列是做不成的。我们引入了轻量事件日志：每条已推送或待推送的业务帧按 `(run_id, seq)` 顺序写入 Redis Stream，同时在 PostgreSQL 建一张元数据表记录 `run_id` 的状态、最后序号和 `thread_id`。

Redis Stream 对每条 run 设置 `MAXLEN ~ 4000` 且过期时间 4 小时，足以覆盖绝大多数任务生命周期，又不会把统计内存无限撑大。真实排查时如果任务超过 4 小时，则直接从检查点恢复并降级为全量快照展示。

数据库表我们只保留关键游标与终态摘要，不存所有中间 token，避免把关系库写爆。这样一来，短断连读 Redis 拿帧，长断连读 PostgreSQL 拿状态快照，两条路径分工很清楚。

```sql
CREATE TABLE lg_runs (
    run_id        VARCHAR(64) PRIMARY KEY,
    thread_id     VARCHAR(64) NOT NULL,
    tenant_id     VARCHAR(32) NOT NULL,
    status        VARCHAR(16) NOT NULL,
    last_seq      BIGINT      NOT NULL DEFAULT 0,
    last_node     VARCHAR(64),
    checkpoint_id VARCHAR(128),
    updated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_lg_runs_thread ON lg_runs(thread_id, updated_at DESC);

CREATE TABLE lg_run_events (
    run_id     VARCHAR(64) NOT NULL,
    seq        BIGINT      NOT NULL,
    event_type VARCHAR(32) NOT NULL,
    payload    JSONB       NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (run_id, seq)
);
```

### 5.2 前端断连续传实现

在浏览器端，我们没有完全依赖 `EventSource` 的自动重连黑盒，而是自己封装了带指数退避的重连控制器。每次收到服务端帧就更新内存中的 `lastSeq`，若服务端下发 `id:` 字段，浏览器原生也会在重连时自动附带 `Last-Event-ID`。

重连时如果距上次断开不足 120 秒，浏览器直接续上 `Last-Event-ID` 请求回放，服务端从 Redis Stream 用 `XRANGE (last_id +` 补齐缺失帧。如果超过 120 秒或用户刷新了整页，则先调用 `/snapshot?run_id=...` 拉取已完成的节点列表，再挂载实时流。

为了防止回放边界重叠导致重复渲染，前端维护了一个 `seenSeq` 的轻量滑动窗口，凡是 `seq <= processedSeq` 的帧一律丢弃。下面这段 Bash 命令是我们在联调阶段验证断点回放最常用的手工探测手段。

```bash
# 首次拉取前 3 帧后主动断连，记录最后一条 id 模拟断线
curl -sN -H "Accept: text/event-stream" \
  "http://127.0.0.1:8080/api/agent/stream?run_id=run_8f2c" | head -n 12

# 携带 Last-Event-ID 重新连接，校验补发序号连续无空洞
curl -sN -H "Accept: text/event-stream" \
  -H "Last-Event-ID: 3" \
  "http://127.0.0.1:8080/api/agent/stream?run_id=run_8f2c"
```

---

## 六、检查点恢复与幂等去重

### 6.1 检查点与事件对齐

如果断连只发生在网络层，事件回放足够。但若边车进程被 OOM 杀死或节点发布重启，LangGraph 主循环本身也要靠检查点接续。我们用 `AsyncPostgresSaver` 按 `thread_id` 保存图状态，并将其 `checkpoint_id` 写回 `lg_runs` 表，实现两套持久化记录的精确对齐。

恢复运行时，执行器先用 `thread_id` 查询 checkpoint 是否存在未完成的 `next` 节点。若存在，只从断点节点继续执行，不再重复调用已完成的检索和抽取节点，单次故障恢复可省下约 65% 的模型 Token 开销。

这里要特别注意事件序号与检查点的边界：一个节点在检查点落盘前可能已经推了若干 `tool_progress`，恢复时必须把 `seq` 从数据库 `last_seq + 1` 延续，而不能重置为 1，否则前端去重窗口会把新事件误判成旧帧。

### 6.2 幂等去重与半成品回收

分布式推送本质是“至少一次投递”，要做到前端看似“精确一次”，只能靠幂等去重。我们的规则是：以 `(run_id, seq)` 作为全局唯一幂等键，客户端对重复帧静默丢弃，服务端对同一 checkpoint 重放也遵循先查 `lg_run_events` 再决定是否重发的逻辑。

对于中断时正在输出了一半文本的节点，我们不在恢复后做文本拼接，而是把该节点此前未完成的草稿气泡标记为 `superseded`，用恢复节点的完整输出替换。相比拼接截断字符串，这种处理不会出现半句话与半句话错位拼接的怪异排版。

| 恢复路径 | 触发条件 | 数据来源 | 耗时参考 | 是否重跑节点 |
| --- | --- | --- | --- | --- |
| 短断连事件回放 | 120 秒内且边车存活 | Redis Stream | 80～250ms | 否 |
| 整页刷新快照+续流 | 用户主动刷新或换标签 | PostgreSQL + Stream | 300～600ms | 否 |
| 检查点断点恢复 | 边车重启或进程崩溃 | LangGraph Checkpoint | 2～6s | 仅未完成节点 |
| 超时降级全量重算 | 检查点损坏或超过 4 小时 | 初始入参重跑 | 35～55s | 是 |

```python
# 基于 thread_id 校验检查点并接续未完成节点
async def resume_or_start(graph, thread_id: str, new_state: dict, config: dict):
    saver = graph.checkpointer
    ckpt = await saver.aget_tuple(config)
    if ckpt is not None:
        pending = ckpt.metadata.get("writes") or {}
        if pending:
            # 存在未落终态的节点，传入 None 让 LangGraph 从断点续跑
            return graph.astream(None, config, stream_mode=["updates", "custom"])
    return graph.astream(new_state, config, stream_mode=["updates", "custom"])
```

---

## 七、可观测指标与压测调优

### 7.1 核心观测指标定义

流式系统上线后如果只看接口 200 率和 CPU，断连抖动根本发现不了。我们盯紧了五组指标：首字延迟 TTFT（p50/p95）、节点间静默时长最大值、SSE 重连率、事件回放命中率以及慢消费丢帧数。

其中“重连率”定义为每分钟新建 SSE 连接中带 `Last-Event-ID` 的比例，一旦超过 8% 就说明代理或网络存在异常；而“回放命中率”衡量断连后从 Redis 补齐成功数除以总重连数，低于 90% 通常意味着 Stream 长度被截断或边车重启过早。

此外，我们在 Grafana 单独加了“孤连接数”面板，统计心跳连续 3 次发送失败但未关闭句柄的会话数。此前一次反向代理变更没通知我们，孤连接半小时内涨到 180 条，这个面板第一时间给出了告警。

### 7.2 压测数据与参数收敛

正式切流前我们用压测工具模拟了 50 路并行 Agent 任务、300 条并发 SSE 长连接，每条任务平均 9 个节点、命中 1.2 次人为断连重连。压测里最容易暴露的两个瓶颈是 Nginx worker 连接数和 Python 事件循环阻塞。

把 SSE 帧格式化移出同步大对象序列化后，单边车实例 CPU 从 78% 降到 34%，单连接常驻内存稳定在 22KB 左右，300 条连接总内存仅 6.6MB。下面是我们最终定稿的部署参数配置，通过环境变量注水给容器和健康检查。

| 参数项 | 初始值 | 压测后定稿 | 取舍理由 |
| --- | --- | --- | --- |
| 心跳间隔 | 30s | 15s | 兼容 90s NAT 回收且额外流量 <3% |
| 队列容量 | 无界 | 256 | 防止慢消费 OOM，满 70% 合并可覆盖帧 |
| 代理读超时 | 60s | 1800s | 覆盖最长合同审查链路并留缓冲 |
| Redis 事件保留 | 500 条 | 4000 条 / 4h | 支撑跨节点断连回放且内存可控 |
| 重连退避 | 固定 1s | 1s→2s→4s 上限 8s | 避免网络闪断时同时惊群打满边车 |

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
ENV SSE_HEARTBEAT_SEC=15 \
    SSE_QUEUE_MAXSIZE=256 \
    REDIS_STREAM_MAXLEN=4000 \
    REDIS_STREAM_TTL=14400 \
    PROXY_READ_TIMEOUT=1800
EXPOSE 8080
HEALTHCHECK --interval=15s --timeout=3s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/healthz', timeout=2)"
CMD ["uvicorn", "app.sse_server:app", "--host", "0.0.0.0", "--port", "8080", "--workers", "2"]
```

---

## 八、六个高频坑与上线前检查清单

### 8.1 六个高频坑复盘

这套链路前后迭代了三个版本，真正让线上告警清零的不是多复杂的框架，而是把下面六个反复踩中的细节逐个补平。每一个坑我们都对应加了自动化回归检查，避免后续改代码时复现。

| 序号 | 高频坑现象 | 根本原因 | 规避方案 |
| --- | --- | --- | --- |
| 1 | 上线首字延迟突增到数秒 | Ingress 默认 `gzip on` 和 `proxy_buffering on` | 流式路由强制关闭压缩与缓冲 |
| 2 | 每步节点间停顿超 60s 被掐断 | 节点无输出且无 SSE 心跳帧 | 服务端 15s 发 `: heartbeat` 保活 |
| 3 | 重连后卡片倒退到进行中 | 快照与 `Last-Event-ID` 回放缺版本比对 | 快照返回 `last_seq`，小于已处理帧忽略 |
| 4 | 长链路恢复后 `seq` 从 1 重算 | 崩溃重启未读取 `lg_runs.last_seq` | 启动恢复时从 `last_seq + 1` 递增 |
| 5 | 页面刷新触发二次扣费与重跑 | 前端未区分“回看历史”与“新建运行” | URL 携带 `run_id`，有值只拉快照续流 |
| 6 | 慢连接拖垮整个边车内存 | 无界队列堆积中间 token 帧 | 固定队列 256，可覆盖帧按水位折叠 |

### 8.2 上线前检查清单

发布窗口前，我们要求值班同学按下面六条逐项打勾，全部通过才允许放开流量开关，避免把原本不该发生的断连事故带给业务方。

- [ ] 网关与 Ingress 两层均关闭 `proxy_buffering`、`gzip`，响应头包含 `X-Accel-Buffering: no`。
- [ ] 后端 SSE 端点空闲 15 秒发出注释心跳帧，并经 `curl -N` 实测连续 5 分钟不断流。
- [ ] LangGraph 四个 `stream_mode` 均已接入封装层，确认 `values` 未直接推给前端。
- [ ] Redis Stream 与 PostgreSQL 检查点的保留时长、最大长度、索引均已验证。
- [ ] 使用 `curl` 携带 `Last-Event-ID` 实测断点续传，确认回放序号严格连续且无重复卡片。
- [ ] 压测模拟 300 并发长连接与 20% 断连重连，确认单连接内存 <30KB、回放命中率 >90%。
