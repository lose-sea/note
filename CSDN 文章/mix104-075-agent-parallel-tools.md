# Agent 多工具并发调度实战：只读并行与写操作串行锁

> 凌晨两点，一个售后 Agent 在同一轮里并发调用了「改地址」和「重算运费」，结果锁死旧运费却把货发到了新地址。
> 紧急改成全串行后，高峰期首响 P99 又从 2.8 秒飙到 14.6 秒。这篇文章拆解我们落地的「只读并行 + 写操作资源级串行锁」调度方案、代码与压测数据。

## 一、为什么多工具并发经常搞挂线上

大模型原生支持单轮输出多个 `tool_call`，看起来天然适合 `asyncio.gather` 一把梭。

但真实业务里的工具并非无状态纯函数，混杂着查库、调外部 API、改单、扣库存和发通知等截然不同的语义。

不加区分地全量并发，或者一刀切地全量串行，都会在生产环境里狠狠撞墙。

### 1.1 一次并发写覆盖的线上事故

去年 Q4 大促前，我们把售后 Agent 升级到了多工具并发版本，调度逻辑很简单：收到模型返回的工具列表后，直接丢进 `asyncio.gather` 同时发出去。

压测时用的大多是「查订单 + 查物流 + 查退货政策」这类纯查询组合，平均耗时从 1.9 秒压到了 0.65 秒，大家都很满意。

上线第三天，一位用户说「我刚搬家，顺便帮我改下地址再把优惠券退了吧」。模型在一轮里吐出四个调用：

1. `get_order_detail(order_id="OD9821")`
2. `update_order_address(order_id="OD9821", addr_id="A204")`
3. `recalc_shipping_fee(order_id="OD9821")`
4. `issue_compensation_coupon(order_id="OD9821", amount=20)`

事故就出在 2 号和 3 号同时打到了订单服务。`recalc_shipping_fee` 读到了旧地址算出了 8 元运费并写回，紧接着 2 号才把地址改成偏远地区，实际运费应为 22 元。

更隐蔽的问题是，模型在后续总结时引用了 1 号读到的旧快照，回复用户「已为您修改成功，运费不变」。最终这批异常工单影响了 37 笔订单，赔付和改派花了小一万块。

```text
[无锁全并行 - order_id=OD9821]
t=0ms  get_order_detail    读旧地址 A101
t=2ms  recalc_shipping_fee 读旧地址 A101 (算出8元)
t=4ms  update_order_addr   写入新地址 A204
t=85ms recalc_shipping_fee 写回运费 8元 (错!应为22元)

[读写锁+资源键 - key=order:OD9821]
t=0ms   [R] get_order_detail    并行读 A101
t=62ms  [W] update_order_addr   独占改写 A204
t=140ms [W] recalc_shipping_fee 串行读 A204 算 22元
```

### 1.2 串行等待拖垮交互的另一端

事故复盘后，最省事的补丁是加一个全局串行循环：遍历 `tool_calls`，一个 `await` 完再跑下一个。

一致性确实保住了，但用户体验断崖式下跌。一个常见的「查账单 + 查轨迹 + 查会员等级 + 查工单记录」查询组合，每个接口 350 毫秒到 600 毫秒。

串行叠加后，光是工具层就耗掉 2.1 秒，再加上前后两轮模型推理，P95 直接破了 10 秒。

很多业务人员开始吐槽「新 AI 还不如我自己点四个 tab 快」。这逼着我们必须做精细化调度：该快的让它并发飞，该稳的让它排队锁死。

## 二、工具读写属性分级与依赖图建模

做并发调度前，先把所有工具的副作用边界摸清楚，再谈写锁。

### 2.1 三级读写语义与副作用边界

我们把全平台 68 个工具收敛成三级，而不是简单的读/写二分，因为幂等写与非幂等写的重试和审计边界截然不同。

| 语义等级 | 标记值 | 典型工具示例 | 同资源并发策略 | 失败自动重试 | 审计要求 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 只读查询 | `read` | 查订单、查库存、检索知识库 | 允许共享并行 | 允许（最多 2 次） | 轻量日志 |
| 幂等写入 | `write_idempotent` | 设置标签、按幂等键更新地址 | 独占写锁串行 | 允许（必带幂等键） | 完整入参+响应 |
| 非幂等写入 | `write_unsafe` | 扣款、发券、发短信、创建工单 | 独占写锁串行 | 禁止盲重试（转查单） | 强制审批/对账 |

