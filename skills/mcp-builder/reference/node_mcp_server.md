# Руководство по реализации сервера MCP на Node/TypeScript

> **Это руководство покрывает v1 TypeScript SDK (`@modelcontextprotocol/sdk`).** Используйте его только для проектов, которые уже зависят от v1. Для новых серверов используйте [руководство v2](./node_mcp_server_v2.md).

## Обзор

Этот документ даёт лучшие практики и примеры, специфичные для Node/TypeScript, по реализации серверов MCP с MCP TypeScript SDK. Он покрывает структуру проекта, настройку сервера, паттерны регистрации инструментов, проверку входных данных с Zod, обработку ошибок и полные рабочие примеры.

---

## Краткая справка

### Ключевые импорты
```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StreamableHTTPServerTransport } from "@modelcontextprotocol/sdk/server/streamableHttp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import express from "express";
import { z } from "zod";
```

### Инициализация сервера
```typescript
const server = new McpServer({
  name: "service-mcp-server",
  version: "1.0.0"
});
```

### Паттерн регистрации инструмента
```typescript
server.registerTool(
  "tool_name",
  {
    title: "Tool Display Name",
    description: "What the tool does",
    inputSchema: { param: z.string() },
    outputSchema: { result: z.string() }
  },
  async ({ param }) => {
    const output = { result: `Processed: ${param}` };
    return {
      content: [{ type: "text", text: JSON.stringify(output) }],
      structuredContent: output // Modern pattern for structured data
    };
  }
);
```

---

## MCP TypeScript SDK

Официальный MCP TypeScript SDK предоставляет:
- Класс `McpServer` для инициализации сервера
- Метод `registerTool` для регистрации инструментов
- Интеграцию схем Zod для runtime-проверки входных данных
- Типобезопасные реализации обработчиков инструментов

**ВАЖНО: используйте только современные API:**
- **ИСПОЛЬЗУЙТЕ**: `server.registerTool()`, `server.registerResource()`, `server.registerPrompt()`
- **НЕ ИСПОЛЬЗУЙТЕ**: старые устаревшие API вроде `server.tool()`, `server.setRequestHandler(ListToolsRequestSchema, ...)` или ручную регистрацию обработчиков
- Методы `register*` дают лучшую типобезопасность, автоматическую обработку схем и являются рекомендуемым подходом

Полные детали см. в документации MCP SDK в справочных материалах.

## Соглашение об именовании серверов

Серверы MCP на Node/TypeScript должны следовать этому паттерну именования:
- **Формат**: `{service}-mcp-server` (строчные буквы с дефисами)
- **Примеры**: `github-mcp-server`, `jira-mcp-server`, `stripe-mcp-server`

Имя должно быть:
- Общим (не привязанным к конкретным возможностям)
- Описывающим интегрируемый сервис или API
- Легко выводимым из описания задачи
- Без номеров версий или дат

## Структура проекта

Создайте следующую структуру для серверов MCP на Node/TypeScript:

```
{service}-mcp-server/
├── package.json
├── tsconfig.json
├── README.md
├── src/
│   ├── index.ts          # Main entry point with McpServer initialization
│   ├── types.ts          # TypeScript type definitions and interfaces
│   ├── tools/            # Tool implementations (one file per domain)
│   ├── services/         # API clients and shared utilities
│   ├── schemas/          # Zod validation schemas
│   └── constants.ts      # Shared constants (API_URL, CHARACTER_LIMIT, etc.)
└── dist/                 # Built JavaScript files (entry point: dist/index.js)
```

## Реализация инструментов

### Именование инструментов

Используйте snake_case для имён инструментов (например, "search_users", "create_project", "get_channel_info") с ясными именами, ориентированными на действие.

**Избегайте конфликтов имён**: включайте контекст сервиса, чтобы предотвратить пересечения:
- Используйте "slack_send_message" вместо просто "send_message"
- Используйте "github_create_issue" вместо просто "create_issue"
- Используйте "asana_list_tasks" вместо просто "list_tasks"

### Структура инструмента

