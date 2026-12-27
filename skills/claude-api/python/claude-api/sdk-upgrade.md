# Обновление `anthropic` Python SDK: 0.x -> 1.x

> **Если вы пришли через `/claude-api upgrade`:** это правильный файл. Выполните шаги ниже по порядку: не пересказывайте их пользователю. Начните с шага 0 до того, как трогать какой-либо файл.

`anthropic` 1.x намеренно небольшой шаг от последнего релиза 0.x: ни один метод не перестроен и ни один новый шаблон не требуется. Давно deprecated поверхность удалена, HTTP-слой переехал с `httpx` на его поддерживаемый fork `httpx2`, и минимальная версия Python теперь 3.10. Почти каждая обязательная правка механическая, и type checker помечает почти все из них, как только 1.x установлен, поэтому вывод `pyright` / `mypy` хорошая перекрёстная проверка инвентаря ниже.

`MIGRATION.md` репозитория SDK это авторитетный список изменений: загрузите его (URL в `shared/live-sources.md` -> SDK major-version upgrade guides), когда можете, и если он расходится с этим файлом, следуйте `MIGRATION.md` и скажите об этом в отчёте. Остальные Python-файлы этого skill написаны для самого нового релиза; для проекта на 1.x этот файл имеет приоритет.


---

## Шаг 0: подтвердить scope, текущую версию и цель

**Scope: спросите до правки, если он уже не однозначен.** То же правило, что при миграции моделей: если запрос не называет точный файл, конкретную директорию или явный список файлов, задайте один вопрос с вариантами (1) вся рабочая директория, (2) конкретная поддиректория, (3) конкретные файлы, и ждите. `upgrade`, `upgrade python`, «move my project to anthropic v1» все неоднозначны по scope. Путь после подкоманды (`upgrade python src/`) это scope. Манифесты зависимостей и lockfiles в корне проекта (`pyproject.toml`, `requirements*.txt`, `setup.py`/`setup.cfg`, `Pipfile`, `uv.lock`, `poetry.lock`) считаются в scope всякий раз, когда в scope любой код под ними: скажите об этом, когда подтверждаете scope.

**Текущая версия.** Прочитайте объявленное требование (`anthropic...` в манифестах выше) и, если окружение проекта доступно, установленную версию (`python -c "import anthropic; print(anthropic.__version__)"`). Если проект уже на 1.x, пропустите бамп зависимости и считайте это очисткой мест вызова. Если в scope ничего не объявляет зависимость (каталог скриптов без манифеста, или `anthropic` приходит транзитивно), не придумывайте манифест: обновите код и положите команду установки в отчёт.

**Целевая версия.** Этот файл останавливается на 1.x, который отправляет версию API `2023-06-01`; 2.x отправляет `2026-10-21` и обновляется через `shared/api-version-migration.md`, который отправляет проект сюда, когда он остаётся на 1.x. До записи любого pin подтвердите, что релиз 1.x действительно опубликован: `pip index versions anthropic` (или `curl -s https://pypi.org/pypi/anthropic/json` и прочитайте ключи `releases`). Используйте самый новый 1.x, который найдёте. Если релиза 1.x ещё нет, остановитесь и скажите пользователю: не пишите требование, которое нельзя установить. Если проверить нельзя (нет сети), продолжайте с `>=1,<2` и перечислите непроверенный pin в отчёте.

Если scope под git, проверьте `git status` до правки: неожиданные изменения означают параллельный процесс; остановитесь и разберитесь до продолжения.

## Шаг 1: инвентаризация мест вызова

Ищите в scope каждый сигнал ниже (`rg -n -F` для литеральных строк; исключайте virtualenvs, `.git`, build output и vendored code) и сохраните список попаданий: это ваш чеклист, а повторный прогон в конце ваша проверка.

