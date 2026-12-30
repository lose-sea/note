# FastAPI 大文件分块流式上传解析：SpooledTemporaryFile 与哈希校验

> 在高并发 Web 服务架构中，大文件上传若采用整包缓冲模式，极易引发应用进程内存急剧膨胀甚至触发 OOM 终止。系统梳理 FastAPI 底层的 Multipart 解析机制、Starlette 的 SpooledTemporaryFile 溢写策略，以及边读边算的增量哈希校验链路，是设计可控内存占用的大文件接入层的重要前提。

## 一、大文件上传的内存瓶颈与流式模型

Web 接口接收客户端上传的二进制载荷时，数据在网络套接字、反向代理缓冲、ASGI 服务器与应用框架之间逐层流转。若某一层选择将完整请求体加载至内存后再交给业务逻辑处理，并发量上升时内存需求将呈线性放大，进而突破容器配额限制。

### 1.1 整包缓冲与流式读取差异

在最简单的路由实现中，若将参数声明为 `bytes` 类型，FastAPI 会指示底层框架在进入路由函数之前把整个请求体读入内存字节串。这种写法仅适用于头像、配置片段等百 KB 级小型载荷，一旦面对数百 MB 或数 GB 的媒体与归档文件，单次请求就会独占大量堆内存。

相比之下，流式读取模型要求服务端按固定大小的缓冲区（例如 256 KB 或 1 MB）分批拉取数据。每读取一个数据块，服务端立即将其写入目标存储句柄并更新校验状态，随后释放该块缓冲区，从而把单连接的内存峰值压低到常数级别。

```mermaid
flowchart LR
    A["客户端分块发送 (Multipart)"] --> B["反向代理透传 (关闭请求缓冲)"]
    B --> C["ASGI 与 python-multipart 解析"]
    C --> D{"累计字节是否超过阈值"}
    D -- "未超过 (<=1MB)" --> E["暂存内存缓冲区"]
    D -- "已超过 (>1MB)" --> F["自动溢写磁盘临时文件"]
    E --> G["应用层循环 read(chunk_size)"]
    F --> G
    G --> H["同步更新 SHA-256 与顺序落盘"]
    H --> I["比对请求头摘要并返回结果"]
```

### 1.2 表单解析生命周期阶段

当客户端以 `multipart/form-data` 协议提交文件时，FastAPI 本身并不直接解析 HTTP 原始字节流，而是委托底层的 Starlette 与 `python-multipart` 库完成状态机切分。在请求进入路由处理函数之前，表单解析器已经启动并按边界分隔符逐段扫描数据流。

整个生命周期大致分为四个阶段：边界识别与头部解析、临时存储写入、路由句柄移交以及请求结束后的资源清理。只有理解临时存储写入发生的时间点，才能准确判断为何部分场景下路由函数还未执行，磁盘 I/O 或内存增长已经出现。

### 1.3 内存占用假设推演对比

为量化不同接入策略的资源差异，以下基于一组假设输入进行推导演示：假设单个上传文件大小为 2 GB，网关允许 50 个并发上传连接同时处于传输阶段，应用层每次读取分块设定为 1 MB。

若采用 `bytes` 整包接收模型，理论峰值内存需求为 50 乘以 2 GB，即高达 100 GB，普通微服务容器必然触发内存溢出。若采用默认 1 MB 阈值的 `SpooledTemporaryFile` 配合 1 MB 分块循环读取，内存占用集中在临时文件缓冲与读取切片，单连接约 2 MB，50 并发的理论应用内存峰值约为 100 MB，但会伴随 100 GB 规模的临时磁盘读写。

| 接入处理模式 | 内存占用特征 | 磁盘 I/O 特征 | 适用载荷量级 | 核心风险点 |
| --- | --- | --- | --- | --- |
| 整包 Bytes 参数接收 | 与文件大小成正比 | 无额外临时文件 | 10 MB 以内小文件 | 高并发极易触发 OOM |
| 默认 UploadFile 溢写 | 单连接上限约 1 MB | 解析与转存两次落盘 | 10 MB 至 2 GB | 临时目录空间耗尽 |
| 原始 Request.stream 读取 | 仅占固定 chunk 缓冲区 | 仅业务落盘一次写入 | GB 级超大文件 | 需自行解析边界或纯流 |
| 客户端直传对象存储 | 应用进程几乎零负载 | 不经过业务服务器磁盘 | TB 级海量媒体文件 | 需额外维护预签名权限 |

