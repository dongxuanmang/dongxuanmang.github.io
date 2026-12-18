---
title: "Matt Pocock 短记：幻觉、深模块与 AI Hero"
date: 2026-12-18 16:30:00
categories:
  - "精读笔记"
tags:
  - "AI编程"
  - "模型幻觉"
  - "上下文工程"
  - "软件设计"
  - "Matt Pocock"
---

> 披露：本文为我的个人学习笔记，不是原文翻译或逐字稿；内容依据文末来源整理，部分细节未能独立核对。整理、排版与校对使用了 AI 工具；个人判断与原作者观点请区分阅读。

## 为什么会发生幻觉

**幻觉的种类**

- 内在幻觉：忽略上下文。
- 外在幻觉：模型知识不够，或训练之后缺失的数据导致回答错误。

**常见幻觉**

- 事实错误
- 捏造事实
- 上下文幻觉

**存在幻觉的原因**

> 模型训练的时候，奖励函数会鼓励模型去猜，而不是直接回答它不懂。

**解决方案**

1. 用 web search 等工具获取外部知识。
2. 对于上下文错误，需要自己检查一遍。

## 深模块：为什么代码库比 prompt 更影响 AI 编程效果

> 来源视频：[Matt Pocock 科普：为什么代码库比 prompt 更影响 AI 编程效果？](https://bilibili.com/video/BV1MqbB6YEQM)
>
> 延伸：[《软件设计哲学》中文资料](https://github.com/yingang/aposd2e-zh)

1. 代码中会有不同的模块，但模块之间的引用关系往往只存在人的脑子里，比较混乱。AI 拿到一个代码库时，没有办法快速分辨每个部分。
2. 深模块（出自《软件设计哲学》）
   1. 核心是让软件系统设计容易导航、容易修改、容易测试。
   2. 每一个模块只暴露一个导出接口，内部细节不关心，只需要做好测试和设计。
   3. AI 只需要看每个模块的暴露部分，就能很快理解项目。
   4. effect 相关的视频（怎么做到无缝模块化）。

## AI Hero：Real Engineer 与 AFK 模式

> 课程来源：Matt Pocock 的 AI Hero 相关视频；我主要看 B 站中英文字幕对照学习。

### Real Engineer

1. AFK 模式是什么？为什么它不需要人一直盯着 Agent？

## 参考来源

- [Why LLMs Hallucinate (and how to stop them) — Matt Pocock](https://www.youtube.com/watch?v=9VNG0h4pLh0)
- [Matt Pocock 科普：为什么代码库比 prompt 更影响 AI 编程效果？](https://bilibili.com/video/BV1MqbB6YEQM)
- [AI Hero by Matt Pocock（GitHub 组织）](https://github.com/ai-hero-dev)
- [《软件设计哲学》中文资料](https://github.com/yingang/aposd2e-zh)
