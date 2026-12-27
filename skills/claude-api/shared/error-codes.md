# Справочник HTTP-кодов ошибок

Этот файл документирует HTTP-коды ошибок, которые возвращает Claude API, их частые причины и как их обрабатывать. Для примеров обработки ошибок, специфичных для языка, см. папки `python/` или `typescript/`.

## Сводка кодов ошибок

| Код | Тип ошибки | Повторяемая | Частая причина |
| ---- | ----------------------- | --------- | ------------------------------------ |
| 400 | `invalid_request_error` | No | Неверный формат запроса или параметры |
| 401 | `authentication_error` | No | Неверный или отсутствующий API key |
| 402 | `billing_error` | No | Проблема биллинга или оплаты |
| 403 | `permission_error` | No | Не разрешено для этих учётных данных |
| 404 | `not_found_error` | No | Неизвестный endpoint, или модель не найдена или недоступна вашей org |
| 413 | `request_too_large` | No | Запрос превышает лимиты размера |
| 429 | `rate_limit_error` | Yes, кроме 429 потолка расхода | Слишком много запросов, или месячный потолок расхода |
| 500 | `api_error` | Yes | Проблема сервиса Anthropic |
| 529 | `overloaded_error` | Yes | API временно перегружен |

## Подробная информация об ошибках

### 400 Bad Request

**Причины:**

- Некорректный JSON в теле запроса
- Отсутствуют обязательные параметры (`model`, `max_tokens`, `messages`)
- Неверные типы параметров (например строка, где ожидается целое)
- Пустой массив messages
- Значение `anthropic-beta`, которое не существует или не включено для вашей организации. Оба случая возвращают одно и то же сообщение: ``Unexpected value(s) `<value>` for the `anthropic-beta` header.``

**Пример ошибки:**

```json
{
  "type": "error",
  "error": {
    "type": "invalid_request_error",
    "message": "max_tokens: Field required"
  },
  "request_id": "req_011CSHoEeqs5C35K2UUqR7Fy"
}
```

**Исправление:** валидируйте структуру запроса до отправки. Проверьте, что:

- `model` это валидный ID модели
- `max_tokens` положительное целое
- массив `messages` непустой

---

### 401 Unauthorized

**Причины:**

- Отсутствует заголовок `x-api-key` или `Authorization`. Без учётных данных Python и TypeScript SDK падают до отправки, поэтому нет 401, который можно поймать
- Неверный формат API key
- Отозванный или удалённый API key
- Прокси или шлюз, который читает только `X-Api-Key`: релизы SDK и `ant`, которые по умолчанию отправляют версию API `2026-10-21`, отправляют ключ как `Authorization: Bearer` (клиенты Microsoft Foundry нет). Измените шлюз, чтобы читал `Authorization`, или если нельзя, см. `shared/api-version-migration.md`, изменение 5
- OAuth bearer token, отправленный через `x-api-key` вместо `Authorization: Bearer`
- Заданы и `ANTHROPIC_API_KEY`, и `ANTHROPIC_AUTH_TOKEN`: API key побеждает token (некоторые более старые major SDK отправляют оба заголовка), поэтому устаревший ключ не проходит, даже когда token валиден; снимите тот, который не собираетесь использовать

**Исправление:** задайте `ANTHROPIC_API_KEY` или выполните `ant auth login` и оставьте конструктор клиента пустым. Для сырого HTTP с OAuth token используйте `Authorization: Bearer <token>` (не `x-api-key:`); если всё ещё отвечает 401, см. `shared/anthropic-cli.md`.

---

### 403 Forbidden

**Причины:**

- Организация или workspace учётных данных не имеют права выполнять эту операцию.
- Запрос был заблокирован требованием доступа, например ограничением региона или проверкой личности, для модели, которую ваша организация иначе может использовать. Сообщение говорит, что делать.
- Редко сервер модели отказывает запросу, который прошёл проверку доступа API. Сообщение: `Access to this model requires an access grant your request does not have.`

