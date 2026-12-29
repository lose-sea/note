# 推理服务模型加载内存峰值实战：分片加载与 offload

> 一次把 72B 模型放到 2 张 48GB 显卡的部署，服务在启动第 73 秒被 OOM Killer 带走，而 GPU 显存只用了 62GB。
> 真正爆掉的不是显存，而是主机内存：多个 rank 同时读 safetensors，页缓存叠上临时张量，机器只剩不到 3GB 余量。
> 这篇把我们从 200 多次启动失败里总结出的分片加载与 offload 方案拆开，给出预算公式、参数与上线检查清单。

## 一、内存峰值到底花在哪里

去年双十一前，我们把 Qwen2.5-72B 的 BF16 权重放到 2 张 48GB L20 上，靠 `--cpu-offload-gb 58` 顶住显存缺口。压测时单路吞吐只有 24 token/s，业务能接受，真正拦住上线的是启动阶段的主机内存峰值。

最初镜像在 256GB 内存的节点上启动 4 次，3 次被 OOM Killer 直接杀掉，日志最后一行永远停在 `Loading safetensors checkpoint shards`。更迷惑的是 `nvidia-smi` 那一刻只显示 62GB 显存占用，看起来离 96GB 上限还有不少余量。

### 1.1 峰值构成拆解

排查后发现，主机内存不是只有模型权重一份。safetensors 读盘会进 page cache，框架再把分片反序列化成张量，中间还会出现拼接或 dtype 转换的临时副本；多个 TP rank 同时启动时，这些峰值会叠加，而不是平均分掉。

我们把 72B、TP=2、offload 58GB 的一次失败启动拆成下表。第二行的匿名内存和第三行的 offload 池都属于不可回收内存，cgroup 触及上限后内核只能杀进程，不会帮你把页缓存让出来。

| 组成项 | 72B/TP2 实测 | 是否可回收 | 治理手段 |
|---|---|---|---|
| Safetensors 页缓存 | 约 145 GB | 可回收，随内存压力释放 | 使用 mmap 共享读，错峰预热 |
| 进程匿名内存与临时张量 | 峰值约 52 GB | 不可回收 | 逐分片释放，限制并发 rank |
| CPU offload 权重缓冲 | 固定 58 GB | 不可回收，pinned 更甚 | 按层预算，优先使用普通内存 |
| Python 与 CUDA 运行时 | 约 9 GB | 不可回收 | 合并 worker，限制线程数 |
| 其他 sidecar 与日志缓存 | 约 6 GB | 部分可回收 | 设置 memory.high 与日志限速 |

从表里能看出两个关键信号。第一，page cache 看似很大，但它可回收，真正危险的是约 111GB 的匿名内存加固定池；第二，offload 池是启动后常驻的，不能拿热启动的读数来做容量规划。

### 1.2 一次真实 OOM 复盘

失败那次，我把 4 个进程的 `VmRSS` 每 2 秒抓一次，发现 rank0 还在读第 4 个分片时，rank1 已经开始加载第 1 个分片。两边同时出现 `read` 临时副本，主机只剩 2.7GB 可分配内存。

于是内核 OOM Killer 选中了 RSS 最大的 rank1。它一死，rank0 卡在 NCCL 建组，服务既没有退出码，也没有就绪日志，Kubernetes 只看到容器反复重启，排查成本被拉得很高。

图 1 是我们最终落地的加载流程：先读索引做预算，再按分片逐个映射，搬完立即释放并归还内存，最后才初始化 KV Cache 与 CUDA Graph。

```mermaid
flowchart TD
    A[读取 index.json] --> B[按 shard 建立权重清单]
    B --> C{剩余主机内存充足?}
    C -- 否 --> D[暂停加载并触发回收]
    D --> C
    C -- 是 --> E[safe_open 映射单个 shard]
    E --> F[张量搬至 GPU 或 CPU offload 池]
    F --> G[释放临时张量并 malloc_trim]
    G --> H{还有下一个 shard?}
    H -- 是 --> E
    H -- 否 --> I[初始化 KV Cache 与 CUDA Graph]
    I --> J[就绪探针通过]
```

这张图里有三个刹车点：预算不足时暂停、每个分片结束做一次内存归还、所有 rank 在进入 KV Cache 初始化前做一次屏障。后面每一节都围绕这三个动作展开。

## 二、分片加载的核心约束条件

### 2.1 分片清单核对

