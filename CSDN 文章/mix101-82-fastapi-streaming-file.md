# FastAPI 文件流式响应实战

> 凌晨两点，告警说下载服务的内存被顶到 3.9 GB，OOMKilled 之后滚动重启。
> 我打开代码，接口只有一行 `return FileResponse(path)`，看上去完全无害。
> 真正的原因藏在 Starlette 的分块策略、一层没关缓冲的 Nginx，以及一个把整个文件读进堆内存的「辅助函数」里。

## 一、从一次线上 OOM 说起

那次事故的触发点很普通：运营给一批素材包生成了下载链接，单个 zip 1.8 GB，同时点了 12 个人。

三分钟后 Pod 内存从 380 MB 涨到 3.9 GB，第四次 GC 还没跑完就被内核直接杀掉。

我一开始怀疑是日志打太多，翻 `kubectl logs` 才发现凶手的响应体确实是文件本身。

### 1.1 凌晨那条内存告警

`kubectl top pod` 的曲线是标准的锯齿：从 400 MB 一路拉到上限，重置，再拉一次。

结合 `kubectl describe pod` 里的 `Reason: OOMKilled, Exit Code: 137`，基本可以确定是堆被打满，而不是句柄泄漏。

真正省事的一步是看访问日志：所有 OOM 窗口内的 `GET` 都落在 `/api/download/{asset_id}` 上，别的接口干干净净。

### 1.2 内存究竟被谁吃掉

后来在 staging 复现，2.0 GB 文件、8 个并发，`tracemalloc` 峰值 16.3 GB，数字一眼就对得上：每个请求都持有一份完整文件。

公式朴素得可怕：峰值内存 ≈ 并发数 × 单文件大小 × 副本数。

再补一个容易误判的点：`read()` 之后文件内容还会在 page cache 里留一份，但那部分算内核缓存，不计入容器的内存指标。

所以压测时看到 RSS 涨得比预期少，别急着下结论说安全了。真正的堆占用在 Python 对象上，只有 `tracemalloc` 看得准。

只要有一个请求把 `read()` 打满，`uvicorn --workers 4` 里对应的工作进程就没了余量，剩下三个进程随后被压垮。

顺带提醒一句，容器内存上限设得比进程实际需求高很多，并不是解法。它只把 OOM 推迟了几秒，代价是节点上其他服务一起遭殃。

```yaml
# 给下载接口单独一个 Deployment，别和普通 API 挤在同一个 Pod
resources:
  requests: { cpu: "200m", memory: "256Mi" }
  limits:   { cpu: "1",    memory: "512Mi" }
# 经验值：内存上限 ≈ 分块大小 × 单进程并发 × 8~10 倍余量
# 64KB × 50 并发是 3MB 级别，512Mi 已经非常宽松
```

### 1.3 三种返回方式对照

我把项目里出现过的返回方式全压了一遍，同一份 1.8 GB 文件、8 并发、4 GB limits：

| 写法 | 峰值内存 | 首字节时间 | 断点续传 | 适用场景 |
| --- | --- | --- | --- | --- |
| `f.read()` + `Response` | 与文件同阶 | 全部读完后 | 不支持 | 小于 2 MB 的导出 |
| `FileResponse` | 很低，走 sendfile | 快 | 需自行判断 | 静态资源、非敏感目录 |
| `StreamingResponse` | 约等于一个分块 | 快 | 完全可自控 | 大文件、需鉴权限速 |
| `X-Accel-Redirect` | 接近零 | 最快 | 交给 Nginx | 内网对象存储 |

结论不是「永远别用 `FileResponse`」，而是：需要鉴权、限速、审计的大文件，一律走自己控制的流式生成器。

`FileResponse` 本身没问题，问题在于它绕开了业务层——你既无法在传输中途记账，也无法按用户配额中途掐断。

第一段代码就是那次事故的元凶，写法简单得让人不好意思贴出来。