## 二、临时文件溢写机制与阈值配置

FastAPI 提供的 `UploadFile` 封装了 Starlette 的同名实现，其底层核心文件对象正是 Python 标准库 `tempfile` 模块中的 `SpooledTemporaryFile`。该组件通过双阶段存储机制，在小文件性能与大文件安全性之间取得平衡。

### 2.1 内存阈值与磁盘切换

`SpooledTemporaryFile` 在初始化时接收一个 `max_size` 参数。当写入的数据总量未超过该阈值时，所有字节保存在内存中的 `io.BytesIO` 对象内，省去了系统调用与磁盘寻址开销，使小文件上传具备极高的吞吐效率。

一旦某次写入导致累计长度突破 `max_size`，组件内部会自动触发 `rollover` 操作。系统会创建一个匿名的真实磁盘临时文件，将此前内存中的字节完整刷新到磁盘，随后的所有追加写入均直接指向该磁盘文件描述符，并释放原有的内存缓冲区。

```python
import tempfile

# 演示 SpooledTemporaryFile 在 1 MiB 阈值前后的状态切换
THRESHOLD_BYTES = 1024 * 1024

with tempfile.SpooledTemporaryFile(max_size=THRESHOLD_BYTES, mode="w+b") as spool:
    spool.write(b"a" * (512 * 1024))
    in_memory_before = not spool._rolled

    spool.write(b"b" * (600 * 1024))
    in_memory_after = not spool._rolled

    print(f"写入 512KB 时处于内存: {in_memory_before}")
    print(f"累计 1112KB 时仍处内存: {in_memory_after}")
```

### 2.2 常见参数默认值剖析

在 Starlette 与 FastAPI 的当前主流版本中，`UploadFile` 默认将 `spool_max_size` 设为 1 MB（即 `1024 * 1024` 字节）。这意味着只要上传文件超过 1 MB，在路由函数开始执行 `await file.read()` 之前，表单解析器就已经在磁盘上生成了临时文件。

这一机制经常引发一个认知误区：即便在路由中编写了分块流式读取逻辑，大文件在进入路由前仍会经历一次临时落盘，而路由内的转存又会产生第二次磁盘写入。通过检查 `UploadFile.file._rolled` 布尔属性即可判断当前请求是否已经触发了磁盘溢写切换。

对于超过 1 MB 的上传请求，若业务容器对 `/tmp` 目录未分配足够空间，即使路由函数尚未执行 `await file.read()`，并发上传仍可能触发磁盘写满错误。在设计架构容量时，必须将框架解析层的这次前置落盘计入磁盘 IOPS 与空间配额预算之中。

### 2.3 临时目录与权限隔离

Python 标准库的 `tempfile` 模块默认按 `TMPDIR`、`TEMP`、`TMP` 环境变量顺序检索临时文件目录，若均未设置则回退到系统的 `/tmp`。在容器化部署环境中，根文件系统与 `/tmp` 往往共享较小的可写层配额，或者在启用只读根文件系统安全策略后根本不可写。

因此，生产部署时应为上传服务挂载独立的持久化临时卷或大容量节点本地盘，并通过环境变量 `TMPDIR` 显式指向该目录。同时应当限制目录权限为 `0700`，确保仅有应用运行用户具备读写能力，防止同宿主机其他进程窥探临时上传片段。

## 三、异步分块流式读取核心实现

当 `UploadFile` 进入 FastAPI 路由后，应用层的核心任务是以可控节奏将数据从临时句柄转移至最终存储介质（如本地归档盘、NAS 或对象存储分片接口），同时避免阻塞事件循环。

### 3.1 分块大小与背压平衡

分块大小（`chunk_size`）的取值直接决定了内存占用与系统调用频率的折中关系。若分块过小（例如 4 KB），每次读取和写入都会产生频繁的用户态与内核态切换，以及异步协程调度开销，导致 CPU 利用率升高而吞吐受限。

若分块过大（例如 64 MB），虽然减少了调用次数，但每次分配和持有的字节对象都会长期占据内存，并在高并发场景下重新放大峰值内存。在常规千兆或万兆内网环境下，通常将异步流式分块设为 512 KB 至 4 MB 之间。

### 3.2 异步文件句柄封装

