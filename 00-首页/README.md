---
tags: [ai-sdk, moc, 首页]
aliases: [Vercel AI SDK, AI SDK 目录]
---

# 🚀 Vercel AI SDK v7 大百科

> **AI SDK** 是由 Vercel 开发的 TypeScript AI 应用开发工具包，帮助开发者使用 React、Next.js、Vue、Svelte、Node.js 等框架构建 AI 驱动的应用程序和智能代理。
>
> 官网：https://ai-sdk.dev | GitHub：https://github.com/vercel/ai | Stars：25,000+

---

## 📖 文档导航

### 🏗️ 基础知识
- [[AI-SDK概览]] - AI SDK 是什么、为什么使用
- [[提供商与模型]] - 支持的模型提供商
- [[提示词]] - 提示词工程基础
- [[工具]] - 工具定义与使用
- [[流式传输]] - 流式响应机制
- [[提供商选项]] - 提供商特定配置

### 🚀 入门指南
- [[快速开始-Next.js-App-Router]] - Next.js App Router 快速上手
- [[快速开始-Next.js-Pages-Router]] - Next.js Pages Router
- [[快速开始-Svelte]] - SvelteKit 集成
- [[快速开始-Nuxt]] - Vue.js (Nuxt) 集成
- [[快速开始-Node.js]] - Node.js 后端集成
- [[快速开始-Expo]] - 移动端 Expo 集成
- [[快速开始-TanStack-Start]] - TanStack Start 集成
- [[Coding-Agents]] - 编码代理入门
- [[框架指南]] - Node.js/Express/Hono/Fastify/Nest.js

### 🤖 Agents 代理
- [[Agents概览]] - Agents 系统概述
- [[构建代理]] - 如何构建 AI 代理
- [[工作流模式]] - 代理工作流编排
- [[循环控制]] - 代理循环控制机制
- [[记忆系统]] - 代理记忆管理
- [[子代理]] - 子代理系统
- [[工具审批]] - 工具调用审批机制
- [[WorkflowAgent]] - 工作流代理
- [[终端UI-Agents]] - 终端 UI 界面

### ⚙️ AI SDK Core 核心
- [[生成文本]] - 文本生成 API
- [[生成结构化数据]] - 结构化数据生成
- [[工具调用]] - 工具/函数调用
- [[MCP工具]] - Model Context Protocol 集成
- [[MCP应用]] - MCP Apps
- [[运行时与工具上下文]] - 运行时上下文管理
- [[提示工程]] - 提示工程最佳实践
- [[设置]] - 配置选项
- [[推理]] - 推理能力
- [[嵌入向量]] - 文本嵌入
- [[重排序]] - Reranking
- [[图像生成]] - AI 图像生成
- [[实时通信]] - Realtime API
- [[语音转文字]] - Transcription
- [[文字转语音]] - Speech
- [[视频生成]] - 视频生成
- [[文件上传]] - 文件上传处理
- [[语言模型中间件]] - 中间件系统
- [[提供商与模型管理]] - 提供商管理
- [[错误处理-Core]] - 错误处理
- [[测试]] - 测试策略
- [[遥测]] - 可观测性
- [[生命周期回调]] - 生命周期钩子

### 🎨 AI SDK UI 界面
- [[聊天机器人]] - useChat Hook
- [[聊天消息持久化]] - 消息持久化方案
- [[恢复流]] - 流恢复机制
- [[聊天工具使用]] - 聊天中的工具使用
- [[生成式UI]] - 生成式用户界面
- [[文本补全]] - 自动补全
- [[对象生成-UI]] - useObject Hook
- [[流式自定义数据]] - 自定义数据流
- [[错误处理-UI]] - UI 错误处理
- [[传输层]] - Transport 配置
- [[UIMessage流]] - UIMessage 流读取
- [[消息元数据]] - 消息元数据
- [[流协议]] - 流协议详解

### 🔌 AI SDK Harnesses
- [[Harnesses概览]] - Harness 系统概述
- [[HarnessAgent]] - HarnessAgent 使用
- [[Harness工具]] - Harness 工具系统
- [[Harness技能]] - Skills 系统
- [[Harness适配器]] - 适配器配置
- [[工作流工具]] - 工作流工具函数

### 📚 Recipes 实战
- [[RAG聊天机器人]] - RAG 检索增强聊天机器人
- [[多模态聊天机器人]] - 多模态聊天应用
- [[Slack-AI聊天机器人]] - Slack 机器人集成
- [[自然语言PostgreSQL]] - 自然语言数据库查询

### 🔧 高级主题
- [[AI-SDK-RSC]] - React Server Components 集成

### 🌐 模型提供商
- [[提供商概览]] - 全部支持的提供商
- [[OpenAI]] - OpenAI 集成
- [[Anthropic]] - Anthropic Claude 集成
- [[Google-Generative-AI]] - Google Gemini 集成
- [[Azure-OpenAI]] - Azure OpenAI 集成
- [[Amazon-Bedrock]] - AWS Bedrock 集成
- [[xAI-Grok]] - xAI Grok 集成
- [[Groq]] - Groq 集成
- [[Mistral]] - Mistral AI 集成
- [[DeepSeek]] - DeepSeek 集成
- [[更多提供商]] - 其他提供商列表

### 📋 参考与迁移
- [[错误码参考]] - 完整错误码列表
- [[迁移指南-v6到v7]] - 从 v6 迁移到 v7
- [[常见问题排障]] - 常见问题解决

### 🔬 研究与分析
- [[现状与前景]] - AI SDK 发展现状与前景分析
- [[落地场景]] - 实际落地应用场景
- [[最佳实践]] - 生产环境最佳实践
- [[社区生态]] - 社区项目与生态系统

---

## 📊 快速统计

| 指标 | 数据 |
|------|------|
| GitHub Stars | 25,249+ |
| Forks | 4,689+ |
| 首次发布 | 2023-05-23 |
| 当前版本 | v7 (Latest) |
| 语言 | TypeScript |
| 许可证 | Apache 2.0 |
| 支持提供商 | 20+ |
| 支持框架 | Next.js, Svelte, Vue/Nuxt, Node.js, Expo 等 |

## 🔗 重要链接

- [官方文档](https://ai-sdk.dev/docs)
- [GitHub 仓库](https://github.com/vercel/ai)
- [Vercel 社区](https://community.vercel.com/c/ai-sdk/62)
- [Vercel AI Gateway](https://vercel.com/ai-gateway)
- [模板市场](https://vercel.com/templates?type=ai)
- [npm 包](https://www.npmjs.com/package/ai)
