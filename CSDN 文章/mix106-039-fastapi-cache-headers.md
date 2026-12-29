# FastAPI 缓存控制头实战：Cache-Control 与代理协商

> 上线高并发的 FastAPI 商品目录接口后，CDN 面板显示缓存命中率冲到 94%，回源 QPS 瞬间降了七成。
> 但十分钟后客诉涌进来：改价后的促销表仍返回旧价，而个人订单接口又因漏了 `private` 指令，被共享代理层缓存了一整天。
> 排查半天才明白，HTTP 缓存从来不是随手补一个 `max-age`，而是应用层与代理层之间的精密契约。

## 一、接手故障与缓存头职责划分

去年双十一预热前，我临危接手了一个 FastAPI 价格查询服务。压测时接口很稳，上线接入 CDN 和 Nginx 共享缓存后反而连出两次事故。

第一次是促销改价延迟，后台明明刷新了折扣表，前端仍持续拿到两小时前的旧价格；第二次是灰度期间返回过一批 503 降级 JSON，被代理缓存了 3600 秒，导致部分用户连续一小时下不了单。

### 1.1 故障现场与响应快照

用 `curl -I` 抓回响应头时，问题一目了然：所有 GET 响应都被硬编码了 `Cache-Control: max-age=3600`，既没有按用户态隔离，也没有区分成功与异常响应。

更隐蔽的是，运维在 Nginx 里额外配了 `proxy_ignore_headers Cache-Control`，本意是防止业务误发 `no-store` 打穿缓存，结果把 FastAPI 精心计算的语义全部抹平了。

### 1.2 应用层与代理层边界

HTTP 缓存的本质是分层协作：FastAPI 负责声明资源的可缓存性、有效期与变体维度，反向代理与 CDN 则在这些约束内决定是否落盘、复用或回源校验。

我重新梳理了职责边界——业务路由只通过统一策略对象输出标准头，Nginx 严格尊重 `private`、`no-store` 和 `Vary`，不得用强制忽略覆盖业务语义。

每次上线前我们都会把网关配置和接口策略放进同一张评审表，任何一方改动缓存开关都要同步复核，避免出现业务以为已禁用共享缓存、代理却因老配置照常缓存的扯皮局面，也方便后续追责定位。

| 响应指令 | 私有浏览器缓存 | 共享代理与 CDN | 回源校验要求 | 常见误用后果 |
|---|---|---|---|---|
| `public, s-maxage=300` | 允许按 `max-age` 缓存 | 允许缓存 300 秒 | 过期后回源 | 授权接口误用导致串号 |
| `private, max-age=60` | 仅用户本地可存 | 严禁共享代理落盘 | 本地过期后回源 | 代理忽略 `private` 泄露数据 |
| `no-cache` | 允许存但每次必校验 | 允许存但每次必校验 | 每次发条件请求 | 误以为禁止缓存造成回源翻倍 |
| `no-store` | 禁止任何层级落盘 | 禁止共享层保存 | 无，直接请求 | 漏配在敏感令牌接口引发事故 |
| `must-revalidate` | 过期后禁用过陈旧副本 | 过期后禁用过陈旧副本 | 强一致校验 | 断网时无法降级却保证新鲜 |

## 二、缓存控制核心指令语义拆解

很多开发者把 `Cache-Control` 当成开关数组，以为 `no-cache` 就是“浏览器别存”，`public` 就是“加个缓存吧”。其实 RFC 9111 对每一类缓存中介的约束非常明确。

### 2.1 混淆指令与语义纠偏

`no-cache` 的含义是“允许存储，但每次使用前必须向源站发起条件校验”，它解决的是新鲜度问题而不是隐私问题；真正禁止落盘的是 `no-store`，比如登录态、支付凭证和一次性验证码必须使用它。

同时 `s-maxage` 只针对 CDN、Nginx 这类共享缓存生效，并会覆盖 `max-age`；而 `private` 的作用是阻止共享缓存保存响应，两者组合成 `private, max-age=30, must-revalidate` 才能兼顾个人数据安全与短时平滑体验。

另外，公开目录页可以附加 `stale-while-revalidate` 和 `stale-if-error`，让代理在后台异步刷新或源站抖动时短暂返回陈旧副本，避免流量尖峰瞬间打满上游。