`UploadFile.read(size)` 是一个异步方法，但其底层对于已溢写到磁盘的文件，默认通过 Starlette 的线程池执行阻塞式 `file.read()` 包装，以避免直接卡死主事件循环。同理，在将分块写入本地目标路径时，也不应直接使用同步的 `open()` 进行写盘。

引入 `aiofiles` 库可以将磁盘写入同样委托给独立的线程池执行器，配合 `while` 循环逐块读取与异步刷盘，确保 FastAPI 在处理大文件传输期间依然能稳定响应其他健康检查与短平快接口请求。

```python
from pathlib import Path
import aiofiles
from fastapi import FastAPI, UploadFile

app = FastAPI()
CHUNK_SIZE = 1024 * 1024
UPLOAD_DIR = Path("/data/uploads")

@app.post("/stream-save")
async def stream_save(file: UploadFile) -> dict[str, int | str]:
    """按固定分块流式转存文件并控制内存。"""
    UPLOAD_DIR.mkdir(parents=True, exist_ok=True)
    target = UPLOAD_DIR / Path(file.filename or "unnamed.bin").name
    total = 0
    async with aiofiles.open(target, "wb") as out:
        while chunk := await file.read(CHUNK_SIZE):
            total += len(chunk)
            await out.write(chunk)
    return {"filename": target.name, "size": total}
```

### 3.3 客户端中断异常清理

大文件传输耗时较长，传输过程中经常出现客户端主动取消、网络闪断或网关超时断开等情况。如果服务端缺乏完整的异常清理机制，不仅磁盘上会残留大量半截垃圾文件，未关闭的 `UploadFile` 临时句柄也可能导致磁盘空间无法立即释放。

规范的实现必须借助 `try...except...finally` 结构：在写入开始前先将字节流落盘至带有 `.part` 后缀的临时目标路径；只有全部循环正常结束并完成校验后，才执行原子重命名 `replace`。

在流式读取过程中还应实时累计已写入字节数并与阈值 `max_bytes` 比对，一旦超出限制立即中断读取循环并抛出 `HTTP 413` 错误。异常捕获分支负责删除 `.part` 半成品文件，而 `finally` 块则确保 `await file.close()` 必定被执行，从而第一时间回收底层临时文件描述符。

## 四、边读边算的增量哈希校验设计

在传输数百 MB 以上的大文件时，网络丢包、代理截断或客户端意外崩溃都可能造成文件内容损坏。若仅依靠 TCP 校验和与 HTTP Content-Length 长度比对，无法察觉数据内容篡改或静默比特翻转，因此需要在应用层引入端到端密码学哈希校验。

### 4.1 增量摘要算法原理

如果等待整个文件落盘完成后再重新从磁盘读取一遍计算 SHA-256，不仅会使总处理耗时翻倍，还会产生额外的全量磁盘读 I/O。更合理的工程实践是采用增量摘要模式，在流式接收的同一次内存循环中完成哈希更新。

Python 标准库 `hashlib` 提供的哈希对象支持多次调用 `update(chunk)` 方法。每次从 `UploadFile` 读取到新的字节切片后，应用层同时执行两步操作：将该切片送入 `hasher.update(chunk)`，并将其异步写入磁盘文件。整个文件传输结束时，调用 `hasher.hexdigest()` 即可零额外磁盘读开销地获取完整摘要。

### 4.2 请求头校验与摘要比对

客户端在发起上传前应先在本地计算好完整文件的摘要值，并通过自定义请求头（例如 `X-Content-SHA256`）随请求一并发送给服务端。服务端接收完所有数据块后，使用常数时间比较函数 `hmac.compare_digest` 将服务端计算出的摘要与请求头声明值进行严格核对。

若两者一致，方可将 `.part` 临时文件原子转正为最终文件并返回成功响应；若摘要不匹配，说明传输过程发生数据损坏或头部伪造，服务端必须立即删除已落盘文件并返回 `HTTP 400` 或 `422` 状态码通知客户端重试。

```python
import hashlib, hmac
from pathlib import Path
import aiofiles
from fastapi import Header, HTTPException, UploadFile

async def verify_and_save(
    file: UploadFile, dest: Path,
    expected: str = Header(..., alias="X-Content-SHA256"),
) -> str:
    h, tmp = hashlib.sha256(), dest.with_suffix(".part")
    try:
        async with aiofiles.open(tmp, "wb") as out:
            while chunk := await file.read(1 << 20):
                h.update(chunk)
                await out.write(chunk)
        digest = h.hexdigest()
        if not hmac.compare_digest(digest, expected.strip().lower()):
            raise HTTPException(400, "SHA-256 mismatch")
        tmp.replace(dest)
        return digest
    except Exception:
        tmp.unlink(missing_ok=True)
        raise
```

