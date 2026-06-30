---
tags: [ai-sdk, agents, 概览]
aliases: [Agents Overview, 代理系统]
---

# Agents 概览

> 原文: [Agents Overview](https://ai-sdk.dev/docs/agents/overview)

## 什么是代理 (Agent)

在 AI SDK 中，**代理（Agent）** 是一个能够自主决策并使用工具完成任务的 AI 系统。与简单的文本生成不同，代理可以：

- **多步推理** - 将复杂任务分解为多个步骤
- **工具调用** - 自主决定使用哪些工具
- **循环执行** - 持续工作直到任务完成
- **记忆管理** - 跨步骤保持上下文
- **错误恢复** - 处理失败并尝试替代方案

## 代理 vs 普通 AI 调用

| 特性 | 普通 AI 调用 | 代理 |
|------|------------|------|
| 交互模式 | 单轮请求-响应 | 多轮自主循环 |
| 工具使用 | 需要手动编排 | 自主决定使用 |
| 控制流 | 代码控制 | AI + 代码共同控制 |
| 适用场景 | 简单生成任务 | 复杂多步任务 |

## 核心概念

### ToolLoopAgent

AI SDK v7 的核心代理类：

```typescript
import { ToolLoopAgent } from 'ai';

const agent = new ToolLoopAgent({
  model,
  tools: { weather, search, calculator },
  instructions: 'You are a helpful assistant.',
});
```

### 代理循环

代理的核心是一个循环：
1. 接收输入
2. 思考和推理
3. 决定是否需要使用工具
4. 如果需要，调用工具并获取结果
5. 基于结果继续推理
6. 重复直到任务完成

### 工作流模式

AI SDK 支持多种[[工作流模式|工作流编排模式]]：
- 顺序执行
- 并行执行
- 条件分支
- 循环控制

## v7 新特性

AI SDK 7 在代理方面新增了大量功能：

- [[推理|推理控制]] - 标准化推理配置
- [[运行时与工具上下文|工具和运行时上下文]] - 类型化上下文
- [[工具审批]] - 工具执行审批
- [[WorkflowAgent]] - 持久化代理执行
- [[子代理]] - 子代理系统
- [[记忆系统]] - 代理记忆管理
- [[终端UI-Agents|终端 UI]] - TUI 测试界面

## 快速开始

```typescript
import { ToolLoopAgent, generateText } from 'ai';
import { openai } from '@ai-sdk/openai';

const agent = new ToolLoopAgent({
  model: openai('gpt-5'),
  tools: {
    weather: weatherTool,
    calculator: calculatorTool,
  },
  instructions: 'You are a helpful weather and math assistant.',
});

const result = await agent.generate({
  prompt: 'What is the weather in Tokyo plus 42?',
});
```

## 相关页面

- [[构建代理]] - 如何构建代理
- [[工作流模式]] - 工作流编排
- [[循环控制]] - 循环控制机制
- [[工具审批]] - 工具审批
- [[WorkflowAgent]] - 持久化代理
- [[子代理]] - 子代理系统
- [[记忆系统]] - 记忆管理
- [[v7新特性]] - v7 全部新功能
