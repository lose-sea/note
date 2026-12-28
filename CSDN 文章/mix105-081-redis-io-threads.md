# Redis 多线程 IO 实战：线程数压测、绑核策略与瓶颈定位

> 线上秒杀集群刚上 32 核裸金属，Redis 单实例 QPS 卡在 7.8 万死活上不去，`top` 一看只有一个核跑满 100%，其余 31 个核像在围观。
> 我把 `io-threads` 从默认改成 4，吞吐确实涨了一截；可同事顺手调到 16 并全开读线程后，P99 反而从 1.8ms 飙到 6.4ms，网卡丢包也跟着抬头。
> 这篇复盘我们踩过的线程数拐点、NUMA 绑核与中断隔离，以及怎么用四层指标把真正的瓶颈从多线程假象里揪出来。

## 一、从传统单线程到多线程IO

很多团队对 Redis 的印象还停留在“单线程模型”，以为哪怕配了 64 核也只能吃满一个核。其实从 Redis 6.0 开始，官方就给网络读写引入了多线程 IO；但命令执行阶段依然由主线程单线程串行完成，所以吞吐上限并不是简单乘以线程数。

我们在 2026 年初做核心交易链路扩容，一台 2 路 16 核的物理机跑了 8 个 Redis 7.2 实例，突发流量一上来总 QPS 涨到 78,400 就封顶。客户端监控显示连接数 112,000，平均每秒接近 46 万网络包，主线程 `us` 时间占掉大半，而 `sy` 时间也稳定在 28% 左右。

### 1.1 主线程与 IO 线程分工

Redis 的 IO 多线程核心思路是把 `read`、`write` 和协议解析从主线程剥离出去。主线程负责 `epoll_wait` 监听事件、把就绪客户端分发给 IO 线程并行读请求并解析成命令对象，接着自己串行执行所有命令，最后再交给 IO 线程并行写回套接字。

默认情况下 Redis 只对写事件启用多线程读入，读阶段仍留在主线程，这是为了避免大量长连接空闲读造成的无谓竞争。只有显式打开 `io-threads-do-reads yes`，客户端请求的 socket 读取和 RESP 协议解码才会真正并行化。

```mermaid
flowchart LR
    C[Clients / 12万连接] --> NIC[网卡队列与软中断]
    NIC --> M[主线程 epoll_wait 事件循环]
    M -->|分发就绪读事件| I1[IO线程 1]
    M -->|分发就绪读事件| I2[IO线程 2]
    M -->|分发就绪读事件| IN[IO线程 N]
    I1 --> Q[解析后的命令队列]
    I2 --> Q
    IN --> Q
    Q --> E[主线程串行执行命令]
    E --> W[分发给 IO 线程 write 回包]
    W --> NIC
```

从这张图能看得很清楚：真正需要串行的是命令执行这一段。若瓶颈在慢 Lua 脚本或大 Key 阻塞，加再多 IO 线程也无济于事；只有当 `epoll`、系统调用和协议解析吃满主线程时，多线程 IO 才能立竿见影。

### 1.2 单核撞墙的真实症状

怎么判断是不是单线程 IO 撞墙？我的经验是看四个信号同时出现：`top -H` 下单个主线程 CPU 持续 98% 以上、软中断 `ksoftirqd` 占用显著、`pidstat -p <pid> -w` 的上下文切换在几万次每秒、以及客户端延迟分布出现 2ms 以上的长尾毛刺。

这里最容易误判的是把“命令执行慢”当成“IO 慢”。有一次业务侧拿到慢查询开关截图找我，说 Redis 该升级 8 线程了，结果我用 `slowlog` 一看根本没有任何命令超过 10ms，反倒是 `netstat -ss` 里 `send-q` 堆积严重。把读线程打开之后 QPS 立刻从 7.8 万冲到 11.2 万，慢查询没变，但网络发不出去的毛刺掉了一半。

