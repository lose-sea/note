# Docker Compose 环境治理实战：配置分层与环境隔离

> 上周五我改了一行 `.env`，重启后线上服务仍然连向旧数据库。
> 排查两小时才发现，`.env` 只参与 compose 文件自身的变量替换，根本不会自动灌进容器。
> 同一份 compose 要同时服务 dev / test / prod，这种「看着配了、其实没生效」的坑，我一年踩了不下十次。

## 一、混乱现场：一套配置三套环境

### 1.1 三个环境都要什么

我这套系统一共 8 个服务，本地开发、联调测试、线上生产各跑一套。三套环境的诉求几乎每天都不同：数据库地址、Redis 端口、日志级别、特性开关、并发上限。

一开始我的做法很直接：哪套环境要上线，就手动改一遍 `environment`。结果可想而知，周一改过 dev 的参数，周五忘了还原，测试环境拿着 dev 的数据库地址跑了一下午。

直到我把 compose 文件复制成三份、每份几百行之后，才意识到这条路走不通。复制意味着三份配置会各自漂移：今天在 prod 里修好的连接池参数，下周可能在 dev 里又用回旧值，谁都没法保证三份文件还长得一样。

后来我统计了一下，两个月内因为「环境配置串味」引发的事故有 7 起，平均每周接近一次。每次排查都要把 8 个服务逐个 `docker inspect` 看环境变量，效率极低，错的还常常不是你以为的那一个服务。

### 1.2 我踩过的第一个坑

最典型的一次事故：我在 `docker-compose.yml` 里写死了 `REDIS_HOST: 127.0.0.1`，本地跑得好好的，一到服务器就超时。

那个周五晚上九点，前端联调一直报「缓存不可用」。我登录服务器 `docker inspect` 一看，`REDIS_HOST` 果真是 127.0.0.1，容器拿着这个地址去连自己的回环口，自然什么都连不上。

原因很简单，容器里的 `127.0.0.1` 是容器自己，不是宿主机，更不是 Redis 所在的那台机器。三个环境共用一份配置，第一步要解决的，就是把差异从文件里抽出来，而不是靠手改。

那次事故之后我做了一件小事：把所有服务名、端口、连接地址收进一张环境对照表，谁问起哪个环境连哪里，先查表再动手。这张表后来演变成了本章末尾的表，也成了分层设计的起点。

### 1.3 治理目标清单

动手之前先立规矩，我给自己定了五条目标：

- 一份 compose 模板，三套环境差异用覆盖文件表达，不复制粘贴。
- 变量来源可追溯，看到 `DB_HOST` 能一眼说出它来自哪一层。
- 密钥类配置（密码、Token）禁止进入任何能被 git 追踪的文件。
- 本地渲染结果与 CI 渲染结果必须一致。
- 任何环境改动都能用一条命令校验，而不是靠肉眼比对。

注意最后一条：一条命令校验不是口号，是后面 config 系列命令能兜底的前提。没有它，再漂亮的分层设计都会在执行时慢慢腐烂，最后又退化成「靠人肉比对三份文件」。

三套环境的典型差异，先落到一张表上：

| 维度 | dev | test | prod |
| --- | --- | --- | --- |
| 数据库 | 本地 MySQL 3306 | 共享测试库 | 云 RDS 主从 |
| 日志级别 | DEBUG | INFO | WARN |
| 调试服务 | 全开 | 按需开启 | 全关 |
| 数据重置 | 随意 | 每次跑完清空 | 禁止 |

后面所有章节，都是围绕这张表上的差异来设计方案的，先有差异清单，再有分层方案，顺序不能反。

## 二、优先级之争：谁覆盖谁一目了然

### 2.1 官方优先级顺序

先说结论：容器里最终生效的环境变量，由高到低依次是命令行 `-e`、compose 的 `environment` 属性、`env_file` 列表、Dockerfile 里的 `ENV`。

