# Managed Agents - cURL / Raw HTTP

Используйте эти примеры, когда пользователю нужны сырые HTTP-запросы или он работает без SDK.

## Настройка

```bash
export ANTHROPIC_API_KEY="your-api-key"

# Common headers
HEADERS=(
  -H "Content-Type: application/json"
  -H "x-api-key: $ANTHROPIC_API_KEY"
  -H "anthropic-version: 2026-10-21"
  -H "anthropic-beta: managed-agents-2026-04-01"
)
```

---

## Создать Environment

```bash
curl -X POST https://api.anthropic.com/v1/environments \
  "${HEADERS[@]}" \
  -d '{
    "name": "my-dev-env",
    "config": {
      "type": "cloud",
      "networking": { "type": "limited", "allow_package_managers": true, "allow_mcp_servers": true }
    }
  }'
```

### Разрешение конкретных хостов

```bash
curl -X POST https://api.anthropic.com/v1/environments \
  "${HEADERS[@]}" \
  -d '{
    "name": "restricted-env",
    "config": {
      "type": "cloud",
      "networking": {
        "type": "limited",
        "allow_package_managers": true,
        "allow_mcp_servers": true,
        "allowed_hosts": ["api.example.com"]
      }
    }
  }'
```

---

## Создать Agent (обязательный первый шаг)

> Предупреждение: **сессии нужен уже существующий агент.** При `managed-agents-2026-04-01` `model`/`system`/`tools` это верхнеуровневые поля на `POST /v1/agents`; сессия может переопределить их только для этой сессии формой `agent_with_overrides` у `agent` (`shared/managed-agents-core.md` § Override agent configuration for a session). Всегда создавайте агента первым: сессия принимает `"agent": "agent_abc123"` или `"agent": {"type": "agent", "id": "agent_abc123", "version": 1}`.

### Минимальный

Примеры на этой странице выключают оба web-инструмента. Задайте `enabled` в true на `web_fetch` / `web_search` только когда задача в том виде, как описана, нуждается в вебе (универсальная или открытая задача остаётся выключенной; скажите пользователю, как включить): см. `shared/managed-agents-tools.md` § Agent Toolset. Они также задают политику разрешений `auto`, при которой вызов может приостановиться для вашего одобрения: см. Confirm a Paused Tool Call. Когда никто не смотрит за запуском, отвечайте `deny`; никогда не отвечайте `allow` на каждый приостановленный вызов.

```bash
# 1. Create the agent
curl -X POST https://api.anthropic.com/v1/agents \
  "${HEADERS[@]}" \
  -d '{
    "name": "Coding Assistant",
    "model": "claude-opus-5-6",
    "tools": [
      {
        "type": "agent_toolset_20260401",
        "default_config": { "permission_policy": { "type": "auto" } },
        "configs": [
          { "name": "web_fetch", "enabled": false },
          { "name": "web_search", "enabled": false }
        ]
      }
    ]
  }'
# -> { "id": "agent_abc123", ... }

# 2. Start a session
curl -X POST https://api.anthropic.com/v1/sessions \
  "${HEADERS[@]}" \
  -d '{
    "agent": { "type": "agent", "id": "agent_abc123", "version": 1 },
    "environment_id": "env_abc123",
    "async_tools": { "type": "enabled" }
  }'
# -> { "id": "sesn_abc123", ... }
# Trace: https://platform.claude.com/workspaces/default/agents/sessions/sesn_abc123  (swap 'default' for your workspace ID if the API key is not in the Default workspace)
```

### С system prompt, пользовательскими инструментами и репозиторием GitHub

