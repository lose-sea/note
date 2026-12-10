# Docker Compose + Nginx 实战：反向代理、HTTPS 与灰度分流

> 容器跑起来只是第一步。真正的第一波事故，往往发生在外部流量打进来的那一刻：`proxy_pass` 写成了 `localhost:8000`、`Connection` 头没清空、SSE 被缓冲成一次性输出、证书续期后忘了 reload。本文把 Nginx 放进 Compose，逐项拆解反向代理、TLS、真实 IP、灰度分流与无损重载的工程细节。

---

## 一、为什么要在容器前加 Nginx

容器化之后最常见的偷懒做法，是给应用直接写一行 `ports: "8000:8000"`，把公网流量交给业务进程自己处理 TLS、压缩与限流。本地联调毫无问题，上线后却要同时面对证书续期、慢客户端、突发流量与安全扫描四件事。

这四件事没有一件属于业务逻辑。把它们交给 Nginx，等于把横切关注点收拢到一个可以独立重启、独立观测、独立限流的组件里；应用只剩一件事要做：收到一个干净的 HTTP 请求，返回业务结果。

### 边缘承担的六件事

把职责拆开看，边缘代理真正在替应用挡的东西是这些：

| 能力 | 放在 Nginx 边缘 | 塞进应用进程的代价 |
| --- | --- | --- |
| TLS 终结 | 私钥只落在边缘卷，轮换不动业务 | 每种语言各写一遍，重启才能换证书 |
| 静态与压缩 | 前端产物直出，gzip/brotli 在边缘 | 占业务 worker，压缩 CPU 与请求抢核 |
| 限流与连接保护 | `limit_req` 在七层挡住突发 | 要自己实现令牌桶与队列，易被穿透 |
| 上游健康 | `max_fails` 十秒内摘除假死实例 | 需要服务发现组件或手工摘流量 |
| 协议适配 | HTTP/2、WS、SSE 的差异在边缘抹平 | 框架版本一升级就要重新验证 |
| 访问日志 | 一份口径统一、含耗时的入口日志 | 各服务格式不一，排障靠猜 |

最容易被低估的是「上游健康」。`max_fails=3` 配 `fail_timeout=10s`，就能让一个假死实例在十秒内被摘掉，恢复后自动回到轮询，业务代码零改动。

### 什么时候可以不加

只有单实例、流量来自云 LB、证书与限流都已在 LB 上做好时，再套一层只是多一跳，可以省掉。只要出现「同机多容器共享 80/443」「按路径分给不同服务」「按比例切流」中的任意一条，边缘代理就不可避免。

---

## 二、Compose 网络与服务名解析

所有 502 里出现频率最高的一类，是把 `proxy_pass http://localhost:8000` 写进了 nginx 配置。它在宿主机上能跑，因为宿主机确实映射出了 8000；但在容器里，`localhost` 指的是 nginx 自己。

### 两个回环地址的区别

在 nginx 容器内，`127.0.0.1:8000` 上没有任何进程监听，内核直接返回 `Connection refused`，Nginx 把它翻译成 502。这就是「宿主机 curl 通、页面却 502」的完整解释。

正确写法是用 Compose 的服务名。`docker compose up` 会创建 `<project>_default` 网络，并在该网络的 `127.0.0.11` 内嵌 DNS 上为每个服务注册记录，所以 `app:8000` 在 nginx 容器里能解析。

```yaml
services:
  nginx:
    image: nginx:1.27-alpine
    ports: ["80:80", "443:443"]
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./certbot/conf:/etc/letsencrypt:ro
      - ./certbot/www:/var/www/certbot:ro
  app:
    build: .
    expose: ["8000"]
networks:
  default:
    name: shop_default
```

注意 `ports` 与 `expose` 的区别：前者映射到宿主机供外部访问，同网络的容器访问 `app:8000` 走容器 IP；生产环境只留 `expose`，不写端口，外部就永远够不到它。

更彻底的隔离是给应用单独一张 `internal: true` 网络，只让 nginx 挂在对外网络上，应用连出网能力都没有。

把整条链路画出来，排障时才不会在错误的层上打转：

