# Понятия Tool Use

Этот файл покрывает концептуальные основы tool use с Claude API. Для примеров кода на конкретных языках см. папки `python/`, `typescript/` или другие языковые папки. Для эвристик, какие tools открывать, как управлять контекстом в долгоживущих агентах и какая стратегия кэширования, см. `agent-design.md`.

## Tools, определённые пользователем

### Структура определения инструмента

> **Заметка:** При использовании Tool Runner (beta) схемы tools генерируются автоматически из сигнатур ваших функций (Python), Zod-схем (TypeScript), аннотированных классов (Java), тегов struct `jsonschema` (Go) или подклассов `BaseTool` (Ruby). Сырой формат JSON Schema ниже для ручного подхода, включая PHP `BetaRunnableTool`, который оборачивает run-closure вокруг схемы, написанной вручную, или SDK без поддержки tool runner.

Каждому инструменту нужны имя, описание и JSON Schema его входов:

```json
{
  "name": "get_weather",
  "description": "Get current weather for a location",
  "input_schema": {
    "type": "object",
    "properties": {
      "location": {
        "type": "string",
        "description": "City and state, e.g., San Francisco, CA"
      },
      "unit": {
        "type": "string",
        "enum": ["celsius", "fahrenheit"],
        "description": "Temperature unit"
      }
    },
    "required": ["location"]
  }
}
```

**Лучшие практики для определений tools:**

- Используйте ясные, описательные имена (например, `get_weather`, `search_database`, `send_email`)
- Пишите подробные описания: Claude использует их, чтобы решить, когда использовать инструмент. Будьте **предписывающими насчёт *когда* его вызывать**, не только что он делает (например, "Call this when the user asks about current prices or recent events"). На недавних моделях Opus, которые тянутся к tools более консервативно, условия срабатывания в описании дают измеримый подъём should-call rate.
- Включите описания для каждого свойства
- Используйте `enum` для параметров с фиксированным набором значений
- Пометьте действительно обязательные параметры в `required`; сделайте остальные необязательными с defaults

---

### Eager input streaming (default для потоковых запросов с клиентскими tools)

По умолчанию API **буферизует и валидирует каждый параметр tool-input**, прежде чем испустить для него любой `input_json_delta`. Для маленького `{"location": "Paris"}` это невидимо; для инструмента, который принимает тело файла, блок кода или документ, ничего не приходит, пока весь параметр не сгенерирован (параметр на 20K токенов это многоминутный молчаливый разрыв на потоке). Установка `eager_input_streaming: true` на инструменте выключает ту буферизацию для того инструмента: фрагменты стримятся по мере генерации, первый фрагмент прибывает сразу, и фрагменты длиннее. События те же (`content_block_start` -> `input_json_delta` × N -> `content_block_stop`): меняются только тайминг и гарантия валидации. На Claude Opus 5.6 и Claude Sonnet 5.6 инструмент, который также задаёт `strict: true`, всё ещё проверяется, и его input может прийти целиком в конце.

**Правило по умолчанию:** когда запрос стримится (`client.messages.stream(...)`, `stream=True`, tool runner со стримингом включённым) и определяет tools пользователя, задайте `eager_input_streaming: true` на каждом из тех tools. Не задавайте его на непотоковых запросах (он игнорируется), на серверных tools (`web_search`, `code_execution`, `mcp_toolset` и т.д.: это не валидное поле там) или когда у клиента нет способа обработать невалидный JSON.

```json
{
  "name": "write_file",
  "description": "Write text to a file",
  "eager_input_streaming": true,
  "input_schema": {
    "type": "object",
    "properties": {
      "path": {"type": "string"},
      "contents": {"type": "string", "description": "Full file contents"}
    },
    "required": ["path", "contents"]
  }
}
```

Tool runner: Python `@beta_tool(eager_input_streaming=True)` прокидывает его. TypeScript `betaZodTool()` и `betaTool()` принимают его как опцию в `@anthropic-ai/sdk` 0.136.0 и новее; на более старых версиях используйте `const tool = { ...betaZodTool({...}), eager_input_streaming: true }`. Go/Java/Ruby/C#/PHP: поле на типе параметра инструмента (`EagerInputStreaming`, `.eagerInputStreaming(true)`, `'eagerInputStreaming' => true`, `eager_input_streaming:`; в Ruby `BaseTool`, `tool_options eager_input_streaming: true`).

**Что вы отдаёте, и как это обработать.** Без буферизации API не валидирует и не приводит параметр, поэтому накопленный `partial_json` может быть (a) обрезан на `max_tokens` посреди параметра или (b) невалидным JSON, который выдала модель. Оба SDK накапливают его *толерантным* парсером partial-JSON, поэтому malformed input часто возвращается как тихо обрезанный объект (неэкранированная внутренняя кавычка обрывает строку рано; хвостовой мусор отбрасывается), а не как исключение. Не полагайтесь на исключение. Всегда:

1. **Валидируйте разобранный input против схемы инструмента до запуска инструмента.** TS `betaZodTool` (Zod) и Python `@beta_tool` на функции с типизированными параметрами делают это за вас и никогда не вызывают `run` на input, который падает. Аннотированные классы Java, теги struct Go и `BaseTool` Ruby пропускают отсутствующее обязательное поле, а TS `betaTool()` и PHP `BetaRunnableTool` отдают `run` всё, что было разобрано, поэтому с ними валидируйте внутри `run` (или оставьте `eager_input_streaming` выключенным для того инструмента). В ручном цикле валидируйте сами (`schema.safeParse(block.input)` в TS, pydantic-модель или явные проверки типов в Python) и считайте неудачу точно как невалидный JSON. Сырой клиент SSE / cURL должен строго `JSON.parse` накопленные фрагменты, затем валидировать.
2. Запускайте tools только когда `stop_reason == "tool_use"`. Любая другая остановка может обрезать `tool_use` посреди input, и обрезанный input обычно разбирается как валидный частичный объект, поэтому именно это его ловит. На `max_tokens` повторите с более высоким `max_tokens`; на `model_context_window_exceeded` укоротите разговор; на `refusal` остановитесь. То же для `schema_enforcement_failed` (Когда output не совпадает со схемой, ниже). На `pause_turn` продолжите ход, не запуская никаких tools.
3. Всё же охраняйте исключения, которые SDK всё-таки поднимают для JSON, который они вообще не могут разобрать: **Python** поднимает `ValueError` из итератора потока (оберните блок `with client.messages.stream(...)`); **TypeScript** материализует input на `content_block_stop`, поэтому ошибка отвергает то, чего вы в тот момент ждёте: цикл `for await (const event of stream)`, если итерируете события, иначе `await stream.finalMessage()`, поэтому оберните всё потребление потока (итерацию и финальное чтение вместе), как Python-руководство оборачивает весь блок `with`; **tool runners** поднимают ту же ошибку из своей итерации (оберните цикл). Ловите только ту ошибку: перебрасывайте типизированные API-ошибки SDK (`RateLimitError`, `AuthenticationError`, ...), чтобы неудачу auth или rate-limit не приняли за плохой JSON, и ограничьте retries.
4. Когда валидация падает и у вас всё ещё есть блок `tool_use` (ручной цикл после `finalMessage()` / `get_final_message()`, сырой SSE), не запускайте инструмент; верните сырой текст Claude как ошибочный результат, чтобы он мог повторить:

```json
{
  "type": "tool_result",
  "tool_use_id": "toolu_01...",
  "is_error": true,
  "content": "{\"INVALID_JSON\": \"<the unparseable input you received>\"}"
}
```

Когда SDK поднял до того, как блок завершился (Python stream, любой tool runner), нет `tool_use_id`, на который отвечать, поэтому переиздайте запрос вместо этого.

Соберите ту обёртку библиотекой JSON (не конкатенацией строк), чтобы кавычки в плохом input экранировались. С буферизованным default сервер доставил бы тот же сломанный параметр как одно строковое значение вместо этого; eager mode переносит ту неудачу на клиента, не создаёт её.