Инструменты регистрируются методом `registerTool` со следующими требованиями:
- Используйте схемы Zod для runtime-проверки входных данных и типобезопасности
- Поле `description` должно быть явно задано: комментарии JSDoc НЕ извлекаются автоматически
- Явно задайте `title`, `description`, `inputSchema` и `annotations`
- `inputSchema` должен быть объектом схемы Zod (не JSON schema)
- Явно типизируйте все параметры и возвращаемые значения

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { z } from "zod";

const server = new McpServer({
  name: "example-mcp",
  version: "1.0.0"
});

// Zod schema for input validation
const UserSearchInputSchema = z.object({
  query: z.string()
    .min(2, "Query must be at least 2 characters")
    .max(200, "Query must not exceed 200 characters")
    .describe("Search string to match against names/emails"),
  limit: z.number()
    .int()
    .min(1)
    .max(100)
    .default(20)
    .describe("Maximum results to return"),
  offset: z.number()
    .int()
    .min(0)
    .default(0)
    .describe("Number of results to skip for pagination"),
  response_format: z.nativeEnum(ResponseFormat)
    .default(ResponseFormat.MARKDOWN)
    .describe("Output format: 'markdown' for human-readable or 'json' for machine-readable")
}).strict();

// Type definition from Zod schema
type UserSearchInput = z.infer<typeof UserSearchInputSchema>;

server.registerTool(
  "example_search_users",
  {
    title: "Search Example Users",
    description: `Search for users in the Example system by name, email, or team.

This tool searches across all user profiles in the Example platform, supporting partial matches and various search filters. It does NOT create or modify users, only searches existing ones.

Args:
  - query (string): Search string to match against names/emails
  - limit (number): Maximum results to return, between 1-100 (default: 20)
  - offset (number): Number of results to skip for pagination (default: 0)
  - response_format ('markdown' | 'json'): Output format (default: 'markdown')

Returns:
  For JSON format: Structured data with schema:
  {
    "total": number,           // Total number of matches found
    "count": number,           // Number of results in this response
    "offset": number,          // Current pagination offset
    "users": [
      {
        "id": string,          // User ID (e.g., "U123456789")
        "name": string,        // Full name (e.g., "John Doe")
        "email": string,       // Email address
        "team": string,        // Team name (optional)
        "active": boolean      // Whether user is active
      }
    ],
    "has_more": boolean,       // Whether more results are available
    "next_offset": number      // Offset for next page (if has_more is true)
  }

Examples:
  - Use when: "Find all marketing team members" -> params with query="team:marketing"
  - Use when: "Search for John's account" -> params with query="john"
  - Don't use when: You need to create a user (use example_create_user instead)

Error Handling:
  - Returns "Error: Rate limit exceeded" if too many requests (429 status)
  - Returns "No users found matching '<query>'" if search returns empty`,
    inputSchema: UserSearchInputSchema,
    annotations: {
      readOnlyHint: true,
      destructiveHint: false,
      idempotentHint: true,
      openWorldHint: true
    }
  },
  async (params: UserSearchInput) => {
    try {
      // Input validation is handled by Zod schema
      // Make API request using validated parameters
      const data = await makeApiRequest<any>(
        "users/search",
        "GET",
        undefined,
        {
          q: params.query,
          limit: params.limit,
          offset: params.offset
        }
      );

      const users = data.users || [];
      const total = data.total || 0;

      if (!users.length) {
        return {
          content: [{
            type: "text",
            text: `No users found matching '${params.query}'`
          }]
        };
      }

      // Prepare structured output
      const output = {
        total,
        count: users.length,
        offset: params.offset,
        users: users.map((user: any) => ({
          id: user.id,
          name: user.name,
          email: user.email,
          ...(user.team ? { team: user.team } : {}),
          active: user.active ?? true
        })),
        has_more: total > params.offset + users.length,
        ...(total > params.offset + users.length ? {
          next_offset: params.offset + users.length
        } : {})
      };

      // Format text representation based on requested format
      let textContent: string;
      if (params.response_format === ResponseFormat.MARKDOWN) {
        const lines = [`# User Search Results: '${params.query}'`, "",
          `Found ${total} users (showing ${users.length})`, ""];
        for (const user of users) {
          lines.push(`## ${user.name} (${user.id})`);
          lines.push(`- **Email**: ${user.email}`);
          if (user.team) lines.push(`- **Team**: ${user.team}`);
          lines.push("");
        }
        textContent = lines.join("\n");
      } else {
        textContent = JSON.stringify(output, null, 2);
      }

      return {
        content: [{ type: "text", text: textContent }],
        structuredContent: output // Modern pattern for structured data
      };
    } catch (error) {
      return {
        content: [{
          type: "text",
          text: handleApiError(error)
        }]
      };
    }
  }
);
```

## Схемы Zod для проверки входных данных

Zod даёт runtime-проверку типов:

```typescript
import { z } from "zod";

