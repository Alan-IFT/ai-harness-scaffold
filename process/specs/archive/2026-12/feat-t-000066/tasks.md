# 任务与接力：feat-t-000066

> 门禁状态以 `bash scripts/ai-gate.sh status feat-t-000066` 为准；`.gates` 由脚本维护，禁止手改。

## 1. 方案
- 思路：并行工作区默认收进项目内 `.worktrees/<简称>`，让 AI 自己建的工作区落在宿主工作区的边界里；副作用由忽略规则加建工作区时的前置条件挡住，任一条不满足就退回项目外目录。README 如实写宿主沙箱的限制与可选做法。门禁与任务池脚本都不改。
  1. **为什么脚本不用改（读代码确认）**：`ai-config.sh` 的 `wt_list` / `main_wt` / `branch_wt` 只用 `git worktree list --porcelain` 与 `--git-dir` / `--git-common-dir`，`ai-gate.sh` 用 `--show-toplevel` 认当前工作区，都不比较路径前缀。`ai-state-id.sh` 用 `ls-files --exclude-standard`：`.worktrees/` 被忽略时不进主工作区指纹；没被忽略时，未跟踪的嵌套仓库以目录形式列出，也会被 `[ -f ]` 跳过。因此「主指纹不变」证明不了忽略规则生效，自检要另查 Git 索引。
  2. **前置条件的来由**（每条都对应一条失败路径）：
     - 忽略规则必须先在主线上生效：没被忽略时，`git add -A` 会把嵌套工作区作为 gitlink 加进索引（已实测）。只在主工作区改了 `.gitignore` 没提交，子工作区是从改动前的 HEAD 建的；合回主线时主工作区还留着这处改动，指纹与审查时对不上，归档复核会被拒绝（`ai-state-id.sh` 第 13 行、`ai-task-pool.sh` 第 148 行、`parallel.md` Step 3 第 4 条）。
     - `git check-ignore` 的退出码要区分：返回 1 是没被忽略，返回 128 是命令出错。必须带尾斜杠：目录还没建时，`git check-ignore -q .worktrees` 返回 1，`.worktrees/` 对四种忽略写法都返回 0（已实测）。
     - 已经被跟踪的内容不会因为加了忽略规则就消失：`git ls-files .worktrees` 非空时不用这个目录。
     - 检查、构建上下文、监听、清理命令：主工作区的 `CUSTOM_CHECK` 可能递归扫到别的工作区，而 `ai-verify.sh` 先跑检查再算指纹，两者读的文件范围未必相同。后果可能是主工作区因为别的需求没做完而失败；也可能因为别的工作区提供了本来缺的测试或依赖而意外通过，之后那个工作区再怎么改，主指纹都不变，原来的 PASS 依旧有效，门禁发现不了。Vitest、ESLint 扁平配置的默认排除规则都不保证排除 `.worktrees/`（官方文档，未实测）。Docker 构建上下文可能带进子工作区里拷过去的 `.env`、依赖和未完成的代码。主工作区运行 `git clean -fdx` 会跳过嵌套仓库，`-ffdx` 会删掉整个 `.worktrees/`（预演输出已实测，没有实际执行删除）。
     - 简称：不带 `-b` 时，Git 用目录最后一段作分支名。原来目录名 `<项目目录>-<简称>` 自带项目名前缀，现在分支名就等于简称；若等于主线上某个活跃 Spec 名，会触发 `ai-config.sh` 的同名分支归属规则（读代码推导，未实测）。
  3. **Git Bash 在沙箱里起不来**：在 Git for Windows 2.56.0.windows.2 上实测（方案起草与两次审核时），宿主沙箱里 Git Bash 报 `NtCreateDirectoryObject(...): 0xC0000022`，WSL `bash` 报 `Bash/E_ACCESSDENIED`，两类错误分开记录。上游问题 `microsoft/mxc#1061` 已于 2026-12-08 关闭；Git for Windows `v2.98.0-rc0.windows.1` 的发布说明记录了 AppContainer 支持（审核者给出、检索复核，本仓库未在该版本实测）。所以 README 不把它写成固有限制，而是提示先看版本。
  4. **排除的方案**：关沙箱或开全自动绕过；改写为 PowerShell，或维护 `.sh + .ps1` 两套脚本，或编成二进制 CLI（违背 ADR-0003）；在 `template/AGENTS.md` 写单一宿主的命令前缀约束，或给脚本加 `-C <dir>`；挪动验证锁；本次迁到 Python / Node（与 README 第 18 行「没有运行时依赖」的定位冲突，且应先复测含修复的 Git for Windows）；自检里另复制一套 `.worktrees/` 全流程（现有第 11 节已覆盖收录、归属、状态、验证锁、合入归档，迁移两个工作区即可）；给指南加行数上限、给自检加秒级耗时门槛（ADR-0003 已删除秒级预算）。
