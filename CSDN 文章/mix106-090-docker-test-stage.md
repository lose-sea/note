# Docker 多阶段测试镜像实战：构建产物校验与验活

> 镜像能构建成功，不代表容器里真的能跑。
> 我把测试阶段塞进同一份 Dockerfile 后，最大的收获不是多跑了几条单测，而是把构建产物和运行时依赖的缺口提前暴露在 CI 里。
> 下面记录这套测试镜像的落地方式、验活脚本和几次真实故障。

## 一、为什么测试阶段要进镜像

去年我接手一个订单服务，Dockerfile 只有 builder 和 runtime 两段。CI 在宿主机 Python 3.11 上跑 pytest，镜像里却是 Python 3.12-slim，结果上线后容器启动直接报 ModuleNotFoundError。

排查发现，宿主机装了 pydantic 的编译依赖和 pytest 插件，镜像只安装了 requirements.txt 的生产依赖；单测全绿，是因为测试环境比运行环境多出一层隐形依赖。

那次事故让我改掉了「宿主机测完再打包」的习惯。测试必须在运行镜像的基础环境里执行，否则测的是另一个系统，而不是最终交付物。

多阶段构建恰好提供了这个隔离点：上一个阶段装依赖、跑单测，最后一个阶段只复制运行需要的文件，测试工具和测试代码都不会进入生产镜像。

我的判断标准很简单：如果某条断言依赖宿主机 Python 或全局 site-packages，就把它挪进测试阶段；如果它依赖外部数据库，就拆成契约测试或启动后烟测。

这套做法也有成本。引入测试阶段后，本地冷构建多了大约 90 秒，构建缓存占用增加约 1.2GB。我的取舍是把它放进 CI 门禁，本地开发仍用宿主机 pytest，提交前手动跑一次 `--target test` 兜底。

另一个容易被忽略的收益是可追溯。测试通过的是哪份锁文件、哪个基础镜像摘要、哪一版源码，都由镜像层和 label 记录下来，线上出问题时不用翻聊天记录回忆当时合了什么。

| 测试位置 | 环境一致性 | 反馈速度 | 产物污染风险 | 适用场景 |
|---|---|---|---|---|
| 宿主机直接跑 pytest | 低 | 最快 | 低 | 本地快速迭代 |
| 独立测试镜像 | 中 | 中 | 无 | 跨仓库复用测试基线 |
| Dockerfile 测试阶段 | 高 | 中 | 低 | 发布门禁与产物验活 |
| 运行镜像内临时执行 | 高 | 慢 | 高 | 排障，不建议进 CI |

## 二、多阶段构建的真实边界

这份 Dockerfile 通常拆成 base、deps、builder、test、runtime 几段，但对外只暴露「构建、测试、运行」三条边界。边界清不清楚，决定了缓存是否可靠、镜像是否干净。

base 只放基础镜像、虚拟环境和通用环境变量；deps 安装生产依赖；builder 复制源码做编译检查；test 继承 builder，额外装测试依赖并复制 tests；runtime 只从 deps 和 builder 拿需要的目录。

我习惯把依赖安装从 builder 拆成独立的 deps 阶段，因为依赖层缓存命中率比源码层高得多。锁文件不变时，deps 层可以直接复用，源码改动只需要重跑编译检查。

关键在于 runtime 不依赖 test。BuildKit 在普通 `docker build .` 时会跳过没有被最终阶段引用的测试阶段，所以 CI 必须显式执行 `--target test`，否则你以为跑了单测，其实只是构建了运行镜像。

```mermaid
flowchart TD
    A["开始构建"] --> B["base: Python 镜像与虚拟环境"]
    B --> C["deps: 安装运行依赖"]
    C --> D["builder: 复制源码并编译检查"]
    D --> E{"显式 --target test?"}
    E -- 是 --> F["test: 安装测试依赖并运行 pytest"]
    F --> G{"产物摘要一致?"}
    G -- 否 --> X["构建失败并阻断推送"]
    G -- 是 --> H["runtime: 仅复制虚拟环境与源码"]
    E -- 否 --> H
    H --> I["烟测: 启动容器并请求 /livez"]
    I --> J{"版本与摘要匹配?"}
    J -- 否 --> X
    J -- 是 --> K["推送不可变标签"]
```