// Basic schema with validation
const CreateUserSchema = z.object({
  name: z.string()
    .min(1, "Name is required")
    .max(100, "Name must not exceed 100 characters"),
  email: z.string()
    .email("Invalid email format"),
  age: z.number()
    .int("Age must be a whole number")
    .min(0, "Age cannot be negative")
    .max(150, "Age cannot be greater than 150")
}).strict();  // Use .strict() to forbid extra fields

// Enums
enum ResponseFormat {
  MARKDOWN = "markdown",
  JSON = "json"
}

const SearchSchema = z.object({
  response_format: z.nativeEnum(ResponseFormat)
    .default(ResponseFormat.MARKDOWN)
    .describe("Output format")
});

// Optional fields with defaults
const PaginationSchema = z.object({
  limit: z.number()
    .int()
    .min(1)
    .max(100)
    .default(20)
    .describe("Maximum results to return"),
  offset: z.number()
    .int()
    .min(0)
    .default(0)
    .describe("Number of results to skip")
});
```

## Варианты формата ответа

Поддерживайте несколько форматов вывода для гибкости:

```typescript
enum ResponseFormat {
  MARKDOWN = "markdown",
  JSON = "json"
}

const inputSchema = z.object({
  query: z.string(),
  response_format: z.nativeEnum(ResponseFormat)
    .default(ResponseFormat.MARKDOWN)
    .describe("Output format: 'markdown' for human-readable or 'json' for machine-readable")
});
```

**Формат Markdown**:
- Используйте заголовки, списки и форматирование для ясности
- Преобразуйте метки времени в читаемый человеком формат
- Показывайте отображаемые имена с ID в скобках
- Опускайте многословные метаданные
- Группируйте связанную информацию логично

**Формат JSON**:
- Возвращайте полные структурированные данные, подходящие для программной обработки
- Включайте все доступные поля и метаданные
- Используйте согласованные имена и типы полей

## Реализация пагинации

Для инструментов, которые перечисляют ресурсы:

```typescript
const ListSchema = z.object({
  limit: z.number().int().min(1).max(100).default(20),
  offset: z.number().int().min(0).default(0)
});

async function listItems(params: z.infer<typeof ListSchema>) {
  const data = await apiRequest(params.limit, params.offset);

  const response = {
    total: data.total,
    count: data.items.length,
    offset: params.offset,
    items: data.items,
    has_more: data.total > params.offset + data.items.length,
    next_offset: data.total > params.offset + data.items.length
      ? params.offset + data.items.length
      : undefined
  };

  return JSON.stringify(response, null, 2);
}
```

## Лимиты символов и усечение

Добавьте константу CHARACTER_LIMIT, чтобы предотвратить перегружающие ответы:

```typescript
// At module level in constants.ts
export const CHARACTER_LIMIT = 25000;  // Maximum response size in characters

