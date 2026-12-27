# Managed Agents: обзор

Managed Agents выделяет контейнер на сессию как рабочее пространство агента. Цикл агента работает на слое оркестрации Anthropic; контейнер это место, где выполняются *инструменты* агента: команды bash, операции с файлами, код. Вы создаёте сохраняемый конфиг **Agent** (модель, system prompt, инструменты, MCP-серверы, skills), затем запускаете **Sessions**, которые на него ссылаются. Сессия стримит события обратно; вы отправляете сообщения пользователя и результаты инструментов.

## Предупреждение: ОБЯЗАТЕЛЬНЫЙ ПОТОК: Agent (один раз) -> Session (каждый запуск)

**Почему агенты отдельные объекты: версионирование.** Агент это сохраняемый, версионируемый конфиг: каждое обновление, которое его меняет, создаёт новую неизменяемую версию, и сессии закрепляются за версией в момент создания. Это позволяет итерировать агента (подкрутить промпт, добавить инструмент), не ломая уже работающие сессии, откатиться, если изменение регрессировало, и A/B-тестировать версии рядом. Ничто из этого не работает, если вы вызываете `agents.create()` заново на каждом запуске.

Каждая сессия ссылается на заранее созданный объект `/v1/agents`. Создайте агента один раз, сохраните ID и переиспользуйте его между запусками.

| Шаг | Вызов | Частота |
|---|---|---|
| 1 | `POST /v1/agents`: `model`, `system`, `tools`, `mcp_servers`, `skills` живут здесь | **ОДИН РАЗ.** Сохраните `agent.id` **и** `agent.version`. |
| 2 | `POST /v1/sessions`: `agent: "agent_abc123"` или `{type: "agent", id, version}` | **Каждый запуск.** Строковое сокращение использует последнюю версию. |

Если вы собираетесь передать `model`, `system` или `tools` в `sessions.create()` как верхнеуровневые поля: **остановитесь**. Это поля `agents.create()`. Чтобы изменить их для одной сессии, см. `shared/managed-agents-core.md` § Override agent configuration for a session.

**При генерации кода отделяйте setup от runtime.** `agents.create()` принадлежит скрипту настройки (или защищённому блоку `if agent_id is None:`), а не верху горячего пути. Если код пользователя вызывает `agents.create()` при каждом запуске, он копит осиротевших агентов и платит задержку create впустую. Правильная форма: определить агента как файл под контролем версий и синхронизировать его через `ant apply`, который записывает ID в `claude-lock.json` (см. `shared/anthropic-cli.md`), или использовать защищённый скрипт настройки, который сохраняет возвращённый ID (файл конфига, переменная окружения, secrets manager), и на каждом запуске загружать ID и вызывать `sessions.create()`.

**Чтобы изменить поведение агента, используйте `POST /v1/agents/{id}`: не создавайте нового.** (Для агента, которым управляют через `ant apply`, вместо этого правьте его файл и запускайте снова: обновление вне файлов заставляет следующий `ant apply` отказаться работать.) Обновление, которое меняет агента, поднимает версию; работающие сессии сохраняют закреплённую версию, новые сессии получают последнюю (или закрепляются явно через `{type: "agent", id, version}`). См. `shared/managed-agents-core.md` -> Agents -> Versioning. Чтобы изменить `tools`/`mcp_servers` на **одной работающей сессии**, не трогая объект агента, используйте `sessions.update()` (`vault_ids` прикрепляются только при создании сессии): см. `shared/managed-agents-core.md` -> Updating the agent configuration mid-session.

## Beta-заголовки

Managed Agents в beta. SDK ставит нужные beta-заголовки автоматически:

| Beta-заголовок | Что включает |
| ------------------------------ | ---------------------------------------------------- |
| `managed-agents-2026-04-01` | Agents, Environments, Sessions, Events, Session Resources, Session Threads, Outcomes, Multiagent, Vaults, Credentials, Deployments |
| `agent-memory-2026-07-22` | Memory Stores (заменяет `managed-agents-2026-04-01` на endpoints memory store) |

