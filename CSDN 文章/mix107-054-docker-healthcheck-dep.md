# Docker Compose 依赖启动编排解析：service_healthy 与重试退避

> 在多容器协同部署中，仅靠 `depends_on` 只能约束容器创建顺序，无法保证上游服务已完成监听初始化。本文围绕容器生命周期、健康检查状态机、探针规范与指数退避机制，解析高可靠依赖启动编排的原理与落地方法。

## 一、容器启动顺序错配的本质成因解析

在基于 Docker Compose 编排的微服务集群中，应用启动阶段常出现 `Connection refused`、`Name does not resolve` 或 `Database is starting up` 等异常。

这类故障的根源并非网络配置失效，而是编排引擎对「容器启动」与业务层对「服务就绪」的判定口径不同。

### 1.1 进程启动与就绪的差异

当 Docker Engine 启动容器时，只要 1 号进程（PID 1）通过 `execve` 成功拉起且未退出，状态便置为 `running`。对于静态文件服务，进程启动与端口监听几乎同时完成。

然而，关系型数据库与消息中间件在 PID 1 启动后，仍需完成初始化数据目录、重放预写日志（WAL / Redo Log）、加载缓冲池及崩溃恢复，通常耗时数秒至数十秒。

在此窗口期内，容器虽处于 `running` 状态，但监听套接字尚未调用 `listen()` 或未开放 TCP 入口。若下游服务此时发起连接预热或 Schema 校验，连接将被内核直接拒绝。

### 1.2 默认依赖声明的局限性

Docker Compose 的短语法 `depends_on: [db, redis]` 等价于 `condition: service_started`。该声明仅按有向无环图（DAG）顺序依次启动容器，不会对上游服务状态做任何探活校验。

在多核宿主机上，守护进程向 `db` 发送启动请求并收到 `running` 后，数十毫秒内便会拉起下游 `api` 容器。轻量级运行时的启动速度远快于数据库初始化，极易撞上依赖未就绪窗口。

此外，短语法仅在 `docker compose up` 或 `start` 调度阶段生效。运行期内若上游因 OOM 重建，短语法无法协调下游重新同步状态，因而无法根治连接异常。

## 二、Compose 依赖条件与状态机机制

为弥补默认顺序控制的不足，Compose Specification 在长语法 `depends_on` 中引入了 `condition` 与 `restart` 字段，将调度与容器健康检查绑定。理解三类条件边界是构建可靠拓扑的前提。

### 2.1 三类条件语义对比分析

Compose 规范针对不同角色的依赖容器定义了三种就绪判定条件，下表从触发时机、配置要求、适用场景与风险维度进行对比。

| 依赖条件（condition） | 触发放行条件 | 前置配置要求 | 典型适用场景 | 潜在风险与注意事项 |
| --- | --- | --- | --- | --- |
| `service_started` | 上游状态变为 `running` | 无需额外配置，为默认行为 | 无强依赖或内置完善重连的服务 | 端口未监听即放行，易引发启动报错 |
| `service_healthy` | 上游由 `starting` 转为 `healthy` | 上游必须定义 `healthcheck` | 数据库、Redis、Kafka 等常驻依赖 | 探针缺失或编写不当会导致报错或阻塞 |
| `service_completed_successfully` | 上游主进程退出码为 `0` | 一次性任务且 `restart: "no"` | Schema 迁移、初始化导入等前置任务 | 返回非零退出码会直接阻断下游启动 |

常驻基础设施应优先绑定 `service_healthy`，一次性初始化任务则应绑定 `service_completed_successfully`。

对于同时依赖数据库与 Schema 迁移的应用，通常构建三级拓扑：数据库先达到 `healthy`，迁移容器退出码为 `0`，最后再启动业务容器。

### 2.2 编排状态流转与生命周期

上游容器配置 `healthcheck` 后，Docker Engine 会为其维护 `starting`、`healthy` 与 `unhealthy` 三种状态。Compose CLI 会监听引擎事件流，直至依赖节点进入 `healthy` 后再放行下游服务。

