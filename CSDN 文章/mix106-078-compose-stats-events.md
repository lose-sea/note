# Docker Compose 容器排障实战：docker stats 与事件流

> 凌晨两点，订单服务 P99 从 180ms 飙到 2.4 秒，`docker compose ps` 却显示所有容器都是 Up。
> 真正把问题暴露出来的，不是状态列，而是 `docker events` 里反复出现的 exit code 137。
> 下面复盘我在 Compose 项目里用事件流和 `docker stats` 定位容器故障的完整路径。

## 一、一次凌晨告警的排查现场

凌晨 02:17，网关告警显示订单接口 504 比例升到 12%，我登录跳板机后先执行 `docker compose ps`，五个服务清一色 Up。

当时我的第一反应是数据库连接池被打满，但翻看 API 日志没有连接超时，只有零星的请求排队记录，连接池监控也显示活跃连接不到一半。

再执行 `docker stats --no-stream`，api 容器 CPU 占用 398%，内存 1.92GiB/2GiB，PID 数量已经顶到 256。

继续用 `docker inspect` 查看重启次数，返回 14，而 `docker compose ps` 的状态列对此没有任何提示，这就是误判的起点。

### 1.1 表面正常的假象

Compose 的 `Up` 只说明容器主进程还活着，进程没退出就代表容器正常；应用线程池耗尽、死锁、依赖超时它一概不管。

健康检查不配置时，Compose 的依赖顺序只能保证进程拉起，没法保证服务真的能接收流量，上游网关依然会持续报 504。

所以我们看到的「全绿」只是进程层面的绿灯，业务可用性根本没有被纳入判定，值班时不能把它当作放行依据。

### 1.2 排查顺序复盘

我后来把排查顺序固定成三步：先看事件流确认有没有重启与 OOM，再看资源指标确认瓶颈，最后才查业务日志。

这张图是我们现在值班时贴在工位上的排障流程，重点是先用低成本命令缩小范围，再碰日志平台。

```mermaid
flowchart TD
    A["告警: 延迟升高 / 5xx"] --> B["docker compose ps"]
    B --> C{"容器是否重启"}
    C -- "RestartCount > 0" --> D["docker events 查 exit code"]
    C -- "持续运行" --> E["docker stats 采样"]
    D --> F{"exit 137?"}
    F -- "是" --> G["查 memory limit 与 OOMKilled"]
    F -- "否" --> H["看应用退出码与启动日志"]
    E --> I{"CPU / 内存接近上限"}
    I -- "是" --> J["调 limit 或查泄漏与热点"]
    I -- "否" --> K["查网络 / 数据库 / 依赖"]
```

在 Compose 项目里，事件流和资源采样都不需要额外组件，只要宿主机有 Docker CLI 就能执行。

对值班同学来说，这一步的价值是「先排除容器层」，避免一上来就扎进几百 MB 的业务日志里，被无关的报错带偏方向。

下面先对比三类常用信号，后面再逐项展开参数、事件码和采集脚本。

| 信号类型 | 常用命令 | 能回答的问题 | 盲区 |
| --- | --- | --- | --- |
| 容器状态 | docker compose ps | 进程是否在跑 | 看不出重启次数和资源瓶颈 |
| 生命周期事件 | docker events | 何时退出、退出码、是否 OOM | 不记录进程内部线程状态 |
| 资源统计 | docker stats | CPU、内存、网络、PID 用量 | 只有瞬时值，缺少历史趋势 |
| 应用日志 | docker compose logs | 业务异常与堆栈 | 刷屏严重，容易掩盖底层信号 |

## 二、用容器事件流还原时间线

`docker events` 连接的是宿主机 Docker daemon，它会把容器、镜像、网络、卷的生命周期事件以流式 JSON 推出来。

Compose 创建的容器自带 `com.docker.compose.project` 与 `com.docker.compose.service` 标签，这比记容器名可靠得多。

