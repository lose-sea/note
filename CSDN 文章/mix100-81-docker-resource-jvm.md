# Docker 资源限制实战：CPU 配额、内存上限与 JVM 容器感知

> 你给了 1 核 1G，JVM 可能只看见 32 核 64G —— 直到内核用 SIGKILL 提醒它。

容器资源限制的事故，几乎都出在"三本账对不上"。

内核按 cgroup 记账，JVM 按自己感知到的资源记账，监控面板又按第三种口径记账。

三者一旦错位，就会出现这种现场：CPU 只用了 40% 却说慢，内存只用了 480MB 却被 OOMKilled。

下面把 CPU 配额、内存上限、JVM 容器感知三条线拆开讲，最后给一份能直接抄进仓库的检查清单。

## 一、一次 OOMKilled 的现场

先看一个例子。

某订单服务跑在 2C4G 的节点上，启动参数是 `--cpus=1.5 --memory=1g`，镜像是 Spring Boot 2.3 + JDK 8u181。

启动约三分钟，容器退出，退出码 137，`docker inspect` 显示 `OOMKilled: true`。

但日志里没有任何 `OutOfMemoryError`，`jstat` 看到堆只用了 480MB，堆转储目录是空的。

问题出在 JDK 8u181，它还不认识 cgroup 的 memory limit。

JVM 读的是宿主机的 `/proc/meminfo`，看到 64G，于是 `MaxHeapSize` 取四分之一，也就是 16G。

堆一路涨到 700MB 左右，再加上 Metaspace、线程栈、Netty 直接内存和 Code Cache，RSS 越过了 1GiB。

内核在 cgroup 层直接把整个进程组杀干净，JVM 连抛异常的机会都没有。

### 限制层、感知层、核算层

拆成三层看就清楚了。

限制层是内核，它只认 cgroup 文件里的数字，不讲道理，超了就杀。

感知层是运行时，JVM、Node、Python 各有各的探测逻辑，探测不到就退回宿主机视角。

核算层是你自己，包括压测报告、监控大盘和容量规划表。

绝大多数"限制明明设了却没生效"，本质是感知层没读到限制层的值。

而绝大多数"设了限制反而更慢"，本质是核算层给的值太贴边，把余量吃光了。

```bash
# 死因：OOMKilled 与退出码是最快判据
docker inspect api --format 'OOMKilled={{.State.OOMKilled}} Exit={{.State.ExitCode}}'
# OOMKilled=true Exit=137

# 当时给的限制到底是多少
docker inspect api --format 'Mem={{.HostConfig.Memory}} NanoCpus={{.HostConfig.NanoCpus}}'

# MemUsage 的第二列才是限额
docker stats --no-stream --format 'table {{.Name}}\t{{.MemUsage}}'
```

## 二、CPU 三种限制的语义

Docker 有两个看起来相似、实际完全不同的 CPU 参数：`--cpu-shares` 和 `--cpus`。

前者是权重，后者是上限，混用会把容量规划彻底带偏。

### 权重只在争抢时生效

`--cpu-shares` 默认 1024，写进 cgroup 的 `cpu.shares`（v2 里叫 `cpu.weight`）。

它表达的是"CPU 忙的时候，你分到多少比例"，而不是"你最多能用多少"。

单机空闲时，一个 `--cpu-shares=128` 的容器照样能把所有核跑满。

只有当多个容器同时抢 CPU 时，内核才按 128:1024 的比例分配时间片。

所以它适合做重要性分级，绝不适合做容量上限。

### 配额是硬上限

`--cpus` 走的是 CFS 带宽控制，落地成 `cfs_period_us` 和 `cfs_quota_us` 两个文件。

默认周期是 100000 微秒，也就是 100 毫秒，这是调度器的一个统计窗口。

`--cpus=1.5` 的意思不是"给你 1.5 个物理核"，而是"每个 100ms 窗口内，最多消耗 150ms 的 CPU 时间"。

