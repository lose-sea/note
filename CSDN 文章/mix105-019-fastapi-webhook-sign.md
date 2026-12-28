# FastAPI Webhook 接收器实战：验签、异步入队与幂等重试

> 凌晨两点半，支付渠道的一次抖动引发了上游 400 次/秒的重试风暴。我们的 FastAPI 回调接口在请求线程里直接写库、调通知、算对账，5 秒超时触发上游二次重发，三分钟内就把数据库连接池打满。复盘后我用「原始字节验签 + Redis Stream 异步入队 + MySQL 状态机幂等」重构了整条链路，P99 响应从 1800ms 压到 18ms，重复入账彻底归零。

本文按生产落地顺序拆解 FastAPI Webhook 接收器的完整工程实践，涵盖安全验签、异步解耦、幂等表设计、消费者组退避重试以及死信巡检重放。所有参数与代码片段都来自真实线上架构裁剪，可直接照搬进你的服务。

## 一、Webhook接入常见事故现场与目标

接入第三方支付、IM 机器人、Git 平台或物流回调时，很多团队最初都只写一个 `POST /webhook` 接口，把业务逻辑全塞进路由函数。流量低时相安无事，一旦遇到上游批量补推或下游短暂抖动，事故往往成串爆发。

### 1.1 同步处理拖垮上游回调

第三方平台的回调超时普遍很短，例如常见支付与 SaaS 平台大多在 3～5 秒内等不到 2xx 就会判定投递失败。只要你在请求线程里做了写多表、发邮件、调内部 RPC 这类慢操作，响应时间稍有抖动就会触发上游重试。

重试并不是救命稻草，而是放大器。假设正常回调是 50 QPS，一次 4 秒慢查询让上游全部判定超时，三分钟后首轮重试叠加新流量就会飙到 150 QPS，紧接着数据库连接池、Worker 协程和上游限流配额会被连锁击穿。

### 1.2 验签失败与重放攻击风险

另一个常见事故出在签名校验环节。不少同事习惯直接用 Pydantic 模型接参数，再把模型 `model_dump_json()` 转回字符串去算 HMAC，结果因为字段顺序、浮点数精度或空格差异导致验签全军覆没，最后为了赶上线干脆临时关掉验签。

没有时间戳窗口保护同样危险。即使签名算法本身可靠，攻击者只要抓到一次合法的「支付成功」回调包，在十分钟后原样重放，缺乏时间窗校验与幂等表拦截的接口就会再次触发发货或加积分逻辑。

### 1.3 架构目标与核心SLA指标

重构前我先和业务方敲定了硬指标，避免设计过度或关键边界漏防。接收端只有一个职责：快速确认来源合法、确保事件安全落盘、立即返回成功回执；所有业务副作用全部下沉到后台 Worker。

具体来看，网关到接收端 P99 延迟控制在 50ms 以内，单实例稳定承接 800 QPS 突发流量；上游合法回调绝不因下游 DB 抖动而丢失，允许最终一致性延迟在 2 秒内；重复投递 100 次仍保证业务副作用只执行一次。

## 二、全链路异步解耦架构与数据流设计

把接收与处理拆开之后，整条链路变成了一条清晰的流水线。入口层越薄，抗冲击能力就越强；中间缓冲层越可靠，下游维护窗口就越从容。

```mermaid
flowchart LR
    A[上游Webhook] --> B[Nginx限流与透传]
    B --> C[FastAPI验签接收端]
    C -->|202 Accepted| A
    C -->|XADD| D[(Redis Stream)]
    C -.->|Redis故障降级| E[(本地WAL文件)]
    D --> F[Async Worker组]
    F --> G[(MySQL幂等状态表)]
    F --> H[核心业务处理器]
    F -->|超限隔离| I[(DLQ死信队列)]
```

### 2.1 三层职责切分与边界约束

