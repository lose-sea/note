# LangChain 自定义回调处理器实战：指标采集与耗时埋点

> 上周深夜我们的客服问答系统突然大面积超时，网关侧报错率从 0.8% 飙到 17%。
> 线上只知道最终请求慢，却分不清是模型排队、工具调用还是检索拖垮了链路。
> 痛定思痛之后，我基于 LangChain 自定义回调处理器补全了全链路耗时埋点与指标采集。
> 本文复盘这套方案的完整设计、核心代码和踩过的真实故障。

## 一、线上超时暴露的回调痛点

那天凌晨两点，值班告警连续响了六次。用户端平均响应从 6.4 秒涨到 29 秒，网关日志里满屏都是 `UpstreamTimeout`。

我们最初的监控只覆盖了入口网关和外部大模型 HTTP 状态码，中间 LangChain 编排层几乎是个黑盒。只要模型没报 500，超时请求在监控里就像凭空蒸发了一样。

排查第一轮花了整整四十分钟，因为我们根本不知道慢在哪里。借助 LangChain 内置的 `set_verbose(True)` 打日志，结果反而更糟：流式输出场景每秒吐出上百行文本日志，磁盘 IO 飙升，把原本已经吃紧的响应时间又拉长了两秒。

更关键的是，内置 debug 日志只有时间戳碎片，没有统一 `request_id`，也没办法区分“模型首字延迟”和“全量生成耗时”。流式调用里总耗时 18 秒，但首字其实只用了 1.2 秒，用户体验和排查方向完全不同。

这次事故让我下定决心：必须用自定义 `BaseCallbackHandler` 在框架层统一埋点，同时严格约束采集开销，做到对主链路延迟影响小于 1%。

复盘时我们把范围缩小到一条业务线：高峰同时触发向量检索超时、模型侧 429 限流和工具接口重试，三层异常叠加，入口网关只留下一个笼统的 29 秒总耗时，根本看不出主次。

事后统计，那晚共有 4,380 次请求超时，其中 62% 卡在模型排队，21% 卡在检索，17% 卡在工具调用重试耗尽。没有分层埋点，这些比例只能靠猜，这也是我坚持在回调层而不是网关层做采集的直接原因。

我们也不是没想过直接接现成 APM。客服链路是多进程加协程混合部署，自动探针拿不到 LangChain 的 `run_id`、工具名和 token 事件，采集粒度对不上，最后还是决定自己写一个轻量回调处理器。

| 监控方案 | 采集粒度 | 流式首字耗时 | 对主链路影响 | 生产适用性 |
| --- | --- | --- | --- | --- |
| 网关访问日志 | 仅端到端总耗时 | 不支持 | 极低 | 无法定位中间环节 |
| `set_verbose` 调试 | 事件文本打印 | 混在日志里 | 高，TPS 降 35% | 仅限本地调试 |
| LangSmith 托管 | 全链路事件树 | 支持 | 中等，依赖网络 | 依赖外部链路 |
| 自定义 Callback | 阶段与事件级 | 支持 | 低，额外 <2ms | 推荐生产必配 |

## 二、回调事件与执行链路拆解

LangChain 的回调体系本质上是一套事件分发器。无论是 `ChatModel`、`Retriever`、`Tool` 还是 `RunnableLambda`，在执行前后都会通过 `run_manager` 向所有注册的处理器广播生命周期事件。

理解事件顺序是做好埋点的前提。很多同学以为 `on_llm_new_token` 之后只会有一次 `on_llm_end`，但一旦发生流式异常、人工取消或者重试，事件序列就会出现非对称闭合，导致计时器泄漏。

我们在生产用的是 langchain-core 0.3.x，`BaseCallbackHandler` 的所有方法默认都是空实现，按需覆盖即可。要注意 `on_chat_model_start` 与 `on_llm_start` 分别由对话模型和普通补全模型触发，漏掉前者会出现整条问答链路的模型指标为空的情况。

事件命名上，我和团队约定只用小写英文加下划线，与 LangChain 方法名一一对应，例如 `llm_start`、`llm_end`、`tool_error`。后续升级框架版本或新增事件类型时，看板查询和告警规则都不需要跟着改动。

