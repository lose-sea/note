# MCP 流式进度通知实战：长耗时工具的 Progress 回调设计

> 去年十一月，数据对账与知识库重建工具接入 MCP 后，上线第三天就被客服群炸了：用户点「生成月度报告」，前端转圈 60 秒报 `504`，连点三次直接引发四份全表扫描把只读库 CPU 打到 98%。
> 根因不是模型慢，而是整条链路缺少进度反馈——网关只看到干等三分钟的 HTTP 连接，前端只能盲猜任务死活。
> 本文复盘我们落地 `notifications/progress` 的完整工程方案，覆盖协议帧、节流背压、取消信号、Nginx 调优与六个高频坑。

## 一、长耗时工具为何总卡死在网关超时

早期落地 MCP 时，大家习惯写同步请求-响应工具：查库、调 API、拼结果，两秒返回。这套模式在天气查询这类快工具上毫无问题。

一旦耗时突破 30 秒甚至达到 3～10 分钟，链路上的超时阀门就会轮流掐断连接。复盘时我画了全链路超时图，最短板竟是入口网关默认的 60 秒读超时。

更糟的是，Agent 循环收到 504 后常把错误当成网络抖动自动重试。原本跑一次的 180 秒导出任务，三分钟内被放大成三次并发重算，演变成数据库雪崩。

### 1.1 无进度反馈引发的雪崩

那次故障里，工具在第 142 秒其实跑完了，文件已写入对象存储。但因中间零字节流经代理，Nginx 在第 60 秒直接断开连接返回 504。

Agent 捕获超时后未做幂等去重就重试，导致二、三次请求并发压入，连接池从 12 个瞬间打满到 64 个上限，正常快查询也被拖垮。

只要工具执行中定期吐出 `notifications/progress`，既能保活连接，又能让前端展示「已完成 48%」，避免用户与 Agent 盲目重试。

### 1.2 轮询方案与流式通知对比

选定原生 Progress 前，我们也对比过自建任务表轮询和独立 WebSocket 通道。以下为预发环境 50 并发模拟的实测对比：

|对比维度|短轮询 task_id|独立 WebSocket|MCP 原生 Progress|
|---|---|---|---|
|协议改造量|拆 submit/poll 双工具|额外维护鉴权与订阅|透传 `_meta.progressToken`|
|状态实时性|取决于间隔（2～5s）|毫秒级推送|节流后 250ms～1s|
|无效请求比|空转请求约 82%|仅心跳保活|无空转，随进度发帧|
|框架兼容性|需改提示词教模型轮询|框架难以原生感知|主流 SDK 原生支持|
|代理穿透|极低，普通短连接|需处理 Upgrade|关缓冲并调大读超时|
|断线恢复|天然重查 DB|需重放游标|配合快照接口兜底|

轮询虽稳，却会迫使模型多消耗 5～15 轮调用上下文，Token 账单涨了一截；独立 WebSocket 又割裂了协议语义。我们最终选定「原生 Progress 为主 + 轻量快照兜底断线」。

### 1.3 本篇方案的适用边界

并非所有慢任务都适合挂长连接等结果。按我们线上的分级标准，5 秒内的快工具直接返回，不启进度回调。

5 秒到 10 分钟、用户就在屏前等待反馈的任务——如 PDF 解析、批量向量化、多表对账、代码扫描——最适合上 `notifications/progress`。

超过 15 分钟的离线任务（全量迁移、微调），仍要求拆成异步提交 + 状态查询 + Webhook 回调，不让前端长连接硬扛半小时抖动。

## 二、MCP 进度通知协议与帧结构拆解

MCP 基于 JSON-RPC 2.0，它对进度通知的设计非常克制：不是服务端想发就发，而是**由调用方按需开启**。只有在 `tools/call` 请求的 `params._meta` 中携带 `progressToken` 时，服务端才允许发送对应的进度通知。

整个交互在同一个会话通道上异步交织，下图展示了我们生产环境里一次带进度上报与用户取消的完整时序：

