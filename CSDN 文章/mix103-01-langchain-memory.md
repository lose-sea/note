# LangChain 会话记忆管理：从短期缓存到长期存储的工程实践

> 上线第三天，我当着运营团队演示客服机器人，翻车了。用户先问"帮我查昨天的退款进度"，我追问了两句，再问"那笔退款到账了吗"，机器人一本正经地回答：我们没有聊过退款。
>
> 查日志才发现，会话记忆只存在进程内存里，负载均衡一转实例，上下文就没了。这篇我把从短期缓存到长期存储的完整改造过程写出来，故障现场、三层模型、检查清单一应俱全。

坦白讲，第一版设计报告里三层架构画得漂漂亮亮，可真正推动改造的，是事故群里那句“重启一下就又能用了”。功能 bug 可以糊过去，记忆丢了没法糊，用户不会原谅一个装傻的客服。

## 一、先看一次真实故障现场

那个机器人是典型的 RAG 问答服务：LangChain 0.2 组装检索链，ConversationBufferWindowMemory 记上下文，FastAPI 对外提供接口，K8s 起了三个副本。

服务拓扑也不复杂：网关进来打 FastAPI，LangChain 起检索链，向量库检不到就退化成纯生成。可恰恰是这种“够用就好”的架构，把记忆这种横切需求挤到了最容易被忽略的位置，等它出问题时已经是系统性故障。

### 1.1 故障现场还原

故障现象有三个。第一，多轮追问时前后矛盾，改口的需求一概记不住；第二，会话一多，接口延迟从 300ms 一路涨到 4 秒；第三，监控里 OOM 每天至少两次，重启完接着崩。

根因也不复杂：记忆对象默认创建在进程里，三个实例各自持有一份，互相不同步，也不落盘。

```python
from langchain.memory import ConversationBufferWindowMemory

mem = ConversationBufferWindowMemory(k=5)

def chat(session_id: str, text: str) -> str:
    history = mem.load_memory_variables({})["history"]
    answer = llm.invoke(build_prompt(history, text))
    mem.save_context({"input": text}, {"output": answer})
    return answer
```

这段代码看着人畜无害，拆开全是坑。k=5 只兜最近五轮，进程一重启全部清零；多副本各聊各的，同一用户被轮询到别的实例就失忆；窗口不算 token，一次长文档粘贴就能把上下文顶爆。

我拉了当天 14:00 到 15:00 的访问日志，1200 次对话里 34% 超过五轮。三分之一的用户都在用"失忆模式"聊天，运营演示只是恰好撞上了。

止损动作分两步：先给接口加 session_id 校验，把不一致问题暴露到日志；再紧急把 k 提到 20 顶着，同时启动下面的改造。

排查顺序我建议反过来：先看指标，再翻日志，最后才审代码。我把请求量、错误率、内存占用三张曲线拉出来，故障窗口对得严丝合缝，定位时间从三个小时压缩到四十分钟。

还有一条容易被忽略：压测通过不等于线上安全。压测只打了单实例，多副本的会话漂移完全没覆盖，这类问题只有灰度流量进来才看得见。

### 1.2 四条路线的取舍

当时摆在我面前四种方案，我列了一张对比表逐个过了一遍。

| 方案 | 存储位置 | 优势 | 主要劣势 |
| --- | --- | --- | --- |
| 内存窗口 | 进程内列表 | 实现最简单、零延迟 | 多实例不同步、重启即丢 |
| Redis 窗口 | Redis List | 跨实例共享、秒级过期 | 只有最近 N 条，无长期记忆 |
| 滚动摘要 | LLM 生成摘要 | Token 可控、有全局脉络 | 每轮多一次 LLM 调用 |
| 向量召回 | 向量数据库 | 语义检索、支持长期记忆 | 架构复杂、需要异步写入 |

结论是单一方案都不够用。最终我按三层模型落地：短期用 Redis 窗口，中期用滚动摘要，长期用向量库召回，各管一段。

选型之前我还量过两条硬指标：单会话平均 8.7 轮、平均消息长度 214 个字符。这组数字直接决定窗口参数和存储容量，比任何经验值都靠谱，也让我砍方案时有据可依，而不是拍脑袋。

## 二、梳理记忆管理的三层模型

三层模型的核心，是把记忆按生命周期拆成三个独立组件。短期管最近几轮，中期管会话脉络，长期管跨会话的事实沉淀。

### 2.1 记忆类的抽象关系

LangChain 把记忆抽象成两个方法：load_memory_variables 负责读，save_context 负责写。上层 Prompt 只接触 history 变量，根本不关心背后是窗口还是向量库，组合替换都很方便。