接入层由 Nginx 和 FastAPI 组成，只做请求体大小限制、基础速率防护、原始字节 HMAC 验签、时间戳校验以及构造标准信封写入 Redis Stream。这层不依赖任何 MySQL 业务连接，即使主库切主或锁表也能照常接单。

缓冲层采用 Redis Stream 配合开启 AOF 每秒刷盘（`appendfsync everysec`），既支持多副本消费者组负载均衡，又能通过 Pending 列表追踪未 ACK 的在途消息。消费层则是一组独立部署的无状态 Worker，专门负责查重抢锁、执行业务与退避重试。

| 对比维度 | 同步直处理 | Redis Stream 异步入队 | 网关直写 RabbitMQ/Kafka |
| --- | --- | --- | --- |
| 接口 P99 延迟 | 300ms～5000ms | 10ms～35ms | 15ms～45ms |
| 抗下游抖动能力 | 极弱，直接雪崩 | 强，可扛数分钟中断 | 很强，磁盘持久缓冲 |
| 验签灵活性 | 高，应用层可控 | 高，FastAPI 统一处理 | 低，需写网关插件 |
| 运维复杂度 | 低 | 中低，复用现有 Redis | 高，需维护重型 MQ 集群 |
| 适用并发量级 | < 50 QPS | 50～5000 QPS | > 5000 QPS |

中小团队在 5000 QPS 以下优先选 Redis Stream 性价比最高。它不用额外部署 Kafka 或 RabbitMQ 集群，排查消息积压只需要一条 `XPENDING` 命令，团队上手成本非常低。

### 2.2 响应状态码约定与语义

Webhook 的 HTTP 状态码直接决定上游会不会重试，因此绝对不能笼统返回 `200 OK` 或 `500`。我们按职责边界把状态码严格固定下来，避免上游因为误判而无限重推。

签名错误或时间戳超窗返回 `401 Unauthorized` 并记录安全告警；请求体超过限制返回 `413 Payload Too Large`；JSON 结构损坏或缺少事件 ID 返回 `400 Bad Request`；验证通过并成功入队返回 `202 Accepted`。只有 Redis 与降级落盘同时失败时才返回 `503 Service Unavailable`，提示上游按退避策略重推。

## 三、原始字节流验签与防重放安全实现

验签是整个接收器的第一道闸门，哪怕多写一个字节解析错误都会导致正常流量大面积拒收。最稳妥的铁律是：验签函数只吃 `bytes`，不吃 `dict` 或 Pydantic 对象。

### 3.1 原始字节避开反序列化

在 FastAPI 里必须通过 `await request.body()` 获取原始请求体字节流。FastAPI 会把第一次读取的 body 缓存在 `request._body` 属性里，后续依赖或路由如果再次读取不会报流已耗尽。

同时要提醒一点：如果反向代理层配置了自动解压或重写 JSON 字段，或者中间网关插入了额外的追踪属性，到达 FastAPI 的字节序就会与上游签名时不一致。因此 Nginx 层必须原样转发请求体，不要开启任何 body 改写指令。

### 3.2 恒定比对与时间戳窗口

拿到原始字节后，先解析签名头与时间戳头，计算 `abs(now - ts)` 是否落在允许窗口内。生产环境我一般把窗口设为 300 秒：既能兼容不同机房之间轻微的 NTP 时钟漂移，又能把重放攻击的有效期压到足够短。

拼接待签串时通常采用 `f"{timestamp}.".encode() + raw_body` 这种带分隔符的形式，避免时间戳尾部数字和正文开头数字产生拼接歧义。比对摘要必须使用 `hmac.compare_digest`，绝对不能用 `==`，防止攻击者通过响应耗时差异逐字节测出合法签名。

### 3.3 多密钥轮换与双签兼容

安全合规要求每 90 天轮换一次 Webhook Secret，如果只配置单个字符串密钥，切换瞬间的在途回调必然大面积验签失败。正确做法是支持一个有序密钥列表 `secrets`，按主密钥优先、旧密钥兜底的顺序逐个比对。

