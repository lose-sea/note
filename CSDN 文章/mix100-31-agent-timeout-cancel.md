# Agent 任务超时与取消传播实战：从前端断连到工具调用的全链路治理

> 用户关掉页面，只代表他不再看结果；如果你的 Agent 还在后台查库、调模型、跑工具，账单和副作用就仍在继续。真正可靠的超时治理，不是给入口包一层 `wait_for`，而是把取消信号从连接、任务树、工具循环一路传到上游 HTTP 请求，并在断点处留下可恢复的状态。

## 一、为什么朴素超时并不够用

### 1.1 朴素超时为何失控

很多 Agent 服务的第一版超时代码都很相似：在 FastAPI 路由里 `await asyncio.wait_for(run_agent(...), timeout=60)`，超时后给前端返回一个“请求已取消”。从调用方视角看，这似乎已经结束了；但在服务端，`run_agent` 内部往往已经用 `asyncio.create_task` 拉起了规划器、检索器、代码执行器、LLM 流式读取器等多个子任务。`wait_for` 只会取消它直接等待的那个顶层协程，不会自动遍历并取消整棵任务树。

更麻烦的是，取消只会在协程下一次遇到 `await` 时投递。如果某个工具正在 `asyncio.to_thread` 里解析 Excel、在同步 SDK 里等待 socket，或者第三方库自己持有后台任务，顶层任务的取消无法穿透这些边界。于是出现一种极具欺骗性的现象：接口已经返回，日志也没有报错，但上游模型的 SSE 流还在计费，数据库查询还在占用连接池，工具沙箱里的循环还在继续写临时文件。

Agent 场景把这个问题放大了。普通 Web 请求多半是一次数据库查询加一次模板渲染，资源边界清晰；Agent 请求则由多轮推理和多次工具调用组成，每一步都可能产生新的子任务、新的网络请求和新的外部副作用。入口超时只切断了用户与结果之间的线，却没有切断服务端与资源之间的线。

生产事故通常不是单一故障，而是几个小漏洞叠加：顶层任务取消了，子任务没取消；子任务取消了，HTTP 响应没关闭；响应关闭了，数据库事务还开着。每一个漏洞单独看都能解释为“偶发”，组合起来却会让系统在高峰期持续失血。要把这条链路管住，必须先把“用户侧的结束”和“系统侧的结束”区分成两个状态，并为后者建立明确的完成条件。

### 1.2 三类隐形孤儿任务

第一类孤儿来自未被纳入管理的 `create_task`。工具并行执行时，常见写法是把多个 coroutine 丢进 `create_task`，然后用 `asyncio.gather` 等结果。若其中某个分支提前返回或异常，`gather` 的默认行为并不保证其他分支立刻停止；一旦这些任务没有注册到根任务的清理列表里，它们就会在后台继续运行。

第二类孤儿来自线程池与同步库。`asyncio.to_thread`、`run_in_executor` 或者旧版数据库驱动都会把工作交给线程，线程一旦启动，Python 事件循环无法强制终止它。你只能设置协作标志、缩短底层 socket 超时，或者选用真正支持取消的异步客户端。把阻塞调用包一层 `async def` 并不会让它变得可取消。

第三类孤儿来自第三方 SDK。不少 LLM SDK 内部维护连接池、重试器和流式读取任务，外层取消如果没有触发 `response.aclose()` 或客户端请求级取消，provider 端会继续生成 token，直到达到模型自身的最大长度。对于按 token 计费的系统，这是最昂贵的泄漏：用户早已离开，账单却还在增长。

这三类孤儿还共享一个共同特征：它们都不会主动向入口报错。任务 alive、连接 established、线程 running，在监控面板上可能只是“负载略高”，直到队列耗尽或账单异常才被发现。因此超时治理必须自带反向验证：发出取消之后，任务表、连接池、线程池、临时目录都应该回到基线，否则这次取消只能算“接口返回成功”，不能算“资源已释放”。