下面是我们在生产环境观察到的完整调用链路，包含了检索、模型、工具链以及流式回调的主要节点：

```mermaid
flowchart TD
    A[on_chain_start] --> B[on_retriever_start]
    B --> C[on_retriever_end]
    C --> D[on_chat_model_start]
    D --> E[on_llm_new_token 多次]
    E --> F[on_llm_end]
    F --> G{是否需要工具}
    G -- 是 --> H[on_tool_start]
    H --> I[on_tool_end]
    I --> D
    G -- 否 --> J[on_chain_end]
    D -. 异常或取消 .-> K[on_llm_error / 手动兜底]
```

在这套事件流里，有三类信息必须纳入埋点：一是时间差值，二是事件携带的元数据，三是异常状态与重试次数。任何缺失都会在复盘时留下盲区。

### 2.1 事件分类与埋点粒度

并不是所有回调事件都值得单独打点。`on_llm_new_token` 在长文本生成时可能每秒触发 50 次以上，如果每次都写网络指标，反而会把可观测性变成性能瓶颈。

我把事件划分为三类：关键阶段事件记录完整耗时；高频 token 事件只更新内存累加器；异常事件记录完整异常类名与上游重试标记，但不保存完整堆栈到指标标签。

实际落地时，我让处理器只做三件事：start 时登记时间戳、首个 token 时写入首字时间、end 或 error 时计算差值并投递事件。任何需要网络 IO 的补充字段都延后到后台消费线程处理，否则一次 DNS 抖动就能把所有模型请求一起拖慢。

### 2.2 回调上下文与线程模型

LangChain 的同步调用和异步调用分别走不同的回调入口，比如 `on_llm_start` 与 `on_llm_start_async`。如果只实现同步方法，在 `astream_events` 下就会静默丢数据。

我们最终选择同时实现同步和异步两套方法，并在内部收敛到同一个非阻塞的 `record_event` 方法。这样既避免重复逻辑，也保证了 `asyncio` 协程下不会因为阻塞 IO 卡住事件循环。

线程模型上还有一个细节：同步链路里回调跑在调用方线程，而 `astream` 下回调运行在事件循环所在线程。我提前给单个回调设了 250 微秒的耗时预算，一旦某帧回调耗时超过 3 毫秒就打印慢回调栈，两周内抓出过一次在回调里 `repr(prompt)` 打印全文的隐形开销。

## 三、自定义处理器核心数据结构

核心思路很简单：每次 `run_id` 进入 `start` 事件时，在字典里写入一份轻量上下文对象；等到对应的 `end` 或 `error` 事件到来时，计算耗时并移出字典。

风险点在于并发高时字典会迅速膨胀。压测阶段我们模拟 200 QPS 持续 10 分钟，内存里同时存活的 `run_id` 超过 3.2 万个，如果每个对象都挂载大量字段，很容易造成 GC 抖动。

因此，我们给上下文对象用了 `__slots__`，只保留七个字段：`request_id`、`parent_run_id`、`kind`、`name`、`start_ts`、`first_token_ts`、`retry_count`。单实例内存占用控制在 180 字节以内。

`run_id` 是 UUID 字符串，单次请求里的 chain、retriever、llm、tool 会各自生成一个，父子关系靠 `parent_run_id` 串联。正常结束都会走 end 事件，但客户端断连、协程取消或上游超时都可能跳过 end，所以必须有兜底清理任务，每分钟扫一遍存活超过 5 分钟的孤儿 span。

上下文里只存字符串引用和浮点时间戳，不挂 prompt、也不挂响应正文，单个对象实际占用约 150 字节，比直接存整份参数字典小了两个数量级。

```python
import time
from dataclasses import dataclass

@dataclass(slots=True)
class SpanCtx:
    request_id: str
    parent_run_id: str
    kind: str
    name: str
    start_ts: float
    first_token_ts: float = 0.0
    retry_count: int = 0

class SpanRegistry:
    def __init__(self):
        self._spans = {}

    def put(self, run_id, ctx):
        self._spans[run_id] = ctx

    def peek(self, run_id):
        return self._spans.get(run_id)

    def pop(self, run_id):
        return self._spans.pop(run_id, None)

    def cleanup_stale(self, ttl_sec=300.0):
        now = time.time()
        stale = [k for k, v in self._spans.items() if now - v.start_ts > ttl_sec]
        for k in stale:
            self._spans.pop(k, None)
        return len(stale)
```

