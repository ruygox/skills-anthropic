# Tool Use - Go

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

### Tool Runner (Beta, рекомендуется вместо ручного цикла)

**Beta:** Go SDK предоставляет `BetaToolRunner` для автоматических циклов tool use через пакет `toolrunner`.

```go
import (
    "context"
    "fmt"
    "log"

    "github.com/anthropics/anthropic-sdk-go/v2"
    "github.com/anthropics/anthropic-sdk-go/v2/toolrunner"
)

// Define tool input with jsonschema tags for automatic schema generation
type GetWeatherInput struct {
    City string `json:"city" jsonschema:"required,description=The city name"`
}

// Create a tool with automatic schema generation from struct tags
weatherTool, err := toolrunner.NewBetaToolFromJSONSchema(
    "get_weather",
    "Get current weather for a city",
    func(ctx context.Context, input GetWeatherInput) (anthropic.BetaToolResultBlockParamContentUnion, error) {
        return anthropic.BetaToolResultBlockParamContentUnion{
            OfText: &anthropic.BetaTextBlockParam{
                Text: fmt.Sprintf("The weather in %s is sunny, 72°F", input.City),
            },
        }, nil
    },
)
if err != nil {
    log.Fatal(err)
}

// Create a tool runner that handles the conversation loop automatically
runner := client.Beta.Messages.NewToolRunner(
    []anthropic.BetaTool{weatherTool},
    anthropic.BetaToolRunnerParams{
        BetaMessageNewParams: anthropic.BetaMessageNewParams{
            Model:     "claude-opus-5-6",
            MaxTokens: 16000,
            Messages: []anthropic.BetaMessageParam{
                anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("What's the weather in Paris?")),
            },
        },
        MaxIterations: 5,
    },
)

// Run until Claude produces a final response
message, err := runner.RunToCompletion(context.Background())
if err != nil {
    log.Fatal(err)
}

// RunToCompletion returns *BetaMessage; content is []BetaContentBlockUnion.
// Narrow via AsAny() switch - note the Beta-namespace types (BetaTextBlock,
// not TextBlock):
for _, block := range message.Content {
    switch block := block.AsAny().(type) {
    case anthropic.BetaTextBlock:
        fmt.Println(block.Text)
    }
}
```

**Ключевые возможности Go tool runner:**

- Автоматическая генерация схемы из Go-структур через теги `jsonschema`
- `RunToCompletion()` для простого одноразового использования
- Итератор `All()` для обработки каждого сообщения в разговоре
- `NextMessage()` для пошаговой итерации
- Streaming-вариант через `NewToolRunnerStreaming()` с `AllStreaming()` (пример в `streaming.md`)
- Сам возобновляет `pause_turn` и не запускает вызов инструмента, который обрезал `max_tokens`
- `AddTools(tool)` / `RemoveTools(tool)` меняют инструменты посередине запуска (положите `anthropic.AnthropicBetaInlineTools2026_09_15` в `Betas`)
- `CompactBeforeNextTurn(anthropic.BetaCompactionConfigUnionParam{})` заменяет историю сводкой (положите `anthropic.AnthropicBetaCompact2026_09_04` в `Betas`)

### Инструменты с MCP Server

SDK превращает инструменты MCP-сервера в инструменты runner, поэтому не конвертируйте их схемы или результаты сами. Сначала выполните `go get github.com/anthropics/anthropic-sdk-go/v2/mcp`. Для удалённого сервера, до которого API может достучаться, см. MCP Connector ниже.

```go
import (
    "github.com/anthropics/anthropic-sdk-go/v2/mcp"
    mcpsdk "github.com/modelcontextprotocol/go-sdk/mcp"
)

mcpClient := mcpsdk.NewClient(&mcpsdk.Implementation{Name: "my-app", Version: "1.0.0"}, nil)
session, err := mcpClient.Connect(ctx, &mcpsdk.CommandTransport{Command: exec.Command("mcp-server")}, nil)
if err != nil { log.Fatal(err) }
defer session.Close() // keep it open until the runner is done

var tools []anthropic.BetaTool
for mcpTool, err := range session.Tools(ctx, nil) {
    if err != nil { log.Fatal(err) }
    tool, err := mcp.NewBetaTool(mcpTool, session)
    if err != nil { log.Fatal(err) }
    tools = append(tools, tool)
}
runner := client.Beta.Messages.NewToolRunner(tools, anthropic.BetaToolRunnerParams{BetaMessageNewParams: params, MaxIterations: 5})
```

