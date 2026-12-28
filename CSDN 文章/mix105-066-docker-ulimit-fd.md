# Docker 文件句柄与内核参数实战：sysctl 调优与高并发排障

> 晚高峰 8 点 42 分，支付网关在 12,000 QPS 下突然刷屏 `accept4() failed (24: Too many open files)`。
> 我们排查了连接池、内核队列和日志盘，最后才发现容器里的 `nofile` 只有 1024，宿主机配好的 sysctl 根本没传进去。
> 这篇文章复盘我从那次故障总结出的 Docker 句柄限制链路、sysctl 调优取舍、巡检脚本与上线检查清单，帮你少走弯路。

## 一、一次句柄耗尽事故复盘

### 1.1 凌晨两点的告警现场

2025 年 11 月 18 日 20:42，支付网关压测流量从 3,000 QPS 拉到 12,000 QPS 只用了 40 秒。大盘上 P99 延迟从 78ms 飙到 4.6s，仅 5 秒后，Nginx 对 3 台 payment-api 实例的健康检查连续超时，实例逐一被摘除，支付链路在 90 秒内雪崩。

我第一时间登录节点，CPU 只有 34%，内存 61%，磁盘 IO 平稳，直觉告诉我不是算力打满。翻看容器日志看到熟悉的 `EMFILE`，但让我意外的是，宿主机 `limits.conf` 明明配了 65535，`fs.file-max` 也有 200 万，容器里依旧报句柄不足。

值班同学第一反应是调大 Nginx 的 `worker_connections`，结果后端连日志都写不进去，健康检查端口也无法 `accept`。突破口是进入容器执行 `cat /proc/1/limits`，`Max open files` 一栏赫然写着 `1024 1048576`，软上限只有 1024，硬上限再大也没用。

### 1.2 现场指标与误判原因

下面这段日志来自当晚 Nginx 节点和 payment-api 容器，两个组件同时出现 `accept4` 失败与日志文件打不开，这是典型的进程级 FD 耗尽特征。

```text
# nginx-ingress 节点 20:42:11 日志片段
2025-11-18 20:42:11 [alert] 12#12: *884210 accept4() failed (24: Too many open files)
2025-11-18 20:42:11 [error] 12#12: *884211 open() "/var/log/nginx/access.log" failed (24: Too many open files)
2025-11-18 20:42:12 [error] 15#15: *884233 upstream timed out (110: Connection timed out) while connecting to upstream
# payment-api 容器内进程 stderr
{"level":"error","ts":"2025-11-18T20:42:13.204Z","msg":"accept tcp 0.0.0.0:8080: accept4: too many open files"}
```

回看监控，20:41 到 20:43 之间有 4 个明显异常：容器 FD 冲到 1024 后走平，`ss -s` 显示 TIME-WAIT 从 1.4 万涨到 3.8 万，`/proc/sys/fs/file-nr` 第一列从 18 万涨到 41 万，Nginx 的 `ListenOverflows` 开始激增，但这些信号分散在两套监控里没有串联。

临时止血并不复杂：先把网关上游权重切到备用实例，再把 payment-api 的 nofile 从 1024 提到 65535 并重启容器，3 分钟后 P99 回落到 95ms，随后才进入根因复盘。

另一个误判点是 `lsof -p` 在故障时跑了整整 18 秒才返回。我们一度以为是节点卡死，实际是高频遍历 `/proc` 与日志盘抖动叠加导致。事后团队立了一条规矩：高峰期禁止直接跑完整 `lsof`，改用轻量目录计数。

## 二、容器内 ulimit 限制真相

### 2.1 三个容易混淆的限制值

很多工程师把 `ulimit -n`、`fs.file-max` 和 `fs.nr_open` 混为一谈，其实三者分属不同层级。`ulimit -n` 对应 RLIMIT_NOFILE，限制单个进程能打开的 FD 总数，包含 socket、管道、epoll 实例、普通文件与动态库句柄。

`fs.nr_open` 是内核级单进程可分配 FD 的绝对上限，任何进程的 hard limit 都不能超过它。常见内核默认值是 1048576，若编排文件写了更大的 hard 值，启动阶段就会报错，或者被运行时静默截断。

`fs.file-max` 则是整台宿主机所有进程加起来的全局 FD 上限。它不会出现在容器 `/proc/sys/fs/file-max` 的可写列表里，也绝不可能靠 `docker run --sysctl fs.file-max=...` 修改成功。

### 2.2 权限与命名空间边界

