---
tags: [ai-sdk, provider, google, gemini]
aliases: [Google Provider, Gemini Provider, Google Generative AI]
---

# Google Generative AI

> 原文: [Google Generative AI Provider](https://ai-sdk.dev/providers/ai-sdk-providers/google-generative-ai)

## 概述

Google Generative AI 提供商支持 Google 的 Gemini 系列模型。

## 安装

```bash
pnpm add @ai-sdk/google
```

## 配置

```typescript
import { createGoogleGenerativeAI } from '@ai-sdk/google';

const google = createGoogleGenerativeAI({
  apiKey: process.env.GOOGLE_GENERATIVE_AI_API_KEY,
});
```

## 支持的模型

- Gemini 3 Pro / Flash
- Gemini 2.5 Pro / Flash
- Gemini 2.0 Flash
- Gemini 1.5 Pro / Flash

## 能力

- ✅ 图像输入
- ✅ 对象生成
- ✅ 工具使用
- ✅ 工具流式
- ✅ 视频生成 (Veo)

## 使用示例

```typescript
import { generateText } from 'ai';
import { google } from '@ai-sdk/google';

const { text } = await generateText({
  model: google('gemini-3-pro-preview'),
  prompt: 'What is machine learning?',
});
```

## Google Vertex AI

如果需要通过 Google Cloud 使用，可以用 Vertex AI 提供商：

```bash
pnpm add @ai-sdk/google-vertex
```

```typescript
import { createVertex } from '@ai-sdk/google-vertex';

const vertex = createVertex({
  project: 'my-project',
  location: 'us-central1',
});
```

## 相关页面

- [[提供商与模型]] - 全部提供商列表
- [[生成文本]] - 文本生成
- [[视频生成]] - 视频生成
