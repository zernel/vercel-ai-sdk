---
tags: [ai-sdk, provider, azure, openai]
aliases: [Azure OpenAI Provider, Azure Provider]
---

# Azure OpenAI

> 原文: [Azure OpenAI Provider](https://ai-sdk.dev/providers/ai-sdk-providers/azure)

## 概述

Azure OpenAI 提供商通过 Microsoft Azure 云平台访问 OpenAI 模型，适合企业级部署。

## 安装

```bash
pnpm add @ai-sdk/azure
```

## 配置

```typescript
import { createAzure } from '@ai-sdk/azure';

const azure = createAzure({
  resourceName: 'my-resource',
  apiKey: process.env.AZURE_API_KEY,
});
```

## 使用示例

```typescript
import { generateText } from 'ai';
import { azure } from '@ai-sdk/azure';

const { text } = await generateText({
  model: azure('gpt-5'),
  prompt: 'Hello from Azure!',
});
```

## 与 OpenAI 提供商的区别

- 通过 Azure 端点访问，更安全可控
- 支持 Azure 特有的安全和合规功能
- 可使用 Azure AD 认证

## 相关页面

- [[OpenAI]] - OpenAI 直连
- [[提供商与模型]] - 全部提供商列表