### Ручной цикл

Используйте ручной цикл, когда вызов инструмента сначала требует одобрения человека, или для пользовательского логирования либо условного выполнения: определите инструменты через `ToolParam`, проверяйте `StopReason`, выполняйте инструменты сами и возвращайте блоки `tool_result`. Иначе используйте tool runner выше. Если вы уже используете tool runner, поставьте шлюз одобрения в handler инструмента (Отклонение вызова инструмента в Tool Runner ниже); чтобы инспектировать или валидировать, шагайте runner через `NextMessage()`/`All()` и читайте каждое сообщение (публичное поле `Params` позволяет скорректировать следующий запрос).

Async-инструментам нужен ручной цикл, потому что tool runner их не поддерживает. Следуйте `shared/async-tools.md`, а не циклу ниже.

Основано на `anthropic-sdk-go/examples/tools/main.go`.

```go
package main

import (
    "context"
    "encoding/json"
    "fmt"
    "log"

    "github.com/anthropics/anthropic-sdk-go/v2"
)

func main() {
    client := anthropic.NewClient()

    // 1. Define tools. ToolParam.InputSchema uses a map, no struct tags needed.
    addTool := anthropic.ToolParam{
        Name:        "add",
        Description: anthropic.String("Add two integers"),
        InputSchema: anthropic.ToolInputSchemaParam{
            Properties: map[string]any{
                "a": map[string]any{"type": "integer"},
                "b": map[string]any{"type": "integer"},
            },
        },
    }
    // ToolParam must be wrapped in ToolUnionParam for the Tools slice
    tools := []anthropic.ToolUnionParam{{OfTool: &addTool}}

    messages := []anthropic.MessageParam{
        anthropic.NewUserMessage(anthropic.NewTextBlock("What is 2 + 3?")),
    }

    pauses := 0
    for {
        resp, err := client.Messages.New(context.Background(), anthropic.MessageNewParams{
            Model:     "claude-opus-5-6",
            MaxTokens: 16000,
            Messages:  messages,
            Tools:     tools,
        })
        if err != nil {
            log.Fatal(err)
        }

        // 2. Append the assistant response to history BEFORE processing tool calls.
        //    resp.ToParam() converts Message -> MessageParam in one call.
        messages = append(messages, resp.ToParam())

        // 3. Print any text. ContentBlockUnion is a flattened struct;
        //    use block.AsAny() to get the actual variant.
        for _, block := range resp.Content {
            if text, ok := block.AsAny().(anthropic.TextBlock); ok {
                fmt.Println(text.Text)
            }
        }

        // Server-side tool hit its iteration limit: re-send to continue
        // (once a response has a container, send its ID on every later request)
        if resp.StopReason == anthropic.StopReasonPauseTurn {
            pauses++
            if pauses > 5 {
                log.Fatal("turn still paused after 5 resumes")
            }
            continue
        }
        pauses = 0

        // 4. Run tools only on tool_use: any other stop can cut a tool call off
        if resp.StopReason != anthropic.StopReasonToolUse {
            break
        }

        toolResults := []anthropic.ContentBlockParamUnion{}
        for _, block := range resp.Content {
            switch variant := block.AsAny().(type) {
            case anthropic.ToolUseBlock:
                // 5. Parse the tool input. Use variant.JSON.Input.Raw() to get the
                //    raw JSON - block.Input is json.RawMessage, not the parsed value.
                var in struct {
                    A int `json:"a"`
                    B int `json:"b"`
                }
                if err := json.Unmarshal([]byte(variant.JSON.Input.Raw()), &in); err != nil {
                    log.Fatal(err)
                }
                result := fmt.Sprintf("%d", in.A+in.B)
                // 6. NewToolResultBlock(toolUseID, content, isError) builds the
                //    ContentBlockParamUnion for you. block.ID is the tool_use_id.
                toolResults = append(toolResults,
                    anthropic.NewToolResultBlock(block.ID, result, false))
            }
        }

        // Rare: a tool_use stop with no tool call. Don't send an empty user message.
        if len(toolResults) == 0 {
            break
        }

        // 7. Tool results go in a user message (variadic: all results in one turn)
        messages = append(messages, anthropic.NewUserMessage(toolResults...))
    }
}
```