这里有个容易踩坑的边界：某些表面叫 `get_` 的工具其实带副作用。例如我们的 `get_export_report` 会先在数据库插一条异步导出任务，再返回任务 ID。

这类工具必须按 `write_idempotent` 标记，否则并发重试会在库里堆出一堆重复报表任务。

### 2.2 资源键粒度的正确切分方法

确定了读写属性，下一步是决定「锁谁」。锁太粗退化成串行，锁太细防不住数据竞争。

我们对比了四种切分粒度，并拿一周的真实工具调用日志跑了冲突率回放。

| 锁粒度方案 | 锁键示例 | 并发度提升 | 冲突漏判风险 | 实现复杂度 | 适用场景 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 全局单锁 | `global:agent` | 1.0x（无） | 极低 | 极低 | 仅限紧急止血开关 |
| 会话级锁 | `session:s_881` | 1.2x | 低（跨会话仍撞） | 低 | 单用户多标签页防抖 |
| 工具名锁 | `tool:update_addr` | 1.8x | 高（跨工具写同表） | 低 | 仅限无交叉依赖工具 |
| 资源实例锁 | `order:OD9821` | 3.6x | 极低 | 中 | 生产主推方案 |

举个具体例子：前面事故里的 `update_order_address` 和 `recalc_shipping_fee` 工具名完全不同，但如果它们都声明作用于 `order:{order_id}`，调度器就能自动把它们串到同一把资源锁下。

与此同时，用户 A 的 `order:OD9821` 和用户 B 的 `order:OD9905` 锁键不同，彼此完全并行，吞吐量一点不浪费。

### 2.3 基于工具声明的静态依赖图

光靠锁有时还不够，我们还需要保留模型给出的显式顺序和隐式因果。

做法是在工具注册 YAML 里声明三组元信息：`mode`、`resource_keys`（支持参数模板渲染）和 `depends_on_modes`。

```yaml
# tools_manifest.yaml
tools:
  - name: get_order_detail
    mode: read
    resource_keys: ["order:{order_id}"]
    timeout_ms: 800
    max_retries: 2
  - name: update_order_address
    mode: write_idempotent
    resource_keys: ["order:{order_id}"]
    idempotency_key: "{turn_id}:{order_id}:addr"
    timeout_ms: 2000
  - name: recalc_shipping_fee
    mode: write_idempotent
    resource_keys: ["order:{order_id}", "freight:{order_id}"]
    after_tools: ["update_order_address"]
    timeout_ms: 2500
```

如果一个工具涉及多把锁（比如 `recalc_shipping_fee` 同时需要 `order:OD9821` 和 `freight:OD9821`），调度器加锁前**必须按字典序排序**再逐个获取，从根源上掐死 AB-BA 死锁。

还要给未知工具设默认兜底策略：任何漏配元信息的工具，一律默认归类为 `write_unsafe` 并挂到 `session:{session_id}` 锁上。宁可慢一点，绝不漏放并发写。

## 三、只读并行与写串行的调度器架构

我们没有上复杂的 DAG 动态引擎，而是用「拓扑分层 + 资源读写锁 + 局部限流」覆盖 98% 的多工具组合，核心代码不到 400 行。

```mermaid
flowchart TD
    A["LLM 返回 tool_calls"] --> B["渲染 resource_keys"]
    B --> C{"有 after_tools?"}
    C -- "是" --> D["拓扑分层 Batch"]
    C -- "否" --> E["按读写与资源键归组"]
    D --> E
    E --> F["读任务并行申请读锁 R"]
    E --> G["写任务排序申请写锁 W"]
    F --> H["信号量限流与超时执行"]
    G --> H
    H --> I{"写失败?"}
    I -- "是" --> J["跳过同资源后续写"]
    I -- "否" --> K["释放锁收集结果"]
    J --> K
    K --> L["按原 ID 顺序回填 LLM"]
```

### 3.1 分阶段派发与锁等待队列

整个调度流程按下面四步走：

1. **规范化降级**：匹配元信息并渲染 `resource_keys`，未知工具降级为 `write_unsafe`。
2. **局部拓扑分层**：只处理同批内的 `after_tools` 边；成环则退回串行。
3. **读写并发派发**：同层 `read` 直接并行，写任务按原序与资源键字典序排队。
4. **有序回填**：按原始 `tool_call_id` 顺序拼回 `ToolMessage`，避免乱序干扰模型。

