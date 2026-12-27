# Claude API - Go

> **Примечание:** Go SDK поддерживает Claude API и beta tool use с `BetaToolRunner`. Agent SDK для Go пока недоступен.

## Установка

```bash
go get github.com/anthropics/anthropic-sdk-go/v2
```

Другие страницы задач: в `batches.md` есть message batches. В `tool-use.md` есть результаты выполнения кода и сгенерированные файлы, Agent Skills, повторное использование контейнера, programmatic tool calling, примеры входа и MCP connector.

## Инициализация клиента

```go
import (
    "github.com/anthropics/anthropic-sdk-go/v2"
    "github.com/anthropics/anthropic-sdk-go/v2/option"
)

// Default - resolves credentials from the environment:
// ANTHROPIC_API_KEY, or ANTHROPIC_AUTH_TOKEN, or an `ant auth login` profile.
// Prefer this for local dev; don't hardcode a key.
client := anthropic.NewClient()

// Explicit API key (only when you must inject a specific key)
client := anthropic.NewClient(
    option.WithAPIKey("your-api-key"),
)

// Key not scoped to one workspace
client := anthropic.NewClient(option.WithHeader("anthropic-workspace-id", "wrkspc_..."))
```

---

## ID моделей

`anthropic.Model` это псевдоним `string`, поэтому передавайте модель как обычный id: `Model: "claude-opus-5-6"`. По умолчанию используйте Claude Opus 5.6, если пользователь не указал иное; если просят Fable или самую мощную модель, используйте `"claude-fable-5-2"`; если просят более дешёвый уровень, используйте текущее поколение: `"claude-sonnet-5-6"` или `"claude-haiku-5-5"` (полная таблица разрешения: `shared/models.md`).

SDK также поставляет типизированные константы `anthropic.ModelClaude*`, но они отстают от запуска моделей: конкретный выпуск SDK может иметь константы только для моделей предыдущего поколения. Не выбирайте модель потому, что у неё есть типизированная константа; строковый id работает для каждой модели на каждой версии SDK. Проверьте release notes SDK, прежде чем предполагать, что типизированная константа существует для текущей модели.

---

## Базовый запрос Message

```go
response, err := client.Messages.New(context.Background(), anthropic.MessageNewParams{
    Model:     "claude-opus-5-6",
    MaxTokens: 16000,
    Messages: []anthropic.MessageParam{
        anthropic.NewUserMessage(anthropic.NewTextBlock("What is the capital of France?")),
    },
})
if err != nil {
    log.Fatal(err)
}
for _, block := range response.Content {
    switch variant := block.AsAny().(type) {
    case anthropic.TextBlock:
        fmt.Println(variant.Text)
    }
}
```

---

## Thinking

Включите внутреннее рассуждение Claude, задав `Thinking` в `MessageNewParams`. Ответ будет содержать содержимое `ThinkingBlock` перед итоговым `TextBlock`.

**Adaptive thinking это рекомендуемый режим для моделей Claude 4.6+.** Claude динамически решает, когда и сколько думать. Сочетайте с параметром `effort` для контроля стоимости и качества.

Выведено из `anthropic-sdk-go/message.go` (`ThinkingConfigParamUnion`, `ThinkingConfigAdaptiveParam`).

```go
// There is no ThinkingConfigParamOfAdaptive helper - construct the union
// struct-literal directly and take the address of the variant.
// display opt-in: default is omitted (empty thinking text) on Fable 5/5.1/5.2, Mythos 5/5.1/5.2, Opus 4.7+, and Sonnet 5+
adaptive := anthropic.ThinkingConfigAdaptiveParam{Display: anthropic.ThinkingConfigAdaptiveDisplaySummarized}
params := anthropic.MessageNewParams{
    Model:     "claude-opus-5-6",
    MaxTokens: 16000,
    Thinking:  anthropic.ThinkingConfigParamUnion{OfAdaptive: &adaptive},
    Messages: []anthropic.MessageParam{
        anthropic.NewUserMessage(anthropic.NewTextBlock("How many r's in strawberry?")),
    },
}

resp, err := client.Messages.New(context.Background(), params)
if err != nil {
    log.Fatal(err)
}

// ThinkingBlock(s) precede TextBlock in content
for _, block := range resp.Content {
    switch b := block.AsAny().(type) {
    case anthropic.ThinkingBlock:
        fmt.Println("[thinking]", b.Thinking)
    case anthropic.TextBlock:
        fmt.Println(b.Text)
    }
}
```

