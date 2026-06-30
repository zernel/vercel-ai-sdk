---
tags: [ai-sdk, harnesses, skills]
aliases: [Harness Skills, Skills 系统]
---

# Harness 技能

> 原文: [Skills](https://ai-sdk.dev/docs/ai-sdk-harnesses/skills)

## 概述

Skills（技能）是为 HarnessAgent 提供的可复用指令集。每个技能包含名称、描述和具体内容，指导代理在特定场景下如何行动。

## 定义技能

```typescript
const agent = new HarnessAgent({
  harness: claudeCode,
  skills: [
    {
      name: 'review-github-pr',
      description: 'Review a GitHub pull request. Use when asked to review a pull request.',
      content:
        'Use the readGitHubPullRequest tool to fetch the context about the relevant pull request. ' +
        'If the PR refers to an issue, fetch the relevant issue context as well.',
    },
    {
      name: 'write-tests',
      description: 'Write comprehensive tests for a given module.',
      content: 'Read the source file, identify all public APIs, and write tests for each.',
    },
  ],
});
```

## 技能上传 (v7)

对于大型技能文件，可以使用提供商技能上传避免每次请求都发送：

```typescript
const { providerReference } = await uploadSkill({
  api: anthropic.skills(),
  files: [
    { path: 'my-skill/SKILL.md', content: readFileSync('./SKILL.md') },
  ],
  displayTitle: 'My Skill',
});
```

详见 [[Skill上传]]。

## 相关页面

- [[Harnesses概览]] - Harness 系统概述
- [[HarnessAgent]] - HarnessAgent 使用
- [[Skill上传]] - 技能上传
