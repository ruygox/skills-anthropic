# Managed Agents: типичные клиентские паттерны

Паттерны, которые вы напишете на стороне клиента, управляя сессией Managed Agent, основанные на рабочих примерах SDK.

Примеры кода на TypeScript: другие языки следуют той же форме; см. `{lang}/managed-agents/README.md` (cURL: `curl/managed-agents.md`) для эквивалентов.

---

## 1. Переподключение потока без потерь

**Проблема:** у SSE нет replay. Если соединение обрывается посередине сессии, наивное переподключение открывает поток с «сейчас», и вы тихо пропускаете каждое событие, выпущенное между ними.

**Решение:** при переподключении получите полную историю событий через `events.list()` *до* потребления живого потока и дедуплицируйте по event ID, пока живой поток догоняет.

```ts
const seenEventIds = new Set<string>()
const stream = await client.beta.sessions.events.stream(session.id)

// Stream is now open and buffering server-side. Read history first.
for await (const event of client.beta.sessions.events.list(session.id)) {
  if (!event.processed_at) continue // still queued: the stream sends it once it's processed
  seenEventIds.add(event.id)
  handle(event)
}

// Tail the live stream. Dedupe only gates handle() - terminal checks must run
// even for already-seen events, or a terminal event that was in the history
// response gets skipped by `continue` and the loop never exits.
for await (const event of stream) {
  if (!('id' in event)) continue // live previews have no id
  if (!seenEventIds.has(event.id)) {
    seenEventIds.add(event.id)
    handle(event)
  }
  if (event.type === 'session.status_terminated') break
  if (event.type === 'session.status_idle' && event.stop_reason.type !== 'requires_action') break
}
```

Запускайте это снова всякий раз, когда поток бросает или заканчивается до одного из двух break: сервер может завершить тихий поток без ошибки. Статус сессии `idle` сам по себе не означает, что ход закончен, поэтому ориентируйтесь на `stop_reason` последнего idle-события. Не запускайте из истории вызов, у которого есть результат или который ваша собственная запись показывает, что вы его запустили, и отвечайте на остальные; с async tools см. `shared/managed-agents-async-tools.md` -> Reconnecting.

---

## 2. `processed_at`: в очереди vs обработано

Каждое событие в потоке несёт `processed_at` (ISO 8601), устанавливаемый, когда событие заканчивает обработку. Для событий, отправленных клиентом (`user.message`, `user.interrupt`), оно `null`, пока событие в очереди за более ранними, и заполняется, когда агент его обрабатывает, поэтому одно и то же событие появляется в потоке дважды: один раз с `null` и один раз с timestamp. (Исключение: `user.interrupt`, отправленный пока сессия на паузе на бюджете, принимается и игнорируется: он никогда не появляется вообще; см. `shared/managed-agents-events.md` § Reaching a session budget.)

**Три типа событий пропускают фазу очереди:** `user.define_outcome`, `user.custom_tool_result` и `user.tool_result` обрабатываются при получении и эхом возвращаются с уже заполненным `processed_at`. UI «pending -> acknowledged», который предполагает «первое появление всегда `null`», для них никогда не очистится: считайте заполненный `processed_at` при первом появлении немедленно acknowledged.

```ts
for await (const event of stream) {
  if (event.type === 'user.message') {
    if (event.processed_at == null) onQueued(event.id)
    else onProcessed(event.id, event.processed_at)
  }
}
```

Используйте это, чтобы вести состояние UI pending -> acknowledged для всего, что вы отправляете. Как вы сопоставляете локально отрисованное optimistic-сообщение с назначенным сервером `event.id`, зависит от приложения (обычно через возвращаемое значение `events.send()` или порядок FIFO).

---

## 3. Прервать работающую сессию

Отправьте `user.interrupt` как обычное событие. Сессия продолжает работать, пока не достигнет безопасной границы, затем переходит в idle.

```ts
await client.beta.sessions.events.send(session.id, {
  events: [{ type: 'user.interrupt' }],
})

// Drain until the session is truly done - see Pattern 5 for the full gate.
for await (const event of stream) {
  if (event.type === 'session.status_terminated') break
  if (
    event.type === 'session.status_idle' &&
    event.stop_reason.type !== 'requires_action'
  ) break
}
```

Справка: `interrupt.ts`: отправляет interrupt в момент, когда видит `span.model_request_start`, сливает до idle, затем проверяет через `sessions.retrieve()`.

---

## 4. Round-trip `tool_confirmation`

Когда вызов оценивается как `ask` (у инструмента `permission_policy: { type: 'always_ask' }`, или у него `{ type: 'auto' }` и сервер не пришёл к решению), событие `agent.tool_use` / `agent.mcp_tool_use` / `agent.custom_tool_use` несёт `evaluated_permission === 'ask'`, и сессия переходит в idle, ожидая решения (с async tools ждёт только вызов, и idle может не прийти: `shared/managed-agents-async-tools.md`). Ответьте `user.tool_confirmation`.

