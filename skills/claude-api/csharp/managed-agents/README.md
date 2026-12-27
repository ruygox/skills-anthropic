# Managed Agents - C#

> **Биндинги, которых нет здесь:** методы находятся под `client.Beta` и сами добавляют свой beta-заголовок. Типы лежат в пространстве имён своего ресурса, например `Anthropic.Models.Beta.Vaults` для `client.Beta.Vaults`. Ищите их в репозитории SDK (`shared/live-sources.md`), а не угадывайте. Установка и `client`: см. `csharp/claude-api/README.md`.

> **Агенты постоянные: создайте один раз, ссылайтесь по ID.** **Рекомендуется:** определяйте агентов и окружения как файлы под контролем версий, синхронизируемые через `ant apply` (`shared/anthropic-cli.md`). Если нужно создавать их в коде, делайте это в setup и сохраняйте ID.

## Создать Environment и Agent

У этого агента оба web-инструмента выключены. Включайте их только когда задаче нужен веб (`shared/managed-agents-tools.md` -> Agent Toolset). При политике разрешений `auto` вызов может приостановиться для вашего одобрения, на что отвечает цикл в разделе Stream Events.

```csharp
using Anthropic.Models.Beta.Agents;
using Anthropic.Models.Beta.Environments;

var environment = await client.Beta.Environments.Create(new()
{
    Name = "my-dev-env",
    // Set AllowedHosts, AllowPackageManagers or AllowMcpServers only if the job needs them.
    Config = new BetaCloudConfigParams { Networking = new BetaLimitedNetworkParams() },
});

var toolset = new BetaManagedAgentsAgentToolset20260401Params
{
    DefaultConfig = new() { PermissionPolicy = new BetaManagedAgentsAutoPolicy() },
    Configs =
    [
        new BetaManagedAgentsWebFetchToolConfigParams { Enabled = false },
        new BetaManagedAgentsWebSearchToolConfigParams { Enabled = false },
    ],
};
var agent = await client.Beta.Agents.Create(new()
{
    Name = "Coding Assistant",
    Model = new BetaManagedAgentsModelConfigParams { ID = "claude-opus-5-6" },
    System = "You are a helpful coding assistant.",
    Tools = [toolset],
});
```

Пользовательский инструмент (`BetaManagedAgentsCustomToolParams`) выполняется без одобрения, если вы не зададите его собственный `PermissionPolicy` (`shared/managed-agents-tools.md` -> Custom Tools).

---

## Запустить Session

```csharp
using Anthropic.Models.Beta.Sessions;

var session = await client.Beta.Sessions.Create(new()
{
    Agent = agent.ID,
    EnvironmentID = environment.ID,
    AsyncTools = new BetaManagedAgentsSessionAsyncToolsEnabledParams(),
    // In cents, so $25.00. A budget can't be added after the session is created.
    Budget = new() { MaxListCost = new() { Amount = "2500", Currency = "USD" } },
});
// Replace "default" with your workspace ID if the API key is not in the Default workspace.
Console.WriteLine($"Trace: https://platform.claude.com/workspaces/default/agents/sessions/{session.ID}");
```

Чтобы смонтировать загруженный файл (`csharp/claude-api/files-api.md`), добавьте `Resources = [new BetaManagedAgentsFileResourceParams { FileID = meta.ID }]`.

---

## Stream Events (SSE)

**Открывайте поток через `WithRawResponse` до отправки.** Поток доставляет только более поздние события, а обычный `StreamStreaming` не подключается, пока вы не начнёте его читать.

Вы пишете `Approve` и `RunCustomTool`, которые принимают имя инструмента и его вход как `IReadOnlyDictionary<string, JsonElement>`. `Approve` спрашивает человека или применяет ваше правило. Когда никто не смотрит за запуском, отклоняйте; никогда не разрешайте каждый приостановленный вызов.