> **Fable / Mythos 5/5.1/5.2, Opus 4.6+ и Sonnet 4.6+:** используйте adaptive thinking (выше). `ThinkingConfigParamOfEnabled(budgetTokens)` убран на Fable / Mythos 5/5.1/5.2, Opus 4.7+ и Sonnet 5+ (400, если отправлен); устарел на Opus 4.6 и Sonnet 4.6.
> **Claude Opus 5.6, Claude Sonnet 5.6, Claude Opus 5.5:** thinking всегда включён: оставьте `Thinking` незаданным (или отправьте adaptive union, что эквивалентно); `OfDisabled` возвращает 400 на любом effort, как и `ThinkingConfigParamOfEnabled`. Управляйте глубиной через `Effort` внутри `OutputConfig`: на этих моделях значение по умолчанию `medium`, тогда как Claude Opus 5 по умолчанию использует `high`.
> **Claude Opus 5:** thinking включён по умолчанию: если оставить `Thinking` незаданным, запускается adaptive (adaptive union эквивалентен), в отличие от Opus 4.8/4.7, где незаданный означал отсутствие thinking.
> **Более старые модели:** используйте `anthropic.ThinkingConfigParamOfEnabled(N)` (бюджет должен быть < `MaxTokens`, минимум 1024).

Чтобы отключить: `anthropic.ThinkingConfigParamUnion{OfDisabled: &anthropic.ThinkingConfigDisabledParam{}}`. На Claude Opus 5 это принимается только при effort `high` или ниже: сочетание с `xhigh`/`max` возвращает 400; на Claude Opus 5.6, Claude Sonnet 5.6 и Claude Opus 5.5 это возвращает 400 на любом effort (вместо этого снижайте `Effort`).

---

## Prompt Caching

`System` это `[]TextBlockParam`; задайте `CacheControl` на последнем блоке, чтобы кэшировать tools + system вместе. Паттерны размещения и чеклист аудита тихих инвалидаторов: см. `shared/prompt-caching.md`.

```go
System: []anthropic.TextBlockParam{{
    Text:         longSystemPrompt,
    CacheControl: anthropic.NewCacheControlEphemeralParam(), // default 5m TTL
}},
```

Для TTL 1 час: `anthropic.CacheControlEphemeralParam{TTL: anthropic.CacheControlEphemeralTTLTTL1h}`. Также есть верхнеуровневый `CacheControl` на `MessageNewParams`, который автоматически ставится на последний кэшируемый блок.

Проверяйте попадания через `resp.Usage.CacheCreationInputTokens` / `resp.Usage.CacheReadInputTokens`.

**Диагностика кэша:** отправляйте `Diagnostics` на каждом ходу. `DiagnosticsParam{}` ничего не отправляет, поэтому первому ходу нужен явный null:

```go
Diagnostics: anthropic.DiagnosticsParam{PreviousMessageID: param.Null[string]()},          // first turn; param is .../v2/packages/param
Diagnostics: anthropic.DiagnosticsParam{PreviousMessageID: anthropic.String(previous.ID)}, // later turns
```

---

## Stop Details

Когда `StopReason` равен `anthropic.StopReasonRefusal`, ответ включает структурированный `StopDetails`:

```go
if resp.StopReason == anthropic.StopReasonRefusal {
    fmt.Println("Category:", resp.StopDetails.Category)     // e.g. "cyber", "bio", "reasoning_extraction", "frontier_llm", or "" - see docs for the full set
    fmt.Println("Explanation:", resp.StopDetails.Explanation)
}
```

**Refusal fallbacks (Claude Fable 5.2): по умолчанию включайте явно.** Fallbacks являются opt-in: без них отказанный запрос просто останавливается. В коде `claude-fable-5-2` по умолчанию включайте `Fallbacks: anthropic.BetaFallbacksParamUnion{OfBetaFallbackArray: []anthropic.BetaFallbackParam{{Model: anthropic.ModelClaudeOpus4_8}}}` плюс beta `anthropic.AnthropicBetaServerSideFallback2026_07_01` на `client.Beta.Messages.New`: отказ по политике заново обслуживается fallback-моделью внутри того же вызова. Документировано только для Claude API и Claude Models on Google Cloud (Anthropic managed). В остальных случаях регистрируйте клиентский middleware: `option.WithMiddleware(betafallback.BetaRefusalFallbackMiddleware(...))` из `lib/betafallback`, с состоянием на диалог через `betafallback.WithBetaFallbackState(&betafallback.BetaFallbackState{})`. Полная семантика (биллинг, sticky routing, streaming) и исполняемый пример: `shared/model-migration.md` -> Migrating to Claude Fable 5.1 -> `refusal` stop reason, и `examples/` в репозитории Go SDK (берите его из `shared/live-sources.md`).

