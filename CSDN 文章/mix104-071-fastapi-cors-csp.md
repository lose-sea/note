# FastAPI 跨域安全与响应头加固实战：CORS、CSP 与安全基线

> 上周五下午，安全扫描报告突然甩出三条高危漏洞：任意来源携带 Cookie 跨域读用户资料、缺失 CSP 导致脚本可注入、500 报错时连安全响应头一起消失。更尴尬的是，那段通配符配凭据的配置在联调跑了整整半年，前端没报过一次错。今天我就把 FastAPI 从 CORS 收敛到 CSP 与响应头基线的实战全过程拆开讲透。

## 一、联调顺畅上线却被拦截的事故

### 1.1 通配符引发的越权事故

我们团队维护着一套多租户 SaaS 后台，管理端与移动 H5 分别部署在不同子域，统一调用 FastAPI 网关接口。去年重构接口层时，一位同学为了省事，在中间件初始化里直接写死了通配符来源列表和允许凭据开关。

他原本以为浏览器会直接拒绝，或者框架启动就会报错。结果恰恰相反：FastAPI 底层组件检测到同时开启通配符与凭据后，会悄悄把响应头改为动态回显请求自带的来源域名，同时继续返回允许携带凭据的标记。

渗透测试报告里列出了完整复现：攻击者在外部页面挂一段脚本请求，只要受害者浏览器还保留着登录态 Cookie，就能跨站拉走 142 个管理接口中的 19 个核心查询结果。整个过程没有任何报错，业务监控也完全看不出异常。

### 1.2 全局加头导致文档白屏

收到报告当晚，我们紧急上了一版加固补丁，把跨域白名单改成精确域名，同时在全局中间件里拍脑袋加上了最严格的默认拒绝策略。

第二天一早研发同事同时炸锅：测试环境的接口文档页全部变成白屏，控制台刷出十几条脚本与样式被拦截的红字。更麻烦的是，某导出接口触发未捕获异常返回 500 时，外层错误处理绕过了中间件，前端只拿到模糊的跨域报错，连排查必需的追踪编号都读不到。

### 1.3 安全与体验的真实指标

事故复盘后，我们给安全加固定了四条可量化的验收线，避免拍脑袋「越严越好」：

- **越权拦截率**：对非白名单来源携带凭据的探测请求，100% 不返回放行响应头。
- **文档可用率**：接口文档与业务页面正常渲染，纯 JSON 接口不放松内容安全强度。
- **预检耗时控制**：生产环境开启预检缓存，把额外 `OPTIONS` 往返占比压到 2% 以下。
- **异常头覆盖率**：无论是 `200`、`401`、`422` 还是 `500`，安全头与追踪头覆盖率达到 100%。

## 二、同源策略与预检请求的底层边界

### 2.1 浏览器究竟拦住了什么

很多人误以为 CORS 是服务端防火墙，其实它是**浏览器单方面执行的同源策略放行协议**。如果攻击者用命令行工具或脚本直接打接口，根本不会理会浏览器跨域响应头。

同源判断只认三元组：**协议、主机名与端口**。只要三者中有任意一项不一致，哪怕只是主子域不同或端口不同，浏览器就会把请求判定为跨域调用。

记住一个关键工程结论：跨域放行防的是「恶意网页借用用户登录态偷读数据」，它**绝对替代不了**后端的令牌验签、会话校验、权限鉴权与跨站伪造防护。

### 2.2 简单请求与预检请求

不是所有跨域请求都会先发预检。只有超出简单请求边界的调用，比如带了自定义认证头、提交 JSON 请求体，或者使用了 `PUT`、`DELETE` 等方法，浏览器才会提前发一次 `OPTIONS` 询问服务端。

我们曾在线上做过抓包统计：默认没配缓存时长时，浏览器每隔几秒调用同一写接口就会重复发预检。高峰期这给网关平白增加了 **38ms 的额外 p99 耗时**，还多出约 18% 的无效连接。

```mermaid
flowchart LR
    B[浏览器] -->|"1.OPTIONS 预检"| N[Nginx]
    N --> F[FastAPI CORS]
    F --> C{来源合法?}
    C -->|"否"| R1[无放行头]
    C -->|"是"| R2["200 + Max-Age"]
    R2 -->|"缓存期内免预检"| B
    B -->|"2.正式请求"| N --> F --> S[安全响应头] --> B
```

### 2.3 预检与异常流经顺序

在 FastAPI 中，中间件采用「洋葱模型」执行，**后注册的中间件反而包在最外层**。很多团队把鉴权或限流中间件放在了跨域中间件外面，一旦请求被提前拦截返回 `401` 或 `429`，响应根本不会经过跨域处理。

