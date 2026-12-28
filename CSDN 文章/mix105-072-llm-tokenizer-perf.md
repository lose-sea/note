# 大模型服务 Tokenizer 瓶颈排查实战：多核并发与预处理卸载

> 晚上九点压测，16 核机器上的单卡推理服务 GPU 利用率只有 34%，但请求队列的 TTFT P99 已经飙到了 2.84 秒。  
> 起初大家都怀疑是 KV Cache 碎片或注意力算子退化，直到 `py-spy` 抓出火焰图，才发现三分之一的时间全耗在 CPU 进程的 `encode_batch` 上。  
> 这篇复盘记录了我如何把分词环节从 GIL 泥潭里拖出来，用多进程隔离、预处理卸载和前缀缓存把整体吞吐翻了近三倍。

我们部署的是一个面向企业知识库与代码排障的 32B 级对话模型服务。上线初期小流量测试一切顺滑，配置 4 个 Uvicorn Worker、1 张 80GB 显存加速卡，单路生成看起来非常快。

真正接进线上工单系统后，用户发来的往往不是两句话的短提问，而是附带 20KB 日志、16k Token 的故障堆栈或整块 SQL 片段。流量一上到每秒 45 次请求，整体吞吐直接腰斩，监控面板上最扎眼的反常现象是：GPU 在等活干，CPU 却全员满载。

## 一、GPU 空闲却卡在分词队列

### 1.1 故障现场复盘

我先从网关入口拉取了 10 分钟的请求 Trace。平均输入长度 3,400 Token，P95 达到 9,800 Token，最长的几段混合中文与代码日志接近 22k Token。

在 64 并发压测场景下，网关侧的排队耗时中位数只有 25ms，但进入推理服务后的前置 Tokenizer 阶段就吃掉了 1.18 秒。奇怪的是，明明宿主机有 16 个逻辑核，`top` 里 CPU 总利用率却卡在 260% 左右，根本跑不上去。

把单条 32KB 的中文混排日志丢进 Python 侧看时间，单次分词耗时 410ms。而在 4 个异步 Worker 里，HuggingFace Tokenizer 的纯 Python 封装加上 Jinja2 对话模板渲染，几乎全程霸占着全局解释器锁 GIL。

### 1.2 瓶颈拆解路径

为了把问题定位到具体环节而不靠猜，我把一次完整推理请求拆成了五段独立计时：HTTP 解析、对话模板渲染、分词编码、Prefill 计算、Decode 输出。

对比发现，Prefill 环节的 GPU 耗时稳定在 210ms，而 CPU 侧模板渲染加编码合计高达 940ms，并且 4 个 Worker 线程之间争抢 GIL 导致上下文切换开销巨大。每次切换到另一个 Worker，都要多等几十毫秒才能拿到执行权。

```mermaid
flowchart LR
    A["HTTP入口 64并发"] --> B["网关预清洗"]
    B --> C{"进程池分词器"}
    C -->|"spawn 隔离 GIL"| D["Token ID + 位置掩码"]
    C -->|"超大文档"| E["滑窗分片卸载"]
    D --> F["共享内存交接"]
    E --> F
    F --> G["GPU Prefill"]
    G --> H["Decode输出"]
```

| 分词实现方案 | 单核吞吐 | 多核扩展性 | GIL 占用 | 128k 内存峰值 | 适用场景 |
| --- | --- | --- | --- | --- | --- |
| 纯 Python 词表实现 | 1.2 MB/s | 几乎无扩展 | 全程持有 | 380 MB | 教学或极简离线 |
| HF 慢速分词器 | 6.8 MB/s | 差 | 全程持有 | 420 MB | 历史模型兼容 |
| HF Rust 快速版 | 48 MB/s | 优秀 | 批量调用释放 | 190 MB | 主流开源大模型 |
| tiktoken Rust 版 | 64 MB/s | 优秀 | 单次调用释放 | 140 MB | OpenAI 兼容协议网关 |

从对比表就能看出来，哪怕同样用 Python 接口，底层是否提供 Rust 并行编码、是否在批量接口释放 GIL，性能差距能达到十倍以上。这一步选错，后面堆再多机器也只是在交冤枉税。

## 二、定位分词耗时的观测手段

