# Руководство по реализации сервера MCP на Node/TypeScript (SDK v2)

Это руководство покрывает сборку серверов MCP с **v2 TypeScript SDK MCP** (`@modelcontextprotocol/server`), текущим стабильным релизом. Если проект уже зависит от пакета v1 `@modelcontextprotocol/sdk`, используйте [руководство v1](./node_mcp_server.md) или сначала мигрируйте (см. [Миграция сервера v1](#миграция-сервера-v1)).

Паттерны кода адаптированы из [примеров MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk/tree/main/examples). Полный индекс документации v2: `https://ts.sdk.modelcontextprotocol.io/v2/llms.txt`; каждая страница также отдаётся как markdown по URL с суффиксом `.md`.

---

## Краткая справка

### Установка

```bash
npm install @modelcontextprotocol/server zod
npm install @modelcontextprotocol/express @modelcontextprotocol/node express   # Streamable HTTP only
npm install -D @modelcontextprotocol/client typescript tsx @types/node @types/express
```

### Сервер на одном экране

```typescript
import { McpServer } from "@modelcontextprotocol/server";
import { serveStdio } from "@modelcontextprotocol/server/stdio";
import * as z from "zod/v4";

function createServer(): McpServer {
  const server = new McpServer({ name: "example-mcp-server", version: "1.0.0" });

  server.registerTool(
    "example_greet",
    {
      title: "Greet",
      description: "Greet someone by name",
      inputSchema: z.object({ name: z.string().describe("Who to greet") }),
      annotations: { readOnlyHint: true }
    },
    async ({ name }) => ({ content: [{ type: "text", text: `Hello, ${name}!` }] })
  );

  return server;
}

serveStdio(createServer);
console.error("example-mcp-server running on stdio"); // stderr: stdout carries the protocol
```

### v1 → v2 одним взглядом

Большинство опубликованных примеров и обучающих данных показывают код v1. Переведите его перед использованием:

| v1 (`@modelcontextprotocol/sdk`) | v2 |
|---|---|
| `import ... from "@modelcontextprotocol/sdk/server/mcp.js"` | `import ... from "@modelcontextprotocol/server"` |
| `import ... from "@modelcontextprotocol/sdk/server/stdio.js"` | `import ... from "@modelcontextprotocol/server/stdio"` |
| `zod ^3`, `import { z } from "zod"` | `zod ^4.2.0`, `import * as z from "zod/v4"` |
| `inputSchema: { q: z.string() }` (raw shape) | `inputSchema: z.object({ q: z.string() })` |
| `server.tool(...)`, `server.resource(...)`, `server.prompt(...)` | Удалены: используйте `registerTool`, `registerResource`, `registerPrompt` |
| `new StdioServerTransport()` + `server.connect(transport)` | `serveStdio(createServer)` (`StdioServerTransport` из `@modelcontextprotocol/server/stdio` тоже всё ещё работает) |
| `StreamableHTTPServerTransport` на каждый запрос + `express.json()` | `createMcpHandler(createServer)` + `createMcpExpressApp()` + `toNodeHandler()` |
| Handler `extra.signal`, `extra.authInfo` | Handler `ctx.mcpReq.signal`, `ctx.http?.authInfo` |
| `McpError`, `ErrorCode` | `ProtocolError`, `ProtocolErrorCode` |
| Node.js 18+ | Node.js 20+ |

Не используйте импорты из `@modelcontextprotocol/sdk/...`, схемы raw-shape, Zod 3 или `zod/v3`, вручную собранные экземпляры `StreamableHTTPServerTransport` или общий экземпляр `McpServer`, возвращаемый из фабрики (созданный на уровне модуля и переиспользуемый между HTTP-запросами), в сервере v2.

---

## Настройка проекта

```
{service}-mcp-server/
├── package.json
├── tsconfig.json
├── README.md
├── src/
│   ├── index.ts          # createServer() factory and transport selection
│   ├── api.ts            # Upstream API client and error messages
│   ├── tools/            # One registerXxxTools(server) function per domain
│   └── constants.ts      # API_BASE_URL, CHARACTER_LIMIT
├── scripts/
│   └── smoke.ts          # Self-check client (see Verify Your Server)
└── dist/                 # Build output (entry point: dist/index.js)
```

Назовите пакет и сервер `{service}-mcp-server` (строчные буквы, дефисы, без номеров версий), например `github-mcp-server`, `jira-mcp-server`.

### package.json

```json
{
  "name": "{service}-mcp-server",
  "version": "1.0.0",
  "description": "MCP server for the {Service} API",
  "type": "module",
  "bin": { "{service}-mcp-server": "dist/index.js" },
  "files": ["dist"],
  "scripts": {
    "build": "tsc",
    "start": "node dist/index.js",
    "dev": "tsx watch src/index.ts",
    "smoke": "tsx scripts/smoke.ts"
  },
  "engines": { "node": ">=20.3" },
  "dependencies": {
    "@modelcontextprotocol/express": "^2.0.2",
    "@modelcontextprotocol/node": "^2.1.1",
    "@modelcontextprotocol/server": "^2.3.1",
    "express": "^5.1.0",
    "zod": "^4.2.0"
  },
  "devDependencies": {
    "@modelcontextprotocol/client": "^2.3.1",
    "@types/express": "^5.0.0",
    "@types/node": "^24.0.0",
    "tsx": "^4.19.2",
    "typescript": "^5.9.3"
  }
}
```

- `bin` плюс строка `#!/usr/bin/env node` в начале `src/index.ts` позволяют хостам запускать сервер командой `npx -y {service}-mcp-server`
- Сервер только на stdio может обойтись без `express`, `@types/express` и двух пакетов-адаптеров
- Держите `zod` на `^4.2.0` или новее: v2 не поддерживает Zod 3, а схемы Zod 4.0–4.1 не проходят проверку типов в `registerTool`. Если сервер всё равно запускается (`tsx` пропускает проверку типов), SDK логирует предупреждение о fallback и, до 4.1.13, выкидывает текст `.describe()` из рекламируемых схем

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
    "sourceMap": true
  },
  "include": ["src/**/*"]
}
```

---

## Фабрика сервера

Напишите функцию `createServer()`, которая собирает свежий `McpServer` и регистрирует на нём каждый инструмент, ресурс и промпт. Вы никогда не вызываете её сами: это делают точки входа транспорта.

- `serveStdio(createServer)` вызывает её один раз для соединения stdio
- `createMcpHandler(createServer)` вызывает её один раз **на каждый HTTP-запрос**, поэтому HTTP-сервер не держит состояние между запросами и масштабируется горизонтально как есть
- Регистрируйте всё внутри фабрики, никогда на общем экземпляре снаружи неё
- Возвращайте новый `McpServer` из каждого вызова. Фабрика, которая возвращает один общий экземпляр, проходит ручные тесты и скрипт самопроверки, потому что они отправляют по одному запросу за раз. Запрос, который приходит, пока обслуживается другой, падает с `-32603` "Internal server error", а причина уходит только в опцию `onerror` обработчика
- Держите фабрику дешёвой: создавайте API-клиенты, пулы соединений, кэши и конфигурацию один раз на уровне модуля и замыкайтесь на них
- За `createMcpHandler` фабрика получает контекст запроса: `createMcpHandler(({ authInfo }) => ...)` собирает экземпляр для одного аутентифицированного вызывающего

Один файл может обслуживать оба транспорта; [полный пример](#полный-пример) выбирает один из переменной окружения `TRANSPORT`.

## Вызов upstream API

Положите клиент upstream API на уровень модуля, в один хелпер `apiRequest`, который вызывает каждый инструмент. В Node 20+ `fetch` встроен. Ядро хелпера из [полного примера](#полный-пример):

```typescript
const response = await fetch(url, {
  headers: { Authorization: `Bearer ${API_KEY}`, Accept: "application/json" },
  // Aborts when the client cancels the call, or after 30 seconds
  signal: AbortSignal.any([signal, AbortSignal.timeout(30_000)])
});
if (!response.ok) throw new ApiError(response.status);
```

- Отправляйте всё, что требует API (API-ключ, `User-Agent`, заголовок версии), здесь, в одном месте
- Обработчики инструментов передают `ctx.mcpReq.signal`, поэтому отменённый вызов также отменяет свой upstream-запрос
- Сопоставляйте HTTP-статусы и таймауты с сообщениями, которые говорят, как восстановиться (`httpErrorMessage` в полном примере): "Rate limit exceeded. Wait a minute before making more requests."
- `ApiError` берёт сообщение из `httpErrorMessage` и сохраняет HTTP-статус, чтобы вызывающий мог отличить 404 от 401 или 429
- Обработчики инструментов могут позволить этим ошибкам всплыть: SDK превращает всё, что бросает обработчик инструмента, в результат `isError: true`, текст которого есть `message` ошибки

---

## Дизайн инструментов

### Имена и описания

- Используйте snake_case, имена, ориентированные на действие, с префиксом сервиса: `slack_send_message`, `github_create_issue`, `asana_list_tasks`
- `description` это то, что модель читает, чтобы решить, когда и как вызвать инструмент. Скажите, что он делает, что возвращает, когда вместо него использовать соседний инструмент, и дайте один или два примера запросов. Комментарии JSDoc не извлекаются
- Дайте каждому инструменту `title` (отображаемое имя), `description`, `inputSchema` (если он принимает аргументы) и `annotations`

### Аннотации

Аннотации это подсказки для клиентов, например чтобы автоматически одобрять инструменты только для чтения или подтверждать разрушающие. Они никогда не меняют то, как SDK запускает инструмент.

| Аннотация | Ставьте `true`, когда инструмент... |
|---|---|
| `readOnlyHint` | ничего не изменяет |
| `destructiveHint` | может удалить или перезаписать данные |
| `idempotentHint` | можно повторить с теми же аргументами без дополнительного эффекта |
| `openWorldHint` | обращается к внешней системе (большинство инструментов API) |

### Схемы входных данных

`inputSchema` это объектная схема Zod: `z.object({...})` или `z.strictObject({...})`, чтобы отклонять неизвестные аргументы. Из этой одной схемы SDK выводит JSON Schema, которую видят клиенты, проверяет аргументы до запуска вашего обработчика и выводит типы аргументов обработчика (аннотация не нужна).

```typescript
const SearchInput = z.strictObject({
  query: z.string().min(2).max(200).describe("Text to match against user names and emails"),
  limit: z.number().int().min(1).max(100).default(20).describe("Maximum number of users to return"),
  offset: z.number().int().min(0).default(0).describe("Number of matches to skip, for pagination"),
  response_format: z.enum(ResponseFormat).default(ResponseFormat.MARKDOWN)
    .describe("'markdown' for readable text, 'json' for structured data")
});
```

- Текст `.describe()` становится `description` аргумента в JSON Schema, единственной документацией, которую модель получает для него
- Поля с `.default()` необязательны для вызывающего и всегда присутствуют в аргументах обработчика
- Аргументы, не прошедшие проверку, никогда не доходят до обработчика; клиент получает результат `isError: true`, например `Input validation error: Invalid arguments for tool example_search_users: query: Too small: expected string to have >=2 characters`
- Zod 4 заменил некоторые API v3: `z.strictObject({...})` вместо `.strict()`, `z.enum(MyTsEnum)` вместо `z.nativeEnum`, и `z.email()` / `z.url()` / `z.uuid()` вместо `z.string().email()` и подобных

### Вывод: Markdown, JSON и structuredContent

Пусть вызывающий выбирает формат аргументом `response_format`:

- **Markdown** (по умолчанию): читаемый текст для модели. Заголовки и списки, читаемые человеком даты, отображаемые имена с ID в скобках, без многословных метаданных
- **JSON**: полные данные для программного использования, с согласованными именами полей

Когда результат включает `structuredContent`, спецификация говорит, что он SHOULD также включать те же данные, сериализованные как JSON, в текстовом блоке. Поэтому:

- В режиме JSON возвращайте данные как `structuredContent` и их `JSON.stringify` как текст
- В режиме Markdown возвращайте только текст Markdown
- Объявляйте `outputSchema` только на инструментах, чей вывод всегда JSON. С `outputSchema` каждый успешный результат должен включать соответствующий `structuredContent`, иначе SDK заменяет его ошибкой проверки вывода
- Рекламируемый `outputSchema` запрещает лишние поля, поэтому собирайте `structuredContent` из схемы, например `UserSchema.parse(raw)`, что также проверяет upstream-данные

### Пагинация

Инструменты списка и поиска принимают `limit` и `offset` и возвращают, где начинается следующая страница:

```typescript
const nextOffset = offset + users.length;
const hasMore = data.total > nextOffset;
const page = {
  total: data.total,
  count: users.length,
  offset,
  users,
  has_more: hasMore,
  ...(hasMore ? { next_offset: nextOffset } : {})
};
```

В режиме Markdown заканчивайте текст тем, как получить больше, например `More results: call again with offset=20.`

### Лимит символов

Ограничьте ответы константой `CHARACTER_LIMIT` (25 000 символов: хороший дефолт). Оставайтесь под ним, возвращая **меньше элементов**, никогда обрезая текст: тогда `next_offset` указывает на первый пропущенный элемент, и текст JSON всё ещё совпадает со `structuredContent`. Измеряйте текст, который инструмент отправляет, а не промежуточное значение: pretty-print и поля страницы тоже считаются.

```typescript
let users = data.users;
let result = render(users);
while (users.length > 1 && result.text.length > CHARACTER_LIMIT) {
  users = users.slice(0, Math.ceil(users.length / 2));
  result = render(users);
}
```

`render(users)` собирает страницу и её текст в запрошенном формате; см. [полный пример](#полный-пример).

### Ошибки

У MCP два канала ошибок:

- **Ошибки инструмента** это результаты инструмента с `isError: true`. Модель их читает, поэтому текст должен сказать, как восстановиться. Обработчик инструмента производит их, возвращая `isError: true`, или бросая: `message` брошенной ошибки становится текстом результата
- **Ошибки протокола** это ответы ошибок JSON-RPC, которые обрабатывает клиентское приложение; модель их никогда не видит. У callback ресурсов и промптов нет канала `isError`, поэтому они бросают `ProtocolError` (см. [Ресурсы и промпты](#ресурсы-и-промпты))

---

## Полный пример

Один файл, два инструмента, оба транспорта. `example_search_users` показывает пагинацию, лимит символов и два формата вывода; `example_get_user` показывает `outputSchema`.

```typescript
#!/usr/bin/env node
/**
 * MCP server for the Example API.
 * Serves stdio by default, Streamable HTTP when TRANSPORT=http.
 */