```mermaid
flowchart LR
    C[浏览器] -->|443 TLS| N["nginx 容器：终结 TLS"]
    N -->|静态资源| S["本地只读卷"]
    N -->|app:8000| U["upstream app_backend"]
    U --> A1[app 实例 1]
    U --> A2[app 实例 2]
    A1 --> DB[(Postgres)]
    A2 --> DB
    N -.-> LOG["access.log：request_time"]
```

图中真正跨进程的只有两跳：客户端到 nginx、nginx 到上游。任何一次 502 都能用这两跳二分定位。

### 502 与 504 的分野

502 是「上游给了无效响应或根本连不上」，504 是「连上了但超时」。前者查 DNS、端口、上游进程；后者查上游处理耗时、`proxy_read_timeout` 与慢查询。

| 现象 | 最常见根因 | 一句话验证 |
| --- | --- | --- |
| 502 `connect() failed (111)` | 上游未监听或写了 `localhost` | 容器内 `nc -z app 8000` |
| 502 `no resolver defined` | 变量 `proxy_pass` 缺 `resolver` | 配置里搜 `resolver 127.0.0.11` |
| 502 `upstream prematurely closed` | 上游 keep-alive 短于 Nginx | 比对两边空闲超时 |
| 504 `upstream timed out` | 业务慢或超时配太小 | 看 `$upstream_response_time` |
| 502 只在滚动更新后出现 | 旧容器 IP 仍在 upstream 缓存 | `docker compose ps` 比对 |

### 最短链路排查法

排查顺序应该是「宿主机 → 容器网络 → 上游进程」，每一步都用一条命令把范围砍掉一半。

`getent hosts app` 不通，说明服务名或网络挂错；`nc -z app 8000` 不通，说明上游没监听或端口写错；绕过 nginx 直连上游仍然失败，问题就在应用而不在代理。

```bash
# 1. 在 nginx 容器里确认 DNS，而不是在宿主机上猜
docker compose exec nginx getent hosts app

# 2. 确认端口可达（alpine 镜像自带 nc）
docker compose exec nginx sh -c 'nc -z -w2 app 8000 && echo PORT_OK'

# 3. 绕过 nginx 直接打上游，区分是解析错还是上游挂了
docker compose exec nginx \
  curl -s -o /dev/null -w 'upstream=%{http_code}\n' http://app:8000/health
```

三条都通却仍然 502，就该去读 nginx 的 error.log 原文。

---

## 三、上游 keepalive 与连接复用

Nginx 默认对上游使用 HTTP/1.0 短连接：每个请求重新三次握手，响应结束后由 Nginx 主动关闭。QPS 上千时，你会看到大量 `TIME_WAIT`，以及 p99 里几十毫秒与业务毫无关系的握手开销。

### 三个必须成对的指令

开启上游长连接要三条指令同时到位，缺一条就退化成短连接：

- `upstream` 块内写 `keepalive 32;`，表示每个 worker 保留的空闲连接数
- `proxy_http_version 1.1;`，HTTP/1.0 不支持 keep-alive
- `proxy_set_header Connection "";`，清掉默认追加的 `Connection: close`

第三条最容易被漏。它的作用是显式把该请求头置空，让 Nginx 不再向上游声明短连接；少了这一行，前两行等于白配。

