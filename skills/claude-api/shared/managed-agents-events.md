# Managed Agents: события и руление

## События

### Отправка событий

Отправляйте события в сессию через `POST /v1/sessions/{id}/events`.

| Тип события | Когда отправлять |
| ------------------------- | --------------------------------------------------- |
| `user.message` | Отправить сообщение пользователя |
| `user.interrupt` | Прервать агента, пока он работает |
| `user.tool_confirmation` | Одобрить/запретить вызов инструмента, который остановился для одобрения (`always_ask`, или `auto`, когда сервер не пришёл к решению) |
| `user.custom_tool_result` | Предоставить результат для вызова custom tool |
| `user.define_outcome` | Начать цикл итераций с оценкой по рубрике: см. `shared/managed-agents-outcomes.md` |
| `system.message` | Добавить привилегированный system-level контекст для этого хода и каждого хода после него; см. § Adding system context mid-session |

#### Добавление system-контекста посередине сессии (`system.message`)

Поле `system` в определении агента задаёт верхнеуровневый system prompt и фиксировано на время жизни сессии. Событие `system.message` **добавляет** к system-контексту сессии как ход `role: "system"`: оно не заменяет этот промпт. Содержимое применяется к сопровождающему ходу и ко всем последующим ходам. Используйте его для другой персоны, пересмотренных ограничений или контекста, полученного во время выполнения, который должен формировать поведение дальше:

```python
client.beta.sessions.events.send(
    session.id,
    events=[
        {
            "type": "system.message",
            "content": [
                {"type": "text", "text": "The user's current timezone is America/New_York."},
            ],
        },
    ],
)
```

Ограничения:

- **Зависит от модели: Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 4.8 и новее, Claude Sonnet 5.5 и новее, и Claude Haiku 5.5 (не Claude Sonnet 5).** Проверяется только **primary** модель агента: `system.message` попадает только на primary thread, поэтому модели subagent не учитываются. На неподдерживаемой primary модели событие отвергается с ошибкой валидации `model_does_not_support_mid_conversation_system`.
- **Пока сессия idle с `stop_reason: requires_action`** (блокирована на `user.custom_tool_result` / `user.tool_confirmation`), `system.message` принимается **только когда следует за событием результата инструмента в том же запросе**. Отправленный сам по себе или рядом с `user.message` он отвергается, пока ожидающие события инструментов не разрешены. С async tools (`shared/managed-agents-async-tools.md`) он также может следовать за `user.message` в том же запросе.
- `content` принимает 1-1000 текстовых элементов.

### Получение событий

Три метода:

1. **Streaming (SSE)**: `GET /v1/sessions/{id}/events/stream`: Server-Sent Events в реальном времени. **Долгоживущий**: сервер отправляет периодические heartbeat, чтобы держать соединение живым.
2. **Polling**: `GET /v1/sessions/{id}/events`: постраничный список событий (query params: `limit` по умолчанию 1000, `page`). **Возвращается сразу**: это обычный постраничный GET, не long-poll.
3. **Webhooks**: Anthropic POSTit переходы состояния сессии на ваш HTTPS endpoint: тонкие payload (только ID), подписанные HMAC, зарегистрированные в Console. См. `shared/managed-agents-webhooks.md`.