`environment` 永远压过 `env_file`，这是 compose 规范写死的，不用怀疑。而 `env_file` 的值，又压过 Dockerfile 里声明的默认值。

很多人误以为 `.env` 和 shell 里 export 的变量也会进容器，实际上它们只是「插值源」，作用在渲染阶段。除非 compose 文件里用 `${VAR}` 显式引用，否则容器根本看不见这个变量。

```mermaid
flowchart TD
    A["docker compose run -e KEY=val"] --> B["environment 属性"]
    B --> C["env_file 列表（靠后优先）"]
    C --> D["Dockerfile ENV 默认值"]
    D --> E["最终容器环境变量"]
```

这张图我建议贴在文档开头，几乎所有「变量没生效」的排查，都可以按这条链路从上往下定位：先确认命令行没传，再看 environment 有没有写，最后才怀疑 env_file 顺序。

### 2.2 多文件按顺序覆盖

`env_file` 可以挂多个文件，规则是「后列出的赢」。下面这个例子里，两个来源同时出现，最终的值按规则各归其位：

```yaml
services:
  api:
    image: myapp/api:1.4.2
    env_file:
      - ./config/base.env      # LOG_LEVEL=DEBUG
      - ./config/prod.env      # LOG_LEVEL=WARN  靠后，赢
    environment:
      TZ: Asia/Shanghai        # 压过两个 env_file 里的 TZ
```

需要特别说明：`environment` 只覆盖同名的键，不会清空 `env_file` 里其余的变量。base.env 里 `LOG_LEVEL` 之外的 `TZ` 依然生效，只是被 `environment` 的同名键夺走了最终解释权。

很多教程只讲「后写覆盖先写」，却没说覆盖的粒度。覆盖发生在同一个服务、同一个变量名上，不同服务之间完全不互相影响。核对时不要被两个文件里的同名变量绕晕，先确认你盯的是哪一个服务，再看它在哪一层被赋值。

### 2.3 优先级的取舍

设计如此是有道理的：`environment` 写在 compose 文件里，随文件走 review、随 git 走历史，可审计性最好。而 `env_file` 通常是部署时挂载的，变更未必有人 review，属于「活跃但没人盯」的变量源。

我的习惯是：能写进 `environment` 的差异一律写进去，`env_file` 只留给跨环境通用的基础项，例如时区、应用名、超时阈值这类三套环境都一样的值。

校验用一条命令，渲染出来是什么，容器里就是什么：

```bash
docker compose --env-file .env.dev config \
  | grep -E "^(  [a-z_]+:|      [A-Z_]+:)" | head -40
```

我每次改完配置都跑一遍，比上线后翻 `docker inspect` 快十倍，还能在提交前就把低级错误拦下来。这条命令解决的是「我以为改了」与「实际上改了」之间的落差，花十秒，值回票价。

## 三、按场景选择启动的服务

### 3.1 三个典型场景

我的 dev 环境有 8 个服务，但写缓存预热脚本时只需要 Redis，排查消息队列时只需要 Kafka。全部启动既浪费资源，也不利于定位问题——日志刷屏的唯一作用，是淹没真正出问题的那个服务。

实测数据：8 个服务全开，空闲时内存占用约 4.2 GB，笔记本风扇直接起飞；按场景启动后，日常开发只开 3 个，占用压到 1.1 GB 左右。内存只是表象，真正的收益是排障时日志干净了，起服务也快了。

compose 的 `profiles` 就是为「按场景挑服务」设计的。给服务打上 profile 标签，不激活对应 profile 时，该服务默认不启动。三个场景的划分如下：

| 场景 | 激活的 profile | 启动的服务 |
| --- | --- | --- |
| 日常开发 | 默认（无） | api、worker、db |
| 缓存调试 | cache | redis、redis-commander |
| 队列排查 | queue | kafka、kafka-ui |

划分的原则是「频率优先」：最常用的场景不留 profile，直接默认启动，省得每条命令都要多敲一个参数。

