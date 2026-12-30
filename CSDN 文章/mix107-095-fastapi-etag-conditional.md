# FastAPI 条件请求与 ETag 实现解析：If-None-Match 与 304 协商缓存

> 高并发 API 服务中，重复传输未变更的 JSON 响应会持续消耗出口带宽与序列化算力。基于 HTTP 协商缓存机制，在 FastAPI 中结合 `ETag` 与 `If-None-Match` 返回 `304 Not Modified`，能够在保证数据实时一致性的前提下消除冗余载荷传输。

## 一、HTTP协商缓存与ETag协议语义

HTTP 缓存体系通常分为强缓存与协商缓存两个阶段，二者通过响应头协同工作以降低服务端负载。

强缓存依赖 `Cache-Control` 中的 `max-age` 指令或 `Expires` 时间戳，在有效期内客户端直接读取本地副本而不发起网络请求。

当强缓存过期或客户端设置了 `no-cache` 时，请求进入协商缓存阶段，由服务端验证本地副本是否仍然有效。

需要区分 `no-cache` 与 `no-store` 的语义差异：前者允许本地缓存副本但每次复用前必须向源站验证，后者则彻底禁止存储任何响应内容。

### 1.1 强缓存与协商缓存协同机制

协商缓存提供两套验证维度：基于时间戳的 `Last-Modified` / `If-Modified-Since`，以及基于内容摘要或版本标识的 `ETag` / `If-None-Match`。

相比秒级精度的 `Last-Modified`，`ETag` 具备更高的辨识精度，适合一秒内多次变更、动态计算结果或跨节点时间戳难以严格同步的接口。

根据 RFC 9110 第 13.1.2 节规定，当请求同时携带 `If-None-Match` 与 `If-Modified-Since` 时，服务端必须优先依据 `If-None-Match` 判定结果。

### 1.2 强验证器与弱验证器差异

HTTP 协议将 `ETag` 划分为强验证器（Strong Validator）与弱验证器（Weak Validator），前缀严格区分大小写。

强验证器采用双引号包裹的不透明字符串，例如 `"a94a8fe5ccb19ba6"`，要求资源在字节级完全一致，包括编码与压缩格式。

弱验证器以大写的 `W/` 作为前缀，例如 `W/"v12-summary"`，表示资源在语义上等价，但允许存在空白字符、字段顺序或压缩格式等细微字节差异。

| 对比维度 | 强验证器（Strong ETag） | 弱验证器（Weak ETag） |
| --- | --- | --- |
| 语法格式 | `"opaque-tag"`，无前缀 | `W/"opaque-tag"`，前缀区分大小写 |
| 等价语义 | 要求响应体字节级完全一致 | 允许字节不同但业务语义等价 |
| 比较算法 | 强比较：双方均非弱标签且字符串相等 | 弱比较：忽略 `W/` 后比较字符串 |
| 条件请求支持 | 支持 `If-None-Match`、`If-Match`、`If-Range` | 仅建议用于 `If-None-Match` 缓存协商 |
| 动态压缩兼容 | 开启流式压缩后需降级或区分编码 | 可跨压缩格式保持语义标识不变 |

为了在 FastAPI 接口中规范表达缓存策略，客户端与网关交互时的核心元数据通常包含如下字段组合：

```json
{
  "request_headers": {
    "If-None-Match": "\"f1e2d3c4b5a6\"",
    "Accept-Encoding": "gzip, br"
  },
  "response_304_headers": {
    "ETag": "\"f1e2d3c4b5a6\"",
    "Cache-Control": "public, max-age=0, must-revalidate",
    "Vary": "Accept-Encoding"
  }
}
```

## 二、If-None-Match校验流程

当服务端收到带有 `If-None-Match` 请求头的请求时，需要按照 RFC 9110 定义的解析与比较流程处理，避免因格式解析错误导致缓存失效或状态码误判。

以下流程图展示了 FastAPI 接口从接收条件请求到决定返回 `304` 或 `200` 的完整分支路径：

