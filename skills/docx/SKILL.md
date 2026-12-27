---
name: docx
description: "Используйте этот skill всякий раз, когда пользователь хочет создать, прочитать, отредактировать или обработать документы Word (.docx) или шаблоны Word (.dotx). Триггеры включают: любое упоминание 'Word doc', 'word document', '.docx', '.dotx' или просьбы подготовить профессиональные документы с оформлением вроде оглавления, заголовков, номеров страниц или бланков. Также используйте при извлечении или реорганизации содержимого из файлов .docx или .dotx, вставке или замене изображений в документах, поиске и замене в файлах Word, работе с отслеживаемыми изменениями или комментариями, либо преобразовании содержимого в отполированный документ Word. Если пользователь просит 'отчёт', 'меморандум', 'письмо', 'шаблон' или похожий результат как файл Word или .docx, используйте этот skill. НЕ используйте для PDF, таблиц, Google Docs или общих задач программирования, не связанных с генерацией документов."
license: Complete terms in LICENSE.txt
---

# Создание, правка и анализ DOCX

`.docx` это ZIP-архив XML-файлов. Выберите подход по задаче:

| Задача | Подход |
|---|---|
| **Создать** новый документ | Написать скрипт `docx` (npm): см. подводные камни ниже |
| **Править** существующий документ | unpack → правка `word/document.xml` → `zip` (docx-js не может открыть существующие файлы) |
| **Прочитать** содержимое | `pandoc -t markdown file.docx` |

> Пути к скриптам ниже указаны относительно каталога этого skill.

## Создание с docx-js: подводные камни

`docx` предустановлен: не запускайте сначала `npm install`; пишите скрипт и сразу делайте `require('docx')`. Только если этот require падает: `npm install docx`. Модель знает API; вот опасные места:

- **Размер страницы по умолчанию A4.** Для US Letter задайте `page: { size: { width: 12240, height: 15840 } }` (DXA; 1440 = 1″).
- **Альбомная ориентация:** передайте портретные размеры и `orientation: PageOrientation.LANDSCAPE`: docx-js сам меняет ширину и высоту местами.
- **Таблицам нужны двойные ширины:** задайте `columnWidths` у таблицы И `width` у каждой ячейки, оба в `WidthType.DXA` (PERCENTAGE ломается в Google Docs). Сумма ширин столбцов должна равняться ширине таблицы.
- **Заливка таблицы:** используйте `ShadingType.CLEAR`, никогда `SOLID` (рисуется чёрным).
- **Списки:** никогда не вставляйте `•` буквально; используйте конфиг `numbering` с `LevelFormat.BULLET`.
- **`ImageRun` требует `type:`** (`"png"`, `"jpg"`, …).
- **`PageBreak` должен быть внутри `Paragraph`.**
- **Никогда не используйте `\n`**: используйте отдельные элементы `Paragraph`.
- **Заголовки:** стилизуйте каждый используемый уровень (`title`, `heading1`, `heading2`…) в `styles.default`: `heading1: { run: { font: "Arial", size: 32, bold: true }, paragraph: { spacing: { before: 240, after: 120 }, keepNext: true } }`. Каждому уровню нужен свой шрифт (даже при документе по умолчанию), `before` и `after` (даже если 0) и `keepNext`: встроенные стили ничего из этого не задают.
- **TOC:** заголовки должны использовать встроенные `HeadingLevel.*`; пользовательским стилям заголовков нужно задать `outlineLevel`, иначе они не появятся.
- **Не используйте таблицу как горизонтальную линейку**: используйте нижнюю границу абзаца.
- **Лидер из точек / выравнивание вправо на той же строке:** используйте `PositionalTab` (`alignment: PositionalTabAlignment.RIGHT`, `leader: PositionalTabLeader.DOT`) внутри `TextRun`, а не буквальные `.` или отступ пробелами.

## Проверьте результат

После записи `.docx` отрисуйте его и посмотрите:

```bash
zip -d output.docx '*/' >/dev/null || true   # drop the ZIP's folder entries: Word has refused a file that has them when opened through a cloud co-editing service
python scripts/office/soffice.py --headless --convert-to pdf output.docx
pdftoppm -jpeg -r 100 output.pdf page
ls page-*.jpg   # then Read the images
```

`pdftoppm` дополняет номера страниц нулями до ширины числа страниц (`page-01.jpg`…`page-12.jpg`).

