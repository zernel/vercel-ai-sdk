---
tags: [ai-sdk, getting-started, llama, meta, open-source]
aliases: [Get started with Llama 3.1, Llama 3.1 Guide]
---

# Llama 3.1 入门

> 原文: [Get started with Llama 3.1](https://ai-sdk.dev/docs/guides/llama-3_1)

## 概述

> **注意：** 当前一代 Llama 模型是 3.3。虽然本指南侧重于 Llama 3.1，但更新的 Llama 3.3 模型现已可用，可能提供改进的功能。此处描述的概念和集成技术仍然适用。

随着 [Llama 3.1 的发布](https://ai.meta.com/blog/meta-llama-3-1/)，现在是开始构建 AI 应用的最佳时机。

[AI SDK](https://ai-sdk.dev/) 是一个强大的 TypeScript 工具包，用于使用 Llama 3.1 等大语言模型构建 AI 应用，支持 React、Next.js、Vue、Svelte、Node.js 等流行框架。

## Llama 3.1

Meta 的 Llama 3.1 的发布是 AI 发展的重要时刻。作为第一个最先进的开源权重 AI 模型，Llama 3.1 正在帮助加速开发者构建 AI 应用。提供 8B、70B 和 405B 三种尺寸，这些指令调优模型在对话生成、翻译、推理和代码生成等任务中表现出色。

### 选择模型尺寸

Llama 3.1 包含新的 405B 参数模型，成为当今可用的最大开源模型。在选择不同尺寸时，需要考虑性能和计算要求之间的权衡：

- **405B**：最高准确度和复杂任务能力，但需要大量计算资源
- **70B**：大多数应用的良好性能和效率平衡
- **8B**：适合更简单的任务或资源受限的环境

## 使用 AI SDK 入门

```ts
import { deepinfra } from '@ai-sdk/deepinfra';
import { generateText } from 'ai';

const { text } = await generateText({
  model: deepinfra('meta-llama/Meta-Llama-3.1-405B-Instruct'),
  prompt: 'What is love?',
});
```

> Llama 3.1 可与多个 AI SDK 提供商一起使用，包括 [DeepInfra](https://ai-sdk.dev/providers/ai-sdk-providers/deepinfra)、[Amazon Bedrock](https://ai-sdk.dev/providers/ai-sdk-providers/amazon-bedrock)、[Baseten](https://ai-sdk.dev/providers/openai-compatible-providers/baseten)、[Fireworks](https://ai-sdk.dev/providers/ai-sdk-providers/fireworks) 等。

使用 Amazon Bedrock：

```tsx
import { generateText } from 'ai';
import { bedrock } from '@ai-sdk/amazon-bedrock';

const { text } = await generateText({
  model: bedrock('meta.llama3-1-405b-instruct-v1'),
  prompt: 'What is love?',
});
```

### 流式响应

```tsx
import { streamText } from 'ai';
import { deepinfra } from '@ai-sdk/deepinfra';

const { textStream } = streamText({
  model: deepinfra('meta-llama/Meta-Llama-3.1-405B-Instruct'),
  prompt: 'What is love?',
});
```

### 生成结构化数据

```ts
import { generateObject } from 'ai';
import { deepinfra } from '@ai-sdk/deepinfra';
import { z } from 'zod';

const { object } = await generateObject({
  model: deepinfra('meta-llama/Meta-Llama-3.1-70B-Instruct'),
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
import { deepinfra } from '@ai-sdk/deepinfra';
import { z } from 'zod';

const { text } = await generateText({
  model: deepinfra('meta-llama/Meta-Llama-3.1-70B-Instruct'),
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

### 代理（Agents）

代理通过 `maxSteps` 参数实现，允许模型在单次交互中做出多个决定和工具调用：

```tsx
import { generateText, tool } from 'ai';
import { deepinfra } from '@ai-sdk/deepinfra';
import * as mathjs from 'mathjs';
import { z } from 'zod';

const problem =
  'Calculate the profit for a day if revenue is $5000 and expenses are $3500.';

const { text: answer } = await generateText({
  model: deepinfra('meta-llama/Meta-Llama-3.1-70B-Instruct'),
  system:
    'You are solving math problems. Reason step by step. Use the calculator when necessary.',
  prompt: problem,
  tools: {
    calculate: tool({
      description: 'A tool for evaluating mathematical expressions.',
      parameters: z.object({ expression: z.string() }),
      execute: async ({ expression }) => mathjs.evaluate(expression),
    }),
  },
  maxSteps: 5,
});
```

### 构建交互式界面

创建路由处理器：

```tsx filename="app/api/chat/route.ts"
import { deepinfra } from '@ai-sdk/deepinfra';
import { convertToModelMessages, streamText } from 'ai';

export const maxDuration = 30;

export async function POST(req: Request) {
  const { messages } = await req.json();

  const result = streamText({
    model: deepinfra('meta-llama/Meta-Llama-3.1-70B-Instruct'),
    messages: convertToModelMessages(messages),
  });

  return result.toUIMessageStreamResponse();
}
```

```tsx filename="app/page.tsx"
'use client';

import { useChat } from '@ai-sdk/react';

export default function Page() {
  const { messages, input, handleInputChange, handleSubmit } = useChat();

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

## 从 OpenAI 迁移

由于统一 API，代码的核心结构保持不变。主要区别是：

1. 创建 DeepInfra 客户端
2. 将模型名称从 `openai("gpt-4.1")` 更改为 `deepinfra("meta-llama/Meta-Llama-3.1-70B-Instruct")`

## 提示工程和微调

- [官方 Llama 3.1 提示指南](https://llama.meta.com/docs/how-to-guides/prompting)
- [官方微调 Llama 指南](https://llama.meta.com/docs/how-to-guides/fine-tuning)

## 相关页面

- [[DeepSeek-R1入门]]
- [[OpenAI-GPT-4.5入门]]
- [[框架指南]]