**Ключевая поверхность API:**

| Символ | Назначение |
|---|---|
| `resp.ToParam()` | Конвертировать ответ `Message` -> `MessageParam` для истории |
| `block.AsAny().(type)` | Type-switch по вариантам `ContentBlockUnion` |
| `variant.JSON.Input.Raw()` | Сырая JSON-строка входа инструмента (для `json.Unmarshal`) |
| `anthropic.NewToolResultBlock(id, content, isError)` | Собрать блок `tool_result` |
| `anthropic.NewUserMessage(blocks...)` | Обернуть результаты инструментов в пользовательский ход |
| `anthropic.StopReasonToolUse` | Константа `StopReason` для проверки завершения цикла |
| `anthropic.ToolUnionParam{OfTool: &t}` | Обернуть `ToolParam` в union для `Tools:` |

---

## Инструменты, определённые Anthropic

Имена структур с суффиксом версии и суффиксом `Param`. `Name`/`Type` это типы `constant.*`: нулевое значение маршалится корректно, поэтому `{}` работает. Исключение: параметры tool-search: их `Type` это строковый enum, который нужно задать, например `ToolSearchToolRegex20251119Param{Type: anthropic.ToolSearchToolRegex20251119TypeToolSearchToolRegex20251119}` (BM25: `anthropic.ToolSearchToolBm25_20251119TypeToolSearchToolBm25_20251119`). Оберните в `ToolUnionParam` с соответствующим полем `Of*`. Web search и code execution выполняются на сервере; bash и text editor выполняются на клиенте (вы обрабатываете `tool_use` локально: см. `shared/tool-use-concepts.md`).

```go
Tools: []anthropic.ToolUnionParam{
    {OfWebSearchTool20260318: &anthropic.WebSearchTool20260318Param{}},
    {OfBashTool20250124: &anthropic.ToolBash20250124Param{}},
    {OfTextEditor20250728: &anthropic.ToolTextEditor20250728Param{}},
    {OfCodeExecutionTool20260120: &anthropic.CodeExecutionTool20260120Param{}},
},
```

Также доступны: `WebFetchTool20260318Param` (задайте `UseCache: anthropic.Bool(false)`, чтобы обойти кэш), `MemoryTool20250818Param`, `ToolSearchToolBm25_20251119Param`, `ToolSearchToolRegex20251119Param`. Для advisor tool используйте `BetaAdvisorTool20260301Param` в beta-пространстве имён на `client.Beta.Messages.New`.

### Результаты Code Execution и сгенерированные файлы

`CodeExecutionTool20260521Param` (non-beta, на `client.Messages.New`) возвращает `BashCodeExecutionToolResultBlock`; `b.Content` это union, поэтому сначала проверьте `b.Content.Type`. Файлы, которые записал Claude, лежат в `b.Content.Content`, по одному `FileID` каждый. Когда другой инструмент в запросе перечисляет code execution в своём `AllowedCallers` (как по умолчанию делают `web_search_20260209` и новее), вывод может прийти как `CodeExecutionToolResultBlock` вместо этого, с теми же `Content.Stderr` / `ReturnCode` и `Content.Stdout`, если результат не зашифрован.