```mermaid
sequenceDiagram
    participant U as 前端/用户
    participant C as MCP Client
    participant S as MCP Server
    participant W as 后台执行协程
    U->>C: 发起长耗时报告任务
    C->>S: tools/call (_meta.progressToken)
    S->>W: 创建任务并绑定 Reporter
    loop 每完成一个批次且通过节流
        W-->>S: report(current, total, msg)
        S-->>C: notifications/progress
        C-->>U: 刷新进度条与当前阶段
    end
    opt 用户中途点击停止
        U->>C: 请求中断任务
        C-->>S: notifications/cancelled
        S->>W: task.cancel() 清理句柄
    end
    W-->>S: 返回结果摘要或取消态
    S-->>C: JSON-RPC Response (id 对应)
```

看懂这张图就能避开一个常见误解：`notifications/progress` 是**单向通知（Notification）**，它没有 `id` 字段，也不期待对端返回响应。千万不要在服务端 await 对端确认，否则会把传输队列锁死。

### 2.1 进度令牌的透传与隔离

在单客户端直连模式下，SDK 会自动生成一个自增整数或随机字符串作为 `progressToken`。但在多租户网关场景里，多个用户的客户端同时连到同一个服务端进程，裸自增整数 `1`、`2` 极易撞车。

我们的做法是在网关层统一改写或包裹令牌格式：`req_{tenant_id}_{trace_id}_{uuid8}`，同时保留映射表以便回包还原。这样既保证全局唯一，又方便在日志里按 `trace_id` 一把串起所有进度帧。

另外一个硬规则是**单次调用结束后立即注销令牌映射**。我们在早期版本忘了在 `finally` 里清理内存字典，跑了两周后服务常驻内存缓慢爬升了 1.4 GB，直到压测排查对象引用链才抓到这个泄漏点。

### 2.2 通知帧的必填字段约束

下面是标准 `tools/call` 请求与后续 `notifications/progress` 通知的完整帧示例，特意保留了最容易写错的 `_meta` 与 `message` 字段位置：

```json
{
  "jsonrpc": "2.0",
  "id": 42,
  "method": "tools/call",
  "params": {
    "name": "rebuild_kb_index",
    "arguments": { "kb_id": "kb_finance_q4" },
    "_meta": { "progressToken": "req_t08_tr9a2c_4f81d2b0" }
  }
}
{
  "jsonrpc": "2.0",
  "method": "notifications/progress",
  "params": {
    "progressToken": "req_t08_tr9a2c_4f81d2b0",
    "progress": 36,
    "total": 100,
    "message": "正在切片并向量化第 36/100 份文档"
  }
}
```

协议层对每个字段的约束很明确，但工程实现里经常出现类型和语义偏差。我们整理了必须严格校验的字段规范：

|字段路径|类型/必填|协议约束|工程校验规则|
|---|---|---|---|
|`params.progressToken`|str/int 必填|与请求令牌一致|缺失时静默跳过|
|`params.progress`|number 必填|严格单调递增|做 `max(val, last)` 钳位|
|`params.total`|number 可选|已知总量才填|未知省略，禁填假 100|
|`params.message`|string 可选|阶段可读描述|截断 120 字，禁含密钥|
|顶层 `id`|禁止出现|通知无回包|发送层保证不带 id|

尤其注意 `total`：递归遍历未知目录时别硬编 `total: 100`。省略后客户端会切到不确定态动画，远比卡在 99% 半分钟强。

### 2.3 双向通道上的并发语义

在 Streamable HTTP 或 SSE 传输下，一个长耗时工具执行期间，服务端可能同时收到其他短工具的调用。如果进度回调里掺杂了阻塞式 IO（例如同步写数据库或同步调日志接口），就会把整个事件循环堵住。

所以我们在架构上定下铁律：工具内的进度发送函数必须全程 `async`，并且只能做轻量内存判断与非阻塞推送。任何落库审计、指标聚合并入后台队列异步消化，绝不能阻塞主通知路径。

另外，当工具内部开启多协程并发处理 10 个分片时，`progress` 计数器可能出现乱序上报（协程 B 先报 25，协程 A 慢一步报 24）。如果不加锁做单调递增保护，客户端的进度条就会左右横跳，触发部分严格 SDK 直接丢弃告警。

## 三、服务端回调注册与节流背压设计

刚接上 Progress 回调时，我们犯过一个很典型的「老实人错误」：每向量化完一个文本块（chunk）就调一次 `send_progress_notification`。一份 800 页的年报切出 12,400 个块，一次调用就在网络上狂喷 12,400 帧 JSON-RPC 消息。

