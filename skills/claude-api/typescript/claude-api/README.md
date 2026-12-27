# Claude API - TypeScript

| Возможность | Namespace | Ключевые типы / вызов |
|---|---|---|
| User profiles | non-beta | `client.userProfiles.create(...)` / `.retrieve(id)` / `.list()`. Передайте возвращённый id профиля как `user_profile_id` на `client.messages.create`. |

## Установка

```bash
npm install @anthropic-ai/sdk
```

> **Чтение локальных файлов (ESM):** `__dirname` и `__filename` **не определены** в ES-модулях: использование любого из них бросает `ReferenceError: __dirname is not defined` во время выполнения. Для чтения относительно cwd передавайте голый относительный путь (`fs.readFileSync("./sample.png")`). Для путей относительно скрипта получайте каталог из `import.meta.url`: `const here = path.dirname(fileURLToPath(import.meta.url))`. Никогда не пишите `path.join(__dirname, ...)` в ESM-файле `.ts`.

## Инициализация клиента

```typescript
import Anthropic from "@anthropic-ai/sdk";

// Default - resolves credentials from the environment:
// ANTHROPIC_API_KEY, or ANTHROPIC_AUTH_TOKEN, or an `ant auth login` profile.
// Prefer this for local dev; don't hardcode a key.
const client = new Anthropic();

// Explicit API key (only when you must inject a specific key)
const client = new Anthropic({ apiKey: "your-api-key" });

const client = new Anthropic({ defaultHeaders: { "anthropic-workspace-id": "wrkspc_..." } }); // key not scoped to one workspace
```

---

## Базовый запрос Message

```typescript
const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 16000,
  messages: [{ role: "user", content: "What is the capital of France?" }],
});
// response.content is ContentBlock[] - a discriminated union. Narrow by .type
// before accessing .text (TypeScript will error on content[0].text without this).
for (const block of response.content) {
  if (block.type === "text") {
    console.log(block.text);
  }
}
```

---

## System Prompts

```typescript
const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 16000,
  system:
    "You are a helpful coding assistant. Always provide examples in Python.",
  messages: [{ role: "user", content: "How do I read a JSON file?" }],
});
```

### Системные сообщения в середине диалога (зависит от модели)

Для инструкций оператора, которые приходят в середине диалога (переключение режима, внедрённое состояние), добавляйте `{role: "system", ...}` в `messages`, а не правьте верхнеуровневый `system`: это сохраняет закэшированный префикс и несёт полномочия оператора. Сообщение должно идти после user-сообщения (или после `assistant`-сообщения, которое заканчивается использованием server-tool), и должно быть либо последним элементом в `messages`, либо за ним должен следовать ход `assistant`; оно не может быть `messages[0]`. Неподдерживаемые модели возвращают 400 (`role 'system' is not supported on this model`). См. `shared/prompt-caching.md`, когда использовать это, а когда верхнеуровневый `system`.

```typescript
// No beta header needed - use regular client.messages.create.
const response = await client.messages.create({
  model: MODEL_ID, // must support mid-conversation system messages
  max_tokens: 16000,
  system: [
    { type: "text", text: STABLE_SYSTEM, cache_control: { type: "ephemeral" } },
  ],
  messages: [
    ...history,
    { role: "user", content: userMessage },
    { role: "system", content: "Terse mode enabled - keep responses under 40 words." },
  ],
});
```

---

## Vision (изображения)

### URL

```typescript
const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 16000,
  messages: [
    {
      role: "user",
      content: [
        {
          type: "image",
          source: { type: "url", url: "https://example.com/image.png" },
        },
        { type: "text", text: "Describe this image" },
      ],
    },
  ],
});
```

### Base64

```typescript
import fs from "fs";

const imageData = fs.readFileSync("image.png").toString("base64");

const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 16000,
  messages: [
    {
      role: "user",
      content: [
        {
          type: "image",
          source: { type: "base64", media_type: "image/png", data: imageData },
        },
        { type: "text", text: "What's in this image?" },
      ],
    },
  ],
});
```