import { createMcpExpressApp } from "@modelcontextprotocol/express";
import { toNodeHandler } from "@modelcontextprotocol/node";
import { createMcpHandler, McpServer } from "@modelcontextprotocol/server";
import { serveStdio } from "@modelcontextprotocol/server/stdio";
import * as z from "zod/v4";

const API_BASE_URL = "https://api.example.com/v1";
const API_KEY = process.env.EXAMPLE_API_KEY;
const CHARACTER_LIMIT = 25_000;

if (!API_KEY) {
  console.error("EXAMPLE_API_KEY environment variable is required");
  process.exit(1);
}

// ---- Upstream API client: module scope, shared by every server instance ----

async function apiRequest<T>(
  path: string,
  params: Record<string, string | number>,
  signal: AbortSignal
): Promise<T> {
  const url = new URL(`${API_BASE_URL}/${path}`);
  for (const [key, value] of Object.entries(params)) url.searchParams.set(key, String(value));

  let response: Response;
  try {
    response = await fetch(url, {
      headers: { Authorization: `Bearer ${API_KEY}`, Accept: "application/json" },
      // Aborts when the client cancels the call, or after 30 seconds
      signal: AbortSignal.any([signal, AbortSignal.timeout(30_000)])
    });
  } catch (error) {
    if (error instanceof DOMException && error.name === "TimeoutError") {
      throw new Error("The Example API did not respond within 30 seconds. Try again, or narrow the query.");
    }
    throw error;
  }
  if (!response.ok) throw new ApiError(response.status);
  return (await response.json()) as T;
}

