# Files API - Ruby

> **Вне beta.** Используйте `client.files` без beta-заголовка. Нужен SDK 1.64.0 или новее. В `shared/beta-header-migration.md` сказано, как перевести старый код с `files-api-2025-04-14`.

```ruby
require "pathname"

file = client.files.upload(
  file: Anthropic::FilePart.new(Pathname("report.pdf"), content_type: "application/pdf")
)

message = client.messages.create(
  model: :"claude-opus-5-6",
  max_tokens: 16000,
  messages: [{
    role: "user",
    content: [
      { type: "document", source: { type: "file", file_id: file.id } }, # type: "image" for an image
      { type: "text", text: "Summarize this document." }
    ]
  }]
)
```

Обычная `String` загружается как содержимое файла, а не открывается как путь. Для содержимого, которое уже в памяти, используйте `Anthropic::FilePart.new(content, filename: "notes.txt", content_type: "text/plain")`.

Сохраните файл, который сгенерировал Claude, через `File.binwrite(path, client.files.download(file_id).read)`. Выбирайте `path` сами, а не берите собственное имя файла. Остальные методы: `list` (с `auto_paging_each`), `retrieve_metadata` и `delete`.
