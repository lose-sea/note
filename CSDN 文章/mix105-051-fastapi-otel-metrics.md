# FastAPI OpenTelemetry 实战：Trace、Metrics 与日志三合一关联

> 订单接口 P99 飙到 2.3 秒，日志只有一句报错，指标只见 CPU 抖动，链路又断在异步任务之间。
> 我们花了三小时才拼出根因，最终决定把 FastAPI 的 Trace、Metrics 与日志绑到同一套上下文中。
> 这套方案已在日均 800 万请求的集群运行四个月，额外延迟稳稳控制在 8 毫秒以内。

## 一、故障现场与三合一必要性

### 1.1 一次深夜告警复盘

上个月大促压测时，我们的支付回调接口偶发 504。打开监控面板一看，总体 P99 延迟冲到了 2.3 秒，但单看实例级 QPS 和 CPU 利用率，集群平均负载只涨了不到 15%。

问题出在排查路径上。日志系统按关键字检索出两千多条 `timeout`，既看不出是哪家下游拖慢，也无法确认是不是数据库连接池排队；Prometheus 只按节点记录了吞吐，没有拆分到路由与阶段耗时；链路追踪只覆盖到入口网关，出了并发协程就彻底断掉。

那次事故后，我立下一条硬规矩：任何接口异常必须能在十秒内从一条日志跳到完整调用链，再从调用链跳到对应时段的延迟曲线与错误计数。这就是三合一关联的真正价值。

为了排查那次事故，我们临时写脚本把三个系统的原始日志按秒级时间戳对齐，结果异步队列跨了两分钟才勉强匹配上几十条记录。这种脆弱手段无法复制到日常值班。

为了达到这个目标，我们先梳理清楚三类信号各自的边界，再谈接入方式。否则很容易在项目里堆满埋点代码，真出故障时却依旧查不到关键结论。

### 1.2 信号割裂的代价

很多团队接入了 OpenTelemetry，却只打开了自动追踪，指标继续手写 Prometheus Client，日志还是默认文本格式。三套数据彼此割裂，排查时只能靠时间戳肉眼对齐。

更糟的是采样与标签口径不一致。Trace 按头部只采了 10%，Metrics 却把原始 URL 路径塞进标签导致时间序列飙升，日志里又不打 `trace_id`，结果告警触发时连一条完整样本都抓不到。

还有一类常见浪费是把链路数据当作日志仓库。Span 属性塞入整段请求体和响应快照，不仅拉高导出带宽，也会让后端索引膨胀，最终拖垮整套可观测平台。

| 信号类型 | 核心职责 | 典型排障问题 | 断链后的直接症状 |
| --- | --- | --- | --- |
| Traces | 还原请求跨越服务与异步队列的完整路径 | 哪一段调用最慢、卡在哪个下游 | 只能靠时间猜测根因，无法复现偶发长尾 |
| Metrics | 聚合趋势、告警与容量评估 | 错误率是否突增、延迟分布如何变化 | 缺少聚合基线，告警噪声大或漏报 |
| Logs | 记录上下文细节与精确错误堆栈 | 具体输入参数、异常类型与分支状态 | 海量文本难以关联，定位耗时翻倍 |
| 关联键 | 将三者串成同一时间轴与调用维度 | 从告警面板一键跳转到单条请求 | 人工拼凑耗时数小时，MTTR 居高不下 |

## 二、应用端自动埋点与路由改造

### 2.1 依赖清单与导入顺序

Python 生态里最容易踩的坑是版本混用。我们固定使用 `opentelemetry-api/sdk 1.25.x` 以及对应的 `-instrumentation` 与 `-exporter-otlp` 版本，避免 SDK 与插桩库接口错位。

导入顺序同样关键。必须在创建 `FastAPI()` 实例之前初始化 `TracerProvider` 与 `MeterProvider`，否则部分全局配置不会生效，后续再想替换全局 Provider 还会持续刷出告警日志。