```mermaid
flowchart TD
    A["Compose 解析 depends_on 拓扑"] --> B["启动上游容器 PID 1"]
    B --> C["进入 starting 状态并计时 start_period"]
    C --> D["按周期执行 healthcheck 探针命令"]
    D --> E{"退出码是否为 0"}
    E -- "是 (0)" --> F["状态切换为 healthy"]
    E -- "否 (非0/超时)" --> G{"是否在 start_period 内"}
    G -- "是" --> D
    G -- "否" --> H["失败计数 +1"]
    H --> I{"连续失败 >= retries"}
    I -- "否" --> D
    I -- "是" --> J["状态切换为 unhealthy 并终止下游等待"]
    F --> K["放行下游业务容器启动"]
```

在 `start_period` 宽限期内，探针失败不会累加 `FailingStreak` 计数；但任意一次探针返回 `0`，容器便提前转为 `healthy`，显著缩短整体等待时间。

下面给出一份符合 Compose Specification 的标准编排片段，演示数据库与接口服务之间的 `service_healthy` 声明方式。

```yaml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: orders
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d orders"]
      interval: 10s
      timeout: 3s
      retries: 5
      start_period: 20s
      start_interval: 2s

  api:
    image: myorg/order-api:1.4.0
    depends_on:
      postgres:
        condition: service_healthy
        restart: true
```

上述配置使用了 Docker Engine（25.0+）与 Compose V2 支持的 `start_interval` 参数。在 `start_period` 宽限期内按 `2s` 高频探测就绪；进入稳态后频率自动回落至 `10s`，兼顾冷启动速度与运行期低开销。

## 三、健康检查参数设计与探测模型推导

健康检查并非加上 `test` 命令即可完成。若 `interval`、`timeout`、`retries` 与 `start_period` 脱离组件真实启动特征，可能拖慢启动速度或将恢复中的数据库误判为 `unhealthy`。

### 3.1 探测周期与启动宽限期

Docker 健康检查的五个时间参数各自承担独立职责，共同决定状态转换的时间边界。下表整理了各参数的默认值、作用机制与调优边界。

| 参数名称 | 默认值 | 作用机制说明 | 配置过小的风险 | 配置过大的风险 |
| --- | --- | --- | --- | --- |
| `interval` | `30s` | 稳态下两次探针的执行间隔 | 频繁派生子进程，推高 CPU 开销 | 故障感知延迟，状态滞后可用性 |
| `timeout` | `30s` | 单次探针允许的最大耗时 | 高负载毛刺导致正常探针被强杀 | 僵尸探针占句柄，阻塞后续收敛 |
| `retries` | `3` | 连续失败达到该次数转为 `unhealthy` | 单次抖动或 GC 停顿即误报 | 故障确认过长，延误告警摘除 |
| `start_period` | `0s` | 初始化宽限期，失败不计入重试 | 慢启动组件未就绪即被判不健康 | 启动即崩溃时排障反馈变慢 |
| `start_interval` | `5s` | 宽限期专属的高频探测间隔 | 过短会与初始化流程争抢 CPU | 无法缩短提前就绪的等待耗时 |

工程实践中，`timeout` 必须严格小于 `interval`。若将 `timeout` 设为 `15s` 而 `interval` 设为 `5s`，探针挂起时实际探测周期将被拉长至 `20s`，破坏预期的收敛时间模型。

### 3.2 探测窗口耗时公式推导

可通过时间边界公式对最坏情况下的判定窗口进行量化推导。定义启动宽限期为 $T_{\text{start}}$，稳态间隔为 $T_{\text{int}}$，单次超时为 $T_{\text{to}}$，重试次数为 $R$。

当容器持续不可用且探针每次均超时时，从容器拉起到正式标记为 `unhealthy` 的理论最坏耗时 $T_{\text{fail\_max}}$ 可近似表示为：

$$T_{\text{fail\_max}} = T_{\text{start}} + R \times T_{\text{to}} + (R - 1) \times T_{\text{int}}$$

假设一组推导输入：某数据库容器配置 `start_period = 30s`、`interval = 10s`、`timeout = 5s`、`retries = 4`，代入公式计算：

- 宽限期占用：`30s`（期间失败不计入连续失败次数）；
- 稳态期 4 次超时耗时：`4 * 5s = 20s`；
- 4 次探测间的 3 段间隔：`3 * 10s = 30s`；
- 理论最坏判定耗时合计：`30 + 20 + 30 = 80s`。

若该容器第 6 秒完成初始化且配置了 `start_interval = 2s`，假设探针耗时 `0.2s`，则第 6～8 秒即可收到首次退出码 `0` 并转为 `healthy`，额外等待不超过 2 秒。

