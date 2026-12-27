# Redis 滑动窗口与漏桶限流实战：高并发压测与边界抖动

> 上线第一场大促的零点零二分，下游支付回调服务突然飙出 38% 的 502 错误，数据库连接池被瞬时打满到 400。
> 事后翻监控才发现，网关明明配了“每分钟 6000 次”的固定窗口限流，却在 59.8 秒到 00.2 秒的 400 毫秒内放进了将近 11,200 个请求。
> 那天夜里我们把限流底座全部重写成 Redis 滑动窗口与漏桶组合架构，并跑完三轮高并发边界压测，才算真正把毛刺压平。

## 一、一次秒杀回调引发的限流穿透

很多团队第一版限流都是用 Redis `INCR` 加 `EXPIRE` 搭起来的，代码不过十行，联调时也一切正常。

真正让人吃亏的，往往是流量在时间轴上并不均匀分布的那几秒钟。

### 1.1 固定窗口的双倍突发漏洞

假设某个第三方回调接口的保护阈值是 6000 次/分钟，对应窗口 `[00:00, 01:00)`。

上游重试队列刚好在第 59 秒攒满释放，瞬间打进 5800 次请求，计数器没有越界，全部放行。

两秒后的 `01:00`，计数器准点归零，另一批 5400 次重试紧跟着涌入，同样全部放行。

从单窗口统计看两次都没超限，但下游 DB 在短短两秒内承受了 11,200 次事务写入，连接池瞬间排队超时。

那次事故里，我们核心交易库的 P99 延迟从平时的 38ms 一路冲到 2420ms，一直持续了 47 秒才恢复。

### 1.2 网关与下游的容量错配现场

排查后我们发现，问题不只是“放多了”，还在于网关层与后端依赖层的流量形状完全不匹配。

订单查询接口能扛短时突发，只要总 QPS 不破上限，缓存就能兜住绝大部分读请求。

但短信网关、第三方清算渠道和写库事务接口，对**瞬时并发斜率**极度敏感，哪怕一秒内多来 30% 的脉冲，都会触发下游限频甚至熔断。

这让我确定了一条工程原则：网关入口用滑动窗口守住精确总量配额，脆弱下游前再串联一层漏桶做匀速整形。

## 二、滑动窗口与漏桶的核心机制拆解

在动手写 Lua 脚本之前，必须先厘清五种常见限流算法的数学边界、内存成本与适用位置。

盲目追“最精确”或“最省内存”，在真实压测下都会付出昂贵代价。

### 2.1 滑动窗口日志的时间戳精度

滑动窗口日志（Sliding Window Log）在 Redis 中通常用 ZSET 存储每一次通过的请求记录。

`score` 存毫秒级时间戳，`member` 存唯一请求 ID，每次校验先裁剪 `now - window_ms` 之前的过期成员。

接着读取当前集合基数 `ZCARD`，未达阈值就写入新成员并续期 TTL。

它的最大优势是**完全消灭固定窗口边界的双倍突发**，任意连续 `window_ms` 区间内通过的请求数都严格 ≤ 上限。

代价也很直接：每个通过的请求都要占一条 ZSET 节点，高 QPS 且长窗口的场景下内存会线性膨胀。

### 2.2 漏桶的恒定速率与队列模型

漏桶（Leaky Bucket）的物理隐喻非常直观：水从顶部以任意突发速度倒进桶里，底部始终以固定速率向外滴水。

在无状态网关里，我们很少真的开一条后台线程去定时“滴水”，而是采用**惰性计算**模型。

桶里只保存两个字段：当前水位 `water` 和上次结算时间戳 `last_ts`。

每次新请求到达时，先按 `(now - last_ts) * leak_rate` 算出这段时间漏掉了多少水，把水位扣减到不低于 0。

再判断 `water + 1` 是否超过桶容量 `capacity`；没超就加一放行，超了就拒绝或返回建议等待毫秒数。

