---
title: 'Magpie 使用推荐与 CC Switch 对比'
date: '2026-11-29'
link: magpie-vs-cc-switch
description: 用 Codex 的日常开发流程举例，比较 Magpie 与 CC Switch 在模型切换、路由策略和故障转移上的差异。
cover: /img/anime/naruto-thumb.webp
categories: [工具与部署]
tags: [Magpie, CC Switch, Codex, AI 编程]
draft: false
colophon: [ai-lead]
---

如果你平时用 **Codex、Claude Code 或 Gemini CLI**，手头有多个 AI 订阅、API 或模型供应商，可以了解一下 **Magpie**。它是一个开源的本地模型网关，可以集中接入多个模型、API 密钥和受支持的订阅账号，再为不同的 AI 编码工具设置模型和路由策略。支持 Windows、macOS 和 Linux。 [Magpie 项目说明](https://github.com/yetone/magpie)

## Magpie 能解决什么问题？

- **集中管理模型和账号。** 例如，平时用 Codex 写代码，可以通过 Magpie 接入其他供应商的兼容模型，继续在熟悉的客户端里工作。多个工具可以共用同一个网关，减少重复配置。 [Magpie 入门文档](https://usemagpie.ai/docs/start)
- **用一个路由组管理主用和备用模型。** 可以把多个模型放进一个路由组，让客户端把整个组当成一个模型入口。组内可以按顺序、轮转或用量等策略调度。配置好可用的备用成员后，主用额度耗尽或上游不可用时，可以由其他成员接管。 [Magpie 路由组说明](https://github.com/yetone/magpie#routing-groups)
- **按请求条件或任务意图分流。** 可以按客户端、上下文长度、推理档位等条件设规则。启用意图路由并设置分类模型后，还可以在每轮开始时判断请求类型，例如把简单问答交给响应更快的模型，把复杂分析交给推理能力更强的模型。 [Magpie 意图路由文档](https://usemagpie.ai/docs/intent)

## 一个 Codex 工作流示例

我在 Codex 里配了一个 `daily-dev` 路由组，**用 Astra 做需求规划和代码审查，用 Sol 做实现和返修**。各阶段分别发起请求，并通过预先配置的路由设置使用对应模型。开发、检查和返修仍然都在 Codex 的工作流里完成。

## Magpie 和 CC Switch 有什么区别？

两款工具都提供供应商管理和本地代理，也都能在支持的模式下配置故障转移。实际选型可以看三个问题：**谁来选模型、备用线路怎么切换，以及日常需要管理哪些客户端配置。** [Magpie 项目文档](https://github.com/yetone/magpie) · [CC Switch 项目文档](https://github.com/farion1231/cc-switch)

| 使用场景 | Magpie | CC Switch |
| --- | --- | --- |
| **手动切换供应商或模型** | 从统一列表为客户端指定模型，也可以指定一个路由组。 | 按客户端管理供应商配置。直连模式下，客户端直接请求所选供应商，可在界面或托盘切换。 |
| **统一使用多个供应商的模型** | 多个模型可放进同一个路由组，由组内策略决定实际使用哪个模型。 | Claude Code 和 Codex 的聚合模式可把多家模型放到同一个 `/model` 列表，用户选中模型后，请求会发给对应供应商。 |
| **配置备用线路** | 路由组可设置备用模型，受支持的供应商还可接入多个账号。组内支持顺序、轮转、用量等策略。 | 在路由模式下，可为支持的客户端设置按优先级排列的故障转移队列。聚合模式不提供自动故障转移。 |
| **按任务分配模型** | 路由组规则可按请求条件选模型，也可启用意图分类，让每轮请求按任务类型分流。 | 聚合模式按用户在客户端选中的模型分发，路由模式则按所选供应商或故障转移队列转发。 |
| **管理开发配置** | 提供共享的 MCP、Skills 等配置库，可保存客户端的模型配置。 | 集中管理供应商、MCP、Skills、提示词和会话，也可以保存项目配置并按项目切换。 |

[Magpie 路由组说明](https://github.com/yetone/magpie#routing-groups) · [CC Switch 路由与故障转移](https://github.com/farion1231/cc-switch#local-routing--failover) · [CC Switch 聚合模式](https://github.com/farion1231/cc-switch/blob/main/docs/user-manual/en/4-proxy/4.6-aggregation.md)

## 怎么选？

- **优先试 Magpie**，如果你经常同时用多个订阅、API 或编码客户端，希望按任务、额度或可用性自动选择模型，并把主用和备用线路配置在同一个路由组里。
- **继续用 CC Switch**，如果你的主要需求是管理各个客户端的供应商、MCP、Skills 和项目配置，或者习惯在 Claude Code、Codex 的 `/model` 菜单里手动选模型。

[Magpie 官网与下载](https://usemagpie.ai/) · [Magpie GitHub](https://github.com/yetone/magpie) · [CC Switch GitHub](https://github.com/farion1231/cc-switch)