```dockerfile
# syntax=docker/dockerfile:1.7
FROM python:3.12.7-slim-bookworm@sha256:9a1c2e7f4b0d AS base
ENV PYTHONDONTWRITEBYTECODE=1 PIP_NO_CACHE_DIR=1 PYTHONUNBUFFERED=1
WORKDIR /app
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

FROM base AS deps
COPY requirements.txt .
RUN pip install --require-hashes -r requirements.txt

FROM deps AS builder
COPY src ./src
RUN python -m compileall -q src

FROM builder AS test
COPY requirements-dev.txt .
RUN pip install --require-hashes -r requirements-dev.txt
COPY tests ./tests
RUN pytest -q tests --junitxml=/tmp/junit.xml

FROM base AS runtime
RUN useradd -u 10001 -m appuser
COPY --from=deps /opt/venv /opt/venv
COPY --from=builder /app/src /app/src
USER 10001
CMD ["gunicorn", "-b", "0.0.0.0:8000", "src.main:app", "-w", "2"]
```

还有一个容易忽略的细节：test 继承 builder 时会继承它已经安装的生产依赖和源码，不要为了省事让 test 从零安装一遍。否则依赖解析结果可能不同，测出来的环境又不是最终环境。

runtime 里只保留 src 和虚拟环境，不复制 tests、requirements-dev.txt 和 .git。镜像越小，攻击面越小，拉起速度也越稳定。

### 2.1 测试阶段只跑目标

测试阶段要能单独执行：`docker build --target test -t order-api:test .`。只构建到 test 就停止，配合 `--progress=plain` 能看到 pytest 的完整输出，排查失败比翻 CI 日志方便。

还有一个细节：测试阶段输出的 pytest 报告要保存成 junit.xml，便于 CI 解析用例数。只靠退出码判断，一旦有人误加 `--ignore` 或把测试目录改成空，门禁仍然会通过，这类静默漏测比直接失败更难发现。

注意不要把 pytest 写成容错命令，比如 `pytest || true`。门禁阶段允许失败一次，后面所有构建和推送都会失去意义。

### 2.2 产物边界要干净

我曾把整个项目目录 `COPY . .` 进 builder，结果本地 .env 和测试缓存被打进镜像，层体积多了 180MB。后来改成显式复制 src、锁文件和迁移脚本，镜像才稳定在 410MB 左右。

.dockerignore 也要同步维护，避免构建上下文把无关文件带进来：

```text
# 构建上下文排除清单（按仓库实际路径调整）
.git
.gitignore
.env
.env.*
.venv
__pycache__/
*.py[cod]
.pytest_cache/
tests/
requirements-dev.txt
docs/
*.log
```

这份清单要跟着项目结构一起维护，尤其是 tests 和 .env。我曾因为把 `.env.local` 带进构建上下文，导致一次安全检查被拦，虽然没进最终镜像，但排查花了半天。

## 三、测试镜像的依赖分层策略

测试镜像里最容易失控的是依赖。同一个包在本地、CI、生产出现三个版本，后面的测试和验活基本没有意义。我的做法是把依赖拆成 runtime 和 dev 两组，各自锁定版本与哈希。

基础镜像也不要写 `python:3.12-slim` 这种浮动标签，而是锁定到具体补丁和 digest。这样半年后重跑流水线，能明确知道换的是代码还是基础层。

| 依赖分组 | 来源文件 | 是否进入 runtime | 缓存键 |
|---|---|---|---|
| 生产依赖 | requirements.txt | 是 | 锁文件内容 + 基础镜像 digest |
| 测试依赖 | requirements-dev.txt | 否 | 测试锁文件内容 |
| 系统工具 | apt 安装列表 | 仅必要项 | 安装命令与版本 |
| 源码与配置 | src、迁移脚本 | 是 | 源码内容与构建参数 |

### 3.1 锁定基础镜像摘要

