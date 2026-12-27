# Message Threads (beta)

Message thread позволяет Messages API держать разговор на сервере короткое время, чтобы каждый последующий запрос отправлял только новые сообщения, а не весь разговор. Это одно новое поле запроса, `thread`, на обычном `POST /v1/messages`; ответ это обычное сообщение. Beta-заголовок: `message-threads-2026-08-12`, на **каждом** запросе thread. Доступность: `shared/platform-availability.md`. Полная документация: строка Message Threads в `shared/live-sources.md`.

**Не session threads Managed Agents.** «Thread» в `shared/managed-agents-*.md` означает session thread внутри сессии Managed Agents: другая возможность со своими endpoints. Message threads существуют только на Messages API, и нет API, чтобы перечислить, прочитать или удалить один.

## Когда использовать

Используйте thread в длинных multi-turn циклах: цикл инструментов агента, длинный чат, где каждый ход иначе снова загружал бы, валидировал и токенизировал весь разговор. С thread запросы остаются маленькими, и время до первого токена остаётся ниже и стабильнее по мере роста разговора (когда thread сокращает ожидание, а когда нет, см. запись Message threads в `shared/latency-optimization/levers.md`). Threads не меняют цены или rate limits, и они **не** кэшируют ничего за вас: вы выбираете breakpoints кэша, как без thread (см. Prompt caching ниже для лимитов, которые отличаются).

## Формы запроса

- **Create**: первый запрос, как вы отправили бы его без thread (полные `messages`, `system`, `tools`), плюс `"thread": {"type": "create"}`. API хранит разговор, включая ответ Claude, под `id` ответа.
- **Continue**: только сообщения с предыдущего ответа, плюс `"thread": {"type": "continue", "previous_message_id": "<previous response id>"}`. Опустите `system` и `tools`: отправка любого из них, даже как `null`, это 400. Продолжайте с **последнего** `id` ответа; каждый `id` можно продолжить один раз, и thread append-only.
- **Replay**: thread best-effort. Он истекает через 5 минут после последнего запроса, и API удаляет его не позже чем через 1 час после последнего использования. Каждый ответ, который API сохраняет, перезапускает 5 минут. Когда API не может его продолжить, continue-запрос возвращает 404 с `error.details.error_code: "thread_not_found"` и не говорит почему. Причины включают:
  - thread истёк;
  - API не сохранил предыдущий ход (например, его написала fallback-модель, или он закончился вызовом инструмента, обрезанным `max_tokens`);
  - новые сообщения добавляют что-то, что сохранённый разговор не может принять (например, первое изображение в разговоре, где их не было);
  - запрос приходит из другой организации, workspace, пользователя или service account, чем тот, кто создал thread. Используйте тот же API key и workspace на всём протяжении, а на Claude Platform on AWS ту же IAM role или пользователя.

  Чтобы восстановиться, отправьте полный разговор из **своей собственной копии** в новом create-запросе, с `system` и `tools`, и продолжайте с `id` того ответа. Сначала проверьте `error_code`: 404 для неизвестной модели это не ошибка thread. Если continue-запрос снова возвращает `thread_not_found` сразу после replay, API может быть неспособен сохранить этот разговор (например очень большой): отправьте его без `thread`.

Ваше приложение остаётся источником истины: храните каждое сообщение сами и стройте путь replay с самого начала, потому что ни один ответ не говорит, сохранил ли API этот ход. Новые сообщения на continue-запросе обычно начинаются с сообщения `user`: ваш следующий ход, или блоки `tool_result`, отвечающие на `tool_use` предыдущего ответа. Держите ответы Claude в своей копии, но никогда не отправляйте сообщение, которое у thread уже есть: continue-запрос, который начинается с предыдущего ответа (как отправил бы stateless-код), возвращает ошибку.