很多人只检查 `model.safetensors.index.json` 里的 `weight_map` 有没有缺失，却忽略分片大小分布。72B BF16 通常切成 15～19 个分片，最大一片可以到 4.8GB；在 128GB 节点上，这一片乘以 rank 数和临时副本系数就可能撑爆内存。

启动脚本第一步应把分片文件、权重名数量和实际字节数打印出来，并与发布清单做哈希比对。我们踩过一次发布事故：权重少同步了最后一个 shard，进程启动到 90% 才报 missing key，白白占着 GPU 4 分钟。

另外要确认是否存在重复权重名、空 shard，以及被其他任务写坏的临时文件。safetensors 会校验 header 和偏移，但不会替你检查目录里混入了多个版本的权重。

### 2.2 单进程内存预算

预算公式可以写得很朴素：单 rank 峰值约等于运行时基线，加上最大分片乘以读取副本系数，再加上分到本 rank 的 offload 容量。运行时基线包含 Python 解释器、CUDA 上下文、NCCL 缓冲和 tokenizer，实测 8～10GB，不能忽略。

读取副本系数取决于实现。用 `safe_open` 逐张量映射并立即拷贝，系数可以压到 1.2 左右；先 `read()` 整片再交给框架反序列化，系数经常到 2.0～2.5。下面这段预算脚本会在部署前直接断言失败，避免把问题带到线上。

```python
from pathlib import Path
import json

idx = json.loads(Path("model.safetensors.index.json").read_text())
shards = sorted({p for p in idx["weight_map"].values()})
sizes = {p: Path(p).stat().st_size / 2**30 for p in shards}
max_shard = max(sizes.values())

ranks = 2
runtime_base = 9.0
read_factor = 2.2
offload_gib = 58.0
rank_budget = runtime_base + max_shard * read_factor + offload_gib / ranks
node_total, node_headroom = 256.0, 24.0
assert rank_budget * ranks + node_headroom <= node_total, (rank_budget, ranks)
print(f"max_shard={max_shard:.2f} GiB, per_rank={rank_budget:.1f} GiB")
```

我给生产环境留的硬约束是：`rank_budget × ranks + 24GB` 必须小于节点物理内存，并且 `cgroup memory.max` 还要再留约 16GB 的抖动空间。以 256GB 节点、2 rank、offload 58GB 为例，剧本算下来每 rank 约 52GB，看似余量充足，并发读取时却会瞬间超过 90GB。

这也是为什么我们后来强制 rank 串行加载：不是权重放不下，而是并发峰值放不下。表 2 是 4 种策略在同一台机器上的实测结果。

| 方案 | 主机峰值 | 启动耗时 | 风险点 | 适用场景 |
|---|---|---|---|---|
| 所有 rank 并发整文件 read | 约 210 GB | 96 秒 | 瞬时副本叠加，易触发 OOM | 内存充足且只启动一次 |
| TP rank 串行加载 | 约 118 GB | 104 秒 | 启动变慢，需要进程间屏障 | 128～192 GB 主机 |
| 逐分片广播后释放 | 约 96 GB | 88 秒 | 实现复杂，读盘放大 | 大分片、超内存节点 |
| mmap 共享加按需缺页 | 约 112 GB | 73 秒 | 冷启动缺页抖动，页缓存占账 | 多实例同机、热启动 |

最终我们选了“TP rank 串行加载加 mmap 流式映射”。它在 104 秒完成启动，主机峰值 118GB，虽然比并发慢 8 秒，但连续 50 次冷启动没有一次 OOM。

## 三、mmap 与显式读取的取舍

### 3.1 mmap 的共享与回收

`safe_open` 底层用 mmap 映射文件，多个进程读同一个 inode 时可以共享物理页。好处是 page cache 只算一份，坏处是缺页中断发生在读取张量的那一刻，冷启动时每个 rank 都可能被缺页拖慢。

我们做过 20 次对比：第一次冷启动 96 秒，第二次热启动 51 秒；如果只统计 GPU 搬运算力，热启动的 IO 等待几乎为 0。这也解释了为什么开发机上“一直很快”，上线后却变慢，因为开发机早就热了。

page cache 会计入 cgroup 的 `memory.current`，所以它会抬高监控曲线，但一般不计入进程 RSS。真正的风险是容器内存限额贴着峰值设置，导致内核频繁 direct reclaim，加载线程被卡住，表现为日志长时间不推进。

### 3.2 显式读取的代价