| 对比维度 | 单线程 IO 模式 | 多线程 IO 模式 | 多进程分片集群 |
| --- | --- | --- | --- |
| 命令执行模型 | 主线程串行 | 主线程串行 | 多进程并行 |
| 网络读写并行度 | 仅 1 个线程 | N 个线程并行读写 | 每实例每线程 |
| 单机 QPS 典型上限 | 6 万～9 万 | 12 万～20 万 | 按分片线性扩展 |
| 运维与数据一致性成本 | 最低 | 低，仅改配置 | 高，槽位迁移与事务受限 |
| 适用瓶颈类型 | 请求量小或命令重 | 网络包与协议解析瓶颈 | 单核计算已彻底打满 |

## 二、线程数压测与核心参数取舍

Redis 多线程 IO 只涉及三个参数：`io-threads`、`io-threads-do-reads` 以及编译期默认是否启用。重点全在 `io-threads` 该设几。官方文档给的经验值是不建议超过 8，且最好小于物理核数；但不同业务包长、Pipeline 深度和网卡速率差异极大，照搬文档容易踩偏。

我们没有直接改线上，而是用同配置压测机对齐网卡与存储，通过 `redis-benchmark` 跑阶梯测试：预填充 200 万随机 Key，Value 固定 256B，90% GET + 10% SET，并发 200 连接，Pipeline 分别测 1 和 16 两档。

### 2.1 读线程开关的取舍

`io-threads-do-reads` 是争议最大的开关。只开写线程时，主线程仍要自己处理所有读请求的解析，当 QPS 超过 15 万或单个请求包含几十条批量命令时，读解析很快会变成新瓶颈；但全部打开后，如果连接数不多且命令很短，线程之间争抢主线程同步屏障的时间反而变长。

我们在 200 连接、Pipeline=1 场景下做了对比：`io-threads 4` 不开读线程时 QPS 是 96,500，打开后升到 118,200，P99 从 2.1ms 降到 1.5ms。但连接数压到 16 个长连接时，开读线程反而让 P99 多 0.3ms，因为每轮事件循环都要等固定线程屏障汇合。

### 2.2 阶梯压测与拐点识别

压测脚本要固定 `--clients`、`--pipeline` 和 `-d` 数据长度，并且每次切换 `io-threads` 前用 `CONFIG RESETSTAT` 清空统计。最关键的是同步观察 `redis-cli --latency-history` 和服务端 `INFO` 里的 `instantaneous_ops_per_sec`，只看压测客户端汇总输出很容易忽略服务端断连重试。

```bash
#!/usr/bin/env bash
# 阶梯压测不同 io-threads 配置，结果落盘到 csv
HOST="127.0.0.1"
PORT="6379"
OUT="bench_io_threads.csv"
echo "threads,pipeline,qps,p99_ms" > "$OUT"

for t in 1 2 4 6 8 12; do
  redis-cli -h "$HOST" -p "$PORT" CONFIG SET io-threads "$t" >/dev/null
  redis-cli -h "$HOST" -p "$PORT" CONFIG SET io-threads-do-reads yes >/dev/null
  for p in 1 16; do
    redis-cli -h "$HOST" -p "$PORT" CONFIG RESETSTAT >/dev/null
    res=$(redis-benchmark -h "$HOST" -p "$PORT" -c 200 -n 200000 \
      -d 256 -t get,set --ratio 9:1 -P "$p" --csv -q 2>/dev/null)
    qps=$(echo "$res" | awk -F, '/GET/ {print $2; exit}')
    p99=$(echo "$res" | awk -F, '/GET/ {print $6; exit}')
    echo "${t},${p},${qps},${p99}" >> "$OUT"
    sleep 3
  done
done
```

注意上面每轮之间 `sleep 3` 是为了让 `io-threads` 动态扩容后的内存分配平稳下来，同时让软中断队列排空，否则压测瞬间的 backlog 会让后一轮数据虚高或虚低。

实测结果非常有说服力。在我们的 25GbE 网卡、Pipeline=16 场景下，`io-threads` 从 1 加到 4 吞吐几乎翻倍，到 6 时收益开始收窄，到 8 基本到顶，再往上开到 12 甚至 16，QPS 没涨反而因为线程同步和跨核缓存失效导致 P99 抬升。

