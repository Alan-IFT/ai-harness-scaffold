# 任务与接力：feat-t-000062

> 门禁状态以 `bash scripts/ai-gate.sh status feat-t-000062` 为准；`.gates` 由脚本维护，禁止手改。

## 1. 方案
- 思路：只动自检和说明。候选逐条处理，说明里凡是教 AI 判断的地方都换成能照着核对的写法。
  1. 自检（`template/scripts/harness-selftest.sh`）：在「锁是文件时同样挡回」后面加一条。PATH 里放一个对任务池的 `.lock` 总是返回成功的假 `mkdir`，任务池里留着一把文件锁，再收录一条：现在的脚本建锁不经过 `mkdir`，仍报「另一进程」；用 `mkdir` 建锁的旧脚本会当成拿到了锁、照常收录。做法是 feat-t-000061 的审查者给的。
  2. `template/.agents/skills/upgrade.md` 第 1 步拆成一句总述加两条分支：
     - 总述：先提交；有在途 Spec 先归档，归档不了的可以带着升级，升级不动 `process/`，但它已有的验证会过期，升级后重跑验证和审查。有多个工作区时先看 `git worktree list` 的第一行。
     - 普通布局（第一行是放着项目文件、装着脚手架的目录）：原来那几句不变，只是挪进这一条。
     - 特殊布局（第一行带 `(bare)`，或那个目录里没有 `scripts/ai-task-pool.sh`）：各工作区各管各的；在人让升级的那个工作区里升级，别的工作区要不要跟着用新版、怎么跟，问人。原来写的是「在每个要用新版的工作区里各自升级，或升级一处后合进其余分支」，第二次演练的会话读不出由谁做、什么时候做。
     - 「已有的验证会过期」的依据：状态指纹全仓计算，脚本属于仓库内容，升级换了脚本，指纹就变（v2.2.0 的发版说明里也写了升级后要重跑验证）。
  3. `upgrade.md` 第 7 步补半句：`ai-gate.sh status` 能正常运行、没有报错就行，在途 Spec 停在哪道门不算问题。
  4. `template/.agents/skills/parallel.md`「原则」、`README.md`「安全与局限」、`README.en.md`：判定换成脚本的那两条。`README.md`「接力与经验积累」那句后面加半句指过去。
- 改动文件：`template/scripts/harness-selftest.sh`、`template/.agents/skills/upgrade.md`、`template/.agents/skills/parallel.md`、`README.md`、`README.en.md`。
- 影响与风险：
  - 脚本的行为不变，只多一条自检断言；新断言用的假 `mkdir` 放在单独的目录里，不影响前后别的用例。
  - 升级说明是接入项目的 AI 升级时照着做的东西，改了要让没参与改动的上下文实际升级一次（本仓库 `AGENTS.md`）。这次改的是第 1 步的结构，所以普通布局和特殊布局各演练一次。
  - 新写法的效果只能靠演练看，各跑一次，不代表稳定。
  - `skill/SKILL.md`：接入说明不讲升级第 1 步的内容，核对一次有没有要跟着改的句子。

## 2. 任务
> 每次只做一个 `[ ]`；完成后先验证，再勾 `[x]` 并提交。
- [x] Task 1：自检加一条断言
  - 对应验收：AC-01、AC-06
  - 涉及文件：`template/scripts/harness-selftest.sh`
  - 验证：自检在 Git Bash、`LC_ALL=C`、WSL 下都是 0 失败；`ai-task-pool.sh` 换回 `e809034` 的版本再跑，记下失败的断言
- [x] Task 2：升级说明、并行指南、README
  - 对应验收：AC-02、AC-03、AC-05、AC-06
  - 涉及文件：`template/.agents/skills/upgrade.md`、`template/.agents/skills/parallel.md`、`README.md`、`README.en.md`
  - 验证：验收表里的 `grep`、`wc -l`、`awk`；`skill/SKILL.md` 核对；自检仍全过
- [x] Task 3：两次升级演练和整体验收
  - 对应验收：AC-04、AC-06
  - 涉及文件：`process/specs/active/feat-t-000062/tasks.md`
  - 验证：两次演练的结果；AC-06 的命令

## 3. 发现但不碰
> 范围外的问题只记录：位置 / 现象 / 建议归属。
- `template/.agents/skills/upgrade.md` 第 5 步「`.gitignore` 和 `.gitattributes` 只补缺的行」/ 模板里是把一行改了（`process/task-pool/.lock/` 去掉结尾斜杠），不是新增一行；两次演练一次补了新行、旧行留着，一次把旧行原地换掉，两种做法升级后都正常 / 候选，项目指南；真有项目因此出错再写明
- `template/.agents/skills/upgrade.md` 第 6 步 / 检查命令只查一个文件非空、项目又没有测试时，两次演练的会话都没有把它提给人（一次说是示例项目，一次说没有测试所以不在「有测试却只跑 lint」之列）/ 原有的写法，本次没动；候选，项目指南
- `template/.agents/skills/upgrade.md` 第 1 步「升级后重跑验证和审查」/ 没写由谁做、算不算升级的一部分；审查者演练里的会话是先提交升级，再重跑验证、单独提交，审查留给独立上下文，做对了 / 审查第 1 轮的建议 2；候选，补半句「升级提交之后，按平时的流程」
- `template/.agents/skills/upgrade.md`、`template/.agents/skills/parallel.md`、`README.md`、`README.en.md` 里的「看 `git worktree list` 的第一行」/ 路径带中文时这一行是转义过的（引号加八进制），「那个目录」要自己还原；脚本读的是 `--porcelain`，判定不受影响；AI 会不会被难住没测 / 审查第 1 轮的建议 3；候选，可以改成看 `git worktree list --porcelain` 的第一段

