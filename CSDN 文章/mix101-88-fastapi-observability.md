# FastAPI 可观测性埋点实战

> 凌晨两点，告警群里说 5xx 已经冲到 3.2%，我打开 access log 只看到一行 200 和 0.003s。
> 真正超时的下游服务、出问题的那个租户、触发问题的那组参数，一个都不在日志里。
> 我们翻了三层日志才想明白一件事：access log 记录的是结果，从来不是原因。
> 这篇把我们补齐埋点的全过程、真实故障现场和踩过的六个坑完整写下来。

## 一、只有访问日志远远不够

Access log 记的是连接层事实：状态码、字节数、耗时。它有四个结构性盲区，靠加字段补不回来。

第一，耗时不可拆。日志里的 0.003s 往往只是 Uvicorn 写响应体的时间，不含排队，也不含依赖调用。

第二，缺业务维度。这个请求属于哪个租户、走了哪条链路、有没有命中缓存，日志里一个字都没有。

第三，聚合代价高。想算 P99 得先落盘再扫文件，样本一大就只能抽样，抽出来的结论不敢拿去定级。

第四，长尾丢失。被网关掐断的请求、客户端主动断开的请求，服务端根本不写日志。

我们做过一次对账：同一段 10 分钟流量，日志侧算出的 P99 是 620ms，指标侧是 1.9s，差了三倍。

原因不复杂，日志只记成功返回的请求，最长的那批全部消失了，这是标准的幸存者偏差。

所以分工必须明确：指标定性质，链路定位置，日志只看个案的入参和异常栈。缺一环，排障就只能靠猜。

那次故障我们最后是靠用户投诉才定位到的，前后花了 4 小时 12 分钟。

事后复盘有人问：如果当时有一条 P99 曲线，能不能十分钟看出来？答案是可以。

这就是补埋点的全部动机，不是为了看板好看，是为了把四小时压成十分钟。

### 1.1 日志与指标的分工

我们后来定了一条硬规则：任何线上问题，五分钟内必须能回答三个问题。

影响面有多大、最长的那条链路卡在哪、是不是某个租户单独劣化。

第一个问题交给指标，第二个交给 trace，第三个才轮到日志去看具体的入参和返回体。

### 1.2 埋点位置怎么选

不要在路由函数里手写计时代码。业务代码一多，提前 return 的分支早晚会漏掉。

我们的做法是统一收在 ASGI 中间件里，进出各打一次，异常走同一个出口，保证不重不漏。

中间件还有副作用好处：它是唯一能拿到 `scope["route"]` 的地方，路由模板信息不会丢。

### 1.3 一次请求的四个时间点

一次请求至少要在四个位置取时间：网关入站、中间件进入、依赖返回、响应写出。

四个点两两相减，就能把「服务慢」和「下游慢」分开，这是排障里最值钱的一刀。

```python
import time, uuid
from starlette.middleware.base import BaseHTTPMiddleware

class ObsMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        req_id = request.headers.get("x-request-id") or uuid.uuid4().hex[:16]
        tenant = request.headers.get("x-tenant", "-")
        start = time.perf_counter()
        try:
            resp = await call_next(request)
            return resp
        except Exception:
            RECORD.labels("exception").inc()
            raise
        finally:
            route = request.scope.get("route")
            path = getattr(route, "path", "unmatched")
            cost = time.perf_counter() - start
            LATENCY.labels(path, tenant).observe(cost)
```

这段代码有两个故意为之的设计，后面几节都会用到。

`route` 取不到时写成 `unmatched`，这个桶一定要有，否则重定向和 404 会污染真实接口的分位数。

耗时用 `perf_counter` 而不是 `time.time`，后者在容器里遇到 NTP 校时可能返回负值。

## 二、RED 三件套怎么落地埋点

RED 是 Rate、Errors、Duration 三个词的缩写，好处是少而准，一个接口的健康度压成三条曲线。

但落地时有三个细节决定这套指标能不能用，我们第一版全部踩了，监控看板几乎全是噪声。

**Rate** 不能按原始 path 统计。`/orders/123` 和 `/orders/456` 会各生成一条时间序列。

一夜之间 series 数量从 80 涨到 12 万，Prometheus 内存翻倍， scrape 开始超时，这是第一个教训。

正确做法是取 `scope["route"].path`，也就是 `/orders/{order_id}`，让同一路由归一。

**Errors** 要分层。4xx 里有一部分是业务拒绝，不是系统故障，混在一起会把错误率抬高十倍。