因此，超时设计的第一原则是：取消必须是一棵树的操作，而不是一个协程的操作。每个被创建的任务、每个被打开的响应、每个被持有的连接，都要有明确的拥有者和清理路径。

## 二、取消链路从断连走到上游

### 2.1 全链路怎样断开

一条完整的取消链路至少包含五个环节：浏览器关闭或网络中断、ASGI 层收到 disconnect 消息、服务端根 Agent 任务被取消、所有子工具收到同一个取消信号、上游 LLM HTTP 请求被关闭。任何一环缺失，后面都会变成孤儿资源。下面的链路图给出实际控制流，注意“前端断开”和“服务端超时”最终应汇聚到同一个取消入口。

```text
客户端断连 / 超时
  ↓
ASGI receive() 收到 disconnect
  ↓
根 Agent 任务 cancel()
  ├─ 规划任务取消
  ├─ 检索任务取消 → cancel_event.set()
  ├─ 工具任务取消 → 保存 cursor
  └─ 模型流取消 → response.aclose()
                    ↓
             上游 LLM 断开
```

图中最关键的是 `cancel_event`。任务取消负责打断 `await`，事件负责让不支持 `CancelledError` 的循环、线程和同步库也能观察到“该停了”。两者不是重复设计，而是覆盖不同执行模型：事件循环需要异常投递，阻塞代码需要轮询标志。

### 2.2 断连检测落到哪里

在 ASGI 里，客户端断开通常不会自动变成 Python 异常。FastAPI/Starlette 的 `StreamingResponse` 会持续调用 `receive()`，当收到 `http.disconnect` 时可以结束生成器；但如果你的 Agent 逻辑在生成器之外运行，就必须单独起一个守护任务监听断连消息，并在断开时调用根任务的 `cancel()`。

这里有一个容易混淆的点：请求对象上的 `is_disconnected()` 是轮询式接口，适合在长循环的检查点调用；而监听 `receive()` 的消息是事件式接口，适合第一时间打断等待。生产系统通常两者都用：事件式监听负责快速取消，轮询式检查负责兜底，避免守护任务本身异常后失去断连感知。

还要区分两类取消原因。用户主动断开应当停止一切生成和外部副作用；服务端全局超时则可能需要返回一段“已超时并保存进度”的提示，并且把断点写入存储。取消原因应写入同一个运行上下文，供清理逻辑判断：是静默退出，还是发出可恢复提示，是否允许提交部分结果。

断连监听本身也要有生命周期管理。它是守护任务，不应因为一次业务异常而退出；退出时必须从根任务的子任务表里移除；如果它先于业务任务结束，应该记录异常并触发兜底超时。把监听逻辑写成一次性函数而不维护引用，是断连取消失效的常见原因。

## 三、协作取消与强制取消边界

### 3.1 取消异常的语义

从 Python 3.8 开始，`asyncio.CancelledError` 继承自 `BaseException`，而不是 `Exception`。这意味着 `except Exception` 不会捕获它，这是好事：取消不会被普通错误处理逻辑误吞。但如果你写了裸 `except:`，或者在 finally 里再次抛出新的异常，就可能覆盖取消状态，让任务看起来“正常结束”。

取消不是立刻杀掉协程，而是在协程下一次进入事件循环时投递。一个纯 CPU 循环如果没有 `await`，即使外部调用了 `cancel()`，它也会一直跑到结束。正确的协作取消要求每个长循环都有检查点：检查 `cancel_event`、检查剩余时间、必要时 `await asyncio.sleep(0)` 让出控制权。

`finally` 在取消时仍会执行，这是做清理的最佳位置。它应当尽量短、可重入，并给自己留出独立的小预算。Python 3.11 之后可以通过 `asyncio.current_task().cancelling()` 观察取消请求次数，从而避免在清理阶段反复响应同一轮取消。

