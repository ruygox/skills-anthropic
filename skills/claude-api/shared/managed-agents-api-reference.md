# Managed Agents: справочник эндпоинтов

Все эндпоинты требуют заголовок `anthropic-version` (например `2026-10-21`) и API-ключ, посланный в заголовке `x-api-key` или как `Authorization: Bearer <key>` (релизы SDK, которые шлют `2026-10-21`, используют Bearer). Эндпоинты Managed Agents дополнительно требуют заголовок `anthropic-beta`.

> Большинству пользователей следует определять агентов и окружения как файлы под контролем версий, синхронизируемые через `ant apply`: см. `shared/anthropic-cli.md`. Эндпоинты ниже это лежащий под ними API, которым управляют CLI и SDK.

## Beta Headers

```
anthropic-beta: managed-agents-2026-04-01
```

SDK добавляет этот заголовок автоматически для всех вызовов `client.beta.{agents,environments,sessions,vaults,deployments,deployment_runs}.*`. Эндпоинты memory store (`client.beta.memory_stores.*`) используют вместо этого `agent-memory-2026-07-22`, который SDK тоже ставит; отправка обоих заголовков на запрос memory store возвращает 400. Files и Skills API вышли из беты и не нуждаются в beta header.

---

## Справочник методов SDK

Все ресурсы под пространством имён `beta`. Python и TypeScript разделяют идентичные имена методов.

| Resource | Python / TypeScript (`client.beta.*`) | Go (`client.Beta.*`) |
| --- | --- | --- |
| Agents | `agents.create` / `retrieve` / `update` / `list` / `archive` | `Agents.New` / `Get` / `Update` / `List` / `Archive` |
| Agent Versions | `agents.versions.list` | `Agents.Versions.List` |
| Environments | `environments.create` / `retrieve` / `update` / `list` / `delete` / `archive` | `Environments.New` / `Get` / `Update` / `List` / `Delete` / `Archive` |
| Environment Work (self-hosted) | `environments.work.poller` / `stats` / `stop` | См. `shared/managed-agents-self-hosted-sandboxes.md` |
| Sessions | `sessions.create` / `retrieve` / `update` / `list` / `delete` / `archive` | `Sessions.New` / `Get` / `Update` / `List` / `Delete` / `Archive` |
| Session Events | `sessions.events.list` / `send` / `stream` | `Sessions.Events.List` / `Send` / `StreamEvents` |
| Session Threads | `sessions.threads.list` / `retrieve` / `archive`; `sessions.threads.events.list` / `stream` | `Sessions.Threads.List` / `Get` / `Archive`; `Sessions.Threads.Events.List` / `StreamEvents` |
| Session Resources | `sessions.resources.add` / `retrieve` / `update` / `list` / `delete` | `Sessions.Resources.Add` / `Get` / `Update` / `List` / `Delete` |
| Deployments | `deployments.create` / `update` / `pause` / `unpause` / `archive` / `run` | Ещё не документировано: загрузите репозиторий SDK (`shared/live-sources.md`) |
| Deployment Runs | `deployment_runs.list` / `retrieve` (TS: `deploymentRuns.*`) | Ещё не документировано: загрузите репозиторий SDK (`shared/live-sources.md`) |
| Vaults | `vaults.create` / `retrieve` / `update` / `list` / `delete` / `archive` | `Vaults.New` / `Get` / `Update` / `List` / `Delete` / `Archive` |
| Credentials | `vaults.credentials.create` / `retrieve` / `update` / `list` / `delete` / `archive` / `mcp_oauth_validate` | `Vaults.Credentials.New` / `Get` / `Update` / `List` / `Delete` / `Archive` / `McpOauthValidate` |
| Memory Stores | `memory_stores.create` / `retrieve` / `update` / `list` / `delete` / `archive` | `MemoryStores.New` / `Get` / `Update` / `List` / `Delete` / `Archive` |
| Memories | `memory_stores.memories.create` / `retrieve` / `update` / `list` / `delete` | `MemoryStores.Memories.New` / `Get` / `Update` / `List` / `Delete` |
| Memory Versions | `memory_stores.memory_versions.list` / `retrieve` / `redact` | `MemoryStores.MemoryVersions.List` / `Get` / `Redact` |

