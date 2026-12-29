# FastAPI 请求体限制实战：解压、大小与超时保护

> 一张 40KB 的 gzip 压缩包上传到接口，解压后竟然膨胀成 2GB，直接把 4 个 Uvicorn Worker 打到 OOM。
> 另一条慢速分块上传拖了 90 秒，占满连接池，连健康检查都开始超时。
> 只有 `Content-Length` 校验远远不够，这篇聊聊我在 FastAPI 服务里落地的四层请求体防护方案。

---

## 一、压缩炸弹引发的网关雪崩复盘

去年做多租户日志分析平台时，我们开放了一个二进制压缩日志上传接口。为了节约带宽，前端会先在浏览器端用 gzip 压缩，再发 POST 给 FastAPI 服务端解压入库。

### 1.1 凌晨批量导入触发内存飙升

某天凌晨 02:40，监控突然连发三条内存告警：四个 Uvicorn 进程的 RSS 在两分钟内从 480MB 飙升到 3.6GB，紧接着宿主机触发 OOM Killer，连带同机 Redis 和 Nginx 全部重启。

排查日志发现，同一个租户的客户端重试了 6 次，每次发上的压缩体只有 38KB，但里面全是重复字节的填充数据，解压比高达 55,000 倍。我们的处理函数直接写了 `gzip.decompress(body)`，毫无上限地把 1.9GB 字节数组塞进了内存。

```bash
# 局部复现：38KB 压缩体展开后接近 2GB（切勿在宿主机直接跑）
python -c "
import gzip
raw = gzip.compress(b'0' * (1_900 * 1024 * 1024), compresslevel=9)
print('compressed bytes:', len(raw))
print('ratio:', round((1_900*1024*1024) / len(raw), 1))
"

# 另一类事故：慢速分块上传（Chunked）绕过简单 Content-Length 判断
curl -X POST http://127.0.0.1:8000/upload \
  -H "Content-Type: application/octet-stream" \
  -H "Transfer-Encoding: chunked" \
  --limit-rate 16k --data-binary @big.bin
```

### 1.2 仅看声明长度的盲区

复盘时我们发现，代码里其实写了一句 `if request.headers.get('content-length', 0) > 10MB: raise`。为什么没拦住？原因有两层：第一，攻击流量使用了 `Transfer-Encoding: chunked`，压根没有 `Content-Length` 头；第二，它先过了网关压缩校验，体积只有 38KB。

更麻烦的是，框架解析路由前的中间件如果先执行了 `await request.body()`，内存就已经分配完了。因此，请求体保护绝不能只在路由函数里写 if 判断，必须从连接层一路设防到解压层。

---

## 二、请求体防护的四道纵深防线

我现在设计任何接收文件、JSON 大对象或压缩包的 FastAPI 服务，都会画一张四层防线图。每一层职责单一，不指望单点拦截所有畸形流量。

### 2.1 入口代理层与业务层分工

第一层是入口代理（Nginx / Envoy / 云 WAF），负责最便宜的字节级硬截断、缓冲区控制和连接超时；第二层是 ASGI 中间件，负责逐块累计已读字节，兜住分块传输和内部直连；第三层是解压器，负责严格管控压缩比和输出上限；第四层是业务处理层，负责并发信号量与执行超时。

```mermaid
flowchart LR
    C["客户端请求"] --> L1["L1 代理层 Nginx<br/>limit_size + 超时"]
    L1 -- "超限 413" --> X1["直接断开连接"]
    L1 --> L2["L2 ASGI 中间件<br/>流式累计字节计数"]
    L2 -- "超限 413" --> X2["停止读流并释放"]
    L2 --> L3["L3 增量解压器<br/>限比例 + 限输出"]
    L3 -- "超限 422" --> X3["中止解压防炸弹"]
    L3 --> L4["L4 业务层并发与超时<br/>Semaphore + wait_for"]
    L4 -- "超时 504" --> X4["释放槽位返回错误"]
    L4 --> OK["正常写入存储/队列"]
```

### 2.2 四层防护指标与阈值表

每个接口的业务形态不同，阈值不能一刀切。我先按小 JSON 接口、普通文件上传、压缩包解析三类场景定出基线，再往下给具体实现。

