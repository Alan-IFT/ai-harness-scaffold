# 脚手架升级与降级（由项目 AI 照做，没有命令）

升级和降级是同一套步骤，只是目标版本不同。
脚手架仓库：人给了本机路径就用它；否则把 `https://github.com/Alan-IFT/ai-harness-scaffold.git` 完整克隆到临时目录，不要浅克隆，结束前删除。
1. 先提交项目当前改动。有在途 Spec 先归档；归档不了的可以带着升级：升级不动 `process/`，但它已经做过的验证会过期，升级后重跑验证和审查。项目有多个 Git 工作区时，先看 `git worktree list` 的第一行：
   - 它带 `(bare)`，或者那个目录里没有 `scripts/ai-task-pool.sh`（裸仓库加几个工作区、`--separate-git-dir`、项目本身是子模块这类布局）：脚本不认多个工作区，没有主工作区，各工作区各管各的任务池和归档。只在人让你升级的这个工作区里升级；别的工作区要不要跟着用新版、是各自升级还是把这条分支合过去，问人。
   - 否则第一行就是主工作区，升级在那里做。从支持并行的版本起，别的工作区共用主工作区的任务池，也不能在里面归档（见 `parallel.md`），它们同步主线之后才用上新脚本。别的工作区里有在途 Spec 的，先确认它的任务文件在主工作区的任务池里（看主工作区的 `process/task-pool/` 里有没有它），不在就先合入归档再升级；用别的工作区长期维护不合并的分支、各自走 Spec 的，改用单独的克隆。
2. 选目标版本：人点名了版本就用它；否则先 `git -C <脚手架仓库> fetch --tags`（失败就停下问人），取 `git -C <脚手架仓库> tag --sort=-v:refname` 的第一个；没有 tag 才用 HEAD。用 `git -C <脚手架仓库> rev-parse <版本>^{commit}` 得到目标提交。再读目标版本的本说明（`git -C <脚手架仓库> show <目标提交>:template/.agents/skills/upgrade.md`），与这里不同时按它做；取不到就按这里继续。
3. 防降级：人没点名版本，且 `git -C <脚手架仓库> merge-base --is-ancestor <.ai-harness/version 的 commit> <目标提交>` 不成立时，停下问人：可能是把升级做成了降级，也可能是旧提交已取不到。
4. 比对机制文件：`AGENTS.md`、`CLAUDE.md`、`.ai-harness/LICENSE.md`、`scripts/*.sh`、`.agents/skills/*.md`、`process/specs/_templates/*.md`。逐个与目标版本 `template/` 下的同名文件比对：
   - 项目没改过的直接覆盖（基线是 `git -C <脚手架仓库> show <.ai-harness/version 的 commit>:template/<文件>`，只差换行符的算没改过；取不到就当作改过）；
   - 项目改过的，把新版差异合并进去；
   - 目标版本新增的复制过来；目标版本已删除的删掉，项目改过的先问人。
   - 对照模板全部历史（`git -C <脚手架仓库> log --name-only --format= -- template`）列出项目里仍残留的已退役文件（历史里出现过、目标版本的 `template/` 里已经没有、项目里还在的），交人决定。
5. 不动项目状态：`process/` 下的 Spec 与任务，`MEMORY.md`，`PREFERENCES.md`，`docs/architecture/`，`harness/verify.conf`。例外：`bash scripts/ai-task-pool.sh list` 显示「关联异常」的任务，关联的 Spec 已在 `process/specs/archive/` 下的，把任务文件移进那个归档目录（归档时任务文件随 Spec 走）；找不到 Spec 的交人决定。`harness/redlines.conf` 只由人改；用 `git -C <脚手架仓库> diff <.ai-harness/version 的 commit> <目标提交> -- template/harness/redlines.conf` 查新版的新键或新值，有差异就列给人。`.gitignore` 和 `.gitattributes` 只补缺的行。
6. 复议验证命令：核对 `harness/verify.conf` 的 `CUSTOM_CHECK`。有测试却只跑 lint 或类型检查的，不能证明行为，连同建议的命令交人决定，不要自己改。`CUSTOM_CHECK`、它调用的项目脚本或 `verify.conf` 的注释里还有 `$TARGET_FILE` 的：新版不再提供这个变量，它是空的，按它分派的命令可能落到默认分支，什么都没查就通过。建议换成整项目命令；整项目检查跑不动的，改成按 `$SPEC_NAME`（`ai-verify.sh` 导出的当前 Spec 名）读该 Spec tasks.md 里「涉及文件」行的反引号路径来分派，没有对应检查的文件必须失败。连同建议交人决定，改好之前新版的正式验证不可信。
7. 把 `.ai-harness/version` 的 `commit=` 改为目标提交，运行 `bash scripts/harness-selftest.sh` 与 `bash scripts/ai-gate.sh status`，通过后提交。自检要 0 项失败；`status` 能正常列出来、没有报错就行，在途 Spec 停在哪道门不算问题。
