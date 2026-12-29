# FastAPI 结构化日志实战：JSON 日志与请求关联

> 线上接口偶发 500，我在几万行交错日志里翻了二十分钟，才拼出一次请求的完整链路。
>
> 文本日志写起来舒服，机器读起来费劲；没有统一的 request_id，日志、指标和调用链永远对不上。
>
> 下面按字段设计、上下文绑定、统一收口、落盘采集与性能取舍五步，把 FastAPI 的 JSON 日志方案讲透。

## 一、从一次线上日志排障说起

去年大促前，我们的订单服务切到了 FastAPI，接口平均耗时只有 20ms，平时一切正常。活动当天下午开始，客服陆续反馈“下单失败”，但错误率报表上 500 只占千分之三，看不出明显异常。

我打开日志一看，满屏都是时间戳加一句 `order created` 的纯文本，三个 worker 的输出搅在一起。想找某个用户的下单记录，只能靠时间去猜、靠关键字去碰，排障效率几乎为零。

### 1.1 故障现象与排查路径

最开始我以为数据库连接池被打满了，查了连接数和慢查询之后排除了这个假设；接着怀疑下游库存服务超时，但库存服务的错误率一直是零。

真正把方向掰回来的是一个细节：失败请求的耗时全部集中在 3.02 秒，非常整齐。3 秒刚好是我们给 Redis 客户端设置的超时时间，而这只在订单号生成器的 Lua 脚本重试时才会触发。

问题定位到了，但整个过程花了我两个多小时，其中一大半时间都消耗在“把同一次请求的日志挑出来”上。不同 worker、不同线程的日志混在一起，连 `order created` 和 `redis timeout` 是不是同一次请求都无从判断。

事后我算了一笔账：那次故障从用户反馈到定位耗时 2 小时 40 分钟，其中真正找到 Redis 超时只用了 15 分钟，剩下全是人工拼日志。三个月里类似的“只慢不报错”问题出现了 7 次，平均每次 90 分钟，换成谁值班都扛不住。

### 1.2 为什么不用文本日志

纯文本日志最大的问题不是不好看，而是没有结构。人类可以靠扫读定位，但采集端、告警规则、日志检索平台都没法稳定地抽取字段。

我们后来做了一次盘点，发现团队里居然有四套日志格式：有人打 `user_id=123`，有人打 `uid:123`，还有人直接把字典 `repr()` 出来。光是写一条按用户过滤的查询规则就花了半天。

| 现场现象 | 表面解读 | 真实原因 | 验证手段 |
|---|---|---|---|
| 500 只占千分之三 | 偶发网络抖动 | Redis Lua 重试超时 | 按耗时 3.02 秒聚合 |
| 日志里搜不到用户 | 日志没打 | 字段名不统一，范围过大 | `grep uid=` 与 `grep user_id=` 对比 |
| 排障耗时两小时 | 问题太复杂 | 多 worker 日志交错，无法串联 | 用 request_id 还原链路 |
| 重试后偶发成功 | 服务不稳定 | 同一订单未被幂等键识别 | 查重复订单号来源 |

在动手之前我们比较过三条路：直接引入第三方日志库、在业务代码里手动拼 JSON 字符串、基于标准库 `logging` 定制 Formatter。第一种改动面太大，第二种日后维护是灾难，最终选了第三种，核心代码不到 80 行，团队里谁都能看懂。

## 二、结构化日志的字段设计

结构化日志不是简单地把 `logging` 换成 JSON，而是先约定一份所有服务共用的字段规范。字段一旦稳定，采集、检索和告警才有共同语言。

我在团队里推的规范很朴素：时间、级别、模块、消息、request_id 这五个字段必选，业务字段按需附加，而且附加字段统一放进 `extra_fields`，避免和 `logging` 自带的 `message`、`name`、`module` 等属性撞名。

