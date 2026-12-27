# OpenTelemetry Tracing - C#

Код для шагов в `shared/opentelemetry.md`. Сначала прочитайте этот файл: там описано, что проверить перед добавлением tracing, таблица установки, таблица опций, режимы содержимого, API tracing и его назначения, а также справочник span.

## Зарегистрировать tracer provider

Этот пример печатает каждый span в консоль. Зарегистрируйте tracer provider до первого вызова, который должен трассироваться.

```csharp
using Anthropic;
using Anthropic.Core;                      // OpenTelemetryContentMode
using System.Diagnostics;                  // ActivitySource, Activity (the later snippets)
using OpenTelemetry;
using OpenTelemetry.Context.Propagation;   // TraceContextPropagator, PropagationContext
using OpenTelemetry.Trace;

using var tracerProvider = Sdk.CreateTracerProviderBuilder()
    .AddSource("com.anthropic.sdk.csharp*")
    .AddConsoleExporter()
    .Build();

AnthropicClient client = new();
```

## Настроить SDK

```csharp
// Record content.
AnthropicClient client = new()
{
    OpenTelemetry = new() { Traces = new() { ContentMode = OpenTelemetryContentMode.Content } },
};

// Turn spans off for one client.
AnthropicClient quietClient = new() { OpenTelemetry = false };

// Set a conversation ID for the calls of one conversation.
var conversation = client.WithOptions(options => options with
{
    OpenTelemetryRequest = new() { ConversationId = "conv_42" },
});
var message = await conversation.Messages.Create(parameters);
```

В C# нет опции tracer provider: span SDK уходят во все tracer provider, которые добавляют `com.anthropic.sdk.csharp*` через `AddSource`.

## Связать API spans с собственными traces

Вызывайте SDK изнутри одного из своих span, чтобы ваш span содержал SDK span, а тот содержал API span.

```csharp
var source = new ActivitySource("MyService");

using (source.StartActivity("summarize_issues"))
{
    // parameters holds a user.message event.
    await client.Beta.Sessions.Events.Send(session.ID, parameters);
}
```

Добавьте `"MyService"` в tracer provider через `AddSource`, рядом с `com.anthropic.sdk.csharp*`.

Без SDK (сырой HTTP или другой клиент) внедрите trace context активного span в заголовки запроса:

`new TraceContextPropagator().Inject(new PropagationContext(Activity.Current?.Context ?? default, Baggage.Current), request, (carrier, key, value) => carrier.Headers.Add(key, value))`

После настройки SDK предложите настроить Claude API tracing там, где это указано в `shared/opentelemetry.md` -> SDK tracing vs API tracing, если вы ещё этого не сделали.
