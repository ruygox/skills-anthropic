# Streaming - Java

## Streaming

`MessageAccumulator` собирает итоговое сообщение (содержимое, вызовы инструментов, stop reason и usage) из событий, поэтому не склеивайте дельты сами. С `client.beta().messages()` используйте `BetaMessageAccumulator`.

```java
import com.anthropic.core.http.StreamResponse;
import com.anthropic.helpers.MessageAccumulator;
import com.anthropic.models.messages.Message;
import com.anthropic.models.messages.RawMessageStreamEvent;

MessageCreateParams params = MessageCreateParams.builder()
    .model("claude-opus-5-6")
    .maxTokens(64000L)
    .addUserMessage("Write a haiku")
    .build();

MessageAccumulator accumulator = MessageAccumulator.create();
try (StreamResponse<RawMessageStreamEvent> streamResponse = client.messages().createStreaming(params)) {
    streamResponse.stream()
        .peek(accumulator::accumulate)
        .flatMap(event -> event.contentBlockDelta().stream())
        .flatMap(deltaEvent -> deltaEvent.delta().text().stream())
        .forEach(textDelta -> System.out.print(textDelta.text()));
}
Message message = accumulator.message(); // throws unless the stream was read to its end
```

- Вход инструмента, который обрезан или не является валидным JSON, возвращается как `{}`, поэтому проверяйте `stopReason()` и вход до запуска инструмента.
- Для structured output `accumulator.message(BookList.class)` даёт типизированное сообщение.
- Tool runner тоже стримит: `toolRunner.streaming()` выдаёт один `StreamResponse` за ход и всё равно запускает инструменты. Он пропускает вызов, который обрезал `max_tokens`, но запускает вызов с невалидным JSON, поэтому проверяйте вход внутри инструмента.

---