Модель, которую ваша организация не может использовать, обычно это 404, не 403 (см. ниже). Beta-заголовок, для которого ваша организация не включена, это 400.

**Исправление:** проверьте доступ организации и настройки workspace в Console.

---

### 404 Not Found

**Причины:**

- Опечатка в ID модели (например `claude-sonnet-4.6` вместо `claude-sonnet-4-6`)
- Использование снятого ID модели (см. `shared/models.md`)
- ID модели, который существует, но недоступен вашей организации
- Неверный endpoint API

Модель, которой не существует, и модель, которую ваша организация не может использовать, возвращают один и тот же ответ: `not_found_error` с сообщением, начинающимся с `model: <id>`. API не раскрывает, существует ли модель, вызывающим, которые не могут её использовать.

**Исправление:** используйте точные ID моделей из документации по моделям. Можно использовать алиасы (например `claude-opus-5-6`). Чтобы увидеть, какие модели может использовать ваша организация, вызовите `GET /v1/models`.

---

### 413 Request Too Large

**Причины:**

- Тело запроса превышает максимальный размер
- Данные изображения слишком большие

**Исправление:** уменьшите размер ввода: обрежьте историю разговора, сожмите/измените размер изображений или разбейте большие документы на куски.

Ввод сверх окна контекста модели это другая ошибка: 400 `invalid_request_error` (`prompt is too long`).

---

### 400 Validation Errors

Некоторые ошибки 400 специально связаны с валидацией параметров:

- `max_tokens` превышает лимит модели
- На версии API `2023-06-01`: неверное значение `temperature` (должно быть 0.0-1.0)
- На версии API `2026-10-21`: любой `temperature`, `top_p` или `top_k` (любая модель), блок `document` непосредственно в сообщении `assistant`, или блок `text` с непустыми `citations` в сообщении `user`: см. `shared/api-version-migration.md`
- `budget_tokens` >= `max_tokens` в extended thinking
- Неверная схема определения инструмента

**400, специфичные для моделей Claude Opus 5.6 / Claude Sonnet 5.6 / Claude Opus 5.5 / Claude Opus 5 / Fable 5/5.1/5.2 / Opus 4.8 / 4.7:**