我们的口径是：5xx 全算，4xx 只算 429 和 401，其余单独记一条 `business_reject`。

**Duration** 必须用 histogram，不能图省事用 summary。summary 的分位数在服务端算死，无法跨实例合并。

多副本的 P99 想吃成一个全局 P99，只有 histogram 的 bucket 能做得到。

| 指标 | 类型 | 推荐维度 | 关键取舍 |
| --- | --- | --- | --- |
| red_requests | counter | route、method、status_class | 按路由模板聚合，禁用原始 path |
| red_errors | counter | route、status、error_type | 4xx 走白名单，别混进 5xx |
| red_duration | histogram | route、tenant | 桶 8 档够用，多则序列膨胀 |
| red_inflight | gauge | route | 只留总数，不留租户 |

### 2.1 路由模板归一化

归一化只有一个原则：凡是用户输入的片段，一律不许进标签。

路径参数、查询串、header 里的请求 ID，全部换成占位符或者干脆丢掉。

我们为此加了一个兜底函数，任何带数字段的 path 都会被打上 `high_cardinality` 标记。

这个标记不是给看板用的，是给代码评审用的。它一出现，就说明有人把路径参数当成了维度。

顺带提一句，method 也要归一。自定义的 `PROPFIND` 之类会凭空多出几条序列。

上线后这条标记一次都没触发，但它存在的那天我就睡得着了。

### 2.2 错误分层的口径

错误分层不是学术问题，是排障成本问题。混在一起的错误率，没人敢拿它做告警。

我见过最典型的情况：某天 401 集体上涨，错误率从 0.3% 变成 4.7%，值班同学拉起全量会议。

实际原因只是 token 刷新策略改了一行，业务完全正常。

把 `business_reject` 拆出去以后，同样的曲线只动了 0.05%，告警安静了，人也清醒了。

我们现在每季度对一次口径，办法是线上随机抽 500 条日志人工标注，再和指标逐条对账。

对不上的部分才是真问题。上一季度对出 3 条漏标，全在流式响应那条分支上。

### 2.3 直方图桶的设计

桶的边界决定分位数精度，也决定存储成本。我们的选择是 50ms、100ms、200ms、400ms、800ms、1.6s、3.2s、+Inf。

八档覆盖了 99.5% 的请求，P99 的误差在 3% 以内，够用来定级和告警。

别照抄官方示例的秒级桶。FastAPI 的接口大部分在 200ms 以内，秒级桶会把差异全抹平。

```python
from prometheus_client import Counter, Histogram, Gauge

BUCKETS = (0.05, 0.1, 0.2, 0.4, 0.8, 1.6, 3.2, float("inf"))

REQUESTS = Counter("red_requests_total", "请求总数",
                   ["route", "method", "status_class"])
ERRORS = Counter("red_errors_total", "错误数",
                 ["route", "status", "error_type"])
LATENCY = Histogram("red_duration_seconds", "请求耗时",
                    ["route", "tenant"], buckets=BUCKETS)
INFLIGHT = Gauge("red_inflight", "在途请求", ["route"])
RECORD = Counter("red_business_reject_total", "业务拒绝")


def classify(status: int) -> str:
    if status >= 500:
        return "5xx"
    if status in (401, 429):
        return "4xx_auth"
    if status >= 400:
        return "business_reject"
    return "2xx"
```

`classify` 这个函数被单独拿出来，是因为它需要被单测覆盖。口径一旦漂移，前面所有看板都会失真。

## 三、分接口与分租户的延迟画像

全局 P99 是最没用的指标之一。它会把一个慢接口和一个十万请求的快接口平均成一句话：还行。

要定位问题，必须把延迟拆成两个方向：按接口、按租户。

按接口拆能看出谁在拖后腿，按租户拆能看出是不是某个大客户把机器吃满了。

两个方向同时开，标签基数会爆。我们的做法是二级聚合，先把租户聚合到桶里，再按需查询。

### 3.1 租户维度基数爆炸

说一个真实数字：3200 个租户 × 140 条路由 × 8 个桶 = 358 万个潜在序列。

Prometheus 直接 OOM，重启后反复回放 WAL，整个监控栈被我们自己写崩了。

最后的方案是分级标签：租户只保留前 50 个付费客户，其余统一归到 `others`。

长尾租户的问题不影响大盘定级，需要时再用日志和 trace 单独查，成本立刻降了两个数量级。

分级标签有个副作用：`others` 里的租户出问题时，指标上看不出是谁。

