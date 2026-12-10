# Redis Lua 脚本实战：原子操作、调试与超时治理

> 一段三百行的 Lua 循环足以让整个实例卡住三十秒；一次 `SCRIPT FLUSH` 会让全部客户端的 `EVALSHA` 同时变成 `NOSCRIPT`；而 `MULTI/EXEC` 在"先查后改"面前几乎无能为力。本文把执行模型、键槽纪律、缓存复用与超时熔断串成一条线，用 10 段代码和一张执行模型图把它落到工程上。

## 1. 原子事务解决不了的三件事

很多团队第一次遇到并发写坏数据，第一反应是加 `MULTI/EXEC`。

这套东西在"批量写入"上确实好用，但只要逻辑里出现"如果……就……"，它立刻失效。

下面三件事，是事务模型反复踩坑的地方。

### 条件竞争的根源

典型的库存场景是这样的：先 `GET` 读余量，判断够不够，再 `DECRBY` 扣减。

三步之间隔着两次网络往返，任何一次都可能被别的客户端插队。

判断用的是旧快照，扣减作用在新值上，超卖就这样发生了。

这跟数据库里的丢失更新是同一类问题，只是 Redis 没有行锁可以依赖。

### 原子性的边界

`MULTI/EXEC` 保证的是"队列里的命令连续执行、中间不被打断"。

但队列里的命令在 `EXEC` 之前就已确定，无法根据前一条的返回值决定后一条做什么。

换句话说，它提供的是隔离性，不是条件逻辑。

把判断挪到客户端，等于把竞态窗口留在客户端，问题只是被推迟到下一次压测。

### 全局锁的代价

另一种常见做法是分布式锁：加锁、读、改、解锁。

代价是三次额外往返、锁租约设计、以及锁过期与业务超时不一致的隐患。

在高并发计数场景下，这类开销往往比业务本身还贵。

| 方案 | 能否条件判断 | 往返次数 | 主要问题 |
| --- | --- | --- | --- |
| 单条命令 | 否 | 1 | 表达能力太弱，凑不出"先查后改" |
| MULTI/EXEC | 否 | 2 | 无法基于返回值分支 |
| WATCH + 重试 | 是 | 4 起 | 冲突时重试风暴，尾部延迟高 |
| 服务端脚本 | 是 | 1 | 阻塞主线程，需治理超时 |

记住这张表的核心结论：**能一次往返解决条件写入的，只有服务端脚本**。

脚本把"读、判断、写"压缩进一次调用，中间不再留窗口。

代价是把可控性从客户端转移到了服务端：一段写坏的循环，惩罚的是整个实例。

这也是为什么脚本要当"基础设施代码"来管，而不是随手贴在业务函数里的字符串。

## 2. 脚本执行模型与全局阻塞

`EVAL` 不是把脚本丢给某个后台线程去跑，它是主线程里的一个普通函数调用。

### 单线程里的原子块

Redis 用单线程处理命令，脚本在这条线程上一次性执行完。

执行期间不会切换到别的客户端，也不会插入任何其他命令。

所以脚本天然具备原子性与隔离性，这比 `MULTI/EXEC` 更彻底：中间连命令边界都没有。

### 全局锁的代价

同一条特性反过来就是风险：脚本跑多久，整个实例就停多久。

一百毫秒的脚本，能让同一实例上所有读写一起排队一百毫秒。

如果它跑满五秒，健康检查先超时，客户端连接池跟着耗尽，主从切换可能被误触发。

### 阻塞的传导路径

脚本阻塞的从来不只是 Redis 自己。

主线程停住，客户端命令排队，连接池被占满，上游线程池跟着排队，网关超时，用户看到 502。

整条链路里，唯一"正常"的组件是那个还在跑循环的脚本。

所以评估风险时别只看平均耗时，要看它在最坏输入下的耗时。

