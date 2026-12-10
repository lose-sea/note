# LangGraph 流式事件到前端的映射实战

> 一个客服 Copilot 项目，我把流式渲染层重写了三次才承认：问题不在 React，而在事件契约。后端 `astream` 同时吐出五种形状完全不同的载荷，前端却用一个 `onMessage` 硬吃，于是进度条倒退、打字机重复、断线后整段重来。这篇把这份契约钉死，附可以直接抄的映射表、补偿策略与自检脚本。

## 一、流式事件为何总在界面层失控

### 1.1 三个真实故障现场

第一个现象最迷惑：进度条从 60% 跳回 40%。查了两天才发现 `updates` 是按节点完成顺序推送的，我们有两个并行分支，前端按到达顺序累加，自然倒退。

第二个现象是打字机重复。同一段回答的头几行渲染两遍，看着像后端重发，其实是 `messages` 的 chunk 和自定义 `custom` 事件都在往同一个 buffer 里追加。

第三个现象最伤用户：网络抖一下，重连后整段回答从零开始，已经读过的内容被清空，用户直接判断「系统崩了」，然后去找人工客服。

三个故障的共同点不是框架 bug，而是我们从来没有定义过「一个事件」应该长什么样，前端只能各写各的猜测。

### 1.2 事件契约缺失的代价

没有契约时，前端只能靠猜：这帧是增量还是全量？属于哪个节点？序号多少？丢掉一帧能不能补？每一次猜错都变成一条线上客诉。

更麻烦的是排障。事件里不带 `run_id` 和 `seq`，日志中十条流混在一起，你无法证明到底是客户端丢了帧，还是服务端根本没发。

后来我统计过一次：那两个月 37 条流式相关工单里，28 条属于「显示不正确」，只有 9 条是真的后端超时。这个比例让我彻底改掉了「先怀疑模型」的归因习惯。

也就是说，大部分「流式不稳定」的抱怨，根因在前端的契约与状态维护，而不是网络。先把这层想清楚，再谈优化才有意义。

我后来的做法很土但有效：所有流式输出先归一化成统一的事件信封，再谈渲染。信封固定六个字段，少一个就不许上线。

### 1.3 本文的解决路径

路径分四步：先摸清 `stream_mode` 各模式的载荷差异，再用状态机把事件映射成界面状态，然后补上断线补偿，最后用节流与日志兜住性能和可观测性。

这四步的顺序不能换。事件还没归一化就做节流，等于给脏数据加速；服务端没有环形缓冲就做重连，重连只能从头再来。

下面这张链路图是我目前所有项目的标准形态，后面每个环节都会单独展开讲参数。

```mermaid
flowchart LR
    A[LangGraph 节点] --> B[astream 多模式]
    B --> C[事件归一化与编号]
    C --> D[SSE 通道]
    D --> E[前端缓冲队列]
    E --> F[状态机归约]
    F --> G[合帧批量渲染]
    C --> H[事件日志落盘]
    H --> I[缺口补偿与回放]
    I --> E
```

## 二、五种流式模式的载荷差异

### 2.1 快照模式与增量模式取舍

`values` 每次吐完整 state 快照。节点越多、state 越大，帧越胖，一个带 30 条检索结果的 state 序列化后能到 40KB。

它的好处是「永远自洽」：前端拿到最后一帧就是真状态，不需要自己拼装。适合画布类、表单类这种要求整体一致性的界面。

判断标准其实很简单：这个界面是「看结果」还是「看过程」。看结果的用快照模式，看过程的必须用增量模式，混着用一定会出现某一边的语义错位。

我试过用快照喂打字机，40KB 的帧按 60fps 往浏览器推，主线程直接被序列化占满，首屏之外全部卡住。

`updates` 只吐该节点的返回值，键是节点名，体积通常只有 `values` 的十分之一，代价是前端要自己合并，合并顺序错了就会出现前面说的进度倒退。

我的默认组合是：正文走 `messages`，进度走 `custom`，节点完成信号走 `updates`，`values` 只在最后收尾时取一帧做对账。

### 2.2 文本模式与自定义事件边界

`messages` 吐的是二元组 `(chunk, metadata)`，`metadata` 里有 `langgraph_node`、`tags`、`checkpoint_ns`。这是唯一能可靠告诉你「这段字是哪个节点写的」的字段。

很多人只取 `chunk.content` 就把元数据丢了，后面想在界面上区分「思考中」和「正式回答」，就再也做不到了。

`custom` 需要节点里显式拿 `StreamWriter` 去写，载荷随你定。我通常只放三类：阶段名、百分比、检索命中条数这类计数。