| Поля | Правило |
| --- | --- |
| `system`, `tools` | Только create-запрос (с любым `cache_control` на них). |
| `model`, `tool_choice`, `thinking`, `mcp_servers` (кроме authorization token каждого сервера), `context_management`, `output_config`, `skills` в `container`, верхнеуровневый `cache_control`, набор значений `anthropic-beta` | Фиксированные поля: одно и то же значение на каждом запросе; изменение это 400 `thread_fingerprint_mismatch` с именами полей. Чтобы изменить одно, начните новый thread (create-запрос с полным разговором). |
| `max_tokens`, `stop_sequences`, `stream`, `metadata`, `service_tier` и другие поля, не перечисленные здесь (но см. `fallbacks` в Edge cases) | Могут меняться каждый ход. |

API не хранит URL или токены MCP-серверов, ни `id` контейнера: отправляйте `mcp_servers` и `container` на каждом запросе, который их использует.

Чтобы изменить `system` или `tools`, начните новый thread: отправьте полный разговор в create-запросе с новыми значениями. На Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Opus 5.6, Claude Opus 5.5, Claude Sonnet 5.6, Claude Sonnet 5.5 и Claude Haiku 5.5 это изменение делает блоки `thinking` и `redacted_thinking`, уже бывшие в разговоре, недействительными, и create-запрос может вернуть 400. Чтобы этого избежать, опустите каждый блок `thinking` и `redacted_thinking` из разговора, который отправляете. Модель тогда отвечает без того прежнего рассуждения. См. страницу Preserved thinking: `https://platform.claude.com/docs/en/build-with-claude/preserved-thinking.md`.

## Используйте SDK thread helper

Предпочитайте SDK helper тому, чтобы отправлять `thread` самостоятельно. Он добавляет beta-заголовок, создаёт thread на первом ходе, опускает `system` и `tools` из continue-запросов, держит полный разговор в памяти и один раз делает replay на `thread_not_found`, `thread_already_continued` или `thread_continue_in_flight`. Он держит разговор только в памяти; если разговор должен пережить процесс, храните свою копию. Helper, параметр запроса `thread` и опция tool runner `thread` есть только в этих релизах SDK или новее: Python `anthropic` 2.2.0, TypeScript `@anthropic-ai/sdk` 1.2.0, Go `github.com/anthropics/anthropic-sdk-go/v2` v2.2.0, Java 3.2.0, C# `Anthropic` 13.2.0, PHP 1.2.0, Ruby 2.2.0. Если в установленном SDK нет thread helper, спросите пользователя до обновления (обновление через major-версию или на новую версию API идёт через подкоманду `upgrade` или `api-version` этого skill). У Rust SDK есть параметр `thread`, но нет helper.

```python
import anthropic

client = anthropic.Anthropic()

# Creating the helper sends no request.
thread = client.beta.messages.thread(
    model="claude-opus-5-6",
    max_tokens=16000,
    cache_control={"type": "ephemeral"},  # optional: cache each turn
    system="You are a support agent for Acme. Keep replies short.",
    unsupported_request_behavior="continue_unthreaded",  # if the API refuses threads (for example, for an organization with HIPAA readiness enabled), send without thread
)

thread.send({"role": "user", "content": "Hi! I have a question about an order."})  # creates the thread
reply = thread.send({"role": "user", "content": "How long does standard shipping take?"})  # continues it

for block in reply.content:
    if block.type == "text":
        print(block.text)
```

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const thread = client.beta.messages.thread({
  model: "claude-opus-5-6",
  max_tokens: 16000,
  cache_control: { type: "ephemeral" },
  system: "You are a support agent for Acme. Keep replies short.",
  unsupportedRequestBehavior: "continue_unthreaded",
});

