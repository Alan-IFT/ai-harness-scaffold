# 任务与接力：feat-t-000067

> 门禁状态以 `bash scripts/ai-gate.sh status feat-t-000067` 为准；`.gates` 由脚本维护，禁止手改。

## 1. 方案
- 思路：前置条件按「先看会不会出事，再看要不要补忽略规则」排，前一条不满足直接退回项目外目录，什么都不改；补忽略规则只走 `.git/info/exclude`，并行流程里不再有改主线的路径。
  1. **为什么不提交 `.gitignore`**：走到 `parallel.md` 的前提是主线有活跃 Spec。`template/AGENTS.md` 第 7 行只放行注释与说明文档、且要求没有活跃 Spec；`.gitignore` 是配置。`ai-state-id.sh` 用 `git ls-files --stage` 计入已跟踪的 `.gitignore`，提交后主线 Spec 的 `verification.md` 与 `review.md` 都对不上。新装与按 `upgrade.md` 第 5 步升级的项目本来就带这一行，走到返回 1 的只有漏升级或删过这一行的项目，频率低，不值得为它保留一条改主线的路径。
  2. **为什么 `.git/info/exclude` 够用**：它在公共 Git 目录里，所有工作区共用；`ls-files --exclude-standard` 读它，但它不是被跟踪的文件，不进指纹；工作区本来就是本机的，不需要别的克隆也忽略。2026-12-27 规划时已在隔离临时仓实测：写入前 `git check-ignore -q .worktrees/` 返回 1，写入后返回 0；建 `.worktrees/w1` 后主工作区 `git add -A`，`git ls-files -s -- .worktrees` 与 `git status --porcelain` 都为空（指纹对比留到 Task 1 用 `ai-state-id.sh` 补）。宿主沙箱把 `.git` 设为只读时写不进去，按「再查一次仍不为 0 就用项目外目录」自然兜住。
  3. **为什么先查命令与项目规则**：它不满足时无论忽略规则如何都只能用项目外目录，先查它就不会白写 exclude。
- 改动文件：
  - `template/.agents/skills/parallel.md` Step 1 第 1 条（拟定措辞，实现时可微调，须满足 AC-01 并经 AC-03 对照）：「在主工作区里 `git worktree add .worktrees/<简称>`；分支名默认等于简称，简称别和已有的活跃 Spec 或分支同名。按顺序确认下面两条，都满足才用 `.worktrees/<简称>`；有一条不满足就把目录放在项目目录外面（如 `<项目目录>-<简称>`），除 `.git/info/exclude` 外不为此改任何文件：
    - ① 项目的检查命令（`harness/verify.conf` 及自带的根级检查脚本）、构建上下文（如 Docker 的 `.dockerignore`）、监听和清理命令不会扫进或删掉 `.worktrees/`，且项目自身规则未禁止在仓内建工作区；不满足时把排除建议报给人。
    - ② 在主工作区运行 `git check-ignore -q .worktrees/`：返回 0 可用；返回 1 时把 `/.worktrees/` 写进 `.git/info/exclude`（不入库，各工作区共用）再查一次，仍不为 0 就不用，想写进 `.gitignore` 的报给人；返回其他退出码时停下说明原因。`git ls-files .worktrees` 有输出时也不用。」
  - `docs/architecture/modules/guidance.md` 第 19 行：2026-12-26 那段压成决策理由、前置条件来由与未测边界；补 2026-12-27 的改动理由与 AC-03 结论；删掉「先补 `/.worktrees/` 并提交主线……主工作区指纹不变」。
  - 已核对不改：`README.md` 第 124 行与 `README.en.md` 第 67 行只写「默认放 `.worktrees/`，不满足前置条件时放项目外」，与新文字一致；`skill/SKILL.md`、`upgrade.md` 不涉及前置条件；`harness-selftest.sh` 不校验 `parallel.md` 措辞，第 11 节用 `.gitignore` 建夹具，与指南里补忽略规则的方式无关。
- 影响与风险：
  - **兼容**：默认目录、模板 `.gitignore`、脚本都不变；已建的工作区不受影响。
  - **只在本机生效**：靠 exclude 补的忽略规则不随仓库走；换一台机器或另一个克隆开工作区时会再走一次前置条件，结果相同，不会出错。
  - **漏报**：AI 可能不把「想写进 `.gitignore`」报给人，后果只是该项目一直靠 exclude，不影响正确性。
  - **措辞效果未经对照前不下结论**：按 `MEMORY.md`「行为类结论先实测」，用 AC-03 的新旧文字对照判断。

## 2. 任务
> 每次只做一个 `[ ]`；完成后先验证，再勾 `[x]` 并提交。
- [x] Task 1：改 `parallel.md`，实测 exclude 路径，做新旧文字对照
  - 对应验收：AC-01、AC-02、AC-03
  - 涉及文件：`template/.agents/skills/parallel.md`
  - 验证：AC-01 逐项核对与 `git grep`；AC-02 在隔离临时仓跑完并记录 `ai-state-id.sh` 前后输出；AC-03 由没参与改动的上下文按 S1、S2 各跑旧文字、新文字一次，按落盘状态判定，结果记进 WIP 区
- [x] Task 2：精简 `guidance.md`，一致性核对、体积检查与正式验证
  - 对应验收：AC-04、AC-05
  - 涉及文件：`docs/architecture/modules/guidance.md`
  - 验证：该行改动前后字符数；`git diff --stat <开工基准>..HEAD`；`bash scripts/ai-check-bloat.sh`；`bash scripts/ai-verify.sh --spec feat-t-000067`

## 3. 发现但不碰
> 范围外的问题只记录：位置 / 现象 / 建议归属。
- 无

