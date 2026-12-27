# OpenTelemetry Tracing - TypeScript

Код для шагов в `shared/opentelemetry.md`. Сначала прочитайте этот файл: там описано, что проверить перед добавлением tracing, таблица установки, таблица опций, режимы содержимого, API tracing и его назначения, а также справочник span.

## Зарегистрировать tracer provider

Этот пример печатает каждый span в консоль. Зарегистрируйте tracer provider до первого вызова, который должен трассироваться.

```typescript
import Anthropic from "@anthropic-ai/sdk";
import { context, propagation, trace } from "@opentelemetry/api";
import { AsyncLocalStorageContextManager } from "@opentelemetry/context-async-hooks";
import {
  CompositePropagator,
  W3CBaggagePropagator,
  W3CTraceContextPropagator,
} from "@opentelemetry/core";
import {
  ConsoleSpanExporter,
  SimpleSpanProcessor,
  TracerProvider,
} from "@opentelemetry/sdk-trace";

const provider = new TracerProvider({
  spanProcessors: [new SimpleSpanProcessor({ exporter: new ConsoleSpanExporter() })],
});
trace.setGlobalTracerProvider(provider);
// The context manager lets SDK spans nest under your spans.
context.setGlobalContextManager(new AsyncLocalStorageContextManager());
// TracerProvider registers no propagator. The SDK uses the one registered here
// to send the traceparent and baggage headers.
propagation.setGlobalPropagator(
  new CompositePropagator({
    propagators: [new W3CTraceContextPropagator(), new W3CBaggagePropagator()],
  }),
);

const client = new Anthropic();
const message = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Hello, Claude" }],
});
```

## Настроить SDK

```typescript
const client = new Anthropic({
  openTelemetry: { tracerProvider: provider, traces: { contentMode: "content" } },
});
const quietClient = new Anthropic({ openTelemetry: false });

// Conversation ID in the request options of one call.
const message = await client.messages.create(
  { model: "claude-opus-5-6", max_tokens: 1024, messages: [{ role: "user", content: "Hello, Claude" }] },
  { openTelemetry: { conversationId: "conv_42" } },
);
```

## Связать API spans с собственными traces

Вызывайте SDK изнутри одного из своих span, чтобы ваш span содержал SDK span, а тот содержал API span.

```typescript
import { trace } from "@opentelemetry/api";

const tracer = trace.getTracer("my-service");

await tracer.startActiveSpan("summarize_issues", async (span) => {
  try {
    await client.beta.sessions.events.send(session.id, {
      events: [{ type: "user.message", content: [{ type: "text", text: "Summarize the open issues" }] }],
    });
  } finally {
    span.end();
  }
});
```

Без SDK (сырой HTTP или другой клиент) внедрите trace context активного span в заголовки запроса:

`new W3CTraceContextPropagator().inject(context.active(), headers, defaultTextMapSetter)` (`@opentelemetry/core`, `@opentelemetry/api`)

После настройки SDK предложите настроить Claude API tracing там, где это указано в `shared/opentelemetry.md` -> SDK tracing vs API tracing, если вы ещё этого не сделали.
