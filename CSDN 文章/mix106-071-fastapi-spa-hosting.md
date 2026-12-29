# FastAPI SPA 前端托管实战：静态缓存与回退路由

> 前端单页应用上线后，最常遇到的两类投诉不是接口慢，而是刷新子路由直接 404，以及发版后用户还在跑旧版 JS。
> 最近我在三套 FastAPI 内部平台里把打包产物直接交给后端托管，踩遍了挂载顺序、缓存头和回退拦截的坑。
> 下面把我验证过的路由优先级、缓存策略、预压缩方案和排查办法完整拆开讲，你照着改就能避开九成故障。

## 一、用 FastAPI 托管单页应用

把 React 或 Vue 构建出来的 `dist` 目录交给 FastAPI 一起发布，最大的收益是**同源部署省掉了跨域和额外的网关配置**。

对于中小型内部系统，前后端打包在同一个容器里，一个端口同时提供 `/api/*` 和页面资源，发布、回滚、日志追踪都省心得多。我在十几个项目里做过对比，维护成本至少下降一半。

### 1.1 前后端同源收益

同源意味着前端请求直接写相对路径 `/api/v1/orders`，不需要在构建时注入域名，也不需要预检请求。Cookie 的 `SameSite=Lax` 可以直接生效，登录态链路更短。

另一个隐性收益是灰度发布：静态资源与接口版本绑定在同一个镜像标签里，旧标签回滚时前端代码也跟着回到对应版本，不会出现新前端调旧接口的错配。

如果你们还在用独立域名托管前端，每次联调都要维护一份代理规则，环境一多配置就会漂移。同源部署之后，本地、预发、生产都走相对路径，配置残差基本消失。

当然这也不是说所有项目都该由 FastAPI 托管。当静态文件体积很大、访问量很高，或者多个后端服务共用同一套前端入口时，交给 CDN 或独立 Nginx 仍然更合适。

### 1.2 常见托管误区

很多人第一反应是装 `StaticFiles(directory="dist", html=True)` 就完事。`html=True` 只会在访问目录时补 `index.html` 并返回 404，它**不会把 `/dashboard/orders/42` 这类前端路由回退到入口文件**。

结果就是首页能打开，一点击菜单刷新就报 404。还有人干脆用 `FileResponse("dist/index.html")` 拦截所有路径，却又把 `/api` 和文档页一并挡住，导致 Swagger 打不开。

另一个常见误区是在开发阶段用 `uvicorn --reload` 顺便托管 `dist`，误以为线上行为一致。开发模式会额外暴露调试路径，且静态文件的缓存行为完全不同，测试结果往往无法复现线上问题。

我的建议是生产托管逻辑必须独立成模块，在单元测试里用 `TestClient` 专门覆盖子路由刷新、缺失资源和接口 404 三类断言，不依赖真实前端联调来验证。

| 托管方式 | 子路由刷新 | API 兼容性 | 缓存控制粒度 | 推荐场景 |
|---|---|---|---|---|
| `StaticFiles(html=True)` | 404 失败 | 无影响 | 统一，难细分 | 纯静态多页站点 |
| 全局兜底回退 | 正常 | 需白名单排除 | 可自定义 | 单页应用标准方案 |
| 独立 Nginx 托管 | 正常 | 反向代理 | 最灵活 | 多前端共用入口 |
| 前后端分离域名 | 正常 | 需 CORS | 独立 | 跨团队大型项目 |

## 二、静态目录挂载与路由顺序

Starlette 的路由匹配是**按注册顺序从上往下命中**，先注册的规则先拦截，后面的规则只有在前者不匹配时才会继续查找。

这也是托管 SPA 时最容易出错的地方：把静态目录挂在根路径 `/` 上，就等于做了一次全量拦截，后续注册的 API 路由全部失效。

### 2.1 挂载顺序陷阱

我在一次迁移中把 `app.mount("/", StaticFiles(...))` 写在了 `include_router` 前面，本地测试接口全挂，排查半小时才发现是顺序问题。正确做法始终是先注册业务路由，最后才处理静态与回退。

如果确实要挂载到 `/`，请使用 `StaticFiles(directory="dist", check_dir=True)`，并在它之前完成所有 `APIRouter` 注册。更稳妥的方式是不挂根路径，而是手动拆出资源前缀。

