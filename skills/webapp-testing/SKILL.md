---
name: webapp-testing
description: Набор инструментов для взаимодействия с локальными веб-приложениями и их тестирования с помощью Playwright. Поддерживает проверку фронтенд-функциональности, отладку поведения UI, съёмку скриншотов браузера и просмотр логов браузера.
license: Complete terms in LICENSE.txt
---

# Тестирование веб-приложений

Чтобы тестировать локальные веб-приложения, пишите нативные Python-скрипты Playwright.

**Доступные вспомогательные скрипты**:
- `scripts/with_server.py` - управляет жизненным циклом сервера (поддерживает несколько серверов)

**Всегда сначала запускайте скрипты с `--help`**, чтобы увидеть использование. НЕ читайте исходный код, пока не попробуете запустить скрипт и не обнаружите, что индивидуальное решение действительно необходимо. Эти скрипты могут быть очень большими и тем самым засорять окно контекста. Они существуют, чтобы вызывать их напрямую как чёрные ящики, а не загружать в окно контекста.

## Дерево решений: выбор подхода

```
User task → Is it static HTML?
    ├─ Yes → Read HTML file directly to identify selectors
    │         ├─ Success → Write Playwright script using selectors
    │         └─ Fails/Incomplete → Treat as dynamic (below)
    │
    └─ No (dynamic webapp) → Is the server already running?
        ├─ No → Run: python scripts/with_server.py --help
        │        Then use the helper + write simplified Playwright script
        │
        └─ Yes → Reconnaissance-then-action:
            1. Navigate and wait for networkidle
            2. Take screenshot or inspect DOM
            3. Identify selectors from rendered state
            4. Execute actions with discovered selectors
```

## Пример: использование with_server.py

Чтобы запустить сервер, сначала выполните `--help`, затем используйте хелпер:

**Один сервер:**
```bash
python scripts/with_server.py --server "npm run dev" --port 5173 -- python your_automation.py
```

**Несколько серверов (например, backend + frontend):**
```bash
python scripts/with_server.py \
  --server "cd backend && python server.py" --port 3000 \
  --server "cd frontend && npm run dev" --port 5173 \
  -- python your_automation.py
```

Чтобы создать скрипт автоматизации, включайте только логику Playwright (серверами управляет хелпер автоматически):
```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True) # Always launch chromium in headless mode
    page = browser.new_page()
    page.goto('http://localhost:5173') # Server already running and ready
    page.wait_for_load_state('networkidle') # CRITICAL: Wait for JS to execute
    # ... your automation logic
    browser.close()
```

## Паттерн «сначала разведка, потом действие»

1. **Просмотрите отрисованный DOM**:
   ```python
   page.screenshot(path='/tmp/inspect.png', full_page=True)
   content = page.content()
   page.locator('button').all()
   ```

2. **Определите селекторы** по результатам осмотра

3. **Выполните действия**, используя найденные селекторы

## Частая ошибка

❌ **Не** осматривайте DOM до ожидания `networkidle` в динамических приложениях
✅ **Нужно** дождаться `page.wait_for_load_state('networkidle')` перед осмотром

## Лучшие практики

- **Используйте встроенные скрипты как чёрные ящики**. Чтобы выполнить задачу, подумайте, может ли помочь один из скриптов в `scripts/`. Эти скрипты надёжно закрывают типичные сложные процессы, не засоряя окно контекста. Используйте `--help`, чтобы увидеть использование, затем вызывайте напрямую. 
- Используйте `sync_playwright()` для синхронных скриптов
- Всегда закрывайте браузер по завершении
- Используйте описательные селекторы: `text=`, `role=`, CSS-селекторы или ID
- Добавляйте подходящие ожидания: `page.wait_for_selector()` или `page.wait_for_timeout()`

## Справочные файлы

- **examples/** - примеры типичных паттернов:
  - `element_discovery.py` - поиск кнопок, ссылок и полей ввода на странице
  - `static_html_automation.py` - использование URL file:// для локального HTML
  - `console_logging.py` - захват логов консоли во время автоматизации
