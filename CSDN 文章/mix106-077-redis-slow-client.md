# Redis 慢客户端诊断实战：CLIENT LIST 排查与治理

> 线上 Redis 集群隔三差五出现 200ms 以上的延迟毛刺，业务报错指向五花八门的下游，查了两天才定位到几个慢客户端。
> `CLIENT LIST` 藏着 `omem`、`tot-net-out`、`cmd` 等关键字段，但真正会读的人并不多。
> 这篇复盘一次真实排查：从延迟监控到字段解读，再到客户端参数、缓冲区限制与告警落地。

## 一、一次主从延迟毛刺复盘

事情发生在去年十一月，我们的 Redis 集群是 3 主 3 从，单实例峰值 QPS 约 6.5 万，平均延迟 0.4ms。但从某天晚上开始，业务侧每分钟会有几次 150ms 到 300ms 的接口抖动，持续大约 3 秒又恢复。

这类问题最折磨人的地方在于不可复现。白天压测怎么都跑不出来，晚上高峰一过又风平浪静，监控大盘上只有几根转瞬即逝的毛刺，像极了网络偶发抖动。

### 1.1 业务侧的现象

业务同学最早怀疑的是 MySQL 慢查询和下游 HTTP 超时，唯独没怀疑 Redis。因为 Redis 监控上的平均值几乎没动，直到我把 `INFO latencystats` 和 `latency` 的采样打开，才发现 `event_loop` 相关事件在抖动时段有明显峰值。

更诡异的是，抖动只出现在其中一个主库，从库和另外两个主库都正常。这排除了集群整体网络问题，也排除了大 key 全局扫描。

为了把毛刺对应到具体时间点，我写了个循环，每 5 秒记录一次 `LATENCY LATEST` 和 `INFO clients` 的关键值，连续采集了一晚。第二天把峰值时间戳和业务报错日志对齐，误差不超过一秒，基本可以确认延迟来源于 Redis 自身事件循环。

### 1.2 慢客户端如何拖垮主库

Redis 是单线程处理命令的，网络读写也在这个事件循环里。当一个客户端响应慢，内核 socket 的发送缓冲区被写满，Redis 就会给该连接注册可写事件，每次事件循环都要处理它。

更要命的是输出缓冲区不断堆积。当 `client-output-buffer-limit` 没有限制普通客户端时，一个只读不取的消费者就能让缓冲区涨到几百 MB，随后触发内存拷贝和回收，整个主线程被拖慢。

| 现象 | 表面原因 | 真实原因 | 排查入口 |
| --- | --- | --- | --- |
| 延迟毛刺 200ms | 网络抖动 | 慢客户端缓冲区堆积 | `CLIENT LIST` 的 `qbuf` 与 `omem` |
| 主库内存缓慢上涨 | 数据增长 | 输出缓冲区未释放 | `INFO clients` 与 `mem_clients_normal` |
| 单节点 CPU 抖动 | 热点命令 | 大 key 序列化 | `SLOWLOG` 与 `--bigkeys` |
| 偶发超时 | 下游慢 | 连接池耗尽 | 客户端监控与 `connected_clients` |

这张表是排查到第三天时整理的，前面两天基本都在错误的假设里打转。

回头看还有一个佐证：出问题的主库上 `mem_clients_normal` 在抖动时段从 3MB 涨到 190MB，而 key 总数和内存碎片率都没有变化。内存被客户端连接吃掉，这个信号当时被我们忽略了，因为大盘只画了总内存。

## 二、CLIENT LIST 字段解读

真正定位靠的是 `CLIENT LIST`。很多人只看 `addr` 和 `cmd`，其实关键信息在缓冲区与网络统计字段里。

这个命令返回的字段有二十多个，但日常排障真正需要看的只有六七个：连接标识、当前命令、空闲时间、输入输出缓冲区、积压条目数和累计流量。剩下的字段用于辅助判断协议版本、事务状态和订阅关系。

### 2.1 核心字段与含义

