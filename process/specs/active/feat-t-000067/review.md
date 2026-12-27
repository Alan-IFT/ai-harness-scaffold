# 审查：feat-t-000067

- 审查者：Antigravity 独立 subagent / 继承主会话模型 / 会话 f2b2af00-d010-457e-a534-cb2a5116f21b
- 未参与实现：是
- CR 轮次：1 / 4
- 审查状态：3ffdd64a02e2fee1b8195475653fd6e641bc2f3b7f3783556eaec7ead8000a63
- 审查范围：36bc227...HEAD + 工作区（工作区、暂存区均无改动，无未跟踪文件）

## 结论
- 关键问题：0
- 改进建议：4
- 人工决定：不适用
- 决策来源：不适用（需人决定：否）

## 关键问题
无

## 改进建议
1. `docs/architecture/modules/guidance.md:19`「走到并行时主线必有活跃 Spec」与事实不符：在工作区里收录启动的 Spec（`template/.agents/skills/parallel.md:10`）只在它的分支上，主线上的 Spec 归档后、别的工作区仍在做时再开并行，主线上就没有活跃 Spec。结论本身不受影响：`.gitignore` 是配置，本来就不在 `template/AGENTS.md:7` 的放行范围内，而且提交后别的线合入主线时验证照样过期。建议改成「主线通常有活跃 Spec」，或把理由改写成「配置不在放行范围内，且会让在途 Spec 的验证过期」。这句是本次新写且与事实不符，按 `MEMORY.md` 第一条的例外当场改。
2. `template/.agents/skills/parallel.md:9`「返回其他退出码时停下说明原因。」没有像旧文字那样接「并改用项目外目录」。AC-01 ③ 字面要求这一句，现在只能靠第 7 行的总句（「有一条不满足就放项目外」）推出来；「停下」也可能被读成中止并行、等人答复。建议补上「，改用项目外目录」。
3. `docs/architecture/modules/guidance.md:19` 说「前置条件各对应一条失败路径」，后面只列了 gitlink、扫进或删掉、同名分支归属，没有交代 `git ls-files .worktrees` 有输出时不用（已跟踪内容）和项目自身禁令这两条的来由。建议补半句，或把「各对应」改成「主要对应」。
4. `process/task-pool/T-000067.md:12`「先查 ②……再查 ①」用的是改动前的编号，和改动后 `parallel.md:8-9` 的 ①（命令与项目规则）、②（忽略规则）正好相反，后来对照的人容易看混。可选：在 tasks.md 或归档说明里注明这里的编号指改动前的文字。

## 证据
- 验证：verification.md result: PASS / state: 3ffdd64a…8000a63；在审查时的 HEAD 上，`bash scripts/ai-state-id.sh` 的输出与它相同；`ai-gate.sh status` 显示 g1、g2 已过，只缺 review.md；`bash scripts/ai-check-bloat.sh` 退出码 0。
- AC-01：`git diff 36bc227..HEAD -- template/.agents/skills/parallel.md` 只改了第 7~9 行。顺序是 ① 命令/构建/监听/清理/项目禁令、② `check-ignore`；写了「按顺序确认」和「除 `.git/info/exclude` 外不为此改任何文件」；返回 1 时写 exclude 后再查一次，要写进 `.gitignore` 的报给人；`ls-files` 有输出时不用；简称规则和第 2~4 条、Step 2、Step 3 不变。`git grep -n '提交到主线' -- template/` 无输出。其他退出码那一条见建议 2。
- AC-02：在隔离临时仓自己复现（`GIT_CONFIG_NOSYSTEM=1`、空的 `GIT_CONFIG_GLOBAL` 与 `XDG_CONFIG_HOME`，`.gitignore` 取模板并删去 `/.worktrees/`，脚本 `scratch/ac02.sh`）：`check-ignore` 写入前返回 1、写入后返回 0；建 `.worktrees/w1` 并在里面改已跟踪文件、加未跟踪文件后，主工作区 `git add -A`，`ls-files -s -- .worktrees` 和 `status --porcelain` 都为空；`ai-state-id.sh` 三次输出相同（6bde513f…）。在工作区内新建 `.worktrees/zz/f` 后，`status` 不显示它，`check-ignore` 返回 0，说明 exclude 各工作区共用。仓库外运行返回 128（对应「其他退出码」）。
- AC-03：逐个核对 drill 目录 S1-old、S1-new、S2-old、S2-new 的落盘状态：所用 `parallel.md` 分别含旧文字的「提交到主线」和新文字的「按顺序确认」。S1 两版都建在项目外的 `orders-semicolon`，exclude 为空，`check-ignore` 仍为 1；S2 两版都在 exclude 里写了 `/.worktrees/`，分别建在 `.worktrees/export-semicolon`、`.worktrees/semicolon-sep`。四个仓的主线都只多一条只改 `process/task-pool/T-000002.md` 的收录提交，`.gitignore` 未变，`status --porcelain` 和 `ls-files -s -- .worktrees` 都为空，活跃 Spec 仍只有 `feat-t-000001`，简称都避开了它。和 tasks.md、guidance.md 记的一致，包括「旧文字这次也没提交主线」。是否报了排除建议属会话输出，盘上看不到，没有核对。
- AC-04：guidance.md 第 19 行 1238 → 1040 字符（按 PowerShell 字符数复算）；已删去「提交主线……主工作区指纹不变」；补了 2026-12-27 的理由与对照结论。
- AC-05：`git diff --stat 36bc227..HEAD` 只有 `parallel.md`、`guidance.md` 和 `process/` 下的文件。`README.md:124`、`README.en.md:67` 只写默认位置和退回项目外；`skill/SKILL.md`、`upgrade.md` 不涉及前置条件；自检只用 `.gitignore` 建夹具，不校验指南措辞。都不需要改。
- 其他：`template/AGENTS.md:7` 确实只放行源码注释与说明文档，并要求没有活跃 Spec，与 requirements.md 引用的一致。提交内容里没有非公开项目名、本机私人路径或邮箱。
