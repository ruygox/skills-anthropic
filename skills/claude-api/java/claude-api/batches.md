# Message Batches API - Java

Batches API (`POST /v1/messages/batches`) обрабатывает запросы Messages API асинхронно по 50% стандартных цен.

## Ключевые факты

- До 100 000 запросов или 256 МБ на один batch
- Большинство batch завершаются в течение 1 часа; максимум 24 часа
- Результаты доступны 29 дней после создания
- Большинство возможностей Messages API работают (vision, tools, caching и т.д.); batch-запрос не может задать `stream`, `speed`, `fallbacks` или `max_tokens: 0`, даже если у builder есть такой метод, и не может использовать async-инструменты (инструмент wait или `status` на `tool_result`)
- Результаты приходят в любом порядке: сопоставляйте по `customId()`, никогда по позиции

---

## Создать Batch

`Request.Builder.params(...)` принимает только `BatchCreateParams.Request.Params`, а не `MessageCreateParams`. У его builder те же методы (`.model()`, `.maxTokens()`, `.addUserMessage()`, `.addTool()`).

```java
import com.anthropic.models.messages.batches.BatchCreateParams;
import com.anthropic.models.messages.batches.MessageBatch;

MessageBatch batch = client.messages().batches().create(BatchCreateParams.builder()
    .addRequest(BatchCreateParams.Request.builder()
        .customId("request-1")
        .params(BatchCreateParams.Request.Params.builder()
            .model("claude-opus-5-6")
            .maxTokens(16000L)
            .addUserMessage("Summarize climate change impacts")
            .build())
        .build())
    .build());

System.out.println(batch.id() + " " + batch.processingStatus());
```

---

## Опрашивать до завершения

`processingStatus()` возвращает класс, а не Java enum, поэтому сравнивайте через `equals`.

```java
while (!batch.processingStatus().equals(MessageBatch.ProcessingStatus.ENDED)) {
    Thread.sleep(60_000);
    batch = client.messages().batches().retrieve(batch.id());
}
System.out.println("Succeeded: " + batch.requestCounts().succeeded());
```

---

## Получить результаты

```java
import com.anthropic.core.http.StreamResponse;
import com.anthropic.models.messages.batches.MessageBatchIndividualResponse;

try (StreamResponse<MessageBatchIndividualResponse> results =
        client.messages().batches().resultsStreaming(batch.id())) {
    results.stream().forEach(response -> {
        String id = response.customId();
        response.result().succeeded().ifPresent(ok ->
            ok.message().content().forEach(block ->
                block.text().ifPresent(text -> System.out.println(id + ": " + text.text()))));
        response.result().errored().ifPresent(failed ->
            System.out.println(id + ": " + failed.error().error()));
        response.result().canceled().ifPresent(canceled -> System.out.println(id + ": canceled"));
        response.result().expired().ifPresent(expired -> System.out.println(id + ": expired - resubmit"));
    });
}
```

---

## Отменить и получить список

```java
MessageBatch canceled = client.messages().batches().cancel(batch.id());
System.out.println(canceled.processingStatus()); // canceling

client.messages().batches().list().autoPager().forEach(b -> System.out.println(b.id()));
```

---

## Beta-возможности в Batch

Batch, которому нужна beta-возможность, идёт через `client.beta().messages().batches()`. Классы params сохраняют имена в `com.anthropic.models.beta.messages.batches` (`BatchCreateParams`, `BatchResultsParams`), поэтому импортируйте тот, что соответствует пути клиента, а классы результатов получают префикс `Beta` (`BetaMessageBatch`, `BetaMessageBatchIndividualResponse`). `.addBeta(...)` ставится на внешний builder `BatchCreateParams`, а не на `Request.Params`. Например, `.addBeta("output-300k-2026-03-24")` поднимает потолок `max_tokens` до 300 000 для batch на поддерживаемых моделях (не Claude Opus 5.6 и не Claude Sonnet 5.6).
