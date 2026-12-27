# FastAPI 内存泄漏定位实战：tracemalloc、异步任务引用与止血

> 凌晨两点四十，订单网关的 4 台 Pod 在 20 分钟内接连触发 OOMKilled，监控曲线却平稳得诡异——没有流量暴涨，没有慢 SQL，只有 RSS 像锯齿一样每小时抬高 90MB，直到撞死 2Gi 容器上限。
> 更折磨人的是，压测环境跑半小时毫无波动，一上真实长连接流量就原地复发；本文完整复盘我用 `tracemalloc`、`gc` 引用链与容器分配器调优，把 36 小时必崩的服务拉回平直曲线的全过程。

## 一、故障现场：RSS锯齿上涨与OOM

### 1.1 线上曲线与异常特征

出事的是一个基于 FastAPI 0.111、Uvicorn 0.30 与 Python 3.11 的聚合网关，单 Pod 限制内存 `2Gi`，启动后稳态 RSS 约 `210MB`。

日常 QPS 稳定在 420 左右，P99 延迟 68ms，一切指标看起来都很健康。但每隔大约 34 到 38 小时，Pod 就会准点被内核杀掉并重启。

拉出 7 天的 `container_memory_working_set_bytes` 曲线后，问题一眼就能看清：它不是瞬时打满，而是带着微小抖动的斜坡式爬升。

每逢晚高峰结束，流量掉到白天三分之一，RSS 却几乎不回落，只在原地保持水平，第二天早高峰继续向上抬一个台阶。

### 1.2 核对宿主机与cgroup视图

拿到报警后，我第一反应不是直接改代码，而是进入一台尚未重启的 Pod，确认增长的内存究竟属于匿名页、页缓存还是子进程。

很多同学看到 `working_set` 涨高就喊内存泄漏，其实如果业务高频读写本地日志或临时导出文件，page cache 也会让指标虚高，重启或 `drop_caches` 前必须拆开看。

我习惯用下面这组无侵入命令，在一分钟内把 `RssAnon`、`RssFile` 和 `Swap` 拆分清楚。

```bash
ps -eo pid,rss,comm | grep -E "uvicorn|python"
cat /proc/<PID>/smaps_rollup | grep -E "Rss|Pss|Anonymous"
while true; do
  date +%H:%M:%S
  awk '/RssAnon|VmRSS|Threads/{print}' /proc/<PID>/status
  sleep 10
done
```

实测结果很干脆：`RssFile` 稳定在 `48MB`，`RssAnon` 却从启动时的 `162MB` 一路涨到了 `1.84GiB`，而且 `Threads` 数量始终停在 `9`。

这基本排除了线程泄漏和文件缓存干扰，问题实打实地落在 Python 进程堆或底层 C 扩展的匿名内存中。

### 1.3 建立排查闭环路径

线上排查内存问题最忌讳“猜一个改一个、发版等两天”。在动手插桩之前，我按下面这条闭环链路推进，确保每一步都有证据支撑。

```mermaid
flowchart TD
    A["监控报警: RSS 持续阶梯上涨"] --> B["查看 /proc/PID/smaps_rollup"]
    B --> C{"RssAnon 是否净增?"}
    C -- "否: RssFile 偏高" --> D["排查日志/文件缓存/共享内存"]
    C -- "是: 堆内存上涨" --> E["灰度 Pod 开启 tracemalloc 快照"]
    E --> F{"Python 分配同步增长?"}
    F -- "是" --> G["定位 Top10 代码行与 gc 引用链"]
    F -- "否" --> H["排查 C 扩展与 PyMalloc/glibc 碎片"]
    G --> I["修复强引用 + 上限兜底"]
    H --> J["调整 MALLOC_ARENA_MAX 与 worker 回收"]
    I --> K["压测对比 2 小时 RSS 斜率"]
    J --> K
    K --> L["灰度全量并补齐告警阈值"]
```

这张图的关键在于先做分流：如果 `tracemalloc` 看到的总分配量没怎么涨，而 `RssAnon` 疯涨，那就根本不该盯着业务 dict 找 bug，而要直接转战 C 扩展和分配器。

## 二、先分清真泄漏与内存碎片膨胀

### 2.1 四种上涨形态的本质差异

在 FastAPI 生产项目里，被统称为“内存泄漏”的现象，其实至少有四种截然不同的成因。盲目上修复方案，往往把时间浪费在错误方向上。