用公式写就是：`quota = cpus × period = 1.5 × 100000 = 150000` 微秒。

在 v2 里这两个数字合并成一个文件 `cpu.max`，内容就是 `150000 100000`，顺序是先 quota 后 period。

### cpuset 是绑核

`--cpuset-cpus=0-1` 是另一套机制，它把容器能看见的逻辑核从调度器层面裁掉。

容器内的进程只会在 0 号和 1 号核上被调度，不会跨核迁移。

这对 NUMA 亲和、缓存命中率、实时性都有实际收益。

代价是灵活性：绑死的核在容器空闲时也不能借给别的容器。

| 维度 | `--cpu-shares` | `--cpus` | `--cpuset-cpus` |
| --- | --- | --- | --- |
| 本质 | 相对权重 | 带宽上限 | 核集合 |
| cgroup v1 文件 | `cpu.shares` | `cfs_quota_us` / `cfs_period_us` | `cpuset.cpus` |
| cgroup v2 文件 | `cpu.weight` | `cpu.max` | `cpuset.cpus.effective` |
| 是否限速 | 否 | 是 | 是（受核数限制） |
| 空闲时能否超用 | 可以 | 不能 | 不能 |
| 影响 JVM 核数 | 一般不认 | 认 | 认 |
| 典型用途 | 分级保底 | 省钱、防超卖 | 低延迟、NUMA |

### 把 1.5 核翻译成微秒

`--cpus` 是 Docker 1.13 之后才有的语法糖，底层存的是纳秒精度的 `NanoCpus`。

1.5 核在这里记作 1500000000，内核再把它拆成 150000 微秒的 quota 和 100000 微秒的 period。

这个换算的价值在于：它把"看起来是几核"的黑盒，还原成 CFS 真正能执行的微秒数。

所以调参时不要纠结"给了几核"，直接看 `cpu.max` 里那两个数字。

想精确控制突发能力，就得同时调 period 和 quota，而不是只改 `--cpus` 的小数位。

`--cpus` 只接受大于 0 的十进制，最小粒度受 quota 下限约束，想设 0.01 核基本等于让容器每秒只活 1 毫秒。

## 三、CPU 节流的症状与误判

配额带来的副作用叫 throttling，中文一般翻成"节流"或"限流"。

它的表现非常有欺骗性：CPU 使用率不高，但延迟周期性抖动。

### 节流为什么像 GC 抖动

设想 `--cpus=0.5`，也就是每个 100ms 窗口只有 50ms 的额度。

一次请求处理需要连续跑 60ms，那么它跑到 50ms 就被强制挂起。

剩下的 10ms 必须等到下一个周期，用户看到的就是"偶尔慢 100ms"。

如果这个服务还会做批量任务或者 JIT 编译，抖动会更明显。

因为 JIT 编译线程本身也在抢同一份配额，编译期反而是最容易超限的阶段。

现象上，它和 G1 的 mixed GC、慢 SQL、连接池打满几乎无法区分。

### 用数据排除 GC 嫌疑

排除法很简单：先看 GC 日志里有没有对应的停顿，再看节流计数器有没有增长。

```bash
# v1 路径是 /sys/fs/cgroup/cpu/cpu.stat
r() { awk '/throttled_usec/{t=$2} /nr_throttled/{n=$2} END{print t+0, n+0}' /sys/fs/cgroup/cpu.stat; }
read t1 n1 <<< "$(r)"; sleep 10; read t2 n2 <<< "$(r)"
echo "10s 新增节流 $((n2-n1)) 次，累计 $(((t2-t1)/1000)) ms"
```

判读标准比想象中宽松：`nr_throttled` 有增长不等于有病。

真正的信号是"节流时长 ÷ 采样时长"这个比例，超过 10% 就说明配额明显不够。

如果比例在 1% 以内，而延迟依然抖，那问题大概率不在 CPU 配额上。

