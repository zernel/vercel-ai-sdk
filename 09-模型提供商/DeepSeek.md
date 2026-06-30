---
tags: [ai-sdk, provider, deepseek]
aliases: [DeepSeek Provider]
---

# DeepSeek

> 原文: [DeepSeek Provider](https://ai-sdk.dev/providers/ai-sdk-providers/deepseek)

## 概述

DeepSeek 提供商支持 DeepSeek 的模型，以高性价比和强大的推理能力著称。

## 安装

```bash
pnpm add @ai-sdk/deepseek
```

## 配置

```typescript
import { createDeepSeek } from '@ai-sdk/deepseek';

const deepseek = createDeepSeek({
  apiKey: process.env.DEEPSEEK_API_KEY,
});
```

## 支持的模型

- `deepseek-chat` - 通用对话模型
- `deepseek-reasoner` - 推理专用模型（DeepSeek-R1）

## 能力

- ✅ 对象生成
- ✅ 工具使用
- ✅ 工具流式
- ❌ 图像输入（暂不支持）

## 使用示例

```typescript
import { generateText } from 'ai';
import { deepseek } from '@ai-sdk/deepseek';

const { text } = await generateText({
  model: deepseek('deepseek-reasoner'),
  prompt: 'Solve this math problem step by step.',
});
```

## 特点

- **高性价比** - 相比同等能力模型价格更低
- **强大的推理能力** - DeepSeek-R1 在数学和编程任务上表现出色
- **开源友好** - 模型权重开放

## 相关页面

- [[提供商与模型]] - 全部提供商列表
- [[DeepSeek-R1入门]] - DeepSeek R1 快速入门
- [[生成文本]] - 文本生成