Docker 的 `--sysctl` 只允许设置具备命名空间隔离能力的参数，内核白名单主要是 `net.*` 及少量 `kernel.*`、`fs.mqueue.*`、`vm.*`。像 `fs.file-max`、`fs.nr_open`、`fs.inotify.*` 都是宿主机全局参数，在容器里改要么提示 `Read-only file system`，要么被 Docker 直接拒绝。

另外要分清软限制与硬限制：普通进程只能把软限制调到硬限制以内，调高硬限制需要特权或编排平台注入。不少脚本只改了软限制，换台宿主机启动后立刻又被打回原形。

还有一个隐蔽的坑是 inotify 配额按宿主机 UID 共享。容器默认以 root 运行，即便日志采集器、代码热更新、文件同步分别跑在 6 个不同容器里，它们累计消耗的 `max_user_instances` 都记在宿主机 root 头上，默认 128 很快见底。

我把容器内参数生效的因果关系画成一张图，排查时先分清是进程级、命名空间级还是宿主机全局级，能少一半试错成本。

```mermaid
flowchart TD
    A["客户端高并发短连接 12000 QPS"] --> B["Nginx 上游未复用长连接"]
    B --> C["后端容器 FD 持续增长"]
    C --> D{"是否达到 nofile 软限制?"}
    D -- "否" --> E["正常处理请求"]
    D -- "是" --> F["accept4 返回 EMFILE"]
    F --> G["健康检查超时/被摘流"]
    G --> H["剩余实例雪崩"]
    H --> I["调整 ulimit 与内核参数复盘"]
```

## 三、宿主机与容器限额链路

### 3.1 五层限制如何逐级传递

容器不是独立虚拟机，它的 PID 1 由 runc 创建，最终仍受宿主机内核对 `task_struct` 的约束。整条链路从内到外有五层：容器进程软硬限制、Compose 或 `--ulimit` 声明、dockerd 默认 ulimit、systemd 给 dockerd 的 `LimitNOFILE`，以及宿主机 `fs.file-max`。

实际生效的软限制取声明值与硬限制的较小值，硬限制又受 `fs.nr_open` 约束，而所有进程分配总和不能突破 `/proc/sys/fs/file-nr` 第三列。只要链路上任意一处焊死在 1024，下面配得再大都没用。

| 配置层级 | 典型配置方式 | 作用范围 | 常见默认或误区 | 实战建议 |
|---|---|---|---|---|
| 宿主机全局上限 | `sysctl.d` 中设置 `fs.file-max` | 整台宿主机内核 | 低配机器仅几十万 | 设为单机峰值 FD 的 2 倍左右 |
| 进程创建硬顶 | `sysctl.d` 中设置 `fs.nr_open` | 宿主机所有进程 | 盲目调到千万级易告警 | 保持 1048576 即可 |
| Docker Daemon 默认 | `daemon.json` 的 `default-ulimits` | 未显式声明的容器 | 手工启动 dockerd 常继承 1024 | 统一设为 65535 与 1048576 |
| 单容器编排声明 | Compose 的 `ulimits.nofile` | 指定业务容器 | 只写 soft 不写 hard 会截断 | 软硬同时显式声明 |
| 容器 PID 1 实测值 | `/proc/1/limits` | 容器内全部子进程 | Dockerfile 里 `ulimit` 不持久 | 启动后进容器实测核验 |

### 3.2 宿主机侧查看与核验

在触碰任何配置前，我习惯先采集宿主机和容器的现状快照。这套命令整理成了排查卡，现场直接执行，能快速确认是 Dockerd 默认值偏低，还是某个业务进程真的在泄漏句柄。

```bash
# 1. 宿主机全局句柄使用量：已分配 / 空闲槽位 / 最大值
cat /proc/sys/fs/file-nr
sysctl fs.file-max fs.nr_open vm.max_map_count

# 2. 查看 dockerd 继承的句柄上限
systemctl show docker.service -p LimitNOFILE

# 3. 进入目标容器核对 1 号进程与实际业务进程
docker exec payment-api sh -c 'cat /proc/1/limits | grep -E "Max open files|Max processes"'
docker exec payment-api sh -c 'cat /proc/$(pgrep -o payment-api)/limits'
```

核验时一定要看目标业务进程的 `/proc/<pid>/limits`，而不仅是容器 1 号进程。我们曾遇到镜像用 shell 脚本拉起 Java，PID 1 是 `/bin/sh`，排查时查到的 open files 与业务实际值不一致，必须按真实业务 PID 核对。