```bash
pip install \
  opentelemetry-api==1.25.0 \
  opentelemetry-sdk==1.25.0 \
  opentelemetry-exporter-otlp-proto-http==1.25.0 \
  opentelemetry-instrumentation-fastapi==0.46b0 \
  opentelemetry-instrumentation-httpx==0.46b0 \
  opentelemetry-instrumentation-sqlalchemy==0.46b0 \
  opentelemetry-instrumentation-logging==0.46b0
```

### 2.2 中间件与提供者装配

在启动模块里，我通过 `Resource` 统一声明 `service.name`、`service.version` 和 `deployment.environment`。这三项决定了后端筛选维度，缺了版本号就会让灰度与回滚后的曲线混成一团。

自动插桩负责 HTTP 入口与出站调用，手动补丁负责业务边界。注意 `FastAPIInstrumentor.instrument_app` 要放在所有路由注册完成后执行，确保它的中间件始终排在最外层。

`excluded_urls` 也需要提前收敛。健康检查、就绪探针和指标抓取接口会被探针高频调用，不排除就会制造大量无效 Span，既淹没真实故障链路又推高采集成本。

```python
from fastapi import FastAPI
from opentelemetry import trace
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor
res = Resource.create({
    "service.name": "order-api", "service.version": "2.8.4",
    "deployment.environment": "prod",
})
tp = TracerProvider(resource=res)
tp.add_span_processor(BatchSpanProcessor(OTLPSpanExporter(
    endpoint="http://otel-collector:4318/v1/traces")))
trace.set_tracer_provider(tp)
app = FastAPI()
FastAPIInstrumentor.instrument_app(app, excluded_urls="health,ready,metrics")
```

### 2.3 路由模板防基数爆炸

我们曾因为把真实 URL 写进指标标签，两个小时攒出 38 万条时间序列，直接把 Prometheus 内存打满。后来强制只取路由模板 `route.path` 并做白名单收口，所有 `/orders/{order_id}` 统一归并为同一维度。

除了路径模板，异常分类也是隐形炸弹。不能把原始异常字符串塞进标签，而要用统一的 `error_code` 枚举和 `status_class` 来归类，保证基数稳定可控。

另外别忘了多 Worker 进程的影响。`uvicorn --workers 2` 会让每个进程各自维护一套 OTel 导出器与累计计数器，如果不按进程拆分或改用共享聚合口径，计数指标可能被重复覆盖。

| 指标维度 | 错误做法 | 正确做法 | 时间序列影响 |
| --- | --- | --- | --- |
| 请求路径 | `/orders/983241` | `/orders/{order_id}` | 从数十万降至 40 以内 |
| 错误原因 | `timeout: 10.2.3.4:5432` | `downstream_timeout` | 可控且可聚合 |
| 用户标识 | `user_id` | 不放标签，写入日志或 Span 属性 | 避免高基数打爆存储 |
| 进程标识 | 每个 PID 单独当主维度 | 仅调试期附加，生产保持聚合 | 防止副本数放大基数 |

## 三、链路上下文透传与采样策略

### 3.1 跨服务与异步出口透传

跨服务调用必须沿用 W3C `traceparent` 协议头。接入 `httpx` 自动插桩后，客户端会主动把当前上下文注入请求头；如果团队仍封装着老式 `requests` 或自定义 RPC 客户端，就需要手动注入。

进入消息队列或事件总线时，我习惯把 `trace_id`、`span_id` 和 `trace_flags` 写入消息属性。消费端借助 `TraceContextTextMapPropagator.extract` 还原父上下文，这样消费者记录器就不会另起一条孤立链路。

另一个协议头是 W3C `baggage`，适合透传非敏感的业务标签如渠道号和灰度分组。但绝不能把用户手机号或大对象塞进 baggage，因为它会随每个出站请求反复广播。

还要注意 HTTP 网关与反向代理的透传配置。Nginx 或 Envoy 若清洗了 `traceparent` 头，整条调用链会在入口处被强行截断，因此上线前要专门检查转发白名单。

### 3.2 采样策略与成本权衡

