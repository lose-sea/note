# Docker 探针与启动依赖实战：避免容器假活与雪崩重启

> 去年一次发版后，监控大盘显示所有容器都是绿色的 `Up 3 hours`，但网关却连续 18 分钟疯狂返回 `502 Bad Gateway`。
> 进容器一查，Python 主进程还在，可数据库连接池早在启动时就卡死在死锁里，外部流量源源不断被转发到这台「活死人」节点上。
> 直到我们补齐了分层健康探针、精准的 `depends_on` 条件与重启退避策略，类似假活与连锁雪崩才真正从告警群里消失。

这篇文章结合我们在微服务 Compose 编排和单机 Docker 生产部署中的实战经验，带你把健康检查、`depends_on` 启动顺序、优雅停机和防雪崩参数一次性配透。

文中每一段 Dockerfile、Compose 配置、探针代码与排查命令都经过生产验证，可以直接复制到你的项目模板里。

## 一、容器显示Up为何业务仍超时

很多同学把 `docker ps` 里的 `Up` 状态当成服务可用，实际上它只说明了一件事：**容器的 PID 1 主进程还没有退出**。

只要主进程没崩溃，哪怕线程全部死锁、内存快要 OOM、或者磁盘写满报错，Docker 守护进程依然会老老实实显示绿色 `Up`。

### 1.1 凌晨五点的假活故障现场

那次事故发生在周五凌晨的定时滚动发布期间，新容器启动后耗时 2 秒就进入了 `Up` 状态，负载均衡器立刻切了 30% 流量进来。

不幸的是，该版本启动时会同步预热一份 Redis 字典，当时主库刚做完 failover，连接读超时没有设置上限，直接把所有工作线程挂死。

由于没有配置 `HEALTHCHECK`，容器状态始终是「正常运行」，既不会自动摘流，也不会触发重启恢复，只能靠值班同事爬起来手动 `docker restart`。

### 1.2 进程存活不等于服务就绪

在生产容器里，「能接流量」至少要同时满足三层条件：进程没死、内部端口可通、核心依赖可用且请求能正常响应。

把这三件事混为一谈，要么会导致**假活**（进程活着但业务挂了），要么会导致**误杀**（依赖短暂抖动就把好好的容器重启掉）。

| 探测层级 | 常见实现方式 | 能发现的故障类型 | 发现不了的故障 | 适合挂载的角色 |
| --- | --- | --- | --- | --- |
| PID 1 进程存活 | 默认 `docker ps` Up | 进程崩溃、OOMKilled | 死锁、端口未听、依赖断开 | 仅作为最低兜底 |
| TCP 端口探测 | `nc -z` / `socket.connect` | 进程挂起未绑定端口 | 应用线程卡死、返回 500 | Redis、RabbitMQ 等中间件 |
| HTTP `/livez` | 轻量进程内自检接口 | 事件循环卡死、进程假死 | 下游 DB 断开、配置未加载 | 决定容器是否需要重启 |
| HTTP `/readyz` | 带短超时的关键依赖检查 | DB 断链、预热未完、磁盘满 | 慢 SQL 引发的局部超时 | 决定是否放流量/触发依赖启动 |

理解清楚这张表的分工非常重要：**`HEALTHCHECK` 里如果无脑塞入过重的外部依赖检查，很容易在数据库抖动时引发全集群同时重启的灾难**。

正确的工程直觉是：单机 Compose 场景下用 `readyz` 配合 `depends_on` 控制启动门槛，但在容器运行时层一定要给依赖检查加上严格超时和合理重试次数。

## 二、健康检查核心参数与状态机

Docker 从引擎早期就内置了 `HEALTHCHECK` 指令，支持在 `Dockerfile` 里定义默认值，也可以在 `docker-compose.yml` 里按环境覆盖。

但真正用好它，得先看懂状态机怎么流转，以及那五个时间参数之间怎么相互制约。

### 2.1 探针状态流转与字段含义

容器启动后，健康状态不会立刻变成 `healthy` 或 `unhealthy`，而是会经历一段受 `start_period` 保护的初始化阶段。

