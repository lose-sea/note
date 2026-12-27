# LangChain 向量库适配器开发实战：自定义 VectorStore 接口落地

> 线上知识库切到内部自研向量引擎后，我们试图硬套 LangChain 现成社区包，结果在批量幂等、元数据过滤和相似度分数归一化上连续踩雷。这篇文章记录了我从零设计、实现、压测到灰度上线自定义 `VectorStore` 适配器的完整工程路径，附带可直接复用的核心代码与上线清单。

## 一、为什么要自己写适配器而不是硬套

做 RAG 项目时，大家的第一反应往往是去 `langchain-community` 里找一个现成连接器。在 Demo 阶段这确实最快，十行代码就能跑通问答链路。

但一旦进入生产环境，尤其是企业内部已有统一向量底座（例如私有封装的检索网关、带多租户鉴权的搜索服务、或基于现有引擎改造的混合检索 API），现成包很快就会变成包袱。

### 1.1 现成集成的隐形限制

社区集成包为了兼顾最大公约数，通常会把底层能力压平到最简接口。遇到鉴权头动态刷新、租户隔离参数透传、自定义错误码分级重试时，你往往不得不去 monkey patch 它的私有属性。

另一个高频问题是依赖膨胀。有些集成包会连带拉入数十个间接依赖，甚至把 `numpy`、`pydantic`、`grpcio` 锁死在旧版本，导致与你现有的 LangChain 主版本冲突。

更重要的是，现成包很少暴露可控的幂等写入与分数语义说明。一旦上游文档重复入库或距离度量写反，排查起来非常耗费精力。

### 1.2 我们的真实故障现场

去年 Q4，我们接手了一个 480 万切片的客服知识库。当时团队为了省事，拿了一个通用 HTTP 向量库适配器通过反向代理对接内部检索网关。

上线第三天就出了两次事故。第一次是重跑增量同步任务时，适配器默认用随机 UUID 生成主键，导致同一批 6.2 万篇公告被写入两份，Top-3 召回里频繁出现两条一模一样的答案。

第二次更隐蔽：网关返回的是 L2 平方距离（越小越近），但下游 `similarity_search_with_relevance_scores` 默认按相似度越高越近来过滤阈值 0.65，结果把最相关的文档全扔掉了，空召回率瞬间飙到 38%。

### 1.3 自研适配器的边界划分

复盘后我们定下一个原则：适配器只做「协议翻译与契约对齐」，绝不掺杂业务逻辑。分片切分、Embedding 模型调度、Prompt 拼装和重排策略，全部留在上层流水线。

只要守住这个边界，一个稳定可靠的适配器通常只需要 350 到 500 行 Python 代码，维护成本远低于长期打补丁的社区包。

| 对比维度 | 内置/官方集成 | 社区第三方包 | 自研适配器 |
| --- | --- | --- | --- |
| 适用场景 | 标准开源库直连 | 小众云服务试用 | 内部网关/定制检索服务 |
| 依赖体积 | 适中，随主版本更新 | 常含冗余重依赖 | 极轻，仅保留 HTTP/gRPC |
| 元数据过滤 | 仅覆盖基础等值 | 语法各异易踩坑 | 统一 AST 精确映射 |
| 批量幂等 | 视实现而定 | 多数默认随机 ID | 强制确定性 hash 主键 |
| 分数语义 | 偶有距离/相似度混用 | 文档常滞后 | 强制归一化到 [0, 1] |
| 升级成本 | 跟随官方升级 | 停更风险较高 | 契约单测兜底，可控 |

## 二、拆解向量库基类核心契约与方法

在动手写代码前，先看清 `langchain_core.vectorstores.VectorStore` 到底要求什么。很多人把几十个方法全抄一遍，其实真正的核心契约并不复杂。

我们要区分两层：一层是让 `Retriever` 与 LCEL 链路能正常工作的最小闭环；另一层是面向生产稳定性与高级检索的扩展能力。

### 2.1 必须实现的最小方法集

最核心的必填抽象方法只有两个：`add_texts` 和 `similarity_search`。再加上基类要求的类方法 `from_texts`，理论上就能通过 Python 的抽象基类实例化校验。

但在工程实践里，只实现这两个远远不够。你几乎一定会用到 `similarity_search_with_score`、`delete` 以及支撑阈值过滤的 `_select_relevance_score_fn`。

我们建议从第一天就把 `add_texts`、`similarity_search`、`similarity_search_with_score`、`delete` 和 `from_texts` 作为最小交付集合，避免半成品流到下游。

