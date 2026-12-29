# FastAPI OpenTelemetry 实战：Trace、Metrics 与日志三合一关联

支付接口返回 504 时，状态码只能说明某个网关没有及时收到上游响应。若超时由入口代理生成，FastAPI 甚至可能在代理断开后才完成处理。区分这两种情况，需要同时查明响应由哪一层生成、请求在哪一段等待，以及同类请求受影响的比例。

OpenTelemetry 为链路、指标和日志提供了不同的关联方式。单次请求可以通过链路标识定位，成批请求则按服务、操作和时间窗口聚合。两种查询的粒度不同，直接把每次请求的标识写进指标标签会破坏聚合。

## 一、从支付请求确定三类信号的边界

### 1.1 区分请求与支付尝试

假设一条订单请求触发两次支付尝试，首次等待超时，重试成功，接口最终返回 200。按入口响应统计，失败请求为零；按支付尝试统计，两次中有一次超时。两项结果并不矛盾，差异来自分母。

入口的服务端 Span 描述一次请求处理过程，两个业务子 Span 分别描述两次尝试。若只在最外层写一条成功日志，重试造成的延迟仍会计入入口耗时，但日志无法解释这段等待。

| 信号 | 记录单位 | 可直接判断的事实 | 不能单独推断的结论 |
| --- | --- | --- | --- |
| 入口指标 | 一次请求 | 各状态码的响应数量 | 某次请求重试了几次 |
| 业务直方图 | 一次支付尝试 | 各耗时区间内的尝试次数 | 具体订单的最终状态 |
| 调用链 | 一组有因果关系的操作 | 哪些操作串行、哪些并行 | 全部流量的真实失败比例 |
| 事件日志 | 一次明确的状态变化 | 哪个分支触发了超时处理 | 未记录阶段的耗时 |

计时边界也会改变结论。假设两次串行尝试分别用时 900 毫秒和 100 毫秒，中间退避 200 毫秒。忽略其他开销时，请求耗时为 1.2 秒，而直方图收到的是两次观测，均值为 0.5 秒。

若两个独立的查询同时启动，分别耗时 300 毫秒和 500 毫秒，等待两者完成只需要约 500 毫秒。子 Span 的时长相加会重复计算重叠区间，判断关键路径需要对照开始时间、结束时间和等待关系。

### 1.2 选择合适的关联键

同一条链路上的操作共享 `trace_id`，各自拥有独立的 `span_id`。同一请求多次调用支付服务时，前者可以检索整组事件，后者可以区分具体尝试。父子关系由子 Span 记录的父标识确定，不能按日志到达顺序推断。

指标通常不保存每个样本的请求标识。若采集端、传输协议、存储和查询界面都支持示例样本（Exemplar），部分观测值可附带链路引用。示例样本只代表某次观测，并不等于计算所得的百分位值。

没有示例样本时，可以先限定异常时段和服务，再按路由模板及结果类别筛选日志，最后凭日志中的标识查找链路。若同一窗口包含多个版本，版本信息需要在各后端实际可查，不能只依赖应用配置中的声明。

```mermaid
flowchart LR
  A[FastAPI] -->|OTLP HTTP| B[Collector]
  B -->|链路| C[Tempo]
  D[Prometheus] -->|抓取指标| B
  A -->|标准输出| E[日志采集器]
  E -->|解析 JSON| F[Loki]
  G[Grafana] -->|查询时间窗口| D
  G -->|筛选事件| F
  G -->|查询 trace_id| C
```

图中箭头表示发送或查询的发起方向。Prometheus 主动抓取采集器暴露的指标，而应用主动向采集器发送数据。标准输出由独立日志采集器读取，因此仅配置两条 OTLP 管道不会自动把日志送入 Loki。

## 二、在应用进程内装配遥测组件

### 2.1 限定示例运行条件

以下示例使用 Python 3.11、单个 Uvicorn 工作进程和本机采集器。支付操作由异步等待模拟，不访问外部支付系统。两条分支分别生成成功和超时事件，用于核对关联字段，不用于测量网络性能。

安装命令采用一组固定的示例版本，便于区分稳定版 SDK 与插桩包的版本序列。部署到其他环境时还需检查框架、底层 ASGI 组件和导出器的依赖约束，不能把所有包强制改成同一个版本号。

