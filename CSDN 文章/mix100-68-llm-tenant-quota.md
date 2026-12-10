# 推理服务多租户配额实战：Token 预算、排队与公平调度

> 共享推理集群最怕的不是流量大，而是某个租户把显存占满之后，还觉得自己一切正常。
> 配额不是一张写在文档里的静态表格，而是每次生成前都要做一次、并且要能解释的裁决。
> 这篇从吵闹邻居讲到令牌桶、公平队列和对账，把准入链路完整走一遍。

## 一、共享集群里的吵闹邻居

先看一个很典型的线上事故。集群里跑了 30 多个业务租户，共用 8 张推理卡，平时首 token 延迟稳定在 1.2 秒。

某天下午，一个数据分析团队提交了 200 并发、`max_tokens=4096` 的批量摘要任务。二十分钟后，在线客服机器人的首 token 延迟涨到 9 秒。

监控面板上 GPU 利用率 96%，看起来资源用得很满，但业务侧已经在报警了。排查下来没有任何一行代码抛异常。

原因很简单：**大请求把 KV Cache 和批处理槽位吃光了**，短请求只能排在里面等显存。

这就是典型的吵闹邻居（noisy neighbor）问题。它和传统 Web 服务的过载不太一样，处理思路也完全不同。

Web 服务过载时请求是独立无状态的，加机器、丢请求、限流三招基本够用。推理服务却是一个有状态的资源池。

显存碎片、批大小、序列长度会互相影响。一个长序列进来，可能让整个批的吞吐都掉下去。

| 现象 | 常见误判 | 真实原因 |
|---|---|---|
| 首 token 延迟暴涨 | 网络抖动 | 队列积压，排在长请求后面 |
| GPU 利用率 96% | 资源利用良好 | 满的是长序列，短请求被饿死 |
| 部分租户 5xx | 模型服务崩了 | 显存 OOM 触发调度降批 |
| 单租户吞吐正常 | 集群整体没问题 | 它正是那个吵闹邻居 |

吵闹邻居最隐蔽的地方，是它不会制造错误。延迟、成功率、错误码全都在阈值内，只有用户的体感在变差。

等到有人反馈“今天的机器人怎么这么慢”，往往已经过去了半小时。这半小时里，成本还在照常燃烧。

所以配额系统的第一目标不是省钱，而是让资源分配变得可预期。可预期之后，成本才可控。

所以配额系统要解决的不是“谁用得太多”，而是“谁在什么时候可以占用多少资源”。这是一次准入决策，不是一次统计。

配额表同时也是一份资源契约。它写清了每个租户在高峰期最多能拿到什么，出问题时大家有共同的事实基础。

没有这份契约，资源紧张时的每一次调整都会变成部门之间的拉扯。

## 二、配额到底该切几个维度

只用一个维度，几乎一定会漏。下面这五个维度我都在生产里用过，各有各的盲区。

| 维度 | 能拦住什么 | 单用时的盲区 | 实现成本 |
|---|---|---|---|
| RPM | 请求洪峰、脚本刷接口 | 100 个小请求和 100 个长请求成本差几十倍 | 低 |
| TPM | token 成本、长上下文滥用 | 生成前不知道输出多长，只能预留 | 中 |
| 并发数 | 显存占用、批槽挤兑 | 不反映累计用量，夜间长任务照样烧钱 | 低 |
| GPU 秒 | 真实算力成本 | 粒度粗，短请求难归因 | 高 |
| 月度预算 | 财务超支 | 太滞后，只能事后熔断 | 中 |

我的组合方式是三层：入口用 RPM 和并发做粗筛，TPM 做成本控制，GPU 秒和月度预算做兜底。

维度值怎么定，不要拍脑袋。先看一周的用量分布，取 P95 作为起点，再乘一个安全系数。

租户少于二十个时，逐租户手写配置最省事。过了五十个，就必须引入 tier 模板，否则配置本身会变成故障源。

还有一个常被漏掉的维度是模型。同一个租户调 7B 和调 70B，成本差十倍，配额理应分开计算。

粗筛要快，最好在网关内存里就能判掉；成本控制要准，必须依赖 token 计数；预算兜底可以慢一点，按小时聚合就够。

三层不要写成三套系统。它们应该是同一条准入链路上的三个检查点，共享同一个租户标识和同一份用量账本。

每层都要留一点余量。把 TPM 卡到实测峰值，等于把偶发的重试也判成超限。

