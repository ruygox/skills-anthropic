# Managed Agents: webhooks

Anthropic может POSTit на ваш HTTPS endpoint, когда ресурс Managed Agents меняет состояние: альтернатива удержанию потока SSE или polling. Payload **тонкие** (только тип события + ID ресурсов); по получении получите ресурс для текущего состояния. Каждая доставка подписана HMAC.

> **Направление важно.** Эта страница покрывает уведомления *Anthropic -> вы* о состоянии session/vault. Она **не** покрывает webhooks *сторонний -> вы*, которые *запускают* сессию (например обработчик GitHub push, который вызывает `sessions.create()`): это обычный прикладной код на вашей стороне без wire format, специфичного для Anthropic.

---

## Регистрация endpoint (только Console)

Console -> **Manage -> Webhooks**. Пока нет программного API управления endpoint. Ротация секрета поддерживается с той же страницы.

| Поле | Ограничение |
|---|---|
| URL | HTTPS на порту 443, публично разрешаемое имя хоста |
| Event types | Подписка по `data.type`: endpoint получает только типы, на которые подписан |
| Signing secret | С префиксом `whsec_`, 32 байта, **показывается один раз при создании**: сохраните его |

---

## Проверка подписи

Каждая доставка несёт заголовки `webhook-id`, `webhook-timestamp` и `webhook-signature`. **Используйте `client.beta.webhooks.unwrap()` SDK**: он проверяет подпись, отвергает payload старше ~5 минут и возвращает разобранное событие. Он читает секрет `whsec_` из `ANTHROPIC_WEBHOOK_SIGNING_KEY`. Передайте заголовки нетронутыми; не пишите проверку вручную против одного заголовка `X-Webhook-Signature`, это не формат провода.

```python
import anthropic
from flask import Flask, request

client = anthropic.Anthropic()  # reads ANTHROPIC_WEBHOOK_SIGNING_KEY from env
app = Flask(__name__)


@app.route("/webhook", methods=["POST"])
def webhook():
    try:
        event = client.beta.webhooks.unwrap(
            request.get_data(as_text=True),
            headers=dict(request.headers),
        )
    except Exception:
        return "invalid signature", 400

    if event.id in seen_event_ids:  # dedupe retries - id is per-event, not per-delivery
        return "", 204
    seen_event_ids.add(event.id)

    data = event.data
    match data.type:
        case "session.status_idled":
            session = client.beta.sessions.retrieve(data.session_id)
            notify_user(session)
        case "vault_credential.refresh_failed":
            alert_oncall(data.vault_credential_id)

    return "", 204
```

Передайте **сырое тело запроса** в `unwrap()`: фреймворки, которые заново сериализуют JSON (Express `.json()`, Flask `.get_json()`), меняют байты и ломают MAC. Для других языков найдите binding `beta.webhooks.unwrap` в `{lang}/managed-agents/README.md` или репозитории SDK (`shared/live-sources.md`); не пишите проверку вручную.

---

## Оболочка payload

```json
{
  "type": "event",
  "id": "whe_9d5c1f7e...",
  "created_at": "2026-03-18T14:05:22Z",
  "data": {
    "type": "session.status_idled",
    "id": "session_01XYZ...",
    "session_id": "session_01XYZ...",
    "organization_id": "8a3d2f1e-...",
    "workspace_id": "c7b0e4d9-..."
  }
}
```

Ветвитесь по `data.type`, получите ресурс по ID, названному для него, например `data.session_id` (`data.id` устарел), верните любой **2xx**, чтобы подтвердить. `created_at` это когда *событие произошло*, не когда была попытка доставки: заголовок `webhook-timestamp` это часы попытки (см. Delivery behavior).

Верхнеуровневый `id` это то же значение, что заголовок `webhook-id`, и он на *событие*, не на доставку: каждый повтор несёт его без изменений. Дедуплицируйте по нему.

---

## Поддерживаемые значения `data.type`

