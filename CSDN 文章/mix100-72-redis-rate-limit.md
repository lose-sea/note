# Redis 限流实战：令牌桶、滑动窗口与分布式配额

> 十台机器各限 100 QPS，加起来就是 1000 QPS，而下游只扛得住 300 QPS。限流写错的地方从来不是算法本身，而是“这个计数器到底归谁管”。

限流看起来是三行代码的事：一个计数器，一次自增，一个阈值比较。真正上线后才发现，计数器放在进程里会被副本数放大，放在 Redis 里会被时钟和热键教做人。

本文按“为什么会错 → 算法怎么选 → Lua 怎么写 → 时钟怎么取 → 配额怎么分 → 拒绝怎么回”的顺序，把分布式限流拆成可以照着落地的六段。

## 一、客户端限流为何在集群失效

很多团队在进程内放一个 `Semaphore`，或者 Guava 的 `RateLimiter.create(100)`，单机压测曲线漂亮得很。

服务扩到 10 个副本之后，实际放行量直接变成 1000 QPS，下游在半小时内被打挂。

限流的本质是“对共享资源的全局约束”，而进程内计数器只看得见自己那一个副本。

### 1.1 单机计数为何失真

单机限流默认了两个前提：请求均匀落在每个副本上，且副本数量固定。这两个前提在真实集群里几乎都不成立。

- 长连接与 keep-alive 让流量粘在某些副本上，倾斜 3 到 5 倍很常见；
- 一致性哈希、分片路由、同机房优先，都会进一步集中流量；
- 定时任务和批量补数在整点同时启动，突刺天然同步；
- 内部调用、消息消费、重试链路根本不经过网关那道限流。

### 1.2 扩容放大配额

假设下游订单服务的安全水位是 300 QPS，单副本限 100 QPS，4 个副本刚好 400，已经超了一点。

大促时 HPA 把副本从 4 扩到 20，限流阈值跟着“扩容”到 2000 QPS，数据库连接池瞬间打满，P99 从 30 ms 涨到 3 s。

弹性伸缩把计算资源变便宜了，同时也把每个副本里的本地配额复制了 20 份。

更麻烦的是缩容：副本从 20 降回 4，本地阈值不变，单副本承受的流量瞬间变成 5 倍，多余的请求被无谓地拒绝。

结论很朴素：阈值必须由所有副本共同维护。能低成本共享这一份状态的组件，通常就是 Redis。

## 二、五类限流算法横向对比

算法没有绝对优劣，只有“你的约束长什么样”。选型前先回答三个问题：要不要允许突发、精度要求多高、每个键肯花多少内存。

下表把五种常见实现放在同一把尺子上量。

| 算法 | 数据结构 | 单键内存 | 突发控制 | 精度 | 主要缺陷 |
| :--- | :--- | ---: | :--- | :--- | :--- |
| 固定窗口计数 | 1 个整数 | 约 80 B | 允许 2 倍边界突刺 | 窗口内精确 | 交界处双倍放行 |
| 滑动窗口日志 | ZSET 时间戳 | 阈值 × 约 60 B | 不允许 | 完全精确 | 内存随 QPS 线性增长 |
| 滑动窗口计数 | 2 个整数 | 约 100 B | 近似平滑 | ±1 个窗口的加权误差 | 流量不均时有偏差 |
| 令牌桶 | tokens + ts | 约 120 B | 允许，上限为桶容量 | 速率与突发都可控 | 参数需要调 |
| 漏桶 | level + ts | 约 120 B | 不允许，恒速输出 | 输出间隔恒定 | 突发被排队或丢弃 |

漏桶在工程上很少真的去维护一个队列，更常见的是它的等价形式 GCRA：用一个“理论到达时间”记录下一次允许放行的时刻，请求到达时只比较当前时间与它的差值，一个键存一个整数即可。

内存这一列最容易被低估。按 1000 QPS 的阈值算，滑动窗口日志每个键要存 1000 个时间戳，约 60 KB。

十万个用户就是 6 GB，还没算 ZSET 的跳表开销和碎片率。所以日志型实现几乎只出现在“单键低频、要求绝对精确”的场景。

### 2.1 内存与精度取舍

滑动窗口计数的巧妙之处，是用两个整数去近似一个时间戳集合。它假设上一个窗口内的流量是均匀分布的，再用剩余时间做加权。

