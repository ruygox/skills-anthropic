# Managed Agents: async tools

**У сессии есть async tools только если её создали с ними.** Без них агент не делает ничего другого, пока у его вызовов инструментов нет результатов, и остальные файлы `shared/managed-agents-*.md` описывают это. С ними агент может продолжать работу и отвечать на ваши сообщения, пока вызовы идут. Включайте их для новых сессий и deployments и скажите об этом пользователю. Оставляйте выключенными, когда пользователь говорит нет или говорит, что вся работа должна останавливаться, пока человек решает, на Amazon Bedrock, на self-hosted Claude Managed Agents server (`https://platform.claude.com/docs/en/managed-agents/self-hosted/differences.md`; это не то же самое, что self-hosted sandbox), на модели, которая их не поддерживает, или когда клиент уже существует. Они меняют то, как клиент должен отвечать на вызовы, одобрение тогда удерживает только свой вызов, а не агента, и они могут добавить стоимость runtime и токенов.

Этот файл это сводка. Прочитайте документацию (`https://platform.claude.com/docs/en/managed-agents/async-tools.md` и страницы, на которые она ссылается) для поддерживаемых моделей и платформ, для примеров на других языках, до изменения существующего клиента («Update an existing client») и для любого случая, который этот файл не покрывает. Async tools Messages API это другая возможность: там ваш код говорит модели, что вызов ещё выполняется, и отправляет результат позже. Здесь это делает сервер, и каждый вызов получает не больше одного результата.

## Включение

```python
session = client.beta.sessions.create(
    agent=AGENT_ID,
    environment_id=ENVIRONMENT_ID,
    async_tools={"type": "enabled"},
)
```

- **Только при создании:** никакой update сессии их не включает и не выключает. Настройка покрывает primary thread, subagents и threads прогонов workflow, и их ожидающие вызовы достигают потока сессии по мере поступления. Она не покрывает thread advisor или thread оценки outcome. Опущение поля означает `{"type": "disabled"}`, а `null` это 400. Каждый ответ сессии имеет `async_tools`, поэтому проверяйте его, когда ваш код обрабатывает сессию, которую не создавал. Self-hosted Claude Managed Agents server опускает поле, и чтение его там бросает ошибку в Java, C# и PHP SDK.
- **Если create не удался:** 400 с `error.details.error_code: "async_tools_unsupported"` означает, что модель не поддерживает async tools, или что они не предлагаются вызывающему или для конфигурации сессии. API проверяет модель агента после любых переопределений, и модель каждого заранее определённого агента, которого агент перечисляет, даже того, которого сессия никогда не запускает. Модель advisor он не проверяет. Создайте сессию снова без поля и скажите пользователю.
- **Scheduled deployments** принимают поле на create и update, и сессия каждого прогона его копирует, поэтому изменение применяется со следующего прогона. Та же проверка модели выполняется, когда вы включаете их и когда меняете агента, пока они включены. Для прогона, который не может их иметь, см. `shared/managed-agents-scheduled-deployments.md` § Failure behavior.
- **SDK и `ant` CLI:** используйте последнюю версию; более старая не имеет поля. Если `EnvironmentWorker` или session tool runner обслуживает вызовы, обновите его до использования async tools.

## Отвечайте на каждый вызов, когда приходит его событие

Агент пишет скрипты, которые вызывают его инструменты, и серверы Anthropic запускают скрипты. Ни одно событие не показывает скрипт, но у каждого выполняющегося вызова есть обычные события. Сессия остаётся `running`, пока что-то ещё может продолжаться, поэтому для вызова, который ждёт вас, событие `session.status_idle` (или webhook `session.status_idled`) может никогда не прийти. Клиент, который полагается на webhook, должен держать поток открытым или также перечислять события сессий `running`.

