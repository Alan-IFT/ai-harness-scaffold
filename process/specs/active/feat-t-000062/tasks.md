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
- [ ] Task 3：两次升级演练和整体验收
  - 对应验收：AC-04、AC-06
  - 涉及文件：`process/specs/active/feat-t-000062/tasks.md`
  - 验证：两次演练的结果；AC-06 的命令

## 3. 发现但不碰
> 范围外的问题只记录：位置 / 现象 / 建议归属。
- 无

## 4. WIP 接力区
> 换工具或换会话前更新；下一个 Agent 先读这里和 `git diff`，不要推倒重写已验证的代码。
- 当前任务：Task 3（两次升级演练在跑）。
- 已完成：收录（T-000062，2026-11-28，先暂缓，同一天维护者让做）；requirements.md 和本方案；g1。起点是 `9b1ed94`。
- 已完成：Task 1（2026-11-28）。自检加了「任务池的锁不靠 mkdir 排他」一条，打印「133 项断言，失败 0 项」，Git Bash、`LC_ALL=C`、WSL 三处相同（改动前 132 项）。`ai-task-pool.sh` 换回 `e809034` 的版本（`mkdir` 建锁）再跑，失败 2 项：新加的这一条，和它连带的一条（旧脚本当成拿到了锁、多收录了一条任务，后面「挪走以后主工作区不再被它挡住」跟着失败）。
- 已完成：Task 2（2026-11-28）。
  - AC-02：`upgrade.md`、`parallel.md`、`README.md` 里「带 `(bare)`」和「没有 `scripts/ai-task-pool.sh`」各命中 1 处；`parallel.md` 仍是 23 行；`template/AGENTS.md` 没有改动。
  - AC-03：第 1 步拆成总述加两条分支，按字符数量是 121、180、211 字，改动前是单独一行 420 字；三处 `grep` 各命中 1 处。验收表里写的是用 `awk` 量，实际 `awk` 在这里按字节算、量出来的也不是第 1 步，所以改用 Python 按字符逐行量的。别的步骤里超过 300 字的两行（第 5、6 步）是原有的，没有动。
  - AC-05：两处 `grep` 各命中 1 处。
  - AC-06（到这一步）：`template/scripts/` 下除自检外、`harness/`、`template/harness/`、`template/process/`、`skill/` 都没有改动。`skill/SKILL.md` 核对过：它只说升级时读所选版本的升级说明，没有复述第 1 步的内容，不用改。
- 已排除的方案：见 requirements.md「不做」。
- 下一步：`bash scripts/ai-gate.sh pass feat-t-000062 g1`，提交，做 Task 1。本需求归档后要推送并发版（维护者 2026-11-28 明说的，原话在任务文件里）：以往的做法是在归档提交上打带说明的 tag `vX.Y.Z`，再在托管平台上建同名的发布页，正文分「破坏性变更 / 新增 / 其他 / 升级」。
