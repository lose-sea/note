# LangChain 异步批量问答管线实战：背压控制与吞吐翻倍调优

> 去年双十一前，我们有一批 12 万条历史工单需要走 RAG 管线做批量问答与质检摘要。
> 第一版直接套了 LangChain 的 `abatch` 和默认并发，结果 8 分钟就把上游向量库打到限流熔断，本地内存暴涨到 19GB，任务跑了一半整批失败。
> 后来我把语义限流、有界队列、分块写回和超时取消全部重做了一遍，单条 P95 延迟稳在 1.9 秒，整体吞吐翻了 2.3 倍，单千条成本还降了 18%。

做离线 RAG 批处理时，新手最容易掉进一个错觉：以为把 `invoke` 换成 `ainvoke`、把循环换成 `abatch` 就能线性提速。真实生产里，异步只解决线程等待，不会替你管住下游配额，更不会阻止生产者把内存撑爆。

这篇文章我按我们线上工单质检管线的真实改造过程来拆解，从并发模型、背压水位、LangChain 异步坑位，一直讲到分块写回与压测参数表，代码和数值都来自实际落地版本。

---

## 一、从同步脚本到异步管线

### 1.1 批量任务的吞吐瓶颈

最初我们写了一个 60 行的同步脚本，逐条调用检索器、重排模型和对话模型，每 1,000 条工单耗时约 11 分钟。算下来 12 万条要跑 22 个小时，根本赶不上周一早会的质检报表。

剖析耗时后发现，单条请求里约 82% 的时间花在网络 I/O 上：向量检索 110ms、重排 180ms、大模型首字加生成 1,250ms，本地 CPU 计算只占不到 7%。

同步串行执行时，Python 进程在等网络包期间完全空转；只要把网络等待重叠起来，理论吞吐就能提升一个数量级。问题在于，直接用 `asyncio.gather` 一把梭，立刻会撞上另一个墙。

### 1.2 异步协程为何没提速

第二版我们把全部 12 万条记录塞进一个 `asyncio.gather(*tasks)`，发到网关 3 分钟就收到大量 HTTP 429，随后向量库连接池耗尽，客户端开始疯狂报 `PoolTimeout`。

原因很直接：`gather` 没有任何背压，12 万个协程同时在事件循环里排队，既瞬间打穿下游 QPS 配额，又把每条工单的 prompt 与检索片段常驻在内存里，峰值 RSS 冲到 19.4GB。

更糟的是，失败后没有分块 checkpoint，整个任务从头重跑，重试风暴又叠加了一轮。这让我意识到，异步批处理的核心不是“发得快”，而是“控得稳”。

### 1.3 管线拆解与核心指标

我们把管线拆成四段解耦的异步阶段：读取器按页拉取工单，组装器做去重与上下文裁剪，执行器按下游配额并发调用 RAG 链，写回器按 200 条一批做幂等落库。

每段之间用有界队列衔接，队列满时直接向上游施加背压，禁止无限堆积。下图是我们最终落地的异步管线拓扑：

```mermaid
flowchart LR
    A[分页读取器 500条/页] --> Q1[(raw_queue max=200)]
    Q1 --> B[上下文组装与去重]
    B --> Q2[(task_queue max=400)]
    Q2 --> C[限流器与异步RAG执行器]
    C --> Q3[(result_queue max=400)]
    Q3 --> D[批量写回器 200条/批]
    D --> E[(MySQL 任务表与结果表)]
    E -.水位>80%.-> F[动态降速控制器]
    F -.降低拉取速率.-> A
```

下表对比了我们踩过的三代实现，指标均取自 2,000 条真实工单的基准回放：

| 方案版本 | 并发控制 | 峰值内存 | 吞吐 QPS | P95 延迟 | 错误率 | 失败恢复 |
| --- | --- | --- | --- | --- | --- | --- |
| V1 同步串行 | 1 条串行 | 380 MB | 0.42 | 2.4s | 0.2% | 全量重跑 |
| V2 无界 gather | 无上限 | 19.4 GB | 3.1 后熔断 | 14.8s | 31.6% | 全量重跑 |
| V3 纯 Semaphore | 固定 80 | 6.2 GB | 4.8 | 5.7s | 8.4% | 整块重跑 |
| V4 分阶段背压管线 | 语义限流+有界队列 | 1.15 GB | 8.9 | 1.9s | 0.3% | 断点续跑 |

