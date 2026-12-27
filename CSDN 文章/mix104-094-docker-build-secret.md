# Docker 镜像层密钥泄露防御实战：BuildKit Secret 挂载与扫描

> 去年秋季一次内部安全例行扫检，扫出来某 Python 微服务的镜像历史里明文躺着私有 PyPI 仓库 Token，而且已经被同步到三个环境的 Harbor 项目中。
> 罪魁祸首不是有人误提交代码，而是一句看起来无害的 `ARG PIP_TOKEN` 加上 `pip install` 后的“清理命令”。
> 那次事件我们花了一整晚轮转 18 个服务的凭据、重打基础镜像并清理垃圾层，之后才下决心把 BuildKit Secret 与镜像扫描做成硬门禁。

## 一、一次仓库镜像泄露的紧急复盘

很多工程师都有一个误区：只要不在 Dockerfile 里写 `ENV PASSWORD=xxx`，而是在构建阶段传 `ARG` 或临时写入文件，最后再 `rm -f` 删掉，镜像就是干净的。

其实只要你跑一次 `docker history --no-trunc` 或者把镜像 tar 包解开，真相往往让人后背发凉。

### 1.1 构建参数为何会写进历史

那次出事的服务原本是这样写的：CI 在构建命令里传 `--build-arg PIP_INDEX_URL=https://deploy:token@pypi.internal/simple`。

研发同学以为 `ARG` 只在构建期有效，容器跑起来后 `env` 命令里确实看不到这个变量。

但他忽略了 OCI 镜像规范：每一条 `RUN` 指令的构建参数环境与命令摘要，都会作为 `history` 元数据明文写入镜像的 `config.json`。

任何拿到镜像拉取权限的人，不需要进容器、甚至不需要解开压缩层，一行 `docker inspect` 就能把私钥看得一清二楚。

### 1.2 多阶段构建也会遗留暗层

另一个常见的伪安全动作，是在单阶段 `RUN` 末尾加上 `rm -f ~/.npmrc`，或者误以为用了 `AS builder` 就绝对不会泄露。

如果只是多阶段构建中不小心把带有 `.env` 或缓存目录的整个 `/app` 目录 `COPY --from=builder` 拷贝过来，密钥一样会跟着进入最终镜像。

更隐蔽的是，哪怕最终镜像真的没有那一层，如果你把中间阶段镜像（或者 BuildKit 远程缓存）推到了共享仓库，泄露面依然完全敞开。

那次复盘给了我们一个铁律：**凡是曾经落进可写镜像层或 `config.json` 历史里的凭据，一律视为已经泄露**。

## 二、镜像分层与密钥残留链路剖析

要彻底治本，得先看懂 Docker 镜像是怎么叠起来的，以及 BuildKit 为什么能做到“构建期可用、层里零残留”。

### 2.1 白障文件无法抹除底层数据

Docker 使用联合文件系统（OverlayFS），镜像本质上是若干个只读压缩层（layer tarball）的有序叠加。

你在第 3 层执行 `COPY .npmrc /root/.npmrc`，这个文件就被永久固化在了第 3 层的 tar 包里。

即便你在第 4 层执行 `rm -f /root/.npmrc`，OverlayFS 也只是在第 4 层生成一个名为 `.wh..npmrc` 的白障（whiteout）标记文件，运行时把它隐藏起来。

只要有人把镜像 `docker save` 成归档文件，解开第 3 层的 `layer.tar`，被“删除”的密钥原封不动地躺在那里。

### 2.2 环境变量与缓存的泄露面

除了显式拷贝文件，还有三个容易被忽视的残留通道：

第一是 `ENV` 与 `ARG`，前者同时进运行时环境与配置 JSON，后者必进构建历史甚至 SLSA 溯源证明（provenance）。

第二是包管理器的默认日志或缓存，例如 `pip` 或 `yarn` 在报错输出、调试日志或 `~/.cache` 中顺带回显了带鉴权头的完整 URL。

第三是 `RUN --mount=type=cache`，如果某一步错误地把包含 token 的配置文件写进了缓存目录，后续其他任务的构建都能读到它。