`read()` 整片文件会先把字节读到用户态缓冲，再解析成张量，临时内存至少多一倍；如果这时又做 dtype 转换或转置，第三份副本也会冒出来。内存宽裕时它更快，因为一次大块 IO 顺序性好，冷盘优势明显。

我们也在支持 O_DIRECT 的 NVMe 上试过绕过页缓存。它对地址对齐要求高，而且每个张量单独直读会把 4.8GB 分片拆成很多小 IO，冷启动反而慢到 88 秒，最终只保留给离线批任务。

| 维度 | mmap 流式映射 | 显式 read 整文件 | O_DIRECT 直读 |
|---|---|---|---|
| 主机峰值 | 低，页缓存可共享 | 高，临时 bytes 翻倍 | 低，绕过页缓存 |
| 热启动耗时 | 51 秒 | 78 秒 | 93 秒 |
| 冷启动耗时 | 96 秒 | 89 秒 | 88 秒 |
| 多进程共享 | 同一 inode 可共享页 | 不可共享 | 不可共享 |
| 实现要求 | 简单，无需特权 | 简单 | 需对齐与直接 IO 支持 |

我的取舍是：在线服务默认用 mmap，热启动收益最大；当节点同时跑多个模型实例时，显式读取容易让缓存互相挤出，不如让 mmap 共享同一份页缓存。如果测试目标是验收冷启动，必须先清页缓存再跑，否则数字没有意义。

下面这段 `safe_open` 代码是我们最终用的单分片加载器。关键点是：不要在循环里保留原始张量引用，搬到 GPU 或 offload 池后立刻 `del`，每个分片结束统一同步并归还空闲 arena。

```python
import gc, ctypes, torch
from safetensors import safe_open

libc = ctypes.CDLL("libc.so.6")
GPU_STATE, OFFLOAD_POOL = {}, {}

def load_one_shard(path: str, device: str, offload_prefix: str = ""):
    with safe_open(path, framework="pt", device="cpu") as f:
        for key in f.keys():
            t = f.get_tensor(key)
            if offload_prefix and key.startswith(offload_prefix):
                OFFLOAD_POOL[key] = t.clone()
            else:
                GPU_STATE[key] = t.to(device)
            del t
    torch.cuda.synchronize(device)
    gc.collect()
    libc.malloc_trim(0)
```

注意 `OFFLOAD_POOL` 里放的是普通匿名内存，不是整层 `pin_memory`。pinned 页锁在物理内存里，系统无法换出，后面容量估算时要按 1.15～1.2 倍计算。

## 四、两阶段加载与释放顺序

### 4.1 先加载后释放

加载顺序建议分成两阶段。第一阶段只处理要上 GPU 的权重，一个 shard 读完、搬完、释放后再进入下一个 shard；第二阶段再构建 CPU offload 池，避免 GPU 拷贝与 offload 拷贝同时出现两份峰值。

如果框架只暴露 `--cpu-offload-gb`，我们就在自定义 loader 里按层划分：前 48 层放 GPU，后 32 层放 CPU。我们统计过，每层约 1.8GB，32 层正好 57.6GB，与 `--cpu-offload-gb 58` 基本吻合。

### 4.2 释放顺序与触发点

很多人写了 `del tensor` 但 RSS 不降，是因为还有两个引用：一个是循环变量，另一个是 safetensors 的临时缓冲。正确顺序是删业务引用、`torch.cuda.empty_cache()`、`gc.collect()`，最后调用 `malloc_trim(0)` 把 glibc 的空闲 arena 还给系统。

触发点放在每个 shard 结束后即可，不必每个张量都做，否则 1000 多个张量会拖慢启动。每 4 个 shard 再强制打印一次 RSS 和 cgroup 峰值，方便定位是哪一片导致抬头。

```text
t=0s    load_model start        RSS=6.2G   page_cache=0G    GPU=0G
t=11s   rank0 shard-01 loaded   RSS=41.8G  page_cache=4.6G  GPU=18.1G
t=26s   rank0 shard-04 done     RSS=79.5G  page_cache=18.2G GPU=71.3G
t=44s   rank1 shard-04 done     RSS=112.4G page_cache=20.1G GPU=72.0G
t=58s   offload pool built      RSS=171.0G page_cache=20.3G GPU=73.6G
t=73s   kv cache ready          RSS=118.6G page_cache=21.0G GPU=84.2G
```