```mermaid
flowchart LR
    A["客户端 EVAL 或 EVALSHA"] --> B{"摘要已在缓存?"}
    B -- 否 --> C["解析脚本并计算 sha1"]
    B -- 是 --> D["取出已编译脚本"]
    C --> D
    D --> E["主线程执行, 不切换连接"]
    E --> F["redis.call 直接调本地命令实现"]
    F --> G["结果按协议回写客户端"]
    E -.->|超过 lua-time-limit| H["其他客户端收到 BUSY"]
    H --> I["SCRIPT KILL 或 SHUTDOWN NOSAVE"]
```

这张图里最值得盯住的是虚线那一条：**超时不是中断，只是对外宣告"我忙"**。

后面的熔断章节会专门讲清这一点。

## 3. 键参数分离与集群约束

脚本签名是 `EVAL script numkeys key... arg...`，前 `numkeys` 个是键，其余是参数。

### 参数不要拼键

很多人图省事，把键名从 `ARGV` 里拼出来，写成 `redis.call('GET', 'user:' .. ARGV[1])`。

单机跑得好好的，一上集群就报错，因为代理和路由层根本不知道脚本要访问哪些键。

`KEYS` 声明的用途不止是路由，还包括集群槽位校验、审计和慢查询归因。

### 所有键必须同槽

集群模式下，一个脚本涉及的所有键必须落在同一个哈希槽。

不满足时直接报 `CROSSSLOT Keys in request don't hash to the same slot`。

解决办法是哈希标签：`{order:1001}:stock` 与 `{order:1001}:sold` 只按花括号里的内容算槽位。

注意只有第一对花括号生效：`{a}{b}:key` 只按 `a` 算槽位，第二个花括号只是普通字符。

空花括号 `{}` 等于没有标签，仍然按整串键名算哈希，这点很容易误判。

还要克制键的数量：声明十个键的脚本，集群里就得保证十个键同槽，运维难度陡增。

真正需要跨业务域的操作，应该在应用层拆成两次脚本调用，而不是硬塞进一个脚本。

代理层是另一个隐形约束：Twemproxy、Codis 这类方案对多键脚本的支持参差不齐，有的直接拒绝。

托管版还要看是否禁用了 `EVAL`，某些只读实例只允许 `EVALSHA_RO`。

这些限制在选型阶段问清楚，比上线后被 `CROSSSLOT` 打到再回滚便宜得多。

```lua
-- KEYS 只放键，值一律走 ARGV
local stock = KEYS[1]
local sold  = KEYS[2]
local qty   = tonumber(ARGV[1])

local left = tonumber(redis.call('HGET', stock, 'available') or '-1')
if left < 0 then
  return redis.error_reply('NO_SUCH_STOCK')
end
if left < qty then
  return {0, left}                 -- 业务性失败，用普通返回值表达
end

redis.call('HINCRBY', stock, 'available', -qty)
redis.call('HINCRBY', sold, qty, 1)
return {1, left - qty}
```

```bash
# 先确认两个键同槽，再执行
redis-cli -c CLUSTER KEYSLOT '{order:1001}:stock'   # 例如 12345
redis-cli -c CLUSTER KEYSLOT '{order:1001}:sold'    # 必须同为 12345
redis-cli -c --eval stock.lua '{order:1001}:stock' '{order:1001}:sold' , 3
```

`--eval` 的逗号不能省，它前面是键、后面是参数，写错位置会得到 `ERR Number of keys`。

## 4. 脚本缓存复用与摘要失效

`EVAL` 每次都把整段脚本体发到服务端，几 KB 的脚本在高 QPS 下就是纯浪费的带宽。

### 摘要命中的前提

`EVALSHA` 只发 40 位 sha1 摘要，服务端按摘要查缓存。

命中缓存的前提是脚本曾经被 `EVAL` 或 `SCRIPT LOAD` 装载过，且此后没有清空。

摘要由脚本体内容算出，改一个空格、一个注释都会得到新摘要。

正因如此，脚本里不要写"每次发布都会变"的内容，比如版本号字符串或时间注释。

