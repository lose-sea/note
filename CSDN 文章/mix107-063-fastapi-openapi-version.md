# FastAPI OpenAPI 文档定制与多版本接口解析：路径隔离与响应模型

> 随着业务迭代加速，Web API 不可避免地面临字段增删、结构重构与协议升级。如果在单一 FastAPI 应用中直接堆叠不同时期的路由，不仅会导致 OpenAPI 规范臃肿混乱，还会使客户端生成的 SDK 出现命名冲突与反序列化失败。通过子应用路径隔离、自定义 OpenAPI 规范生成钩子以及分层响应模型设计，能够构建边界清晰、文档独立且可平滑迁移的多版本接口体系。

## 一、多版本接口演进与文档隔离核心矛盾

### 1.1 接口契约演进与向后兼容边界

在 RESTful API 生命周期中，接口契约的变更可分为向后兼容变更与破坏性变更两类。新增可选查询参数、在响应体中追加非必填字段通常属于兼容变更，现有调用方无需修改解析逻辑即可继续运行。

一旦涉及删除已有字段、修改字段数据类型、调整状态码语义或收紧请求体必填约束，旧版客户端便会遭遇校验失败或运行时异常。此时必须引入显式的版本边界，为不同时期的调用方提供相互隔离的契约视图。

缺乏版本隔离机制时，任何微小的字段类型调整都会迫使全部上游消费者同步发版，极易引发系统级升级阻塞。因此，在服务演进早期确立清晰的版本切分策略，是保障接口长期可维护性的重要基础。

### 1.2 单体文档混排引发的集成风险

FastAPI 默认会在应用启动后扫描全部注册路由，并汇总生成一份全局的 `/openapi.json` 描述文件。当不同版本的路由共用同一份全局文档时，多个工程问题会集中暴露出来。

首先，Swagger UI 界面会同时展示新旧两套端点，集成方难以区分当前推荐使用的主版本与即将下线的历史版本。其次，若两个版本的接口均返回名为 `UserResponse` 的 Pydantic 模型，OpenAPI 的 `components.schemas` 节点将发生命名碰撞。

FastAPI 内部在检测到同名模型位于不同模块时，会自动将其重命名为带模块路径的长名称，例如 `app__schemas__v1__UserResponse`。这种自动消歧机制虽然避免了字典键覆盖，却会破坏前端代码生成器产出的类型定义稳定性。

此外，在多人并行开发不同版本迭代需求时，同一份全局文档的频繁变动也会导致契约评审困难。若将各版本的描述文件完全拆分，即可让前端联调、网关导入与自动化测试各自锁定明确的版本契约。

| 评估维度 | 单体应用混排模式 | 路径前缀路由组模式 | 子应用挂载隔离模式 |
| --- | --- | --- | --- |
| 文档可见性 | 所有版本混杂在单一页面 | 单一文档按 Tag 分组展示 | 各版本拥有独立文档与 JSON |
| 模型命名空间 | 易发生 Schema 名称冲突 | 仍共享同一 components 字典 | 各子应用 Schema 完全隔离 |
| 鉴权与中间件 | 全局统一，难以按版本差异化 | 依赖路由器级依赖注入实现 | 支持独立生命周期与中间件栈 |
| 运维与下线成本 | 路由耦合，下线需逐个清理 | 可整组移除路由，但共享配置 | 可直接卸载子应用实现秒级下线 |

## 二、基于子应用的路径隔离架构设计

### 2.1 路由前缀与子应用拆分

在 FastAPI 中，实现路径隔离主要有两种工程模式：其一是在根应用上通过 `include_router` 挂载带前缀的 `APIRouter`；其二是利用 Starlette 提供的子应用挂载能力，通过 `app.mount()` 将独立构建的 `FastAPI` 实例挂载到指定前缀下。

`APIRouter` 模式配置轻量，适合版本间鉴权逻辑、异常处理与全局中间件高度一致的场景。但在需要为不同版本生成完全独立的 OpenAPI 描述文件、独立配置 Swagger UI 参数或隔离中间件栈时，子应用挂载模式具有明显优势。

在实际架构规划中，应当根据版本演进频率决定拆分粒度。对于大版本之间差异较大的核心业务域，采用独立子应用挂载可避免不同版本的全局异常处理器相互干扰，也便于后续按版本维度统计流量与实施限流策略。

### 2.2 子应用挂载与文档隔离

