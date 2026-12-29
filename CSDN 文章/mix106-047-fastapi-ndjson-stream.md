# FastAPI NDJSON 流式导出实战：大批量数据下载

> 凌晨两点，财务后台导出一份 420 万行账单，接口卡了 95 秒后直接返回 504。
> 内存从 1.2 GB 一路飙到 5.8 GB，Gunicorn Worker 被内核 OOM 强杀三次。
> 后来我们改成 FastAPI NDJSON 流式导出，首字节降到 180 毫秒，峰值内存只剩 96 MB。

## 一、从一次导出超时事故说起

### 1.1 事故复盘与业务约束

那是年底结账日，财务系统导出全年对账明细，业务方点完导出按钮后浏览器转了快两分钟，最终只收到一个 504 网关超时报错。值班同事查监控，发现导出 Pod 的 RSS 内存在九十秒里翻了近五倍，随后被容器 OOMKilled 直接杀掉。

老代码的逻辑很朴素：先按 10 万行一批查库，把所有结果塞进一个大列表，再交给 FastAPI 默认响应一次性序列化成 JSON 数组。四百多万行转换成 Python 字典后内存先放大三四倍，序列化成字符串时又完整复制一份，单请求就把一个 Worker 打穿。

业务约束也很明确：月底账单峰值在 300 万到 600 万行之间，单行约 18 个字段、380 字节，前端需要尽快看到首包进度，中途断网必须能续传，同时下游还有 Python 对账脚本直接调用同一个导出地址。

我们把改造目标定成三条硬指标：首字节时间压在 500 毫秒以内，单 Worker 峰值内存控制在 150 MB 以下，每次流式导出都必须带可校验的结束摘要。几番评估后，我们选定 NDJSON 流式响应加键集游标分页这条路线。

### 1.2 方案对比与选型结论

团队当时评估过整包响应、传统分页、CSV 流式以及离线导出落对象存储四条路。整包响应已经踩过 OOM 坑，CSV 在嵌套标签和明细数组上容易转义混乱，离线导出虽然最省内存，但三到八分钟的等待对财务实时核对来说体验太差。

我们选 NDJSON 流式响应，不是因为它潮流，而是它同时满足服务端低内存与客户端逐行消费两个诉求。每一行都是独立完整的 JSON 对象，下游脚本拿到一行就能立刻累加或入库，不用等待整包闭合方括号，也不需要自己设计分隔符。

下表是上线前对五种导出方案的横向评估，数据来自 420 万行、164 MB 原始载荷压测，以及线上近期真实工单的体验反馈。

| 方案 | 首字节延迟 | 峰值内存 | 客户端改动 | 适用数据量 |
| --- | --- | --- | --- | --- |
| 整包 JSON 响应 | 45～95 秒 | 1.5～5.8 GB | 无需改动 | 小于 5 万行 |
| 传统分页循环拉取 | 120～300 毫秒 | 120～180 MB | 需循环拼接去重 | 10 万～200 万行 |
| NDJSON 流式响应 | 150～250 毫秒 | 60～120 MB | 逐行解析与游标续传 | 百万至千万行 |
| CSV 流式响应 | 140～220 毫秒 | 50～100 MB | 需处理转义与表头 | 结构化报表为主 |
| 离线任务加对象存储 | 3～8 分钟 | 50 MB 左右 | 需轮询与鉴权下载 | 千万行以上或离线归档 |

横向对比下来，NDJSON 原始体积只比 CSV 多出约 35%，但保留了数字、布尔、空值与嵌套结构，还能在流中夹带元信息和错误信封。内网带宽按每秒 22 MB 估算，164 MB 载荷约八秒传完，比整包方案的 95 秒好出一个数量级。

## 二、流式导出协议格式选型

### 2.1 单行对象与错误信封规范

NDJSON 看着简单，真正落到生产最怕两件事：单行太大把客户端内存打爆，以及中途出错后客户端把半截文件当成完整导出。我们约定每条数据记录控制在 8 KB 以内，超过 16 KB 的大字段禁止进入流式接口，改走离线导出。

