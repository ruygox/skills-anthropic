# Managed Agents: memory stores

> **Public beta.** Memory stores поставляются под beta-заголовком `agent-memory-2026-07-22`; SDK ставит его автоматически на все вызовы `client.beta.memory_stores.*`. Не добавляйте `managed-agents-2026-04-01` к этим вызовам: отправка обоих заголовков на запрос memory store возвращает 400. Присоединение store к сессии это вызов сессии и всё ещё использует `managed-agents-2026-04-01`. Если `client.beta.memory_stores` отсутствует, обновитесь до последнего релиза SDK.

По умолчанию сессия не видит, что агент узнал в более ранних сессиях. **Memory store** это коллекция небольших текстовых документов в области workspace, которая сохраняется между сессиями. Когда store присоединяют к сессии (через `resources[]`), он монтируется в контейнер как каталог файловой системы; агент читает и пишет его обычными файловыми инструментами, а заметка в system-промпте говорит ему, что монтирование есть.

Каждая мутация памяти производит неизменяемую **версию памяти** (`memver_...`), давая аудиторский след и откат/редакцию на момент времени.

> Предупреждение: **Никогда не храните учётные данные, API keys или токены в memory stores.** Память сохраняется между сессиями и возвращается дословно в будущие контексты: ключ, записанный один раз, проигрывается в каждую более позднюю сессию, которая монтирует store. Используйте вместо этого учётные данные vault `environment_variable` (`shared/managed-agents-tools.md` -> Vaults). Если секрет уже записан, удалите память и отредактируйте затронутые версии (см. "Редактировать версию" ниже).

## Модель объектов

| Объект | Префикс ID | Область | Заметки |
| --- | --- | --- | --- |
| Memory store | `memstore_...` | Workspace | Присоединяйте к сессиям через `resources[]` |
| Memory | `mem_...` | Store | Один текстовый файл, адресуемый по `path` (<= 100KB каждый: предпочитайте много небольших файлов) |
| Memory version | `memver_...` | Memory | Неизменяемый снимок на каждую мутацию; `operation` в `created` / `modified` / `deleted` |

## Создать store

`description` передаётся агенту, чтобы он знал, что содержит store: пишите его для модели, не для людей.

```python
store = client.beta.memory_stores.create(
    name="User Preferences",
    description="Per-user preferences and project context.",
)
print(store.id)  # memstore_01Hx...
```

Другие SDK: TypeScript `client.beta.memoryStores.create({...})`; Go `client.Beta.MemoryStores.New(ctx, ...)`. Полная таблица по языкам: `shared/managed-agents-api-reference.md` -> SDK Method Reference.

Stores поддерживают `retrieve` / `update` / `list` (с фильтрами `include_archived`, `created_at_{gte,lte}`) / `delete` / **`archive`**. Архивный store нельзя присоединить к новым сессиям, его память нельзя создать или обновить, и сам store нельзя обновить; unarchive нет. Через API всё ещё можно читать и удалять его память, редактировать прошлые версии и удалить store. Существующие присоединения сессий продолжаются, но store отвергает новые записи памяти.

### Засеять содержимым (опционально)

Предзагрузите справочный материал до того, как начнётся любая сессия. `memories.create` создаёт память по данному `path`; если память там уже существует, вызов возвращает `409` (`memory_path_conflict_error`, с `conflicting_memory_id`). ID store это первый позиционный аргумент.

```python
client.beta.memory_stores.memories.create(
    store.id,
    path="/formatting_standards.md",
    content="All reports use GAAP formatting. Dates are ISO-8601...",
)
```

## Присоединить к сессии

Memory stores идут в массив `resources[]` сессии рядом с ресурсами `file` и `github_repository` (см. `shared/managed-agents-environments.md` -> Resources). Memory stores присоединяются **только во время создания сессии**: `sessions.resources.add()` не принимает `memory_store`. Сессии на окружениях **self-hosted** присоединяют их тем же способом (и `memory_store` это *единственный* тип ресурса, который те окружения принимают): см. заметку про self-hosted ниже.

