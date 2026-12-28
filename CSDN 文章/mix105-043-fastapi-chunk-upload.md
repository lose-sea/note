# FastAPI 分片上传与秒传实战：哈希校验、断点续传与对象存储

> 上周线上一个 2.3GB 的固件包上传把网关打出了 504，单次 `multipart/form-data` 不仅吃光连接超时预算，失败后用户还得从零重传。本文结合我在生产环境落地的 FastAPI 分片上传与秒传方案，拆解哈希校验、断点续传与对象存储直传的完整落地细节。

## 一、从单次上传到分片架构演进

### 1.1 单次上传的瓶颈
早期文件体积集中在几 MB 以内，客户端直接 POST 一个 `UploadFile` 就能解决。但业务扩展到模型权重、打包固件和音视频素材后，单文件动辄 500MB 到 3GB。

单次上传的致命问题不在带宽，而在失败代价和内存峰值。一旦传到 95% 时遇到网络闪断或 Nginx 60 秒超时，前面的流量全部白费，重试还会在出口侧形成二次风暴。

我那次事故中，网关代理层超时是 60 秒，而一名测试同事传 2.3GB 包到 92% 时超时重试，连发五次后直接占满了出口带宽。更糟的是，部分客户端一口气把整个文件缓存在内存里，服务端容器迅速逼近内存上限。

另外在快速迭代的研发环境里，单次上传还会把慢连接占用拉得非常长。一个 2GB 文件在 5Mbps 上行网络下要传将近 55 分钟，这期间连接池、会话表、日志管道全被一个请求长期缠住。

### 1.2 分片与秒传核心流程
完整方案包含四个阶段：初始化会话、秒传判定或分片直传、分片核验合并、对象存储归档。将大文件切片后每次请求只传 2MB 到 8MB，单次超时风险骤降。

当多个用户上传同一份镜像或素材时，先算文件级 SHA-256，服务端发现对象存储已存在同名摘要，直接绑定业务记录并返回秒传结果，连一个字节都不用再传。

```mermaid
flowchart TD
    A[客户端计算文件 SHA-256] --> B[POST /upload/init]
    B --> C{对象存储是否已有 Hash?}
    C -- 命中秒传 --> D[直接返回 file_id 与 url]
    C -- 未命中但存在会话 --> E[返回已上传分片列表 parts]
    C -- 全新上传 --> F[返回 upload_id 与缺失分片列表]
    E --> G[浏览器并发 PATCH 分片]
    F --> G
    G --> H[POST /upload/complete]
    H --> I{流式合并并校验 Hash}
    I -- 校验失败 --> J[删临时文件并返回重试]
    I -- 校验通过 --> K[转存对象存储并更新状态]
```

这套流程把“不可控的大传输”拆成了可观测的小状态。即使中途断网，只要已落盘的分片仍在有效期，续传只需补齐缺失编号即可。

在实际落地时，我还把文件上传与业务表单解耦成两步：第一步先拿到稳定的 `file_id` 与 `object_key`，第二步才提交业务元数据。这样草稿箱编辑、附件替换和多端并发上传互不阻塞，重传也不会污染已落库的业务单据。

对比早期直传方案与分片方案，我在压测环境用 1.5GB 文件、30% 丢包模拟做了对照，结论非常直观：

| 维度 | 单次表单上传 | 服务端代理分片 | 对象存储预签名直传 |
|---|---|---|---|
| 1.5GB 耗时 | 平均 148s | 平均 104s | 平均 62s |
| 闪断恢复能力 | 必须从 0% 重来 | 从断点分片续传 | 从断点分片续传 |
| 应用服务器内存 | 峰值约 2.1GB | 稳定低于 64MB | 稳定低于 32MB |
| 公网带宽占用 | 双倍转发 | 双倍转发 | 仅信令开销 |
| 秒传支持 | 不支持 | 支持 | 支持 |

## 二、前端分片策略与哈希计算方案