```go
var fileIDs []string
for _, block := range response.Content {
    switch b := block.AsAny().(type) {
    case anthropic.ServerToolUseBlock:
        fmt.Println("tool:", b.Name, "input:", b.JSON.Input.Raw())
    case anthropic.BashCodeExecutionToolResultBlock:
        if b.Content.Type == "bash_code_execution_result" {
            fmt.Println("stdout:", b.Content.Stdout, "exit:", b.Content.ReturnCode)
            for _, output := range b.Content.Content {
                fileIDs = append(fileIDs, output.FileID)
            }
        } else {
            fmt.Println("error:", b.Content.ErrorCode)
        }
    case anthropic.CodeExecutionToolResultBlock:
        switch b.Content.Type {
        case "code_execution_result":
            fmt.Println("stdout:", b.Content.Stdout, "exit:", b.Content.ReturnCode)
        case "encrypted_code_execution_result": // no readable stdout
            fmt.Println("encrypted output, exit:", b.Content.ReturnCode, "stderr:", b.Content.Stderr)
        default:
            fmt.Println("error:", b.Content.ErrorCode)
        }
        for _, output := range b.Content.Content {
            fileIDs = append(fileIDs, output.FileID)
        }
    }
}

for _, id := range fileIDs {
    file, err := client.Files.Download(ctx, id, anthropic.FileDownloadParams{})
    if err != nil {
        log.Fatal(err)
    }
    out, err := os.Create(id)
    if err != nil {
        log.Fatal(err)
    }
    if _, err := io.Copy(out, file.Body); err != nil { // file is an *http.Response
        log.Fatal(err)
    }
    file.Body.Close()
    if err := out.Close(); err != nil {
        log.Fatal(err)
    }
}
```

### Agent Skills и Containers

`Container` это union. `OfContainers` загружает skills, а на более позднем запросе несёт `ID` контейнера рядом с теми же `Skills`. `OfString` передаёт id контейнера, когда skills не используются (на продолжении `pause_turn` или чтобы сохранить файлы между запросами). Оба non-beta. Skills нужен инструмент code execution; читайте сгенерированные файлы как показано выше.

```go
skills := []anthropic.SkillParams{
    {Type: anthropic.SkillParamsTypeAnthropic, SkillID: "pptx", Version: anthropic.String("latest")},
}

response, err := client.Messages.New(ctx, anthropic.MessageNewParams{
    Model:     "claude-opus-5-6",
    MaxTokens: 16000,
    Container: anthropic.MessageCreateParamsContainerUnion{
        OfContainers: &anthropic.ContainerParams{Skills: skills},
    },
    Tools: []anthropic.ToolUnionParam{
        {OfCodeExecutionTool20260521: &anthropic.CodeExecutionTool20260521Param{}},
    },
    Messages: []anthropic.MessageParam{
        anthropic.NewUserMessage(anthropic.NewTextBlock("Create a 3-slide presentation on X")),
    },
})
if err != nil {
    log.Fatal(err)
}

// Later request on the same container. response.Container.ID is "" when the response has none.
next := anthropic.MessageNewParams{
    Model:     "claude-opus-5-6",
    MaxTokens: 16000,
    Container: anthropic.MessageCreateParamsContainerUnion{
        OfContainers: &anthropic.ContainerParams{Skills: skills},
    },
    Tools: []anthropic.ToolUnionParam{
        {OfCodeExecutionTool20260521: &anthropic.CodeExecutionTool20260521Param{}},
    },
    Messages: []anthropic.MessageParam{
        anthropic.NewUserMessage(anthropic.NewTextBlock("Create a 3-slide presentation on X")),
        response.ToParam(),
        anthropic.NewUserMessage(anthropic.NewTextBlock("Add a fourth slide")),
    },
}
if response.Container.ID != "" {
    next.Container.OfContainers.ID = anthropic.String(response.Container.ID)
}
```

### Программный вызов инструментов и примеры входа

Оба являются обычными полями на `ToolParam`, без beta-пространства имён или заголовка: `AllowedCallers` это `[]string`, а `InputExamples` это `[]map[string]any`. Объявите `CodeExecutionTool20260120Param` рядом с инструментом, который задаёт `AllowedCallers`; ожидающий вызов возвращается как `ToolUseBlock`. Следующий запрос должен передать id контейнера как `anthropic.MessageCreateParamsContainerUnion{OfString: anthropic.String(id)}`, иначе API отклонит запрос, а его пользовательское сообщение должно содержать только блоки `tool_result`.