```mermaid
flowchart TD
    A["接收请求 GET/HEAD"] --> B{"存在 ETag 与请求头?"}
    B -- "无 If-None-Match" --> E["执行完整业务逻辑"]
    B -- "存在 If-None-Match" --> C{"通配符 * 或弱比较命中?"}
    C -- "命中 (GET/HEAD)" --> D["返回 304 Not Modified 与空响应体"]
    C -- "命中 (非安全方法)" --> F["返回 412 Precondition Failed"]
    C -- "未命中" --> E
    E --> G["附加 ETag 与 Cache-Control 返回 200"]
```

### 2.1 多标签列表与通配符匹配

实际请求中的 `If-None-Match` 请求头可能不是单个标签，而是包含多个候选标签的逗号分隔列表，例如 `W/"v1", "v2"`。

如果中间代理或客户端缓存了不同 `Vary` 维度（如不同语言或压缩编码）的多个历史副本，就会在一次请求中携带多个候选值。

此外，客户端还可能发送通配符 `If-None-Match: *`，表示只要目标资源当前存在任意有效表示，即视为条件匹配成功。

在校验 `If-None-Match` 时，HTTP 规范要求使用**弱比较函数**：只要剥离 `W/` 前缀后的双引号字符串与当前资源标签相等，即判定命中。

若请求头中存在格式损坏的孤立引号或非法空白字符，解析器应仅提取合法的实体标签片段，避免因单个异常标签阻断其余候选标签匹配。

### 2.2 304响应头保留与裁剪规范

一旦条件命中并返回 `304 Not Modified`，服务端必须确保响应体完全为空，同时不能随意丢弃关键缓存控制头部。

RFC 9110 明确指出，`304` 响应应当保留原本在 `200 OK` 中会返回的 `ETag`、`Cache-Control`、`Expires`、`Date`、`Vary` 与 `Content-Location`。

与此同时，`304` 响应不应携带实体的 `Content-Length` 与 `Content-Type` 描述，避免部分严格解析 HTTP 帧的客户端或代理产生边界误判。

针对 GET 与 HEAD 之外的写操作方法（如 PUT、PATCH），若客户端携带 `If-None-Match: *` 且资源已存在，服务端必须返回 `412 Precondition Failed` 而非 `304`。

## 三、FastAPI中ETag生成与对比

在 FastAPI 应用中生成 `ETag` 存在两条主流技术路线：对最终序列化响应体计算摘要，或基于业务实体的版本号与更新时间直接推导。

两种方式在计算时机、CPU 开销以及与 ORM 查询的耦合度上存在显著差异，需要根据接口的数据结构进行选择。

### 3.1 响应体哈希与版本号方案

响应体哈希方案对序列化后的 JSON 字节流计算 SHA-256 或 BLAKE2b 摘要，并截取前 16 至 32 个十六进制字符作为 `ETag`。

该方案实现通用且无需修改数据库表结构，但缺点在于服务端仍需完成数据库查询与 JSON 序列化，仅节省了网络传输带宽。

版本号推导方案在请求进入业务逻辑前，仅执行一次轻量主键查询获取 `version` 字段与 `updated_at` 时间戳，直接拼接生成 `ETag`。

如果版本号命中 `If-None-Match`，服务端可跳过大字段读取、关联表聚合与 Pydantic 序列化，同时节省数据库 I/O 与应用层 CPU。

下面的 Python 工具模块实现了符合 RFC 9110 标准的 `ETag` 格式化、多值请求头解析以及弱比较校验逻辑：

```python
import hashlib
import re

ETAG_ITEM_RE = re.compile(r'(?:W/)?"([^"]*)"')

def build_etag(raw: bytes | str, weak: bool = False) -> str:
    data = raw.encode("utf-8") if isinstance(raw, str) else raw
    digest = hashlib.blake2b(data, digest_size=16).hexdigest()
    return f'W/"{digest}"' if weak else f'"{digest}"'

def strip_weak(tag: str) -> str:
    t = tag.strip()
    return t[2:] if t.startswith("W/") else t

def match_if_none_match(header: str | None, current_etag: str) -> bool:
    if not header:
        return False
    if header.strip() == "*":
        return True
    target = strip_weak(current_etag).strip('"')
    return any(m == target for m in ETAG_ITEM_RE.findall(header))
```

### 3.2 流式响应与弱标签取舍

对于导出大文件或使用 `StreamingResponse` 分块吐出数据的接口，服务端在发送首字节前无法获取完整内容长度与全量哈希。