### 2.2 可选扩展与异步接口

如果你的问答服务跑在 FastAPI 等异步框架上，千万别依赖基类默认的线程池兜底去包同步方法。高并发下这会把默认 executor 迅速打满，出现 10 秒以上的排队抖动。

推荐显式实现 `aadd_texts`、`asimilarity_search` 和 `asimilarity_search_with_score`，底层统一使用 `httpx.AsyncClient` 复用长连接池。

至于 `max_marginal_relevance_search`（MMR），只有在你的场景确实存在「多篇相似文档霸占 Top-K」时才需要实现，而且尽量把冗余计算控制在客户端小候选集内。

### 2.3 返回分数与距离约定

LangChain 里最容易让人混淆的是两套检索接口：`similarity_search_with_score` 返回底层原始分数（可能是余弦相似度，也可能是 L2 距离，取决于库本身）；而 `similarity_search_with_relevance_scores` 承诺返回 `[0, 1]` 之间、且**越大越相关**的分数。

如果你的底层引擎返回 L2 距离或未归一化的内积，必须重写 `_select_relevance_score_fn`，在适配器边界完成单调转换。切忌把「越大越差」的距离值直接透传给上层阈值过滤器。

```mermaid
flowchart LR
    A[LCEL / Retriever] --> B[CustomVectorStore]
    B --> C{操作类型}
    C -->|写入/更新| D[确定性ID + 分批切片]
    C -->|检索/过滤| E[Filter AST 编译]
    D --> F[HTTP/Async 客户端]
    E --> F
    F --> G[(内部向量网关)]
    G --> H[分数归一化 0..1]
    H --> I[Document 列表输出]
```

下面这张表整理了核心方法在生产级适配器里的实现优先级和常见误区，开发前可以直接拿来对齐接口评审。

| 方法名 | 优先级 | 职责 | 返回约定 | 常见误区 |
| --- | --- | --- | --- | --- |
| `add_texts` | 必选 | 分批写入文本 | `List[str]` 主键 | 随机 UUID 致重入 |
| `from_texts` | 必选 | 工厂方法初始化 | 适配器实例 | 忽略复用 client |
| `similarity_search` | 必选 | 返回 Top-K 文档 | `List[Document]` | 丢弃 doc_id |
| `similarity_search_with_score` | 建议 | 带分数检索 | `(Document, float)` | 混用距离与相似度 |
| `_select_relevance_score_fn` | 建议 | 分数归一化函数 | `[0,1]` 单调递增 | 未截断浮点误差 |
| `delete` | 建议 | 按 ID 或条件删 | `Optional[bool]` | 空列表误删全库 |
| `asimilarity_search` | 异步 | 非阻塞检索 | `List[Document]` | 循环内调同步 IO |
| `max_marginal_relevance_search` | 按需 | 多样性重排 | 去重文档列表 | `fetch_k` 过大 |

## 三、骨架设计与幂等批量写入实现

明确契约后，我们进入编码阶段。好的适配器骨架应该让调用方「难以用错」：连接资源由外部注入或统一托管，写入天然幂等，超时和重试全部参数化。

### 3.1 构造函数与依赖注入

不要在 `__init__` 里硬编码读取环境变量或创建无法关闭的全局连接。把 `endpoint`、`namespace`、`embedding`、`timeout` 以及可选的 `http_client` 全部作为显式参数传入。

这样做有两个直接好处：一是单元测试里可以轻松注入 `httpx.MockTransport` 做契约校验，无需起真实数据库；二是多租户服务能够共享底层连接池，降低 TCP 建连开销。

我们在构造函数中还会强制校验 `metric` 参数只允许 `cosine`、`l2`、`ip` 三种枚举值，从源头杜绝拼写错误引发的静默分数失真。

### 3.2 文档分批与确定性 ID

批量写入是适配器最容易被打挂的地方。某次业务方一次性推了 12,000 条商品说明，单条文本加 1,536 维向量大约 9 KB，直接打包成一次请求体就会超过网关的 64 MB 限制，触发 413 报错。

我们的经验默认值是：单批 `batch_size = 64`（若向量维度 ≥ 2048，降至 `32`），并且配合有界指数退避重试（仅对 `429`、`502`、`503`、`504` 重试，最多 3 次）。

对于主键，如果调用方未显式传入 `ids`，绝不要调 `uuid4()`。改用 `sha256(namespace + ":" + text + ":" + canonical_meta)` 取前 32 位作为确定性 ID，重跑同步任务时就能自动实现 Upsert 覆盖。

