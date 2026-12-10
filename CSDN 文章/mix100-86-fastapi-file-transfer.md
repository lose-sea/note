# FastAPI 文件上传与流式下载实战：大文件、断点与限速

> 一次 2.3GB 的模型权重上传，把 8GB 内存的容器打成了 OOMKilled，日志里没有堆栈，只有 kubelet 一句 exit code 137。这篇文章从那次事故开始，把上传、下载、断点、限速四条链路重新拆一遍。

## 一次 2GB 上传引发的事故

出问题的接口只有几行代码，签名里写着 `file: bytes`。

当时的理由是"简单"：拿到 bytes 就能直接算哈希、直接交给模型加载器，不用管临时文件的生命周期。

本地用 30MB 的测试文件跑得很顺，压测脚本也只造了 50MB 的样本，四个并发毫无压力。

真实场景第一个用户就传了 2.3GB 的权重包，四个并发同时进来，pod 直接被内核杀掉。

排查花了半天才定位到根因：`bytes` 类型的参数会让框架把整个请求体读进内存，再一次性交给你。

这不是框架的缺陷，是类型声明在表达一个错误承诺——"这个文件很小，小到可以整个放在内存里"。

换成 `UploadFile` 之后，同样的 2.3GB 上传，进程 RSS 稳在 180MB 左右，曲线几乎是一条直线。

差别不在版本，而在 Starlette 对这两种类型的处理路径完全不同：一个读完再给，一个边收边落盘。

那次之后我们加了一条硬性规定：所有上传接口的入参类型必须是 `UploadFile`，评审时看到 `bytes` 一律打回。

### bytes 的真实代价

`file: bytes` 走的是"读完再给"的路径，multipart 解析器把分片内容累积成一个 `bytes` 对象，长度等于文件大小。

也就是说，峰值内存约等于文件大小乘以并发数。2.3GB 乘 4 已经远超容器上限，剩下的只有被杀。

更隐蔽的问题是这块内存落在 Python 堆上，GC 不会提前回收，因为引用还被请求作用域持有。

即便用完就释放，分配瞬间的尖峰也足以触发 OOMKilled——杀你的不是平均值，是峰值。

### 两种声明方式的对照

| 维度 | `file: bytes` | `file: UploadFile` |
| --- | --- | --- |
| 峰值内存 | 约等于文件大小 | 约 1MB 加缓冲区 |
| 是否落盘 | 不落盘 | 超过阈值自动落盘 |
| 能否限速 | 读完才知道多大 | 可边读边计数 |
| 断点续传 | 不支持 | 可分片实现 |
| 适用场景 | 小于 1MB 的签名、配置 | 图片、视频、压缩包 |

结论很直接：只要文件可能超过 1MB，就不该用 `bytes` 接。

## 上传对象到底存在哪里

`UploadFile` 不是内存对象，它只是一层包装，真正的载体是 `SpooledTemporaryFile`。

Starlette 里有个类属性 `spool_max_size`，默认值是 `1024 * 1024`，也就是 1MB。

写入量没超过这个值时，数据待在内存的 `BytesIO` 里；一旦越线，底层自动 rollover 到磁盘临时文件。

这个设计几乎照搬标准库的 `tempfile.SpooledTemporaryFile`，行为也一致：阈值之前是内存，之后是文件。

### 阈值为什么是一兆

1MB 是个经验值，不是定律。它要覆盖绝大多数表单小文件，又不至于让大文件在内存里多待一秒。

小文件走内存，省掉一次磁盘往返；大文件立刻切换，避免单个请求把内存吃穿。

如果你的业务全是 5MB 起步的原图，把阈值调小反而更好，让落盘尽早发生。

反过来，如果接口只收 100KB 以内的 JSON 附件，调到 4MB 能明显减少磁盘 IO。

### 临时文件的归宿

落盘的临时文件由 `SpooledTemporaryFile` 管理，请求结束、对象被回收时自动删除。

但这依赖引用计数及时生效。一旦你把 `file.file` 存进全局字典或缓存，临时文件就会长期驻留 /tmp。

生产上见过 /tmp 被写满导致整个节点不可用的案例，根因就是有人为了"少读一次"缓存了 UploadFile。

正确做法是读取时立刻转存到自己的目录，之后不再持有框架对象。

顺带说一个排查技巧：怀疑某个接口吃了内存，在请求前后打印 `psutil.Process().memory_info().rss`，比翻监控面板更快定位到具体路由。

## 分块读取与边写边校验