协议通过 `_type` 字段定义四种行类型。第一行固定是 `meta`，告诉客户端本次导出的快照截止时间和批次大小；中间是 `data` 数据行；查询异常时补发一行 `error`；正常结束必定补一行 `summary`，带上总行数、末游标与增量校验值。

```json
{"_type":"meta","job_id":"exp_20261228_001","snapshot_until":"2026-12-28T13:00:00Z","batch_size":1500}
{"_type":"data","id":8820311,"merchant_id":10482,"amount_cent":129900,"status":"settled"}
{"_type":"error","code":"DB_TIMEOUT","cursor":"2026-12-27T19:04:00|8842110","retryable":true}
{"_type":"summary","rows":4203812,"cursor":"2026-12-27T23:59:59|9003122","elapsed_ms":18420,"crc32":"9f3c2a17"}
```

为什么一定要加 `error` 信封而不是简单断开连接？因为响应头一旦发出，HTTP 状态码就锁定在 200，连接突然关闭对客户端来说与正常结束没有区别。缺少 `summary` 哨兵时，消费端根本分不清少三十万行是过滤条件不同还是服务端中途故障。

另外，我们把 `snapshot_until` 固化成请求开始时刻的截止时间，查询时统一附加 `created_at < snapshot_until`。这样即使用户导出一刻钟，期间新写入的账单也不会混进来，同一份报表不会因为数据持续变化而前后错位。

### 2.2 换行编码与体积开销

换行符统一用 `\n`，不要混入 `\r\n`，否则某些逐行解析器会把 `\r` 留在字段尾部导致校验失败。响应头明确声明 `application/x-ndjson; charset=utf-8`，前端与 Python 客户端统一按 UTF-8 解码，文件开头不带 BOM。

体积方面，18 个字段的账单行紧凑序列化后约 380 字节，比带缩进空格的 JSON 小 22% 左右。网关开启 gzip 一级压缩后，实测每行压到约 108 字节，最终传输体积从 164 MB 降到 46 MB，对慢速办公网相当友好。

几种常见流式格式在逐行解析和扩展性上的差异如下表所示，这也是我们最终坚持 NDJSON 的关键依据。

| 流式格式 | 单行可解析 | 类型保真度 | 相对体积 | 错误扩展方式 | 典型场景 |
| --- | --- | --- | --- | --- | --- |
| NDJSON | 是 | 高 | 1.00 | 原生 JSON 对象 | 后台导出与脚本消费 |
| JSON 数组 | 否 | 高 | 1.00 | 需自定义分隔约定 | 小数据量整包接口 |
| CSV | 是 | 弱 | 0.65 | 依赖固定表头定义 | 通用财务表格 |
| SSE | 是 | 中 | 1.10 | 事件类型字段 | 浏览器单向实时通知 |
| MsgPack 流 | 否 | 高 | 0.55 | 需帧头长度约定 | 内部二进制度量传输 |

对于超过 500 MB 的导出需求，我们不再硬塞进单条流式连接，而是转成离线任务写入对象存储，再由前端领取临时签名链接下载。流式接口同时用并发门限与行数阈值兜底，避免大请求把整个集群拖慢。

## 三、游标分块查询与索引优化

### 3.1 键集游标替代深偏移

老实现用 `OFFSET` 翻页，前几批很快，到第两千多万行之后每批都要扫描并丢弃前面的大量索引记录，单次查询从 12 毫秒涨到 1.8 秒。四百多万行分几十批跑下来，绝大部分时间都浪费在重复扫描废弃行上。

改造后改用 `(created_at, id)` 联合键集游标。每批只取上一批最后一条记录的 `(created_at, id)` 作为起点，条件写成 `(created_at, id) > (?, ?)`，每批固定取 1500 行，MySQL 走 `range` 扫描，单批稳定在 9 到 14 毫秒。

```sql
-- 同时服务键集游标与字段投影的覆盖索引
ALTER TABLE finance_bill
  ADD INDEX idx_export_cursor (created_at, id, merchant_id, amount_cent, status);

EXPLAIN SELECT id, merchant_id, amount_cent, status, created_at
FROM finance_bill
WHERE (created_at, id) > ('2026-12-27 19:04:00', 8842110)
  AND created_at < '2026-12-28 13:00:00'
ORDER BY created_at ASC, id ASC
LIMIT 1500;
```

