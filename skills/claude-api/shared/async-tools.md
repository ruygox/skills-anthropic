# Async Tools

С async tools на Messages API ваше приложение сразу отвечает на медленный вызов инструмента, и Claude продолжает работать. Результат инструмента вы отправляете, когда он готов. Используйте их для кастомных инструментов, которые занимают минуты, например прогон тестов, сборка или задача в другой системе. Пока инструмент работает, Claude может вызывать другие ваши инструменты, говорить пользователю, что происходит, и отвечать на следующее сообщение пользователя ("Покажите текст Claude пользователю" ниже). Без async tools Claude не получает ни одного результата инструментов хода, пока не вернётся самый медленный вызов. Для инструмента, который возвращается за секунды, обычный результат проще, потому что отправка результата позже обычно стоит ещё одного запроса и ответа.

Чтобы сделать вызов async, ответьте на него блоком `tool_result`, чей `status` это `"running"`, и позже отправьте другой блок `tool_result` для того же вызова. В определении инструмента ничего не меняется. Также нужно объявить wait tool в `tools` ("Объявите wait tool" ниже). Claude вызывает его, когда ему нечего больше делать или сказать, пока не придёт результат. Ваше приложение отвечает на тот вызов, поэтому ожидание происходит на вашей стороне.

Async tools не нужен собственный beta-заголовок. Доступность: `shared/platform-availability.md`. Функция не связана с async-функциями в вашем коде, такими как Python `@beta_async_tool` и `AsyncAnthropic`.

## Как работают async tools

В этом примере у coding-агента есть инструмент `run_tests`, который занимает 4 минуты. Разговору нужны три запроса:

| Запрос | Что ваше приложение добавляет в `messages` | Как отвечает Claude |
| --- | --- | --- |
| 1 | Задача пользователя | Вызывает `run_tests` |
| 2 | Сразу результат для `run_tests` с `status: "running"` | Говорит, что тесты выполняются, затем вызывает `wait` |
| 3 | Когда тесты заканчиваются через 4 минуты, результат для `wait` и второй результат для `run_tests` с исходом | Сообщает, какой тест упал |

Между запросами 2 и 3 ни один запрос не открыт. Ваше приложение оставляет вызов `wait` без ответа, пока тесты не закончатся.

Ответ на запрос 2 может принять две другие формы:

- **У Claude есть другая работа.** Он вызывает другие инструменты вместо `wait`, и вы отвечаете на те вызовы как обычно. Как только тесты закончатся, их результат идёт в следующее сообщение, которое вы отправите.
- **Claude заканчивает ход.** Ему есть что сказать пользователю, поэтому он это говорит и не вызывает инструмент. Это нормально и не заканчивает работу. Когда тесты закончатся, вы отправляете их результат в новом сообщении `user`: см. "Продолжите после того, как Claude закончил ход" ниже.

API не держит соединение открытым во время ожидания, не измеряет timeout и не сообщает, какие вызовы выполняются. Состояние вызова он читает только из разговора. Ваше приложение выполняет работу, отслеживает выполняющиеся вызовы, делает ожидание и отправляет каждый результат, когда он готов.

Это тело запроса 3. У запроса 2 те же `tools` и первые три сообщения:

```json
{
  "model": "claude-opus-5-6",
  "max_tokens": 16000,
  "tools": [
    {
      "name": "run_tests",
      "description": "Run the test suite of one package. A run takes minutes.",
      "input_schema": { "type": "object", "properties": { "package": { "type": "string" } }, "required": ["package"] }
    },
    { "type": "wait_20261101", "name": "wait" }
  ],
  "messages": [
    { "role": "user", "content": "Run the tests of the api package and tell me what failed." },
    { "role": "assistant", "content": [
      { "type": "tool_use", "id": "toolu_01", "name": "run_tests", "input": { "package": "api" } }
    ] },
    { "role": "user", "content": [
      { "type": "tool_result", "tool_use_id": "toolu_01", "content": "Started job 12. The tests are still running.", "status": "running" }
    ] },
    { "role": "assistant", "content": [
      { "type": "text", "text": "The tests are running." },
      { "type": "tool_use", "id": "toolu_02", "name": "wait", "input": {} }
    ] },
    { "role": "user", "content": [
      { "type": "tool_result", "tool_use_id": "toolu_02", "content": "A result arrived." },
      { "type": "tool_result", "tool_use_id": "toolu_01", "content": "227 passed, 1 failed: test_login" }
    ] }
  ]
}
```

Результаты различаются двумя способами: когда вы их отправляете и заканчивают ли они вызов. Этот файл использует эти термины:

- **Первый результат** вызова это тот, что в сообщении `user` сразу после вызова. **Поздний результат** это любой более поздний результат того же вызова.
- **Running-результат** это блок `tool_result` с `status: "running"`, и он оставляет вызов открытым. **Финальный результат** это любой другой блок `tool_result`, и он заканчивает вызов.
- **Async-вызов** это вызов, чей первый результат это running-результат. Он **выполняется**, пока его финальный результат не окажется в `messages`.
- **Обновление прогресса** это поздний результат, который является running-результатом.

## Прежде чем писать код

- Пишите цикл инструментов сами и вызывайте Messages API напрямую. Tool runner SDK async tools не поддерживает: он отвечает на вызов wait своей ошибкой неизвестного инструмента, например `Error: Tool 'wait' not found`. Функция инструмента также не может вернуть running-результат.
- Не заканчивайте цикл, когда Claude заканчивает ход, пока вызов выполняется, проверяет ли цикл `end_turn` или крутится `while stop_reason == "tool_use"`. Дождитесь результата и отправьте его ("Продолжите после того, как Claude закончил ход" ниже).
- Поднимите retries клиента, как делает цикл ниже с `max_retries=10` (таблица SDK под ним содержит остальные SDK). С default SDK 2 короткая перегрузка API может закончить цикл за секунды, и блок `finally` цикла затем остановит всё ещё выполняющуюся работу.
- Модель должна поддерживать async tools. Claude Opus 4.8 и более новые модели поддерживают: `claude-fable-5-2`, `claude-mythos-5-2`, `claude-fable-5-1`, `claude-mythos-5-1`, `claude-fable-5`, `claude-mythos-5`, `claude-opus-5-6`, `claude-opus-5-5`, `claude-opus-5`, `claude-opus-4-8`, `claude-sonnet-5-6`, `claude-sonnet-5-5`, `claude-sonnet-5`, `claude-haiku-5-5`. На более старой модели запрос с wait tool, running-результатом или поздним результатом возвращает ошибку 400. На Claude API, чтобы проверить модель в коде до отправки запроса, прочитайте её значение `capabilities.async_tools.supported` из Models API. Сделайте это для модели, которая новее этого списка.
- Используйте последнюю версию SDK, в которой есть типы для `status` и wait tool. Если в установленном SDK нет типов, спросите пользователя до обновления (обновление через мажорную версию или на новую версию API идёт через подкоманду `upgrade` или `api-version` этого skill).
- Вызов может быть async, только если его инструмент это кастомный инструмент, который определяет запрос. Эти вызовы не могут быть async: вызов server tool или инструмента коннектора MCP; вызов клиентского инструмента Anthropic-schema, такого как bash, text editor, memory или computer use tool; вызов wait tool; вызов, который сделал код Claude (programmatic tool calling); вызов, чей инструмент запрос больше не определяет; вызов, чей результат имеет блоки `tool_reference`, как в custom tool search (когда инструмент закончил, ответьте одним финальным результатом, в котором только эти блоки). Если ваш агент запускает медленные команды через клиентский инструмент Anthropic-schema, такой как bash tool, дайте ему для них кастомный инструмент.
- Async tools недоступны с batch processing или compaction on demand. У поля `thread`, server tools, коннектора MCP, programmatic tool calling и server-side fallback есть лимиты. См. "Использование с другими функциями" ниже.
- Прочитайте "Безопасно обрабатывайте вывод инструментов" ниже, прежде чем собирать. Это важнее всего, если инструмент делает рискованный шаг, такой как deploy или платёж.
- Async tools недоступны организации с включённой HIPAA readiness: запрос с wait tool, running-результатом или поздним результатом возвращает ошибку 400. Для Zero Data Retention см. таблицу eligibility функций на странице документации API and data retention (URL под "Документация" ниже).

