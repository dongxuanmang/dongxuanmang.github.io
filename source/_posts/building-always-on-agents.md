---
title: "Building always-on agents：常驻 Agent 的五个核心部件"
date: 2026-12-18 16:10:00
categories:
  - "精读笔记"
tags:
  - "Agent"
  - "持久化智能体"
  - "Anthropic"
  - "上下文工程"
---

> 披露：本文为我的个人学习笔记，不是原文翻译或逐字稿；内容依据文末来源整理，部分细节未能独立核对。整理、排版与校对使用了 AI 工具；个人判断与原作者观点请区分阅读。

[Building always-on agents — William Hu, Anthropic](https://claude.com/resources/articles/building-always-on-agents)

1. 其实本质也是persistent agent，相当于一个持续在线的，具备自主性，还有要一个持续学习的能力，长上下文连贯(super agent文章的核心概念)
2. 概念属于一个复兴， 本质是模型能力增强了，使得这个成为了可能；还有就是对于一些常驻任务来说也会有收益，比如说代码测评

![常驻 Agent 的概念图（原文配图）](/images/notes/building-always-on-agents/01.png)

## 持久化agent背后的循环

1. 实际说的持久化并不是一直运行，而且运行和休息交替的
2. 完成的一个循环
   1. 接受到用户的一个event
   2. 启动一个session，记录轨迹信息等
   3. 提高运行一个run，执行完成返回结果
   4. sleep等待下一个

## 核心的原理

> The surrounding architecture of an always-on agent has five core primitives: an event inbox, timers, memory, permissions, and an outbox.

### event inbox

1. event收件箱相当于queue队列，可以做备份和错误恢复
   1. 实现方式：事件记录表，可以放在数据库中
   2. handler处理器，提供http端口暴露对外，然后把事件写入到数据库中
   3. 读取的方法，根据调度的规则提供对应的事件
   4. 可以对事件去除重复防止重复执行
   5. 这个是没有做并行度处理的方案
2. handler新增之后会通知worker去读取准备中的事件；只有用户回复消息，还有从之前的会话resume的才会持续之前的工作，否则都是新会话
3. 主要一些实现细节
   1. handler处理要快，因为有些过慢会被认为是超时
   2. inbox本质是数据源，需要当失败的时候能够直接重新用新的worker重启(recovery)
   3. 一个事件只能同时存在一个active的worker(run是并行的，worker的本质是一次性只会提交一个run，提交之后可以继续提交下一个)
   4. 多个pending的事件应该批量处理，应该把多个用户的回复压缩到一起，然后一次性回答

![事件收件箱与 worker 处理流程（原文配图）](/images/notes/building-always-on-agents/02.png)

### timer调度器/交互机制

> 主要的两个类似follow-up和schedule

1. 定时任务处理机制
2. 还有一个的agent自己设置的deadline
3. 自己有另外一张数据库表去存储相关的信息(感觉是在模拟trigger的简化实现的方式)
4. 调度器后端机制去校验
   1. 扫描到达截止时间的事件
   2. 如果是follow-up->done，如果是定时任务则准备下一次
   3. 在定时任务加入到event inbox通知处理

![定时器与调度机制（原文配图）](/images/notes/building-always-on-agents/03.png)

### memory(state管理)

1. 依靠记忆系统去维护他的连续性
2. 存储格式可以采用文件的方式存储记忆
3. 记忆系统应该存储的是agent没办法再次查看的信息，如果一些基础信息能够直接获取的就应该只是保存一个指针引用(业务地图中也是这个思想啊)
4. 存储的内容分类
   1. 用户的指令，用户经常下达的要求指令可以保存，避免用户一直手动指挥agent(指令，行为和习惯)
   2. 用户提醒和笔记等，用户纠正的行为；当文件越来越多的时候可以做切分，然后做索引优化
   3. 读取过去其他会话的一些历史的信息(通信的方式)
   4. 任务的进行时的文件(已经在进行的任务进度，包括后期的恢复等)
   5. 还有dreaming做梦环节，可以对过去会话做总结，整理到最新的记忆中，淘汰掉一些过期的记忆(这部分是在上下文中变化可能会造成缓存优化失效)
   6. 当持续运行之后不管是压缩还是新会话都会面临一个丢失上下文的问题，所以有一些核心的信息需要保管在记忆系统或者是状态中

![记忆与状态管理（原文配图）](/images/notes/building-always-on-agents/04.png)

### permission 权限管控

认证的三种模式

1. defer tool：用户自己管理需要使用到工具，对这些工具放开权限
2. auto mode：依赖模型去判断危险等级，是否有必要人工校验
3. 身份认证：存储身份凭证
   1. 可以和资源已存储
   2. 也可以存在在外部的保险库中
4. 还有一个组件是dispatcher的路由器

### outbox

1. 返回对应的给用户，做一些格式化
2. 还有最终汇总而不是每一步都实时展示给用户
3. 结束可能有三个原因
   1. 没有信息需要发送了
   2. 需要询问用户一些问题，做交互
   3. 调用工具需要权限

## 实际例子

![常驻 Agent 的一个实际例子（原文配图）](/images/notes/building-always-on-agents/05.png)

其实少了environment，还有tool/MCP，还有recovery

记忆只读不可修改可以避免失效还有dream

## 文章内链接整理

- [Building effective agents](https://www.anthropic.com/research/building-effective-agents)
- [Opus 5.5 长程编码基准的成本与智能优化说明](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)
- [从零构建 Agent 自动化](https://claude.dev/blog/building-effective-agent-automations/)
- [Claude Agent SDK](https://claude.com/resources/articles/building-agents-with-the-claude-agent-sdk)
- [Agent 基础设施](https://claude.com/resources/articles/dont-let-infrastructure-slow-down-your-agent-build)
- [Claude Code 自动记忆](https://code.claude.com/docs/en/memory)
- [Messages API Memory Tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool)
- [Agent 记忆的组成](https://www.anthropic.com/research/components-of-agent-memory)
- [Prompt caching（提示词缓存）](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- [Context compaction（上下文压缩）](https://platform.claude.com/docs/en/build-with-claude/compaction)
- [Agent 身份与访问模型](https://claude.com/resources/articles/agent-identity-access-model)
- [安全部署 AI Agent](https://code.claude.com/docs/en/agent-sdk/secure-deployment)
- [生产环境中的 Auto mode](https://claude.com/resources/articles/auto-mode-in-production)
- [Claude Code Auto mode 的实现](https://www.anthropic.com/research/claude-code-auto-mode)
- [保护编码 Agent 的企业指南](https://claude.com/resources/articles/enterprise-guide-to-securing-coding-agents)
- [Claude Code Hooks 参考](https://code.claude.com/docs/en/hooks)
- [MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview)
- [自动化评估设计与迭代优化](https://claude.dev/blog/automating-eval-design-and-hillclimbing/)
- [Managed Agents 中的记忆](https://platform.claude.com/docs/en/managed-agents/memory)
- [Managed Agents Dreams](https://platform.claude.com/docs/en/managed-agents/dreams)
- [扩展 Managed Agents：稳定接口](https://www.anthropic.com/research/managed-agents)
- [使用 Vault 管理身份凭证](https://platform.claude.com/docs/en/managed-agents/vaults)
- [Managed Agents 权限策略](https://platform.claude.com/docs/en/managed-agents/permission-policies)
- [Managed Agents 定时部署](https://platform.claude.com/docs/en/managed-agents/scheduled-deployments)
- [何时将子 Agent 折叠进主 Agent 循环](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop)

## 参考来源

- [Building always-on agents — William Hu, Anthropic](https://claude.com/resources/articles/building-always-on-agents)

> 配图来自原文或原视频，仅作说明引用，版权归原作者。