选 `(created_at, id)` 而不是单独 `id`，是因为账单存在按账期回补和频繁更新状态的情况，按真实时间加自增主键排序更贴近财务对账口径，也能保证同一秒内多条记录拥有确定性顺序。

如果业务明确只导出按自增主键单调递增的日志流水，单独用 `id > ?` 游标反而更省索引体积。核心原则是不要在同一条查询里混用深偏移和不稳定排序字段，否则越翻越慢且可能出现漏行重行。

### 3.2 列裁剪与覆盖索引

账单表原始宽度超过 1.8 GB，其中包含 `raw_notify_payload` 和 `ext_snapshot_json` 这类大文本列，而财务对账实际只用九个字段。老接口 `SELECT *` 把大字段全读出来，既拖慢磁盘 IO 又把序列化内存撑大好几倍。

我们引入字段白名单参数 `fields`，最多允许 25 个明确列名，默认只返回核心九列。导出压测中，去掉大文本列后单行平均体积从 4.7 KB 降到 380 字节，四百多万行总体积缩到原来的十二分之一。

同时把九列全部纳入联合覆盖索引 `idx_export_cursor`，让查询只扫二级索引、不回聚簇表。四百二十万行业务表上，回表查询每批约 42 毫秒，覆盖索引降到 9 毫秒，副本 CPU 也从 71% 落到 38%。

当然，覆盖索引会增加写入放大和磁盘占用。我们只给确有高频导出需求的账单主表建了这个专用索引，其余几十张辅助表采用主键游标加按需回表，避免为了一时需要把全库写路径都拖慢。

## 四、流式响应生命周期治理

### 4.1 生成器与事务边界

在 FastAPI 里最直接的写法是返回 `StreamingResponse` 并传入异步生成器。生成器每查一批立刻序列化并 `yield` 出去，绝不能先把全部批次攒进大列表再统一返回，否则流式就退化成慢速整包。

这里有一个极容易忽略的细节：不要在 `yield` 等待慢速客户端读取期间，一直占着数据库连接或者开着长事务。我们最初用同一个 `AsyncSession` 贯穿整个导出并保持快照事务，单实例并发到 35 时连接池全部卡死，副本 undo 在十分钟内涨到 12 GB。

后来改成每批查询独立短会话，查完立即关闭连接归还连接池，再执行序列化并 `yield`。虽然放弃了一条长事务快照，但通过入口固化的 `snapshot_until` 边界保证一致，并发能力与运维复杂度都改善很多。

```python
@router.get("/exports/bills")
async def export_bills(request: Request, cursor: str | None = None):
    u, hd = request.state.snapshot_until, {"X-Accel-Buffering": "no"}
    async def gen():
        n = c = 0; dt, ix = parse_cursor(cursor)
        while not await request.is_disconnected():
            with short_session() as s:
                b = fetch_bill_batch(s, u, dt, ix, 1500)
            if not b: break
            buf = b"".join(orjson.dumps(r) + b"\n" for r in b)
            n += len(b); c = zlib.crc32(buf, c)
            dt, ix = b[-1]["created_at"], b[-1]["id"]
            yield buf
        yield orjson.dumps({"_type":"summary","rows":n,"crc32":f"{c:08x}"}) + b"\n"
    return StreamingResponse(gen(), media_type="application/x-ndjson; charset=utf-8", headers=hd)
```

上面这段代码把断连检测、短会话查库、行级计数和结束摘要串在一起。短会话加连接池会带来更多借还与往返开销，单批查询从 9 毫秒多出约 1.5 毫秒，但换来的是长时间并发下的稳定性，这笔账非常值得。

### 4.2 断连检测与资源回收

用户导出到一半直接关掉浏览器标签页，或者网络闪断，是生产环境每天都会出现的常态。如果服务端不主动感知断连，生成器会继续把剩余三百万行全部查完并序列化，白白烧掉只读副本 IO 和应用 CPU。