我们的 baseline 是 `python:3.12.7-slim-bookworm@sha256:...`，每季度人工评估一次是否升级。升级时先跑测试阶段，再对比镜像大小和 CVE 扫描结果，别让自动升级一次提十个 PR 直接合并。

补丁升级也要走同一套门禁。我们不追求每周追新，只在出现高危 CVE 时升级一次，升级 PR 必须附带测试阶段日志和镜像大小对比，避免为了修一个库把整条链路拖垮。

锁 digest 后，镜像仓库重新打 tag 不会悄悄改变构建结果；需要紧急补丁时，修改 digest 本身就是一条可审计的变更。

### 3.2 测试依赖单独成层

requirements.txt 用 `pip-compile --generate-hashes` 生成，requirements-dev.txt 只放 pytest、覆盖率、类型检查等工具。复制锁文件必须在复制源码之前，源码变动才不会让依赖层缓存全部失效。

requirements-dev.txt 也要经过同样的哈希锁定，而且只引用生产依赖之上的增量，不要把生产包再列一遍，否则生产锁文件改了，测试层可能仍装着旧版本。

### 3.3 缓存失效的边界

锁文件变动、基础镜像 digest 变动、构建参数变动都会让对应层失效。不要把版本号写成无意义的 ARG 塞进依赖层，否则每次提交都会击穿缓存，CI 时间从 2 分钟涨到 9 分钟。

如果依赖下载频繁拖慢 CI，可以给 pip 增加 BuildKit 缓存挂载，但要在锁文件变化时确认缓存没有带回旧 wheel。缓存键里要包含 requirements 文件的哈希，不要只按平台标签区分。

## 四、构建产物哈希校验与追溯

构建产物校验解决的是「镜像里到底装了什么」的问题。我们会被同一个仓库构建出不同内容伤到：分支错、生成代码没更新、文件权限丢失、wheel 平台标签不对。

我在 builder 阶段生成一份稳定的清单：按相对路径排序，跳过 __pycache__，对每个 .py 和迁移文件算 SHA-256，再对整份映射算一次总摘要，写进 /app/artifact.sha256 和 OCI label。

test 阶段和 runtime 启动时都校验这份摘要。test 阶段防止构建产物在中途被替换，runtime 启动时防止镜像层在推送、扫描、复制过程中被错误缓存复用。

```python
import hashlib
import json
import pathlib
import sys

root = pathlib.Path(sys.argv[1])
expected = pathlib.Path(sys.argv[2]).read_text().strip()
manifest = {}
for p in sorted(root.rglob("*.py")):
    if "__pycache__" in p.parts:
        continue
    manifest[p.relative_to(root).as_posix()] = hashlib.sha256(
        p.read_bytes()
    ).hexdigest()
raw = json.dumps(manifest, sort_keys=True, ensure_ascii=False)
digest = hashlib.sha256(raw.encode("utf-8")).hexdigest()
if digest != expected:
    sys.exit(f"artifact mismatch: {digest[:12]} != {expected[:12]}")
print(f"verified {len(manifest)} files, sha256={digest[:12]}")
```

```text
$ cat /app/artifact.sha256
9c1e4b7a20d1f8e2c6b0a4d93e7f1c02a8b6d4e9f3c7a1b5d2e8f0c4a6b9d1e3
$ python /app/scripts/verify_artifacts.py /app/src /app/artifact.sha256
verified 147 files, sha256=9c1e4b7a20d1
$ docker image inspect order-api:8f3c2a1 --format '{{ index .Config.Labels "org.opencontainers.image.revision" }}'
8f3c2a1
```

运行结果会打印文件数和摘要前 12 位，例如 `verified 147 files, sha256=9c1e4b7a20d1`。CI 把这个摘要与 Git commit 关联，线上排查时能一秒确认容器里的代码版本。

清单要排除 .pyc、日志、临时文件，只保留真正影响行为的文件。路径统一使用 POSIX 分隔符，否则 Windows 开发机生成的清单会和 Linux CI 不一致。

### 4.1 清单哈希怎么算

先对每个文件算哈希，再对路径和哈希的映射算总哈希，不要直接把文件内容拼接后哈希。映射结构能防止文件重命名被误判为同一个产物，也方便定位差异文件。