**Особенности имён, на которые смотреть:**
- У Agents и Session Threads **нет delete**, только `archive`. Archive **окончателен**: агент становится только для чтения, новые сессии не могут на него ссылаться, и нет unarchive. Environments, Sessions, Vaults, Credentials и Memory Stores имеют и `delete`, и `archive`; Session Resources, Files, Skills и Memories только `delete`; Memory Versions не имеют ни того, ни другого, только `redact`.
- Ресурсы сессии используют `add` (не `create`).
- Поток событий Go это `StreamEvents` (не `Stream`).
- Класс self-hosted worker это `EnvironmentWorker` из `anthropic.lib.environments` / `@anthropic-ai/sdk/helpers/beta/environments` / `anthropic-sdk-go/v2/lib/environments`; `client.beta.environments.work.worker(...)` это фабрика, которая возвращает тот же класс, рядом с клиентскими методами `environments.work.poller/stats/stop`.

**Сокращение агента:** `agent` на create сессии принимает три формы: голая строка (`agent="agent_abc123"`, последняя версия), закреплённая ссылка `{type: "agent", id, version}` или `{type: "agent_with_overrides", id, version?, model?, system?, tools?, mcp_servers?, skills?}`, чтобы переопределить те поля только для этой сессии (см. `shared/managed-agents-core.md` -> Override agent configuration for a session).

**Сокращение модели:** `model` на create агента принимает либо голую строку (`model="claude-opus-5-6"`: использует скорость `standard`), либо полный объект конфига, который принимает `speed`, `effort` и `inference_geo` рядом с `id`: `{id: "claude-opus-5-5", speed: "fast"}`, `{id: "claude-opus-5-6", effort: "high"}`, `{id: "claude-opus-5-6", inference_geo: "us"}`. `effort` принимает строку уровня (`low`/`medium`/`high`/`xhigh`/`max`) или `{type: "<level>"}`, и в per-session `model` override задаёт уровень effort сессии (собственный `effort` агента не переносится, и `model` override без `effort` работает на default-уровне effort той модели). `inference_geo` (`"us"` | `"global"`) закрепляет географию, обслуживающую запросы модели агента, и также применяется в per-session `model` override. См. `shared/managed-agents-core.md` -> Effort on the agent model / Pinning inference geography. Заметка: в Managed Agents `speed: "fast"` работает на Claude Opus 5.5 (Claude API и Claude Models on Google Cloud (Anthropic managed)) и Claude Opus 5 (только Claude API); для запросов Messages API и других платформ см. SKILL.md -> Fast Mode. Fast mode Opus 4.7 и Opus 4.8 снят; `speed: "fast"` на любом из них возвращает ошибку.

---

## Agents

**Первый шаг каждого потока.** Сессиям нужен заранее созданный агент.

| Method   | Path                                             | Operation        | Description                              |
| -------- | ------------------------------------------------ | ---------------- | ---------------------------------------- |
| `GET` | `/v1/agents` | ListAgents | Список агентов |
| `POST` | `/v1/agents` | CreateAgent | Создать сохранённую конфигурацию агента |
| `GET` | `/v1/agents/{agent_id}` | GetAgent | Получить детали агента |
| `POST` | `/v1/agents/{agent_id}` | UpdateAgent | Обновить конфигурацию агента. `version` **необязателен**: укажите его (>= 1) для optimistic concurrency (несовпадение возвращает 409) или опустите для безусловного last-write-wins обновления. |
| `POST` | `/v1/agents/{agent_id}/archive` | ArchiveAgent | Архивировать агента. Делает его **только для чтения**; существующие сессии продолжаются, новые сессии не могут на него ссылаться. Нет unarchive: это терминальное состояние. |
| `GET` | `/v1/agents/{agent_id}/versions` | ListAgentVersions | Список версий агента |

## Sessions

| Method   | Path                                             | Operation        | Description                              |
| -------- | ------------------------------------------------ | ---------------- | ---------------------------------------- |
| `GET` | `/v1/sessions` | ListSessions | Список сессий (с пагинацией) |
| `POST` | `/v1/sessions` | CreateSession | Создать новую сессию |
| `GET` | `/v1/sessions/{session_id}` | GetSession | Получить детали сессии |
| `POST` | `/v1/sessions/{session_id}` | UpdateSession | Обновить `metadata`/`title` сессии, `agent.tools`/`agent.mcp_servers` (override, локальный для сессии; сессия должна быть `idle`) или `budget`: сменить потолок (выше или ниже; новое значение должно превышать потреблённую list cost) или снять его через `null`; снятие одностороннее, и бюджет никогда нельзя добавить после create. `vault_ids` только при create (отвергается на update). См. `shared/managed-agents-core.md` -> Updating the agent configuration mid-session / Session budgets. |
| `DELETE` | `/v1/sessions/{session_id}` | DeleteSession | Удалить сессию |
| `POST` | `/v1/sessions/{session_id}/archive` | ArchiveSession | Архивировать сессию |