执行 `redis-cli CLIENT LIST` 会返回每行一个连接，字段以空格分隔。我挑出最有价值的几个：

| 字段 | 含义 | 关注阈值 | 异常解读 |
| --- | --- | --- | --- |
| id | 连接唯一编号 | 无 | 配合 `CLIENT KILL` 使用 |
| addr | 客户端地址 | 无 | 用于定位具体实例 |
| name | 连接名字 | 空 | 没设名字难定位 |
| resp | 协议版本 | 2 或 3 | RESP3 显示为 3 |
| age | 连接存活秒数 | 超过 3600 | 长连接需确认是否泄漏 |
| idle | 空闲秒数 | 长期为 0 | 持续有请求或在重试 |
| flags | 连接标志 | N 或 P | `P` 表示订阅模式 |
| qbuf | 输入缓冲区 | 超过 16KB | 命令过大或管道堆积 |
| omem | 输出缓冲区 | 超过 10MB | 慢消费者典型特征 |
| tot-net-out | 累计发送流量 | 突增 | 大 key 或批量读取 |
| cmd | 当前命令 | eval 或 keys | 高风险命令 |

这些阈值不是凭空定的。按单实例 6.5 万 QPS 估算，单连接平均吞吐在 40KB/s 左右，一旦某条连接 `omem` 超过 10MB 并持续 5 秒，就意味着服务端已经替它缓存了近 15 秒的响应，事件循环迟早会被拖慢。

### 2.2 真实输出长什么样

下面是我当时抓到的一段脱敏输出，重点看 `order-reader` 这个连接：`omem` 已经涨到 46MB，`cmd=get` 却一直卡着。

```text
id=48213 addr=10.20.3.18:51422 fd=287 name=order-reader age=8921 idle=0 flags=N db=0
sub=0 psub=0 ssub=0 multi=-1 qbuf=26 qbuf-free=20448 argv-mem=0 multi-mem=0 rbs=1024
rbp=0 obl=0 oll=832 omem=48234496 tot-mem=48242672 events=r cmd=get user=default

id=48214 addr=10.20.3.19:43118 fd=288 name=order-writer age=8120 idle=0 flags=N db=0
sub=0 psub=0 ssub=0 multi=-1 qbuf=0 qbuf-free=0 argv-mem=0 multi-mem=0 rbs=1024
rbp=0 obl=0 oll=0 omem=0 tot-mem=16456 events=r cmd=set user=default
```

看到 `oll=832` 和 `omem=48MB` 时基本就可以确定了：这个连接积压了 832 个待发送的回复包，而客户端读取速度远远跟不上。

一个健康的连接，`omem` 通常是个位数 KB，`oll` 为 0。`oll` 表示输出列表长度，一旦持续不为 0，就说明客户端消费慢于生产速度。

这里最难受的是没有 `name` 的连接。翻查输出时我发现另外 11 条 `omem` 超标的连接都显示 `name=-`，只能靠 `addr` 去核对容器网段，多折腾了大半天。从那以后我们把 `CLIENT SETNAME` 列为接入规范里的强制项。

命名规范我们约定成 `服务名-环境-序号`，比如 `order-reader-prod-01`，最长不超过 32 个字符。排查时只看名字就能定位到具体部署单元，不必再拿 IP 去翻容器清单。这个改动看起来很小，但每次故障复盘都能省下十几分钟。

## 三、用脚本聚合筛出慢客户端

`CLIENT LIST` 原始输出信息量很大，人工肉眼扫几百行不现实，必须靠命令或脚本聚合。

### 3.1 一行命令快速过滤

应急时来不及写脚本，最简单的办法是把 `CLIENT LIST` 导出来按 `omem` 排序：

```bash
redis-cli -h 10.20.1.10 -p 6379 CLIENT LIST \
  | awk '{for(i=1;i<=NF;i++){if($i ~ /^omem=/){split($i,a,"="); om[a[2]]=$0}}}
         END{for(k in om) print k, om[k]}' \
  | sort -nr | head -10

# 同时看一眼汇总
redis-cli INFO clients | grep -E 'connected_clients|client_recent_max_output_buffer'
```

