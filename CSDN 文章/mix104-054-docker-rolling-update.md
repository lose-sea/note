# Docker Compose 生产平滑滚动升级实战：双副本切换与回滚脚本

> 去年双十一预热前一周，一次常规发版让小程序首页弹了 18 秒 502，客服群瞬间涌进上百条报障。
> 复盘很简单：那台 8C16G 单机只跑了一个 Compose 副本，每次 `up -d` 都先杀旧再拉新，启动预热那十几秒流量全撞空端口。
> 中小规模生产不必急着上 Kubernetes，用 Docker Compose 双副本切换、优雅停机和自动回滚脚本，同样能稳稳做到零停机发版。

这套方案我在 4 个线上服务（QPS 120～1,800）跑了近两年，经历上百次发版和 3 次紧急回滚，发版期 5xx 始终为 0。下面把架构、编排、脚本和踩坑完整摊开。

## 一、单机发布为什么总会短暂报 502

很多人觉得“容器重启就两秒”，但高并发下两秒就是几百个失败请求。消除抖动前，先看清断流窗口究竟出在哪。

### 1.1 默认重建容器的断流窗口

执行 `docker compose up -d` 时，默认会停旧容器、删旧容器、建新容器、再起进程监听端口。从旧端口关闭到新进程完成连接池初始化期间，服务完全无人接单。这段空窗往往只有六到二十秒，但在高峰期足够堆积数百条超时请求，甚至连带触发前端和网关的雪崩重试。

如果编排里还写死了 `container_name` 和宿主机端口映射（如 `"8000:8000"`），Docker 不允许第二个同配置容器并存，彻底堵死了先起新再摘旧的路。很多团队以为换个启动脚本就能零停机，结果一跑就撞上端口已被占用的报错，根源正是这个单实例绑定设计。

更隐蔽的一个问题是重启风暴下的连接池雪崩。老容器一停，客户端和反向代理同时发起重连，新容器刚打开监听端口就被几百个并发握手砸晕，启动时间反而比平时慢一倍，用户感受到的报错窗口会被成倍放大。

### 1.2 双副本切换的流量承接思路

解法很朴素：**新旧并存、先活后切、排空再退**。在单机 Compose 里，借 Nginx 反代加双槽位（`blue` / `green`）即可实现平滑切换。

下表对比三种常见发布策略，方便按机器余量和业务等级取舍。

| 维度 | 默认重建 | 全量蓝绿 | 双副本滚动 |
| --- | --- | --- | --- |
| 断流窗口 | 5～30 秒 | 接近 0 秒 | 接近 0 秒 |
| 峰值内存 | 1 倍 | 2 倍 | 1.5～2 倍 |
| 回滚速度 | 慢（需重启） | 秒级 | 秒级 |
| 维护成本 | 极低 | 中等 | 低～中 |
| 适用场景 | 内部工具 | 核心交易 | 中小生产服务 |

若机器剩余内存连两份进程都放不下，应先扩容或收紧 Worker 数，否则发版瞬间触发 OOM 更危险。一般建议平时单机内存利用率控制在 45% 以内，这样滚动切换时即使两个槽位满载并存，依然能留出足够余量给系统页缓存、Nginx 和监控采集代理。

此外，如果这台机器上同时跑着多个微服务，发版时应避免所有服务并发滚动。用统一发布锁或者错峰触发，确保同一时刻最多只有一个服务处于双副本并存态，就能在不增加服务器成本的前提下把峰值内存稳稳压在安全线以内。

## 二、滚动升级架构与流量摘除时序

写脚本前先把先后顺序和超时参数画清楚。只要时序不倒挂，90% 的发布抖动都能提前避开。

### 2.1 新旧副本并存的端口策略

推荐**自定义内网 + 双槽位名称（`api_blue` / `api_green`）**。应用不绑定宿主机固定端口，由 Nginx 按服务名反代，隔离干净且一眼能看清当前在线槽位。