```python
import hashlib, hmac, time
from fastapi import HTTPException, status

def verify_signature(
    raw: bytes, ts_str: str, sig: str, secrets: list[str], skew: int = 300
) -> None:
    if not ts_str.isdigit() or abs(int(time.time()) - int(ts_str)) > skew:
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, "invalid ts")
    msg = f"{ts_str}.".encode() + raw
    clean = sig.removeprefix("sha256=").lower()
    ok = any(
        hmac.compare_digest(
            hmac.new(k.encode(), msg, hashlib.sha256).hexdigest(), clean
        )
        for k in secrets
    )
    if not ok:
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, "bad sig")
```

密钥轮换时先在配置里追加新密钥并让上游启用新密钥签名，观察旧密钥命中率连续 24 小时归零后，再把旧密钥从列表移除，整个过程零中断。

Nginx 入口层也要做好第一道保护，限制最大请求体为 1MB，并基于来源 IP 或租户路径做突发限流，把畸形大包挡在 Python 进程之外。

```nginx
limit_req_zone $binary_remote_addr zone=wh_limit:10m rate=100r/s;

location /webhooks/ {
    limit_req zone=wh_limit burst=200 nodelay;
    client_max_body_size 1m;
    proxy_buffering on;
    proxy_request_buffering on;
    proxy_connect_timeout 2s;
    proxy_read_timeout 5s;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_pass http://fastapi_webhook_pool;
}
```

这里专门开启了 `proxy_request_buffering on`，让 Nginx 负责慢连接客户端的接收缓冲，避免慢速上传攻击把 FastAPI 的 uvicorn Worker 拖死在读取 socket 阶段。

## 四、FastAPI接收端与快速响应设计

验签通过之后，接收端要尽快把请求转换成结构统一的事件信封，压入队列并返回一个轻量的确认响应。这一层写得越克制，线上稳定性就越高。

### 4.1 依赖注入与异常收敛

我们可以把租户配置读取、IP 白名单、验签和体积检查放进 FastAPI 的 `Depends` 依赖里，路由主体只关心信封封装与入队。不同渠道（如支付渠道、物流渠道）的签名头名称可能不一样，通过适配器字典映射到统一结构即可。

对于非预期异常，全局异常处理器只返回简洁的错误码和 `trace_id`，绝不把堆栈、密钥片段或内部 Redis 地址吐给外部调用方。同时所有日志必须输出结构化 JSON，方便在 Loki 或 SLS 里按 `event_id` 串起完整轨迹。

```python
import hashlib, time
from fastapi import APIRouter, Header, Request

router = APIRouter(prefix="/webhooks")

@router.post("/{provider}", status_code=202)
async def receive(
    provider: str, req: Request,
    ts: str = Header(..., alias="X-Webhook-Timestamp"),
    sig: str = Header(..., alias="X-Webhook-Signature"),
    eid: str | None = Header(None, alias="X-Event-Id"),
):
    raw = await req.body()
    verify_signature(raw, ts, sig, req.app.state.secrets[provider])
    k = f"{provider}:{eid or hashlib.sha256(raw).hexdigest()}"
    env = {"p": provider, "k": k, "t": str(int(time.time()*1000)), "body": raw.decode()}
    mid = await req.app.state.redis.xadd("stream:webhook:events", env, maxlen=200000, approximate=True)
    return {"ok": True, "id": mid}
```

留意 `xadd` 里的 `maxlen=200000, approximate=True` 参数：它能防止 Worker 长时间宕机时 Redis 内存被打爆。如果业务要求极高可靠性且单条报文平均 2KB，20 万条大约占 400MB 内存，足以覆盖数小时积压并触发告警介入。

### 4.2 入队失败与本地降级