我们在每批开始前检查 `await request.is_disconnected()`，一旦返回真立刻退出生成器并执行 `finally` 清理逻辑，记录 `status=client_closed` 与已发送行数。压测里客户端在第 10 秒断开后，服务端平均 1.2 秒内停止后续查询，浪费批次不超过两批。

```mermaid
flowchart TD
    A["收到导出请求"] --> B{"并发与配额校验"}
    B -- "超限" --> X["返回 429"]
    B -- "通过" --> C["确定截止时间与初始游标"]
    C --> D["按游标查询下一批 1500 行"]
    D --> E{"批次为空?"}
    E -- "是" --> H["输出 summary 结束哨兵"]
    E -- "否" --> F["orjson 序列化并累加 CRC32"]
    F --> G["yield 文本块并更新游标"]
    G --> I{"客户端已断连?"}
    I -- "是" --> J["finally 记录并释放资源"]
    I -- "否" --> D
    H --> K["finally 记录耗时与吞吐"]
```

还有一个边界必须专门处理：数据库查询自身抛异常时，已经发出的几百行数据无法撤回。我们捕获异常后尝试补发一条 `error` 信封，标注 `retryable` 与当前游标再关闭流，客户端就能按游标自动重试而不再当成成功结果。

## 五、序列化开销与背压调优

### 5.1 序列化器性能取舍

把千万行级别响应打成瓶颈的往往不是数据库查询，而是 Python 层的对象转换。老代码用 `jsonable_encoder` 把 ORM 对象先转字典再交给 `json.dumps`，百万行单单 CPU 就烧掉 14.8 秒，还额外制造三百多兆临时对象。

我们把查询结果直接映射成只含基础类型的字典，时间戳提前格式化成字符串，金额统一用整数分表示，然后交给 `orjson.dumps` 输出字节。orjson 直接吐 `bytes` 还省掉一次 UTF-8 编码拷贝，百万行耗时压到 2.3 秒。

```python
import orjson

def encode_batch(rows: list[dict]) -> bytes:
    out = bytearray()
    for row in rows:
        rec = {
            "_type": "data",
            "id": row["id"],
            "merchant_id": row["merchant_id"],
            "amount_cent": row["amount_cent"],
            "status": row["status"],
            "created_at": row["created_at"].isoformat(),
        }
        out.extend(orjson.dumps(rec))
        out.append(10)  # '\n'
    return bytes(out)
```

如果项目全量使用 Pydantic v2，也可以直接调 `model_dump_json()`，它在 Rust 核心上比纯 Python 快三倍多。不过高吞吐导出场景里，逐行构造模型实例的校验开销仍然可观，更适合读出元组后手工组装字典，把字段白名单校验放到请求入口一次完成。

下表来自 100 万行、18 个字段的同机基准测试，方便在性能与开发成本之间做取舍。

| 序列化方式 | 100 万行耗时 | 峰值内存 | 输出类型 | 注意事项 |
| --- | --- | --- | --- | --- |
| jsonable_encoder 加 json.dumps | 14.8 秒 | 310 MB | 字符串 | 自动转日期与 Decimal，但内存放大明显 |
| 原生 json.dumps | 6.9 秒 | 180 MB | 字符串 | 需手写 default 处理日期 |
| orjson.dumps | 2.3 秒 | 95 MB | 字节串 | 不支持非字符串字典键 |
| Pydantic v2 序列化 | 3.1 秒 | 120 MB | 字符串 | 模型校验全开时单行开销偏高 |
| 手写字符串拼接 | 1.1 秒 | 60 MB | 字符串 | 必须严格转义，易引入注入风险 |

### 5.2 批次大小与背压控制

批次大小直接影响查询次数、单次序列化内存和单块网络包体积。我们实测 200、500、1500、5000 四档：200 行要跑 2.1 万次查询，往返开销压垮吞吐；5000 行单块接近 1.9 MB，慢速客户端解析时容易出现长暂停。

1500 行是折中点：四百二十万行约 2800 批，数据库单批 9 到 14 毫秒，序列化约 3 毫秒，单块大小约 570 KB，既喂得饱内网流出，又不会让浏览器或脚本的行缓冲涨得太凶。遇到单行字段很宽的表，我们按单块不超过 1 MB 反推批次行数。