### 3.2 shield的正确用法

`asyncio.shield` 常见误解是“被 shield 的任务不可取消”。更准确的说法是：shield 保护内部任务不被调用方的取消直接传播，但调用方自身仍会收到 `CancelledError`。如果你在 `wait_for` 里 shield 了一个数据库提交，外层超时后函数抛异常，而内部提交还在跑；这时必须显式保存内部 task 引用，并在清理阶段等待或取消它，否则仍然泄漏。

shield 适合保护“已经开始且必须完成或必须明确终止”的短动作，例如写一条 checkpoint、关闭一个 HTTP 响应、释放一个信号量。它不适合包裹整段 Agent 推理，因为那等于主动切断取消传播链。判断标准可以非常具体：被保护动作是否能在几十毫秒内结束、是否有独立超时、是否会再次创建子任务；只要有一项不满足，就不要用 shield。

另一个坑是重复取消。根任务被取消后，清理逻辑如果用户再次刷新页面可能触发第二次取消。幂等清理需要用标志位保证 `close()` 只执行一次，同时容忍重复调用。清理失败不应抛出比取消本身更响亮的异常，否则真正原因会被掩盖。

## 四、超时预算分层分配方法

### 4.1 三级预算怎么分配

不要把超时理解成一个孤立数字，它是一棵预算树。根节点是全局请求预算，例如 60 秒；中间是每一步的预算，例如规划 5 秒、检索 10 秒、工具 15 秒；叶子是单次模型请求或工具调用的预算，例如 LLM 流 25 秒、搜索 API 6 秒。子任务的真实超时永远取“自己配置的上限”和“父级剩余时间”的较小值。

这样做的原因是 Agent 的步数不确定。如果每一步都用固定 20 秒，五步叠加就是 100 秒，早已超过用户可接受的总时长。更合理的是在入口把绝对截止时间算出来，每层调用前重新计算剩余时间：剩余不足时直接跳过非关键步骤，把时间留给最终回答或 checkpoint 写入。

还要预留清理预算。假设全局 60 秒，模型流在第 58 秒才失败，留给你写 checkpoint 的时间只有 2 秒。建议把“业务截止时间”和“硬截止时间”分开：业务截止用于停止推理，硬截止用于触发强制收尾。两者之间留出 2 到 5 秒，清理动作使用这段缓冲，而不是和业务步骤抢资源。

### 4.2 截止时间如何传递

截止时间应作为绝对值传递，通常用 `time.monotonic()` 计算，避免系统时钟调整带来的误差。可以用 `contextvars.ContextVar` 存当前运行的 deadline，子任务通过 `asyncio.create_task` 创建时会自动复制上下文；但为了可读性和可测试性，仍然建议在关键函数签名里显式传入 `deadline` 或运行上下文对象。

不要信任客户端传来的超时头。前端可以说“我最多等 30 秒”，但服务端必须根据套餐、队列压力和全局配置重新计算自己的截止时间。客户端的值最多作为提示，不能成为服务端资源分配的唯一依据。

对上游 HTTP 调用，应把剩余时间转换成连接超时和读取超时。连接超时可以固定在 1 到 3 秒，读取超时则使用剩余预算。重试逻辑要复用同一个绝对 deadline，而不是每次重试重新创建完整 timeout；否则三次重试就能把 10 秒预算放大成 30 秒。

预算分配还应体现优先级。最终回答、checkpoint 写入和响应关闭属于必须预算；候选重排、二次检索、花哨的解释生成属于可裁剪预算。当剩余时间低于阈值时，系统应主动从完整模式降级到兜底模式，而不是让所有步骤一起挤在最后几秒。把降级条件写成明确的毫秒数，比依赖开发者临场判断可靠得多。

## 五、长循环工具的取消检查点

### 5.1 循环里的检查点