// Thrown errors reach the model as the tool result's text, so say how to recover
function httpErrorMessage(status: number): string {
  switch (status) {
    case 401:
      return "The Example API rejected the API key. Check that EXAMPLE_API_KEY is valid.";
    case 403:
      return "Permission denied: this API key cannot access that resource.";
    case 404:
      return "Not found. Check the ID; example_search_users returns valid user IDs.";
    case 429:
      return "Rate limit exceeded. Wait a minute before making more requests.";
    default:
      return `The Example API returned HTTP ${status}.`;
  }
}

// Keeps the HTTP status so callers can tell a 404 from other failures
class ApiError extends Error {
  constructor(readonly status: number) {
    super(httpErrorMessage(status));
  }
}

// ---- Schemas and formatting ----

enum ResponseFormat {
  MARKDOWN = "markdown",
  JSON = "json"
}

const UserSchema = z.object({
  id: z.string(),
  name: z.string(),
  email: z.string(),
  team: z.string().optional(),
  active: z.boolean()
});

type User = z.infer<typeof UserSchema>;

const UserPageSchema = z.object({
  users: z.array(UserSchema),
  total: z.number()
});

function formatUser(user: User): string {
  const lines = [`## ${user.name} (${user.id})`, `- Email: ${user.email}`];
  if (user.team) lines.push(`- Team: ${user.team}`);
  if (!user.active) lines.push("- Inactive");
  return lines.join("\n");
}