### 常见三个误判

第一个误判是看到 `docker stats` 里 CPU 只有 40% 就认定"CPU 不是瓶颈"。

但 40% 是相对宿主机总算力算的，容器自己只有 1.5 核，早就满了。

第二个误判是把节流当成"线程不够"，于是加大线程池。

线程越多，每个周期内要抢配额的人越多，尾延迟反而更差。

第三个误判是加机器：副本变多只会摊到更多节点，单副本配额并不变。

## 四、内存上限与退出码 137

内存这条线比 CPU 残酷得多：CPU 超了只是变慢，内存超了直接死。

### 137 的三种来源

退出码 137 = 128 + 9，信号 9 就是 SIGKILL。

但 SIGKILL 不一定来自 OOM，至少有三种来源会给出 137。

第一种是 cgroup OOM killer，也就是容器内存越过 `memory.max`。

第二种是宿主机的全局 OOM killer，节点内存整体告急时挑最大的进程下手。

第三种是 `docker stop` 等满 10 秒优雅期之后补的一刀，或者是人手动 `kill -9`。

区分方式很直接：只有前两种会让 `OOMKilled` 变成 true。

### 与堆 OOM 的区别

堆 OOM 是 JVM 自己发现分配不出对象，主动抛 `OutOfMemoryError`。

这时候进程通常还活着，退出码一般是 1，容器也不会被标成 OOMKilled。

两者的处理方向完全相反，混淆会浪费大量时间。

| 现象 | cgroup OOM（137） | 堆 OOM（Exit 1） |
| --- | --- | --- |
| 触发位置 | 内核 cgroup 记账 | JVM 堆分配器 |
| 异常栈 | 无，日志可能只到一半 | 有完整的 `OutOfMemoryError` |
| HPROF 转储 | 一般没有 | 配了参数就有 |
| `OOMKilled` | true | false |
| 内核证据 | `dmesg` 有 cgroup oom 记录 | 无 |
| 处理方向 | 降 Xmx、加 limit、查堆外 | 查内存泄漏、调堆比例 |

```bash
# 内核侧证据：区分 cgroup OOM 与全局 OOM
dmesg -T | grep -iE 'memory cgroup out of memory|killed process' | tail -5

# v2 的 OOM 计数
cat /sys/fs/cgroup/memory.events
# max 4
# oom 12
# oom_kill 3

# v1 对应文件
cat /sys/fs/cgroup/memory/memory.failcnt
grep under_oom /sys/fs/cgroup/memory/memory.oom_control
```

### 为什么内存 95% 却没被杀

这是另一个高频困惑：`memory.current` 长期贴着 `memory.max`，容器却活得好好的。

原因是这个计数包含 page cache，也就是文件页。

文件页是可以随时回收的，内核在分配紧张时会直接丢弃它们。

真正不可回收的是匿名页，对应 `memory.stat` 里的 `anon`，那才是堆、栈、直接内存的总和。

所以判断危险程度要看 `anon ÷ memory.max`，而不是 `memory.current ÷ memory.max`。

Java 进程读大文件、解压大包时，`current` 会瞬间冲高再回落，属于正常的页缓存行为。

## 五、JVM 容器感知的演进史

JVM 认识容器这件事，分了三个阶段。

### 8u191 是分水岭

JDK 8u191 之前，HotSpot 的可用内存来自 `sysconf` 和 `/proc/meminfo`。

在容器里，这两个来源返回的都是宿主机的数字。

结果就是 `MaxHeapSize` 等于宿主机内存的四分之一，`availableProcessors` 等于宿主机核数。

64G 机器上给 1G 容器算出的 16G 堆，就是这么来的。

8u131 曾给过一个实验性开关 `-XX:+UseCGroupMemoryLimitForHeap`，配合 `-XX:MaxRAMFraction=1` 用。

它只认 memory limit，不处理 cpuset 与 swap，8u191 之后已被正式机制取代。

