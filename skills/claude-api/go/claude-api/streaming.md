# Streaming - Go

## Streaming

```go
stream := client.Messages.NewStreaming(context.Background(), anthropic.MessageNewParams{
    Model:     "claude-opus-5-6",
    MaxTokens: 64000,
    Messages: []anthropic.MessageParam{
        anthropic.NewUserMessage(anthropic.NewTextBlock("Write a haiku")),
    },
})
defer stream.Close()

for stream.Next() {
    event := stream.Current()
    switch eventVariant := event.AsAny().(type) {
    case anthropic.ContentBlockDeltaEvent:
        switch deltaVariant := eventVariant.Delta.AsAny().(type) {
        case anthropic.TextDelta:
            fmt.Print(deltaVariant.Text)
        }
    }
}
if err := stream.Err(); err != nil {
    log.Fatal(err)
}
```

**Накопление итогового сообщения** (у потока нет `GetFinalMessage()`):

```go
stream := client.Messages.NewStreaming(ctx, params)
defer stream.Close()
message := anthropic.Message{}
for stream.Next() {
    if err := message.Accumulate(stream.Current()); err != nil { log.Fatal(err) }
}
if err := stream.Err(); err != nil { log.Fatal(err) }
// message.Content now has the complete response
```

**Streaming с инструментами (beta):** streaming tool runner собирает каждое сообщение и сам выполняет его вызовы инструментов. `tools` это `[]anthropic.BetaTool` (см. `tool-use.md`), а `params` это `BetaMessageNewParams`.

```go
runner := client.Beta.Messages.NewToolRunnerStreaming(tools, anthropic.BetaToolRunnerParams{BetaMessageNewParams: params, MaxIterations: 5})
for events, err := range runner.AllStreaming(ctx) {
    if err != nil { log.Fatal(err) }
    for event, err := range events {
        if err != nil { log.Fatal(err) }
        fmt.Print(event.Delta.Text) // empty unless the event is a text delta
    }
}
message := runner.LastMessage()
```

Чтобы задать `EagerInputStreaming` на инструменте runner, также положите в `params.Tools` объект `BetaToolParam` с этим полем и с `Name()`, `Description()` и `InputSchema()` инструмента. Проверяйте вход в обработчике, потому что runner не валидирует его по схеме.

---
