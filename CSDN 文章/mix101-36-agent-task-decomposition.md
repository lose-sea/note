# Agent 任务分解与依赖图实战

> 上线第九天，一个「生成季度经营分析报告」的 Agent 任务在凌晨卡死。整条链跑了 41 分钟，第 7 步的 SQL 网关超时，前面 6 步全部白做，重试又从第 1 步重新开始。日志里只有一行 timeout，没人说得清哪几步本来可以同时跑。后来我们把它重建成一张 DAG，同样的任务 9 分 20 秒跑完，失败重试只花了 47 秒。

## 一、线性分解在真实任务上崩了

第一版 Agent 基本都是「先规划再逐步执行」：模型吐出 5 到 8 个步骤的列表，执行器 for 循环一个个跑。

这个结构在 demo 里很好用，因为 demo 的任务本来就只有三步：查资料、写答案、收尾。

真实业务任务不长这样。它更像一张网：多个数据源同时取数，几个分析并行，最后才汇成一份文档。

### 1.1 一条链撑不住真实任务

我们那个报告任务有 7 个环节：拉订单数据、拉退款数据、拉流量数据、算同环比、算渠道贡献、写正文、生成图表。

其中前三步互不相干，可以同时发；算同环比只依赖订单和退款；算渠道贡献只依赖流量；写正文要等三个分析都完成；出图只要流量。

线性分解把它们排成一条链，等于强迫「退款数据」等「订单数据」跑完，凭空多出两段串行等待。

### 1.2 串行执行的三个代价

第一个代价是墙钟时间。7 步平均每步 40 秒，串行 280 秒；把 3 个可并行的步骤拆开能降到 160 秒左右，那 120 秒是纯浪费。

第二个代价是失败半径。链式结构里任何一步失败，整条链作废，重试从第 1 步开始，已经付出的 token 和时间全部沉没。

第三个代价最隐蔽：上下文膨胀。链式执行通常把历史全塞进下一步 prompt，第 7 步的输入里混着前 6 步的全部中间文本。

我们的报告任务在第 7 步时 prompt 已经到 180k token，模型开始漏掉最早那份数据口径说明，正文里的退款率用了错的分子。

而且这个错误非常难查：prompt 里既有正确口径也有错误口径，模型只是选了后者，回看日志时你只能看到它「选了」，看不到它「漏了」。

### 1.3 一次超时的复盘数据

那次事故的记录我留着：41 分钟、3 次重试、2 小时 14 分总耗时、约 540k token 消耗，最终失败。

失败原因只是第 7 步的 SQL 网关在 38 秒时断开连接。前面 6 步的结果都还在内存里，却因为进程退出全丢了。

改成 DAG 并加上产物落盘之后，同样的任务 9 分 20 秒跑完，token 62k，SQL 那次超时只触发单个节点重试，47 秒补齐。

这里有个容易被忽略的细节：重构之后单次执行时间只快了 1.8 倍，但 P95 从 96 分钟降到 11 分钟。因为长尾几乎全由重试贡献，而重试的粒度被切细了。

```python
# v1：线性执行器（已废弃）
def run_linear(plan, ctx):
    for step in plan.steps:            # 一步失败，全链作废
        out = call_tool(step.tool, ctx.history)   # 历史越滚越大
        ctx.history.append(out)        # 无产物落盘，进程退出即丢
    return ctx.history[-1]
```

| 维度 | 线性链 | DAG |
| --- | --- | --- |
| 墙钟时间 | 280s | 160s |
| 单点失败影响 | 整链重跑 | 单节点重试 |
| 第 7 步 prompt | 180k token | 12k token |
| 可观测性 | 只有 step index | 每节点状态与产物 |
| 改一个分析 | 全链重跑 | 只跑受影响分支 |

## 二、把任务建成一张有向无环图

### 2.1 节点与边的语义定义

节点不是「一句话」，而是一个可独立重试的执行单元。它必须满足三条：输入可枚举、输出可命名、副作用可描述。

输入可枚举意味着你能列出这个节点读的所有东西；输出可命名意味着产物有稳定 handle；副作用可描述意味着你知道它会不会对外发消息、下单、写库。

边只表示数据依赖，不表示执行顺序。这是最容易搞错的一条。

很多团队把「我想让它先做 A 再做 B」也画成边，结果图退化成链，并行度归零。

判断方法很简单：如果 B 的输入里没有任何 A 的产物，这条边就是假依赖，应该删掉，或者降级成软依赖只影响优先级。