### 现代参数组与优先级

8u191 和 JDK 10 引入了 `UseContainerSupport`，默认开启。

从那以后，堆上限由一组百分比参数决定，基准是容器 limit。

- `-XX:MaxRAMPercentage`：堆上限占比，默认 25.0
- `-XX:InitialRAMPercentage`：初始堆占比，默认 1.5625
- `-XX:MinRAMPercentage`：感知上限极小时启用的占比，默认 50.0
- `-XX:MaxRAM`：直接指定"JVM 认为的总内存"，覆盖 cgroup 探测值

`MinRAMPercentage` 的触发条件是感知到的上限低于约 200MB，属于小容器兜底。

`MaxRAM` 在 cgroup 文件不可读的托管环境里特别有用，比如某些只暴露部分信息的 PaaS。

```java
public class ContainerProbe {
    public static void main(String[] args) {
        Runtime rt = Runtime.getRuntime();
        long mb = 1024 * 1024;
        System.out.println("maxMemory = " + rt.maxMemory() / mb + " MiB");
        System.out.println("cpus = " + rt.availableProcessors());
        System.out.println("maxDirect = " + sun.misc.VM.maxDirectMemory() / mb + " MiB");
    }
}
```

### 启动参数模板

生产镜像建议把这组参数写进 `JAVA_TOOL_OPTIONS`，而不是散落在启动脚本里。

```bash
java -XX:+UseContainerSupport -XX:MaxRAMPercentage=70 \
     -XX:InitialRAMPercentage=40 -XX:MaxMetaspaceSize=192m \
     -XX:MaxDirectMemorySize=128m -XX:+ExitOnOutOfMemoryError \
     -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dump \
     -Xlog:os+container=info -jar app.jar
```

`-Xlog:os+container=info` 会在启动时打印 JVM 对容器的探测结果，是排障第一手资料。

```text
[info][os,container] is_containerized = true
[info][os,container] Memory Limit is: 1073741824
[info][os,container] CPU Quota is: 150000
[info][os,container] CPU Period is: 100000
[info][os,container] Active Processor Count is: 2
```

看到 `Memory Limit is: 1073741824` 才算真正生效。

如果这一行显示的是宿主机总量，说明要么 JDK 太老，要么探测被禁用了。

## 六、Xmx 为什么不等于 limit

把 `-Xmx` 设成和 limit 一样大，是最常见的自杀式配置。

### 堆外内存清单

JVM 的常驻内存不是一个堆，而是一组区域。

堆只占其中一部分，剩下的都不受 `Xmx` 管。

| 区域 | 默认值 | 受 Xmx 约束 | 常见量级 |
| --- | --- | --- | --- |
| Java 堆 | `MaxRAMPercentage` × limit | 是 | 60%–75% limit |
| Metaspace | 无上限，除非设 `MaxMetaspaceSize` | 否 | 60–150 MB |
| Code Cache | 保留约 240 MB | 否 | 50–100 MB |
| 线程栈 | `-Xss`，通常 1 MB × 线程数 | 否 | 200 线程约 200 MB |
| 直接内存 | 默认等于 `Xmx` | 否 | 几十到几百 MB |
| GC 辅助结构 | G1 约 `Xmx` 的 1%–2% | 否 | 几到几十 MB |
| JNI / glibc / 压缩库 | 无 | 否 | 20–100 MB |

### 先算一遍预算

以 1GiB 限额为例，做一次保守估算：

堆 700MB + Metaspace 100MB + Code Cache 80MB + 线程栈 150MB + 直接内存 64MB = 1094MB。

已经超了。

所以 1GiB 容器里更合理的是堆 600MB 上下，也就是 `MaxRAMPercentage=60`。

`MaxRAMPercentage` 取 60 到 75 是安全区，超过 80 基本会在压力测试里翻车。

512MB 容器跑 Spring Boot 非常勉强，Metaspace 加栈就吃掉一半，建议直接上 1GiB。