不要把写操作的结果缓存透传给同批已开跑的只读操作，写后读应放下一层或下一轮。

### 3.2 读写公平性与防饥饿机制

普通的共享读锁有个经典毛病：读优先模式下，如果高并发只读流量不断涌入，读计数永远归不了零，排队中的写操作就会被活活饿死。

反过来，如果极端写优先，一条慢写请求堵在前面，后面几十个只读请求全卡成一条直线。

我们最终采用了「带排队屏障的写公平锁（Fair RWLock）」：

- 当有写请求进入等待队列时，后续**新来**的读请求不能插队，必须排在该写请求后面。
- 写请求一旦释放，优先把队头之后紧邻的一批读请求一起放行，避免连续写请求把读请求长期压死。
- 单次写锁持有上限严格绑定工具超时（默认 `3000ms`），绝不让业务重试或模型推理出现在持锁区间内。

### 3.3 并发度信号量与上游背压

光有读写锁还不够。如果一个 Agent 突发同时派发 12 个不同 `order_id` 的 `get_order_detail`，读写锁会全部放行，瞬间把下游订单库打成雪崩。

我们用三层信号量保护下游：单轮上限 `6` 个并发、单工具单独配置（如财务接口 `3`、知识库 `16`）、单 Worker 全局上限 `64`。

## 四、进程内与分布式读写锁代码落地

理论讲完，直接上我们在生产跑稳的三段核心代码：进程内公平读写锁、调度器派发主循环，以及跨 Pod 场景下的 Redis Lua 读写锁。

单副本部署只用前两段就够；一旦服务水平扩容到多个容器副本，或者同一个用户在两个设备同时点进会话，第三段分布式锁就是必选项。

### 4.1 异步协程读写锁的最小实现

Python 的 `asyncio` 没自带公平读写锁，我们用 `asyncio.Condition` 写了一个不到 45 行的实现，重点是 `waiting_writers` 计数器防止写饥饿。

```python
from asyncio import Condition
from contextlib import asynccontextmanager as acm

class FairRWLock:
  def __init__(self):
    self.c, self.r, self.w, self.ww = Condition(), 0, False, 0

  @acm
  async def read_lock(self):
    async with self.c:
      await self.c.wait_for(lambda: not (self.w or self.ww))
      self.r += 1
    try: yield
    finally:
      async with self.c:
        self.r -= 1
        if not self.r: self.c.notify_all()

  @acm
  async def write_lock(self):
    async with self.c:
      self.ww += 1
      try: await self.c.wait_for(lambda: not (self.w or self.r))
      finally: self.ww -= 1
      self.w = True
    try: yield
    finally:
      async with self.c: self.w = False; self.c.notify_all()
```

这段代码的关键是 `finally` 分支：无论正常退出还是被 `CancelledError` 取消，计数都会归还并唤醒等待者。单资源键等待协程通常只有 2～10 个，`notify_all()` 的惊群开销极小。

### 4.2 跨副本资源的锁租约与续期

线上多副本部署时，进程内锁管不住另一台机器上的请求。我们用 Redis 实现带租约的轻量锁，加锁与释放都放进 Lua 脚本保证原子性。

```lua
-- KEYS[1]: rwlock:{res}  ARGV: op, token, ttl_ms
local r, w, ww = KEYS[1]..":r", KEYS[1]..":w", KEYS[1]..":ww"
local op, tok, ttl = ARGV[1], ARGV[2], tonumber(ARGV[3])
if op == "r_acq" then
  if redis.call("EXISTS", w)==1 or tonumber(redis.call("GET", ww) or "0")>0 then return 0 end
  redis.call("SADD", r, tok); redis.call("PEXPIRE", r, ttl); return 1
elseif op == "w_acq" then
  if redis.call("EXISTS", w)==1 or redis.call("SCARD", r)>0 then return 0 end
  redis.call("SET", w, tok, "PX", ttl); return 1
elseif op == "w_rel" then
  if redis.call("GET", w)==tok then return redis.call("DEL", w) end
  return 0
end
return redis.call("SREM", r, tok)
```

生产中还必须处理一个边缘情况：**如果某个读锁客户端挂死，整个 `rset` 的 TTL 可能会被其他健康读客户端不断续期**。

稳妥的做法是把读锁改成带独立过期时间戳的 `ZSET`（member 是 token，score 是过期毫秒时间戳），每次判定前顺手 `ZREMRANGEBYSCORE` 清掉过期成员。