```mermaid
flowchart TD
    A["执行 rolling_deploy.sh <tag>"] --> B["识别 active 与 standby 槽位"]
    B --> C["拉镜像并启动 standby"]
    C --> D["轮询 /readyz (最多 60s)"]
    D -- "超时失败" --> R["停 standby 并告警退出"]
    D -- "连续 3 次 200" --> E["原子更新 upstream 并 reload"]
    E --> F["冒烟探测公网入口"]
    F -- "失败" --> RB["恢复旧 upstream 并回滚"]
    F -- "成功" --> G["等待 15s 排空旧连接"]
    G --> H["优雅停 active 并落盘状态"]
```

核心在于带确认门：探针或冒烟失败时旧槽尚未停机，几百毫秒就能无损退回。比起“先停再看日志赌一把”，这种流程给研发和运维留出了充足的容错缓冲，就算周末值班同学不小心发了一个启动即报错的坏包，公网用户也几乎无感。

还要留意一个细节：公网冒烟检查最好绕开本地缓存，直接请求一个带版本号标识的轻量接口（例如 `/version` 或带随机参数的只读接口）。这样可以百分百确认新流量确实落到了刚启动的槽位上，而不是被上游网关缓存或旧连接糊弄过去。

如果是前后端分离部署的架构，还要关注静态资源哈希和接口契约的兼容性。新版前端上线后，老页面仍可能在新标签页里停留几十分钟，因此后端接口在新旧两版之间必须保持字段向后兼容，绝不能在单次发版里同时删除旧请求参数和旧响应字段。

### 2.2 摘流与排空的关键秒数

平滑切换最容易翻车的是停止太快。Nginx `reload` 后内核里仍有在途长连接，马上强杀就会出现 `Connection reset by peer`。

| 阶段或参数 | 推荐值 | 作用说明 | 倒挂风险 |
| --- | --- | --- | --- |
| 启动探活超时 | 60 秒 | 等待依赖与缓存预热 | 过短误杀新版本 |
| 摘流排空等待 | 15 秒 | 消化在途请求 | 过短触发重置 |
| 优雅退出上限 | 25 秒 | 停收新连接完成事务 | 过短截断写入 |
| `stop_grace_period` | 35 秒 | 强杀前的宽限时间 | 小于退出上限强杀 |
| `proxy_read_timeout` | 30 秒 | 单次后端读取超时 | 大于排空窗口断流 |

务必守住不等式：**`stop_grace_period` > 优雅退出上限 > 摘流排空等待**。如果这三个数字互相打架，比如把 Nginx 摘流等待设得比容器强杀时间还长，那么流量刚摘完进程就被杀掉，照样会吐出大片断流报错。

对于存在文件上传、报表导出或长轮询推送的接口，排空时间还应根据业务监控里的 P99 响应耗时灵活上调。宁可让发布多花二十秒安静等待，也不要为了追求脚本跑得快而硬掐断客户正在提交的订单或付款请求。

## 三、改造应用支持优雅停机与探针

脚本再稳，如果应用不分存活与就绪，或收到 `SIGTERM` 就暴毙，依然逃不开 502。

### 3.1 就绪探针与存活探针分工

单一 `/health` 端点容易出问题：不查依赖会提前放流量，全查依赖会因下游抖动引发误重启雪崩。应拆成两个轻量端点：

- **`/healthz`**：只看进程事件循环是否活着，不查外部库，挂了才重启。
- **`/readyz`**：校验连接池就绪且**未处于停机排空**；收到 `SIGTERM` 立刻返回 `503`。

生产 `Dockerfile` 须用非 root 用户、**exec 数组格式**启动（防止 shell 吞信号），并内置 `HEALTHCHECK`。

```dockerfile
FROM python:3.12-slim AS builder
WORKDIR /build
COPY requirements.txt .
RUN pip wheel --no-cache-dir --wheel-dir /wheels -r requirements.txt

FROM python:3.12-slim AS runtime
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /app
COPY --from=builder /wheels /wheels
RUN pip install --no-cache-dir /wheels/* && rm -rf /wheels \
    && useradd -m -u 10001 appuser
COPY --chown=appuser:appuser app/ ./app/
USER appuser
EXPOSE 8000
HEALTHCHECK --interval=5s --timeout=2s --retries=3 --start-period=15s \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/healthz')"
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--timeout-graceful-shutdown", "25"]
```