```yaml
memory:
  short_term:
    type: window
    max_rounds: 10
    max_token_limit: 2048
    expire_seconds: 1800
  mid_term:
    type: summary
    trigger_tokens: 3500
    keep_raw_rounds: 10
  long_term:
    type: vector
    store: milvus
    retriever_k: 3
    write_batch: 50
```

这是我最终落地的配置。三个组件各司其职，互不干扰，改参数不用动业务代码。窗口参数、摘要阈值、召回条数全部收敛在这一个文件里，评审和调优都方便。

版本上也有讲究：LangChain 0.1 时代的 Memory 类把消息存储细节耦合在一起，0.2 之后拆成接口与实现，我们升级时业务代码几乎没动，只换了组装方式。选版本要跟着上游节奏，锁一个长期维护的基线，别追新追出兼容性债务。

### 2.2 读写时机与数据流

整条链路建议先画图再写代码。我的版本长这样：

```mermaid
flowchart TD
    A[用户输入] --> B{窗口命中?}
    B -- 是 --> C[拼接最近 N 轮]
    B -- 否 --> D[初始化会话上下文]
    C --> E{累计 Token 超阈值?}
    E -- 是 --> F[滚动摘要压缩]
    E -- 否 --> G[调用 LLM]
    F --> G
    G --> H[异步写长期记忆]
    H --> I[(向量库)]
    G --> J[返回给用户]
```

读的时机只有一个：请求开头。先查 Redis 窗口，再按需召回向量库的历史事实，最后一起拼进 system prompt。

写有两个时机：对话中同步写 Redis，对话结束丢进队列异步写向量库。绝不在响应路径上等向量写入，否则一个慢查询就能拖垮全部请求。

链路里我特意留了一个开关：压测时关闭异步写入，只测同步链路，把向量库的影响从端到端指标里剥出来。哪一段慢、哪一段该优化，一眼看得明白，省得团队互相甩锅。

## 三、短期记忆：缓存里的窗口

短期记忆的目标只有一个：让最近的对话上下文在多实例之间共享，同时把延迟和内存成本按住。

这块我前后迭代了三版：第一版纯内存列表，第二版加线程锁，第三版才换成 Redis。换 Redis 那版改动最小、收益却最大，说明底座选对了，后面只是填坑。

### 3.1 窗口参数如何定

窗口大小不能拍脑袋。我压测了三组：k=5 时 6% 的追问答错，k=20 时延迟翻倍但准确率只提升 2%，k=10 是性价比拐点。

最终我采用条数与 Token 双上限：最多 20 条消息，累计不超过 2048 token，谁先超就裁谁。只数条数会踩坑，长文本一条能顶十条。

搭配的 key 设计也值得说明：会话键统一为 tenant:user:session 三段式，例如 acme:u_1024:sess_09，既避免跨租户碰撞，排查问题时也能一眼看出归属。

### 3.2 缓存的淘汰策略

Redis 实现窗口很顺手，List 天然支持追加和裁剪，一条命令搞定。

```python
import redis, json

r = redis.Redis.from_url("redis://localhost:6379/1",
                         socket_timeout=1)

def push(session_id: str, role: str, content: str) -> None:
    key = f"chat:{session_id}"
    item = json.dumps({"role": role, "content": content},
                      ensure_ascii=False)
    r.rpush(key, item)
    r.ltrim(key, -20, -1)      # 只留最近 20 条
    r.expire(key, 1800)        # 滑动过期，30 分钟无交互即清

def load(session_id: str) -> list[dict]:
    raw = r.lrange(f"chat:{session_id}", 0, -1)
    return [json.loads(x) for x in raw]
```

三个细节必须注意：ltrim 每次写入后都执行，列表才不会无限膨胀；expire 每次写入刷新一次，实现的是滑动过期；json.dumps 记得 ensure_ascii=False，否则中文变 \uXXXX，存储翻倍还难排查。

| 淘汰策略 | 触发条件 | 优点 | 适用场景 |
| --- | --- | --- | --- |
| FIFO 裁剪 | 条数超上限 | 实现简单、无额外成本 | 短会话闲聊 |
| TTL 过期 | 超过 30 分钟 | 自动释放占用 | 高并发客服 |
| Token 截断 | 累计超 2048 | 成本可控、输出稳定 | 长文档问答 |

还有两个生产细节。Redis 挂掉时不能让主流程崩：读失败返回空历史，写失败重试一次后丢给告警。连接池建议单独建，别跟业务共用，晚高峰 Redis 延迟从 1ms 涨到 15ms 时，连接池之间不会互相挤兑。