```python
# 错误示范：把整个文件读进内存再交给 Response
from fastapi import FastAPI
from fastapi.responses import Response

app = FastAPI()

@app.get("/download/bad")
def download_bad(path: str = "data/big.zip"):
    with open(path, "rb") as f:
        data = f.read()          # 1.8 GB 直接进堆，无任何分块
    return Response(content=data, media_type="application/octet-stream")
```

这段代码在本地测 200 MB 文件完全正常，因为你的笔记本有 16 GB 内存兜底。上了容器才暴露。

## 二、流式响应的正确姿势

流式响应的本质是把「写响应体」这件事拆成一次次 `yield`，让 ASGI 服务器边产生边发送。

理解这一层之后，几乎所有坑都能归到两个问题：生成器写错了，或者中间有东西在替你攒包。

### 2.1 生成器才是核心

`StreamingResponse` 接受的是迭代器，同步异步都行，每次 `yield` 一个 `bytes` 就直接写进 ASGI body。

所以内存占用取决于你的分块大小，而不是文件大小，这是它和 `Response` 唯一的本质差别。

```python
# 正确写法：生成器 + StreamingResponse
from collections.abc import Iterator
from fastapi.responses import StreamingResponse

CHUNK = 64 * 1024

def iter_file(path: str) -> Iterator[bytes]:
    with open(path, "rb") as f:
        while chunk := f.read(CHUNK):
            yield chunk

@app.get("/download/ok")
async def download_ok(path: str):
    return StreamingResponse(iter_file(path), media_type="application/octet-stream")
```

这里有个容易忽略的点：`with` 必须包住整个生成器生命周期。

如果写成先 `f = open(...)` 再 `return StreamingResponse(...)`，异常路径下文件句柄不会关闭，跑一天就能耗光 `ulimit -n`。

### 2.2 分块大小的取舍

分块太小，`read` 和 write 的 syscall 次数暴涨，1.8 GB 文件用 4 KB 分块要跑四十多万次循环，CPU 直接吃满。

分块太大，首字节时间变差，而且每次 yield 都在内存里多压一份。

我们的取值是一律 64 KB，压缩包、视频、PDF 都不改。实测 32 KB 到 128 KB 之间差异不到 3%。

只有在走 4G 弱网、客户端拿手机下载的场景，我们才把分块降到 16 KB，靠更细的 flush 换取体感流畅。

选分块还有个笨办法但很有效：拿真实文件跑三组分块，用 `curl -w` 记录首字节与总耗时，哪个组合最优就选哪个。

我们的实测结论是 64 KB 在九成场景下都接近最优，剩下那一成分别是弱网和内网直连两个极端。

### 2.3 别让同步 IO 卡住循环

`async def` 路由里做同步文件 IO，会阻塞整个事件循环，一个慢磁盘能把所有请求一起拖住。

Starlette 对同步迭代器会自动套一层线程池，但这个包装是隐式的，出问题时你看不到它在哪。

所以我的习惯是：要么路由写成普通 `def`（FastAPI 会放进线程池），要么显式用 `iterate_in_threadpool` 包一层。

排查手段也简单，开 `PYTHONASYNCIODEBUG=1` 跑一次，日志里出现 `Executing <Task ...> took 2.1 seconds` 就是它在作祟。

## 三、Range 断点续传实现

断点续传不是锦上添花。用户下 1.8 GB 到 95% 断网，没有 Range 就得从零开始，这类投诉能占工单的三成。

协议本身不复杂，麻烦的是边界条件和响应头的一致性。

### 3.1 请求头如何解析

客户端发的是 `Range: bytes=start-end`，有三种合法形态：带完整区间、只给起点、只给尾部长度。

`bytes=0-` 表示从 0 到文件末尾，`bytes=-5242880` 表示最后 5 MB，这两种请求量最大。

多区间请求（逗号分隔）建议直接忽略，退化成 200 全量返回。实现 `multipart/byteranges` 的成本远高于收益。

还有个细节值得单独记一笔：iOS 的 Safari 在大文件下载前会先发一次 `bytes=0-1` 探测，拿到 206 才开始正式请求。

如果你的实现对这两个字节返回了 200，Safari 会一直停在准备阶段，用户看到的就是一条永远不动的进度条。

