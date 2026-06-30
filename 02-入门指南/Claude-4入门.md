---
tags: [ai-sdk, getting-started, claude, anthropic, reasoning]
aliases: [Get started with Claude 4, Claude 4 Guide]
---

# Claude 4 入门

> 原文: [Get started with Claude 4](https://ai-sdk.dev/docs/guides/claude-4)

## 概述

随着 Claude 4 的发布，现在是开始构建 AI 应用的最佳时机，特别是那些需要复杂推理能力和高级智能的应用。

[AI SDK](https://ai-sdk.dev/) 是一个强大的 TypeScript 工具包，用于使用 Claude 4 等大语言模型构建 AI 应用，支持 React、Next.js、Vue、Svelte、Node.js 等流行框架。

## Claude 4 简介

Claude 4 是 Anthropic 迄今最先进的模型系列，在推理、指令遵循、编码和知识任务方面提供卓越的能力。提供 Sonnet 和 Opus 两种变体，Claude 4 以增强的可靠性和控制力提供最先进的性能。

Claude 4 擅长复杂推理、代码生成和分析、详细内容创建以及代理能力，非常适合驱动复杂的 AI 工作流、面向客户的代理以及需要细致理解和响应的应用。

### Claude 4 模型的提示工程

1. **提供明确的指示**：清楚说明你希望模型做什么
2. **包含上下文和动机**：解释为什么执行某个任务
3. **避免负面示例**：只展示你想看到的行为

## 使用 AI SDK 入门

```ts
import { anthropic } from '@ai-sdk/anthropic';
import { generateText } from 'ai';

const { text, reasoning, reasoningDetails } = await generateText({
  model: anthropic('claude-4-sonnet-20250514'),
  prompt: 'How will quantum computing impact cryptography by 2050?',
});
console.log(text);
```

### 推理能力

Claude 4 增强了在 Claude 3.7 Sonnet 中首次引入的扩展思考能力。你可以使用 `thinking` 提供商选项并指定思考令牌预算来启用扩展思考：

```ts
import { anthropic, AnthropicProviderOptions } from '@ai-sdk/anthropic';
import { generateText } from 'ai';

const { text, reasoning, reasoningDetails } = await generateText({
  model: anthropic('claude-4-sonnet-20250514'),
  prompt: 'How will quantum computing impact cryptography by 2050?',
  providerOptions: {
    anthropic: {
      thinking: { type: 'enabled', budgetTokens: 15000 },
    } satisfies AnthropicProviderOptions,
  },
  headers: {
    'anthropic-beta': 'interleaved-thinking-2025-05-14',
  },
});

console.log(text);
console.log(reasoning);
console.log(reasoningDetails);
```

### 构建交互式界面

创建路由处理器：

```tsx filename="app/api/chat/route.ts"
import { anthropic, AnthropicProviderOptions } from '@ai-sdk/anthropic';
import { streamText } from 'ai';

export async function POST(req: Request) {
  const { messages } = await req.json();

  const result = streamText({
    model: anthropic('claude-4-sonnet-20250514'),
    messages,
    headers: {
      'anthropic-beta': 'interleaved-thinking-2025-05-14',
    },
    providerOptions: {
      anthropic: {
        thinking: { type: 'enabled', budgetTokens: 15000 },
      } satisfies AnthropicProviderOptions,
    },
  });

  return result.toDataStreamResponse({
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
    <div className="flex flex-col h-screen max-w-2xl mx-auto p-4">
      <div className="flex-1 overflow-y-auto space-y-4 mb-4">
        {messages.map(message => (
          <div
            key={message.id}
            className={`p-3 rounded-lg ${
              message.role === 'user' ? 'bg-blue-50 ml-auto' : 'bg-gray-50'
            }`}
          >
            <p className="font-semibold">
              {message.role === 'user' ? 'You' : 'Claude 4'}
            </p>
            {message.parts.map((part, index) => {
              if (part.type === 'text') {
                return (
                  <div key={index} className="mt-1">
                    {part.text}
                  </div>
                );
              }
              if (part.type === 'reasoning') {
                return (
                  <pre
                    key={index}
                    className="bg-gray-100 p-2 rounded mt-2 text-xs overflow-x-auto"
                  >
                    <details>
                      <summary className="cursor-pointer">
                        View reasoning
                      </summary>
                      {part.details.map(detail =>
                        detail.type === 'text' ? detail.text : '<redacted>',
                      )}
                    </details>
                  </pre>
                );
              }
            })}
          </div>
        ))}
      </div>
      <form onSubmit={handleSubmit} className="flex gap-2">
        <input
          name="prompt"
          value={input}
          onChange={handleInputChange}
          className="flex-1 p-2 border rounded focus:outline-none focus:ring-2 focus:ring-blue-500"
          placeholder="Ask Claude 4 something..."
        />
        <button
          type="submit"
          className="bg-blue-500 text-white px-4 py-2 rounded hover:bg-blue-600"
        >
          Send
        </button>
      </form>
    </div>
  );
}
```

### Claude 4 模型变体

- **Claude Sonnet 4**：平衡性能，适合大多数企业应用
- **Claude Opus 4**：Anthropic 最强大的模型，最佳编码模型，擅长长时间运行的任务

## 开始使用

1. 探索文档 [ai-sdk.dev/docs](https://ai-sdk.dev/docs)
2. 查看实际示例 [ai-sdk.dev/examples](https://ai-sdk.dev/examples)
3. 深入了解高级指南 [ai-sdk.dev/docs/guides](https://ai-sdk.dev/docs/guides)
4. 使用可部署的 AI 模板 [vercel.com/templates?type=ai](https://vercel.com/templates?type=ai)

## 相关页面

- [[Claude-3.7-Sonnet入门]]
- [[Computer-Use入门]]
- [[OpenAI-o1入门]]
