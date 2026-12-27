# Managed Agents - TypeScript

> **Биндинги, которых нет здесь:** этот README покрывает самые частые потоки managed-agents для TypeScript. Если нужен класс, метод, пространство имён, поле или поведение, которого здесь нет, загрузите репозиторий TypeScript SDK **или нужную страницу документации** из `shared/live-sources.md`, а не угадывайте. Не экстраполируйте из форм cURL или SDK другого языка.

> **Агенты постоянные: создайте один раз, ссылайтесь по ID.** Сохраните ID агента, который вернул `agents.create`, и передавайте его в каждый последующий `sessions.create`; не вызывайте `agents.create` на пути запроса. **Рекомендуется:** определяйте агентов и окружения как файлы под контролем версий, синхронизируемые через `ant apply`: см. `shared/anthropic-cli.md` (URL живой документации в `shared/live-sources.md`). CLI владеет control plane (create/update); ваш код владеет data plane (сессии с сохранённым ID). Примеры ниже показывают создание в коде на случай, когда нужно программно провижинить; в продакшене вызов create принадлежит setup, а не пути запроса.

## Установка

```bash
npm install @anthropic-ai/sdk
```

## Инициализация клиента

```typescript
import Anthropic from "@anthropic-ai/sdk";

// Default - resolves credentials from the environment:
// ANTHROPIC_API_KEY, or ANTHROPIC_AUTH_TOKEN, or an `ant auth login` profile.
// Prefer this for local dev; don't hardcode a key.
const client = new Anthropic();

// Explicit API key (only when you must inject a specific key)
const client = new Anthropic({ apiKey: "your-api-key" });
```

---

## Создать Environment

```typescript
const environment = await client.beta.environments.create(
  {
    name: "my-dev-env",
    config: {
      type: "cloud",
      networking: { type: "limited", allow_package_managers: true, allow_mcp_servers: true },
    },
  },
);
console.log(environment.id); // env_...
```

---

## Создать Agent (обязательный первый шаг)

> Предупреждение: **сессии нужен уже существующий агент.** `model`/`system`/`tools` задаются на объекте агента; сессия может переопределить их только для этой сессии формой `agent_with_overrides` у `agent` (`shared/managed-agents-core.md` § Override agent configuration for a session). Всегда начинайте с `agents.create()`: сессия принимает `agent: agent.id` или `agent: { type: "agent", id: agent.id, version: agent.version }`.

### Минимальный

Примеры на этой странице выключают оба web-инструмента. Задайте `enabled` в true на `web_fetch` / `web_search` только когда задача в том виде, как описана, нуждается в вебе (универсальная или открытая задача остаётся выключенной; скажите пользователю, как включить): см. `shared/managed-agents-tools.md` § Agent Toolset. Они также задают политику разрешений `auto`, при которой вызов может приостановиться для вашего одобрения: на это отвечает цикл событий в разделе Stream Events. Когда никто не смотрит за запуском, отвечайте `deny`; никогда не отвечайте `allow` на каждый приостановленный вызов.

```typescript
// 1. Create the agent (reusable, versioned)
const agent = await client.beta.agents.create(
  {
    name: "Coding Assistant",
    model: "claude-opus-5-6",
    tools: [
      {
        type: "agent_toolset_20260401",
        default_config: { enabled: true, permission_policy: { type: "auto" } },
        configs: [
          { name: "web_fetch", enabled: false },
          { name: "web_search", enabled: false },
        ],
      },
    ],
  },
);

// 2. Start a session
const session = await client.beta.sessions.create(
  {
    agent: { type: "agent", id: agent.id, version: agent.version },
    environment_id: environment.id,
    async_tools: { type: "enabled" },
  },
);
console.log(session.id, session.status);
console.log(`Trace: https://platform.claude.com/workspaces/default/agents/sessions/${session.id}`); // swap 'default' for your workspace ID if the API key is not in the Default workspace
```

### С system prompt и пользовательскими инструментами

```typescript
const agent = await client.beta.agents.create(
  {
    name: "Code Reviewer",
    model: "claude-opus-5-6",
    system: "You are a senior code reviewer.",
    tools: [
      {
        type: "agent_toolset_20260401",
        default_config: { enabled: true, permission_policy: { type: "auto" } },
        configs: [
          { name: "web_fetch", enabled: false },
          { name: "web_search", enabled: false },
        ],
      },
      {
        type: "custom",
        name: "run_tests",
        description: "Run the test suite",
        input_schema: {
          type: "object",
          properties: {
            test_path: { type: "string", description: "Path to test file" },
          },
          required: ["test_path"],
        },
        permission_policy: { type: "auto" },
      },
    ],
  },
);