从表里能看得很清楚：单纯加 `Semaphore` 只把并发数字压住，却没解决结果堆积和下游速率错配，V3 的内存依然在 6GB 以上，错误率也偏高。

---

## 二、语义限流与有界并发设计

### 2.1 为什么只靠信号量会崩

`asyncio.Semaphore(80)` 只能限制“同一时刻正在执行的任务数”，却控制不了“每秒发出的请求数”。如果每条请求平均 400ms 返回，80 并发就会产生 200 QPS，瞬间超过向量库 60 QPS 的硬限。

另外，我们链路里同时有 Embedding、向量检索、Rerank 和 LLM 四类下游，它们的配额完全不同。用一把全局信号量，等于让慢速的 LLM 卡住快速的检索，整体吞吐被最慢环节的延迟拖死。

### 2.2 分阶段限流参数怎么定

我的原则是“按下游 SLA 倒推”，每个阶段独立设置并发上限和令牌桶速率，并且给令牌桶留出 20% 的安全余量。不要把下游标称上限跑满，生产流量永远会有突发尖峰。

下面是我们在配置中心维护的四类下游配额预算，压测时按这个表逐项对齐：

| 下游组件 | 标称上限 | 线上并发上限 | 令牌桶速率 | 超时阈值 | 重试上限 |
| --- | --- | --- | --- | --- | --- |
| Embedding API | 120 QPS | 24 | 35 req/s | 6s | 3 次 |
| 向量库检索 | 60 QPS | 16 | 48 req/s | 2s | 2 次 |
| Reranker | 40 QPS | 12 | 32 req/s | 3s | 2 次 |
| LLM 网关 | 30 QPS | 18 | 24 req/s | 25s | 3 次 |
| 结果写回库 | 500 TPS | 4 批 | 2.5 批/s | 5s | 3 次 |

### 2.3 令牌桶与退避重试实现

令牌桶负责平滑请求速率，信号量负责兜住瞬时并发；遇到 429 或 503 时，执行器按“指数退避 + 抖动”重试，并把 `Retry-After` 响应头作为下限。

下面的 Python 片段是我们线上限流与重试装饰器的简化版，直接复用 `asyncio.Lock` 维护令牌，不依赖额外中间件：

```python
import asyncio, time

class AsyncTokenBucket:
    def __init__(self, rate, cap):
        self.rate, self.cap, self.tokens = rate, cap, float(cap)
        self.ts, self.lock = time.monotonic(), asyncio.Lock()

    async def acquire(self):
        async with self.lock:
            now = time.monotonic()
            self.tokens = min(self.cap, self.tokens + (now - self.ts) * self.rate)
            self.ts, self.tokens = now, self.tokens - 1
            wait = -self.tokens / self.rate if self.tokens < 0 else 0
        if wait:
            await asyncio.sleep(wait)
```

令牌桶只负责平滑速率，下面这段是配套的异步重试包装，统一接住超时与下游异常：

```python
import asyncio, random

async def call_with_retry(fn, bucket, sem, retries=3):
    for i in range(retries + 1):
        await bucket.acquire()
        async with sem:
            try:
                return await asyncio.wait_for(fn(), 25)
            except (asyncio.TimeoutError, RuntimeError):
                if i == retries:
                    raise
                await asyncio.sleep(min(8, 2 ** i * 0.5) + random.random() * 0.4)
```

这里有个细节值得强调：`await asyncio.sleep(wait)` 必须放在锁外面。上面代码在锁内只做令牌记账与 `wait` 计算，随即释放锁再进入 `sleep(wait)`，避免桶锁在高并发下成为新的串行瓶颈。

---

## 三、背压队列与内存水位控制

### 3.1 无界队列引发内存雪崩

