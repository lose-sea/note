# LangChain 文档加载器优化实战：大 PDF 流式解析与内存防爆

> 上线企业知识库问答的第二周，一份 320 MB、840 页的设备维修手册，把 4 GiB 内存的文档解析 Pod 连续打崩了三次。复盘下来，真正拖垮服务的不是向量模型，也不是数据库，而是那一行看起来最无害的 `loader.load()`。这篇记录我把 LangChain 文档加载链路改造成全流式、可续传、子进程隔离架构的完整过程与压测数据。

## 一、一次凌晨三点触发的解析容器内存溢出

### 1.1 故障现场与报警时间线

那是一个周四凌晨 02:47，企业内部文档入库流水线突然连续抛出 `OOMKilled`，告警群在五分钟内刷了十几条消息。出问题的是一批新同步进来的工程手册 PDF，最大单文件 328 MB、842 页，里面混杂了矢量图纸、双栏排版和少量扫描附件页。

当时解析 Worker 容器的内存限制是 `4Gi`，平时处理 10～30 MB 的说明文档时，常驻内存只有 650 MB 左右，看起来余量很充足。谁也没料到，单文件体量刚超过 200 MB，容器 RSS 就在 40 秒内从 700 MB 飙升到 3.98 GB，紧接着被内核直接强杀。

更麻烦的是，任务队列收到异常退出后会自动重新投递。同一个文件被三个 Worker 轮流拉起，先后又触发了三次重启，顺带把同批排队的 140 多份普通文档卡在队列里拖延了近两个小时。

### 1.2 全量加载的内存放大倍数

事后用离线脚本复现才看清问题本质。很多人以为 300 MB 的 PDF 读进内存最多占 400 MB，实际上在 Python + LangChain 的默认加载路径里，内存放大往往能达到 **8～14 倍**。

PDF 里的文字流、字体字典和矢量路径本身经过了 FlateDecode 压缩，解压后的原始对象体积就已经翻了两三倍。再经过 `loader.load()` 一次性把 842 个 `Document` 对象、`page_content` 字符串和重复 `metadata` 字典放进同一个 Python `list`，还要叠加上游 C 扩展的页面渲染缓存与分配器碎片。

也就是说，一个 320 MB 的源文件，在全量 `load()` 阶段峰值 RSS 冲破 3.5 GB 几乎是必然结果。只要服务同时并发处理两个稍大一点的文档，就算把容器内存扩到 8 GiB 也只是把崩溃时间往后推迟几十秒。

## 二、大文件解析链路的流式改造整体架构

### 2.1 为什么默认加载接口会吃爆内存

在 LangChain 的早期教程里，几乎所有示例都习惯写 `docs = loader.load()`，接着直接 `splitter.split_documents(docs)`，再一口气喂给 `vectorstore.add_documents(chunks)`。这套写法在几十页的 Demo 文档上清爽顺手，但在生产批量入库里埋了三个隐患。

第一，三个阶段之间用完整列表传递，**内存峰值是三份中间产物的叠加**。原始文档列表还没释放，切分后的上万个切片列表已经创建完成，向量化批次又在内存中复制了一遍文本。

第二，下游 Embedding 接口通常有速率限制，而上游 CPU 解析速度往往更快。只要上下游没有背压控制，解析出来的文本对象就会在内存队列里越积越多，最后演变成慢消费导致的慢性 OOM。

第三，全量模式没有页级进度记录。一旦第 780 页触发超时或异常，前面已经解析完并调用过 Embedding 接口的 779 页全部作废，重试时又要重复消耗算力和接口费用。

### 2.2 分页流式与背压控制思路

改造后的核心原则很简单：**任何时候内存里只允许驻留一小批页面**。整个链路改成“拉取一页 → 清洗切分 → 有界缓冲 → 批量入库 → 提交游标”的流水线，彻底消除全量列表。

```mermaid
flowchart LR
    A[对象存储流式下载] --> B[临时盘分片文件]
    B --> C[子进程池 PyMuPDF]
    C --> D[lazy_load 逐页产出]
    D --> E[有界队列 batch=20]
    E --> F[切分与去重清洗]
    F --> G[批量 Embedding 入库]
    G --> H[SQL 游标落盘]
    H -.崩溃续传.-> C
```