```csharp
using Anthropic.Models.Beta.Sessions.Events;

var events = client.Beta.Sessions.Events;
Task Send(BetaManagedAgentsEventParams e) => events.Send(session.ID, new() { Events = [e] });
Task Confirm(string id, bool allowed) =>
    Send(new BetaManagedAgentsUserToolConfirmationEventParams { ToolUseID = id, Result = allowed ? "allow" : "deny" });
Task Run(BetaManagedAgentsAgentCustomToolUseEvent call)
{
    string text;
    bool failed = false;
    try { text = RunCustomTool(call.Name, call.Input); }
    catch (Exception ex) { (text, failed) = ($"{call.Name} failed: {ex.Message}", true); } // the agent reads this text
    return Send(new BetaManagedAgentsUserCustomToolResultEventParams
    {
        CustomToolUseID = call.ID,
        Content = [new BetaManagedAgentsTextBlock { Text = string.IsNullOrEmpty(text) ? "(no output)" : text }],
        IsError = failed,
    });
}
// Custom tool calls that you allowed. Each runs once the server echoes your confirmation.
Dictionary<string, BetaManagedAgentsAgentCustomToolUseEvent> approved = [];
// Custom tool calls that have a result. The server's result can arrive before the call itself.
HashSet<string> closed = [];

using var stream = await events.WithRawResponse.StreamStreaming(session.ID);
await Send(new BetaManagedAgentsUserMessageEventParams
{
    Content = [new BetaManagedAgentsTextBlock { Text = "Write a script that prints the first 20 primes" }],
});

bool done = false;
await foreach (var e in stream.Enumerate())
{
    string? permission = e.EvaluatedPermission?.Raw();
    switch (e.Value)
    {
        case BetaManagedAgentsAgentMessageEvent message:
            foreach (var text in message.Content.Select(b => b.Value).OfType<BetaManagedAgentsTextBlock>())
                Console.WriteLine(text.Text);
            break;
        case BetaManagedAgentsAgentToolUseEvent call when permission == "ask":
            await Confirm(call.ID, Approve(call.Name, call.Input));
            break;
        case BetaManagedAgentsAgentMcpToolUseEvent call when permission == "ask":
            await Confirm(call.ID, Approve($"{call.McpServerName}/{call.Name}", call.Input));
            break;
        case BetaManagedAgentsAgentCustomToolUseEvent call when !closed.Contains(call.ID):
            if (permission == "allow") await Run(call);
            else if (permission == "ask")
            {
                bool allowed = Approve(call.Name, call.Input);
                if (allowed) approved[call.ID] = call;
                await Confirm(call.ID, allowed);
            }
            else if (permission != "deny") // the server answers a denied call
                throw new InvalidOperationException($"Not running {call.ID}: its permission is '{permission}'");
            break;
        case BetaManagedAgentsUserToolConfirmationEvent echo when echo.ProcessedAt != null: // a queued one can still be dropped
            if (approved.Remove(echo.ToolUseID, out var confirmed) && echo.Result == "allow") await Run(confirmed);
            break;
        case BetaManagedAgentsUserCustomToolResultEvent result:
            approved.Remove(result.CustomToolUseID); // already has a result, so don't run it
            closed.Add(result.CustomToolUseID);
            break;
        // Keep reading: if the session gives up, an idle or terminated event follows.
        case BetaManagedAgentsSessionErrorEvent error:
            Console.Error.WriteLine($"Session error: {error.Error.Type.Raw()}");
            break;
        case BetaManagedAgentsSessionStatusIdleEvent idle:
            Console.WriteLine($"Idle: {idle.StopReason.Type.Raw()} {idle.StopDetails}"); // StopDetails can show a refusal
            done = idle.StopReason.Value is not BetaManagedAgentsSessionRequiresAction;
            break;
        case BetaManagedAgentsSessionStatusTerminatedEvent:
            done = true;
            break;
    }
    if (done) break;
}
if (!done) throw new IOException("The stream ended before the turn did; reconnect.");
```

Этот цикл отвечает на один вызов за раз. Перенесите медленные инструменты и одобрения в свои задачи, чтобы цикл продолжал читать, и следуйте правилам клиента в `shared/managed-agents-async-tools.md`.

### Переподключение

Поток может закончиться или бросить исключение до конца хода (`TaskCanceledException`, если он завис). Не отправляйте сообщение снова. Как в Pattern 1 из `shared/managed-agents-client-patterns.md`:

1. Откройте новый поток, как выше.
2. Прочитайте `(await client.Beta.Sessions.Retrieve(session.ID)).Status`, затем историю через `(await events.List(session.ID)).Paginate()`. У её элементов те же типы `.Value`.
3. Остановитесь, если сессия `terminated`, или если её новейшее статусное событие это idle, кроме `requires_action`, без `user.message` или `user.define_outcome` после него. Поток не пришлёт ничего, что закончит цикл.
4. Иначе ответьте на вызовы, которые вся история показывает как всё ещё ожидающие. На этом шаге игнорируйте события без `ProcessedAt` и не считайте их обработанными. Затем читайте поток, пропуская ID событий, которые вы уже обработали.

**Никогда не запускайте вызов дважды.** Вызов, результат которого не удалось отправить, тоже выглядит как ожидающий. Прежде чем добавлять переподключения, сделайте так, чтобы `Run` сохранял ID каждого вызова до старта и его вывод до отправки, в хранилище, которое переживает клиент. Для сохранённого вызова переотправьте вывод или отправьте результат-ошибку, говорящий, что исход неизвестен.

---

## Скачать файлы сессии

```csharp
var outDir = Directory.CreateDirectory(Path.Combine("session_files", session.ID));
var files = await client.Beta.Files.List(new() { ScopeID = session.ID, Betas = ["managed-agents-2026-04-01"] });
await foreach (var file in files.Paginate())
{
    if (file.Downloadable != true) continue;
    using var download = await client.Files.Download(file.ID);
    // The agent or the uploader chose file.Filename, so save by ID.
    await using var target = File.Create(Path.Combine(outDir.FullName, file.ID));
    await (await download.ReadAsStream()).CopyToAsync(target);
    Console.WriteLine($"{file.ID} {file.Filename}");
}
```

Это сохраняет то, что агент записал в `/mnt/session/outputs/`, а `ScopeID` требует значение `Betas`. Файлы могут появиться в списке через несколько секунд после того, как сессия станет idle, поэтому повторите, если какого-то нет.