| 形态类型 | 低峰期 RSS 表现 | tracemalloc 增量 | 典型触发源 | 推荐首招 |
| --- | --- | --- | --- | --- |
| 真对象泄漏 | 永不回落，线性爬升 | 同步大幅增长 | 后台 Task 引用、循环闭包 | 快照 diff + 引用链 |
| 缓存无界膨胀 | 随新 key 数量缓慢爬升 | 集中在少数 dict | 手写 dict、lru_cache 误用 | 改 TTL/LRU + 设硬上限 |
| C 扩展泄漏 | 线性上涨，GC 无效 | 几乎不涨 | lxml、Pillow、老版驱动 | 升级库或隔离到子进程 |
| 分配器碎片化 | 峰值后高位横盘 | 回落到低位 | 大 JSON 并发、多 arena | MALLOC_ARENA_MAX=2 |

我们这次故障在低峰期完全横盘，看起来像碎片化，但第二天早高峰又能从上一天的台阶继续往上涨，并且超过 36 小时必定 OOM，说明主因一定是“活对象只增不减”。

### 2.2 别被手动GC返回值骗了

不少人排查时会顺手在接口里调用一次 `gc.collect()`，发现回收了 0 个对象或者 RSS 没掉，就断定不是 Python 层的泄漏。

这个判断有两个盲区。第一，只要对象还被模块全局变量、事件循环或闭包的强引用挂着，哪怕它永远不会再被访问，`gc.collect()` 也绝对不敢回收它。

第二，即便 Python 确实释放了一批小对象，`PyMalloc` 也会把对应 arena 留在内存池里等待复用，不会立刻 `munmap` 还给操作系统，所以 RSS 短期纹丝不动。

因此判断是不是真泄漏，必须看 `tracemalloc` 统计的“已分配未释放 Python 字节数”，而不是只盯着 `ps` 里的 RSS。

### 2.3 常用诊断工具的取舍边界

线上流量不像本地脚本，工具开得太重会直接把延迟拉爆。下面是我整理的一张实战选型表，按排查阶段选最轻量的那个。

| 工具名称 | CPU/延迟损耗 | 内存额外开销 | 能抓 C 扩展 | 适用阶段 |
| --- | --- | --- | --- | --- |
| smaps_rollup | 几乎为 0 | 0 | 是 | 线上随时采集分流 |
| tracemalloc(帧1) | 约 10%～18% | 每分配块约 40B | 否 | 单台灰度 Pod 短时开 |
| tracemalloc(帧10) | 约 35%～60% | 明显偏高 | 否 | 仅压测环境深挖栈 |
| objgraph | 瞬时 STW 几百ms | 较低 | 否 | 低峰期抓引用拓扑图 |
| memray | 约 15%～30% | 可写磁盘文件 | 是 | 怀疑 C 扩展时复现 |

我的底线是：生产环境绝对不默认全量开启 `tracemalloc`，只在流量比例 5% 的单台诊断 Pod 上按需开关，而且调用栈深度先设 `1`，确认需要追调用方时再短时切到 `10`。

## 三、用tracemalloc做快照对比

### 3.1 设计可动态开关的诊断端点

重启加代码在故障现场太慢，所以我平时就在 FastAPI 模板里预埋了一组受内网令牌保护的诊断路由，平时不调用 `tracemalloc.start()`，生产零损耗。

需要抓现场时，先对单台 Pod 调一次 `/internal/mem/start`，等流量跑 15 到 30 分钟后再调 `/internal/mem/diff`，拿基线快照和当前快照做差值。

```python
import tracemalloc
from fastapi import APIRouter, Header, HTTPException

router = APIRouter(prefix="/internal/mem")
_state = {"base": None}

@router.post("/start")
def start(nframe: int = 5, x_token: str = Header("")):
    if x_token != "env-secret":
        raise HTTPException(403)
    if tracemalloc.is_tracing():
        tracemalloc.stop()
    tracemalloc.start(nframe)
    _state["base"] = tracemalloc.take_snapshot()
    cur, peak = tracemalloc.get_traced_memory()
    return {"cur_mb": round(cur / 1048576, 1), "peak_mb": round(peak / 1048576, 1)}
```

注意两个细节：一是 `x_token` 必须从环境变量读取，并经 Ingress 拦截禁止外网访问；二是采样帧数 `nframe` 建议控制在 5 以内，既能看到业务调用点，又不至于拖垮事件循环。

### 3.2 过滤噪声并输出差值快照

直接看 `take_snapshot().statistics("lineno")` 很容易被 `importlib`、`pydantic` 元数据这些启动期一次性分配淹没。