```mermaid
flowchart LR
    Req["高并发请求"] --> Edge{"限流策略选择"}
    Edge -->|"配额精准控制"| SW["滑动窗口 ZSET"]
    SW --> SW1["ZREMRANGEBYSCORE 清理过期"]
    SW1 --> SW2{"ZCARD < limit?"}
    SW2 -->|"是"| SW3["ZADD 写入唯一成员并放行"]
    SW2 -->|"否"| Rej1["返回 429 与 Retry-After"]
    Edge -->|"下游匀速整形"| LB["漏桶 Hash"]
    LB --> LB1["按 elapsed 计算漏出水量"]
    LB1 --> LB2{"water + 1 <= capacity?"}
    LB2 -->|"是"| LB3["更新 water 与 last_ts 放行"]
    LB2 -->|"否"| Rej2["计算 wait_ms 排队或拒绝"]
```

这张图把两类限流的核心执行路径拆得很清楚：前者数“过去窗口里放过多少人”，后者算“现在桶里还积了多少水”。

为了方便团队评审选型，我把线上评估过的五种算法整理成下面这张对比表。

| 算法方案 | Redis 结构 | 边界突发风险 | 流量平滑度 | 单 Key 内存 | 典型适用场景 |
| --- | --- | --- | --- | --- | --- |
| 固定窗口计数 | String | 高（可达 2 倍） | 差（锯齿明显） | ~64 B | 粗粒度防刷、离线报表配额 |
| 滑动窗口计数 | Hash / 2 String | 低（近似误差<5%） | 中 | ~256 B | 超高 QPS 租户总量限流 |
| 滑动窗口日志 | ZSET | 极低（严格精确） | 中 | 线性增长（按 QPS×窗口） | 支付回调、敏感写接口、登录防爆破 |
| 漏桶算法 | Hash | 无（出口恒速） | 极高（匀速削峰） | ~128 B | 短信/邮件通道、第三方 API、DB 写入 |
| 令牌桶算法 | Hash | 可控（受 burst 约束） | 较高 | ~128 B | 允许短时突发的网关 API 入口 |

选型时有个容易忽略的指标：**你到底要不要允许短时突发**。

如果是用户秒开首页拉推荐流，允许 `burst = 2 * rate` 能显著改善体验，令牌桶更合适。

如果是往一个每秒最多处理 200 笔的银行前置机发请求，任何突发都会直接报错，漏桶几乎是唯一解。

## 三、Redis Lua 滑动窗口脚本实战

把限流逻辑拆成“客户端读一次、判断后再写一次”，在并发 1000 时必出竞态穿透。

在 Redis 里，所有涉及读-改-写的状态判定都必须收敛进单条 Lua 脚本，借由单线程执行语义换取绝对原子性。

### 3.1 原子性与唯一成员防覆盖

早期有人在 ZSET 里把 `score` 和 `member` 都设成毫秒时间戳，压测时发现同一毫秒进来 8 个请求，最终集合里只留了 1 条记录。

原因是 ZSET 按 `member` 去重，相同值会被直接覆盖，导致实际放行量比配置值高出好几倍。

正确做法是客户端生成带随机后缀或雪花序号的 `member`（如 `req_id`），也可以在 Lua 里用 `now .. ':' .. seq` 拼接自增序列。

另外，建议直接在 Lua 内部调用 `redis.call('TIME')` 拿 Redis 服务器时间，而不是信任各应用节点的本地时钟。

下面是我目前线上在用的滑动窗口日志 Lua 脚本，控制在百行以内，读写路径极短。

```lua
-- KEYS[1]: zset key; ARGV: window_ms, limit, member_id
local t = redis.call('TIME')
local now = tonumber(t[1])*1000 + math.floor(tonumber(t[2])/1000)
local win, lim = tonumber(ARGV[1]), tonumber(ARGV[2])
redis.call('ZREMRANGEBYSCORE', KEYS[1], 0, now - win)
local cur = redis.call('ZCARD', KEYS[1])
if cur < lim then
  redis.call('ZADD', KEYS[1], now, ARGV[3])
  redis.call('PEXPIRE', KEYS[1], win + 1000)
  return {1, lim - cur - 1, 0}
end
local old = redis.call('ZRANGE', KEYS[1], 0, 0, 'WITHSCORES')
local wait = #old==2 and math.max(1, win-(now-tonumber(old[2]))) or 50
return {0, 0, wait}
```