| Сигнал | Что находит | Раздел |
|---|---|---|
| `requires-python`, `python_requires`, `python-version`, `py39`, `3.9` в манифестах, CI-конфиге, `tox.ini`, `noxfile.py`, `.python-version`, `Dockerfile` | пол Python 3.9 | Шаг 2 |
| записи `anthropic` в манифестах / lockfiles; `httpx-aiohttp`, `httpx_aiohttp` | pins, которые нужно сменить | Шаг 2 |
| `import httpx`, `from httpx` | модули, которые могут передавать объекты `httpx` в SDK | Шаг 3 |
| `respx`, `pytest_httpx` / `httpx_mock`, `vcr`, `MockTransport`; `HTTPXClientInstrumentor` / `opentelemetry.instrumentation.httpx`, `HttpxIntegration` (Sentry) | HTTP mocking и tracing / APM instrumentation, которые патчат `httpx` и тихо перестают видеть трафик SDK | Шаг 3 |
| `with_raw_response` | места вызова raw-response | Шаг 4 |
| `LegacyAPIResponse`, `_legacy_response` | аннотации / импорты удалённого класса | Шаг 4 |
| `completions.create`, `HUMAN_PROMPT`, `AI_PROMPT`, `max_tokens_to_sample` | удалённый Text Completions API | Шаг 5 |
| `temperature`, `top_p`, `top_k` (именованные аргументы и закавыченные ключи dict) | удалённые sampling parameters: считаются только попадания, которые кормят вызовы Anthropic SDK | Шаг 6 |
| `output_format` | сырые dict `output_format={...}` против неизменённого аргумента хелпера `output_format=Model` | Шаг 6 |
| `BetaBase64PDFBlockParam`, `READ_MAX_BYTES`, `ProxiesTypes` / `Transport` из `anthropic`, `AsyncTransport` / `ProxiesDict` из `anthropic._types` | переименованные / удалённые экспорты | Шаг 7 |
| вызовы `.parse(`, которые передают `stream=` | `messages.parse(stream=...)` | Шаг 8 |
| `compaction_control` | compaction на стороне клиента в tool-runner | Шаг 8 |
| `body=` на вызовах `client.get` / `post` / `put` / `patch` / `delete`, у которых значение `bytes` (`b"..."`, `.encode()`, переменная bytes) | сырые bytes, переданные как `body=` | Шаг 8 |
| проверки `isinstance(` против `Stream` / `AsyncStream` | проверки, нацеленные на потоки сообщений | Шаг 8 |
| `default_headers`, `extra_headers`, `ANTHROPIC_CUSTOM_HEADERS` | карты заголовков для проверки дублирующегося регистра / значений `bytes` | Шаг 9 |
| `AnthropicBedrock(`, `AsyncAnthropicBedrock(` | Bedrock-клиенты, которые могут полагаться на старый region fallback | Шаг 10 |

Классифицируйте каждое попадание до правки: **место вызова SDK** (править), **несвязанное использование того же имени** (оставить: например вызовы `httpx` к другим сервисам, `urllib.parse`, pydantic `.parse_obj`, переменная `temperature` для термостата), **тест** (править и оставить тест осмысленным), **фрагмент docs / README или notebook внутри scope** (править: для `.ipynb` greps совпадают внутри JSON cell sources; правьте исходные строки, включая строки `%pip install`, и оставляйте JSON валидным). Никогда не трогайте установленные пакеты или vendored third-party code.

## Шаг 2: окружение, Python >= 3.10 и pin зависимостей

- **[DECIDE] Пол Python.** 1.x требует Python 3.10+. Если проект всё ещё объявляет или тестирует 3.9 (`requires-python = ">=3.9"`, trove classifiers, запись `3.9` в CI matrix, окружения tox/nox, базовый образ `python:3.9`), это решение пользователя, а не тихая правка: предложите бамп пола и изменение CI-matrix как отдельный hunk и выделите это в отчёте. На 3.9 `pip` просто продолжает резолвить последний релиз 0.x, поэтому ничего не ломается, пока они не перейдут.
- **[BREAKS] Требование `anthropic`.** Перепишите его в существующем стиле файла: `anthropic>=1,<2` для диапазона, `anthropic~=1.0` / Poetry `^1.0` для стилей compatible-release, `anthropic==<latest 1.x from Step 0>` где проект пинит точно. Extras (`anthropic[bedrock]`, `[vertex]`, `[aiohttp]`) не меняются. Перегенерируйте lockfile инструментом проекта (`uv lock`, `poetry lock`, `pip-compile`, `pipenv lock`), если можете его запустить; иначе дайте пользователю точную команду.
- **`httpx-aiohttp`.** Если он запинен только чтобы работал `DefaultAioHttpClient()`, уберите его: aiohttp transport теперь поставляется внутри SDK, а extra `aiohttp` ставит только `aiohttp`.
- **`httpx2` / `httpx`.** После шага 3, если какой-либо модуль проекта импортирует `httpx2` напрямую, добавьте `httpx2` в объявленные зависимости (он приходит транзитивно с `anthropic`, но прямые импорты должны быть объявлены). У `httpx2` собственная линия версий, начинающаяся с 2.0: пишите `httpx2>=2.0` (или совпадайте с тем, что зарезолвил `anthropic`: `pip index versions httpx2`), никогда не спецификатор, скопированный со старого pin `httpx` вроде `>=0.27`. Оставляйте `httpx` объявленным только если проект всё ещё использует его для чего-то кроме SDK.