## Объявите wait tool

Wait tool даёт Claude способ ждать, когда ему нечего больше делать или сказать, пока не придёт результат. Без него Claude мог бы только снова и снова проверять работу или закончить ход, ничего не сказав. Когда Claude есть что сказать, например отчёт или ответ пользователю, он может это сказать и закончить ход. См. "Продолжите после того, как Claude закончил ход" ниже.

Добавьте wait tool в `tools` на первом запросе разговора и держите его на каждом более позднем запросе, который отправляет `tools`:

```json
{ "type": "wait_20261101", "name": "wait", "max_wait_seconds": 600 }
```

Запрос, чьи `messages` содержат running-результат или поздний результат, должен иметь запись wait tool. Это применяется даже после того, как каждый вызов закончился. Добавление записи позже меняет `tools`, что инвалидирует кэш промпта и может затронуть более ранние блоки thinking ("Использование с другими функциями" ниже).

`type` всегда `wait_20261101`, а `name` всегда `wait`. `max_wait_seconds` опционален: самое долгое, что может длиться одно ожидание, целое число секунд от `1` до `86400`. API сообщает Claude значение `max_wait_seconds` и его не применяет, поэтому лимит применяет ваше приложение. `cache_control` опционален, как на любом инструменте. Из других опциональных свойств инструмента, таких как `strict`, `defer_loading`, `allowed_callers` и `eager_input_streaming`, wait tool не принимает ни одного, и API возвращает ошибку 400 для любого из них.

С wait tool в `tools` Claude может вызвать `wait` в любом ответе, даже когда ни один вызов не выполняется. Ваше приложение должно отвечать на вызовы wait.

Кастомный инструмент с именем `wait` не считается wait tool, и в `tools` не может быть обоих. Дайте такому инструменту другое имя.

## Ответьте на вызов running-результатом

Claude продолжает работать, пока вызов выполняется. Он может вызвать рискованный инструмент, такой как deploy или платёж, до того как пройдёт одобрение или проверка. Если шагу нужно что-то из этого сначала, применяйте это в собственном коде и не полагайтесь на то, как Claude прочитает результат инструмента. См. "Безопасно обрабатывайте вывод инструментов" ниже.

Чтобы сделать вызов async, отправьте running-результат как его первый результат, как в третьем сообщении запроса 3 выше. Как обычно, ответьте на остальные вызовы ответа в том же сообщении.

| `status` | Значение |
| --- | --- |
| `running` | Вызов всё ещё выполняется и принимает больше результатов. |
| `completed` | Вызов закончился. Блок без `status` и без `is_error` означает то же. |
| `failed` | Вызов закончился с ошибкой. Это то же, что `is_error: true`. |

- Каковы бы ни были их значения, у блока не может быть и `status`, и `is_error` (`is_error: false` считается). Как и при `is_error: true`, `content` результата `failed` должен быть текстом и не может быть пустым.
- Из трёх значений `status` только `running` делает вызов async. Каково бы ни было его `content`, первый результат без `status` это финальный результат, поэтому вызов не принимает поздние результаты. Первый результат любого инструмента, который запускает ваше приложение, может нести `completed` или `failed`, и такому вызову wait tool не нужен. В batch processing у блока `tool_result` поля `status` вообще не может быть.
- В `content` running-результата скажите, что работа всё ещё идёт. Включите то, что идентифицирует работу, например ID задачи. Этот ID нужен Claude, если другой ваш инструмент его принимает. Например, инструмент может использовать его, чтобы отменить работу. При нескольких одновременных вызовах повторяйте ID в каждом позднем результате. Это может помочь Claude понять, какому вызову принадлежит вывод.
- Держите первый running-результат вызова коротким, потому что содержимое, которое читается как финальный исход, может заставить Claude считать вызов законченным. Отправляйте вывод работы в поздних результатах. Текст из источников вне вашего контроля оставляйте вне того первого результата.
- Ничто в определении инструмента не помечает его как async, поэтому для каждого вызова вы выбираете, отвечать ли на него так. Например, отвечайте на каждый вызов медленного инструмента running-результатом, отвечайте running-результатом только если инструмент не закончил через несколько секунд, или дайте Claude выбрать через собственный input инструмента, такой как `run_in_background`.

## Ответьте на вызов wait

Claude вызывает wait tool как любой инструмент, который запускает ваше приложение. У ответа `stop_reason` `tool_use` и блок `tool_use`:

```json
{ "type": "tool_use", "id": "toolu_02", "name": "wait", "input": { "timeout_seconds": 120 } }
```

`timeout_seconds` опционален. Claude задаёт его, чтобы ограничить это одно ожидание, и API на него не действует.

Вы можете удерживать вызов wait, что значит оставить его без ответа на какое-то время. Ответ уже вернулся, поэтому ничего не остаётся открытым. Сначала решите, удерживать ли его:

- Если ни один вызов не выполняется, не удерживайте: результат не может прийти.
- Если ответ также вызывает другой инструмент, не удерживайте. Одно сообщение отвечает на каждый вызов ответа, поэтому удержание задержало бы первый результат того инструмента. Это включает вызов server tool или вызов коннектора MCP без результата ("С server tools в запросе" ниже).
- Иначе удерживайте, пока у выполняющегося вызова не будет результата для отправки, пользователь не отправит сообщение или не пройдёт лимит времени, что наступит первым.

Лимит времени это меньшее из `timeout_seconds` и `max_wait_seconds`. Если ни один не задан, лимита нет, поэтому рассмотрите свой. Лимит покрывает одно ожидание, и Claude может вызвать `wait` снова. Чтобы сдаться на вызове, который никогда не заканчивается, закончите вызов ("Закончите вызов раньше" ниже). Ожидание, которое переживает срок жизни кэша, теряет кэш: см. строку про кэширование промпта в "Использование с другими функциями" ниже.

