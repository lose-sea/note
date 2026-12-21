# 向开源项目提交 Pull Request (PR) 通用完整指南

当你想修改别人的 GitHub 开源项目时，由于你没有原仓库的直接写入权限（直接 `git push` 会报 403 权限错误），标准协作方式是 **Fork & Pull Request（Fork + PR）工作流**。

---

## 一、核心概念：三个仓库的关系

在开始操作前，先理清你即将打交道的三个仓库，后续所有命令都围绕它们展开：

| 仓库名称 | 位置 | 对应 Git 远程名 | 权限与作用 |
| :--- | :--- | :--- | :--- |
| **上游原仓库** | 原作者的 GitHub 账号下 | `upstream` | 只读；项目的官方来源，用于拉取最新代码和作为 PR 的合并目标 |
| **你的 Fork 仓库** | 你自己的 GitHub 账号下 | `origin` | 可读写；原仓库在你账号下的独立副本，用于存放你推送的修改分支 |
| **本地仓库** | 你的电脑硬盘上 | — | 可读写；实际编写代码、调试和执行 Git 提交的地方 |

### 整体流程速览

```mermaid
flowchart LR
    A["1. Fork 原仓库"] --> B["2. Clone 到本地"]
    B --> C["3. 添加 upstream"]
    C --> D["4. 切出新功能分支"]
    D --> E["5. 修改代码并 Commit"]
    E --> F["6. Push 到自己的 origin"]
    F --> G["7. 在 GitHub 发起 PR"]
    G --> H["8. Review 修改 / 解决冲突"]
    H --> I["9. 合并后同步并清理分支"]
```

---

## 二、提交前的准备工作

动手改代码之前，花几分钟做以下检查，能避免大量返工：

1. **确认本地 Git 身份与认证**
   ```bash
   # 查看已配置的用户名和邮箱（确保与 GitHub 账号匹配，提交记录才会关联到你的主页）
   git config --global user.name
   git config --global user.email
   
   # 如果使用 SSH 方式克隆/推送，测试 SSH 密钥是否连通
   ssh -T git@github.com
   ```
   预期成功输出示例：
   ```text
   Hi your-username! You've successfully authenticated, but GitHub does not provide shell access.
   ```

2. **阅读原项目的贡献规范**
   - 查看根目录的 `README.md` 和 `CONTRIBUTING.md`（如果有），了解项目的分支约定（例如有些项目要求 PR 提交到 `dev` 而不是 `main`）、代码风格（ESLint / Prettier / clang-format / SwiftLint 等）以及本地测试方法。
   - 检查项目是否有 `.github/pull_request_template.md`，提前了解 PR 需要填写哪些信息。

3. **判断是否需要先提 Issue**
   - **小改动**（修复拼写错误、明显 Bug、补充文档）：通常可以直接提 PR。
   - **大改动**（新增功能、重构架构、修改公共 API）：建议先在原仓库开一个 **Issue** 和作者讨论方案，确认方向一致后再写代码，避免辛辛苦苦写完却被拒绝。

---

## 三、完整操作步骤

以下示例统一使用占位符：
- 原作者仓库：`upstream-owner/repo-name`
- 你的 Fork 仓库：`your-username/repo-name`
- 默认主分支：`main`（如果原仓库主分支叫 `master` 或要求合入 `dev`，请自行替换）

### 第 1 步：Fork 原仓库

1. 打开原作者的 GitHub 仓库页面。
2. 点击页面右上角的 **Fork** 按钮。
3. 在创建页面保持默认设置（一般勾选 `Copy the main branch only` 即可），点击 **Create fork**。
4. 完成后，你的 GitHub 账号下就会多出一个 `your-username/repo-name` 仓库。

### 第 2 步：克隆你自己的 Fork 仓库到本地

> **注意**：一定要克隆**你自己 Fork 出来的仓库**，不要直接克隆原作者的仓库，否则 `origin` 会指向原仓库，后面 `git push` 时会因为没有权限而失败。