| 防线层级 | 核心职责 | 关键指标与推荐阈值 | 触发返回码 | 主要防住的攻击 |
| --- | --- | --- | --- | --- |
| L1 代理层 | 字节截断、缓冲防占满磁盘 | 小 JSON 1MB；普通上传 20MB；压缩包 10MB | 413 | 超大直传、磁盘缓冲区打满 |
| L2 ASGI 中间件 | 实时计数，防 chunked 绕过 | 单请求硬上限对齐 L1，流读步长 64KB | 413 | 无 `Content-Length` 的流式灌包 |
| L3 解压与解析 | 控制膨胀比、限制对象深度 | 解压比 ≤ 10x；单层 ≤ 50MB；最大层数 1 | 422 | 压缩炸弹、深度嵌套 JSON |
| L4 业务执行 | 隔离耗时与并发槽位 | 并发槽位 16～32；单请求处理 ≤ 15s | 504 / 429 | 慢速处理拖垮工作线程池 |

---

## 三、前置代理限流与大小硬截断

如果所有坏流量都能直接打到 Python 进程，即使中间件写得再完美，CPU 和连接数也会被 SYN 或慢速 body 拖垮。最省钱的防护永远前置在 Nginx。

### 3.1 Nginx 缓冲区与长度限制

Nginx 处理请求体时，如果超过 `client_body_buffer_size`（默认 8k/16k），会把请求体落盘到临时文件。攻击者发一堆 10MB 未知请求，能迅速把 `/var/lib/nginx/body` 磁盘写满。因此必须同时限制 `client_max_body_size`、临时目录配额和写入速率。

```nginx
server {
    listen 443 ssl http2;
    client_max_body_size 10m;          # 全局硬上限，对齐业务最大压缩包
    client_body_buffer_size 128k;      # 超过即落盘，但受下方限额约束
    client_body_timeout 15s;           # 两次读 body 间隔超时，防慢速滴水
    client_header_timeout 10s;
    send_timeout 30s;

    location = /api/v1/logs/upload {
        client_max_body_size 10m;
        proxy_request_buffering on;    # 先完整收回再转给后端，隔离慢速客户端
        proxy_connect_timeout 5s;
        proxy_read_timeout 20s;
        proxy_send_timeout 15s;
        proxy_pass http://fastapi_upstream;
    }
}
```

临时目录也要防共享主机被写满。一次外部扫描把 10 万个 1MB 的请求打到网关，虽然单个都没超过 10m 上限，但落盘缓冲仍把 `/var/lib/nginx/body` 写满；后来把 `client_body_buffer_size` 调到 128k 并叠加 `limit_conn`，目录峰值从 1.9GB 降到了 120MB。

### 3.2 分块传输的截断痛点

开启 `proxy_request_buffering on` 后，Nginx 会在收完整个请求体之前不向后端转发，这天然拦住了慢速客户端，但也带来两个取舍：一是对于几百 MB 的大文件分片上传，缓冲延迟和临时磁盘占用会放大；二是 `client_body_timeout` 只管两次读之间的间隔，如果攻击者每 10 秒发 1 字节，依然能占住连接很久。

针对这种极慢滴水攻击，Nginx 原生没有“单请求体总读取时长”参数，只能靠限速模块或用 `limit_conn` 限制单 IP 并发连接数来兜底。我们在边缘部署通常把 `limit_conn perip 10` 和 `limit_req` 一起开启。

| 部署形态 | 优点 | 代价与盲区 | 推荐组合 |
| --- | --- | --- | --- |
| Nginx 缓冲转发 | 慢客户端不进 Python，资源隔离好 | 大文件占代理临时盘、延迟升高 | 适合 ≤20MB 接口，配合 `limit_conn` |
| Nginx 流式直通 | 首字节延迟低、省磁盘 | 慢速发包会直接侵占后端连接 | 必须叠加 Python 侧总超时与连接数上限 |
| 纯 Uvicorn 直连 | 部署简单，无额外运维组件 | 无字节层早截断，易被打满连接 | 仅限内网受控环境，且需前置负载均衡 |

---

## 四、FastAPI 流式读取长度计数

Nginx 之后，服务内部还有一个常见盲区：内网调用、Ingress 直连或本地开发环境可能绕过 Nginx，直接请求到 Uvicorn。所以 FastAPI 侧必须有不依赖 `Content-Length` 的流式计数中间件。