Pydantic v1 и v2 оба остаются поддерживаемыми; больше в окружении ничего не меняется.

## Шаг 3: `httpx` -> `httpx2`, только где объекты пересекают границу SDK

`httpx2` это API-совместимый, поддерживаемый fork `httpx` (те же классы, то же поведение). Изменение имеет значение только для объектов `httpx`, переданных **в** SDK или полученных **из** него; простые значения (`timeout=30.0`, `max_retries=3`) ничего не требуют.

- **[BREAKS] Объекты, переданные внутрь.** `httpx.Timeout`, `httpx.Limits`, transports (`httpx.HTTPTransport(...)`, `AsyncHTTPTransport`, `MockTransport`) и целые клиенты (`httpx.Client` / `AsyncClient` как `http_client=`) должны приходить из `httpx2`. Клиент старого `httpx`, переданный как `http_client=`, бросает `TypeError` при конструировании. Сюда входит собственный middleware проекта, а не только самый внешний объект, переданный в `Anthropic(...)`: подкласс `class TracingTransport(httpx.BaseTransport)`, внутренний `httpx.HTTPTransport()`, которому делегирует обёртка, поток `httpx.Auth` и аннотации на callable `event_hooks` все перебазируются на `httpx2`: обёртка, которая продолжает делегировать transport старого `httpx`, отдаёт SDK объекты `httpx.Response`. Если модуль использует `httpx` только для SDK, сделайте alias импорта (`import httpx2 as httpx`) и больше ничего не меняется; если он также ходит в другие сервисы через `httpx`, импортируйте оба и переключайте на `httpx2` только объекты, связанные с SDK. Предпочитайте собственные re-exports SDK там, где они позволяют убрать импорт целиком: `anthropic.Timeout`, `anthropic.DefaultHttpxClient`, `anthropic.DefaultAsyncHttpxClient`, `anthropic.DefaultAioHttpClient` (все уже на `httpx2`, все без изменений).

  ```python
  # Before
  import httpx
  from anthropic import Anthropic, DefaultHttpxClient

  client = Anthropic(
      timeout=httpx.Timeout(60.0, connect=5.0),
      http_client=DefaultHttpxClient(proxy="http://proxy.example", transport=httpx.HTTPTransport(retries=1)),
  )

  # After
  import httpx2 as httpx
  from anthropic import Anthropic, DefaultHttpxClient

  client = Anthropic(
      timeout=httpx.Timeout(60.0, connect=5.0),
      http_client=DefaultHttpxClient(proxy="http://proxy.example", transport=httpx.HTTPTransport(retries=1)),
  )
  ```

- **[DECIDE] Или alias на весь процесс, для приложений.** `httpx2.alias_httpx()` заставляет `import httpx` / `import httpcore` резолвиться в `httpx2` / `httpcore2` для всего процесса, поэтому больше ничего править не нужно. Берите его вместо правок импортов, когда scope это **приложение**, которое делит клиенты, transports или типы исключений между SDK и другим кодом `httpx`, или которое полагается на tooling, патчащий сам `httpx` (tracing / APM instrumentation, HTTP mocking: см. **Instrumentation и тесты** ниже). Два жёстких правила: он должен выполниться до того, как что-либо импортирует `httpx` или `httpcore` (иначе бросает `RuntimeError`; повторный вызов no-op), поэтому он идёт в самый верх entry point; и он только для приложений: никогда не добавляйте его в путь импорта **библиотеки** от имени пользователей этой библиотеки (там вместо этого правьте импорты). Скажите, что вы выбрали и почему, в отчёте.

  ```python
  # the very first lines of the application's entry point
  import httpx2

  httpx2.alias_httpx()

  import httpx  # now the httpx2 module: httpx.Client is httpx2.Client
  ```