### 2.2 依赖声明的最小字段

我们最终的节点声明只有八个字段，多一个都不加。

`needs` 是唯一决定拓扑的字段，`inputs` 只描述怎么取数，两者绝不能混。

我们踩过一次坑：把 `needs` 当成「执行顺序提示」，执行器按顺序跑，取数时又从全局上下文里翻，结果节点读到了上一个 run 的残留数据。

```json
{
  "id": "calc_refund_rate",
  "tool": "sql.run",
  "needs": ["fetch_orders", "fetch_refunds"],
  "inputs": {
    "sql": "sql/refund_rate.sql",
    "params": {"dt": "{{run.dt}}"}
  },
  "outputs": ["refund_rate.parquet"],
  "resource": "db",
  "timeout_s": 90,
  "retry": {"max": 3, "backoff": [2, 8, 30]}
}
```

### 2.3 分层与关键路径

有了 `needs` 就能做 Kahn 分层：入度为 0 的节点是第 0 层，剥掉它们后入度变 0 的是第 1 层，依次类推。

层内节点互相独立，可以并发；层与层之间可以等前一层全部完成，也可以只等自己的前驱。

我们选后者，叫松弛执行。它能让短分支提前推进，实测比严格分层快 12% 到 18%。

最后那行环检测很关键：剥完还有节点剩着，说明有环，必须在提交阶段拒绝，而不是等运行时卡住。

```python
def layers(nodes: dict[str, dict]) -> list[list[str]]:
    indeg = {k: len(v["needs"]) for k, v in nodes.items()}
    kids = {k: [] for k in nodes}
    for k, v in nodes.items():
        for dep in v["needs"]:
            kids[dep].append(k)
    out, ready = [], [k for k, d in indeg.items() if d == 0]
    while ready:
        out.append(sorted(ready))
        nxt = []
        for n in ready:
            for c in kids[n]:
                indeg[c] -= 1
                if indeg[c] == 0:
                    nxt.append(c)
        ready = nxt
    if sum(map(len, out)) != len(nodes):
        raise ValueError("dependency cycle detected")
    return out
```

```mermaid
graph LR
  O[fetch_orders] --> R[calc_refund_rate]
  F[fetch_refunds] --> R
  T[fetch_traffic] --> C[calc_channel_mix]
  O --> Y[calc_yoy]
  F --> Y
  R --> W[write_report]
  Y --> W
  C --> W
  T --> G[render_charts]
  W --> P[publish]
  G --> P
```

| 依赖类型 | 例子 | 是否进 needs | 处理方式 |
| --- | --- | --- | --- |
| 数据依赖 | 正文要退款率 | 是 | 硬边，拓扑约束 |
| 资源依赖 | 两个节点抢 DB 连接 | 否 | 信号量限流 |
| 顺序依赖 | 先发通知再写库 | 否 | 软边，只影响优先级 |
| 条件依赖 | 有异常才走补偿 | 否 | 运行时动态入队 |

## 三、拓扑执行器的最小可用实现

### 3.1 调度主循环骨架

执行器只做三件事：找出 ready 节点、按资源配额启动、回收完成事件并解锁下游。

不要写递归，也不要写回调嵌套。一个 `while` 加一个 `asyncio.Queue` 足够。

```python
async def run_dag(nodes, limits):
    sem = {r: asyncio.Semaphore(n) for r, n in limits.items()}
    state = {k: "pending" for k in nodes}
    ok, running = {}, set()

    async def fire(nid):
        async with sem[nodes[nid]["resource"]]:
            try:
                ok[nid] = await run_node(nodes[nid], ok)
                state[nid] = "done"
            except Retryable:
                state[nid] = "failed"
            running.discard(nid)

    while True:
        for nid, n in nodes.items():
            if state[nid] == "pending" and all(d in ok for d in n["needs"]):
                running.add(asyncio.create_task(fire(nid)))
        if not running:
            break
        await asyncio.wait(running, return_when="FIRST_COMPLETED")
```

这个骨架有个明显缺陷：失败的节点不算进 `ok`，但也没进任何失败表，下游会永久 pending。真实实现要把失败单独记一张表。

### 3.2 就绪队列与信号量

每轮扫全部节点是 O(V) 的，V 小于 200 时完全够用，别过早优化成事件驱动。