| io-threads | 读线程开关 | Pipeline | QPS | P99 延迟 | 系统 CPU / 软中断 | 结论 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 否 | 1 | 78,400 | 2.4ms | 28% / 11% | 单核基线，明显受限于网络读写 |
| 2 | 是 | 1 | 102,600 | 1.9ms | 34% / 14% | 有明显收益，仍有余量 |
| 4 | 是 | 1 | 118,200 | 1.5ms | 39% / 18% | 性价比拐点区 |
| 6 | 是 | 1 | 123,900 | 1.4ms | 42% / 21% | 接近平台期，需配绑核更稳 |
| 8 | 是 | 1 | 125,100 | 1.6ms | 46% / 25% | QPS 仅增 1%，延迟开始回退 |
| 12 | 是 | 1 | 116,800 | 2.9ms | 55% / 33% | 同步屏障与争抢拖累，劣化明显 |

## 三、物理绑核与软中断隔离策略

阶梯压测把线程数定在了 6，但刚上线第二天晚高峰，P99 就从 1.4ms 突然抖动到 5.8ms，一分钟后自己又恢复了。抓 `mpstat -P ALL 1` 发现虽然 32 个逻辑核整体利用率只有 22%，却有那么 3 个核长期飙到 90% 以上，其他核很闲。

这就是典型的操作系统调度漂移问题：Redis 主线程和 6 个 IO 线程在多路 NUMA 机器上被四处乱甩，有时甚至跨 NUMA 节点访问内存；更糟糕的是，网卡中断和软中断也跑在同样的核上，一旦赶上突发流量，IO 线程和 `ksoftirqd` 互相抢占 CPU，延迟毛刺就冒出来了。

### 3.1 NUMA 与网卡队列对齐

我们这台机器是双路 16 核，NUMA 0 对应 CPU 0～15，NUMA 1 对应 CPU 16～31，万兆/25G 网卡插在 NUMA 0 的 PCIe 插槽上。如果 Redis 进程被调度到 NUMA 1 去运行，每次读写网卡内存都要走 QPI 总线，实测延迟中位数会多出 0.4ms，高并发下毛刺翻倍。

正确做法分三步：先查网卡属于哪个 NUMA 节点，再把 Redis 实例、主线程和所有 IO 线程钉死在同一 NUMA 节点的独占核上，最后确保网卡 RX/TX 队列中断也落在该节点内的独立核里，不和 IO 线程共享核心。

### 3.2 中断与业务核物理隔离

具体怎么分核？以 NUMA 0 的 0～15 号核为例，我习惯把 0～1 核留给系统服务和 SSH，2～7 核专门跑网卡中断与 `ksoftirqd`，8～9 核留给 Redis 主线程，10～15 核分给 6 个 IO 线程，做到一核一线程。如果机器上还有绑核限制，至少要把 IO 线程和网卡中断拆开。

```bash
# 1. 关闭自动均衡中断，避免跑到隔壁 NUMA
systemctl stop irqbalance && systemctl disable irqbalance

# 2. 查看网卡中断号与队列数
ethtool -l eth0
grep eth0 /proc/interrupts | awk '{print $1, $NF}'

# 3. 把 eth0 的队列中断限定到 CPU 2-3（NUMA 0）
for irq in $(grep eth0 /proc/interrupts | awk -F: '{print $1}'); do
  echo 0c > /proc/irq/${irq}/smp_affinity   # 0x0c = CPU 2,3
done

# 4. 启动 Redis 时绑定到 NUMA 0 的 CPU 8-15
numactl --cpunodebind=0 --membind=0 \
  taskset -c 8-15 redis-server /etc/redis/redis.conf
```

别小看最后两行 `numactl` 和 `taskset` 的组合：光是 `taskset` 只能限定 CPU 核，不能约束内存分配节点；加上 `--membind=0` 后，Redis 的哈希表和客户端缓冲区都只从本地内存分配，跨节点远程访问彻底消失。

```ini
# /etc/redis/redis.conf 核心片断（绑核配套参数）
io-threads 6
io-threads-do-reads yes
tcp-backlog 4096
maxclients 60000
tcp-keepalive 300
tcp-nodelay yes
latency-monitor-threshold 50
latency-tracking yes
activerehashing no
slowlog-log-slower-than 10000
slowlog-max-len 1024
```