采用子应用架构时，根应用通常仅承担网关分发、全局健康检查与根路径重定向职责，而具体的业务端点则分别收敛至 `v1_app` 与 `v2_app` 两个独立实例中。每个子应用都会维护自身独立的路由表与 `openapi()` 方法。

```mermaid
flowchart LR
    Client["调用方或文档浏览器"] --> Root["根 FastAPI 应用 (/health)"]
    Root -->|"前缀 /api/v1"| V1["v1 子应用 (/api/v1/docs)"]
    Root -->|"前缀 /api/v2"| V2["v2 子应用 (/api/v2/docs)"]
    V1 --> Schema1["v1 OpenAPI 规范 (/api/v1/openapi.json)"]
    V2 --> Schema2["v2 OpenAPI 规范 (/api/v2/openapi.json)"]
    V1 -.->|"共享依赖"| Shared["数据库连接池与鉴权模块"]
    V2 -.->|"共享依赖"| Shared
```

挂载子应用时，需要留意子应用内部的路径前缀配置。当通过 `root_app.mount("/api/v1", v1_app)` 完成挂载后，Starlette 会自动将请求路径中的 `/api/v1` 剥离并存入 `scope["root_path"]`，子应用内部路由只需从根路径 `/` 开始声明即可。

```python
from fastapi import FastAPI

root_app = FastAPI(title="统一网关", docs_url=None, redoc_url=None)
v1_app = FastAPI(title="订单 API", version="1.0.0", root_path="/api/v1")
v2_app = FastAPI(title="订单 API", version="2.0.0", root_path="/api/v2")

@v1_app.get("/orders/{order_id}", tags=["订单查询"])
async def get_order_v1(order_id: str) -> dict[str, str]:
    return {"order_id": order_id, "version": "v1"}

root_app.mount("/api/v1", v1_app)
root_app.mount("/api/v2", v2_app)
```

在子应用构造函数中显式传入 `root_path` 参数尤为关键。如果缺失该参数，Swagger UI 在发起在线调试请求时，会错误地将请求发送至 `/orders/{order_id}` 而非 `/api/v1/orders/{order_id}`，从而触发 404 响应。

需要注意的是，子应用挂载后并不会自动继承根应用的异常处理器或事件生命周期钩子。数据库连接池初始化、缓存客户端连接等基础设施资源，应统一托管在根应用的 `lifespan` 上下文中，并通过独立依赖模块供各子应用共享访问。

如果不同版本需要共享同一套全局异常映射格式，可以在项目公共模块中定义统一的注册函数，在初始化 `v1_app` 与 `v2_app` 时分别调用 `add_exception_handler`，从而既保持代码复用又维持子应用运行边界的完整性。

## 三、自定义规范生成与缓存机制

### 3.1 规范生成钩子机制

FastAPI 实例内部持有一个名为 `openapi_schema` 的私有缓存属性，初始值为 `None`。当客户端首次访问 `/openapi.json` 时，框架会调用实例的 `openapi()` 方法，该方法进一步委托 `fastapi.openapi.utils.get_openapi` 函数完成遍历与序列化。

通过重写子应用或根应用的 `app.openapi` 属性，可以在不修改核心路由代码的前提下，对生成的 OpenAPI 字典进行二次加工。常见定制诉求包括注入多环境服务器地址 `servers`、补充品牌扩展字段 `x-logo`、重写全局安全方案以及裁剪内部调试端点。

由于 OpenAPI 规范本质上是遵循特定结构的 JSON 字典，开发者可以在钩子函数内部对 `paths`、`components` 与 `tags` 等顶层键执行精细化编排。例如，为对外发布的规范统一补充业务联系人信息或协议条款链接，使生成文档满足开放平台接入标准。

### 3.2 缓存失效与扩展字段注入

重写 `openapi` 方法时，必须严格保留对 `app.openapi_schema` 缓存的检查与回写逻辑。若每次请求都重新遍历全部路由并递归构建 Pydantic JSON Schema，不仅会白白消耗大量 CPU 周期，在高并发读取文档的场景下还可能引发延迟抖动。

此外，在单元测试或热重载流程中，如果动态增删了路由却未清理 `app.openapi_schema = None`，规范文档将停留在旧快照状态，导致契约测试与真实路由脱节。

