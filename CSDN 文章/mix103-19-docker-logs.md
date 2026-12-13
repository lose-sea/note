# Docker 日志收集实战：从 json-file 到 Loki 的演进

> 凌晨 1 点 47 分，磁盘告警把我从梦里拽起来：一台 4C8G 的测试机，`/var/lib/docker` 分区用量冲到 92%。
> 登录上去一查，元凶是一个 2.1GB 的 `json.log`，而 `docker logs` 面对它几乎等于没有检索能力。
> 那晚之后，我把公司全部容器的日志链路重写了一遍。这篇实战笔记，就是 json-file 到 Loki 的完整演进记录。如果你正被磁盘告警、查不到日志、容器一删全没这几件事折磨，这篇应该能帮你把链路一次搭对。

做了三年容器运维，我最怕的不是服务挂，而是服务挂了以后**看不到现场**。Docker 默认的日志方案设计得足够简单：应用写 stdout，守护进程负责接住。但「接住」不等于「管好」，轮转、检索、归档这些脏活，它一个都没替你干。

这篇文章按真实的时间线展开：先讲 json-file 驱动的落盘与轮转，再讲 docker logs 的隐藏缺陷，接着用 Fluentd 做统一转发层，最后自建 Loki 完成存储检索。每段都配了当年的故障场景、具体数字和取舍判断，希望你能少踩我踩过的坑。

## 一、容器日志为什么这么难收集

先看原始形态。应用根本不关心日志写去哪，只要把内容打到 stdout/stderr，Docker 就自动接管：写入文件、交给日志驱动、附带元数据。这一切对业务进程完全透明，但也意味着路径、格式、轮转策略全部由守护进程说了算。

我接手的第一套生产系统一共 12 台服务器、38 个容器。镜像五花八门：后端是 Spring Boot，网关是 Node.js，还有一堆 Python 定时任务。打日志的习惯更是天差地别，log4j2、console.log、print 函数混着来。

表面上看谁都能打日志，真到排查那天才发现处处是坑。难点归纳起来就三点。

第一，日志与容器生命周期强绑定。容器一删，`/var/lib/docker/containers` 下对应文件跟着清理，日志随容器陪葬。编排系统半夜自动重启容器，排障时连个残骸都找不到。

第二，多实例天然分散。同一套服务分布在多个节点，各写各的文件。出问题时只能挨个 SSH 登录，用 grep 在大文件里大海捞针，效率低到令人绝望。

第三，格式不统一。有的单行，有的多行堆栈，有的自带 ANSI 颜色码。采集端稍不留神就解析错位，时间戳还常常混着 UTC 和东八区。

三种主流栈的日志差异，我整理成一张表，采集配置动工之前必须先看明白：

| 技术栈 | 常见输出方式 | 时间格式 | 采集时易踩的坑 |
| ------ | ------------ | -------- | -------------- |
| Java/Spring | log4j2 单行+堆栈 | 东八区本地时间 | 堆栈跨多行难合并 |
| Node.js | console.log | ISO UTC | 对象无结构化字段 |
| Python | print/logging | 本地时间 | print 不刷缓冲丢行 |

这表不是摆设。我第一版采集配置照抄网上模板，结果 Java 服务的堆栈被拆成 200 多条碎片，Node 服务的 JSON 对象被当普通字符串，Python 定时任务的日志干脆丢了前两行。后来才明白：采集配置必须先对齐应用的真实输出，而不是反过来。

当时能用的开源方案不少，但落地各有局限：journald 只能收宿主机视角的文件，gelf 要额外养 Graylog 集群，ELK 三件套对 4C8G 的小环境又太重。我最终选定的组合放在第四节展开，这里先记住一条原则：方案没有最好，只有最匹配。

一句话总结：Docker 只负责「接住」日志，从没承诺替你「管好」日志。真正的问题，从写入那一刻才刚刚开始。

## 二、json-file 驱动怎么落盘轮转

### 2.1 日志文件长什么样

json-file 是 Docker 默认的日志驱动。它把容器 stdout 的每一行包装成一个 JSON 对象，按行追加到宿主机的一个固定文件里，路径长这样：

`/var/lib/docker/containers/<容器ID>/<容器ID>-json.log`

一条典型的记录长这样：

```json
{"log":"2026-11-20 14:03:21.482 INFO  [http-nio-8080-exec-7] c.d.s.OrderService : order created, id=88231\n","stream":"stdout","time":"2026-11-20T14:03:21.482935478Z"}
```