**Доступность:** Claude API, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), Amazon Bedrock, Vertex AI и Microsoft Foundry для всех моделей (`shared/platform-availability.md`). Более старые развёртывания Amazon Bedrock (Opus 4.5 / 4.6, Sonnet 4.0 / 4.5, Haiku 4.5) возвращали 400 на поле: снимите его там, если так. Любой прокси или шлюз перед API может так же его отвергнуть; если код пользователя указывает на кастомный `base_url`, оставьте его выключенным, пока они не подтвердят, что upstream это настоящий API.

---

### Варианты Tool Choice

Управляйте, когда Claude использует tools:

| Value                             | Behavior                                      |
| --------------------------------- | --------------------------------------------- |
| `{"type": "auto"}`                | Claude решает, использовать ли tools (default) |
| `{"type": "any"}`                 | Claude должен использовать хотя бы один инструмент             |
| `{"type": "tool", "name": "..."}` | Claude должен использовать указанный инструмент            |
| `{"type": "none"}`                | Claude не может использовать tools                       |

Любое значение `tool_choice` также может включать `"disable_parallel_tool_use": true`, чтобы заставить Claude использовать не больше одного инструмента на ответ. По умолчанию Claude может запросить несколько вызовов tools в одном ответе.

**Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Opus 5.6, Claude Opus 5.5, Claude Sonnet 5.6 и Claude Sonnet 5.5 отвергают принудительное использование tools:** `{"type": "any"}` и `{"type": "tool", "name": ...}` возвращают 400 там (`tool_choice: type "tool" and "any" are not supported for this model.`: на `count_tokens` и Batches тоже). Это ограничение на модель (Claude Fable 5 и Claude Opus 5 их принимают). Поскольку `auto` не гарантирует вызов, проверьте, что он был сделан, и повторите, если нет. Используйте `{"type": "auto"}` и заявите ожидание в промпте ("Use the get_weather tool to answer"): `strict: true` на инструменте держит аргументы валидными по схеме, когда `stop_reason` это `tool_use`, или structured outputs (`output_config.format`), когда принудительный вызов существовал только чтобы извлечь JSON. `auto` и `none` не затронуты; `disable_parallel_tool_use` с `auto` всё ещё значит не больше одного вызова (комбинация "exactly one" с `any`/`tool` ушла). Комбинирование `tool_choice` `any` с `strict: true` применяется только на моделях, которые поддерживают принудительное использование tools. См. `shared/model-migration.md` -> Migrating to Claude Fable 5.1 from Claude Fable 5.

---

### Tool Runner vs Manual Loop

**Tool Runner (рекомендуется вместо ручного цикла):** tool runner SDK обрабатывает агентный цикл автоматически: он вызывает API, детектирует запросы tool use, исполняет ваши функции tools, подаёт результаты обратно Claude и повторяет, пока Claude не перестанет вызывать tools. Доступен в SDK Python, TypeScript, Java, Go, Ruby, PHP и C# (beta); в Rust используйте ручной цикл. Те семь SDK также превращают tools MCP-сервера в runner tools, поэтому не пишите тот мост: см. `{lang}/claude-api/tool-use.md`. **По умолчанию используйте tool runner** для любого агента с кастомными tools на Messages API, если ему не нужны human-in-the-loop одобрение, кастомное логирование или условное исполнение (Manual Agentic Loop, ниже). Async tools (медленный вызов инструмента, отвеченный сразу с `status: "running"`) это ещё одно исключение: tool runner их не поддерживает, поэтому напишите цикл сами по `shared/async-tools.md`.

**Tool runner не чёрный ящик.** Каждая итерация выдаёт сообщение assistant *до* того, как tools запускаются, и позволяет вам вмешаться, поэтому многие потребности управления покрыты без ручного написания цикла:

- **Перехват ошибок**: осмотрите результат инструмента до того, как он вернётся Claude (`generate_tool_call_response()` / `generateToolResponse()`); остановитесь рано или обработайте его сами.
- **Модификация результата**: мутируйте результат инструмента до того, как он уйдёт обратно (например, добавьте `cache_control` для prompt caching, или трансформируйте output).
- **Retry на ход / смена params**: например, поднимите `max_tokens` и снова гоните обрезанный ход; ограничьте весь цикл через `max_iterations`.
- **Стриминг и compaction** оба поддерживаются. Для compaction используйте серверную compaction (бета `compact-2026-01-12`, правка `compact_20260112` в `context_management`), или компактируйте когда выберете через `compact_before_next_turn()` (`anthropic` 1.7.0 и новее) / `compactBeforeNextTurn()` (`@anthropic-ai/sdk` 0.127.0 и новее); эти два нуждаются в бете `compact-2026-09-04` вместо этого, и раздел Availability `https://platform.claude.com/docs/en/build-with-claude/compaction-on-demand` называет её модели и платформы. Старая клиентская опция compaction runner ушла из Python 1.0.0 и из релизов TypeScript и Ruby, которые шлют версию API `2026-10-21`.
- **Human-in-the-loop одобрение / gating**: исключение: используйте ручной цикл (ниже). Если остаётесь на runner, гейтьте внутри run-функции инструмента (верните результат "user declined" вместо исполнения), что работает в каждом SDK. В некоторых SDK вы также можете отвергнуть вызов из цикла (take-over): осмотрите вызов инструмента в выданном сообщении, затем сами пошлите сообщение assistant и `tool_result` для каждого вызова. Ограничьте число ходов. **В Python и C# функция всё ещё выполняется после take-over, и у Go нет take-over**, поэтому гейтьте внутри функции там (таблица ниже).

Эти хуки это функции SDK helper, не отдельные параметры API. Каждый `{lang}/claude-api/tool-use.md` показывает approval gate того SDK; другие имена helper в репозитории SDK на язык, перечисленном в `shared/live-sources.md` -> *Anthropic SDK Repositories*.

| SDK | Take over from the loop | Does that stop the function? |
|---|---|---|
| TypeScript | `runner.pushMessages({ role: "assistant", content: message.content }, { role: "user", content: toolResults })` | Да, если вы push'ите `tool_result` для каждого вызова. Если push'ите только ход assistant, tools всё ещё выполняются |
| Java | `runner.setNextParams(...)` | Да |
| PHP | `$runner->pushMessages(['role' => 'assistant', 'content' => $message->content], ['role' => 'user', 'content' => $toolResults])` | Да, если вы push'ите `tool_result` для каждого вызова. Если push'ите только ход assistant, tools всё ещё выполняются |
| Ruby | `runner.feed_messages({ role: "assistant", content: message.content }, { role: "user", content: tool_results })` внутри `each_message` | Да, но `max_iterations` не считает те ходы, поэтому считайте их сами |
| Python | `runner.append_messages(message, tool_results)` | Нет: функция выполняется; выход из цикла (`break`) её останавливает, но вызов остаётся pending, поэтому вызовите `runner.close()` до выхода |
| C# | `runner.PushMessages(...)` | Нет: гейтьте в `Run` и верните результат "user declined" |
| Go | Нет: `AppendMessages` не делает take-over | Нет: гейтьте в handler инструмента |

**Не падайте до ручного цикла из-за этих заблуждений:**

- Tool runner не требует Zod/Pydantic: `betaTool()` (TS) и `@beta_tool` (Python) принимают сырой JSON Schema; другие SDK используют простые struct/maps/классы.
- Runner делает детектирование финального хода *проще*, не сложнее: итерация заканчивается, когда Claude перестаёт вызывать tools, и последнее выданное сообщение это финальный ответ. Большинство SDK также предлагают one-shot вариант (`runner.until_done()` / `runner.runUntilDone()` / `RunToCompletion()`).