后果立竿见影：前端浏览器主线程被高频 React 状态刷新直接卡死，MCP 网关 CPU 飙升 3 倍，实际向量化推理时间反而被通信开销拖慢了 28%。解决这个问题的核心武器只有两个：**节流（Throttling）**和**有界背压（Bounded Backpressure）**。

### 3.1 异步工具中的安全上报

为了不让每个业务工具都重复写一堆判空、单调钳位和节流逻辑，我们封装了一个独立的 `ProgressReporter` 类。业务层只需要调 `await reporter.advance(step, message)`，其余细节全部内聚。

```python
import asyncio, time

class ProgressReporter:
    def __init__(self, send, tok, total=None, iv=0.25, delta=0.02):
        self.send, self.tok, self.tot = send, tok, total
        self.iv, self.delta, self.lock = iv, delta, asyncio.Lock()
        self.cur, self.last, self.ts = 0.0, -1.0, 0.0

    async def report(self, val, msg="", force=False):
        if not self.send or not self.tok: return
        async with self.lock:
            self.cur, now = max(self.cur, val), time.monotonic()
            if not force and self.ts > 0:
                if now - self.ts < self.iv: return
                if self.tot and (self.cur - self.last) / self.tot < self.delta: return
            self.last, self.ts = self.cur, now
            await self.send(self.tok, self.cur, self.tot, msg[:120])
```

三个关键细节：`time.monotonic()` 防 NTP 校时回拨；`asyncio.Lock()` 保证并发单调递增；`force=True` 留给起止边界帧。

### 3.2 时间与比例双维度节流

单独按时间节流，慢任务会连吐相同数字；单独按比例节流，超长任务可能 20 秒无帧触发断连。我们用 12,400 块年报索引任务实测了四组配置：

|节流配置|总帧数|缩减率|网关 CPU|前端渲染|保活安全|
|---|---|---|---|---|---|
|无节流（每块发）|12,400|0%|+41%|掉帧 11fps|安全但过载|
|仅间隔 100ms|1,680|86.5%|+12%|轻微抖动|安全|
|250ms+2% 双阈值|49～680|94.5%+|+2.1%|流畅 60fps|配 15s 保活|
|仅间隔 1000ms|172|98.6%|+1.3%|阶梯感强|安全|

生产环境锁定 `min_iv=0.25s`、`min_delta=0.02`，静默超 `15s` 强制发保活进度，帧量砍掉 94% 以上且不触发 60 秒断连。

### 3.3 慢消费场景下的有界丢弃

办公室弱网下 SSE 缓冲易积压，主协程直接 `await` 发送曾把批量任务拖慢 4 倍。正确做法是加 `maxsize=32` 的队列，中间帧只留最新值（coalescing）。进度本就是可覆盖快照，丢掉 34% 直接推 36% 语义零损失。

```python
async def rebuild_kb_index(ctx, kb_id: str) -> dict:
    meta = getattr(ctx.request_context, "meta", None)
    token = getattr(meta, "progressToken", None) if meta else None
    docs = await load_pending_docs(kb_id)
    rep = ProgressReporter(ctx.session.send_progress_notification, token, len(docs))
    await rep.report(0, f"待处理 {len(docs)} 份文档", force=True)
    done = 0
    try:
        for i, doc in enumerate(docs, 1):
            await embed_and_upsert(doc)
            done = i
            await rep.report(i, f"进度 {i}/{len(docs)}: {doc.title[:16]}")
    except asyncio.CancelledError:
        await save_checkpoint(kb_id, done)
        raise
    await rep.report(len(docs), "索引完成", force=True)
    return {"kb_id": kb_id, "indexed": done}
```

这里顺带提醒：捕获 `asyncio.CancelledError` 做完检查点清理后，**一定要重新 `raise`**。吞掉取消异常会导致服务端任务永远挂起、客户端却以为已经成功中止。

## 四、客户端接收渲染与断线续传策略

服务端把帧发得很优雅，如果客户端接不住，用户体验照样拉胯。我们在接入多个桌面端与 Web 端 MCP Host 时，发现前端最容易出问题的三处分别是：进度回退闪烁、用户点取消后后端还在空跑、以及 Wi-Fi 切换后进度归零。

### 4.1 进度条单调递增与抖动处理

不同 MCP 服务实现质量参差不齐，有的第三方工具会在重试分片时把 `progress` 从 60 倒退到 40，有的工具干脆省略 `total`。客户端渲染层必须自己做一层防御性归一处理，不能完全信任远端数字。

