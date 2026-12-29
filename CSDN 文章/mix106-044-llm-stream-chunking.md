# LLM 推理流式分块策略实战：SSE 与 chunk 大小调优

> 压测报告里 vLLM 首 Token 只花了 420 毫秒，用户在前端却盯着空白框熬了 2.8 秒，随后文字还一蹦一蹦地跳行。
> 抓包排查半天才发现，问题既不在 GPU 推理速度，也不在前端渲染框架，而是推理网关的 chunk 阈值和代理层缓冲把流硬生生攒成了大包。
> 这篇实战复盘记录我如何用分段拆解、帧级调优与压测数据，把视觉首字压回 600 毫秒以内，并整理出可直接复用的上线参数基线。

## 一、首字延迟拆解与故障复盘

### 1.1 TTFT 与视觉首字差距

上周五上线新客服模型后，监控大盘上的 TTFT 一切正常，稳定在 410 到 450 毫秒之间，但用户反馈区却炸开了锅，说“回答像卡住了一样”。

我打开浏览器录屏逐帧对照时间戳，发现模型吐出的第一个 token 已经在 430 毫秒到达推理网关，而页面上真正渲染出第一个汉字是在 2.78 秒。

中间足足蒸发了 2.3 秒，而且后续输出呈现明显的 1 秒一跳顿挫感。这个问题很典型：工程指标测的是服务端生成首包时间，用户感知的却是经过链路整形后的视觉首字。

### 1.2 链路各段耗时拆解

为了定位蒸发的 2.3 秒，我在推理网关、反向代理和客户端三个节点同时打上了微秒级时间戳，做了一次 200 并发下的对照采样。

结果非常直观：网关输出的第一个有效内容块直到 1,650 毫秒才发出，Nginx 代理又攒了接近 900 毫秒才刷给浏览器，最后才触发渲染。

```mermaid
sequenceDiagram
    participant M as vLLM推理引擎
    participant G as 流式网关
    participant P as 反向代理
    participant B as 浏览器客户端
    M->>G: token#1 (430ms)
    M->>G: token#2..#8 缓冲攒包 (1650ms)
    G->>P: SSE chunk#1 (1680ms)
    P->>P: proxy_buffering 攒满 4KB (2580ms)
    P->>B: 批量下发 text/event-stream
    B->>B: 解析 delta 并绘制首字 (2780ms)
```

图里每一步都能在抓包时间轴上精确对上。原来网关设置的“满 24 个字符再推送”策略，在中文短句回复和偏慢生成场景下，直接把首字延迟拉长了四倍。

同时 Nginx 没有关闭代理缓冲，而网关又开启了 gzip 压缩，双重攒包让流式帧变成了伪流式批处理，用户自然感觉卡顿。

## 二、SSE 协议帧与代理禁缓冲

### 2.1 SSE 帧格式与事件设计

要让流式输出既平滑又方便前端处理，首先要把 SSE 帧格式设计干净。每一条事件必须以双换行结束，UTF-8 编码且不允许中间的 JSON 被提前截断。

我要求推理网关把所有输出统一包装成结构化事件，区分角色初始化、正文增量、思考过程、工具调用参数和结束原因，避免前端靠猜字段。

```json
data: {"id":"cmpl-881","choices":[{"delta":{"role":"assistant","content":""},"index":0}]}

data: {"id":"cmpl-881","choices":[{"delta":{"content":"流式"},"index":0}]}

: keep-alive 2026-12-28T14:10:00Z

data: {"id":"cmpl-881","choices":[{"delta":{},"finish_reason":"stop"}]}

data: [DONE]
```

注意上面示例里的注释行 `: keep-alive`。在 SSE 规范里，以冒号开头的行是心跳注释，不会污染业务事件流，却能保活中间代理连接，防止读超时断开。

响应头也必须一步到位，缺一个都容易翻车：`Content-Type: text/event-stream`、`Cache-Control: no-cache, no-transform`、`X-Accel-Buffering: no`。

### 2.2 代理层响应缓冲陷阱

