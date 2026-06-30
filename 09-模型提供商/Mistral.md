---
tags: [ai-sdk, provider, mistral]
aliases: [Mistral Provider, Mistral AI]
---

# Mistral AI

> 原文: [Mistral AI Provider](https://ai-sdk.dev/providers/ai-sdk-providers/mistral)

## 概述

Mistral AI 提供商支持 Mistral 的系列模型，包括最新的 Medium 3 系列。

## 安装

```bash
pnpm add @ai-sdk/mistral
```

## 配置

```typescript
import { createMistral } from '@ai-sdk/mistral';

const mistral = createMistral({
  apiKey: process.env.MISTRAL_API_KEY,
});
```

## 支持的模型

- `mistral-large-latest` - 大型模型
- `mistral-medium-latest` / `mistral-medium-3`
- `mistral-small-latest` - 小型模型
- `pixtral-large-latest` - 多模态模型

## 使用示例

```typescript
import { generateText } from 'ai';
import { mistral } from '@ai-sdk/mistral';

const { text } = await generateText({
  model: mistral('mistral-large-latest'),
  prompt: 'Hello from Mistral!',
});
```

## 相关页面

- [[提供商与模型]] - 全部提供商列表
- [[生成文本]] - 文本生成
