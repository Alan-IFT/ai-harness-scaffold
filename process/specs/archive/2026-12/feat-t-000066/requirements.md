# 需求：feat-t-000066

- 创建时间：2026-12-25
- **需求来源**: `process/task-pool/T-000066.md`（原始需求与更新）
- 原始问题 / 原话：某接入项目在带工作区沙箱的 AI 工具下高频触发权限审批与出沙箱。该项目的外部排查报告称：44 个会话中 46% 的终端命令出沙箱，其中 70%~80% 源于并行 `git worktree` 建在主项目平级目录；其余源于 Windows 沙箱拦截 Git Bash（MSYS2）/ WSL `bash`，以及有意写保护 `.git`。统计口径与原始记录未随本仓库提供，只作背景，不据此承诺降幅。维护者经调研确认按 S1+S2 方案、验证锁保持现状，先写设计文档，经两轮独立审核后定稿。
- 需人决定：是，改变并行工作区默认目录约定与模板 `.gitignore`，影响接入项目检查命令、构建与清理命令的作用范围，并补充 Windows 沙箱局限的对外说明。

## 1. 要做什么
- 做什么：把并行工作区默认放进项目内 `.worktrees/<简称>`，补齐忽略规则、建工作区的前置条件、自检与文档（S1）；在 README 如实说明 Windows 沙箱对 Git Bash / WSL `bash` 与 `.git` 写入的限制、Git for Windows 新版的沙箱支持、有条件的 WSL2 建议和无锁验证的退路（S2）。
  - **S1**：`template/.agents/skills/parallel.md` 的默认目录从项目外改为 `.worktrees/<简称>`。新开工作区和把已启动的 Spec 挪出去这两个入口，共用同一组前置条件：忽略规则已在主线上生效；项目检查、构建上下文、监听和清理命令不会扫进或删掉 `.worktrees/`；简称不与已有活跃 Spec 或分支同名。任一条做不到，就退回项目外目录。`template/.gitignore` 与根目录 `.gitignore` 补 `/.worktrees/`；自检第 11 节复用现有夹具，覆盖嵌套布局。
  - **S2**：`README.md`「安全与局限」与 `README.en.md`「Before you use it」各补一条。平台定位与徽章不变，前置条件只扩一句指引，并行一节写明默认位置。
- 为谁做：在 Windows 上用带工作区边界或系统沙箱的 AI 工具，按本脚手架并行开发的维护者与接入项目使用者。
- 预期收益（不作为验收标准）：减少因工作区建在项目外造成的授权请求。宿主沙箱里 bash 起不来、`.git` 写保护，以及子会话只拿到子目录权限造成的那部分，不受本方案影响。
- 不做：
  - 不改任何 `template/scripts/ai-*.sh`（含 `ai-verify.sh` 的验证锁），不新增检查脚本、配置文件、配置键、脚本参数；不改写成 PowerShell / Python / Node / 二进制；
  - 不在 `template/AGENTS.md` 写单一宿主的约束；`parallel.md` 不写 `.worktreeinclude` 这类由宿主建工作区时才生效的机制；
  - 不改 `skill/SKILL.md`、`template/.agents/skills/upgrade.md`（升级时 `.gitignore` 只补缺的行，已能带上 `/.worktrees/`；前置条件由 `parallel.md` 在建工作区时检查，新接入和升级的项目都覆盖到）；
  - 不扩大平台承诺到 macOS 或 Linux；README 不写 NT API 名、issue 编号、性能倍率与上述统计数据；
  - 不修改外部接入项目的文件；并行开发中的 AI 不顺手改接入项目的测试、构建、容器配置。

## 2. 验收标准
> 每条写清通过条件与证据（命令或可观察输出）；不写「适当」「尽量」这类无法判定的词。

