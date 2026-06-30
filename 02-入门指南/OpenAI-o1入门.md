---
tags: [ai-sdk, getting-started, openai, o1, reasoning]
aliases: [Get started with OpenAI o1, OpenAI o1 Guide]
---

# OpenAI o1 入门

> 原文: [Get started with OpenAI o1](https://ai-sdk.dev/docs/guides/o1)

## 概述

随着 [OpenAI o1 系列模型的发布](https://openai.com/index/introducing-openai-o1-preview/)，现在是开始构建 AI 应用的最佳时机，特别是那些需要复杂推理能力的应用。

[AI SDK](https://ai-sdk.dev/) 是一个强大的 TypeScript 工具包，用于使用 OpenAI o1 等大语言模型构建 AI 应用，支持 React、Next.js、Vue、Svelte、Node.js 等流行框架。

## OpenAI o1

OpenAI 发布了一系列 AI 模型，设计为在回答前花更多时间思考。它们可以推理复杂任务，解决科学、编码和数学领域中比以前模型更难的问题。这些模型使用强化学习训练，可以"在回答前思考"。

API 中有三个推理模型可用：

1. **o1**：设计用于使用广泛的世界知识推理难题
2. **o1-preview**：o1 的原始预览版本 -- 比 o1 慢但支持流式传输
3. **o1-mini**：o1 的更快更便宜版本，特别擅长编码、数学和科学任务

| 模型 | 流式传输 | 工具 | 对象生成 | 推理努力 |
| --- | --- | --- | --- | --- |
| o1 | 不支持 | 支持 | 支持 | 支持 |
| o1-preview | 支持 | 不支持 | 不支持 | 不支持 |
| o1-mini | 支持 | 不支持 | 不支持 | 不支持 |

### 提示工程

o1 模型使用简单的提示词效果最佳：

1. 保持提示词简单直接
2. 避免思维链提示词
3. 使用分隔符提高清晰度
4. 在 RAG 中限制额外上下文

## 使用 AI SDK 入门

```ts
import { generateText } from 'ai';
import { openai } from '@ai-sdk/openai';

const { text } = await generateText({
  model: openai('o1-mini'),
  prompt: 'Explain the concept of quantum entanglement.',
});
```

> 要使用 o1 系列模型，你必须使用 @ai-sdk/openai 版本 0.0.59 或更高版本，或设置 `temperature: 1`。

### 调整推理努力

你可以通过 `reasoningEffort` 参数控制 o1 花费的推理努力量：

```ts
import { generateText } from 'ai';
import { openai } from '@ai-sdk/openai';

const { text } = await generateText({
  model: openai('o1'),
  prompt: 'Explain quantum entanglement briefly.',
  providerOptions: {
    openai: { reasoningEffort: 'low' },
  },
});
```

> `reasoningEffort` 参数仅受 o1 支持，对其他模型无效。

### 生成结构化数据

```ts
import { generateObject } from 'ai';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';

const { object } = await generateObject({
  model: openai('o1'),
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

> 结构化对象生成仅支持 o1，不支持 o1-preview 或 o1-mini。

### 使用工具

```ts
import { generateText, tool } from 'ai';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';

const { text } = await generateText({
  model: openai('o1'),
  prompt: 'What is the weather like today?',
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

> 工具仅兼容 o1，不兼容 o1-preview 或 o1-mini。

### 构建交互式界面

```tsx filename="app/api/chat/route.ts"
import { openai } from '@ai-sdk/openai';
import { convertToModelMessages, streamText, UIMessage } from 'ai';

export const maxDuration = 300;

export async function POST(req: Request) {
  const { messages }: { messages: UIMessage[] } = await req.json();

  const result = streamText({
    model: openai('o1-mini'),
    messages: convertToModelMessages(messages),
  });

  return result.toUIMessageStreamResponse();
}
```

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
2. 查看 OpenAI 提供商中对 o1 系列推理模型的支持
3. 查看实际示例 [ai-sdk.dev/examples](https://ai-sdk.dev/examples)
4. 深入了解高级指南 [ai-sdk.dev/docs/guides](https://ai-sdk.dev/docs/guides)
5. 查看可部署的 AI 模板 [vercel.com/templates?type=ai](https://vercel.com/templates?type=ai)

## 相关页面

- [[OpenAI-o3-mini入门]]
- [[OpenAI-Responses-API入门]]
- [[Claude-4入门]]
