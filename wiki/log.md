# Wiki Log

## [2026-04-14] init | Wiki 框架搭建
- 操作：初始化 wiki 目录结构（raw/、pages/concepts/、pages/entities/、pages/topics/）
- 创建：CLAUDE.md、index.md、log.md
- 状态：完成

## [2026-04-14] ingest | 投喂第一篇文章
- 来源：`raw/Harness工程项目源码分析.md`（原文：技术教科书：顶级开发团队设计的Harness工程项目源码什么样）
- 生成页面：
  - concepts/：Harness Engineering、Fail-Closed 安全模型、四级上下文压缩管道、AutoDream 记忆巩固
  - entities/：Claude Code
  - topics/：AI Coding Agent 架构设计方法论
- 更新：index.md、log.md
- 状态：完成

## [2026-04-14] reindex | Wiki 重新整合
- 投喂：`raw/DeepSeek.md`（提取数据库主从复制 + SQL面试知识点）
- 新增页面：
  - concepts/：数据库主从复制、Context Engineering、Prompt Engineering、架构约束、上下文架构、熵治理
  - entities/：Bun 运行时
  - topics/：SQL 面试核心知识点
- Lint 修复：
  - 重命名 raw 文件：`技术教科书：顶级开发团队设计的Harness工程项目源码什么样.md` → `Harness工程项目源码分析.md`（修复所有 source 链接）
  - 移除 3 个断链：数据库锁机制、读写分离、高可用架构（无对应页面）
  - 验证所有 14 个页面均有反向链接，无孤立页面
- 更新：index.md、log.md
- 状态：完成