**Осмотр без кода: просмотрщик сессий Console** (боковая панель Console -> **Managed Agents** -> **Sessions**; только Developers и Admins). Направляйте пользователей сюда для отладки, прежде чем они сами разбирают поток: список сессий (ID, имя, статус, агент, токены in/out, стоимость; фильтр по статусу/дате создания, поиск по ID); **timeline minimap** с одной дорожкой на thread в multiagent-сессиях; **транскрипт**, сгруппированный по запросу модели (thinking, вызовы инструментов с вводами/результатами, стриминговый текст) с полем **Filter events** (совпадает с ID, типом, именем инструмента или текстом; Enter шагает между совпадениями) и копированием/скачиванием как JSON (фильтрованный экспорт, когда фильтр активен); и боковая панель **Inspector** (переключается клавишей `d`) с пятью вкладками: **Session** (детали, metadata, график накопленной стоимости vs бюджет), **Events** (сырые события в серверном порядке, JSON на событие, плюс вид **Deltas** для сообщений, которые стримились, пока страница была открыта), **Tools** (каждый настроенный инструмент со счётчиками вызовов, сбоями, медианой длительности; переход к любому вызову), **Resources** (смонтированные файлы, репозитории, memory stores с изменениями памяти на сессию, файлы `/mnt/session/outputs`, skills под `/workspace/skills`), **Threads** (статус, размер контекста, стоимость на thread; график размера контекста для текущего thread; переключение thread). Глубокая ссылка с `?event={event_id}` на URL сессии: удобно включать в отчёты об ошибках рядом со ссылкой Console из `shared/managed-agents-core.md`.

Все **сохранённые** события несут `id`, `type` и `processed_at` (ISO 8601), устанавливаемые, когда событие заканчивает обработку. На событиях, которые вы отправляете, `processed_at` это `null`, пока событие ещё в очереди за более ранними, **кроме** `user.define_outcome`, `user.custom_tool_result` и `user.tool_result`, которые обрабатываются при получении и эхом возвращаются с уже заполненным `processed_at`. События превью только для потока `event_start` / `event_delta` (см. § Live previews) несут только `id` события, которое они превьюируют.

> Предупреждение: **Надёжный polling (сырой HTTP).** Если вы обходите SDK и пишете свой цикл опроса, не полагайтесь на таймауты `requests` или `httpx` как потолки настенного времени: это таймауты чтения **на чанк**, сбрасываемые каждый раз, когда приходит байт. Струящийся ответ (heartbeat, застрявшее chunked-encoding тело, неправильно ведущий себя прокси) может держать вызов заблокированным бесконечно даже с `timeout=(5, 60)` или `httpx.Timeout(120)`. Ни у одной библиотеки нет встроенного таймаута «полного настенного времени». Для жёсткого дедлайна: отслеживайте `time.monotonic()` на уровне цикла и прерывайтесь/отменяйте, если один запрос превышает ваш бюджет (например через watchdog thread, или `asyncio.wait_for()` вокруг async httpx). **Предпочитайте SDK**: `client.beta.sessions.events.stream()` и `client.beta.sessions.events.list()` обрабатывают таймаут + повтор разумно.
>
> Если `GET /v1/sessions/{id}/events` (постраничный) когда-либо зависает после заголовков, вы скорее всего по ошибке попали на `GET /v1/sessions/{id}/events/stream` или наstall сервера: сообщите об этом; не считайте это проблемой конфигурации клиента.

### Типы событий (полученные)

Типы событий используют точечную нотацию, сгруппированы по пространству имён:

| Тип события | Описание |
| --- | --- |
| `agent.message` | Текстовый вывод агента |
| `agent.thinking` | Сигнал прогресса, что агент думает: он **не** несёт содержимое thinking |
| `agent.tool_use` | Агент использовал встроенный инструмент (`agent_toolset_20260401`). Несёт `evaluated_permission` (`allow`/`ask`/`deny`) и обычно `evaluation`: см. `shared/managed-agents-tools.md` § `evaluated_permission` and `evaluation` |
| `agent.tool_result` | Результат встроенного инструмента |
| `agent.mcp_tool_use` | Агент использовал инструмент MCP. Несёт `evaluated_permission` и обычно `evaluation`, так же как `agent.tool_use` |
| `agent.mcp_tool_result` | Результат инструмента MCP |
| `agent.custom_tool_use` | Агент вызвал custom tool. Прочитайте его `evaluated_permission`, чтобы решить, запускать ли вызов и отправлять `user.custom_tool_result` (`shared/managed-agents-tools.md` § Custom Tools) |
| `agent.thread_context_compacted` | Контекст разговора был сжат |
| `session.status_idle` | Агент закончил текущую задачу и ждёт ввода. Он либо ждёт ввода, чтобы продолжить работу через `user.message`, либо заблокирован, ожидая `user.custom_tool_result` или `user.tool_confirmation`, либо поставлен на паузу, потому что достигнут потолок бюджета сессии. Прикреплённый `stop_reason` содержит больше информации о том, почему агент остановился. С async tools вызов может ждать вас без idle (`shared/managed-agents-async-tools.md`). |
| `session.status_running` | Сессия начала работать, и агент активно выполняет работу. |
| `session.status_rescheduled` | Сессия (пере)планируется после повторяемой ошибки, готова быть подхвачена системой оркестрации. |
| `session.status_terminated` | Сессия закончилась и необратимо непригодна: **по завершении или по ошибке**, не только по ошибке. |
| `session.updated` | Update сессии изменил хотя бы одно поле: несёт только изменённые поля (снятие бюджета несёт `budget: null`) |
| `session.usage` | Снимок накопленного использования сессии и отслеживаемого list cost: см. § Reaching a session budget ниже |
| `session.error` | Ошибка во время обработки |
| `span.model_request_start` | Inference модели начался |
| `span.model_request_end` | Inference модели завершился |
| `span.outcome_evaluation_start` / `_ongoing` / `_end` | Прогресс grader для сессий, ориентированных на outcome: см. `shared/managed-agents-outcomes.md` |
| `session.thread_created` | Порождён thread subagent (multiagent), началась консультация advisor (имя thread `anthropic.advisor`), или прогон workflow создал thread (`workflow_run_id` это id прогона, и `null` на любом другом thread): см. `shared/managed-agents-multiagent.md` |
| `session.thread_status_running` / `_idle` / `_rescheduled` / `_terminated` | Переходы статуса thread: в основном видны в multiagent-сессиях, но primary thread сессии с одним агентом также выпускает `_idle` при паузе на бюджете сессии (§ Reaching a session budget). `_idle` несёт `stop_reason`. |
| `agent.thread_message_sent` / `_received` | Сообщение между thread, несёт `to_session_thread_id` / `from_session_thread_id` (multiagent) |
| `workflow_run.created` / `.status_running` / `.status_idle` / `.status_ended` / `.phase_started` / `.phase_ended` / `.error` | Прогон workflow был создан, работает или idle, или закончился (с `result`), или одна из его фаз началась или закончилась, или сервер сообщает об ошибке прогона или старта, который он отказал: см. `shared/managed-agents-multiagent.md` § Dynamic workflows |

Поток также эхом возвращает события, отправленные пользователем (`user.message`, `user.interrupt`, `user.tool_confirmation`, `user.tool_result`, `user.custom_tool_result`, `user.define_outcome`), кроме `user.interrupt`, отправленного пока сессия на паузе на бюджете, который принимается и игнорируется и никогда не появляется (§ Reaching a session budget), и `user.tool_confirmation` для вызова, который закрылся первым.

События превью дельт только для потока (`event_start`, `event_delta`) это единственное исключение из соглашения об именовании `{domain}.{action}`: см. § Live previews ниже; они никогда не появляются в `GET /v1/sessions/{id}/events`.

---

## Live previews

По умолчанию текст ассистента достигает потока как буферизованные события `agent.message`: выпускаются только после того, как запрос модели, который их произвёл, закончился. **Live previews** позволяют рендерить этот текст инкрементально, пока модель ещё генерирует. Буферизованный `agent.message` всегда авторитетная запись; клиент, который игнорирует превью, всё равно получает полный, корректный поток. Формат провода **не** streaming Messages API: тип дельты это `content_delta`, не `content_block_delta`, поэтому код аккумулятора Messages API не переносится без изменений.

**Opt in на соединение потока**, добавив query-параметр `event_deltas[]`, повторённый один раз на каждый тип события для превью. Принятые значения: `agent.message`, `agent.thinking`: любое другое значение возвращает 400, как и запрос с более чем 100 значениями. **Оба stream endpoint его принимают:** поток уровня сессии (`GET /v1/sessions/{id}/events/stream`) и собственный поток каждого session thread (`GET /v1/sessions/{sid}/threads/{tid}/stream`). В shell заключите URL в кавычки или percent-encode скобки как `%5B%5D`: голые `[]` это glob-паттерн.