### 2.1 火焰图与微基准拆解

排查线上卡顿最忌讳只盯着接口总耗时。我先在预发环境用 `py-spy` 对推理 Worker 采了 30 秒采样栈，再配合脱敏后的真实流量回放跑微基准测试。

火焰图上 `tokenizers::tokenizer::Tokenizer::encode_batch` 只占 18%，真正的大头是 `jinja2` 模板渲染和 Python 字符串预处理里的正则替换，合计占了 57%。这提醒我，所谓 Tokenizer 瓶颈，往往一半来自分词之前的人为开销。

还有一个隐藏的坑是日志和代码文本里的长连续空格与重复特殊符号。正则匹配在超长无空白字符串上会出现严重回溯，我们有几条 OOM 告警正是因为 Python 预处理正则触发了指数级回溯。

### 2.2 长度分布与长尾识别

我把压测流量按输入长度做了分桶统计，短对话（<512 Token）虽然占了请求数的 62%，但 CPU 消耗只占 21%；超过 8k Token 的长尾请求只占 7%，却吃掉了 58% 的分词耗时。

这意味着把平均值作为优化目标会完全误判方向。我们把长尾请求从实时同步池里拆出去，经过网关预切分再送入独立的大文档队列，短请求的 P99 立刻从 2.8 秒降到了 720ms。

下面这段基准脚本用来在真实语料上对比单条 `encode` 与 `encode_batch` 的吞吐和分位延迟，同时顺带测出模板渲染的占比，避免继续盲人摸象。

```python
# bench_tokenizer.py
import time, statistics
from tokenizers import Tokenizer

def bench(tok: Tokenizer, docs: list[str], batch_size: int = 16):
    lat_ms = []
    t0 = time.perf_counter()
    for i in range(0, len(docs), batch_size):
        chunk = docs[i:i + batch_size]
        s = time.perf_counter()
        tok.encode_batch(chunk)
        lat_ms.append((time.perf_counter() - s) * 1000)
    total_s = time.perf_counter() - t0
    total_tokens = sum(len(e.ids) for e in tok.encode_batch(docs[:64]))
    lat_ms.sort()
    p95 = lat_ms[int(len(lat_ms) * 0.95)]
    print(f"docs={len(docs)} tps={total_tokens/total_s:.0f} "
          f"p50={statistics.median(lat_ms):.1f}ms p95={p95:.1f}ms")
```

火焰图采集不要在生产主进程直接开高频率采样，我习惯在预发环境用固定并发压测，再用 `py-spy record` 抓取 30 秒，最后聚合出热点函数清单。

```bash
# 采样 30 秒并同步做流量回放
py-spy record -o /tmp/worker.svg -p 18420 --duration 30 --rate 120 &
SPY_PID=$!

# 用录制的脱敏请求集按 48 并发回放 60 秒
for round in $(seq 1 6); do
  curl -sS -X POST http://127.0.0.1:8080/v1/replay \
    -H "Content-Type: application/json" \
    -d '{"dataset":"trace_48c.jsonl","concurrency":48}' \
    -o /tmp/replay_${round}.json
done

wait $SPY_PID
echo "svg saved at /tmp/worker.svg"
```

## 三、Rust 分词器与 GIL 脱离

### 3.1 释放 GIL 与批处理

排查清楚后，第一步是把纯 Python 慢速调用替换为 HuggingFace `tokenizers` 的 Rust 后端，并强制开启 `encode_batch` 批量编码接口。在 Rust 绑定层里，批量编码会用 Rayon 在内部把任务分发到多个工作线程，并释放 Python GIL。

这里有个关键参数容易踩坑：如果你既开了多线程异步框架，又保留了 Rust Tokenizer 默认的全核并行，就会发生线程过载。16 核机器上 4 个进程各自拉起 16 条 Rayon 线程，瞬间冒出 64 条编译线程互相抢核。

我的做法是二选一：要么单进程开启 Rayon 多线程并把 `TOKENIZERS_PARALLELISM` 设为 `true`，要么外层用进程池并行、内层关闭 Rayon 并把 `TOKENIZERS_PARALLELISM` 设为 `false`。在多 GPU 共享 CPU 节点上，外层进程池配单线程 Rust 分词器更可控。

