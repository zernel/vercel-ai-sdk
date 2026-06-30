---
tags: [ai-sdk, getting-started, computer-use, tools, anthropic, claude]
aliases: [Get started with Computer Use, Computer Use Guide]
---

# Computer Use 入门

> 原文: [Get started with Computer Use](https://ai-sdk.dev/docs/guides/computer-use)

## 概述

随着 [Claude 3.5 Sonnet 中 Computer Use 的发布](https://www.anthropic.com/news/3-5-models-and-computer-use)，你现在可以指导 AI 模型像人类一样与计算机交互 -- 移动光标、点击按钮和输入文本。此功能可以自动化复杂任务，同时利用 Claude 的高级推理能力。

AI SDK 是一个强大的 TypeScript 工具包，用于使用 Anthropic 的 Claude 等大语言模型构建 AI 应用，支持 React、Next.js、Vue、Svelte、Node.js 等流行框架。

> **注意：** Computer Use 目前处于测试阶段，存在一些[限制](https://docs.anthropic.com/en/docs/build-with-claude/computer-use#understand-computer-use-limitations)。该功能可能有时会出错。Anthropic 建议从低风险任务开始并实施适当的安全措施。

## Computer Use 是什么

Computer Use 允许模型通过基本操作与计算机界面交互：

- 移动光标
- 点击按钮
- 输入文本
- 截取屏幕截图
- 读取屏幕内容

## 工作原理

1. **从提示词和工具开始** -- 添加 Anthropic 定义的 Computer Use 工具并提供任务
2. **选择正确的工具** -- 模型评估哪些计算机工具可以帮助完成任务
3. **执行操作并返回结果** -- AI SDK 处理 Claude 的请求
4. **通过迭代完成任务** -- Claude 分析每个结果以确定是否需要更多操作

### 可用工具

1. **计算机工具**：启用基本计算机控制，如鼠标移动、点击和键盘输入
2. **文本编辑器工具**：提供查看和编辑文本文件的功能
3. **Bash 工具**：允许执行 bash 命令

## 使用 AI SDK 入门

安装 AI SDK 和 Anthropic 提供商：

```bash
pnpm add ai @ai-sdk/anthropic
```

### 设置计算机工具

```ts
import { anthropic } from '@ai-sdk/anthropic';
import { getScreenshot, executeComputerAction } from '@/utils/computer-use';

const computerTool = anthropic.tools.computer_20241022({
  displayWidthPx: 1920,
  displayHeightPx: 1080,
  execute: async ({ action, coordinate, text }) => {
    switch (action) {
      case 'screenshot': {
        return {
          type: 'image',
          data: getScreenshot(),
        };
      }
      default: {
        return executeComputerAction(action, coordinate, text);
      }
    }
  },
  experimental_toToolResultContent(result) {
    return typeof result === 'string'
      ? [{ type: 'text', text: result }]
      : [{ type: 'image', data: result.data, mediaType: 'image/png' }];
  },
});
```

### 与文本生成一起使用

一次性文本生成：

```ts
import { generateText } from 'ai';

const result = await generateText({
  model: anthropic('claude-3-5-sonnet-20241022'),
  prompt: 'Move the cursor to the center of the screen and take a screenshot',
  tools: { computer: computerTool },
});

console.log(result.text);
```

流式响应：

```ts
import { streamText } from 'ai';

const result = streamText({
  model: anthropic('claude-3-5-sonnet-20241022'),
  prompt: 'Open the browser and navigate to vercel.com',
  tools: { computer: computerTool },
});

for await (const chunk of result.textStream) {
  console.log(chunk);
}
```

### 配置多步骤（代理式）生成

```ts
const stream = streamText({
  model: anthropic('claude-3-5-sonnet-20241022'),
  prompt: 'Open the browser and navigate to vercel.com',
  tools: { computer: computerTool },
  maxSteps: 10,
});
```

### 组合多个工具

```ts
const computerTool = anthropic.tools.computer_20241022({
  // ...
});

const bashTool = anthropic.tools.bash_20241022({
  execute: async ({ command, restart }) => execSync(command).toString()
});

const textEditorTool = anthropic.tools.textEditor_20241022({
  execute: async ({
    command,
    path,
    file_text,
    insert_line,
    new_str,
    old_str,
    view_range
  }) => {
    switch(command) {
      return executeTextEditorFunction({
        command,
        path,
        fileText: file_text,
        insertLine: insert_line,
        newStr: new_str,
        oldStr: old_str,
        viewRange: view_range
      });
    }
  }
});

const response = await generateText({
  model: anthropic("claude-3-5-sonnet-20241022"),
  prompt: "Create a new file called example.txt, write 'Hello World' to it, and run 'cat example.txt' in the terminal",
  tools: {
    computer: computerTool,
    bash: bashTool,
    str_replace_editor: textEditorTool,
  },
});
```

## Computer Use 最佳实践

1. 指定简单、定义明确的任务，每个步骤都有明确的指示
2. 提示 Claude 通过截图验证结果
3. 当 UI 元素难以操作时使用键盘快捷键
4. 为可重复任务包含示例截图
5. 在系统提示中为已知任务提供明确的提示

## 安全措施

1. 使用具有最小权限的专用虚拟机或容器
2. 避免让模型访问敏感数据
3. 将互联网访问限制为域名白名单
4. 要求人类确认可能导致有意义的现实世界后果的决定

## 相关页面

- [[Claude-4入门]]
- [[Claude-3.7-Sonnet入门]]
- [[多模态聊天机器人]]