正确姿势是先用 `filter_traces` 屏蔽掉 `importlib` 和 `tracemalloc` 自身，再用 `current.compare_to(base, "lineno")` 只看采样区间内的净增量。

```python
@router.get("/diff")
def diff(top: int = 12, x_token: str = Header("")):
    if x_token != "env-secret" or not _state["base"]:
        raise HTTPException(400)
    snap = tracemalloc.take_snapshot().filter_traces((
        tracemalloc.Filter(False, "<frozen importlib._bootstrap>"),
        tracemalloc.Filter(False, tracemalloc.__file__),
    ))
    diffs = snap.compare_to(_state["base"], "lineno")[:top]
    cur, peak = tracemalloc.get_traced_memory()
    items = [
        {"loc": str(d.traceback[0]), "kb": round(d.size_diff / 1024, 1), "cnt": d.count_diff}
        for d in diffs if d.size_diff > 0
    ]
    return {"cur_mb": round(cur / 1048576, 1), "peak_mb": round(peak / 1048576, 1), "top": items}
```

这里我刻意加了 `if d.size_diff > 0` 和 `cnt_diff` 字段。只看字节大小容易漏掉大量小对象（比如闭包和 Task 对象）累积，把对象数量净增一起打出来，定位会快一倍。

### 3.3 读懂一次真实的差值报文

在出事的那台灰度 Pod 上，我让诊断接口跑了 22 分钟真实流量，随后拉回来的 JSON 差值报文（已脱敏）长得像下面这样。

```json
{
  "cur_mb": 418.6,
  "peak_mb": 432.1,
  "window_min": 22,
  "top": [
    {
      "loc": "/app/gateway/audit.py:47",
      "diff_kb": 18432.5,
      "cnt_diff": 9412
    },
    {
      "loc": "/usr/local/lib/python3.11/asyncio/tasks.py:381",
      "diff_kb": 6912.0,
      "cnt_diff": 9408
    },
    {
      "loc": "/app/gateway/cache.py:83",
      "diff_kb": 4210.4,
      "cnt_diff": 1150
    }
  ]
}
```

这组数字一出来，真相直接浮出水面：22 分钟内 `audit.py:47` 净增了 9412 个对象、18MB；紧跟其后的 `asyncio/tasks.py:381` 竟然也净增了 9408 个对象。

两个数字几乎 1:1 咬合，每分钟稳稳多出大约 427 个孤儿协程和它们背负的请求载荷字典。哪怕每份载荷只有 2KB，跑上 36 小时也足够把 2Gi 容器彻底顶穿。

## 四、asyncio任务强引用泄漏剖析

### 4.1 被写进反模式的后台任务

翻开 `/app/gateway/audit.py:47`，我看到一段眼熟得让人后背发凉的代码：接口返回前，为了不阻塞主链路，作者写了异步埋点上报。

为了防止 Python 官方文档提醒的“火后即忘任务被 GC 提前销毁”，上一任同事贴心地把每个 `asyncio.Task` 都塞进了一个模块级集合 `pending_tasks = set()`。

致命的是，他忘了挂 `done_callback` 去把跑完的任务移出去！于是“防止任务被回收”的善意补丁，演变成了最标准的永久强引用泄漏。

而且每个 `audit_log` 协程的参数里直接传了完整的 `request_body: dict` 与响应快照，哪怕协程早就执行结束，它的 frame、局部变量和上游字典也全都钉死在 `pending_tasks` 里纹丝不动。

### 4.2 正确的TaskSet回收写法

下面对比了故障代码与修复后的安全写法。核心改动就三点：传精简后的不可变字段、限制并发排队上限、并在 `done_callback` 里原子移除。

```python
import asyncio
from typing import Set

_tasks: Set[asyncio.Task] = set()
_sem = asyncio.Semaphore(200)

async def _send_audit(order_id: str, status: int, cost_ms: float) -> None:
    async with _sem:
        await push_to_kafka({"order_id": order_id, "status": status, "cost_ms": cost_ms})

def schedule_audit(order_id: str, status: int, cost_ms: float) -> bool:
    if len(_tasks) >= 2000:
        return False  # 队列满时丢弃非核心审计，保住主链路内存
    task = asyncio.create_task(_send_audit(order_id, status, cost_ms))
    _tasks.add(task)
    task.add_done_callback(_tasks.discard)
    return True
```

