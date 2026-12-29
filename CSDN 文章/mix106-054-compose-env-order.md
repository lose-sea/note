# Docker Compose 环境变量优先级实战：shell、env 与 .env

> 凌晨两点切库，线上服务却依然连向旧数据库；明明改了 `.env`，`docker compose config` 里却显示成另一台宿主机 IP。
> 排查半小时后才发现，是运维机 shell 里残留了一个 `export DB_HOST=...`，直接压过了项目目录的 `.env`。
> 这篇文章梳理我踩过坑后沉淀的 Compose 环境变量优先级全链路，帮你把“变量到底从哪来”彻底说清楚。

---

## 一、一次生产配置覆盖事故复盘

去年做双活迁移时，我们准备把订单服务从旧主库切到新主库。发布单里更新了项目目录的 `.env` 文件，提交、合并、拉取一气呵成，但容器启动后健康检查却报数据库连接超时。

### 1.1 凌晨切库引发的标签错乱

我登录跳板机复现时，先执行了 `cat .env`，里面清清楚楚写着 `DB_HOST=10.20.8.42`，新主库地址无误。但紧接着运行 `docker compose up -d`，新起容器的日志里打印出的连接地址却是旧的 `10.20.8.19`。

更诡异的是，同一份代码在测试机上完全正常。直到我随手敲了一句 `printenv | grep DB_`，答案才浮出水面：跳板机全局 `/etc/profile.d` 里存在历史遗留的 `export DB_HOST=10.20.8.19`，而它恰好被带进了本次发布会话。

```bash
# 复现现场：宿主机 shell 已导出旧地址
export DB_HOST=10.20.8.19
cat .env
# 输出: DB_HOST=10.20.8.42

# docker compose 插值后查看最终合并结果
docker compose config | grep -A2 DB_HOST
# 输出: DB_HOST: 10.20.8.19  <-- 宿主机 export 覆盖了 .env
```

### 1.2 四层变量链路的交叉验证

当晚我们还顺手翻出了另外两处隐患：开发同学在 `compose.yaml` 里写了 `env_file: .env`，以为这就是插值来源；还有一套脚本把环境变量直接写死在 `environment:` 块中，导致运维改 `.env` 毫无效果。

这些问题根子上不是工具设计得绕，而是官方文档把“解析编排文件时的插值”和“创建容器时的注入”混在了一起讲。只要把这两条路径拆开看，优先级立刻清晰。

---

## 二、Compose 变量插值优先级全景

在 Docker Compose V2 中，变量存在两个完全独立的生命周期：一个是 `compose.yaml` 编译为最终配置时的**插值替换阶段**，另一个是容器真正启动后进程拿到的**运行时环境阶段**。绝大多数配置事故，都是因为把这两个阶段混为一谈。

### 2.1 插值阶段与运行阶段分离

当你在 `compose.yaml` 中写了 `${DB_PORT:-5432}`，Compose CLI 会在本地把这段文本替换成实际值，然后再把结果提交给 Docker Engine。此时根本不会触碰容器内部。

相反，如果你在 `services.app.env_file` 中声明了某个文件，那是等容器 specs 生成之后，由 Compose 拼装进容器的 `Env` 列表交给运行时。这里的键名本身只要不写成 `${...}`，就不会进入插值流程。

```mermaid
flowchart TD
    A["执行 docker compose up"] --> B{"compose.yaml 是否含 ${VAR}"}
    B -- "是" --> C["进入插值阶段"]
    C --> D["读取 shell 环境变量 export"]
    D -- "命中" --> E["采用 shell 值"]
    D -- "未命中" --> F["读取 --env-file 或项目 .env"]
    F -- "命中" --> G["采用 .env 值"]
    F -- "未命中" --> H["使用 ${VAR:-default} 默认值"]
    E --> I["生成最终 compose 配置"]
    G --> I
    H --> I
    B -- "否" --> I
    I --> J["容器运行时注入阶段"]
    J --> K["按 env_file 顺序注入"]
    K --> L["environment 显式键值覆盖"]
    L --> M["容器内 PID 1 进程读取"]
```

### 2.2 变量解析顺序总览表