这段日志是一次成功冷启动的读数。可以看到在 44 秒两个 rank 都完成加载后，RSS 达到 112GB；58 秒构建 offload 池时冲到 171GB；进入 KV Cache 初始化后，临时张量释放，RSS 回落到 118GB。

最危险的窗口就是 50～60 秒，恰好对应 offload 池从 0 涨到目标值。这时候不要让服务对外就绪，否则第一批请求的 KV Cache 分配会和 offload 争内存，直接触发驱逐。

我们用 `readinessProbe` 把外部流量挡在模型完全初始化之后，同时对 `cgroup_peak_gib` 设阈值告警：一旦超过 185GB，即使本次启动成功，也记录一条容量风险事件。

## 五、CPU offload 容量与吞吐

### 5.1 层数与容量换算

offload 容量不能按文件字节简单除以 rank 数。BF16 张量每个元素占 2 字节，但每个 rank 只需要持有自己那一份切分；以 TP=2 为例，单 rank 的 GPU 加 CPU 权重量约 72GB，其中约 29GB 放 GPU，剩下的 58GB 才进主机池，还要包含缓冲与对齐开销。

我们的估算方法是：先用实际层数乘以单层大小，再乘以 1.15 的对齐与安全系数，最后加上 4GB 池元数据。比如单层 1.8GB、32 层，理论 57.6GB，预算按 70GB 计，实际峰值 171GB 的 RSS 验证了这个余量是必要的。

如果节点只有 128GB 内存，就不要硬上 BF16。我们对比过 W4A16 量化到 4bit 后，权重降到约 36GB，两张 48GB 卡可以全放 GPU，单路吞吐反而升到 46 token/s。精度回归需要业务侧评估，但内存问题会直接消失。

### 5.2 吞吐与并发取舍

offload 的代价是每生成一个 token 都要把命中的层搬到 GPU。PCIe 4.0 x16 实测有效带宽约 22GB/s，按 32 层、每层 1.8GB 估算，单 token 光传输就接近 2.6 秒，所以实际框架会按层预取和缓存，真实吞吐落在 20～24 token/s。

| offload 比例 | 主机内存增量 | GPU 显存余量 | 单路 decode 吞吐 | 结论 |
|---|---|---|---|---|
| 0%（W4A16 量化） | 0 GB | 约 12 GB | 46 token/s | 首选，需重评精度 |
| 40%（约 32 层） | 58 GB | 约 30 GB | 24 token/s | 低并发可用 |
| 60%（约 48 层） | 87 GB | 约 38 GB | 13 token/s | 仅限离线任务 |
| 75%（约 60 层） | 109 GB | 约 44 GB | 7 token/s | 不建议在线服务 |

从表里能看出，offload 比例超过 60% 后吞吐断崖式下降。我们的线上策略是：优先量化，其次控制并发，最后才考虑 offload；如果必须使用，就把 `max_num_seqs` 压到 16 以下，并把队列交给上游限流。

部署参数可以直接用下面这份清单落到 YAML。注意 `--gpu-memory-utilization=0.88` 不是越大越好，留出约 12% 显存给碎片和临时缓冲，能在长上下文压测时少很多莫名其妙的 CUDA OOM。

```yaml
# deploy/llm-infer.yaml（只保留与加载峰值相关的片段）
apiVersion: apps/v1
kind: Deployment
metadata:
  name: qwen72b-tp2
spec:
  replicas: 1
  template:
    spec:
      containers:
        - name: vllm
          image: vllm/vllm-openai:v0.6.6
          args:
            - "--model=/models/Qwen2.5-72B-Instruct"
            - "--tensor-parallel-size=2"
            - "--cpu-offload-gb=58"
            - "--gpu-memory-utilization=0.88"
            - "--max-model-len=8192"
            - "--max-num-seqs=16"
            - "--swap-space=8"
          resources:
            requests: { memory: "192Gi", cpu: "24" }
            limits: { memory: "224Gi", cpu: "32" }
      terminationGracePeriodSeconds: 60
```

这里 `--swap-space=8` 只影响 KV Cache 的溢出空间，不代表可以拿磁盘当权重 offload。权重加载路径和 KV Cache 路径要分开算，否则内存模型会失控。

## 六、启动期资源限额与编排

### 6.1 cgroup 限额怎么设

Kubernetes 里最常见的事故是 `resources.limits.memory` 按稳态 RSS 设置，比如 140GB，启动峰值 171GB 时直接被内核杀掉。我们现在的公式是：限额等于实测峰值乘以 1.15，再加页缓存预算，并在节点侧预留至少 32GB 给 kubelet 和日志。