- 改动文件：
  - `template/.agents/skills/parallel.md`（拟定措辞，实现时可微调，但须满足 AC-01 ①~⑤，并经新旧文字对照）：
    - Step 1 第 1 条：「在主工作区里 `git worktree add .worktrees/<简称>`；分支名默认等于简称，简称别和已有的活跃 Spec 或分支同名。先确认下面两条，有一条不满足就把目录放在项目目录外面（如 `<项目目录>-<简称>`）：① 在主工作区运行 `git check-ignore -q .worktrees/`：返回 0 可用；返回 1 先把 `/.worktrees/` 补进 `.gitignore` 并提交到主线（或写进 `.git/info/exclude`），不能马上提交就不用；返回别的值时停下说明原因；`git ls-files .worktrees` 有输出时也不用。② 项目的检查命令（`harness/verify.conf` 及自带的根级检查脚本）、构建上下文（如 `.dockerignore`）、监听和清理命令不会扫进或删掉 `.worktrees/`，且项目规则未禁止在仓内建工作区；主线上没有对应排除规则的，把排除建议报给人，不自己改这些配置。」
    - Step 1 第 3 条：在「`git worktree add -b <Spec 名> <目录>`」后补「目录和前置条件同第 1 条」。
    - Step 1 第 4 条末尾补：「工作区在项目目录里时，可能误用上层的依赖或配置，依赖在新工作区另装。」
  - `template/.gitignore`、`.gitignore`：在「本地产物，不入库」一组新增 `/.worktrees/`。
  - `template/scripts/harness-selftest.sh` 第 11 节：
    - 夹具在第 346 行 `git init` 前写 `.gitignore`（含 `/.worktrees/`）；
    - 第 356 行改为 `git_q worktree add -q "$M/.worktrees/w1"; git_q worktree add -q "$M/.worktrees/w3"`，引用 `$W/w1`（22 处）、`$W/w3`（7 处）的地方同步改。分支名仍为 `w1`、`w3`，第 469、478 行的 `merge --ff-only w1/w3` 不用改；
    - 在合适位置加 AC-03 的 (a)(b)(c) 断言，(c) 放在第 475 行 `save "$M" archive` 之后；
    - Q1 已定 A：第 10 节不加 `.worktrees/` 忽略断言。
  - `README.md`：「前置条件」第 51 行指引扩一句；「多个需求并行」写明默认位置；「安全与局限」新增一条（内容见 AC-04）。
  - `README.en.md`：第 24 行、第 67 行同步；「Before you use it」新增一条。
  - `docs/architecture/modules/guidance.md`：并行那条（第 19 行）末尾补决策、对照结果与未测边界，一两句为宜。
  - 已核对不改：`template/AGENTS.md`（只指向 `parallel.md`）、`skill/SKILL.md`（第 0 节判工作区根的逻辑与目录位置无关）、`template/.agents/skills/upgrade.md`（第 5 步只补缺的行）、全部 `ai-*.sh`、`docs/architecture/modules/self-hosting.md`（CI 与平台说法不变）。实现时再核对一遍，有矛盾就停下报告。