### 3.2 206 响应必备字段

返回 206 时，`Content-Range`、`Content-Length`、`Accept-Ranges` 三个头一个都不能少。

`Content-Length` 必须是**区间长度**，不是文件总大小。写错这一个数字，浏览器会一直等剩下那部分数据。

另外 `HEAD` 请求也要带上 `Accept-Ranges: bytes`，否则迅雷、IDM 这类下载器会判定服务端不支持续传。

### 3.3 越界与 416 处理

`start >= size` 时必须返回 416，并附上 `Content-Range: bytes */size`，让客户端知道真实长度。

顺序也很重要：先 `getsize` 拿到 size，再解析 Range。反过来写就会出现「文件刚被替换，区间算在旧长度上」的诡异 206。

下面这段是我们在生产跑了半年的实现，边界条件都覆盖了。

```python
import re

RANGE_RE = re.compile(r"bytes=(\d*)-(\d*)")

def parse_range(header: str, size: int):
    m = RANGE_RE.fullmatch(header.strip())
    if not m:
        return None
    start_s, end_s = m.groups()
    if start_s == "":
        start = max(size - int(end_s or 0), 0)
        end = size - 1
    else:
        start = int(start_s)
        end = min(int(end_s), size - 1) if end_s else size - 1
    return None if start > end or start >= size else (start, end)

def iter_range(path: str, start: int, end: int):
    with open(path, "rb") as f:
        f.seek(start)
        left = end - start + 1
        while left > 0:
            chunk = f.read(min(CHUNK, left))
            if not chunk:
                break
            left -= len(chunk)
            yield chunk
```

把它接到路由上，同时保留全量分支，就得到一个能续传的下载接口。

```python
import os
from fastapi import Header, HTTPException
from fastapi.responses import StreamingResponse

@app.get("/download/range")
async def download_range(path: str, range: str | None = Header(default=None)):
    size = os.path.getsize(path)
    if range is None:
        return StreamingResponse(iter_file(path), media_type="application/octet-stream")
    rng = parse_range(range, size)
    if rng is None:
        raise HTTPException(416, headers={"Content-Range": f"bytes */{size}"})
    start, end = rng
    headers = {
        "Content-Range": f"bytes {start}-{end}/{size}",
        "Accept-Ranges": "bytes",
        "Content-Length": str(end - start + 1),
    }
    return StreamingResponse(
        iter_range(path, start, end), status_code=206, headers=headers
    )
```

注意 `Header(default=None)` 这里没写 `alias`，FastAPI 会自动把下划线转成连字符，`range` 正好对上。

如果你的参数名不是 `range`，务必写 `Header(alias="Range")`，否则永远拿到 None，续传静默失效。

## 四、下载限速与背压

限速这件事，产品要求往往一句话：「别让一个人把带宽占满」，工程实现却要回答三个问题：限谁、限多少、限不住怎么办。

### 4.1 令牌桶式节流

最土的办法是每块 `await asyncio.sleep(0.05)`，看起来能用，实际会把吞吐压到分块大小除以固定延迟。

正确做法是按时间累积预算：跑得快就攒额度，跑得慢就消耗额度，同时给一个突发上限避免额度无限膨胀。

```python
import asyncio, time
from collections.abc import AsyncIterator

async def paced_stream(path: str, bytes_per_sec: int) -> AsyncIterator[bytes]:
    budget = float(bytes_per_sec)
    last = time.perf_counter()
    for chunk in iter_file(path):
        now = time.perf_counter()
        budget = min(budget + (now - last) * bytes_per_sec, bytes_per_sec * 2)
        last = now
        if len(chunk) > budget:
            await asyncio.sleep((len(chunk) - budget) / bytes_per_sec)
            budget = 0.0
        else:
            budget -= len(chunk)
        yield chunk
```

`min(..., bytes_per_sec * 2)` 那个上限很关键。去掉它，客户端断开五分钟后重连，第一个分块能瞬间喷出几百 MB。

### 4.2 限速取值对照