团队里常见的翻车是：灰度只更新了部分实例的脚本文件，摘要不一致，流量打到哪里行为就不同。

解决办法只有一条：脚本随代码一起发布，摘要写进配置中心，全量实例统一预加载。

### 缓存清空的连锁反应

会让摘要失效的动作比想象中多：`SCRIPT FLUSH`、实例重启、主从切换后连到没有缓存的副本。

失败时的报错是 `NOSCRIPT No matching script. Please use EVAL.`。

如果客户端没有兜底逻辑，这个报错会在切换瞬间放大成一片业务失败。

| 对比项 | EVAL | EVALSHA |
| --- | --- | --- |
| 网络载荷 | 完整脚本体 | 40 字符摘要 |
| 首次调用 | 一定成功 | 可能 NOSCRIPT |
| 缓存清空后 | 自动重新装载 | 需客户端回退到 EVAL |
| 适用场景 | 调试、低频任务 | 生产热路径 |

结论很直接：**生产环境预加载加 EVALSHA，客户端保留 EVAL 兜底**。

7.0 之后还有另一种选择：把脚本注册成 FUNCTION，带名字和库的概念，不再依赖摘要。

但函数库的部署与更新同样需要版本管理，它解决的是"谁来装载"，不是"脚本写得对不对"。

```bash
redis-cli SCRIPT LOAD "$(cat rate.lua)"     # 返回 sha1，启动时写进配置或内存
redis-cli SCRIPT EXISTS <sha1>              # 1 表示还在缓存里
redis-cli EVALSHA <sha1> 1 'rl:{uid:42}' 10 60
redis-cli SCRIPT FLUSH                      # 谨慎：所有客户端下一次 EVALSHA 都会失败
redis-cli INFO commandstats | grep -E 'cmdstat_(eval|evalsha)'
```

最后一条命令很值得养成习惯，`usec_per_call` 能直接告诉你脚本的平均耗时。

## 5. 确定性约束与复制语义

脚本在副本上如何重放，是所有"线上和预发结果不一致"问题的源头。

### 随机与时间的限制

Redis 5 之前，脚本必须是确定性的：同样的输入必须产生同样的写入。

在写命令之后使用 `TIME`、`RANDOMKEY`、`SRANDMEMBER` 这类命令，会直接报错。

因为旧模式复制的是脚本本身，副本重放时若取到不同的随机值，主从数据就分叉了。

### 复制效果的差异

5.0 引入效果复制：脚本照旧执行，但复制的是它产生的写命令序列，外面包一层 `MULTI/EXEC`。

7.0 起效果复制成为唯一模式，`redis.replicate_commands()` 退化成兼容用的空调用。

这不代表可以随意用时间：副本、审计、对账看到的仍是不同时刻的值。

| 命令或能力 | 旧模式（复制脚本） | 效果复制（7.x 默认） | 建议 |
| --- | --- | --- | --- |
| `TIME` | 写后禁用 | 允许 | 由客户端传入 ARGV |
| `RANDOMKEY` | 写后禁用 | 允许 | 用 ARGV 传随机种子 |
| `SPOP` | 有条件限制 | 允许 | 结果不确定，需能对账 |
| `redis.call` 写入 | 直接写入 | 包在事务里传播 | 尽量放在脚本后段 |
| 大结果集 | 复制压力小 | 传播命令量变大 | 控制单次处理条数 |

最稳的做法是**把时间、随机数、批次大小全部从客户端传进来**，脚本只做纯函数式的判断与写入。

时间戳从 `ARGV` 传入还有额外好处：多实例之间的判定基准一致，重放时也能复现当时的窗口。

反过来，脚本里自己取 `TIME`，同一秒内的两个请求在副本上可能被排到不同秒，窗口就错位了。

效果复制还有一个副作用：传播量变大。

一条 `SPOP` 在旧模式下只传播一行脚本调用，在效果复制下会传播一条具体的 `SREM`。

如果脚本里循环写了上千个键，主从之间就要传上千条命令，带宽和复制延迟都会被推高。