**Manual Agentic Loop:** Используйте это для human-in-the-loop одобрения, кастомного логирования или условного исполнения, как рекомендует страница tool runner (`https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-runner.md`). Также тянитесь к нему, когда хотите владеть *всем* циклом: вам нужен контроль, который runner не открывает (например, кастомный transport, формы запросов, которые SDK не может собрать, per-token стриминг на SDK, чей runner его не поддерживает), вы предпочитаете не брать beta-зависимость, или ваш control flow не влезает в per-turn хуки runner (например, переплетение несвязанной работы посреди цикла). Перехват ошибок и модификация результата его не требуют: tool runner их покрывает (выше). Цикл, пока `stop_reason` это `tool_use` или `pause_turn` (или `compaction`, если задали `pause_after_compaction`), запускайте tools только на `tool_use`, добавляйте полный `response.content` тех ходов, чтобы сохранить блоки tool_use, и следите, чтобы каждый `tool_result` включал совпадающий `tool_use_id`.

**Async tools нуждаются в ручном цикле**, и их цикл не останавливается на `end_turn`, пока вызов работает, чтобы он мог послать результат вызова. См. `shared/async-tools.md`.

**Async tools и preserved thinking:** Running results и late results проходят проверку префикса. Некоторые правки могут её уронить, такие как эти: добавление записи wait-инструмента или её правка; правка результата, который идёт перед ответом с блоком thinking; после суммаризации compaction, сброс или правка вызова, который ещё работал в тот момент, или последнего результата вызова перед ним. Исход упавшей проверки префикса зависит от модели (`shared/preserved-thinking-migration.md`).

**Stop reasons для серверных tools:** При использовании серверных tools (code execution, web search и т.д.) API гоняет серверный sampling loop. Если этот цикл достигает своего лимита итераций, ответ будет иметь `stop_reason: "pause_turn"`. Чтобы продолжить, добавьте ответ к `messages` как новое сообщение assistant, без изменений, и сделайте ещё один API-запрос: сервер продолжит с места, где остановился. Держите каждый паузивший ответ: более поздний ответ может открыться результатом вызова инструмента из более раннего, и API возвращает 400, если того вызова инструмента нет. НЕ добавляйте лишнее сообщение пользователя вроде "Continue.": API детектирует хвостовой блок `server_tool_use` и знает, что нужно продолжить автоматически.

```python
# Put this block right after every request, before other stop_reason checks
for _ in range(5):  # cap the resumes to prevent infinite loops
    if response.stop_reason != "pause_turn":
        break
    messages.append({"role": "assistant", "content": response.content})
    # Make another API request - server resumes automatically
    # (once a response has a container, also pass container=<last container.id>)
    response = client.messages.create(
        model="claude-opus-5-6", max_tokens=16000, messages=messages, tools=tools
    )
if response.stop_reason == "pause_turn":
    raise RuntimeError("giving up: turn still paused after 5 resumes")
```

**Заметка:** tool runners Python и TypeScript сами продолжают `pause_turn` с `anthropic` 1.1.0 и `@anthropic-ai/sdk` 0.121.0, и каждое продолжение засчитывается в `max_iterations`. Более ранние релизы заканчивают runner на паузившем ходе и возвращают его как финальное сообщение, без ошибки; обрабатывайте `pause_turn` в ручном цикле там. См. `tool-use.md` каждого языка.

Если ваш цикл уже обрабатывает `pause_turn`, добавляя ответ и снова отправляя запрос, как делают циклы Python, TypeScript, C#, Go и PHP в `{lang}/claude-api/tool-use.md`, вам не нужен блок выше, но всё же ограничьте его продолжения. В ручном цикле, когда ответ имеет `container` (code execution, включая динамическую фильтрацию web-инструментов), шлите последний полученный `container.id` как `container` на каждом более позднем запросе. Более поздний ответ может не иметь `container`: держите ID, который у вас есть. Без него продолженный ход работает в новом контейнере, и файлы, записанные до паузы, пропали. Со Skills шлите `container={"id": <id>, "skills": [...]}`. Для полного руководства см.: `https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons`

> **Безопасность:** Tool runner исполняет ваши функции tools автоматически всякий раз, когда Claude их запрашивает. Для tools с побочными эффектами (отправка писем, изменение баз, финансовые транзакции) валидируйте входы и гейтьте деструктивные операции за человеческим одобрением. Используйте для этого ручной цикл и гейтьте inline до вызова функции. Если уже используете tool runner, гейтьте как описано в Tool Runner vs Manual Loop.

---

### Обработка результатов tools

Когда Claude использует инструмент, ответ содержит блок `tool_use`. Вы должны:

1. Исполнить инструмент с данным input
2. Послать результат обратно в сообщении `tool_result`
3. Продолжить разговор

**Обработка ошибок в результатах tools:** Когда исполнение инструмента падает, поставьте `"is_error": true` и дайте информативное сообщение об ошибке. Claude обычно признает ошибку и либо попробует другой подход, либо спросит уточнения.

**Несколько вызовов tools:** Claude может запросить несколько tools в одном ответе. Обработайте их все до продолжения: пошлите все результаты обратно в одном сообщении `user`. С async tools результат медленного вызова в том сообщении это running result, и его исход следует в более позднем сообщении (`shared/async-tools.md`).

---

## Серверные tools: Code Execution

Инструмент code execution позволяет Claude запускать код в защищённом, изолированном контейнере. В отличие от tools, определённых пользователем, серверные tools работают на инфраструктуре Anthropic: вы ничего не исполняете на клиенте. Просто включите определение инструмента, и Claude обработает остальное.

### Ключевые факты

- Работает в изолированном контейнере (1 CPU, 5 GiB RAM, 5 GiB disk)
- Нет доступа в интернет (полностью в sandbox)
- Python 3.11 с предустановленными библиотеками data science
- Контейнеры сохраняются 30 дней и могут переиспользоваться между запросами
- Бесплатно при использовании с tools web search/web fetch; иначе $0.05/час после 1,550 бесплатных часов/месяц на организацию

### Определение инструмента

Инструменту не нужна схема: просто объявите его в массиве `tools`:

```json
{
  "type": "code_execution_20260120",
  "name": "code_execution"
}
```

Claude автоматически получает доступ к `bash_code_execution` (запуск shell-команд) и `text_editor_code_execution` (создание/просмотр/правка файлов).

### Предустановленные библиотеки Python

- **Data science**: pandas, numpy, scipy, scikit-learn, statsmodels
- **Визуализация**: matplotlib, seaborn
- **Обработка файлов**: openpyxl, xlsxwriter, pillow, pypdf, pdfplumber, python-docx, python-pptx
- **Математика**: sympy, mpmath
- **Утилиты**: tqdm, python-dateutil, pytz, sqlite3

Никакие другие пакеты нельзя установить во время исполнения: у контейнера нет доступа в интернет.

### Поддерживаемые типы файлов для загрузки

| Type   | Extensions                         |
| ------ | ---------------------------------- |
| Data   | CSV, Excel (.xlsx/.xls), JSON, XML |
| Images | JPEG, PNG, GIF, WebP               |
| Text   | .txt, .md, .py, .js, etc.          |

### Переиспользование контейнера

Переиспользуйте контейнеры между запросами, чтобы держать состояние (файлы, и переменные Python при programmatic tool calling). Извлеките `container.id` из ответа и передайте его последующим запросам.

### Структура ответа

Ответ содержит чередующиеся текстовые блоки и блоки результатов tools:

- `text`: объяснение Claude
- `server_tool_use`: что делает Claude
- `bash_code_execution_tool_result`: вывод code execution (проверьте `return_code` на успех/неудачу)
- `code_execution_tool_result`: вывод code execution, возможен, когда другой инструмент в запросе перечисляет code execution в своём `allowed_callers` (как это делают `web_search_20260209` и новее по умолчанию). `encrypted_code_execution_result` внутри него имеет `encrypted_stdout` вместо `stdout`
- `text_editor_code_execution_tool_result`: результаты файловых операций