`await file.read()` 不带参数，等于把整个文件读进内存，前面所有的落盘优势一次抹平。

正确的姿势是固定大小的分块循环，一边读一边累计长度与哈希，超限立刻中断。

```python
CHUNK = 1 << 20

async def save_stream(file: UploadFile, dst: Path, limit: int) -> tuple[int, str]:
    total, digest = 0, hashlib.sha256()
    with dst.open("wb") as fp:
        while chunk := await file.read(CHUNK):
            total += len(chunk)
            if total > limit:
                fp.close()
                dst.unlink(missing_ok=True)
                raise HTTPException(413, "payload too large")
            digest.update(chunk)
            fp.write(chunk)
    return total, digest.hexdigest()
```

这段代码有三个要点：分块大小固定、超限立即中断、哈希与写盘在同一次遍历里完成。

超限时务必删掉半成品文件，否则攻击者可以用连续的超限请求把磁盘慢慢堆满。

### 校验和与限额

`Content-Length` 只是一个声明，chunked 传输时压根没有这个头，所以真正可信的只有你数出来的字节数。

客户端传上来的 `sha256` 必须在服务端重算比对，不能只做格式校验，否则等于没校验。

比对失败返回 422 而不是 400：请求格式没问题，是内容与声明不匹配。

限速要放在更外层。读的节奏由网络决定，应用层只能控制"读多快、写多慢"。

还有一点常被忽略：分块大小影响的是延迟，不是内存。1MB 的块意味着上传 100MB 要循环 100 次，每次都可能让出事件循环。

块太小循环次数暴涨，块太大单次写盘变长，1MB 到 4MB 是实践中比较稳的区间。

## 一条链路上的三个缓冲点

把上传、落盘、嗅探、下发串起来，其实只有一条主线，图比文字清楚。

```mermaid
flowchart LR
    A["浏览器 / SDK"] -->|"multipart 或分片"| B["nginx"]
    B -->|"client_max_body_size"| C["FastAPI"]
    C -->|"UploadFile / stream"| D["spool 临时文件"]
    D -->|"魔数嗅探 + 杀毒"| E["对象存储"]
    E -->|"FileResponse / 206"| F["客户端"]
```

链路上任何一段用了缓冲，背压就断了，后面所有关于流式的讨论都会失效。

## 两种下载响应如何选型

下载侧的选型比上传简单，但边界很容易踩错，踩错的代价通常是内存暴涨。

`FileResponse` 面向"把磁盘上的整个文件发出去"，内部用 `sendfile` 或分块拷贝，省掉用户态缓冲。

`StreamingResponse` 面向"内容边算边发"，接受一个同步或异步生成器，块大小由你定。

三者的差异集中在这张表：

| 能力 | `FileResponse` | `StreamingResponse` | 手写 206 |
| --- | --- | --- | --- |
| 整文件发送 | 原生支持 | 需自己开文件 | 需自己开文件 |
| 解析 Range | 通常不解析 | 无 | 完全可控 |
| 传输限速 | 不支持 | 可插 sleep | 可插 sleep |
| 内存占用 | 极低 | 取决于块大小 | 取决于块大小 |
| 适用场景 | 静态附件 | 动态导出、日志 | 断点续传 |

### sendfile 的边界

`FileResponse` 的优势是零拷贝：数据从页缓存直接进 socket，不经过 Python 对象。

代价是你无法在中途插入逻辑——不能限速，不能逐块审计，也不能改内容。

所以"要不要断点续传"这个问题的答案，直接决定了你选哪条路。

如果你的框架版本已经内置了 Range 支持，手写逻辑依然有用，因为限速、鉴权、审计都得自己插。

还有一个反向的坑：有人用 `StreamingResponse` 发文件，却在生成器里 `fp.read()` 全量读，结果比 `FileResponse` 更糟——既没有零拷贝，又把文件读进了内存。

## 中文文件名的编码处理

这是最容易在上线后才发现的问题：本地测英文名一切正常，用户传中文名就乱码，甚至直接 500。

HTTP 头按字节传输，历史标准只允许 Latin-1。把 UTF-8 的中文直接塞进 `filename=` 会抛 `UnicodeEncodeError`。

RFC 6266 给出的方案是双写：`filename` 放 ASCII 兜底，`filename*` 用 RFC 5987 的百分号编码放真实名字。

```python
from urllib.parse import quote

def content_disposition(name: str, inline: bool = False) -> str:
    kind = "inline" if inline else "attachment"
    ascii_name = name.encode("ascii", "ignore").decode() or "download.bin"
    quoted = quote(name, safe="")
    return f"{kind}; filename=\"{ascii_name}\"; filename*=UTF-8''{quoted}"
```