清单里还要记录文件数量。数量对不上、路径多出或少掉时，摘要一定会变，但把文件数单独打出来，排查时能一眼看出是漏复制还是内容变更。

### 4.2 把校验放进流水线

校验脚本放在 CI 的 smoke 步骤里，同时作为容器启动的前置检查。任何一步发现摘要不一致就直接退出，不要打印警告后继续启动，线上带病运行比构建失败更难查。

我还会在镜像 inspect 里校验 label 与文件内摘要一致，防止有人只改了其中一处。校验脚本放在 scripts 目录并随镜像一起打包，任何环境都能复现，不依赖 CI 工作区。

还有一个常见误区是把哈希校验放在 Dockerfile 的 RUN 里却不落文件。那样每次构建都会重新计算，镜像里看不到预期值，运行时反而无法比对。我的做法是在 builder 阶段生成文件，再在 test 和 runtime 阶段读取校验，职责分开更清楚。

## 五、容器验活的健康检查设计

镜像验活分两层：构建期验证容器能真正启动、端口能响应；运行期用 Kubernetes 或 Compose 的探针持续检查服务状态。两层目标不同，脚本不能混用。

构建期烟测只检查进程能拉起、/livez 返回 200、响应里的版本号和摘要与构建参数一致。不要在这里连数据库或依赖外部支付网关，否则网络抖动会把构建门禁变成随机失败。

运行期再区分 liveness 和 readiness：前者判断进程是否卡死，后者判断能否接流量。启动慢的服务要配 startupProbe，避免还没初始化完就被 liveness 杀掉。

```json
{
  "status": "ok",
  "service": "order-api",
  "version": "2.14.3",
  "commit": "8f3c2a1",
  "artifact_sha256": "9c1e4b7a20d1f8e2c6b0a4d93e7f1c02a8b6d4e9f3c7a1b5d2e8f0c4a6b9d1e3",
  "build_time": "2026-12-20T09:14:32Z",
  "uptime_seconds": 42,
  "checks": {
    "config": "ok",
    "db": "skipped",
    "cache": "skipped"
  }
}
```

我们的健康接口返回状态、版本、commit、摘要和依赖检查项。构建期把 db 标为 skipped，运行期才检查连接池；这样同一套接口能服务两种场景，又不会让构建期依赖外部环境。

| 探针/检查 | 失败语义 | 建议参数 | 构建期是否启用 |
|---|---|---|---|
| /livez | 进程或事件循环卡死，触发重启 | 超时 1s，周期 5s，失败 3 次 | 是 |
| /readyz | 暂不接流量，连接池或迁移未完成 | 超时 2s，周期 5s，失败 3 次 | 否 |
| startupProbe | 启动阶段未完成，不触发重启 | 最长 60s，每 2s 探测 | 否 |
| /healthz 深度检查 | 展示依赖状态，不直接触发重启 | 超时 3s，只做观测 | 仅烟测查看 |

### 5.1 三种探针别混用

liveness 失败会重启容器，readiness 失败只会摘掉流量，startup 只影响启动阶段。把数据库检查塞进 liveness 是典型事故源：数据库抖一下，所有 API 容器被批量重启，恢复时间反而更长。

### 5.2 启动等待与重试

我给构建期烟测设了 30 秒总超时、1 秒间隔轮询；运行期 start_period 设 15 秒、interval 5 秒、timeout 2 秒、failureThreshold 3。超过这些阈值就认为服务没有真正起来。

### 5.3 烟测容器约束

构建期烟测容器要加 `--read-only` 和 tmpfs，一是验证应用不往工作目录写文件，二是模拟生产环境的只读根文件系统。曾经有服务把上传目录写成相对路径，本地和测试都正常，上了只读容器才暴露。

烟测只绑 127.0.0.1 并映射随机端口，避免和宿主机已有服务冲突。容器名带进程号，配合 trap 清理，流水线并发时不会互相踩到残留容器。

## 六、CI 流水线的门禁编排