还有一个容易忽略的细节：`custom` 的到达顺序跟节点完成顺序绑定，跟 token 顺序无关，别拿它去校准正文位置。

真要在正文里插「正在检索」这类占位，让服务端把占位当成 token 发出来，由 `messages` 统一排序，不要用两条通道拼同一段话。

边界很清楚：给人看的文本走 `messages`，给界面看的数字走 `custom`。两者不要互相兼职，否则一定会出现双写重复。

### 2.3 调试事件只进日志

`debug` 是 task 与 checkpoint 级事件，粒度最细，一帧里带完整 task 快照，单帧轻松超过 100KB。

它有用，但只在服务端有用：落盘做回放、算节点耗时、定位卡在哪个 checkpoint。别往浏览器推，一条长回答能推几十兆。

| stream_mode | 载荷形状 | 触发粒度 | 推荐用途 | 注意事项 |
|---|---|---|---|---|
| values | 完整 state 快照 | 每个节点结束后 | 收尾对账、整体刷新 | 体积大，别逐帧推 |
| updates | 节点名到返回值的字典 | 每个节点结束后 | 节点完成信号、进度 | 并行分支到达乱序 |
| messages | chunk 与 metadata 二元组 | 每个 token | 打字机正文 | 必须保留 langgraph_node |
| custom | 任意 JSON | 代码里显式写入 | 百分比、命中数等计数 | 需手动拿 StreamWriter |
| debug | task 与 checkpoint 快照 | 最细 | 服务端落盘、耗时分析 | 单帧上百 KB，禁止下发 |

这张表是我在四个项目里反复验证过的分工，照着抄基本不会踩载荷形状的坑。

```python
async def run_graph(graph, payload, sink):
    seq = 0
    async for mode, chunk in graph.astream(
        payload, stream_mode=["updates", "messages", "custom"]
    ):
        seq += 1
        if mode == "messages":
            token, meta = chunk
            evt = {"seq": seq, "type": "token",
                   "node": meta.get("langgraph_node"),
                   "text": token.content}
        elif mode == "updates":
            evt = {"seq": seq, "type": "node", "data": chunk}
        else:
            evt = {"seq": seq, "type": "progress", "data": chunk}
        await sink.send(evt)
```

注意 `stream_mode` 传列表时返回的是 `(mode, chunk)` 二元组，别按单模式的裸 chunk 去解包，这是我见过最常见的低级错误。

```json
{"seq": 42, "type": "token", "node": "write_answer",
 "run_id": "9f3c1a", "text": "根据", "ts": 1765353600123}
```

这帧只有六个字段，但每个都有用：`seq` 用于幂等与补洞，`node` 用于归属，`run_id` 用于跨端对账，`ts` 用于算端到端延迟。

## 三、事件到界面状态机的映射表

### 3.1 状态枚举先定死

状态机的第一件事不是写代码，是先把状态枚举抄到白板上，让产品、后端、前端都认同一套词。

我固定用六个：`idle`、`routing`、`retrieving`、`answering`、`done`、`error`。少于六个表达不了检索阶段，多于八个界面也呈现不出来。

每个状态必须能回答两个问题：进入时界面显示什么？什么事件能让它离开？答不上来的状态就是多余的。

界面词表统一之后，产品提需求的方式会变成「这个事件该进哪个状态」，讨论成本直接降了一半。

我们还把六个状态画成一张有向图贴在评审会墙上，任何新增交互都得先在这张图上找位置，找不到就不做。

### 3.2 一张表写完映射

| 事件 | 进入状态 | 界面表现 | 幂等要求 |
|---|---|---|---|
| run_started | routing | 顶部显示「理解问题中」 | 同 run 只处理一次 |
| node 完成 | retrieving | 检索卡片展开、显示命中数 | 重复到达直接忽略 |
| token | answering | 正文区追加、光标跟随 | seq 严格递增 |
| progress | 保持当前态 | 进度条只增不减 | 取历史最大值 |
| run_done | done | 关闭光标、显示耗时 | 以首帧为准 |
| error | error | 红色提示、保留已有正文 | 保留首个错误 |

表里「幂等要求」这一列最容易被砍掉，也最不该砍。凡是带文本累加的映射，一律要求 `seq` 严格递增。

顺便说，`run_done` 我用的是「以首帧为准」。重连时服务端可能重发一次完成事件，第二次再算耗时会算出 0 秒。

`error` 同理保留首个错误。后续重连失败一般是级联结果，全展示出来只会让用户更迷惑。

### 3.3 归约函数必须是纯函数

