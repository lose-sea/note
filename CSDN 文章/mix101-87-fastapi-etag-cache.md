# FastAPI 缓存与 ETag 实战

> 去年大促，我们的商品详情接口峰值 QPS 一万二，其中 68% 的响应体和上一秒一模一样。
> 后端每秒重复序列化八千次同样的 JSON，CPU 打满，P99 从 45ms 涨到 610ms。
> 加了一层 Redis 只是把问题挪了位置，真正省掉的是带宽和回源——这正是 ETag 该干的活。
> 这篇把我踩过的坑、最后定下的参数和检查项，一次写清楚。

## 一、重复请求带来的隐性成本

### 1.1 一次请求到底做了什么

一个 `GET /items/42` 在 FastAPI 里看着只有三行：查库、组装响应模型、序列化成 JSON。真实链路要长得多，中间还夹着依赖注入、鉴权、限流和日志埋点。

我用 py-spy 抓过一段采样，这种"读多写少"的详情接口，70% 的 CPU 时间花在 `jsonable_encoder` 和 `json.dumps` 上，SQL 只占 12%。也就是说，真正贵的是把对象翻译成字节，不是取数据。

而这些字节在大多数时候完全相同。同一分钟内，同一个 SKU 的响应体哈希只有三到五个不同值，其余全是纯重复劳动。

我做过一组对照，同一份数据跑两万次，结果如下表，差别比想象中大。

| 处理环节 | 单次平均耗时 | 两万次累计 | 占端到端比例 |
| --- | --- | --- | --- |
| SQL 查询 | 1.8ms | 36s | 12% |
| Pydantic 校验与转换 | 4.2ms | 84s | 28% |
| JSON 序列化 | 6.3ms | 126s | 42% |
| 传输与框架开销 | 2.7ms | 54s | 18% |

结论很直接：只要能让客户端不重复请求，或者让服务端少序列化一次，收益就落在最大那一块上。

### 1.2 用火焰图定位重复开销

定位之前不要猜，先量。我习惯写一个最小基准脚本，把"序列化"和"序列化加哈希"分开计时，看增量到底值不值。

```python
import time, json, hashlib

def payload(i: int) -> dict:
    return {"id": i, "title": "商品-%d" % i, "price": 1999,
            "skus": [{"sid": i * 10 + k, "stock": 32} for k in range(6)]}

t0 = time.perf_counter()
for i in range(20000):
    json.dumps(payload(i % 50), ensure_ascii=False).encode()
print("serialize", round(time.perf_counter() - t0, 3), "s")

t0 = time.perf_counter()
for i in range(20000):
    raw = json.dumps(payload(i % 50), ensure_ascii=False).encode()
    hashlib.md5(raw).hexdigest()
print("serialize+md5", round(time.perf_counter() - t0, 3), "s")
```

实测结果：单纯序列化 6.1 秒，加上 MD5 是 6.7 秒，增量不到 10%。这 10% 换来的是后面整段网络传输和客户端解析的省掉，非常划算。

反过来说，如果你的接口单次响应只有 2KB、序列化只要 0.3ms，那 ETag 的计算开销占比会飙到 30% 以上，这时候就别在应用层现算了，交给 Nginx 的 `etag on` 更合适。

### 1.3 三层缓存的位置取舍

缓存不是"加一层就好"，浏览器、CDN、应用层各有各的失效边界，放错位置比不放更糟。我的取舍原则是：能用客户端解决的，绝不用服务端。

| 层级 | 典型 TTL | 命中收益 | 失效难度 | 适用内容 |
| --- | --- | --- | --- | --- |
| 浏览器私有缓存 | 0～300s | 零网络请求 | 低，用户刷新即可 | 个人中心、订单列表 |
| CDN 边缘节点 | 30～86400s | 省回源带宽 | 中，需刷新接口 | 静态资源、公开详情 |
| 应用层 / Redis | 5～60s | 省数据库与序列化 | 高，需版本控制 | 热点聚合数据 |

三层里最容易出事的是第三层。它对你完全可控，所以大家喜欢往那儿堆逻辑，结果键设计一乱，缓存击穿和脏数据一起找上门。