工具层面的取消往往比 Agent 层面更粗糙。检索工具可能遍历几千个文档，代码执行工具可能逐行处理日志，批处理工具可能分片调用外部 API。这些循环里如果没有检查点，任务取消只能等到整个工具返回才生效，用户等待感并不会真正改善。

一个实用检查点包含三件事：检查取消事件、检查剩余时间、保存当前游标。取消事件用于响应主动断开；剩余时间用于响应预算耗尽；游标用于下次恢复时跳过已完成部分。检查频率要平衡：每次迭代都写磁盘会拖慢工具，每隔 N 次或每处理一批写一次更合适。

对于纯计算循环，可以在检查点后 `await asyncio.sleep(0)`，让事件循环有机会投递取消。对于同步函数，只能把 `cancel_event` 传进去，让它在内部轮询。务必让同步函数在观察到事件后尽快返回，而不是继续处理完整批次。

```python
async def scan_files(paths, ctx, store):
    done = []
    for i, path in enumerate(paths):
        if ctx.cancel_event.is_set():
            await store.save_partial({"cursor": i, "rows": done})
            raise asyncio.CancelledError
        rows = await asyncio.to_thread(parse_chunk, path, ctx.cancel_event)
        done.extend(rows)
        if i % 20 == 0:
            await store.save_partial({"cursor": i + 1, "rows": done})
    return done

def parse_chunk(path, cancel_event):
    out = []
    for row in read_rows(path):
        if cancel_event.is_set(): break
        out.append(transform(row))
    return out
```

这段代码的关键不是语法，而是责任划分：异步层负责投递取消和保存状态，同步层负责尽快观察事件并退出。即便线程不能瞬间停止， Executor 线程归还后也不会继续影响下一次请求。真正的稳定性来自“取消可观察、状态可恢复、资源可复用”这三件事同时成立；只做其中一件，都会在高压下留下缺口。

### 5.2 阻塞调用怎么处理

如果工具必须调用同步 SDK，至少给 SDK 设置底层 socket 超时，并在外层用信号量限制并发。一个被取消的请求如果不释放信号量，后续请求会被逐渐拖死；因此信号量释放必须放在 finally 中，并且和取消事件一起做成幂等。

数据库查询是另一类常见阻塞点。异步驱动并不等于查询可取消，很多驱动只是取消等待 future，数据库侧 SQL 仍在跑。对长查询应设置语句超时，记录 query id，必要时在取消时执行 `pg_cancel_backend` 之类的服务端取消。至少要保证连接池不被永久占用。

文件写入同样需要原子性。取消时如果只写了一半的 checkpoint 文件，下次恢复读到损坏 JSON，会比没有 checkpoint 更糟。常见做法是写临时文件、刷新到磁盘、原子重命名，再更新索引；索引里记录状态字段，区分已完成、部分完成和已放弃三种情况。

文件解析、压缩、加密这类 CPU 密集任务更适合放进独立进程池。进程可以被终止，代价是状态和通信更复杂。选择线程池还是进程池，取决于“是否必须立即停止”和“状态恢复成本”两个维度，而不是看哪个 API 写起来更顺手。

## 六、取消后清理要幂等可恢复

### 6.1 部分状态落盘策略

取消不是失败的同义词。对 Agent 来说，用户可能在第 40 秒离开，第 41 秒又回来问“接着做”。如果没有断点，系统只能从头再来，既浪费成本又可能重复外部副作用。每个长任务都应有一个稳定的 `run_id`，每个步骤有 `step_id`，checkpoint 记录游标、已完成的工具结果和下一步输入。

部分状态落盘要区分“事实”和“结论”。已经查到的文档、已经生成的代码片段属于事实，可以保存；尚未确认的最终答案属于结论，不应在取消时提交。把部分状态标记为 `partial`，恢复时重新验证，避免因旧数据导致错误决策。

