---
tags: [ai-sdk, getting-started, openai, responses-api, agents]
aliases: [Get started with OpenAI Responses API, OpenAI Responses API Guide]
---

# OpenAI Responses API 入门

> 原文: [Get started with OpenAI Responses API](https://ai-sdk.dev/docs/guides/openai-responses)

## 概述

随着 [OpenAI Responses API 的发布](https://openai.com/index/new-tools-for-building-agents/)，现在是开始构建 AI 应用的最佳时机，特别是那些需要更深层次世界理解的应用。

[AI SDK](https://ai-sdk.dev/) 是一个强大的 TypeScript 工具包，用于使用大语言模型构建 AI 应用，支持 React、Next.js、Vue、Svelte、Node.js 等流行框架。

## OpenAI Responses API

OpenAI 最近发布了 Responses API，这是一种在 OpenAI 平台上构建应用的全新方式。新 API 提供了持久化聊天历史、用于增强 LLM 响应的网络搜索工具、用于查找相关文件的文件搜索工具，以及用于构建可以与计算机交互和操作的代理的计算机使用工具。

## 使用 AI SDK 入门

```ts
import { generateText } from 'ai';
import { openai } from '@ai-sdk/openai';

const { text } = await generateText({
  model: openai.responses('gpt-4o'),
  prompt: 'Explain the concept of quantum entanglement.',
});
```

### 生成结构化数据

```ts
import { generateObject } from 'ai';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';

const { object } = await generateObject({
  model: openai.responses('gpt-4o'),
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

const { text } = await generateText({
  model: openai.responses('gpt-4o'),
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

### 网络搜索工具

Responses API 引入了一个内置的用于增强响应的工具 `webSearch`：

```ts
import { openai } from '@ai-sdk/openai';
import { generateText } from 'ai';

const result = await generateText({
  model: openai.responses('gpt-4o-mini'),
  prompt: 'What happened in San Francisco last week?',
  tools: {
    web_search_preview: openai.tools.webSearchPreview(),
  },
});

console.log(result.text);
console.log(result.sources);
```

可以指定查询特定的元数据来提高搜索结果质量：

```ts
import { generateText } from 'ai';

const result = await generateText({
  model: openai.responses('gpt-4o-mini'),
  prompt: 'What happened in San Francisco last week?',
  tools: {
    web_search_preview: openai.tools.webSearchPreview({
      searchContextSize: 'high',
      userLocation: {
        type: 'approximate',
        city: 'San Francisco',
        region: 'California',
      },
    }),
  },
});

console.log(result.text);
console.log(result.sources);
```

## 使用持久化

使用 Responses API，你可以跨请求在 OpenAI 中持久化聊天历史：

```tsx filename="app/api/chat/route.ts"
import { openai } from '@ai-sdk/openai';
import { generateText } from 'ai';

const result1 = await generateText({
  model: openai.responses('gpt-4o-mini'),
  prompt: 'Invent a new holiday and describe its traditions.',
});

const result2 = await generateText({
  model: openai.responses('gpt-4o-mini'),
  prompt: 'Summarize in 2 sentences',
  providerOptions: {
    openai: {
      previousResponseId: result1.providerMetadata?.openai.responseId as string,
    },
  },
});
```

## 从 Completions API 迁移

从 OpenAI Completions API 迁移到新的 Responses API 很简单。只需将提供商实例从 `openai(modelId)` 更改为 `openai.responses(modelId)`：

```ts
import { generateText } from 'ai';
import { openai } from '@ai-sdk/openai';

// Completions API
const { text } = await generateText({
  model: openai('gpt-4o'),
  prompt: 'Explain the concept of quantum entanglement.',
});

// Responses API
const { text } = await generateText({
  model: openai.responses('gpt-4o'),
  prompt: 'Explain the concept of quantum entanglement.',
});
```

使用 Responses API 时，之前在模型提供商实例上指定的提供商特定选项现在已移至 `providerOptions` 对象。

## 开始使用

1. 探索文档 [ai-sdk.dev/docs](https://ai-sdk.dev/docs)
2. 查看实际示例 [ai-sdk.dev/examples](https://ai-sdk.dev/examples)
3. 深入了解高级指南 [ai-sdk.dev/docs/guides](https://ai-sdk.dev/docs/guides)
4. 查看可部署的 AI 模板 [vercel.com/templates?type=ai](https://vercel.com/templates?type=ai)

## 相关页面

- [[OpenAI-GPT-4.5入门]]
- [[OpenAI-o1入门]]
- [[OpenAI-o3-mini入门]]
