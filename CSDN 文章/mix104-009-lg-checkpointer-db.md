# LangGraph 状态持久化选型实战：Postgres 与 Redis Checkpointer 对比

> 上线多轮 Agent 的第二周，我们因为发版重启容器，一夜之间丢掉了 1.8 万条正在等待人工审批的审批流状态。
> 紧急切到 PostgreSQL 后，高峰期 `checkpoint_writes` 表又在 10 天内膨胀到 92 GB，把主库 IOPS 打满到 98%。
> 这篇文章复盘我把 LangGraph Checkpointer 在 Redis、PostgreSQL 和冷热混合架构之间踩过的坑，给出可直接落地的选型口径与调优参数。

## 一、业务故障与持久化选型背景

### 1.1 内存断点丢状态的三次教训

很多团队刚跑通 LangGraph 原型时，会顺手用 `MemorySaver` 做开发演示。它的确零依赖，但状态全在 Python 进程堆内存里，只要多副本部署或滚动发版，对话链路立刻断掉。

去年我们上线客服工单 Agent 时就吃过三次亏。第一次是 Kubernetes 滚动升级，老 Pod 在 `terminationGracePeriodSeconds` 内还没吐完回复，新 Pod 接流量后直接报 `thread_id` 状态不存在。

第二次更隐蔽：某个异步工具调用耗时 14 秒触发超时重试，请求被负载均衡打到另一台副本，结果 Agent 忘了自己已经扣过一次退款额度，差点造成重复打款。

第三次发生在压测期间。单副本常驻 4 万个活跃会话，平均每个状态快照携带 18 KB 上下文，加上历史版本残留，内存占用一路飙到 26 GB，最终被容器 OOM Killer 直接杀掉。

### 1.2 核心持久化方案横评

踩完内存坑后，我们把 LangGraph 生态里常见的四种 Checkpointer 方案拉到同一张桌上做评估。选型不能只看读写延迟，还要同时看事务一致性、时间旅行回放、运维成本与 TTL 淘汰能力。

| 方案 | 底层存储 | P99 写延迟 | 历史回放 | 原生 TTL | 多副本 | 适用场景 |
| --- | --- | --- | --- | --- | --- | --- |
| `MemorySaver` | 进程内存 | < 0.2 ms | 仅单进程 | 无 | 不支持 | 本地调试、单测 |
| `SqliteSaver` | 本地文件 | 3～12 ms | 完整链 | 需自写脚本 | 仅单机 | 桌面工具、批处理 |
| `RedisSaver` | Redis Stack | 1.2～4.5 ms | 需控深度 | 原生支持 | 支持 | 高并发热会话 |
| `PostgresSaver` | PostgreSQL 14+ | 8～28 ms | 完整 ACID | 需定时清理 | 支持 | 长审批、审计回放 |

从这张表能看出一个很现实的工程矛盾：高频多轮对话追求极致低延迟和自动过期，而长周期工作流要求强一致性、可靠落盘和随时按 `checkpoint_id` 回到任意一步重放。

### 1.3 什么场景必须强持久化

并不是所有图执行都需要把每一步写进关系型数据库。我通常按「丢掉当前状态后的业务代价」给业务分级，避免一刀切把所有流量砸向主库。

- **S0 级（无状态问答）**：单轮检索加生成，没有副作用工具调用，甚至可以不挂 Checkpointer，直接由网关记录日志。
- **S1 级（短时多轮会话）**：通常在 2～24 小时内结束，允许极小概率降级重试，优先选带 TTL 的 Redis。
- **S2 级（带人工中断审批）**：流程可能挂起 3 天到 30 天，中间夹杂外部系统回调，必须落 PostgreSQL 并做定时备份。
- **S3 级（金融/合规审计）**：要求精确还原模型在每个节点的输入输出、工具参数和版本号，必须用 Postgres 保留完整链并归档到对象存储。

## 二、状态快照结构与写入路径拆解

### 2.1 三类数据写入的真实放大

