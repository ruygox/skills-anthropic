# Files API - Go

## Files API

> **Вне beta.** Используйте `client.Files` без beta-заголовка. Нужен SDK 1.65.0 или новее. В `shared/beta-header-migration.md` сказано, как перевести старый код с `files-api-2025-04-14`.

Методы находятся под `client.Files`. Метод называется **`Upload`** (не `New`/`Create`), структура params: `FileUploadParams`. Поле `File` принимает `io.Reader`; используйте `anthropic.File()`, чтобы прикрепить имя файла и content-type для multipart-кодирования.

```go
f, _ := os.Open("./upload_me.txt")
defer f.Close()

meta, err := client.Files.Upload(ctx, anthropic.FileUploadParams{
    File: anthropic.File(f, "upload_me.txt", "text/plain"),
})
// meta.ID is the file_id to reference in subsequent message requests
```

Другие методы `Files`: `List`, `Delete`, `Download`, `GetMetadata`.

---

### Задать срок действия

`ExpiresInSeconds` задаёт, когда файл истекает: целое число секунд от 3 600 (1 час) до 7 776 000 (90 дней), считая с загрузки. Позже изменить нельзя.

```go
report, err := os.Open("report.pdf")
if err != nil {
    log.Fatal(err)
}
defer report.Close()

temporary, err := client.Files.Upload(ctx, anthropic.FileUploadParams{
    File:             anthropic.File(report, "report.pdf", "application/pdf"),
    ExpiresInSeconds: anthropic.Int(86400),
})
if err != nil {
    log.Fatal(err)
}
fmt.Println(temporary.ID, temporary.ExpiresAt)
```

`ExpiresAt` равен нулевому `time.Time` у файла без срока. Используйте `client.Files` без beta-заголовка, как здесь: запросы, которые отправляют `files-api-2025-04-14`, получают это значение обратно только если оно задано. Сообщение, которое ссылается на истёкший файл, завершается ошибкой. Срок действия не является гарантированным удалением: прежде чем опираться на него при обработке данных, прочитайте File expiration в `https://platform.claude.com/docs/en/build-with-claude/files.md`.
