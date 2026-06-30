---
tags: [ai-sdk, ui, error-handling]
aliases: [Error Handling]
---

# 错误处理

> 原文: [Error Handling](https://ai-sdk.dev/docs/ai-sdk-ui/error-handling)

## 概述

AI SDK UI 的每个 hook 都返回一个 [error](https://ai-sdk.dev/docs/reference/ai-sdk-ui/use-chat#error) 对象，可用于在 UI 中渲染错误。你可以使用错误对象来显示错误消息、禁用提交按钮或显示重试按钮。

> **建议**：向用户显示通用错误消息，如"出了点问题"。这是一种避免从服务器泄露信息的良好实践。

## 错误辅助对象

```tsx file="app/page.tsx" highlight="7,17-24,30"
'use client';

import { useChat } from '@ai-sdk/react';

export default function Chat() {
  const { messages, input, handleInputChange, handleSubmit, error, reload } =
    useChat({});

  return (
    <div>
      {messages.map(m => (
        <div key={m.id}>
          {m.role}: {m.content}
        </div>
      ))}

      {error && (
        <>
          <div>An error occurred.</div>
          <button type="button" onClick={() => reload()}>
            Retry
          </button>
        </>
      )}

      <form onSubmit={handleSubmit}>
        <input
          value={input}
          onChange={handleInputChange}
          disabled={error != null}
        />
      </form>
    </div>
  );
}
```

### 替代方案：替换最后一条消息

你也可以编写自定义提交处理器，在存在错误时替换最后一条消息：

```tsx file="app/page.tsx" highlight="15-21,33"
'use client';

import { useChat } from '@ai-sdk/react';

export default function Chat() {
  const {
    handleInputChange,
    handleSubmit,
    error,
    input,
    messages,
    setMessages,
  } = useChat({});

  function customSubmit(event: React.FormEvent<HTMLFormElement>) {
    if (error != null) {
      setMessages(messages.slice(0, -1)); // remove last message
    }

    handleSubmit(event);
  }

  return (
    <div>
      {messages.map(m => (
        <div key={m.id}>
          {m.role}: {m.content}
        </div>
      ))}

      {error && <div>An error occurred.</div>}

      <form onSubmit={customSubmit}>
        <input value={input} onChange={handleInputChange} />
      </form>
    </div>
  );
}
```

## 错误处理回调

可以通过向 [`useChat`](https://ai-sdk.dev/docs/reference/ai-sdk-ui/use-chat)、[`useCompletion`](https://ai-sdk.dev/docs/reference/ai-sdk-ui/use-completion) 或 [`useAssistant`](https://ai-sdk.dev/docs/reference/ai-sdk-ui/use-assistant) hook 传递 [`onError`](https://ai-sdk.dev/docs/reference/ai-sdk-ui/use-chat#on-error) 回调函数来处理错误。回调函数接收一个错误对象作为参数：

```tsx file="app/page.tsx" highlight="8-11"
import { useChat } from '@ai-sdk/react';

export default function Page() {
  const {
    /* ... */
  } = useChat({
    // handle error:
    onError: error => {
      console.error(error);
    },
  });
}
```

## 注入错误进行测试

你可能想创建错误用于测试。可以通过在路由处理器中抛出错误来轻松实现：

```ts file="app/api/chat/route.ts"
export async function POST(req: Request) {
  throw new Error('This is a test error');
}
```

## 常见错误类型

AI SDK 中常见的错误类型包括：

| 错误类 | 说明 |
|--------|------|
| `APICallError` | API 调用失败 |
| `DownloadError` | 下载失败 |
| `EmptyResponseBodyError` | 服务器返回空响应体 |
| `InvalidArgumentError` | 提供了无效参数 |
| `InvalidDataContentError` | 多模态消息部分中的数据内容无效 |
| `InvalidMessageRoleError` | 提供了无效的消息角色 |
| `InvalidPromptError` | 提供的提示无效 |
| `InvalidResponseDataError` | 服务器返回了无效数据内容的响应 |
| `InvalidToolArgumentsError` | 提供了无效的工具参数 |
| `JSONParseError` | JSON 解析失败 |
| `LoadAPIKeyError` | API 密钥未成功加载 |
| `NoObjectGeneratedError` | AI 提供商未能生成符合 schema 的可解析对象 |
| `NoSuchToolError` | 模型尝试调用不可用的工具 |
| `RetryError` | 重试操作失败 |
| `ToolExecutionError` | 工具执行期间失败 |
| `TypeValidationError` | 类型验证失败 |
| `UnsupportedFunctionalityError` | 功能不受支持 |

### 检查错误类型

你可以使用对应的 `isInstance` 方法来检查错误类型：

```typescript
import { APICallError } from 'ai';

if (APICallError.isInstance(error)) {
  // Handle the error
}
```

## 相关页面

- [[聊天机器人]] - 聊天功能（包含错误状态用法）
- [[聊天工具使用]] - 工具调用中的错误处理
- [[对象生成-UI]] - 对象生成中的错误处理
