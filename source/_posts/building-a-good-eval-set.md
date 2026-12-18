---
title: "怎么自己构建一套好用的 Agent 测评集"
date: 2026-12-18 15:40:00
categories:
  - "精读笔记"
tags:
  - "Agent"
  - "评测"
  - "Eval"
  - "工程验证"
---

> 披露：本文为我的个人学习笔记，不是原文翻译或逐字稿；内容依据文末来源整理，部分细节未能独立核对。整理、排版与校对使用了 AI 工具；个人判断与原作者观点请区分阅读。

> http://x.com/dmokafa/status/2131025185046200740

## 测评重要性

测评的重要性：代码需求必须经过测试，但实际很多没有做。

普通代码一般需要经过单元测试、集成测试（跨域、跨端合作）和端到端测试。

> Your agent’s behavior depends on four things: the model, the harness, your instructions and your prompts.

## eval和单元测试的区别

测试 AGENTS.md 中的项目规则(如果可以在hook中约束的规则，没必要放在项目规则中)
用途：去判断一个agent是否有改进
影响agent的因素：model + harness + infrastructure + prompt
因为agent并不是确定性的，所以可能第一次通过第二次失败，所以需要运行多次

![影响 Agent 表现的四个因素（原文配图）](/images/notes/building-a-good-eval-set/01.png)

需要有三个部分：
测试场景、评分机制，分数

![测评的三个部分（原文配图）](/images/notes/building-a-good-eval-set/02.png)

测试场景：

1. 线上事故
2. agent跳过的一些规则
3. cr的时候拒绝的一些pr
   打分方式

![评分方式示例（原文配图）](/images/notes/building-a-good-eval-set/03.png)

评分记录

![评分记录示例（原文配图）](/images/notes/building-a-good-eval-set/04.png)

## eval的方式

1. start every run from zero
   1. 保持干净，只有项目文件和任务，没有记忆，私人skill等具体信息
   2. 保持prompt整洁和正常需求一样包含一些信息，而不是具体的规则
   3. 关注的是最后的状态，而不是agent的最后一条信息，你可以去查看数据库的记录，文件还有发送的消息
   4. 多跑几次

![从零开始的 eval 方法（原文配图）](/images/notes/building-a-good-eval-set/05.png)

1. prompt直接描述需求：比如说优惠券金额大，展示信息出现了负数
2. 代码的项目信息(Agent.md)：完整写信息；简短说使用TDD；不使用规则

![prompt 与项目信息示例（原文配图）](/images/notes/building-a-good-eval-set/06.png)

## 参考来源

- [dmokafa 的 X 帖](https://x.com/dmokafa/status/2131025185046200740)

> 配图来自原文或原视频，仅作说明引用，版权归原作者。