**Какой beta-заголовок куда:** SDK ставит `managed-agents-2026-04-01` автоматически на вызовы `client.beta.{agents,environments,sessions,vaults,deployments,deployment_runs}.*` и `agent-memory-2026-07-22` на вызовы `client.beta.memory_stores.*`. Не добавляйте `managed-agents-2026-04-01` к вызову memory store: отправка обоих заголовков на запрос memory store возвращает 400 (прикрепление memory store к сессии это вызов сессии и всё ещё использует `managed-agents-2026-04-01`). Files API и Skills API вышли из beta и beta-заголовка не требуют; запросы, которые всё ещё отправляют `files-api-2025-04-14` или `skills-2025-10-02`, продолжают работать, но получают старые формы ответа beta. **Исключение: список файлов в области сессии:** фильтрация `files.list` по `scope_id` требует `managed-agents-2026-04-01`, который `client.beta.files` не добавляет, поэтому явно передайте `betas: ["managed-agents-2026-04-01"]` на `client.beta.files.list({scope_id: session.id})` (на сыром HTTP отправьте `anthropic-beta: managed-agents-2026-04-01`; в CLI `ant` добавьте `--beta managed-agents-2026-04-01` к `ant beta:files list --scope-id`). См. `shared/managed-agents-environments.md` -> Session outputs.


## Руководство по чтению