我一般给核心租户留 15% 到 20% 的 headroom，给新租户留得更多，因为他们的流量曲线还看不清。

下图是一次生成请求的完整准入流程：

```mermaid
flowchart TD
    A[客户端请求] --> B[鉴权与租户解析]
    B --> C{RPM 与并发检查}
    C -->|超限| R[429 + Retry-After]
    C -->|通过| D[估算 prompt + max_tokens]
    D --> E{Lua 令牌桶扣减}
    E -->|余额不足| R
    E -->|成功| F[写入预留记录]
    F --> G{优先级分道}
    G -->|interactive| H[低延迟队列]
    G -->|batch| I[尽力而为队列]
    H --> J[DRR 公平调度]
    I --> J
    J --> K[vLLM 连续批处理]
    K --> L[结算实际 usage]
    L --> M[写入用量账本]
```

配置层面，我倾向于把租户策略外置成 YAML，代码只负责解释规则。

```yaml
tenants:
  - id: cs-bot
    tier: interactive
    rpm: 600
    tpm: 180000
    max_concurrent: 40
    max_tokens_cap: 1024
    monthly_budget_usd: 2400
  - id: data-batch
    tier: batch
    rpm: 120
    tpm: 900000
    max_concurrent: 8
    max_tokens_cap: 4096
    monthly_budget_usd: 900
defaults:
  tier: standard
  rpm: 60
  tpm: 20000
  max_concurrent: 4
  max_tokens_cap: 2048
```

注意 `max_tokens_cap` 这一项。它看起来像个技术参数，其实是配额系统里最有效的成本闸门。

一个租户可以把 TPM 用满，也可以把并发用满，但单请求最多只能生成 1024 个 token，它就无法用一个大请求拖垮整批。

配置的加载方式也值得一说。我倾向于启动时加载、运行时可热更新，并且把每次变更写进审计日志。

配额是能直接影响收入的开关。谁在什么时候把某个租户的 TPM 从两万调到二十万，必须留痕。

## 三、生成前计数还是生成后记账

这是做配额时最容易被跳过的问题。答案很明确：**两个都要，但用途不同**。

生成前必须预留，否则并发请求会同时通过检查，然后在结算时一起超额。生成后必须结算，否则账本和真实用量永远对不上。

预留的公式很朴素：`reserve = prompt_tokens + max_tokens`。前者算得准，后者是租户自己声明的上限。

这个公式偏保守。它假设最坏情况，所以会短暂高估占用，但能保证不会超卖。

预留记录必须带 TTL。进程崩溃、请求被取消、客户端断开，都可能让预留变成孤儿。

孤儿预留不会自己消失，它会让租户的可用额度越来越小，最后表现为“没跑几个请求却一直被限流”。

更严谨的做法是加一个清扫任务，把超过十分钟仍是 held 状态的记录释放掉，并打点告警。

### 3.1 预留与结算两段式

下面是最小可用的守卫实现。它在调用模型前预留，在拿到 `usage` 后结算差额。

```python
class QuotaGuard:
    def reserve(self, tenant_id, prompt_tokens, max_tokens, req_id):
        cap = self.tenants[tenant_id]["max_tokens_cap"]
        cost = prompt_tokens + min(max_tokens, cap)
        ok, left, wait_ms = self._take(tenant_id, cost)
        if not ok:
            raise QuotaExceeded(tenant_id, left, wait_ms)
        self.redis.hset(f"resv:{req_id}", mapping={"tokens": cost})
        self.redis.expire(f"resv:{req_id}", 1800)
        return cost

    def settle(self, req_id, prompt, completion):
        held = int(self.redis.hget(f"resv:{req_id}", "tokens") or 0)
        actual = prompt + completion
        if held > actual:
            self._refund(req_id, held - actual)
        self.redis.hset(f"resv:{req_id}", "state", "settled")
        return actual
```

重点在 `settle`：只退还多预留的部分，不足的部分记成欠账，不阻塞当前请求。

欠账不能无限累积。如果一个租户每天都在结算时超额，说明它的 TPM 定得比实际需求低，应该调额而不是继续记账。

预留还有一个隐性成本：它让“可用额度”这个数字变得不直观，租户看到的余额会上下跳。

所以对外暴露的额度接口要说明口径，是已扣除预留的实时值，还是按小时汇总的账单值。混着用一定会引起争议。