这个假设在整点突刺、批量任务面前会失效，误差最大能到一个完整窗口的流量，但内存只有日志型的千分之一。

令牌桶走的是另一条路：它不记录“过去发生了什么”，只记录“现在还剩多少额度”。因此它天然支持突发，也天然与时间解耦。

### 2.2 选型的决策流程

把上面的取舍画成一张判断图，落到具体业务时照着走即可。

```mermaid
flowchart TD
    A["请求进入限流器"] --> B{"允许突发吗"}
    B -->|"允许，有明确上限"| C["令牌桶"]
    B -->|"不允许，必须匀速"| D["漏桶或 GCRA"]
    B -->|"只关心窗口总量"| E{"精度要求"}
    E -->|"每条请求都要计"| F["滑动窗口日志"]
    E -->|"近似即可"| G["滑动窗口计数"]
    E -->|"先跑起来再说"| H["固定窗口"]
    C --> I["Lua 原子扣减"]
    D --> I
    F --> I
    G --> I
    H --> I
    I --> J{"键是否全局共享"}
    J -->|"是"| K["哈希标签 + 本地预分桶"]
    J -->|"否"| L["直接执行脚本"]
```

图里最后那个分叉，是本文后半段的重点：算法选对了，键设计错了，照样会在大促夜里翻车。

## 三、固定窗口的边界突刺问题

最简单的实现只有两条命令：`INCR` 加 `EXPIRE`。代码三行，问题也刚好一个，就在窗口交界的那一瞬间。

### 3.1 两窗口交界处的突刺

设限制为“每用户每分钟 100 次”，键是 `rl:u42:min:<分钟序号>`。

用户在 00:59.9 打满 100 次，此时窗口 A 的计数到顶；0.2 秒后进入窗口 B，计数归零，同样的 100 次又被全额放行。

于是 200 次请求挤在 200 毫秒内到达，瞬时速率 1000 QPS，而算法的名义平均速率只有 1.67 QPS，放大 600 倍。

```bash
# 复现边界突刺：两分钟内各打满一次，观察瞬间放行量
KEY="rl:u42:min:$(date +%Y%m%d%H%M)"
for i in $(seq 1 100); do redis-cli INCR "$KEY" > /dev/null; done
redis-cli EXPIRE "$KEY" 60
# 59.9s 打满 100 次；0.2s 后新的分钟键从 0 开始，再放 100 次
redis-cli GET "rl:u42:min:$(date +%Y%m%d%H%M)"
```

### 3.2 突刺的量化后果

单看 200 次没什么，落到下游就是另一回事了。

| 触发条件 | 下游现象 | 最终结果 |
| :--- | :--- | :--- |
| 秒杀整点开场 | 库存服务 QPS 瞬间翻十倍 | 连接池排队，超时率上升 |
| 定时任务在整分启动 | 同一秒内数百个实例同时开跑 | 数据库 CPU 打满 |
| 客户端重试无抖动 | 拒绝后 1 秒集体重试 | 二次风暴，比首波更猛 |
| 移动端回到前台 | 并发拉取首页接口 | 冷启动即触顶 |

固定窗口还有一个低成本的缓解手段：把窗口起点按用户 ID 取模偏移，让不同用户的窗口不要在同一秒对齐。单个用户的突刺仍在，但全局突刺被打散，下游看到的是平滑曲线。

这段代码还有一个隐藏 bug：`INCR` 与 `EXPIRE` 不是原子的。若进程在两条命令之间崩溃，键会永久驻留，该用户从此被永久限流。

修复方式是在同一个 Lua 脚本里完成自增、判断与过期设置，或者至少用 `SET key 1 EX 60 NX` 配合 `INCR` 的返回值判断首次写入。

## 四、滑动窗口计数的原子实现

滑动窗口计数用两个相邻窗口的计数加权求和，去估计“过去 60 秒内的真实请求量”。

公式只有一行：估计值 = 当前窗口计数 + 上一窗口计数 × 剩余比例。

### 4.1 双窗口加权公式

设窗口 60 s、阈值 100。当前时刻是窗口内的第 15 秒，当前窗口已计 20 次，上一窗口计满 100 次。

剩余比例 =（60 − 15）/ 60 = 0.75，估计值 = 20 + 100 × 0.75 = 95，还能再放 5 次。