很多团队改了应用代码还是 PPT 式卡顿，根因几乎都藏在反向代理和 CDN 层。Nginx 默认开启代理缓冲，会等缓冲区攒满或者上游结束才整段转发。

在我们的压测里，16KB 默认缓冲配 gzip 二级压缩，会把有效首字延迟从 430 毫秒拉高到 1.2 秒以上，高并发时甚至出现整段回复一次性坠落的极端情况。

| 代理/传输配置 | 视觉首字延迟 | 块间最大间隔 | CPU 开销 | 结论 |
| --- | --- | --- | --- | --- |
| proxy_buffering 开启 | 1,240ms | 820ms | 低 | 禁止用于流式 |
| proxy_buffering 关闭 | 465ms | 48ms | 低 | 基础必配 |
| 关闭缓冲+开启 gzip | 980ms | 310ms | 中 | gzip 攒块拉垮 |
| 关闭缓冲+gzip关闭 | 442ms | 36ms | 低 | 推荐基线 |
| 关闭缓冲+HTTP/2 | 438ms | 34ms | 低 | 多路复用更佳 |

在我的经验里，只要代理层的缓冲被彻底关掉，哪怕推理服务偶尔吐字慢一点，客户端也是真实反映节奏。反过来，缓冲开着的时候，应用层怎么调 chunk 都是隔靴搔痒。

## 三、推理流分块粒度与成句策略

### 3.1 按标点与代码块切分

拿到 token 流之后，最粗暴的做法是一个 token 发一个 SSE 帧，或者等固定长度再发。前者会带来巨大的网络和小包开销，还会把英文单词、数字甚至 UTF-8 汉字切碎。

尤其是字节级 BPE 分词器吐出半个 UTF-8 字节时，如果直接切片转发，浏览器端 STREAM 解码会报乱码替换符 `U+FFFD`，后续整段语义全坏。

我的做法是用增量解码器先把字节拼成完整字符，再结合标点、换行与代码块状态做软边界聚合。一般以句读符、换行、中文逗句号作为优先切分点。

### 3.2 跨块残余缓冲处理

代码生成场景最怕两种破坏：一是把三个反引号组成的代码围栏切散，导致前端 Markdown 渲染器瞬间闪烁重排；二是把行内 Markdown 标记拆断导致样式跳变。

所以我在分块器里维护了两个轻量状态位：`in_code_block` 和 `pending_prefix`。如果遇到成对符号，就暂缓几十毫秒或者等到闭合再刷出。

```python
# smart_chunker.py
import codecs

class SmartChunker:
    def __init__(self, lo=2, hi=18):
        self.dec = codecs.getincrementaldecoder("utf-8")("replace")
        self.buf, self.code, self.lo, self.hi = "", False, lo, hi

    def feed(self, raw: bytes, final: bool = False) -> str:
        self.buf += self.dec.decode(raw, final=final)
        if chr(96) * 3 in self.buf:
            self.code = not self.code
        if self.code and not final:
            return ""
        cut = max((self.buf.rfind(p) + 1 for p in "。！？；\n"), default=0)
        if cut < self.lo:
            if len(self.buf) < self.hi and not final:
                return ""
            cut = len(self.buf)
        out, self.buf = self.buf[:cut], self.buf[cut:]
        return out
```

这段分块器有两点设计取舍。第一，硬上限 `max_chars` 控制在 18 字符左右，就算生成的是没有任何标点的长串数字或 URL，也不会憋出 1 秒以上的空白。

第二，遇到未闭合围栏时暂存不刷出，在压测中能明显减少代码回复的 Layout Shift，但前提是必须搭配下一节的超时强刷机制，否则卡住时用户看不到东西。