此类接口若强行在内存中缓存全部字节以计算强 `ETag`，会抵消流式传输的低内存优势，甚至引发内存峰值飙升。

因此，流式接口更适合使用基于元数据（例如快照批次号、文件大小与修改时间）构建的弱验证器 `W/"batch-42-1048576"`。

如果接口返回静态文件或预生成归档，可以直接借助文件系统 `inode`、字节大小与 `mtime_ns` 组合构造稳定标签，避免每次请求重复读取磁盘。

此外，在多副本微服务架构中，若采用文件 `inode` 生成标签，需确认各节点挂载的是同一共享存储卷，否则不同宿主机上的同一文件将生成不一致的校验值。

## 四、FastAPI中间件与依赖实现

在 FastAPI 框架中，落地条件请求主要有路由内部构造、路由级 `Depends` 依赖注入以及全局 ASGI 中间件三种架构模式。

三种方案在代码侵入性、跳过重计算的颗粒度以及对 Pydantic `response_model` 的兼容性方面各有侧重。

| 实现模式 | 拦截时机 | 是否省去数据库查询 | 适用范围 | 维护复杂度 |
| --- | --- | --- | --- | --- |
| 路由内手动构造 | 业务查询后直接返回 | 仅版本号方案可省去 | 少数核心大响应接口 | 较高，需逐个路由编写 |
| `Depends` 依赖注入 | 进入路由函数前执行 | 否（若依附轻量查询则是） | 需要精细化校验的高频资源 | 中等，可复用依赖函数 |
| 全局纯 ASGI 中间件 | 路由序列化完成、发包前 | 否（仍执行视图函数） | 全站统一降低出口带宽 | 较低，与业务路由解耦 |
| 反向代理层注入 | 网关回源响应阶段 | 否（命中边缘缓存除外） | 静态资源或低实时性接口 | 最低，零应用代码改动 |

### 4.1 路由依赖声明式校验模式

借助 FastAPI 的 `Depends` 与自定义条件函数，可以在路由处理函数内部以声明式方式完成 `304` 提前返回。

需要注意 FastAPI 的一个框架特性：当路由声明了 `response_model` 时，若函数直接返回 `Response(status_code=304)` 实例，框架会自动跳过响应模型校验与 JSON 编码，直接输出空响应体。

若依赖或路由返回的是普通字典且未中断执行，则无法发出合法的无响应体 `304` 报文，因此必须显式返回 `Response` 对象。

下面展示通过依赖获取资源版本摘要并判定条件请求的典型写法，该代码同时兼顾 `Cache-Control` 与 `ETag` 输出：

```python
from fastapi import FastAPI, Header, Response

app = FastAPI()
ITEMS = {"doc-1": {"version": 7, "body": "long-content-payload"}}

@app.get("/items/{item_id}")
def get_item(
    item_id: str,
    response: Response,
    if_none_match: str | None = Header(default=None),
):
    item = ITEMS[item_id]
    etag = f'"{item_id}-v{item["version"]}"'
    cache_headers = {
        "ETag": etag,
        "Cache-Control": "public, max-age=0, must-revalidate",
    }
    if match_if_none_match(if_none_match, etag):
        return Response(status_code=304, headers=cache_headers)
    for k, v in cache_headers.items():
        response.headers[k] = v
    return item
```

### 4.2 全局ASGI中间件拦截模式

如果工程中存在大量只读列表或配置读取接口，逐一编写条件判断会带来重复样板代码，此时可采用全局纯 ASGI 中间件统一接管。

在 Starlette 与 FastAPI 生态中，直接实现基于 `__call__(self, scope, receive, send)` 的纯 ASGI 中间件，比继承 `BaseHTTPMiddleware` 更高效，能够避免额外的异步流拷贝开销。

中间件在拦截到 `http.response.start` 与 `http.response.body` 事件时，仅对状态码为 `200`、非流式且属于 `GET` 或 `HEAD` 的响应收集字节体并计算摘要。

以下纯 ASGI 中间件代码演示了如何拦截响应体、注入 `ETag` 并在匹配 `If-None-Match` 时改写为 `304 Not Modified`：