```nginx
upstream app_backend {
    zone app_backend 64k;
    server app:8000 max_fails=3 fail_timeout=10s;
    keepalive 32;
}

server {
    listen 80;
    server_name shop.example.com;

    location / {
        proxy_pass http://app_backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### 容量与超时怎么定

`keepalive 32` 是每个 worker 的连接池，不是全局值。4 个 worker、32 条空闲连接合计 128 条上游 socket，相对 `worker_connections 1024` 完全够用。

上游也要配合。Uvicorn 的 `--timeout-keep-alive`、Gunicorn 的 `--keepalive` 默认只有 2 秒，短于 Nginx 的空闲回收周期，连接会被上游先关。

后果是 Nginx 拿到一个已半关闭的 socket，写请求时才发现对端没了，表现为偶发 502 或不稳定的 p99。把上游 keep-alive 调到 65 秒以上更稳。

### IP 漂移与缓存

容器重启后 IP 会变，而 Nginx 对静态 `server app:8000` 只在启动时解析一次。

滚动更新之后就出现典型症状：新容器明明已经起来了，502 还在持续报，直到有人手动 reload 一次。

开源版从 1.27.3 起支持在 `upstream` 内写 `server app:8000 resolve;`，配合 `zone` 与 `resolver 127.0.0.11 valid=10s;` 实现动态解析。老版本只能用变量 `proxy_pass`，或者在发布脚本里补一次 reload。

---

## 四、长连接升级与缓冲关闭

普通反向代理只读一个请求头、返回一个响应体就结束；WebSocket 要求连接在升级后长期保持双向通信，SSE 要求响应体像水龙头一样持续滴出。两者在 Nginx 上的配置思路完全相反，混在一起配往往两头都不对。

### 升级头的条件化写法

WebSocket 握手必须带 `Upgrade: websocket` 与 `Connection: Upgrade`，但这两个头不能无脑写死：对着普通 HTTP 请求发 `Connection: upgrade`，会让部分上游框架直接拒绝。

标准做法是用 `map` 根据 `$http_upgrade` 生成 `$connection_upgrade`：客户端带了升级头就发 `upgrade`，没带就发 `close`。这一段几乎是所有 WS 反代的必经模板。

超时也要单独放大。`proxy_read_timeout` 默认 60 秒，而 WebSocket 空闲时不会有任何数据流动，60 秒后 Nginx 主动断开，前端表现为「每分钟掉一次线」。

### SSE 为什么被缓冲

SSE 走的是普通 HTTP，但 Nginx 默认开启 `proxy_buffering`：它要攒够一个 buffer（`proxy_buffer_size` 量级）才开始往下游吐，于是「逐字输出」变成了「憋一大段才出现」，流式体验彻底消失。

三行配置可以解决：`proxy_buffering off`、`proxy_cache off`、`gzip off`。最后一行最常被忽略——gzip 模块本身也要攒数据才能压缩，对 `text/event-stream` 必须关掉。

如果不想为每条 SSE 路径单独写 location，也可以在应用响应头里加 `X-Accel-Buffering: no`。Nginx 见到它会自动关闭该响应的缓冲，这是改动最小的兜底方案。

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

location /ws/ {
    proxy_pass http://app_backend;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
}

location /sse/ {
    proxy_pass http://app_backend;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_buffering off;
    proxy_cache off;
    gzip off;
    proxy_read_timeout 3600s;
}
```

WS 与 SSE 分属两个 location，是因为一个需要升级头、一个必须保持普通请求头，共用会互相污染。

---

## 五、HTTPS 证书签发与自动续期

让 Nginx 在容器里终结 TLS，最大的好处是证书与私钥只存在于一个只读挂载卷中，业务镜像完全不需要知道证书长什么样，也不需要理解 ACME 协议。

### 两种签发工具取舍

certbot 是官方客户端，文档最全、插件生态最广，webroot 模式在有 80 端口时最省心；acme.sh 是纯 Shell 实现，体积小、内置几十家 DNS API，适合没有 80 端口或需要泛域名证书的场景。

无论选哪个，验证阶段必须把 80 端口留给 ACME challenge。典型写法是在 80 的 server 块里单独开一个 `location /.well-known/acme-challenge/` 指向共享卷，其余路径一律 301 到 HTTPS。

证书申请与续期必须共享同一个卷：certbot 写 `./certbot/conf`，Nginx 只读挂同一目录，容器内路径与宿主机一致，不用做路径转换。

### 续期后的重载钩子

certbot 续期只会刷新磁盘文件，正在运行的 Nginx 仍然持有旧证书的内存副本，直到下一次 reload。

少了这一步就会出现最难受的故障：续期日志显示成功、磁盘上证书是新日期、浏览器依旧报证书过期。排查时会怀疑签发失败，实际只是没重载。

最稳的做法是把续期放在宿主机 cron，成功后立刻 `docker compose exec -T nginx nginx -s reload`。不要在 certbot 容器里挂 Docker socket 去执行 compose，那等于把宿主机 root 交给一个联网容器。

