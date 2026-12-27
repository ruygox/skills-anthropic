# Managed Agents: self-hosted sandboxes

С `config.type: "self_hosted"` **цикл агента остаётся на слое оркестрации Anthropic**, но **исполнение инструментов переезжает на инфраструктуру, которую вы контролируете**: bash, файловые операции и код работают внутри вашего контейнера, поэтому содержимое файловой системы и исходящий сетевой трафик sandbox никогда не покидают ваше окружение. (`web_search` / `web_fetch` исключение: они работают на серверах Anthropic в обоих типах окружений: выключите их или ограничьте через `allowed_domains` / `blocked_domains` в agent toolset, `shared/managed-agents-tools.md` § Agent Toolset и § Web search & web fetch settings.) Входы/выходы инструментов всё ещё идут на control plane Anthropic, чтобы модель видела результаты; skills агента и содержимое любых присоединённых memory stores хранит Anthropic и копирует в ваш sandbox на сессию (изменения памяти синхронизируются обратно: см. § Memory stores). Контраст с `config.type: "cloud"`, где контейнер запускает Anthropic. Связь **только исходящая**: ваш воркер long-poll'ит очередь работы Anthropic; Anthropic никогда не звонит в вашу сеть.

## Поток

```
1. Create environment:      config: {type: "self_hosted"}        -> env_...
2. Generate environment key (Console, on the environment page)   -> sk-ant-oat01-...  as ANTHROPIC_ENVIRONMENT_KEY
3. Run a worker:            EnvironmentWorker.run()  or  ant beta:worker poll
4. Sessions reference       environment_id=env_... exactly as for cloud
```

## Создать environment

```python
client = anthropic.Anthropic()

environment = client.beta.environments.create(
    name="self-hosted", config={"type": "self_hosted"}
)
```

`{"type": "self_hosted"}` это вся конфигурация: нет полей pool, capacity или networking; их вы контролируете на своей стороне.

## Запустить воркер: SDK (основной путь)

`EnvironmentWorker` оборачивает цикл poll -> dispatch -> tool-execute. `.run()` это always-on цикл (крутится, пока не отменят). `.handle_item()` / `.handleItem()` / `.HandleItem()` обслуживает **один уже захваченный** элемент работы без polling: ID падают обратно на `ANTHROPIC_WORK_ID` / `ANTHROPIC_ENVIRONMENT_ID` / `ANTHROPIC_SESSION_ID`, ключ на собственный `environment_key` воркера и затем `ANTHROPIC_ENVIRONMENT_KEY`, а секрет на сессию на `ANTHROPIC_WORK_SECRET`, поэтому внутри контейнера `ant beta:worker poll --on-work` ему аргументы не нужны. Он сам игнорирует (и принудительно останавливает) элементы работы, которые не сессии. `run_one()` нет; захват делает `.run()` или mid-level poller (ниже).

**Python: always-on:**

```python
import asyncio
import contextlib
import os
import signal
from anthropic import AsyncAnthropic
from anthropic.lib.environments import EnvironmentWorker


async def main() -> None:
    environment_key = os.environ["ANTHROPIC_ENVIRONMENT_KEY"]
    environment_id = os.environ["ANTHROPIC_ENVIRONMENT_ID"]
    async with AsyncAnthropic(auth_token=environment_key) as client:
        worker = EnvironmentWorker(
            client,
            environment_id=environment_id,
            environment_key=environment_key,
            workdir="/workspace",
        )
        task = asyncio.create_task(worker.run())
        # Cancel the task (don't kill the process): the worker stops its in-flight
        # work item and uploads changed memory files before exiting.
        loop = asyncio.get_running_loop()
        for signum in (signal.SIGINT, signal.SIGTERM):
            loop.add_signal_handler(signum, task.cancel)
        with contextlib.suppress(asyncio.CancelledError):
            await task


asyncio.run(main())
```

**TypeScript: always-on:**