### 3.2 profile 服务的启动规则

服务挂了 `profiles` 后有三个默认行为，务必记牢：

- `docker compose up` 不带 `--profile`，profile 服务一律不启动。
- `docker compose run <服务>` 可以无视 profile 直接拉起该服务。
- profile 服务被「无 profile 服务」依赖时，其 profile 会被自动激活。

配合健康检查与依赖的写法如下，`redis` 和 `redis-commander` 同属 `cache`：

```yaml
services:
  redis:
    image: redis:7.2-alpine
    profiles: ["cache"]
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
  redis-commander:
    image: rediscommander/redis-commander
    profiles: ["cache"]
    depends_on:
      redis:
        condition: service_healthy
```

加 healthcheck 的价值不止于启动顺序：依赖方拿到的是「健康」或「未健康」两种状态，而不是「进程起来了」。Redis 进程起来但还没就绪的半分钟里，靠 healthcheck 就能让 api 稳定等待，而不是连一串连接错误日志。

### 3.3 依赖自动激活

一个经常被误解的细节：服务 A 依赖了带 profile 的服务 B，即使不激活 B 的 profile，B 也会被自动拉起来。官方文档写得很明确——被无 profile 服务依赖的 profile 服务，其 profile 会被自动启用。

这个设计保证了 api 永远连得上 redis，不会出现启动即失败。但它也会带来反向困惑：我只想跑 api，redis-commander 却跟着 redis 一起冒出来，因为同一个 profile 全家桶被连带激活。

那次我排查了二十分钟，一直以为是自己命令写错了，最后读了文档才知道是依赖自动激活在作祟。我的建议是：把「必须一起活」的服务放进同一个 profile，依赖写成 `condition: service_healthy`，让激活路径显式可查，别依赖隐式联动。

### 3.4 环境变量控制场景

profile 除了命令行开启，也能用环境变量统一控制，CI 里特别方便：

```bash
export COMPOSE_PROFILES="cache,queue"
docker compose up -d
```

注意两点：一是 `COMPOSE_PROFILES` 与命令行 `--profile` 是叠加关系，不冲突；二是 shell 里 export 的变量会残留，换项目后忘了 unset，下个项目莫名多起一堆容器，最容易疑神疑鬼。

我习惯在脚本开头统一 export，脚本结尾显式注释掉，并在 README 里写明这台机器默认开启哪些 profile。这样同事接手时，不用一个一个容器去猜「它为什么在跑」。

## 四、变量替换与 env 文件的坑

### 4.1 替换语法速查

compose 文件里的 `${VAR}` 支持四类修饰符，我平时只信任前两个：

| 写法 | 含义 | 例子 |
| --- | --- | --- |
| `${VAR:-def}` | 未设置或为空时用默认值 | `${PORT:-8080}` |
| `${VAR-def}` | 仅未设置时用默认值 | `${PORT-8080}` |
| `${VAR:?err}` | 未设置直接报错退出 | `${DB_PASSWORD:?missing}` |
| `${VAR:+alt}` | 已设置时改用 alt | `${DEBUG:+--debug}` |

生产环境我强烈建议给关键变量加 `:?`，让 compose 在渲染阶段就失败，而不是带着空值悄悄上线。我见过一个真实案例：CI 忘记注入 `DB_PASSWORD`，`${DB_PASSWORD}` 渲染成了空串，应用连上了一个没有密码的假库，数据写进去全丢。

再补一句 `:-` 与 `-` 的区别：前者连空字符串也会替换，后者只处理「完全未定义」。两者差一个空串，却能决定开发环境里端口号是 8080 还是空值报错，我建议一律用 `:-`，行为更可预期。

### 4.2 env 文件的解析规则

`.env` 文件有几条解析规则，每条都对应一次真实事故：