随着时间推进到第 60 秒，权重趋近 0，上一窗口的影响平滑消退，这就是它比固定窗口“顺滑”的原因。

注意这个估计值只是近似。若上一窗口的流量集中在最后几秒，权重衰减会让估计偏低，实际放行量略多于阈值，误差上限约一个窗口的流量。

### 4.2 脚本与键设计

当前窗口与上一窗口必须是两个键，且必须落在同一个槽，因此要用哈希标签把用户 ID 包起来。

```lua
-- KEYS[1] 当前窗口键 KEYS[2] 上一窗口键
-- ARGV: 阈值, 窗口毫秒, 服务端当前毫秒
local limit, window = tonumber(ARGV[1]), tonumber(ARGV[2])
local now = tonumber(ARGV[3])
local cur = tonumber(redis.call('GET', KEYS[1]) or '0')
local prev = tonumber(redis.call('GET', KEYS[2]) or '0')
local weight = (window - now % window) / window
local est = cur + prev * weight
if est >= limit then
  local deficit = est - limit + 1
  local wait = math.ceil(deficit * window / (prev > 0 and prev or 1))
  return {0, 0, wait}
end
redis.call('INCR', KEYS[1])
redis.call('PEXPIRE', KEYS[1], window * 2)
return {1, math.max(0, math.floor(limit - est - 1)), 0}
```

键名建议写成 `rl:{u42}:s60:<窗口序号>`，窗口序号 = `now // 60000`，上一窗口就是序号减一。

`PEXPIRE` 设成两倍窗口，保证上一窗口的键在跨窗后还能被读到一次；再长就是纯浪费内存。按百万用户估算，这类键的内存大约是 `用户数 × 200 B`，200 MB 以内可以接受。

脚本返回值里带 `wait` 毫秒，是为了让上层拼 `Retry-After`，而不是自己拍一个 1 秒。

## 五、令牌桶的平滑限速实现

令牌桶把“速率”和“突发”两个概念分开：`rate` 决定长期平均值，`burst` 决定短时间内能攒多少。

这正好对应大多数开放 API 的诉求：平均每分钟 600 次，但允许用户短时间内连发 40 次。

### 5.1 令牌补充与扣减

脚本每次先按时间差补令牌，再判断够不够扣，最后把新状态写回，整个过程在 Redis 单线程里原子完成。

```lua
-- KEYS[1] 桶键 ARGV: rate/秒, burst, now(ms), cost
local rate, burst = tonumber(ARGV[1]), tonumber(ARGV[2])
local now, cost = tonumber(ARGV[3]), tonumber(ARGV[4])
local d = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens, ts = tonumber(d[1]), tonumber(d[2])
if tokens == nil then tokens, ts = burst, now end
local delta = math.max(0, now - ts)        -- 回拨时按 0 处理
tokens = math.min(burst, tokens + delta * rate / 1000)
local allowed, wait = 0, 0
if tokens >= cost then
  allowed, tokens = 1, tokens - cost
else
  wait = math.ceil((cost - tokens) * 1000 / rate)
end
redis.call('HSET', KEYS[1], 'tokens', string.format('%.6f', tokens), 'ts', now)
redis.call('PEXPIRE', KEYS[1], math.ceil(burst / rate * 1000) + 60000)
return {allowed, math.floor(tokens), wait}
```

注意 `string.format('%.6f', tokens)` 这一句。Redis 的 Lua 在把数字传给 `redis.call` 时会按整数截断，浮点令牌必须显式转成字符串，否则每次都少一点，桶会越跑越“抠”。

`PEXPIRE` 的取值是“充满空桶所需时间 + 60 秒缓冲”。桶空了就没人来访问，键自然过期，不必依赖外部清理。

### 5.2 返回值的语义

脚本返回三个值：是否放行、剩余令牌、需要等待的毫秒数。它们的含义要在接口层约定清楚，否则调用方会各猜各的。

- `allowed = 1` 时，`wait` 恒为 0，剩余令牌用于填 `X-RateLimit-Remaining`；
- `allowed = 0` 时，`wait` 是“再攒够这次请求所需令牌”的最短时间；
- `cost > 1` 的场景（比如批量接口按条计费）必须允许一次扣多个令牌，否则大请求会白嫖。

`cost` 必须由服务端按请求内容计算，不能由客户端传入，否则调用方传 `cost=0` 就能绕过整个桶。

