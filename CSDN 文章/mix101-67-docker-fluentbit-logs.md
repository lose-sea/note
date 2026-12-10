# Docker 容器日志采集实战：Fluent Bit

> 凌晨两点告警：一台跑着 46 个容器的节点，`/var/lib/docker` 只剩 300 MB 可用。
> `du` 一跑，八成空间都被 `*-json.log` 吃掉了。更难受的是，真正要看的那段 Java 堆栈，被切成了四十多行碎片，`grep Exception` 只捞回一行孤零零的类名。
> 这篇文章把那次改造的完整路径写出来：采集链路、多行合并、字段结构化、缓冲续传、成本压缩，以及踩过的坑。

## 一、事故复盘：日志把磁盘写满

那台机器是订单服务的计算节点，上面 46 个容器，平均每个容器跑了 11 天没有重启。

`docker system df` 当时显示"空间健康"，因为这条命令只统计镜像、容器层和卷，压根不看 `json-file` 日志。

我一开始也被它骗了半分钟，直到 `du -sh /var/lib/docker/*` 把真相摆出来：`containers/` 目录 78 GB，其中 62 GB 是日志文件。

### 1.1 事故现场的四个信号

按时间顺序，当时能观测到的四个信号是这些：

1. `df -h` 显示根分区 96%，但 `docker system df` 只有 41%；
2. 单个 `order-svc` 容器的 `-json.log` 达到 19 GB，写入速率约 1.1 MB/s；
3. `docker logs --tail 100` 要等 3 秒以上，`docker logs` 直接超时；
4. 采集侧（当时用的是 Logstash）队列积压 2.4 万条，CPU 打满两个核。

这几个信号组合起来就很清楚了：日志既没限大小，也没人真正采走，全压在本地磁盘上。

顺带说一句，节点被写满之后最先崩的往往不是业务，而是 kubelet 的镜像回收循环，它连临时目录都写不进去，最后整台机器进入 NotReady。

### 1.2 默认驱动的三个隐形值

`json-file` 之所以能把磁盘写穿，是因为它有三个默认值对生产环境极不友好。

第一，`max-size` 默认是 `-1`，也就是不限制，文件会一直追加。

第二，`max-file` 默认是 `1`，即使你配了 `max-size`，也只保留一个文件，滚动等于没滚动。

第三，日志文件位置固定在 `/var/lib/docker/containers/<id>/<id>-json.log`，容器删了它才走，容器活了多久它就长了多久。

看一眼就知道问题在哪：

```bash
# 定位是谁在吃磁盘
docker info --format '{{.Driver}} {{.LoggingDriver}}'
du -sh /var/lib/docker/containers/* | sort -rh | head -5
find /var/lib/docker/containers -name '*-json.log' -size +1G -printf '%s %p\n'
# 看单个容器的日志参数：max-size 为空表示不限
docker inspect -f '{{.HostConfig.LogConfig}}' order-svc-1
```

输出里 `{"Type":"json-file","Config":{}}` 就代表两个默认值全在用，属于等着出事的状态。

如果你看到的是 `"max-size":"50m"` 却仍然爆盘，多半是 `max-file` 漏了，滚动之后旧文件没被清掉。

### 1.3 紧急止血做了什么

止血分三步，顺序不能反，先保磁盘再保证据。

截断前我们先 `docker cp` 出最近 200 MB 的日志留档，多花 20 秒，但避免事后完全无据可查。

然后才动手：先把最肥的三个容器本地日志截断到 0，避免节点被驱逐；再把 `log-opts` 改成 `max-size=50m`、`max-file=3`，让单个容器最多占 150 MB；最后才去补采集链路。

| 措施 | 生效范围 | 耗时 | 副作用 |
| --- | --- | --- | --- |
| `truncate -s 0` 日志文件 | 单节点立即生效 | 2 秒 | 历史日志丢失 |
| 改 `log-opts` 重建容器 | 新容器生效 | 8 分钟 | 需滚动重启 |
| 仅靠采集侧限速 | 不影响磁盘 | 0 | 治不了本地膨胀 |

这里有个容易忽略的点：`log-opts` 是容器创建时固化进 `HostConfig` 的，改 `daemon.json` 后已有容器必须重建才会采用新值。