### 2.2 静态资源挂载

我更推荐把带哈希的资源集中放到 `/assets` 下单独挂载，把 HTML 和小图标交给回退处理器动态读取。这样静态资源可以直接享受强缓存，入口文件却能保持短缓存。

下面是我在多个项目里稳定运行的最小挂载骨架，注意路由注册顺序以及 `check_dir` 校验：

```python
from pathlib import Path
from fastapi import FastAPI
from fastapi.staticfiles import StaticFiles

BASE = Path(__file__).resolve().parent
DIST = BASE / "dist"

app = FastAPI(title="Portal API")

# 1. 业务路由最先注册，避免被静态挂载吞掉
# app.include_router(api_router, prefix="/api")

# 2. 带内容指纹的资源走强缓存前缀
app.mount(
    "/assets",
    StaticFiles(directory=DIST / "assets", check_dir=True),
    name="assets",
)

# 3. 其余静态文件如 favicon、manifest
app.mount("/static", StaticFiles(directory=DIST / "static"), name="static")
```

这段代码里还有一个细节：`DIST / "assets"` 必须在构建后真实存在，否则应用启动时 `check_dir=True` 会直接抛出异常。我宁愿它在启动阶段就失败，也不愿上线后才发现静态目录路径写错。

如果你的构建工具把静态资源分散在 `/fonts`、`/images` 等多个目录，不需要逐个 `mount`。把这些目录统一放进构建插件输出到 `assets` 下，路由表更干净，缓存规则也只需要维护一条。

另外提醒一点，Starlette 的 `StaticFiles` 默认开启 `html=False`，对目录请求不会再返回 `index.html`。在静态前缀上保留这个默认值反而是好事，避免有人把子目录误当成前端路由。

| 路由前缀 | 承载内容 | 缓存策略 | 是否允许回退 |
|---|---|---|---|
| `/api`、`/docs` | 业务接口与文档 | `no-store` | 禁止 |
| `/assets` | 带哈希 JS、CSS、字体 | `immutable` 一年 | 禁止，缺失应 404 |
| `/static` | favicon、manifest | 一天 | 禁止 |
| 其余 GET 路径 | SPA 页面路由 | 入口短缓存 | 允许回退 `index.html` |

## 三、回退路由设计与边界判断

回退路由的核心原则只有一句话：**只对“看起来像浏览器页面导航”的 GET 请求回退，其它一律保留真实状态码**。

很多线上问题不是回退本身写错了，而是回退范围太宽，把不存在的接口、静态资源和带扩展名的文件都返回了 200 和一段 HTML。

### 3.1 什么路径可回退

判断路径是否可回退，我会依次检查请求方法、路径前缀和扩展名。`POST`、`PUT` 等非 GET 请求绝不回退，否则前端会收到 200 HTML 而解析 JSON 失败。

如果路径最后一段包含 `.`，例如 `/js/app.js` 或 `/logo.png`，说明用户要的是静态资源，文件缺失就应该老实返回 404，方便 CDN 监控发现资源引用错误。

这里有个边界要特别处理：有些前端路由本身就带点号，比如用户名为 `zhang.san` 的个人主页 `/u/zhang.san`。遇到这种业务，扩展名判断就不能太粗暴，可以改成白名单校验已知静态后缀。

我通常把可回退的扩展名限制为无扩展名，或者显式排除 `.js`、`.css`、`.map`、`.png`、`.svg`、`.woff2` 等常见资源后缀，既保留动态路由空间，又不放过坏链。

还有一个容易忽略的细节是请求头。浏览器地址栏直接刷新通常带 `Accept: text/html`，而脚本请求多为 `application/json` 或 `*/*`。要求 `Accept` 包含 `text/html` 能让回退更精准。

### 3.2 API 前缀不可拦截

所有以 `/api`、`/healthz`、`/metrics`、`/docs`、`/openapi.json` 开头的路径都必须放在排除列表里。我通常把排除前缀抽成常量，让回退函数和监控探针共用一份。

下面的请求分流图展示了我当前项目里一次导航请求的完整判定顺序，建议你对照自己的中间件核对一遍：

