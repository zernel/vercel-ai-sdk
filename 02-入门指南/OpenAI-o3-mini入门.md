---
tags: [ai-sdk, getting-started, openai, o3-mini, reasoning, stem]
aliases: [Get started with OpenAI o3-mini, OpenAI o3-mini Guide]
---

# OpenAI o3-mini 入门

> 原文: [Get started with OpenAI o3-mini](https://ai-sdk.dev/docs/guides/o3-mini)

## 概述

随着 [OpenAI o3-mini 模型的发布](https://openai.com/index/openai-o3-mini/)，现在是开始构建 AI 应用的最佳时机，特别是那些需要复杂 STEM 推理能力的应用。

[AI SDK](https://ai-sdk.dev/) 是一个强大的 TypeScript 工具包，用于使用 OpenAI o3-mini 等大语言模型构建 AI 应用，支持 React、Next.js、Vue、Svelte、Node.js 等流行框架。

## OpenAI o3-mini

OpenAI 最近发布了一个针对 STEM 推理优化的新 AI 模型，在科学、数学和编码任务中表现出色。o3-mini 在这些领域的性能与 o1 匹配，同时提供更快的响应和更低的成本。该模型支持工具调用、结构化输出和系统消息。

o3-mini 提供三个推理努力级别：

1. **低（Low）**：针对速度优化，同时保持良好的推理能力
2. **中（Medium）**：平衡方法，匹配 o1 的性能水平
3. **高（High）**：增强推理能力，在许多 STEM 领域超过 o1

| 模型 | 流式传输 | 工具调用 | 结构化输出 | 推理努力 | 图像输入 |
| --- | --- | --- | --- | --- | --- |
| o3-mini | 支持 | 支持 | 支持 | 支持 | 不支持 |

### 基准测试

- AIME 竞赛数学题：87.3% 准确率
- 博士级科学题（GPQA Diamond）：79.7% 准确率
- 竞赛编程（Codeforces）：2130 Elo 评分
- 已验证软件工程任务（SWE-bench）：49.3% 准确率

### 提示工程

o3-mini 模型使用简单的提示词效果最佳：

1. 保持提示词简单直接
2. 避免思维链提示词
3. 使用分隔符提高清晰度

## 使用 AI SDK 入门

```ts
import { generateText } from 'ai';
import { openai } from '@ai-sdk/openai';

const { text } = await generateText({
  model: openai('o3-mini'),
  prompt: 'Explain the concept of quantum entanglement.',
});
```

> 要使用 o3-mini，你必须使用 @ai-sdk/openai 版本 1.1.9 或更高版本。

### 调整推理努力

```ts
import { generateText } from 'ai';
import { openai } from '@ai-sdk/openai';

const { text } = await generateText({
  model: openai('o3-mini'),
  prompt: 'Explain quantum entanglement briefly.',
  providerOptions: {
    openai: { reasoningEffort: 'low' },
  },
});
```

### 生成结构化数据

```ts
import { generateObject } from 'ai';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';

const { object } = await generateObject({
  model: openai('o3-mini'),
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
  model: openai('o3-mini'),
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

export const maxDuration = 300;

export async function POST(req: Request) {
  const { messages }: { messages: UIMessage[] } = await req.json();

  const result = streamText({
    model: openai('o3-mini'),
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
2. 查看 OpenAI 提供商中对 o3-mini 的支持
3. 查看实际示例 [ai-sdk.dev/examples](https://ai-sdk.dev/examples)
4. 深入了解高级指南 [ai-sdk.dev/docs/guides](https://ai-sdk.dev/docs/guides)
5. 查看可部署的 AI 模板 [vercel.com/templates?type=ai](https://vercel.com/templates?type=ai)

## 相关页面

- [[OpenAI-o1入门]]
- [[OpenAI-Responses-API入门]]
- [[DeepSeek-R1入门]]
