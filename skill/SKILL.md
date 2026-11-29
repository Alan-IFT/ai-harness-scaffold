---
name: ai-harness-scaffold
description: 给新项目或已有代码项目接入 ai-harness 跨 IDE 开发脚手架，或升级 / 降级已接入的项目。用户说“把这个项目接入脚手架”“用这套规范管理开发”“升级脚手架”等话时使用；先摸底、保护原文件，再由 AI 完成安装和验证。
---

# ai-harness-scaffold

没有安装命令，全部由 AI 按本文判断着做。遇到本文没写到的情况，按「不覆盖、不删除、拿不准就问人」处理。

## 0. 定位
- **脚手架仓库**：本文件所在目录的上一级，以其中存在 `template/AGENTS.md` 为准；找不到就停下报告路径，不凭记忆重建。选版本和升级基线都要完整历史：`git -C <仓库> rev-parse --is-shallow-repository` 为 `true` 时先 `git -C <仓库> fetch --unshallow`。
- **要装的版本**：用户点名了版本就用它；否则先 `git -C <仓库> fetch --tags`（失败就停下问人），取 `git -C <仓库> tag --sort=-v:refname` 的第一个；没有 tag 才用 HEAD。用 `git -C <仓库> rev-parse <版本>^{commit}` 得到完整提交号。
- **要装的文件**：`git -C <仓库> ls-tree -r --name-only <版本> template` 列出的文件，去掉 `template/` 前缀后就是目标项目里的相对路径。内容用 `git -C <仓库> show <版本>:<路径>` 取，在 bash 里重定向写入。不在该版本里的文件不装。
- **目标项目**：从对话或当前工作区确定；有多个候选又判断不了时再问。目标目录在某个 Git 仓库里、自己却不是一个工作区的根时，先问人：在目标目录里 `git rev-parse --show-prefix` 输出了子目录路径（如 `newapp/`），或者 `git rev-parse --is-inside-work-tree` 输出 `false`（裸仓库、Git 目录里）；这两条命令报 `not a git repository` 的是还不是 Git 仓库，照常往下；报别的错的停下问人。用户所在的工作区还没接入、项目又有多个 Git 工作区（`git worktree list` 不止一行）时，在第一行那个目录里接入：脚本把它当主工作区，它里面装着脚手架，别的工作区才共用它的任务池。第一行带 `(bare)`，或者那个目录不是放项目文件的地方（用了 `--separate-git-dir`、项目本身是子模块时，它是 Git 目录）时，各工作区各管各的，在用户所在的工作区里接入。用户所在的工作区已经接入的，按下一条办，不到别的工作区另装。
- **已接入**：目标项目有 `.ai-harness/version` 时不要重装，读所选版本的升级说明（`git -C <仓库> show <版本>:template/.agents/skills/upgrade.md`），按它升级或降级。

## 1. 新项目（空目录或只有 `.git`）
1. 复制全部模板文件；没有 Git 仓库时运行 `git init -b main`（目标在别的仓库里或判断不了时先问人）。
2. 跟用户确认技术栈后，把 `harness/verify.conf` 的 `CUSTOM_CHECK` 改成一条真实检查命令。

## 2. 已有项目
1. **只读摸底**：记录 Git 分支、未提交改动、现有规则（`AGENTS.md` / `CLAUDE.md`）、构建、测试与 CI；不清理工作区。只给接入后的新变更用 Spec，不为历史补造 Spec。
2. **先列计划**：哪些文件新增、哪些与已有文件冲突，先给用户看。
3. **只补缺失的文件**：已有文件不覆盖；`AGENTS.md`、`.gitignore` 等冲突文件把模板内容合并进去，或列给人决定。已有需求系统继续用，Spec 的「原话」里链接过去即可。确认 `.gitignore` 覆盖构建产物、依赖目录与日志：状态指纹按全仓计算，没被忽略的产物会让验证不停过期。
4. **验证命令**：从项目现有工具链里选一条能证明行为的检查（有测试就跑测试，不要只跑 lint）写进 `harness/verify.conf`，实际跑一次确认可用；命令里含测试的，再用一个空用例目录跑一次，确认零用例时失败。现有测试已经失败或不稳定（时而通过时而失败）的，停下问人。
5. **试点模块**：只为一个真实模块写活文档并登记 `docs/architecture/00-INDEX.md`；其他模块等下次改到时再补。
6. **红线**：`harness/redlines.conf` 的阈值只给建议，由人决定。

## 3. 收尾（新旧项目都做）
1. 写 `.ai-harness/version`，只一行 `commit=<所装版本的完整提交号>`；升级时靠它取回接入时的模板。
2. 运行 `bash scripts/harness-selftest.sh`、`bash scripts/ai-check-bloat.sh`、`bash scripts/ai-gate.sh status`，修好后提交。
3. 报告：接入了哪些文件、冲突怎么处理的、实际跑过哪些验证、还剩哪些事要人决定；并告诉用户各项目通用的个人偏好放 `~/.ai-harness/PREFERENCES.md`。脚手架是本次克隆到临时目录的，结束前删除这份克隆；用户给的本机路径不删。

用户负责架构、权限和阈值这类必须由人取舍的事；AI 负责执行、写项目文档和验证。之后各个 AI 工具都靠项目里的 `AGENTS.md`、Spec、活文档和 Git 接力。