不同文件的合理限速差别很大，我们最后定了一张表，避免每次拍脑袋。

| 资源类型 | 单连接限速 | 单用户并发 | 备注 |
| --- | --- | --- | --- |
| 安装包、镜像 | 2 MB/s | 2 | 超过就走 CDN |
| 视频原片 | 8 MB/s | 1 | 允许突发 2 秒 |
| 导出报表 | 512 KB/s | 3 | 小文件，主要防刷 |
| 内部日志包 | 不限 | 1 | 内网，靠鉴权兜底 |

限速值不要写死在代码里，放配置中心，按租户覆盖。我们踩过一次全局限速 2 MB/s 导致付费客户 SLA 违约的坑。

另外别忘了按用户维度做聚合计数。单连接限速 2 MB/s，一个用户开十个连接就是 20 MB/s，真正挡刷的是聚合限速。

我们用的是 Redis 计数器加六十秒滑动窗口，超限直接返回 429，比在传输中途掐断连接体面得多。

### 4.3 客户端不读的背压

客户端读得慢时，`asyncio` 的写缓冲会自然回压，生成器就卡在 `yield` 上，内存不会涨——这是流式方案比 `read()` 优雅的地方。

前提是你没有在中间加一层无上限的 `asyncio.Queue`。加了之后背压彻底失效，队列能把内存吃干净。

如果要加进度统计，用有界队列，`maxsize` 设成 4 个分块，满了就 `await put`，别用 `put_nowait`。

## 五、文件名与编码的坑

这部分代码量最少，出问题最多，而且往往上线很久才被用户发现。

### 5.1 中文名乱码根因

`Content-Disposition` 的老规范只允许 ISO-8859-1 字符集，中文文件名一进去就是乱码或者直接报错。

现代浏览器都支持 RFC 5987 的 `filename*=UTF-8''...` 写法，优先级高于老的 `filename=`。

所以正确做法是「双写法」：老字段给 ASCII 兜底名，新字段给百分号编码的真实名。

只写 `filename*=...` 也能工作，但 curl、老版 Safari、部分安卓内置下载器会退化成用 URL 最后一段当文件名。

还有一种乱码来自网关：某些 WAF 会把响应头里的非 ASCII 字节重新编码一次，到浏览器就变成三段百分号。

排查时先直连服务端口看一眼，如果直连正常、走域名就乱码，问题不在代码，去查网关的头部改写规则。

### 5.2 双写法的兼容性

编码时用 `quote(name, safe="")`，`safe` 必须留空。默认值会让 `/`、`+` 之类字符漏出去，客户端解码后文件名就断了。

ASCII 兜底名不要简单 `encode('ascii','ignore')` 就完事，中文会被删成空字符串，最后得到一个没有名字的文件。

```python
from urllib.parse import quote
from fastapi.responses import StreamingResponse

def content_disposition(filename: str) -> str:
    fallback = filename.encode("ascii", "ignore").decode().strip() or "download.bin"
    quoted = quote(filename, safe="")
    return f"attachment; filename=\"{fallback}\"; filename*=UTF-8''{quoted}"

@app.get("/download/named")
async def download_named(path: str, name: str = "报告 2026.pdf"):
    headers = {"Content-Disposition": content_disposition(name)}
    return StreamingResponse(iter_file(path), media_type="application/octet-stream",
                             headers=headers)
```

`fallback` 里如果出现 `"` 会直接破坏头格式，所以线上版本我们还多一步：把双引号和分号替换成下划线。

### 5.3 路径穿越与鉴权顺序

最危险的一行代码是 `open(os.path.join(BASE, path))`。`path` 里带几个 `../` 就能读到 `/etc/passwd`。

我们的做法是彻底不接受路径参数：客户端只传资源 ID，服务端查表换绝对路径，`realpath` 之后再校验前缀。

鉴权必须在流开始**之前**完成。因为 `StreamingResponse` 一旦发出 200，响应头就发出去了，此时再发现越权也改不回 403。

这也是我不推荐「边流边校验」的原因：看起来省了一次查询，实际把安全边界挪到了无法回滚的位置。