把两条链路放在一起，就能得到一张不含糊的优先级全景表。我在团队规范里直接把这张表贴进 Wiki，新人第一天就能避开 80% 的覆盖坑。

| 变量来源 | 生效阶段 | 优先级（高→低） | 是否支持 `${}` 插值 | 典型误用场景 |
| --- | --- | --- | --- | --- |
| CLI 参数 `-e` 或 `--env` | 插值阶段 | 最高（覆盖文件） | 否（直接透传） | 临时调试忘记清理 |
| Shell 导出 `export VAR=...` | 插值阶段 | 1 | 否 | 跳板机全局 profile 污染 |
| 命令行 `--env-file` 指定文件 | 插值阶段 | 2 | 否 | 与项目 `.env` 并存时误判 |
| 项目目录 `.env` 文件 | 插值阶段 | 3 | 否 | 误以为会自动注入容器 |
| `compose.yaml` 内 `${VAR:-default}` | 插值阶段 | 4（兜底） | 是 | 空字符串 `""` 不触发默认值 |
| `env_file` 指定的文件 | 运行时阶段 | 注入基线 | 仅文件内支持 `$` 展开规则 | 把插值和注入混为一谈 |
| `environment` 内显式键值 | 运行时阶段 | 覆盖 `env_file` | 值可写 `${...}` 引用插值 | 写死环境导致无法通过 `.env` 改 |

注意这里最容易混淆的一点：项目目录下的 `.env` **只负责插值，绝不会自动注入容器**。如果想让容器进程拿到 `.env` 里的 `DB_HOST`，必须在 `compose.yaml` 里通过 `env_file: .env` 或 `environment: DB_HOST: ${DB_HOST}` 显式传递。

---

## 三、shell 导出变量为何最霸道

很多工程师觉得 `.env` 放在项目根目录，就应该像配置文件一样拥有最高控制权。但在 Compose 的世界里，环境变量继承自 Unix 进程设计的老传统：显式外部环境永远压过磁盘文件。

### 3.1 宿主机导出变量的隐蔽劫持

我在发布机上执行 `docker compose` 时，这个子进程会完整继承当前 shell 的环境变量。只要有人曾经在当前会话 `export` 过同名变量，哪怕只是早先切过一次测试库，后续所有 `compose.yaml` 里的 `${DB_HOST}` 都会被静默劫持。

更隐蔽的是，这种情况经常在 CI 或 SSH 跳板机上长期潜伏。因为每次登录都会加载 `/etc/environment` 或 `~/.bashrc`，如果里面残留了一条 `export ENV=prod` 或 `export REDIS_URL=...`，所有没有加保护的最新发布都会悄悄指向错误资源。

```text
# 典型事故链路：同机多项目串扰
[宿主机 /etc/profile.d/legacy.sh]
  export DB_HOST=10.20.8.19
            │
            ▼ (被所有子进程继承)
[docker compose 插值阶段]
  compose.yaml: DB_HOST: ${DB_HOST:-10.20.8.42}
  读取顺序: shell 命中 -> 10.20.8.19  (项目 .env 被无视)
            │
            ▼
[容器内进程]
  实际连接: 10.20.8.19 (旧库) -> 迁移失败
```

### 3.2 隔离 shell 环境实操

既然根源是进程环境继承，最干脆的止血方式就是在脚本入口做环境隔离，或者用 `env -u` 主动剔除高风险变量。我现在的发布脚本开头都会加上三步检查。

```bash
# 1. 一键清理当前会话中可能残留的业务环境变量
unset DB_HOST DB_PORT REDIS_HOST KAFKA_BROKERS ENV

# 2. 更彻底：用 env -i 启动干净子环境，仅保留 PATH/HOME/SSH_AUTH_SOCK
env -i PATH="$PATH" HOME="$HOME" \
  docker compose -f compose.yaml -f compose.prod.yaml config >/dev/null

# 3. 在 Makefile 或发布脚本中显式打印冲突变量
python -c "import os; print([k for k in ['DB_HOST','DB_PORT','ENV'] if k in os.environ])"
```

