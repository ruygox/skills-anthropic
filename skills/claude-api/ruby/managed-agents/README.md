# Managed Agents - Ruby

> **Биндинги, которых нет здесь:** этот README покрывает самые частые потоки managed-agents для Ruby. Если нужен класс, метод, пространство имён, поле или поведение, которого здесь нет, загрузите репозиторий Ruby SDK **или нужную страницу документации** из `shared/live-sources.md`, а не угадывайте. Не экстраполируйте из форм cURL или SDK другого языка.

> **Агенты постоянные: создайте один раз, ссылайтесь по ID.** Сохраните ID агента, который вернул `client.beta.agents.create`, и передавайте его в каждый последующий `client.beta.sessions.create`; не вызывайте `agents.create` на пути запроса. **Рекомендуется:** определяйте агентов и окружения как файлы под контролем версий, синхронизируемые через `ant apply`: см. `shared/anthropic-cli.md` (URL живой документации в `shared/live-sources.md`). CLI владеет control plane (create/update); ваш код владеет data plane (сессии с сохранённым ID). Примеры ниже показывают создание в коде на случай, когда нужно программно провижинить; в продакшене вызов create принадлежит setup, а не пути запроса.

## Установка

```bash
gem install anthropic
```

## Инициализация клиента

> **Вход, как минимум до gem 2.22.0:** клиент никогда не обновляет вход `ant auth login`. См. `ruby/claude-api/README.md`.

```ruby
require "anthropic"

# Default - resolves credentials from the environment:
# ANTHROPIC_API_KEY, or ANTHROPIC_AUTH_TOKEN, or an `ant auth login` profile.
# Prefer this for local dev; don't hardcode a key.
client = Anthropic::Client.new

# Explicit API key (only when you must inject a specific key)
client = Anthropic::Client.new(api_key: "your-api-key")
```

> Предупреждение: **Подчёркивания в конце:** Ruby SDK использует `system_:` и `send_(` (подчёркивание в конце), чтобы не затенять `Kernel#system` и `Kernel#send`. Используйте эти формы во всём коде managed-agents.

---

## Создать Environment

```ruby
environment = client.beta.environments.create(
  name: "my-dev-env",
  config: {
    type: "cloud",
    networking: {type: "limited", allow_package_managers: true, allow_mcp_servers: true}
  }
)
puts "Environment ID: #{environment.id}" # env_...
```

---

## Создать Agent (обязательный первый шаг)

> Предупреждение: **сессии нужен уже существующий агент.** `model`/`system_`/`tools` задаются на объекте агента; сессия может переопределить их только для этой сессии формой `agent_with_overrides` у `agent` (`shared/managed-agents-core.md` § Override agent configuration for a session). Всегда начинайте с `client.beta.agents.create()`: сессия принимает `agent: agent.id` или типизированную форму хеша `agent: {type: "agent", id: agent.id, version: agent.version}`.

### Минимальный

Примеры на этой странице выключают оба web-инструмента. Задайте `enabled` в true на `web_fetch` / `web_search` только когда задача в том виде, как описана, нуждается в вебе (универсальная или открытая задача остаётся выключенной; скажите пользователю, как включить): см. `shared/managed-agents-tools.md` § Agent Toolset. Они также задают политику разрешений `auto`, при которой вызов может приостановиться для вашего одобрения: на это отвечает цикл событий в разделе Stream Events. Когда никто не смотрит за запуском, отвечайте `deny`; никогда не отвечайте `allow` на каждый приостановленный вызов.

```ruby
# 1. Create the agent (reusable, versioned)
agent = client.beta.agents.create(
  name: "Coding Assistant",
  model: :"claude-opus-5-6",
  system_: "You are a helpful coding assistant.",
  tools: [
    {
      type: "agent_toolset_20260401",
      default_config: {permission_policy: {type: "auto"}},
      configs: [
        {name: "web_fetch", enabled: false},
        {name: "web_search", enabled: false}
      ]
    }
  ]
)

# 2. Start a session
session = client.beta.sessions.create(
  agent: {type: "agent", id: agent.id, version: agent.version},
  environment_id: environment.id,
  async_tools: {type: "enabled"},
  title: "Quickstart session"
)
puts "Session ID: #{session.id}"
puts "Trace: https://platform.claude.com/workspaces/default/agents/sessions/#{session.id}"  # swap 'default' for your workspace ID if the API key is not in the Default workspace
```

### Обновление Agent

Обновление, которое меняет агента, создаёт новую версию; объект агента неизменяем в пределах версии.