```yaml
  certbot:
    image: certbot/certbot:latest
    volumes:
      - ./certbot/conf:/etc/letsencrypt
      - ./certbot/www:/var/www/certbot
    entrypoint: >
      sh -c "trap exit TERM;
      while :; do
        certbot renew --webroot -w /var/www/certbot --quiet;
        sleep 12h & wait $${!};
      done"
```

这段 `entrypoint` 用 12 小时循环代替 cron，适合宿主机没有定时任务的场景；`trap` 保证 `docker compose down` 时优雅退出。`$$` 是 Compose 的变量转义，写成单个 `$` 会被编排层提前展开。

顺手加两条 TLS 加固：`ssl_protocols TLSv1.2 TLSv1.3;` 关掉旧协议，`ssl_session_cache shared:SSL:10m;` 让复访客户端省掉完整握手。

首签后用 `openssl s_client` 回读证书链，确认中间证书齐全，别等用户反馈「部分安卓机打不开」。

---

## 六、真实 IP 透传与信任链

上了反代之后，应用日志里的客户端 IP 会齐刷刷变成 `172.18.0.5`——那是 nginx 容器的地址。限流、风控、审计一起失效，因为所有人看起来都来自同一个来源。

### XFF 是链不是单值

`X-Forwarded-For` 的语义是「一路追加」：每经过一个代理，就把上一跳地址追加到末尾。所以它是逗号分隔的列表，第一项才是原始客户端，最后一项是最近一跳代理。

`$proxy_add_x_forwarded_for` 正是做这件事：取客户端请求里已有的 XFF，加上 `$remote_addr` 再发给上游。方便，但也意味着客户端自带的伪造值会被原样带进去。

边缘这一跳必须做清洗。如果 nginx 就是最外层，正确写法是 `proxy_set_header X-Forwarded-For $remote_addr;`——直接丢弃客户端传来的头，只写真实对端地址。

### 只信任已知网段

如果 nginx 前面还有云 LB 或 CDN，就不能用 `$remote_addr` 了，它只是 LB 的地址。此时要用 realip 模块：`set_real_ip_from` 声明可信网段，`real_ip_header` 指定从哪个头取值。

`real_ip_recursive on` 表示沿着 XFF 链继续往左找，直到第一个不属于可信网段的地址，把它作为真实客户端 IP。

网段宁可少写不要多写。写 `0.0.0.0/0` 等于告诉 Nginx「任何人发来的 XFF 我都信」，攻击者只要自带一个 `X-Forwarded-For: 1.2.3.4`，就能绕过所有基于 IP 的限流与封禁。

```nginx
# 只信任 LB / CDN 出口网段，0.0.0.0/0 等于允许任意伪造
set_real_ip_from 10.0.0.0/8;
set_real_ip_from 172.16.0.0/12;
real_ip_header X-Forwarded-For;
real_ip_recursive on;

# 边缘重写而非透传：客户端自带的 XFF 一律丢弃
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $remote_addr;
proxy_set_header X-Forwarded-Proto $scheme;
```

应用侧只认 `X-Real-IP` 或 `X-Forwarded-For` 的第一项，两者优先级要在框架里固定。`$realip_remote_addr` 保存替换前的原始对端地址，排查「上游代理是否可信」时很好用。

限流键建议用 `$binary_remote_addr`，realip 生效后它已是真实的客户端 IP。

---

## 七、灰度分流的三种落地方案

灰度要解决的问题只有一个：让一小部分流量走新版本，并且出问题时能在秒级切回旧版本。在 Compose 这套单机编排里，有三种成本递增的做法。

### 权重切流的写法

最直接的是在 `upstream` 里给两台实例配不同的 `weight`。`weight=9` 与 `weight=1` 就是 90/10 分流，语义清晰，不需要任何额外组件。

它的短板是粒度粗且不可控：同一个用户可能这次命中新版、下次命中旧版，对有状态页面极不友好；调整比例也只能改配置再重载。

### 按请求头命中金丝雀

想做到「指定用户走新版」，就用 `map` 把 `$http_x_canary` 或 `$cookie_canary` 映射成 upstream 名，再让 `proxy_pass` 引用变量。

