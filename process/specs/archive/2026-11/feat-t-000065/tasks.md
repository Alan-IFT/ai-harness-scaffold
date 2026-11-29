# 任务与接力：feat-t-000065

> 门禁状态以 `bash scripts/ai-gate.sh status feat-t-000065` 为准；`.gates` 由脚本维护，禁止手改。

## 1. 方案
- 思路：按 `MEMORY.md`「评估外部文章能否借鉴」做：逐篇读正文，对照脚手架，只取有用且必要、不依赖宿主、一两句话就能写进现有文件的点；用归档审查的实际数据判断问题是否真的出现过，没出现过的默认不加；对照当天的模型排行，不引入已被模型能力淘汰的做法，同时找脚手架里过时的条目。
- 读法（2026-11-29）：21 篇由 8 个只读抓取上下文读正文，各自只汇报原文写了什么、不做比较，对照由本会话做。没读成 1 篇：Gas Town（Medium 拒绝抓取返回 403，无头浏览器打开报 500，换地址被权限拦下），只补读了它提到的 Beads 的 README。Codex worktree 文档已迁到 learn.chatgpt.com，后半部分细节来自抓取工具的摘要，不是原文。图片只读到说明文字和替代文本，没有渲染成图片看；读到的图都是概念图或产品截图，结论不依赖它们。
- 模型能力：Artificial Analysis 智能指数当天前几名是 Claude Fable 5.2（65）、GPT-6.2 Astra（62）、Gemini 4 Neon（62）、Claude Opus 5.5（59）、Claude Sonnet 5.5（55）。文章里的实验用的是 Opus 4.5~4.8、GPT-5.3~5.5、Fable 5，比现在早一代；文中为旧模型补短板的做法（上下文重置、冲刺拆分、便宜模型当 worker、每轮重试前强制反思）不引入。Anthropic 自己也写了上下文重置和冲刺拆分在 Opus 4.5/4.6 上已经不需要。
- 过时条目：没找到。最可能过时的是独立审查（Anthropic 说任务在模型能力范围内时评审可以去掉），但归档数据不支持：feat-t-000029 到 feat-t-000063 共 32 个 Spec，10 个审查要 2 轮以上；feat-t-000059 起每个都要 2~4 轮，前几轮都审出了关键问题（如 `process/specs/archive/2026-11/feat-t-000059/review.md:79` 关键问题 2）。Cognition 报告 Devin Review 平均每个 PR 找出 2 个 bug，同样支持留着。

