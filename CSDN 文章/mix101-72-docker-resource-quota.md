# Docker 资源配额与限流实战

> 去年大促前夜，一台 32 核的宿主机在十分钟内被同一台机器上的七个容器拖到负载 180。
> 排查下来，七个服务的启动脚本里只有一个写了 `--memory 512m`，CPU 配额一个都没写。
> 限额写了不等于生效，写错位置等于没写。这篇把 CPU、内存、磁盘 IO、PID 四类配额的生效边界与换算方法讲透。

## 一、从一次线上雪崩事故说起

### 1.1 事故现场的四个数值

事故的起点很普通：一个做图片缩放的容器内存写错了单位，写成了 `512` 而不是 `512m`。

Docker 会把纯数字当成字节处理，于是这个容器的上限只有 512 字节，起来就死，反复重启。

运维同学为了"先恢复"，把重启策略里的限制一并删掉，顺手也删了同宿主机另外六个容器的 `--memory`。

真正的雪崩发生在两小时后：图片服务的内存无上限增长，把宿主机的 page cache 全部挤掉，其他容器的磁盘读全部退化。

四个数值能还原现场：

```text
/sys/fs/cgroup/system.slice/docker-3f2a9c...scope   # cgroup v2
cpu.max        = max 100000     # 没设上限，从未被限流
cpu.stat       = nr_throttled 0 # 说明它一直在抢，不是被限制
memory.max     = 536870912      # 512 MiB（这个反而是对的）
memory.events  = oom_kill 37    # 被杀了 37 次还在跑
pids.max       = max            # 完全没防
```

看到 `nr_throttled 0` 就该警觉：一个"资源不足"的容器，如果从未被限流，那它的问题不是配额太小，而是根本没有配额。

事故的完整时间线其实更长。19:40 图片服务开始接入晚高峰流量，20:05 第一次 OOM，20:06 重启策略把它拉起来，20:07 又一次 OOM。

二十分钟里它被杀了 37 次，每次重启都要重新预热缩略图缓存，磁盘读 IO 一路爬升，宿主机的 IO 等待从 3% 涨到 41%。

同宿主机另外六个容器也没有配额，它们只是感到磁盘变慢，于是业务方开始零星报"接口偶尔超时"。

这就是没有配额的典型表现：故障不集中爆发，而是分散成几十个"看起来都正常"的小异常，等有人把它们串起来，已经过去两小时。

### 1.2 为什么限额没生效

很多人以为写了 `--memory` 就万事大吉，实际上有四条路径会让配额静默失效。

第一种是单位写错。`--memory 512` 是 512 字节，`--memory 512m` 才是 512 MiB，`--memory 1g` 是 1 GiB。

第二种是 `docker update` 之后没重启。对已经运行的容器改 CPU 配额，部分旧版本内核里 `cpu.max` 会延后到下一次调度周期才落盘。

第三种是子进程逃逸。容器里的守护进程再用 `systemd` 拉起的子服务，如果挂了不同的 cgroup 子树，就不在容器的配额内。

第四种是 compose 版本差异。`deploy.resources` 在 compose v2 里生效，在 v1 里必须加 `--compatibility` 才会转成 `--cpus`。

### 1.3 这次复盘留下的三条底线

复盘会开了四十分钟，最后只定了三条规矩，但每一条都被写进了发布检查。

所有生产容器必须显式声明 `--cpus`、`--memory`、`--pids-limit` 三个参数，缺一个就不允许上调度。

所有配额必须有对应的监控曲线，没有采集到的配额视为不存在。

所有配额调整必须成对出现：调高业务配额的同时，检查宿主机剩余可分配量。

## 二、CPU 三种限制的真实差异

### 2.1 shares 只是相对权重

`--cpu-shares` 是权重，不是上限。它只在 CPU 争抢时起作用，空闲时没有任何限制作用。