对 256GB 节点，最终配置是 requests 192Gi、limits 224Gi，同时通过 `memory.high` 设到 200Gi 做软限流。软限流会在接近阈值时提前触发回收，而不是等硬限额到了才 OOM；实际观察中它会把加载耗时拉长 5～8 秒，但不会杀进程。

如果同一台机器跑两个推理实例，不要简单把每份预算除以 2。两个实例同时冷启动会叠加页缓存和 offload 池，我们的做法是加启动锁：只有拿到 `/tmp/llm-load.lock` 的实例才能加载，另一个等 120 秒后再开始。

### 6.2 启动探针与观测

`startupProbe` 必须覆盖完整启动时间。我们的冷启动最长 104 秒，所以配 `initialDelaySeconds: 10`、`periodSeconds: 5`、`failureThreshold: 40`，也就是给 200 秒窗口；`livenessProbe` 从 180 秒后开始，避免加载期间被误杀。

观测三件套分别是容器 RSS、cgroup 的 `memory.current` 与 `memory.stat` 中的 `file`、GPU 显存。只看 RSS 会漏掉 page cache，只看 `memory.current` 又分不清可回收与不可回收，三者放在同一张时序图上才能快速定位。

下面这些环境变量会直接影响 glibc 和 CUDA 的常驻内存。其中 `MALLOC_ARENA_MAX=2` 对多线程加载特别有效，能减少 arena 碎片；`CUDA_MODULE_LOADING=LAZY` 可以推迟一部分 CUDA 模块初始化，让峰值更平滑。

```dockerfile
FROM vllm/vllm-openai:v0.6.6
ENV PYTHONUNBUFFERED=1 \
    PYTHONMALLOC=malloc \
    MALLOC_ARENA_MAX=2 \
    OMP_NUM_THREADS=4 \
    CUDA_MODULE_LOADING=LAZY \
    VLLM_WORKER_MULTIPROC_METHOD=spawn
COPY scripts/warmup_shards.py /opt/app/warmup_shards.py
RUN mkdir -p /models && chmod 755 /opt/app/warmup_shards.py
ENTRYPOINT ["python3", "/opt/app/entrypoint.py"]
```

启动监控脚本会在每个实例启动时自动拉起，把 RSS、cgroup 和显存按 2 秒采样写到本地文件。我们让它在容器启动命令外层运行，加载完成后再由主进程发信号退出，避免监控常驻影响稳态内存。

```bash
#!/usr/bin/env bash
set -euo pipefail
OUT=output/load-$(date +%Y%m%d-%H%M%S).log
echo "ts,rss_kb,cgroup_current,page_cache_kb,gpu_mem_mb" > "$OUT"
while true; do
  ts=$(date +%H:%M:%S)
  rss=$(awk '/VmRSS/{print $2}' /proc/1/status 2>/dev/null || echo 0)
  cg=$(cat /sys/fs/cgroup/memory.current 2>/dev/null || echo 0)
  cache=$(awk '/^file /{print $2}' /sys/fs/cgroup/memory.stat 2>/dev/null || echo 0)
  gpu=$(nvidia-smi --query-gpu=memory.used --format=csv,noheader,nounits | paste -sd+ | bc)
  echo "$ts,$rss,$cg,$cache,$gpu" >> "$OUT"
  sleep 2
done &
MON_PID=$!
trap 'kill $MON_PID 2>/dev/null || true' EXIT
"$@"
```

每次加载结束后，我们把峰值写入 `load_runs` 表，按策略和冷热启动聚合 P95。这样每次调整分片参数或镜像版本，都能用数据判断是优化还是退化。

```sql
-- 将每次冷启动的峰值写入 load_runs，按策略对比 P95 主机峰值
WITH ranked AS (
  SELECT strategy, cold_start, peak_rss_gib,
         PERCENTILE_CONT(0.95) OVER (
           PARTITION BY strategy, cold_start
         ) AS p95_rss
  FROM load_runs
  WHERE model = 'Qwen2.5-72B-Instruct'
    AND started_at >= CURRENT_DATE - INTERVAL '14 days'
)
SELECT strategy,
       COUNT(*) AS runs,
       ROUND(AVG(peak_rss_gib), 1) AS avg_rss_gib,
       ROUND(MAX(p95_rss), 1) AS p95_rss_gib
FROM ranked
GROUP BY strategy
ORDER BY p95_rss_gib;
```