`awk` 这行写起来有点绕，其实核心就是按 `omem=` 建索引再按数值倒序。

这条命令在应急时能快速把最大的连接捞出来，但每次换机器都要重敲一遍，括号和分号极易打错。我把它和另外两个常用变体写进了运维手册，并做成别名，值班同事直接复制即可。

需要提醒的是，`awk` 的 `asort` 扩展并非所有发行版都支持，上面的写法只依赖标准数组和 `sort` 外部命令，在精简容器镜像里也能跑。如果实例有上万个连接，输出会很长，建议把 `CLIENT LIST TYPE normal` 一起用上，先过滤掉订阅和复制连接再排序，结果会更干净。

### 3.2 Python 聚合分析

生产上我更推荐 Python 脚本，因为它还能同时做字节换算、按 `name` 聚合，并输出到日志便于回溯。

```python
import socket

def client_list(host="10.20.1.10", port=6379):
    s = socket.create_connection((host, port), timeout=2)
    s.sendall(b"*2\r\n$6\r\nCLIENT\r\n$4\r\nLIST\r\n")
    buf = b""
    while not buf.endswith(b"\r\n"):
        buf += s.recv(65536)
    s.close()
    return buf.decode("utf-8", "ignore")

def parse(line):
    kv = dict(x.split("=", 1) for x in line.split() if "=" in x)
    return kv.get("name") or "-", int(kv.get("omem", 0)), int(kv.get("oll", 0)), kv.get("cmd")

rows = [parse(ln) for ln in client_list().splitlines() if "addr=" in ln]
rows.sort(key=lambda r: r[1], reverse=True)
for name, omem, oll, cmd in rows[:10]:
    print(f"{name:16} omem={omem/1048576:8.2f}MB oll={oll:6} {cmd}")
```

脚本输出会直接给出排名前十的 `name`、输出缓冲区大小和积压条目数。如果同一个 `name` 下所有连接 `omem` 都偏高，基本可以断定是该消费者的读取线程或连接池配置有问题。

实际排查时，我就是靠这个脚本锁定了 `order-reader`：它一共 8 个连接，其中 6 个 `omem` 超过 20MB，剩下 2 个刚好空闲。继续追代码发现该服务批量拉取用户订单列表，单次 `mget` 取 5000 个 key，但消费端每轮只处理前 100 个然后休眠 200ms，剩下的全堆在服务端输出缓冲区里。

修复方式很朴素：把单批数量从 5000 降到 500，改用逐页异步消费，并在拉取前先检查队列积压。改动上线后 `order-reader` 的 `omem` 峰值从 48MB 回落到 200KB 以内，主库延迟毛刺随之消失。

## 四、网络延迟与缓冲区定位

找到慢客户端只是第一步，接下来要区分是“客户端不读”还是“网络真的慢”，两者的处置完全不同。

### 4.1 从缓冲区和流量判断

我的判断顺序是：先看 `omem` 和 `oll`，再看 `qbuf`，最后看网络统计。`omem` 高且持续增长，说明服务端有数据待发而客户端不读；`qbuf` 高说明客户端发来的命令积压，通常是客户端管道一次塞太多。

```mermaid
flowchart TD
    A[业务延迟毛刺] --> B{延迟统计是否异常}
    B -- 否 --> C[排查下游与慢查询]
    B -- 是 --> D[抓取 CLIENT LIST]
    D --> E{omem 是否异常}
    E -- 是 --> F[定位 name 对应消费者]
    F --> G[检查客户端读取线程与连接池]
    E -- 否 --> H{qbuf 是否异常}
    H -- 是 --> I[调小 pipeline 批量]
    H -- 否 --> J[检查慢日志与大 key]
    G --> K[限流或踢掉连接]
    I --> L[复测延迟]
    J --> L
```

