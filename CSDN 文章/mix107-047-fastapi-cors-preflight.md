# FastAPI CORS 中间件与预检请求解析：凭证携带与白名单校验

> 前后端分离架构下，浏览器同源策略会在跨域访问阶段拦截未授权响应，并在非简单请求触发时自动发起 `OPTIONS` 预检。当接口涉及 Cookie 或自定义认证首部时，FastAPI 中间件挂载顺序、凭证与通配符互斥以及网关双重注头往往成为请求失败的核心诱因。本文从协议约束、中间件链路、白名单校验与排查手段展开客观解析。

## 一、同源策略与跨域预检判定机制

浏览器的同源策略是客户端安全模型的基础边界，旨在隔离不同来源脚本对敏感响应数据的读取权限。该策略不依赖后端框架实现，而是由浏览器内核在发送请求前与解析响应时强制执行。

### 1.1 同源三要素与跨源场景界定

HTTP 协议对同源的判定严格取决于协议、主机名与端口三个维度。只要其中任意一项存在差异，即被浏览器归类为跨源访问。

在典型前后端分离部署中，前端静态资源常托管于独立域名，而 FastAPI 接口服务监听于另一子域或本地调试端口。即便两者位于同一台物理主机，只要端口或子域不同，脚本发起的异步请求均须经过 CORS 校验。

需要明确的是，同源策略主要约束 Fetch 与 XMLHttpRequest 等脚本网络调用。常规图片标签加载资源并不受读取响应体的跨域限制，但现代单页应用几乎全部依赖脚本交互 JSON 数据，因此服务端必须给出规范的 CORS 响应头。

### 1.2 简单请求与预检触发条件

根据 Fetch 规范，浏览器并非对所有跨源请求都先发送预检。只有全部满足简单请求约束的调用才会直发目标接口，其余情况均须先行发起 `OPTIONS` 预检以确认服务端许可。

| 判定维度 | 简单请求允许范围 | 触发预检的典型情形 | 协议层作用 |
| --- | --- | --- | --- |
| 请求方法 | `GET`、`HEAD`、`POST` | 使用 `PUT`、`DELETE`、`PATCH` | 防止未授权变更方法直达路由 |
| 请求首部 | 仅限标准安全首部 | 携带 `Authorization`、`X-Trace-Id` | 确认服务端显式放行自定义头 |
| 内容类型 | 纯文本、表单编码类型 | 发送 `application/json` 请求体 | 避免跨源脚本直接注入结构化载荷 |
| 事件监听 | 无自定义上传进度监听 | 注册上传进度回调对象 | 防止跨源探测上传状态 |

由上表可知，现代 RESTful 接口普遍采用 JSON 载荷并携带令牌首部，这两项特征决定了绝大多数业务写入请求在首次访问时必然触发预检。

### 1.3 预检请求浏览器交互时序

当请求触发预检条件时，浏览器会挂起真实请求，优先构造带有 `Origin` 与预检方法声明的 `OPTIONS` 报文发送至服务端。

```mermaid
flowchart TD
    A["前端发起 Fetch (JSON + Cookie)"] --> B{"符合简单请求?"}
    B -- "是" --> C["直发主请求并附带 Origin"]
    B -- "否" --> D["挂起主请求并发送 OPTIONS 预检"]
    D --> E["FastAPI CORSMiddleware 拦截"]
    E --> F{"Origin 与方法/头通过?"}
    F -- "否" --> G["返回 400 并阻断主请求"]
    F -- "是" --> H["返回 200 及允许响应头"]
    H --> I["浏览器校验通过并发送主请求"]
    C --> J["服务端校验并附带 CORS 头"]
```

若预检返回的 HTTP 状态码不在 2xx 区间，或响应头缺少匹配的允许源字段，浏览器将立即中止后续真实请求，此时业务路由函数不会被执行。

## 二、FastAPI 跨域中间件执行链路

FastAPI 底层基于 Starlette 构建异步 Web 能力，其 `CORSMiddleware` 本质上是对 Starlette 同名 ASGI 中间件的封装。理解其在调用栈中的执行顺序，是避免配置失效的关键。

### 2.1 中间件挂载顺序与生命周期

在 FastAPI 中多次调用 `add_middleware` 时，底层采用后进先出（LIFO）的洋葱包裹模型。最后注册的中间件位于调用链最外层，最先接收客户端请求，也最后完成响应收尾。

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from starlette.middleware.base import BaseHTTPMiddleware

app = FastAPI()

class TraceMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        res = await call_next(request)
        res.headers["X-Trace-Source"] = "fastapi"
        return res

app.add_middleware(TraceMiddleware)
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://app.example.com"],
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
)
```

上述代码将 `CORSMiddleware` 放在最后注册，使其处于最外层。若将鉴权中间件写在跨域中间件之后，鉴权逻辑会率先拦截不带令牌的 `OPTIONS` 预检并返回 `401`，导致浏览器直接阻断请求。

### 2.2 预检分流与普通请求响应

`CORSMiddleware` 接到请求后，首先检索请求头中的 `origin` 字段。若缺少该字段，说明来源并非浏览器跨源上下文，中间件直接将请求透传至内层应用，不附加额外响应头。

当请求方法为 `OPTIONS` 且携带 `access-control-request-method` 时，中间件将其识别为标准预检，直接生成预检响应并终止向下游传递，不会触发后续业务路由与依赖注入。

对于携带 `origin` 的普通请求，中间件会先放行至下游路由生成响应报文，待响应沿调用链回溯时，再注入允许源、凭证标志以及缓存变体标识。

### 2.3 异常中间件与响应头丢失

在运行阶段常见一类隐蔽现象：正常请求跨域无误，一旦后端抛出未捕获的 `500` 异常，浏览器控制台却提示缺少允许源响应头，从而掩盖了真实异常详情。

这一现象源自 ASGI 栈中 `ServerErrorMiddleware` 的默认位置。当未捕获异常穿透 `CORSMiddleware` 并由更外层的错误兜底模块生成响应时，该错误报文不会再次经过跨域中间件的出栈增强流程。

```python
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

@app.exception_handler(Exception)
async def global_error_handler(request: Request, exc: Exception):
    return JSONResponse(status_code=500, content={"code": "ERR_500"})

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://app.example.com"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

通过注册全局异常处理器，未捕获错误会在内层转化为标准 `JSONResponse` 并沿原路返回。响应对象依然经过 `CORSMiddleware` 处理阶段，从而确保异常响应也保留完整跨域首部。

## 三、凭证携带与通配符冲突约束

携带身份凭证是管理后台与安全接口的高频需求，也是跨域配置中最容易违反 Fetch 协议互斥规则的环节。理解协议约束有助于区分框架缺陷与安全防线。

### 3.1 凭证携带语义与协议互斥

在浏览器 CORS 规范中，凭证涵盖 Cookie、TLS 客户端证书以及浏览器自动管理的认证信息。需要区分的是，前端手动写入令牌首部虽属业务认证，但真正依赖 `allow_credentials` 开关的核心对象是 Cookie 的读取与自动附带行为。

协议明确规定：当服务端声明允许携带凭证时，允许源响应头绝对不能返回通配符 `*`，且方法与请求头在带凭证模式下同样需要明确授权。

| allow_origins 配置 | allow_credentials | FastAPI 输出特征 | 浏览器校验结果 |
| --- | --- | --- | --- |
| `["*"]` | `False` | 输出通配符 `*` | 普通请求放行，Cookie 被忽略 |
| `["*"]` | `True` | 部分版本回显请求源或受限 | 违反协议互斥原则或引发安全隐患 |
| `["https://app.example.com"]` | `True` | 回显精确源并附带凭证允许头 | 放行请求并允许读写 Cookie |
| `["https://app.example.com"]` | `False` | 回显精确源，不附带凭证头 | 跨源 Cookie 无法随请求发送 |
| `[]`（空列表） | `True` | 不返回任何允许源首部 | 跨源脚本请求被直接拦截 |

需特别注意，Starlette 部分版本在配置通配符且开启凭证时，会将请求中的 `Origin` 原样回显而非输出字面量 `*`。虽然表面上绕过了浏览器的格式报错，但向任意来源开放携带用户 Cookie 的接口会直接引入严重的跨站请求伪造风险。

### 3.2 前端凭证参数与服务端配合

若业务依赖 `HttpOnly` Cookie 维持登录态，前后端必须形成双向配合。仅服务端开启 `allow_credentials=True` 而前端未声明凭证标志时，浏览器依然不会附带本地 Cookie，且会丢弃响应中的写入指令。

```python
from fastapi import FastAPI, Response
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://console.example.com"],
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE"],
    allow_headers=["Authorization", "Content-Type"],
    expose_headers=["X-Request-Id", "Content-Disposition"],
)

@app.post("/session/login")
async def login(response: Response):
    response.set_cookie(
        key="sid", value="demo", httponly=True, secure=True, samesite="none"
    )
    return {"ok": True}
```