## Events

| Method   | Path                                             | Operation        | Description                              |
| -------- | ------------------------------------------------ | ---------------- | ---------------------------------------- |
| `GET` | `/v1/sessions/{session_id}/events` | ListEvents | Список событий (polling, с пагинацией) |
| `POST` | `/v1/sessions/{session_id}/events` | SendEvents | Отправить события (сообщение пользователя, результат инструмента) |
| `GET` | `/v1/sessions/{session_id}/events/stream` | StreamEvents | Поточить события через SSE. Необязательный `event_deltas[]=agent.message` / `agent.thinking` делает opt-in событий live-preview `event_start`/`event_delta`: см. `shared/managed-agents-events.md` § Live previews. |

## Session Threads

Потоки событий на субагента в multiagent-сессиях. См. `shared/managed-agents-multiagent.md`.

| Method   | Path                                             | Operation        | Description                              |
| -------- | ------------------------------------------------ | ---------------- | ---------------------------------------- |
| `GET` | `/v1/sessions/{session_id}/threads` | ListThreads | Список потоков (с пагинацией) |
| `GET` | `/v1/sessions/{session_id}/threads/{thread_id}` | GetThread | Получить один поток (несёт снимок `agent`, `status`, `parent_thread_id`, `stats`, `usage`) |
| `POST` | `/v1/sessions/{session_id}/threads/{thread_id}/archive` | ArchiveThread | Архивировать поток |
| `GET` | `/v1/sessions/{session_id}/threads/{thread_id}/events` | ListThreadEvents | Список прошлых событий одного потока (с пагинацией) |
| `GET` | `/v1/sessions/{session_id}/threads/{thread_id}/stream` | StreamThreadEvents | Поточить один поток через SSE (SDK: `threads.events.stream`) |

## Session Resources

| Method   | Path                                                    | Operation        | Description                              |
| -------- | ------------------------------------------------------- | ---------------- | ---------------------------------------- |
| `GET` | `/v1/sessions/{session_id}/resources` | ListResources | Список ресурсов, прикреплённых к сессии |
| `POST` | `/v1/sessions/{session_id}/resources` | AddResource | Прикрепить ресурс `file` или `github_repository` (метод SDK: `add`, не `create`). Ресурсы `memory_store` прикрепляются только при create сессии. Self-hosted окружения принимают **только** `memory_store` (при create); `file` / `github_repository` там отвергаются. |
| `GET` | `/v1/sessions/{session_id}/resources/{resource_id}` | GetResource | Получить один ресурс |
| `POST` | `/v1/sessions/{session_id}/resources/{resource_id}` | UpdateResource | Обновить ресурс |
| `DELETE` | `/v1/sessions/{session_id}/resources/{resource_id}` | DeleteResource | Снять ресурс с сессии |

## Environments

| Method   | Path                                                             | Operation            | Description                         |
| -------- | ---------------------------------------------------------------- | -------------------- | ----------------------------------- |
| `POST`   | `/v1/environments`                                     | CreateEnvironment    | Создать окружение                  |
| `GET`    | `/v1/environments`                                     | ListEnvironments     | Список окружений                   |
| `GET`    | `/v1/environments/{environment_id}`                    | GetEnvironment       | Получить детали окружения             |
| `POST`   | `/v1/environments/{environment_id}`                    | UpdateEnvironment    | Обновить окружение                  |
| `DELETE` | `/v1/environments/{environment_id}`                    | DeleteEnvironment    | Удалить окружение. Возвращает 204. |
| `POST`   | `/v1/environments/{environment_id}/archive`            | ArchiveEnvironment   | Архивировать окружение. Делает его **только для чтения**; существующие сессии продолжаются, новые сессии не могут на него ссылаться. Нет unarchive: это терминальное состояние. |
| `GET`    | `/v1/environments/{environment_id}/work/stats`         | WorkQueueStats       | Глубина/ожидание/воркеры очереди работ self-hosted. Auth `x-api-key`. См. `shared/managed-agents-self-hosted-sandboxes.md`. |
| `POST`   | `/v1/environments/{environment_id}/work/{work_id}/stop` | StopWork            | Self-hosted: остановить взятый элемент работы. Auth `x-api-key`. |