背压方面，FastAPI 底层 ASGI 的 `send()` 会在客户端读得慢时自然阻塞 `yield`，形成端到端流控，不需要在生成器外再套无界队列。曾经有同事想多线程解耦加了一个 `asyncio.Queue()`，消费端一慢队列无限堆积，半小时吃掉 6 GB 内存，最后被彻底删掉。

部署 Uvicorn 时我们把 `--limit-concurrency` 设为 200、`--timeout-keep-alive` 设为 75 秒，避免空闲长连接耗尽资源。导出接口本身不做长请求体，Web 层超时与分块传输没有冲突，但网关和负载均衡必须放长读超时。

## 六、网关代理与客户端消费实践

### 6.1 网关缓冲与超时参数

上线第一周出现过一个怪现象：本地直连 Uvicorn 首字节只有 190 毫秒，走生产 Nginx 后前端却要等整份文件传完才一次性落盘。排查配置发现 Nginx 默认开启 `proxy_buffering on`，十六 KB 缓冲区装满后还会写临时文件再统一回刷。

流式接口必须在网关层关闭响应缓冲和缓存，同时适度开启 gzip 一级压缩，并在应用响应头带上 `X-Accel-Buffering: no` 作为双保险。这样即使某个环境漏改全局配置，接口也能通过响应头声明不要缓冲。

```nginx
location /api/exports/ {
    proxy_pass http://fastapi_upstream;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_buffering off;
    proxy_cache off;
    proxy_read_timeout 900s;
    gzip on;
    gzip_comp_level 1;
    gzip_types application/x-ndjson application/json text/plain;
}
```

如果是 Kubernetes 里的 Nginx Ingress，需要补上 `nginx.ingress.kubernetes.io/proxy-buffering: "off"` 与 `proxy-read-timeout: "900"` 两条注解。云厂商 ALB 或 Envoy 则要逐项核对空闲超时和响应缓冲开关，别让默认六十秒空闲超时把长导出切断。

| 组件 | 关键参数 | 推荐值 | 作用与避坑说明 |
| --- | --- | --- | --- |
| Nginx | proxy_buffering | off | 避免大响应先落临时文件再回吐 |
| Nginx | proxy_read_timeout | 900s | 覆盖几百万行长时流式导出 |
| Ingress | proxy-buffering 注解 | off | 与主网关保持一致，防止漏配 |
| Uvicorn | timeout-keep-alive | 75s | 回收空闲连接且不影响活跃流 |
| Uvicorn | limit-concurrency | 200 | 限制并发连接，保护数据库连接池 |
| 客户端 | fetch 读流超时 | 按进度行判活 | 不要给整包读流设固定总超时 |

### 6.2 浏览器与命令行消费

浏览器端用 `fetch` 读取响应体流更稳妥，相比 `EventSource` 可以携带鉴权头、支持 POST、还能处理二进制载荷。核心坑在于 `ReadableStream` 分块并不按行切分，一块数据可能正好把中文字符或一条 JSON 劈成两半。

正确做法是用 `TextDecoder('utf-8')` 的流式模式解码，维护一个字符串余量缓冲区，按 `\n` 切出完整行再解析，最后一块还要用 `decoder.decode()` 刷新尾部。无论中文备注还是超长一行都能稳定还原。

```javascript
async function consumeNdjson(url, onLine) {
  const resp = await fetch(url, { headers: { Accept: "application/x-ndjson" } });
  const reader = resp.body.getReader();
  const decoder = new TextDecoder("utf-8");
  let rest = "";
  for (;;) {
    const { value, done } = await reader.read();
    if (done) break;
    rest += decoder.decode(value, { stream: true });
    const parts = rest.split("\n");
    rest = parts.pop() || "";
    for (const line of parts) {
      if (line.trim()) onLine(JSON.parse(line));
    }
  }
  if (rest.trim()) onLine(JSON.parse(rest));
}
```

前端还要避免把几百万个对象全部塞进 JavaScript 数组，浏览器标签页很容易在一两 GB 内存处崩溃。简单做法是每攒五万行转成 `Blob` 片段，或者用 File System Access API 的 `createWritable()` 流式落盘，体验接近原生下载。