这里有两个容易忽略的取舍：把 `activerehashing` 设为 `no`，避免增量重哈希引发 20～50ms 尖峰；`latency-monitor-threshold` 设 50ms 而非 10ms，防止轻微抖动刷满环形缓冲。

| 绑核与隔离方案 | 实测 QPS | P99 延迟 | P99.9 延迟 | 主要问题与适用性 |
| --- | --- | --- | --- | --- |
| 不绑核 + irqbalance 默认 | 123,500 | 2.1ms | 8.4ms | 晚高峰调度漂移明显，不建议生产使用 |
| 仅 taskset 绑 IO 线程 | 125,200 | 1.6ms | 5.9ms | 仍有跨 NUMA 访存与中断争抢 |
| taskset + numactl 同节点 | 125,900 | 1.2ms | 4.1ms | 收益明显，部署较简单 |
| 同节点 + 中断与 IO 核分离 | 126,400 | 1.1ms | 2.7ms | 最优，毛刺消除，CPU 核需 ≥16 核 |
| isolcpus 全隔离 + 内存大页 | 126,800 | 1.0ms | 2.3ms | 极致低延迟场景，需改内核启动参数 |

## 四、瓶颈定位与监控指标拆解

多线程 IO 调优最怕“拍脑袋加减线程”。我们团队定过一条死规矩：只要压测或线上出现延迟毛刺，先别动配置，必须按四层指标拿齐证据链，证明瓶颈到底落在用户态解析、内核态系统调用、网卡软中断还是内存分配上。

### 4.1 一次 P99 翻倍的复盘

讲个真实案例。去年双十一预热，某电商秒杀实例在把 `io-threads` 从 4 调到 8 并且开了 `io-threads-do-reads yes` 后，QPS 只从 11.5 万涨到 12.1 万，但 P99 从 1.5ms 跳到了 4.6ms。当时值班同学第一反应是回滚，但我觉得数据不对劲，先抓了一把现场。

用 `perf top -p <pid>` 看热点函数，`futex` 和 `pthread_mutex` 占了 19%（基线仅 2%）；`pidstat -t` 显示主线程 `%system` 只有 8%，但上下文切换高达 11 万次/秒。结合 `ss -tni` 写包不足 64 字节，可见小包高并发下 8 线程抢锁开销过大，并非 CPU 不足。

### 4.2 四层指标定位法

排查时按自底向上顺序看四层：软中断与网卡丢包、`pidstat -t` 的线程级 `usr/sys/cswch`、`INFO latencystats` 与事件统计、`slowlog` 及客户端超时，每层固定两三个命令，五分钟即可定性。

```python
# collect_redis_io.py: 延迟分桶与高系统态核采集
import subprocess

def get_latency(port=6379):
    out = subprocess.check_output(
        ["redis-cli", "-p", str(port), "INFO", "latencystats"], text=True
    )
    return {
        ln.split(":", 1)[0].removeprefix("latency_percentiles_usec_"):
        ln.split(":", 1)[1].strip()
        for ln in out.splitlines()
        if ln.startswith("latency_percentiles_usec_")
    }

def hot_cores(limit=40.0):
    out = subprocess.check_output(["mpstat", "-P", "ALL", "1", "1"], text=True)
    rows = [ln.split() for ln in out.splitlines()]
    return [(c[1], c[5]) for c in rows
            if len(c) >= 6 and c[1].isdigit() and float(c[5]) > limit]

if __name__ == "__main__":
    print(get_latency(), hot_cores())
```

再补充一个常用观察命令组合，方便现场直接比对。下面的输出快照就是那次 P99 翻倍时的铁证：`kworker` 与 `ksoftirqd` 不忙，但 IO 线程的 `nvcswch/s` 异常飙升，同时 `pidstat` 显示每秒自愿上下文切换达到 11.4 万。

