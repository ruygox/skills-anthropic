# Files API - TypeScript

Files API загружает файлы для использования в запросах Messages API. Ссылайтесь на файлы через `file_id` в блоках содержимого, чтобы не загружать их повторно при нескольких вызовах API.

Files API вышел из beta: используйте `client.files` без beta-заголовка. Нужен SDK 0.119.0 или новее. В `shared/beta-header-migration.md` сказано, как перевести старый код с `files-api-2025-04-14`.

## Ключевые факты

- Максимальный размер файла: 500 МБ
- Общее хранилище: 1 ТБ на организацию
- Файлы хранятся до удаления или до необязательного срока действия
- Операции с файлами (загрузка, список, удаление) бесплатны; содержимое, использованное в сообщениях, тарифицируется как входные токены
- Недоступно на Amazon Bedrock или Google Vertex AI

---

## Загрузить файл

```typescript
import Anthropic, { toFile } from "@anthropic-ai/sdk";
import fs from "fs";

const client = new Anthropic();

const uploaded = await client.files.upload({
  file: await toFile(fs.createReadStream("report.pdf"), undefined, {
    type: "application/pdf",
  }),
});

console.log(`File ID: ${uploaded.id}`);
console.log(`Size: ${uploaded.size_bytes} bytes`);
```

### Задать срок действия

`expires_in_seconds` задаёт, когда файл истекает: целое число секунд от 3 600 (1 час) до 7 776 000 (90 дней), считая с загрузки. Позже изменить нельзя.

```typescript
const temporary = await client.files.upload({
  file: await toFile(fs.createReadStream("report.pdf"), undefined, {
    type: "application/pdf",
  }),
  expires_in_seconds: 86400,
});
console.log(`Expires at: ${temporary.expires_at}`);
```

`expires_at` равен `null` у файла без срока. Используйте `client.files` без beta-заголовка, как здесь: запросы, которые отправляют `files-api-2025-04-14`, получают это значение обратно только если оно задано. Сообщение, которое ссылается на истёкший файл, завершается ошибкой. Срок действия не является гарантированным удалением: прежде чем опираться на него при обработке данных, прочитайте File expiration в `https://platform.claude.com/docs/en/build-with-claude/files.md`.

---

## Использовать файл в Messages

### PDF / текстовый документ

```typescript
const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 16000,
  messages: [
    {
      role: "user",
      content: [
        { type: "text", text: "Summarize the key findings in this report." },
        {
          type: "document",
          source: { type: "file", file_id: uploaded.id },
          title: "Q4 Report",
          citations: { enabled: true },
        },
      ],
    },
  ],
});

for (const block of response.content) {
  if (block.type === "text") console.log(block.text);
}
```

---

## Управление файлами

### Список файлов

```typescript
for await (const f of client.files.list()) {
  console.log(`${f.id}: ${f.filename} (${f.size_bytes} bytes)`);
}
```

### Получить метаданные файла

```typescript
const meta = await client.files.retrieveMetadata("file_011CNha8iCJcU1wXNR6q4V8w");
console.log(meta.filename, meta.size_bytes);
```

### Удалить файл

```typescript
await client.files.delete("file_011CNha8iCJcU1wXNR6q4V8w");
```

### Скачать файл

```typescript
const response = await client.files.download("file_011CNha8iCJcU1wXNR6q4V8w");
const content = Buffer.from(await response.arrayBuffer());
await fs.promises.writeFile("output.txt", content);
```