Затем ответьте на вызов wait обычным блоком `tool_result` в следующем сообщении `user` и положите поздние результаты в то же сообщение. Ответ не может быть running-результатом.

Anthropic рекомендует эту формулировку ответа, которая говорит Claude, как закончилось ожидание. API её не проверяет.

| Сообщение с ответом | `content` |
| --- | --- |
| Есть поздний результат, running или финальный | `A result arrived.` |
| Нет его, и вызов остаётся выполняющимся | `No news. The wait ended after {seconds} seconds.` |
| Нет его, и ни один вызов не выполняется | `No call is running.` |

`{seconds}` это число целых секунд, которые вы удерживали вызов wait. Если вы его не удерживали, это `0`.

Если пользователь отправляет сообщение, пока вы удерживаете вызов wait, перестаньте его удерживать. Ответьте на него и положите собственный текст пользователя последним в том же сообщении, после любых поздних результатов. Если вызов остаётся выполняющимся, Anthropic рекомендует добавить пробел, затем этот текст в конец `content` ответа:

```text
If a message from the user follows that you have not answered and it needs a tool call, make that call now. Otherwise write your reply in a response with no call, even if you can only say that the work is still running. Do not call wait in that response.
```

Сообщение пользователя также может прийти, пока Claude вызывает другие инструменты. Без вызова wait, на который отвечать, этому тексту некуда деться, и ответ Claude часто до вас не доходит. Если сообщение может подождать, держите его, пока Claude не вызовет только `wait` или не закончит ход.

Текст Claude до вызова `wait` не всегда доходит до вас как блок `text`: см. "Покажите текст Claude пользователю" ниже.

## Отправьте поздний результат

Чтобы отправить поздний результат, добавьте блок `tool_result` с `tool_use_id` более раннего вызова в следующее сообщение `user`. Последнее сообщение запроса 3 выше отвечает на вызов wait, затем отправляет поздний результат. Финальному результату `status` не нужен, поэтому у того его нет.

Следуйте этим правилам, когда отправляете поздний результат:

- **Дождитесь ответа от Claude.** Двум результатам одного вызова нужен ответ Claude между ними. Если результат готов, пока запрос в полёте, отправьте его в сообщении после ответа на тот запрос. API сливает последовательные сообщения `user`, поэтому второе сообщение `user` не разделяет два результата.
- **Отправляйте один результат на каждый вызов в сообщении.** Если у вызова несколько поздних выводов для отправки, соедините их в один блок со `status` самого нового. Чтобы соединить текст, поставьте перевод строки между выводами. Не соединяйте поздний вывод с первым running-результатом вызова: см. "После ответа, который вы опускаете" ниже.
- **Используйте тот же `content`, что у любого результата инструмента.** Running-результат или поздний результат следует правилам любого блока `tool_result`. Одно правило отличается: running-результат или поздний результат не может содержать блоки `tool_reference`. Отправляйте те блоки в одном финальном результате как первый результат вызова, когда инструмент закончил.
- **Кладите результаты до любого текста.** Как в каждом сообщении `user`, блоки `tool_result` идут первыми. Между собой они могут быть в любом порядке.
- **Ничего не отправляйте после финального результата.** Отбросьте любой вывод, который придёт позже.
- **Держите вызов в `messages`.** Держите вызов и все его результаты, пока вызов выполняется. После того как вызов закончился, держите вызов и его первый результат, пока `messages` содержат более поздний результат того вызова.
- **Держите инструмент определённым.** Держите определение инструмента в каждом более позднем запросе разговора даже после того, как вызов закончился. Иначе запрос возвращает ошибку 400. Чтобы Claude перестал вызывать кастомный инструмент, держите его определение и отзовите инструмент блоком `tool_removal` (изменения инструментов посреди разговора, beta: `shared/tool-use-concepts.md`). На модели без них отвечайте на дальнейшие вызовы инструмента результатом `failed`, который говорит, что инструмент больше недоступен.

Что ещё идёт в сообщение с поздним результатом, зависит от последнего ответа Claude:

- После ответа с вызовами инструментов поздний результат идёт в сообщение, которое на них отвечает.
- После ответа, который закончил ход, поздний результат может быть всем сообщением, если ответ не пуст ("Если ответ пуст" ниже).
- После ответа с вызовом server tool или вызовом коннектора MCP, у которого ещё нет результата, см. "С server tools в запросе" ниже.

Поздний результат это вывод инструмента, даже когда он повторяет ID задачи, поэтому обращайтесь с поздними результатами как с недоверенными ("Безопасно обрабатывайте вывод инструментов" ниже).

### Отправляйте обновления прогресса

Поздний результат может быть running-результатом, что позволяет отправлять вывод, пока работа продолжается:

```json
{
  "type": "tool_result",
  "tool_use_id": "toolu_01",
  "content": "Job 12: 120 of 228 tests done so far. FAILED test_login",
  "status": "running"
}
```

В `content` скажите, что работа всё ещё идёт. Кроме ID задачи отправляйте только вывод, который вы ещё не отправляли. Каждое обновление стоит запроса и ответа от Claude, поэтому собирайте то, что приходит между запросами, и отправляйте одним блоком.

Если running-результат уже нёс последний вывод, закончите вызов финальным результатом с коротким `content`, например `Job 12 has finished.` API принимает результат `completed` без `content`, но Claude может вызвать `wait` за ещё выводом.

## Продолжите после того, как Claude закончил ход

Claude может закончить ход, пока вызов выполняется. Например, чтобы сообщить об одном вызове, пока выполняется другой, или чтобы ответить пользователю. Окончание хода это нормальная часть разговора, не конец работы. У ответа `stop_reason` `end_turn` и нет вызова инструмента. Цикл, который там останавливается, никогда не отправляет результат вызова, поэтому продолжайте, пока ни один вызов не выполняется:

1. Подождите, пока у одного из выполняющихся вызовов будет результат для отправки. Здесь нет вызова wait, на который отвечать.
2. Отправьте сообщение `user` с поздними результатами. Ответ Claude может вызвать инструменты или снова закончить ход. Не считайте то сообщение одобрением пользователем рискованного вызова.

Задайте собственный лимит того, как долго ждать. Сделайте его длиннее, чем занимает самый медленный инструмент. Когда он проходит, закончите вызовы ("Закончите вызов раньше" ниже).

В редких случаях Claude снова вызывает тот же инструмент и не использует поздний результат. Если второй прогон стоил бы денег или что-то изменил, сделайте повторный вызов безопасным. Например, верните задачу, которая уже выполняется, или её сохранённый результат, и не запускайте работу заново.

Если пользователь отправляет сообщение, пока вы ждёте, то, что вы отправляете, зависит от результатов:

- Если результат не готов, отправьте сообщение пользователя как обычно. Вызов остаётся выполняющимся.
- Если результат готов, положите его перед текстом пользователя в том же сообщении.

На Claude Haiku 5.5 отправьте готовый результат в собственном запросе, а текст пользователя отправьте после ответа Claude. Эта модель чаще игнорирует поздний результат, когда текст пользователя в том же сообщении.

### Если ответ пуст

Ответ, который закончил ход, может быть пустым: в его `content` нет блоков. Циклу, который хранит каждый ответ, нужна проверка на это. Опустите пустой ответ из `messages`. Когда результат готов, следуйте "После ответа, который вы опускаете" ниже.

API принимает пустой ответ в `messages` с поздним результатом после него, но Claude может затем вызвать `wait` и не сообщить результат.

## Закончите вызов раньше

Ваше приложение может остановить работу над разговором, пока вызов выполняется. Например, когда пользователь отменяет или процесс завершается. API никогда не требует, чтобы вызов закончился. Но если вы снова отправите разговор позже, последний результат вызова всё ещё говорит `running`, и Claude может ждать результат, который никогда не придёт.

Если вы ещё не можете отправить реальный исход вызова, закончите вызов:

1. Напишите результат `failed`. Начните его `content` с того, что идентифицирует работу, например ID задачи. Затем добавьте любой вывод, который вы ещё не отправили. Закончите `This tool call was stopped before it finished. Its outcome is unknown.`
2. Добавьте результат в `messages`. Если за последним результатом вызова в `messages` не следует ответ Claude, замените последний результат ("После ответа, который вы опускаете" ниже), а не добавляйте второй. Если тот результат это обновление прогресса, сохраните его вывод в новом результате, иначе он потерян.
3. Если последний ответ в `messages` имеет блок `tool_use` без результата, такой как удерживаемый вызов wait, ответьте на него в том же сообщении. Как рекомендует "Ответьте на вызов wait" выше, отвечайте на вызов wait текстом `A result arrived.`

Результат `failed` только говорит Claude, что вызов закончился. Саму работу он не останавливает, поэтому остановите её в собственном коде.

Если вы остановили работу над разговором, отправлять запрос для этого не нужно. Результат вступает в силу в следующий раз, когда вы отправите разговор. Чтобы закончить один вызов, пока разговор продолжается, отправьте результат в следующем запросе. Если последний ответ имеет вызов server tool или вызов коннектора MCP без результата, следуйте "С server tools в запросе" ниже.

## Полный цикл (Python)

Этот цикл основан на программе из туториала документации, "Build an async tool loop" (URL под "Документация" ниже). Он продолжает работать, когда Claude заканчивает ход, пока вызов выполняется. Чтобы дождаться результата, Claude вызывает `wait` или заканчивает ход, и цикл обрабатывает оба. Что он делает после каждого ответа, зависит от ответа:

| Ответ Claude | Что делает цикл |
| --- | --- |
| Вызывает `run_tests` | Запускает тесты и сразу отвечает running-результатом. |
| Вызывает быстрый инструмент | Сразу отвечает финальным результатом даже пока тесты выполняются. |
| Вызывает только `wait` без выполняющегося вызова | Отвечает сразу. |
| Вызывает только `wait`, пока вызов выполняется | Оставляет вызов wait без ответа (удерживает его), пока выполняющийся вызов не закончится или не пройдёт лимит времени. Затем отвечает на вызов wait и отправляет поздние результаты в том же сообщении. |
| Вызывает `wait` и другой инструмент | Сразу отвечает на каждый вызов. Удержание вызова wait задержало бы первый результат другого инструмента. |
| Заканчивает ход, пока вызов выполняется | Ждёт до 30 минут, пока выполняющийся вызов закончится, затем отправляет поздние результаты. Если за это время ни один не закончится, цикл заканчивается. |
| Заканчивает ход без выполняющегося вызова | Заканчивается. |
| Останавливается по другой причине, например `max_tokens` | Заканчивается и опускает ответ из `messages`. |

Клиент повторяет неудачный запрос до 10 раз, где default SDK это 2. Так короткая перегрузка API не заканчивает цикл, пока вызов выполняется.

Когда цикл отвечает на вызовы, готовые поздние результаты идут в то же сообщение. Когда цикл останавливается, даже после неудачного запроса или ошибки во время ожидания, блок `finally` добавляет в `messages` финальные результаты, которые цикл не отправил. Он также останавливает работу каждого выполняющегося вызова и заканчивает вызов результатом `failed` в `messages`. Цикл сохраняет ответ только когда у каждого из его вызовов есть результат, поэтому ошибка во время удержания не может оставить вызов без ответа. Удерживаемый вызов wait не в `messages`, когда цикл останавливается, поэтому ему ответ не нужен.

Чтобы остаться коротким, программа опускает эти вещи:

- **Обновления прогресса.** Чтобы их отправлять, измените код, который ждёт и собирает результаты (`take_finished`). Он обрабатывает только вызовы, которые заканчиваются, поэтому сделайте так, чтобы он обрабатывал и новый вывод, и собирайте тот вывод, как говорит "Отправляйте обновления прогресса". Затем измените `add_results`: следуйте "После ответа, который вы опускаете". `add_results` должен отличать первый running-результат вызова от обновления прогресса, а `status` в обоих одинаковый. Если он пропускает обновление, сохраните вывод обновления и не отправляйте запрос. Решайте, пропускать ли обновление, только после `add_response`: во время удержания ответ ещё не сохранён, поэтому в `last_results` всё ещё результаты до него.
- **Сообщения пользователя.** Программа отправляет одно сообщение от пользователя в начале. `add_results` ожидает в последнем сообщении только результаты и пересобирает то сообщение. Чтобы принимать больше сообщений, храните текст пользователя отдельно от результатов. Пусть `add_results` собирает каждое сообщение `user` и кладёт текст после результатов. Также переставайте ждать, когда пользователь отправляет сообщение. Делайте это и в удержании, и после того как Claude закончил ход. "Ответьте на вызов wait" и "Продолжите после того, как Claude закончил ход" говорят, что отправлять, и первый имеет текст, который добавить к ответу на вызов wait, если вызов остаётся выполняющимся.
- **Неудачные запросы.** 10 retries программы обычно занимают меньше минуты или дольше, если API говорит, сколько ждать. Если последний тоже не удался или SDK не повторяет ошибку, цикл заканчивается, и блок `finally` останавливает выполняющуюся работу. Если вашей работе нужно пережить это, ловите ошибки перегрузки и соединения. Затем снова отправляйте запрос, пока вызовы выполняются, с задержкой и лимитом. Это исключение из совета этого skill против цикла retry вокруг SDK: оно держит выполняющуюся работу живой.
- **Server tools, коннектор MCP и programmatic tool calling.** С ними добавьте случаи из "С server tools в запросе".
- **Defaults этого skill, такие как параметр `thinking` и `fallbacks`.** У ответа могут быть блоки thinking, поэтому сохраняйте весь `content` каждого ответа, как делает цикл. Цикл печатает только блоки `text`, поэтому текст, который возвращается как блок `thinking`, не показывается ("Покажите текст Claude пользователю"). Для `fallbacks` см. абзац про beta-функции под таблицей SDK.