所以单次脚本处理的键数量要有明确上限，几十到一两百个通常是可以接受的范围。

还有一个容易忽略的点：AOF 里持久化的是效果，不是源码。

修改脚本逻辑不会重写历史 AOF，回放时仍然是旧逻辑产生的旧效果，对账时心里要有数。

## 6. 长脚本阻塞与强制熔断

### 超时判定的两个阈值

第一个阈值是 `lua-time-limit`，默认 5000 毫秒，意思是"跑了这么久之后，开始对别的客户端回 BUSY"。

注意它并不会终止脚本，也不会打断当前调用，只是把实例标记成忙碌。

第二个阈值是运维的耐心：健康检查超时、连接池耗尽、哨兵判定主观下线，通常比五秒更早。

### 安全的终止方式

唯一温和的手段是 `SCRIPT KILL`，但它有个硬条件：脚本还没执行过任何写命令。

一旦脚本里出现过写操作，`SCRIPT KILL` 会返回 `UNKILLABLE`，只能 `SHUTDOWN NOSAVE` 保命。

真遇到 `UNKILLABLE` 时，能做的只有两件事：等它自己跑完，或者 `SHUTDOWN NOSAVE` 之后从副本恢复。

前者取决于循环上界，后者会丢掉未落盘的写入，所以两者都不算"处理"，只能算"止损"。

更实际的做法是提前演练一次：在预发用一条故意死循环的脚本，走完 BUSY、`SCRIPT KILL`、`UNKILLABLE` 的完整路径。

演练过的团队，真出事时不会先去翻文档，也不会把 `SHUTDOWN NOSAVE` 当成重启命令敲下去。

```lua
-- 反面教材：边算边写，一旦超时连 SCRIPT KILL 都救不了
local n   = tonumber(ARGV[1])
local acc = 0
for i = 1, n do
  acc = acc + (i % 97)
  if i % 100000 == 0 then
    redis.call('INCR', KEYS[1])   -- 第一次写入之后就变成 UNKILLABLE
  end
end
return acc
```

```bash
redis-cli CONFIG SET lua-time-limit 200          # 仅为演示，生产保持默认
redis-cli EVAL "$(cat spin.lua)" 1 'spin:{1}' 100000000 &   # 制造长脚本
redis-cli PING                                    # BUSY Redis is busy running a script
redis-cli SCRIPT KILL                             # 无写入时成功，有写入时返回 UNKILLABLE
redis-cli SHUTDOWN NOSAVE                         # 最后手段，会丢未落盘数据
```

工程上的经验阈值是：单个脚本的 P99 控制在 1 毫秒以内，最坏情况不超过 10 毫秒。

超过这个量级，就不是"优化脚本"的问题，而是该拆批次、改成后台任务或换数据结构了。

拆批次的写法很朴素：客户端按 100 个元素一组循环调用，脚本只处理一组。

这样每次阻塞都是毫秒级，失败也只影响一小批，重试成本可控。

排障时先看 `SLOWLOG GET` 里 `EVAL` 的耗时分布，再结合 `INFO commandstats`，通常就能定位到是哪段脚本。

## 7. 调试脚本的四种可行手段

脚本没有断点、没有 IDE，能用的手段其实就四类。

### 先做最小化复现

脚本报错时，先把输入缩到最小：一个键、一个参数，能复现再谈其他。

很多"脚本有问题"最后都被证明是调用方少传了一个 ARGV，或者 `numkeys` 写成了参数个数。

把 `redis-cli --eval` 的完整参数列表抄进工单，比截一段日志有用得多。

### 日志级别的选择

`redis.log` 支持 `LOG_DEBUG`、`LOG_VERBOSE`、`LOG_NOTICE`、`LOG_WARNING`。

日志只会写入服务端日志文件，客户端看不到，别指望它替代返回值。

`LOG_DEBUG` 只有在 `loglevel debug` 时才会落盘，生产环境打开会迅速刷爆磁盘。