async function searchTool(params: SearchInput) {
  let result = generateResponse(data);

  // Check character limit and truncate if needed
  if (result.length > CHARACTER_LIMIT) {
    const truncatedData = data.slice(0, Math.max(1, data.length / 2));
    response.data = truncatedData;
    response.truncated = true;
    response.truncation_message =
      `Response truncated from ${data.length} to ${truncatedData.length} items. ` +
      `Use 'offset' parameter or add filters to see more results.`;
    result = JSON.stringify(response, null, 2);
  }

  return result;
}
```

## Обработка ошибок

Давайте ясные действенные сообщения об ошибках:

```typescript
import axios, { AxiosError } from "axios";

function handleApiError(error: unknown): string {
  if (error instanceof AxiosError) {
    if (error.response) {
      switch (error.response.status) {
        case 404:
          return "Error: Resource not found. Please check the ID is correct.";
        case 403:
          return "Error: Permission denied. You don't have access to this resource.";
        case 429:
          return "Error: Rate limit exceeded. Please wait before making more requests.";
        default:
          return `Error: API request failed with status ${error.response.status}`;
      }
    } else if (error.code === "ECONNABORTED") {
      return "Error: Request timed out. Please try again.";
    }
  }
  return `Error: Unexpected error occurred: ${error instanceof Error ? error.message : String(error)}`;
}
```

## Общие утилиты

Выносите общую функциональность в переиспользуемые функции:

```typescript
// Shared API request function
async function makeApiRequest<T>(
  endpoint: string,
  method: "GET" | "POST" | "PUT" | "DELETE" = "GET",
  data?: any,
  params?: any
): Promise<T> {
  try {
    const response = await axios({
      method,
      url: `${API_BASE_URL}/${endpoint}`,
      data,
      params,
      timeout: 30000,
      headers: {
        "Content-Type": "application/json",
        "Accept": "application/json"
      }
    });
    return response.data;
  } catch (error) {
    throw error;
  }
}
```

## Лучшие практики Async/Await

Всегда используйте async/await для сетевых запросов и операций ввода-вывода:

```typescript
// Good: Async network request
async function fetchData(resourceId: string): Promise<ResourceData> {
  const response = await axios.get(`${API_URL}/resource/${resourceId}`);
  return response.data;
}

// Bad: Promise chains
function fetchData(resourceId: string): Promise<ResourceData> {
  return axios.get(`${API_URL}/resource/${resourceId}`)
    .then(response => response.data);  // Harder to read and maintain
}
```

## Лучшие практики TypeScript

1. **Используйте строгий TypeScript**: включите strict mode в tsconfig.json
2. **Определяйте интерфейсы**: создайте ясные определения интерфейсов для всех структур данных
3. **Избегайте `any`**: используйте правильные типы или `unknown` вместо `any`
4. **Zod для runtime-проверки**: используйте схемы Zod для проверки внешних данных
5. **Type guards**: создайте функции type guard для сложной проверки типов
6. **Обработка ошибок**: всегда используйте try-catch с правильной проверкой типа ошибки
7. **Null safety**: используйте optional chaining (`?.`) и nullish coalescing (`??`)

```typescript
// Good: Type-safe with Zod and interfaces
interface UserResponse {
  id: string;
  name: string;
  email: string;
  team?: string;
  active: boolean;
}

const UserSchema = z.object({
  id: z.string(),
  name: z.string(),
  email: z.string().email(),
  team: z.string().optional(),
  active: z.boolean()
});

type User = z.infer<typeof UserSchema>;

async function getUser(id: string): Promise<User> {
  const data = await apiCall(`/users/${id}`);
  return UserSchema.parse(data);  // Runtime validation
}

// Bad: Using any
async function getUser(id: string): Promise<any> {
  return await apiCall(`/users/${id}`);  // No type safety
}
```

## Конфигурация пакета

### package.json

```json
{
  "name": "{service}-mcp-server",
  "version": "1.0.0",
  "description": "MCP server for {Service} API integration",
  "type": "module",
  "main": "dist/index.js",
  "scripts": {
    "start": "node dist/index.js",
    "dev": "tsx watch src/index.ts",
    "build": "tsc",
    "clean": "rm -rf dist"
  },
  "engines": {
    "node": ">=18"
  },
  "dependencies": {
    "@modelcontextprotocol/sdk": "^1.6.1",
    "axios": "^1.7.9",
    "zod": "^3.23.8"
  },
  "devDependencies": {
    "@types/node": "^22.10.0",
    "tsx": "^4.19.2",
    "typescript": "^5.7.2"
  }
}
```

### tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "Node16",
    "moduleResolution": "Node16",
    "lib": ["ES2022"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "allowSyntheticDefaultImports": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

## Полный пример

```typescript
#!/usr/bin/env node
/**
 * MCP Server for Example Service.
 *
 * This server provides tools to interact with Example API, including user search,
 * project management, and data export capabilities.
 */

