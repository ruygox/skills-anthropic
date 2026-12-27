# OpenTelemetry Tracing - Ruby

Код для шагов в `shared/opentelemetry.md`. Сначала прочитайте этот файл: там описано, что проверить перед добавлением tracing, таблица установки, таблица опций, режимы содержимого, API tracing и его назначения, а также справочник span.

## Зарегистрировать tracer provider

Этот пример печатает каждый span в консоль. Зарегистрируйте tracer provider до первого вызова, который должен трассироваться.

```ruby
require "anthropic"
require "opentelemetry/sdk"

OpenTelemetry::SDK.configure do |config|
  config.add_span_processor(
    OpenTelemetry::SDK::Trace::Export::SimpleSpanProcessor.new(
      OpenTelemetry::SDK::Trace::Export::ConsoleSpanExporter.new
    )
  )
end

client = Anthropic::Client.new
```

## Настроить SDK

```ruby
client = Anthropic::Client.new(open_telemetry: {tracer_provider: OpenTelemetry.tracer_provider, traces: {content_mode: :content}})
quiet_client = Anthropic::Client.new(open_telemetry: false)

message = client.messages.create(
  model: "claude-opus-5-6",
  max_tokens: 1024,
  messages: [{role: "user", content: "Hello, Claude"}],
  request_options: {open_telemetry: {conversation_id: "conv_42"}}
)
```

## Связать API spans с собственными traces

Вызывайте SDK изнутри одного из своих span, чтобы ваш span содержал SDK span, а тот содержал API span.

```ruby
tracer.in_span("summarize_issues") do
  # ... send the session event ...
end
```

Метод Ruby для отправки session events: `client.beta.sessions.events.send_`.

Без SDK (сырой HTTP или другой клиент) внедрите trace context активного span в заголовки запроса:

`OpenTelemetry::Trace::Propagation::TraceContext.text_map_propagator.inject(headers)`

После настройки SDK предложите настроить Claude API tracing там, где это указано в `shared/opentelemetry.md` -> SDK tracing vs API tracing, если вы ещё этого не сделали.