```mermaid
stateDiagram-v2
    [*] --> starting : 容器启动
    starting --> healthy : 任意一次探针返回 0
    starting --> starting : 探针返回 1（保护期内不计入 retries）
    starting --> unhealthy : 保护期结束且连续失败达到 retries
    healthy --> healthy : 探针返回 0
    healthy --> unhealthy : 连续失败达到 retries
    unhealthy --> healthy : 某次探针重新返回 0
```

状态机里有两条很容易被误解的规则：

- 在 `starting` 保护期内，**只要有一次探测返回 `0`，容器会立刻切为 `healthy`**，不需要等满 `start_period`。
- 保护期内探针失败**不会累计进 `retries` 计数**，只有保护期结束后的连续失败才会把状态推向 `unhealthy`。

此外，探针命令退出码只有三个合法值：`0` 代表健康，`1` 代表不健康，`2` 为保留值切勿使用。

### 2.2 五个核心参数与取值建议

如果五个参数都用默认值（30s 间隔、30s 超时、0s 启动保护、3 次重试），一次真故障要等 **90 秒** 才被标记，冷启动慢的 Java 服务又会在刚启动时直接标红。

下面这张表给出我们在生产环境长期验证过的四类容器基准取值，你可以直接照着微调。

| 服务类型 | `interval` | `timeout` | `start_period` | `start_interval` | `retries` | 最快故障检出耗时 |
| --- | --- | --- | --- | --- | --- | --- |
| 数据库（MySQL / PG） | 10s | 5s | 40s | 2s | 5 | 约 50s |
| 缓存与队列（Redis） | 5s | 3s | 15s | 1s | 3 | 约 15s |
| 轻量 API（Go / FastAPI） | 10s | 3s | 20s | 2s | 3 | 约 30s |
| 重型 JVM / 模型推理 | 15s | 5s | 90s | 3s | 3 | 约 45s |

注意 Docker Engine 25+ 和 Compose v2.21+ 新增的 **`start_interval`** 参数非常香：它允许容器在启动保护期内高频探测（比如每 2 秒一次），一旦服务就绪立刻放行，正常运行时再降回 10～15 秒低频探测。

另外务必遵守一条数学约束：**`timeout` 必须严格小于 `interval`**，否则上一次探针还没超时，下一次探针已经排队启动，慢慢会把容器 CPU 和进程数拖垮。

## 三、分场景设计轻量探针接口

探针跑在高频定时器上，如果一个节点挂了 30 个容器、每个容器 5 秒拉起一次笨重进程，光探针本身就能吃掉一整个 CPU 核。

因此探针的设计原则只有四个字：**又快又轻**。

### 3.1 存活与就绪探测职责拆分

在 Web 服务里，建议从第一天就把 `/livez` 和 `/readyz` 两个端点拆开，并严格控制各自的工作量。

`/livez` 只校验主事件循环能响应、核心内存队列没卡死，绝对不碰数据库和外部 HTTP；`/readyz` 则用 **1.5 秒以内的硬超时**去探测强依赖。

```python
import time
import asyncio
from fastapi import FastAPI, Response

app = FastAPI()
BOOT_DONE = False

@app.get("/livez")
async def livez():
    # 只验证事件循环存活，零外部 I/O
    return {"status": "alive", "ts": int(time.time())}

@app.get("/readyz")
async def readyz(response: Response):
    if not BOOT_DONE:
        response.status_code = 503
        return {"status": "warming_up"}
    try:
        # 严格限制 1.5s，避免探针堆积打满工作线程
        await asyncio.wait_for(check_db_and_redis(), timeout=1.5)
        return {"status": "ready"}
    except Exception as exc:
        response.status_code = 503
        return {"status": "not_ready", "reason": type(exc).__name__}
```

这里有个细节我很推荐：**把探针的失败原因只返回异常类名（如 `TimeoutError`），不要把数据库连接串或内部报错堆栈直接暴露给 HTTP 响应体**。

同时，在反向代理（Nginx / Traefik）里要禁止公网直接访问 `/livez` 和 `/readyz`，防止恶意扫描器借探针高频压打数据库。

### 3.2 无curl镜像的轻量探针

切换到 `alpine`、`slim` 或 `distroless` 安全精简镜像后，很多人习惯性写的 `curl -f http://localhost:8000/readyz` 会直接报 `exec: curl: not found`。

千万别为了一个健康检查特意 `apt-get install curl`——那不仅白白增加 20～40 MB 镜像体积，还会多引入一堆 CVE 漏洞面。