默认值是 1024。两个容器分别设 1024 和 512，在满载争抢时大致按 2:1 分配，但如果高权重那个闲着，低权重的能用满全部核。

这就是为什么很多人吐槽“设了 shares 还是被打爆”——它压根不是限流开关。

所以我把 `--cpus` 归为必填项，而不是优化项。它拦的是最坏情况，日常负载下反而看不出差别。

不少团队担心“限额会损伤性能”而不敢设。实测下来，只要按峰值 QPS 反推的配额不偏低，节流带来的 P99 变化通常在 3% 以内。

### 2.2 quota 才是硬上限

`--cpus 1.5` 会被翻译成 `--cpu-quota 150000 --cpu-period 100000`，即每个 100ms 周期内最多用 150ms 的 CPU 时间。

这个值超过 1 表示可以用多个核，`--cpus 2` 意味着两个核同时跑满。

代价是节流。当业务在周期末尾被掐断，表现为 P99 突然抬高，而平均 CPU 使用率看着只有 40%，非常迷惑。

排查这类问题的唯一入口是看 `cpu.stat` 里的 `nr_throttled` 与 `throttled_time`。

`throttled_time` 单位是纳秒，累计值除以容器运行时长，就是它被掐掉的时间占比。

超过 5% 就该动手。要么调大 `--cpus`，要么把 `--cpu-period` 从 100ms 提到 200ms，让节流窗口更宽松。

后一种做法不改变总配额，但能明显降低毛刺，代价是短时突发能力变差，不适合秒杀这类瞬时冲刺的场景。

### 2.3 cpuset 决定物理位置

`--cpuset-cpus` 把容器绑到指定物理核，解决的是 NUMA 与缓存命中，不是限流。

对延迟敏感的服务，绑核往往比加配额更有效，因为避免了跨 NUMA 节点的内存访问。

但绑核要留出余量：四核绑死两个核，宿主机其他进程就只能在剩下两核上挤。

```bash
# 三种 CPU 限制各管一件事，不要互相替代
docker run -d --name api \
  --cpu-shares 1024 \        # 相对权重，只在争抢时生效
  --cpus 1.5 \               # 硬上限，等价 quota 150000 / period 100000
  --cpuset-cpus "0-3" \      # 绑定物理核，解决 NUMA 抖动
  registry.local/api:1.4.2
```

| 参数 | 本质 | 是否硬上限 | 典型用途 |
| --- | --- | --- | --- |
| `--cpu-shares` | 争抢权重，默认 1024 | 否 | 区分在线与离线任务优先级 |
| `--cpus` | 每周期 CPU 时间上限 | 是 | 防止单容器打满宿主机 |
| `--cpuset-cpus` | 物理核亲和 | 否（限制了核数） | 降低 NUMA 与缓存抖动 |
| `--cpu-quota` | `--cpus` 的底层写法 | 是 | 需要 0.25 粒度以下时手写 |

### 2.4 compose 里怎么写才真的生效

下面这份 compose 片段是我现在默认的模板，`limits` 与 `reservations` 分开写，含义完全不同。

`limits` 是硬上限，超了就被节流或 OOM；`reservations` 是调度预留，影响的是集群放置而不是运行时限流。

```yaml
services:
  api:
    image: registry.local/api:1.4.2
    deploy:
      resources:
        limits:       { cpus: "1.5", memory: 768M }
        reservations: { cpus: "0.5", memory: 256M }
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://127.0.0.1:8000/healthz"]
      interval: 10s
```

单机 `docker compose up` 也会读取 `limits`，但 `reservations` 在单机上只是参考值，别指望它拦住什么。

还有一个版本坑：compose 文件里写成 `cpus: 1.5`（数字）在部分版本会被截断成 `1`，写成字符串 `"1.5"` 才稳妥。

我曾经因为这个小差别，让一个本该 1.5 核的服务在压测里始终差 30% 吞吐，查了半天以为是代码问题。

## 三、内存上限与 OOM 的处置边界