### 4.3 调度器批次执行与部分失败

调度器主流程负责把「多键排序加锁」「并发限流」「超时控制」和「同资源写失败熔断」串起来。

```python
async def run_one(call, meta, lock_mgr, sem, failed: set[str]):
    keys = sorted(set(render_keys(meta.resource_keys, call.args)))
    if meta.mode != "read" and any(k in failed for k in keys):
        return {"id": call.id, "status": "skipped_after_write_error"}
    async with sem, lock_mgr.acquire(keys, write=(meta.mode != "read")):
        try:
            coro = invoke_tool(call.name, call.args, meta)
            data = await asyncio.wait_for(coro, meta.timeout_ms / 1000)
            return {"id": call.id, "status": "ok", "data": data}
        except Exception as exc:
            if meta.mode != "read": failed.update(keys)
            return {"id": call.id, "status": "error", "error": str(exc)}
```

注意这里的 `failed_keys` 机制：当同批次针对 `order:OD9821` 的某个写工具报错后，后续排队等待同一资源键的写工具会立刻快速失败返回 `skipped_after_write_error`，而不是硬着头皮在脏状态上继续写。

同时它不误伤其他资源的工具，比如另一个只读查询 `order:OD9905` 照常成功。

## 五、幂等键设计与补偿事务回滚策略

读写锁解决的是「同一时刻不打架」，但网络超时、进程重启和模型重试仍然会让同一个写操作发来两次。

要真正守住数据一致性，必须把「并发锁 + 幂等键 + 补偿动作」组成铁三角。

### 5.1 写工具幂等键的生成规范

我们踩过一个很蠢的坑：早期拿 `uuid4()` 当幂等键，每次重试生成新 UUID，等于没做幂等。

后来把幂等键统一收口在调度器层生成，格式固定为：

`{session_id}:{turn_id}:{tool_name}:{canonical_args_sha256_12}`

这样同一个轮次里，因为网络超时触发的 retry 会命中完全相同的幂等键；而用户在**下一轮对话**明确说「再帮我补发一张 20 元券」时，`turn_id` 变了，就会正常放行。

数据库里配合一张轻量的工具执行幂等表，直接用唯一索引兜底：

```sql
CREATE TABLE agent_tool_idem (
    idempotency_key VARCHAR(128) PRIMARY KEY,
    tool_name       VARCHAR(64)  NOT NULL,
    status          VARCHAR(16)  NOT NULL,
    result_json     TEXT,
    expires_at      TIMESTAMPTZ  NOT NULL
);
CREATE INDEX idx_tool_idem_exp ON agent_tool_idem (expires_at);
```

执行前先 `INSERT ... ON CONFLICT DO NOTHING`：插入成功即获执行权；冲突且状态为 `ok` 直接复用 `result_json`；状态为 `pending` 返回处理中提示。

### 5.2 写后读一致性与缓存失效

读写锁释放后，另一个常见坑出现在底层数据库主从延迟上。

假设第 1 层 `update_order_address` 刚写完主库并释放了写锁，第 2 层的 `recalc_shipping_fee` 紧接着跑去查从库，有 5% 的概率还是读到旧地址（复制延迟通常在 50～300 毫秒）。

解决思路很朴素，不需要大动干戈：

- 调度器在 `context` 里维护一个 `dirty_resources` 集合，凡是本轮写成功过的 `resource_key` 都记进去。
- 后续任何工具如果命中了 `dirty_resources`，调用参数里自动注入 `read_from_primary: true` 标记，引导下游服务走主库或绕过本地读缓存。
- 对无法改下游代码的外部 SaaS 接口，在写后读之间插入一个可配置的短退避（例如 `150ms`），或者干脆把写接口返回的新状态直接塞进结果摘要供模型使用。

### 5.3 部分写入失败的补偿动作

当一个批次包含「改地址 → 重算运费 → 发通知」三个写操作，前两个成功了、第三个失败了怎么办？

不要幻想在 Agent 调度器里搞分布式 2PC 两阶段提交——外部接口根本不配合，锁持仓时间还会暴增十倍。

我们的做法是分级处理：

- **可逆前置补偿**：给可逆写声明 `compensate_tool`，仅用于明确业务失败；网络超时严禁自动回滚。
- **状态原样透传**：把 `ok`/`error`/`skipped` 喂回 LLM，严禁笼统回复全部成功。
- **异步对账**：`write_unsafe` 超时直接投递对账队列后台查单。

