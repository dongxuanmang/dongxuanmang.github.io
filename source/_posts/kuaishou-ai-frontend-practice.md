---
title: "快手大前端多端 AI 实践方案"
date: 2026-12-18 14:40:00
categories:
  - "讲座笔记"
tags:
  - "知识库"
  - "AI编程"
  - "LLM-Wiki"
  - "OKF"
---

> 披露：本文为我的个人学习笔记，不是原文翻译或逐字稿；内容依据文末来源整理，部分细节未能独立核对。整理、排版与校对使用了 AI 工具；个人判断与原作者观点请区分阅读。

> 原始推特：https://x.com/xiaogaifun/status/2130659734219018551
> 视频号视频链接：https://mp.weixin.qq.com/s/HeHVpAqaejRYFFPNQ_tBFA

现在的难题，市面上AI的能力一直在提升，大家都在焦虑，指标不断上升，但是在大型工程上AI一次完成率不到5成
让AI托付复杂任务，需要解决两个事情：自主减少人工介入；高质量减少重复返工和测试进入

## 知识存储形式

1. LLM Wiki 和 OKF
2. 知识的组织形式：第一种是本体论，对代码中类、方法的关系建立起一个实体(其实本质是一个UML的设计图)

![快手大前端多端 AI 实践方案截图 1](/images/notes/kuaishou-ai-frontend-practice/01.png)

![快手大前端多端 AI 实践方案截图 2](/images/notes/kuaishou-ai-frontend-practice/02.png)

![快手大前端多端 AI 实践方案截图 3](/images/notes/kuaishou-ai-frontend-practice/03.png)

![快手大前端多端 AI 实践方案截图 4](/images/notes/kuaishou-ai-frontend-practice/04.png)

![快手大前端多端 AI 实践方案截图 5](/images/notes/kuaishou-ai-frontend-practice/05.png)

![快手大前端多端 AI 实践方案截图 6](/images/notes/kuaishou-ai-frontend-practice/06.png)

![快手大前端多端 AI 实践方案截图 7](/images/notes/kuaishou-ai-frontend-practice/07.png)

组织方式类似skill系统，让ai按需加载

QA：知识库怎么更新？更新的节点是什么样的？

1. 封板的时候可以做一些增量的更新
2. 平时第一次用人工 + AI搜索的方式构建一个粗略的知识库，然后在MR上继续做增量处理
3. 平时获取MR还有代码库做更新；还有实时获取的时候可以做知识库的校验

QA：知识库的数据源有不同的类型或来源时怎么办？

4. 先确定具体是什么问题，需要哪些数据；如果有私域还需要一定内部知识

## 参考来源

- [原始推文](https://x.com/xiaogaifun/status/2130659734219018551)
- [视频号视频](https://mp.weixin.qq.com/s/HeHVpAqaejRYFFPNQ_tBFA)

> 配图来自原文或原视频，仅作说明引用，版权归原作者。