最终浏览器看到的现象就是：明明后端返回了限流状态码，前端控制台却报错「缺少跨域放行头」，排查方向直接被带偏半小时。因此，**跨域与安全响应头中间件必须注册在最外层**。

另外一个极易漏掉的边缘细节是 `Vary: Origin`。如果你的 FastAPI 前面还挡着 CDN 或反向代理缓存，而响应里没有带上 `Vary: Origin`，第一个从 `admin.example.com` 发起的请求被缓存后，第二个来自 `m.example.com` 的请求拿到的还是上一份放行头，直接触发间歇性跨域失败。FastAPI 的 `CORSMiddleware` 在精确白名单模式下会自动补齐 `Vary: Origin`，前提是你别在代理层把它覆盖或剥离。

## 三、FastAPI跨域配置与凭据陷阱

### 3.1 拒绝隐式回显的精准配置

配置 `CORSMiddleware` 的第一条铁律是：**生产环境禁止同时出现通配符和凭据开关**。同时尽量不要用宽泛的正则匹配域名，因为它可能把伪造前缀域名或被劫持的测试子域一并放行。

正确做法是把允许的来源从配置中心读取，启动时做一次强校验：要求必须是精确的加密域名、不含通配符、不含末尾斜杠，同时显式列出方法、请求头与需暴露的响应头。

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

ORIGINS = ["https://admin.example.com", "https://m.example.com"]

def setup_cors(app: FastAPI, env: str) -> None:
    if env == "prod":
        assert "*" not in ORIGINS and all(o.startswith("https://") for o in ORIGINS)
    app.add_middleware(
        CORSMiddleware,
        allow_origins=ORIGINS,
        allow_credentials=True,
        allow_methods=["GET", "POST", "PUT", "DELETE", "OPTIONS"],
        allow_headers=["Authorization", "Content-Type", "X-Request-Id"],
        expose_headers=["X-Request-Id", "Content-Disposition"],
        max_age=600,
    )
```

把 `max_age` 设为 `600` 秒（10 分钟）是一个比较平衡的经验值。太短会频繁触发预检增加延迟；设成一整天虽然省请求，但紧急下线某子域时客户端缓存迟迟不失效。上线后，我们网关的预检请求占比从 21.4% 降到了 1.6%。

### 3.2 预检响应与自定义头暴露

还有一个容易忽略的细节是响应头暴露列表。如果后端返回了追踪号、下载文件名头或限流剩余额度头，却没有声明在 `expose_headers` 里，浏览器出于安全限制，会把它们从前端脚本里隐藏掉。

以前我们遇到过导出表格文件名变成默认乱码的故障，查了半天后端字符编码，最后发现只是漏把下载头加进暴露列表。

| 参数项 | 联调建议 | 预发建议 | 生产推荐 | 误配后果 |
| --- | --- | --- | --- | --- |
| `allow_origins` | 本地指定端口 | 预发精确域名 | 精确 HTTPS 白名单 | 通配符配凭据动态回显 |
| `allow_credentials` | 按需开启 | 同生产一致 | 仅 Cookie 场景开启 | 误开扩大跨站攻击面 |
| `allow_methods` | 常用动词 | 常用动词 | 最小集合禁危险方法 | 暴露废弃写接口 |
| `allow_headers` | 业务自定义头 | 业务自定义头 | 精确枚举忌通配 | 携凭据时通配失效 |
| `expose_headers` | 追踪号头 | 同生产一致 | 仅暴露必读响应头 | 读不到文件名与追踪号 |
| `max_age` | 60 秒 | 300 秒 | 600 秒 | 设 0 导致高频预检 |

### 3.3 凭据校验与跨站伪造联防

只要接口允许携带 Cookie，就必须同步补齐属性基线：仅加密传输、禁止脚本读取以及同站限制属性。千万别觉得「我配了精准白名单，跨站伪造就高枕无忧」。

传统表单提交根本不需要预检，也不依赖读取响应内容，攻击者照样能靠隐藏表单盲发写请求。因此在凭据鉴权场景下，我们的组合是：**精准来源白名单 + 同站属性 + 写接口校验令牌或强制 JSON 类型**，三道防线互为兜底。

## 四、用CSP堵住脚本注入与资源越界

### 4.1 接口与页面策略必须分离

跨域控制解决的是「谁能读我的接口」，内容安全策略（CSP）解决的是「页面能加载并执行哪些脚本与资源」。即便服务主要提供纯数据接口，也不能认为完全不需要它。

第一，很多 FastAPI 项目会挂载在线文档或兜底错误页面；第二，一旦某接口返回文本时误把类型标成网页，没有策略保护的浏览器就可能直接执行里面的恶意脚本。最稳妥的是采用**双轨策略**：纯数据接口直接锁死全部资源，文档页单独放行必要静态源。

### 4.2 告别内联脚本的实践

我在不少代码库里见过这种「假安全」配置：一边开着 CSP，一边却把允许内联脚本和动态求值全部放开。只要加上这两个宽松关键字，防御反射型脚本注入的核心价值几乎就归零了。

如果模板页确实需要内联初始化脚本，应该使用**每次请求随机生成的一次性令牌**。下面的纯 ASGI 中间件在注入基线响应头的同时，也避开了高层中间件在流式响应上的性能损耗。

```python
import secrets