还要补一句：很多同学以为 `task.add_done_callback(lambda t: _tasks.discard(t))` 和直接传 `_tasks.discard` 一样，其实直接传 bound method 更省一个闭包对象，而且不会误捕获外层作用域变量。

另外别忽略异常吞没问题：如果 `_send_audit` 内部抛了异常且从未被 `await`，除了日志告警，还要确保回调里调用 `t.exception()` 记录栈信息，否则 Python 会在回收阶段狂刷 `Task exception was never retrieved`。

### 4.3 用gc反查是谁钉住了对象

万一 `tracemalloc` 指出的行号是一个通用工具函数（比如 `dict` 构造或 `json.loads`），光看分配点不知道谁在长期持有它。这时就该上 `gc.get_referrers` 反查引用链。

```python
import gc

def trace_top_referrers(target_type_name: str, limit: int = 5):
    hits = [o for o in gc.get_objects() if type(o).__name__ == target_type_name]
    print(f"total {target_type_name}: {len(hits)}")
    for obj in hits[-limit:]:
        refs = gc.get_referrers(obj)
        desc = []
        for r in refs[:8]:
            if isinstance(r, dict) and "__name__" in r:
                desc.append(f"module:{r['__name__']}")
            else:
                desc.append(f"{type(r).__name__}:{str(r)[:48]}")
        print(" <- ", " | ".join(desc))
```

在排查 `cache.py:83` 的第三名增量时，我就是用这段 14 行脚本发现，一个标着 `@lru_cache` 的方法把整个 `self`（里面塞着异步客户端连接池和临时上下文）当作 key 缓存了下来，导致每个请求产生的实例永远出不了内存。

> 排查完 `audit.py` 的 Task 泄漏后不要立刻收工——生产事故往往是“一主一辅”叠加的。把差值 Top5 逐个核对完，才算真正清掉地雷。

## 五、依赖注入缓存与全局容器陷阱

### 5.1 六类最容易踩中的引用持有

除了 `asyncio.create_task` 强引用，在过去两年评审 FastAPI 项目时，我踩过和见过的内存泄漏基本逃不出下面这六类。

| 持有场景 | 泄漏触发机理 | 典型增长速度 | 正确修复方案 |
| --- | --- | --- | --- |
| create_task 集合 | 加入全局 set 后漏加 discard | 几百 MB/天 | add_done_callback + 限流 |
| 方法上挂 lru_cache | 把 self 实例隐式当缓存键 | 随实例创建线性涨 | 改模块函数或 weakref |
| lifespan 全局列表 | 收集指标/日志未做定长裁剪 | 几十 MB/小时 | collections.deque(maxlen=) |
| ContextVar 存大对象 | 异常路径漏 reset 引用残留 | 低频突发阶跃 | try/finally 成对 reset |
| Depends 缓存误用 | FastAPI 默认同请求复用，误放全局 | 取决于外部 dict | 显式注入有界 TTL 缓存 |
| 异常 traceback 持久化 | 把 exc 对象塞进队列或日志缓冲 | 报错高峰期暴涨 | 仅存 str(exc) 与简短栈文本 |

特别提醒第六条：在 Python 里，一个异常对象的 `__traceback__` 会沿着调用栈把沿途所有帧的 `f_locals` 全部引用住。如果你把异常对象直接放进错误聚合列表里，等于把整个请求体和局部变量都锁死在了堆上。

### 5.2 有界缓存替换无界字典

再看 `/app/gateway/cache.py:83`，原本的实现是个裸 `dict`，用来缓存上游商品详情的序列化结果，键是 `f"{tenant_id}:{sku_id}:{user_tag}"`。

一旦带上了高基数的 `user_tag`，缓存命中率跌到 14%，但字典 key 数量每天暴涨 30 万条，而且从来没有淘汰机制。

改法非常直接：引入 `cachetools.TTLCache(maxsize=10000, ttl=300)`，或者在异步场景下自己包一层按数量和过期时间双淘汰的轻容器。

```python
import time
from collections import OrderedDict

class BoundedTTLCache:
    def __init__(self, maxsize=5000, ttl=120.0):
        self._d, self._max, self._ttl = OrderedDict(), maxsize, ttl

    def get(self, key: str):
        item = self._d.get(key)
        if not item:
            return None
        exp, val = item
        if exp < time.monotonic():
            self._d.pop(key, None)
            return None
        self._d.move_to_end(key)
        return val

    def set(self, key: str, val):
        self._d[key] = (time.monotonic() + self._ttl, val)
        self._d.move_to_end(key)
        while len(self._d) > self._max:
            self._d.popitem(last=False)
```