```text
$ pidstat -t -p 18422 1 3
15:20:11  UID  THREAD  TID   %usr  %system  %CPU  cswch/s nvcswch/s
15:20:12 root  redis  18422  4.12   0.85    5.01     120     0
15:20:12 root  redis  18431  1.05   6.20    7.25   18420  14210
15:20:12 root  redis  18432  1.10   6.45    7.55   17950  13880

$ perf top -p 18422 --stdio | head -n 8
 19.42%  redis-server  [.] __lll_lock_wait
 11.87%  redis-server  [.] syncWithIOThreads
  7.33%  redis-server  [.] readQueryFromClient
```

拿到这些证据后，我们把 IO 线程从 8 降回 5 并保持绑核，同时让业务把批量拉取改为 Pipeline=16，QPS 稳到了 12.6 万，P99 落回 1.2ms。如果不做四层拆解，只会在线程数和网卡参数之间盲目往返试错。

| 瓶颈层次 | 核心观测指标 | 典型现象 | 处置动作 |
| --- | --- | --- | --- |
| 网卡与软中断层 | `ethtool -S` 丢包、`mpstat %soft` | 单核软中断 70%+、`rx_dropped` 增长 | 拆网卡队列，中断与 IO 线程分离 |
| 内核态 IO 层 | `pidstat %system`、`strace -c` | `write/read` 系统调用占比过半 | 开启多线程 IO，客户端加大 Pipeline |
| 用户态主线程 | `perf top`、`INFO commandstats` | 单命令 `usec_per_call` 高或主线程 99% | 优化大 Key、拆分 Lua 脚本或分片 |
| 延迟同步层 | `nvcswch/s`、`futex` 热点占比 | IO 线程多但 QPS 不涨、P99 上升 | 下调 `io-threads`，减少同步屏障竞争 |

## 五、大包传输与连接风暴调优实践

除了线程数，Redis 在真实业务里经常踩在网络层的坑里。尤其是把 Redis 当轻量消息队列或者缓存大 JSON 对象的场景，一个 4KB 的 Value 经过多次读写，网络吞吐和协议拷贝开销会彻底吞掉多线程 IO 的收益。

### 5.1 大 Value 下的吞吐衰减

我们在压测环境把 Value 从 64B 一路放大到 16KB，固定 6 个 IO 线程和 200 并发，观察吞吐衰减曲线。可以明显看到，当 Value 超过 1KB 后，瓶颈逐渐从 Redis 协议解析转向内核 socket 发送缓冲以及网卡带宽；超过 4KB 时，多线程带来的 QPS 提升从 1.6 倍收窄到 1.12 倍。

结论很明确：单 Key Value 尽量控制在 1KB 内，超 2KB 的对象优先拆 Hash 字段或只缓存对象存储指针。避不开大 Value 时线程可提到 8，同时调大发送队列与 `net.core.wmem_max`，并控制单连接频率防队头阻塞。

| Value 大小 | 6 线程 QPS | 有效带宽 | 相对 1 线程增益 | 生产建议 |
| --- | --- | --- | --- | --- |
| 64B | 145,000 | 135 Mbps | 1.68x | 典型缓存值，多线程收益最高 |
| 256B | 126,000 | 410 Mbps | 1.61x | 常规业务推荐区间 |
| 1KB | 82,500 | 1.15 Gbps | 1.42x | 需配合 Pipeline 或拆 Hash |
| 4KB | 36,200 | 1.78 Gbps | 1.21x | 避免高频读写，改对象存储 |
| 16KB | 11,800 | 2.05 Gbps | 1.08x | 强力禁止，网卡与 GC 压力极大 |

### 5.2 连接数与超时兜底

高连接数下效果最好，但要同步把 `maxclients`、`ulimit -n`、`tcp-backlog`（511 调到 4096）和 `net.core.somaxconn` 对齐，否则重连风暴会在 `accept` 队列卡顿。再加网关随机指数退避与连接池上限，日均可重连次数从 42 万压到 3 千以内。

## 六、延迟跟踪与客户端批处理技巧

很多人调完 Redis 服务端参数就以为万事大吉，其实客户端发包方式能把多线程 IO 的效率放大一倍。Redis 的 IO 线程调度是按事件循环批次同步屏障收发的，单条请求来回一次至少要经过两轮主线程与 IO 线程同步，而一条 Pipeline 里塞 16 个命令只要走一遍屏障。

### 6.1 Pipeline 摊薄系统调用