图里把判断顺序画清楚了：先排除非 Redis 因素，再判断输出缓冲区，最后才查命令本身。

还有一种情况要单独区分：服务端 `omem` 正常，但客户端侧感知延迟很高。这时我会在两端同时执行 `ss -tin` 观察 `send-q` 和重传计数，如果重传明显、内核发送队列堆积而应用层读写正常，问题多半在中间网络设备限速或丢包，而不是客户端消费能力。

另外还要看网卡队列和连接状态，`nstat -az TcpRetransSegs` 的增量如果和毛刺时间点重合，基本可以坐实链路问题。我们那次排查也曾怀疑过网络，最后对着时间轴排除了重传，才把注意力收回到 `omem` 上。

### 4.2 客户端输出缓冲区限制

Redis 默认对普通客户端没有输出缓冲区限制，这在没有慢客户端时是安全的，一旦有慢消费者就会失控。我们最终设置了软硬限制：

```text
# redis.conf
client-output-buffer-limit normal 256mb 64mb 60
client-output-buffer-limit replica 512mb 128mb 60
client-output-buffer-limit pubsub 32mb 8mb 60
timeout 300
tcp-keepalive 60

# 命令行动态生效，无需重启
CONFIG SET client-output-buffer-limit "normal 256mb 64mb 60"
```

参数含义是：硬限制 256MB 立即断开，软限制 64MB 持续 60 秒断开。注意 `pubsub` 要单独收紧，订阅连接的输出缓冲区最容易膨胀。

这里有个版本差异值得提醒：Redis 7.x 中从库类别名称已经从 `slave` 改成 `replica`，我们升级时就因为巡检脚本还在匹配旧配置，回读校验连续报错了两天。配置项改动一定要同步更新自动化检查的解析规则。

上线顺序上我们也很克制，先在一个从库应用限制并观察 48 小时，确认没有误踢正常连接，再推到全部实例。期间 `order-reader` 被踢过几次，正好验证了规则确实生效。

## 五、客户端侧连接池参数调优

服务端限制只是兜底，根治还得改客户端。我们排查的是 Java 服务加一个 Python 对账任务，两者的慢点完全不同。

### 5.1 连接池参数取舍

| 参数 | 旧值 | 新值 | 取舍理由 |
| --- | --- | --- | --- |
| maxTotal | 200 | 64 | 单实例 9 万 QPS 用不到 200 |
| maxIdle | 200 | 48 | 减少空闲连接占用和泄漏风险 |
| minIdle | 50 | 16 | 保留少量热连接降低建连抖动 |
| maxWaitMillis | -1 | 800 | 禁止无限等待导致线程堆积 |
| testOnBorrow | false | true | 避免取到已被服务端断开的连接 |
| soTimeout | 0 | 1500 | 超时主动释放，不占连接 |

`maxWaitMillis=-1` 是当时最大的隐患。下游一慢，线程池里的线程全部卡在获取连接上，表现为业务接口雪崩，但 Redis 自己看起来一切正常。

调整后的效果比较直观：两周后单台服务的连接数峰值从 1400 降到 900，获取连接的等待时间 P99 从 400ms 掉到 3ms 以内，空连接告警也基本不再出现。

开启 `testOnBorrow` 会带来一次额外的心跳校验，压测时单次获取连接的耗时会增加约 0.2ms，但相比拿到失效连接后触发业务报错的代价，这个开销完全可以接受。真正需要权衡的是校验超时，不能设得太长，否则连接池在异常时会变慢。

### 5.2 超时与重试约束

客户端配置看起来无害，组合起来很容易放大故障。我把最终生效的配置固化下来：

```yaml
redis:
  pool:
    max-total: 64
    max-idle: 48
    min-idle: 16
    max-wait: 800ms
    test-on-borrow: true
  timeout: 1500ms
  read-retry: 1
  connect-timeout: 500ms
  circuit-breaker:
    failure-rate: 50%
    window: 10s
    min-requests: 20
```

