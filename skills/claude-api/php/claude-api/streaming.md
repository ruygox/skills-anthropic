# Streaming - PHP

## Streaming

> **Нужен SDK v0.5.0+.** v0.4.0 и более ранние использовали один массив `$params`; вызов с именованными параметрами бросает `Unknown named parameter $model`. Обновление: `composer require "anthropic-ai/sdk"`

```php
use Anthropic\Messages\RawContentBlockDeltaEvent;
use Anthropic\Messages\TextDelta;

$stream = $client->messages->createStream(
    model: 'claude-opus-5-6',
    maxTokens: 64000,
    messages: [
        ['role' => 'user', 'content' => 'Write a haiku'],
    ],
);

foreach ($stream as $event) {
    if ($event instanceof RawContentBlockDeltaEvent && $event->delta instanceof TextDelta) {
        echo $event->delta->text;
    }
}
```

### Итоговое сообщение

`MessageAccumulator` собирает полное сообщение с разобранным входом инструмента, stop reason и usage, поэтому не склеивайте дельты сами:

```php
use Anthropic\Lib\Streaming\MessageAccumulator;

$stream = $client->messages->createStream(
    model: 'claude-opus-5-6',
    maxTokens: 64000,
    tools: $tools,
    messages: [['role' => 'user', 'content' => 'Check the stock level of item A-100']],
);

$accumulator = MessageAccumulator::forMessages();  // for ->beta->messages: forBetaMessages()
foreach ($stream as $event) {
    $accumulator->accumulate($event);
}
if (!$accumulator->isComplete()) {
    throw new RuntimeException('The stream ended early');
}

$message = $accumulator->message();
echo $message->usage->outputTokens, "\n";
```

Вход инструмента, который не является валидным JSON, возвращается пустым, поэтому проверяйте его до запуска инструмента. Чтобы показывать его по мере поступления, читайте `$event->delta->partialJSON` (`JSON` заглавными) на `InputJSONDelta`. На `->beta->messages` классы событий и дельт это версии с префиксом `Beta` в `Anthropic\Beta\Messages`.

`parsedOutput()` равен `null` на накопленном сообщении. Для `StructuredOutputModel` вызовите `Person::fromArray(json_decode($block->text, true))` на текстовом блоке.

---