### 4.1 中间件流式累加计数

原理很直接：实现纯 ASGI 中间件，在把请求交给下游路由前包装一层 `receive`，每收到一个 `http.request` 消息就累加 `body` 字节数，超限立刻返回 413。

我不推荐用老式的 `BaseHTTPMiddleware` 做这件事，因为它会对请求流做额外缓冲包装，中途打断或取消时容易出现响应头已发、连接状态错乱的问题。

```python
from starlette.responses import JSONResponse

class TooLarge(Exception): pass

class BodyLimit:
    def __init__(self, app, limit: int):
        self.app, self.limit = app, limit
    async def __call__(self, scope, receive, send):
        if scope["type"] != "http":
            return await self.app(scope, receive, send)
        seen = 0
        async def recv():
            nonlocal seen
            msg = await receive()
            if msg["type"] == "http.request":
                seen += len(msg.get("body", b""))
                if seen > self.limit: raise TooLarge
            return msg
        try:
            await self.app(scope, recv, send)
        except TooLarge:
            await JSONResponse({"detail": "too big"}, status_code=413)(scope, receive, send)
```

挂载时只需一行 `app.add_middleware(BodyLimit, limit=10 * 1024 * 1024)`，它本身就是 ASGI 中间件，不依赖 FastAPI 的请求对象。压测 12MB 分块上传时，超限在第 10MB 到达的那一帧就返回 413，额外内存占用几乎只有一条 64KB 的消息。

### 4.2 超限立即断开并清理缓冲

这里有个细节：如果路由处理器已经在用 `await request.body()` 或 `await request.stream()`，中间件触发异常时下游协程必须干净退出；超限返回 413 后也应及时关闭读取，避免客户端反复重试。

至于什么时候应该把请求体落地到临时文件而不是全放内存？我的经验是：超过 1MB 的二进制上传，尽量走流式写盘（`aiofiles` 或 `request.stream()` 分块写入），避免 `await request.body()` 把整个 10MB 甚至多路并发拼进 Python 堆内存。

此外，使用流式写盘时必须给临时文件设清晰的清理钩子，无论是正常完成、字段校验失败还是客户端半路断开，`finally` 块里都要把未完成的临时分片删掉，否则磁盘空间会在高并发下悄悄耗尽。

当客户端主动中断连接时，ASGI 会向 `receive()` 返回 `http.disconnect`，中间件需要识别这种消息并立刻停止继续累加，避免把异常状态当成正常上传。

断流压测中，500 个并发在读完 70% 请求体后断开，生产版中间件识别到 `http.disconnect` 就停止计数并把临时文件清理放进 `finally`；早先漏了清理时，`/tmp` 留下了 1,300 多个半截文件，补上钩子后降到了个位数。

| 读取方式 | 是否防 chunked 绕过 | 峰值内存占用 | 实现复杂度 | 适用场景 |
| --- | --- | --- | --- | --- |
| 只读 `Content-Length` | 否 | 极低 | 简单 | 仅做快速前置检查，不能单独用 |
| `await request.body()` | 否（读完才知大小） | 高（整包进内存） | 简单 | ≤1MB 的 JSON 小接口 |
| ASGI 流式中断计数 | 是 | 低（超限即停） | 中等 | 通用上传接口必选基线 |
| 流式边读边写临时文件 | 是 | 极低 | 中等 | 2MB～50MB 文件及日志导入 |

---

## 五、解压炸弹防护与流式校验

体积控制住了，压缩接口依然可能是地狱。一个 8MB 的合法压缩文件，完全可能在解压后膨胀到数 GB。绝对不能调用 `gzip.decompress` 或 `zipfile.read()` 把整个解压结果一次性读到内存。

### 5.1 gzip 压缩比与展开上限

我通常给 gzip 上传定两条硬约束：一是输出字节硬上限（例如 50MB），二是压缩比上限（例如 10:1，如果是已知高重复文本日志，可以放宽到 25:1）。只要任意一条越界，立刻停止解压并返回 422，同时在响应里明确说明是体积超限而非格式损坏。

日常业务里需要特别注意区分“数据畸高重复”和“恶意压缩炸弹”：合法监控日志有时也会出现 8～12 倍压缩率，如果把阈值卡死在 5 倍，反而会误伤正常租户。