class SecHeadersMiddleware:
    def __init__(self, app, env="prod"):
        self.app, self.env = app, env

    async def __call__(self, scope, recv, send):
        if scope["type"] != "http":
            return await self.app(scope, recv, send)
        doc = scope.get("path") in ("/docs", "/redoc")
        nonce = secrets.token_urlsafe(12)
        scope.setdefault("state", {})["csp_nonce"] = nonce
        async def wrap(msg):
            if msg["type"] == "http.response.start":
                csp = self._csp(doc, nonce).encode()
                msg["headers"] = [*msg.get("headers", ()), (b"content-security-policy", csp)]
            await send(msg)
        await self.app(scope, recv, wrap)
```

配套的策略生成方法按路由和环境切分，避免把放宽后的文档规则误套到业务接口上：

```python
def _csp(self, is_doc: bool, nonce: str) -> str:
    if is_doc and self.env != "prod":
        return f"default-src 'self'; script-src 'self' 'nonce-{nonce}' https://cdn.jsdelivr.net"
    return "default-src 'none'; base-uri 'none'; frame-ancestors 'none'"
```

压测对比下来，纯 ASGI 写法在 16KB 响应体场景下的额外开销不到 0.3%，且不会影响流式输出与后台任务异常捕获。对于面向公网的生产网关，更建议直接把 `docs_url=None` 和 `redoc_url=None` 关掉，需要查阅接口文档时走内网独立测试环境或受 VPN 保护的只读镜像，这样连文档页的宽松例外都省掉了。

顺便补充一个很多人会忽视的细节：在现代浏览器里，CSP 的 `frame-ancestors 'none'` 优先级高于 `X-Frame-Options: DENY`，但为了兼容部分老版本内核和内嵌 WebView，生产环境建议两个响应头同时保留，取值语义保持完全一致，避免安全扫描工具误报缺失。

### 4.3 只上报模式先行观测

直接在存量服务上把严格 CSP 切到强制拦截，几乎一定会误伤第三方统计 SDK、客服插件或静态图片域名。我们的标准做法是先开只上报模式，把告警发往独立采集口持续观测 **14 天**。

那次灰度期我们共收到 **18,400 条**违规上报，排查后发现 96.3% 来自用户浏览器翻译插件和两个老旧统计脚本，真正需要补进白名单的业务域名只有 3 个。

| 演进阶段 | 模式 | 核心动作 | 周期 | 准出标准 |
| --- | --- | --- | --- | --- |
| 基线盘点 | 仅上报 | 盘点全部外链脚本与样式源 | 3～5 天 | 输出资源清单 |
| 灰度观测 | 仅上报 | 收敛白名单禁动态求值 | 10～14 天 | 业务违规 < 0.05% |
| 局部强制 | 强制 | 纯接口先切全部拒绝 | 3 天 | 无异常报错工单 |
| 全量强制 | 强制 | 页面启用随机令牌 | 长期 | 持续收集上报 |
| 定期复盘 | 强制 | 评估升级协议与子域收敛 | 按季 | 兼容老客户端 |

接入日志平台时建议只保留去重后的策略指令、被拦域名和来源路径，避免恶意载荷打满日志索引。

```json
{
  "type": "csp-violation",
  "documentURL": "https://admin.example.com/dashboard",
  "effectiveDirective": "script-src-elem",
  "blockedURL": "https://legacy-stat.example.org/sdk.js",
  "disposition": "report"
}
```

## 五、安全响应头基线与分环境策略

### 5.1 必配响应头的作用与取舍

除了跨域与脚本策略，一套实用的 Web 安全基线还需要几个轻量响应头配合。它们单独看只有一行，合起来却能低成本挡住类型嗅探、点击劫持、来源泄露和协议降级。

| 响应头名称 | 生产推荐值 | 防护目标 | 误配风险 |
| --- | --- | --- | --- |
| `HSTS` | `max-age=31536000` | 强制加密防降级 | 误伤内网明文子域 |
| `CSP` | 接口 `default-src 'none'` | 限制脚本资源源 | 误拦文档与埋点 |
| `X-Content-Type-Options` | `nosniff` | 禁浏览器猜类型 | 上传文件当脚本跑 |
| `X-Frame-Options` | `DENY` | 防点击劫持 | 被恶意页嵌套 |
| `Referrer-Policy` | 跨源仅传源站 | 防止路径令牌泄露 | 外跳暴露敏感参数 |
| `Permissions-Policy` | 禁用相机定位等 | 收敛高危权限 | 脚本静默申请权限 |
| `COOP` | 按需 `same-origin` | 隔离跨源弹窗 | 切断登录弹窗回调 |

特别提醒跨源弹窗隔离头：如果业务依赖扫码登录弹窗或支付窗口回调消息，盲目设成严格隔离会直接切断窗口引用，导致主页面收不到回调。此类场景应改用允许弹窗的宽松档位。

### 5.2 分环境声明式策略管理

把安全头和白名单散落在十几个微服务里，半年后一定出现「网关一套、订单一套、用户漏配」的漂移。我们现在统一用声明式 YAML 驱动各环境策略，审计时只需对比文件差异。

```yaml
security:
  env: prod
  cors:
    allow_credentials: true
    max_age: 600
    allow_origins:
      - https://admin.example.com
      - https://m.example.com
  headers:
    hsts_max_age: 31536000
    csp_mode: enforce
    coop: same-origin-allow-popups