## 六、代理与网关的缓冲陷阱

前面五章的坑都在代码里，这一章的坑全在代码外面，也是最容易被忽略的一类。

### 6.1 下载为何先卡一下

现象是：点下载后进度条不动，七八秒后突然跳到 30%，然后一路顺畅。

根因是 Nginx 默认开启 `proxy_buffering`，它要先把上游的响应用内部缓冲攒起来，攒够了才向客户端发。

对 JSON 接口这是优化，对下载接口就是灾难，尤其配上 `gzip on`——它还得先收完才能压。

```mermaid
flowchart LR
    A[客户端 GET] --> B{带 Range 头}
    B -- 否 --> C[200 全量流]
    B -- 是 --> D[解析区间]
    D --> E{区间合法}
    E -- 否 --> F[416 并回长度]
    E -- 是 --> G[206 分块流]
    C --> H[按 64KB yield]
    G --> H
    H --> I[禁止缓冲 直接透传]
    I --> J[客户端落盘]
```

### 6.2 Nginx 关键参数

调整只有五行，但要改对位置：这些参数必须写在 `location` 段里，写 `http` 段会被覆盖。

| 参数 | 默认值 | 下载场景取值 | 作用 |
| --- | --- | --- | --- |
| `proxy_buffering` | on | off | 不攒包，边收边发 |
| `proxy_max_temp_file_size` | 1024m | 0 | 禁止落磁盘临时文件 |
| `gzip` | on | off | 压缩包再压等于白烧 CPU |
| `proxy_read_timeout` | 60s | 3600s | 大文件慢速不被切 |
| `sendfile` | off | on | 静态段零拷贝 |

`proxy_max_temp_file_size 0` 特别重要。它一旦生效失败，1.8 GB 文件会在 `/var/lib/nginx/body` 里落一份临时文件，磁盘告警比内存告警来得还快。

```nginx
location /api/download/ {
    proxy_pass http://fastapi_upstream;
    proxy_http_version 1.1;

    proxy_buffering off;           # 关键：不攒包
    proxy_request_buffering off;
    proxy_max_temp_file_size 0;    # 禁止写临时文件
    gzip off;                      # 已压缩内容不要再压

    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
    add_header X-Accel-Buffering no always;
}
```

### 6.3 云负载均衡的暗坑

即使 Nginx 调好了，阿里云 SLB、AWS ALB 这类七层入口依然可能缓冲，或者按自己的空闲超时切断连接。

ALB 的空闲超时默认 60 秒，一个 1.8 GB 文件限速 2 MB/s 要跑十五分钟，中间只要有一次心跳间隔超过 60 秒就会被断。

我们的处理是：限速最低不低于 256 KB/s，保证每 30 秒至少有数据流动；同时把入口空闲超时统一调到 900 秒。

另一个隐蔽问题是 CDN。开了 CDN 之后，Range 请求可能命中缓存返回整段文件，客户端校验长度对不上就报损坏。

我们最终的排查顺序是：应用关缓冲、Nginx 关缓冲、入口关缓冲，三层逐个确认之后再压测。

只改一层的时候，问题会以「换个环境就好了」的形式出现，特别容易被误判成偶发故障，白折腾两周。

## 七、六个不该踩的高频坑

按我们自己的复盘，下载接口的线上问题 80% 落在下面六条里。

### 7.1 六个坑位一览

| 坑 | 表现 | 根因 | 处理 |
| --- | --- | --- | --- |
| 全量读入 | 内存随并发线性涨 | `f.read()` 无分块 | 改生成器 |
| 句柄泄漏 | 跑一天后 `Too many open files` | 生成器外 `open` | `with` 包住整个流 |
| 头缺失 | 下载器不支持续传 | 没发 `Accept-Ranges` | HEAD 与 GET 都发 |
| 长度写错 | 进度卡在 99% | `Content-Length` 用了总大小 | 改成区间长度 |
| 网关缓冲 | 首字节延迟数秒 | `proxy_buffering on` | 关闭并加响应头 |
| 鉴权错位 | 越权也能下 | 校验写在生成器里 | 提前到流之前 |