```bash
# SSH 方式（推荐，配置过 SSH 密钥后免输密码）
git clone git@github.com:your-username/repo-name.git

# 或者 HTTPS 方式
git clone https://github.com/your-username/repo-name.git

# 进入项目目录
cd repo-name
```

### 第 3 步：添加原作者仓库为 `upstream`

为了让本地仓库以后能随时同步原作者的最新提交，需要把原仓库地址添加为一个名为 `upstream` 的远程仓库：

```bash
# SSH 方式
git remote add upstream git@github.com:upstream-owner/repo-name.git

# 或者 HTTPS 方式
git remote add upstream https://github.com/upstream-owner/repo-name.git
```

检查远程仓库是否配置正确：

```bash
git remote -v
```

预期输出示例：
```text
origin    git@github.com:your-username/repo-name.git (fetch)
origin    git@github.com:your-username/repo-name.git (push)
upstream  git@github.com:upstream-owner/repo-name.git (fetch)
upstream  git@github.com:upstream-owner/repo-name.git (push)
```

### 第 4 步：同步最新代码并创建独立分支

**核心原则：绝对不要直接在 `main` 分支上修改代码。**  
保持 `main` 与原仓库完全一致，每次改动都从 `main` 切出一个语义清晰的新分支，这样既方便同步上游更新，也能同时提交多个互不干扰的 PR。

```bash
# 1. 确保当前在 main 分支，并拉取上游最新代码（刚 Fork 完时可跳过，但养成习惯最好）
git switch main
git fetch upstream
git merge upstream/main

# 2. 基于最新的 main 创建并切换到新分支
git switch -c fix/handle-empty-input
```

*(注：旧版 Git 可用 `git checkout -b fix/handle-empty-input` 代替 `git switch -c`)*

**常用分支命名规范参考：**
- `fix/xxx`：修复 Bug（如 `fix/login-crash`）
- `feat/xxx`：新增功能（如 `feat/dark-mode`）
- `docs/xxx`：修改文档（如 `docs/update-readme`）
- `refactor/xxx`：代码重构（如 `refactor/parser-logic`）

### 第 5 步：修改代码、本地自测并提交（Commit）

1. **专注单一目标**：一个 PR 只解决一个明确的问题。不要顺手把无关文件重新格式化，也不要把多个不相关的功能塞进同一个 PR。
2. **本地验证**：运行项目自带的测试、编译或代码检查命令，确保你的改动没有破坏已有功能。
3. **检查变更内容**（非常重要，避免误提交垃圾文件）：
   ```bash
   # 查看哪些文件被修改或新增
   git status
   
   # 逐行查看具体改动内容
   git diff
   ```
   检查列表中是否混入了 `.DS_Store`、IDE 配置文件、临时日志或编译产物。如果有，不要暂存它们。
4. **暂存并提交**：
   ```bash
   # 推荐：明确指定要提交的文件路径，慎用 git add .
   git add src/utils/parser.js tests/parser.test.js
   
   # 提交到本地仓库
   git commit -m "fix: handle empty string in input parser"
   ```

#### 推荐的 Commit Message 规范（Conventional Commits）

格式为 `<type>: <简短清晰的描述>`（英文或中文视原项目风格而定，尽量与原项目历史提交保持一致）：

| 前缀 | 含义 | 示例 |
| :--- | :--- | :--- |
| `feat` | 新增功能 | `feat: add keyboard shortcut for quick paste` |
| `fix` | 修复 Bug | `fix: prevent crash when clipboard is empty` |
| `docs` | 仅修改文档 | `docs: clarify macOS installation steps` |
| `style` | 仅格式调整（不影响逻辑） | `style: format code with prettier` |
| `refactor` | 重构（既非新功能也非修 Bug） | `refactor: simplify cache eviction logic` |
| `test` | 新增或修改测试 | `test: add unit tests for date formatter` |
| `chore` | 构建脚本、依赖或工具配置变更 | `chore: bump dependency version` |

