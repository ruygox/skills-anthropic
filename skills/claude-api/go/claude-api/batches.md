# Message Batches API - Go

Batches API (`POST /v1/messages/batches`) обрабатывает запросы Messages API асинхронно по 50% стандартных цен.

## Ключевые факты

- До 100 000 запросов или 256 МБ на один batch
- Большинство batch завершаются в течение 1 часа; максимум 24 часа
- Результаты доступны 29 дней после создания
- Большинство возможностей Messages API работают (vision, tools, caching и т.д.); batch-запрос не может задать `stream`, `speed`, `fallbacks` или `max_tokens: 0`, а также использовать async-инструменты (инструмент wait или `status` на `tool_result`)
- Каждый метод сервиса принимает структуру params после ID batch, даже если она пустая: `Get(ctx, id, anthropic.MessageBatchGetParams{})`
- Результаты приходят в любом порядке: сопоставляйте по `CustomID`, никогда по позиции

---

## Создать Batch

`Params` каждого запроса это `MessageBatchNewParamsRequestParams`, а не `MessageNewParams`; большинство полей совпадают.

```go
batch, err := client.Messages.Batches.New(ctx, anthropic.MessageBatchNewParams{
    Requests: []anthropic.MessageBatchNewParamsRequest{
        {
            CustomID: "request-1",
            Params: anthropic.MessageBatchNewParamsRequestParams{
                Model:     "claude-opus-5-6",
                MaxTokens: 16000,
                Messages: []anthropic.MessageParam{
                    anthropic.NewUserMessage(anthropic.NewTextBlock("Summarize climate change impacts")),
                },
            },
        },
    },
})
if err != nil {
    log.Fatal(err)
}
fmt.Println(batch.ID, batch.ProcessingStatus)
```

---

## Опрашивать до завершения

```go
for {
    batch, err = client.Messages.Batches.Get(ctx, batch.ID, anthropic.MessageBatchGetParams{})
    if err != nil {
        log.Fatal(err)
    }
    if batch.ProcessingStatus == anthropic.MessageBatchProcessingStatusEnded {
        break
    }
    fmt.Println("processing:", batch.RequestCounts.Processing)
    time.Sleep(60 * time.Second)
}
```

---

## Получить результаты

```go
stream := client.Messages.Batches.ResultsStreaming(ctx, batch.ID, anthropic.MessageBatchResultsParams{})
defer stream.Close()
for stream.Next() {
    result := stream.Current()
    switch r := result.Result.AsAny().(type) {
    case anthropic.MessageBatchSucceededResult:
        for _, block := range r.Message.Content {
            if text, ok := block.AsAny().(anthropic.TextBlock); ok {
                fmt.Printf("[%s] %s\n", result.CustomID, text.Text)
            }
        }
    case anthropic.MessageBatchErroredResult:
        // r.Error.Error is the API error; "invalid_request_error" means fix the request before resubmitting.
        fmt.Printf("[%s] %s: %s\n", result.CustomID, r.Error.Error.Type, r.Error.Error.Message)
    case anthropic.MessageBatchCanceledResult:
        fmt.Printf("[%s] canceled\n", result.CustomID)
    case anthropic.MessageBatchExpiredResult:
        fmt.Printf("[%s] expired - resubmit\n", result.CustomID)
    }
}
if err := stream.Err(); err != nil {
    log.Fatal(err)
}
```

---

## Отменить и получить список

```go
canceled, err := client.Messages.Batches.Cancel(ctx, batch.ID, anthropic.MessageBatchCancelParams{})
if err != nil {
    log.Fatal(err)
}
fmt.Println(canceled.ProcessingStatus) // "canceling"

iter := client.Messages.Batches.ListAutoPaging(ctx, anthropic.MessageBatchListParams{Limit: anthropic.Int(20)})
for iter.Next() {
    fmt.Println(iter.Current().ID)
}
if err := iter.Err(); err != nil {
    log.Fatal(err)
}
```

---

## Beta-возможности в Batch

Batch, которому нужна beta-возможность, идёт через `client.Beta.Messages.Batches` с `Beta`-близнецом каждого типа выше: `BetaMessageBatchNewParams` (он несёт `Betas`), `BetaMessageBatchNewParamsRequest`, `BetaMessageBatchNewParamsRequestParams` (его `Messages` это `BetaMessageParam`), `BetaMessageBatchGetParams`, `BetaMessageBatchResultsParams` и `BetaMessageBatchSucceededResult`. Например, `Betas: []anthropic.AnthropicBeta{"output-300k-2026-03-24"}` поднимает потолок `max_tokens` до 300 000 для batch на поддерживаемых моделях (не Claude Opus 5.6 и не Claude Sonnet 5.6).
