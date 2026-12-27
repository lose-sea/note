# FastAPI 大对象序列化优化实战：ORJSON、MsgSpec 与响应压缩

> 周二早高峰十点，核心经营报表接口 P99 延迟从 180 毫秒一路飙到 2.4 秒，Pod CPU 贴在 96% 居高不下。
> 查遍慢查询和缓存后我愣住了：MySQL 实际查询只花了 42 毫秒，真正烧掉 1.8 秒的竟是 FastAPI 把 5000 行嵌套对象转成 JSON 的那一瞬间。
> 如果你也遇到过「数据库很快、接口很慢、CPU 莫名拉满」，这篇复盘会把序列化、零拷贝编码与响应压缩的每一步坑位彻底拆透。

## 一、大对象接口为什么突然变慢

很多后端团队排查高延迟接口时，习惯先盯数据库、再盯 Redis、最后盯网络带宽。但对于返回数千条记录或深层嵌套结构的 B 端接口，序列化本身往往才是隐藏的第一大 CPU 杀手。

这次出问题的接口是一个多维经营明细查询接口，单次返回约 5000 行记录，每行包含 18 个字段、3 个嵌套子对象和多个时间戳。上线前测试环境只有几百条模拟数据，一切丝滑；客户真实数据灌进来后，单次响应体直接膨胀到 18.4 MB。

### 1.1 故障现场与链路耗时

事故发生时，服务部署在 4 个 2 核 4 GB 的 Kubernetes Pod 上，Uvicorn 单 Pod 启动 2 个 Worker。并发请求只有 18 QPS，远低于我们预期的 80 QPS 水位，但 CPU 已经打满，健康检查开始偶发超时重启。

我们拉出 Trace 和服务端打点数据后，把单次 2410 ms 的 P99 耗时拆成了下面五个阶段：

| 请求处理阶段 | P50 | P99 | CPU 特征 | 初始判断 |
| :--- | ---: | ---: | :--- | :--- |
| 网关转发与鉴权 | 9ms | 21ms | 极低，主要为 IO | 正常 |
| MySQL 聚合查询 | 26ms | 48ms | 远端压力正常 | 索引命中，非瓶颈 |
| ORM 组装与映射 | 65ms | 158ms | 单核短暂拉高 | 次要开销 |
| 校验与 JSON 编码 | 490ms | 1835ms | 单核 100% 打满 | 绝对主瓶颈（76%） |
| 响应体网络传输 | 120ms | 348ms | 接近软上限 | 体积过大需压缩 |

从这张表能一眼看出，超过四分之三的时间都消耗在应用层内存里把 Python 对象变成 JSON 字节流。此时盲目给数据库加只读副本或升级连接池，连 5% 的延迟都降不下来。

### 1.2 序列化热点的定位步骤

确认应用层是瓶颈后，我并没有急着凭直觉换库，而是先用真实流量采样拿证据。先画清楚整个响应链路的执行路径，再对照火焰图定位具体函数。

```mermaid
flowchart LR
    A[数据库返回行] --> B[Pydantic 模型构造]
    B --> C[jsonable_encoder 递归转换]
    C --> D[标准库 json.dumps 输出字符串]
    D --> E[UTF-8 编码为 bytes]
    E --> F[Uvicorn 写出响应体]
    C -.主要 CPU 热点.-> G[耗时占比 44%]
    D -.次要 CPU 热点.-> H[耗时占比 32%]
```

线上容器里我们直接挂 `py-spy` 做 30 秒非侵入采样，同时配合 `curl` 的阶段计时格式验证应用层处理与网络传输的边界：

```bash
# 对运行中的 Uvicorn Worker 采样生成火焰图
py-spy record -p $(pgrep -f "uvicorn" | head -n 1) \
  -d 30 -o /tmp/fastapi_flame.svg --native

# 拆分建连、首字节时间与完整下载耗时
curl -sS -o /dev/null -H "Authorization: Bearer $TOKEN" \
  -w "dns=%{time_namelookup} conn=%{time_connect} ttfb=%{time_starttransfer} total=%{time_total} size=%{size_download}\n" \
  "https://api.example.com/v1/reports/details?days=30"
```

火焰图出来后非常扎眼：`pydantic.main.BaseModel.model_dump`、`fastapi.encoders.jsonable_encoder` 和 `json.encoder._make_iterencode` 三个栈帧合计吃掉了 78.6% 的采样宽度。

同时 `ttfb` 高达 2.02 秒，而真正下载 18.4 MB 字节只用了 0.34 秒。