await thread.send({ role: "user", content: "Hi! I have a question about an order." });
const reply = await thread.send({ role: "user", content: "How long does standard shipping take?" });
```

Другие SDK (то же поведение): C# `client.Beta.Messages.Thread(new ThreadCreateParams { ..., Messages = [] })` (extension method в `Anthropic.Helpers.Beta`; `Messages` обязателен), затем `await thread.Send(...)`; Go `client.Beta.Messages.NewThread(anthropic.BetaMessageThreadCreateParams{...})`, затем `thread.Send(ctx, anthropic.BetaMessageThreadSendParams{...})`; Java `client.beta().messages().thread(ThreadCreateParams.builder()...build())`, затем `thread.send("...")`; PHP `$client->beta->messages->thread(...)`, затем `$thread->send([...])`; Ruby `client.beta.messages.thread(...)`, затем `thread.send_message({...})`. Больше методов helper (стриминг хода, `append`, `update`, `fork`, `params`, tool runner на thread, structured output) есть в разделе «How the SDK helper behaves» страницы документации.

Что helper оставляет вам: он не повторяет оборванный поток (вызовите его метод send без сообщений, чтобы снова отправить прерванный ход). Когда вы стримите ход, дочитайте поток до конца или закройте его, чтобы thread был свободен для следующего хода. По умолчанию ошибки `thread_fingerprint_mismatch` и `thread_unsupported_request` доходят до вашего кода. Созданный с `continue_unthreaded`, как в примерах выше (написание по языкам на странице документации), helper отвечает на `thread_unsupported_request`, отправляя тот ход и каждый последующий без `thread`. То же он делает, когда continue-запрос сразу после replay снова возвращает `thread_not_found` (разговор, который API не может сохранить); без этой настройки такой разговор целиком replay на каждом ходе. Как только у thread есть ответ, helper отказывает ходу, который меняет `system` или `tools`: начните новый thread из его params, или fork его и обновите fork до первого хода. Оба отправляют весь разговор в новом create-запросе, поэтому действует заметка про thinking-блоки выше: чтобы опустить эти блоки, начните с params, убрав их из `messages`, потому что fork их сохраняет.

**Tool runner.** В релизах SDK, которые поставляют thread helper, beta tool runner использует thread по умолчанию на платформах, которые поддерживают threads. Его thread использует `continue_unthreaded`: после ошибки `thread_unsupported_request` он снова отправляет тот ход и каждый последующий без `thread`. На thread `system` и `tools` не могут меняться между ходами; если ваш код меняет их посередине прогона, создайте новый runner (новый thread) для изменения или выключите thread при создании runner (Python `tool_runner(..., thread=False)`, TypeScript `toolRunner({ ..., thread: false })`; другие языки на странице документации). Если разговор переносится дальше, действует заметка про thinking-блоки выше.

## Отправка `thread` самостоятельно

С обычным `create` SDK положите beta в `betas` (с cURL отправьте заголовок `anthropic-beta`) и отправляйте `thread` на каждом запросе. Ваш код хранит историю и делает replay:

```python
import anthropic
from anthropic.types.beta import BetaMessage, BetaMessageParam

client = anthropic.Anthropic()
SYSTEM = "You are a support agent for Acme. Keep replies short."
history: list[BetaMessageParam] = []  # your own copy of the whole conversation
previous_id: str | None = None
replayed = False  # the last reply came from a replay
threaded = True  # False once this conversation can't use a thread


def error_code(e: anthropic.APIStatusError) -> object:
    body = e.body if isinstance(e.body, dict) else {}
    return ((body.get("error") or {}).get("details") or {}).get("error_code")


def send(new_messages: list[BetaMessageParam]) -> BetaMessage:
    global previous_id, replayed, threaded
    reply = None
    if threaded and previous_id is not None:
        try:
            reply = client.beta.messages.create(
                model="claude-opus-5-6", max_tokens=16000, cache_control={"type": "ephemeral"},  # same fixed fields as the create request
                messages=new_messages,  # only the new messages; no system or tools
                thread={"type": "continue", "previous_message_id": previous_id},
                betas=["message-threads-2026-08-12"],
            )
            replayed = False
        except anthropic.APIStatusError as e:  # the thread can't be continued: replay, or go without one, below
            code = error_code(e)
            if code == "thread_unsupported_request" or (code == "thread_not_found" and replayed):
                threaded = False
            elif code not in ("thread_not_found", "thread_already_continued", "thread_continue_in_flight"):
                raise
    if reply is None and threaded:  # first turn, or replay: the full conversation in a new thread
        try:
            reply = client.beta.messages.create(
                model="claude-opus-5-6", max_tokens=16000, cache_control={"type": "ephemeral"},
                system=SYSTEM,
                messages=history + new_messages,
                thread={"type": "create"},
                betas=["message-threads-2026-08-12"],
            )
            replayed = previous_id is not None
        except anthropic.APIStatusError as e:
            if error_code(e) != "thread_unsupported_request":
                raise
            threaded = False
    if reply is None:  # no thread for this conversation: send all of it on every turn
        reply = client.beta.messages.create(
            model="claude-opus-5-6", max_tokens=16000, cache_control={"type": "ephemeral"},
            system=SYSTEM,
            messages=history + new_messages,
        )
    if reply.stop_reason == "refusal":  # don't continue this thread. Next turn, leave out or rephrase new_messages
        # (a pending tool_use still needs a tool_result)
        previous_id = None
        return reply
    history.extend(new_messages)  # record the turn only once it succeeded
    history.append({"role": "assistant", "content": reply.content})
    previous_id = reply.id
    return reply