- 行内注释别指望：`PORT=8080 # dev` 的 `#` 之后处理不一致，注释必须独占一行。
- 值里带空格要加引号：`GREETING="hello world"`，否则只取第一段。
- 值里的 `$` 会被二次插值，密码含 `$` 必须写成 `$$`。
- `.env` 只在项目目录被读取，换个目录执行命令会静默读不到。

```text
# .env.example —— 只放非密钥的公共插值变量
TZ=Asia/Shanghai
API_TIMEOUT_MS=3000
LOG_LEVEL=INFO
GIT_COMMIT=abc123
```

还有一条隐蔽规则：`.env` 是给本机用的，CI 流水线里默认不读取它。如果 CI 和本地共用一份 env 才能渲染，请在流水线里显式加 `--env-file`，否则两边渲染结果必然不一致，本地好好的，一到流水线就报变量未定义。

### 4.3 典型报错现场

上个月同事把密码写进 `.env`，密码里恰好带个 `$`，结果容器里看到的是被截断的乱码。复现和修复如下：

```bash
# 错误：密码含 $，被当作变量替换，$2026 直接被吞
echo 'DB_PASS=winter$2026' > .env
docker compose run --rm api sh -c 'echo $DB_PASS'   # 输出 winter

# 修复：写成 $$，渲染时还原成字面 $2026
echo 'DB_PASS=winter$$2026' > .env
docker compose run --rm api sh -c 'echo $DB_PASS'   # 输出 winter$2026
```

这类问题最阴险的地方在于：本地 shell 和 compose 渲染各会吃一次 `$`，改一处漏一处。所以我的终极建议是——密码这类字符干脆别进 `.env`，请看下一章。

## 五、密钥与配置的彻底分离

### 5.1 secrets 到底解决了啥

compose 的顶层 `secrets` 把敏感值挂在 `/run/secrets/<名字>` 文件里，容器内按文件读取。和 `env_file` 对比：

| 对比项 | env_file | secrets |
| --- | --- | --- |
| 存放形式 | 明文环境变量 | 只读挂载文件 |
| 暴露面 | inspect、日志都能看到 | 不经过进程环境 |
| 回滚风险 | 改错瞬间全量暴露 | 只影响单个 secret |
| 适合内容 | 通用配置 | 密码、Token、证书 |

容器日志里环境变量常常整片打出，我亲眼见过一次事故现场：报错堆栈把 207 个环境变量全部打印了出来。密钥放 `environment`，等于把家底亮给日志和监控看，一旦日志被采集系统同步出去，密钥就跟着出了内网。

### 5.2 密钥文件实战

定义与挂载是两段配置：顶层 `secrets` 声明来源，服务里声明要挂载哪个：

```yaml
secrets:
  db_password:
    file: ./secrets/db_password.txt
  api_token:
    file: ./secrets/api_token.txt

services:
  api:
    image: myapp/api:1.4.2
    secrets:
      - db_password
      - api_token
```

容器里统一从 `/run/secrets/db_password` 读取。应用启动时读文件、注册为运行时变量，进程环境里查不到明文，`docker inspect` 也看不到。

应用侧读取也不复杂，Python 里三行就能拿到：`secret = open('/run/secrets/db_password').read().strip()`。比 `os.environ` 多一步文件读取，换来的是密钥不落进程环境，防止被子进程继承后泄漏给任意依赖库。

### 5.3 别把密钥放进环境变量

我给自己定的红线有三条：

- `secrets/` 目录加进 `.gitignore`，仓库里只留 `.example` 占位文件。
- 密钥文件权限收紧到 600、目录 700，防止同机其他账号读取。
- 不用 `environment` 传密钥；调试时临时注入，用完即弃。

落盘时执行 `chmod 600 secrets/*.txt && chmod 700 secrets` 即可。这一条经常被忽略，但只要同机部署过别的服务，就会明白权限这道门有多重要。

如果你的 compose 版本够新（2.24+），secrets 还支持 `environment:` 来源，直接把宿主环境的变量转成 secret 文件，适合密钥由 CI 平台托管的场景，仓库里连占位文件都可以省掉。

