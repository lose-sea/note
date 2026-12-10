# LangChain 异步回调与日志落盘实战

> 凌晨两点十分，一个夜间跑批任务整批超时，日志里看不到任何模型报错，只有一串 `TimeoutError`。
> 最后定位到的原因很朴素：我们在 `on_llm_end` 回调里同步写了一条 JSONL 日志。
> 单条落盘 4~9ms，一个晚上三万多次调用，把事件循环和线程池一起拖垮了。
> 这篇文章把我们这半年踩过的坑和最终落地的方案，连参数带阈值一起写清楚。

## 一、回调里写日志的真实代价

先给结论：**回调函数体必须是纯内存操作**。

任何 `open`、`fsync`、`requests.post`、`redis.set` 都不该出现在回调里，包括看起来很快的本地文件追加写。

我们最初的实现非常"标准"——一行日志写一行记录，简单、可靠、进程崩了也不丢。

代码只有十来行，安静地躺在 `callbacks.py` 里，上线三个月没人碰过。

```python
# 反例：把写盘放进回调，P99 从 1.2s 抬到 9.8s
import json, os, time
from langchain_core.callbacks import BaseCallbackHandler

class SyncFileHandler(BaseCallbackHandler):
    def on_llm_end(self, response, **kwargs):
        rec = {"ts": time.time(), "run_id": str(kwargs.get("run_id"))}
        with open("/var/log/llm.jsonl", "a", encoding="utf-8") as f:
            f.write(json.dumps(rec, ensure_ascii=False) + "\n")
            f.flush()
            os.fsync(f.fileno())   # 4.2ms，事件循环全程被占住
```

### 1.1 一次线上超时事故

事故那晚的批次是 3,200 个文档，每个文档走 10 次模型调用，合计约 3.2 万次 `on_llm_end`。

我用 `perf_counter` 单独测过这段写盘：`write` 0.3ms，`flush` 2.1ms，`fsync` 1.8ms，单次合计约 4.2ms。

3.2 万次乘 4.2ms，理论上限是 134 秒，这个数字本身还不致命。

真正的伤害在于位置。写盘发生在事件循环线程里，3.2 万次阻塞被放大成全链路排队，P99 从 1.2s 涨到 9.8s，正好撞上上游给我们的 10 秒超时。

第二个问题更隐蔽。当 Handler 只实现同步方法、而主链走 `ainvoke` 时，LangChain 会把回调丢进 `run_in_executor`。

asyncio 默认线程池大小是 `min(32, cpu_count + 4)`，我们那台机器 8 核，也就是 12 个线程。

12 个线程全被 `fsync` 占住之后，`asyncio.to_thread`、`aiofiles`、MySQL 异步驱动一起排队。

所以表象是"模型今晚特别慢"，本质是**线程池饥饿**。

### 1.2 回调触发线程模型

要修这个问题，得先知道回调到底在哪个线程上跑。下面这张表是我翻了两个版本源码、再用 `threading.current_thread().name` 实测确认的。

| 主链调用方式 | Handler 实现 | 实际执行位置 | 阻塞风险 |
|---|---|---|---|
| `invoke` | 同步方法 | 调用者线程 | 高，直接阻塞业务代码 |
| `invoke` | 异步方法 | 事件循环，未 await | 中，可能被静默丢弃 |
| `ainvoke` | 异步方法 | 事件循环 | 高，阻塞全部协程 |
| `ainvoke` | 同步方法 | 默认线程池 | 中，耗尽线程池 |
| `astream` | 任意 | 事件循环，逐 token | 最高，单请求触发数百次 |

最后一行是重灾区。流式输出时 `on_llm_new_token` 会被调用几百次，在里面写日志等于每个 token 做一次 IO。

我们后来定的规则很粗暴：**流式场景只允许累加内存计数器，禁止任何外部调用，连 logging 都不行**。

### 1.3 同步 IO 的三重开销

一次 `fsync` 看着只有几毫秒，但它叠了三层成本。

第一层是系统调用与上下文切换，`write` 要进内核，线程从用户态切走再切回。

