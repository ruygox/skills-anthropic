# Streaming - C#

## Streaming

SDK собирает итоговый `Message` (содержимое, входы инструментов, stop reason, usage), поэтому не собирайте его из дельт. Если нужно только это, достаточно `await client.Messages.CreateStreaming(parameters).Aggregate()`. Чтобы обрабатывать и события, собирайте их по мере чтения (`BetaMessageContentAggregator` для `client.Beta.Messages`). Выберите один вариант: каждый проход по потоку отправляет новый запрос.

```csharp
using Anthropic;
using Anthropic.Helpers;
using Anthropic.Models.Messages;

var parameters = new MessageCreateParams
{
    Model = "claude-opus-5-6",
    MaxTokens = 64000,
    Messages = [new UserMessageParam { Content = "Write a haiku" }]
};

var aggregator = new MessageContentAggregator();
await foreach (RawMessageStreamEvent streamEvent in client.Messages.CreateStreaming(parameters).CollectAsync(aggregator))
{
    if (streamEvent.TryPickContentBlockDelta(out var delta) &&
        delta.Delta.TryPickText(out var text))
    {
        Console.Write(text.Text);
    }
}
Message message = aggregator.Message();
```

**Методы TryPick у `RawMessageStreamEvent`** (в именах опущен префикс `Message`/`Raw`): `TryPickStart`, `TryPickDelta`, `TryPickStop`, `TryPickContentBlockStart`, `TryPickContentBlockDelta`, `TryPickContentBlockStop`. Метода `TryPickMessageStop` нет: используйте `TryPickStop`.

---
