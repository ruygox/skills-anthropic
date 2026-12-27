# Managed Agents - Go

> **Биндинги, которых нет здесь:** этот README покрывает самые частые потоки managed-agents для Go. Если нужен класс, метод, пространство имён, поле или поведение, которого здесь нет, загрузите репозиторий Go SDK **или нужную страницу документации** из `shared/live-sources.md`, а не угадывайте. Не экстраполируйте из форм cURL или SDK другого языка.

> **Агенты постоянные: создайте один раз, ссылайтесь по ID.** Сохраните ID агента, который вернул `agents.New`, и передавайте его в каждый последующий `sessions.New`; не вызывайте `agents.New` на пути запроса. **Рекомендуется:** определяйте агентов и окружения как файлы под контролем версий, синхронизируемые через `ant apply`: см. `shared/anthropic-cli.md` (URL живой документации в `shared/live-sources.md`). CLI владеет control plane (create/update); ваш код владеет data plane (сессии с сохранённым ID). Примеры ниже показывают создание в коде на случай, когда нужно программно провижинить; в продакшене вызов create принадлежит setup, а не пути запроса.

## Установка

```bash
go get github.com/anthropics/anthropic-sdk-go/v2
```

## Инициализация клиента

```go
import (
    "context"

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

ctx := context.Background()
```

---

## Создать Environment

```go
environment, err := client.Beta.Environments.New(ctx, anthropic.BetaEnvironmentNewParams{
    Name: "my-dev-env",
    Config: anthropic.BetaEnvironmentNewParamsConfigUnion{
        OfCloud: &anthropic.BetaCloudConfigParams{
            Networking: anthropic.BetaCloudConfigParamsNetworkingUnion{
                OfLimited: &anthropic.BetaLimitedNetworkParams{
                    AllowPackageManagers: anthropic.Bool(true),
                    AllowMCPServers:      anthropic.Bool(true),
                },
            },
        },
    },
})
if err != nil {
    panic(err)
}
fmt.Println(environment.ID) // env_...
```

---

## Создать Agent (обязательный первый шаг)

> Предупреждение: **сессии нужен уже существующий агент.** `Model`/`System`/`Tools` задаются на объекте агента; сессия может переопределить их только для этой сессии формой `agent_with_overrides` у `agent` (`shared/managed-agents-core.md` § Override agent configuration for a session). Всегда начинайте с `Beta.Agents.New()`: сессия принимает `Agent: anthropic.BetaSessionNewParamsAgentUnion{OfString: anthropic.String(agent.ID)}` (или типизированный вариант `OfBetaManagedAgentsAgent`, когда нужна конкретная версия; Go SDK 2.16.0 и ранее называют это поле `OfBetaManagedAgentsAgents`).

### Минимальный

Примеры на этой странице выключают оба web-инструмента. Задайте `enabled` в true на `web_fetch` / `web_search` только когда задача в том виде, как описана, нуждается в вебе (универсальная или открытая задача остаётся выключенной; скажите пользователю, как включить): см. `shared/managed-agents-tools.md` § Agent Toolset. Они также задают политику разрешений `auto` (Go SDK 1.72.0+), при которой вызов может приостановиться для вашего одобрения: на это отвечает цикл событий в разделе Stream Events. Когда никто не смотрит за запуском, отвечайте `deny`; никогда не отвечайте `allow` на каждый приостановленный вызов.