第二层是内核回写，`fsync` 必须等数据真正落到块设备，机械盘上这个等待可以达到十几毫秒。

第三层是调度放大，阻塞期间同线程上的其他就绪协程全部停摆，队列越深放大越明显。

三层叠加的结果是：**单次 4ms，全链路影响 40ms 以上**。

我们后来给回调体加了执行时间埋点，超过 `1ms` 直接打 WARN，超过 `10ms` 上报到监控并触发告警。

这条埋点后来抓到了三个其他问题，包括一个在回调里做正则全量匹配的同事代码。

## 二、有界队列与批量落盘设计

改法本身不复杂：回调只做一件事，把字典塞进队列；真正的写盘交给独立的后台协程。

难点在"有界"两个字。无界队列在流量突增时会把内存吃满，OOM 比超时更难查、更难恢复。

### 2.1 队列容量与拒绝策略

我的计算方式是 `容量 = 峰值 QPS × 可接受积压秒数`，再向上取整到 2 的幂，方便现场估算。

夜间跑批峰值 180 QPS，允许积压 3 秒，算出来 540，取 512。

在线服务峰值 40 QPS，允许积压 5 秒，算出来 200，取 256。

满了之后不能傻等。`put_nowait` 抛 `QueueFull`，我们捕获后走丢弃逻辑，同时累加 `dropped` 计数器。

这个计数器必须暴露成指标，否则你永远不知道丢了多少。

### 2.2 批量刷盘参数确定

批大小和刷盘间隔是一对跷跷板。批越大吞吐越高，但进程被杀时丢数据的窗口越长。

我们最终取 `batch_size=200`、`flush_interval=500ms`，判定条件是"任一满足即刷"。

实测 200 条合并写一次，均摊成本从 4.2ms 降到 0.04ms 每条，压缩了一百倍。

代价是最坏情况下丢 500ms 的数据。对日志来说这个取舍可以接受，对审计日志就不行，那批我们单独走了同步通道。

```yaml
# log_sink.yaml
sink:
  path: /var/log/llm/trace.jsonl
  queue_capacity: 512
  batch_size: 200
  flush_interval_ms: 500
  shutdown_timeout_ms: 5000
  drop_policy: priority   # fifo | priority | block
  sample_rate: 1.0
  truncate_field_bytes: 2048
```

### 2.3 优雅关闭与尾批处理

进程退出是最容易丢日志的时刻，`kubectl rollout` 一次就能吃掉整批。

我们在 `atexit` 和 `SIGTERM` 两处都注册了关闭钩子，先置 `_stopping` 标志，让生产者拒收新记录。

消费者继续把队列排空，最多等 5 秒，到点还没排完就丢弃剩余并记一条 `shutdown_truncated` 事件。

这条事件很有用。我们有一次滚动更新，就是因为看到它才发现在 5 秒内有 1,100 条日志没落盘。

下面这段是实际在跑的核心实现，压到四十行以内，方便你直接抄。

```python
class BatchSink:
    def __init__(self, path, cap=512, size=200, iv=0.5):
        self.q = asyncio.Queue(maxsize=cap)
        self.path, self.size, self.iv = path, size, iv
        self.dropped = 0
        asyncio.create_task(self._run())
    def offer(self, rec):
        if not self.q.full():
            self.q.put_nowait(rec)
        else:
            self.dropped += 1
    async def _run(self):
        buf = []
        while True:
            try:
                buf.append(await asyncio.wait_for(self.q.get(), self.iv))
            except TimeoutError: pass
            if len(buf) >= self.size or (buf and self.q.empty()):
                with open(self.path, "a") as f:
                    f.write("".join(json.dumps(r) + "\n" for r in buf))
                buf.clear()
```

注意 `buf and self.q.empty()` 这个条件，它保证了低峰期不会攒满 200 条才刷。

低峰期一条日志等 500ms 落盘，对排障完全够用；高峰期则按批走，吞吐优先。

## 三、回调关键字段采集清单

日志能不能用来复现问题，九成取决于字段设计。字段少了查不出因果，字段多了写盘体积翻倍。

我们的标准是**一行一条 JSON，字段扁平，嵌套不超过两层**。