我们还给前端加了指数平滑的 ETA（预计剩余时间）估算器，避免刚开始 2 秒钟因为加载配置慢，屏幕上闪出「预计剩余 4 小时 12 分」这种吓人的提示。一般等已执行满 5 秒且完成比例达到 5% 后，再显示 ETA。

```python
import time

class ClientProgressState:
    def __init__(self, alpha=0.25):
        self.t0, self.r, self.rate, self.a, self.msg = time.monotonic(), 0.0, None, alpha, "准备中"

    def update(self, prog, total, msg=""):
        if msg: self.msg = msg
        if not total or total <= 0:
            return {"pct": None, "eta": None, "msg": self.msg}
        self.r = max(self.r, min(max(prog / total, 0.0), 1.0))
        dt = max(time.monotonic() - self.t0, 1e-3)
        inst = self.r / dt
        self.rate = inst if self.rate is None else self.a * inst + (1 - self.a) * self.rate
        eta = int((1 - self.r) / self.rate) if dt >= 5 and self.r >= 0.05 and self.rate > 1e-5 else None
        return {"pct": round(self.r * 100, 1), "eta": eta, "msg": self.msg}
```

即使远端动态追加任务导致 `progress > total`，`min(..., 1.0)` 也会把百分比夹在 100% 内，杜绝「112%」这类缺陷。

### 4.2 取消信号与协作式中断

长耗时任务如果不能取消，用户点错参数就只能干等三分钟甚至重启页面。MCP 规范提供了 `notifications/cancelled`，客户端在用户点「停止」时发一条带 `requestId` 和 `reason` 的通知即可。

但工程上必须配合**协作式取消**。如果工具里调的是阻塞式 CPU 计算或没有传入 cancellation token 的第三方 SDK，就算服务端收到了 cancelled 通知，底层任务依然会继续烧 GPU 直到跑完。

我们的规范是：每处理完一个批次或调用一次外部 HTTP 前，必须有 `await` 让出事件循环并检查取消态；对子进程或数据库大查询，则把 `request_id` 关联到 PostgreSQL 的 `pg_backend_pid` 或任务句柄，触发取消时同步执行中断清理。

### 4.3 断线重连后的快照补偿

移动端或公司 VPN 偶发闪断 3 秒很常见。MCP 当前的进度通知本身是无状态流，断线期间发出的帧不会自动重放，因此重连后界面会短暂停在旧百分比。

我们的兜底策略很简单：每次工具启动时在 Redis 里写入一条带 30 分钟 TTL 的轻量进度快照（Key 为 `mcp:prog:{token}`，节流每 2 秒异步刷新一次）。客户端重连成功后，先调一次只读的内部状态端点拉回当前最新快照，再继续接听流式通知。

这样既没有引入沉重的状态机，又把「网络闪断导致前端以为任务失败」的客诉率从每月 19 起降到了 0 起。

## 五、传输层选型对比与反向代理调优

很多团队在本地跑 `stdio` 模式调试一切正常，结果一部署到 K8s 和 Nginx 后面，进度通知就彻底消失——直到任务结束那一刻，几十帧进度瞬间像瀑布一样一块涌到前端。这是最经典的缓冲吞流问题。

### 5.1 三种传输方式实测对比

MCP 演进至今有三种主流传输形态。我们在同一台压测机上跑 100 并发长耗时任务（单任务 60 秒、每 0.5 秒上报一次），整理出如下选型对比：

|对比维度|stdio 本地进程|Legacy HTTP+SSE|Streamable HTTP|
|---|---|---|---|
|部署形态|桌面/CLI 本地工具|早期单节点服务|生产多节点/网关|
|连接复用|标准管道|双端点（GET+POST）|单端点按需升级|
|首帧延迟|< 2ms|18～45ms|12～30ms|
|粘性会话|无|强依赖 sticky|配快照可弱化|
|代理踩坑|无|高（易被缓冲）|中（须透传头）|
|推荐度|本地首选|仅兼容老客户端|线上首选|

生产环境只要涉及多副本部署，我们现在一律上 Streamable HTTP。它不仅把连接数减半，而且避免了 Legacy SSE 模式下「POST 请求落到 Pod B、GET 流却连在 Pod A」的跨节点路由难题。

### 5.2 Nginx 缓冲与心跳配置

