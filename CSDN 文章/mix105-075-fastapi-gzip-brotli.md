# FastAPI 响应压缩调优实战：Gzip 与 Brotli 的 CPU 带宽权衡

> 去年双十一大促前夕，我们一块内部看板接口返回 3.8MB 的聚合 JSON，出口带宽在高峰期被直接打满。
> 同事顺手把 Starlette 的 `GZipMiddleware` 压缩等级调到了 `9`，结果带宽降了七成，API 进程 CPU 却飙到 95%，接口耗时反而从 900ms 恶化到 2.6s。
> 压缩不是开个开关就完事，它本质上是带宽成本、CPU 算力与客户端体验之间的三方博弈。

## 一、大接口带宽与压缩CPU困局

那是一个典型的运营日报接口，单次请求拼接了 14 个维度的时间序列数据。在平均 1.2KB 的普通列表接口旁边，这个 3.8MB 的庞然大物像一列超载货车，每秒几百次刷新就能吃掉 100Mbps 的公网带宽。

更棘手的是，这批接口的调用方是浏览器里的实时看板，TTFB 超过 1.5 秒就会触发前端超时重试，形成恶性循环。我们起初的直觉很简单：开启响应压缩，把文本体积压到 20% 以内。

### 1.1 一次压缩引发的雪崩

上线 `gzip(compresslevel=9)` 的当天上午，带宽监控确实立竿见影，出口流量从 95Mbps 降到了 26Mbps，但应用服务器的 CPU 使用率同步从 28% 冲到了 94%。

事后抓火焰图才发现，`zlib.compress(data, 9)` 属于纯 CPU 密集型同步计算，在主线程里对 3.8MB 的 JSON 字符串执行 level=9 压缩，单次耗时达到 190ms 到 240ms。

FastAPI 默认跑在单进程 asyncio 事件循环里，一旦中间件同步阻塞 200ms，整个 Worker 上排队的所有协程全部冻结，普通小接口的 P99 延迟也跟着翻倍。那次故障让我彻底明白：压缩的开销必须按字节和等级精确核算。

复盘时我们拷了一份相同的数据集，把整个链路从序列化、压缩到传输拆开计时。JSON 序列化只花了 14ms，网络传输 3.8MB 在千兆内网约需 35ms，而 level=9 同步压缩一口气吃掉了 200ms 以上，成为当之无愧的最大瓶颈。

这件事之后，我在团队内部立下一条规矩：上线任何压缩参数前，必须同时拿到三项数字——原始响应体 P95 大小、目标压缩等级下的单次 CPU 耗时、以及服务当前并发 QPS，三者相乘低于 CPU 预算才能放行。

### 1.2 压缩率与CPU的权衡

为了找到拐点，我把线上的 3.8MB JSON、180KB HTML 和 45KB 列表 JSON 三份样本拉出来，在 4 核 8G 的容器里跑了一轮单线程基准测试。

| 压缩算法与等级 | 3.8MB JSON耗时 | 压缩后体积 | 压缩率 | 每秒吞吐上限 |
| --- | --- | --- | --- | --- |
| 不压缩 | 0.2ms | 3800KB | 0% | 不限 |
| Gzip level 1 | 26ms | 412KB | 89.2% | 38 req/s |
| Gzip level 6 | 68ms | 348KB | 90.8% | 14 req/s |
| Gzip level 9 | 215ms | 341KB | 91.0% | 4.6 req/s |
| Brotli q=4 | 54ms | 296KB | 92.2% | 18 req/s |
| Brotli q=5 | 92ms | 279KB | 92.7% | 10 req/s |

数据摆出来非常残酷：Gzip 从 level 6 升到 level 9，体积只多省了 7KB，耗时却暴涨 3.1 倍；而 Brotli 在 q=4 时的体积比 Gzip 6 还小 15%，耗时反而少 20%。这就是工程上必须量化参数的根本原因。

## 二、内置压缩中间件底层机制

星线框架生态里，FastAPI 通常通过 Starlette 的 `GZipMiddleware` 开启压缩，但很多人只看了两行配置示例就上生产，并不清楚它在 ASGI 调用链里究竟做了什么。

### 2.1 同步压缩的事件循环风险

