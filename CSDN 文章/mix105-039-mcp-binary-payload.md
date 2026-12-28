# MCP 大文件与二进制传输实战：外链凭证、流式分片与防爆内存

> 线上一个文档解析 Agent 接收 18 MB 扫描版 PDF，走 JSON-RPC 的 Base64 内联后请求体膨胀到 24 MB，网关直接 413 截断，后端解析进程还把内存顶到 7.2 GB 被 OOM Killer 干掉。
> 本文结合我在生产环境落地 MCP 大文件通道的排障记录，拆解预签名外链、流式分片与内存熔断三套机制，并给出可直接复用的参数基线。

## 一、从一次大文件超时事故说起

### 1.1 事故现场与根因定位

去年我们给内部知识库搭了一套文档解析 Agent，通过 MCP 协议把 PDF、PNG 和 ZIP 包传给后端沙箱。最初为了少写接口，图片和二进制文件统一转成 Base64，拼进 JSON-RPC 的 `arguments` 字段里一次性发过去。

小文件跑得很顺，直到运营人员上传了一份 18 MB 的扫描件合同。Base64 编码把载荷拉高到 24 MB，客户端 `httpx` 默认 30 秒读超时直接失败；我们把超时调到 180 秒后，转发网关又返回 413 Payload Too Large。

当时排查还发现一个连锁故障：失败请求不会立即释放 JSON-RPC 连接缓冲，十几个并发大文件同时重试时，网关线程池迅速耗尽，把原本正常的文本工具调用也一起拖慢了。

更棘手的是，临时把网关请求体上限放宽到 100 MB 后，后端沙箱连续三次触发 OOM。抓 Python 内存 Profile 才看清，问题不在磁盘，而在工具函数里有一句 `data = await body.read()`，把整个流一次性读进字节数组，再复制给临时文件和哈希计算器。

实测那一次请求的峰值内存达到文件体积的 4.5 倍：24 MB 原始字节加上字符串解码副本、落盘缓冲以及 JSON 序列化中间对象，叠在一起把 2 GB 容器瞬间榨干。

从那以后我定下一条硬规矩：MCP 控制面只传元数据和策略指令，超过 256 KB 的二进制载荷一律切到独立数据通道，不能再让 JSON-RPC 同时扛协议编排和大字节流。

### 1.2 三种传输路径对比

重构前我拉了一张对比表，把 Base64 内联、预签名对象存储外链和流式分片上传三条路线放在同一张成本账里评估。关键指标不只看吞吐，还要算内存放大倍数、断网续传能力和安全边界。

| 传输方案 | 适用体积 | 内存峰值倍数 | 断点续传 | 主要风险 |
| --- | --- | --- | --- | --- |
| JSON-RPC Base64 内联 | ≤ 256 KB | 3.5×～4.5× | 不支持 | 请求体膨胀 33%，网关易 413 |
| 预签名对象存储外链 | 256 KB～8 MB | 1.0×（流式） | 原生支持 | 链接泄露、越权读写 |
| 分片直传 + 流式校验 | > 8 MB | 1.1×～1.3× | 按分片续传 | 分片乱序、凭证明细泄露 |

对比结论很清晰：256 KB 以下保留内联减少一跳网络开销，256 KB 到 8 MB 走一次性预签名外链，8 MB 以上走分片上传与流式哈希校验，彻底避开控制面内存放大。

落地上还补充了一道兜底检查：客户端发送内联载荷前先读文件大小，一旦超过 256 KB 直接报错提示改走外链，不要等到序列化阶段才把内存撑大。

这套分级策略还顺带解决了多模态场景的痛点。图片预览、日志片段这类小载荷直接内联，响应延迟保持在 80 ms 以内；录屏视频、大型归档包和几十 MB 的 Excel 报表走数据面，控制面 P99 延迟从 1.8 秒降到 140 ms 左右。

## 二、MCP 传输架构与路径分流

### 2.1 控制面与数据面分离

