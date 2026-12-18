---
title: "Matt Pocock 新技能实战笔记：handoff、prototype、review 与写作三件套"
date: 2026-12-18 16:50:00
categories:
  - "精读笔记"
tags:
  - "AI编程"
  - "Agent技能"
  - "代码审查"
  - "Matt Pocock"
---

> AI 使用披露：本文的整理、排版与校对使用了 AI 工具；内容以我的原始笔记和文末来源为准。

[中配视频](https://bili2233.cn/im5EDDa) · [Matt 英文原版](https://www.youtube.com/watch?v=DNqsMXH6Eog) · [上一份工作流笔记](/2026/12/18/matt-pocock-experience/)

时间点来自 Matt 英文原版（2026 年 5 月 12 日）。中配短链未能直接核对，以下按英文原版章节与仓库源码整理。视频里的 /review 对应本文查阅的源码快照中的 /code-review，写作技能在该快照仍放在实验目录。

## 章节索引

| 英文原版                                                    | 内容                             |
| ----------------------------------------------------------- | -------------------------------- |
| [00:12](https://www.youtube.com/watch?v=DNqsMXH6Eog&t=12s)  | /handoff，把下一项工作交给新会话 |
| [03:49](https://www.youtube.com/watch?v=DNqsMXH6Eog&t=229s) | /prototype，用临时原型验证设计   |
| [06:39](https://www.youtube.com/watch?v=DNqsMXH6Eog&t=399s) | Bug 修复与提示词改进             |
| [09:04](https://www.youtube.com/watch?v=DNqsMXH6Eog&t=544s) | 实验中的 /writing-\*             |
| [11:03](https://www.youtube.com/watch?v=DNqsMXH6Eog&t=663s) | /review，分别审规范与规格        |

## /handoff：给下一会话一份能开工的信息

我会在访谈中出现可独立验证的问题时使用它。例如讨论审批流程时，需要确认「撤回后能否重提」，就让当前会话写一份只围绕这个问题的交接。新会话收到任务目标、关键决定、待解问题、现有文档引用和建议技能。原讨论保留，等原型给出结论后再回来继续。

源码要求把交接写到系统临时目录，附上建议调用的技能。已有规格、ADR、Issue 或提交通过路径或链接引用，避免复制内容。敏感信息要脱敏。用于跨机器或长期接力时，我会另把确需保留的结论存到项目文档。

> 使用 /handoff。下一会话只验证「撤回后能否重提」。写明已确认的规则、尚未确定的问题、证据路径、建议调用的技能和回传要求。

[handoff 源码](https://github.com/mattpocock/skills/blob/bbadaa631c37af594e5a05c9cefacd9956136b18/skills/productivity/handoff/SKILL.md)

## /prototype：用可操作的东西回答一个设计问题

- **逻辑原型**：用一个可双击打开的 HTML 演示状态转换。试跑正常路径和边界路径，操作后展示关键状态。
- **界面原型**：在同一入口做出明显不同的几种布局或交互，便于直接切换比较。优先验证影响决策的差异。

源码默认用内存状态，要求原型易启动，并记录它回答了什么问题。采用某个方案后，我会把结论和边界例子写回规格。如需保留原型供评审，给出单独的分支或文件引用。

> 使用 /prototype。做一个本地可打开的逻辑原型，验证「撤回后重提」的状态变化。覆盖提交、撤回、重提和重复点击，并显示每次操作前后的状态。

[prototype 源码](https://github.com/mattpocock/skills/blob/bbadaa631c37af594e5a05c9cefacd9956136b18/skills/engineering/prototype/SKILL.md)

## /review：两份评审用同一个 diff

先明确比较基线与规格来源。一个子 Agent 查变更是否遵循仓库规范，另一个查变更是否符合规格。两边各自形成结论，由主 Agent 汇总。源码快照使用从共同祖先到 HEAD 的三点 diff，因此未提交的工作区改动要明确纳入范围。缺少规格时，需要把规格轴的证据缺口说清楚。

> 使用 /code-review。以 main 为比较基线，以指定规格为验收来源。分别给出规范问题和规格偏差，附上位置、复现条件及影响。

[code-review 源码](https://github.com/mattpocock/skills/blob/bbadaa631c37af594e5a05c9cefacd9956136b18/skills/engineering/code-review/SKILL.md)

## /writing-\*：先找材料，再定顺序，最后成文

1. **writing-fragments**：用访谈挖素材，把口述经验、例子、反例和表达片段积累成文档。
2. **writing-beats**：挑出读者需要经历的几个认知节点，比较叙述顺序。一个概念被后文依赖前，先给定义或示例。
3. **writing-shape**：按已选路线逐段组织成文，检查论述是否连贯、例子能否支撑判断，以及表达是否符合自己的口吻。

拿自己的演讲稿练习时，我会先口述一次 Agent 交接失败的经历，再试「从故障开场」和「从一次成功接力开场」两条路线。选定后再写成段落。

[fragments](https://github.com/mattpocock/skills/blob/bbadaa631c37af594e5a05c9cefacd9956136b18/skills/in-progress/writing-fragments/SKILL.md) · [beats](https://github.com/mattpocock/skills/blob/bbadaa631c37af594e5a05c9cefacd9956136b18/skills/in-progress/writing-beats/SKILL.md) · [shape](https://github.com/mattpocock/skills/blob/bbadaa631c37af594e5a05c9cefacd9956136b18/skills/in-progress/writing-shape/SKILL.md)

## 不依赖项目的最小练习

在临时目录选一个有状态转换的小问题。会话 A 明确要验证的问题并生成 handoff，会话 B 只凭交接做单页原型并写下观察，会话 A 根据观察定规则。以后有实际 diff 时再练双轴评审。验收时检查三件事：B 是否能独立开工，原型是否回答了交接里的问题，结论是否写到下次还能找到的位置。

## 参考来源

- [B 站中配视频](https://bili2233.cn/im5EDDa)
- [Matt Pocock 英文原版：New Skills!](https://www.youtube.com/watch?v=DNqsMXH6Eog)
- [Matt Pocock 的 skills 仓库](https://github.com/mattpocock/skills/tree/bbadaa631c37af594e5a05c9cefacd9956136b18)
