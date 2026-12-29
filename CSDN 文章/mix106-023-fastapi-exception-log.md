# FastAPI 全局异常处理实战：错误日志与响应关联

> 凌晨两点，支付回调接口突然大面积返回 500，线上日志里却只留下一行干巴巴的 `Internal Server Error`。
> 值班排查整整花了 47 分钟，最后才在不会被关联的原始栈里定位到 Redis 连接池耗尽。
> 这篇文章复盘我如何重构 FastAPI 全局异常处理链路，让错误响应与结构化日志在同一个请求下双向可追。

去年双十一预热期间，我们的订单回调服务在晚高峰触发了 12 分钟抖动，监控面板上 5xx 比例从 0.02% 直接冲到 18%。最让人抓狂的不是故障本身，而是收到告警后根本不知道是哪条业务请求、哪个下游依赖出了岔子。

默认的异常兜底机制在开发环境看着省心，一旦放进多实例、多中间件的生产集群，响应体和日志之间就像隔了一堵墙。为了彻底补上这块短板，我带着团队花了两周时间重做了全局异常治理。

## 一、一次故障引出的日志断层

### 1.1 现场还原与统计偏差

当晚的支付回调服务每天承载约 180 万次请求，部署在 8 个 Pod 上。故障发生时，网关侧统计到的 500 错误有两万多次，但业务应用日志里能匹配到的完整 Traceback 不到 900 条。

剩下的报错全部被 Starlette 默认异常处理吞掉，只输出了一句笼统的文本响应。更糟的是，当时没有统一的请求编号，运维只能靠时间戳粗略对账，经常把不同机器上的错误日志张冠李戴。

我们把当时保留的部分日志导出来复盘，发现真正导致雪崩的根因其实只有两个。第一是上游并发突增导致 Redis 连接池等待超时，第二是下游对账接口偶发返回了非预期结构，触发 `KeyError` 后没有被降级。

事后核对配置，连接池上限只有 128、获取超时 2 秒，而当时瞬时并发冲到了 900 多，几乎所有线程都卡在等待 Redis 连接上。如果当时代码里能带上连接池等待耗时与下游名称，值班同学根本不用翻 47 分钟源码。

### 1.2 默认处理暴露的短板

FastAPI 默认的 `ServerErrorMiddleware` 对未捕获异常只返回纯文本 `Internal Server Error`，而且默认行为是在响应发送后再把异常重新抛给 ASGI 服务器。这个过程很容易丢掉业务附带的上下文字段。

相比之下，客户端参数错误虽然会返回结构化 JSON，但默认格式里既没有错误码，也没有请求 ID。前端拿到 422 之后只能自己解析一堆嵌套路径，客服也拿不到可向用户复述的提示文案。

### 1.3 重建设计目标与边界

我给这次重构定了四条硬边界，避免过度包装把问题搞复杂。第一，任何 500 响应必须同时携带 `request_id` 和 `error_code`，且严禁暴露内部堆栈。

第二，同一请求的响应体、应用日志、访问日志必须共享同一个关联标识。第三，业务异常和系统异常的日志级别、告警通道要严格区分。第四，新增全局处理器带来的吞吐损耗控制在 3% 以内。

| 维度 | 重构前默认行为 | 重构后目标标准 | 验收口径 |
| --- | --- | --- | --- |
| 错误响应格式 | 500 纯文本，422 嵌套列表 | 全量统一 JSON 契约 | 字段齐全且无堆栈 |
| 请求追踪能力 | 仅依赖时间戳猜测 | 全链路共享 `request_id` | 日志与响应 100% 匹配 |
| 敏感信息控制 | 异常栈可能直出响应 | 响应脱敏、日志分级裁剪 | 通过安全扫描 |
| 告警精准度 | 裸文本告警易风暴 | 按错误码分类聚合降噪 | 误报率低于 2% |

## 二、异常体系与统一错误契约

### 2.1 业务异常与系统异常分层

在动手写处理器之前，我先在项目里划出了一条清晰的异常继承线。所有自定义异常都继承自 `AppError`，并强制要求携带对外可公开的 `code`、`http_status`、`message` 以及用于内部排错的 `log_level`。

业务侧主动抛出的参数不合法、库存不足、重复提交，统一归为 `BizError`，HTTP 状态码多为 400 或 409。只有在体系完整的前提下，异常处理器才能一眼分清该返回什么结构、该打什么级别日志。