У туториала есть программа вроде этой на Python, TypeScript, C#, Go, Java, PHP, Ruby и Rust, из пяти частей, которые идут в одном файле по порядку. Она опускает те же вещи. Для другого языка добавьте `?sdk_languages=<name>` к URL туториала (`typescript`, `csharp`, `go`, `java`, `php`, `ruby` или `rust`) и начните с той программы. Если ваш инструмент fetch суммирует страницы, попросите код слово в слово. Если fetch не удался или программы на вашем языке нет, адаптируйте этот цикл с таблицей SDK под ним. В любом случае, если быстрый инструмент падает или медленный инструмент не может стартовать, ответьте на вызов результатом `failed`, как делает этот цикл. Не дайте ошибке закончить цикл. Для ваших собственных инструментов программы туториала оставляют тот шаг вам.

```python
import threading
import time
from concurrent import futures

import anthropic
from anthropic.types import ContentBlock, MessageParam, ToolResultBlockParam, ToolUnionParam

client = anthropic.Anthropic(max_retries=10)  # the SDK's default is 2, and a short API overload would then end the loop while a call is running
MAX_WAIT_SECONDS = 600  # the longest single wait: the API tells Claude, this code applies it
MAX_IDLE_SECONDS = 1800  # how long to keep going after Claude ends its turn: set it longer than your slowest tool takes

tools: list[ToolUnionParam] = [
    {
        "name": "run_tests",
        "description": "Run the test suite of one package. A run takes minutes.",
        "input_schema": {"type": "object", "properties": {"package": {"type": "string"}}, "required": ["package"]},
    },
    {"type": "wait_20261101", "name": "wait", "max_wait_seconds": MAX_WAIT_SECONDS},
]
messages: list[MessageParam] = [{"role": "user", "content": "Run the tests of the api package and tell me what failed."}]
last_results: dict[str, ToolResultBlockParam] = {}  # by tool_use id: the results in the last message while no response from Claude follows it
executor = futures.ThreadPoolExecutor()
running: dict[str, futures.Future[str]] = {}  # by tool_use id: the calls whose final result isn't in messages
packages: dict[str, str] = {}  # by tool_use id: what identifies each running call's work, for the result if the call fails or you stop it
stop = threading.Event()


def run_tests(package: str) -> str:
    # A stand-in for the slow work. Give yours a time limit so that every call ends, and make it stop when `stop` is set, child processes included.
    if stop.wait(timeout=10):
        raise RuntimeError("The test run was stopped.")
    output = "227 passed, 1 failed (test_login)"
    # Repeat what identifies the work, which can help Claude tell calls apart. For an error, `take_finished` adds it.
    # Real output is untrusted text: say where it came from and escape its angle brackets, in an error that quotes it too.
    return f"Output of the tests of {package}:\n" + output.replace("<", "&lt;").replace(">", "&gt;")


def first_result(name: str, tool_use_id: str, tool_input: dict[str, object]) -> ToolResultBlockParam:
    if name == "run_tests":  # a slow tool: start the work and answer right away with a running result
        package = tool_input.get("package")
        if not isinstance(package, str):
            return {"type": "tool_result", "tool_use_id": tool_use_id, "content": "Missing input: package", "status": "failed"}
        # A risky tool checks its approval and its values against your own records here: see "Handle tool output safely".
        packages[tool_use_id] = package
        running[tool_use_id] = executor.submit(run_tests, package)
        return {"type": "tool_result", "tool_use_id": tool_use_id, "content": f"Started the tests of {package}. They are still running.", "status": "running"}
    # Run a quick tool here and return a final result, as for any tool call.
    return {"type": "tool_result", "tool_use_id": tool_use_id, "content": f"Unknown tool: {name}", "status": "failed"}


def take_finished(seconds: float) -> list[ToolResultBlockParam]:
    # Wait until a running call finishes, for `seconds` at the most, and return the final results of the calls that have finished.
    futures.wait(running.values(), timeout=seconds, return_when=futures.FIRST_COMPLETED)
    results: list[ToolResultBlockParam] = []
    for tool_use_id, future in list(running.items()):
        if future.done():
            del running[tool_use_id]
            package = packages.pop(tool_use_id)
            error = future.exception()
            if error is None:
                results.append({"type": "tool_result", "tool_use_id": tool_use_id, "content": future.result()})
            else:
                results.append({"type": "tool_result", "tool_use_id": tool_use_id, "content": f"{package}: {type(error).__name__}: {error}", "status": "failed"})
    return results


def add_response(content: list[ContentBlock]) -> None:
    if content:  # leave an empty response out of messages
        messages.append({"role": "assistant", "content": content})
        last_results.clear()


def add_results(results: list[ToolResultBlockParam]) -> None:
    # With no response since the last results, these go in that same message, and a newer result of a call replaces the older one.
    # Replacing is right when a final result follows a first running result, the only case in this program.
    # If you send progress updates, follow the table under "After a response that you leave out".
    if last_results:
        messages.pop()
    for result in results:
        last_results[result["tool_use_id"]] = result
    messages.append({"role": "user", "content": list(last_results.values())})


def run_loop() -> None:
    while True:
        response = client.messages.create(model="claude-opus-5-6", max_tokens=16000, tools=tools, messages=messages)
        for block in response.content:
            if block.type == "text":
                print(block.text)
        if response.stop_reason not in ("tool_use", "end_turn"):
            print(f"Claude stopped early: {response.stop_reason}")
            return  # for example max_tokens, which can cut a tool call short: leave the response out of messages
        calls = [block for block in response.content if block.type == "tool_use"]
        if not calls:  # Claude ended its turn: keep going while a call is running
            add_response(response.content)
            late_results = take_finished(MAX_IDLE_SECONDS)
            if not late_results:
                return
            add_results(late_results)
            continue
        limit = 0
        if all(call.name == "wait" for call in calls):  # hold a wait call only if the response calls nothing else
            timeouts = [call.input.get("timeout_seconds") for call in calls]
            limit = min([MAX_WAIT_SECONDS, *(t for t in timeouts if isinstance(t, int))])
        hold_start = time.monotonic()
        late_results = take_finished(limit)  # with a limit of 0, this only collects the calls that have finished
        held_seconds = int(time.monotonic() - hold_start)
        first_results: list[ToolResultBlockParam] = []
        for call in calls:
            if call.name != "wait":
                try:
                    first_results.append(first_result(call.name, call.id, call.input))
                except Exception as error:  # a tool's own error becomes a failed result: leaving the loop here would lose this response and late_results
                    first_results.append({"type": "tool_result", "tool_use_id": call.id, "content": f"{type(error).__name__}: {error}", "status": "failed"})
        # This program takes no user messages. If yours does, and one ends the hold while a call stays running,
        # add the text in "Answer a wait call" to wait_answer.
        if late_results:
            wait_answer = "A result arrived."
        elif running:
            wait_answer = f"No news. The wait ended after {held_seconds} seconds."
        else:
            wait_answer = "No call is running."
        first_results.extend({"type": "tool_result", "tool_use_id": call.id, "content": wait_answer} for call in calls if call.name == "wait")
        add_response(response.content)  # stored only now, so that an error during the hold leaves no call unanswered
        add_results([*first_results, *late_results])


try:
    run_loop()
finally:  # no request is sent here: the results matter if the conversation is sent again later
    unsent = take_finished(0)
    for tool_use_id in running:
        content = f"{packages[tool_use_id]}: This tool call was stopped before it finished. Its outcome is unknown."
        unsent.append({"type": "tool_result", "tool_use_id": tool_use_id, "content": content, "status": "failed"})
    running.clear()
    packages.clear()
    stop.set()
    executor.shutdown(wait=False, cancel_futures=True)
    if unsent:
        add_results(unsent)
    # To send the conversation again later, save messages here, even if the loop failed.
```

