# Docker Compose 与 CI 集成实战

> 三个人的分支在本地都是绿的，合并到主干后 CI 连续红了四次。
> 最后定位到的都是小事：CI 里的 Postgres 还是 14，本地早就升到 16；测试脚本用 `sleep 5` 等库启动，在慢 runner 上根本不够。
> 这篇文章把用 Compose 起依赖、等待就绪、数据隔离、端口冲突、产物归档的坑，逐条写成可以直接抄的配置。

## 一、环境漂移最常见的三个来源

本地能跑、CI 就挂，很少是代码本身的错，更多是两边根本不是同一套环境。

我把近两年的红叉按原因归了类，大约八成落在这三个来源上。先把它们逐个钉死，后面的排错才有意义。

### 1.1 镜像标签没有钉住版本

`image: postgres:latest` 是我见过最贵的一行配置，它把一次上游升级变成了一次线上事故。

本地开发机上的容器跑了两周没重启，实际还停在 16；CI 每次都是全新拉取，那天正好拉到 17，`pg_dump` 立刻报 `server version mismatch`。

我现在一律写到 minor，例如 `postgres:16.4-alpine`，并要求升级必须单独开一次 PR。版本变化应该出现在 diff 里，而不是出现在某天的红叉里。

顺带说一句，镜像 digest 比 tag 更稳，但可读性差很多。团队里我推荐 tag 到 minor，只有安全敏感的基础镜像才钉 digest。

### 1.2 本地残留的数据卷

`docker compose down` 不删卷，`down -v` 才删。这条差异让本地数据库越用越脏，而且脏得毫无察觉。

同事本地库里有一张手写的测试表，迁移脚本里没有，代码里也没人引用，但测试就是靠它跑通。

CI 每次都是干净卷，自然找不到那张表，报错信息还非常误导：`relation "tmp_user_cache" does not exist`。

我的做法是在 CI 里固定加一步 `down -v`，本地也养成 `make test` 先清卷的习惯。

判断隐式依赖的标准只有一个：把仓库 clone 到新目录，能不能一次跑绿。跑不绿就说明环境里藏了东西。

### 1.3 宿主机时区与区域设置

容器默认 UTC，笔记本是东八区，凡是涉及"按天统计""当月账单""当日首次登录"的用例，都会在凌晨 0 点到 8 点之间飘。

我遇到过最典型的一例：用例断言 `created_at::date = current_date`，本地永远相等，CI 在北京时间上午 9 点跑就是前一天。

解决办法不是改断言，而是把时区变成显式配置。测试环境统一 `TZ=UTC`，业务侧把时区做成参数，默认值从配置中心读。

区域设置同理，`LC_COLLATE` 不一致会让 `ORDER BY name` 的排序结果不同，涉及分页快照的用例最容易被它坑到。

| 漂移来源 | 本地表现 | CI 表现 | 处理方式 |
| --- | --- | --- | --- |
| 镜像标签未钉版本 | 长期不重启，版本停在旧值 | 每次拉取，可能拿到新版 | 钉到 minor，升级单独 PR |
| 残留数据卷 | 有隐式表与脏数据 | 干净卷缺表直接报错 | CI 固定 `down -v` |
| 时区与 locale | 东八区、中文排序 | 容器默认 UTC、C 排序 | 统一 `TZ=UTC` 并显式配置 |
| 资源规格 | 16 核 32G | 2 核 7G | 用 limits 显式声明并做压测 |

## 二、用编排工具拉起测试依赖

把依赖写进 Compose 文件，最大的收益不是少敲几条启动命令，而是让「测试需要什么」变成一份可评审的代码。

谁需要数据库、谁暴露端口、谁挂载数据，全部出现在 diff 里。

这份文件定稿之后，本地和 CI 就只剩参数差异，不再有结构差异，排查时也就有了共同的参照物。

### 2.1 只暴露必需端口的写法

起测试依赖的核心诉求不是"能连上"，而是"只有测试能连上"，否则并行任务之间会互相踩。

我习惯把所有依赖放进一个 `internal: true` 的 bridge 网络，宿主一个端口都不发布。测试进程本身也跑在容器里，天然在同一网络内。

这样做的副作用是本地调试不方便，`psql` 连不进去。折中方案是给本地留一份 override 文件只发布 5432，CI 里不加。

数据库数据目录挂 `tmpfs`，写入直接落在内存里，迁移脚本能快 3 到 5 倍，也不会有卷残留问题。

顺带提醒一句，`internal: true` 的网络里访问外部地址会直接超时，因为连出口 NAT 都被去掉了。

