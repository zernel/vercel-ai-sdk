---
tags: [ai-sdk, recipe, postgres, sql, natural-language, agents]
aliases: [Natural Language Postgres Guide, Natural Language Postgres]
---

# 自然语言 PostgreSQL 指南

> 原文: [Natural Language Postgres Guide](https://ai-sdk.dev/docs/guides/natural-language-postgres)

## 概述

在本指南中，你将学习如何构建一个使用 AI 通过自然语言与 PostgreSQL 数据库交互的应用。

该应用将：
- 从自然语言输入生成 SQL 查询
- 用简单的英语解释查询组件
- 创建图表来可视化查询结果

你可以在 [natural-language-postgres.vercel.app](https://natural-language-postgres.vercel.app) 找到本项目的完成版本。

## 项目设置

本项目使用以下技术栈：

- [Next.js](https://nextjs.org) (App Router)
- [AI SDK](https://ai-sdk.dev/docs)
- [OpenAI](https://openai.com)
- [Zod](https://zod.dev)
- [Postgres](https://www.postgresql.org/) 和 [Vercel Postgres](https://vercel.com/postgres)
- [shadcn-ui](https://ui.shadcn.com) 和 [TailwindCSS](https://tailwindcss.com)
- [Recharts](https://recharts.org) 用于数据可视化

### 克隆仓库

```bash
git clone https://github.com/vercel-labs/natural-language-postgres
cd natural-language-postgres
git checkout starter
```

### 项目设置和数据

```bash
pnpm install
cp .env.example .env
```

在 `.env` 中添加环境变量：

```bash filename=".env"
OPENAI_API_KEY="your_api_key_here"
POSTGRES_URL="..."
POSTGRES_PRISMA_URL="..."
POSTGRES_URL_NO_SSL="..."
POSTGRES_URL_NON_POOLING="..."
POSTGRES_USER="..."
POSTGRES_HOST="..."
POSTGRES_PASSWORD="..."
POSTGRES_DATABASE="..."
```

### 关于数据集

独角兽列表数据集包含以下关于独角兽初创公司的信息：

- 公司名称
- 估值
- 加入日期（独角兽状态）
- 国家
- 城市
- 行业
- 精选投资者

```bash
pnpm run seed
pnpm run dev
```

## 构建应用

本应用有三个主要功能：

1. 从自然语言生成 SQL 查询
2. 从查询结果创建图表
3. 用简单的英语解释 SQL 查询

## 生成 SQL 查询

### 提供上下文

为了让模型生成准确的 SQL 查询，它需要关于数据库模式、表和关系的上下文。你需要编写一个包含以下信息的提示词：

```txt
You are a SQL (postgres) and data visualization expert. Your job is to help the user write a SQL query to retrieve the data they need. The table schema is as follows:

unicorns (
  id SERIAL PRIMARY KEY,
  company VARCHAR(255) NOT NULL UNIQUE,
  valuation DECIMAL(10, 2) NOT NULL,
  date_joined DATE,
  country VARCHAR(255) NOT NULL,
  city VARCHAR(255) NOT NULL,
  industry VARCHAR(255) NOT NULL,
  select_investors TEXT NOT NULL
);

Only retrieval queries are allowed.

For things like industry, company names and other string fields, use the ILIKE operator and convert both the search term and the field to lowercase using LOWER() function.

EVERY QUERY SHOULD RETURN QUANTITATIVE DATA THAT CAN BE PLOTTED ON A CHART!
```

### 创建 Server Action

```ts filename="app/actions.ts"
import { generateObject } from 'ai';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';

export const generateQuery = async (input: string) => {
  'use server';
  try {
    const result = await generateObject({
      model: openai('gpt-4o'),
      system: `You are a SQL (postgres) ...`,
      prompt: `Generate the query necessary to retrieve the data the user wants: ${input}`,
      schema: z.object({
        query: z.string(),
      }),
    });
    return result.object.query;
  } catch (e) {
    console.error(e);
    throw new Error('Failed to generate query');
  }
};
```

## 解释 SQL 查询

```ts filename="app/actions.ts"
import { explanationSchema } from '@/lib/types';

export const explainQuery = async (input: string, sqlQuery: string) => {
  'use server';
  try {
    const result = await generateObject({
      model: openai('gpt-4o'),
      system: `You are a SQL (postgres) expert. ...`,
      prompt: `Explain the SQL query you generated to retrieve the data the user wanted.
      Assume the user is not an expert in SQL. Break down the query into steps. Be concise.

      User Query:
      ${input}

      Generated SQL Query:
      ${sqlQuery}`,
      schema: explanationSchema,
      output: 'array',
    });
    return result.object;
  } catch (e) {
    console.error(e);
    throw new Error('Failed to generate query');
  }
};
```

## 可视化查询结果

### 生成图表配置

```ts filename="lib/types.ts"
import { z } from 'zod';

export const configSchema = z
  .object({
    description: z
      .string()
      .describe('Describe the chart. What is it showing?'),
    takeaway: z.string().describe('What is the main takeaway from the chart?'),
    type: z.enum(['bar', 'line', 'area', 'pie']).describe('Type of chart'),
    title: z.string(),
    xKey: z.string().describe('Key for x-axis or category'),
    yKeys: z
      .array(z.string())
      .describe('Key(s) for y-axis values'),
    multipleLines: z.boolean().optional(),
    measurementColumn: z.string().optional(),
    lineCategories: z.array(z.string()).optional(),
    colors: z.record(z.string(), z.string()).optional(),
    legend: z.boolean().describe('Whether to show legend'),
  })
  .describe('Chart configuration object');

export type Config = z.infer<typeof configSchema>;
```

### 创建 Server Action

```ts filename="app/actions.ts"
export const generateChartConfig = async (
  results: Result[],
  userQuery: string,
) => {
  'use server';

  try {
    const { object: config } = await generateObject({
      model: openai('gpt-4o'),
      system: 'You are a data visualization expert.',
      prompt: `Given the following data from a SQL query result, generate the chart config that best visualises the data and answers the users query.

      User Query:
      ${userQuery}

      Data:
      ${JSON.stringify(results, null, 2)}`,
      schema: configSchema,
    });

    const colors: Record<string, string> = {};
    config.yKeys.forEach((key, index) => {
      colors[key] = `hsl(var(--chart-${index + 1}))`;
    });

    const updatedConfig = { ...config, colors };
    return { config: updatedConfig };
  } catch (e) {
    console.error(e);
    throw new Error('Failed to generate chart suggestion');
  }
};
```

## 下一步

你已经构建了一个 AI 驱动的 SQL 分析工具，可以将自然语言转换为 SQL 查询、可视化查询结果，并用简单的英语解释 SQL 查询。

你可以扩展该应用以使用自己的数据源，或添加更高级的功能，如自定义图表配置模式以支持更多图表类型和选项。

## 相关页面

- [[RAG聊天机器人]]
- [[OpenAI-Responses-API入门]]
- [[Claude-4入门]]
