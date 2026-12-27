# Streaming - Ruby

## Streaming

```ruby
stream = client.messages.stream(
  model: :"claude-opus-5-6",
  max_tokens: 64000,
  messages: [{ role: "user", content: "Write a haiku" }]
)

stream.text.each { |text| print(text) }

message = stream.accumulated_message  # waits for the end of the stream
puts message.usage.output_tokens      # final usage
```

`client.messages.stream` это способ стримить: `client.messages.create(..., stream: true)` бросает `ArgumentError`. С beta-возможностями вызывайте `client.beta.messages.stream(..., betas: [...])`, у него те же помощники. Вызывайте `stream.text` до `stream.accumulated_message`: после того как поток потреблён, `stream.text` ничего не выдаёт.

### Вход инструмента

На новом потоке, созданном с `tools:`, `stream.each` выдаёт сырые события плюс вспомогательные события. Вход инструмента приходит фрагментами, а накопленное сообщение держит его уже разобранным:

```ruby
stream.each do |event|
  print(event.partial_json) if event.is_a?(Anthropic::Streaming::InputJsonEvent)
end

stream.accumulated_message.content.each do |block|
  puts block.input if block.type == :tool_use
end
```

---