虽然 Redis 主从切换通常只需要几秒，但如果刚好在切换窗口拒绝了上游请求，就可能触发对方批量退避甚至放弃投递。我建议在 `xadd` 外包一层 `try/except`，当 Redis 超时（超过 300ms）时，把信封追加写到本地挂载盘的 `wal-YYYYMMDD.jsonl` 文件里，并附带 `fsync` 保证落盘。

同时启动一个轻量告警协程把降级计数器上报给 Prometheus，只要 `webhook_wal_fallback_total > 0` 就立即发钉钉或企业微信。待 Redis 恢复后，由运维脚本或后台协程按行回放 WAL 文件到 Stream，依赖下游幂等表无需担心重复投递。

| 配置参数 | 常见默认值 | 生产推荐值 | 设定依据 |
| --- | --- | --- | --- |
| 验签时间窗 `max_skew` | 无限制或 1800s | 300s | 兼顾 NTP 漂移与防重放安全 |
| 请求体上限 | 无限制或 10MB | 1MB | 覆盖绝大多数 JSON 回调并防 OOM |
| Redis XADD 超时 | 5s | 300ms | 快速失败，不拖累接收端协程池 |
| Stream 近似上限 | 无上限 | 200000 条 | 防止长期积压打爆 Redis 内存 |
| 降级 WAL 保留天数 | 无 | 7 天 | 为故障回补与审计留出充足窗口 |

## 五、幂等键设计与数据库防重表结构

异步入队解决了吞吐与抗抖动，但「至少一次」投递模型必然带来重复消息：上游超时会重发，Worker 处理完但 ACK 前崩溃也会重投。想让业务副作用严格执行一次，必须靠严密的幂等设计兜底。

### 5.1 幂等键与哈希归一化

首选上游提供的全局唯一事件 ID（如 `X-Event-Id` 或 JSON 里的 `event_id`），前面拼上渠道前缀防止不同平台 ID 撞车，形成 `provider:event_id`。同一事件的多次重推通常携带相同 ID，但要小心部分老牌渠道每次重发都会生成新 `request_id`，这时必须改用「业务单号 + 事件类型 + 状态版本」组合键。

如果上游既不给稳定事件 ID 也没有明确版本号，只能退而求其次对原始字节计算 SHA-256。此时要注意排除类似 `sent_at`、`retry_count` 这类每次重试都会变的字段，只对核心业务子字段做键名排序后的规范化 JSON 再哈希。

### 5.2 状态机驱动并发防重

很多人防重只用 Redis `SETNX` 设个 24 小时 TTL，结果上线两周后遇到两个大问题：一是业务执行一半进程崩溃，锁没释放或已释放导致状态不一致；二是上游隔了三天发起人工补推，Redis 键已经过期，结果重复入账。

我的做法是直接把幂等状态落在 MySQL 里，配合唯一索引做硬约束，并用 `status` 状态机区分 `processing`、`succeeded`、`failed`、`dead` 四种终态与中间态，同时加一个 `lease_until` 租约时间解决 Worker 意外挂死的问题。