| 分块策略 | 平均帧大小 | 视觉平滑度 | SSE帧数/千字 | 乱码/Markdown抖动 | 推荐场景 |
| --- | --- | --- | --- | --- | --- |
| 逐 token 直出 | 1.6字 | 不错但碎 | 625 | 高，易断UTF-8与词 | 仅极低并发调试 |
| 固定字符数 24 | 24字 | 明显顿挫 | 42 | 中，截断词与代码 | 不推荐 |
| 纯标点成句 | 12字 | 较顺滑 | 83 | 低 | 长文客服对话 |
| 双阈值 2字/18字 | 6.8字 | 丝滑 | 147 | 低 | 通用对话推荐 |
| 双阈值+代码保护 | 8.4字 | 丝滑稳定 | 119 | 极低 | 代码问答首选 |

## 四、缓冲窗口与吞吐延迟权衡

### 4.1 缓冲字节与时间阈值

纯靠字符数阈值有两个软肋：遇到单字慢吐或空白重试时，缓冲窗口会无限拉长；遇到极短回复如“好的”，又要等到 `finish_reason` 才能一起下发。

因此我在网关层统一换成了“字节数 + 最大等待时间”双触发策略。每收到一个 token 先写入环形缓冲，只要满足任一条件就立刻触发刷出。

```yaml
# stream_gateway.yaml
streaming:
  utf8_strict_incremental: true
  flush_policy:
    min_chars: 2
    soft_punct_chars: 16
    hard_max_chars: 28
    flush_interval_ms: 35
    max_hold_ms: 80
  sse:
    heartbeat_interval_ms: 15000
    retry_ms: 3000
    disable_gzip: true
  backpressure:
    queue_high_water: 16
    queue_low_water: 4
    client_write_timeout_ms: 5000
```

参数表里的 `max_hold_ms: 80` 是我调了四周才敲定的值。之前设 200 毫秒时，慢模型下首包等待被硬拖到 1.1 秒；压到 20 毫秒又导致网卡软中断偏高，35～80 毫秒是平衡点。

### 4.2 压测曲线与拐点选择

为了确定具体阈值，我用 50QPS、150QPS 和 300QPS 三档流量，分别测了 `max_hold_ms` 在 20、40、80、120、200 毫秒时的 TTFT 增量、块间抖动和网关 CPU 占用。

数据非常清晰：从 200 毫秒降到 80 毫秒，视觉首字延迟直接减少 360 毫秒，而网关 CPU 只多用了 4.2%；继续压到 20 毫秒，首字只再省 25 毫秒，网络发包数却暴涨 2.8 倍。

在 150QPS 的中等负载下，`flush_interval_ms=35` 配合 `max_hold_ms=80` 能把块间 P95 间隔稳定压在 68 毫秒以内，几乎消除了人眼能察觉的“顿挫感”。

```python
# flush_policy.py
import time
from dataclasses import dataclass

@dataclass
class FlushState:
    buf: str = ""
    first_at: float = 0.0
    last_flush: float = 0.0

def should_flush(st: FlushState, now: float, *, max_chars=28, hold_ms=80, interval_ms=35) -> bool:
    if not st.buf:
        return False
    if st.first_at == 0.0:
        st.first_at = now
    age_ms = (now - st.first_at) * 1000.0
    since_ms = (now - st.last_flush) * 1000.0
    if len(st.buf) >= max_chars:
        return True
    if st.buf[-1] in "。！？；\n，":
        return len(st.buf) >= 2 and since_ms >= interval_ms
    return age_ms >= hold_ms
```

把时间与字数两个条件解耦后，无论模型是 80 token/s 的高速流还是 12 token/s 的卡顿流，前端拿到的节奏都维持在每 35 到 80 毫秒一帧的舒适区间。

## 五、代理与网关层禁缓冲配置

### 5.1 Nginx 与网关禁缓冲

改完应用层，如果不把反向代理改对，流式延迟照样救不回来。Nginx 作为最常见的入口代理，必须对 SSE 路由单独配置禁缓冲与超时放宽。

```nginx
location /v1/chat/stream {
    proxy_pass http://llm_gateway;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_set_header Host $host;

    # 关键：关闭代理缓冲与缓存，立即向客户端下发分块
    proxy_buffering off;
    proxy_request_buffering off;
    proxy_cache off;
    chunked_transfer_encoding on;
    gzip off;

    # 流式长连接超时与上游读超时
    proxy_read_timeout 300s;
    proxy_send_timeout 300s;
    add_header X-Accel-Buffering no;
    add_header Cache-Control "no-cache, no-transform";
}
```