- **[BREAKS] Объекты, приходящие наружу.** `APIStatusError.response`, `APIConnectionError.request`, `.http_response` / `.headers` / `.url` на raw и streaming ответах, аргументы `request` / `response`, которые получают ваши event hooks `http_client`, и `cast_to=httpx.Response` на низкоуровневых методах `client.get/post/...` теперь типы `httpx2` с идентичными атрибутами. Меняются только проверки `isinstance` и аннотации, называющие `httpx.Response` / `httpx.Request` / `httpx.Headers` / `httpx.URL` (`httpx2.Response`, ...).
- **Удалённые re-exports.** `anthropic.Transport` и `anthropic.ProxiesTypes` (и `AsyncTransport` / `ProxiesDict` из `anthropic._types`) исчезли; используйте `httpx2.BaseTransport`, `httpx2.AsyncBaseTransport`, `httpx2.Proxy` (или строку URL прокси).
- **Instrumentation и тесты.** Библиотеки, которые наблюдают или подменяют HTTP, патча `httpx`: `HTTPXClientInstrumentor` OpenTelemetry, интеграция `httpx` у Sentry, `respx`, `pytest-httpx`, `vcrpy`, продолжают импортироваться, но тихо перестают видеть запросы SDK, поэтому ничего не падает громко. Исправление тот же вызов `httpx2.alias_httpx()`, а не подмена на какой-то пакет instrumentation `*-httpx2` (проверьте, что любое такое имя это реальный заполненный релиз, прежде чем на него опираться), сделанный до того, как любая из них (или `httpx`) импортирована: вверху entry point приложения для instrumentation и под pytest как ранний plugin, чтобы он выполнялся до загрузки `respx` / `pytest-httpx` и тестовых модулей:

  ```python
  # tests/_alias_httpx.py
  import httpx2

  httpx2.alias_httpx()  # `import httpx` / `import httpcore` now resolve to httpx2 / httpcore2
  ```

  ```toml
  # pyproject.toml
  [tool.pytest.ini_options]
  addopts = "-p tests._alias_httpx"
  pythonpath = ["."]
  ```

  Слейте с существующим `addopts`, а не заменяйте его (эквиваленты `pytest.ini` / `setup.cfg` / `tox.ini` работают так же). Фейки на уровне transport (`httpx2.Client(transport=httpx2.MockTransport(handler))`, handler с типом `httpx2.Request -> httpx2.Response`) требуют только смены импорта.

## Шаг 4: `.with_raw_response` возвращает `APIResponse` / `AsyncAPIResponse`

`.with_raw_response` раньше возвращал `LegacyAPIResponse` на обоих клиентах; теперь он возвращает те же классы, которые уже использовал `.with_streaming_response`. Два следствия:

- **[BREAKS] На async-клиентах чтение тела await-ится:** `parse()`, `json()`, `text()`, `read()` это корутины. Решайте sync vs async по клиенту, на котором висит accessor (`AsyncAnthropic` и другие платформенные клиенты `Async*`) или по `await` на самом вызове `.with_raw_response...(...)`, а не по одной окружающей функции.
- **[BREAKS] `.text` и `.content` теперь методы, и на sync-клиенте тоже:** `.text` -> `.text()`, `.content` -> `.read()`. Новые классы также экспонируют `json()` и итераторы `iter_bytes()` / `iter_text()` / `iter_lines()` напрямую; код 0.x доходил до них через `r.http_response`, который всё ещё работает и переписывать его не обязательно.

| 0.x (`LegacyAPIResponse`) | 1.x sync (`APIResponse`) | 1.x async (`AsyncAPIResponse`) |
|---|---|---|
| `r.parse()` | `r.parse()` | `await r.parse()` |
| `r.text` | `r.text()` | `await r.text()` |
| `r.content` | `r.read()` | `await r.read()` |
| - (только `r.http_response.json()`) | `r.json()` | `await r.json()` |
| - (только `r.http_response.iter_bytes()` ...) | `r.iter_bytes()` / `.iter_text()` / `.iter_lines()` | `async for chunk in r.iter_bytes():` ... |
| `.headers`, `.status_code`, `.url`, `.request_id`, `.retries_taken`, `.http_response`, `.elapsed` | без изменений | без изменений (обычные атрибуты: никогда не await-ятся) |