堆外最容易被低估的是直接内存和线程栈，Netty 多路复用场景下它们能顶到 300MB。

### 显式比默认可靠

`MaxRAMPercentage` 的默认值 25 是"保命"取向，不是"性能"取向。

小容器按 25% 算，1GiB 只有 256MB 堆，GC 会频繁到无法接受。

大容器按 25% 算，32GiB 只留 8GiB 堆，剩下 24GiB 全是浪费。

所以这个值必须显式写，并按压测结果微调。

另外一条铁律：`MaxDirectMemorySize` 要和 `MaxMetaspaceSize` 一起显式设，否则堆外是无底洞。

## 七、Node 与 Python 的内存账

不只是 JVM 有感知问题，另外两个常用运行时也各有各的坑。

### V8 堆与堆外 Buffer

Node 的老生代上限不跟随 cgroup limit 自动调整。

它按运行时探测到的系统内存给出一个默认值，容器里通常偏大。

必须显式传 `--max-old-space-size`，值取 limit 的一半左右。

更隐蔽的问题是 Buffer、ArrayBuffer、TypedArray 都分配在堆外。

`process.memoryUsage()` 里的 `heapUsed` 看着很小，`external` 和 `arrayBuffers` 可能已经几百 MB。

容器被杀的时候，堆监控曲线通常是平的，这也是最容易被误判为"内存没涨怎么会被杀"的场景。

还有一个放大器是 `worker_threads`：每个 worker 有独立的 V8 堆和独立的外部内存配额，4 个 worker 就是 4 份上限。

### arena 留下的空洞

CPython 的对象分配最终落到 glibc 的 malloc 上。

glibc 为每个线程维护一个 arena，64 位系统默认上限是 8 × 核数。

多线程服务很容易出现十几个 arena 并存，每个 arena 都有自己的空闲链表。

对象释放后，内存留在 arena 里不还给操作系统，RSS 只涨不跌。

这就是"Python 服务内存曲线阶梯上升但 GC 之后不下降"的典型原因。

三个可用手段：`MALLOC_ARENA_MAX=2` 限制 arena 数量，换 jemalloc 或 tcmalloc 控制碎片，或者让大对象走 mmap 阈值以上。

```python
import os
def cg(p, d=0):
    try:
        v = open(p).read().strip()
        return d if v == "max" else int(v)
    except OSError:
        return d

mx, cur = cg("/sys/fs/cgroup/memory.max"), cg("/sys/fs/cgroup/memory.current")
st = {k: int(v) for k, v in (l.split() for l in open("/sys/fs/cgroup/memory.stat"))}
anon = st["anon"]
print(f"current={cur>>20}MiB max={mx>>20}MiB anon={anon>>20}MiB")
print(f"匿名页占限额 {anon*100//max(mx,1)}% headroom={(mx-anon)>>20}MiB")
```

## 八、Swap 该开还是该关

Swap 与容器限制的组合语义，是 Docker 文档里最容易读错的一段。

### 五种组合的语义

`--memory-swap` 表示"内存 + swap 的总和"，不是"swap 的额度"。

| `--memory` | `--memory-swap` | 实际效果 |
| --- | --- | --- |
| 未设 | 未设 | 无任何限制 |
| 1g | 未设 | 最多 1g 内存 + 1g swap |
| 1g | 1g | swap 为 0，等于关闭 |
| 1g | 2g | 1g 内存 + 1g swap |
| 1g | -1 | swap 无限，需宿主启用 |

注意 `--memory-swap=-1` 必须配合 `--memory` 使用，单独使用是非法的。

这套语义只在 cgroup v1 且宿主机有 swap 时成立。

cgroup v2 换成了 `memory.swap.max`，Docker 会做映射，但行为细节有差异。

Kubernetes 默认不支持 swap，`NodeSwap` 特性门控开启后才可用，且推荐 `LimitedSwap`。

