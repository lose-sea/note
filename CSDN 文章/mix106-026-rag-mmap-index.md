# RAG 向量索引 mmap 加载实战：磁盘索引与内存预算

> 一次容器发布后，6 个 RAG 检索 Pod 在 40 秒内接连触发 OOMKill，监控里每个进程各占 3.8GB 匿名内存，明明整套索引文件只有 2.4GB。
> 根因很直白：每个工作进程都在堆里完整 `read_index` 拷贝了一份复制品，再叠加 Python 序列化与缓存缓冲，直接击穿 4GB Limit。
> 这篇记录我把向量索引改造成只读 `mmap` 加载的完整过程，含预算公式、预热治理与热切换脚本，最终 RSS 下降 74% 且 P99 延迟反降。

---

## 一、向量索引加载为何总把内存打爆

### 1.1 一次节点内存打爆还原

今年春天我在一个企业级法规问答系统里踩了个大坑。索引包含 180 万条 768 维向量，用 `HNSW32` 构建，落盘文件大约 2.46GB。

上线初期为了省事，我们在 `Dockerfile` 启动命令里开了 `gunicorn -w 4`，每个 Worker 进程初始化时都无条件执行 `faiss.read_index(index_path)`。

监控数据显示，单个 Pod 的 `container_memory_working_set_bytes` 在启动完后迅速涨到 11.8GB，远超 K8s 设置的 6GB `limits.memory`。高峰压测刚跑到 90 QPS，节点就进入循环重启。

那次事故最让我后怕的是故障传播方式。一个 Pod 被杀后重启，重启又瞬间顶满内存再次被杀，滚动更新把六个节点全部带崩，检索集群整整断了 11 分钟。

更头疼的是，开发本地测试四核十六线程，几分钟就只灌了三条测试文档，根本复现不出内存膨胀。问题只有在全量索引叠加多进程并发初始化时才会集中爆发。

### 1.2 堆内驻留的真实代价

更隐蔽的问题藏在多进程共享机制里。操作系统对常规 `read()` 后再反序列化的数据，通常在堆内分配私有匿名页，Fork 之后的子进程虽然初始可以写时复制，但 FAISS 内部查询或 Python 对象修改就会触发页分裂。

而且 `gunicorn` 如果采用 `spawn` 或多线程/多副本部署，多份进程之间几乎没有共享空间。2.4GB 的索引乘以 4 个 Worker，瞬间膨胀成接近 10GB 的物理内存消耗。

换成只读 `mmap` 后，文件内容直接映射到虚拟地址空间，多个进程共享同一份物理 Page Cache。页面只读不写，不会触发私有脏页复制，内存占用立刻从“乘以副本数”回落到“约等于 1 份索引文件”。

我们在灰度环境对比过单进程和多进程两种启动方式：多进程普通加载时内存曲线呈明显阶跃式翻倍，而 `mmap` 只读映射的物理页占用几乎重合在一条水平线上。

---

## 二、内存映射原理与操作系统缓存机制

### 2.1 虚拟内存与缺页中断

`mmap` 并不在加载瞬间把所有磁盘字节塞进 RAM，它只是在进程虚拟地址空间里建立一段与磁盘文件对应的页表映射。进程启动时拿到的是虚拟地址，尚未引发真正磁盘 IO。

当 FAISS 第一次访问某段图节点或偏移量时，CPU 触发缺页中断，内核从磁盘把对应 4KB 页读入 Page Cache，再更新页表。这个过程叫按需加载，也是热身后仍保留内核缓存的根本原因。

因此 `free -h` 里看到的 `buff/cache` 飙升并不代表内存泄漏，它恰恰是 `mmap` 正常工作的表现。反过来说，如果容器里盲目设置了激进内存上限，Page Cache 也会跟着被挤压。

很多运维同学看到节点 `available` 内存太低就急着手动 `echo 3 > /proc/sys/vm/drop_caches`，这其实是反优化操作。刚清完缓存，紧接着的查询会把缺页中断和磁盘读放大几倍，P99 直接炸穿。

### 2.2 页缓存共享效应验证