做性能调优前，必须先搞清 LangGraph 在一次 `ainvoke` 里到底往存储里塞了什么。很多同学误以为一个节点只写一条记录，实际落盘数据远比想象中密集。

每执行一个 Superstep，Checkpointer 至少会写入三类信息：当前图的元数据快照 `checkpoint`、各通道增量值或大对象 `blobs`，以及并行节点尚未合入主快照前的挂起写入 `writes`。

如果一个图有 6 个节点、平均每步修改 3 个状态字段、再叠加流式中间态记录，单次用户提问往往会触发 12～24 次存储写操作。如果状态里又塞了原始网页 HTML 或长 RAG 召回列表，写放大系数会轻松突破 10 倍。

```mermaid
flowchart TD
    A["客户端请求 (thread_id)"] --> B["LangGraph 执行引擎"]
    B --> C{"Checkpointer 路由策略"}
    C -->|"高频短会话 / 热状态"| D["Redis Checkpointer (TTL 24h)"]
    C -->|"长周期中断 / 审计态"| E["Postgres Checkpointer (ACID)"]
    D -->|"会话挂起超阈值或触发 interrupt"| F["异步归档任务"]
    F --> E
    E -->|"超 30 天冷数据"| G["对象存储归档 + 分区卸载"]
    D --> H["状态读回与断点恢复"]
    E --> H
```

这张架构图里藏着一个关键设计原则：不要把 Checkpointer 当成业务明细库。凡是能用 ID 引用的大文件、知识库原文、PDF 解析文本，都应该提前存到对象存储或业务表，State 里只留轻量引用句柄和摘要。

### 2.2 序列化开销与体积基线

LangGraph 默认使用 `JsonPlusSerializer` 对通道状态序列化，在 Postgres 中会以 `jsonb` 或 `bytea` 形态存储，在 Redis 中则常见 JSON 文档或二进制字段。

我在测试环境采样了 5 万条真实客服会话快照，发现一个反直觉现象：真正拖慢写入的往往不是 SQL 解析，而是反复序列化不断膨胀的 `messages` 列表。

当对话进行到第 25 轮时，如果不做消息裁剪或摘要压缩，单条 `checkpoint` 的 `messages` 字段会占到总字节数的 78% 以上。而且每次新 Superstep 都会再次引用或落盘变化后的通道值，数据库磁盘增长很快失控。

因此，在谈数据库选型之前，我都会先让团队在图状态里加上两条硬约束：单条消息正文超过 8 KB 必须转存引用；`messages` 超过 20 轮必须触发滑动窗口摘要，仅保留关键槽位和近期上下文。

## 三、Postgres 表结构与写入调优

### 3.1 连接池与 Saver 初始化

线上使用 `AsyncPostgresSaver` 时，最容易踩的第一个坑就是直接传裸连接字符串或使用过小的默认连接池。一旦并发上到 150，所有协程都在排队等连接，监控上看起来像是 Postgres 变慢了，其实是客户端池干涸。

生产环境我统一使用 `psycopg_pool.AsyncConnectionPool` 显式管理池大小、空闲超时与预检参数，并且把建表逻辑 `setup()` 放到发布脚本里，而不是每次 Worker 启动都并发跑一次。

```python
from psycopg.rows import dict_row
from psycopg_pool import AsyncConnectionPool
from langgraph.checkpoint.postgres.aio import AsyncPostgresSaver

async def build_pg_checkpointer(dsn: str) -> AsyncPostgresSaver:
    pool = AsyncConnectionPool(
        conninfo=dsn,
        min_size=10,
        max_size=40,
        timeout=5.0,
        max_lifetime=1800,
        kwargs={"autocommit": True, "prepare_threshold": 0, "row_factory": dict_row},
        open=False,
    )
    await pool.open(wait=True)
    saver = AsyncPostgresSaver(pool)
    return saver
```

注意 `autocommit=True` 和 `prepare_threshold=0` 这两个参数。前者满足 `setup()` 建索引等 DDL 要求。