```typescript
import Anthropic from "@anthropic-ai/sdk";
import { EnvironmentWorker } from "@anthropic-ai/sdk/helpers/beta/environments";

const environmentKey = process.env.ANTHROPIC_ENVIRONMENT_KEY!;
const environmentId = process.env.ANTHROPIC_ENVIRONMENT_ID!;
const client = new Anthropic({ authToken: environmentKey });
const ctrl = new AbortController();
process.once("SIGTERM", () => ctrl.abort());
process.once("SIGINT", () => ctrl.abort());

await new EnvironmentWorker({
  client,
  environmentId,
  environmentKey,
  workdir: "/workspace",
  signal: ctrl.signal
}).run();
```

**Кастомизация инструментов.** `EnvironmentWorker` по умолчанию запускает встроенный toolset. Чтобы добавить или заменить инструменты, используйте `AgentToolContext(workdir=, client=, session_id=)` с `beta_agent_toolset(env)` / `betaAgentToolset(env)` и передайте получившиеся инструменты более низкоуровневому `tool_runner()`. Прежде чем ставить `auto` или `always_ask` на кастомный инструмент, обновите SDK, который его обслуживает (`shared/managed-agents-tools.md` § Custom Tools). Skills, присоединённые к агенту, скачиваются в `{workdir}/skills/<name>/` до начала вызовов инструментов (`AgentToolContext` делает это, когда даны `client` и `session_id`). Скачанные файлы skills автоматически помечаются исполняемыми CLI и SDK; если вы реализуете скачивание skills сами, права ставите вы.

> **Зависимости runtime:** helpers SDK требуют `/bin/bash` по точному пути (не ищется через `PATH`). TypeScript SDK дополнительно требует `unzip` и `tar` на `PATH` и Node.js 22+; Python и Go используют свои стандартные библиотеки для распаковки архивов. Memory stores дополнительно нуждаются в POSIX-хосте (Linux или macOS, не Windows: воркер открывает файлы памяти с `O_NOFOLLOW`) с записываемым `/mnt/memory`: см. § Memory stores.

**Ограничение файловых инструментов.** `AgentToolContext` ограничивает `read`/`write`/`edit`/`glob`/`grep` рабочим каталогом плюс `allowed_roots` (`allowedRoots` / `AllowedRoots`); `write` и `edit` также отказывают путям под `read_only_roots` (`readOnlyRoots` / `ReadOnlyRoots`). `EnvironmentWorker` сам добавляет каталоги memory store сессии в эти списки. Это guardrail только для файловых инструментов: он **не** ограничивает `bash`. Старая опция `unrestricted_paths` больше не принимается (передача её поднимает ошибку); вместо этого добавляйте каталоги в `allowed_roots`.

## Запустить воркер: CLI `ant` (фиксированные инструменты)

CLI `ant` поставляет воркер с фиксированным встроенным toolset (`bash`, `read`, `write`, `edit`, `glob`, `grep`). Установите по `shared/anthropic-cli.md`, затем:

```sh
export ANTHROPIC_ENVIRONMENT_KEY=sk-ant-oat01-...
ant beta:worker poll --environment-id env_... --workdir /workspace
```

- `--workdir` это каталог, в котором работают инструменты (по умолчанию `.`); вызовы инструментов песочатся к нему.
- `--environment-key` переопределяет переменную окружения.
- `--on-work <script>` запускает ваш скрипт на каждый элемент работы (например, чтобы поднять свежий контейнер на сессию: см. Оркестрацию контейнеров ниже).
- `--unrestricted-paths`, `--max-idle` (по умолчанию `60s`), `--log-format`: см. `ant beta:worker poll --help`.
- Флаги падают обратно на переменные окружения (`ANTHROPIC_ENVIRONMENT_ID`, `ANTHROPIC_ENVIRONMENT_KEY`).
- Чисто завершается на SIGTERM/SIGINT после drain in-flight работы.
- **Фиксированный toolset**: для кастомных инструментов используйте SDK-воркер выше.
- **Не монтирует memory stores.** Сессия, которая присоединяет store, всё ещё выполняется, но агент ничего не находит в каталоге `/mnt/memory/<store-name>/` store, и ничего не синхронизируется обратно. Чтобы совместить CLI poller с memory stores, держите `ant beta:worker poll --on-work` на хосте и запускайте **SDK**-воркер (`EnvironmentWorker.handle_item()`) внутри sandbox на сессию: см. § Memory stores -> Sandbox-per-session.