命令行与脚本侧可以用 `curl -N` 配 `jq` 或 Python `iter_lines` 消费，看到 `summary` 行再确认落库成功。中断后带着最后一条数据行的 `cursor` 重新发起请求即可续传，不必从零开始。

```bash
# 流式导出并按行落盘，中断后可用末游标续传
curl -sSN \
  -H "Authorization: Bearer $TOKEN" \
  "https://api.example.com/exports/bills?cursor=$LAST_CURSOR" \
  -o bills.ndjson

# 校验尾行是否为 summary 哨兵
tail -n 1 bills.ndjson | jq -e 'select(._type=="summary") | {rows,crc32,elapsed_ms}'
```

## 七、结束哨兵校验与监控埋点

### 7.1 结束哨兵与校验摘要

流式接口最隐蔽的风险是静默截断：连接被网关中途断开、客户端没报错、账单却少了三十万行，第二天对账才发现差异。我们的对策是首行发 `meta`、尾行强制发 `summary`，摘要里带已发送行数、末游标和增量 CRC32。

客户端拿到文件后先检查尾行是否为 `summary`、行数是否与本地计数一致，四百多万行的计数和校验计算耗时不到 1.2 秒。只要缺少 `summary` 或者行数对不上，就标记为不完整导出，并提示从最后一个成功游标续传。

续传游标不能明文裸传时间戳与逗号，我们做了 Base64URL 编码并在服务端校验格式与最大回溯窗口，防止构造任意游标把数据库拖垮。响应头同时暴露 `X-Export-Cursor`，方便只能拿到部分分片的 SDK 定位断点。

### 7.2 吞吐指标与告警阈值

监控上我们重点看六类指标：首字节延迟、每秒导出总行数、单流吞吐字节、断连次数、异常次数以及 Worker 峰值内存。首字节延迟按 P95 统计，超过 800 毫秒持续五分钟就告警，通常意味着只读副本慢查询或连接池排队严重。

断连率是另一个关键健康信号。正常办公网断连率在 1.5% 以内，如果十分钟内超过 5%，往往不是用户手滑，而是网关超时配置漂移或某台出口 NAT 提前回收了长连接。

```yaml
groups:
  - name: ndjson-export
    rules:
      - alert: ExportHighTTFB
        expr: histogram_quantile(0.95, rate(export_ttfb_seconds_bucket[5m])) > 0.8
        for: 5m
      - alert: ExportDisconnectRateHigh
        expr: rate(export_disconnected_total[10m]) / rate(export_started_total[10m]) > 0.05
        for: 10m
      - alert: ExportErrorRatioHigh
        expr: rate(export_error_total[5m]) / rate(export_started_total[5m]) > 0.005
        for: 5m
```

日志里统一打印结构化 JSON，记录 `job_id`、用户标识、起止游标、行数、字节数、耗时和结束状态。值班排查时按 `job_id` 串起应用日志、网关访问日志与数据库慢日志，五分钟内就能定位卡点。

容量也要提前算账：每路导出约 8.4 MB/s 原始吞吐，二十路并发就是 168 MB/s，再叠加只读副本磁盘读放大很容易摸到千兆网卡上限。我们在入口加了全局导出信号量 24、单用户并发 2，超限返回 429 和 `Retry-After: 5`。

## 八、压测复盘与上线检查清单

### 8.1 压测结果与容量估算

正式切换前我们用 420 万行账单做了三轮压测，环境是三个 2C4G Pod 共四个 Uvicorn Worker，查询全部打到独立只读副本。压测以 20 个并发流同时拉取，每轮之间清缓存并重建连接池，避免缓存干扰结果。

改造前后差距非常明显：老接口单并发就耗时 95 秒并被网关 504 掐断；新接口首字节 P95 为 210 毫秒，整份导出 19.4 秒完成，单流平均每秒 21.8 万行，Pod 峰值 RSS 仅 108 MB，副本查询 QPS 稳定在 320 左右。

