# Docker Compose Profiles 实战：按需拉起调试与监控组件栈

`docker compose --profile monitor up -d` 和 `docker compose up -d grafana` 都能启动 Grafana，但前者按组选择服务，后者只指定一个目标。即使两条命令最后创建了相同的容器，选择过程也不相同。

区别可以通过一个独立的邮件捕获服务来验证。假设 Mailpit 和指标导出器都属于调试组，按组启动会同时选中两者；单独启动 Mailpit 时，Compose 不会因为组名相同就启动导出器。

判断一次启动的范围，需要分别回答三个问题：配置中有哪些可用服务，命令选中了哪些目标，当前项目里已经有哪些容器。三者分别对应配置解析、依赖展开和运行状态检查。

## 一、按功能划分默认服务与可选组件

### 默认集合的划分依据

示例以本地 Redis 为基础服务。默认任务是读写缓存，验证标准是能够写入一个带过期时间的键，并在过期前读回相同的值。邮件捕获、指标导出和图表展示均不参与这条数据路径。

调试任务有两类：检查应用发出的测试邮件，以及查看缓存连接数等运行指标。前者需要 Mailpit，后者需要 Redis 指标导出器。两者都归入 `debug`，但没有相互依赖的理由。

监控任务需要持续抓取指标并展示时间序列。Prometheus 负责采集和查询，Grafana 负责展示。导出器同时属于 `debug` 和 `monitor`，两个组启用时共用同一个服务定义。

| 服务名 | 所属分组 | 直接依赖 | 可单独验证的结果 |
| --- | --- | --- | --- |
| `redis` | 默认 | 无 | 缓存键可读写 |
| `mailpit` | `debug` | 无 | 测试邮件进入收件箱 |
| `exporter` | `debug`、`monitor` | `redis` | 指标端点报告缓存连接状态 |
| `prometheus` | `monitor` | `exporter` | 查询返回采集目标的状态 |
| `grafana` | `monitor` | `prometheus` | 数据源查询返回时间序列 |

图中的箭头从依赖方指向被依赖方，表示示例中声明的启动约束，而非指标数据的传输方向。Mailpit 没有连线，因此可以用于区分按组启动和按名称启动。

```mermaid
flowchart LR
    subgraph D["仅 debug"]
        M["mailpit"]
    end
    subgraph O["仅 monitor"]
        G["grafana"] --> P["prometheus"]
    end
    subgraph S["debug 或 monitor"]
        E["exporter"]
    end
    subgraph C["默认可用"]
        R["redis"]
    end
    P --> E
    E -->|service_healthy| R
```

### 分组与依赖的区别

分组回答的是服务在哪些场合可用。服务没有声明 `profiles` 时，不受分组过滤；声明多个名称时，只要其中一个名称处于激活状态，服务就符合筛选条件。

依赖回答的是启动某个目标还需要哪些服务。示例让 Grafana 依赖 Prometheus，是为了按名称启动面板时也能启动查询服务，并非 Grafana 进程本身必须连接 Prometheus 才能运行。

如果监控对象是远端缓存，导出器可以直接配置远端地址，不必依赖本地 Redis。此时按名称启动 Grafana 将不再沿依赖链启动本地缓存，但按组启动仍会选中未分组的 Redis。

这一区别也适用于业务进程。若发送邮件是可关闭的功能，核心服务可以在默认模式下禁用发送。若业务必须连接邮件服务器才能启动，默认配置就需要提供可用的服务器，不能仅删除依赖声明。

## 二、构造可独立验证的本地配置

### 缓存与调试服务

以下示例使用支持内联 `configs.content` 的 Docker Compose v2.23.1 或更新版本，采用 Linux 容器。三段 YAML 按顺序组成一份 `compose.yaml`，第二段继续写在第一段的 `services` 映射下。

实验假设当前目录没有额外的覆盖文件，项目名未被其他实验占用，宿主机示例端口空闲。命令使用 Bash 语法，默认环境及自动加载的 `.env` 均未指定活动分组。