```mermaid
flowchart LR
    subgraph Bad["传统传参（存在泄露）"]
        A1["ARG / ENV 传 Token"] --> A2["写入 config.json 历史"]
        B1["COPY .npmrc + rm"] --> B2["第 3 层 tar 永久保留"]
        A2 --> A3["镜像仓库拉取即可还原"]
        B2 --> A3
    end
    subgraph Good["BuildKit Secret（零残留）"]
        C1["--secret id=npmrc,src=..."] --> C2["挂载到 tmpfs 临时内存"]
        C2 --> C3["RUN 命令执行期只读可见"]
        C3 --> C4["指令结束立即卸载，不入层与历史"]
    end
```

把五种常见凭证传递方式横向摆开对比，安全边界一目了然。

| 传递方式 | 残留于镜像层 | 残留于 history/config | 支持多阶段隔离 | 泄露风险等级 | 生产建议 |
| --- | --- | --- | --- | --- | --- |
| `ENV` 硬编码 | 是（元数据） | 是 | 否（带入运行期） | 极高 | 严禁使用 |
| `ARG` 构建参数 | 否（但影响缓存键） | 是（明文记录） | 弱 | 高 | 严禁传密钥 |
| `COPY` 后 `rm` 删除 | 是（底层 tarball） | 部分 | 仅靠白障隐藏 | 极高 | 严禁使用 |
| BuildKit `type=secret` | 否（tmpfs 挂载） | 否（仅存 id） | 是（按 RUN 作用域） | 极低 | 首选标准方案 |
| BuildKit `type=ssh` | 否（转发 socket） | 否 | 是（私钥不离宿主机） | 极低 | 私有 Git/Go 首选 |

这张表现在是我们内部 Code Review 的硬标准：看到 Dockerfile 里往 `ARG` 或 `ENV` 塞带 `TOKEN`、`SECRET`、`KEY`、`PASS` 的字样，直接打回。

## 三、Secret 挂载的核心语法实战

BuildKit 的 `--mount=type=secret` 本质上是把宿主机上的文件或环境变量，在单条 `RUN` 指令执行期间以内存文件系统（`tmpfs`）只读挂载进构建容器。

这条 `RUN` 一结束，挂载点立刻卸载，既不产生文件层变更，也不会把具体内容写进镜像配置和构建缓存哈希。

### 3.1 文件挂载与环境变量注入

编写前，记得在 Dockerfile 第一行声明 `# syntax=docker/dockerfile:1.7`（或更高稳定版本），确保语法解析器支持完整的挂载属性。

下面是我现在常用的 Python 与 Node 混合构建示例，同时演示了文件型 Secret 与单值环境变量型 Secret 的写法。

```dockerfile
# syntax=docker/dockerfile:1.7
FROM python:3.12-slim AS builder

WORKDIR /app
COPY requirements.txt .

# 方式一：挂载配置文件，仅本条 RUN 可见
# 方式二：通过 env 读取临时 Token，不落盘
RUN --mount=type=secret,id=pip_conf,target=/etc/pip.conf,required=true \
    --mount=type=secret,id=extra_token,required=true \
    --mount=type=cache,target=/root/.cache/pip \
    export EXTRA_IDX_TOKEN="$(cat /run/secrets/extra_token)" && \
    pip install --no-compile -r requirements.txt

FROM python:3.12-slim
COPY --from=builder /usr/local/lib/python3.12 /usr/local/lib/python3.12
COPY app/ /app/
WORKDIR /app
CMD ["python", "main.py"]
```

有三个细节值得特意提醒。

第一，强烈建议加上 `required=true`。如果不加，当你忘了传 `--secret` 时 Docker 会静默跳过挂载，等到包管理器报 401 才浪费半天排障。

第二，不要写成 `cat /run/secrets/extra_token > /app/.token` 或者 `export TOKEN=...` 跨命令持久化，必须把敏感操作严格收敛在当前这一条 `RUN` 里。

第三，配套构建命令尽量使用 `env=` 传入单值凭据，避免把密码直接敲进 Shell 历史记录或 CI 日志里。

```bash
# 启用 BuildKit（Docker 23+ 默认开启，旧版需显式声明）
export DOCKER_BUILDKIT=1
export EXTRA_IDX_TOKEN="${CI_PYPI_TOKEN}"

docker build \
  --secret id=pip_conf,src="$HOME/.config/pip/pip.conf" \
  --secret id=extra_token,env=EXTRA_IDX_TOKEN \
  -t registry.internal/orders/api:2026.12 \
  .
```

这里还要留意一个细节：如果在 Dockerfile 里做了 `set -x` 调试，Shell 会把展开后的 `$(cat /run/secrets/extra_token)` 直接打印到 CI 标准输出里。