所以我们在日志里保留了完整租户号。指标归指标，追查归日志，两条路各走各的，谁也不将就。

### 3.2 用 topk 定位长尾

查询习惯比指标设计更能决定排障速度。我们固定用 `topk` 而不是全量扫。

`topk(5, ...)` 只看最差的前五条路由，一屏之内就能给出方向，比翻十页看板快得多。

### 3.3 分位数的读法

P99 是 1.9s 不等于有很多请求慢，可能是 1% 的请求全卡在同一个下游。

一定要把 P50、P90、P99、P999 放在同一张图上对照，形状比绝对值更能说明问题。

如果 P50 很稳、P99 突刺，问题在依赖；如果 P50 一起抬高，问题在自己。

```text
# 按路由看最差的五条 P99
topk(5, histogram_quantile(0.99,
  sum by (le, route) (rate(red_duration_bucket[5m]))))

# 按租户看谁在拖慢整体
topk(5, histogram_quantile(0.95,
  sum by (le, tenant) (rate(red_duration_bucket{tenant!="others"}[5m]))))

# 错误率（排除业务拒绝）
sum(rate(red_errors_total{status_class="5xx"}[5m]))
  / sum(rate(red_requests_total[5m]))
```

第三条查询有个坑：分母要用全部请求，不能也加 `status_class` 过滤，否则算出来永远是 100%。

## 四、慢请求采样与调用栈抓取

指标告诉你「慢了」，但不会告诉你「慢在哪一行」。这一步只能靠采样加调用栈。

我们的目标是：能完整还原任何一条超过 800ms 的请求，同时采样开销不超过 CPU 的 1%。

### 4.1 采样阈值怎么定

固定阈值是错的。业务有早晚高峰，写死 800ms 会在高峰期把采样量放大二十倍。

我们的做法是动态阈值：`max(800ms, 当前 P95 × 1.5)`，每 60 秒刷新一次。

效果是采样率稳定在万分之三左右，一天大约 2 万条样本，既能复盘又不炸存储。

### 4.2 容器里抓调用栈

线上抓栈最常失败的原因不是工具，是权限。容器默认没有 `SYS_PTRACE`。

我们在 Helm 里补了一段 `securityContext`，只给 `api-worker` 这一个容器开，其他容器不动。

抓栈会短暂暂停进程，所以只能对超过阈值的请求做，绝不能定时全量 dump。

```bash
# 需要 securityContext.capabilities.add: ["SYS_PTRACE"]
docker exec -it api-worker-1 py-spy dump --pid 1 --locals

# 连续采样 30 秒，产出火焰图供离线分析
py-spy record -o /tmp/prof.svg --pid 1 --duration 30 --rate 100

# 确认容器是否具备抓栈能力
grep CapEff /proc/1/status
```

第三条命令看起来多余，但它救过我们一次：某次基础镜像升级把 `CapEff` 清零了。

抓栈从「偶尔失败」变成「全部失败」，而监控上完全看不出来，因为失败是静默的。

再补一句，抓栈拿到的是某一瞬间的快照，不是耗时分布。

要判断是 IO 等待还是 CPU 计算，得连续 dump 三次，看同一帧是否反复出现，这才是有效证据。

### 4.3 采样比例的熔断

采样也有雪崩风险。下游整体变慢时，几乎所有请求都超过阈值，采样器自己就成了压力源。

我们加了一个令牌桶：每秒最多采 20 条，超出直接丢弃并打点 `sample_dropped`。

这个计数器必须配告警，因为它一旦涨起来，说明你正在丢证据，而不再是采证据。

慢请求样本落库以后，排查就变成了写 SQL。

```sql
SELECT created_at, route, tenant, duration_ms, trace_id,
       left(stack, 160) AS top_frame, downstream
FROM obs_slow_sample
WHERE created_at > now() - interval '2 hours'
  AND duration_ms > 800
  AND route = '/orders/{order_id}'
ORDER BY duration_ms DESC
LIMIT 20;
```

这张表按月分区，保留 90 天。2 万条一天的量，查询永远走分区裁剪，从没慢过。

## 五、把指标和 trace 串成一条线

指标告诉你哪条路由坏了，trace 告诉你哪一跳坏了。但前提是两者能对上号。

对不上的时候，值班同学最常说的话是「我再看看」，然后半小时就过去了。

### 5.1 链路头的透传

我们用的是 OpenTelemetry 的 W3C 格式，`traceparent` 头由网关注入，中间件只负责透传。