```python
from typing import Any
from fastapi import FastAPI
from fastapi.openapi.utils import get_openapi

def attach_openapi(app: FastAPI, ver: str, url: str) -> None:
    def custom_openapi() -> dict[str, Any]:
        if app.openapi_schema:
            return app.openapi_schema
        schema = get_openapi(title=f"业务 API ({ver})", version=ver, routes=app.routes)
        schema["servers"] = [{"url": url}]
        schema["info"]["x-lifecycle"] = "active" if ver == "2.0.0" else "deprecated"
        comps = schema.setdefault("components", {})
        comps["securitySchemes"] = {"Bearer": {"type": "http", "scheme": "bearer"}}
        app.openapi_schema = schema
        return schema

    app.openapi = custom_openapi  # type: ignore[method-assign]
```

上述辅助函数首先判定缓存是否命中，随后通过 `get_openapi` 生成基础结构，再向 `servers`、`info` 与 `components.securitySchemes` 注入定制内容。执行后生成的规范片段符合 OpenAPI 3.1.0 结构，可用于驱动下游 SDK 生成与 API 网关导入。

```json
{
  "openapi": "3.1.0",
  "info": {
    "title": "业务接口 (2.0.0)",
    "version": "2.0.0",
    "x-api-lifecycle": "active"
  },
  "servers": [
    {
      "url": "https://api.example.com/api/v2",
      "description": "网关入口"
    }
  ],
  "components": {
    "securitySchemes": {
      "BearerAuth": {
        "type": "http",
        "scheme": "bearer"
      }
    }
  }
}
```

对于仅对内部管理员开放的运维路由，若不希望其暴露在对外 OpenAPI 文档中，可在路由装饰器中设置 `include_in_schema=False`。若需要按角色动态裁剪文档中的部分路径，则应在 `custom_openapi` 内对字典执行深拷贝过滤，避免污染全局 `app.openapi_schema` 缓存。

## 四、跨版本响应模型与校验策略解析

### 4.1 响应模型继承与字段裁剪

多版本接口开发中最易陷入的误区是盲目复制一整套模型代码，导致通用校验规则（如金额精度、手机号格式、枚举范围）在多份代码中出现漂移。科学的做法是利用 Pydantic v2 的继承与组合能力，抽取稳定的公共基类，再由各版本响应模型派生差异字段。

当 `v1` 版本存在即将废弃但短期内必须保留的冗余字段时，可在 `Field` 声明中显式标记 `deprecated=True`。该元信息会被自动同步到 OpenAPI Schema 中，在 Swagger UI 界面渲染为删除线警示，提醒调用方尽早迁移。

同时，Pydantic v2 的 `ConfigDict(from_attributes=True)` 允许不同版本的响应模型直接从同一个 ORM 实体或内部 DTO 转化而来。配合 `model_validator` 或计算字段 `computed_field`，可以在不污染底层领域模型的前提下完成字段格式适配。

### 4.2 联合类型与状态码文档化

在真实业务接口中，除了 HTTP 200 成功响应外，业务异常（如 404 资源不存在、409 状态冲突、422 参数校验失败）同样属于接口契约的核心组成部分。如果不在路由装饰器中声明 `responses` 字典，OpenAPI 文档只会默认展示 200 与 422 两种状态码，导致调用方无法获知业务错误码结构。

```python
from pydantic import BaseModel, ConfigDict, Field
from fastapi import APIRouter

class OrderBase(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    order_id: str
    status: str

class OrderV1Out(OrderBase):
    total_fee: int = Field(..., deprecated=True)

class Money(BaseModel):
    amount: str
    currency: str = Field(..., min_length=3, max_length=3)

class OrderV2Out(OrderBase):
    payable: Money

class ErrInfo(BaseModel):
    code: str

router_v2 = APIRouter()

@router_v2.get("/orders/{oid}", response_model=OrderV2Out, responses={404: {"model": ErrInfo}})
async def read_v2(oid: str) -> OrderV2Out:
    return OrderV2Out(order_id=oid, status="PAID", payable=Money(amount="199.00", currency="CNY"))
```

需要留意的是，FastAPI 的 `response_model` 不仅影响 OpenAPI 文档生成，还会在运行时执行出参过滤与校验。当内部业务层返回包含敏感字段（如 `internal_cost` 或 `password_hash`）的完整对象时，`response_model` 会严格按照目标版本模型字段执行裁剪，防止敏感数据意外泄露。

在部分需要返回多种业务形态的聚合查询接口中，可借助 `Union[OrderDetailOut, OrderSummaryOut]` 配合 `Field(discriminator="kind")` 构建可鉴别联合模型。OpenAPI 3.1.0 会将其渲染为结构清晰的 `oneOf` 联合契约，显著降低客户端多态反序列化的编写难度。