除在 `compose.yaml` 中声明外，基础镜像也可通过 `Dockerfile` 内置 `HEALTHCHECK` 作为兜底基线。以下示例展示多阶段构建中集成轻量探针的写法。

```dockerfile
FROM golang:1.22-alpine AS builder
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /out/app ./cmd/server \
    && CGO_ENABLED=0 go build -o /out/probe ./cmd/probe

FROM alpine:3.20
RUN adduser -D -u 10001 appuser
WORKDIR /app
COPY --from=builder /out/app /app/app
COPY --from=builder /out/probe /app/probe
USER appuser
EXPOSE 8080
HEALTHCHECK --interval=10s --timeout=3s --start-period=15s --retries=3 \
  CMD ["/app/probe", "-url", "http://127.0.0.1:8080/readyz"]
ENTRYPOINT ["/app/app"]
```

将探针编译为静态二进制文件 `/app/probe`，既避免在生产镜像中安装 `curl` 带来的体积膨胀与安全面扩大，又能以 `exec` 数组形式免去 `/bin/sh` 进程开销。

## 四、主流中间件探针编写规范与避坑指南

健康检查的可靠性高度依赖 `test` 命令的准确性。探针过浅会出现「假健康」导致下游请求失败；探针过重则会使探活流量成为中间件的额外负担。

### 4.1 数据库与缓存深度探针

编写中间件探针应遵循「最小可用路径校验」原则，确认端口开放、协议握手正常且核心引擎已就绪。仅用 `ps` 查进程或仅测端口连通性，容易忽略数据库初始化脚本执行阶段。

以 PostgreSQL 官方镜像为例，容器首次启动时会先拉起临时实例执行 `/docker-entrypoint-initdb.d/` 建表脚本，随后关闭临时实例再启动正式服务。

若只检测端口或未指定 `-h 127.0.0.1` 与目标库名，探针可能在临时实例阶段误返回成功，并在正式重启瞬间导致下游连接中断。

针对 PostgreSQL、MySQL 与 Redis 三类高频依赖组件，以下脚本展示了标准化的就绪探测命令写法。

```bash
#!/bin/sh
# 1. PostgreSQL: 指定主机与目标业务库，避免误检临时初始化实例
pg_isready -h 127.0.0.1 -p 5432 -U "${POSTGRES_USER}" -d "${POSTGRES_DB}"

# 2. MySQL 8: 通过 mysqladmin 验证服务响应，显式指向 TCP 套接字
mysqladmin ping -h 127.0.0.1 -P 3306 -u healthcheck -p"${HC_PASS}" --silent

# 3. Redis: 校验 PING/PONG 响应，密码模式使用环境变量避免明文暴露
REDISCLI_AUTH="${REDIS_PASSWORD}" redis-cli -h 127.0.0.1 -p 6379 ping | grep -q "^PONG$"
```

对于需要验证查询引擎与只读权限的场景，可创建最小权限探活账号并执行轻量只读语句，避免使用 `root` 凭据或产生不必要的 Binlog 与 WAL 膨胀。

```sql
-- 为健康检查创建最小权限专用账号（MySQL 8 示例）
CREATE USER IF NOT EXISTS 'healthcheck'@'127.0.0.1'
  IDENTIFIED BY 'ReplaceWithStrongToken';

-- 仅授予最基础的探活相关只读权限，禁止授予表数据读写权限
GRANT USAGE ON *.* TO 'healthcheck'@'127.0.0.1';
FLUSH PRIVILEGES;

-- 轻量级引擎就绪校验语句（零磁盘 I/O，不依赖业务表结构）
SELECT 1 AS alive;
```

编写 `compose.yaml` 时需警惕环境变量展开时机。使用 `["CMD-SHELL", "pg_isready -U $$POSTGRES_USER"]` 时，双美元符 `$$` 会在解析阶段转义为 `$`，交由容器内 Shell 运行时读取。

若误写成单 `$`，Compose 会在宿主机环境直接展开该变量，导致容器内探针读取到空参数并校验失败。

### 4.2 精简镜像无工具探测方案

在 `scratch`、`distroless` 或极简 Alpine 镜像中通常没有 `curl` 或 `nc`。直接照搬 `curl -f http://localhost:8080/health` 会报 `executable file not found`，使容器长期处于 `unhealthy`。

针对无内置客户端工具的镜像，工程上存在三种主流解决路径：