排查时我还会顺手对比 `docker inspect` 里的 `HostConfig.Ulimits` 与容器内 `/proc/1/limits`，两者不一致通常意味着编排文件未生效、服务复用了旧容器，或者入口脚本覆盖了环境。

另外，`fs.file-nr` 第一列是已分配，第二列是理论上空闲的已分配槽位，真正的打开数是第一列减第二列。老文档常让人直接看第一列，在低负载时偏差不大，高并发下用差值计算使用率才准确。

## 四、sysctl 核心参数取舍表

### 4.1 句柄类内核参数调优

先明确原则：宿主机全局参数做保底，容器进程参数按业务 QPS 和连接模型计算，绝不搞全集群一刀切。以单机 4 核 16G、部署 18 个容器为例，单容器峰值 FD 实测约 1.9 万，总和约 34 万，所以我把 `fs.file-max` 设为 2,097,152，留足余量。

`fs.nr_open` 我维持默认的 1048576，没有往 4194304 盲调。原因有三点：过大的单进程 hard limit 在内存吃紧时增加句柄表管理开销；部分老版本运行时重启阶段对超大值有兼容告警；单容器设 1048576 已远超业务需求，没必要继续加码。

inotify 是我后来专门补进基线的参数组。现在大量 Python、Node.js 服务依赖文件监控，加上每台宿主机跑 12 个日志 sidecar，把 `max_user_watches` 设为 524288、`max_user_instances` 设为 1024 后，`inotify_init1` 报错彻底消失。

| 参数名 | 常见默认值 | 推荐生产值 | 生效范围 | 主要取舍与风险 |
|---|---|---|---|---|
| `fs.file-max` | 9223372036854775807 或 65536 | 2097152 | 宿主机全局 | 只防内核级耗尽，不限单进程 |
| `fs.nr_open` | 1048576 | 1048576 | 宿主机全局 | 必须大于进程 hard limit |
| `fs.inotify.max_user_instances` | 128 | 1024 | 按宿主机 UID 计 | 容器共享 root UID 易打满 |
| `net.core.somaxconn` | 4096（旧内核 128） | 32768 | 网络命名空间 | 需应用 listen backlog 同步调大 |
| `net.ipv4.tcp_max_syn_backlog` | 1024 或 4096 | 16384 | 网络命名空间 | 需配合全连接队列一起评估 |
| `net.ipv4.ip_local_port_range` | 32768 60999 | 10240 65000 | 网络命名空间 | 扩大端口池，避开低端口保留区 |
| `net.ipv4.tcp_tw_reuse` | 0 | 1 | 网络命名空间 | 仅对客户端主动连接有效 |

### 4.2 网络队列与端口取舍

句柄打满之后，下一道常见瓶颈是内核网络队列。`net.core.somaxconn` 控制全连接队列长度，`net.ipv4.tcp_max_syn_backlog` 控制半连接队列，两者都必须不小于应用层 listen backlog。Go 服务、Nginx `backlog` 与 Tomcat `accept-count` 要同步放大，只改 sysctl 不改应用等于白改。

短连接场景最容易被忽视的是临时端口范围。默认 `32768 60999` 只有约 2.8 万个端口，后端频繁建连时 TIME-WAIT 很快吃满，出现 `Cannot assign requested address`。我把它扩到 `10240 65000`，同时开 `tcp_tw_reuse=1`，并把上游改为 HTTP Keep-Alive，治本还在长连接复用。

我特别提醒不要照抄十年前博客里的 `net.ipv4.tcp_tw_recycle=1`。该参数在 Linux 4.12 之后已被移除，在 NAT 网络下开启还会导致大量丢包，生产环境请直接放弃这个选项。

```ini
# /etc/sysctl.d/99-docker-fd.conf
# 全局句柄天花板：不小于单机所有容器 nofile 之和的 1.5 倍
fs.file-max = 2097152
fs.nr_open = 1048576

# 文件监控句柄：容器共享宿主机 UID 配额，按容器数放大
fs.inotify.max_user_watches = 524288
fs.inotify.max_user_instances = 1024

# 连接队列与短连接端口回收
net.core.somaxconn = 32768
net.core.netdev_max_backlog = 16384
net.ipv4.tcp_max_syn_backlog = 16384
net.ipv4.ip_local_port_range = 10240 65000
net.ipv4.tcp_tw_reuse = 1
net.ipv4.tcp_fin_timeout = 15
net.ipv4.tcp_max_tw_buckets = 262144
```