需要注意 `slots=True` 在 Python 3.10 及以上版本可用；如果项目仍运行在 3.9，可以改回传统 `__slots__` 元组声明，结构体语义保持不变。

清理任务与主流程共用同一个字典，`cleanup_stale` 放在后台线程执行，并限制每轮最多扫描 5,000 条，避免突增时长时间持锁。压测里 3.2 万个存活 span 全量清理耗时约 18 毫秒，分片后单次降到 3 毫秒以内。

## 四、耗时埋点与上下文传递设计

回调对象默认是全局注册的，它不知道当前请求属于哪个用户、哪个会话，更不知道本次请求走的是知识库还是闲聊路由。解决这个问题不能靠全局变量，而要靠 LangChain 的 `metadata` 与 `tags` 透传。

我在业务入口构造调用链时，统一把 `request_id`、`tenant_id`、`route` 写进 `config={"metadata": ...}`。回调收到 `start` 事件时直接从 `kwargs.get("metadata")` 读取，如果上游没传就生成一个降级 ID，避免污染指标标签。

具体做法是在 API 入口读取网关注入的 `X-Request-Id`，拼成 `{"request_id": rid, "tenant_id": tid, "route": route, "attempt": attempt}` 放进 `config["metadata"]`，同时通过 `config["tags"]` 追加业务线标签。无论链路里嵌套多少层 Runnable，回调都能取到同一份上下文。

这里有个容易忽略的细节：父子调用之间的 `parent_run_id` 必须保留。否则当一次链路里同时出现主模型和兜底模型时，聚合出的模型调用次数会变成双倍，压测时我们就被这个假指标误导过整整半天。

还有一个常见坑：部分业务代码在 `RunnableLambda` 里重新构造子链并手动传入新的 `config`，结果外层 metadata 被整体覆盖，回调只能拿到新的 request_id，一条链路被拆成两截。我们统一封装了 `build_config()`，子链只合并新增字段而不覆盖父级元数据。

```python
from langchain_core.callbacks import BaseCallbackHandler

class TimingCallback(BaseCallbackHandler):
    def __init__(self, registry: SpanRegistry, reporter):
        self.registry = registry
        self.reporter = reporter

    def on_llm_start(self, serialized, prompts, *, run_id, parent_run_id=None, metadata=None, **kwargs):
        meta = metadata or {}
        req_id = str(meta.get("request_id", run_id))
        self.registry.put(str(run_id), SpanCtx(
            request_id=req_id,
            parent_run_id=str(parent_run_id or ""),
            kind="llm",
            name=serialized.get("name", "unknown"),
            start_ts=time.perf_counter(),
        ))
```

紧接着是 token 与结束回调。这里刻意用 `peek` 读取上下文而不是弹出，否则第二个 token 到来时记录已经被移除；只有收到 `on_llm_end` 才做最终 `pop`，同时算出总耗时与首字耗时。

```python
    def on_llm_new_token(self, token: str, *, run_id, **kwargs):
        ctx = self.registry.peek(str(run_id))
        if ctx and ctx.first_token_ts == 0.0:
            ctx.first_token_ts = time.perf_counter()

    def on_llm_end(self, response, *, run_id, **kwargs):
        ctx = self.registry.pop(str(run_id))
        if not ctx:
            return
        now = time.perf_counter()
        ttft_ms = (ctx.first_token_ts - ctx.start_ts) * 1000 if ctx.first_token_ts else 0.0
        self.reporter.emit(ctx, duration_ms=(now - ctx.start_ts) * 1000, ttft_ms=ttft_ms)
```

注意这里用 `time.perf_counter()` 而非 `time.time()`。线上容器偶尔会受到宿主机 NTP 校时影响，用墙钟相减会算出负数耗时，而单调时钟能彻底杜绝这个问题。

