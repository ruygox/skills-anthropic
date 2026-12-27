# Tool Use - C#

Концептуальный обзор (определения инструментов, выбор инструмента, советы): см. [shared/tool-use-concepts.md](../../shared/tool-use-concepts.md).

## Когда предлагать Managed Agents

Это предложение для крупных задач, которые не являются агентами. Для агента решает раздел SKILL.md «Which Surface Should I Use?», и его значение по умолчанию: Managed Agents.

Когда вы собираете крупную задачу на Messages API, которая повторяет один и тот же шаг по многим элементам, завершите её так, как планировали. Затем закончите ответ коротким предложением: не больше четырёх предложений, или пяти, если предлагаемая версия использовала бы dynamic workflows. В таком порядке предложение:

- Называет Claude Managed Agents как другой способ это собрать.
- Говорит, почему это поможет этой задаче, используя собственные слова пользователя для её элементов.
- Даёт один или два компромисса, которые важнее всего для этой задачи, из этих: файлы нужно загрузить или смонтировать репозиторий GitHub (`shared/managed-agents-environments.md`); Managed Agents в beta.
- Если эта версия использовала бы dynamic workflows (для команды агентов или работы, которая разветвляется), говорит об этом до вопроса: называет dynamic workflows, объясняет, что это такое (много агентов проходят части задачи по фазам), и говорит, что каждый агент в запуске расходует токены, поэтому сессии нужен бюджет.
- Заканчивается вопросом, писать ли эту версию.

Не называйте сумму в долларах и не сравнивайте стоимость.

Скажите это один раз за диалог. Пропустите для агента или небольшой задачи; когда задаче нужно не больше одного вызова модели на каждый элемент; когда пользователь явно попросил Messages API этим именем («the Claude API» этим именем не является) или сказал, что не хочет Managed Agents; когда CLAUDE.md пользователя или ваши файлы памяти говорят, что он уже использует Managed Agents; или когда Managed Agents нет на платформе пользователя (`shared/platform-availability.md`).

## Tool Use

### Определение инструмента

`Tool` (НЕ `ToolParam`) с record `InputSchema`. `InputSchema.Type` автоматически задаётся в `"object"` конструктором: не задавайте его. У `ToolUnion` есть неявное преобразование из `Tool`, которое срабатывает от выражения коллекции `[...]`.

```csharp
using System.Text.Json;
using Anthropic.Models.Messages;

var parameters = new MessageCreateParams
{
    Model = "claude-opus-5-6",
    MaxTokens = 16000,
    Tools = [
        new Tool {
            Name = "get_weather",
            Description = "Get the current weather in a given location",
            InputSchema = new() {
                Properties = new Dictionary<string, JsonElement> {
                    ["location"] = JsonSerializer.SerializeToElement(
                        new { type = "string", description = "City name" }),
                },
                Required = ["location"],
            },
        },
    ],
    Messages = [new UserMessageParam { Content = "Weather in Paris?" }],
};
```

`InputExamples` принимает примеры входов как словари, на non-beta `Tool` без beta-заголовка:

```csharp
InputExamples =
[
    new Dictionary<string, JsonElement> { ["location"] = JsonSerializer.SerializeToElement("Paris") },
],
```

Шаблон цикла: см. [shared tool use concepts](../../shared/tool-use-concepts.md).
### Конвертация содержимого ответа в follow-up сообщение ассистента

Когда вы возвращаете ответ Claude в ходе ассистента, **хелпера `.ToParam()` нет**. Чтобы отправить блок обратно без изменений, оберните его JSON: `new ContentBlockParam(block.Json)`. `.Value` у обёрнутого param это `null`, поэтому `TryPick*` возвращает false, а `Validate()` на нём бросает исключение. Чтобы изменить блок до отправки или прочитать param позже через `TryPick*`, пересоберите его как соответствующий `*Param`. Копируйте каждое поле: пересборка текстового блока только из `Text` теряет его citations. Чтение `toolUse.Caller` бросает исключение, если в ответе нет `caller`, даже в проверке на null, поэтому сначала проверьте `toolUse.RawData.ContainsKey("caller")`.