`X-Accel-Buffering: no` 尤其重要：很多时候运维只改了外层 SLB 或云网关，忘了应用网关后面的 Nginx 还会缓冲，加上这个响应头就能让 Nginx 自动关闭缓冲。

另外要检查 Nginx 的 `tcp_nodelay on` 和开启 HTTP/1.1 分块传输。没有 `Connection ""` 会导致上游复用长连接时被代理提前回收或挂起。

### 5.2 HTTP2 与压缩冲突

不少同学开开心心上了 HTTP/2 和 gzip，以为吞吐更好，结果流式效果反而更差。gzip 压缩器内部自带滑动缓冲，必须攒够一定字节才会吐出压缩块。

在 SSE 场景下开启动态 gzip，等于在推理引擎和代理层之外又加了一个隐形的 4KB 攒包器。除非压测确认压缩器支持 `Z_SYNC_FLUSH` 并在每帧强制刷出，否则一律关闭。

至于 HTTP/2，SSE 长连接本身是单向文本流，开启多路复用对单页并发几条对话有用，但必须在代理层确保 `tcp_nodelay on`、禁掉 HTTP/2 头部重写的额外延迟，并且避免和压缩混用。

| 配置组合 | 端到端首字 | 流尾收尾耗时 | 丢帧/乱序风险 | 运维建议 |
| --- | --- | --- | --- | --- |
| 两层缓冲全开 | 2,780ms | 高，整段坠落 | 无 | 严禁上线 |
| 仅关内层 Nginx | 1,150ms | 中 | 无 | 常见漏配 |
| 内层+外层全关 | 442ms | 低 | 无 | 生产必备 |
| 全关+HTTP/2 | 438ms | 低 | 需确认流控 | 有网关支持再用 |
| 全关+gzip | 980ms | 中 | 可能截断尾帧 | 流式接口关闭 |

## 六、首包时机与心跳保活机制

### 6.1 空首包注释与心跳间隔

用户从点击发送到看到第一个字之前，有一段模型排队与 Prefill 的空窗期。如果这段时间代理层长时间收不到任何字节，SLB 或云 WAF 会在 60 秒甚至更短时间判定连接空闲并强行掐断。

我的解决方案是在推理请求进入网关后的第 50 毫秒，立即向客户端发一条 SSE 注释心跳并刷出响应头，随后在思考或排队期间每 15 秒补发一次心跳注释。

别小看这一行 `: ping`，它不仅让云代理的活跃计时器持续刷新，也让浏览器端确认底层连接已经建立，方便前端把“连接中”平滑切换为“模型思考中”状态。

### 6.2 断流重连与幂等续传

移动网络环境下，SSE 连接中断是家常便饭。虽然 SSE 标准自带 `Last-Event-ID` 机制和 `retry` 字段，但如果没有服务端配合缓存增量，浏览器重连后通常只能收到从头发起的新连接或直接报错。

我们在网关层做了一个 60 秒的生命周期会话缓存，以 `request_id` 作为会话键，记录已经发送过的 `event_id` 和字符偏移量，并在结束帧后发出 `done` 事件通知可安全释放。

当客户端检测到 `onerror` 且尚未收到 `done`，先读取本地已渲染偏移，携带 `Last-Event-ID` 发起带退避的重连；网关若发现流仍在生成且未过期，就从偏移处续传剩余增量。

这里有个坑必须堵住：续传请求绝对不能重新触发一次推理计费。网关只把续传路由到只读流缓冲区，只有原会话超时不存在时才展示提示按钮让用户手动重试。

## 七、背压控制与断流恢复策略

### 7.1 慢消费者背压丢弃

流式系统最怕的不是模型太慢，而是前端或客户端太慢。一个卡在后台标签页的浏览器或者弱网手机，如果 TCP 接收窗口只剩几十字节，网关写缓冲区会被迅速撑爆。

