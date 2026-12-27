# Files API - C#

## Files API

> **Вне beta.** Используйте `client.Files` без beta-заголовка. Нужен SDK 12.41.0 или новее. В `shared/beta-header-migration.md` сказано, как перевести старый код с `files-api-2025-04-14`.

Файлы находятся под `client.Files` (пространство имён `Anthropic.Models.Files`). `BinaryContent` неявно преобразуется из `Stream` и `byte[]`; соберите его сами, как ниже, чтобы задать имя файла и content type.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using Anthropic;
using Anthropic.Core;
using Anthropic.Models.Files;
using Anthropic.Models.Messages;

AnthropicClient client = new();

FileMetadata meta = await client.Files.Upload(new FileUploadParams
{
    File = new BinaryContent
    {
        Stream = File.OpenRead("doc.pdf"),
        FileName = "doc.pdf",
        ContentType = new("application/pdf"),
    },
});

var message = await client.Messages.Create(new MessageCreateParams
{
    Model = "claude-opus-5-6",
    MaxTokens = 1024,
    Messages =
    [
        new UserMessageParam
        {
            Content = new List<ContentBlockParam>
            {
                new DocumentBlockParam { Source = new FileDocumentSource { FileID = meta.ID } },
                new TextBlockParam { Text = "Summarize this document." },
            },
        },
    ],
});
Console.WriteLine(message.ID);
```

`Download` возвращает `HttpResponse`: читайте его через `ReadAsStream()` или `ReadAsString()`.

```csharp
using System.IO;
using Anthropic;

AnthropicClient client = new();

using var download = await client.Files.Download("file_011CNha8iCJcU1wXNR6q4V8w");
await using Stream body = await download.ReadAsStream();
await using FileStream target = File.Create("output.csv");
await body.CopyToAsync(target);
```

### Задать срок действия

`ExpiresInSeconds` задаёт, когда файл истекает: целое число секунд от 3 600 (1 час) до 7 776 000 (90 дней), считая с загрузки. Позже изменить нельзя.

```csharp
using System;
using System.IO;
using Anthropic;
using Anthropic.Core;
using Anthropic.Models.Files;

AnthropicClient client = new();

FileMetadata temporary = await client.Files.Upload(new FileUploadParams
{
    File = new BinaryContent
    {
        Stream = File.OpenRead("doc.pdf"),
        FileName = "doc.pdf",
        ContentType = new("application/pdf"),
    },
    ExpiresInSeconds = 86400,
});
Console.WriteLine($"{temporary.ID} {temporary.ExpiresAt}");
```

`ExpiresAt` равен `null` у файла без срока. Используйте `client.Files` без beta-заголовка, как здесь: запросы, которые отправляют `files-api-2025-04-14`, получают это значение обратно только если оно задано. Сообщение, которое ссылается на истёкший файл, завершается ошибкой. Срок действия не является гарантированным удалением: прежде чем опираться на него при обработке данных, прочитайте File expiration в `https://platform.claude.com/docs/en/build-with-claude/files.md`.

---