改造后的架构不再让 MCP Server 亲自搬运二进制流。MCP Router 只负责鉴权、配额判断和凭证签发，真正的文件数据由 Agent 客户端直连对象存储或分片网关，沙箱随后按需拉取并解析。

```mermaid
flowchart LR
    A[Agent Client] -->|JSON-RPC 元数据| B[MCP Router]
    B --> C{载荷大小分流}
    C -->|<=256KB| D[Inline Base64]
    C -->|256KB-8MB| E[Presigned URL PUT]
    C -->|>8MB 或流式| F[Multipart Upload]
    E --> G[(Object Storage)]
    F --> G
    B -->|签发短时效凭证| A
    G -->|拉取/流式读取| H[Parser Sandbox]
    H -->|结果摘要| A
```

这张图里最核心的设计是让对象存储承担数据面缓冲。客户端上传中途断网或者服务端重启，MCP Router 都不会持有长连接和大体积临时文件，网关进程内存占用从按 GB 计降到百兆级常数。

引入数据面后，扩缩容策略也彻底分开了。控制面 Router 无状态，单实例 512 MB 内存可轻松承载 800 QPS 的签名与状态查询；而真正吃内存的解析沙箱按文件类型独立成池，吞吐瓶颈清晰可见。

### 2.2 协议字段设计

为了让客户端和 Router 无缝协作，我在文件摄取工具的入参结构里扩展了 `transfer_mode`、`size_bytes`、`sha256` 与 `presigned_url` 四个字段，同时保留原有 `file_name` 和 `mime` 以兼容老调用方。

```json
{
  "tool": "document.ingest",
  "arguments": {
    "file_name": "invoice-202612.pdf",
    "mime": "application/pdf",
    "size_bytes": 18874368,
    "transfer_mode": "presigned_put",
    "sha256": "9f2c4b0e7d6a1c9b4c8a2f0e5d3b7a1c2e4f6a8b0c2d4e6f8a0b2c4d6e8f0a1b",
    "object_key": "mcp/tenant-42/20261228/01J8Z9K3W7.pdf",
    "presigned_url": "https://oss.internal/upload?X-Amz-Expires=300&sig=...",
    "expires_at": "2026-12-28T14:35:00Z"
  }
}
```

所有字段里我坚持要求 `size_bytes` 与 `sha256` 必填。前者让 Router 在签发凭证前就能直接拦截超限请求，避免浪费一次网络上传；后者作为契约写入账本表，在下游沙箱读取时做端到端一致性核验。

为了防止调用方伪造 `object_key` 覆盖其他租户文件，Router 会忽略客户端传来的路径前缀，强制按 `mcp/{tenant_id}/{yyyyMMdd}/{ulid}` 重新生成对象键，并在返回阶段回传给客户端确认。

## 三、外链预签名凭证的签发与轮换

### 3.1 最小权限与短时效策略

不少团队初次引入预签名链接时，习惯把有效期拉到 24 小时，甚至把长期密钥下发到客户端自行签名。在多租户 MCP 场景里这套做法风险极高，一旦日志或调试面板泄露链接，数据就会被任意拉走。

我的上线基线很克制：上传凭证 TTL 固定 300 秒，回读下载凭证 TTL 固定 180 秒，且每张凭证只绑定单个对象键与单一 HTTP 方法。超过时效哪怕对象还在桶里，网关验签也会立刻拒绝。

另外，凭证本身不依赖全局 AK/SK，而是由 Router 内部短生命周期签名服务派生，每 12 小时轮换一次主密钥并保留上一版 5 分钟缓冲窗口，避免跨零点时钟漂移导致合法请求误拒。

审计上也要求每张签发凭证与 `task_id` 绑定。如果链接在过期前十分钟被第三方复用拉取，网关日志能直接追到具体调用链和租户，而不是只剩一个孤零零的临时签名串。

### 3.2 签发逻辑与防重放签名