```bash
python -m pip install fastapi==0.111.0 uvicorn==0.30.1 \
  opentelemetry-api==1.25.0 opentelemetry-sdk==1.25.0 \
  opentelemetry-exporter-otlp-proto-http==1.25.0 \
  opentelemetry-instrumentation-fastapi==0.46b0
python -m pip check
```

本节及下一节的五段 Python 代码按顺序组成同一个 `main.py` 模块。示例只使用显式装配，不再通过自动插桩启动器初始化第二套提供者。采集器配置见第五节。

### 2.2 统一服务身份与出口

资源描述发出遥测数据的实体。服务名用于跨实例聚合，版本用于区分代码变更，环境用于隔离测试与正式流量。示例中只有一个实例，且使用固定的实验环境名，便于在不同后端校对字段。

```python
from opentelemetry import trace, metrics
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter

base = "http://127.0.0.1:4318/v1"
resource = Resource.create({
    "service.name": "order-api",
    "service.version": "demo-1",
    "deployment.environment": "lab",
})
tp = TracerProvider(resource=resource)
tp.add_span_processor(BatchSpanProcessor(
    OTLPSpanExporter(endpoint=f"{base}/traces", timeout=3)
))
trace.set_tracer_provider(tp)
tracer = trace.get_tracer("orders.payment")
```

这里传入的是单个信号的完整 HTTP 地址。链路路径为 `/v1/traces`，指标路径为 `/v1/metrics`。若改用通用环境变量配置基础地址，需要核对导出器自动追加路径的规则，避免路径中出现两次版本前缀。

批处理器在 Span 结束后将记录放入队列，由后台线程导出。接口返回成功仅代表业务处理结束，不代表链路已写入存储。短时间内查不到记录时，首先需要区分队列尚未发送、导出失败和后端尚未建立索引。

### 2.3 配置计时单位与边界

支付阶段使用秒作为观测单位。直方图边界也以秒表示，其中 `0.8` 对应 800 毫秒。单位字段用于描述数值，传入毫秒数并声明单位为秒不会触发自动换算。

```python
from opentelemetry.sdk.metrics import MeterProvider
from opentelemetry.sdk.metrics.view import View, ExplicitBucketHistogramAggregation
from opentelemetry.sdk.metrics.export import PeriodicExportingMetricReader
from opentelemetry.exporter.otlp.proto.http.metric_exporter import OTLPMetricExporter

name = "app.order.pay.duration"
view = View(
    instrument_name=name,
    attribute_keys={"route", "result"},
    aggregation=ExplicitBucketHistogramAggregation(
        boundaries=(0.02, 0.05, 0.1, 0.2, 0.5, 0.8, 1.0, 2.0)
    ),
)
reader = PeriodicExportingMetricReader(
    OTLPMetricExporter(endpoint=f"{base}/metrics", timeout=3),
    export_interval_millis=5000,
)
```

视图按仪器名称匹配，只保留路由和结果两个观测属性。属性名白名单不能限制属性值的数量。若 `route` 接收完整请求路径，即使只允许一个属性名，仍然可能为每个订单建立独立序列。

### 2.4 绑定应用生命周期

提供者应在插桩组件获取仪器之前完成配置。显式调用 `instrument_app` 需要已经存在的应用实例，执行时机应早于应用开始处理请求。路由注册顺序本身不能保证遥测中间件处在所有中间件的最外层。

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI, HTTPException
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor

mp = MeterProvider(resource=resource, metric_readers=[reader], views=[view])
metrics.set_meter_provider(mp)
duration = metrics.get_meter("orders.payment").create_histogram(name, unit="s")

@asynccontextmanager
async def lifespan(app):
    try:
        yield
    finally:
        try:
            mp.shutdown(timeout_millis=5000)
        finally:
            tp.shutdown()

app = FastAPI(lifespan=lifespan)
FastAPIInstrumentor.instrument_app(app)
```

关闭阶段先停止接收新工作，再等待在途操作结束，最后关闭提供者。示例的嵌套清理逻辑使指标关闭失败时仍有机会关闭链路提供者。指标关闭的超时参数不构成整个进程退出的时间上限。

若部署方式采用预派生进程，带有后台线程的导出组件应在各工作进程内初始化。全局提供者通常只能设置一次，反复创建测试应用时可以复用进程级提供者，避免关闭后继续沿用同一个实例。

## 三、让业务事件指向具体支付尝试

### 3.1 在活动范围内取值

记录事件时需要读取当前业务 Span，而不是把 Span 对象的字符串表示写入日志。有效的链路标识格式化为 32 位小写十六进制，操作标识为 16 位，保留前导零才能与后端的固定长度字段匹配。

```python
import asyncio
import json
import time
from datetime import datetime, timezone
from opentelemetry.trace import Status, StatusCode