我们集群包含网关、订单、支付和库存四条核心链路，日均 800 万请求对应约 3600 万次服务调用。按每次调用生成约 12 个 Span 计算，全量每天会产生 4.3 亿条 Span，算上副本与索引入库接近 1.6 TB。

成本压力迫使我们必须分层采样。如果只做固定 5% 头部采样，遇到针对特定商户的支付超时，很可能连一个完整样本都抽不到，排障时反而无能为力。

我的折中方案是组合策略：入口按 TraceId 做 10% 一致性哈希采样，保证同一条链路在各服务间同采同弃；同时在中心 Collector 上启用尾部采样，把 `ERROR` 状态和超过 800ms 的慢请求按 100% 保留。

尾部采样需要注意的是路由一致性。同一 TraceId 的所有 Span 必须发往同一个 Collector 实例等待决策，否则无法拼出完整状态，通常要配合 `loadbalancing` 导出器按 trace_id 哈希分发。

| 采样方案 | 采样一致性 | 长尾保留能力 | 额外资源开销 | 适用场景 |
| --- | --- | --- | --- | --- |
| ParentBased 10% | 跨服务完全一致 | 极差，慢请求大概率漏采 | 极低 | 内部测试或低流量接口 |
| 固定比例全量 | 一致 | 差 | 极高 | 调试期短时开启 |
| 基于尾部延迟采样 | 需 Collector 按 TraceId 汇聚 | 强，可留住慢与错 | 中等内存占用 | 核心支付与订单链路 |
| 头部高比例加错误重试 | 一致 | 中等，界于两者之间 | 低 | 中小型团队起步方案 |

## 四、自定义业务指标与直方图调优

### 4.1 指标命名与单位规范

接入 OTel Metrics 后，最忌讳指标名写 `_milliseconds` 后缀，又在导出端重复换算单位。语义约定推荐使用小写加点分层，例如 `app.order.payment.duration`，时间统一用 `s`，字节统一用 `By`。

同步与异步混合应用里，建议使用同步 `Counter` 统计业务成败，使用 `Histogram` 记录核心阶段耗时。每个业务指标还要配齐 `route`、`result` 和 `error_code` 三个低基数标签，避免维度失控。

不要把指标当成高精度账本。财务对账仍需依赖数据库事务记录，可观测指标定位在百分位延迟与错误分布就足够了，口径越简洁越方便告警规则复用。

### 4.2 延迟分桶避免默认失真

OTel SDK 默认直方图桶跨度很大，在 50ms 到 200ms 区间往往只有两三个边界点，算出来的 P95 和 P99 会严重失真，经常出现指标突然跳档却找不到真实拐点。

我们根据压测基线显式定义了 `0.02, 0.05, 0.1, 0.2, 0.5, 1.0, 2.0, 5.0` 秒边界，并配置按路由模板做静态聚合视图。这样 Prometheus 导出后既能平稳计算 `histogram_quantile`，也能控制每条直方图的标签组合数。

当接口延迟分布在 20ms 以下时，粗桶会全部落进第一个区间，区分度不足。此时应为高频轻接口单独设置更细的毫秒级视图，而不是给全站所有指标套同一套粗桶。

```python
from opentelemetry import metrics
from opentelemetry.sdk.metrics import MeterProvider
from opentelemetry.sdk.metrics.view import View, ExplicitBucketHistogramAggregation

latency_view = View(
    instrument_name="app.order.pay.duration",
    aggregation=ExplicitBucketHistogramAggregation(
        boundaries=(0.02, 0.05, 0.1, 0.2, 0.5, 1.0, 2.0, 5.0)),
)
```

接着把显式分桶视图接入周期读取器与全局提供者，所有业务指标都挂在同一个 `order-api` 仪表下导出，导出间隔设为 15 秒以平衡实时性与采集负载。

