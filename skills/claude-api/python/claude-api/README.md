# Claude API - Python

## Установка

```bash
pip install anthropic
```

## Инициализация клиента

```python
import anthropic

# Default - resolves credentials from the environment:
# ANTHROPIC_API_KEY, or ANTHROPIC_AUTH_TOKEN, or an `ant auth login` profile.
# Prefer this for local dev; don't hardcode a key.
client = anthropic.Anthropic()

# Explicit API key (only when you must inject a specific key)
client = anthropic.Anthropic(api_key="your-api-key")

client = anthropic.Anthropic(default_headers={"anthropic-workspace-id": "wrkspc_..."})  # key not scoped to one workspace

# Async client
async_client = anthropic.AsyncAnthropic()
```

---

## Конфигурация клиента

### Переопределения на запрос

Используйте `with_options()`, чтобы переопределить настройки клиента для одного вызова, не изменяя сам клиент:

```python
client.with_options(timeout=5.0, max_retries=5).messages.create(
    model="claude-opus-5-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello"}],
)
```

### Таймауты

Таймаут запроса по умолчанию составляет 10 минут. Передайте float (секунды) или `anthropic.Timeout` для тонкой настройки. При таймауте SDK бросает `anthropic.APITimeoutError` (и повторяет согласно `max_retries`).

```python
client = anthropic.Anthropic(timeout=20.0)
client = anthropic.Anthropic(
    timeout=anthropic.Timeout(60.0, read=5.0, write=10.0, connect=2.0),
)
```