这里有一个必须知道的代价：变量形式的 `proxy_pass` 不会走 `upstream` 块的 keepalive 与 `max_fails`，每次请求都要重新解析并新建连接。

金丝雀流量占比很小时几乎无感，全量切过去之后就会变成明显的性能问题。所以这套写法适合「定向验证」，不适合「长期作为主链路」。

用变量时还要配 `resolver 127.0.0.11 valid=10s;`，否则 Nginx 启动即报 `no resolver defined to resolve app_canary`，整个配置加载失败。

```nginx
upstream app_stable { server app:8000;        keepalive 32; }
upstream app_canary { server app-canary:8000; keepalive 32; }

map $http_x_canary $pool {
    default app_stable;
    "v2"    app_canary;
}

map $cookie_canary $pool_final {
    default $pool;
    "v2"    app_canary;
}

server {
    listen 80;
    resolver 127.0.0.11 valid=10s;

    location / {
        proxy_pass http://$pool_final;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        add_header X-Served-By $pool_final always;
    }
}
```

`add_header X-Served-By` 这行很小但很值：出问题时看一眼响应头就知道命中了哪套上游，比翻日志快得多。

### 两套上游加重载

第三种是发布脚本直接生成两套完整 `upstream` 定义，改完配置 `nginx -t` 校验再 reload。它保留了 keepalive、健康检查与全部上游特性。

切流比例可以任意精细，回滚就是再改一次数字并重载，整个过程只有一个配置文件在变，审计链条非常短。

代价是每次调比例都要动文件并重载，脚本必须处理校验失败时的回滚，否则一次手误就能让整站配置加载失败。

| 维度 | 权重切流 | 请求头 / Cookie | 两套上游加重载 |
| --- | --- | --- | --- |
| 分流粒度 | 按比例，无法定向 | 按用户，可精确到人 | 按比例，可任意细调 |
| 生效方式 | reload | 请求到达即生效 | reload |
| 会话粘性 | 无，需外部保证 | 强，Cookie 天然粘住 | 无 |
| 是否保留 keepalive | 是 | 否，变量写法绕开连接池 | 是 |
| 回滚速度 | 秒级 | 秒级，改 Cookie 即可 | 秒级，但需重载 |
| 适用场景 | 小流量试水 | 内测用户、定向验证 | 正式发布的主力方案 |

一句话选型：追求简单用权重，追求定向用 header 或 Cookie，追求可控与可回滚就用两套上游加重载。

---

## 八、无中断重载配置的流程

`nginx -s reload` 常被误解为「重启」，其实它只是给 master 进程发一个 HUP 信号：master 重新读取配置、校验语法，通过后 fork 新的 worker，再通知旧 worker 优雅退出。

### 平滑重载做了什么

监听 socket 始终握在 master 手里，所以重载期间不会有连接被拒绝。旧 worker 处理完手上的请求才退出，普通 HTTP 请求几乎完全无感。

长连接是例外。一个已经升级的 WebSocket 会挂在旧 worker 上直到客户端断开，旧 worker 不退出，新配置里针对这条连接的参数就永远不生效。灰度涉及长连接时，必须接受新旧并存一段时间。

### 单文件挂载的坑

用 Compose 把单个配置文件 bind mount 进容器时，`sed -i`、编辑器保存、`mv` 覆盖都会新建文件替换旧文件，而容器挂载点仍指向旧 inode。

结果很迷惑：宿主机上 `cat` 已经是新内容，容器里读到的还是旧的，reload 之后行为毫无变化，人会开始怀疑 Nginx 缓存。

定位方法很直接：在容器里 `cat` 一遍同一路径，与宿主机对比。不一致就是 inode 问题，改成挂目录，或者用 `cat > file` 原地写入而不是替换文件。

```bash
set -euo pipefail
CONF=./nginx/conf.d/default.conf
cp "$CONF" "$CONF.bak.$(date +%s)"

# 必须在容器内校验，宿主机路径与容器不一致
docker compose exec -T nginx nginx -t

docker compose exec -T nginx nginx -s reload

# 旧 worker 退出前仍在服务，长连接会拖住它
sleep 3
docker compose exec -T nginx sh -c 'ps -o pid,cmd -C nginx'
```