所以我们后来直接把 `daemon.json` 的默认项写死，新起的容器天然带限制，不再依赖谁记得加参数。

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "50m",
    "max-file": "3"
  }
}
```

保留 `json-file` 而不是换成 `local` 驱动，是我们做的一个取舍：`local` 更省空间，但会破坏 `docker logs` 的部分行为和 `tail` 采集的兼容性，运维习惯也要跟着改。

## 二、采集链路与解析模型全解

止血之后是重构。原链路是每个节点跑一个 Logstash，JVM 常驻 1.2 GB 内存，延迟 4～9 秒，节点一多就开始互相拖。

换成 Fluent Bit 的核心动机只有一个：它用 C 写，常驻内存 30～50 MB，够我们在一台 8 GB 的节点上多塞几十个容器。

### 2.1 采集链路的四段式

Fluent Bit 的配置只有四类插件，理解成流水线就不会乱。

输入取容器日志文件，解析器把文本切成结构化记录，过滤器改字段，输出送去后端；中间的缓冲是这三步的公共地基。

这四段都可以单独启停，排障时最省事的做法是把输出临时换成一个 `stdout` 插件，链路通不通一眼就能看出来，不用跑到后端翻索引。

```mermaid
flowchart LR
  A["容器 stdout/stderr"] --> B["tail input<br/>containers/*/*-json.log"]
  B --> C["parser: docker<br/>拆出 log/stream/time"]
  C --> D["filter<br/>multiline + lua + grep"]
  D --> E["buffer<br/>filesystem 4G"]
  E --> F["output: ES / Kafka / Loki"]
```

注意 `tail` 读的是文件而不是容器 socket，所以它天生就是"事后采集"，节点崩溃前的最后几行有可能还没刷盘。

### 2.2 tag 路由到底怎么配

tag 是 Fluent Bit 的路由键，输出端靠 `match` 匹配 tag，写错一位就静默丢数据。

我们的约定是 `docker.<env>.<service>`，比如 `docker.prod.order-svc`，好处是输出端可以按环境和业务分别投递。

`parser: docker` 负责把外层 JSON 拆成 `log`、`stream`、`time` 三个字段，这一步几乎是零成本的，一定要开。

tag 建议带上环境和服务名，如果只用容器 ID 做 tag，输出端永远写不出可读的路由规则。改 tag 属于改配置，必须和输出端一起发布，否则会出现一段只见采集不见落地的时间窗。

### 2.3 一个最小可跑配置

下面这份是去掉花活之后的骨架，可以直接跑起来对照日志看效果：

```yaml
service:
  flush: 1
  log_level: info
  storage.path: /var/lib/fluent-bit
