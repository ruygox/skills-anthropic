# Streaming - Rust

Вызовите `accumulate()` до `.await`, чтобы поток также собирал итоговое сообщение.

```rust
use std::io::Write;

let params = params.max_tokens(64000);
let mut stream = client.messages().create_stream(params).accumulate().await?;
while let Some(event) = stream.try_next().await? {
    if let Some(text) = event.text_delta() {
        print!("{text}");
        std::io::stdout().flush()?;
    }
}
let message = stream.final_message().await?;
println!("\n{} output tokens", message.usage.output_tokens);
```

- Если нужно только полное сообщение, пропустите цикл и вызовите `final_message()`.
- Стримьте, когда `max_tokens` выше 21 333: при таймауте по умолчанию `create()` падает ещё до отправки.
- SDK не повторяет поток после его начала. Ошибка API посередине потока это `anthropic::StreamError::Event`, у которого есть `kind()`.