---

## Prompt Caching

**Кэширование это совпадение префикса**: любое изменение байта в любом месте префикса инвалидирует всё после него. Паттерны размещения, архитектурные рекомендации (замороженный system prompt, детерминированный порядок инструментов, куда класть изменчивое содержимое) и чеклист аудита тихих инвалидаторов: читайте `shared/prompt-caching.md`.

### Автоматическое кэширование (рекомендуется)

Используйте верхнеуровневый `cache_control`, чтобы автоматически кэшировать последний кэшируемый блок в запросе:

```typescript
const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 16000,
  cache_control: { type: "ephemeral" }, // auto-caches the last cacheable block
  system: "You are an expert on this large document...",
  messages: [{ role: "user", content: "Summarize the key points" }],
});
```

### Ручное управление кэшем

Для тонкой настройки добавляйте `cache_control` к конкретным блокам содержимого:

```typescript
const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 16000,
  system: [
    {
      type: "text",
      text: "You are an expert on this large document...",
      cache_control: { type: "ephemeral" }, // default TTL is 5 minutes
    },
  ],
  messages: [{ role: "user", content: "Summarize the key points" }],
});

// With explicit TTL (time-to-live)
const response2 = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 16000,
  system: [
    {
      type: "text",
      text: "You are an expert on this large document...",
      cache_control: { type: "ephemeral", ttl: "1h" }, // 1 hour TTL
    },
  ],
  messages: [{ role: "user", content: "Summarize the key points" }],
});
```

### Проверка попаданий в кэш

```typescript
console.log(response.usage.cache_creation_input_tokens); // tokens written to cache (~1.25x cost)
console.log(response.usage.cache_read_input_tokens);     // tokens served from cache (~0.1x cost)
console.log(response.usage.input_tokens);                // uncached tokens (full cost)
```

Если `cache_read_input_tokens` равен нулю при повторных запросах с одинаковым префиксом, работает тихий инвалидатор: `Date.now()` или UUID в system prompt, недетерминированный порядок ключей или меняющийся набор инструментов. Полная таблица аудита: в `shared/prompt-caching.md`.

---

## Extended Thinking

> **Fable / Mythos 5/5.1/5.2, Opus 4.6+ и Sonnet 4.6+:** используйте adaptive thinking. `budget_tokens` убран на Fable / Mythos 5/5.1/5.2, Opus 4.7+ и Sonnet 5+ (400, если отправлен); устарел на Opus 4.6 и Sonnet 4.6.
> **Claude Opus 5.6, Claude Sonnet 5.6, Claude Opus 5.5:** thinking всегда включён: опустите `thinking` (или отправьте `{ type: "adaptive" }`, что эквивалентно); `{ type: "disabled" }` возвращает 400 на любом effort, как и thinking budget. Управляйте глубиной через `output_config.effort`: на этих моделях значение по умолчанию `medium`, тогда как Claude Opus 5 по умолчанию использует `high`.
> **Claude Opus 5:** thinking включён по умолчанию: если опустить `thinking`, запускается adaptive (`{ type: "adaptive" }` эквивалентен), в отличие от Opus 4.8/4.7, где опускание означало отсутствие thinking. `{ type: "disabled" }` принимается только при effort `high` или ниже; сочетание с `xhigh`/`max` возвращает 400.
> **Claude Haiku 5.5:** только adaptive thinking, включён по умолчанию; `budget_tokens` возвращает 400.
> **Более старые модели:** используйте `thinking: {type: "enabled", budget_tokens: N}` (должно быть < `max_tokens`, минимум 1024).