## 六、超时取消重试与熔断联动控制

并发调度放大了吞吐，也同时放大了慢请求和局部故障的杀伤面。没有超时与熔断护栏的并发池，分分钟能把上游服务拖死。

### 6.1 分级超时与取消传播语义

给所有工具设同一个 30 秒超时，是线上最容易触发雪崩的懒政。

我们把超时拆成三层嵌套关系：`单次尝试超时 < 单工具总预算 < 整轮工具调度总预算`。

例如：读工具单次 `800ms`、总预算 `1800ms`；写工具单次 `2000ms`、总预算 `2500ms`；整轮调度硬上限 `6000ms`。

还有一点极其重要：一旦触发了 `asyncio.wait_for` 超时，外层协程虽然抛了 `TimeoutError`，但必须确保底层 HTTP 客户端真正中断了连接，而不是继续在后台跑完写入。

### 6.2 只读与写工具的重试边界

只读工具可以放心做带抖动（Jitter）的指数退避重试，例如 `100ms → 250ms`，最多重试 2 次。

而写工具只有同时满足三个条件才允许自动重试：

- 标记为 `write_idempotent`；
- 已生成稳定的 `idempotency_key` 且下游服务实测校验了幂等；
- 错误类型属于明确未抵达业务层的连接失败（如 `ConnectTimeout`、`503`），而不是 `ReadTimeout`（读超时代表对方可能已经落库）。

如果是 `write_unsafe` 遭遇 `ReadTimeout`，直接判定为 `unknown_state`，终止重试并引导走查单工具确认状态。

### 6.3 面向工具域的隔离与熔断

当「物流查询接口」突然抖动到 5 秒超时时，千万别让它占光全局 64 个并发槽位，把健康的「查订单」「查退款」也一起拖死。

最简单的物理隔离就是按**下游服务域**拆分信号量，再配合轻量滑窗熔断器：

- 最近 20 次调用中错误率 ≥ `50%`，或连续超时 `5` 次，该工具域直接打开熔断 `15` 秒。
- 熔断期间调度器不再发网络请求，秒回 `circuit_open` 结构化错误，模型通常会优雅提示用户「物流查询暂时繁忙，已先为您展示订单状态」。
- 15 秒后放行 1 个半开探测请求，成功则恢复，失败继续熔断。

## 七、压测对比与观测指标体系搭建

架构改完不能靠感觉汇报，必须拿回放流量和真实压测说话。下面这套数据是我们用线上脱敏的 2,000 条多工具对话（平均每轮 3.4 个工具调用，读写比约 7:3）压出来的结果。

### 7.1 四种调度模式的基准压测

测试环境为 2 个 Worker Pod（每 Pod 4C8G），下游模拟接口延迟：读 220～480ms、写 350～700ms，另注入 1% 随机读超时。

| 调度模式 | 平均耗时 | P95 耗时 | P99 耗时 | 吞吐 (轮/秒) | 写覆盖异常数 | 上游 5xx 比率 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 全串行执行 | 1,840 ms | 3,420 ms | 4,680 ms | 18.4 | 0 | 0.2% |
| 无锁全并行 | 610 ms | 1,190 ms | 1,750 ms | 52.1 | **19 次** | 4.8% |
| 工具名粗锁 | 1,290 ms | 2,580 ms | 3,510 ms | 27.3 | 4 次 | 1.1% |
| 读写锁+资源键 | **760 ms** | **1,430 ms** | **2,090 ms** | **43.6** | **0** | **0.4%** |

数据非常直观：「读写锁 + 资源键」把平均耗时压到全串行的 41%，吞吐提升 2.37 倍，同时把无锁并行里那 19 次致命的写覆盖异常清零。

比无锁并行多出来的那 150ms，恰恰是保护资金和订单状态该花的保险费。

### 7.2 锁竞争与尾部延迟的定位

上线后如果出现 P99 突然抬头，千万别只盯着工具本身耗时看，很多时候是**等锁时间**吃掉了预算。

我们在每个工具结束时打一条结构化 JSON 日志，把 `queue_ms`、`lock_wait_ms`、`exec_ms` 拆得明明白白。

```json
{
  "ts": "2026-12-20T14:22:18Z",
  "trace_id": "tr_91a8f0c3",
  "tool": "recalc_shipping_fee",
  "mode": "write_idempotent",
  "resource_keys": ["order:OD9821"],
  "queue_ms": 4,
  "lock_wait_ms": 182,
  "exec_ms": 346,
  "status": "ok",
  "idem_hit": false
}
```