### 3.2 模板渲染前置降耗

除了编码本身，Chat Template 的渲染开销同样惊人。许多团队在每次请求里都会拼接完整系统提示词再交给分词器从头切一遍，这部分内容 90% 以上都是固定不变的。

我先把常用的系统提示词预分词成 Token ID 前缀缓存，请求到来时只对动态的用户消息做增量编码，最后做一次 ID 拼接。同时把 Jinja2 模板提前编译成原生 Python 函数，不再每次走字符串编译路径。

在连续 6 轮带工具定义的 Agent 对话里，固定前缀占比高达 78%，跳过重复分词后单请求耗时从 140ms 直接掉到了 26ms。

下面这段代码把模板编译、系统前缀缓存和增量编码合并成可复用函数，同时保留对多模态或特殊 Token 边界的校验。

```python
# fast_encode.py
from functools import lru_cache
from tokenizers import Tokenizer

_CACHE: dict[tuple[str, str], list[int]] = {}

def encode_chat_fast(tok: Tokenizer, tpl_key: str, sys_text: str, user_text: str) -> list[int]:
    key = (tpl_key, sys_text)
    prefix = _CACHE.get(key)
    if prefix is None:
        prefix = tok.encode(sys_text, add_special_tokens=True).ids
        _CACHE[key] = prefix
    body = f"\n\n<|user|>\n{user_text}<|assistant|>\n"
    return prefix + tok.encode(body, add_special_tokens=False).ids

@lru_cache(maxsize=256)
def load_tokenizer(path: str) -> Tokenizer:
    return Tokenizer.from_file(path)
```

为了方便回归对比，我们在压测脚本结束后固定输出一份结构化快照，记录不同并发下的吞吐、P99 和 CPU 核心占用，防止后续改配置时凭感觉回退。

```json
{
  "benchmark": "llm_tokenizer_v2",
  "host_cores": 16,
  "concurrency": 64,
  "dataset": "mixed_cjk_code_24k",
  "before": {"ttft_p99_ms": 2840, "gpu_util_pct": 34, "cpu_cores_used": 2.6, "rps": 18.4},
  "after": {"ttft_p99_ms": 392, "gpu_util_pct": 87, "cpu_cores_used": 5.1, "rps": 52.7},
  "notes": "process_pool=8, rayon_threads=1, prefix_cache_hit=61%"
}
```

## 四、多核并发与进程池隔离

### 4.1 进程池规模与核数

Python 多线程解决不了 CPU 密集的词法切分，尤其是当底层库在某些自定义规则或后处理阶段仍然抢占 GIL 时。要真正吃掉 16 核，必须把分词器放进独立的进程池，并且用 `spawn` 启动方式。

为什么不用 `fork`？我们在一次灰度里吃过亏：父进程已经初始化了 CUDA 上下文和 Rust 线程池，再 `fork` 子进程会导致锁状态复制异常，表现为偶发的 30 秒卡死。全部改成 `spawn` 后虽然启动多花 1.2 秒，但稳定性彻底恢复。

我们将 16 个逻辑核做了硬切分：8 个核分给 Tokenizer 进程池，每个进程绑定 1 条 Rayon 线程并绑定独立 CPU 亲和性；2 个核留给网关与 I/O 调度；剩余核用于模型推理进程的采样与暴露层开销，避免 CPU 抖动反噬 GPU 喂流。

### 4.2 背压队列与超时控制

分词变快之后，最怕的是洪峰把内存撑爆。我在进程池前面放了一个有界队列，容量上限 128，超过阈值时直接按请求优先级扩容或快速拒绝超长文档，而不是无限排队拖垮整个服务。

同时给单次分词设置硬超时 1.5 秒。一旦某个请求触发病态正则或异常长度卡住进程，主调度器会直接取消任务并返回可重试错误，避免单个脏输入拖死一整条 Worker 通道。

```yaml
# deploy/tokenizer-runtime.yaml
runtime:
  start_method: spawn
  pool_workers: 8
  queue_max_size: 128
  single_request_timeout_ms: 1500
  max_chars_per_doc: 96000
env:
  TOKENIZERS_PARALLELISM: "false"
  RAYON_NUM_THREADS: "1"
  OMP_NUM_THREADS: "1"
  MALLOC_ARENA_MAX: "2"
affinity:
  tokenizer_cpus: "0-7"
  io_sched_cpus: "8-9"
  infer_loop_cpus: "10-15"
```