**Превью ограничены thread.** Соединение превьюирует только thread, который читает. Превью дочернего thread доставляются на потоке этого ребёнка и *никогда* не перекрёстно публикуются на поток уровня сессии, чьи превью остаются ограниченными primary thread. Чтобы смотреть текст subagent, пока модель его генерирует, откройте поток thread этого subagent: см. `shared/managed-agents-multiagent.md`. Запускайте один экземпляр аккумулятора на соединение.

```python
stream = client.beta.sessions.events.stream(
    session_id=session.id,
    event_deltas=["agent.message"],
)
```

Когда начинается превьюируемое событие, поток выпускает `event_start`, несущий `type` и `id` предстоящего события; для `agent.message` за ним следуют события `event_delta`, несущие инкрементальный текст:

```json
{"type": "event_start", "event": {"type": "agent.message", "id": "sevt_01abc..."}}
{"type": "event_delta", "event_id": "sevt_01abc...", "delta": {"type": "content_delta", "index": 0, "content": {"type": "text", "text": "Here is the summary"}}}
```

У `event_start` и `event_delta` нет собственного `id` или `processed_at`: единственный идентификатор, который они несут, это `id` события, которое они превьюируют. Для `agent.thinking` выпускается **только** `event_start` (сигнал «thinking начался»): дельты не следуют, и буферизованный `agent.thinking`, который завершает превью, тоже не несёт содержимое thinking. Это сигнал прогресса, а не носитель содержимого; из него нечего читать.

**Паттерн accumulate-and-reconcile.** Считайте превью черновым буфером, ключуемым по `(event_id, index)`. На `event_start` создайте пустую запись для объявленного `id`. На каждом `event_delta` добавьте `delta.content.text` к `(event_id, delta.index)` и отрендерите накопленный текст. Когда приходит буферизованный `agent.message`, сопоставьте его по `id`, **отбросьте накопленное превью** и отрендерите содержимое сообщения вместо этого. Идентификаторы всегда совпадают: `event_start.event.id`, каждый `event_delta.event_id` и `id` буферизованного события это одно и то же значение. На обычном ходе порядок фиксирован: `session.status_running` -> `span.model_request_start` -> `event_start` -> `event_delta`* -> буферизованный `agent.message` -> `span.model_request_end`. Если ход ошибается или прерывается, буферизованное событие может никогда не прийти, но `span.model_request_end` всё равно приходит: закрывайте любое несогласованное превью, когда видите его. SDK Python/TypeScript/Go поставляют помощник аккумулятора, который это реализует; в других SDK применяйте ручной паттерн к сгенерированным типам событий.

**Две гарантии, на которые опирается паттерн:** конкатенация дельт превью в порядке прибытия, ключуемая по `(event_id, index)`, даёт *префикс* `content[index].text` в буферизованном событии (префикс, не обязательно весь текст: дельты могут сбрасываться под нагрузкой); и соединение выпускает не больше одного `event_start` на `event_id`, с буферизованным событием как последним, что это соединение доставляет для этого `id`.

**Ограничения:**
- **Best effort**: под нагрузкой сервер может сбросить дельты для события; вы получаете непрерывный префикс и затем больше никаких дельт для этого события. Буферизованный `agent.message` всё равно приходит целиком. Никогда не считайте накопленное превью финальным.
- **Нет replay при переподключении**: дельты доставляются только соединению, которое opt in, пока оно открыто; это верно и для потока уровня сессии, и для каждого потока thread. Соединение, открытое после начала запроса модели, не получает дельт для этого уже идущего события. После обрыва следуйте паттерну консолидации в § Reconnecting after a dropped stream: получение истории возвращает любые буферизованные события, выпущенные во время разрыва; пропущенные дельты нельзя запросить снова.
- **Один thread, только текст**: превью покрывают текст ассистента на thread, который читает соединение. Использование инструментов, результаты инструментов, результаты MCP и активность на любом *другом* thread никогда не превьюируются на этом соединении.
- **Никогда не сохраняются**: `event_start` / `event_delta` существуют только на живом потоке SSE, никогда в `GET /v1/sessions/{id}/events` или в истории событий любого thread.