### RFC 5987 写法

格式固定为 `UTF-8''` 加百分号编码，两个单引号分别分隔字符集与语言标记。

`safe=""` 是关键。`quote` 默认不转义 `/`，留着会破坏头部结构，甚至被当成路径分隔符。

浏览器优先读 `filename*`，老客户端读 `filename`，两头都不丢，也不需要按 UA 分支。

顺带一提：`inline` 用于内联预览（PDF、图片），`attachment` 强制下载，语义别混用。

还有一类隐蔽故障：代理层会重写头部，某些网关把 `filename*` 丢掉，只留 ASCII 兜底，于是用户下到的永远是 `download.bin`。

排查时直接看响应头，不要看浏览器另存为的默认名，那个名字可能是前端自己拼的。

## 手写 206 断点续传

大文件下载必须支持 Range。用户断网重连、播放器拖进度条、下载器多线程分片，全靠这个头。

服务端要做四件事：声明 `Accept-Ranges: bytes`、解析区间、返回 206、给对 `Content-Range`。

```python
@router.get("/files/{key}")
async def download(key: str, request: Request):
    path = resolve_safe(key)
    size = path.stat().st_size
    headers = {"Accept-Ranges": "bytes",
               "Content-Disposition": content_disposition(path.name)}
    rng = request.headers.get("range")
    if not rng:
        return FileResponse(path, headers=headers)
    start, end = parse_range(rng, size)
    headers["Content-Range"] = f"bytes {start}-{end}/{size}"
    body = iter_file(path, start, end - start + 1)
    return StreamingResponse(body, status_code=206, headers=headers,
                             media_type="application/octet-stream")
```

`parse_range` 要处理三种输入：`bytes=0-`、`bytes=100-199`、`bytes=-500`（最后 500 字节）。

不处理 `-500` 这种后缀形式，客户端的"下载最后一段校验"逻辑就会直接崩掉。

另外两个细节容易漏：`If-Range` 用于判断文件是否已变，变了就回 200 全量；`Content-Length` 必须等于区间长度，写错会让客户端一直等。

### 文件迭代器怎么写

```python
async def iter_file(path: Path, start: int, length: int, chunk: int = 1 << 20):
    with path.open("rb") as fp:
        fp.seek(start)
        remaining = length
        while remaining > 0:
            data = await anyio.to_thread.run_sync(fp.read, min(chunk, remaining))
            if not data:
                break
            remaining -= len(data)
            yield data
```

同步 `read` 必须丢进线程池，否则磁盘一慢，整个事件循环跟着停摆。

### 416 的语义

区间越界（`start >= size`）必须返回 416，并带上 `Content-Range: bytes */{size}`。

少了这个头，客户端不知道真实长度，重试逻辑会陷入死循环。

### 用 curl 验证

```bash
# 只取前 1MB，看是否 206
curl -sI -H "Range: bytes=0-1048575" https://api.example.com/files/demo.zip
# 断点续传：-C - 自动从本地已有长度接着下
curl -C - -o demo.zip https://api.example.com/files/demo.zip
# 故意越界，应返回 416
curl -sI -H "Range: bytes=999999999-" https://api.example.com/files/demo.zip
```

三行命令覆盖了 206、续传、416 三条分支，改完 Range 逻辑先跑这个再谈别的。

## 分片上传的落盘与合并

单请求上传 2GB 在弱网下几乎不可能成功，工业界的答案是分片：初始化、逐片上传、最后合并。

S3 的 `CreateMultipartUpload / UploadPart / CompleteMultipartUpload` 就是这套模型。

```python
@router.post("/uploads/{uid}/parts/{idx}")
async def put_part(uid: str, idx: int, request: Request):
    part_dir = UPLOAD_ROOT / uid
    tmp = part_dir / f"{idx}.part"
    total, digest = 0, hashlib.sha256()
    with tmp.open("wb") as fp:
        async for chunk in request.stream():
            total += len(chunk)
            if total > PART_LIMIT:
                raise HTTPException(413, "part too large")
            digest.update(chunk)
            fp.write(chunk)
    (part_dir / f"{idx}.json").write_text(
        json.dumps({"size": total, "sha256": digest.hexdigest()}))
    return {"index": idx, "size": total}
```

### 临时目录布局

`uploads/<upload_id>/` 下按 `0.part`、`1.part` 编号，每片配一个同名 json 记录大小与哈希。