预留在流式场景里更关键。流式响应要在最后一个 chunk 才带 `usage`，如果等到那时才扣减，前面几十秒的并发早就把额度透支了。

### 3.2 估算偏差的兜底

预估一定有偏差。中文场景尤其明显，`len(text) / 4` 这种土办法会低估一倍以上。

我的做法是：准入用真实 tokenizer，出账用服务端返回的 `usage`。两套数字允许有差异，但要能对齐。

另一个常被忽略的点是模板开销。聊天请求要拼系统提示、历史消息、工具描述，这些 token 都要算进 prompt。

一次多轮对话里，历史消息可能比用户当前这句话长十倍。只按最后一句估算，预留会严重不足。

保守预留会带来一个副作用：租户看到可用额度比实际少。通常预留只持续几秒到几十秒，影响可以接受。

真正需要担心的是长任务。一个跑 5 分钟的批量请求，会一直占着预留额度。

对这类请求，我会按 `tier` 放大预留窗口，并在结算后立刻释放，同时把偏差写进日志，用来调整下一轮的估算系数。

估算系数不要全局一个值。按租户、按模型分开统计，收敛得更快，也不会互相拖累。

## 四、Redis 令牌桶的原子扣减

令牌桶适合做配额，因为它同时表达速率和突发。参数只有两个：补充速率和桶容量。

问题出在实现上。很多代码写成先 `GET` 再 `SET`，本地压测没问题，一上并发就开始超额放行。

读和写之间有一个窗口，几十个请求会同时读到“还有余额”，然后一起扣。

正确做法是把判断和扣减放进一个 Lua 脚本。Redis 单线程执行脚本，天然是原子的。

Redis 自己也可能成为瓶颈。热门租户的所有请求打同一个键，单分片的 QPS 会先到顶。

本地可以先做一层粗判，用进程内计数器挡掉明显超额的请求，只把边界请求送到 Redis 精确扣减。

还有一个细节是时钟。用各实例的本地时间算补充量，机器之间差几秒，桶的速率就会飘。统一在脚本里用 `TIME` 取时间，能省掉一整类难查的问题。

### 4.1 键设计与过期时间

键用 `quota:tb:{tenant_id}`，带 hash tag 是为了让集群模式下同一个租户的键落在同一槽位。

值用 hash，存 `tokens` 和 `ts` 两个字段。不要为每个窗口建新键，否则键数量会随租户数乘时间窗口膨胀。

过期时间设成桶从空到满所需时间的 3 倍。太短会丢失补充状态，太长会留下大量冷租户的死键。

### 4.2 扣减脚本的幂等

令牌桶只解决“扣得对不对”，不解决“扣了几次”。客户端超时重试时，同一个逻辑请求可能被扣两次。

解决办法是让客户端带 `Idempotency-Key`，服务端用 `SET NX` 抢占一个 10 分钟的记录。

抢到才执行扣减，抢不到就直接返回上一次的结果。这样重试是安全的。

幂等记录和预留记录可以合并成一张 hash，少一次往返。高 QPS 下，每一次 Redis 往返都是实打实的延迟。

```lua
-- KEYS[1] bucket key, ARGV: rate, burst, cost, now_ms
local rate = tonumber(ARGV[1])
local burst = tonumber(ARGV[2])
local cost = tonumber(ARGV[3])
local now = tonumber(ARGV[4])
local b = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens = tonumber(b[1])
local ts = tonumber(b[2])
if tokens == nil then tokens = burst; ts = now end
local elapsed = math.max(0, now - ts) / 1000.0
tokens = math.min(burst, tokens + elapsed * rate)
local allowed = tokens >= cost
local wait_ms = 0
if allowed then
  tokens = tokens - cost
else
  wait_ms = math.ceil((cost - tokens) / rate * 1000)
end
redis.call('HSET', KEYS[1], 'tokens', tokens, 'ts', now)
redis.call('PEXPIRE', KEYS[1], math.ceil(burst / rate * 3000))
return {allowed and 1 or 0, math.floor(tokens), wait_ms}
```

脚本返回三个值：是否放行、剩余令牌、需要等待的毫秒数。第三个值直接就能填进 `Retry-After`。

有了它，限流响应不再是干巴巴的拒绝，客户端知道该等多久。

脚本里那几行补充逻辑看似简单，却决定了桶的行为。补充放在判断之前，桶才是连续的；放在之后，就会出现“刚扣完就补”的抖动。