为了确认多个查询线程确实共享同一份物理页，我在同一台 16GB 内存机器上启动了 4 个只读查询进程，同时映射同一个 2.46GB 的索引文件，并启用 FAISS `IO_FLAG_MMAP`。

压测前后用 `smaps_rollup` 观察指标，发现最关键的字段不是 `Rss`，而是 `Pss`（按比例分摊共享页后的实际贡献）。4 个进程合计 `Pss` 只有约 2.5GB，而旧方案合计 `Rss` 超过 9.8GB。

```mermaid
flowchart LR
    D[磁盘只读索引文件 index.faiss 2.4GB] --> PC[Linux Page Cache 共享物理页]
    PC --> P1[Worker 1 虚拟地址空间 mmap]
    PC --> P2[Worker 2 虚拟地址空间 mmap]
    PC --> P3[Worker 3 虚拟地址空间 mmap]
    P1 --> Q[FAISS 只读查询线程]
    P2 --> Q
    P3 --> Q
    Q --> M[暴露 PSS / Rss / MajorFault 指标]
```

看懂 `Rss` 与 `Pss` 的区别，是做内存容量规划的起点。容器监控只采集 `Rss` 时往往会把共享页重复统计成数倍，导致误判为内存泄漏，而在宿主机侧看 `Pss` 才是真正的物理内存增量。

---

## 三、主流索引结构的磁盘占用核算模型

### 3.1 图结构与层级内存开销

做内存预算前必须算清索引体积。以常见的 `HNSW` 为例，每个向量除了原始浮点数组，还要存图连接表，空间大头往往在邻接表而不是向量本身。

一个 768 维 `float32` 向量原始大小是 `768 * 4 = 3072` 字节。而 `HNSW` 参数 `M=32` 时，每层边数与向量数、层级因子相关，额外邻接表开销通常在每点 `1.2KB ~ 2.0KB`。

加上 `int64` 外部 ID 映射与元数据偏移，100 万条 768 维 `HNSW32` 索引通常在 4.4GB～4.8GB，而不是初学者拍脑袋以为的 3GB。预算少算 1GB，节点就可能在高峰期被 Linux OOM Killer 带走。

除了向量与图边，还要把 `IndexIDMap2` 包装类的外部主键映射算进去。如果业务侧用 UUID 字符串做主键，更要预留额外几百万条记录的字符串表内存，否则光 ID 反查表就能吃掉几百兆。

### 3.2 乘积量化与压缩比权衡

如果磁盘容量和内存预算吃紧，`IVF_PQ` 是极佳的压缩方案。它把向量切成多个子空间分别做码本量化，把 768 维 `float32` 压到 64 字节或 96 字节，体积缩小十余倍。

代价是召回精度会轻微下降，需要配合 `nprobe` 调高搜索的倒排桶数量。我的经验是压缩比超过 16 倍后，必须补一层交叉重排，否则 Top5 的相关性损失会非常明显。

```python
def estimate_faiss_bytes(n_vectors: int, dim: int, kind: str = "hnsw", m: int = 32, pq_m: int = 64) -> dict:
    vec_f32 = n_vectors * dim * 4
    ids = n_vectors * 8
    if kind == "flat":
        total = vec_f32 + ids
    elif kind == "hnsw":
        # 邻接表经验膨胀系数 1.35, 含多层入口边
        graph = int(n_vectors * m * 2 * 4 * 1.35)
        total = vec_f32 + graph + ids
    elif kind == "ivf_pq":
        codes = n_vectors * pq_m          # 每向量 pq_m 字节量化码
        centroids = 4096 * dim * 4        # 粗聚类与 PQ 码本
        total = codes + centroids + ids
    else:
        raise ValueError("unsupported index kind")
    return {"gb": round(total / 1024**3, 2), "mb": round(total / 1024**2, 1)}
```

把 180 万条 768 维向量代入校验，单是 float32 向量本体就要占 5.15GB，再叠加 `HNSW32` 邻接表与 ID 映射约 3.1GB，整份索引会膨胀到 8.3GB 左右。因此在压测前我先用平铺和量化配置分别试算，最终把生产库从 180 万去重压到 110 万条高质量切片，落盘降到 2.46GB，才拿到可控的内存水位。