## 4. WIP 接力区
> 换工具或换会话前更新；下一个 Agent 先读这里和 `git diff`，不要推倒重写已验证的代码。
- 当前任务：无。两轮审查后关键问题 0，g3 已过，归档；之后推送并发版。
- 已完成：改完那句之后重做了一次升级演练（没参与改动的会话，宿主默认模型）：沙箱从 v2.2.0 起步，普通布局加一个同名分支的工作区，点名升到 `e1bf6a3`。它覆盖了 13 个机制文件，其中有 `process/specs/_templates/requirements.md`，新增 `parallel.md`，补了 `.gitignore` 的新行；在途 Spec 的文件没动；版本文件是目标提交，自检「133 项断言，失败 0 项」，工作区干净。它没有被「升级不动它的文件」带偏。
- 已完成：重新验证 PASS（state `584181b1…`）、g2 重过；审查第 2 轮（另一位没参与第 1 轮的只读 subagent，Fable 5.2，只核对改过的那一句）：关键问题 0；新增的一条建议是上面这次演练当时还没有记录，现在已记。
- 已完成：正式验证 PASS、过 g2（2026-11-28）；独立审查第 1 轮（没参与的只读 subagent，Fable 5.2）：关键问题 0，改进建议 3，报告原文在 `review.md`。
- 审查之后改的（回退了 g2）：建议 1 指出，第 1 步里本次新写的「升级不动 `process/`」和同一份说明对不上：第 4 步要覆盖 `process/specs/_templates/` 下的模板，第 5 步的例外还会移动任务文件；从 v2.2.0 升上来的项目，模板确实有变化。这是新写的内容与事实不符，按 `MEMORY.md` 第 1 条的例外当场改成「升级不动它的文件」。前两次演练从 `c35b34c` 起步，那里到现在模板没有变化，所以碰不到这一处。建议 2、3 记在「发现但不碰」。
- 已完成：Task 3（2026-11-28）。两次升级演练，都是没参与改动的会话（宿主默认模型的 subagent），沙箱装着 `c35b34c` 那版，点名升到 `697ac94`（改完说明之后的提交）。
  - 裸仓库加两个工作区：它写的是「`git worktree list` 第一行是 `notes.git (bare)`，按新版的 bare 分支处理」，只在所在的工作区里升级，另一个工作区没动，并把要问人的话原样写了出来（要不要跟着用新版、各自升级还是把分支合过去）。版本文件是目标提交，自检「133 项断言，失败 0 项」，工作区干净。
  - 普通布局加一个同名分支的工作区（里面有在途 Spec）：它写的是「第一行是 `notes`，不是 bare，里面有 `scripts/ai-task-pool.sh`，所以升级就在这里做」，核对了那个工作区的任务文件在主工作区的任务池里，没有动那个工作区；第 5 步补上了 `.gitignore` 的新行。版本文件、自检（133 项，失败 0 项）、工作区状态都对。
  - 两次都按新版第 1 步的两条分支走对了，各只跑了一次。它们指出的别的地方记在「发现但不碰」。
  - AC-06（最终）：`git diff --stat 9b1ed94 -- template/scripts ':(exclude)template/scripts/harness-selftest.sh' harness template/harness template/process skill` 无输出。
- 已完成：收录（T-000062，2026-11-28，先暂缓，同一天维护者让做）；requirements.md 和本方案；g1。起点是 `9b1ed94`。
- 已完成：Task 1（2026-11-28）。自检加了「任务池的锁不靠 mkdir 排他」一条，打印「133 项断言，失败 0 项」，Git Bash、`LC_ALL=C`、WSL 三处相同（改动前 132 项）。`ai-task-pool.sh` 换回 `e809034` 的版本（`mkdir` 建锁）再跑，失败 2 项：新加的这一条，和它连带的一条（旧脚本当成拿到了锁、多收录了一条任务，后面「挪走以后主工作区不再被它挡住」跟着失败）。
- 已完成：Task 2（2026-11-28）。
  - AC-02：`upgrade.md`、`parallel.md`、`README.md` 里「带 `(bare)`」和「没有 `scripts/ai-task-pool.sh`」各命中 1 处；`parallel.md` 仍是 23 行；`template/AGENTS.md` 没有改动。
  - AC-03：第 1 步拆成总述加两条分支，按字符数量是 121、180、211 字，改动前是单独一行 420 字；三处 `grep` 各命中 1 处。验收表里写的是用 `awk` 量，实际 `awk` 在这里按字节算、量出来的也不是第 1 步，所以改用 Python 按字符逐行量的。别的步骤里超过 300 字的两行（第 5、6 步）是原有的，没有动。
  - AC-05：两处 `grep` 各命中 1 处。
  - AC-06（到这一步）：`template/scripts/` 下除自检外、`harness/`、`template/harness/`、`template/process/`、`skill/` 都没有改动。`skill/SKILL.md` 核对过：它只说升级时读所选版本的升级说明，没有复述第 1 步的内容，不用改。
- 已排除的方案：见 requirements.md「不做」。
- 下一步：`bash scripts/ai-gate.sh pass feat-t-000062 g1`，提交，做 Task 1。本需求归档后要推送并发版（维护者 2026-11-28 明说的，原话在任务文件里）：以往的做法是在归档提交上打带说明的 tag `vX.Y.Z`，再在托管平台上建同名的发布页，正文分「破坏性变更 / 新增 / 其他 / 升级」。
