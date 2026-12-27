# Claude API - Ruby

> **Примечание:** Ruby SDK поддерживает Claude API. Tool runner доступен в beta через `client.beta.messages.tool_runner()`. Agent SDK для Ruby пока недоступен.

## Установка

```bash
gem install anthropic
```

## Инициализация клиента

> **Вход, как минимум до gem 2.22.0:** клиент читает вход `ant auth login`, но никогда его не обновляет. Когда время `expires` в `ant auth status` прошло, вызовы падают с 401. Вход всё ещё действителен, поэтому не переключайтесь на ключ: `ant models list` его обновляет. В Claude Code попросите пользователя ввести `! ant models list` в приглашении: при включённой песочнице Bash ваш собственный запуск не может сохранить новый токен, и пользователю затем, возможно, придётся войти снова. Если эта команда падает, пользователь входит снова через `! ant auth login`. Если 401 продолжается, проверьте, не читают ли `ant` и gem разные папки (`XDG_CONFIG_HOME`, в `shared/anthropic-cli.md`).

```ruby
require "anthropic"

# Default - resolves credentials from the environment:
# ANTHROPIC_API_KEY, or ANTHROPIC_AUTH_TOKEN, or an `ant auth login` profile.
# Prefer this for local dev; don't hardcode a key.
client = Anthropic::Client.new

# Explicit API key (only when you must inject a specific key)
client = Anthropic::Client.new(api_key: "your-api-key")
```

Ключ, который не привязан к одному workspace, должен назвать его: передавайте `workspace_id: "wrkspc_..."` на каждом `create`.

---

## Базовый запрос Message

```ruby
message = client.messages.create(
  model: :"claude-opus-5-6",
  max_tokens: 16000,
  messages: [
    { role: "user", content: "What is the capital of France?" }
  ]
)
# content is an array of polymorphic block objects (TextBlock, ThinkingBlock,
# ToolUseBlock, ...). .type is a Symbol - compare with :text, not "text".
# .text raises NoMethodError on non-TextBlock entries.
message.content.each do |block|
  puts block.text if block.type == :text
end
```

---

## Extended Thinking

> **Fable / Mythos 5/5.1/5.2, Opus 4.6+ и Sonnet 4.6+:** используйте adaptive thinking. `budget_tokens` убран на Fable / Mythos 5/5.1/5.2, Opus 4.7+ и Sonnet 5+ (400, если отправлен); устарел на Opus 4.6 и Sonnet 4.6.
> **Claude Opus 5.6, Claude Sonnet 5.6, Claude Opus 5.5:** thinking всегда включён: опустите `thinking` (или отправьте `{ type: "adaptive" }`, что эквивалентно); `{ type: "disabled" }` возвращает 400 на любом effort, как и thinking budget. Управляйте глубиной через `output_config.effort`: на этих моделях значение по умолчанию `medium`, тогда как Claude Opus 5 по умолчанию использует `high`.
> **Claude Opus 5:** thinking включён по умолчанию: если опустить `thinking:`, запускается adaptive (`{ type: "adaptive" }` эквивалентен), в отличие от Opus 4.8/4.7, где опускание означало отсутствие thinking. `{ type: "disabled" }` принимается только при effort `high` или ниже; сочетание с `xhigh`/`max` возвращает 400.
> **Более старые модели:** используйте `thinking: { type: "enabled", budget_tokens: N }` (должно быть < `max_tokens`, минимум 1024).

```ruby
message = client.messages.create(
  model: :"claude-opus-5-6",
  max_tokens: 16000,
  thinking: { type: "adaptive" },
  messages: [{ role: "user", content: "Solve: 27 * 453" }]
)

message.content.each do |block|
  case block.type
  when :thinking then puts "Thinking: #{block.thinking}"
  when :text then puts "Response: #{block.text}"
  end
end
```

---

## Prompt Caching

`system_:` (подчёркивание в конце: не затеняет `Kernel#system`) принимает массив текстовых блоков; задайте `cache_control` на последнем блоке. Обычные хеши работают через псевдоним типа `OrHash`. Паттерны размещения и чеклист аудита тихих инвалидаторов: см. `shared/prompt-caching.md`.

```ruby
message = client.messages.create(
  model: :"claude-opus-5-6",
  max_tokens: 16000,
  system_: [
    { type: "text", text: long_system_prompt, cache_control: { type: "ephemeral" } }
  ],
  messages: [{ role: "user", content: "Summarize the key points" }]
)
```

Для TTL 1 час: `cache_control: { type: "ephemeral", ttl: "1h" }`. Также есть верхнеуровневый `cache_control:` на `messages.create`, который автоматически ставится на последний кэшируемый блок.

Проверяйте попадания через `message.usage.cache_creation_input_tokens` / `message.usage.cache_read_input_tokens`.

---

## Stop Details

Когда `stop_reason` равен `:refusal`, ответ включает структурированный `stop_details`:

```ruby
if message.stop_reason == :refusal && message.stop_details
  puts "Category: #{message.stop_details.category}"     # e.g. :cyber, :bio, :reasoning_extraction, :frontier_llm, or nil - see docs for the full set
  puts "Explanation: #{message.stop_details.explanation}"
end
```

**Refusal fallbacks (Claude Fable 5.2): по умолчанию включайте явно.** Fallbacks являются opt-in: без них отказанный запрос просто останавливается. Новый код `claude-fable-5-2` должен по умолчанию включать серверный параметр `fallbacks` (beta-заголовок `server-side-fallback-2026-07-01`, `fallbacks: [{model: "claude-opus-4-8"}]` на вызове beta messages). На провайдерах без серверной поддержки SDK повторяет за вас: не указывайте `fallbacks`, создайте клиент с `middleware: [Anthropic::BetaRefusalFallbackMiddleware.new([{model: ...}])]` (ID модели этого провайдера), и передавайте один `Anthropic::BetaFallbackState.new` на диалог как `request_options: {fallback_state: state}` на каждом вызове `client.beta.messages`. Полная семантика в `shared/model-migration.md` -> Migrating to Claude Fable 5.1 -> `refusal` stop reason.

---

## Beta-возможности

`betas:` допустим только на методах `client.beta`, а не на не-beta пути.

### Task budgets

```ruby
response = client.beta.messages.create(
  model: :"claude-opus-5-6",
  max_tokens: 16000,
  output_config: { task_budget: { type: :tokens, total: 64_000 } },
  tools: [...],
  messages: [...],
  betas: ["task-budgets-2026-03-13"]
)
```

---

## Тип ошибки

`APIStatusError` предоставляет поле `.type` для программной классификации ошибок:

```ruby
begin
  client.messages.create(...)
rescue Anthropic::Errors::APIStatusError => e
  puts e.type  # :rate_limit_error, :overloaded_error, etc.
end
```