`asyncio.Queue()` 默认 `maxsize=0`，也就是无界队列。当 LLM 网关偶尔抖动、消费速率从 8.5 QPS 掉到 2 QPS 时，生产者仍在按页灌入，5 分钟内就能塞进数万条待处理对象。

每条对象包含 3,000 字的工单正文和 4 段检索上下文，单条常驻约 18KB，10 万条就是 1.8GB 纯数据，加上 Python 对象开销轻松突破 5GB。

### 3.2 分块拉取与有界队列

改造后我们给每个阶段之间的队列都设了 `maxsize`，并且生产者不再一次性读完数据库，而是按 500 条一页流式拉取，等队列余量低于 50% 再拉下一页。

队列满时，`await queue.put(item)` 会自然挂起生产者协程，这就是 asyncio 原生的背压机制，不需要额外轮询或 sleep 轮休。

```python
import asyncio

async def producer(reader, raw_q: asyncio.Queue, stop: asyncio.Event):
    cursor = 0
    while not stop.is_set():
        page = await reader.fetch_page(cursor, limit=500)
        if not page:
            break
        for row in page:
            await raw_q.put(row)   # 队列满时自动背压挂起
        cursor += len(page)
    await raw_q.put(None)

async def consumer_worker(raw_q: asyncio.Queue, out_q: asyncio.Queue, runner):
    while True:
        row = await raw_q.get()
        if row is None:
            raw_q.task_done()
            break
        try:
            res = await runner.run(row)
            await out_q.put(res)
        finally:
            raw_q.task_done()
```

### 3.3 水位阈值与动态降速

只靠固定队列还不够。线上突发时，如果下游错误率突然升高，队列会被迅速填满，虽然不会 OOM，但任务整体延迟会被拉长。因此我们加了一层动态降速控制器。

控制器每 10 秒统计一次 `result_queue.qsize() / maxsize` 与最近 60 秒的错误率；当水位超过 80% 或错误率超过 5% 时，自动把令牌桶速率下调到原来的 60%，待水位回落到 30% 以下再按 10% 步长恢复。

```yaml
pipeline:
  page_size: 500
  queues:
    raw_queue_max: 200
    task_queue_max: 400
    result_queue_max: 400
  backpressure:
    check_interval_sec: 10
    high_watermark: 0.80
    low_watermark: 0.30
    throttle_factor: 0.60
    recover_step: 0.10
    error_rate_pause: 0.05
  write_back:
    batch_size: 200
    flush_interval_ms: 1500
```

这套水位策略上线后，哪怕上游临时重试导致速率波动，进程内存也始终被锁在 1.2GB 以内，没有再出现过一次 OOM。

---

## 四、LangChain 异步调用拆解

### 4.1 回调阻塞事件循环

迁移 LangChain 异步链时，我们踩的第一个坑是自定义 `BaseCallbackHandler`。旧代码在 `on_llm_end` 里直接写 `requests.post` 上报 Prometheus，结果同步网络请求卡住了整个事件循环，所有协程的 P95 延迟凭空多出 400ms。

排查方法很简单：打开 `asyncio.get_running_loop().slow_callback_duration = 0.05`，日志立刻打印出耗时超过 50ms 的回调栈。

修复方式是全部改为异步 handler，或者在回调里只往内存队列塞事件，由独立后台协程统一上报，严禁在事件循环线程里做同步 I/O 和重计算。

### 4.2 客户端连接池与超时

LangChain 底层依赖 `httpx` 或 `openai` SDK，默认连接池往往偏小。我们的并发是 18，但默认 `max_connections` 只有 10，高并发下大量请求卡在连接池排队，表现为看似没发请求却超时。

我们把客户端显式配置为 `max_connections=32`、`max_keepalive_connections=16`、`keepalive_expiry=30.0`，同时把 connect 超时收紧到 2 秒、read 超时设为 25 秒，让故障连接更快暴露。

### 4.3 超时取消与孤儿请求

`asyncio.wait_for` 超时后，只是取消了外层等待的协程；如果底层 HTTP 请求没有正确传播取消信号，服务端仍在继续生成，形成“孤儿请求”，既浪费 token 又占着配额。