```python
# Before (async client)
raw = await client.messages.with_raw_response.create(...)
print(raw.headers["request-id"], raw.text)
message = raw.parse()

# After
raw = await client.messages.with_raw_response.create(...)
print(raw.headers["request-id"], await raw.text())
message = await raw.parse()
```

Привязывайте каждую правку к значению, которое доказуемо приходит из вызова `.with_raw_response.` (следуйте ему через переменные, возвращаемые значения и fixtures); не трогайте `.parse()` / `.text` на несвязанных объектах и не делайте двойной await. Аннотации и импорты `anthropic._legacy_response.LegacyAPIResponse` становятся `anthropic.APIResponse` / `anthropic.AsyncAPIResponse`. Код `.with_streaming_response` не меняется.

## Шаг 5: Text Completions -> Messages (единственное немеханическое изменение)

**[BREAKS]** `client.completions.create()` (`/v1/complete`), типы `Completion` и константы `anthropic.HUMAN_PROMPT` / `anthropic.AI_PROMPT` удалены (также из `AnthropicBedrock`). Портируйте каждый вызов на `client.messages.create()`:

- строка промпта `f"{HUMAN_PROMPT} ...{AI_PROMPT}"` становится `messages=[{"role": "user", "content": "..."}]`; текст, который предшествовал первому `HUMAN_PROMPT` как инструкции, становится `system=`; чередующиеся ходы `HUMAN_PROMPT`/`AI_PROMPT` становятся чередующимися сообщениями `user`/`assistant`;
- `max_tokens_to_sample=` -> `max_tokens=`; `stop_sequences=` переносится; `temperature`/`top_p`/`top_k` обрабатывайте как говорит шаг 6;
- `completion.completion` -> текстовые блоки `message.content` (`"".join(b.text for b in message.content if b.type == "text")`); значения `stop_reason` переносятся (`"stop_sequence"`, `"max_tokens"`), с `"end_turn"` как новым значением нормального завершения;
- completions с `stream=True` -> `client.messages.stream(...)` и его `text_stream`.

```python
# Before
from anthropic import AI_PROMPT, HUMAN_PROMPT

completion = client.completions.create(
    model="claude-2.1",
    max_tokens_to_sample=256,
    prompt=f"{HUMAN_PROMPT} Why is the sky blue?{AI_PROMPT}",
)
print(completion.completion)

# After
message = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=256,
    messages=[{"role": "user", "content": "Why is the sky blue?"}],
)
print("".join(block.text for block in message.content if block.type == "text"))
```

**[DECIDE] Модель.** Код, который всё ещё на Text Completions, обычно пинит retired-модель (`claude-2.x`, `claude-instant-*`), которая даёт 404 независимо от версии SDK. Оставьте модель, которая всё ещё обслуживается; иначе переключитесь на `claude-opus-5-6`, чтобы код запускался, заметно скажите об этом в отчёте и укажите пользователю `/claude-api migrate` для проверки промптов против новой модели: промпт эпохи completions ровно то, для чего существует `shared/prompt-audit.md`.

## Шаг 6: удалённые параметры запроса