```

预发环境只需切换上报模式和域名列表，无需改动业务代码，大大降低了误配概率。在 CI 流水线里，我们还加了一条配置校验步骤：一旦检测到生产配置中出现通配符、明文 HTTP 域名或者遗漏了加密头开关，构建阶段直接失败阻断合并。

此外，如果团队采用微服务多仓库架构，可以把跨域中间件、安全响应头中间件以及上述校验脚本打包成一个轻量的内部基础库（例如内部 PyPI 包），统一由平台组维护基线版本，各业务服务只需传入自己的白名单列表即可开箱复用，既避免复制粘贴带来的规则分叉，也方便安全事件发生时一次性批量升级。

## 六、网关层与FastAPI职责切分

### 6.1 避免双层重复下发响应头

线上常见架构是网关代理应用服务，最容易犯的错误是**两层同时追加跨域放行头**。浏览器收到重复值后会直接判定校验失败！

更隐蔽的是，Nginx 默认的追加头指令只对成功和重定向状态码生效，一旦应用返回 `401`、`404` 或 `500`，网关层加的安全头就悄悄消失了。

| 职责维度 | 网关层负责 | FastAPI 负责 | 收益 |
| --- | --- | --- | --- |
| 跨域白名单 | 禁止重复追加 | 单点精准控制 | 杜绝双头冲突 |
| 强制加密与基础头 | 加 `always` 兜底 | 仅内网直连兜底 | 异常码也不丢头 |
| 差异化内容策略 | 前端静态站下发 | 接口与文档分离 | 避免误杀文档 |
| 预检流量 | 高压才边缘短路 | 默认透传保证一致 | 避免双处漂移 |
| 版本信息隐藏 | 关闭版本回显 | 剥离框架标识头 | 减少信息泄露 |

### 6.2 Nginx 兜底配置示例

在我们的生产架构里，规则非常清楚：跨域由 FastAPI 单点管理，基础安全头由网关带 `always` 统一兜底，同时隐藏服务器版本标识。

```nginx
server {
    listen 443 ssl http2;
    server_name api.example.com;
    server_tokens off;

    add_header Strict-Transport-Security "max-age=31536000" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "DENY" always;

    location / {
        proxy_pass http://fastapi_upstream;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_hide_header X-Powered-By;
    }
}
```

这里有个经典语法坑：**只要在某个 `location` 块里单独写了哪怕一条追加头指令，父级配置的全部头都会被整体覆盖失效**。每次变更后务必跑一遍自动探测，别肉眼脑补继承关系。

## 七、自动化安全检测与灰度回滚流程

### 7.1 命令行拨测与回归断言

配置改完不能只靠浏览器刷新一下就算验收。我们把断言拆成两道关：发版前跑单元测试锁死基线，发版后用命令行脚本直连真实网关拨测。

```bash
#!/usr/bin/env bash
set -euo pipefail
URL="${1:-https://api.example.com/v1/profile}"
curl -sS -D - -o /dev/null -X OPTIONS "$URL" \
  -H "Origin: https://admin.example.com" \
  -H "Access-Control-Request-Method: POST" | grep -iE "HTTP/|access-control-"