这里有三个小细节值得强调，都是线上踩过坑之后补上去的。

第一，脚本返回 `{allowed, remaining, retry_after_ms}` 三元组，网关直接把后两个字段映射成 `X-RateLimit-Remaining` 和 `Retry-After` 响应头，省掉二次查询。

第二，`PEXPIRE` 多留了 `+1000` 毫秒冗余，防止刚写入就被边界抖动误删；即使没有新流量，键也会在窗口结束后自然回收。

第三，在 Redis 5 及更高版本中使用 `TIME` 后再执行写命令，需要依赖默认开启的 Effect Replication，不要切回旧版语句复制模式。

### 3.2 内存膨胀与过期清理策略

上线前一定要亲手算一遍 ZSET 的内存上限，千万别等 OOM 才拍脑袋。

在 64 位 Redis 7.2 里，一条包含 24 字节 `member` 的 ZSET 元素，加上 dict 指针与 skiplist 层高，实际占用大约 90～120 字节。

如果某热点接口阈值是 5,000 QPS、窗口 60 秒，那么单 Key 就得常驻 `300,000` 条记录，光一个 Key 就要吃掉约 30～35 MB 内存。

同时，`ZREMRANGEBYSCORE` 一次要删掉几百上千个过期元素，还会拖慢主线程耗时。

因此我们在规范里写死了一条红线：**单 Key 预估成员数超过 10,000 时，禁止使用滑动窗口日志**，改用滑动窗口计数或缩短窗口到 1～5 秒。

下面用 Python 封装一层脚本预加载与调用，避免每次请求把整段 Lua 文本反复通过网络发送。

```python
import time, uuid
import redis

SLIDING_LUA = open("lua/sliding_window.lua", encoding="utf-8").read()

class RedisSlidingLimiter:
    def __init__(self, client: redis.Redis):
        self._script = client.register_script(SLIDING_LUA)

    def allow(self, key: str, window_ms: int, limit: int) -> tuple[bool, int, int]:
        member = f"{time.monotonic_ns()}-{uuid.uuid4().hex[:8]}"
        allowed, remaining, retry_ms = self._script(
            keys=[key],
            args=[window_ms, limit, member],
        )
        return bool(allowed), int(remaining), int(retry_ms)
```

用 `register_script` 后，底层走 `EVALSHA` 缓存哈希，遇到 Redis 主从切换脚本丢失时 `redis-py` 还会自动 fallback 回 `EVAL` 重注册。

`member` 拼了 `monotonic_ns()` 加 8 位随机十六进制串，在单机多进程和高并发协程场景下都几乎不存在碰撞概率。

## 四、Redis Lua 漏桶平滑整形实现

滑动窗口管住了“一分钟不能超过多少”，但管不住“一分钟的额度在第一秒全花完”。

要让下游第三方接口和数据库保持像心跳一样平稳的曲线，就得靠漏桶 Lua 脚本出场了。

### 4.1 水位扣减与毫秒级精度控制

漏桶最大的坑在于浮点精度和时间戳回拨。

早期我见过有人用整数秒 `os.time()` 计算漏出水量，结果当 `rate = 10 req/s` 时，同一秒内水一滴不漏，第 1.001 秒突然漏出 10 格，退化成另一种固定窗口。

把时间单位统一换成毫秒 `now_ms`，并且用 `rate_per_ms` 浮点运算后，水位推进就连续得多。

同时要注意 `elapsed = math.max(0, now_ms - last_ts)`，防止主从切换或 NTP 校时出现负数时间差导致水位凭空上涨。

```lua
-- KEYS[1]: bucket hash; ARGV: cap, rate_per_sec, cost
local t = redis.call('TIME')
local now = tonumber(t[1])*1000 + math.floor(tonumber(t[2])/1000)
local cap, cost = tonumber(ARGV[1]), tonumber(ARGV[3])
local rate = tonumber(ARGV[2]) / 1000.0
local st = redis.call('HMGET', KEYS[1], 'w', 'ts')
local w = tonumber(st[1]) or 0.0
local ts = tonumber(st[2]) or now
w = math.max(0.0, w - math.max(0, now - ts) * rate)
if w + cost <= cap then
  w = w + cost
  redis.call('HSET', KEYS[1], 'w', tostring(w), 'ts', tostring(now))
  redis.call('PEXPIRE', KEYS[1], math.ceil(w/rate) + 2000)
  return {1, math.floor(cap - w), 0}
end
return {0, 0, math.ceil((w + cost - cap) / rate)}
```