// ---- Server factory: serveStdio calls it per connection, createMcpHandler per HTTP request ----

function createServer(): McpServer {
  const server = new McpServer({ name: "example-mcp-server", version: "1.0.0" });

  server.registerTool(
    "example_search_users",
    {
      title: "Search Users",
      description: `Search Example users by name or email.

Returns one page of matches. When more matches exist, the result says so and gives next_offset; call again with that offset for the next page.

Examples:
  - "Find people on the marketing team" -> query="marketing"
  - "Look up john@acme.com" -> query="john@acme.com"
Use example_get_user instead when you already have a user ID.`,
      inputSchema: z.strictObject({
        query: z.string().min(2).max(200).describe("Text to match against user names and emails"),
        limit: z.number().int().min(1).max(100).default(20).describe("Maximum number of users to return"),
        offset: z.number().int().min(0).default(0).describe("Number of matches to skip, for pagination"),
        response_format: z.enum(ResponseFormat).default(ResponseFormat.MARKDOWN)
          .describe("'markdown' for readable text, 'json' for structured data")
      }),
      annotations: { readOnlyHint: true, destructiveHint: false, idempotentHint: true, openWorldHint: true }
    },
    async ({ query, limit, offset, response_format }, ctx) => {
      const raw = await apiRequest<unknown>("users/search", { q: query, limit, offset }, ctx.mcpReq.signal);
      const data = UserPageSchema.parse(raw); // Validates the upstream data and drops fields outside the schema

      // Builds the page for these users and its text in the requested format
      const render = (users: User[]) => {
        const nextOffset = offset + users.length;
        const hasMore = data.total > nextOffset;
        const page = {
          total: data.total,
          count: users.length,
          offset,
          users,
          has_more: hasMore,
          ...(hasMore ? { next_offset: nextOffset } : {})
        };
        if (response_format === ResponseFormat.JSON) return { page, text: JSON.stringify(page, null, 2) };
        const lines = [`# Users matching '${query}'`, `Showing ${users.length} of ${data.total}.`, ""];
        lines.push(users.map(formatUser).join("\n\n"));
        if (hasMore) lines.push("", `More results: call again with offset=${nextOffset}.`);
        return { page, text: lines.join("\n") };
      };

      // Stay under CHARACTER_LIMIT by returning fewer users; next_offset then points at the first one left out
      let users = data.users;
      let result = render(users);
      while (users.length > 1 && result.text.length > CHARACTER_LIMIT) {
        users = users.slice(0, Math.ceil(users.length / 2));
        result = render(users);
      }

      if (response_format === ResponseFormat.JSON) {
        return { content: [{ type: "text", text: result.text }], structuredContent: result.page };
      }
      if (users.length === 0) {
        return { content: [{ type: "text", text: `No users match '${query}'. Try a shorter or different query.` }] };
      }
      return { content: [{ type: "text", text: result.text }] };
    }
  );

  server.registerTool(
    "example_get_user",
    {
      title: "Get User",
      description: "Get one Example user by ID. Use example_search_users to find IDs.",
      inputSchema: z.strictObject({
        user_id: z.string().min(1).describe("User ID, e.g. 'U123456789'")
      }),
      outputSchema: UserSchema,
      annotations: { readOnlyHint: true, destructiveHint: false, idempotentHint: true, openWorldHint: true }
    },
    async ({ user_id }, ctx) => {
      const raw = await apiRequest<unknown>(`users/${encodeURIComponent(user_id)}`, {}, ctx.mcpReq.signal);
      const user = UserSchema.parse(raw); // Validates the upstream data and drops fields outside the schema
      return {
        content: [{ type: "text", text: JSON.stringify(user, null, 2) }],
        structuredContent: user
      };
    }
  );

  return server;
}

