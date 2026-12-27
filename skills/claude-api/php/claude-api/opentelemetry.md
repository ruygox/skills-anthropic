# OpenTelemetry Tracing - PHP

Код для шагов в `shared/opentelemetry.md`. Сначала прочитайте этот файл: там описано, что проверить перед добавлением tracing, таблица установки, таблица опций, режимы содержимого, API tracing и его назначения, а также справочник span.

## Зарегистрировать tracer provider

Этот пример печатает каждый span в консоль. Зарегистрируйте tracer provider до первого вызова, который должен трассироваться.

```php
use Anthropic\Client;
use OpenTelemetry\API\Trace\Propagation\TraceContextPropagator;
use OpenTelemetry\SDK\Sdk;
use OpenTelemetry\SDK\Trace\SpanExporter\ConsoleSpanExporterFactory;
use OpenTelemetry\SDK\Trace\SpanProcessor\SimpleSpanProcessor;
use OpenTelemetry\SDK\Trace\TracerProvider;

$tracerProvider = new TracerProvider(
    new SimpleSpanProcessor((new ConsoleSpanExporterFactory())->create()),
);
Sdk::builder()
    ->setTracerProvider($tracerProvider)
    // Built in code, OpenTelemetry for PHP registers no propagator either.
    ->setPropagator(TraceContextPropagator::getInstance())
    ->buildAndRegisterGlobal();

$client = new Client();
```

## Настроить SDK

```php
// Use a specific tracer provider and record content.
$client = new Client(
    openTelemetry: ['tracerProvider' => $tracerProvider, 'traces' => ['contentMode' => 'content']],
);

// Turn spans off for one client.
$quietClient = new Client(openTelemetry: false);

// Set a conversation ID in the request options of one call.
$message = $client->messages->create(
    maxTokens: 1024,
    messages: [['role' => 'user', 'content' => 'Hello, Claude']],
    model: 'claude-opus-5-6',
    requestOptions: ['openTelemetry' => ['conversationId' => 'conv_42']],
);
```

## Связать API spans с собственными traces

Вызывайте SDK изнутри одного из своих span, чтобы ваш span содержал SDK span, а тот содержал API span.

```php
use OpenTelemetry\API\Globals;

$tracer = Globals::tracerProvider()->getTracer('my-service');
$span = $tracer->spanBuilder('summarize_issues')->startSpan();
$scope = $span->activate();

try {
    $client->beta->sessions->events->send(
        $session->id,
        events: [
            [
                'type' => 'user.message',
                'content' => [['type' => 'text', 'text' => 'Summarize the open issues']],
            ],
        ],
    );
} finally {
    $scope->detach();
    $span->end();
}
```

Без SDK (сырой HTTP или другой клиент) внедрите trace context активного span в заголовки запроса:

`TraceContextPropagator::getInstance()->inject($headers)`

После настройки SDK предложите настроить Claude API tracing там, где это указано в `shared/opentelemetry.md` -> SDK tracing vs API tracing, если вы ещё этого не сделали.