const session = await client.beta.sessions.create(
  {
    agent: { type: "agent", id: agent.id, version: agent.version },
    environment_id: environment.id,
    async_tools: { type: "enabled" },
    title: "Code review session",
    resources: [
      {
        type: "github_repository",
        url: "https://github.com/owner/repo",
        mount_path: "/workspace/repo",
        authorization_token: process.env.GITHUB_TOKEN,
        checkout: { type: "branch", name: "main" },
      },
    ],
  },
);
```

---

## Отправить User Message

```typescript
await client.beta.sessions.events.send(
  session.id,
  {
    events: [
      {
        type: "user.message",
        content: [{ type: "text", text: "Review the auth module" }],
      },
    ],
  },
);
```

> Совет: **Stream-first:** открывайте поток *до* отправки сообщения. Поток доставляет только события, которые происходят после его открытия. См. [Steering Patterns](../../shared/managed-agents-events.md#steering-patterns).

---

## Задать Outcome (кикофф по умолчанию для одного результата)

Когда задача сессии это один проверяемый результат (артефакт, отчёт, PR), начинайте с `user.define_outcome`, а не `user.message`: harness оценивает каждую итерацию по вашей рубрике, и агент правит, пока не пройдёт. Отправляйте одно или другое, никогда оба. Справочник событий и рекомендации по написанию рубрик: см. [Outcomes](../../shared/managed-agents-outcomes.md). Задача ниже читает живые цены, поэтому её агенту нужны `web_search` и `web_fetch` с `enabled: true`. При созданной выше сети `limited` эти инструменты достигают только хостов в `allowed_hosts`, а если список пуст, они не возвращают ни страницу, ни результат поиска: перечислите там сайты, которые читает задача (перечисленный хост также открыт для песочницы). Когда сайты нельзя перечислить заранее, другой режим это `unrestricted`, который даёт всей песочнице полный исходящий доступ, а не только web-инструментам: предложите его пользователю с этим предупреждением, не выбирайте за него, и если он возьмёт, держите секреты и чувствительные файлы вне песочницы (см. [Environments](../../shared/managed-agents-environments.md)).

```typescript
const STARTER_RUBRIC = `# Report rubric - starter, tune the criteria
- Output is a single \`report.md\` in /mnt/session/outputs/
- Every claim cites a source URL
- Includes a summary table with one row per competitor
- Prices are current as of the run date and each row says where it was read from
- No placeholder text, TODOs, or empty sections remain
`;

await client.beta.sessions.events.send(
  session.id,
  {
    events: [
      {
        type: "user.define_outcome",
        description: "Write a competitor-pricing report as report.md",
        rubric: { type: "text", content: STARTER_RUBRIC },
        max_iterations: 5, // optional; default 3, max 20
      },
    ],
  },
);
```

---

## Stream Events (SSE)

Поток может упасть или закончиться без ошибки до конца хода, поэтому переподключайтесь, пока не прочитаете статус, который заканчивает ход (`shared/managed-agents-client-patterns.md` Pattern 1).

```typescript
// Stream-first: open stream, then send while stream is live
const stream = await client.beta.sessions.events.stream(session.id);
await client.beta.sessions.events.send(session.id, {
  events: [{ type: "user.message", content: [{ type: "text", text: "..." }] }],
});

