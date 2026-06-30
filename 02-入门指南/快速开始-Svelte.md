---
tags: [ai-sdk, 入门, svelte]
aliases: [Svelte Quickstart, SvelteKit 入门]
---

# 快速开始 - Svelte

> 原文: [Svelte](https://ai-sdk.dev/docs/getting-started/svelte)

## 安装

```bash
pnpm add ai @ai-sdk/openai
```

## 创建 API Route

```typescript
// src/routes/api/chat/+server.ts
import { streamText } from 'ai';
import { openai } from '@ai-sdk/openai';

export async function POST({ request }) {
  const { messages } = await request.json();

  const result = streamText({
    model: openai('gpt-5'),
    messages,
  });

  return result.toDataStreamResponse();
}
```

## 创建组件

```svelte
<!-- src/routes/+page.svelte -->
<script>
  import { Chat } from '@ai-sdk/svelte';

  const chat = new Chat();
</script>

<div>
  {#each chat.messages as message}
    <p>{message.role}: {message.content}</p>
  {/each}

  <form on:submit={chat.handleSubmit}>
    <input bind:value={chat.input} />
  </form>
</div>
```

## 相关页面

- [[AI-SDK概览]] - AI SDK 总体介绍
- [[快速开始-Next.js-App-Router]] - Next.js 入门