- **应用内置自检子命令**：在 Go、Rust 或 Java CLI 中增加 `--healthcheck` 子命令，复用同一可执行文件请求本机回环地址并返回退出码，零额外依赖。
- **利用运行时标准库**：Python 可调用 `urllib.request.urlopen`，Node.js 可调用内置 `fetch` 模块完成本地 HTTP 探测。
- **利用 Bash 网络伪设备**：包含 Bash 的镜像可通过 `exec 3<>/dev/tcp/127.0.0.1/6379` 发起零依赖 TCP 探测，但纯端口连通性无法校验应用层是否就绪。

此外，HTTP 探针须区分存活接口（`/livez`）与就绪接口（`/readyz`）。`service_healthy` 应指向轻量就绪端点，且禁止在探针内部请求其他下游微服务，以免引发级联不健康风暴。

## 五、应用侧连接重试与指数退避机制设计

即使 `service_healthy` 与探针配置完善，应用代码也不能假设数据库在启动后永远可用。编排层校验与运行时容错属于两道独立防线，缺一不可。

### 5.1 编排层与运行时的职责

编排层的 `service_healthy` 解决冷启动阶段的粗粒度拓扑排序，减少依赖未初始化完毕时的反复重启与告警，并保证迁移任务严格先于业务进程执行。

但编排层无法覆盖运行期的瞬态故障，典型边界场景包括：

- **主从切换与连接瞬断**：上游数据库进入 `healthy` 后，可能因配置重载、主备切换或连接打满出现短暂拒连。
- **跨主机或脱离 Compose 运行**：业务镜像迁移至 Kubernetes、Nomad 或 systemd 后，不再受 Compose 调度器保护。
- **TCP 半开与 DNS 刷新延迟**：上游重建后 IP 变化，下游连接池若无超时回收与重试机制，旧连接仍会持续报错。

因此，合理的职责划分是：Compose 通过 `service_healthy` 消除冷启动竞态，应用侧通过「有上限的启动重试 + 指数退避 + 抖动」吸收瞬态抖动，并遵循快速失败底线。

### 5.2 指数退避与全抖动算法

当上游短暂过载时，若多副本采用固定 1 秒间隔同步重连，请求会在同一时刻打向数据库，形成「惊群效应（Thundering Herd）」并拖垮恢复中的节点。

引入指数退避（Exponential Backoff）与随机抖动（Jitter）可将重试流量在时间轴上打散。下表对比了四种退避方案的数学行为与适用边界。

| 退避方案类型 | 等待时长计算方式 | 惊群抑制能力 | 恢复响应速度 | 典型适用场景 |
| --- | --- | --- | --- | --- |
| 固定间隔重试 | $t_n = B$（常数） | 极弱，多副本易共振 | 快，但易压垮上游 | 单实例开发调试或本地脚本 |
| 线性递增退避 | $t_n = \min(M, B \times n)$ | 较弱，副本仍会同频 | 较快，前几次平缓 | 低并发内部工具与后台任务 |
| 纯指数退避 | $t_n = \min(M, B \times 2^{n-1})$ | 中等，未打散相位 | 后期易出现长尾 | 无并发争抢的外部接口调用 |
| 指数退避加全抖动 | $t_n = \text{Uniform}(0, \min(M, B \times 2^{n-1}))$ | 强，重试时刻均匀分散 | 均衡，期望减半 | 多副本集群数据库与 RPC 重连 |

以假设输入演示计算：设定基础间隔 $B = 0.5\text{s}$、上限 $M = 10\text{s}$、最大总预算 $T_{\text{budget}} = 45\text{s}$。前 5 次失败后，纯指数上限依次为 `0.5s`、`1.0s`、`2.0s`、`4.0s`、`8.0s`。

加入全抖动（Full Jitter）后，每次休眠时长在 `[0, 上限]` 区间内均匀随机采样。该策略既避免了多容器同频冲击，又保证总等待时长严格受限于 `45s` 启动预算。

以下 Python 代码展示了带全抖动、单次超时控制与总预算上限的通用启动重试封装，不依赖第三方库即可集成到连接池初始化流程。