每次签发前，Router 会校验租户当日流量配额与并发未完成任务数，再生成包含对象键、精确字节数、内容类型和一次性随机数的规范串，计算 HMAC-SHA256 签名。

```python
import hashlib, hmac, time
from urllib.parse import urlencode

def build_presigned_url(bucket: str, key: str, size: int, mime: str, ttl: int = 300) -> str:
    exp = int(time.time()) + ttl
    nonce = hashlib.sha256(f"{key}:{exp}".encode()).hexdigest()[:16]
    params = {
        "bucket": bucket,
        "key": key,
        "method": "PUT",
        "size": str(size),
        "mime": mime,
        "exp": str(exp),
        "nonce": nonce,
    }
    canonical = "&".join(f"{k}={params[k]}" for k in sorted(params))
    sig = hmac.new(SIGN_SECRET, canonical.encode(), hashlib.sha256).hexdigest()
    return f"https://oss.internal/{key}?{urlencode(params)}&sig={sig}"
```

这段逻辑刻意把 `method`、`size` 和 `mime` 全塞进了签名规范串。如果客户端传完 3 MB 后试图把同一个 URL 拿来续传 20 MB，或者把 PUT 换成 DELETE，边缘网关校验时底层字节数或方法对不上，立即返回 403。

我们在网关侧还有一个细节：签名参数按字典序排序后再拼接，禁止直接信任 URL 原始顺序。这样即使中间反向代理重写了查询参数顺序，验签结果依然稳定，不会出现偶发 403。

### 3.3 凭证参数安全基线

不同体型文件对凭证策略的要求差异很大，我把压测后定稿的基线整理成下表。表里数值是普通业务租户的上限，高敏金融租户会再收紧一档。

| 参数项 | 小文件内联 | 中等文件外链 | 大文件分片 |
| --- | --- | --- | --- |
| 单次凭证 TTL | 不适用 | 300 秒 | 900 秒（分片轮换） |
| 最大体积上限 | 256 KB | 8 MB | 2 GB |
| 签名绑定内容类型 | 否 | 精确白名单 | 精确白名单 |
| 单租户签发频率上限 | 10 次/分钟 | 30 次/分钟 | 5 任务/租户 |

一旦租户在 1 分钟内触发超过 30 次签发，Router 会自动降级为同步排队并写入风控审计流。去年大促期间曾有测试脚本写死循环刷签发接口，正是这条限流把对象存储请求费用死死按在预算内。

## 四、流式分片上传与断点续传设计

### 4.1 分片大小与并发窗口

8 MB 以上大文件如果继续单次 PUT，在移动办公弱网下失败一次就得从头重传，既耗时又容易反复触发租户侧超时。分片上传能把单次失败代价限制在单个分片内，但分片粒度必须合理。

分片过小会让请求头与鉴权开销占比过高。例如用 1 MB 分片上传 2 GB 归档包需要 2048 次请求，TLS 握手和签名校验累计就要多耗十几秒；分片超过 32 MB 后，单路重传放大成本又明显上升。

经过多轮跨机房压测，8 MB 成为我们 50 ms 到 120 ms 往返延迟网络下的甜点值。并发窗口控制在 4 到 6 路，既可以吃满千兆内网，又不会把对象存储连接池打满。

```yaml
multipart:
  part_size_mb: 8
  max_parts: 64
  concurrency: 5
  part_retry: 3
  retry_backoff_ms: [300, 900, 2400]
  checksum_alg: sha256
  abort_incomplete_after_sec: 3600
  resume_state_file: /var/lib/mcp/.upload_state.json
```

配置里的 `abort_incomplete_after_sec` 经常被漏掉。如果客户端上传到第 5 片直接崩溃退出，孤立分片会在桶里静默挂着扣费，因此后台清理任务必须定时扫描超过 1 小时的未完成会话并调用 Abort 接口。

### 4.2 断点续传状态机