后者在接入 PgBouncer 事务池模式时极为关键，能彻底避免预编译语句冲突报错 `prepared statement already exists`。

### 3.2 表膨胀根因与索引治理

PostgreSQL 底层采用 MVCC 多版本并发控制。LangGraph 在高频更新和定期删除旧快照后，如果 `autovacuum` 跟不上写入速度，表里会堆积大量死元组（dead tuples），导致磁盘空间只增不减、索引扫描变慢。

我们那次 10 天暴涨到 92 GB 的事故，事后查 `pg_stat_user_tables` 发现 `checkpoint_writes` 表的死元组比例高达 63%，而有效数据只有 31 GB。

原因是默认的 `autovacuum_vacuum_scale_factor = 0.2` 对亿级大表太迟钝，要累积上千万条死行才清理一次。

下面这段 SQL 是我在每个线上 Postgres 实例上线前都会执行的巡检与治理脚本，用于调整高频表的自动清理阈值并建立针对时间范围清理的辅助索引：

```sql
ALTER TABLE checkpoints SET (
  autovacuum_vacuum_scale_factor = 0.02,
  autovacuum_analyze_scale_factor = 0.01,
  autovacuum_vacuum_cost_limit = 2000
);

ALTER TABLE checkpoint_writes SET (
  autovacuum_vacuum_scale_factor = 0.01,
  autovacuum_vacuum_cost_delay = 5
);

SELECT relname, n_live_tup, n_dead_tup,
       round(100.0 * n_dead_tup / GREATEST(n_live_tup + n_dead_tup, 1), 2) AS dead_pct,
       pg_size_pretty(pg_total_relation_size(relid)) AS total_size
FROM pg_stat_user_tables
WHERE relname LIKE 'checkpoint%'
ORDER BY pg_total_relation_size(relid) DESC;
```

除了调低 `autovacuum` 阈值，我强烈建议按周执行增量归档清理，而不是一次性 `DELETE` 三千万条历史行。大事务删除不仅会锁死 WAL 写入，还会瞬间制造海量复制延迟。

### 3.3 高可用部署与核心参数表

当 Postgres 承载生产 Agent 状态时，它不再是边缘工具库，而是与核心订单库同级的关键路径依赖。我通常会单独拆出一个实例或独立逻辑库，避免分析查询和慢报表抢占 Checkpointer 的 IO 预算。

| 参数项 | 默认值 | 推荐生产值 | 调整原因与影响 |
| --- | --- | --- | --- |
| `max_connections` | 100 | 300（配 PgBouncer） | 防止多副本扩缩容直接打爆连接数 |
| `shared_buffers` | 128 MB | 物理内存的 25% | 提高热点 `thread_id` 与 B-Tree 命中率 |
| `work_mem` | 4 MB | 16～32 MB | 降低按 `checkpoint_id` 排序落盘概率 |
| `wal_compression` | off | `lz4` 或 `zstd` | 快照 JSON 压缩比高，可减少 40%+ WAL 流量 |
| `synchronous_commit` | on | 核心 `on` / 普通 `local` | 普通对话降为 `local` 可砍掉一半写抖动 |
| `checkpoint_completion_target` | 0.9 | 0.9 | 平滑刷盘，避免周期性 IOPS 尖峰 |

对于 `checkpoint_blobs` 体积特别大的场景，我还会在表层开启 `LZ4` TOAST 压缩（PostgreSQL 14+ 支持）。实测文本对话与工具 JSON 的压缩率稳定在 3.2～4.5 倍，刷盘带宽和存储费用同步下降七成以上。

## 四、Redis 持久化模型与内存控制

### 4.1 键结构、TTL 与刷新策略

把热点会话切到 Redis 之后，最直观的感受是 P99 延迟从 25 ms 直接掉到 3 ms 以内。但 Redis 是一把双刃剑：如果不设计好 TTL 和内存上限，半个月就能把 64 GB 内存塞满，触发全站写入拒绝。