route = "/orders/{order_id}/pay"

def emit(result, elapsed):
    ctx = trace.get_current_span().get_span_context()
    event = {
        "ts": datetime.now(timezone.utc).isoformat(),
        "event": "payment.finished",
        "route": route, "result": result, "duration_s": elapsed,
        **{k: resource.attributes[k] for k in (
            "service.name", "service.version", "deployment.environment"
        )},
    }
    if ctx.is_valid:
        event.update(trace_id=f"{ctx.trace_id:032x}", span_id=f"{ctx.span_id:016x}")
    print(json.dumps(event), flush=True)
```

没有有效上下文的启动事件可以省略标识字段。全零值并不指向真实链路，将其作为公共检索键反而会把彼此无关的记录聚在一起。上下文有效也不代表链路已经采样或导出成功。

示例直接输出单行 JSON，便于观察事件内容。若使用异步日志队列，应在提交记录的线程内注入标识，再让消费线程序列化。消费线程通常没有原请求的活动上下文，延迟到格式化阶段才取值可能得到空结果。

### 3.2 对齐分支与观测次数

示例参数 `slow` 仅控制模拟分支。快速分支等待约 50 毫秒，慢速分支等待约 900 毫秒后模拟上游超时。等待时间由事件循环调度决定，实际观测值不一定恰好等于传给休眠函数的数值。

```python
@app.post(route)
async def pay(order_id: int, slow: bool = False):
    with tracer.start_as_current_span("payment.attempt") as span:
        start = time.perf_counter()
        await asyncio.sleep(0.9 if slow else 0.05)
        elapsed = time.perf_counter() - start
        result = "timeout" if slow else "ok"
        span.set_attribute("payment.result", result)
        if slow:
            span.set_status(Status(StatusCode.ERROR, "upstream_timeout"))
        duration.record(elapsed, {"route": route, "result": result})
        emit(result, elapsed)
    if slow:
        raise HTTPException(status_code=504, detail="upstream_timeout")
    return {"status": "paid"}