留意 `HSET` 存 `w` 时显式用了 `tostring(w)`。

这是因为旧版 Redis Lua 对小数写 `HSET` 容易截断，统一转成字符串最稳；TTL 则按“漏空时长 + 2000ms”动态计算，桶空后自动回收。

### 4.2 排队等待还是直接快速失败

漏桶拒单时返回的 `wait_ms`，让业务方多了一种选择：直接返回 429，还是短暂 sleep 等待放行。

我自己的经验很克制：**在线同步 HTTP 入口一律快速失败**，绝不在 Web Worker 里 `sleep(wait_ms)`。

因为一旦在 Tomcat 或 Gunicorn 线程池里挂起等待，几百毫秒就能把工作线程全耗干，把局部限流放大成全局雪崩。

只有异步消息消费者（如 Celery、Kafka Consumer）或离线任务调度器，才适合在 `wait_ms <= 500` 的前提下有限等待并重试。

为了方便多条路由独立调参，我们把规则抽成集中式 YAML 配置，走配置中心热更新，无需重启网关。

```yaml
rules:
  - name: pay_callback
    mode: sliding_window
    key: "rl:sw:pay:{tenant}"
    window_ms: 10000
    limit: 1000
    fail_open: false
  - name: sms_dispatch
    mode: leaky_bucket
    key: "rl:lb:sms:{channel}"
    capacity: 60
    leak_rate: 30
    max_wait_ms: 0
    fail_open: true
```

注意配置里的 `fail_open` 是按业务语义区分的。

支付回调这种一旦打穿会造成资金重复入账或库崩的接口，Redis 挂了宁可 `fail_open: false` 退化到本地限流或拒单；

而短信通知这类有异步重试补偿的接口，`fail_open: true` 配合告警能保住主链路可用。

## 五、高并发压测设计与边界抖动复现

代码写完只算走完一半，真正决定方案生死的，是在压测环境里把平时看不见的边界抖动全部打出来。

### 5.1 边界突发与锯齿波的成因

我搭了一套接近生产的压测拓扑：2 台 8C16G 压测客户端（k6）、2 台 8C16G 网关应用、1 台 4C8G Redis 7.2 单主节点，万兆内网。

为了专门复现边界漏洞，我在 k6 里设计了两段场景：

一段是稳态阶梯流量，从 1000 QPS 一路抬到 8000 QPS；

另一段是“脉冲炸弹”，在整分钟的第 59.5 秒和第 00.5 秒各打 1.2 倍阈值的尖峰流量。

```bash
# 1. 启动 Redis 延迟基线采样（后台 100ms 间隔探测）
redis-cli --intrinsic-latency 30 > /tmp/redis_intrinsic.log &
redis-cli --latency-history -i 1 > /tmp/redis_lat_hist.log &

# 2. 运行 k6 边界突发压测脚本，导出摘要 JSON
k6 run --vus 400 --duration 120s \
  -e TARGET_URL=http://10.0.12.8:8080/api/pay/callback \
  -e BURST_AT_EDGE=true \
  --summary-export=/tmp/k6_summary.json \
  scripts/edge_burst.js

# 3. 压测结束后查看脚本耗时与内存增量
redis-cli INFO commandstats | grep -E "evalsha|zremrangebyscore"
redis-cli MEMORY USAGE "rl:sw:pay:tenant-a"
```

很多同学压测只看 RPS 和 HTTP 200 占比，却忽略了 `redis-cli --latency-history` 和 `MEMORY USAGE`。

其实在 6000 QPS 以上时，判断 Redis 会不会成为瓶颈，看这两个命令比看应用监控快得多。

下面是一个真实压测后导出的结果快照（脱敏处理，目标阈值统一为 2000 req/s）。

