---
tags: [ai-sdk, harnesses, adapters]
aliases: [Harness Adapters, 适配器]
---

# Harness 适配器

> 原文: [Harness Adapters](https://ai-sdk.dev/docs/ai-sdk-harnesses/harness-adapters)

## 概述

Harness 适配器是连接特定代理运行时和 AI SDK 的桥梁。每个适配器实现了 v1 适配器规范，支持桥接和沙箱会话原语。

## 支持的适配器

| 适配器 | 代理运行时 | 说明 |
|--------|-----------|------|
| Claude Code | Anthropic Claude Code | 编码代理 |
| Codex | OpenAI Codex | 编码代理 |
| OpenCode | OpenCode | 编码代理 |
| Pi | Pi | 通用代理 |

## 使用方式

```typescript
import { HarnessAgent } from 'ai';
import { claudeCode } from '@ai-sdk/claude-code';

const agent = new HarnessAgent({
  harness: claudeCode,
  // 配置...
});
```

## 自定义适配器

你可以按照 v1 适配器规范创建自定义适配器。

## 相关页面

- [[Harnesses概览]] - Harness 系统概述
- [[HarnessAgent]] - HarnessAgent 使用