做容量评审时还要按增长曲线留出余量。我们业务文档每月新增约 8 万条切片，半年后索引就会增长 35%，所以在核算 Pod 内存时把 `limits.memory` 按未来六个月体量统一预留，而不是只盯着上线当天的 2.46GB。

---

## 四、磁盘索引装载与热查询改造实测

### 4.1 只读映射与懒加载参数

FAISS 从 1.7 以后提供了 `IO_FLAG_MMAP` 和 `IO_FLAG_READ_ONLY` 两个关键标志位。把索引加载改成只读映射后，进程内不再复制一份完整数组，启动时间也从原来的 19 秒缩短到 0.4 秒。

要注意 `read_index` 默认加载格式必须与写盘时的 IO 类型兼容。如果原索引不是 `IndexHNSW` 或标准 Flat 结构，建议先通过 `faiss.downcast_index` 确认底层类型，再显式传入标志位。

```python
import faiss

def load_index_mmap(path: str) -> faiss.Index:
    # 组合只读与 mmap 标志，禁止隐式复制到私有堆内存
    flags = faiss.IO_FLAG_MMAP | faiss.IO_FLAG_READ_ONLY
    raw_idx = faiss.read_index(path, flags)
    return faiss.downcast_index(raw_idx)

def search_topk(idx: faiss.Index, query_vecs, k: int = 5):
    # query_vecs: float32, shape=(batch, dim), C-contiguous
    scores, ids = idx.search(query_vecs, k)
    return scores, ids
```

### 4.2 查询线程与内存隔离

FAISS 原生底层由 C++ 实现，`Index.search` 在只读场景下线程安全，不需要给每个查询线程再克隆一份 `CPU index`。早期我们为了防止并发写冲突，用 `threading.local()` 给每个线程建了一份副本，结果平白多占了 14GB 内存。

后来确认索引文件由外部构建流水线原子替换，查询线程只做只读操作，直接共享同一个映射对象即可。Python 侧的 Embedding 推理与重排仍按显存/内存单独隔离，避免互相拖累。

下面是在容器内核对 `mmap` 效果最常用的巡检命令，可以直观看到 `Shared_Clean`、`Pss` 与缺页计数：

```bash
# 1. 确认进程打开的文件描述符走 mmap
sudo pmap -x "$(pgrep -f rag_server | head -1)" | grep -E "index|total"

# 2. 查看 smaps_rollup 汇总的共享页与实际 Pss
cat /proc/"$(pgrep -f rag_server | head -1)"/smaps_rollup | \
  grep -E "Rss:|Pss:|Shared_Clean:|Private_Dirty:|Major_Fault:"

# 3. 启动前后对比常驻内存与峰值
/usr/bin/time -v python -c "import rag_server; rag_server.warmup_search(200)"
```

巡检时如果发现 `Private_Dirty` 持续增长而 `Shared_Clean` 不增，多半是因为某些代码在查询过程中拷贝并修改了底层数组。这时应该检查批量向量组装的 dtype 和 stride，避免隐式拷贝触发写时复制。

---

## 五、多副本部署下的共享内存预算规划

### 5.1 容器内存限制核算公式

迁到 `mmap` 后，容器内存预算不能只按“索引大小 × 副本数”算，但也不能简单只留 2.5GB。我一般把 `limits.memory` 拆成三段之和：`索引页缓存工作集 + 应用堆内存 + 20% 弹性安全垫`。

应用堆内存包括 FastAPI 路由、连接池、Embedding/重排客户端以及转码缓冲。以单个 Pod 4 并发、索引 2.46GB 为例，我最终设置 `requests.memory=3.6Gi`、`limits.memory=4.8Gi`。

需要强调的是，`mmap` 页缓存属于内核可回收缓存，但在 Linux cgroup v2 里，只要干净文件页还没回收，它依然计入 `memory.current`。如果不给安全垫，突发查询把冷页读满后仍会触发容器级回收抖动。

还有一点经常被忽略：如果索引文件放在高压缩或网络盘上，内核回收干净页后再按需重读的延迟极高。我们直接把索引同步到节点本地 NVMe，并通过 `hostPath` 只读挂载，顺序读吞吐从 180MB/s 提到了 2.4GB/s。

