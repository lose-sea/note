# Redis GEO 实战：附近的人、距离排序与网格索引

> 门店按距离排序、骑手实时上报、地图框选一片区域，五条命令就能跑通；真正让人熬夜的是经纬度写反、坐标系偏移、半径一放大就慢、离线骑手永远挂在列表里。这篇把 GEO 从 52 位编码一路拆到跨城分片，附可直接抄的命令与代码。

做「附近的人」最省事的方案，往往就是 Redis。

它不需要额外部署搜索引擎，不需要自己建空间索引，一条 `GEOADD` 把坐标写进去，一条 `GEOSEARCH` 按距离取回来。

但省事的代价是把复杂度转移给了使用者：数据类型没变，语义却叠了一层，很多默认行为和你想象的不一样。

比如 `GEOADD` 加上 `NX` 之后，同一个骑手的新位置根本不会被写入。

再比如你在高德地图上取的点，直接丢进 Redis 和 GPS 原始坐标混着用，距离会莫名其妙多出几百米。

下面按「结构 → 命令 → 分页 → 坐标系 → 分片」的顺序展开，每一层都给出可验证的做法。

## 1. 有序集合与五十二位整数编码

Redis GEO 没有引入新的数据类型。

执行完 `GEOADD` 之后对同一个 key 执行 `TYPE`，返回的仍然是 `zset`。

地理能力是贴在有序集合上的一层壳，底下的 score 被换成了一个 52 位整数。

这个选择决定了后面几乎所有的性能特征：能范围扫描、能排序、能持久化，但不能给单个成员设过期时间。

| ZSet 概念 | GEO 中的含义 | 带来的影响 |
| --- | --- | --- |
| member | 业务对象 ID | 全局唯一，重复写入即覆盖 |
| score | 52 位 GeoHash 整数 | 数值相邻约等于空间相邻 |
| 有序性 | 按 score 升序 | 范围查询靠 `ZRANGEBYSCORE` |
| 过期 | 只有整个 key 能 `EXPIRE` | 成员级 TTL 必须自己实现 |

### 编码与排序的复用

把二维坐标压成一维整数，最大的好处是空间邻近性变成了数值邻近性。

两个点距离越近，它们的 score 差通常越小，于是一次范围扫描就能圈出候选集。

Redis 正是这么干的：先用编码范围把候选成员捞出来，再逐个算真实距离做过滤。

如果它自己维护一棵空间树，就得重新实现持久化、主从复制、集群迁移，成本高得多。

所以「借用 ZSet」不是偷懒，而是一次相当精明的权衡。

### 位交错生成网格前缀

52 位是这样凑出来的：经度取 26 位，纬度取 26 位，然后按位交错拼在一起。

交错的好处是高位同时包含经度和纬度的信息，截断高位就得到一个覆盖方形区域的「网格前缀」。

经度范围 360 度，切成 2^26 份，每份约 5.36e-6 度，赤道附近约 0.6 米。

纬度范围 180 度，每份约 2.68e-6 度，约 0.3 米。

所以 Redis 内部一个最小单元的尺度大约是 0.6 米乘 0.3 米，这就是它能承诺的精度上限。

需要留意的是，它的纬度被限制在正负 85.05112878 度之间（墨卡托投影的有效范围），超出去会直接报错。

这也意味着它和 geohash.org 上的标准 64 位字符串不是一回事，别指望两边能互换。

### 命令层面的验证

光看文档容易记混，直接在 `redis-cli` 里把 score 打出来最快：

```bash
redis-cli GEOADD geo:shop 116.4074 39.9042 shop:1001
redis-cli ZSCORE geo:shop shop:1001
# "4069147493000313"    52 位整数，落在 0 ~ 4.5e15 之间

redis-cli GEOPOS geo:shop shop:1001
# 1) 1) "116.4073982834815979"    经度在前
#    2) "39.9042001796701552"     纬度在后

redis-cli GEODIST geo:shop shop:1001 shop:1042 M
# "412.6531"
```

`GEOPOS` 返回的是反解后的坐标，和写入值有小幅偏差，那是量化误差，不是 bug。