## 六、本地与 CI 的一致性校验

### 6.1 config 命令的三种用法

`docker compose config` 是治理环境的第一工具，它做三件事：完成变量替换、合并多文件、输出最终渲染结果。所有「到底生效了没」的疑问，都去它的输出里找答案，别去猜。

三个常用变体：

| 命令 | 用途 | 何时用 |
| --- | --- | --- |
| `config` | 输出最终 YAML | 人眼核对差异 |
| `config -q` | 只校验语法与引用 | CI 门禁 |
| `config --format json` | 机器可读输出 | 脚本比对指纹 |

### 6.2 环境差异对比法

本地和 CI 各有一份环境文件，最怕它们悄悄漂移。对策是分别导出渲染结果做对比：

```python
# compare_env.py —— 归一化后对比两份渲染结果
import yaml
dev = yaml.safe_load(open("/tmp/dev.yml", encoding="utf-8"))
ci = yaml.safe_load(open("/tmp/ci.yml", encoding="utf-8"))
only_dev = set(dev["services"]) - set(ci["services"])
only_ci = set(ci["services"]) - set(dev["services"])
changed = {
    s: (dev["services"][s].get("environment"),
        ci["services"][s].get("environment"))
    for s in set(dev["services"]) & set(ci["services"])
    if dev["services"][s] != ci["services"][s]
}
print("dev only:", only_dev, "ci only:", only_ci)
print("changed:", changed)
```

先生成两份渲染文件：本地跑 `docker compose --env-file .env.dev config > /tmp/dev.yml`，CI 侧同样导出 `.env.ci` 的版本，再执行 `python compare_env.py`。输出里出现的任何差异都值得停下来问一句：这条变化，是我今天想要的吗？

这个脚本我在 CI 里也跑，本地与流水线共用同一份比对逻辑，避免「本地脚本和 CI 脚本又不一样」的新一层漂移。

### 6.3 CI 里的三道回归检查

把一致性收口成流水线里的三个硬性动作：

- `docker compose --env-file .env.ci config -q` 校验语法与引用完整性。
- 渲染结果与锁定基线做 sha256 比对，防止有人本地偷改参数。
- 镜像全部按 digest 引用，杜绝 `latest` 带来的隐性漂移。

第二道的做法是：基线版本把 `config --format json` 的输出算成 `ci-config.sha256` 入库，之后每次流水线运行先渲染再比对哈希，不等同就直接失败。第三道靠规范约束：镜像名写成 `myapp/api@sha256:xxxx`，构建脚本统一输出 digest，禁止在 compose 里写 `image: myapp/api:latest`。

Dockerfile 侧同理：构建期默认值用 `${VAR}` 写在 `ENV APP_ENV=${APP_ENV:-dev}` 里，运行期的真实值由部署时的 compose 注入。两者职责分开之后，调试环境不用反复改镜像，改 compose 就能换一套参数。

## 七、六个高频坑与避坑口诀

### 7.1 六个高频坑速览

这一年我在自己项目、同事工位和 CI 报错里收集的高频坑，集中在这六类：

| 坑 | 现象 | 根因 | 解法 |
| --- | --- | --- | --- |
| 改了不生效 | 重启后变量还是旧值 | `.env` 不注入容器 | 用 `environment` / `env_file` |
| 密码被截断 | 连接认证失败 | `$` 被二次插值 | 写 `$$`，或走 secrets |
| profile 全家桶 | 只想跑两个却起来一堆 | 依赖自动激活了 profile | 依赖显式化、同进同出 |
| localhost 谜团 | 容器内连不上本机 | 容器里的 localhost 是自己 | 用服务名或 host-gateway |
| 镜像漂移 | 改了代码没生效 | latest 缓存 + 未重建 | 固定 digest + `--build` |
| 环境漂移 | dev 好 CI 挂 | 两份 env 悄悄不一致 | config 指纹比对 |