上线后实测：Redis 窗口解决了多实例一致性问题，P95 从 4 秒回到 600ms，OOM 归零，实例内存从 8G 降到 4.2G。

还有一处性能优化值得一提：窗口内容在请求内会被读取两次，一次拼接 Prompt，一次写日志，我改成单次读取后内存复用，省掉了 30% 的 Redis 往返。这个量级在小并发下看不出来，并发上千时立竿见影。

## 四、长期记忆：向量库语义召回

窗口解决的只是最近几轮。用户隔天回来说"上次那个退款方案"，窗口早过期了，需要语义级召回补位。

### 4.1 写入与召回时机

写入走异步，放在对话结束之后，绝不阻塞响应。每条消息带 session_id 与时间戳两个元数据，检索按 session_id 过滤，防止会话串味。

时序上我踩过一个具体教训：最初在每条回复产出的瞬间就提交写入任务，结果用户连续追问时，前面几轮的 embedding 还在队列里，窗口已经有新内容，召回结果总是滞后。后来改成“当前轮结束且下一轮未到达超时 5 秒”才批量提交，滞后问题才消失。

```sql
CREATE TABLE chat_memory (
  id           BIGINT PRIMARY KEY AUTO_INCREMENT,
  session_id   VARCHAR(64)  NOT NULL,
  role         VARCHAR(16)  NOT NULL,
  content      TEXT         NOT NULL,
  vector_id    VARCHAR(64),
  tenant_id    VARCHAR(32)  NOT NULL DEFAULT 'default',
  created_at   DATETIME(3)  NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
  KEY idx_session_time (session_id, created_at),
  KEY idx_tenant (tenant_id)
) ENGINE = InnoDB DEFAULT CHARSET = utf8mb4;
```

这张表是记忆的明细落库，也是审计和补偿的数据源。注意 vector_id 只是外键引用，向量本身不放在 MySQL。tenant_id 是后来补的，第六章细说。

批量写的参数我调过一轮：每批 50 条、每 5 秒 flush 一次，写入尖峰从每秒 120 次降到 20 次，向量库的 CPU 占用下降了 70%。

队列的长度也要监控。我设了两个阈值：积压超过 500 条给 warning，超过 2000 条直接切降级模式，临时关闭长记忆写入，宁可少记不可阻塞主流程。这一条救过我一次，向量库凌晨升级时，主链路一点没受影响。

### 4.2 打分排序与过滤

召回的坑在排序。直接取相似度 top-k，三小时前的陈年旧事会排在最前面，必须加时间衰减。

```python
from langchain_community.vectorstores import Milvus

def remember(session_id: str, text: str) -> None:
    meta = {"session_id": session_id, "ts": int(time.time())}
    vectorstore.add_texts([text], metadatas=[meta])

def recall(session_id: str, query: str, top_k: int = 5) -> list:
    docs = vectorstore.similarity_search_with_score(
        query, k=top_k,
        filter={"session_id": session_id})
    ranked = []
    for doc, score in docs:
        age = time.time() - doc.metadata.get("ts", 0)
        decay = 1.0 if age < 86400 else 0.8   # 24h 内不打折
        ranked.append((doc.content, score * decay))
    return sorted(ranked, key=lambda x: x[1])[:3]
```

时间衰减调了两版。第一版系数 0.95，约等于没调；第二版按天猛降，隔三天的记忆几乎全部出局。折中方案：24 小时内不打折，超过一天打八折，一周以上直接不召回。

另一个高频坑：召回内容要拼进 system prompt，不要塞进对话历史。塞进 history，模型会把检索事实当成用户刚说的话，语义全乱。

嵌入模型也要提前压测。我对比了 bge-large-zh 和 text2vec：前者召回精度高 11%，单条 embedding 12ms，模型 1.3G 显存。线上 GPU 资源紧张，我最后选择精度优先，多花 2 核 CPU 做排队，值得。

召回质量还有一个容易被忽略的检查点：把线上真实会话的重写问题集导出一份，每个月回放一遍，看召回准确率有没有回退。模型、分词器升级都可能悄悄影响效果，不动手测根本发现不了。

## 五、记忆压缩：守住 Token 成本

老板给的红线是单次请求 token 不超过 4k。窗口 2k 加召回、加业务指令，轻松超线，压缩是必选项。

### 5.1 压缩的三个阈值