### 为什么关掉更安全

看起来 swap 能兜住内存尖峰，避免 OOMKilled。

但 Java 堆被换出之后，一次 GC 需要把整堆拉回物理内存。

停顿从几十毫秒变成几秒，健康检查直接超时，效果等同于宕机。

所以延迟敏感的服务，正确做法是把 `--memory-swap` 设成和 `--memory` 相等，明确关掉。

关掉之后内存尖峰会直接变成 137，这不是缺点，而是让故障"快失败"。

真正的解法是把 Xmx 和 limit 之间的余量留出来，而不是靠 swap 缓冲。

## 九、Compose 中的资源声明

Compose 的写法有两套，需要知道哪套生效。

```yaml
services:
  api:
    image: shop/api:1.8.0
    mem_swappiness: 0
    deploy:                  # Compose v2 在 up 时会读取
      resources:
        limits:
          cpus: "1.50"
          memory: 1g
        reservations:
          cpus: "0.50"
          memory: 512m
    environment:
      JAVA_TOOL_OPTIONS: >-
        -XX:+UseContainerSupport -XX:MaxRAMPercentage=65
        -XX:InitialRAMPercentage=40 -XX:MaxMetaspaceSize=192m
        -XX:MaxDirectMemorySize=96m -XX:+ExitOnOutOfMemoryError
```

### 两套写法怎么选

`deploy.resources.limits` 原本是 Swarm 语法，Compose v2 的 `up` 现在也会应用它。

`mem_limit` / `cpus` 是更早的服务级写法，两种混写会报冲突。

所以选一套：要在 Swarm 和 Compose 之间共用配置就用 `deploy`，纯单机就用服务级字段。

`reservations` 在单机 Compose 里基本不落地，cgroup 没有对应的"保底"文件。

它更多是给调度器看的提示，别指望它保证资源。

## 十、容器内外怎么读资源指标

最后一个大坑：容器内的 `/proc/meminfo` 是宿主视角。

除非装了 lxcfs，否则它告诉你的内存永远比限额大。

正确做法是直接读 cgroup 文件，先 `stat -fc %T /sys/fs/cgroup` 判断版本：输出 `cgroup2fs` 是 v2，`tmpfs` 就还是 v1。

| 指标 | cgroup v1 | cgroup v2 |
| --- | --- | --- |
| 内存当前用量 | `memory/memory.usage_in_bytes` | `memory.current` |
| 内存硬限 | `memory/memory.limit_in_bytes` | `memory.max` |
| 内存明细 | `memory/memory.stat` | `memory.stat` |
| OOM 计数 | `memory.failcnt` / `memory.oom_control` | `memory.events` |
| CPU 配额 | `cpu/cpu.cfs_quota_us` | `cpu.max` |
| CPU 权重 | `cpu/cpu.shares` | `cpu.weight` |
| 节流统计 | `cpu/cpu.stat` | `cpu.stat` |
| 绑核集合 | `cpuset/cpuset.cpus` | `cpuset.cpus.effective` |

### 外部视角补一刀

容器内只能看到自己，节点侧的 `cadvisor` 或 `node_exporter` 才能看到全局。

排查"到底是谁把节点内存吃满"时，一定要从节点维度看一次。

Prometheus 里常用的两个指标是 `container_memory_working_set_bytes` 和 `container_cpu_cfs_throttled_periods_total`。

前者已经剔除了大部分可回收页，比 `container_memory_usage_bytes` 更贴近真实压力。

后者除以 `container_cpu_cfs_periods_total` 就是节流比例，直接对应前面说的 10% 阈值。