有一处必须显式处理：出站请求的 header 要手动带上，尤其是 httpx 的 client。

httpx 默认不会自动注入，得自己挂一个 `event_hook`，否则跨服务后链路就断了。

### 5.2 日志里双写 ID

日志里必须同时出现 `trace_id` 和 `req_id`。只写一个都会在关联时卡住。

`trace_id` 用来跳 Grafana，`req_id` 用来在网关日志和业务日志之间做精确匹配。

### 5.3 Grafana 里的跳转

我们把 `trace_id` 做成链接，从日志面板一键跳到 Tempo 的调用瀑布图。

这一步的收益远超投入。平均排障时间从 22 分钟降到 7 分钟，主要省在「找入口」上。

实现成本其实很低：一个 URL 模板，把 `trace_id` 拼进 Tempo 的查询参数，加起来不到十行配置。

```mermaid
flowchart LR
    A["客户端请求"] --> B["网关"]
    B --> C["ASGI 中间件"]
    C --> D["路由函数"]
    D --> E["依赖注入"]
    E --> F["下游服务"]
    C -.指标.-> G[("Prometheus")]
    C -.结构化日志.-> H[("Loki")]
    E -.span.-> I[("Tempo")]
    G --- J["告警规则"]
    I --- J
```

图上标了三条线，但真正起作用的是它们共享同一个 `trace_id`，这才是关联的基础。

下面是真实的一条慢请求日志，字段经过删减，结构没动。

```json
{"ts":"2026-12-10T02:11:07.482Z","level":"WARN","route":"/orders/{id}",
 "tenant":"t_8842","req_id":"b71e9d","trace_id":"8f3c1a2d99e04b17",
 "status":504,"dur_ms":1904,"downstream":"inventory","retry":2,
 "cache":"miss","inflight":37}
```

`retry: 2` 这个字段是后来加的，加它的原因是：超时告警响了两周，最后发现全是重试放大出来的。

一条请求重试两次，下游看到的是三条，限流阈值全算错了。字段不加，这个真相永远看不见。

## 六、告警阈值与降噪的取舍

告警不是越多越好。我们统计过，去掉噪声前的三个月，值班同学平均每天处理 41 条告警。

其中真正需要人工介入的只有 3 条，剩下 38 条在消耗信任，最后连真告警也没人看了。

### 6.1 别用单点阈值

单点阈值的问题是它不知道业务节奏。中午流量翻三倍，错误数绝对值一定上涨。

我们用比例而不是绝对值：5xx 占比超过 2% 且持续 3 分钟才触发。

同理，延迟用 P99 而不是平均值。平均值在长尾场景下几乎是安慰剂。

### 6.2 多窗口燃尽率

单窗口告警要么太灵敏要么太迟钝。我们的做法是双窗口：短窗口看突发，长窗口看趋势。

错误预算按 30 天 2% 计算，燃尽率 14.4 倍触发 P1，6 倍触发 P2，其余进日报。

这套规则上线后，P1 告警从每天 6 条降到 1.2 条，而漏报一次都没发生。

| 信号 | 阈值 | 窗口 | 级别 | 动作 |
| --- | --- | --- | --- | --- |
| 5xx 占比 | > 2% | 5m | P1 | 电话 + 拉群 |
| 5xx 占比 | > 0.5% | 30m | P2 | 群消息 |
| P99 延迟 | > 2s | 10m | P2 | 群消息 |
| 采样丢弃 | > 0/s | 5m | P3 | 日报 |
| 在途请求 | > 200 | 5m | P1 | 电话 |

### 6.3 告警降噪的代价

降噪不是免费的。阈值放宽的每一格，都在赌影响面不会扩大。

我们的原则是：宁可多一条 P3，不要少一条 P1。级别越低的告警越可以宽，级别越高的越要严。

另外所有告警必须带 `runbook_url`。没有处置手册的告警，等于把问题转发给下一个人。

把告警从 41 条降到 6 条我们用了两个月，中间最大的阻力不是技术，是习惯。

大家都怕「万一漏了」，于是每条都想留着，最后谁也不点开。降噪本质上是一次团队决策，不是一次配置修改。

```yaml
groups:
  - name: fastapi-red
    rules:
      - alert: ApiErrorBudgetBurn
        expr: |
          sum(rate(red_errors_total{status_class="5xx"}[5m]))
            / sum(rate(red_requests_total[5m])) > 0.02
        for: 3m
        labels:
          severity: P1
          team: platform
        annotations:
          summary: "5xx 占比 {{ $value | humanizePercentage }}"
          runbook_url: "https://wiki.internal/runbook/api-5xx"
      - alert: ApiLatencyP99High
        expr: |
          histogram_quantile(0.99,
            sum by (le, route) (rate(red_duration_bucket[5m]))) > 2
        for: 10m
        labels:
          severity: P2
```

