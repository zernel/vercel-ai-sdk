---
tags: [ai-sdk, provider, xai, grok]
aliases: [xAI Provider, Grok Provider]
---

# xAI Grok

> 原文: [xAI Grok Provider](https://ai-sdk.dev/providers/ai-sdk-providers/xai)

## 概述

xAI 提供商支持 Grok 系列模型，由 Elon Musk 的 xAI 公司开发。

## 安装

```bash
pnpm add @ai-sdk/xai
```

## 配置

```typescript
import { createXai } from '@ai-sdk/xai';

const xai = createXai({
  apiKey: process.env.XAI_API_KEY,
});
```

## 支持的模型

- `grok-4` - 最新旗舰模型
- `grok-3` / `grok-3-mini`
- `grok-2` / `grok-2-mini`

## 能力

- ✅ 图像输入
- ✅ 图像生成
- ✅ 对象生成
- ✅ 工具使用
- ✅ 工具流式

## 使用示例

```typescript
import { generateText } from 'ai';
import { xai } from '@ai-sdk/xai';

const { text } = await generateText({
  model: xai('grok-4'),
  prompt: 'What is the meaning of life?',
});
```

## 相关页面

- [[提供商与模型]] - 全部提供商列表
- [[生成文本]] - 文本生成