下面这个多阶段 Dockerfile 直接用 Python 标准库 `urllib.request` 完成探针请求，零额外依赖且启动足够快。

```dockerfile
FROM python:3.12-slim AS runtime
WORKDIR /app
COPY --from=builder /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH" PYTHONDONTWRITEBYTECODE=1
COPY app/ ./app/

# 使用标准库代替 curl，注意 -c 脚本必须设置 timeout
HEALTHCHECK --interval=10s --timeout=3s --start-period=20s --retries=3 \
  CMD python -c "import urllib.request,sys; \
r=urllib.request.urlopen('http://127.0.0.1:8000/readyz',timeout=2); \
sys.exit(0 if r.status==200 else 1)"

EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

如果用的是 `127.0.0.1` 而不是 `localhost`，还能顺手避开容器内 IPv6 解析优先导致连接被拒的经典小坑（部分精简镜像只监听 `0.0.0.0` 而 `localhost` 解析到了 `::1`）。

对于 Go、Rust 或 `scratch` 这类连解释器都没有的镜像，可以在同一个二进制里增加一个子命令（如 `/app healthcheck`），既零依赖又只要 2 ms 启动时间。

### 3.3 数据库与中间件探针写法

数据库类容器别用「端口连上了就算好」，因为 MySQL 和 PostgreSQL 在首次执行初始化 SQL 或崩溃恢复时，可能已经监听临时端口但还没开放业务查询。

下面这条 PostgreSQL 和 MySQL 的检查方式，既轻量又能真正验证 SQL 引擎可受理请求。

```sql
-- PostgreSQL: 配合 pg_isready -U app -d prod 使用
-- MySQL: 配合 mysqladmin ping 之外的轻量只读探测
SELECT 1;

-- 若需确认主库未被误设为只读，可额外检查 read_only 标记
SELECT @@read_only AS ro, @@super_read_only AS sro;
```

要注意的是：**不要把连接数查询或 `COUNT(*)` 统计放进 `SELECT 1` 探针里**。

如果业务表已经有几千万行，哪怕加了 `LIMIT` 有时也可能因为锁等待卡住探针；探测只负责回答「引擎能不能响应查询」，性能瓶颈应该交给监控采集器独立上报。

## 四、启动依赖编排与优雅等待

很多刚写 Docker Compose 的同学以为写了 `depends_on: [db, redis]`，后端就会等数据库彻底可用后再启动。

事实上，**不带 `condition` 的 `depends_on` 只保证「启动指令先发给数据库容器」**，一秒钟之后它就会拉起应用容器，那时数据库可能连表空间都还没初始化完。

### 4.1 依赖链启动顺序与条件

在现代 Docker Compose v2 规范里，必须用长语法配合 `condition: service_healthy` 或 `condition: service_completed_successfully` 才能拿到真正的启动栅栏。

```yaml
services:
  postgres:
    image: postgres:16-alpine
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d prod"]
      interval: 5s
      timeout: 3s
      retries: 5
      start_period: 30s
      start_interval: 2s

  migrate:
    image: my-api:2.4
    command: ["alembic", "upgrade", "head"]
    depends_on:
      postgres:
        condition: service_healthy

  api:
    image: my-api:2.4
    depends_on:
      postgres:
        condition: service_healthy
      migrate:
        condition: service_completed_successfully
    stop_grace_period: 25s
    restart: unless-stopped