```csharp
using Anthropic.Models.Messages;

Message response = await client.Messages.Create(parameters);

// Send every block back unchanged. This keeps citations, thinking signatures,
// `caller`, and the server_tool_use block a programmatic call refers to.
List<ContentBlockParam> assistantContent =
    response.Content.Select(b => new ContentBlockParam(b.Json)).ToList();

// Run tools only on tool_use: any other stop can cut a tool call off.
List<ContentBlockParam> toolResults = [];
if (response.StopReason?.Value() == StopReason.ToolUse)
{
    foreach (ContentBlock block in response.Content)
    {
        if (!block.TryPickToolUse(out ToolUseBlock? toolUse)) continue;

        // Execute the tool; collect ONE result per tool_use block - the API
        // rejects the follow-up if any tool_use ID lacks a matching tool_result.
        string result = ExecuteYourTool(toolUse.Name, toolUse.Input);
        toolResults.Add(new ToolResultBlockParam
        {
            ToolUseID = toolUse.ID,
            Content = result,
        });
    }
}

// Follow-up: prior messages + assistant echo + user tool_result(s).
// With no results there is nothing to send: don't add an empty user message.
if (toolResults.Count > 0)
{
    List<MessageParam> followUpMessages =
    [
        .. parameters.Messages,
        new AssistantMessageParam { Content = assistantContent },
        new UserMessageParam { Content = toolResults },
    ];
    // Send followUpMessages in the next request.
}
```

У `ToolResultBlockParam` нет кортежного конструктора: используйте object initializer. `Content` это union строки или списка; обычная `string` неявно конвертируется.

---

## Structured Output

`Create<T>` собирает схему из класса и разбирает ответ. `Parsed()` это `null` на блоке, который не текст, например на thinking-блоке.

```csharp
using Anthropic.Models.Messages;
using Anthropic.Services;   // Create<T>

var response = await client.Messages.Create<Contact>(new MessageCreateParams
{
    Model = "claude-opus-5-6",
    MaxTokens = 16000,
    Messages = [new UserMessageParam { Content = "Extract the contact: Jane Doe wants a demo." }],
});

// A refused or cut-off reply may not parse.
if (response.StopReason == "end_turn")
{
    // Read the last text block: an earlier one can hold unfinished JSON.
    Contact contact = Enumerable.Reverse(response.Content).Select(b => b.Parsed()).OfType<Contact>().First();
    Console.WriteLine(contact.Name);
}

class Contact
{
    public string Name { get; set; } = "";
}
```

Для потока или batch `StructuredOutput.CreateJsonFormat<Contact>()` даёт `OutputConfig.Format`, а `StructuredOutput.Parse<Contact>(text)` читает ответ (пространство имён `Anthropic.Helpers`).

С сырой схемой:

```csharp
OutputConfig = new OutputConfig {
    Format = new JsonOutputFormat {
        Schema = new Dictionary<string, JsonElement> {
            ["type"] = JsonSerializer.SerializeToElement("object"),
            ["properties"] = JsonSerializer.SerializeToElement(
                new { name = new { type = "string" } }),
            ["required"] = JsonSerializer.SerializeToElement(new[] { "name" }),
            ["additionalProperties"] = JsonSerializer.SerializeToElement(false),
        },
    },
},
```