## 2. 精度对照表与网格边长推算

### 精度表怎么读

标准 geohash 用五位一组的 base32 字符表示，前缀每多一个字符，精度提升约五位二进制。

工程上真正有用的是「一格多大」，因为它直接决定一次查询要扫多少个格子。

| 前缀字符数 | 单元尺寸（约） | 覆盖范围 | 典型用途 |
| --- | --- | --- | --- |
| 4 | 39 km × 19.5 km | 一个城市片区 | 省级或跨城分片 |
| 5 | 4.9 km × 4.9 km | 街道级 | 城市内分区键 |
| 6 | 1.2 km × 0.61 km | 一个商圈 | 3 公里半径查询 |
| 7 | 153 m × 153 m | 楼宇群 | 园区、商场定位 |
| 8 | 38 m × 19 m | 单栋楼 | 精确落点、室内 |

前缀越短，格子越大，候选集越大，需要逐个算距离的元素就越多。

前缀越长，格子越小，一次查询需要枚举的相邻格子就越多。

实践中五到六位是最常用的平衡点：一次 3 公里半径查询通常只看中心格和周围一圈，合计九个以内。

### 候选集大小的估算

假设某商圈人口密度两万人每平方公里，六位前缀一格约 0.73 平方公里，平均每格一万五千人。

一次 3 公里半径查询覆盖约 28 平方公里，理论上要过一遍四十万个成员。

这就是「半径一大就慢」的算术解释，和 Redis 实现得好不好没关系。

真正的解法不是调参，而是缩短半径、加上 `COUNT`，或者把数据切到多个 key 上并行。

## 3. 五组核心命令的完整用法

### 写入与读回校验

`GEOADD` 的参数顺序是经度在前、纬度在后，单位是度，成员放在最后。

可以一次写多个三元组，适合批量导入门店或初始化骑手位置。

校验环节建议做一次 `GEOPOS` 回读，把返回坐标和入参比对，偏差超过一米就说明顺序写错或精度选错。

### 距离计算走哪条路

`GEODIST` 算的是球面大圆距离，不是路网距离，也不考虑地形。

它把两个成员反解成经纬度后套 haversine 公式，所以结果带着约 0.3 米的量化误差。

这个误差对「附近的人」完全够用，但如果用来做计费里程，就必须换成路网距离。

`GEODIST` 支持米、千米、英尺、英里四种单位，默认是米。

### 半径搜索的四个选项

`GEOSEARCH` 是 6.2 版本引入的统一入口，取代了被标记废弃的 `GEORADIUS` 系列。

它的选项分四组：中心点、范围形状、排序与截断、附加信息。

```bash
# 中心点：FROMMEMBER 用已有成员，FROMLONLAT 直接给坐标
redis-cli GEOSEARCH geo:shop FROMLONLAT 116.4074 39.9042 \
  BYRADIUS 3000 M ASC COUNT 20 WITHDIST WITHCOORD

# 结果落成新 ZSet，score 换成距离，便于稳定翻页
redis-cli GEOSEARCHSTORE geo:near:1001 geo:shop \
  FROMLONLAT 116.4074 39.9042 BYRADIUS 3000 M ASC STOREDIST

redis-cli ZRANGE geo:near:1001 0 9 WITHSCORES
```

`COUNT n` 不带 `ANY` 时，会把所有候选算完距离再排序取前 n，代价最高但结果最准。

带上 `ANY` 则是「凑够 n 个就停」，快，但结果是随机的，只适合抽样或探针。

还有一个 `GEOHASH` 命令，返回成员对应的十一位字符串，只适合人工排查，别拿它去和外部库做前缀匹配。

它返回的是 Redis 自己的编码结果，和标准 geohash 库的字符序不完全一致，直接拿去当分片键很容易踩空。