```json
{
  "scenario": "edge_burst_2x_window",
  "target_rps": 2000,
  "duration_sec": 120,
  "fixed_window_peak_1s_passed": 3894,
  "sliding_window_peak_1s_passed": 2000,
  "leaky_bucket_peak_1s_passed": 2048,
  "redis_evalsha_p99_ms": 1.84,
  "redis_fork_stall_max_ms": 41.6,
  "single_key_mem_kb": 198.4
}
```

### 5.2 时钟漂移与长尾抖动定位

把三种方案在同一份脉冲脚本下的指标摆在一起，差距非常扎眼。

| 限流方案 | 目标阈值 | 边界 1s 实放峰值 | Lua P99 耗时 | 400ms 内放行方差 | 单 Key 内存 |
| --- | --- | --- | --- | --- | --- |
| 固定窗口 INCR | 2000 req/s | 3894（穿透 94.7%） | 0.42 ms | 极高 | 64 B |
| 滑动窗口日志 ZSET | 2000 req/s | 2000（严格 0 穿透） | 1.84 ms | 低 | 198 KB（1s 窗口） |
| 滑动窗口计数 Hash | 2000 req/s | 2076（误差 3.8%） | 0.65 ms | 低 | 280 B |
| 漏桶算法 Hash | 2000 req/s | 2048（含 cap=60） | 0.71 ms | 极低（平滑输出） | 160 B |
| 本地令牌桶（无共享） | 2000 req/s | 2490（多副本偏差） | 0.03 ms | 中（随实例数放大） | 进程内 <4 KB |

压测过程中，我还撞见了一个之前没想到的长尾抖动来源：第 68 秒时，所有请求的 P99 突然从 2.1ms 跳到了 44ms。

抓包发现网络没有丢包，CPU 也才 37%。

翻 Redis 慢日志和 `INFO persistence` 才揪出真凶——后台触发了自动 `BGSAVE`，`fork()` 子进程拷贝页表的那一刻主线程卡顿了 41.6ms。

而在高并发限流场景下，只要 Redis 主线程抖动 40ms，网关连接池里就会瞬间堆积几百个等待 `EVALSHA` 返回的协程。

另外如果客户端之间存在 30～80ms 的 NTP 时钟漂移，而你又把客户端时间戳传进 Lua，就会导致同一窗口内提前清理或延迟释放，产生周期性的锯齿毛刺。

这次定位后的优化动作很明确：把 `save` 策略迁到从节点或关闭纯缓存限流实例的 RDB 持久化，并且 100% 使用 Redis 服务端 `TIME` 命令。

## 六、生产集群下的分片与降级策略

单机 Redis 撑 2～3 万次 Lua 调用并不吃力，但在多租户、多机房和热点活动场景下，直接往一个节点怼迟早会触顶。

### 6.1 热点 Key 打散与集群槽位

在 Redis Cluster 里，如果 Lua 脚本只操作一个 Key，默认不会触发 `CROSSSLOT` 错误。

但一旦你升级成“租户总限流 + 接口子限流”双 Key 联合校验，两个 Key 落到不同分片就会直接抛异常。

解决办法是用 Hash Tag 把相关联的 Key 绑进同一个槽位，例如 `rl:sw:{t10086}:pay` 和 `rl:lb:{t10086}:pay`。

反过来，如果某个大促商品页或者头部租户本身 QPS 飙到 5 万以上，单分片 CPU 会先被打满。

这时就要把一个大桶拆成 `N` 个子桶（比如 `N = 8`），每个子桶配额为总量的 `1/N`，请求按随机或哈希路由到某个子桶。

分桶后全局精确度会略微下降，但只要 `N` 不超过 16 且流量足够均匀，单分片负载立刻降到原来的八分之一。

### 6.2 超时熔断与本地兜底策略

限流组件绝不能成为新的单点故障源。

我见过最惨的案例是 Redis 集群抖动，限流客户端超时设成 3 秒，结果业务接口本身只要 20ms，却被限流检查拖死 3 秒，全站雪崩。

生产上我给限流专用 Redis 连接池设了极其激进的超时：`socket_connect_timeout=0.05`（50ms），`socket_timeout=0.015`（15ms），不开启无意义的重试。