使用官方 `AsyncRedisSaver`（基于 Redis Stack / Redis 8 的 RediSearch 与 JSON 能力）时，我一定会显式传入 `ttl` 配置，并把 `refresh_on_read` 按业务语义分开设置。比如审批草稿可以在读取时续期，但临时搜索会话则应按写入时间自然过期。

```python
from langgraph.checkpoint.redis.aio import AsyncRedisSaver

async def build_redis_checkpointer(redis_url: str) -> AsyncRedisSaver:
    ttl_config = {
        "default_ttl": 1440,        # 默认 24 小时（分钟）
        "refresh_on_read": True,    # 活跃会话读取时自动续期
    }
    saver = AsyncRedisSaver(
        redis_url=redis_url,
        ttl=ttl_config,
    )
    await saver.asetup()
    return saver
```

需要留意 Redis 版本兼容性。`langgraph-checkpoint-redis` 依赖 RedisJSON 和 RediSearch 做复杂查询与元数据过滤。

如果你的托管库是普通开源 Redis 6.2 且无法装模块，启动 `asetup()` 会直接报 `unknown command 'FT.CREATE'`。

### 4.2 内存淘汰与持久化的红线

很多人以为给 Redis 设了 `allkeys-lru` 就能高枕无忧，这在 Checkpointer 场景下其实非常危险。因为 `allkeys-lru` 可能会在你不知情的情况下，把一个刚刚执行完扣款工具、等待下一跳确认的活跃会话状态静默驱逐掉。

正确的做法是严格划分独立 Redis 实例或逻辑边界，把淘汰策略设为 `noeviction`，同时依靠业务侧精确 TTL + 内存水位 75% 告警来控制容量。如果确实需要 AOF 落盘兜底，必须权衡 `everysec` 策略下的 1 秒丢数窗口。

```yaml
# redis-checkpointer.conf 关键片段
maxmemory: 32gb
maxmemory-policy: noeviction
appendonly: yes
appendfsync: everysec
auto-aof-rewrite-percentage: 100
auto-aof-rewrite-min-size: 512mb
activedefrag: yes
save: "900 1 300 10"
lazyfree-lazy-expire: yes
lazyfree-lazy-eviction: no
```

这里最容易被忽略的是 `lazyfree-lazy-expire: yes` 和 `activedefrag: yes`。当某次营销活动结束后，几十万个对话键在同一分钟集中到期，如果不开启异步惰性删除，单线程主事件循环会瞬间卡顿数百毫秒，直接拉高全局超时率。

### 4.3 大 Key 与版本链膨胀控制

Redis 侧的第二个典型陷阱是「单线程下长历史列表」。如果某个超长对话在一个 `thread_id` 下连续运行了 300 步，加上并行子图产生的大量 `writes`，关联索引与 JSON 文档体积可能飙升到几 MB。

我的经验阈值是：单个 checkpoint JSON 超过 64 KB 就必须打预警日志，超过 256 KB 直接阻断入库或降级写对象存储引用。同时每周巡检一次 `redis-cli --bigkeys`，及时揪出把整份 CSV 数据塞进 Agent State 的违规节点。

## 五、压测对比：延迟、吞吐与成本

### 5.1 基准压测环境与口径

为了让团队不再靠感觉争论选型，我在同一可用区搭了一套等预算的压测环境，使用相同的 6 节点带条件分支测试图（含 2 次工具调用 mock 与 12 轮历史消息），分别压测 100、500、1000 并发。

- **计算节点**：4 台 8C16G 应用 Pod，Python 3.11 + `uvicorn` 多进程；
- **Postgres 侧**：8C32G 托管高可用主备实例，NVMe SSD 500 GB，前挂 PgBouncer；
- **Redis 侧**：8C32G Redis Stack 集群（主从 + AOF everysec），实际可用分片内存 24 GB；
- **监控采集**：客户端记录端到端 Checkpointer 读写耗时，服务端采集 CPU、IOPS、内存增速与磁盘写放大。

