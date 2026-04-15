---
title: Prompt Engineering
tags:
  - concept
  - ai-agent
sources:
  - "[[Harness工程项目源码分析]]"
created: 2026-04-14
---

# Prompt Engineering

## 定义

Prompt Engineering（提示工程）是 2023-2024 年主流的 AI 交互范式，通过优化输入提示来改善模型输出质量。

## 定位

AI 工程范式演进的最早阶段：

| 阶段 | 时间 | 核心问题 | 类比 |
|------|------|----------|------|
| **Prompt Engineering** | **2023-2024** | **如何让模型理解意图** | **对马喊话的技巧** |
| [[Context Engineering]] | 2025 | 如何给模型正确的知识边界 | 给马看地图 |
| [[Harness Engineering]] | 2026- | 如何让 Agent 可靠运行 | 造高速公路 |

## 局限性

仅靠优化提示无法解决 Agent 系统的可靠性问题。当需求扩展到多步推理、工具调用、多 Agent 协作时，需要升级到 [[Context Engineering]] 和 [[Harness Engineering]]。

## 相关概念

- [[Context Engineering]]
- [[Harness Engineering]]