```text
=== NDJSON Export Benchmark (4,203,812 rows) ===
raw / gzip-1       : 164.2 MB / 46.1 MB
workers            : 4 uvicorn x 3 pods (2C4G)
concurrency        : 20 streams
ttfb p50 / p95     : 172 ms / 210 ms
total_time p50     : 19.4 s (218,000 rows/s)
pod_peak_rss       : 108 MB
disconnect_abort   : 1.2 s average
summary_check      : 100% rows & crc32 matched
```

这组数据也给了清晰上限判断：并发提到 40 时单口带宽冲到 336 MB/s，网关和副本磁盘队列延迟翻倍，吞吐反而降到 14.7 万行/s。因此线上把全局并发限制在 24，超过 500 MB 的导出自动引导到离线任务。

### 8.2 六个高频坑复盘

从测试环境到生产灰度，我们一共踩到六个最典型的坑，每一个都造成了可感知的故障或错误数据。

| 序号与坑位 | 典型现象 | 根因分析 | 修复动作 |
| --- | --- | --- | --- |
| 1. 长事务贯穿整个生成器 | 导出期间副本 undo 暴涨、复制延迟飙升 | 在 REPEATABLE READ 下长时间保持同一会话 | 改为每批短会话，配合入口 snapshot_until 划边界 |
| 2. 网关默认开启响应缓冲 | 首字节延迟像整包接口，很久才落盘 | Nginx proxy_buffering 默认开启并可能落临时文件 | proxy_buffering off 加响应头 X-Accel-Buffering: no |
| 3. 浏览器直接按分块解码 | 偶发 JSON.parse 报错或中文乱码 | UTF-8 多字节字符和行边界跨 chunk | TextDecoder 开启 stream 模式并维护行缓冲 |
| 4. 客户端断开后服务端空转 | 无人观看的导出持续消耗副本 CPU | 生成器未检测 request.is_disconnected | 每批前检查断连，finally 中记录并回收资源 |
| 5. 深偏移分页拖慢尾部批次 | 越往后期越慢，末批查询超过 1.8 秒 | OFFSET 递增导致重复扫描废弃索引行 | 换成 (created_at, id) 键集游标并建联合索引 |
| 6. 缺少结束哨兵误判成功 | 对账发现少数据但任务日志显示 200 | 中途断流与正常结束在协议层无法区分 | 强制输出 summary 加行数、末游标与 CRC32 校验 |

其中第三和第六个坑最值得警惕。前者在测试环境因为行小、恰好对齐缓冲区很难复现，一到生产大字段与中文备注混排就频繁炸雷；后者属于协议设计缺陷，只要没有显式校验，故障就会以静默丢数的方式藏在报表里。

### 8.3 上线前检查清单

正式放量前我们整理了一张八项核验清单，每次调整流式协议、网关配置或数据库索引都要逐条重跑，全部通过才允许打标签发布。

| 检查项 | 验证方法 | 通过标准 |
| --- | --- | --- |
| 首字节延迟 | 压测脚本并发 20 跑三轮取分布 | P95 小于 500 毫秒，首包 1 秒内到达 |
| 单 Worker 内存 | 导出期间观察容器 RSS 与 GC | 峰值小于 150 MB，无 OOM 抖动 |
| 网关流式透传 | curl -N 观察首包与分块时间戳 | 无整包缓冲，首包与末包间隔正常 |
| 客户端断连回收 | 浏览器中途关标签页观察副本日志 | 3 秒内停止后续批次查询并留痕 |
| 游标续传正确性 | 导出一半后用末游标重连合并 | 与一次性导出逐行一致，无重无漏 |
| 序列化兼容性 | 抽样含中文、空值、大整数、嵌套标签 | orjson 与接口样例字段完全一致 |
| 副本慢查询 | 导出期间拉取副本慢日志 | 无超过 200 毫秒的导出查询 |
| 并发限流与配额 | 同账号同时发起五路导出 | 超过两路返回 429 与 Retry-After |

做完这套流式导出改造，月底 504 与 OOM 彻底消失，整条数据导出链路也从“靠大内存硬扛”变成可观测、可续传、可控并发的标准能力。回头看，真正难的从来不是写一个 `StreamingResponse`，而是把协议信封、游标边界、网关透传和断连回收四件事同时收口。