在跨站场景下写入 Cookie，除了配置精确白名单与凭证允许开关外，Cookie 自身的 `SameSite=None` 与 `Secure=True` 属性同样不可或缺。在现代浏览器默认策略下，缺少上述标记的跨站写入响应会被静默丢弃。

### 3.3 响应头暴露与自定义字段

默认状态下，浏览器只向前端脚本暴露缓存控制、内容类型等少数安全列表响应首部。

若 FastAPI 接口通过响应头下发链路追踪号 `X-Request-Id`、分页总数或文件下载名称 `Content-Disposition`，即便网络抓包面板可见，前端脚本调用读取方法仍会得到空值。

此时必须在中间件中配置 `expose_headers` 参数，显式列出需要开放给脚本读取的自定义响应首部名称，中间件随即将对应字段写入 `Access-Control-Expose-Headers` 返回给客户端。

## 四、白名单校验与动态源匹配机制

生产环境中，硬编码单一域名往往难以适应多环境与多租户接入需求。如何在扩展性与防伪造之间划定边界，决定了白名单机制的可靠性。

### 4.1 静态精确白名单校验逻辑

对于前端域名数量有限且相对稳定的系统，推荐采用精确字符串列表维护 `allow_origins`。中间件校验时会从请求提取 `Origin` 首部，并在集合中执行全等匹配。

```json
{
  "env": "production",
  "cors": {
    "allow_origins": [
      "https://portal.example.com",
      "https://admin.example.com"
    ],
    "allow_credentials": true,
    "allow_methods": ["GET", "POST", "PUT", "DELETE"],
    "allow_headers": ["Authorization", "Content-Type", "X-Trace-Id"],
    "max_age": 3600
  }
}
```

配置静态名单时最常见的失误是在域名末尾附加斜杠。由于浏览器发送的 `Origin` 仅包含协议、主机与可选端口，末尾绝不带路径斜杠，多余字符会导致精确匹配彻底失败。

### 4.2 正则动态源匹配与回溯防线

面对多租户二级域名或临时预览域名场景，静态列表维护成本过高，此时可启用 `allow_origin_regex` 参数执行动态匹配。

然而，编写粗糙的正则表达式极易造成安全绕过。若缺少首尾锚点或未转义域名中的点号，攻击者构造相似后缀域名即可通过校验；此外，嵌套量词还可能诱发正则表达式拒绝服务漏洞。

```python
import re
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

ORIGIN_PATTERN = r"^https://([a-z0-9-]+\.)?saas\.example\.com$"
checker = re.compile(ORIGIN_PATTERN)

assert checker.match("https://t1.saas.example.com")
assert not checker.match("https://saas-example.com")
assert not checker.match("https://saas.example.com.evil.org")

app = FastAPI()
app.add_middleware(
    CORSMiddleware,
    allow_origin_regex=ORIGIN_PATTERN,
    allow_credentials=True,
    allow_methods=["GET", "POST"],
)
```

上述示例使用 `^` 与 `$` 严格锚定起止边界，对点号执行转义处理，并将子域字符集收窄为小写字母、数字与连字符，从而在支持动态子域的同时封堵前缀伪造与回溯风险。

### 4.3 环境变量配置与多环境隔离

开发与生产环境对跨域开放程度的要求截然不同。本地联调需放行本地回环端口，而线上生产环境必须禁止任何明文 HTTP 协议或本地调试地址进入白名单。

工程实践中可借助 Pydantic 配置模型从环境变量读取白名单字符串，并在应用初始化阶段加入校验逻辑：当运行环境为生产模式时，若白名单出现通配符、本地地址或明文协议，直接阻断启动并输出配置告警。

## 五、预检缓存配置与响应头精简

高频跨源接口若每次调用均附带 `OPTIONS` 往返，不仅会增加客户端交互延迟，也会成倍放大后端进程与网关的连接开销。

### 5.1 预检缓存时长与请求估算

`CORSMiddleware` 的 `max_age` 参数（Starlette 默认 `600` 秒）用于控制浏览器缓存预检结果的时长。有效期内，具备相同源、路径、方法与首部组合的后续请求将跳过预检阶段。

以下基于假设输入进行量化推导演示：假设某单页应用在高峰时段维持 500 个活跃会话，每个会话持续 30 分钟（1,800 秒），平均每 20 秒触发 1 次带认证头的 `POST` 请求（合计总速率为 `25 req/s`）。

