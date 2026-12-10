# Docker Compose 健康检查与依赖顺序实战

> 上周给 staging 升级，`docker compose up -d` 返回 0，`compose ps` 里六个容器齐刷刷 Up，网关却稳定 502 了四十分钟。根因不是镜像也不是网络，是我把 `depends_on` 当成了「等数据库能连上」。它从来不是，而且这件事我在三个团队里都见过。

## 一、depends_on 不保证就绪

先把结论摆出来：短语法的 `depends_on` 只做两件事，一是参与创建顺序，二是决定 `up` 时的启动先后。它不等端口 listening，不等迁移脚本跑完，更不等业务进程能接住第一个请求。

### 1.1 容器 Up 的三层含义

我习惯把「起来了」拆成三层，每层观察的对象完全不同，混在一起就会误判。

- 容器层：PID 1 还活着，状态 `Up`，这是 Docker 唯一保证的事。
- 网络层：端口已经 bind 上去，`pg_isready`、`nc -z` 能连，此时才开始有可能接受连接。
- 业务层：连接池建好、配置加载完、依赖的下游探测过一轮，`/readyz` 返回 200。

| 观察点 | 命令示例 | 能说明什么 |
| --- | --- | --- |
| 容器状态 | `docker compose ps` | 只说明 PID 1 存活 |
| 端口监听 | `ss -lntp` | 说明进程完成 bind |
| 业务就绪 | `curl -f :8000/readyz` | 最接近真实可用 |

大部分事故发生在第二层到第三层之间。Postgres 的 entrypoint 会先起一个只监听 unix socket 的临时实例跑 init 脚本，那时容器 Up，端口还没对外，业务去连就是 refused。

顺带说清一个常被误读的信号：`compose ps` 里的 `Up 2 minutes` 是容器创建时长，不是服务可用时长。容器被重启后这个数会归零，所以它连「稳定运行了多久」都不能回答，更别说「能不能连」。

这三个层次我一般会写进值班手册，因为不同层次对应的处理人不同：容器层看配置和镜像，网络层看端口与防火墙，业务层才轮到看代码和下游。

### 1.2 我的排查顺序

出问题时我不再盯 `ps`，而是按固定顺序问三个问题：进程活没活、端口听没听、业务答没答。

```yaml
services:
  api:
    image: registry.local/app:1.9.3
    depends_on:
      - db
      - cache
  db:
    image: postgres:16.2
  cache:
    image: redis:7.2-alpine
```

上面这份 compose 看起来挺合理，实际只解决了「先建 db 再建 api」。`up -d` 一秒返回，api 却在 0.3 秒时连库失败，然后被自己的重试逻辑反复打日志。

```bash
# 只能看到「起来了」，看不到「能不能用」
docker compose up -d
docker compose ps --format 'table {{.Name}}\t{{.Status}}'

# 真正想知道的：端口有没有 listening
docker compose exec -T db pg_isready -h 127.0.0.1 -p 5432
# 返回 0 才算这个进程开始接受 TCP 连接
```

注意这里我特意加了 `-h 127.0.0.1`。不带主机名时 `pg_isready` 走的是 unix socket，初始化阶段的临时实例也会答「ready」，于是你以为它好了，其实对外端口还没开。

## 二、健康检查参数与重试细节

`healthcheck` 是让编排层「看见」第二、三层的手段，但它不会自动解决顺序问题。参数配错，等于给系统加了一个会误报的传感器。

### 2.1 四个参数决定等待时长

我的默认值是基于 30 多套环境的经验，不是拍脑袋：单次探测要快，宽限期要够。

| 参数 | 默认值 | 我的取值 | 作用 |
| --- | --- | --- | --- |
| `test` | 无 | `CMD-SHELL` 或 `CMD` | 真正执行的探测命令 |
| `interval` | 30s | 10s～15s | 两次探测的间隔 |
| `timeout` | 30s | 3s～5s | 单次探测超时 |
| `retries` | 3 | 4～6 | 连续失败几次判 unhealthy |
| `start_period` | 0s | 20s～60s | 启动宽限，期内失败不计入 retries |

`start_period` 是最容易被忽略的一项。没有它，容器刚起的前三秒网络还没通，三次探测失败直接标成 unhealthy，然后编排层判定启动失败——业务根本没机会热起来。

