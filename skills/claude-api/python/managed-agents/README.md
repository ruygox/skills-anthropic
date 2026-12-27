# Managed Agents - Python

> **Биндинги, которых нет здесь:** этот README покрывает самые частые потоки managed-agents для Python. Если нужен класс, метод, пространство имён, поле или поведение, которого здесь нет, загрузите репозиторий Python SDK **или нужную страницу документации** из `shared/live-sources.md`, а не угадывайте. Не экстраполируйте из форм cURL или SDK другого языка.

> **Агенты постоянные: создайте один раз, ссылайтесь по ID.** Сохраните ID агента, который вернул `agents.create`, и передавайте его в каждый последующий `sessions.create`; не вызывайте `agents.create` на пути запроса. **Рекомендуется:** определяйте агентов и окружения как файлы под контролем версий, синхронизируемые через `ant apply`: см. `shared/anthropic-cli.md` (URL живой документации в `shared/live-sources.md`). CLI владеет control plane (create/update); ваш код владеет data plane (сессии с сохранённым ID). Примеры ниже показывают создание в коде на случай, когда нужно программно провижинить; в продакшене вызов create принадлежит setup, а не пути запроса.

## Установка

```bash
pip install anthropic
```

## Инициализация клиента

```python
import anthropic

# Default - resolves credentials from the environment:
# ANTHROPIC_API_KEY, or ANTHROPIC_AUTH_TOKEN, or an `ant auth login` profile.
# Prefer this for local dev; don't hardcode a key.
client = anthropic.Anthropic()

# Explicit API key (only when you must inject a specific key)
client = anthropic.Anthropic(api_key="your-api-key")
```

---

## Создать Environment

```python
environment = client.beta.environments.create(
    name="my-dev-env",
    config={
        "type": "cloud",
        "networking": {"type": "limited", "allow_package_managers": True, "allow_mcp_servers": True},
    },
)
print(environment.id)  # env_...
```

---

## Создать Agent (обязательный первый шаг)

> Предупреждение: **сессии нужен уже существующий агент.** `model`/`system`/`tools` задаются на объекте агента; сессия может переопределить их только для этой сессии формой `agent_with_overrides` у `agent` (`shared/managed-agents-core.md` § Override agent configuration for a session). Всегда начинайте с `agents.create()`: сессия принимает `agent=agent.id` или `agent={"type": "agent", "id": agent.id, "version": agent.version}`.

### Минимальный

Примеры на этой странице выключают оба web-инструмента. Задайте `enabled` в true на `web_fetch` / `web_search` только когда задача в том виде, как описана, нуждается в вебе (универсальная или открытая задача остаётся выключенной; скажите пользователю, как включить): см. `shared/managed-agents-tools.md` § Agent Toolset. Они также задают политику разрешений `auto`, при которой вызов может приостановиться для вашего одобрения: на это отвечает цикл событий в разделе Stream Events. Когда никто не смотрит за запуском, отвечайте `deny`; никогда не отвечайте `allow` на каждый приостановленный вызов.

```python
# 1. Create the agent (reusable, versioned)
agent = client.beta.agents.create(
    name="Coding Assistant",
    model="claude-opus-5-6",
    tools=[
        {
            "type": "agent_toolset_20260401",
            "default_config": {"enabled": True, "permission_policy": {"type": "auto"}},
            "configs": [
                {"name": "web_fetch", "enabled": False},
                {"name": "web_search", "enabled": False},
            ],
        },
    ],
)

# 2. Start a session
session = client.beta.sessions.create(
    agent={"type": "agent", "id": agent.id, "version": agent.version},
    environment_id=environment.id,
    async_tools={"type": "enabled"},
)
print(session.id, session.status)
print(f"Trace: https://platform.claude.com/workspaces/default/agents/sessions/{session.id}")  # swap 'default' for your workspace ID if the API key is not in the Default workspace
```

### С system prompt и пользовательскими инструментами