| 并行方案 | 线程/进程模型 | 16核吞吐 | 分词P99 | 内存占用 | 稳定性评价 |
| --- | --- | --- | --- | --- | --- |
| 单进程 Rayon 并行 | 1进程12线程 | 210k tok/s | 95ms | 1.4 GB | 容易与其他服务争核 |
| Uvicorn 多线程调用 | 4线程共享GIL | 68k tok/s | 620ms | 0.9 GB | GIL 瓶颈明显 |
| spawn 进程池+单线程 | 8进程各1线程 | 390k tok/s | 28ms | 2.2 GB | 隔离好、最推荐 |
| 独立 Rust 微服务 | 跨机 FFI/RPC | 410k tok/s | 35ms | 0.6 GB | 引入网络序列化开销 |

## 五、预处理卸载与异步流水线

### 5.1 网关侧轻量预切分

真正吃掉 CPU 的另一个大头，是网关与模型服务之间重复做的文本清洗、HTML 去标签和超长日志截断。以前每个请求进到推理 Worker 后才做这些活，结果连分词线程都被挤占了。

现在我把无损或规则明确的预处理全部前移到网关侧：去掉控制字符、把无意义的连续空行压成双换行、剔除超过 64KB 的重复堆栈片段。网关只做轻量字节统计，用经验比例快速估算 Token 上界。

经验值上，中文技术文档约 1.15 字符/Token，英文代码约 3.1 字符/Token，混排 JSON 约 2.1 字符/Token。网关按这个比例做快速准入控制，超出上下文窗口 95% 的文档直接转入分片队列，不浪费一次完整编码。

### 5.2 GPU 侧零等待交接

分词完成后，如何把 Token ID 交给 GPU 推理进程，同样影响延迟。早期我们用 Python `multiprocessing.Queue` 传整数列表，单条 18k Token 的列表序列化加反序列化就要白白浪费 55ms，还会产生大量临时对象引发 GC 停顿。

后来改成预分配共享内存环形缓冲区，分词进程把 `int32` 数组直接写进固定偏移，只把长度和偏移元信息通过 Pipe 传过去，推理进程零拷贝读取成 GPU 可见张量，交接开销直接压到 1.8ms 以内。

配合双缓冲流水线，GPU 正在做第 N 个请求的 Prefill 时，Tokenizer 进程池已经并行切好了第 N+1 个请求，CPU 与 GPU 的串行等待被彻底拆开。

```python
# shm_handoff.py
import array, struct
from multiprocessing import shared_memory

SLOT = 256 * 1024  # 单槽 64k int32

def write_tokens(name: str, slot: int, ids: list[int]) -> bytes:
    shm = shared_memory.SharedMemory(name=name)
    raw = array.array("i", ids).tobytes()
    if len(raw) > SLOT:
        raise ValueError("slot overflow")
    off = slot * SLOT
    shm.buf[off:off + len(raw)] = raw
    shm.close()
    return struct.pack("<II", slot, len(ids))

def read_tokens(name: str, hdr: bytes) -> array.array:
    slot, n = struct.unpack("<II", hdr)
    shm = shared_memory.SharedMemory(name=name)
    out = array.array("i")
    off = slot * SLOT
    out.frombytes(bytes(shm.buf[off:off + n * 4]))
    shm.close()
    return out
```

为了验证卸载策略是否真的命中长尾，我们在日志表里记录每个请求的预处理耗时、编码耗时、交接耗时和总 TTFT，再按输入字节区间聚合排查异常。

```sql
-- 统计不同长度区间的分词阶段耗时与 TTFT 相关性
SELECT
  CASE
    WHEN input_bytes < 4096 THEN '0_4k'
    WHEN input_bytes < 16384 THEN '4k_16k'
    WHEN input_bytes < 49152 THEN '16k_48k'
    ELSE '48k_plus'
  END AS size_bucket,
  COUNT(*) AS req_cnt,
  ROUND(AVG(encode_ms), 1) AS avg_encode_ms,
  ROUND(PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY encode_ms), 1) AS p95_encode_ms,
  ROUND(AVG(handoff_ms), 2) AS avg_handoff_ms,
  ROUND(AVG(ttft_ms), 1) AS avg_ttft_ms
FROM inference_trace
WHERE ts >= NOW() - INTERVAL '1 hour'
GROUP BY 1
ORDER BY 2;
```