// ---- Transport selection ----

if (process.env.TRANSPORT === "http") {
  const handler = createMcpHandler(createServer);
  const app = createMcpExpressApp(); // express.json() plus Host/Origin checks for localhost
  const nodeHandler = toNodeHandler(handler);
  app.all("/mcp", (req, res) => void nodeHandler(req, res, req.body));

  const port = Number(process.env.PORT ?? 3000);
  app.listen(port, "127.0.0.1", () => {
    console.error(`example-mcp-server listening on http://127.0.0.1:${port}/mcp`);
  });
} else {
  serveStdio(createServer);
  console.error("example-mcp-server running on stdio");
}
```

---

## Обслуживание

### stdio (локальные серверы)

`serveStdio(createServer)` читает запросы на stdin и пишет ответы на stdout. Никогда не пишите в stdout сами: один `console.log` портит поток JSON-RPC. Логируйте через `console.error`.

### Streamable HTTP (удалённые серверы)

`createMcpHandler(createServer)` возвращает обработчик веб-стандарта; `toNodeHandler` адаптирует его к Express:

```typescript
const handler = createMcpHandler(createServer);
const app = createMcpExpressApp();
const nodeHandler = toNodeHandler(handler);
app.all("/mcp", (req, res) => void nodeHandler(req, res, req.body));
app.listen(3000, "127.0.0.1");
```

- Он обслуживает клиентов ревизии протокола 2026-07-28 и более старых клиентов эпохи 2025 из одной фабрики, без сессий для обоих
- `createMcpExpressApp()` устанавливает `express.json()` и проверяет заголовки `Host` и `Origin` при привязке к localhost, что блокирует атаки DNS rebinding. При привязке ко всем интерфейсам назовите хосты, которые обслуживаете: `createMcpExpressApp({ host: "0.0.0.0", allowedHosts: ["mcp.example.com"] })`
- Адаптеры Hono и Fastify: `@modelcontextprotocol/hono` и `@modelcontextprotocol/fastify`
- На runtime веб-стандарта (Cloudflare Workers, Deno, Bun) `export default handler` это вся монтировка; поставьте проверки Host/Origin впереди, как описано в [документации web-standard](https://ts.sdk.modelcontextprotocol.io/v2/serving/web-standard.md)

### Аутентификация

Обработчик не проверяет токены. Для сервера, открытого за пределами localhost, поставьте `requireBearerAuth` перед маршрутом:

```typescript
import { createMcpExpressApp, requireBearerAuth, type OAuthTokenVerifier } from "@modelcontextprotocol/express";
import { OAuthError, OAuthErrorCode, type AuthInfo } from "@modelcontextprotocol/server";