## 五、公平队列与队头阻塞问题

通过了配额检查，不代表马上能跑。请求还要排队进调度器，而排队策略决定了公平性。

最直觉的做法是一个全局 FIFO 队列。它在流量均匀时表现很好，在多租户场景下却是个灾难。

假设批处理租户一次性塞进 300 个请求。在线租户的第 301 个请求，就得等前面全部跑完。

哪怕在线请求只需要 200 毫秒，它也得排在 20 分钟队尾。这就是队头阻塞在租户维度上的放大。

加权轮询（WRR）能缓解这个问题。每个租户有个权重，调度器按权重比例取请求。

它实现简单，但粒度粗。权重 10 的租户和权重 1 的租户，在一个轮次里仍然是“一次取一个”，容易产生突发。

公平性是可以量化的。我通常看两个数：各租户的吞吐占比是否接近权重，以及最慢租户的等待时间是否收敛。

如果某个租户的 P99 等待持续上升，说明它的赤字一直补不上。多半是 quantum 设小了，或者队列里全是长请求。

还有一种伪公平：每个租户的请求数一样，但 token 消耗差五倍。按请求数调度看起来公平，账单上却完全不公平。

赤字轮询（DRR）更细腻。每个租户维护一个赤字计数器，每轮加上自己的 quantum，取请求时按成本扣减。

### 5.1 赤字轮询的落地

关键在 quantum 的单位。如果按请求数算，长请求会占便宜；按 token 估算值算，才真正公平。

```python
class DrrScheduler:
    def __init__(self, quantum):
        self.quantum = quantum
        self.deficit, self.queues = defaultdict(int), defaultdict(deque)

    def next_batch(self, limit=8):
        out = []
        while len(out) < limit:
            progressed = False
            for tid, q in list(self.queues.items()):
                if not q:
                    self.deficit[tid] = 0
                    continue
                cost = q[0]["est_tokens"]
                self.deficit[tid] += self.quantum.get(tid, 1000)
                if self.deficit[tid] >= cost:
                    self.deficit[tid] -= cost
                    out.append((tid, q.popleft()))
                    progressed = True
            if not progressed:
                break
        return out
```

这段代码里有个容易忽略的细节：空队列要把赤字清零。否则租户闲一段时间再回来，会攒出一大笔“信用”，瞬间插队。

信用这东西在调度里很危险。它会让一个刚上线的租户瞬间拿到大量批槽，把稳定运行的租户挤出去。

队头阻塞还有一层：即使队列公平，单个生成请求也可能占住批槽 20 秒。

vLLM 的连续批处理能缓解这一点，它允许新请求在迭代之间插入。但如果显存被长序列占满，插入也无处可去。

所以队列之外，还要按 `max_tokens` 分道。短请求走快车道，长请求走慢车道，两条道各自限并发。

| 策略 | 公平性 | 成本感知 | 实现难度 | 适用场景 |
|---|---|---|---|---|
| 全局 FIFO | 差 | 无 | 极低 | 单租户内部 |
| WRR | 中 | 弱 | 低 | 租户少、权重稳定 |
| DRR | 好 | 强 | 中 | 多租户共享集群 |
| 分道 + DRR | 好 | 强 | 中高 | 混合负载生产环境 |

我的默认选择是最后一种。分道解决“长短混跑”，DRR 解决“租户之间”，两层各管一件事。

分道之后要监控两条道的排队长度。快车道空、慢车道爆满，是健康状态；反过来就说明准入判断错了。

队列等待时间和执行时间要分开打点。只报总延迟，你无法判断该扩容还是该调调度。

## 六、优先级分级与抢占策略

公平不等于平等。在线客服和离线报告，本来就不该抢同一份资源。

我把租户分成三类：`interactive`、`standard`、`batch`。分级依据是 SLO，不是付费金额。

付费只能决定配额大小，不能决定紧急程度。一个付得多的批处理租户，也不该阻塞在线对话。

分级要落在配置里，不能靠口头约定。租户 id 到等级的映射应该有唯一来源，改等级要走变更流程。

否则某天一个批任务被临时标成 interactive，整个集群的 SLO 都会跟着抖。

| 等级 | 目标延迟 | 并发上限 | 可被抢占 | 典型负载 |
|---|---|---|---|---|
| interactive | 首 token < 1s | 高 | 否 | 客服、搜索问答 |
| standard | 首 token < 3s | 中 | 部分 | 内部工具、内容生成 |
| batch | 尽力而为 | 低 | 是 | 摘要、标注、离线评测 |