- **禁用预检缓存（`max_age=0`）**：每次写入均伴随 1 次预检，后端实际承接的请求速率翻倍至 `50 req/s`，其中半数算力消耗于重复应答 `OPTIONS`。
- **采用默认缓存（`max_age=600`）**：每个会话在 1,800 秒内仅触发 `1800 / 600 = 3` 次预检。500 个会话合计产生 `1,500` 次预检，均摊预检速率降至 `1500 / 1800 ≈ 0.83 req/s`。
- **适度延长缓存（`max_age=3600`）**：由于主流 Chromium 内核对预检缓存设有上限（通常为 `7200` 秒），在此假设的 30 分钟会话中，设为 `3600` 秒可使单会话仅触发 1 次预检，均摊速率进一步降至 `500 / 1800 ≈ 0.28 req/s`。

由推导可见，针对白名单稳定的成熟接口，将 `max_age` 适度上调至 `3600` 秒可大幅削减无效预检；而在计划收紧白名单前，则应提前调低该值以缩短客户端旧缓存的存续窗口。

### 5.2 Vary 头与缓存污染预防

当后端根据请求来源动态回显允许源，而非返回固定通配符时，上游 CDN 或反向代理的响应缓存面临跨源污染风险。

若站点 A 先访问接口并使代理缓存了仅允许站点 A 的响应头，后续站点 B 请求同一路径时，代理若直接命中旧缓存并返回给站点 B，浏览器会因允许源不匹配而拦截该正常响应。

为此，FastAPI 在执行动态源校验时，会自动在响应中补充 `Vary: Origin`，并在预检响应中一并声明预检请求头变体。这一标识指示所有上游缓存节点将请求源纳入缓存键维度，防止不同站点的跨域凭证头发生串用。

## 六、网关代理层与后端双重头冲突

在云原生架构中，FastAPI 前方通常部署有 Nginx、Envoy 或云厂商 API 网关。当代理层与后端应用同时启用跨域配置时，极易引发双重响应头冲突。

### 6.1 反向代理重复注头现象分析

HTTP 与 CORS 规范要求单个响应报文中只能存在唯一一个允许源首部。

一旦 Nginx 配置段注入了允许源字段，同时后端 FastAPI 又挂载了跨域中间件，代理转发后的报文就会出现两个重复首部或以逗号拼接的多值结果。主流浏览器检测到多值允许源时，会立即判定首部非法并拒绝交付响应体。

### 6.2 网关与后端职责边界划分

解决双重注头的核心原则是在全链路上确定唯一的 CORS 治理层，通常有两种清晰方案：

- **应用层集中治理**：由 FastAPI 中间件统一管理白名单、正则匹配与凭证逻辑，Nginx 仅负责纯净透传请求与 `Origin` 首部，自身不执行任何跨域注头操作。
- **网关层边缘拦截**：由 API 网关统一拦截所有 `OPTIONS` 预检并输出 CORS 响应头，后端 FastAPI 移除跨域中间件，避免多语言微服务重复维护规则。

```nginx
server {
    listen 443 ssl;
    server_name api.example.com;

    location /api/ {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header Origin $http_origin;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        # 仅透传 Origin，由 FastAPI CORSMiddleware 统一返回 CORS 头
    }
}
```

若系统处于过渡期且上游组件自带固定 CORS 响应头，可在 Nginx 代理块内使用 `proxy_hide_header` 指令隐藏冲突字段，确保最终到达客户端的跨域首部唯一且合规。

## 七、典型跨域报错诊断与验证方法

排查跨域故障时，浏览器控制台出于安全隔离机制，通常只输出笼统的拦截提示。高效的定位方式应当依托命令行工具重放协议报文，并结合审计日志交叉核验。

### 7.1 命令行预检探测与日志留存

使用 `curl` 构造包含 `Origin`、请求方法与请求头声明的 `OPTIONS` 报文，能够绕过前端缓存干扰，直接检验服务端与代理层的真实应答行为。

```bash
curl -i -X OPTIONS "https://api.example.com/v1/orders" \
  -H "Origin: https://portal.example.com" \
  -H "Access-Control-Request-Method: POST" \
  -H "Access-Control-Request-Headers: Authorization, Content-Type"
```

核验返回结果时，应确认状态码为 `200` 或 `204`，且响应报文中有且仅有一条匹配的允许源字段与凭证声明。若返回 `400`，通常说明源地址未命中白名单；若返回 `401` 或 `405`，则表明预检被外层鉴权中间件或路由层提前截断。