### 4.3 常见哈希算法选型

在具体项目落地时，需要结合安全强度、硬件指令集支持以及兼容生态选择摘要算法。虽然 MD5 计算极快且历史遗留系统普遍采用，但由于其已存在成熟的碰撞攻击构造方法，不再建议用于防篡改场景。

| 算法名称 | 摘要位数 | 抗碰撞安全性 | 计算吞吐特性 | 典型适用场景 |
| --- | --- | --- | --- | --- |
| MD5 | 128 位 | 已攻破，不抗碰撞 | 极高，无加密安全保证 | 仅用于非对抗性偶然传输错位检测 |
| SHA-1 | 160 位 | 存在碰撞风险 | 较高 | 历史老旧系统兼容，新系统不推荐 |
| SHA-256 | 256 位 | 高，行业通用标准 | 高，现代 CPU 支持 SHA-NI | 跨平台一致性校验、对象存储对接 |
| BLAKE2b | 512 位可变 | 高，密码学安全 | 极高，64 位架构常快于 SHA-256 | 内部微服务高速大数据流水线校验 |

## 五、多级代理缓冲与超时链路协同

在真实生产拓扑中，FastAPI 极少直接暴露于公网，前方通常部署 Nginx、Envoy 或云厂商负载均衡器。若反向代理层默认开启了请求体缓冲，应用层无论怎样优化分块流式读取，整体链路依然会陷入瓶颈。

### 5.1 反向代理缓冲开关控制

以 Nginx 为例，默认配置下的 `proxy_request_buffering` 为 `on`。这意味着 Nginx 会先把客户端上传的几个 GB 数据全部缓存在代理节点的本地磁盘临时区，直到最后一个字节到达后，才开始向上游 Uvicorn 建立连接并转发数据。

这种行为在上传大文件时会带来双重问题：代理节点自身磁盘可能被快速打满，且上游 FastAPI 在客户端传输阶段完全处于空闲等待，待代理全量转发时又会瞬间承受高并发突发冲击。在大文件专用上传路由中，应当显式将 `proxy_request_buffering` 设为 `off`，同时调整 `client_max_body_size` 放行合法载荷上限。

```nginx
location /api/v1/files/stream-save {
    client_max_body_size 2048m;
    proxy_request_buffering off;
    proxy_http_version 1.1;

    proxy_connect_timeout 10s;
    proxy_send_timeout 300s;
    proxy_read_timeout 300s;

    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_pass http://fastapi_upload_upstream;
}
```

### 5.2 网关与Worker超时配置

大文件上传耗时长，如果反向代理的读取超时（`proxy_read_timeout`）或发送超时（`proxy_send_timeout`）仍保持默认的 60 秒，一旦客户端带宽较低或服务端处理稍有延迟，连接就会被网关强制切断并返回 `504 Gateway Timeout`。

同样需要注意 ASGI 服务器本身的保活与超时参数。Uvicorn 与 Gunicorn（配合 `uvicorn.workers.UvicornWorker`）在默认配置下，如果 Worker 进程内部进行阻塞式操作超过 30 秒未响应心跳，Gunicorn 主进程会误判该 Worker 假死并将其强杀重启。

为了保证传输稳定性，应当把网关超时、`--timeout-keep-alive` 与 Worker 超时按“客户端最慢预期速率”联动调大，并坚持在路由内部使用异步 I/O 避免阻塞主线程心跳。

### 5.3 容器挂载卷容量规划

即便应用层与代理层均已调整好流式参数，容器编排平台的临时存储配额仍可能成为隐形触发点。在 Kubernetes 环境中，若 Pod 未声明独立的 `emptyDir` 或持久卷，`/tmp` 写入会直接消耗节点的 `ephemeral-storage` 配额，一旦超限会触发 Pod 被驱逐重建。