```python
from opentelemetry.sdk.metrics.export import PeriodicExportingMetricReader
from opentelemetry.exporter.otlp.proto.http.metric_exporter import OTLPMetricExporter

reader = PeriodicExportingMetricReader(
    OTLPMetricExporter(endpoint="http://otel-collector:4318/v1/metrics"),
    export_interval_millis=15000,
)
metrics.set_meter_provider(
    MeterProvider(resource=res, metric_readers=[reader], views=[latency_view]))
meter = metrics.get_meter("order-api")
pay_dur = meter.create_histogram("app.order.pay.duration", unit="s")
pay_cnt = meter.create_counter("app.order.pay.total", unit="1")
```

| 分桶方案 | 边界配置（秒） | P99 误差风险 | 存储与网络开销 | 推荐场景 |
| --- | --- | --- | --- | --- |
| SDK 默认桶 | 稀疏固定边界 | 高，中段严重失真 | 低 | 仅本地演示 |
| 通用业务桶 | 0.02～5.0 共 8 档 | 低，覆盖常规 API | 中 | 绝大多数业务接口 |
| 快速接口桶 | 0.005～0.5 共 8 档 | 极低，毫秒级清晰 | 中 | 缓存查询与轻量接口 |
| 慢批处理桶 | 0.5～30 共 7 档 | 低，长耗时可见 | 中 | 导出、结算与对账任务 |

## 五、结构化日志与链路标识融合

### 5.1 JSON 格式化器约定

不少项目在日志里手拼 `f"trace_id={trace.get_current_span()}"`，结果异步切换上下文后频繁输出全零 ID。更稳的做法是写统一的 JSON 格式化器，直接读取当前 Span 上下文的 `trace_id` 和 `span_id`。

日志统一输出到标准输出后，采集侧如 Fluent Bit 或 OTel Filelog 可以直接解析顶层字段，推送到 Loki 或 Elasticsearch，不再需要脆弱的正则去硬抠日志文本。

为了让日志与链路一键互跳，Loki 侧需要配置 `derivedFields` 指向 `trace_id`，Grafana 侧则配置 Tempo 数据源关联，这样点一下日志里的十六进制 ID 就能直接打开火焰图。

```json
{
  "ts": "2026-12-27T14:32:08.417Z",
  "level": "ERROR",
  "service": "order-api",
  "version": "2.8.4",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7",
  "route": "/orders/{order_id}/pay",
  "status_code": 504,
  "error_code": "downstream_timeout",
  "duration_ms": 2148.6,
  "msg": "payment gateway did not respond before deadline"
}
```

### 5.2 异常关联与敏感字段过滤

生产中必须保证日志与 Trace 采样相互独立。即使某条 Span 因 10% 采样被丢弃，对应日志仍保留 `trace_id`，排查时可先按 ID 捞全量日志，再回查指标看该异常时段的延迟曲线是否同步抬升。

安全方面，我们的格式化器内置脱敏清单，对 `card_no`、`id_card`、`phone` 和 `authorization` 字段统一替换为掩码。原始异常堆栈只保留顶层消息与受限调用栈，禁止回显完整请求体。

另外，频繁刷屏的轮询错误日志应增加限流采样。如果某个下游挂了导致每秒输出五千条同质错误，采集管道会先被日志打满，反而掩盖更严重的其他异常。

还有一点容易被忽略：不要既挂载 `LoggingInstrumentor` 把日志发往 OTLP，又让同一份日志以 JSON 写入标准输出，否则同一条记录会在后端出现两份副本。我们统一只保留标准输出这一条通路。

## 六、采集管道与后端落盘架构

### 6.1 部署态与采集器级联

如果把每个 Pod 直连 Jaeger 和 Prometheus，会增加应用资源竞争与网络抖动。我们采用两级模式：应用通过 OTLP HTTP 发给同节点 DaemonSet 侧 Agent，Agent 做批量与内存限流后再转发给中心 Collector。

中心 Collector 承担尾部采样、属性清洗与多路导出职责。下图是当前线上集群的完整流量路径与组件分工，所有信号最终在查询层通过 `trace_id` 与时间窗重新聚合。