镜像里写死公网地址的代码，在这种网络下会报一个很难读的 `Connection timed out`，跑一次集成用例就能暴露出来。

### 2.2 用配置分组区分依赖轻重

不是每个任务都需要全套依赖。跑单元测试只要 Redis，跑集成测试才要 Postgres 和对象存储，全起一遍纯属浪费 runner 时间。

Compose 的 `profiles` 就是为这个场景设计的，`docker compose --profile db up -d` 只会拉起带该 profile 的服务。

我把它写成三层：`unit`（Redis）、`db`（Postgres）、`full`（加 MinIO 和 mock 网关）。CI 里按 job 挑，平均节省 40 秒启动时间。

这里有个坑：`profiles` 只影响 `up`，`down` 必须带同样的 `--profile`，否则残留容器会在下一次运行时占用端口。

```yaml
# compose.test.yml
services:
  postgres:
    image: postgres:16.4-alpine
    environment:
      POSTGRES_PASSWORD: test
      TZ: UTC
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 2s
      retries: 20
      start_period: 5s
    tmpfs: ["/var/lib/postgresql/data"]
    networks: [testnet]

  redis:
    image: redis:7.4-alpine
    command: ["redis-server", "--save", "", "--appendonly", "no"]
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 2s
      retries: 20
    networks: [testnet]

networks:
  testnet:
    driver: bridge
    internal: true
```

### 2.3 测试专用覆盖文件

基础文件描述"依赖长什么样"，覆盖文件描述"这一次怎么跑"，两者分开维护比塞成一个巨型文件清晰得多。

覆盖文件里我只放三类东西：CI 专用的环境变量、资源限制、以及构建 target。凡是会随环境变化的值都不进基础文件。

推荐用 `-f compose.test.yml -f compose.ci.yml` 的顺序叠加，后面的文件覆盖前面的，排查时从最后一个看起就行。

## 三、等待依赖就绪与超时兜底

启动顺序、就绪状态、可用状态，是三件不同的事，也是 Compose 里最容易被混为一谈的地方。

分不清它们，就会出现「容器全是 running，测试还是连不上」这种看起来毫无道理的故障。

我现在的判定标准只留一条：healthcheck 转绿之前，测试进程一律不许启动。

### 3.1 健康检查与依赖边界

`depends_on` 只保证容器启动顺序，不保证服务可用。这个误解占了我早期 Compose 故障的一半。

`depends_on: { postgres: { condition: service_healthy } }` 才有意义，前提是目标服务真的定义了 healthcheck。

Postgres 的 `pg_isready` 也不完美，它在初始化阶段就会返回成功，此时 `initdb` 还没跑完，连接会直接被拒。

所以我给 `start_period: 5s`，让前 5 秒的失败不计入重试次数，避免误判成异常退出。

另一个细节是 healthcheck 本身也在消耗容器资源。`interval` 设成 1 秒、`retries` 设成 100 这种写法，会让 2 核的小容器 CPU 打满，反而拖慢启动。

我一般用 2 秒一次、20 次重试，覆盖 40 秒的窗口，够用且几乎不占资源。

### 3.2 应用侧的轮询与退避

即便有 healthcheck，应用侧的第一条连接仍然可能失败，因为 TCP 通了不代表协议层就绪。

我要求在测试 setup 里做轮询，最多 60 次、每次间隔 500 毫秒、带 1.3 倍退避，而不是一个固定的 `sleep 5`。

`sleep` 的问题是它把等待变成了赌博：快机器上浪费 4 秒，慢机器上照样失败。轮询则在两种机器上都恰好够用。

Compose v2.17 之后可以直接 `up -d --wait --wait-timeout 120`，它内部就是等所有 healthcheck 转绿，能用就别自己写循环。

```bash
set -euo pipefail
export COMPOSE_PROJECT_NAME="ci-${CI_JOB_ID:-local}-$RANDOM"
if ! docker compose -f compose.test.yml -f compose.ci.yml \
      up -d --wait --wait-timeout 120; then
  docker compose -f compose.test.yml ps
  docker compose -f compose.test.yml logs --no-color --tail 200
  exit 1
fi
```

### 3.3 超时之后必须留下证据

超时失败最常见的处理是直接退出，然后所有人在群里问"到底哪个服务没起来"。

我现在强制在失败分支里做三件事：`ps` 看状态、`logs --no-color --tail 200` 看日志、`inspect` 看 healthcheck 的最近输出。

`--no-color` 别省，带 ANSI 颜色的日志在 CI 网页里会变成一堆乱码，grep 也匹配不上。