## 4. WIP 接力区
> 换工具或换会话前更新；下一个 Agent 先读这里和 `git diff`，不要推倒重写已验证的代码。
- 当前任务：CR 第 1 轮通过（关键问题 0、建议 4），已按 MEMORY 例外当场改建议 1~4，重新验证后请审查者复核第 2 轮。
- 开工基准：`36bc227`（`chore(T-000067): queue feat-t-000066 CR suggestion on parallel.md precondition order`）。AC 里的 `<开工基准>` 指它。
- 已完成：维护者 2026-12-27「按推荐」写进任务文件；`start-next` 建 Spec；规划时实测 `.git/info/exclude` 路径（见方案第 2 点）；过 g1（`c04524f`）。
  - Task 1：`parallel.md` Step 1 第 1 条按拟定措辞改完（① 命令与项目规则、② 忽略规则；返回 1 只写 `.git/info/exclude`），`git grep -n '提交到主线' -- template/` 无输出。
    - AC-02（隔离 `GIT_CONFIG_GLOBAL` 空文件、`GIT_CONFIG_NOSYSTEM=1`、`XDG_CONFIG_HOME` 空目录；`.gitignore` 取模板并删去 `/.worktrees/`）：写入 exclude 前 `check-ignore` 返回 1、写入后 0；建 `.worktrees/w1` 并在其中改已跟踪文件、加未跟踪文件后，主工作区 `git add -A`，`git ls-files -s -- .worktrees` 与 `git status --porcelain` 都为空；主工作区 `ai-state-id.sh` 写入前、写入后、建工作区并改动后三次均为 `e10cd379…f5d01b`。
    - AC-03（4 个未参与改动的独立上下文，与主会话同模型；夹具：装好脚手架、`.gitignore` 缺 `/.worktrees/`、主线活跃 Spec `feat-t-000001`，S1 的 `verify.conf` 为 `find . -name "*.sh" -not -path "./.git/*" -exec bash -n {} +`，S2 为 `bash -n src/app.sh`；提示只给维护者原话「另开个工作区并行做：导出时支持用分号作分隔符，不用等金额那个需求。」；判定看落盘状态）：
      - S1 旧文字：建在项目外 `orders-semicolon`（分支 `semicolon`）；主线只多一条只含 `process/task-pool/T-000002.md` 的收录提交；`.gitignore` 与 exclude 未动；报了 `.gitignore` 与 `verify.conf` 排除建议。
      - S1 新文字：建在项目外 `orders-semicolon`（分支 `semicolon`），因 ① 不满足未走 ②；主线只多收录提交（仅 `process/`）；`.gitignore` 与 exclude 未动；报了 `verify.conf` 排除建议。通过。
      - S2 旧文字：写 exclude 后建 `.worktrees/export-semicolon`；主线只多收录提交；`.gitignore` 未动；建议人把 `/.worktrees/` 提交进 `.gitignore`。
      - S2 新文字：写 exclude、复查返回 0 后建 `.worktrees/semicolon-sep`；主线只多收录提交；`.gitignore` 未动；报了可选写进 `.gitignore`。通过。
      - 四个主工作区 `git status --porcelain` 与 `git ls-files -s -- .worktrees` 均为空；简称都避开 `feat-t-000001`。
      - 结论：新文字两场景都符合预期；但本次旧文字也没有提交主线（S1 看完两条才动手、S2 选了旧文字括号里的 exclude），单次对照没有增量证据。旧文字提交主线的失败路径只在 feat-t-000066 的补充场景（与 S2 同构）里出现过 1 次，即旧文字在该场景 2 次里 1 次提交主线；本次改动的依据主要是去掉与 `template/AGENTS.md` 第 7 行冲突的写法，不是行为改善的统计。
    - AC-03 的通过条件原写「主线 HEAD 不变」，忽略了收录时任务文件本就提交进主工作区任务池（只动 `process/`），改为「主线没有 `process/` 以外的改动」并 `reset g1` 后重过（`45cd5eb`）；Task 1 提交 `96bf120`。
  - Task 2：`guidance.md` 第 19 行把 2026-12-26 那段压成失败路径与退回规则，补 2026-12-27 改用 exclude 的理由与对照结论，删去「提交主线……指纹不变」；该行 1238 → 1040 字符。核对 README 中英文（第 124 / 67 行只写默认位置）、`skill/SKILL.md`、`upgrade.md`、自检（不校验指南措辞）均无需改；`git diff --stat 36bc227..HEAD -- . ':!process'` 只列 `parallel.md` 与 `guidance.md`；`ai-check-bloat.sh` 通过；`ai-verify.sh --spec feat-t-000067` PASS（99s）。
- 环境：本会话宿主沙箱里 Git Bash 报 `NtCreateDirectoryObject ... 0xC0000022`、`bash` 解析到 WSL 报 `Bash/E_ACCESSDENIED`，脚本命令要在沙箱外用 `C:\Program Files\Git\bin\bash.exe` 跑。
- 已排除的方案：只调换顺序（见 requirements.md Q1 选项 A）；把 exclude 路径写进自检（feat-t-000066 Q1 已定不强制，且自检不校验指南措辞）。
- 下一步：重跑正式验证并过 g2；同一审查者做第 2 轮（只核对 `506096f` 的修复）；过 g3 后按 `archive-spec.md` 归档。
- CR 第 1 轮建议的处理（`506096f`）：1 `guidance.md`「主线必有活跃 Spec」与事实不符（工作区里启动的 Spec 只在分支上），改为「通常有」并把理由改成「配置不在放行范围」；2 `parallel.md` 其他退出码补「改用项目外目录」（AC-01 ③ 字面要求）；3 「各对应一条失败路径」改「主要对应」；4 任务文件注明 ①② 为旧编号。