`test` 也有两种写法，语义差别不小。`CMD-SHELL` 把命令交给 `/bin/sh -c`，能写管道和 `&&`，代价是多一层 shell；`CMD` 直接 exec，不依赖 shell，镜像里连 `/bin/sh` 都裁掉时只能这么写。我调试期用前者，压测后用后者。

```yaml
services:
  db:
    image: postgres:16.2
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -h 127.0.0.1 -U app -d app"]
      interval: 10s      # 两次探测的间隔
      timeout: 3s        # 单次探测超时
      retries: 5         # 连续失败几次判 unhealthy
      start_period: 30s  # 启动宽限，期内失败不计入 retries
```

### 2.2 重试次数怎么算

最坏等待时长≈`start_period + retries × interval + 若干次 timeout`。按上表算，30 + 5×10 + 15 = 95 秒左右。

所以我给下游服务设的「依赖方最长等待」必须大于这个数，否则编排层还在等 healthy，上游已经超时退出。这个数我会写进 `--wait-timeout`，保持两处一致。

健康状态只有三种：`starting`、`healthy`、`unhealthy`。`starting` 期间探测失败是正常的，`docker compose ps` 显示 `health: starting`，别急着判死。

还有一点容易想歪：探测是容器内的守护进程按 `interval` 自己轮询的，不是编排层从外部去敲容器。所以容器网络彻底断了、外部根本连不上时，探针照样可能报 healthy，因为它探的是本机回环地址。

这两个特性叠加，就解释了一个经典困惑：服务在 `ps` 里 healthy，网关却全量 502。健康检查证明的是「容器自己能看见自己」，不是「别人能看见它」。

```mermaid
stateDiagram-v2
    [*] --> starting: 容器创建
    starting --> healthy: 探测成功
    starting --> unhealthy: 宽限期后失败 retries 次
    healthy --> unhealthy: 连续失败 retries 次
    unhealthy --> healthy: 探测恢复
    unhealthy --> [*]: 编排层判启动失败
```

### 2.3 探针不该做的事

我审过不少探针，问题集中在三处，都能用一句话概括「探针太重」。

- 探针里 `curl` 外部地址：下游抖动直接让你自己 unhealthy，故障横向传染。
- 探针里跑重查询：`select count(*) from big_table` 每 10 秒一次，DB 先被探针打死。
- 探针只判断进程：`mysqladmin ping` 在 init 阶段就返回 0，等于什么都没测。

探针应该只回答一个问题：本机能接业务请求了吗。做不到就退一步，用轻量的端口探测，别把它写成监控系统。

## 三、用 condition 表达真实依赖

Compose v2 把 `depends_on` 的长语法和 `condition` 又接了回来。这是我唯一推荐表达「启动顺序」的写法。

### 3.1 三个条件的语义

| condition | 等待什么 | 适合谁 |
| --- | --- | --- |
| `service_started` | 容器已创建 | 弱依赖、可降级组件 |
| `service_healthy` | 探测变 healthy | 数据库、消息队列 |
| `service_completed_successfully` | 退出码为 0 | 迁移、建表、数据种子 |

`service_healthy` 的前提是依赖方真的定义了 `healthcheck`。没写就引用它，`up` 会直接报错拒绝启动——这个行为很好，比静默放过安全得多。

`service_completed_successfully` 需要较新的 v2 版本，我这边 2.20 以上都稳定可用。老版本会报未知条件，升级前先在 CI 里跑一遍 `docker compose config` 验证。

这里还有个坑要提前躲开：一次性迁移服务如果带着 `restart: always`，退出码 0 之后会被反复拉起，迁移就跑了 N 遍。给它单独写 `restart: "no"`，让它只活一次。

### 3.2 迁移任务单独成服务

把迁移做成一次性服务，让 api 等它退出，是我目前最满意的一种编排，顺序变成了显式的三段。

```yaml
services:
  migrate:
    image: registry.local/app:1.9.3
    command: ["python", "-m", "app.migrate"]
    depends_on:
      db:
        condition: service_healthy
  api:
    image: registry.local/app:1.9.3
    depends_on:
      db:
        condition: service_healthy
      migrate:
        condition: service_completed_successfully
```

好处是迁移失败会以非 0 退出码阻断整个启动，而不是让 api 拿着旧表结构跑起来。代价是 `migrate` 每次都会跑，所以脚本本身必须幂等。