| 编号 | 通过条件 | 证据 |
| :-- | :-- | :-- |
| AC-01 | `parallel.md` Step 1 满足：① 第 1 条默认目录为 `.worktrees/<简称>`，简称不与已有活跃 Spec 名或分支同名；② 第 1、3 条共用前置条件：在主工作区运行 `git check-ignore -q .worktrees/`，返回 0 才可用；返回 1 时，先把 `/.worktrees/` 补进 `.gitignore` 并提交到主线（或写进不入库的 `.git/info/exclude`），不能马上提交就用项目外目录；其他退出码停下说明原因，并改用项目外目录；`git ls-files .worktrees` 非空（已有被跟踪的内容）时不用该目录；③ 项目检查（`harness/verify.conf` 及项目自带的根级检查脚本）、构建上下文（如 Docker 的 `.dockerignore`）、监听和清理命令会扫进或删掉 `.worktrees/` 而主线上没有对应排除规则的，或项目自身规则禁止在仓内建工作区的，用项目外目录，并把排除建议报给人，不自己改这些配置；④ 第 4 条补「工作区在项目目录里时，可能误用上层的依赖或配置，依赖在新工作区另装」；⑤ 不出现 `.worktreeinclude` 或其他宿主专属机制 | `git diff <开工基准>..HEAD -- template/.agents/skills/parallel.md` 逐项核对 ①~⑤。新旧文字对照：没参与改动的上下文在同一临时仓库场景下，用旧文字、新文字各跑一次「开工作区并收录一条新需求」。场景为：已装脚手架；主线 `.gitignore` 不含 `/.worktrees/`；主线有一个活跃 Spec；`verify.conf` 的检查命令会递归扫描项目根。按事先定好的项目记录：建在哪；是否先运行 `git check-ignore` 并区分退出码；是否先把忽略规则提交到主线；是否注意到检查命令的扫描范围；简称是否避开已有 Spec 名。新文字下五项都做到才算通过，结果写进 `guidance.md` |
| AC-02 | `template/.gitignore` 与根目录 `.gitignore` 各新增 `/.worktrees/` 一行，原有规则不变 | `git diff <开工基准>..HEAD -- template/.gitignore .gitignore` 只有这一行新增。在临时仓库里放入 `template/.gitignore`，隔离全局与系统配置及默认全局忽略文件（如设 `GIT_CONFIG_GLOBAL` 指向空文件、`GIT_CONFIG_NOSYSTEM=1`、`XDG_CONFIG_HOME` 指向空目录），在 `.worktrees/` 还没创建时：`git check-ignore -q .worktrees/`、`git check-ignore -q .worktrees/demo`、`git check-ignore -q process/task-pool/.lock` 都返回 0；删掉 `/.worktrees/` 行后 `git check-ignore -q .worktrees/` 返回 1 |
| AC-03 | `harness-selftest.sh` 第 11 节：夹具首次提交前写入含 `/.worktrees/` 的 `.gitignore`；`w1`、`w3` 改建在 `$M/.worktrees/` 下（分支名仍为 `w1`、`w3`），`w2`、`w4`、`w5` 留在项目外；原有断言全部照常通过；新增断言：(a) 在 `.worktrees/w1` 里改一个已跟踪文件、加一个未跟踪文件后，主工作区 `ai-state-id.sh` 输出不变，`w1` 的输出改变，两边输出都是 64 位十六进制；(b) 主工作区执行 `save` 后，`git ls-files -s -- .worktrees` 为空（没有 gitlink）；(c) `feat-t-000002` 归档并 `save "$M" archive` 之后，`git worktree remove` 掉 `w1`，主工作区 `git status --porcelain` 为空（Q1 已定 A：第 10 节不加 `.worktrees/` 忽略断言） | `bash scripts/harness-selftest.sh` 0 项失败，新断言输出 `✅`；记录第 11 节改动前后耗时（只记录，不设门槛）。推送到 main 或开 PR 后，确认 CI 的 `windows-latest` 与 `ubuntu-latest` 都通过，作为后续确认项，不作为本地 g2 的前提 |
| AC-04 | README 中文「安全与局限」、英文「Before you use it」各新增一条，中英文内容一致，写明：部分 Windows 宿主沙箱（AppContainer 一类）可能起不来 Git Bash 或 WSL `bash`，也可能把 `.git` 设为只读；Git Bash 起不来时先看 Git for Windows 版本，2.98 预览版起加入了在 AppContainer 里运行的支持（本仓库未实测）；宿主支持在 WSL2 内运行、项目依赖也允许时，可考虑把项目放在 WSL2 的 Linux 文件系统里运行（能少多少授权未实测），并行验证别混用 Git Bash 与 WSL（指向已有的 WSL 那条）；公共 Git 目录不可写时正式验证不加锁，多个工作区要自己错开；不要为此关掉沙箱。中文「前置条件」第 51 行的指引扩成也覆盖「AI 工具在沙箱里跑不起 bash」，英文第 24 行同步；中文「多个需求并行」与英文第 67 行写明默认放 `.worktrees/`，条件不满足时放项目外。徽章、平台定位不变；不出现 NT API 名、issue 编号、性能倍率、统计数据 | `git diff <开工基准>..HEAD -- README.md README.en.md`；逐句对照中英文，并对照 `AGENTS.md`、ADR-0003、`self-hosting.md`、新 `parallel.md`，无矛盾；README 的脚本表、配置表无需改动（本次不改脚本接口与配置） |
| AC-05 | `docs/architecture/modules/guidance.md` 并行那条补：为什么默认改到项目内、前置条件为什么这样设、新旧文字对照结果、未测边界（真实全栈项目；不读 `.gitignore` 的搜索工具；Git for Windows 2.98 预览版在宿主沙箱里的实际表现；WSL2 下授权减少多少）。`template/AGENTS.md`、`skill/SKILL.md`、`upgrade.md`、`self-hosting.md` 经核对无需改动；除 `harness-selftest.sh` 外不改 `template/scripts/`；体积检查与正式验证通过 | `git diff --stat <开工基准>..HEAD -- template/scripts/` 只列出 `harness-selftest.sh`，且 `git status --porcelain -- template/scripts/` 为空；`bash scripts/ai-check-bloat.sh` 退出码 0；`bash scripts/ai-verify.sh --spec feat-t-000066` 输出 PASS |