注意三个字段：`log` 是正文，`stream` 标记 stdout 还是 stderr，`time` 是容器内时间戳。其中时间默认是 UTC，很多团队在这一步就埋下了时区错乱的雷。

关键细节在结尾的 `\n`：json 驱动按「输出行」切分，而非按「逻辑日志」切分。一个 Java 异常堆栈 30 行，落在文件里就是 30 条独立 JSON，上下文的关联全靠人工脑补。

想确认当前容器用哪个驱动，一条命令就能查清楚：

```bash
docker inspect --format '{{.HostConfig.LogConfig.Type}}' order-service
# 输出：json-file
docker inspect --format '{{.LogPath}}' order-service
# 输出：/var/lib/docker/containers/9f2a.../9f2a...-json.log
ls -lh $(docker inspect --format '{{.LogPath}}' order-service)
```

这套设计初看没毛病，但问题藏在两个默认值里：**不轮转**、**按行存冗余字段**。先看轮转。

### 2.2 轮转机制怎么触发

json-file 不是没有轮转，而是默认不开启。`max-size` 和 `max-file` 全靠你在 `daemon.json` 里显式配置，不配置就等于无限增长。

我踩的第一个雷就发生在这：某内部系统的调试日志开了 debug 级别，两天没人管，单个 json.log 长到 2.1GB，把 40GB 数据盘顶到 92%。想删文件释放空间？容器还开着，删了照样疯长；想直接删容器？日志全没，等于自断后路。

| 参数 | 默认值 | 建议值 | 作用说明 |
| ---- | ------ | ------ | -------- |
| max-size | 无限制 | 50m | 单文件到达阈值即轮转 |
| max-file | 1 | 5 | 最多保留几个轮转文件 |
| compress | false | true | 轮转文件是否 gzip 压缩 |
| mode | blocking | non-blocking | 文件写满时是否阻塞应用 |

这里有个容易看走眼的点：`max-file` 内的文件加起来才是总量上限，不是每个文件独立计算。`max-size=50m`、`max-file=5`、`compress=true` 的组合，峰值占用约 250MB，gzip 之后通常能再省 60% 的磁盘。

配置要落在 `/etc/docker/daemon.json`，改完必须重启 dockerd，而且**只对新建容器生效**。存量容器必须重建才会套用新参数，这个坑无数人栽过，包括我。

### 2.3 轮转参数怎么配最稳

在动 Loki 之前，先把轮转配好，这是成本最低、见效最快的止血操作。我的 `daemon.json` 长这样：

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "50m",
    "max-file": "5",
    "compress": "true",
    "mode": "non-blocking",
    "max-buffer-size": "4m"
  }
}
```

参数解读看三个重点就够。第一个 `max-size=50m`：再小文件碎片多、轮转频繁、IO 开销大；再大单文件难检索、难上传。第二个 `max-file=5`：50m 乘以 5 正好覆盖「诊断 + 归档」两个窗口。第三个 `mode=non-blocking`：默认的 blocking 模式下磁盘一抖，应用写 stdout 就会被卡住，你看到的现象是接口变慢，病根却在日志侧，极易误诊。

改完别急着重启，先校验 JSON 语法，再平滑重载：

```bash
docker run --rm -v /etc/docker:/etc/docker:ro alpine \
  python3 -c "import json;json.load(open('/etc/docker/daemon.json'))"