这也顺便打破了一个常见误区：很多人以为接口慢是响应体传得慢，实际上请求在到达网卡之前，就已经在 Python 解释器的对象递归里堵死了。

## 二、默认编码链路的隐形成本拆解

想要改得彻底，必须看明白 FastAPI 默认帮你做了哪些「贴心却昂贵」的工作。中小接口每秒返回几 KB 数据时，这些保护层几乎零存在感；但一旦撞上兆字节级大对象，每一层都会被放大成千上万倍。

### 2.1 二次遍历与对象校验

FastAPI 路由一旦声明了 `response_model=ReportListResp`，框架默认会走一条很长的流水线。先把数据库查出来的字典或 ORM 实例喂进 Pydantic 构造一遍，再在返回前把整个模型树重新校验一遍，防止脏字段泄漏。

校验完成后，默认分支还会调用 `jsonable_encoder` 对整棵 Python 对象树做深度递归遍历。它会逐个检查 `datetime`、`Decimal`、`UUID`、`Enum`、`set` 等类型，再把所有结果拼装成一套全新的纯内置 `dict` 与 `list` 临时副本。

对于 5000 行、每行 25 个键值（含嵌套字段）的响应体，单次请求就要凭空多造出十几万个临时 Python 对象。这不仅拖慢当次响应，还会频繁触发 Python 分代垃圾回收，导致同进程里其他只有 20 ms 的小接口跟着一起抖动。

### 2.2 标准库输出与字节拷贝

经历完校验和递归转换，FastAPI 默认使用的 `JSONResponse` 会调用 Python 标准库 `json.dumps`。这一步默认开启 `ensure_ascii=False` 之外的多项安全参数，而且输出的是 Unicode `str` 字符串，而不是网络协议栈直接需要的 UTF-8 `bytes`。

紧接着，`JSONResponse.render` 再对整段十几兆的字符串执行 `.encode("utf-8")`，在堆内存里再复制一份全新的字节缓冲区。整个过程里，同一份报表数据在内存中至少同时存在 3 到 4 份不同形态的副本。

我做过一次内存水位观察：4 并发请求同时打进来时，单个 Worker 的 RSS 常驻内存会瞬间从 190 MB 窜到 780 MB，请求结束后又不能立刻归还给操作系统，很快就把 4 GB 的 Pod 内存推到 OOM 边缘。

## 三、ORJSON 接入与字段兼容改造

定位清楚根因后，第一阶段改造遵循最小侵入原则：不改接口契约，不改前端协议，先把 `JSONResponse` 和多余的编码转换替换成 Rust 编写的 `orjson`。

### 3.1 替换默认响应类实践

`orjson` 的优势非常直接：核心序列化路径用 Rust 实现，直接跳过 Python 层字符串拼接并输出 UTF-8 `bytes`，省掉了最后一次编码拷贝。更重要的是，它原生支持 `datetime`、`date`、`UUID`、`dataclass`、甚至 `numpy` 数组，不需要先经过 `jsonable_encoder` 折腾一圈。

但这里有一个极容易踩空的细节：如果你只是把 `default_response_class` 换成内置的 `ORJSONResponse`，却仍然保留 `response_model`，FastAPI 在进入 `render()` 之前依然会执行 Pydantic 校验与 `jsonable_encoder`，收益直接缩水一大半。

正确的做法是在路由或全局封装一层自定义响应类，按需控制序列化标志位，并在确信数据结构干净时直接返回原生字典或 `model_dump()` 结果：

```python
from decimal import Decimal
from typing import Any
import orjson
from fastapi import FastAPI
from fastapi.responses import Response

def _orjson_default(obj: Any) -> Any:
    if isinstance(obj, Decimal):
        return float(obj)
    raise TypeError(f"Unsupported type: {type(obj).__name__}")

class FastORJSONResponse(Response):
    media_type = "application/json"

    def render(self, content: Any) -> bytes:
        opts = orjson.OPT_NON_STR_KEYS | orjson.OPT_SERIALIZE_NUMPY
        return orjson.dumps(content, default=_orjson_default, option=opts)

app = FastAPI(default_response_class=FastORJSONResponse)
```

如果某些接口需要强制把 `Decimal` 保留为字符串防止前端 JS 丢失金额精度，可以把上面的 `float(obj)` 改成 `str(obj)`。金融和结算类接口务必统一约定，不要混用。

### 3.2 日期精度与字典键坑点