无论是 Legacy SSE 还是 Streamable HTTP 的流式响应，只要前面挂了 Nginx、APISIX 或云厂商 ALB，都必须显式关闭响应缓冲。下面这段是我们线上验证通过的 Nginx location 配置：

```nginx
location /mcp/ {
    proxy_pass http://mcp_backend;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

    proxy_buffering off;
    proxy_cache off;
    chunked_transfer_encoding on;
    add_header X-Accel-Buffering no;

    proxy_connect_timeout 10s;
    proxy_send_timeout 600s;
    proxy_read_timeout 600s;
}
```

这里有两个容易漏掉的细节：第一，`proxy_set_header Connection ""` 配合 `HTTP/1.1` 才能维持长连接；第二，如果外层还有一层 Ingress Controller 或 CDN（如 Cloudflare），必须同步检查它们的独立缓冲和 `proxy_read_timeout`，只改业务 Nginx 往往白忙活。

### 5.3 网关超时与保活参数取舍

调大 `proxy_read_timeout` 到 600 秒并不是万能药。某些企业防火墙或 NAT 网关只要发现 TCP 连接超过 60 秒没有任何字节流动，就会静默丢弃连接表项，连 RST 包都不会发。

所以我们坚持「两头同时收口」：一边把网关读超时设为工具最长允许耗时加上 60 秒缓冲（我们统一设 `600s`），另一边要求服务端在无真实进度变化时，每 **15 秒**发出一条带当前阶段的保活进度帧或 SSE 注释心跳（`: keep-alive\n\n`）。

实测下来，15 秒心跳在公司 VPN、移动端 4G/5G 切换以及阿里云 SLB 上都能稳定穿过空闲回收窗口，而增加的带宽几乎可以忽略不计（每连接每分钟仅约 80 字节）。

## 六、生产级观测指标与异常降级方案

进度回调上线后，最怕它变成「默默坏掉却没人发现」的黑盒。比如某个版本升级 SDK 后，`_meta.progressToken` 没透传下去，接口照样返回 200，只是用户端又回到了干等转圈的状态。

### 6.1 核心监控指标与告警阈值

我们在服务端埋了 5 个核心指标，通过 Prometheus 采集并接入飞书值班告警群：

|指标名|口径|基线|告警阈值|排查方向|
|---|---|---|---|---|
|`mcp_progress_frames_total`|单次发送帧数|15～400|>2000 帧|节流失效/死循环|
|`mcp_progress_token_missing_rate`|无令牌占比|<5%|>20% 持续 10m|漏传 `_meta`|
|`mcp_progress_first_frame_ms`|首帧 P95|<800ms|>5000ms|初始化阻塞未报 0%|
|`mcp_progress_drop_total`|队列丢弃数|偶发|>30%|弱网慢消费|
|`mcp_tool_cancel_cleanup_fail`|取消清理超时|0|>=1 告警|句柄泄漏/吞异常|

下面是对应的配置片段，把超时的分层预算与告警规则写进声明式 YAML 里，避免口头约定随人员更迭丢失：

```yaml
mcp_progress:
  enabled: true
  throttle_min_interval_sec: 0.25
  throttle_min_pct_delta: 0.02
  keepalive_interval_sec: 15
  queue_maxsize: 32
  snapshot_ttl_sec: 1800
  max_tool_duration_sec: 540
alerts:
  - alert: McpProgressTokenMissingHigh
    expr: rate(mcp_tool_long_no_token_total[10m]) / rate(mcp_tool_long_total[10m]) > 0.2
    for: 10m
    labels: { severity: warning }
    annotations: { summary: "长耗时 MCP 工具缺少 progressToken 占比超 20%" }
```

### 6.2 无令牌调用的优雅降级

不要假设所有调用方都会传 `progressToken`。一些轻量测试脚本、旧版 CLI 或第三方 Agent 可能压根不认识进度扩展，直接发起裸 `tools/call`。

如果代码里强断言 `assert token is not None`，就会把正常业务请求打成 500。我们的做法是 `ProgressReporter` 在 `token` 为空时直接进入 no-op 模式，工具正常跑完返回最终结果，同时在 `mcp_progress_token_missing_rate` 里打点留痕。

对于耗时确实超过 60 秒且未携带令牌的请求，我们在服务端日志打 `WARN` 并返回 `X-MCP-Async-Recommended: true` 响应头，提醒接入方升级客户端 SDK。