```python
session = client.beta.sessions.create(
    agent=agent.id,
    environment_id=environment.id,
    resources=[
        {
            "type": "memory_store",
            "memory_store_id": store.id,
            "access": "read_write",  # or "read_only"; default is "read_write"
            "instructions": "User preferences and project context. Check before starting any task.",
        }
    ],
)
```

| Поле | Обязательно | Заметки |
| --- | --- | --- |
| `type` | Да | `"memory_store"` |
| `memory_store_id` | Да | `memstore_...` |
| `access` | - | `"read_write"` (по умолчанию) или `"read_only"`: на облачном монтировании применяется на уровне файловой системы; на self-hosted sandbox применяется инструментами `write`/`edit` воркера и путём загрузки (см. ниже) |
| `instructions` | - | Указания для этой сессии по этому store, в дополнение к `name`/`description` store. <= 4,096 символов. |

**Максимум 8 memory stores на сессию.** Присоединяйте несколько, когда разные срезы памяти имеют разных владельцев или жизненные циклы: например один read-only store общего справочника плюс один read-write store на пользователя, или один store на конечного пользователя/команду/проект, разделяющий одну конфигурацию агента.

### Как это видит агент (монтирование FUSE)

Каждый присоединённый store монтируется в контейнере сессии по пути `/mnt/memory/<store-name>/`. Агент взаимодействует с ним стандартными файловыми инструментами (`bash`, `read`, `write`, `edit`, `glob`, `grep`): выделенных memory-инструментов нет. На облачных sandbox `access: "read_only"` делает монтирование read-only на уровне файловой системы (на self-hosted sandbox это применяют инструменты `write`/`edit` воркера и путь загрузки: см. ниже); `"read_write"` позволяет агенту создавать, править и удалять файлы под ним. Короткое описание каждого монтирования (имя, путь, `instructions`, доступ) автоматически внедряется в system-промпт, чтобы агент знал, что store существует, без необходимости вам это упоминать.

Записи, которые агент делает под монтированием, сохраняются обратно в store и производят версии памяти так же, как вызовы `memories.update` на стороне хоста.

**Self-hosted sandbox: синхронизированная локальная копия, не живое монтирование.** На окружении `self_hosted` SDK-воркер (`EnvironmentWorker`: Python, TypeScript, Go; воркер CLI `ant` stores не монтирует) скачивает каждый присоединённый store в тот же путь `/mnt/memory/<store-name>/` и сверяет его со store по интервалу, поэтому записи видны другим сессиям только после sync, конфликты решаются в пользу store, а `read_only` применяют инструменты воркера, а не файловая система (`bash` всё ещё может изменить локальную копию). Всё остальное (интервал sync, `secret` на сессию, подготовка хоста, troubleshooting) живёт в `shared/managed-agents-self-hosted-sandboxes.md` § Memory stores. Недоступно на self-hosted окружениях Claude Platform on AWS или Claude Models on Google Cloud (Anthropic managed).

## Управляйте памятью напрямую (на стороне хоста)

Используйте это для процессов ревью, исправления плохой памяти или засевания stores вне полосы.

### List

Возвращает записи `Memory | MemoryPrefix`: `MemoryPrefix` (`type: "memory_prefix"`, просто `path`) это узел вроде каталога при иерархическом листинге. Используйте `path_prefix`, чтобы ограничить область (включайте завершающий слэш: `"/notes/"` совпадает с `/notes/a.md`, но не с `/notes_backup/old.md`) и `depth`, чтобы ограничить обход дерева. Передайте `view="full"`, чтобы включить `content` в каждый элемент; default `"basic"` возвращает только метаданные.

```python
for m in client.beta.memory_stores.memories.list(store.id, path_prefix="/"):
    if m.type == "memory":
        print(f"{m.path}  ({m.content_size_bytes} bytes, sha={m.content_sha256[:8]})")
    else:  # "memory_prefix"
        print(f"{m.path}/")
```

### Read

```python
mem = client.beta.memory_stores.memories.retrieve(memory_id, memory_store_id=store.id)
print(mem.content)
```

`retrieve` по умолчанию `view="full"` (содержимое включено); `view` важен в основном на list endpoints.