切到 `orjson` 的第一周，我们就抓到了两个非常隐蔽的兼容性差异。第一个是 `datetime` 格式：标准库通过 FastAPI 转换后常带 `+00:00` 或去掉尾部零，而 `orjson` 默认按 RFC 3339 输出微秒精度并把 UTC 写成 `Z` 结尾。部分老旧客户端用正则硬切时间字符串，直接解析失败。

第二个坑是 `OPT_NON_STR_KEYS` 与键排序。如果业务代码里把 `int` 或枚举当作字典键直接丢给 `orjson.dumps`，默认会直接抛 `TypeError: Dict key must be str`。开启 `OPT_NON_STR_KEYS` 可以兼容，但会带来约 5%～8% 的额外开销。

此外，`orjson` 对 `float('nan')` 和 `float('inf')` 会直接序列成 JSON 标准的 `null`，而 Python 标准库默认输出非法的 `NaN` 字面量。这其实是好事，但如果你有旧测试断言字符串里包含 `NaN`，记得提前同步更新用例。

## 四、MsgSpec 零拷贝编码进阶实战

上线 `ORJSONResponse` 后，那个报表接口的 P99 延迟从 2410 ms 骤降到了 720 ms，CPU 占用回落到 58%。这已经解决了一大半燃眉之急，但距离我们想要的 300 ms 目标还差一段距离。

### 4.1 结构体定义与复用编码器

继续抓火焰图发现，剩下的耗时主要卡在两部分：一是 ORM 转 Pydantic 模型的构造开销，二是每次调用都要重新初始化编码上下文。这时我把核心热路径接口迁到了 `msgspec`。

`msgspec` 的 `Struct` 底层基于 C 扩展实现，内存布局非常紧凑，没有普通 Python 对象的 `__dict__` 字典开销。更关键的是，它可以全局复用一个 `msgspec.json.Encoder()` 实例，把内部字节缓冲区反复复用，显著降低大对象输出时的内存分配次数。

```python
import msgspec
from fastapi import APIRouter, Response

class MetricItem(msgspec.Struct, omit_defaults=True):
    sku_id: int
    region: str
    revenue: str
    updated_at: str

class ReportPayload(msgspec.Struct):
    total: int
    items: list[MetricItem]

_ENCODER = msgspec.json.Encoder()
router = APIRouter()

@router.get("/v1/reports/fast")
async def get_fast_report():
    rows = await fetch_report_rows()
    payload = ReportPayload(total=len(rows), items=rows)
    return Response(content=_ENCODER.encode(payload), media_type="application/json")
```

这里有一个小技巧：在 `msgspec.Struct` 上加上 `omit_defaults=True` 甚至能把大量等于 `None` 或空字符串的冗余字段直接省略掉（前提是前端协议允许缺省回退默认值）。在我们报表场景里，仅这一项就让原始 JSON 体积缩小了 22%。

### 4.2 绕开响应模型重复校验

使用 `Response(content=..., media_type="application/json")` 返回字节流时，FastAPI 会自动绕过 `response_model` 的二次校验与 `jsonable_encoder`，把预先编好的字节直接交给 ASGI Server。

当然，绕开校验不等于「裸奔」。我们的原则是：**入参严格用 Pydantic 做边界校验，内部数据库只读查询出来的受信任结果直接走 `msgspec.Struct` 输出**。

为了不丢失 OpenAPI 文档，可以在路由装饰器里用 `responses={200: {"model": ReportDocSchema}}` 只声明文档结构，而不挂 `response_model` 运行时钩子。这样既保留了完整的 Swagger 接口文档，又彻底砍掉了线上运行时的重复校验成本。

四种常见方案的核心特性与适用边界对比如下：

| 方案 | 编码耗时 | 内存峰值 | 原生 Decimal | 校验强度 | 改造成本 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 默认 JSONResponse | 1x 基准 | 3～4 份副本 | 经 encoder | 入出双校验 | 零成本 |
| ORJSON（留模型） | 约 2.1x | 中高 | 需 default | 入出双校验 | 1 行配置 |
| ORJSON（跳校验） | 约 4.5x | 约 1.5 份 | 需 default | 仅入参 | 调整装饰器 |
| msgspec + Encoder | 约 6.8x | 缓冲区复用 | 支持良好 | 结构体级 | 需建 Struct |
| 流式 NDJSON | 首字节快 | 恒定缓冲 | 视编码器 | 按块校验 | 前端需改造 |

