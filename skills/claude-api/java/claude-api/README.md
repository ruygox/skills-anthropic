# Claude API - Java

> **Примечание:** Java SDK поддерживает Claude API и beta tool use с аннотированными классами. Agent SDK для Java пока недоступен.

## Справочник пакетов

Типы организованы по пакетам. Если нужного класса нет в примере ниже, сначала найдите его по этой таблице: не блокируйтесь на загрузке исходников SDK из сети.

| Префикс `import` | Содержимое |
|---|---|
| `com.anthropic.client` / `com.anthropic.client.okhttp` | `AnthropicClient`, `AnthropicOkHttpClient` |
| `com.anthropic.models.messages` | не-beta типы запроса/ответа: `MessageCreateParams`, `Model`, `Message`, `TextBlockParam`, `ContentBlockParam`, `ToolUseBlockParam`, `ToolResultBlockParam`, `CacheControlEphemeral`, `Tool*` (например `ToolBash20250124`, `ToolTextEditor20250728`), `StopReason`, `StructuredMessage*` |
| `com.anthropic.models.messages.batches` | Batch API: `BatchCreateParams`, `MessageBatch`, `BatchResultsParams`, `MessageBatchIndividualResponse` (см. `batches.md`) |
| `com.anthropic.models.beta` | `AnthropicBeta` (константы beta-флагов) |
| `com.anthropic.models.beta.messages` | типы beta-endpoint: `MessageCreateParams`, `BetaMessage`, `BetaStopReason`, `BetaContextManagementConfig`, `BetaMcpToolset`, `BetaRequestMcpServerUrlDefinition`, `BetaTool*` |
| `com.anthropic.core` | `JsonValue`, `JsonField`, `JsonSchemaLocalValidation`, `com.anthropic.core.http.StreamResponse` |
| `com.anthropic.errors` | типизированные исключения: `AnthropicServiceException`, `RateLimitException`, `NotFoundException` и т.д. (см. `shared/error-codes.md`) |

`client.messages()` использует `com.anthropic.models.messages.*`; `client.beta().messages()` использует `com.anthropic.models.beta.messages.*`. Оба пакета определяют `MessageCreateParams`: импортируйте тот, что соответствует пути клиента, который вы вызываете.

### Ключевые типы по возможностям

Пишите по этой таблице, а не по `javap`/инспекции jar. Столбец Endpoint говорит, использовать `client.messages()` или `client.beta().messages()`.

| Возможность | Endpoint | Ключевые Java-типы / вызовы builder |
|---|---|---|
| User profiles | non-beta | `client.userProfiles().create(...)` / `.retrieve(id)` / `.list()`. Передайте возвращённый id профиля через `.userProfileId(id)` на `MessageCreateParams`. |
| Agent Skills | non-beta | `ContainerParams`, `SkillParams`, `CodeExecutionTool20260521`. Скачайте вывод через `client.files().download(fileId)`. |
| Cache diagnostics | non-beta | `.diagnostics(DiagnosticsParam.builder().previousMessageId((String) null).build())` на первом ходу (без приведения вызов неоднозначен), затем `.previousMessageId(previous.id())`. Пометьте кэшируемый блок через `CacheControlEphemeral` |
| Context editing | beta | `.contextManagement(BetaContextManagementConfig.builder()...)`. Стратегия edit это `BetaClearToolUses20250919Edit` (или `BetaClearThinking20251015Edit`); её trigger это `BetaInputTokensTrigger`, который собирается отдельно и передаётся в builder edit: на builder edit нет прямого сокращения `.inputTokensTrigger(N)`. Запустите `javap` по классам edit и trigger, чтобы узнать точные имена setter. |
| Generated files | non-beta | `block.bashCodeExecutionToolResult()`, затем `r.content().bashCodeExecutionResultBlock()`, затем `.content()`, каждый с `.fileId()`. Также проверьте `block.codeExecutionToolResult()`; пример в `tool-use.md` |
| MCP connector | beta | `.addMcpServer(...)` плюс `.addTool(BetaMcpToolset.builder().mcpServerName(...).build())`; пример в `tool-use.md` |
| Memory tool | non-beta | `.addTool(MemoryTool20250818.builder().build())` из `com.anthropic.models.messages` |
| Programmatic tool calling | non-beta | `CodeExecutionTool20260120`, `Tool`, `ContentBlockParam`. На инструменте: `.addAllowedCaller(Tool.AllowedCaller.CODE_EXECUTION_20260120)`. На следующем запросе: `.container(response.container().get().id())` |
| Reading tool input | non-beta | У `ToolUseBlock` и `ServerToolUseBlock` нет `.input()`: используйте `._input().convert(Map.class)`, или `.convert(MyInput.class)`, где `MyInput` это record или имеет `@JsonProperty` на полях. У beta `BetaToolUseBlock` есть `.input(MyInput.class)` |
| Strict tool use | non-beta | `Tool`, `Tool.InputSchema` |
| Task budgets | beta | `.outputConfig(BetaOutputConfig.builder().taskBudget(BetaTokenTaskBudget.builder()...))` |
| Tool search | non-beta | `.addTool(ToolSearchToolRegex20251119.builder().type(ToolSearchToolRegex20251119.Type.TOOL_SEARCH_TOOL_REGEX_20251119).build())` из `com.anthropic.models.messages` |
| Web search | non-beta | `WebSearchTool20260318` из `com.anthropic.models.messages`: вариант с динамической фильтрацией (модели Claude 4.6 и новее, включая Fable и Mythos). Для более старых моделей, Vertex или развёртываний Foundry на Azure используйте `WebSearchTool20250305` |