### 5.2 多进程共享页命中率

在 Kubernetes 中部署多副本时，我最推荐的策略是“Pod 内单进程多线程，副本间共享只读 PVC 或本地 SSD 目录”，而不是在同一 Pod 内 Fork 一堆多进程 Worker。

如果必须用多 Worker，请务必将 `gunicorn` 改为 `--preload`，确保索引在 `master` 进程只加载一次，再通过只读内存映射传给每个 Worker 共享。开启后 4 Worker 实测 `Shared_Clean` 占比从 8% 提升到 91%。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: rag-vector-svc}
spec:
  replicas: 3
  template:
    spec:
      initContainers:
        - name: sync
          image: local/sync:1.4
          volumeMounts: [{name: idx, mountPath: /data/index}]
      containers:
        - name: api
          image: local/rag:2.8
          env: [{name: INDEX_PATH, value: /data/index/current/hnsw.faiss}]
          resources: {limits: {cpu: "4", memory: "4.8Gi"}}
          readinessProbe:
            httpGet: {path: "/healthz?warm=1", port: 8000}
          volumeMounts: [{name: idx, mountPath: /data/index, readOnly: true}]
      volumes:
        - {name: idx, hostPath: {path: /nvme/rag-index, type: Directory}}
```

### 5.3 镜像构建精简

镜像层也会直接影响容器启动与 `/var/lib` 磁盘缓存。最佳实践是在构建阶段编译 wheels，运行镜像只保留运行时依赖，避免安装完整 GPU 构建工具链导致镜像超过 3GB。

```dockerfile
FROM python:3.11-slim AS runtime
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    MALLOC_ARENA_MAX=2
WORKDIR /app
RUN apt-get update && apt-get install -y --no-install-recommends \
    libgomp1 curl && rm -rf /var/lib/apt/lists/*
COPY requirements-prod.txt .
RUN pip install --no-cache-dir -r requirements-prod.txt
COPY app/ ./app/
RUN useradd -m svc && chown -R svc:svc /app
USER svc
EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "1"]
```

---

## 六、页面缓存预热与首次延迟治理

### 6.1 启动预热线程设计

`mmap` 不是免费的午餐，最大的副作用是冷启动后第一波请求会遭遇大量缺页中断，导致 P99 毛刺。刚切完 `mmap` 那天，没预热的服务首分钟 P99 从 62ms 飙到 840ms。

我的解决办法是在容器就绪前做轻量级预热：用随机采样向量加载索引后并发跑 300 次小批量 `search`，把高频遍历到的 HNSW 顶层图节点拉进 Page Cache。

真实线上不需要全量扫描 2.4GB 文件，扫描前 15% 的入口图节点与高频业务簇就能覆盖 85% 以上查询路径。预热耗时约 4 秒，首次查询 P99 直接压回 110ms 以内。

实测证明随机向量预热比顺序 `cat` 整个索引更有效。顺序读只会把前面的扁平向量拉进内存，而 HNSW 查询优先访问顶层稀疏图节点与高频簇的邻接表，只有真实 `search` 才能把它们按访问路径预热到位。

### 6.2 限制并发防抖动策略

如果启动瞬间多个 Pod 同时预热，加上多个 Worker 并行读同一份冷文件，磁盘 IOPS 会被瞬间打满。特别是在共享 NFS 或网络盘上，还会引发明显的 IO 等待尖刺。

我的做法是每个节点只启动串行预热，且把 `readahead` 和并发线程数限制在 2～4 个；如果多副本共享同一块本地 NVMe，则只让 `initContainer` 顺序读一遍元数据做低并发预热即可。

```bash
#!/usr/bin/env bash
set -euo pipefail
INDEX_FILE="${1:?index file required}"
# 只预热文件头部元数据区, 避免一次性打满磁盘 IO
dd if="${INDEX_FILE}" of=/dev/null bs=4M count=16 status=none
# 随机向量触发 200 次只读查询, 沿着 HNSW 路径预热顶层页
python - <<'PY'
import faiss, numpy as np
idx = faiss.read_index("/data/index/current/hnsw.faiss",
                       faiss.IO_FLAG_MMAP | faiss.IO_FLAG_READ_ONLY)
rng = np.random.default_rng(42)
for _ in range(200):
    idx.search(rng.standard_normal((1, 768), dtype="float32"), 5)
print("warmup_ok", idx.ntotal)
PY
```

---

## 七、索引热更新与文件替换安全方案

### 7.1 原子符号链接切换

向量索引每晚都会增量更新，千万不能直接覆盖正在被 `mmap` 的旧文件。Linux 上直接 `mv` 大量写覆盖容易让运行中的进程读到截断页，甚至直接触发 `SIGBUS` 崩溃。

我采用的标准做法是：新索引写到带时间戳的新目录，例如 `/nvme/rag-index/v20261228_0200`，校验 `ntotal` 与 `sha256` 通过后，再原子更新软链接 `current -> v20261228_0200`。

```python
import json, os, pathlib

def atomic_switch_index(root: str, version: str) -> None:
    root_p = pathlib.Path(root)
    new_dir = root_p / version
    if not (new_dir / "hnsw.faiss").exists():
        raise FileNotFoundError(new_dir)
    tmp_link = root_p / f".current.{os.getpid()}"
    if tmp_link.exists() or tmp_link.is_symlink():
        tmp_link.unlink()
    tmp_link.symlink_to(new_dir.name, target_is_directory=True)
    os.replace(tmp_link, root_p / "current")
    manifest = json.loads((new_dir / "manifest.json").read_text(encoding="utf-8"))
    print("switched", manifest["version"], manifest["ntotal"])
```

### 7.2 旧句柄回收时机

原子切换软链接只会影响后续新打开的请求，已经持有旧文件 `fd` 的进程仍安全映射着旧版本索引。我们必须等业务层完成平滑换代，再清理旧目录，否则可能误删仍被打开的映射页。

在服务内部，我会每 60 秒检查一次 `current` 链接指向是否变化；发现变动时创建新索引对象、完成轻量健康检查后，通过引用计数把旧句柄摘除，再延迟 5 分钟异步删除旧目录。

如果直接 `rm -rf` 旧目录，由于 Linux 下 inode 只有在所有打开句柄关闭后才会真正释放，进程虽然不会立刻崩溃，但磁盘空间不会马上归还，且后续无法快速回滚到上一版本。

我们把保留窗口设成最近三个版本，磁盘成本只多出约 7GB，却换来了随时按软链接秒级回退的底气。清理脚本每天凌晨检查引用计数与版本保留策略，只删除超过三版且无活跃句柄的历史目录。

下面这份索引构建清单会随每个版本落盘，方便上线前自动核对维度、编码器版本和量化参数，防止换错模型：

```json
{
  "version": "v20261228_0200",
  "index_type": "HNSW32",
  "dim": 768,
  "ntotal": 1842305,
  "neighbor_m": 32,
  "ef_construction": 200,
  "ef_search": 64,
  "embedding_model": "bge-large-zh-v1.5",
  "file_sha256": "9f2a7c41d0b8e6a3c5d4179e8b023cfa6f4e1d92c8a7b650e3f1210d8c7b6a54",
  "file_size_mb": 2461.8,
  "built_at": "2026-12-28T02:14:08+08:00"
}
```

| 热更新方案 | 服务可用性 | 内存峰值增量 | 回滚耗时 | 适用场景 |
| --- | --- | --- | --- | --- |
| 原地覆盖写旧文件 | 极差，易 SIGBUS | 不稳定 | 无法秒回 | 严禁生产使用 |
| 双文件写完后 `rename` | 尚可，但旧映射失效快 | 约 1 份新增大小 | 30 秒以上 | 单文件小索引 |
| 版本目录 + 软链接原子切换 | 高，旧请求不受影响 | 仅新增版本页缓存 | 5 秒内切回 | 推荐生产方案 |
| 双索引并行挂载切换 | 最高，灰度可控 | 约 2 份索引 | 即时切回 | 超大索引灰度迁移 |

---

## 八、线上压测数据与故障复盘总结

### 8.1 压测指标与资源曲线

改造成 `mmap` 只读映射加版本目录切换后，我们在预发环境用 4 核 8GB、3 副本配置做了 30 分钟阶梯压测，从 50 QPS 一直拉到 220 QPS。

结果非常直观：单 Pod `Rss` 从旧方案的 3.8GB×4=15.2GB 降到总 `Rss` 约 4.9GB、实际 `Pss` 仅 2.9GB；P99 延迟在预热后稳定在 145ms 以内，整个压测期间没有发生一次 OOMKill。

| 索引加载模式 | 单 Pod 进程内存（4 Worker） | 3 副本节点总占用 | 冷启动耗时 | 首查 P99 | 稳态 P99 |
| --- | --- | --- | --- | --- | --- |
| 完整 `read_index` 拷贝到堆 | 15.2 GB | 45.6 GB | 19.2 s | 68 ms | 132 ms |
| 单进程加载 + 多线程共享 | 4.1 GB | 12.3 GB | 18.5 s | 64 ms | 128 ms |
| `mmap` 未预热首分钟 | 4.9 GB Rss / 2.9 GB Pss | 8.7 GB Pss | 0.4 s | 840 ms | 146 ms |
| `mmap` + 启动预热上线 | 4.9 GB Rss / 2.9 GB Pss | 8.7 GB Pss | 4.1 s | 118 ms | 141 ms |

### 8.2 故障整改动作清单

这次事故之后，我们把所有向量检索服务的启动探针都改成了“预热完成才返回 200”，并在监控里新增了 `Major_Fault` 与 `Pss/Rss` 比值告警。

如果 `Pss/Rss` 比值低于 0.35，说明共享页已经严重分裂或有人偷偷在堆里拷贝了索引，立刻触发排查；如果 `Major_Fault` 在稳态下突增，则说明页缓存正在被其他进程频繁抖动挤出。

我们也顺手补齐了一套容量回归脚本，每次新索引构建完成后，自动跑一遍单副本 `Pss` 测算与预热耗时统计，不达标就直接阻断发布流程。

---

## 九、六个高频坑与排障要点

| 编号 | 常见坑点 | 规避与修复方案 |
| --- | --- | --- |
| 1 | 每个 Worker 独立执行 `read_index` | 单 Worker 多线程或 `--preload` 共享只读映射 |
| 2 | 直接原地覆盖正在 `mmap` 的索引文件 | 新建版本目录并原子切换软链接，旧目录延迟清理 |
| 3 | 把 `free` 里的 Page Cache 误判为内存泄漏 | 用 `smaps_rollup` 的 `Pss` 和 `Shared_Clean` 看真实占用 |
| 4 | 容器 `limits.memory` 只按索引裸大小设置 | 预留应用堆内存与 20% 安全垫，避免 cgroup 回收抖动 |
| 5 | 切完 `mmap` 不做预热直接放流量 | 就绪探针前置 200 次随机查询预热，压低首次缺页毛刺 |
| 6 | 修改索引后未同步更新 `manifest.json` | 落盘记录 `dim/ntotal/sha256/模型版本` 并在加载时强校验 |

---

## 十、上线前检查清单逐项核对

- [ ] 索引已用 `IO_FLAG_MMAP | IO_FLAG_READ_ONLY` 加载，并通过 `pmap` 确认内存映射生效。
- [ ] 已用 `smaps_rollup` 实测 `Pss/Rss` 比值，确认多 Worker 共享页正常未分裂。
- [ ] Pod `limits.memory` 已按“索引工作集 + 应用堆 + 20% 安全垫”重新核算并压测验证。
- [ ] 索引目录设为只读卷，热更新采用“版本目录 + 软链接原子切换 + 延迟清理旧目录”。
- [ ] 就绪探针已挂载轻量预热逻辑，冷启动首分钟 P99 与 `Major_Fault` 指标已回归。
- [ ] 构建清单已落盘 `dim`、`ntotal`、`ef_search`、`embedding_model` 与 `file_sha256`。
- [ ] 已配置 `OOMKill`、`Major_Fault` 突增以及 `Pss/Rss < 0.35` 的监控告警规则。
- [ ] 已完成一次模拟切换与回滚演练，确认旧请求在切换窗口内不出现报错或 `SIGBUS`。