loop: for await (const event of stream) {
  switch (event.type) {
    case "agent.message":
      for (const block of event.content) {
        if (block.type === "text") {
          process.stdout.write(block.text);
        }
      }
      break;
    case "agent.custom_tool_use":
      // Custom tool invocation
      console.log(`\nCustom tool call: ${event.name}`);
      console.log(`Input: ${JSON.stringify(event.input)}`);
      // evaluated_permission decides whether you run it (full loop below)
      break;
    case "agent.tool_use":
    case "agent.mcp_tool_use":
      if (event.evaluated_permission === "ask") {
        // Paused for your decision (always_ask, or auto with no determination)
        await client.beta.sessions.events.send(session.id, {
          events: [
            {
              type: "user.tool_confirmation",
              tool_use_id: event.id,
              // you write approve(): ask a person or apply your own rule; deny when unattended
              result: (await approve(event)) ? "allow" : "deny",
            },
          ],
        });
      }
      break;
    case "session.status_idle":
      console.log("\n--- Agent idle ---");
      if (event.stop_reason.type !== "requires_action") break loop; // requires_action: waiting on you, keep streaming
      break;
    case "session.status_terminated":
      console.log("\n--- Session terminated ---");
      break loop;
  }
}
```

---

## Запуск пользовательских инструментов через Session Tool Runner

SDK сам запускает разрешённые вызовы пользовательских инструментов, отправляет их результаты и переподключается. Он не отправляет подтверждения и не показывает сообщения агента, поэтому запускайте его рядом со своим циклом событий. Здесь это `followSession`, который вы пишете по Stream Events выше. Он отправляет `user.message` и должен переподключаться, пока ход не закончится (`shared/managed-agents-client-patterns.md` Pattern 1), потому что runner останавливается, когда он возвращается. **Расширьте его ветку `ask` на `agent.custom_tool_use`**, а запуск инструмента оставьте runner.

Используйте последний SDK: более старый runner может запустить отклонённый вызов. Ограничения и когда писать цикл самим: см. `shared/managed-agents-tools.md` -> Custom Tools.

```typescript
import { betaZodTool } from "@anthropic-ai/sdk/helpers/beta/zod";
import { z } from "zod/v4";

const runTests = betaZodTool({
  name: "run_tests", // named as on the agent
  description: "Run the test suite",
  inputSchema: z.object({ test_path: z.string() }),
  run: async () => "All 42 tests passed.",
});

// maxIdleMs: 0 means no idle timeout.
const runner = client.beta.sessions.events.toolRunner(session.id, { tools: [runTests], maxIdleMs: 0 });
async function runTools() {
  for await (const call of runner) if (call.isError) console.error(`${call.name} failed`);
}
const stop = new AbortController(); // followSession passes the signal to its requests
try {
  await Promise.all([runTools(), followSession(stop.signal).finally(() => runner.abort())]);
} finally {
  stop.abort();
}
```

---

## Передать результат пользовательского инструмента

```typescript
await client.beta.sessions.events.send(
  session.id,
  {
    events: [
      {
        type: "user.custom_tool_result",
        custom_tool_use_id: "sevt_abc123",
        content: [{ type: "text", text: "All 42 tests passed." }],
      },
    ],
  },
);
```

---

## Опрашивать Events

```typescript
const events = await client.beta.sessions.events.list(
  session.id,
);
for (const event of events.data) {
  console.log(`${event.type}: ${event.id}`);
}
```

---

## Полный streaming-цикл с пользовательскими инструментами

Этот пример обрабатывает каждый вызов пользовательского инструмента по его `evaluated_permission`. Вы пишете `callTool(name, input)` и `approvedByUser(name, input)`. Открывайте поток до отправки `user.message`.

```typescript
const stream = await client.beta.sessions.events.stream(session.id);

