---
tags: [ai-sdk, provider, aws, bedrock]
aliases: [Amazon Bedrock Provider, AWS Bedrock]
---

# Amazon Bedrock

> 原文: [Amazon Bedrock Provider](https://ai-sdk.dev/providers/ai-sdk-providers/amazon-bedrock)

## 概述

Amazon Bedrock 提供商通过 AWS 访问多种基础模型，包括 Anthropic Claude、Meta Llama、Mistral 等。

## 安装

```bash
pnpm add @ai-sdk/amazon-bedrock
```

## 配置

```typescript
import { createAmazonBedrock } from '@ai-sdk/amazon-bedrock';

const bedrock = createAmazonBedrock({
  region: 'us-east-1',
  // 使用 AWS 凭证
});
```

## 支持的模型

- Anthropic Claude 系列
- Meta Llama 系列
- Mistral 系列
- Amazon Nova
- Cohere Command

## 使用示例

```typescript
import { generateText } from 'ai';
import { bedrock } from '@ai-sdk/amazon-bedrock';

const { text } = await generateText({
  model: bedrock('anthropic.claude-sonnet-4-6'),
  prompt: 'Hello from Bedrock!',
});
```

## 相关页面

- [[提供商与模型]] - 全部提供商列表
- [[Anthropic]] - Anthropic Claude