Для `type: "self_hosted"` `config` это голый `{"type": "self_hosted"}`: `networking` и `packages` не применяются. (С сетью `limited` `allowed_hosts` также применяется к `web_search` / `web_fetch`; сеть `unrestricted` и self-hosted окружения их не ограничивают. В обоих типах окружения их можно выключить (`enabled: false`) или ограничить на инструмент через `allowed_domains` / `blocked_domains` в toolset агента; см. `shared/managed-agents-tools.md`.)

## Deployments

Запланированные deployments (`depl_` ID) гоняют агента по повторяющемуся cron-расписанию: каждое срабатывание создаёт сессию. См. `shared/managed-agents-scheduled-deployments.md` для концептуального руководства (семантика cron/DST, поведение при неудаче, жизненный цикл).

| Method   | Path                                             | Operation        | Description                              |
| -------- | ------------------------------------------------ | ---------------- | ---------------------------------------- |
| `POST`   | `/v1/deployments`                                | CreateDeployment | Создать запланированный deployment            |
| `POST`   | `/v1/deployments/{deployment_id}`                | UpdateDeployment | Обновить конфигурацию deployment (см. `shared/managed-agents-scheduled-deployments.md`) |
| `POST`   | `/v1/deployments/{deployment_id}/pause`          | PauseDeployment  | Подавить запланированные триггеры (обратимо; ручные прогоны всё ещё разрешены) |
| `POST`   | `/v1/deployments/{deployment_id}/unpause`        | UnpauseDeployment | Возобновить со следующего вхождения (без догоняющего запуска) |
| `POST`   | `/v1/deployments/{deployment_id}/archive`        | ArchiveDeployment | **Терминально**: расписание останавливается, deployment становится неизменяемым |
| `POST`   | `/v1/deployments/{deployment_id}/run`            | RunDeployment    | Запустить ручной прогон немедленно (`trigger_context.type: "manual"`); работает и на паузе |

## Deployment Runs

Каждая попытка триггера (запланированная или ручная) пишет запись `deployment_run` (ID `drun_`), несущую либо созданный `session_id`, либо `error.type` (например `environment_archived_error`, `agent_archived_error`, `vault_not_found_error`, `session_rate_limited_error`).

| Method   | Path                                             | Operation        | Description                              |
| -------- | ------------------------------------------------ | ---------------- | ---------------------------------------- |
| `GET`    | `/v1/deployment_runs?deployment_id=...`          | ListDeploymentRuns | Список прогонов deployment (с пагинацией; фильтр неудач через `has_error=true`) |
| `GET`    | `/v1/deployment_runs/{deployment_run_id}`        | GetDeploymentRun   | Получить один прогон по ID (событие webhook `deployment_run.*` несёт это как `data.deployment_run_id`) |

## Vaults

Vaults хранят учётные данные, которыми Anthropic управляет от вашего имени: учётные данные MCP (OAuth с auto-refresh, или статические bearer tokens) и учётные данные `environment_variable`, подставляемые в исходящие запросы на egress. Прикрепляйте к сессиям через `vault_ids`. См. `managed-agents-tools.md` §Vaults для концептуального руководства и форм учётных данных.

| Method   | Path                                             | Operation        | Description                              |
| -------- | ------------------------------------------------ | ---------------- | ---------------------------------------- |
| `POST`   | `/v1/vaults`                                     | CreateVault      | Создать vault                           |
| `GET`    | `/v1/vaults`                                     | ListVaults       | Список vaults                              |
| `GET`    | `/v1/vaults/{vault_id}`                          | GetVault         | Получить детали vault                        |
| `POST`   | `/v1/vaults/{vault_id}`                          | UpdateVault      | Обновить vault                             |
| `DELETE` | `/v1/vaults/{vault_id}`                          | DeleteVault      | Удалить vault                             |
| `POST`   | `/v1/vaults/{vault_id}/archive`                  | ArchiveVault     | Архивировать vault                            |

## Credentials

Credentials это отдельные секреты, хранимые внутри vault.

| Method   | Path                                                              | Operation          | Description                  |
| -------- | ----------------------------------------------------------------- | ------------------ | ---------------------------- |
| `POST`   | `/v1/vaults/{vault_id}/credentials`                               | CreateCredential   | Создать учётные данные          |
| `GET`    | `/v1/vaults/{vault_id}/credentials`                               | ListCredentials    | Список учётных данных в vault    |
| `GET`    | `/v1/vaults/{vault_id}/credentials/{credential_id}`               | GetCredential      | Получить метаданные учётных данных      |
| `POST`   | `/v1/vaults/{vault_id}/credentials/{credential_id}`               | UpdateCredential   | Обновить учётные данные            |
| `DELETE` | `/v1/vaults/{vault_id}/credentials/{credential_id}`               | DeleteCredential   | Удалить учётные данные            |
| `POST`   | `/v1/vaults/{vault_id}/credentials/{credential_id}/archive`       | ArchiveCredential  | Архивировать учётные данные           |
| `POST`   | `/v1/vaults/{vault_id}/credentials/{credential_id}/mcp_oauth_validate` | McpOauthValidate | Проверить учётные данные MCP OAuth |

