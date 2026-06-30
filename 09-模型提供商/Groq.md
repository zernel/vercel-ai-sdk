---
tags: [ai-sdk, provider, groq]
aliases: [Groq Provider]
---

# Groq

> 原文: [Groq Provider](https://ai-sdk.dev/providers/ai-sdk-providers/groq)

## 概述

Groq 提供商使用 Groq 的 LPU 推理引擎，提供极快的推理速度。

## 安装

```bash
pnpm add @ai-sdk/groq
```

## 配置

```typescript
import { createGroq } from '@ai-sdk/groq';

const groq = createGroq({
  apiKey: process.env.GROQ_API_KEY,
});
```

## 支持的模型

- Llama 4 Scout / Maverick
- Llama 3.3 70B / Llama 3.1 8B
- Mixtral 8x7B
- Gemma 2 9B

## 使用示例

```typescript
import { generateText } from 'ai';
import { groq } from '@ai-sdk/groq';

const { text } = await generateText({
  model: groq('llama-3.3-70b-versatile'),
  prompt: 'Hello from Groq!',
});
```

## 特点

- **极快推理速度** - Groq LPU 提供亚秒级响应
- **支持多种开源模型** - Llama、Mixtral、Gemma 等
- **性价比高** - 适合需要低延迟的场景

## 相关页面

- [[提供商与模型]] - 全部提供商列表
- [[生成文本]] - 文本生成
