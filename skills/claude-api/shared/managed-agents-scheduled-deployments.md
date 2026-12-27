# Managed Agents: scheduled deployments

**Scheduled deployment** запускает агента по повторяющемуся cron-расписанию: каждый срабатывающий запуск создаёт сессию автономно. Используйте его для работы с предсказуемой каденцией: ночной triage, еженедельные проверки соответствия, почасовые мониторы.

Требует beta-заголовок `managed-agents-2026-04-01` (SDK ставит его автоматически для вызовов `client.beta.deployments.*` / `client.beta.deployment_runs.*`).

## Создать deployment

Deployment собирает всё, что нужно сессии (агент, environment, опциональные файлы / GitHub / memory stores / vaults) плюс `schedule` и `initial_events`, которые запускают каждый прогон:

- `agent` и `environment_id` обязательны: те же формы, что у `sessions.create` (см. `shared/managed-agents-core.md`). Deployment, нацеленный на окружение **self-hosted**, может присоединять ресурсы `memory_store` (нужен SDK-воркер: `shared/managed-agents-self-hosted-sandboxes.md` § Memory stores); ресурсам `file` и `github_repository` нужно облачное окружение. Форма deployment в Console не предлагает memory stores для self-hosted окружений: присоединяйте их через API/SDK.
- `initial_events` должен содержать хотя бы одно стартовое событие: `user.message` **или** `user.define_outcome`. Тот же default, что у сессий: запланированный прогон, чья работа это один deliverable (еженедельный отчёт, файл находок проверки соответствия, датасет), начинается с `user.define_outcome` плюс черновой стартовый рубрикатор (`shared/managed-agents-outcomes.md`); используйте `user.message`, когда прогон разговорный или не имеет проверяемого вывода. Прогон, чья работа это изменение записей во внешних системах (подача, эскалация или закрытие тикетов) тоже начинается с `user.message`, поскольку нет артефакта, который грейдер мог бы оценить; прогон, который производит отчёт, датасет или PR, сохраняет outcome, даже если затем шлёт его почтой или публикует. (`initial_events` deployment также принимает `system.message`, которого сессия не принимает.)
- `schedule` принимает cron `expression` и IANA `timezone`. Максимальная гранулярность минутная.
- `async_tools` (задайте на новых deployments): `{type: "enabled"}` даёт сессии каждого прогона async tools (`shared/managed-agents-async-tools.md`), которые меняют, как клиент отвечает на вызовы.

```bash
curl -fsSL https://api.anthropic.com/v1/deployments \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -H "content-type: application/json" \
  -d @- <<EOF
{
  "name": "Weekly compliance scan",
  "agent": "$AGENT_ID",
  "environment_id": "$ENVIRONMENT_ID",
  "async_tools": {"type": "enabled"},
  "initial_events": [
    {"type": "user.message", "content": [{"type": "text", "text": "Run the weekly compliance scan."}]}
  ],
  "schedule": {
    "type": "cron",
    "expression": "0 20 * * 5",
    "timezone": "America/New_York"
  }
}
EOF
```

```python
deployment = client.beta.deployments.create(
    name="Weekly compliance scan",
    agent=agent.id,
    environment_id=environment.id,
    async_tools={"type": "enabled"},
    initial_events=[
        {
            "type": "user.message",
            "content": [{"type": "text", "text": "Run the weekly compliance scan."}],
        },
    ],
    schedule={
        "type": "cron",
        "expression": "0 20 * * 5",
        "timezone": "America/New_York",
    },
)
```

Ответ это объект deployment (префикс ID `depl_`). Проверьте `schedule.upcoming_runs_at`, времена следующих срабатываний, чтобы подтвердить, что расписание разобралось так, как вы задумали:

```json
{
  "id": "depl_01xyz",
  "status": "active",
  "paused_reason": null,
  "schedule": {
    "type": "cron",
    "expression": "0 20 * * 5",
    "timezone": "America/New_York",
    "last_run_at": null,
    "upcoming_runs_at": ["2026-05-09T00:00:00Z", "2026-05-16T00:00:00Z", "2026-05-23T00:00:00Z"]
  }
}
```

`upcoming_runs_at` отражает точное сконфигурированное расписание, но **исполнение дрожит, чтобы распределить нагрузку: до 15% интервала между прогонами, с полом 5 секунд и потолком 9 минут.** Поэтому почасовой deployment может сработать до 9 минут позже; не стройте downstream-дедлайн, который предполагает перечисленную метку времени. Максимум **1000 scheduled deployments на организацию** (для большего свяжитесь с поддержкой Anthropic).

### Семантика cron и часового пояса

- **Выражение:** стандартный POSIX cron (`minute hour day-of-month month day-of-week`).
- **Часовой пояс:** идентификатор IANA (например `"America/Los_Angeles"`).
- **DST:** буквальное совпадение по стенным часам: `"0 20 * * *"` в `America/New_York` срабатывает в 20:00 местного времени независимо от EST/EDT.

> Предупреждение: **край DST:** стенные времена, которых нет в день перевода вперёд (например 2AM), **пропускаются**; времена, которые случаются дважды в день перевода назад, **срабатывают дважды**. Планируйте вне местного окна 1-3AM или используйте UTC, когда пропущенные или дублирующие исполнения неприемлемы.

## Бюджеты deployment

Deployment принимает тот же объект `budget`, что и сессия (`{type: "limit", max_list_cost: {amount, currency}}`: строка центов в минорных единицах, только `USD`; см. `shared/managed-agents-core.md` § Session budgets). Потолок **копируется на каждую сессию в момент срабатывания**, и та сессия затем ведёт себя точно как любая сессия с бюджетом.

Семантика обновления бюджета deployment отличается от сессии:

- `budget` принимается на **create и update**: он не create-only.
- `budget: null` на update **очищает** его, и очищенный бюджет **можно снова добавить позже**: односторонней двери нет.
- Изменение применяется **со следующей сработавшей сессии**: уже выполняющиеся сессии сохраняют потолок, с которым их создали (меняйте их через их собственный session update).

## Прогоны deployment

Каждая попытка запуска, успешная или нет, пишет запись **deployment run** (префикс `drun_`), поэтому вы можете аудитить неудачи независимо от жизненного цикла сессии. Успешный прогон несёт созданный `session_id`; следуйте той сессии через поток событий (`shared/managed-agents-events.md`) или webhooks (`shared/managed-agents-webhooks.md`) как обычно. Когда прогон срабатывает, клиент не присоединён, поэтому отвечайте на вызовы, которые ставятся на паузу для одобрения (`auto` без решения или `always_ask`, default MCP), из обработчика webhook `session.status_idled`, иначе прогон ждёт бесконечно. С async tools тот webhook может не сработать для такого вызова, поэтому также перечислите события сессий `running` (`shared/managed-agents-async-tools.md`). Неудачный прогон несёт `error`, чей `type` объясняет, почему создание сессии было отвергнуто.

```python
# All runs for a deployment
for run in client.beta.deployment_runs.list(deployment_id=deployment.id):
    print(run.created_at, run.session_id or run.error.type)

# Failures only
for run in client.beta.deployment_runs.list(deployment_id=deployment.id, has_error=True):
    print(run.created_at, run.error.type, run.error.message)
```

```typescript
for await (const run of client.beta.deploymentRuns.list({
  deployment_id: deployment.id,
  has_error: true,
})) {
  console.log(run.created_at, run.error?.type, run.error?.message);
}
```

Сырой HTTP: `GET /v1/deployment_runs?deployment_id=...&has_error=true`. Чтобы получить один прогон по ID, `GET /v1/deployment_runs/{deployment_run_id}` (SDK: `client.beta.deployment_runs.retrieve(run_id)`): событие webhook `deployment_run.*` несёт ID прогона как свой `data.deployment_run_id`.