| Пользователь хочет... | Читайте эти файлы |
| -------------------------------------- | ------------------------------------------------------- |
| **Начать с нуля / "help me set up an agent"** | `shared/managed-agents-onboarding.md`: направляемое интервью (WHERE->WHO->WHAT->WATCH), затем выдача кода |
| **Собрать один из шаблонов quickstart Console по имени** | `shared/managed-agents-onboarding-from-quickstart.md`: один шаблон на файл в `shared/managed-agents-quickstarts/` |
| **Настроить агента, которого описывает страница / "build what this URL shows"** | `shared/managed-agents-onboarding-from-url.md`: получить страницу, записать файлы `agents/<agent-name>/`, `ant apply` |
| Понять, как работает API | `shared/managed-agents-core.md` |
| Увидеть полный справочник endpoints | `shared/managed-agents-api-reference.md` |
| **Создать агента** (обязательный первый шаг) | `shared/managed-agents-core.md` (раздел Agents) + файл языка |
| Обновить/версионировать агента | `shared/managed-agents-core.md` (Agents -> Versioning): обновлять, не создавать заново |
| Создать сессию | `shared/managed-agents-core.md` + `{lang}/managed-agents/README.md` (cURL: `curl/managed-agents.md`) |
| Настроить инструменты и разрешения | `shared/managed-agents-tools.md` |
| Включить или выключить `web_search` / `web_fetch`; ограничить сайты, которых они могут достичь; локализовать поиск; ограничить получаемое содержимое | `shared/managed-agents-tools.md` (§ Agent Toolset, § Web search & web fetch settings): `enabled` / `allowed_domains` / `blocked_domains` / `user_location` / `max_content_tokens` на записи `configs` toolset; при сети `limited` `allowed_hosts` окружения также применяется к ним (`shared/managed-agents-environments.md`) |
| Настроить MCP-серверы | `shared/managed-agents-tools.md` (раздел MCP Servers) |
| Стримить события / обрабатывать tool_use | `shared/managed-agents-events.md` + файл языка |
| Дать агенту продолжать работу и отвечать на сообщения, пока идут медленные вызовы инструментов (async tools) | `shared/managed-agents-async-tools.md`: `async_tools` при создании сессии, ответ на каждый вызов, когда приходит его событие |
| Получать уведомления о смене состояния сессии через webhook (без polling) | `shared/managed-agents-webhooks.md`: endpoint, зарегистрированный в Console, проверка HMAC, тонкий payload + fetch |
| Определить outcome / цикл итераций с оценкой по рубрике | `shared/managed-agents-outcomes.md`: событие `user.define_outcome`, grader, события `span.outcome_evaluation_*` |
| Координировать нескольких агентов / субагентов / threads | `shared/managed-agents-multiagent.md`: `multiagent: {type: "multiagent_20261001", subagents: {...}, workflows: {type: "enabled"}}` на агенте со строкой system prompt для прогонов, session threads, перекрёстно опубликованные подтверждения инструментов |
| Настроить environments | `shared/managed-agents-environments.md` + файл языка |
| Выполнять инструменты на своей инфраструктуре / VPC (self-hosted sandbox) | `shared/managed-agents-self-hosted-sandboxes.md`: `config:{type:"self_hosted"}`, `ANTHROPIC_ENVIRONMENT_KEY`, `EnvironmentWorker.run()` / `ant beta:worker poll` |
| Загрузить файлы / прикрепить репозитории | `shared/managed-agents-environments.md` (Resources) |
| Дать агентам постоянную память между сессиями | `shared/managed-agents-memory.md`: memory stores, ресурс сессии `memory_store`, предусловия, versions/redact. На self-hosted sandboxes: `shared/managed-agents-self-hosted-sandboxes.md` § Memory stores (SDK worker синхронизирует локальную копию) |
| Осмотреть сессию без кода (транскрипт, статистика по инструментам, стоимость, threads) | `shared/managed-agents-events.md`: заметка о просмотрщике сессий Console; глубокая ссылка `?event={event_id}` |
| Держать agents/environments/skills как файлы под контролем версий (`ant apply`); управлять API из shell | `shared/anthropic-cli.md`: `ant apply`, `claude-lock.json`, `--transform`, встраивание `@file` |
| Хранить учётные данные (аутентификация MCP, API keys для CLI/SDK) | `shared/managed-agents-tools.md` (раздел Vaults): `mcp_oauth` / `static_bearer` / `environment_variable` |
| Вызвать не-MCP API / CLI, которому нужен секрет | `shared/managed-agents-tools.md` (раздел Vaults): учётные данные `environment_variable`, подставляются на исходящем трафике. Если это не подходит (например self-hosted sandboxes), `shared/managed-agents-client-patterns.md` Pattern 9 держит секрет на стороне хоста через custom tool |
| Запускать агента по повторяющемуся расписанию cron | `shared/managed-agents-scheduled-deployments.md`: deployments, прогоны deployment, pause/auto-pause |
| Ограничить расход сессии жёстким бюджетом в долларах | `shared/managed-agents-core.md` (§ Session budgets): `budget` при создании сессии, пауза `budget_reached`, изменить/снять, чтобы продолжить. Deployments: `shared/managed-agents-scheduled-deployments.md` § Deployment budgets |
| Закрепить, где выполняется inference модели (data residency) | `shared/managed-agents-core.md` (§ Pinning inference geography): `model.inference_geo` на агенте, переопределение на сессию, однородность состава |
| Загрузить skills из кодовой базы вместо загрузки | `shared/managed-agents-tools.md` (§ Skills from a GitHub repository): обнаружение корневого `.claude/skills` при старте сессии |
| Дать агенту запускать много агентов по фазам (сотни документов, много источников) как фоновый прогон workflow: включено для каждой команды | `shared/managed-agents-multiagent.md` (§ Dynamic workflows): `multiagent: {type: "multiagent_20261001", workflows: {type: "enabled"}}` (можно сочетать с составом), строка system prompt, говорящая, когда начинать прогон, события `workflow_run.*`, как понять, что работа закончена, прерывание при открытых прогонах |
| Сделать прогон workflow дешевле, быстрее или лучше | `shared/managed-agents-multiagent.md` (§ Dynamic workflows -> Reading the workflow the agent wrote): прочитайте workflow, который написал агент, до любых изменений |
| Дать сессии advisor для консультации посередине хода | `shared/managed-agents-multiagent.md` (§ Advisor): `advisor: {type: "enabled", model}` в `multiagent`, потоки консультаций, plaintext против redacted доставки |

## Типичные ловушки