规范落地最怕各写各的，所以我把这份字段表放进了接口文档的附录，并在 MR 模板里加了一条勾选项：“新增日志字段是否已登记”。半年下来新加字段 23 个，基本没有再出现同义不同名的情况。

### 2.1 必选字段与命名约定

时间统一使用带时区的 ISO8601 格式，建议直接转成 UTC 输出，不用本地时间戳数字，因为跨时区排查时纯数字最容易坑人。我在两家公司都见过把 UTC 秒数误当成北京时间的问题。

级别只用 DEBUG、INFO、WARNING、ERROR、CRITICAL 五档，不允许自定义。request_id 与响应头 `X-Request-ID` 同名，日志、网关和前端错误上报都用同一个值。

| 字段 | 类型 | 示例 | 说明 |
|---|---|---|---|
| ts | string | `2026-12-27T13:14:08.412000+00:00` | UTC 时间，带时区偏移 |
| level | string | `INFO` | 固定五档，便于告警过滤 |
| logger | string | `app.orders` | 模块名，按业务域分层 |
| message | string | `order created` | 简短动作描述，不带变量 |
| request_id | string | `9f3c1a7b2e4d8c01` | 全链路唯一，16 位十六进制 |
| cost_ms | number | `34.6` | 仅 access 日志携带，保留一位小数 |

### 2.2 敏感字段脱敏处理

JSON 日志落盘之前必须过一遍脱敏。手机号、身份证、银行卡、密码和 token 这几类字段，我们在 formatter 里按字段名黑名单直接替换成 `***`。

写法和普通字典没区别：拿到 `extra_fields` 后先遍历键名，命中 `password`、`token`、`id_card`、`phone` 这几个就直接覆盖，再合并进最终输出，代码只多三行，却能挡住绝大多数合规事故。

选择黑名单而不是白名单，是因为业务字段天天在加，白名单会把正常字段误杀；代价是要定期补黑名单，我们把它写进了代码评审清单，新加字段必须过一遍。

嵌套字段建议拍平或者最多保留一层。比如把用户信息写成 `user.id`、`user.tenant`，比直接塞一个三层字典更好，采集端解析后不会让索引字段爆炸式增长。我们约定附加字段层级不超过两层，数组元素不超过 20 个。

## 三、请求标识的生成与透传

request_id 是整个方案的主线。没有它，日志只是一堆散点；有了它，才能把一次请求经过的所有服务和中间件串成一条线。

这条主线还有一个隐性收益：日志、指标、链路追踪三套数据终于有了共同的关联键。我们在 Prometheus 的 exemplar 里也塞了 request_id，指标出现异常时可以直接跳到对应的原始日志和链路。

### 3.1 请求标识的来源策略

我的做法是：上游传了就用上游的，没传就在入口生成。生成规则用 16 位十六进制，由 `secrets.token_hex(8)` 或者 `uuid4().hex[:16]` 得到，既不会像自增 ID 那样泄露业务量，也足够短到日志里不刺眼。

上游透传还有一个隐藏好处：当网关、鉴权服务、FastAPI 三层都记录同一个 request_id 时，一次登录失败的排查路径从“翻三个系统”变成“按一个 ID 过滤”。

透传的 ID 不能无条件信任，必须在入口做一次格式校验。我只放行 8 到 64 位、由字母数字和短横线组成且以字母开头的字符串，其它一律重新生成。否则遇到恶意构造的超长字符串或者带换行的输入，轻则日志字段错乱，重则污染索引。

### 3.2 上下文变量的绑定方式

Python 的 `logging` 默认依赖线程本地存储，而 FastAPI 是协程模型，多个请求会在同一个线程里并发切换，所以线程本地变量完全不可靠。正确做法是 `contextvars`，它在 `asyncio` 中会为每个任务维护独立的上下文副本。

`ContextVar` 一旦在中间件里 `set`，后面所有被 `await` 调起的协程都能读到，包括嵌套的 Service 层和数据库驱动回调，不需要一层层把参数传下去。