`inspect` 里的 `State.Health.Log` 是最有价值的一段，它会告诉你 healthcheck 命令本身的 stderr，比如 `pg_isready: command not found`。

下图是我现在固定的就绪判定链，失败一律走取证分支：

```mermaid
flowchart TD
    A["compose up -d"] --> B{"healthcheck 转绿"}
    B -- 否 --> C{"超过 wait-timeout"}
    C -- 否 --> B
    C -- 是 --> D["ps 与 logs 取证"]
    D --> E["inspect 读 Health.Log"]
    E --> F["退出码非 0"]
    B -- 是 --> G["启动测试进程"]
    G --> H{"用例是否失败"}
    H -- 是 --> D
    H -- 否 --> I["归档报告与日志"]
```

## 四、测试数据的隔离与清理机制

测试数据有两种典型的失败姿势：互相踩，和越堆越多。

前者让并行任务随机失败，后者让流水线在某个周一早上突然全线崩溃，而那天没人改过任何代码。

这两个问题都只能在数据模型层面解决，靠加锁、加重试、加等待时间都只是把故障往后推。

### 4.1 每个任务独占一个库

共享一个测试库、跑完统一 `TRUNCATE` 的做法，只在单机串行时成立，一旦并行就必然互相踩。

我改成"每个任务独占一个 schema"，名字里带进程号与随机后缀，任务结束就 `DROP SCHEMA ... CASCADE`。

这样清理成本极低，也不用维护一长串表的删除顺序，更不会因为某张表加了外键就删不动。

代价是迁移要多跑一次，每次约 200 毫秒。相比串行化的等待，这笔账非常划算。

顺带说，schema 隔离对迁移工具有额外要求：Django 要配 `search_path`，Alembic 要配 `version_table_schema`，否则版本表会写进公共 schema，越跑越乱。

### 4.2 用种子脚本而非快照

早期我用 `pg_dump` 打一份基线快照，每次测试前恢复。快照 380 MB，恢复要 6 秒，还和版本强绑定。

后来全部换成幂等的种子脚本：清空、插入固定 ID 的样本、重置自增序列，一共 0.4 秒。

关键是自增序列要显式 `setval`，否则业务代码里写死的 `id=1` 会和新插入的数据冲突，报错还很难看懂。

```python
import os, pytest, psycopg
from psycopg import sql

@pytest.fixture(scope="session")
def schema():
    name = f"t_{os.getpid()}_{os.urandom(3).hex()}"
    dsn = os.environ["DSN"]
    with psycopg.connect(dsn, autocommit=True) as c:
        c.execute(sql.SQL("CREATE SCHEMA {}").format(sql.Identifier(name)))
        c.execute(sql.SQL("SET search_path TO {}").format(sql.Identifier(name)))
    yield name
    with psycopg.connect(dsn, autocommit=True) as c:
        c.execute(sql.SQL("DROP SCHEMA {} CASCADE").format(sql.Identifier(name)))
```

### 4.3 清理失败同样算失败

如果清理逻辑写在 `finally` 里还被吞掉异常，残留 schema 会一直堆，最后把磁盘写满，表现为"某天开始所有测试都连不上库"。

我把清理异常升级成测试失败，并附上 schema 名，让人一眼看到要去删什么。

同时加一条巡检 SQL，在流水线开头跑一遍，把超过 2 小时没回收的 schema 列出来，作为技术债的量化指标。

```sql
-- 巡检：找出长时间未被回收的测试 schema
SELECT nspname, pg_size_pretty(sum(pg_total_relation_size(oid))) AS size
FROM pg_namespace
WHERE nspname LIKE 't\_%'
GROUP BY nspname
ORDER BY size DESC
LIMIT 20;
```

## 五、并行流水线端口冲突治理

单机串行时，端口冲突几乎不会出现；一旦开了并行，它立刻变成排名第一的红叉原因。

根源在于 Compose 默认按项目名划分命名空间，而绝大多数手写脚本根本没有设置项目名。

默认项目名取的是目录名，于是同一台 runner 上的两个 job 只要工作目录同名，就会默认住进同一间屋子。

### 5.1 项目名必须带随机后缀

Compose 用项目名做容器、网络、卷的命名空间前缀。项目名相同，两个并行 job 就会争抢同一批资源。

最典型的报错是 `Bind for 0.0.0.0:5432 failed: port is already allocated`，看起来像端口问题，本质是命名空间撞了。