副作用工具尤其需要幂等键。发邮件、下单、写工单这类操作不能因为取消重试就执行两次。可以在第一次调用前向存储写入“意图记录”，工具执行成功后更新为“已完成”；恢复时看到已完成就跳过，看到进行中就先查询外部状态再决定是否补偿。

### 6.2 幂等清理的边界

清理动作包括关闭 HTTP 响应、回滚数据库事务、删除临时文件、释放并发配额、注销事件监听。它们应当满足两个条件：执行多次结果一致，失败后不掩盖原始取消原因。实现上可以用一个 `cleaned` 标志和 `try/finally` 组合，确保入口只触发一次实际清理。

数据库事务要尽量短。不要在 Agent 开始时就开启事务并在多轮工具调用间保持，那样取消很容易留下长事务和锁等待。更好的方式是每个工具步骤独立事务，步骤完成就提交并写 checkpoint；取消时只需回滚当前短事务。

清理也要可观测。每次取消记录原因、已运行步数、最后完成的工具、checkpoint 是否成功、清理耗时。没有这些指标，你很难判断“取消成功”究竟是用户体验优化，还是资源泄漏被静默隐藏。建议在日志里串起同一个 trace_id：从断连检测、根任务取消、每个子任务退出，到 HTTP 响应关闭和 checkpoint 落盘，形成一条可回放的事件序列。排查线上问题时，这条序列比零散的堆栈有效得多。

## 七、生产代码骨架落地方式

### 7.1 根任务与子任务树

下面的骨架把断连监听、任务注册、根任务取消、子任务清理串起来。实际项目里需要补充日志、指标和持久化实现，但控制流可以直接复用。核心原则是：所有子任务都经过 `spawn` 注册，取消入口只有一个，异常最终必须原样抛出。

```python
class RunCtx:
    def __init__(self, tid, deadline):
        self.trace_id, self.deadline = tid, deadline
        self.cancel_event = asyncio.Event()
    def left(self): return max(0, self.deadline - time.monotonic())

async def run_agent(req, payload):
    ctx = RunCtx(payload.trace_id, time.monotonic() + payload.budget)
    root = asyncio.current_task(); kids = set(); partial = {}
    def spawn(coro):
        t = asyncio.create_task(coro); kids.add(t)
        t.add_done_callback(kids.discard); return t
    try:
        spawn(watch_disconnect(req, root, ctx))
        steps = await spawn(plan_steps(payload, ctx))
        return await asyncio.gather(*(spawn(run_step(s, ctx, partial)) for s in steps))
    except asyncio.CancelledError:
        ctx.cancel_event.set()
        for t in list(kids):
            if t is not root and not t.done(): t.cancel()
        await asyncio.gather(*kids, return_exceptions=True)
        await store_checkpoint(ctx, partial); raise
    finally: await cleanup_once(ctx, kids)

async def watch_disconnect(req, root, ctx):
    while True:
        msg = await req.receive()
        if msg["type"] in ("http.disconnect","receive.disconnect"):
            ctx.cancel_event.set(); root.cancel(); return
```

注意 `except asyncio.CancelledError` 最后一定要 `raise`。如果这里改成 `return`，调用方会误以为正常完成。子任务被取消后通过 `gather(..., return_exceptions=True)` 汇总，是为了确保每个分支都有收尾机会；汇总结果本身不应覆盖根取消。

### 7.2 上游流式请求取消

LLM 流式请求是取消传播最容易被忽略的一段。`httpx.AsyncClient.stream` 进入上下文后，外层任务被取消会中断 `aiter_lines()` 的等待，并由上下文管理器关闭响应。若 provider 支持客户端断开感知，它会停止生成；即使不支持，至少本地 socket 和连接池资源会被释放。

