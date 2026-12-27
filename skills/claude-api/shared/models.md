# Каталог моделей Claude

**Используйте только точные ID моделей, перечисленные в этом файле.** Никогда не угадывайте и не собирайте ID моделей: неверные ID вызовут ошибки API. Используйте алиасы везде, где они есть. Для самой свежей информации получите URL Models Overview в `shared/live-sources.md` или запросите Models API напрямую (см. Programmatic Model Discovery ниже).

## Программное обнаружение моделей

Для **живых** данных о возможностях (окно контекста, max output tokens, поддержка возможностей: thinking, vision, effort, structured outputs и т.д.) запрашивайте Models API, а не полагайтесь на кэшированные таблицы ниже. Используйте это, когда пользователь спрашивает «what's the context window for X», «does model X support vision/thinking/effort», «which models support feature Y» или хочет выбрать модель по возможности во время выполнения.

```python
m = client.models.retrieve("claude-opus-4-8")
m.id                 # "claude-opus-4-8"
m.display_name       # "Claude Opus 4.8"
m.max_input_tokens   # context window (int)
m.max_tokens         # max output tokens (int)

# capabilities is a typed object, or None - check .supported at the leaf
if caps := m.capabilities:
    caps.image_input.supported                 # vision
    caps.thinking.types.adaptive.supported     # adaptive thinking
    caps.effort.max.supported                  # effort: max (also low/medium/high)
    caps.structured_outputs.supported
    caps.context_management.supported

# filter across all models - iterate the page object directly (auto-paginates); do NOT use .data
[m for m in client.models.list()
 if m.capabilities and m.capabilities.thinking.types.adaptive.supported
 and (m.max_input_tokens or 0) >= 200_000]
```

Каждое поле это типизированный атрибут, включая `capabilities`: доступ по скобкам бросает `TypeError`. Некоторые записи, например `context_management.compact_20260112`, могут быть `None`. TypeScript SDK: те же имена методов, тоже автопагинация при итерации.

### Сырой HTTP

```bash
curl https://api.anthropic.com/v1/models/claude-opus-4-8 \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21"
```

```json
{
  "id": "claude-opus-4-8",
  "display_name": "Claude Opus 4.8",
  "max_input_tokens": 1000000,
  "max_tokens": 128000,
  "capabilities": {
    "image_input": {"supported": true},
    "structured_outputs": {"supported": true},
    "thinking": {"supported": true, "types": {"enabled": {"supported": false}, "adaptive": {"supported": true}}},
    "effort": {"supported": true, "low": {"supported": true}, ..., "max": {"supported": true}},
    ...
  }
}
```

## Текущие модели (рекомендуемые)