`for` 的值不要照抄。3 分钟是我们根据发布频率调出来的，发布频繁的团队应该设更长。

## 七、六个高频坑与现场复盘

这一节是全文最该抄走的部分。六个坑我们都真实踩过，每一个都造成过至少一次误判。

### 7.1 六个坑逐条过

**坑一：用原始 path 做标签。** 上面提过，12 万条序列，Prometheus 直接 OOM。

**坑二：把 4xx 当故障。** 一次 token 策略调整，错误率曲线涨了 15 倍，实际业务零影响。

**坑三：中间件里吞异常。** `except: pass` 之后 `finally` 照常记 200，错误率永远是 0。

**坑四：抓栈没有权限。** 容器缺 `SYS_PTRACE`，`py-spy` 静默失败，我们以为没慢请求。

**坑五：重试没有计数。** 一次超时被重试三次，下游限流阈值按单次算，直接把自己打进熔断。

**坑六：告警没有手册。** 三条 P1 同时响，值班同学不知道先看哪个，最后全错过了。

| 坑 | 症状 | 根因 | 修法 |
| --- | --- | --- | --- |
| 原始 path 做标签 | series 暴涨、scrape 超时 | 基数未归一 | 取 route template |
| 4xx 混入错误率 | 错误率虚高十倍 | 口径未分层 | 单列 business_reject |
| 异常被吞 | 错误率恒为 0 | finally 覆盖状态 | 显式 re-raise |
| 抓栈静默失败 | 无慢请求样本 | 缺 SYS_PTRACE | 补 securityContext |
| 重试未计数 | 限流阈值失真 | 请求量重复计算 | 打 retry 标签 |
| 告警无手册 | 处置顺序混乱 | 缺 runbook | 强制 runbook_url |

### 7.2 复盘的三个结论

六个坑里有四个属于同一类：埋点把「成功路径」当成了全部。

剩下两个属于权限和流程，跟代码无关，但一样能让监控失效。

所以复盘的重点不是改代码，而是改验收方式：每个埋点都要能用故障复现一次。

还有一条隐性教训：埋点代码本身必须进代码评审。

我们最早那版中间件是值班同学凌晨改的，一行 `except: pass` 在线上活了三个月，把一条真实故障抹成了健康状态。

## 八、上线前检查清单与收尾

埋点这件事，做完和做对之间差着一整套验证。下面是我们的上线清单，共十项。

| 检查项 | 通过标准 | 验证方式 |
| --- | --- | --- |
| 标签基数 | 单指标 series < 5 万 | `count by (__name__)` |
| 路由归一 | 无带数字的 path 标签 | 抽样看 route 值 |
| 错误分层 | 4xx 不进入 5xx | 构造 401 打点验证 |
| 直方图合并 | 多副本 P99 可合并 | 两实例对比分位数 |
| trace 关联 | 日志能跳到瀑布图 | 点一条日志验证 |
| 采样熔断 | 丢弃时有计数器 | 压测触发阈值 |
| 抓栈权限 | `py-spy` 可执行 | 容器内跑一次 |
| 告警手册 | 每条告警有 URL | 遍历规则文件 |
| 重试计数 | 下游量可对账 | 网关与下游比对 |
| 长尾保留 | 断连请求有记录 | 客户端主动 abort |

### 8.1 清单的正确用法

这份清单不要一次全做。我们分了三次：指标与路由归一一次，trace 关联一次，采样与告警一次。

每次上线只改一类，出问题能立刻定位到是哪次改的，这个顺序比清单本身更重要。

清单的每一项都要有责任人，不能写成「建议」。没有责任人的检查项，第二次上线必然漏掉。

我们的做法是把清单挂进发布 PR 的模板里，不勾完不允许合并。

### 8.2 后续演进方向

下一步我们准备做两件事：把慢请求样本接进 trace，做端到端的耗时归因。

另一件是把告警从阈值改成异常检测，让它在流量结构变化时自己调整基线。

但这两件事都有前提：当前的 RED 指标必须先稳定跑满一个季度，否则只是给噪声加算法。

可观测性没有终点，只有「下一次故障时你能不能五分钟说清楚」。这句话是我们整个团队的标准。
