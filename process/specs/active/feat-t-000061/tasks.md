# 任务与接力：feat-t-000061

> 门禁状态以 `bash scripts/ai-gate.sh status feat-t-000061` 为准；`.gates` 由脚本维护，禁止手改。

## 1. 方案
- 思路：6 条候选和那条记忆例外逐条处理；脚本只动两处（任务池的锁换一种建法，漏判的布局换一个判定条件），其余是说明和自检。
  1. 任务池的锁（`template/scripts/ai-task-pool.sh` 的 `lock_pool`）。从 `mkdir .lock` 换成 bash 自己排他创建的文件：`(set -o noclobber; echo $$ >.lock)`，和 `ai-verify.sh` 的验证锁同一个办法；放锁从 `rmdir` 换成 `rm -f`。
     - 为什么：2026-11-28 实测，8 个进程同时抢同一个名字。WSL（Ubuntu，`mkdir (uutils coreutils) 0.8.0`）在 Linux 文件系统上 200 轮里有 51 轮被不止一个进程抢到，在 Windows 盘的目录上 100 轮里 100 轮；换成 noclobber 写文件，两处都是 0。Git Bash（GNU coreutils 8.32）两种办法都是 0。
     - 撞锁仍然当场挡回，提示一个字不改；建不出锁时仍用「另建一个本进程专用的目录」来分辨是撞锁还是写不进去（feat-t-000060 定的，试探不需要排他）。
     - 新旧脚本混用时仍互斥：`.lock` 无论是旧脚本建的目录还是新脚本建的文件，另一边都建不出来。旧脚本异常中断留下的目录锁，提示里本来就写着核实后移除。
     - 没选的办法：给 `mkdir` 的结果再核对一次主人（要多几行，还是有空档）；在 README 写明 WSL 下不要并发收录（并行功能恰恰会并发收录）。
  2. 漏判的布局（`template/scripts/ai-config.sh` 的 `wt_list`）。判定从「清单里没有 `bare` 一行，且第一项里有 `.git`」换成一个条件：第一项里装着脚手架（有 `scripts/ai-task-pool.sh`）。
     - 为什么换而不是再加条件：`--separate-git-dir` 指到名叫 `.git` 的目录时，第一项是那个目录的上层，里面有 `.git`、清单里也没有 `bare`，Git 自己的信息分不出它不是放代码的地方。「主工作区里得有脚手架」是这些布局的共同点：裸仓库目录、Git 目录、Git 目录的上层里都没有脚本。一个条件换掉两个，feat-t-000060 审查说的「`bare` 那个条件没有断言守着」也一起没了。
     - 连带的变化：普通布局里，主工作区当前检出的提交里没有脚手架时（比如脚手架只装在一条还没合入的分支上），别的工作区也各管各的，不往主工作区写任务文件。这和已定的做法是同一个意思：清单第一项当不了主工作区，就不认多个工作区。
     - 这条规则对六种特殊布局和普通布局的效果，实现后用对照实验核对（AC-03），现在是推断。
  3. 说明。
     - `template/.agents/skills/upgrade.md` 第 1 步：补上特殊布局下各工作区各管各的；「先确认它的任务文件在主工作区的任务池里」后面写明怎么看（主工作区的 `process/task-pool/` 里有没有那个任务文件）。后一处是 feat-t-000059 升级演练的会话指出的。改了这个文件，按本仓库 `AGENTS.md` 要让没参与改动的上下文照它实际升级一次。
     - `README.md` 两处、`README.en.md` 一处「任务池全仓库只有主工作区那一份」：`README.md`「安全与局限」加一条，写明哪些布局不认多个工作区；正文三处不逐句加限定，免得每句都带括号。
     - `template/.agents/skills/parallel.md`「原则」里那句「下面的步骤不适用」后面补「不该等的需求照常排队」。
     - `docs/architecture/modules/template-mechanism.md`：「为什么任务池用目录锁」改成现在的建法和实测数字；特殊布局那条改成新的判定和连带的变化；「已知而不处理的」那条里的括号补「压缩合并除外」。
     - `docs/architecture/modules/guidance.md`：「回复里都说按这句话定了范围内的点」改成「它们认为在范围内的点」。
  4. 自检（`template/scripts/harness-selftest.sh`）。
     - 任务池锁的用例随新的建法调整：模拟「写不进去」要先有一把锁（建锁那一步现在是 bash 内建的重定向，假的 `mkdir` 拦不到它），再让试探失败；feat-t-000060 加的「只有锁建不出来、事后又看不到锁」那条模拟不出来了，删掉，改由 AC-01、AC-02 的并发实验核对。加一条「收录之后不留锁」。
     - 新增「主工作区里没装脚手架」的用例。
     - 现有的裸仓库和 `--separate-git-dir` 用例不动，它们和新用例一起守着 `wt_list` 的那个条件。
  5. `MEMORY.md` 第 1 条补例外（维护者当面定的）。
