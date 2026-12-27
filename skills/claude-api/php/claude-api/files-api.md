# Files API - PHP

## Files API

> **Вне beta.** Используйте `$client->files` без beta-заголовка. Нужен SDK 0.43.0 или новее. В `shared/beta-header-migration.md` сказано, как перевести старый код с `files-api-2025-04-14`.

```php
use Anthropic\Core\FileParam;

$file = $client->files->upload(
    file: FileParam::fromResource(fopen('upload_me.txt', 'r'), contentType: 'text/plain'),
);

$message = $client->messages->create(
    model: 'claude-opus-5-6',
    maxTokens: 1024,
    messages: [['role' => 'user', 'content' => [
        ['type' => 'document', 'source' => ['type' => 'file', 'fileID' => $file->id]],
        ['type' => 'text', 'text' => 'Summarize this document.'],
    ]]],
);
```

`file:` принимает `FileParam` или строку: сырой дескриптор `fopen()` даёт `TypeError`, а обычная строка загружается как содержимое файла, а не открывается как путь. Для содержимого, которое уже в памяти, используйте `FileParam::fromString($content, 'name.txt', contentType: 'text/plain')`.

### Задать срок действия

`expiresInSeconds` задаёт, когда файл истекает: целое число секунд от 3 600 (1 час) до 7 776 000 (90 дней), считая с загрузки. Позже изменить нельзя.

```php
$temporary = $client->files->upload(
    file: FileParam::fromString($content, 'report.txt', contentType: 'text/plain'),
    expiresInSeconds: 86400,
);
echo $temporary->expiresAt?->format(DATE_ATOM), "\n";
```

`expiresAt` равен `null` у файла без срока. Используйте `$client->files` без beta-заголовка, как здесь: запросы, которые отправляют `files-api-2025-04-14`, получают это значение обратно только если оно задано. Сообщение, которое ссылается на истёкший файл, завершается ошибкой. Срок действия не является гарантированным удалением: прежде чем опираться на него при обработке данных, прочитайте File expiration в `https://platform.claude.com/docs/en/build-with-claude/files.md`.
