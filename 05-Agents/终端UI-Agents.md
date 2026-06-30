---
tags: [ai-sdk, agents, 终端, tui]
aliases: [Terminal UI, TUI]
---

# 终端 UI

> 原文: [Terminal UI](https://ai-sdk.dev/docs/agents/terminal-ui)

## 概述

AI SDK 7 提供了终端 UI（TUI）包，可以用几行代码在终端中交互式运行代理。

## 使用方式

```typescript
import { runAgentTUI } from '@ai-sdk/tui';

await runAgentTUI({ agent });
```

## 特性

- **交互式运行** - 支持用户输入和代理回复
- **推理显示** - 展示代理的推理过程
- **工具调用** - 显示工具调用和结果
- **Markdown 渲染** - 格式化显示 Markdown 内容
- **流式输出** - 实时显示生成内容

## 适用场景

- **开发测试** - 快速测试代理行为
- **调试** - 观察代理的决策过程
- **演示** - 展示代理能力

## 相关页面

- [[Agents概览]] - 代理系统概述
- [[构建代理]] - 构建代理
- [[Harnesses概览]] - Harness 终端 UI