## Memory Stores

Постоянная память в масштабе workspace, которая переживает сессии. Прикрепляйте к сессии через запись `{"type": "memory_store", "memory_store_id": ...}` в `resources[]` (только при create сессии). См. `shared/managed-agents-memory.md` для концептуального руководства, интерфейса агента FUSE-mount, предусловий и версионирования.

| Method   | Path                                             | Operation          | Description                              |
| -------- | ------------------------------------------------ | ------------------ | ---------------------------------------- |
| `POST`   | `/v1/memory_stores`                              | CreateMemoryStore  | Создать store (`name`, `description`, `metadata`) |
| `GET`    | `/v1/memory_stores`                              | ListMemoryStores   | Список stores (`include_archived`, `created_at_{gte,lte}`) |
| `GET`    | `/v1/memory_stores/{memory_store_id}`            | GetMemoryStore     | Получить детали store                        |
| `POST`   | `/v1/memory_stores/{memory_store_id}`            | UpdateMemoryStore  | Обновить store                             |
| `DELETE` | `/v1/memory_stores/{memory_store_id}`            | DeleteMemoryStore  | Удалить store                             |
| `POST`   | `/v1/memory_stores/{memory_store_id}/archive`    | ArchiveMemoryStore | Архивировать store. Архивированный store нельзя прикрепить к новым сессиям или писать в него; чтения API, удаления и redaction всё ещё работают. Нет unarchive. См. `shared/managed-agents-memory.md`. |

## Memories

Отдельные текстовые документы внутри store (<= 100KB каждый). `create` создаёт по `path` и возвращает `409` (`memory_path_conflict_error`, с `conflicting_memory_id`), если путь занят; `update` меняет по ID `mem_...` (переименование и/или содержимое). Только `update` принимает `precondition` (`{"type": "content_sha256", "content_sha256": ...}`): при несовпадении возвращает `409` (`memory_precondition_failed_error`). Эндпоинты списка принимают `view: "basic"|"full"` (управляет, заполнен ли `content`; `retrieve` по умолчанию `full`).

| Method   | Path                                                              | Operation      | Description                              |
| -------- | ----------------------------------------------------------------- | -------------- | ---------------------------------------- |
| `GET`    | `/v1/memory_stores/{memory_store_id}/memories`                    | ListMemories   | Возвращает `Memory \| MemoryPrefix`; фильтр по `path_prefix`, `depth` |
| `POST`   | `/v1/memory_stores/{memory_store_id}/memories`                    | CreateMemory   | Создать по `path` (SDK: `memories.create`); `409 memory_path_conflict_error`, если занят |
| `GET`    | `/v1/memory_stores/{memory_store_id}/memories/{memory_id}`        | GetMemory      | Прочитать одну memory (по умолчанию `view="full"`) |
| `POST`   | `/v1/memory_stores/{memory_store_id}/memories/{memory_id}`        | UpdateMemory   | Сменить `content`, `path` или оба по ID; необязательный `precondition` |
| `DELETE` | `/v1/memory_stores/{memory_store_id}/memories/{memory_id}`        | DeleteMemory   | Удалить (необязательный `expected_content_sha256`) |

## Memory Versions

Неизменяемые снимки на мутацию (`memver_...`): поверхность аудита и отката. `operation` в `created` / `modified` / `deleted`.

| Method   | Path                                                                          | Operation             | Description                              |
| -------- | ----------------------------------------------------------------------------- | --------------------- | ---------------------------------------- |
| `GET`    | `/v1/memory_stores/{memory_store_id}/memory_versions`                         | ListMemoryVersions    | Сначала новые; фильтр по `memory_id`, `operation`, `session_id`, `api_key_id`, `created_at_{gte,lte}` |
| `GET`    | `/v1/memory_stores/{memory_store_id}/memory_versions/{version_id}`            | GetMemoryVersion      | Поля списка + полный `content`             |
| `POST`   | `/v1/memory_stores/{memory_store_id}/memory_versions/{version_id}/redact`     | RedactMemoryVersion   | Очистить `content`/`content_sha256`/`content_size_bytes`/`path`; сохранить актёра + метки времени |