```python
async def llm_stream(ctx, messages, client):
    if ctx.left() <= 0: raise asyncio.CancelledError
    to = httpx.Timeout(ctx.left(), connect=2)
    try:
        async with client.stream("POST", LLM_URL,
                json={"messages": messages, "stream": True},
                timeout=to, headers={"x-trace-id": ctx.trace_id}) as resp:
            resp.raise_for_status()
            async for line in resp.aiter_lines():
                if ctx.cancel_event.is_set() or ctx.left() <= 0:
                    raise asyncio.CancelledError
                yield parse_sse(line)
    except asyncio.CancelledError:
        ctx.cancel_event.set(); raise
    finally: record_llm_close(ctx.trace_id, ctx.left())
```

共享的 `AsyncClient` 不应在单次请求里关闭，否则会破坏连接池复用；需要关闭的是本次 `stream` 返回的响应。生成端逐个 yield 前检查事件，可以避免“本地已经取消但还在解析缓存行”的浪费。重试逻辑必须放在同一个 `ctx.deadline` 下计算，而不是重建 timeout。

这里还有一个常被忽略的实现细节：SSE 解析器可能在内部缓冲多行，外层取消后不要继续递归解析整个缓冲区。直接退出 async for，把未消费的数据丢弃即可。对模型流来说，完整性并不重要，及时停止才重要；真正需要完整性的业务数据，应通过 checkpoint 单独落盘。

## 八、六个坑与上线检查清单

### 8.1 六个高频事故点

第一，吞掉取消异常。裸 `except:` 或过宽的异常包装会把 `CancelledError` 变成普通错误日志，任务看似结束，资源却没人清理。规则很简单：捕获取消只能为了清理，清理完必须重新抛出。

第二，遗漏后台任务。任何 `create_task` 都必须经过统一注册，任何注册都要有对应取消。代码评审时可以直接搜索 `create_task`，逐个确认拥有者和清理路径。

第三，数据库事务跨越多个工具步骤。长事务会在取消时留下锁、连接和未提交数据。拆成短事务并配合 checkpoint，是比“finally 里回滚一个巨型事务”更可靠的方案。

第四，错误使用 shield。shield 只能保护短小的关键动作，不能保护整段推理。被 shield 的内部任务必须保存引用，否则外层取消后它仍然成为孤儿。

第五，重试重置超时。每次重试都从配置文件读取完整 timeout，会把 8 秒预算放大成 40 秒。所有重试共享同一个绝对 deadline，剩余不足时立即停止重试。

第六，恢复缺少幂等键。取消后重新执行同一工具，如果外部系统不去重，就会产生重复邮件、重复扣款或重复工单。幂等键应在第一次调用前生成并持久化，而不是失败后再补。

### 8.2 上线前检查清单

上线前可以用一组问题快速自检：前端断开时，根任务是否真的收到 `cancel()`；每个子任务是否都在注册表里；每个长循环是否检查了 `cancel_event`；每个 HTTP 流是否保证关闭响应；每个工具是否设置了底层超时；每个 checkpoint 是否包含游标和 `run_id`；每个副作用工具是否带幂等键；清理逻辑是否幂等且不会吞掉取消。

最后，把取消当成一等状态纳入监控。记录 `cancel_reason`、`remaining_budget`、`cancelled_step`、`checkpoint_saved` 和 `cleanup_ms`，并分别统计用户断连与服务端超时。一段时间之后，你会从这些指标里看到非常具体的优化机会：哪个工具从不检查事件，哪类请求总在最后三秒被取消，哪个 provider 的断连感知最慢。超时治理的终点不是“不出错”，而是让每一次停止都干净、可解释、可继续。

压测时不要只观察接口 P99。还要观察取消后的资源曲线：LLM provider 是否继续产生 token，数据库连接数是否回落，线程池队列是否清空，临时目录是否残留文件。一个通过功能测试但没有通过取消压测的 Agent 服务，在真实流量下迟早会把“用户离开”变成“系统变慢”。建议把取消压测写进发布流水线：批量打开 SSE 连接后随机断开，等待若干秒，再断言活跃任务数、连接数和临时文件数都回到阈值以内。