### 3.1 链路标识如何构造

`trace_id` 必须贯穿一次完整的用户请求，这是后面所有检索的前提。

LangChain 自带 `run_id`，但它是 per-run 的随机 UUID，父子关系只能靠 `parent_run_id` 反向拼。

我们的做法是在入口自己生成 `trace_id` 塞进 `metadata`，回调里统一从 `kwargs["metadata"]` 读。

这样即使中间跨了 Celery worker、跨了 gRPC 微服务，`trace_id` 也一直是同一个值。

### 3.2 词元与耗时字段设计

`token` 只从 `response.llm_output["token_usage"]` 取，别自己估字符数，误差可以到 40%。

不同厂商字段名不统一，`prompt_tokens` / `input_tokens` / `usage.input` 都有，必须做一层归一化。

耗时不能只记总时长。我们拆成 `ttfb_ms`（首 token 时间）和 `total_ms`，前者才是用户真正感知到的"卡不卡"。

流式场景下这两个数可能差二十倍，只记总数会让你误判性能瓶颈。

### 3.3 工具调用字段设计

Agent 场景下 `on_tool_start` 和 `on_tool_end` 必须配对记录，用 `parent_run_id` 或自增序号对齐。

`tool_input` 一定要截断。超过 2KB 只留前 1.5KB 加后 0.5KB，中间用 `...[truncated]` 标记。

我们有个工具会把整个知识库文档塞进参数，不截断的话单条日志 300KB，一天写了 80GB。

下面这张字段表是我们最终定稿的版本，左边是必须项，右边是可选项。

| 字段 | 类型 | 来源 | 必要性 |
|---|---|---|---|
| `trace_id` | string | 入口注入 metadata | 必须 |
| `run_id` | string | `kwargs["run_id"]` | 必须 |
| `parent_run_id` | string | `kwargs["parent_run_id"]` | 必须 |
| `chain_name` | string | `serialized["name"]` | 必须 |
| `tool_name` | string | `on_tool_start` 参数 | 工具场景必须 |
| `prompt_tokens` | int | `token_usage` 归一化 | 必须 |
| `completion_tokens` | int | `token_usage` 归一化 | 必须 |
| `ttfb_ms` | int | 首 token 时间戳差 | 流式必须 |
| `total_ms` | int | 回调进出时间戳差 | 必须 |
| `status` | enum | `ok` / `error` / `timeout` | 必须 |
| `raw_output` | string | 截断后的模型输出 | 可选 |

字段一共十一个，落盘体积约 600 字节每条，一天百万调用是 600MB，压缩后约 90MB。

```python
def build_record(response, kwargs, t0, ttfb):
    usage = (response.llm_output or {}).get("token_usage") or {}
    md = kwargs.get("metadata") or {}
    return {
        "trace_id": md.get("trace_id"),
        "run_id": str(kwargs.get("run_id")),
        "parent_run_id": str(kwargs.get("parent_run_id")),
        "prompt_tokens": usage.get("prompt_tokens", 0),
        "completion_tokens": usage.get("completion_tokens", 0),
        "ttfb_ms": ttfb,
        "total_ms": int((time.perf_counter() - t0) * 1000),
        "status": "ok",
        "raw_output": (response.generations[0][0].text or "")[:1536],
    }
```

这个函数本身也是纯内存操作，只做字段拼装，耗时稳定在 0.05ms 以内，放进回调没有风险。

## 四、日志丢弃策略与背压实现

有界队列必然伴随丢弃。真正的问题不是"要不要丢"，而是"先丢哪些"。

最早的实现是 FIFO，队列满了就扔最老的。结果排障时发现错误日志全被普通输出挤掉了。

### 4.1 三级丢弃优先级

我们把记录按重要性分了四档，队列满时从低档开始扔。

| 优先级 | 记录类型 | 丢弃顺序 | 判断理由 |
|---|---|---|---|
| P0 | 异常与超时 | 最后丢 | 排障第一现场，无可替代 |
| P1 | 工具调用出入参 | 其次丢 | 因果链关键节点 |
| P2 | 普通 LLM 输出 | 较先丢 | 可重跑复现 |
| P3 | 流式 token 明细 | 最先丢 | 体积占比 70% 以上 |