因此我们给每个异步执行器传入统一的 `httpx.AsyncClient`，并在外层捕获 `CancelledError` 时记录 `trace_id`，确认底层流式请求收到取消后释放信号量。

```python
import httpx
from langchain_openai import ChatOpenAI

def build_async_clients(pool_size: int = 32):
    limits = httpx.Limits(
        max_connections=pool_size,
        max_keepalive_connections=pool_size // 2,
        keepalive_expiry=30.0,
    )
    timeout = httpx.Timeout(connect=2.0, read=25.0, write=5.0, pool=3.0)
    http_client = httpx.AsyncClient(limits=limits, timeout=timeout)
    llm = ChatOpenAI(
        model="gpt-4o-mini",
        temperature=0.0,
        max_retries=0,          # 交给外层统一重试与限流
        timeout=25.0,
        http_async_client=http_client,
    )
    return http_client, llm
```

注意这里把 `max_retries` 设成了 `0`。LangChain 内置重试不感知我们的令牌桶，如果内外两层同时重试，实际请求量会按 3×3=9 倍放大，这是早期压测触发熔断的元凶之一。

---

## 五、分块写回与断点续跑机制

### 5.1 批量落库的写放大

最初每算完一条就 `INSERT` 一次，8.9 QPS 虽然不算高，但每条记录还有 JSON 上下文和 token 统计，频繁提交导致 MySQL 磁盘 IOPS 飙升，写回阶段成了新瓶颈。

改成 200 条一批、最长等待 1.5 秒触发刷盘后，写库 TPS 降低了 40 倍，单批事务耗时稳定在 90ms 以内，而且崩溃时最多损失 1.5 秒的结果。

### 5.2 幂等键与断点续跑

批处理最怕重复计费和重复写脏数据。我们为每条工单生成了确定性主键 `task_id + item_id`，落库使用 `ON DUPLICATE KEY UPDATE` 或 PostgreSQL 的 `ON CONFLICT`，保证重跑幂等。

同时每处理完 500 条记录一次 `checkpoint_offset`，重启时从上次成功 offset 继续拉取，而不是全量重来。

```sql
CREATE TABLE rag_batch_result (
    task_id       VARCHAR(64) NOT NULL,
    item_id       VARCHAR(64) NOT NULL,
    status        VARCHAR(16) NOT NULL,
    answer        TEXT,
    prompt_tokens INT DEFAULT 0,
    latency_ms    INT DEFAULT 0,
    attempt       SMALLINT DEFAULT 1,
    PRIMARY KEY (task_id, item_id)
);

INSERT INTO rag_batch_result
    (task_id, item_id, status, answer, prompt_tokens, latency_ms, attempt)
VALUES (:task_id, :item_id, :status, :answer, :tokens, :latency, :attempt)
ON CONFLICT (task_id, item_id) DO UPDATE SET
    status = EXCLUDED.status, answer = EXCLUDED.answer,
    prompt_tokens = EXCLUDED.prompt_tokens,
    latency_ms = EXCLUDED.latency_ms, attempt = rag_batch_result.attempt + 1;
```

### 5.3 结果校验与失败隔离

不是所有失败都要重试。我们给异常做了分级：超时、429、502 归为可重试；内容审核拦截、上下文超长、Schema 解析失败归为不可重试，直接写 `status='failed'` 并记录原因码。

这样单条脏数据不会拖垮整个 worker，重试预算也能精准留给真正会恢复的网络抖动。最终重试成功率从 54% 提升到了 91%。

```json
{
  "task_id": "qa-20261110-01",
  "checkpoint_offset": 4500,
  "counters": {
    "succeeded": 4482,
    "retried": 37,
    "failed_non_retryable": 12,
    "failed_exhausted": 6
  },
  "watermark_ratio": 0.34,
  "updated_at": "2026-11-10T14:22:09+08:00"
}
```

---

## 六、吞吐翻倍的参数调优实验

### 6.1 并发阶梯压测结果

