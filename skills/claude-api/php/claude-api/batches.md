# Message Batches - PHP

## Message Batches API

```php
$batch = $client->messages->batches->create(requests: [
    ['customID' => 'req-1', 'params' => ['model' => 'claude-opus-5-6', 'maxTokens' => 1024, 'messages' => [...]]],
    ['customID' => 'req-2', 'params' => [...]],
]);
// Poll $client->messages->batches->retrieve($batch->id) until processingStatus === 'ended'.

foreach ($client->messages->batches->resultsStream($batch->id) as $entry) {
    if ($entry->result->type === 'succeeded') {  // or 'errored', 'canceled', 'expired'
        echo $entry->customID, ': ', $entry->result->message->stopReason, "\n";
    }
}
```

Записывайте ключ как `customID` или `custom_id`. `customId` уходит как написан, поэтому в запросе нет `custom_id`. Свойство результата называется `customID`. Результаты приходят в любом порядке, поэтому сопоставляйте их по `$entry->customID`. `resultsStream()` единственный метод результатов; `results()` не существует. У `->beta->messages->batches` те же имена, и он принимает `betas:` и в `create()`, и в `resultsStream()`.

---