| 命令 | 作用 | 复杂度 | 常见误用 |
| --- | --- | --- | --- |
| `GEOADD` | 写入或覆盖坐标 | 每成员 O(log N) | 加 `NX` 导致位置不更新 |
| `GEOPOS` | 反解坐标 | 每成员 O(1) | 与 SDK 的纬度经度顺序混淆 |
| `GEODIST` | 两点球面距离 | O(1) | 当路网距离拿去做计费 |
| `GEOSEARCH` | 范围查询 | O(N + log M) | 大半径下不加 `COUNT` |
| `GEOSEARCHSTORE` | 结果落盘 | 同上加写入 | 漏掉 `STOREDIST` |

## 4. 圆形半径与矩形框选差异

`BYRADIUS` 和 `BYBOX` 是两种完全不同的几何形状，选错会让边界结果对不上产品预期。

圆形适合「离我最近」，因为人感知的距离本来就是各向同性的。

矩形适合「这块屏幕范围内有什么」，因为它和地图瓦片、可视区域天然对齐。

| 维度 | `BYRADIUS` | `BYBOX` |
| --- | --- | --- |
| 形状 | 圆形，边缘是圆弧 | 矩形，边缘是经纬线 |
| 参数 | 半径加单位 | 宽、高加单位 |
| 候选量 | 外接网格全扫 | 网格对齐，候选更少 |
| 典型场景 | 附近的门店与骑手 | 地图框选、瓦片加载 |
| 排序默认 | 需要显式 `ASC` | 按 score 升序 |

矩形有个隐藏特性：高纬度地区经度方向的实际米数会缩水，因为一度经线的长度随纬度收缩。

Redis 按球面几何处理，所以在哈尔滨用 `BYBOX 3000 3000 M`，实际覆盖的经度跨度比赤道大。

写代码时如果用「屏幕像素换算米」，务必在服务端按经纬度反算，别用固定系数。

### 附加信息与排序

`WITHDIST` 让每条结果带上到中心的距离，单位与查询单位一致。

`WITHCOORD` 带回反解后的经纬度，省掉一次 `GEOPOS` 往返。

`WITHHASH` 返回原始 52 位整数，排查编码问题时很有用。

`ASC` 是绝大多数业务需要的排序方向，不写的话返回顺序按 score，对调用方毫无意义。

### 返回结构长什么样

服务端把 Redis 的嵌套数组整理成 JSON，前端才好渲染：

```json
{
  "center": { "lon": 116.4074, "lat": 39.9042 },
  "radius_m": 3000,
  "total": 2,
  "items": [
    { "id": "shop:1001", "dist_m": 0.0, "lon": 116.40739, "lat": 39.90420 },
    { "id": "shop:1042", "dist_m": 412.6, "lon": 116.41031, "lat": 39.90711 }
  ],
  "took_ms": 3
}
```

`dist_m` 保留一位小数就够，多余的精度纯属误导。

## 5. 分页上限与慢查询的成因

### 为什么没有游标分页

`COUNT` 不是游标，它只是「取前 n 个」。

第二次请求你还是得从头算一遍，没有任何「从上次位置继续」的语义。

这也意味着用 `COUNT 20` 翻到第三页时，前两页若被新增成员挤动，结果就会重复或遗漏。

想要稳定翻页，正确做法是 `GEOSEARCHSTORE` 配合 `STOREDIST`，把距离写进一个新 ZSet，再用 `ZRANGE` 按索引翻页。

代价是这个快照有时效性，适合「结果页」这种允许轻微过期的场景。

### 大半径为何变慢

Redis 并不是真的遍历整个 ZSet，它会先根据半径换算出需要覆盖的 geohash 范围。

再对这些范围做 `ZRANGEBYSCORE`，把候选成员捞出来。

所以耗时取决于候选集大小，而不是 key 的总成员数。

一旦半径覆盖到几十个格子，候选量上到十万级，每条都要反解坐标、算 haversine、比较过滤。

再叠加「必须全排序才能取前 n」这个约束，一次查询几百毫秒并不奇怪。

| 查询半径 | 覆盖网格（六位前缀） | 候选量级 | 建议 |
| --- | --- | --- | --- |
| 500 m | 1 格 | 千级 | 直接查，无需优化 |
| 3 km | 约 9 格 | 万级 | 加 `COUNT`，限制上限 |
| 20 km | 数十格 | 十万级 | 按城市或区县分片并行 |
| 200 km | 上千格 | 百万级 | 换 PostGIS 或 Elasticsearch |