```

这套依赖链把「数据库就绪 → 一次性迁移任务成功退出 → API 启动」串成了严格有序的流水线，彻底告别了每次 `docker compose up` 第一遍必报错的尴尬。

Compose 里三种 `condition` 的差别也值得列张表记住，避免用混：

| `depends_on` 条件 | 等待目标达到的状态 | 典型适用目标容器 | 失败/超时时的表现 |
| --- | --- | --- | --- |
| `service_started`（默认） | 仅启动容器进程 | 无状态代理或并行辅服务 | 不等服务可用，极易报错 |
| `service_healthy` | 探针连续通过进入 `healthy` | 数据库、Redis、消息队列 | 目标长期 `unhealthy` 时阻塞依赖方 |
| `service_completed_successfully` | 容器正常退出且退出码为 `0` | DB 迁移、初始化灌数任务 | 迁移非 0 退出时立即中止下游启动 |

### 4.2 应用内重试与退避策略

哪怕你在 Compose 里把 `service_healthy` 配得滴水不漏，应用代码本身也**不能假设启动时依赖永远 100% 可达**。

因为网络闪断、宿主机重启并发抢 I/O、或者 K8s 环境下的调度乱序随时可能发生，如果应用连一次失败就直接 panic，整个栈就会陷入无限重启。

工程上最稳的做法是：**编排层用 `depends_on` 消除大概率竞态，应用层再用带抖动的指数退避（如 0.5s → 1s → 2s → 4s → 8s，封顶 10s）兜底建连**。

同时给启动建连加一个总上限（例如 60 秒），超过上限才主动 `exit(1)` 暴露真实配置错误（如密码写错），避免容器悄无声息死循环。

### 4.3 依赖故障时的熔断与降级

对于非强依赖（例如推荐引擎、非关键审计上报），启动检查和 `/readyz` **绝对不能把它们列为硬门槛**。

我们之前有个报表服务，在 `/readyz` 里顺手查了一把邮件通知服务的状态；结果某天通知服务发版停机 3 分钟，报表服务的探针全线变红，跟着一起被网关摘了个干净。

切记一条边界：**只有当「缺失该依赖就完全无法提供核心功能」时，才允许它决定 `readyz` 的 200/503**；非核心依赖一律走局部熔断与降级响应。

## 五、避免雪崩重启与优雅停机

健康检查配好之后，最容易引发的新问题是「误杀与雪崩重启」：数据库 CPU 稍微飙高 10 秒，所有业务容器探针同时超时并触发重启，重启瞬间的建连风暴又把数据库彻底打趴。

要堵死这个正反馈循环，必须在重启策略、停机宽限期和上游代理三处同时设好缓冲带。

### 5.1 重启策略与退避上限设置

Docker 原生的 `restart: always` 是把双刃剑——如果某个容器因为环境变量填错导致 1 秒退出，它会永不放弃地反复拉起，直到把宿主机磁盘日志写爆。

在单机 Compose 里优先推荐 `restart: unless-stopped` 或 `on-failure:5`；如果你开启了 Swarm / K8s 或外部编排器，还要关注退避窗口与最大重启次数。

在我们的经验里，与其让容器自己每秒狂重启，不如把 `HEALTHCHECK` 的 `retries` 设为 `3`～`5`、`interval` 拉到 `10s`，并让监控系统在检测到连续 `unhealthy` 时先触发摘流和告警，把自动重启留给真正确定卡死的场景。

### 5.2 停止信号与宽限期协同

发版重启时，很多用户会偶发看到 1% 左右的 `502` 或连接重置，根源通常是「应用没处理 `SIGTERM`」或者「网关摘流慢了一拍」。

下面的时间轴对比了「粗暴停机」和「优雅停机」两种顺序下的请求走向：

```text
[错误停机序列 - 必然出现 502]
T+0s  docker stop 发送 SIGTERM (PID 1 是 shell 脚本未转发信号)
T+0s  容器仍被 Nginx 当成健康节点，继续打入新请求
T+10s 等待超时，Docker 发送 SIGKILL 强杀进程，在途请求全部断开

[优雅停机序列 - 零 502 切换]
T+0s  收到 SIGTERM（exec 启动保证 PID 1 为应用进程）
T+0s  内部标记 /readyz 返回 503，停止接收新连接
T+2s  上游代理完成摘流，新流量切到其他健康节点
T+8s  在途 HTTP 请求与 DB 事务全部收尾提交
T+9s  主动关闭连接池，进程以退出码 0 正常结束
```

注意图中最关键的一行细节：**Dockerfile 的 `CMD` 必须用 JSON Exec 数组形式（`CMD ["uvicorn", ...]`）**。

如果偷懒写成 Shell 字符串形式（`CMD uvicorn ...`），PID 1 会变成 `/bin/sh -c`，它默认不会把 `SIGTERM` 转发给子进程，导致你不管把 `stop_grace_period` 调到 30 秒还是 60 秒，每次停机都是硬等满超时然后被 `SIGKILL` 劈死。

### 5.3 反向代理与探针节奏对齐

当上游有 Nginx 转发流量时，最好让 Nginx 的被动失败剔除参数与容器的 `stop_grace_period` 互相配合，避免摘流后仍往将死节点灌流量。

```nginx
upstream api_backend {
    server 10.0.1.11:8000 max_fails=2 fail_timeout=10s;
    server 10.0.1.12:8000 max_fails=2 fail_timeout=10s;
    keepalive 64;
}

