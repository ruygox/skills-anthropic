# Managed Agents - Java

> **Биндинги, которых нет здесь:** этот README покрывает самые частые потоки managed-agents для Java. Если нужен класс, метод, пространство имён, поле или поведение, которого здесь нет, загрузите репозиторий Java SDK **или нужную страницу документации** из `shared/live-sources.md`, а не угадывайте. Не экстраполируйте из форм cURL или SDK другого языка.

> **Агенты постоянные: создайте один раз, ссылайтесь по ID.** Сохраните ID агента, который вернул `client.beta().agents().create`, и передавайте его в каждый последующий `client.beta().sessions().create`; не вызывайте `agents().create` на пути запроса. **Рекомендуется:** определяйте агентов и окружения как файлы под контролем версий, синхронизируемые через `ant apply`: см. `shared/anthropic-cli.md` (URL живой документации в `shared/live-sources.md`). CLI владеет control plane (create/update); ваш код владеет data plane (сессии с сохранённым ID). Примеры ниже показывают создание в коде на случай, когда нужно программно провижинить; в продакшене вызов create принадлежит setup, а не пути запроса.

## Установка

```xml
<dependency>
    <groupId>com.anthropic</groupId>
    <artifactId>anthropic-java</artifactId>
    <version>3.24.0</version>
</dependency>
```

## Инициализация клиента

```java
import com.anthropic.client.okhttp.AnthropicOkHttpClient;

// Default - resolves credentials from the environment:
// ANTHROPIC_API_KEY, or ANTHROPIC_AUTH_TOKEN, or an `ant auth login` profile.
// Prefer this for local dev; don't hardcode a key.
var client = AnthropicOkHttpClient.fromEnv();
```

---

## Создать Environment

```java
import com.anthropic.models.beta.environments.BetaCloudConfigParams;
import com.anthropic.models.beta.environments.BetaLimitedNetworkParams;
import com.anthropic.models.beta.environments.EnvironmentCreateParams;

var environment = client.beta().environments().create(EnvironmentCreateParams.builder()
    .name("my-dev-env")
    .config(BetaCloudConfigParams.builder()
        .networking(BetaLimitedNetworkParams.builder()
            .allowPackageManagers(true)
            .allowMcpServers(true)
            .build())
        .build())
    .build());
System.out.println("Environment ID: " + environment.id()); // env_...
```

---

## Создать Agent (обязательный первый шаг)

> Предупреждение: **сессии нужен уже существующий агент.** Model, system и tools задаются на объекте агента; сессия может переопределить их только для этой сессии формой `agent_with_overrides` у `agent` (`shared/managed-agents-core.md` § Override agent configuration for a session). Всегда начинайте с `client.beta().agents().create()`: сессия принимает `.agent(agent.id())` или типизированный `BetaManagedAgentsAgentParams.builder()...build()`.

### Минимальный

Примеры на этой странице выключают оба web-инструмента. Задайте `enabled` в true на `web_fetch` / `web_search` только когда задача в том виде, как описана, нуждается в вебе (универсальная или открытая задача остаётся выключенной; скажите пользователю, как включить): см. `shared/managed-agents-tools.md` § Agent Toolset. Они также задают политику разрешений `auto` (Java SDK 2.63.0+), при которой вызов может приостановиться для вашего одобрения: на это отвечает цикл событий в разделе Stream Events. Когда никто не смотрит за запуском, отвечайте `deny`; никогда не отвечайте `allow` на каждый приостановленный вызов.