### 3.2 优雅处理停机信号

FastAPI + Uvicorn 配合 `--timeout-graceful-shutdown 25` 会在停机时等协程结束。同时在应用内维护 `draining` 标记，让 `/readyz` 第一毫秒就切换为 `503`。

```python
import asyncio, signal
from fastapi import FastAPI, Response

app = FastAPI()
STATE = {"ready": False, "draining": False}

@app.on_event("startup")
async def on_startup():
    STATE["ready"] = True
    loop = asyncio.get_running_loop()
    loop.add_signal_handler(signal.SIGTERM, lambda: STATE.__setitem__("draining", True))

@app.get("/healthz")
async def healthz():
    return {"status": "alive"}

@app.get("/readyz")
async def readyz(response: Response):
    if not STATE["ready"] or STATE["draining"]:
        response.status_code = 503
        return {"status": "not_ready"}
    return {"status": "ready"}
```

Go 可用 `signal.NotifyContext` 调 `srv.Shutdown(ctx)`；Spring Boot 开启 `server.shutdown=graceful` 即可。无论使用哪种语言，上线前都务必用真实请求做一次压测验证：一边用压测工具以每秒几十次并发打接口，一边执行 `docker stop`，确认所有已发出的请求都正常拿到 200 响应。

另一个容易漏掉的细节是后台协程和消息消费者。除了 Web 服务本身要优雅关闭，如果进程内还顺手跑了 Redis 队列消费或内存批量刷盘任务，也要在收到停机信号后停止拉取新消息，并等当前批次写完再退出，防止出现半截数据或重复消费。

## 四、编写支持双副本并存的编排文件

应用改造完，下一步是重构 Compose 编排与 Nginx 配置，解除固定端口绑定，把流量权交给反代。

### 4.1 去掉固定容器名与宿主机端口

用 YAML 锚点 `&api_common` 复用配置，定义 `api_blue` 和 `api_green` 两个对称槽位，并把 `upstream.conf` 独立挂盘，降低误改主配置的风险。

```yaml
x-api-common: &api_common
  restart: unless-stopped
  stop_grace_period: 35s
  networks: [app_net]
  env_file: [.env.prod]
  logging:
    driver: json-file
    options: { max-size: "50m", max-file: "3" }

services:
  api_blue:
    <<: *api_common
    image: registry.example.com/order-api:${BLUE_TAG:-init}
  api_green:
    <<: *api_common
    image: registry.example.com/order-api:${GREEN_TAG:-init}
  nginx:
    image: nginx:1.27-alpine
    ports: ["80:80", "443:443"]
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/upstream.conf:/etc/nginx/conf.d/upstream.conf:ro
    networks: [app_net]
networks:
  app_net: { driver: bridge }
```

### 4.2 反向代理动态摘流与健康检查

开源 Nginx 配合脚本切前探活，再叠加被动摘流与 `proxy_next_upstream`，稳定性已经很高。

```nginx
upstream order_backend {
    server api_blue:8000 max_fails=2 fail_timeout=5s;
    keepalive 64;
}

server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://order_backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_connect_timeout 2s;
        proxy_read_timeout 30s;
        proxy_next_upstream error timeout http_502 http_503;
        proxy_next_upstream_tries 2;
    }
}
```

开启 `keepalive` 必须配 `proxy_http_version 1.1` 和清空 `Connection` 头，否则长连接不生效。非幂等 POST 默认不会自动重试，可防重复下单。另外，对于支持 WebSocket 或 Server-Sent Events 的实时推送路由，要单独拆出 `location` 块并调大 `proxy_read_timeout`，切忌和普通 API 混用同一套超时参数。

在每次切换流量之前，建议脚本主动执行一次 `nginx -t` 做语法自检，只有返回零时才允许执行 `reload`。这样可以彻底杜绝因环境变量为空或模板渲染异常导致整个反向代理进程拒绝重载、甚至在重启后直接起不来的低级事故。