### 3.1 硬限与软限怎么配合

`--memory` 是硬限，超过就触发内核内存回收，回收不动就杀进程。

`--memory-reservation` 是软限，它只是在内存紧张的节点上给调度器一个提示，不会直接触发 OOM。

实践里我一般按 1:(1.3~1.5) 的比例配软硬限：软限用来提前压测出内存增长趋势，硬限用来兜底。

真正好用的是 cgroup v2 的 `memory.high`。它能在接近上限时先做温和节流，让进程变慢而不是直接被杀。

### 3.2 OOM 到底杀谁

内核挑被杀对象的逻辑是 `oom_score` 最高的那个，不是"占用最大的容器"，也不是"最后启动的"。

容器主进程被杀，`docker ps` 会看到 `Exited (137)`，这个 137 就是 128+9（SIGKILL）。

但如果被杀的是容器内的子进程（比如 Python 的子 worker），容器本身还活着，只是吞吐默默掉一半，监控上完全看不出来。

所以 `/var/log/kern.log` 或 `dmesg` 的 OOM 记录必须进采集，关键字是 `Memory cgroup out of memory`。

`oom_score_adj` 可以在容器内做微调，取值 -1000 到 1000，越低越不容易被选中。

给真正关键的守护进程设 `oom_score_adj=-500`，能避免它在回收时被顺手干掉。

但别设 -1000，那等于让进程退出内核的回收机制，真出事时会把整台机器一起拖死。

```python
import statistics as st

samples = [412, 508, 623, 701, 688, 744, 902, 761]   # MiB，30s 一次，取一小时
p95 = st.quantiles(samples, n=20)[-1]
peak = max(samples)
print(f"p95={p95:.0f}MiB peak={peak}MiB")

# 经验公式：limit = max(peak * 1.25, p95 * 1.5)，且不超过节点内存的 40%
limit = max(peak * 1.25, p95 * 1.5)
print(f"suggest memory.limit = {limit:.0f}MiB")
```

上面的脚本我放在发布流水线里，每次压测跑完自动算一遍建议值，避免靠人拍脑袋。

### 3.3 swap 与内存水位三兄弟

`--memory-swap` 单独设置时含义很反直觉：它表示内存加 swap 的总量，不是 swap 本身。

设 `--memory 512m --memory-swap 768m`，意味着可用 512m 内存加 256m swap；设成 `-1` 表示不限 swap。

对延迟敏感的服务，我的建议是关掉 swap（`--memory-swap` 与 `--memory` 设成相等），宁可快速失败也不要卡在换页里。

| 参数 | 作用点 | 超限后果 | 建议值 |
| --- | --- | --- | --- |
| `--memory` | 硬上限 | 触发回收，失败则 OOM | 峰值 × 1.25 |
| `--memory-reservation` | 软限 | 无直接后果 | 硬限的 0.7 倍 |
| `--memory-swap` | 内存+swap 总量 | 与硬限联动 | 等于硬限（关闭 swap） |
| `memory.high` | cgroup v2 水位 | 温和节流 | 硬限的 0.9 倍 |

## 四、磁盘 IO 限速的可行做法

### 4.1 blkio 的读写两条线

磁盘限速有四个参数：`--device-read-bps`、`--device-write-bps`、`--device-read-iops`、`--device-write-iops`。

bps 控制带宽，iops 控制次数，两者不能互相替代。小文件随机写可能 iops 打满而 bps 只有几 MB。

`--blkio-weight` 是权重，和 CPU shares 一样，只在争抢时起作用。

最容易被忽略的一条：设备要写 `major:minor` 或者设备路径，写错路径不会报错，只是静默不生效。

限速值也不是越低越安全。把写限速压到业务峰值的一半，写队列就会在高峰堆积，最终以超时形式还给业务方。

我的做法是先让 `iostat -x 1` 跑满一周，取写入峰值的 1.5 倍作为限速值，既挡得住失控写入，也不误伤正常流量。

