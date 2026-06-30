---
tags: [ai-sdk, harnesses, agent]
aliases: [HarnessAgent]
---

# HarnessAgent

> 原文: [HarnessAgent](https://ai-sdk.dev/docs/ai-sdk-harnesses/harness-agent)

## 概述

`HarnessAgent` 是 AI SDK 中运行已有的代理运行时的核心类。它实现了 AI SDK 的 `Agent` 接口，所以它的 `generate` 和 `stream` 返回值完全兼容现有的 AI SDK 集成。

## 使用示例

```typescript
import { HarnessAgent } from 'ai';

const agent = new HarnessAgent({
  harness: claudeCode,
  sandbox: createVercelSandbox({
    runtime: 'node24',
    ports: [4000],
  }),
  instructions: 'You are a careful coding assistant.',
  skills: [
    {
      name: 'review-github-pr',
      description: 'Review a GitHub pull request.',
      content: 'Use the readGitHubPullRequest tool to fetch context...',
    },
  ],
  tools: { readGitHubIssue, readGitHubPullRequest },
});
```

## 配置选项

| 选项 | 类型 | 说明 |
|------|------|------|
| `harness` | Harness | 使用的代理运行时 |
| `sandbox` | SandboxSession | 沙箱执行环境 |
| `instructions` | string | 自定义指令 |
| `skills` | Skill[] | 技能列表 |
| `tools` | Record<string, Tool> | 额外工具 |

## 与 UI 集成

```tsx
// 完全兼容 useChat
const { messages, input, handleSubmit } = useChat({
  agent,
});
```

## 相关页面

- [[Harnesses概览]] - Harness 系统概述
- [[Harness工具]] - 工具系统
- [[Harness技能]] - Skills 系统
