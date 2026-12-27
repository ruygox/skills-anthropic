# Streaming - TypeScript

## Быстрый старт

```typescript
const stream = client.messages.stream({
  model: "claude-opus-5-6",
  max_tokens: 64000,
  messages: [{ role: "user", content: "Write a story" }],
});

for await (const event of stream) {
  if (
    event.type === "content_block_delta" &&
    event.delta.type === "text_delta"
  ) {
    process.stdout.write(event.delta.text);
  }
}
```

---

## Обработка разных типов содержимого

> **Fable / Mythos 5/5.1/5.2 / Opus 4.6+ / Sonnet 4.6+:** используйте `thinking: {type: "adaptive"}`. На Opus 5+ и Sonnet 5+ adaptive также получается, если полностью опустить `thinking` (Claude Opus 5.6, Claude Sonnet 5.6 и Claude Opus 5.5 не принимают другую настройку: и `disabled`, и `budget_tokens` дают 400). На более старых моделях используйте `thinking: {type: "enabled", budget_tokens: N}`. На Claude Opus 5.6 и Claude Sonnet 5.6 сводка приходит только когда заканчивается соответствующий блок thinking.

```typescript
const stream = client.messages.stream({
  model: "claude-opus-5-6",
  max_tokens: 64000,
  thinking: { type: "adaptive", display: "summarized" }, // display opt-in: default is omitted (empty thinking text) on Fable 5/5.1/5.2, Mythos 5/5.1/5.2, Opus 4.7+, and Sonnet 5+
  messages: [{ role: "user", content: "Analyze this problem" }],
});

for await (const event of stream) {
  switch (event.type) {
    case "content_block_start":
      switch (event.content_block.type) {
        case "thinking":
          console.log("\n[Thinking...]");
          break;
        case "text":
          console.log("\n[Response:]");
          break;
      }
      break;
    case "content_block_delta":
      switch (event.delta.type) {
        case "thinking_delta":
          process.stdout.write(event.delta.thinking);
          break;
        case "text_delta":
          process.stdout.write(event.delta.text);
          break;
      }
      break;
  }
}
```

---

## Streaming с Tool Use (Tool Runner)

Используйте tool runner с `stream: true`. Внешний цикл итерирует итерации tool runner (сообщения), внутренний обрабатывает события потока. Задайте `eager_input_streaming: true` на инструменте: без этого API буферизует каждый параметр входа инструмента, и `input_json_delta` приходит одним всплеском в конце (правило по умолчанию: `shared/tool-use-concepts.md` -> Eager input streaming). До `@anthropic-ai/sdk` 0.136.0 разворачивайте это на возвращённый инструмент: `{ ...betaZodTool({...}), eager_input_streaming: true }`. На 0.136.0 и новее передавайте это как опцию:

```typescript
import Anthropic from "@anthropic-ai/sdk";
import { betaZodTool } from "@anthropic-ai/sdk/helpers/beta/zod";
import { z } from "zod";

const client = new Anthropic();

const getWeather = betaZodTool({
  name: "get_weather",
  description: "Get current weather for a location",
  inputSchema: z.object({
    location: z.string().describe("City and state, e.g., San Francisco, CA"),
  }),
  run: async ({ location }) => `72°F and sunny in ${location}`,
  eager_input_streaming: true, // stream tool input as it is generated
});

let runner = client.beta.messages.toolRunner({
  model: "claude-opus-5-6",
  max_tokens: 64000,
  tools: [getWeather],
  messages: [
    { role: "user", content: "What's the weather in Paris and London?" },
  ],
  stream: true,
});

// With eager input streaming the SDK parses each tool input when its block
// closes. The runner validates it against the Zod schema and never calls
// run() on input that fails; JSON it cannot parse at all rejects the
// iteration. Re-issue for that case and for a connection dropped mid-stream,
// which isn't an APIError either - API errors are rethrown - with a cap on
// consecutive failures. A consumed runner cannot be iterated again,
// so the retry builds a new one from runner.params, which holds the
// conversation so far (the failed turn was never appended), so completed
// tool calls are not re-run.
//
// Check stop_reason after each turn (max_tokens with a tool_use, refusal,
// schema_enforcement_failed); releases before 0.121.0 run that turn's tools anyway.
class TruncatedToolInput extends Error {}

for (let attempt = 0; ; attempt++) {
  try {
    // Outer loop: each tool runner iteration
    for await (const messageStream of runner) {
      // Inner loop: stream events for this iteration
      for await (const event of messageStream) {
        switch (event.type) {
          case "content_block_delta":
            switch (event.delta.type) {
              case "text_delta":
                process.stdout.write(event.delta.text);
                break;
              case "input_json_delta":
                // Tool input fragment - arrives immediately with eager streaming
                process.stdout.write(event.delta.partial_json);
                break;
            }
            break;
        }
      }
      const message = await messageStream.finalMessage();
      attempt = 0; // the turn completed; the cap is on consecutive failures
      // A truncated tool input can still pass schema validation, so stop
      // before the runner executes it; a refusal can cut a tool_use off
      // mid-input, so never run that turn's tools. From 0.121.0 the runner
      // resumes pause_turn itself: see tool-use.md -> Server tools.
      const hasToolUse = message.content.some((b) => b.type === "tool_use");
      if (message.stop_reason === "refusal") break;
      // After a fallback, an end_turn can still hold the refused model's call.
      if (hasToolUse && message.stop_reason === "end_turn") break;
      if (hasToolUse && message.stop_reason !== "tool_use" && message.stop_reason !== "pause_turn") {
        throw new TruncatedToolInput(`tool input cut off by ${message.stop_reason}`);
      }
      if ((message.stop_reason as string) === "schema_enforcement_failed") {
        throw new TruncatedToolInput("output never matched the schema");
      }
      // max_tokens on a plain text answer just ends the loop with the
      // truncated text; the runner returns it as the final message.
    }
    break;
  } catch (err) {
    if (err instanceof Anthropic.APIError || err instanceof TruncatedToolInput || attempt >= 2) {
      throw err;
    }
    console.error("tool input unparseable or connection dropped, re-issuing the turn");
    runner = client.beta.messages.toolRunner({ ...runner.params });
  }
}
```