所以所有挂载了 Secret 的 `RUN` 语句，严禁开启 `set -x`，也不要随意把鉴权头拼接到会触发回显的报错消息里。

### 3.2 非 Root 用户权限映射

我在把一个老项目改造成非 root 构建时踩过一次小坑：Dockerfile 里先切换了 `USER appuser`（UID 1001），后面挂载 Secret 后一直报 `Permission denied`。

原因很直白：BuildKit 默认挂载到 `/run/secrets/<id>` 的文件属主是 `uid=0, gid=0`，默认权限 `mode=0400`，普通用户当然读不了。

解决方法是在挂载参数里显式加上 `uid=1001,gid=1001,mode=0400`，既让构建用户能读到，又保持最小权限原则。

千万不要图省事去写 `mode=0444`，在多租户共享构建机上放宽读取权限等于给自己挖坑。

## 四、SSH 转发与私有依赖认证实战

除了包仓库 Token，另一大高频痛点是构建期拉取私有 Git 仓库或 Go 私有模块（`go mod download`）。

过去最粗暴的写法是把 CI 机器人私钥 `COPY` 进镜像，结果私钥泄露比 Token 严重得多，影响面往往横跨几十个仓库。

### 4.1 杜绝私钥落盘的转发机制

BuildKit 提供了原生 `--mount=type=ssh`，它把宿主机的 `SSH_AUTH_SOCK` 代理套接字临时透传进构建容器。

构建过程里的 `git clone` 或 `go mod` 只是通过套接字请求宿主机完成签名握手，**私钥本体从头到尾没有进入过容器哪怕一字节**。

```dockerfile
# syntax=docker/dockerfile:1.7
FROM golang:1.23-alpine AS builder

RUN apk add --no-cache git openssh-client
# 提前固定私有 Git 主机公钥，防止中间人攻击与交互提示
RUN mkdir -p -m 0700 ~/.ssh && \
    ssh-keyscan gitlab.internal >> ~/.ssh/known_hosts

ENV GOPRIVATE=gitlab.internal/*
WORKDIR /src
COPY go.mod go.sum ./

RUN --mount=type=ssh,id=default,required=true \
    git config --global url."git@gitlab.internal:".insteadOf "https://gitlab.internal/" && \
    go mod download
```

构建时加上 `--ssh default="$SSH_AUTH_SOCK"` 即可；如果是 macOS 或多组私钥场景，也可以指定具体私钥路径，比如 `--ssh default=/path/to/id_ed25519`（前提是无密码短语或已加载到 `ssh-agent`）。

记得顺手把 `ssh-keyscan` 固定主机指纹写进上一步，避免 `StrictHostKeyChecking` 弹交互导致 CI 卡死。

### 4.2 Compose 本地协同配置

线上流水线规范了，本地开发如果还是满屏报错，大家很快就会忍不住偷偷改回明文 `ARG`。

所以我在项目根目录的 `docker-compose.yml` 里同步配好了顶层 `secrets` 与 `build.secrets`，开发者只需把本机凭证放到约定路径即可一键构建。

```yaml
services:
  orders-api:
    build:
      context: .
      dockerfile: Dockerfile
      secrets:
        - pip_conf
        - npmrc
      ssh:
        - default
    image: orders-api:dev

secrets:
  pip_conf:
    file: ${HOME}/.config/pip/pip.conf
  npmrc:
    file: ${HOME}/.npmrc
```

为了帮你快速核对各个挂载参数的组合效果，我把常用字段和取舍要点整理成了下面这张表。

| 参数项 | 适用挂载类型 | 默认值 | 生产推荐设置 | 作用与踩坑提示 |
| --- | --- | --- | --- | --- |
| `id` | secret / ssh | `default` | 语义化命名（如 `pip_conf`） | 与 CLI `--secret id=...` 精确对应 |
| `target` | secret | `/run/secrets/<id>` | 按工具约定指定路径 | 如 `/etc/pip.conf` 或 `/root/.npmrc` |
| `required` | secret / ssh | `false` | `true` | 缺失凭证立即失败，避免静默 401 |
| `mode` | secret | `0400` | `0400` | 最小只读权限，禁止随意改 `0444` |
| `uid` / `gid` | secret / ssh | `0` / `0` | 匹配当前 `USER` | 非 root 构建必配，否则报权限拒绝 |
| `env`（CLI） | secret | 无 | 单值 Token 首选 | 仅传入变量名，不暴露值到命令行 |