对于允许流式断连的场景，我们还在外层包了一层 `asyncio.timeout`，超时后手动调用一次 `on_llm_error`，保证 span 一定闭合。上线前单测专门模拟了 6 种异常路径，确认结束后 registry 中的残留 key 数量回到 0。

## 五、指标聚合与异步上报机制

埋点本身必须足够轻，不能因为上报 Prometheus 或写入 ClickHouse 拖慢模型请求。我们的设计是把“采集”和“上报”解耦：回调只往无锁队列或环形缓冲区追加一条紧凑事件，后台线程每 2 秒批量刷出一次。

第一版我们直接用 `queue.Queue` 配合独立消费线程，在 50 QPS 下延迟增加约 0.6 毫秒，表现不错。但当单机突增到 180 QPS 时，队列堆积到 12 万条，内存开始缓慢上涨。

排查后发现 180 QPS 下约三分之一事件来自 token 回调，每条 token 都在拼字符串并加锁，消费速度根本跟不上。改成按窗口预聚合后，每个模型 2 秒只产出几条指标，队列长度稳定在 200 以内。

也有同学担心每事件加锁会成为热点。我们对比过无锁队列和一把全局锁，在 200 QPS 下锁争用带来的额外延迟不到 0.2 毫秒，真正拖慢链路的是每次事件都做 JSON 序列化和网络发送，所以优化重点始终放在批量与本地聚合上。

后来我们做了三个改进：第一，对 `llm`、`retriever`、`tool` 三类指标做本地预聚合，按 `(kind, name, status)` 在 2 秒窗口内合并计数与分位数；第二，队列设置 `maxsize=20000`，满时采用丢弃并累加 `dropped_total` 的策略，优先保主业务；第三，打印固定比例的原始样本用于离线审计。

```python
import threading
from collections import defaultdict
class BatchReporter:
    def __init__(self, maxsize=20000, interval=2.0):
        self.interval = interval; self._maxsize = maxsize
        self._lock = threading.Lock(); self._dropped = 0
        self._sum = defaultdict(float)
        self._cnt = defaultdict(int)
        self._max = defaultdict(float)

    def emit(self, ctx, duration_ms, ttft_ms, ok=True):
        key = (ctx.kind, ctx.name, "ok" if ok else "err")
        with self._lock:
            self._sum[key] += duration_ms; self._cnt[key] += 1
            self._max[key] = max(self._max[key], duration_ms)
            if ttft_ms > 0:
                self._sum[("ttft", ctx.name, "ok")] += ttft_ms
                self._cnt[("ttft", ctx.name, "ok")] += 1
```

代码块后半段是窗口刷新逻辑：`flush` 在持锁状态下拍一份只读快照并清空累加器，锁外再由后台线程序列化发送，避免阻塞业务线程。

```python
    def flush(self) -> dict:
        with self._lock:
            snapshot = {
                "avg": {k: self._sum[k] / self._cnt[k] for k in self._cnt},
                "cnt": dict(self._cnt),
                "max": dict(self._max),
                "dropped": self._dropped,
            }
            self._sum.clear(); self._cnt.clear(); self._max.clear()
        return snapshot
```

通过这种聚合方式，我们每次刷出的指标条目数从数万条压到 40 条左右，序列化耗时不到 3 毫秒，CPU 额外开销稳定在 2% 以内。

除了聚合指标，我们还按 1% 采样把原始 span 写入本地 JSONL 文件，单机每天约 180MB，保留三天供复盘。采样比例放在动态配置中心，大促前降到 0.1%，避免临时磁盘被写满拖垮业务进程。

## 六、流式输出与重试边界统计

流式场景里最值得单独统计的指标是 TTFT（首字耗时），它决定了用户感知卡不卡。我们在 `on_llm_new_token` 里仅用一次条件判断记录第一个 token 的时间戳，后续 token 全部直接跳过。

实测线上 Qwen 和 DeepSeek 接口在长输出时，全量耗时可能达到 14 秒，但首字只有 0.9 秒。如果只盯总耗时报警，就会频繁误报；拆分出 TTFT 之后，告警精确度明显提升。