```

耗时来自单调性能计时器，事件时间来自带时区的墙上时钟。前者适合计算本进程内的间隔，后者适合跨系统检索。不同主机的性能计时器没有共同起点，不能用消费端读数减去生产端读数计算排队时长。

业务 Span 结束后才抛出 HTTP 异常，因而超时状态在业务范围内显式设置。服务端插桩负责处理入口响应。业务计时不含日志输出和响应编码，业务 Span 包含部分记录开销，入口 Span 还包含路由及框架处理。

两条正常执行完模拟等待的分支各记录一次观测。如果任务在等待期间取消，后续语句不会执行。需要统计取消时，可单独捕获取消异常、记录有限的结果类别并重新抛出，在统一的清理位置完成一次计时，避免重复计数。

### 3.3 核对三种请求结果

采集器就绪后，在模块所在目录执行 `python -m uvicorn main:app --workers 1`。以下请求均以本机端口 8000 为目标，使用 POST 方法，测试前提是没有其他客户端同时访问该实例。

| 请求路径 | 预期响应 | 业务事件 | 直方图新增观测 |
| --- | --- | --- | --- |
| `/orders/1/pay` | 200 | `ok` | 成功组加一 |
| `/orders/2/pay?slow=true` | 504 | `timeout` | 超时组加一 |
| `/orders/abc/pay` | 422 | 无 | 不变 |

第三条请求的订单号无法解析为整数，参数校验在执行路由函数之前失败。入口插桩仍能观察到请求，但业务函数没有创建子 Span。缺少支付事件符合程序控制流，不能据此认定日志丢失。

前两条请求的路由属性应完全相同，差异只体现在结果类别。按超时事件的两个标识检索时，命中的操作应为 `payment.attempt`。若命中的是入口 Span，常见原因是事件在业务上下文退出后才生成。

## 四、从直方图计算延迟与超时比例

### 4.1 核算序列数量

经典 Prometheus 直方图的每组标签需要多个累计桶、一个总次数和一个总和。示例有八个有限边界，加上正无穷桶，共有九条桶序列。若不计额外元数据，每组标签对应十一条时间序列。

假设同一路由出现一千个订单号，每个订单号都分别产生过成功和超时两类结果。按实际路径分组会产生两千组标签，即两万两千条序列。改为固定路由模板后只剩两组，共二十二条序列。

这个计算假设所有组合都出现过，且只有一个实例。实际基数取决于已经观测到的组合，不是各维度取值数量的简单乘积。加入版本、地区或实例维度时，还需评估发布期间新旧取值并存的影响。

订单号、原始异常文本和精确时间戳都不适合作为指标属性。未匹配路由的请求可以归入固定类别，避免随机路径不断新增序列。异常原因适合映射为超时、连接失败、拒绝等有限枚举。

### 4.2 解释桶内估算误差

假设一个窗口内有一千次支付尝试，其中九百八十次耗时不超过 0.5 秒，九百九十五次不超过 0.8 秒，其余五次超过 0.8 秒。按累计桶计算，超过阈值的比例为 `5 / 1000 = 0.5%`。

第九百九十个观测值落在大于 0.5 秒且不超过 0.8 秒的区间。经典直方图采用线性插值时，估算值为 `0.5 + (990 - 980) / (995 - 980) × 0.3 = 0.7` 秒。

若这十五次观测都集中在 0.51 秒附近，插值结果仍然是 0.7 秒。桶计数没有保存区间内的具体分布。因此，判断是否达到某个固定时限时，直接设置对应边界并计算达标占比，比先估算百分位再与阈值比较更直接。

同样需要检查最高有限边界。若目标分位落在正无穷桶内，经典直方图的分位函数返回次高桶的上界。曲线长期停留在两秒并不能证明所有慢请求都在两秒内完成。

### 4.3 汇总多个实例的观测

以下查询假设导出端把点号转换为下划线，并按秒追加单位后缀。具体名称及标签以采集器抓取端点实际暴露的文本为准。查询范围假设只包含实验服务，混合环境需要额外限定来源。

```promql
histogram_quantile(
  0.99,
  sum by (route, le) (
    rate(app_order_pay_duration_seconds_bucket[5m])
  )
)
```

先按原始序列求速率，便于识别各实例的计数器重置。随后按路由和桶上界聚合，再计算百分位。若先求每台实例的百分位再取平均，低流量实例与高流量实例会得到相同权重，而且分位值本身无法还原合并分布。

查询未保留 `result`，表示成功与超时共同参与分位计算。若目标是成功支付的响应速度，需要在选择器中限定成功组，并单独展示超时占比。否则慢请求转为失败时，成功组的延迟下降可能被误读为整体改善。

超时比例可以用超时组的 `_count` 增长速率除以全部结果的 `_count` 增长速率。分子和分母应采用相同的窗口与路由分组。没有请求时分母为零，此时没有可定义的比例，不应显示为百分之百成功。

新标签组合第一次出现时，抓取到的首个计数可能已经是非零值。只有一个采样点时无法计算速率。验证低流量示例可先生成两类观测，等待基线抓取完成，再重复测试并比较累计值的前后差额。

## 五、配置采集管道与数据保留策略

### 5.1 构建可检查的本机管道

以下配置适用于包含 `debug` 和 `prometheus` 导出器的 Collector Contrib 发行版。组件与应用处于同一网络命名空间，接收器和抓取端点仅监听回环地址。调试导出器用于查看链路内容，不提供历史查询。

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 127.0.0.1:4318
processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 256
    spike_limit_mib: 64
  batch:
    send_batch_size: 512
    send_batch_max_size: 1024
    timeout: 2s
exporters:
  debug:
    verbosity: detailed
  prometheus:
    endpoint: 127.0.0.1:8889
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [debug]
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [prometheus]
```

采集器加载配置后，链路可从调试输出核对，指标可从 `127.0.0.1:8889/metrics` 核对。执行时间窗口查询还需要 Prometheus 将该地址纳入抓取目标。应用的五秒导出周期与采集器的批处理等待时间都可能影响首次可见时间。

接入图中的存储架构时，链路管道应改用指向 Tempo 接收端的导出器。应用日志则由日志采集器解析顶层字段并发送至 Loki。若应用与采集器位于不同容器且不共享网络，回环地址指向各自容器，需要改用可达的服务地址。

批处理的发送阈值是触发条件，不是批次硬上限。示例达到 512 条即可触发发送，最大条数由另一个参数限制。即使条数相同，包含大量属性的记录也可能占用更多字节，因此还需检查接收端的消息大小限制。