server {
    location /api/ {
        proxy_pass http://api_backend;
        proxy_next_upstream error timeout http_502 http_503;
        proxy_next_upstream_tries 2;
        proxy_connect_timeout 2s;
        proxy_read_timeout 15s;
    }
}
```

配置了 `proxy_next_upstream http_503` 后，只要旧容器一进入优雅停机并让 `/readyz` 返回 `503`（或者拒绝新连接），Nginx 就能在毫秒级把该请求重试到另一台健康节点，用户在前端几乎毫无感知。

## 六、真实故障复盘与探测开销

纸上谈兵很容易把参数调得过于激进，觉得「1 秒探测一次岂不是发现故障最快？」，但生产环境往往会用一次 CPU 飙升教你做人。

下面还原一次探针反噬下游的复盘，并附上排查健康检查最顺手的命令和日志结构。

### 6.1 探针打爆下游的雪崩复盘

去年我们接手过一套 24 容器部署的订单集群，原维护者把每个容器的 `HEALTHCHECK` 间隔设成了 `2s`，且 `/readyz` 接口每次都会向 MySQL 查一条带 `JOIN` 的租户状态表，同时往 Redis 执行一次 `INFO`。

平时业务闲时安然无恙；到了大促零点前，24 个容器每秒额外制造出 12 次慢查询，一旦主库 I/O 抖动超过 3 秒，24 个容器的探针全部失败并同时标红。

更致命的是，外部看门狗脚本收到 `unhealthy` 后集体触发重启，24 个服务在同一秒重新初始化连接池，彻底把主库打到连接数打满，恢复整整花了 14 分钟。

整改方案非常简单粗暴：把 `interval` 拉回 `10s`，将 `/readyz` 换成只查连接池 `SELECT 1` 并带 1.5s 硬超时，同时把「看门狗自动重启」改成「至少连续 2 分钟 unhealthy 且全集群健康节点 ≥ 50% 才允许滚动重启」。

### 6.2 诊断健康状态与日志输出

当某个容器卡在 `starting` 或反复变成 `unhealthy` 时，光看 `docker ps` 是看不到原因的，必须用 `docker inspect` 把最近 5 次探针的真实输出掏出来。

```bash
# 查看所有异常容器的当前健康状态
docker ps --filter "health=unhealthy" --format "table {{.Names}}\t{{.Status}}"

# 提取某个容器最近 5 次探针退出码、起止时间与 stderr 输出
docker inspect --format '{{json .State.Health}}' my-api | python3 -m json.tool