С `betaZodTool` runner валидирует каждый вход инструмента по схеме Zod до вызова `run` (инструмент JSON-Schema через `betaTool()` во время выполнения не валидируется: валидируйте внутри `run`), что ловит некорректный вход (отсутствующие или неверные по типу поля), который пропустил терпимый парсер; JSON, который он совсем не может разобрать, отклоняет цикл `for await`, поэтому оберните его, пробрасывайте ошибки API и перевыпускайте новым runner, собранным из `runner.params`, с лимитом подряд идущих сбоев: блок `tool_use` так и не завершился, поэтому нет `tool_use_id`, на который можно ответить результатом `is_error`. Проверяйте `stop_reason` каждого хода после `finalMessage()`: останавливайтесь на всём, кроме `tool_use` или `pause_turn`, когда ход несёт вызов инструмента (обрезанный вход может пройти валидацию схемы, а выпуски до 0.121.0 всё равно запускают инструменты этого хода; обрезанный текстовый ответ просто возвращается), и останавливайтесь на `refusal` или `schema_enforcement_failed` (`shared/tool-use-concepts.md` -> Eager input streaming). Начиная с 0.121.0 runner сам возобновляет `pause_turn` (`tool-use.md` -> Server tools with the tool runner).

---

## Получение итогового сообщения

```typescript
const stream = client.messages.stream({
  model: "claude-opus-5-6",
  max_tokens: 64000,
  messages: [{ role: "user", content: "Hello" }],
});

for await (const event of stream) {
  // Process events...
}

const finalMessage = await stream.finalMessage();
console.log(`Tokens used: ${finalMessage.usage.output_tokens}`);
```

---

## Streaming в браузер

SDK может ретранслировать поток, поэтому свой wire-формат не нужен. На сервере верните `new Response(stream.toReadableStream())`. В браузере `MessageStream.fromReadableStream(res.body!)` (из `@anthropic-ai/sdk/lib/MessageStream`) даёт `.on("text")` и `finalMessage()`, без API-ключа. Это пересылает каждое событие, включая thinking и вызовы инструментов; если пользователи не должны их видеть, отправляйте только текст.

---

## Типы событий потока

| Тип события            | Описание                 | Когда срабатывает                     |
| --------------------- | --------------------------- | --------------------------------- |
| `message_start`       | Содержит метаданные сообщения   | Один раз в начале             |
| `content_block_start` | Начало нового блока содержимого | Когда начинается блок text/tool_use |
| `content_block_delta` | Инкрементальное обновление содержимого  | Для каждого токена/фрагмента              |
| `content_block_stop`  | Блок содержимого завершён      | Когда блок заканчивается             |
| `message_delta`       | Обновления на уровне сообщения       | Содержит `stop_reason`, usage     |
| `message_stop`        | Сообщение завершено            | Один раз в конце                   |

## Лучшие практики

1. **Всегда сбрасывайте вывод**: используйте `process.stdout.write()` для немедленного показа
2. **Обрабатывайте частичные ответы**: если поток прерван, содержимое может быть неполным
3. **Отслеживайте использование токенов**: событие `message_delta` содержит информацию об использовании
4. **Используйте `finalMessage()`**: получайте полный объект `Anthropic.Message` даже при streaming. Не оборачивайте события `.on()` в `new Promise()`: `finalMessage()` сам обрабатывает все состояния завершения/ошибки/прерывания
5. **Буферизуйте для веб-UI**: рассмотрите буферизацию нескольких токенов перед отрисовкой, чтобы избежать лишних обновлений DOM
6. **Используйте `stream.on("text", ...)` для дельт**: событие `text` даёт только строку дельты, проще, чем вручную фильтровать события `content_block_delta`
7. **Для агентных циклов со streaming**: см. раздел [Streaming Manual Loop](./tool-use.md#streaming-manual-loop) в tool-use.md о сочетании `stream()` + `finalMessage()` с циклом tool-use

## Сырой формат SSE

Если используете сырой HTTP (не SDK), поток возвращает Server-Sent Events:

```
event: message_start
data: {"type":"message_start","message":{"id":"msg_...","type":"message",...}}

event: content_block_start
data: {"type":"content_block_start","index":0,"content_block":{"type":"text","text":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"Hello"}}

event: content_block_stop
data: {"type":"content_block_stop","index":0}

event: message_delta
data: {"type":"message_delta","delta":{"stop_reason":"end_turn"},"usage":{"output_tokens":12}}

event: message_stop
data: {"type":"message_stop"}
```