容器名可能随着缩容、重建而变化，但标签始终能定位到项目和服务，过滤条件用标签写一次就能长期复用。

### 2.1 事件过滤与落盘

我在跳板机上放了一个常驻脚本，使用 `--filter` 把 Compose 项目的事件筛出来，并追加写入 JSONL 文件。

```bash
#!/usr/bin/env bash
set -euo pipefail
PROJECT="${COMPOSE_PROJECT:-order}"
OUT="/var/log/docker/events-${PROJECT}.jsonl"
mkdir -p "$(dirname "$OUT")"

nohup docker events   --filter "type=container"   --filter "event=start" --filter "event=die"   --filter "event=oom" --filter "event=restart"   --filter "label=com.docker.compose.project=${PROJECT}"   --format '{{json .}}' >> "$OUT" 2>&1 &

echo "event collector pid=$! out=$OUT"
```

脚本用 `{{json .}}` 保留 daemon 的原始字段，后续可以用 `jq` 或日志平台二次解析，不必在 shell 里拼字符串。

我把启动命令交给 systemd 托管，并设置 `Restart=always`，这样采集进程异常退出后能自动拉起，不会悄悄丢失事件。

`--filter` 可以叠加多个条件，它们之间是 AND 关系；如果只想看某个服务，把 `label` 换成 `com.docker.compose.service=api` 即可。

### 2.2 典型事件序列

下面是我从 JSONL 里截出来的四行真实事件，时间字段已经按秒对齐，便于还原容器重启的完整链路。

```text
{"Action":"start","Actor":{"Attributes":{"name":"order-api-1","com.docker.compose.service":"api"}},"time":1766907301}
{"Action":"oom","Actor":{"Attributes":{"name":"order-api-1","com.docker.compose.service":"api"}},"time":1766907420}
{"Action":"die","Actor":{"Attributes":{"name":"order-api-1","exitCode":"137","com.docker.compose.service":"api"}},"time":1766907421}
{"Action":"start","Actor":{"Attributes":{"name":"order-api-1","com.docker.compose.service":"api"}},"time":1766907423}
```

这段序列非常典型：先 `oom`，一秒后 `die`，退出码 137，再被 `restart: unless-stopped` 拉起，整个过程只用了两秒。

`137 = 128 + 9`，说明进程收到 SIGKILL 被强杀，最常见原因就是 cgroup 内存超限被内核 OOM Killer 干掉。

而 `143 = 128 + 15` 对应 SIGTERM，通常是 `docker stop` 正常停机，两者在排障时不能混为一谈，否则会把发布动作误判成崩溃。

| 退出码 | 信号含义 | 常见场景 | 排查动作 |
| --- | --- | --- | --- |
| 137 | SIGKILL（128+9） | 内存超限被 OOM 杀、强制 kill | 查 OOMKilled、memory limit 与进程 RSS |
| 143 | SIGTERM（128+15） | 正常停止、滚动发布 | 核对发布记录与停止宽限期 |
| 1 | 应用主动退出 | 配置错误、启动校验失败 | 看最后 100 行应用日志 |
| 139 | SIGSEGV（128+11） | 原生依赖崩溃 | 检查镜像架构与底层库版本 |

### 2.3 把时间线对齐

我把事件记录、发布单、监控告警放在同一张时间轴上，用容器名和 Compose 服务名做关联键。

还有一点容易忽略：`docker events` 是实时流，采集进程断掉期间的事件不会自动补写，所以一定要常驻落盘。

峰值时我们单个宿主机每分钟有 20 多条事件，JSONL 一天不到 50MB，保留两周成本很低，却能换取完整的故障现场。

## 三、容器资源指标的解读方法

事件流告诉我们「死过几次」，资源指标告诉我们「为什么撑不住」，两者必须合在一起看才有结论。

很多人执行 `docker stats` 只看第一屏的百分比，但瞬时读数波动极大，单次采样很容易把正常波动误判成瓶颈。

