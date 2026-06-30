---
tags: [ai-sdk, 入门, nextjs, app-router]
aliases: [Next.js App Router Quickstart]
---

# 快速开始 - Next.js App Router

> 原文: [Next.js App Router](https://ai-sdk.dev/docs/getting-started/nextjs-app-router)

## 概述

本指南将帮助你在 Next.js App Router 项目中快速集成 AI SDK。

## 安装

```bash
pnpm add ai @ai-sdk/openai
```

## 配置 API Key

```bash
# .env.local
OPENAI_API_KEY=your-api-key
```

## 创建 API Route

```typescript
// app/api/chat/route.ts
import { streamText } from 'ai';
import { openai } from '@ai-sdk/openai';

export async function POST(req: Request) {
  const { messages } = await req.json();

  const result = streamText({
    model: openai('gpt-5'),
    messages,
  });

  return result.toDataStreamResponse();
}
```

## 创建聊天界面

```tsx
// app/page.tsx
'use client';

import { useChat } from '@ai-sdk/react';

export default function Chat() {
  const { messages, input, handleInputChange, handleSubmit } = useChat();

  return (
    <div>
      {messages.map(m => (
        <div key={m.id}>
          <strong>{m.role}: </strong>
          {m.content}
        </div>
      ))}

      <form onSubmit={handleSubmit}>
        <input
          value={input}
          onChange={handleInputChange}
          placeholder="Type a message..."
        />
      </form>
    </div>
  );
}
```

## 运行

```bash
pnpm dev
```

## 相关页面

- [[AI-SDK概览]] - AI SDK 总体介绍
- [[聊天机器人]] - useChat Hook 详情
- [[生成文本]] - 文本生成
- [[快速开始-Next.js-Pages-Router]] - Pages Router