Starlette 的内置实现逻辑相当直接：在 `send` 钩子里拦截 `http.response.start` 和 `http.response.body`，先把响应体累积到内存缓冲区，长度达到 `minimum_size` 后，再调用标准库 `gzip.compress` 整体压缩。

问题恰恰出在“整体累积”和“同步调用”这两点上。对于流式响应或大文件下载，把整个响应体缓存在内存里不仅会让单请求内存翻倍，还会推迟首字节下发时间，把 TTFB 拉得很长。

更致命的是，标准库 `gzip` 无法释放 GIL。当 4 个 Uvicorn Worker 各自并发处理 5 个 3MB 压缩请求时，宿主机核心瞬间打满，其他协程连调度机会都抢不到。

### 2.2 最小体积与内容类型过滤

`GZipMiddleware` 的另一个默认行为是只检查 `Content-Type` 是否以 `text/`、`application/json`、`application/javascript` 等前缀开头，同时设置 `minimum_size=500`。

这个阈值在生产里偏低。小于 1KB 的响应压完后往往只省几百字节，反而多出约 18 字节的 Gzip 头和浏览器解压开销，高并发下属于纯负收益。

另外，内置中间件默认认为客户端只要带 `Accept-Encoding` 就支持，却忽略了已经由 Nginx 压缩过的响应头，容易造成二次压缩或覆盖 `Vary: Accept-Encoding` 头导致 CDN 缓存错乱。

除了同步阻塞之外，Starlette 的默认实现还有一个隐蔽问题：它把 `minimum_size` 判断放在收到首块响应体之后。如果上游本身是流式生成器，只要累计字节跨过阈值，中间件就会把阻塞点压在首个发送阶段，导致首包延迟直接跳涨。

我们在排查一个导出 CSV 的接口时遇到过类似情况：用户点击导出后浏览器一直转圈，20 秒后才一次性弹出下载框。把流式响应排除出全局压缩中间件后，首字节时间立刻从 18 秒降回 120ms。

## 三、Brotli压缩的真实收益测算

随着主流浏览器的支持率超过 97%，Brotli 已经成为文本类接口的首选。它基于静态字典和上下文建模，在 JSON 与 HTML 上的表现明显优于 Gzip。

但很多人误以为“Brotli 永远比 Gzip 好”，直接把全站切换到 `brotli` 库的默认质量参数。实际上 Brotli 的默认 quality 是 `11`，那是离线打包的等级，在线动态压缩根本扛不住。

### 3.1 JSON与HTML压缩率对比

我们在测试集里挑了三类典型响应：包含大量重复 Key 的嵌套 JSON、前端 SSR 渲染的 HTML、以及包含长路径 URL 的日志查询结果。

Brotli 内置了常见的英文词典，对 JSON 键名和 HTML 标签的识别能力极强，q=4 就能压出比 Gzip 6 小 12% 到 18% 的体积。尤其在重复字段较多的业务返回里，优势会更明显。

不过面对纯数字数组，或者已经 Base64 编码过的二进制快照，两类算法差距会快速收窄到 2% 以内，此时就不值得为 Brotli 引入额外的二进制依赖。

### 3.2 Brotli质量参数取舍

根据实测曲线，在线动态压缩的 Brotli 质量参数应当严格限制在 `1` 到 `5` 之间。`q=4` 是性价比拐点，耗时接近 Gzip 6，体积更小；`q=5` 适合对带宽极其敏感的内部聚合接口。

超过 `q=6` 之后，压缩耗时呈指数级上升，`q=11` 压缩 1MB 数据需要近 2 秒，只能放在构建期或者定时任务里预生成。

对于几十 KB 的小接口，我更倾向于直接选 Gzip level 4 或 Brotli q=2。此时压缩比的微小差异在用户眼里毫无感知，减少 CPU 抖动比省那几 KB 重要得多。

需要补充的是，Brotli 对纯文本的静态字典优势建立在 UTF-8 与常见英文符号上。如果接口返回的是已经压缩过的图片、PDF 或者高熵随机 ID 列表，强上 Brotli 不仅压缩空间有限，还会因为上下文搜索消耗额外 CPU。

因此我们的客户端协商并非只看 `Accept-Encoding`。内部移动端 SDK 会把设备内存档位和当前网络类型附在请求头里，低端机或弱网环境下仍以 Gzip 4 为主，避免解压耗时拖慢首屏渲染。

## 四、Gzip与Brotli混合策略落地