| 契约变更类型 | V1 模型处理方式 | V2 模型处理方式 | OpenAPI 文档表现 |
| --- | --- | --- | --- |
| 字段类型升级 | 维持原整数分值 `total_fee` | 拆分为结构化 `Money` | 独立生成各自 Schema 引用 |
| 废弃字段保留 | 标注 `deprecated=True` | 直接从模型定义中移除 | V1 页面显示废弃删除线 |
| 多态响应扩展 | 返回单一扁平结构 | 使用 `Union` 配合鉴别器 | 渲染为 `oneOf` 联合结构 |
| 错误体标准化 | 沿用框架默认 HTTPException | 通过 `responses` 绑定 `ErrInfo` | 列出 404/409 示例与模型 |

## 五、Swagger 界面定制与访问控制

### 5.1 离线静态资源与页面定制

FastAPI 默认渲染的 Swagger UI 与 ReDoc 页面会从公共 CDN 加载 JS 与 CSS 资源。在严格隔离内网、政企专有云或跨区网络不稳定的部署环境中，依赖外部 CDN 会导致文档页面长时间白屏甚至完全无法打开。

通过将 `docs_url=None` 禁用默认端点，并将 Swagger UI 的静态文件托管到本地 `StaticFiles` 目录，再借助 `get_swagger_ui_html` 手动构建 HTML 响应，即可实现文档页面的完全离线化运行。此外，还可以通过 `swagger_ui_parameters` 调整默认展开深度、开启授权状态持久化等交互细节。

### 5.2 文档端点鉴权与环境开关

生产环境下将完整接口文档公开暴露在公网，容易向外部扫描器泄露内部业务模型、参数边界与潜在攻击面。因此，除了在构建生产镜像时直接通过环境变量关闭文档外，还可在保留内部联调文档的场景下，为 `/docs` 与 `/openapi.json` 施加独立鉴权保护。

```python
import secrets
from fastapi import Depends, FastAPI, HTTPException
from fastapi.openapi.docs import get_swagger_ui_html
from fastapi.security import HTTPBasic, HTTPBasicCredentials

sec = HTTPBasic()

def verify_docs(c: HTTPBasicCredentials = Depends(sec)) -> None:
    ok_u = secrets.compare_digest(c.username, "docs_reader")
    ok_p = secrets.compare_digest(c.password, "rotate-token")
    if not (ok_u and ok_p):
        raise HTTPException(status_code=401, headers={"WWW-Authenticate": "Basic"})

def mount_docs(app: FastAPI, prefix: str) -> None:
    @app.get("/docs", include_in_schema=False, dependencies=[Depends(verify_docs)])
    async def ui():
        return get_swagger_ui_html(openapi_url=f"{prefix}/openapi.json", title=app.title)
```

除了在应用代码层使用 `HTTPBasic` 鉴权外，在网关层（例如 Nginx）配合源站 IP 白名单与路径匹配规则实施双重拦截，是更为稳妥的纵深防御策略。即便应用层配置因疏忽开启了文档端点，网关层也能在入口处拦截来自公网的非法探测流量。

```nginx
location ~ ^/api/v[0-9]+/(docs|redoc|openapi\.json)$ {
    allow 10.0.0.0/8;
    allow 172.16.0.0/12;
    deny all;
    proxy_pass http://fastapi_upstream;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
}

location /api/ {
    proxy_pass http://fastapi_upstream;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
}
```

在实际部署配置中，还应确保静态资源路由 `/static` 未包含敏感业务脚本，并对子应用的 `openapi_url` 同步配置相同的白名单规则。若仅拦截 `/docs` 而放行 `/openapi.json`，扫描器仍可直接抓取完整接口定义。

## 六、请求头与查询参数版本路由补充

### 6.1 请求头与媒体类型版本分发

尽管基于 URL 路径的版本隔离（如 `/api/v1/` 与 `/api/v2/`）在浏览器调试、CDN 缓存与网关路由方面最为直观，部分注重 URI 资源纯洁性的架构仍倾向于使用请求头（如 `X-API-Version: 2` 或 `Accept: application/vnd.orders.v2+json`）来区分接口版本。

在 FastAPI 中实现请求头版本分发时，不能直接用同一个 `@app.get("/orders")` 装饰器绑定两个同名路径函数，因为 Starlette 路由表默认仅依据 HTTP 方法与路径进行首次匹配，后注册的路由将永远无法命中，或导致 OpenAPI 文档覆盖前者。