## 6. 国内坐标系偏移与转换方案

### 偏移量的来源

GPS 芯片输出的是 WGS84，国际标准，全球统一。

国内地图服务用的是 GCJ-02，俗称「火星坐标」，在 WGS84 基础上做了非线性偏移。

百度再叠一层 BD-09，在 GCJ-02 上又偏一次。

偏移量在城市里通常是一百到七百米，随位置变化，不是固定常量。

这意味着你把高德取的点和 GPS 点混在同一个 key 里，距离算出来可能差出整整一条街。

### 三条必须守住的原则

第一，写入和查询必须用同一套坐标系，混用是最大的坑。

第二，坐标系要在数据模型里显式标注，字段名直接写成 `lon_gcj` 这样的形式，别笼统叫 `lng`。

第三，展示层做转换，存储层保持单一坐标源，避免「到底存的是哪个」这种考古问题。

### 转换代码与误差

WGS84 转 GCJ-02 的公开算法足够稳定，误差在米级，业务上可以接受：

```python
from math import sin, sqrt, cos, pi, radians
A, EE = 6378245.0, 0.00669342162296594323

def _d(lon, lat):
    x, y = lon - 105.0, lat - 35.0
    s = lambda v: sin(v*pi)
    dn = 300 + x + 2*y + 0.1*x*(x+y) + 0.1*sqrt(abs(x)) \
         + (20*s(6*x) + 20*s(2*x) + 20*s(x) + 40*s(x/3) + 150*s(x/12) + 300*s(x/30)) * 2/3
    dl = -100 + 2*x + 3*y + 0.2*y*y + 0.1*x*y + 0.2*sqrt(abs(x)) \
         + (20*s(6*x) + 20*s(2*x) + 20*s(y) + 40*s(y/3) + 160*s(y/12) + 320*s(y/30)) * 2/3
    return dn, dl

def to_gcj(lon, lat):
    dn, dl = _d(lon, lat)
    m = 1 - EE * sin(radians(lat)) ** 2
    dl = dl * 180 / (A * (1 - EE) / (m * sqrt(m)) * pi)
    dn = dn * 180 / (A / sqrt(m) * cos(radians(lat)) * pi)
    return round(lon + dn, 6), round(lat + dl, 6)
```

注意这个算法只在国内范围有效，境外坐标要原样返回，否则会把东京的点也挪走。

## 7. 移动对象更新与僵尸成员

### 覆盖写就是更新

`GEOADD` 对同一个 key 加同一个 member 再写一次，就是覆盖 score，不会产生重复成员。

这是「骑手移动」场景最省事的地方：不用先删再插，一次写入搞定。

但要小心 `NX`：它的语义是「仅当成员不存在时写入」，用在这里会让所有高频位置更新全部失效。

`XX` 则是「仅当成员存在时写入」，恰好是更新位置的正确选择。

实际项目里还会额外维护一个 Hash，记录每个骑手的最后上报时间和在线状态，GEO 只负责坐标，状态判定交给 Hash。

### 频繁写入的真实代价

位置上报通常每秒一次，上千个骑手就是每秒上千次写。

每次写都是 O(log N) 的 ZSet 更新，还要叠加 AOF、RDB 和主从复制的开销。

工程上要做三件事：客户端合并上报、服务端 pipeline 批量写、按城市拆 key 降低单 key 压力。

### 僵尸成员的清理

ZSet 成员没有独立的 TTL，Redis 7.4 的 `HEXPIRE` 也只作用于 Hash 字段。

骑手下线后若不清理，成员会永远留在集合里，被后续所有查询扫到。

常见做法是配一个影子 ZSet，score 存过期时间戳，扫描时顺手清掉：