脚本里 `-T` 不能省，它关闭 TTY 分配，避免在 CI 或 cron 中因「不是终端」直接失败。

`nginx -t` 通过只代表语法正确，不代表新 upstream 可达。更稳的做法是 reload 后补一次健康探测，失败就回滚备份配置再重载。

---

## 九、日志格式与耗时归因拆解

出问题时最先被问到的两件事永远是「慢在哪」和「错在哪」。默认的 combined 格式两样都答不了，因为它既没有耗时，也没有上游信息。

### 两个耗时字段的分工

`$request_time` 是从读到请求第一个字节、到发完响应最后一个字节的总时间，包含客户端慢速下载；`$upstream_response_time` 只统计 Nginx 与上游之间那一段。

两者相减就是「Nginx 到客户端」的开销。差值大而总时间也不小，说明是客户端网络慢或响应体太大；两者都大，说明压力在上游。

`$upstream_response_time` 可能是逗号分隔的多值，对应重试或内部跳转产生的多次上游请求。看到多值就该检查 `max_fails` 是否把请求重放到了另一台实例。

### 把链路标识串起来

`$request_id` 是 Nginx 为每个请求生成的 32 位十六进制串。把它写进访问日志、同时用 `proxy_set_header X-Request-ID $request_id` 传给上游，一条 access log 就能和一条应用日志对上。

如果应用已经自己生成了 trace id，就让 Nginx 优先沿用，别在边缘另起一套：`map $http_x_request_id $req_id { default $http_x_request_id; "" $request_id; }`。

```nginx
map $http_x_request_id $req_id {
    default $http_x_request_id;
    ""      $request_id;
}

log_format trace escape=json
  '{"ts":"$time_iso8601","rid":"$req_id","ip":"$remote_addr",'
  '"m":"$request_method","u":"$request_uri","s":$status,'
  '"rt":$request_time,"urt":"$upstream_response_time",'
  '"ua":"$upstream_addr","us":"$upstream_status"}';

access_log /var/log/nginx/access.log trace;
```

最后别忘了日志会撑爆磁盘。json-file 驱动默认不轮转，务必配 `max-size` 与 `max-file`，或者让 Nginx 写挂载目录，交给宿主机 logrotate。

---

## 十、典型故障与上线检查清单

下面六条是这套架构里复现率最高的坑，几乎每条都能在半小时内定位——前提是你知道该看哪里。

| 现象 | 根因 | 处置 |
| --- | --- | --- |
| 宿主机能通，页面稳定 502 | `proxy_pass` 写了 `localhost` | 改成服务名 `app:8000` |
| 改完配置行为不变 | 单文件挂载导致旧 inode | 改挂目录或原地写入 |
| 流式输出变一次性 | `proxy_buffering` 未关 | 关缓冲、关 gzip、关缓存 |
| WS 每分钟断一次 | `proxy_read_timeout` 默认 60s | 放大到 3600s 并加心跳 |
| 续期成功仍报证书过期 | 未 reload | cron 里补 `nginx -s reload` |
| 限流把所有人算成一个 IP | XFF 未清洗或信任过宽 | 边缘重写，网段收窄 |

### 上线前的自检清单

把清单做成脚本或 PR 模板，比写在文档里更有效：

- 全仓库搜不到 `proxy_pass http://localhost`
- `nginx -t` 在容器内通过，配置以目录形式只读挂载
- 上游 keepalive 三条指令齐全，上游空闲超时大于 Nginx
- 所有 SSE 路径关缓冲，WS 路径超时已放大

- 证书目录只读挂载，续期后有 reload 钩子并实测过
- `set_real_ip_from` 只含可信网段，边缘重写 XFF
- 访问日志含 `$request_time`、`$upstream_response_time`、`$request_id`
- 灰度回滚演练过至少一次，回滚耗时记录在案

清单里最容易「写了但没做」的是最后一条。灰度方案再漂亮，没有演练过的回滚路径，真出事时依然要靠人现场改配置。

反向代理的价值不在于多一层，而在于把 TLS、限流、灰度、观测这些「与业务无关但必须正确」的事情，集中到一个可以单独校验、单独回滚的地方。

配置写得越显式，出问题时需要猜的东西就越少。
