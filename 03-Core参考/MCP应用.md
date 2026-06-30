---
tags: [ai-sdk, core, mcp, apps]
aliases: [MCP Apps]
---

# MCP 应用

> 原文: [MCP Apps](https://ai-sdk.dev/docs/ai-sdk-core/mcp-apps)

## 概述

AI SDK 7 支持 MCP Apps，允许 MCP 服务器在提供工具的同时渲染专用的应用界面。

## 核心特性

- **工具分离** - 模型可见工具 vs 应用专用工具
- **应用 UI** - 在沙箱 iframe 中渲染
- **JSON-RPC 桥接** - 连接工具、资源和显示交互

## 前端渲染

```tsx
import { experimental_MCPAppRenderer as MCPAppRenderer } from '@ai-sdk/react';
import { isToolUIPart } from 'ai';

{
  messages.map(message =>
    message.parts.map(part =>
      isToolUIPart(part) ? (
        <MCPAppRenderer
          key={part.toolCallId}
          part={part}
          sandbox={{ url: '/mcp-app-sandbox', className: 'h-96 w-full' }}
          loadResource={app => fetch(`/api/mcp-apps?uri=${app.resourceUri}`)}
          handlers={{ allowedTools: ['refreshDashboard'] }}
        />
      ) : null,
    ),
  );
}
```

## 适用场景

- 需要可视化界面的工具（如仪表盘、图表）
- 需要用户确认的操作界面
- 配置面板

## 相关页面

- [[MCP工具]] - MCP 工具基础
- [[生成式UI]] - 生成式 UI
- [[v7新特性]] - v7 MCP Apps
