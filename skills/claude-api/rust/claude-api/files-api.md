# Files API - Rust

Используйте `client.files()`, без beta-заголовка.

```rust
use anthropic::Upload;
use anthropic::types::messages::{ContentBlockParam, DocumentBlockParam};

let upload = Upload::from_path("report.pdf").await?.content_type("application/pdf");
let file = client.files().upload(upload).await?;

let question = MessageParam::user([
    DocumentBlockParam::from_file_id(&file.id).into(),
    ContentBlockParam::text("Summarize this report."),
]);
let params = MessageCreateParams::new("claude-opus-5-6", [question], 16000);
println!("{}", client.messages().create(params).await?.text());
```

- Чтобы загрузить из памяти, используйте `Upload::from_bytes(bytes, "report.pdf")` с тем же вызовом `content_type()`. Чтобы сослаться на изображение, используйте `ImageBlockParam::from_file_id`.
- Чтобы сохранить файл, который создал Claude: `client.files().download(file_id).await?.save_to(path).await?`. Это перезаписывает `path`, поэтому выбирайте путь сами, а не берите собственное имя файла.
- Остальные методы: `list`, `retrieve_metadata` и `delete`.