既然没有单一魔法参数能包打天下，我们在应用层设计了一套“按体积、按类型、按客户端”动态分流的混合压缩策略。

```mermaid
flowchart TD
    A[客户端请求] --> B{是否支持压缩}
    B -- 否 --> Z[明文直出]
    B -- 是 --> C{响应体积>=2KB及白名单类型}
    C -- 否 --> Z
    C -- 是 --> D{优先Brotli且体积>50KB}
    D -- 是 --> E[Brotli q=4 异步线程压缩]
    D -- 否 --> F[Gzip level 4-5 异步线程压缩]
    E --> G[写入Vary与Content-Encoding]
    F --> G
    G --> H[Nginx缓存与传输]
```

### 4.1 基于MIME动态路由策略

我们把响应分为三层：静态构建产物直接走离线预压缩；高频大 JSON 聚合接口走 Brotli q=4；普通 CRUD JSON 接口走 Gzip level 5。

为了不把规则硬编码散落各处，自研 ASGI 中间件统一接管压缩决策，同时读取请求头里的 `Accept-Encoding` 权重以及响应头的 `Content-Type` 与自定义 `X-Compress-Policy`。

如果后端接口明确返回 `Cache-Control: no-transform`，中间件直接跳过压缩，防止对已经做过加密或签名的响应体产生破坏。

在实现动态中间件时，还有一个极易忽略的边界：HTTP 状态码为 204、304 或请求方法为 HEAD 时本身就不应该带响应体。如果中间件没有显式跳过，不仅会白白消耗压缩算力，还可能让网关误以为返回了非法载荷。

此外，对于响应头里已经带有 `Content-Encoding` 的响应，必须直接放行。我们曾在灰度阶段看到静态图片被误压成 Gzip，体积不但没变小，反而涨了 4%，浏览器端还报了资源损坏。

### 4.2 阈值设定与响应头协商

体积阈值我最终定在 `2048` 字节。压测对比显示，2KB 以下打开 Gzip 最多节省 1.2KB 带宽，却会让 CPU 每万次请求多消耗 0.8 秒，在 500 QPS 的小接口上完全不划算。

响应头必须同时补齐 `Content-Encoding` 和 `Vary: Accept-Encoding`。如果缺少 `Vary`，CDN 可能把压缩后的响应缓存起来发给不支持压缩的老旧客户端，或者把明文缓存发给支持 Brotli 的现代浏览器。

```python
import gzip
from starlette.types import Message, Scope

MIN_SIZE = 2048

def _wrap_send(send) -> object:
    async def wrapped(msg: Message) -> None:
        if msg["type"] == "http.response.body":
            body = msg.get("body", b"")
            if len(body) >= MIN_SIZE:
                msg = {**msg, "body": gzip.compress(body, 5)}
        await send(msg)
    return wrapped

async def middleware(app, scope: Scope, receive, send):
    if scope["type"] != "http" or scope.get("method") == "HEAD":
        return await app(scope, receive, send)
    hdr = dict(scope.get("headers", []))
    if b"gzip" not in hdr.get(b"accept-encoding", b""):
        return await app(scope, receive, send)
    await app(scope, receive, _wrap_send(send))
```

上面这段精简示例只演示了拦截与分发骨架。真正上线时，还必须先缓存 `http.response.start`，确认 `Content-Type` 白名单、跳过 `HEAD`/`204`/`304` 以及已带 `Content-Encoding` 的响应，否则很容易出现头部错漏。

## 五、离线预压缩与异步卸载实践

即使把压缩等级降到了 4 或 5，同步压缩在突发流量下依然会阻塞事件循环。要根治这个问题，思路只有两条：静态资源彻底离线化，动态大响应卸载到线程池。

### 5.1 大静态资源的预压缩

前端的 JS、CSS、SVG 和 OpenAPI 文档属于更新频率低、体积却很大的资源，完全没必要在每个请求过来时实时压缩。

我在 CI 构建阶段加了一步批量预压缩脚本，同时生成 `.br` 和 `.gz` 文件。运行时 Nginx 用 `gzip_static` 与 `brotli_static` 直接读取磁盘成品，单次冷启动耗时为 0。