### 交互调试的三步

`redis-cli --eval` 适合验证参数与键的切分是否正确。

`SCRIPT DEBUG YES` 之后，下一次 `EVAL` 会进入内置的 Lua 调试器，可以用 `list`、`next`、`print`、`continue`、`abort`。

调试结束务必 `SCRIPT DEBUG NO`，否则后续请求会被拖进调试会话。

调试器只建议在预发或本地用，生产上它会挂起会话，直到你敲 `continue` 或者它自己超时。

### 只读脚本的价值

`EVAL_RO` 与 `EVALSHA_RO` 是 7.0 提供的只读变体，脚本里出现写命令会直接报错。

它既能跑在只读副本上做演练，也能当成一道"这个脚本真的没写吗"的自检。

```bash
redis-cli --eval rate.lua 'rl:{uid:42}' , 10 60      # 逗号前是键，逗号后是参数
redis-cli SCRIPT DEBUG YES
redis-cli EVAL "$(cat rate.lua)" 1 'rl:{uid:42}' 10 60
# 调试器里依次敲：list / next / print current / continue / abort
redis-cli SCRIPT DEBUG NO
redis-cli EVAL_RO "$(cat rate.lua)" 1 'rl:{uid:42}' 10 60   # 写命令会在这里暴露
```

排查"脚本返回了奇怪的值"时，最有效的做法是把中间变量拼成数组 `return {current, ttl, limit}` 一次性带出来。

本地复现时，用 `docker run -p 6379:6379 redis:7` 起一个干净实例，比在预发环境里猜要快得多。

复现脚本别直接跑全量参数，先用 `n=1`、`n=2` 这类边界值，再逐步放大。

## 8. 限流、库存与幂等扣减

### 限流脚本的骨架

固定窗口限流只需一条 `INCR` 加一次过期设置，但必须用脚本把两步合并。

否则第一次计数与设置 TTL 之间崩掉，键就会永久驻留，把用户锁死。

```lua
-- 固定窗口限流：计数、判定、过期一次完成
local key    = KEYS[1]
local limit  = tonumber(ARGV[1])
local window = tonumber(ARGV[2])       -- 秒

local current = redis.call('INCR', key)
if current == 1 then
  redis.call('PEXPIRE', key, window * 1000)
end

local ttl = redis.call('PTTL', key)
if current > limit then
  return {0, current, ttl}             -- 0 表示被限流
end
return {1, current, ttl}
```

返回值定成数组是个好习惯：调用方一次拿到"是否通过、当前计数、剩余窗口"，不用二次查询。

注意数组里的数字返回后会变成整数回复，浮点部分会被截断，别把小数当毫秒用。

固定窗口在跨窗口边界会放过两倍流量，要更平滑就把 `ZSET` 换成滑动窗口，但单次成本会上升。

滑动窗口用 `ZREMRANGEBYSCORE` 清理过期成员，再用 `ZCARD` 判断，三步同样要放在一个脚本里。

### 库存扣减的边界

扣减必须幂等：网络超时后客户端会重试，重试不能多扣一次。

用订单号或请求号做幂等键，先 `HSETNX` 占位，成功才继续扣减。

```lua
-- 幂等扣减：同一 request_id 只生效一次
local stock = KEYS[1]
local order = KEYS[2]
local req   = ARGV[1]
local qty   = tonumber(ARGV[2])

if redis.call('HSETNX', order, req, 'pending') == 0 then
  return {2, 0}                        -- 重复请求，直接返回
end

local left = redis.call('HINCRBY', stock, 'available', -qty)
if left < 0 then
  redis.call('HINCRBY', stock, 'available', qty)   -- 手工回滚
  redis.call('HDEL', order, req)
  return {0, 0}                        -- 库存不足
end

redis.call('HSET', order, req, 'done')
return {1, left}
```

### 部分成功最难处理

脚本对其他客户端是原子的，但对自身不是事务：中途 `redis.call` 报错，前面的写入照样保留。