**Устранение неполадок:**

| Что видите | Что это значит |
| --- | --- |
| Буферизованные события, но нет `event_start` / `event_delta` | Это соединение не opt in (`event_deltas[]` на соединение, не на сессию), или ход шёл на другом thread. Перечислите `GET /v1/sessions/{sid}/threads`, чтобы найти, какой работал. |
| 404 на URL потока | Неверный путь или ID, или запрос не несёт managed-agents beta header: endpoints thread gated beta, поэтому без него их нет. Путь thread это `/threads/{tid}/stream`, **не** `/threads/{tid}/events/stream` (которого нет) и не `/events/stream` (только уровень сессии). |
| 400 с именем `event_deltas` | Принимаются только `agent.message` и `agent.thinking`, макс. 100 значений. |

---

## Паттерны руления

Практические паттерны управления сессией через поверхность событий.

### Порядок stream-first

**Открывайте поток до отправки событий.** Поток доставляет только события, которые происходят *после* его открытия: он не воспроизводит текущее состояние или исторические события. Если вы сначала отправляете сообщение, а поток открываете вторым, события, выпущенные до его открытия (включая быстрые переходы статуса), никогда не приходят на этот поток; перечислите события сессии, чтобы их прочитать.

```ts
// Correct - open the stream, then send
const stream = await openStream(sessionId);  // opens SSE connection
await sendMessage(sessionId, text);

// Wrong - events emitted before the stream opens never arrive on it
await sendMessage(sessionId, text);
const stream = await openStream(sessionId);
```

**Для полной истории** используйте `GET /v1/sessions/{id}/events` (постраничный список): поток даёт только живые события с момента соединения и далее.

### Переподключение после оборванного потока

**У потока SSE нет replay.** Если ваше соединение обрывается (таймаут чтения httpx, сбой сети) и вы переподключаетесь, вы получаете только события, выпущенные *после* переподключения. Любые события, выпущенные во время разрыва, теряются из потока.

**Паттерн консолидации:** на каждом (пере)подключении перекройте поток с получением истории и дедуплицируйте по event ID:

```python
def connect_with_consolidation(client, session_id):
    # 1. Open the SSE stream first
    stream = client.beta.sessions.events.stream(session_id=session_id)

    # 2. Fetch history to cover any gap
    history = client.beta.sessions.events.list(
        session_id=session_id,
    )

    # 3. Yield history first, then stream - dedupe by event.id
    seen = set()
    for ev in history:
        if not ev.processed_at:
            continue  # still queued: the stream sends it once it's processed
        seen.add(ev.id)
        yield ev
    for ev in stream:
        if ev.id not in seen:
            seen.add(ev.id)
            yield ev
```

Не запускайте из истории вызов, у которого есть результат или который ваша собственная запись показывает, что вы его запустили, и отвечайте на остальные; с async tools см. `shared/managed-agents-async-tools.md` -> Reconnecting.

### Очередь сообщений

**Не нужно ждать ответа перед отправкой следующего сообщения.** События пользователя ставятся в очередь на сервере и обрабатываются по порядку. Это полезно для чат-мостов, где пользователь быстро шлёт follow-up:

```ts
const stream = await openStream(sessionId);
// All three go into one session; agent processes them in order
await sendMessage(sessionId, "Summarize the README");
await sendMessage(sessionId, "Actually also check the CONTRIBUTING guide");
await sendMessage(sessionId, "And compare the two");
// Read that stream - agent responds to all three as a coherent turn
```

