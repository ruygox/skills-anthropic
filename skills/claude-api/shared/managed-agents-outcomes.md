# Managed Agents: outcomes

**Outcome** поднимает сессию с *разговора* на *работу*: вы формулируете, как выглядит «готово», и harness запускает цикл iterate -> grade -> revise, пока артефакт не соответствует рубрике, не достигнут `max_iterations` или работа не прервана. Отдельный **grader** (независимое окно контекста) оценивает каждую итерацию против вашей рубрики и возвращает пробелы по критериям агенту.

SDK автоматически ставит beta-заголовок `managed-agents-2026-04-01` на все вызовы `client.beta.sessions.*`; для outcomes дополнительный заголовок не нужен.

**Умолчание codegen:** при генерации клиентского кода Managed Agents для сессии, чья работа это один deliverable (артефакт, отчёт, PR, датасет), запускайте сессию через `user.define_outcome`, а не `user.message`: набросайте стартовую рубрику из описания задачи и пометьте её для настройки пользователем. Используйте обычный `user.message` для разговорных сессий и для агентов, которые отвечают на поток вопросов или запросов (Q&A, поддержка, solver): нет outcome на каждый ответ, и нет checker-агентов или цикла повторной проверки на клиенте, как бы ни важна была точность (для точности и для детерминированных проверок, которые уместны, см. абзац «Not for one question at a time» близко к началу `shared/managed-agents-multiagent.md`). Запрос, который становится своим deliverable (PR на issue), всё ещё получает outcome в своей сессии; ответ или короткий ответ не получает. Сессия или scheduled-прогон, чья работа это изменение записей во внешних системах (создание, эскалация или закрытие тикетов), тоже запускается через `user.message`; тот, кто производит артефакт вроде отчёта, датасета или PR, сохраняет outcome, даже если затем отправляет этот артефакт письмом или публикацией. Если делает и то и другое, решает артефакт.

---

## Событие `user.define_outcome`

Outcomes не поле на `sessions.create()`. Вы создаёте обычную сессию, затем отправляете событие `user.define_outcome`. Агент начинает работу по получении: **не отправляйте также `user.message`**, чтобы его запустить. (Одно исключение: outcome, сформулированный обобщённо, например «fixes the reported bug», нуждается в самом bug report. Отправьте `user.message` первым и outcome вторым, в одном массиве `initial_events`.)

Можно свернуть оба вызова в один, передав один `user.define_outcome` в массиве `initial_events` сессии: то же событие, те же правила, один round trip (см. `shared/managed-agents-core.md` -> Seeding a session with `initial_events`). Больше одного `user.define_outcome` в этом массиве, или один без `rubric`, отвергает весь create с 400.

```python
session = client.beta.sessions.create(
    agent=AGENT_ID,
    environment_id=ENVIRONMENT_ID,
    async_tools={"type": "enabled"},
    title="Financial analysis on Costco",
)

client.beta.sessions.events.send(
    session_id=session.id,
    events=[
        {
            "type": "user.define_outcome",
            "description": "Build a DCF model for Costco in .xlsx",
            "rubric": {"type": "text", "content": RUBRIC_MD},
            # or: "rubric": {"type": "file", "file_id": rubric.id}
            "max_iterations": 5,  # optional; default 3, max 20
        }
    ],
)
```

| Поле | Тип | Заметки |
|---|---|---|
| `type` | `"user.define_outcome"` | |
| `description` | string | Задача. К этому агент работает: отдельный `user.message` не нужен. |
| `rubric` | `{type: "text", content}` \| `{type: "file", file_id}` | **Required.** Markdown с явными, независимо оцениваемыми критериями. Загрузите один раз через `client.files.upload(...)`, чтобы переиспользовать между сессиями. |
| `max_iterations` | int | Необязательно. По умолчанию **3**, макс. **20**. |

Событие эхом возвращается на потоке с назначенным сервером `outcome_id` и `processed_at`.

> **Написание рубрик.** Используйте явные, оцениваемые критерии («CSV has a numeric `price` column»), не ощущения («data looks good»): grader оценивает каждый критерий независимо, поэтому расплывчатые критерии дают шумные циклы. Если рубрики нет, пусть Claude проанализирует известный хороший артефакт и превратит этот анализ в рубрику. При генерации кода для пользователя, который не дал рубрику, набросайте её сами из описания задачи: 5-10 конкретных критериев, покрывающих формат артефакта, требуемое содержимое и нижнюю планку качества, и прокомментируйте её как стартовую рубрику для настройки; никогда не опускайте outcome, потому что рубрику вам не передали.

---

## События, специфичные для outcome

Они появляются на стандартном потоке событий (`sessions.events.stream` / `.list`) рядом с обычными событиями `agent.*` / `session.*`.