我在排查时会固定采样三次，分别记录 CPU、内存、PIDs 和网络，再把均值与峰值同时写进复盘记录。

### 3.1 看清 CPU 与节流

`docker stats` 中的 CPU% 以单核为 100%，如果一个容器限制 `cpus: 0.5`，长期跑在 50% 左右就说明已经顶到上限。

这时候即使宿主机还有空闲核，容器也会被 CFS 节流，表现为接口延迟抖动而整体 CPU 看起来并不高。

我会进 cgroup 目录读取 `cpu.stat`，重点看 `nr_throttled` 与 `throttled_usec` 是否持续增长，增长就说明限流已经发生。

如果只是应用自己忙但没被节流，应该去查热点线程和慢查询；如果 `nr_throttled` 持续上涨，优先评估调高 `cpus` 或降并发。

### 3.2 内存与 OOM 信号

`docker stats` 的 MEM USAGE 包含页缓存，并不等于进程真实占用的匿名内存，排查泄漏要结合 `docker inspect` 和 cgroup 计数。

判断是否发生过 OOM，直接看 `docker inspect -f '{{.State.OOMKilled}}' order-api-1`，返回 true 就说明被内核杀过。

线上我还遇到过 limit 设得太紧：2GiB 内存跑 8 个 worker，GC 峰值一来就触发 OOM，而平均使用率只有 62%，监控根本看不出来。

另一个误区是拿 `free` 命令看宿主机内存，宿主机有缓存和内外核共享，容器是否逼近上限只能看它自己的 limit 和 cgroup 数据。

### 3.3 采集命令与字段

```bash
docker stats --no-stream   --format 'table {{.Name}}	{{.CPUPerc}}	{{.MemUsage}}	{{.MemPerc}}	{{.PIDs}}	{{.NetIO}}'   order-api-1 order-worker-1

# 采样两次，间隔 2 秒，避免首次读数为 0 或尖峰
for i in 1 2; do
  date +%s
  docker stats --no-stream --format '{{.Name}} {{.CPUPerc}} {{.MemUsage}} {{.PIDs}}'
  sleep 2
done
```

`--no-stream` 适合脚本采集，否则命令会持续刷新；`--format` 支持 table 或直接输出一行文本。

注意第一次采样往往不准：Docker 需要两次读取 cgroup 计数才能算差值，所以脚本里至少要采两次再取平均。

如果容器没有设置 memory limit，MEM USAGE 后面不会显示 `/ 2GiB` 这样的上限，这时百分比参考意义有限。

| 指标 | 含义 | 警戒线 | 处理动作 |
| --- | --- | --- | --- |
| CPU% | 相对单核的使用率 | 持续超过 limit 的 85% | 查热点线程、评估调 cpus |
| Mem Usage / Limit | 含缓存的内存占用 | 超过 85% 且持续 5 分钟 | 查泄漏、调 limit、加 worker 上限 |
| PIDs | 容器内进程数 | 接近 pids_limit 的 80% | 查僵尸进程与线程泄漏 |
| NetIO | 累计收发流量 | 速率突增或持续高位 | 查外部调用、重试风暴与日志上报 |

## 四、Compose 资源限制配置

定位到资源瓶颈后，下一步是把限制和健康检查写进 Compose 文件，并纳入版本管理。

没有 limit 的容器会和其他服务抢资源，一个内存泄漏的批处理任务就能把整台宿主机拖垮。

我一般先给保守上限，再用压测逐步调整，而不是一次性把内存和 CPU 开到宿主机规格，避免掩盖泄漏问题。

### 4.1 资源与重启策略