```python
from enum import Enum

class ErrCode(str, Enum):
    BAD_PARAM = "PARAM_INVALID"
    DEP_TIMEOUT = "DEPENDENCY_TIMEOUT"
    INTERNAL = "INTERNAL_ERROR"

class AppError(Exception):
    def __init__(self, code: ErrCode, msg: str, status: int = 400, log_level: str = "warning", detail: dict | None = None):
        super().__init__(msg)
        self.code, self.msg, self.status = code, msg, status
        self.log_level, self.detail = log_level, detail or {}

class DependencyTimeoutError(AppError):
    def __init__(self, dep: str):
        super().__init__(ErrCode.DEP_TIMEOUT, "服务暂忙，请稍后重试", 503, "error", {"dep": dep})
```

### 2.2 统一错误响应数据结构

对外的响应体只保留四个核心字段：`code`、`message`、`request_id` 和 `timestamp`。如果确实需要字段级校验提示，就把细节放进可选的 `errors` 数组，固定长度上限为 5 条。

这样做的好处是所有前端页面共用一套拦截器。只要 HTTP 状态码大于等于 400，前端就能直接读取 `message` 弹提示，同时把 `request_id` 打到错误埋点里，用户反馈时复制这串号即可直达排错现场。

为什么把校验明细卡在 5 条而不是全量返回？我们在灰度时发现，有批量导入接口一次提交 200 条坏数据，回吐 200 条错误会让响应体膨胀到 18 KB，既拖慢移动端弱网解析，也把移动端日志 SDK 撑爆。截断前 5 条并附带总数提示，兼顾体验与带宽。

### 2.3 响应字段脱敏与裁剪

很多团队习惯把 `str(exc)` 直接塞进生产响应，这是极其危险的。一次数据库连接失败，报错里常常带着内网 IP、库名甚至账号前缀。

我专门写了一个白名单映射：对外的 `message` 只能来自异常定义里预设的文案，系统未捕获异常一律返回统一的“系统内部错误”。内部诊断信息只进日志，不进 HTTP 响应体。

业务通用的 JSON 与日志结构在下面的对照里就能看得很清楚，字段命名必须保持完全一致，方便前端和日志平台做联合检索。

```json
{
  "response": {
    "code": "DEPENDENCY_TIMEOUT",
    "message": "服务暂忙，请稍后重试",
    "request_id": "req-7f9c2a184e8b4d10",
    "timestamp": "2026-12-28T02:11:09Z",
    "errors": []
  },
  "log_event": {
    "event": "exception_caught",
    "request_id": "req-7f9c2a184e8b4d10",
    "path": "/api/v2/pay/callback",
    "error_code": "DEPENDENCY_TIMEOUT",
    "http_status": 503,
    "latency_ms": 2014,
    "exc_type": "RedisConnectionError",
    "dep": "redis-pay-pool"
  }
}
```

## 三、全局处理器注册与执行顺序

### 3.1 四类异常的捕获链路

FastAPI 底层基于 Starlette，异常处理分为请求级中间件和路由级处理器两层。如果不把顺序理清楚，很容易出现自定义处理器根本不生效的怪现象。

我把入站到出站的异常兜底拆成四道防线：路由内业务异常、框架校验异常、HTTP 异常、以及最后兜底的未捕获异常。每一层都单独注册处理器，避免依赖默认逻辑。

```mermaid
flowchart TD
    A[HTTP 请求进入] --> B[RequestID 中间件注入上下文]
    B --> C[路由业务逻辑执行]
    C -->|抛出 AppError| D[app_exception_handler]
    C -->|抛出 RequestValidationError| E[validation_handler]
    C -->|抛出 StarletteHTTPException| F[http_exception_handler]
    C -->|未知 Exception| G[unhandled_handler]
    D --> H[记录结构化错误日志]
    E --> H
    F --> H
    G --> H
    H --> I[生成统一 JSON 响应]
    I --> J[中间件清理上下文并写访问日志]
```

### 3.2 装饰器与中间件差异

新手最容易踩的坑，是把捕获逻辑写在 `BaseHTTPMiddleware` 里。虽然它能捕获异常，但会破坏流式响应和后台任务，高并发下还会增加额外协程切换开销。

正确做法是用 `app.add_exception_handler` 注册函数处理器，让 Starlette 的 `ExceptionMiddleware` 在调用栈层直接拦截。中间件只负责注入和清理 `request_id`，绝不在中间件内部吃掉业务异常。