Внутри контейнера `--on-work` запускайте `ant beta:worker run --workdir <dir>` как entrypoint (или SDK-воркер, если сессии нужны memory stores).

## Пробуждение по webhook (вместо always-on)

Зарегистрируйте webhook на `session.status_run_started` (см. `shared/managed-agents-webhooks.md`), проверьте доставку, затем **опустошите** очередь poller'ом (`drain=True` останавливается, когда она пуста; `block_ms=None` неблокирующий; `auto_stop=False`, потому что `handle_item` сам принудительно останавливает элемент) и передайте каждый захваченный элемент в `handle_item()`. **Не `await` drain внутри HTTP-обработчика**: прогон сессии переживает timeout доставки webhook, поэтому подтвердите доставку и запустите drain как фоновую задачу (`asyncio.create_task` / detached promise / goroutine от `context.Background()`), держа процесс живым, пока она не закончится:

```python
import asyncio
import os
import anthropic

environment_key = os.environ["ANTHROPIC_ENVIRONMENT_KEY"]
environment_id = os.environ["ANTHROPIC_ENVIRONMENT_ID"]
client = anthropic.AsyncAnthropic(
    auth_token=environment_key,
)  # reads ANTHROPIC_WEBHOOK_SIGNING_KEY from env for webhooks.unwrap()


async def handle(raw: bytes, headers: dict[str, str]) -> dict:
    event = client.beta.webhooks.unwrap(raw.decode(), headers=headers)
    if event.data.type != "session.status_run_started":
        return {"status": "ignored"}
    asyncio.create_task(drain())  # keep a reference if your framework may GC it
    return {"status": "accepted"}


async def drain() -> None:
    async for work in client.beta.environments.work.poller(
        environment_id=environment_id,
        environment_key=environment_key,
        block_ms=None,
        reclaim_older_than_ms=2000,
        drain=True,
        auto_stop=False,
    ):
        await client.beta.environments.work.worker(workdir="/workspace").handle_item(
            work_id=work.id,
            environment_id=environment_id,
            session_id=work.data.id,
            environment_key=environment_key,
            work_secret=work.secret,  # lets the worker mount the session's memory stores
        )
```

TypeScript: та же форма с `client.beta.webhooks.unwrap(body, {headers})`, `client.beta.environments.work.poller({environmentId, environmentKey, blockMs: null, reclaimOlderThanMs: 2000, drain: true, autoStop: false})` и `client.beta.environments.work.worker({workdir}).handleItem({workId, environmentId, sessionId, environmentKey, workSecret: work.secret})`. Go: тоже нет удобства `RunOne`: `environments.NewWorkPoller(ctx, client, environments.WorkPollerOptions{EnvironmentID, EnvironmentKey, BlockMs: param.Null[int64](), ReclaimOlderThanMs: param.NewOpt[int64](2000), Drain: true, AutoStop: param.NewOpt(false)})`, затем `worker.HandleItem(ctx, environments.HandleItemOptions{WorkID: item.ID, EnvironmentID: item.EnvironmentID, SessionID: item.Data.ID, EnvironmentKey, WorkSecret: item.Secret})` на каждый элемент `poller.Next()`, в goroutine от `context.Background()`. Всегда передавайте `secret` элемента работы, иначе сессии с memory stores падают при захвате. `handle_item` сам пропускает элементы работы, которые не сессии, поэтому циклу drain не нужна проверка `work.data.type`.

## Оркестрация контейнеров (mid-level)

`EnvironmentWorker.run()` опрашивает и исполняет инструменты в том же процессе. Чтобы запускать каждую сессию в **собственном** контейнере, используйте mid-level poller в тонком оркестраторе: Python `client.beta.environments.work.poller(environment_id=, environment_key=, drain=, block_ms=, reclaim_older_than_ms=, auto_stop=)`; TypeScript `new WorkPoller({client, environmentId, environmentKey, autoStop})` из `@anthropic-ai/sdk/helpers/beta/environments`, и для каждого выданного элемента `work` запускайте свежий контейнер с внедрёнными этими переменными окружения, чей entrypoint запускает `ant beta:worker run` или `EnvironmentWorker(...).handle_item()` (обязательно, если сессия присоединяет memory stores). `block_ms` от 1 до 999 (или `None` для неблокирующего); `reclaim_older_than_ms` повторно захватывает элементы, арендованные мёртвым воркером; `drain` останавливается, когда очередь пуста; `auto_stop` постит сигнал stop после выхода итератора (ставьте `False`, когда запущенный контейнер владеет вызовом stop). Go: `environments.NewWorkPoller(ctx, client, environments.WorkPollerOptions{EnvironmentID, EnvironmentKey, BlockMs, ReclaimOlderThanMs, Drain, AutoStop: param.NewOpt(false)})` с `poller.Next()` / `poller.Current()` / `poller.Err()`.