### 2.1 分片大小与并发度
分片不能太小也不能太大。按我的实测经验，移动端弱网推荐 `2MB`，桌面端和专线内网推荐 `5MB` 或 `8MB`，单文件分片数控制在 `2000` 以内，避免产生过多元数据请求。

并发数建议限制在 `3` 到 `4` 之间。高于 6 并发后，浏览器对同一域名的连接复用反而引发队头阻塞，移动端 4G 下丢包率会明显上升。

如果分片切的只有 256KB，一个 2GB 文件就会拆出 8192 次请求，光数据库写入 `upload_part` 就能把事务提交压垮。反过来若单片高达 50MB，弱网下单个请求重传代价又太高。

因此我会根据文件大小做动态分片：小于 50MB 直接单片直传，50MB 到 500MB 用 2MB 分片，500MB 以上默认 5MB 或 8MB。动态分片能同时兼顾小文件的低延迟与大文件的高吞吐。

### 2.2 前端增量哈希计算
大文件一次性塞进 `crypto.subtle.digest` 会导致浏览器主线程卡顿甚至 OOM。常规做法是分片抽样算一个“快哈希”，秒传预判命中后再对全文件流式算 SHA-256。

更稳妥的工程实践是直接按 4MB 切块流式喂给增量哈希器，同时产出分片列表。注意不能让前端只凭文件名判断秒传，否则同名文件不同内容会被错误覆盖。

对于 1GB 以上的大文件，可采用“小文件全量摘要 + 大文件采样预检”策略：先取前 256KB、后 256KB 和文件总大小计算预检摘要，命中率高且几乎零耗时，未命中再交给 Web Worker 跑全量流式校验。

```json
{
  "file_name": "firmware-v3.8.bin",
  "file_size": 1073741824,
  "chunk_size": 5242880,
  "full_sha256": "8f3c9a1d4b7e2f60c1a5d9830e2b4f6a",
  "sampled_hash": "d41d8cd98f00b204e9800998ecf8427e"
}
```

这里的 `sampled_hash` 仅作为低成本预检信号，最终落盘仍须以服务端合并后计算的 `full_sha256` 为准，才能彻底杜绝哈希碰撞或客户端造假的隐患。

为了防止大文件哈希算太久劝退用户，我们还会在界面上给出分片哈希进度条，并把每片计算后的结果按序号存到内存数组。一旦用户中途刷新，已算好的分片摘要也能顺手用来校验服务端已收到的分片，减少重复计算。

## 三、FastAPI接口与状态机流转设计

### 3.1 初始化接口幂等设计
初始化接口 `/api/v1/upload/init` 承担两项情报返回：是否秒传成功，以及若需续传时已落盘的分片下标。FastAPI 侧用 Pydantic 严格约束分片对齐关系，比如文件总大小必须能被分片大小整除或余数合法。

服务端使用 Redis 分布式锁按 `sha256` 加锁，防止两个并发请求同时初始化同一文件导致重复建会话。会话默认设置 24 小时过期，超时由后台协程清理临时分片目录。

启动阶段还要校验 `chunk_size` 合法性，允许 `1MB` 到 `16MB` 之间，同时拒绝超过 20GB 的文件或总分片数超 2000 的异常参数。接口本身不做文件搬运，只负责状态编排，响应时间通常稳定在 10 毫秒以内。

### 3.2 分片元数据表结构
分片上传的状态必须持久化，不能只放在单机内存里。PostgreSQL 或 MySQL 中分别存会话表和分片表，利用 `(upload_id, part_index)` 唯一索引实现分片覆盖上传的幂等性。

```python
from fastapi import APIRouter, HTTPException
from pydantic import BaseModel, Field
router = APIRouter()
class InitReq(BaseModel):
    file_name: str = Field(max_length=255)
    file_size: int = Field(gt=0, le=20 * 1024**3)
    chunk_size: int = Field(ge=1024**2, le=16 * 1024**2)
    sha256: str = Field(pattern=r"^[a-f0-9]{64}$")
@router.post("/api/v1/upload/init")
async def init(req: InitReq):
    total = -(-req.file_size // req.chunk_size)
    if total > 2000:
        raise HTTPException(400, "分片过多")
    if hit := await storage.find_by_sha256(req.sha256):
        return {"hit": True, "file_id": hit.id}
    sid, done = await svc.open_session(req, total)
    return {"hit": False, "upload_id": sid,
            "missing": [i for i in range(total) if i not in done]}
```