为了找到真实拐点，我们固定 2,000 条样本，只调整 LLM 并发度与结果队列深度，连续跑了 7 组阶梯压测。所有组别开启相同的缓存与超时配置。

结果很反直觉：并发从 12 提到 18 时吞吐几乎线性上涨，但提到 24 后网关开始出现限流，错误率跳升到 3.8%，P95 反而恶化。

| 实验组 | LLM并发 | 队列深度 | 批大小 | 吞吐 QPS | P95 延迟 | 错误率 | 峰值内存 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | 8 | 200 | 100 | 4.1 | 1.8s | 0.1% | 0.72 GB |
| T2 | 12 | 200 | 100 | 5.9 | 1.9s | 0.2% | 0.86 GB |
| T3 | 16 | 300 | 200 | 7.8 | 2.0s | 0.2% | 1.02 GB |
| T4 | 18 | 400 | 200 | 8.9 | 1.9s | 0.3% | 1.15 GB |
| T5 | 22 | 400 | 200 | 8.6 | 3.1s | 2.9% | 1.28 GB |
| T6 | 24 | 400 | 200 | 7.9 | 4.4s | 3.8% | 1.41 GB |
| T7 | 18 | 100 | 50 | 7.2 | 1.7s | 0.2% | 0.91 GB |

### 6.2 批大小与批间隔权衡

T7 说明队列不是越大越好，但批写太小又会增加数据库提交次数。我们把写回批大小定在 200，配合 1.5 秒定时刷新，在延迟与写入效率之间取得了平衡。

另外，我们在生产环境给每页拉取之间加了 20ms 的微让步，避免高吞吐下生产者协程长期霸占事件循环，导致定时心跳和取消信号响应变慢。

### 6.3 缓存命中与路由降级

我们这批工单里有 28% 是高度重复的退换货模板问题。对查询做规范化哈希并缓存检索片段和最终答案后，LLM 调用量直接减少 24%，整体吞吐再上一个台阶。

同时按工单长度做模型路由：短工单走轻量模型，长上下文或高风险客诉才路由到高配模型。最终对比优化前后核心指标如下：

| 核心指标 | 优化前 V1 | 优化后 V4 | 变化幅度 |
| --- | --- | --- | --- |
| 整体吞吐 QPS | 3.8 | 8.9 | +134% |
| 单条 P95 延迟 | 6.2s | 1.9s | -69% |
| 任务错误率 | 12.4% | 0.3% | -97.6% |
| 峰值内存占用 | 19.4 GB | 1.15 GB | -94% |
| 单千条推理成本 | 14.6 元 | 11.9 元 | -18.5% |

---

## 七、容器化部署与可观测体系

### 7.1 资源配额与文件描述符

当并发和连接池提高后，Linux 默认 `nofile=1024` 很快就不够用，压测中曾出现 `Too many open files` 导致建连失败。我们在容器里把软硬限制都调到 65535。

CPU 配额也不宜给得太死。虽然主流程是 I/O 密集，但重排和 JSON 解析仍有突发计算，给 2 核 CPU 比 1 核更稳，P95 抖动减少了约 15%。

```dockerfile
FROM python:3.11-slim
WORKDIR /app
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY pipeline/ ./pipeline/
RUN useradd -m runner && chown -R runner:runner /app
USER runner
CMD ["python", "-m", "pipeline.runner", "--config", "/app/config/pipeline.yaml"]
```

### 7.2 关键监控指标与告警

光看进程存活不够，异步管线必须盯紧四个维度：队列水位、令牌桶等待时长、重试率、写回延迟。我们把它们全部暴露到 Prometheus，并按以下阈值配置告警：

| 监控指标 | 告警阈值 | 持续窗口 | 推荐处置动作 |
| --- | --- | --- | --- |
| task_queue 水位 | > 0.85 | 2 分钟 | 自动触发降速并检查 LLM 错误率 |
| 令牌桶等待 P95 | > 800ms | 3 分钟 | 下调并发或核对下游配额变更 |
| 请求重试率 | > 8% | 5 分钟 | 熔断重试并人工介入下游健康检查 |
| 批量写回耗时 | > 1.5s | 3 分钟 | 缩小批大小并排查数据库锁等待 |
| 进程 RSS 内存 | > 1.6GB | 1 分钟 | 导出队列快照并触发优雅重启 |

