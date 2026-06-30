---
tags: [ai-sdk, provider, anthropic, claude]
aliases: [Anthropic Provider, Claude Provider]
---

# Anthropic

> 原文: [Anthropic Provider](https://ai-sdk.dev/providers/ai-sdk-providers/anthropic)

## 概述

Anthropic 提供商支持 Claude 系列模型，包括最新的 Claude 4 系列。

## 安装

```bash
pnpm add @ai-sdk/anthropic
```

## 配置

```typescript
import { createAnthropic } from '@ai-sdk/anthropic';

const anthropic = createAnthropic({
  apiKey: process.env.ANTHROPIC_API_KEY,
});
```

## 支持的模型

### Claude 4 系列（最新）
- `claude-fable-5` - 最新旗舰
- `claude-opus-4-8` / `claude-opus-4-7` / `claude-opus-4-6`
- `claude-opus-4-5` / `claude-opus-4-1` / `claude-opus-4-0`
- `claude-sonnet-4-6` / `claude-sonnet-4-0`

### Claude 3 系列
- `claude-3-5-sonnet` / `claude-3-5-haiku`
- `claude-3-opus` / `claude-3-sonnet` / `claude-3-haiku`

## 能力

- ✅ 图像输入
- ✅ 对象生成
- ✅ 工具使用
- ✅ 工具流式
- ✅ 推理（扩展思考）
- ✅ 计算机使用（Computer Use）

## 使用示例

### 基本文本生成

```typescript
import { generateText } from 'ai';
import { anthropic } from '@ai-sdk/anthropic';

const { text } = await generateText({
  model: anthropic('claude-sonnet-4-6'),
  prompt: 'Explain the theory of relativity.',
});
```

### 扩展思考（Extended Thinking）

```typescript
import { generateText } from 'ai';
import { anthropic } from '@ai-sdk/anthropic';

const { text } = await generateText({
  model: anthropic('claude-opus-4-8'),
  prompt: 'Solve this complex math problem...',
  reasoning: 'high',
});
```

### Computer Use

```typescript
import { generateText } from 'ai';
import { anthropic } from '@ai-sdk/anthropic';

const { text } = await generateText({
  model: anthropic('claude-sonnet-4-6'),
  prompt: 'Click the login button',
  tools: {
    computer: anthropic.tools.computer_20250124(),
  },
});
```

### 文件上传

```typescript
const { providerReference } = await uploadFile({
  api: anthropic.files(),
  data: readFileSync('./document.pdf'),
  filename: 'document.pdf',
});
```

### 技能上传 (v7)

```typescript
const { providerReference } = await uploadSkill({
  api: anthropic.skills(),
  files: [
    { path: 'my-skill/SKILL.md', content: readFileSync('./SKILL.md') },
  ],
  displayTitle: 'My Skill',
});
```

## 相关页面

- [[提供商与模型]] - 全部提供商列表
- [[Claude-4入门]] - Claude 4 快速入门
- [[Computer-Use入门]] - Computer Use 入门
- [[生成文本]] - 文本生成