```bash
#!/usr/bin/env bash
set -euo pipefail
TARGET_DIR="${1:-/srv/frontend/dist}"

find "$TARGET_DIR" -type f \( -name "*.js" -o -name "*.css" -o -name "*.svg" -o -name "*.json" \) \
  -size +2k | while read -r f; do
    brotli -f -q 5 "$f" -o "${f}.br"
    gzip -f -6 -k "$f"
done

# 统计预压缩收益
du -sh "$TARGET_DIR" && find "$TARGET_DIR" -name "*.br" | wc -l
```

预压缩的另一个好处是可以用更激进的参数。离线环境不占在线 CPU，Brotli 可以用 `q=9` 甚至 `q=11`，压出来的包比在线实时压缩还能再小 8% 到 12%。

预压缩产物要建立清晰的版本对应关系。每次前端发版，CI 会在构建目录同时写入内容哈希和压缩标记，并在 Nginx 配置里禁用弱的 `etag` 校验冲突，避免 `br` 与 `gz` 两份文件混用导致 304 协商异常。

### 5.2 在线流式压缩限流方案

对于那些由数据库实时聚合、无法预生成的大 JSON 接口，我们采用“异步线程池 + 信号量限流 + 结果缓存”的组合拳。

第一，把压缩函数通过 `anyio.to_thread.run_sync` 扔到独立线程池，彻底释放事件循环，哪怕单个压缩耗 80ms，主线程依然能正常收发其他请求。

第二，在中间件外层挂一个容量为 CPU 核数 2 倍的 `asyncio.Semaphore`。当并发压缩请求排满时，新请求直接降级为不压缩返回，宁可用一点带宽也不能把入口延迟堆穿。

第三，对同一个查询参数生成稳定缓存键，把压缩后的 bytes 放进 Redis 或本地 LRU，TTL 设为 30 秒到 60 秒。看板类接口重复查询极高，命中缓存后 CPU 开销直接归零。

```python
import asyncio, hashlib
from anyio import to_thread

_compress_sem = asyncio.Semaphore(8)

async def compress_or_bypass(payload: bytes, use_br: bool) -> tuple[bytes, str]:
    if len(payload) < 2048:
        return payload, ""
    try:
        async with asyncio.timeout(0.05):
            async with _compress_sem:
                if use_br:
                    import brotli
                    return await to_thread.run_sync(brotli.compress, payload, 4), "br"
                import gzip
                return await to_thread.run_sync(gzip.compress, payload, 5), "gzip"
    except (TimeoutError, asyncio.QueueFull):
        return payload, ""
```

这里有个细节非常关键：缓存分片要加哈希隔离开，同时设置 50ms 超时保护。一旦宿主机出现磁盘抖动或 GC 停顿，降级直出能保证主链路永远不被连带拖死。

在线限流方面，信号量大小并不是越大越好。4 核容器上把线程池上限设到 32 反而会引发上下文切换暴涨，实测控制在 `2 * CPU 核数` 到 `3 * CPU 核数` 之间，既能吃满多线程收益，又不会把延迟抖动推高。

## 六、Nginx边缘卸载与缓存协同

很多团队在 Nginx 层已经开了压缩，又在 FastAPI 层开了压缩，或者在网关开了 Brotli 却在应用层只认 Gzip，结果导致协议握手错乱、缓存击穿或者重复压缩。

### 6.1 网关层压缩分工边界

我的经验是“动静分离、单一出口”。Nginx 专门负责静态资源以及能直接命中缓存的公开 GET 接口压缩，FastAPI 只处理动态生成且响应体超过 2KB 的内部 JSON 接口。

如果 Nginx 已经开启 `gzip on` 或 `brotli on`，必须给 FastAPI 发出明确标识，例如在反向代理里加 `proxy_set_header X-Skip-Upstream-Compress 1`，动态接口则反过来让 Nginx 透传。

```nginx
# 边缘节点：静态预压缩 + 动态透传
brotli_static on;
gzip_static on;

location /api/ {
    proxy_pass http://fastapi_upstream;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    # 动态请求由Python侧做精准压缩，Nginx不二次压缩
    gzip off;
    brotli off;
    proxy_read_timeout 30s;
}

location /assets/ {
    alias /srv/frontend/assets/;
    expires 30d;
    add_header Cache-Control "public, immutable";
}
```

### 6.2 缓存膨胀与内存控制