我固定用 `ci-${CI_PIPELINE_ID}-${CI_NODE_INDEX}`，本地跑则加 `$RANDOM`。名字里有信息，出问题能直接定位到哪个 job。

注意 `COMPOSE_PROJECT_NAME` 必须导出成环境变量，写在 `-p` 参数里容易在长脚本的某个分支里漏掉。

### 5.2 不发布端口改走内部网络

根治端口冲突的办法是不发布端口。容器之间通过服务名互相访问，端口只在网络内部有意义。

这需要测试进程也容器化，或者用 `docker compose exec` 在依赖容器里跑测试。前者更干净，后者更省事。

我选前者，测试镜像和生产镜像共用同一个 base 层，只是 entrypoint 不同，构建时间几乎没增加。

如果确实需要从 runner 直连，我就发布到 `127.0.0.1` 而不是 `0.0.0.0`，至少不会暴露到公网地址上。

端口段一旦定下来就要写进文档，不能散落在脚本的魔法数字里。新人接手时最怕的就是「为什么要从 18000 开始」这种无解问题。

### 5.3 预留固定的端口区间

还有一种情况必须发布端口：浏览器端到端测试，Playwright 要访问一个真实地址。

这时我给每个并行分片预留 100 个端口，按 `18000 + (shard - 1) * 100` 计算，分片之间永不重叠。

| 分片 | 端口段 | 数据库 schema | 备注 |
| --- | --- | --- | --- |
| shard 1 | 18100-18199 | t_1_xxxx | 前端主流程 |
| shard 2 | 18200-18299 | t_2_xxxx | 支付与订单 |
| shard 3 | 18300-18399 | t_3_xxxx | 后台管理 |
| shard 4 | 18400-18499 | t_4_xxxx | 定时任务回放 |

```bash
# 每个并行分片独立的项目名与端口段
SHARD="${CI_NODE_INDEX:-1}"
OFFSET=$(( (SHARD - 1) * 100 ))
export COMPOSE_PROJECT_NAME="ci-${CI_PIPELINE_ID:-0}-${SHARD}"
export APP_PORT=$(( 18000 + OFFSET ))
docker compose -f compose.test.yml -f compose.ci.yml up -d --wait
curl -fsS "http://127.0.0.1:${APP_PORT}/healthz"
```

## 六、产物与日志的归档方式

流水线的价值有一半是在失败时体现的。成功的那次没人看日志，失败的那次要是没有日志，整个团队就只能靠猜。

归档做得好，平均定位时间能从半小时压到五分钟，这个差距比构建提速带来的收益大得多。

### 6.1 失败时抓取全量日志

成功时没人看日志，失败时日志又刚好被容器回收，这是最难受的组合。

我在每个 job 结束前固定跑一次 `logs --no-color --timestamps`，重定向到 `artifacts/logs/`，成功失败都存。

只保留 7 天。日志的价值集中在失败后的一小时内，存太久既占配额也没人翻。

要注意 `logs` 默认只输出当前存在的容器，`down` 之后就拿不到了，所以顺序必须是先捞日志再 `down`。

还有个技巧：先用 `docker compose ps -q` 拿到本次项目的容器 ID 再逐个 `docker logs`，可以避免把 runner 上其他任务的日志也扫进来。

### 6.2 测试报告统一成一份

JUnit XML 是唯一被大部分平台原生解析的格式，无论用 pytest、Jest 还是 Go test，都值得转换一次。

pytest 加 `--junitxml`，Jest 加 `--reporters=jest-junit`，Go 用 `go-junit-report` 转，成本都是一行命令。

统一格式的好处是失败用例能直接渲染成列表，不用点进 20 MB 的原始日志里找 `FAILED`。

报告里最有价值的字段其实是用例耗时。我把单条超过 30 秒的标成慢用例，每周看一次趋势，比盯着覆盖率数字有用得多。

```yaml
- name: 归档失败现场
  if: failure()
  uses: actions/upload-artifact@v4
  with:
    name: compose-logs-${{ matrix.shard }}
    path: |
      artifacts/logs/*.log
      artifacts/reports/*.xml
    retention-days: 7
```

### 6.3 构建缓存不要塞进产物

我见过有人把 `.cache` 目录整体上传成 artifact，单个包 1.2 GB，每次流水线上传要 90 秒。

缓存应该走缓存通道，产物只放"人要看的东西"：报告、截图、关键日志、覆盖率。

判断标准很简单：如果这个文件删了不影响排查，也不影响下游 job，它就不该出现在产物里。

## 七、缓存与镜像体积的取舍

CI 里最贵的资源是等待。镜像构建往往占掉流水线三分之一的时间，而其中绝大部分是重复劳动。