内存限制器按配置周期检查占用，示例软限制为 `256 - 64 = 192` MiB。超过软限制后可能拒绝接收新数据，上游能否恢复取决于重试与缓冲能力。该机制不能替代容器内存限制，也无法消除检查间隔内的突发分配。

### 5.2 区分头部与尾部采样

头部采样在创建 Span 时作出决定，此时通常还不知道请求是否会超时。基于父级的采样器会根据父上下文选择策略，根链路的比例设置不能直接解释所有入站请求的采样结果。

假设十条独立根链路最终都发生超时，每条按十分之一的概率独立采样。全部漏采的概率是 `0.9^10`，约为 34.9%。即使后续采集器保留收到的全部错误，也无法恢复应用从未导出的记录。

| 策略 | 决策依据 | 可减少的开销 | 主要限制 |
| --- | --- | --- | --- |
| 根链路比例采样 | 新链路标识 | 应用记录与发送成本 | 决策时不知道最终结果 |
| 全量发送后尾采样 | 已到达的状态与时长 | 后端长期存储成本 | 采集器需要暂存待决策数据 |
| 头采样后再尾采样 | 已通过头采样的子集 | 两段管道的部分负载 | 错误留存受前置筛选限制 |

若目标是尽可能保留错误和长耗时链路，需要让相关服务先记录并导出候选数据，再在采集器链路管道中执行尾部决策。上面的本机配置没有启用尾采样，便于先验证字段与父子关系。

状态策略读取的是 Span 状态，不是日志文本中的错误级别。业务拒绝可能对应成功的 HTTP 响应，若需要保留这类链路，可按业务属性建立独立策略，而不必把所有预期拒绝都标记成系统异常。

### 5.3 估算等待窗口容量

假设每秒新增两千条链路，决策前平均等待十秒，稳定流量下大约同时存在两万条待决策链路。若每条在窗口内平均收到六个 Span，每个按一千字节净载荷估算，仅记录内容就约占一亿两千万字节。

该估算不含索引、对象分配、发送队列和运行时开销。窗口过短时，异步消费者的错误记录可能在决策后才到达；窗口过长时，积压数量随等待时长增长。选择窗口应参考首末记录到达采集器的时间差，而非只看接口耗时。

多副本部署需要按链路标识把同一条链路的记录送至同一个决策实例。按轮询分发可能让入口与错误子操作分别落到不同实例。扩缩容改变路由映射时，还要观察未完成链路被拆分的比例。

尾采样会改变存储中成功与失败样本的构成。若保留所有错误而只保留少量成功记录，从留存链路计算的错误率会偏高。应用直接记录的业务直方图不依赖链路是否留存，适合用于总体比例计算。

## 六、跨越协程线程和消息队列的上下文

### 6.1 确认上下文复制时机

Python 的异步任务通常在创建时复制当前上下文。若创建任务发生在支付 Span 退出之后，新任务可能继承仍在活动的入口 Span。此时链路标识相同，父操作却不同，检查是否关联时需要同时核对父标识。

`asyncio.to_thread` 会传播上下文，但其返回值是协程对象。仅创建该对象并不会立即执行复制逻辑。若需要在特定业务范围内捕获上下文，可以在该范围内直接等待调用，或在该范围内把协程调度为任务。

直接通过普通线程池提交函数时，可在提交前执行 `ctx = contextvars.copy_context()`，再调用 `pool.submit(ctx.run, fn, arg)`。每次提交都应单独复制，避免多个线程同时进入同一个上下文对象。

FastAPI 的后台任务在响应发送后执行。注册任务时活动的业务 Span 到执行时可能已经结束。需要保留注册时父关系的场景，可以在注册时保存上下文，执行时创建新的子 Span，不再向已结束的父操作追加属性。

### 6.2 用标准载体传递父关系

跨进程传递不能依赖内存里的上下文对象。采用默认的 W3C 链路传播格式时，生产端向消息属性写入 `traceparent`，必要时还包含 `tracestate`。消费端通过匹配的传播器提取上下文，而不是直接拼接几个业务字段。

```python
from opentelemetry.trace import SpanKind
from opentelemetry.trace.propagation.tracecontext import TraceContextTextMapPropagator

propagator = TraceContextTextMapPropagator()

def publish(send, body):
    with tracer.start_as_current_span("payment.send", kind=SpanKind.PRODUCER):
        headers = {}
        propagator.inject(headers)
        send(body, headers)

def consume(handle, body, headers):
    parent = propagator.extract(headers)
    with tracer.start_as_current_span(
        "payment.consume", context=parent, kind=SpanKind.CONSUMER
    ):
        handle(body)
```