> **Безопасность:** Всегда санитизируйте имена файлов через `os.path.basename()` / `path.basename()` до записи скачанных файлов на диск, чтобы предотвратить атаки path traversal. Пишите файлы в выделенный каталог вывода.

---

## Серверные tools: Web Search и Web Fetch

Web search и web fetch позволяют Claude искать в вебе и получать содержимое страницы. Они работают на стороне сервера: просто включите определения tools, и Claude сам обрабатывает запросы, fetch и обработку результатов.

### Определения tools

```json
[
  { "type": "web_search_20260318", "name": "web_search" },
  { "type": "web_fetch_20260318", "name": "web_fetch" }
]
```

### Dynamic Filtering (модели Claude 4.6 и новее, включая Fable и Mythos)

`web_search_20260209`, `web_fetch_20260209` и более поздние версии поддерживают **dynamic filtering**: Claude пишет и исполняет код, чтобы отфильтровать результаты поиска до того, как они достигнут окна контекста, улучшая точность и эффективность токенов. Dynamic filtering встроен в эти версии tools и активируется автоматически; вам не нужно отдельно объявлять инструмент `code_execution` или передавать какой-либо beta header. `web_fetch_20260309` и новее также принимают `use_cache: false`, чтобы обойти кэш fetch: используйте его только когда пользователь просит свежее содержимое или страница быстро меняется.

```json
{
  "tools": [
    { "type": "web_search_20260318", "name": "web_search" },
    { "type": "web_fetch_20260318", "name": "web_fetch" }
  ]
}
```

Без dynamic filtering также доступна предыдущая версия `web_search_20250305`.

> **Заметка:** Когда вашему приложению также нужен code execution для собственных целей (анализ данных, обработка файлов, визуализация), включите `code_execution_20260120` или новее рядом с web-инструментами с датой `_20260209` или новее; API отвергает более старые версии code execution рядом с ними.

---

## Серверные tools: Programmatic Tool Calling

При стандартном tool use каждый вызов инструмента это round trip: Claude вызывает, результат входит в контекст Claude, Claude рассуждает, затем вызывает следующий инструмент. Цепочки вызовов накапливают задержку и токены: большая часть тех промежуточных данных больше никогда не нужна.

Programmatic tool calling позволяет Claude составить те вызовы в скрипт. Скрипт работает в контейнере code execution; когда он вызывает инструмент, контейнер паузит, вызов исполняется, и результат возвращается работающему коду (не в контекст Claude). Скрипт обрабатывает его обычным control flow. Только финальный output возвращается Claude. Используйте, когда цепочка многих вызовов tools или когда промежуточные результаты большие и должны быть отфильтрованы до того, как достичь окна контекста.

Для полной документации загрузите:

- URL: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling`

---

## Серверные tools: Tool Search

Инструмент поиска tools позволяет Claude динамически обнаруживать tools из больших библиотек, не загружая все определения в окно контекста. Используйте, когда у вас много tools, но только несколько релевантны любому данному запросу. Обнаруженные схемы tools добавляются к запросу, не подменяются: это сохраняет prompt cache (см. `agent-design.md` §Caching for Agents).

Для полной документации загрузите:

- URL: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool`

---

## Смены tools посреди разговора (Beta)

**Beta header `inline-tools-2026-09-15` (по значению или по ссылке) или `mid-conversation-tool-changes-2026-07-01` (по ссылке; единственный на Bedrock Mantle и Vertex); Claude Opus 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 4.8, Claude Fable 5, Claude Fable 5.1, Claude Fable 5.2, Claude Mythos 5, Claude Mythos 5.1, Claude Mythos 5.2, Claude Sonnet 5.6, Claude Sonnet 5.5 и Claude Haiku 5.5, не Claude Sonnet 5; доступность: `shared/platform-availability.md`.** Обычно `tools` фиксирован на жизнь разговора: его правка меняет самый перед префикса промпта и инвалидирует весь кэш (см. `prompt-caching.md` § Invalidation hierarchy). Эта функция позволяет добавлять и снимать tools между ходами, пока кэшированный префикс выживает.

Обе операции это content blocks на сообщении `{"role": "system", ...}`, добавленном к `messages[]`. На Claude API, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed) и Microsoft Foundry `inline-tools-2026-09-15` покрывает эти смены тоже, и `tool_addition` может нести полное определение вместо этого (ниже). Эти примеры называют инструмент через `tool_reference`:

```python
# Removal - must sit immediately before an assistant message, or last in messages.
{"role": "system", "content": [
    {"type": "tool_removal", "tool": {"type": "tool_reference", "name": "get_weather"}},
]}

# Addition - surfaces a tool declared up front with defer_loading.
{"role": "system", "content": [
    {"type": "tool_addition", "tool": {"type": "tool_reference", "name": "get_forecast"}},
]}
```

**Инструмент, который вы добавляете по ссылке, должен уже быть объявлен в `tools[]`, с `"defer_loading": True`, если он стартует скрытым.** Deferred tools известны запросу, но не загружены в контекст модели, пока `tool_addition` их не покажет:

```python
tools = [
    {"name": "get_weather", "description": "Get weather",
     "input_schema": {"type": "object", "properties": {"city": {"type": "string"}}}},
    {"name": "get_forecast", "description": "Get 5-day forecast",
     "input_schema": {"type": "object", "properties": {"city": {"type": "string"}}},
     "defer_loading": True},
]
```

**Чтобы сменить определение инструмента**, под `inline-tools-2026-09-15` (Claude API, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), Microsoft Foundry) пошлите `tool_addition`, чей `tool` это `{"type": "tool_definition", "definition": {...}}`: он заменяет более раннее определение того имени с того места, и `tools[]` остаётся как впервые отправлен (`shared/preserved-thinking-migration/causes.md`). Во время беты tools computer use и browser use нельзя так определить: объявите их в `tools` и добавьте по ссылке. Без той беты никакой блок не может сменить инструмент под тем же именем: держите текст каждого инструмента замороженным на разговор и выкатывайте новый текст в новом разговоре. Правка записи в `tools[]` перезапускает кэш и инвалидирует более ранние блоки thinking: отправка их обратно возвращает 400 на каждом аккаунте на Claude Opus 5.6, Claude Sonnet 5.6, Claude Fable 5.2 и Claude Mythos 5.2, и возможно на других моделях, которые гоняют проверку (`shared/error-codes.md`).

> Предупреждение: Более ранние превью использовали другой beta header и другие формы блоков; оба deprecated. Используйте `inline-tools-2026-09-15` или `mid-conversation-tool-changes-2026-07-01` с `tool_addition` / `tool_removal`.

SDK типизируют эти блоки на `client.beta.messages`.

**Выбор между этим и tool search:** tool search для *обнаружения*: Claude сам находит, что ему нужно, из большой библиотеки. Смены tools посреди разговора для *контроля*: ваше приложение решает, что набор tools изменился (смена режима, ресурс, который стал доступен, способность, которую вы хотите отозвать) и говорит это явно.

---

## Agent Skills (Messages API)

Agent Skills упаковывают задаче-специфичные инструкции и файлы, которые Claude загружает, когда релевантно (например, препостроенные Anthropic skills `pptx`, `xlsx`, `pdf`, `docx`). На **Messages API** skills включаются через параметр `container` рядом с инструментом code-execution: это **не** поверхность Managed Agents и **не** использует `client.beta.agents` / `sessions` / `environments`. Доступность: см. `shared/platform-availability.md`.

Обязательно на каждом запросе:

1. `client.messages.create(...)`: нет beta header.
2. `container={"skills": [{"type": "anthropic", "skill_id": "<id>", "version": "latest"}]}`: список skills выбирает, какие skills доступны внутри контейнера исполнения.
3. `tools=[{"type": "code_execution_20260521", "name": "code_execution"}]`: skills исполняются через code execution в контейнере.