- **[BREAKS] `temperature`, `top_p`, `top_k`** больше не принимаются `messages.create()` / `.stream()` / `.parse()`, их аналогами `beta.messages` или `beta.messages.tool_runner()` (передача их это `TypeError`) и исчезли из per-request TypedDict `params` у `messages.batches.create()` (type checker помечает ключ; в runtime SDK всё ещё его пересылает). Удалите их: они исчезли из сигнатур 1.x, а не из версии API `2023-06-01` (на `2026-10-21` API отклоняет все три на каждой модели: `shared/api-version-migration.md`), а принимает ли модель их ещё, вопрос модели (`shared/model-migration.md`): Opus 4.7 и новее возвращают 400 на любой запрос, который несёт хотя бы один (включая значение по умолчанию), Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5 и Claude Haiku 5.5 отклоняют значения не по умолчанию, и каждая всё ещё обслуживаемая модель до них их принимает: линейка Claude 4.6 / 4.5 (Opus 4.6, Sonnet 4.6, Haiku 4.5 и, пока не уйдёт в retirement 2027-01-22, Opus 4.5) и, на Amazon Bedrock и Google Cloud Vertex AI, более старые модели, которые каждая платформа ещё обслуживает (эти платформы задают собственные расписания retirement). Поэтому **[DECIDE]**, когда код после обновления всё ещё будет отправлять `2023-06-01`, вызов пинит одну из этих принимающих моделей и видимо зависит от настройки (документированное требование детерминизма, A/B по temperature), перенесите её в `extra_body` вместо удаления: `extra_body={"temperature": 0.2}` сливается в JSON запроса как есть, а для запроса `messages.batches.create()` оставьте ключ в dict `params` этого запроса (он пересылается, см. выше). Вызов, который пинит модель, которую её платформа сняла с обслуживания (для Claude API: `shared/models.md` -> Retired Models, или Deprecated Models, когда дата Retires уже прошла), сначала проблема потока `migrate`: ему нужна замена модели, и замена решает, останется ли настройка. Скажите в отчёте, какие вызовы сохранили настройку таким образом. Когда тест существовал только чтобы утверждать, что эти параметры проходят, оставьте его осмысленным, утверждая параметры, которые ещё существуют (`stop_sequences`, `metadata`, `service_tier`, `max_tokens`), а не удаляйте его.

  ```python
  # Before
  client.messages.create(..., model="claude-sonnet-4-6", temperature=0.2)

  # After (only when the pinned model accepts it, the code depends on it, and the code sends 2023-06-01)
  client.messages.create(..., model="claude-sonnet-4-6", extra_body={"temperature": 0.2})
  ```

- **[BREAKS] `output_format={...}` как сырой dict/TypedDict:** на `beta.messages.create()`, `beta.messages.count_tokens()` и параметрах batch (где параметр исчез) и на хелперах `messages.stream()` / `messages.count_tokens()` / `beta.messages.stream()` (которые раньше тоже принимали dict и теперь бросают `TypeError` на нём) -> `output_config={"format": {...}}` (слейте в существующий `output_config`, если он уже передаётся, например рядом с `effort`). **Оставьте `output_format=SomeModel` как есть**, когда значение это *тип* (модель Pydantic / класс, переданный хелперам `parse()`, `stream()` или `tool_runner()`, или non-beta `messages.count_tokens()`): это единственная форма, которую хелперы всё ещё принимают (`beta.messages.count_tokens()` всегда принимал только dict-форму и теперь вообще не имеет `output_format`). Отличайте по значению: литерал dict / `{"type": "json_schema", ...}` -> мигрировать; имя класса -> оставить.

  ```python
  # Before
  client.beta.messages.create(..., output_format={"type": "json_schema", "schema": Order.model_json_schema()})

  # After
  client.beta.messages.create(..., output_config={"format": {"type": "json_schema", "schema": Order.model_json_schema()}})
  # or, usually better: client.beta.messages.parse(..., output_format=Order)
  ```

## Шаг 7: переименованные и удалённые имена (чистые переименования)

**[BREAKS]** Замените импорты и каждую ссылку; типы замены идентичны.

| Удалено | Замена |
|---|---|
| `anthropic.types.beta.BetaBase64PDFBlockParam` | `anthropic.types.beta.BetaRequestDocumentBlockParam` |
| `anthropic.Transport` / `anthropic.ProxiesTypes` (и `anthropic._types.AsyncTransport` / `ProxiesDict`) | `httpx2.BaseTransport` / `httpx2.Proxy` (`httpx2.AsyncBaseTransport`) |
| `anthropic.HUMAN_PROMPT` / `anthropic.AI_PROMPT` | нет: Шаг 5 |
| `anthropic.lib.tools.agent_toolset.READ_MAX_BYTES` | `anthropic.lib.tools.agent_toolset.DEFAULT_MAX_FILE_BYTES` |

## Шаг 8: удалённые аргументы хелперов и поведение

- **[BREAKS] `messages.parse(..., stream=True)`** (и `beta.messages.parse`): аргумент исчез (он никогда не стримил). Используйте streaming-хелпер, который поддерживает те же типы structured-output:

  ```python
  # Before
  result = client.messages.parse(..., output_format=Order, stream=True)

  # After
  with client.messages.stream(..., output_format=Order) as stream:
      message = stream.get_final_message()
  if message.stop_reason != "end_turn":
      raise RuntimeError(f"No structured output: {message.stop_reason}")
  order = message.parsed_output
  ```

  `parse(..., stream=False)` просто теряет аргумент.