等待时间不要直接当 `Retry-After` 用，至少取整到秒并加一点抖动，否则所有被拒请求会在同一毫秒回来。

## 六、时钟偏移与时间源选择

令牌桶与滑动窗口都依赖“现在几点”。这个看似无害的输入，是分布式限流最隐蔽的错误来源。

### 6.1 本地时钟的漂移

容器共享宿主机时钟，虚拟机迁移、NTP 步进校正、高负载下的时钟漂移，都会让 `now` 突然跳变。

设 `rate = 20/s`，某节点时钟被回拨 3 秒，`delta = -3000`。若代码直接做加法，令牌变成负数，该用户被无视阈值地连续拒绝。

若代码取绝对值，则凭空补进 60 个令牌，一个本该每秒 20 次的用户瞬间获得 3 倍突发。

正确做法只有两条：负的 `delta` 一律按 0 处理；跨节点比较时间时，只比较差值，不比较绝对值。

### 6.2 使用 TIME 的取舍

Redis 的 `TIME` 返回服务端秒与微秒，是同一分片内所有客户端共享的时钟源，比各节点本地时间可靠得多。

```bash
# 读取服务端时间，单位秒 + 微秒
redis-cli -h 10.0.0.11 TIME
# 1720000123
# 456789

# 脚本只上传一次，后续按 SHA 调用，省掉每次几十 KB 的脚本体
SHA=$(redis-cli -h 10.0.0.11 SCRIPT LOAD "$(cat token_bucket.lua)")
redis-cli -h 10.0.0.11 EVALSHA "$SHA" 1 "rl:{u42}:tb" 20 40 1720000123456 1

# 集群环境确认两个窗口键同槽，否则直接 CROSSSLOT 报错
redis-cli -h 10.0.0.11 CLUSTER KEYSLOT "rl:{u42}:s60:28666668"
redis-cli -h 10.0.0.11 CLUSTER KEYSLOT "rl:{u42}:s60:28666667"
```

在脚本里写 `redis.call('TIME')` 也可行，但要注意版本差异：早期脚本复制模式要求脚本确定性，在 `TIME` 之后再执行写命令会报错；5.0 起默认效果复制放宽了这一限制，跨版本混部时仍建议统一由客户端传入时间。

另一个细节是精度：`TIME` 的秒加微秒要自己拼成毫秒，且不要在脚本里做四舍五入。令牌桶的补充量对毫秒敏感，1 秒粒度会让 20/s 的桶每秒只补一次，忽快忽慢。

即便用 `TIME`，也要清楚它是“分片本地时钟”。集群里不同分片之间存在毫秒级差异，同一用户的键只会落在一个分片上，因此对单个限流键无影响，但不要拿它做跨键的全局排序。

## 七、多节点之间的配额公平

单键限流解决的是“一个人别打太多”，但集群还需要回答“所有人加起来别打太多”。

### 7.1 用户键与全局键

生产上通常要两层：用户级桶防止单点滥用，全局桶保护下游总容量。配置写成声明式，方便按路由和套餐下发。

```yaml
rate_limit:
  clock: redis                # redis | local
  fail_mode: local_fallback   # local_fallback | open | closed
  policies:
    - name: user_api
      key: "rl:{user}:tb"     # 哈希标签保证同槽
      algorithm: token_bucket
      rate_per_sec: 20
      burst: 40
    - name: tenant_total
      key: "rl:{tenant}:global"
      algorithm: sliding_window
      limit: 6000
      window_ms: 60000
  headers:
    retry_after: true
    draft_ratelimit: true
  hot_key:
    local_lease_size: 200
```

一个请求要同时通过用户桶和全局桶，两个判断必须在同一个脚本里完成，否则中间会插进别的请求。

### 7.2 两键同槽的约束

Redis Cluster 只允许脚本访问同一个槽的键。用 `{user}`、`{tenant}` 这类哈希标签把相关键绑在一起，是最省事的解法。

如果业务确实需要跨租户的全局总量，可以用固定分片数的一致性哈希把全局键拆成 8 个，脚本按用户哈希选一片，总量按分片求和近似。代价是上限不再精确，收益是热键压力除以 8。

但要注意：哈希标签只保证同槽，不保证跨租户均衡。如果所有租户都用 `{global}` 作为标签，全部键会挤到一个分片上。