```python
response = client.messages.create(
    model="claude-opus-5-6", max_tokens=16000,
    container={"skills": [{"type": "anthropic", "skill_id": "pptx", "version": "latest"}]},
    tools=[{"type": "code_execution_20260521", "name": "code_execution"}],
    messages=[{"role": "user", "content": "Create a 3-slide presentation on X"}],
)
```

Сгенерированные файлы (`.pptx`, `.xlsx`, ...) пишутся внутри контейнера; ответ несёт file ID для каждого. Скачайте, передав тот ID Files API (`client.files.download(file_id)` / `GET /v1/files/{id}/content`).

Список доступных skills через `GET /v1/skills` (нет beta header).

---

## MCP Connector (Beta)

MCP connector позволяет Claude вызывать tools, хостящиеся на удалённом MCP-сервере, напрямую из Messages API: Anthropic делает MCP-соединение на стороне сервера. Требует beta-флаг `mcp-client-2025-11-20` на `client.beta.messages.create(...)`. Доступность: см. `shared/platform-availability.md`.

**Два параметра обязательны вместе:**

- `mcp_servers`: массив определений соединений с серверами: `[{"type": "url", "url": "<server URL>", "name": "<server-name>", "authorization_token": "<optional>"}]`
- `tools`: должен включать запись `mcp_toolset`, которая ссылается на сервер по имени: `[{"type": "mcp_toolset", "mcp_server_name": "<server-name>"}]`

`mcp_server_name` в toolset должен совпадать с `name` в `mcp_servers`. Держите имена короткими, только ASCII-буквы, цифры, дефисы и подчёркивания: другие могут вернуть 400 на Claude Opus 5.6 и Claude Sonnet 5.6. Опущение записи `mcp_toolset` отвергается как ошибка валидации: каждый сервер в `mcp_servers` должен быть сослан ровно одним toolset.

```python
client.beta.messages.create(
    model="claude-opus-5-6", max_tokens=1024,
    betas=["mcp-client-2025-11-20"],
    mcp_servers=[{"type": "url", "url": "https://example/sse", "name": "example-mcp"}],
    tools=[{"type": "mcp_toolset", "mcp_server_name": "example-mcp"}],
    messages=[...],
)
```

**В многоходовом коде закрепите список tools.** На Claude Opus 5.6, Claude Sonnet 5.6, Claude Fable 5.2 и Claude Mythos 5.2 смена tools сервера считается правкой истории, поэтому следующий запрос может вернуть 400. Шлите бету `mcp-client-2026-09-15` вместо этого, на каждом запросе, и передавайте каждое сообщение assistant обратно без изменений, включая его блоки `mcp_tool_listing`; код, который читает `content[0]`, должен их пропускать. Та бета на Claude API и Claude Models on Google Cloud (Anthropic managed). Везде ещё задайте `thinking.block_binding.prefix_mismatch_behavior: "drop_block"` (бета `thinking-binding-controls-2026-08-01`, где платформа её предлагает), которая отбрасывает затронутые блоки thinking.

Go использует типизированную константу `anthropic.AnthropicBetaMCPClient2025_11_20`; более старая константа `...2025_04_04` deprecated.

Необязательные поля toolset: `default_config` (defaults для всех tools, например `{"enabled": false}` для режима allowlist) и `configs` (override на инструмент, ключуемые по имени инструмента).

---

## Примеры Tool Use

Добавьте `input_examples` к определению инструмента, чтобы показать Claude, как его вызывать: когда включать необязательные параметры, какие форматы использовать, как структурировать вложенные входы. Это обычное поле на обычной записи `tools`, поэтому ему не нужен beta header и не нужно beta-пространство имён.

```json
{
  "name": "get_weather",
  "description": "Get the current weather for a location",
  "input_schema": {
    "type": "object",
    "properties": {"location": {"type": "string"}, "unit": {"type": "string", "enum": ["celsius", "fahrenheit"]}},
    "required": ["location"]
  },
  "input_examples": [{"location": "San Francisco, CA", "unit": "fahrenheit"}, {"location": "New York, NY"}]
}
```

Валидируйте каждый пример против `input_schema` сами: API обычно возвращает 400 для невалидного, но не всегда (например, может не проверить, когда схема использует `pattern`). Примеры работают на tools, определённых пользователем, и клиентских tools, определённых Anthropic, но не на серверных tools или toolset computer use и browser use. Они добавляют к токенам промпта: около 100 для примера с несколькими плоскими значениями, около 200 для одного с вложенными объектами.

Для полной документации загрузите:

- URL: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools.md`

---

## Клиентские tools: Computer Use

Computer use позволяет Claude взаимодействовать с desktop-окружением (скриншоты, мышь, клавиатура). Это клиентский инструмент: ваше приложение предоставляет окружение и исполняет действия, которые Claude запрашивает; Anthropic обрабатывает скриншоты и запросы действий в реальном времени, но не хостит окружение и не хранит данные.

Computer use требует изолированного вычислительного окружения, такого как выделенная виртуальная машина или контейнер с минимальными привилегиями (`https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool#security-considerations`).

В Python и TypeScript начните с класса computer toolset SDK (beta), который разбирает каждое действие и собирает его результат: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-sdk.md`.

**Две формы запроса.** Текущая это **computer toolset**: GA, нет beta header (модели и платформы: строка Computer Use в `shared/live-sources.md`): одна запись `tools` `{"type": "computer_toolset_20260801"}` **без `name`** и без размеров дисплея, плюс необязательная карта `configs`, чтобы выключать member tools (`{"zoom": {"enabled": false}}`; все 17 членов, включая `zoom`, включены по умолчанию). Вызовы Claude это блоки `tool_use`, чей `name` это член (`screenshot`, `left_click`, `type`, `zoom`, ...), несущие `"toolset_name": "computer"`, часто несколько за ход; верните один `tool_result` на вызов в следующем сообщении `user`, **каждый эхом возвращая `"toolset_name": "computer"`** (только `screenshot` / `zoom` нуждаются в изображении; `OK` достаточно для остальных). Координаты в пиксельном пространстве полных скриншотов, которые вы возвращаете, в том числе после `zoom`, и скриншоты уже должны влезать в лимиты изображений модели. Более ранний инструмент `computer_20251124` (бета `computer-use-2025-11-24`, запись `name: "computer"` с `display_width_px` / `display_height_px`, действия в `input.action`) продолжает работать на моделях и платформах, которые его предлагают, и две формы не могут делить запрос. **Claude Opus 5.5 принимает только toolset на Claude API и Google Cloud**: `computer_20251124` возвращает 400 там, и Amazon Bedrock его всё ещё принимает (`shared/model-migration.md` -> Migrating to Claude Opus 5.5 -> Breaking change 4 имеет изменения запроса и цикла агента; тестируйте их на Claude Opus 5, который принимает оба). **Claude Sonnet 5.5 принимает только toolset на Claude API и Google Cloud** (`computer_20251124` возвращает 400 там; Amazon Bedrock его всё ещё принимает, и никакая платформа не принимает `computer_20250124`): см. `shared/model-migration.md` -> Migrating to Claude Sonnet 5.5 -> Breaking change 4. **Используйте toolset также на Claude Opus 5.6 и Claude Sonnet 5.6**: более ранние tools возвращают 400, на Amazon Bedrock тоже.

**Claude Fable 5.2 и Claude Mythos 5.2 отвергают `computer_20251124` везде кроме Amazon Bedrock, и `computer_20250124` везде.** Везде, где предлагается computer use, включая Claude Platform on AWS для Claude Fable 5.2, они принимают toolset.

Для полной документации (справочник членов, пакетные действия, масштабирование, шаги миграции `computer_20251124`) загрузите:

- URL: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool.md`

---

## Клиентские tools: Browser Use