```typescript
// Fable / Mythos 5/5.1/5.2 / Opus 4.6+: adaptive thinking (recommended)
const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 16000,
  thinking: { type: "adaptive", display: "summarized" }, // display opt-in: default is omitted (empty thinking text) on Fable 5/5.1/5.2, Mythos 5/5.1/5.2, Opus 4.7+, and Sonnet 5+
  output_config: { effort: "high" }, // low | medium | high | xhigh | max
  messages: [
    { role: "user", content: "What is 27 * 453?" },
  ],
});

for (const block of response.content) {
  if (block.type === "thinking") {
    console.log("Thinking:", block.thinking);
  } else if (block.type === "text") {
    console.log("Response:", block.text);
  }
}
```

---

## Обработка ошибок

Используйте типизированные классы исключений SDK: никогда не проверяйте сообщения об ошибках сопоставлением строк:

```typescript
import Anthropic from "@anthropic-ai/sdk";

try {
  const response = await client.messages.create({...});
} catch (error) {
  if (error instanceof Anthropic.BadRequestError) {
    console.error("Bad request:", error.message);
  } else if (error instanceof Anthropic.AuthenticationError) {
    console.error("Invalid API key");
  } else if (error instanceof Anthropic.RateLimitError) {
    console.error("Rate limited - retry later");
  } else if (error instanceof Anthropic.APIError) {
    console.error(`API error ${error.status}:`, error.message);
  }
}
```

Все классы расширяют `Anthropic.APIError` с типизированным полем `status`. Проверяйте от самого специфичного к наименее специфичному. Полный справочник кодов ошибок: [shared/error-codes.md](../../shared/error-codes.md).

---

## Многоходовые диалоги

API не хранит состояние: каждый раз отправляйте полную историю диалога (если вы не используете message thread: `shared/message-threads.md`). Используйте `Anthropic.MessageParam[]` для типизации массива сообщений:

```typescript
const messages: Anthropic.MessageParam[] = [
  { role: "user", content: "My name is Alice." },
  { role: "assistant", content: "Hello Alice! Nice to meet you." },
  { role: "user", content: "What's my name?" },
];

const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 16000,
  messages: messages,
});
```

**Правила:**

- Подряд идущие сообщения с одной ролью допустимы: API объединяет их в один ход
- Первое сообщение должно быть `user`
- Используйте типы SDK (`Anthropic.MessageParam`, `Anthropic.Message`, `Anthropic.Tool` и т.д.) для всех структур данных API: не переопределяйте эквивалентные интерфейсы

---

### Compaction (длинные диалоги)

> **Beta, Fable / Mythos 5/5.1/5.2, Opus 4.6+ и Sonnet 4.6+.** Когда входные токены достигают порога compaction (по умолчанию 150K), compaction автоматически суммирует более ранний контекст на стороне сервера. API возвращает блок `compaction`; его нужно передавать обратно в последующих запросах: добавляйте `response.content`, а не только текст.

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();
const messages: Anthropic.Beta.BetaMessageParam[] = [];

async function chat(userMessage: string): Promise<string> {
  messages.push({ role: "user", content: userMessage });

  const response = await client.beta.messages.create({
    betas: ["compact-2026-01-12"],
    model: "claude-opus-5-6",
    max_tokens: 16000,
    messages,
    context_management: {
      edits: [{ type: "compact_20260112" }],
    },
  });

  // Append full content - compaction blocks must be preserved
  messages.push({ role: "assistant", content: response.content });

  const textBlock = response.content.find(
    (b): b is Anthropic.Beta.BetaTextBlock => b.type === "text",
  );
  return textBlock?.text ?? "";
}