| Переменная окружения | Значение |
|---|---|
| `ANTHROPIC_SESSION_ID` | `work.data.id` |
| `ANTHROPIC_WORK_ID` | `work.id` |
| `ANTHROPIC_ENVIRONMENT_ID` | `work.environment_id` |
| `ANTHROPIC_BASE_URL` | пробросить |
| `ANTHROPIC_WORK_SECRET` | `work.secret`: credential на сессию, который использует воркер внутри, в том числе для memory stores. `ant beta:worker poll --on-work` **не** задаёт его для порождённого скрипта; прочитайте его из JSON элемента работы на stdin (`jq -r '.secret // empty'`) и передайте. Только в sandbox, обслуживающий ту сессию; никогда не логируйте его. |

**Не** передавайте `ANTHROPIC_ENVIRONMENT_KEY` в контейнер: он даёт доступ к каждой сессии в окружении. Воркер работает только на секрете (`ant` CLI 1.32.0, Python SDK 1.5.0, TypeScript SDK 0.125.0, Go SDK 1.72.0 или новее). Если его ошибка просит ключ окружения, проверьте версию и секрет вместо этого.

Пропускайте элементы, где `work.data.type != "session"`, когда сами раздаёте контейнеры (`handle_item` делает эту проверку за вас).

## Memory stores

Сессии на self-hosted окружении присоединяют memory stores точно как облачные сессии: `resources=[{"type": "memory_store", "memory_store_id": ..., "access": ...}]` при создании сессии, до 8 на сессию (см. `shared/managed-agents-memory.md`). Разница в том, *кто их материализует*: на cloud Anthropic монтирует живую файловую систему FUSE; на self-hosted **SDK-воркер** (`EnvironmentWorker` или его `handle_item()` / `handleItem()` / `HandleItem()`) скачивает рабочую копию и синхронизирует её. Нужен Python, TypeScript или Go SDK; воркер CLI `ant` и SDK C#/Java/PHP/Ruby/Rust stores не монтируют. Недоступно на Claude Platform on AWS или Claude Models on Google Cloud (Anthropic managed).

**Что делает воркер**, когда захватывает элемент работы, чья сессия имеет присоединённые stores:

1. Скачивает каждый store на путь монтирования под `/mnt/memory/`, выведенный из имени store, не из задаваемого поля (например `/mnt/memory/user-preferences/` для store с именем "User Preferences"); тот же путь, что используют облачные сессии, и system-промпт сессии описывает его агенту. Аутентифицируется секретом `secret` элемента работы на сессию.
2. Добавляет те каталоги в `allowed_roots` файловых инструментов, а stores `access: "read_only"` в `read_only_roots`, чтобы агент использовал обычные инструменты `read`/`write`/`edit`/`glob`/`grep` на памяти.
3. Сверяет после вызовов инструментов, не чаще одного раза за интервал sync (по умолчанию 15 с): удалённые изменения пишутся на диск, файлы, которые агент изменил, загружаются.
4. В конце сессии: финальный sync, сбрасывает ожидающие загрузки до 30 с, удаляет каталоги. Воркер, который *отменили* посреди сессии, пропускает финальный sync, но всё ещё загружает изменённые файлы и удаляет каталоги; воркер, который *убили*, не выполняет teardown вообще.