```python
import zlib

class GunzipError(ValueError):
    pass

def _inflate(d, chunk: bytes, budget: int) -> bytes:
    try:
        return d.decompress(chunk, budget)
    except zlib.error as exc:
        raise GunzipError(f"bad gzip: {exc}") from exc

def _flush(d, budget: int) -> bytes:
    try:
        return d.flush(budget)
    except zlib.error as exc:
        raise GunzipError(f"flush: {exc}") from exc
```

上面两个小函数先把 `zlib.error` 统一收敛成 `GunzipError`，接下来 `safe_gunzip` 只关心预算和循环，不用在每个分支重复写异常转换。

```python
def safe_gunzip(data: bytes, max_out: int = 52428800,
                max_ratio: float = 15.0) -> bytes:
    if not data:
        raise GunzipError("empty")
    d = zlib.decompressobj(16 + zlib.MAX_WBITS)
    out, step = bytearray(), 65536
    for pos in range(0, len(data), step):
        budget = min(step, max_out - len(out) + 1)
        out.extend(_inflate(d, data[pos:pos + step], budget))
        if len(out) >= max_out:
            raise GunzipError("too large")
        if d.unconsumed_tail and len(out) > len(data) * max_ratio:
            raise GunzipError("bomb")
    out.extend(_flush(d, max_out - len(out) + 1))
    if len(out) >= max_out:
        raise GunzipError("too large")
    return bytes(out)
```

### 5.2 zlib 增量解压并边解边拒

注意上面 `_inflate` 里 `d.decompress(chunk, budget)` 的第二个参数 `max_length` 是保命参数：不传它，哪怕只喂进去 64KB 压缩字节，`zlib` 内部也可能一次展开几百 MB 直接 OOM。

有了 `max_length` 限制，每轮最多吐出 64KB 原始数据，再结合 `unconsumed_tail` 判断比例是否异常，就能把峰值内存稳稳锁在几十 MB 以内。

我们还做过一组对照：同一份 38KB、膨胀 55,000 倍的压缩炸弹，用 `gzip.decompress` 时进程 RSS 从 480MB 冲到 3.6GB；换成分块循环后，喂进前 64KB 就被 50MB 输出预算拦下，峰值 RSS 只涨了 9MB，总耗时 41 毫秒。关键是每一轮都传剩余预算，而不是在循环外只检查一次总长度。

用户上传 zip 包时同理：先遍历 `ZipInfo.file_size` 做汇总预估，超过 20MB 或单文件压缩比大于 100 倍直接拒收；随后读取单个条目时依然用 `zf.open(name)` 配合分块读取，不要轻信 header 中可能伪造的 `file_size`。

---

## 六、慢速攻击与分阶段超时控制

即使大小和解压都安全了，如果处理逻辑卡在阻塞 I/O 或锁等待，10MB 以内的正常请求也能把服务拖死。超时保护要按阶段拆开，而不是只设一个“全局超时”。

### 6.1 慢速发包与首包超时

慢速攻击（Slowloris / Slow Body）有两种典型形态：一是发完 HTTP 头后很久不发 body 的第一块；二是每隔几秒发几十字节。在 ASGI 应用中，如果不对 `receive()` 做总时长约束，单个协程会无限挂起，直到占满 Uvicorn 的并发请求或连接数。

在 Uvicorn 自身参数里，`--timeout-keep-alive` 管的是空闲连接，`--limit-concurrency` 管的是同时处理上限。我通常把 `--limit-concurrency 500` 作为保底，再配合前置 Nginx 的 `client_body_timeout 15s`。

### 6.2 读体、处理与总耗时分层

进入业务路由后，读写外部存储（如对象存储、数据库、消息队列）必须包一层 `asyncio.wait_for`，同时用全局或按租户 `Semaphore` 限制重任务并发，避免单个租户刷爆所有 Worker 槽位。