### Как находить имена типов и членов

Если нужного класса или метода builder нет в таблицах выше, `jar tf <anthropic-java-core jar> | grep -i <term>` или `javap -classpath <jar> com.anthropic.models....` достаточно быстры, чтобы найти имена. **Не компилируйте и не запускайте отдельную программу reflection**, чтобы перечислить члены: первая сборка достаточно медленная, чтобы во многих средах уйти в фон, и вы застрянете в цикле опроса. Пишите скрипт с найденными именами и дайте ошибке компилятора (`cannot find symbol`) указать на неверный член.

## Установка

Maven:

```xml
<dependency>
    <groupId>com.anthropic</groupId>
    <artifactId>anthropic-java</artifactId>
    <version>3.24.0</version>
</dependency>
```

Gradle:

```groovy
implementation("com.anthropic:anthropic-java:3.24.0")
```

Для облачной платформы добавьте соответствующий артефакт рядом с `anthropic-java`, той же версии: `anthropic-java-vertex`, `anthropic-java-bedrock`, `anthropic-java-foundry`, `anthropic-java-aws` для Claude Platform on AWS, или `anthropic-java-google-cloud` (beta) для Claude Models on Google Cloud (Anthropic managed). `GoogleCredentials` находится в `com.google.auth.oauth2`.

## Инициализация клиента

```java
import com.anthropic.client.AnthropicClient;
import com.anthropic.client.okhttp.AnthropicOkHttpClient;

// Default - resolves credentials from the environment:
// ANTHROPIC_API_KEY, or ANTHROPIC_AUTH_TOKEN, or an `ant auth login` profile.
// Prefer this for local dev; don't hardcode a key.
AnthropicClient client = AnthropicOkHttpClient.fromEnv();

// Explicit API key (only when you must inject a specific key)
AnthropicClient client = AnthropicOkHttpClient.builder()
    .apiKey("your-api-key")
    .build();

// Key not scoped to one workspace
AnthropicClient client = AnthropicOkHttpClient.builder()
    .fromEnv()
    .putHeader("anthropic-workspace-id", "wrkspc_...")
    .build();
```

---

## Базовый запрос Message

```java
import com.anthropic.models.messages.MessageCreateParams;
import com.anthropic.models.messages.Message;

MessageCreateParams params = MessageCreateParams.builder()
    .model("claude-opus-5-6")  // .model(String) overload - works for every model id; typed Model.* constants lag model launches
    .maxTokens(16000L)
    .addUserMessage("What is the capital of France?")
    .build();

Message response = client.messages().create(params);
response.content().stream()
    .flatMap(block -> block.text().stream())
    .forEach(textBlock -> System.out.println(textBlock.text()));
```