Store на стороне Anthropic остаётся источником истины: версии памяти, редакция и просмотр/правка в Console работают как для облачных сессий, а чтения/записи памяти агентом появляются в потоке событий как обычные события инструментов. Поскольку sync по интервалу, изменение, записанное одной self-hosted сессией, видно другой выполняющейся сессии только после того, как обе синхронизировались (обычно заметно меньше минуты); облачные сессии видят изменения друг друга почти сразу. Каждый каталог store держит маркер-файл `.anthropic-memory-store`: не трогайте его; воркер не будет синхронизировать каталог, чей маркер отсутствует или изменён.

**Подготовьте хост.** Только POSIX (Linux/macOS); рекомендуется case-sensitive файловая система. Перед стартом воркера:

```bash
sudo mkdir -p /mnt/memory && sudo chown "$USER" /mnt/memory
```

**Не** создавайте каталоги на store сами: воркер создаёт каталог каждого store, когда сессия стартует, **отказывает элементу работы, если что-то уже существует по тому пути**, и удаляет его в конце сессии. Отсюда два правила: (a) две сессии не могут монтировать один store на одном хосте одновременно (им нужен один путь): дайте каждой сессии свой sandbox; (b) останавливайте воркеры мягко. `EnvironmentWorker` не ставит обработчики сигналов: подключите SIGTERM/SIGINT к отмене сами (прервите `signal` в TypeScript, отмените context в Go, отмените задачу, выполняющую `run()` / `handle_item()`, в Python), отправьте SIGTERM и дайте >= 30 с до любого жёсткого kill. Если воркер убит до teardown, удалите оставшийся каталог под `/mnt/memory/` до следующей сессии, которая присоединяет тот store: несинхронизированные правки в нём потеряны.

**Sandbox-per-session** (паттерн из § Оркестрация контейнеров) удовлетворяет правилу (a) автоматически. Держите `ant beta:worker poll --on-work` (или SDK poller) на хосте; соберите образ на сессию вокруг SDK-воркера вместо `ant beta:worker run`: его entrypoint конструирует `EnvironmentWorker` и вызывает `handle_item()`, который читает ID сессии/работы/окружения из переменных `ANTHROPIC_*` и секрет на сессию из `ANTHROPIC_WORK_SECRET` (или передайте `work_secret=` / `workSecret` / `WorkSecret` явно). `--on-work` не задаёт `ANTHROPIC_WORK_SECRET` для spawn-скрипта, поэтому прочитайте его из JSON элемента работы на stdin:

```bash
#!/bin/bash
# spawn.sh - called once per claimed work item; the work item arrives as JSON on stdin
ANTHROPIC_WORK_SECRET="$(jq -r '.secret // empty')"
export ANTHROPIC_WORK_SECRET
exec docker run --rm \
  -e ANTHROPIC_SESSION_ID -e ANTHROPIC_WORK_ID -e ANTHROPIC_ENVIRONMENT_ID \
  -e ANTHROPIC_BASE_URL -e ANTHROPIC_WORK_SECRET \
  my-sdk-worker-image
```

Entrypoint на сессию это несколько строк: аргументы не нужны, `handle_item()` читает проброшенные переменные `ANTHROPIC_*`, включая `ANTHROPIC_WORK_SECRET`; подключите сигналы к отмене, чтобы остановленный контейнер всё ещё загрузил:

```python
import asyncio, contextlib, signal
from anthropic import AsyncAnthropic
from anthropic.lib.environments import EnvironmentWorker


async def main() -> None:
    async with AsyncAnthropic() as client:  # no credential here: the worker uses the work secret
        task = asyncio.create_task(EnvironmentWorker(client, workdir="/workspace").handle_item())
        loop = asyncio.get_running_loop()
        for signum in (signal.SIGINT, signal.SIGTERM):
            loop.add_signal_handler(signum, task.cancel)
        with contextlib.suppress(asyncio.CancelledError):
            await task


asyncio.run(main())
```

TypeScript: `new EnvironmentWorker({ client, workdir: "/workspace", signal: controller.signal }).handleItem()` с `process.once("SIGTERM"/"SIGINT", () => controller.abort())`. Go: `signal.NotifyContext(ctx, os.Interrupt, syscall.SIGTERM)`, затем `environments.NewEnvironmentWorker(client, environments.EnvironmentWorkerOptions{Workdir: "/workspace"}).HandleItem(ctx, environments.HandleItemOptions{})`.