const serverUrl = new URL("https://mcp.example.com/mcp");

const verifier: OAuthTokenVerifier = {
  async verifyAccessToken(token): Promise<AuthInfo> {
    // Replace with JWT verification or token introspection against your authorization server
    const claims = await verifyWithYourAuthServer(token);
    if (!claims) throw new OAuthError(OAuthErrorCode.InvalidToken, "Unknown or expired token");
    return {
      token,
      clientId: claims.clientId,
      scopes: claims.scopes,
      expiresAt: claims.exp, // Required: tokens without an expiry are rejected
      resource: new URL(claims.aud) // Compared with expectedResource below
    };
  }
};

const app = createMcpExpressApp({ host: "0.0.0.0", allowedHosts: ["mcp.example.com"] });
const requireAuth = requireBearerAuth({ verifier, requiredScopes: ["mcp"], expectedResource: serverUrl });
app.all("/mcp", requireAuth, (req, res) => void nodeHandler(req, res, req.body));
```

- `expectedResource` принимает только токены, выпущенные для этого сервера, поэтому токен, предназначенный для другого сервиса, отклоняется
- Проверенный `AuthInfo` доходит до фабрики как `createMcpHandler(({ authInfo }) => ...)` и до обработчиков инструментов как `ctx.http?.authInfo` (undefined на stdio)
- Обслуживание метаданных обнаружения OAuth и scopes по инструментам покрыты примерами [oauth](https://github.com/modelcontextprotocol/typescript-sdk/tree/main/examples/oauth) и [scoped-tools](https://github.com/modelcontextprotocol/typescript-sdk/tree/main/examples/scoped-tools) и [документацией по авторизации](https://ts.sdk.modelcontextprotocol.io/v2/serving/authorization.md)

**Выбор транспорта:** stdio для локальных инструментов, которые хост запускает как подпроцесс; Streamable HTTP для удалённых сервисов и нескольких клиентов.

---

## Ресурсы и промпты

Resources открывают данные только для чтения по URI, который клиентское приложение читает и прикладывает как контекст. Prompts это шаблоны сообщений, которые пользователь вызывает по имени. Tools нужны для всего, что модель должна вызывать, включая операции с побочными эффектами.

```typescript
import { completable, ProtocolError, ProtocolErrorCode, ResourceNotFoundError, ResourceTemplate } from "@modelcontextprotocol/server";

// A resource at a fixed URI
server.registerResource(
  "example-teams",
  "example://teams",
  { title: "Teams", description: "Every team in the Example workspace", mimeType: "application/json" },
  async (uri, ctx) => {
    const teams = await apiRequest<unknown>("teams", {}, ctx.mcpReq.signal);
    return { contents: [{ uri: uri.href, mimeType: "application/json", text: JSON.stringify(teams) }] };
  }
);

// A URI template: the matched variables arrive as the second argument
server.registerResource(
  "example-user",
  new ResourceTemplate("example://users/{userId}", { list: undefined }),
  { title: "User profile", description: "One Example user by ID", mimeType: "application/json" },
  async (uri, { userId }, ctx) => {
    if (!/^U\d+$/.test(String(userId))) {
      throw new ProtocolError(ProtocolErrorCode.InvalidParams, `User IDs look like U123, got "${userId}"`);
    }
    const user = await apiRequest<unknown>(`users/${userId}`, {}, ctx.mcpReq.signal).catch((error: unknown) => {
      // Only a 404 means the resource is missing; a 401, 429, or timeout keeps its own error
      if (error instanceof ApiError && error.status === 404) throw new ResourceNotFoundError(uri.href);
      throw error;
    });
    return { contents: [{ uri: uri.href, mimeType: "application/json", text: JSON.stringify(user) }] };
  }
);

// A prompt; completable() lets clients autocomplete the argument as the user types
const TEAMS = ["engineering", "marketing", "sales"];

