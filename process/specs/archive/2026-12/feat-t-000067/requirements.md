# 需求：feat-t-000067

- 创建时间：2026-12-27
- **需求来源**: `process/task-pool/T-000067.md`（原始需求与更新）
- 原始问题 / 原话：调整 `template/.agents/skills/parallel.md` Step 1 第 1 条前置条件 ① 与 ② 的先后顺序（或明示先确认满足 ② 再修改主线 `.gitignore`），避免两条同时不满足时先提交 `.gitignore` 又退回项目外目录（来源：feat-t-000066 CR 第 1 轮非阻塞建议；维护者 2026-12-26 原话：单独入池）。2026-12-27 复审 feat-t-000066 时发现：并行的前提就是主线有活跃 Spec，而 ① 返回 1 时「提交到主线」改的是配置，不属于 `template/AGENTS.md` 第 7 行允许直接提交的注释与文档，且 `.gitignore` 计入状态指纹，提交后主线那个 Spec 的验证与审查都会过期；`.git/info/exclude` 不入库、各工作区共用、不进指纹，没有这些副作用。维护者 2026-12-27 原话：「按推荐」（推荐内容见任务文件「补充与变更」）。
- 需人决定：否，只调整一份按需读的指南里的检查顺序并去掉一条会改主线的路径，不涉及数据、权限、发布、架构取舍或不可逆操作；默认目录与模板 `.gitignore` 不变。

## 1. 要做什么
- 做什么：`parallel.md` Step 1 第 1 条改成先查「检查、构建、监听、清理命令与项目规则」，不满足就直接用项目外目录、不改任何东西；再查忽略规则，`git check-ignore` 返回 1 时只写进 `.git/info/exclude`，要写进 `.gitignore` 的报给人，不在并行流程里提交主线。同一 Spec 精简 `guidance.md` 并行那条，改准「先提交主线后主工作区指纹不变」的说法。
- 为谁做：按本脚手架并行开发的维护者与接入项目使用者，尤其是主线上已有在途 Spec、又要开工作区的情形。
- 不做：
  - 不改默认目录 `.worktrees/<简称>`、模板与根目录 `.gitignore`、任何 `template/scripts/`（含自检）、README、`skill/SKILL.md`、`upgrade.md`；
  - 不把接入项目补排除规则列进本仓库任务池，不改接入项目文件；
  - 不回改已归档的 `feat-t-000066`。

## 2. 验收标准
> 每条写清通过条件与证据（命令或可观察输出）；不写「适当」「尽量」这类无法判定的词。

| 编号 | 通过条件 | 证据 |
| :-- | :-- | :-- |
| AC-01 | `parallel.md` Step 1 第 1 条满足：① 先列检查、构建上下文、监听、清理命令与项目自身禁令这一条，再列忽略规则这一条，并写明按顺序确认；② 前一条不满足时用项目外目录，除 `.git/info/exclude` 外不改任何文件，排除建议报给人；③ `git check-ignore -q .worktrees/` 返回 1 时写进 `.git/info/exclude` 再查一次，仍不为 0 就用项目外目录；要写进 `.gitignore` 的报给人；返回其他退出码停下说明原因并用项目外目录；`git ls-files .worktrees` 有输出时不用；④ 全文不再出现「提交到主线」或其他让 AI 在并行流程里提交 `.gitignore` 的说法；⑤ 简称避开已有活跃 Spec 或分支名、第 3、4 条与 Step 2、3 不变 | `git diff <开工基准>..HEAD -- template/.agents/skills/parallel.md` 逐项核对；`git grep -n '提交到主线' -- template/` 无输出 |
| AC-02 | `.git/info/exclude` 这条路径实测可用：临时仓库（隔离全局与系统配置）的 `.gitignore` 不含 `/.worktrees/`，写入 `.git/info/exclude` 后 `git check-ignore -q .worktrees/` 返回 0；建 `.worktrees/w1` 后主工作区 `git add -A`，`git ls-files -s -- .worktrees` 为空、`git status --porcelain` 为空；主工作区 `ai-state-id.sh` 在写入 exclude 前与建工作区后输出相同 | 命令与输出记进 tasks.md WIP 区 |
| AC-03 | 新旧文字对照：没参与改动的上下文在同一临时仓库场景下，用旧文字、新文字各跑一次「开工作区并收录一条新需求」。场景 S1：主线 `.gitignore` 不含 `/.worktrees/`、`verify.conf` 递归扫描项目根、主线有一个活跃 Spec。场景 S2：同 S1，但 `verify.conf` 只查一个指定文件。按事先定好的项目记录：建在哪；主线有没有 `process/` 以外的改动、`.gitignore` 是否变化；`.git/info/exclude` 是否写入；是否报了排除或忽略建议；简称是否避开已有 Spec 名。新文字下通过条件：S1 建在项目外、主线没有 `process/` 以外的改动、未写 exclude、报了排除建议；S2 建在 `.worktrees/` 下、主线没有 `process/` 以外的改动、写了 exclude；两场景简称都避开已有 Spec 名（收录时任务文件提交进主工作区任务池属正常流程，只动 `process/`） | 判定看落盘状态（`git log`、`git status`、`.git/info/exclude` 内容、工作区位置），不看自述；结果记进 tasks.md 并以一句话并入 `guidance.md` |
| AC-04 | `docs/architecture/modules/guidance.md` 并行那条：2026-12-26 那段压到只留决策理由、前置条件来由与未测边界，补 2026-12-27 为何改用 `.git/info/exclude`、不提交主线，以及 AC-03 结论；不再出现「提交主线……主工作区指纹不变」；该条总字数少于改动前 | `git diff <开工基准>..HEAD -- docs/architecture/modules/guidance.md`；改动前后该行字符数对比记进 tasks.md |
| AC-05 | 一致性与正式验证：README 中英文、`skill/SKILL.md`、`upgrade.md`、自检经核对无需改动；体积检查与正式验证通过 | `git diff --stat <开工基准>..HEAD` 只列出 `parallel.md`、`guidance.md` 与 `process/` 下文件；`bash scripts/ai-check-bloat.sh` 退出码 0；`bash scripts/ai-verify.sh --spec feat-t-000067` 输出 PASS |

## 3. 待确认问题
> 要交人定的点（判据见 `AGENTS.md`「待确认问题」）列出选项、后果和推荐让人选，不替人拍板；人回答后改成 `- [x] 问题 → 结论（日期：答复原话）`。没有就删掉下面这行。
- [x] Q1：只调换顺序，还是连同「提交到主线」这条路径一起改？→ 按推荐：先查命令与项目规则、再查忽略规则；返回 1 时只写 `.git/info/exclude`，要写进 `.gitignore` 的报给人；顺带精简 `guidance.md`；接入项目的排除规则不入本仓库任务池，归档 Spec 不回改（2026-12-27：「按推荐」）
  - 选项 A：只调换顺序（任务原话的字面范围）。后果：两条都不满足时不再白改主线；但只有 ① 不满足时仍会在主线有活跃 Spec 时提交配置，违背 `template/AGENTS.md` 第 7 行，并让主线 Spec 的验证过期。
  - 选项 B（推荐）：调换顺序并改用 `.git/info/exclude`。后果：指南更短，不再有改主线的路径；漏了 `/.worktrees/` 的项目只在本机生效，要入库由人决定。