还有一个容易忽略的点：如果代码里用了 `run_in_executor` 或者 `asyncio.to_thread`，contextvars 会把当前上下文复制一份传给子线程，子线程能读到 request_id，但在子线程里再 `set` 新值不会回传到主协程。所以子线程内部如果需要新的关联 ID，应该显式传参，不要指望共享变量。

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Middleware
    participant S as Service
    participant DB as PostgreSQL
    C->>M: POST /orders (X-Request-ID 可选)
    M->>M: 生成或复用 request_id 并 set 到 ContextVar
    M->>S: 调用路由处理函数
    S->>DB: 查询订单（耗时 12ms）
    S-->>M: 返回结果
    M->>M: 记录 access 日志（status、cost_ms）
    M-->>C: 响应头回写 X-Request-ID
```

### 3.3 跨进程与消息透传

同进程内靠 contextvars 就够了，但遇到 Celery 任务、Kafka 消费、HTTP 调下游，上下文就会断掉。这时候要把 request_id 显式带进消息头或者任务参数。

我的经验是：凡是跨出当前进程的边界，都当成一次“重新入口”。消费端从消息头取出 request_id 后，先 `set` 进自己的 `ContextVar`，再执行业务逻辑，这样后半段链路又能自动串起来。

消息队列这边，Kafka 我习惯把 `request_id` 写进消息头而不是消息体，这样不影响业务 payload，消费端在反序列化之前就能先拿到上下文。Celery 的任务头同理，注意任务重试时会生成新的头，所以我在任务参数里固定原始 request_id，再补一个 `retry_count` 字段，重试链路就不会和正常任务混在一起。

## 四、实现中间件与日志过滤器

真正落地时，我把它拆成两个小积木：一个 `logging.Filter` 负责把 contextvars 里的值塞进每条记录，一个中间件负责生成 request_id、记录 access 日志并回写响应头。

### 4.1 中间件埋点顺序

中间件的顺序非常关键。我们的链路是：请求体限流 → request_id 中间件 → 鉴权 → 业务路由。request_id 中间件必须放在最外层，否则限流阶段打出来的日志就带不上 ID。

另外 access 日志要放在 `call_next` 返回之后、`reset` 之前，这样既能拿到状态码和耗时，又不会丢掉 request_id；遇到未捕获异常时由全局异常处理器兜底，带着同一个 request_id 落一条 ERROR。

```python
import logging
from contextvars import ContextVar

rid_ctx: ContextVar[str] = ContextVar("rid", default="-")

class RidFilter(logging.Filter):
    def filter(self, record):
        record.request_id = rid_ctx.get()
        return True

logger = logging.getLogger("app.orders")
logger.addFilter(RidFilter())
```

```python
import time, uuid
from starlette.middleware.base import BaseHTTPMiddleware

class RidMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        rid = request.headers.get("X-Request-ID") or uuid.uuid4().hex[:16]
        token = rid_ctx.set(rid)
        t0 = time.perf_counter()
        try:
            resp = await call_next(request)
            logger.info("access", extra={"extra_fields": {
                "path": request.url.path, "status": resp.status_code,
                "cost_ms": round((time.perf_counter() - t0) * 1000, 2)}})
        finally:
            rid_ctx.reset(token)
        resp.headers["X-Request-ID"] = rid
        return resp
```

这里有个细节我踩过一次：`reset(token)` 必须放在 `try/finally` 里，否则业务抛异常时上下文会污染后面的请求，表现为不同请求的日志串到同一条 request_id 上，排查的时候怎么都对不上。

补充一个实践细节：`BaseHTTPMiddleware` 在老版本 Starlette 上有已知的性能与上下文问题，压测时单请求平均多出约 0.3ms。后来我把它换成了纯 ASGI 中间件，QPS 2000 的场景下 CPU 占用下降了约 4%。如果流量不大，用 `BaseHTTPMiddleware` 完全够用，不必折腾。

### 4.2 异常堆栈的序列化

未捕获异常用 `logger.exception` 记录，`exc_info` 会被 formatter 转成字符串放进 `exc` 字段。注意不要直接把 traceback 拼进 `message`，否则检索时整段堆栈会被当成消息，规则全乱。

```python
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