systemctl reload docker
docker inspect --format '{{.HostConfig.LogConfig}}' $(docker ps -q) | head -3
```

注意 `systemctl reload` 不会重建任何容器，存量容器依旧顶着旧参数裸奔。要让新参数生效，只能逐个重建或等滚动发布。而这个「重建才能生效」的机制，恰好成了我切 Fluentd 的契机：既然重建一次躲不掉，不如把日志链路一起换了。

## 三、docker logs 命令的隐藏缺陷

定位问题时，`docker logs` 是最顺手的工具，连参数都不用记太多：

```bash
docker logs --tail 200 order-service              # 只看末尾 200 行
docker logs -f --since 10m order-service          # 跟随后 10 分钟
docker logs --since "2026-11-20T14:00:00" order-service
```

但拿到生产排障现场，它有三个硬伤。

硬伤一：没有全文检索能力。文件超过 100MB 以后，`docker logs` 配上 grep 翻日志，既慢又痛苦，JSON 转义后的反斜杠和 `\n` 让输出根本没法看。

硬伤二：多行堆栈被彻底拆散。前面说过，json 文件里 30 行的堆栈是 30 条记录，`docker logs` 原样吐回来，你在终端里看到的是 30 行分散且失真的草稿。

硬伤三：容器重建即丢失。只要容器被删，文件跟着没。编排系统一旦自动重启容器，崩溃前最后几十分钟的现场直接蒸发。

一次真实事故：凌晨容器 OOM 被杀，等我 SSH 上去，容器早被新副本顶替，旧日志文件只剩重启后的内容，崩溃前 20 分钟的所有输出全部丢失。原因只有一个：**没人做日志外置**。

被低估的还有大文件 grep。生产上一段 1.5GB 的 json.log，`docker logs` 加管道 grep 一个关键字，慢的时候要 40 秒起步，命中的行还以 `{\"log\":\"...` 的原始形态呈现，看着像乱码。排查现场每一分钟都烧钱，这种体验令人绝望。

`--details`、`--timestamps` 这些隐藏参数我也用过，能带出额外字段和时间戳，但在大文件面前全是杯水车薪，治标不治本。

结论很直接：`docker logs` 只配做开发联调，不能作为生产排障的唯一手段。它连「日志是资产」这句话的第一步都迈不出去。

除了定位能力差，`docker logs` 还有一个被忽略的资源问题：它读取的是未压缩的原文件，每次执行都要把整个文件扫一遍。5 个轮转文件加起来 250MB 时，一次 `--since 2h` 的查询就能把磁盘读满，跟其他业务抢 IO。我会习惯在低峰期批量跑历史检索，高峰期一律走 Loki，这算是个不成文的守则。

对个人开发者来说，单机几个容器、日志量一天不到 1GB，`docker logs` 加 `max-size` 轮转完全够用，没必要上完整链路。但一旦跨过三台服务器、容器超过二十个的临界点，人力检索的边际成本就会陡增，这时候引入统一采集就是性价比最高的选择。

## 四、用 Fluentd 统一采集容器日志

轮转只是止血，检索才是目的。市面上的采集方案我认真对比过一轮，结论在表里：

| 方案 | 多行处理 | 检索能力 | 运维成本 | 一句话评价 |
| ---- | -------- | -------- | -------- | ---------- |
| json-file + docker logs | 差 | 几乎没有 | 低 | 只配开发联调 |
| journald | 差 | 一般 | 中 | 宿主机日志混在一起 |
| gelf + graylog | 好 | 强 | 高 | 组件重、迁移成本大 |
| fluentd + Loki | 好 | 强 | 中 | 转发与存储分离 |
| fluent-bit + Loki | 中 | 强 | 低 | 单机轻量够用 |

我最终选了「Fluentd 转发 + Loki 存储检索」的组合。理由是两个组件各管一摊：Fluentd 负责多行合并与失败重试，Loki 只负责压索引与查询，职责清晰，出问题容易定位。

整体架构长这样：

```mermaid
flowchart LR
    A[应用容器] -->|stdout/stderr| B[json-file 落盘]
    B --> C[fluentd 采集转发]
    C -->|批量推送| D[Loki 存储检索]
    D --> E[Grafana 查询面板]
    B -.->|docker logs 兜底| F[应急排障入口]
```

Fluentd 侧用 `in_tail` 插件直接读 json-file 文件，配合 JSON 解析器把时间戳从字符串转成数值。只要文件还在，容器即使重建，日志依然续读不断档。

```text
<source>
  @type tail
  tag docker.order-service
  path /var/log/containers/order-service-*.log
  pos_file /var/log/td-agent/order-service.log.pos
  <parse>
    @type json
    time_key time
    time_format %Y-%m-%dT%H:%M:%S.%N%:z
  </parse>
</source>

<buffer tag,time>
  @type file
  path /var/log/td-agent/buffer
  flush_interval 5s
  retry_max_times 128
  retry_forever true
</buffer>
```

`pos_file` 是关键：它记录读到了文件的哪个偏移量，进程重启、容器重建都不影响续读。副作用是 pos 文件不能放临时目录，否则重启即丢，采集立刻产生重复或断档。

多行堆栈的处理一并交代：在 parse 层把 @type 换成 multiline，用 `format_firstline` 正则匹配堆栈起始行，就能把 30 行的异常堆栈并成一条完整记录，Grafana 里点开就是完整现场。正则写好后必须在测试环境用真实堆栈样本反复验证，我第一期环境就栽在这里，白搭了一个下午。

采集目录统一挂在 `/var/log/containers`，文件名里带容器名和命名空间，`in_tail` 的 path 用通配符即可覆盖所有副本。tag 写死服务名是偷懒但有效的做法，38 个容器的规模用固定 tag 完全够。

跑了一个月的数据：38 个容器、日均约 4GB 日志，fluentd 常驻内存 300MB 上下，转发延迟控制在 8 秒以内，每周重试次数个位数。这个量级完全扛得住。

顺带记录一个调参细节：flush_interval 从默认的 60s 压到 5s 后，Grafana 里日志的实时性从分钟级提升到秒级，代价是每批推送的条数变小，IO 压力略有上升。两者权衡我选了 5s，因为排障场景里多等一分钟都煎熬。推 Loki 的批次大小和频率，建议按自家查询习惯实测一轮再定。

## 五、自建 Loki 需要准备哪些组件

### 5.1 组件清单与端口规划

Loki 生态常见四件套：采集端（fluentd 或 promtail）、Loki 本体、Grafana 展示层、对象存储。小规模部署用单二进制模式就够了，存储落到本地文件系统，一个 compose 文件全部拉起。

| 组件 | 端口 | 核心职责 | 生产建议 |
| ---- | ---- | -------- | -------- |
| fluentd | 24224 | 采集与转发 | 与业务容器同宿部署 |
| loki | 3100 | 存储与索引 | 数据卷单独挂载 |
| grafana | 3000 | 查询与告警 | 前端加反向代理 |
| promtail | — | 备选采集端 | 与 fluentd 二选一 |

端口规划里我最看重的其实是数据卷。Loki 的索引分片和 chunks 都在本地，磁盘 IO 一旦被打满，查询会从毫秒级退化到秒级开外，故障排查直接变幻灯片。

磁盘预算我按日均 4GB 进量、保留 30 天粗算：chunks 约占 120GB（进量按原样存），索引占比约两成，再加轮转压缩的余量，500GB 数据盘能覆盖半年滚动窗口。算好再下单扩容，别等告警了才打补丁。

### 5.2 三分钟拉起完整服务

`docker-compose.yml` 我只写了最少的四块：

```yaml
services:
  loki:
    image: grafana/loki:3.2.1
    ports: ["3100:3100"]
    volumes:
      - ./loki-data:/loki
  fluentd:
    image: fluent/fluentd-kubernetes-daemonset:v1.16-debian-1
    volumes:
      - /var/log/containers:/var/log/containers:ro
  grafana:
    image: grafana/grafana:11.2.0
    ports: ["3000:3000"]
    environment:
      - GF_AUTH_ANONYMOUS_ENABLED=true
```

Loki 自身配置我保留最小集，够跑不折腾：

```yaml
auth_enabled: false
server:
  http_listen_port: 3100
common:
  path_prefix: /loki
  storage:
    filesystem:
      chunks_directory: /loki/chunks
      rules_directory: /loki/rules
schema_config:
  configs:
    - from: "2026-01-01"
      store: tsdb
      object_store: filesystem
      schema: v13
limits_config:
  retention_period: 720h
```

`retention_period: 720h` 即保留 30 天，这是运维侧最常见的折中：太短，排查窗口不够；太长，磁盘和索引都扛不住。配上前面 50m×5 的轮转，我这套 38 容器的环境，4C8G + 500GB 日志盘跑了半年，查询 P99 稳定在 200ms 以内。

这套 compose 第一次起来时我踩了个经典坑：fluentd 比 loki 先启动，日志推到 3100 端口直接被拒，failed to connect 刷了一屏幕。解法是在 compose 里给 fluentd 加 depends_on 和 healthcheck，我选了后者，第二天起日志链路一次都没断过。

Loki 的索引策略和 ES 完全不同：它只压标签，正文靠日志流扫描。代价是标签过多会把基数撑爆，所以标签设计要克制。我用 app、env、host 三个固定标签，其余都留给 LogQL 解析器按字段过滤，半年下来查询性能一直稳定。

## 六、json-file 迁移的平滑路径

### 6.1 先双写再平滑切流

迁移最大的风险是「切过去就回不来」。我当时的策略是**双写三个工作日**：Fluentd 链路与旧的 docker logs 排查路径并行，两边独立工作，确认查询结果一致后再把入口全面切到 Grafana。

具体分四步走。

第一步，Loki 与 Grafana 先行上线，空跑一天观察稳定性，重点盯磁盘增长率和查询延迟。第二步，Fluentd 逐台接入，观察 pos_file 是否有跳动、采集端内存是否异常上涨。第三步，抽查比对：随机挑 10 个接口报错条目，人工核对 docker logs 与 Loki 里的内容是否一致。第四步，确认无误后，把 FAQ 与监控入口全部改到 Grafana，docker logs 降级为兜底通道。

迁移期的查询验证我用 LogQL，效果立竿见影：

```text
{app="order-service"} |= "OutOfMemoryError" | json | line_format "{{.msg}}"
```

这条语句按标签过滤、关键字匹配、再格式化输出，半秒钟出结果。放在以前，同样的排查至少十分钟起。

还要多说一句回滚预案：双写期间 Loki 挂了，Fluentd 的 file buffer 会继续积压数据，最多就是查询延迟，不影响业务；真正的兜底是 docker logs 那条老路还在，随时能退回去。

迁移完成的标志不是 Grafana 能出图，而是监控大屏和告警规则全量搬过去。我给关键服务配了三条硬规则：ERROR 关键字 5 分钟内累计 20 次即告警、日志摄入停滞超过 5 分钟告警、单服务当日日志量环比增长 3 倍告警。三条规则在压测里都真实触发过，规则本身比链路更可靠。

## 七、六个高频坑与对应解法

这六年线上摸爬，我把大家踩得最多的坑收敛成六类，一张表说清楚：

| 编号 | 症状 | 根因 | 对应解法 |
| ---- | ---- | ---- | -------- |
| 1 | 磁盘被日志写满 | 从未配置轮转参数 | max-size=50m 起步 |
| 2 | 容器重启后旧日志全没 | 日志与容器同生共死 | 采集端外部落盘 |
| 3 | 异常堆栈被拆成碎行 | 多行日志未合并 | 采集层配 multiline |
| 4 | 查询时间错乱 | 时区没有归一化 | 统一转带时区 RFC3339 |
| 5 | 采集端偶发丢日志 | buffer 配置过小 | 换 file buffer + 重试 |
| 6 | 越查越慢、磁盘暴涨 | 忘了 retention | 保留 30 天定期归档 |

每个坑背后都有真实事故。坑 4 最典型：某服务在东八区打印本地时间，Fluentd 解析后照单全收，Loki 里出现「未来时间」，告警规则全部错位，最后统一在解析层把时间戳转成带时区的格式才根治。

坑 5 也值得展开：最初 buffer 用的内存模式，一晚上流量冲击就丢了上千条日志。换成 file buffer 并打开 `retry_forever` 之后，历史告警推送量直接减半，问题销声匿迹。

坑 6 的教训最贵：有个兄弟团队上线后三个月没看磁盘，Loki 数据目录 800GB 直接把宿主机拖死。其实只要在 `limits_config` 里配一行 `retention_period`，这种事根本不会发生。

还有一个差点没躲过的坑 7：Grafana 的 Explore 面板在数据量起来后，时间范围默认拉全部，一次查询把后端打满。后来在数据源配置里强制限制 limit 和查询区间，默认只查最近 1 小时，慢查询基本绝迹。表格只列六个，是因为这个「坑 7」能靠配置规避，不必单开一行。

## 八、上线前检查清单逐项核对

最后把这套方案的验收标准固化成清单，每次新环境上线照单执行：

| 检查项 | 验收标准 | 核对手段 |
| ------ | -------- | -------- |
| 轮转已生效 | 新容器 max-file=5 | docker inspect 抽查 |
| 日志已外置 | 删容器后日志仍可查 | 重建容器再查 Loki |
| 多行已合并 | 堆栈是完整一条 | 按 trace_id 检索 |
| 时间已归一 | 无未来时间、无时差 | 抽查 20 条比对 |
| 磁盘有余量 | 日志盘使用率 < 60% | df -h 连续看三天 |
| 告警可达 | 关键字能触发告警 | 主动造一条 ERROR |
| 归档有策略 | 30 天前的数据有去处 | 对象存储备份任务 |
| 权限已收敛 | 仅运维可查日志 | Grafana 权限组验证 |

清单之外还有一个压测建议：日志链路和业务链路一样需要压测。上线前用脚本打一整晚流量，第二天早上看 Loki 的写放大与磁盘增长曲线，比上线后临时抱佛脚强一百倍。

从 json-file 到 Loki，技术含量其实不高：轮转参数半小时配完，检索链路一天搭起来。真正值钱的是把「日志当资产」这个意识立起来——故障发生时，你能在三十秒内把现场调出来。希望这篇实战笔记，能帮你少走我走过的弯路。