这套配置落地后，开发机与 CI 服务器用的是**同一份 Dockerfile**，彻底告别了“本地写死一套、上线再改一套”的割裂状态。

## 五、CI 流水线集成与缓存隔离配置

单机跑通 BuildKit 只是及格线，真正的风险高发区往往在共享 CI Runner、远程构建缓存和自动生成的溯源证明里。

### 5.1 临时文件创建与构建后销毁

在 GitHub Actions 里，强烈建议直接使用官方维护的 `docker/build-push-action@v6`，它底层原生对接 Buildx 并正确封装了 Secret 传递。

尽量不要自己拼一段 `echo "$TOKEN" > secret.txt && docker build ...`，万一脚本中途报错退出，工作区残余文件可能会被后续步骤或 artifact 打包上传。

```yaml
name: build-and-push
on:
  push:
    branches: [main]

jobs:
  docker:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: registry.internal
          username: ${{ vars.REG_USER }}
          password: ${{ secrets.REG_PASS }}
      - uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: registry.internal/orders/api:${{ github.sha }}
          secrets: |
            "extra_token=${{ secrets.PYPI_TOKEN }}"
            "pip_conf=${{ secrets.PIP_CONF_CONTENT }}"
```

使用 `build-push-action` 时，`secrets` 参数里的内容会通过安全内存管道直接送进 BuildKit daemon，不会在 GitHub Runner 日志中回显，也不会在构建上下文目录里创建任何临时文件。

如果公司用的是内网 GitLab CI 或 Jenkins，不能复用该 Action，则务必把临时凭证文件写到 `/dev/shm`（内存盘）并用 Bash `trap 'rm -f "$TMP_SEC"' EXIT` 兜底清理。

### 5.2 溯源证明与缓存层隔离

这里要提一个非常隐蔽的新坑：BuildKit 从 v0.11 开始默认启用了 SLSA provenance 溯源证明附件。

如果你哪怕不小心把某个含密参数塞进了 `build-args`，BuildKit 会把所有 build-args 序列化进 provenance attestations 并作为独立 manifest 一起推到仓库。

**换句话说，即便镜像本身没有残留，溯源 JSON 里也会躺着一份明文快照。**

另外一个细节是构建缓存（`cache-from` / `cache-to`）：切记不要把含有私有依赖配置或私钥派生文件的目录挂进 `type=cache`。

我们自己的做法是把 `pip` 和 `go` 的纯下载缓存挂为 `type=cache`，但认证配置文件一律只走 `type=secret`，确保两者物理边界彻底分开。

## 六、镜像层密钥扫描与门禁阻断实战

制度靠自觉迟早破防，真正让我睡安稳觉的，是在 CI 推送前加上的那道自动化镜像层密钥扫描门禁。

### 6.1 扫描已删除的历史镜像层

很多人只扫代码仓库里的 Gitleaks，却忘了扫最终构建出来的容器镜像。

其实镜像扫描必须覆盖三个平面：**最终运行文件系统、每一层历史的 layer.tar 压缩包，以及 `config.json` 元数据**。

下面这段 CI 命令组合了我最常跑的两道检查：先用 Trivy 原生扫镜像层和配置，再导出一份归档用 Gitleaks 复检规则覆盖面。

```bash
IMAGE="registry.internal/orders/api:2026.12"

# 1. Trivy 深度扫描镜像内敏感信息（含配置与层）
trivy image --scanners secret \
  --severity HIGH,CRITICAL \
  --exit-code 1 \
  --format json -o /tmp/trivy-secret.json \
  "$IMAGE"

# 2. 导出 tar 解包检查历史层（专抓 COPY 后 rm 的白障残留）
mkdir -p /tmp/img_layers && docker save "$IMAGE" -o /tmp/app.tar
tar -xf /tmp/app.tar -C /tmp/img_layers
gitleaks detect --no-git --source /tmp/img_layers \
  --report-format json --report-path /tmp/gitleaks.json \
  --redact --exit-code 1
```

注意 `--redact` 参数非常关键！不加的话，扫描器自己会把扫出来的真实密钥明文打印在 CI 日志里，造成二次泄露。

另外，我把常见镜像密钥扫描工具的能力差异做了个对比，方便你们按团队现状组合使用。