curl -sS -D - -o /dev/null -X GET "$URL" \
  -H "Origin: https://evil.net" | grep -iE "HTTP/|access-control-|csp|transport"
```

配合集成测试，任何同学不小心把通配符改回来都会在流水线阶段直接红灯拦截。

```python
import pytest
from httpx import ASGITransport, AsyncClient
from app.main import app

@pytest.mark.asyncio
async def test_cors_and_headers():
    t = ASGITransport(app=app, raise_app_exceptions=False)
    async with AsyncClient(transport=t, base_url="https://api.example.com") as ac:
        bad = await ac.get("/v1/health", headers={"Origin": "https://evil.net"})
        assert "access-control-allow-origin" not in bad.headers
        assert bad.headers.get("x-content-type-options") == "nosniff"
        ok = await ac.options(
            "/v1/health",
            headers={"Origin": "https://admin.example.com", "Access-Control-Request-Method": "GET"},
        )
        assert ok.headers.get("access-control-allow-origin") == "https://admin.example.com"
```

### 7.2 灰度发布与快速回滚节奏

涉及跨域和策略变更，切忌周五下午直接推全。我们固定按 **5% → 25% → 100%** 分三批放量，总时长 72 小时，重点盯前端跨域报错、策略上报突增与异常状态码变化。

```text
[T+0h]  5% 灰度：开启仅上报模式，确认无非法来源回显
[T+6h]  核对文档、移动页、管理端与第三方登录弹窗
[T+24h] 25% 放量：纯接口切换强制模式，检查异常头
[T+48h] 100% 放量：强制加密头先用 1 天有效期观察
[T+72h] 稳定后上调至 1 年，归档基线扫描报告
[回滚]  5 分钟跨域报错涨超 3 倍则立即切回旧配置
```

强制加密头从一天逐步拉长到一年是保命细节：一旦某个还没配好证书的老子域被下发了长期缓存，客户端一年内都无法回退，几乎没法远程补救。

## 八、六个高频坑与上线前检查清单

### 8.1 线上最容易踩的六个高频坑

下面六个问题都是我们或兄弟团队在生产踩出来的，排查时按表对照能省下不少弯路。

| 编号 | 高频踩坑现象 | 根本原因 | 修复方案 |
| --- | --- | --- | --- |
| 1 | 通配符配凭据仍放行任意域 | 框架检测到组合后动态回显来源 | 改为精确白名单加启动断言 |
| 2 | 报错状态码被前端报跨域错 | 异常或鉴权绕过了跨域中间件 | 跨域放最外层，补齐异常头 |
| 3 | 响应出现重复放行头 | 网关和应用同时写入了跨域头 | 收敛为应用单点控制 |
| 4 | 某接口突然丢全部安全头 | 子路径追加头覆盖了父级块 | 抽公共片段并加 `always` |
| 5 | 文档白屏或下载没文件名 | 严格策略误套文档；漏暴露头 | 按路由区分并声明暴露头 |
| 6 | 弹窗登录与支付回调断链 | 严格隔离头切断了窗口引用 | 按需改用允许弹窗档位 |

### 8.2 安全加固上线前检查清单

每次网关发布或策略变更前，对照这张清单逐项核对，全部达标再进入灰度。

| 序号 | 检查项 | 验收标准 | 检查方式 |
| --- | --- | --- | --- |
| 1 | 白名单精确性 | 无通配符无宽松正则 | 审计配置与断言 |
| 2 | 非法源探测 | 恶意来源不返回放行头 | 拨测与自动化测试 |
| 3 | 预检缓存时长 | 生产设 300～600 秒 | 抓包核对预检头 |
| 4 | 异常响应头 | 401/404/422/500 头完整 | 主动触发异常验证 |
| 5 | 双层头去重 | 无重复跨域头或冲突策略 | 命令行逐行核对 |
| 6 | 路由策略分离 | 纯接口与文档规则独立 | 访问接口与文档页 |
| 7 | 加密头渐进生效 | 首日先设一天再拉长 | 网关配置差异审查 |
| 8 | 回调与下载回归 | 扫码回调与文件名正常 | 预发浏览器回归 |

安全加固从来不是「把最严的响应头全抄进代码」就万事大吉，而是在浏览器边界、框架洋葱模型和网关分层之间找到稳定平衡。把跨域收敛成单点精确白名单、内容策略先观测再强制，再让自动化断言守住流水线，这些问题就再也不会半夜把你叫醒。