```yaml
services:
  redis:
    image: redis:7.4-alpine
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 2s
      retries: 5
      start_period: 10s
  mailpit:
    image: axllent/mailpit:v1.21.8
    profiles: [debug]
    ports:
      - "127.0.0.1:8025:8025"
      - "127.0.0.1:1025:1025"
  exporter:
    image: oliver006/redis_exporter:v1.66.0
    profiles: [debug, monitor]
    environment:
      REDIS_ADDR: redis://redis:6379
    depends_on:
      redis:
        condition: service_healthy
    ports:
      - "127.0.0.1:9121:9121"
```

Redis 没有发布宿主机端口。导出器通过项目默认网络解析服务名 `redis`，连接容器内的 6379 端口。宿主机上的缓存检查则通过 `docker compose exec` 在运行中的容器内完成。

Mailpit 发布两个不同协议的端口。1025 接收 SMTP 邮件，8025 提供网页界面。宿主机进程可连接 `127.0.0.1:1025`；同一网络内的应用容器应连接 `mailpit:1025`。

如果邮件全部来自项目网络，删除第一段中的 1025 端口映射不会阻断容器之间的投递。相反，删除 8025 映射后，即便收件正常，宿主机也不能再通过原来的本地地址查看收件箱。

### 采集与展示服务

第二段在同一层级追加两个服务。Prometheus 从只读配置中读取抓取目标，Grafana 通过预配置的数据源访问查询接口。端口映射只供宿主机检查，不参与容器间的地址解析。

```yaml
  prometheus:
    image: prom/prometheus:v2.55.1
    profiles: [monitor]
    depends_on: [exporter]
    configs:
      - source: scrape
        target: /etc/prometheus/prometheus.yml
    ports:
      - "127.0.0.1:9090:9090"
  grafana:
    image: grafana/grafana:11.3.1
    profiles: [monitor]
    depends_on: [prometheus]
    configs:
      - source: datasource
        target: /etc/grafana/provisioning/datasources/redis.yaml
    ports:
      - "127.0.0.1:${PANEL_PORT:-3000}:3000"
```

第三段回到顶层，`configs` 与 `services` 左侧对齐。两个竖线表示保留换行的 YAML 字符串，字符串内部的缩进属于对应程序的配置，而非 Compose 服务字段。

```yaml
configs:
  scrape:
    content: |
      global:
        scrape_interval: 15s
        scrape_timeout: 5s
      scrape_configs:
        - job_name: cache
          static_configs:
            - targets: ["exporter:9121"]
  datasource:
    content: |
      apiVersion: 1
      datasources:
        - name: CacheMetrics
          type: prometheus
          access: proxy
          url: http://prometheus:9090
          isDefault: true
```

这里有两次独立的解析。Compose 校验配置对象是否存在、挂载位置是否有效；Prometheus 和 Grafana 在启动时分别解释文件内容。写错采集任务字段不一定导致 `docker compose config` 失败。

数据源名称是 `CacheMetrics`，采集任务名称是 `cache`。前者用于在 Grafana 中选择查询后端，后者进入指标的 `job` 标签。用数据源名称过滤任务标签将得到空结果。

配置只创建数据源，不创建仪表盘。验证时可直接进入 Grafana 的探索视图选择该数据源执行查询，不需要导入模板，也不依赖特定仪表盘中的变量定义。

镜像标签用于明确示例的版本范围，不代表当前安全基线。实验仅适合隔离的本地环境。长期使用前需评估镜像更新、管理账号认证和数据保存策略，不能把默认登录设置直接用于共享环境。

## 三、推导不同启动命令的服务范围

### 按组筛选服务

不带服务名的 `up` 以当前配置中所有启用的服务为目标。设默认集合为 `{redis}`，调试组为 `{mailpit, exporter}`，监控组为 `{exporter, prometheus, grafana}`，按组启动取这些集合的并集。