顺便把 `user_tag` 从缓存键里摘掉，缓存命中率直接从 14% 抬到了 78%，稳态内存也牢牢锁死在 `35MB` 以内。

### 5.3 中间件别吞噬流式响应体

顺手还排掉一个隐患：某自定义 `BaseHTTPMiddleware` 为了记录日志，读取了 `response.body_iterator` 并把完整字节拼成 `bytes` 放进队列，遇到 10MB 的导出接口时，并发 30 个请求就能瞬间拉起 300MB 峰值。

对于纯日志采集，尽量改用纯 ASGI 中间件，并只记录路径、状态码、耗时和 `content-length` 响应头，绝不在中间件里缓存全量 body。

## 六、分配器不归还与容器调优

### 6.1 为什么修完代码高峰后仍不回落

修掉 `audit.py` 和 `cache.py` 之后，我把服务放到压测环境跑了 2 小时：稳态爬坡确实消失了，但压测结束后 RSS 仍旧停在 `640MB`，没有掉回启动时的 `210MB`。

查 `tracemalloc` 显示 Python 活跃堆只有 `186MB`，差出来的 `450MB` 去哪了？这就是经典的 glibc `ptmalloc` 多 arena 碎片与 `PyMalloc` 池不归还问题。

在多线程场景下（比如 FastAPI 里混用了同步 `def` 路由跑在线程池中），glibc 默认最多会创建 `8 * CPU核数` 个 malloc arena。如果跑在 64 核宿主机上，哪怕容器只给了 2 核配额，glibc 仍按宿主机核数猛开 arena，碎片率非常夸张。

### 6.2 容器关键环境变量配置

解决 glibc 碎片性价比最高的手段，是在容器镜像里收紧 `MALLOC_ARENA_MAX`，并合理配置 Python 运行时和日志缓冲。

```dockerfile
FROM python:3.11-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    MALLOC_ARENA_MAX=2 \
    MALLOC_MMAP_THRESHOLD_=131072

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .

CMD ["gunicorn", "app.main:app", \
     "-k", "uvicorn.workers.UvicornWorker", \
     "-w", "2", \
     "--max-requests", "50000", \
     "--max-requests-jitter", "5000", \
     "--timeout", "30", \
     "--graceful-timeout", "15"]
```

把 `MALLOC_ARENA_MAX=2` 和 `MALLOC_MMAP_THRESHOLD_=131072` 加上后，同样一轮压测结束，峰值后回落水位从 `640MB` 降到了 `295MB`，而且大 JSON 对象超过 128KB 时直接走 `mmap`，释放后立即还给操作系统。

需要强调的是，`--max-requests` 只是安全网，绝不能拿它代替根因修复。如果你每 5000 次请求就重启 worker 来掩盖泄漏，高峰期频繁重启不仅抖动 P99，还会打断长连接与预热缓存。

### 6.3 合理规划进程数与限额

很多团队在 Kubernetes 里随手写 `resources.limits.memory: 2Gi`，却在同一个容器里启了 4 个 worker，等于每个 worker 只有不到 `450MB` 可用预算（还要扣掉共享与页缓存）。

我推荐的估算公式是：`limit >= worker数 × 稳态峰值RSS × 1.35 + 128MB`。宁可单 Pod 少放几个 worker、多扩 Pod 副本，也不要把多个重内存 worker 挤在同一个窄限额容器里互相踩踏。

## 七、线上应急止血与自动回收策略

### 7.1 故障当晚的三步无损止血

在定位根因需要时间、而业务又不能断的情况下，我按下面三步在 10 分钟内完成了当晚止血，把 OOMKilled 从每 36 小时一次压到零次：

1. **先扩容缓冲窗口**：把副本数从 4 调到 6，并临时将单 Pod 内存 limit 从 `2Gi` 抬到 `3Gi`，争取到超过 48 小时的排查时间。
2. **开启平滑轮转回收**：临时加上 `--max-requests 30000 --max-requests-jitter 3000`，让 worker 在零点附近错峰优雅重启，避免所有 Pod 同一分钟一起重启造成雪崩。
3. **关闭非核心全量审计**：通过配置中心动态降级，把 `audit_log` 从携带完整 body 切换为仅记录 `order_id` 和错误码，当场把斜率砍掉了 82%。

这三步没有任何一步需要回滚全量业务代码，但瞬间稳住了 SLA，让我可以从容在灰度 Pod 上跑完完整的 `tracemalloc` 对比。

