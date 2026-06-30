---
tags: [ai-sdk, provider, openai]
aliases: [OpenAI Provider, OpenAI 提供商]
---

# OpenAI

> 原文: [OpenAI Provider](https://ai-sdk.dev/providers/ai-sdk-providers/openai)

## 概述

OpenAI 提供商支持 OpenAI 的所有模型，包括 GPT-5 系列、o 系列推理模型、DALL-E 图像生成等。

## 安装

```bash
pnpm add @ai-sdk/openai
```

## 配置

```typescript
import { createOpenAI } from '@ai-sdk/openai';

const openai = createOpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});
```

或使用环境变量 `OPENAI_API_KEY` 自动配置。

## 支持的模型

### GPT-5 系列
- `gpt-5.5` - 最新旗舰模型
- `gpt-5.4-pro` / `gpt-5.4` / `gpt-5.4-mini` / `gpt-5.4-nano`
- `gpt-5.2-pro` / `gpt-5.2`
- `gpt-5` / `gpt-5-mini` / `gpt-5-nano`

### Codex 系列
- `gpt-5.1-codex` / `gpt-5.1-codex-mini`
- `gpt-5-codex`

### o 系列（推理模型）
- `o1` / `o1-mini` / `o1-pro`
- `o3` / `o3-mini`

### 图像模型
- DALL-E 3 / DALL-E 2

## 能力

- ✅ 图像输入
- ✅ 图像生成 (DALL-E)
- ✅ 对象生成
- ✅ 工具使用
- ✅ 工具流式

## 使用示例

### 基本文本生成

```typescript
import { generateText } from 'ai';
import { openai } from '@ai-sdk/openai';

const { text } = await generateText({
  model: openai('gpt-5'),
  prompt: 'Explain quantum computing in simple terms.',
});
```

### Responses API

OpenAI 提供了 Responses API，具有更强的功能：

```typescript
import { generateText } from 'ai';
import { openai } from '@ai-sdk/openai';

const { text } = await generateText({
  model: openai.responses('gpt-5.5'),
  prompt: 'Hello!',
});
```

### 图像生成

```typescript
import { generateImage } from 'ai';
import { openai } from '@ai-sdk/openai';

const { image } = await generateImage({
  model: openai.image('dall-e-3'),
  prompt: 'A beautiful sunset over mountains',
});
```

## OpenAI 兼容提供商

任何支持 OpenAI API 规范的服务都可以通过兼容提供商使用：

```typescript
import { createOpenAICompatible } from '@ai-sdk/openai-compatible';

const provider = createOpenAICompatible({
  name: 'my-provider',
  baseURL: 'https://api.example.com/v1',
  apiKey: process.env.API_KEY,
});
```

## 相关页面

- [[提供商与模型]] - 全部提供商列表
- [[Azure-OpenAI]] - Azure OpenAI 集成
- [[生成文本]] - 文本生成
- [[图像生成]] - 图像生成
