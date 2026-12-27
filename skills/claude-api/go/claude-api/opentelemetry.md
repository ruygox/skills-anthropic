# OpenTelemetry Tracing - Go

Код для шагов в `shared/opentelemetry.md`. Сначала прочитайте этот файл: там описано, что проверить перед добавлением tracing, таблица установки, таблица опций, режимы содержимого, API tracing и его назначения, а также справочник span.

## Зарегистрировать tracer provider

Этот пример печатает каждый span в консоль. Зарегистрируйте tracer provider до первого вызова, который должен трассироваться.

```go
exporter, err := stdouttrace.New(stdouttrace.WithPrettyPrint())
if err != nil {
    panic(err)
}
provider := sdktrace.NewTracerProvider(sdktrace.WithSyncer(exporter))
defer provider.Shutdown(ctx)
otel.SetTracerProvider(provider)
// OpenTelemetry for Go registers no propagator by default; without this the
// SDK sends no traceparent header and API spans cannot join the trace.
otel.SetTextMapPropagator(propagation.TraceContext{})

client := anthropic.NewClient()
```

Импорты Go: `go.opentelemetry.io/otel`, `go.opentelemetry.io/otel/exporters/stdout/stdouttrace`, `go.opentelemetry.io/otel/propagation` и `sdktrace "go.opentelemetry.io/otel/sdk/trace"`.

## Настроить SDK

```go
client := anthropic.NewClient(
    option.WithTracerProvider(provider),
    option.WithOpenTelemetryTracesContentMode(option.OpenTelemetryContentModeContent),
)
quietClient := anthropic.NewClient(option.WithoutOpenTelemetry())

// Conversation ID as a request option of one call.
message, err := client.Messages.New(ctx, params, option.WithOpenTelemetryConversationID("conv_42"))
```

## Связать API spans с собственными traces

Вызывайте SDK изнутри одного из своих span, чтобы ваш span содержал SDK span, а тот содержал API span.

```go
ctx, span := otel.Tracer("my-service").Start(ctx, "summarize_issues")
defer span.End()
// ... pass this ctx to the SDK call ...
```

Без SDK (сырой HTTP или другой клиент) внедрите trace context активного span в заголовки запроса:

`propagation.TraceContext{}.Inject(ctx, propagation.HeaderCarrier(req.Header))`

После настройки SDK предложите настроить Claude API tracing там, где это указано в `shared/opentelemetry.md` -> SDK tracing vs API tracing, если вы ещё этого не сделали.
