---
tags: [ai-sdk, core, devtools, 调试]
aliases: [DevTools, 开发者工具]
---

# DevTools

> 原文: [DevTools](https://ai-sdk.dev/docs/ai-sdk-core/devtools)

## 概述

AI SDK 提供了开发者工具，帮助调试和优化 AI 应用。

## 功能

- **请求日志** - 查看所有 AI 请求
- **Token 使用量** - 跟踪 token 消耗
- **工具调用追踪** - 查看工具调用和结果
- **性能分析** - 分析响应时间和吞吐量

## 使用方式

在开发环境中启用 DevTools：

```typescript
import { generateText } from 'ai';

// DevTools 自动在开发模式下启用
const result = await generateText({
  model,
  prompt: 'Hello',
});
```

## 相关页面

- [[遥测]] - 生产环境可观测性
- [[测试]] - 测试策略
- [[生命周期回调]] - 生命周期钩子
