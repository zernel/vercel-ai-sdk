---
tags: [ai-sdk, recipe, slack, chatbot, agents]
aliases: [Slack AI Chatbot, Building a Slack AI Chatbot]
---

# 构建 Slack AI 聊天机器人

> 原文: [Building a Slack AI Chatbot](https://ai-sdk.dev/docs/guides/slackbot)

## 概述

在本指南中，你将学习如何构建一个由 AI SDK 驱动的 Slack 机器人。该机器人能够响应私信和频道中的提及，使用线程的完整上下文。

## Slack 应用设置

在开始构建之前，你需要创建和配置一个 Slack 应用：

1. 前往 [api.slack.com/apps](https://api.slack.com/apps)
2. 点击"Create New App"并选择"From scratch"
3. 为应用命名并选择你的工作区
4. 在"OAuth & Permissions"下，添加以下机器人令牌权限：
   - `app_mentions:read`
   - `chat:write`
   - `im:history`
   - `im:write`
   - `assistant:write`
5. 将应用安装到你的工作区
6. 复制 Bot User OAuth Token 和 Signing Secret
7. 在 App Home -> Show Tabs -> Chat Tab 下，勾选"Allow users to send Slash commands and messages from the chat tab"

## 项目设置

本项目使用以下技术栈：

- [AI SDK by Vercel](https://ai-sdk.dev/docs)
- [Slack Web API](https://api.slack.com/web)
- [Vercel](https://vercel.com)
- [OpenAI](https://openai.com)

## 开始使用

```bash
git clone https://github.com/vercel-labs/ai-sdk-slackbot.git
cd ai-sdk-slackbot
git checkout starter
pnpm install
```

## 事件处理器

API 路由 `api/events.ts` 处理来自 Slack 的传入请求：

```typescript
import type { SlackEvent } from '@slack/web-api';
import {
  assistantThreadMessage,
  handleNewAssistantMessage,
} from '../lib/handle-messages';
import { waitUntil } from '@vercel/functions';
import { handleNewAppMention } from '../lib/handle-app-mention';
import { verifyRequest, getBotId } from '../lib/slack-utils';

export async function POST(request: Request) {
  const rawBody = await request.text();
  const payload = JSON.parse(rawBody);
  const requestType = payload.type as 'url_verification' | 'event_callback';

  if (requestType === 'url_verification') {
    return new Response(payload.challenge, { status: 200 });
  }

  await verifyRequest({ requestType, request, rawBody });

  try {
    const botUserId = await getBotId();
    const event = payload.event as SlackEvent;

    if (event.type === 'app_mention') {
      waitUntil(handleNewAppMention(event, botUserId));
    }

    if (event.type === 'assistant_thread_started') {
      waitUntil(assistantThreadMessage(event));
    }

    if (
      event.type === 'message' &&
      !event.subtype &&
      event.channel_type === 'im' &&
      !event.bot_id &&
      !event.bot_profile &&
      event.bot_id !== botUserId
    ) {
      waitUntil(handleNewAssistantMessage(event, botUserId));
    }

    return new Response('Success!', { status: 200 });
  } catch (error) {
    console.error('Error generating response', error);
    return new Response('Error generating response', { status: 500 });
  }
}
```

### waitUntil 函数

Slack 要求在 3 秒内响应以确认请求正在处理。然而，生成 AI 响应可能需要更长时间。使用 `waitUntil` 函数可以在发送响应后运行 AI 逻辑，而不会阻塞响应本身。

## 实现 AI 逻辑

```typescript filename="lib/generate-response.ts"
import { openai } from '@ai-sdk/openai';
import { generateText, tool } from 'ai';
import type { ModelMessage } from 'ai';
import { z } from 'zod';
import { exa } from './utils';

export const generateResponse = async (
  messages: ModelMessage[],
  updateStatus?: (status: string) => void,
) => {
  const { text } = await generateText({
    model: openai('gpt-4o'),
    system: `You are a Slack bot assistant. Keep your responses concise and to the point.
    - Do not tag users.
    - Current date is: ${new Date().toISOString().split('T')[0]}
    - Always include sources in your final response if you use web search.`,
    messages,
    maxSteps: 10,
    tools: {
      getWeather: tool({
        description: 'Get the current weather at a location',
        parameters: z.object({
          latitude: z.number(),
          longitude: z.number(),
          city: z.string(),
        }),
        execute: async ({ latitude, longitude, city }) => {
          updateStatus?.(`is getting weather for ${city}...`);

          const response = await fetch(
            `https://api.open-meteo.com/v1/forecast?latitude=${latitude}&longitude=${longitude}&current=temperature_2m,weathercode,relativehumidity_2m&timezone=auto`,
          );

          const weatherData = await response.json();
          return {
            temperature: weatherData.current.temperature_2m,
            weatherCode: weatherData.current.weathercode,
            humidity: weatherData.current.relativehumidity_2m,
            city,
          };
        },
      }),
      searchWeb: tool({
        description: 'Use this to search the web for information',
        parameters: z.object({
          query: z.string(),
          specificDomain: z
            .string()
            .nullable()
            .describe(
              'a domain to search if the user specifies e.g. bbc.com',
            ),
        }),
        execute: async ({ query, specificDomain }) => {
          updateStatus?.(`is searching the web for ${query}...`);
          const { results } = await exa.searchAndContents(query, {
            livecrawl: 'always',
            numResults: 3,
            includeDomains: specificDomain ? [specificDomain] : undefined,
          });

          return {
            results: results.map(result => ({
              title: result.title,
              url: result.url,
              snippet: result.text.slice(0, 1000),
            })),
          };
        },
      }),
    },
  });

  return text.replace(/\[(.*?)\]\((.*?)\)/g, '<$2|$1>').replace(/\*\*/g, '*');
};
```

## 部署应用

```bash
pnpm install -g vercel
vercel deploy
```

在 Vercel 项目设置中添加环境变量：

```bash
SLACK_BOT_TOKEN=your_slack_bot_token
SLACK_SIGNING_SECRET=your_slack_signing_secret
OPENAI_API_KEY=your_openai_api_key
EXA_API_KEY=your_exa_api_key
```

在 Slack 的 Event Subscriptions 页面添加你的部署 URL：

```bash
https://your-vercel-url.vercel.app/api/events
```

订阅以下事件：
- `app_mention`
- `assistant_thread_started`
- `message:im`

## 下一步

你已经构建了一个由 AI SDK 驱动的 Slack 聊天机器人！以下是一些扩展方式：

1. 为特定用户添加记忆功能，为 LLM 提供之前交互的上下文
2. 实现更多工具，如数据库查询或知识库搜索
3. 添加对富消息格式的支持
4. 添加分析功能来跟踪使用模式

## 相关页面

- [[RAG聊天机器人]]
- [[多模态聊天机器人]]
- [[Llama-3.1入门]]