### 逐篇评估
| # | 文章 | 可借鉴的做法 | 脚手架现状 | 结论 |
| :-- | :-- | :-- | :-- | :-- |
| 1 | Anthropic：Building a C compiler（2026-02-05） | `current_tasks/` 锁文件领任务；进度文件、「失败尝试」文档；测试输出短、错误放一行、详情进日志；验证器要近乎完美；16 个 agent 撞同一个 bug 时并行没用 | 任务池加锁（`template/scripts/ai-task-pool.sh:33`）、任务文件记「关联 Spec」（同文件 `:44`、`:60-62`）；WIP「已排除的方案」（`template/process/specs/_templates/tasks.md:26`）；失败只打末尾 20 行并脱敏（`template/scripts/ai-verify.sh`）、接手不读整份测试输出（`template/AGENTS.md:6`）；零用例必须失败（`template/harness/verify.conf:4`）；互相依赖的排队（`template/.agents/skills/parallel.md:4`） | 已覆盖 |
| 2 | Anthropic：Harness design for long-running apps（2026-03-24） | 生成与评审分离、评审要调得挑剔；动手前协商「做什么、怎么验」；每个组件都编码了一个「模型做不到」的假设，换代后一次去掉一个看影响 | 运动员与裁判分离（`template/.agents/skills/code-review.md:4`）；g1 要求验收标准带证据；持续做减法（`docs/architecture/decisions/ADR-0003-three-gates-no-compat-code.md:23`）、本仓库评估外部做法时不引入被淘汰的（`MEMORY.md:11`） | 已覆盖；上下文重置、冲刺拆分不引入 |
| 3 | Claude Code：Best practices | 给能返回通过 / 失败的检查；规则屡被忽略就改成确定性检查；规则文件只写读仓库读不到的、控制在 200 行内；纠正两次不行就重来 | g2（`template/AGENTS.md:33`）；能写成检查的写成检查（`template/AGENTS.md:38`）；`AGENTS_MAX_LINES=120`、活文档只写「为什么」；连续失败亮黄卡、回退并 reset（`template/scripts/ai-verify.sh`） | 已覆盖；hook、`/goal`、`/clear` 依赖宿主 |
| 4 | Claude Code：Power user tips | 3~5 个 worktree 会话并行；一个写计划、另一个审；出错回到规划重来；被纠正的错记进规则文件 | `parallel.md`；「需人决定：是」先让独立上下文审方案（`template/.agents/skills/new-spec.md`）；纠正当场写 `MEMORY.md`（`template/AGENTS.md:38`） | 已覆盖；`/batch`、沙箱、定时任务依赖宿主 |
| 5 | Claude Code：Run agents in parallel | 几种并行方式；改同一文件的要隔离或按文件分 | 预计改同一批文件的排队更省事，人明说不等才并行（`parallel.md:4`） | 已覆盖 |
| 6 | Claude Code：Agent teams | 共享任务列表、文件锁领任务、依赖未完成就阻塞；队友不隔离 worktree，要按文件分；消息里的批准声明不可信 | 任务池锁；外部输入不可信（`template/AGENTS.md:8`） | 已覆盖；功能本身是实验开关，不引入 |
| 7 | OpenAI：Harness engineering（2026-02-11） | AGENTS.md 约 100 行当目录、渐进披露；计划入库分 active / completed，另有技术债清单；lint 报错里写修复办法；文档园丁定期清过时文档 | 40 行入口 + 架构索引 + 按需读的指南；Spec 分 active / archive，「发现但不碰」与暂缓任务；脚本报错带下一步（如 `template/scripts/ai-task-pool.sh:143`）；审查查改动让文档说谎（`code-review.md`「规则与文档」）、体积预算 | 已覆盖；定期后台清理依赖宿主自动化，归档里没出现过文档大面积过时，不加 |
| 8 | OpenAI：Run long horizon tasks with Codex（2026-02-23） | spec（目标、非目标、Done when）、plan（里程碑 + 验证命令 + 失败先修 + 决策记录）、implement（执行守则）、documentation（状态日志） | requirements（做什么 / 不做 / 验收标准）、tasks（方案 / 带验证的任务 / WIP）、`AGENTS.md` 编码规则 | 已覆盖，几乎一一对应 |
| 9 | OpenAI：Introducing the Codex app | 按项目组织的多线程、内置 worktree、自动化结果进审阅队列 | — | 产品功能，不适用 |
| 10 | OpenAI：Codex worktrees 文档 | 托管 worktree 从游离 HEAD 起步、放在 `$CODEX_HOME/worktrees`、默认保留 15 个；`.worktreeinclude` 复制被忽略的文件（命令行自建的不生效）（据抓取摘要） | 被忽略的文件手动读或拷（`parallel.md:10`）；用完即删（`parallel.md:21`） | 已覆盖；宿主自建工作区这种情形没测过，见 Q1 |
| 11 | Google：Conductor 支持 Antigravity（2026-07-16，含仓库 README） | 仓库是唯一事实来源；`tracks.md` 总表、每条 track 一份 spec.md / plan.md；按 track 回滚；审查后追加修复阶段 | 任务池 + Spec 目录；`ai-gate.sh reset`；审查后只修关键问题（`code-review.md:24`） | 已覆盖；product.md、tech-stack.md 这类上下文文件不引入（最佳实践：读仓库能知道的不写） |
| 12 | GitHub：Multi-agent workflows often fail | 交接用类型化 schema、动作 schema，边界处校验，失败就重试或上报 | `ai-gate.sh` 机械校验 requirements、review 的格式 | 已覆盖（同一思路用在流程文档上）；MCP 校验依赖宿主 |
| 13 | Cursor：Agent swarms and the new model economics（2026-07-20） | planner / worker 任务树、便宜 worker；自研版本控制、中立 agent 解冲突、拆巨型文件；设计决定只由一个 planner 定并记进共享文档；多个去相关的评审视角叠加 | 一个工作区一个 Spec、一次合回一条；决定记活文档；本仓库对脚本改动再请一位没看过记录的审查者（`MEMORY.md`「改脚本行为的 Spec」） | 数百 agent 的规模不适用；去相关评审本仓库已在用，模板不加：直接对照只有 feat-t-000059 一次，而且会加轮次（feat-t-000063 用满 4 轮） |
| 14 | Cognition：Multi-Agents: What's Actually Working（2026-04-22） | 写入保持单线程，多出来的 agent 只出主意；评审用干净上下文找出更多问题；子 agent 不会主动汇报 | 一个工作区一个 Spec；审查者只读、不看实现者自述（`code-review.md:4`） | 已覆盖，结论互相印证 |
| 15 | Docker：A Virtual Agent team（2026-05-01） | 角色写成 skill 文件，本地先跑通再进 CI；worker、reviewer 用不同调用，SHIP / REVISE 最多 5 轮；自动开 issue 噪声太大，分诊比写测试还费事；只开 PR 不合并 | 指南是纯文件、脚本是 bash，本地和 CI 都能跑；`CR_MAX_ROUNDS=4`；审查建议只作候选、人确认才收录（`template/.agents/skills/archive-spec.md:17`） | 已覆盖；他们踩的噪声坑正是「只作候选」避开的 |
| 16 | Addy Osmani：The Code Agent Orchestra（2026-03-26） | 一个文件一个主人；同时在跑的不超过能审的量（3~5）；计划先审批；规则文件每行由人批准；引 ETH 研究：LLM 生成的规则文件降低成功率 | 排队 / 并行判据（`parallel.md:4`）；先审方案；规则入口的改动由人决定（`template/AGENTS.md:38`）；接入只写一篇试点活文档（`skill/SKILL.md:26`） | 已覆盖；并行数量上限不加：接入项目最多同时一条在途线（2026-11-27 核对），没出现过审不过来 |
| 17 | Addy Osmani：Conductors to Orchestrators（2026-01-02） | 每个 agent 一个分支 / 工作区，任务少重叠；人审 PR | 同上 | 已覆盖 |
| 18 | Steve Yegge：Gas Town v1.0（2026-04-03） | 正文没读成（原因见「读法」）。Beads README：哈希 ID 防多分支撞号；原子认领；没有未关闭阻塞的才算可做；旧任务语义压缩 | 编号只在主工作区的任务池里加锁分配，不会撞（`README.md:126`）；归档目录 + 接手不读历史 Spec（`template/AGENTS.md:6`）；任务依赖靠排队和「暂缓」（T-000051 就这样处理） | Beads 部分已覆盖；正文未评估 |
| 19 | Armin Ronacher：The Final Bottleneck（2026-02-13） | 写代码变快后审查成瓶颈，人仍要负责；节流输入 | 独立 AI 审查；人只在 g1 的待确认问题和「需人决定：是」的 g3 出面；任务池排队 | 已覆盖 |
| 20 | Birgitta Böckeler：Harness engineering for coding agent users（2026-04-02） | guides（事前引导）+ sensors（事后反馈），计算型与推理型，快的检查往前放；同一问题反复出现就改 harness | 规则、指南、活文档是 guides；`verify.conf`（计算型）、独立审查（推理型）、`ai-gate.sh`（计算型）是 sensors；同类问题反复出现才提议改规则（`template/AGENTS.md:38`） | 已覆盖；持续漂移检查（死代码、依赖扫描）是项目自己的事 |
| 21 | Kief Morris：Humans and Agents in Software Engineering Loops（2026-03-04） | 人在循环之上：不满意时改 harness 而不是改产物；agent 提改进建议、人批准 | 记忆、活文档、「提议写进本文件，由人决定」（`template/AGENTS.md:38`） | 已覆盖 |

