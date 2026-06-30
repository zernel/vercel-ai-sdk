---
tags: [ai-sdk, getting-started, deepseek, reasoning, open-source]
aliases: [Get started with DeepSeek R1, DeepSeek R1 Guide]
---

# DeepSeek R1 入门

> 原文: [Get started with DeepSeek R1](https://ai-sdk.dev/docs/guides/deepseek-r1)

## 概述

随着 [DeepSeek R1 的发布](https://api-docs.deepseek.com/news/news250528)，现在是开始构建 AI 应用的最佳时机，特别是那些需要复杂推理能力的应用。

[AI SDK](https://ai-sdk.dev/) 是一个强大的 TypeScript 工具包，用于使用 DeepSeek R1 等大语言模型构建 AI 应用，支持 React、Next.js、Vue、Svelte、Node.js 等流行框架。

## DeepSeek R1

DeepSeek R1 是一系列先进的 AI 模型，旨在解决科学、编码和数学领域的复杂推理任务。这些模型经过优化，可以"在回答前思考"，产生详细的内部思维链来帮助解决具有挑战性的问题。

该系列包括两个主要变体：

- **DeepSeek R1-Zero**：完全使用强化学习（RL）训练，没有任何监督微调。它表现出高级推理能力，但在可读性和格式方面可能存在问题。
- **DeepSeek R1**：将强化学习与冷启动数据和监督微调相结合，以提高推理性能和输出的可读性。

### 基准测试

- **AIME 2024 (Pass@1)**：79.8%
- **MATH-500 (Pass@1)**：97.3%
- **Codeforces (百分位)**：前 4% (96.3%)
- **GPQA Diamond (Pass@1)**：71.5%

### 提示工程

1. **使用结构化格式**：利用模型首选的输出结构，使用 `<think>` 标签进行推理，`<answer>` 标签给出最终结果
2. **首选零样本提示**：避免少样本提示，因为它可能降低性能
3. **指定输出期望**：通过定义所需格式来引导模型

## 使用 AI SDK 入门

```ts
import { deepseek } from '@ai-sdk/deepseek';
import { generateText } from 'ai';

const { reasoning, text } = await generateText({
  model: deepseek('deepseek-reasoner'),
  prompt: 'Explain quantum entanglement.',
});
```

通过 Fireworks 使用：

```ts
import { fireworks } from '@ai-sdk/fireworks';
import {
  generateText,
  wrapLanguageModel,
  extractReasoningMiddleware,
} from 'ai';

const enhancedModel = wrapLanguageModel({
  model: fireworks('accounts/fireworks/models/deepseek-r1'),
  middleware: extractReasoningMiddleware({ tagName: 'think' }),
});

const { reasoning, text } = await generateText({
  model: enhancedModel,
  prompt: 'Explain quantum entanglement.',
});
```

通过 Groq 使用：

```ts
import { groq } from '@ai-sdk/groq';
import {
  generateText,
  wrapLanguageModel,
  extractReasoningMiddleware,
} from 'ai';

const enhancedModel = wrapLanguageModel({
  model: groq('deepseek-r1-distill-llama-70b'),
  middleware: extractReasoningMiddleware({ tagName: 'think' }),
});

const { reasoning, text } = await generateText({
  model: enhancedModel,
  prompt: 'Explain quantum entanglement.',
});
```

> AI SDK 提供了中间件 `extractReasoningMiddleware`，可用于从模型输出中提取推理令牌。

### 模型提供商比较

| 提供商 | 模型 ID | 推理令牌 |
| --- | --- | --- |
| DeepSeek | `deepseek-reasoner` | 支持 |
| Fireworks | `accounts/fireworks/models/deepseek-r1` | 需要中间件 |
| Groq | `deepseek-r1-distill-llama-70b` | 需要中间件 |
| Azure | `DeepSeek-R1` | 需要中间件 |
| Together AI | `deepseek-ai/DeepSeek-R1` | 需要中间件 |

### 构建交互式界面

安装依赖：

```bash
pnpm install ai @ai-sdk/deepseek @ai-sdk/react
```

创建路由处理器：

```tsx filename="app/api/chat/route.ts"
import { deepseek } from '@ai-sdk/deepseek';
import { convertToModelMessages, streamText, UIMessage } from 'ai';

export async function POST(req: Request) {
  const { messages }: { messages: UIMessage[] } = await req.json();

  const result = streamText({
    model: deepseek('deepseek-reasoner'),
    messages: convertToModelMessages(messages),
  });

  return result.toUIMessageStreamResponse({
    sendReasoning: true,
  });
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
          {message.reasoning && <pre>{message.reasoning}</pre>}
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

## 限制

- 不支持工具调用：DeepSeek R1 不能直接与 API 或外部工具交互
- 不支持对象生成：DeepSeek R1 不支持结构化对象生成，但可以与支持结构化对象生成的模型（如 gpt-4o-mini）结合使用

## 开始使用

1. 探索文档 [ai-sdk.dev/docs](https://ai-sdk.dev/docs)
2. 查看实际示例 [ai-sdk.dev/examples](https://ai-sdk.dev/examples)
3. 深入了解高级指南 [ai-sdk.dev/docs/guides](https://ai-sdk.dev/docs/guides)
4. 使用可部署的 AI 模板 [vercel.com/templates?type=ai](https://vercel.com/templates?type=ai)

DeepSeek R1 为推理密集型 AI 应用开辟了新机遇。

## 相关页面

- [[OpenAI-o1入门]]
- [[OpenAI-o3-mini入门]]
- [[Llama-3.1入门]]