开启压缩后，Nginx 的 `gzip_buffers` 与 `proxy_buffer_size` 也需要同步检查。默认 4K 或 8K 的缓冲区在面对几 MB 的压缩流时可能频繁落盘临时文件，拖慢吞吐。

另外，带 `Vary: Accept-Encoding` 的响应在 CDN 和本地代理里会被拆成 Gzip、Brotli、明文三份缓存副本，内存占用直接 x3。对于内部看板接口，我干脆禁止 CDN 缓存、改由业务侧短 TTL 缓存压缩产物，省去维度爆炸。

边缘缓存还有一层常见误区：很多网关默认对 JSON 接口只按 URL 缓存，却忽略了 `Authorization` 头和租户参数。我们把看板接口的缓存键显式拼上租户 ID、权限版本与编码类型，彻底杜绝不同租户串数据的风险。

为了防止缓存过期瞬间造成穿透，Nginx 侧还补充了并发回源限制 `proxy_cache_lock on` 与 `proxy_cache_lock_timeout 2s`。哪怕刚过期同时涌入几百个请求，也只放行一个回源，其余请求等待后直接复用压缩产物。

跨域场景也要特别留意：一旦压缩中间件给响应加上了 `Content-Encoding`，访问日志大小字段如果仍按上游未压缩字节数统计，很容易造成容量评估失真，因此我用 `$body_bytes_sent` 与 `$upstream_response_length` 双指标对照。

在 OpenResty 边缘层，我还会用一小段 Lua 判断上游是否已压缩，并为不同编码拆分独立的缓存键，避免 `br`、`gzip` 和明文在同一个 URL 下互相覆盖：

```lua
-- OpenResty edge: normalize encoding & cache key
local enc = ngx.var.http_accept_encoding or ""
local mask = (enc:find("br", 1, true) and "br")
          or (enc:find("gzip", 1, true) and "gzip") or "plain"
ngx.var.cache_key_var = ngx.var.scheme .. ngx.var.host .. ngx.var.request_uri .. "|" .. mask

if ngx.var.upstream_http_content_encoding ~= "" then
    ngx.req.set_header("X-Skip-Upstream-Compress", "1")
end
```

## 七、压测基准与线上监控指标

参数拍脑袋一定会踩雷，我们的做法是在预发环境固定压测脚本，覆盖 50KB 普通 JSON、500KB 报表 JSON 和 3.8MB 看板 JSON 三档流量，再上线观察核心指标。

### 7.1 四组参数压测对比数据

同样在 4C8G 容器、4 Uvicorn Worker、300 并发连接下，我们对比了四套方案在 500KB 报表接口上的表现。

| 压测方案 | 平均QPS | P99延迟 | CPU峰值 | 单次响应体积 |
| --- | --- | --- | --- | --- |
| 不压缩基线 | 1420 | 310ms | 39% | 500KB |
| 仅Gzip level 9同步 | 410 | 1480ms | 97% | 47KB |
| Gzip level 5异步 | 1180 | 355ms | 64% | 49KB |
| Brotli q=4异步 | 1090 | 372ms | 68% | 41KB |
| 异步压缩+30s缓存 | 1360 | 318ms | 43% | 41KB |

结果很清楚：同步 Gzip level 9 直接把吞吐砍掉七成；异步 Brotli q=4 加上短缓存之后，既保住了 1360 的 QPS，又把传输体积压到了原来的 8.2%。

### 7.2 压测结果与关键告警项

压测基准脚本不要把 `httpx` 放在业务容器宿主机上，否则客户端解压和网络栈竞争会干扰 CPU 观测。我们用独立压测机，并只开启 10% 流量带 `br` 验证兼容性。

在压测方式上，我特别强调一定要模拟真实客户端解压。早期有人只测服务端吐字节速度，却忘了在客户端统计解压耗时，结果把 Brotli 质量拉到 7 后，服务端看着还能扛，前端主线程解压却占掉了 90ms，长列表滚动明显掉帧。

用 `curl` 验证线上响应头时，也要顺手检查 `Content-Length` 与 `Vary` 是否和预期一致，不能只看页面能打开就放行：

```text
$ curl -sI -H "Accept-Encoding: br, gzip" https://api.example.com/v1/dashboard
HTTP/1.1 200 OK
Content-Type: application/json
Content-Encoding: br
Vary: Accept-Encoding
X-Compress-Mode: brotli-q4
Content-Length: 296104
```