// Compaction triggers automatically when context grows large
console.log(await chat("Help me build a Python web scraper"));
console.log(await chat("Add support for JavaScript-rendered pages"));
console.log(await chat("Now add rate limiting and error handling"));
```

---

## Stop Reasons

Поле `stop_reason` в ответе указывает, почему модель остановила генерацию:

| Значение           | Смысл                                                         |
| --------------- | --------------------------------------------------------------- |
| `end_turn`      | Claude естественно закончил ответ                          |
| `max_tokens`    | Достигнут лимит `max_tokens`: увеличьте его или используйте streaming       |
| `stop_sequence` | Достигнута пользовательская stop sequence                                      |
| `tool_use`      | Claude хочет вызвать инструмент: выполните его и продолжите           |
| `pause_turn`    | Модель приостановилась и может быть продолжена (агентные потоки)                 |
| `refusal`       | Claude отказал по соображениям безопасности: проверьте `stop_details`        |
| `schema_enforcement_failed` | Вывод так и не совпал со схемой: отбросьте его, инструменты не запускайте |

### Структурированные Stop Details

Когда `stop_reason` равен `"refusal"`, ответ включает объект `stop_details` со структурированной информацией об отказе:

```typescript
if (response.stop_reason === "refusal" && response.stop_details) {
  console.log(`Category: ${response.stop_details.category}`); // e.g. "cyber", "bio", "reasoning_extraction", "frontier_llm", or null - see docs for the full set
  console.log(`Explanation: ${response.stop_details.explanation}`);
}
```

### Refusal Fallbacks (Claude Fable 5.2): по умолчанию включайте явно

Fallbacks являются **opt-in**: без них отказанный запрос просто останавливается. По умолчанию включайте серверный параметр `fallbacks` в код `claude-fable-5-2`: при отказе по политике API заново выполняет тот же запрос на fallback-модели внутри того же вызова. Отказ в середине потока тарифицируется по обычным ставкам, а спасение тарифицируется по собственным ставкам fallback-модели, с автоматической переоценкой кэша; про отказ до любого вывода см. [How refusals are billed](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback#how-refusals-are-billed).

```typescript
const response = await client.beta.messages.create({
  model: "claude-fable-5-2",
  max_tokens: 16000,
  betas: ["server-side-fallback-2026-07-01"],
  fallbacks: [{ model: "claude-opus-4-8" }],
  messages: [{ role: "user", content: "..." }],
});

// Switch points: one fallback block per model that ran and declined this turn
for (const block of response.content) {
  if (block.type === "fallback") {
    console.log(`${block.from.model} declined; ${block.to.model} continued`);
  }
}

// Served-by signal - covers sticky turns, which carry no fallback block.
// Pair with stop_reason: the fallback model can itself refuse.
const fallbackRan = (response.usage.iterations ?? []).some(
  (entry) => entry.type === "fallback_message",
);
if (fallbackRan && response.stop_reason !== "refusal") {
  console.log(`Served by ${response.model}`);
}
```

`stop_reason: "refusal"` на итоговом ответе означает, что отказала вся цепочка. Эта форма массива принимает `server-side-fallback-2026-06-01` или `-2026-07-01`; скалярная форма `fallbacks: "default"` требует `-2026-07-01` (см. `shared/model-migration.md` -> Migrating to Claude Opus 5 -> New API features). Любое другое значение `server-side-fallback-*` возвращает 400. Batches API отклоняет этот параметр. Он недоступен на Amazon Bedrock, Vertex AI и Microsoft Foundry, и документация не указывает его для Claude Platform on AWS: регистрируйте там на клиенте клиентский `betaRefusalFallbackMiddleware`. Полная семантика (sticky routing, биллинг, streaming, эхо fallback-ходов обратно): `shared/model-migration.md` -> Migrating to Claude Fable 5.1 -> `refusal` stop reason.

---

## Стратегии оптимизации стоимости

### 1. Используйте Prompt Caching для повторяющегося контекста

```typescript
// Automatic caching (simplest - caches the last cacheable block)
const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 16000,
  cache_control: { type: "ephemeral" },
  system: largeDocumentText, // e.g., 50KB of context
  messages: [{ role: "user", content: "Summarize the key points" }],
});

// First request: full cost
// Subsequent requests: ~90% cheaper for cached portion
```

### 2. Считайте токены до запросов

```typescript
const countResponse = await client.messages.countTokens({
  model: "claude-opus-5-6",
  messages: messages,
  system: system,
});

const estimatedInputCost = countResponse.input_tokens * 0.000004; // $4/1M tokens
console.log(`Estimated input cost: $${estimatedInputCost.toFixed(4)}`);
```