```mermaid
flowchart TD
    A["--cpus=1.5 --memory=1g"] --> B["cgroup: memory.max = 1GiB"]
    A --> C["cgroup: cpu.max = 150000 100000"]
    B --> D{"JVM 是否识别容器"}
    D -- "8u191 之前" --> E["读 /proc/meminfo<br/>MaxHeap = 主机内存 / 4"]
    D -- "8u191 之后" --> F["MaxHeap = 1GiB x MaxRAMPercentage"]
    F --> G["堆 + Metaspace + 栈 + Direct + CodeCache"]
    G --> H{"匿名页超过 memory.max"}
    H -- "否" --> I["内核回收 page cache，不杀进程"]
    H -- "是" --> J["cgroup OOM -> SIGKILL -> 137"]
    C --> K["单周期用量超过 quota"]
    K --> L["nr_throttled 增长，尾延迟抖动"]
```

## 十一、六个最常见的高频坑位

下面六条按事故频率排序。

**只设 `--cpus` 不设 cpuset，线程数没对齐。**

JVM 会按 quota 推导核数，但进程仍然跨核迁移，缓存命中率不稳定。

需要固定拓扑时，用 `-XX:ActiveProcessorCount` 显式对齐业务预期。

**用 `/proc/meminfo` 判断容器内存。**

这是本文开头那个案例的姊妹版本，结论永远偏乐观。

统一改成读 cgroup 文件，或者直接看 `jvm maxMemory`。

**把 `-Xmx` 设成等于 limit。**

省掉了余量，等于把 OOMKilled 写进配置。

至少留 25%，堆外组件多的服务留 40%。

**忽略直接内存与 Netty。**

`MaxDirectMemorySize` 默认等于 `Xmx`，意味着堆外可以再吃一份堆。

显式给它一个上限，并从总预算里扣掉。

**照抄默认的 25%。**

小容器 GC 频繁，大容器浪费严重，两头都不对。

按 limit 和堆外占用算一次，再定这个百分比。

**只看 `docker stats` 的 CPU%。**

这个数字相对宿主机总算力，永远显得"还有余量"。

真正的判据是 `nr_throttled` 和 `throttled_usec` 的增量。

## 十二、上线前必做的检查清单

全部结论压缩成一份能直接贴进 PR 的清单。

- [ ] 明确 cgroup 版本，确认目标运行时（JDK 版本、Node 版本）能读到 limit
- [ ] `MaxRAMPercentage` 显式设置，取值 60–75，不依赖默认 25
- [ ] `MaxMetaspaceSize` 与 `MaxDirectMemorySize` 都已设置
- [ ] `-Xss` 按线程数核算，线程池有界
- [ ] 已配置 `-XX:+ExitOnOutOfMemoryError`，避免僵尸进程
- [ ] 已配置 `HeapDumpOnOutOfMemoryError` 且转储目录有足够空间
- [ ] `--cpus` 与压测并发匹配，突发型业务考虑放宽 period 或改绑核
- [ ] `nr_throttled` 已纳入监控，告警阈值取节流比例 10%
- [ ] 内存告警看 `anon` 而非 `current`，避免页缓存误报
- [ ] `--memory-swap` 显式设置，延迟敏感服务等于 `--memory`
- [ ] 节点侧有 `cadvisor`，能区分容器 OOM 与节点 OOM
- [ ] 压测覆盖"内存尖峰"与"CPU 突发"两个场景

### 上线节奏与灰度

配置改完之后不要一次全量。

先在一个副本上放开新参数，观察 30 分钟。

重点看三个数：GC 后堆占用、`anon` 峰值、节流比例。

三者都在预期内，再按 10%、50%、100% 分批放大。

回滚方案要提前写好：把 `MaxRAMPercentage` 调回去比重新打镜像快得多。

## 十三、资源限制背后的三本账

容器资源限制不是"设个数字"那么简单，它是三本账的对齐问题。

内核只认 cgroup 文件，运行时只认自己探测到的值，你的监控只认自己采集的口径。

把这三者对齐，配置才有意义。

最省事的做法是记住一句话：限额是给内核看的，参数是给运行时看的，余量是给自己留的。

三者都留了余量，137 和节流自然就少了。