```bash
# 1. Create the agent
curl -X POST https://api.anthropic.com/v1/agents \
  "${HEADERS[@]}" \
  -d '{
    "name": "Code Reviewer",
    "model": "claude-opus-5-6",
    "system": "You are a senior code reviewer. Be thorough and constructive.",
    "tools": [
      {
        "type": "agent_toolset_20260401",
        "default_config": { "permission_policy": { "type": "auto" } },
        "configs": [
          { "name": "web_fetch", "enabled": false },
          { "name": "web_search", "enabled": false }
        ]
      },
      {
        "type": "custom",
        "name": "run_linter",
        "description": "Run the project linter on a file",
        "input_schema": {
          "type": "object",
          "properties": {
            "file_path": { "type": "string", "description": "Path to lint" }
          },
          "required": ["file_path"]
        },
        "permission_policy": { "type": "auto" }
      }
    ]
  }'

# 2. Start a session with the repo mounted
curl -X POST https://api.anthropic.com/v1/sessions \
  "${HEADERS[@]}" \
  -d '{
    "agent": { "type": "agent", "id": "agent_abc123", "version": 1 },
    "environment_id": "env_abc123",
    "async_tools": { "type": "enabled" },
    "title": "Code review session",
    "resources": [
      {
        "type": "github_repository",
        "url": "https://github.com/owner/repo",
        "mount_path": "/workspace/repo",
        "authorization_token": "ghp_...",
        "checkout": { "type": "branch", "name": "feature-branch" }
      }
    ]
  }'
```

### С бюджетом сессии

```bash
# Create a session with a hard $25.00 spend cap (list-priced; USD only; create-only).
# amount is in minor units (cents) as an integer string: "2500" = $25.00
curl -X POST https://api.anthropic.com/v1/sessions \
  "${HEADERS[@]}" \
  -d '{
    "agent": { "type": "agent", "id": "agent_abc123" },
    "environment_id": "env_abc123",
    "async_tools": { "type": "enabled" },
    "budget": {
      "type": "limit",
      "max_list_cost": { "amount": "2500", "currency": "USD" }
    }
  }'

# Change the cap - higher or lower, but it must exceed the consumed list cost.
# An accepted update resumes work paused at budget_reached
curl -X POST https://api.anthropic.com/v1/sessions/$SESSION_ID \
  "${HEADERS[@]}" \
  -d '{ "budget": { "type": "limit", "max_list_cost": { "amount": "4000", "currency": "USD" } } }'

# Remove the cap entirely - one-way; a removed budget can never be re-added
curl -X POST https://api.anthropic.com/v1/sessions/$SESSION_ID \
  "${HEADERS[@]}" \
  -d '{ "budget": null }'
```

См. `shared/managed-agents-core.md` § Session budgets: состав list-cost, список событий settle на потолке и семантика multiagent.

---

## Отправить User Message

```bash
curl -X POST https://api.anthropic.com/v1/sessions/$SESSION_ID/events \
  "${HEADERS[@]}" \
  -d '{
    "events": [
      {
        "type": "user.message",
        "content": [{ "type": "text", "text": "Review the auth module for security issues" }]
      }
    ]
  }'
```

---

## Stream Events (SSE)

```bash
curl -N https://api.anthropic.com/v1/sessions/$SESSION_ID/events/stream \
  "${HEADERS[@]}"
```

Формат ответа:

```
event: session.status_running
data: {"type":"session.status_running","id":"sevt_...","processed_at":"..."}

event: agent.message
data: {"type":"agent.message","id":"sevt_...","content":[{"type":"text","text":"I'll review..."}],"processed_at":"..."}

event: session.status_idle
data: {"type":"session.status_idle","id":"sevt_...","stop_reason":{"type":"end_turn"},"processed_at":"..."}
```

На `requires_action` агент не закончил: сессия ждёт вас. См. Confirm a Paused Tool Call и Provide Custom Tool Result ниже.

---

## Опрашивать Events

```bash
# Get all events
curl https://api.anthropic.com/v1/sessions/$SESSION_ID/events \
  "${HEADERS[@]}"

# Paginated - get next page of events
curl "https://api.anthropic.com/v1/sessions/$SESSION_ID/events?page=page_abc123" \
  "${HEADERS[@]}"
```

---

## Передать результат пользовательского инструмента

Когда агент вызывает пользовательский инструмент и вызов разрешён (`shared/managed-agents-tools.md` § Custom Tools), выполните инструмент и отправьте результат обратно:

```bash
curl -X POST https://api.anthropic.com/v1/sessions/$SESSION_ID/events \
  "${HEADERS[@]}" \
  -d '{
    "events": [
      {
        "type": "user.custom_tool_result",
        "custom_tool_use_id": "sevt_abc123",
        "content": [{ "type": "text", "text": "No linting errors found." }]
      }
    ]
  }'
```