对于有合规和审计要求的团队，还可以把每次 `upstream.conf` 变更前的旧内容备份一份到 `nginx/history/` 目录，保留最近二十次切换记录。遇到偶发网络异常需要对比排查时，能立刻还原当时生效的准确参数。

## 五、实现一键滚动升级与状态校验脚本

有了双槽编排和独立 `upstream.conf`，百行左右的 Bash 就能实现带锁、探活、原子切流的生产发布器。

### 5.1 滚动发布六步核心状态机

脚本开头用 `flock` 加互斥锁防并发发版踩坏状态，再按读状态、起新槽、探活、切流、排空、停旧槽推进。

```bash
#!/usr/bin/env bash
set -euo pipefail
TAG="${1:?usage: $0 <tag>}"
exec 9>/tmp/deploy.lock && flock -n 9 || exit 1
CF="docker-compose.prod.yml"
ACTIVE=$(jq -r .active_slot deploy-state.json)
[ "$ACTIVE" = "blue" ] && { NEW=green; V=GREEN_TAG; } || { NEW=blue; V=BLUE_TAG; }
export "${V}=${TAG}"
docker compose -f "$CF" pull "api_${NEW}"
docker compose -f "$CF" up -d "api_${NEW}"
OK=0
for i in $(seq 1 30); do
  if docker compose -f "$CF" exec -T "api_${NEW}" \
     curl -sf http://127.0.0.1:8000/readyz >/dev/null; then
    OK=$((OK+1)); [ "$OK" -ge 3 ] && break
  else OK=0; fi; sleep 2
done
[ "$OK" -ge 3 ] || { docker compose -f "$CF" stop "api_${NEW}"; exit 1; }
```

### 5.2 健康探测与平滑重载

切流切忌直接 `>` 覆写 `upstream.conf`，应先写 `.tmp`、`nginx -t` 校验、再 `mv` 原子替换并 `reload`。旧镜像标签保留在 `deploy-state.json` 中便于秒级回滚。

```json
{
  "service": "order-api",
  "active_slot": "green",
  "active_tag": "v2.14.3-9f2a1c",
  "active_since": "2026-12-21T10:15:42+08:00",
  "previous_slot": "blue",
  "previous_tag": "v2.14.2-4b8d0e",
  "drain_seconds": 15,
  "smoke_passed": true
}
```

接入 CI/CD 时，一律传不可变版本或 Commit SHA 标签，严禁使用 `:latest`。很多团队习惯在每次打包时顺手覆盖 `:latest`，表面省事，真到需要回滚时才发现本地缓存和镜像仓库里的旧包早就被新包覆盖了，想退都退不回去。

建议再给脚本加上一条简洁的通知钩子：开始发布、探针通过切流、排空完成以及触发异常回滚这四个关键节点，自动往团队值班群推一条带版本号、耗时与操作人的卡片消息。这样出问题时不用翻 SSH 历史记录，一眼就能对齐时间线。

同时建议把整套发布日志同时输出到终端和独立日志文件（如 `/var/log/deploy/order-api.log`），并加上按月轮转策略。当 CI Runner 因为网络抖动提前断开 SSH 会话时，运维同学登录服务器依然能完整查看发布执行到了哪一步、卡在了哪个探针或容器动作上。

## 六、数据库兼容与自动回滚脚本设计

应用层做到零停机，最怕 DDL 删列导致旧版回滚启动失败。数据库规范必须和回滚脚本一起落地。

### 6.1 遵循先扩后缩的变更纪律

新旧并存期，库表结构必须双向兼容，严格遵循扩展与收缩（Expand-Contract）：

1. **先扩**：新列允许为空或带默认值，严禁直接改名或删旧列。这样旧代码在忽略新列的情况下依然能够正常插入和查询，不会报字段缺失。
2. **回填**：新版本承接全部流量后离线回填历史数据。大表回填务必分批限速执行，每批控制在一千到五千行之间并留出短暂停顿，防止锁表或拖垮主从复制延迟。
3. **后缩**：确认无需回滚后，再发版去读并执行删列。通常建议在扩展版本稳定跑满三到七天后再动收缩脚本，给线上留足充分观察窗口。