```python
import time, redis
r = redis.Redis()
ALIVE = "geo:driver:alive"

def report(driver_id, lon, lat, ttl=120):
    p = r.pipeline()
    p.geoadd("geo:driver", (lon, lat, driver_id))
    p.zadd(ALIVE, {driver_id: int(time.time()) + ttl})
    p.execute()

def sweep(batch=500):
    dead = r.zrangebyscore(ALIVE, "-inf", int(time.time()), start=0, num=batch)
    if not dead:
        return 0
    p = r.pipeline()
    p.zrem("geo:driver", *dead)
    p.zrem(ALIVE, *dead)
    p.execute()
    return len(dead)
```

把 `sweep` 挂到定时任务里，每 30 秒跑一次，配合 `batch` 分批删除。

`ZREM` 大集合时会阻塞主线程，几百个一批比较安全。

## 8. 按城市网格分片与跨键聚合

### 网格键的切分方式

单 key 的成员涨到千万级，内存和查询都会开始难受，集群模式下整个 key 也只能落在一个分片。

按城市切是最自然的一刀：`geo:shop:beijing`、`geo:shop:shanghai`。

按 geohash 前缀切更均匀：`geo:shop:wtw3sm`，一格一个 key，粒度可调。

```yaml
geo:
  key_prefix: "geo:shop"
  coord: "gcj02"
  shard:
    mode: "geohash"
    prefix_len: 6          # 约 1.2km x 0.6km
    max_cells: 9           # 中心格 + 一圈邻居
  query:
    default_radius_m: 3000
    max_radius_m: 20000
    default_limit: 20
    max_limit: 50
  ttl:
    stale_seconds: 120
    sweep_batch: 500
```

`max_cells` 是必须设的护栏，否则一个五十公里的请求会枚举出上百个 key。

### 跨键聚合去重

前缀分片的代价是：一次半径查询要打多个 key，结果需要合并。

```mermaid
flowchart LR
    U["用户坐标 116.4074,39.9042"] --> P["计算六位前缀 wtw3sm"]
    P --> N["枚举中心格与八邻居"]
    N --> K1["geo:shop:wtw3sm"]
    N --> K2["geo:shop:wtw3sn"]
    N --> K3["其余六个 key"]
    K1 --> M["pipeline 并发查询"]
    K2 --> M
    K3 --> M
    M --> D["按 member 去重"]
    D --> S["按 dist 升序取前 N"]
    S --> R["返回结果"]
```

合并时有两个细节容易错：同一个成员可能同时落在两个格的查询结果里，必须去重；各 key 内部有序，跨 key 后要重排。

```python
def nearby(lon, lat, radius=3000, limit=20):
    cells = cover_cells(lon, lat, radius)          # 最多九个前缀
    pipe = r.pipeline(transaction=False)
    for c in cells:
        pipe.geosearch(f"geo:shop:{c}", longitude=lon, latitude=lat,
                       radius=radius, unit="m", sort="ASC",
                       count=limit * 2, withdist=True)
    best = {}
    for rows in pipe.execute():
        for member, dist in rows:
            if member not in best or dist < best[member]:
                best[member] = dist
    return sorted(best.items(), key=lambda kv: kv[1])[:limit]
```

每个 key 多取一倍是为了抵消去重的损耗，否则合并后可能凑不满 `limit`。

### 集群下的键布局

Redis Cluster 按 key 的 CRC16 取模分槽，前缀分片天然把数据打散到不同节点，查询压力也就分散了。

但 pipeline 跨节点会退化成多次往返，节点越多，尾延迟越明显。

如果业务半径很小、热点集中在一个城市，用 hash tag 把同城数据钉在同一个槽，pipeline 就能变成单节点批量，反而更快。

### 一个降级开关

请求量突增时，最有效的减压阀不是加机器，而是缩短半径。

服务端可以按 QPS 动态收紧 `max_radius_m`，先把二十公里的请求压到五公里，体验损失有限，压力立刻下来。

## 9. 什么场景应该换用其他引擎

Redis GEO 的边界很清楚：内存级、小半径、简单距离。

一旦需求超出这三条，硬扛的维护成本会迅速超过换引擎的成本。