缓存优化的核心只有一句话：把变化频率低的层放在前面，把变化最快的层放在最后。

听起来简单，但我见过的 Dockerfile 里至少一半把源码拷贝写在了依赖安装之前。

### 7.1 分层顺序决定命中率

镜像构建的缓存命中率几乎完全由 Dockerfile 的行序决定，依赖声明必须早于源码拷贝。

`COPY requirements.txt` 再 `pip install`，最后才 `COPY . .`，这一个小调整能把构建从 3 分钟压到 20 秒。

反过来的写法每次改一行代码都会让依赖层失效，重新装一遍全量包，团队里没人受得了。

```dockerfile
FROM python:3.12-slim AS base
ENV PYTHONDONTWRITEBYTECODE=1 PIP_NO_CACHE_DIR=1
WORKDIR /app
COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install -r requirements.txt
COPY . .
CMD ["pytest", "-q", "--junitxml=artifacts/reports/junit.xml"]
```

### 7.2 构建缓存挂到远端

CI runner 是临时的，本地缓存层用完就没了，所以要显式导出到镜像仓库。

`--cache-to type=registry,mode=max` 会把每一层都推上去，比 `min` 多一倍存储，但命中率高得多。

实测在 6 个并行 job 的场景下，`mode=max` 让平均构建时间从 2 分 40 秒降到 35 秒，代价是仓库多出约 4 GB。

```bash
docker buildx build \
  --cache-from type=registry,ref=ghcr.io/acme/app:cache \
  --cache-to   type=registry,ref=ghcr.io/acme/app:cache,mode=max \
  --tag app:test --load .
```

### 7.3 测试镜像不要复用生产镜像

生产镜像追求小，测试镜像追求全，两者目标相反，强行合并只会两头不讨好。

测试镜像要带编译工具、调试器和测试框架，体积 1.8 GB 很正常；生产镜像 180 MB 才是常态。

我的做法是分两个 target，共用 `base` 层，CI 构建 `test` target，发布构建 `prod` target，缓存还能互相复用。

测试镜像的体积不必苛求，但它的拉取时间要算进流水线预算。我要求首层命中缓存时，拉取加启动不超过 15 秒。

## 八、六个高频坑与上线清单

下面这些不是理论推演，而是我在项目里真实踩过的坑，每一条都对应过一次以上的红叉。

建议按顺序对照自己的流水线看一遍，能对上三条以上的，基本都值得当天就改。

### 8.1 六个最容易翻车的坑

下面六条是我这两年踩得最实的，按出现频率排序，每条都给了可直接落地的处置方式。

表格里的"征兆"一列最有用，因为故障现场通常只剩这一条线索。

| 高频坑 | 征兆 | 根因 | 处置 |
| --- | --- | --- | --- |
| 用 `sleep` 等依赖 | 慢机器偶发连接被拒 | 启动耗时不确定 | 轮询加退避，或 `--wait` |
| 项目名未隔离 | `port is already allocated` | 命名空间撞车 | 项目名带 pipeline 与分片号 |
| 卷未清理 | 本地绿 CI 红 | 隐式数据依赖 | CI 固定 `down -v` |
| 日志先于清理丢失 | 失败后无日志可看 | `down` 回收容器 | 先 `logs` 再 `down` |
| healthcheck 缺失 | `depends_on` 不生效 | 只保证启动顺序 | 显式写 healthcheck |
| 清理异常被吞 | schema 越堆越多 | `finally` 里 `pass` | 清理失败升级为失败 |

### 8.2 上线前检查清单

这份清单我要求每个新项目在接入流水线时逐条打勾，少一条就先别合并。

- 所有镜像标签钉到 minor，禁止 `latest`。
- 每个依赖都有 healthcheck，`interval` 不超过 5 秒。
- 等待依赖用轮询或 `--wait`，全仓库搜不到 `sleep`。
- `COMPOSE_PROJECT_NAME` 含 pipeline ID 与分片号。
- 依赖网络设为 `internal`，默认不发布端口。
- 测试数据按 schema 隔离，清理失败视为失败。
- 失败分支固定导出 `ps`、`logs --no-color`、`Health.Log`。
- 测试报告统一 JUnit XML，产物保留 7 天。
- 构建缓存走 registry，`mode=max`，并在 README 记录体积。
- 本地 `make test` 与 CI 使用同一份 compose 文件。

最后一条最容易被忽略，却决定了这套东西能不能长期维护。两份配置一旦分叉，所有调试经验都会在两边的差异里失效。
