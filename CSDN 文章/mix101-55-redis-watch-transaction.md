# Redis 事务与 WATCH 实战：乐观锁边界

> 去年大促前一周，我们用 WATCH 给积分账户做扣减，压测到 1.2 万 QPS 时开始出现「积分扣了、订单没建」。
> 查了两天，根因不是乐观锁失效，而是 MULTI/EXEC 里第二条命令报 WRONGTYPE，第一条 HSET 照常生效，而我们的代码只判断了 EXEC 是否返回 nil。
> 这篇文章把 Redis 事务的真实边界讲透：EXEC 究竟保证了什么、WATCH 在哪些情况下失效、重试该怎么退避、什么场景应该直接换 Lua。

## 一、MULTI 队列与 EXEC 的执行语义

### 1.1 命令先入队再执行

MULTI 之后的命令不会立刻执行，服务端只回一个 QUEUED，把它们攒在连接上等着。

EXEC 到达时，Redis 用单线程按顺序把这批命令跑完，中途不会插入其他客户端的命令。这就是原子性的全部来源。

它省掉的是网络往返和加锁开销，并不等于「要么全成、要么全败」。这一点和 MySQL 的显式事务有本质差别。

```bash
# 入队阶段只回 QUEUED，真正执行在 EXEC
redis-cli -p 6379
127.0.0.1:6379> MULTI
OK
127.0.0.1:6379> INCR order:seq:20261210
QUEUED
127.0.0.1:6379> HSET order:8848 status paid amount 199
QUEUED
127.0.0.1:6379> EXEC
1) (integer) 10086
2) (integer) 2
```

我们做过一次批量对账的对照：同一个批次 20 条 HSET，逐条发送耗时 21ms，包进 MULTI 后降到 2.3ms。

这个收益来自 RTT 从 20 次变成 1 次，跟原子性无关。哪怕只是 PIPELINE，也能拿到同样的延迟改善。

所以第一个判断就是：你需要的到底是「原子」还是「少几次往返」。两个诉求对应的工具完全不同。

### 1.2 运行时错误不回滚

Redis 没有回滚，这是最容易被误解的一点。出错的命令被跳过，已经执行的命令照样写进 AOF 和内存。

常见的运行时错误有三种：WRONGTYPE、内存达到 maxmemory 后的 OOM、以及对已过期 key 的某些写入。

```bash
127.0.0.1:6379> SET acct:42 1000
OK
127.0.0.1:6379> MULTI
OK
127.0.0.1:6379> DECRBY acct:42 200
QUEUED
127.0.0.1:6379> HSET acct:42 frozen 200
QUEUED
127.0.0.1:6379> EXEC
1) (integer) 800
2) (error) WRONGTYPE Operation against a key holding the wrong kind of value
```

扣减执行了，余额变成 800 并落盘；冻结字段没写进去。EXEC 本身返回的是一个正常数组，不是 nil。

如果客户端只判断「EXEC 有没有抛异常」，这单就会被当成成功。我们那次的订单缺口，就是这么来的。

正确的做法是逐条检查返回值数组：只要有一项是 error，就必须走补偿逻辑，而不是重试整个事务。

### 1.3 语法错误整体拒绝

如果命令名写错、参数个数不对，错误会在入队阶段就抛出来，此时 EXEC 返回 EXECABORT，整批命令一条都不执行。

这说明「事务被拒绝」和「事务部分失败」是两种完全不同的故障，监控口径必须分开统计。

前者通常是发布引入的低级 bug，量会瞬间飙升；后者才是常态化需要兜底的路径。

| 失败类型 | 触发时机 | EXEC 表现 | 数据是否变更 |
| --- | --- | --- | --- |
| 未知命令 / 参数个数错 | 入队阶段 | EXECABORT | 完全不变 |
| WRONGTYPE | 执行阶段 | 数组内含 error | 已执行的生效 |
| OOM 超 maxmemory | 执行阶段 | 数组内含 OOM error | 已执行的生效 |
| 被 WATCH 的 key 变更 | 执行前检查 | nil | 完全不变 |
| 连接中断 / 超时 | 任意时刻 | 客户端异常 | 不确定，必须对账 |

