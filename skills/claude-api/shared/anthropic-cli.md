# Anthropic CLI (`ant`)

CLI `ant` даёт каждый ресурс Claude API как подкоманду shell. По сравнению с `curl`: тела запросов собираются из типизированных флагов или YAML на stdin вместо рукописного JSON, `@path` вставляет содержимое файлов в тела stdin и структурированные значения флагов, `--transform` извлекает поля путём GJSON (без `jq`), list endpoints автопагинируют (ограничьте общее число результатов через `--max-items N`; `--limit` задаёт только размер страницы сервера), и префикс `beta:` автоматически ставит правильный заголовок `anthropic-beta`.

## Когда использовать CLI vs SDK

**CLI для control plane, SDK для data plane.** Агенты и environments относительно статичные ресурсы, которые вы определяете, настраиваете и отлаживаете через `ant`: держите их как файлы в репозитории, синхронизируйте через `ant apply` (вручную или из CI), осматривайте из терминала. Сессии динамичны и управляются вашим приложением через SDK: создавайте на задачу, стримьте события, реагируйте на вызовы инструментов, интегрируйте в продукт. Оба попадают в один и тот же API; разделение про то, где живёт вызов, а не про то, что возможно.

| | Control plane -> `ant` | Data plane -> SDK |
|---|---|---|
| Ресурсы | agents, environments, skills, vaults, files | sessions, events |
| Частота | Раз на deploy / ad-hoc | Каждая задача / каждый ход |
| Живёт в | `agents/`, `environments/`, `claude-lock.json` в репозитории + CI + терминал | Код приложения |
| Типичные вызовы | `ant apply`, `list`, `retrieve`, `archive`, `--debug` | `sessions.create()`, `events.stream()`, `events.send()` |

## Установка и аутентификация

```sh
# Linux, WSL and macOS - latest release, no sudo. Run it again to upgrade; end with `sh -s X.Y.Z` to pin a version
curl -fsSL https://platform.claude.com/install/ant.sh | sh

# macOS with Homebrew
brew install anthropics/tap/ant

# Or from source (Go 1.26.11+)
go install github.com/anthropics/anthropic-cli/v2/cmd/ant@latest
```

**Auth**: CLI разрешает учётные данные в этом порядке (побеждает первое совпадение): `ANTHROPIC_API_KEY` или `--api-key-stdin`, затем `ANTHROPIC_AUTH_TOKEN` или `--auth-token-stdin`, затем профиль, названный `--profile` или `ANTHROPIC_PROFILE`, затем переменные Workload Identity Federation, затем настройки Claude Models on Google Cloud (Anthropic managed), затем настройки Claude Platform on AWS (оба ниже), затем `ANTHROPIC_FOUNDRY_API_KEY`, `ANTHROPIC_FOUNDRY_AUTH_TOKEN` или `--foundry-resource` для Microsoft Foundry (`ant` 2.6.0 или новее; один `ANTHROPIC_FOUNDRY_RESOURCE` его не выбирает), затем `ANTHROPIC_BEDROCK_REGION` или `--bedrock-region` для Amazon Bedrock (`ant` 2.15.0 или новее), затем активный или default профиль на диске. Переопределите хост через `ANTHROPIC_BASE_URL` или `--base-url`. С `ant` 2.17.0 `--profile <name>` заставляет запрос игнорировать `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN` и `ANTHROPIC_BASE_URL` и падать, если такого профиля нет или он не залогинен (если только `--api-key-stdin` или `--auth-token-stdin` не передаёт credential). С `ANTHROPIC_PROFILE` эти три переменные всё ещё побеждают. `ant beta:worker` игнорирует `--profile`. Текущие SDK следуют тому же порядку без платформенных шагов `ant`; Python до 2.0, TypeScript до 1.0 и PHP до 1.0 пробуют активный профиль до federation (TypeScript ещё и профиль `default`).