# 实时监听容器健康状态跳变事件（排查闪断神器）
docker events --filter "type=container" --filter "event=health_status"
```

在排查连接超时还是 DNS 解析失败时，`docker inspect` 返回的 JSON 里 `Output` 字段往往一针见血（比如下面这种标准输出就能一眼看出是 `127.0.0.1` 拒连还是返回了 `503`）。

```json
{
  "Status": "unhealthy",
  "FailingStreak": 4,
  "Log": [
    {
      "Start": "2026-12-25T09:12:10.118Z",
      "End": "2026-12-25T09:12:12.142Z",
      "ExitCode": 1,
      "Output": "urllib.error.HTTPError: HTTP Error 503: Service Unavailable\n"
    }
  ]
}
```

如果 `Output` 里出现 `context deadline exceeded`，说明探针脚本执行时长撞上了 `timeout` 上限；如果 `ExitCode` 是 `127`，多半是精简镜像里找不到 `curl` 或脚本没有可执行权限。

### 6.3 超时抖动与资源开销基线

我们在 8 核 16G 的压测宿主机上对 20 个 FastAPI 容器做了不同探测方式的开销对比，结果很直观：

- 使用 `curl`（若镜像预装）：单次拉起约 `8 ms`，20 容器 `interval=10s` 下宿主机总 CPU 占用不到 `0.4%`。
- 使用 Python 标准库 `urllib`：单次拉起约 `55 ms`，20 容器 `interval=10s` 下总 CPU 占用约 `1.8%`；但如果把 `interval` 压缩到 `1s`，CPU 瞬间涨到 **`17%`**。
- 使用原生 Go 子命令探针：单次拉起约 `3 ms`，即使 50 个容器高频探测也几乎看不出波动。

因此记住一条实用基线：**解释型语言（Python/Node）探针的 `interval` 不要低于 `10s`**，如果确实需要秒级探测，要么用静态二进制工具，要么把高频探测交给轻量级反向代理去发 HTTP 复用长连接。

## 七、上线前必须避开的六个高频坑

下面六个坑我们在代码评审和故障复盘中遇到过不止一次，上线前对照逐条核查能省掉大半夜的救火时间。

### 7.1 六个高频坑速查对照表

| 编号 | 高频坑现象 | 根本原因 | 可执行修复方案 |
| --- | --- | --- | --- |
| 1 | `depends_on` 写了但应用启动仍报连不上 DB | 使用了短语法，等价于只等待 `service_started` | 改用长语法并显式指定 `condition: service_healthy` |
| 2 | 精简镜像容器永远 `unhealthy` 且退出码 127 | `alpine`/`slim` 镜像内没有预装 `curl` 或 `wget` | 改用运行时自带标准库（如 Python `urllib`）或静态二进制子命令 |
| 3 | 数据库短暂抖动引发所有应用同时重启 | 探针把重查询和外部非核心依赖全塞进了 `HEALTHCHECK` | 拆分 `/livez` 与 `/readyz`，依赖探测加 `≤1.5s` 硬超时并排除弱依赖 |
| 4 | 每次发版 `docker stop` 都硬卡 10 秒并出现 502 | Dockerfile 用了 Shell 形式 `CMD`，PID 1 未转发 `SIGTERM` | 统一改用 Exec JSON 数组 `CMD [...]`，并配 `stop_grace_period` |
| 5 | 探针请求打向 `localhost` 偶发 Connection Refused | 精简镜像将 `localhost` 解析为 IPv6 `::1`，服务只听 IPv4 | 探针 URL 固定使用 `127.0.0.1` 或确认服务同时绑定双栈地址 |
| 6 | 容器启动刚到一半就被判红甚至拉起死循环 | `start_period` 设成 0 或小于真实冷启动耗时 | 根据压测冷启动时间 × 1.5 设置 `start_period`，并配 `start_interval` |

## 八、容器探针上线前检查清单

发版前花三分钟对照这份清单核对一遍，确保你的容器不会假活、不会乱序启动，也不会在故障抖动时把自己折腾进雪崩。

### 8.1 核心上线检查项清单

- **接口职责分离**：服务已拆出 `/livez`（零外部 I/O）和 `/readyz`（关键依赖探测带 `≤1.5s` 硬超时），且非核心弱依赖不会拖垮就绪状态。
- **探针工具合规**：`HEALTHCHECK` 未假设镜像内置 `curl`/`wget`，地址统一用 `127.0.0.1`，且退出码严格限定在 `0` 或 `1`。
- **时间参数匹配**：已满足 `timeout < interval`，`start_period` 覆盖冷启动耗时 1.5 倍，并按需启用 `start_interval` 加速首次放行。
- **依赖编排准确**：Compose 文件中所有有状态依赖均使用 `condition: service_healthy`，一次性迁移任务使用 `service_completed_successfully`。
- **应用退避兜底**：服务启动建连内置指数退避重试与最大超时退出，避免网络闪断导致容器秒挂重启。
- **优雅停机闭环**：Dockerfile 使用 Exec 数组 `CMD [...]` 确保进程成为 PID 1，正确捕获 `SIGTERM` 切 `readyz=503`，`stop_grace_period` 大于最长请求耗时。
- **防雪崩护栏**：`restart` 策略未盲目用死循环；外部自愈脚本设置「全集群健康比例阈值」防止误判团灭。
- **安全与观测**：反向代理已屏蔽公网直连 `/livez`、`/readyz`，监控已订阅 `health_status` 异常跳变并知晓 `docker inspect` 排查路径。

把这套探针与启动依赖模板沉淀进团队的基础镜像和 Compose 脚手架之后，你会明显感觉发版变得安静多了：真正该起来的容器按序稳稳启动，真正卡死的节点安静摘流告警，再也不用靠半夜手动 `restart` 救火。