编号必须连续。合并前先检查 `0..n-1` 是否齐全，缺一片就让客户端补传，而不是自己猜。

### 幂等写入与清理

同一索引重复上传直接覆盖，天然幂等，客户端重试不用特殊处理。

合并时顺序拼接，再做一次整体哈希，最后原子 rename 到正式路径，避免半成品被读到。

临时目录要有 TTL 清理任务，否则被放弃的上传会一直占着磁盘，而且是无声地占。

```python
def finalize(uid: str, dst: Path) -> str:
    part_dir = UPLOAD_ROOT / uid
    idxs = sorted(int(p.stem) for p in part_dir.glob("*.part"))
    if idxs != list(range(len(idxs))):
        raise HTTPException(409, "missing parts")
    digest, tmp = hashlib.sha256(), dst.with_suffix(dst.suffix + ".tmp")
    with tmp.open("wb") as out:
        for i in idxs:
            with (part_dir / f"{i}.part").open("rb") as fp:
                for block in iter(lambda: fp.read(1 << 20), b""):
                    digest.update(block)
                    out.write(block)
    os.replace(tmp, dst)
    return digest.hexdigest()
```

合并阶段是唯一会同时读所有分片的时刻，所以要给它单独的磁盘水位告警。

并发上传同一个 `uid` 的两片时，`idx` 的唯一性靠文件系统保证，不要用"先查后写"，那中间有竞态窗口。

## 背压究竟发生在哪一层

这是最容易被"异步"两个字骗过去的地方。

`async for chunk in request.stream()` 拿到的是网络到达的数据。你快它就快，你慢内核缓冲区就满，TCP 窗口收缩，真正的背压成立。

但 `UploadFile` 不一样：multipart 解析器在把对象交给你之前，已经把它写进了 spool 文件。

也就是说，背压发生在"解析器写盘"那一层，而不是你的业务循环里。

这意味着客户端上传再快也打不爆内存，最多把 /tmp 打爆。

反过来，如果你绕过 `UploadFile` 直接用 `request.stream()`，背压就回到了自己的循环里，写盘慢一点，TCP 窗口会替你限速。

### 真正的阻塞点在哪

`await file.read()` 是线程池里的同步读，`fp.write` 用同步文件对象时同样跑在线程池。

真正会卡住事件循环的，是 `StreamingResponse` 里那个同步生成器——它在事件循环线程里直接做磁盘读。

大文件场景下，一个朴素的 `for line in fp` 就能让整个 worker 卡住几十毫秒，并发一上来就是雪崩。

### 流式传输的代价

流式不是免费午餐。它把"一次性大内存"换成"长时间占用连接"，对超时和并发数更敏感。

限速也只能靠 `await asyncio.sleep()` 制造延迟，这会占用 worker 的时间片，所以限速应该尽量放在 nginx 层。

压测时不要只看 QPS，要看 P99 的连接存活时间。流式接口的瓶颈通常不是吞吐，而是同时挂着的连接数。

## 下载限速该放在哪一层

限速的本质是主动制造等待，位置选错，代价会翻好几倍。

最外层是 nginx 的 `limit_rate`，它按连接限制发送速率，不占 worker 时间片，是下载限速的首选。

应用层只能在块之间插 `await asyncio.sleep()`，代价是一个慢连接长时间占着一个 worker 槽位。

上传方向更麻烦：你无法阻止客户端发得快，只能读得慢，让内核缓冲区填满后反压回去。

| 位置 | 下载限速 | 上传限速 | 代价 |
| --- | --- | --- | --- |
| nginx `limit_rate` | 原生支持 | 不支持 | 几乎为零 |
| 应用层 sleep | 可用 | 只能间接 | 占用连接与 worker |
| 令牌桶加队列 | 精确 | 精确 | 实现复杂 |

需要按用户配额精确限速时才值得引入令牌桶；单纯防打满带宽，`limit_rate` 就够了。

## 反向代理的几道隐形墙

应用层调通了，上线还是 413，九成是 nginx 在前面挡着。

```yaml
location /api/upload {
    client_max_body_size 4g;          # 默认 1m，超了直接 413
    client_body_buffer_size 1m;       # 超过就落临时文件
    client_body_timeout 300s;
    proxy_request_buffering off;      # 边收边转，省磁盘
    proxy_read_timeout 300s;
    proxy_send_timeout 300s;
}
location /api/download {
    proxy_buffering off;              # 流式下发不被攒着
    proxy_max_temp_file_size 0;
}
```