在 Java 和 Python 业务代码里，优先用客户端自带的 MGET、MSET 或 Hash 批量命令；实在跨 Key 类型时才用原生 Pipeline。批量大小不是越大越好，网络上单次响应超过 64KB 会引发 TCP 分包和客户端内存抖动，单批 16～32 条、总载荷控制在 8KB 以内最稳妥。

下面脚本按每批 32 条做 Pipeline 写入，并读取 Redis 7 延迟直方图核对内部执行耗时：

```python
# batch_and_verify.py: 32条一批 Pipeline 写入并检查 Redis 7 延迟直方图
import time
import redis

r = redis.Redis(host="127.0.0.1", port=6379, decode_responses=True)
pipe = r.pipeline(transaction=False)
t0 = time.perf_counter()
for i in range(32000):
    val = "x" * 256
    pipe.set(f"io:bench:{i}", val)
    if (i + 1) % 32 == 0:
        pipe.execute()
elapsed = time.perf_counter() - t0
print(f"32k writes in {elapsed:.2f}s => {32000/elapsed:.0f} ops/s")

r.execute_command("LATENCY RESET")
hist = r.execute_command("LATENCY HISTOGRAM get set")
for cmd, data in hist.items():
    tops = sorted(data.items(), key=lambda kv: int(kv[0]), reverse=True)[:3]
    print(cmd, "top buckets(us->count):", tops)
```

### 6.2 延迟直方图采样

相比老版本 `--latency`，Redis 7 的 `LATENCY HISTOGRAM` 提供按命令维度的微秒级直方图且开销极低；它配合 `latency-tracking yes` 和 50ms 阈值能捕获 `fork`、`expire-cycle` 等事件。我们靠它提前三天发现 RDB 持久化抖动，把频繁快照改成了低峰复制。

## 七、六个高频坑与踩坑复盘

多线程 IO 落地过程中，我们合并同类项后最值得提醒团队的坑有六个，尤其是前三个，几乎每个团队都要踩一遍。

第一坑是把 `io-threads` 直接等于物理核数甚至翻倍，以为越多越快，结果在 32 核机器上配了 24 个 IO 线程，每次事件循环等所有线程汇合，CPU 没打满但 P99 直接炸到 15ms。第二坑是只改 `io-threads` 却忘了 `io-threads-do-reads yes`，读阶段依然在主线程串行，压测只涨 15% 就误以为多线程 IO 没用。

| 序号 | 高频坑现象 | 根因定位 | 正确做法 |
| --- | --- | --- | --- |
| 1 | 线程数调大后 QPS 不涨、P99 飙升 | `io-threads` 超过业务并发收益拐点，同步屏障与锁争抢 | 先阶梯压测，典型取 4～8 且小于可用核数 |
| 2 | 开了多线程 IO 吞吐几乎没变化 | 未设 `io-threads-do-reads yes`，或命令本身重 | 核对读开关；命令重则优化慢查询而非堆线程 |
| 3 | 晚高峰延迟周期性脉冲抖动 | Redis 跨 NUMA 调度或与软中断共核 | `numactl + taskset` 绑同节点并拆开中断核 |
| 4 | 动态调整线程数后内存异常上涨 | 频繁 `CONFIG SET` 伴随压测连接堆积 | 变更窗口前清空连接并观察 `used_memory` |
| 5 | 同机器多实例互相拖慢 | 多个 Redis 实例共用同一组 CPU 核和网卡队列 | 按实例划核分队列，并开启 cgroup cpuset 隔离 |
| 6 | 客户端单条阻塞拖垮全网 | 大 Key 删除或慢 Lua 长期占住主线程 | 用 UNLINK、拆脚本，配合慢日志与延迟直方图 |

另外还要警惕：给 6 个 IO 线程只配 2 核容器配额、拿 `127.0.0.1` 回环压测结果套物理网卡（虚高约 30%）、忽略 TLS 加密线程抢占核心，以及变更未留回滚开关。所有参数应进配置仓库，灰度重载 15 秒内可恢复。

## 八、上线前检查清单与验收