server.registerPrompt(
  "example_team_report",
  {
    title: "Team report",
    description: "Summarize who is on a team",
    argsSchema: z.object({
      team: completable(z.string().describe("Team name"), value => TEAMS.filter(team => team.startsWith(value)))
    })
  },
  async ({ team }) => ({
    messages: [
      {
        role: "user",
        content: { type: "text", text: `Use example_search_users to find everyone on the ${team} team, then summarize the team in a short table.` }
      }
    ]
  })
);
```

- Дайте шаблону callback `list`, который возвращает `{ resources: [...] }`, чтобы его экземпляры появлялись в `resources/list`; `{ list: undefined }` оставляет их читаемыми, но не перечисленными
- Если переменная шаблона становится путём файловой системы, разрешите его через `realpath` и отклоните всё вне вашего корня до чтения

## Уведомления

Хэндлы, которые возвращают `registerTool`, `registerResource` и `registerPrompt`, отправляют соответствующее уведомление `list_changed`, когда вы их меняете:

```typescript
const exportTool = server.registerTool(
  "example_export_data",
  { description: "Export workspace data (export-enabled plans only)" },
  async () => ({ content: [{ type: "text", text: "Export started" }] })
);
exportTool.disable(); // Sends notifications/tools/list_changed
exportTool.enable(); // So do enable(), update(), and remove()
```

За `createMcpHandler` у каждого запроса свой экземпляр сервера, поэтому публикуйте изменения через handler: `handler.notify.toolsChanged()`, `handler.notify.resourcesChanged()`. Отправляйте уведомления только когда возможности сервера действительно меняются.

---

## Проверьте свой сервер

Напишите скрипт самопроверки, который запускает собранный сервер, вызывает его инструменты так, как это сделал бы клиент, и завершается с ненулевым кодом при любом сбое. Запускайте его после каждого изменения вместе с `npm run build`; адаптируйте имена инструментов и assertions под свой сервер.

```typescript
/**
 * Self-check: starts the built server over stdio, calls its tools, and exits non-zero on any failure.
 * Run with: npm run build && npm run smoke
 */
import { strict as assert } from "node:assert";
import { Client } from "@modelcontextprotocol/client";
import { getDefaultEnvironment, StdioClientTransport } from "@modelcontextprotocol/client/stdio";

const client = new Client({ name: "smoke-test", version: "1.0.0" });
await client.connect(
  new StdioClientTransport({
    command: "node",
    args: ["dist/index.js"],
    // The child gets only a safe default environment; pass the server's own variables explicitly
    env: { ...getDefaultEnvironment(), EXAMPLE_API_KEY: process.env.EXAMPLE_API_KEY ?? "" }
  })
);

const { tools } = await client.listTools();
assert.deepEqual(tools.map(tool => tool.name).sort(), ["example_get_user", "example_search_users"]);

const search = await client.callTool({
  name: "example_search_users",
  arguments: { query: "john", limit: 5, response_format: "json" }
});
assert.ok(!search.isError, `search failed: ${JSON.stringify(search.content)}`);
const page = search.structuredContent as { users: { id: string }[]; total: number };
assert.ok(Array.isArray(page.users), "search should return a users array");

if (page.users.length > 0) {
  const user = await client.callTool({ name: "example_get_user", arguments: { user_id: page.users[0].id } });
  assert.ok(!user.isError, `get_user failed: ${JSON.stringify(user.content)}`);
}

// Invalid arguments must come back as a tool error the model can read
const invalid = await client.callTool({ name: "example_search_users", arguments: { query: "j" } });
assert.equal(invalid.isError, true, "a one-character query should be rejected");

await client.close();
console.error("Smoke test passed");
```

- Вызывайте инструменты только для чтения с реалистичными аргументами; проверьте, что один невалидный ввод отклоняется
- `StdioClientTransport` даёт дочернему процессу только безопасное окружение по умолчанию (`PATH`, `HOME` и подобное), поэтому передавайте API-ключи и другие настройки в `env`
- Для HTTP-сервера запустите его (`TRANSPORT=http npm start`) и подключитесь через `new StreamableHTTPClientTransport(new URL("http://127.0.0.1:3000/mcp"))` из `@modelcontextprotocol/client`
- Для ручного исследования `npx @modelcontextprotocol/inspector node dist/index.js` открывает интерактивный UI
- Больше паттернов тестирования, включая in-process тесты без подпроцесса: `https://ts.sdk.modelcontextprotocol.io/v2/testing.md`

---

## Дополнительные возможности

Каждый связанный пример это запускаемая пара сервера и клиента из репозитория SDK:

| Чтобы... | См. |
|---|---|
| Сообщать прогресс, отправлять лог-сообщения и обрабатывать отмену в долгоживущих инструментах | [streaming](https://github.com/modelcontextprotocol/typescript-sdk/tree/main/examples/streaming) |
| Запрашивать ввод у пользователя посреди вызова (elicitation) | [elicitation](https://github.com/modelcontextprotocol/typescript-sdk/tree/main/examples/elicitation) |
| Уведомлять подписанных клиентов, когда ресурсы меняются | [subscriptions](https://github.com/modelcontextprotocol/typescript-sdk/tree/main/examples/subscriptions) |
| Добавить вход OAuth (authorization code flow) | [oauth](https://github.com/modelcontextprotocol/typescript-sdk/tree/main/examples/oauth) |
| Принимать machine-to-machine OAuth (client credentials) | [oauth-client-credentials](https://github.com/modelcontextprotocol/typescript-sdk/tree/main/examples/oauth-client-credentials) |
| Требовать разные scopes для разных инструментов | [scoped-tools](https://github.com/modelcontextprotocol/typescript-sdk/tree/main/examples/scoped-tools) |
| Обслуживать на Hono или другом runtime веб-стандарта | [hono](https://github.com/modelcontextprotocol/typescript-sdk/tree/main/examples/hono), [bearer-auth-web](https://github.com/modelcontextprotocol/typescript-sdk/tree/main/examples/bearer-auth-web) |
| Запускать sessionful HTTP-развёртывания эпохи 2025 | [standalone-get](https://github.com/modelcontextprotocol/typescript-sdk/tree/main/examples/standalone-get), [sse-polling](https://github.com/modelcontextprotocol/typescript-sdk/tree/main/examples/sse-polling) |
| Увидеть каждую возможность сервера в одном справочном сервере | [todos-server](https://github.com/modelcontextprotocol/typescript-sdk/tree/main/examples/todos-server) |

---

## Миграция сервера v1

Чтобы перенести существующий сервер `@modelcontextprotocol/sdk` на v2, запустите официальный codemod в корне пакета, затем исправьте то, что он пометит:

```bash
npx @modelcontextprotocol/codemod@latest v1-to-v2 .
grep -rn '@mcp-codemod-error' .   # Spots the codemod could not rewrite safely
npx tsc --noEmit
```

Codemod переписывает импорты, `package.json`, вызовы регистрации и доступ к контексту обработчика. Проверьте, что `zod` оказался на `^4.2.0` или новее, затем запустите форматтер и тесты. Полное руководство: `https://ts.sdk.modelcontextprotocol.io/v2/migration/upgrade-to-v2.md`.

---

## Чеклист качества

### Дизайн инструментов
- [ ] Инструменты обеспечивают полные рабочие процессы, а не просто обёртки эндпоинтов API
- [ ] Имена инструментов в snake_case с префиксом сервиса
- [ ] У каждого инструмента есть `title`, `description`, который говорит, когда его использовать, и корректные `annotations`
- [ ] Входные данные это объектные схемы Zod с ограничениями и текстом `.describe()`; `z.strictObject` там, где неизвестные аргументы должны отклоняться
- [ ] Инструменты списка и поиска пагинируют через `limit` / `offset` и возвращают `next_offset`
- [ ] Ответы остаются под `CHARACTER_LIMIT` за счёт возврата меньшего числа элементов
- [ ] Результаты со `structuredContent` также включают эти данные, сериализованные как текст JSON; `outputSchema` только на инструментах, которые всегда отдают JSON
- [ ] Сообщения об ошибках говорят, что пошло не так и как восстановиться

### Реализация
- [ ] `createServer()` возвращает новый `McpServer` при каждом вызове, всё регистрируется внутри него; общие клиенты живут на уровне модуля
- [ ] Upstream-запросы передают `ctx.mcpReq.signal` и имеют таймаут
- [ ] Строгий TypeScript; нет `any`; upstream-данные проверяются там, где они питают `structuredContent`
- [ ] Ничего не пишет в stdout в сервере stdio
- [ ] HTTP-серверы сохраняют проверку Host/Origin и добавляют bearer auth при открытии за пределами localhost

### Проект
- [ ] `package.json` зависит от `@modelcontextprotocol/server` (не от `@modelcontextprotocol/sdk`) и `zod` `^4.2.0` или новее
- [ ] Нет импортов из `@modelcontextprotocol/sdk/...` или `zod/v3`
- [ ] `bin` указывает на `dist/index.js`, и `src/index.ts` начинается с `#!/usr/bin/env node`

### Проверка
- [ ] `npm run build` завершается без ошибок
- [ ] Скрипт самопроверки проходит против собранного сервера