| 能力 | Redis GEO | PostGIS | Elasticsearch |
| --- | --- | --- | --- |
| 空间索引 | 52 位编码加 ZSet | GiST 或 SP-GiST | BKD tree |
| 多边形与路网 | 不支持 | 完整支持 | `geo_shape` 支持 |
| 数据规模 | 受内存限制 | 受磁盘与内存限制 | 水平扩展 |
| 一致性 | 单 key 内强一致 | 事务保证 | 近实时，秒级可见 |
| 聚合统计 | 需客户端计算 | SQL 聚合 | 原生聚合 |
| 典型延迟 | 亚毫秒 | 毫秒级 | 十毫秒级 |
| 运维复杂度 | 低 | 中 | 高 |

具体到判断标准，可以按这三条走。

需要「沿路线找门牌」「判断点是否落在配送区域内」，直接上 PostGIS。

数据量超过五千万且要按区域做聚合统计，Elasticsearch 更合适。

如果只是「三公里内的门店按距离排序」，Redis 就是最优解，不要过度设计。

更常见的折中方案是冷热分层：Redis 只存在线骑手和最近活跃的门店，历史轨迹与围栏判定落到 PostGIS，两边用同一个业务主键对齐。

## 10. 六个高频陷阱与上线检查清单

### 六个最容易踩的坑

| # | 现象 | 根因 | 处置 |
| --- | --- | --- | --- |
| 1 | 距离排序完全乱掉 | `GEOADD` 写成纬度在前 | 按经度、纬度、成员三段校验回读 |
| 2 | 位置始终不更新 | 写入时误用 `NX` | 更新走 `XX` 或裸写 |
| 3 | 距离莫名多几百米 | WGS84 与 GCJ-02 混用 | 统一坐标源并标注字段 |
| 4 | 结果重复或跳条 | 拿 `COUNT` 当分页 | 改 `STOREDIST` 加 `ZRANGE` |
| 5 | 查询偶发几百毫秒 | 大半径加全排序 | 限半径、加 `COUNT`、分片 |
| 6 | 内存持续上涨 | 僵尸成员没有 TTL | 影子 ZSet 加定时清理 |

第四条尤其隐蔽：小数据量时看不出问题，一旦有新增成员挤进前二十，翻页就开始错位。

第二条则是典型的「配置抄来的」事故，`NX` 在初始化脚本里正确，在更新路径上是灾难。

### 上线前的检查清单

| 检查项 | 通过标准 |
| --- | --- |
| 坐标顺序 | 抽查十条，`GEOPOS` 回读偏差小于一米 |
| 坐标系 | 全链路单一坐标源，字段名带坐标系后缀 |
| 精度选择 | 分片前缀不超过六位，`max_cells` 已设上限 |
| 半径限制 | 服务端硬限，拒绝超大半径请求 |
| 分页策略 | 首页用 `COUNT`，深页用 `STOREDIST` 快照 |
| 成员回收 | 有清理任务，`ZCARD` 曲线平稳 |
| 慢查询 | 开 `SLOWLOG`，阈值十毫秒，每周复盘 |
| 容量规划 | 单 key 成员少于五百万，内存留三成余量 |

把这些落成监控项之后，GEO 这套方案的维护成本会低到几乎可以忽略。

最后补一个最小服务示例，把上面的约定都串起来：

```python
from fastapi import FastAPI, Query
import redis

app, r = FastAPI(), redis.Redis(decode_responses=True)

@app.get("/nearby")
def nearby(lon: float, lat: float,
           radius: int = Query(3000, le=20000),
           limit: int = Query(20, le=50)):
    rows = r.geosearch("geo:shop", longitude=lon, latitude=lat,
                       radius=radius, unit="m", sort="ASC",
                       count=limit, withdist=True, withcoord=True)
    return {
        "center": {"lon": lon, "lat": lat},
        "radius_m": radius,
        "items": [
            {"id": m, "dist_m": round(d, 1),
             "lon": round(c[0], 6), "lat": round(c[1], 6)}
            for m, d, c in rows
        ],
    }
```

坐标顺序、半径上限、返回精度三件事都在这一个文件里定死了，后面接手的人不会再有发挥空间。
