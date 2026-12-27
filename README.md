# Skills Anthropic

Skills Anthropic для Claude: папки с инструкциями, скриптами и ресурсами, которые Claude загружает, когда задача подходит. Каждый skill учит выполнять одну работу повторяемым способом: собрать документ, проверить веб-приложение, написать внутреннюю коммуникацию или вызвать Claude API.

Этот репозиторий является форком skills Anthropic. Повседневная работа идёт в `ruygox/skills-anthropic`.

## Как пользоваться

1. Установите нужный набор skills.
2. Напишите задачу обычным языком. Claude сам возьмёт подходящий skill, если описание совпало с запросом.
3. Если нужно указать skill явно, назовите его: «Используй `pdf` и извлеки поля формы из `path/to/file.pdf`».

Skill срабатывает по полю `description` в `SKILL.md`. Чем точнее задача, тем увереннее выбор.

## Установка в Claude Code

Зарегистрируйте marketplace этого форка:

```
/plugin marketplace add ruygox/skills-anthropic
```

Затем установите нужные плагины:

```
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
/plugin install claude-api@anthropic-agent-skills
/plugin install academy-guide@anthropic-agent-skills
/plugin install discernment-nudge@anthropic-agent-skills
```

Можно также открыть `Browse and install plugins`, выбрать `anthropic-agent-skills` и поставить нужный набор.

## Claude.ai и Claude API

На платных планах Claude.ai часть этих skills уже доступна. Свои skills можно загрузить отдельно.

Через Claude API доступны готовые skills Anthropic и загрузка своих skills.

## Каталог skills

Имя skill ссылается на его `SKILL.md`.

### Документы

Плагин `document-skills`.

- **[docx](./skills/docx/SKILL.md)**: Создавать, читать и править документы Word `.docx` и шаблоны `.dotx`: отчёты, письма, оглавление, колонтитулы, комментарии.
- **[pdf](./skills/pdf/SKILL.md)**: Читать, собирать, объединять, разрезать и заполнять PDF, извлекать текст и таблицы, делать OCR сканов.
- **[pptx](./skills/pptx/SKILL.md)**: Создавать, читать и править презентации `.pptx` и шаблоны `.potx`.
- **[xlsx](./skills/xlsx/SKILL.md)**: Создавать, читать и править таблицы `.xlsx`, `.csv` и `.tsv`: формулы, формат, графики, очистка данных.

### Примеры

Плагин `example-skills`.

- **[algorithmic-art](./skills/algorithmic-art/SKILL.md)**: Собирать алгоритмическое искусство на p5.js с seed-случайностью и живой настройкой параметров.
- **[brand-guidelines](./skills/brand-guidelines/SKILL.md)**: Накладывать фирменные цвета и типографику Anthropic на артефакт.
- **[canvas-design](./skills/canvas-design/SKILL.md)**: Делать постеры и статичный визуал в `.png` и `.pdf`.
- **[doc-coauthoring](./skills/doc-coauthoring/SKILL.md)**: Вести совместное написание документации, предложений и спецификаций в три этапа: контекст, уточнение, проверка читателем.
- **[frontend-design](./skills/frontend-design/SKILL.md)**: Задавать визуальное направление UI: палитра, типографика, макет без шаблонного вида.
- **[internal-comms](./skills/internal-comms/SKILL.md)**: Писать внутренние коммуникации: статусы, 3P, рассылки, FAQ, инциденты, обновления проектов.
- **[mcp-builder](./skills/mcp-builder/SKILL.md)**: Собирать MCP-серверы на Python или Node/TypeScript для внешних API и сервисов.
- **[skill-creator](./skills/skill-creator/SKILL.md)**: Создавать, править, оценивать и улучшать skills, включая описание для более точного срабатывания.
- **[slack-gif-creator](./skills/slack-gif-creator/SKILL.md)**: Делать анимированные GIF под ограничения Slack.
- **[theme-factory](./skills/theme-factory/SKILL.md)**: Применять одну из 10 готовых тем или собрать новую для слайдов, документов, отчётов и лендингов.
- **[web-artifacts-builder](./skills/web-artifacts-builder/SKILL.md)**: Собирать сложные HTML-артефакты на React, Tailwind CSS и shadcn/ui.
- **[webapp-testing](./skills/webapp-testing/SKILL.md)**: Проверять локальное веб-приложение через Playwright: UI, скриншоты, логи браузера.

### Отдельные плагины

- **[claude-api](./skills/claude-api/SKILL.md)**: Справочник по Claude API и SDK: модели, цены, стриминг, tool use, агенты, кэш, миграция. Нужен при сборке приложений на Claude.
- **[academy-guide](./skills/academy-guide/SKILL.md)**: Когда пользователь учится пользоваться Claude, подобрать курс или туториал Claude Academy.
- **[discernment-nudge](./skills/discernment-nudge/SKILL.md)**: После содержательного ответа добавить 2 или 3 коротких вопроса, чтобы проверить факты, рассуждение и недостающий контекст.

## Как создать свой skill

Skill это папка с файлом `SKILL.md`. За основу можно взять [template](./template/SKILL.md).

```markdown
---
name: my-skill-name
description: Кратко: что skill делает и когда Claude должен его взять
---

# My Skill Name

Инструкции, которым Claude следует, пока skill активен.
```

Во frontmatter обязательны `name` и `description`. Имя пишется строчными буквами, пробелы заменяются дефисами. Текст ниже frontmatter содержит инструкции, примеры и правила.

Спецификация Agent Skills лежит в [`spec/agent-skills-spec.md`](./spec/agent-skills-spec.md).

## Отказ от ответственности

Эти skills нужны для демонстрации и обучения. Поведение Claude может отличаться от того, что показано здесь. Перед критичными задачами проверяйте skills в своей среде.