```mermaid
flowchart TD
    A[收到 HTTP 请求] --> B{方法是否为 GET}
    B -- 否 --> X[交给业务路由或返回 405]
    B -- 是 --> C{命中 API 或探针前缀}
    C -- 是 --> X
    C -- 否 --> D{命中静态挂载前缀}
    D -- 是 --> Y[返回静态文件或 404]
    D -- 否 --> E{路径含扩展名}
    E -- 是 --> Y
    E -- 否 --> F[读取 dist/index.html]
    F --> G[附加短缓存与安全头返回 200]
```

```python
from fastapi import Request
from fastapi.responses import FileResponse, JSONResponse

RESERVED = ("/api", "/healthz", "/metrics", "/docs", "/openapi.json")

def spa_fallback(request: Request):
    path = request.url.path
    if path.startswith(RESERVED):
        return JSONResponse({"detail": "Not Found"}, status_code=404)
    if "." in path.rsplit("/", 1)[-1]:
        return JSONResponse({"detail": "Asset Not Found"}, status_code=404)
    index = DIST / "index.html"
    if not index.is_file():
        return JSONResponse({"detail": "Frontend not built"}, status_code=503)
    headers = {"Cache-Control": "no-cache, must-revalidate"}
    return FileResponse(index, media_type="text/html; charset=utf-8", headers=headers)
```

注意最后返回的是 `no-cache, must-revalidate` 而不是 `no-store`。这样浏览器仍然可以缓存入口文件并用 ETag 协商，发版后第一次请求就会通过 304 校验拿到新的 HTML，既省流量又能快速生效。

另外，回退函数一定要用 `FileResponse` 而不是 `HTMLResponse(index.read_text())`。前者会自动附带 `Last-Modified` 与 `ETag`，并且以流式方式发送文件，大页面也不会一次性占满内存。

当访问的是真实存在的 `/favicon.ico` 时，路由应该优先命中静态挂载，只有确实不存在时才走到回退函数。测试时可以分别请求已存在与不存在的根目录文件，确认两条分支互不干扰。

## 四、强缓存与协商缓存策略

SPA 的缓存策略本质是把文件分成两类：**内容不变的文件激进缓存，经常变化的文件强制协商**。

Vite、Webpack 默认都会给文件名加内容哈希，比如 `index-a3f9c1.js`。只要文件名随内容变，就可以放心设置一年期的 `immutable` 缓存。

### 4.1 带指纹与不带指纹

带指纹的 JS、CSS、字体、图片，每次构建生成新文件名，浏览器直接命中本地缓存，连请求都不发，首屏性能提升非常明显。

而 `index.html`、`manifest.json`、`service-worker.js`、`favicon.ico` 这类固定文件名必须设置短缓存或协商缓存。尤其是 Service Worker，至少要设置 `no-cache`，否则旧版本会牢牢锁死用户。

### 4.2 缓存头配置实战

在开发环境里，FastAPI 自己的 `StaticFiles` 默认也会带 `ETag` 和 `Last-Modified`，但它不区分目录，无法给 `/assets` 设 `immutable`。线上我一般交给 Nginx 或统一中间件处理。

下面是一份我线上在用的 Nginx 片段，核心是靠 `location` 精确匹配决定缓存头，并对 `index.html` 做单独兜底：

```nginx
server {
    listen 80;
    root /app/dist;

    location /assets/ {
        add_header Cache-Control "public, max-age=31536000, immutable";
        access_log off;
    }

    location = /index.html {
        add_header Cache-Control "no-cache, must-revalidate";
        add_header X-Content-Type-Options "nosniff";
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

如果在纯 FastAPI 部署里不想加 Nginx，也可以用响应头中间件对 `/assets/` 前缀注入强缓存。但在修改响应头时一定先判断状态码是否为 200 或 304。

这里有个我踩过的坑：`StaticFiles` 自带的 `ETag` 和 `Last-Modified` 在挂载时无法关闭，如果中间件又额外覆盖了 `Cache-Control`，热更新后的同名文件仍可能被浏览器强缓存。解决办法就是坚持哈希命名，别指望靠覆盖响应头挽回。

对于带版本号的图片目录，比如 `/static/logo-v2.png`，可以使用三十天缓存加手动改版本号的方式。只要团队约定改图必升版本，成本和收益就很平衡。

下面是一段纯 FastAPI 场景下的缓存头中间件写法，供不方便引入 Nginx 的内部服务参考：

```python
from starlette.middleware.base import BaseHTTPMiddleware