这条链路里有三个关键设计。首先，PDF 不再放进内存 `BytesIO`，而是通过流式分块先落到容器临时盘，解析完立即 `unlink` 清理。

其次，解析动作放进独立子进程执行，每处理完固定任务数就主动退出重建，把 C 扩展层的内存碎片彻底交还给操作系统。最后，有界队列长度严格卡在 2～3 个批次，下游一慢，上游自然阻塞等待。

## 三、主流文档解析器吞吐与内存实测对比

### 3.1 常见加载器选型压测数据

在动手改代码前，我用同一批测试样本做了一次横向压测。样本包含三类文档：328 MB/842 页工程手册、96 MB/310 页双栏年报 PDF，以及 45 MB/120 页纯文本技术规范，统一在 2 核 4 GiB 的 Linux 容器里串行跑完。

| 解析器方案 | 328MB 耗时 | 峰值 RSS | 中文/双栏效果 | 表格还原 | 主要短板 |
| --- | --- | --- | --- | --- | --- |
| `PyPDFLoader` (`load`) | 298 秒 | 3,640 MB | 易乱序、偶发粘连 | 较弱 | 全量加载易 OOM |
| `PyMuPDFLoader` (`load`) | 42 秒 | 2,890 MB | 较好、速度快 | 一般 | 仍需控并发与释放 |
| `PDFPlumberLoader` | 超时 >900 秒 | 4,010 MB | 准确 | 强 | 内存与耗时双高 |
| `UnstructuredPDFLoader` | 610 秒 | 3,920 MB | 依赖策略模型 | 强 | 依赖重、部署笨重 |
| 自研 `fitz` `lazy_load` | 36 秒 | 310 MB | 可按块排序还原 | 中等 | 需自行兜底扫描页 |

数据非常直观：默认 `PyPDFLoader` 不仅慢了近 8 倍，内存峰值也飙到 3.6 GB 以上。切换到 `PyMuPDF`（底层 C 库 MuPDF）配合逐页流式产出后，耗时直接压进 40 秒内，**峰值 RSS 降到 310 MB，内存降幅超过 91%**。

至于 `PDFPlumberLoader`，它在几页的财报表格抽提上确实准确，但千万不要直接拿它去硬扛几百页的大文档。我现在的做法是先做页级路由，只有命中有复杂网格线的少数页面，才单独切出来走表格增强解析。

### 3.2 扫描件与图文混排分流策略

流式解析还有一个容易忽略的坑：遇到扫描件或者全图页面时，直接抽文本会拿到一堆空字符串或者几百字节的页眉水印。如果继续盲目切分入库，只会把垃圾切片塞进向量库污染召回。

因此我在逐页生成器里加了一条轻量级判定规则：统计该页可提取有效字符数与页面内嵌图片覆盖率。如果单页有效字符少于 **40 个** 且图片面积占比超过 **60%**，就立刻把这一页标记为 `ocr_needed` 并投递到异步 OCR 队列。

这样既避免主解析 Worker 被重型 OCR 模型拖垮内存和 CPU，也保证了文字型页面能以最高吞吐秒级入库。实际运行下来，企业资料库里约 87% 的页面都能走快速通道，只有约 13% 的页面需要按页异步降级 OCR。

## 四、基于迭代器的流式加载与分片落盘实战

### 4.1 重写懒加载方法释放页级对象

LangChain 的 `BaseLoader` 其实早就预留了 `lazy_load()` 迭代器接口，只是默认很多业务代码没切过来。不过需要注意，仅仅把 `load()` 改成 `lazy_load()` 还不够，底层库如果一直持有页面缓存，循环跑完 800 页内存照样只增不减。

下面是我上线使用的精简版流式加载器，核心动作有三个：按起始页码支持断点续传、显式关闭文档句柄与按批次清理临时对象，以及提取块级坐标辅助双栏排序。

```python
import gc, fitz
from langchain_core.document_loaders import BaseLoader
from langchain_core.documents import Document

class StreamPdfLoader(BaseLoader):
    def __init__(self, path: str, start: int = 0, gc_n: int = 25):
        self.path, self.start, self.gc_n = path, start, gc_n

    def lazy_load(self):
        with fitz.open(self.path) as doc:
            for i in range(self.start, len(doc)):
                p = doc.load_page(i)
                txt = p.get_text("text", sort=True).strip()
                yield Document(page_content=txt, metadata={"page": i})
                del p, txt
                if (i + 1) % self.gc_n == 0:
                    fitz.TOOLS.store_shrink(100)
                    gc.collect()
```

