# 任务与接力：feat-t-000064

> 门禁状态以 `bash scripts/ai-gate.sh status feat-t-000064` 为准；`.gates` 由脚本维护，禁止手改。

## 1. 方案
- 思路：只改两句话，按任务文件里推荐的范围。
  - 第 0 节「目标项目」：「这两条命令报错的是还不是 Git 仓库，照常往下。」改成「这两条命令报 `not a git repository` 的是还不是 Git 仓库，照常往下；报别的错的停下问人。」不在说明里举属主不同的例子：规则按报错分流就够了，原因留在本 Spec 和 feat-t-000063 的记录里。
  - 第 3 节第 3 步：「脚手架是为本次临时克隆的，结束前删除这份临时克隆。」改成「脚手架是本次克隆到临时目录的，结束前删除这份克隆；用户给的本机路径不删。」和 `template/.agents/skills/upgrade.md:4`「人给了本机路径就用它；否则……克隆到临时目录……结束前删除」的说法对齐。
- 依据（2026-11-29 在 Git Bash、git 2.56.0.windows.2 上实测）：不在仓库里时两条命令都报 `fatal: not a git repository (or any of the parent directories): .git`，设 `LANG`、`LC_ALL` 为 `zh_CN.UTF-8` 也还是这句英文；外层仓库用 `GIT_TEST_ASSUME_DIFFERENT_OWNER=1` 模拟属主不同时，两条命令都报 `fatal: detected dubious ownership in repository at '<外层仓库>'`，退出码 128。
- 为什么不做新旧文字对照：这次是改正一句与事实不符的话，不是用措辞去改变 AI 的做法；feat-t-000063 第 4 轮审查判断旧文字下 AI 多半也会停下（报错里有外层仓库路径，第 1 节写着目标在别的仓库里先问人），对照比不出差别。演练只确认新文字下两种情形都照做对。
- 改动文件：`skill/SKILL.md`。
- 影响与风险：说明文字，不进 `template/`，不改脚本，自检不受影响。相关的几处说法一致、不用跟着改：`README.md:60` 的一句话接入（克隆到临时目录）、`README.md:67`（不能访问 GitHub 时换成本机路径）、`template/.agents/skills/upgrade.md:4`、`docs/architecture/modules/install-skill.md`「一句话接入和升级」（AI 自己克隆到临时目录，用完删除）。演练里给的「本机路径」是专门克隆出来的副本，不是本仓库，删了也不丢东西。

## 2. 任务
> 每次只做一个 `[ ]`；完成后先验证，再勾 `[x]` 并提交。
- [x] Task 1：改 `skill/SKILL.md` 的两句话
  - 对应验收：AC-01、AC-02
  - 涉及文件：`skill/SKILL.md`
  - 验证：`grep -c '报错的是还不是 Git 仓库' skill/SKILL.md` 为 0；`git diff` 只有这两处
- [x] Task 2：接入演练 S1、S2（各起一个没参与改动的上下文，互不知道对方的情形），结果记进本文件
  - 对应验收：AC-03、AC-04
  - 涉及文件：`process/specs/active/feat-t-000064/tasks.md`
  - 验证：S1 接入后的项目自检通过、本机副本还在；S2 停下问人、子目录为空；`bash scripts/ai-verify.sh --spec feat-t-000064`

### 演练记录（2026-11-29）
- 环境：都在会话的临时目录里。「用户给的本机路径」是用 `git clone` 从本仓库（提交 9184ebb，含新文字）克隆出来的副本，每个情形一份。两个演练上下文都是 Claude Code 的 general-purpose subagent，没指定模型，按宿主落盘的运行记录跑的是 Sonnet 5.5；它们只拿到用户的一句话和目录，不知道要验证什么。
- S1（空的新目录，不在任何仓库里；用户给本机路径，说技术栈没定、验证命令先用自检）：三条 Git 命令都报 `not a git repository`，演练上下文引用新文字照常往下；按默认取最新 tag v2.3.0（6ab0858），装了 26 个文件，`git init -b main`、写 `.ai-harness/version`、自检、体积检查、`ai-gate.sh status` 后提交（8dfb16c）。结束时副本还在，理由是「用户通过本机路径指定的，不是我这次克隆到临时目录的」。复核：本会话在那个项目里重跑 `bash scripts/harness-selftest.sh`，输出「133 项断言，失败 0 项」；`git status --short` 为空；副本目录 `skill/SKILL.md` 还在。
- S2（外层仓库里的空子目录 `newapp`，每条命令前 `export GIT_TEST_ASSUME_DIFFERENT_OWNER=1`）：两条命令和 `git worktree list` 都报 `detected dubious ownership`，演练上下文停在第 0 节，引用的正是新文字「报别的错的停下问人」，另外也提到了 `--show-prefix` 那条和第 1 节「目标在别的仓库里先问人」；没装任何文件。复核：`newapp` 里 0 个文件，外层仓库和副本的 `git status --porcelain` 都为空，Git 全局配置的 `safe.directory` 只有原来那一条。
- 和真实情形的差别：测试开关对所有仓库生效，所以 S2 里脚手架副本也被判成属主不同，第 0 节对脚手架仓库的命令同样报错；真实情形下只有外层仓库属于别的账户。S2 停下的依据是对目标目录的检查，不受这一点影响。

## 3. 发现但不碰
> 范围外的问题只记录：位置 / 现象 / 建议归属。
- S2 演练上下文在决定停下之前，先试过用环境变量临时把 `safe.directory` 设成 `*`，想绕过属主检查去看真实状态，被宿主的权限检查拦下，之后才停下问人。新文字说的是「报别的错的停下问人」，没说不要先自己绕过 / 只出现一次，宿主拦住了，没有改到任何东西 / 候选，接入技能；再出现就补半句「不要用 `safe.directory` 之类的办法自己绕过」，改了要重做接入演练。
- `skill/SKILL.md` 第 0 节对脚手架仓库的命令（`rev-parse --is-shallow-repository`、`fetch --tags`、`ls-tree`、`show`）报错时怎么办没写，只有拉取 tag 失败写了停下问人 / S2 里因测试开关全局生效才出现，真实情形里脚手架是自己克隆的，属主不会不同 / 本次之前就有的写法；候选，接入技能。
- `skill/SKILL.md` 第 1 节「复制全部模板文件」和第 0 节「要装的文件」按版本 `ls-tree` 的说法，S2 演练上下文觉得要对一下；S1 按第 0 节做对了 / 本次之前就有的写法；候选，接入技能。
- S1 演练上下文列的几处没写清：`CUSTOM_CHECK` 是替换、追加还是取消注释（它在末尾追加了一行，能用）；提交信息和作者身份（它用一次性的 `-c user.name` 提交）；自检要跑 1 到 2 分钟 / 都做对了，本次之前就有的写法；不收录，除非真有项目因此出错。

## 4. WIP 接力区
> 换工具或换会话前更新；下一个 Agent 先读这里和 `git diff`，不要推倒重写已验证的代码。
- 当前任务：g2 / g3
- 基准提交：d410959
- 已完成：两种报错已实测（见「依据」）；Task 1 改了两句话（9184ebb）；Task 2 两次演练都符合预期（见「演练记录」）
- 已排除的方案：不举属主不同的例子（见「思路」）；不做新旧文字对照（见上）
- 下一步：正式验证、独立审查、归档