这张表清楚展示了为什么不能盲目追求某一个「最快的库」。如果一个团队业务字段极杂、前端强依赖 Pydantic 自动类型强转，用 `ORJSONResponse` 性价比最高；只有高吞吐核心报表或大批量数据导出，才值得把数据结构切到 `msgspec`。

## 五、响应压缩策略与网关卸载取舍

把序列化耗时压到 150 ms 左右后，新的瓶颈立刻浮出水面：18.4 MB 的 JSON 响应体在跨可用区或公网下载时依然要花 300 ms 到 1.5 s，用户弱网环境下甚至经常超时。

### 5.1 压缩算法与等级选择

JSON 文本包含大量重复字段名（比如 5000 次 `"revenue"`、`"updated_at"`），是压缩率极高的天然场景。我们拿线上真实 18.4 MB 报表样本，在同一台 2 核机器上测了不同算法与压缩等级的耗时和体积：

| 压缩算法与等级 | 压缩后体积 | 压缩比 | 单次 CPU 耗时 | 浏览器兼容性 | 推荐场景 |
| :--- | ---: | ---: | ---: | :--- | :--- |
| 不压缩（原始字节） | 18.4 MB | 1.0x | 0 ms | 全兼容 | 内网同机房小包 |
| GZip Level 1 | 2.38 MB | 7.7x | 68 ms | 全兼容 | 高并发动态接口首选 |
| GZip Level 6 | 1.92 MB | 9.6x | 215 ms | 全兼容 | 默认值，CPU 偏贵 |
| Brotli Level 4 | 1.65 MB | 11.2x | 145 ms | 主流现代浏览器 | 公网大 JSON 推荐 |
| Brotli Level 11 | 1.18 MB | 15.6x | 2840 ms | 主流现代浏览器 | 仅限构建期静态资源 |

这个数据非常有冲击力：很多同学直接用 Nginx 或 FastAPI 默认的 GZip Level 6 甚至尝试 Brotli 高等级，结果序列化省下来的 CPU 全被压缩重新吃光了。**动态 API 场景下，GZip Level 1～3 或 Brotli Level 3～4 才是真正的甜点区间。**

另外，务必设置 `minimum_size`（例如 1024 字节或 4096 字节）。低于 1 KB 的 JSON 响应体压缩后不仅省不了几个字节，加上 HTTP 头和 CPU 开销反而更慢。

### 5.2 应用层还是网关层压缩

FastAPI 自带 `GZipMiddleware`，写法只有一行，但线上大对象高并发时我明确不建议在 Python Worker 里开它。原因很简单：GZip 压缩虽然释放了 GIL 的一部分时间，但仍会抢占 ASGI 事件循环和业务 Pod 的 CPU 配额，而且如果网关侧没关压缩，还容易误操作或反复解压再压。

更好的架构是**把压缩卸载到边缘 Nginx、Envoy 或 APISIX 网关层**，让后端 Pod 专注吐出未压缩的高速字节流，网关用 C/Rust 线程批量压好再发给公网客户端。下面是一段经过线上验证的 Nginx 片段：

```nginx
location /api/v1/reports/ {
    proxy_pass http://fastapi_upstream;
    proxy_http_version 1.1;
    proxy_set_header Connection "";

    gzip on;
    gzip_comp_level 2;
    gzip_min_length 2048;
    gzip_vary on;
    gzip_types application/json application/x-ndjson;
    proxy_buffering on;
    proxy_buffers 16 64k;
}
```

配置里有一个容易被忽略的关键指令：`gzip_vary on`。如果不加它，CDN 或前置代理缓存可能把压缩后的二进制响应误发给没有带 `Accept-Encoding: gzip` 的老旧脚本客户端，引发乱码报错。

同时别忘了调整 Kubernetes 容器的资源与 Worker 配置，避免单 Worker 进程在大包并发时饿死事件循环：

```yaml
env:
  - name: WEB_CONCURRENCY
    value: "2"
  - name: UVICORN_LOOP
    value: "uvloop"
resources:
  requests:
    cpu: "1000m"
    memory: "1536Mi"
  limits:
    cpu: "2000m"
    memory: "3072Mi"
```

把 `memory.limits` 留足余量同样重要。即使使用了 `msgspec`，大包响应在网络慢速消费时仍会短暂滞留在套接字缓冲区中，内存上限卡得太紧会导致偶发 OOMKilled。

## 六、分块流式输出与缓存协同设计

做到上面两步，常规 5～15 MB 的接口已经足够快了。但如果业务真的需要导出 10 万行记录（几十到上百 MB），单次把所有数据塞进内存再编码，无论换什么序列化库都会顶爆内存。