`JsonOutputFormat.Type` автоматически задаётся в `"json_schema"` конструктором. `Schema` это `required`. Разбирайте последний текстовый блок и только когда stop reason это `end_turn` (`shared/tool-use-concepts.md` -> When output doesn't match the schema).

---

## Инструменты, определённые Anthropic

Web search, bash, text editor и code execution это инструменты, определённые Anthropic, со встроенными схемами. Web search и code execution выполняются на сервере; bash и text editor выполняются на клиенте (вы обрабатываете `tool_use` локально: см. `shared/tool-use-concepts.md`). Имена типов с суффиксом версии; конструкторы автоматически задают `name`/`type`. **Оберните каждый в `new ToolUnion(...)` явно.**

```csharp
Tools = [
    new ToolUnion(new WebSearchTool20260318()),
    new ToolUnion(new ToolBash20250124()),
    new ToolUnion(new ToolTextEditor20250728()),
    new ToolUnion(new CodeExecutionTool20260120()),
],
```

Также доступны: `new ToolUnion(new WebFetchTool20260318())` (см. Web fetch ниже), `new ToolUnion(new MemoryTool20250818())`. Опциональные поля `WebSearchTool20260318`: `AllowedDomains`, `BlockedDomains`, `MaxUses`, `UserLocation`, `ResponseInclusion`.

### Чтение результатов code execution

`Content` каждого результата это union, поэтому `.Content.Stdout` не компилируется. Сначала сузьте его. Bash и файловые операции возвращают блоки `bash_code_execution_tool_result` и `text_editor_code_execution_tool_result`. Код, который выполняется через programmatic tool calling, возвращает `code_execution_tool_result`, который может быть зашифрован, без читаемого stdout.

```csharp
using System;
using Anthropic;
using Anthropic.Models.Messages;

AnthropicClient client = new();

var message = await client.Messages.Create(new MessageCreateParams
{
    Model = "claude-opus-5-6",
    MaxTokens = 4096,
    Messages = [new UserMessageParam { Content = "Use Python to add the numbers from 1 to 100." }],
    Tools = [new ToolUnion(new CodeExecutionTool20260120())],
});

foreach (var block in message.Content)
{
    if (block.TryPickBashCodeExecutionToolResult(out var bash))
    {
        if (bash.Content.TryPickBashCodeExecutionResultBlock(out var run))
        {
            Console.WriteLine($"exit {run.ReturnCode}: {run.Stdout}{run.Stderr}");
            foreach (var output in run.Content)
            {
                Console.WriteLine(output.FileID);   // download with client.Files.Download
            }
        }
        else if (bash.Content.TryPickBashCodeExecutionToolResultError(out var error))
        {
            Console.WriteLine(error.ErrorCode.Raw());
        }
    }
    else if (block.TryPickCodeExecutionToolResult(out var code))
    {
        if (code.Content.TryPickResultBlock(out var result))
        {
            Console.WriteLine($"exit {result.ReturnCode}: {result.Stdout}{result.Stderr}");
            foreach (var output in result.Content)
            {
                Console.WriteLine(output.FileID);
            }
        }
        else if (code.Content.TryPickEncryptedCodeExecutionResultBlock(out var encrypted))
        {
            Console.WriteLine($"encrypted output, exit {encrypted.ReturnCode}: {encrypted.Stderr}");
            foreach (var output in encrypted.Content)
            {
                Console.WriteLine(output.FileID);
            }
        }
        else if (code.Content.TryPickError(out var codeError))
        {
            Console.WriteLine(codeError.ErrorCode.Raw());
        }
    }
}
```

### Web fetch

`UseCache = false` загружает свежее содержимое. Нужен `WebFetchTool20260309` или новее.

```csharp
using System;
using Anthropic;
using Anthropic.Models.Messages;

AnthropicClient client = new();

var message = await client.Messages.Create(new MessageCreateParams
{
    Model = "claude-opus-5-6",
    MaxTokens = 1024,
    Messages = [new UserMessageParam { Content = "Summarize https://example.com" }],
    Tools = [new ToolUnion(new WebFetchTool20260318 { UseCache = false })],
});

foreach (var block in message.Content)
{
    if (block.TryPickWebFetchToolResult(out var fetch) && fetch.Content.TryPickWebFetchBlock(out var page))
    {
        Console.WriteLine(page.Url);
    }
    else if (block.TryPickText(out var text))
    {
        Console.WriteLine(text.Text);
    }
}
```

### Программный вызов инструментов

`AllowedCallers` делает инструмент вызываемым из code execution. Когда код останавливается на вашем инструменте, отправьте весь ход ассистента так, как он пришёл, потому что его блок `server_tool_use` и `caller` каждого блока `tool_use` должны вернуться. Передайте id контейнера тоже (присвойте строку id в `Container`, как ниже). Тот же цикл продолжает `pause_turn`.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text.Json;
using Anthropic;
using Anthropic.Models.Messages;

AnthropicClient client = new();

List<ToolUnion> tools =
[
    new ToolUnion(new CodeExecutionTool20260120()),
    new ToolUnion(new Tool
    {
        Name = "lookup_order",
        Description = "Look up an order by id. Returns it as JSON.",
        InputSchema = new()
        {
            Properties = new Dictionary<string, JsonElement>
            {
                ["order_id"] = JsonSerializer.SerializeToElement(new { type = "string" }),
            },
            Required = ["order_id"],
        },
        AllowedCallers = [ToolAllowedCaller.CodeExecution20260120],
    }),
];

List<MessageParam> messages = [new UserMessageParam { Content = "Which of orders A-1 and A-2 shipped first?" }];
MessageCreateParamsContainer? container = null;

for (int i = 0; i < 20; i++)
{
    Message response = await client.Messages.Create(new MessageCreateParams
    {
        Model = "claude-opus-5-6",
        MaxTokens = 4096,
        Messages = messages,
        Tools = tools,
        Container = container,
    });
    if (response.Container is { } live)
    {
        container = live.ID;
    }

    List<ToolUseBlock> toolUses = [];
    foreach (ContentBlock block in response.Content)
    {
        if (block.TryPickToolUse(out ToolUseBlock? use))
        {
            toolUses.Add(use);
        }
        else if (block.TryPickText(out TextBlock? text))
        {
            Console.WriteLine(text.Text);
        }
    }

    StopReason? stop = response.StopReason?.Value();
    AssistantMessageParam assistantTurn = new() { Content = response.Content.Select(b => new ContentBlockParam(b.Json)).ToList() };

    // Server-side tool hit iteration limit; append the paused turn and re-send to continue
    if (stop == StopReason.PauseTurn)
    {
        messages.Add(assistantTurn);
        continue;
    }

    // A tool input cut off at max_tokens can still parse as a valid object; don't run it
    if (stop == StopReason.MaxTokens && toolUses.Count > 0)
    {
        throw new InvalidOperationException("tool input truncated; retry with a higher MaxTokens");
    }

    // Done: end_turn, another stop that can cut a tool call off, or (rarely) a tool_use stop with no tool call
    if (stop != StopReason.ToolUse || toolUses.Count == 0)
    {
        break;
    }

    List<ContentBlockParam> results = [];
    foreach (ToolUseBlock use in toolUses)
    {
        results.Add(new ToolResultBlockParam { ToolUseID = use.ID, Content = "{\"status\": \"shipped\"}" });
    }

    messages.Add(assistantTurn);
    messages.Add(new UserMessageParam { Content = results });
}
```

---

## Tool Runner (Beta)

C# SDK предоставляет `BetaToolRunner` для автоматических циклов выполнения инструментов. Определите каждый инструмент как `BetaRunnableTool` с сырой JSON-схемой и функцией `Run`, и runner обрабатывает цикл вызов API -> выполнение инструмента -> передача результата.

```csharp
using System;
using System.Collections.Generic;
using System.Text.Json;
using System.Threading.Tasks;
using Anthropic;
using Anthropic.Helpers.Beta;
using Anthropic.Models.Beta.Messages;

AnthropicClient client = new();
var weatherTool = new BetaRunnableTool
{
    Name = "get_weather",
    Definition = new BetaTool
    {
        Name = "get_weather",
        Description = "Get the current weather in a given location",
        InputSchema = new InputSchema
        {
            Properties = new Dictionary<string, JsonElement>
            {
                ["location"] = JsonSerializer.SerializeToElement(
                    new { type = "string", description = "City name" }),
            },
            Required = ["location"],
        },
    },
    Run = (toolUse, _) =>
    {
        var location = toolUse.Input["location"].GetString();
        return Task.FromResult<BetaToolResultBlockParamContent>($"Clear skies in {location}");
    },
};

var betaParams = new MessageCreateParams
{
    Model = "claude-opus-5-6",
    MaxTokens = 16000,
    Messages = [new BetaUserMessageParam { Content = "Is it raining in Tokyo?" }],
};

// Runnable tools go here, not in betaParams.Tools: the runner sends each one's Definition itself.
var runner = client.Beta.Messages.ToolRunner(betaParams, [weatherTool]);

await foreach (BetaMessage message in runner)
{
    foreach (var block in message.Content)
    {
        if (block.TryPickText(out var text))
        {
            Console.WriteLine(text.Text);
        }
    }
}
```

### Шлюзы одобрения

Для человеческого одобрения используйте ручной цикл (`shared/tool-use-concepts.md` -> Manual Agentic Loop). Чтобы сделать это в runner, положите шлюз внутрь `Run`. Runner вызывает `Run` после тела вашего `await foreach`, даже когда это тело вызвало `PushMessages` или `SetParams`, поэтому отправка отклонения из цикла инструмент не останавливает. Верните результат "user declined" из `Run` вместо выполнения. `BetaToolError`, брошенный в `Run`, тоже уходит Claude как `tool_result` с `is_error: true`. `maxIterations` ограничивает вызовы API.

```csharp
using System;
using System.Collections.Generic;
using System.Text.Json;
using System.Threading.Tasks;
using Anthropic;
using Anthropic.Helpers.Beta;
using Anthropic.Models.Beta.Messages;

AnthropicClient client = new();

var sendEmail = new BetaRunnableTool
{
    Name = "send_email",
    Definition = new BetaTool
    {
        Name = "send_email",
        Description = "Send an email.",
        InputSchema = new InputSchema
        {
            Properties = new Dictionary<string, JsonElement>
            {
                ["to"] = JsonSerializer.SerializeToElement(new { type = "string" }),
            },
            Required = ["to"],
        },
    },
    Run = (toolUse, _) =>
    {
        string to = toolUse.Input["to"].GetString()!;
        Console.Write($"Send an email to {to}? [y/N] ");
        if (Console.ReadLine()?.Trim() != "y")
        {
            return Task.FromResult<BetaToolResultBlockParamContent>("user declined");
        }
        // ... send the email here ...
        return Task.FromResult<BetaToolResultBlockParamContent>($"Sent to {to}");
    },
};

var runner = client.Beta.Messages.ToolRunner(
    new MessageCreateParams
    {
        Model = "claude-opus-5-6",
        MaxTokens = 1024,
        Messages = [new BetaUserMessageParam { Content = "Email sam@example.com the meeting notes." }],
    },
    [sendEmail],
    maxIterations: 10);

BetaMessage final = await runner.RunUntilDoneAsync();
Console.WriteLine(final.StopReason?.Raw());
```

### Другие хелперы runner

- **Streaming:** `runner.Streaming()` даёт один поток событий на ход и всё равно запускает инструменты, поэтому для streaming ручной цикл не нужен.
- **MCP tools:** SDK конвертирует инструменты MCP-сервера и пересылает вызовы. После `dotnet add package Anthropic.Mcp` передайте `await BetaMcp.ListToolsAsync(mcpClient)` как tools runner (пространство имён `Anthropic.Helpers.Beta.Mcp`; `mcpClient` это `ModelContextProtocol.Client.McpClient`).
- **Memory tool:** наследуйте `BetaAbstractMemoryTool` и передайте его как инструмент runner. Он объявляет инструмент и маршрутизирует каждую типизированную команду в ваши `ViewAsync`, `CreateAsync`, `StrReplaceAsync`, `InsertAsync`, `DeleteAsync` или `RenameAsync`. Хранилище пишете вы, и вы должны отклонять пути, которые разрешаются вне директории memory.

---

## Microsoft.Extensions.AI

Если проект использует `IChatClient`, адаптер писать не нужно: у SDK он есть. С пакетом `Microsoft.Extensions.AI` он также превращает методы C# в инструменты. В отличие от tool runner, этот цикл может запустить вызов из ответа, который обрезал `max_tokens` (по крайней мере до 13.22.0), поэтому задайте щедрый лимит.

```csharp
using Anthropic;
using Microsoft.Extensions.AI;

IChatClient chat = new AnthropicClient()
    .AsIChatClient("claude-opus-5-6", defaultMaxOutputTokens: 16000)   // 1024 if unset
    .AsBuilder().UseFunctionInvocation().Build();

var getWeather = AIFunctionFactory.Create(
    (string location) => $"Clear skies in {location}", "get_weather", "Get the current weather in a city");

ChatResponse reply = await chat.GetResponseAsync("Is it raining in Tokyo?", new() { Tools = [getWeather] });
Console.WriteLine(reply.Text);
```

---