对于生产环境出现的跨域拒绝记录，可通过轻量审计表持久化存储被拒请求特征，以便定期统计异常来源趋势：

```sql
CREATE TABLE IF NOT EXISTS cors_reject_audit (
    id BIGINT PRIMARY KEY,
    request_origin VARCHAR(255) NOT NULL,
    request_method VARCHAR(16) NOT NULL,
    is_preflight BOOLEAN NOT NULL,
    reject_reason VARCHAR(128) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

SELECT request_origin, reject_reason, COUNT(*) AS hits
FROM cors_reject_audit
GROUP BY request_origin, reject_reason
ORDER BY hits DESC;
```

通过聚合查询审计记录，能够快速分辨异常请求是源于新接入前端域名漏配、新增自定义追踪头未放行，还是外部非授权脚本的批量探测行为。

### 7.2 常见跨域报错根因对照分析

针对浏览器在不同校验阶段抛出的错误提示，可按以下对照表定位服务端或代理侧诱因：

| 浏览器报错关键词 | 协议层直接原因 | 常见后端或代理侧诱因 | 推荐修正方式 |
| --- | --- | --- | --- |
| `No 'Access-Control-Allow-Origin'` | 响应缺少允许源首部 | 白名单未命中、末尾带斜杠或异常穿透 | 核对精确白名单并补齐全局异常处理 |
| `Credential is not supported` | 凭证开关与 `*` 冲突 | 开启凭证同时配置通配符白名单 | 替换为显式域名列表或强锚定正则 |
| `contains multiple values` | 允许源出现多值重复 | 网关代理与后端中间件同时注头 | 收敛治理点至单一层级或隐藏重复头 |
| `header field ... is not allowed` | 请求头未获预检授权 | 允许头列表遗漏自定义追踪字段 | 将缺失首部名称加入 `allow_headers` |
| `does not have HTTP ok status` | 预检未返回 2xx 状态 | 鉴权中间件位于跨域中间件外层 | 调整注册顺序使跨域处于最外层 |
| Cookie 下发成功但未携带 | 跨站 Cookie 属性受限 | 缺少 `SameSite=None` 或未开安全标记 | 补全 Cookie 属性并在前端开启凭证 |

定位过程中，建议优先在开发者工具的网络面板检查 `OPTIONS` 报文的原始响应头，再结合上述对照表逐项核对，即可迅速锁定故障环节。

## 八、核心技术要点与上线检查清单

跨域资源共享本质上是服务端向浏览器声明信任边界的安全契约，盲目使用通配符往往以牺牲同源防护为代价。

### 8.1 跨域安全架构核心设计要点

结合协议规范与 FastAPI 中间件实现机制，生产级跨域架构应遵循四项基本原则：

- **洋葱模型外层优先**：通过最后调用注册方法将 `CORSMiddleware` 置于最外层，并配合全局异常处理器保障异常报文不丢失跨域首部。
- **凭证与通配符隔离**：启用凭证模式时必须搭配精确白名单或强锚定正则，严禁使用通配符或无条件回显任意请求源。
- **治理点唯一性原则**：明确网关与后端应用的职责边界，消除跨层级重复注头现象，并在动态源场景下输出缓存变体标识。
- **预检与首部精细化**：按业务变更频率调优预检缓存时长，同时按最小必要原则收敛允许头与暴露头范围。

### 8.2 生产环境上线前核查清单

在服务发布至生产环境前，建议逐项完成以下静态核查与链路验证：

- **配置隔离校验**：确认生产配置中不存在本地回环地址或明文 HTTP 外部域名，且白名单条目末尾无多余斜杠。
- **正则边界测试**：若启用动态正则匹配，确认已编写单元测试验证首尾锚点、点号转义及近似伪造域名的拦截效果。
- **中间件顺序核验**：确认跨域中间件的注册语句位于鉴权、限流与自定义日志中间件之后，确保预检直通放行。
- **Cookie 属性核对**：若使用会话 Cookie，确认跨站场景已正确声明 `HttpOnly`、`Secure` 与 `SameSite=None` 属性。
- **全链路探测验证**：经由公网代理入口执行 `curl` 预检请求探测，确认返回状态码正常且关键跨域首部仅出现一次。
- **异常响应兜底验证**：模拟一次参数校验失败或内部异常跨源请求，确认错误响应依然携带合法的允许源首部。
