---
tags: [ai-sdk, core, skills, 上传]
aliases: [Skill Uploads, 技能上传]
---

# 技能上传

> 原文: [Skill Uploads](https://ai-sdk.dev/docs/ai-sdk-core/skill-uploads)

## 概述

AI SDK 7 引入了 `uploadSkill` API，允许你上传技能文件一次，然后在后续推理调用中使用引用，避免每次请求都发送大型技能文件。

## 使用方式

```typescript
import { uploadSkill } from 'ai';
import { anthropic } from '@ai-sdk/anthropic';
import { readFileSync } from 'fs';

const { providerReference } = await uploadSkill({
  api: anthropic.skills(),
  files: [
    { path: 'my-skill/SKILL.md', content: readFileSync('./SKILL.md') },
  ],
  displayTitle: 'My Skill',
});

// 使用引用
const result = await streamText({
  model: anthropic('claude-sonnet-4-6'),
  tools: {
    code_execution: anthropic.tools.codeExecution_20260120(),
  },
  prompt: 'Use the my-skill skill to complete the task.',
  providerOptions: {
    anthropic: {
      container: {
        skills: [{ type: 'custom', providerReference }],
      },
    },
  },
});
```

## 适用场景

- 编码代理的自定义技能
- Anthropic 容器环境中的技能
- 需要重复使用的大型指令集

## 相关页面

- [[文件上传]] - 文件上传
- [[Harness技能]] - Harness Skills
- [[v7新特性]] - v7 技能上传
