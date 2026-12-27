# Claude API - Rust

> **Примечание:** Rust SDK в beta, поэтому минорный выпуск (0.1 на 0.2) может изменить его интерфейс. Для всего, чего нет на этих страницах Rust, например таймаутов, загрузите `https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/rust.md`. После установки crate его исходники лежат в `~/.cargo/registry/src/`: `api.md` перечисляет каждый метод, а в `examples/` есть полные программы.

У SDK нет некоторых помощников, которые рекомендует остальная часть этого skill:

| Нет в Rust SDK | Используйте вместо |
|---|---|
| Tool runner | Ручной цикл в `rust/claude-api/tool-use.md` |
| Refusal fallback middleware | Серверный `fallbacks` (ниже). На платформе без него сами повторяйте на fallback-модели |
| MCP helpers | MCP connector, или объявите инструменты сервера как свои |

## Установка

Нужен Rust 1.94.1 или новее и компилятор C. SDK только async.

```bash
cargo add anthropic
cargo add tokio --features macros,rt-multi-thread
```

Для Admin API также выполните `cargo add anthropic --features admin`.

Официальный SDK начинается с `anthropic` 0.1.0. Версии 0.0.x это community crate с другим интерфейсом. Если `cargo add` выбирает 0.0.x, toolchain или `rust-version` проекта слишком старые: выполните `cargo remove anthropic` и добавьте снова после обновления.

---

## Базовый запрос Message

```rust
use anthropic::Client;
use anthropic::types::messages::{MessageCreateParams, MessageParam};

#[tokio::main]
async fn main() -> anthropic::Result<()> {
    let client = Client::from_env()?;

    let params = MessageCreateParams::new(
        "claude-opus-5-6",
        [MessageParam::user("What is the capital of France?")],
        16000, // max_tokens
    );
    let message = client.messages().create(&params).await?;
    println!("{}", message.text());
    Ok(())
}
```

Остальные примеры Rust используют `client`, `params`, `message` и импорты из этой программы.

- Где этот skill говорит использовать клиент без аргументов, используйте `Client::from_env()`. `Client::new(key)` принимает явный ключ. Соберите один клиент и клонируйте его.
- У каждого необязательного поля есть setter с тем же именем, например `params.system("Be brief.")`. У типов с несколькими обязательными полями есть `builder()` и `build()`. Литералы структур не компилируются.
- Чтобы передать `Option` в setter nullable-поля, импортируйте `anthropic::OptionExt` и вызовите `.or_unset()` (`None` опускает поле) или `.or_null()` (`None` отправляет `null`, что часто очищает сохранённое значение).
- Чтобы продолжить диалог: `params.add_message(message).add_message(MessageParam::user("..."))`. Не добавляйте ответ, который пуст, отказан или обрезан на вызове инструмента.
- Чтобы посчитать токены: `client.messages().count_tokens(MessageCountTokensParams::from(&params))`.
- SDK кодирует изображения и PDF в base64: `MessageParam::user([ImageBlockParam::from_bytes(bytes, Base64ImageSourceMediaType::Png).into(), ContentBlockParam::text("...")])`. Для PDF используйте `DocumentBlockParam::from_pdf_bytes(bytes)`.
- Ожидание вызова `list()` даёт одну страницу. Чтобы SDK получил их все, вызовите `.auto_pager()` вместо `.await` и крутите цикл на `try_next().await?`.
- Для тестов у SDK есть mock (`cargo add --dev anthropic --features test-util`). Создайте `let api = anthropic::transport::mock::MockHttpClient::new()`, поставьте ответ в очередь через `api.push_message(Message::mock("Hi"))` и передайте `api.client()` в свой код.
- Если ключ не привязан к одному workspace, задайте `.workspace_id("wrkspc_...")` на params каждого запроса или соберите клиент через `anthropic::ClientBuilder::from_env().default_header("anthropic-workspace-id", id).build()?` (Admin API отклоняет этот заголовок).

---

## Extended Thinking

Настройки, которые принимает каждая модель, см. Thinking & Effort в `SKILL.md`.

```rust
use anthropic::types::messages::{
    ContentBlock, EffortLevel, OutputConfig, ThinkingConfigAdaptive, ThinkingDisplayMode,
};

let params = params
    .thinking(ThinkingConfigAdaptive::new().display(ThinkingDisplayMode::Summarized))
    .output_config(OutputConfig::new().effort(EffortLevel::High));
let message = client.messages().create(params).await?;

for block in &message.content {
    match block {
        ContentBlock::Thinking(block) => println!("Thinking: {}", block.thinking),
        ContentBlock::Text(block) => println!("Response: {}", block.text),
        _ => {} // always required: the API can add variants
    }
}
```