真正需要优化的是信号量粒度。按 `resource` 分桶，而不是全局一个 Semaphore，否则一个慢 SQL 会把 LLM 调用也堵住。

我们最初用一个全局并发 8，结果 DB 节点占满后，写正文的 LLM 节点排在后面等，整图尾延迟翻倍。

### 3.3 收敛判定与死锁

收敛条件只有一条：没有 running 且没有 pending。此时要么全 done，要么存在 failed 导致下游永久 pending。

第二种情况要显式区分，把那些 pending 标成 `blocked`，否则监控里看起来像还在跑。

死锁在 DAG 里只可能来自环，而环在提交阶段已经被拒了。运行时还有一种伪死锁：所有 ready 节点的资源桶都被占满，占用的节点却在等一个永远不来的外部回调。

这种只能靠整图超时兜底，我们设 1200 秒，到点整图 `cancelled` 并告警。

告警里必须带上「当前 running 的节点列表和各自已运行时长」，否则值班同学第一反应就是重启，重启只是把同一个死锁再走一遍。

## 四、依赖产物的传递与引用契约

### 4.1 传引用而不是传内容

节点之间只传 handle，不传内容。产物写到 `artifacts/<run_id>/<node_id>/` 下，下游拿到的是一行 URI。

理由有四条：避免 prompt 膨胀、避免截断丢数据、避免序列化失真、支持重放。

我们试过直接传 DataFrame 的 JSON 字符串，20 万行的退款明细被截到 8k token，算出来的退款率比真实值低了 3.4 个百分点，而且没有任何报错。

### 4.2 产物清单契约

每个节点完成后写一份 manifest，这是下游和审计的唯一依据。

`degraded` 这个字段是后来加的。降级跑出来的产物如果和正常产物长得一样，下游就无从判断能不能用。

```yaml
# artifacts/run-7f3/calc_refund_rate/manifest.yaml
node: calc_refund_rate
run_id: run-7f3
producer_version: sql-run@1.4.2
outputs:
  - name: refund_rate.parquet
    uri: artifact://run-7f3/calc_refund_rate/refund_rate.parquet
    rows: 214
    schema: [dt:date, channel:str, rate:float]
    checksum: sha256:9c1f...a7
    ttl_hours: 72
degraded: false
finished_at: 2026-12-10T02:14:07Z
```

### 4.3 指纹校验与重放

指纹等于 sha256(工具版本 + 归一化输入 + 关键参数)。命中的节点直接复用上次产物，跳过执行。

这让「改一处、重跑全图」变成「改一处、只跑受影响分支」。

实测数据：只改正文模板时，9 个节点里 6 个指纹命中，重跑从 9 分 20 秒降到 2 分 40 秒。

```bash
# 单节点重放，命中指纹则直接返回旧产物
python -m dag.cli replay --run run-7f3 --node calc_refund_rate
# 强制重跑（忽略指纹），用于上游数据修正
python -m dag.cli replay --run run-7f3 --node calc_refund_rate --no-cache
```

归一化输入这一步很容易写错。JSON 键顺序、浮点尾数、时间时区任何一个没归一，指纹就会天天变，缓存命中率掉到个位数。

我们的做法是把归一化函数单独抽出来，配上 30 条固定样例做单测。任何一次工具升级导致指纹口径变化，单测先红，而不是线上命中率悄悄掉一半。

另外指纹要带工具版本号。同一个 SQL 文件，`sql-run@1.4.2` 和 `sql-run@1.5.0` 算出来的结果可能不同，不带版本号的缓存等于在赌。

| 传递格式 | 典型大小 | 可重放 | 可校验 | 适用场景 |
| --- | --- | --- | --- | --- |
| 内联文本 | 小于 8k token | 否 | 弱 | 纯文本摘要 |
| 文件句柄 URI | 任意 | 是 | 强 | 表格、二进制 |
| 行内 JSON | 小于 200 行 | 部分 | 中 | 小配置、枚举 |
| 向量库引用 | 任意 | 是 | 中 | 检索结果集 |

## 五、并行度该按资源算而不是按节点

### 5.1 按资源算并行度

节点数不是并行度的上限，资源才是。我们把资源分成四类：`llm`、`db`、`net`、`cpu`。

经验公式：单类并行度 = min(供应商配额, 下游 QPS × 平均耗时)。

我们的 LLM 供应商给 60 QPS，单次平均 4.5 秒，理论能到 270，但账户并发配额只有 8，所以取 8。DB 连接池 20 条，单节点占 2 条，取 10。

