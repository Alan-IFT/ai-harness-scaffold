# 审查：feat-t-000064

- 审查者：独立 subagent（Sonnet 5.5，新会话，未读实现者对话）
- 未参与实现：是
- CR 轮次：1 / 见 harness/redlines.conf 的 CR_MAX_ROUNDS
- 审查状态：0935283c89d7c738bf52f11b79c2eb6c4a921582eb7d66efbc504a369714e82b
- 审查范围：d410959...HEAD + 工作区（工作区干净，仅本文件未跟踪）

## 结论
- 关键问题：0
- 改进建议：3
- 人工决定：不需要
- 决策来源：需人决定为否（requirements.md:5）；范围由维护者 2026-11-29「那就按推荐来」定下，见 process/task-pool/T-000064.md

## 关键问题
无。

- AC-01：skill/SKILL.md:14 现为「报 `not a git repository` 的是还不是 Git 仓库，照常往下；报别的错的停下问人」；`grep -c '报错的是还不是 Git 仓库' skill/SKILL.md` 输出 0。
- AC-02：skill/SKILL.md:32 现为「脚手架是本次克隆到临时目录的，结束前删除这份克隆；用户给的本机路径不删」。
- AC-04：`git diff d410959..HEAD --stat -- . ':(exclude)process'` 只有 skill/SKILL.md（2 行增 2 行删）；verification.md result: PASS。
- 与事实相符（我在系统临时目录实测，已删）：
  - 非仓库目录：`git rev-parse --show-prefix` 与 `--is-inside-work-tree` 都输出 `fatal: not a git repository (or any of the parent directories): .git`，`LANG=zh_CN.UTF-8` 下仍是英文。
  - 外层仓库加 `GIT_TEST_ASSUME_DIFFERENT_OWNER=1`：子目录里 `--show-prefix` 退出码 128，输出 `fatal: detected dubious ownership in repository at ...`；不加开关时输出 `sub/`、退出码 0。
  - 即旧句照字面会在属主不同时往下接入，新句按报错分流，不再有这个漏洞。
- 与其他文档无矛盾：README.md:60（克隆到临时目录）、template/.agents/skills/upgrade.md:4（人给了本机路径就用它，否则克隆到临时目录，结束前删除）、docs/architecture/modules/install-skill.md:11 都与新句一致；新句反而与 upgrade.md:4 对齐。MEMORY.md 里没有被这次改动否定的条目。
- 无超出需求的行为：diff 只有两句话；process/task-pool/T-000051.md、T-000064.md 的改动是追加维护者答复与状态流转，属流程文件。

## 改进建议
1. 演练证据只是叙述。tasks.md「演练记录」写了结论和复核结果，但演练用的临时目录与副本已不存在，AC-03 要求的「关键命令输出」没有原样落盘（如 S2 的 `detected dubious ownership` 原文、S1 的 `133 项断言，失败 0 项` 输出；tasks.md 只引用了结论，提交 8dfb16c 在已删目录里）。「按宿主落盘的运行记录跑的是 Sonnet 5.5」也不能凭仓库内容核对。建议补几行原样输出，或承认证据只靠当时的复核；不阻塞，因为事实层面我已独立实测。
2. 「本机路径不删」只覆盖了「用户给了路径」一种情形；若用户给的路径其实是本次之前别人克隆的临时目录，仍不会误删，方向安全，无需改。可选改进：S2 演练里上下文试图用 `safe.directory=*` 绕过（tasks.md「发现但不碰」第一条），已记为候选，等再出现再补半句，符合「少就是多」，仅提醒别忘。
3. skill/SKILL.md:14 一行已很长，两个分号分流叠在一起读起来吃力。可在下次碰这一节时拆成两条短句；不阻塞，不要为此单独改。

## 证据
- 验证：verification.md 的 result: PASS，state: 0935283c89d7c738bf52f11b79c2eb6c4a921582eb7d66efbc504a369714e82b
- 本仓库 AGENTS.md 对改 skill/SKILL.md 的要求（让没参与改动的上下文在临时目录实际接入一次并确认自检通过）：tasks.md 记录了 S1（自检通过、副本保留）与 S2（停下、子目录为空），由两个独立 subagent 完成，要求已做到；证据形式见建议 1。