## Files

| Method   | Path                                             | Operation        | Description                              |
| -------- | ------------------------------------------------ | ---------------- | ---------------------------------------- |
| `POST`   | `/v1/files`                            | UploadFile       | Загрузить файл                            |
| `GET`    | `/v1/files`                            | ListFiles        | Список файлов                               |
| `GET`    | `/v1/files/{file_id}`                  | GetFile          | Получить метаданные файла (метод SDK: `retrieve_metadata`) |
| `GET`    | `/v1/files/{file_id}/content`          | DownloadFile     | Скачать содержимое файла                    |
| `DELETE` | `/v1/files/{file_id}`                  | DeleteFile       | Удалить файл                            |

## Skills

| Method   | Path                                                            | Operation          | Description                  |
| -------- | --------------------------------------------------------------- | ------------------ | ---------------------------- |
| `POST`   | `/v1/skills`                                          | CreateSkill        | Создать skill               |
| `GET`    | `/v1/skills`                                          | ListSkills         | Список skills                  |
| `GET`    | `/v1/skills/{skill_id}`                               | GetSkill           | Получить детали skill            |
| `DELETE` | `/v1/skills/{skill_id}`                               | DeleteSkill        | Удалить skill               |
| `POST`   | `/v1/skills/{skill_id}/versions`                      | CreateVersion      | Создать версию skill         |
| `GET`    | `/v1/skills/{skill_id}/versions`                      | ListVersions       | Список версий skill          |
| `GET`    | `/v1/skills/{skill_id}/versions/{version}`            | GetVersion         | Получить версию skill            |
| `DELETE` | `/v1/skills/{skill_id}/versions/{version}`            | DeleteVersion      | Удалить версию skill         |

---

## Краткий справочник схемы запроса/ответа

### CreateAgent Request Body

**Всегда начинайте здесь.** `model`, `system`, `tools`, `mcp_servers`, `skills` это поля верхнего уровня на этом объекте.

```json
{
  "name": "string (required, 1-256 chars)",
  "model": "claude-opus-5-6 (required - bare string, or {id, speed?, effort?, inference_geo?} object)",
  "description": "string (optional, up to 2048 chars)",
  "system": "string (optional, up to 100,000 chars)",
  "tools": [
    {
      "type": "agent_toolset_20260401",
      "default_config": { "permission_policy": { "type": "auto" } },
      "configs": [
        { "name": "web_fetch", "enabled": false },
        { "name": "web_search", "enabled": false }
      ]
    }
  ],
  "skills": [
    { "type": "anthropic", "skill_id": "xlsx" },
    { "type": "custom", "skill_id": "skill_abc123", "version": "1" }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "name": "github",
      "url": "https://api.githubcopilot.com/mcp/"
    }
  ],
  "multiagent": {
    "type": "multiagent_20261001",
    "subagents": {
      "type": "enabled",
      "predefined_agents": [
        "agent_abc123",
        { "type": "agent", "id": "agent_def456", "version": 4 },
        { "type": "self" }
      ]
    },
    "workflows": { "type": "enabled" }
  },
  "metadata": {
    "key": "value (max 16 pairs, keys <=64 chars, values <=512 chars)"
  }
}
```

> Лимиты: `tools` max 256, `skills` max 500, `mcp_servers` max 20 (уникальные имена). `multiagent` это `{type:"multiagent_20261001", workflows?, subagents?, advisor?}`: см. `shared/managed-agents-multiagent.md` (существующий агент может иметь более старый тип `coordinator`: § Declare the roster on the coordinator -> Moving off the `coordinator` type). Каждый член это `{type:"enabled"}` или `{type:"disabled"}`; включённые `workflows` и `subagents` каждый принимают необязательные `predefined_agents` (до 20 записей: строковый ID | `{type:"agent",id,version?}` | `{type:"self"}`) и `inline_agents` (`{type:"enabled"}` или `{type:"disabled"}`, по умолчанию enabled; disabled с пустым списком это 400), включённый `advisor` требует `model`; `workflows` и `subagents` по умолчанию enabled, `advisor` по умолчанию disabled (§ Dynamic workflows).

### CreateSession Request Body