### 7.2 K8s探测与优雅退出配置

为了防止某台 Pod 再次悄悄涨到边缘，我在 Deployment 清单里补齐了 `resources`、错峰重启和优雅退出窗口，配合 `preStop` 让网关摘流先于进程销毁。

```yaml
spec:
  containers:
    - name: gateway
      image: registry.example.com/order-gateway:v2026.12
      resources:
        requests: { cpu: "500m", memory: "768Mi" }
        limits:   { cpu: "2000m", memory: "2Gi" }
      lifecycle:
        preStop:
          exec: { command: ["sh", "-c", "sleep 8"] }
      env:
        - { name: MALLOC_ARENA_MAX, value: "2" }
        - name: MEM_DEBUG_TOKEN
          valueFrom:
            secretKeyRef: { name: gw-sec, key: mem-tok }
  terminationGracePeriodSeconds: 30
```

这里最容易漏掉的是 `preStop: sleep 8` 与 `terminationGracePeriodSeconds: 30` 的配对：当 Gunicorn 触发 worker 轮转或 K8s 缩容时，如果没有这几秒摘流缓冲，在途长请求会被直接 reset，用户端看到的就是莫名其妙的 502。

### 7.3 回归压测与告警阈值重设

代码修复合并后，我在预发环境用真实流量回放脚本压了整整 2 小时（固定 450 QPS）：前 15 分钟预热爬到 `238MB`，此后 105 分钟 `RssAnon` 始终在 `236MB～254MB` 之间波动，斜率趋近于零。

上线后我还补了一条比 OOM 更早 6 小时响起的告警规则：不是等内存占比超过 90% 才报，而是用 PromQL 的 `deriv(container_memory_working_set_bytes[6h])` 监测持续净增斜率，只要连续 6 小时净增超过 `15MB/h`，值班群就会提前收到预警。

## 八、六个高频坑与上线前检查清单

### 8.1 排查过程中的六个高频坑

| 序号 | 高频坑 | 后果 | 正确做法 |
| --- | --- | --- | --- |
| 1 | 直接看总 RSS 断定 Python 泄漏 | 把文件缓存或 C 扩展问题误当业务 bug | 先查 smaps_rollup 拆分 RssAnon 与 RssFile |
| 2 | 生产全量长期开启 tracemalloc(nframe=10) | 接口 P99 飙升 40% 以上甚至拖垮 Pod | 仅单台灰度按需开关，nframe 先设 1～5 |
| 3 | 只给 create_task 加 set 不加 done_callback | 防止回收变成永久强引用泄漏 | 成对使用 add_done_callback(tasks.discard) |
| 4 | 在类方法上直接挂 @lru_cache | 把 self 实例钉死在全局缓存里 | 改为无状态纯函数或带 maxsize 的 TTL 缓存 |
| 5 | 只调 --max-requests 不查根因 | 掩盖斜坡增长，高峰期抖动 P99 | 先修复引用链，轮转仅作为最后兜底 |
| 6 | 容器内忽略 MALLOC_ARENA_MAX | 64 核宿主机上 glibc 碎片吞掉几百 MB | 显式设置 MALLOC_ARENA_MAX=2 并复测 |

### 8.2 上线前检查清单

| 类别 | 检查项 | 合格标准 | 确认状态 |
| --- | --- | --- | --- |
| 异步任务 | 全局 Task 集合是否有清理回调与并发上限 | 有 discard 回调且队列有界 | 待核对 |
| 缓存设计 | 所有模块级 dict/cache 是否有 TTL 与 maxsize | 无裸 dict 持久化请求维度数据 | 待核对 |
| 中间件 | 日志中间件是否避免缓存全量响应体 | 不在内存拼接流式 body | 待核对 |
| 异常处理 | 错误队列是否只保留字符串而非 exc 实例 | 无 traceback 长期滞留堆内存 | 待核对 |
| 容器配置 | 是否设置 MALLOC_ARENA_MAX 与优雅退出 | 已设 =2 且 preStop >= 5s | 待核对 |
| 监控告警 | 是否有内存净增斜率告警而非仅阈值告警 | deriv 告警与诊断端点均已就绪 | 待核对 |

这次故障复盘下来，我最大的体会是：**内存泄漏并不可怕，可怕的是没有分流手段只能盲改发版**。花半天把诊断接口、Task 回收规范、有界缓存和斜率告警补齐，以后再遇到半夜 OOM 报警，你完全可以在 30 分钟内指着具体文件行号把问题终结掉。