pipeline:
  inputs:
    - name: tail
      path: /var/lib/docker/containers/*/*-json.log
      tag: docker.*
      parser: docker
      read_from_head: false
      multiline.parser: java_stack
  outputs:
    - name: stdout
      match: docker.*
```

`flush: 1` 是段级刷新间隔，单位秒；调大能省 CPU，但会拉高延迟。我们用 1 秒，日志从产生到可查中位延迟 1.8 秒。

`flush: 1` 之外的另一个细节是 `grace` 参数，它决定退出前等多久把缓冲刷完，默认 1 秒偏短，我们改成 5 秒。

`read_from_head: false` 很关键，首次启动不回头读历史文件，否则一个 19 GB 的旧日志会把内存和网络同时打满。

## 三、多行日志合并的真实难点

多行合并是容器日志最典型的坑，也是我们花时间最多的一块。

Java 异常栈、Python traceback、Go panic，在 stdout 里都是"一行一条写入"，采集侧看到的是一堆互不相干的记录。

### 3.1 栈信息为什么被切碎

`json-file` 驱动对每行都包一层 JSON，`log` 字段里带 `\n`，`tail` 再按换行切一次，于是一条异常变成四十多条记录。

更细一层的原因在 `json-file` 的包装方式：它把每行应用输出塞进一个 JSON 对象，`log` 字段里保留原始换行符，`tail` 解析时按行读，看到的就是一行一条。

后果不只是难看：每条碎片都被当成独立日志计费、建索引、参与聚合，成本直接翻倍。

我们线上统计过，`order-svc` 的原始记录里 63% 是堆栈碎片，真正的业务日志不到四成。

### 3.2 用 parser 合并上下文

Fluent Bit 的 multiline 用状态机描述"什么行属于同一条记录"，配好之后碎片会合成一条。

```yaml
multiline:
  - name: java_stack
    type: regex
    flush_timeout: 2
    rules:
      - state: start_state
        regex: '/^\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}/'
        next_state: cont
      - state: cont
        regex: '/^\s+at |^Caused by:|^\.\.\. \d+ more/'
        next_state: cont
```

第一条规则定义"像时间戳开头的是新记录"，第二条定义"缩进加 at、Caused by、... more 都算续行"，其余行会落回 `start_state` 重新起头。

`flush_timeout: 2` 是合并窗口，超时就先推出去。这个值不能大，我们试过 5 秒，结果一批日志要等 5 秒才可见，排障时非常难受。

### 3.3 时序错位的处理

合并之后有个副作用：整条记录的 `time` 取自首行，如果你用采集时间做时间戳，堆栈末尾的时间就对不上。

我们的做法是保留两层时间：`time` 用应用打印的时间，`ingest_ts` 记采集时间，查询时按前者排序、按后者做新鲜度判断。

| 时间字段 | 来源 | 用途 | 注意 |
| --- | --- | --- | --- |
| `time` | 应用日志前缀 | 排序、聚合 | 依赖格式严格 |
| `ingest_ts` | 采集侧时间戳 | 新鲜度、延迟告警 | 不受应用时区影响 |
| `@timestamp` | ES 入库时间 | 索引滚动 | 不用于业务判断 |

如果应用日志里根本没有时间前缀，就别硬套 multiline 的第一条规则，否则每条都以时间开头会让合并永远命中同一个状态。

另外要盯住时区：应用打印本地时间不带时区，采集侧按 UTC 解析，两边差 8 小时，聚合图会整体错位一段，跨天时尤其明显。

## 四、字段解析与结构化落地

多行合并解决"一条记录长什么样"，字段解析解决"里面有什么"，两件事经常被混为一谈。

我们的目标是让下游只认 6 个字段：`service`、`env`、`level`、`msg`、`trace_id`、`ingest_ts`。

### 4.1 JSON 解析的三个开关

`parser: docker` 之后，`log` 字段还是一条字符串，需要二次解析。

这里三个参数决定成败：`decode_field_as` 指定要解析的字段名，`time_key` 指定时间来源，`time_keep` 决定是否保留原始时间字段。

还有一个隐形开关是 `decode_field_as` 选 `json` 还是 `logfmt`，前者要求整段合法，后者按 `k=v` 拆分，混用会让一批记录解析失败并原样落到后端。

配置里最容易错的是 `time_key` 指向了不存在的字段，Fluent Bit 不会报错，只会悄悄用当前时间，于是所有日志时间都成了"现在"。

### 4.2 用 Lua 补齐字段

有些字段只能算出来，比如从 pod 名反推服务名、从消息里猜日志级别，用一个短小的 Lua 过滤器最省事。

```lua
function enrich(tag, ts, record)
  local pod = record["pod"] or ""
  record["service"] = pod:match("^([%w%-]+)%-%d") or "unknown"
  record["env"] = os.getenv("ENV") or "prod"
  record["ingest_ts"] = ts
  if record["level"] == nil then
    record["level"] = record["log"]:match("%s(ERROR|WARN|INFO)%s") or "INFO"
  end
  return 1, ts, record
end
```

这段脚本单次执行在 40 微秒量级，单个节点每秒 3 万条也扛得住；但一定要避免在这里做外部请求或正则回溯，那会把整条流水线卡住。

另一条经验是别在 Lua 里拼大对象，GC 抖动会直接反映到采集延迟上。，单个节点每秒 3 万条也没问题；但一定要避免在这里做外部请求或正则回溯，那会让整条流水线卡住。

### 4.3 打平嵌套与限深

ES 对过深的嵌套字段不友好，`a.b.c.d.e` 这种结构会让 mapping 爆炸。

我们的规则是嵌套最多两层，超出的直接打平成 `parent_child` 形式，同时把 `map` 类型的自由字段降到最低。

```json
{
  "service": "order-svc",
  "env": "prod",
  "level": "ERROR",
  "msg": "java.lang.NullPointerException at Order.load(Order.java:88)",
  "trace_id": "9f2c41a7",
  "ingest_ts": 1765320847.812
}
```

字段收敛还有一个笨办法：给 `msg` 加长度上限，超过 2 KB 的部分截断并打标记，这一条让索引体积又降了 9%。

结构化之后，同样的检索条件 `service:order-svc AND level:ERROR` 命中记录从 4.1 万条降到 1,700 条，索引体积降了 58%。

## 五、缓冲机制与断点续传原理

日志链路最怕的不是慢，是丢。慢可以告警，丢了你连丢了什么都不知道。

Fluent Bit 的缓冲正是为此存在，但默认是内存缓冲，重启即失，必须显式改成文件缓冲。

### 5.1 内存与文件缓冲取舍

`storage.type` 有两个值：`memory` 和 `filesystem`。

内存缓冲吞吐高、延迟低，但进程一挂全部清空；文件缓冲写到磁盘，能跨重启恢复，代价是多一次磁盘写入和一点 fsync 抖动。

我们的选择是"输入走内存、输出走文件"：输入侧丢了可以重读文件，输出侧丢了就是真丢。

代价具体是多少？实测在同样 3 万条/秒写入下，文件缓冲 CPU 多 4%，P99 延迟多 300 毫秒，换来重启不丢数据，这笔账很划算。

### 5.2 断点续传靠什么

续传依赖两样东西：`storage.path` 指定的目录，以及 `db` 文件里记录的文件偏移量。

`tail` 会定期把读到哪个 inode、哪个偏移写进 `tail.db`，重启后从断点继续，不会重复也不会跳段。

所以 `storage.path` 必须放在持久卷上，放在容器的可写层里，容器一重建就白搭。我们踩过这个坑，一次滚动更新丢了 6 分钟日志。

`tail.db` 本身也可能损坏，节点非正常断电后读不出来时，Fluent Bit 会从头读过，结果是重复采集，所以 tag 里带上节点名便于事后去重。

```yaml
service:
  storage.path: /var/lib/fluent-bit
  storage.sync: normal
  storage.max_chunks_up: 128
outputs:
  - name: es
    match: docker.*
    storage.total_limit_size: 4G
    retry_limit: false
```

`storage.sync: normal` 只在关键时刻 sync，比 `full` 省 IO；`retry_limit: false` 表示无限重试，配合缓冲上限使用，宁可丢最老的也不丢最新的。

### 5.3 队列堵塞的观察点

堵塞时最先涨的不是错误数，而是 `fluent_bit_storage_used_chunks`。

我们的阈值是 `used_chunks / max_chunks_up > 0.7` 就告警，因为到了这个水位，再涨就可能触发"丢弃最旧 chunk"。

还有一个信号是 `output_retries_total` 的增速，如果它持续为正而 `errors_total` 为 0，说明后端在限流而不是报错。

## 六、日志保留策略与成本测算

改造前我们每月日志存储账单 4,300 元，改造后 1,740 元，降了 59%，靠的不是砍功能，而是分层与去重。

### 6.1 三层保留与分冷热

保留策略按用途切三层，而不是一刀切 30 天。

热层 3 天，放在 SSD 上的 ES 热节点，供排障用；温层 30 天，放普通磁盘，供周报和趋势分析；冷层 180 天，只留 `level >= WARN` 的记录做审计。

冷层的落地方式是对象存储加生命周期规则，查询前要先解冻，单次解冻通常几分钟，它只适合审计与事后追责。

`level=INFO` 且无 `trace_id` 的记录，我们只保留 7 天，这类记录占了总量 71%，删掉对排障几乎无影响。

### 6.2 成本怎么算才不虚

按"每 GB 每日成本"算，比按月租算更能指导决策，因为它把副本数和索引开销也算进去了。

| 方案 | 单 GB 日成本 | 30 天保留 | 可查性 |
| --- | --- | --- | --- |
| 全量 ES 三副本 | 0.32 元 | 高 | 全字段可查 |
| 热温分层两副本 | 0.14 元 | 中 | 热层全字段 |
| 对象存储归档 | 0.021 元 | 低 | 需解冻 |

算成本时别漏了副本和索引：一份日志在 ES 里通常是 1 份原始加 1 到 2 份副本，再加正排倒排索引，实际占用是原始体积的 1.6 到 2.1 倍。

按每天 46 GB 增量算，全量方案月成本约 441 元，分层方案 193 元，差额主要来自副本数与索引分片。

### 6.3 采样与降级策略

采样不是随机丢，而是分层采样：`ERROR` 全留，`WARN` 留 50%，`INFO` 留 10% 但保留所有带 `trace_id` 的。

采样比例要写进文档并纳入配置管理，否则半年后没人说得清 10% 究竟覆盖了哪些服务。

降级要预演。我们在压测环境故意把 ES 打满，验证了三件事：缓冲能顶 4 小时、丢弃策略只影响 `INFO`、告警能在 90 秒内触发。

```bash
#!/usr/bin/env bash
# 本地日志兜底：容器日志超 200M 就地截断
for f in $(find /var/lib/docker/containers -name '*-json.log'); do
  if [ "$(stat -c%s "$f")" -gt $((200*1024*1024)) ]; then
    truncate -s 0 "$f"
  fi
done
# 采集侧滚动：热索引超过 50G 或 1 天就翻新
curl -s -XPOST 'https://es.internal/logs-prod-*/_rollover'
```

这个脚本每小时跑一次，它和 `max-size` 是双保险：参数被人改错时，兜底脚本还能拦住磁盘爆炸。

## 七、可观测性与告警阈值设计

日志系统本身也要被观测，否则它挂了你只会收到业务侧的"查询超时"。

我们只盯五个指标，多了反而没人看。

### 7.1 必看的五个指标

输入速率、输出错误数、重试增速、缓冲水位、端到端延迟，这五个覆盖了 95% 的故障场景。

它们要落在同一张看板上，按节点和应用两个维度下钻；否则告警来了还得现查是哪台机器出的问题。

前四个 Fluent Bit 自带，延迟需要自己算：在应用侧打 `ingest_ts`，在查询侧拿 `@timestamp` 相减。

```text
fluent_bit_output_errors_total{name="es"}      0
fluent_bit_output_retries_total{name="es"}   17
fluent_bit_output_dropped_total{name="es"}    0
fluent_bit_input_bytes_total{name="tail"}   9.4e9
fluent_bit_storage_used_bytes{name="es"}    1.1e9
fluent_bit_storage_used_chunks{name="es"}      42
```

`dropped_total` 是唯一一条"绝不允许增长"的指标，它一旦非零，说明已经发生了不可恢复的丢失。

### 7.2 告警阈值的取法

阈值不要照抄，要用自己链路的历史分位数来定。

我们用 7 天的 P99 作为基线：延迟 P99 是 4.2 秒，阈值设 8 秒；缓冲水位常态 0.35，阈值设 0.7；重试增速常态 0.2/s，阈值设 3/s。

基线要每周重算一次，业务量翻倍之后，老的 P99 立刻失真，阈值也就跟着失效。

告警要分级：延迟和重试走工单，`dropped_total > 0` 和缓冲水位 > 0.9 直接打电话。

### 7.3 排障的固定顺序

出问题按固定顺序看，能省掉一半瞎猜：先看输入有没有数据，再看 tag 对不对，然后看缓冲水位，最后看后端健康。

还有一条过来人的经验：先抓 20 条 `stdout` 原始输出下来看，比盯着后端索引猜要快得多。

这个顺序来自"链路从前往后"的原则，越靠前的问题影响面越大，也越容易被忽略。

## 八、六个高频坑与上线清单

最后把这套链路跑下来踩过的坑和上线检查项整理成两张表，照着做能少走不少弯路。

### 8.1 六个高频坑的复盘

| 坑 | 现象 | 根因 | 处置 |
| --- | --- | --- | --- |
| 日志文件无限增长 | 磁盘告警 | `max-size` 未设 | 改 daemon.json 并重建 |
| 堆栈被切碎 | 检索命中碎片 | 未配 multiline | 加状态机 parser |
| 时间全部相同 | 时间排序错乱 | `time_key` 不存在 | 核对字段名 |
| 重启丢日志 | 断点处空白 | 缓冲在内存 | 改 filesystem |
| tag 不匹配 | 后端无数据 | `match` 写错一位 | 用 `stdout` 先验证 |
| 索引爆炸 | 分片数飙升 | 嵌套过深或字段过多 | 打平并收敛字段 |

这张表一张讲原因，一张讲验收，建议直接贴进上线工单，逐条勾掉。

最常见的其实是第五个：`match: docker.*` 写成了 `match: docker*`，语法上都合法，但语义不同，前者按段匹配，后者是 glob 前缀，一旦写混，输出端就静默不投递。

第六个坑在高峰期才暴露：每来一个新服务就多一个字段，mapping 从 120 个字段涨到 900 个，分片数跟着涨，最后写入被限流。

### 8.2 上线前检查清单

| 检查项 | 通过标准 | 验证方式 |
| --- | --- | --- |
| 本地日志限额 | `max-size` 与 `max-file` 均非空 | `docker inspect` 回读 |
| 缓冲落盘 | `storage.path` 在持久卷 | 重启后查 `tail.db` |
| 多行合并 | 一条异常对应一条记录 | 造一条栈日志 |
| 字段完整性 | 6 个标准字段齐全 | `stdout` 插件抽查 |
| 缓冲上限 | `total_limit_size` 按磁盘 20% 设置 | 压测打满验证 |
| 告警生效 | 5 个指标均有阈值 | 手动触发一次 |
| 降级预演 | 后端不可用时丢最旧 | 断开后端 10 分钟 |

清单里最容易被跳过的是最后一项，但它恰恰决定了"出事时是丢最老的还是丢最新的"。

演练时把告警通道一起验一遍，我们出过链路正常但告警发不出去的事，原因是规则依赖的指标名悄悄改了前缀。

我们要求每个新集群上线前必须做一次断网演练，把后端地址改成一个不存在的域名，观察 10 分钟内 `dropped_total` 是否保持为 0、恢复后是否自动补发。

做到这一步，日志链路才算真正可交付；否则它只是一个"平时看起来在跑"的组件。