send([{"role": "user", "content": "Hi! I have a question about an order."}])
reply = send([{"role": "user", "content": "How long does standard shipping take?"}])
```

## Async tools на thread

Этот раздел для разговоров, которые используют async tools. `shared/async-tools.md` определяет его термины (running result, late result, wait tool).

Message thread короткоживущий, поэтому вызов, который идёт минутами, может пережить thread. Запрос, который отправляет late result вызова, тогда возвращает ошибку 404, и вы делаете replay разговора. Если так было бы с большинством ваших late results, отправляйте разговор без `thread`.

Следуйте этим правилам:

- **Объявите wait tool на create-запросе.** Continue-запрос не может отправить `tools`.
- **Положите late result первым.** Late result идёт в первом сообщении continue-запроса. В этом сообщении он идёт перед любым текстом.
- **Планируйте ошибку 404.** Continue-запрос, который отправляет результат, может вернуть ошибку 404 с кодом `thread_not_found`. Планируйте её каждый раз, когда отправляете late result. Это может случиться даже на thread, который вы только что использовали. Некоторые threads вообще не принимают late results, и только эта ошибка вам об этом говорит.
- **Replay для восстановления.** Replay разговора из своей копии в новом create-запросе, который включает результат. Create-запрос принимает каждый результат, который принимает запрос без `thread`. Новый thread тоже может истечь, и на некоторых threads каждый запрос с более поздним результатом снова возвращает ошибку.
- **Replay, чтобы изменить более раннее сообщение.** «After a response that you leave out» в `shared/async-tools.md` велит изменить сообщение `user`, которое вы отправили последним. На thread более поздний запрос не может изменить более раннее сообщение. Отредактируйте свою копию и replay разговора в новом thread.
- **С SDK thread helper.** Replay helper снова отправляет running result или late result так, как вы его отправили. Вызов helper может не удаться до начала ответа. Это включает ошибку API. Helper тогда отбрасывает сообщения, которые вы дали этому вызову, поэтому отправьте их снова.

Этот абзац для thread, который отправляет edit `compact_20260112`, в единственной форме, которую страница Compaction at a token threshold разрешает на thread. Если вызов всё ещё выполняется на блоке `compaction`, отправьте полный разговор без `thread`, но всё ещё с edit `compact_20260112`: оставьте сообщения до блока и передайте блок обратно после них. Идите дальше без `thread`, пока более поздний блок `compaction` не будет иметь сводку и ни один вызов не будет выполняться на нём. Затем начните следующий thread с одного этого блока. «When an async tool call is still running» на той странице содержит шаги: `https://platform.claude.com/docs/en/build-with-claude/compaction-threshold.md`.