| `data.type` | Срабатывает когда |
|---|---|
| `session.status_run_started` | Запущено выполнение агента (каждый переход в `running`) |
| `session.status_idled` | Агент ждёт ввода (одобрение инструмента, результат custom tool или следующее сообщение) или поставлен на паузу на бюджете сессии. Payload webhook тонкий: перечислите события сессии и проверьте `stop_reason` последнего события `session.status_idle` (у самого объекта сессии нет поля `stop_reason`): если это `budget_reached`, дальнейшие события `user.message` возвращают 400, и только изменение/снятие бюджета возобновляет сессию (`shared/managed-agents-core.md` § Session budgets). С async tools это может не сработать для вызова, который ждёт вас (`shared/managed-agents-async-tools.md`) |
| `session.budget_reached` | Сессия достигла бюджета и встала на паузу. Срабатывает не больше одного раза для каждого значения бюджета |
| `session.status_rescheduled` | Произошла временная ошибка; сессия повторяет автоматически |
| `session.status_terminated` | Сессия закончилась: **по завершении или по ошибке**, не только по ошибке |
| `session.thread_created` | Multiagent: координатор открыл новый thread subagent, или advisor сессии консультируется (`shared/managed-agents-multiagent.md` -> Advisor) |
| `session.thread_idled` | Только дочерние threads: thread subagent ждёт ввода или поставлен на паузу, потому что сессия достигла потолка бюджета. Когда вся сессия ставится на паузу на потолке, также срабатывает webhook `session.status_idled`, и событие потока `session.status_idle` несёт `stop_reason: budget_reached`, если другой thread не ждёт запрос инструмента, что важнее потолка на уровне сессии (`shared/managed-agents-core.md` § Session budgets). |
| `session.thread_terminated` | Thread закончился: ребёнок завершил работу, или thread был архивирован. **Только дочерние threads**; конец primary thread проявляется как `session.status_terminated` |
| `session.outcome_evaluation_ended` | Outcome grader закончил одну итерацию |
| `session.updated` | Изменились свойства сессии (имя, конфигурация) |
| `session.deleted` | Сессия навсегда удалена: не осталось объекта для fetch; считайте само событие финальным |
| `vault.archived` | Vault архивирован |
| `vault.created` | Vault создан |
| `vault.deleted` | Vault удалён: также срабатывает `vault_credential.deleted` на каждый подлежащий credential. Не осталось объекта для fetch; считайте само событие финальным |
| `vault_credential.archived` | Credential архивирован, напрямую или через архивацию vault |
| `vault_credential.created` | Vault credential создан |
| `vault_credential.deleted` | Credential удалён, напрямую или через удаление vault. Не осталось объекта для fetch; считайте само событие финальным |
| `vault_credential.refresh_failed` | MCP OAuth vault credential не удалось обновить |
| `agent.created` | Агент создан |
| `agent.updated` | Опубликована новая версия агента. Updates, которые не создают новую версию, это **не** запускают. |
| `agent.archived` | Агент архивирован |
| `agent.deleted` | Агент навсегда удалён: не осталось объекта для fetch; считайте само событие финальным |
| `deployment.created` | Scheduled deployment создан |
| `deployment.updated` | Изменились свойства deployment (например отредактировано расписание) |
| `deployment.paused` | Deployment поставлен на паузу: по запросу или автоматически, когда scheduled-прогон не удался с **неисправимой** ошибкой (архивированный subagent, архивированный или отсутствующий environment). Восстановимые сбои, включая rate limits, **не** ставят на паузу автоматически. |
| `deployment.unpaused` | Deployment снят с паузы; расписание возобновляется |
| `deployment.archived` | Deployment архивирован: напрямую или в результате архивации/удаления агента |
| `deployment.deleted` | Deployment навсегда удалён: не осталось объекта для fetch; считайте само событие финальным |
| `deployment_run.started` | Начался **scheduled** прогон. Ручные прогоны **не** выпускают события `deployment_run.*`. |
| `deployment_run.succeeded` | Scheduled-прогон создал свою сессию. Тот же `data.deployment_run_id`, что у события `.started` прогона: получите deployment run для его `session_id`, затем подпишитесь на события сессии, чтобы следить за работой. |
| `deployment_run.failed` | Scheduled-прогон не создал сессию. Тот же `data.deployment_run_id`, что у события `.started` прогона: получите deployment run для `error.type` / `error.message`. |
| `environment.created` | Environment создан |
| `environment.updated` | Environment обновлён с хотя бы одним изменённым полем. No-op update ничего не выпускает. |
| `environment.archived` | Environment архивирован. Повторная архивация уже архивированного environment ничего не выпускает. |
| `environment.deleted` | Environment удалён, включая удаление уже архивированного. Не осталось объекта для fetch; считайте само событие финальным |
| `memory_store.created` | Memory store создан: вами, или процессом под управлением Anthropic, который клонирует один из ваших stores |
| `memory_store.archived` | Memory store архивирован. Повторная архивация уже архивированного store ничего не выпускает. |
| `memory_store.deleted` | Memory store удалён, включая удаление уже архивированного. Каскадно удаляет его memories и versions **без** событий на memory: это единственное событие и есть сигнал. Не осталось объекта для fetch; считайте его финальным |