如果团队里有人在 Windows 跳板机用 PowerShell 发布，还有一个常被忽略的细节：Linux 里的 `export DB_HOST=...` 在 PowerShell 中对应 `$env:DB_HOST = "..."`，而清理时需要用 `Remove-Item Env:DB_HOST` 或 `env -u` 风格的 `$env:DB_HOST = $null`。

我曾经遇到过一次跨系统切换导致的幽灵变量：运维同学在 PowerShell 会话里设过测试库地址，换了 Git Bash 窗口后虽然看似另开了终端，但父进程环境依然把旧值继承了下来。因此不管在什么外壳里运行，发布前打印冲突变量清单都是最便宜的保险。

如果在 CI 流水线里必须通过系统环境注入密钥（如 KMS 临时凭证），建议用独立命名空间前缀（例如 `APP_PROD_DB_HOST`），并在 `compose.yaml` 里显式映射为 `${APP_PROD_DB_HOST:-}`，避免与机器全局变量重名。另外，CI 里的全局环境变量往往挂在项目级 Runner 配置中，改 `.env` 时一定要同步检查流水线变量面板。

---

## 四、注入文件与插值文件本质差异

名字看起来几乎一样，作用域却完全不同，这是 Compose 初学者和生产老手都容易翻车的地方。我在多个项目里强制要求团队把这两个文件拆开命名，从文件名层面就消除歧义。

### 4.1 目录点env仅用于插值

Compose 默认从项目目录（即 `compose.yaml` 所在目录，或者 compose 项目上下文目录）自动加载 `.env`。它只做一件事：在解析 YAML 时给 `${VAR}` 提供兜底值。

如果 `compose.yaml` 里根本没写 `${VAR}`，哪怕 `.env` 里塞了 50 行配置，容器内部也完全看不见它们。另一个坑是变量展开时机：`.env` 中写 `URL=http://${HOST}:8080` 可以在插值前先做有限单行引用，但跨多行引用或复杂命令替换容易报错。

此外，在 `.env` 中写密码或连接串时，如果值里包含 `#`、空格或 `$`，不加引号会被解析器当成行内注释或触发二次展开。我以前就见过数据库密码 `prod#2026` 没加引号，被截断成 `prod`，容器启动后不断报认证失败。

### 4.2 注入文件真正进容器

`services.<name>.env_file` 的职责是把键值对打包进容器进程环境。从 Compose Spec 规范来看，它支持单个路径或路径列表，而且多个 `env_file` 的加载顺序遵循“后加载覆盖先加载”。

较新的 Compose V2 还支持对象写法 `path` 与 `required` 开关，可以把可选环境文件标成 `required: false`，让本地开发机没有敏感文件时也能平滑启动，而生产环境则强制要求文件存在。

另外，`environment` 块中的显式键值永远高于 `env_file`，即使 `environment` 里的值只是一个空串 `FOO: ""`，也会把 `env_file` 里已有的 `FOO` 强行清空。

| 对比维度 | `.env`（项目目录） | `env_file`（服务项下） | `environment`（服务项下） |
| --- | --- | --- | --- |
| 作用阶段 | 仅插值阶段 | 仅容器运行时 | 仅容器运行时（值可插值） |
| 是否自动加载 | 是（默认项目目录） | 否（需显式声明） | 是（随 YAML 定义） |
| 能否覆盖 `compose.yaml` 中 `${VAR}` | 能（被 shell 压过） | 不能，插值在前 | 不能，插值在前 |
| 多文件叠加顺序 | 仅单个 `.env` 或 `--env-file` | 后写的文件覆盖先写的文件 | 覆盖所有 `env_file` |
| 团队推荐文件名 | `.env`（非敏感默认值） | `configs/app.env` | 仅放结构常量或引用 `${}` |

---

## 五、编排文件内默认值与环境展开

为了让 `compose.yaml` 在不同环境间复用，我们大量使用 `${VAR:-default}` 语法。这套展开规则源自 POSIX shell，细节很多，写错一个冒号或问号就会导致空值漏进生产。

### 5.1 冒号减号与减号语法差异

最常见的困惑是 `${VAR:-default}` 和 `${VAR-default}` 的区别。前者在变量未定义**或者为空字符串**时都会回退默认值；后者只在未定义时回退，如果变量被设置成了空串，结果就是空串。