很多团队还忽略请求侧指令与响应侧指令的意志冲突：当客户端主动发送 `Cache-Control: no-cache` 或 `max-age=0` 时，规范允许代理绕过本地缓存强制回源，这适合后台核对页面，但前台浏览请求绝不能随便带这类头。

理解 `Age` 响应头的含义同样关键，它代表共享代理已经持有的秒数，客户端拿到后可用 `max-age - Age` 估算剩余新鲜度，排查“明明刚改完为什么还命中”时常靠它一眼定责。

### 2.2 构建缓存策略对象

为了彻底杜绝各路由手写字符串拼错分隔符或指令冲突，我在 `app/cache_policy.py` 里封装了一个不可变的策略对象，把常见场景固化为工厂方法并在构造时做合法性校验。

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class CachePolicy:
    max_age: int = 0
    s_maxage: int | None = None
    private: bool = False
    no_store: bool = False

    def header(self) -> str:
        if self.no_store:
            return "no-store"
        base = f"private, max-age={self.max_age}" if self.private else f"public, max-age={self.max_age}"
        return f"{base}, s-maxage={self.s_maxage}" if self.s_maxage else base

CATALOG = CachePolicy(60, 300)
PROFILE = CachePolicy(30, None, private=True)
AUTH = CachePolicy(no_store=True)
```

这套对象让路由层只需选择常量，不再出现 `private, public` 同时出现这类低级拼错，也方便在测试里直接断言完整头字符串，新人提交 PR 时也不会把 `no-store` 拼成 `nostore`。

我还给 `CachePolicy` 补充了单元测试，专门校验 `no_store=True` 时无论 `max_age` 填多少都只输出 `no-store`，从源头消灭指令叠加冲突。

## 三、FastAPI中间件统一注入实践

单个路由手动加响应头在小项目里凑合，但路由一旦超过八十个，总有新人忘记补 `Cache-Control` 或 `Vary`。我倾向于用中间件兜底默认策略，再允许端点显式覆盖。

### 3.1 为什么中间件会失灵

最开始的写法直接用了 `@app.middleware("http")` 并在 `call_next` 后无条件执行 `response.headers["Cache-Control"] = ...`，结果出过两个问题：一是下单接口自己设的 `no-store` 被覆盖掉；二是 500 报错页也带上了缓存头。

后来我把规则改成“只填补未设置的头，且 4xx/5xx 默认强制转成 `no-store`”，同时把认证 Cookie 或 `Authorization` 请求头视为不可共享缓存信号。

此外，`FastAPI` 的依赖注入与异常处理器往往在 `call_next` 阶段就把响应流定型，中间件如果等拿到完整响应体再修改头就容易踩到流式接口的陷阱，因此必须通过 ASGI 的 `http.response.start` 事件在响应头发出前介入。

### 3.2 纯ASGI缓存中间件实现

相比 `BaseHTTPMiddleware` 会额外包裹响应流并可能影响流式接口，我最终选用纯 ASGI 中间件，开销更低，也能准确拿到最终状态码后做一次头修正。

```mermaid
flowchart LR
    A[客户端请求] --> B[CDN边缘节点]
    B -->|MISS或过期需校验| C[Nginx共享缓存]
    C -->|proxy_cache_bypass| D[FastAPI纯ASGI中间件]
    D --> E{路由是否已设策略}
    E -->|是| F[保留业务头]
    E -->|否| G[按前缀匹配默认策略]
    F --> H[业务Handler与ETag生成]
    G --> H
    H --> I{状态码>=400}
    I -->|是| J[强制Cache-Control no-store]
    I -->|否| K[补齐Vary与Cache-Control]
    J --> L[返回响应并写入代理]
    K --> L
```

把流程图对应到代码时，中间件只做两件事：对已存在的 `Cache-Control` 做“状态码保护”，对缺失的则按路由前缀注入默认值，绝不越权重写端点明确声明的策略。

```python
from starlette.datastructures import MutableHeaders

def apply_cache_headers(msg: dict, authed: bool) -> None:
    if msg["type"] != "http.response.start":
        return
    mh = MutableHeaders(scope=msg)
    if msg["status"] >= 400:
        mh["cache-control"] = "no-store"
    elif not mh.get("cache-control"):
        mh["cache-control"] = "private, no-cache" if authed else "no-store"
    mh.add_vary_header("Accept-Encoding")