### 第 6 步：推送分支到你自己的远程仓库（`origin`）

```bash
# 首次推送该分支时加上 -u，建立本地分支与远程分支的追踪关系
git push -u origin fix/handle-empty-input
```

预期输出中会提示 GitHub 已生成创建 PR 的快捷链接。之后如果在该分支有追加提交，直接运行 `git push` 即可。

### 第 7 步：在 GitHub 网页端发起 Pull Request

1. 打开你的 Fork 仓库或原作者仓库页面，通常会看到顶部出现黄色横幅，点击 **Compare & pull request** 按钮。  
   *(如果没有看到横幅，可以进入原仓库的 **Pull requests** 标签页 → 点击 **New pull request** → 点击 **compare across forks**)*
2. **仔细核对合并方向**（新手最容易选错的地方）：
   - 左侧 `base repository`（目标仓库）：`upstream-owner/repo-name`，`base` 分支选原仓库的目标分支（通常是 `main` 或 `dev`）。
   - 右侧 `head repository`（你的来源仓库）：`your-username/repo-name`，`compare` 分支选你刚才推送的功能分支（如 `fix/handle-empty-input`）。
3. **检查下方 Files changed**：最后通读一遍改动，确认没有多余修改或调试代码（如遗留的 `console.log` / `print`）。
4. **填写清晰的标题与描述**：
   - **标题**：简明概括改动目的（如果只有一个 Commit，GitHub 会自动填入该 Commit 标题）。
   - **描述模板参考**：
     ```markdown
     ## 改动背景 / 问题描述
     简要说明为什么要做这个修改，或遇到了什么 Bug。
     
     ## 具体改动
     - 修改了 xxx 逻辑以处理空输入场景
     - 补充了对应的单元测试
     
     ## 验证方式
     说明你在本地如何测试通过（如果有 UI 改动，强烈建议贴上修改前后的对比截图）。
     
     ## 关联 Issue
     Closes #123
     ```
     *(注：写上 `Closes #123` 或 `Fixes #123` 后，一旦 PR 被合并，GitHub 会自动关闭对应的 Issue #123)*
5. **创建 PR**：
   - 保持勾选右下角的 **Allow edits by maintainers**（允许维护者直接帮你微调小问题，能加快合入）。
   - 如果已全部完成，点击 **Create pull request**。
   - 如果还在开发中、想提前让作者看看思路，点击按钮旁的小箭头选择 **Create draft pull request**（草稿 PR）。

---

## 四、Code Review 反馈与冲突处理

提交 PR 并不代表结束，通常会经历维护者审查（Code Review）或自动化测试（CI / GitHub Actions）。

### 1. 维护者提出修改意见，怎么更新 PR？

**千万不要关闭 PR 重新提一个新的！** 直接在本地**同一个分支**继续修改并推送即可，GitHub 上的 PR 会自动同步新增的提交：

```bash
# 1. 确保还在原来的功能分支上
git switch fix/handle-empty-input

# 2. 按要求改完代码后，正常 add 和 commit
git add <修改的文件>
git commit -m "fix: address review comments on edge case"

# 3. 推送到自己的 origin，PR 页面会自动刷新
git push
```

### 2. 自动化检查（CI）报错怎么办？

在 PR 页面底部可以看到各项 Checks 的状态：
- 点击失败项右侧的 **Details** 查看具体报错日志（常见原因：代码格式不符、单元测试未通过、类型检查报错）。
- 在本地修复后，同样在当前分支 `commit` 并 `push`，CI 会自动重新触发运行。

### 3. PR 出现合并冲突（Merge Conflict）怎么办？

在等待审查期间，如果原作者的 `main` 分支有了新提交，且刚好改了同一段代码，PR 页面会提示 `This branch has conflicts that must be resolved`。处理方式有两种：

#### 方式 A：使用 `rebase`（推荐，提交历史最干净）

```bash
# 1. 拉取上游最新代码
git fetch upstream

# 2. 切换到你的功能分支，并将其变基到最新的 upstream/main 上
git switch fix/handle-empty-input
git rebase upstream/main

# 3. 如果有冲突，终端会暂停并提示冲突文件
#    打开冲突文件，搜索 <<<<<<< / ======= / >>>>>>>，手动保留正确代码并删掉冲突标记

# 4. 标记冲突已解决，继续变基
git add <已解决冲突的文件>
git rebase --continue
# （若想中途放弃变基，可执行 git rebase --abort）

# 5. 因为变基改写了分支提交历史，需要安全强推到自己的远程分支
git push --force-with-lease
```
*(说明：`--force-with-lease` 比裸 `--force` 更安全，能防止误覆盖远程分支上的意外变更)*

#### 方式 B：使用 `merge`（操作简单，不改写历史）

```bash
git fetch upstream
git switch fix/handle-empty-input
git merge upstream/main

# 解决冲突后
git add <已解决冲突的文件>
git commit -m "chore: merge upstream/main and resolve conflicts"
git push
```

---

## 五、PR 合并后的收尾与下次贡献

当维护者将你的 PR 合并（状态变为紫色的 **Merged**）后，建议做一次清理，保持本地和 Fork 仓库整洁：

```bash
# 1. 切回本地 main 分支
git switch main

# 2. 拉取原仓库最新代码（此时已包含你刚合并的改动）
git fetch upstream
git merge upstream/main

# 3. 同步更新你自己 GitHub 上的 Fork 仓库的 main 分支
git push origin main

# 4. 删除本地已经用完的功能分支
git branch -d fix/handle-empty-input

# 5. 删除远程 origin 上的功能分支（也可以直接在 GitHub PR 页面点 Delete branch 按钮）
git push origin --delete fix/handle-empty-input
```

下次你想给同一个项目提第二个 PR 时，不需要重新 Fork 或 Clone，直接重复 **第 4 步到第 7 步**（从同步后的 `main` 切出一个新的功能分支）即可。

---

## 六、常见避坑清单

1. **直接在 `main` 分支开发**：会导致你的 `main` 与原仓库分叉，后续同步上游和再提新 PR 时非常痛苦。务必一件事一个独立分支。
2. **克隆错仓库导致 `git push` 报 403**：如果发现 `git remote -v` 里 `origin` 是原作者的地址，可以用 `git remote set-url origin <你的Fork仓库地址>` 修正。
3. **无脑使用 `git add .`**：容易把 `.DS_Store`、本地环境配置、调试文件一并提交，建议每次提交前先看 `git status` 和 `git diff`。
4. **一个 PR 夹带无关改动**：例如修一个 Bug 时顺手格式化了整个项目，会导致 Diff 巨大，维护者很难 Review，极易被拒。
5. **提完 PR 忘记回复 Review**：留意 GitHub 通知或邮箱，维护者留言后及时沟通或补充提交，否则 PR 可能会长期搁置直至被关闭。

---

## 七、高频命令速查表

```bash
# 初次配置（每个项目只需做一次）
git clone <你的Fork仓库地址>
cd <项目目录>
git remote add upstream <原作者仓库地址>
git remote -v

# 开始一个新 PR
git switch main
git fetch upstream && git merge upstream/main
git switch -c <类型/简短描述>

# 提交与推送
git status
git diff
git add <具体文件>
git commit -m "<type>: <描述>"
git push -u origin <当前分支名>

# Review 后追加修改
git add <具体文件>
git commit -m "<type>: <修改说明>"
git push

# 合并后同步并清理
git switch main
git fetch upstream && git merge upstream/main
git push origin main
git branch -d <已合并的分支名>
git push origin --delete <已合并的分支名>
```