这意味着如果有人不小心在 `.env` 里写了 `DB_PORT=`，用 `${DB_PORT-5432}` 拿到的就是空串，导致服务启动端口绑定失败；而用 `${DB_PORT:-5432}` 还能兜底救回来。

```yaml
# compose.yaml 中常见的变量展开写法
services:
  api:
    image: registry.local/api:${APP_TAG:?APP_TAG must be set}
    ports:
      - "${API_PORT:-8080}:8080"
    environment:
      DB_HOST: ${DB_HOST:-mysql}
      DB_PORT: ${DB_PORT:-3306}
      LOG_LEVEL: ${LOG_LEVEL:-info}
      # 仅未定义时使用默认值，空串不兜底（高风险，少用）
      FEATURE_FLAG: ${FEATURE_FLAG-false}
      # 生产必填校验：空值或未设置直接报错终止
      JWT_SECRET: ${JWT_SECRET:?JWT_SECRET is required}
```

### 5.2 嵌套默认值与空串陷阱

有时我们会在默认值里再嵌套一次引用，例如 `${DB_ALIAS:-${DB_HOST:-127.0.0.1}}`。Compose 支持这种嵌套语法，但可读性直线下降，且一旦两个变量名相似，排错时要花双倍时间。

我现在的原则是：`compose.yaml` 最多只做一层嵌套。更复杂的派生逻辑不放进 YAML，而是外置到初始化脚本或 `.env` 模板生成器里，再用 CI 做静态校验。

| 表达式 | 变量未定义 | 变量为空串 `""` | 变量有值 `abc` | 推荐使用场景 |
| --- | --- | --- | --- | --- |
| `${VAR:-def}` | 输出 `def` | 输出 `def` | 输出 `abc` | 日常端口、日志级别等兜底 |
| `${VAR-def}` | 输出 `def` | 输出空串 | 输出 `abc` | 极少数需区分空值的开关 |
| `${VAR:?msg}` | 报错退出并打印 `msg` | 报错退出并打印 `msg` | 输出 `abc` | 密钥、镜像标签等强校验项 |
| `${VAR?msg}` | 报错退出 | 放行空串 | 输出 `abc` | 几乎不建议使用，易放空串 |

---

## 六、多环境覆盖文件与组合顺序

真实项目至少分开发、预发、生产三套环境。我们曾经把所有环境写在一个巨大的 `compose.yaml` 里，后来改用“基础文件 + 环境覆盖文件”的组合方式，但合并规则里也有几个反直觉的边界。

### 6.1 多 compose 文件合并规则

调用 `docker compose -f compose.yaml -f compose.prod.yaml up -d` 时，后面的文件按从左到右的顺序合并覆盖前面的同名服务字段。注意给人误导的是命令行参数顺序本身不等于环境变量优先级，而文件内 `env_file` 的顺序则是后覆盖前。

在脚本封装层，我习惯用一个统一的 `ENV_SUFFIX` 变量拼文件名，并把 `compose.override.yaml` 的自动隐式加载显式关掉（通过 `--no-override` 或改名），避免开发机本地残留的 override 文件被带进 CI 产物。

```yaml
# compose.yaml（基础定义）
services:
  worker:
    image: registry.local/worker:${APP_TAG:-dev}
    env_file:
      - configs/common.env
    environment:
      TZ: Asia/Shanghai

# compose.prod.yaml（生产覆盖）
services:
  worker:
    image: registry.local/worker:${APP_TAG:?required}
    env_file:
      - configs/common.env
      - configs/prod.env
    environment:
      TZ: Asia/Shanghai
      LOG_LEVEL: ${LOG_LEVEL:-warn}
```

### 6.2 列表与映射的覆盖边界

覆盖文件合并时有两条规则最容易踩坑：对于映射类型（如 `environment` 字典形式），子文件按 key 合并；对于列表类型（如 `env_file` 列表或 `ports` 列表），不同版本 Compose 对 ports 做过合并优化，但 `env_file` 依然按列表拼接。