我的做法是先定"这份内容允许多旧"，再倒推该放哪层。允许旧一分钟，就放 CDN；允许旧一秒，就放 Redis 并配版本号；一秒都不能旧，那就只做 ETag 协商，不做存储。

## 二、强ETag与弱ETag的取舍

### 2.1 强校验与弱校验差异

ETag 有两种写法：`"abc123"` 是强校验，`W/"abc123"` 是弱校验。差别不在算法，而在语义承诺。

强 ETag 承诺字节级完全一致。客户端可以拿它做 Range 断点续传、可以拿它拼装缓存，任何一位不同就算不匹配。

弱 ETag 只承诺语义等价。比如同一份 JSON 只是字段顺序变了、空白多了几个，弱校验认为"内容一样"，可以省掉传输。

实践里 95% 的 API 响应都该用弱 ETag。因为我们关心的是"数据有没有变"，而不是"字符串有没有变"。只有当你要支持分片下载或字节级校验时，才必须用强 ETag。

有个坑：很多框架默认生成强 ETag，而 Gzip 压缩前后字节不同。如果你的压缩在应用层做，ETag 必须在压缩之后算，否则回源和边缘的标签永远对不上。

### 2.2 生成 ETag 的四种做法

我试过四种生成方式，各自的成本和稳定性差别明显，列个表更清楚。

| 方式 | 计算成本 | 稳定性 | 跨实例一致 | 推荐场景 |
| --- | --- | --- | --- | --- |
| 响应体哈希 | 高 | 高 | 是 | 中小响应、强一致要求 |
| 版本号拼接 | 极低 | 中 | 是 | 有 updated_at 的资源 |
| 字段指纹 | 中 | 高 | 是 | 大响应、只关心关键字段 |
| 随机 UUID | 极低 | 低 | 否 | 仅用于一次性上传 |

我最终选的是"版本号优先、哈希兜底"：表里有 `updated_at` 或自增 `version` 就用它拼标签，没有就退回到对关键字段算哈希。

这样做的原因是版本号几乎零成本，而它对"同一次更新"天然稳定。缺点是批量更新时 `updated_at` 精度不够（MySQL 默认秒级），两秒内两次改动会算成同一个版本。

所以我把精度提到毫秒，并在写库时显式赋值，绝不用 `ON UPDATE CURRENT_TIMESTAMP` 这种隐式行为。

### 2.3 稳定哈希的排序细节

只要决定算哈希，就要保证同一份逻辑内容永远算出同一个值。这里最常见的错是直接对 `dict` 做序列化。

Python 3.7 之后字典保序，但保的是插入顺序。两个不同的查询路径、两条不同的组装分支，字段插入顺序很可能不同，哈希值就飘了。

正确的做法是先规范化：键排序、浮点统一格式、时间统一成 UTC 且固定精度、`None` 统一处理。

```python
import hashlib, json

def canonical(body: dict) -> bytes:
    return json.dumps(body, sort_keys=True, ensure_ascii=False,
                      separators=(",", ":"), default=str).encode()

def weak_etag(body: dict) -> str:
    return 'W/"%s"' % hashlib.md5(canonical(body)).hexdigest()[:20]

print(weak_etag({"b": 2, "a": 1}))  # 与 weak_etag({"a": 1, "b": 2}) 相同
```

注意 `default=str` 这一手。它把 `datetime` 变成字符串，但精度取决于对象本身，所以序列化前要统一 `isoformat(timespec="seconds")`，否则微秒部分会让同一个逻辑内容产生不同哈希。

另外不要用 `hash()` 内置函数，它带进程级随机盐，多实例部署下每个 worker 算出的标签都不一样，客户端会陷入"永远不匹配"的死循环。

## 三、协商缓存的请求与响应链路

### 3.1 304 不是空响应

很多同学以为 304 就是"没有响应体"，其实它的重点是"响应头仍然完整"。浏览器会拿 304 里的 `Cache-Control`、`ETag` 去刷新本地副本的元数据。

链路是这样的：客户端首次拿到 200 和 `ETag: W/"v12"`，再次请求时带上 `If-None-Match: W/"v12"`，服务端比对相同就回 304，比对不同就回 200 和新正文。