注意表结构里 `file_size BIGINT UNSIGNED` 必须显式指定，别用 `INT`。去年我有次用按字节计的 `INT` 存 2.4GB 文件，直接溢出成负数，校验逻辑全乱套。

```sql
CREATE TABLE upload_session (
    id CHAR(36) PRIMARY KEY,
    sha256 CHAR(64) NOT NULL,
    file_size BIGINT UNSIGNED NOT NULL,
    chunk_size INT UNSIGNED NOT NULL,
    total_parts INT UNSIGNED NOT NULL,
    status TINYINT NOT NULL DEFAULT 1,
    object_key VARCHAR(512),
    expires_at DATETIME NOT NULL,
    KEY idx_sha_status (sha256, status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE upload_part (
    upload_id CHAR(36) NOT NULL,
    part_index INT UNSIGNED NOT NULL,
    etag CHAR(64) NOT NULL,
    PRIMARY KEY (upload_id, part_index)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

状态流转必须单向受控：会话创建为 `1`，进入合并前原子改为 `2`，落地成功改为 `3`，校验或存储失败改为 `4`。禁止从 `3` 反向改回 `1`，否则会出现已交付文件又被二次覆盖的事故。

数据库更新必须带上条件判断，例如 `UPDATE upload_session SET status=2 WHERE id=? AND status=1`，通过受影响行数判断抢锁成功。加上高并发场景下的连接池超时配置后，上千个客户端同时初始化也不会把数据库连接瞬间打满。

## 四、秒传校验与合并防重机制

### 4.1 秒传命中的误判风险
秒传带来两个安全边缘问题：一是未授权引用，二是同哈希多业务复用。如果直接把已有内部私有对象地址返回给普通用户，可能造成横向越权下载。

我的处理方式是对象存储桶权限保持私有，秒传命中后由业务层新增一条 `file_ref` 映射，签发放行时间 15 分钟的临时预签名下载地址，绝不暴露永久内网路径。

另外对象清理必须引入引用计数。假设租户 A 删除了某个文件，绝不能直接删对象存储里的源文件，因为租户 B 的订单可能正是通过秒传共享同一个对象键，必须等引用归零后再延迟回收。

### 4.2 流式合并与哈希核验
服务端合并分片时绝对不能把分片全部读入内存再 `b''.join`。正确做法是按 `part_index` 顺序流式写入目标文件，边写边更新 `hashlib.sha256()`，写到最后一个字节时直接拿 `digest()` 与初始化请求对比。

同时在合并前用分布式锁锁住 `upload_id`，并把会话状态从 `1` 原子改为 `2`（合并中）。这样即使客户端并发多次调用 `/complete`，也只有一个请求真正执行合并。

```python
import hashlib, os, shutil

async def merge_parts(part_dir: str, dest: str, expect_sha: str):
    tmp = f"{dest}.merging"
    h, total = hashlib.sha256(), 0
    try:
        with open(tmp, "wb") as out:
            for name in sorted(os.listdir(part_dir), key=int):
                with open(os.path.join(part_dir, name), "rb") as src:
                    while blk := src.read(1024 * 1024):
                        out.write(blk); h.update(blk); total += len(blk)
        if h.hexdigest() != expect_sha:
            raise ValueError("SHA-256 不一致")
        os.replace(tmp, dest)
        return total
    finally:
        shutil.rmtree(part_dir, ignore_errors=True)