脚本内部还要保证“先检查、全部通过再扣减”。先扣用户桶、再发现全局桶拒绝，就必须把用户桶的令牌加回去，否则用户会因为别人的流量被误伤。

公平性还有一层现实问题：同一租户的流量可能集中在少数几个节点上。此时全局桶是公平的，但该租户在这些节点上的体验会明显变差，需要在网关层做一次按租户的二次分流。

## 八、429 拒绝响应与重试契约

限流做到最后，交付给调用方的其实只有一个东西：一个可预测的拒绝响应。

### 8.1 响应头字段设计

状态码固定用 429，语义是“请求合法，但当前速率超限”，与 403 的“无权限”必须区分开。

| 响应头 | 含义 | 示例 | 注意点 |
| :--- | :--- | :--- | :--- |
| `Retry-After` | 建议等待秒数 | `Retry-After: 2` | 必须是整数秒，且不应小于真实等待时间 |
| `RateLimit-Limit` | 当前策略额度 | `RateLimit-Limit: 40` | IETF 草案字段，旧客户端可能只认 X- 前缀 |
| `RateLimit-Remaining` | 剩余额度 | `RateLimit-Remaining: 0` | 与 `X-RateLimit-Remaining` 同时下发最稳 |
| `RateLimit-Reset` | 额度恢复所需秒数 | `RateLimit-Reset: 2` | 草案是相对秒，旧版 X- 字段是绝对时间戳，别混用 |
| `RateLimit-Policy` | 策略描述 | `RateLimit-Policy: 40;w=1` | 便于客户端自适应，不必硬编码 |

最容易被写反的是 `Reset`：老牌的 `X-RateLimit-Reset` 习惯放 Unix 时间戳，而 IETF 草案的 `RateLimit-Reset` 放的是剩余秒数。两者同名不同义，混用会让客户端等上几十年。

429 与 503 的区别也值得强调：429 是“你太快了”，503 是“我扛不住了”。限流器只应该产生前者，把后者留给真正的过载保护，否则监控告警会彻底失真。

响应体里再补一个机器可读的错误码，例如 `{"code":"rate_limited","retry_after_ms":1830,"scope":"user"}`，比一句中文提示有用得多。

### 8.2 重试的风暴抑制

429 本身不会打挂系统，所有客户端在同一秒重试才会。

```python
import time, redis

r = redis.Redis(host="10.0.0.11", port=6379, decode_responses=True)
LUA = open("token_bucket.lua", encoding="utf-8").read()
SHA = r.script_load(LUA)


def acquire(user: str, cost: int = 1):
    now = int(time.time() * 1000)          # 生产用 Redis TIME
    argv = (1, f"rl:{{{user}}}:tb", 20, 40, now, cost)
    try:
        res = r.evalsha(SHA, *argv)
    except redis.exceptions.ResponseError as exc:
        if "NOSCRIPT" not in str(exc):     # 主从切换后脚本缓存会丢
            raise
        res = r.evalsha(r.script_load(LUA), *argv)
    return int(res[0]), int(res[1]), int(res[2])
```

`acquire` 返回三元组之后，拒绝分支只需要把它翻译成响应头。

```python
def reject_headers(wait_ms: int, limit: int, remain: int) -> dict:
    secs = max(1, -(-wait_ms // 1000))     # 向上取整到秒
    return {
        "Retry-After": str(secs),
        "RateLimit-Limit": str(limit),
        "RateLimit-Remaining": str(remain),
        "RateLimit-Reset": str(secs),
        "X-RateLimit-Remaining": str(remain),
    }
```

服务端给 `Retry-After` 是下限，客户端仍应在该值之上再加随机抖动，把重试打散到不同毫秒。

另外要区分“速率超限”和“配额耗尽”：前者 429 且几分钟后自动恢复，后者应该返回业务错误码并提示升级套餐，否则用户会一直重试。

## 九、全局热键与本地预分桶

限流器自己也可能成为瓶颈，而且往往是在流量最高的时候。

### 9.1 全局键的吞吐上限

Redis 单分片的处理能力在十万级命令每秒，一个包含读、算、写的 Lua 脚本大概能跑到三万到五万次每秒。

假设 200 个节点，每节点 500 RPS，全部去查同一个全局键，就是 10 万次脚本调用每秒，分片直接饱和，P99 从 1 ms 抖到 20 ms。