События можно отправлять в Session в любой момент. Не нужно ждать конкретного статуса сессии, чтобы поставить новые события в очередь через `client.beta.sessions.events.send()`. Два исключения: пока вызов ждёт вас (`stop_reason: requires_action`) или сессия на паузе на бюджете (`budget_reached`), принимаются только settle-события: `user.message` там это 400 (с async tools сессия, которая ждёт вас, обычно его принимает: `shared/managed-agents-async-tools.md`). См. § Reaching a session budget.

### Interrupt

Событие `user.interrupt` **прыгает в очереди** (впереди любых ожидающих сообщений пользователя) и принуждает сессию в `idle`. Исключение: пока сессия на паузе на бюджете, interrupt принимается и игнорируется: он никогда не сохраняется и ничего не меняет (§ Reaching a session budget). Используйте это для команд «stop» / «nevermind» / «cancel»:

```ts
await client.beta.sessions.events.send(sessionId, {
  events: [{ type: 'user.interrupt' }],
});
```

Агент останавливается посередине задачи. Он не видит interrupt как сообщение: он просто останавливается. Отправьте follow-up событие `user`, чтобы объяснить, что делать вместо этого. Если outcome активен, interrupt также помечает `span.outcome_evaluation_end.result: "interrupted"` (см. `shared/managed-agents-outcomes.md`), хотя не при паузе на бюджете, где interrupt принимается и игнорируется (см. § Reaching a session budget).

**Прерванный ход заканчивается с `stop_reason: end_turn`**: тем же значением, которое несёт ход, закончившийся сам. Нет stop reason, специфичного для прерывания, поэтому цикл слива не может отличить два по одному только `stop_reason`; отслеживайте, что вы отправили interrupt.

**Против уже `idle` сессии interrupt обычно no-op.** Исключение: сессия на self-hosted environment, чей worker не смог выполнить заявленную работу (например ошибка монтирования memory-store): она сидит `idle` с `stop_reason: requires_action` и без события ошибки, и `user.interrupt` снова ставит работу в очередь для следующей заявки worker (`shared/managed-agents-self-hosted-sandboxes.md` § Memory stores -> Troubleshooting).

**В multiagent-сессии опущение `session_thread_id` прерывает каждый неархивированный thread, включая primary**: это не только primary; с dynamic workflows `shared/managed-agents-multiagent.md` § Dynamic workflows -> Interrupting with runs open говорит, что это делает с прогонами. Передайте `session_thread_id`, чтобы остановить один thread. См. `shared/managed-agents-multiagent.md`.

> **Заметка**: у событий interrupt в текущей реализации могут быть пустые ID. При устранении неполадок используйте timestamp `processed_at` вместе с соседними event ID. (Не применимо к interrupt, отправленному на потолке бюджета: то событие никогда не сохраняется, поэтому нечего искать.)

### Достижение бюджета сессии

Сессия, созданная с бюджетом (см. `shared/managed-agents-core.md` § Session budgets), ставится на паузу вместо перерасхода. Перед каждым запросом к модели платформа проверяет, достиг ли потреблённый list cost потолка, и ставит thread на паузу, если достиг, и сессия переходит в idle с `stop_reason: budget_reached`, а не завершается. На потоке пауза приходит как три события, по порядку:

1. `session.thread_status_idle` с `stop_reason: budget_reached`, для каждого thread, как он ставится на паузу. Когда итоговый запрос thread и пересекает потолок, и заканчивает свой ход, тот thread сообщает `stop_reason: end_turn`, пока сессия всё ещё сообщает `budget_reached`: ориентируйтесь на **уровень сессии** `stop_reason`, а не на уровни thread, чтобы обнаружить паузу.
2. `session.usage`: снимок накопленного использования сессии и отслеживаемого list cost.
3. `session.status_idle` с `stop_reason: budget_reached`. Событие `session.usage` всегда непосредственно предшествует этому idle.