```

合并成功后先写对象存储，再在事务里把会话状态更新为 `3` 并回滚清理临时分片目录。如果中途进程崩溃，后台定时任务扫描超过 2 小时仍处于状态 `2` 的会话，加锁回补或安全清理。

这里的 `os.replace` 保证同目录原子落地，避免半截文件被下游扫描任务误消费。每次读写使用 1MB 缓冲区，在 4 核容器下实测 2GB 文件合并加校验约 2.8 秒，CPU 占用平稳。

同时记住，合并完成后要先通知对象存储落盘校验和，再把业务状态置为已交付。若中途遇到存储网关超时，重试应保证幂等上传，不能因为第一次超时就把已经合并好的临时文件立刻删掉。

## 五、断点续传与并发分片调度策略

### 5.1 续传状态精准查询
客户端重新点击上传时，无需额外请求新接口，直接带上同一个 `full_sha256` 再次调用 `/upload/init`。服务端查表发现状态为 `1` 的未过期会话，就把已落盘且校验通过的 `part_index` 列表剔除，仅返回 `missing_parts`。

如果文件内容略微修改导致哈希变化，自然会走全新会话，不会串用旧分片。注意每个分片上传接口 `/parts/{index}` 写入前要验证 `Content-Length` 是否等于预期分片长度，尾部最后一片除外。

服务端校验单分片时还要复算 `X-Part-SHA256`，并先写入 `part.tmp` 再原子重命名为正式分片。只有文件落盘完成后才插入 `upload_part` 记录，这样“库里标成功但磁盘半截”的情况从根上消失。

还要注意分片编号从 `0` 还是从 `1` 开始必须在全链路统一。我踩过一次前端从 0 编、后端按 1 存的坑，结果第 0 片一直重传，合并完后文件开头彻底偏移了 2MB，排查半天才定位到下标差。

```bash
# 1. 计算哈希并初始化上传会话
SHA=$(sha256sum ./firmware-v3.8.bin | awk '{print $1}')
curl -sS -X POST http://127.0.0.1:8000/api/v1/upload/init \
  -H 'Content-Type: application/json' \
  -d "{\"file_name\":\"firmware.bin\",\"file_size\":1073741824,\"chunk_size\":5242880,\"full_sha256\":\"$SHA\"}"

# 2. 上传缺失分片
curl -sS -X PUT http://127.0.0.1:8000/api/v1/upload/abc123/parts/0 \
  -H "X-Part-SHA256: $(sha256sum part_0000 | awk '{print $1}')" \
  --data-binary @part_0000

# 3. 触发合并
curl -sS -X POST http://127.0.0.1:8000/api/v1/upload/abc123/complete
```

### 5.2 客户端并发重试控制
上传并发池建议用信号量限制在 4 个任务，单分片失败按 1s、3s、7s 指数退避重试 3 次。失败重试必须校验单分片 SHA-256，防止半连接写入损坏内容被服务端当成已上传。

如果整个文件传完还有少量分片失败，保留已有成功状态即可，用户下次点上传会从缺口继续。切忌在客户端捕获到第一个分片异常就直接取消全部已进行请求，这会让续传优势大打折扣。

```python
import asyncio, aiohttp
async def upload_all(resp, path, chunk):
    uid, sem = resp["upload_id"], asyncio.Semaphore(4)
    url = "http://127.0.0.1:8000/upload/{}/parts/{}"
    async with aiohttp.ClientSession(timeout=aiohttp.ClientTimeout(60)) as s:
        async def send(idx):
            async with sem:
                data = open(path, "rb").read()[idx * chunk:(idx + 1) * chunk]
                for wait in (1, 3, 7):
                    try:
                        async with s.put(url.format(uid, idx), data=data) as r:
                            if r.status == 200: return idx
                    except Exception: await asyncio.sleep(wait)
                raise RuntimeError(idx)
        return await asyncio.gather(*(send(i) for i in resp["missing"]))