因此只启用调试组时有三个服务，只启用监控组时有四个。两个组同时启用时，服务数为 `1 + 2 + 3 - 1 = 5`，最后减去的是重复出现的导出器。该计算假设每个服务只有一个副本。

```bash
docker compose version
docker compose config --profiles
docker compose config --services
docker compose --profile debug config --services
docker compose --profile monitor config --services
docker compose --profile debug --profile monitor config --services
COMPOSE_PROFILES=debug,monitor docker compose config --services
docker compose --profile "*" config --services
```

`config --profiles` 用于列举配置中声明的分组，不能证明这些分组已经启用。`config --services` 用于查看当前解析结果中的服务名，比较时应按集合而非输出顺序判断。

命令行的多个分组分别使用 `--profile` 传入；环境变量 `COMPOSE_PROFILES` 使用逗号分隔。显式命令行选项优先于对应的环境变量，不应依赖两处列表自动合并。

Bash 中写在命令前的变量赋值仅对该次调用生效。通过 `export` 设置的变量则会影响后续子进程。清除终端变量后，若默认集合仍含调试组件，还需要检查 Compose 读取的环境文件。

带引号的星号表示启用全部分组，引号用于阻止命令解释器把星号展开成文件名。当前配置中全选与显式选择两个组等价；若增加压测组，前者会包含压测服务，后者不会。

### 按名称限定目标

显式指定带分组的服务名时，即使没有传入相应的分组选项，Compose 也能直接选中该目标。通常还会启动目标所需的依赖，但不会自动把同组的其他服务全部作为启动目标。

下表假定每条命令都从空项目开始，省略公共前缀 `docker compose`。表中的服务是预期启动范围，不包括此前已存在的容器，也不表示服务一定能通过健康检查。

| 命令后缀 | 预期启动服务 | 选择原因 |
| --- | --- | --- |
| `up -d` | `redis` | 仅默认集合 |
| `--profile debug up -d` | `redis`、`mailpit`、`exporter` | 默认集合与调试组求并集 |
| `up -d mailpit` | `mailpit` | 单个目标，无依赖 |
| `--profile debug up -d exporter` | `exporter`、`redis` | 目标已限定，邮件服务不参与 |
| `up -d prometheus` | `prometheus`、`exporter`、`redis` | 沿依赖方向展开，不包含上游面板 |
| `up -d grafana` | `grafana`、`prometheus`、`exporter`、`redis` | 递归展开整条监控依赖链 |

单独启动 Mailpit 是验证默认服务语义的最小反例。Redis 虽然始终符合分组筛选条件，却既不是指定目标，也不是邮件服务的依赖，所以不会因这条命令而启动。

`--no-deps` 可以让指定目标的启动操作不再带起依赖。它不会替换连接地址，也不会创建缺少的数据库。在空项目中仅启动导出器，即使指标端口可访问，也不能据此断定缓存连接正常。

### 必需依赖的闭合条件

假设把导出器改成只属于 `debug`，同时保留 Prometheus 对导出器的必需依赖。只激活 `monitor` 时，依赖方可用，被依赖方却被过滤，配置无法满足该依赖。

这种错误发生在构建服务关系时，与 Redis 初始化耗时无关。全组选项会使两端同时可用，反而掩盖单组配置错误，因此单独验证每个分组比仅验证全量配置更有意义。

修复方式取决于依赖目的。若两个场景确实需要同一个导出器，可恢复双分组声明。若监控组应连接远程导出器，则应同时修改抓取地址和本地依赖关系，避免保留无效的启动约束。

支持 `depends_on.required: false` 的版本允许对缺失的可选依赖发出警告而非按必需依赖处理。该设置适用于缺少辅助服务仍能正常工作的场合，不能使依赖该目标的指标凭空出现。

## 四、从容器启动验证到业务数据

### 默认读写与邮件投递

以下命令从默认栈开始，再单独追加邮件服务。缓存写入使用实验专用键并设置六十秒有效期，读回结果应为 `ready`。两次操作若相隔超过有效期，空结果不能作为连接失败的证据。