最后一行值得单独强调。网络超时的时候，你无法判断 EXEC 到底执行了没有，只能靠下游的对账任务兜底。

我们后来在网关层加了一条硬规则：只有 EXECABORT 才允许直接返回 500 让调用方重试，其余情况一律返回「结果未知」，由调用方去查单。

这条约定的收益比任何代码优化都大，因为它把「不确定」显式化了，而不是默认为成功。

还有个容易忽略的细节：MULTI 状态是跟着连接走的。连接超时重连之后事务已经不存在，客户端再发 EXEC 会收到 `ERR EXEC without MULTI`，日志里看着像程序 bug，其实是连接被换掉了。

## 二、WATCH 的失效语义与乐观锁

### 2.1 WATCH 记的是修改标记

WATCH 不锁任何东西，它只是在连接上登记「我关心这些 key」。任何客户端对它们执行写命令，服务端就给这条连接打一个脏标记。

注意写命令不看值。把同一个值 SET 两遍，第二遍也算修改，事务依然会被打断。

删除一个不存在的 key 不算修改，因为压根没有发生删除动作。这个细节会让边界测试的结果看起来很不一致。

读命令、EXPIRE 之外的元数据操作一般不影响标记，但 `EXPIRE`、`PERSIST`、`RENAME` 都是实打实的写。

我在代码评审里最常提的一条：WATCH 的粒度是 key，不是字段。你要保护 hash 里的余额，就必须接受整个 hash 被改也算冲突。

这条规则在读写混合的结构上会放大冲突。比如同一个 hash 里既存余额又存最近登录时间，登录时间每刷新一次，扣款事务就失败一次。

我们的处理办法是按写入频率拆 key，把高频刷新的字段挪到独立 hash，别让它们共享同一个 WATCH 目标。

### 2.2 EXEC 返回 nil 才算失败

冲突发生时 EXEC 返回空回复：RESP2 下是 `*-1`，RESP3 下是 null，redis-py 映射成 `None`，Jedis 映射成 `null`。

这里有两个坑。第一个是把 `None` 当异常吞掉，函数返回默认值 true，扣减静默丢失。

第二个是分不清空数组和 nil。EXEC 执行了一批只读命令也可能返回空的内容，客户端库的判空逻辑必须明确。

再补一个 RESP3 的差异：开启 `HELLO 3` 之后空回复变成 null 类型，老版本客户端库可能直接解析异常，升级前先在预发跑一遍扣减链路。

我们的做法是统一封装一个 `exec_or_retry`，只有它拿到的返回值是 nil 才进重试分支，其余情况一律按「已执行」处理并做逐条校验。

### 2.3 过期键同样打断事务

从 6.0.9 开始，被 WATCH 的 key 如果在 EXEC 之前过期，也算作被修改，事务直接丢弃。

这个改动很合理，但踩坑率极高。我们有个活动账户 key 设了 30 分钟 TTL，压测时冲突率莫名其妙从 3% 涨到 27%。

因为每次 TTL 到点，正在事务里的请求全部失败一次。并发越高，落在过期窗口里的请求越多。

结论很直接：参与事务的核心状态 key 不要设 TTL。确实需要清理的，用独立的归档任务，把 TTL 设在事务窗口的 10 倍以上。

## 三、重试循环的退避与上限

### 3.1 先算冲突率再定次数

重试次数不该拍脑袋，它由单次冲突率和可接受的最终失败率共同决定。

假设每次尝试独立、冲突率为 p，那么尝试 n 次的最终失败率就是 p 的 n 次方。这个模型在生产里足够准。