```python
from starlette.datastructures import Headers, MutableHeaders
from starlette.types import ASGIApp, Message, Receive, Scope, Send

class ETagMiddleware:
    def __init__(self, app: ASGIApp, max_body_bytes: int = 2_097_152) -> None:
        self.app = app
        self.max_body_bytes = max_body_bytes

    async def __call__(self, scope: Scope, receive: Receive, send: Send) -> None:
        if scope["type"] != "http" or scope["method"] not in ("GET", "HEAD"):
            await self.app(scope, receive, send)
            return
        req_inm = Headers(scope=scope).get("if-none-match")
        meta: dict = {"status": 200, "headers": [], "chunks": [], "size": 0}
        await self._run_buffered(scope, receive, send, req_inm, meta)
```

为了保证长连接安全与内存边界，上述 `_run_buffered` 方法应当限制缓冲上限（例如示例中的 `2 MiB`）：

- 当响应未自带 `ETag` 且累计体积未超过 `max_body_bytes` 时，在 `more_body=False` 阶段拼接字节并计算摘要。
- 若中间件检测到路由已经自行设置了 `ETag` 或返回状态码不是 `200`，则直接透传原始事件帧而不二次缓冲。
- 匹配命中后，构造 `status=304` 的 `http.response.start` 消息并剔除 `Content-Length`，随后发送空字节结束帧 `{"type": "http.response.body", "body": b""}`。

## 五、条件写入与并发乐观锁扩展

除了面向读请求的 `304` 协商缓存，条件请求协议族的另一半核心能力在于配合 `If-Match` 与 `412 Precondition Failed` 实现无锁并发控制。

在多客户端同时编辑同一配置项或订单记录的场景下，后提交的写入请求若未校验数据版本，极易产生“丢失更新（Lost Update）”问题。

### 5.1 If-Match与412校验

与 `If-None-Match` 相反，`If-Match` 要求服务端执行**强比较**，且仅在标签完全匹配时才允许执行 `PUT`、`PATCH` 或 `DELETE` 操作。

客户端在发起更新前先通过 `GET` 获取最新状态及强 `ETag`（例如 `"order-99-v4"`），随后在写请求中携带 `If-Match: "order-99-v4"`。

如果数据库中的记录已被其他并发请求修改为版本 `v5`，则强比较失败，接口立即中止写入并返回状态码 `412 Precondition Failed`。

下表整理了四种常见条件请求头在读写方法下的协议行为差异：

| 请求头名称 | 比较规则 | 安全方法（GET/HEAD）命中行为 | 写入方法（PUT/PATCH）失配行为 |
| --- | --- | --- | --- |
| `If-None-Match` | 弱比较 | 返回 `304 Not Modified` | 忽略（命中时返回 `412`） |
| `If-Match` | 强比较 | 未命中返回 `412` | 返回 `412 Precondition Failed` |
| `If-Modified-Since` | 时间戳比较 | 未变更返回 `304` | 协议不推荐用于写入校验 |
| `If-Unmodified-Since` | 时间戳比较 | 已变更返回 `412` | 返回 `412 Precondition Failed` |

### 5.2 资源更新冲突预防机制

在持久化层落地 `If-Match` 时，切忌仅在应用内存里先查后改，因为读取校验与执行更新之间仍存在并发时间窗口。

正确的实现方式是将期望版本号下推至 SQL 的 `WHERE` 条件中，依靠数据库行级锁与受影响行数（rowcount）完成原子判定。

以下 SQL 语句展示了带乐观锁版本号的原子更新写法，只有版本一致时才会递增版本号并更新字段：

```sql
CREATE TABLE IF NOT EXISTS api_configs (
    config_key VARCHAR(64) PRIMARY KEY,
    payload_json TEXT NOT NULL,
    version BIGINT NOT NULL DEFAULT 1,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

UPDATE api_configs
SET payload_json = :new_payload,
    version = version + 1,
    updated_at = CURRENT_TIMESTAMP
WHERE config_key = :key
  AND version = :expected_version;
```

在 FastAPI 路由中结合该原子更新逻辑，只需解析 `If-Match` 提取期望版本号并检查受影响行数是否为 `1`，具体实现如下：

```python
from fastapi import Header, HTTPException

@app.put("/configs/{key}")
def update_config(
    key: str,
    body: dict,
    if_match: str | None = Header(default=None),
):
    if not if_match:
        raise HTTPException(status_code=428, detail="If-Match required")
    expected_ver = parse_version_etag(if_match)
    updated = repo_cas_update(key, body, expected_ver)
    if not updated:
        raise HTTPException(status_code=412, detail="ETag mismatch")
    new_etag = f'"{key}-v{expected_ver + 1}"'
    return Response(status_code=200, headers={"ETag": new_etag})
```