- 改动文件：`template/scripts/ai-task-pool.sh`、`template/scripts/ai-config.sh`、`template/scripts/harness-selftest.sh`、`template/.agents/skills/upgrade.md`、`template/.agents/skills/parallel.md`、`README.md`、`README.en.md`、`docs/architecture/modules/template-mechanism.md`、`docs/architecture/modules/guidance.md`、`MEMORY.md`。
- 影响与风险：
  - `.lock` 的调用方（`grep -n '\.lock' template/scripts/*.sh`）：`ai-task-pool.sh` 的 `lock_pool`、`cleanup_lock`；自检里用 `mkdir …/.lock` 模拟「锁被持着」的几处，新建法下目录占着名字同样建不出文件，这些用例的意思不变。说明里只有活文档那一条提到目录锁。
  - 任务池里多出来的是一个 `.lock` 文件而不是目录：`pending_rows`、`list`、编号都只看 `T-*.md`，不受影响；Git 不跟踪它是因为它只存在于命令运行的那一小段时间。
  - `wt_list` 的调用方和 feat-t-000060 相同（`worktrees`、`branch_wt`），一处判定管住全部。只有一个工作区时第一项就是当前目录，脚本正是从它的 `scripts/` 里跑起来的，条件必然成立；不在 Git 仓库里时仍然没有输出。
  - 本仓库自己：根目录的 `scripts/ai-task-pool.sh` 是转发脚本，条件成立。
  - 性能：两处都不多起进程。
  - 不兼容的地方：feat-t-000060（已推送到主线，没有打 tag、没有发版）在「主工作区没装脚手架」的普通布局下，会把任务文件写进主工作区；没有项目装过那一版，不写迁移。

## 2. 任务
> 每次只做一个 `[ ]`；完成后先验证，再勾 `[x]` 并提交。
- [x] Task 1：脚本两处（任务池的锁、`wt_list` 的判定）
  - 对应验收：AC-01、AC-02、AC-03、AC-07
  - 涉及文件：`template/scripts/ai-task-pool.sh`、`template/scripts/ai-config.sh`
  - 验证：`bash -n`；并发收录实验（WSL 两处、Git Bash，和改动前的对照）；六种特殊布局加普通布局的对照；28 次调用的对照；净增行数
- [x] Task 2：自检
  - 对应验收：AC-04
  - 涉及文件：`template/scripts/harness-selftest.sh`
  - 验证：自检在 Git Bash、`LC_ALL=C`、WSL 下都是 0 失败；把 `wt_list` 的条件去掉再跑，记下失败的断言
- [x] Task 3：说明
  - 对应验收：AC-05（升级演练除外）
  - 涉及文件：`template/.agents/skills/upgrade.md`、`template/.agents/skills/parallel.md`、`README.md`、`README.en.md`、`docs/architecture/modules/template-mechanism.md`、`docs/architecture/modules/guidance.md`
  - 验证：验收表里的 `grep` 和 `wc -l`；`skill/SKILL.md` 核对；自检仍全过
- [x] Task 4：记忆、升级演练和整体验收
  - 对应验收：AC-05（升级演练）、AC-06、AC-07
  - 涉及文件：`MEMORY.md`
  - 验证：`grep`、`bash scripts/ai-check-bloat.sh`；没参与改动的上下文在临时目录里照 `upgrade.md` 升级一次，升级后自检通过；AC-07 的三条命令

## 3. 发现但不碰
> 范围外的问题只记录：位置 / 现象 / 建议归属。
- `template/.agents/skills/upgrade.md` / 两次升级演练的会话指出的几处，都是本次改动之前就有的写法：第 1 步「确认本次变化不影响它」没写怎样才算确认；第 4 步没写怎么判断「项目没改过这个文件」（一个会话自己定成去掉 CR 后比哈希）；第 6 步「有测试却只跑 lint」怎么算没写清；第 7 步没写 `.ai-harness/version` 的格式，也没写 `ai-gate.sh status` 显示在途 Spec 被门拦着算不算正常 / 两次演练都做对了，没有被难住 / 候选，项目指南；改它要重做升级演练
- `template/.agents/skills/upgrade.md` 第 1 步 / 这次加完以后是很长的一段，第二次演练的会话说长，并且读不出特殊布局下「合进其余分支」由谁做、什么时候做（它没有合，留给人）/ 本次改动加长的；候选，项目指南，可以拆成两句或挪一部分进 `parallel.md`