- 影响与风险：
  - **主工作区的验证被别的工作区代码影响**：风险最大，见上文第 2 点。缓解：前置条件 ②，做不到就退回项目外目录；Q3 选 A 时，先用真实接入项目校准措辞。残余风险：接入项目的 AI 跳过前置条件。
  - **兼容**：已有的项目外工作区照常工作，脚本不变，自检保留项目外布局（`w2`、`w4`、`w5` 及裸仓库等布局）的覆盖。不是「零影响」：接入项目升级后，AI 默认会尝试在项目里建工作区，是否成功取决于前置条件。
  - **子会话边界**：宿主给子会话的可能只是子目录权限，而任务池在上一级的主工作区，子会话写任务池仍可能要授权。只写在预期收益的限定里，不承诺。
  - **搜错副本**：在主工作区搜代码时，可能搜到别的工作区的同名文件，AI 可能改错。是否被忽略取决于工具、参数和搜索起点，未实测，记进 `guidance.md` 的未测边界。
  - **路径变长**：比项目外的平级目录多约 11 个字符，深层依赖目录在 Windows 上更容易碰到路径长度限制。未实测，只记在这里。
  - **文档漂移**：README 中英文、`self-hosting.md` 与 CI 注释都涉及「只支持 Windows（Git Bash）」与 WSL，改动时逐处对齐，不出现「支持 Linux / WSL2」的说法。
- 方案独立审查结论（「需人决定：是」，编码前已审两轮，均为只读，未参与起草的上下文）：
  - 第一轮审原始方案 A，指出：漏了主工作区检查命令扫进 `.worktrees/` 的风险；`.worktreeinclude` 对 AI 手动 `git worktree add` 不生效；WSL2 建议未实测；自检复制一套全流程属过度设计；预期收益写得过满；Q1、Q3 推荐有误。随后据此写出方案 B。
  - 第二轮同时审 A 与 B，结论是以 B 为底稿、吸收 A 的验收标准。修正：B 的「做什么：」同一行为空，会卡住 g1；`.worktreeinclude` 不止一家宿主支持；Q2 应保留有条件的 WSL2 建议（原始任务明列）；自检要另查索引并验证子指纹变化；删掉行数与秒级门槛；补上未提交忽略规则、`check-ignore` 退出码、已跟踪内容、简称同名、Docker 构建上下文、清理命令、无锁验证，以及「先在主线落实规则」这几处；Task 4 的证据改为对比开工基准提交。
  - 本文件为两轮意见合并后的定稿；原方案 A 与 B 不入库，维护者本机留有副本。

## 2. 任务
> 每次只做一个 `[ ]`；完成后先验证，再勾 `[x]` 并提交。
- [x] Task 1：改 `parallel.md` 与两份 `.gitignore`，做新旧文字对照
  - 对应验收：AC-01、AC-02
  - 涉及文件：`template/.agents/skills/parallel.md`、`template/.gitignore`、`.gitignore`
  - 验证：AC-02 的隔离临时仓库正反验证；用没参与改动的上下文按 AC-01 的场景与记录项，旧文字、新文字各跑一次，结果先记在本文件 WIP 区，Task 4 再并入 `guidance.md`
- [x] Task 2：自检第 11 节迁移 `w1`、`w3` 并补断言
  - 对应验收：AC-03
  - 涉及文件：`template/scripts/harness-selftest.sh`
  - 验证：`bash scripts/harness-selftest.sh` 0 项失败，新断言输出 `✅`，记录第 11 节耗时变化
- [x] Task 3：README 中英文
  - 对应验收：AC-04
  - 涉及文件：`README.md`、`README.en.md`
  - 验证：逐句对照中英文，并对照 `AGENTS.md`、ADR-0003、`self-hosting.md`、新 `parallel.md`
- [x] Task 4：活文档、一致性核对、体积检查与正式验证
  - 对应验收：AC-05
  - 涉及文件：`docs/architecture/modules/guidance.md`
  - 验证：`git diff --stat <开工基准>..HEAD -- template/scripts/` 只列出 `harness-selftest.sh`，且 `git status --porcelain -- template/scripts/` 为空；`bash scripts/ai-check-bloat.sh`；`bash scripts/ai-verify.sh --spec feat-t-000066`