```mermaid
flowchart LR
    A[客户端请求] --> B{本地有副本}
    B -- 有 --> C[带 If-None-Match]
    B -- 无 --> D[直接 GET]
    C --> E{服务端比对 ETag}
    E -- 相同 --> F[304 空正文]
    E -- 不同 --> G[200 新正文]
    D --> G
    F --> H[刷新本地元数据]
    G --> H
```

这条链路的关键指标是"304 占比"。正常情况下，详情类接口的 304 应该占到 40%～70%。低于 20% 说明客户端没在带条件头，高于 90% 说明内容太旧、缓存时间设长了。

我见过一个反例：某个接口 304 占比 99.6%，看着漂亮，实际是 ETag 从来没变过——因为生成标签时把数据库连接对象也算了进去，异常被吞掉后返回了固定值。

### 3.2 多个标签的匹配规则

`If-None-Match` 可以带多个标签，用逗号分隔，也可以带 `*`。匹配规则有三条容易记错：

第一，`*` 表示"只要资源存在就返回 304"，不看具体内容，用在 PUT 的并发控制里较多。

第二，弱比较规则：请求头里的 `W/"x"` 和响应里的 `"x"` 在 GET 场景下被视为匹配。这条是为了兼容压缩差异。

第三，优先级高于 `If-Modified-Since`。两者同时出现时，服务端必须只看 ETag，忽略时间。

这条优先级我吃过亏：中间件只实现了 `If-Modified-Since`，上游网关又加了 ETag，结果两层各判各的，同一份内容一会儿 304 一会儿 200，客户端缓存状态直接错乱。

命令行验证最直接，一条 curl 就能看清到底谁在生效。

```bash
ETAG=$(curl -sI https://api.example.dev/items/42 \
  | awk -F': ' 'tolower($1)=="etag"{print $2}' | tr -d '\r')
echo "etag=$ETAG"
curl -s -o /dev/null -w "code=%{http_code} size=%{size_download}\n" \
  -H "If-None-Match: $ETAG" https://api.example.dev/items/42
```

如果第二行输出 `code=200 size=1200`，说明服务端根本没在判 ETag，别急着调客户端，先看服务端有没有把这个头透传进来。

### 3.3 中间件实现样例

FastAPI 里最省事的做法是写一个 `BaseHTTPMiddleware`，统一在出口处加标签、在入口处判条件头。但有两处必须注意。

一是只对 `GET` 和 `HEAD` 生效，`POST` 的 ETag 语义完全不同（那是并发控制，不是缓存）。

二是必须在读取完响应体之后再算哈希。`StreamingResponse` 的迭代器只能消费一次，你若先去算哈希再返回原响应，正文就空了。

```python
from fastapi import Request, Response
from starlette.middleware.base import BaseHTTPMiddleware

class ETagMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        resp = await call_next(request)
        if request.method not in ("GET", "HEAD") or resp.status_code != 200:
            return resp
        body = b"".join([c async for c in resp.body_iterator])
        tag = weak_etag_bytes(body)
        headers = dict(resp.headers)
        headers["ETag"] = tag
        if request.headers.get("if-none-match") == tag:
            return Response(status_code=304, headers=headers)
        return Response(content=body, status_code=200,
                        headers=headers, media_type=resp.media_type)
```

这段代码有个隐含前提：响应体不大。超过 1MB 的响应我建议直接跳过这层，交给 Nginx 用 `etag on` 处理，否则内存和延迟都会双输。

另外 `dict(resp.headers)` 会丢掉重复头（比如多个 `Set-Cookie`）。如果接口会种 Cookie，记得改成手动构造，或者在中间件之前就把它捞出来。

## 四、分层设计缓存控制响应头

### 4.1 三类指令的选择

`Cache-Control` 的指令有十来个，真正要记的只有三组：能不能存、能存多久、过期后怎么办。

"能不能存"由 `public` / `private` / `no-store` 决定。"能存多久"由 `max-age` / `s-maxage` 决定。"过期后"由 `must-revalidate` / `stale-while-revalidate` 决定。

我的默认组合是：公开详情用 `public, max-age=60, s-maxage=300, stale-while-revalidate=30`；个人数据用 `private, max-age=0, must-revalidate`。