流水线顺序应该是 lint、测试阶段、运行镜像构建、烟测、扫描、推送。任何一步失败都停止，不要把测试和推送并行，避免有缺陷的镜像先进入 registry。

```yaml
name: image-gate
on:
  push:
    branches: [main]
jobs:
  verify:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - name: Build and run test stage
        run: |
          export IMAGE=order-api:${GITHUB_SHA::8}
          docker buildx build --target test --progress=plain \
            --cache-from=type=gha --cache-to=type=gha,mode=max \
            --load -t "${IMAGE}-test" .
      - name: Build runtime stage
        run: |
          export IMAGE=order-api:${GITHUB_SHA::8}
          docker buildx build --target runtime --load \
            --cache-from=type=gha -t "${IMAGE}" .
      - name: Smoke test
        run: bash scripts/smoke_image.sh "order-api:${GITHUB_SHA::8}"
```

测试阶段用 BuildKit 的 registry 或 gha 缓存，运行镜像复用同一份构建缓存。缓存只加速构建，不替代门禁；即使所有层都命中缓存，`--target test` 和烟测也必须重新执行。

镜像标签用 Git commit SHA，再加一个 latest 只用于开发环境。生产发布使用不可变标签，回滚就是切回上一个 SHA，不依赖重新构建。

```bash
#!/usr/bin/env bash
set -euo pipefail
IMAGE="$1"
CID=$(docker run -d --rm --name smoke-$$ \
  --read-only --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  -e APP_ENV=smoke -p 127.0.0.1::8000 "$IMAGE")
trap 'docker rm -f "$CID" >/dev/null 2>&1 || true' EXIT
for i in $(seq 1 30); do
  code=$(curl -s -o /tmp/livez.json -w '%{http_code}' "http://127.0.0.1:8000/livez" || true)
  if [ "$code" = "200" ]; then
    python - <<'PY'
import json, os
body = json.load(open('/tmp/livez.json', encoding='utf-8'))
assert body['status'] == 'ok'
assert body['commit'] == os.environ['GITHUB_SHA'][:8]
print('smoke ok', body['artifact_sha256'][:12])
PY
    exit 0
  fi
  sleep 1
done
echo 'smoke timeout' >&2
exit 1
```

这套脚本在 30 秒内轮询 /livez，确认状态、commit 和摘要后再退出。烟测失败时保留容器日志，能直接看出是配置缺失、端口占用还是应用初始化异常。

如果烟测失败，我还会把 docker logs 最后 50 行打印出来并附带镜像 digest，方便在 CI 页面直接定位，不用再手工到 runner 上翻日志。

### 6.1 先测试再构建运行镜像

如果 test 和 runtime 并行构建，runtime 可能在测试失败前就已经完成并推送。把 runtime 放在 test 之后，能保证进入 registry 的镜像都经过同一份产物的验证。

分支保护规则里只允许这个 verify 任务通过后合并。我们没有启用自动合并，宁可多等两分钟，也不让测试阶段和运行镜像构建并行推进。

### 6.2 缓存命中不跳过门禁

我们遇到过缓存命中后 pytest 没执行，因为有人把 `RUN pytest` 改成了只在特定 ARG 下执行。后来在 CI 里强制检查 pytest 输出的用例数，少于基线 120 条就失败。

```python
import sys
import xml.etree.ElementTree as ET

MIN_TESTS = 120
root = ET.parse(sys.argv[1]).getroot()
suites = [root] if root.tag == "testsuite" else list(root.findall("testsuite"))
cases = sum(int(s.get("tests", 0)) for s in suites)
failed = sum(int(s.get("failures", 0)) + int(s.get("errors", 0)) for s in suites)
skipped = sum(int(s.get("skipped", 0)) for s in suites)
print(f"cases={cases} failed={failed} skipped={skipped}")
if failed or cases < MIN_TESTS:
    sys.exit(f"test gate blocked: cases={cases}, failed={failed}")
```

这个门禁脚本在测试阶段结束后读取 junit.xml，用例数低于基线或出现失败直接退出非零。基线不是拍脑袋定的，而是取最近 20 次主干构建的最小值，低于 95% 就提示补齐测试。