## 4. WIP 接力区
> 换工具或换会话前更新；下一个 Agent 先读这里和 `git diff`，不要推倒重写已验证的代码。
- 当前任务：四个任务都做完并提交了；接下来正式验证和独立审查。
- 已完成：Task 4（2026-11-28）。
  - 升级演练做了两次，都是没参与改动的会话（宿主默认模型的 subagent），沙箱是「裸仓库加两个工作区」的布局，装着 `c35b34c` 那版，一个工作区里有在途 Spec。
    - 第一次，升到 `00c2aa7`。升级本身做对了：版本文件改成目标提交，自检「130 项断言，失败 0 项」，工作区干净。但它没有认出特殊布局：把检出主线的那个工作区当成主工作区，引用的是「升级在主工作区做；别的工作区同步主线之后才用上新脚本」，还认为另一个工作区的任务文件「在主工作区任务池里」。当时那句写的是「主工作区是裸仓库…时」。
    - 改了措辞（提交 `46766a9`）：`upgrade.md` 和 `parallel.md` 改成「先看 `git worktree list` 的第一行：它带 `(bare)`，或者不是放着项目文件的目录」，两份 README 也改成能对照的说法。
    - 第二次，新沙箱、新会话，升到 `46766a9`。它写的是「`git worktree list` 第一行带 `(bare)`，属于特殊布局，所以在主工作区升级那几句不适用」，只升级了所在的工作区，另一个没动，并指出要不要让它用新版该问人。版本文件、自检（130 项，失败 0 项）、工作区状态都对。
    - 新旧措辞各只跑了一次。两次会话指出的别的问题记在「发现但不碰」。
  - AC-07（最终）：脚本除自检外新增 5 行、删改 4 行，净增 1 行；`harness/`、`template/harness/`、`template/process/` 没有改动；脚本清单没变；`skill/SKILL.md` 没有要改的。
- 已完成：收录（T-000061，2026-11-28）；requirements.md 和本方案；g1。动手前的实测只有方案第 1 条里的排他性数字。
- 已完成：Task 1 到 Task 3（2026-11-28，起点是 `e809034`，代码、自检、说明都已提交）。
  - AC-01：一个主工作区加三个工作区同时各收录 15 次、跑 8 轮（480 次），改动后报成功的次数都等于任务文件数：Git Bash 245 对 245；WSL 的 Linux 文件系统 160 对 160；WSL 里的 Windows 盘目录 158 对 158。改动前的脚本（`e809034`）在 WSL 里：Linux 文件系统 8 轮成功 150、文件 146；Windows 盘目录 4 轮（240 次）成功 129、文件 104。
  - AC-02：上面改动后的三次实验里「写不进去」都是 0 次，没有别的输出，任务池里没有留下试探用的目录。自检里「锁被持着报另一进程」「建不出锁又试探失败报写不进去」「收录之后不留锁」都通过。
  - AC-03：六种特殊布局（方案里那四种，加 `--separate-git-dir` 指到名叫 `.git` 的目录、`core.worktree` 指到别处），实现后的输出与 `c35b34c` 逐字相同（各 109 行），任务文件只在各工作区自己的任务池里；后两种在 `e809034` 下差 61 行，任务文件写进了 Git 目录的上层目录。普通布局、有多个工作区，与 `e809034` 逐字相同（154 行）。只有一个工作区的 28 次调用与 `c35b34c` 逐字相同。此前的并行场景 54 项、归属边角 23 项实验仍然通过。
  - AC-04：自检打印「130 项断言，失败 0 项」，Git Bash、`LC_ALL=C`、WSL 三处相同（改动前 127 项）。把 `wt_list` 的判定条件去掉再跑，失败 9 项：裸仓库布局 5 项、`--separate-git-dir` 2 项、主工作区没装脚手架 2 项。换回 `e809034` 的两个脚本跑，恰好是「主工作区没装脚手架」那 2 项失败。
  - AC-05（升级演练之外的部分）：各处 `grep` 都命中 1 处；`parallel.md` 仍是 23 行。`skill/SKILL.md` 核对过：没有提到任务池的锁、多个工作区和 WSL，没有要跟着改的句子。
  - AC-06：`MEMORY.md` 第 1 条补了例外，体积检查通过。
  - AC-07（到这一步）：脚本除自检外新增 5 行、删改 4 行，净增 1 行（相对 `c35b34c` 累计 60 行）；`harness/`、`template/harness/`、`template/process/` 没有改动；脚本清单没变。
- 已排除的方案：见方案第 1、2 条里「没选的办法」和「为什么换」。
- 下一步：`bash scripts/ai-verify.sh --spec feat-t-000061` 过 g2 并提交；起独立审查（按 `MEMORY.md`，指定当前最强的模型，只读，基准提交 `e809034`）；「需人决定：否」，关键问题清零后过 g3、归档。主线上这个需求的提交还没有推送，推送要再问维护者。实验脚本在系统临时目录里，重启可能被清掉；并发收录实验的做法写在 AC-01 里，布局对照用的那串命令在 `process/specs/archive/2026-11/feat-t-000060/tasks.md` 的方案里。