- **Сначала агент, потом сессия: БЕЗ ИСКЛЮЧЕНИЙ**: сессии нужен ID уже существующего агента. `model`, `system`, `tools`, `mcp_servers`, `skills` это **верхнеуровневые поля `POST /v1/agents`**. Если пользователь не создал агента, это шаг ноль каждого примера.
- **Агент ОДИН РАЗ, не каждый запуск**: `agents.create()` это шаг настройки. Сохраните возвращённый `agent_id` и переиспользуйте его; не вызывайте `agents.create()` наверху горячего пути. Если конфиг агента нужно изменить, `POST /v1/agents/{id}`: обновление, которое меняет агента, создаёт новую версию, и сессии могут закрепиться за конкретной версией для воспроизводимости.
- **Аутентификация MCP идёт через vaults**: массив `mcp_servers` агента объявляет только `{type, name, url}` (без аутентификации). Учётные данные живут в vaults (`client.beta.vaults.credentials.create`) и прикрепляются к сессиям через `vault_ids`. Anthropic автоматически обновляет OAuth-токены, используя сохранённый refresh token. Vaults также хранят учётные данные `environment_variable` для не-MCP сервисов (CLI, SDK, прямые вызовы API): подставляются на исходящем трафике, поэтому песочница видит только заполнитель, если сервис не отправит секрет обратно.
- **Сверьте ресурсы до первого запуска**: сессия с ясной задачей, но без инструмента, учётных данных, монтирования данных или контекста обнаружит пробел посередине прогона, затем будет метаться и сдастся. До создания сессии проверьте, что каждое действие задачи отображается на настроенный инструмент/MCP-сервер, у каждого MCP-сервера есть учётные данные vault, и каждый упомянутый файл/хост смонтирован/достижим. Когда помогаете пользователю настроить, выполните сверку в `shared/managed-agents-onboarding.md` -> §4 silent viability gate.
- **Стримьте, чтобы получать события**: `GET /v1/sessions/{id}/events/stream` основной способ получать вывод агента в реальном времени.
- **SSE-поток без replay: переподключайтесь со сверкой**: если поток обрывается, пока `agent.tool_use`, `agent.mcp_tool_use` или `agent.custom_tool_use` ждёт разрешения (`user.tool_confirmation` для вызова, чей `evaluated_permission` равен `ask`, `user.custom_tool_result` для вызова custom tool), сессия взаимно блокируется (клиент отключается -> сессия становится idle -> происходит переподключение -> клиент ничего не разрешает). На каждом (пере)подключении: откройте поток через `GET /v1/sessions/{id}/events/stream`, получите `GET /v1/sessions/{id}/events`, дедуплицируйте по event ID, затем продолжайте. См. `shared/managed-agents-events.md` -> Reconnecting after a dropped stream.
- **Не доверяйте таймаутам HTTP-библиотек как потолкам настенного времени**: `requests` `timeout=(c, r)` и `httpx.Timeout(n)` это таймауты чтения *на чанк*; они сбрасываются на каждом байте, поэтому струящееся соединение может блокироваться бесконечно. Для жёсткого дедлайна при опросе сырым HTTP отслеживайте `time.monotonic()` на уровне цикла и явно выходите. Предпочитайте `sessions.events.stream()` / `sessions.events.list()` SDK ручному HTTP. См. `shared/managed-agents-events.md` -> Receiving Events.
- **Сообщения ставятся в очередь**: можно отправлять события, пока сессия `running` или `idle`; они обрабатываются по порядку. Не нужно ждать ответа перед отправкой следующего сообщения. Два исключения принимают только settle-события: сессия, которая ждёт вас (`stop_reason: requires_action`), где `user.message` это 400, если у сессии нет async tools (`shared/managed-agents-async-tools.md`), и сессия, поставленная на паузу на бюджете (`budget_reached`): измените или снимите бюджет, чтобы продолжить (`shared/managed-agents-core.md` § Session budgets).
- **Environment `config.type` это `"cloud"` или `"self_hosted"`**: `cloud` запускает контейнер на инфраструктуре Anthropic; `self_hosted` переносит выполнение инструментов на вашу (см. `shared/managed-agents-self-hosted-sandboxes.md`).
- **Archive постоянен на каждом ресурсе**: unarchive нет. Архивация агента, environment, сессии, vault или credential делает его только для чтения, а архивация memory store блокирует записи (`shared/managed-agents-memory.md` говорит, что всё ещё работает). Новые сессии не могут ссылаться на архивированного агента, environment или memory store; существующие сессии продолжаются, но их записи не достигают архивированного memory store. Не вызывайте `.archive()` на сессии или на продакшен-агенте, environment, vault или memory store как очистку: **архивируйте или удаляйте только когда пользователь явно просит**.
