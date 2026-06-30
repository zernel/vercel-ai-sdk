---
tags: [ai-sdk, 入门, nextjs, pages-router]
aliases: [Next.js Pages Router Quickstart]
---

# 快速开始 - Next.js Pages Router

> 原文: [Next.js Pages Router](https://ai-sdk.dev/docs/getting-started/nextjs-pages-router)

## 安装

```bash
pnpm add ai @ai-sdk/openai
```

## 创建 API Route

```typescript
// pages/api/chat.ts
import { streamText } from 'ai';
import { openai } from '@ai-sdk/openai';

export default async function handler(req, res) {
  const { messages } = req.body;

  const result = streamText({
    model: openai('gpt-5'),
    messages,
  });

  return result.toDataStreamResponse(res);
}
```

## 创建页面

```tsx
// pages/index.tsx
import { useChat } from '@ai-sdk/react';

export default function Chat() {
  const { messages, input, handleInputChange, handleSubmit } = useChat();

  return (
    <div>
      {messages.map(m => (
        <div key={m.id}>{m.role}: {m.content}</div>
      ))}
      <form onSubmit={handleSubmit}>
        <input value={input} onChange={handleInputChange} />
      </form>
    </div>
  );
}
```

## 相关页面

- [[快速开始-Next.js-App-Router]] - App Router（推荐）
- [[聊天机器人]] - useChat 详情