```

在弱网压测里，把并发从 8 降到 4 之后，尽管单文件理论峰值带宽略降，但 30% 丢包下的整体完成时间反而缩短了 22%，因为减少了 TCP 拥塞重传和队头阻塞。

还要提醒一点：如果用户刷新页面重新上传，前端可把 `sha256` 和 `upload_id` 暂存到 IndexedDB，下次恢复时先查会话是否未过期；若缓存丢失，再重新算哈希走一遍 `/init` 即可无损接续。

服务端还应对分片写入加限流保护，比如单 IP 或单租户每分钟限制 600 次分片 PUT。这样既能避免异常死循环把临时目录撑爆，也能防止弱网重试风暴影响同集群的正常上传流量。

针对跨国或弱网链路，我还在客户端加入了分片超时与速度阈值判断：单个分片 20 秒内吞吐低于 20KB/s 就主动断开退避，而不是死等 60 秒默认超时，实际体验里完成率提升非常明显。

## 六、对象存储直传与预签名方案

### 6.1 服务端代理与直传对比
当应用服务器与对象存储在不同可用区时，服务端中转分片会白白消耗两倍内网流量。更推荐的部署是 FastAPI 只为每个缺失分片签发短期预签名 PUT URL，客户端直接把分片推给 MinIO 或 S3。

对象存储上特别适合开启 S3 Multipart Upload 原生接口，由对象存储自己完成分片暂存与 ETag 记录，FastAPI 只需在 `/complete` 时调用 `CompleteMultipartUpload` 并把最终 ETag 与摘要入库，代码量减半。

但对公网不可达的内网私有存储，仍需保留 FastAPI 本地落盘再异步推送的兜底通道，用配置开关 `STORAGE_MODE=direct|proxy` 切换。

这里有个容易忽略的细节：预签名 PUT URL 有效期建议设为 15 分钟而不是 2 小时，且每个 URL 严格绑定分片号与大小上限。一旦泄露，攻击者无法用它覆盖其他会话或塞入超大文件。

在对象存储侧还应给临时分片桶配置生命周期规则，例如未完成的上传在 48 小时后自动中止清理，这样即使应用侧的定时清理任务偶发失效，也不会出现临时分片无限堆积拖垮存储账单。

### 6.2 反向代理与容器调优
即便走代理模式，Nginx 默认只缓冲 8KB 请求体，若不关闭 `proxy_request_buffering` 会把大分片先写进 Nginx 临时目录导致磁盘 IO 翻倍。我在 5MB 分片场景下把 `client_max_body_size` 提到 `16m`，`proxy_read_timeout` 设为 `120s`。

同时注意 FastAPI 默认的 Gunicorn/Uvicorn 线程数与连接数，建议采用 `uvicorn` 多 worker 加 `httptools`，避免同步文件 IO 阻塞事件循环，分片写入统一包装在 `asyncio.to_thread` 中执行。

```nginx
client_max_body_size 16m;
proxy_request_buffering off;
proxy_http_version 1.1;
proxy_set_header Connection "";

location /api/v1/upload/ {
    proxy_pass http://fastapi_upstream;
    proxy_connect_timeout 10s;
    proxy_send_timeout 120s;
    proxy_read_timeout 120s;
    proxy_buffering off;
}
```

容器编排侧则把临时分片目录挂载到高性能 SSD 卷，并限制单个会话临时目录配额，防止异常客户端刷垃圾分片打满宿主机硬盘。

```yaml
services:
  api:
    image: upload-api:1.4.0
    environment:
      STORAGE_MODE: direct
      MAX_CHUNK_SIZE_MB: "16"
      SESSION_TTL_HOURS: "24"
      S3_ENDPOINT: http://minio:9000
    volumes:
      - upload_tmp:/var/lib/upload/tmp
    deploy:
      resources:
        limits:
          memory: 512M
          cpus: "2.0"

volumes:
  upload_tmp:
```

另外预处理网关时记得检查超时参数，下面是不同并发压测场景下调整前后的稳定表现：

我还遇到过一个隐蔽的容器坑：FastAPI 内部如果用了同步 `open().write()` 写 5MB 分片，默认事件循环就会被卡住 15 到 25 毫秒，高并发下 P99 直接翻倍。把校验哈希与写盘全部丢进线程池，吞吐量立刻恢复平稳。

对于跨地域访问方案，建议把对象存储放在离上传用户最近区域的边缘桶，同时把哈希校验放在合并前异步执行两次，确保断点续传与直传混用时不会产生脏对象。

| 配置场景 | 并发分片数 | 吞吐量 MB/s | 失败率 | 备注 |
|---|---|---|---|---|
| 默认 Nginx 缓冲 | 20 | 86 MB/s | 1.8% | 出现临时盘写满 |
| 关闭请求缓冲 | 20 | 132 MB/s | 0.1% | CPU 上升 6% |
| 预签名直传 MinIO | 40 | 248 MB/s | 0.0% | 应用带宽降 90% |
| 预签名直传 + 4并发 | 4 | 118 MB/s | 0.0% | 4G 弱网最稳 |

## 七、六个高频坑与线上故障复盘

分片上传看似只有三个接口，真正在线上踩的坑几乎都集中在边界状态、代理超时与对象一致性上。下面六个问题是我过去两年内真实排查并复现过的故障现场。

很多事故并不是接口逻辑写错，而是在“异常路径”上没有做足够防御：半截临时文件、重复 complete、跨域预检头缺失、磁盘配额告警滞后，最终都在流量波峰集中暴露出来。

### 7.1 六个高频坑对照表

| 故障现象 | 根因定位 | 修复策略 |
|---|---|---|
| 秒传后旧文件被覆盖 | 只按文件名判定重复 | 必须按文件内容 SHA-256 唯一匹配 |
| 尾部分片永远上传失败 | 分片大小整除校验写死 | 最后一片允许小于 chunk_size 且 >=1 |
| 合并完成但接口偶发 502 | 同步合并阻塞事件循环超 60s | 改为异步任务流式合并并查询状态 |
| 断点续传出现文件损坏 | 分片重试残留半截临时文件 | 写入 `.tmp` 后原子 rename 再写库 |
| 跨区代理带宽被打满 | 未启用预签名直传 | 切换对象存储直传与客户端并发控制 |
| 写入数据库文件大小变负 | `size` 用 INT 溢出 2GB | 统一改 `BIGINT UNSIGNED` |

## 八、上线前检查清单与验收指标

正式放量前，我会用固定脚本跑一遍“大文件、断网重连、重复秒传、并发合并”四类用例，确认所有超时窗口、重试分支与清理协程都能闭环。

容量规划上也要提前算账：按 10% 并发进行中的会话估算临时磁盘，假设峰值 200 个并发 2GB 文件同时传一半，临时盘就要预留 200GB 以上的冗余空间，并开启定期告警。

除了功能正确性，线上还要建立四个核心观测指标：初始化 P99 耗时、秒传命中率、单文件上传总耗时以及合并校验失败率。我给团队定的告警阈值是：秒传命中率低于 35% 排查前端哈希遗漏，合并失败率连续 5 分钟高于 0.5% 自动通知值班。

### 8.1 上线前检查清单

| 检查项 | 验收标准 | 验证方式 |
|---|---|---|
| 文件大小边界 | 0B、5MB、恰好整除、2.4GB 均通过 | 自动化集成用例 |
| 断点续传 | 传到 47% 强断网络，重传仅传缺失分片 | 浏览器抓包核对分片号 |
| 秒传权限 | 跨租户无法下载已有对象直链 | 用另一账号测签名 URL |
| 并发合并幂等 | 同时发 5 次 `/complete` 仅生成一个对象 | 压测并查对象计数 |
| 代理超时配置 | 关闭缓冲且超时 >= 120s | 复查 Nginx 生效配置 |
| 过期清理机制 | 24h 后临时分片目录自动释放 | 查看定时任务日志与磁盘 |

整篇方案验证下来，核心收益不是把上传接口写复杂了，而是把“不可控的大传输”切成可度量、可重试、可复用的状态机。只要把哈希唯一性、流式合并核验和直传超时这三道关口守住，2GB 级别的素材上传也能稳稳控制在分钟级且零脏数据。