```yaml
# 生产部署关键超时与并发参数（Compose + Uvicorn + Ingress）
services:
  fastapi:
    command: >
      uvicorn app.main:app
      --host 0.0.0.0 --port 8000
      --workers 4
      --limit-concurrency 300
      --timeout-keep-alive 15
    environment:
      REQUEST_BODY_MAX_BYTES: "10485760"
      GUNZIP_MAX_OUT_BYTES: "52428800"
      GUNZIP_MAX_RATIO: "15"
      READ_BODY_TIMEOUT_SEC: "12"
      HANDLER_TIMEOUT_SEC: "15"
      HEAVY_CONCURRENCY: "24"
```

分层设置的原则是“内层严格短于外层”：代理读超时 20s，业务总处理 15s，读体 12s，单个下游 RPC 5s。这样任何一层卡死都能在网关断开前优雅返回 504 并释放资源，不会出现下游超时前上游先断流的半成品写入。

还有一个容易漏掉的点：`asyncio.wait_for` 超时后只取消内层协程，如果 `store_logs` 内部已把工作丢进线程池，Python 线程不会被强杀。线上出现过 504 已返回、后台却在 20 秒后才写完日志的情况，同一 `request_id` 被重复入库；后来给落盘操作加了显式 5 秒超时和幂等去重键，重复率才归零。

| 超时层级 | 控制对象 | 推荐值 | 过大的风险 | 过小的风险 |
| --- | --- | --- | --- | --- |
| 首包/头读取超时 | 建立连接后多久发出头部 | 8s～10s | 慢头攻击耗尽连接 | 弱网移动端误杀 |
| 请求体读取超时 | 读完 body 总耗时 | 12s～15s | Chunked 慢发包占槽位 | 10MB 慢网上传失败 |
| 业务处理超时 | 路由内逻辑及外部调用 | 10s～15s | 线程/连接池排队雪崩 | 复杂导出任务被强杀 |
| 网关总读超时 | Nginx 到上游总等待 | 20s～25s | 客户端长时间转圈不释放 | 上游正常响应被截断 |

---

## 七、六个高频坑与压测定位手段

防请求体攻击不是配完参数就完事，很多团队踩坑是因为只测了正常请求，没测畸形流量。下面是我在三次压测和线上事故中总结的六个高频坑。

### 7.1 六个高频坑对照表

| 高频坑 | 典型现象 | 根因定位 | 有效修正手段 |
| --- | --- | --- | --- |
| 相信 `Content-Length` 可缺省 | Chunked 灌包内存暴涨 | 未走流式计数就调用 `body()` | 加纯 ASGI 计数中间件 |
| 直接调用整包解压函数 | 几十 KB 请求打爆进程 | `gzip.decompress` 无 `max_length` | 改 `decompressobj` 分块限量 |
| 压缩比阈值卡死正常日志 | 合法高重复日志返回 422 | 静态比例未按业务区分 | 优先看绝对展开上限，比例按接口分档 |
| 413 返回前未关闭连接 | 客户端反复重试放大流量 | 未消费/未正确结束 ASGI 响应 | 中间件直接返回 413 并设 `Connection: close` |
| 中间件截限但路由仍缓冲 | 内存尖峰出现在 `request.json()` | 路由用非流式解析且并发高 | 超 1MB 强制流式或降并发 |
| 业务超时后下游仍在写 | 日志重复入库或残留脏数据 | 取消协程未传递到客户端库 | 显式传超时参数 + 幂等去重键 |

### 7.2 压测复现与指标观测

每次上线前，我会用三类恶意流量跑一遍预发环境：一是 12MB 正常二进制直传，验证稳定返回 413；二是 16KB/s 限速 chunked 流，验证 15s 内断流；三是人工构造的 20MB 展开 gzip 炸弹，验证返回 422 且 Worker 内存曲线平缓。

```json
{
  "alert": "FastAPI_BodyLimit_Reject_Spike",
  "expr": "sum(rate(http_requests_total{status=~\"413|422|504\"}[5m])) by (route) > 5",
  "for": "2m",
  "labels": {
    "severity": "warning",
    "team": "platform-api"
  },
  "annotations": {
    "summary": "An interface triggered frequent body/decompress/timeout rejects",
    "runbook": "Check client IP, Content-Encoding, and worker RSS memory"
  }
}
```

监控侧除了看 `413/422/504` 错误率，还必须盯两个进程内指标：单请求已读请求体最大值、解压输出字节直方图。一旦发现某个路由持续出现 413，往往说明上游客户端没有前置裁剪，而不是服务端阈值设低了。

