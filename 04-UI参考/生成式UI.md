---
tags: [ai-sdk, ui, generative-ui, react]
aliases: [Generative User Interfaces]
---

# 生成式用户界面

> 原文: [Generative User Interfaces](https://ai-sdk.dev/docs/ai-sdk-ui/generative-user-interfaces)

## 概述

生成式用户界面（Generative UI）是允许大语言模型（LLM）超越文本、"生成 UI"的过程。这为用户创造了更具吸引力和 AI 原生的体验。

生成式 UI 的核心是[工具](https://ai-sdk.dev/docs/ai-sdk-core/tools-and-tool-calling)，它们是你提供给模型执行特定任务的函数（如获取某地天气）。模型可以根据对话上下文决定何时以及如何使用这些工具。

生成式 UI 是将工具调用的结果连接到 React 组件的过程。工作原理如下：

1. 你向模型提供提示或对话历史，以及一组工具。
2. 根据上下文，模型可能决定调用某个工具。
3. 如果工具被调用，它将执行并返回数据。
4. 该数据可以传递给 React 组件进行渲染。

## 构建生成式 UI 聊天界面

### 基础聊天实现

使用 `useChat` hook 开始基础聊天实现：

```tsx filename="app/page.tsx"
'use client';

import { useChat } from '@ai-sdk/react';

export default function Page() {
  const { messages, input, handleInputChange, handleSubmit } = useChat();

  return (
    <div>
      {messages.map(message => (
        <div key={message.id}>
          <div>{message.role === 'user' ? 'User: ' : 'AI: '}</div>
          <div>{message.content}</div>
        </div>
      ))}

      <form onSubmit={handleSubmit}>
        <input
          value={input}
          onChange={handleInputChange}
          placeholder="Type a message..."
        />
        <button type="submit">Send</button>
      </form>
    </div>
  );
}
```

设置 API 路由来处理聊天请求和模型响应：

```ts filename="app/api/chat/route.ts"
import { openai } from '@ai-sdk/openai';
import { streamText } from 'ai';

export async function POST(request: Request) {
  const { messages } = await request.json();

  const result = streamText({
    model: openai('gpt-4o'),
    system: 'You are a friendly assistant!',
    messages,
    maxSteps: 5,
  });

  return result.toDataStreamResponse();
}
```

### 创建工具

在增强聊天界面之前，需要创建工具和对应的 React 组件。创建 `ai/tools.ts` 文件：

```ts filename="ai/tools.ts"
import { tool as createTool } from 'ai';
import { z } from 'zod';

export const weatherTool = createTool({
  description: 'Display the weather for a location',
  parameters: z.object({
    location: z.string().describe('The location to get the weather for'),
  }),
  execute: async function ({ location }) {
    await new Promise(resolve => setTimeout(resolve, 2000));
    return { weather: 'Sunny', temperature: 75, location };
  },
});

export const tools = {
  displayWeather: weatherTool,
};
```

### 更新 API 路由

将工具添加到 `streamText` 调用中：

```ts filename="app/api/chat/route.ts" highlight="3,13"
import { openai } from '@ai-sdk/openai';
import { streamText } from 'ai';
import { tools } from '@/ai/tools';

export async function POST(request: Request) {
  const { messages } = await request.json();

  const result = streamText({
    model: openai('gpt-4o'),
    system: 'You are a friendly assistant!',
    messages,
    maxSteps: 5,
    tools,
  });

  return result.toDataStreamResponse();
}
```

### 创建 UI 组件

创建 `components/weather.tsx` 文件来显示天气信息：

```tsx filename="components/weather.tsx"
type WeatherProps = {
  temperature: number;
  weather: string;
  location: string;
};

export const Weather = ({ temperature, weather, location }: WeatherProps) => {
  return (
    <div>
      <h2>Current Weather for {location}</h2>
      <p>Condition: {weather}</p>
      <p>Temperature: {temperature}°C</p>
    </div>
  );
};
```

### 渲染天气组件

更新 `page.tsx` 文件，当模型调用天气工具时渲染 Weather 组件。可以使用消息对象的 `toolInvocations` 属性来检查模型是否调用了工具：

```tsx filename="app/page.tsx" highlight="4,16-39"
'use client';

import { useChat } from '@ai-sdk/react';
import { Weather } from '@/components/weather';

export default function Page() {
  const { messages, input, handleInputChange, handleSubmit } = useChat();

  return (
    <div>
      {messages.map(message => (
        <div key={message.id}>
          <div>{message.role === 'user' ? 'User: ' : 'AI: '}</div>
          <div>{message.content}</div>

          <div>
            {message.toolInvocations?.map(toolInvocation => {
              const { toolName, toolCallId, state } = toolInvocation;

              if (state === 'result') {
                if (toolName === 'displayWeather') {
                  const { result } = toolInvocation;
                  return (
                    <div key={toolCallId}>
                      <Weather {...result} />
                    </div>
                  );
                }
              } else {
                return (
                  <div key={toolCallId}>
                    {toolName === 'displayWeather' ? (
                      <div>Loading weather...</div>
                    ) : null}
                  </div>
                );
              }
            })}
          </div>
        </div>
      ))}

      <form onSubmit={handleSubmit}>
        <input
          value={input}
          onChange={handleInputChange}
          placeholder="Type a message..."
        />
        <button type="submit">Send</button>
      </form>
    </div>
  );
}
```

此方法允许你根据模型的响应动态渲染 UI 组件，创建更具交互性和上下文感知的聊天体验。

## 扩展生成式 UI 应用

你可以通过添加更多工具和组件来增强聊天应用，创建更丰富、更多样化的用户体验。

### 添加更多工具

在 `ai/tools.ts` 中定义新工具，然后创建对应的 React 组件并在 `page.tsx` 中渲染即可。按照此模式，你可以持续添加更多工具和组件，扩展生成式 UI 应用的能力。

## 相关页面

- [[聊天机器人]] - 基础聊天功能
- [[聊天工具使用]] - 工具调用详细用法
- [[对象生成-UI]] - 结构化对象生成