```yaml
services:
  api:
    image: order-api:1.4.2
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 1536M
        reservations:
          cpus: "0.25"
          memory: 512M
    pids_limit: 256
    stop_grace_period: 25s
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=2)"]
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 20s
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

Compose v2 的 `docker compose up` 会读取 `deploy.resources.limits`，不必启用 Swarm；老版本或特殊环境才用 `mem_limit`。

`cpus: "1.0"` 和 `memory: 1536M` 要按压测结果给，不要照抄宿主机规格；reservations 主要给调度参考，单机场景影响不大。

`stop_grace_period: 25s` 要略小于编排层或脚本的强制 kill 时间，给应用留出发送 SIGTERM 后优雅退出的窗口。

### 4.2 健康检查参数设置

健康检查决定容器是 healthy 还是 unhealthy，但 Compose 不会仅因为 unhealthy 就自动重启，除非配了依赖条件或外部巡检。

`start_period: 20s` 很关键，给慢启动应用留出宽限，这段时间内探测失败不计入 retries，避免刚启动就被误判。

探测接口要轻量，只检查进程与关键依赖连通性，不要在里面做全量查询，否则健康检查本身会把服务打慢。

`interval` 和 `timeout` 也不宜太激进，10 秒间隔、3 秒超时是我们线上比较稳的组合，探测失败 3 次才标 unhealthy。

### 4.3 镜像内置健康检查

把健康检查写在 Dockerfile 里，所有基于该镜像的 Compose 环境都能继承；需要差异化参数时再在 Compose 中覆盖。

```dockerfile
FROM python:3.12-slim
ENV PYTHONDONTWRITEBYTECODE=1     PYTHONUNBUFFERED=1
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN useradd -u 10001 -r -s /bin/false appuser
USER 10001
HEALTHCHECK --interval=10s --timeout=3s --start-period=20s --retries=3   CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=2)" || exit 1
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "2"]
```

`PYTHONDONTWRITEBYTECODE` 与 `PYTHONUNBUFFERED` 是两个低成本参数，前者减少容器层文件写入，后者保证日志实时刷出。

镜像内健康检查适合作为默认值，Compose 中的健康检查适合按环境覆盖，比如测试环境把超时放宽到 5 秒。

`--workers 2` 只是示例，worker 数量要和内存 limit 一起估算，每个 worker 的内存峰值乘以数量不能超过容器上限的 80%。

## 五、把统计指标接入监控脚本

靠人肉敲 `docker stats` 只能救火，要把采样、告警和历史查询固定下来，才能在故障前拿到提前量。

我用的方案很轻：cron 每 15 秒跑一次采样脚本，写 JSONL，再由 Prometheus textfile 或日志采集器接走。

这样做的成本几乎为零，适合没有 cAdvisor 和完整可观测体系的小团队，也能为后续迁移留下统一字段。

### 5.1 采样脚本实现

```python
import json, subprocess
from datetime import datetime, timezone
from pathlib import Path

OUT = Path("/var/log/docker/stats.jsonl")

def sample(services):
    cmd = ["docker", "stats", "--no-stream", "--format", "{{json .}}", *services]
    ts = datetime.now(timezone.utc).isoformat()
    rows = subprocess.check_output(cmd, text=True).splitlines()
    with OUT.open("a", encoding="utf-8") as f:
        for line in rows:
            r = json.loads(line)
            f.write(json.dumps({"ts": ts, "name": r["Name"],
                "cpu_pct": float(r["CPUPerc"].rstrip("%")),
                "mem": r["MemUsage"], "pids": int(r["PIDs"])}) + "\n")

if __name__ == "__main__":
    sample(["order-api-1", "order-worker-1"])
