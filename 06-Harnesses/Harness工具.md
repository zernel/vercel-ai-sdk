---
tags: [ai-sdk, harnesses, tools]
aliases: [Harness Tools]
---

# Harness 工具

> 原文: [Tools](https://ai-sdk.dev/docs/ai-sdk-harnesses/tools)

## 概述

Harness 工具系统允许你为 HarnessAgent 提供额外的工具，扩展代理运行时的能力。

## 定义工具

```typescript
const tools = {
  readGitHubIssue: tool({
    description: 'Read a GitHub issue',
    parameters: z.object({
      owner: z.string(),
      repo: z.string(),
      issueNumber: z.number(),
    }),
    execute: async ({ owner, repo, issueNumber }) => {
      // 获取 GitHub issue 内容
    },
  }),
};
```

## 相关页面

- [[Harnesses概览]] - Harness 系统概述
- [[工具]] - AI SDK 工具基础
- [[工具调用]] - Core 工具调用