这里有个细节值得展开：`max-age=0` 不等于 `no-store`。前者允许本地存但每次都要验证，后者压根不许落盘。涉及身份证、银行卡这类字段的接口，必须用 `no-store`。

### 4.2 秒数该填多少

填秒数别拍脑袋，按"内容变化频率 × 用户容忍度"来定。我整理了一张常用对照表，直接查就行。

| 内容类型 | max-age | s-maxage | 理由 |
| --- | --- | --- | --- |
| 带哈希的静态资源 | 31536000 | 31536000 | 文件名变了才算变 |
| 商品详情 | 60 | 300 | 库存有短时延迟可接受 |
| 首页推荐位 | 30 | 60 | 运营改价要较快生效 |
| 个人订单列表 | 0 | 0 | 必须每次验证 |
| 支付回调结果 | 0 | 0 | 且要 no-store |

注意最后一行，这类接口我连 ETag 都不加，直接 `no-store`。因为它的响应体里含流水号，缓存比对本身就有信息泄露风险。

还有一类容易被忽略：错误响应。`500` 的响应千万别带 `max-age`，否则一次抖动会被缓存放大成五分钟的全站故障。我统一在异常处理器里覆盖成 `no-store`。

### 4.3 s-maxage 优先级

`s-maxage` 只对共享缓存（CDN、反向代理）生效，优先级高于 `max-age`。这个特性非常有用：可以让边缘缓存五分钟，浏览器只缓存一分钟。

但共享缓存有个致命前提——响应不能因人而异。一旦响应和请求头有关，就必须用 `Vary` 声明。

`Vary` 写错是缓存事故的高发区。写了 `Vary: *`，等于告诉 CDN 所有请求都不可缓存，命中率直接归零；该写 `Accept-Encoding` 却没写，就会出现压缩版和非压缩版互相串。

我的经验是 Vary 只写三项以内的确定值，并且绝不把 `Cookie` 写进去。写了 `Cookie` 等于每个用户一个缓存键，缓存等于没做。

## 五、个性化内容的缓存边界

### 5.1 按维度拆分响应

最糟的缓存策略是"整页不缓存"，因为页面上有 5% 是个人内容。正确做法是把响应拆成"公开骨架 + 私有插槽"。

骨架部分带长 TTL 走 CDN，插槽部分单独一个接口带 `private` 短 TTL。首屏渲染时先出骨架，再异步填插槽。

拆分之后，公开骨架的命中率能干到 92% 以上，而原来的整页缓存命中率只有 8%。带宽降了七成，P99 从 480ms 降到 130ms。

拆分的判断标准很简单：这个字段是否随用户变化？会变就出骨架，不会变就留在骨架里。

### 5.2 私有数据必须 private

只要响应里出现用户名、头像 URL、余额、优惠券数量，就必须标 `private`。这一条没有例外。

标了 `private` 之后，CDN 就不会存。但很多人会顺手加 `max-age=600`，想省点回源。问题是用户退出登录后，浏览器仍会拿旧副本渲染上一个人的信息。

我的处理是"能短则短"：个人数据统一 `private, max-age=0, must-revalidate`，靠 ETag 把重复请求压成 304。这样既省了正文传输，又保证每次都能验证身份。

实测下来，个人中心接口改成这个组合后，304 占比 61%，平均响应体从 14KB 降到 0.3KB，效果比加缓存还好。

### 5.3 用户维度的键设计

如果你确实要在 Redis 里缓存个人数据，键里必须带用户维度，且要有明确的失效触发点。

我用的是 `u:{user_id}:{resource}:{version}` 三段式。`version` 来自一张版本表，任何写操作都递增它，读的时候拼进去。

这样做的代价是键的数量膨胀，好处是失效变成 O(1)——只改版本号，旧键自然过期，不用扫库删键。

内存上要做上限控制：给这类键单独一个 DB，配 `maxmemory-policy allkeys-lru`。千万别和会话数据混在一起，否则淘汰时会话先没了，用户直接被踢下线。

## 六、与CDN协作的三种模式

### 6.1 回源请求的降噪

CDN 最大的价值不是"存住了"，而是"挡住了回源"。开启 ETag 之后，边缘节点可以用 `If-None-Match` 回源，源站只回 304，省掉的是源站带宽和序列化 CPU。