| 单次冲突率 | 3 次尝试后失败率 | 5 次尝试后失败率 | 建议 |
| --- | --- | --- | --- |
| 0.3% | 0.0000027% | 可忽略 | 3 次足够 |
| 5% | 0.0125% | 0.000031% | 3 次，观察趋势 |
| 22% | 1.06% | 0.05% | 先改数据结构 |
| 40% | 6.4% | 1.02% | 别用 WATCH |

我们线上热点账户的冲突率长期在 18%～25% 之间波动，三次重试后残存失败率约 1%，靠下游对账能兜住。

但如果冲突率超过 30%，说明多个请求在抢同一个 key，重试只是把争抢推到下一轮，应该改分片或换 Lua。

我们的告警阈值设在「重试耗尽率 > 0.5%，持续 5 分钟」，这个数字比冲突率本身更能反映业务受损。

另一个更有用的观察是重试次数分布。如果九成请求一次就成、剩下一成走两次，说明竞争是偶发的；如果大量请求稳定卡在第三次，基本可以断定存在热点 key，该动结构了。

### 3.2 指数退避必须带抖动

退避解决的是自激振荡。固定间隔重试会让同一批请求在同一个时刻再次撞车，形成平方级的重试洪峰。

我们见过一次：800 个请求同时冲突，全部 sleep 2ms 后重试，第二次冲突率 78%，直接把 P99 从 9ms 顶到 210ms。

```python
import random, time
from redis.exceptions import WatchError

def backoff(attempt: int, base=0.002, cap=0.020) -> float:
    raw = min(base * (2 ** attempt), cap)
    return raw * (0.5 + random.random() * 0.5)   # 抖动 50% ~ 100%

def run_with_retry(fn, attempts=3):
    for i in range(attempts):
        try:
            return fn()
        except WatchError:
            if i == attempts - 1:
                metrics.incr("watch_retry_exhausted")
                raise
            time.sleep(backoff(i))
```

参数取值建议：base 2ms、cap 20ms、抖动区间 50%～100%，三次尝试的总等待上限约 42ms。

为什么不把 cap 调大？因为事务本身只值几毫秒，等待超过 50ms 就已经输给「换一种方案」。

### 3.3 连接归还前必须复位

WATCH 状态挂在连接上，不在客户端对象上。这条连接被归还到池子时如果没有 UNWATCH 或 DISCARD，脏标记会留给下一个借它的人。

```python
import redis
from redis.exceptions import WatchError

pool = redis.ConnectionPool(max_connections=50, decode_responses=True)
r = redis.Redis(connection_pool=pool)

def deduct(uid: int, amt: int) -> bool:
    with r.pipeline() as pipe:            # 独占连接，退出时 reset
        for _ in range(3):
            try:
                pipe.watch(f"acct:{uid}")
                bal = int(pipe.get(f"acct:{uid}") or 0)
                if bal < amt:
                    pipe.unwatch()        # 主动释放
                    return False
                pipe.multi()
                pipe.decrby(f"acct:{uid}", amt)
                pipe.execute()            # 冲突时抛 WatchError
                return True
            except WatchError:
                continue
    raise RuntimeError("conflict")
```

手写连接池、或者用 Jedis 的 `JedisPool` 时，一定在 `finally` 里显式 `UNWATCH`。

顺带一个反直觉的观察：连接池越大，脏连接的概率越高。50 条连接时我们每月遇到一两次，扩到 200 条后变成每天都出现——连接被复用的间隔拉长，WATCH 残留的时间窗口也跟着变长。

脏连接的故障指纹很好认：偶发 nil、随并发上升而上升、重启进程后立刻消失、换机器复现不了。

## 四、Lua 脚本的原子替代方案

### 4.1 读改写一次落地

把「读余额 → 判断 → 扣减 → 记流水」整段交给服务端脚本，就没有冲突、没有重试、没有双写窗口。

```lua
-- KEYS[1] = acct:{42}   ARGV[1] = 扣减金额
local amt = tonumber(ARGV[1])
local bal = tonumber(redis.call('HGET', KEYS[1], 'balance') or '0')
if bal < amt then
  return {-1, bal}                        -- 余额不足属于正常业务分支
end
redis.call('HINCRBY', KEYS[1], 'balance', -amt)
redis.call('HINCRBY', KEYS[1], 'frozen', amt)
return {0, bal - amt}
```