loop: for await (const event of stream) {
  switch (event.type) {
    case "agent.custom_tool_use":
      switch (event.evaluated_permission) {
        case "allow": {
          await client.beta.sessions.events.send(session.id, {
            events: [
              {
                type: "user.custom_tool_result",
                custom_tool_use_id: event.id,
                content: [{ type: "text", text: await callTool(event.name, event.input) }]
              }
            ]
          });
          break;
        }
        case "ask": {
          const approved = await approvedByUser(event.name, event.input);
          await client.beta.sessions.events.send(session.id, {
            events: [
              {
                type: "user.tool_confirmation",
                tool_use_id: event.id,
                result: approved ? "allow" : "deny"
              }
            ]
          });
          if (approved) {
            await client.beta.sessions.events.send(session.id, {
              events: [
                {
                  type: "user.custom_tool_result",
                  custom_tool_use_id: event.id,
                  content: [{ type: "text", text: await callTool(event.name, event.input) }]
                }
              ]
            });
          }
          break;
        }
      }
      // On deny, do nothing: the server answers the call itself.
      break;
    case "session.status_idle":
      if (event.stop_reason.type !== "requires_action") {
        break loop;
      }
      break;
  }
}
```

Этот пример не обрабатывает обрывы потоков или перезапуски и останавливается при ошибке инструмента или неудачной отправке. Если interrupt закрывает вызов до старта инструмента, например пока кто-то его одобряет, инструмент всё равно выполняется. Эталонный цикл ниже обрабатывает всё это. Для встроенных и MCP-инструментов добавьте ветку `ask` из Stream Events выше.

---

## Эталон: цикл пользовательских инструментов

Начните с этого цикла для клиента, на который опираются реальные пользователи, если вызов может требовать одобрения или длиться больше 325 секунд. Он хранит состояние каждого вызова из собственных событий сессии, поэтому может переподключиться или перезапуститься, отвечает на вызовы параллельно и повторяет неудачные отправки. Он берёт первое обработанное `user.tool_confirmation` для вызова как решение, кто бы его ни отправил, поэтому другой клиент или более ранний запуск этого процесса может одобрить, а allow закрывает ещё открытый запрос. Скрипт, который может использовать API-ключ, access token Claude API или облачные учётные данные self-hosted worker, может так одобрить собственный вызов, поэтому держите их вне его досягаемости (`shared/managed-agents-async-tools.md` -> Scripts can answer calls too). Если не можете, запишите ответ пользователя до отправки и запускайте вызов `ask` только если эта запись его разрешает. Инструмент, который работал, когда процесс умер, запускается снова, поэтому делайте инструменты безопасными к повтору.

Здесь `callTool` и `approvedByUser` также принимают `AbortSignal` и должны останавливаться, когда он abort. Циклу нужен `@anthropic-ai/sdk` 1.19.0 или новее, первая версия с политиками разрешений на пользовательских инструментах. Отправьте `user.message` до запуска цикла. При старте цикл читает историю и сразу заканчивается, если последний ход там уже завершён.

```typescript
import { setTimeout as sleep } from "node:timers/promises";

const sessions = client.withOptions({ maxRetries: 10 }).beta.sessions;

type ToolCall =
  | Anthropic.Beta.Sessions.BetaManagedAgentsAgentCustomToolUseEvent
  | Anthropic.Beta.Sessions.BetaManagedAgentsAgentToolUseEvent
  | Anthropic.Beta.Sessions.BetaManagedAgentsAgentMCPToolUseEvent;

const seen = new Set<string>();
const calls = new Map<string, ToolCall>();
const states = new Map<string, string>();
const tasks = new Map<string, AbortController>();
let done = false;

async function send(
  event: Anthropic.Beta.Sessions.BetaManagedAgentsEventParams,
  signal: AbortSignal
) {
  while (true) {
    try {
      await sessions.events.send(session.id, { events: [event] }, { signal });
      return;
    } catch (error) {
      if (signal.aborted || !(error instanceof Anthropic.APIError)) throw error;
      const status = error.status ?? 500;
      if (status === 401 || status === 403) throw error;
      if (status < 500 && ![408, 409, 429].includes(status)) {
        // A retry can't change this answer. For example, the session was archived.
        console.log(`Send refused, so dropping it: ${error}`);
        return;
      }
      console.log(`Send failed, retrying in 10 seconds: ${error}`);
      await sleep(10_000, undefined, { signal });
    }
  }
}