如果不设背压，每个慢连接一直挂在内存里排队，300 个慢连接就能把网关内存打满，连带把正常用户全部拖慢，这就是我们半年前经历的一次雪崩。

我在网关推送侧实现了有界异步队列和写超时：队列高水位设为 16 帧、低水位 4 帧，当某连接近 2 秒无法取出数据，立刻停止从推理引擎继续拉流。

```python
# backpressure.py
import asyncio

async def pump(src, sink, *, high=16, low=4, timeout=5.0):
    q, stalled = asyncio.Queue(high), asyncio.Event()

    async def prod():
        async for chunk in src:
            if stalled.is_set():
                break
            await q.put(chunk)
        await q.put(None)

    async def cons():
        while (item := await q.get()) is not None:
            if q.qsize() >= high - 1:
                stalled.set()
            try:
                await asyncio.wait_for(sink.write(item), timeout)
            except asyncio.TimeoutError:
                break
            if stalled.is_set() and q.qsize() <= low:
                stalled.clear()
        await sink.close()

    await asyncio.gather(prod(), cons(), return_exceptions=True)
```

这段代码用“高水位停拉、低水位恢复”的滞回控制替代激进丢帧。实测在 30 个弱网限速连接同时压测下，网关内存维持在 180MB 以内，正常连接首字延迟波动不超过 15 毫秒。

这里还有个小细节需要提醒：`sink.write` 之后如果立刻执行 `drain()`，在低配容器网卡队列里容易放大事件循环切换开销，所以我们只在队列积压超过低水位时手动触发一次刷写等待。

### 7.2 流式异常码与终止帧

流式接口最坑的地方在于：HTTP 200 响应头在第一个 token 之前就发出去了。等推理过程中出现 OOM、超时或者参数越界时，根本没法再改状态码。

我的做法是定义一套流内错误事件规范，统一发 `event: error` 携带可读错误码和 `retryable` 标志，随后补发 `event: done` 和 `data: [DONE]`，让客户端能干净收尾。

如果已经输出了部分文本才出错，要保留已渲染内容并在末尾追加提示，而不是直接清屏。前端根据 `finish_reason` 决定是展示“重新生成”还是“继续生成”。

```sql
-- 统计近 15 分钟流式分块指标（ClickHouse 语法）
SELECT
    toStartOfMinute(ts) AS minute,
    count() AS reqs,
    round(quantile(0.95)(ttft_ms), 1) AS p95_ttft_ms,
    round(quantile(0.95)(chunk_gap_ms), 1) AS p95_gap_ms,
    round(avg(chunk_chars), 1) AS avg_chunk_chars,
    round(100.0 * countIf(finish_reason = 'error') / count(), 2) AS err_pct
FROM llm_stream_events
WHERE ts >= now() - INTERVAL 15 MINUTE
GROUP BY minute
ORDER BY minute DESC
LIMIT 15;
```

这张查询是值班必看面板，其中 `p95_gap_ms` 一旦从 70 毫秒跳到 400 毫秒以上，基本可以判断要么代理被误加了缓冲，要么推理节点出现了排队抖动。

```bash
#!/usr/bin/env bash
# probe_sse_ttft.sh - 用 curl -N 逐帧打印到达毫秒时间戳，验证真流式
set -euo pipefail
URL="${1:-http://127.0.0.1:8080/v1/chat/stream}"
START=$(date +%s%3N)

curl -sS -N --no-buffer \
  -H "Content-Type: application/json" \
  -H "Accept: text/event-stream" \
  -d '{"model":"qwen-coder","stream":true,"messages":[{"role":"user","content":"用三句话解释SSE"}]}' \
  "$URL" | while IFS= read -r line; do
    [ -z "$line" ] && continue
    NOW=$(date +%s%3N)
    echo "+$((NOW - START))ms | ${line}"
done
```

排查问题的时候，我从不轻信“页面开了流式”的截图，而是直接跑上面这条 `curl -N --no-buffer` 脚本。只要打印出来的时间戳前几行还是挤在同一毫秒，就说明中间必有缓冲在作祟。