```mermaid
flowchart LR
  A[FastAPI App] -->|OTLP HTTP 4318| B[Node Agent Collector]
  B -->|batch + memory_limiter| C[Gateway Collector]
  C -->|traces| D[Tempo / Jaeger]
  C -->|metrics 8889 scrape| E[Prometheus TSDB]
  C -->|logs OTLP| F[Loki / Elasticsearch]
  D -.->|trace_id 跳转| F
  E -.->|同一时间窗下钻| D
```

### 6.2 中心采集器配置示例

在 Collector 侧，我关闭了不必要的高基数属性提取，并启用 `memory_limiter` 防止后端故障时把采集器自己打 OOM。`batch` 处理器按 2048 条或 5 秒触发，兼顾吞吐与实时性。

另外，导出器必须开启 `retry_on_failure` 与 `sending_queue`，否则下游数据库短时抖动会立刻造成数据丢失。队列大小要结合节点内存评估，不能盲目设成几十万条。

| 处理器模块 | 主要参数 | 作用 | 配置失误后果 |
| --- | --- | --- | --- |
| memory_limiter | 512MiB / 80% | 保护采集器内存水位 | 后端不可用引发级联 OOM |
| batch | 2048 条 / 5s | 降低下游写入 QPS | 包过小导致网络请求暴涨 |
| tail_sampling | 错误 100% / 正常 10% | 控成本同时保住故障现场 | 全量堆积爆盘或全丢难定位 |
| attributes/delete | card_no, token | 入口侧兜底剔除敏感键 | 违规字段落入日志仓库 |

```yaml
receivers:
  otlp:
    protocols:
      http: {endpoint: 0.0.0.0:4318}
processors:
  memory_limiter: {limit_mib: 512}
  batch: {send_batch_size: 2048, timeout: 5s}
  tail_sampling:
    decision_wait: 10s
    policies:
      - {name: errors, type: status_code, status_code: {status_codes: [ERROR]}}
      - {name: slow, type: latency, latency: {threshold_ms: 800}}
      - {name: sample, type: probabilistic, probabilistic: {sampling_percentage: 10}}
exporters:
  otlphttp/tempo: {endpoint: http://tempo:4318}
  prometheus: {endpoint: 0.0.0.0:8889}
service:
  pipelines:
    traces: {receivers: [otlp], processors: [memory_limiter, tail_sampling, batch], exporters: [otlphttp/tempo]}
    metrics: {receivers: [otlp], processors: [memory_limiter, batch], exporters: [prometheus]}
```

线上我们部署了四个网关采集副本，单副本内存稳定在 380MB 左右。当 Collector 扩容或重启时，尾部采样决策窗口会短暂丢少量在途 Span，因此滚动升级需保持两轮错峰。

## 七、异步任务与后台线程埋点补齐

### 7.1 线程池与后台任务上下文

FastAPI 里最容易断链的有三处：`BackgroundTasks`、`ThreadPoolExecutor` 以及定时调度任务。Python 的 OpenTelemetry 上下文默认存在 `contextvars` 中，直接提交到线程池不会自动带过去。

我的做法是利用 `contextvars.copy_context()` 包住任务提交，在线程函数内部用 `trace.use_span` 挂上父 Span。对于 `asyncio.create_task`，标准库会自动复制当前上下文，但前提是主流程先创建好 `start_as_current_span`。

还要留意数据库驱动和同步阻塞调用。如果路由器是 `def` 同步函数被 FastAPI 丢进线程池执行，自动上下文依然有效，但线程内部另起新线程时必须显式传递上下文对象。

```python
import contextvars
from concurrent.futures import ThreadPoolExecutor
from fastapi import BackgroundTasks
from opentelemetry import trace
tracer = trace.get_tracer("order-api.workers")
pool = ThreadPoolExecutor(max_workers=8)
def send_webhook(url, payload):
    with tracer.start_as_current_span("webhook.dispatch") as span:
        span.set_attribute("webhook.host", url.split("/")[2])
async def handle_payment(order_id, tasks: BackgroundTasks):
    with tracer.start_as_current_span("payment.settle") as span:
        span.set_attribute("order.id", order_id)
        ctx = contextvars.copy_context()
        pool.submit(ctx.run, send_webhook, "https://cb/hook", {"id": order_id})
        tasks.add_task(send_webhook, "https://cb/audit", {"id": order_id})
```