解决该问题有两种常见思路：其一是在单一处理函数内通过依赖项读取版本号并分发到不同业务服务，但该方式会导致同一个路径在 OpenAPI 中必须使用联合响应模型；其二是在自定义 `APIRoute` 或中间件层将请求头版本重写为内部路径前缀，从而兼顾外部无版本 URI 与内部子应用隔离。

```python
from starlette.types import ASGIApp, Receive, Scope, Send

class HeaderVersionMiddleware:
    def __init__(self, app: ASGIApp, default_ver: str = "v1") -> None:
        self.app = app
        self.default_ver = default_ver

    async def __call__(self, scope: Scope, receive: Receive, send: Send) -> None:
        if scope["type"] == "http":
            headers = dict(scope.get("headers", []))
            ver = headers.get(b"x-api-version", self.default_ver.encode()).decode("latin-1").lower()
            path = scope.get("path", "")
            if path.startswith("/orders") and ver in {"v1", "v2"}:
                scope["path"] = f"/api/{ver}{path}"
        await self.app(scope, receive, send)
```

借助上述纯 ASGI 中间件，外部调用方在请求 `/orders/1001` 时只需携带 `X-API-Version: v2` 请求头，请求在进入路由分发前即被重写为 `/api/v2/orders/1001`。内部依然可以完整保留 `v1_app` 与 `v2_app` 各自独立的 OpenAPI 规范与模型校验体系。

需要注意的是，如果同时在响应链路上使用了边缘 CDN 缓存，采用请求头区分版本时必须在响应中追加 `Vary: X-API-Version` 或 `Vary: Accept` 头。否则缓存节点可能会将 `v2` 版本的响应体直接返回给携带 `v1` 请求头的客户端。

### 6.2 三类版本策略综合权衡

在工程选型阶段，应综合考量客户端生态、边缘缓存穿透率以及联调工具链的成熟度，避免为了追求形式统一而增加网关与文档生成器的适配复杂度。对于面向第三方开放平台与移动端应用的公开服务，URL 路径版本通常是最稳健的默认选择。

| 对比维度 | URL 路径版本 (/api/v1) | 请求头版本 (X-API-Version) | 查询参数版本 (?version=1) |
| --- | --- | --- | --- |
| 浏览器直接测试 | 无需插件即可直接打开 | 需构造 Header，调试较繁琐 | 直接拼接在地址栏即可 |
| CDN 与网关缓存 | 天然按路径区分缓存键 | 需正确配置 `Vary` 响应头 | 部分网关默认忽略查询参数 |
| OpenAPI 文档隔离 | 原生支持子应用独立文档 | 同路径需合并展示或借助网关重写 | 文档易混淆，参数必填约束弱 |
| URI 资源语义 | 同一资源存在多个 URI | 严格保持 URI 资源唯一性 | 语义偏向过滤而非版本契约 |
| 典型适用场景 | 公开开放平台与移动端接口 | 内部微服务契约与强 REST 规范 | 临时灰度切换或遗留接口兼容 |

## 七、版本弃用标记、流量迁移与契约测试

### 7.1 弃用告警头与生命周期规范

接口版本发布后，平滑下线旧版本与推出新版本同等重要。除了在 OpenAPI 文档中为路由或字段设置 `deprecated=True` 外，服务端还应当遵循 IETF `Deprecation` 与 `Sunset` 响应头草案规范，在旧版本接口响应中主动向调用方传递生命周期告警。

在 `v1_app` 上挂载统一的 HTTP 中间件，即可为所有经过旧版本子应用的响应自动附加 `Deprecation: true` 与 `Sunset: Wed, 30 Jun 2027 23:59:59 GMT` 头信息。调用方监控探针或 SDK 在捕获到这些标准响应头后，能够自动触发升级提醒告警。

在监控体系建设方面，建议在接入层日志中固定提取请求匹配到的子应用版本标签（如 `api_version=v1`），并结合调用方来源标识 `client_id` 聚合统计。当观察到特定调用方长期持续访问已标记废弃的端点时，可依据统计报表定向推动迁移。

### 7.2 契约回归与迁移量级推导

为防止多版本并行维护期间因公共依赖修改而意外破坏历史版本的返回结构，必须在持续集成流水线中引入基于 OpenAPI 规范的契约对比与静态校验。一旦检测到某次提交改变了已发布版本的必填字段或响应结构，流水线应立即阻断合并。

