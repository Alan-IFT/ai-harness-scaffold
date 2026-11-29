# 任务与接力：feat-t-000063

> 门禁状态以 `bash scripts/ai-gate.sh status feat-t-000063` 为准；`.gates` 由脚本维护，禁止手改。

## 1. 方案
- 思路：只补面向使用者的说明，写的都是 v2.3.0 已有的行为；每句话对着脚本和并行指南写，不引入新的说法。
  1. `README.md`：
     - 「为什么需要它」表加一行：一个需求在等人或排着队时，别的独立需求只能干等；做法是另开一个 Git 工作区并行做。
     - 「工作原理」里在「三道门」后面加「多个需求并行」小节，几句话讲清：一个工作区一个 Spec、任务池只有主工作区那一份、各工作区只认自己的 Spec、正式验证一次一个、做完同步主线再合回、在主工作区归档、合入会让别的在途 Spec 的验证过期。末尾指向并行指南和「安全与局限」。
     - 脚本表：`ai-task-pool.sh` 一行补「有多个工作区时读写的都是主工作区那一份，归档在主工作区做」；`ai-gate.sh` 一行补「`status` 也列出别的工作区在途的 Spec」。
  2. `README.en.md`：并行那一段末尾加一句，流程在 `.agents/skills/parallel.md`。
  3. `skill/SKILL.md`「0. 定位」的「目标项目」后面加一句：有多个 Git 工作区时，在 `git worktree list` 第一行那个目录里接入；第一行带 `(bare)` 时在用户所在的工作区里接入。
     - 为什么：脚本把清单第一行当主工作区，它里面装着脚手架才认多个工作区、共用任务池。只装在别的工作区的分支上也不会出错（脚本各管各的），但要等合进主线才有并行；直接装在主工作区省掉这一步。裸仓库布局本来就各管各的，装在哪个工作区都一样。
  4. `docs/architecture/modules/install-skill.md` 加一条「为什么」。
- 改动文件：`README.md`、`README.en.md`、`skill/SKILL.md`、`docs/architecture/modules/install-skill.md`。
- 影响与风险：
  - 不动 `template/` 和脚本，装进项目的东西不变，已发的 v2.3.0 不受影响。
  - `skill/SKILL.md` 是接入时 AI 照着做的东西，改了要让没参与改动的上下文实际接入一次（本仓库 `AGENTS.md`）。新加的一句只在项目有多个工作区时起作用，所以演练用两个工作区的项目，并且从别的工作区里开始。
  - 本机装的技能是个薄入口，指向本仓库的 `skill/SKILL.md`，改完立即生效；别人按 README 那句话接入时读的是克隆下来的主线上的这份文件，推送后生效。
  - README 新写的句子靠独立审查逐句对脚本；我自己写的时候对着 `template/.agents/skills/parallel.md` 和活文档。

## 2. 任务
> 每次只做一个 `[ ]`；完成后先验证，再勾 `[x]` 并提交。
- [ ] Task 1：README 两份
  - 对应验收：AC-01、AC-02、AC-03、AC-06
  - 涉及文件：`README.md`、`README.en.md`
  - 验证：验收表里的 `grep`；对着 `template/.agents/skills/parallel.md` 逐句核对
- [ ] Task 2：接入说明和它的活文档，接入演练
  - 对应验收：AC-04、AC-05、AC-06
  - 涉及文件：`skill/SKILL.md`、`docs/architecture/modules/install-skill.md`
  - 验证：`grep`；没参与改动的上下文在临时目录里照接入说明实际接入一次

## 3. 发现但不碰
> 范围外的问题只记录：位置 / 现象 / 建议归属。
- 无

## 4. WIP 接力区
> 换工具或换会话前更新；下一个 Agent 先读这里和 `git diff`，不要推倒重写已验证的代码。
- 当前任务：过 g1，然后从 Task 1 开始。
- 已完成：收录（T-000063，2026-11-29）；核对了 v2.2.0 到 v2.3.0 之间说明类文件的改动（`README.md` 10 处、`README.en.md` 1 段、`skill/` 没有提交动过）；requirements.md 和本方案。
- 已排除的方案：把 README 里并行相关的句子全部重写（已有的几句与脚本一致，只是散）；为说明改动再发一个版本（见 requirements.md「不做」）。
- 下一步：`bash scripts/ai-gate.sh pass feat-t-000063 g1`，提交，做 Task 1。推送要维护者点头。