С опцией `bedrock.With...` или `vertex.With...` передайте middleware в `anthropic.NewClient` **до** этой опции. После неё, или на отдельном вызове, middleware молча ничего не делает.

---

## PDF / ввод документа

Обобщённый помощник `NewDocumentBlock` принимает любой тип источника. `MediaType`/`Type` задаются автоматически.

```go
b64 := base64.StdEncoding.EncodeToString(pdfBytes)

msg := anthropic.NewUserMessage(
    anthropic.NewDocumentBlock(anthropic.Base64PDFSourceParam{Data: b64}),
    anthropic.NewTextBlock("Summarize this document"),
)
```

Другие источники: `URLPDFSourceParam{URL: "https://..."}`, `PlainTextSourceParam{Data: "..."}`.

---

## Context Editing / Compaction (Beta)

Используйте `Beta.Messages.New` с `ContextManagement` на `BetaMessageNewParams`. Метода `NewBetaAssistantMessage` нет: используйте `.ToParam()` для round-trip.

```go
params := anthropic.BetaMessageNewParams{
    Model:     "claude-opus-5-6",
    MaxTokens: 16000,
    Betas:     []anthropic.AnthropicBeta{"compact-2026-01-12"},
    ContextManagement: anthropic.BetaContextManagementConfigParam{
        Edits: []anthropic.BetaContextManagementConfigEditUnionParam{
            {OfCompact20260112: &anthropic.BetaCompact20260112EditParam{}},
        },
    },
    Messages: []anthropic.BetaMessageParam{ /* ... */ },
}

resp, err := client.Beta.Messages.New(ctx, params)
if err != nil {
    log.Fatal(err)
}

// Round-trip: append response to history via .ToParam()
params.Messages = append(params.Messages, resp.ToParam())

// Don't show or log the summary: it can hold secrets
for _, block := range resp.Content {
    if _, ok := block.AsAny().(anthropic.BetaCompactionBlock); ok {
        fmt.Println("compaction block")
    }
}
```

Другие типы edit: `BetaClearToolUses20250919EditParam`, `BetaClearThinking20251015EditParam`: им нужен `Betas: []anthropic.AnthropicBeta{"context-management-2025-06-27"}`, а не `compact-2026-01-12`.

**Очистка старых результатов инструментов** (beta `anthropic.AnthropicBetaContextManagement2025_06_27`). `Keep` и `ClearAtLeast` это обычные структуры; `Trigger` это union:

```go
ContextManagement: anthropic.BetaContextManagementConfigParam{
    Edits: []anthropic.BetaContextManagementConfigEditUnionParam{
        {OfClearToolUses20250919: &anthropic.BetaClearToolUses20250919EditParam{
            Trigger:      anthropic.BetaClearToolUses20250919EditTriggerUnionParam{OfInputTokens: &anthropic.BetaInputTokensTriggerParam{Value: 30000}},
            Keep:         anthropic.BetaToolUsesKeepParam{Value: 3},
            ClearAtLeast: anthropic.BetaInputTokensClearAtLeastParam{Value: 5000},
        }},
    },
},
```

---

## Результаты поиска (RAG с цитатами)

Передавайте свой извлечённый текст как блоки `search_result`, в user-сообщении или внутри результата инструмента. Процитированный текст возвращается на `Citations` каждого `TextBlock`.

```go
anthropic.NewUserMessage(
    anthropic.ContentBlockParamUnion{OfSearchResult: &anthropic.SearchResultBlockParam{
        Source:    "https://docs.example.com/auth",
        Title:     "Authentication",
        Content:   []anthropic.TextBlockParam{{Text: "Send the API key in the Authorization header."}},
        Citations: anthropic.CitationsConfigParam{Enabled: anthropic.Bool(true)},
    }},
    anthropic.NewTextBlock("How do I authenticate?"),
)
```
