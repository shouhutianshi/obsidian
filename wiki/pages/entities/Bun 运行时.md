---
title: Bun 运行时
tags:
  - entity
  - tool
  - runtime
sources:
  - "[[Harness工程项目源码分析]]"
created: 2026-04-14
---

# Bun 运行时

## 概述

Bun 是一个高性能 JavaScript/TypeScript 运行时，由 Jarred Sumner 开发。被 [[Claude Code]] 选为运行时。

## 核心优势

| 特性 | 说明 |
|------|------|
| 启动速度 | 比 Node.js 快 4-6 倍 |
| 原生 TS | 无需 tsc 编译，直接运行 TypeScript |
| 内置打包器 | 原生支持 bundler，支持编译时 DCE |
| 内置测试 | 原生 Jest 兼容测试运行器 |

## 在 [[Claude Code]] 中的应用

- Fast Path：`--version` 零导入直接退出（~12ms）
- 并行预取：MDM + Keychain + GrowthBook 在 import 链期间并行
- 编译时 DCE（Dead Code Elimination）：通过 `feature()` + Bun bundler 实现代码块级消除
- 延迟加载：OTel (~400KB) + gRPC (~700KB) 按需 import

## 相关概念

- [[Claude Code]]
- [[Harness Engineering]]