- **API key**: задайте `ANTHROPIC_API_KEY` в окружении.
- **OAuth-профиль** (нет статического ключа для управления): `ant auth login` открывает браузер, обменивает на короткоживущий token и сохраняет профиль под `$ANTHROPIC_CONFIG_DIR` (по умолчанию `~/.config/anthropic/` на Linux/macOS, `%APPDATA%\Anthropic` на Windows: `configs/<profile>.json` для настроек, `credentials/<profile>.json` для токенов). Последующие вызовы `ant` (и SDK) подхватывают его автоматически: голый клиент `Anthropic()` работает после login, но скрипты, которые читают `ANTHROPIC_API_KEY` напрямую, нет. Claude Code и Claude Agent SDK чтят то же разрешение профиля, если не задан `CLAUDE_CONFIG_DIR` и в том каталоге есть свой профиль (`claude-code-` и восемь символов). `ant auth status` показывает, какой источник credential и профиль победили (он сообщает только статус: не пишите скрипты против его кода выхода как health check); `env -u ANTHROPIC_BASE_URL ant auth logout` удаляет токены активного профиля (`--all` удаляет каждый профиль). С `ant` 2.9.0 он также их отзывает, по сохранённому `base_url` профиля или иначе по `ANTHROPIC_BASE_URL`, поэтому без `env -u` прокси или шлюз, названный там, получает токены. У PowerShell нет `env`: выполните `$env:ANTHROPIC_BASE_URL = $null; ant auth logout` в новом окне, поскольку там это очищает переменную. С включённой песочницей Bash у Claude Code вызов в песочнице не может сохранить обновлённый token, и пользователю, возможно, придётся войти снова: когда время `expires` в `ant auth status` прошло, пусть пользователь сначала наберёт `! ant models list` (`!` запускает это вне песочницы). На удалённом хосте без браузера `ant auth login --no-browser` печатает URL авторизации и принимает код обратно в терминале.
- **Неинтерактивные нагрузки** (CI, серверы, контейнеры): интерактивный login для разработки на своей машине, используйте вместо этого Workload Identity Federation (см. документацию по аутентификации через `shared/live-sources.md`).
- **Claude Platform on AWS** (нужен `ant` 1.42.0 или новее, а для `ant apply` более новый, указанный в его разделе ниже): задайте `AWS_REGION` и `ANTHROPIC_AWS_WORKSPACE_ID` или передайте `--aws-region` и `--aws-workspace-id`. Каждая команда, включая `ant apply`, тогда идёт на шлюз AWS, подписанная SigV4 чем угодно, что находит цепочка учётных данных AWS по умолчанию (`AWS_PROFILE`, SSO, ключи окружения, роль). Чтобы вместо этого использовать API key, сгенерированный в AWS Console, задайте `ANTHROPIC_AWS_API_KEY` или передайте его в `--aws-api-key-stdin`. ID workspace, `--aws-region` или AWS API key выбирают AWS; один `AWS_REGION` нет. `ant auth login` там не применяется. Снимите `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN` и `ANTHROPIC_PROFILE`, не передавайте `--profile` и не задавайте переменные federation, `ANTHROPIC_GOOGLE_CLOUD_PROJECT`, `ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID` или `ANTHROPIC_GOOGLE_CLOUD_LOCATION`, поскольку каждая из них важнее этих настроек, затем подтвердите через `ant auth status`, что AWS это активный credential. `--base-url` и `ANTHROPIC_BASE_URL` не используются (`--aws-base-url` или `ANTHROPIC_AWS_BASE_URL` переопределяет URL шлюза), и `ant beta:worker` эти настройки не читает. Детали платформы: `shared/claude-platform-on-aws.md`.
- **Claude Models on Google Cloud (Anthropic managed)**: задайте `ANTHROPIC_GOOGLE_CLOUD_PROJECT` и `ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID` или передайте `--google-cloud-project` и `--google-cloud-workspace-id`. `ant auth login` там не применяется, и другие учётные данные могут быть важнее этих настроек: следуйте `shared/google-cloud-anthropic-managed.md` -> `ant` CLI.
- **SDK не находит login или находит более старый:** на Linux и macOS с заданным `XDG_CONFIG_HOME` `ant` использует `$XDG_CONFIG_HOME/anthropic`, но Python, Java, Ruby и PHP SDK читают `~/.config/anthropic/`. На Windows PHP SDK до 1.11.0 тоже читает другую папку, чем `ant`. Промах проявляется как 401 или ошибка credential. Пусть пользователь задаст `ANTHROPIC_CONFIG_DIR` в `Config dir` из `ant auth status`.

> **Ловушка auth номер 1:** устаревший экспортированный `ANTHROPIC_API_KEY` или `ANTHROPIC_AUTH_TOKEN` переопределяет каждый профиль (с `ant` 2.17.0 все, кроме переданного через `--profile`). `ant` говорит об этом заметкой в stderr, и `ant auth status` показывает, какой источник победил. Чтобы использовать профиль, **снимите** переменную (на команду: `env -u ANTHROPIC_API_KEY -u ANTHROPIC_AUTH_TOKEN ant ...`): пустой `ANTHROPIC_API_KEY=""` всё ещё занимает свой слот приоритета и аутентифицируется пустым ключом.