### 6.1 字节流与游标分页策略

遇到超大数据集，首先要从产品层面推动「游标分页」或「异步导出文件」。如果前端确实需要一次消费完整流，可以把协议从单一 JSON 大数组改成 `application/x-ndjson`（每行一个独立 JSON 对象）。

NDJSON 的好处在于：服务端每从数据库游标拉回 500 行，就立刻用 `msgspec` 编码成字节块 `yield` 出去。内存峰值永远恒定在单批 500 行的大小，而首字节到达时间（TTFB）可以从秒级直接压到 50 ms 以内。

### 6.2 预序列化字节缓存方案

对于高重复读的经营看板或日报接口，每次请求都重新查库再编码纯属浪费。我们直接把 `msgspec` 编好的 JSON `bytes`（甚至预压好的 GZip `bytes`）直接写进 Redis，命中缓存时连 Python 对象反序列化都省了，直接把裸字节塞进 `Response` 吐出去。

```python
from collections.abc import AsyncIterator
import msgspec
from fastapi import Response
from fastapi.responses import StreamingResponse

_ENC = msgspec.json.Encoder()

async def get_cached_report(redis, cache_key: str) -> Response | None:
    raw = await redis.get(cache_key)  # 存储已预序列化的 bytes
    if raw is None:
        return None
    return Response(content=raw, media_type="application/json")

async def stream_ndjson(batches: AsyncIterator[list[dict]]) -> StreamingResponse:
    async def _gen() -> AsyncIterator[bytes]:
        async for batch in batches:
            yield b"\n".join(_ENC.encode(row) for row in batch) + b"\n"
    return StreamingResponse(_gen(), media_type="application/x-ndjson")
```

这套预序列化字节缓存上线后，命中率稳定在 82% 左右。热门看板的 P99 耗时直接掉到了 14 ms，单 Pod 轻松抗下 1200 QPS 以上的突发读取流量。

下面是一份优化后生产监控抓取的典型响应元数据快照，方便排查时对齐压缩头与编码标识：

```json
{
  "endpoint": "/api/v1/reports/fast",
  "encoder": "msgspec.json.Encoder",
  "raw_bytes": 14382016,
  "wire_bytes": 1824512,
  "content_encoding": "gzip",
  "gzip_level": 2,
  "cache_status": "MISS",
  "app_encode_ms": 62.4,
  "ttfb_ms": 148.9
}
```

把 `app_encode_ms`、`raw_bytes` 和 `cache_status` 打进结构化日志或自定义响应头（如 `X-Encode-Ms`、`Server-Timing`），后续再有任何接口变慢，三秒内就能分清到底是查库慢、编码慢还是公网下载慢。

## 七、压测结果对比与选型决策矩阵

所有性能优化最终都要靠同口径压测说话。我们不能拿测试机测完的数据去和生产高峰比，必须固定硬件规格、数据分布和并发模型。

### 7.1 同等硬件下的压测口径

压测环境使用单台 2 核 4 GB 容器部署 FastAPI（`uvloop` + 2 Workers），上游连接预热后的 MySQL 与 Redis。响应体固定为 5000 行嵌套报表对象（默认 JSON 原始大小 18.4 MB），压缩统一走同机房前置 Nginx（GZip Level 2）。

压测命令固定并发与持续时间，防止冷启动抖动污染结果：

```bash
# 预热 15 秒后，以 16 并发持续压测 60 秒并输出延迟分位
hey -z 15s -c 8 -H "Accept-Encoding: gzip" "http://127.0.0.1:8080/api/v1/reports/fast" > /dev/null
hey -z 60s -c 16 -H "Accept-Encoding: gzip" \
  -H "Authorization: Bearer $BENCH_TOKEN" \
  "http://127.0.0.1:8080/api/v1/reports/fast"
```

五组方案在完全相同负载下的实测对比结果如下：

| 优化阶段 | 原始体积 | 传输体积 | QPS | P50 延迟 | P99 延迟 | Worker 内存峰值 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1. 默认 JSONResponse + Pydantic | 18.4 MB | 18.4 MB | 11.2 | 1180 ms | 2410 ms | 780 MB |
| 2. ORJSONResponse（保留模型校验） | 18.4 MB | 18.4 MB | 20.5 | 640 ms | 1290 ms | 610 MB |
| 3. ORJSON（跳过二次校验） | 18.4 MB | 18.4 MB | 39.8 | 290 ms | 685 ms | 420 MB |
| 4. msgspec + omit_defaults | 14.3 MB | 14.3 MB | 54.6 | 195 ms | 412 ms | 265 MB |
| 5. msgspec + Nginx GZip-2 | 14.3 MB | 1.82 MB | 68.4 | 112 ms | 228 ms | 270 MB |