改完之后，同一压测场景下的 P99 从 11ms 降到 1.4ms，重试相关日志直接归零。

代价是逻辑搬到了服务端，版本管理、灰度、回滚都变复杂。我的经验是：脚本只放最小判定和写入，别把业务编排塞进去。

还有一个易错点：脚本的 sha1 由内容决定，改一个空格就是新版本，旧版本的 LOAD 记录无法复用，回滚前必须把旧脚本体重新加载一遍。

### 4.2 脚本错误也不回滚

脚本不是数据库存储过程。`redis.call` 中途抛错会终止脚本，但之前已经执行的写照样生效。

所以脚本里凡是可能出错的调用，都用 `pcall` 包起来显式处理，或者干脆保证只做确定性写。

另外要注意：5.0 起默认 Effects Replication，脚本里的非确定性命令不再造成主从分叉，但「不中断即原子」这个前提没有变。

```bash
# 脚本先 LOAD 拿 sha1，线上只用 EVALSHA，避免每次传脚本体
SHA=$(redis-cli -p 6379 SCRIPT LOAD "$(cat deduct.lua)")
redis-cli -p 6379 EVALSHA "$SHA" 1 'acct:{42}' 200
# 主节点重启或 SCRIPT FLUSH 之后会回到 NOSCRIPT，必须能回退到 EVAL
redis-cli -p 6379 EVALSHA "$SHA" 1 'acct:{42}' 200
(error) NOSCRIPT No matching script. Please use EVAL.
```

### 4.3 脚本过长会阻塞主线程

脚本执行期间整个实例是阻塞的。`lua-time-limit` 默认 5000ms，超时后只能 SCRIPT KILL 或接受 BUSY。

我们内部约定脚本执行时间 < 2ms、行数 < 200 行，超过就拆或者改数据结构。

上线前一定用 `redis-cli --latency` 和 SLOWLOG 各压一轮，确认 EVALSHA 没有进入慢日志。

还有一个隐蔽风险：脚本里跑 `KEYS *` 或大范围 `SMEMBERS`，单次可能只花 3ms，但在 10 万 QPS 下就是灾难。

我们的脚本都放代码仓库并接进 CI：文件一改就自动 `SCRIPT LOAD` 并记录 sha1，发布单里带上前后 sha1 对比，回滚时把旧版本重新 LOAD 即可。

## 五、管道不是事务的三个证据

### 5.1 管道只省网络往返

PIPELINE 把多条命令一次性发出去，服务端逐条执行，中间完全可能插入别的客户端命令。

它没有隔离性，也没有失败回滚。第 3 条失败不影响第 4 条继续执行。

判断标准很简单：如果「失败一条就必须全部撤销」，管道不适用；如果只是「减少 RTT、允许部分成功」，管道就是最优解。

我们的批量写就全是管道：一次 200 条 HSET，耗时 4.8ms，其中出错的两条单独重试，其余照常落库。

### 5.2 MULTI 塞进管道的坑

把 MULTI/EXEC 和几十条命令一起塞进管道，是很多客户端库的默认行为，看着很省事。

但客户端此时看不到 QUEUED 回复，入队阶段的语法错误只能在最后拿 EXECABORT 时才发现。

更麻烦的是错误定位：整批返回一个数组，你得自己把下标映射回业务语义，日志里全是 `result[17]`，排查时基本靠猜。

所以冲突日志必须自带上下文。下面这个结构是我们最终定下来的版本，重点是 `attempt` 和 `conn` 两个字段——前者区分首次冲突与重试冲突，后者用来识别脏连接。

```json
{
  "event": "watch_conflict",
  "key_pattern": "acct:*",
  "attempt": 2,
  "conflict_rate_1m": 0.22,
  "elapsed_ms": 7,
  "conn": "10.2.3.4:6379/12",
  "budget_left_ms": 43,
  "node": "cluster-3"
}
```