这四类资源的上限互相独立，不能取一个全局最小值。取全局最小值等于假设所有节点都在抢同一份资源，实际结果只会让四个 CPU 节点拖住八个 LLM 节点。

每类资源还要单独监控排队时长。排队时长中位数超过单次执行时长的一半，就说明桶设小了，这时该扩配额而不是加机器。

### 5.2 分层限流与配额

除了资源桶，还要一层「每层并发不超过 N」的限制，防止第 0 层瞬间打满所有配额，后面几层全排队。

令牌桶按 provider 分桶也很有必要。我们同时用两家模型服务，其中一家返回 429 的时候，另一家不该被连坐。

```yaml
# dag/limits.yaml
resources:
  llm: {concurrency: 8, timeout_s: 90, provider_buckets: {a: 5, b: 3}}
  db:  {concurrency: 10, timeout_s: 90, pool: 20}
  net: {concurrency: 6, timeout_s: 30}
  cpu: {concurrency: 4, timeout_s: 120}
layer_cap: 6
graph_timeout_s: 1200
```

### 5.3 超时与抢占策略

超时分三级：节点 90 秒、层 8 分钟、整图 20 分钟。三级都要有，只设节点超时挡不住「每步都不超时但整体跑了两小时」。

超时不算失败，算 `cancelled`。这个区分很重要：失败要退避重试，超时通常是资源问题，直接重试大概率再超时一次。

抢占只在一个场景下用：用户主动取消。这时要 `shield` 住正在写产物的协程，否则会留下半个文件。

还有一条经验：把节点超时设成该工具 P99 的 1.5 倍，不要拍脑袋写 60 秒。我们按 P99 重算之后，误杀从每天 40 多次降到 3 次。

| 资源类型 | 并发上限 | 节点超时 | 主要瓶颈 |
| --- | --- | --- | --- |
| llm | 8 | 90s | 供应商并发配额 |
| db | 10 | 90s | 连接池 20 条 |
| net | 6 | 30s | 目标站限流 |
| cpu | 4 | 120s | 本机核数 |

## 六、失败节点的局部重试与隔离

### 6.1 失败域要收窄

一个节点失败，只标它 `failed`，它的直接和间接下游标 `blocked`，其他旁支继续跑。

这是 DAG 相对线性链最大的收益，也是我们当初重构的唯一动机。

那次 SQL 超时的复盘里，如果当时是 DAG，`render_charts` 和 `calc_channel_mix` 本来可以正常完成，能省下 6 分钟和 40% 的 token。

### 6.2 幂等与重入设计

重试的前提是幂等。我们要求每个节点的产物写入用「写临时文件再 rename」，rename 在同一文件系统上是原子的。

带副作用的节点（发邮件、发工单、下单）必须带幂等键，键等于 `run_id + node_id + attempt_group`。

错误要分类，不能一把梭全都重试。

`SchemaError` 重试三次是纯浪费，它每次都会以同样的方式失败。我们线上统计过，这类错误占了总重试次数的 31%，全是可以省掉的。

```python
RETRYABLE = (TimeoutError, ConnectionResetError, RateLimited)
FATAL = (SchemaError, PermissionDenied, ValidationError)

async def run_node(node, ok):
    for i, wait in enumerate([0, 2, 8, 30]):
        if wait:
            await asyncio.sleep(wait)
        try:
            return await call_tool(node, ok)
        except RETRYABLE as e:
            if i == 3:
                raise
            log.warning("retry %s n=%d err=%s", node["id"], i + 1, e)
        except FATAL:
            raise            # 立刻失败，不进退避
```

### 6.3 降级与补偿路径

降级是「用差一点的数据继续」，补偿是「把已经发出去的副作用收回来」，两件事不能混。

我们的报告任务在 SQL 失败时会退到 T-1 的快照，产物标 `degraded: true`，正文里自动加一句「数据截至昨日」。

补偿只对副作用节点做，而且要在提交前就登记好补偿动作，不能等失败了再想。

我们现在的规则是：任何会对外产生可观测影响的节点，必须在声明里写 `compensate` 字段，写不出来就不许上生产。这条规则拦下过三次「重试把工单建了两遍」的事故。