```sql
CREATE TABLE webhook_events (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  idem_key VARCHAR(128) NOT NULL,
  provider VARCHAR(32) NOT NULL,
  event_type VARCHAR(64) NOT NULL DEFAULT '',
  status ENUM('processing','succeeded','failed','dead') NOT NULL,
  retry_count TINYINT UNSIGNED NOT NULL DEFAULT 0,
  lease_until DATETIME(3) NOT NULL,
  payload JSON NOT NULL,
  last_error VARCHAR(512) NOT NULL DEFAULT '',
  created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  updated_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3)
    ON UPDATE CURRENT_TIMESTAMP(3),
  PRIMARY KEY (id),
  UNIQUE KEY uk_idem_key (idem_key),
  KEY idx_status_lease (status, lease_until)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

Worker 抢单时先执行 `INSERT IGNORE` 写入 `processing` 状态并设置 60 秒租约；若受影响行数为 1 说明首次认领成功。若受影响行数为 0，则再查该记录：如果是 `succeeded` 直接 `XACK` 跳过；如果是 `failed` 且到达重试时间，或 `processing` 但 `lease_until` 已过期，则用带条件的 `UPDATE ... WHERE id=? AND status=? AND lease_until=?` 乐观抢占执行权。

下面是一个进入 Stream 与落库后的标准事件信封示例，保留完整原始 JSON 便于排查字段变更与人工重放：

```json
{
  "provider": "stripe_like",
  "idem_key": "stripe_like:evt_9f2a1c80b4",
  "event_type": "payment.succeeded",
  "received_at": 1766654400123,
  "attempt": 1,
  "payload": {
    "order_no": "ORD202612250081",
    "amount_cent": 19900,
    "currency": "CNY",
    "paid_at": "2026-12-25T10:00:00Z"
  }
}
```

对于不同团队的防重选型，可以用下面这张表快速对比：

| 防重方案 | 强一致性 | 防跨天重推 | 吞吐上限 | 主要短板 |
| --- | --- | --- | --- | --- |
| 纯 Redis SETNX | 弱（主从切换丢键） | 差（受 TTL 限制） | 极高（> 5 万/s） | 无法与业务事务原子绑定 |
| 纯 MySQL 唯一索引 | 强（InnoDB ACID） | 强（按需归档 90 天） | 中（约 3000～8000/s） | 高峰期索引写放大 |
| Redis 预过滤 + MySQL 终态 | 强（DB 兜底） | 强 | 很高 | 代码多一层缓存判断 |

当单库写入压力小于 3000 QPS 时，直接上 MySQL 唯一索引最简单可靠；如果遇到突发秒杀回调，可以在 Worker 抢单前加一层 10 分钟 TTL 的 Redis `EXISTS` 快速跳过已确认成功的重复包，把热重复流量挡在数据库之外。

## 六、异步Worker消费与退避重试机制

接收到事件只是前半场，真正保证数据最终一致的是消费层。Worker 必须默认假设网络随时会断、数据库会偶尔死锁、外部通知接口会间歇返回 502。

### 6.1 消费者组与消息认领

每个业务环境创建一个固定消费者组（例如 `cg:webhook`），多个 Worker 容器使用各自唯一的 `consumer_name`（如 `pod名-pid`）调用 `XREADGROUP` 阻塞拉取。读取参数设为 `count=16, block=2000`，既减少网络往返又避免长时间空转。

处理完一条并把 `webhook_events.status` 更新为 `succeeded` 后，再调用 `XACK` 确认。如果某个 Worker 被 K8s OOM Kill，它未 ACK 的消息会留在 Pending 列表里，由另一个后台扫尾任务通过 `XAUTOCLAIM` 自动认领超过 90 秒未确认的消息，保证不会成为永远卡死的孤儿消息。

```python
import asyncio, random

async def run_worker(redis, group: str, consumer: str, cfg: dict):
    stream = cfg["stream"]
    while True:
        res = await redis.xreadgroup(
            group, consumer, {stream: ">"}, count=16, block=2000
        )
        if not res:
            await reclaim_stale(redis, stream, group, consumer, cfg)
            continue
        for _, entries in res:
            for msg_id, fields in entries:
                await handle_one(redis, stream, group, msg_id, fields, cfg)

def next_delay(attempt: int, base: int = 5, cap: int = 600) -> float:
    raw = min(cap, base * (2 ** (attempt - 1)))
    return round(raw * random.uniform(0.7, 1.3), 2)