这六类里，「改了不生效」出现频率最高，其次是「环境漂移」。巧合的是，两类坑的解药是同一把钥匙：让渲染结果可见、可比对。

### 7.2 两个典型场景拆解

第一个是「改了不生效」。排查时先看容器里真正拿到什么，执行 `docker compose exec api env | grep DB_HOST`；第二行再渲染一遍，执行 `docker compose config | grep DB_HOST`。

两行输出一对比，问题立即现形：如果 `.env` 里有 `DB_HOST`，但渲染结果和容器里都没有，说明没有任何 `environment` 或 `env_file` 引用过它——这就是「改了不生效」的标准身影，变量只是静静地躺在 `.env` 里，从未被使用。

第二个是「localhost 谜团」：容器里连 `127.0.0.1`，连的是容器自己，不是宿主机。要访问宿主机服务，把地址设为 `host.docker.internal`，Linux 上再加一条 `extra_hosts: ["host.docker.internal:host-gateway"]` 映射。

「镜像漂移」则是另一个极易误判的坑：代码改了、compose 没变，`up -d` 之后发现跑的还是旧逻辑。原因是镜像标签还指着 latest，本地缓存没有失效。把标签换成 git 版本号或 digest，这个坑自然消失。

### 7.3 四句避坑口诀

我把上面内容压成四句口诀，贴在终端里：

先看渲染层，再看容器层，两层对不上，就是引用错了位置。

依赖要同 profile，密钥走 secrets，密码里的美元符号记得加倍。

环境差异只留一处，其他全部从文件里删干净。

每次改动跑一遍 config -q，比上线后翻日志划算一百倍。

## 八、上线前检查清单与总结

### 8.1 上线前检查清单

我把每次发布前的检查收敛成一张表，逐项打勾才能点发布按钮：

| 检查项 | 命令/动作 | 通过标准 |
| --- | --- | --- |
| 语法与引用 | `docker compose config -q` | 退出码 0 |
| 渲染核对 | `docker compose config` | 无意外变量 |
| 密钥隔离 | `git ls-files \| grep secret` | 无输出 |
| 权限收紧 | `ls -l secrets/` | 权限 600/700 |
| 指纹一致 | sha256 比对 CI 基线 | 完全一致 |
| profile 冒烟 | 各场景启动一次 | 健康检查通过 |

这张表里最容易被跳过的其实是最后一行「profile 冒烟」。config 校验能保证文件合法，但保证不了三个场景真的都能起来；每次改动后把三个 profile 各拉起一遍，五分钟换一晚安心。

### 8.2 分层配置总览

最终的配置结构长这样：公共骨架一份，环境差异各自一份，合并结果只认 `docker compose config` 的输出。

```mermaid
flowchart LR
    A["compose.yml 公共骨架"] --> E["config 合并渲染"]
    B["compose.dev.yml"] --> E
    C["compose.test.yml"] --> E
    D["compose.prod.yml"] --> E
    E --> F["校验 + 指纹入库"]
```

三套环境使用两套文件：公共的 `compose.yml` 加上各自的覆盖文件。`.env.*` 只存非密钥的插值变量，密钥统一走 `secrets`，是我目前认为性价比最高的分层方式。

目录结构上，我习惯在项目根目录放 `compose.yml`，环境覆盖文件统一收进 `config/`：`config/compose.dev.yml`、`config/compose.prod.yml`。`.env.example` 提交仓库，`.env.*` 全部进 `.gitignore`，新人入职拉代码后复制模板即可开工。

### 8.3 最后的三条建议

配置治理没有银弹，但把「变量分层」和「渲染可见」这两件事做扎实，80% 的环境问题会自己消失。

我现在的流程很固定：改配置 → `config` 看差异 → `config -q` 校验 → 指纹比对 → 发布。全程不超过两分钟，却避免了绝大多数半夜救火。

如果你也正被 dev / test / prod 三套环境折磨，建议先别急着上工具链，把这张清单过一遍，大概率能省下好几个通宵。