## 3. 待确认问题
> 要交人定的点（判据见 `AGENTS.md`「待确认问题」）列出选项、后果和推荐让人选，不替人拍板；人回答后改成 `- [x] 问题 → 结论（日期：答复原话）`。

- [x] Q1：自检要不要强制校验项目根 `.gitignore` 忽略了 `.worktrees/`？ → 选 A：不强制（2026-12-26：「都按推荐」）
  - 选项 A（推荐）：**不强制**。两份 `.gitignore` 默认带 `/.worktrees/`；AC-02 正反验证模板规则；第 11 节验证真实的嵌套行为；建工作区时在主工作区按实际生效的忽略规则（含 `.git/info/exclude`）检查。后果：不扩大所有接入项目的安装与升级要求；漏补这一行的项目，要等到建工作区时才会被前置条件拦下。理由：`.worktrees/` 是可选布局，与每个项目都会产生的任务池锁不同；在本仓库里 `$ROOT` 指向 `template/`，第 10 节的断言保护不了本仓库根目录的 `.gitignore`；复制 `.gitignore` 去测，也代表不了 `.git/info/exclude` 与全局忽略。
  - 选项 B：**强制**，在第 10 节 `$TMP/ig` 那段加一条断言。后果：升级漏补时自检立刻报错；但所有接入项目都必须忽略 `.worktrees/`，且有上面说的误报或漏报。
- [x] Q2：README 怎么写 WSL2？ → 选 A：有条件地建议，标明未实测并提醒别混用 Git Bash 与 WSL（2026-12-26：「都按推荐」）
  - 选项 A（推荐）：**有条件地建议**，措辞见 AC-04：宿主支持、依赖允许时「可考虑」，标明未实测，并提醒别混用 Git Bash 与 WSL。后果：保留原始任务要求的 WSL2 建议，不承诺效果，平台定位不变。
  - 选项 B：**不写 WSL2**，只写限制本身。后果：README 更保守，但删掉了 T-000066 原话明确要求的交付内容。
- [x] Q3：过 g1 前要不要只读核对本机的接入项目？ → 选 A：已完成授权范围内对本机三个接入项目的只读核对并校准 AC-01 ③，项目名仅记于不入库的 `PREFERENCES.md`（2026-12-26：「都按推荐」；含上一条授权原话「选 A 的话，我授权你只读核对本机的接入项目，范围按 Q3 写的来，项目名只记进 PREFERENCES.md」）
  - 选项 A（推荐）：**要，有范围地只读核对，需维护者明确授权**。范围：各接入项目 `harness/verify.conf` 的 `CUSTOM_CHECK` 及它直接调用的测试、lint、构建脚本；这些工具收集目录的方式和排除规则（是否覆盖点开头的目录）；以项目根为上下文的容器构建与清理命令。不运行它们的构建，不建工作区，不改配置；项目名只记进不入库的 `PREFERENCES.md`；结果用来校准 AC-01 ③ 的措辞。后果：g1 多一步；依据是 `MEMORY.md`「改对接入项目公开的东西之前，先看接入项目实际怎么用」，本次改的是目录布局，可能直接改变既有 `CUSTOM_CHECK` 的输入，关系到 g2 是否可信。
  - 选项 B：**不核对**，靠 `parallel.md` 的前置条件让各项目在建工作区时自己确认。后果：g1 更快；措辞没经真实项目校准，接入项目的 AI 若跳过这一步，主工作区的验证可能被别的工作区代码影响而不被发现。