还要注意 FastAPI 的依赖注入异常：像 `Depends()` 里抛出的自定义 `AppError`，依然会正常冒泡到路由级异常处理器，但如果直接在依赖里写裸 `except Exception` 返回 200，就会把后面整条链路彻底绕开。

### 3.3 覆盖默认校验错误格式

Pydantic 默认抛出的 `RequestValidationError` 会把 `url`、`input` 和原始类型标签全部吐到前端，既冗长又不安全。我专门覆盖了校验异常处理器，把错误路径压缩成 `body.items[0].qty` 这种简洁格式。

值得注意的是，像“参数类型错误”这种用户侧输入问题，日志级别不该是 `error`，而应该降到 `info` 或 `warning`。否则一旦恶意脚本扫接口，告警系统立刻会被 422 刷屏。

```python
from fastapi import FastAPI, Request
from fastapi.exceptions import RequestValidationError

def register_core(app: FastAPI) -> None:
    @app.exception_handler(AppError)
    async def on_app(req: Request, exc: AppError):
        log_event(exc.log_level, req, exc.code.value, exc.status, exc.detail)
        return resp_json(req, exc.code.value, exc.msg, exc.status)

    @app.exception_handler(RequestValidationError)
    async def on_val(req: Request, exc: RequestValidationError):
        errs = [{"loc": ".".join(map(str, e["loc"])), "msg": e["msg"]} for e in exc.errors()[:5]]
        log_event("warning", req, "PARAM_INVALID", 422, {"errors": errs})
        return resp_json(req, "PARAM_INVALID", "请求参数有误", 422, errs)
```

把业务异常与参数校验单独放在第一组处理器，是因为它们的响应结构最明确，且参数错误绝对不能触发紧急告警。

真正兜底的框架路由异常和未知系统异常则放在第二组，所有未预见异常都必须统一收敛为 500 并保留完整诊断对象。

```python
from starlette.exceptions import HTTPException as HTTPExc

def register_fallback(app: FastAPI) -> None:
    @app.exception_handler(HTTPExc)
    async def on_http(req: Request, exc: HTTPExc):
        code = "NOT_FOUND" if exc.status_code == 404 else f"HTTP_{exc.status_code}"
        log_event("info", req, code, exc.status_code)
        return resp_json(req, code, str(exc.detail), exc.status_code)

    @app.exception_handler(Exception)
    async def on_err(req: Request, exc: Exception):
        log_event("error", req, "INTERNAL_ERROR", 500, exc=exc)
        return resp_json(req, "INTERNAL_ERROR", "系统内部错误，请稍后重试", 500)
```

## 四、请求上下文与全链路关联标识

### 4.1 上下文变量的透传方案

要在任意深度的 Service、Repository 层里随时拿到 `request_id`，最轻量的办法是使用 Python 标准库的 `contextvars.ContextVar`。它天然适配 asyncio 协程上下文，彼此并发请求之间互不串号。

我还在入口做了两层兼容：网关如果已经透传了合法的 `X-Request-Id`，就直接复用这 16 位十六进制串；如果没有，则由应用侧用 `uuid4().hex[:16]` 兜底生成。

### 4.2 关联标识生成与透传

除了 `request_id`，调用下游 RPC 或 HTTP 接口时，我们也会把同一个 ID 放进请求头里。这样当下游返回 503 时，日志平台按这个 ID 一查，上下游三跳的耗时和错误原因能一次拼齐。

如果是在离线任务或消息消费场景里没有 HTTP 请求头，也会在任务开始处手动调用同一套 `new_request_id()`，保证整个系统只有一套关联标准。

另外，对于 FastAPI 的 `BackgroundTasks`，异步任务是在响应发出之后才执行的，如果不提前快照当前上下文 ID，任务里抛出的异常就会丢失来源。我要求任务入队前显式拷贝一次 `rid`，既能追踪定时回调，也不会阻塞主响应。

### 4.3 中间件清理防上下文泄漏

`ContextVar` 虽然协程安全，但如果忘记在请求结束时重置，在连接复用或异常退出分支里会有残留风险。我统一在 `try...finally` 的 `finally` 段执行 reset，并且记录中间件本身的处理耗时。

这里还有一个细节要留意：当请求体很大时，不要在中间件里提前把 `await request.body()` 读完。只记 `content_length` 和必要的业务路由元数据，避免双倍内存占用。

