---
name: commit-and-push
description: "将当前仓库的改动整理为规范的 git 提交并直接推送到远端：检查状态、审阅 diff、拟定提交信息、免确认 commit 并 push 当前分支。仅在用户主动调用时使用，默认不自动加载、不自动触发。"
description_zh: "提交并直接推送：默认免确认，不跳过钩子、不强推、不猜测提交范围；命中安全红线或用户要求先看方案时才暂停。"
examples_zh:
  - "/commit-and-push"
  - "/commit-and-push 直接推送"
  - "/commit-and-push 先看方案"
  - "/commit-and-push 只提交文档相关改动，不推送"
disable-model-invocation: true
agent_created: true
---

# commit-and-push · 提交并推送

把当前工作区的改动整理成干净的 git 提交并推送到远端。**只在用户显式调用本技能时执行**，每一步先看事实、再动手；默认**免确认直接 commit 并 push 当前分支**（含 `main` / `master`），不再弹确认框。仅当命中第 2 步安全红线，或用户明确要求「先看方案 / 只提交不推送 / 调整范围」时才暂停等待指示。

## Git 提交规范（每个 commit 必须遵守）

1. **前缀关键字（必填）**：标题必须以 `<type>: <摘要>` 或 `<type>(<scope>): <摘要>` 开头；`type` 取 `feat | fix | docs | style | refactor | perf | test | chore | build | ci`；`scope` 可选（模块/目录名）。冒号后空一格，标题末尾不加句号。
2. **摘要**：跟随仓库既有语言（本仓库用中文），说清「做了什么」，不写 `update`、`修改代码` 这类空话。
3. **正文 body（复杂改动时写）**：标题下空一行，可说明「为什么改 / 影响范围 / 注意事项」，多条用 `- ` 分行；简单改动用单行标题即可。
4. **footer（可选）**：破坏性变更写 `BREAKING CHANGE: 说明`；关联 issue 写 `Closes #123` / `Refs #45`；没有就省略。
5. **原子提交**：一个 commit 只做一件事；同一主题的文件放一起，不同主题拆开；不把无关改动、调试代码、生成物混入同一个 commit。
6. **真实与署名**：只写实际改动，不夸大；**不擅自添加 AI 署名**（如 `Co-Authored-By:`、`Generated with ...`），除非用户明确要求。
7. **落盘方式**：单行用 `git commit -m "<信息>"`，多行用 `git commit -F - <<'EOF' … EOF`（标题/正文间留空行）；提交后用 `git log -1 --stat` 回读确认。

## 流程

### 1. 摸底（只读）

依次执行并读取结果：

- `git rev-parse --show-toplevel`：确认当前是 git 仓库（不是则直接说明并结束）
- `git branch --show-current`：取当前分支
- `git status --short`：列出全部改动（已暂存 / 未暂存 / 未跟踪 / 重命名）
- `git log --oneline -5`：看最近提交的语言与风格，新提交信息跟着走
- 若工作区无改动，告知「没有可提交的改动」并结束

### 2. 审阅 diff

- `git diff --stat`、`git diff`（未暂存）、`git diff --cached`（已暂存）
- 未跟踪文件默认**不纳入**提交（除非明确属于本次任务，如本次新增的源码或文档），因此本机 IDE 配置目录（如 `.codebuddy/`）、生成物、缓存、临时文件不阻塞流程
- 出现以下任一情况，**停下来问用户**，不要擅自提交：
  - 疑似密钥/凭证（`.env`、证书、私钥、token）
  - 大体积二进制（> 5MB）或明显构建产物
  - 与本次任务无关的混入改动（改错文件、调试代码）

### 3. 拟定提交计划（免确认直接执行）

- 按主题决定粒度：同一主题 1 个 commit；多主题按逻辑拆多个
- 每个 commit 列出：
  - 纳入的**具体文件路径**（不用 `git add -A` / `git add .` 一把梭）
  - 提交信息：**带 type 前缀**（`feat:` / `fix:` / `docs:` 等，可带 scope），符合《Git 提交规范》；计划里展示最终提交信息
  - 语言跟随仓库既有提交（当前仓库为中文）
- 给出计划后**不调用 AskUserQuestion、不等待确认**，直接进入第 4 步 commit，随后第 5 步 push
- 例外：用户明确说「先看方案 / 先给计划」时只给计划并等待；说「只提交不推送」时只执行第 4 步；说「调整范围 / 改提交信息 / 拆分合并」时按其说明改完方案后直接执行

### 4. 提交

- `git add <具体路径>` → `git commit -m "<信息>"`（多行用 `git commit -F - <<'EOF' … EOF`）
- 提交前对照《Git 提交规范》自检：格式、长度、空行、type/scope、body 是否说清原因、无 AI 署名
- **不要** `--amend`、不要 `--no-verify`；钩子失败先修根因再重新提交
- 提交后 `git log -1 --stat` 回读确认哈希、标题与纳入文件；若格式有误，用 `git commit --amend` 修正**仅限本次刚生成且未推送的提交**（此为本技能唯一允许 amend 的场景）

### 5. 推送

- `git remote -v` 确认远端；无远端则告知并停止
- 无上游：`git push -u origin <当前分支>`；有上游：`git push`
- **禁止** `--force` / `--force-with-lease` / 推到非当前分支，除非用户明确要求
- push 被拒（non-fast-forward）：报告原因，建议 `git fetch` + `git pull --rebase` 后再推，不强推
- 当前分支是 `main` / `master` 时：本技能默认已获授权，直接推，不再二次确认

### 6. 交付汇总

向用户报告：

- 分支名、每个提交的短哈希 + 提交信息
- 推送目标（`origin/<branch>`）与结果（成功/被拒原因）
- 仍留在工作区的未提交改动（`git status --short` 剩余项）及未纳入原因

## 红线

- 不改写用户代码内容（除非用户同时要求修复）
- 不删除/清理工作区文件，不执行 `git reset --hard`、`git checkout -- .`
- 不跳过钩子、不强推、不 amend 已有提交（仅允许修正本次刚生成且未推送的提交）
- 提交信息不符合《Git 提交规范》不提交
- 按第 2 步的确定性规则选定提交范围：只纳入与本次任务相关的已跟踪改动与明确新增文件，未跟踪文件默认排除；仅命中安全红线时暂停询问