---

## Prompt Caching

Где ставить точки разрыва, см. `shared/prompt-caching.md`.

```rust
use anthropic::types::messages::{CacheControl, TextBlockParam};

let system = TextBlockParam::new(long_system_prompt).cache_control(CacheControl::ephemeral());
let message = client.messages().create(params.system([system])).await?;
println!("Read from cache: {:?}", message.usage.cache_read_input_tokens);
```

`params.cache_control(CacheControl::ephemeral())` кэширует до последнего кэшируемого блока. Для TTL 1 час передайте `CacheControlEphemeral::new().ttl(CacheControlEphemeralTtl::OneHour)`.

---

## Stop Details

```rust
use anthropic::types::messages::StopReason;

match message.stop_reason {
    Some(StopReason::Refusal) => eprintln!("Refused: {:?}", message.stop_details),
    Some(StopReason::MaxTokens) => eprintln!("Cut off: raise max_tokens"),
    _ => println!("{}", message.text()),
}
```

---

## Beta-возможности

`client.beta().messages()` принимает типы в `anthropic::types::beta::messages`. У большинства есть префикс `Beta`, но у `MessageCreateParams` его нет, поэтому импортируйте его оттуда, а не из `types::messages`. Задание beta-поля не добавляет его заголовок: вызовите `add_beta()`.

### Refusal Fallbacks

```rust
use anthropic::types::beta::messages::{BetaFallbacksParam, BetaMessageParam, MessageCreateParams};

let params = MessageCreateParams::new("claude-opus-5-6", [BetaMessageParam::user("Hello")], 16000)
    .add_beta("server-side-fallback-2026-07-01")
    .fallbacks(BetaFallbacksParam::Default);
let message = client.beta().messages().create(params).await?;
```

Thinking и вызовы инструментов перед блоком `fallback` (`block.kind() == "fallback"`) пришли от модели, которая отказала. Удалите их из `message.content` до вызова `tool_uses()` или `add_message()`, и сохраните блок `fallback` (`shared/model-migration.md` -> Echoing fallback turns back).

### Compaction

```rust
use anthropic::types::beta::messages::{
    BetaCompact20260112Edit, BetaContextManagementConfig, BetaMessageParam, MessageCreateParams,
};

let mut params = MessageCreateParams::new("claude-opus-5-6", [BetaMessageParam::user("Hello")], 16000)
    .add_beta("compact-2026-01-12")
    .context_management(BetaContextManagementConfig::new().add_edit(BetaCompact20260112Edit::new()));
let message = client.beta().messages().create(&params).await?;
params = params.add_message(message); // keeps compaction blocks, unlike message.text()
```

---

## Обработка ошибок

SDK сам повторяет неудачные запросы. Сопоставляйте вариант и `kind()`, никогда текст сообщения.

```rust
use anthropic::{ApiErrorKind, CallError};

match client.messages().create(params).await {
    Ok(message) => println!("{}", message.text()),
    Err(CallError::Api(error)) if error.kind() == ApiErrorKind::RateLimit => {
        eprintln!("Rate limited: {error}");
    }
    Err(CallError::Timeout(error)) => eprintln!("Timed out: {error}"),
    Err(error) => return Err(error.into()),
}
```

Для конкретного сбоя проверяйте код ошибки API, например `error.error_code() == Some(&anthropic::error::ErrorCode::EnforcedSpendLimitReached)`.

---

## Облачные платформы

У каждой поддерживаемой платформы есть Cargo feature и свой клиент в `anthropic::platforms`. Страница документации выше их перечисляет, а `src/platforms/<module>/mod.rs` crate показывает настройку каждой. Например, после `cargo add anthropic --features bedrock` используйте `anthropic::platforms::bedrock_mantle::ClientBuilder::from_env().region("us-east-1").build()?`. Модели только на `bedrock-runtime`, такие как Claude Opus 5.6, вместо этого нуждаются в модуле `bedrock`.

- Начинайте с `Client::from_env()` или `ClientBuilder::from_env()` платформы, которые находят учётные данные AWS или Google по умолчанию. `Client::builder()` ничего не ищет.
- Для Claude 4.6 и ранее на Amazon Bedrock нет более старого выпуска Rust, который можно закрепить. Добавьте к вызову `.header("anthropic-version", "bedrock-2023-05-31")` (`"2023-06-01"` с `bedrock_mantle`).