```java
import com.anthropic.models.beta.agents.AgentCreateParams;
import com.anthropic.models.beta.agents.BetaManagedAgentsAgentToolset20260401Params;
import com.anthropic.models.beta.agents.BetaManagedAgentsAgentToolsetDefaultConfigParams;
import com.anthropic.models.beta.agents.BetaManagedAgentsAutoPolicy;
import com.anthropic.models.beta.agents.BetaManagedAgentsModel;
import com.anthropic.models.beta.agents.BetaManagedAgentsWebFetchToolConfigParams;
import com.anthropic.models.beta.agents.BetaManagedAgentsWebSearchToolConfigParams;
import com.anthropic.models.beta.sessions.BetaManagedAgentsAgentParams;
import com.anthropic.models.beta.sessions.BetaManagedAgentsSessionAsyncToolsEnabledParams;
import com.anthropic.models.beta.sessions.SessionCreateParams;

// 1. Create the agent (reusable, versioned)
var agent = client.beta().agents().create(AgentCreateParams.builder()
    .name("Coding Assistant")
    .model(BetaManagedAgentsModel.of("claude-opus-5-6"))
    .system("You are a helpful coding assistant.")
    .addTool(BetaManagedAgentsAgentToolset20260401Params.builder()
        .defaultConfig(BetaManagedAgentsAgentToolsetDefaultConfigParams.builder()
            .permissionPolicy(BetaManagedAgentsAutoPolicy.builder().build())
            .build())
        .addConfig(BetaManagedAgentsWebFetchToolConfigParams.builder().enabled(false).build())
        .addConfig(BetaManagedAgentsWebSearchToolConfigParams.builder().enabled(false).build())
        .build())
    .build());

// 2. Start a session
var session = client.beta().sessions().create(SessionCreateParams.builder()
    .agent(BetaManagedAgentsAgentParams.builder()
        .id(agent.id())
        .version(agent.version())
        .build())
    .environmentId(environment.id())
    .asyncTools(BetaManagedAgentsSessionAsyncToolsEnabledParams.builder().build())
    .title("Quickstart session")
    .build());
System.out.println("Session ID: " + session.id());
System.out.println("Trace: https://platform.claude.com/workspaces/default/agents/sessions/" + session.id()); // swap 'default' for your workspace ID if the API key is not in the Default workspace
```

### Обновление Agent

Обновление, которое меняет агента, создаёт новую версию; объект агента неизменяем в пределах версии.

```java
import com.anthropic.models.beta.agents.AgentUpdateParams;

var updatedAgent = client.beta().agents().update(agent.id(), AgentUpdateParams.builder()
    .version(agent.version())
    .system("You are a helpful coding agent. Always write tests.")
    .build());
System.out.println("New version: " + updatedAgent.version());

// List all versions
for (var version : client.beta().agents().versions().list(agent.id()).autoPager()) {
    System.out.println("Version " + version.version() + ": " + version.updatedAt());
}

// Archive the agent
var archived = client.beta().agents().archive(agent.id());
System.out.println("Archived at: " + archived.archivedAt().orElseThrow());
```

---

## Отправить User Message

```java
import com.anthropic.models.beta.sessions.events.BetaManagedAgentsUserMessageEventParams;
import com.anthropic.models.beta.sessions.events.EventSendParams;

client.beta().sessions().events().send(session.id(), EventSendParams.builder()
    .addEvent(BetaManagedAgentsUserMessageEventParams.builder()
        .addTextContent("Review the auth module")
        .build())
    .build());
```

