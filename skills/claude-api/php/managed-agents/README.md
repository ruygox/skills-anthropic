# Managed Agents - PHP

> **Биндинги, которых нет здесь:** этот README покрывает самые частые потоки managed-agents для PHP. Если нужен класс, метод, пространство имён, поле или поведение, которого здесь нет, загрузите репозиторий PHP SDK **или нужную страницу документации** из `shared/live-sources.md`, а не угадывайте. Не экстраполируйте из форм cURL или SDK другого языка.

> **Агенты постоянные: создайте один раз, ссылайтесь по ID.** Сохраните ID агента, который вернул `$client->beta->agents->create`, и передавайте его в каждый последующий `->sessions->create`; не вызывайте `agents->create` на пути запроса. **Рекомендуется:** определяйте агентов и окружения как файлы под контролем версий, синхронизируемые через `ant apply`: см. `shared/anthropic-cli.md` (URL живой документации в `shared/live-sources.md`). CLI владеет control plane (create/update); ваш код владеет data plane (сессии с сохранённым ID). Примеры ниже показывают создание в коде на случай, когда нужно программно провижинить; в продакшене вызов create принадлежит setup, а не пути запроса.

## Установка

```bash
composer require "anthropic-ai/sdk" "guzzlehttp/guzzle"
```

Примерам на этой странице нужен PHP SDK 1.0.0+; более ранние версии требуют аргумент `type:` на большинстве вызовов `::with()`.

## Инициализация клиента

```php
use Anthropic\Client;

// Default - resolves credentials from the environment:
// ANTHROPIC_API_KEY, or ANTHROPIC_AUTH_TOKEN, or an `ant auth login` profile.
// Prefer this for local dev; don't hardcode a key.
$client = new Client();

// Explicit API key (only when you must inject a specific key)
$client = new Client(apiKey: 'your-api-key');
```

---

## Создать Environment

```php
$environment = $client->beta->environments->create(
    name: 'my-dev-env',
    config: ['type' => 'cloud', 'networking' => ['type' => 'limited', 'allow_package_managers' => true, 'allow_mcp_servers' => true]],
);
echo "Environment ID: {$environment->id}\n"; // env_...
```

---

## Создать Agent (обязательный первый шаг)

> Предупреждение: **сессии нужен уже существующий агент.** `model`/`system`/`tools` задаются на объекте агента; сессия может переопределить их только для этой сессии формой `agent_with_overrides` у `agent` (`shared/managed-agents-core.md` § Override agent configuration for a session). Всегда начинайте с `$client->beta->agents->create()`: сессия принимает `agent: $agent->id` или типизированный `BetaManagedAgentsAgentParams::with(id: $agent->id, version: $agent->version)`.

### Минимальный

Примеры на этой странице выключают оба web-инструмента. Задайте `enabled` в true на `web_fetch` / `web_search` только когда задача в том виде, как описана, нуждается в вебе (универсальная или открытая задача остаётся выключенной; скажите пользователю, как включить): см. `shared/managed-agents-tools.md` § Agent Toolset. Они также задают политику разрешений `auto`, при которой вызов может приостановиться для вашего одобрения: на это отвечает цикл событий в разделе Stream Events. Когда никто не смотрит за запуском, отвечайте `deny`; никогда не отвечайте `allow` на каждый приостановленный вызов.

```php
use Anthropic\Beta\Agents\BetaManagedAgentsAgentToolset20260401Params;
use Anthropic\Beta\Agents\BetaManagedAgentsAgentToolsetDefaultConfigParams;
use Anthropic\Beta\Agents\BetaManagedAgentsAutoPolicy;
use Anthropic\Beta\Agents\BetaManagedAgentsWebFetchToolConfigParams;
use Anthropic\Beta\Agents\BetaManagedAgentsWebSearchToolConfigParams;

// 1. Create the agent (reusable, versioned)
$agent = $client->beta->agents->create(
    name: 'Coding Assistant',
    model: 'claude-opus-5-6',
    system: 'You are a helpful coding assistant.',
    tools: [
        BetaManagedAgentsAgentToolset20260401Params::with(
            defaultConfig: BetaManagedAgentsAgentToolsetDefaultConfigParams::with(
                permissionPolicy: BetaManagedAgentsAutoPolicy::with(),
            ),
            configs: [
                BetaManagedAgentsWebFetchToolConfigParams::with(enabled: false),
                BetaManagedAgentsWebSearchToolConfigParams::with(enabled: false),
            ],
        ),
    ],
);

// 2. Start a session
$session = $client->beta->sessions->create(
    agent: ['type' => 'agent', 'id' => $agent->id, 'version' => $agent->version],
    environmentID: $environment->id,
    asyncTools: ['type' => 'enabled'],
    title: 'Quickstart session',
);
echo "Session ID: {$session->id}\n";
echo "Trace: https://platform.claude.com/workspaces/default/agents/sessions/{$session->id}\n"; // swap 'default' for your workspace ID if the API key is not in the Default workspace
```