| Событие | Ключевое в payload | Смысл |
|---|---|---|
| `span.outcome_evaluation_start` | `outcome_id`, `iteration` (0-indexed) | Grader начал оценивать итерацию *N*. |
| `span.outcome_evaluation_ongoing` | `outcome_id` | Heartbeat, пока grader работает. Рассуждение grader непрозрачно: вы видите, *что* он работает, не *о чём* думает. |
| `span.outcome_evaluation_end` | `outcome_evaluation_start_id`, `outcome_id`, `iteration`, `result`, `explanation`, `usage` | Grader закончил одну итерацию. `result` определяет, что дальше (таблица ниже). |

### `span.outcome_evaluation_end.result`

| `result` | Дальше |
|---|---|
| `satisfied` | Сессия -> `idle`. Терминальный для этого outcome. |
| `needs_revision` | Агент начинает другую итерацию. |
| `max_iterations_reached` | Больше циклов grader нет. Агент может выполнить одну финальную правку, затем сессия -> `idle`. |
| `failed` | Сессия -> `idle`. Рубрика фундаментально не соответствует задаче (например description и rubric противоречат). |
| `interrupted` | Выпускается всякий раз, когда приходит `user.interrupt`, пока outcome активен, **даже если оценка ещё не началась**. В этом случае `outcome_evaluation_start_id` это пустая строка, а не event ID, поэтому не используйте его как ключ поиска без проверки. (Кроме interrupt, отправленного пока сессия на паузе на бюджете, который принимается и игнорируется: см. `shared/managed-agents-events.md` § Reaching a session budget.) |

```json
{
  "type": "span.outcome_evaluation_end",
  "id": "sevt_01jkl...",
  "outcome_evaluation_start_id": "sevt_01def...",
  "outcome_id": "outc_01a...",
  "result": "satisfied",
  "explanation": "All 12 criteria met: revenue projections use 5 years of historical data, ...",
  "iteration": 0,
  "usage": { "input_tokens": 2400, "output_tokens": 350, "cache_creation_input_tokens": 0, "cache_read_input_tokens": 1800 },
  "processed_at": "2026-03-25T14:03:00Z"
}
```

---

## Проверка статуса и получение deliverables

**Статус**: либо смотрите поток на `span.outcome_evaluation_end`, либо опрашивайте сессию и читайте `outcome_evaluations`:

```python
session = client.beta.sessions.retrieve(session.id)
for ev in session.outcome_evaluations:
    print(f"{ev.outcome_id}: {ev.result}")  # outc_01a...: satisfied
```

**Deliverables**: агент пишет в `/mnt/session/outputs/` (не на self-hosted sandboxes, у которых нет такого каталога). Когда idle, получите через Files API с `scope_id=session.id`. Это тот же механизм session-outputs, задокументированный в `shared/managed-agents-environments.md` -> Session outputs (включая заголовок `managed-agents-2026-04-01`, который нужен `files.list` для `scope_id`).

---

## Правила взаимодействия и подводные камни

- **Один outcome за раз.** Цепляйте, отправляя следующий `user.define_outcome` только после терминального `span.outcome_evaluation_end` предыдущего (`satisfied` / `max_iterations_reached` / `failed` / `interrupted`). Сессия сохраняет историю через цепочку outcomes.
- **Руление разрешено, но необязательно.** Вы *можете* отправлять события `user.message` посередине outcome, чтобы подтолкнуть направление, но агент уже знает, что нужно продолжать работу до терминала: не отправляйте промпты «keep going». (Исключения: сессия, которая ждёт вас (`stop_reason: requires_action`) или поставлена на паузу на бюджете (`budget_reached`), принимает только settle-события: рулящий `user.message` или цепочный `user.define_outcome` там это 400; с async tools (`shared/managed-agents-async-tools.md`) рулящий `user.message` обычно принимается на `requires_action`. См. `shared/managed-agents-events.md` § Reaching a session budget.)
- **`user.interrupt` ставит текущий outcome на паузу**: помечает `result: "interrupted"` и оставляет сессию `idle`, готовую к новому outcome или разговорному ходу. (Исключение: отправленный пока сессия на паузе на бюджете, interrupt принимается и игнорируется, и outcome остаётся активным: см. `shared/managed-agents-events.md` § Reaching a session budget.)
- **После терминала сессию можно переиспользовать**: продолжайте разговором или определите новый outcome.
- **Outcome != поле session-create.** Не кладите `outcome`, `rubric` или `description` на `sessions.create()`: outcomes всегда отправляются как событие `user.define_outcome`.
- **Шлюз idle-break не меняется.** В цикле слива продолжайте использовать `event.type === 'session.status_idle' && event.stop_reason?.type !== 'requires_action'`: **не** ставьте шлюз только на `span.outcome_evaluation_end` (на `needs_revision` сессия продолжает работать). См. `shared/managed-agents-client-patterns.md` Pattern 5.

Для форм сырого HTTP и bindings SDK по языкам помимо Python получите `https://platform.claude.com/docs/en/managed-agents/define-outcomes.md` (см. `shared/live-sources.md`).
