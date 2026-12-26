# 审查：feat-t-000066

- 审查者：独立审查上下文（Antigravity subagent）
- 未参与实现：是
- CR 轮次：1 / 4
- 审查状态：7c074d61c744c321ac634c2dcf511a35f9fc3e55d22c2c0a6666e6441d71465f
- 审查范围：0eb0d51...HEAD + 工作区

## 结论
- 关键问题：0
- 改进建议：2
- 人工决定：通过
- 决策来源：对话（2026-12-26 维护者当次回复原话：「通过」）

本轮审查关键问题清零；因需求标记「需人决定：是」（变更并行工作区默认目录约定与模板 `.gitignore`，影响接入项目检查/构建/清理作用范围并对外补充 Windows 沙箱限制），须由维护者评估残余风险后给出当次决定，再推进 `g3`。

## 关键问题
无

## 改进建议
1. `template/.agents/skills/parallel.md:7-9`：Step 1 第 1 条把「返回 1 时补 `/.worktrees/` 并提交主线」写在 ①、把「确认检查/构建/监听/清理命令不扫进且项目规则未禁止」写在 ②。若两项同时不满足，按顺序执行会先提交主线 `.gitignore`（可能令主线在途 Spec 验证过期）再退回项目外目录。建议后续改为先核对 ②，或明示「确认满足 ② 再改动主线 `.gitignore`」。
2. `process/specs/active/feat-t-000066/tasks.md:87-91`：WIP 接力区「下一步」仍停留在过 g1 前的 4 步清单，与第 73 行「Task 1~4 均已完成」不同步；建议归档或交接前顺手更新，避免换会话接手误读。

## 待维护者确认的风险（供 g3 人工决定参考）
- 接入项目升级后默认尝试在仓内 `.worktrees/<简称>` 建工作区；若会话跳过 `parallel.md` 前置条件 ②，主工作区检查命令、容器构建上下文或清理命令可能扫进或删掉 `.worktrees/`。
- README 新增的 Git for Windows 2.98 预览版 AppContainer 支持与 WSL2 减少授权幅度均未在本仓库实测（正文已如实标明未实测）；CI（`windows-latest` 与 `ubuntu-latest`）需在推送后复核（AC-03 已列为后续确认项）。

## 证据
- 验证：`process/specs/active/feat-t-000066/verification.md` 为 `PASS`，`state: 7c074d61c744c321ac634c2dcf511a35f9fc3e55d22c2c0a6666e6441d71465f`；独立重跑 `scripts/ai-state-id.sh` 输出完全一致；`scripts/ai-check-bloat.sh` 退出码 0；`git diff --check` 与 `git diff --cached --check` 退出码 0。
- 自检（AC-03）：独立运行 `scripts/harness-selftest.sh`，138 项断言 0 失败（第 11 节 58s，总 1m39s）；新增 5 条嵌套工作区断言（主指纹不变、子指纹变化、不记 gitlink、移除 `w1`、移除后主工作区干净）均输出 `✅`；`w2`/`w4`/`w5` 保留项目外，第 10 节按 Q1-A 未改。另在临时仓反证：去掉 `/.worktrees/` 后 `git add -A` 会把 `.worktrees/w1` 记入 `160000` gitlink，确认断言有效。
- 忽略规则（AC-02）：`template/.gitignore:4` 与 `.gitignore:3` 仅新增 `/.worktrees/` 一行；在隔离 `GIT_CONFIG_GLOBAL`/`GIT_CONFIG_NOSYSTEM`/`XDG_CONFIG_HOME` 且 `.worktrees/` 未创建的临时仓实测：含该行时 `.worktrees/`、`.worktrees/demo`、`process/task-pool/.lock` 均返回 `0`（无尾斜杠 `.worktrees` 与 `sub/.worktrees/` 返回 `1`），删去后 `.worktrees/` 返回 `1`。
- 指南与对照（AC-01 / AC-05）：`template/.agents/skills/parallel.md:7-12` 逐条满足 AC-01 ①~⑤，不含 `.worktreeinclude` 或宿主专属机制；`docs/architecture/modules/guidance.md:19` 已记决策理由、前置条件来由、3 个独立上下文新旧文字对照结果及 4 项未测边界。
- README 与一致性（AC-04 / AC-05）：`README.md:51,124,241` 与 `README.en.md:24,67,98` 中英文逐句一致，徽章与平台定位不变，无 NT API 名、issue 编号、性能倍率或统计数据；核对 `AGENTS.md`、`template/AGENTS.md`、`skill/SKILL.md`、`template/.agents/skills/upgrade.md`、ADR-0003、全部模块活文档与 `MEMORY.md` 无矛盾；`git diff --stat 0eb0d51..HEAD -- template/scripts/` 仅含 `harness-selftest.sh`；全部改动与提交日志未含非公开项目名、本机路径或私人邮箱；Q1~Q3 均有维护者答复原话且编码前经两轮方案审核。
