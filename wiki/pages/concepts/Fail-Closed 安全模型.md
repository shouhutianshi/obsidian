---
title: Fail-Closed 安全模型
tags:
  - concept
  - security
  - ai-agent
sources:
  - "[[Harness工程项目源码分析]]"
created: 2026-04-14
---

# Fail-Closed 安全模型

## 定义

安全系统的设计哲学：**遗漏不是漏洞**。当忘记配置某个安全属性时，系统走最受限的路径，而非最宽松的路径。

## 在工具系统中的体现

`buildTool()` 工厂函数的安全默认值：

| 属性 | 默认值 | 含义 |
|------|--------|------|
| `isConcurrencySafe` | `false` | 假设不安全，必须显式声明才可并行 |
| `isReadOnly` | `false` | 假设会写入，必须显式声明才为只读 |
| `isDestructive` | `false` | 需要显式标记为破坏性操作 |

## 五层权限纵深防御

层层递进：**Deny Rules（不可见）→ Tool-level Permissions（自检）→ Generic Rules（规则匹配）→ Permission Mode（模式判断）→ Auto Classifier（分类器兜底）**

关键设计：Deny 规则在模型看到工具之前就生效 — 模型根本不知道被禁止的工具存在。

## 与 Fail-Open 的对比

- **Fail-Open**：忘记配置 = 允许访问（危险）
- **Fail-Closed**：忘记配置 = 拒绝访问（安全）

> "看完他们的 buildTool() 默认值设计，我回去把自己项目的权限系统全部重写了。Fail-closed 不是一个理念，是一种信仰。"

## 相关概念

- [[Harness Engineering]]
- [[架构约束]]