我特别建议把 `cold_start` 做成显式字段。很多团队只测热启动，结果上线当天遇到冷机器就翻车；把冷热拆开后，P95 的差距会立刻暴露出来。

## 七、六个高频坑与规避方案

下面六个坑是我们从 200 多次启动失败里筛出来的，几乎覆盖了九成启动 OOM。它们共同点是：单看每一步都合理，叠到同一条时间线上就超了。

| 坑 | 典型现象 | 根因 | 规避 |
|---|---|---|---|
| 用 read 加整片反序列化读权重 | 启动几分钟后 RSS 翻倍 | 临时 bytes 与张量副本叠加 | 用 safe_open 逐张量映射 |
| 所有 rank 并行加载 | cgroup OOM 杀掉主进程 | 多份峰值同时出现 | 加启动屏障，rank 串行 |
| 加载后未释放 CPU 张量 | RSS 长期停在峰值 | 引用残留，glibc 不还内存 | del、gc 与 malloc_trim |
| offload 内存按裸权重量算 | 启动后期随机 OOM | pinned 内存不可回收且含对齐开销 | 预留 20% 余量并分池计量 |
| K8s 限额贴着峰值设置 | 缺页时反复 direct reclaim | 页缓存与匿名内存挤在硬限额 | limit 留 32GB，memory.high 先限流 |
| 用热页缓存测容量 | 上线冷启动才爆内存 | 热启动掩盖冷读峰值 | 每次验收都清理页缓存 |

展开说两个最容易误判的。第一是“加载后未释放 CPU 张量”，它不会立刻 OOM，而是让 RSS 长期停在峰值，后续一点缓存增长就会把容器顶死；第二是“K8s 限额贴着峰值设”，内核在缺页和回收之间反复抖动，表现为加载慢而不是直接报错。

还有一个隐蔽情况：容器重启后旧进程的共享内存没有释放，`/dev/shm` 和页缓存仍然占着 cgroup 额度。我们因此把共享内存卷上限显式设成 8Gi，并在启动前检查残留进程与临时目录。

如果只能记住一条，我选“所有 rank 并行加载”：它是我们所有失败案例里出现频率最高的根因。把并发改成串行，哪怕启动慢几秒，换来的是可预测的内存曲线。

## 八、上线前检查清单与验收

上线前不要只看“能起来”，要按下面的清单逐项打勾，并且至少做一次真正的冷启动：清页缓存、空 offload 池、冷 GPU 上下文。

- [ ] 分片清单完整，最大 shard 已记录，权重哈希与发布版本一致
- [ ] 单 rank 预算按最大分片乘 2.2、加 offload 分摊、加 9GB 基线计算并通过断言
- [ ] 所有 TP rank 串行加载，加载期有文件锁或屏障，避免同时抢内存
- [ ] 每个 shard 结束执行引用释放、`gc.collect()` 与 `malloc_trim(0)`
- [ ] offload 容量按 1.15 倍预算，且确认使用普通内存或已计入 pinned 开销
- [ ] K8s `memory.limits` 至少为实测峰值乘 1.15，并启用 `memory.high` 软限流
- [ ] `startupProbe` 覆盖完整冷启动耗时，加载期间不接收外部流量
- [ ] 冷启动和热启动各跑 10 次，P95 峰值、启动耗时、吞吐全部录入看板
- [ ] 压测期间观察 direct reclaim、OOM kill 计数与 GPU 显存碎片

最后说一句我的体会：模型加载内存峰值不是“权重多大”这一道算术题，而是“同一时刻有几份副本、哪些内存可以被内核回收、容器允许你抖多少”的系统题。

把分片加载做细、把释放顺序做对、把 offload 池预算做实，2 张 48GB 卡跑 72B 并不是玄学。我们最终的服务在 256GB 节点上稳定运行了 3 个月，冷启动峰值 176.8GB，没有出现过一次加载期 OOM。

参数会随着框架版本变化，但“先预算、再加载、及时释放、留足余量”这四步不会过时。首周运行记录也能佐证：连续 50 次重启，其中 12 次是清过页缓存的冷启动，P95 启动耗时 101 秒，P95 主机峰值 181.4GB，低于 224Gi 限额约 42GB 余量，期间接口 P99 稳定在 2.8 秒。

这些数字不是某一个参数单独带来的，而是加载串行化、内存归还与资源限额一起生效的结果。