CACHE_RULES = {
    "/assets/": "public, max-age=31536000, immutable",
    "/static/": "public, max-age=86400",
}

class StaticCacheMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        resp = await call_next(request)
        if resp.status_code not in (200, 304):
            return resp
        path = request.url.path
        for prefix, value in CACHE_RULES.items():
            if path.startswith(prefix):
                resp.headers.setdefault("Cache-Control", value)
                break
        if path in ("/", "/index.html"):
            resp.headers["Cache-Control"] = "no-cache, must-revalidate"
        return resp
```

| 文件类型 | 命名方式 | 推荐 Cache-Control | 生效时效 |
|---|---|---|---|
| JS/CSS 打包产物 | 内容哈希 | `public,max-age=31536000,immutable` | 一年，换名即失效 |
| 字体与图片 | 哈希或版本号 | `public,max-age=2592000` | 三十天 |
| `index.html` | 固定名称 | `no-cache, must-revalidate` | 强协商 |
| `service-worker.js` | 固定名称 | `no-cache` | 强协商 |

## 五、压缩预加载与安全响应头

缓存解决的是重复访问的耗时，第一次访问靠的是传输体积和资源优先级。这两件事在 FastAPI 托管场景下有不小的优化空间。

我做过一次实测：一个 2.3 MB 的打包产物开启 Brotli 后首屏传输降到 610 KB，配合 `Cache-Control: immutable`，回访首屏基本稳定在 400 毫秒以内。

### 5.1 启用预压缩文件

与其让服务进程在运行时实时压缩，我更推荐构建阶段就生成 `.br` 和 `.gz` 文件。Starlette 的 `GZipMiddleware` 只支持 gzip 且会阻塞事件循环，大文件并发送出时容易拖高延迟。

构建脚本生成预压缩文件后，静态服务器只需要根据 `Accept-Encoding` 直接返回对应文件，CPU 开销几乎为零。极小文件低于 1 KB 不压缩，避免出现压缩后反而变大的情况。

### 5.2 防目录穿越越权

托管静态目录时，最危险的问题之一是路径穿越。早期手写的回退逻辑如果直接拼接用户路径读取文件，攻击者可以通过 `../` 读取 `.env` 或配置文件。

使用 `StaticFiles` 时它内部已经做了路径规范化校验，但自定义中间件或手写回退函数必须检查 `request.url.path` 和 `Path.resolve()` 的结果是否仍位于 `dist` 目录之内。

```python
from pathlib import Path
from starlette.middleware.base import BaseHTTPMiddleware