实现上不搞复杂的优先队列，就开三个独立 `Queue`，按 P0 到 P3 依次尝试投放。

P0 队列容量单独放大到 2048，保证错误日志几乎不会被丢。

实测下来 P3 贡献了 72% 的日志体积，砍掉它对排障几乎无影响，对存储成本影响巨大。

### 4.2 背压信号与降级路径

背压最便宜的信号就是队列水位，不需要额外埋点。

我设了三档：50%、80%、95%，对应三种降级动作。

| 水位 | 动作 | 采样率 | 影响面 |
|---|---|---|---|
| 50% | 采样减半 | 0.5 | 可忽略 |
| 80% | 关闭 P3 | 0.5 | 无流式明细 |
| 95% | 只保 P0 / P1 | 0.1 | 排障靠错误与工具日志 |

关键在于**降级要自动恢复**，水位回落到 30% 以下保持 60 秒再逐步放开，避免抖动。

我们一开始没做迟滞，结果水位在 80% 上下反复横跳，采样率被切换了上千次。

```text
# 背压状态机（伪码，直接照着写就行）
watermark >= 95%  and stable(5s)  -> LEVEL_RED  (only P0,P1)
watermark >= 80%  and stable(5s)  -> LEVEL_WARN (P0,P1,P2)
watermark >= 50%                  -> LEVEL_SOFT (sample 0.5)
watermark <= 30%  for 60s         -> LEVEL_NORMAL
never block caller; never raise in callback
```

最后两行是硬约束。回调里任何阻塞和任何异常都可能杀死整条业务链。

所以回调体的最外层必须套 `try/except BaseException` 并且只记录不抛出，这一点后面还会讲到。

## 五、回调数据接入可观测平台

自建 JSONL 只解决"有日志"，解决不了"跨服务串联"。所以我们把回调数据同时导出成 OpenTelemetry 的 Span。

一份数据两个去处：本地 JSONL 给排障，OTel 给聚合看板，互不拖累。

```mermaid
flowchart LR
    A["LLM 调用"] --> B["Callback Handler"]
    B --> C["P0/P1 队列"]
    B --> D["P2/P3 队列"]
    C --> E["BatchSink 内存缓冲"]
    D --> E
    E --> F["JSONL 文件"]
    E --> G["OTel BatchSpanProcessor"]
    G --> H["Collector"]
    H --> I["Trace 后端"]
    F --> J["检索 CLI"]
```

### 5.1 属性与语义约定映射

字段名直接用 `gen_ai.*` 语义约定，别自己发明，否则 Grafana 现成模板全部失效。

模型名放 `gen_ai.request.model`，输入输出词元放 `gen_ai.usage.input_tokens` / `output_tokens`。

自定义维度统一加 `app.` 前缀，比如 `app.tenant_id`、`app.pipeline`，避免和标准字段冲突。

### 5.2 异步导出与采样协同

OTel 的 `BatchSpanProcessor` 本身就是一个有界队列，别再在外面套一层。

默认 `max_queue_size=2048`、`schedule_delay=5000ms`，中小流量够用；我们高锋期把它调到 8192 / 2000ms。

采样必须和本地日志对齐，否则你会遇到"日志有、Trace 没有"的诡异现象。

做法是在入口用 `trace_id` 做 head-based 采样，10% 全量导出，剩下 90% 只在 `status=error` 时补报。

```json
{
  "name": "llm.chat",
  "kind": "CLIENT",
  "traceId": "5f2c1e9a8b7d4c3e",
  "attributes": {
    "gen_ai.system": "openai",
    "gen_ai.request.model": "gpt-4o-mini",
    "gen_ai.usage.input_tokens": 812,
    "gen_ai.usage.output_tokens": 236,
    "app.pipeline": "nightly-batch",
    "app.sampled": false
  },
  "status": { "code": "ERROR" }
}
```

### 5.3 三类信号的关联