```ts
for await (const event of stream) {
  if (
    (event.type === 'agent.tool_use' || event.type === 'agent.mcp_tool_use' || event.type === 'agent.custom_tool_use') &&
    event.evaluated_permission === 'ask'
  ) {
    await client.beta.sessions.events.send(session.id, {
      events: [{
        type: 'user.tool_confirmation',
        tool_use_id: event.id,         // not a toolu_ id - use event.id
        result: (await approve(event)) ? 'allow' : 'deny', // you write approve(): ask a person or apply your own rule; deny when unattended
        // deny_message: '...',        // optional, only with result: 'deny'
      }],
    })
  }
}
```

Ключевые моменты:
- `tool_use_id` это `event.id` (обычно `sevt_...`), **не** ID `toolu_...`.
- `result` это `'allow' | 'deny'`. Используйте `deny_message`, чтобы сказать модели *почему* вы отказали: это показывается обратно агенту.
- Несколько ожидающих инструментов: отвечайте один раз на каждое событие tool-use с `evaluated_permission === 'ask'`.
- Вызов custom tool, который вы разрешили, всё ещё ваш для запуска: `shared/managed-agents-tools.md` § Custom Tools.
- Шлюз на `evaluated_permission === 'ask'`, а не на политике, которую вы настроили: он покрывает и `always_ask`, и `auto`-indeterminate. Вызовы, которые сервер **запрещает** под `auto` (`evaluated_permission === 'deny'`, `evaluation.evaluated_permission.reason_code` `'high_risk'` или `'indeterminate'`), никогда не входят в этот поток: агент получает результат инструмента с ошибкой, и сессия продолжает работать; отправка подтверждения для такого это 400.
- Логируйте `event.evaluation` для аудита (`type` + `reason_code`) и терпите `type` или `reason_code`, который вы не узнаёте: ветвитесь на известных значениях, неизвестные пропускайте дальше.

Справка: `tool-permissions.ts`.

---

## 5. Правильный шлюз idle-break

Не останавливайтесь на одном `session.status_idle`. Сессия переходит в idle кратковременно, например между параллельными выполнениями инструментов, пока ждёт `user.tool_confirmation`, или пока ожидает `user.custom_tool_result`. Останавливайтесь, когда idle с `stop_reason`, отличным от `requires_action` (терминальный, или `budget_reached`: возобновляется только обновлением бюджета, поэтому останавливайтесь, если вы не собираетесь изменить или снять бюджет), или на `session.status_terminated`.

```ts
for await (const event of stream) {
  handle(event)
  if (event.type === 'session.status_terminated') break
  if (event.type === 'session.status_idle') {
    if (event.stop_reason.type === 'requires_action') continue // waiting on you - handle it
    break // end_turn, retries_exhausted, or budget_reached - see list below
  }
}
```

Значения `stop_reason.type` на `session.status_idle`:
- `requires_action`: агент ждёт события на стороне клиента (подтверждение инструмента, результат custom tool). Обработайте его, не останавливайтесь. **Исключение self-hosted:** если сессия перешла в `requires_action`-idle без ожидающего `agent.tool_use` / `agent.mcp_tool_use` (`ask`) или `agent.custom_tool_use`, на который нужно ответить, worker не смог выполнить заявленную работу (обычно ошибка монтирования memory-store, залогированная только на хосте worker). Не делайте `continue` вечно на этом: покажите это, исправьте хост и отправьте `user.interrupt`, чтобы снова поставить работу в очередь (`shared/managed-agents-self-hosted-sandboxes.md` § Memory stores -> Troubleshooting).
- `retries_exhausted`: терминальный сбой. Остановитесь, затем проверьте `sessions.retrieve()` на состояние ошибки.
- `end_turn`: нормальное завершение.
- `budget_reached`: сессия достигла потолка расхода и встала на паузу. Не терминальный и не возобновляется никаким событием: измените (обычно поднимите) или снимите `budget` сессии, чтобы возобновить, или считайте её законченной. Событие `session.usage` с итоговой стоимостью непосредственно предшествует этому idle. См. `shared/managed-agents-core.md` § Session budgets.

---

## 6. Гонка записи статуса после idle

Поток SSE выпускает `session.status_idle` чуть раньше, чем queryable-статус сессии это отражает. Клиенты, которые останавливаются на idle и сразу вызывают `sessions.delete()` или `sessions.archive()`, будут периодически получать 400 с «cannot delete/archive while running.»

Если пользователь попросил удалить или архивировать сессию, сначала опросите:

```ts
let s
for (let i = 0; i < 10; i++) {
  s = await client.beta.sessions.retrieve(session.id)
  if (s.status !== 'running') break
  await new Promise(r => setTimeout(r, 200))
}
if (s?.status !== 'running') {
  await client.beta.sessions.archive(session.id)
} // else: still running after 2s - don't archive, let it settle or escalate
```

Пока прогон workflow открыт, статуса недостаточно: archive или delete может вернуть 400 даже когда сессия `idle`, а успешный archive завершает прогон. Перед любым из них попросите агента остановить прогоны или дождитесь окончания каждого прогона (`shared/managed-agents-multiagent.md` § While a run is open).

---

## 7. Сначала поток, потом отправка

Всегда открывайте поток **до** отправки стартового события. Иначе агент может обработать событие и выпустить первые события до того, как ваш потребитель подключён, и вы их пропустите.

```ts
const stream = await client.beta.sessions.events.stream(session.id)
await client.beta.sessions.events.send(session.id, {
  events: [{ type: 'user.message', content: [{ type: 'text', text: 'Hello' }] }],
})
for await (const event of stream) { /* ... */ }
```

---

## 8. Подводные камни монтирования файлов

**У смонтированного ресурса другой `file_id`, чем у загруженного вами файла.** Создание сессии делает копию, ограниченную сессией.

```ts
const uploaded = await client.beta.files.upload({ file })
// uploaded.id         -> the original file
const session = await client.beta.sessions.create({
  /* ... */
  resources: [{ type: 'file', file_id: uploaded.id, mount_path: '/data.csv' }],
})
// session.resources[0].file_id !== uploaded.id  <- different IDs
```

Оригинал остаётся, пока вы его не удалите (`files.delete(uploaded.id)`); копия, ограниченная сессией, собирается как мусор вместе с сессией. `mount_path` должен быть абсолютным: см. `shared/managed-agents-environments.md`.

---

## 9. Секреты для не-MCP API и CLI: держите их на стороне хоста через custom tools

**Проблема:** вы хотите, чтобы агент вызвал сторонний API или запустил CLI, которому нужен секрет (API key, token, учётные данные service account), но не можете или не хотите отдавать секрет vault.

**Сначала проверьте:** для cloud environments первоклассный ответ теперь vault-учётные данные `environment_variable`: shell агента видит непрозрачный заполнитель, а настоящий секрет подставляется на исходящем трафике. См. `shared/managed-agents-tools.md` -> Vaults. Используйте этот паттерн вместо этого, когда то не подходит: **self-hosted sandboxes** (учётные данные env-var там пока не поддерживаются), клиенты, которые отвергают заполнитель из-за локальной проверки формата, секреты, которые никогда не должны покидать вашу инфраструктуру, или вызовы, которым нужны бинарники на стороне хоста.

**Решение:** перенесите аутентифицированный вызов на свою сторону. Объявите custom tool на агенте; когда агент выпускает разрешённый `agent.custom_tool_use`, ваш оркестратор (процесс, читающий поток SSE) выполняет вызов своими учётными данными и отвечает `user.custom_tool_result`. Контейнер ключ никогда не видит.

```ts
// Agent template: declare the tool, no credentials
tools: [{ type: 'custom', name: 'linear_graphql', input_schema: { /* query, vars */ } }]

// Orchestrator: handle the call with host-side creds
for await (const event of stream) {
  // 'allow' only. For 'ask' and 'deny', see shared/managed-agents-tools.md § Custom Tools
  if (event.type === 'agent.custom_tool_use' && event.name === 'linear_graphql' && event.evaluated_permission === 'allow') {
    const result = await linear.request(event.input.query, event.input.vars) // host's key
    await client.beta.sessions.events.send(session.id, {
      events: [{
        type: 'user.custom_tool_result',
        custom_tool_use_id: event.id,
        content: [{ type: 'text', text: JSON.stringify(result) }],
      }],
    })
  }
}
```

Та же форма работает для CLI `gh`, локальных скриптов eval или чего угодно другого, чему нужна аутентификация или бинарники на стороне хоста.

**Заметка о безопасности:** это не открывает публичный endpoint. `agent.custom_tool_use` приходит на поток SSE, который ваш оркестратор уже держит открытым с вашим Anthropic API key, а `user.custom_tool_result` возвращается через `events.send()` под тем же ключом. Ваш оркестратор это клиент, а не сервер: ничего неаутентифицированного не слушает.

**Не встраивайте API keys в system prompt или сообщения пользователя как обходной путь.** Промпты и сообщения хранятся в истории событий сессии, возвращаются `events.list()` и включаются в сводки compaction: секрет, помещённый туда, долговечно сохраняется и читается через API на всём протяжении жизни сессии.