下面把这段逻辑收进 `router = APIRouter()` 的路由里，`asyncio`、`Request`、`HTTPException` 按常规导入，`store_logs` 是业务落盘协程。

```python
heavy_sem = asyncio.Semaphore(24)

@router.post("/api/v1/logs/upload")
async def upload_logs(request: Request):
    enc = request.headers.get("content-encoding", "").lower()
    if enc and enc != "gzip":
        raise HTTPException(415, "bad encoding")

    async def pipeline():
        raw = await request.body()
        payload = (await asyncio.to_thread(safe_gunzip, raw, 52428800, 15.0)
                   if enc else raw)
        await store_logs(payload)
        return {"ok": True, "bytes": len(payload)}

    try:
        async with heavy_sem:
            return await asyncio.wait_for(pipeline(), timeout=15.0)
    except asyncio.TimeoutError:
        raise HTTPException(504, "handler timeout")
    except GunzipError as exc:
        raise HTTPException(422, str(exc))
```

这里有两点压测验证出来的细节：一是 CPU 密集的 `zlib` 解压一定要放进 `asyncio.to_thread`，否则单核 GIL 会把同一 Worker 的健康检查请求一起卡住。

二是 `heavy_sem` 的排队与执行总时长必须一起算进 SLA。实测中如果 40 个并发请求同时抢 24 个槽位，后面的请求光排队就耗掉 6 秒，如果不把等待耗时计进总超时，会挤压下游日志落盘。

最后，路由日志里应记录 `req_id`、`remote_addr`、`content_length`、`expanded_bytes` 与耗时分布，方便事后按租户维度排查异常客户端。

---

## 八、上线前检查清单与应急降级

最后，我把所有验证项整理成上线前必须过一遍的清单，并用一份最简降级策略兜住极端情况。

### 8.1 上线前检查清单

| 检查项 | 验证方法 | 通过标准 | 异常应对 |
| --- | --- | --- | --- |
| 网关长度上限生效 | `curl` 发 1MB 超限文件 | 返回 413，后端无请求日志 | 检查 location 级覆盖配置 |
| Chunked 绕过实测 | 不设 Content-Length 分块发 12MB | 中间件 12s 内返回 413 | 检查 ASGI 中间件挂载顺序 |
| gzip 炸弹实测 | 上传 100:1 压缩体 | 1 秒内返回 422，RSS 无尖峰 | 核对 `max_length` 与步长 |
| 慢速发包超时实测 | 限速 16KB/s 上传 2MB | 15s 左右断连，槽位释放 | 收紧 `client_body_timeout` |
| 并发槽位与超时 | 50 并发触发重任务 | 无 OOM，超时返回 504 | 下调 `HEAVY_CONCURRENCY` |
| 指标与告警联通 | 手工构造触发 413/422 | 监控看板 1 分钟内出现曲线 | 补齐日志字段与告警规则 |

### 8.2 触发熔断后的降级策略

如果线上突发未知压缩变形或某租户持续触发超限，应急顺序一定是先保核心链路：通过配置开关把解压接口切为异步离线任务（只接收 ≤1MB 压缩包并立即返回 202 和任务号），或者临时关闭该租户的 gzip 直传入口。

降级触发条件也写死在配置里：5 分钟窗口内 422 或 504 占比超过 8%，或者单个租户连续命中超限 20 次，就自动把该租户的 gzip 直传切到离线队列。开关通过配置中心推送，网关 3 秒内热更新；等错误率连续 10 分钟回落到 1% 以下，再按每次 20% 的比例恢复流量，避免刚从故障里爬出来又被同一批请求打回去。

另外，所有错误响应的 JSON 结构要保持统一：明确区分 `413`（请求过大）、`415`（编码不支持）、`422`（解压或解析超限）、`429`（并发排队满）和 `504`（处理超时），客户端 SDK 才能据此做退避与裁剪，而不是无脑重试放大故障。

这套四层防线上线后，同一套集群在压测峰值下维持了 4 个 Worker 平均 RSS 不到 620MB，慢速流量和压缩炸弹均被拦截在事件循环之外。请求体保护本质上是一场纵深防御工程：别赌某一个参数能挡所有情况，把大小、解压比、流式读和分层超时一起扣死，才算真正安心。