Пока на потолке, сессия принимает **только settle-события** (`user.tool_confirmation`, `user.tool_result`, `user.custom_tool_result`, `user.interrupt`); всё, что начинает новую работу, включая `user.message`, это 400 с названием этого списка. `user.interrupt`, отправленный пока сессия на паузе на бюджете (все threads на паузе на потолке), принимается и игнорируется: он не появляется в списке событий и ничего не меняет. Поднимите или снимите бюджет, чтобы продолжить. Когда один thread ждёт запрос инструмента, а другой на паузе на потолке, `stop_reason` уровня сессии это `requires_action`, не `budget_reached`: разрешение запроса не запускает запрос к модели, поэтому отвечайте как обычно. С открытым прогоном workflow см. `shared/managed-agents-multiagent.md` § Dynamic workflows: interrupt на потолке не завершает ни один прогон (бюджет уже поставил их на паузу), и каждый прогон, который бюджет ставит на паузу, получает `workflow_run.status_idle`, затем `workflow_run.status_running`, когда возобновляется.

**Никакое событие, которое вы отправляете, не возобновляет сессию, поставленную на паузу на потолке.** Вместо этого обновите бюджет сессии: измените его на значение выше потреблённого list cost (выше или ниже старого потолка) или снимите через `"budget": null`. Принятый update автоматически возобновляет поставленную на паузу работу.

**`session.usage`** несёт накопленные итоги токенов сессии, `list_cost` (`{amount, currency}`, округлённый до ближайшего цента), `active_seconds` (пересечение параллельных thread считается один раз: цифра, по которой оценивается стоимость runtime), счётчики `server_tool_use` (`web_search_requests` и `web_fetch_requests`: информационные, сейчас всегда 0, поскольку web fetch не тарифицируется), и эхо `budget` сессии, когда он задан. Он появляется в списке событий и в потоке сессии: читатель потока видит итоговую стоимость работы, которая упёрлась в потолок, без лишнего fetch; собственные потоки дочерних thread его не несут. Те же итоги живут на поле `usage` объекта сессии, и собственный `usage` каждого thread несёт `list_cost` и `active_seconds` на thread, но стоимости на thread **не** суммируются в итог сессии: цифра сессии дополнительно включает время работы сессии, и каждая цифра округляется независимо, поэтому цифра сессии авторитетная. Чтобы принудительно ограничить расход, задайте бюджет, а не опрашивайте usage и прерывайте сессию сами: шлюз платформы работает перед каждым запросом к модели.

### Payload событий

некоторые события несут полезные метаданные помимо самой смены статуса:

`session.status_idle`: включает поле `stop_reason`, которое уточняет, почему сессия остановилась и какое дальнейшее действие требуется от пользователя.
```json
{
  "id": "sevt_456",
  "processed_at": "2026-04-07T04:27:43.197Z",
  "stop_reason": {
    "event_ids": [
      "sevt_123"
    ],
    "type": "requires_action"
  },
  "type": "status_idle"
}
```

`span.model_request_end` содержит поле `model_usage` для учёта стоимости и анализа эффективности:

```json
{
  "type": "span.model_request_end",
  "id": "sevt_456",
  "is_error": false,
  "model_request_start_id": "sevt_123",
  "model_usage": {
    "cache_creation_input_tokens": 0,
    "cache_read_input_tokens": 6656,
    "input_tokens": 3571,
    "output_tokens": 727
  },
  "processed_at": "2026-04-07T04:11:32.189Z"
}
```

**`agent.thread_context_compacted`**: выпускается, когда история разговора была суммаризирована, чтобы вместиться в контекст. Включает `pre_compaction_tokens`, чтобы вы знали, сколько было сжато:

```json
{
  "id": "sevt_abc123",
  "processed_at": "2026-03-24T14:05:15.787Z",
  "type": "agent.thread_context_compacted"
}
```

### Archive и delete

Оставляйте сессии на месте после прогона: это запись отладки пользователя в просмотрщике сессий Console. Archive (`client.beta.sessions.archive(sessionId)`: только для чтения, unarchive нет) или delete (`client.beta.sessions.delete(sessionId)`: навсегда) только когда пользователь явно просит.

> Архивация агента или environment тоже постоянна, и новые сессии не могут на него ссылаться. См. `shared/managed-agents-overview.md` -> Common Pitfalls.