### Create vs. update

| Операция | Адресуется по | Семантика |
| --- | --- | --- |
| `memories.create(store_id, path=..., content=...)` | **Path** | Создать по `path`. `409` (`memory_path_conflict_error`, включает `conflicting_memory_id`), если путь уже занят. |
| `memories.update(mem_id, memory_store_id=..., path=..., content=...)` | **ID `mem_...`** | Мутировать существующую память. Сменить `content`, `path` (переименовать) или оба. Переименование на занятый путь возвращает тот же `409 memory_path_conflict_error`. |

```python
mem = client.beta.memory_stores.memories.create(
    store.id,
    path="/preferences/formatting.md",
    content="Always use tabs, not spaces.",
)

client.beta.memory_stores.memories.update(
    mem.id,
    memory_store_id=store.id,
    path="/archive/2026_q1_formatting.md",  # rename
)
```

### Оптимистичная конкуренция (precondition на `update`)

`memories.update` принимает `precondition`, чтобы вы могли читать -> менять -> писать обратно, не затирая параллельного писателя. Единственный поддерживаемый тип это `content_sha256`. При несовпадении API возвращает `409` (`memory_precondition_failed_error`): перечитайте и повторите против свежего состояния.

```python
client.beta.memory_stores.memories.update(
    mem.id,
    memory_store_id=store.id,
    content="CORRECTED: Always use 2-space indentation.",
    precondition={"type": "content_sha256", "content_sha256": mem.content_sha256},
)
```

### Delete

```python
client.beta.memory_stores.memories.delete(mem.id, memory_store_id=store.id)
```

Передайте `expected_content_sha256` для условного удаления.

## Аудит и откат: версии памяти

Каждая мутация создаёт неизменяемый снимок `memver_...`. Версии накапливаются на всё время жизни родительской памяти; `memories.retrieve` всегда возвращает текущую голову, endpoints версий дают историю.

| Операция, которая это вызывает | Поле `operation` на версии |
| --- | --- |
| `memories.create` по новому пути | `"created"` |
| `memories.update`, меняющий `content`, `path` или оба (или запись агента в монтирование) | `"modified"` |
| `memories.delete` | `"deleted"` |

Каждая версия также записывает `created_by`: объект актёра с `type` в `session_actor` / `api_actor` / `user_actor`, и после редакции `redacted_at` + `redacted_by`.

### List versions

Сначала новейшие, с пагинацией. Фильтруйте по `memory_id`, `operation`, `session_id`, `api_key_id` или `created_at_gte` / `created_at_lte`. Передайте `view="full"`, чтобы включить `content`; по умолчанию только метаданные.

```python
for v in client.beta.memory_stores.memory_versions.list(store.id, memory_id=mem.id):
    print(f"{v.id}: {v.operation}")
```

### Retrieve a version

```python
version = client.beta.memory_stores.memory_versions.retrieve(
    version_id, memory_store_id=store.id
)
print(version.content)
```

### Редактировать версию

Стирает содержимое из исторической версии, сохраняя аудиторский след (актёр + метки времени). Очищает `content`, `content_sha256`, `content_size_bytes` и `path`; всё остальное остаётся. Используйте для утёкших секретов, PII или запросов на удаление пользователя.

```python
client.beta.memory_stores.memory_versions.redact(version_id, memory_store_id=store.id)
```

## Справочник endpoints

См. `shared/managed-agents-api-reference.md` -> Memory Stores / Memories / Memory Versions для полных таблиц HTTP-методов/путей. Базовый путь сырого HTTP:

```
POST   /v1/memory_stores
POST   /v1/memory_stores/{memory_store_id}/archive
GET    /v1/memory_stores/{memory_store_id}/memories
POST   /v1/memory_stores/{memory_store_id}/memories/{memory_id}
GET    /v1/memory_stores/{memory_store_id}/memory_versions
POST   /v1/memory_stores/{memory_store_id}/memory_versions/{version_id}/redact
```

Примеры cURL и CLI (`ant beta:memory-stores ...`): получите URL Memory в `shared/live-sources.md` -> Managed Agents.