```python
import uuid
from contextvars import ContextVar
from fastapi import Request
from starlette.middleware.base import BaseHTTPMiddleware

req_id_var: ContextVar[str] = ContextVar("request_id", default="-")

class RequestIDMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        raw = request.headers.get("x-request-id", "").strip()
        rid = raw if len(raw) == 16 and all(c in "0123456789abcdef" for c in raw) else uuid.uuid4().hex[:16]
        token = req_id_var.set(rid)
        request.state.request_id = rid
        try:
            resp = await call_next(request)
            resp.headers["X-Request-Id"] = rid
            return resp
        finally:
            req_id_var.reset(token)
```

这里我专门校验了上游传来的 `X-Request-Id` 格式：长度必须为 16 位小写十六进制。以前直接信任外部请求头，曾遇到带换行符的恶意头导致日志注入和解析错行，加上白名单校验后彻底堵住了这个口子。

## 五、结构化错误日志与响应关联

### 5.1 日志字段映射与截断规则

早期我们用普通文本日志，排查一个字段靠正则表达式拼凑，遇到换行直接断行。重构后全面切到 JSON Lines 结构化输出，每个日志事件固定包含 9 个基础键。

为了防止一条超长 SQL 或超大字典把磁盘打爆，我对扩展字段做了硬上限控制：字符串截断到 1024 字符，`detail` 字典序列化后不超过 2 KB，超限部分直接标注省略长度。

在高流量场景下，我们还引入了分级采样策略：所有 5xx 与 503 错误 100% 落盘且同步通知告警，而用户侧 4xx 只按 10% 比例抽样写详细日志，其余只做计数器累加。这样既没丢掉异常全貌，又把日志存储成本压低了近 40%。

| 字段名 | 类型 | 示例值 | 用途说明 |
| --- | --- | --- | --- |
| `request_id` | string | `req-7f9c2a184e8b4d10` | 主关联键，串起响应与全链路日志 |
| `error_code` | string | `DEPENDENCY_TIMEOUT` | 告警聚合与分类统计主维度 |
| `http_status` | int | `503` | 区分客户端错误与服务端异常 |
| `latency_ms` | int | `2014` | 排查慢请求触发超时的关键依据 |
| `exc_summary` | string | `RedisConnectionError: pool full` | 截断后的异常首行，便于聚合 |

### 5.2 堆栈过滤与敏感信息脱敏

结构化日志里需要保留异常堆栈时，不能整段原样输出，否则每行换行符会把日志平台解析器搞崩。我统一把 `traceback.format_exception` 转成字符串列表或带转义的字符串写入 `stack` 字段。

同时加上正则脱敏层，匹配手机号、身份证号、`password`、`token`、`authorization` 等敏感键值对，替换为 `***`。上线前我们用真实脱敏样本跑过回归，确保 100% 过滤不留死角。

```yaml
# logging_config.yaml - structlog + logging 桥接配置
formatters:
  json_fmt:
    class: pythonjsonlogger.jsonlogger.JsonFormatter
    format: "%(asctime)s %(levelname)s %(name)s %(request_id)s %(message)s"
filters:
  inject_trace: { class: app.logging_utils.ContextTraceFilter }
  redact_secret:
    class: app.logging_utils.SecretRedactorFilter
    mask_keys: ["password", "token", "authorization", "phone"]
handlers:
  stdout:
    class: logging.StreamHandler
    formatter: json_fmt
    filters: [inject_trace, redact_secret]
root: { level: INFO, handlers: [stdout] }
```

### 5.3 响应体与日志双向追查

横向定位靠日志平台检索，纵向排查则靠数据库归档与聚合表。我们把 500 与 503 级别的错误事件异步写入独立的 `error_events` 表，保留 30 天，方便事后做按错误码的分钟级趋势分析。

注意这条写入路径一定要用非阻塞队列或后台协程，队列满时直接丢弃次要字段而非阻塞主请求。日志系统是用来救火的，绝不能因为它自身卡顿反过来拖垮业务接口。

```sql
-- 按 5 分钟窗口聚合 500/503 错误分布
SELECT
  DATE_FORMAT(created_at, '%Y-%m-%d %H:%i') AS bucket,
  error_code,
  COUNT(*) AS err_cnt,
  AVG(latency_ms) AS avg_ms,
  MAX(latency_ms) AS max_ms
FROM error_events
WHERE created_at >= NOW() - INTERVAL 30 MINUTE
  AND http_status >= 500
GROUP BY bucket, error_code
ORDER BY bucket DESC, err_cnt DESC;

SELECT request_id, path, error_code, http_status, latency_ms, exc_summary
FROM error_events
WHERE request_id = 'req-7f9c2a184e8b4d10'
ORDER BY created_at ASC;
```

