---
title: AI Coding Agent 架构设计方法论
tags:
  - topic
  - ai-agent
  - architecture
sources:
  - "[[Harness工程项目源码分析]]"
created: 2026-04-14
---

# AI Coding Agent 架构设计方法论

> 基于 [[Claude Code]] 512K 行源码提炼的 10 条核心建议。

## 1. 把 95% 的精力放在 Harness 上

模型调用只是冰山一角。压缩、权限、隔离、恢复、熵治理 — 这些才是决定 Agent 可靠性的关键。512K 行代码中模型调用相关的代码不到 5%。

## 2. Agent Loop 用异步生成器

AsyncGenerator 天然支持流式、中断、背压。`yield` 实现子生成器委托，保持控制流清晰。

## 3. 工具系统 Fail-Closed

参见 [[Fail-Closed 安全模型]]。buildTool() 的默认值全部偏向保守。

## 4. 权限模型分层纵深

不可见 > 不可用 > 需确认 > 自动分类。Deny 在模型看到工具之前就生效。

## 5. 上下文压缩用渐进管道

参见 [[四级上下文压缩管道]]。从 Snip（零 API 调用）到 Auto Compact（LLM 摘要），四级渐进降级。

## 6. 配置快照 > 实时读取

QueryConfig 在查询入口一次性快照，避免长运行循环中的外部状态突变。同一个 query() 调用内的行为是确定性的。

## 7. 上下文隔离用结构化消息

Agent 间通过 SendMessageTool 传递结构化消息，不共享原始上下文。进程级隔离 + UDS 通信（~50μs vs HTTP ~500μs）。

## 8. 熵治理要自动化

别指望"定期手动清理"。参见 [[AutoDream 记忆巩固]]。

## 9. Skills = Markdown 是最佳扩展模式

零代码门槛，不绑定模型，可版本化管理。定义的是流程而非调用方式。

## 10. 测试用依赖注入而非 mock patch

QueryDeps 只有 4 个字段（callModel, microcompact, autocompact, uuid），用函数签名类型引用保持类型同步，覆盖 80% 测试需求。

## 性能优化的毫秒级偏执

| 技术 | 节省时间 | 实例 |
|------|----------|------|
| Fast Path | ~100ms | `--version` 零导入 |
| 并行预取 | ~65ms | MDM + Keychain + GrowthBook 并行 |
| 延迟加载 | ~1.1MB | OTel + gRPC 按需 import |
| 编译时 DCE | 整个代码块 | feature() + Bun bundler |
| API 预连接 | ~50ms | TLS 预握手 |

## 相关

- [[Harness Engineering]]
- [[Claude Code]]
