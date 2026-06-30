---
tags: [ai-sdk, recipe, rag, chatbot, embeddings]
aliases: [RAG Chatbot Guide, RAG Agent]
---

# RAG 聊天机器人指南

> 原文: [RAG Chatbot Guide](https://ai-sdk.dev/docs/guides/rag-chatbot)

## 概述

在本指南中，你将学习如何构建一个检索增强生成（RAG）代理。

### 什么是 RAG？

RAG 代表检索增强生成。简单来说，RAG 是向大语言模型（LLM）提供与提示词相关的特定信息的过程。

### 为什么 RAG 很重要？

虽然 LLM 很强大，但它们能推理的信息仅限于训练数据。当你询问 LLM 超出其训练数据的信息时（比如专有数据或模型训练截止日期之后的常识），这个问题就会显现出来。RAG 通过获取与提示词相关的信息并将其作为上下文传递给模型来解决这个问题。

举个简单的例子，想象询问模型你最喜欢的食物：

```txt
**输入**
我最喜欢的食物是什么？

**生成**
我没有关于个人的信息，包括他们喜欢的食物。
```

毫不奇怪，模型不知道。但想象一下，在你的提示词旁边，模型收到了一些额外的上下文：

```txt
**输入**
仅使用提供的上下文回答用户的提示。
用户提示：'我最喜欢的食物是什么？'
上下文：用户喜欢鸡块

**生成**
你最喜欢的食物是鸡块！
```

就这样，你通过向查询提供相关信息来增强了模型的生成。

### 嵌入（Embedding）

嵌入是一种将单词、短语或图像表示为高维空间中向量的方法。在这个空间中，相似的单词彼此接近，单词之间的距离可以用来衡量它们的相似性。

在实践中，这意味着如果你嵌入单词 `cat` 和 `dog`，你会期望它们在向量空间中被绘制得很近。计算两个向量之间相似性的过程称为"余弦相似度"，值为 1 表示高度相似，值为 -1 表示高度对立。

### 分块（Chunking）

分块是指将特定源材料分解成更小片段的过程。有许多不同的分块方法，值得实验，因为最有效的方法可能因用例而异。一种简单且常见的分块方法是按句子分隔书面内容。

一旦你的源材料被适当分块，你可以嵌入每个块，然后将嵌入和块一起存储在数据库中。在本教程中，你将使用 [Postgres](https://www.postgresql.org/) 和 [pgvector](https://github.com/pgvector/pgvector) 插件。

### 整合在一起

将所有这些结合在一起，RAG 是通过嵌入用户查询、检索具有最高语义相似性的相关源材料（块），然后将它们与初始查询一起作为上下文传递，从而使模型能够用训练数据之外的信息进行响应的过程。

## 项目设置

本项目使用以下技术栈：

- [Next.js](https://nextjs.org) 14 (App Router)
- [AI SDK](https://ai-sdk.dev/docs)
- [OpenAI](https://openai.com)
- [Drizzle ORM](https://orm.drizzle.team)
- [Postgres](https://www.postgresql.org/) 和 [pgvector](https://github.com/pgvector/pgvector)
- [shadcn-ui](https://ui.shadcn.com) 和 [TailwindCSS](https://tailwindcss.com)

### 克隆仓库

```bash
git clone https://github.com/vercel/ai-sdk-rag-starter
cd ai-sdk-rag-starter
```

安装依赖：

```bash
pnpm install
```

### 创建数据库

你需要一个 Postgres 数据库来完成本教程。复制 `.env.example` 文件并重命名为 `.env`，然后在其中填入数据库连接字符串。

```bash
cp .env.example .env
pnpm db:migrate
```

### OpenAI API 密钥

你需要一个 OpenAI API 密钥。前往 [platform.openai.com](http://platform.openai.com/) 生成 API 密钥，然后粘贴到 `.env` 文件中。

## 构建

### 创建嵌入表

创建新文件 `lib/db/schema/embeddings.ts`：

```tsx filename="lib/db/schema/embeddings.ts"
import { nanoid } from '@/lib/utils';
import { index, pgTable, text, varchar, vector } from 'drizzle-orm/pg-core';
import { resources } from './resources';

export const embeddings = pgTable(
  'embeddings',
  {
    id: varchar('id', { length: 191 })
      .primaryKey()
      .$defaultFn(() => nanoid()),
    resourceId: varchar('resource_id', { length: 191 }).references(
      () => resources.id,
      { onDelete: 'cascade' },
    ),
    content: text('content').notNull(),
    embedding: vector('embedding', { dimensions: 1536 }).notNull(),
  },
  table => ({
    embeddingIndex: index('embeddingIndex').using(
      'hnsw',
      table.embedding.op('vector_cosine_ops'),
    ),
  }),
);
```

该表有四列：
- `id` - 唯一标识符
- `resourceId` - 完整源材料的外键关系
- `content` - 纯文本块
- `embedding` - 纯文本块的向量表示

```bash
pnpm db:push
```

### 添加嵌入逻辑

安装 AI SDK：

```bash
pnpm add ai @ai-sdk/react @ai-sdk/openai
```

创建 `lib/ai/embedding.ts` 文件：

```tsx filename="lib/ai/embedding.ts"
import { embedMany } from 'ai';
import { openai } from '@ai-sdk/openai';

const embeddingModel = openai.embedding('text-embedding-ada-002');

const generateChunks = (input: string): string[] => {
  return input
    .trim()
    .split('.')
    .filter(i => i !== '');
};

export const generateEmbeddings = async (
  value: string,
): Promise<Array<{ embedding: number[]; content: string }>> => {
  const chunks = generateChunks(value);
  const { embeddings } = await embedMany({
    model: embeddingModel,
    values: chunks,
  });
  return embeddings.map((e, i) => ({ content: chunks[i], embedding: e }));
};
```

### 更新 Server Action

更新 `lib/actions/resources.ts` 以在创建资源时生成嵌入：

```tsx filename="lib/actions/resources.ts"
'use server';

import {
  NewResourceParams,
  insertResourceSchema,
  resources,
} from '@/lib/db/schema/resources';
import { db } from '../db';
import { generateEmbeddings } from '../ai/embedding';
import { embeddings as embeddingsTable } from '../db/schema/embeddings';

export const createResource = async (input: NewResourceParams) => {
  try {
    const { content } = insertResourceSchema.parse(input);

    const [resource] = await db
      .insert(resources)
      .values({ content })
      .returning();

    const embeddings = await generateEmbeddings(content);
    await db.insert(embeddingsTable).values(
      embeddings.map(embedding => ({
        resourceId: resource.id,
        ...embedding,
      })),
    );

    return 'Resource successfully created and embedded.';
  } catch (error) {
    return error instanceof Error && error.message.length > 0
      ? error.message
      : 'Error, please try again.';
  }
};
```

### 创建根页面

```tsx filename="app/page.tsx"
'use client';

import { useChat } from '@ai-sdk/react';

export default function Chat() {
  const { messages, input, handleInputChange, handleSubmit } = useChat();
  return (
    <div className="flex flex-col w-full max-w-md py-24 mx-auto stretch">
      <div className="space-y-4">
        {messages.map(m => (
          <div key={m.id} className="whitespace-pre-wrap">
            <div>
              <div className="font-bold">{m.role}</div>
              <p>{m.content}</p>
            </div>
          </div>
        ))}
      </div>

      <form onSubmit={handleSubmit}>
        <input
          className="fixed bottom-0 w-full max-w-md p-2 mb-8 border border-gray-300 rounded shadow-xl"
          value={input}
          placeholder="Say something..."
          onChange={handleInputChange}
        />
      </form>
    </div>
  );
}
```

### 创建 API 路由

创建 `app/api/chat/route.ts`：

```tsx filename="app/api/chat/route.ts"
import { openai } from '@ai-sdk/openai';
import { streamText } from 'ai';

export const maxDuration = 30;

export async function POST(req: Request) {
  const { messages } = await req.json();

  const result = streamText({
    model: openai('gpt-4o'),
    system: `You are a helpful assistant. Check your knowledge base before answering any questions.
    Only respond to questions using information from tool calls.
    if no relevant information is found in the tool calls, respond, "Sorry, I don't know."`,
    messages,
  });

  return result.toDataStreamResponse();
}
```

### 使用工具

#### 添加资源工具

```tsx filename="app/api/chat/route.ts"
import { createResource } from '@/lib/actions/resources';
import { openai } from '@ai-sdk/openai';
import { streamText, tool } from 'ai';
import { z } from 'zod';

export const maxDuration = 30;

export async function POST(req: Request) {
  const { messages } = await req.json();

  const result = streamText({
    model: openai('gpt-4o'),
    system: `You are a helpful assistant. Check your knowledge base before answering any questions.
    Only respond to questions using information from tool calls.
    if no relevant information is found in the tool calls, respond, "Sorry, I don't know."`,
    messages,
    tools: {
      addResource: tool({
        description: `add a resource to your knowledge base.
          If the user provides a random piece of knowledge unprompted, use this tool without asking for confirmation.`,
        parameters: z.object({
          content: z
            .string()
            .describe('the content or resource to add to the knowledge base'),
        }),
        execute: async ({ content }) => createResource({ content }),
      }),
    },
  });

  return result.toDataStreamResponse();
}
```

#### 检索资源工具

更新 `lib/ai/embedding.ts` 添加相似性搜索：

```tsx filename="lib/ai/embedding.ts"
import { embed, embedMany } from 'ai';
import { openai } from '@ai-sdk/openai';
import { db } from '../db';
import { cosineDistance, desc, gt, sql } from 'drizzle-orm';
import { embeddings } from '../db/schema/embeddings';

const embeddingModel = openai.embedding('text-embedding-ada-002');

const generateChunks = (input: string): string[] => {
  return input
    .trim()
    .split('.')
    .filter(i => i !== '');
};

export const generateEmbeddings = async (
  value: string,
): Promise<Array<{ embedding: number[]; content: string }>> => {
  const chunks = generateChunks(value);
  const { embeddings } = await embedMany({
    model: embeddingModel,
    values: chunks,
  });
  return embeddings.map((e, i) => ({ content: chunks[i], embedding: e }));
};

export const generateEmbedding = async (value: string): Promise<number[]> => {
  const input = value.replaceAll('\\n', ' ');
  const { embedding } = await embed({
    model: embeddingModel,
    value: input,
  });
  return embedding;
};

export const findRelevantContent = async (userQuery: string) => {
  const userQueryEmbedded = await generateEmbedding(userQuery);
  const similarity = sql<number>`1 - (${cosineDistance(
    embeddings.embedding,
    userQueryEmbedded,
  )})`;
  const similarGuides = await db
    .select({ name: embeddings.content, similarity })
    .from(embeddings)
    .where(gt(similarity, 0.5))
    .orderBy(t => desc(t.similarity))
    .limit(4);
  return similarGuides;
};
```

在路由处理器中添加 `getInformation` 工具：

```ts filename="api/chat/route.ts"
import { createResource } from '@/lib/actions/resources';
import { openai } from '@ai-sdk/openai';
import { streamText, tool } from 'ai';
import { z } from 'zod';
import { findRelevantContent } from '@/lib/ai/embedding';

export const maxDuration = 30;

export async function POST(req: Request) {
  const { messages } = await req.json();

  const result = streamText({
    model: openai('gpt-4o'),
    messages,
    system: `You are a helpful assistant. Check your knowledge base before answering any questions.
    Only respond to questions using information from tool calls.
    if no relevant information is found in the tool calls, respond, "Sorry, I don't know."`,
    tools: {
      addResource: tool({
        description: `add a resource to your knowledge base.
          If the user provides a random piece of knowledge unprompted, use this tool without asking for confirmation.`,
        parameters: z.object({
          content: z
            .string()
            .describe('the content or resource to add to the knowledge base'),
        }),
        execute: async ({ content }) => createResource({ content }),
      }),
      getInformation: tool({
        description: `get information from your knowledge base to answer questions.`,
        parameters: z.object({
          question: z.string().describe('the users question'),
        }),
        execute: async ({ question }) => findRelevantContent(question),
      }),
    },
  });

  return result.toDataStreamResponse();
}
```

## 结论

恭喜，你已成功构建了一个能够动态添加和检索知识库信息的 AI 聊天机器人。在本指南中，你学习了如何创建和存储嵌入、设置 Server Action 来管理资源，以及使用工具来扩展聊天机器人的能力。

## 相关页面

- [[多模态聊天机器人]]
- [[Slack-AI聊天机器人]]
- [[自然语言PostgreSQL]]