```python
import hashlib, json
from langchain_core.vectorstores import VectorStore

class GatewayVectorStore(VectorStore):
    def __init__(self, client, embedding, namespace: str,
                 metric: str = "cosine", batch_size: int = 64):
        if metric not in {"cosine", "l2", "ip"}:
            raise ValueError(f"unsupported metric: {metric}")
        self._client = client
        self._embedding = embedding
        self._ns = namespace
        self._metric = metric
        self._batch_size = max(1, min(batch_size, 256))

    def _make_id(self, text: str, meta: dict) -> str:
        raw = f"{self._ns}:{text}:{json.dumps(meta, sort_keys=True)}"
        return hashlib.sha256(raw.encode("utf-8")).hexdigest()[:32]
```

### 3.3 工厂方法接入与避坑

`from_texts` 是 `VectorStore` 的类方法签名，很多 LangChain 工具函数会直接调用 `cls.from_texts(texts, embedding, metadatas=..., **kwargs)`。

常见的坑是直接在 `from_texts` 里偷偷 `new` 一个客户端却没有暴露关闭方法，导致离线批处理循环几百次后句柄泄漏（`Too many open files`）。

正确做法是把客户端配置收口到一个明确的构造器参数里，或者在 `from_texts` 内部先校验是否传入了现成 `client`；若内部临时创建，则在 doc/注释里提醒调用方用上下文管理器或显式 `close()` 回收连接。

另外，建议把超时、重试和批量阈值统一外置到 YAML 配置文件中，不要写死在代码常量里。下面这份配置是我们在生产环境跑了半年后收敛下来的基线值。

```yaml
vectorstore:
  endpoint: "https://vec-gw.internal:8443"
  namespace: "cs_kb_v3"
  metric: "cosine"
  batch_size: 64
  max_retries: 3
  backoff_base_ms: 200
  timeout:
    connect_sec: 1.5
    read_sec: 4.0
    write_sec: 10.0
  pool:
    max_connections: 100
    max_keepalive: 40
  relevance:
    default_threshold: 0.58
    strict_clamp: true
```

## 四、相似度检索与元数据过滤映射

写入稳了，接下来是检索质量的核心命门：过滤语法映射与分数转换。线上 70% 的「查不到」或「查错了」，根源都在这两个环节。

### 4.1 统一查询过滤语法层

不同团队调用 `similarity_search(..., filter=...)` 时，传参习惯五花八门：有人传 `{"dept": "finance"}`，有人传 `{"year": {"$gte": 2025}}`，还有人混用 `{"$and": [...]}`。

不要把原始字典直接丢给后端网关。建议在适配器内写一个不到 80 行的编译函数，仅白名单放行已知操作符（`$eq`、`$in`、`$gte`、`$lte`、`$and`、`$or`）与允许建索引的字段名。

遇到未声明的字段或非法操作符时，立刻抛出明确的 `ValueError` 并带出字段名，而不是等后端吞掉参数、返回一堆跨租户的脏数据。多租户场景下，还要在编译层强制追加 `tenant_id` 约束，禁止调用方覆盖。

### 4.2 距离与相似度分数转换

分数转换是适配器最容易埋雷的地方。以余弦为例，有些引擎返回余弦相似度（`[-1, 1]`，越大越像），有些引擎返回余弦距离（`1 - cos`，`[0, 2]`，越小越像）。

如果在适配器里写错了符号，或者忘了做 `[0.0, 1.0]` 裁剪，上层的 `score_threshold` 过滤就会完全失灵。

另外，由于浮点精度误差，归一化后的余弦相似度偶尔会出现 `1.00000012` 或 `-0.00000005`，LangChain 内部某些版本会对越界分数直接打 `UserWarning` 甚至抛断言，所以最后一步必须用 `max(0.0, min(1.0, score))` 钳位。

```python
def normalize_score(raw: float, metric: str, is_distance: bool) -> float:
    if metric == "cosine":
        sim = (1.0 - raw) if is_distance else raw
        score = (sim + 1.0) / 2.0 if sim < 0.0 else sim
    elif metric == "l2":
        # 将 [0, +inf) 单调映射到 (0, 1]
        score = 1.0 / (1.0 + max(0.0, raw))
    elif metric == "ip":
        # 假定入库前向量已做 L2 单位化
        score = (raw + 1.0) / 2.0
    else:
        raise ValueError(f"unknown metric: {metric}")
    return max(0.0, min(1.0, float(score)))
```