通过显式挂载具备 `sizeLimit` 约束的本地卷，并将 `TMPDIR` 指向该挂载路径，既可以避免上传流量挤爆宿主机根分区，也能将临时文件的容量上限纳入可监控指标范围。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fastapi-uploader
spec:
  template:
    spec:
      containers:
        - name: api
          image: registry.example.com/fastapi-uploader:1.0.0
          env:
            - name: TMPDIR
              value: "/var/tmp/upload-spool"
          volumeMounts:
            - name: spool-vol
              mountPath: /var/tmp/upload-spool
      volumes:
        - name: spool-vol
          emptyDir:
            sizeLimit: 10Gi
```

## 六、断点续传与分片上传架构演进

单连接分块流式上传虽然解决了服务端内存爆炸问题，但它依然受制于单个长连接的生命周期稳定性。当文件体量进一步增大或用户处于不稳定无线网络时，架构需要向主动分片与断点续传演进。

### 6.1 单连接流式适用边界

单连接流式传输的核心假设是：TCP 连接在完整传输期间保持不断开。对于数百 MB 以内、传输耗时在数分钟内且网络环境相对稳定的内网或宽带场景，单连接分块流式具有实现简单、协议开销小的显著优势。

然而，当文件大小达到数 GB 甚至数十 GB，或者客户端位于弱网移动端时，任何一次网络抖动都会导致长达数十分钟的传输进度全部作废。此时单连接模式已不再经济，必须将大文件拆分为多个独立的 HTTP 小请求。

### 6.2 分片上传协议与状态表

标准分片上传通常包含三个接口阶段：初始化上传任务获取全局 `upload_id`、并发或顺序上传固定编号的分片（例如每片 5 MB）、以及所有分片就绪后触发服务端合并与总摘要校验。

为了支持客户端在断网重连后查询哪些分片已经成功落盘，服务端需借助数据库或 Redis 持久化上传会话状态与已完成分片集合。以下 SQL 结构展示了会话主表与分片明细表的基础设计，通过联合唯一索引防止重复分片写入冲突。

```sql
CREATE TABLE upload_sessions (
    upload_id      VARCHAR(64) PRIMARY KEY,
    filename       VARCHAR(255) NOT NULL,
    total_size     BIGINT NOT NULL,
    chunk_size     INT NOT NULL,
    expected_sha256 CHAR(64) NOT NULL,
    status         VARCHAR(16) NOT NULL DEFAULT 'INIT',
    created_at     TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE upload_chunks (
    id             BIGSERIAL PRIMARY KEY,
    upload_id      VARCHAR(64) NOT NULL,
    chunk_index    INT NOT NULL,
    chunk_sha256   CHAR(64) NOT NULL,
    byte_length    INT NOT NULL,
    UNIQUE (upload_id, chunk_index)
);
```

### 6.3 并发分片合并校验

客户端把全部编号分片提交完成后，再调用合并接口。服务端按 `chunk_index` 升序依次打开各分片文件，采用流式读取逐片追加写入目标文件，并在合并循环中同步计算整包文件的 SHA-256。

合并校验通过后，将 `upload_sessions` 状态更新为 `COMPLETED`，并异步清理分片临时目录；若发现缺失分片或总摘要不符，则返回明确缺口索引或校验错误，允许客户端仅重传受损分片而无需推倒重来。

## 七、上传链路可观测性与限流防护

文件上传接口直接对外暴露磁盘写入与带宽消耗能力，若缺乏边界保护与可观测指标，极易成为拒绝服务攻击或恶意载荷投递的入口。

### 7.1 速率限制与大小熔断

仅在反向代理配置 `client_max_body_size` 并不足够，内部调用或绕过网关的请求仍可能发送超大流。FastAPI 应用层必须在流式读取循环中实时累加 `written` 字节数，一旦超出业务允许上限即刻抛出 `HTTP 413` 中断连接，而不能等到文件全部接收完毕才去校验总长度。

此外，针对单个客户端 IP 或用户令牌应配置并发上传连接数上限，防止恶意客户端同时开启上百个慢速上传连接占满磁盘临时空间与 Worker 线程池。

### 7.2 魔数校验与MIME识别

HTTP 请求头中的 `Content-Type` 以及文件名后缀均可由调用方任意伪造，完全不具备安全校验价值。如果服务端直接信任后缀名并将其落盘后暴露静态访问，攻击者可能上传伪装为图片的可执行脚本或恶意文档。

稳健的校验策略是在读取第一个数据块（前 512 字节）时提取文件头部魔数（Magic Number），结合 `python-magic` 或白名单字节签名确认真实文件类型。若真实魔数与声明类型不符，应在首块读取阶段立即中止后续传输，避免无效消耗带宽与磁盘。

### 7.3 关键指标与日志采集

完善的上传接口应当输出结构化的审计日志与时序指标，覆盖单次传输字节数、服务端耗时、校验结果状态码以及临时文件磁盘使用率。将这些信息统一输出为 JSON 格式日志，方便日志系统检索异常中断根因并触发容量预警。

```json
{
  "event": "file_upload_completed",
  "upload_id": "9f8c2a1e4b7d",
  "filename": "dataset-2026.tar.zst",
  "content_bytes": 536870912,
  "chunk_size_bytes": 1048576,
  "sha256_verified": true,
  "duration_ms": 4820,
  "status": 200
}
```

## 八、核心技术要点与上线检查清单

大文件上传看似只是常规的表单接口开发，实则横跨网络协议、代理缓冲、临时存储调度、异步事件循环与密码学校验等多个技术层面。只有全链路对齐参数与异常保护逻辑，才能在有限硬件资源下保障服务稳定运行。

### 8.1 架构设计核心要点

1. **杜绝整包内存加载**：大文件接口一律使用 `UploadFile` 分块循环读取或原生 `Request.stream()`，严禁使用 `bytes` 参数类型直接承接大载荷。
2. **认清溢写机制开销**：Starlette 默认在 1 MB 时触发 `SpooledTemporaryFile` 落盘，路由读取前的表单解析已产生磁盘写入，需合理规划临时目录挂载容量。
3. **单次循环兼顾校验**：在流式落盘循环中同步调用 `hashlib.sha256().update()`，通过请求头摘要与 `hmac.compare_digest` 实现零额外读盘成本的完整性验证。
4. **上下游流式对齐**：关闭 Nginx `proxy_request_buffering` 并同步调大代理超时与容器存储限额，避免反向代理成为新的单点瓶颈。
5. **异常原子清理机制**：使用 `.part` 临时后缀配合 `try...except...finally` 与定时清理任务，确保断连、超时与校验失败不遗留孤儿文件。

### 8.2 生产上线前检查清单

在服务正式接入线上流量前，可通过以下命令组合在测试环境构造大文件并验证端到端流式上传与校验拒绝分支是否按预期生效：

```bash
# 生成 50 MiB 随机测试文件并计算本地 SHA-256
dd if=/dev/urandom of=/tmp/sample.bin bs=1M count=50 status=none
HASH=$(sha256sum /tmp/sample.bin | awk '{print $1}')

# 正确摘要请求应返回 200，篡改摘要应返回 400
curl -s -o /dev/null -w "匹配校验状态码: %{http_code}\n" \
  -H "X-Content-SHA256: $HASH" \
  -F "file=@/tmp/sample.bin" http://127.0.0.1:8000/verify-and-save

curl -s -o /dev/null -w "篡改校验状态码: %{http_code}\n" \
  -H "X-Content-SHA256: 0000000000000000" \
  -F "file=@/tmp/sample.bin" http://127.0.0.1:8000/verify-and-save
```

同时对照下表逐项核验运行时配置与防护阈值，确保各项隔离与熔断措施均已落地生效：

| 检查维度 | 目标配置要求 | 风险防范目的 | 验收方式 |
| --- | --- | --- | --- |
| 临时目录隔离 | 配置 `TMPDIR` 至独立大容量挂载卷 | 防止 `/tmp` 写满拖垮容器根分区 | 检查容器环境变量与挂载容量 |
| 代理请求缓冲 | 大文件路由设置 `proxy_request_buffering off` | 避免代理节点全量缓冲引发延迟与爆盘 | 审查网关配置并抓包验证透传 |
| 体积与速率熔断 | 流式循环内实时校验 `max_bytes` 上限 | 阻断恶意超大流或伪造长度请求 | 构造超限测试包验证立即返回 413 |
| 摘要强校验 | 强制校验 `X-Content-SHA256` 并删除失败残片 | 拦截传输损坏与非完整文件落盘 | 篡改请求头摘要验证 400 与无残留 |
| 孤儿文件回收 | `.part` 原子重命名叠加周期性过期清理 | 消除异常断连长期积累的磁盘泄露 | 模拟传输中断后检查临时目录状态 |