这段代码里最关键的一行是 `fitz.TOOLS.store_shrink(100)`。MuPDF 内部为了加速翻页，默认维护了一块字体和图形对象缓存池，不主动 shrink 的话，它在处理几百页图文手册时会慢慢囤积几百 MB 的历史对象。

调用 `store_shrink(100)` 后，每 25 页主动清空一次内部缓存，再配合 Python 的 `gc.collect()`，整个 842 页解析过程的 RSS 曲线几乎是一条贴着 280～330 MB 的水平直线。

### 4.2 游标续传与临时文件清理

光有生成器还不够，消费端同样不能写成 `list(loader.lazy_load())`，否则前面的改造瞬间归零。消费端必须按小批次拉取、完成切分与向量入库后，再更新断点游标并释放当前批次引用。

```python
from itertools import islice

def ingest_in_batches(loader, splitter, store, cp_fn, doc_id: str, batch_size: int = 20):
    stream = loader.lazy_load()
    total_chunks = 0
    while batch := list(islice(stream, batch_size)):
        # 过滤扫描空页，避免垃圾切片污染向量库
        valid = [d for d in batch if len(d.page_content) >= 40]
        if valid:
            chunks = splitter.split_documents(valid)
            store.add_documents(chunks)
            total_chunks += len(chunks)
        last_page = batch[-1].metadata["page"]
        cp_fn(doc_id=doc_id, last_page=last_page, status="running")
    cp_fn(doc_id=doc_id, last_page=last_page, status="done")
    return total_chunks
```

这里有一个生产环境非常实用的细节：`batch_size` 不要设得太大。我测试过 `10`、`20`、`50`、`100` 四档，发现 **`batch_size=20`** 是综合最优值，既能摊薄 Embedding 接口的网络往返开销，又能把单批切分后的内存驻留控制在 30 MB 以内。

同时，若 `store.add_documents()` 在第 21 批突然遇到网络超时，数据库里保存的 `last_page` 仍停留在第 400 页。下次任务重试时直接传入 `start_page=401`，搭配基于 `sha256(doc_id:page:chunk_idx)` 的确定性文档 ID 覆盖写入，就能做到严格幂等不重复。

## 五、子进程隔离与容器资源上限护栏配置

### 5.1 为什么主进程无法回收碎片内存

哪怕你在单进程里老老实实写了 `del`、`gc.collect()` 和 `store_shrink(100)`，连续跑三天处理几千份异构 PDF 后，依然可能看到容器 RSS 从 300 MB 缓慢爬升到 1.4 GB 以上。这不是业务代码漏了引用，而是 Linux 下 `glibc malloc` 的内存碎片与多 Arena 滞留问题。

当 Worker 线程高频分配和释放几百 KB 到几 MB 的临时解析缓冲时，`glibc` 倾向于保留这些内存块而不立即归还内核。此时 Python 内部统计 `gc` 对象数很健康，但 `ps` 或 Kubernetes 监控看到的 RSS 却一路往上涨，直到某天被 `OOMKilled`。

### 5.2 子进程池硬隔离与自动重启

解决 C 扩展碎片最彻底的工程办法，不是去和垃圾回收器死磕，而是让**干脏活的进程具备可抛弃性**。通过 `ProcessPoolExecutor` 开启子进程隔离，并限制每个子进程最多处理 `max_tasks_per_child=5` 个文档后自动销毁重建，所有历史碎片瞬间归零。

```python
import multiprocessing as mp
from concurrent.futures import ProcessPoolExecutor, TimeoutError

def parse_range(path: str, start: int, end: int) -> list[dict]:
    import fitz
    with fitz.open(path) as doc:
        return [
            {"page": i, "text": doc.load_page(i).get_text("text", sort=True).strip()}
            for i in range(start, min(end, len(doc)))
        ]

def run_isolated(path: str, start: int, end: int, timeout_s: int = 90):
    ctx = mp.get_context("spawn")
    with ProcessPoolExecutor(1, mp_context=ctx, max_tasks_per_child=5) as pool:
        try:
            return pool.submit(parse_range, path, start, end).result(timeout=timeout_s)
        except TimeoutError:
            raise RuntimeError(f"parse timeout {start}-{end}")
```