---

## Thinking

**Adaptive thinking это рекомендуемый режим для моделей Claude 4.6+.** Claude динамически решает, когда и сколько думать. У builder есть прямая перегрузка `.thinking(ThinkingConfigAdaptive)`: ручная обёртка union не нужна.

> **Fable / Mythos 5/5.1/5.2, Opus 4.6+ и Sonnet 4.6+:** используйте adaptive thinking (ниже). `ThinkingConfigEnabled.builder().budgetTokens(N)` убран на Fable / Mythos 5/5.1/5.2, Opus 4.7+ и Sonnet 5+ (400, если отправлен); устарел на Opus 4.6 и Sonnet 4.6.
> **Claude Opus 5.6, Claude Sonnet 5.6, Claude Opus 5.5:** thinking всегда включён: опустите `.thinking(...)` (или отправьте `ThinkingConfigAdaptive`, что эквивалентно); `ThinkingConfigDisabled` возвращает 400 на любом effort, как и thinking budget. Управляйте глубиной через `.outputConfig(OutputConfig.builder().effort(...))`: на этих моделях значение по умолчанию `medium`, тогда как Claude Opus 5 по умолчанию использует `high`.
> **Claude Opus 5:** thinking включён по умолчанию: если опустить `.thinking(...)`, запускается adaptive (`ThinkingConfigAdaptive` эквивалентен), в отличие от Opus 4.8/4.7, где опускание означало отсутствие thinking. `ThinkingConfigDisabled` принимается только при effort `HIGH` или ниже; сочетание с `XHIGH`/`MAX` возвращает 400.
> **Более старые модели:** используйте `.thinking(ThinkingConfigEnabled.builder().budgetTokens(N).build())` (бюджет должен быть < `maxTokens`, минимум 1024).

```java
import com.anthropic.models.messages.ContentBlock;
import com.anthropic.models.messages.MessageCreateParams;
import com.anthropic.models.messages.ThinkingConfigAdaptive;

MessageCreateParams params = MessageCreateParams.builder()
    .model("claude-opus-5-6")
    .maxTokens(16000L)
    // display opt-in: default is omitted (empty thinking text) on Fable 5/5.1/5.2, Mythos 5/5.1/5.2, Opus 4.7+, and Sonnet 5+
    .thinking(ThinkingConfigAdaptive.builder().display(ThinkingConfigAdaptive.Display.SUMMARIZED).build())
    .addUserMessage("What is 27 * 453?")
    .build();

for (ContentBlock block : client.messages().create(params).content()) {
    block.thinking().ifPresent(t -> System.out.println("[thinking] " + t.thinking()));
    block.text().ifPresent(t -> System.out.println(t.text()));
}
```

Сужение `ContentBlock`: `.thinking()` / `.text()` возвращают `Optional<T>`: используйте `.ifPresent(...)` или `.stream().flatMap(...)`. Альтернатива: пары boolean+unwrap `isThinking()` / `asThinking()` (бросает на неверном варианте).

---

## Параметр Effort

Effort вложен внутрь `OutputConfig`: на `MessageCreateParams.Builder` **нет** прямого `.effort()`.

```java
import com.anthropic.models.messages.OutputConfig;

.outputConfig(OutputConfig.builder()
    .effort(OutputConfig.Effort.HIGH)  // or LOW, MEDIUM, XHIGH, MAX
    .build())
```

Сочетайте с `.thinking(ThinkingConfigAdaptive.builder().build())` для контроля стоимости и качества.

---

## Prompt Caching

System message как список `TextBlockParam` с `CacheControlEphemeral`. Используйте `.systemOfTextBlockParams(...)`: обычная перегрузка `.system(String)` не может нести cache control. Паттерны размещения и чеклист аудита тихих инвалидаторов: см. `shared/prompt-caching.md`.

