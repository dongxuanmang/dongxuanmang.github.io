---
title: "用 AI 做 Code Review：把评审变成边写边检查的闭环"
date: 2026-12-18 16:00:00
categories:
  - "精读笔记"
tags:
  - "代码审查"
  - "AI编程"
  - "Claude Code"
---

> 披露：本文为我的个人学习笔记，不是原文翻译或逐字稿；内容依据文末来源整理，部分细节未能独立核对。整理、排版与校对使用了 AI 工具；个人判断与原作者观点请区分阅读。

> 文章：https://x.com/addyosmani/status/2114604912520921136

1. 内部代码生成的比例已经到达了90%，但是代码错误回滚的比例达到了40%
2. code review已经很难做到每一行都自己检测了，所以需要一些自动化的方式，能够一边实现新的代码一边检测，就像spellcheck一样
3. code review的两个核心目的
   1. 修复bug纠正问题
   2. 维护代码中的一些共识问题

![Addy Osmani 原帖配图：AI Code Review](/images/notes/cc-code-review/01.png)

怎么判断一个模型是否最新的模型，是否存在被路由到低端的模型

4. CLAUDE.md项目文件描述技术栈，习俗，目标，非目标 REVIEW.md描述cr关系的问题，什么是代码错误的，哪些文件需要忽略等
5. 每一个pr需要先经过ai review然后在做人工的cr；diff针对的整个代码库和作者的意图，需要考虑功能是否会影响其他的模块。

## 参考来源

- [Addy Osmani 的 X 帖](https://x.com/addyosmani/status/2114604912520921136)

> 配图来自原文或原视频，仅作说明引用，版权归原作者。