- 改动文件：维护者选 B（2026-11-29），只改 `docs/architecture/modules/guidance.md:19` 的「没测的」清单。
- 影响与风险：本仓库自己的活文档，不在 `template/` 里，不装进接入项目；不动规则、指南和脚本，README、`skill/SKILL.md` 与自检不受影响。

## 2. 任务
> 每次只做一个 `[ ]`；完成后先验证，再勾 `[x]` 并提交。
- [x] Task 1：逐篇评估表（规划时已写进上面的「方案」，只动流程记录）
  - 对应验收：AC-01
  - 涉及文件：`process/specs/active/feat-t-000065/tasks.md`
  - 验证：`grep -c '^| [0-9]' process/specs/active/feat-t-000065/tasks.md` 输出 21，与链接汇总的 21 篇逐一对得上
- [x] Task 2：在并行那条的「没测的」清单里补「宿主自己建的工作区（游离 HEAD、建在仓库目录里）」。括号里两个特征的出处：游离 HEAD 是 Codex app 托管工作区（worktree 文档，据抓取摘要）；建在仓库目录里是 Claude Code 的 `--worktree`，文档 `code.claude.com/docs/en/worktrees` 原文写默认建在仓库根目录的 `.claude/worktrees/<name>/`、新分支 `worktree-<name>`（2026-11-29 核对）
  - 对应验收：AC-02、AC-03
  - 涉及文件：`docs/architecture/modules/guidance.md`
  - 验证：`git diff -- . ':(exclude)process'` 只有这一处；`bash scripts/ai-check-bloat.sh`；`bash scripts/ai-verify.sh --spec feat-t-000065`

## 3. 发现但不碰
> 范围外的问题只记录：位置 / 现象 / 建议归属。
- 审查改进建议 1（引用行号写偏，属于新写内容与事实不符）已当场改：评估表第 1 行补上「关联 Spec」的行号。
- 审查改进建议 2：评估表引 `feat-t-000059/review.md:79` 作「关键问题 2」，该行是第二位审查者的汇总行，数字属实，不改。
- 审查改进建议 3：Q1 选项 B 写「末尾『没测的』清单里加一项」，实际插在清单中间；不违反 AC-02，Q1 是维护者选定时的原文，不改。

## 4. WIP 接力区
> 换工具或换会话前更新；下一个 Agent 先读这里和 `git diff`，不要推倒重写已验证的代码。
- 当前任务：归档
- 已完成：21 篇读完 20 篇，评估表写好（Task 1）；Q1 维护者选 B；`guidance.md:19` 已改（Task 2）；g2 通过；独立审查关键问题 0、建议 3
- 已排除的方案：见评估表各行结论；Q1 的 A、C
- 下一步：改 `guidance.md:19`，正式验证，独立审查，归档