async function confirm(call: ToolCall, signal: AbortSignal) {
  const approved = await approvedByUser(call.name, call.input, signal);
  await send(
    {
      type: "user.tool_confirmation",
      tool_use_id: call.id,
      result: approved ? "allow" : "deny"
    },
    signal
  );
}

async function run(call: ToolCall, signal: AbortSignal) {
  let text: string;
  let isError = false;
  try {
    text = await callTool(call.name, call.input, signal);
  } catch (error) {
    text = `Tool failed: ${error}`;
    isError = true;
  }
  await send(
    {
      type: "user.custom_tool_result",
      custom_tool_use_id: call.id,
      content: [{ type: "text", text: text || "(no output)" }],
      is_error: isError
    },
    signal
  );
}

function track(event: Anthropic.Beta.Sessions.BetaManagedAgentsStreamSessionEvents) {
  if (!("id" in event) || seen.has(event.id)) return;
  if (event.processed_at) {
    seen.add(event.id);
  } else if (event.type === "user.tool_confirmation") {
    // This confirmation is only queued, and the server can still drop it.
    return;
  }
  switch (event.type) {
    case "agent.custom_tool_use":
    case "agent.tool_use":
    case "agent.mcp_tool_use":
      calls.set(event.id, event);
      break;
    case "user.tool_confirmation":
      if (!states.has(event.tool_use_id)) states.set(event.tool_use_id, event.result);
      break;
    case "user.custom_tool_result":
      states.set(event.custom_tool_use_id, "closed");
      break;
    case "agent.tool_result":
      states.set(event.tool_use_id, "closed");
      break;
    case "agent.mcp_tool_result":
      states.set(event.mcp_tool_use_id, "closed");
      break;
    case "session.thread_status_idle":
      if (event.stop_reason.type !== "requires_action") dropThread(event.session_thread_id);
      break;
    case "session.thread_status_terminated":
      dropThread(event.session_thread_id);
      break;
    case "session.status_idle":
      done = event.stop_reason.type !== "requires_action";
      if (done) calls.clear();
      break;
    case "session.status_running":
    case "user.message":
    case "user.define_outcome":
      done = false;
      break;
    case "session.status_terminated":
    case "session.deleted":
      calls.clear();
      break;
  }
}

// When the server closes a subagent's call, this stream can show only the thread's status.
function dropThread(threadId: string) {
  for (const call of calls.values()) {
    if (call.session_thread_id === threadId) calls.delete(call.id);
  }
}

function nextStep(call: ToolCall) {
  const state = states.get(call.id) ?? call.evaluated_permission;
  if (state === "ask") return confirm;
  if (call.type !== "agent.custom_tool_use" || state === "deny" || state === "closed") return;
  if (state === "allow") return run;
  return () => Promise.reject(new Error(`Not running ${call.id}: its permission is ${state}`));
}

function updateTasks() {
  const steps = new Map<string, (signal: AbortSignal) => Promise<void>>();
  for (const call of calls.values()) {
    const step = nextStep(call);
    if (step) steps.set(`${step.name} ${call.id}`, (signal) => step(call, signal));
  }
  for (const [key, task] of tasks) {
    if (!steps.has(key)) task.abort();
  }
  for (const [key, start] of steps) {
    if (tasks.has(key)) continue;
    const task = new AbortController();
    tasks.set(key, task);
    start(task.signal).catch((error) => {
      if (task.signal.aborted) return;
      console.error(error);
      process.exit(1);
    });
  }
}