有了这个结构，一次线上抖动可以在五分钟内区分出是「热点争抢」还是「连接污染」，不用再翻全量日志。

我们后来统一规范：写路径用显式 `pipeline(transaction=False)` 做批量，需要原子性的地方单独开事务，两者不混。

## 六、集群模式下的硬性限制

### 6.1 同槽是唯一通行证

Cluster 下事务涉及的所有 key 必须落在同一个 slot，否则直接 CROSSSLOT，连入队都过不去。

```bash
redis-cli -c -p 7000 WATCH acct:42 acct:43
(error) CROSSSLOT Keys in request don't hash to the same slot
redis-cli -c -p 7000 WATCH 'acct:{42}:balance'
OK
# 注意：-c 会自动跟随 MOVED，但重定向之后 WATCH 的连接已经不是原来那条
```

标准解法是 hash tag：把 `{user:42}` 放进每个 key，让它们稳定哈希到同一分片。

代价是热点集中。单用户 10 万 QPS 的场景，hash tag 会把压力全压到一个节点上，这时必须改冷热分离或本地聚合。

### 6.2 故障切换会丢事务

主从复制是异步的。EXEC 返回成功，但主节点在把命令同步给副本之前宕机，这次事务就消失了。

对资金类操作，我会在 EXEC 之后单独发一次 `WAIT 1 50`，确认至少一个副本收到。

实测代价是 P99 增加约 0.6ms，换来的是「已确认写入不会因主从切换丢失」的边界。是否开启取决于业务能不能容忍重复扣减。

注意 `WAIT` 不能放进 MULTI 里。它需要在 EXEC 之后单独发，而且返回值只告诉你「有几个副本确认了」，不告诉你副本上的数据一定可用。

### 6.3 代理层会改写语义

Twemproxy 不支持 MULTI，请求会直接报错；Codis 对 WATCH 的支持也做过裁剪。

如果链路上有代理，先确认它到底透传了哪些命令，别在客户端压测通过就以为万事大吉。

我们有一次灰度到新代理，事务全部变成「只执行了第一条」，原因是代理把 MULTI 拆开单独转发了。

所以选型时把「是否支持 MULTI、WATCH、EVALSHA」三件事列成一张验收表，实测比读文档可靠得多。

## 七、什么时候该放弃 WATCH

### 7.1 单命令能解就别开事务

很多被当成「事务需求」的场景，其实一条命令就能解决，而且天然原子。

- 计数与限流：`INCR`、`INCRBY`、`INCRBYFLOAT`
- 抢占式加锁：`SET key val NX PX 30000`
- 库存扣减且不允许超卖：`DECRBY` 后判断返回值 < 0 再补回
- 唯一性判定：`HSETNX`、`SADD` 返回 1 才算抢到
- 有序队列：`LMOVE`、`ZADD GT`、`ZPOPMIN`

我们统计过历史工单，约 62% 的「事务改造」最终是用单命令或改数据结构解决的。

### 7.2 三类方案横向对照

| 方案 | 原子性 | 需要重试 | 跨 key | 集群可用 | 典型耗时 |
| --- | --- | --- | --- | --- | --- |
| INCR / SET NX / HSETNX | 单命令原子 | 否 | 单 key | 是 | 0.1ms |
| WATCH + MULTI/EXEC | 乐观，可能失败 | 是 | 同槽多 key | 同槽 | 0.3~2ms |
| Lua / FCALL | 脚本内原子 | 否 | 同槽多 key | 同槽 | 0.4ms |
| Redlock 分布式锁 | 互斥，非原子写 | 视实现 | 任意 | 任意 | 2~10ms |
| 数据库事务 | 强一致 | 否 | 任意 | 不适用 | 5~40ms |

看这张表的关键不是挑最快的，而是看「失败时你要付出什么代价」。

WATCH 的失败是廉价的（重试即可），Lua 的失败是昂贵的（写入已部分生效），数据库事务的失败最贵但最安全。