我用的做法是在迁移脚本里先抢一把数据库咨询锁（`pg_try_advisory_lock`），抢到才执行，没抢到就直接退出 0。这样多副本同时起来也不会互相打脸，而且 DDL 串行执行，不会出现半迁移状态。

实测这条改动把一个偶发的「表存在但缺列」故障彻底消掉了，代价只是迁移多花 200 毫秒等锁。

### 3.3 别把依赖写成链

有人图省事，让 api 依赖 web 依赖 db 依赖 cache，把启动顺序串成一条长链。这条链上任何一环慢，整体就是串行等待。

我的原则是最多两层：基础组件一层，业务服务一层，迁移作为旁挂的一次性节点。再深的依赖说明架构该拆了。

## 四、应用侧就绪探针怎么写

编排层只能看见容器，看不见你的连接池。真正的就绪信号必须由应用自己给出，这是我在所有项目里都坚持的一条。

### 4.1 就绪与存活探针分工

两个端点语义完全不同，混用会带来非常诡异的重启风暴。

- `livez`：进程是否卡死。只在死锁、事件循环阻塞时返回失败，失败应该被杀掉重启。
- `readyz`：现在能不能接流量。依赖未就绪、正在优雅退出时返回失败，但进程是健康的。

我见过把 `readyz` 挂到 k8s liveness 上的配置，数据库抖一下，整个 Pod 被反复重启，恢复时间被拉长十倍。这个错在 Compose 里同样存在，只是表现形式变成容器不断重建。

反过来的错同样常见：只把 `livez` 挂到就绪判断上，进程活着但连接池已满时依然返回 200，流量继续灌进来，排队越来越长，最后是超时而不是报错。两个端点各司其职，别为了少写一行配置就合并。

### 4.2 一个最小可用实现

就绪探针要做的只有一件事：真的打一次下游，验一次配置。

```python
from fastapi import FastAPI, Response
import asyncpg, os

app = FastAPI()
state = {"ready": False, "pool": None}

@app.on_event("startup")
async def warm_up():
    pool = await asyncpg.create_pool(os.environ["DATABASE_URL"])
    await pool.fetchval("select 1")      # 真的打一次库，别只 ping
    state["pool"], state["ready"] = pool, True

@app.get("/readyz")
async def readyz():
    if not state["ready"]:
        return Response(status_code=503)
    return {"ok": True}
```

几个细节值得说清。`select 1` 而不是 `ping`，因为连接池里的连接可能已经半死。`readyz` 不查下游，是因为它每 15 秒被调用一次，查下游等于给 DB 加固定负载；就绪状态在 startup 里定一次就够。

如果下游必须持续可用才敢接流量，那就在 `readyz` 里加一个 200ms 超时的轻量检查，并且确保它失败时直接返回 503，而不是抛异常。

还有一个容易被漏掉的时机：优雅停机。收到 SIGTERM 之后第一件事应该是把就绪标志置为 false，再等负载均衡摘流量，最后才关连接池。顺序反了，就会出现「容器正在退出，流量还在进来」的 502 尾巴，长度恰好等于 `stop_grace_period`。

## 五、让启动失败第一时间可见

排查成本最高的场景不是失败，而是「失败得没有声音」。`up -d` 的返回码只代表编排指令下发成功，跟业务是否起来毫无关系。

### 5.1 日志、事件、退出码三条线

我现在固定看三样东西，缺一样就会漏。

- `docker compose logs --tail=50 <svc>`：应用自己的错误，最直接。
- `docker compose events --json`：容器状态流转，能看出谁先退出。
- `docker inspect --format '{{.State.ExitCode}}'`：被 OOM 或信号杀掉时唯一可信的证据。

`up --wait` 是我最推荐的一条命令，它会等到所有带 healthcheck 的服务变 healthy 才返回，任一容器退出或被判 unhealthy 就返回非 0。加上 `--wait-timeout 120` 可以避免 CI 无限挂住。

日志这块我固定加 `--tail=50` 和 `--no-color`：前者防刷屏把关键报错顶掉，后者让 CI 输出还能被 `grep` 检索。再给服务配上 `logging.options.max-size: 10m`，滚动起来才不会把磁盘写满——我遇到过磁盘满导致整个 Docker daemon 异常的连环故障。

### 5.2 一个可复用等待脚本

CI 里我把等待逻辑抽成了一个脚本，核心是「轮询健康状态，超时就 dump 现场」。

