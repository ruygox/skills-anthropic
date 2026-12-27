# OpenTelemetry Tracing - Java

Код для шагов в `shared/opentelemetry.md`. Сначала прочитайте этот файл: там описано, что проверить перед добавлением tracing, таблица установки, таблица опций, режимы содержимого, API tracing и его назначения, а также справочник span.

## Зарегистрировать tracer provider

Этот пример печатает каждый span в консоль. Зарегистрируйте tracer provider до первого вызова, который должен трассироваться.

```java
var tracerProvider = SdkTracerProvider.builder()
    .addSpanProcessor(SimpleSpanProcessor.create(LoggingSpanExporter.create()))
    .build();
OpenTelemetrySdk.builder()
    .setTracerProvider(tracerProvider)
    // Built in code, OpenTelemetry for Java registers no propagator either.
    .setPropagators(ContextPropagators.create(W3CTraceContextPropagator.getInstance()))
    .buildAndRegisterGlobal();

var client = AnthropicOkHttpClient.fromEnv();
// ... make calls ...
tracerProvider.close();
```

## Настроить SDK

```java
import com.anthropic.core.RequestOptions;
import com.anthropic.core.opentelemetry.OpenTelemetryContentMode;
import com.anthropic.core.opentelemetry.OpenTelemetryOptions;
import com.anthropic.core.opentelemetry.OpenTelemetryRequestOptions;

// A client reads the environment variables only when built with fromEnv(). The system
// properties anthropic.openTelemetry, anthropic.openTelemetryTracesContentMode and
// anthropic.openTelemetryTracesMaxContentBytes take precedence over the environment.
// Start from OpenTelemetryOptions.fromEnv() to keep the options fromEnv() read.
var envOptions = OpenTelemetryOptions.fromEnv();
var client = AnthropicOkHttpClient.builder()
    .fromEnv()
    .openTelemetry(envOptions.toBuilder()
        .tracerProvider(tracerProvider)
        .traces(envOptions.traces().toBuilder()
            .contentMode(OpenTelemetryContentMode.CONTENT)
            .build())
        .build())
    .build();
var quietClient = AnthropicOkHttpClient.builder().fromEnv().openTelemetry(false).build();

// Conversation ID in the request options of one call.
var message = client.messages().create(params, RequestOptions.builder()
    .openTelemetry(OpenTelemetryRequestOptions.builder().conversationId("conv_42").build())
    .build());
```

## Связать API spans с собственными traces

Вызывайте SDK изнутри одного из своих span, чтобы ваш span содержал SDK span, а тот содержал API span.

```java
Span span = tracer.spanBuilder("summarize_issues").startSpan();
try (Scope scope = span.makeCurrent()) {
    // ... send the session event ...
} finally {
    span.end();
}
```

Без SDK (сырой HTTP или другой клиент) внедрите trace context активного span в заголовки запроса:

`W3CTraceContextPropagator.getInstance().inject(Context.current(), requestBuilder, HttpRequest.Builder::header)`

После настройки SDK предложите настроить Claude API tracing там, где это указано в `shared/opentelemetry.md` -> SDK tracing vs API tracing, если вы ещё этого не сделали.