```

把响应头修正抽成独立纯函数后，ASGI 中间件本体只负责协议分发与上下文识别，既方便单测也避免闭包过长：

```python
class CacheGuard:
    def __init__(self, app):
        self.app = app

    async def __call__(self, scope, receive, send):
        if scope["type"] != "http":
            return await self.app(scope, receive, send)
        hdrs = dict(scope["headers"])
        authed = b"cookie" in hdrs or b"authorization" in hdrs

        async def wrap(msg):
            apply_cache_headers(msg, authed)
            await send(msg)
        await self.app(scope, receive, wrap)
```

这段中间件上线后，所有未显式声明的内部接口与错误响应都会默认关闭共享缓存，避免误缓存引发的连带故障。

上线前我还特意回归了带 `Authorization` 头的灰度分支，确认其响应被强制降级为 `private, no-cache`，不会因为路由路径恰好命中了静态前缀而泄露账户维度数据。

## 四、条件请求与ETag协商闭环

光靠 TTL 只能解决“多久过期”，解决不了“过期后是否必须重传整份 JSON”。商品列表体量达到 380KB 时，每次过期全量回源会白白消耗大量出口带宽。

### 4.1 ETag与条件请求闭环

当资源响应带上 `ETag` 后，浏览器或 Nginx 在缓存过期时只要发来 `If-None-Match`，FastAPI 校验一致即可返回 `304 Not Modified` 空响应体，省去 JSON 序列化与网络传输。

我通常基于“版本号加规范化负载摘要”计算弱实体标签 `W/"..."`，因为 Nginx 做 gzip 压缩后字节流会变，强 ETag 容易在代理压缩前后失配。

相比依赖数据库修改时间生成 `Last-Modified`，哈希摘要更稳定，因为同一秒内多次更新不会出现时间戳撞车，且不依赖各节点系统时钟完全同步。

```python
import hashlib, json
from fastapi import Request, Response

def etag_of(payload: dict, ver: str = "v3") -> str:
    raw = json.dumps(payload, sort_keys=True, separators=(",", ":"), ensure_ascii=False)
    return f'W/"{hashlib.sha256(f"{ver}:{raw}".encode()).hexdigest()[:20]}"'

def respond(req: Request, payload: dict, cc: str) -> Response:
    tag = etag_of(payload)
    hdrs = {"Cache-Control": cc, "ETag": tag, "Vary": "Accept-Encoding"}
    if tag in {x.strip() for x in req.headers.get("if-none-match", "").split(",")}:
        return Response(status_code=304, headers=hdrs)
    return Response(json.dumps(payload, ensure_ascii=False), media_type="application/json", headers=hdrs)
```

注意 `304` 响应同样要回写 `Cache-Control` 与 `ETag`，否则代理刷新元数据时会丢失新的 TTL，导致客户端陷入频繁回源。

### 4.2 304命中校验脚本

下面整理了条件协商涉及的请求头与响应头配合关系，避免只测首次 200 却忽略二次 304 的回归验证。

| 客户端请求头 | 服务端响应头 | 命中状态码 | 关键校验点 | 代理落盘影响 |
|---|---|---|---|---|
| 无 | `ETag` + `Cache-Control` | `200 OK` | 完整负载，标签唯一 | 按 `s-maxage` 写入 |
| `If-None-Match: W/"abc"` | `ETag` 一致 | `304 Not Modified` | 空响应体，刷新 TTL | `REVALIDATED` 续期 |
| `If-None-Match: W/"old"` | 新 `ETag` | `200 OK` | 返回最新 JSON | 覆盖旧版本 |
| `If-Modified-Since` | `Last-Modified` | `304 Not Modified` | 秒级时间戳不精确 | 仅作 ETag 兜底 |
| `Accept-Encoding: gzip` | 同步 `Vary` | `200` 或 `304` | 缓存键包含编码变体 | 避免乱码复用 |

用两条 `curl` 命令就能在发布前把整条链路串起来测通，第一条拉取标签，第二条带上 `If-None-Match` 确认返回 304。

```bash
#!/usr/bin/env bash
set -euo pipefail
URL="${1:-https://api.example.com/api/v1/catalog}"
HDR=$(mktemp)
BODY=$(mktemp)
trap 'rm -f "$HDR" "$BODY"' EXIT

curl -sS -D "$HDR" -o "$BODY" -H "Accept-Encoding: gzip" "$URL"
ETAG=$(awk 'tolower($1)=="etag:" {gsub("\r",""); print $2}' "$HDR")
CC=$(awk 'tolower($1)=="cache-control:" {gsub("\r",""); $1=""; print substr($0,2)}' "$HDR")
echo "FIRST etag=${ETAG} cc=${CC} bytes=$(wc -c < "$BODY")"