```

上面 `next_delay` 里专门引入了 `0.7～1.3` 的随机抖动。上游大面积恢复时，成百上千条失败事件如果全都在整整 60 秒后同时重试，会把刚喘过气来的下游接口再次打趴；加了抖动就能把重试峰值平滑铺开。

### 6.2 指数退避与死信隔离

并不是所有异常都值得重试。我们把错误明确分成两类：第一类是**可重试瞬时错误**，例如数据库连接超时、死锁、HTTP 429 或 5xx，按指数退避策略延迟重投；第二类是**不可重试永久错误**，例如业务 JSON 缺关键字段、金额负数、订单不存在且上游约定不再补建，直接标记为 `dead` 并推入死信队列。

```yaml
webhook_worker:
  stream: "stream:webhook:events"
  dlq_stream: "stream:webhook:dlq"
  consumer_group: "cg:webhook"
  batch_size: 16
  block_ms: 2000
  claim_idle_ms: 90000
  lease_seconds: 60
  max_attempts: 6
  backoff_base_seconds: 5
  backoff_cap_seconds: 600
  retry_schedule_hint: [5, 10, 20, 40, 80, 160]
```

如果把 `max_attempts` 设为 6、基数 5 秒，总重试覆盖大约 5 分钟（算上抖动与队列等待通常在 6～12 分钟）。这个窗口足够扛过数据库主从切换与常规发布滚动；超过 6 次仍失败说明大概率是代码 Bug 或脏数据，继续重试只会空耗资源，不如立刻落入死信队列 `stream:webhook:dlq` 等待人工定位。

| 重试策略 | 计算公式 | 抗惊群能力 | 故障恢复及时性 | 适用场景 |
| --- | --- | --- | --- | --- |
| 固定间隔 | `T = c` | 差 | 一般 | 内部局域网偶发抖动 |
| 线性退避 | `T = c * n` | 中 | 较好 | 轻度限流与连接池抖动 |
| 指数退避 + 抖动 | `min(cap, base * 2^(n-1)) * U(0.7,1.3)` | 强 | 强 | 生产 Webhook 默认首选 |

注意不要在 Worker 协程里直接 `await asyncio.sleep(160)` 阻塞等待重试！长 sleep 会把消息死死钉在内存里，一旦容器重启就丢进度。正确做法是写入延迟有序集合 `zset:webhook:retry`（score 为下次执行时间戳），再由轻量调度器每 500ms 原子捞出到期消息重新 `XADD` 回主队列。

## 七、可观测性建设与重放回补运维工具

没有监控的异步队列就是一个黑盒。上线后最怕的不是报错，而是队列静默堆积了三小时、业务方跑到群里问「为什么今天下午的订单全没回调」，你才发现 Worker 早已卡死。

### 7.1 核心指标与告警阈值

我在线上只盯着 5 个核心指标，全部挂进 Grafana 看板并配好企业微信告警：

1. `webhook_ingest_total{provider, result}`：按渠道与结果统计接收量，用于第一时间发现验签失败率异常飙升（往往意味着上游轮换了密钥忘了通知我们）。
2. `webhook_ingest_latency_ms`：接收端 P99 耗时，超过 100ms 触发警告，超过 300ms 触发严重告警。
3. `webhook_stream_lag`：消费者组未处理积压数，连续 3 分钟大于 1000 或持续单调上涨立即告警。
4. `webhook_event_duration_ms`：单条业务消费耗时，防止某次发版引入慢 SQL 把吞吐拖垮。
5. `webhook_dlq_total`：死信新增数，只要大于 0 就推通知给值班人，哪怕只有一条也要弄清原因。

### 7.2 死信巡检与重放脚本

排障和联调时，千万别手工去改线上数据库或盲猜签名。平时就把死信查看、单条重放与带合法签名的模拟发包写成固定运维命令，凌晨救火能省下至少二十分钟。

```bash
# 1. 查看主队列积压与消费者组详情
redis-cli XINFO GROUPS stream:webhook:events

# 2. 查看最近 5 条死信记录
redis-cli XREVRANGE stream:webhook:dlq + - COUNT 5