## 六、前缀缓存与长文本分块策略

### 6.1 前缀树缓存复用

企业客服和代码排障场景有一个共同特征：大量请求共享同一套 System Prompt、RAG 指令和少样本示例。如果每次都从零切分，纯属重复劳动。

我们设计了一个两层缓存：最上层是按 `(model_id, template_hash, system_text_hash)` 索引的精确前缀缓存，命中率稳定在 61%；下一层是单条用户文本的 LRU 缓存，容量 512 条，覆盖常见的重试和页面刷新场景。

缓存键必须把模板版本号和特殊 Token 策略一起哈希进去。我们曾因为忘记带模板版本号，灰度切换新模板后旧 Token ID 混进新请求，导致模型输出风格突然错乱，排查了两个小时才定位到缓存脏读。

### 6.2 超长文本分片策略

面对 128k 级别的超长文档，单进程调用分词的延迟并不是线性增长的，分词器内部哈希表扩容和长序列内存分配会带来明显次方级抖动。实测 128k 中文文档单次调用 P99 要 1.9 秒。

我们把它切成每片 4096 Token、相邻重叠 256 Token 的滑窗分片，同时并发送给 4 个分词进程，最后再拼回统一长度。实测单文档分词耗时从 1.9 秒降到 520ms，内存峰值也从 1.6GB 回落到 380MB。

| 文本类型 | 平均字节/Token | 单核编码速率 | P99 内存峰值 | 主要特征与风险 |
| --- | --- | --- | --- | --- |
| 英文技术文档 | 3.9 | 52 MB/s | 160 MB | 切分最稳定、停顿少 |
| 中文混排文章 | 1.18 | 24 MB/s | 210 MB | 多字节字符占比高 |
| 连续 JSON 日志 | 2.1 | 31 MB/s | 340 MB | 长无空格串易触发大临时块 |
| 代码与堆栈 | 2.6 | 40 MB/s | 240 MB | 特殊符号多、正则预处理风险高 |

## 七、压测验证与生产参数定版

### 7.1 基准测试口径统一

压测口径如果不统一，优化后的数字很容易注水。我规定所有对比数据必须在关闭热缓存的前提下跑三轮取中位数，并同时汇报吞吐、TTFT P50/P99、GPU 利用率和 CPU 物理核占用。

流量集固定采用录制的 2400 条真实脱敏请求，严格保持长尾分布，避免只拿短对话刷指标。

### 7.2 回归指标与告警阈值

完成进程池隔离、Rust 批量编码、模板前缀缓存与预处理卸载之后，同样 64 并发下的压测结果发生了质变。核心指标对比如下。

| 指标项 | 优化前 | 优化后 | 变化幅度 | 验收结论 |
| --- | --- | --- | --- | --- |
| 整体吞吐 RPS | 18.4 | 52.7 | +186% | 超额达标 |
| TTFT P50 | 640ms | 185ms | -71% | 达标 |
| TTFT P99 | 2,840ms | 392ms | -86% | 达标 |
| GPU 平均利用率 | 34% | 87% | +53pp | 达标 |
| 16核 CPU 使用峰值 | 不均衡 2.6 核 | 平稳 5.1 核 | 更可控 | 达标 |

上线后的监控告警同样重新设了阈值。分词池队列积压一旦超过 32 持续 15 秒，或者编码阶段 P95 连续 1 分钟超过 45ms，就自动触发弹性扩容并在面板上标红，把问题拦在用户感知之前。

| 监控指标 | 正常基线 | 告警阈值 | 紧急阈值 | 处置动作 |
| --- | --- | --- | --- | --- |
| 进程池队列深度 | < 8 | > 32 | > 64 | 拒绝超长批或扩容 |
| 编码 P95 耗时 | 12ms | 45ms | 90ms | 检查脏文本与核争抢 |
| 单请求编码超时数 | 0/5min | > 2 | > 10 | 隔离病态样本 |
| 共享内存槽位占用 | < 30% | > 70% | > 85% | 检查下游反压 |