我们按模型和路由分别建了 TTFT 面板，发现同一个模型在 2,000 Token 提示词下首字 P95 约 1.8 秒，到 6,000 Token 时涨到 2.6 秒，直接印证了长上下文预填充是首字延迟的主要成本。后来把检索切片从 6 条压到 4 条，TTFT 回落约 300 毫秒。

另一个难题是重试。LangChain 内部部分封装或外层业务会捕获异常后重新发起模型调用，这会让单次请求产生多个寿命不同的 `llm` span。如果不记录 `attempt` 序号，P95 延迟会被多次失败尝试严重污染。

重试统计还要区分 SDK 内置重试和业务层重试。我们发现 `ChatOpenAI` 配了 `max_retries=2` 后，每次重试都会重新触发一次 `on_llm_start`，如果不带 attempt 标记，P95 会被放大 1.7 倍，值班同学还以为是模型整体变慢了。

我们的处理办法是在 `metadata` 里传入 `attempt`，并在 `on_llm_error` 中标记 `error_type`。只要异常是超时或 429 限流，就将该次 span 归入“重试失败样本”，与最终成功样本分开出报表。

工具调用失败经常在几秒内连续重试三次，我们在 `on_tool_error` 里单独记录 `tool_name` 与 `error_type`，曾借此抓出某天气接口偶发 502，导致整体失败率从 0.4% 升到 3.1% 的问题。

检索阶段还顺带记了召回条数和重排耗时两个辅助字段，它们不直接触发告警，但复盘检索质量时很有用。有一次索引重建后 Top-K 平均分从 0.71 掉到 0.52，只看耗时面板完全发现不了。

| 观测指标 | 采集位置 | 告警阈值 | 排查价值 |
| --- | --- | --- | --- |
| LLM 首字耗时 P95 | `on_llm_new_token` 首次触发 | > 2.5 秒持续 5 分钟 | 判断模型侧排队或网络拥塞 |
| LLM 总耗时 P95 | `on_llm_end` | > 12 秒持续 3 分钟 | 发现输出截断或长上下文膨胀 |
| 重试率 | `on_llm_error` / 总调用 | > 4% | 识别限流与供应商抖动 |
| 检索耗时 P95 | `on_retriever_end` | > 800 毫秒 | 定位向量库慢查询或索引冷启动 |
| 工具调用失败率 | `on_tool_error` | > 2% | 发现下游接口鉴权或超时异常 |

告警规则我们刻意分三级：TTFT 超阈值先通知值班群观察，总耗时与错误率同时超标才电话升级，如果重试率与检索耗时同步升高，直接判定为依赖侧故障并触发降级开关。这套分级让夜间无效电话少了约七成。

## 七、Prometheus 看板与排障验证

指标采集出来只是第一步，真正有用的是能在告警触发后三分钟内完成定位。我们使用 OpenTelemetry Collector 承接结构化日志，同时将关键直方图指标暴露给 Prometheus，配套 Grafana 看板按阶段下钻。

在配置 exporter 时，卡片名标签一定要严控基数。有次开发同学把 `query_text[:32]` 塞进了 label，结果一天内生成了 26 万条时间序列，直接把 Prometheus 内存干到 OOM。

指标命名尽量贴近 OpenTelemetry 语义约定：`langchain_llm_duration_ms` 使用直方图桶 `[50, 100, 250, 500, 1000, 2500, 5000, 10000, 20000]`，方便直接算 P95 与 P99；计数器统一加 `_total` 后缀。Grafana 首屏固定放四张图：端到端 P95、模型 TTFT、阶段耗时堆叠和错误率趋势，下钻时按 `request_id` 跳转 Loki 全文检索，值班平均定位时间从 12 分钟降到 2 分半。

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
processors:
  batch:
    timeout: 2s
    send_batch_size: 512
  attributes/scrub:
    actions:
      - key: query_text
        action: delete
exporters:
  prometheus:
    endpoint: 0.0.0.0:9464
service:
  pipelines:
    metrics:
      receivers: [otlp]
      processors: [batch, attributes/scrub]
      exporters: [prometheus]