### 7.2 线上排查手法

先看内存曲线形状：随并发线性上升 = 全量读入，平稳但缓慢上升 = 句柄泄漏。

再看 `curl -sI` 的输出，确认 `Accept-Ranges`、`Content-Length`、`Content-Range` 三者是否自洽。

最后用 `curl -r` 分两次拉取同一文件，比对 MD5，能一次区分「服务端算错」和「客户端拼接错」。

有条件的话在网关和 Pod 两侧同时抓包，看第一个数据包到达的时间差：差三秒以上基本是攒包，差几百毫秒就是应用自己慢。

这个时间差比看任何配置都直接，因为配置可能写在了不生效的那一层。

```bash
# 1) 看服务端是否声明支持续传
curl -sI http://127.0.0.1:8000/download/range?path=data/big.zip | grep -i accept-ranges

# 2) 只取 100MB 之后的部分
curl -r 104857600- -o part2.bin http://127.0.0.1:8000/download/range?path=data/big.zip

# 3) 看首字节时间与总耗时，判断有没有被网关攒包
curl -o /dev/null -w "ttfb=%{time_starttransfer}s total=%{time_total}s\n" \
  "http://127.0.0.1:8000/download/ok?path=data/big.zip"
```

第三条命令如果 `ttfb` 接近 0.1 秒而客户端体感仍卡顿，问题基本就在网关，不在 FastAPI。

### 7.3 加固与回归建议

给下载接口单独建一个路由组，中间件只留鉴权和审计，把通用的请求体解析、限流、压缩全部摘掉。

回归用例至少覆盖：零字节文件、刚好等于一个分块的文件、跨分块边界的 Range、超长 Range、不存在的资源。

每次改动下载相关代码，都把这几条跑一遍。它们不复杂，但能挡住上面六条里的五条。

## 八、上线前的检查清单

清单不是走流程，是把踩过的坑变成可执行的勾选项。

### 8.1 代码侧必查项

- 所有下载路由都返回 `StreamingResponse` 或 `FileResponse`，没有一处 `f.read()`。
- 生成器内部 `with open(...)`，异常路径也能关闭句柄。
- Range 解析覆盖 `bytes=0-`、`bytes=-N`、`bytes=N-M` 三种形态，越界返回 416。
- 206 响应的 `Content-Length` 等于区间长度，`Content-Range` 格式带总长度。
- 目录遍历防护：不接受路径参数，`realpath` 后校验前缀。
- 鉴权与授权在构造响应之前完成。

### 8.2 网关侧必查项

- `proxy_buffering off`、`proxy_max_temp_file_size 0`、`gzip off` 三项在 `location` 段生效。
- 入口空闲超时大于「文件大小除以限速」的最坏值。
- CDN 对 `/api/download/` 路径关闭缓存，或至少透传 Range 头。
- 日志里能查到每次下载的字节数与耗时，便于核对限速是否生效。

### 8.3 压测验收标准

限速和流式两条一起验收，指标才算完整。

| 指标 | 验收线 | 测量方式 |
| --- | --- | --- |
| 单请求峰值内存 | 小于 50 MB | `tracemalloc` 或容器指标 |
| 首字节时间 | 小于 300ms | `curl -w time_starttransfer` |
| 续传拼接完整性 | MD5 一致 | 两段拼回与原件比对 |
| 限速偏差 | 实测在设定值 90%~110% | 抓 10 分钟平均速率 |

四条都过，这个下载接口才算能上线。任何一条不过，先别急着发布。

补一句：内存那条一定要在**目标并发**下测。单请求 30 MB 看着很稳，200 并发就是 6 GB，正好卡在 limits 上。

踩过的坑写进清单只是一次记录，真正的价值在于下次有人改下载代码时，能照着这张表在半小时内自证清白。

所以这份清单最好别放知识库，就放在下载路由所在目录的 README 里，和代码一起评审。

离代码越近的文档，被真正执行的概率越高。这一点比清单本身写了多少条更重要。