## 六、高频异常分类治理与降噪

### 6.1 参数校验错误的归并

上线初期，参数错误每天能产生 4 万多条日志，几乎把真正需要关注的 500 淹没了。我们把 422 校验失败的日志级别降到 `warning`，并在告警规则里只统计同一 `request_id` 或同一 IP 的聚合峰值。

针对高频刷接口的异常客户端，我们在网关层加了 1 分钟 120 次的滑动窗口限流，触发限流后直接返回 429 并携带 `RATE_LIMITED` 错误码，不再把垃圾请求放大到应用层写错误日志。经过这轮治理，有效告警信噪比从 6:1 提升到了 82:1。

同时对前端暴露的常见错误做了错误码细拆，比如 `PARAM_INVALID` 与 `FILE_TOO_LARGE` 分开计数，这样研发一眼能看出是接口文档有问题，还是用户传了超大附件触发了网关拦截。

### 6.2 下游依赖超时与熔断日志

针对第三方接口或 Redis、MySQL 这类基础组件的异常，我要求所有封装层在抛错前必须附带 `dep` 和 `timeout_ms` 两个标签。这样一旦超时激增，不需要翻代码就能判断是不是某条链路卡死。

如果依赖连续 30 秒超时数超过 50 次，日志里会额外打一条 `circuit_open` 事件，并临时把对外文案统一成 503 降级提示。相比直接让线程池堆满，提前熔断能让核心兜底逻辑保持可用。

### 6.3 告警阈值与分级策略

告警最怕“狼来了”。我把原本按单条 error 日志触发的规则全部推翻，改成按错误码分组、5 分钟滚动窗口计算占比和绝对量。

对于业务主动抛出的 4xx 类 `AppError`，只在错误率环比暴涨 3 倍时才发企业微信通知。对于未捕获异常导致的 500，只要连续 2 分钟内超过 20 次就立即电话呼叫值班同学。

```text
告警分级规则模板（环境：prod / 窗口：5m）
[P0 紧急电话]
  error_code == "INTERNAL_ERROR" AND count(5m) >= 20
  OR http_status == 503 AND rate(5m) >= 5%

[P1 即时群消息]
  error_code == "DEPENDENCY_TIMEOUT" AND avg_latency_ms >= 1500 AND count(5m) >= 50
  OR 任意 5xx 同比昨日同时段暴涨 >= 3x

[P2 日报汇总 / 不自动呼叫人]
  error_code == "PARAM_INVALID"（仅统计 Top10 路径，去重至分钟粒度）
```

## 七、验证测试与灰度上线复盘

### 7.1 异常分支单测覆盖清单

改造完成后，我们为所有异常路径补齐了自动化集成测试，不只看返回状态码和 JSON 字段，还用 `caplog` 断言了三条关键约束：日志必须带同一个 `request_id`、级别必须命中预期、敏感字段绝不能出现在日志输出里。

其中最容易被忽略的测试项，是“全局处理器自身抛错”的场景。例如构造一个无法序列化的 `extra` 对象，验证兜底逻辑不会因为写日志失败而在异常处理里二次崩溃。

```bash
#!/usr/bin/env bash
set -euo pipefail
pytest tests/test_exception_handlers.py -vv --tb=short
python scripts/verify_log_contract.py \
  --sample-log logs/app_test.jsonl \
  --required-keys request_id error_code http_status latency_ms \
  --forbid-pattern "password|traceback_in_body|Internal Server Error"
```

### 7.2 压测前后的指标对比

压测使用 4 核 8G 容器、模拟混合业务流量（60% 正常请求、25% 参数错误、15% 依赖超时），对比重构前后关键指标。结果比我们预期还好，因为统一异常分支省掉了 FastAPI 默认的重复格式化开销。

唯一增加的是单请求不到 0.15 毫秒的 JSON 序列化损耗，但在 1200 QPS 压测下整体 P99 延迟反而下降了 6 毫秒，主要是之前高并发 500 时默认异常栈拼接带来了明显抖动。