排查线上抖动时，用下面这几条命令十秒钟就能定位瓶颈到底在锁等待、信号量排队，还是下游接口变慢。

```bash
# 按工具统计 P95 锁等待耗时
jq -r '[.tool, .lock_wait_ms] | @tsv' logs/tool_sched.jsonl | sort -k1,1 -k2,2n \
  | awk '{a[$1]=a[$1]" "$2; n[$1]++} END{for(t in n){split(a[t],v," "); print t, v[int(n[t]*0.95)]"ms"}}'

# 筛出锁等待 > 500ms 的异常热键
jq -c 'select(.lock_wait_ms > 500) | {tool, resource_keys, lock_wait_ms}' logs/tool_sched.jsonl | head -n 20
```

### 7.3 关键指标告警阈值与排障

日常大盘重点盯这五个指标就够，不需要铺一屏幕没用的图表：

- **锁等待 P95 < 300ms**：飙高多半是热点大单或锁粒度过粗。
- **排队 P95 < 200ms**：飙高说明槽位偏小或下游域拖慢共享池。
- **写跳过率 < 1%**：陡升说明核心写服务抖动。
- **幂等命中率 0.2%～1.5%**：超过 5% 警惕重试风暴。
- **`unknown_state` = 0**：单条即告警并触发对账。

## 八、六个高频坑与上线前检查清单

最后把我们过去半年在并发调度上真金白银踩出来的坑浓缩成两张表，新项目接入前逐项勾一遍，基本能避开 90% 的深夜报警。

### 8.1 生产踩出来的六个高频坑

| 序号 | 坑点表现 | 真实根因 | 根治方案 |
| :--- | :--- | :--- | :--- |
| 1 | 偶发死锁整批卡死 | 多资源工具按随机顺序逐把加写锁，触发 AB-BA 互等 | 加锁前统一 `sorted(set(keys))`，并配全局拿锁超时 |
| 2 | 写请求长期饿死超时 | 读优先锁下高频查询不断续接，读计数无法归零 | 改用带 `waiting_writers` 屏障的公平读写锁 |
| 3 | 看似读工具却产生脏数据 | 类似 `get_export_report` 内部实际写入了异步任务表 | 人工审计所有工具副作用，未知工具默认降级 `write_unsafe` |
| 4 | 重试反而扣了两次款 | 幂等键误用随机 UUID，或对 `ReadTimeout` 盲目重试 | 按 `session:turn:tool:args_hash` 生成稳定键，读超时转查单 |
| 5 | 写后紧接读拿到旧值 | 主从数据库存在 50～300ms 复制延迟 | 维护 `dirty_resources`，命中后自动切主库读或绕过缓存 |
| 6 | 单个慢接口拖垮全局 | 所有工具共用同一把并发池且没有熔断隔离 | 按下游服务域拆分信号量，并开启滑窗错误率熔断 |

### 8.2 并发调度上线前检查清单

| 维度 | 检查项 | 验收标准 | 状态 |
| :--- | :--- | :--- | :--- |
| 元信息 | 全量工具已声明 `mode` 与 `resource_keys` | 零漏配；默认兜底已设为 `write_unsafe` | [ ] |
| 锁安全 | 多资源加锁严格按字典序排序 | 单测覆盖逆序并发加锁无死锁 | [ ] |
| 公平性 | 读写锁具备防写饥饿与超时释放 | 模拟持续读压测下写等待 P99 < 1s | [ ] |
| 幂等性 | 写工具接入稳定幂等键与数据库唯一索引 | 并发重放 10 次同一请求只落库 1 条 | [ ] |
| 容错 | 超时、取消、部分失败与补偿路径已演练 | 注入 `ReadTimeout` 不触发二次扣款 | [ ] |
| 隔离 | 分级超时与服务域信号量已配置 | 单下游挂死时其余健康工具 P95 波动 < 15% | [ ] |
| 回填 | LLM `ToolMessage` 按原始调用顺序返回 | 乱序完成场景下 ID 与内容一一对应 | [ ] |
| 观测 | 锁等待、排队、跳过率、未知态告警已通 | 压测日志可完整拆分 `queue/lock/exec` 三段 | [ ] |

建议新项目第一天先把工具读写等级标对、资源键切细、默认降级锁加上，跑一周摸清冲突热键后再放开只读并发。