### 6.2 秒级回滚触发条件与实现

切流后 5 分钟是黄金观察期，触发下表任一红线立即回滚止损。

| 监控指标 | 观察阈值 | 回滚阈值 | 后续动作 |
| --- | --- | --- | --- |
| 5xx 错误率 | >0.5% 1m | >2% 30s | 留现场日志 |
| P99 延迟 | 1.5 倍 2m | 3 倍 1m | 采火焰图 |
| 重启次数 | 1 次 | ≥2 次 | 锁坏版本 |
| 冒烟用例 | 边缘波动 | 核心失败 | 秒切旧槽 |

因为旧镜像仍在本地，执行 `rollback.sh` 实测 **3～8 秒**即可完成回切。

```bash
#!/usr/bin/env bash
set -euo pipefail
CUR=$(jq -r .active_slot deploy-state.json)
PREV=$(jq -r .previous_slot deploy-state.json)
PTAG=$(jq -r .previous_tag deploy-state.json)
[ "$PREV" = "blue" ] && V=BLUE_TAG || V=GREEN_TAG
export "${V}=${PTAG}"
docker compose -f docker-compose.prod.yml up -d "api_${PREV}"
sleep 4
printf 'upstream order_backend { server api_%s:8000; keepalive 64; }\n' "$PREV" > nginx/upstream.conf.tmp
mv nginx/upstream.conf.tmp nginx/upstream.conf
docker compose -f docker-compose.prod.yml exec -T nginx nginx -s reload
sleep 15
docker compose -f docker-compose.prod.yml stop "api_${CUR}"
```

回滚完毕后记得同步更新 `deploy-state.json`，确保状态文件与线上真实流量一致。否则下一次执行正常发布时，脚本可能会误判当前在线槽位，直接把刚恢复正常的版本覆盖停掉，引发二次事故。

同时建议把被回滚下来的坏版本镜像和容器日志先原地保留至少一天，不要急着执行清理命令。研发同学排查线上故障时，往往最需要的就是那个挂掉瞬间的堆栈日志和环境变量快照，留着现场比事后复现省力得多。

## 七、生产滚动升级的六个高频踩坑

下面这些坑几乎全是生产真金白银换来的教训，提前避开能省下好几个熬夜。

### 7.1 信号吞没与进程僵死问题

若把 `Dockerfile` 的 `CMD` 写成 shell 字符串，PID 1 会变成 `/bin/sh`，吞掉 `SIGTERM` 导致每次卡满超时强杀（退出码 `137`）。容器内跑 `ps -ef` 一眼就能验证。如果镜像入口确实需要先跑一段初始化环境变量的脚本，也必须在脚本末尾加上 `exec "$@"`，把信号处理权和 PID 1 身份交回给真正的业务进程。

### 7.2 长连接与缓存预热冲击

刚过 `/readyz` 就接 100% 流量，冷启动缓存未热常使前 20 秒 P99 飙升。可先发本机预热请求，或用 Nginx 权重 `80/20` 灰度 30 秒再全切。对于依赖 JVM 或复杂依赖注入框架的服务，预热阶段甚至可以按核心高频路由提前跑一遍序列化与连接池握手，实测能把切流毛刺压掉八成以上。

另外要注意数据库连接池总数上限。双副本并存期间，应用连向 MySQL 或 PostgreSQL 的活跃连接数会短暂翻倍。如果单副本配了五十个连接而数据库 `max_connections` 只有一百二，切换瞬间就可能出现抢不到连接的新报错，必须提前按“两倍副本加运维预留”核算连接预算。

异常诊断常用下面四条命令。

```bash
# 查退出码与 OOM 状态（137=强杀，143=正常 SIGTERM）
docker inspect --format '{{.Name}} exit={{.State.ExitCode}} oom={{.State.OOMKilled}}' $(docker compose ps -aq)

# 确认业务进程是 PID 1
docker compose -f docker-compose.prod.yml exec -T api_blue ps -ef

# 查 Nginx 断流日志
docker compose -f docker-compose.prod.yml logs --tail=60 nginx | grep -E "upstream|reset|502"

# 查看生效 upstream
docker compose -f docker-compose.prod.yml exec -T nginx nginx -T | grep -A 4 "upstream order_backend"
```