我设了三个阈值，全部来自压测。触发阈值：累计 token 超 3500 才压缩，压缩太频繁会引入额外 LLM 调用；保留原文：最近 10 轮原文不动，保证追问精度；单条上限：超过 800 字符的消息先裁剪首尾，再进窗口。

阈值不是定死就完事。每两周我会把线上 Token 分布拉出来看一眼，如果长会话占比明显变化，就跟着微调阈值。今年 6 月大促期间人均轮数从 6 涨到 11，我把触发阈值提到 4200，压缩次数反而少了，成本又降了一截。

### 5.2 摘要与裁剪的选择

摘要用滚动方式：旧内容合并成一段摘要，最近的原文保留。超限时再摘要一次，摘要越滚越短，但脉络不丢。

```python
from langchain.memory.summary import SummarizerMixin
from langchain_core.messages import HumanMessage

class TokenBudgetSummarizer(SummarizerMixin):
    def __init__(self, llm, max_tokens=3500, keep_rounds=10):
        self.llm = llm
        self.max_tokens = max_tokens
        self.keep_rounds = keep_rounds

    def trim(self, messages):
        total = sum(len(m.content) for m in messages)
        if total < self.max_tokens:
            return messages            # 没超限，原样返回
        head = self.summarize(messages[:-self.keep_rounds * 2])
        tail = messages[-self.keep_rounds * 2:]
        return [HumanMessage(content=str(head))] + tail
```

摘要 Prompt 里我固定写了一句"保留数字、金额、日期、编号"，这是踩坑换来的。不写这句，摘要会把具体数据缩写掉，改价改期全答乱。

| 指标 | 压缩前 | 压缩后 | 变化 |
| --- | --- | --- | --- |
| 平均 token 数 | 5800 | 2900 | -50% |
| 单次请求费用 | 0.11 元 | 0.055 元 | -50% |
| P95 延迟 | 2.1s | 1.4s | -33% |
| 追问正确率 | 86% | 84% | -2% |

2% 的正确率损失我盯了一周，集中在"改数字"场景。处理办法：摘要里凡是金额、日期、编号这类实体都加上"以原文为准"的锚点，命中锚点就把对应原文重新捞回来。

改完后正确率回到 85.5%，成本依然腰斩。按日活 3 万、人均 6 轮估算，一天省约 60 万 token，折算下来每月省出一台服务器的钱。

压缩还有个隐藏收益：长会话不再被截断性遗忘。以前窗口放不下就整段丢弃，用户追问两周前的细节直接答不上来；现在摘要把骨架留住，命中锚点再回捞原文，长尾会话的体验明显改善。

## 六、多会话隔离与安全边界

记忆是敏感数据。隔离和脱敏做不好，比功能故障更致命，合规审计也过不了。

### 6.1 隔离粒度的设计

隔离分三层。租户层：所有查询强制带 tenant_id；会话层：session_id 区分上下文；用户层：跨会话召回默认关闭，只有显式授权才允许共享用户画像类记忆。

```sql
SELECT content, created_at
FROM chat_memory
WHERE tenant_id = %s
  AND session_id = %s
ORDER BY created_at ASC
LIMIT 50;
```

SQL 里两个占位参数一个都不能省。业内出过真实事故：查询漏了 tenant_id，两个租户会话串号，用户 A 看到了用户 B 的历史对话，直接定性为重大安全事故。我把这条 SQL 列为代码评审必查项。

### 6.2 数据脱敏与审核

写入前做两级过滤：一级是规则脱敏，正则扫手机号、身份证、卡号；二级是 LLM 审核，对疑似敏感内容二次判断，命中就丢弃不落库。规则集中放配置，方便审计和更新。

```json
{
  "mask_rules": [
    {"name": "mobile",   "pattern": "1[3-9]\\d{9}",      "replacement": "[手机号已脱敏]"},
    {"name": "id_card",  "pattern": "\\d{17}[\\dXx]",     "replacement": "[证件号已脱敏]"},
    {"name": "bank_card","pattern": "(?:\\d{4}[- ]?){3}\\d{4}", "replacement": "[卡号已脱敏]"}
  ],
  "llm_audit": {"enabled": true, "min_confidence": 0.8},
  "retention_days": 180
}
```

脱敏的取舍是宁可多杀不可漏杀：实测误伤率约 5%，换来零泄露。保留策略 180 天，到期由定时任务物理删除，满足合规要求。

每次脱敏动作都写审计日志，谁触发、什么内容、怎么处理，一条不缺。半年后反查历史，能定位任意一条记忆的完整生命周期。

## 七、存储选型与横向扩展

三层记忆对应三种存储，选型核心是数据规模和访问模式。

