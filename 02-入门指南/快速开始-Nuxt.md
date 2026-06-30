---
tags: [ai-sdk, 入门, nuxt, vue]
aliases: [Nuxt Quickstart, Vue.js 入门]
---

# 快速开始 - Nuxt (Vue.js)

> 原文: [Vue.js (Nuxt)](https://ai-sdk.dev/docs/getting-started/nuxt)

## 安装

```bash
pnpm add ai @ai-sdk/openai
```

## 创建 API Route

```typescript
// server/api/chat.post.ts
import { streamText } from 'ai';
import { openai } from '@ai-sdk/openai';

export default defineEventHandler(async (event) => {
  const { messages } = await readBody(event);

  const result = streamText({
    model: openai('gpt-5'),
    messages,
  });

  return result.toDataStreamResponse();
});
```

## 创建组件

```vue
<!-- pages/index.vue -->
<template>
  <div>
    <div v-for="msg in messages" :key="msg.id">
      {{ msg.role }}: {{ msg.content }}
    </div>
    <form @submit.prevent="handleSubmit">
      <input v-model="input" @input="handleInputChange" />
    </form>
  </div>
</template>

<script setup>
import { useChat } from '@ai-sdk/vue';

const { messages, input, handleInputChange, handleSubmit } = useChat();
</script>
```

## 相关页面

- [[AI-SDK概览]] - AI SDK 总体介绍
- [[聊天机器人]] - useChat 详情
