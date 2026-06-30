---
tags: [ai-sdk, 入门, nodejs, 后端]
aliases: [Node.js Quickstart, Node.js 入门]
---

# 快速开始 - Node.js

> 原文: [Node.js](https://ai-sdk.dev/docs/getting-started/nodejs)

## 安装

```bash
pnpm add ai @ai-sdk/openai
```

## 基本使用

```typescript
import { generateText, streamText } from 'ai';
import { openai } from '@ai-sdk/openai';

// 非流式
const { text } = await generateText({
  model: openai('gpt-5'),
  prompt: 'Explain quantum computing in simple terms.',
});

console.log(text);

// 流式
const result = streamText({
  model: openai('gpt-5'),
  prompt: 'Write a short story.',
});

for await (const chunk of result.textStream) {
  process.stdout.write(chunk);
}
```

## 搭配 Express

```typescript
import express from 'express';
import { streamText } from 'ai';
import { openai } from '@ai-sdk/openai';

const app = express();
app.use(express.json());

app.post('/chat', async (req, res) => {
  const result = streamText({
    model: openai('gpt-5'),
    messages: req.body.messages,
  });

  result.pipeDataStreamToResponse(res);
});

app.listen(3000);
```

## 相关页面

- [[框架指南]] - 各后端框架指南
- [[生成文本]] - 文本生成详情
- [[快速开始-Next.js-App-Router]] - Next.js 入门