```python
import os

agent = client.beta.agents.create(
    name="Code Reviewer",
    model="claude-opus-5-6",
    system="You are a senior code reviewer.",
    tools=[
        {
            "type": "agent_toolset_20260401",
            "default_config": {"permission_policy": {"type": "auto"}},
            "configs": [
                {"name": "web_fetch", "enabled": False},
                {"name": "web_search", "enabled": False},
            ],
        },
        {
            "type": "custom",
            "name": "run_tests",
            "description": "Run the test suite",
            "input_schema": {
                "type": "object",
                "properties": {
                    "test_path": {"type": "string", "description": "Path to test file"}
                },
                "required": ["test_path"],
            },
            "permission_policy": {"type": "auto"},
        },
    ],
)

session = client.beta.sessions.create(
    agent={"type": "agent", "id": agent.id, "version": agent.version},
    environment_id=environment.id,
    async_tools={"type": "enabled"},
    title="Code review session",
    resources=[
        {
            "type": "github_repository",
            "url": "https://github.com/owner/repo",
            "mount_path": "/workspace/repo",
            "authorization_token": os.environ["GITHUB_TOKEN"],
            "checkout": {"type": "branch", "name": "main"},
        }
    ],
)
```

---

## Отправить User Message

```python
client.beta.sessions.events.send(
    session_id=session.id,
    events=[
        {
            "type": "user.message",
            "content": [{"type": "text", "text": "Review the auth module"}],
        }
    ],
)
```