### 4.3 边界阈值与空结果处理

空结果不是异常，而是 RAG 拒绝乱编（拒答）的重要信号。当 `score_threshold` 过滤后一条文档都不剩时，适配器应该安静地返回 `[]`，同时打一条结构化指标日志（含过滤条件摘要、最高原始分、耗时）。

但要注意区分「真实无匹配」和「后端超时/服务异常」。前者返回空列表触发兜底话术，后者必须向上抛出可识别的异常（如 `VectorStoreTransientError`），好让编排层决定是降级到关键词检索还是直接告警。

下面这张对照表总结了三种常见距离度量在我们的适配器里的统一归一化口径与建议阈值起点。

| 底层度量 | 原始值域 | 单调方向 | 归一化公式 | 典型起步阈值 | 注意事项 |
| --- | --- | --- | --- | --- | --- |
| 余弦距离 (`1-cos`) | `[0, 2]` | 越小越近 | `1 - d` (或 `(2-d)/2`) | `0.55 ~ 0.65` | 务必确认返回是距离而非相似度 |
| 余弦相似度 (`cos`) | `[-1, 1]` | 越大越近 | `clamp((s+1)/2)` 或正半区 | `0.58 ~ 0.68` | 同一模型不同维度分布差异大 |
| L2 平方距离 | `[0, +∞)` | 越小越近 | `1 / (1 + d)` | `0.40 ~ 0.55` | 未单位化向量距离量级易失真 |
| 内积 (`IP`) | `(-∞, +∞)` | 越大越近 | 单位化后 `(s+1)/2` | `0.55 ~ 0.65` | 未归一化时不可直接套用阈值 |

## 五、高级能力扩展：MMR 与删除更新

跑通基础写入与检索后，生产系统很快会提出三个现实诉求：结果不能太同质化、高并发下不能堵事件循环、旧文档要能彻底撤回。

### 5.1 最大边际相关性实现

客服手册和法规库里经常出现「总则 / 实施细则 / 补充通知」三篇高度相似的切片。纯 Top-K 召回会把 Top-4 全占满，LLM 看不到其他角度的上下文。

实现 `max_marginal_relevance_search` 时，先让网关多拉 `fetch_k` 条候选（经验值 `fetch_k = max(k * 4, 20)`，且上限不超过 100），并要求后端同时回传候选向量或轻量压缩向量。

然后复用 `langchain_community.vectorstores.utils.maximal_marginal_relevance` 在客户端做重排，默认 `lambda_mult = 0.65`。实测在我们的 480 万库里，这一步平均只增加 6 到 9 ms 耗时，却能让 Top-4 答案覆盖度提升 14%。

### 5.2 异步接口与连接池复用

异步接口不是简单在同步函数前加个 `async def`。如果内部调用了 `requests.post`，它依然会卡死整个 asyncio 事件循环，导致其他并发用户的 SSE 流式输出全部停顿。

正确的做法是在适配器里维护独立或注入的 `httpx.AsyncClient`，所有 `aadd_texts`、`asimilarity_search`、`adelete` 都走非阻塞 IO。

同时记得给 `AsyncClient` 设 `limits=httpx.Limits(max_connections=100, max_keepalive_connections=40)`，避免高峰期因为默认限制导致大量请求排队等待连接。

### 5.3 逻辑删除与版本覆盖

向量数据库的物理删除通常比较重，很多私有引擎并不擅长高频单条 delete。我们在适配器里采用了「确定性 ID 覆盖 + 逻辑状态标记」的组合方案。

文档改版时，按 `doc_id + version` 或固定业务主键直接覆盖；文档下架时，优先调用网关的批量 `delete(ids=...)`，同时在元数据里维护 `status=active` 字段作为检索时的默认硬过滤条件。

这样即使底层索引合并存在 1 到 2 秒的延迟，线上问答也绝不会把已撤回的旧政策吐给用户。

```python
async def asimilarity_search_with_score(
    self, query: str, k: int = 4, filter: Optional[dict] = None
):
    vec = await self._embedding.aembed_query(query)
    compiled = self._compile_filter(filter, require_active=True)
    payload = {"namespace": self._ns, "vector": vec,
               "top_k": min(max(k, 1), 100), "filter": compiled}
    resp = await self._async_client.post("/v1/search", json=payload)
    resp.raise_for_status()
    data = resp.json()
    return [
        (self._to_doc(h), normalize_score(h["score"], self._metric, h["is_distance"]))
        for h in data.get("hits", [])
    ]
```