如果你在基础文件里写了 `env_file: [common.env]`，生产文件直接写 `env_file: [prod.env]`，结果可能是**两个文件都会加载**，而不是用 `prod.env` 替换掉 `common.env`。要想明确控制，建议只在基础文件放公共项，或在生产文件里用重写而非追加的思路。

还有一点容易忽略：覆盖文件之间的相对路径是相对于各自的文件位置解析，而不是统一相对于工作目录。如果把 `compose.prod.yaml` 放在 `deploy/prod/` 子目录里，里面的 `env_file: ./prod.env` 指向的其实是子目录下的文件，而非项目根目录。

| 字段类型 | 基础文件 | 覆盖文件 | 最终合并结果 | 注意事项 |
| --- | --- | --- | --- | --- |
| 标量（`image`） | `app:dev` | `app:v1.8.2` | `app:v1.8.2` | 后者直接覆盖前者 |
| 映射（`environment`） | `LOG_LEVEL: info` | `LOG_LEVEL: warn` | `LOG_LEVEL: warn` | 未出现的键保留基础值 |
| 列表（`env_file`） | `common.env` | `prod.env` | `[common.env, prod.env]` | 后加载覆盖前加载同名键 |
| 列表（`ports`） | `8080:8080` | `8081:8080` | 可能存在多映射，需核对 | 上线前必须跑 `config` 检查 |
| 嵌套映射（`deploy.resources`） | 定义基本值 | 仅覆盖 `limits.memory` | 保留其余子键 | 不能想当然当成整块替换 |

---

## 七、六个高频坑与生产排查实操

把过去两年的值班记录翻出来归类，Compose 环境变量相关的问题其实高度集中在六个模式上。记住它们的表现特征，十分钟内基本都能定位。

### 7.1 六个高频坑对照表

下面这张表是我贴在团队值班文档首页的速查表，每条都配了现场判断信号。

| 高频坑 | 典型现象 | 根因定位 | 有效修正手段 |
| --- | --- | --- | --- |
| 宿主机 `export` 劫持插值 | 改了 `.env` 容器仍连旧地址 | `printenv` 发现同名变量 | 发布前 `unset` 或用 `env -i` 隔离 |
| 误以为 `.env` 自动进容器 | `os.getenv("API_KEY")` 返回 None | 未配置 `env_file` 或 `environment` | 显式声明 `env_file` 或在环境块引用 |
| `.env` 中的 `#` 与引号误解 | 密码被截断或包含多余引号 | 未加引号导致 `#` 被当注释 | 特殊字符用双引号包裹并做转义 |
| 覆盖文件 `env_file` 累加 | 预发配置混进了开发开关 | 列表拼接而非替换 | 拆分基础与覆盖文件，用 `config` 核对 |
| `${VAR-def}` 放过空串 | 端口或超时变成空值启动失败 | `.env` 写了 `VAR=` 空定义 | 全部改用 `${VAR:-def}` |
| 容器内 `$VAR` 二次展开 | Shell 脚本里变量为空或字面量 | Dockerfile 用了 `ENV` 硬编码覆盖 | 入口脚本校验必填项并打印脱敏摘要 |

### 7.2 一行命令打印最终配置

排查环境变量问题时，最忌讳靠猜。我强制要求所有发布脚本在 `up -d` 前先执行一次 `docker compose config`，它会把所有插值、覆盖文件合并、环境变量注入全部渲染成一份确定性的 YAML。

```bash
# 1. 渲染最终生效配置（强烈建议先保存为审阅文件）
docker compose -f compose.yaml -f compose.prod.yaml config > /tmp/rendered.yaml

# 2. 仅查看某服务最终环境变量（注意脱敏再贴群）
docker compose -f compose.yaml -f compose.prod.yaml config --format json \
  | python -c "import sys,json; d=json.load(sys.stdin); print(json.dumps(d['services']['api'].get('environment'), indent=2))"

# 3. 容器已经启动后，交叉验证进程真实环境
docker inspect --format '{{json .Config.Env}}' $(docker compose ps -q api) | python -m json.tool

# 4. 核对容器内 PID 1 实际读取（防止入口脚本内再次 cover）
docker exec $(docker compose ps -q api) sh -c 'tr "\0" "\n" < /proc/1/environ' | grep DB_
```

