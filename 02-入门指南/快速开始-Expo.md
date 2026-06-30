---
tags: [ai-sdk, 入门, expo, 移动端]
aliases: [Expo Quickstart, React Native 入门]
---

# 快速开始 - Expo

> 原文: [Expo](https://ai-sdk.dev/docs/getting-started/expo)

## 概述

AI SDK 支持通过 Expo 在 React Native 移动应用中使用 AI 功能。

## 安装

```bash
pnpm add ai @ai-sdk/openai
```

## 使用方式

移动端使用与 Web 端相同的 API，但需要注意：
- 流式传输需要通过 API Route 中转
- 文件上传需要使用 Expo 的文件系统 API

## 相关页面

- [[AI-SDK概览]] - AI SDK 总体介绍
- [[聊天机器人]] - useChat 详情
