---
tags: [ai-sdk, getting-started, claude, anthropic, reasoning]
aliases: [Get started with Claude 3.7 Sonnet, Claude 3.7 Sonnet Guide]
---

# Claude 3.7 Sonnet 入门

> 原文: [Get started with Claude 3.7 Sonnet](https://ai-sdk.dev/docs/guides/claude-3-7-sonnet)

## 概述

随着 [Claude 3.7 Sonnet 的发布](https://www.anthropic.com/news/claude-3-7-sonnet)，现在是开始构建 AI 应用的最佳时机，特别是那些需要复杂推理能力的应用。

[AI SDK](https://ai-sdk.dev/) 是一个强大的 TypeScript 工具包，用于使用 Claude 3.7 Sonnet 等大语言模型构建 AI 应用，支持 React、Next.js、Vue、Svelte、Node.js 等流行框架。

## Claude 3.7 Sonnet

Claude 3.7 Sonnet 是 Anthropic 迄今最智能的模型，也是第一个提供扩展思考的 Claude 模型 -- 通过仔细、逐步推理解决复杂问题的能力。Claude 3.7 Sonnet 在编码方面是最先进的，在计算机使用、代理能力、复杂推理和内容生成方面都有进步。

## 使用 AI SDK 入门

```ts
import { anthropic } from '@ai-sdk/anthropic';
import { generateText } from 'ai';

const { text, reasoning, reasoningDetails } = await generateText({
  model: anthropic('claude-3-7-sonnet-20250219'),
  prompt: 'How many people will live in the world in 2040?',
});
console.log(text);
```

统一接口意味着你可以轻松切换提供商。例如，通过 Amazon Bedrock 使用 Claude 3.7 Sonnet：

```ts
import { bedrock } from '@ai-sdk/amazon-bedrock';
import { generateText } from 'ai';

const { reasoning, text } = await generateText({
  model: bedrock('anthropic.claude-3-7-sonnet-20250219-v1:0'),
  prompt: 'How many people will live in the world in 2040?',
});
```

### 推理能力

Claude 3.7 Sonnet 引入了新的扩展思考能力。你可以使用 `thinking` 提供商选项并指定思考令牌预算来启用它：

```ts
import { anthropic, AnthropicProviderOptions } from '@ai-sdk/anthropic';
import { generateText } from 'ai';

const { text, reasoning, reasoningDetails } = await generateText({
  model: anthropic('claude-3-7-sonnet-20250219'),
  prompt: 'How many people will live in the world in 2040?',
  providerOptions: {
    anthropic: {
      thinking: { type: 'enabled', budgetTokens: 12000 },
    } satisfies AnthropicProviderOptions,
  },
});

console.log(reasoning);
console.log(reasoningDetails);
console.log(text);
```

### 构建交互式界面

安装依赖：

```bash
npm install ai @ai-sdk/anthropic
```

创建路由处理器：

```tsx filename="app/api/chat/route.ts"
import { anthropic, AnthropicProviderOptions } from '@ai-sdk/anthropic';
import { streamText, UIMessage, convertToModelMessages } from 'ai';

export async function POST(req: Request) {
  const { messages }: { messages: UIMessage[] } = await req.json();

  const result = streamText({
    model: anthropic('claude-3-7-sonnet-20250219'),
    messages: convertToModelMessages(messages),
    providerOptions: {
      anthropic: {
        thinking: { type: 'enabled', budgetTokens: 12000 },
      } satisfies AnthropicProviderOptions,
    },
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
          {message.parts.map((part, index) => {
            if (part.type === 'text') {
              return <div key={index}>{part.text}</div>;
            }
            if (part.type === 'reasoning') {
              return (
                <pre key={index}>
                  {part.details.map(detail =>
                    detail.type === 'text' ? detail.text : '<redacted>',
                  )}
                </pre>
              );
            }
          })}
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
4. 使用可部署的 AI 模板 [vercel.com/templates?type=ai](https://vercel.com/templates?type=ai)

Claude 3.7 Sonnet 为推理密集型 AI 应用开辟了新机遇。今天就开始构建，在你的 AI 项目中利用高级推理的力量。

## 相关页面

- [[Claude-4入门]]
- [[Computer-Use入门]]
- [[OpenAI-o1入门]]
