---
title: "智能体研发工作流：Lauren Tan 访谈笔记"
date: 2026-12-18 14:20:00
categories:
  - "讲座笔记"
tags:
  - "AI编程"
  - "工程验证"
  - "Agent技能"
  - "Lauren Tan"
---

> AI 使用披露：本文的整理、排版与校对使用了 AI 工具；内容以我的原始笔记和文末来源为准。原文附带的 PDF 讲义未上传。

Matt Pocock 对谈 Lauren Tan（poteto，pstack 作者）。访谈围绕她所述的单月约 2,500 个 PR 上生产的经历，讨论怎样让智能体逐步承担开发、验证和合并。这个数字是访谈案例，适合用来理解工作流的规模，比较团队产出时还需要变更粒度、缺陷和返工等数据。

## 核心观点

### 1. 信任来自可重复的验证

Lauren 做 Cursor 的 Agents 窗口性能优化时，需要自己在 Chrome DevTools 看火焰图和堆快照，再把观察结果转述给智能体。她把这种充当工具中转的状态称为 _meat proxy_。一旦智能体能自己运行应用、操作界面并获取指标，就可以根据同一套评价标准反复尝试和验证。性能任务需要可重跑的场景和稳定的度量，否则智能体很难判断一次修改是否真的改善了体验。

### 2. 让代码库承担能明确表达的约束

类型系统和 lint 可以把团队已经达成共识的规则变成即时反馈。访谈还谈到按功能组织目录，让实现与修改边界更容易定位。发现重复错误时，先判断它是否可以被机械检测。能检测就考虑写入 lint、类型或测试。涉及上下文和权衡的判断，保留在 Skill 或人工评审中。

确定的操作可以交给 CLI，例如用 codemod 做 AST 转换，或用脚本重复运行性能场景。Skill 则记录什么时候运行、怎么看结果、下一步怎么取舍。两者结合，可以让多次运行共享同一份验证标准。

### 3. 分开看内外两层循环

- **内循环处理一个任务。** 取得足够上下文，复现问题，修改代码，运行应用或测试，依据结果迭代。多个验证智能体可以分别检查改动，但每项检查仍需要可解释的通过依据。
- **外循环持续接收工作。** 访谈中的 Grok Bot 监听 Slack、X、邮件或 Linear 的反馈，Cursor Projects 中的协调智能体接收任务并分派。Lauren 会从提交历史抽查，并把遇到的典型问题反馈给工作流。
- **维护循环积累经验。** 回看真实聊天记录，找出反复出现的错误、缺失的上下文和有效的操作步骤。Lauren 举了 pstack 的 Recall Skill：在新会话里提取此前排查相关问题的经验，减少每次从头解释。

### 4. 用可逆性和可验证性决定授权范围

访谈把一些 PR 比作双向门，合并后可以回退。难撤销或影响重大的动作则是单向门，需要更强的检查。决定是否放开自动合并时，除了能否回滚，还要问验证能覆盖哪些后果。例如代码回退并不能恢复已经被改写的数据。对于这类改动，可以由智能体准备验证材料和回滚方案，再由人决策。

## 回看索引

下表链接使用英文原版章节时间；两版时长略有差异。

| 时间                                                         | 主题                                             |
| ------------------------------------------------------------ | ------------------------------------------------ |
| [01:48](https://www.youtube.com/watch?v=MN9dGgmLyso&t=108s)  | 信任阶梯，从盯着一个智能体到让它直接使用调试工具 |
| [06:22](https://www.youtube.com/watch?v=MN9dGgmLyso&t=382s)  | 领域经验和共用语言                               |
| [10:31](https://www.youtube.com/watch?v=MN9dGgmLyso&t=631s)  | 用米其林厨房理解标准、分工和手艺                 |
| [15:12](https://www.youtube.com/watch?v=MN9dGgmLyso&t=912s)  | 验证、性能迭代和确定性 CLI                       |
| [24:52](https://www.youtube.com/watch?v=MN9dGgmLyso&t=1492s) | 环境、类型与代码约束                             |
| [32:55](https://www.youtube.com/watch?v=MN9dGgmLyso&t=1975s) | 内外循环与并行扩张                               |
| [40:10](https://www.youtube.com/watch?v=MN9dGgmLyso&t=2410s) | Grok Bot 和 Cursor Projects 的分工               |
| [45:28](https://www.youtube.com/watch?v=MN9dGgmLyso&t=2728s) | 日常维护与缓冲处理                               |
| [49:15](https://www.youtube.com/watch?v=MN9dGgmLyso&t=2955s) | 自动合并后的抽查与纠偏                           |
| [55:44](https://www.youtube.com/watch?v=MN9dGgmLyso&t=3344s) | 单向门、回滚和可验证的领域                       |
| [59:28](https://www.youtube.com/watch?v=MN9dGgmLyso&t=3568s) | 从会话记录抽取经验并组合 Skill                   |

## 复习时可以推演的场景

挑一个经常需要人工转述日志或操作界面的低风险任务。先定义可复现的输入和通过标准，再让智能体自己收集证据、提出修改并重新验证，保留人工合并。复盘时记录它仍然需要人补充的上下文、漏判的失败和重复性操作，再决定哪一项值得固化为脚本、规则或 Skill。

## 来源

- [B 站中文配音版](https://www.bilibili.com/video/BV1UEHq63EoG)
- [Matt Pocock 发布的英文原访谈](https://www.youtube.com/watch?v=MN9dGgmLyso)
- [英文访谈转写与章节](https://mwolf.dev/library/live-poteto-creator-of-pstack-on-shipping-1-000-s-of-pr-s-a-month-at-spacex/live-poteto-creator-of-pstack-on-shipping-1-000-s-of-pr-s-a-month-at-spacex)

正文为中文归纳。复习推演为整理者延伸。