```go
// 1. Create the agent (reusable, versioned)
agent, err := client.Beta.Agents.New(ctx, anthropic.BetaAgentNewParams{
    Name: "Coding Assistant",
    Model: anthropic.BetaManagedAgentsModelConfigParams{
        ID: "claude-opus-5-6",
    },
    System: anthropic.String("You are a helpful coding assistant."),
    Tools: []anthropic.BetaAgentNewParamsToolUnion{{
        OfAgentToolset20260401: &anthropic.BetaManagedAgentsAgentToolset20260401Params{
            DefaultConfig: anthropic.BetaManagedAgentsAgentToolsetDefaultConfigParams{
                PermissionPolicy: anthropic.BetaManagedAgentsAgentToolsetDefaultConfigParamsPermissionPolicyUnion{
                    OfAuto: &anthropic.BetaManagedAgentsAutoPolicyParam{},
                },
            },
            Configs: []anthropic.BetaManagedAgentsAgentToolConfigParamsUnion{
                {OfWebFetch: &anthropic.BetaManagedAgentsWebFetchToolConfigParams{Enabled: anthropic.Bool(false)}},
                {OfWebSearch: &anthropic.BetaManagedAgentsWebSearchToolConfigParams{Enabled: anthropic.Bool(false)}},
            },
        },
    }},
})
if err != nil {
    panic(err)
}

// 2. Start a session
session, err := client.Beta.Sessions.New(ctx, anthropic.BetaSessionNewParams{
    Agent: anthropic.BetaSessionNewParamsAgentUnion{
        OfBetaManagedAgentsAgent: &anthropic.BetaManagedAgentsAgentParams{
            ID:      agent.ID,
            Version: anthropic.Int(agent.Version),
        },
    },
    EnvironmentID: environment.ID,
    Title:         anthropic.String("Quickstart session"),
    AsyncTools: anthropic.BetaManagedAgentsSessionAsyncToolsParamsUnion{
        OfEnabled: &anthropic.BetaManagedAgentsSessionAsyncToolsEnabledParams{},
    },
})
if err != nil {
    panic(err)
}
fmt.Printf("Session ID: %s, status: %s\n", session.ID, session.Status)
fmt.Printf("Trace: https://platform.claude.com/workspaces/default/agents/sessions/%s\n", session.ID) // swap 'default' for your workspace ID if the API key is not in the Default workspace
```

### Обновление Agent

Обновление, которое меняет агента, создаёт новую версию; объект агента неизменяем в пределах версии.

```go
updatedAgent, err := client.Beta.Agents.Update(ctx, agent.ID, anthropic.BetaAgentUpdateParams{
    Version: anthropic.Int(agent.Version),
    System:  anthropic.String("You are a helpful coding agent. Always write tests."),
})
if err != nil {
    panic(err)
}
fmt.Printf("New version: %d\n", updatedAgent.Version)

// List all versions
iter := client.Beta.Agents.Versions.ListAutoPaging(ctx, agent.ID, anthropic.BetaAgentVersionListParams{})
for iter.Next() {
    version := iter.Current()
    fmt.Printf("Version %d: %s\n", version.Version, version.UpdatedAt.Format(time.RFC3339))
}
if err := iter.Err(); err != nil {
    panic(err)
}

// Archive the agent
_, err = client.Beta.Agents.Archive(ctx, agent.ID, anthropic.BetaAgentArchiveParams{})
if err != nil {
    panic(err)
}
```

---

## Отправить User Message

```go
_, err = client.Beta.Sessions.Events.Send(ctx, session.ID, anthropic.BetaSessionEventSendParams{
    Events: []anthropic.BetaManagedAgentsEventParamsUnion{{
        OfUserMessage: &anthropic.BetaManagedAgentsUserMessageEventParams{
            Content: []anthropic.BetaManagedAgentsUserMessageEventParamsContentUnion{{
                OfText: &anthropic.BetaManagedAgentsTextBlockParam{
                    Text: "Review the auth module",
                },
            }},
        },
    }},
})
if err != nil {
    panic(err)
}
```