### 7.1 三个存储的角色

Redis 管短期窗口，MySQL 管明细与审计，pgvector 管向量召回。经验是别图省事把所有记忆塞进同一个库，出问题互相拖累。

| 存储 | 角色 | 单库容量 | 瓶颈 | 选择理由 |
| --- | --- | --- | --- | --- |
| Redis | 短期窗口 | 千万条 | 内存 | 微秒级读写、天然过期 |
| MySQL | 长期明细 | 亿级 | 写入吞吐 | 事务审计、与业务同库 |
| pgvector | 向量召回 | 千万级 | 召回延迟 | 与 MySQL 同生态 |
| Milvus | 大规模向量 | 亿级 | 运维成本 | 千万级以后才划算 |

我当时的量级：日活会话 3 万，30 天累计约 90 万条消息。这个规模 pgvector 单机轻松扛住，检索 20ms 到 40ms。

设计上留了迁移口：表结构、召回接口都抽象好，将来单表超 1000 万再迁 Milvus，业务代码不动。

### 7.2 横向扩展的成本

扩展之前先把账算清楚。Redis 主从加哨兵，内存预算翻倍；向量从单机到分布式，延迟从 20ms 变 200ms 起步；异步写入队列引入消息丢失风险，又要补重试和补偿。

```bash
docker run -d --name chat-redis -p 6379:6379 redis:7-alpine
docker run -d --name chat-pg \
  -e POSTGRES_PASSWORD=changeit \
  -p 5432:5432 pgvector/pgvector:pg16
redis-cli -p 6379 ping        # 期望 PONG
pg_isready -h 127.0.0.1 -p 5432
```

我的结论：先单机，再分库，最后才上分布式。90 万条消息的阶段，单机 Redis 加 pgvector 足够，运维成本比上 Milvus 集群每月省五千。

容量公式记一条：内存预算等于峰值会话数乘以单会话窗口字节数再乘 3，留足余量。按 3 万日活、10% 峰值在线算，Redis 2G 起步、4G 安心。

扩容的操作要提前演练：我给自己定过规矩，Redis 内存水位超过 70% 就触发预案评审。预案里写清楚是加内存、加副本还是加分片，三种路径各自的成本和回滚方案都列出来，真到用时照着执行即可，不用现场拍脑袋。

从 3 万日活涨到 12 万日活，这套架构没动过。真正先告急的是 LLM 侧和 Redis 内存，跟存储选型关系不大。

## 八、六个高频坑与上线清单

坑都踩过不止一遍，写成表格给后来人当路标。

### 8.1 生产环境六个高频坑

| 坑位 | 典型现场 | 规避做法 |
| --- | --- | --- |
| 副本各自内存 | 多实例对话失忆 | 记忆一律外置 Redis/DB |
| 只数条数不数 token | 长文本顶爆上下文 | 条数与 Token 双上限 |
| 检索漏过滤条件 | 会话互相串场 | tenant_id 列为必查项 |
| 摘要吞掉精确数字 | 改价改期答错 | 摘要锚点加原文回捞 |
| 异步写无补偿 | 丢记忆查无原因 | 重试 3 次加死信队列 |
| 敏感信息直落库 | 合规审计不过 | 两级过滤加审计日志 |

这六条我每条都出过线上事故或接近事故。最后一条最贵：手机号脱敏漏了一条正则，合规整改花了三个工作日。

### 8.2 上线前检查清单

| 检查项 | 验收标准 | 状态 |
| --- | --- | --- |
| 多实例一致性 | 两实例轮询同一会话上下文不丢 |  |
| 窗口双上限 | 20 条或 2048 token，谁先到裁谁 |  |
| 召回隔离 | 查询带 tenant_id、session_id |  |
| 压缩阈值 | 3500 触发，正确率损失 <3% |  |
| 写入补偿 | 失败重试 3 次，死信可查 |  |
| 脱敏审计 | 命中率 100%，日志留存 180 天 |  |

这份清单我用在每次发布前，六个月没再出过记忆类故障。

最后留一句经验：记忆管理的本质不是选哪个库，而是把"读什么、写什么、什么时候写"定清楚，架构自然就稳了。

流程层面的建议是：变更记忆相关参数，一律先灰度一个会话池，例如将 5% 的流量切到新参数上观察半天，确认窗口命中率和召回准确率无回退再全量。参数不是理由，是可以用灰度数据说话的工程决策。

如果你正被"机器人装傻"折磨，不妨从本文的短期 Redis 窗口先改起。一天能验证效果，三天能上线，这是整条改造链路里性价比最高的一步。