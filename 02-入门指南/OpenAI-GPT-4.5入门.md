---
tags: [ai-sdk, getting-started, openai, gpt-4.5]
aliases: [Get started with OpenAI GPT-4.5, GPT-4.5 Guide]
---

# OpenAI GPT-4.5 入门

> 原文: [Get started with OpenAI GPT-4.5](https://ai-sdk.dev/docs/guides/gpt-4-5)

## 概述

随着 [OpenAI GPT-4.5 模型的发布](https://openai.com/index/introducing-gpt-4-5)，现在是开始构建 AI 应用的最佳时机，特别是那些需要更深层次世界理解的应用。

[AI SDK](https://ai-sdk.dev/) 是一个强大的 TypeScript 工具包，用于使用 OpenAI GPT-4.5 等大语言模型构建 AI 应用，支持 React、Next.js、Vue、Svelte、Node.js 等流行框架。

## OpenAI GPT-4.5

OpenAI 最近发布了 GPT-4.5，这是他们最大、最好的聊天模型。GPT-4.5 在扩展预训练和后训练方面迈出了一步。通过扩展无监督学习，GPT-4.5 提高了识别模式、建立联系和生成创造性洞察的能力。

基于早期测试，开发者可能会发现 GPT-4.5 特别适用于受益于更高情商和创造力的应用，如写作帮助、沟通、学习、辅导和头脑风暴。它还在代理规划和执行方面表现出强大的能力。

### 提示工程

1. **清晰具体**：GPT-4.5 对直接、结构良好的提示词反应良好
2. **使用分隔符提高清晰度**：使用三引号、XML 标签或章节标题等分隔符

## 使用 AI SDK 入门

```ts
import { generateText } from 'ai';
import { openai } from '@ai-sdk/openai';

const { text } = await generateText({
  model: openai('gpt-4.5-preview'),
  prompt: 'Explain the concept of quantum entanglement.',
});
```

### 生成结构化数据

```ts
import { generateObject } from 'ai';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';

const { object } = await generateObject({
  model: openai('gpt-4.5-preview'),
  schema: z.object({
    recipe: z.object({
      name: z.string(),
      ingredients: z.array(z.object({ name: z.string(), amount: z.string() })),
      steps: z.array(z.string()),
    }),
  }),
  prompt: 'Generate a lasagna recipe.',
});
```

### 使用工具

```ts
import { generateText, tool } from 'ai';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';

const { text } = await generateText({
  model: openai('gpt-4.5-preview'),
  prompt: 'What is the weather like today in San Francisco?',
  tools: {
    getWeather: tool({
      description: 'Get the weather in a location',
      parameters: z.object({
        location: z.string().describe('The location to get the weather for'),
      }),
      execute: async ({ location }) => ({
        location,
        temperature: 72 + Math.floor(Math.random() * 21) - 10,
      }),
    }),
  },
});
```

### 构建交互式界面

安装依赖：

```bash
pnpm install ai @ai-sdk/openai @ai-sdk/react
```

创建路由处理器：

```tsx filename="app/api/chat/route.ts"
import { openai } from '@ai-sdk/openai';
import { convertToModelMessages, streamText, UIMessage } from 'ai';

export const maxDuration = 30;

export async function POST(req: Request) {
  const { messages }: { messages: UIMessage[] } = await req.json();

  const result = streamText({
    model: openai('gpt-4.5-preview'),
    messages: convertToModelMessages(messages),
  });

  return result.toUIMessageStreamResponse();
}
```

更新根页面：

```tsx filename="app/page.tsx"
'use client';

import { useChat } from '@ai-sdk/react';

export default function Page() {
  const { messages, input, handleInputChange, handleSubmit, error } = useChat();

  return (
    <>
      {messages.map(message => (
        <div key={message.id}>
          {message.role === 'user' ? 'User: ' : 'AI: '}
          {message.content}
        </div>
      ))}
      <form onSubmit={handleSubmit}>
        <input name="prompt" value={input} onChange={handleInputChange} />
        <button type="submit">Submit</button>
      </form>
    </>
  );
}
```

## 开始使用

1. 探索文档 [ai-sdk.dev/docs](https://ai-sdk.dev/docs)
2. 查看实际示例 [ai-sdk.dev/examples](https://ai-sdk.dev/examples)
3. 深入了解高级指南 [ai-sdk.dev/docs/guides](https://ai-sdk.dev/docs/guides)
4. 查看可部署的 AI 模板 [vercel.com/templates?type=ai](https://vercel.com/templates?type=ai)

## 相关页面

- [[OpenAI-Responses-API入门]]
- [[OpenAI-o1入门]]
- [[OpenAI-o3-mini入门]]