```python
import random
import time
from typing import Callable, TypeVar

T = TypeVar("T")


def connect_with_backoff(
    dial: Callable[[], T],
    base_delay: float = 0.5,
    max_delay: float = 10.0,
    total_budget: float = 45.0,
) -> T:
    """全抖动指数退避连接器。"""
    deadline = time.monotonic() + total_budget
    attempt = 0
    while True:
        attempt += 1
        try:
            return dial()
        except (OSError, TimeoutError) as exc:
            remaining = deadline - time.monotonic()
            if remaining <= 0:
                raise RuntimeError(f"依赖连接超时，共尝试 {attempt} 次") from exc
            cap = min(max_delay, base_delay * (2 ** (attempt - 1)))
            sleep_sec = min(random.uniform(0.0, cap), remaining)
            time.sleep(sleep_sec)
```

实现上必须使用单调时钟 `time.monotonic()` 计算剩余预算，避免宿主机 NTP 校时引起墙上时钟跳变。同时，异常捕获应限定为可恢复网络瞬态异常，配置或鉴权错误应立即抛出终止。

## 六、全链路启动编排协同与初始化任务设计

真实业务系统的启动链路常包含多级依赖：先启动数据库与缓存，再执行表结构迁移，最后拉起业务与 Worker。组合 `service_healthy` 与 `service_completed_successfully` 可将初始化流程声明化，替代脆弱的等待脚本。

### 6.1 数据库迁移前置容器编排

传统做法常在业务容器入口脚本中顺带执行 `alembic upgrade head`。当业务服务通过 `deploy.replicas: 3` 扩容时，多副本并发争抢迁移锁易导致锁超时或元数据异常。

将迁移逻辑拆分为独立的一次性 `migrate` 服务，并由业务容器通过 `service_completed_successfully` 依赖它，可确保每次发布仅由单容器串行完成变更，成功后再拉起全部副本。

```yaml
services:
  postgres:
    image: postgres:16-alpine
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d orders"]
      interval: 5s
      timeout: 3s
      retries: 6
      start_period: 15s

  migrate:
    image: myorg/order-api:1.4.0
    command: ["alembic", "upgrade", "head"]
    restart: "no"
    depends_on:
      postgres:
        condition: service_healthy

  api:
    image: myorg/order-api:1.4.0
    restart: unless-stopped
    depends_on:
      postgres:
        condition: service_healthy
        restart: true
      migrate:
        condition: service_completed_successfully
```

该三级拓扑须确保 `migrate` 配置 `restart: "no"`。若误设为 `restart: always`，迁移完成以退出码 `0` 结束时会立刻被重启，陷入无限循环。

### 6.2 联动重启与死锁风险规避

长语法中的 `depends_on.<service>.restart: true` 控制上游重建时的联动行为：当 `postgres` 被重启时，Compose 会同步重启 `api` 以刷新陈旧长连接与本地缓存。

但复杂拓扑下需防范两类典型风险：

- **环形健康依赖死锁**：静态 `depends_on` 环路会被直接拦截，但若探针内部反向调用彼此接口形成隐式环路，容器会互相等待直至超时退出。
- **过度滥用联动重启**：具备连接池自动重连能力的无状态服务未必需要强制重启，盲目开启会在上游恢复瞬间引发宿主机 CPU 与 I/O 尖峰。

若日志采集器或旁路审计等可选组件不应阻塞主链路启动，可通过 `required: false` 声明弱依赖，或在应用层采用异步降级解耦。

## 七、健康状态观测与启动故障定位方法

当 `docker compose up -d` 卡在 `Waiting` 或抛出 `container xxx is unhealthy` 时，仅查看主进程 stdout 日志无法定位根因，因为探针输出独立存储在容器元数据中。

### 7.1 引擎健康日志结构化排查

Docker Engine 会保留最近 5 次探针执行的起止时间、退出码与输出流。组合 `docker compose ps`、`docker inspect` 与 `docker events` 可快速定位失败原因。

```bash
# 1. 查看所有编排服务的当前状态与健康摘要
docker compose ps --format "table {{.Name}}\t{{.State}}\t{{.Health}}"

# 2. 提取指定容器最近 5 次健康检查的退出码与报错输出
docker inspect --format '{{json .State.Health}}' app-postgres-1

# 3. 实时监听引擎健康状态翻转事件，定位启动阻塞精确时刻
docker events --filter 'event=health_status' --format '{{.Time}} {{.Actor.Attributes.name}} -> {{.Action}}'
```

执行 `docker inspect` 后引擎返回如下 JSON 文档，其中 `FailingStreak` 表示当前连续失败次数，`Log` 数组末尾即最新一次探针现场。