下面是一次 500 并发持续 30 分钟压测导出的典型汇总指标 JSON，后续告警基线就是基于这份样本定的：

```json
{
  "benchmark": "lg_checkpointer_500c_30m",
  "payload_avg_kb": 19.6,
  "postgres": {
    "p50_ms": 6.4,
    "p95_ms": 17.8,
    "p99_ms": 31.2,
    "tps_writes": 3840,
    "cpu_pct": 74.5,
    "monthly_cost_rmb": 4200
  },
  "redis": {
    "p50_ms": 1.1,
    "p95_ms": 2.8,
    "p99_ms": 5.6,
    "tps_writes": 9620,
    "mem_growth_gb_per_day": 4.8,
    "monthly_cost_rmb": 5100
  }
}
```

### 5.2 不同并发档位实测对比

把三档并发的数据放到一起看，差距比单点压测更有说服力。100 并发时两者的体验几乎无感；一旦跨过 500 并发门槛，磁盘 IO 和内存价格这两条曲线就会彻底分化。

| 并发 | 方案 | 写 P50 | 写 P95 | 写 P99 | 峰值 QPS | 7 天增量 | 先出瓶颈 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 100 | Postgres | 3.8 ms | 9.2 ms | 15.6 ms | 1,120 | 14.2 GB | 无 |
| 100 | Redis | 0.9 ms | 1.9 ms | 3.4 ms | 1,450 | 8.6 GB | 无 |
| 500 | Postgres | 6.4 ms | 17.8 ms | 31.2 ms | 3,840 | 56.5 GB | WAL / 死元组 |
| 500 | Redis | 1.1 ms | 2.8 ms | 5.6 ms | 9,620 | 33.6 GB | 内存 / AOF |
| 1000 | Postgres | 14.7 ms | 48.5 ms | 112.4 ms | 5,100 | 118.0 GB | CPU / 锁竞争 |
| 1000 | Redis | 1.6 ms | 4.3 ms | 9.8 ms | 16,400 | 69.2 GB | 带宽 / 倾斜 |

这组数字揭示了一个很务实的真相：如果你的系统日常峰值不超过 300 并发、每步模型推理本身都要 800 ms～2 s，那么 Postgres 多出来的 10 ms 写延迟只占总耗时的 1% 不到，完全没必要为了省几毫秒硬上 Redis 集群。

反过来，如果你的 Agent 内部有大量并行子图 fan-out、高频状态微步流转，或者单个租户峰值 QPS 动辄数千且对话 24 小时后就失活，那么纯 Postgres 很快会被写放大拖垮，Redis 才是更省心的第一道防线。

### 5.3 存储成本与生命周期账本

压测时团队往往只看峰值 QPS，却漏算了「静态存储单价」。同样存 1 TB 历史会话快照，SSD 云盘加压缩每个月只要几百元；要是全堆在 Redis 内存里，每个月至少是几万元的账单。

我的估算习惯是：活跃期 ≤ 48 小时的热数据放在内存里换低延迟；凡是需要留存 7 天以上的长会话和审计链，哪怕写入慢 15 ms，也要落盘到 Postgres 乃至定期归档对象存储。

## 六、冷热分层与混合存储落地架构

### 6.1 路由判断与双层接口设计

上线一年后，我们的生产平台稳定在了「Redis 热层 + Postgres 冷层」的混合架构上。其实实现成本并不高，核心是在业务编译图时根据 `thread_id` 或租户等级注入不同后端，并给需要人工中断的长流程做显式持久化提升。

下面这段精简后的路由封装演示了我在项目里的真实做法：短会话默认走 Redis；一旦某个流程标记 `durable=True` 或进入 `interrupt` 挂起，则切换或双写落到 Postgres，确保几天后审批人点击通过时状态绝对还在。