Инструмент browser use позволяет Claude управлять браузером, который запускает ваше приложение. В Python и TypeScript начните с класса browser toolset SDK (beta), которым может управлять tool runner: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-sdk.md`. Остальная часть этого раздела для обработки вызовов самими собой. Инструмент работает на Claude Opus 4.8 и новее, Sonnet 5 и новее, Haiku 5.5 и моделях Fable и Mythos, и недоступен в Managed Agents. Это одна запись `tools`, `{"type": "browser_toolset_20260801"}`, **без `name`** и без beta header. Claude вызывает member tools toolset (`navigate`, `read_page`, `left_click`, `type`, `screenshot`, ...), часто несколько за ход. Каждый вызов это блок `tool_use`, чей `name` это member-инструмент, с `"toolset_name": "browser"` и только параметрами того инструмента в `input`. Запускайте их по порядку и верните один `tool_result` на вызов в следующем сообщении `user`, **каждый эхом возвращая `"toolset_name": "browser"`**; ответьте на каждый вызов, иначе следующий запрос отвергается. Если вызов падает, верните `is_error: true` с описанием для того блока, остановитесь там и ответьте на каждый более поздний вызов хода через `is_error: true` и точный текст `Not executed: an earlier action in this turn failed.`

`javascript_exec`, `file_upload`, `read_console` и `read_network` выключены по умолчанию. Включите один через `configs`, как в `{"type": "browser_toolset_20260801", "configs": {"javascript_exec": {"enabled": true}}}`, только когда ваш executor его реализует и задача в нём нуждается. `javascript_exec` работает с полными привилегиями страницы, поэтому используйте его только в сессиях, которые не держат учётных данных.

Для полной документации (справочник членов, пакетные действия, цели и координаты, состояние вкладок) загрузите:

- URL: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool.md`

---

## Context Editing

Context editing очищает устаревшие результаты tools и блоки thinking из транскрипта по мере того, как долгоживущий агент накапливает ходы. В отличие от compaction (которая суммаризирует), context editing обрезает: очищенное содержимое снимается, не заменяется. Используйте, когда старые выводы tools больше не релевантны и вы хотите держать транскрипт стройным, не теряя структуру разговора.

**Beta.** Используйте `client.beta.messages.*` с бетой `context-management-2025-06-27`. Конфигурируйте через `context_management.edits` со стратегией типа `clear_tool_uses_20250919` (очистить старые результаты tools; необязательный `clear_tool_inputs: true` также очищает параметры tool_use) или `clear_thinking_20251015` (очистить блоки thinking). Claude Opus 5.6 и Claude Sonnet 5.6 не получают предупреждения до очистки результатов tools, поэтому проверьте, что они сохраняют то, что им нужно, в память вовремя, или перечислите инструмент в `exclude_tools`. Две стратегии **не** типы compaction: `compact_20260112` с бетой `compact-2026-01-12` это отдельная функция compaction.

Для полной документации загрузите:

- URL: `https://platform.claude.com/docs/en/build-with-claude/context-editing`

---

## Серверные tools: Advisor (Beta)

Инструмент advisor спаривает более быструю, более дешёвую модель **executor** (верхнеуровневый `model` на запросе) с более умной моделью **advisor** (поле `model` внутри определения инструмента), которая даёт стратегическое руководство посреди генерации. Executor делает большую часть генерации токенов; advisor консультируется для планирования. Доступность: см. `shared/platform-availability.md`.

### Определение инструмента

```json
{
  "type": "advisor_20260301",
  "name": "advisor",
  "model": "claude-opus-5-6"
}
```

Необязательные поля на определении инструмента:

- `max_uses`: потолок консультаций advisor на запрос. Его превышение делает `content` блока `advisor_tool_result` объектом ошибки `{"type": "advisor_tool_result_error", "error_code": "max_uses_exceeded"}`: третий член union содержимого в таблице форм payload ниже.
- `max_tokens`: ограничивает полный output advisor (thinking + text) на вызов. На потолке блок результата несёт `stop_reason: "max_tokens"`, и заметка об обрезке добавляется к совету, который видит executor; сервер также испускает блок бюджета оставшихся токенов в промпте advisor, чтобы он сам подстраивался к потолку.
- `caching`: cache-control собственного промпта advisor, той же формы, что cache breakpoint: `"caching": {"type": "ephemeral", "ttl": "5m"}` (`ttl` это `"5m"` или `"1h"`, по умолчанию `"5m"`). Каждый вызов пишет запись кэша с тем TTL, чтобы более поздние вызовы в разговоре читали стабильный префикс. Опущено = промпт advisor не кэшируется.

**Модель advisor должна быть не менее способной, чем executor.** Невалидная пара возвращает `400 invalid_request_error`. Так же advisor, который требует хранения данных, такой как Claude Opus 5.6, когда организация не выполняет то требование: используйте там `claude-opus-5-5`. Валидные пары:

| Executor (request `model`) | Valid advisor (tool `model`) |
|---|---|
| `claude-haiku-4-5` / `claude-sonnet-4-6` | `claude-mythos-5-2`, `claude-fable-5-2`, `claude-mythos-5-1`, `claude-fable-5-1`, `claude-mythos-5`, `claude-fable-5`, `claude-opus-5-6`, `claude-sonnet-5-6`, `claude-opus-5-5`, `claude-opus-5`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-sonnet-5-5`, `claude-sonnet-5`, `claude-haiku-5-5` или `claude-sonnet-4-6` |
| `claude-sonnet-5` / `claude-haiku-5-5` | `claude-mythos-5-2`, `claude-fable-5-2`, `claude-mythos-5-1`, `claude-fable-5-1`, `claude-mythos-5`, `claude-fable-5`, `claude-opus-5-6`, `claude-sonnet-5-6`, `claude-opus-5-5`, `claude-opus-5`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-sonnet-5-5`, `claude-sonnet-5` или `claude-haiku-5-5` |
| `claude-opus-4-6` | `claude-mythos-5-2`, `claude-fable-5-2`, `claude-mythos-5-1`, `claude-fable-5-1`, `claude-mythos-5`, `claude-fable-5`, `claude-opus-5-6`, `claude-sonnet-5-6`, `claude-opus-5-5`, `claude-opus-5`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-sonnet-5-5`, `claude-sonnet-5` или `claude-haiku-5-5` |
| `claude-opus-4-7` / `claude-opus-4-8` | `claude-mythos-5-2`, `claude-fable-5-2`, `claude-mythos-5-1`, `claude-fable-5-1`, `claude-mythos-5`, `claude-fable-5`, `claude-opus-5-6`, `claude-sonnet-5-6`, `claude-opus-5-5`, `claude-opus-5`, `claude-opus-4-8`, `claude-opus-4-7` или `claude-sonnet-5-5` |
| `claude-opus-5-6` / `claude-sonnet-5-6` / `claude-opus-5-5` / `claude-opus-5` / `claude-fable-5` / `claude-mythos-5` | `claude-mythos-5-2`, `claude-fable-5-2`, `claude-mythos-5-1`, `claude-fable-5-1`, `claude-mythos-5`, `claude-fable-5`, `claude-opus-5-6`, `claude-opus-5-5` или `claude-opus-5`; executor `claude-sonnet-5-6` также принимает себя |
| `claude-fable-5-1` / `claude-mythos-5-1` | `claude-mythos-5-2`, `claude-fable-5-2`, `claude-mythos-5-1` или `claude-fable-5-1`, и эти executor (как `claude-opus-5-6`, `claude-sonnet-5-6` и `claude-opus-5-5`) отвергают принудительный `tool_choice`, поэтому подтолкните вызов advisor из промпта |
| `claude-fable-5-2` / `claude-mythos-5-2` | только `claude-mythos-5-2` или `claude-fable-5-2`: любой другой advisor, включая `claude-fable-5-1` и `claude-mythos-5-1`, возвращает 400; эти executor тоже отвергают принудительный `tool_choice` |
| `claude-sonnet-5-5` | `claude-mythos-5-2`, `claude-fable-5-2`, `claude-mythos-5-1`, `claude-fable-5-1`, `claude-mythos-5`, `claude-fable-5`, `claude-opus-5-6`, `claude-sonnet-5-6`, `claude-opus-5-5`, `claude-opus-5` или `claude-sonnet-5-5`: advisors Claude Opus 4.8 / 4.7 / 4.6, Claude Sonnet 5 и Sonnet 4.6 возвращают 400; каждый принятый advisor возвращает зашифрованный `advisor_redacted_result`, и этот executor отвергает принудительный `tool_choice`, поэтому подтолкните вызов advisor из промпта |

> Предупреждение: **Форма payload advisor различается по модели advisor.** Блок ответа всегда `advisor_tool_result`; что меняется, так это его **`content`**, discriminated union:
>
> | `content` type | Fields | When |
> |---|---|---|
> | `advisor_result` | `text`, `stop_reason` | Advisor возвращает plaintext (например, Opus 4.8) |
> | `advisor_redacted_result` | `encrypted_content`, `stop_reason` | Advisor возвращает зашифрованный output: Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |
> | `advisor_tool_result_error` | `error_code` | Консультация не удалась: `max_uses_exceeded`, `prompt_too_long`, `too_many_requests`, `overloaded`, `unavailable`, `execution_time_exceeded` или `model_not_found` |
>
> Поэтому ветвитесь по типу `advisor_tool_result.content`, не по типу блока. Код, который без условий читает `.text`, ничего не получает от advisor вроде Claude Opus 5.6, потому что payload лежит под `encrypted_content` вместо этого, и вы не можете его прочитать, только реплеить.

Вызывайте через `client.beta.messages.create(...)` с `betas=["advisor-tool-2026-03-01"]` (или заголовок `anthropic-beta: advisor-tool-2026-03-01`). В многоходовых разговорах добавляйте полный `response.content`, включая любые блоки `advisor_tool_result`, обратно в `messages` на следующем ходе. Вы можете снять инструмент advisor из `tools` на более позднем ходе, пока история всё ещё содержит блоки `advisor_tool_result`: те блоки не вызывают ошибку (продолжайте слать beta header `advisor-tool-2026-03-01`, чтобы они принимались), и модель не может вызвать advisor на том ходе. Две вещи всё ещё могут вернуть 400. Пока вызов advisor pending (после `pause_turn`, или `tool_use` в том же ходе), запрос без инструмента возвращает 400. И снятие инструмента, или смена его `model` или `caching`, это правка `tools`, которая инвалидирует блоки thinking, уже в истории: где проверка правок истории enforce'ится (на Claude Opus 5.6, Claude Sonnet 5.6, Claude Fable 5.2 и Claude Mythos 5.2, каждый аккаунт), тот запрос возвращает 400, если `thinking.block_binding.prefix_mismatch_behavior` не `"drop_block"` (бета `thinking-binding-controls-2026-08-01`) на нём и на каждом более позднем запросе. Поэтому задайте `caching` один раз, и меняйте или снимайте advisor только в новых разговорах.

> **Advisor на Managed Agents:** сессии CMA тоже поддерживают advisor, настроенный как член `advisor` блока `multiagent` агента (`{"type": "enabled", "model": ...}`), а не как определение инструмента: нет опций `max_uses`/`max_tokens`/`caching`, и совет доставляется как события потока на потоке событий сессии, а не как блоки `advisor_tool_result`. См. `shared/managed-agents-multiagent.md` -> Advisor.

---

## Клиентские tools: Memory

Инструмент memory позволяет Claude хранить и извлекать информацию между разговорами через каталог файлов памяти. Claude может создавать, читать, обновлять и удалять файлы, которые сохраняются между сессиями.

### Ключевые факты

- Клиентский инструмент: вы контролируете хранилище через свою реализацию
- Поддерживает команды: `view`, `create`, `str_replace`, `insert`, `delete`, `rename`
- Работает с файлами в каталоге `/memories`
- SDK Python, TypeScript, Java и C# предоставляют helper-классы/функции для реализации бэкенда памяти

> **Безопасность:** Никогда не храните API-ключи, пароли, токены или другие секреты в файлах памяти. Будьте осторожны с персонально идентифицируемой информацией (PII): проверьте регуляции конфиденциальности данных (GDPR, CCPA) до сохранения пользовательских данных. Эталонные реализации не имеют встроенного контроля доступа; в многопользовательских системах реализуйте per-user каталоги памяти и аутентификацию в ваших handler tools.

Для полных примеров реализации загрузите:

- Docs: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool.md`

---

## Клиентские tools: Bash и Text Editor

Tools bash и text editor это **определённые Anthropic, без схемы** tools. Объявляйте их только по `type` и `name`: схема входа встроена в модель и не может быть изменена. **Не передавайте `input_schema`**, и не определяйте кастомный инструмент, который случайно называется `"bash"`: это создаёт пользовательский инструмент без встроенного поведения.

Оба **исполняются на клиенте**: Claude возвращает блок `tool_use`, ваш код выполняет действие локально, и вы посылаете обратно `tool_result`. API stateless; ваше приложение поддерживает shell-сессию или файловую систему между ходами.

Anthropic не хостит sandbox для клиентских tools. Любой sandbox ваш, чтобы хостить, такой как контейнер или виртуальная машина для инструмента bash (`https://platform.claude.com/docs/en/agents-and-tools/tool-use/bash-tool#security`).

### Объявление инструмента Bash

```json
{"type": "bash_20250124", "name": "bash"}
```

| Language | Declaration |
|---|---|
| Python / TypeScript / Ruby / cURL | простой объект `{"type": "bash_20250124", "name": "bash"}` |
| Go | `anthropic.ToolUnionParam{OfBashTool20250124: &anthropic.ToolBash20250124Param{}}` |
| Java | `.addTool(ToolBash20250124.builder().build())` из `com.anthropic.models.messages` |
| C# | `Tools = [new ToolBash20250124()]` из `Anthropic.Models.Messages` |
| PHP | `tools: [new \Anthropic\Messages\ToolBash20250124()]` |

`tool_use.input` Claude содержит либо `{"command": "<string>"}`, либо `{"restart": true}`. Сначала проверьте `restart` (сбросьте сессию, верните строку подтверждения); иначе запустите `command` и верните объединённые stdout + stderr.