> Совет: **Stream-first:** открывайте поток *до* отправки сообщения. Поток доставляет только события, которые происходят после его открытия. См. [Steering Patterns](../../shared/managed-agents-events.md#steering-patterns).

---

## Stream Events (SSE)

```go
// Open the stream first, then send the user message
stream := client.Beta.Sessions.Events.StreamEvents(ctx, session.ID, anthropic.BetaSessionEventStreamParams{})
defer stream.Close()

if _, err := client.Beta.Sessions.Events.Send(ctx, session.ID, anthropic.BetaSessionEventSendParams{
    Events: []anthropic.BetaManagedAgentsEventParamsUnion{{
        OfUserMessage: &anthropic.BetaManagedAgentsUserMessageEventParams{
            Content: []anthropic.BetaManagedAgentsUserMessageEventParamsContentUnion{{
                OfText: &anthropic.BetaManagedAgentsTextBlockParam{
                    Text: "Summarize the repo README",
                },
            }},
        },
    }},
}); err != nil {
    panic(err)
}

events:
for stream.Next() {
    current := stream.Current()
    if current.EvaluatedPermission == anthropic.BetaManagedAgentsAgentEvaluatedPermissionAsk {
        // A tool call paused for your decision (always_ask, or auto with no determination)
        result := anthropic.BetaManagedAgentsUserToolConfirmationEventParamsResultDeny
        // you write approve(e anthropic.BetaManagedAgentsStreamSessionEventsUnion) bool: ask a person or apply your own rule; deny when unattended
        if approve(current) {
            result = anthropic.BetaManagedAgentsUserToolConfirmationEventParamsResultAllow
        }
        if _, err := client.Beta.Sessions.Events.Send(ctx, session.ID, anthropic.BetaSessionEventSendParams{
            Events: []anthropic.BetaManagedAgentsEventParamsUnion{{
                OfUserToolConfirmation: &anthropic.BetaManagedAgentsUserToolConfirmationEventParams{
                    ToolUseID: current.ID,
                    Result:    result,
                },
            }},
        }); err != nil {
            panic(err)
        }
    }
    switch event := current.AsAny().(type) {
    case anthropic.BetaManagedAgentsAgentMessageEvent:
        for _, block := range event.Content {
            fmt.Print(block.Text)
        }
    case anthropic.BetaManagedAgentsAgentToolUseEvent:
        fmt.Printf("\n[Using tool: %s]\n", event.Name)
    case anthropic.BetaManagedAgentsSessionStatusIdleEvent:
        if event.StopReason.Type != "requires_action" { // requires_action: waiting on you, keep streaming
            break events
        }
    case anthropic.BetaManagedAgentsSessionErrorEvent:
        fmt.Printf("\n[Error: %s]\n", event.Error.Message) // work can stay open, so keep streaming
    case anthropic.BetaManagedAgentsSessionStatusTerminatedEvent:
        break events
    }
}
if err := stream.Err(); err != nil {
    panic(err)
}
```

### Переподключение и tailing

При переподключении посередине сессии сначала перечислите прошлые события, чтобы дедуплицировать, затем читайте живые события. Отвечайте на приостановленные вызовы как в цикле выше, включая `ask` в истории без подтверждения и без результата.

```go
stream := client.Beta.Sessions.Events.StreamEvents(ctx, session.ID, anthropic.BetaSessionEventStreamParams{})
defer stream.Close()

// Stream is open and buffering. List history before tailing live.
seenEventIDs := map[string]struct{}{}
history := client.Beta.Sessions.Events.ListAutoPaging(ctx, session.ID, anthropic.BetaSessionEventListParams{})
for history.Next() {
    seenEventIDs[history.Current().ID] = struct{}{}
}
if err := history.Err(); err != nil {
    panic(err)
}

// Tail live events, skipping anything already seen
tail:
for stream.Next() {
    event := stream.Current()
    if _, seen := seenEventIDs[event.ID]; seen {
        continue
    }
    seenEventIDs[event.ID] = struct{}{}
    switch event := event.AsAny().(type) {
    case anthropic.BetaManagedAgentsAgentMessageEvent:
        for _, block := range event.Content {
            fmt.Print(block.Text)
        }
    case anthropic.BetaManagedAgentsSessionStatusIdleEvent:
        if event.StopReason.Type != "requires_action" { // requires_action: keep streaming; answer each call at its own event, as under Stream Events
            break tail
        }
    }
}
if err := stream.Err(); err != nil {
    panic(err)
}
```

---

## Запуск пользовательских инструментов через Session Tool Runner

SDK сам запускает разрешённые вызовы пользовательских инструментов, отправляет их результаты и переподключается. Он не отправляет подтверждения и не показывает сообщения агента, поэтому запускайте его рядом со своим циклом событий. Здесь это `followSession`, который вы пишете по Stream Events выше. Он отправляет `user.message` и должен переподключаться, пока ход не закончится (`shared/managed-agents-client-patterns.md` Pattern 1), потому что runner останавливается, когда он возвращается. Сохраните его ветку `ask`, а запуск инструмента оставьте runner.

Используйте последний SDK: более старый runner может запустить отклонённый вызов. Ограничения и когда писать цикл самим: см. `shared/managed-agents-tools.md` -> Custom Tools.

```go
runCtx, stop := context.WithCancel(ctx)
go func() {
    defer stop()
    followSession(runCtx)
}()

runner := client.Beta.Sessions.Events.NewToolRunner(runCtx, session.ID, anthropic.SessionToolRunnerOptions{
    Tools:   []anthropic.BetaTool{runTests},  // from toolrunner.NewBetaToolFromJSONSchema, named as on the agent
    MaxIdle: anthropic.Ptr(time.Duration(0)), // no idle timeout
})
defer runner.Close()
for _, err := range runner.All() {
    if err != nil && !errors.Is(err, anthropic.ErrSessionTerminated) {
        panic(err)
    }
}
```

---

## Передать результат пользовательского инструмента

Сначала проверьте `evaluated_permission` события: подтвердите `ask` до запуска инструмента и никогда не запускайте и не отвечайте на `deny` (`shared/managed-agents-tools.md` -> Custom Tools).

```go
_, err = client.Beta.Sessions.Events.Send(ctx, session.ID, anthropic.BetaSessionEventSendParams{
    Events: []anthropic.BetaManagedAgentsEventParamsUnion{{
        OfUserCustomToolResult: &anthropic.BetaManagedAgentsUserCustomToolResultEventParams{
            CustomToolUseID: "sevt_abc123", // ID of the agent.custom_tool_use event
            Content: []anthropic.BetaManagedAgentsUserCustomToolResultEventParamsContentUnion{{
                OfText: &anthropic.BetaManagedAgentsTextBlockParam{Text: "All 42 tests passed."},
            }},
        },
    }},
})
if err != nil {
    panic(err)
}
```

---

## Опрашивать Events

```go
// Auto-paginating iterator
iter := client.Beta.Sessions.Events.ListAutoPaging(ctx, session.ID, anthropic.BetaSessionEventListParams{})
for iter.Next() {
    event := iter.Current()
    fmt.Printf("%s: %s\n", event.Type, event.ID)
}
if err := iter.Err(); err != nil {
    panic(err)
}
```

---

## Live Previews и Webhooks

- **Live previews** (`shared/managed-agents-events.md`): SDK собирает дельты. Откройте поток с `EventDeltas: []anthropic.BetaManagedAgentsDeltaType{"agent.message"}`, объявите `var acc anthropic.BetaManagedAgentsEventAccumulator` и вызывайте `acc.Accumulate(event)` на каждом событии. На `event_delta` значение `acc.AgentMessageText(event.EventID)` это текст на текущий момент.
- **Webhooks** (`shared/managed-agents-webhooks.md`): `event, err := client.Beta.Webhooks.Unwrap(rawBody, r.Header)` проверяет подпись с `ANTHROPIC_WEBHOOK_SIGNING_KEY` и разбирает событие. Делайте switch по `event.Data.Type`.

---

## Загрузить файл

```go
csvFile, err := os.Open("data.csv")
if err != nil {
    panic(err)
}
defer csvFile.Close()

file, err := client.Beta.Files.Upload(ctx, anthropic.BetaFileUploadParams{
    File: csvFile,
})
if err != nil {
    panic(err)
}
fmt.Printf("File ID: %s\n", file.ID)

// Mount in a session
session, err := client.Beta.Sessions.New(ctx, anthropic.BetaSessionNewParams{
    Agent: anthropic.BetaSessionNewParamsAgentUnion{
        OfString: anthropic.String(agent.ID),
    },
    EnvironmentID: environment.ID,
    AsyncTools: anthropic.BetaManagedAgentsSessionAsyncToolsParamsUnion{
        OfEnabled: &anthropic.BetaManagedAgentsSessionAsyncToolsEnabledParams{},
    },
    Resources: []anthropic.BetaSessionNewParamsResourceUnion{{
        OfFile: &anthropic.BetaManagedAgentsFileResourceParams{
            FileID:    file.ID,
            MountPath: anthropic.String("/data.csv"),
        },
    }},
})
if err != nil {
    panic(err)
}
```

### Добавить и управлять ресурсами на существующей сессии

```go
// Attach an additional file to an open session
resource, err := client.Beta.Sessions.Resources.Add(ctx, session.ID, anthropic.BetaSessionResourceAddParams{
    BetaManagedAgentsFileResourceParams: anthropic.BetaManagedAgentsFileResourceParams{
        FileID: file.ID,
    },
})
if err != nil {
    panic(err)
}
fmt.Println(resource.ID) // "sesrsc_01ABC..."

// List resources on the session
listed, err := client.Beta.Sessions.Resources.List(ctx, session.ID, anthropic.BetaSessionResourceListParams{})
if err != nil {
    panic(err)
}
for _, entry := range listed.Data {
    fmt.Println(entry.ID, entry.Type)
}

// Detach a resource
if _, err := client.Beta.Sessions.Resources.Delete(ctx, resource.ID, anthropic.BetaSessionResourceDeleteParams{
    SessionID: session.ID,
}); err != nil {
    panic(err)
}
```

---

## Список и скачивание файлов сессии

```go
// The agent or the uploader chose each filename, so save by file ID.
outDir := filepath.Join("session_files", session.ID)
if err := os.MkdirAll(outDir, 0o755); err != nil {
    panic(err)
}
files := client.Beta.Files.ListAutoPaging(ctx, anthropic.BetaFileListParams{
    ScopeID: anthropic.String(session.ID),
    Betas:   []anthropic.AnthropicBeta{anthropic.AnthropicBetaManagedAgents2026_04_01},
})
for files.Next() {
    f := files.Current()
    if !f.Downloadable { // Download fails with a 400 on these
        continue
    }
    resp, err := client.Files.Download(ctx, f.ID, anthropic.FileDownloadParams{})
    if err != nil {
        panic(err)
    }
    data, err := io.ReadAll(resp.Body)
    resp.Body.Close()
    if err != nil {
        panic(err)
    }
    if err := os.WriteFile(filepath.Join(outDir, f.ID), data, 0o644); err != nil {
        panic(err)
    }
    fmt.Printf("%s %q\n", f.ID, f.Filename)
}
if err := files.Err(); err != nil {
    panic(err)
}
```

Выходные файлы могут появиться в списке через несколько секунд после того, как сессия перешла в idle, поэтому повторите, если файла нет (`shared/managed-agents-environments.md` -> Session outputs).

---

## Управление сессией

```go
// List environments
environments, err := client.Beta.Environments.List(ctx, anthropic.BetaEnvironmentListParams{})
if err != nil {
    panic(err)
}

// Retrieve a specific environment
env, err := client.Beta.Environments.Get(ctx, environment.ID, anthropic.BetaEnvironmentGetParams{})
if err != nil {
    panic(err)
}

// Archive an environment (read-only, existing sessions continue)
_, err = client.Beta.Environments.Archive(ctx, environment.ID, anthropic.BetaEnvironmentArchiveParams{})
if err != nil {
    panic(err)
}

// Delete an environment (only if no sessions reference it)
_, err = client.Beta.Environments.Delete(ctx, environment.ID, anthropic.BetaEnvironmentDeleteParams{})
if err != nil {
    panic(err)
}

// Delete a session
_, err = client.Beta.Sessions.Delete(ctx, session.ID, anthropic.BetaSessionDeleteParams{})
if err != nil {
    panic(err)
}
```

---

## Интеграция MCP Server

```go
// Agent declares MCP server (no auth here - auth goes in a vault)
agent, err := client.Beta.Agents.New(ctx, anthropic.BetaAgentNewParams{
    Name: "GitHub Assistant",
    Model: anthropic.BetaManagedAgentsModelConfigParams{
        ID: "claude-opus-5-6",
    },
    MCPServers: []anthropic.BetaManagedAgentsURLMCPServerParams{{
        Name: "github",
        URL:  "https://api.githubcopilot.com/mcp/",
    }},
    Tools: []anthropic.BetaAgentNewParamsToolUnion{
        {
            OfAgentToolset20260401: &anthropic.BetaManagedAgentsAgentToolset20260401Params{
                DefaultConfig: anthropic.BetaManagedAgentsAgentToolsetDefaultConfigParams{
                    PermissionPolicy: anthropic.BetaManagedAgentsAgentToolsetDefaultConfigParamsPermissionPolicyUnion{
                        OfAuto: &anthropic.BetaManagedAgentsAutoPolicyParam{},
                    },
                },
                Configs: []anthropic.BetaManagedAgentsAgentToolConfigParamsUnion{
                    {OfWebFetch: &anthropic.BetaManagedAgentsWebFetchToolConfigParams{Enabled: anthropic.Bool(false)}},
                    {OfWebSearch: &anthropic.BetaManagedAgentsWebSearchToolConfigParams{Enabled: anthropic.Bool(false)}},
                },
            },
        },
        {
            OfMCPToolset: &anthropic.BetaManagedAgentsMCPToolsetParams{
                MCPServerName: "github",
            },
        },
    },
})
if err != nil {
    panic(err)
}

// Session attaches vault(s) containing credentials for those MCP server URLs
session, err := client.Beta.Sessions.New(ctx, anthropic.BetaSessionNewParams{
    Agent: anthropic.BetaSessionNewParamsAgentUnion{
        OfBetaManagedAgentsAgent: &anthropic.BetaManagedAgentsAgentParams{
            ID:      agent.ID,
            Version: anthropic.Int(agent.Version),
        },
    },
    EnvironmentID: environment.ID,
    VaultIDs:      []string{vault.ID},
    AsyncTools: anthropic.BetaManagedAgentsSessionAsyncToolsParamsUnion{
        OfEnabled: &anthropic.BetaManagedAgentsSessionAsyncToolsEnabledParams{},
    },
})
if err != nil {
    panic(err)
}
```

Создание vault и добавление учётных данных: см. `shared/managed-agents-tools.md` §Vaults.

---

## Vaults

```go
// Create a vault
vault, err := client.Beta.Vaults.New(ctx, anthropic.BetaVaultNewParams{
    DisplayName: "Alice",
    Metadata:    map[string]string{"external_user_id": "usr_abc123"},
})
if err != nil {
    panic(err)
}

// Add an OAuth credential
credential, err := client.Beta.Vaults.Credentials.New(ctx, vault.ID, anthropic.BetaVaultCredentialNewParams{
    DisplayName: anthropic.String("Alice's Slack"),
    Auth: anthropic.BetaVaultCredentialNewParamsAuthUnion{
        OfMCPOAuth: &anthropic.BetaManagedAgentsMCPOAuthCreateParams{
            MCPServerURL: "https://mcp.slack.com/mcp",
            AccessToken:  "xoxp-...",
            ExpiresAt:    anthropic.Time(time.Date(2026, time.April, 15, 0, 0, 0, 0, time.UTC)),
            Refresh: anthropic.BetaManagedAgentsMCPOAuthRefreshParams{
                TokenEndpoint: "https://slack.com/api/oauth.v2.access",
                ClientID:      "1234567890.0987654321",
                Scope:         anthropic.String("channels:read chat:write"),
                RefreshToken:  "xoxe-1-...",
                TokenEndpointAuth: anthropic.BetaManagedAgentsMCPOAuthRefreshParamsTokenEndpointAuthUnion{
                    OfClientSecretPost: &anthropic.BetaManagedAgentsTokenEndpointAuthPostParam{
                        ClientSecret: "abc123...",
                    },
                },
            },
        },
    },
})
if err != nil {
    panic(err)
}

// Rotate the credential (e.g., after a token refresh)
_, err = client.Beta.Vaults.Credentials.Update(ctx, credential.ID, anthropic.BetaVaultCredentialUpdateParams{
    VaultID: vault.ID,
    Auth: anthropic.BetaVaultCredentialUpdateParamsAuthUnion{
        OfMCPOAuth: &anthropic.BetaManagedAgentsMCPOAuthUpdateParams{
            AccessToken: anthropic.String("xoxp-new-..."),
            ExpiresAt:   anthropic.Time(time.Date(2026, time.May, 15, 0, 0, 0, 0, time.UTC)),
            Refresh: anthropic.BetaManagedAgentsMCPOAuthRefreshUpdateParams{
                RefreshToken: anthropic.String("xoxe-1-new-..."),
            },
        },
    },
})
if err != nil {
    panic(err)
}

// Archive a vault
_, err = client.Beta.Vaults.Archive(ctx, vault.ID, anthropic.BetaVaultArchiveParams{})
if err != nil {
    panic(err)
}
```

---

## Интеграция репозитория GitHub

Смонтируйте репозиторий GitHub как ресурс сессии (vault держит учётные данные GitHub MCP):

```go
session, err := client.Beta.Sessions.New(ctx, anthropic.BetaSessionNewParams{
    Agent:         anthropic.BetaSessionNewParamsAgentUnion{OfString: anthropic.String(agent.ID)},
    EnvironmentID: environment.ID,
    VaultIDs:      []string{vault.ID},
    AsyncTools: anthropic.BetaManagedAgentsSessionAsyncToolsParamsUnion{
        OfEnabled: &anthropic.BetaManagedAgentsSessionAsyncToolsEnabledParams{},
    },
    Resources: []anthropic.BetaSessionNewParamsResourceUnion{
        {
            OfGitHubRepository: &anthropic.BetaManagedAgentsGitHubRepositoryResourceParams{
                URL:                "https://github.com/org/repo",
                MountPath:          anthropic.String("/workspace/repo"),
                AuthorizationToken: "ghp_your_github_token",
            },
        },
    },
})
if err != nil {
    panic(err)
}
```

Несколько репозиториев на одной сессии:

```go
resources := []anthropic.BetaSessionNewParamsResourceUnion{
    {
        OfGitHubRepository: &anthropic.BetaManagedAgentsGitHubRepositoryResourceParams{
            URL:                "https://github.com/org/frontend",
            MountPath:          anthropic.String("/workspace/frontend"),
            AuthorizationToken: "ghp_your_github_token",
        },
    },
    {
        OfGitHubRepository: &anthropic.BetaManagedAgentsGitHubRepositoryResourceParams{
            URL:                "https://github.com/org/backend",
            MountPath:          anthropic.String("/workspace/backend"),
            AuthorizationToken: "ghp_your_github_token",
        },
    },
}
```

Ротация токена авторизации репозитория:

```go
listed, err := client.Beta.Sessions.Resources.List(ctx, session.ID, anthropic.BetaSessionResourceListParams{})
if err != nil {
    panic(err)
}
repoResourceID := listed.Data[0].ID

_, err = client.Beta.Sessions.Resources.Update(ctx, repoResourceID, anthropic.BetaSessionResourceUpdateParams{
    SessionID:          session.ID,
    AuthorizationToken: "ghp_your_new_github_token",
})
if err != nil {
    panic(err)
}
```