| Дружественное имя | Алиас (используйте это) | Полный ID | Контекст | Max Output | Статус |
|-------------------|---------------------|-------------------------------|----------------|------------|--------|
| Claude Fable 5.2    | `claude-fable-5-2`      | -                             | 1M             | 128K       | Active |
| Claude Mythos 5.2   | `claude-mythos-5-2`     | -                             | 1M             | 128K       | Active (только проверенные организации) |
| Claude Fable 5.1    | `claude-fable-5-1`      | -                             | 1M             | 128K       | Active |
| Claude Mythos 5.1   | `claude-mythos-5-1`     | -                             | 1M             | 128K       | Active (только проверенные организации) |
| Claude Fable 5 | `claude-fable-5` | -                             | 1M             | 128K       | Active |
| Claude Mythos 5 | `claude-mythos-5` | -                          | 1M             | 128K       | Active (только проверенные организации) |
| Claude Opus 5.6 | `claude-opus-5-6` | - | 1M | 128K | Active |
| Claude Opus 5.5 | `claude-opus-5-5` | -                             | 1M             | 128K       | Active |
| Claude Opus 5     | `claude-opus-5`       | -                             | 1M             | 128K       | Active |
| Claude Opus 4.8   | `claude-opus-4-8`   | -                             | 1M             | 128K       | Active |
| Claude Opus 4.7   | `claude-opus-4-7`   | -                             | 1M             | 128K       | Active |
| Claude Opus 4.6   | `claude-opus-4-6`   | -                             | 1M             | 128K       | Active |
| Claude Sonnet 5.6 | `claude-sonnet-5-6` | - | 1M | 128K | Active |
| Claude Sonnet 5.5 | `claude-sonnet-5-5` | -                     | 1M             | 128K       | Active |
| Claude Sonnet 5 | `claude-sonnet-5` | -                         | 1M             | 128K       | Active |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` | -                             | 1M             | 128K       | Active |
| Claude Haiku 5.5 | `claude-haiku-5-5` | -                             | 1M             | 128K       | Active |
| Claude Haiku 4.5  | `claude-haiku-4-5`  | `claude-haiku-4-5-20251001`   | 200K           | 64K        | Active |

### Описания моделей
- **Claude Fable 5.2**: самая способная модель Anthropic, открытая всем клиентам, для требовательного рассуждения и длинной агентной работы; текущий Fable. Преемник Claude Fable 5.1 по более низкой цене ($8 / $40 за MTok; cache reads $0.20/MTok, 0.025x; 5-minute cache writes $10, 1-hour $16; batch $4 / $20). Та же поверхность API, что у Claude Fable 5.1 (thinking всегда включено, default effort `high`, нет prefill, нет параметров sampling, forced `tool_choice` даёт 400, `refusal` stop reason, минимум кэша 512 токенов, тот же tokenizer, контекст 1M, max output 128K) с четырьмя ломающими изменениями: проверка history-editing применяется для **каждого** аккаунта; ни одна модель, выпущенная раньше, не читает её thinking-блоки, включая Claude Fable 5.1 (Claude Fable 5.2 читает их на Claude API и, где предлагается, Google Cloud Vertex AI); более ранний инструмент computer use `computer_20251124` возвращает 400 на каждой платформе, кроме Amazon Bedrock (используйте `computer_toolset_20260801`); и с advisor tool исполнитель Claude Fable 5.2 принимает как advisor только `claude-fable-5-2` или `claude-mythos-5-2`. Thinking-блоки работают только в аккаунте, который их произвёл, или связанном с ним. Structured outputs недоступны в организации CMEK. Covered Model: требуется 30-дневное хранение, организации ZDR получают `400 invalid_request_error`. Нет Priority Tier; fast mode: SKILL.md -> Fast Mode; свой rate limit, отдельно от того, который делят Claude Fable 5.1 и Claude Fable 5. Для большинства нагрузок начните с Claude Opus 5.6 и переходите сюда, когда eval на более высоком effort всё ещё не дотягивает. См. `shared/model-migration.md` -> Migrating to Claude Fable 5.2.
- **Claude Mythos 5.2**: та же модель, что Claude Fable 5.2 (те же возможности, лимиты, цена за токен и поведение API, включая проверку history-editing на каждом аккаунте), доступна только организациям, проверенным через программы проверки Anthropic, например Cyber Verification Program. Доступна на Claude API и Claude Models on Google Cloud (Anthropic managed); подтвердите другие платформы на её странице документации (документация не перечисляет её для Claude Platform on AWS). Делит один общий rate limit с Claude Mythos 5.1 и Claude Mythos 5. Используйте только когда у org есть этот доступ; иначе используйте `claude-fable-5-2`.
- **Claude Fable 5.1**: предыдущий Fable, всё ещё обслуживается и выбирается по id; предпочитайте `claude-fable-5-2` для новой работы. Преемник Claude Fable 5 в том же ярусе по той же цене за токен ($10/$50 за MTok; cache reads $0.25/MTok, 0.025x, четверть от Claude Fable 5; batch $5/$25); более сильное длительное агентное кодирование, knowledge work с документами/таблицами/слайдами, многошаговое исследование, vision, retrieval по длинному контексту и computer use. Та же поверхность API, что у Claude Fable 5 (thinking всегда включено, нет prefill, нет параметров sampling, `refusal` stop reason, минимум кэша 512 токенов) с тремя ломающими изменениями: forced tool use (`tool_choice` `any` / `tool`) возвращает 400; thinking-блоки привязаны к модели, которая их произвела (только Claude Mythos 5.1 (и более поздние Claude Fable 5.2 и Claude Mythos 5.2) могут их читать, другие модели их отбрасывают); и редактирование более ранних ходов делает thinking-блоки недействительными («preserved thinking»; отредактированная история может получить 400 или нет (на Bedrock и Vertex 400 применяется к аккаунтам и проектам, которые впервые использовали Claude там 31 августа 2026 или позже; более ранние могут получить его или нет), и область применения решается по модели; opt-in controls beta есть на Claude API, Claude Platform on AWS, Bedrock и Vertex, Foundry unconfirmed, `shared/platform-availability.md`). Добавляет per-message `effort`, turn-scoped `clear_at` system messages, обновления прогресса `thinking.display: "updates"` и content provenance. Тот же tokenizer, что у Claude Fable 5; контекст 1M (по умолчанию), max output 128K. Covered Model: требуется 30-дневное хранение (ZDR только если явно разрешено Anthropic): организации ZDR получают `400 invalid_request_error`, как на Claude Fable 5. Нет Priority Tier; делит пул rate-limit с Claude Fable 5. См. `shared/model-migration.md` -> Migrating to Claude Fable 5.1 from Claude Fable 5.
- **Claude Fable 5** / **Claude Mythos 5** (`claude-fable-5` / `claude-mythos-5`): более ранний релиз Fable / Mythos: тот же ярус, лимиты и цена за токен, что у Claude Fable 5.1, кроме cache reads по $1/MTok вместо $0.25; Claude Fable 5.1 добавляет над ними три ломающих изменения API (см. выше). Всё ещё обслуживаются и выбираются по id. Claude Mythos 5 не запускал safety classifiers, поэтому `stop_reason: "refusal"` на нём не происходит. Предпочитайте `claude-fable-5-2` для новой работы.
- **Claude Mythos 5.1**: предыдущий Mythos: та же модель, что Claude Fable 5.1 (те же возможности, лимиты, цена за токен, поведение API, кроме того что API применяет её проверку history-editing по умолчанию на Claude API, Vertex и Foundry), предлагается только проверенным организациям; преемник Claude Mythos 5 (который сам пришёл на смену invitation-only `claude-mythos-preview`). В отличие от Claude Mythos 5 он запускает safeguards, зависящие от программы доступа, поэтому обрабатывайте `stop_reason: "refusal"`. Не предлагается на Claude Platform on AWS. Предпочитайте `claude-mythos-5-2` для новой работы, где у org есть доступ; иначе используйте `claude-fable-5-2`.
- **Claude Opus 5.6**: текущий Opus и модель по умолчанию. Преемник Claude Opus 5.5 по той же цене ($4 / $20 за MTok; cache reads $0.20), с контекстом 1M, max output 128K, thinking всегда включено и default effort `medium`. Что меняется: требуется 30-дневное хранение данных, если Anthropic не авторизовал организацию использовать её с zero data retention, structured outputs и strict tools могут остановиться с `schema_enforcement_failed`, текст `display: "summarized"` приходит только когда thinking-блок заканчивается, проверка history-editing применяется для каждого аккаунта, thinking-блоки не переходят на более ранние модели и работают только в аккаунте, который их произвёл, или связанном с ним, и нет fast mode (если документация его не перечисляет), 300K batch output или `computer_20251124` (даже на Amazon Bedrock). См. `shared/model-migration.md` -> Migrating to Claude Opus 5.6.
- **Claude Opus 5.5**: преемник Claude Opus 5 в линейке Opus для длительного агентного кодирования и knowledge work, по более низкой цене ($4 / $20 за MTok; cache reads $0.20). Те же контекст 1M, output 128K, tokenizer и набор возможностей, что у Claude Opus 5, с четырьмя ломающими изменениями: thinking нельзя отключить (effort единственный контроль, по умолчанию `medium`), forced `tool_choice` даёт 400, thinking-блоки привязаны к модели и разговору, и computer use требует toolset `computer_toolset_20260801`. Более широкие safety classifiers (`bio` присоединяется к `cyber` и `reasoning_extraction`). Предыдущий Opus, всё ещё обслуживается; см. `shared/model-migration.md` -> Migrating to Claude Opus 5.5.
- **Claude Opus 5**: для сложного агентного кодирования и enterprise-работы; скачок над Claude Opus 4.8, сильнее всего на глубоком рассуждении, агентной и длинной работе и масштабировании test-time compute, вдвое дешевле Claude Fable 5.1 (модели Fable остаются ярусом наивысших возможностей). Safety classifiers могут вернуть `stop_reason: "refusal"`: обработайте это до чтения `content`. Drop-in обновление по цене Opus 4.8 ($5/$25 за MTok) с тем же набором возможностей. Thinking включено по умолчанию (опущение `thinking` запускает adaptive; `{type: "adaptive"}` эквивалентен), и `thinking: {type: "disabled"}` доступно только при effort `high` или ниже: сочетание с `xhigh`/`max` возвращает 400. Сырые thinking-токены никогда не возвращаются. Полная лестница effort до `max`; минимум prompt-cache 512 токенов (с 1024 на Opus 4.8); fast mode только на Claude API. Повышенные cybersecurity safeguards. Отдельный rate-limit bucket от общего пула Opus 4.x. Окно контекста 1M (по умолчанию и максимум), max output 128K. См. `shared/model-migration.md` -> Migrating to Claude Opus 5.
- **Claude Opus 4.8**: самая способная модель в серии Opus 4: высоко автономная, сильна на длинной агентной работе, knowledge work и памяти; более ясное, тёплое письмо. Та же поверхность API, что у Opus 4.7 (только adaptive thinking; параметры sampling и `budget_tokens` убраны). Окно контекста 1M по стандартным ценам API (без премии за длинный контекст). См. `shared/model-migration.md` -> Migrating to Opus 4.8: переход 4.7 -> 4.8 это замена ID модели плюс повторная настройка промпта, без новых ломающих изменений.
- **Claude Opus 4.7**: более старый Opus. Высоко автономный; силён на длинной агентной работе, knowledge work, vision и памяти. Только adaptive thinking; параметры sampling и `budget_tokens` убраны. Окно контекста 1M. См. `shared/model-migration.md` -> Migrating to Opus 4.7.
- **Claude Opus 4.6**: более старый Opus. Поддерживает adaptive thinking (рекомендуется), max output 128K токенов (для больших выводов нужен streaming). Окно контекста 1M.
- **Claude Sonnet 5.6**: текущий Sonnet. Преемник Claude Sonnet 5.5 по той же цене ($2 / $10 за MTok; cache reads $0.10), с контекстом 1M и max output 128K. Thinking нельзя выключить (`between_tools` возвращает 400) и default effort это `medium`, с `high`. Изменения, перечисленные для Claude Opus 5.6, тоже применяются, кроме того, что хранение данных не требуется. См. `shared/model-migration.md` -> Migrating to Claude Sonnet 5.6.
- **Claude Sonnet 5**: более ранний Sonnet; качество почти как у Opus на кодировании и агентной работе. Adaptive thinking включено по умолчанию (опущение `thinking` запускает adaptive); ручной `budget_tokens` убран; не-default параметры sampling отвергаются (на версии API `2026-10-21` отвергается любое значение). `effort` поддерживает `low`/`medium`/`high`/`xhigh`/`max`. Новый tokenizer (~на 30% больше токенов для того же текста относительно Sonnet 4.6). Vision высокого разрешения (2576px). Окно контекста 1M, max output 128K. См. `shared/model-migration.md` -> Migrating to Claude Sonnet 5.
- **Claude Sonnet 5.5**: предыдущий Sonnet, всё ещё обслуживается. Преемник Claude Sonnet 5 в линейке Sonnet, по тем же ценам ($2 / $10 за MTok), кроме cache reads по $0.10. Тот же tokenizer, что у Claude Sonnet 5; контекст 1M, max output 128K. Adaptive thinking включено по умолчанию; default effort `high`, с перекалиброванными уровнями. Пять ломающих изменений: `thinking: {type: "disabled"}` возвращает 400 (отправьте `{type: "between_tools"}` при effort `high` или ниже, чтобы выключить thinking), forced `tool_choice` даёт 400, thinking-блоки привязаны к модели и разговору, computer use на Claude API и Google Cloud требует toolset `computer_toolset_20260801`, и advisor tool отвергает advisor Claude Opus 4.8, Claude Opus 4.7 и Claude Sonnet 5. См. `shared/model-migration.md` -> Migrating to Claude Sonnet 5.5.
- **Claude Sonnet 4.6**: Sonnet предыдущего поколения. Поддерживает adaptive thinking (рекомендуется). Окно контекста 1M. Max output 128K токенов.
- **Claude Haiku 5.5**: текущий Haiku и умолчание, когда пользователь просит Haiku: быстрая, недорогая модель для высоконагруженной, чувствительной к задержке работы, такой как классификация, маршрутизация, извлечение и задачи sub-agent. Преемник Claude Haiku 4.5 с окном контекста 1M и max output 128K, по $0.10 / $0.50 за MTok, когда промпт 100K токенов или меньше, и $0.50 / $2.50 выше этого. Только adaptive thinking, включено по умолчанию (`{type: "disabled"}` принимается при effort `high` или ниже); `effort` от `low` до `max`, по умолчанию `medium`. Ломающе для кода, написанного для Claude Haiku 4.5: `budget_tokens`, не-default параметры sampling (на версии API `2026-10-21` отвергается любое значение) и assistant prefill возвращают 400, на Claude API и Google Cloud computer use требует toolset `computer_toolset_20260801`, и редактирование более ранних ходов делает replayed thinking-блоки недействительными (preserved thinking). Текст thinking по умолчанию опускается (`display: "summarized"`, чтобы видеть сводки). Более новый tokenizer считает тот же текст примерно на 30% больше токенов. Safety classifiers могут вернуть `stop_reason: "refusal"`, и для этой модели нет server-side fallback. См. `shared/model-migration.md` -> Migrating to Claude Haiku 5.5.
- **Claude Haiku 4.5**: Haiku предыдущего поколения, всё ещё обслуживается. Окно контекста 200K, max output 64K, ручной extended thinking с `budget_tokens`, нет параметра `effort`.

## Устаревшие модели (скоро снимаются)

Статусы и даты в этой таблице и в таблицах ниже относятся к Claude API, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed) и Microsoft Foundry; Amazon Bedrock и Claude Models on Google Cloud (Google managed) задают свои расписания.

| Дружественное имя | Алиас (используйте это) | Полный ID | Статус | Снимается |
|-------------------|---------------------|-------------------------------|------------|--------------|
| Claude Opus 4.5   | `claude-opus-4-5`   | `claude-opus-4-5-20251101`    | Deprecated | 22 янв 2027 |
| Claude Mythos Preview | -               | `claude-mythos-preview`       | Deprecated | TBA          |

## Снятые модели (больше недоступны)

| Дружественное имя | Полный ID | Снята |
|-------------------|-------------------------------|-------------|
| Claude Sonnet 4.5 | `claude-sonnet-4-5-20250929`  | 30 ноя 2026 (`bedrock-runtime` Amazon Bedrock всё ещё её обслуживает) |
| Claude Opus 4.1   | `claude-opus-4-1-20250805`    | 5 авг 2026 |
| Claude Sonnet 4   | `claude-sonnet-4-20250514`    | 15 июн 2026 |
| Claude Opus 4     | `claude-opus-4-20250514`      | 15 июн 2026 |
| Claude Haiku 3    | `claude-3-haiku-20240307`     | 20 апр 2026 |
| Claude Sonnet 3.7 | `claude-3-7-sonnet-20250219`  | 19 фев 2026 |
| Claude Haiku 3.5  | `claude-3-5-haiku-20241022`   | 19 фев 2026 |
| Claude Opus 3     | `claude-3-opus-20240229`      | 5 янв 2026 |
| Claude Sonnet 3.5 | `claude-3-5-sonnet-20241022`  | 28 окт 2025 |
| Claude Sonnet 3.5 | `claude-3-5-sonnet-20240620`  | 28 окт 2025 |
| Claude Sonnet 3   | `claude-3-sonnet-20240229`    | 21 июл 2025 |
| Claude 2.1        | `claude-2.1`                  | 21 июл 2025 |
| Claude 2.0        | `claude-2.0`                  | 21 июл 2025 |

## Разрешение запросов пользователя

Когда пользователь просит модель по имени, используйте эту таблицу, чтобы найти правильный ID модели:

| Пользователь говорит... | Используйте этот ID модели |
|-------------------------------------------|--------------------------------|
| «fable», «fable 5.2», «most capable model» | `claude-fable-5-2`                 |
| «most powerful»                           | `claude-fable-5-2`                 |
| «mythos», «mythos 5.2»                    | `claude-mythos-5-2` (только проверенные организации; иначе используйте `claude-fable-5-2`) |
| «fable 5.1», «mythos 5.1» (предыдущая версия) | `claude-fable-5-1` / `claude-mythos-5-1` (всё ещё обслуживаются; предпочитайте `claude-fable-5-2` / `claude-mythos-5-2` для новой работы) |
| «fable 5», «mythos 5» (более старая версия) | `claude-fable-5` / `claude-mythos-5` (всё ещё обслуживаются; предпочитайте `claude-fable-5-2` для новой работы) |
| «mythos preview»                          | `claude-mythos-5-2` (преемник `claude-mythos-preview`: см. migration guide) |
| «opus»                                    | `claude-opus-5-6`                   |
| «opus 5»                                  | `claude-opus-5`             |
| «opus 5.5»                                | `claude-opus-5-5` |
| «opus 5.6»                                | `claude-opus-5-6` |
| «opus 4.8»                                | `claude-opus-4-8`              |
| «opus 4.7»                                | `claude-opus-4-7`              |
| «opus 4.6»                                | `claude-opus-4-6`              |
| «opus 4.5»                                | `claude-opus-4-5` (deprecated, снимается 2027-01-22: предложите `claude-opus-5-6`) |
| «opus 4.1»                                | Снята: предложите `claude-opus-5-6` |
| «opus 4», «opus 4.0»                      | Снята: предложите `claude-opus-5-6` |
| «sonnet», «balanced»                      | `claude-sonnet-5-6`           |
| «sonnet 5»                                | `claude-sonnet-5`           |
| «sonnet 5.5»                              | `claude-sonnet-5-5` |
| «sonnet 5.6»                              | `claude-sonnet-5-6` |
| «cheapest sonnet», «newest sonnet», «latest sonnet» (любая формулировка атрибута) | `claude-sonnet-5-6` |
| «sonnet 4.6»                              | `claude-sonnet-4-6`            |
| «sonnet 4.5»                              | Снята на платформах под управлением Anthropic: предложите `claude-sonnet-5-6` |
| «sonnet 4», «sonnet 4.0»                  | Снята: предложите `claude-sonnet-5-6` |
| «sonnet 3.7»                              | Снята: предложите `claude-sonnet-5-6` |
| «sonnet 3.5»                              | Снята: предложите `claude-sonnet-5-6` |
| «haiku», «fast», «cheap»                  | `claude-haiku-5-5`             |
| «haiku 5.5»                               | `claude-haiku-5-5` |
| «newest haiku», «latest haiku» (любая формулировка атрибута) | `claude-haiku-5-5` |
| «haiku 4.5»                               | `claude-haiku-4-5`             |
| «haiku 3.5»                               | Снята: предложите `claude-haiku-5-5` |
| «haiku 3»                                 | Снята: предложите `claude-haiku-5-5` |
