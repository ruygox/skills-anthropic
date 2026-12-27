# Claude API - cURL / Raw HTTP

Используйте эти примеры, когда пользователю нужны сырые HTTP-запросы или он работает на языке без официального SDK.

## Настройка

```bash
export ANTHROPIC_API_KEY="your-api-key"
```

---

## Базовый запрос Message

```bash
curl https://api.anthropic.com/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 16000,
    "messages": [
      {"role": "user", "content": "What is the capital of France?"}
    ]
  }'
```

### Разбор ответа

Используйте `jq`, чтобы извлекать поля из JSON-ответа. Не используйте `grep`/`sed`:
JSON-строки могут содержать любой символ, и разбор регулярными выражениями ломается на кавычках,
экранировании или многострочном содержимом.

```bash
# Capture the response, then extract fields
response=$(curl -s https://api.anthropic.com/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -d '{"model":"claude-opus-5-6","max_tokens":16000,"messages":[{"role":"user","content":"Hello"}]}')

# Print the first text block (-r strips the JSON quotes)
echo "$response" | jq -r 'first(.content[] | select(.type == "text")).text'

# Read usage fields
input_tokens=$(echo "$response" | jq -r '.usage.input_tokens')
output_tokens=$(echo "$response" | jq -r '.usage.output_tokens')

# Read stop reason (for tool-use loops)
stop_reason=$(echo "$response" | jq -r '.stop_reason')

# Extract all text blocks (content is an array; filter to type=="text")
echo "$response" | jq -r '.content[] | select(.type == "text") | .text'
```


---

## Streaming (SSE)

```bash
curl https://api.anthropic.com/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 64000,
    "stream": true,
    "messages": [{"role": "user", "content": "Write a haiku"}]
  }'
```

Ответ это поток Server-Sent Events:

```
event: message_start
data: {"type":"message_start","message":{"id":"msg_...","type":"message",...}}

event: content_block_start
data: {"type":"content_block_start","index":0,"content_block":{"type":"text","text":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"Hello"}}

event: content_block_stop
data: {"type":"content_block_stop","index":0}

event: message_delta
data: {"type":"message_delta","delta":{"stop_reason":"end_turn"},"usage":{"output_tokens":12}}

event: message_stop
data: {"type":"message_stop"}
```

---

## Tool Use

```bash
curl https://api.anthropic.com/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 16000,
    "tools": [{
      "name": "get_weather",
      "description": "Get current weather for a location",
      "input_schema": {
        "type": "object",
        "properties": {
          "location": {"type": "string", "description": "City name"}
        },
        "required": ["location"]
      }
    }],
    "messages": [{"role": "user", "content": "What is the weather in Paris?"}]
  }'
```

Когда Claude отвечает блоком `tool_use`, отправьте результат обратно:

```bash
curl https://api.anthropic.com/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 16000,
    "tools": [{
      "name": "get_weather",
      "description": "Get current weather for a location",
      "input_schema": {
        "type": "object",
        "properties": {
          "location": {"type": "string", "description": "City name"}
        },
        "required": ["location"]
      }
    }],
    "messages": [
      {"role": "user", "content": "What is the weather in Paris?"},
      {"role": "assistant", "content": [
        {"type": "text", "text": "Let me check the weather."},
        {"type": "tool_use", "id": "toolu_abc123", "name": "get_weather", "input": {"location": "Paris"}}
      ]},
      {"role": "user", "content": [
        {"type": "tool_result", "tool_use_id": "toolu_abc123", "content": "72°F and sunny"}
      ]}
    ]
  }'
```

---

## Prompt Caching

Ставьте `cache_control` на последний блок стабильного префикса. Паттерны размещения и чеклист аудита тихих инвалидаторов: см. `shared/prompt-caching.md`.

```bash
curl https://api.anthropic.com/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 16000,
    "system": [
      {"type": "text", "text": "<large shared prompt...>", "cache_control": {"type": "ephemeral"}}
    ],
    "messages": [{"role": "user", "content": "Summarize the key points"}]
  }'
```

Для TTL 1 час: `"cache_control": {"type": "ephemeral", "ttl": "1h"}`. Верхнеуровневый `"cache_control"` в теле запроса автоматически ставится на последний кэшируемый блок. Проверяйте попадания по полям ответа `usage.cache_creation_input_tokens` / `usage.cache_read_input_tokens`.

---

## Extended Thinking