同时在进程内维护一个轻量的本地熔断器：连续 5 次超时或错误率超 10%，立刻熔断 10 秒，切到本地内存计数器兜底。

```python
import threading, time

_lock = threading.Lock()
_state = {"fails": 0, "until": 0.0, "sec": 0, "cnt": 0}

def local_allow(qps: int) -> bool:
    now = int(time.monotonic())
    with _lock:
        if now != _state["sec"]:
            _state["sec"], _state["cnt"] = now, 0
        _state["cnt"] += 1
        return _state["cnt"] <= qps

def allow_guarded(remote, key: str, win: int, lim: int, qps: int) -> bool:
    if time.monotonic() < _state["until"]:
        return local_allow(qps)
    try:
        ok = remote.allow(key, win, lim)[0]
        _state["fails"] = 0
        return ok
    except Exception:
        _state["fails"] += 1
        if _state["fails"] >= 5:
            _state["until"] = time.monotonic() + 10.0
        return local_allow(qps)
```

这组函数虽然只有二十多行，却能在 Redis 网络抖动、主从切换乃至整个分片宕机时，把业务请求延迟牢牢锁在亚毫秒级。

本地阈值一般按“集群总上限 ÷ 实例数 × 1.15”来算，留出 15% 的余量容忍负载均衡略微不均。

下面这张表总结了我们沉淀下来的生产核心参数取舍，评审时可以直接对照打分。

| 参数项 | 推荐生产默认值 | 调大后的影响 | 调小后的影响 | 备注 |
| --- | --- | --- | --- | --- |
| `socket_timeout` | 10～15 ms | 抖动时拖慢主链路 | 偶发误切本地兜底 | 限流连接池必须与缓存隔离 |
| 滑动窗口 `window_ms` | 1,000～10,000 ms | ZSET 内存暴增 | 难以约束长周期配额 | 超长周期改用计数桶 |
| 漏桶 `capacity` | `1.0 ~ 2.0 * rate` | 吸收突发强但下游承压 | 极易误伤正常毛刺 | 脆弱接口取 `0.5 * rate` |
| 键冗余 TTL | `window_ms + 1000 ms` | 略微增加冷 Key 内存 | 边界可能提前清零 | 漏桶按清空时长动态算 |
| 本地兜底窗口 | 1 s（内存计数器） | 本地突发放大 | 切换期抖动偏多 | 按 `总配额/实例数` 分配 |
| 熔断恢复探测 | 10 s | 故障恢复偏慢 | 抖动时反复震荡 | 建议加半开单请求探测 |

## 七、线上观测指标与告警阈值配置

限流上线最怕“静默误杀”和“静默失效”两种极端情况。

前者导致正常用户下单报 429 却没人知道，后者导致限流阈值写错多了一个零，直到下游被打爆才发现。

### 7.1 区分正常拒绝与误杀流量

我们给每个限流规则打上 `rule`、`mode` 和 `result`（`allow` / `reject` / `fallback` / `error`）四个低基数标签。

切记千万不要把 `user_id`、`ip` 或完整 URL 放进 Prometheus 标签，否则时序库分分钟基数爆炸。

需要定位具体是哪个刷子 IP 或大租户被限流时，应该走采样日志（例如拒绝请求按 5% 采样打印 `key` 和 `retry_ms`）到 Loki 或 CLS 里检索。

同时，我们在 Nginx 边缘接入层也保留了一道粗粒度防爆破规则，用来挡住极端 DDoS，避免垃圾流量甚至穿透到业务网关消耗 Redis `EVALSHA` 算力。

```nginx
# 边缘 Nginx 粗粒度防护（业务精细配额仍交由 Redis 限流）
limit_req_zone $binary_remote_addr zone=edge_ip:20m rate=120r/s;
limit_req_status 429;

location /api/pay/ {
    limit_req zone=edge_ip burst=60 nodelay;
    proxy_pass http://api_gateway_upstream;
    proxy_set_header X-Real-IP $remote_addr;
}
```

两层联动非常舒服：Nginx 挡掉单 IP 恶意洪水，Redis 负责跨实例精确租户配额与下游漏桶整形，各司其职。