```bash
docker compose up -d --wait
docker compose exec -T redis redis-cli SET profile:probe ready EX 60
docker compose exec -T redis redis-cli GET profile:probe
docker compose up -d mailpit
docker compose --profile "*" ps -a
python - <<'PY'
from email.message import EmailMessage
from smtplib import SMTP

msg = EmailMessage()
msg['From'] = 'sender@example.test'
msg['To'] = 'inbox@example.test'
msg['Subject'] = 'profile-probe-01'
msg.set_content('SMTP delivery probe')
with SMTP('127.0.0.1', 1025, timeout=5) as client:
    client.send_message(msg)
PY
```

投递部分假定宿主机安装了 Python 3 且 Mailpit 已开始监听。若刚启动时连接被拒绝，可先查看邮件服务日志，再单独重试投递部分。重复执行整个片段会同时刷新缓存键的有效期。

本地收件箱地址为 `http://127.0.0.1:8025`。以主题和收件地址定位测试邮件，可以区分本次投递与历史记录。该实验只验证本地 SMTP 接收，不涉及外部域名解析或真实邮箱送达率。

此时项目应包含先前启动的 Redis 和后来追加的 Mailpit。若只查看第二条启动命令的输出，可能看不到未发生变化的缓存容器；这与空项目中单独启动邮件服务的结果并不矛盾。

### 进程状态与就绪条件

示例中的 Redis 健康检查在容器内执行 `redis-cli ping`，由 Docker 根据命令退出状态判定结果。该探针适用于示例的无认证配置，不验证导出器所在容器的网络路径。

`start_period` 为启动阶段提供宽限时间。宽限期内的失败通常不计入连续失败次数；如果探测已提前成功，后续失败便会开始计数。它不表示容器必须等待十秒才接受首次检查。

`timeout` 限制单次探测时长，`interval` 影响检查间隔，`retries` 定义连续失败阈值。探测本身也消耗时间，因此不能简单把间隔乘以重试次数当成精确的失败时刻。

导出器使用 `service_healthy`，启动时等待缓存通过健康检查。监控链其余部分使用短格式依赖，只要求依赖服务先启动。Prometheus 首次抓取可能早于导出器开始监听，后续周期仍会继续尝试。

健康状态变为 `unhealthy` 不等于进程退出。普通 Compose 环境不会仅因该标记自动重启容器，也不会持续停止依赖方。运行期间的连接恢复仍取决于客户端的重连和超时策略。

### 分层核对监控链路

在前面的项目中启用监控组后，已运行的邮件服务并不会自动停止。以下检查分别读取导出器暴露的原始指标、Prometheus 的就绪状态和即时查询结果，宿主机需具备 `curl`。

```bash
docker compose --profile monitor up -d --wait
docker compose --profile "*" ps -a
curl -fsS http://127.0.0.1:9121/metrics | grep '^redis_up'
curl -fsS http://127.0.0.1:9090/-/ready
curl -fsSG http://127.0.0.1:9090/api/v1/query \
  --data-urlencode 'query=up{job="cache"}'
curl -fsSG http://127.0.0.1:9090/api/v1/query \
  --data-urlencode 'query=redis_up{job="cache"}'
```

`--wait` 对有健康检查的服务等待健康状态，对没有健康检查的服务通常只等待运行状态。查询前还需要等待 Prometheus 完成至少一次抓取，启动命令退出不表示样本已经写入。

`up` 由 Prometheus 针对抓取目标生成；`redis_up` 由导出器报告，描述导出器与缓存之间的连接情况。两者观测的位置不同，适合结合目标地址、样本时间和错误日志定位故障。