```dockerfile
# docker/inference-tokenizer.Dockerfile
FROM python:3.12-slim-bookworm AS base
ENV PYTHONUNBUFFERED=1 \
    TOKENIZERS_PARALLELISM=false \
    RAYON_NUM_THREADS=1 \
    OMP_NUM_THREADS=1
RUN apt-get update && apt-get install -y --no-install-recommends \
    libgomp1 && rm -rf /var/lib/apt/lists/*
WORKDIR /srv
COPY requirements-runtime.txt .
RUN pip install --no-cache-dir -r requirements-runtime.txt
COPY tokenizer_pool ./tokenizer_pool
COPY configs ./configs
HEALTHCHECK --interval=15s --timeout=3s \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/readyz')"
CMD ["python", "-m", "tokenizer_pool.server", "--workers", "8"]
```

## 八、六个高频坑与上线检查清单

### 8.1 六个高频坑避雷

Tokenizer 优化听起来只是换个库、开个多核，实际落地时真正让人半夜救火的往往是一些隐形的配置与边界问题。

| 高频坑 | 典型现象 | 触发原因 | 规避手段 |
| --- | --- | --- | --- |
| 进程池与 Rayon 双开 | 吞吐反降、CPU 飙满 | 多进程各自拉起全核线程 | 定死 `RAYON_NUM_THREADS=1` |
| 使用 `fork` 初始化子进程 | 偶发 30 秒卡死 | 复制 CUDA/Rust 内部锁 | 进程池必须用 `spawn` |
| 模板渲染未预编译 | CPU 火焰图占比畸高 | 每请求临时编译 Jinja2 | 启动时预编译并缓存前缀 |
| 网关未做字节准入 | 巨型文档挤爆队列 | 无上限放行 128k 请求 | 按字符比预估上界并分流 |
| 缓存键漏模板版本 | 切模板后输出错乱 | 旧 Token ID 脏命中 | 哈希键包含模板与词表版本 |
| 长无空格串触发正则 | 单请求卡死或 OOM | Python 正则回溯爆炸 | 预处理限制正则与长度上限 |

### 8.2 上线前检查清单

这套方案在集群跑了三个多月、累计处理 4,200 万次调用后保持着 TTFT P99 低于 420ms 的稳定水位。后续新服务上线时，我都会按下面这份清单逐项核对。

压测前还有几个容易被忽略的环境细节：提前把分词模型文件与词表预热进操作系统页缓存，并关闭不必要的字节码写入与调试日志，否则冷启动阶段的首批请求很容易把 P99 拉到两秒以上。

灰度切换进程池配置时，我不会一次性全量放开，而是先按 10% 实例导入真实流量观察半小时，重点盯住长尾请求的编码耗时和队列积压，确认平稳后再逐步扩到全量。

每次调整分词参数或升级模型词表，我都会把当前版本的吞吐、内存占用与 P99 曲线归档到基线快照里，方便下一轮优化快速回溯对比，避免出现“指标变好但隐藏回退”的假象。这套习惯看似繁琐，却能在半夜救火时省下大量排查成本。

- [ ] Tokenizer 已切换至 Rust 批量编码或 C++ 绑定，且具备 `encode_batch` 批处理能力。
- [ ] 已明确 GIL 策略：若使用进程池隔离，`TOKENIZERS_PARALLELISM=false` 且 `RAYON_NUM_THREADS=1`。
- [ ] 进程池使用 `spawn` 启动，严格完成 CPU 亲和性切分与单请求硬超时保护。
- [ ] 固定系统提示词与对话模板已做前缀缓存与预编译，缓存键包含模板版本哈希。
- [ ] 超长文档具备滑窗分片与网关字节估算准入，避免同步池被长尾拖死。
- [ ] Token ID 跨进程传递走共享内存零拷贝或等价低开销通道，并用真实长尾流量回放验证。

Tokenizer 从前端看着只是个不起眼的文本转数字步骤，但在大模型高并发服务里，它就是决定 CPU 与 GPU 能否齐步跑满的关键阀门。把多核并发做扎实、把预处理合理卸载，往往比急着换更贵的推理卡见效更快。