# 3. 带真实 HMAC 签名本地联调发包
TS=$(date +%s)
BODY='{"event_id":"evt_test_001","order_no":"ORD001"}'
SIG=$(printf "%s.%s" "$TS" "$BODY" | openssl dgst -sha256 -hmac "$WH_SECRET" -hex | awk '{print $2}')
curl -i -X POST http://127.0.0.1:8000/webhooks/stripe_like \
  -H "Content-Type: application/json" -H "X-Webhook-Timestamp: $TS" \
  -H "X-Webhook-Signature: sha256=$SIG" -d "$BODY"
```

批量重放死信前，务必先确认引发失败的 Bug 已经修复上线，并先挑 1 条测试重放看业务表和幂等表状态是否正常，确认无误再按每次 50 条的节奏分批回灌主队列，防止瞬间把下游数据库再次打满。

## 八、六个高频坑与上线前检查清单

前面把完整链路拆了一遍，最后汇总我在线上真实踩过、也最容易被新人忽视的六个坑，以及每次上线前的核对清单。

### 8.1 最易踩的六个高频坑

| 编号 | 高频坑现象 | 真实根因 | 修复与规避方案 |
| --- | --- | --- | --- |
| 1 | 正式环境验签全失败，本地单测却全过 | Pydantic 反序列化后再序列化改变了键序和空格 | 一律用 `await request.body()` 原始字节参与 HMAC |
| 2 | 上游轮换密钥后突发大量 401 告警 | 代码只支持单个 `secret` 字符串，无法平滑过渡 | 配置改为 `secrets` 列表，新旧并存 24 小时后摘除 |
| 3 | 同一笔支付回调重复触发了两次发货 | 仅靠 Redis `SETNX`，TTL 过期或主从切换丢失 | 引入 MySQL 唯一索引 + 状态机作为最终幂等真相源 |
| 4 | Worker 被 K8s 重启后大量消息永久卡住 | 未开启 `XAUTOCLAIM` 认领 Pending 列表超时消息 | 定期认领 idle 超过 90 秒的消息并配合 `lease_until` |
| 5 | 故障恢复瞬间下游 DB 再次被打挂 | 固定间隔重试无抖动，引发集体惊群 | 采用指数退避 + `0.7～1.3` 随机抖动 + ZSET 延迟队列 |
| 6 | 收到一条脏数据让整个队列阻塞报错 | 把不可重试格式错误也扔回主队列反复重试 | 严格区分瞬时错误与永久错误，后者直入 DLQ 并告警 |

### 8.2 上线前逐项检查清单

上线前逐项打勾，能提前拦掉九成以上的低级事故：

- [ ] **原始字节验签**：确认路由函数使用 `request.body()` 验签，且反代层未改写 JSON 请求体。
- [ ] **恒定时间比对与时间窗**：确认使用 `hmac.compare_digest`，时间窗设为 300 秒，且支持多密钥轮换。
- [ ] **体积与速率限制**：确认 Nginx 配置了 `client_max_body_size 1m` 与 `limit_req` 防护。
- [ ] **状态码语义对齐**：验签失败 401、入队成功 202、双写失败 503，绝不盲目返回 200。
- [ ] **幂等键唯一且稳定**：确认使用 `provider:event_id` 建唯一索引，并覆盖至少 90 天历史数据。
- [ ] **Worker 租约与认领**：确认 `lease_until` 与 `XAUTOCLAIM` 阈值错开（租约 60s，认领 90s）。
- [ ] **指数退避与死信隔离**：确认延迟重试使用 Redis ZSET 而非内存 `sleep`，且 `dlq_stream` 已挂告警。
- [ ] **WAL 降级与演练**：在预发环境模拟停掉 Redis 30 秒，验证本地 WAL 写入与恢复回放无丢失。
- [ ] **监控与重放演练**：确认 Grafana 已显示接收量、P99、Stream 积压、DLQ 曲线，并跑通一次联调发包命令。

Webhook 接收器看着只是一个小接口，但它往往站在资金、订单和核心状态变更的最前线。把「验签求严、接收求快、缓冲求稳、消费求幂等」这四件事做扎实，半夜被重试风暴叫醒的日子就会彻底成为过去。