```ruby
updated_agent = client.beta.agents.update(
  agent.id,
  version: agent.version,
  system_: "You are a helpful coding agent. Always write tests."
)
puts "New version: #{updated_agent.version}"

# List all versions
client.beta.agents.versions.list(agent.id).auto_paging_each do |version|
  puts "Version #{version.version}: #{version.updated_at.iso8601}"
end

# Archive the agent
archived = client.beta.agents.archive(agent.id)
puts "Archived at: #{archived.archived_at.iso8601}"
```

---

## Отправить User Message

```ruby
client.beta.sessions.events.send_(
  session.id,
  events: [{
    type: "user.message",
    content: [{type: "text", text: "Review the auth module"}]
  }]
)
```

> Совет: **Stream-first:** открывайте поток *до* отправки сообщения. Поток доставляет только события, которые происходят после его открытия. См. [Steering Patterns](../../shared/managed-agents-events.md#steering-patterns).

---

## Stream Events (SSE)

```ruby
# Open the stream first, then send the user message
stream = client.beta.sessions.events.stream_events(session.id)

client.beta.sessions.events.send_(
  session.id,
  events: [{
    type: "user.message",
    content: [{type: "text", text: "Summarize the repo README"}]
  }]
)

stream.each do |event|
  case event.type
  in :"agent.message"
    event.content.each { |block| print block.text }
  in :"agent.tool_use" | :"agent.mcp_tool_use"
    puts "\n[Using tool: #{event.name}]"
    if event.evaluated_permission == :ask
      # Paused for your decision (always_ask, or auto with no determination)
      client.beta.sessions.events.send_(
        session.id,
        events: [{
          type: "user.tool_confirmation",
          tool_use_id: event.id,
          # you write approve: ask a person or apply your own rule; deny when unattended
          result: approve(event) ? "allow" : "deny"
        }]
      )
    end
  in :"session.status_idle"
    break unless event.stop_reason.type == :requires_action # waiting on you, keep streaming
  in :"session.error"
    puts "\n[Error: #{event.error&.message || "unknown"}]" # work can stay open, so keep streaming
  in :"session.status_terminated"
    break
  else
    # ignore other event types
  end
end
```

> Примечание: `.type` события это Symbol (сравнивайте с `:"agent.message"`, а не `"agent.message"`).

### Переподключение и tailing

При переподключении посередине сессии сначала перечислите прошлые события, чтобы дедуплицировать, затем читайте живые события. Отвечайте на приостановленные вызовы как в цикле выше, включая `ask` в истории без подтверждения и без результата.

```ruby
require "set"

stream = client.beta.sessions.events.stream_events(session.id)

# Stream is open and buffering. List history before tailing live.
seen_event_ids = Set.new
client.beta.sessions.events.list(session.id).auto_paging_each { |past| seen_event_ids << past.id }

# Tail live events, skipping anything already seen
stream.each do |event|
  next if seen_event_ids.include?(event.id)
  seen_event_ids << event.id
  case event.type
  in :"agent.message"
    event.content.each { |block| print block.text }
  in :"session.status_idle"
    # requires_action: keep streaming; answer each call at its own event, as under Stream Events
    break unless event.stop_reason.type == :requires_action
  else
    # ignore other event types
  end
end
```

---

## Передать результат пользовательского инструмента

Сначала проверьте `evaluated_permission` события: подтвердите `ask` до запуска инструмента и никогда не запускайте и не отвечайте на `deny` (`shared/managed-agents-tools.md` -> Custom Tools).

```ruby
client.beta.sessions.events.send_(
  session.id,
  events: [{
    type: "user.custom_tool_result",
    custom_tool_use_id: "sevt_abc123", # the agent.custom_tool_use event's id
    content: [{type: "text", text: "All 42 tests passed."}]
  }]
)
```

---

## Опрашивать Events

```ruby
client.beta.sessions.events.list(session.id).auto_paging_each do |event|
  puts "#{event.type}: #{event.id}"
end
```

---

## Загрузить файл

```ruby
require "pathname"

file = client.beta.files.upload(file: Pathname("data.csv"))
puts "File ID: #{file.id}"

# Mount in a session
session = client.beta.sessions.create(
  agent: agent.id,
  environment_id: environment.id,
  async_tools: {type: "enabled"},
  resources: [
    {
      type: "file",
      file_id: file.id,
      mount_path: "/data.csv"
    }
  ]
)
```

### Добавить и управлять ресурсами на существующей сессии

```ruby
# Attach an additional file to an open session
resource = client.beta.sessions.resources.add(
  session.id,
  type: "file",
  file_id: file.id
)
puts resource.id # "sesrsc_01ABC..."

# List resources on the session (a memory store entry has no id)
listed = client.beta.sessions.resources.list(session.id)
listed.data.each { |entry| puts "#{entry.id} #{entry.type}" unless entry.type == :memory_store }

# Detach a resource
client.beta.sessions.resources.delete(resource.id, session_id: session.id)
```

---

## Список и скачивание файлов сессии

```ruby
files = client.beta.files.list(scope_id: "sesn_abc123", betas: ["managed-agents-2026-04-01"])
content = client.beta.files.download(files.data[0].id)
File.binwrite("output.txt", content.read)
```

---

## Управление сессией

```ruby
# List environments
environments = client.beta.environments.list

# Retrieve a specific environment
env = client.beta.environments.retrieve(environment.id)

# Archive an environment (read-only, existing sessions continue)
client.beta.environments.archive(environment.id)

# Delete an environment (only if no sessions reference it)
client.beta.environments.delete(environment.id)

# Delete a session
client.beta.sessions.delete(session.id)
```

---

## Интеграция MCP Server

```ruby
# Agent declares MCP server (no auth here - auth goes in a vault)
agent = client.beta.agents.create(
  name: "GitHub Assistant",
  model: :"claude-opus-5-6",
  mcp_servers: [
    {
      type: "url",
      name: "github",
      url: "https://api.githubcopilot.com/mcp/"
    }
  ],
  tools: [
    {
      type: "agent_toolset_20260401",
      default_config: {permission_policy: {type: "auto"}},
      configs: [
        {name: "web_fetch", enabled: false},
        {name: "web_search", enabled: false}
      ]
    },
    {type: "mcp_toolset", mcp_server_name: "github"}
  ]
)

# Session attaches vault(s) containing credentials for those MCP server URLs
session = client.beta.sessions.create(
  agent: {type: "agent", id: agent.id, version: agent.version},
  environment_id: environment.id,
  async_tools: {type: "enabled"},
  vault_ids: [vault.id]
)
```

Создание vault и добавление учётных данных: см. `shared/managed-agents-tools.md` §Vaults.

---

## Vaults

```ruby
# Create a vault
vault = client.beta.vaults.create(
  display_name: "Alice",
  metadata: {external_user_id: "usr_abc123"}
)
puts vault.id # "vlt_01ABC..."

# Add an OAuth credential
credential = client.beta.vaults.credentials.create(
  vault.id,
  display_name: "Alice's Slack",
  auth: {
    type: "mcp_oauth",
    mcp_server_url: "https://mcp.slack.com/mcp",
    access_token: "xoxp-...",
    expires_at: "2026-04-15T00:00:00Z",
    refresh: {
      token_endpoint: "https://slack.com/api/oauth.v2.access",
      client_id: "1234567890.0987654321",
      scope: "channels:read chat:write",
      refresh_token: "xoxe-1-...",
      token_endpoint_auth: {
        type: "client_secret_post",
        client_secret: "abc123..."
      }
    }
  }
)

# Rotate the credential (e.g., after a token refresh)
client.beta.vaults.credentials.update(
  credential.id,
  vault_id: vault.id,
  auth: {
    type: "mcp_oauth",
    access_token: "xoxp-new-...",
    expires_at: "2026-05-15T00:00:00Z",
    refresh: {refresh_token: "xoxe-1-new-..."}
  }
)

# Archive a vault
client.beta.vaults.archive(vault.id)
```

---

## Интеграция репозитория GitHub

Смонтируйте репозиторий GitHub как ресурс сессии (vault держит учётные данные GitHub MCP):

```ruby
session = client.beta.sessions.create(
  agent: agent.id,
  environment_id: environment.id,
  async_tools: {type: "enabled"},
  vault_ids: [vault.id],
  resources: [
    {
      type: "github_repository",
      url: "https://github.com/org/repo",
      mount_path: "/workspace/repo",
      authorization_token: "ghp_your_github_token"
    }
  ]
)
```

Несколько репозиториев на одной сессии:

```ruby
resources = [
  {
    type: "github_repository",
    url: "https://github.com/org/frontend",
    mount_path: "/workspace/frontend",
    authorization_token: "ghp_your_github_token"
  },
  {
    type: "github_repository",
    url: "https://github.com/org/backend",
    mount_path: "/workspace/backend",
    authorization_token: "ghp_your_github_token"
  }
]
```

Ротация authorization token репозитория:

```ruby
listed = client.beta.sessions.resources.list(session.id)
repo_resource_id = listed.data.first.id

client.beta.sessions.resources.update(
  repo_resource_id,
  session_id: session.id,
  authorization_token: "ghp_your_new_github_token"
)
```
