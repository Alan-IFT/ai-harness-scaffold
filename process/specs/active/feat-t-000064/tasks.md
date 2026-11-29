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
- [ ] Task 2：接入演练 S1、S2（各起一个没参与改动的上下文，互不知道对方的情形），结果记进本文件
  - 对应验收：AC-03、AC-04
  - 涉及文件：`process/specs/active/feat-t-000064/tasks.md`
  - 验证：S1 接入后的项目自检通过、本机副本还在；S2 停下问人、子目录为空；`bash scripts/ai-verify.sh --spec feat-t-000064`

## 3. 发现但不碰
> 范围外的问题只记录：位置 / 现象 / 建议归属。
- 无

## 4. WIP 接力区
> 换工具或换会话前更新；下一个 Agent 先读这里和 `git diff`，不要推倒重写已验证的代码。
- 当前任务：g1
- 基准提交：d410959
- 已完成：两种报错已实测（见「依据」）
- 已排除的方案：不举属主不同的例子（见「思路」）；不做新旧文字对照（见上）
- 下一步：过 g1，做 Task 1