| 扫描工具 | 覆盖配置/ENV | 覆盖已删除历史层 | 自定义正则能力 | CI 速度（500MB 镜像） | 适用定位 |
| --- | --- | --- | --- | --- | --- |
| Trivy (`--scanners secret`) | 是 | 部分层 | 强（YAML 规则） | 6～12 s | CI 主力综合门禁 |
| Gitleaks (`--no-git`) | 导出后可扫 | 导出解压后全覆盖 | 极强（TOML 规则） | 4～9 s | 深度复检与误报细控 |
| TruffleHog (`docker` 模式) | 是 | 是（逐层拉取） | 强（支持活性验证） | 10～25 s | 存量仓库定期巡检 |
| Dive（人工排查） | 是 | 可视化逐层 diff | 无（纯手工） | 即时 | 排查某层为何暴增 |

扫出命中后，JSON 报告里通常会有类似下面的结构（敏感值已脱敏），能精确定位到是哪一个规则、哪个层路径触发的告警。

```json
{
  "ArtifactName": "registry.internal/orders/api:2026.12",
  "Results": [
    {
      "Target": "etc/pip.conf",
      "Class": "secret",
      "Secrets": [
        {
          "RuleID": "generic-api-key",
          "Severity": "HIGH",
          "Title": "Private Registry Token Detected",
          "Match": "index-url = https://deploy:****@pypi.internal/simple"
        }
      ]
    }
  ]
}
```

### 6.2 误报治理与分级阻断阈值

推门禁最怕“狼来了”：第一周报出 200 条误报（比如测试夹具里的假 JWT、文档里的示例密钥），研发立刻就会吵着把检查关掉。

我们的分级治理策略跑下来效果很稳：

- `CRITICAL` 与已知公司前缀规则（如内部签发的 `ak_`、`pypi_` 前缀密钥）直接 `--exit-code 1` 硬阻断，不允许合入也不允许推仓。
- `MEDIUM` 的通用高熵字符串先走 Warning 输出并通知安全群，积累两周白名单后再决定是否转硬阻断。
- 所有豁免必须写进受 Git 评审的 `.trivyignore` 或 `.gitleaksignore` 文件里，并写明过期日期和原因，严禁在 CI 命令里随手加 `--skip-files`。

## 七、存量泄露应急处置与轮转流程

再严密的预防也不能保证 100% 不碰上历史遗留镜像，提前准备一套照表执行的止血流程，关键时刻能少慌两个小时。

### 7.1 先轮转凭据再清理镜像层

很多人发现镜像泄露的第一反应是赶紧去 Harbor 上把 Tag 删掉，觉得删了就安全了。

这是非常危险的顺序错误：**一旦密钥曾经推上共享仓库，就必须假设它已经被拉取或被镜像同步器缓存了**。

正确的应急顺序永远是：第一时间轮转/吊销旧凭据，再查审计日志评估泄露范围，最后才去重写镜像并清理仓库存储。

| 响应阶段 | 核心动作 | 目标耗时 | 负责角色 |
| --- | --- | --- | --- |
| 1. 止血吊销 | 在 IAM/PyPI/GitLab 立即吊销并轮转旧密钥 | ≤ 15 min | 安全 + 业务负责人 |
| 2. 范围审计 | 查 Harbor/ECR 拉取日志与旧密钥调用日志 | ≤ 45 min | 运维 + 安全 |
| 3. 镜像重建 | 改写为 BuildKit Secret，强制 `--no-cache` 重打推送 | ≤ 60 min | 业务研发 |
| 4. 仓库净化 | 删除受污染 Digest 并触发 Registry GC 回收孤儿层 | ≤ 4 h | 平台运维 |

为了在提交前多一层轻量化拦截，我还在团队内部共享了一个不到 40 行的 Python 校验脚本，专门检查 `docker history --no-trunc` 和镜像 `Config.Env` 中有没有敏感字段名。

```python
import json, re, subprocess, sys

PAT = re.compile(r"(TOKEN|SECRET|PASSWORD|PRIVATE_KEY|API_KEY)\s*=", re.I)

def scan(img: str) -> list[str]:
    hits = []
    hist = subprocess.check_output(
        ["docker", "history", "--no-trunc", "--format", "{{.CreatedBy}}", img],
        text=True,
    )
    hits += [f"history: {ln[:70]}" for ln in hist.splitlines() if PAT.search(ln)]
    cfg = json.loads(subprocess.check_output(["docker", "inspect", img], text=True))
    for e in cfg[0]["Config"].get("Env") or []:
        if PAT.search(e):
            hits.append(f"env: {e.split('=', 1)[0]}=***")
    return hits

res = scan(sys.argv[1])
print("\n".join(res) if res else "clean")
sys.exit(1 if res else 0)
```