上述代码同时引入了 `428 Precondition Required` 状态码，用于在强制开启乐观锁保护的接口上拦截未携带 `If-Match` 的盲写请求。

在数据库事务提交后，服务端还应将最新生成的强 `ETag` 写入响应头，便于客户端立即更新本地所持有的版本凭据，防止连续编辑时触发自身引发的冲突。

## 六、反向代理与压缩对ETag影响

当 FastAPI 部署在 Nginx、Envoy 或云厂商 CDN 后方时，边缘层动态开启 HTTP 压缩或缓存策略往往会改写源站生成的 `ETag`。

如果不了解代理层对验证器的改写规则，极易出现上游发出强标签、客户端收到弱标签、回源校验却意外失配的现象。

### 6.1 Gzip压缩引发弱标签降级

以 Nginx 为例，当上游 FastAPI 返回未压缩的 JSON 响应并附带强标签 `"abc123"` 时，若 Nginx 启用了动态 `gzip on` 模块，响应体字节流在代理层发生了变换。

为了遵循 RFC 9110 关于强验证器必须对应字节级一致的约束，Nginx 会在压缩响应的同时自动将强 `ETag` 降级为弱标签 `W/"abc123"`。

此时若客户端后续携带 `If-None-Match: W/"abc123"` 请求 FastAPI，而后端路由却错误地使用字符串全等（`==`）而非弱比较，就会导致 `304` 协商彻底失效。

反之，若客户端携带 `W/"abc123"` 向带有强校验逻辑的 `If-Match` 写入接口发起更新，降级后的弱标签将直接触发 `412` 拒绝写入。

### 6.2 Nginx与CDN透传配置

针对反向代理场景，工程上可通过两条路径消除压缩与标签不一致带来的隐患：

- 所有 `If-None-Match` 校验严格采用剥离 `W/` 的弱比较函数，确保即使代理层执行了弱降级，GET 查询仍能正常命中 `304`。
- 对需支持 `If-Match` 的写入接口或需要保留强标签的静态资源，由应用端或预先压缩产物（如 `gzip_static`）提供按 `Vary: Accept-Encoding` 区分的独立标签。

下面是一份兼顾 FastAPI 协商缓存头透传、动态压缩与代理缓冲控制的 Nginx 配置片段：

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:8000;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header If-None-Match $http_if_none_match;
    proxy_set_header If-Match $http_if_match;
    gzip on;
    gzip_types application/json text/plain;
    gzip_min_length 1024;
    add_header Vary Accept-Encoding always;
}
```

如果上游 FastAPI 已挂载 `GZipMiddleware`，需要注意压缩中间件与 `ETagMiddleware` 的注册顺序：在 FastAPI 中后注册的中间件处于最外层。

因此应当确保压缩逻辑在内层或与基于编码的哈希计算对齐，避免不同 `Accept-Encoding` 客户端共享同一强标签。

针对跨地域 CDN 分发场景，若边缘节点同时开启了图片格式转换或动态脚本压缩，建议直接在源站输出 `Vary: Accept-Encoding` 并对可变表述启用弱标签。

这样可以保证源站在接收边缘回源条件请求时，不会因压缩算法版本升级而造成大面积协商缓存穿透。

## 七、带宽节省推导与边界评估

启用 `ETag` 与 `304` 协商缓存并非没有代价，服务端引入了摘要计算或版本查询开销，因此需要量化对比带宽收益与计算成本。

### 7.1 假设场景下的传输开销推导

以下采用一组假设输入参数进行推导演示，用于说明协商缓存对网络出口流量的影响规律。

假设某只读配置列表接口单次 `200 OK` 完整 JSON 响应体大小为 `48 KB`（约 `49,152` 字节），HTTP 响应头占用 `450` 字节，总报文约 `49,602` 字节。

再假设同一接口在命中 `If-None-Match` 返回 `304 Not Modified` 时，仅包含 `300` 字节响应头与 `0` 字节响应体。

在假设请求总量为每分钟 `10,000` 次且缓存命中率为 `75%`（即 `7,500` 次返回 `304`，`2,500` 次返回 `200`）的条件下，计算结果如下：

- 未启用协商缓存时，每分钟传输总量约为 `10,000 × 49,602 ≈ 496.02 MB`（约 `66.1 Mbps`）。
- 启用 `304` 协商后，每分钟传输总量约为 `2,500 × 49,602 + 7,500 × 300 ≈ 126.26 MB`（约 `16.8 Mbps`），出口带宽理论降幅约 `74.5%`。

可以使用以下 `curl` 命令对本地运行的 FastAPI 服务进行端到端验证，观察 `ETag` 获取与 `304` 空响应体表现：

```bash
# 1. 首次请求获取 ETag 与响应头
curl -i http://127.0.0.1:8000/items/doc-1

