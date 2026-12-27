> **Примечание:** этот репозиторий содержит реализацию skills для Claude от Anthropic. Сведения о стандарте Agent Skills публикует проект Agent Skills.

# Skills

Skills это папки с инструкциями, скриптами и ресурсами, которые Claude загружает динамически, чтобы лучше справляться со специализированными задачами. Skills учат Claude выполнять конкретные задачи повторяемым способом: создавать документы по гайдлайнам бренда компании, анализировать данные по внутренним процессам организации или автоматизировать личные задачи.

Дополнительные материалы Anthropic:

- Что такое skills
- Как пользоваться skills в Claude
- Как создавать свои skills
- Как оснащать агентов для реальной работы с помощью Agent Skills

# Об этом репозитории

В репозитории лежат skills, которые показывают, что умеет система skills Claude. Среди них творческие приложения (искусство, музыка, дизайн), технические задачи (тестирование веб-приложений, генерация MCP-серверов) и корпоративные процессы (коммуникации, брендинг и так далее).

Каждый skill самодостаточен и лежит в своей папке с файлом `SKILL.md`, где находятся инструкции и метаданные для Claude. Просмотрите эти skills, чтобы взять идеи для своих skills или разобрать разные паттерны и подходы.

Многие skills в этом репозитории открыты (Apache 2.0). Anthropic также включила skills создания и правки документов, которые питают работу Claude с документами, в подпапках [`skills/docx`](./skills/docx), [`skills/pdf`](./skills/pdf), [`skills/pptx`](./skills/pptx) и [`skills/xlsx`](./skills/xlsx). Они тоже открыты (Apache 2.0). Anthropic опубликовала их для разработчиков как образец более сложных skills, которые реально работают в продакшен-приложении с ИИ.

## Отказ от ответственности

**Эти skills предоставляются только для демонстрации и обучения.** Часть таких возможностей может быть доступна в Claude, но реализации и поведение, которые вы получите от Claude, могут отличаться от того, что показано в этих skills. Skills нужны, чтобы показать паттерны и возможности. Всегда тщательно проверяйте skills в своей среде, прежде чем опираться на них в критичных задачах.

# Наборы skills

- [./skills](./skills): примеры skills для творчества и дизайна, разработки и техники, корпоративных коммуникаций и работы с документами
- [./spec](./spec): спецификация Agent Skills
- [./template](./template): шаблон skill

# Как попробовать в Claude Code, Claude.ai и API

## Claude Code

Этот репозиторий можно зарегистрировать как marketplace плагинов Claude Code командой в Claude Code:

```
/plugin marketplace add anthropics/skills
```

Затем, чтобы установить конкретный набор skills:

1. Выберите `Browse and install plugins`
2. Выберите `anthropic-agent-skills`
3. Выберите `document-skills` или `example-skills`
4. Выберите `Install now`

Либо установите любой из плагинов напрямую:

```
/plugin install document-skills@anthropic-agent-skills
/plugin install example-skills@anthropic-agent-skills
```

После установки плагина skill можно вызвать простым упоминанием. Например, если установлен плагин `document-skills` из marketplace, можно попросить Claude Code сделать что-то вроде: «Используй PDF skill, чтобы извлечь поля формы из `path/to/some-file.pdf`».

## Claude.ai

Эти примеры skills уже доступны на платных планах в Claude.ai.

Чтобы пользоваться любым skill из этого репозитория или загрузить свои skills, следуйте инструкции Anthropic «Как пользоваться skills в Claude».

## Claude API

Через Claude API можно пользоваться готовыми skills Anthropic и загружать свои. Подробности есть в кратком руководстве Skills API.

# Как создать простой skill

Skills создаются просто: папка с файлом `SKILL.md`, в котором есть YAML frontmatter и инструкции. За отправную точку можно взять **template-skill** в этом репозитории:

```markdown
---
name: my-skill-name
description: A clear description of what this skill does and when to use it
---

# My Skill Name

[Add your instructions here that Claude will follow when this skill is active]

## Examples
- Example usage 1
- Example usage 2

## Guidelines
- Guideline 1
- Guideline 2
```

Во frontmatter обязательны только два поля:

- `name`: уникальный идентификатор skill (строчные буквы, дефисы вместо пробелов)
- `description`: полное описание того, что skill делает и когда его использовать

Markdown ниже frontmatter содержит инструкции, примеры и правила, которым Claude будет следовать. Подробности есть в материале Anthropic «Как создавать свои skills».

# Skills партнёров

Skills хорошо учат Claude лучше пользоваться конкретным ПО. Когда у партнёров появляются сильные примеры skills, Anthropic может отметить некоторые из них здесь:

- **Notion**: Notion Skills for Claude