```python
from langgraph.checkpoint.base import BaseCheckpointSaver

class TieredCheckpointerRouter:
    def __init__(self, hot: BaseCheckpointSaver, cold: BaseCheckpointSaver):
        self.hot = hot
        self.cold = cold

    def pick(self, workflow_type: str, durable: bool = False) -> BaseCheckpointSaver:
        if durable or workflow_type in {"approval", "refund", "audit_agent"}:
            return self.cold
        return self.hot

    async def promote_to_cold(self, config: dict) -> None:
        tup = await self.hot.aget_tuple(config)
        if tup is None:
            return
        await self.cold.aput(config, tup.checkpoint, tup.metadata, {})
```

需要提醒的是，`promote_to_cold` 只迁移当前最新快照与元数据，如果你还需要把中间并行节点的挂起 `writes` 一并搬迁，记得再补一次 `aput_writes`。在我的场景里，只在节点边界且 `pending_writes` 为空时执行提升，实现简单且零竞态。

### 6.2 典型业务场景选型矩阵

为了方便不同业务线快速对号入座，我把过去一年沉淀的选型结论整理成下面这张决策表，基本覆盖了 90% 的线上 Agent 形态。

| 业务场景 | 推荐后端 | 留存周期 | 配套策略 | 取舍原因 |
| --- | --- | --- | --- | --- |
| 售前导购机器人 | Redis | 6～12h | 消息窗口裁剪 | 客流脉冲高，无需长存 |
| 运维告警排查 | Redis + PG | 热 24h / 冷 90d | 结论异步入库 | 试错多，仅结论需审计 |
| 财务报销审批 | Postgres | 90d + 归档 | 独立主备备份 | 挂起久，禁不住驱逐 |
| 代码多子图协作 | Redis | 24h | 产物外存对象 | fan-out 写频繁易膨胀 |
| 合规审计问答 | Postgres | 180d～3y | 分区 + 只读库 | 监管要求完整回溯 |

### 6.3 历史数据归档与版本回退

无论最终选 Postgres 还是混合架构，都必须提前写好「TTL 清理 + 冷数据归档 + Schema 变更回退」三条底线流程。

在 Postgres 里，我们每晚 03:00 跑分批清理：每批 `LIMIT 5000` 删除超 30 天已完结的 `thread_id`，批间 `sleep 200ms`，防止复制延迟尖刺。

同时在升级 LangGraph 小版本前，一定先在影子库验证 `checkpoints` 表结构迁移是否向后兼容。

## 七、线上故障排查与容量治理实战

### 7.1 一套日常巡检命令行脚本

故障发生时最怕临时翻文档拼 SQL 和 Redis 命令。我把日常最常用的连接池水位、Postgres 慢查询、Redis 内存碎片率与大 Key 抽检打包进了一组 Bash 巡检命令，接在发布前和每周例行巡检里。

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "=== 1. Redis 内存与碎片率 ==="
redis-cli -u "$REDIS_URL" INFO memory | grep -E "used_memory_human|maxmemory_human|mem_fragmentation_ratio"
redis-cli -u "$REDIS_URL" INFO stats | grep -E "evicted_keys|expired_keys"

echo "=== 2. Postgres 活跃连接与表体积 ==="
psql "$PG_DSN" -c "SELECT state, count(*) FROM pg_stat_activity WHERE datname = current_database() GROUP BY state;"
psql "$PG_DSN" -c "SELECT relname, pg_size_pretty(pg_total_relation_size(relid)) FROM pg_stat_user_tables WHERE relname LIKE 'checkpoint%';"
```

这套命令有个很实用的判断基准：如果 Redis 的 `evicted_keys` 从 0 跳变成正数，说明容量规划已经失守，必须立刻排查 TTL 泄漏或紧急扩容；如果 Postgres 的 `idle in transaction` 超过 10 条，多半是业务侧异常退出没释放事务，很快会挡住 `autovacuum`。

### 7.2 容量估算公式与告警阈值

做季度预算评审时，我通常用下面这套速查模板反推存储水位和告警阈值，提前两周发现增长拐点。

```text
日增原始数据量(GB) = 日均对话数 * 每轮平均Superstep数 * 每次写入快照均值(KB) / 1024 / 1024
Postgres 含索引与膨胀预算 = 日增原始数据量 * 留存天数 * 2.8 (保守系数)
Redis 内存安全水位 = 日增热数据量 * TTL天数 * 1.6 (含索引与碎片缓冲)