```

除了实时看板，我们还在离线数仓保留了按请求粒度落盘的聚合表，用于复盘长尾请求。下面的 SQL 按小时统计各环节耗时分布和重试占比：

```sql
SELECT
  date_trunc('hour', created_at) AS hour_bucket,
  kind,
  count(*) AS calls,
  round(avg(duration_ms), 1) AS avg_ms,
  round(percentile_cont(0.95) WITHIN GROUP (ORDER BY duration_ms), 1) AS p95_ms,
  round(100.0 * sum(CASE WHEN status = 'err' THEN 1 ELSE 0 END) / count(*), 2) AS err_pct
FROM llm_spans
WHERE created_at >= now() - interval '24 hours'
  AND retry_count = 0
GROUP BY 1, 2
ORDER BY 1 DESC, p95_ms DESC;
```

上线后我们专门做了一轮压测验证：在 120 QPS 持续 15 分钟的混合流量下，开启回调后的平均响应增加 1.8 毫秒，P99 增加 4.2 毫秒，远低于 1% 的设计红线。随后结合 `bash` 脚本对指标接口做快速自检：

```bash
curl -sf http://127.0.0.1:9464/metrics \
  | grep -E "langchain_(llm|retriever|tool)_(duration_ms|total)" \
  | head -n 20
```

一旦发现某个阶段指标突然归零，首先检查回调对象是否被重复注册，其次确认异步链路是否改用了非默认回调配置。这套流程帮我们在后续三次发布中提前发现了漏注册问题。

还有一种更隐蔽的情况：灰度发布时新旧两个版本共用同一个任务名，指标曲线没有归零，而是平缓地被稀释，看上去 P95 反而降了。后来我们在标签里补上 `release_version`，并给告警加了版本对比，才彻底解决。

## 八、六个高频坑与上线检查清单

落地回调埋点的过程中，我们踩过不少框架细节坑，总结出以下六类高频故障，基本覆盖了九成以上的线上异常。

| 序号 | 高频坑 | 现象表现 | 根治方案 |
| --- | --- | --- | --- |
| 1 | 只实现同步回调 | 异步接口监控空白 | 同步与 async 入口同时实现并复用逻辑 |
| 2 | 忘记 `peek` 只做 `pop` | 收到第二个 token 报空指针 | 区分读取与移除，终态事件再 pop |
| 3 | 把全文塞进指标标签 | Prometheus 基数爆炸 | 标签仅保留模型名、阶段、状态 |
| 4 | 用 `time.time()` 算耗时 | 偶发负耗时告警 | 统一使用 `time.perf_counter()` |
| 5 | 重复挂载处理器 | 指标计数翻倍 | 在客户端初始化处单例注入并校验 |
| 6 | 队列无界堆积 | 突发流量下内存泄漏 | 有界队列加丢弃计数并做监控 |

这份清单我们在每个大版本发布前都会打印出来逐项确认，核心诉求只有一条：回调系统宁可少采一条指标，也不能因为自身异常拖垮用户请求。

发布前我会按下面这份清单逐项核对，全部打勾才允许把新功能推上生产环境：

| 检查项 | 验收标准 | 负责人 | 状态 |
| --- | --- | --- | --- |
| 同步与异步链路覆盖 | 单测覆盖 sync、astream 两条路径 | 研发 | 必查 |
| 标签基数压测 | 新增序列数 < 200 条/模型 | 研发 | 必查 |
| 异常与取消路径 | 超时中断后 registry 无残留 key | 研发 | 必查 |
| 上报开销验证 | P99 额外延迟 < 5 毫秒 | 性能测试 | 必查 |
| 丢弃率监控 | `dropped_total` 配置告警阈值 | 运维 | 必查 |
| 脱敏审计 | 不采集 prompt、回答全文与用户隐私 | 安全 | 必查 |

记住一个原则：可观测性系统本身必须可靠、可降级、低开销。只要回调上报失败，绝不能让业务请求跟着失败，所有 reporter 调用都要包裹异常兜底。

回头看那场深夜事故，真正帮我们止损的不是更复杂的 APM 平台，而是把回调层每个阶段的耗时、重试与错误都如实记录了下来。指标口径统一后，故障排查从平均四十分钟缩短到五分钟以内，模型侧和检索侧的优化也终于有了量化依据。