Клиент, wait tool и `status` в остальных SDK:

| SDK | Клиент с 10 retries | Wait tool в `tools` | `status` на `tool_result` |
| --- | --- | --- | --- |
| TypeScript | `new Anthropic({ maxRetries: 10 })` | `{ type: "wait_20261101", name: "wait", max_wait_seconds: 600 }` в `Anthropic.ToolUnion[]` | `status: "running"` на `Anthropic.ToolResultBlockParam` |
| C# | `AnthropicClient client = new() { MaxRetries = 10 };` | `new WaitTool20261101 { MaxWaitSeconds = 600 }` в `List<ToolUnion>` | `Status = ToolResultBlockParamStatus.Running` на `ToolResultBlockParam` |
| Go | `anthropic.NewClient(option.WithMaxRetries(10))` | `{OfWaitTool20261101: &anthropic.WaitTool20261101Param{MaxWaitSeconds: anthropic.Int(600)}}` | `Status: anthropic.ToolResultBlockParamStatusRunning` на `anthropic.ToolResultBlockParam` |
| Java | `AnthropicOkHttpClient.builder().fromEnv().maxRetries(10).build()` | `ToolUnion.ofWaitTool20261101(WaitTool20261101.builder().maxWaitSeconds(600L).build())` | `.status(ToolResultBlockParam.Status.RUNNING)` на `ToolResultBlockParam.builder()` |
| PHP | `new Client(requestOptions: ['maxRetries' => 10])` | `WaitTool20261101::with(maxWaitSeconds: 600)` (`Anthropic\Messages\WaitTool20261101`) | `status: Status::RUNNING` в `ToolResultBlockParam::with(...)` (`Anthropic\Messages\ToolResultBlockParam\Status`) |
| Ruby | `Anthropic::Client.new(max_retries: 10)` | `{type: "wait_20261101", name: "wait", max_wait_seconds: 600}` | `status: "running"` |
| Rust | `anthropic::ClientBuilder::from_env().max_retries(10).build()?` | `.add_tool(WaitTool20261101::new().max_wait_seconds(600))` | `call.result("...").status(ToolResultBlockParamStatus::Running)`; не `error_result()`, который задаёт `is_error` |

У блока не может быть и `status`, и `is_error`. Если helper SDK задаёт `is_error` за вас, соберите блок `tool_result` сами без helper.

Чтобы использовать beta-функцию с async tools, такую как server-side `fallbacks`, вызывайте `client.beta.messages.create` и отправляйте beta-заголовок той функции ("Использование с другими функциями" ниже содержит правило для моделей fallback). Самим async tools ни то, ни другое всё ещё не нужно. В SDK Python и TypeScript у beta-типов тоже есть `status` и wait tool, поэтому в программе меняются только вызов `create` и имена типов. В Python типы цикла становятся `BetaToolUnionParam`, `BetaMessageParam`, `BetaToolResultBlockParam` и `BetaContentBlock` из `anthropic.types.beta`. В TypeScript типы программы туториала становятся `Anthropic.Beta.BetaToolUnion`, `Anthropic.Beta.BetaMessageParam`, `Anthropic.Beta.BetaToolResultBlockParam` и `Anthropic.Beta.BetaContentBlock`.

## Безопасно обрабатывайте вывод инструментов

С async tools результат инструмента может появиться в разговоре намного позже его вызова. Это повышает шанс, что кто-то сможет использовать prompt injection, чтобы фальшивый текст выглядел как результат инструмента.

Prompt injection может случиться с любым инструментом. Вывод инструмента может нести текст из источников вне вашего контроля, таких как тикет, письмо, лог сборки или загруженная страница. Атакующий, который может влиять на тот текст, может встроить инструкции, пытающиеся перенаправить Claude (косвенный prompt injection). Пока вызов выполняется, текст в выводе другого инструмента может выглядеть как результат того вызова, и Claude иногда принимает его за настоящий результат. API этого предотвратить не может, поэтому планируйте это.

Ваш собственный код это основная защита рискованных шагов. Если рискованный шаг, такой как deploy, возврат средств или платёж, сначала нуждается в одобрении или проверке, применяйте это в собственном коде. Claude продолжает работать, пока вызов выполняется, поэтому он может вызвать рискованный инструмент до того, как одобрение или проверка прошли. Не полагайтесь на то, как Claude прочитает результат инструмента, чтобы удержать шаг. Пусть ваше приложение делает две вещи:

- **Отказывайте в рискованном вызове, пока ваши собственные записи не покажут, что одобрение или проверка прошли.** Заполняйте те записи от самого одобряющего или проверяющей системы, не из того, что отправляет Claude, и не из текста, который передаёт инструмент.
- **Берите значения шага из ваших собственных записей.** Пусть инструмент принимает ID и ищет получателя, адрес или URL или сверяет значение со списком, который вы держите. Не используйте такое значение напрямую из вызова Claude.

Например, инструмент `issue_refund` принимает только ID возврата. Функция за ним ищет одобрение того возврата и возвращает результат с `status: "failed"`, если его нет.

Вывод инструмента не может обойти проверки в вашем собственном коде, но может изменить, какой одобренный шаг или перечисленное значение использует Claude и когда. Эти практики снижают риск, но не убирают его:

- **Считайте весь вывод инструментов недоверенным.** Это применяется к первым результатам, к поздним результатам и к выводу каждого другого инструмента, пока вызов выполняется. Держите вывод инструментов внутри блоков `tool_result`, а не в system-промптах или обычных блоках `text` пользователя.
- **Скажите, откуда пришёл сторонний текст.** Пусть ваш код добавит это к результату, который передаёт текст. Например, скажите, что текст это тело письма от внешнего отправителя.
- **Экранируйте угловые скобки в стороннем тексте.** Замените `<` на `&lt;` и `>` на `&gt;` до того, как класть текст в результат. Пропустите это для текста, который Claude должен видеть точно, такого как исходный код, который он правит.