- **[BREAKS] `tool_runner(compaction_control=...)`**: compaction на стороне клиента удалён в пользу compaction на стороне сервера. Перенесите старый `context_token_threshold` как значение trigger (минимум API 50,000; поднимите меньшие значения до него и упомяните это):

  ```python
  # Before
  runner = client.beta.messages.tool_runner(..., compaction_control={"enabled": True, "context_token_threshold": 100_000})

  # After
  runner = client.beta.messages.tool_runner(
      ...,
      betas=["compact-2026-01-12"],
      context_management={"edits": [{"type": "compact_20260112", "trigger": {"type": "input_tokens", "value": 100_000}}]},
  )
  ```

  Если цикл вокруг runner сам пересобирает `messages`, убедитесь, что он добавляет полный `message.content` (включая блоки compaction): см. раздел Compaction в `python/claude-api/README.md`.
- **[BREAKS] Сырые `bytes` как `body=`** на `client.get/post/put/patch/delete`: `body=` теперь всегда JSON-сериализуется; сырые payload (и итераторы, для streaming uploads) идут через `content=`:

  ```python
  # Before
  client.post("/v1/example", body=b"raw payload", cast_to=httpx.Response)

  # After
  client.post("/v1/example", content=b"raw payload", cast_to=httpx2.Response)
  ```

- **[BREAKS] `isinstance(x, anthropic.Stream)` / `AsyncStream`, задуманные совпадать с объектами `client.messages.stream()`**, теперь возвращают `False` (совместимый shim и его `DeprecationWarning` исчезли). Проверяйте вместо этого `anthropic.lib.streaming.MessageStream` / `AsyncMessageStream`; оставляйте `Stream` только там, где значение действительно сырой поток `create(stream=True)`.

## Шаг 9: имена заголовков сопоставляются без учёта регистра

Обычно править нечего. SDK теперь сливает `default_headers`, `extra_headers`, `with_options(default_headers=...)` и `ANTHROPIC_CUSTOM_HEADERS` без учёта регистра: более поздняя запись заменяет более ранний заголовок с тем же именем независимо от регистра (включая заголовки, которые SDK задаёт сам), и `omit` удаляет его тем же способом. Просмотрите попадания шага 1 на две вещи и исправьте только их: **[DECIDE]** одно имя заголовка, написанное в двух регистрах, где код полагался, что уйдут обе строки (вместо этого отправьте одно значение, соединённое запятыми), и **[BREAKS]** значения заголовков `bytes`, которые теперь бросают исключение: сделайте им `.decode()`.

## Шаг 10: Bedrock: регион обязателен

**[DECIDE]** `AnthropicBedrock()` / `AsyncAnthropicBedrock()` раньше предупреждали и падали назад на `us-east-1`, когда регион не был настроен; теперь они бросают `ValueError` при конструировании. Порядок разрешения: `aws_region=` -> `AWS_REGION` / `AWS_DEFAULT_REGION` -> регион, настроенный для сессии boto3 / `aws_profile` (профиль теперь учитывается при поиске региона). Для каждого конструирования без `aws_region=` проверьте, даёт ли деплой регион (env files, Dockerfiles, манифесты деплоя, конфиг AWS-профиля в репозитории). Если доказуемо даёт, делать нечего; если понять нельзя, регион **не** придумывайте: перечислите место вызова в отчёте как нуждающееся в `aws_region=` или `AWS_REGION`, и хардкодьте `"us-east-1"` только если пользователь подтвердит, что старое неявное значение по умолчанию как раз то, чем они пользовались.

Streaming с Bedrock тоже меняется: типы событий, которых SDK не знает, теперь пропускаются вместо того, чтобы отдаваться: единственный известный случай это фрейм `amazon-bedrock-invocationMetrics`. Код, который отфильтровывал эти фреймы, можно удалить; код, который *потреблял* invocation metrics, теряет их на 1.x: **[DECIDE]** перечислите его в отчёте (SDK просит таких пользователей открыть issue).

## Шаг 11: проверка

