---
tags: [ai-sdk, 概览, 入门]
aliases: [AI SDK Introduction, Vercel AI SDK 简介]
---

# AI SDK 概览

> 原文: [AI SDK by Vercel](https://ai-sdk.dev/docs/introduction)

## 什么是 AI SDK

**AI SDK** 是由 Vercel 开发的 TypeScript 工具包，旨在帮助开发者使用 React、Next.js、Vue、Svelte、Node.js 等框架构建 AI 驱动的应用程序和智能代理（Agents）。

将大语言模型（LLM）集成到应用中非常复杂，且高度依赖于特定的模型提供商。AI SDK 标准化了跨[[提供商与模型|支持的提供商]]集成 AI 模型的方式，使开发者能够专注于构建出色的 AI 应用，而不是浪费时间在技术细节上。

## 为什么使用 AI SDK

1. **统一 API** - 一套 API 适用于所有模型提供商，切换模型只需修改一行代码
2. **TypeScript 原生** - 完整的类型安全，包括工具调用和结构化数据
3. **框架无关** - 支持 Next.js、Svelte、Vue/Nuxt、Node.js、Expo 等
4. **流式优先** - 内置流式传输支持，优化用户体验
5. **Agent 支持** - 完整的代理构建系统，包括工具调用、记忆、工作流
6. **Harness 集成** - 通过 `HarnessAgent` 集成 Claude Code、Codex 等已有的代理运行时

## 核心模块

AI SDK 包含三个主要模块：

### AI SDK Core
统一的 API，用于生成文本、结构化对象、工具调用，以及使用 LLM 构建代理。

- [[生成文本]] - 文本生成与流式传输
- [[生成结构化数据]] - 类型安全的结构化数据生成
- [[工具调用]] - 函数/工具调用
- [[嵌入向量]] - 文本嵌入
- [[图像生成]] - AI 图像生成
- [[文字转语音]] / [[语音转文字]] - 语音处理

### AI SDK UI
一组框架无关的 Hooks，用于快速构建聊天和生成式用户界面。

- [[聊天机器人]] - `useChat` Hook
- [[对象生成-UI]] - `useObject` Hook
- [[文本补全]] - `useCompletion` Hook
- [[生成式UI]] - 生成式用户界面

### AI SDK Harnesses
统一的 API，用于通过 `HarnessAgent` 运行已有的代理运行时。

- 支持 Claude Code、Codex、OpenCode、Pi 等
- 代理与模型提供商解耦
- 兼容 AI SDK UI 和代理接口

## 快速示例

```typescript
import { generateText } from "ai";

const { text } = await generateText({
  model: "xai/grok-build-0.1",
  prompt: "What is love?",
});
```

## 支持的框架

| 框架 | 文档 |
|------|------|
| Next.js (App Router) | [[快速开始-Next.js-App-Router]] |
| Next.js (Pages Router) | [[快速开始-Next.js-Pages-Router]] |
| SvelteKit | [[快速开始-Svelte]] |
| Nuxt (Vue.js) | [[快速开始-Nuxt]] |
| Node.js | [[快速开始-Node.js]] |
| Expo (移动端) | [[快速开始-Expo]] |
| TanStack Start | [[快速开始-TanStack-Start]] |

## v7 新特性

AI SDK 7 是最新版本，增加了大量代理相关的生产能力。详见 [[v7新特性]]。

## 安装

```bash
pnpm add ai@latest
```

## 社区

如有问题，欢迎在 [Vercel 社区](https://community.vercel.com/c/ai-sdk/62) 提问。

## 相关页面

- [[提供商与模型]] - 支持的模型提供商
- [[v7新特性]] - v7 版本新功能
- [[框架指南]] - 各框架集成指南
- [[现状与前景]] - AI SDK 发展现状