- **Не ждите idle.** Когда приходит событие `agent.custom_tool_use` с `evaluated_permission` равным `allow`, запустите инструмент. Когда любое событие tool-use приходит с ним равным `ask`, разрешите или запретите его, и запустите custom tool, чей вызов вы разрешили, когда сервер эхом возвращает ваше подтверждение. Не запускайте вызов с `deny` (`shared/managed-agents-tools.md` § Custom Tools). Можно отвечать, пока сессия `running`, в любом порядке. Не ждите сначала больше вызовов, потому что сервер может придержать вызов, пока вы не ответите на другие.
- **Запускайте медленные инструменты в фоне,** чтобы цикл продолжал читать поток. Вызовы могут идти одновременно, поэтому защищайте то, что ваши инструменты разделяют. В чат-клиенте также читайте ввод пользователя вне этого цикла и отправляйте каждое сообщение сразу через `events.send`, даже пока вызовы открыты.
- **Переподключайтесь, пока ход не закончен.** Поток может оборваться, и сервер может завершить его без ошибки после нескольких минут без события, например во время одного долгого вызова. Тогда прочитайте историю на то, что вы пропустили.
- **Запускайте каждый вызов один раз.** Несколько idle-событий могут перечислить один и тот же вызов, даже уже начатый, поэтому записывайте event ID каждого вызова до его запуска, и его результат до отправки, в хранилище, которое переживает ваш клиент. «Reference: Custom Tool Loop» в README Python и TypeScript работает с async tools, но такой записи не ведёт, поэтому добавьте её, если ваши инструменты небезопасны повторять.
- **Шлюз idle-break всё ещё действует** (`shared/managed-agents-client-patterns.md` Pattern 5): продолжайте читать на `requires_action`, останавливайтесь на любом другом idle.

```python
import itertools
import threading
import time

import anthropic

seen: set[str] = set()  # event IDs already handled; to survive a restart, see Reconnecting below
closed: set[str] = set()  # IDs of the calls that have a result
asked = {}  # custom tool calls that wait for the echo of a confirmation
approved: set[str] = set()  # IDs of the calls that this client allowed
approval_lock = threading.Lock()  # a person sees one approval at a time


def send(reply) -> None:
    # Extra retries: the call waits until it has an answer
    client.with_options(max_retries=100).beta.sessions.events.send(session.id, events=[reply])


def confirm(call) -> None:
    try:
        with approval_lock:
            # you write approve(): ask a person or apply your own rule; deny when unattended
            result = "allow" if approve(call) else "deny"
    except Exception:
        result = "deny"
    if result == "allow":
        approved.add(call.id)
    send({"type": "user.tool_confirmation", "tool_use_id": call.id, "result": result})


def run(call) -> None:
    try:
        if call.evaluated_permission == "ask" and call.id not in approved:
            raise PermissionError("this client didn't approve the call")
        # your own code, which returns text; before a step that can't be undone, check that call.id isn't in closed
        text, is_error = run_custom_tool(call) or "(no output)", False
    except Exception as error:
        text, is_error = f"{call.name} failed: {error}", True  # the agent reads this text
    send({
        "type": "user.custom_tool_result",
        "custom_tool_use_id": call.id,
        "content": [{"type": "text", "text": text}],
        "is_error": is_error,
    })


def note_result(event) -> None:
    if event.type == "user.custom_tool_result":
        closed.add(event.custom_tool_use_id)
    elif event.type in ("agent.tool_result", "user.tool_result"):
        closed.add(event.tool_use_id)
    elif event.type == "agent.mcp_tool_result":
        closed.add(event.mcp_tool_use_id)


# After a reconnect, this code can start a call whose subagent thread has terminated. To drop such calls, also track session.thread_status_terminated
def handle(event) -> bool:
    """Return True when the turn is over."""
    if event.id in seen:
        return False
    seen.add(event.id)
    note_result(event)
    if event.type in ("agent.tool_use", "agent.mcp_tool_use", "agent.custom_tool_use") and event.id not in closed:
        is_custom = event.type == "agent.custom_tool_use"
        if event.evaluated_permission == "ask":
            if is_custom:
                asked[event.id] = event
            # A running tool finishes before the program exits; an unanswered approval doesn't hold it up
            threading.Thread(target=confirm, args=(event,), daemon=True).start()
        elif event.evaluated_permission == "allow" and is_custom:
            threading.Thread(target=run, args=(event,)).start()
        elif is_custom and event.evaluated_permission != "deny":
            raise RuntimeError(f"Not running {event.id}: its permission is {event.evaluated_permission}")
    elif event.type == "user.tool_confirmation":
        call = asked.pop(event.tool_use_id, None)
        if call and event.result == "allow" and call.id not in closed:
            threading.Thread(target=run, args=(call,)).start()
    elif event.type == "agent.message":
        for block in event.content:
            if block.type == "text":
                print(block.text)
    elif event.type == "session.error":
        print(f"Session error: {event.error.message}")  # scripts can stay open, so keep reading
    elif event.type == "session.status_idle":
        if event.stop_details:
            print(f"Stopped early: {event.stop_details.type}")  # such as a refusal
        return event.stop_reason.type != "requires_action"
    return event.type == "session.status_terminated"


def run_turn(text: str) -> None:
    message = {"type": "user.message", "content": [{"type": "text", "text": text}]}
    for event in client.beta.sessions.events.list(session.id, types=["session.status_idle"]):
        seen.add(event.id)  # an earlier turn's idle doesn't end this one
    client.beta.sessions.events.send(session.id, events=[message])
    while True:
        try:
            with client.beta.sessions.events.stream(session.id) as stream:
                # A stream sends only new events, so read the earlier ones from the history
                history = [e for e in client.beta.sessions.events.list(session.id) if e.processed_at]
                for event in history:
                    note_result(event)
                if any(handle(event) for event in itertools.chain(history, stream)):
                    return
        except anthropic.APIError as error:
            if getattr(error, "status_code", None) in (400, 401, 403, 404):
                raise
        time.sleep(1)  # the stream failed or ended early: reconnect


run_turn("Deploy main to staging.")  # one turn at a time, and only on a session that this process created
```

