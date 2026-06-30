---
tags: [ai-sdk, harnesses, 概览]
aliases: [Harnesses Overview, Harness 系统]
---

# Harnesses 概览

> 原文: [AI SDK Harnesses Overview](https://ai-sdk.dev/docs/ai-sdk-harnesses/overview)

## 什么是 Harness

AI SDK 7 引入了 **Harness 抽象层**，允许你通过统一的 API 运行已有的代理运行时（如 Claude Code、Codex、OpenCode、Pi 等）。

Harness 将代理运行时与模型提供商解耦，但使用兼容的流和响应原语，使 AI SDK UI 和代理界面可以以相同方式消费它们。

## 核心组件

### HarnessAgent

统一的代理接口：

```typescript
import { HarnessAgent } from 'ai';

const agent = new HarnessAgent({
  harness: claudeCode,
  sandbox: createVercelSandbox({ runtime: 'node24' }),
  instructions: 'You are a coding assistant.',
  skills: [...],
  tools: {...},
});
```

### Harness 适配器

每个支持的代理运行时有自己的适配器：
- Claude Code 适配器
- Codex 适配器
- OpenCode 适配器
- Pi 适配器

### Skills 系统

为代理提供可复用的技能：

```typescript
skills: [
  {
    name: 'review-pr',
    description: 'Review a GitHub pull request',
    content: 'Use the readGitHubPR tool to fetch context...',
  },
],
```

## 特性

- **统一接口** - 所有 harness 实现相同的 Agent 接口
- **沙箱支持** - 可移植的执行环境
- **会话管理** - 支持暂停和恢复
- **UI 兼容** - 与 `useChat()` 和 TUI 无缝集成

## 相关页面

- [[HarnessAgent]] - HarnessAgent 详情
- [[Harness工具]] - Harness 工具系统
- [[Harness技能]] - Skills 系统
- [[Harness适配器]] - 适配器配置
- [[v7新特性]] - v7 新功能