这一步的收益常被低估。我们的图片和 JSON 混布场景里，304 回源让源站出口流量从 1.8Gbps 降到 420Mbps。

配置上要注意：边缘必须透传 `If-None-Match` 和 `If-Modified-Since`，很多默认配置会把它剥掉。剥掉之后源站永远回 200，边缘每次都要全量下载。

验收方法很简单，看源站日志里 304 的比例。低于 30% 就说明头没透传，去查边缘的请求头改写规则。

```text
# 改造前：同一份内容被反复全量下载
10.0.3.11 - GET /api/items/42 200 14382 0.041
10.0.3.11 - GET /api/items/42 200 14382 0.039
# 改造后：条件头透传，正文归零
10.0.7.24 - GET /api/items/42 200 14382 0.040
10.0.7.25 - GET /api/items/42 304     0 0.002
10.0.7.25 - GET /api/items/42 304     0 0.002
```

注意最后两行的 `0.002`。304 的耗时应该比 200 小一个数量级，如果两者接近，说明你虽然回了 304，但业务逻辑已经全跑完了——缓存只省了带宽，没省 CPU。

### 6.2 边缘规则的写法

不同的 CDN 语法不一样，但语义是通的。我以通用 YAML 形式写一份，再给一份 Nginx 的等价配置，方便对照。

```yaml
rules:
  - match: /static/*
    edge_ttl: 31536000
    browser_ttl: 31536000
    ignore_query: true
  - match: /api/items/*
    edge_ttl: 300
    browser_ttl: 60
    vary: ["Accept-Encoding"]
    stale_while_revalidate: 30
  - match: /api/me/*
    cache: bypass
```

`ignore_query` 这一项对静态资源很关键。前端习惯加 `?v=1.2.3` 破缓存，如果 CDN 把它当查询串的一部分，缓存键就会翻倍，命中率腰斩。

源站侧的等价写法，重点是 `immutable` 和 `always` 两个关键字。

```nginx
location ~* \.(js|css|woff2)$ {
    add_header Cache-Control "public, max-age=31536000, immutable";
    etag on;
    if_modified_since exact;
}
location /api/ {
    add_header Cache-Control "private, no-cache" always;
    add_header Vary "Authorization" always;
    etag on;
}
```

`add_header` 不加 `always` 时，只在 2xx 和 3xx 上生效。304 恰好属于这类，但 5xx 就不加了，所以异常响应的缓存头会缺失——这反而是我们想要的行为。

### 6.3 命中率怎么看

命中率是最容易被美化的指标。我只看三个数：边缘字节命中率、回源 304 比例、以及"不该缓存却被缓存"的告警数。

第一个数低于 85%，通常是 TTL 太短或缓存键太散。第二个数低于 30%，是条件头没透传。第三个数只要不为零，就说明有敏感内容漏到了共享缓存。

第三个数的检查方法：在源站日志里过滤 `Cache-Control: public` 且 URL 含 `/me/` 或 `/order/` 的请求，一条都不该有。

每周跑一次这个查询，比任何监控大盘都管用。我们靠它抓出过一次把 `Authorization` 当查询参数拼进 URL 的改动。

## 七、缓存失效机制与资源版本

### 7.1 内容哈希做版本号

静态资源的最佳实践是"长缓存 + 文件名哈希"，也就是 `app.9f2c1a.js` 配一年 TTL。这样发布新版本时文件名变了，URL 变了，天然绕过所有缓存。

关键是构建产物要有一份清单，前端按清单取真实文件名，HTML 本身则用 `no-cache` 保证每次验证。

```json
{
  "app.js": "app.9f2c1a.js",
  "vendor.js": "vendor.4b7e0d.js",
  "style.css": "style.61ac33.css",
  "build": "2026-12-10T09:40:11Z",
  "strategy": "content-hash",
  "max_age": 31536000,
  "fallback": "index.html"
}
```

清单里的 `build` 字段别省。灰度时靠它判断"用户当前跑的是哪一版"，比去翻发布记录快得多。

哈希长度我取 6～8 位。太短会撞，太长只是难看；八位十六进制在十万级文件量下碰撞概率可以忽略。

