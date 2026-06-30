---
tags: [ai-sdk, core, mcp, tools]
aliases: [MCP Tools, Model Context Protocol]
---

# MCP 工具

> 原文: [Model Context Protocol (MCP)](https://ai-sdk.dev/docs/ai-sdk-core/mcp-tools)

## 概述

Model Context Protocol (MCP) 是一种标准化的方式，用于将 AI 模型连接到外部工具和资源。AI SDK 支持使用 MCP 服务器提供的工具。

## 使用方式

```typescript
import { generateText } from 'ai';
import { createMCPClient } from 'ai';

const mcpClient = await createMCPClient({
  serverUrl: 'https://mcp.example.com',
});

const tools = await mcpClient.tools();

const result = await generateText({
  model,
  tools,
  prompt: 'Use the available tools to complete this task.',
});
```

## MCP Apps

AI SDK 7 引入了 MCP Apps 支持，MCP 服务器可以：
- 分离模型可见工具和应用专用工具
- 保留应用元数据
- 在沙箱 iframe 中渲染应用 UI

详见 [[MCP应用]]。

## 相关页面

- [[工具]] - AI SDK 工具基础
- [[工具调用]] - 工具调用
- [[MCP应用]] - MCP Apps