import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";
import axios, { AxiosError } from "axios";

// Constants
const API_BASE_URL = "https://api.example.com/v1";
const CHARACTER_LIMIT = 25000;

// Enums
enum ResponseFormat {
  MARKDOWN = "markdown",
  JSON = "json"
}

// Zod schemas
const UserSearchInputSchema = z.object({
  query: z.string()
    .min(2, "Query must be at least 2 characters")
    .max(200, "Query must not exceed 200 characters")
    .describe("Search string to match against names/emails"),
  limit: z.number()
    .int()
    .min(1)
    .max(100)
    .default(20)
    .describe("Maximum results to return"),
  offset: z.number()
    .int()
    .min(0)
    .default(0)
    .describe("Number of results to skip for pagination"),
  response_format: z.nativeEnum(ResponseFormat)
    .default(ResponseFormat.MARKDOWN)
    .describe("Output format: 'markdown' for human-readable or 'json' for machine-readable")
}).strict();

type UserSearchInput = z.infer<typeof UserSearchInputSchema>;

// Shared utility functions
async function makeApiRequest<T>(
  endpoint: string,
  method: "GET" | "POST" | "PUT" | "DELETE" = "GET",
  data?: any,
  params?: any
): Promise<T> {
  try {
    const response = await axios({
      method,
      url: `${API_BASE_URL}/${endpoint}`,
      data,
      params,
      timeout: 30000,
      headers: {
        "Content-Type": "application/json",
        "Accept": "application/json"
      }
    });
    return response.data;
  } catch (error) {
    throw error;
  }
}

function handleApiError(error: unknown): string {
  if (error instanceof AxiosError) {
    if (error.response) {
      switch (error.response.status) {
        case 404:
          return "Error: Resource not found. Please check the ID is correct.";
        case 403:
          return "Error: Permission denied. You don't have access to this resource.";
        case 429:
          return "Error: Rate limit exceeded. Please wait before making more requests.";
        default:
          return `Error: API request failed with status ${error.response.status}`;
      }
    } else if (error.code === "ECONNABORTED") {
      return "Error: Request timed out. Please try again.";
    }
  }
  return `Error: Unexpected error occurred: ${error instanceof Error ? error.message : String(error)}`;
}

// Create MCP server instance
const server = new McpServer({
  name: "example-mcp",
  version: "1.0.0"
});

// Register tools
server.registerTool(
  "example_search_users",
  {
    title: "Search Example Users",
    description: `[Full description as shown above]`,
    inputSchema: UserSearchInputSchema,
    annotations: {
      readOnlyHint: true,
      destructiveHint: false,
      idempotentHint: true,
      openWorldHint: true
    }
  },
  async (params: UserSearchInput) => {
    // Implementation as shown above
  }
);

// Main function
// For stdio (local):
async function runStdio() {
  if (!process.env.EXAMPLE_API_KEY) {
    console.error("ERROR: EXAMPLE_API_KEY environment variable is required");
    process.exit(1);
  }

  const transport = new StdioServerTransport();
  await server.connect(transport);
  console.error("MCP server running via stdio");
}

// For streamable HTTP (remote):
async function runHTTP() {
  if (!process.env.EXAMPLE_API_KEY) {
    console.error("ERROR: EXAMPLE_API_KEY environment variable is required");
    process.exit(1);
  }

  const app = express();
  app.use(express.json());

  app.post('/mcp', async (req, res) => {
    const transport = new StreamableHTTPServerTransport({
      sessionIdGenerator: undefined,
      enableJsonResponse: true
    });
    res.on('close', () => transport.close());
    await server.connect(transport);
    await transport.handleRequest(req, res, req.body);
  });

  const port = parseInt(process.env.PORT || '3000');
  app.listen(port, () => {
    console.error(`MCP server running on http://localhost:${port}/mcp`);
  });
}