为了让适配器与后端网关解耦，我们约定了一套极其精简的 JSON 检索响应协议，任何后端引擎只要能吐出这几个字段就能无缝接入。

```json
{
  "request_id": "req_9f2a4c8e",
  "took_ms": 18,
  "hits": [
    {
      "id": "a3f18c0e92b47d11",
      "text": "企业年假按入职自然月折算，不足一整月不计。",
      "score": 0.142,
      "is_distance": true,
      "metadata": {
        "doc_id": "hr_policy_2026",
        "tenant_id": "t_prod",
        "status": "active",
        "updated_at": "2026-10-12"
      }
    }
  ],
  "error": null
}
```

## 六、与检索器及链式编排的集成实战

自定义适配器最终要无缝插进 `vectorstore.as_retriever(...)` 和 LCEL 编排链里，让上层业务代码完全感知不到底层换了引擎。

### 6.1 检索器参数与阈值配置

通过 `as_retriever` 暴露检索器时，最常用的三种模式是 `similarity`、`similarity_score_threshold` 和 `mmr`。务必用真实业务查询逐一验证这三种模式的返回值与边界行为。

特别提醒：在 `similarity_score_threshold` 模式下，LangChain 会直接调用你的 `_select_relevance_score_fn`。如果你没覆盖它，默认行为可能会按错误的度量公式算分，或者在基类抛出 `NotImplementedError`。

我们的推荐默认参数是：`search_type="similarity_score_threshold"`、`k=5`、`score_threshold=0.58`。若你的业务偏向宁缺毋滥（如法务/医疗条款），可将阈值抬到 `0.68` 以上。

### 6.2 兼容旧版与新版接口

过去两年 LangChain 拆出了 `langchain-core`、`langchain-community` 等多个包，部分方法的签名和返回字段也做过调整（例如 `Document.id` 字段的支持、`relevance_score_fn` 钩子优先级）。

写适配器时尽量只继承和导入 `langchain_core` 里的稳定基类（`VectorStore`、`Document`、`Embeddings`），不要依赖 `langchain` 主包或某个易变的 `community` 内部私有工具函数。

这样未来升级大版本时，通常只需要跑一遍契约单测就能确认兼容性，不用重写整套适配器。

### 6.3 注入链路追踪与指标

排障最怕「模型答错了，但不知道是没召回还是召回分太低」。我们给适配器加了一个轻量的审计落库/日志钩子，只记录请求摘要、过滤条件、Top-1/Top-K 分数分布与耗时。

千万别在同步检索路径里直接写业务数据库，那会把 P99 拖崩。正确做法是通过内存队列异步批量刷入审计表（如下方的 SQL 表结构），或者直接打成 JSON 日志由采集器汇总。

```sql
CREATE TABLE vector_adapter_audit (
    id          BIGINT PRIMARY KEY AUTO_INCREMENT,
    request_id  VARCHAR(64) NOT NULL,
    namespace   VARCHAR(64) NOT NULL,
    op_type     VARCHAR(16) NOT NULL,
    top_k       INT DEFAULT 0,
    hit_count   INT DEFAULT 0,
    max_score   DECIMAL(5,4) DEFAULT NULL,
    latency_ms  INT NOT NULL,
    error_code  VARCHAR(32) DEFAULT NULL,
    created_at  DATETIME DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_ns_time (namespace, created_at)
);
```

有了契约和审计表，接下来就是写一组能脱离真实集群毫秒级跑完的契约测试。只要这组测试通过，适配器就具备了上线的基础底气。

```python
def test_idempotent_and_score_order(store):
    texts = ["年假折算规则说明", "调休有效期九十天"]
    metas = [{"dept": "hr"}, {"dept": "hr"}]
    assert store.add_texts(texts, metas) == store.add_texts(texts, metas)
    res = store.similarity_search_with_relevance_scores("年假怎么算", k=2)
    assert len(res) == 2 and 0.0 <= res[0][1] <= 1.0
    assert res[0][1] >= res[1][1] and "年假" in res[0][0].page_content
```

## 七、生产压测调优与六个高频踩坑

开发完成不等于能上生产。在切流量前，我们用回放的真实线上 Query 做了三轮梯度压测（50 / 150 / 300 QPS），重点盯住了 P99 耗时、错误率与连接池排队情况。

### 7.1 压测参数与延迟基线

压测时最容易被忽视的是「Embedding 耗时」和「向量库检索耗时」混在一起看。我们在客户端给两段分别打点，拆开后才发现 150 QPS 下 72% 的延迟耗在 HTTP 短连接重连和 TLS 握手上。