## 五、Compose 与启动参数落地

### 5.1 镜像层不要写死 ulimit

很多教程推荐在 Dockerfile 里写 `RUN ulimit -n 65535`，这在工程上完全无效。Dockerfile 每条 `RUN` 都在独立中间层容器执行，shell 里的 ulimit 只影响当前子 shell，既不会写进镜像文件，也不会传给 `ENTRYPOINT`。

正确做法是镜像只负责基础运行时、非 root 用户与信号转发，把进程限额交给编排层注入。这样同一份镜像在开发、预发、生产能按机器规格灵活配置，不必为了改个句柄数重新打镜像。

```dockerfile
FROM openjdk:17-jdk-slim AS runtime
# 只准备基础环境，不在 RUN 层执行 ulimit（层隔离会失效）
RUN groupadd -r app && useradd -r -g app -u 10001 app \
    && mkdir -p /var/log/payment /tmp/app \
    && chown -R app:app /var/log/payment /tmp/app

USER 10001
EXPOSE 8080
# 用 exec 形式确保业务进程成为 PID 1，正确收信号并继承限额
ENTRYPOINT ["/usr/local/bin/tini", "--", "/app/start-payment.sh"]
```

我还要求业务进程必须前台运行，禁止 `nohup java -jar &` 这类写法。后台启动会让 PID 1 变成 shell，容器停止时无法优雅关闭连接，句柄来不及释放就被强杀，反而加剧连接抖动。

### 5.2 编排文件的参数写法

Docker Compose 通过 `ulimits.nofile` 同时声明 soft 与 hard 是最清晰的方式。下面是线上 payment-api 的脱敏片段，关键点是软硬限制一并写全，并且只放行可隔离的网络命名空间 sysctl。

```yaml
services:
  payment-api:
    image: registry.internal/payment-api:2.14.3
    ulimits:
      nofile:
        soft: 65535
        hard: 1048576
      nproc: 65535
    sysctls:
      net.core.somaxconn: 32768
      net.ipv4.tcp_max_syn_backlog: 16384
      net.ipv4.tcp_tw_reuse: 1
      net.ipv4.ip_local_port_range: "10240 65000"
    deploy:
      resources:
        limits:
          memory: 2g
```

如果用 `docker run` 手动启动，需要显式传入 `--ulimit nofile=65535:1048576`。在 Kubernetes 集群里，安全网络参数要通过 kubelet 的 `--allowed-unsafe-sysctls` 或 Pod Security 白名单放行，否则创建 Pod 时直接失败。

上线前我还会检查 `docker info` 中的默认 ulimits，并用 `cat /proc/$(pidof dockerd)/limits` 核对守护进程自身继承值，防止某次 systemd 升级把 `LimitNOFILE` 重置成 65536。

`daemon.json` 的 `default-ulimits` 应作为兜底而非唯一依赖。核心业务全部在编排文件显式写明，只有测试实例和临时任务依赖守护进程默认值，这样即使有人手工改过节点 Docker 配置，线上限额也保持一致。

## 六、故障指标采集与诊断脚本

### 6.1 Python 句柄巡检脚本

线上不能等报错才看 FD。我写了一个轻量巡检脚本，每 30 秒由 sidecar 或宿主机 cron 执行一次，只读 `/proc/<pid>/limits` 和 `/proc/<pid>/fd` 目录项数量，不解析符号链接，单次耗时不到 3 毫秒。

```python
#!/usr/bin/env python3
import os, re, time, pathlib

def count_fds(pid: int) -> int:
    return sum(1 for _ in os.scandir(f"/proc/{pid}/fd"))

def max_fds(pid: int) -> tuple[int, int]:
    txt = pathlib.Path(f"/proc/{pid}/limits").read_text()
    m = re.search(r"Max open files\s+(\S+)\s+(\S+)", txt)
    return tuple(int(x) if x.isdigit() else -1 for x in m.groups())

if __name__ == "__main__":
    pid = int(os.environ.get("TARGET_PID", "1"))
    used = count_fds(pid)
    soft, hard = max_fds(pid)
    ratio = used / soft if soft > 0 else 0
    print(f"pid={pid} fd_used={used} soft={soft} hard={hard} usage={ratio:.1%}")
```