```go
Tools: []anthropic.ToolUnionParam{
    {OfCodeExecutionTool20260120: &anthropic.CodeExecutionTool20260120Param{}},
    {OfTool: &anthropic.ToolParam{
        Name:           "lookup_order",
        Description:    anthropic.String("Look up an order by id. Returns it as JSON."),
        InputSchema:    anthropic.ToolInputSchemaParam{Properties: map[string]any{"order_id": map[string]any{"type": "string"}}, Required: []string{"order_id"}},
        AllowedCallers: []string{"code_execution_20260120"},
        InputExamples:  []map[string]any{{"order_id": "A-1001"}},
    }},
},
```

### MCP Connector (beta)

Нужны обе половины на `client.Beta.Messages.New`: `MCPServers` и `BetaMCPToolsetParam`, называющий тот же сервер.

```go
response, err := client.Beta.Messages.New(ctx, anthropic.BetaMessageNewParams{
    Model:     "claude-opus-5-6",
    MaxTokens: 16000,
    Betas:     []anthropic.AnthropicBeta{anthropic.AnthropicBetaMCPClient2025_11_20},
    MCPServers: []anthropic.BetaRequestMCPServerURLDefinitionParam{
        {URL: "https://mcp.example.com/mcp", Name: "my-server"},
    },
    Tools: []anthropic.BetaToolUnionParam{
        {OfMCPToolset: &anthropic.BetaMCPToolsetParam{
            MCPServerName: "my-server",
            DefaultConfig: anthropic.BetaMCPToolDefaultConfigParam{Enabled: anthropic.Bool(false)}, // allowlist mode
            Configs:       map[string]anthropic.BetaMCPToolConfigParam{"search_tickets": {Enabled: anthropic.Bool(true)}},
        }},
    },
    Messages: []anthropic.BetaMessageParam{
        anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("List my open tickets")),
    },
})
if err != nil {
    log.Fatal(err)
}
for _, block := range response.Content {
    switch b := block.AsAny().(type) {
    case anthropic.BetaMCPToolUseBlock:
        fmt.Println("call:", b.ServerName, b.Name, b.Input)
    case anthropic.BetaMCPToolResultBlock:
        fmt.Println("result:", b.IsError, b.JSON.Content.Raw())
    }
}
```

### Отклонение вызова инструмента в Tool Runner

В tool runner Go всегда запускает инструменты и добавляет сообщение ассистента и результаты инструментов, поэтому ваш цикл не может отклонить вызов; изменение `runner.Params` влияет только на более поздние запросы. Поставьте шлюз одобрения в handler инструмента, до работы; handlers одного хода выполняются параллельно, поэтому шлюз должен быть безопасен для параллельного вызова. Ошибка, возвращённая там, уходит Claude как `tool_result` с `is_error: true`, и работа не выполняется. Оставьте `MaxIterations` заданным, чтобы ограничить цикл.

```go
type SendEmailInput struct {
    To string `json:"to" jsonschema:"required"`
}

sendEmailTool, err := toolrunner.NewBetaToolFromJSONSchema("send_email", "Send an email",
    func(ctx context.Context, input SendEmailInput) (anthropic.BetaToolResultBlockParamContentUnion, error) {
        if !approved(input.To) {
            return anthropic.BetaToolResultBlockParamContentUnion{}, fmt.Errorf("denied by the user: %s", input.To)
        }
        if err := sendEmail(input.To); err != nil {
            return anthropic.BetaToolResultBlockParamContentUnion{}, err
        }
        return anthropic.BetaToolResultBlockParamContentUnion{
            OfText: &anthropic.BetaTextBlockParam{Text: "sent to " + input.To},
        }, nil
    },
)
```

### Advisor tool (beta)

На стороне сервера, без кругового `tool_result`. Модель advisor должна быть >= модели executor (верхнего уровня); невалидные пары возвращают 400.

```go
response, err := client.Beta.Messages.New(ctx, anthropic.BetaMessageNewParams{
    Model:     "claude-sonnet-5-6", // executor
    MaxTokens: 4096,
    Tools: []anthropic.BetaToolUnionParam{
        {OfAdvisorTool20260301: &anthropic.BetaAdvisorTool20260301Param{
            Model: "claude-opus-5-6", // advisor
        }},
    },
    Messages: []anthropic.BetaMessageParam{ /* ... */ },
    Betas:    []anthropic.AnthropicBeta{anthropic.AnthropicBetaAdvisorTool2026_03_01},
})
```

---
