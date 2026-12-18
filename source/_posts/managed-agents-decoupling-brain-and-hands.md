---
title: "规模化管理 Agent：把大脑和手拆开"
date: 2026-12-18 15:30:00
categories:
  - "精读笔记"
tags:
  - "Agent"
  - "Agent运行时"
  - "Anthropic"
  - "系统设计"
---

> 披露：本文为我的个人学习笔记，不是原文翻译或逐字稿；内容依据文末来源整理，部分细节未能独立核对。整理、排版与校对使用了 AI 工具；个人判断与原作者观点请区分阅读。

> https://www.anthropic.com/research/managed-agents
> https://platform.claude.com/docs/en/managed-agents/overview

Claude 托管代理 Agent

1. 配置化，内建的harness去服务长程任务和异步

Message API：需要自己去写agent loop，做颗粒度的管理

![Message API 与 Managed Agents 的对比（原文配图）](/images/notes/managed-agents-decoupling-brain-and-hands/01.png)

1. 模型的能力提升之后harness之后，原本限制可能就不存在了(类似原来的上下文焦虑，部分功能可能会被模型内化)
2. 首先要解决的问题就是：程序还不存在？过去操作系统通过抽象出了进程和文件(协议抽象可以让上层接口不变的情况下，不关心底层发生的变化)
3. 核心的抽象
   1. session 只在尾部追加的log
   2. harness(循环调用claude还有路由工具调用到相关的基础设施中)
   3. sandbox具体执行的环境
4. 宠物对于人来说是重要的，而牲畜可以忍受丢弃
   1. 所以我们对于服务来说不应该使用一个server去承载，我们可以使用pod去做处理
   2. 当失败的时候对pod做诊断恢复即可
   3. 诊断数据，通常来说我们只有websocket的数据的，但是失败一般是在harness系统中；丢包或者的是异常的数据，但是container内部数据是属于用户的，所以我们可能会缺乏权限去查看
   4. 还有一个问题是：harness假设是在同一个环境中，如果用户想要跑在他们自己的私有云中这个假设就出了问题
5. 我们解决的方案是：把三个模块做分离，每一个都可以单独的替换
   1. harness depart from the container （harness可以启动container和重新起一个运行，这样如果container失败我们不需要重新进行诊断，只需要harness决定重试的时候去调用)
   2. harness也可以被恢复，当harness异常的时候我们可以通过sessionId进行恢复
6. 安全边界：token权限不存储在沙箱中，让agent没办法获取对应的信息
   1. 身份认证可以和资源捆绑在一起/或者是独立在沙箱之外的保险库
   2. 比如说git就会和资源捆绑，自动携带对应的token
   3. 而一些用户工具的访问token则应该是放在单独的保险库中
7. 性能优化
   1. 原来每个会话都需要一个container，需要准备很多的资源
   2. 现在一个应用不需要使用工具等，就不需要等待资源，可以快速的启动
   3. 最终的模型智能难以支撑一个大脑搭配多个container执行，这样的话执行速度也会更加的快

![大脑与手解耦后的执行结构（原文配图）](/images/notes/managed-agents-decoupling-brain-and-hands/02.png)

![托管 Agent 架构（原文配图）](/images/notes/managed-agents-decoupling-brain-and-hands/03.png)

![托管 Agent 的部署结构（原文配图）](/images/notes/managed-agents-decoupling-brain-and-hands/04.png)

## 参考链接

[1] [Scaling Managed Agents: Decoupling the brain from the hands（规模化管理托管 Agent：解耦大脑和手）](https://www.anthropic.com/research/managed-agents)

[2] [Claude Managed Agents 官方文档：Overview](https://platform.claude.com/docs/en/managed-agents/overview)

[3] [Building Effective Agents（构建有效的 AI Agent）](https://www.anthropic.com/research/building-effective-agents)

[4] [Effective Harnesses for Long-Running Agents（长程 Agent 的有效 Harness）](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)

[5] [Effective Context Engineering for AI Agents（AI Agent 的上下文工程）](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)

[6] [Programs as Yet Unthought Of（尚未设想出的程序）](http://www.catb.org/esr/writings/taoup/html/ch03s01.html)

[7] [Harness Design for Long-Running Apps（长程应用的 Harness 设计）](https://www.anthropic.com/engineering/harness-design-long-running-apps)

[8] [The Bitter Lesson（苦涩的教训）](http://www.incompleteideas.net/IncIdeas/BitterLesson.html)

[9] [The History of Pets vs. Cattle（Pets 与 Cattle 的历史）](https://cloudscaling.com/blog/cloud-computing/the-history-of-pets-vs-cattle/)

[10] [相关论文：arXiv:2512.24601](https://arxiv.org/pdf/2512.24601)

[11] [Introducing Advanced Tool Use on the Claude Developer Platform（Claude Developer Platform 高级工具使用介绍）](https://www.anthropic.com/research/advanced-tool-use)

[12] [Anthropic Acquires Stainless（Anthropic 收购 Stainless）](https://www.anthropic.com/news/anthropic-acquires-stainless)

> 配图来自原文或原视频，仅作说明引用，版权归原作者。