```json
{
  "Status": "unhealthy",
  "FailingStreak": 3,
  "Log": [
    {
      "Start": "2026-12-30T05:10:01.102Z",
      "End": "2026-12-30T05:10:01.148Z",
      "ExitCode": 127,
      "Output": "/bin/sh: 1: curl: not found\n"
    },
    {
      "Start": "2026-12-30T05:10:11.150Z",
      "End": "2026-12-30T05:10:14.152Z",
      "ExitCode": -1,
      "Output": "Health check exceeded timeout (3s)"
    }
  ]
}
```

JSON 中需重点关注三类退出码：`ExitCode: 127` 表示镜像缺少探针命令工具；`ExitCode: 126` 指向脚本缺少执行权限。

而 `ExitCode: -1` 则表明探针在 `timeout` 窗口内未返回而被引擎强杀，通常对应数据库阻塞、DNS 解析卡顿或地址不可达。

### 7.2 常见启动阻塞与失败诊断

排查编排启动异常时，可逐项核对以下四类高发故障模式：

1. **回环地址与监听不匹配**：服务若仅绑定容器网卡或 IPv6 `::1`，探针请求 `localhost` 可能因优先解析 `::1` 被拒，建议统一显式使用 `127.0.0.1` 并核对 `0.0.0.0` 监听。
2. **`entrypoint` 延迟初始化**：入口脚本若执行耗时资产下载或文件解压，且 `start_period` 未覆盖该阶段，容器在启动主进程前即会被判 `unhealthy`。
3. **环境变量转义失效**：在 `CMD-SHELL` 探针中未对 `$` 做双写 `$$` 转义，会导致鉴权密码或库名被解析为空字符串而认证失败。
4. **Compose V1 兼容性差异**：已停维的 `docker-compose`（V1）在 `version: "3.x"` 下移除了 `depends_on.condition`，应确认使用 Compose V2 并移除顶层 `version` 字段。

## 八、核心技术要点总结与上线检查清单

稳定可靠的容器依赖编排并非单一配置堆砌，而是状态机控制、精准探针、应用退避与可观测性协同的结果。

### 8.1 编排与容错核心原则归纳

落地生产级 Docker Compose 依赖编排须把握四条核心原则：

- **声明对齐语义**：常驻中间件绑定 `service_healthy`，一次性迁移绑定 `service_completed_successfully` 与 `restart: "no"`。
- **探针轻量真实**：不执行重查询或跨服务调用，结合公式推算时间参数并启用 `start_period` 与 `start_interval`。
- **双层防线解耦**：编排层消除冷启动竞态，应用侧内置单调时钟、全抖动与预算上限的指数退避重连以抵御瞬断。
- **故障观测闭环**：启动阻塞时直接检索 `.State.Health.Log` 与 `health_status` 事件，快速区分工具缺失、鉴权失败与超时。

### 8.2 生产交付上线检查清单

将多服务依赖的 `compose.yaml` 与镜像交付上线前，可对照下表逐项完成静态审查与启动演练。

| 检查维度 | 检查项说明 | 合格验收标准 | 常见遗漏风险 |
| --- | --- | --- | --- |
| Compose 语法 | 移除 `version` 字段，使用长语法 `depends_on` | `docker compose config` 零警告且无环路 | 误用短语法导致竞态报错 |
| 健康检查探针 | 核实工具存在性，直连 `127.0.0.1` 与最小权限账号 | `docker exec` 执行探针退出码 `0` 且耗时 `< 1s` | 精简镜像缺 `curl` 报 `127` |
| 时间参数配比 | 校验 `timeout < interval` 与 `start_period` 覆盖 | 最坏失败窗口处于可接受部署超时内 | 首次建库超时被判 `unhealthy` |
| 一次性迁移任务 | 迁移设 `restart: "no"`，业务绑定完成条件 | 重复 `up -d` 迁移幂等且不循环重启 | 误设 `always` 引发无限迁移 |
| 应用重试退避 | 采用全抖动指数退避并设单次超时与总预算 | 延迟启动时平滑重连，超预算清晰退出 | 固定高频重试引发惊群效应 |
| 故障观测回滚 | 健康事件监控就绪，保留单服务重拉步骤 | 故障注入后可通过 `.State.Health.Log` 定位 | 仅看 stdout 忽略探针错误流 |
