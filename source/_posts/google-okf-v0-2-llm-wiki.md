---
title: "Google OKF v0.2 与 LLM Wiki"
date: 2026-12-18 15:00:00
categories:
  - "讲座笔记"
tags:
  - "AI"
  - "LLM-Wiki"
  - "OKF"
  - "知识库"
---

> AI 使用披露：本文的整理、排版与校对使用了 AI 工具；内容以我的原始笔记和文末来源为准。原文附带的 PDF 讲义未上传。

杰森的效率工坊 · 11 分 07 秒 · [观看原视频](https://www.youtube.com/watch?v=84f57E3dxj8)

LLM Wiki 提供用 Markdown 和链接组织知识的思路。Google 的 Open Knowledge Format（OKF）为这类知识库提供可移植的文件约定，让不同工具能够识别条目类型、追踪来源、检查审核记录，并判断内容何时需要复查。视频讨论的是 v0.2，以下以视频中文字幕为基础，并用官方规范校对字段语义。

## 知识包的基本结构

| 视频位置                                                    | 内容                                                                                                                                      |
| ----------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| [00:00](https://www.youtube.com/watch?v=84f57E3dxj8&t=0s)   | 不同团队用不同格式组织知识，智能体读写时需要适配。                                                                                        |
| [00:58](https://www.youtube.com/watch?v=84f57E3dxj8&t=58s)  | OKF 用 Markdown 保存正文，用 YAML frontmatter 提供机器可读的元数据。                                                                      |
| [01:50](https://www.youtube.com/watch?v=84f57E3dxj8&t=110s) | 一个目录是知识包，一个 Markdown 文件是一个知识条目（concept）。例如 `concepts/agent-memory.md` 的条目路径 ID 是 `concepts/agent-memory`。 |
| [03:33](https://www.youtube.com/watch?v=84f57E3dxj8&t=213s) | `index.md` 负责导航，`log.md` 按日期记录重要变化。两者是保留文件名，可按目录使用。跨条目链接使用标准 Markdown 链接。                      |

每个条目必须有 YAML frontmatter，其中唯一总是必填的字段是 `type`。`title` 和 `description` 有助于生成索引和判断相关性。视频把检索过程类比为渐进式披露：先找入口和条目描述，再按需读取正文。实际读取策略由消费端实现。

## v0.2 的五类信息

| 视频位置                                                             | 字段                                                           | 作用                                                                                            |
| -------------------------------------------------------------------- | -------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| [05:31 来源](https://www.youtube.com/watch?v=84f57E3dxj8&t=331s)     | `sources`                                                      | 记录来源，正文中的脚注式引用可落到具体来源 ID。                                                 |
| [06:05 可信度](https://www.youtube.com/watch?v=84f57E3dxj8&t=365s)   | `generated`、`verified`                                        | 分别记录生成和核验信息，例如执行者与时间。消费端可据此判断该如何使用条目。                      |
| [06:42 时效性](https://www.youtube.com/watch?v=84f57E3dxj8&t=402s)   | `stale_after`                                                  | 到达指定时刻后条目被视为过时，应复查。规范使用绝对时刻，例如 `2026-12-31T00:00:00Z`。           |
| [07:08 生命周期](https://www.youtube.com/watch?v=84f57E3dxj8&t=428s) | `status`                                                       | `draft` 表示草稿，`stable` 表示可供使用，`deprecated` 表示已废弃。规范将缺省状态视为 `stable`。 |
| [07:44 计算验证](https://www.youtube.com/watch?v=84f57E3dxj8&t=464s) | `runtime`、`parameters`、`computation`、`executor`、`attester` | 为受审核的计算声明运行环境、参数和执行约定。执行器返回实际运行的凭据，由确定性校验程序检查。    |

生命周期和时效性可以同时使用。一份标记为 `stable` 的文档，仍可能在达到 `stale_after` 后需要重新审核。计算验证适合需要固定口径的指标，例如财务报表里的利润率。执行、凭据生成与校验都需要消费端实现。

## 视频给出的使用场景

从 [09:05](https://www.youtube.com/watch?v=84f57E3dxj8&t=545s) 开始，视频把 OKF 放到三个场景里讨论。

- **个人知识库**。把长期复用的条目整理成知识包，保留来源、核验记录和复查时间。
- **代码仓库**。用同一套约定保存架构说明、模块关系和业务流程，方便智能体查找项目背景。
- **数据与接口文档**。统一记录表、API 和业务流程的元数据，对需要固定口径的计算再增加执行与验证约定。

视频提出 OKF 可能成为通用标准。这个说法属于作者对未来采用情况的判断。字段定义和示例以 [Google Cloud 官方 OKF v0.2 规范](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md) 为准。

## 参考来源

- [Google OKF v0.2 与 LLM Wiki（YouTube）](https://www.youtube.com/watch?v=84f57E3dxj8)
- [Google Cloud Open Knowledge Format v0.2 规范](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md)