注意这里我特意用了 `mp.get_context("spawn")`，而不是 Linux 默认的 `fork`。原因是父进程里如果已经初始化了 gRPC、HTTP 连接池或某些原生线程，`fork` 出来的子进程非常容易在锁竞争上死锁，挂住不动还占着内存。

另外，配合容器镜像层面的环境变量与 Kubernetes 资源上限，可以把整个解析池锁在安全边界内。下面是生产环境的 Worker 资源配置片段。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: pdf-ingest-worker
spec:
  replicas: 3
  template:
    spec:
      containers:
        - name: worker
          env:
            - { name: MALLOC_ARENA_MAX, value: "2" }
            - { name: OMP_NUM_THREADS, value: "1" }
            - { name: PDF_PAGE_BATCH, value: "20" }
            - { name: MAX_DOC_MB, value: "500" }
          resources:
            requests: { cpu: "500m", memory: "1Gi", ephemeral-storage: "2Gi" }
            limits:   { cpu: "2000m", memory: "2Gi", ephemeral-storage: "4Gi" }
```

这里 `MALLOC_ARENA_MAX=2` 是一个被严重低估的调优开关。它把 `glibc` 默认可能膨胀到 8×CPU 核数的内存池压回 2 个，单这一项配置就在压测里让多线程 Worker 的常驻虚拟内存和碎片 RSS 下降了约 22%。

为了确保基础依赖干净且临时盘隔离良好，我在 Dockerfile 里固定了精简基础镜像、非 root 运行用户以及专用临时目录。

```dockerfile
FROM python:3.11-slim
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 \
    MALLOC_ARENA_MAX=2 TMPDIR=/tmp/pdfwork