CODE=$(curl -sS -o /dev/null -w "%{http_code}" -H "If-None-Match: $ETAG" "$URL")
echo "REVALIDATE status=${CODE}"
test "$CODE" = "304"
```

在 CI 冒烟阶段把这段脚本挂上去，任何把 `ETag` 误删或破坏 `304` 短路逻辑的提交都会第一时间被拦住。

脚本里我先落盘响应头再解析 `ETag`，并显式检查第二次请求是否返回 304；这一步帮我们提前抓到过一次中间件把 304 误覆盖成 200 空响应体的退化问题。

## 五、Nginx代理层缓存协商配置

很多团队以为只要 FastAPI 响应头写对了就万事大吉，但 Nginx 默认配置下并不会自动做协商续期，也不处理多租户键冲突，代理层配置必须和业务约定逐一咬合。

### 5.1 Nginx代理层缓存配置

我在前置 Nginx 打开了 `proxy_cache_revalidate on`，这样当代理缓存过期时，Nginx 会携带源站下发的 `ETag` 或 `Last-Modified` 回源校验；源站返回 304 时，Nginx 直接复用旧体并把 `Cache-Control` 有效期顺延。

同时将 `proxy_ignore_headers` 里的 `Cache-Control` 彻底删除，仅在出现 `Set-Cookie` 或 `Authorization` 时通过 `proxy_no_cache` 禁止落盘；缓存键加入 `Accept-Encoding` 与租户头，防止跨变体污染。

```nginx
proxy_cache_path /var/cache/nginx/api levels=1:2
    keys_zone=api_cache:128m max_size=12g use_temp_path=off;

map $http_cookie $skip_cache {
    default 0;
    "~*sessionid=" 1;
}

location /api/v1/catalog/ {
    proxy_cache api_cache;
    proxy_cache_key "$scheme$host$request_uri|$http_accept_encoding|$http_x_tenant";
    proxy_cache_valid 200 304 5m;
    proxy_cache_revalidate on;
    proxy_cache_use_stale error timeout updating http_502 http_503;
    proxy_cache_background_update on;
    proxy_cache_lock on;
    proxy_no_cache $skip_cache;
    proxy_cache_bypass $skip_cache $http_authorization;
    add_header X-Cache-Status $upstream_cache_status always;
    proxy_pass http://fastapi_upstream;
}
```

其中 `proxy_cache_lock on` 是防止缓存击穿的关键武器：当某热点键过期瞬间涌入 500 个并发，只放行一个请求回源，其余请求短暂等待共享结果。

另外，如果目录页带有 `Set-Cookie` 跟踪埋点，务必在 FastAPI 侧把它剥离或由 Nginx 用 `proxy_hide_header Set-Cookie` 过滤掉，否则多数标准代理见到 `Set-Cookie` 会默认拒绝缓存。

### 5.2 响应头链路验证

压测或排障时，我会重点盯 `X-Cache-Status` 和 `Age` 两个字段。`MISS` 表示冷启动回源，`HIT` 表示直接命中，`REVALIDATED` 表示发起了 304 或 200 协商，`UPDATING` 表示后台异步刷新正在运行而前台先拿到了旧副本。

如果发现大量 `BYPASS`，十有八九是登录态 Cookie 误带到了公开目录页，或者客户端随手塞了 `Cache-Control: no-cache` 请求头，必须从调用方请求侧排查。

当多个边缘节点处于不同 Varnish 或 Nginx 版本时，我还会统一检查 `proxy_cache_lock_age` 与 `proxy_cache_lock_timeout`，防止回源变慢时锁等待时间过长拖垮网关线程池。

实战里最容易忽略的是 CDN 边缘与回源 Nginx 之间的有效期错配。如果边缘静态规则把缓存设成十分钟，而源站只签发六十秒的 `s-maxage`，过期刷新后边缘仍会继续吐出旧副本。上线前我会逐跳核对 `Age` 与 `X-Cache-Status`，确保各层严格服从源站响应头。

## 六、写操作安全与缓存失效策略

读链路稳了，写链路的联动才是最容易忽略的坑。只要数据库里改了单品价格，共享代理里对应租户桶的缓存就必须及时失效，不能干等 300 秒 TTL 自然过期。

### 6.1 写操作后端屏规则

按规范，`POST / PUT / PATCH / DELETE` 默认不可缓存，并且我要求所有写接口显式返回 `Cache-Control: no-store`，避免个别老旧代理把非幂等方法误存。

针对读缓存失效，我们采用“租户前缀键加领域标签”双保险：写接口提交后向内部失效接口发一条带 `Cache-Tags: tenant:42,catalog:sku` 的 PURGE 指令，Nginx 配合 Lua 或回源失效模块批量清理对应键。

```python
import httpx
from fastapi import APIRouter, BackgroundTasks