从结果看，**综合 P99 延迟下降了 90.5%，吞吐量提升了 6.1 倍，内存峰值直接压掉近三分之二**。而且整个优化没有增加一分钱硬件预算，反而把高峰期需要的 Pod 副本数从 6 个减回了 3 个。

### 7.2 场景化选型与收益边界

需要强调的是，并非每个接口都要照搬第 5 阶段的全套方案。对于响应体小于 20 KB 的普通 CRUD 接口，数据库 IO 和鉴权中间件占了 90% 的时间，你把 JSON 编码从 0.2 ms 优化到 0.04 ms，用户完全感知不到差异。

我的经验边界很清晰：

- **响应 < 50 KB**：全局开启 `ORJSONResponse` 即可，改造成本几乎为零。
- **响应 50 KB～5 MB**：使用 `ORJSON` 或 `msgspec` 跳过重复校验，网关开 GZip 1～2。
- **响应 5 MB～30 MB**：优先分页或预序列化字节缓存；直出时上 `msgspec` + 网关压缩。
- **响应 > 30 MB**：禁止全量内存编码，改用 `NDJSON` 流式输出或异步导出链接。

## 八、六个高频坑与上线前检查清单

优化完性能并不算真正收工，很多团队是在灰度切换后才发现序列化差异、缓存错乱或网关冲突。下面整理了我在线上实实在在踩过的六个坑和上线前核对清单。

### 8.1 线上踩过的六个高频坑

| 序号 | 典型故障现象 | 根本原因 | 可执行修复措施 |
| :--- | :--- | :--- | :--- |
| 1 | 换成 ORJSONResponse 后提速不到 20% | 路由仍挂载 `response_model`，触发全量二次校验 | 改用 `Response` 直出字节，仅用 `responses` 写文档 |
| 2 | 前端金额末尾出现 `.0000001` 或报错 | `Decimal` 默认转 `float` 丢失精度，或未配 `default` | 统一注册自定义 `default`，金额强制序列化为字符串 |
| 3 | 老客户端解析时间字段突然抛异常 | `orjson` 输出 UTC `Z` 结尾与微秒精度，格式变更 | 上线前用契约回归比对时间格式，必要时统一格式化 |
| 4 | 接口开启压缩后 CPU 反而更高 | 在 Python 应用层开了 GZip Level 6 甚至 Brotli 11 | 卸载压缩到 Nginx/网关，等级控制在 GZip 1～2 |
| 5 | 部分脚本请求拿回乱码二进制 | 网关未开 `gzip_vary on`，缓存串发了压缩响应 | 强制开启 `gzip_vary on` 并校验 `Accept-Encoding` |
| 6 | 流式 NDJSON 长时间卡住才吐第一屏 | 前置 Nginx 开启了 `proxy_buffering on` 攒满缓冲 | 单独给流式路由加 `proxy_buffering off` 与 `X-Accel-Buffering: no` |

### 8.2 上线前逐项核对清单

| 检查项 | 验收标准 | 检查方式 |
| :--- | :--- | :--- |
| 契约回归 | 字段名、空值、时间与金额格式一致 | 真实样本双写 Diff |
| 异常兜底 | `Decimal`/`UUID`/`NaN` 不抛异常 | 边界单测校验 JSON |
| 网关卸载 | 无 `GZipMiddleware`，等级 ≤3 且开 vary | `curl -I` 核对响应头 |
| 可观测性 | 日志含 `raw_bytes` 与 `app_encode_ms` | 核对 Grafana 采样 |
| 流式缓冲 | NDJSON 关缓冲，TTFB < 100ms | `curl -N` 逐批验证 |
| 内存限额 | 峰值 RSS 不超 `limits.memory` 70% | 压测 10 分钟看曲线 |
| 回滚开关 | 支持 1 分钟内切回旧响应路径 | 预发实际演练切换 |

这套从定位、替换编码器、零拷贝结构体、网关压缩卸载到字节缓存的组合拳，帮我们稳稳守住了高并发报表接口的 SLA。下次再看到 CPU 莫名拉满而数据库一片祥和，不妨先抓一张火焰图，看看是不是 JSON 序列化正在默默烧掉你的算力。