app = FastAPI()

@app.exception_handler(Exception)
async def on_error(request: Request, exc: Exception):
    logger.exception("unhandled error", extra={"extra_fields": {
        "path": request.url.path, "method": request.method}})
    return JSONResponse(status_code=500, content={
        "code": 500, "msg": "internal error",
        "request_id": rid_ctx.get(),
    })
```

返回给前端的错误体里带上 request_id 这一点特别值：用户截图发来报错时，客服直接按这个 ID 就能定位，不用再问“你几点几分点的按钮”。

堆栈也有长度上限。我在 formatter 里只保留最后 40 帧，前面重复的框架调用截断并标注省略了几行。不加这个限制时，一条带嵌套异常的错误日志动辄 8KB 以上，既占存储又拖慢检索速度。

## 五、第三方库日志统一收口

FastAPI 的日志由三部分组成：uvicorn 启动日志、访问日志、业务代码日志。如果不统一收口，线上会出现两种格式混杂的日志，采集器解析直接失败。

### 5.1 统一接管第三方日志

我倾向于用 YAML 加 `dictConfig` 管理全部 logger，好处是配置不进代码仓库也能改，环境之间只差一个文件。uvicorn.access 的默认行为是每次请求打两行文本日志，我们把它的级别调到 WARNING，access 统一交给自己的中间件输出。

需要提醒的是，`disable_existing_loggers` 一定要显式写成 `false`，否则导入顺序靠后的第三方 logger 会被静默禁用，线上表现为某个库突然一条日志都没有。

```yaml
version: 1
disable_existing_loggers: false
filters:
  request_id:
    (): app.logging.RidFilter
formatters:
  json:
    (): app.logging.JsonFormatter
handlers:
  stdout:
    class: logging.StreamHandler
    stream: ext://sys.stdout
    formatter: json
    filters: [request_id]
loggers:
  uvicorn:
    handlers: [stdout]
    level: INFO
    propagate: false
  uvicorn.access:
    handlers: [stdout]
    level: WARNING
    propagate: false
root:
  handlers: [stdout]
  level: INFO