这个脚本虽然无法替代 Trivy 和 Gitleaks 的深度熵分析，但胜在零依赖、毫秒级执行，挂在本地 pre-push 或轻量构建机里能拦下绝大多数低级失误。

同时建议每周在仓库侧跑一次定时全量巡检，把长期未重建的老基础镜像和历史调试镜像也纳入扫描视野，防止陈旧漏洞长期潜伏在生产命名空间里。

### 7.2 镜像仓库垃圾回收确认

在 Harbor 或自建 Registry v2 里，“删除 Tag”默认只删了引用指针，底层的压缩 blob 文件依然躺在对象存储里。

必须确认所有指向受污染 digest 的 Tag 都被摘除，然后进入维护窗口执行 **Garbage Collection（GC）**，再尝试用 `skopeo inspect docker://...@sha256:...` 验证确实返回 `manifest unknown`，才算完成彻底销毁。

如果是多地同步镜像库，千万别忘了在从节点仓库同样触发一次 GC，防止定时复制任务把旧层又拉了回来。

## 八、六个高频坑与上线前检查清单

总结下来，Docker 构建期密钥防护其实就三句话：**构建期不入层、溯源不泄参、推送前必扫历史**。

下面这六个高频坑几乎是我们团队每个新服务改造时都遇见过一遍的。

| 序号 | 高频坑现象 | 根本原因 | 工程规避方案 |
| --- | --- | --- | --- |
| 1 | `COPY` 后 `rm` 仍被扫出明文 | OverlayFS 删除只生成白障，底层 tar 还在 | 一律改用 `RUN --mount=type=secret` |
| 2 | `ARG` 传密钥在仓库可见 | 构建参数记录于 `config.json` 与 provenance | 禁用 `ARG` 传密，改用 `--secret id=...` |
| 3 | 非 root 构建报 `Permission denied` | Secret 默认挂载为 `0:0` 且权限 `0400` | 挂载显式声明 `uid`/`gid` 匹配构建用户 |
| 4 | CI 日志意外回显完整 Token | `RUN` 中开启 `set -x` 或工具打印含密 URL | 禁 `set -x`，扫描命令必加 `--redact` |
| 5 | 忘了传 Secret 构建仍报奇怪 401 | `required` 默认为 `false`，静默跳过挂载 | 每个敏感挂载统一写上 `required=true` |
| 6 | 删了 Tag 以为泄露已解除 | 底层 blob 仍在对象存储，未轮转旧凭据 | 先轮转吊销，再删 Digest 并执行 Registry GC |

在把新服务或改造后的 Dockerfile 放进主分支流水线前，建议对照这份清单逐项验收。

| 序号 | 检查项 | 通过标准 | 状态 |
| --- | --- | --- | --- |
| 1 | Dockerfile 语法声明 | 顶部已声明 `# syntax=docker/dockerfile:1.7` 及以上 | 待核验 |
| 2 | 敏感参数清零检查 | 全文无 `ENV`/`ARG` 接收 Token、Password 或私钥 | 待核验 |
| 3 | Secret 挂载规范 | 均加 `required=true` 与最小 `mode=0400`，按 RUN 隔离 | 待核验 |
| 4 | SSH 主机指纹固定 | 使用 `--mount=type=ssh` 且提前配置 `known_hosts` | 待核验 |
| 5 | 构建缓存隔离 | 凭证配置未写入 `type=cache` 挂载目录 | 待核验 |
| 6 | 历史与溯源核验 | `docker history` 及 provenance 证明无敏感明文 | 待核验 |
| 7 | CI 扫描门禁生效 | 已接入 Trivy secret 或 Gitleaks，高危命中返回非零码 | 待核验 |
| 8 | 豁免与轮转预案 | 误报豁免入 Git 评审，团队已明确泄露先轮转后 GC 流程 | 待核验 |

安全加固最忌讳做完一次大整改就放任自流。

从今天起把新镜像的 Secret 挂载写法、双层扫描门禁和“先轮转再 GC”的应急表固化到模板仓库里，以后每起一个新服务就能天然带着防线出生。