Начиная с 1.0, `anthropic` построен на [`httpx2`](https://pypi.org/project/httpx2/), а не на `httpx`. `anthropic.Timeout` это `httpx2.Timeout`; если вы импортируете HTTP-библиотеку сами, пишите `import httpx2 as httpx`: объект из пакета `httpx` (`httpx.Timeout`, `httpx.Client`, транспорты, лимиты) отклоняется или падает во время запроса. Существующий код эпохи `httpx` покрыт [руководством по миграции на v1](https://github.com/anthropics/anthropic-sdk-python/blob/main/MIGRATION.md) и `/claude-api upgrade python`.

### Повторы

SDK автоматически повторяет ошибки соединения, 408, 409, 429 и >=500 с экспоненциальным backoff (по умолчанию 2 повтора). Задайте `max_retries` на клиенте или через `with_options()`; `max_retries=0` отключает повторы.

### Производительность async (бэкенд aiohttp)

Для высоконагруженных async-нагрузок установите `anthropic[aiohttp]` и передайте `DefaultAioHttpClient` вместо бэкенда httpx2 по умолчанию:

```python
from anthropic import AsyncAnthropic, DefaultAioHttpClient

async with AsyncAnthropic(http_client=DefaultAioHttpClient()) as client:
    ...
```

### Свой HTTP-клиент (прокси, base URL)

Используйте `DefaultHttpxClient` / `DefaultAsyncHttpxClient`, а не сырой `httpx2.Client` (и никогда клиент из пакета `httpx`), чтобы сохранить таймауты и лимиты соединений SDK по умолчанию:

```python
from anthropic import Anthropic, DefaultHttpxClient

client = Anthropic(
    base_url="http://my.test.server.example.com:8083",  # or ANTHROPIC_BASE_URL env var
    http_client=DefaultHttpxClient(proxy="http://my.test.proxy.example.com"),
)
```

### Логирование

Задайте `ANTHROPIC_LOG=debug` (или `info`), чтобы включить логирование SDK через стандартный модуль `logging`.

---

## Базовый запрос Message

```python
response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    messages=[
        {"role": "user", "content": "What is the capital of France?"}
    ]
)
# response.content is a list of content block objects (TextBlock, ThinkingBlock,
# ToolUseBlock, ...). Check .type before accessing .text.
for block in response.content:
    if block.type == "text":
        print(block.text)
```

---

## System Prompts

```python
response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    system="You are a helpful coding assistant. Always provide examples in Python.",
    messages=[{"role": "user", "content": "How do I read a JSON file?"}]
)
```

### Системные сообщения в середине диалога (зависит от модели)

Для инструкций оператора, которые приходят в середине диалога (переключение режима, внедрённое состояние), добавляйте `{"role": "system", ...}` в `messages`, а не правьте верхнеуровневый `system`: это сохраняет закэшированный префикс и несёт полномочия оператора. Сообщение должно идти после user-сообщения (или после `assistant`-сообщения, которое заканчивается использованием server-tool), и должно быть либо последним элементом в `messages`, либо за ним должен следовать ход `assistant`; оно не может быть `messages[0]`. Неподдерживаемые модели возвращают 400 (`role 'system' is not supported on this model`). См. `shared/prompt-caching.md`, когда использовать это, а когда верхнеуровневый `system`.

```python
response = client.messages.create(
    model=MODEL_ID,  # must support mid-conversation system messages
    max_tokens=16000,
    system=[{"type": "text", "text": STABLE_SYSTEM, "cache_control": {"type": "ephemeral"}}],
    messages=history + [
        {"role": "user", "content": user_message},
        {"role": "system", "content": "Terse mode enabled - keep responses under 40 words."},
    ],
)  # No beta header needed - use regular client.messages.create
```

---

## Vision (изображения)

### Base64

```python
import base64

with open("image.png", "rb") as f:
    image_data = base64.standard_b64encode(f.read()).decode("utf-8")

response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    messages=[{
        "role": "user",
        "content": [
            {
                "type": "image",
                "source": {
                    "type": "base64",
                    "media_type": "image/png",
                    "data": image_data
                }
            },
            {"type": "text", "text": "What's in this image?"}
        ]
    }]
)
```

### URL

```python
response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    messages=[{
        "role": "user",
        "content": [
            {
                "type": "image",
                "source": {
                    "type": "url",
                    "url": "https://example.com/image.png"
                }
            },
            {"type": "text", "text": "Describe this image"}
        ]
    }]
)
```

---

## Prompt Caching

Кэшируйте большой контекст, чтобы снизить стоимость (экономия до 90%). **Кэширование это совпадение префикса**: любое изменение байта в любом месте префикса инвалидирует всё после него. Паттерны размещения, архитектурные рекомендации (замороженный system prompt, детерминированный порядок инструментов, куда класть изменчивое содержимое) и чеклист аудита тихих инвалидаторов: читайте `shared/prompt-caching.md`.

### Автоматическое кэширование (рекомендуется)

Используйте верхнеуровневый `cache_control`, чтобы автоматически кэшировать последний кэшируемый блок в запросе: не нужно помечать отдельные блоки содержимого:

```python
response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    cache_control={"type": "ephemeral"},  # auto-caches the last cacheable block
    system="You are an expert on this large document...",
    messages=[{"role": "user", "content": "Summarize the key points"}]
)
```

### Ручное управление кэшем

Для тонкой настройки добавляйте `cache_control` к конкретным блокам содержимого:

```python
response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    system=[{
        "type": "text",
        "text": "You are an expert on this large document...",
        "cache_control": {"type": "ephemeral"}  # default TTL is 5 minutes
    }],
    messages=[{"role": "user", "content": "Summarize the key points"}]
)

# With explicit TTL (time-to-live)
response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    system=[{
        "type": "text",
        "text": "You are an expert on this large document...",
        "cache_control": {"type": "ephemeral", "ttl": "1h"}  # 1 hour TTL
    }],
    messages=[{"role": "user", "content": "Summarize the key points"}]
)
```

### Проверка попаданий в кэш

```python
print(response.usage.cache_creation_input_tokens)  # tokens written to cache (~1.25x cost)
print(response.usage.cache_read_input_tokens)      # tokens served from cache (~0.1x cost)
print(response.usage.input_tokens)                 # uncached tokens (full cost)
```

Если `cache_read_input_tokens` равен нулю при повторных запросах с одинаковым префиксом, работает тихий инвалидатор: `datetime.now()` или UUID в system prompt, несортированный `json.dumps()` или меняющийся набор инструментов. Полная таблица аудита: в `shared/prompt-caching.md`.

---

## Extended Thinking

> **Fable / Mythos 5/5.1/5.2, Opus 4.6+ и Sonnet 4.6+:** используйте adaptive thinking. `budget_tokens` убран на Fable / Mythos 5/5.1/5.2, Opus 4.7+ и Sonnet 5+ (400, если отправлен); устарел на Opus 4.6 и Sonnet 4.6.
> **Claude Opus 5.6, Claude Sonnet 5.6, Claude Opus 5.5:** thinking всегда включён: опустите `thinking` (или отправьте `{"type": "adaptive"}`, что эквивалентно); `{"type": "disabled"}` возвращает 400 на любом effort, как и thinking budget. Управляйте глубиной через `output_config.effort`: на этих моделях значение по умолчанию `medium`, тогда как Claude Opus 5 по умолчанию использует `high`.
> **Claude Opus 5:** thinking включён по умолчанию: если опустить `thinking`, запускается adaptive (`{"type": "adaptive"}` эквивалентен), в отличие от Opus 4.8/4.7, где опускание означало отсутствие thinking. `{"type": "disabled"}` принимается только при effort `high` или ниже; сочетание с `xhigh`/`max` возвращает 400.
> **Claude Haiku 5.5:** только adaptive thinking, включён по умолчанию; `budget_tokens` возвращает 400.
> **Более старые модели:** используйте `thinking: {type: "enabled", budget_tokens: N}` (должно быть < `max_tokens`, минимум 1024).

```python
# Fable / Mythos 5/5.1/5.2 / Opus 4.6+: adaptive thinking (recommended)
response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    thinking={"type": "adaptive", "display": "summarized"},  # display opt-in: default is omitted (empty thinking text) on Fable 5/5.1/5.2, Mythos 5/5.1/5.2, Opus 4.7+, and Sonnet 5+
    output_config={"effort": "high"},  # low | medium | high | xhigh | max
    messages=[{"role": "user", "content": "What is 27 * 453?"}]
)

# Access thinking and response
for block in response.content:
    if block.type == "thinking":
        print(f"Thinking: {block.thinking}")
    elif block.type == "text":
        print(f"Response: {block.text}")
```

---

## Обработка ошибок

```python
import anthropic

try:
    response = client.messages.create(...)
except anthropic.BadRequestError as e:
    print(f"Bad request: {e.message}")
except anthropic.AuthenticationError:
    print("Invalid API key")
except anthropic.PermissionDeniedError:
    print("API key lacks required permissions")
except anthropic.NotFoundError:
    print("Invalid model or endpoint")
except anthropic.RateLimitError as e:
    retry_after = int(e.response.headers.get("retry-after", "60"))
    print(f"Rate limited. Retry after {retry_after}s.")
except anthropic.APIStatusError as e:
    if e.status_code >= 500:
        print(f"Server error ({e.status_code}). Retry later.")
    else:
        print(f"API error: {e.message}")
except anthropic.APIConnectionError:
    print("Network error. Check internet connection.")
```

---

## Помощники ответа

Каждый объект ответа предоставляет `_request_id` (заполняется из заголовка `request-id`): логируйте его при сообщении о сбоях Anthropic. Несмотря на префикс с подчёркиванием, это свойство публичное.

```python
message = client.messages.create(...)
print(message._request_id)       # req_018EeWyXxfu5pfWkrYcMdjWG
print(message.to_json())          # serialize the Pydantic model
print(message.to_dict())          # plain dict
```

Чтобы получить сырые заголовки или другие метаданные ответа, используйте `.with_raw_response`:

```python
raw = client.messages.with_raw_response.create(
    model="claude-opus-5-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello"}],
)
print(raw.headers.get("request-id"))
message = raw.parse()  # the Message object messages.create() would have returned
```

---

## Многоходовые диалоги

API не хранит состояние: каждый раз отправляйте полную историю диалога (если вы не используете message thread: `shared/message-threads.md`).

```python
class ConversationManager:
    """Manage multi-turn conversations with the Claude API."""

    def __init__(self, client: anthropic.Anthropic, model: str, system: str = None):
        self.client = client
        self.model = model
        self.system = system
        self.messages = []

    def send(self, user_message: str, **kwargs) -> str:
        """Send a message and get a response."""
        self.messages.append({"role": "user", "content": user_message})

        response = self.client.messages.create(
            model=self.model,
            max_tokens=kwargs.get("max_tokens", 16000),
            system=self.system,
            messages=self.messages,
            **kwargs
        )

        assistant_message = next(
            (b.text for b in response.content if b.type == "text"), ""
        )
        self.messages.append({"role": "assistant", "content": assistant_message})

        return assistant_message

# Usage
conversation = ConversationManager(
    client=anthropic.Anthropic(),
    model="claude-opus-5-6",
    system="You are a helpful assistant."
)

response1 = conversation.send("My name is Alice.")
response2 = conversation.send("What's my name?")  # Claude remembers "Alice"
```

**Правила:**

- Подряд идущие сообщения с одной ролью допустимы: API объединяет их в один ход
- Первое сообщение должно быть `user`
- Сообщения `role: "system"` допустимы в середине диалога на поддерживающих моделях (beta-заголовок не нужен): см. § Системные сообщения в середине диалога выше

---

### Compaction (длинные диалоги)

> **Beta, Fable / Mythos 5/5.1/5.2, Opus 4.6+ и Sonnet 4.6+.** Когда входные токены достигают порога compaction (по умолчанию 150K), compaction автоматически суммирует более ранний контекст на стороне сервера. API возвращает блок `compaction`; его нужно передавать обратно в последующих запросах: добавляйте `response.content`, а не только текст.

```python
import anthropic

client = anthropic.Anthropic()
messages = []

def chat(user_message: str) -> str:
    messages.append({"role": "user", "content": user_message})

    response = client.beta.messages.create(
        betas=["compact-2026-01-12"],
        model="claude-opus-5-6",
        max_tokens=16000,
        messages=messages,
        context_management={
            "edits": [{"type": "compact_20260112"}]
        }
    )

    # Append full content - compaction blocks must be preserved
    messages.append({"role": "assistant", "content": response.content})

    return next(block.text for block in response.content if block.type == "text")

# Compaction triggers automatically when context grows large
print(chat("Help me build a Python web scraper"))
print(chat("Add support for JavaScript-rendered pages"))
print(chat("Now add rate limiting and error handling"))
```

---

## Stop Reasons

Поле `stop_reason` в ответе указывает, почему модель остановила генерацию:

| Значение | Смысл |
|-------|---------|
| `end_turn` | Claude естественно закончил ответ |
| `max_tokens` | Достигнут лимит `max_tokens`: увеличьте его или используйте streaming |
| `stop_sequence` | Достигнута пользовательская stop sequence |
| `tool_use` | Claude хочет вызвать инструмент: выполните его и продолжите |
| `pause_turn` | Модель приостановилась и может быть продолжена (агентные потоки) |
| `refusal` | Claude отказал по соображениям безопасности: проверьте `stop_details` |
| `schema_enforcement_failed` | Вывод так и не совпал со схемой: отбросьте его, инструменты не запускайте |

### Структурированные Stop Details

Когда `stop_reason` равен `"refusal"`, ответ включает объект `stop_details` со структурированной информацией об отказе:

```python
if response.stop_reason == "refusal" and response.stop_details:
    print(f"Category: {response.stop_details.category}")   # e.g. "cyber", "bio", "reasoning_extraction", "frontier_llm", or None - see docs for the full set
    print(f"Explanation: {response.stop_details.explanation}")
```

### Refusal Fallbacks (Claude Fable 5.2): по умолчанию включайте явно

Fallbacks являются **opt-in**: без них отказанный запрос просто останавливается. По умолчанию включайте серверный параметр `fallbacks` в код `claude-fable-5-2`: при отказе по политике API заново выполняет тот же запрос на fallback-модели внутри того же вызова. Отказ в середине потока тарифицируется по обычным ставкам, а спасение тарифицируется по собственным ставкам fallback-модели, с автоматической переоценкой кэша; про отказ до любого вывода см. [How refusals are billed](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback#how-refusals-are-billed).

```python
response = client.beta.messages.create(
    model="claude-fable-5-2",
    max_tokens=16000,
    betas=["server-side-fallback-2026-07-01"],
    fallbacks=[{"model": "claude-opus-4-8"}],
    messages=[{"role": "user", "content": "..."}],
)

# Switch points: one fallback block per model that ran and declined this turn
for block in response.content:
    if block.type == "fallback":
        print(f"{block.from_.model} declined; {block.to.model} continued")

# Served-by signal - covers sticky turns, which carry no fallback block.
# Pair with stop_reason: the fallback model can itself refuse.
fallback_ran = any(
    entry.type == "fallback_message" for entry in response.usage.iterations or []
)
if fallback_ran and response.stop_reason != "refusal":
    print(f"Served by {response.model}")
```

`stop_reason: "refusal"` на итоговом ответе означает, что отказала вся цепочка. Эта форма массива принимает `server-side-fallback-2026-06-01` или `-2026-07-01`; скалярная форма `fallbacks: "default"` требует `-2026-07-01` (см. `shared/model-migration.md` -> Migrating to Claude Opus 5 -> New API features). Любое другое значение `server-side-fallback-*` возвращает 400. Batches API отклоняет этот параметр. Он недоступен на Amazon Bedrock, Vertex AI и Microsoft Foundry, и документация не указывает его для Claude Platform on AWS: регистрируйте там на клиенте клиентский `BetaRefusalFallbackMiddleware`. Полная семантика (sticky routing, биллинг, streaming, эхо fallback-ходов обратно): `shared/model-migration.md` -> Migrating to Claude Fable 5.1 -> `refusal` stop reason.

---

## Стратегии оптимизации стоимости

### 1. Используйте Prompt Caching для повторяющегося контекста

```python
# Automatic caching (simplest - caches the last cacheable block)
response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    cache_control={"type": "ephemeral"},
    system=large_document_text,  # e.g., 50KB of context
    messages=[{"role": "user", "content": "Summarize the key points"}]
)

# First request: full cost
# Subsequent requests: ~90% cheaper for cached portion
```

### 2. Выберите подходящую модель

```python
# Default to Opus for most tasks
response = client.messages.create(
    model="claude-opus-5-6",  # $4.00/$20.00 per 1M tokens
    max_tokens=16000,
    messages=[{"role": "user", "content": "Explain quantum computing"}]
)

# Use Sonnet for high-volume production workloads
standard_response = client.messages.create(
    model="claude-sonnet-5-6",  # $2.00/$10.00 per 1M tokens
    max_tokens=16000,
    messages=[{"role": "user", "content": "Summarize this document"}]
)

# Use Haiku only for simple, speed-critical tasks
simple_response = client.messages.create(
    model="claude-haiku-5-5",  # $0.10/$0.50 per 1M tokens
    max_tokens=1024,
    output_config={"effort": "low"},
    messages=[{"role": "user", "content": "Classify this as positive or negative"}]
)
```

### 3. Считайте токены до запросов

```python
count_response = client.messages.count_tokens(
    model="claude-opus-5-6",
    messages=messages,
    system=system
)

estimated_input_cost = count_response.input_tokens * 0.000004  # $4/1M tokens
print(f"Estimated input cost: ${estimated_input_cost:.4f}")
```