```

如果线上是用 gunicorn 起多个 worker，还要额外接管 `gunicorn.error` 和 `gunicorn.access` 两个 logger，不然每个 worker 启动时的文本日志依旧会混进输出。我的做法是让 gunicorn 的访问日志直接关掉，真正需要的 access 信息全部由中间件统一记录。

### 5.2 输出格式与日志样例

配置生效后，每条日志就是一行合法 JSON，采集端不需要正则解析，直接按字段建索引。遇到异常时 `exc` 字段会带上完整堆栈，以 `\n` 转义后的字符串形式存在，依然保持单行。

```json
{"ts":"2026-12-27T13:14:08.412000+00:00","level":"INFO","logger":"app.orders","message":"access","request_id":"9f3c1a7b2e4d8c01","path":"/api/orders","status":201,"cost_ms":34.6}
{"ts":"2026-12-27T13:14:08.913000+00:00","level":"ERROR","logger":"app.orders","message":"unhandled error","request_id":"9f3c1a7b2e4d8c01","path":"/api/orders","exc":"Traceback (most recent call last):\n  File \"app/orders.py\", line 87, in create\n    raise ValueError('bad sku')\nValueError: bad sku"}
```

单条日志控制在 1KB 以内是我给自己定的红线。曾经有同事把整个响应体打进日志，结果一天产出 200GB，磁盘直接被写满，这种事故在 JSON 时代更容易发生，因为打起来太顺手了。

落盘前我会用一行命令校验格式：`python -c "import json; [json.loads(l) for l in open('app.json', encoding='utf-8')]"`，只要有一条不是合法 JSON 就会立刻抛出异常。这个检查比等采集端报解析错误快得多，集成到 CI 里只花两秒钟。

## 六、日志落盘与采集链路设计

日志写到哪儿、怎么切、怎么收，决定了这套方案在故障时能不能救命。我踩过的坑是：容器 stdout 日志没做轮转，两天写了 80GB，把宿主机根分区撑爆，整台机器连带 Docker 一起挂掉。

### 6.1 容器日志轮转策略

解决方式是两层的：容器侧在 Docker daemon 或 compose 的 `logging` 段限制 `max-size=50m`、`max-file=3`；文件侧如果用挂载目录的方式落盘，则交给 logrotate 按天切分并压缩归档。

宿主机层面我还会配一条磁盘水位告警，使用率到 80% 触发、到 90% 升级为电话，因为日志写满磁盘往往不报错，业务还在正常跑，直到整机瘫痪才发现。

Docker 的 json-file 驱动默认不限制日志大小，这就是我们必须显式配置的原因。我们的服务在 compose 里统一写了 `max-size: 50m` 和 `max-file: 3`，折算下来单个服务在宿主机上最多占 150MB，几十个服务叠起来也还在可控范围内。

### 6.2 检索与聚合排查

采集端我们用 ClickHouse 存全量日志，按天分区，保留 14 天。有了 request_id 列之后，排查一次慢请求就像查数据库一样简单，不用再登机器 grep。

```sql
-- 1. 按 request_id 还原一次慢请求的完整链路
SELECT ts, level, logger, message, cost_ms
FROM app_logs
WHERE request_id = '9f3c1a7b2e4d8c01'
  AND ts >= now() - INTERVAL 1 DAY
ORDER BY ts
LIMIT 200;

-- 2. 按接口统计 P99 与 5xx 数量（近 1 小时）
SELECT path, count() AS total,
       countIf(status >= 500) AS err5xx,
       round(quantile(0.99)(cost_ms), 1) AS p99_ms
FROM app_logs
WHERE ts >= now() - INTERVAL 1 HOUR AND message = 'access'
GROUP BY path
HAVING total > 100
ORDER BY p99_ms DESC
LIMIT 20;
```

从命令行临时核对也很方便，用 `grep` 加 `jq` 组合，不需要等采集链路，适合改完配置后立刻验证。

```bash
# 带上追踪号发起请求，服务端会在响应头原样回写
curl -s -D - -H 'X-Request-ID: trace-20261227-001' \
  -H 'Content-Type: application/json' \
  -d '{"sku_id": 1024, "qty": 2}' \
  http://10.0.3.18:8000/api/orders | grep -i x-request-id

# 日志落盘后按 request_id 还原链路，不用等采集链路
grep -F '"request_id":"trace-20261227-001"' /var/log/orders/app.json \
  | jq -r '[.ts, .level, .logger, .message] | @tsv'