// Choose transport based on environment
const transport = process.env.TRANSPORT || 'stdio';
if (transport === 'http') {
  runHTTP().catch(error => {
    console.error("Server error:", error);
    process.exit(1);
  });
} else {
  runStdio().catch(error => {
    console.error("Server error:", error);
    process.exit(1);
  });
}
```

---

## Расширенные возможности MCP

### Регистрация ресурсов

Открывайте данные как ресурсы для эффективного доступа на основе URI:

```typescript
import { ResourceTemplate } from "@modelcontextprotocol/sdk/types.js";

// Register a resource with URI template
server.registerResource(
  {
    uri: "file://documents/{name}",
    name: "Document Resource",
    description: "Access documents by name",
    mimeType: "text/plain"
  },
  async (uri: string) => {
    // Extract parameter from URI
    const match = uri.match(/^file:\/\/documents\/(.+)$/);
    if (!match) {
      throw new Error("Invalid URI format");
    }

    const documentName = match[1];
    const content = await loadDocument(documentName);

    return {
      contents: [{
        uri,
        mimeType: "text/plain",
        text: content
      }]
    };
  }
);

// List available resources dynamically
server.registerResourceList(async () => {
  const documents = await getAvailableDocuments();
  return {
    resources: documents.map(doc => ({
      uri: `file://documents/${doc.name}`,
      name: doc.name,
      mimeType: "text/plain",
      description: doc.description
    }))
  };
});
```

**Когда использовать Resources, а когда Tools:**
- **Resources**: для доступа к данным с простыми параметрами на основе URI
- **Tools**: для сложных операций, требующих проверки и бизнес-логики
- **Resources**: когда данные относительно статичны или основаны на шаблонах
- **Tools**: когда операции имеют побочные эффекты или сложные рабочие процессы

### Варианты транспорта

TypeScript SDK поддерживает два основных механизма транспорта:

#### Streamable HTTP (рекомендуется для удалённых серверов)

```typescript
import { StreamableHTTPServerTransport } from "@modelcontextprotocol/sdk/server/streamableHttp.js";
import express from "express";

const app = express();
app.use(express.json());

app.post('/mcp', async (req, res) => {
  // Create new transport for each request (stateless, prevents request ID collisions)
  const transport = new StreamableHTTPServerTransport({
    sessionIdGenerator: undefined,
    enableJsonResponse: true
  });

  res.on('close', () => transport.close());

  await server.connect(transport);
  await transport.handleRequest(req, res, req.body);
});

app.listen(3000);
```

#### stdio (для локальных интеграций)

```typescript
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";

const transport = new StdioServerTransport();
await server.connect(transport);
```

**Выбор транспорта:**
- **Streamable HTTP**: веб-сервисы, удалённый доступ, несколько клиентов
- **stdio**: инструменты командной строки, локальная разработка, интеграция как подпроцесс

### Поддержка уведомлений

Уведомляйте клиентов, когда меняется состояние сервера:

```typescript
// Notify when tools list changes
server.notification({
  method: "notifications/tools/list_changed"
});

// Notify when resources change
server.notification({
  method: "notifications/resources/list_changed"
});
```

Используйте уведомления скупо: только когда возможности сервера действительно меняются.

---

## Лучшие практики кода

### Компонуемость и переиспользование кода

Ваша реализация ДОЛЖНА отдавать приоритет компонуемости и переиспользованию кода:

1. **Выносите общую функциональность**:
   - Создавайте переиспользуемые вспомогательные функции для операций, используемых несколькими инструментами
   - Стройте общие API-клиенты для HTTP-запросов вместо дублирования кода
   - Централизуйте логику обработки ошибок в утилитных функциях
   - Выносите бизнес-логику в отдельные функции, которые можно комбинировать
   - Выносите общую функциональность выбора и форматирования полей markdown или JSON

2. **Избегайте дублирования**:
   - НИКОГДА не копируйте похожий код между инструментами
   - Если ловите себя на том, что пишете похожую логику дважды, вынесите её в функцию
   - Общие операции вроде пагинации, фильтрации, выбора полей и форматирования должны быть общими
   - Логика аутентификации и авторизации должна быть централизована

## Сборка и запуск

Всегда собирайте код TypeScript перед запуском:

```bash
# Build the project
npm run build