```yaml
name: OpenAPI Contract Guard
on: [pull_request]
jobs:
  schema-verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run Spectral OpenAPI Lint
        run: npx @stoplight/spectral-cli lint docs/openapi-v1.json docs/openapi-v2.json
      - name: Check Breaking Changes on V1
        run: oasdiff breaking baseline/openapi-v1.json docs/openapi-v1.json --fail-on ERR
```

在规划多版本并存窗口期与实例内存预算时，可结合假设输入进行定量推导演示。以下数值均为用于推导演示的假设输入，不代表特定硬件实测结果：

假设某接口服务在上线 `v2` 版本时，日均总调用量为 1,000,000 次，其中迁移初期 `v1` 占比为 100%。若规定 `v1` 日调用量占比降至 0.5% 以下且持续 14 天无新增异常调用方可触发下线流程，则允许保留的 `v1` 日均残余流量阈值为 `1,000,000 * 0.005 = 5,000` 次/天。

在资源开销维度，假设单个独立 `FastAPI` 子应用实例（含约 80 个路由节点与对应的 Pydantic 模型及缓存的 OpenAPI JSON 字典）在单工作进程内额外占用约 12 MB 内存；若采用 8 个 Uvicorn Worker 进程部署，同时维护 3 个历史版本子应用，则单台容器额外增加的内存开销估算为 `12 MB * 3 * 8 = 288 MB`。

基于上述推导结果可知，长期在单进程内保留超过 3 个大版本会线性放大工作进程的内存占用，并拖慢冷启动时的路由注册与模型构建速度，因此应当为历史版本设置严格的退场时间表。

## 八、多版本文档工程化总结与上线清单

### 8.1 架构设计核心要点回顾

构建健壮的 FastAPI 多版本服务体系，核心在于将“请求路由隔离”、“OpenAPI 契约独立生成”与“响应模型分层复用”三者解耦组合。通过 `mount()` 挂载独立 `FastAPI` 子应用，可以从根源上消除跨版本模型命名碰撞与文档混排混乱。

与此同时，合理利用 Pydantic v2 的基类继承与 `response_model` 运行时裁剪特性，能够在共享底层领域逻辑的同时保障对外契约的严谨性。配合静态化托管的 Swagger UI 与网关白名单策略，即可兼顾研发联调效率与生产环境安全基线。

### 8.2 生产发布前多维检查清单

每次新增版本分支或调整 OpenAPI 定制逻辑后，建议在本地及预发布环境中导出各版本完整 Schema 快照，并执行静态格式核验与契约回归检查，确保文档生成与实际路由行为完全一致。

```bash
# 导出各版本 OpenAPI JSON 快照用于契约比对与 SDK 生成
python -c "import json; from app.main import v1_app, v2_app; \
open('openapi-v1.json', 'w').write(json.dumps(v1_app.openapi(), indent=2)); \
open('openapi-v2.json', 'w').write(json.dumps(v2_app.openapi(), indent=2))"

# 验证本地契约测试与响应模型兼容性
pytest tests/contracts/ -q --tb=short
```

以下检查清单汇总了路由隔离、文档安全与契约校验的关键项，可用于多版本接口及 OpenAPI 文档配置上线前的最终核验：

| 检查类别 | 核心核验项目 | 验证方式 | 合格判定标准 |
| --- | --- | --- | --- |
| 路径与文档 | 子应用 `root_path` 与 `/docs` 调试路径 | 访问子应用 Swagger UI 发起调试 | 请求正确命中带版本前缀的实际端点 |
| 规范缓存 | `app.openapi_schema` 缓存命中与结构完整性 | 校验导出的 `openapi.json` 及 `servers` 字段 | 符合 OpenAPI 3.1.0，无未预期的长前缀类名 |
| 响应契约 | `response_model` 裁剪与 `responses` 错误模型 | 执行接口契约测试检查多状态码返回体 | 敏感内部字段被过滤，404/409 模型正确渲染 |
| 安全控制 | 生产环境文档开关或网关 IP 白名单限制 | 从公网非白名单 IP 请求 `/openapi.json` | 返回 403 拒绝访问或 404 未启用状态 |
| 弃用治理 | 旧版本接口 `Deprecation` 与 `Sunset` 响应头 | 调用旧版本接口检查 HTTP 响应头字段 | 响应头包含准确的废弃标记与计划下线日期 |