抢占不是把正在跑的请求杀掉那么简单。中断一个已经生成 3000 token 的请求，前面的算力就白费了。

我的顺序是：先拒新请求，再缩 `max_tokens`，最后才中断并重新入队。

拒新请求最便宜，对用户体验的伤害也最小。批处理客户端本来就应该能接受 429 和稍后重试。

缩 `max_tokens` 次之。把上限从 4096 降到 1024，多数摘要任务仍然可用，只是结果短一些。

中断放最后，而且要记录被中断的请求 id。重新入队时给它更高的赤字，避免反复被踢。

抢占频率要打点。如果 batch 租户每小时被抢占几十次，说明配额分配本身就不合理，靠抢占兜底只是掩盖问题。

## 七、优雅限流与客户端重试

限流做得好不好，一半看服务端，一半看客户端。服务端只回一个 429，等于把难题丢给了调用方。

首先要区分两个状态码。429 表示配额用完，503 表示集群暂时没有容量。

这个区分很重要。429 的客户端应该等，503 的客户端应该换实例或者降级。

429 的占比本身也是指标。持续高于 5%，说明配额太紧或者流量确实涨了；低于 0.1%，说明限流可能形同虚设。

两个方向都要看。只盯错误率，会漏掉“配额太松”这种更贵的问题。

服务端还应该限制单连接并发。一个客户端开两百个连接重试，配额没超，连接池先被打穿。

在网关层按租户做并发信号量，比在应用层做要便宜得多。

响应里必须带 `Retry-After`，单位用秒。再配上 `X-RateLimit-Limit`、`X-RateLimit-Remaining`、`X-RateLimit-Reset` 三个头。

错误体要有稳定的机器可读字段，别只给一句中文提示。

```json
{
  "error": {
    "code": "quota_exceeded",
    "message": "tenant tpm exhausted, retry after 3s",
    "tenant": "data-batch",
    "dimension": "tpm",
    "limit": 900000,
    "used": 903210,
    "retry_after_ms": 3000,
    "request_id": "req_8f21c4"
  }
}
```

客户端这边，最常见的问题是没有抖动。所有请求同时收到 `Retry-After: 3`，三秒后又同时打回来。

正确的退避是“指数退避 + 全抖动”：在 `0` 到 `base * 2^attempt` 之间取随机值，再和 `Retry-After` 取较大者。

```python
import random, time

def call_with_backoff(fn, max_attempts=4, base=0.4):
    for attempt in range(max_attempts):
        r = fn()
        if r.status_code == 200:
            return r
        if r.status_code == 400 or r.status_code == 401:
            r.raise_for_status()          # 不要重试的确定性错误
        retry_after = float(r.headers.get("Retry-After", 0))
        if attempt == max_attempts - 1:
            r.raise_for_status()
        ceiling = base * (2 ** attempt)
        time.sleep(max(retry_after, random.uniform(0, ceiling)))
    raise RuntimeError("unreachable")
```

再配一个 `Idempotency-Key`，重试就不会产生重复计费。这两件事必须一起做。

只做退避不做幂等，会在网络超时时重复扣费；只做幂等不做退避，会在配额恢复的瞬间形成二次洪峰。

## 八、计量对账与账单闭环实践

配额管的是“能不能用”，计量管的是“用了多少”。后者做不准，前者迟早会失去信任。

每条请求都要落一条用量记录：租户、模型、prompt token、completion token、GPU 秒、结束时间、请求 id。

记录直接写消息队列，异步落库。不要在主链路上同步写数据库，那会成为新的瓶颈。

GPU 秒的归因比 token 难。一个批里混了三个租户的请求，算力怎么分？

我的做法是按 token 数分摊，再乘模型系数。它不完美，但可解释、可复现，客户质疑时拿得出算法。

账单还要能下钻。客户问“这个月怎么涨了”，你得能从总账一路点到某天某个请求的 usage 记录。

计量还有个边界问题：失败的请求算不算？我的口径是，已经产生算力的算，准入阶段被拒的不算。

这个口径要提前写进合同，否则月底一定会有争议。

### 8.1 按小时汇总用量

账单和看板都按小时聚合。用窗口函数把原始记录滚成租户维度的小时表，是最省事的做法。