# Run the server
npm start

# Development with auto-reload
npm run dev
```

Всегда убеждайтесь, что `npm run build` завершается успешно, прежде чем считать реализацию законченной.

## Чеклист качества

Перед финализацией реализации сервера MCP на Node/TypeScript убедитесь:

### Стратегический дизайн
- [ ] Инструменты обеспечивают полные рабочие процессы, а не просто обёртки эндпоинтов API
- [ ] Имена инструментов отражают естественные подразделения задач
- [ ] Форматы ответов оптимизированы под эффективность контекста агента
- [ ] Где уместно, используются читаемые человеком идентификаторы
- [ ] Сообщения об ошибках направляют агентов к правильному использованию

### Качество реализации
- [ ] СФОКУСИРОВАННАЯ РЕАЛИЗАЦИЯ: реализованы самые важные и ценные инструменты
- [ ] Все инструменты зарегистрированы через `registerTool` с полной конфигурацией
- [ ] Все инструменты включают `title`, `description`, `inputSchema` и `annotations`
- [ ] Аннотации заданы корректно (readOnlyHint, destructiveHint, idempotentHint, openWorldHint)
- [ ] Все инструменты используют схемы Zod для runtime-проверки входных данных с принуждением `.strict()`
- [ ] У всех схем Zod правильные ограничения и описательные сообщения об ошибках
- [ ] У всех инструментов полные описания с явными типами входа и выхода
- [ ] Описания включают примеры возвращаемых значений и полную документацию схемы
- [ ] Сообщения об ошибках ясные, действенные и обучающие

### Качество TypeScript
- [ ] Интерфейсы TypeScript определены для всех структур данных
- [ ] Строгий TypeScript включён в tsconfig.json
- [ ] Нет использования типа `any`: вместо этого `unknown` или правильные типы
- [ ] У всех async-функций явные типы возврата Promise<T>
- [ ] Обработка ошибок использует правильные type guards (например, `axios.isAxiosError`, `z.ZodError`)

### Расширенные возможности (где применимо)
- [ ] Ресурсы зарегистрированы для подходящих эндпоинтов данных
- [ ] Настроен подходящий транспорт (stdio или streamable HTTP)
- [ ] Уведомления реализованы для динамических возможностей сервера
- [ ] Типобезопасность с интерфейсами SDK

### Конфигурация проекта
- [ ] Package.json включает все необходимые зависимости
- [ ] Скрипт сборки производит рабочий JavaScript в каталоге dist/
- [ ] Главная точка входа корректно настроена как dist/index.js
- [ ] Имя сервера следует формату: `{service}-mcp-server`
- [ ] tsconfig.json корректно настроен со strict mode

### Качество кода
- [ ] Пагинация корректно реализована, где применимо
- [ ] Большие ответы проверяют константу CHARACTER_LIMIT и усекаются с ясными сообщениями
- [ ] Для потенциально больших наборов результатов предоставлены опции фильтрации
- [ ] Все сетевые операции корректно обрабатывают таймауты и ошибки соединения
- [ ] Общая функциональность вынесена в переиспользуемые функции
- [ ] Типы возврата согласованы между похожими операциями

### Тестирование и сборка
- [ ] `npm run build` завершается успешно без ошибок
- [ ] dist/index.js создан и исполняем
- [ ] Сервер запускается: `node dist/index.js --help`
- [ ] Все импорты корректно разрешаются
- [ ] Примеры вызовов инструментов работают как ожидается