### 6.3 审计落库与事后排障

线上排查「为什么这个用户的任务卡在 73% 不动了」，靠 grep 散落几百行的容器日志太低效。我们专门建了一张极简的调用审计表，只在任务结束或取消时异步写入一行聚合摘要（绝不把每一帧进度都写进关系库）：

```sql
CREATE TABLE mcp_tool_run_audit (
    id BIGSERIAL PRIMARY KEY,
    trace_id VARCHAR(64) NOT NULL,
    tool_name VARCHAR(64) NOT NULL,
    progress_token VARCHAR(96),
    frames_sent INT NOT NULL DEFAULT 0,
    frames_dropped INT NOT NULL DEFAULT 0,
    final_progress NUMERIC(10, 2),
    total_target NUMERIC(10, 2),
    duration_ms INT NOT NULL,
    status VARCHAR(24) NOT NULL,
    cancel_reason VARCHAR(128),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_mcp_audit_tool_time ON mcp_tool_run_audit (tool_name, created_at DESC);
```

顺便用一段 `bash` 冒烟脚本放在 CI/CD 流水线末尾，每次发布网关后实测一次真实 SSE 流是否能按时间逐帧到达，而不是等用户反馈进度条「一次跳满」才发现缓冲配置被人回滚了：

```bash
#!/usr/bin/env bash
set -euo pipefail
URL="${1:-https://mcp.internal/mcp/stream}"
curl -N -sS --max-time 30 \
  -H "Accept: text/event-stream" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"demo_slow_echo","arguments":{"steps":4},"_meta":{"progressToken":"smoke_001"}}}' \
  "$URL" | while IFS= read -r line; do
    printf "[%s] %s\n" "$(date +%H:%M:%S.%3N)" "$line"
  done
```

验收看什么？就看输出的毫秒时间戳是不是间隔约 1 秒均匀蹦出来。如果 4 帧全部挤在同一毫秒打印，百分之百是中间哪层代理又把流式响应给缓冲掉了。

## 七、线上常见的六个高频坑与复盘

这半年我们前后给 14 个长耗时工具接入了 Progress 回调，踩过的坑大多不是高深理论问题，而是协议细节与基础设施默认值咬合不良。下面是血泪浓缩的六个高频坑：

|编号|高频坑现象|真实根因|修复方案|
|---|---|---|---|
|坑 1|上线后进度最后 1 秒全涌出|Nginx/WAF 开启缓冲攒包|关缓冲加 `X-Accel-Buffering: no`|
|坑 2|网关 CPU 翻三倍且前端卡死|无节流上报狂喷 1.2 万帧|250ms+2% 节流，帧降 94%+|
|坑 3|进度条左右横跳、偶发丢帧|多协程无锁导致非单调|加锁与 `max(cur, val)` 钳位|
|坑 4|常驻内存两周缓涨 1.4 GB|令牌字典未在 finally 回收|统一清理并设 TTL 兜底|
|坑 5|504 后重算打爆数据库|缺保活 + Agent 无幂等重试|15s 心跳 + 业务键幂等锁|
|坑 6|点停止后后台仍跑 5 分钟|吞 `CancelledError` 或阻塞|协作检查点，清理后 `raise`|

## 八、上线前检查清单与灰度验收标准

|序号|检查项|推荐阈值/标准|校验方式|
|---|---|---|---|
|1|耗时分级|>15min 拆异步提交+查询|方案评审|
|2|令牌兼容|多租户唯一，无令牌降级|单测+抓包|
|3|双维节流|`min_iv>=0.25s`, `delta>=0.02`|压测看指标|
|4|首帧保活|首帧 <800ms，静默 15s 心跳|`curl -N`|
|5|无缓冲|全链路关缓冲，超时 600s|逐跳冒烟|
|6|单调边界|并发不回退，完成态 100%|并发断言|
|7|取消回收|3s 内停任务清字典存断点|取消演练|
|8|监控告警|5 项指标与告警通道打通|面板截图|

灰度按 10% → 50% → 100% 三档推进，每档至少观察一个早高峰（9:30～11:30）。首帧 P95 <800ms、帧数稳定、断线客诉归零即可放量。

建议先挑一个 60～180 秒的报表或检索工具试点，跑通进度 + 取消 + 代理穿透闭环，后续其余工具复用同一个 `ProgressReporter` 即可快速接入。