> Совет: **Stream-first:** открывайте поток *до* отправки сообщения. Поток доставляет только события, которые происходят после его открытия. См. [Steering Patterns](../../shared/managed-agents-events.md#steering-patterns).

---

## Задать Outcome (кикофф по умолчанию для одного результата)

Когда задача сессии это один проверяемый результат (артефакт, отчёт, PR), начинайте с `user.define_outcome`, а не `user.message`: harness оценивает каждую итерацию по вашей рубрике, и агент правит, пока не пройдёт. Отправляйте одно или другое, никогда оба. Справочник событий и рекомендации по написанию рубрик: см. [Outcomes](../../shared/managed-agents-outcomes.md). Задача ниже читает живые цены, поэтому её агенту нужны `web_search` и `web_fetch` с `enabled: true`. При созданной выше сети `limited` эти инструменты достигают только хостов в `allowed_hosts`, а если список пуст, они не возвращают ни страницу, ни результат поиска: перечислите там сайты, которые читает задача (перечисленный хост также открыт для песочницы). Когда сайты нельзя перечислить заранее, другой режим это `unrestricted`, который даёт всей песочнице полный исходящий доступ, а не только web-инструментам: предложите его пользователю с этим предупреждением, не выбирайте за него, и если он возьмёт, держите секреты и чувствительные файлы вне песочницы (см. [Environments](../../shared/managed-agents-environments.md)).

```python
STARTER_RUBRIC = """# Report rubric - starter, tune the criteria
- Output is a single `report.md` in /mnt/session/outputs/
- Every claim cites a source URL
- Includes a summary table with one row per competitor
- Prices are current as of the run date and each row says where it was read from
- No placeholder text, TODOs, or empty sections remain
"""

client.beta.sessions.events.send(
    session_id=session.id,
    events=[
        {
            "type": "user.define_outcome",
            "description": "Write a competitor-pricing report as report.md",
            "rubric": {"type": "text", "content": STARTER_RUBRIC},
            "max_iterations": 5,  # optional; default 3, max 20
        }
    ],
)
```

---

## Stream Events (SSE)

Поток может упасть или закончиться без ошибки до конца хода, поэтому переподключайтесь, пока не прочитаете статус, который заканчивает ход (`shared/managed-agents-client-patterns.md` Pattern 1).

```python
import json

# Stream-first: open stream, then send while stream is live
with client.beta.sessions.events.stream(
    session_id=session.id,
) as stream:
    client.beta.sessions.events.send(
        session_id=session.id,
        events=[{"type": "user.message", "content": [{"type": "text", "text": "..."}]}],
    )
    for event in stream:
        ...  # process events

# Standalone stream iteration:
with client.beta.sessions.events.stream(
    session_id=session.id,
) as stream:
    for event in stream:
        if event.type == "agent.message":
            for block in event.content:
                if block.type == "text":
                    print(block.text, end="", flush=True)
        elif event.type == "agent.custom_tool_use":
            # Custom tool invocation
            print(f"\nCustom tool call: {event.name}")
            print(f"Input: {json.dumps(event.input)}")
            # evaluated_permission decides whether you run it (full loop below)
        elif (event.type == "agent.tool_use" or event.type == "agent.mcp_tool_use") and event.evaluated_permission == "ask":
            # Paused for your decision (always_ask, or auto with no determination)
            client.beta.sessions.events.send(
                session_id=session.id,
                events=[{
                    "type": "user.tool_confirmation",
                    "tool_use_id": event.id,
                    # you write approve(): ask a person or apply your own rule; deny when unattended
                    "result": "allow" if approve(event) else "deny",
                }],
            )
        elif event.type == "session.status_idle":
            print("\n--- Agent idle ---")
            if event.stop_reason.type != "requires_action":  # requires_action: waiting on you, keep streaming
                break
        elif event.type == "session.status_terminated":
            print("\n--- Session terminated ---")
            break
```

---

## Запуск пользовательских инструментов через Session Tool Runner

SDK сам запускает разрешённые вызовы пользовательских инструментов, отправляет их результаты и переподключается. Он не отправляет подтверждения и не показывает сообщения агента, поэтому запускайте его рядом со своим циклом событий. Здесь это `follow_session`, который вы пишете по Stream Events выше с async-клиентом. Он отправляет `user.message` и должен переподключаться, пока ход не закончится (`shared/managed-agents-client-patterns.md` Pattern 1), потому что runner останавливается, когда он возвращается. **Расширьте его ветку `ask` на `agent.custom_tool_use`**, а запуск инструмента оставьте runner. Не блокируйтесь в `approve()` или async-инструменте: используйте `asyncio.to_thread`.

Используйте последний SDK: более старый runner может запустить отклонённый вызов. Ограничения и когда писать цикл самим: см. `shared/managed-agents-tools.md` -> Custom Tools.

```python
import asyncio  # TaskGroup needs Python 3.11+

from anthropic import AsyncAnthropic, beta_async_tool

@beta_async_tool
async def run_tests(test_path: str) -> str:  # named as on the agent
    return "All 42 tests passed."

async def main() -> None:
    client = AsyncAnthropic()
    runner = client.beta.sessions.events.tool_runner(session.id, tools=[run_tests], max_idle=None)
    async with asyncio.TaskGroup() as group:
        running = group.create_task(runner.until_done())
        await follow_session(client)
        running.cancel()

asyncio.run(main())
```

---

## Передать результат пользовательского инструмента

```python
client.beta.sessions.events.send(
    session_id=session.id,
    events=[
        {
            "type": "user.custom_tool_result",
            "custom_tool_use_id": "sevt_abc123",
            "content": [{"type": "text", "text": "All 42 tests passed."}],
        }
    ],
)
```

---

## Опрашивать Events

```python
events = client.beta.sessions.events.list(
    session_id=session.id,
)
for event in events.data:
    print(f"{event.type}: {event.id}")
```

> Предупреждение: **Предпочитайте SDK сырым `requests`/`httpx`.** Если вы пишете цикл опроса сами, не считайте, что `timeout=(5, 60)` или `httpx.Timeout(120)` ограничивают общую длительность вызова: оба это таймауты чтения **на чанк** (сбрасываются на каждом байте), поэтому капающий ответ может блокировать бесконечно. Для жёсткого календарного дедлайна отслеживайте `time.monotonic()` на уровне цикла и явно выходите, или оборачивайте `asyncio.wait_for()`. См. [Receiving Events](../../shared/managed-agents-events.md#receiving-events).

---

## Полный streaming-цикл с пользовательскими инструментами

Этот пример обрабатывает каждый вызов пользовательского инструмента по его `evaluated_permission`. Вы пишете `call_tool(name, input)` и `approved_by_user(name, input)`. Открывайте поток до отправки `user.message`.

```python
with client.beta.sessions.events.stream(session.id) as stream:
    for event in stream:
        match event.type:
            case "agent.custom_tool_use":
                match event.evaluated_permission:
                    case "allow":
                        client.beta.sessions.events.send(
                            session.id,
                            events=[
                                {
                                    "type": "user.custom_tool_result",
                                    "custom_tool_use_id": event.id,
                                    "content": [
                                        {
                                            "type": "text",
                                            "text": call_tool(event.name, event.input),
                                        }
                                    ],
                                },
                            ],
                        )
                    case "ask":
                        approved = approved_by_user(event.name, event.input)
                        client.beta.sessions.events.send(
                            session.id,
                            events=[
                                {
                                    "type": "user.tool_confirmation",
                                    "tool_use_id": event.id,
                                    "result": "allow" if approved else "deny",
                                },
                            ],
                        )
                        if approved:
                            client.beta.sessions.events.send(
                                session.id,
                                events=[
                                    {
                                        "type": "user.custom_tool_result",
                                        "custom_tool_use_id": event.id,
                                        "content": [
                                            {
                                                "type": "text",
                                                "text": call_tool(
                                                    event.name, event.input
                                                ),
                                            }
                                        ],
                                    },
                                ],
                            )
                # On deny, do nothing: the server answers the call itself.
            case "session.status_idle" if event.stop_reason.type != "requires_action":
                break
```

Этот пример не обрабатывает обрывы потоков или перезапуски и останавливается при ошибке инструмента или неудачной отправке. Если interrupt закрывает вызов до старта инструмента, например пока кто-то его одобряет, инструмент всё равно выполняется. Эталонный цикл ниже обрабатывает всё это. Для встроенных и MCP-инструментов добавьте ветку `ask` из Stream Events выше.

---

## Эталон: цикл пользовательских инструментов

Начните с этого цикла для клиента, на который опираются реальные пользователи, если вызов может требовать одобрения или длиться больше 325 секунд. Он хранит состояние каждого вызова из собственных событий сессии, поэтому может переподключиться или перезапуститься, отвечает на вызовы параллельно и повторяет неудачные отправки. Он берёт первое обработанное `user.tool_confirmation` для вызова как решение, кто бы его ни отправил, поэтому другой клиент или более ранний запуск этого процесса может одобрить, а allow закрывает ещё открытый запрос. Скрипт, который может использовать API-ключ, access token Claude API или облачные учётные данные self-hosted worker, может так одобрить собственный вызов, поэтому держите их вне его досягаемости (`shared/managed-agents-async-tools.md` -> Scripts can answer calls too). Если не можете, запишите ответ пользователя до отправки и запускайте вызов `ask` только если эта запись его разрешает. Инструмент, который работал, когда процесс умер, запускается снова, поэтому делайте инструменты безопасными к повтору.

Здесь `call_tool` и `approved_by_user` это `async`. Циклу нужен Python 3.11 или новее и `anthropic` 2.19.0 или новее, первая версия с политиками разрешений на пользовательских инструментах. Отправьте `user.message` до запуска цикла. При старте цикл читает историю и сразу заканчивается, если последний ход там уже завершён.

```python
import asyncio

from anthropic import APIError, AsyncAnthropic

sessions = AsyncAnthropic(max_retries=10).beta.sessions
seen, calls, states, tasks = set(), {}, {}, {}
done = False


async def send(event) -> None:
    while True:
        try:
            await sessions.events.send(session.id, events=[event])
            return
        except APIError as error:
            status = getattr(error, "status_code", None) or 500
            if status in (401, 403):
                raise
            if status < 500 and status not in (408, 409, 429):
                # A retry can't change this answer. For example, the session was archived.
                print(f"Send refused, so dropping it: {error}")
                return
            print(f"Send failed, retrying in 10 seconds: {error}")
            await asyncio.sleep(10)


async def confirm(call) -> None:
    approved = await approved_by_user(call.name, call.input)
    await send(
        {
            "type": "user.tool_confirmation",
            "tool_use_id": call.id,
            "result": "allow" if approved else "deny",
        }
    )


async def run(call) -> None:
    is_error = False
    try:
        text = await call_tool(call.name, call.input)
    except Exception as error:
        text, is_error = f"Tool failed: {error}", True
    await send(
        {
            "type": "user.custom_tool_result",
            "custom_tool_use_id": call.id,
            "content": [{"type": "text", "text": text or "(no output)"}],
            "is_error": is_error,
        }
    )


def track(event) -> None:
    global done
    if event.id in seen:
        return
    if event.processed_at:
        seen.add(event.id)
    elif event.type == "user.tool_confirmation":
        # This confirmation is only queued, and the server can still drop it.
        return
    match event.type:
        case "agent.custom_tool_use" | "agent.tool_use" | "agent.mcp_tool_use":
            calls[event.id] = event
        case "user.tool_confirmation":
            states.setdefault(event.tool_use_id, event.result)
        case "user.custom_tool_result":
            states[event.custom_tool_use_id] = "closed"
        case "agent.tool_result":
            states[event.tool_use_id] = "closed"
        case "agent.mcp_tool_result":
            states[event.mcp_tool_use_id] = "closed"
        case "session.thread_status_idle":
            if event.stop_reason.type != "requires_action":
                drop_thread(event.session_thread_id)
        case "session.thread_status_terminated":
            drop_thread(event.session_thread_id)
        case "session.status_idle":
            done = event.stop_reason.type != "requires_action"
            if done:
                calls.clear()
        case "session.status_running" | "user.message" | "user.define_outcome":
            done = False
        case "session.status_terminated" | "session.deleted":
            calls.clear()


# When the server closes a subagent's call, this stream can show only the thread's status.
def drop_thread(thread_id: str) -> None:
    for call in list(calls.values()):
        if call.session_thread_id == thread_id:
            del calls[call.id]


def next_step(call):
    state = states.get(call.id, call.evaluated_permission)
    if state == "ask":
        return confirm
    if call.type != "agent.custom_tool_use" or state in ("deny", "closed"):
        return None
    if state == "allow":
        return run
    raise RuntimeError(f"Not running {call.id}: its permission is {state}")


def update_tasks(group) -> None:
    steps = {(next_step(call), call.id): call for call in calls.values()}
    for key in tasks.keys() - steps.keys():
        tasks.pop(key).cancel()
    for (step, call_id), call in steps.items():
        if step and (step, call_id) not in tasks:
            tasks[step, call_id] = group.create_task(step(call))


async def main() -> None:
    global done
    async with asyncio.TaskGroup() as group:
        while True:
            try:
                # Open the stream before listing history, so no event falls between them.
                async with await sessions.events.stream(session.id) as stream:
                    if (await sessions.retrieve(session.id)).status == "terminated":
                        break
                    # Rebuild from the whole history, so nothing depends on what an earlier stream delivered.
                    seen.clear()
                    calls.clear()
                    states.clear()
                    done = False
                    async for event in sessions.events.list(session.id):
                        track(event)
                    update_tasks(group)
                    if done:
                        break
                    async for event in stream:
                        track(event)
                        update_tasks(group)
                        if done:
                            break
            except APIError as error:
                status = getattr(error, "status_code", None) or 500
                # An error event inside the stream has status 200, and reconnects.
                if 400 <= status < 500 and status not in (408, 409, 429):
                    raise
                print(f"Stream failed, reconnecting: {error}")
            await asyncio.sleep(1)
        for task in tasks.values():
            task.cancel()


asyncio.run(main())
```

---

## Загрузить файл

```python
with open("data.csv", "rb") as f:
    file = client.beta.files.upload(
        file=f,
    )

# Use in a session
session = client.beta.sessions.create(
    agent={"type": "agent", "id": agent.id, "version": agent.version},
    environment_id=environment.id,
    async_tools={"type": "enabled"},
    resources=[{"type": "file", "file_id": file.id, "mount_path": "/data.csv"}],
)
```

---

## Список и скачивание файлов сессии

Получите список файлов, которые агент записал в `/mnt/session/outputs/` во время сессии, затем скачайте их.

```python
import os

out_dir = os.path.join("session_files", session.id)
os.makedirs(out_dir, exist_ok=True)

# List files associated with a session
files = client.beta.files.list(
    scope_id=session.id,
    betas=["managed-agents-2026-04-01"],
)
for f in files.data:
    if not f.downloadable:
        continue  # the list also holds the files you mounted
    file_content = client.beta.files.download(f.id)
    # f.filename is untrusted, so don't use it as a path
    out_path = os.path.join(out_dir, f.id)
    file_content.write_to_file(out_path)
    print(f"Saved {f.filename} to {out_path}")
```

> Совет: между `session.status_idle` и появлением выходных файлов в `files.list` есть короткая задержка индексации (~1-3 с). Повторите один-два раза, если список пуст.

---

## Управление сессией

```python
# Get session details
session = client.beta.sessions.retrieve(session_id="sesn_011CZxAbc123Def456")
print(session.status, session.usage)

# List sessions
sessions = client.beta.sessions.list()

# Delete a session
client.beta.sessions.delete(session_id="sesn_011CZxAbc123Def456")

# Archive a session
client.beta.sessions.archive(session_id="sesn_011CZxAbc123Def456")
```

---

## Интеграция MCP Server

```python
# Agent declares MCP server (no auth here - auth goes in a vault)
agent = client.beta.agents.create(
    name="MCP Agent",
    model="claude-opus-5-6",
    mcp_servers=[
        {"type": "url", "name": "my-tools", "url": "https://my-mcp-server.example.com/sse"},
    ],
    tools=[
        {
            "type": "agent_toolset_20260401",
            "default_config": {"enabled": True, "permission_policy": {"type": "auto"}},
            "configs": [
                {"name": "web_fetch", "enabled": False},
                {"name": "web_search", "enabled": False},
            ],
        },
        {"type": "mcp_toolset", "mcp_server_name": "my-tools"},
    ],
)

# Session attaches vault(s) containing credentials for those MCP server URLs
session = client.beta.sessions.create(
    agent=agent.id,
    environment_id=environment.id,
    async_tools={"type": "enabled"},
    vault_ids=[vault.id],
)
```

Создание vault и добавление учётных данных: см. `shared/managed-agents-tools.md` §Vaults.