有一次线上排查就是因为少了第 4 步，我们在 `docker inspect` 里看到的值是对的，但容器 `ENTRYPOINT` 脚本自己定义了一个默认值并把参数覆盖了，最后打开 `/proc/1/environ` 才抓到现行。

---

## 八、上线前检查清单与回滚方案

在灰度发布期间，最怕的不是配置报错，而是“配置静默漂移”——容器正常启动，却悄悄连着错误实例。所以在切流前，我会把自动校验和人工复核做成双保险。

### 8.1 上线前检查清单

下面这份清单已经固化进我们的发布流水线，任意一项不通过都会直接阻断上线。

| 检查项 | 验证方式 | 通过标准 | 失败处理 |
| --- | --- | --- | --- |
| 宿主机无冲突变量 | `env \| grep -E '^(DB_|REDIS_|ENV=)'` | 输出为空或仅含预期项 | `unset` 清空再执行 |
| 必填密钥使用 `:?` 断言 | 检查 `compose.yaml` 中密钥引用 | 未设置时 `config` 直接非零退出 | 补充引用与 CI 校验 |
| 渲染配置无明文异常 | 审阅 `docker compose config` | 主机、端口、镜像标签全对 | 中止发布并回退文件 |
| 容器注入与渲染一致 | 对比 `inspect` 与 `/proc/1/environ` | 关键键完全一致无二次覆盖 | 修复 Dockerfile/入口脚本 |
| 镜像与配置版本绑定 | 检查 `APP_TAG` 和 git commit | 与发布单完全一致 | 重新打标签发布 |
| 回滚配置包已就绪 | 确认上一版本 `.env` 与 compose 已归档 | 5 分钟内可执行回滚 | 补齐备份再继续 |

### 8.2 变更审计与快速回滚

最后，我要求每次发布都保存三样东西：渲染后的 `compose.config.yaml`、使用的 `.env` 文件（密钥做掩码后进审计库）、以及 `docker compose ps` 的镜像 digest 快照。

每次发版生成的渲染快照保留最近 30 个版本，审计日志里记录发布人、触发流水线和关键环境变量的哈希摘要。一旦出现配置漂移，直接对比相邻两次快照的 diff 就能定位到是哪一行被覆盖。

```python
# CI 防呆校验：阻断未预期环境变量漂移
import json, subprocess, sys

SENSITIVE = ("DB_", "REDIS_", "JWT_", "SECRET")
EXPECTED = {"APP_ENV": "prod", "LOG_LEVEL": "warn"}
out = subprocess.check_output(
    ["docker", "compose", "-f", "compose.yaml", "-f", "compose.prod.yaml",
     "config", "--format", "json"], text=True, encoding="utf-8"
)
api_env = json.loads(out)["services"]["api"].get("environment") or {}
bad = []
for k, v in api_env.items():
    if v is None:
        bad.append(f"missing value: {k}")
    elif k.startswith(SENSITIVE) and v in ("", "changeme"):
        bad.append(f"weak secret: {k}")
    elif k in EXPECTED and v != EXPECTED[k]:
        bad.append(f"{k}={v!r} != {EXPECTED[k]!r}")
if bad:
    print("\n".join(bad)); sys.exit(1)
print("env check passed:", sorted(api_env))
```

一旦生产出现异常，不要现场临时修 `compose.yaml`，而是走两分钟标准化回滚：切回上一份已归档的 `compose.bundle` 目录，在 `env -i` 干净环境下重新 `up -d --no-deps` 目标服务，确认健康检查恢复后再慢慢复盘。

回滚完成后还要同步检查出口连接数和数据库活跃会话，确认旧实例已经摘除、新实例没有继续持有旧连接池。很多切库事故看似只改了一个变量，但服务端连接池里残留的长连接会让新旧流量混跑半小时以上，因此务必配合服务侧主动重连开关一起校验。

这套组合拳落地半年后，我们环境变量引发的线上事故从过去每季度两三次降到了零，发布平均耗时只增加了不到 12 秒。只要牢记“插值与注入分离、shell 永远压过 `.env`、一切以 `config` 渲染结果为准”，Compose 环境变量就不再是黑盒。
