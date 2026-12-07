# Long Novel Agent

一套面向中文长篇小说的创作知识库与 Agent 技能包，帮助你完成：

- 开书定位、阅读承诺与持续冲突设计；
- 全书—卷—剧情段—章—场景的滚动细化；
- 人物、关系、群像、世界规则与势力维护；
- 跨章时间线、角色知情、伏笔与追溯改稿核查；
- 作者样本文风校准、对话与情绪描写、去套路化修改。

本仓库只包含**最终成品**。原始图片、逐页 OCR、OCR 汇编、本地依赖、缓存和权限备份均不发布。

## 目录

```text
agent.md                     创作协作总则与技能路由
NOVEL-AGENT-GUIDE.md         使用、迁移和请求示例
小说创作知识库/              按主题整理的中文写作指南
.dsh/skills/                 3 个可复用的长篇小说专项技能
  cuigengji-story-design/    开书、结构、节奏与伏笔
  cuigengji-continuity/      跨章连续性与角色知情核查
  cuigengji-style/           作者样本校准与去套路化
docs/                        研究、前段主题笔记和质量摘要
LICENSE                     CC BY 4.0
NOTICE.md                   第三方内容与使用边界
```

![Long Novel Agent：操作与维护全景图](docs/assets/operations-maintenance.svg)

## 快速开始

### 只阅读写作方法

直接打开 [小说创作知识库](小说创作知识库/README.md)。知识库本身不依赖任何特定 Agent 或软件。

### 在 DeepSeek Harness + 催更姬中使用

本方案依赖第三方开源插件 [催更姬 / dsh-cuigengji-plugin](https://github.com/mistnest/dsh-cuigengji-plugin)。整理时参考的版本是 `0.7.1`；插件源码采用 MIT 许可证。本仓库不包含催更姬本体，请按其官方说明自行安装并遵守其许可证。

1. 克隆仓库到你的小说工作区：

   ```bash
   git clone git@github.com:wuzhishao/long-novel-agent.git
   ```

2. 保留 `.dsh/skills/` 下的三个技能目录，并确保已安装、启用催更姬及其原有技能。
3. 新会话中显式引用 `agent.md`，或将其中适合你的部分合并进工作区的 `AGENTS.md`。
4. 先试一条开书请求：

   ```text
   @agent.md 使用 cuigengji-story-design。
   我想写一本[题材/平台/大致篇幅]的长篇小说，核心想法是[一句话脑洞]。
   请给我阅读承诺、主角目标、持续冲突和 3 个有实质差异的主线方案。
   再整理全书粗纲、第一卷方向和近期 3 章任务卡。
   先不写正文，采用方案由我拍板。
   ```

更多请求见 [NOVEL-AGENT-GUIDE.md](NOVEL-AGENT-GUIDE.md)。

### 在其他 Agent 中使用

可以复用知识库、模板和技能中的写作方法。涉及 `cuigengji_*` 工具名、章节版本、规划画布或设定卡的部分，需要改成目标宿主真实具备的能力；不要保留不存在的工具调用。

## 三个技能的分工

| 技能 | 适用任务 | 边界 |
| --- | --- | --- |
| `cuigengji-story-design` | 新开小说、重定主线、设计新卷、近期章节序列、节奏与伏笔 | 不替代规划工具，不直接写正文 |
| `cuigengji-continuity` | 跨章时间线、多线并行、人物知情、伏笔状态、追溯改稿 | 默认只读取证，不存第二套状态库 |
| `cuigengji-style` | 作者样本校准、叙述距离、整卷声口、去套路化 | 不另开正文写入路径，不用永久禁词表 |

每个技能的 `SKILL.md` 保持简短，详细模板和素材地图放在对应 `references/` 中，按需加载。

## 内容质量与来源

- 资料整理覆盖 1095 张文字图片、49 个目录。
- 两套本地 OCR 均完成全量识别，66 个候选页另做视觉复核。
- 最终知识库保留来源页码、适用边界、冲突裁决和待核事项，不把经验帖中的固定章数、百分比或宣传词当成普遍定律。
- 原始图片和 OCR 文件不随仓库发布；本仓库的成品文档不依赖它们即可阅读。
- 详见 [质量摘要](docs/ocr-quality-review.md) 和 [视觉复核汇总](docs/visual-review-summary.md)。

## 许可证与署名

本仓库原创整理、模板和技能内容采用 [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)，署名：`wuzhishao`。

你可以使用、修改和再发布，但需保留适当署名、许可链接和变更说明。第三方来源、引文与原作权利仍归各自权利人，详见 [NOTICE.md](NOTICE.md)。