```json
{
  "agent": "agent_abc123 (required - string shorthand for latest version, or {type: \"agent\", id, version} object)",
  "environment_id": "env_abc123 (required)",
  "async_tools": { "type": "enabled" },
  "title": "string (optional)",
  "resources": [
    {
      "type": "github_repository",
      "url": "https://github.com/owner/repo (required)",
      "authorization_token": "ghp_... (required)",
      "mount_path": "/workspace/repo (optional - defaults to /workspace/<repo-name>)",
      "checkout": { "type": "branch", "name": "main" }
    }
  ],
  "initial_events": [
    { "type": "user.message", "content": [{ "type": "text", "text": "Review the auth module." }] }
  ],
  "vault_ids": ["vlt_abc123 (optional - vault credentials: MCP auth + environment variables)"],
  "budget": {
    "type": "limit",
    "max_list_cost": { "amount": "2500", "currency": "USD" }
  },
  "metadata": {
    "key": "value"
  }
}
```

> Поле `agent` принимает строковый ID, `{type: "agent", id, version}` или `{type: "agent_with_overrides", id, version?, ...}` для override, локальных сессии, полей `model`/`system`/`tools`/`mcp_servers`/`skills`. Вне формы overrides те поля живут на агенте, не здесь. `effort` внутри `model` override применяется (собственный `effort` агента не переносится, и `model` override без `effort` работает на default-уровне effort той модели). `inference_geo` внутри `model` override **применяется** (его опущение снимает закрепление агента для этой сессии).
>
> **`budget`** (необязательный, только при create) это жёсткий долларовый потолок на list-priced spend сессии; `amount` это целочисленная строка в младших единицах (центы: `"2500"` = $25.00), только `USD`. Его можно сменить или снять позже через update сессии, никогда не добавить. См. `shared/managed-agents-core.md` -> Session budgets.
>
> **`initial_events`** (необязательный, max 50) шлёт события при создании и стартует цикл агента в том же вызове. Принимаются только `user.message` и `user.define_outcome`: нет `system.message` и ни одного из видов результата инструмента. Валидация всё или ничего. См. `shared/managed-agents-core.md` -> Seeding a session with `initial_events`.
>
> **`checkout`** принимает `{type: "branch", name: "..."}` или `{type: "commit", sha: "..."}`. Опустите для ветки по умолчанию репозитория.

### CreateEnvironment Request Body

```json
{
  "name": "string (required)",
  "description": "string (optional)",
  "config": {
    "type": "cloud | self_hosted",
    "networking": {
      "type": "unrestricted | limited (union - see SDK types)"
    },
    "packages": { }
  },
  "metadata": { "key": "value" }
}
```

### CreateDeployment Request Body

```json
{
  "name": "Weekly compliance scan",
  "agent": "agent_abc123 (required - same shapes as CreateSession)",
  "environment_id": "env_abc123 (required)",
  "async_tools": { "type": "enabled" },
  "initial_events": [
    { "type": "user.message", "content": [{ "type": "text", "text": "Run the weekly compliance scan." }] }
  ],
  "schedule": {
    "type": "cron",
    "expression": "0 20 * * 5",
    "timezone": "America/New_York"
  }
}
```

> Необязательная конфигурация сессии (`resources`, `vault_ids` и т.д.) поддерживается так же, как на CreateSession, включая `budget`: копируется на каждую сработавшую сессию; в отличие от сессии, его можно добавить там, где его нет, и снова добавить после очистки (см. `shared/managed-agents-scheduled-deployments.md` § Deployment budgets). Ответ включает `status`, `paused_reason` и `schedule.upcoming_runs_at` (следующие времена срабатывания). См. `shared/managed-agents-scheduled-deployments.md`.

### SendEvents Request Body

```json
{
  "events": [
    {
      "type": "user.message",
      "content": [
        {
          "type": "text",
          "text": "Hello"
        }
      ]
    }
  ]
}
```

> События `system.message` (добавить системный контекст для этого хода и более поздних) используют тот же конверт с `type: "system.message"`: поддерживаются на Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 4.8 и позже, Claude Sonnet 5.5 и позже и Claude Haiku 5.5 (не Claude Sonnet 5), проверяются только против *основной* модели агента; см. `shared/managed-agents-events.md` § Adding system context mid-session.

### Define Outcome Event

```json
{
  "type": "user.define_outcome",
  "description": "Build a DCF model for Costco in .xlsx",
  "rubric": { "type": "file", "file_id": "file_01..." },
  "max_iterations": 5
}
```

> `rubric` обязателен: `{type: "text", content}` или `{type: "file", file_id}`. `max_iterations` по умолчанию 3, max 20. Эхом возвращается с `outcome_id` + `processed_at`. См. `shared/managed-agents-outcomes.md`.

### Tool Result Event

```json
{
  "type": "user.custom_tool_result",
  "custom_tool_use_id": "sevt_abc123",
  "content": [{ "type": "text", "text": "Result data" }],
  "is_error": false
}
```