核心告警阈值建议：
- Postgres 连接池使用率 > 75% (Warning) / > 90% (Critical)
- Postgres 死元组占比 > 25% 持续 2 小时 (Warning)
- Redis 内存使用率 > 70% (Warning) / > 85% (Critical)
- Redis 单个 checkpoint > 64 KB (Warning) / > 256 KB (阻断并报警)
- Checkpointer 写 P99 > 50 ms (PG) / > 15 ms (Redis) 持续 5 分钟
```

注意公式里的 `2.8` 和 `1.6` 这两个系数不是拍脑袋来的。它们分别覆盖了 Postgres 的 B-Tree 索引、MVCC 死元组及 WAL 冗余，以及 RedisJSON 的元数据、RediSearch 倒排索引与内存分配碎片，少算一个系数都会在业务高峰期被现实教做人。

## 八、六个高频坑与上线前检查清单

### 8.1 生产六个高频坑汇总

结合过去一年在三个业务线上的排查记录，我把最容易复现的六个高危坑位浓缩成下面这张对照表，新项目上线前照着避开能少熬好几个通宵。

| 序号 | 坑位 | 现象 | 根因 | 修复 |
| --- | --- | --- | --- | --- |
| 1 | 裸用 `MemorySaver` | 发版丢会话、重复调工具 | 状态存单进程内存 | 禁用于线上，按级选 Redis/PG |
| 2 | `messages` 膨胀 | 20 轮后写入变慢 5 倍 | 全文反复序列化落盘 | 大文本外存 + 20 轮摘要 |
| 3 | PgBouncer 冲突 | 报 `prepared statement` | 事务池复用冲突 | `prepare_threshold=0` |
| 4 | Postgres 死元组 | 30 GB 数据占 90 GB+ | 默认 `autovacuum` 过钝 | 阈值调 0.01～0.02 + 分批删 |
| 5 | 误配 `allkeys-lru` | 长审批流随机失忆 | 满内存静默驱逐 | 改 `noeviction` + 精确 TTL |
| 6 | 缺 Stack 模块 | `asetup()` 报 `FT.CREATE` | 镜像无 JSON/Search | 用 Redis Stack / Redis 8 |

### 8.2 上线前检查清单

每次把新的 LangGraph Agent 推进生产灰度前，我都会按下面这张检查表逐项打勾验收，确保持久化层不会成为整条链路里最先崩塌的短板。

| 类别 | 检查项 | 验收标准 | 必查 |
| --- | --- | --- | --- |
| 分级边界 | 完成 S0～S3 业务分级 | 短会话/长审批路径明确 | 是 |
| 状态体积 | 大字段外存与消息裁剪 | 单条 P95 < 32 KB | 是 |
| Postgres | 连接池与 `autovacuum` 调优 | 池配 PgBouncer，阈值 ≤ 0.02 | 是 |
| Redis | 模块兼容与 `noeviction` | `asetup()` 通过，全前缀设 TTL | 是 |
| 归档清理 | 分批清理脚本挂定时任务 | 单批 ≤ 5000 行无延迟尖刺 | 是 |
| 监控演练 | 延迟/水位/驱逐告警上线 | 完成 Pod 重启断点恢复演练 | 是 |
| 版本兼容 | 升级前完成影子库验证 | 历史 `thread_id` 可正常回放 | 是 |

回过头看，LangGraph Checkpointer 选型从来不是「Postgres 好还是 Redis 好」的二选一。真正决定系统能稳多久的，是你有没有提前管住状态体积、把好生命周期边界，并让每种存储干它最擅长的那件事。