### 7.2 主动刷新与被动过期

被动过期靠 TTL，简单但有时延。主动刷新靠接口调用，实时但有失败风险。生产上我两个都要。

主动刷新最容易出的问题是"刷了但没生效"，因为边缘节点有分层，刷了上层没刷下层。所以要盯刷新任务的返回码，并且刷新后立刻回源验证一次。

对于数据类缓存，我更倾向"版本号 + 短 TTL"而不是主动删除。删除需要知道所有键，而版本号只需要改一行。

```sql
CREATE TABLE cache_version (
  resource   text PRIMARY KEY,
  version    bigint NOT NULL DEFAULT 1,
  updated_at timestamptz NOT NULL DEFAULT now()
);

UPDATE cache_version SET version = version + 1, updated_at = now()
WHERE resource = 'item:42'
RETURNING version;
```

`RETURNING` 这一句很实用，写操作直接把新版本号带回来，省一次查询，也避免了"更新后又读到旧值"的竞态。

### 7.3 灰度与回滚路径

缓存的灰度比代码灰度更难，因为旧缓存不会因为你回滚就消失。所以发布前必须想清楚"回滚时缓存怎么办"。

我的做法是版本号参与缓存键，回滚时把版本号改回去，旧缓存立刻重新可用。代价是键会多一份，需要设置较短的过期时间兜底。

另一条路是给缓存键加一个 `deploy_id` 前缀，回滚时换前缀，等于整体切换。这个方案更彻底，但代价是回滚后冷启动，命中率归零几分钟。

两种我都用过。流量大的核心链路选前者，边缘业务选后者，简单直接。

## 八、六个高频坑与上线检查清单

### 8.1 六个高频踩坑场景

下面这六个场景，每一个我都在生产上真实遇到过，附上现象和处置。

| 坑 | 现象 | 根因 | 处置 |
| --- | --- | --- | --- |
| 压缩后算 ETag | 每次都不匹配 | 标签在压缩前生成 | 压缩后重算或改弱校验 |
| Vary 写 Cookie | 命中率接近 0 | 缓存键按用户分裂 | 只 Vary 确定的请求头 |
| 500 被缓存 | 故障持续五分钟 | 错误响应带 max-age | 异常统一 no-store |
| 流式响应算哈希 | 正文变空 | 迭代器被消费一次 | 跳过或先落盘 |
| 秒级时间戳 | 两秒内改动丢更新 | updated_at 精度不足 | 改毫秒并显式赋值 |
| 内网 IP 进标签 | 多实例标签不一致 | 哈希含环境信息 | 只对业务字段做规范化 |

第一条最隐蔽。它不报错，只是让所有请求都变成 200 全量返回，你从监控上只能看到"带宽涨了"，查半天查不到原因。

第四条最难复现。本地开发不会触发，因为数据量小、一次就读完了；上了生产遇到大响应才暴露。

### 8.2 上线前检查清单

每次改动缓存相关逻辑，我都会走一遍这张清单，十分钟能省掉一次通宵。

- 确认 ETag 是弱校验，且生成过程不含进程随机量、时间戳、内网地址。
- 确认 `If-None-Match` 在 CDN 和网关都被透传，没有被改写或剥离。
- 确认含个人信息的响应带 `private`，含敏感字段的带 `no-store`。
- 确认所有 5xx 响应覆盖了 `Cache-Control: no-store`。
- 确认静态资源用内容哈希命名，HTML 用 `no-cache`。
- 确认 Vary 只包含 `Accept-Encoding` 这类确定值，且不超过三项。
- 确认缓存键包含版本维度，且版本号有明确的递增触发点。
- 确认监控里有 304 占比、边缘命中率、异常缓存告警三个指标。
- 确认灰度与回滚方案里写清了"旧缓存怎么处理"。
- 用 `curl -I` 对核心接口抓一次真实响应头，逐项比对预期。

清单里最后一条最容易被跳过，也最该保留。因为前九条都是"我以为配了"，只有抓包是"确实配了"。

缓存这件事的本质不是省资源，而是把"内容有没有变"这个判断权交给能最快回答的一方。浏览器最清楚自己手里有什么，服务端最清楚数据变没变，ETag 就是它们之间那句最短的对话。