所以选型顺序应该是：能用单命令就别上 WATCH，能上 Lua 就别用分布式锁，能交给数据库就别在缓存里做资金账。

这条顺序我们踩过反例：早期为了省一次 DB 往返，把订单状态和积分扣减都塞进 WATCH，结果两个系统的数据要靠定时任务互相补，维护成本远高于那点延迟。

### 7.3 一条决策路径

```mermaid
flowchart TD
    A[要改多个 key] --> B{能否共用 hash tag}
    B -- 否 --> C[改数据结构或上数据库事务]
    B -- 是 --> D{逻辑可写成纯计算}
    D -- 是 --> E[Lua 或 FCALL]
    D -- 否 --> F{单次冲突率低于 5%}
    F -- 是 --> G[WATCH + EXEC + 3 次退避]
    F -- 否 --> H[拆 key / 分片锁 / 改业务流]
```

我们团队内部就把这张图钉在评审模板里，讨论时先走一遍，能省掉大量「用哪个」的来回。

### 7.4 把参数固化成配置

上面这些数字不要散落在代码里，否则换团队、换业务线时又要重新拍一遍。

```yaml
redis_txn:
  watch:
    max_attempts: 3
    base_delay_ms: 2
    cap_delay_ms: 20
    jitter: [0.5, 1.0]
    forbid_ttl_on_keys: true
    unwatch_on_return: true
  lua:
    use_evalsha: true
    noscript_fallback: true
    max_runtime_ms: 2
  cluster:
    require_hash_tag: true
    fail_fast_on_crossslot: true
```

配置化的好处不是少写几行代码，而是让「参数为什么是这个值」有据可查，评审时能对着表追问。

## 八、六个高频坑与上线清单

下面这两张表是我们内部评审模板的固定部分，事故复盘后每一条都对应过至少一次真实故障。

### 8.1 六个最容易踩的坑

| 坑 | 现象 | 根因 | 处理 |
| --- | --- | --- | --- |
| 只判断 EXEC 是否抛异常 | 扣款静默丢失 | 返回值数组没逐条校验 | 遍历结果，遇 error 走补偿 |
| 把 nil 当成功 | 数据没改却返回 OK | nil 与空数组混淆 | 统一封装，只认 nil 为冲突 |
| 连接未复位 | 偶发全量重试 | 连接级 WATCH 状态泄漏 | finally 里 UNWATCH |
| 事务 key 带 TTL | 周期性失败高峰 | 6.0.9 起过期算修改 | 核心 key 不设 TTL |
| 无限重试 | P99 抖动、线程池打满 | 缺次数上限与时间预算 | 上限 3 次、预算 50ms |
| 跨槽 key | CROSSSLOT | 未使用 hash tag | 评审时用 CLUSTER KEYSLOT 校验 |

### 8.2 上线前检查清单

- 每个事务的 key 都用 `CLUSTER KEYSLOT` 验证过同槽
- EXEC 返回值逐条校验，error 项有对应补偿分支
- 重试次数 ≤ 3、总时间预算 < 50ms，退避带 50% 以上抖动
- 归还连接前无条件 UNWATCH 或 DISCARD，有单测覆盖
- 事务涉及的 key 无 TTL，或 TTL 大于事务窗口的 10 倍
- 冲突率、重试耗尽率、EXECABORT 数量三项独立监控并配置告警
- Lua 脚本执行 < 2ms，配置 NOSCRIPT 回退与 SCRIPT RELOAD 预案
- 资金类链路在 EXEC 后追加 `WAIT 1 50`，并评估重复扣减容忍度
- 每 5 分钟跑一次对账任务，比对 Redis 余额与订单流水

清单里最容易被跳过的是最后一条。事务只是把窗口缩小到毫秒级，并没有消灭不一致的可能。

我现在的默认做法是：任何用了 WATCH 或 Lua 的写路径，都必须配一个能自动发现差异的对账任务，否则视为未完成。