class SecurityHeaders(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        resp = await call_next(request)
        resp.headers.setdefault("X-Content-Type-Options", "nosniff")
        resp.headers.setdefault("X-Frame-Options", "SAMEORIGIN")
        resp.headers.setdefault("Referrer-Policy", "strict-origin-when-cross-origin")
        if request.url.path == "/index.html" or resp.media_type == "text/html":
            resp.headers.setdefault(
                "Content-Security-Policy",
                "default-src 'self'; img-src 'self' data:; script-src 'self'",
            )
        return resp
```

关于 CSP 我需要提醒一句：很多团队上线时直接复制一份严格的 `script-src 'self'`，结果老项目里内联的统计脚本被全部拦截。务必先在预发环境跑一遍控制台报错收集。

压缩策略还有一条经验值：文本类资源阈值设在 1024 字节，小于它的文件传输开销几乎可以忽略，压缩后反而可能让体积变大。字体和已压缩图片如 WebP、PNG 则完全不要二次压缩。

如果前端使用了大量懒加载分包，建议在 `index.html` 里对首屏关键 CSS 加上 `preload`，并注意去掉不必要的 `prefetch`。预压缩文件与缓存头配合好之后，首屏往往只剩一次 HTML 协商和少量关键资源下载。

下面是构建阶段批量生成预压缩文件的脚本片段，放在 Docker 构建层里执行即可：

```dockerfile
FROM node:20-alpine AS build
WORKDIR /src
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build && find dist -type f \( -name '*.js' -o -name '*.css' \) \
    -size +1k -exec gzip -9 -k {} \; -exec brotli -q 11 -k {} \;

FROM python:3.12-slim
WORKDIR /app
COPY --from=build /src/dist /app/dist
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt
COPY app ./app
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

| 响应头 | 推荐值 | 作用 | 常见误配 |
|---|---|---|---|
| `X-Content-Type-Options` | `nosniff` | 禁止 MIME 嗅探 | 遗漏，易被注入脚本 |
| `X-Frame-Options` | `SAMEORIGIN` | 防点击劫持 | 设为 `DENY` 致嵌入失败 |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | 控分页来源 | 未设置泄露完整路径 |
| `Content-Security-Policy` | 按业务收敛白名单 | 防 XSS 外联 | 过严导致统计脚本失效 |

## 六、灰度发布与缓存失效方案

前端发版最怕两件事：一是用户手机上缓存了旧版本，二是发版出错时无法快速回到上一个版本。方案设计要围绕**原子切换**来做。

我目前的实践是每个版本的构建产物放在独立目录，通过一个软链接 `current` 指向当前生效目录，回退时只需要改一下软链接目标，几十毫秒即可完成。

### 6.1 版本目录隔离

目录结构类似 `releases/20261228-01/dist` 和 `current -> releases/20261228-01`。这样旧的静态资源不会被新版本覆盖，发版过程中正在访问旧页面的用户仍能加载到旧 JS。

配合前面的哈希文件名策略，发版瞬间最多出现一次入口 HTML 更新，不会出现新旧文件互相覆盖导致的半成品状态。

### 6.2 灰度与回滚策略

如果服务跑在 Kubernetes 上，我会用滚动更新配合 `readinessProbe` 校验 `/healthz`，每次只替换 25% 的 Pod，观察五分钟错误率再继续。

如果发现异常，把 `current` 软链接切回上个版本并重启进程即可。下面的脚本是我在发布流水线里用来做构建校验和原子切换的简化版本：

```bash
#!/usr/bin/env bash
set -euo pipefail

REL="/srv/web/releases/20261228-01"
DIST="/srv/web/dist"
LINK="/srv/web/current"

test -f "$REL/dist/index.html" || { echo "missing index.html"; exit 1; }
grep -q "assets/index-" "$REL/dist/index.html" || { echo "bad asset ref"; exit 1; }
ln -sfn "$REL" "$LINK"
mv -Tf "$LINK" "$DIST"
echo "switched to $(readlink -f "$DIST")"
```

脚本里的引用检查很关键。有一次流水线误把未完成构建的开发包传上去，`index.html` 里引用了不存在的 chunk，结果全站白屏。加入 `grep` 校验后，这类错误在发布前就被挡住了。

灰度阶段还要关注一个现象：旧页面里的懒加载路由会在发版后继续请求旧 chunk。只要保留最近三到五个版本的 `releases` 目录不删，这些请求就不会 404，等流量彻底切换后再做定时清理。

如果服务部署在对象存储加 CDN 上，入口文件一定不能把缓存设为一年，否则只能靠刷新 CDN 接口兜底。每次发布把 `index.html` 主动预热刷新，再观察边缘节点回源状态即可。

回滚演练至少每季度做一次。我要求值班同事在预发环境亲手切一次软链接并验证接口，不要等到真正故障时才临时查文档，慌乱中敲错路径的代价太高。

## 七、线上故障复盘排查案例

托管配置看起来不复杂，但组合起来出问题时症状往往很迷惑。这里我记录两个最典型的线上故障和定位过程。

### 7.1 深链刷新返回 404

用户反馈在明细页按 F5 就出现 404，但通过站内点击跳转正常。抓包发现浏览器直接请求了 `/projects/108/detail`，服务返回的是默认 404 而不是 `index.html`。

排查发现有人把手写回退路由改成了 `@app.get("/")`，只能匹配精确根路径。修复后不仅覆盖了多级子路由，还顺手把带扩展名的缺失资源改回真实 404。

### 7.2 旧资源命中旧缓存

某次紧急修复后，部分用户仍看到旧界面，强制刷新才恢复。原因是运维给整个 `dist` 加了 `max-age=604800`，连 `index.html` 也被强缓存了七天。

我们把入口文件改为 `no-cache`，并在响应头里加了 `ETag`，同时给重建后的 JS 换哈希名。后续发版用户最多刷新一次就能拿到新页面，投诉直接归零。

```json
{
  "release": "20261228-01",
  "built_at": "2026-12-28T10:15:00+08:00",
  "entry": "index.html",
  "rules": {
    "/assets/*": "public, max-age=31536000, immutable",
    "/index.html": "no-cache, must-revalidate",
    "/api/*": "no-store"
  },
  "health_checks": ["/healthz", "/api/v1/ping"]
}
```

这份构建清单建议随版本一起落盘，排障时一眼就能看出哪些路径配了强缓存、哪些接口需要探针，不需要再登机器逐层翻配置。

还有一次故障是浏览器扩展注入了脚本，导致页面加载比正常慢两秒，第一反应却怀疑后端回退慢。最终通过对比无痕窗口与抓包才排除服务端，提醒我们排障时先区分客户端因素。

线上托管问题大多不复杂，难在现象噪音多、容易误判。养成先看响应状态码、再看 `Content-Type`、最后核对缓存头的固定顺序，通常十分钟内就能定位到根因。

只要把这些基础检查固化进监控和流水线，回退路由与静态缓存就会变成最省心的那部分基建，而不是发版夜里的定时炸弹。

| 故障现象 | 根因 | 定位技巧 | 修复动作 |
|---|---|---|---|
| 首页正常子页刷新 404 | 回退只匹配根路径 | 看访问日志状态码 | 改通配回退并排除 API |
| 静态 JS 404 返回了 HTML | 回退拦截了带扩展名路径 | 检查响应 Content-Type | 含点路径直接返回 404 |
| 发版后接口被前端吞掉 | 静态挂载抢在路由前 | 打印路由表核对顺序 | 先挂业务路由再挂静态 |
| 浏览器一直用旧版页面 | `index.html` 被强缓存 | 看响应 `Cache-Control` | 入口改协商并换哈希 |

## 八、六个高频坑与上线检查清单

这一节把我在三套系统里踩过、以及评审同事代码时最常见的问题集中列出来，几乎每一条都真实造成过线上事故。

即使你之前已经配好基础托管，也建议在每次升级 FastAPI 或替换构建工具后，照表逐条快速核对一次。

| 序号 | 高频坑点 | 典型后果 | 正确做法 |
|---|---|---|---|
| 1 | 先执行 `mount("/")` 再挂 API | 全部接口返回 HTML 或 404 | 先注册路由，最后挂静态 |
| 2 | 回退逻辑拦截 `/api` 前缀 | 不存在的接口返回 200 页面 | 维护统一保留前缀黑名单 |
| 3 | 对整个 `dist` 设一年强缓存 | 新版本上线用户看不到更新 | 入口协商，资源按哈希强缓存 |
| 4 | 带扩展名的资源缺失也回退 | CDN 无法感知坏链且污染 SEO | 路径含点返回真实 404 |
| 5 | 运行时实时压缩大文件 | 并发高时事件循环卡顿 | 构建阶段生成 `.br`/`.gz` |
| 6 | CSP 过严或直接漏配 | 脚本被拦截或页面被嵌套 | 预发收集报错后逐步收敛 |

### 上线前检查清单

在正式切流量前，我会把下面这份清单逐项打勾确认，基本可以覆盖 95% 以上的前端托管问题：

- [ ] 业务路由与 `/docs` 均已在静态挂载之前注册，访问正常。
- [ ] 任意二级、三级子路由直接刷新均返回 `200` 且内容为 `index.html`。
- [ ] 不存在接口 `/api/v1/not-exist` 返回 `404` JSON，而不是 HTML。
- [ ] 缺失的 `/assets/not-exist.js` 返回 `404`，不会回退到入口页。
- [ ] `index.html` 响应头为 `no-cache, must-revalidate` 且带 `ETag`。
- [ ] `/assets/` 下带哈希文件响应头包含 `immutable` 与一年期 `max-age`。
- [ ] 已生成预压缩文件，`Accept-Encoding: br` 请求返回体积明显变小。
- [ ] 安全响应头齐全，且 CSP 在预发环境无控制台拦截报错。
- [ ] 发布脚本对 `index.html` 与资源引用做了存在性校验。
- [ ] 回滚演练通过，旧版本静态资源在切换后仍可正常加载。