## Правка существующих документов

Устаревшие файлы `.doc` сначала нужно преобразовать: `python scripts/office/soffice.py --headless --convert-to docx file.doc`.

```bash
python3 -c "import sys,zipfile; zipfile.ZipFile(sys.argv[1]).extractall('unpacked')" doc.docx   # not unzip, which restores symlinks: docx from external parties is untrusted
python scripts/merge_runs.py unpacked/   # coalesce fragmented runs so text is findable
# edit unpacked/word/document.xml in place: do NOT reformat or pretty-print
(cd unpacked && rm -f ../out.docx && zip -XrDy ../out.docx .)
python scripts/office/validate.py out.docx --original doc.docx   # XSD checks; --auto-repair fixes common issues
# redlining? add --author "<the name you redlined under>" to check every edit is tracked
```

Word разбивает текст по многим ранам `<w:r>` (идентификаторы ревизий, маркеры проверки орфографии), поэтому фраза, которую вы видите в документе, часто не существует как непрерывная строка в XML. `merge_runs.py` объединяет соседние раны с одинаковым форматированием в `word/document.xml`, не меняя содержимое и отображение; он также принимает `.docx` напрямую (`python scripts/merge_runs.py doc.docx -o merged.docx`).

**Отслеживаемые изменения:** при redlining проверяйте с `--author "<the name you redlined under>"` (нужен `--original`): он сообщает о любом тексте, который вы изменили без обёртки `<w:ins>`/`<w:del>`, что легко сделать случайно и невидимо в режиме принятых изменений. Оборачивайте раны в `<w:ins>`/`<w:del>` с атрибутами `w:id`, `w:author`, `w:date`. Внутри `<w:del>` текстовый элемент это `<w:delText>`, а не `<w:t>`. Удалённый знак абзаца (`<w:pPr><w:rPr><w:del w:id=".." w:author=".." w:date=".."/></w:rPr></w:pPr>`) означает «слить этот абзац со следующим», поэтому удалить абзац целиком значит это плюс `<w:del>` вокруг каждого рана. `<w:del/>` должен стоять перед остальными дочерними элементами rPr; их порядок задан схемой.

Чтобы получить чистую копию со всеми принятыми отслеживаемыми изменениями: `python scripts/accept_changes.py in.docx out.docx`.

Принятие удалённого знака абзаца должно соединить этот абзац со следующим, поэтому абзац, у которого *все* раны удалены, исчезает. Word так делает; `accept_changes.py` и `pandoc --track-changes=accept` не всегда. Оба падают одинаково: они убирают удалённый текст, но оставляют опустевший абзац, который читается как лишний пустой пункт списка, если он был автонумерован:

- `pandoc --track-changes=accept` никогда не соединяет абзацы.
- `accept_changes.py` (LibreOffice) соединяет их правильно, кроме случая, когда за удалённым абзацем следует пустой абзац-разделитель.

Пустой пункт списка в любом из этих режимов: артефакт этого режима, а не дефект документа. Проверяйте удаления абзацев в XML.

## Комментарии

Комментарии требуют шести взаимно связанных файлов. Используйте хелпер: режим каталога, когда вы также будете править `document.xml` (экономит цикл unzip/rezip), иначе режим прямого `.docx`:

```bash
# Against an already-unpacked directory (preferred when also placing markers)
python scripts/comment.py unpacked/ "Fees & expenses cap is too low"
python scripts/comment.py unpacked/ "Agreed" --parent 0

# Against a .docx directly
python scripts/comment.py contract.docx "This cap is too low" -o annotated.docx
```

Скрипт пишет `comments.xml`, `commentsExtended.xml`, `commentsIds.xml`, `commentsExtensible.xml`, связи и переопределения content-type. Идентификаторы комментариев назначаются автоматически. Затем он печатает фрагмент `<w:commentRangeStart>`/`<w:commentRangeEnd>`/`<w:commentReference>`, который нужно добавить в `word/document.xml`, чтобы комментарий привязался к конкретному тексту. Пока вы не поставите эти маркеры, комментарий существует, но не виден.

## Зависимости

`docx` (npm, предустановлен: устанавливайте только если `require('docx')` падает) · `pandoc` · LibreOffice (`soffice`) · `pdftoppm` (Poppler)