Неудачный прогон выглядит так:

```json
{
  "type": "deployment_run",
  "id": "drun_01abc124",
  "deployment_id": "depl_01xyz",
  "trigger_context": { "type": "schedule", "scheduled_at": "2026-05-09T00:00:00Z" },
  "session_id": null,
  "error": { "type": "environment_archived_error", "message": "environment `env_01abc` is archived" },
  "agent": { "type": "agent", "id": "agent_01ghi789", "version": 3 },
  "created_at": "2026-05-09T00:00:01Z"
}
```

Типы ошибок включают `environment_archived_error`, `agent_archived_error`, `vault_not_found_error`, `vault_archived_error`, `session_rate_limited_error` и `unknown_error`.

Исход каждого **запланированного** прогона (started/succeeded/failed) и каждое изменение жизненного цикла deployment (created/updated/paused/unpaused/archived/deleted) также доставляется как событие webhook: см. `shared/managed-agents-webhooks.md` для типов событий `deployment.*` и `deployment_run.*`, чтобы реагировать без polling. Ручные прогоны **не** выпускают события webhook `deployment_run.*`.

## Жизненный цикл: pause / unpause / archive

| Операция | SDK | Эффект |
|---|---|---|
| Pause | `client.beta.deployments.pause(id)` | Подавляет запланированные запуски впредь. Уже выполняющиеся сессии продолжаются. **Ручные прогоны всё ещё разрешены, пока на паузе.** Задаёт `paused_reason: {"type": "manual"}`. |
| Unpause | `client.beta.deployments.unpause(id)` | Возобновляет со следующего запланированного вхождения. **Пропущенные запуски не догоняются.** Очищает `paused_reason`. |
| Archive | `client.beta.deployments.archive(id)` | **Терминально**: расписание останавливается, и deployment больше нельзя изменить. Для обратимого используйте pause. |

Сырой HTTP: `POST /v1/deployments/{deployment_id}/pause` (аналогично `/unpause`, `/archive`).

### Поведение при неудаче

- **Rate-limited:** сразу записывается как прогон `session_rate_limited_error`, **без retry**: расписание просто пробует снова на следующем вхождении. (Rate limits на вызовы API *внутри* сессии обрабатывает сама сессия.)
- **Архивный субагент:** следующий запуск записывает неудачный прогон с `agent_archived_error` и ставит deployment на паузу. Уберите или замените субагента, когда обновляете агента, затем обновите deployment с тем же ID агента в `agent`, чтобы перевести его на последнюю версию агента (deployment сохраняет свою версию даже когда агент меняется), затем снимите с паузы.
- **Другие неустранимые ошибки создания сессии** (например `environment_archived_error`, `vault_archived_error`, `vault_not_found_error`): запуск записывает неудачный прогон и **ставит deployment на паузу**; `paused_reason.error.type` зеркалит `error.type` прогона. Исправьте упомянутый ресурс или обновите deployment, чтобы использовать другой, затем снимите с паузы.
- **Async tools:** прогон, который не может их иметь, падает с `session_creation_rejected_error`, и deployment не ставится на паузу. Если прогоны продолжают так падать, обновите deployment с `async_tools: {type: "disabled"}`.
- **Агент архивирован:** deployment автоматически **архивируется** (терминально) в той же операции. **Агент удалён:** следующий запланированный запуск обнаруживает отсутствующего агента и тогда архивирует deployment. В любом случае запись deployment run не пишется, и дальнейшие сессии не создаются.

## Ручные прогоны

`POST /v1/deployments/{deployment_id}/run` (SDK: `client.beta.deployments.run(id)`) сразу создаёт сессию и пишет прогон с `trigger_context.type: "manual"`. Используйте его, чтобы **протестировать deployment до фиксации расписания**, и помните, что он работает даже пока deployment на паузе.
