# Claude API - C#

> **Примечание:** C# SDK это официальный SDK Anthropic для C#. Tool use поддерживается через Messages API с beta `BetaToolRunner` для автоматических циклов выполнения инструментов. SDK также поддерживает интеграцию Microsoft.Extensions.AI IChatClient с вызовом функций и Managed Agents (beta).

## Справочник пространств имён

Типы организованы по пространствам имён. Если нужного типа нет в примере ниже, сначала найдите его по этой таблице: не блокируйтесь на загрузке исходников SDK из сети.

| `using` | Содержимое |
|---|---|
| `Anthropic` | `AnthropicClient`, верхнеуровневые опции |
| `Anthropic.Models.Messages` | не-beta типы запроса/ответа: `MessageCreateParams`, `Model`, `UserMessageParam`, `AssistantMessageParam`, `ContentBlock`, `TextBlock`, `ToolUseBlock`, `ToolResultBlockParam`, `Speed`, `Tool*` (классы определений инструментов) |
| `Anthropic.Models.Beta.Messages` | аналоги для beta-endpoint: `MessageCreateParams`, `BetaMessage`, `BetaTool*`, `Speed`, `BetaRequestMcpServerUrlDefinition`, конфиги context-editing/compaction |
| `Anthropic.Models.Beta` | общие beta-константы |
| `Anthropic.Models.Files` | типы Files API (`client.Files`) |
| `Anthropic.Models.Messages.Batches` | типы Batch API |
| `Anthropic.Helpers.Beta` | `BetaToolRunner`, beta-помощники |
| `Anthropic.Exceptions` | `AnthropicApiException`, `AnthropicRateLimitException`, `Anthropic5xxException` и т.д.: см. `shared/error-codes.md` |
| `Anthropic.Bedrock` / `Anthropic.Vertex` / `Anthropic.Foundry` / `Anthropic.Aws` | клиенты платформ (отдельные пакеты NuGet): `AnthropicBedrockMantleClient`, `AnthropicVertexClient`, `AnthropicFoundryClient`, `AnthropicAwsClient` |

`client.Messages.*` использует не-beta типы; `client.Beta.Messages.*` использует типы `Anthropic.Models.Beta.Messages`. Оба пространства имён определяют `MessageCreateParams`: выберите тот, что соответствует пути клиента, который вы вызываете.

### Ключевые типы по возможностям

Пишите по этой таблице, а не рефлексией сборки SDK. Столбец Endpoint говорит, использовать `client.Messages.*` или `client.Beta.Messages.*`.

| Возможность | Endpoint | Ключевые C# типы (пространство имён по таблице выше) |
|---|---|---|
| User profiles | non-beta | `client.UserProfiles.Create(...)` / `.Retrieve(id)` / `.List()`. Передайте возвращённый id профиля как `UserProfileID` на `MessageCreateParams`. |
| Agent Skills | non-beta | `ContainerParams` (с `Skills = [new SkillParams { ... }]`), `CodeExecutionTool20260521`. Скачайте вывод через `client.Files.Download(fileId)`, затем `ReadAsStream()` на ответе (см. `files-api.md`). |
| Advisor tool | beta | `BetaAdvisorTool20260301` |
| Cache diagnostics | non-beta | `Diagnostics = new() { PreviousMessageID = ... }`, `CacheControlEphemeral`, `ContentBlockParam` |
| Context editing | beta | `ContextManagement = new BetaContextManagementConfig { Edits = [new BetaClearToolUses20250919Edit { Trigger = new BetaInputTokensTrigger(30000), Keep = new BetaToolUsesKeep(3), ClearAtLeast = new BetaInputTokensClearAtLeast(5000) }] }` (три настройки необязательны). `Betas = ["context-management-2025-06-27"]` (не `compact-2026-01-12`: это для `BetaCompact20260112Edit`). |
| Memory tool | non-beta | `Tools = [new ToolUnion(new MemoryTool20250818())]` |
| Programmatic tool calling | non-beta | `CodeExecutionTool20260120`, `ToolResultBlockParam`, `ContentBlockParam`. Продолжение приостановленного вызова: `tool-use.md`. |
| Vision, citations, результаты поиска, system-сообщения посреди диалога, заголовки запроса и ответа | non-beta | `content-and-headers.md` |
| Task budgets | beta | `BetaOutputConfig` с `TaskBudget = new BetaTokenTaskBudget { ... }` |
| Tool search | non-beta | `new ToolUnion(new ToolSearchToolRegex20251119 { Type = ToolSearchToolRegex20251119Type.ToolSearchToolRegex20251119 })`: `Type` нужно задать явно. |
| Web search | non-beta | `new ToolUnion(new WebSearchTool20260318())`: вариант с динамической фильтрацией (модели Claude 4.6 и новее, включая Fable и Mythos). Для более старых моделей, Vertex или развёртываний Foundry на Azure используйте `WebSearchTool20250305()` |