这段独立示例假设发送函数和处理函数均为同步调用，消息属性为字符串字典。若客户端使用字节键值对，需要在边界完成编码转换。异步客户端则应在操作范围内等待发送完成，否则计时可能只覆盖协程对象的创建。

一条消息对应一次处理时，可以采用示例中的单一父关系。批量消费多条独立消息时，一个 Span 只能有一个直接父级，适合使用多个链接引用各消息的上下文，避免错误地把整批消息归入首条消息所属链路。

对于长时间排队的任务，另起消费链路并链接原始生产上下文，可以使消费侧独立采样。原链路和消费链路此时具有不同标识，检索需要后端支持链接查询，不能再假设一次标识搜索就能覆盖全部处理过程。

### 6.3 控制传播与日志边界

链路标识用于关联，不具备身份认证能力。外部请求可以携带自行生成的传播头，网关应明确哪些来源允许沿用父级决策。涉及租户隔离和访问控制时，仍然需要使用经过验证的身份信息。

示例只传播链路上下文，不额外传播业务行李字段。若启用 `baggage`，需要限制字段、长度和出站目的地。即使某个业务值允许在内部查询，也不代表允许随所有外部调用继续转发。

日志事件采用字段白名单，仍需单独检查自动插桩生成的地址、异常描述和访问日志。完整查询字符串可能含敏感参数，删除某个顶层属性并不能清除已嵌入文本的内容。调试导出器同样属于数据输出路径。

## 七、按信号路径验证关联结果与缺口

### 7.1 从检索结果反查配置

在 Grafana 中，日志到链路的跳转可由 Loki 数据源的派生字段配置完成，将提取出的标识传给 Tempo 数据源。反向查询需要在链路数据源中另外配置服务标签映射、时间范围和日志过滤条件。

链路标识适合作为日志内容或结构化元数据，不适合作为每条日志流的索引标签。先按服务和环境缩小查询范围，再解析事件字段，可以避免每个请求都创建独立日志流。

| 可观察现象 | 首先核对 | 区分原因的办法 |
| --- | --- | --- |
| 日志有效但链路查不到 | 采样与导出路径 | 对照调试输出和后端接收记录 |
| 链路存在但日志为空 | 事件时间与字段映射 | 先按服务查原始行，再逐项增加过滤条件 |
| 入口存在但业务操作缺失 | 路由执行条件 | 比较参数校验失败与正常支付的请求 |
| 指标存在但分位查询为空 | 抓取样本数与桶标签 | 检查原始桶序列和窗口内有效点数 |
| 同一业务事件出现两次 | 采集路径与处理器 | 比较原始输出次数和后端记录次数 |

服务资源字段不一定自动成为每个指标的普通标签。部分导出器会把资源信息放入单独的目标信息序列，或者映射为作业和实例标签。跨后端筛选前需要核实最终字段名及其取值，避免把映射缺失误诊为数据丢失。

### 7.2 验证重启与数据完整性

多进程分别维护累计计数。若两个进程导出完全相同的序列身份，接收端可能把交替到达的累计值解释成重置。应保证写入端具有可区分的实例身份，并确认身份在转换后仍然保留，再在查询侧聚合。

可用固定输入验证：先让成功组和超时组都有可见的基线，再依次发送八次快速请求、两次慢速请求和一次非法订单号请求。假设没有重试、取消或重启，业务观测应增加十次，超时占比为五分之一，入口共收到十一次请求。

重复试验时，在最后一次请求返回后触发正常关闭，比较应用事件、采集器收到的业务 Span 和直方图累计增量。比较链路数量时只统计指定业务操作，避免把框架生成的发送、接收等附加 Span 也算成支付尝试。

若指标增量不足，先核对最后一轮导出是否到达采集器，再检查抓取是否发生在序列失效之前。若仅链路缺失，则查看采样标记、批处理队列和导出错误。两条管道的发送周期不同，不能用同一瞬间的查询结果判断最终完整性。

正常关闭允许导出器处理缓冲数据，强制终止则可能跳过整个清理阶段。容器终止宽限期还需覆盖摘流、在途请求、后台任务和导出重试。最终判断依据是各阶段实际完成的记录数，而不是某个超时参数本身。