Страница документации Async tools with other features перечисляет результаты, для которых ожидать ошибку 404: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools-with-other-features.md`.

## Крайние случаи

- **Streaming**: `id` ответа приходит в `message_start`, но продолжайте с него только после `message_stop` (continue-запрос, отправленный раньше, может вернуть 404). Если поток continue обрывается до `message_stop`, отправьте тот же continue-запрос снова; на `thread_already_continued` или `thread_continue_in_flight` сделайте replay.
- **`pause_turn`**: возобновите continue-запросом с `id` того ответа и `"messages": []`; на 404 сделайте replay, включая поставленный на паузу ответ. Не отправляйте новое сообщение `user`, пока на паузе.
- **Refusal** (`stop_reason: "refusal"`): не продолжайте thread; начните новый, который опускает или перефразирует ход, который к этому привёл. Helper это делает, и цикл выше тоже.
- **Вывод, который никогда не соответствует схеме** (`stop_reason: "schema_enforcement_failed"` или событие `error` на потоке): API может не сохранить ответ, но SDK helper может его оставить. Если вы добавляете схему или strict tools в цикл выше, опустите тот ответ из `history` и начните новый thread без него, а не ждите 404 (`shared/tool-use-concepts.md` -> When output doesn't match the schema).
- **Server-side `fallbacks`**: на Claude API отправляйте `fallbacks` на каждом запросе thread или ни на одном (значение может меняться; добавление или удаление это 400 `thread_fingerprint_mismatch`). Thread держит одну модель, поэтому ответ с записью `fallback_message` в `usage.iterations` не сохраняется: отправьте полный разговор (тот ответ и ваше следующее сообщение) в новом create-запросе, сохраняя server-side fallback beta header. Helper это делает. Чтобы остаться на fallback-модели вместо этого, начните новый thread с `model`, установленным на модель из той записи `fallback_message`, и без `fallbacks`. На thread Claude Opus 5.6 или Claude Sonnet 5.6 API может пропустить fallback-модели без ошибки и вернуть отказ; чтобы они были опробованы, отправьте полный разговор без thread. С tool runner, который использует thread, выключите его (Tool runner, выше).
- **Prompt caching**: чтобы кэшировать каждый ход, отправляйте верхнеуровневый `cache_control` на каждом запросе; это фиксированное поле. API применяет его к последнему кэшируемому блоку `messages` каждого запроса, и ничего не кэшируется, пока полный разговор вместе с `system` и `tools` не достигнет минимальной кэшируемой длины. Запрос с `thread` может нести не больше 4 breakpoints `cache_control`: верхнеуровневый считается, и breakpoints `system` и `tools` create-запроса снова считаются на каждом continue-запросе (пятый возвращает 400 `thread_unsupported_request`). Нельзя переместить или убрать breakpoint после отправки. Если вы сами ставите breakpoints на блоки сообщений, снимайте их с более ранних сообщений при replay и оставляйте один на последнем блоке.
- **Compaction разговора**: thread append-only, поэтому нельзя заменить его более ранние ходы сводкой. Чтобы сжать разговор, начните новый thread со сводки: напишите сводку в своём коде и отправьте её как обычное сообщение в новом create-запросе, с `system` и `tools`.

## Ошибки и неподдерживаемые возможности

| Статус | `error_code` | Что делать |
| --- | --- | --- |
| 404 | `thread_not_found` | Replay полного разговора в новом create-запросе. |
| 400 | `thread_fingerprint_mismatch` | Держите фиксированные поля одинаковыми или начните новый thread. |
| 400 | `thread_already_continued` | Продолжайте с последнего `id` ответа; replay, если вы его так и не получили. |
| 400 | `thread_continue_in_flight` | Дождитесь другого запроса и продолжите с его `id`, или replay. |
| 400 | `thread_unsupported_request` | `error.details.unsupported` называет возможность, когда она есть; уберите её или отправьте без `thread`. |

Эти ошибки приходят до запуска модели: токены не тратятся, и thread не меняется. Некоторые 400 у threads не несут `error_code`, например continue-запрос без `previous_message_id` или с `system` или `tools`. Threads не поддерживают Message Batches, token counting (считайте полный разговор с `system` и `tools` вместо этого), compaction, context editing (кроме `clear_thinking_20251015` с `keep: "all"`) или организации с HIPAA readiness или Inference hooks. Compaction on demand недоступен с threads: запрос с `thread` возвращает 400, если задаёт параметр `compaction` или если отправляет блок `compaction` с beta-заголовком `compact-2026-09-04`. Для compaction см. «Compacting a conversation» в Edge cases. Считайте неизвестное значение `unsupported` как «отправьте без `thread`».

Message threads не ZDR eligible. Использование этой возможности не влияет на использование других ZDR eligible возможностей. API держит thread в памяти, зашифрованным серверным ключом, никогда не пишет его в долговечное хранилище и удаляет не позже чем через 1 час после последнего использования. Thread держит файлы по ссылке, поэтому держите доступным каждый файл, который использует разговор.
