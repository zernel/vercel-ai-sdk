---
tags: [ai-sdk, 高级, rsc, react-server-components]
aliases: [AI SDK RSC, React Server Components]
---

# AI SDK RSC

> 原文: [AI SDK RSC](https://ai-sdk.dev/docs/ai-sdk-rsc)

## 概述

AI SDK RSC 是 AI SDK 与 React Server Components 的集成模块。它允许你在服务端组件中使用 AI 功能，并将生成的内容流式传输到客户端。

> ⚠️ 注意：AI SDK RSC 目前仍为实验性功能。

## 核心功能

### streamUI

`streamUI` 是 RSC 集成的核心函数，允许你创建生成式 UI：

```tsx
import { streamUI } from '@ai-sdk/rsc';
import { openai } from '@ai-sdk/openai';

const result = await streamUI({
  model: openai('gpt-5'),
  prompt: 'Show me the weather',
  tools: {
    showWeather: {
      description: 'Show the weather',
      parameters: z.object({ city: z.string() }),
      generate: async function* ({ city }) {
        yield <LoadingSpinner />;
        const weather = await getWeather(city);
        return <WeatherCard data={weather} />;
      },
    },
  },
});
```

## 与 AI SDK UI 的区别

| 特性 | AI SDK UI | AI SDK RSC |
|------|-----------|------------|
| 运行环境 | 客户端/服务端 | 仅服务端 |
| 渲染方式 | 客户端 React 组件 | React Server Components |
| 流式机制 | HTTP/SSE | RSC 流 |
| 状态管理 | 客户端 hooks | 服务端函数 |

## 适用场景

- 需要服务端渲染的 AI 内容
- 生成式 UI 组件
- 需要访问服务端资源的 AI 功能

## 相关页面

- [[生成式UI]] - 生成式用户界面
- [[聊天机器人]] - useChat Hook
- [[v7新特性]] - v7 新功能