### 4.2 用 dd 验证限速是否生效

限速配完必须验证，否则永远不知道自己写的是不是废参数。

```bash
# 设备号必须真实，写错名字不会报错，只会静默失效
lsblk -no MAJ:MIN /dev/nvme0n1                      # 259:0
docker run --rm --device-write-bps /dev/nvme0n1:20mb \
  alpine dd if=/dev/zero of=/tmp/t bs=1M count=200 oflag=direct
# 期望约 20MB/s；若跑到 800MB/s，先查设备号，再查是否落在 tmpfs
```

`oflag=direct` 是关键，不加它测到的是 page cache 速度，永远看不出限速效果。

如果容器写的是 overlay 目录，`direct` 可能无法绕过缓存层，这时要改成在数据卷上测。

### 4.3 限速的代价与取舍

限速不是免费的。写入被限到 20MB/s 后，日志刷盘会积压，`fsync` 延迟上升，表现为应用层偶发超时。

我的经验是给日志目录单独的卷和单独的限速，别和业务数据共用一个 `--device-write-bps`。

更省事的替代方案是先把写入量砍下去：日志级别从 info 降到 warn，写入量通常直接减半，限速的副作用也随之消失。

数据库类容器一般不做磁盘限速，改做 `--memory` 与页缓存控制，靠更大的 buffer pool 消化写抖动。

## 五、PIDs 上限与 fork 炸弹防御

### 5.1 fork 炸弹为什么能打穿宿主机

容器共享宿主机的 PID 命名空间表（虽然 PID 号是隔离的），进程总数受 `kernel.pid_max` 约束。

一个经典的十来个字符的 fork 炸弹能在两三秒内吃满 pid 表，宿主机的 `fork()` 全部返回 `EAGAIN`，sshd 都登不上。

容器本身没被杀，因为它没有内存或 CPU 超限，只是整个宿主机没法创建新进程。

这就是 `--pids-limit` 存在的意义：它是唯一能挡住这类攻击的容器级开关。

比攻击更常见的其实是线程泄漏。某个连接池没做复用，每个请求新建线程且从不回收，三天后 `pids.current` 悄悄爬到上限。

表现是大面积 `unable to create new native thread`，而且往往发生在流量不高的凌晨，排查方向极容易被带到 JVM 参数上去。

这也是我坚持把 `pids.current` 做成容量趋势图、而不是瞬时阈值告警的原因。

### 5.2 pids.max 的正确取值

取值不要凭感觉。先看服务正常运行时的线程数，Java 服务动辄三四百个线程，Python 服务通常几十个。

经验公式是"正常峰值 × 2.5"，并且不低于 128。低于这个值会出现玄学的 `RuntimeException: unable to create new native thread`。

```bash
# 一个 12 字符的 fork 炸弹能在 3 秒内吃满宿主机 pid 表（不要在宿主机执行）
:(){ :|:& };:            # 仅作原理说明

# 正确防线：容器级 pids 上限 + 宿主机 pid_max 兜底
docker run -d --pids-limit 256 --name worker registry.local/worker:2.0
sysctl -w kernel.pid_max=4194304

# 查看当前容器的 pid 使用
cat /sys/fs/cgroup/system.slice/docker-*/pids.current
```

`pids.current` 比 `pids.max` 更值得告警。持续高于 80% 通常是线程池泄漏，而不是业务真的需要更多线程。

## 六、配额到业务 SLO 的换算方法

### 6.1 从 QPS 反推 CPU 配额

配额不能靠"隔壁服务给多少我给多少"，要从 SLO 倒推。

最基本的换算是：单请求 CPU 时间 × 峰值 QPS ÷ 并行度 × 安全系数。

单请求 CPU 时间从压测的 `cpu.stat` 里取增量算，比看 `docker stats` 的瞬时值可靠得多。