RUN apt-get update && apt-get install -y --no-install-recommends \
    libmupdf-dev gcc && rm -rf /var/lib/apt/lists/* \
    && mkdir -p /tmp/pdfwork && useradd -m appuser \
    && chown -R appuser:appuser /tmp/pdfwork
USER appuser
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY src/ ./src/
CMD ["python", "-m", "src.worker"]
```

不同体量的 PDF 显然不能用同一套超时和并发参数。下面这张表是我根据线上 30 天文档分布归纳的分档配置，直接挂在入库调度器上按文件大小路由即可。

| 文件大小分档 | 典型页数范围 | 批次大小 | 并发子进程 | 单容器内存上限 | 单批超时阈值 | 预期峰值 RSS |
| --- | --- | --- | --- | --- | --- | --- |
| 轻量（≤20 MB） | 1～80 页 | 40 页 | 2 | 1 GiB | 45 秒 | 240～320 MB |
| 常规（20～100 MB） | 80～300 页 | 20 页 | 1 | 2 GiB | 60 秒 | 280～420 MB |
| 大文件（100～300 MB） | 300～900 页 | 15 页 | 1 | 2 GiB | 90 秒 | 320～520 MB |
| 超大（>300 MB） | 900+ 页 | 10 页 | 1（独占 Pod） | 3 GiB | 120 秒 | 420～680 MB |

按大小分级路由之后，小文件依然能跑满吞吐，而超大文件被自然关进独占慢队列，既不会互相抢内存，也不会拖慢普通用户的实时上传体验。

## 六、断点元数据表与任务状态观测体系

### 6.1 关键监控指标与告警阈值

流式改造完成后，如果观测视角还停留在“任务成功/失败”两个布尔状态上，一旦出现某份畸形文档缓慢泄漏内存或者卡在某一页反复重试，排查成本会非常高。我专门在业务库里建了一张断点元数据表，把页级进度与峰值内存全部落盘。

```sql
CREATE TABLE pdf_ingest_checkpoint (
    doc_id        VARCHAR(64)  PRIMARY KEY,
    file_sha256   CHAR(64)     NOT NULL,
    total_pages   INT          NOT NULL,
    last_page     INT          NOT NULL DEFAULT -1,
    ocr_pages     INT          NOT NULL DEFAULT 0,
    peak_rss_mb   INT          NOT NULL DEFAULT 0,
    retry_count   INT          NOT NULL DEFAULT 0,
    status        VARCHAR(16)  NOT NULL,
    error_code    VARCHAR(32),
    updated_at    TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_pdf_cp_status ON pdf_ingest_checkpoint (status, updated_at);
```

除了断点表，每个批次结束都会打印一行结构化 JSON 日志，直接对接到日志平台检索，方便按 `doc_id` 或 `error_code` 秒级还原某一份文档的解析轨迹。

```json
{
  "ts": "2026-12-20T03:14:22Z",
  "trace_id": "tr_98a1c7f2",
  "doc_id": "manual_equip_v4",
  "page_range": "400-419",
  "parse_ms": 1140,
  "embed_ms": 2380,
  "rss_mb": 348,
  "valid_pages": 18,
  "ocr_routed": 2,
  "chunks_written": 64
}
```

每次发布新版本前，我也会用一条本地快速验收命令配合真实大文件跑一遍压测，确认峰值 RSS 与临时目录残留都在可控区间。

```bash
# 模拟 2Gi 内存限额运行单份大 PDF 流式压测并检查残留临时文件
docker run --rm --memory=2g --memory-swap=2g -e MALLOC_ARENA_MAX=2 \
  -v $(pwd)/samples:/data:ro pdf-ingest-worker:latest \
  python -m src.bench --file /data/manual_328m.pdf --batch 20
# 在宿主机另开窗口采样容器内存曲线
docker stats --no-stream --format "{{.Name}}\t{{.MemUsage}}\t{{.MemPerc}}"
# 检查生产 Pod 临时盘与 OOM 记录
kubectl get pods -l app=pdf-ingest-worker -o custom-columns=NAME:.metadata.name,RESTARTS:.status.containerStatuses[0].restartCount
```

把 `--memory-swap=2g` 和 `--memory=2g` 设为相同值很关键，这样等于禁用 swap，能够在测试机上第一时间真实暴露峰值内存问题，而不是等上了禁用 swap 的生产节点才炸雷。

### 6.2 异常文档隔离与降级重试

生产环境总会混进一些“毒文档”，比如加密 PDF、损坏的交叉引用表、嵌了几万张超大图元导致单页渲染卡死的文件。我给告警指标和自动隔离规则定了一套清晰阈值，避免人工半夜被无意义报警吵醒。

| 监控指标 | 预警阈值（Slack/钉钉） | 紧急阈值（电话/Pager） | 自动保护动作 |
| --- | --- | --- | --- |
| 容器 RSS 使用率 | >70%（持续 3 分钟） | >85%（持续 1 分钟） | 暂停拉取新大文件任务 |
| 单批解析耗时 | >45 秒 | >90 秒 | 强杀子进程并降级 `batch=5` |
| 单文档连续重试 | ≥2 次 | ≥3 次 | 转入死信队列并标记 `quarantined` |
| 待处理队列积压 | >200 份 | >800 份 | 触发 HPA 扩容 Worker 副本 |
| 临时盘使用率 | >65% | >85% | 启动孤儿临时文件清扫任务 |
| 单日 `OOMKilled` | ≥1 次 | ≥3 次 | 回滚最近解析器变更版本 |

只要连续失败 3 次，文档就会被自动挪进死信隔离表并附上具体 `error_code`（如 `ENCRYPTED_PDF`、`CORRUPT_XREF`、`PARSE_TIMEOUT`），前端直接给用户展示可读原因，而不再死循环阻塞整个入库池。

## 七、压测复盘与六个高频避坑实战清单

### 7.1 优化前后压测收益对比

完成流式改造、子进程隔离和分级路由后，我用同一份 328 MB/842 页手册以及一批共 1,000 份混合文档重新做了全链路压测。下面这组前后对比数字非常说明问题。

```text
328MB PDF 内存曲线对比（容器硬限额 2048 MB）
改造前 load()  : 650MB -> 1420MB -> 2680MB -> 3980MB [OOMKilled!]
改造后 stream(): 210MB ->  310MB ->  328MB ->  318MB ->  305MB [DONE]
```

| 评估指标 | 改造前（默认 `load()`） | 改造后（流式 + 子进程） | 变化幅度 |
| --- | --- | --- | --- |
| 328 MB 文档峰值 RSS | 3,640～3,980 MB（OOM） | 318～348 MB | 下降约 91% |
| 328 MB 文档总耗时 | 298 秒（不含崩溃重试） | 89 秒（含 Embedding） | 提速约 3.3 倍 |
| 单日大文件 `OOMKilled` | 平均 4.2 次/天 | 0 次（连续 30 天） | 清零 |
| 崩溃后恢复重算比例 | 100% 全量重跑 | ≤1 个批次（20 页） | 浪费降 97%+ |
| 单 Pod 并发支撑 | 仅 1 份（>100 MB 必崩） | 2～4 份混合任务 | 吞吐翻倍 |
| 月度解析节点成本 | 需 4 核 8 GiB × 4 台 | 仅 2 核 2 GiB × 3 台 | 节省约 68% |

省下的还不只是服务器账单。以前每次遇到大文档崩溃，值班同学都要手动进队列删消息、查哪一页卡住、再调大内存临时重跑；改造后整整一个月没有再因为 PDF 解析半夜被叫醒过。

### 7.2 六个高频坑与避坑方案

把这几次踩雷和压测里遇到的典型问题压缩成六个高频坑，基本覆盖了 LangChain 文档加载优化里 90% 的故障点：

| 编号 | 高频坑现象 | 根本原因 | 避坑方案与参数 |
| --- | --- | --- | --- |
| 1 | 改了 `lazy_load()` 内存照样爆 | 下游写 `list(loader.lazy_load())` 或一次性 `split_documents` | 严格用 `islice` 分批消费，每批上限 20 页 |
| 2 | 长跑几天后 RSS 缓慢爬升 | MuPDF 内部缓存与 `glibc malloc` 碎片未回收 | 每 25 页调 `store_shrink(100)`，子进程 `max_tasks_per_child=5` |
| 3 | 子进程池偶发彻底卡死 | Linux 默认 `fork` 复制了已加锁的线程或连接池 | 显式设置 `mp.get_context("spawn")` 启动子进程 |
| 4 | 扫描件入库后召回全变噪声 | 空白/纯图页仅抽到页眉水印也被切分入库 | 有效字符 <40 且图片占比 >60% 时分流异步 OCR |
| 5 | 断点续传后向量库重复翻倍 | 随机 UUID 导致重试时重复写入同一批切片 | 使用 `sha256(doc_id:page:chunk_idx)` 做确定性主键幂等覆盖 |
| 6 | 容器没报错但节点磁盘打满 | 流式下载的临时 PDF 遇到异常分支未 `unlink` | 用 `try...finally` 清理，并配定时任务清扫超 2 小时残留文件 |

## 八、上线前检查清单与持续演进建议

### 8.1 上线前检查清单逐项核对

如果你也准备把团队里的文档加载流水线升级到流式防爆版本，建议上线前逐条核对以下清单：

- [ ] 全链路已消除 `loader.load()` 和 `list(lazy_load())`，最大内存批次 ≤20 页。
- [ ] 已引入 `fitz.TOOLS.store_shrink(100)` 与定期 `gc.collect()`，并验证 800 页文档 RSS 平稳。
- [ ] 重型解析已放进 `spawn` 模式子进程池，且配置 `max_tasks_per_child=5` 自动重启。
- [ ] 容器已设置 `MALLOC_ARENA_MAX=2`、`OMP_NUM_THREADS=1` 及明确的 memory/ephemeral-storage 上限。
- [ ] 已实现基于文件大小的分档路由与超时熔断（默认单批 60～90 秒）。
- [ ] 已上线 `pdf_ingest_checkpoint` 断点表和确定性切片 ID，断点续传演练验证无重复向量。
- [ ] 扫描件/加密/损坏 PDF 均已接入死信隔离与异步 OCR 分流，不会阻塞主队列。
- [ ] 已用 `--memory=2g --memory-swap=2g` 完成真实 >200 MB 文档压测，峰值 RSS 低于限额 60%。

### 8.2 后续多模态解析演进方向

把内存稳住只是第一阶段。对于工程图纸、跨页财报表格以及复杂公式这类非纯文本内容，后续我计划在“页级路由”之后再挂一条多模态视觉模型旁路：普通文字页继续走 30 毫秒/页的 `PyMuPDF` 极速通道，仅针对判定为高价值图表页的 5%～10% 页面，按需渲染成合理 DPI 的切片图交给视觉模型结构化提取。

这样既守住了大文件入库的内存与成本红线，又能把复杂版面的知识召回准确率再往上抬一个台阶。工程优化很多时候不需要炫技，把每一份中间对象的生命周期管死，就已经赢了一大半。