断点续传的核心是保住 `upload_id` 与每个已上传分片的 `ETag`。客户端每完成两片就把映射表原子写入本地状态文件，进程重启后调用 `ListParts` 对齐云端已落盘分片，只补传缺失槽位。

```bash
# 1) 查询云端已收到的分片号，与本地状态文件做差集
aws s3api list-parts \
  --bucket mcp-ingest --key "mcp/tenant-42/20261228/01J8Z9K3W7.pdf" \
  --upload-id "$UPLOAD_ID" --query "Parts[].PartNumber"

# 2) 补传缺失分片并收集新的 ETag
aws s3api upload-part \
  --bucket mcp-ingest --key "mcp/tenant-42/20261228/01J8Z9K3W7.pdf" \
  --upload-id "$UPLOAD_ID" --part-number "$PART_NO" \
  --body "/tmp/part_${PART_NO}.bin"

# 3) 全部分片齐备后合并，清单按 PartNumber 升序排列
aws s3api complete-multipart-upload \
  --bucket mcp-ingest --key "mcp/tenant-42/20261228/01J8Z9K3W7.pdf" \
  --upload-id "$UPLOAD_ID" --multipart-upload file://parts.json
```

合并阶段的幂等处理最容易被忽略。当服务端已经成功拼合对象但响应包在网络中丢失，客户端重试 `CompleteMultipartUpload` 会收到 400 错误。

遇到这种情况不要慌张重传全文件，先发一次 `HeadObject` 核对目标对象字节数、`sha256` 自定义元数据与合并前的总分片大小，确认完整后直接标记任务成功即可。

我们在断网演练里专门模拟了「第 19 片上传后进程被杀」的场景，续传客户端从本地状态文件恢复只需重传缺失的 3 片，整包完成时间比全量重传缩短了 76%。

## 五、服务端沙箱与防爆内存护栏

### 5.1 拒绝一次性读入内存

回顾我们历史所有的 OOM 工单，八成以上都源于把网络流或本地文件一次性读进内存后再编码、解压或解析。即使文件已经安全落在对象存储，下游解析库的默认行为仍可能瞬间把容器打穿。

`pypdf` 解析复杂嵌套表单、`openpyxl` 载入大工作簿、`PIL` 打开超高分辨率 TIFF 时，内部都会把整个结构展开到内存。只限制上传大小而不限制解析内存，等于把炸弹从门口抱进了客厅。

我的做法是在应用层强制使用 64 KB 流式循环缓冲区，同时在进入第三方解析库前增加魔数校验与体积预估。任何超过硬上限的流在读取第 N 块时立刻熔断断开，绝不继续落盘。

```python
CHUNK_LIMIT = 256 * 1024 * 1024  # 256 MB
BUF_SIZE = 64 * 1024

async def stream_to_sandbox(response, target_path: str):
    hasher = hashlib.sha256()
    total = 0
    with open(target_path, "wb") as out:
        async for chunk in response.content.iter_chunked(BUF_SIZE):
            total += len(chunk)
            if total > CHUNK_LIMIT:
                raise MemoryError(f"payload exceeds {CHUNK_LIMIT} bytes")
            hasher.update(chunk)
            out.write(chunk)
    return total, hasher.hexdigest()
```

上面这段代码看起来朴素，却把传输阶段的内存驻留死死按在 64 KB 固定窗口。压测上传 1.5 GB 压缩包时，解析侧进程 RSS 稳定在 148 MB，改造前单次读取峰值高达 6.9 GB。

### 5.2 沙箱容器资源硬隔离

只靠 Python 层的体积检查不够保险。一旦第三方二进制库触发 C 扩展内存泄漏或解压炸弹，垃圾回收很难及时兜底，因此必须把进程放进 cgroup 与容器级硬隔离环境。

我把沙箱镜像的基础权限锁死：非 root 用户运行、根文件系统只读、清空网络出口，并单独挂载 512 MB 的 `tmpfs` 作为临时工作目录，超限即触发内核回收。