需要说明的是，`os.scandir` 返回目录项时无需 `stat` 目标文件即可计数，比 `lsof` 快两个数量级。在 2 万 FD 规模下，`lsof` 往往要 300ms 以上，并在高并发时引发锁争用，而 `scandir` 通常只有几毫秒。

权限也要注意：普通容器用户只能读自身 PID 命名空间。我们的巡检统一在宿主机以只读方式采集，或由容器内业务自采并暴露指标，避免为监控给容器开放过宽的宿主权限。

### 6.2 告警规则与指标阈值

阈值不能拍脑袋写 90%。结合过去三个月的峰值曲线，我们设了两级告警：`fd_used / nofile_soft >= 70%` 触发 Warning，持续 5 分钟 >= 85% 触发 Critical，同时辅以宿主机 `file-nr` 使用率超 65% 和 TIME-WAIT 超 6 万条。

```json
{
  "host": "prod-node-17",
  "timestamp": "2025-11-18T20:42:11+08:00",
  "container": "payment-api",
  "pid": 24891,
  "fd_used": 18640,
  "nofile_soft": 65535,
  "nofile_hard": 1048576,
  "host_file_nr": {
    "allocated": 412880,
    "max": 2097152
  },
  "tcp_tw_count": 38120,
  "ephemeral_port_range": [10240, 65000],
  "alert": "FD_USAGE_ABOVE_70_PERCENT"
}
```

为什么是 70% 与 85% 两档？短连接突发时 FD 斜率极陡，从 70% 冲到 100% 可能只有 12 秒，留出提前量才有机会自动扩容或切流。预警事件里附带容器实际生效的 `nofile_soft`，能避免配置改过却没生效的盲区。

配合 cAdvisor 或 node_exporter 时，要重点看 `node_filefd_allocated` 和 `node_filefd_maximum`，并确认采集周期不超过 15 秒。我们曾因 Prometheus 抓取间隔设为 60 秒，错过一次 20 秒的瞬时打满，最终靠 Nginx 错误日志才发现。

### 6.3 Nginx 句柄配套配置

边缘 Nginx 往往最先撞线，因为每个下游连接和日志文件都占 FD。我的模板坚持显式写 `worker_rlimit_nofile`，并且令 `worker_connections` 不超过它的一半，给静态文件、上游连接与日志预留余量。

```nginx
worker_processes auto;
worker_rlimit_nofile 65535;
events {
    use epoll;
    worker_connections 32768;
    multi_accept on;
}
http {
    upstream payment_backend {
        server 10.20.3.11:8080 max_fails=3 fail_timeout=10s;
        server 10.20.3.12:8080 max_fails=3 fail_timeout=10s;
        keepalive 256;
        keepalive_requests 10000;
        keepalive_timeout 65s;
    }
    server {
        listen 80 reuseport backlog=16384;
        location /api/ {
            proxy_http_version 1.1;
            proxy_set_header Connection "";
            proxy_pass http://payment_backend;
        }
    }
}
```

这套配置里有两个容易漏配的点：`proxy_http_version 1.1` 必须搭配 `Connection ""` 才能启用 upstream keepalive，缺一个都会退回短连接；`listen ... backlog=16384` 要与内核 `somaxconn` 对齐，防止握手在队列被丢。

日志按天切割时，一定要配 `logrotate` 的 `copytruncate` 或发送 `USR1` 信号重开文件。若只做 rename，Nginx 仍抓着旧 inode 写，新文件句柄不断累积且不释放，看起来像内存泄漏，实际是轮转姿势错误。

## 七、六个高频坑与实战复盘

### 7.1 六个高频踩坑对照表

这次事故收尾后，我把团队过去一年在 40 多套 Docker 环境踩过的句柄坑梳理成六条。每一条都至少在生产或压测环境亲眼见过一次，不是纸上谈兵。

| 序号 | 高频坑 | 典型表现 | 根因说明 | 修复动作 |
|---|---|---|---|---|
| 1 | Dockerfile 写 `ulimit -n` | 构建成功但运行仍 1024 | 每层独立 shell，不持久化 | 改到 Compose 或 entrypoint |
| 2 | 只调 soft 不调 hard | `ulimit -n 65535` 报错 | hard 低于目标值 | 软硬同设且 hard≤fs.nr_open |
| 3 | 容器内改 `fs.file-max` | 报 Read-only file system | `fs.*` 非命名空间参数不可写 | 在宿主机 sysctl.d 统一配置 |
| 4 | 盲设 nofile=1048576 | 老 C 服务 select 崩溃 | FD_SETSIZE 固定为 1024 | 先确认 poll/epoll 再放大 |
| 5 | 忽视 inotify 配额 | 日志 agent 间歇崩溃 | 按宿主机 UID 共享计数 | 放大 max_user_instances |
| 6 | 高频跑 lsof 监控 | 监控后延迟翻倍 | 遍历大量 `/proc` 开销大 | 改读 `/proc/<pid>/fd` 计数 |