我把映射写成纯函数 `reduce(state, event)`，不碰 DOM、不发请求、不读系统时间。这样它能被单测覆盖，也能在回放时逐帧重算。

纯函数还有一个隐性收益：出问题时把线上事件日志喂进去，本地就能复现出一模一样的状态序列，不用连后端。

```ts
type Phase = "idle" | "routing" | "retrieving" | "answering" | "done" | "error";

export function reduce(s: ViewState, e: StreamEvent): ViewState {
  switch (e.type) {
    case "node":
      return { ...s, phase: NODE_PHASE[e.data.node] ?? s.phase,
               done: [...s.done, e.data.node] };
    case "token":
      if (e.seq <= s.lastSeq) return s;              // 重连重放去重
      return { ...s, lastSeq: e.seq, draft: s.draft + e.text };
    case "progress":
      return { ...s, pct: Math.max(s.pct, e.data.pct) };  // 只增不减
    case "error":
      return { ...s, phase: "error", message: e.message };
    default:
      return s;
  }
}
```

三行注释对应三个坑：`seq` 去重防重连重放，`Math.max` 防进度回退，`??` 兜住未知节点。缺任何一行都会在真实流量里翻车。

## 四、节点进度与逐字输出的合并

### 4.1 两条时间轴的问题

节点级事件和 token 级事件是两条完全不同的时间轴。前者稀疏，一个节点一帧；后者密集，一秒几十帧。

把它们塞进同一个 state 字段，就会出现「token 把进度覆盖成 undefined」或者「节点完成把正文清空」这类诡异现象。

我的做法是分两个容器：阶段与百分比一条线，草稿正文一条线，各自单调，最后在渲染层合成。

### 4.2 以节点为骨架

骨架来自图定义本身。建图时把节点顺序导出成数组，前端拿同一份数组算百分比，服务端和客户端就不会算出两个进度。

百分比我封顶 99，只有真的收到完成事件才置 100。这样能避免「显示 100% 但正文还在往外流」的观感断层。

分支图要特殊处理：并行节点的分母用「已定义节点总数」而不是「本次实际执行数」，否则用户会看到进度先到 80% 又回落到 40%。

顺带一提，节点顺序数组要跟图定义同源生成，不要手写。手写那份一定会在某个加节点的下午悄悄过期。

我们的做法是建图后遍历 `graph.get_graph().nodes` 导出成 JSON，前后端共用同一份构建产物，进度自然对齐。

### 4.3 合并缓冲的实现

下面这段是服务端侧的合并器，职责只有一件：决定这一帧该不该发，以及发什么类型。

```python
class MergeBuffer:
    def __init__(self, nodes: list[str]):
        self.order = nodes
        self.done: dict[str, str] = {}
        self.draft: list[str] = []

    def on_node(self, name: str) -> dict:
        self.done[name] = "done"
        pct = int(len(self.done) / max(len(self.order), 1) * 100)
        return {"type": "progress", "pct": min(pct, 99), "node": name}

    def on_token(self, text: str, *, answering: bool):
        if not answering:
            return None          # 非回答节点不拼正文
        self.draft.append(text)
        return {"type": "token", "text": text}
```

`answering` 这个开关很关键。检索节点也会吐 token（它可能在生成查询语句），那些字不该出现在最终回答区域。

另外 `max(len(self.order), 1)` 看着多余，但它挡住了一次线上事故：配置里节点列表为空，除零直接把整条流打断。

## 五、断线与重连后的事件补偿

### 5.1 事件编号与续传头

补偿的前提是事件可编号。我用单调递增的 `seq`，同时把它写进 SSE 的 `id:` 字段，浏览器重连时会自动带上 `Last-Event-ID`。

服务端拿到这个头，只补 `seq` 大于它的部分，补完再继续实时推送，前端感知不到断线。

不要用时间戳当补偿依据。同一毫秒里出现多帧很常见，按时间戳补会重复或漏帧。

另外 `id:` 字段必须是纯数字或纯字符串，混用会让浏览器解析失败，重连直接变成一次全新请求，等于没补偿。

如果网关后面挂了多副本，还要保证同一个 `run_id` 落到同一实例，否则第二个实例没有缓冲，补不出任何东西。

### 5.2 服务端环形缓冲

光有编号不够，还得有地方存。我用 Redis List 存每个 `run_id` 最近 2000 帧，`LPUSH` 加 `LTRIM`，内存严格可控。

2000 帧大约覆盖 3 到 5 分钟的输出，足够应付绝大多数移动网络抖动。超过这个窗口，前端要显式提示「已中断，请重试」，而不是静默拼接。