### Как находить имена типов и членов

Если нужного типа или члена нет в таблицах выше, `strings ~/.nuget/packages/anthropic/*/lib/*/Anthropic.dll | grep -i <term>` быстр и достаточен, чтобы найти имена классов и свойств. **Не переходите к reflection-зонду `dotnet run`**, чтобы точно вывести члены: первая компиляция достаточно медленная, чтобы во многих средах уйти в фон, и вы застрянете в цикле опроса. Вместо этого пишите `Program.cs` с именами, которые нашли `strings | grep`; если имя члена неверно, ошибка компилятора (`error CS1061: 'X' does not contain a definition for 'Y'`) укажет на него за несколько секунд, быстрее любого reflection-зонда.

Учтите, что `strings` не покажет snake_case-имена полей в wire-формате (`output_tokens`, `stop_reason`): они хранятся в DLL иначе. **C# свойства это PascalCase-эквивалент wire-поля** (`response.Usage.OutputTokens`, `response.StopReason`). Если вы знаете имя wire-поля из документации, напишите PascalCase-свойство и скомпилируйте; не ищите snake_case-строку.

### Минимальный рабочий каркас

**Пишите обычное тело `Program.cs`**: операторы `using`, затем top-level statements, как ниже. **Не** добавляйте shebang `#!/usr/bin/env dotnet` или директиву `#:package Anthropic@*`: это синтаксис file-based apps .NET, и он падает с `CS1024: Preprocessor directive expected`, когда файл компилируется через существующий `.csproj`. Стандартная настройка проекта (по [C# quickstart](https://platform.claude.com/docs/en/get-started): `dotnet new console` -> `dotnet add package Anthropic` -> правка `Program.cs` -> `dotnet run`) даёт `.csproj` и ссылку на пакет.

Начните с этого: оно компилируется как есть. Заполните поля конкретной возможности; не тратьте ходы на reflection или инспекцию XML-doc, чтобы сначала узнать имена типов. Эти страницы предполагают `ImplicitUsings`, который включает `dotnet new console`. Если в `.csproj` нет строки `<ImplicitUsings>enable</ImplicitUsings>`, добавьте строки `using System...;`, которые нужны коду (`System.Linq`, `System.Collections.Generic`, `System.Threading.Tasks`, `System.IO`).

```csharp
using System;
using Anthropic;
using Anthropic.Models.Messages;       // or Anthropic.Models.Beta.Messages for beta endpoints

AnthropicClient client = new();

var message = await client.Messages.Create(new MessageCreateParams
{
    Model = "claude-opus-5-6",
    MaxTokens = 1024,
    Messages = [ new UserMessageParam { Content = "Hello, Claude" } ],
});

Console.WriteLine(message);
```

Для beta-возможностей (всего, что за заголовком `anthropic-beta`) используйте beta-путь клиента и пространство имён: общая форма та же:

```csharp
using System;
using Anthropic;
using Anthropic.Models.Beta.Messages;

AnthropicClient client = new();

var response = await client.Beta.Messages.Create(new MessageCreateParams
{
    Model = "claude-opus-5-6",
    MaxTokens = 4096,
    Betas = ["<beta-flag>"],
    Messages = [ new BetaUserMessageParam { Content = "..." } ],
    // Tools = new BetaToolUnion[] { new BetaSomeTool { ... } },   // for tool features
});

Console.WriteLine(response);
```

Если имя типа, которое нужно возможности, нет в этом файле, напишите его по паттерну именования в справочнике пространств имён выше и исправьте по выводу компилятора: получить `Program.cs` и итерировать лучше, чем исследовать.

### Частые ошибки компиляции C#

- **CS8803 (top-level statements must precede type declarations):** ставьте любые определения `record`/`class`/`struct` **после** последнего top-level statement, в конце файла. Record, определённый выше `var client = new AnthropicClient()`, не скомпилируется.
- **`await foreach` на `Task<...Page>`:** `client.Models.List()` возвращает `Task<ModelListPage>`, который сам по себе не является async-enumerable. Сначала await его, затем итерируйте: `var page = await client.Models.List(); foreach (var m in page.Items) {...}`. `Items` содержит одну страницу; для всех страниц: `await foreach (var m in page.Paginate()) {...}`.

## Установка

```bash
dotnet add package Anthropic
```

## Инициализация клиента

```csharp
using Anthropic;

// Default - resolves credentials from the environment:
// ANTHROPIC_API_KEY, or ANTHROPIC_AUTH_TOKEN, or an `ant auth login` profile.
// Prefer this for local dev; don't hardcode a key.
AnthropicClient client = new();

// Explicit API key (only when you must inject a specific key; never hardcode it).
// Setting ApiKey, even to null, stops the client reading an `ant auth login` profile.
AnthropicClient client = new() {
    ApiKey = Environment.GetEnvironmentVariable("MY_API_KEY") ?? throw new Exception("MY_API_KEY is not set")
};
```

---

## Базовый запрос Message

```csharp
using Anthropic.Models.Messages;

var parameters = new MessageCreateParams
{
    Model = "claude-opus-5-6",
    MaxTokens = 16000,
    Messages = [new UserMessageParam { Content = "What is the capital of France?" }]
};
var response = await client.Messages.Create(parameters);

// ContentBlock is a union wrapper. .Value unwraps to the variant object,
// then OfType<T> filters to the type you want. Or use the TryPick* idiom
// shown in the Thinking section below.
foreach (var text in response.Content.Select(b => b.Value).OfType<TextBlock>())
{
    Console.WriteLine(text.Text);
}
```

---

## Thinking

**Adaptive thinking это рекомендуемый режим для моделей Claude 4.6+.** Claude динамически решает, когда и сколько думать.

> **Fable / Mythos 5/5.1/5.2, Opus 4.6+ и Sonnet 4.6+:** используйте adaptive thinking (ниже). `new ThinkingConfigEnabled { BudgetTokens = N }` убран на Fable / Mythos 5/5.1/5.2, Opus 4.7+ и Sonnet 5+ (400, если отправлен); устарел на Opus 4.6 и Sonnet 4.6.
> **Claude Opus 5.6, Claude Sonnet 5.6, Claude Opus 5.5:** thinking всегда включён: опустите `Thinking` (или отправьте `ThinkingConfigAdaptive`, что эквивалентно); `ThinkingConfigDisabled` возвращает 400 на любом effort, как и thinking budget. Управляйте глубиной через `OutputConfig.Effort`: на этих моделях значение по умолчанию `medium`, тогда как Claude Opus 5 по умолчанию использует `high`.
> **Claude Opus 5:** thinking включён по умолчанию: если опустить `Thinking`, запускается adaptive (`ThinkingConfigAdaptive` эквивалентен), в отличие от Opus 4.8/4.7, где опускание означало отсутствие thinking. `ThinkingConfigDisabled` принимается только при effort `high` или ниже; сочетание с `xhigh`/`max` возвращает 400.
> **Более старые модели:** используйте `new ThinkingConfigEnabled { BudgetTokens = N }` (бюджет должен быть < `MaxTokens`, минимум 1024).

```csharp
using Anthropic.Models.Messages;

var response = await client.Messages.Create(new MessageCreateParams
{
    Model = "claude-opus-5-6",
    MaxTokens = 16000,
    // ThinkingConfigParam? implicitly converts from the concrete variant classes -
    // no wrapper needed.
    // display opt-in: default is omitted (empty thinking text) on Fable 5/5.1/5.2, Mythos 5/5.1/5.2, Opus 4.7+, and Sonnet 5+
    Thinking = new ThinkingConfigAdaptive { Display = Display.Summarized },
    Messages =
    [
        new UserMessageParam { Content = "Solve: 27 * 453" },
    ],
});

// ThinkingBlock(s) precede TextBlock in Content. TryPick* narrows the union.
foreach (var block in response.Content)
{
    if (block.TryPickThinking(out ThinkingBlock? t))
    {
        Console.WriteLine($"[thinking] {t.Thinking}");
    }
    else if (block.TryPickText(out TextBlock? text))
    {
        Console.WriteLine(text.Text);
    }
}
```

Альтернатива `TryPick*`: `.Select(b => b.Value).OfType<ThinkingBlock>()` (тот же паттерн LINQ, что в примере Basic Message).

---

## Context Editing / Compaction (Beta)

**Префикс beta-пространства имён несогласован** (Anthropic 13.1.0). Без префикса: `MessageCreateParams`, `MessageCountTokensParams`, `Speed`, `Display`, `Effort` и вспомогательные union вроде `Tool` и `ContentBlock` (блоки beta-ответа это `BetaContentBlock`). У типов сообщений и блоков префикс есть: `BetaUserMessageParam`, `BetaMessage`, `BetaToolUseBlock`, все типы param блоков. Импорт обоих пространств имён делает имена без префикса неоднозначными (CS0104). Безопаснее всего: импортировать только Beta; если смешиваете, задайте псевдоним не-beta пространства имён:

```csharp
using Anthropic.Models.Beta.Messages;
using NonBeta = Anthropic.Models.Messages;  // only if you also need non-beta types
// Now: MessageCreateParams (beta's), NonBeta.MessageCreateParams (if needed)
```


`BetaMessage.Content` это `IReadOnlyList<BetaContentBlock>`, дискриминированный union из 18 вариантов. Сужайте через `TryPick*`. **Ответный `BetaContentBlock` НЕ присваивается param `BetaContentBlockParam`**: в C# нет `.ToParam()`. Отправляйте ответ обратно, оборачивая JSON каждого блока, что сохраняет блоки thinking и compaction нетронутыми:

```csharp
using System.Linq;
using Anthropic.Models.Beta.Messages;

var betaParams = new MessageCreateParams   // no Beta prefix - see unprefixed list above
{
    Model = "claude-opus-5-6",
    MaxTokens = 16000,
    Betas = ["compact-2026-01-12"],
    ContextManagement = new BetaContextManagementConfig
    {
        Edits = [new BetaCompact20260112Edit()],
    },
    Messages = messages,
};
BetaMessage resp = await client.Beta.Messages.Create(betaParams);

foreach (BetaContentBlock block in resp.Content)
{
    if (block.TryPickCompaction(out BetaCompactionBlock? compaction))
    {
        // Content is null if compaction failed. Don't show or log it: it can hold secrets
        Console.WriteLine($"compacted: {compaction.Content is not null}");
    }
}

// Context-edit metadata lives on a separate nullable field
if (resp.ContextManagement is { } ctx)
{
    foreach (var edit in ctx.AppliedEdits)
        Console.WriteLine($"cleared {edit.ClearedInputTokens} tokens");
}

messages.Add(new BetaAssistantMessageParam { Content = resp.Content.Select(b => new BetaContentBlockParam(b.Json)).ToList() });
```

Все 18 вариантов `BetaContentBlock.TryPick*`: `Text`, `Thinking`, `RedactedThinking`, `ToolUse`, `ServerToolUse`, `WebSearchToolResult`, `WebFetchToolResult`, `AdvisorToolResult`, `CodeExecutionToolResult`, `BashCodeExecutionToolResult`, `TextEditorCodeExecutionToolResult`, `ToolSearchToolResult`, `McpToolUse`, `McpToolResult`, `McpToolListing`, `ContainerUpload`, `Compaction`, `Fallback`.

**`BetaToolUseBlock.Input` это `IReadOnlyDictionary<string, JsonElement>`**: индексируйте по ключу, затем вызывайте извлекатель `JsonElement`:

```csharp
if (block.TryPickToolUse(out BetaToolUseBlock? tu))
{
    int a = tu.Input["a"].GetInt32();
    string s = tu.Input["name"].GetString()!;
}
```

---

## Параметр Effort

Effort вложен в `OutputConfig`, а не является верхнеуровневым свойством. У `ApiEnum<string, Effort>` есть неявное преобразование из enum, поэтому присваивайте `Effort.High` напрямую.

```csharp
OutputConfig = new OutputConfig { Effort = Effort.High },
```

Значения: `Effort.Low`, `Effort.Medium`, `Effort.High`, `Effort.Max`. Сочетайте с `Thinking = new ThinkingConfigAdaptive()` для контроля стоимости и качества.

---

## Prompt Caching

`System` принимает `MessageCreateParamsSystem?`: union из `string` или `List<TextBlockParam>`. Типа `SystemTextBlockParam` нет; используйте обычный `TextBlockParam`. Неявное преобразование требует конкретного типа `List<TextBlockParam>` (литералы массива не преобразуются). Паттерны размещения и чеклист аудита тихих инвалидаторов: см. `shared/prompt-caching.md`.

```csharp
System = new List<TextBlockParam> {
    new() {
        Text = longSystemPrompt,
        CacheControl = new CacheControlEphemeral(),  // auto-sets Type = "ephemeral"
    },
},
```

Необязательный `Ttl` на `CacheControlEphemeral`: `new() { Ttl = Ttl.Ttl1h }` или `Ttl.Ttl5m`. `CacheControl` также есть на `Tool.CacheControl` и верхнеуровневом `MessageCreateParams.CacheControl`.

Проверяйте попадания через `response.Usage.CacheCreationInputTokens` / `response.Usage.CacheReadInputTokens`.

---

## Подсчёт токенов

```csharp
MessageTokensCount result = await client.Messages.CountTokens(new MessageCountTokensParams {
    Model = "claude-opus-5-6",
    Messages = [new UserMessageParam { Content = "Hello" }],
});
long tokens = result.InputTokens;
```

`MessageCountTokensParams.Tools` использует другой тип union (`MessageCountTokensTool`), чем `MessageCreateParams.Tools` (`ToolUnion`): если вы передаёте tools, компилятор скажет, когда это важно.

---

## PDF / ввод документа

`DocumentBlockParam` принимает union `DocumentBlockParamSource`: `Base64PdfSource` / `UrlPdfSource` / `PlainTextSource` / `ContentBlockSource` / `FileDocumentSource`. `Base64PdfSource` автоматически задаёт `MediaType = "application/pdf"` и `Type = "base64"`.

```csharp
new UserMessageParam {
    Content = new List<ContentBlockParam> {
        new DocumentBlockParam { Source = new Base64PdfSource { Data = base64String } },
        new TextBlockParam { Text = "Summarize this PDF" },
    },
}
```

---

## Fast Mode

```csharp
var response = await client.Messages.Create(new MessageCreateParams {
    Model = "claude-opus-5-5", MaxTokens = 4096,
    Speed = Speed.Fast, // models: SKILL.md -> Fast Mode
    Messages = [...],
});
```

## Models API

```csharp
var page = await client.Models.List();
await foreach (var m in page.Paginate()) { Console.WriteLine(m.ID); }
var one = await client.Models.Retrieve("claude-opus-5-6");
```

## Длинный вывод (128k) + Prefill

Задайте `MaxTokens = 128000` на `client.Messages` и используйте streaming-путь (см. `streaming.md`). На моделях Claude 4+ вывод 128k встроен: заголовок beta `output-128k-*` или beta-пространство имён не нужны.

**Prefill сообщения assistant** (хвостовой `AssistantMessageParam` во входе) **не поддерживается** на Fable 5/5.1/5.2, Mythos 5/5.1/5.2, Opus 4.6+, Sonnet 4.6+ и Claude Haiku 5.5: запросы возвращают 400. Вместо этого используйте `OutputConfig.Format` (structured outputs).

## Stop Details

Когда `StopReason` равен `"refusal"`, ответ включает структурированный `StopDetails`:

```csharp
if (response.StopReason == "refusal" && response.StopDetails is { } details)
{
    Console.WriteLine($"Category: {details.Category?.Raw()}");
    Console.WriteLine($"Explanation: {details.Explanation}");
}
```

**Refusal fallbacks: по умолчанию включайте явно.** Fallbacks являются opt-in: без них отказанный запрос просто останавливается. В коде `claude-fable-5-2`, `claude-fable-5-1`, `claude-opus-5-6`, `claude-opus-5-5`, `claude-opus-5`, `claude-sonnet-5-6` и `claude-sonnet-5-5` по умолчанию включайте `Fallbacks = new Default()` (форма `"default"` API) плюс `Betas = ["server-side-fallback-2026-07-01"]` на вызове beta messages: отказ в категории, у которой есть рекомендуемый fallback, заново обслуживается этой моделью внутри того же вызова; в других категориях отказ остаётся. Форма массива принимает ту же beta: `Fallbacks = new([new("claude-opus-4-8")])` (голый `[...]` не компилируется на запросе); для `claude-sonnet-5-5` она может назвать только `claude-sonnet-5`, а для `claude-sonnet-5-6` только эти две. Обе формы документированы только для Claude API и Claude Models on Google Cloud (Anthropic managed). В остальных случаях задайте `Handlers` на клиенте платформы (здесь показано на `AnthropicClient`): `new AnthropicClient { Handlers = [new BetaRefusalFallbackHandler { Fallbacks = [new("claude-opus-4-8")] }] }` (пространство имён `Anthropic.Helpers`), с состоянием на диалог через `BetaFallbackState.Create()`, ограниченным `using (fallbackState.Use()) { ... }`. Запрос `claude-sonnet-5-5`, который отправляет `between_tools`, не может использовать handler: см. `shared/model-migration.md` -> Migrating to Claude Sonnet 5.5 -> Safeguards and fallback. Полная семантика (биллинг, sticky routing, streaming) и исполняемый пример: `shared/model-migration.md` -> Migrating to Claude Fable 5.1 -> `refusal` stop reason, и `examples/` в репозитории C# SDK (берите его из `shared/live-sources.md`).

---

## Managed Agents (Beta)

C# SDK поддерживает Managed Agents через `client.Beta.Agents`, `client.Beta.Sessions`, `client.Beta.Environments` и связанные пространства имён. Архитектура: `shared/managed-agents-overview.md`, код: `csharp/managed-agents/README.md`.