例如先扣库存、再写订单，第二步因为类型错误失败，库存已经少了一份。

所以要么把校验全部前置（推荐），要么改用 `redis.pcall` 自己接管错误。

`redis.pcall` 不会中断脚本，它把错误当成一张表返回，可以判断 `ok.err` 之后再手工补偿。

最省事的做法仍然是：所有 `tonumber`、所有存在性判断、所有类型检查，全部放在第一条写命令之前。

## 9. 脚本预加载与客户端封装

封装的目标只有两个：启动时预加载，运行时不因 `NOSCRIPT` 失败。

```python
import hashlib, redis
r = redis.Redis(decode_responses=True)
LUA = open('rate.lua', encoding='utf-8').read()
SHA = hashlib.sha1(LUA.encode()).hexdigest()

def run_rate(key, limit, window):
    try:
        return r.evalsha(SHA, 1, key, limit, window)
    except redis.ResponseError as e:
        if 'NOSCRIPT' not in str(e):
            raise
        return r.eval(LUA, 1, key, limit, window)      # 缓存被清后自动回退
```

`redis-py` 的 `register_script` 已经内置这套回退，还带本地摘要缓存，能省掉每次算 sha1 的开销。

线上还应把脚本加载放进应用启动的健康检查，避免第一批流量撞上冷缓存。

监控上建议单独给脚本调用打点：耗时 P99、`NOSCRIPT` 次数、`BUSY` 次数。

`NOSCRIPT` 突然升高，基本等于有人执行了 `SCRIPT FLUSH`，或者刚发生过主从切换。

这也解释了为什么"重启一下试试"在脚本场景里特别危险：重启本身就会清空脚本缓存。

如果重启后流量瞬间打到冷缓存，而客户端又没有回退，就会形成一次自制的故障。

`BUSY` 出现一次就该报警，它不是"偶发繁忙"，而是有脚本突破了时间预算。

连接池也要留余量：一个卡住的脚本会占满所有连接，后面的请求连排队的机会都没有。

## 10. 六个高频坑与验收清单

| 坑 | 现象 | 正确做法 |
| --- | --- | --- |
| 从 ARGV 拼键名 | 集群报 CROSSSLOT 或键不参与路由 | 键一律写进 KEYS，值只走 ARGV |
| 跨槽访问多个业务键 | CROSSSLOT 随机出现 | 全链路统一哈希标签 |
| 脚本里全量遍历大集合 | 单次耗时上百毫秒，慢查询堆积 | 用 SCAN 分批，单次限量 |
| 把 SCRIPT KILL 当万能 | 报 UNKILLABLE 只能重启 | 写命令后置，校验前置 |
| 依赖服务端 TIME | 主从、副本、对账结果不一致 | 时间由客户端传入 |
| 忽略返回值长度 | 多返回值被调用方解包错位 | 固定返回结构，带版本号 |

上线前按这份清单过一遍，大多数事故都能挡在灰度之前。

| 检查项 | 通过标准 |
| --- | --- |
| 键声明 | 所有键都在 `KEYS` 里，且落在同一槽 |
| 循环边界 | 没有无界循环，单次处理条数有上限 |
| 写入位置 | 写命令集中在尾部，超时后仍可 `SCRIPT KILL` |
| 可重放性 | 时间与随机数由调用方传入 |
| 缓存策略 | 启动预加载，热路径 `EVALSHA` 并带兜底 |
| 返回结构 | 定长数组，错误用 `redis.error_reply` |
| 压测留痕 | 看过 `INFO commandstats` 的 `usec_per_call` |

把这些当成脚本的"发布门禁"，比事后盯着慢查询日志捞异常要省力得多。

真正需要警惕的从来不是 Lua 语法，而是那句"反正原子，随便写"。

脚本写得越顺手，越说明它值得被当成一段真正的代码来 review。

毕竟它跑在整个实例的主线程上，一次疏忽的代价，由所有业务一起承担。