开启 `keep-alive` 长连接并把 `max_keepalive_connections` 调到 40 后，P95 检索延迟从 146 ms 直接降到 34 ms，P99 从 410 ms 降到 68 ms，CPU 占用下降了近三成。

下面这条命令展示了我们在 CI 与预发环境中执行契约测试、模拟压测和结果校验的标准入口。

```bash
# 1. 运行适配器契约单测（纯 MockTransport，无外部依赖）
pytest tests/test_gateway_vectorstore.py -q --maxfail=1

# 2. 对预发网关做 120s 混合回放压测（QPS=120，TopK=5）
python scripts/bench_vectorstore.py \
  --config configs/vectorstore_staging.yaml \
  --queries data/eval_queries_500.jsonl \
  --qps 120 --duration 120 --top-k 5

# 3. 核对 P99 < 80ms 且 5xx 错误率 == 0
python scripts/check_bench_gate.py --report output/bench.json --p99 80
```

### 7.2 线上高频故障六个坑

结合我们自己的事故复盘和帮其他业务线排查的经验，下面这张表汇总了自定义 `VectorStore` 最容易踩的六个高频坑，建议对照自查。

| 序号 | 坑点 | 线上症状 | 根因 | 修复方案 | 收益 |
| --- | --- | --- | --- | --- | --- |
| 1 | 随机 UUID 写入 | 重复召回同文 | 未实现幂等主键 | `sha256` 确定性 Upsert | 重复率 0% |
| 2 | 距离/相似度写反 | 大面积空召回 | L2 未转单调增 | 覆盖归一化函数钳位 | 空召回 < 4% |
| 3 | 同步 IO 堵循环 | 流式输出卡顿 | `async` 调阻塞包 | `httpx.AsyncClient` 连接池 | P99 降 83% |
| 4 | 过滤透传失控 | 跨租户串库 | 无白名单与硬约束 | AST 校验+强注租户 | 零安全风险 |
| 5 | 大批量塞爆网关 | 偶发 413/504 | 缺分片与退避 | `batch_size=64` 退避重试 | 成功率 99.98% |
| 6 | 删除空列表误操作 | 清空命名空间 | 未校验空参数 | 入口空列表短路返回 | 杜绝误删 |

## 八、灰度迁移方案与上线前检查清单

老系统切换新适配器，最稳的方式不是一刀切停机替换，而是双写影子比对，用数据证明新链路既快又准后再切读流量。

### 8.1 双写影子比对与切换

我们按四周节奏完成切换：第一周开启双写，确保新老库文档数量与 hash 差异 < 0.05%；第二周抽样 10% 线上查询做影子检索（异步对比，不影响用户响应），重点核对 Top-5 重合度（目标 ≥ 96%）与 P95 延迟。

第三周按租户白名单逐步放量 10% → 50% → 100%，同时保留 48 小时的快速回滚开关（仅需改配置切回旧适配器类名）。第四周下线旧连接器并清理冗余依赖。

### 8.2 上线前核对检查清单

在按下全量切换开关前，请拉上检索、后端与安全同事一起过一遍这张检查清单，每一项都应有可验证的量化证据。

| 维度 | 检查项 | 达标阈值 | 验证方式 | 责任人 |
| --- | --- | --- | --- | --- |
| 接口契约 | 核心方法齐全 | 单测 100% 通过 | `pytest` Mock | 适配器开发 |
| 写入幂等 | 重复写入两次 | 主键一致无翻倍 | 单测与对账 | 数据工程师 |
| 分数语义 | 值域与单调性 | 全落 `[0,1]` 递增 | 边界用例 | 算法工程师 |
| 过滤安全 | 白名单与租户隔离 | 非法报错零串库 | 负向用例 | 安全/后端 |
| 性能容量 | 1.5x 峰值 QPS | P99<80ms、0 错误 | 回放压测 | SRE |
| 异步安全 | 无阻塞连接有上限 | 心跳抖动 < 10ms | 事件循环监控 | 后端开发 |
| 异常降级 | 超时与空结果分离 | 超时告警或降级 | 故障注入 | SRE |
| 可回滚性 | 切换新旧类名 | 生效时间 < 60s | 预发演练 | 发布负责人 |

把自定义 `VectorStore` 当作一个带严格契约的基础设施组件去打磨，而不是凑合胶水代码，你会发现它换来的不仅是更低的故障率，还有团队未来随时平滑更换底层向量引擎的自由度。