### 7.2 漏桶水位与慢查询联动

除了拒绝率本身，还有三个前置告警指标比 HTTP 429 更有预警价值：

第一是 `ratelimit_redis_latency_p99`，平时应该稳定在 1～2ms；一旦超过 5ms 持续 2 分钟，通常意味着有热 Key 或 `BGSAVE` 干扰。

第二是 `ratelimit_water_level_ratio`（漏桶水位 / 容量），连续 5 分钟超过 0.75 说明下游接近满载，该提前扩容或通知业务降级。

第三是 `ratelimit_fallback_ratio`，只要触发本地兜底超过总请求 1%，就立刻发 P1 通知值班人检查 Redis 节点健康度。

新规则上线我习惯先开一周的 **Shadow（仅观测不拦截）模式**，只打点计数不真拒单，对照真实峰谷波形微调阈值后再切真拦截。

## 八、六个高频坑与上线前检查清单

为了避免后来者再把我们踩过的坑重新走一遍，我把最容易翻车的六个点整理成表。

| 序号 | 高频坑现象 | 根本原因 | 工程规避方案 |
| --- | --- | --- | --- |
| 1 | 实际放行量远超阈值 | ZSET 的 `member` 用时间戳被同毫秒去重 | 改用 `monotonic_ns + 随机串` 或递增序号 |
| 2 | 限流在整分钟边界穿透近 2 倍 | 固定窗口 `INCR` 归零处两段尖峰叠加 | 关键写接口切滑动窗口或叠加漏桶整形 |
| 3 | 多实例集群放行时间抖动 | 把各机器本地时钟传入 Lua，NTP 漂移 50ms | 脚本内统一用 Redis `redis.call('TIME')` |
| 4 | Redis 周期性毛刺飙到 40ms+ | 默认 RDB `BGSAVE` 或 AOF 重写 `fork()` 卡顿 | 限流独立实例关闭 RDB，隔离大缓存 Key |
| 5 | Redis 抖动拖垮全站核心接口 | 客户端超时过长且无本地熔断降级 | 超时压到 10～15ms，连续失败 5 次切本地兜底 |
| 6 | 大促热 Key 吃爆内存或单分片 CPU | 高 QPS 长窗口滥用 ZSET 或单桶承载过重 | 成员>1 万改用计数桶；热 Key 拆 8～16 个子桶 |

每次准备把新的限流规则推到生产之前，照着下面这份检查清单逐项勾完再放行。

| 序号 | 检查项 | 通过标准 | 状态 |
| --- | --- | --- | --- |
| 1 | 限流专用 Redis 实例隔离 | 与业务主缓存物理或逻辑集群分离，已关闭不必要 RDB | 待核验 |
| 2 | Lua 脚本原子性与时间源 | 全流程单脚本 `EVALSHA`，使用服务端 `TIME` 且无浮点截断 | 待核验 |
| 3 | ZSET 成员数与内存预算 | 单 Key `QPS × 窗口秒数 ≤ 10,000`，已测 `MEMORY USAGE` | 待核验 |
| 4 | 多 Key Hash Tag 校验 | Cluster 模式下联合校验脚本已用 `{tag}` 锁槽 | 待核验 |
| 5 | 降级与超时策略 | `socket_timeout ≤ 15ms`，明确配置 `fail_open` 与本地阈值 | 待核验 |
| 6 | 响应头与错误码语义 | 拒绝统一返回 429 并附带 `Retry-After` 与剩余配额头 | 待核验 |
| 7 | 边界脉冲压测达标 | 已跑整点双倍脉冲压测，验证无穿透且 P99 达预期 | 待核验 |
| 8 | 观测与 Shadow 灰度 | 低基数指标已接大盘，关键规则先经过 24h 以上 Shadow 观测 | 待核验 |

一套能扛住大促的限流系统，从来不是靠某一段精妙的 Lua 脚本一劳永逸的。

先用 Shadow 模式看清真实流量形状，再用“网关滑动窗口 + 下游漏桶”把总量和斜率同时锁死，最后把超时熔断与边缘防护配齐，你才能在下一个零点安心合上电脑。