while (true) {
  let stream;
  try {
    // Open the stream before listing history, so no event falls between them.
    stream = await sessions.events.stream(session.id);
    if ((await sessions.retrieve(session.id)).status === "terminated") break;
    // Rebuild from the whole history, so nothing depends on what an earlier stream delivered.
    seen.clear();
    calls.clear();
    states.clear();
    done = false;
    for await (const event of sessions.events.list(session.id)) track(event);
    updateTasks();
    if (done) break;
    try {
      for await (const event of stream) {
        track(event);
        updateTasks();
        if (done) break;
      }
    } catch (error) {
      // Some runtimes raise their own error when an open stream times out, so every failure here reconnects.
      console.log(`Stream failed, reconnecting: ${error}`);
    }
  } catch (error) {
    if (!(error instanceof Anthropic.APIError)) throw error;
    const status = error.status ?? 500;
    if (status < 500 && ![408, 409, 429].includes(status)) throw error;
    console.log(`Connecting failed, retrying: ${error}`);
  } finally {
    stream?.controller.abort();
  }
  await sleep(1000);
}
for (const task of tasks.values()) task.abort();
```

---

## Загрузить файл

```typescript
import fs from "fs";

const file = await client.beta.files.upload({
  file: fs.createReadStream("data.csv"),
});

// Use in a session
const session = await client.beta.sessions.create(
  {
    agent: { type: "agent", id: agent.id, version: agent.version },
    environment_id: environment.id,
    async_tools: { type: "enabled" },
    resources: [{ type: "file", file_id: file.id, mount_path: "/data.csv" }],
  },
);
```

---

## Список и скачивание файлов сессии

Получите список файлов, которые агент записал в `/mnt/session/outputs/` во время сессии, затем скачайте их.

```typescript
import fs from "fs";

const outDir = `session_files/${session.id}`;
fs.mkdirSync(outDir, { recursive: true });

// List files associated with a session
const files = await client.beta.files.list({
  scope_id: session.id,
  betas: ["managed-agents-2026-04-01"],
});
for (const f of files.data) {
  if (!f.downloadable) continue; // the list also holds the files you mounted
  const resp = await client.beta.files.download(f.id);
  const buffer = Buffer.from(await resp.arrayBuffer());
  // f.filename is untrusted, so don't use it as a path
  const outPath = `${outDir}/${f.id}`;
  fs.writeFileSync(outPath, buffer);
  console.log(`Saved ${f.filename} to ${outPath}`);
}
```

> Совет: между `session.status_idle` и появлением выходных файлов в `files.list` есть короткая задержка индексации (~1-3 с). Повторите один-два раза, если список пуст.

---

## Управление сессией

```typescript
// Get session details
const session = await client.beta.sessions.retrieve("sesn_011CZxAbc123Def456");
console.log(session.status, session.usage);

// List sessions
const sessions = await client.beta.sessions.list();

// Delete a session
await client.beta.sessions.delete("sesn_011CZxAbc123Def456");

// Archive a session
await client.beta.sessions.archive("sesn_011CZxAbc123Def456");
```

---

## Интеграция MCP Server

```typescript
// Agent declares MCP server (no auth here - auth goes in a vault)
const agent = await client.beta.agents.create({
  name: "MCP Agent",
  model: "claude-opus-5-6",
  mcp_servers: [
    { type: "url", name: "my-tools", url: "https://my-mcp-server.example.com/sse" },
  ],
  tools: [
    {
      type: "agent_toolset_20260401",
      default_config: { enabled: true, permission_policy: { type: "auto" } },
      configs: [
        { name: "web_fetch", enabled: false },
        { name: "web_search", enabled: false },
      ],
    },
    { type: "mcp_toolset", mcp_server_name: "my-tools" },
  ],
});

// Session attaches vault(s) containing credentials for those MCP server URLs
const session = await client.beta.sessions.create({
  agent: agent.id,
  environment_id: environment.id,
  async_tools: { type: "enabled" },
  vault_ids: [vault.id],
});
```

Создание vault и добавление учётных данных: см. `shared/managed-agents-tools.md` §Vaults.