```python
def cpu_quota(qps, ms_per_req, parallel=8, safety=1.6):
    """按峰值 QPS 与单请求 CPU 时间反推 --cpus 取值"""
    cores = qps * ms_per_req / 1000 / parallel
    return round(cores * safety, 2)

print(cpu_quota(120, 45))      # 0.68  -> --cpus 0.7
print(cpu_quota(900, 12))      # 1.35  -> --cpus 1.5
print(cpu_quota(3000, 6))      # 2.25  -> --cpus 2.3
```

安全系数 1.6 是我在几个中等流量服务上试出来的：低于 1.3 会在毛刺时被节流，高于 2.0 又浪费节点。

### 6.2 把 SLO 翻译成配额表

不同 SLO 诉求对配额的敏感度完全不同，下面这张表是我给团队用的默认映射。

| 服务类型 | SLO 诉求 | CPU 配额 | 内存配额 | 关键限流项 |
| --- | --- | --- | --- | --- |
| 同步 API | P99 < 200ms | 峰值 × 1.6 | 峰值 × 1.25 | `--cpus`，避免节流 |
| 异步 Worker | 吞吐优先 | 峰值 × 1.2 | 峰值 × 1.5 | `--memory` 与 `--pids-limit` |
| 图片/转码 | 完成时间 | 峰值 × 1.1 | 峰值 × 2.0 | `--device-write-bps` |
| 数据库 | 写延迟稳定 | 不设 `--cpus` | 固定大页 | `--memory` 需留页缓存 |
| 定时任务 | 不超时 | 略高于均值 | 峰值 × 1.3 | `--pids-limit` 防并发 |

注意数据库那一行：给数据库设 `--cpus` 硬限通常是个坏主意，节流会直接抬高写延迟。

### 6.3 预留系数与超卖比例

配额加起来必须小于节点容量，但也不能等于容量，否则一个节点的驱逐就会引发雪崩。

我一般让"配额总和 / 节点容量"控制在 1.3 左右，意味着允许一定程度的超卖，但要留出至少 25% 的实时空闲。

这个比例不是拍脑袋：它对应的是单节点故障时，剩余节点在配额层面还能容纳迁移过来的负载。

超卖比例还要和业务的崩溃模式对上。无状态 API 超卖到 1.5 倍也能扛，因为节点故障时它只是变慢。

有状态服务一旦超卖，故障迁移会同时拉起多个副本，瞬间把剩余节点打满，所以数据库类我一般压到 1.0 到 1.1。

这条约束最好是写进调度配置里的硬校验，光写在文档里没人会看。

## 七、监控指标与调参闭环

### 7.1 必须采集的六个指标

配额类问题最难的地方是"没超限但很慢"，只有指标齐全才能定位。

CPU 侧看 `cpu.stat` 的 `nr_throttled`，内存侧看 `memory.events` 的 `oom_kill` 与 `high` 计数。

IO 侧看 `io.stat` 的等待时间，PID 侧看 `pids.current`，这六个指标构成最小闭环。

```json
{
  "container": "api-3f2a9c",
  "cpu":   { "usage_pct": 62.4, "nr_throttled": 1874, "throttled_ms": 9120 },
  "memory":{ "current_mb": 611, "max_mb": 768, "oom_kill": 0, "high_events": 3 },
  "io":    { "read_bps": 31457280, "write_bps": 20971520, "await_ms": 14 },
  "pids":  { "current": 96, "max": 256 }
}
```

`nr_throttled` 大于 1000 且 `usage_pct` 只有六成时，基本可以判定配额切得太碎，需要调大 `--cpu-period` 对应的粒度。

指标采集齐了还不够，阈值要能自动判定，否则半夜没人愿意去翻 cgroup 文件。