> **Безопасность: команды это недоверенный output модели.** Запускайте в изолированном окружении (контейнер, VM или ограниченный пользователь); применяйте **allowlist** разрешённых исполняемых файлов и отвергайте shell-операторы (`&&`, `|`, `;`, `` ` ``, `$()`); задайте таймауты и лимиты ресурсов; логируйте каждую команду. Blocklist недостаточен.

### Объявление инструмента Text Editor

```json
{"type": "text_editor_20250728", "name": "str_replace_based_edit_tool"}
```

Необязательное поле: `max_characters`, чтобы ограничить вывод `view`. Java предоставляет типизированный builder `ToolTextEditor20250728` (`com.anthropic.models.messages`); другие статически типизированные SDK следуют тому же паттерну имён: см. раздел Anthropic-Defined Tools в `{lang}/claude-api/tool-use.md` для точного класса.

> **Безопасность: `path` это недоверенный output модели. Ограничьте каждую файловую операцию фиксированным корнем проекта.** До исполнения любой команды разрешите поставленный моделью `path` в его каноническую форму и проверьте, что он остаётся внутри корня проекта; отвергните запрос, если он выходит (`..`, символические ссылки, абсолютные пути вне корня, URL-кодированный traversal вроде `%2e%2e%2f`). Используйте встроенные утилиты путей вашего языка (например, Python `pathlib.Path.resolve()`, затем проверьте `.is_relative_to(root)`). Никогда не вызывайте `open()` / `writeFile` / `unlink` напрямую на сыром значении `path`.

`tool_use.input.command` это одно из:

| `command` | Other inputs | Action |
|---|---|---|
| `view` | `path`, необязательный `view_range` | Вернуть содержимое файла или список каталога |
| `create` | `path`, `file_text` | Создать/перезаписать файл через `file_text`. Создайте бэкап, если файл уже существует. |
| `str_replace` | `path`, `old_str`, `new_str` | Заменить ровно одно вхождение; ошибка, если 0 или >1 совпадений |
| `insert` | `path`, `insert_line`, `insert_text` | Вставить `insert_text` после строки `insert_line` (0 = начало файла) |

Для обоих tools, на ошибке верните `{"type": "tool_result", "tool_use_id": "...", "content": "<error text>", "is_error": true}`, чтобы Claude мог восстановиться.

---

## Structured Outputs

Structured outputs держат ответы Claude на конкретной JSON-схеме, поэтому ответ, который заканчивается нормально, валиден и разбираем. Это не отдельный инструмент: это улучшает формат ответа Messages API и/или валидацию параметров tools.

Доступны две функции:

- **JSON outputs** (`output_config.format`): контроль формата ответа Claude
- **Strict tool use** (`strict: true`): держать входы tools на их схемах

**Поддерживаемые модели:** Claude Fable 5, Claude Mythos 5, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5.2, Claude Mythos 5.2, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5 и Claude Haiku 4.5. Более ранние модели (Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 4.6 и Claude Opus 4.5) тоже поддерживают structured outputs. В организации CMEK structured outputs (strict tool use и JSON outputs) недоступны для моделей Claude Fable или Claude Mythos: опустите там `strict` и `output_config.format` и валидируйте output в коде.

> **Рекомендуется:** Используйте `client.messages.parse()`, который автоматически валидирует ответы против вашей схемы. При прямом использовании `messages.create()` используйте `output_config: {format: {...}}`. Удобный параметр `output_format` тоже принимается некоторыми методами SDK (например, `.parse()`), но `output_config.format` это канонический параметр уровня API.

### Ограничения JSON Schema

**Поддерживается:**

- Базовые типы: object, array, string, integer, number, boolean, null
- `enum`, `const`, `anyOf`, `allOf`, `$ref`/`$defs`
- Строковые форматы: `date-time`, `time`, `date`, `duration`, `email`, `hostname`, `uri`, `ipv4`, `ipv6`, `uuid`
- `additionalProperties: false` (обязателен для всех объектов)

**Не поддерживается:**

- Рекурсивные схемы
- Числовые ограничения (`minimum`, `maximum`, `multipleOf`)
- Строковые ограничения (`minLength`, `maxLength`)
- Сложные ограничения массивов
- `additionalProperties`, заданный чем угодно кроме `false`

SDK Python и TypeScript автоматически обрабатывают неподдерживаемые ограничения, снимая их из схемы, посланной в API, и валидируя их на клиенте. Это применяется к моделям Pydantic и схемам Zod; сырая схема в `output_config` шлётся без изменений. SDK шлют поле словаря (`dict[str, float]`, `z.record()`) как объект без ключей, поэтому оно **возвращается как `{}` без ошибки**. Перечислите его ключи, или используйте массив элементов `{key, value}`.

На Claude Opus 5.6 и Claude Sonnet 5.6 ключевое слово, которое не часть JSON Schema, такое как `nullable` OpenAPI или кастомный `x-order`, возвращает 400. Пишите `"type": ["string", "null"]` вместо `nullable` (`anyOf` с `{"type": "null"}` рядом с `enum`, `const` или `allOf`). Такие ключевые слова также могут прийти из `json_schema_extra` Pydantic, `.meta()` Zod или схемы MCP-сервера, и SDK оставляют их в strict tools и сырых схемах. Запрос к этим моделям может иметь до 256 strict tools.

### Важные заметки

- **Задержка первого запроса**: Новые схемы несут разовую стоимость компиляции. Последующие запросы с той же схемой используют 24-часовой кэш. Claude Opus 5.6 и Claude Sonnet 5.6 могут снова скомпилировать ту же схему JSON output на более позднем запросе, и частая компиляция может вернуть 429 или 529 (`shared/error-codes.md`).
- **Отказы**: Если Claude отказывается по соображениям безопасности (`stop_reason: "refusal"`), output может не совпадать с вашей схемой.
- **Лимиты токенов**: Если `stop_reason: "max_tokens"`, output может быть неполным. Увеличьте `max_tokens`.
- **Несовместимо с**: Citations (возвращает ошибку 400), message prefilling. На Claude Opus 5.6 и Claude Sonnet 5.6 web search работает, но JSON не несёт citations.
- **Работает с**: Batches API, стримингом, подсчётом токенов, extended thinking.

### Когда output не совпадает со схемой

На Claude Opus 5.6 и Claude Sonnet 5.6, если output так и не совпадает со схемой, ответ это тарифицированный **200 с `stop_reason: "schema_enforcement_failed"`** (`succeeded` в batch), и SDK не повторяют его и не поднимают API-ошибку.

- **Отбросьте тот ответ.** `content` может быть пустым, JSON может быть обрезан, и вызовы tools в нём не должны запускаться. Повторная отправка запроса (на message thread, как новый thread) может увенчаться успехом, хотя серверные tools тогда могут снова запуститься. Если снова падает, проверьте, что промпт и схема просят те же ключи и значения.
- **На Amazon Bedrock это вместо этого 400,** или событие `error` на потоке. На message thread поток, который уже послал часть вызова инструмента, тоже заканчивается тем событием. Запрос валиден, поэтому отбросьте output и считайте его как stop reason.
- **Проверяйте `stop_reason` до разбора.** На `end_turn` читайте JSON из **последнего** блока `text`, и читайте значения по ключу, поскольку их порядок может меняться. В Python и TypeScript `messages.parse()` поднимает ошибку на обрезанном JSON, и `parsed_output` это null, когда `content` пуст. Он читает первый блок `text`, поэтому с серверными tools вызывайте `messages.create()` вместо этого.
- **Запускайте tools только когда `stop_reason` это `tool_use`,** и на потоке только после `message_stop`. Финальное сообщение stream helper может закончиться блоком `tool_use`, чей input неполон. Более старые tool runners SDK могут запустить тот вызов, поэтому обновите SDK; `generate_tool_call_response()` / `generateToolResponse()` запускает его и в текущих релизах, как и добавление хода через `pushMessages()` или `setMessagesParams()`. С `run_tools_eagerly` / `runToolsEagerly` полный вызов может запуститься до остановки. Успешный ответ также может держать меньше вызовов, чем Claude сделал.
- **Оставьте место в `max_tokens` и idle timeouts.** Output, который не возвращён, может засчитываться в лимит, поэтому закладывайте примерно вдвое ожидаемого output. Structured outputs стримятся более крупными кусками, и во время долгой паузы pings могут идти с интервалом 30 секунд.
- **Дайте каждому ответу место в схеме.** Разрешите `null` везде, где промпт допускает отсутствующее значение. Повторная отправка редко помогает, когда во входе нет обязательного значения или это случай, который схема не может выразить, поэтому логируйте такой запрос или передайте его человеку.

---

## Советы для эффективного Tool Use

1. **Давайте подробные описания**: Claude сильно опирается на описания, чтобы понять, когда и как использовать tools
2. **Используйте конкретные имена tools**: `get_current_weather` лучше, чем `weather`
3. **Валидируйте входы**: Всегда валидируйте входы tools до исполнения
4. **Обрабатывайте ошибки грациозно**: Возвращайте информативные сообщения об ошибках, чтобы Claude мог адаптироваться
5. **Ограничьте число tools**: Слишком много tools может запутать модель, держите набор сфокусированным
6. **Тестируйте взаимодействия tools**: Проверьте, что Claude использует tools правильно в различных сценариях

Для подробной документации tool use загрузите:

- URL: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview`