Образу нужен записываемый `/mnt/memory`; каталоги памяти **не** обязаны быть bind-mounted к хосту: воркер загружает до выхода sandbox, и выброшенный sandbox не оставляет ничего для очистки. Останавливайте контейнер раньше сигналом, который entrypoint превращает в отмену, не kill, чтобы та загрузка всё ещё прошла.

**Настроить sync**: две опции `EnvironmentWorker` (конструктор или фабрика `client.beta.environments.work.worker()` в Python; объект опций в TypeScript; `environments.EnvironmentWorkerOptions` в Go):

| Опция | Python / TypeScript / Go | Поведение |
|---|---|---|
| Интервал sync | `memory_sync_interval` (секунды) / `memorySyncIntervalMs` (мс) / `MemorySyncInterval` (duration) | По умолчанию 15 с, минимум 5 с. Короче сужает окно устаревания ценой большего числа запросов к memory store. `None` / `null` / отрицательная duration **полностью отключает поддержку памяти**: stores не скачиваются и не синхронизируются, и сессия с присоединёнными stores работает без них, хотя её system-промпт всё ещё их описывает. Отключайте только на воркерах, чьи сессии никогда не присоединяют stores. Пока включено, элемент работы, который приходит без `secret` для сессии со stores, **падает**, а не работает без памяти. |
| Распространение удалений | `memory_sync_deletions` / `memorySyncDeletions` / `MemorySyncDeletions` | `"enabled"` (по умолчанию: удаляет из store, когда более поздний sync подтверждает, что файла всё ещё нет), `"log_only"` (те же проверки, только логирует, что удалил бы: используйте для аудита до доверия `enabled`), `"disabled"` (никогда не удаляет из store). Go: `environments.MemorySyncDeletionsEnabled` (нулевое значение) / `LogOnly` / `Disabled`. Загрузки/скачивания не затрагиваются. |

Например, sync каждые 10 с и только *логировать* возможные удаления: Python `EnvironmentWorker(client, environment_id=..., environment_key=..., workdir="/workspace", memory_sync_interval=10, memory_sync_deletions="log_only")`; TypeScript `new EnvironmentWorker({ client, environmentId, environmentKey, workdir: "/workspace", memorySyncIntervalMs: 10_000, memorySyncDeletions: "log_only" })`; Go `environments.EnvironmentWorkerOptions{..., MemorySyncInterval: 10 * time.Second, MemorySyncDeletions: environments.MemorySyncDeletionsLogOnly}`.

**Read-only stores и конфликты.** Для `access: "read_only"` `write`/`edit` отказывают изменениям под каталогом (единственные ошибки памяти, которые доходят до агента, как ошибки инструментов), и ничего не загружается; endpoints memory store также отвергают записи, сделанные с `secret` сессии. Правки `bash` локально не блокируются: они никогда не синхронизируются, и следующее удалённое изменение их перезаписывает. Конфликты решаются **в пользу store**: если агент меняет файл, который также изменился удалённо с последнего sync, воркер на следующем sync оставляет версию store, перезаписывает локальный файл и логирует предупреждение: `write`/`edit` всё ещё успевают, и ошибка до агента не доходит; он может перечитать и снова применить.

**Troubleshooting.** Сбои монтирования и фонового sync *логируются*, не сообщаются сессии. Если store нельзя смонтировать в момент захвата, воркер проваливает элемент работы: сессия не выпускает событие ошибки и сидит `idle` (stop reason `requires_action`).

| Строка лога / симптом | Причина | Исправление |
|---|---|---|
| `the work item carried no sessions token` (Go: `ErrSessionMemoryNoToken`), элемент работы падает | `secret` на сессию не дошёл до воркера: память на self-hosted не включена для вашей org, или spawn-скрипт его не пробросил | Пробросьте `ANTHROPIC_WORK_SECRET` в sandbox. Если in-process воркер (poll + run в одном процессе) всё ещё это логирует, свяжитесь с поддержкой |
| `something already exists at the memory store's path` | Оставшийся каталог от убитого воркера | Удалите названный каталог (несинхронизированные правки потеряны) |
| `cannot create the memory store's folder` + `the worker host must make this mount path writable` | Пользователь воркера не может создавать каталоги под `/mnt/memory` | `mkdir -p /mnt/memory && chown <worker-user> /mnt/memory` |
| Сессия `idle` с `requires_action`, нет события ошибки, вскоре после захвата | Воркер провалил элемент работы на ошибке монтирования выше | Исправьте хост, затем отправьте `user.interrupt`: работа снова ставится в очередь, и следующий захват повторяет монтирование |