### Обновление Agent

Обновление, которое меняет агента, создаёт новую версию; объект агента неизменяем в пределах версии.

```php
$updatedAgent = $client->beta->agents->update(
    $agent->id,
    version: $agent->version,
    system: 'You are a helpful coding agent. Always write tests.',
);
echo "New version: {$updatedAgent->version}\n";

// List all versions
foreach ($client->beta->agents->versions->list($agent->id)->pagingEachItem() as $version) {
    echo "Version {$version->version}: {$version->updatedAt->format(DateTimeInterface::ATOM)}\n";
}

// Archive the agent
$archived = $client->beta->agents->archive($agent->id);
echo "Archived at: {$archived->archivedAt->format(DateTimeInterface::ATOM)}\n";
```

---

## Отправить User Message

```php
$client->beta->sessions->events->send(
    $session->id,
    events: [
        [
            'type' => 'user.message',
            'content' => [['type' => 'text', 'text' => 'Review the auth module']],
        ],
    ],
);
```

> Совет: **Stream-first:** открывайте поток *до* отправки сообщения. Поток доставляет только события, которые происходят после его открытия. См. [Steering Patterns](../../shared/managed-agents-events.md#steering-patterns).

---

## Stream Events (SSE)

> Примечание: **Streaming transporter:** буферизующий PSR-18 клиент PHP по умолчанию никогда не возвращается для открытого потока событий сессии. Используйте streaming Guzzle transporter для вызовов `streamStream()`: остальные вызовы оставляют клиент по умолчанию.

```php
use Anthropic\Beta\Sessions\Events\ManagedAgentsUserToolConfirmationEventParams;

$streamingClient = new GuzzleHttp\Client(['stream' => true]);

// Open the stream first, then send the user message
$stream = $client->beta->sessions->events->streamStream(
    $session->id,
    requestOptions: ['transporter' => $streamingClient],
);
$client->beta->sessions->events->send(
    $session->id,
    events: [
        [
            'type' => 'user.message',
            'content' => [['type' => 'text', 'text' => 'Summarize the repo README']],
        ],
    ],
);

foreach ($stream as $event) {
    match ($event->type) {
        'agent.message' => array_walk(
            $event->content,
            static fn($block) => $block->type === 'text' ? print($block->text) : null,
        ),
        'agent.tool_use' => print("\n[Using tool: {$event->name}]\n"),
        'session.error' => printf("\n[Error: %s]", $event->error?->message ?? 'unknown'),
        default => null,
    };
    if (in_array($event->type, ['agent.tool_use', 'agent.mcp_tool_use'], true) && $event->evaluatedPermission === 'ask') {
        // Paused for your decision (always_ask, or auto with no determination)
        $client->beta->sessions->events->send(
            $session->id,
            events: [
                ManagedAgentsUserToolConfirmationEventParams::with(
                    // you write approve(): ask a person or apply your own rule; deny when unattended
                    result: approve($event) ? 'allow' : 'deny',
                    toolUseID: $event->id,
                ),
            ],
        );
    }
    // requires_action: waiting on you, keep streaming
    if ($event->type === 'session.status_idle' && $event->stopReason->type !== 'requires_action') {
        break;
    }
    if ($event->type === 'session.status_terminated') {
        break;
    }
}
$stream->close();
```

### Переподключение и tailing

При переподключении посередине сессии сначала перечислите прошлые события, чтобы дедуплицировать, затем читайте живые события. Отвечайте на приостановленные вызовы как в цикле выше, включая `ask` в истории без подтверждения и без результата.

```php
$stream = $client->beta->sessions->events->streamStream(
    $session->id,
    requestOptions: ['transporter' => $streamingClient],
);

// Stream is open and buffering. List history before tailing live.
$seenEventIds = [];
foreach ($client->beta->sessions->events->list($session->id)->pagingEachItem() as $event) {
    $seenEventIds[$event->id] = true;
}

// Tail live events, skipping anything already seen
foreach ($stream as $event) {
    if (isset($seenEventIds[$event->id])) {
        continue;
    }
    $seenEventIds[$event->id] = true;
    match ($event->type) {
        'agent.message' => array_walk(
            $event->content,
            static fn($block) => $block->type === 'text' ? print($block->text) : null,
        ),
        default => null,
    };
    // requires_action: keep streaming; answer each call at its own event, as under Stream Events
    if ($event->type === 'session.status_idle' && $event->stopReason->type !== 'requires_action') {
        break;
    }
}
$stream->close();
```

---

## Передать результат пользовательского инструмента

Сначала проверьте `evaluated_permission` события: подтвердите `ask` до запуска инструмента и никогда не запускайте и не отвечайте на `deny` (`shared/managed-agents-tools.md` -> Custom Tools).

```php
// $event is the agent.custom_tool_use event
$client->beta->sessions->events->send(
    $session->id,
    events: [
        [
            'type' => 'user.custom_tool_result',
            'customToolUseID' => $event->id,
            'content' => [['type' => 'text', 'text' => 'All 42 tests passed.']],
        ],
    ],
);
```

---

## Опрашивать Events

```php
foreach ($client->beta->sessions->events->list($session->id)->pagingEachItem() as $event) {
    echo "{$event->type}: {$event->id}\n";
}
```

---

## Загрузить файл

```php
use Anthropic\Beta\Sessions\BetaManagedAgentsFileResourceParams;
use Anthropic\Core\FileParam;

$csvPath = 'data.csv';
$file = $client->files->upload(
    file: FileParam::fromResource(fopen($csvPath, 'r'), contentType: 'text/csv'),
);
echo "File ID: {$file->id}\n";

// Mount in a session
$session = $client->beta->sessions->create(
    agent: $agent->id,
    environmentID: $environment->id,
    asyncTools: ['type' => 'enabled'],
    resources: [
        BetaManagedAgentsFileResourceParams::with(
            fileID: $file->id,
            mountPath: '/data.csv',
        ),
    ],
);
```

### Добавить и управлять ресурсами на существующей сессии

```php
// Attach an additional file to an open session
$resource = $client->beta->sessions->resources->add(
    $session->id,
    type: 'file',
    fileID: $file->id,
);
echo "{$resource->id}\n"; // "sesrsc_01ABC..."

// List resources on the session
$listed = $client->beta->sessions->resources->list($session->id);
foreach ($listed->data as $entry) {
    if ($entry->type === 'memory_store') continue; // has no id
    echo "{$entry->id} {$entry->type}\n";
}

// Detach a resource
$client->beta->sessions->resources->delete($resource->id, sessionID: $session->id);
```

---

## Список и скачивание файлов сессии

```php
$files = $client->beta->files->list(
    scopeID: 'sesn_abc123',
    betas: ['managed-agents-2026-04-01'],
);
$content = $client->beta->files->download($files->data[0]->id);
file_put_contents('output.txt', $content);
```

---

## Управление сессией

```php
// List environments
$environments = $client->beta->environments->list();

// Retrieve a specific environment
$env = $client->beta->environments->retrieve($environment->id);

// Archive an environment (read-only, existing sessions continue)
$client->beta->environments->archive($environment->id);

// Delete an environment (only if no sessions reference it)
$client->beta->environments->delete($environment->id);

// Delete a session
$client->beta->sessions->delete($session->id);
```

---

## Проверка Webhook

`$client->beta->webhooks->unwrap(file_get_contents('php://input'), getallheaders())` проверяет подпись по `ANTHROPIC_WEBHOOK_SIGNING_KEY` и возвращает типизированное событие, либо бросает `Anthropic\Core\Exceptions\WebhookException`. См. `shared/managed-agents-webhooks.md`.

---

## Интеграция MCP Server

```php
use Anthropic\Beta\Agents\BetaManagedAgentsAgentToolset20260401Params;
use Anthropic\Beta\Agents\BetaManagedAgentsAgentToolsetDefaultConfigParams;
use Anthropic\Beta\Agents\BetaManagedAgentsAutoPolicy;
use Anthropic\Beta\Agents\BetaManagedAgentsMCPToolsetParams;
use Anthropic\Beta\Agents\BetaManagedAgentsURLMCPServerParams;
use Anthropic\Beta\Agents\BetaManagedAgentsWebFetchToolConfigParams;
use Anthropic\Beta\Agents\BetaManagedAgentsWebSearchToolConfigParams;
use Anthropic\Beta\Sessions\BetaManagedAgentsAgentParams;

// Agent declares MCP server (no auth here - auth goes in a vault)
$agent = $client->beta->agents->create(
    name: 'GitHub Assistant',
    model: 'claude-opus-5-6',
    mcpServers: [
        BetaManagedAgentsURLMCPServerParams::with(
            name: 'github',
            url: 'https://api.githubcopilot.com/mcp/',
        ),
    ],
    tools: [
        BetaManagedAgentsAgentToolset20260401Params::with(
            defaultConfig: BetaManagedAgentsAgentToolsetDefaultConfigParams::with(
                permissionPolicy: BetaManagedAgentsAutoPolicy::with(),
            ),
            configs: [
                BetaManagedAgentsWebFetchToolConfigParams::with(enabled: false),
                BetaManagedAgentsWebSearchToolConfigParams::with(enabled: false),
            ],
        ),
        BetaManagedAgentsMCPToolsetParams::with(
            mcpServerName: 'github',
        ),
    ],
);

// Session attaches vault(s) containing credentials for those MCP server URLs
$session = $client->beta->sessions->create(
    agent: BetaManagedAgentsAgentParams::with(
        id: $agent->id,
        version: $agent->version,
    ),
    environmentID: $environment->id,
    asyncTools: ['type' => 'enabled'],
    vaultIDs: [$vault->id],
);
```

Создание vault и добавление учётных данных: см. `shared/managed-agents-tools.md` §Vaults.

---

## Vaults

```php
// Create a vault
$vault = $client->beta->vaults->create(
    displayName: 'Alice',
    metadata: ['external_user_id' => 'usr_abc123'],
);
echo $vault->id . "\n"; // "vlt_01ABC..."

// Add an OAuth credential
$credential = $client->beta->vaults->credentials->create(
    vaultID: $vault->id,
    displayName: "Alice's Slack",
    auth: [
        'type' => 'mcp_oauth',
        'mcp_server_url' => 'https://mcp.slack.com/mcp',
        'access_token' => 'xoxp-...',
        'expires_at' => '2026-04-15T00:00:00Z',
        'refresh' => [
            'token_endpoint' => 'https://slack.com/api/oauth.v2.access',
            'client_id' => '1234567890.0987654321',
            'scope' => 'channels:read chat:write',
            'refresh_token' => 'xoxe-1-...',
            'token_endpoint_auth' => [
                'type' => 'client_secret_post',
                'client_secret' => 'abc123...',
            ],
        ],
    ],
);

// Rotate the credential (e.g., after a token refresh)
$client->beta->vaults->credentials->update(
    $credential->id,
    vaultID: $vault->id,
    auth: [
        'type' => 'mcp_oauth',
        'access_token' => 'xoxp-new-...',
        'expires_at' => '2026-05-15T00:00:00Z',
        'refresh' => ['refresh_token' => 'xoxe-1-new-...'],
    ],
);

// Archive a vault
$client->beta->vaults->archive($vault->id);
```

---

## Интеграция репозитория GitHub

Смонтируйте репозиторий GitHub как ресурс сессии (vault держит учётные данные GitHub MCP):

```php
$session = $client->beta->sessions->create(
    agent: $agent->id,
    environmentID: $environment->id,
    asyncTools: ['type' => 'enabled'],
    vaultIDs: [$vault->id],
    resources: [
        [
            'type' => 'github_repository',
            'url' => 'https://github.com/org/repo',
            'mount_path' => '/workspace/repo',
            'authorization_token' => 'ghp_your_github_token',
        ],
    ],
);
```

Несколько репозиториев на одной сессии:

```php
$resources = [
    [
        'type' => 'github_repository',
        'url' => 'https://github.com/org/frontend',
        'mount_path' => '/workspace/frontend',
        'authorization_token' => 'ghp_your_github_token',
    ],
    [
        'type' => 'github_repository',
        'url' => 'https://github.com/org/backend',
        'mount_path' => '/workspace/backend',
        'authorization_token' => 'ghp_your_github_token',
    ],
];
```

Ротация authorization token репозитория:

```php
$listed = $client->beta->sessions->resources->list($session->id);
$repoResourceId = $listed->data[0]->id;

$client->beta->sessions->resources->update(
    $repoResourceId,
    sessionID: $session->id,
    authorizationToken: 'ghp_your_new_github_token',
);
```