这里有两个原则：重试次数只保留 1 次且必须带退避，避免故障时重试风暴；超时时间要大于 P99 延迟的 3 倍、小于上游接口超时，才能保证错误快速暴露。

对那个 Python 对账任务，我们单独收紧了配置：连接池上限 32、读超时 500ms、单批 500 个 key 并休眠 50ms。它不再追求跑满带宽，而是把吞吐控制在服务端能承受的匀速水平，慢消费的问题从源头消失了。

## 六、大 key 与热点命令治理

慢客户端之外，大 key 和慢命令也是延迟毛刺的常见来源，必须一并排查。

### 6.1 慢查询日志排查

开启慢日志后，我们设 `slowlog-log-slower-than 10000`（10 毫秒）和 `slowlog-max-len 1024`，抓到了几个意料之外的操作：

```bash
redis-cli -h 10.20.1.10 SLOWLOG GET 20
# 查看慢查询数量
redis-cli -h 10.20.1.10 SLOWLOG LEN
# 导出慢日志摘要，按命令聚合
redis-cli -h 10.20.1.10 SLOWLOG GET 128 \
  | grep -E '^[0-9]+\)' -A 2 | grep -v '^--' | awk 'NR%3==2 {print $2}' \
  | sort | uniq -c | sort -nr | head -10
```

结果里 `keys`、`hgetall`、`smembers` 三个命令占了七成。`keys` 直接禁用，`hgetall` 要求按字段 `hmget`，`smembers` 改为分页扫描或改用集合去重后的缓存结果。

剩下三成里，`zrangebyscore` 不带 limit 的调用和 `sort` 各占一半，我们也在代码规范里列为禁止项。禁止 `keys` 不能只靠口头约定，最终通过 Redis ACL 直接收回了生产账号在这几个命令上的执行权限，误调用会立刻报错。

### 6.2 大 key 扫描与拆分

定期扫描大 key 我用 `--bigkeys` 做粗筛，再用 Python 精确采样元素数量，避免高峰期阻塞。

```python
import subprocess

def bigkeys(host):
    out = subprocess.check_output(
        ["redis-cli", "-h", host, "--bigkeys"], text=True)
    return [ln for ln in out.splitlines() if "Big" in ln or "bytes" in ln]

for line in bigkeys("10.20.1.10"):
    print(line)
```

扫描本身会全库遍历，要放在凌晨低峰并配合 `--i` 参数降低扫描频率。对确认的大 key，优先按业务维度拆分，比如把全量用户集合拆成按用户号取模的 16 个子集合。

`--bigkeys` 只给每个类型的最大值，容易漏掉“差点超标”的一批 key。我们会再用 `MEMORY USAGE` 对候选 key 采样，并统计各类型的元素分布，把长尾画出来。一次扫描发现有一个用户标签 hash 存了 120 万个字段，拆成 16 个分桶后单 key 内存从 310MB 降到 20MB 左右。

我们对大 key 的判定标准按类型分开：字符串超过 10KB、集合或 hash 元素超过 5000 个、列表长度超过 1 万，就列入观察名单；超过三倍阈值必须排期拆分。标准写进规范后，评审新需求时就能提前拦住不合理的结构设计。

## 七、代理与监控体系建设

单个实例排查清楚后，我们把经验固化到代理和监控里，让同类问题下次能提前发现。

### 7.1 代理层超时配置

我们在客户端和 Redis 之间加了一层代理，代理侧的超时如果大于客户端，就会出现“客户端以为断了、代理还在排队”的假死。最终配置如下：

```yaml
proxy:
  listen: 0.0.0.0:6379
  backend_timeout: 2s
  client_timeout: 2s
  max_clients: 8000
  slow_client_kick_ms: 3000
  slow_client_buffer_kb: 16384
```

代理侧 `slow_client_buffer_kb` 设成 16MB 并开启慢客户端踢出，能在服务端缓冲区堆积前先做一层拦截。