```bash
#!/usr/bin/env bash
set -uo pipefail
deadline=$((SECONDS + 120))
while (( SECONDS < deadline )); do
  bad=$(docker compose ps --format '{{.Name}} {{.Health}}' | awk '$2!="healthy"{print $1}')
  [[ -z "$bad" ]] && { echo "all healthy"; exit 0; }
  echo "waiting: $bad"; sleep 5
done
echo "timeout, dump:"
docker inspect --format '{{.Name}} {{.State.Health.Status}} exit={{.State.ExitCode}}' \
  $(docker compose ps -q)
exit 1
```

脚本里两个点很关键。`set -uo pipefail` 不加 `-e`，因为 `awk` 无匹配时返回 1 会误杀流程。超时分支必须先 `inspect` 再 `exit 1`，否则 CI 日志里只剩一行超时，什么线索都没有。

## 六、重启策略与编排层面的取舍

到了这一步，很多人会以为 `restart: always` 加 `healthcheck` 就等于「自动恢复」。这两个机制其实完全不相干。

### 6.1 探针失败不等于重启

Docker 引擎不会因为健康检查失败而重启容器。`unhealthy` 只是一个状态标记，真正会依据它做决策的是 swarm、k8s 这类编排层。

| 策略 | 触发条件 | 说明 |
| --- | --- | --- |
| `no` | 从不 | 默认值，调试期建议保留 |
| `on-failure:3` | 非 0 退出 | 有上限，适合一次性任务 |
| `always` | 任何退出 | 手动 `stop` 后也会被拉起 |
| `unless-stopped` | 除手动停止外 | 我线上服务的默认选择 |

所以在纯 Compose 环境里，`healthcheck` 的价值在于「让上游判断能不能连」，而不是「让自己被重启」。想要失败即重建，得靠外部脚本或上层编排。

我的兜底方案很土但有效：一个每分钟跑一次的脚本，扫 `docker compose ps` 里状态为 unhealthy 的容器，连续三分钟仍 unhealthy 才执行 `up -d --force-recreate` 单个服务并推一条告警。加这层的原因是不想让偶发抖动触发重建，也不能让真挂的服务躺一晚没人知道。

顺带一提 `deploy.restart_policy` 在非 swarm 模式下会被忽略。`docker compose config` 里能看到这段配置，引擎不会照做——我因为这个字段白查了两小时。

### 6.2 api 服务的完整写法

把探针、重启、优雅停机放在一起看，才是一份能上线的配置。

```yaml
  api:
    healthcheck:
      test: ["CMD", "python", "-c",
        "import urllib.request,sys;sys.exit(0 if urllib.request.urlopen('http://127.0.0.1:8000/readyz',timeout=2).status==200 else 1)"]
      interval: 15s
      timeout: 4s
      retries: 4
      start_period: 20s
    restart: unless-stopped
    stop_grace_period: 25s
```

用 `python -c` 而不是 `curl`，是因为 slim 镜像里没有 curl。这是我踩过最多次的坑：本地测得好好的，上到精简镜像探针直接 `command not found`，容器永远是 unhealthy。

`stop_grace_period` 要大于应用的优雅退出时间，否则连接被硬断，客户端看到的是 502 而不是排队。

### 6.3 镜像内置还是编排声明

两种写法都能用，我按用途分：镜像里写 `HEALTHCHECK` 作为默认值，compose 里覆盖成环境相关参数。