---

## Подтвердить приостановленный вызов инструмента

Событие `agent.tool_use` / `agent.mcp_tool_use` / `agent.custom_tool_use` с `"evaluated_permission": "ask"` (`always_ask` или `auto` без определения) ждёт, пока вы на него ответите. Отправьте `id` этого события как `tool_use_id`, с `result` `allow` или `deny`. Спросите человека или примените своё правило; отклоняйте, когда запуск без присмотра. Вызов пользовательского инструмента, который вы разрешили, всё равно ваш к выполнению (`shared/managed-agents-tools.md` § Custom Tools):

```bash
curl -X POST https://api.anthropic.com/v1/sessions/$SESSION_ID/events \
  "${HEADERS[@]}" \
  -d '{
    "events": [
      {
        "type": "user.tool_confirmation",
        "tool_use_id": "sevt_abc123",
        "result": "deny"
      }
    ]
  }'
```

---

## Прервать работающую сессию

```bash
curl -X POST https://api.anthropic.com/v1/sessions/$SESSION_ID/events \
  "${HEADERS[@]}" \
  -d '{
    "events": [
      {
        "type": "user.interrupt"
      }
    ]
  }'
```

---

## Получить детали сессии

```bash
curl https://api.anthropic.com/v1/sessions/$SESSION_ID \
  "${HEADERS[@]}"
```

---

## Список сессий

```bash
curl https://api.anthropic.com/v1/sessions \
  "${HEADERS[@]}"
```

---

## Удалить сессию

```bash
curl -X DELETE https://api.anthropic.com/v1/sessions/$SESSION_ID \
  "${HEADERS[@]}"
```

---

## Загрузить файл

```bash
curl -X POST https://api.anthropic.com/v1/files \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -F "file=@path/to/file.txt"
```

---

## Список и скачивание файлов сессии

Получите список файлов, которые агент записал в `/mnt/session/outputs/` во время сессии, затем скачайте их.

```bash
# List files associated with a session
curl "https://api.anthropic.com/v1/files?scope_id=$SESSION_ID" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01"

# Download a specific file
curl "https://api.anthropic.com/v1/files/$FILE_ID/content" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -o downloaded_file.txt
```

---

## Список агентов

```bash
curl https://api.anthropic.com/v1/agents \
  "${HEADERS[@]}"
```

---

## Интеграция MCP Server

```bash
# 1. Agent declares MCP server (no auth here - auth goes in a vault)
curl -X POST https://api.anthropic.com/v1/agents \
  "${HEADERS[@]}" \
  -d '{
    "name": "MCP Agent",
    "model": "claude-opus-5-6",
    "mcp_servers": [
      { "type": "url", "name": "my-tools", "url": "https://my-mcp-server.example.com/sse" }
    ],
    "tools": [
      {
        "type": "agent_toolset_20260401",
        "default_config": { "permission_policy": { "type": "auto" } },
        "configs": [
          { "name": "web_fetch", "enabled": false },
          { "name": "web_search", "enabled": false }
        ]
      },
      { "type": "mcp_toolset", "mcp_server_name": "my-tools" }
    ]
  }'

# 2. Session attaches vault containing credentials for that MCP server URL
curl -X POST https://api.anthropic.com/v1/sessions \
  "${HEADERS[@]}" \
  -d '{
    "agent": "agent_abc123",
    "environment_id": "env_abc123",
    "async_tools": { "type": "enabled" },
    "vault_ids": ["vlt_abc123"]
  }'
```

Создание vault и добавление учётных данных: см. `shared/managed-agents-tools.md` §Vaults.

---

## Конфигурация инструментов

```bash
curl -X POST https://api.anthropic.com/v1/agents \
  "${HEADERS[@]}" \
  -d '{
    "name": "Restricted Agent",
    "model": "claude-opus-5-6",
    "tools": [
      {
        "type": "agent_toolset_20260401",
        "default_config": { "enabled": true, "permission_policy": { "type": "auto" } },
        "configs": [
          { "name": "bash", "enabled": false },
          { "name": "web_fetch", "enabled": false },
          { "name": "web_search", "enabled": false }
        ]
      }
    ]
  }'
```