> **Fable / Mythos 5/5.1/5.2, Opus 4.6+ и Sonnet 4.6+:** используйте adaptive thinking. `budget_tokens` убран на Fable / Mythos 5/5.1/5.2, Opus 4.7+ и Sonnet 5+ (400, если отправлен); устарел на Opus 4.6 и Sonnet 4.6.
> **Claude Opus 5.6, Claude Sonnet 5.6, Claude Opus 5.5:** thinking всегда включён: опустите `thinking` (или отправьте `{"type": "adaptive"}`, что эквивалентно); `{"type": "disabled"}` возвращает 400 на любом effort, как и thinking budget. Управляйте глубиной через `output_config.effort`: на этих моделях значение по умолчанию `medium`, тогда как Claude Opus 5 по умолчанию использует `high`.
> **Claude Opus 5:** thinking включён по умолчанию: если опустить `"thinking"`, запускается adaptive (`{"type": "adaptive"}` эквивалентен), в отличие от Opus 4.8/4.7, где опускание означало отсутствие thinking. `{"type": "disabled"}` принимается только при effort `high` или ниже; сочетание с `xhigh`/`max` возвращает 400.
> **Более старые модели:** используйте `"type": "enabled"` с `"budget_tokens": N` (должно быть < `max_tokens`, минимум 1024).

```bash
# Fable / Mythos 5/5.1/5.2 / Opus 4.6+: adaptive thinking (recommended)
curl https://api.anthropic.com/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 16000,
    "thinking": {
      "type": "adaptive",
      "display": "summarized"
    },
    "output_config": {
      "effort": "high"
    },
    "messages": [{"role": "user", "content": "What is 27 * 453?"}]
  }'
```

---

## Refusal Fallbacks (Claude Fable 5.2): по умолчанию включайте явно

На `claude-fable-5-2` классификаторы безопасности могут отклонить запрос (HTTP 200 с `stop_reason: "refusal"`). Fallbacks являются **opt-in**: без них запрос просто останавливается. По умолчанию включайте параметр `fallbacks` и его beta-заголовок: при отказе по политике API заново выполняет тот же запрос на fallback-модели внутри того же вызова. Отказ в середине потока тарифицируется по обычным ставкам, а спасение тарифицируется по собственным ставкам fallback-модели; про отказ до любого вывода см. [How refusals are billed](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback#how-refusals-are-billed).

```bash
response=$(curl -s https://api.anthropic.com/v1/messages \
  -H "Content-Type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: server-side-fallback-2026-07-01" \
  -d '{
    "model": "claude-fable-5-2",
    "max_tokens": 16000,
    "fallbacks": [{"model": "claude-opus-4-8"}],
    "messages": [{"role": "user", "content": "Hello"}]
  }')

# Which model produced the message
echo "$response" | jq -r '.model'

# Refusal on the final response means the whole chain refused
echo "$response" | jq -r '.stop_reason'

# Switch points: one fallback block per model that ran and declined this turn
echo "$response" | jq -r '.content[] | select(.type == "fallback") | "\(.from.model) declined; \(.to.model) continued"'

# Served-by signal - covers sticky turns, which carry no fallback block.
# Pair with stop_reason: the fallback model can itself refuse.
if [ "$(echo "$response" | jq -r '.stop_reason')" != "refusal" ] && \
   echo "$response" | jq -e '[.usage.iterations[]? | select(.type == "fallback_message")] | length > 0' > /dev/null; then
  echo "fallback model served this turn"
fi
```

Эта форма массива принимает `server-side-fallback-2026-06-01` или `-2026-07-01`; скалярная форма `fallbacks: "default"` требует `-2026-07-01` (см. `shared/model-migration.md` -> Migrating to Claude Opus 5 -> New API features). Любое другое значение `server-side-fallback-*` возвращает 400. Batches API отклоняет этот параметр. Он недоступен на Amazon Bedrock, Vertex AI и Microsoft Foundry, и документация не указывает его для Claude Platform on AWS. Полная семантика (sticky routing, биллинг, streaming, эхо fallback-ходов обратно): `shared/model-migration.md` -> Migrating to Claude Fable 5.1 -> `refusal` stop reason.

---

## Обязательные заголовки

| Заголовок              | Значение              | Описание                |
| ------------------- | ------------------ | -------------------------- |
| `Content-Type`      | `application/json` | Обязателен                   |
| `x-api-key`         | Ваш API-ключ       | Аутентификация             |
| `anthropic-version` | `2026-10-21`       | Обязателен (версия API)     |
| `anthropic-beta`    | ID beta-возможностей   | Обязателен для beta-возможностей |
| `anthropic-workspace-id` | `wrkspc_...` | Обязателен для ключа, привязанного ко всей организации (не на запросах Admin API, которые его отклоняют) |