更糟的是这个键无法通过加节点解决：集群扩容只增加分片，热键永远在同一个槽上。

判断是否已经撞上热键，有个简单信号：`INFO commandstats` 里 `evalsha` 的 `usec_per_call` 随流量上升而上升，其他命令保持平稳，基本就是某个键把分片拖住了。

```bash
# 定位热键：需要 LFU 淘汰策略，否则 --hotkeys 无数据
redis-cli -h 10.0.0.11 CONFIG SET maxmemory-policy allkeys-lfu
redis-cli -h 10.0.0.11 --hotkeys
redis-cli -h 10.0.0.11 --latency-history -i 5
redis-cli -h 10.0.0.11 INFO commandstats | grep -E "evalsha|cmdstat_eval"
```

### 9.2 本地预分桶方案

思路是把全局额度切成分片租约：每个节点一次从 Redis 领 200 个令牌，在本地慢慢花，花完再来领。

这样 Redis 的调用量从“每次请求一次”降到“每 200 次请求一次”，热键压力直接缩小两个数量级。

```python
class LeaseBucket:
    """本地租约桶：不足时才回源 Redis，牺牲精度换吞吐"""

    def __init__(self, node_id: str, size: int = 200):
        self.node_id, self.size = node_id, size
        self.tokens = size // 2      # 预热一半，避免冷启动全拒

    def take(self, n: int = 1) -> bool:
        if self.tokens < n:
            self.tokens += self._refill()
        if self.tokens >= n:
            self.tokens -= n
            return True
        return False

    def _refill(self) -> int:
        try:
            return int(r.evalsha(SHA_TAKE, 1, "rl:{global}:lease", self.size))
        except redis.exceptions.ResponseError:
            return 0            # 回源失败按 fail_mode 决定放行或拒绝
```

租约大小是可以算出来的：设节点数 N、允许的误差为 E，则每份约为 E / N。20 个节点、误差 4000 次，正好对应每份 200。

代价是精度：全局实际放行量最多会超出 `节点数 × 租约大小`。20 个节点、每份 200，误差上限 4000 次，对分钟级配额可以接受，对秒级严格配额则不行。

租约还要设过期时间，否则节点宕机后未花完的额度会永久丢失，全局配额越跑越紧。

## 十、六个高频踩坑与验收清单

### 10.1 六个高频踩坑

| 现象 | 根因 | 修复 |
| :--- | :--- | :--- |
| 某用户被永久限流 | `INCR` 与 `EXPIRE` 非原子，崩溃后键无 TTL | 合并进 Lua，或首次写入用 `SET NX EX` |
| 集群报 `CROSSSLOT` | 脚本访问了不同槽的多个键 | 用 `{user}` 哈希标签绑定同槽 |
| 升级后突然大面积 429 | 切换了 `Reset` 语义或时钟源 | 新旧响应头同时下发，灰度切换 |
| 拒绝率不高但下游仍超载 | 只限了入口，内部调用与重试绕过 | 限流下沉到服务侧，按调用方身份建键 |
| 令牌桶越跑越少 | Lua 数字传参被整数截断 | 用 `string.format('%.6f')` 转字符串存储 |
| 大促后 Redis 内存不降 | 限流键未设过期时间 | 脚本内 `PEXPIRE`，键数按用户量估算 |

### 10.2 上线验收清单

- 键名规范是否统一，是否带业务前缀、用户标识与哈希标签；
- 每个限流键是否都有 TTL，TTL 是否覆盖最长的“无访问”间隔；
- 时间源是否统一，负的时间差是否被钳位到 0；
- 脚本是否走 `EVALSHA`，是否处理 `NOSCRIPT` 降级；
- Redis 故障时的策略是否明确：放行、拒绝还是退回本地桶；
- 是否有放行量、拒绝量、脚本耗时、热键排名的监控面板；
- 是否做过边界压测：在窗口交界处连续打两轮满额流量；
- 429 响应是否带 `Retry-After` 与限流头，客户端是否加了抖动重试。

限流真正的难点，从来不是把令牌桶公式写对，而是回答清楚三个问题：这份配额归谁管、时间以谁为准、Redis 挂了怎么办。

把这三件事在架构图上写死，剩下的 Lua 只是把它们翻译成原子操作而已。