```

脚本用 `subprocess.check_output` 调 CLI，优点是零依赖，缺点是每 15 秒起一次进程，容器数量大时会有开销。

宿主机有 20 个以上容器时，建议改成读 cgroup v2 的 `memory.current`、`cpu.stat`，或者直接用 cAdvisor 暴露指标。

样例里 `mem` 保留原始字符串不是最优雅的做法，但排查时一眼能看到 `3.2GiB / 4GiB`，比纯字节数更直观。

### 5.2 阈值与告警策略

```json
{
  "rules": [
    {"name": "container_cpu_high", "expr": "avg_over_time(container_cpu_pct[5m]) > 85", "for": "3m", "severity": "warning"},
    {"name": "container_mem_high", "expr": "container_mem_ratio > 0.90", "for": "2m", "severity": "warning"},
    {"name": "container_oom_killed", "expr": "increase(container_oom_total[10m]) > 0", "for": "0m", "severity": "critical"},
    {"name": "container_restart_loop", "expr": "increase(container_restarts_total[10m]) >= 3", "for": "0m", "severity": "critical"}
  ]
}
```

CPU 和内存阈值都加了 `for` 持续时间，避免批处理任务的瞬时尖峰造成告警风暴。

OOM 与重启循环直接定成 critical，因为这两类事件通常已经影响请求成功率，不需要再等五分钟。

所有告警都带容器名与服务标签，值班同学收到通知后可以直接定位到 Compose 服务，而不是先去翻项目列表。

### 5.3 历史数据查询

```sql
SELECT service,
       date_trunc('minute', ts) AS minute,
       round(avg(cpu_pct), 1) AS avg_cpu,
       round(max(mem_bytes) * 100.0 / max(mem_limit), 1) AS peak_mem_pct,
       max(restarts) AS restarts
FROM container_stats
WHERE ts >= now() - interval '30 minutes'
GROUP BY service, date_trunc('minute', ts)
HAVING max(mem_bytes) * 100.0 / max(mem_limit) > 80
    OR avg(cpu_pct) > 80