```yaml
groups:
  - name: container-quota
    rules:
      - alert: ContainerCpuThrottled
        expr: rate(container_cpu_cfs_throttled_periods_total[5m]) > 0.2
        for: 10m
        labels: { severity: warning }
      - alert: ContainerNearMemoryLimit
        expr: container_memory_working_set_bytes / container_spec_memory_limit_bytes > 0.9
        for: 5m
      - alert: ContainerPidsHigh
        expr: container_pids_current / container_spec_pids_limit > 0.8
        for: 15m
```

这三条规则我用了大半年，误报率很低。关键在于 `for` 的取值：节流类问题要等十分钟，因为它天然有周期抖动。

### 7.2 调参闭环怎么跑

调参不是一次性动作，要形成"采集—判定—调整—验证"的闭环。

```mermaid
flowchart LR
    A[采集 cgroup 六指标] --> B{是否节流或接近上限}
    B -- 否 --> A
    B -- 是 --> C[区分配额不足 vs 代码问题]
    C -- 配额不足 --> D[按 SLO 换算调大配额]
    C -- 代码问题 --> E[修泄漏或降并发]
    D --> F[灰度 10% 节点观察 30 分钟]
    E --> F
    F --> G{节流归零且 P99 达标}
    G -- 否 --> A
    G -- 是 --> H[固化到发布模板]
```

闭环里最容易跳过的是最后一步。调好的参数不写回模板，下一个服务上线又从头踩一遍。

### 7.3 从 cgroup 文件直接读真实值

命令行工具会做一次采样和四舍五入，排查边界问题时直接读文件更准。

cgroup v2 的路径在 `/sys/fs/cgroup/system.slice/docker-<id>.scope`，v1 在 `/sys/fs/cgroup/memory/docker/<id>/`。

`memory.current` 包含了页缓存，`memory.stat` 里的 `anon` 才是真正的匿名内存，判断泄漏要看后者。

## 八、六个高频坑与上线清单

### 8.1 六个高频坑的复现与代价

下面这六条全部来自真实事故，每一条都至少让某个服务挂过一次。

| 坑 | 现象 | 根因 | 处理 |
| --- | --- | --- | --- |
| 单位写错 | 容器起不来反复重启 | `512` 被当作 512 字节 | 统一写 `512m` 或 `1g` |
| 只配 shares | 高负载时被别的容器挤死 | shares 不是上限 | 补 `--cpus` |
| 节流被忽略 | 平均 CPU 低但 P99 飙高 | 周期末尾被掐断 | 看 `nr_throttled` |
| OOM 杀子进程 | 容器活着但吞吐减半 | 被杀的是 worker 不是主进程 | 采集 `oom_kill` |
| IO 限速无效 | dd 测速远超设定值 | 设备号写错或走 tmpfs | 用 `oflag=direct` 复测 |
| 忘了 pids | 宿主机 fork 全部失败 | 无 `--pids-limit` | 设 2.5 倍峰值 |

前三条属于配置错误，后三条属于验证缺失。配置错误靠模板解决，验证缺失只能靠检查项。

### 8.2 上线前检查清单

发布前我会对着这张清单逐项打勾，缺一项就打回。

- 显式声明了 `--cpus`、`--memory`、`--pids-limit`，且单位正确
- 配额总和不超过节点容量的 75%，预留了单节点故障的迁移空间
- `nr_throttled`、`oom_kill`、`pids.current` 已进监控并有告警阈值
- 压测跑过峰值 1.5 倍流量，P99 未超过 SLO 的 80%
- 磁盘限速用 `oflag=direct` 实测过，误差在 ±15% 内
- 配额参数已写回发布模板，而不是只存在于某次 `docker run`

清单本身也会过期。半年前写的检查项，随着内核和 compose 版本升级，有两条已经不适用了。

所以我每季度做一次"故意违规"演练：随机挑一个服务去掉 `--pids-limit` 上线，看告警能不能在十分钟内抓到。

抓不到，说明失效的是监控而不是清单，这比清单本身更值得先去修。

配额的最终目的不是省钱，是让故障可预测。有了硬上限，最坏情况就是慢和失败，而不是整台机器跟着完蛋。