| 错误类别 | 典型异常 | 是否重试 | 处理动作 |
| --- | --- | --- | --- |
| 瞬时网络 | TimeoutError | 是 | 退避 2/8/30s |
| 限流 | RateLimited 429 | 是 | 切 provider 桶 |
| 数据契约 | SchemaError | 否 | 立即失败并告警 |
| 权限 | PermissionDenied | 否 | 人工介入 |
| 业务空结果 | EmptyResult | 否 | 走降级分支 |

## 七、进度口径与依赖图可视化

### 7.1 状态机口径统一

状态只有六个：`pending`、`ready`、`running`、`done`、`failed`、`blocked`。取消单独记 `cancelled`，不要混进 failed。

进度不能用「完成节点数 / 总节点数」。节点成本差 20 倍时，这个数字会骗人：9 个节点完成 8 个，进度显示 89%，实际可能只跑了 40% 的时间。

我们改用加权进度，权重取该工具的历史 P50 耗时。

```sql
-- 加权进度：权重取该 tool 的历史 P50 耗时
SELECT r.run_id,
       SUM(CASE WHEN n.state = 'done' THEN w.p50_ms ELSE 0 END)::float
         / NULLIF(SUM(w.p50_ms), 0)                  AS progress,
       COUNT(*) FILTER (WHERE n.state = 'failed')    AS failed_cnt,
       COUNT(*) FILTER (WHERE n.state = 'blocked')   AS blocked_cnt
FROM dag_node n
JOIN dag_run r  ON r.id = n.run_id
JOIN tool_p50 w ON w.tool = n.tool
WHERE r.run_id = $1
GROUP BY r.run_id;
```

### 7.2 关键路径与预估耗时

ETA 要按关键路径算，不是「剩余节点数 × 平均耗时」。后者在有并行的图里会高估 2 到 3 倍。

关键路径每次重算 O(V+E)，9 个节点不到 1 毫秒，每 5 秒算一次完全够用。

关键路径还会告诉你优化哪里：改一个不在关键路径上的节点，整图时间一秒都不会少。

### 7.3 图上看阻塞点

前端把 `blocked` 染灰、`failed` 染红、`running` 加脉冲、`done` 染绿，按层横向排列。

一眼就能看出问题：红色节点右下方那一片灰色，就是被它拖住的下游。

我们还在边上标了产物大小，粗边代表大数据量传递，往往就是性能瓶颈所在。

可视化不用做得花哨，能回答三个问题就够：现在卡在哪、卡了多久、谁在等谁。剩下那些甘特图和热力图，值班的时候没人看。

顺带一提，`blocked` 节点的数量本身就是个健康指标。正常情况下它应该在失败后 30 秒内收敛，如果持续增长，说明失败传播逻辑写错了，把旁支也一起堵住了。

## 八、六个高频坑与上线前检查清单

### 8.1 六个高频坑与对策

| 坑 | 现象 | 根因 | 对策 |
| --- | --- | --- | --- |
| 假依赖 | 图退化成链，并行度为零 | 把执行顺序写成 needs | 每条 needs 都要有产物引用 |
| 全量重试 | 一处失败，全图重跑 | 执行器按层重跑 | 只重跑 failed 与 blocked |
| 指纹漂移 | 缓存命中率个位数 | 输入未归一化 | 键排序、浮点定精度、时区统一 |
| 全局并发 | 尾延迟翻倍 | 单一 Semaphore | 按 resource 分桶 |
| 状态混淆 | 监控显示还在跑 | blocked 未单独标记 | 六态状态机 |
| 半写产物 | 下游读到残缺文件 | 直接写目标路径 | 临时文件加原子 rename |

### 8.2 上线前检查清单

- 每条 `needs` 都能指向一个真实产物，没有纯顺序边
- 提交阶段做环检测，有环直接拒绝
- 资源按 `llm`、`db`、`net`、`cpu` 分桶，各有独立信号量
- 节点、层、整图三级超时都已配置
- 产物落盘并写 manifest，含 checksum 与 `degraded` 标记
- 指纹输入做归一化，缓存命中率有监控
- 错误分可重试与不可重试两类，不可重试的不进退避
- 失败节点的下游标 `blocked`，旁支继续执行
- 进度用加权口径，ETA 按关键路径算
- 有副作用的节点带幂等键，并登记补偿动作

这套东西在我们手上跑了四个月，最大的收获不是快了多少，而是出问题时知道该看哪个节点。

从「整条链跑完才知道失败」到「一个节点红了下游灰着，旁支照常在跑」，这才是任务分解真正值钱的地方。