三层超时还要保持单调关系：客户端读超时 1.5 秒、代理超时 2 秒、服务端 `timeout` 300 秒，越靠近调用方越短。这样超时总是从最外层先触发并向上暴露，不会出现内层早已断开、外层还在傻等的情况。

### 7.2 监控指标与告警

延迟毛刺很难靠平均值发现，必须看分位数和客户端指标。下面是我落地的告警规则：

```yaml
groups:
  - name: redis-slow-client
    rules:
      - alert: RedisHighLatency
        expr: histogram_quantile(0.99, rate(redis_command_duration_seconds_bucket[5m])) > 0.05
        for: 2m
      - alert: RedisOutputBufferHigh
        expr: redis_client_output_buffer_bytes > 64 * 1024 * 1024
        for: 1m
      - alert: RedisBlockedClients
        expr: redis_blocked_clients > 10
        for: 1m
```

三条规则分别盯 P99 延迟、单个客户端输出缓冲区和阻塞客户端数，基本覆盖了慢客户端引发故障的全部前兆。

阈值不是拍脑袋定的，而是取了两周历史数据的 99.5 分位再上浮 20%，既能拦住异常，也不至于天天误报。规则上线前我们人为制造过一次慢消费压测，确认告警能在 90 秒内触发并带上实例和连接名标签，值班同学一眼就能定位到服务。

看板上除了 P99 延迟，我们还固定放了三条曲线：`client_recent_max_output_buffer`、`mem_clients_normal` 和 `blocked_clients`。这三条线在故障前通常先于业务错误抬头，盯住它们等于把发现时间提前了五到十分钟。

## 八、六个高频坑与上线前检查清单

### 8.1 六个高频坑点复盘

| 坑点 | 表现 | 根因 | 应对 |
| --- | --- | --- | --- |
| 只盯平均延迟 | P99 飙升平均值正常 | 毛刺被均值稀释 | 看 P95 与 P99 延迟直方图 |
| 连接没设 name | 无法定位来源 | 默认空名 | 统一 `CLIENT SETNAME` |
| 输出缓冲区不限 | omem 涨到几百 MB | 普通客户端无限制 | 配置软硬限制 |
| 无限等待连接 | 业务线程雪崩 | maxWaitMillis 为 -1 | 设置合理等待上限 |
| 慢日志阈值过大 | 漏掉 20ms 慢命令 | 未按业务调低阈值 | 设 10ms 并定期聚合 |
| 大 key 高峰扫描 | 扫描引发新毛刺 | `--bigkeys` 全库遍历 | 低峰限速执行 |

六条里代价最大的是第一条。平均值正常让我们整整晚了两天定位，期间反复排查 MySQL 和网关，还误重启了一次从库。后来我们把 P95 和 P99 写进了所有缓存组件的默认看板，不再只看均值。

### 8.2 上线前检查清单

| 检查项 | 标准 | 验证方式 |
| --- | --- | --- |
| 客户端命名 | 每个服务有唯一 name | `CLIENT LIST` 核对 |
| 缓冲区限制 | normal 与 pubsub 已设 | `CONFIG GET` 回读 |
| 连接超时 | 读超时 1.5s 内 | 压测注入慢后端 |
| 连接池上限 | 与服务 QPS 匹配 | 核对池配置与监控 |
| 慢日志 | 阈值 10ms 且开启 | `SLOWLOG LEN` 非零 |
| 大 key 巡检 | 每周低峰执行 | 巡检脚本报告 |
| 告警覆盖 | P99 与 omem 有告警 | 模拟触发验证 |
| 踢出预案 | 可手动 `CLIENT KILL` | 演练一次慢消费 |

慢客户端治理说到底就一句话：服务端设好上限，客户端设好超时，监控盯住分位数。三件事做到位，大多数延迟毛刺都能在业务感知之前被发现。

这次故障之后我们还补了一条经验：排查 Redis 延迟时先统一收集证据，再动手改配置。延迟采样、客户端列表、慢日志三份数据放在同一时间轴上对比，结论往往比猜测快得多，也避免像我们一样在错误的方向上空耗两天。
