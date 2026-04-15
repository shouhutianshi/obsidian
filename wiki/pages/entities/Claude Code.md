---
title: Claude Code
tags:
  - entity
  - tool
  - ai-agent
sources:
  - "[[Harness工程项目源码分析]]"
created: 2026-04-14
---

# Claude Code

## 概述

Claude Code 是一个基于 TypeScript 的 CLI 形态 AI Coding Agent，由 Anthropic 开发。其工程规模和架构成熟度使其成为 [[Harness Engineering]] 范式的标杆实现。

## 规模

| 指标 | 数据 |
|------|------|
| TypeScript 源文件 | ~1,884 个 |
| 代码总行数 | 512,000+ |
| 最大单文件 | REPL.tsx — 875 KB（约 25,000 行） |
| 工具定义 | 43 个子目录，184 个文件 |
| 斜杠命令 | 80+ 个 |

## 技术栈

| 类别 | 选型 | 理由 |
|------|------|------|
| 运行时 | Bun | 启动速度快 4-6 倍，原生 TS 支持 |
| 语言 | TypeScript (strict) | 50 万行代码的类型安全保障 |
| 终端 UI | React + 内置 Ink 引擎 | 组件化 TUI，完全控制渲染层 |
| CLI 解析 | Commander.js | 成熟、轻量、TS 友好 |
| Schema 校验 | Zod v4 | TypeScript-first |
| 代码搜索 | ripgrep | 极速正则搜索 |
| 协议 | MCP SDK + LSP | 外部工具集成 + 代码智能 |

## 核心架构

- **Agent Loop**：AsyncGenerator 驱动的主循环，16 步中只有 1 步调用模型
- **工具系统**：buildTool() 工厂 + Fail-Closed 默认值
- **多 Agent**：Agent Swarms + Coordinator 模式
- **压缩管道**：[[四级上下文压缩管道]]
- **记忆系统**：memdir/ 持久化 + [[AutoDream 记忆巩固]]

## 性能工程

- Fast Path：`--version` 零导入直接退出（~12ms）
- 并行预取：MDM + Keychain + GrowthBook 在 import 链期间并行（节省 ~65ms）
- 延迟加载：OTel (~400KB) + gRPC (~700KB) 按需 import
- API 预连接：TLS 提前握手（节省 ~50ms）

## 相关

- [[Harness Engineering]]
- [[Fail-Closed 安全模型]]
- [[Bun 运行时]]