- `temperature`, `top_p`, `top_k` убраны: отправка любого из них возвращает 400 (Claude Sonnet 5.6 может принять значение по умолчанию до версии API `2026-10-21`). Удалите параметр; см. `shared/model-migration.md` -> Per-SDK Syntax Reference.
- `thinking: {type: "enabled", budget_tokens: N}` убран: отправка возвращает 400. Используйте вместо этого `thinking: {type: "adaptive"}`.
- **Claude Opus 5:** `thinking: {type: "disabled"}` возвращает 400, когда `effort` это `xhigh` или `max`: он принимается при `high` или ниже. Thinking включено по умолчанию, поэтому опущение параметра запускает adaptive, а не отключает его.
- **Fable 5/5.1/5.2, Mythos 5/5.1/5.2:** явный `thinking: {type: "disabled"}` возвращает 400 при любом effort (он принимается на Opus 4.8/4.7). Вместо этого полностью опустите параметр `thinking`.
- **Fable 5/5.1/5.2, Mythos 5/5.1/5.2:** если организация или workspace настроены на zero data retention (ZDR) или любое хранение ниже требуемых 30 дней, то **все** запросы к этим моделям возвращают `400 invalid_request_error` («In order to access this model, your organization or workspace must have data retention enabled.»), даже с совершенно валидным payload; ZDR только если явно разрешено Anthropic. Проверьте конфигурацию хранения, прежде чем отлаживать тело запроса.
- **Claude Opus 5.6:** тот же 400, если Anthropic не авторизовал организацию использовать эту модель с ZDR. На облачной платформе 30-дневное хранение может потребовать включения. У Claude Opus 5.5 и Claude Sonnet 5.6 такого требования нет.
- **Claude Opus 5.6 / Claude Sonnet 5.6:** применяются 400 про `thinking` и `computer_20251124` из следующего пункта (также на Amazon Bedrock), и `thinking: {type: "between_tools"}` тоже 400. Так же и `speed: "fast"` (если страница Fast Mode не перечисляет его для платформы), и так же схема structured-output или strict-tool с ключевым словом, которое не часть JSON Schema, например `nullable`. Вывод, который никогда не соответствует схеме, это 200 с `stop_reason: "schema_enforcement_failed"`, но 400 на Amazon Bedrock (`shared/tool-use-concepts.md` -> When output doesn't match the schema).
- **Claude Opus 5.5:** `thinking: {type: "disabled"}` или `{type: "enabled", budget_tokens: N}` возвращает 400 `"thinking.type.disabled" is not supported for this model. ...` (`"thinking.type.enabled"` для формы с budget) на каждом уровне effort: опустите `thinking` и понизьте `output_config.effort` вместо этого. На Claude API запись `tools` типа `computer_20251124` возвращает 400 `'claude-opus-5-5' does not support tool types: computer_20251124.` и затем `Did you mean one of` и принятые типы: объявите вместо этого `{type: "computer_toolset_20260801"}` (без beta-заголовка, без `name` / размера отображения). См. `shared/model-migration.md` -> Migrating to Claude Opus 5.5.
- **Claude Haiku 5.5:** `thinking: {type: "enabled", budget_tokens: N}`, не-default `temperature` / `top_p` (и любой `top_k`; на версии API `2026-10-21` любое значение любого из трёх), и assistant prefill каждый возвращают 400 (Claude Haiku 4.5 принимает `budget_tokens` и prefill на каждой версии API, а параметры sampling только на `2023-06-01`); список `fallbacks` возвращает 400 (нет server-side fallback); `thinking: {type: "disabled"}` возвращает 400, когда `effort` это `xhigh` или `max`: он принимается при `high` или ниже, и смена effort на сообщение при выключенном thinking возвращает 400; на Claude API и Google Cloud запись `tools` типа `computer_20250124` возвращает 400: отправьте `computer_toolset_20260801`. См. `shared/model-migration.md` -> Migrating to Claude Haiku 5.5.
- **Claude Fable 5.2 / Claude Mythos 5.2 / Claude Fable 5.1 / Claude Mythos 5.1 / Claude Opus 5.6 / Claude Opus 5.5 / Claude Sonnet 5.6 / Claude Sonnet 5.5:** `tool_choice: {type: "any"}` или `{type: "tool", name: ...}` возвращает 400 `tool_choice: type "tool" and "any" are not supported for this model.`: также на `count_tokens` и Batches. Используйте `{type: "auto"}` плюс инструкцию в промпте (`strict: true` для аргументов, валидных по схеме) или structured outputs.
- **Claude Sonnet 5.5:** `thinking: {type: "disabled"}` возвращает 400 `To turn thinking off on this model, send "thinking": {"type": "between_tools"} instead of {"type": "disabled"}. The model does not think before responding. The short updates it writes between tool calls come back as thinking blocks.`: отправьте `{type: "between_tools"}`, чтобы выключить thinking, или оставьте thinking включённым при более низком effort. У `between_tools` свои 400: при effort `xhigh` / `max` (`output_config.effort 'xhigh' is not supported when thinking is disabled on this model. Use effort 'high' or below, or enable thinking.`), с `display`, `budget_tokens` или `block_binding` рядом, при смене effort на сообщение (`messages.N: output_config.effort 'low' differs from the 'high' in effect before it; ...`), и на любой другой модели (`"thinking.type.between_tools" is not supported for this model.`). На Claude API и Google Cloud инструмент `computer_20251124` возвращает 400 `'claude-sonnet-5-5' does not support tool types: computer_20251124.`: объявите `{type: "computer_toolset_20260801"}` (Amazon Bedrock всё ещё принимает более ранний инструмент). Advisor tool `model` из Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5 или Sonnet 4.6 возвращает 400 с исполнителем Claude Sonnet 5.5. Проверка history-editing из следующего пункта также применяется к thinking-блокам Claude Sonnet 5.5 (при незаданном `prefix_mismatch_behavior` запрос, который её не проходит, может получить 400 или нет), и `block_binding` принимается только при thinking on. См. `shared/model-migration.md` -> Migrating to Claude Sonnet 5.5.
- **Claude Fable 5.2 / Claude Mythos 5.2 / Claude Fable 5.1 / Claude Mythos 5.1 / Claude Opus 5.6 / Claude Sonnet 5.6 / Claude Opus 5.5: проверка preserved thinking / history-editing (каждый аккаунт на Claude Fable 5.2, Claude Mythos 5.2, Claude Opus 5.6 и Claude Sonnet 5.6, и на Claude Mythos 5.1 на Claude API, Vertex и Foundry; на остальных всегда, когда `prefix_mismatch_behavior` равен `"error"`, и возможно, когда он не задан (на Bedrock и Vertex этот возможный 400 применяется к аккаунтам и проектам, которые впервые использовали Claude там 31 августа 2026 или позже; более ранние могут получить его или нет)):** ``messages.N.content.M: Invalid `signature` in `thinking` block. The block is bound to a different conversation. Remove the block, or set `thinking.block_binding.prefix_mismatch_behavior` to "drop_block".`` (плюс предложение, называющее beta-заголовок, когда он не был отправлен, и необязательно одно, называющее первое сообщение, которое изменилось) означает, что system prompt, список инструментов или более раннее сообщение изменились с тех пор, как этот thinking-блок был произведён. Возраст аккаунта этого не исключает, и исправление это та же работа на каждом аккаунте. Повтор того же тела никогда его не снимает; `count_tokens` может вернуть тот же 400. (В Message Batches API *незаданное* умолчание отбрасывает падающие блоки или, на некоторых моделях, может их пропустить, вместо провала элемента: элемент Batches падает как `errored` только с заданным `prefix_mismatch_behavior: "error"`.) Снимите названный блок и каждый thinking-блок после него (каждый thinking-блок, если история держит сообщения `role: "system"` или два сообщения одной роли подряд) и повторите один раз, или снова отправьте с `thinking.block_binding.prefix_mismatch_behavior: "drop_block"` под beta `thinking-binding-controls-2026-08-01` (beta доступна на Claude API, Claude Platform on AWS, Bedrock и Vertex; Foundry unconfirmed: `shared/platform-availability.md`; без заголовка это поле это 400, заканчивающееся `block_binding: Extra inputs are not permitted`); затем исправьте harness, чтобы он перестал редактировать историю (см. `shared/model-migration.md` -> Migrating to Claude Fable 5.1 from Claude Fable 5). Тот же ведущий clause *без* предложения «bound to a different conversation» это подделанная signature: всегда 400, независимо от настройки.

**Частая ошибка с extended thinking на более старых моделях (Opus 4.6 и ранее):**

```
# Wrong: budget_tokens must be < max_tokens
thinking: budget_tokens=10000, max_tokens=1000  -> Error!

# Correct
thinking: budget_tokens=10000, max_tokens=16000
```

---

### 429 Rate Limited

**Причины:**

- Превышены запросы в минуту (RPM)
- Превышены входные токены в минуту (ITPM) или выходные токены в минуту (OTPM)
- Достигнут месячный потолок расхода usage tier (нет заголовка `retry-after`, и повторы не проходят, пока доступ не возобновится; на Messages API `error.details.error_code` это `enforced_spend_limit_reached`)
- На Claude Opus 5.6 и Claude Sonnet 5.6 израсходована доля организации во времени компиляции JSON-схем вывода (код ошибки `schema_compilation_rate_limit_exceeded`; 529 на Amazon Bedrock и Vertex AI): повторите позже или отправляйте меньше разных схем. На этих двух платформах, и с HIPAA readiness или customer-managed encryption key, это вероятнее даже с одной схемой, поэтому отправляйте медленнее

**Заголовки для проверки:**

- `retry-after`: секунды ожидания перед повтором
- `anthropic-ratelimit-*-limit`: ваши лимиты
- `anthropic-ratelimit-*-remaining`: оставшаяся квота

**Исправление:** SDK Anthropic автоматически повторяют ошибки 429 и 5xx с exponential backoff (по умолчанию: `max_retries=2`).

---

### 500 Internal Server Error

**Причины:**

- Временная проблема сервиса Anthropic
- Баг в обработке API

**Исправление:** повторите с exponential backoff. Если сохраняется, проверьте [status.anthropic.com](https://status.anthropic.com).

---

### 529 Overloaded

**Причины:**

- Высокий спрос на API
- Достигнута ёмкость сервиса

**Исправление:** повторите с exponential backoff. Рассмотрите другую модель (Haiku часто менее загружен), разнесение запросов во времени или очередь запросов.

---

## Частые ошибки и исправления

| Ошибка | Код | Исправление |
| ------------------------------- | ---------------- | ------------------------------------------------------- |
| `temperature`/`top_p`/`top_k` на Claude Opus 5.6 / Claude Sonnet 5.6 / Claude Opus 5.5 / Claude Opus 5 / Fable 5/5.1/5.2 / Opus 4.8 / 4.7 | 400 | Уберите параметр (см. `shared/model-migration.md`) |
| `budget_tokens` на Claude Opus 5.6 / Claude Sonnet 5.6 / Claude Opus 5.5 / Claude Opus 5 / Fable 5/5.1/5.2 / Opus 4.8 / 4.7 | 400 | Используйте `thinking: {type: "adaptive"}` |
| `thinking: {type: "disabled"}` на Fable 5/5.1/5.2 | 400 | Полностью опустите параметр `thinking` (принимается на Opus 4.8/4.7) |
| Org на ZDR / хранение ниже 30 дней (Claude Opus 5.6, если не авторизовано, Fable 5/5.1/5.2, Mythos 5/5.1/5.2) | 400 на каждом запросе | Проблема не в payload. Используйте модель без этого требования, например `claude-opus-5-5`, если пользователь не выбирает включить хранение |
| `thinking: {type: "disabled"}` или `budget_tokens` на Claude Opus 5.6 / Claude Sonnet 5.6 / Claude Opus 5.5 | 400 `"thinking.type.disabled" is not supported for this model` | Опустите `thinking`; управляйте глубиной через `output_config.effort` (по умолчанию `medium`) |
| Инструмент `computer_20251124` на Claude Opus 5.6 / Claude Sonnet 5.6, или на Claude Opus 5.5 на Claude API | 400 `does not support tool types: computer_20251124` | `{type: "computer_toolset_20260801"}`: без beta-заголовка, без `name` / размера отображения; обновите цикл агента для вызовов member tools |
| Инструмент `computer_20251124` на Claude Fable 5.2 / Claude Mythos 5.2, везде кроме Amazon Bedrock | 400 `does not support tool types: computer_20251124` | `{type: "computer_toolset_20260801"}`: без beta-заголовка, без `name` / размера отображения; обновите цикл агента для вызовов member tools |
| `thinking: {type: "disabled"}` на Claude Sonnet 5.5 | 400 `To turn thinking off on this model, send "thinking": {"type": "between_tools"} ...` | `{type: "between_tools"}` при effort `high` или ниже (без другого поля `thinking`, без смены effort на сообщение), или thinking on при более низком effort |
| `budget_tokens`, не-default параметры sampling или assistant prefill на Claude Haiku 5.5 (код, перенесённый с Haiku 4.5) | 400 | `thinking: {type: "adaptive"}` + `output_config.effort`; уберите параметры sampling; заканчивайте `messages` ходом user и используйте structured outputs |
| `thinking: {type: "between_tools"}` на любой другой модели, или при `xhigh` / `max` | 400 | Отправляйте только Claude Sonnet 5.5 при effort `high` или ниже; иначе опустите `thinking` |
| `tool_choice` `any` / `tool` на Claude Fable 5.2 / Claude Mythos 5.2 / Claude Fable 5.1 / Claude Mythos 5.1 / Claude Opus 5.6 / Claude Opus 5.5 / Claude Sonnet 5.6 / Claude Sonnet 5.5 | 400 | `{type: "auto"}` + назовите инструмент в промпте (`strict: true` для аргументов, валидных по схеме) или structured outputs |
| Отредактированная история, replay с thinking-блоками (Claude Fable 5.2 / Claude Mythos 5.2 / Claude Opus 5.6 / Claude Sonnet 5.6 на каждом аккаунте; Claude Fable 5.1 / Claude Mythos 5.1 / Claude Opus 5.5 / Claude Sonnet 5.5 / Claude Haiku 5.5, preserved thinking) | 400 `Invalid signature in thinking block ... bound to a different conversation` | Перестаньте редактировать историю: держите транскрипт append-only, используя сообщения `role: "system"` / изменения инструментов посередине разговора, напоминания turn-scoped `clear_at`, которые никогда не удаляются, server-side context editing и compaction только сводкой вместо правок; восстановитесь один раз, сняв названный блок и каждый thinking-блок после него (каждый thinking-блок, если история держит сообщения `role: "system"` или два сообщения одной роли подряд; текст и вызовы инструментов остаются), или `prefix_mismatch_behavior: "drop_block"` (только thinking on: не с `between_tools` у Claude Sonnet 5.5) |
| `thinking.block_binding` без `thinking-binding-controls-2026-08-01` | 400 `block_binding: Extra inputs are not permitted` | Отправьте beta-заголовок, где предлагается controls beta (`shared/platform-availability.md`); в других местах уберите `block_binding` и используйте strip-and-retry |
| `budget_tokens` >= `max_tokens` (более старые модели) | 400 | Убедитесь, что `budget_tokens` < `max_tokens` |
| Опечатка в ID модели | 404 | Используйте валидный ID модели вроде `claude-opus-5-6` |
| Первое сообщение `assistant` | 400 | Первое сообщение должно быть `user` |
| API key в коде | 401 (утёкший ключ) | Используйте переменную окружения |
| Нужны свои повторы | 429/5xx | SDK повторяет автоматически; настройте через `max_retries` |

## Типизированные исключения в SDK

**Всегда используйте типизированные классы исключений SDK** вместо проверки сообщений об ошибках строковым совпадением. Каждый HTTP-статус отображается на конкретный класс исключения в каждом SDK. Для Rust см. `rust/claude-api/README.md` -> Error Handling.

### Имена классов исключений по языкам

| HTTP | Python (`anthropic.*`) / TypeScript (`Anthropic.*`) | Ruby (`Anthropic::Errors::*`) | Java (`com.anthropic.errors.*`) | C# | PHP (`Anthropic\Core\Exceptions\*`) |
|---|---|---|---|---|---|
| 400 | `BadRequestError` | `BadRequestError` | `BadRequestException` | `AnthropicBadRequestException` | `BadRequestException` |
| 401 | `AuthenticationError` | `AuthenticationError` | `UnauthorizedException` | `AnthropicUnauthorizedException` | `AuthenticationException` |
| 403 | `PermissionDeniedError` | `PermissionDeniedError` | `PermissionDeniedException` | `AnthropicForbiddenException` | `PermissionDeniedException` |
| 404 | `NotFoundError` | `NotFoundError` | `NotFoundException` | `AnthropicNotFoundException` | `NotFoundException` |
| 422 | `UnprocessableEntityError` | `UnprocessableEntityError` | `UnprocessableEntityException` | `AnthropicUnprocessableEntityException` | `UnprocessableEntityException` |
| 429 | `RateLimitError` | `RateLimitError` | `RateLimitException` | `AnthropicRateLimitException` | `RateLimitException` |
| >=500 | `InternalServerError` | `InternalServerError` | `InternalServerException` | `Anthropic5xxException` | `InternalServerException` |
| net | `APIConnectionError` | `APIConnectionError` | `AnthropicIoException` | `AnthropicIOException` | `APIConnectionException` |
| base | `APIError` (оба); `APIStatusError` (только Python) | `APIStatusError` / `APIError` | `AnthropicServiceException` | `AnthropicApiException` | `APIStatusException` / `APIException` |

Классы Ruby и PHP живут в отдельном пространстве имён errors: пишите `Anthropic::Errors::RateLimitError` и `Anthropic\Core\Exceptions\RateLimitException` (не голый `Anthropic::RateLimitError`). Все исключения 4xx в C# также наследуют от `Anthropic4xxException`.

### Ловите самое специфичное первым, в цепочке

Упорядочивайте clauses `catch`/`except`/`rescue` от самого специфичного подкласса к базовому классу, с отдельным clause для каждой категории, которую обрабатываете по-разному: повторяемые (429, >=500, сеть) vs неповторяемые (4xx). SDK определяет отдельный класс на статус именно по этой причине; один широкий catch-all теряет эту информацию.

```python
try:
    msg = client.messages.create(...)
except anthropic.NotFoundError as e:          # 404 - e.g. bad model ID
    ...
except anthropic.RateLimitError as e:         # 429 - back off and retry
    ...
except anthropic.APIStatusError as e:         # any other non-2xx HTTP response
    print(e.status_code, e.message)
except anthropic.APIConnectionError as e:     # network failure before a response
    ...
```

Та же форма цепочки применяется в каждом SDK, кроме Go и Rust: TypeScript `instanceof Anthropic.NotFoundError` -> `RateLimitError` -> `APIConnectionError` -> `APIError` (проверяйте `APIConnectionError` до `APIError`: в TypeScript SDK это подкласс `APIError`, в отличие от Python, где это sibling); Ruby `rescue Anthropic::Errors::NotFoundError` -> `...::RateLimitError` -> `...::APIStatusError`; Java `catch (NotFoundException) ... catch (RateLimitException) ... catch (AnthropicServiceException)`; C# `catch (AnthropicNotFoundException) ... catch (AnthropicRateLimitException) ... catch (AnthropicApiException)`; PHP `catch (NotFoundException) ... catch (RateLimitException) ... catch (APIStatusException)`.

### Go: `errors.As`, затем ветвление по статусу

Go SDK возвращает один `*anthropic.Error` для всех ответов не-2xx. Распакуйте его через `errors.As`, затем ветвитесь по `StatusCode`:

```go
_, err := client.Messages.New(ctx, params)
if err != nil {
    var apierr *anthropic.Error
    if errors.As(err, &apierr) {
        switch apierr.StatusCode {
        case 404:
            // bad model ID / resource
        case 429:
            // back off and retry
        default:
            // other API error - apierr.StatusCode, apierr.RequestID
        }
    } else {
        // transport-level error (*url.Error wrapping *net.OpError, etc.)
    }
}
```

### Поле ошибки `.type`

Все подклассы `APIStatusError` теперь дают свойство `.type` (Python: `.type`, TypeScript: `.type`, Java: `.errorType()`, Go: `.Type()`, Ruby: `.type`, PHP: `.type`), которое возвращает строку типа ошибки API (например `"invalid_request_error"`, `"authentication_error"`, `"rate_limit_error"`, `"overloaded_error"`). Используйте это, чтобы классифицировать ошибки по имени типа, а не по статусу. `"billing_error"` это 402, и `"permission_error"` это 403.

```python
except anthropic.APIStatusError as e:
    if e.type == "rate_limit_error":
        # handle rate limiting
    elif e.type == "overloaded_error":
        # handle overload
```