```

ClickHouse 建表时我把 `request_id` 放在排序键的靠前位置，配合按天分区和 14 天 TTL，在五千万行的表里按 request_id 查询基本都能稳定在 200 毫秒以内。这个延迟足够支撑线上实时排障，不需要再回宿主机上 grep 文件。

## 七、日志性能开销实测与采样取舍

很多人担心 JSON 序列化拖慢接口，我一开始也担心，所以专门在测试环境做了压测：4 核 8G 容器，单 worker，QPS 从 800 打到 2000，对比不同日志方案的 CPU 占用和 P99。

### 7.1 日志序列化开销实测

`json.dumps` 加 `ensure_ascii=False` 是纯 Python 逻辑，单条款式化耗时约 18 微秒，相比 20ms 的接口可以忽略不计。如果日志量大到每秒几万条，就保留 `ensure_ascii=False`、砍掉不必要的字段，并考虑换成 `orjson`。

| 方案 | 单条耗时 | CPU 占用（QPS 2000） | 可读性 | 适用场景 |
|---|---|---|---|---|
| 纯文本 logging | 6µs | 11% | 好 | 本地调试 |
| JSON + json.dumps | 18µs | 16% | 中 | 默认推荐 |
| JSON + orjson | 9µs | 13% | 中 | 高吞吐服务 |
| 异步队列写入 | 25µs 含入队 | 18% | 中 | 不允许阻塞的场景 |

压测时我还专门观察了日志量对磁盘 IO 的影响：纯文本方案每分钟写入约 45MB，JSON 方案约 70MB，启用压缩后由 logrotate 归档再删除，压力可以忽略。真正拖垮机器的不是 JSON 本身，而是把整个请求体和响应体都塞进了日志里。

### 7.2 日志级别与采样取舍

线上级别统一 INFO，DEBUG 只在灰度环境打开。对于高频的第三方库日志，例如 `httpx`、`urllib3`，在配置里单独调到 WARNING，避免连接池日志刷屏。

对于超过 1000 QPS 的接口，我采取按 1% 采样记录业务明细，但 ERROR 和 WARNING 永不采样，access 日志全量保留。原则很简单：排查靠 access，定位靠 error，业务明细用来看趋势。

采样我不用随机数，而是拿 request_id 做一个稳定哈希再取模，比如 `int(rid, 16) % 100 < 1`。这样同一个请求在各个服务里的采样结果是一致的，不会出现上游采到了、下游却没采的断链现象，排查时省了很多解释成本。

## 八、六个高频坑与检查清单

这套方案我们在三个服务上落地过，遇到的坑高度相似，最后浓缩成下面六个，以及一份上线前逐项勾选的检查清单。

### 8.1 六个高频避坑清单

| 序号 | 常见坑 | 典型表现 | 处理方式 |
|---|---|---|---|
| 1 | contextvars 没正确绑定 | 日志里请求 ID 全是 `-` | 中间件外层 set，finally 再 reset |
| 2 | uvicorn 日志没收口 | 两种格式混杂，采集失败 | dictConfig 接管全部 logger |
| 3 | 自定义字段与 logging 冲突 | 报 KeyError 或字段丢失 | 业务字段统一放 extra_fields |
| 4 | 异常直接把堆栈拼进 message | 检索规则全部失效 | 用 logger.exception，exc 单独存 |
| 5 | 容器 stdout 无轮转 | 磁盘两天被写满 | 限制 max-size，配置水位告警 |
| 6 | 敏感字段漏脱敏 | 手机号、token 落盘 | formatter 内置黑名单过滤 |

### 8.2 上线前检查清单

- 所有服务字段名与命名规范一致，尤其是 request_id 与 ts。
- 确认入口中间件位于最外层，嵌套异常也能带上 request_id。
- 确认响应头回写 `X-Request-ID`，方便前端报错带上追踪号。
- 确认 uvicorn 启动日志和访问日志都不是默认文本格式。
- 确认日志中不包含明文手机号、身份证号、token 和密码。
- 确认容器日志设置了大小上限，磁盘水位告警已开启。
- 确认采集端能解析出 request_id 并建立索引，抽查一次真实请求的还原效果。
- 确认异常场景（下游超时、数据库断连）下堆栈与请求 ID 同屏可见。

### 8.3 分三周落地节奏

- 第一周只接入中间件和 access 日志，让每条请求先有 request_id，不改业务代码。
- 第二周用 dictConfig 统一接管 uvicorn 和 gunicorn 的日志，全仓库输出单一 JSON 格式。
- 第三周补齐异常堆栈、脱敏黑名单和磁盘水位告警，再接入 ClickHouse 验证检索延迟。

这套方案上线后，我们排查一次线上问题的时间从小时级降到了分钟级，最关键的是不再依赖某个人的记忆，而是依赖一条可被检索、可被关联的 request_id。