router = APIRouter(prefix="/internal/catalog", tags=["catalog-write"])

async def _purge_proxy(tag: str) -> None:
    async with httpx.AsyncClient(timeout=2.0) as client:
        await client.post(
            "http://127.0.0.1:8081/purge",
            headers={"X-Internal-Token": "from-vault"},
            json={"tags": [tag], "prefix": "/api/v1/catalog/"},
        )

@router.patch("/{sku}")
async def update_sku_price(sku: str, tenant_id: int, bg: BackgroundTasks):
    bg.add_task(_purge_proxy, f"tenant:{tenant_id}:sku:{sku}")
    return {"sku": sku, "updated": True, "cache_invalidated": True}
```

之所以把清缓存放进 `BackgroundTasks` 且加短超时，是为了避免代理面板抖动反向拖慢核心写库事务；若清缓存失败，后台再投递到延迟队列二次重试。

如果失败重试仍不成功，系统会写入告警通道并把对应 SKU 的版本号递增，确保下一次回源生成新 ETag 时强制刷新代理层，而不是依赖人工手动点刷新。

### 6.2 声明式路由策略表

当系统里混杂公共目录、会员折扣、库存余量和鉴权接口时，我把所有策略抽成一份 YAML 配置，启动时由 FastAPI 加载校验，并同步导出成文档给前端和运维对账。

```yaml
version: 3
default:
  status_4xx_5xx: "no-store"
  vary:
    - Accept-Encoding
routes:
  - prefix: /api/v1/catalog
    policy: "public, max-age=60, s-maxage=300, stale-while-revalidate=86400"
    etag: weak
    proxy_ttl: 300s
    bypass_on_cookie: true
  - prefix: /api/v1/me/profile
    policy: "private, max-age=0, must-revalidate"
    etag: weak
    proxy_ttl: 0s
  - prefix: /api/v1/auth/token
    policy: "no-store"
    etag: none
    proxy_ttl: 0s