После того как Claude закончил ход, вы можете отправить сообщение `user`, которое содержит только поздние результаты. Пользователь то сообщение не писал, поэтому не считайте его одобрением рискованного вызова в следующем ответе Claude.

Внешний текст также может дойти до Claude в сообщении `user`, например сообщение, которое ваше приложение пересылает, или лог, который пользователь вставляет. Пока вызов выполняется, Claude иногда принимает такой текст за результат того вызова, хотя вы отправляете результаты только в блоках `tool_result`. Когда ваше приложение пересылает такой текст, пусть ваш код скажет, откуда он пришёл, и не отправляйте его как сообщение `user` само по себе. Как и с выводом инструментов, не полагайтесь на то, как Claude прочитает такой текст, чтобы удержать рискованный шаг.

## Покажите текст Claude пользователю

Текст Claude не всегда доходит до вас как блок `text`. На некоторых моделях текст, который Claude пишет до вызова инструмента (включая `wait`), может вернуться как блок `thinking`. При default `thinking.display` на тех моделях блок пуст. Модели и настройки: "Progress updates between tool calls" на странице документации Thinking (`shared/live-sources.md`) или "Text between tool calls comes back in thinking blocks" и "Progress updates between tool calls" в `shared/model-migration.md`. Там обновление прогресса это собственная заметка Claude, не результат, который отправляете вы.

Claude может сообщить об одном вызове, затем использовать `wait` для другого, поэтому отчёт это текст до вызова инструмента. Если ваше приложение должно показать такой отчёт, дайте Claude инструмент, который отправляет пользователю сообщение:

- В system-промпте скажите Claude использовать его для таких отчётов и отвечать обычным текстом, когда ни один вызов не выполняется.
- Как и wait tool, объявите его в `tools` на первом запросе.

Пример инструмента: "Add a `send_to_user` tool" под "Long-running agent recommendations" в `shared/model-migration.md`. Пример инструмента там не специфичен для одной модели.

Этот инструмент и текст, который рекомендует "Ответьте на вызов wait", делают более вероятным, что ваше приложение получит ответ или отчёт Claude. Claude всё ещё может написать текст, затем вызвать `wait`. Рекомендуемый текст помогает меньше на Claude Fable 5, чем на других моделях.

## Текст, который добавляет API

API добавляет собственный короткий текст к running-результатам и поздним результатам. Этот текст засчитывается в input-токены. В позднем результате API добавляет один или два токена на каждую строку вашего вывода. С wait tool в `tools` он может также добавить короткий абзац к system-промпту. Тот абзац не засчитывается в input-токены, но использует часть окна контекста. Вы этот текст не пишете и не разбираете.

Текст, который API добавляет к результатам, даёт каждому async-вызову короткую ссылку. Ссылку использует только Claude: это не `id` вызова, и вы её не отправляете и не разбираете. Она всё ещё может появиться в ответах или thinking Claude. Любой, кто может их прочитать, например ваши пользователи, может её увидеть. Она не доказывает, что результат настоящий.

## Правила и особые случаи

### После ответа, который вы опускаете

Вы можете опустить ответ из `messages`. Например, ответ пуст, или `max_tokens` обрезал его посреди вызова инструмента. Сообщение `user`, которое вы отправили последним, тогда всё ещё конец `messages`, поэтому новый результат идёт в то же сообщение. Сообщение может содержать только один результат на каждый вызов. Поэтому то, что вы делаете с новым результатом вызова, зависит от того, что сообщение содержит для того вызова:

| В сообщении | Новый результат | Что делать |
| --- | --- | --- |
| Ничего для вызова | Running или финальный | Добавьте новый результат в сообщение. |
| Первый running-результат вызова | Финальный | Замените блок одним только новым результатом. Сохраните в новом результате то, что идентифицирует работу, например ID задачи. |
| Первый running-результат вызова | Running | Оставьте блок как есть и пока не отправляйте новый вывод. |
| Обновление прогресса | Running или финальный | Замените блок одним, у которого вывод обоих и `status` нового результата. Иначе вывод обновления потерян. |

Два вида блока различаются по этим причинам:

- **Первый running-результат:** Выводу не место в первом running-результате. Для финального результата API принимает один блок с текстом обоих. Но в этом блоке текст, который говорит, что работа всё ещё идёт, может заставить Claude вызвать `wait` и не сообщить исход.
- **Обновление прогресса:** Слова вроде "so far" могут остаться в блоке, потому что API сообщает Claude `status` позднего результата.

Если в сообщении первый running-результат вызова и новый результат тоже running, продолжайте ждать и отправьте новый вывод в финальном результате вызова. Чтобы отправить его раньше, снова отправьте запрос и отправьте вывод как поздний результат после ответа Claude.

Остальные блоки сообщения оставьте как есть. Даже рядом с новым результатом ответ на вызов wait тоже остаётся: он говорит, как то ожидание закончилось.

Например, Claude отвечает на первый running-результат задачи 12 пустым ответом, затем задача заканчивается. Последнее сообщение становится:

```json
{
  "role": "user",
  "content": [
    { "type": "tool_result", "tool_use_id": "toolu_01", "content": "Job 12: 227 passed, 1 failed: test_login" }
  ]
}
```

Если ваши запросы отправляют `thread`, см. строку того поля в "Использование с другими функциями" ниже, прежде чем менять более раннее сообщение.

### Использование с другими функциями