logs、metrics、traces 靠 `trace_id` 关联，日志里必须同时写 `trace_id` 和 `span_id`。

很多人只写 `trace_id`，结果在 Trace 详情页想跳到对应日志行时对不上具体 Span。

指标侧不要建高基数标签。`tenant_id` 有 4 万个值，放进 Prometheus 标签会把内存打爆。

我们的做法是：指标只按 `model` 和 `status` 聚合，下钻到租户靠 Trace 后端。

## 六、高效日志检索与故障复现

日志写得好不好，最终要看"出事时能不能三分钟内定位"。

我们给自己定的标准是：给定一个用户投诉时间点，三分钟内查出 `trace_id` 并看到完整调用链。

### 6.1 日志结构与检索维度

单行 JSON 是底线，多行 JSON 会让 `grep` 和 `jq` 同时失效。

检索维度我们固定三个：`trace_id`、`chain_name`、`status`。

按 `trace_id` 查是精确定位，按 `chain_name` 查是看某段链路整体健康度，按 `status` 查是捞错误样本。

文件按小时切分，命名 `trace-20261210-02.jsonl`，这样定位到时间点后能直接缩小到单文件。

单机文件方案撑到日活百万调用就开始吃力。`grep` 全量扫 4GB 日志要 40 秒，交互式排障基本不可用。

我们在日量超过 3GB 之后把它导进了 ClickHouse，一条 `trace_id` 查询从 40 秒降到 80 毫秒。

导入链路是 `Filebeat → Kafka → ClickHouse`，落表按天分区，`TTL` 设 30 天自动过期。

表结构刻意做得很窄，只保留检索维度，原始 JSON 仍留在文件里做二次取证。

这个分工很关键：ClickHouse 负责"找到是哪一条"，文件负责"看到完整内容"。

```sql
CREATE TABLE llm_trace (
  trace_id   String,
  chain_name LowCardinality(String),
  status     LowCardinality(String),
  prompt_tok UInt32,
  compl_tok  UInt32,
  total_ms   UInt32,
  ts         DateTime64(3)
) ENGINE = MergeTree
PARTITION BY toYYYYMMDD(ts)
ORDER BY (chain_name, ts)
TTL ts + INTERVAL 30 DAY;
```

字段全部用 `LowCardinality` 包裹，`chain_name` 的基数只有二十来个，压缩率能到 40 倍。

`ORDER BY (chain_name, ts)` 的顺序不能反。反过来写，按链路的范围查询会变成全表扫。

### 6.2 复现脚本如何编写

复现的核心是把日志里的参数原样重放，不要靠人脑回忆。

我们从日志里抽 `chain_name`、输入文本哈希、模型名和温度，写成一个最小 `config` 再跑一遍。

```bash
# 1) 定位到具体 trace
zcat /var/log/llm/trace-20261210-0*.gz | jq -c 'select(.trace_id=="5f2c1e9a8b7d4c3e")'

# 2) 统计某条链路的错误分布
jq -r 'select(.status!="ok") | .chain_name' trace-20261210-02.jsonl | sort | uniq -c | sort -rn

# 3) 看 P99 耗时最高的十个 run
jq -r '[.total_ms, .chain_name, .run_id] | @tsv' trace-20261210-02.jsonl | sort -rn | head -10
```

第二条命令我们每周跑一次，能提前发现正在劣化的链路，比等告警快得多。

```python
# replay.py：从日志还原一次调用
import json
from langchain_openai import ChatOpenAI

rec = json.loads(open("sample.jsonl").readline())
llm = ChatOpenAI(model=rec["model"], temperature=rec["temperature"])
out = llm.invoke(rec["prompt_sha_text"])   # 用原始 prompt 文本，不用哈希
print(out.content[:200])
```

严格说复现要求 `temperature=0`，否则只能验证"大致相同"，不能验证"完全一致"。

我们的经验是：`temperature>0` 的链路，复现脚本只用来验证不崩，不用来对比输出文本。

## 七、压测数据与容量规划建议

这套方案上线前必须压一遍。我们压了四轮，每轮都能抓到新问题。

### 7.1 压测方法与指标