多线程 IO 不是改完 `redis.conf` 就算完事，它把 Redis 从单核部件变成了受操作系统调度、网卡中断和 NUMA 拓扑共同影响的系统工程。所以我们在每个生产集群变更前都强制走一遍检查清单，任何一项不通过都不允许切流量。

验收标准也量化成硬指标：目标业务 QPS 相对基线提升至少 25%，P99 延迟不高于基线且绝对值小于 2ms，`ksoftirqd` 单核占用不超过 30%，每秒上下文切换低于 5 万次，并且连续观察 72 小时无 50ms 以上延迟事件激增。

```bash
# preflight_check.sh: 上线前自动核对线程配置与绑核状态
PID=$(pgrep -n redis-server)
echo "== 配置确认 =="
redis-cli CONFIG GET io-threads io-threads-do-reads tcp-backlog maxclients

echo "== 进程 NUMA 与 CPU 亲和性 =="
numactl --show | head -n 6
taskset -cp "$PID"

echo "== 线程数量核对（主线程 + IO线程） =="
ls /proc/"$PID"/task | wc -l

echo "== 网卡丢包与软中断 =="
ip -s link show eth0 | grep -E "RX:|TX:|dropped"
mpstat -P ALL 1 1 | awk '$5>20 {print "HOT_SOFT:", $0}'
```

最后把核心监控告警固化成 Prometheus 规则，盯住吞吐断崖、线程 CPU 饱和和软中断异常三个维度。千万不要只配一个 `redis_up`，多线程 IO 场景下进程活得很好但延迟已经烂掉的情况太常见了。

```yaml
groups:
  - name: redis-io-threads-alerts
    rules:
      - alert: RedisIoSoftirqHigh
        expr: rate(node_softnet_stat_cpu_softnet_dropped[2m]) > 5
        for: 2m
        labels: { severity: warning }
        annotations:
          summary: "网卡软中断出现丢包，检查中断绑核与队列"
      - alert: RedisHighP99Latency
        expr: histogram_quantile(0.99, rate(redis_command_duration_seconds_bucket[5m])) > 0.004
        for: 3m
        labels: { severity: critical }
        annotations:
          summary: "Redis P99 超过 4ms，核对 IO 线程竞争与慢查询"
      - alert: RedisCpuThrottled
        expr: rate(container_cpu_cfs_throttled_periods_total[5m]) > 10
        for: 2m
        labels: { severity: warning }
        annotations:
          summary: "容器 CPU 配额限流，多线程 IO 正在发生内核争抢"
```

下面这张上线前检查清单建议贴进发布单，逐项注明责任人与验证命令；确认主线程 `INFO` 中 `used_cpu_user_main_thread` 无异常攀升后，再逐步放量。

| 检查项 | 验收标准 | 验证方式 | 不通过处置 |
| --- | --- | --- | --- |
| 线程数配置 | 4～8 且小于可用逻辑核数 | `redis-cli CONFIG GET io-threads` | 按阶梯压测结果回调 |
| 读线程开关 | 高并发读场景已启用并压测确认 | `CONFIG GET io-threads-do-reads` | 结合连接数与 P99 决定 |
| NUMA 与绑核 | 进程与内存同节点，中断不共核 | `numactl --show` 与 `taskset` | 修正启动脚本重新拉起 |
| 文件与连接上限 | `maxclients` 小于 `ulimit -n` 余量 | `ulimit -n` 与 `INFO clients` | 提前调整 systemd limit |
| 客户端批量策略 | 关键链路 Pipeline 16～32 | 客户端压测 QPS 与带宽 | 接入 MGET 与批量接口改造 |
| 观测与延迟阈值 | 50ms 延迟事件与 P99 告警齐备 | 触发一次压测看告警是否送达 | 补齐指标与值班通知 |
| 回滚预案 | 保留旧配置包，15 秒可切换 | 灰度演练回退一次 | 禁止无备份变更上线 |

把多线程 IO 用对其实不复杂：先用阶梯压测找到 4～8 之间的拐点，再在同一 NUMA 节点拆开中断核和 IO 线程，最后用四层指标和延迟直方图守住毛刺。只要不迷信“核多就拉满线程”，Redis 的网络吞吐极限完全可以稳稳抬高一个台阶。