```dockerfile
FROM python:3.12-slim
# slim 镜像没有 curl，别照抄网上的 curl 探针
RUN pip install --no-cache-dir fastapi uvicorn
COPY app /app
WORKDIR /app
HEALTHCHECK --interval=15s --timeout=3s --start-period=20s --retries=4 \
  CMD python -c "import urllib.request;urllib.request.urlopen('http://127.0.0.1:8000/readyz',timeout=2)"
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

镜像里的值保证「单独 `docker run` 也有探针」，compose 里的值负责「跟其他服务的时间预算对齐」。两处不一致时以 compose 为准，这点在 `docker inspect` 的 `Config.Healthcheck` 里能核对。

我倾向把「探什么」交给镜像，「多久探一次」交给编排。因为探什么属于服务自身的契约，改镜像的人最清楚；多久探一次则取决于部署环境的负载和上游超时，属于环境参数。这样拆完，同一镜像拿到不同环境都能用，只需要调整间隔与宽限。

## 七、一次生产故障的完整回放

回到开头那次 502。事后我把时间线拉出来，问题非常典型。

### 7.1 现象与错误判断

时间线是这样：`up -d` 在 1.2 秒返回，api 在 1.5 秒开始连库失败，2 秒时它的初始化重试耗尽并退出；`restart: always` 把它拉起，再次失败，如此循环 6 次。第 40 分钟数据库才真正跑完 init，api 第 7 次启动成功。

期间 `ps` 显示 api 一直是 `Up`，因为重启间隔里它确实短暂活着。我当时的判断是「网络不通」，去查了 DNS 和安全组，全是干净的——真正该看的是 `ExitCode: 1` 和那行 `connection refused`。

### 7.2 改完之后的变化

改动只有三处，总计 12 行 YAML：给 db 加 `healthcheck`（`pg_isready -h 127.0.0.1`，`start_period: 30s`），api 改成 `condition: service_healthy`，CI 换成 `up --wait --wait-timeout 120`。

效果是冷启动从「不确定的一分钟到四十分钟」变成固定的 55～70 秒，且启动失败会在 CI 里直接红灯。多花的 50 秒换来了确定性，我认为非常值。

改完我还补了指标：把「从 `up` 到全部 healthy」的耗时打成一条打点，按天统计 P50 和 P95。两周数据下来 P50 是 58 秒，P95 是 76 秒，说明宽限期 30 秒够用但没富余，于是调到 40 秒留余量。

这类数字比任何主观感受都可靠。没有它，宽限期只能靠猜；有了它，下次换镜像、换机型都能立刻看出是不是变慢了。

我们还顺手把迁移拆成独立服务，表结构不一致导致的二次故障从此没再出现过。

## 八、六个高频坑与上线清单

这一节是我把上面所有内容压成两张表，出问题时可以直接对着查。

### 8.1 高频坑逐条拆

| 坑 | 表现 | 处理 |
| --- | --- | --- |
| 短语法当成就绪 | Up 但连接 refused | 换 `condition: service_healthy` |
| 缺 `start_period` | 刚起就被判 unhealthy | 设 20s～60s 宽限 |
| 探针用 `curl` | slim 镜像 command not found | 改 `python -c` 或 `CMD-SHELL` |
| 探针打外部依赖 | 下游抖动引发横向雪崩 | 只探本机端口与本地资源 |
| 以为 unhealthy 会重启 | 服务挂着不动，没人管 | 外部脚本或上层编排兜底 |
| `deploy.restart_policy` | 配置被静默忽略 | 用顶层 `restart` |

这六条里，第一条和第六条是我见过最贵的两个，一个让人误判架构没问题，一个让人误判配置生效了。

再补一个看着像玄学的现象：同一份 compose 在开发机和 CI 上表现不同，多半是 `start_period` 撞上了机器负载。CI 冷启动慢三倍，宽限期却按开发机的经验值配，结果就是本地绿、CI 红。宽限期按最慢的环境定，永远不要按最快的定。

### 8.2 上线前检查清单

| 检查项 | 通过标准 |
| --- | --- |
| 依赖条件 | 关键依赖全部 `service_healthy` |
| 宽限期 | `start_period` ≥ 最慢一次冷启动的 60% |
| 探针命令 | 镜像内可执行，实测返回 0 |
| 时间预算 | `retries × interval + start_period` < 上游超时 |
| 失败可见 | CI 使用 `up --wait`，非 0 即阻断 |
| 停机 | `stop_grace_period` > 优雅退出耗时 |
| 迁移 | 独立服务且幂等，失败阻断启动 |

最后补一条命令层面的自查，我在每次上线前都会跑：

```bash
docker compose config --quiet && \
docker compose up --wait --wait-timeout 120 && \
docker compose ps --format 'table {{.Name}}\t{{.Status}}'
```

`config --quiet` 先挡语法错，`up --wait` 挡就绪错，`ps` 留一份现场记录给事后复盘。

上线后 24 小时内我还会回看一眼健康状态的历史抖动：`docker inspect` 里的 `FailingStreak` 如果反复接近 `retries`，说明探针阈值踩在临界线上，下次流量高峰就会误报。这种「还没坏但快坏了」的信号，比报错更值得提前处理。

> 说到底，`depends_on` 管的是顺序，`healthcheck` 管的是状态，`--wait` 管的是判定。三件事各归各位，启动顺序才不会变成一场凭运气的等待。
