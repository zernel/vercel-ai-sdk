---
tags: [ai-sdk, 入门, coding-agents]
aliases: [Coding Agents, 编码代理入门]
---

# Coding Agents

> 原文: [Coding Agents](https://ai-sdk.dev/docs/getting-started/coding-agents)

## 概述

AI SDK 7 支持集成已有的编码代理（如 Claude Code、Codex 等），让你可以在自己的应用中使用这些强大的编码工具。

## 使用 HarnessAgent

```typescript
import { HarnessAgent } from 'ai';
import { claudeCode } from '@ai-sdk/claude-code';

const agent = new HarnessAgent({
  harness: claudeCode,
  instructions: 'You are a helpful coding assistant.',
});

const result = await agent.generate({
  prompt: 'Create a React component for a todo list.',
});
```

## 支持的编码代理

| 代理 | 说明 |
|------|------|
| Claude Code | Anthropic 的编码代理 |
| Codex | OpenAI 的编码代理 |
| OpenCode | 开源编码代理 |
| Pi | 通用代理 |

## 相关页面

- [[HarnessAgent]] - HarnessAgent 详情
- [[Harnesses概览]] - Harness 系统
- [[Agents概览]] - 代理系统