落库是异步的，走消息队列，不阻塞流本身。补偿读 Redis，审计读数据库，两条路径彻底分开。

监控上我给缓冲长度和补偿次数各配了一条曲线。补偿次数突增，通常意味着出口网关在 60 秒处掐了连接。

这条经验来自一次真事故：负载均衡默认空闲超时 60 秒，用户在长回答中途切后台，回来就是断线重来。改成 300 秒后，这类工单直接清零。

```sql
CREATE TABLE run_event (
  run_id   text        NOT NULL,
  seq      int         NOT NULL,
  type     text        NOT NULL,
  payload  jsonb       NOT NULL,
  created  timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (run_id, seq)
);

-- 重连时按 Last-Event-ID 补齐, 只取缺口
SELECT seq, type, payload FROM run_event
 WHERE run_id = $1 AND seq > $2
 ORDER BY seq LIMIT 500;
```

主键 `(run_id, seq)` 让重复写入变成幂等更新，消费者重试不会产生脏数据。

### 5.3 重连后的对账

重连成功后前端要做三件事：比对本地最大 `seq` 与回放起始 `seq`；中间有缺口就标记「内容可能不完整」；拿最后一帧 `values` 覆盖本地 state。

第三步经常被忽略。事件补偿能补回文本，但补不回那些「节点已经跳过」的隐式副作用，比如某个工具调用实际执行了两次。

```nginx
location /api/stream {
    proxy_pass http://graph_api;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_buffering off;
    proxy_cache off;
    chunked_transfer_encoding on;
    proxy_read_timeout 3600s;
    add_header X-Accel-Buffering no;
}
```

`proxy_buffering off` 是必须的，否则 Nginx 会攒够 4KB 才下发，打字机就变成一段一段往外蹦。

## 六、前端渲染节流与批量更新

### 6.1 为什么不能每帧刷新

一个 2000 字的回答，按每帧 3 到 5 个字算，就是 400 到 600 次更新。每次触发 React 渲染加 layout，中低端手机直接掉到 20fps。

更糟的是每次更新都可能重排 Markdown。语法高亮和表格解析都是 O(n)，n 是全文长度，总开销变成平方级。

结论很简单：流式更新必须批量，而且批量窗口不能小于一帧。

还有一个隐性成本：频繁 setState 会让并发渲染的优先级调度失效，用户滚动时的交互根本来不及插队。

改成批量之后，同一台机型帧率从 22fps 回到 55fps，首字延迟只增加 14 毫秒，这笔买卖很划算。

### 6.2 三种节流策略对比

| 策略 | 更新频率 | 首字延迟 | CPU 开销 | 适用场景 |
|---|---|---|---|---|
| 逐帧 setState | 每个 token | 最低 | 极高 | 短回答、桌面端 |
| 固定 100ms 定时 | 每秒 10 次 | 增加 0 到 100ms | 中 | 表格类、低端机 |
| rAF 合帧加字数兜底 | 跟随刷新率 | 增加不到 16ms | 低 | 长回答、移动端 |
| 完成后一次渲染 | 一次 | 等于总耗时 | 最低 | 摘要、非实时场景 |

我最终选 rAF 合帧，配合「每 200 字强制 flush 一次」的兜底。高刷屏上合帧最自然，兜底保证低帧率设备也能看到进展。

### 6.3 合帧批量刷新实现

```ts
const buf: string[] = [];
let raf = 0;

function push(text: string) {
  buf.push(text);
  if (raf) return;
  raf = requestAnimationFrame(() => {
    raf = 0;
    const chunk = buf.join("");   // 一帧内合并多次增量
    buf.length = 0;               // 先清空再渲染, 防异常重复
    if (chunk) flush(chunk);      // flush 内部只 setState 一次
  });
}
```

这段代码的重点不是 `requestAnimationFrame`，而是 `buf.length = 0` 必须写在 flush 之前。顺序反过来，flush 里一抛异常就会把同一批文本重复追加。

另外 `flush` 内部只能有一次 setState，把 Markdown 解析也放进去，别在外面再算一遍。

## 七、流式事件的可观测性与回放

### 7.1 三条必须有的指标

第一是首字延迟，从请求发出到第一个 token 事件到达。它比总耗时更能反映用户感受，线上目标定在 1.2 秒以内。

第二是帧间隔 P99。正常输出的帧间隔在 20 到 80ms，如果 P99 超过 800ms，基本可以判定中间有 buffering 或者 GC 抖动。

第三是缺口率，也就是「重连补偿补了多少帧」除以「总帧数」。这个指标长期非零，说明网络或超时配置有问题。