其中最值得展开的是第 4 条：早期一个 C 语言计费组件内部用 `select()` 处理连接，把 `nofile` 从 1024 直接改成 65535 后，程序在 1024 个 FD 之后越界崩溃。正确做法是先查代码是否依赖 `select` 与 `FD_SETSIZE`，再决定迁移到 `epoll` 还是按需设置单项上限。

### 7.2 故障现象快速定位表

线上真正出事时，留给排障的时间通常只有几分钟。我按第一现场能看到的报错整理了一张定位表，把现象、关键指标、根因和第一条命令对应起来，值班同学按图索骥即可。

| 报错或现象 | 关键观察指标 | 常见根因 | 优先排查命令 |
|---|---|---|---|
| `accept4() failed (24)` | 容器 `/proc/1/limits` | nofile 软限制过低 | `docker exec ... cat /proc/1/limits` |
| `open() ... failed (24)` | 日志目录 FD 数 | 日志未轮转或句柄泄漏 | `ls /proc/<pid>/fd \| wc -l` |
| `inotify_init1: Too many` | `max_user_instances` | 多容器共享 UID 耗尽配额 | `sysctl fs.inotify.max_user_instances` |
| 建连卡顿且端口不足 | `ss -s` 的 TIME-WAIT | 临时端口耗尽 | `ss -tan state time-wait \| wc -l` |
| 上游超时且 CPU 很低 | `somaxconn` 与 SYN 队列 | 全连接队列溢出 | `nstat -az TcpExtListenOverflows` |

这张表的顺序也很重要：先看容器限额，再看宿主机全局，最后看连接状态。很多新人一上来查 `ss -s`，看到 TIME-WAIT 高就以为是内核问题，却忽略容器 `nofile` 只有 1024 这个更底层的事实。

## 八、上线前检查清单与收尾

### 8.1 上线前检查清单

为了避免再次出现“宿主机配好了、容器没生效”的尴尬，我把所有检查项固化到发布流水线的预检阶段，不通过就不允许滚动更新：

- 宿主机 `/etc/sysctl.d/99-docker-fd.conf` 已落盘并执行 `sysctl --system`，重启后值保持不变；
- `fs.file-max >= 2,097,152`，`fs.nr_open >= 1,048,576`，`inotify.max_user_instances >= 1024`；
- 容器 `ulimits.nofile.soft` 与 `hard` 均显式声明，软限不低于峰值 FD 的 1.5 倍；
- 发布后在目标容器执行 `cat /proc/1/limits`，确认 `Max open files` 不是 1024 且符合预期；
- 网关与业务应用已开启长连接复用，临时端口范围扩至 `10240 65000`，禁用 `tcp_tw_recycle`；
- 巡检脚本覆盖 FD 使用率 70% 与 85% 双阈值，采集周期不超过 15 秒，日志轮转只用 `copytruncate` 或 `USR1`；
- 压测流量至少拉到线上峰值的 1.5 倍，观察 `file-nr`、`ListenOverflows` 与 `fd_used` 曲线稳定无毛刺。

### 8.2 调优收尾与长期维护

完成改造后，我们重新做了 18,000 QPS 压测：单容器峰值 FD 18,640，占软限 65,535 的 28.4%；宿主机全局 FD 峰值 41.2 万，占 `fs.file-max` 的 19.6%；P99 延迟稳定在 92ms，持续压测 2 小时没有再出现 `EMFILE`。

内核参数调优不是一劳永逸，后面每次扩容节点、新增服务、升级运行时版本，我都会重跑一轮基线对比。所有参数基线统一纳入 Git 版本管理，任何调优都必须经过评审并留存压测记录。尤其改成非 root 多 UID 后，inotify 配额会从 root 单桶拆成多桶，看起来余量变多，但某个 UID 下的业务仍可能单独打满。

最后给一句实在的建议：`ulimit` 是防线，`sysctl` 是地基，真正决定高并发上限的仍是应用侧连接复用、优雅关闭与可观测性。把参数配对只是让系统不掉链子，把代码和监控做好才能让系统跑得稳。
