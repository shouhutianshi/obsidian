---
title: Context Engineering
tags:
  - concept
  - ai-agent
sources:
  - "[[Harness工程项目源码分析]]"
created: 2026-04-14
---

# Context Engineering

## 定义

Context Engineering（上下文工程）是 2025 年兴起的 AI 工程范式，核心关注如何为模型提供正确的知识边界和信息输入。是 [[Prompt Engineering]] 的进化版。

## 定位

在 [[Harness Engineering]] 范式演进中处于中间阶段：

| 阶段 | 时间 | 核心问题 | 类比 |
|------|------|----------|------|
| [[Prompt Engineering]] | 2023-2024 | 如何让模型理解意图 | 对马喊话 |
| **Context Engineering** | **2025** | **如何给模型正确的知识边界** | **给马看地图** |
| [[Harness Engineering]] | 2026- | 如何让 Agent 可靠运行 | 造高速公路 |

## 核心实践

- 精心设计进入模型上下文的信息
- 控制上下文窗口的有效利用率
- 实现渐进式上下文压缩（如 [[四级上下文压缩管道]]）

## 相关概念

- [[Prompt Engineering]]
- [[Harness Engineering]]
- [[四级上下文压缩管道]]