> **Намеренно нет `memory_store.updated`.** Отдельные memories и memory versions вообще не выпускают webhook-событий, и self-hosted work items environment тоже. Если нужен учёт изменений на memory, опрашивайте endpoints memory-versions (`shared/managed-agents-memory.md`).

> Это значения webhook `data.type`: отдельное пространство имён от типов событий SSE (`session.status_idle`, `span.outcome_evaluation_end` и т.д. в `shared/managed-agents-events.md`). Не переиспользуйте константы SSE в обработчиках webhook.

---

## Поведение доставки и подводные камни

- **Дубликаты.** Endpoint может получить одно и то же событие больше одного раза; каждая попытка несёт тот же верхнеуровневый `event.id` (= заголовок `webhook-id`). Дедуплицируйте по нему.
- **Область подписки.** Событие достигает только endpoints, подписанных на его тип **в момент выпуска**. Событие, выпущенное, пока ничего не было подписано, никогда не доставляется, и подписка позже не заполняет задним числом: подпишитесь до того, как тип понадобится.
- **Нет гарантии порядка.** События не доставляются в порядке возникновения: `session.status_idled` может прийти раньше `session.outcome_evaluation_ended`, и `.deleted` может прийти раньше `.archived` для того же ресурса. **Ведите состояние из ресурса, который получаете, а не из порядка прибытия.**
- **Повторы: до трёх попыток** на endpoint на событие, с джиттерированным exponential backoff между 5 и 120 секундами. Ответ, который запускает auto-disable, никогда не повторяется. **После неудачи последней попытки событие отбрасывается**: не ставится в очередь, и без сигнала, что оно потеряно. Webhooks не долговечный лог: если нужно наблюдать каждый переход, сверкайте перечислением или fetch ресурса.
- **`webhook-timestamp` перештампуется на каждой попытке**, поэтому повторы не проваливают пятиминутную проверку свежести SDK. Он отмечает *попытку доставки*; используйте `created_at` payload для того, когда событие произошло.
- **Auto-disable: три триггера**, каждый задаёт `disabled_reason`, все обратимы из Console (события, выпущенные пока отключено, **не** воспроизводятся):
  - Ответ `3xx`. Редиректы никогда не следуются; отключает сразу, на первой попытке. Причина: `auto-disabled: endpoint URL returned a redirect (3xx)`.
  - URL разрешается в непубличный IP в момент соединения. Отключает сразу. Причина: `auto-disabled: endpoint URL resolved to an invalid address`.
  - Непрерывный сбой на длительный период. Причина: `auto-disabled after sustained delivery failures`. **Триггер это длительность, не счётчик доставок**: один `2xx` сбрасывает окно, поэтому одно нестабильное событие не может отключить endpoint.
- **Тонкий payload намеренный.** Не ожидайте `stop_reason` (перечислите события сессии для этого: у объекта сессии нет поля `stop_reason`), `outcome_evaluations`, секреты credential и т.д. в теле webhook: получите ресурс.