### 三种超时各管什么

`client_body_timeout` 管客户端发请求体的间隔，`proxy_read_timeout` 管上游多久没吐数据，`send_timeout` 管发给客户端的两段写之间。

三个都设成 60s，一个慢速上传会在传到一半时被切断，而错误信息往往只显示 504，非常难查。

另一个常见混淆是状态码：body 超限是 413，上游超时是 504，上游连接被重置才是 502，三者排查方向完全不同。

先把 nginx 的 error.log 打开，看清是哪一类再去改配置，能省掉一半时间。

### 让 nginx 直接发文件

鉴权交给应用，传输交给 nginx，用 `X-Accel-Redirect` 指向一个 `internal` 的 location，性能最好。

这条路径下 Range、缓存、限速全部由 nginx 负责，应用只回一个头，不再碰字节流。

## 类型嗅探与存储的边界

后缀名是用户给的，魔数是文件自己说的。安全判断只信后者。

```python
MAGIC = {
    b"%PDF-": "application/pdf",
    b"\x89PNG\r\n\x1a\n": "image/png",
    b"\xff\xd8\xff": "image/jpeg",
    b"PK\x03\x04": "application/zip",
}

def sniff(head: bytes) -> str | None:
    for sig, mime in MAGIC.items():
        if head.startswith(sig):
            return mime
    return None
```

### 为什么优先看魔数

把 `.exe` 改名成 `.jpg` 是最古老的绕过手法，只看扩展名的校验形同虚设。

读前 8 个字节就能挡掉大部分误传，代价可以忽略，而且不用引入 libmagic 这种系统依赖。

`PK\x03\x04` 只能说明是 zip 容器，docx、xlsx、jar 全是它，需要再解一层看内部结构才能定性。

还有一种情况：文件本身合法，但传输中被截断。魔数对得上，解压却失败，这类只能靠完整性校验兜底。

所以嗅探负责"像不像"，哈希负责"全不全"，两者不能互相替代。

### 不要放在 webroot

上传目录绝不能落在静态资源根下，否则一个上传的 `.html` 就是同源 XSS，一个 `.php` 就是远程执行。

正确做法是存到 webroot 之外，用随机对象键命名，下载一律经过应用鉴权或 `internal` 转发。

文件名只用于展示，拼接路径时必须做 `basename` 与白名单双重处理，`../` 是最常见的越权入口。

### 扫毒放在合并之后

分片上传时逐片扫毒没有意义，合并后的文件才是攻击面。合并完成、原子落盘之前，把整文件流式喂给 clamd 的 INSTREAM。

命中就移到隔离目录并记录哈希，不要直接删除——取证和申诉都需要原始样本。

## 六个坑与一份验收清单

下面六个坑，每一个我都在真实项目里见过，且都不报错，只是行为不对。

它们的共同点是：本地小文件永远复现不了，只有真实用户的真实体积才会触发。

| 坑 | 表象 | 根因 | 处理 |
| --- | --- | --- | --- |
| 用 bytes 接大文件 | 偶发 OOMKilled | 整体读入内存 | 改 UploadFile |
| 读完才校验大小 | 磁盘被写满 | 先落盘后判断 | 边读边计数 |
| 中文名乱码 | 下载名变成 `%E4%B8` | 缺 `filename*` | RFC 5987 双写 |
| Range 返回 200 | 断点续传失效 | 未处理区间 | 手写 206 |
| nginx 413 | 本地正常线上失败 | 默认 1m 限制 | 调 `client_max_body_size` |
| 上传目录可执行 | 被传 webshell | 目录在 webroot 内 | 移出并禁执行 |

### 上线前的验收清单

- 上传接口参数是 `UploadFile`，且全程没有无参 `read()`。
- 分块大小固定，超限立即 413 并清理半成品。
- 服务端重算哈希，与客户端声明比对。
- 下载响应带 `Accept-Ranges`，206 带 `Content-Range`，越界返回 416。
- 中文文件名同时给 `filename` 与 `filename*`。
- 分片编号连续校验，合并原子落盘，临时目录有 TTL。
- nginx 的 body 限制、三个超时、`proxy_buffering` 都按链路调过。
- 类型判断以魔数为准，存储目录在 webroot 之外，合并后扫毒。

### 把上限写进代码

文件传输的难点从来不在"能不能传"，而在"传崩的时候，内存、磁盘、连接三者谁先倒下"。

把这三个资源的上限写进代码，比任何压测都可靠。