三个指标都能从事件日志直接算，不需要额外埋点。前提是每帧都带 `seq` 和 `ts`。

三条我放在同一张看板上，跟模型耗时并排，一眼就能分出是模型慢、传输慢，还是渲染慢。

分不清这三者，所有性能优化都会变成猜谜；分清了，绝大多数问题半小时内能定位到某一层。

### 7.2 用命令行复现线上流

```bash
# 复现线上流, 顺便记录每帧到达时间
curl -N -H "Accept: text/event-stream" \
     -H "Last-Event-ID: 42" \
     "https://api.example.com/api/stream?run_id=9f3c1a" \
  | while IFS= read -r line; do
      printf '%s %s\n' "$(date +%s%3N)" "$line"
    done | tee /tmp/sse.log
```

我排查流式问题的第一动作永远是这条命令，而不是打开浏览器。它绕开前端所有代码，能直接判定服务端到底发了什么、什么时候发的。

`-N` 关掉 curl 自己的缓冲，`date +%s%3N` 给每行打毫秒时间戳。如果时间戳整段相同，就说明是服务端在攒包，不是网络问题。

### 7.3 回放脚本与断言

每个 `run` 的事件日志我都留 30 天，压缩后一个月不到 2GB。它的价值在回归：状态机改了，用真实日志跑一遍，比写十个单测更可信。

```yaml
# 回放清单: 用真实事件日志回归前端状态机
scenario: reconnect-after-42
source: s3://event-archive/2026-12-10/9f3c1a.jsonl
mode: replay
speed: 20            # 20 倍速, 保留帧间隔比例
drop_seq: [43, 44]   # 人为制造缺口, 验证补偿
assert:
  - draft_never_cleared
  - pct_monotonic
  - final_phase: done
```

`drop_seq` 这个字段是我特意加的。回放时人为抽掉几帧，如果前端状态机没崩、缺口被标了出来，补偿逻辑才算真的可用。

## 八、六个高频坑与上线检查清单

### 8.1 六个高频坑清单

下面这张表按我踩到的频次排序，每条都带处理动作，可以直接贴进团队 wiki 当检查手册。

| 坑 | 现象 | 根因 | 处理 |
|---|---|---|---|
| 进度倒退 | 百分比忽高忽低 | 并行分支乱序累加 | 取最大值加节点集合去重 |
| 正文重复 | 同段文字出现两遍 | token 与 custom 双写 | 文本只走 messages |
| 断线重来 | 重新输出全文 | 没有 seq 与缓冲 | 补 Last-Event-ID 缺口 |
| 首字很慢 | 3 秒才出第一个字 | Nginx 缓冲未关 | 关 proxy_buffering |
| 移动端卡顿 | 滚动掉帧 | 每 token 一次 setState | rAF 合帧加字数兜底 |
| 无法排障 | 日志查不出丢帧 | 帧内无 run_id 与 seq | 统一事件信封六字段 |

这六个坑我按踩到的频次排过序，前三个一旦出现就是 P1，最后一个会让所有其他坑的修复周期翻倍。

### 8.2 上线前检查清单

清单我用的是「可验证」标准，每一行都必须能用一条命令或一次录屏给出结论，不接受「应该没问题」。

每次发版前跑一遍，大约 15 分钟。比起事后翻日志，这 15 分钟是我在项目里投入产出比最高的时间。

| 检查项 | 通过标准 | 验证方法 |
|---|---|---|
| 事件信封完整性 | 六字段齐全，无空 seq | 抽样 100 帧校验 |
| 状态机幂等 | 同一帧重放两次，结果不变 | 回放器注入重复帧 |
| 断线补偿 | 断 30 秒后无重复无缺失 | 弱网工具切网 |
| 缓冲窗口 | 至少覆盖 3 分钟输出 | 看 Redis 长度曲线 |
| 首字延迟 | P95 小于 1.5 秒 | 压测加线上指标 |
| 渲染帧率 | 移动端不低于 45fps | 真机录屏与性能面板 |
| 缺口告警 | 缺口率超 1% 触发 | 日志聚合告警规则 |
| 回放可用 | 任意历史 run 能完整重放 | 每周抽一条真实日志 |

最后一句经验：流式不是「把字一个个发出去」，而是一份带序号、可补偿、可回放的事件协议。

协议定好了，前端换框架、后端换模型，都不用重写渲染层。

上面这些参数，2000 帧缓冲、99% 封顶、200 字兜底 flush，都是线上跑出来的起点值，拿去用真实流量微调就行。