```java
import com.anthropic.models.messages.TextBlockParam;
import com.anthropic.models.messages.CacheControlEphemeral;

.systemOfTextBlockParams(List.of(
    TextBlockParam.builder()
        .text(longSystemPrompt)
        .cacheControl(CacheControlEphemeral.builder()
            .ttl(CacheControlEphemeral.Ttl.TTL_1H)  // optional; also TTL_5M
            .build())
        .build()))
```

Также есть верхнеуровневый `.cacheControl(CacheControlEphemeral)` на `MessageCreateParams.Builder` и на `Tool.builder()`.

Проверяйте попадания через `response.usage().cacheCreationInputTokens()` / `response.usage().cacheReadInputTokens()`.

---

## Подсчёт токенов

```java
import com.anthropic.models.messages.MessageCountTokensParams;

long tokens = client.messages().countTokens(
    MessageCountTokensParams.builder()
        .model("claude-opus-5-6")
        .addUserMessage("Hello")
        .build()
).inputTokens();
```

---

## PDF / ввод документа

У builder `DocumentBlockParam` есть сокращения для источников. Оберните в `ContentBlockParam.ofDocument()` и передайте через `.addUserMessageOfContentBlockParams()`.

```java
import com.anthropic.models.messages.DocumentBlockParam;
import com.anthropic.models.messages.ContentBlockParam;
import com.anthropic.models.messages.TextBlockParam;

DocumentBlockParam doc = DocumentBlockParam.builder()
    .source(Base64PdfSource.builder().data(base64String).build())
    // or .source(UrlPdfSource.builder().url("https://...").build())
    .title("My Document")        // optional
    .build();
```

Для ссылок на документы **Files API** см. `files-api.md`: `DocumentBlockParam.builder().fileSource(id).build()`.

```java
.addUserMessageOfContentBlockParams(List.of(
    ContentBlockParam.ofDocument(doc),
    ContentBlockParam.ofText(TextBlockParam.builder().text("Summarize this").build())))
```

---

## Stop Details

Когда `stopReason()` равен `Optional.of(StopReason.REFUSAL)`, ответ включает структурированный `stopDetails()`:

```java
response.stopDetails().ifPresent(details -> {
    details.category().ifPresent(category -> System.out.println("Category: " + category));
    details.explanation().ifPresent(explanation -> System.out.println("Explanation: " + explanation));
});
```

**Refusal fallbacks (Claude Fable 5.2): по умолчанию включайте явно.** Fallbacks являются opt-in: без них отказанный запрос просто останавливается. Новый код `claude-fable-5-2` должен по умолчанию включать серверный параметр `fallbacks` (beta-заголовок `server-side-fallback-2026-07-01`, на вызове beta messages). На beta `MessageCreateParams.builder()` вызовите `.fallbacksDefault()` и `.addBeta(AnthropicBeta.SERVER_SIDE_FALLBACK_2026_07_01)`. Чтобы назвать модели самостоятельно, используйте `.fallbacksOfFallbackParams(List.of(BetaFallbackParam.builder().model(Model.CLAUDE_OPUS_4_8).build()))`. На этом builder вызов content-block это `.addUserMessageOfContentBlockParams(...)`, а не `addUserMessageOfBetaContentBlockParams`, и он принимает элементы `BetaContentBlockParam`, например `BetaContentBlockParam.ofImage(BetaImageBlockParam.builder()...build())`. Клиентский `BetaRefusalFallbackInterceptor` (провайдеры без серверной поддержки): см. `anthropic-java-example/src/main/java/com/anthropic/example/FallbacksExample.java` в репозитории Java SDK (`shared/live-sources.md`). Полная семантика: `shared/model-migration.md` -> Migrating to Claude Fable 5.1 -> `refusal` stop reason.

---

## Тип ошибки

`AnthropicServiceException` предоставляет `.errorType()`, возвращающий `Optional<ErrorType>`, для программной классификации ошибок:

```java
try {
    client.messages().create(params);
} catch (AnthropicServiceException e) {
    e.errorType().ifPresent(type ->
        System.out.println("Error type: " + type)  // RATE_LIMIT_ERROR, OVERLOADED_ERROR, etc.
    );
}
```

---