## Мониторинг и управление

**Трассировка вызовов инструментов (OpenTelemetry).** API не выпускает спаны инструментов для инструментов, которые выполняет ваш sandbox; SDK environment worker (Python, TypeScript, Go) выпускает их в собственном процессе под одним спаном `anthropic.environment.work` на элемент работы, как только там зарегистрирован tracer provider и sandbox может достучаться до вашего backend. Настройка и атрибуты спана: `shared/opentelemetry.md` -> Tracing a Managed Agents self-hosted sandbox.

Это вызовы **control-plane**: аутентифицируйтесь `x-api-key` (не ключом окружения); beta-заголовок `managed-agents-2026-04-01`. **Вызывайте их извне хоста воркера**: задание `ANTHROPIC_API_KEY` на хосте воркера открывает credential в области организации вызовам инструментов агента.

| SDK (`client.beta.environments.work.*`) | REST | CLI | Возвращает |
|---|---|---|---|
| `stats(environment_id)` | `GET /v1/environments/{id}/work/stats` | `ant beta:environments:work stats` | `{type:"work_queue_stats", depth, pending, oldest_queued_at, workers_polling}` |
| `stop(work_id, environment_id=)` | `POST /v1/environments/{id}/work/{work_id}/stop` | `ant beta:environments:work stop` | `work.state` |

## Что меняется относительно `cloud`