上线后最核心的四个观测指标是：事件循环延迟 `event_loop_lag_ms`（阈值 50ms）、压缩后平均字节数、降级直出比例（阈值 5%）、以及各算法压缩耗时 P95。

监控大盘里除了看整体 P99，还要按接口路由拆出压缩前后的体积中位数与压缩耗时分布。当某个原本 12KB 的接口某次发布后突然涨到 180KB，往往意味着字段膨胀，提前一周就能暴露问题。

只要看到事件循环延迟上升同时 CPU 攀升，哪怕接口 TTFB 暂时没爆发，也应该立即把 Brotli 质量从 4 降到 2 或扩大线程池上限，避免演变成全站抖动。

在应用层我还会对每次压缩埋一条轻量日志指标，记录原始字节、输出字节、算法和目标等级，采样率设为 5%，既能算清带宽账本又不拖慢主链路：

```python
import logging
log = logging.getLogger("compress.obs")

def record_compress(raw: bytes, out: bytes, algo: str, q: int, cost_ms: float) -> None:
    if not algo:
        return
    ratio = 1.0 - (len(out) / max(len(raw), 1))
    log.info("compress_metric", extra={
        "algo": algo, "quality": q, "raw_b": len(raw), "out_b": len(out),
        "ratio": round(ratio, 3), "cost_ms": round(cost_ms, 2),
    })
```

```json
{
  "service": "metrics-dashboard-api",
  "window": "5m",
  "alerts": {
    "event_loop_lag_p95_ms": 50,
    "compress_bypass_ratio": 0.05,
    "brotli_p95_ms": 120,
    "p99_latency_ms": 800
  },
  "routing": {
    "min_bytes": 2048,
    "brotli_min_bytes": 51200,
    "brotli_quality": 4,
    "gzip_level": 5
  }
}
```

## 八、六个高频坑与上线检查清单

最后提醒一点，压缩配置变更一定要纳入配置管理而不是手改线上 Nginx。我们只允许通过发布流水线变更，并保留每次变更前后的体积与 CPU 对比快照，方便回滚时一眼定位是哪次参数调整放大了算力开销。

响应压缩踩坑往往不在代码本身，而在协议头、代理层级以及缓存协同的细节里。下面这张表是我和团队复盘十余次线上工单后整理出的高频陷阱。

| 高频坑 | 典型表现 | 根因 | 规避动作 |
| --- | --- | --- | --- |
| 同步开启9级压缩 | CPU飙满、全站P99翻倍 | 阻塞事件循环且无法释放GIL | 在线等级控制在1-5并异步卸载 |
| 遗漏Vary响应头 | 老旧客户端乱码或缓存错乱 | CDN按URL而非编码缓存 | 固定返回Vary: Accept-Encoding |
| 全量无脑压缩 | 小响应CPU平白上涨 | 忽略压缩头开销与阈值 | 设置minimum_size为2048字节 |
| 网关与后端双压 | 响应头覆盖、带宽反增 | 未区分边缘与上游职责 | 用内部头明确单侧负责压缩 |
| 忽略已编码响应 | 图片二次压缩变大损坏 | 未校验Content-Encoding头 | 已有编码或二进制直接跳过 |
| 缓存维度未隔离 | 内存暴涨、命中率暴跌 | 多种编码与参数未拆缓存键 | 编码维度显式分桶并控TTL |

同时，下面这份上线前检查清单，我们要求每次改动压缩策略或发布新版本时逐项打勾：

- 核对响应体积分布，确认 `minimum_size` 是否高于小包峰值，避免负收益压缩。
- 确认大静态资源已走 CI 预压缩，且 Nginx 已开启 `gzip_static` 与 `brotli_static`。
- 确认所有动态压缩已通过线程池或独立进程执行，不再阻塞主事件循环。
- 检查 `Content-Encoding` 与 `Vary: Accept-Encoding` 是否成对出现，且跨域头未被覆盖。
- 压测 4C8G 单节点下的 300 并发吞吐，确认 P99 延迟增幅不超过 15%。
- 配置事件循环延迟、压缩降级率和 CPU 使用率三条告警，并演练降级直出开关。
- 灰度阶段保留 Gzip 兜底分支，确认不支持 Brotli 的客户端与脚本调用全部正常。
