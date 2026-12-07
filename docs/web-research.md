# 长篇小说 Agent 与技能设计：联网研究记录

- 核验日期：2026-12-06（Asia/Hong_Kong）
- 目标：为可复用的 `agent.md` 与长篇创作技能寻找可核验依据，而不是复制截图中的推荐语。
- 方法：按“代理常驻说明、技能格式、长篇任务拆解、结构化记忆、角色/关系连续性、文风编辑、开源长篇实现”逐项检索；优先官方文档、论文摘要与项目原始 README。

## 一、代理说明与技能规范

### 1. AGENTS.md 官方说明

来源：[AGENTS.md 官方网站](https://agents.md/)

可核验要点：

- `AGENTS.md` 是面向 Agent 的项目说明，类似“给 Agent 看的 README”。
- 它是普通 Markdown，没有强制字段；应放项目背景、约定、命令、测试、安全边界等稳定信息。
- 根目录放一份；大型项目可在子目录放更近的说明，冲突时更近的规则优先，用户明确指令优先。
- 因此，本方案把作者控制权、事实/计划边界、写前写后闭环等少量常驻规则放进代理说明，把具体操作流程拆到技能，避免一份超长提示词每轮全量加载。

### 2. Anthropic Agent Skills 与 Claude Code 文档

来源：

- [anthropics/skills 原始 README](https://raw.githubusercontent.com/anthropics/skills/main/README.md)
- [Claude Code：Extend with skills](https://code.claude.com/docs/en/skills)
- 本机 DSH 技能规范参考：`dsh-doc/references/tool-design.md` 与项目根 `AGENTS.md`。

可核验要点：

- 技能是自包含目录，入口为 `SKILL.md`；通用格式含 YAML frontmatter 与 Markdown 正文。
- 本项目约定只使用 `name`、`description` 两个 frontmatter 字段；`name` 用 kebab-case 并与目录同名。
- `description` 同时回答“做什么”和“何时用”，它决定自动触发是否准确。
- 技能正文应保持精简；重复出现的长流程适合做成技能，详细资料放 `references/`，脚本放 `scripts/`，模板放 `assets/`。
- 按需加载能避免把全部写作知识常驻上下文；详细资料必须有清晰名称和可检索路径。

### 3. DSH 本项目约束

来源：本机已安装的 `dsh-doc` 与当前项目文件。

- 项目技能位置是 `.dsh/skills/<skill-name>/SKILL.md`，文件监听会自动发现变化。
- 当前已有 7 个 `cuigengji-*` 技能，负责作品选择、规划、正文、设定、审稿、变量和维护。
- 新技能不得复制这些工具操作手册；应提供长篇创作方法、检查清单和编排规则，并调用现有技能完成实际读写。
- `.build/build-project-skills.mjs` 只重建列出的 7 个目录，不会主动删除额外的新技能目录；但仍应在升级后复查新增技能。

## 二、长篇生成与连续性研究

### 1. AgentWrite / LongWriter：超长任务要分解

来源：[LongWriter: Unleashing 10,000+ Word Generation from Long Context LLMs（arXiv:2408.07055）](https://arxiv.org/abs/2408.07055)

论文摘要报告：长上下文模型的输出长度仍可能受限；其 AgentWrite 管线把超长生成拆成子任务，使现有模型能够生成更长的连贯文本。

对本方案的启示：采用“全书 → 卷 → 剧情段 → 章 → 场景”的层级规划，不把“写一部长篇”当成单次生成任务。该论文支持任务分解思路，不等于证明某一固定章数或节奏公式适用于所有小说。

### 2. RecurrentGPT：每轮生成后更新可编辑记忆

来源：[RecurrentGPT: Interactive Generation of (Arbitrarily) Long Text（arXiv:2305.13304）](https://arxiv.org/abs/2305.13304)

论文摘要描述了逐段生成、更新自然语言长短期记忆，并让人类观察和编辑记忆的机制。

对本方案的启示：每章完成后必须保存“实际发生了什么”的增量记录，而不是只保留最初大纲；记忆应可读、可修改、可追溯。这里的“不会遗忘”是论文对其系统的描述，本方案不把它当作零差错保证。

### 3. NarraWorld：事实、角色认知、开放发展和假设分支要分开

来源：[Shared Worlds, Private Minds: Structured Memory for Long-Form Writing as World Creation（arXiv:2609.32401）](https://arxiv.org/abs/2609.32401)

摘要明确提出：长篇写作需要显式、结构化的故事世界记忆；其系统区分世界事实、角色信念、开放发展和假设分支，并用层级聚合保持高层事件可追溯到来源片段，再按当前情境和预算检索相关记录。

对本方案的启示：

- 已发生事实与候选计划不能混写。
- 角色知道什么要单独记录，不能只记录客观真相。
- 卷/剧情段摘要必须能追溯章节，不可只留不可核验的总述。
- 写前只取本章必要上下文，避免全书资料无差别塞入。

### 4. Remember Me：知识图谱可辅助角色与关系保持

来源：[Remember Me: Enhancing Long-term Character Persistence in LLM-Generated Stories using Knowledge Graphs（arXiv:2612.02922）](https://arxiv.org/abs/2612.02922)

摘要描述了按章生成、规划、知识图谱抽取与下一章生成的多 Agent 管线，并报告了角色和关系保持指标的改善。

对本方案的启示：人物卡、关系边和章节状态更新是合理组成部分；但不能据此宣称某个固定流水线在所有题材上都优于其他方法。

### 5. Story Grid：场景变化与危机选择的一种诊断框架

来源：[The Five Commandments of Storytelling](https://storygrid.com/articles/five-commandments-of-storytelling)

该文把故事单元组织为激励事件、渐进复杂化及转折、危机选择、高潮行动和结果，并强调转折要迫使选择、高潮要由同一人物执行、结果要兑现危机代价。

对本方案的启示：可用“处境改变 → 复杂化 → 选择 → 行动 → 后果”检查场景是否空转。原文使用了较强的一般化表述，本方案只把它当作一种可选方法，不把“每场戏都必须二元危机”等要求当成所有中文网络小说的普遍规律。

## 三、开源写作 Agent 的可借鉴机制

### 1. Oh Story

来源：

- [项目 README](https://raw.githubusercontent.com/zenstory-ai/oh-story-claudecode/main/README.md)
- [架构说明](https://raw.githubusercontent.com/zenstory-ai/oh-story-claudecode/main/docs/architecture.md)
- [长篇人物一致性说明](https://raw.githubusercontent.com/zenstory-ai/oh-story-claudecode/main/docs/ai-long-novel-character-consistency.md)

已核验的项目自述机制：

- 长篇使用设定、大纲、正文、追踪分目录；写前读取必要状态，写后回写。
- 区分稳定角色设定与当前角色状态；区分作者真相与读者已知。
- 使用全书/卷/章细纲、伏笔清单、逐章增量记录和单源状态数据。
- 检查分为硬性错误与需要人工判断的文风建议，避免把所有句式命中都当成错误。
- 其“14 个技能、平台覆盖、效果示例”等属于项目自述；本方案只吸收结构机制，不引用截图中的动态星数，也不宣称独立复现其效果。

与本项目的适配：催更姬已经提供正文、规划画布、设定图谱、创作记忆和版本控制，因此不需要再复制一套文件型小说数据库；新增技能只补充方法、编排和验收。

### 2. No AI Slop

来源：

- [项目 README](https://raw.githubusercontent.com/petergyang/no-ai-slop/main/README.md)
- [原始 SKILL.md](https://raw.githubusercontent.com/petergyang/no-ai-slop/main/skills/no-ai-slop/SKILL.md)

可借鉴点：

- 区分“只检测”与“直接改写”。
- 保留作者词汇、节奏、幽默与不确定性，做最小有效修改，而非统一磨成光滑模板。
- 用可指认的句式模式作证据，不猜测文本是否由 AI 写成。
- 原文是英文写作导向，其中禁用词和句式不能机械照搬到中文小说；中文技能应改成“结合语境复核”，不能把对话、情绪或必要修辞一刀切。

### 3. antislop

来源：[miqdadbadjuber/anti-slop 原始 README](https://raw.githubusercontent.com/miqdadbadjuber/anti-slop/main/README.md)

可借鉴点：把规则当过滤器而不是取代创作方向的风格指南；核心规则和专项技能分离；检查应给出具体证据。其重点包含 UI/代码，不是长篇小说的直接方法来源。

## 四、检索边界与失败记录

- Anysearch 返回免费额度耗尽，未获得其结果；没有把这次调用计作有效证据。
- 另一搜索通道出现超时，后续改为直接访问官方文档、arXiv 和 GitHub 原始文件。
- 中文 Bing 的一次宽泛查询返回了明显无关结果，已丢弃，不用于结论。
- “穷举”在这里按主题矩阵尽可能覆盖关键设计维度，不声称遍历整个互联网。写作技法的具体内容主要来自用户收集的 1095 张图片；联网资料用于校验 Agent 架构、记忆和技能工程。
- 所有论文结论只用于支持设计方向；实际长篇质量仍需通过真实章节、跨章检查和作者审稿验证。

## 五、落到本方案的设计决定

1. 常驻代理说明只保留作者主权、事实/计划边界、按需取材、单章单写手、写后同步和版本安全。
2. 新增技能保持少而清晰：`cuigengji-story-design` 负责开书与分层/节奏/伏笔设计，`cuigengji-continuity` 负责跨章时间线/知情/伏笔取证，`cuigengji-style` 负责样本校准与去套路化。
3. 现有 `cuigengji-plan/write/revise/memory` 继续负责实际落盘，新技能不得绕开版本检查或另造正文数据库。
4. 每章必须有可核验的目标、障碍、变化、结果与章尾问题；但不得把“每章必须反转”“固定几句一钩子”等经验规则当普遍定律。
5. 伏笔、时间线、人物知情和当前状态按章节位置核查；未来规划不能倒灌进前文。
6. 所有审稿先区分事实错误、连续性问题、节奏问题和主观文风建议；检测命中不是自动改写许可。