六个高频坑的症状与根治手段汇总如下。

| 序号 | 高频坑 | 症状 | 根治措施 |
| --- | --- | --- | --- |
| 1 | shell 吞信号 | 停机必报 `137` | 改 exec 数组或加 `tini` |
| 2 | 用 `:latest` | 回滚拉到坏镜像 | 强制不可变 SHA 标签 |
| 3 | 固定容器名 | 启动报端口冲突 | 内网双槽加反代调度 |
| 4 | 非原子覆写 | `reload` 偶发报错 | `.tmp` 校验后 `mv` |
| 5 | 定时任务双开 | 并存期重复执行 | 拆出独立单实例 Worker |
| 6 | 内存余量不足 | 拉新触发 OOM | 压测上限留足余量 |

## 八、平滑发布上线前的检查清单

中小规模团队不用上 K8s 也能做到靠谱的零停机发布，关键是把每一步的确定性锁死。

### 8.1 发布前与切流中核对要点

先确认宿主机剩余内存足够双副本外加 20% 缓冲，磁盘保留近 3 个版本镜像，且上传文件与日志等有状态数据全部外置出容器层。如果发现某个服务还在往容器本地目录写临时报表或用户头像，必须先改造成对象存储或共享挂盘，否则一滚动切换文件就会消失或报错。

同时别忘了核对监控和日志采集的标签区分度。建议在日志格式里打上当前槽位名称（`blue`/`green`）和镜像版本号，这样在切流后的黄金五分钟里，就能在同一张监控图上直观对比新旧版本的错误率与响应延迟走势。

### 8.2 观察期与回滚演练要求

别等真故障才第一次跑 `rollback.sh`。每季度至少在预发或低峰期演练一次，把发现到恢复的耗时压进 **60 秒**。演练时尽量模拟真实高压场景，比如故意发一个启动后 `/readyz` 超时或者返回 500 的测试包，验证自动止损告警和手动回滚两条链路都丝滑可用。

平时还可以配置一条每周定时清理策略，在确保不删除最近三个版本镜像的前提下回收悬空层与旧构建缓存，避免宿主机磁盘被历史镜像悄悄塞满导致新版本拉取失败。

如果团队同时维护了多个单机应用，建议把这套双槽模板、Nginx 配置片段、发布脚本和回滚脚本抽成统一的基础运维仓库。新项目接入时只需替换服务名、镜像前缀和健康检查路径，半小时内就能拥有生产级零停机发布能力，后续升级维护也只需改动一处即可全部受益。

| 阶段 | 检查项 | 验证手段 | 达标标准 |
| --- | --- | --- | --- |
| 准备 | 定时任务解耦 | 查后台启动项 | 双开无重复副作用 |
| 准备 | 内存与磁盘 | `free -m`/`df -h` | 磁盘 <75% 内存够 |
| 镜像 | 信号穿透 | `docker stop` | 退出码 `0` 或 `143` |
| 镜像 | 探针隔离 | 停机时 curl | `/readyz` 立刻 `503` |
| 网关 | 原子挂载 | `nginx -t` | 零报错且开长连接 |
| 脚本 | 互斥锁与标签 | 审脚本逻辑 | 禁 `:latest` 有锁 |
| 数据库 | 扩展收缩 | SQL 评审 | 新旧代码双向兼容 |
| 演练 | 回滚实操 | 模拟回切 | 8 秒恢复且 5xx=0 |

**写在最后：** 双副本滚动升级是成本与稳定性之间极务实的平衡，既不用背负大规模集群的运维负担，也不必每次发版都守着凌晨窗口提心吊胆。把探针、优雅停机、原子切流、数据库扩展收缩和演练回滚这五块拼图凑齐，中小规模生产同样能做到白天随时安心上线。这周就可以先给应用补上 `/readyz` 和优雅停机，再拆出 `upstream.conf` 跑通双槽切换，亲眼看着发版曲线平平淡淡零毛刺，那种踏实感比什么都值。