| 查询现象 | 能够确认的事实 | 下一项检查 |
| --- | --- | --- |
| `up` 无结果 | 当前查询未匹配到序列 | 任务名称、目标发现和首次采集时间 |
| `up` 为 0 | 最近一次相应抓取失败 | 目标页中的错误、端口和超时设置 |
| `up` 为 1，`redis_up` 为 0 | 抓取成功，导出器报告缓存连接失败 | 缓存地址、认证及网络可达性 |
| 两者均为 1，面板为空 | 采集链路有成功样本 | 数据源、查询标签和面板时间范围 |

即时查询的 JSON 响应中，接口状态为成功只表示表达式执行成功。还需查看 `data.result` 是否为空，并核对返回的 `instance` 标签，避免把其他目标的健康样本当成当前实例的结果。

## 五、控制网络边界与配置差异

### 项目名称和端口分配

Compose 默认按项目划分网络。两个项目都可使用 `redis` 作为内部服务名，各自的导出器在本项目网络中解析该名称。手动指定相同的全局容器名会破坏这种并行运行能力。

项目隔离并不隔离宿主机端口。假设两个项目均发布 `127.0.0.1:3000`，第二个面板无法再次绑定同一地址和端口。即使通过 `-p` 设置不同的项目名，这个冲突仍然存在。

示例允许用 `PANEL_PORT=3300` 改变面板的宿主机端口，容器内端口仍为 3000。若两个监控组并行运行，导出器和 Prometheus 的发布端口也必须分别调整或取消。

当面板是唯一需要访问的入口时，可以取消 9121 和 9090 的宿主机映射，保留容器网络内的采集和查询地址。此时前面的宿主机直连检查将不再适用，应改从网络内验证。

绑定回环地址能够缩小对外暴露范围，却不提供身份认证。同一主机上的其他进程仍可能连接这些端口。邮件正文、调试请求和指标标签应使用合成数据，避免包含真实凭据或个人信息。

### 分组与文件合并

分组用于选择服务，覆盖文件用于改写配置。启用 `debug` 不会自动执行某个同名覆盖文件，也不会自动把业务进程的 SMTP 地址从远端切换到 Mailpit。

假设应用默认关闭邮件投递，调试配置需要同时完成两件事：选中邮件捕获服务，并把应用的投递开关和目标地址调整为本地值。只完成前者时，收件箱为空可能是应用从未发起投递。

使用多份文件时，后续文件既能修改已有服务，也能新增服务。端口等序列字段有专门的合并规则，新增一个回环地址映射并不保证原有的全接口映射已经移除。

例如基础配置发布 `3000:3000`，覆盖配置增加 `127.0.0.1:3000:3000`。由于绑定地址不同，两项可能同时保留，甚至在创建容器时产生端口冲突。验收对象应是合并后的 `ports` 列表。

分组声明同样需要检查最终结果。普通空列表不能作为通用的清除指令。支持 `!reset` 的 Compose 版本可显式重置字段；涉及版本兼容时，也可把可选服务放入独立文件，仅在需要时加载。

## 六、用配置矩阵检查服务选择规则

### 比较服务名集合

静态检查需要同时覆盖默认、调试、监控和组合四种模式。只检查默认模式无法区分可选服务被删除和正常过滤；只检查全部模式则无法发现某个工具意外进入默认集合。

下面的 Python 示例假设当前目录只有目标配置，环境文件没有设置额外分组。子进程移除从终端继承的分组变量，显式指定配置文件，避免自动加载的覆盖文件改变检查对象。

```python
import os
import subprocess

env = os.environ.copy()
env.pop('COMPOSE_PROFILES', None)
core = {'redis'}
debug = {'mailpit', 'exporter'}
monitor = {'prometheus', 'grafana', 'exporter'}
for groups, extra in [
    ([], set()), (['debug'], debug), (['monitor'], monitor),
    (['debug', 'monitor'], debug | monitor), (['*'], debug | monitor),
]:
    cmd = ['docker', 'compose', '-f', 'compose.yaml']
    for group in groups:
        cmd.extend(['--profile', group])
    out = subprocess.check_output(cmd + ['config', '--services'],
                                  env=env, text=True)
    actual = set(out.splitlines())
    want = core | extra
    if actual != want:
        raise SystemExit((groups, want - actual, actual - want))
```