**Именованные профили**: token интерактивного login привязан к одной организации и не больше чем к одному workspace, и API показывает только ресурсы, принадлежащие этому workspace. Если созданный вами агент, сессия или файл «пропал», обычная причина это token, ограниченный другим workspace, чем тот, который его создал (`ant auth status` показывает активный workspace). Работа с несколькими workspace означает один профиль на workspace:

```sh
ant auth login --profile <name>                  # creates the profile if it doesn't exist; org/workspace picker in browser
ant auth login --profile <name> --workspace-id wrkspc_01...   # bind directly, skip the picker
ant profile activate <name>                      # switch the default profile
ant --profile <name> models list                 # one-off; or: ANTHROPIC_PROFILE=<name> ant models list
ant profile list                                 # inspect
ant profile set workspace_id wrkspc_01... --profile <name>    # edit config keys (workspace_id, base_url, organization_id, ...)
```

`ant profile set` правит конфиг существующего профиля: он никогда не создаёт его и **не** перепривязывает уже выданные учётные данные; снова выполните `ant auth login` под этим профилем, чтобы выпустить token для новой цели. В текущих SDK указание `ANTHROPIC_PROFILE` на несуществующий профиль это ошибка, а не fall-through (TypeScript до 1.0 и PHP до 1.0 его пропускают). С `ant` 2.17.0 там тоже ошибка, если не задан `ANTHROPIC_API_KEY` или `ANTHROPIC_AUTH_TOKEN`. До этого `ant` пропускает профиль без заметки и не пробует активный, поэтому без ключа, token, federation или настроек платформы запрос уходит без credential. Когда правило federation нуждается в ID workspace и вы используете `ant`, задайте `workspace_id` в профиле federation и задайте `ANTHROPIC_PROFILE` в его имя: без профиля `ant` не передаёт `ANTHROPIC_WORKSPACE_ID` в обмен. Refresh-токены в конце концов жёстко истекают (они не скользят с использованием): когда ранее работавший профиль начинает падать на auth, сначала снова выполните `ant auth login`, прежде чем отлаживать что-либо ещё (на Ruby gem сначала см. `ruby/claude-api/README.md`).

**Scopes**: набор OAuth scopes профиля запрашивается при login (`--scope`) и сохраняется на профиле (`scope` также ключ конфига `profile set`; как и другие правки конфига, изменение требует свежего `ant auth login`, чтобы вступить в силу). Привилегированные scopes, например `org:admin` для endpoints администрирования организации, **не** входят в набор scopes по умолчанию. `ant auth login --profile admin --admin --base-url https://api.anthropic.com` (`ant` 1.39.0 или новее; последний флаг держит login в стороне от прокси или шлюза, названного в `ANTHROPIC_BASE_URL`) добавляет `org:admin` к scopes, которые login уже запрашивает, поэтому другие команды продолжают работать (если профиль ещё не хранит один `org:admin`); `--scope "org:admin"` заменяет их и запрашивает только этот scope, который не может вызывать Claude. Сервер выдаёт привилегированный scope, только если ваша роль его действительно имеет. Поскольку набор scopes едет на каждом token, который профиль выпускает, держите привилегированную работу на выделенном профиле (`admin` vs `default`) и делайте повседневный inference на непривилегированном, переключаясь через `--profile`/`ANTHROPIC_PROFILE`. Если `ANTHROPIC_BASE_URL` называет прокси или шлюз, не дайте привилегированному token его достичь: начинайте каждую команду на том профиле с `env -u ANTHROPIC_BASE_URL`. Существующий профиль сохраняет base URL первого login, поэтому после login также выполните `ant profile set base_url https://api.anthropic.com --profile admin`. Login, который называет профиль, также делает его активным профилем. Перед привилегированным login выполните `ant profile list`, который помечает активный профиль символом `*`. После этого выполните `ant profile activate <profile>` с помеченным профилем или с другим профилем из того списка, если ни один не был помечен или помечен был привилегированный. Только если другого профиля нет, выполните `env -u ANTHROPIC_BASE_URL ant auth logout --all`, который удаляет каждый профиль и credential, чтобы привилегированный не оставался активным. Если песочница Claude Code отказывает одной из этих команд, попросите пользователя набрать её после `!`. `ant auth status` показывает, что несёт активный token.

Чтобы передать активный credential подпроцессу или скрипту сырого HTTP:

```sh
# Bare access token - for curl's Authorization header
curl https://api.anthropic.com/v1/messages \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{"model": "claude-opus-5-6", "max_tokens": 1024, "messages": [{"role": "user", "content": "Hello"}]}'

# .env format - sets ANTHROPIC_AUTH_TOKEN (and ANTHROPIC_BASE_URL if the profile has one).
# Output is bare KEY=value (no `export`), so use `set -a` to auto-export for child processes:
set -a; eval "$(ant auth print-credentials --env)"; set +a
python my_script.py   # SDK picks up ANTHROPIC_AUTH_TOKEN
```

OAuth-токены идут на `Authorization: Bearer` (не `x-api-key:`): перевод скрипта сырого curl/httpx с API key это смена заголовка, а не обмен ключа. Пример curl в документации вызывает `/v1/messages` с этим token и без OAuth beta-заголовка. Python и TypeScript SDK добавляют `anthropic-beta: oauth-2025-04-20`, когда используют OAuth или federation token, поэтому если сырой HTTP-вызов отвечает 401, попробуйте его добавить. Token короткоживущий и не обновляется автоматически, когда передаётся через переменную окружения, поэтому для долгоживущих скриптов снова выполните `print-credentials` до истечения (`print-credentials` сам обновляет token, если нужно). Если заданы и `ANTHROPIC_API_KEY`, и `ANTHROPIC_AUTH_TOKEN`, API key побеждает token, поэтому снимите `ANTHROPIC_API_KEY` до `eval` вывода `--env`.

**Foot-gun:** `ant auth print-credentials` **без флагов** печатает весь JSON credentials, а не голый token: помещение этого в заголовок `Authorization` даёт пустой ответ или ошибку протокола HTTP/2. Для заголовков всегда используйте `--access-token` (он всегда читает именованный/активный профиль; заданный `ANTHROPIC_API_KEY` не переопределяет печать credential).

## Структура команд

```
ant <resource>[:<subresource>] <action> [flags]
```

Beta-ресурсы (agents, sessions, environments, deployments, vaults, memory stores) живут под `beta:`: CLI автоматически отправляет правильный заголовок `anthropic-beta`, поэтому не передавайте его сами, если не переопределяете через `--beta <header>`. Для self-hosted environments `ant beta:worker poll/run` и `ant beta:environments:work stats/stop` ведут и мониторят очередь работы: см. `shared/managed-agents-self-hosted-sandboxes.md`.

```sh
ant models list
ant messages create --model claude-opus-5-6 --max-tokens 1024 --message '{role: user, content: "Hello"}'
ant beta:agents retrieve --agent-id agent_01...
ant beta:sessions:events list --session-id session_01...
```

`ant --help` перечисляет ресурсы; добавьте `--help` к любой подкоманде для её флагов.

## Глобальные флаги

| Флаг | Назначение |
| --- | --- |
| `--format` | `auto` (по умолчанию: indented JSON), `json`, `jsonl`, `yaml`, `pretty`, `raw`, `explore` (интерактивный TUI). В скриптах читайте списки и потоки как `jsonl`: их форма `yaml` меняется в `ant` 2.17.0 на один YAML-список. На терминале без `--format` команды list и retrieve (и `stream` до 2.17.0) открывают `explore`, который на списках и потоках игнорирует `--transform`, `-r` и `--max-items`. На списке передайте `--format json`. Чтобы видеть события живого `stream` по мере поступления, передайте `--format yaml` без `-r`. |
| `--transform` | Путь GJSON, применяемый к ответу. На list endpoints применяется к каждому элементу, или с `--format raw` ко всей странице. |
| `-r`, `--raw-output` | Если преобразованный результат это строка, печатает её без кавычек (семантика jq). Сочетайте с `--transform` для захвата скаляра. |
| `--max-items` | Ограничивает общее число результатов с автопагинирующих list endpoints (отличается от `--limit`, который это размер страницы сервера). |
| `--format-error` / `--transform-error` | То же, что `--format`/`--transform`, применяется к ответам ошибок. `-r` также снимает кавычки со строки, выбранной через `--transform-error` (`ant` 2.7.0 или новее). |
| `--base-url` | Переопределить хост API |
| `--debug` | Печатать HTTP-запросы и ответы в stderr. `ant` редактирует только фиксированный список заголовков запроса (`Authorization`, `X-Api-Key`, `Cookie` и ещё несколько). Тела запроса и ответа (промпты, загруженные файлы, секреты vault), заголовки ответа и другие заголовки запроса (например token в `ANTHROPIC_CUSTOM_HEADERS`) печатаются целиком, поэтому проверьте вывод, прежде чем им делиться. |

## Вывод: `--transform` + `--format`