```sql
INSERT INTO usage_hourly (tenant_id, hour, prompt_tokens, completion_tokens, gpu_seconds, cost_usd)
SELECT
  tenant_id,
  date_trunc('hour', finished_at) AS hour,
  SUM(prompt_tokens),
  SUM(completion_tokens),
  SUM(gpu_seconds),
  SUM(prompt_tokens * p.in_price / 1000.0
      + completion_tokens * p.out_price / 1000.0) AS cost_usd
FROM usage_event e
JOIN model_price p ON p.model = e.model
WHERE e.finished_at >= date_trunc('hour', now()) - interval '2 hour'
GROUP BY tenant_id, date_trunc('hour', finished_at)
ON CONFLICT (tenant_id, hour) DO UPDATE
SET prompt_tokens = EXCLUDED.prompt_tokens,
    completion_tokens = EXCLUDED.completion_tokens,
    gpu_seconds = EXCLUDED.gpu_seconds,
    cost_usd = EXCLUDED.cost_usd;
```

汇总表要和网关账本对一次。网关账本记的是预留和结算，汇总表记的是真实 usage，两者本来就会有差。

差在 0.5% 以内算正常，超过就要查。常见原因是流式请求没有回传最终 usage，或者重试产生了重复记录。

```sql
SELECT
  COALESCE(g.tenant_id, u.tenant_id) AS tenant_id,
  COALESCE(g.hour, u.hour) AS hour,
  g.gateway_tokens,
  u.ledger_tokens,
  ROUND(ABS(g.gateway_tokens - u.ledger_tokens)::numeric
        / NULLIF(u.ledger_tokens, 0) * 100, 3) AS drift_pct
FROM gateway_hourly g
FULL OUTER JOIN usage_hourly u
  ON g.tenant_id = u.tenant_id AND g.hour = u.hour
WHERE ABS(g.gateway_tokens - u.ledger_tokens)::numeric
      / NULLIF(u.ledger_tokens, 0) > 0.005
ORDER BY drift_pct DESC
LIMIT 50;
```

这张对账表我建议每天跑一次，结果直接进值班群。漂移一旦扩大，往往意味着某条链路的 usage 丢了。

出账口径只有一个原则：**以服务端返回的 `usage` 为准**。本地 tokenizer 只用于准入预估，不能用于计费。

不同模型、不同版本的分词器都有差异。用本地数字出账，客户一对账就会发现问题。

## 九、六个高频踩坑与验收清单

这部分是我踩过的坑，按出现频率排序。

**第一，只做 RPM 不做 token 预算。** 请求数被限住了，但每个请求都能跑 8K 输出，成本照样失控。

**第二，用字符数除四估算中文 token。** 中文通常一个字接近一个 token，除以四会低估三倍以上，预留形同虚设。

**第三，先读后写扣减令牌。** 并发下必然超额放行，压测时看不出，灰度时一定爆。

**第四，限流只做在接入网关。** 内部服务直连模型地址，绕过配额，账本上出现“无主用量”。

**第五，429 不带 `Retry-After`。** 客户端只能盲目重试，配额恢复的瞬间形成二次洪峰。

**第六，用本地 tokenizer 出账。** 和真实计费差几个百分点，月底对账时没人能解释清楚。

验收时别只看单点。一个人手动压测很容易通过，真正的问题是多个租户同时打满，这时候公平性和隔离性才暴露出来。

这六条里，前三条是设计问题，后三条是工程细节。设计错了，后面怎么补都别扭。

最后是一张可以直接拿去验收的清单。

| 检查项 | 通过标准 |
|---|---|
| 多维度配额 | RPM、TPM、并发、月度预算四项同时生效 |
| 原子扣减 | 200 并发压测下超额放行次数为 0 |
| 预留与结算 | 请求结束后预留记录在 30 秒内释放 |
| 公平性 | 单租户灌流量时，其他租户 P99 涨幅 < 20% |
| 限流响应 | 429 必带 `Retry-After` 与 `request_id` |
| 幂等 | 同一 `Idempotency-Key` 重试只计费一次 |
| 对账 | 网关账本与用量表日漂移 < 0.5% |

写到这里，配额系统的轮廓应该清楚了。它不是一个限流中间件，而是一条从鉴权到结算的完整链路。

真正决定成败的，往往不是令牌桶写得多漂亮，而是你有没有想清楚：这个租户在资源紧张时，应该被牺牲到什么程度。

把这个问题回答清楚，剩下的都是工程细节。