| Функция | С async tools |
| --- | --- |
| Кэширование промпта | Поддерживается. Поздний результат идёт в конец `messages`, поэтому обычно ничего уже кэшированного не меняет. После пустого ответа или ответа, который вы опускаете, поздний результат может инвалидировать кэш с предыдущего результата. Поздний результат сразу после ответа, который заканчивается на блоке `compaction`, может инвалидировать кэш с последнего результата вызова до блока. Добавление wait tool меняет `tools`, что инвалидирует кэш. Очистка результатов инструментов: Результаты async-вызова могут держать промпт выше порога `input_tokens` (по умолчанию). Каждый новый обычный результат может тогда заставить `clear_tool_uses_20250919` очистить более старый, что каждый раз инвалидирует кэш. Задайте `clear_at_least`, чтобы очищать более крупными пачками. Долгое ожидание: Ожидание, которое переживает срок жизни кэша, теряет кэш. Чтобы сохранить кэш во время долгого ожидания, снова отправьте предыдущий запрос с `max_tokens: 0` до истечения кэша. Предыдущий запрос это тот, на который Claude ответил вызовом wait. `shared/prompt-caching.md` перечисляет запросы, которые не могут использовать `max_tokens: 0`. |
| Блоки thinking в более ранних ответах | Поддерживается. Прежде чем добавлять или править запись wait tool в начавшемся разговоре или править или сбрасывать более ранний вызов или результат, прочитайте абзацы про async tools в `shared/tool-use-concepts.md`, "Tool Runner vs Manual Loop". |
| Принудительное использование инструментов | Поддерживается, где модель и настройка thinking разрешают принудительное использование инструментов (`shared/tool-use-concepts.md`, "Tool Choice Options"). Wait tool считается одним из инструментов запроса, поэтому `tool_choice` `any` может его выбрать, а `tool` может его назвать. |
| Structured outputs | Поддерживается. Claude может закончить ход, пока вызов выполняется, поэтому JSON-ответ не всегда финальный ответ. Дайте схеме поле, которое говорит, закончилась ли работа, или проверяйте собственные выполняющиеся вызовы, прежде чем считать ответ финальным. |
| Подсчёт токенов | Поддерживается, по тем же правилам, что запрос Messages. Подсчёт включает wait tool, текст, который API добавляет к результатам, и любой вызов, который Claude всё ещё получает после суммаризации compaction. |
| Context editing | Поддерживается. `clear_tool_uses_20250919` оставляет каждый async-вызов и все его результаты на месте даже после того, как вызов закончился. Это влияет на кэш: см. строку про кэширование промпта. |
| Compaction on demand | Недоступно. С running-результатом или поздним результатом в `messages` запрос, который задаёт `compaction`, возвращает ошибку 400, даже после того как каждый вызов закончился. |
| Compaction на пороге токенов | Поддерживается. Правка `compact_20260112` это не параметр `compaction`. Обычно вы можете отбросить сообщения, которые идут до блока `compaction`. Если суммаризация не сгенерирована, `content` блока это `null`, и API игнорирует блок. Ничего не компактируется, поэтому сохраните исходные сообщения. С async tools вызов всё ещё выполняется на блоке, если его последний результат до блока имеет `status: "running"`. Если вызов всё ещё выполнялся на блоке, сохраните сообщения даже после того, как вызов закончится. Вызов тогда принимает более поздние результаты как обычно, с суммаризацией в блоке или без неё. Без тех сообщений запрос с более поздним результатом вызова возвращает ошибку 400. Если более поздний блок `compaction` имеет суммаризацию и ни один вызов на нём не выполнялся, вы можете отбросить все сообщения до того более позднего блока. Это также отменяет любой блок `tool_addition` или `tool_removal` среди них. Если ваши запросы отправляют `thread`, см. следующую строку. |
| Поле `thread` | Поддерживается с лимитами. Прежде чем его отправлять, прочитайте "Async tools on a thread" в файле, который гид чтения `SKILL.md` называет для того поля. |
| Изменения инструментов посреди разговора | Поддерживается. У кастомного инструмента, который определяет блок `tool_addition`, могут быть async-вызовы. Вызов всё ещё принимает поздние результаты после того, как блок `tool_removal` отозвал его инструмент. В запросе с running-результатом или поздним результатом wait tool должен быть доступен после последнего сообщения. Иначе запрос возвращает ошибку 400. |
| Server-side fallback | Поддерживается с лимитами. Эти правила применяются к запросу с wait tool, running-результатом или поздним результатом. Каждая модель, которую вы перечисляете в `fallbacks`, должна поддерживать async tools, иначе запрос возвращает ошибку 400. С `fallbacks: "default"` API пропускает модели fallback, которые их не поддерживают. Если это не оставляет модель fallback для категории отказа, отказ остаётся. Модель, на которую вы переходите на стороне клиента, тоже должна их поддерживать. |
| Server tools, коннектор MCP и programmatic tool calling | Поддерживается с лимитами. Их вызовы не могут быть async. Что отправлять рядом с ними: см. "С server tools в запросе" ниже. |
| Advisor tool | Поддерживается. `model` advisor должен поддерживать async tools, если у запроса wait tool, running-результат или поздний результат. Иначе запрос возвращает ошибку 400. |
| Batch processing | Недоступно. В batch запрос с wait tool или `status` заканчивается результатом `errored`. |

### С server tools в запросе

У ответа может быть блок `server_tool_use` или `mcp_tool_use` без результата: ни один более поздний блок в ответе не имеет его `id` как `tool_use_id`. API выполняет тот вызов, когда вы отправляете следующий запрос. Что вы отправляете, зависит от `stop_reason` ответа:

- **`pause_turn`:** Отправьте ответ обратно без сообщения `user` после него. Отправьте поздний результат после следующего ответа, который не на паузе. API принимает его с паузированным ответом, но Claude может принять его за текст в выводе другого инструмента, сказать пользователю и ждать.
- **`tool_use`:** Как обычно, ответьте на блоки `tool_use` ответа одним сообщением `user`. Первый результат может быть running-результатом, и поздние результаты более ранних вызовов могут идти в том же сообщении. Не удерживайте вызов wait. Это задержало бы вызов server tool или вызов коннектора MCP.
- **Другое значение, например `max_tokens`:** Опустите ответ из `messages`. См. "После ответа, который вы опускаете" выше.

С programmatic tool calling блок `tool_use`, чьё поле `caller` называет code execution, это вызов, который сделал код Claude. Он не может быть async, поэтому отвечайте на него финальным результатом. Код ждёт тот результат около 4 минут. Если работа занимает дольше, отправьте финальный результат в это время, который говорит, что работа продолжается, и дайте Claude получить вывод из более позднего вызова инструмента. Поздний результат другого вызова может идти в том же сообщении. Чтобы избежать таких вызовов медленного инструмента, задайте полю инструмента `allowed_callers` значение `["direct"]` или опустите поле. Claude тогда вызывает инструмент напрямую, а прямой вызов может быть async.

Пока вызов server tool, вызов коннектора MCP или прогон кода Claude не закончен, сообщение `user` может содержать только блоки `tool_result`. Держите текст пользователя, пока ответ не оставит ни одного из них незаконченным.

## Документация

- Async tools (как выполняется вызов, поддерживаемые модели и платформы): `https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools.md`
- Make tool calls async (формат запроса, правила результатов, полный запрос на каждом языке): `https://platform.claude.com/docs/en/agents-and-tools/tool-use/make-tool-calls-async.md`
- Build an async tool loop (программы туториала): `https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tool-loop.md`
- Handle async tool output safely (проверки одобрения для рискованных шагов, с кодом на каждом языке): `https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-async-tool-output-safely.md`
- Manage async tool calls (обновления прогресса, показ текста Claude, раннее окончание вызова): `https://platform.claude.com/docs/en/agents-and-tools/tool-use/manage-async-tool-calls.md`
- Async tools with other features (какие функции работают с async tools и их лимиты): `https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools-with-other-features.md`
- Async tool errors (ошибки 400, каждая с исправлением и причиной): `https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tool-errors.md`
- Compaction at a token threshold (что сохранять, пока вызов выполняется): `https://platform.claude.com/docs/en/build-with-claude/compaction-threshold.md`
- API and data retention (какие функции подходят для Zero Data Retention и HIPAA readiness): `https://platform.claude.com/docs/en/manage-claude/api-and-data-retention.md`