ORDER BY minute DESC
LIMIT 50;
```

这份 SQL 用于事后复盘，按分钟聚合找峰值；如果使用 SQLite，把 `date_trunc` 换成 `strftime('%Y-%m-%d %H:%M', ts)` 即可。

我们更关注「峰值内存比例 + 重启次数」同时出现的分钟段，这通常就是故障起点。

查询结果保留 30 天足够支撑复盘，采样周期 15 秒时单容器一天约 5760 行，存储压力可控。

## 六、高频故障模式对照分析

把事件流、资源指标和业务现象放在一起看，大多数 Compose 故障都能落到几类固定模式里。

下面这张表是我们团队整理的高频对照表，值班时先按「现象」找行，再验证「事件/指标」列。

| 现象 | 事件流线索 | stats 线索 | 根因 | 处理动作 |
| --- | --- | --- | --- | --- |
| 接口偶发 502/504，容器显示 Up | 没有 die，只有频繁 start/restart | CPU 接近 limit | CFS 节流或线程池打满 | 调 cpus、降并发、查慢查询 |
| 容器每隔几分钟重启一次 | die exitCode=137，伴随 oom | 内存在 limit 附近锯齿波动 | 内存 limit 过紧或泄漏 | 调 memory、限制 worker、修泄漏 |
| 服务启动后立即退出 | die exitCode=1 | 几乎无资源使用 | 配置缺失或迁移失败 | 看启动日志、检查 env 与挂载 |
| 宿主机磁盘告警、容器写入失败 | 容器反复 unhealthy | 资源正常但磁盘 IO 高 | json-file 日志无限增长 | 配 max-size/max-file、清日志 |
| 部署后部分请求 404 | 新容器 start，旧容器 die 143 | 无明显资源异常 | 滚动发布期间路由未就绪 | 补 readiness 探针、调启动顺序 |

第一类 CPU 节流最隐蔽：容器既没挂也没 OOM，只是每秒能用的 CPU 时间被限额切碎，P99 延迟就会明显抬头。

第二类 OOM 重启会形成恶性循环：容器重启后缓存全冷，流量瞬间打进来，内存更快冲到上限，最终每两分钟循环一次。

第四类日志膨胀在我们项目里真实发生过：默认 json-file 不旋转，一次调试日志刷了 46GB，把宿主机根分区写满。

第五类问题出在发布期间：新容器进程起来了但路由还没注册，事件流看起来正常，实际上旧容器被摘除后请求出现短暂 404。

把这些模式写成对照表的好处是，新人值班也能在两分钟内判断该调资源还是该看代码，不必从零开始猜。

## 七、六个高频坑与规避建议

下面六个坑都是我在 Compose 排障和改造里踩过的，单看都不复杂，但在凌晨的告警声里很容易做错判断。

| 序号 | 高频坑 | 后果 | 规避建议 |
| --- | --- | --- | --- |
| 1 | 只看 docker compose ps 就判断服务正常 | 忽略重启循环与线程池耗尽 | 同时查 RestartCount、健康状态和事件流 |
| 2 | 用 docker stats 单次读数做容量判断 | 首次采样偏差大，误判瓶颈 | 至少采样两次，间隔 2 至 5 秒再取均值 |
| 3 | 事件采集脚本不常驻，故障后补查 | 断线期间事件丢失，时间线断裂 | 常驻落盘 JSONL，保留 14 天并接入日志平台 |
| 4 | 把内存 limit 设成峰值平均值 | 正常 GC 波动就触发 OOM | 按 P99 峰值预留 30% 余量并压测验证 |
| 5 | 忘记配置日志轮转 | 磁盘写满导致容器整体异常 | 显式设置 max-size 10m、max-file 3 |
| 6 | 健康检查接口里做重查询 | 探针本身拖慢服务甚至打挂数据库 | 独立轻量 /health，只检查进程与关键端口 |

这六个坑里，最值得写成检查项的是第 1 条和第 4 条，因为它们在低负载测试环境里几乎不会暴露。

我现在的习惯是：任何新服务上线前，先用 `stress-ng` 或压测工具把容器压到 limit，观察事件流是否出现 oom 或 throttled。

只有看到容器在压力下的真实反应，内存和 CPU 的数字才算有依据，否则都只是拍脑袋。

补充一个容易忽略的细节：宿主机时间同步也要检查，事件时间戳和监控时间戳偏差超过两分钟，时间线就会对不上。

## 八、上线前检查清单与总结

每次新增或修改 Compose 服务，我都会对着下面这份清单逐项确认，宁可上线前多花十分钟。

- [ ] 所有服务都设置了 `cpus`、`memory` 与 `pids_limit`，且经过压测验证。
- [ ] `restart` 策略明确，关键服务使用 `unless-stopped` 或 `on-failure:5`。
- [ ] 健康检查覆盖 `/health`，`start_period` 大于应用最慢启动时间。
- [ ] `stop_grace_period` 与应用优雅退出时间匹配，避免直接 SIGKILL。
- [ ] 日志驱动配置了 `max-size` 与 `max-file`，并确认宿主机磁盘告警阈值。
- [ ] 事件采集进程由 systemd 或 sidecar 托管，异常退出能自动拉起。
- [ ] `docker stats` 采样进入监控，CPU、内存比例、PIDs 均有告警规则。
- [ ] OOM 与高频重启配置 critical 告警，通知里带有 Compose 服务名。
- [ ] 保留至少一份故障复盘模板，记录事件流时间线与资源曲线。
- [ ] 发布窗口内有人值守，滚动发布前确认健康检查与回滚镜像。

回头看那次凌晨故障，根因并不复杂：API 内存 limit 只有 2GiB，但压测后新增的缓存没有评估，GC 峰值直接顶到上限。

如果当时 `docker events` 常驻落盘、`RestartCount` 有告警，我们能在第一分钟就定位到 OOM，而不是先怀疑数据库二十分钟。

工具本身不复杂，难的是把它们变成固定动作：事件流看时间线，stats 看瓶颈，最后再回到业务日志找根因。

把这三步固化成脚本和清单后，同类故障的平均定位时间从 40 分钟降到了 8 分钟，这才是这次排障最大的收获。