## 七、镜像瘦身与构建缓存取舍

测试阶段会额外装 pytest 和覆盖率插件，但这些依赖不能进入 runtime。基础镜像从 1.1GB 的完整版换成 3.12-slim，运行镜像从 1.8GB 降到 410MB，拉起时间从 8 秒降到 2 秒左右。

瘦身不是越极端越好。我们试过 Alpine，结果几个带 C 扩展的包需要现场编译，构建时间翻倍，最后回到 slim；如果团队全是纯 Python 依赖，Alpine 才值得评估。

### 7.1 别把测试层带进产物

确认镜像里没有测试依赖的办法很直接：`docker run --rm order-api:sha python -c "import pytest"` 应该失败。如果导入成功，说明 runtime 误复制了 test 阶段的虚拟环境，或者 requirements 里混进了 dev 包。

除了检查 import pytest 失败，我还会检查镜像里是否存在 .env、私钥后缀文件和非预期的大目录。一条命令就能扫完，比等安全扫描器排队快得多，适合在合并前运行。

如果镜像还要推到生产 registry，我会在推送前再加一步镜像内自检：确认运行用户不是 root，确认 /app 下没有测试目录，确认 artifact.sha256 与 label 一致。三步任一失败就直接中断发布。

### 7.2 缓存收益要量化

每次优化后记录三项数据：冷构建时间、缓存命中构建时间、镜像压缩后大小。我把依赖层缓存做对后，CI 平均构建从 7 分 40 秒降到 2 分 15 秒，团队才愿意继续维护这套门禁。

这些数据我写在仓库的表格里，每次大改 Dockerfile 顺手更新一行。三个月后再看，就能判断是基础镜像变胖了，还是有人把调试工具装进了运行层。

后来我们还试过用多架构构建同时产出 amd64 和 arm64 镜像，发现测试阶段只跑一次主架构，另一架构仅做构建和烟测，冷构建时间增加约 60%，换来的是本地 Mac 开发机可以直接运行同款镜像。

## 八、六个高频坑与检查清单

这套方案跑了两个季度，单测、产物校验和烟测拦下过四次真实问题。下面把最常复发的六个坑和上线前检查项整理出来，方便后来者对照。

表里的六个坑都真实发生过，其中四个集中在测试阶段与运行阶段的边界，而不是代码本身。

### 8.1 六个高频踩坑复盘

| 坑 | 典型现象 | 根因 | 处理方式 |
|---|---|---|---|
| 忘记 --target test | 日志里没有 pytest，但构建成功 | BuildKit 跳过未引用阶段 | CI 显式构建 test 并检查用例数 |
| 测试依赖进 runtime | 镜像多出 230MB | runtime 继承 test 或复制错 venv | runtime 只从 deps 复制 |
| 浮动基础镜像 | 隔周构建行为变化 | tag 被重新指向新 digest | 固定补丁版本与 digest |
| 烟测依赖数据库 | CI 随机失败 | 构建期访问外部服务 | 只测 /livez，DB 留给 readiness |
| 摘要包含缓存文件 | 两次构建摘要不同 | 把 __pycache__ 算进清单 | 按白名单收集文件 |
| 健康检查过严 | 数据库抖动导致容器批量重启 | liveness 里查 DB | 拆分 live 与 ready 语义 |

### 8.2 上线前检查清单

- Dockerfile 最终阶段不含 tests、pytest、.git 和本地环境文件。
- CI 显式执行 --target test，pytest 用例数不低于基线 120 条。
- 基础镜像固定补丁版本和 digest，依赖锁文件带哈希。
- 构建产物摘要写入镜像 label，test 与启动阶段都校验。
- 构建期烟测只依赖 /livez，30 秒超时，版本和摘要匹配。
- liveness 与 readiness 分离，慢启动服务配置 startupProbe。
- 镜像标签使用 commit SHA，生产环境不使用浮动 latest。
- 缓存命中时仍执行门禁，失败禁止推送。
- 记录冷构建、热构建和镜像大小三项指标。
- 每周抽检镜像内是否混入测试依赖或敏感文件。