---

## Обработка ошибок

Эндпоинты Managed Agents используют стандартный формат ошибок Anthropic API. Ошибки возвращаются с HTTP-кодом статуса и JSON-телом, содержащим `type`, `error` и `request_id`:

```json
{
  "type": "error",
  "error": {
    "type": "invalid_request_error",
    "message": "Description of what went wrong"
  },
  "request_id": "req_011CRv1W3XQ8XpFikNYG7RnE"
}
```

Включайте `request_id`, сообщая о проблемах Anthropic: он позволяет Anthropic проследить запрос от начала до конца. Внутренний `error.type` это один из следующих:

| Status | Error type | Description |
|---|---|---|
| 400 | `invalid_request_error` | Запрос был malformed или не хватало обязательных параметров |
| 401 | `authentication_error` | Неверный или отсутствующий API-ключ |
| 403 | `permission_error` | У API-ключа нет права на эту операцию |
| 404 | `not_found_error` | Запрошенный ресурс не существует |
| 409 | `conflict_error` | Запрос конфликтует с текущим состоянием ресурса (например, обновление агента с устаревшим `version`) |
| 413 | `request_too_large` | Тело запроса превышает максимально допустимый размер |
| 429 | `rate_limit_error` | Слишком много запросов: проверьте заголовки rate limit на тайминг retry |
| 500 | `api_error` | Произошла внутренняя ошибка сервера |
| 529 | `overloaded_error` | Сервис временно перегружен: повторите с backoff |

Детектируйте конфликт по HTTP-статусу 409, никогда по `message`, чей текст может измениться.

---

## Пагинация

Большинство эндпоинтов списка Managed Agents используют схему курсора `page` / `next_page`:

| Field | Where | Notes |
|---|---|---|
| `limit` | query | Максимум элементов на страницу |
| `page` | query | Непрозрачный курсор из предыдущего ответа: передайте сюда значение `next_page` или `prev_page` |
| `order` | query | `asc` / `desc` на эндпоинтах, которые поддерживают сортировку. Курсор кодирует `order` запроса, который его произвёл: повторное использование с другим `order` возвращает 400. Другие params (фильтры, `limit`) могут меняться между пагинированными запросами. |
| `next_page` | response | Курсор для следующей страницы; `null`, когда больше нет результатов |
| `prev_page` | response | Курсор для предыдущей страницы на эндпоинтах, которые поддерживают обратную пагинацию: сейчас **только `GET /v1/sessions`**. `null` на первой странице. На эндпоинтах, которые её не поддерживают, поле **отсутствует** (не `null`). |

Каждый SDK предоставляет auto-paginating iterator, который следует `next_page`. В Python и TypeScript итерируйте результат списка напрямую; другие SDK предоставляют iterator через отдельный метод (итерация по простому результату списка возвращает одну страницу). Auto-pagination SDK **только вперёд**: чтобы вернуться на страницу назад, прочитайте `prev_page` из ответа и сами передайте его как параметр `page`.

> Предупреждение: некоторые эндпоинты используют **другую** схему курсора: Message Batches, Models и несколько эндпоинтов Admin API принимают `after_id`/`before_id` и возвращают `has_more`/`first_id`/`last_id` вместо `page`/`next_page`. Некоторые эндпоинты схемы `page` также возвращают булево `has_more` рядом с `next_page`. Проверьте справочную страницу эндпоинта на его точные поля пагинации.

---

## Rate Limits

Эндпоинты Managed Agents имеют лимиты запросов в минуту (RPM) на организацию, отдельно от ваших [лимитов токенов Messages API](https://platform.claude.com/docs/en/api/rate-limits). Инференс модели внутри сессии всё ещё берёт из стандартных лимитов ITPM/OTPM вашей организации.

| Endpoint group | Scope | RPM | Max concurrent |
|---|---|---|---|
| Create operations (Agents, Sessions, Vaults) | organization | 300 | - |
| All other operations (Agents, Sessions, Vaults) | organization | 600 | - |
| All operations (Environments) | organization | 60 | 5 |

Эндпоинты Files и Skills используют стандартные [rate limits](https://platform.claude.com/docs/en/api/rate-limits) по tier.

Когда лимит превышен, API возвращает `429` с `rate_limit_error` (см. [Обработку ошибок](#error-handling) для конверта ответа) и заголовок `retry-after`, указывающий, сколько секунд ждать до retry. SDK Anthropic читает этот заголовок и повторяет автоматически.
