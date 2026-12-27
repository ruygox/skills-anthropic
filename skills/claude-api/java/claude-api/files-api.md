# Files API - Java

## Files API

> **Вне beta.** Используйте `client.files()` без beta-заголовка. Нужен SDK 2.56.0 или новее. В `shared/beta-header-migration.md` сказано, как перевести старый код с `files-api-2025-04-14`.

Методы находятся под `client.files()`. Этот пример ссылается на файл из сообщения.

```java
import com.anthropic.models.files.FileMetadata;
import com.anthropic.models.files.FileUploadParams;
import com.anthropic.models.messages.DocumentBlockParam;
import java.nio.file.Paths;

FileMetadata meta = client.files().upload(
    FileUploadParams.builder()
        .file(Paths.get("/path/to/doc.pdf"))  // or .file(InputStream) or .file(byte[])
        .build());

// Reference in a message:
DocumentBlockParam doc = DocumentBlockParam.builder()
    .fileSource(meta.id())
    .build();
```

Другие методы: `.list()`, `.delete(String fileId)`, `.download(String fileId)`, `.retrieveMetadata(String fileId)`.

### Задать срок действия

`expiresInSeconds` задаёт, когда файл истекает: целое число секунд от 3 600 (1 час) до 7 776 000 (90 дней), считая с загрузки. Позже изменить нельзя.

```java
import com.anthropic.models.files.FileMetadata;
import com.anthropic.models.files.FileUploadParams;
import java.nio.file.Paths;

FileMetadata temporary = client.files().upload(
    FileUploadParams.builder()
        .file(Paths.get("/path/to/doc.pdf"))
        .expiresInSeconds(86400L)
        .build());
System.out.println(temporary.id() + " " + temporary.expiresAt()); // an Optional
```

`expiresAt()` пуст у файла без срока. Используйте `client.files()` без beta-заголовка, как здесь: запросы, которые отправляют `files-api-2025-04-14`, получают это значение обратно только если оно задано. Сообщение, которое ссылается на истёкший файл, завершается ошибкой. Срок действия не является гарантированным удалением: прежде чем опираться на него при обработке данных, прочитайте File expiration в `https://platform.claude.com/docs/en/build-with-claude/files.md`.