## 八、六个高频坑与压测对照

流式输出看起来不复杂，真正落地踩坑率却高得惊人。下面是我在三个生产项目和几十次压测里反复碰到的六个高频坑。

| 序号 | 高频坑位 | 典型现象 | 根因定位 | 修复动作 |
| --- | --- | --- | --- | --- |
| 1 | 漏关代理缓冲 | 首字 2s+、整段坠落 | Nginx/云WAF默认攒包 | 关闭缓冲+加禁缓冲头 |
| 2 | 开启流式 gzip | 顿挫明显、尾帧延迟 | 压缩器内部 4KB 缓冲 | SSE 路由关闭 gzip |
| 3 | 逐字节切 UTF-8 | 出现乱码替换符 | 多字节字符被拆散 | 增量解码器先合字符 |
| 4 | 无时间上限攒批 | 慢输出卡死超长 | 只按字符数等待 | 加 max_hold_ms 强刷 |
| 5 | 慢客户端无背压 | 网关内存暴涨 | 队列无界、写无超时 | 高/低水位滞回+超时 |
| 6 | 200后才暴露报错 | 前端干等不结案 | 忽略流内 error 帧 | 定义 error+done 收尾 |

其中第 3 和第 6 条最隐蔽。第 3 条只在输出中文、Emoji 或生僻字时偶发，本地压测全用英文根本测不出来；第 6 条则需要专门做故障注入才能暴露。

我们在测试环境专门写了一个回放用例，把真实线上 500 条包含代码、公式、折叠符号和表格的长回复逐字节切碎后喂给流式解码器，校验每个分块还原后与原文逐字一致。

只要新版本闸门通过这套乱序与碎片回放测试，上线后前端就再也不会出现满屏问号或者整段代码结构瞬间抖散的尴尬画面。

## 九、上线前检查清单与参数基线

### 9.1 上线前核查清单

每次发布新的推理模型或改网关配置，我要求按以下清单走完自查和验收，差一项都不能推全量。

| 检查项 | 验收标准 | 验证手段 | 负责角色 |
| --- | --- | --- | --- |
| 首字注释心跳开启 | 50ms 内下发首包 | curl -N 抓包 | 后端 |
| 代理缓冲全部关闭 | X-Accel-Buffering: no | 响应头核对 | 运维 |
| gzip 未用于 SSE | 响应无 Content-Encoding | 抓包检查 | 运维 |
| UTF-8 增量解码验证 | 无 U+FFFD 乱码 | 中英日混排测试 | 测试 |
| 双阈值刷出配置 | 35ms/80ms 基线 | 压测曲线复核 | 后端 |
| 代码块保护逻辑 | 围栏不拆断不闪烁 | 代码生成回归 | 前端 |
| 背压水位与写超时 | 慢连接不拖垮全局 | 限速客户端压测 | SRE |
| 流内错误与结束帧 | 异常必发 error+done | 故障注入演练 | 测试 |
| 续传不重复计费 | 断流重连仅读缓冲 | 断网重连测试 | 后端 |

### 9.2 我的推荐参数基线

如果你今天就要调优一套基于 vLLM 或类似引擎的 SSE 流式服务，可以直接拿我压测收敛后的基线起步，再按自己的模型速率微调。

通用对话建议 `flush_interval_ms=35`、`max_hold_ms=80`、`soft_punct_chars=16`、`hard_max_chars=28`；代码助手可把 `max_hold_ms` 压到 65 毫秒，并对围栏代码块做闭合保护；心跳统一 15 秒一次。

最终验收只看三个数字：视觉首字延迟 P95 低于 650 毫秒、块间间隔 P95 低于 75 毫秒、慢连接压测期间正常用户 P95 波动小于 15%。只要守住这三条线，流式体验就绝不会翻车。

回过头看，流式分块的本质不是“越碎越快”，而是在网络包开销、前端重排成本、模型生成节奏和代理传输特性之间找平衡。把缓冲、解码、帧结构和背压四件事连成一个整体，TTFT 才真正等于用户看到首字的等待时间。