### 7.2 镜像构建与优雅退出

容器镜像层面，我固定把 `OTEL_SERVICE_NAME`、`OTEL_EXPORTER_OTLP_ENDPOINT` 和 `OTEL_TRACES_SAMPLER` 通过环境变量注入，镜像本身不硬编码环境配置，同一份镜像可平滑晋级到预发与生产。

最重要的是优雅退出。`BatchSpanProcessor` 与周期指标读取器在进程收到 `SIGTERM` 时必须显式调用 `force_flush(5000)`，否则最后几秒的异常 Span 会随容器销毁直接丢失。

我们把 `uvicorn` 的 `--timeout-graceful-shutdown` 设为 10 秒，并在 FastAPI 的 `lifespan` 关闭钩子里依次刷出 Trace 和 Metrics，实测发版时最终数据完整率稳定在 99.9% 以上。

在 Kubernetes 里还要做两件配套动作：把 `terminationGracePeriodSeconds` 调到 30 秒，并在 `preStop` 钩子里休眠 5 秒等待流量治理组件摘除就绪状态，避免新请求打进正在退出的进程。

```dockerfile
FROM python:3.11-slim
WORKDIR /srv/app
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4318 \
    OTEL_TRACES_SAMPLER=parentbased_traceidratio \
    OTEL_TRACES_SAMPLER_ARG=0.1 \
    OTEL_METRIC_EXPORT_INTERVAL=15000
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY ./app ./app
EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "2", "--timeout-graceful-shutdown", "10"]
```

## 八、六个高频坑与上线前检查清单

### 8.1 六个高频坑汇总

从灰度上线到全链路压测，我们前后踩过十多个坑，下面六个出现频率最高，几乎每个新建微服务都会复发一次。提前沉淀进脚手架模板能省下大量返工时间。

| 高频坑 | 触发原因 | 线上表现 | 修复建议 |
| --- | --- | --- | --- |
| 先造 FastAPI 再埋点 | 插桩晚于 app 实例化 | 部分路由缺失父 Span | 先初始化 Provider 并 instrument |
| 指标标签用原 URL | 路径含业务 ID | Prometheus 时间序列暴涨 | 强制使用 route.path 模板 |
| 异步线程任务断链 | `contextvars` 未传递 | 链路显示为孤立 Trace | 提交前复制上下文并手动建子 Span |
| 进程退出丢尾数据 | 未调用 `force_flush` | 崩溃前最后几秒 Span 丢失 | 注册关闭钩子刷出缓冲 |
| 直方图桶配置粗糙 | 沿用 SDK 默认边界 | P99 跳变严重、曲线失真 | 按业务基线定义显式边界 |
| Collector 无水位保护 | 后端抖动引发积压 | 采集器 OOM 连带拖垮节点 | 配置 memory_limiter 与批处理上限 |

### 8.2 上线前检查清单

上线前我会对照下面清单逐项核验，任一未通过都不允许合入主干。经验表明，可观测性配置的返修成本远高于一次性配齐。

- 确认 `service.name`、`service.version` 与 `deployment.environment` 已在 Resource 完整注入。
- 随机抽查十条日志，确保都带非全零 `trace_id` 与 `span_id`，并能与链路页互跳。
- 核查所有自定义指标标签，确认不存在用户 ID、原始路径或时间戳等高基数属性。
- 核对 Collector 采样配置，确保 `5xx` 与耗时超过 800ms 请求具备保底留存。
- 验证收到 `SIGTERM` 时 `force_flush` 生效，优雅退出期间数据丢失不超过 0.5%。
- 对比开关埋点前后的压测 P99 延迟，确认额外开销不超过 10 毫秒或 3%。