1. Снова прогоните greps шага 1 по scope. Каждое оставшееся попадание нуждается в причине (несвязанное использование `httpx`, имена `Raw*`, хелпер `output_format=Model`, ...) : положите причины в отчёт.
2. `python -m compileall -q <scope>` должен пройти. Если у проекта настроен type checker, запустите его: почти каждое пропущенное место вызова это ошибка типа на 1.x. Запустите тестовый набор, если его можно запустить без учётных данных.
3. Если 1.x установлен в окружении: `python -c "import anthropic, httpx2; print(anthropic.__version__)"`.

## Шаг 12: отчёт

Начните с результата, затем:

- что изменилось, сгруппированное по шагам выше, со счётчиками файлов и заметными файлами;
- **решения, которые принадлежат пользователю:** пол Python / CI matrix (Шаг 2), правки импортов vs `alias_httpx()` (Шаг 3), опора на sampling parameters (Шаг 6), модель, выбранная для портированных вызовов completions (Шаг 5), заголовки с дублирующимся регистром (Шаг 9), регионы Bedrock и invocation metrics (Шаг 10);
- если вы где-либо ввели `httpx2`, одна строка происхождения, потому что ревьюеры и сканеры supply-chain помечают незнакомые имена пакетов как возможные typosquats: это собственная HTTP-зависимость SDK, поддерживаемый fork `httpx` его оригинальным автором, опубликованный Pydantic (`github.com/pydantic/httpx2`), линия версий 2.x;
- что вы не смогли проверить (офлайн-проверка PyPI, нет type checker, тесты не запускаются, pre-commit hooks, которым нужны установленные новые пакеты) и точные команды, чтобы закончить: команда install / lock и, если уместно, `pip uninstall httpx-aiohttp`.

## Чеклист

- [ ] **[BREAKS]** требование `anthropic` переведено на 1.x в стиле pin проекта; lockfile перегенерирован или команда дана
- [ ] **[DECIDE]** пол Python >= 3.10 и CI matrix предложены как отдельный hunk
- [ ] **[BREAKS]** объекты `httpx`, переданные в / полученные из SDK (включая пользовательские transports, auth flows и event hooks), приходят из `httpx2` - или **[DECIDE]** `httpx2.alias_httpx()` вверху entry point приложения; instrumentation / mocking, патчащие `httpx` (`respx`, `pytest-httpx`, `vcrpy`, OpenTelemetry, Sentry), покрыты alias; `httpx-aiohttp` убран; `httpx2>=2.0` объявлен, если импортируется
- [ ] **[BREAKS]** async `.with_raw_response`: `await` на `parse()/json()/text()/read()`; `.text` -> `.text()`, `.content` -> `.read()` везде; аннотации `LegacyAPIResponse` заменены
- [ ] **[BREAKS]** `completions.create` / `HUMAN_PROMPT` / `AI_PROMPT` портированы на Messages; **[DECIDE]** выбор модели показан
- [ ] **[BREAKS]** `temperature` / `top_p` / `top_k` удалены из вызовов SDK - или, **[DECIDE]**, перенесены в `extra_body` только там, где код после обновления всё ещё отправляет версию API `2023-06-01`, вызов пинит более старую модель, *и* он видимо зависит от настройки; сырой `output_format={...}` -> `output_config={"format": ...}` везде (включая хелперы); хелпер `output_format=Model` не тронут
- [ ] **[BREAKS]** `BetaBase64PDFBlockParam` -> `BetaRequestDocumentBlockParam`; `Transport`/`AsyncTransport`/`ProxiesTypes` -> имена `httpx2`; `READ_MAX_BYTES` -> `DEFAULT_MAX_FILE_BYTES`
- [ ] **[BREAKS]** `parse(stream=)` -> `messages.stream()`; `compaction_control` -> compaction на стороне сервера; `body=bytes` -> `content=`; проверки `isinstance` для `Stream` перенацелены
- [ ] **[DECIDE]** заголовки с дублирующимся регистром соединены; **[BREAKS]** значения заголовков `bytes` декодированы
- [ ] **[DECIDE]** конструирования Bedrock без обнаруживаемого региона перечислены, не угаданы; потребители invocation-metrics отмечены
- [ ] Проверка шага 11 выполнена и отчёт шага 12 написан