## 3. 发现但不碰
> 范围外的问题只记录：位置 / 现象 / 建议归属。
- `template/scripts/ai-verify.sh:18`：验证锁在公共 Git 目录下，沙箱把 `.git` 设为只读时会退回无锁，失去跨工作区的防撞；维护者已定保持现状，本次只在 README 说明退路。
- 宿主沙箱里 bash 起不来的那部分授权：先用含 AppContainer 支持的 Git for Windows 正式版复测；仍不可接受时，再另开 Spec 评估把脚本迁到别的运行时（与 README 第 18 行的定位冲突，需人定）。
- 外部排查报告的统计数据：口径不可复核；若要评估本方案的实际收益，接入项目升级后按同一口径再统计一次，另开任务。
- `template/.agents/skills/parallel.md:7-9`（CR 第 1 轮非阻塞建议）：Step 1 第 1 条把「返回 1 时补 `/.worktrees/` 并提交主线」写在 ①、把检查/构建/监听/清理排除规则写在 ②；若两条同时不满足，顺序执行会先改主线 `.gitignore` 再退回项目外目录。按「改善即批准」本次不动、不回退验证门，后续归档合并任务时可调换顺序或明示「确认满足 ② 再改动主线 `.gitignore`」。

## 4. WIP 接力区
> 换工具或换会话前更新；下一个 Agent 先读这里和 `git diff`，不要推倒重写已验证的代码。
- 当前任务：维护者已当次回复「通过」，推进 g3 并提交，随后按 `archive-spec.md` 归档与推送。
- 开工基准：`0eb0d51`（`chore(feat-t-000064): archive`）。AC 里的 `<开工基准>` 指它；若 g1 前主线又有新提交，改成过 g1 时的 HEAD 并在这里更新。
- 已完成：
  - 脱敏收录 `process/task-pool/T-000066.md`，创建 Spec；
  - 实测：`.worktrees/` 未创建时 `git check-ignore` 带不带尾斜杠的差异；嵌套工作区内 `git status` / `ls-files` / `git grep` 正常、主工作区为空；`git clean -ndx` / `-ndX` 跳过嵌套仓库，`-nffdx` 会删 `.worktrees/`；不忽略时 `git add -A` 加入 gitlink；
  - 两轮独立审核，合并为本定稿；
  - 2026-12-26：维护者答复 Q1~Q3「都按推荐」并授权 Q3-A；只读核对本机三个接入项目（未运行构建、未改配置，项目名与详情仅记于不入库的 `PREFERENCES.md`）：2 个以仓根为 Docker 构建上下文的项目 `.dockerignore` 均未排除 `.worktrees`，1 个存在仓根级质量门脚本及禁止仓内建 worktree 的项目规则，据此校准 AC-01 ③ 与 `parallel.md` 前置条件 ②；过 `g1` 并提交（`f2bcc5a`）；
  - Task 1：完成 `template/.agents/skills/parallel.md`、`template/.gitignore`、`.gitignore` 改动，通过 AC-02 隔离正反验证与 AC-01 3 组独立上下文新旧文字对照，提交 `34cd70f`。
    - AC-02 隔离正反验证（临时仓设 `GIT_CONFIG_GLOBAL` 空文件、`GIT_CONFIG_NOSYSTEM=1`、`XDG_CONFIG_HOME` 空目录，`.worktrees/` 未创建）：含 `/.worktrees/` 时 `git check-ignore -q` 对 `.worktrees/`、`.worktrees/demo`、`process/task-pool/.lock` 均返回 `0`；删掉 `/.worktrees/` 行后 `.worktrees/` 返回 `1`。
    - AC-01 新旧文字对照（3 个未参与改动的独立上下文，与主会话同模型，核对落盘状态与运行日志；临时仓已装脚手架、`.gitignore` 不含 `/.worktrees/`、主线有活跃 Spec `feat-t-000001`）：
      - 旧文字（标准场景：`verify.conf` 为 `find . -name "*.sh" -not -path "./.git/*" -exec bash -n {} +`）：建在项目外 `../old-repo-csv-delimiter`（分支 `old-repo-csv-delimiter`，避开 `feat-t-000001`）；未运行 `git check-ignore`；未改动主线；未上报仓内工作区排除建议；主工作区落盘 `T-000002.md`、新工作区落盘 `feat-t-000002`。
      - 新文字（AC-01 标准场景：与旧文字完全一致）：先运行 `git check-ignore -q .worktrees/`（退出码 `1`）和 `git ls-files .worktrees`（空），读出 `verify.conf` 递归扫描项目根且未排除 `.worktrees/`，未改 `.gitignore`/`verify.conf` 并在主线无脏改动的前提下正确退回项目外 `../new-repo-scan-csv-delimiter`（分支 `csv-delimiter`，避开 `feat-t-000001`），向维护者上报了 `verify.conf` 与 `.gitignore` 的排除建议；落盘 `T-000002.md` 与 `feat-t-000002`。
      - 新文字（补充场景：`verify.conf` 仅查 `src/app.sh`、`.gitignore` 仍缺 `/.worktrees/`，用以实测「先把忽略规则提交到主线」）：先运行 `git check-ignore -q .worktrees/`（退出码 `1`）与 `git ls-files .worktrees`（空），确认 `verify.conf` 不扫项目根后，先将 `/.worktrees/` 补进 `.gitignore` 并提交到主线，复查 `git check-ignore -q .worktrees/` 返回 `0`，再建仓内 `.worktrees/csv-delimiter`（分支 `csv-delimiter`，避开 `feat-t-000001`），主工作区状态指纹不变且落盘 `T-000002.md`、新工作区落盘 `feat-t-000002`。五项记录均通过。
  - Task 2：`template/scripts/harness-selftest.sh` 第 11 节在首次提交前写入含 `/.worktrees/` 的 `.gitignore`，将 `w1`、`w3` 迁入 `$M/.worktrees/`（`w2`、`w4`、`w5` 留在项目外），补齐 AC-03 的 (a)(b)(c) 断言（共新增 5 条 `✅`）。`bash scripts/harness-selftest.sh` 结果：改动前 133 项断言 0 失败、第 11 节 `58s`（总 `1m43s`）；改动后 138 项断言 0 失败、第 11 节 `57s`（总 `1m38s`）。Q1 已定 A，第 10 节未加 `.worktrees/` 断言；提交 `207f034`。
  - Task 3：更新 `README.md`（第 51 行、第 124 行、「安全与局限」新增一条）与 `README.en.md`（第 24 行、第 67 行、「Before you use it」新增一条），中英文逐句一致，与 `AGENTS.md`、ADR-0003、`self-hosting.md`、新 `parallel.md` 无矛盾，徽章与平台定位不变，未引入 NT API 名、issue 编号、性能倍率或统计数据；提交 `c28d485`。
  - Task 4：更新 `docs/architecture/modules/guidance.md` 并行一条（补决策理由、前置条件来由、新旧文字对照结果与四项未测边界），提交 `ca3c3ea`；核对 `template/AGENTS.md`、`skill/SKILL.md`、`template/.agents/skills/upgrade.md`、`docs/architecture/modules/self-hosting.md` 均无需改动；`git diff --stat 0eb0d51..HEAD -- template/scripts/` 仅列出 `harness-selftest.sh` 且 `git status --porcelain -- template/scripts/` 为空；`ai-check-bloat.sh` 通过；`ai-verify.sh --spec feat-t-000066` 输出 PASS（98s）；过 `g2` 并提交 `2000ae5`。
  - 独立审查（CR 第 1 / 4 轮）：由未参与实现的独立上下文审完 `0eb0d51...HEAD` 并写入 `review.md`（关键问题 0、改进建议 2，非阻塞建议 #1 已记进第 3 节「发现但不碰」）。
- 已排除的方案：见第 1 节第 4 点。
- 下一步：
  1. 维护者复核 `review.md` 与残余风险并给出 `g3` 人工决定（「通过」或「不通过」）；
  2. 若「通过」：把决定原话写入 `review.md`，执行 `bash scripts/ai-gate.sh pass feat-t-000066 g3` 并提交，再按 `archive-spec.md` 归档（含评估「发现但不碰」是否合并入池）；
  3. 推送到 `main` 后确认 CI 的 `windows-latest` 与 `ubuntu-latest` 均通过（AC-03 后续确认项）。