压测期间我们还发现，如果异常堆栈字符串超过 8 KB，Eloq 日志采集侧的 JSON 解析吞吐会掉三成。因此我在日志处理器里把 `stack` 限制在最近 20 帧以内，并开启 zstd 压缩传输，单实例日志磁盘占用每天仅增加 420 MB，完全落在预算之内。

| 指标项 | 重构前 | 重构后 | 变化幅度 | 结论 |
| --- | --- | --- | --- | --- |
| 单次异常处理耗时 | 2.4 ms | 0.18 ms | 下降 92.5% | 稳定可控 |
| 接口整体 P99 延迟 | 148 ms | 142 ms | 下降 4.1% | 无性能回退 |
| 故障平均定位时长 | 47 min | 6 min | 下降 87.2% | 达到目标 |
| 线上有效告警误报率 | 14.6% | 1.3% | 下降 91.1% | 噪音大幅收敛 |

### 7.3 灰度发布与回滚方案

考虑到全局异常处理器影响所有接口，我们没有一把全量推上去。而是先包一层灰度开关 `EXCEPTION_CONTRACT_V2`，按白名单让 10% 的核心流量进入新链路，连续观察 48 小时无异常后再扩到 50% 和 100%。

回滚路径同样保留了兜底：旧版中间件代码在灰度期不删，一旦新处理器出现兼容性事故，只需将配置中心开关切回关闭并滚动重启，2 分钟内即可完全恢复到原版本。

## 八、避坑总结与上线前检查

### 8.1 六个高频坑对照表

这次重构踩过的坑不算少，我整理成下表，供准备做同类改造的团队直接避雷。

| 序号 | 高频坑点 | 典型症状 | 根因定位 | 落地规避方案 |
| --- | --- | --- | --- | --- |
| 1 | 异步后台任务抛错 | 响应已发日志却丢 | 异常脱离请求栈无上下文 | 任务入队前快照 `request_id` 并显式传入 |
| 2 | 中间件内吞异常 | 全局处理器不触发 | `BaseHTTPMiddleware` 拦截层级错位 | 仅用异常处理器兜底，中间件只做透传清理 |
| 3 | `ContextVar` 未重置 | 并发请求 ID 串号 | `finally` 漏调 `reset(token)` | 严格成对使用 `set` 与 `reset` |
| 4 | 堆栈直写响应体 | 泄露表名与内网 IP | 把 `str(exc)` 当用户提示 | 对外文案白名单，诊断信息只进日志 |
| 5 | 序列化二次崩溃 | 错误日志突然消失 | `extra` 含不可 JSON 序列化对象 | `default=str` 兜底并限长 2 KB |
| 6 | 422 校验刷爆告警 | 真 500 被掩盖 | 用户输入错误误判为系统故障 | 校验错误降级 `warning` 并按路径聚合 |

### 8.2 上线前完整检查清单

在把全局异常处理器推到生产前，我要求团队逐项打勾，未通过任意一项都不允许合并发布。

| 检查项 | 核查动作 | 通过标准 | 责任人 |
| --- | --- | --- | --- |
| 响应契约统一 | 遍历 4xx/5xx 分支抓包 | `code/message/request_id` 齐全 | 后端研发 |
| 响应头透传 | 检查网关头与响应头 | `X-Request-Id` 原样透传 | 网关工程师 |
| 堆栈脱敏 | 注入含密钥的模拟异常 | 日志与响应均无明文密钥 | 安全与研发 |
| 上下文隔离 | 200 并发压测并抽样 | 无跨请求串号且无内存泄漏 | 测试工程师 |
| 告警分级验证 | 触发 P0/P1 演练 | 电话与群消息按预期送达 | 值班 SRE |
| 回滚演练 | 开关切回旧链路验证 | 2 分钟内恢复且无脏数据 | 发布负责人 |

### 8.3 后续演进与可观测闭环

完成这次改造后，我把异常处理链路接入了 OpenTelemetry 的 Span 事件里，所有 5xx 请求都会自动附带 `error.code` 标签。现在前端只要报障，运营复制 `request_id` 一粘贴，排障面板立刻把请求参数、下游耗时和错误日志按时间轴铺开。

回头来看，全局异常处理绝不只是写几个 `try...except` 把页面变好看。真正决定线上排障效率的，是异常体系、上下文隔离和结构化日志三者的严密咬合。把这三件事一次做扎实，后续团队迭代会让值班之夜安稳得多。
