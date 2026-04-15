---
title: Harness Engineering
tags:
  - concept
  - ai-agent
sources:
  - "[[Harness工程项目源码分析]]"
created: 2026-04-14
---

# Harness Engineering（驾驭工程）

## 定义

Harness Engineering 是 2026 年兴起的 AI 工程范式，由 Mitchell Hashimoto（HashiCorp 创始人）首次提出。核心理念：

> **Agent = Model + Harness。模型是引擎，Harness 是缰绳、护栏和高速公路。**

不试图让模型"变聪明"，而是通过工程手段，让一个"已经很聪明但不可预测"的模型在约束和反馈中稳定工作。

> "Agent 的每一次失败，都是环境设计不完善的信号。正确的回应不是换更强的模型，而是重新设计它运行的环境。" — Cassie Kozyrkov

## 范式演进

| 阶段 | 时间 | 核心问题 | 类比 |
|------|------|----------|------|
| [[Prompt Engineering]] | 2023-2024 | 如何让模型理解你的意图 | 对马喊话的技巧 |
| [[Context Engineering]] | 2025 | 如何给模型正确的知识边界 | 给马看地图 |
| Harness Engineering | 2026- | 如何让 Agent 可靠、持续、不失控 | 造高速公路，配护栏和限速牌 |

## 六大工程支柱

1. **上下文架构** — 精准设计进入模型上下文的信息，四级压缩管道渐进降级
2. **架构约束** — 用代码和工具强制执行规则，[[Fail-Closed 安全模型]] 纵深防御
3. **自验证循环** — 在执行流程中内置验证检查点，防止死循环与静默失败
4. **上下文隔离** — 多 Agent 协作时保持每个 Agent 的上下文纯净
5. **熵治理** — 对抗系统状态的自然熵增，自动化记忆巩固
6. **可拆卸性** — 模块化设计，防止与特定模型深度耦合

## 核心论点

> AI Agent 的瓶颈从来不在模型智能，而在基础设施。512K 行代码中模型调用相关的代码不到 5%。

## 关键引用

- LangChain 实验：同一个模型，仅改变外部 Harness，TerminalBench 排名从第 30 跃升到第 5
- OpenAI：5 人团队 5 个月产出百万行代码

## 相关概念

- [[Context Engineering]]
- [[Prompt Engineering]]
- [[四级上下文压缩管道]]
- [[AutoDream 记忆巩固]]
- [[Fail-Closed 安全模型]]