```dockerfile
FROM python:3.11-slim
RUN useradd -m -u 10001 sandbox
WORKDIR /work
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
USER 10001
# 运行时追加: --memory=1536m --memory-swap=1536m --pids-limit=64 \
# --read-only --tmpfs /tmp:rw,size=512m,mode=1777 --network=none
CMD ["python", "-m", "mcp_sandbox.worker"]
```

镜像本身故意不写死内存限制，而是交给编排器按文件类型注入。纯文本与 Markdown 解析给 512 MB，PDF 和表格给 1.5 GB，音视频抽帧单独给 3 GB，既防爆内存又不浪费节点额度。

### 5.3 内存水位与限流阈值

压测中我观察到一个反直觉现象：单容器设了硬限制后，如果入口不限并发，二十个重解析任务同时打进来，节点物理内存照样会飙红，甚至拖慢同一节点上的轻量服务。

因此我要求单任务配额与全局并发水位联动控制，把告警和熔断做成两级闸门。提前停发凭证比事后杀进程体验好得多，租户只会收到温和的 429 提示而不是半途失败。

| 资源维度 | 告警阈值 | 熔断阈值 | 触发后动作 |
| --- | --- | --- | --- |
| 单沙箱 RSS | 1.1 GB | 1.5 GB | 立即终止进程并记录样本 |
| 解析池内存水位 | 70% | 85% | 暂停签发新上传凭证 |
| 单租户并发上传 | 4 路 | 8 路 | 429 限流并退避 5 秒 |
| /tmp 分区使用率 | 75% | 90% | 清理过期临时文件并熔断 |

水位达到 85% 就停发新凭证，是为了给出约两分钟的排空窗口让存量任务自然结束。这套机制上线半年后，解析集群再没发生过因为大文件引发的雪崩式 OOM。

配合 K8s 的 `memory.max` 与重启退避策略，即使极端畸形文件真的触发了底层 C 库越界，也只是单 Pod 被隔离重启，不会牵连同节点上的其他租户沙箱。

## 六、客户端流式读取与哈希核验

### 6.1 边下载边校验与回执落库

导出或回读大文件时，客户端同样不能先落整份文件再算哈希。我要求客户端在流式拉取对象的同时增量更新 SHA-256，只有最终摘要与原始登记值完全一致，才允许把文件交给上层 Agent 处理。

每次传输任务都会写入独立账本表，记录租户、对象键、体积、分片重试次数、状态流转和结束时间。遇到异常时不用翻散落的日志文件，直接按状态聚合就能定位到问题发生环节。

```sql
CREATE TABLE mcp_transfer_tasks (
  task_id      VARCHAR(32) PRIMARY KEY,
  tenant_id    VARCHAR(32) NOT NULL,
  object_key   VARCHAR(256) NOT NULL,
  size_bytes   BIGINT NOT NULL,
  sha256       CHAR(64) NOT NULL,
  status       VARCHAR(16) NOT NULL,
  retry_count  SMALLINT DEFAULT 0,
  created_at   TIMESTAMP NOT NULL,
  finished_at  TIMESTAMP NULL
);
CREATE INDEX idx_tenant_status ON mcp_transfer_tasks (tenant_id, status);
```

这张表上线后帮我们节省了大量排查时间。此前某次边缘节点磁盘抖动导致文件尾部 128 KB 被零填充，正是靠 `status='CHECKSUM_MISMATCH'` 告警迅速锁定故障节点并重派任务。

### 6.2 网关限速与防慢速攻击

除了业务层的配额和并发控制，对象存储前面的 OpenResty 边缘网关还补了一层连接级限速。大文件上传天然容易吸引慢速连接攻击：客户端每十几秒才发一个字节，长期霸占工作线程池。

在 OpenResty 里，我按「来源 IP + 租户标识」做双层并发连接限制，并配合 Nginx 层的请求体超时与发送超时，把单个慢连接的生命周期压缩在几十秒内。

