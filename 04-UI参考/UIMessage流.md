---
tags: [ai-sdk, ui, UIMessage, 流]
aliases: [UIMessage Streams, UIMessage 流]
---

# UIMessage 流

> 原文: [Reading UIMessage Streams](https://ai-sdk.dev/docs/ai-sdk-ui/reading-ui-message-streams)

## 概述

UIMessage 流是 AI SDK UI 用于在客户端和服务端之间传输消息的标准格式。

## UIMessage 结构

```typescript
interface UIMessage {
  id: string;
  role: 'user' | 'assistant' | 'system';
  content: string;
  parts: UIMessagePart[];
  annotations?: Record<string, unknown>[];
}
```

## 消息部分类型

| 部分类型 | 说明 |
|---------|------|
| `text` | 文本内容 |
| `tool-invocation` | 工具调用 |
| `source` | 来源引用 |
| `reasoning` | 推理过程 |

## 读取 UIMessage 流

```typescript
const stream = result.toUIMessageStream();

for await (const message of stream) {
  console.log(message.role, message.content);
}
```

## 相关页面

- [[聊天机器人]] - useChat Hook
- [[消息元数据]] - 消息元数据
- [[流协议]] - 流协议