| Вопрос | `cloud` | `self_hosted` |
|---|---|---|
| Жизненный цикл контейнера, hardening, сеть | Anthropic | **Вы**: запускайте не от root, read-only rootfs, сбросьте caps; исходящий трафик тот, что позволяет ваш VPC/firewall, кроме `web_search` / `web_fetch`, которые в любом случае работают на серверах Anthropic (выключите их или ограничьте по инструменту через `allowed_domains` / `blocked_domains`) |
| Монтирование ресурсов `file` / `github_repository` | Anthropic монтирует в контейнер | **Вы**: передайте указатели через `sessions.create(metadata={...})` и пусть оркестратор получит/склонирует до dispatch |
| Ресурсы `memory_store` | Монтирует Anthropic по `/mnt/memory/<name>/` (живое монтирование FUSE) | **Поддерживается через SDK-воркер** (Python / TypeScript / Go `EnvironmentWorker`), который скачивает каждый store в `/mnt/memory/<store-name>/` и синхронизирует по интервалу: см. § Memory stores. Не монтируется воркером CLI `ant`; недоступно в SDK C#, Java, PHP, Ruby или Rust. `memory_store` это **единственный** тип ресурса, который принимают self-hosted окружения: `file` / `github_repository` всё ещё отвергаются сообщением 400 "Environment env_... is a self-hosted environment. `resources` are not supported with self-hosted environments." (deployments, нацеленные на self-hosted окружение, следуют тому же правилу; форма deployment в Console не предлагает для них memory stores: используйте API/SDK). |
| Учётные данные vault `environment_variable` | Поддерживается (подстановка на исходящем трафике под управлением Anthropic) | **Пока не поддерживается**: исходящий трафик ваш, поэтому некуда подставить секрет. Используйте учётные данные MCP или кастомный инструмент на стороне хоста (`shared/managed-agents-client-patterns.md` Pattern 9) |
| Встроенные инструменты | Через `agent_toolset_20260401` | Поставляет ваш воркер (default `EnvironmentWorker` / `beta_agent_toolset(env)` / фиксированный набор CLI `ant`) |
| Скачивание Skills | Автоматически | `EnvironmentWorker` / `AgentToolContext` получают в `{workdir}/skills/` (нужны `client` + `session_id`) |
| Claude Platform on AWS | Поддерживается | Поддерживается: воркер аутентифицируется AWS IAM (SigV4) или API key, сгенерированным в AWS Console (ключи окружения, сгенерированные в Console, не работают против AWS endpoint); присоедините managed policy `AnthropicSelfHostedEnvironmentAccess` к principal воркера. **Memory stores нельзя присоединить** к сессиям на self-hosted окружениях там (отвергается при создании сессии); облачные окружения присоединяют их как обычно. |
| Claude Models on Google Cloud (Anthropic managed) | Поддерживается | Поддерживается, с воркером, который вы пишете сами: готовые воркеры (`ant beta:worker` и helpers Python, TypeScript и Go SDK) эту платформу не поддерживают, поэтому вызывайте endpoints Environments Work (`https://platform.claude.com/docs/en/api/beta/environments/work.md`) напрямую. Воркер аутентифицируется учётными данными Google Cloud и нуждается в `roles/claude.user` на проекте (`roles/claude.admin` тоже работает, но добавляет доступ на уровне организации). Роль покрывает каждый workspace в проекте, поэтому дайте каждой команде, которой нужен отдельный доступ, свой проект, что также означает свою организацию Anthropic. Ключи окружения, сгенерированные в Console, не работают. **Memory stores не поддерживаются** на сессиях self-hosted окружений там; облачные окружения присоединяют их как обычно. |
| Helpers SDK-воркера | Все SDK | **Только Python, TypeScript, Go** (`EnvironmentWorker` / poller нет в Java, Ruby, PHP, C# или Rust): используйте один из этих трёх или CLI `ant`, кроме Claude Models on Google Cloud (Anthropic managed) (строка выше) |

## Учётные данные

| Credential | Формат | Область |
|---|---|---|
| `ANTHROPIC_ENVIRONMENT_KEY` | `sk-ant-oat01-...` | Очередь работы одного окружения. Сгенерируйте в Console ("Generate environment key"). Передайте как `auth_token=` / `authToken` на клиенте **и** как `environment_key=` / `environmentKey` на `EnvironmentWorker`. Храните в secrets manager; ротируйте при экспозиции. |
| `ANTHROPIC_WEBHOOK_SIGNING_KEY` | `whsec_...` | Проверка подписи webhook (если используете пробуждение по webhook). SDK читает эту переменную окружения автоматически для `client.beta.webhooks.unwrap()`. |
| `secret` элемента работы (`ANTHROPIC_WORK_SECRET`) | на сессию, выдаётся Anthropic на захваченном элементе работы | Постит события той сессии и читает/пишет memory stores, присоединённые к ней. Вы его не генерируете; in-process воркер берёт его из элемента работы, а в паттерне sandbox-per-session вы сами пробрасываете его в sandbox (или передаёте `work_secret=` / `workSecret` / `WorkSecret` явно). Передавайте его только в sandbox, обслуживающий ту сессию, никогда в образы, общие тома или логи. |

## Безопасность: за что отвечаете вы

Hardening контейнера; ограничение исходящего трафика sandbox (default нет; серверные `web_search` / `web_fetch` управляются agent toolset (`enabled`, `allowed_domains` / `blocked_domains`) и веб-настройками организации на странице Capabilities в Console); хранение и ротация `ANTHROPIC_ENVIRONMENT_KEY`; один workspace + environment на границу доверия при выполнении недоверенного кода; least-privilege для процесса инструментов; удержание логов и редакция. **Anthropic не может**: быстро отозвать утёкший ключ окружения, проверить ваш образ или цепочку поставки, песочить исполнение инструментов внутри вашего контейнера или применять удержание после того, как вывод инструментов дошёл до вашей инфраструктуры. **Memory stores** остаются хостящимися у Anthropic (с историей версий), но рабочая копия под `/mnt/memory/` ваша на время сессии: воркер удаляет её при teardown, убитый воркер оставляет её, а права/изоляция между сессиями, делящими файловую систему, ваша ответственность. Store `read_only` защищён от *загрузки*, не от локальной модификации: `bash` всё ещё может изменить локальную копию (более поздние вызовы инструментов в той сессии читают изменённую копию, пока store снова не изменит ту память); отключите `bash` или смонтируйте путь read-only, если агент не должен менять даже свой локальный вид. Полный чеклист: страница Self-Hosted Sandboxes Security в `shared/live-sources.md`.