`--transform` принимает [путь GJSON](https://github.com/tidwall/gjson/blob/master/SYNTAX.md). На list endpoints он выполняется **на элемент**, не на оболочку, кроме как с `--format raw`.

```sh
ant beta:agents list --transform '{id,name,model}' --format jsonl
```

**Извлечь скаляр для shell:** сочетайте `--transform` с `-r` (`--raw-output`: печатает строки без кавычек, в стиле jq):

```sh
AGENT_ID=$(ant beta:agents create --name "My Agent" --model '{id: claude-sonnet-5-6}' \
  --transform id -r)
```

## Ввод: флаги, stdin, `@file`

**Флаги**: скалярные поля отображаются напрямую. Структурированные поля принимают relaxed-YAML синтаксис (ключи без кавычек) или строгий JSON. Повторяемые флаги собирают массивы (каждый `--tool`, `--event`, `--message` добавляет один элемент):

```sh
# a research agent needs the web; otherwise set both to false
ant beta:agents create \
  --name "Research Agent" \
  --model '{id: claude-opus-5-6}' \
  --tool '{type: agent_toolset_20260401, default_config: {permission_policy: {type: auto}}, configs: [{name: web_fetch, enabled: true}, {name: web_search, enabled: true}]}' \
  --tool '{type: custom, name: search_docs, description: Search the docs, input_schema: {type: object, properties: {query: {type: string}}}}'
```

**Stdin**: передайте полное тело JSON или YAML как heredoc, here-string (`<<<"$body"`, в bash и zsh) или `< file`, чтобы оно было готово, когда `ant` стартует. Не используйте вывод работающей команды (`cmd | ant ...`, `ant ... < <(cmd)`): `ant` проверяет stdin один раз, ждёт не больше 10 мс и вообще его не читает, если к тому моменту ничего не пришло. Затем он обычно падает с ошибкой `Required flag`, если отсутствует обязательное поле; иначе отправляет запрос без тела и не даёт предупреждения, поэтому успех не показывает, что тело пришло. Чтобы отправить вывод команды, сначала захватите его, с `&&`, чтобы `ant` не запускался, если команда не удалась: `body=$(python3 gen.py) && ant ... <<<"$body"`. Here-string может положить тело во временный файл, поэтому когда обязательное поле держит секрет (`auth` на `beta:vaults:credentials create`), используйте вместо этого `printf '%s' "$body" | ant ...`: если `ant` пропустит это тело, он остановится и ничего не отправит. Если тело может держать текст, который вы не контролируете, экранируйте ведущий `@` в его строках (`\\@` в JSON), иначе `ant` отправит названный локальный файл (см. ссылки `@file` ниже).

Тело сливается с флагами. Флаг побеждает то же верхнеуровневое скалярное или массивное поле (любой флаг **заменяет** массив stdin целиком: не добавляет). Задавайте объект, например `model` на `beta:agents create`, в теле или во флагах, не в обоих: какая сторона побеждает, может зависеть от версии `ant`. Заключите разделитель heredoc в кавычки (`<<'YAML'`), чтобы отключить раскрытие shell внутри тела:

```sh
ant beta:agents create <<'YAML'
name: Research Agent
model: claude-opus-5-6
system: |
  You are a research assistant. Cite sources for every claim.
tools:
  - type: agent_toolset_20260401
    default_config: {permission_policy: {type: auto}}
    configs:   # a research agent needs the web; otherwise set both to false
      - {name: web_fetch, enabled: true}
      - {name: web_search, enabled: true}
YAML
```

**Ссылки `@file`**: в теле stdin или структурированном значении флага строка, начинающаяся с `@`, заменяется содержимым файла, который она называет (заключите в кавычки: `system: "@./prompt.txt"`). Бинарные файлы автоматически кодируются в base64; принудительно через `@file://` (текст) или `@data://` (base64). В этих двух местах запишите литеральный ведущий `@` как `\@`, без кавычек или в одинарных кавычках. Тело stdin не может загрузить файл в некоторые nullable-строки внутри объекта, например `agent.system` на `beta:sessions create`: путь отправляется как текст. Передайте этот объект флагом вместо этого: `--agent '{type: agent_with_overrides, id: ..., system: "@./prompt.txt"}'`. На обычных скалярных флагах `@path` ненадёжен: некоторые, например `--system` на `beta:agents` и `--content` на `beta:memory-stores:memories`, отправляют его как написано. Чтобы загрузить файл в одно из тех полей, задайте поле в теле stdin вместо этого:

```sh
ant beta:agents create --name "Researcher" --model '{id: claude-sonnet-5-6}' <<'YAML'
system: "@./prompts/researcher.txt"
YAML

ant messages create --model claude-opus-5-6 --max-tokens 1024 \
  --message '{role: user, content: [
    {type: document, source: {type: base64, media_type: application/pdf, data: "@./scan.pdf"}},
    {type: text, text: "Extract the text from this scanned document."}
  ]}' \
  --transform 'content.#(type=="text").text' -r   # the first block can be thinking
```

Флаги, которые нативно принимают путь к файлу (например `--file` на `files upload`), принимают голый путь без `@`.

## Ресурсы Managed Agents под контролем версий (`ant apply`)

Это рекомендуемый поток для определения agents, environments, skills, memory stores, vaults и deployments: один файл (или каталог skill) на ресурс в репозитории, синхронизируемый через `ant apply` (нужен `ant` 2.18.0 или новее, потому что более ранние версии могут отказаться применять некоторые агенты и deployments: проверьте `ant --version`). Он печатает план, создаёт или обновляет то, что отличается, и записывает ID каждого ресурса в `claude-lock.json`. См. `shared/managed-agents-core.md` для справочника полей и страницу `ant apply` в `shared/live-sources.md` для `--force`, `--prune`, `--lock-file`, переименованных или удалённых файлов и настройки CI (написано для человека у терминала; правила ниже всё ещё применяются).

```
agents/summarizer.md          # YAML frontmatter = agent config, Markdown body = system prompt
environments/cloud.yaml       # the environment create body
skills/pr-summary/SKILL.md    # a skill is a directory with SKILL.md at its root
memory_stores/notes.yaml
vaults/team.yaml              # display_name (+ metadata) only - the container, never a credential
deployments/nightly.md        # frontmatter = deployment create body, Markdown body = the message that starts each run
claude-lock.json              # written by ant apply - commit it
```

```markdown
---
# agents/summarizer.md
name: Summarizer
model: claude-sonnet-5-6
tools:
  - type: agent_toolset_20260401
    default_config: {permission_policy: {type: auto}}
    configs:
      - {name: web_fetch, enabled: false}
      - {name: web_search, enabled: false}
---

You are a helpful assistant that writes concise summaries.
```

```yaml
# environments/cloud.yaml
name: summarizer-env
config: {type: cloud, networking: {type: limited, allow_package_managers: true}}
```

```sh
ant apply --dry-run -v agents/summarizer.md environments/cloud.yaml   # print the plan with every field, change nothing
ant apply agents/summarizer.md environments/cloud.yaml   # print the plan, then ask (y)es / (n)o / (d)etails - needs a terminal
ant apply   # later: reconcile every file claude-lock.json already tracks
```

- **Называйте файлы, которые записали; передавайте `.` или каталог только когда пользователь просит всё дерево.** Каталог обходится на любую глубину, и применяется всё, что похоже на ресурс: любой файл с верхнеуровневым `type:`, лежащий непосредственно в `agents/`, `environments/`, `memory_stores/`, `vaults/` или `deployments/`, или с именем файла, которое есть или начинается с `agent`, `environment`, `memory_store` или `deployment` (`agent.md`, `environment_staging.yaml`; вид должен быть ведущим, поэтому `staging-environment.yaml` не распознаётся), плюс любой каталог, держащий `SKILL.md`. Имя файла никогда не делает vault: вне `vaults/` файлу vault нужен `type: vault`. Плагины Claude Code, conda (`environment.yml`) и Kubernetes (`deployments/`) используют те же имена, и клонированный репозиторий может держать файлы, которые его пользователь никогда не читал.
- **Без терминала (shell кодирующего агента) `ant apply` печатает план и выходит; применяется только с `--yes`.** Если вы кодирующий агент, запускающий это для пользователя, этот флаг их одобрение, а не ваше: покажите им план dry-run и добавляйте `--yes` (или отвечайте на prompt) только когда они сказали продолжать. План также покрывает всё, что уже отслеживает `claude-lock.json`: если он создал бы или изменил что-то, чего вы не писали, или файл, которого вы не писали, лежит по пути, который вам нужен, остановитесь и спросите; никогда не добавляйте `--force` или `--prune` по собственной инициативе.
- **Ссылайтесь на другие ресурсы по пути, не по ID** (относительно файла, который их называет): `skills: [../skills/pr-summary]` на агенте; `agent: ../agents/summarizer.md` и `environment_id: ../environments/cloud.yaml` на deployment. `ant apply` также применяет всё, на что ссылаются переданные вами файлы, в порядке зависимостей, и заполняет ID. Для ресурса, которым эти файлы не управляют, запишите его ID (`agent_01...`, `env_01...`); всё остальное отправляется как написано.
- **Закоммитьте `claude-lock.json`** (первый запуск пишет его туда, где вы запускаете команду: используйте корень репозитория). Следующий запуск использует его, чтобы обновить те же ресурсы вместо создания дубликатов. Ресурс, созданный любым другим способом (Console, `ant beta:agents create`, SDK), нельзя усыновить: файл, описывающий его, создаёт второй.
- **Чтобы изменить ресурс, отредактируйте его файл и снова выполните `ant apply`** (агент получает новую версию; всё, что на него ссылается, обновляется в том же запуске). Если он отказывается от deployment, которого никто не редактировал, обновите `ant` до 2.18.0 или новее: некоторые более старые версии читают поле `async_tools` в ответе deployment как правку. С 2.18.0 он отказывается от deployment, который был поставлен на паузу или снят с паузы с последнего apply, даже если сервер поставил его на паузу после неудачного прогона. Тому apply нужен `--force`: каждый раз пусть пользователь проверит, что никто не вносил другие изменения в их ресурсы, и добавляйте флаг только когда они сказали продолжать.
- **Чтобы изменить или сбросить ключ внутри поля, например `default_config` toolset или `permission_policy` внутри него, выпишите полное значение, которое хотите, даже умолчание, а не удаляйте ключ и не пишите `{}`.** Если вы его удалите, `ant apply` может сообщить отсутствие изменения и оставить старое значение, и любой другой update того ресурса может сбросить ключ к умолчанию, не показывая это в плане. Удаление ключа `metadata` его всё же убирает.
- **CI в собственном репозитории пользователя:** запускайте из каталога, который держит `claude-lock.json` (обычно корень репозитория), и называйте каталоги ресурсов, которые есть у проекта, не `.` (обход `.` также применяет похожие файлы в других местах репозитория): `ant apply --dry-run agents environments` на pull requests, `ant apply --yes agents environments` только на push в default branch (там merge это одобрение), затем закоммитьте `claude-lock.json`.
- **Один каталог на агента тоже работает:** `agents/<agent-name>/agent.md` с `environment.yaml`, `vault.yaml` (`type: vault`) и `deployment-<name>.yaml` рядом. Файл, названный только по виду, берёт имя каталога. Полная раскладка: `shared/managed-agents-onboarding-from-url.md` §4.
- **Vaults управляются только как контейнеры.** Файл создаёт и переименовывает vault; учётные данные добавляются отдельно (`ant beta:vaults:credentials create` или SDK) и никогда не читаются и не diffятся. `vault_ids` на deployment принимает ID `vlt_...`, не пути: сначала примените vault, затем скопируйте его ID из `claude-lock.json`. Удаление vault через `--prune` архивирует его, что очищает его секреты.
- **Не управляется:** учётные данные, загруженные файлы, сессии.

**Разовое выделение** всё ещё может использовать `ant beta:agents create <<'YAML'` (см. Input выше) и `ant beta:agents update --agent-id ... --version N`; ID вы отслеживаете сами.

Запустите сессию с ID из `claude-lock.json` (каждый ключ `resources` это путь файла, как печатает план):

```sh
AGENT_ID=$(jq -r '.resources["./agents/summarizer.md"].id' claude-lock.json)
ENV_ID=$(jq -r '.resources["./environments/cloud.yaml"].id' claude-lock.json)
SID=$(ant beta:sessions create --agent "$AGENT_ID" --environment-id "$ENV_ID" --title "Task" --transform id -r)
ant beta:sessions:events send --session-id "$SID" \
  --event '{type: user.message, content: [{type: text, text: "Summarize X"}]}'
ant beta:sessions:events list --session-id "$SID" --transform 'content.0.text' -r --format json
```

Чтобы смотреть сессию живьём, откройте поток до отправки: см. «Interactive session loop» ниже.

### Присоединить терминал к сессии (`ant beta:sessions connect`)

`ant beta:sessions connect <session-id>` присоединяет ваш терминал к существующей сессии: загружает транскрипт, следует за ним живьём и позволяет вмешаться: отправить сообщение, прервать или разрешить/запретить вызов инструмента, который ждёт одобрения. Ctrl+C отсоединяет; сессия продолжает работать, и переподключение перезагружает полную историю. Только для чтения, если сессия `terminated` или архивирована.

```sh
ant beta:sessions connect sesn_011CZkZAtmR3yMPDzynEDxu7          # terminal view
ant beta:sessions connect sesn_011CZkZAtmR3yMPDzynEDxu7 --web    # Console session viewer, served locally
```

| Клавиша | Действие |
|---|---|
| Enter | Отправить ввод как `user.message` (Alt+Enter / Ctrl+J для новой строки) |
| Esc | Прервать работающего агента (`user.interrupt`) |
| Ctrl+O | Переключить деталь: вводы/результаты инструментов, использование токенов, события статуса (`--verbose` / `-v` стартует развёрнутым) |
| PgUp / PgDn | Прокрутка; прокрутка вверх ставит следование на паузу, End возобновляет |
| Ctrl+C (или Ctrl+D на пустом вводе) | Отсоединиться |

Когда вызов ждёт одобрения (`always_ask`, или `auto` без решения), строка ввода становится **Allow tool call?** с **Yes** / **No** / **No, and tell the agent why**: CLI отправляет `user.tool_confirmation`, с вашей набранной причиной как `deny_message`. В multiagent-сессиях вид терминала следует только primary thread (включая сообщения coordinator<->subagent).

`--web` отдаёт просмотрщик сессий Console с локального сервера на `127.0.0.1`, печатает URL и открывает браузер (`--no-browser`, чтобы пропустить). URL работает один раз, в течение двух минут (перезагрузка той вкладки в порядке; чтобы открыть его в другом месте, снова выполните команду). Страница говорит только с локальным процессом `ant`, который делает вызовы API, поэтому учётные данные никогда не покидают CLI; сервер работает до Ctrl+C. В отличие от вида терминала, браузерный просмотрщик следует каждому thread multiagent-сессии.

Нужен интерактивный терминал (кроме `--web`): для скриптов используйте `ant beta:sessions:events stream` / `send`, ниже.

### Интерактивный цикл сессии (stream-before-send)

`ant beta:sessions:events stream` доставляет только события, выпущенные *после* открытия потока, поэтому открывайте его **до** отправки старта, чтобы не пропустить ранние события. Используйте process substitution, чтобы держать поток на файловом дескрипторе, дайте ему момент на соединение, отправьте, затем читайте (нужен `ant` 2.14.1 или новее и `jq`):

```sh
exec {stream}< <(ant beta:sessions:events stream --session-id "$SID" \
  --transform '{type,text:content.#(type=="text").text,err:error.message}' --format jsonl)
sleep 1  # ant prints nothing when the stream connects, so an event sent too soon can still be missed

ant beta:sessions:events send --session-id "$SID" > /dev/null <<'YAML'
events:
  - type: user.message
    content:
      - type: text
        text: Summarize the repo README
YAML

while IFS= read -r -u "$stream" event; do
  case $(jq -r .type <<<"$event") in
    session.status_idle|session.status_terminated) break ;;
    session.error) printf '\n[Error: %s]\n' "$(jq -r '.err // "unknown"' <<<"$event")" ;;  # keep reading: the session may retry
    agent.message) jq -r '.text // empty' <<<"$event" ;;
  esac
done
exec {stream}<&-
```

Это работает для интерактивного исследования и демо; оно останавливается на `session.status_terminated` или первом `session.status_idle`, даже том, который ждёт вас (`stop_reason.type: requires_action`, например вызов, поставленный на паузу для одобрения: ответьте через `ant beta:sessions connect`). Для кода приложения, которому нужно реагировать на события `agent.tool_use` / `agent.custom_tool_use`, переподключаться после обрывов или дедуплицировать против `events.list`, используйте SDK: см. `shared/managed-agents-client-patterns.md`.

## Паттерны скриптов

`--transform id -r` на list endpoint выпускает один голый ID на строку: составляйте с `xargs` или используйте `--max-items N`, чтобы ограничить набор результатов без пайпа через `head`:

```sh
FIRST=$(ant beta:agents list --transform id -r --max-items 1)
ant beta:agents:versions list --agent-id "$FIRST" --transform '{version,created_at}' --format jsonl
```

Формирование ошибок зеркалит успешный путь. Метод, URL и статус идут в stderr, и так же сообщение с `ant` 2.17.0 (до этого в stdout):

```sh
ant beta:agents retrieve --agent-id bogus --transform-error error.message -r
```

Дополнение shell: `ant '@completion' {zsh|bash|fish|pwsh}` (сохраняйте кавычки: без них PowerShell считает `@completion` переменной и отбрасывает).

Для полного, всегда актуального справочника (включая флаги по endpoint) получите URL **Anthropic CLI** в `shared/live-sources.md`.
