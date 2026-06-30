---
tags: [ai-sdk, core, errors, error-handling, debugging]
aliases: [Error Handling, 错误处理]
---

# 错误处理

> 原文: [Error Handling](https://ai-sdk.dev/docs/ai-sdk-core/error-handling)

## 概述

AI SDK Core 提供了全面的错误处理机制，用于处理常规错误和流式传输错误。理解这些错误类型对于构建健壮的 AI 应用程序至关重要。

## 用法

### 处理常规错误

常规错误会被抛出，可以使用 `try/catch` 块处理。

```ts
import { generateText } from 'ai';

try {
  const { text } = await generateText({
    model: yourModel,
    prompt: 'Write a vegetarian lasagna recipe for 4 people.',
  });
} catch (error) {
  // 处理错误
}
```

有关可能抛出的不同类型错误的更多信息，请参阅[错误类型](https://ai-sdk.dev/docs/reference/ai-sdk-errors)。

### 处理流式传输错误（简单流）

当在不支持错误块的流中发生错误时，错误作为常规错误抛出。你可以使用 `try/catch` 块处理这些错误。

```ts
import { generateText } from 'ai';

try {
  const { textStream } = streamText({
    model: yourModel,
    prompt: 'Write a vegetarian lasagna recipe for 4 people.',
  });

  for await (const textPart of textStream) {
    process.stdout.write(textPart);
  }
} catch (error) {
  // 处理错误
}
```

### 处理流式传输错误（支持 `error` 的流）

完整流支持错误部分。你可以像处理其他部分一样处理这些部分。建议还为流式传输之外发生的错误添加 try-catch 块。

```ts
import { generateText } from 'ai';

try {
  const { fullStream } = streamText({
    model: yourModel,
    prompt: 'Write a vegetarian lasagna recipe for 4 people.',
  });

  for await (const part of fullStream) {
    switch (part.type) {
      // ... 处理其他部分类型

      case 'error': {
        const error = part.error;
        // 处理错误
        break;
      }
    }
  }
} catch (error) {
  // 处理错误
}
```

## 常见错误类型

AI SDK 定义了几种常见的错误类型：

### 工具调用相关错误

- `NoSuchToolError`：模型尝试调用未定义的工具
- `InvalidToolArgumentsError`：模型使用无效参数调用工具
- `ToolExecutionError`：工具执行期间发生的错误
- `ToolCallRepairError`：工具调用修复期间发生的错误

### 对象生成相关错误

- `NoObjectGeneratedError`：无法生成有效的结构化对象

### 图像生成相关错误

- `NoImageGeneratedError`：无法生成有效图像

### 转录相关错误

- `NoTranscriptGeneratedError`：无法生成有效的转录

### 音频生成相关错误

- `NoAudioGeneratedError`：无法生成有效的音频

## 错误处理最佳实践

1. **始终使用 try/catch**：对于同步操作和简单流，使用 try/catch 块
2. **检查错误类型**：使用 `isInstance` 方法检查特定错误类型
3. **记录错误信息**：利用错误对象中保留的信息进行日志记录和调试
4. **提供用户友好的消息**：在 UI 面向的代码中提供用户友好的错误消息
5. **实现重试逻辑**：对于暂时性错误，考虑实现重试逻辑
6. **监控错误模式**：跟踪错误频率和模式以识别系统性问题

## 代码示例

```ts
import { generateText, NoSuchToolError, InvalidToolArgumentsError, ToolExecutionError } from 'ai';

try {
  const result = await generateText({
    model: yourModel,
    tools: yourTools,
    prompt: 'What is the weather in San Francisco?',
  });
} catch (error) {
  if (NoSuchToolError.isInstance(error)) {
    console.error('Tool not found:', error.message);
  } else if (InvalidToolArgumentsError.isInstance(error)) {
    console.error('Invalid tool arguments:', error.message);
  } else if (ToolExecutionError.isInstance(error)) {
    console.error('Tool execution failed:', error.message);
  } else {
    console.error('Unknown error:', error);
  }
}
```

## 相关页面

- [[生成文本]]
- [[生成结构化数据]]
- [[工具调用]]
- [[测试]]
- [[遥测]]