用固定 200 并发、10 分钟时长，观察四个指标：回调 P99 耗时、队列水位峰值、丢弃条数、落盘延迟。

回调 P99 必须在 0.2ms 以内。超过就说明回调里还有隐藏 IO。

队列水位峰值不能长期贴 100%，否则说明容量算小了，或者消费者被别的东西拖慢。

落盘延迟指从 `offer` 到实际写入文件的间隔，健康值 P99 小于 `flush_interval + 200ms`。

### 7.2 容量估算示例

按一天百万次调用、单条 600 字节算，原始体积 600MB，gzip 后约 90MB。

保留 30 天是 2.7GB，一台机器的本地盘完全放得下，不需要上对象存储。

如果是 Agent 场景，一次任务平均 12 次模型调用加 4 次工具调用，单条记录数要乘 16。

这时候日增量会到 16 倍，必须做采样，我们的实际采样率是 0.25，配合全量错误保留。

最后那个指标最容易被忽略。落盘延迟涨通常不是磁盘慢，而是消费者协程被 CPU 密集任务饿死了。

我们的解法是把消费者丢进独立线程，用 `asyncio.to_thread` 包一层，让它不抢事件循环的时间片。

改完之后落盘延迟 P99 从 3.2 秒降到 620 毫秒，队列水位峰值也从 96% 回落到 41%。

## 八、六个高频坑与上线检查清单

前面七章讲的是怎么搭，这一章讲的是别踩什么。

### 8.1 必须避开的六个坑

| 坑 | 现象 | 根因 | 对策 |
|---|---|---|---|
| 回调里 `logging.info` | P99 涨 30% | 同步 Handler 也走 IO | 改异步 Handler 或队列 |
| 无界队列 | 内存缓慢上涨至 OOM | 只算吞吐不算延迟 | `maxsize` 必填 |
| `fsync` 每条 | 单条 4ms 以上 | 强制落块设备 | 批量刷 + 不 fsync |
| 关闭时不排空 | 每次发布丢一批 | 无 `atexit` / `SIGTERM` | 5 秒排空窗口 |
| 回调异常外抛 | 业务链随机失败 | 无外层 `try` | 捕获后只记不抛 |
| 高基数 Span 属性 | 后端内存打爆 | `tenant_id` 进标签 | 降为 Span 属性 |

还有一条不在表里的坑，比上面六个更容易被忽略：**截断策略**。

模型报错往往在输出末尾，只保留前 1.5KB 会把最关键的报错信息丢掉。

正确做法是头 1KB 加尾 0.5KB，中间打标记。

### 8.2 上线前检查清单

| 检查项 | 通过标准 | 验证方式 |
|---|---|---|
| 队列有界 | `maxsize` 非 None | 读配置 |
| 回调耗时 | P99 ≤ 0.2ms | 压测埋点 |
| 批量刷盘 | 200 条或 500ms | 观察落盘延迟 |
| 丢弃可观测 | `dropped` 有指标 | 压测人为打满 |
| 关闭排空 | 尾批不丢 | `kill -TERM` 验证 |
| 异常隔离 | 回调不抛异常 | 故意注入错误 |
| 字段完整 | 十一字段齐全 | 抽样 100 条 |
| Trace 对齐 | 采样率一致 | 对比日志与后端 |

八项全部通过再上线，我们靠这张表拦下过两次事故。

清单之外还有一条软性要求：**每个季度回放一次历史日志**。

我们每季度抽 200 条老日志跑一次解析，专门用来验证字段有没有被悄悄改掉。

有一次上游把 `token_usage` 改成 `usage`，解析脚本没报错，只是所有词元字段静默变成了 0。

这种静默失败比直接崩溃更难发现，只能靠定期回放兜住。

最后补一句经验：这套东西的复杂度不在代码，在**参数**。

队列容量、批大小、刷盘间隔、采样率、水位阈值，五个数字决定了它能不能扛住真实流量。

我的建议是先按本文数值起步，压测一轮再调，而且一次只调一个数字。

多参数同时调，你永远不知道是哪个起了作用。这也是我们最早那版反复回滚的根本原因。