> Совет: **Stream-first:** открывайте поток *до* отправки сообщения. Поток доставляет только события, которые происходят после его открытия. См. [Steering Patterns](../../shared/managed-agents-events.md#steering-patterns).

---

## Stream Events (SSE)

```java
import com.anthropic.models.beta.sessions.events.BetaManagedAgentsAgentEvaluatedPermission;
import com.anthropic.models.beta.sessions.events.BetaManagedAgentsUserToolConfirmationEventParams;
import java.util.Optional;
import java.util.function.BiConsumer;

// Answers a tool call that paused for your decision (always_ask, or auto with no determination)
BiConsumer<String, Boolean> confirm = (toolUseId, allow) ->
    client.beta().sessions().events().send(session.id(), EventSendParams.builder()
        .addEvent(BetaManagedAgentsUserToolConfirmationEventParams.builder()
            .toolUseId(toolUseId)
            .result(allow
                ? BetaManagedAgentsUserToolConfirmationEventParams.Result.ALLOW
                : BetaManagedAgentsUserToolConfirmationEventParams.Result.DENY)
            .build())
        .build());
var ask = Optional.of(BetaManagedAgentsAgentEvaluatedPermission.ASK);

// Open the stream first, then send the user message
try (var stream = client.beta().sessions().events().streamStreaming(session.id())) {
    client.beta().sessions().events().send(session.id(), EventSendParams.builder()
        .addEvent(BetaManagedAgentsUserMessageEventParams.builder()
            .addTextContent("Summarize the repo README")
            .build())
        .build());

    // Iterating the stream directly needs Java SDK 3.3.0+
    for (var event : stream) {
        if (event.isAgentMessage()) {
            event.asAgentMessage().content().forEach(block -> block.text().ifPresent(textBlock -> System.out.print(textBlock.text())));
        } else if (event.isAgentToolUse()) {
            var call = event.asAgentToolUse();
            System.out.println("\n[Using tool: " + call.name() + "]");
            // you write approve(): ask a person or apply your own rule; deny when unattended
            if (call.evaluatedPermission().equals(ask)) confirm.accept(call.id(), approve(event));
        } else if (event.isAgentMcpToolUse()) {
            var call = event.asAgentMcpToolUse();
            if (call.evaluatedPermission().equals(ask)) confirm.accept(call.id(), approve(event));
        } else if (event.isSessionStatusIdle()) {
            // requires_action: waiting on you, keep streaming
            if (!event.asSessionStatusIdle().stopReason().isRequiresAction()) break;
        } else if (event.isSessionError()) {
            System.out.println("\n[Error]"); // work can stay open, so keep streaming
        } else if (event.isSessionStatusTerminated()) {
            break;
        }
    }
}
```

### Переподключение и tailing

При переподключении посередине сессии сначала перечислите прошлые события, чтобы дедуплицировать, затем читайте живые события. Отвечайте на приостановленные вызовы как в цикле выше, включая `ask` в истории без подтверждения и без результата. Поле `id`, общее для вариантов, читается из сырого значения `_json()`:

```java
import com.anthropic.core.JsonValue;
import java.util.HashSet;
import java.util.Map;
import java.util.Optional;

try (var stream = client.beta().sessions().events().streamStreaming(session.id())) {
    // Stream is open and buffering. List history before tailing live.
    var seenEventIds = new HashSet<String>();
    for (var past : client.beta().sessions().events().list(session.id()).autoPager()) {
        Optional<Map<String, JsonValue>> obj = past._json().orElseThrow().asObject();
        seenEventIds.add(obj.orElseThrow().get("id").asStringOrThrow());
    }

    // Tail live events, skipping anything already seen
    for (var event : stream) {
        Optional<Map<String, JsonValue>> obj = event._json().orElseThrow().asObject();
        if (!seenEventIds.add(obj.orElseThrow().get("id").asStringOrThrow())) continue;
        if (event.isAgentMessage()) {
            event.asAgentMessage().content().forEach(block -> block.text().ifPresent(textBlock -> System.out.print(textBlock.text())));
        } else if (event.isSessionStatusIdle()) {
            // requires_action: keep streaming; answer each call at its own event, as under Stream Events
            if (!event.asSessionStatusIdle().stopReason().isRequiresAction()) break;
        }
    }
}
```

---

## Передать результат пользовательского инструмента

Сначала проверьте `evaluated_permission` события: подтвердите `ask` до запуска инструмента и никогда не запускайте и не отвечайте на `deny` (`shared/managed-agents-tools.md` -> Custom Tools).

```java
import com.anthropic.models.beta.sessions.events.BetaManagedAgentsUserCustomToolResultEventParams;
import com.anthropic.models.beta.sessions.events.EventSendParams;

client.beta().sessions().events().send(session.id(), EventSendParams.builder()
    .addEvent(BetaManagedAgentsUserCustomToolResultEventParams.builder()
        .customToolUseId("sevt_abc123") // the agent.custom_tool_use event's id
        .addTextContent("All 42 tests passed.")
        .build())
    .build());
```

---

## Опрашивать Events

```java
for (var event : client.beta().sessions().events().list(session.id()).autoPager()) {
    System.out.println(event.type() + ": " + event);
}
```

---

## Загрузить файл

```java
import com.anthropic.models.beta.files.FileUploadParams;
import com.anthropic.models.beta.sessions.BetaManagedAgentsFileResourceParams;
import java.nio.file.Path;

var dataCsv = Path.of("data.csv");

var file = client.beta().files().upload(FileUploadParams.builder()
    .file(dataCsv)
    .build());
System.out.println("File ID: " + file.id());

// Mount in a session
var session = client.beta().sessions().create(SessionCreateParams.builder()
    .agent(agent.id())
    .environmentId(environment.id())
    .asyncTools(BetaManagedAgentsSessionAsyncToolsEnabledParams.builder().build())
    .addResource(BetaManagedAgentsFileResourceParams.builder()
        .fileId(file.id())
        .mountPath("/data.csv")
        .build())
    .build());
```

### Добавить и управлять ресурсами на существующей сессии

```java
import com.anthropic.models.beta.sessions.resources.ResourceAddParams;
import com.anthropic.models.beta.sessions.resources.ResourceDeleteParams;

// Attach an additional file to an open session
var resource = client.beta().sessions().resources().add(session.id(), ResourceAddParams.builder()
    .betaManagedAgentsFileResourceParams(BetaManagedAgentsFileResourceParams.builder()
        .fileId(file.id())
        .build())
    .build());
System.out.println(resource.id()); // "sesrsc_01ABC..."

// List resources on the session - entries are a discriminated union
var listed = client.beta().sessions().resources().list(session.id());
for (var entry : listed.data()) {
    if (entry.isFile()) {
        var fileResource = entry.asFile();
        System.out.println(fileResource.id() + " " + fileResource._type());
    } else if (entry.isGitHubRepository()) {
        var repoResource = entry.asGitHubRepository();
        System.out.println(repoResource.id() + " " + repoResource._type());
    }
}

// Detach a resource
client.beta().sessions().resources().delete(resource.id(), ResourceDeleteParams.builder()
    .sessionId(session.id())
    .build());
```

---

## Список и скачивание файлов сессии

```java
import com.anthropic.models.beta.files.FileListParams;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardCopyOption;

var outDir = Files.createDirectories(Path.of("session_files", session.id()));
var page = client.beta().files().list(FileListParams.builder()
    .scopeId(session.id())
    .addBeta("managed-agents-2026-04-01")
    .build());
for (var entry : page.autoPager()) {
    if (!entry.downloadable().orElse(false)) continue; // the list also holds the files you mounted
    // The agent or the uploader chose entry.filename(), so save by file ID.
    try (var download = client.files().download(entry.id())) {
        Files.copy(download.body(), outDir.resolve(entry.id()), StandardCopyOption.REPLACE_EXISTING);
    }
    System.out.println(entry.id() + " " + entry.filename());
}
```

Выходные файлы могут появиться в списке через несколько секунд после того, как сессия перешла в idle (`shared/managed-agents-environments.md` -> Session outputs).

---

## Управление сессией

```java
// List environments
var environments = client.beta().environments().list();

// Retrieve a specific environment
var env = client.beta().environments().retrieve(environment.id());

// Archive an environment (read-only, existing sessions continue)
client.beta().environments().archive(environment.id());

// Delete an environment (only if no sessions reference it)
client.beta().environments().delete(environment.id());

// Delete a session
client.beta().sessions().delete(session.id());
```

---

## Проверка Webhook

`unwrap` проверяет подпись и timestamp и разбирает событие, либо бросает `AnthropicWebhookException`. Клиент, собранный через `fromEnv()`, читает секрет из `ANTHROPIC_WEBHOOK_SIGNING_KEY`. Типы событий и повторы: в `shared/managed-agents-webhooks.md`.

```java
import com.anthropic.core.UnwrapWebhookParams;
import com.anthropic.core.http.Headers;

var webhookEvent = client.beta().webhooks().unwrap(UnwrapWebhookParams.builder()
    .body(rawBody) // the request body as received, not re-serialized
    .headers(Headers.builder().putAll(requestHeaders).build()) // Map<String, List<String>>
    .build());
```

---

## Интеграция MCP Server

```java
import com.anthropic.models.beta.agents.BetaManagedAgentsMcpToolsetParams;
import com.anthropic.models.beta.agents.BetaManagedAgentsUrlMcpServerParams;

// Agent declares MCP server (no auth here - auth goes in a vault)
var agent = client.beta().agents().create(AgentCreateParams.builder()
    .name("GitHub Assistant")
    .model(BetaManagedAgentsModel.of("claude-opus-5-6"))
    .addMcpServer(BetaManagedAgentsUrlMcpServerParams.builder()
        .name("github")
        .url("https://api.githubcopilot.com/mcp/")
        .build())
    .addTool(BetaManagedAgentsAgentToolset20260401Params.builder()
        .defaultConfig(BetaManagedAgentsAgentToolsetDefaultConfigParams.builder()
            .permissionPolicy(BetaManagedAgentsAutoPolicy.builder().build())
            .build())
        .addConfig(BetaManagedAgentsWebFetchToolConfigParams.builder().enabled(false).build())
        .addConfig(BetaManagedAgentsWebSearchToolConfigParams.builder().enabled(false).build())
        .build())
    .addTool(BetaManagedAgentsMcpToolsetParams.builder()
        .mcpServerName("github")
        .build())
    .build());

// Session attaches vault(s) containing credentials for those MCP server URLs
var session = client.beta().sessions().create(SessionCreateParams.builder()
    .agent(BetaManagedAgentsAgentParams.builder()
        .id(agent.id())
        .version(agent.version())
        .build())
    .environmentId(environment.id())
    .asyncTools(BetaManagedAgentsSessionAsyncToolsEnabledParams.builder().build())
    .addVaultId(vault.id())
    .build());
```

Создание vault и добавление учётных данных: см. `shared/managed-agents-tools.md` §Vaults.

---

## Vaults

```java
import com.anthropic.core.JsonValue;
import com.anthropic.models.beta.vaults.VaultCreateParams;
import com.anthropic.models.beta.vaults.credentials.BetaManagedAgentsMcpOAuthCreateParams;
import com.anthropic.models.beta.vaults.credentials.BetaManagedAgentsMcpOAuthRefreshParams;
import com.anthropic.models.beta.vaults.credentials.BetaManagedAgentsMcpOAuthRefreshUpdateParams;
import com.anthropic.models.beta.vaults.credentials.BetaManagedAgentsMcpOAuthUpdateParams;
import com.anthropic.models.beta.vaults.credentials.CredentialCreateParams;
import com.anthropic.models.beta.vaults.credentials.CredentialUpdateParams;
import java.time.OffsetDateTime;

// Create a vault
var vault = client.beta().vaults().create(VaultCreateParams.builder()
    .displayName("Alice")
    .metadata(VaultCreateParams.Metadata.builder()
        .putAdditionalProperty("external_user_id", JsonValue.from("usr_abc123"))
        .build())
    .build());
System.out.println(vault.id()); // "vlt_01ABC..."

// Add an OAuth credential
var credential = client.beta().vaults().credentials().create(vault.id(),
    CredentialCreateParams.builder()
        .displayName("Alice's Slack")
        .auth(BetaManagedAgentsMcpOAuthCreateParams.builder()
            .mcpServerUrl("https://mcp.slack.com/mcp")
            .accessToken("xoxp-...")
            .expiresAt(OffsetDateTime.parse("2026-04-15T00:00:00Z"))
            .refresh(BetaManagedAgentsMcpOAuthRefreshParams.builder()
                .tokenEndpoint("https://slack.com/api/oauth.v2.access")
                .clientId("1234567890.0987654321")
                .scope("channels:read chat:write")
                .refreshToken("xoxe-1-...")
                .clientSecretPostTokenEndpointAuth("abc123...")
                .build())
            .build())
        .build());

// Rotate the credential (e.g., after a token refresh)
client.beta().vaults().credentials().update(credential.id(),
    CredentialUpdateParams.builder()
        .vaultId(vault.id())
        .auth(BetaManagedAgentsMcpOAuthUpdateParams.builder()
            .accessToken("xoxp-new-...")
            .expiresAt(OffsetDateTime.parse("2026-05-15T00:00:00Z"))
            .refresh(BetaManagedAgentsMcpOAuthRefreshUpdateParams.builder()
                .refreshToken("xoxe-1-new-...")
                .build())
            .build())
        .build());

// Archive a vault
client.beta().vaults().archive(vault.id());
```

---

## Интеграция репозитория GitHub

Смонтируйте репозиторий GitHub как ресурс сессии (vault держит учётные данные GitHub MCP):

```java
import com.anthropic.models.beta.sessions.BetaManagedAgentsGitHubRepositoryResourceParams;

var session = client.beta().sessions().create(SessionCreateParams.builder()
    .agent(agent.id())
    .environmentId(environment.id())
    .asyncTools(BetaManagedAgentsSessionAsyncToolsEnabledParams.builder().build())
    .addVaultId(vault.id())
    .addResource(BetaManagedAgentsGitHubRepositoryResourceParams.builder()
        .url("https://github.com/org/repo")
        .mountPath("/workspace/repo")
        .authorizationToken("ghp_your_github_token")
        .build())
    .build());
```

Несколько репозиториев на одной сессии:

```java
import java.util.List;

var resources = List.of(
    SessionCreateParams.Resource.ofGitHubRepository(BetaManagedAgentsGitHubRepositoryResourceParams.builder()
        .url("https://github.com/org/frontend")
        .mountPath("/workspace/frontend")
        .authorizationToken("ghp_your_github_token")
        .build()),
    SessionCreateParams.Resource.ofGitHubRepository(BetaManagedAgentsGitHubRepositoryResourceParams.builder()
        .url("https://github.com/org/backend")
        .mountPath("/workspace/backend")
        .authorizationToken("ghp_your_github_token")
        .build()));
```

Ротация токена авторизации репозитория:

```java
import com.anthropic.models.beta.sessions.resources.ResourceUpdateParams;

var listed = client.beta().sessions().resources().list(session.id());
var repoResourceId = listed.data().get(0).asGitHubRepository().id();

client.beta().sessions().resources().update(repoResourceId, ResourceUpdateParams.builder()
    .sessionId(session.id())
    .authorizationToken("ghp_your_new_github_token")
    .build());
```