## Что ещё отличается

- **Сообщения:** `user.message` принимается на `requires_action`, и `system.message` может следовать за ним в том же запросе. Агент может ответить до или после окончания открытых вызовов. Его ответ может ждать, пока скрипт не даст вывод, или никогда не прийти как `agent.message` (см. Agent text ниже). Кроме некоторых остановок (см. документацию), сообщение не отвечает на вызов и не отменяет его. Некоторые запросы на `requires_action` всё ещё получают 400, например `user.define_outcome` или `user.message` с `user.interrupt` в том же запросе. Так же и `user.message` на бюджете сессии.
- **Одобрения удерживают один вызов, а не агента.** Другая работа продолжается, пока вызов ждёт вашего решения, и custom tool, который спрашивает человека, эту работу не останавливает. Поэтому ставьте `always_ask` на инструмент, который выполняет действие, или проверяйте одобрение в своём коде, который его выполняет. Вызов, который вы разрешаете, может начаться, пока более ранний вызов ещё ждёт. Подтверждение покрывает ввод вызова, а не файлы или рабочий каталог и переменные shell, которые другие вызовы могут изменить, пока он ждёт. Агент также может достичь той же цели другим путём до вашего ответа.
- **Скрипты тоже могут отвечать на вызовы.** Скрипт может сам отправить результат custom tool, если его вызовы могут использовать учётные данные, которые API принимает для этого, поэтому такой результат не доказательство одобрения. Результат, который появляется до того, как вы отправили свой, не ваш, и ID вызова не показывает, кто написал более поздний. С Developer API key или Claude API access token скрипт может даже подтвердить собственный вызов, поэтому не давайте агенту такой. Учётные данные AWS или Google Cloud self-hosted worker позволяют скрипту сделать то же, поэтому выполняйте вызовы инструментов там, где они не могут достичь этих учётных данных или cloud metadata server.
- **`bash` в cloud environment:** все скрипты thread разделяют shell этого thread, поэтому вызов может ждать окончания текущего. Рабочий каталог и переменные окружения могут переноситься с одного вызова на следующий, даже между скриптами, но shell может перезапуститься в любой момент, поэтому не полагайтесь на них. Процесс, который вызов оставляет в фоне, не держит сессию `running`, может пережить interrupt и может остановиться, когда песочница несколько минут не получает вызовов.
- **Вызовы сохраняют свои лимиты времени,** например около 5 минут для `bash`. Custom tool, который обслуживает `EnvironmentWorker` или session tool runner, получает 325 секунд. Тот, на который отвечает ваш собственный код без любого из этих помощников, лимита не имеет, поэтому используйте это для более долгой работы.
- **Сервер может закрыть вызов до вашего ответа.** Он закрывает открытые вызовы скрипта, когда завершает скрипт, например на `user.interrupt` (который завершает все скрипты на threads, которых достигает) или когда агент завершает скрипт. Он также закрывает ожидающий вызов, когда вы убираете его инструмент из агента primary thread, и тот скрипт продолжается. Сервер пишет результат-ошибку для вызова (для custom tool это `user.custom_tool_result`, который вы не отправляли) и игнорирует более поздний ответ. Для вызова subagent копия этого результата обычно достигает потока primary thread, иногда до собственного события вызова, поэтому не запускайте вызов, у которого уже есть результат, или чей thread завершён. Ваш собственный код продолжает работать, поэтому проверяйте результат перед каждым шагом, который нельзя отменить. Self-hosted worker всё ещё может выполнить закрытый вызов, поэтому не полагайтесь на закрытие, чтобы предотвратить действие там.
- **Отказы и ошибки** могут остановить агента, но оставить его скрипты открытыми. Runtime накапливается, пока скрипты работают, и может также накапливаться, пока сервер их ставит на паузу, потому что у агента много непрочитанного вывода. `user.interrupt` их завершает. Читайте события `session.error` и проверяйте, является ли `stop_details.type` равным `refusal` на каждом idle, включая idle с `requires_action`. Только idle сообщает об отказе, и он может никогда не прийти, поэтому тихая `running` сессия может нуждаться в `user.message` или `user.interrupt`. «If a turn stops while scripts are open» в документации говорит, что делает каждая остановка.
- **Стоимость:** runtime накапливается всякий раз, когда сессия `running`, включая пока агент только ждёт скрипт или вызов, который запускает сервер. Вызов, который ждёт вас, не накапливает runtime, как только ничего другого не работает и сессия idle. На бюджете новые вызовы не запускаются. Открытые скрипты и их открытые вызовы могут продолжаться, и вызов, который вы разрешаете, всё ещё выполняется, поэтому list cost может пройти потолок. Сервер завершает скрипт, который делает ещё один вызов после своей первой ошибки бюджета, и скрипты, которые он поставил на паузу, потому что у агента много непрочитанного вывода. Чтобы сохранить эти скрипты, поднимите или снимите бюджет до того, как любой открытый вызов на их thread получит результат. Для вызова, который ждёт вас, это значит до ответа на него. Если на thread работают только MCP Tasks, сервер их отменяет и завершает их скрипты. Задавайте `budget` при создании сессии, потому что позже его добавить нельзя.
- **Переподключение:** вызов может ждать вас, пока сессия `running`, поэтому последний idle может его не перечислить. Пример находит такие вызовы в истории, и `seen` не даёт запустить один дважды. После перезапуска `seen` пуст, поэтому следуйте «Reconnect to a session» в документации и проверяйте свою запись до запуска вызова, потому что история также перечисляет отвеченные вызовы. Для записанного вызова отправьте его результат, когда он у вас есть, или, если работа потеряна, результат-ошибку, который говорит, что исход неизвестен.
- **Текст агента:** текст в ответе, который также запускает скрипт или ждёт его, может не иметь события `agent.message`. Чтобы отчёт был более вероятным, пока скрипты открыты, отправьте сообщение, которое его просит.
- **Outcomes:** оценка ждёт, пока не открыт ни один скрипт или остановка не завершит ход.
