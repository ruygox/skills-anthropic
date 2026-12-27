# Message Batches API - TypeScript

Batches API (`POST /v1/messages/batches`) обрабатывает запросы Messages API асинхронно по 50% стандартных цен.

## Ключевые факты

- До 100 000 запросов или 256 МБ на один batch
- Большинство batch завершаются в течение 1 часа; максимум 24 часа
- Результаты доступны 29 дней после создания
- Снижение стоимости на 50% за всё использование токенов
- Большинство возможностей Messages API поддерживаются (vision, tools, caching и т.д.); batch-запрос не может задать `stream`, `speed`, `fallbacks` или `max_tokens: 0`, а также использовать async-инструменты (инструмент wait или `status` на `tool_result`)

---

## Создать Batch

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const messageBatch = await client.messages.batches.create({
  requests: [
    {
      custom_id: "request-1",
      params: {
        model: "claude-opus-5-6",
        max_tokens: 16000,
        messages: [
          { role: "user", content: "Summarize climate change impacts" },
        ],
      },
    },
    {
      custom_id: "request-2",
      params: {
        model: "claude-opus-5-6",
        max_tokens: 16000,
        messages: [
          { role: "user", content: "Explain quantum computing basics" },
        ],
      },
    },
  ],
});

console.log(`Batch ID: ${messageBatch.id}`);
console.log(`Status: ${messageBatch.processing_status}`);
```

---

## Опрашивать до завершения

```typescript
let batch;
while (true) {
  batch = await client.messages.batches.retrieve(messageBatch.id);
  if (batch.processing_status === "ended") break;
  console.log(
    `Status: ${batch.processing_status}, processing: ${batch.request_counts.processing}`,
  );
  await new Promise((resolve) => setTimeout(resolve, 60_000));
}

console.log("Batch complete!");
console.log(`Succeeded: ${batch.request_counts.succeeded}`);
console.log(`Errored: ${batch.request_counts.errored}`);
```

---

## Получить результаты

```typescript
for await (const result of await client.messages.batches.results(
  messageBatch.id,
)) {
  switch (result.result.type) {
    case "succeeded":
      for (const block of result.result.message.content) {
        if (block.type === "text") {
          console.log(`[${result.custom_id}] ${block.text.slice(0, 100)}`);
        }
      }
      break;
    case "errored": {
      const apiError = result.result.error.error;
      if (apiError.type === "invalid_request_error") {
        console.log(`[${result.custom_id}] Validation error - fix and retry`);
      } else {
        console.log(`[${result.custom_id}] Server error - safe to retry`);
      }
      break;
    }
    case "canceled":
      console.log(`[${result.custom_id}] Canceled`);
      break;
    case "expired":
      console.log(`[${result.custom_id}] Expired - resubmit`);
      break;
  }
}
```

---

## Отменить Batch

```typescript
const cancelled = await client.messages.batches.cancel(messageBatch.id);
console.log(`Status: ${cancelled.processing_status}`); // "canceling"
```