# 2. 携带上一步得到的标签发起条件请求，预期返回 304 Not Modified
curl -i -H 'If-None-Match: "doc-1-v7"' http://127.0.0.1:8000/items/doc-1

# 3. 测试强匹配写入接口在版本号过期时的 412 拦截效果
curl -i -X PUT -H 'If-Match: "cfg-v1"' \
  -H 'Content-Type: application/json' -d '{"flag":true}' \
  http://127.0.0.1:8000/configs/feature-a
```

### 7.2 适用接口与反模式识别

并非所有 FastAPI 路由都适合开启全局 `ETag` 校验，错误应用于高频变动或极小载荷接口反而会增加无谓开销。

以下几类接口建议优先接入条件请求：体积较大的字典列表、低频变更的元数据目录、分页查询快照以及需要防并发覆盖的配置编辑接口。

相反，包含以下特征的接口属于 `ETag` 反模式，应当显式豁免或跳过计算：

- 响应体不足 `512` 字节的简单状态探针（如 `/health`），`304` 报文头开销接近甚至大于原载荷。
- 每次请求均包含动态时间戳、随机 `request_id` 或实时计数的接口，响应字节每次都不同，导致 `ETag` 永远无法命中。
- 带有 `Set-Cookie` 或高度个性化敏感字段却未配合 `Cache-Control: private` 与 `Vary` 隔离的接口，容易引发多用户间缓存串读风险。
- 涉及分页偏移量频繁跳变且总页数实时递增的异步消息流接口，由于前后页边界持续漂移，即便缓存单个分片也很难获得稳定收益。

## 八、核心要点总结与上线检查清单

合理设计 `ETag` 与条件请求机制，可将高频读接口从纯数据传输优化为轻量状态校验，并兼顾写接口的并发安全。

### 8.1 协商缓存关键技术要点

全链路稳定运行需要同时满足协议语义正确性、框架中间件协作与数据库并发一致性三项原则：

- `If-None-Match` 始终执行忽略 `W/` 的弱比较并支持逗号分隔多值与通配符 `*`，`If-Match` 则必须执行强比较。
- 返回 `304 Not Modified` 时响应体必须为空，且完整保留 `ETag`、`Cache-Control` 与 `Vary` 等元信息头部。
- 对仅省去网络带宽不足以缓解数据库压力的热点接口，应优先采用版本号推导方案，在业务查询与序列化之前直接短路返回 `304`。

### 8.2 生产环境上线检查清单

在将 FastAPI 条件请求特性部署至正式环境前，建议逐项核对以下清单：

1. 确认所有受 `ETag` 控制的路由均显式设置了 `Cache-Control`（例如 `private, max-age=0, must-revalidate`），防止浏览器或中间节点误用启发式强缓存。
2. 检查响应 JSON 中是否混入了随每次请求变化的字段（如 `trace_id` 或 `server_time`），如有则需改用业务版本号生成 `ETag`。
3. 核验 `304` 分支的响应头是否未包含 `Content-Length` 且保留了 `Vary`（如 `Vary: Accept-Encoding, Authorization`）。
4. 验证在经由 Nginx 或云端网关开启 Gzip 压缩后，`If-None-Match` 携带 `W/` 弱标签回源依然能够准确返回 `304`。
5. 若接口同时启用了 `If-Match` 乐观锁，需确认更新语句在数据库层面具备原子版本校验，并对缺失 `If-Match` 的请求返回 `428` 或明确业务拒绝码。