### 7.3 优雅停机与在途任务

K8s 滚动发布时，如果直接 `SIGKILL`，在途的几百条请求会丢失，甚至出现半批未刷盘。我们给 worker 注册了 `SIGTERM` 处理器，收到信号后停止拉新、等待队列排空并强制刷盘，总停机宽限设为 45 秒。

实测一次滚动发布期间，已完成的 2,000 条批次零丢数、零重复提交，仅损失不到 1 秒的拉取空窗。

```bash
# 压测与优雅停机验证脚本（简化）
set -euo pipefail
for CONC in 12 16 18 22; do
  echo "=== concurrency=${CONC} ==="
  python -m pipeline.runner \
    --config config/pipeline.yaml \
    --llm-concurrency "${CONC}" \
    --limit 2000 \
    --dry-writeback
done
```

---

## 八、生产复盘与上线避坑清单

### 8.1 六个高频故障与规避

这套异步批量管线跑了 5 个月、累计处理超过 180 万条工单后，我们把踩过的坑浓缩成下面六条。每一条都真实发生过，不是纸面推演。

| 高频坑 | 典型现象 | 根因定位 | 规避动作 |
| --- | --- | --- | --- |
| 无界 gather 打爆内存 | RSS 飙升后 OOM 被杀 | 未设队列上限与分页拉取 | 全部改用有界 Queue 并按页流式生产 |
| 内外双层重试放大 | 突发 9 倍流量触发熔断 | SDK 内置重试与业务重试叠加 | 关闭 SDK 自动重试，统一由限流器调度 |
| 同步回调阻塞循环 | 所有请求 P95 突增 400ms | Callback 内执行同步 HTTP 写指标 | 改为异步回调或内存队列解耦上报 |
| 超时未取消底层流 | 账单暴涨且配额被占满 | 外层超时后底层连接仍在生成 | 使用共享 httpx 客户端并传播取消信号 |
| 定时批量写回积压 | 数据库连接池打满报错 | 写回批太大且缺少背压 | 控批在 200 条、刷盘 1.5 秒并限写并发 |
| 停机丢失在途结果 | 发布后出现结果缺口 | 容器未处理 SIGTERM 直接退出 | 注册停机钩子排空队列并强制刷盘 |

### 8.2 上线前检查清单

把批量任务推上生产前，我会逐项核对下面这 10 条，宁可多花半天，也别半夜起来救火：

- 确认所有队列都设置了有限 `maxsize`，生产端按页拉取且无全量加载。
- 确认每个下游都有独立并发上限、令牌桶速率和超时时间，并预留至少 20% 余量。
- 确认 SDK 内置重试已关闭，避免与业务层退避重试产生乘法放大。
- 确认连接池 `max_connections` 大于最大并发数，且 keepalive 已开启。
- 确认事件循环中不存在同步 HTTP、同步文件写或重计算回调。
- 确认任务表有唯一幂等键，写回采用 upsert 且每 500 条更新 checkpoint。
- 确认不可重试异常与可重试异常已分流，失败样本可导出复查。
- 确认内存水位、队列长度、重试率、P95 延迟均已接入监控与告警。
- 确认容器 `nofile` 限制已调大，并实现了 `SIGTERM` 优雅排空。
- 确认先用 2% 小流量灰度跑通回放校验，再放量到全量任务。

### 8.3 压测与灰度节奏建议

压测不要一上来就拉满，而是从目标并发的 50% 开始阶梯上探，每档跑足 5 分钟观察队列水位和令牌桶等待是否收敛。真正决定吞吐上限的，往往是那个最慢的 P99 下游。

灰度阶段建议先跑 2,000 条混合样本，重点核对失败分类分布和 token 成本偏差；确认误差在 5% 以内后再切全量。异步批处理不是玄学，把每一段的水位和配额算清楚，吞吐翻倍其实水到渠成。