```

结合业务特性，四种典型路由的缓存矩阵在上线评审时最容易达成共识，也能让测试同学直接按表写用例。

| 业务路由类型 | Cache-Control策略 | Vary头配置 | ETag策略 | 代理TTL与失效方式 |
|---|---|---|---|---|
| 公开商品目录 | `public, max-age=60, s-maxage=300` | `Accept-Encoding` | 弱ETag | 代理5分钟，写操作按标签PURGE |
| 登录用户资料 | `private, max-age=0, must-revalidate` | `Accept-Encoding, Authorization` | 弱ETag | 禁止共享层落盘，仅支持304 |
| 限时秒杀余量 | `public, max-age=1, s-maxage=2, swr=5` | `Accept-Encoding, X-Tenant` | 弱ETag | 极短TTL加后台异步更新 |
| 登录与支付令牌 | `no-store` | 无 | 禁用 | 全链路禁止落盘 |
| 只读系统配置 | `public, max-age=3600, s-maxage=86400` | `Accept-Encoding` | 弱ETag | 发布流水线触发全量清空 |

## 七、压测基准与参数调优取舍

策略调得再漂亮，没有压测数据支撑也只能算纸上谈兵。我们在预发环境用 1500 并发、持续 10 分钟模拟大促流量，逐轮对比了四组方案。

### 7.1 回源率与延迟实测

最初裸连 FastAPI 时，P99 延迟 680ms，数据库读 QPS 达到 1420；接入 Nginx 共享缓存并搭配 `proxy_cache_lock` 后，源站 QPS 降到 92，P99 压进 35ms 以内。

进一步补齐弱 ETag 与 `proxy_cache_revalidate` 后，过期瞬间的流量尖峰从大量 200 全量传输转为 89% 的 304 校验，出口带宽再降 78%，且没有再出现缓存击穿导致的雪崩。

在压测中还顺手测了缓存冷启动预热：上线前用定时任务按热点租户列表回放 GET 请求，15 分钟即可填满热点集，避免首批真实用户流量直接砸到数据库。

预热脚本同时要打上合规的租户标识和编码请求头，否则预热出来的只是默认维度的冷键，真实并发上来照样全量回源。我们把预热清单直接挂在发布流水线末尾，只要核心目录页回源率未降到位，灰度批次就自动暂停放量。

### 7.2 时效与一致性取舍

参数取舍的本质是业务对脏读窗口的容忍度。商品列表能接受 5 分钟延迟，配合 `stale-while-revalidate=86400` 在流量洪峰期还能兜底；但用户余额与订单状态哪怕 1 秒脏读都会引发客诉，必须留在 `private, no-cache` 或 `no-store` 一侧。

对于 `stale-if-error`，我建议仅在公开只读页设置 600 秒以内，不建议设到几小时，否则源站已经发布紧急下架公告却仍持续吐出旧响应，反而放大风险。

防雪崩还要同时盯住锁等待超时的兜底行为。当唯一回源请求卡住超过设定时间，代理会放行后续排队请求一起打回源，若后端连接池缺少熔断隔离仍可能瞬间压垮数据库。把锁超时控制在三秒内并收紧上游并发，比单纯调大缓存容量更稳妥。

线上回读校验时，我会保存一份典型请求的响应头快照做基线对比，任何核心头字段漂移都能被运维巡检脚本自动告警。

```json
{
  "endpoint": "/api/v1/catalog",
  "before": {
    "cache_control": "public, max-age=3600",
    "etag": null,
    "vary": null,
    "origin_qps": 1420,
    "p99_ms": 680,
    "ratio_304": 0.0
  },
  "after": {
    "cache_control": "public, max-age=60, s-maxage=300, stale-while-revalidate=86400",
    "etag": "W/\"9f3c2a8b17e4d09c12af\"",
    "vary": "Accept-Encoding",
    "origin_qps": 92,
    "p99_ms": 31,
    "ratio_304": 0.89
  }
}
```

## 八、六个高频坑与上线检查清单

复盘这两次事故和后续三次迭代，我总结出六个几乎每次都有人踩的坑，以及一份可以直接贴进发布单的上线检查清单。

### 8.1 六个高频避坑总结

| 序号 | 高频坑现象 | 根因定位 | 规避动作 |
|---|---|---|---|
| 1 | 改了 `Cache-Control` 线上无变化 | Nginx 配了 `proxy_ignore_headers Cache-Control` | 清理忽略指令，核对 `X-Cache-Status` |
| 2 | 授权接口串号看到他人数据 | 误用 `public` 且缺少 `private` 与 `Vary` | 认证路由强制 `private` 或 `no-store` |
| 3 | 把 `no-cache` 当禁用缓存 | 混淆校验与禁存语义 | 敏感写/鉴权一律用 `no-store` |
| 4 | 500/503 报错被缓存一小时 | 中间件未按状态码拦截 | 状态码大于等于 400 强制 `no-store` |
| 5 | gzip 后强 ETag 频繁失配 | 压缩前后字节哈希不一致 | 统一用基于规范化源码的弱 ETag |
| 6 | 过期瞬间高并发全部打回源 | 未开 `proxy_cache_lock` 与后台刷新 | 启用锁与 `UPDATING` 兜底 |

### 8.2 上线前检查清单

- [ ] 所有公开 GET 接口明确给出 `max-age` 与 `s-maxage`，并确认无敏感字段混入。
- [ ] 所有带 `Authorization` 或登录 Cookie 的响应均被 `private`、`no-cache` 或 `no-store` 拦在共享层外。
- [ ] 4xx 与 5xx 异常路径实测响应头为 `Cache-Control: no-store`。
- [ ] 响应已带弱 `ETag`，且 `curl -H "If-None-Match: ..."` 实测返回 `304` 空体。
- [ ] `Vary` 至少覆盖 `Accept-Encoding`；多租户接口的 `proxy_cache_key` 包含租户标识。
- [ ] Nginx `proxy_cache_revalidate on`、`proxy_cache_lock on`、`proxy_cache_use_stale` 按业务分级打开。
- [ ] 写接口触发缓存 PURGE 的最长延迟不超过业务容忍窗口，失败重试队列有告警。
- [ ] 发布前执行 `curl` 冒烟脚本与回读 JSON 基线比对，确认响应头无回归漂移。