输出差异依次表示当前分组、缺少的服务和额外的服务。若配置本身存在无效依赖，子进程会以非零状态结束，脚本不会把失败输出误当成空集合继续比较。

可以通过假设变更检查规则是否覆盖预期风险。若删除 Mailpit 的分组声明，默认集合多出 `mailpit`；若删除导出器的调试分组，调试集合缺少 `exporter`。两种错误的全量集合都可能保持不变。

服务名相同也不代表设置相同。若导出器的缓存地址写错，集合比较仍能通过。镜像来源、端口绑定和依赖条件需要另行检查解析后的配置，连接地址则应通过运行时指标验证。

### 区分资源估算与测量

服务数量可以从配置直接计算，内存和启动耗时则取决于镜像缓存、数据规模和负载。只知道少启动两个容器，无法推算节省的内存，也无法断言就绪时间按相同比例缩短。

采集规模可以先按假设计算。设每次成功抓取保留一千条时间序列，采集间隔为十五秒，目标整天在线且序列数量不变。按完整周期计算，每天抓取 `86400 ÷ 15 = 5760` 次。

该目标每天约产生 `1000 × 5760 = 5760000` 个样本。若间隔改为三十秒，则约为二百八十八万个样本。这里没有计入额外生成的抓取指标，也没有假设每个样本占用固定的磁盘空间。

存储还涉及索引、预写日志和压缩后的数据块。即使样本总量相近，把每次请求的唯一编号作为标签也会不断产生新序列。按操作类型或状态类别聚合，更适合观察缓存访问趋势。

比较启动时间时，应将首次拉取镜像与本地已有镜像的启动分开记录。若目标是比较缓存可用时间，两组都应以首次成功读写为终点，不能一组以命令返回为准，另一组以首张图表出现为准。

## 七、按服务范围停止与清理容器

### 保留仍在使用的依赖

调试结束后若仍需监控，适合只停止 Mailpit。导出器同时服务于两个分组，停止整个调试组涉及的全部服务会中断采集。分组没有引用计数，也不会记录某个容器归哪次启动命令所有。

以下命令分为三个阶段：先停止并移除邮件容器，再停止监控链并验证缓存，最后拆除整个实验项目。需要保留运行服务时，只执行对应阶段即可。

```bash
# 结束邮件调试，保留监控链
docker compose --profile debug stop mailpit
docker compose --profile debug rm -f mailpit
docker compose --profile "*" ps -a

# 结束监控，保留缓存
docker compose --profile monitor stop grafana prometheus exporter
docker compose exec -T redis redis-cli GET profile:probe
docker compose exec -T redis redis-cli PING

# 仅在整个实验结束后执行
docker compose --profile "*" down
```

缓存键可能已自然过期，因此清理后的 `GET` 返回空值不代表 Redis 已停止。`PING` 用于确认进程仍可响应；若需确认保留了原容器，可比较停止监控前后的 `docker compose ps -q redis` 输出。

`stop` 保留容器，`rm` 删除已停止的服务容器，`down` 则面向项目拆除所选容器和相关网络。只想关闭调试工具时，不宜用带调试分组但不限定服务的 `down`，默认服务也可能被纳入范围。

### 核对数据与运行状态

容器与卷的生命周期不同。普通 `down` 默认不删除命名卷；匿名卷即使保留，也不保证后续创建的容器会自动挂回原卷。需要跨实验保存的数据应显式定义存储位置和保留规则。

`--remove-orphans` 用于清理项目中已不在配置定义内的服务容器，不是关闭某个分组的专用选项。多套配置共用项目名时，清理前需要核对文件集合，避免误删其他配置仍在使用的服务。

最终检查应区分配置与现场：`config --services` 说明下一次按组启动会选中哪些服务，`ps -a` 显示项目内已有容器的状态，实际读写或指标查询才说明数据路径是否正常。