```lua
local limit_conn = require "resty.limit.conn"
local lim, err = limit_conn.new("upload_conn_store", 20, 10, 0.5)
ngx.req.read_body()
local key = ngx.var.binary_remote_addr .. ":" .. ngx.var.http_x_tenant_id
local delay, err = lim:incoming(key, true)
if not delay then
    if err == "rejected" then
        return ngx.exit(429)
    end
end
if lim:is_committed() then
    ngx.ctx.limit_conn = lim
end
return lim:leaving(key, function() end)
```

这段脚本把单 IP 单租户的长连接压在 20 以内，实测能扛住秒级 3000 次慢速握手探测，同时正常用户的并发分片上传不受干扰。

## 七、六个高频坑与排障实录

### 7.1 六个高频避坑实录

下面六个坑都是我们真实踩过并返工过的问题，从安全泄露到重试风暴一应俱全。整理成对照表，方便上线前逐项排查。

| 高频坑 | 典型现象 | 根因定位 | 修复方案 |
| --- | --- | --- | --- |
| 预签名链接泄露 | 陌生 IP 下载对象 | TTL 过长且未绑定租户令牌 | TTL 压到 180 秒并叠加短时令牌 |
| 分片 ETag 丢失 | 续传返回 400 InvalidPart | 小于 5 MB 的非末分片被拒 | 统一 8 MB 分片并持久化 parts.json |
| 哈希校验卡死 | 任务长期停在 RUNNING | 异常路径未关闭 HTTP 响应流 | 强制 with 上下文与 finally abort |
| 本地临时盘爆满 | 节点报 No space left | 进程异常退出后残留分片未清 | 启动扫盘并设 85% 清理阈值 |
| MIME 伪装压缩炸弹 | 解析容器瞬间重启 | 仅按文件后缀放行未检魔数 | 读前 4 KB 魔数校验 + 50:1 膨胀熔断 |
| 重试风暴打满限流 | 429 后队列持续堆积 | 客户端固定 100 ms 无限重试 | 指数退避 + 随机抖动 + 熔断开关 |

其中「压缩炸弹」是最隐蔽的一条。我们曾遇到一个 180 KB 的 zip 文件解压后膨胀到 9 GB，正是靠解压流里统计输出字节与压缩比才在写出第 20 MB 时拦下，避免了沙箱盘和内存同时告警。

## 八、上线前检查清单与压测参数

### 8.1 上线前检查清单

上线前我会拉上研发、运维和安全三方，对照下面六条逐一勾选留痕，缺一项都不能放量。

- 确认 MCP 工具入参中 `size_bytes`、`sha256`、`mime` 均为必填，缺字段即拒绝签发凭证。
- 确认预签名 URL 的 TTL 不超过 300 秒，签名规范串同时覆盖 HTTP 方法、长度和内容类型。
- 确认服务端与客户端读取流全部采用 64 KB 分块循环，代码库中无无上限 `read()` 调用。
- 确认分片上传超过 1 小时的未完成会话存在定时清理，且 `ListParts` 续传经过断网演练。
- 确认沙箱容器以非 root 用户运行，开启内存硬上限、只读根文件系统与无外网策略。
- 确认边缘网关已启用 429 限流、慢速连接超时和单 IP 连接数上限并完成压测。

### 8.2 压测结论与参数基线

在 16 核 32 GB 的解析节点上，我们用 500 MB、1 GB 和 2 GB 三档二进制文件做了三轮全链路压测。单流吞吐稳定在 135 到 160 MB/s，解析进程 RSS 峰值压在 180 MB 以内，断点续传重试成功率 100%。

最终沉淀下来的默认基线是：内联阈值 256 KB、外链上限 8 MB、分片大小 8 MB、并发 5 路、预签名 TTL 300 秒、沙箱硬内存 1.5 GB、解压膨胀比 50:1。

只要团队守住这组数字，把控制面与数据面彻底拆开，MCP 承载大文件与二进制载荷时就能兼顾吞吐、成本与稳定性，再也不用半夜起来救火。
