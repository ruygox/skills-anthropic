# Files API - Python

Files API загружает файлы для использования в запросах Messages API. Ссылайтесь на файлы через `file_id` в блоках содержимого, чтобы не загружать их повторно при нескольких вызовах API.

Files API вышел из beta: используйте `client.files` без beta-заголовка. Нужен SDK 0.124.0 или новее. В `shared/beta-header-migration.md` сказано, как перевести старый код с `files-api-2025-04-14`.

## Ключевые факты

- Максимальный размер файла: 500 МБ
- Общее хранилище: 1 ТБ на организацию
- Файлы хранятся до удаления или до необязательного срока действия
- Операции с файлами (загрузка, список, удаление) бесплатны; содержимое, использованное в сообщениях, тарифицируется как входные токены
- Недоступно на Amazon Bedrock или Google Vertex AI

---

## Загрузить файл

Аргумент `file` принимает кортеж `(filename, content, content_type)`, `pathlib.Path` (или любой `PathLike`: он читается за вас, асинхронно безопасно с `AsyncAnthropic`) или открытый бинарный файловый объект.

```python
import anthropic
from pathlib import Path

client = anthropic.Anthropic()

uploaded = client.files.upload(
    file=("report.pdf", open("report.pdf", "rb"), "application/pdf"),
)
# or: client.files.upload(file=Path("report.pdf"))
print(f"File ID: {uploaded.id}")
print(f"Size: {uploaded.size_bytes} bytes")
```

### Задать срок действия

`expires_in_seconds` задаёт, когда файл истекает: целое число секунд от 3 600 (1 час) до 7 776 000 (90 дней), считая с загрузки. Позже изменить нельзя.

```python
temporary = client.files.upload(
    file=Path("report.pdf"),
    expires_in_seconds=86400,
)
print(f"Expires at: {temporary.expires_at}")
```

`expires_at` равен `None` у файла без срока. Используйте `client.files` без beta-заголовка, как здесь: запросы, которые отправляют `files-api-2025-04-14`, получают это значение обратно только если оно задано. Сообщение, которое ссылается на истёкший файл, завершается ошибкой. Срок действия не является гарантированным удалением: прежде чем опираться на него при обработке данных, прочитайте File expiration в `https://platform.claude.com/docs/en/build-with-claude/files.md`.

---

## Использовать файл в Messages

### PDF / текстовый документ

```python
response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    messages=[{
        "role": "user",
        "content": [
            {"type": "text", "text": "Summarize the key findings in this report."},
            {
                "type": "document",
                "source": {"type": "file", "file_id": uploaded.id},
                "title": "Q4 Report",           # optional
                "citations": {"enabled": True}   # optional, enables citations
            }
        ]
    }],
)
for block in response.content:
    if block.type == "text":
        print(block.text)
```

### Изображение

```python
image_file = client.files.upload(
    file=("photo.png", open("photo.png", "rb"), "image/png"),
)

response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    messages=[{
        "role": "user",
        "content": [
            {"type": "text", "text": "What's in this image?"},
            {
                "type": "image",
                "source": {"type": "file", "file_id": image_file.id}
            }
        ]
    }],
)
```

---

## Управление файлами

### Список файлов

Итерируйте результат списка напрямую: SDK автоматически проходит все страницы. Используйте `.data` только если нужна одна первая страница.

```python
for f in client.files.list():
    print(f"{f.id}: {f.filename} ({f.size_bytes} bytes)")
```

### Получить метаданные файла

```python
file_info = client.files.retrieve_metadata("file_011CNha8iCJcU1wXNR6q4V8w")
print(f"Filename: {file_info.filename}")
print(f"MIME type: {file_info.mime_type}")
```

### Удалить файл

```python
client.files.delete("file_011CNha8iCJcU1wXNR6q4V8w")
```

### Скачать файл

Скачать можно только файлы, созданные инструментом выполнения кода или skills (файлы, загруженные пользователем, нельзя).

```python
file_content = client.files.download("file_011CNha8iCJcU1wXNR6q4V8w")
file_content.write_to_file("output.txt")
```

Чтобы вместо этого прочитать в памяти: `file_content.read()` для байтов, `file_content.text()` для текста (оба являются методами).

---

## Полный сквозной пример

Загрузите документ один раз, задайте несколько вопросов о нём:

```python
import anthropic

client = anthropic.Anthropic()

# 1. Upload once
uploaded = client.files.upload(
    file=("contract.pdf", open("contract.pdf", "rb"), "application/pdf"),
)
print(f"Uploaded: {uploaded.id}")

# 2. Ask multiple questions using the same file_id
questions = [
    "What are the key terms and conditions?",
    "What is the termination clause?",
    "Summarize the payment schedule.",
]

for question in questions:
    response = client.messages.create(
        model="claude-opus-5-6",
        max_tokens=16000,
        messages=[{
            "role": "user",
            "content": [
                {"type": "text", "text": question},
                {
                    "type": "document",
                    "source": {"type": "file", "file_id": uploaded.id}
                }
            ]
        }],
    )
    print(f"\nQ: {question}")
    text = next((b.text for b in response.content if b.type == "text"), "")
    print(f"A: {text[:200]}")

# 3. Clean up when done
client.files.delete(uploaded.id)
```
