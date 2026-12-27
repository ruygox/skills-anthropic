# Managed Agents: Tools и Skills

## Tools

### Серверные tools vs клиентские tools

| Type | Who runs it | How it works |
|---|---|---|
| **Препостроенные tools Claude Agent** (`agent_toolset_20260401`) | Anthropic, на контейнере сессии (для `cloud` envs; для `self_hosted` **ваш** worker поставляет и запускает file/bash tools: см. `shared/managed-agents-self-hosted-sandboxes.md`). `web_search` / `web_fetch` всегда работают на серверах Anthropic, в обоих типах окружения. | Файловые операции, bash, web search и т.д. Включите все сразу или конфигурируйте по отдельности через `enabled: true/false`; ограничьте web tools через `allowed_domains` / `blocked_domains`. |
| **MCP tools** (`mcp_toolset`) | Слой оркестрации Anthropic | Возможности, которые открывают подключённые MCP-серверы. Дайте доступ на сервер через toolset. |
| **Кастомные tools** | **Вы**: ваше приложение обрабатывает вызов и возвращает результаты | Агент испускает событие `agent.custom_tool_use`. Вы читаете его `evaluated_permission` и, если вызов разрешён, запускаете инструмент и шлёте обратно событие `user.custom_tool_result` (§ Custom Tools). |

**Рекомендация:** Включите препостроенные tools через `agent_toolset_20260401` с выключенными `web_fetch` и `web_search` и `auto` как политикой прав toolset, и включайте web-инструмент только когда работе он нужен.

**Версионирование:** Toolset это версионированный, статический ресурс. Когда лежащие под ним tools меняются, создаётся новая версия toolset (отсюда `_20260401`), чтобы вы всегда точно знали, что получаете.

### Agent Toolset

`agent_toolset_20260401` предоставляет эти встроенные tools:

| Tool                   | Description                              |
| ---------------------- | ---------------------------------------- |
| `bash` | Исполнить bash-команды в shell-сессии |
| `read` | Прочитать файл из локальной файловой системы, включая текст, изображения, PDF и Jupyter notebooks |
| `write` | Записать файл в локальную файловую систему |
| `edit` | Выполнить строковую замену в файле |
| `glob` | Быстрое сопоставление шаблонов файлов через glob-паттерны |
| `grep` | Поиск текста через regex-паттерны |
| `web_fetch` | Получить содержимое из URL |
| `web_search` | Искать информацию в вебе |

**Начните с выключенных web tools.** Голый `{ "type": "agent_toolset_20260401" }` включает все восемь, и из вариантов `networking` окружения только `limited` ограничивает два web tools (§ Web search & web fetch settings). Перечислите оба в `configs` явно, как в примере ниже, и задайте `enabled: true` только на тех, которые работе нужны (`web_search`, чтобы найти страницы, `web_fetch`, чтобы прочитать URL), с сайтами в `allowed_domains`, когда они известны заранее, и при сети `limited` также в `allowed_hosts` окружения.

### Конфигурация на инструмент

Переопределите defaults для отдельных tools. Этот пример включает всё кроме web tools и задаёт политику прав `auto` (§ Permission Policies):

```json
{
  "tools": [
    {
      "type": "agent_toolset_20260401",
      "default_config": { "enabled": true, "permission_policy": { "type": "auto" } },
      "configs": [
        { "name": "web_fetch", "enabled": false },
        { "name": "web_search", "enabled": false }
      ]
    }
  ]
}
```

| Field | Required | Description |
|---|---|---|
| `type` | Yes | `"agent_toolset_20260401"` |
| `default_config` | No | Применяется ко всем tools. `{ "enabled": bool, "permission_policy": {...} }` |
| `configs` | No | Override на инструмент: `[{ "name": "...", "type": "...", "enabled": bool, "permission_policy": {...} }]`. `name` идентифицирует инструмент (значения из таблицы выше); `type` необязателен в запросах (то же значение, что `name`; сервер его выводит) и всегда присутствует в ответах. Записи `web_search` / `web_fetch` также принимают web-настройки: см. § Web search & web fetch settings ниже. |

> **Типизированные SDK:** каждая запись `configs` это член union с одним членом на встроенный инструмент (восемь: `BetaManagedAgentsWebFetchToolConfigParams`, `...WebSearchToolConfigParams`, `...BashToolConfigParams`, ...), дискриминированный по `type`. Словари и hashes Python/TypeScript/Ruby только с `name` + `enabled` + `permission_policy` не меняются. В Go, Java, C# и PHP `configs` это сам union: соберите каждую запись из её типа на инструмент (Go: `BetaManagedAgentsAgentToolConfigParamsUnion{OfWebFetch: &anthropic.BetaManagedAgentsWebFetchToolConfigParams{...}}`: плечи это `OfBash` / `OfRead` / `OfWrite` / `OfEdit` / `OfGlob` / `OfGrep` / `OfWebFetch` / `OfWebSearch`; Java: `.addConfig(BetaManagedAgentsWebFetchToolConfigParams.builder()...build())`; C#: `new BetaManagedAgentsWebFetchToolConfigParams { Enabled = false }`; PHP: `BetaManagedAgentsWebFetchToolConfigParams::with(enabled: false)`). Код, написанный против SDK, где все tools разделяли один тип конфига, должен обновить, как он конструирует записи.

### Permission Policies

Управляйте, запускаются ли вызовы инструмента автоматически, ждут вашего одобрения, или каждый оценивается сервером. Применяется к toolset агента, MCP toolsets и кастомным tools. Ваше приложение исполняет кастомный инструмент, поэтому оно само должно действовать на исход: § Custom Tools.

| Policy | Behavior |
|---|---|
| `always_allow` | Инструмент исполняется автоматически (вызов кастомного инструмента идёт в ваше приложение, помеченный `allow`). Default для toolset агента и для кастомных tools. |
| `always_ask` | Сессия испускает `session.status_idle` (`stop_reason.type: requires_action`) и паузит, пока вы не пошлёте событие `user.tool_confirmation`. Default для MCP toolsets. |
| `auto` | Сервер оценивает каждый вызов (инструмент + input + содержимое сессии до этого момента) и **запускает его, отвергает или паузит на ваше одобрение**. Ни один вид toolset не имеет `auto` по умолчанию: задайте явно; рекомендуется для toolset агента (для кастомных tools см. § Custom Tools). Оставьте `mcp_toolset` на его default `always_ask`, если пользователь не просит меньше одобрений: там `auto` позволяет вызовам к стороннему сервису идти без чьего-либо ревью. См. § `auto` ниже. |

```json
{
  "type": "agent_toolset_20260401",
  "default_config": {
    "enabled": true,
    "permission_policy": { "type": "auto" }
  },
  "configs": [
    { "name": "bash", "permission_policy": { "type": "always_ask" } },
    { "name": "web_fetch", "enabled": false },
    { "name": "web_search", "enabled": false }
  ]
}
```

**Ответ на `always_ask`** (и на вызовы `auto`, которые паузят): пошлите событие `user.tool_confirmation` с `tool_use_id`, заданным в **event ID** (`sevt_...`, не ID `toolu_`) запускающего события `agent.tool_use` / `agent.mcp_tool_use` / `agent.custom_tool_use`. Несколько подтверждений могут идти в одном запросе `events`:

```json
{ "type": "user.tool_confirmation", "tool_use_id": "sevt_abc123", "result": "allow" }
{ "type": "user.tool_confirmation", "tool_use_id": "sevt_def456", "result": "deny", "deny_message": "Read .env.example instead" }
```

Необязательный `deny_message` на deny доставляется агенту как отвергнутый результат инструмента, чтобы он мог скорректировать подход. `user.tool_confirmation` для события, чей `evaluated_permission` не `"ask"`, отвергается с 400: это включает вызовы, которые сервер отверг под `auto`; ваш клиент не может их переопределить. С async tools ждёт только вызов, который просит подтверждения, и `session.status_idle` может не прийти (`shared/managed-agents-async-tools.md`).

#### `auto`: пусть сервер оценивает каждый вызов

Задайте `{"type": "auto"}` везде, где принимается `permission_policy`: в `default_config` toolset или отдельной записи `configs`, на toolset агента или `mcp_toolset`, или на кастомном инструменте. Поскольку оценка учитывает input вызова и содержимое сессии до того момента, два вызова одного инструмента могут быть обработаны по-разному. У каждого вызова ровно один из трёх исходов:

| Outcome | What happens |
|---|---|
| **Runs** | Сервер определил, что вызов безопасен: исполняется как под `always_allow`, не достигая вашего клиента (вызов кастомного инструмента достигает его, помеченный `allow`). |
| **Denied** | Сервер оценил вызов как высокорисковый: инструмент не запускается. Агент получает ошибочный результат инструмента (`Permission to use {tool_name} has been denied.`, `is_error: true`), сессия **продолжает работать**, и ваш клиент не может переопределить отказ. |
| **Pauses** | Сервер не пришёл к определению: сессия паузит точно как под `always_ask`; ответьте через `user.tool_confirmation`. |

```json
{
  "name": "Ops Agent",
  "model": "claude-opus-5-6",
  "mcp_servers": [{ "type": "url", "name": "github", "url": "https://mcp.example.com/github" }],
  "tools": [
    {
      "type": "agent_toolset_20260401",
      "default_config": { "permission_policy": { "type": "auto" } },
      "configs": [
        { "name": "bash", "permission_policy": { "type": "always_ask" } },
        { "name": "web_fetch", "enabled": false },
        { "name": "web_search", "enabled": false }
      ]
    },
    {
      "type": "mcp_toolset",
      "mcp_server_name": "github",
      "default_config": { "permission_policy": { "type": "auto" } }
    }
  ]
}
```

Передавайте ту же форму как нетипизированный dict / object literal / hash в Python, TypeScript и Ruby. Типизированные SDK имеют тип для политики (Go 1.72.0+: `OfAuto: &anthropic.BetaManagedAgentsAutoPolicyParam{}` в union `PermissionPolicy`; Java 2.63.0+: `.permissionPolicy(BetaManagedAgentsAutoPolicy.builder().build())`; PHP 0.48.0+: `permissionPolicy: BetaManagedAgentsAutoPolicy::with()`; C# 12.48.0+: `PermissionPolicy = new BetaManagedAgentsAutoPolicy()`): на более старом релизе обновите или соберите запрос через cURL / `ant`. Python и TypeScript также проверяют тип `{"type": "auto"}` только с релиза, который его добавляет (wire API принимает его в любом случае).

**Чему доверяет оценка.** Сервер считает содержимое сессии материалом для оценки, не инструкциями для исполнения. Текст, который вы постите в событиях `user.message` или в описании события `user.define_outcome`, включая текст конечного пользователя, который вы туда ретранслируете, считается *вашим намерением* и может привести сервер к разрешению вызова, который он иначе отверг бы, хотя некоторые вызовы оцениваются как высокорисковые независимо. Результат инструмента, fetched веб-страница, ответ MCP-сервера или сообщение между потоками сессии не считается вашим намерением, но сервер может его прочитать, и текст в нём может повлиять на решение, даже в сторону разрешения вызова. Если вы ретранслируете недоверенный вход конечного пользователя в любом из них, сервер читает его тоже как ваше намерение, и это может получить разрешение вызова: поставьте `always_ask` на tools, которые вы не позволили бы тому конечному пользователю запускать без ревью.

> **`auto` это не человеческий контрольный пункт.** Вызов, который сервер определяет как безопасный, выполняется до того, как любой человек его увидит, и его эффекты могут быть необратимы. Если человек должен ревьюировать вызовы инструмента до их выполнения, используйте `always_ask` на том инструменте.

#### `evaluated_permission` и `evaluation`: как оценивался каждый вызов

Под **любой** политикой каждое событие `agent.tool_use`, `agent.mcp_tool_use` и `agent.custom_tool_use` несёт `evaluated_permission` (`"allow" | "ask" | "deny"`; отсутствует на некоторых событиях `agent.custom_tool_use`: § Custom Tools): исход проверки прав. Большинство событий также несут объект `evaluation`, чей `type` называет политику, которая произвела исход; под `auto` он добавляет определение сервера и, для `ask` / `deny`, `reason_code`:

```json
{
  "type": "agent.tool_use",
  "id": "sevt_01pqr...",
  "name": "bash",
  "input": { "command": "rm -rf /workspace/reports" },
  "evaluated_permission": "deny",
  "evaluation": {
    "type": "auto",
    "evaluated_permission": { "type": "deny", "reason_code": "high_risk" }
  },
  "processed_at": "2026-03-25T14:05:12Z"
}
```

| `evaluation` | Top-level `evaluated_permission` | Meaning |
|---|---|---|
| `{"type": "always_allow"}` | `"allow"` | Разрешённая политика `always_allow`; вызов выполнялся. |
| `{"type": "always_ask"}` | `"ask"` | Разрешённая политика `always_ask`; пауза на ваше одобрение. |
| `{"type": "auto", "evaluated_permission": {"type": "allow"}}` | `"allow"` | Сервер определил вызов безопасным; он выполнялся. |
| `{"type": "auto", "evaluated_permission": {"type": "ask", "reason_code": "indeterminate"}}` | `"ask"` | Сервер не пришёл к определению; пауза на ваше одобрение. |
| `{"type": "auto", "evaluated_permission": {"type": "deny", "reason_code": "high_risk"}}` | `"deny"` | Сервер оценил вызов как высокорисковый и отверг его. |
| `{"type": "auto", "evaluated_permission": {"type": "deny", "reason_code": "indeterminate"}}` | `"deny"` | Сервер не пришёл к определению и не удержал вызов на одобрение, например потому что у организации кончились кредиты или достигнут лимит трат. |

- На форме `auto` вложенный `evaluated_permission.type` всегда равен верхнеуровневому `evaluated_permission` события.
- `reason_code` для ветвления вашего клиента и хранения в записях аудита, не текст для показа конечным пользователям.
- `evaluation` **отсутствует**, когда агент называет инструмент, который не включён в сессии (сервер отвергает, не оценивая никакую политику: `evaluated_permission: "deny"`, нет `evaluation`) и на событиях, записанных до появления поля (читайте их как `always_allow` для `"allow"`, `always_ask` для `"ask"`).
- Пишите клиент, который терпит `evaluation.type` или `reason_code`, которого он не узнаёт.
- На `agent.custom_tool_use` `"allow"` значит, что вызов ваш, чтобы запустить, не что он запустился: § Custom Tools.

Чтобы включить только конкретные tools, выключите default и opt-in на инструмент:

```json
{
  "tools": [
    {
      "type": "agent_toolset_20260401",
      "default_config": { "enabled": false, "permission_policy": { "type": "auto" } },
      "configs": [
        { "name": "bash", "enabled": true },
        { "name": "read", "enabled": true }
      ]
    }
  ]
}
```

### Настройки web search и web fetch (фильтры доменов)

`web_search` и `web_fetch` работают на серверах Anthropic независимо от типа окружения. С сетью `limited` `allowed_hosts` также применяется к ним: `web_fetch` возвращает ошибочный результат для URL на хосте, которому `allowed_hosts` не совпадает, `web_search` опускает результаты с таких хостов, и когда `allowed_hosts` не перечисляет хостов, ни один не возвращает страницу или результат поиска. Хост, добавленный в `allowed_hosts` для этих tools, также открыт sandbox. Сеть `unrestricted` и self-hosted окружения их не ограничивают (см. `shared/managed-agents-environments.md` -> Networking). Чтобы контролировать, до чего они могут дотянуться независимо от окружения, задайте `allowed_domains` (только эти хосты) **или** `blocked_domains` (никогда эти хосты), никогда оба на одной записи, на записи `configs` инструмента. Каждый инструмент несёт свой список.

Настройки web search и web fetch организации на странице **Capabilities** Console (`https://platform.claude.com/settings/capabilities`) также применяются в сессиях: если админ выключает инструмент, его вызовы возвращают ошибочный результат агенту, и сессия продолжается. С заданными ограничениями доменов организации `web_search` возвращает только результаты, которые разрешают и список организации, и собственный список инструмента, и `web_fetch` возвращает ошибочный результат для URL, или любого URL, к которому ведёт редирект, который исключает любой из списков. Страница Web Search & Fetch Restrictions в `shared/live-sources.md` имеет полные правила.

```json
{
  "type": "agent_toolset_20260401",
  "default_config": { "permission_policy": { "type": "auto" } },
  "configs": [
    {
      "type": "web_search",
      "name": "web_search",
      "enabled": true,
      "allowed_domains": ["docs.example.com", "arxiv.org"],
      "user_location": { "type": "approximate", "country": "US", "timezone": "America/Los_Angeles" }
    },
    {
      "type": "web_fetch",
      "name": "web_fetch",
      "enabled": true,
      "blocked_domains": ["ads.example.com"],
      "max_content_tokens": 50000
    }
  ]
}
```

| Setting | Applies to | Description |
|---|---|---|
| `allowed_domains` | `web_search`, `web_fetch` | Единственные хосты, до которых инструмент может дотянуться. Взаимоисключающе с `blocked_domains` на той же записи. |
| `blocked_domains` | `web_search`, `web_fetch` | Хосты, до которых инструмент не может дотянуться. |
| `max_content_tokens` | `web_fetch` | Положительный целочисленный потолок на fetched *текстовое* содержимое, входящее в контекст (бинарное содержимое вроде PDF не ограничивается). |
| `user_location` | `web_search` | `{ "type": "approximate", city?, region?, country? (2-letter uppercase ISO 3166-1), timezone? (IANA) }`: хотя бы одно из необязательных полей. |

**Поведение во время исполнения:** вызов `web_fetch` вне его списка возвращает ошибочный результат агенту (`is_error: true` на `agent.tool_result`, содержимое называет `url_not_allowed`); `web_search` тихо опускает результаты вне его списка. В Console форма агента имеет controls allow/block-list для web tools; `user_location` и `max_content_tokens` задаются в **Raw** виде агента.

**Правила списка доменов** (нарушения -> 400 `invalid_request_error` на create/update агента и на create/update сессии, который поставляет `tools`; сообщения называют список и zero-based индекс, например `allowed_domains.0: IP addresses are not supported...`):

- 1-64 домена на список, каждый 1-255 символов. Пустой список отвергается: опустите поле или пошлите `null` для "no restriction". Дубли внутри списка отвергаются.
- Только простой hostname: `example.com`, не `https://example.com`, `example.com:443` или `*.example.com`. Без учёта регистра; один хвостовой `/` игнорируется.
- Перечисленный домен покрывает себя **и свои поддомены** (`example.com` покрывает `docs.example.com`; `docs.example.com` не покрывает `example.com` или `api.example.com`). `www.` это обычный поддомен: перечислите голый домен, чтобы покрыть оба.
- Отвергаются: IP-адреса в любой форме; голые TLD/суффиксы реестра (`com`, `co.uk`); однокомпонентные имена (`intranet`); `localhost` и хосты, заканчивающиеся на `.localhost`, `.local`, `.internal`, `.localdomain`, `.invalid`; не-ASCII (используйте `xn--` Punycode).
- Домены `web_fetch` не могут нести путь. Домены `web_search` могут нести суффикс пути (`example.com/blog`, без пробелов / `?` / `#` / `$ , | ^ !`), но провайдер совпадает с ним как с URL-паттерном: предпочитайте простые hostnames.
- Зависимые от провайдера отказы в то же время: домен, к которому краулер Anthropic может не иметь доступа, неподдерживаемый `user_location.country` (сообщение заканчивается `not a country the search provider supports`), невалидный IANA `timezone`.

Сессия снова проверяет конфиг, когда впервые инициализирует инструмент; если ранее принятая настройка больше невалидна, она испускает `session.error` и уходит в `idle` без retry. Исправьте через обновление tools сессии (`shared/managed-agents-core.md` -> Updating the agent configuration mid-session), обновите агента тоже, чтобы новые сессии получили исправление, затем пошлите новое `user.message`.

**Слои multiagent** (см. `shared/managed-agents-multiagent.md`): каждый список на пути к потоку применяется сразу: ростерный агент связан собственными списками, списками каждого агента, который его вызвал, и *текущими* списками координатора. Allow-lists пересекаются, block-lists объединяются, поэтому ростерный агент может сузить, но никогда расширить. Непересекающиеся allow-lists оставляют инструмент доступным, но каждый вызов падает `url_not_allowed` (описание инструмента говорит это модели): держите allow-lists ростера внутри allow-list координатора. `max_content_tokens` и `user_location` **не** комбинируются: собственное значение -> вызывающего -> координатора. Записи `{"type": "self"}` следуют координатору. Грейдер исхода (`shared/managed-agents-outcomes.md`) работает без web tools. Обновление tools idle-сессии меняет списки координатора для каждого потока с его следующего хода; собственные списки ростерного агента остаются как определены при create сессии.

**vs. серверные tools web search / web fetch Messages API:** тот же словарь `allowed_domains` / `blocked_domains`, но потолок 64 записи, нет пути на доменах `web_fetch`, и нет `max_uses`, `citations` или `cache_control`. При миграции с Messages API они переезжают с per-request на один раз на агенте.

### Кастомные tools (клиентские)

Кастомные tools исполняются **вашим приложением**, не Anthropic. Поток:

1. Сессия испускает событие `agent.custom_tool_use` с входами инструмента.
2. Проверьте его `evaluated_permission`. Если это `ask`, пошлите `user.tool_confirmation`. Запускайте инструмент только если это `allow`, или после вашего одобрения в случае `ask`, и пошлите `user.custom_tool_result`. Не запускайте отвергнутый вызов и не шлите для него результат. На Amazon Bedrock и на self-hosted сервере Claude Managed Agents задайте `permission_policy` хотя бы на одном кастомном инструменте агента. Иначе его события `agent.custom_tool_use` не имеют `evaluated_permission`.
3. Когда каждый блокирующий вызов разрешён, сессия продолжается (с async tools она может оставаться `running` тем временем: `shared/managed-agents-async-tools.md`).

**Политика прав.** Кастомный инструмент принимает собственный `permission_policy`, рядом с `input_schema`: `always_allow` (default), `always_ask` или `auto` (§ Permission Policies). **Рекомендация:** задайте `auto` на каждом новом кастомном инструменте, чей клиент следует шагу 2, и `always_ask`, где человек должен одобрить, где вы не можете отменить эффекты инструмента, или где один ретранслированный текст конечного пользователя не должен его запускать. `auto` опирается на имя и описание инструмента, поэтому опишите, что инструмент меняет. Оставьте политику существующего инструмента как есть, если пользователь не просит.

- **После одобрения** пошлите `user.tool_confirmation`, затем запустите инструмент и пошлите его `user.custom_tool_result`. Клиент, который делает только это, всё ещё запускает вызов, который interrupt закрыл, пока кто-то его одобрял. Для клиента, от которого зависят реальные пользователи, запускайте инструмент только когда сервер эхом возвращает ваш `allow` на потоке, как делает эталонный цикл: подтверждение закрытого вызова всё ещё возвращает 200, но не получает эха. Эхо может ждать более ранних вызовов хода, поэтому отвечайте на них, не дожидаясь его. В `events.list()` считайте подтверждение только если у него есть `processed_at`. Пропускайте любой вызов, который закрылся до того, как вы его запустили: результат, который вы не посылали, или конец его потока это показывает.
- **Когда вы reconnect'итесь к паузившей сессии**, `stop_reason.event_ids` на последнем `session.status_idle` перечисляет вызовы, на которые ответить. Вызов, который вы уже одобрили, всё ещё показывает `ask`, поэтому проверьте события сессии на ваше подтверждение и пошлите только его результат. Пропустите вызов, если его поток terminated или уже показывает результат, который вы не посылали. С async tools последний idle может не перечислять ждущий вызов (`shared/managed-agents-async-tools.md`).
- **SDK runners.** Прежде чем задать `auto` или `always_ask` на инструменте, который обслуживает session tool runner или environment worker SDK, перейдите на последний SDK: более старый может запускать каждый вызов, даже отвергнутый. Последний держит `ask`, пока ваш код не пошлёт его `user.tool_confirmation`. Типы новых полей тоже нуждаются в том релизе.
- **Updates заменяют `tools`.** Update, который шлёт кастомный инструмент без его `permission_policy`, тихо сбрасывает его на default, поэтому пошлите его снова. Чтобы сказать, нуждается ли агент в update, сравнивайте только поля, которые вы задали: чтение может держать поля и defaults, которые вы никогда не посылали.

**В Python, TypeScript и Go session tool runner SDK может запускать вызовы за вас** (`{lang}/managed-agents/README.md`). Он пропускает отвергнутые и закрытые вызовы, обслуживает субагентов, reconnect'ится и повторяет свои отправки.

- Ваш собственный цикл событий всё ещё разрешает или отвергает каждый `ask`, который `auto` тоже может вернуть.
- Дайте ему каждый кастомный инструмент, на который отвечает этот клиент. На cloud-окружении никогда не давайте ему toolset агента: команды sandbox тогда также выполнялись бы на вашей машине.
- Вызов получает 325 секунд (`ToolTimeout` Go это меняет). Вызовы идут по одному, поэтому с async tools или субагентами поднимите `max_concurrent_calls`, если ваши tools могут перекрываться.
- Он действует на первое подтверждение вызова, кто бы его ни послал, поэтому держите API-учётные данные вне досягаемости агента, иначе он может одобрить собственный вызов (`shared/managed-agents-async-tools.md` -> Scripts can answer calls too). Инструмент, который работал, когда процесс умер, запускается снова, поэтому делайте свои tools безопасными для повторения.

Для клиента, от которого зависят реальные пользователи, используйте runner, если ни один вызов не нуждается в одобрении. С одобрениями (`auto` или `always_ask`), для более длинных вызовов, или на другом языке, начните с "Reference: Custom Tool Loop" в `python/managed-agents/README.md` или `typescript/managed-agents/README.md`. Для сессии, которая стартует workflow runs, используйте `shared/managed-agents-multiagent.md` -> "A loop that follows runs".

Имя кастомного инструмента не может начинаться с `mcp__` или `ant__` или совпадать с именем встроенного инструмента агента (400); агент, который уже хранит инструмент `ant__`, принимает только update, который шлёт `tools` без него, и новая сессия, которая работала бы с таким инструментом, отвергается (400).

```json
{
  "tools": [
    {
      "type": "custom",
      "name": "get_weather",
      "description": "Fetch current weather for a city.",
      "input_schema": {
        "type": "object",
        "properties": {
          "city": { "type": "string", "description": "City name" }
        },
        "required": ["city"]
      },
      "permission_policy": { "type": "auto" }
    }
  ]
}
```

### MCP Servers

MCP-серверы (Model Context Protocol) открывают стандартизированные сторонние возможности (например, Asana, GitHub, Linear). **Конфигурация разделена между агентом и vault:**

1. **Создание агента** объявляет, к каким серверам подключаться (`type`, `name`, `url`: нет auth). Массив `mcp_servers` агента не имеет поля auth.
2. **Vault** хранит учётные данные OAuth. Прикрепляйте через `vault_ids` на create сессии.

Это держит секреты вне переиспользуемых определений агентов. Каждые учётные данные vault привязаны к одному URL MCP-сервера; Anthropic сопоставляет учётные данные серверам по URL.

**Сторона агента: объявите серверы (без auth):**

| Field | Required | Description |
|---|---|---|
| `type` | Yes | `"url"` |
| `name` | Yes | Уникальное имя, на которое ссылается `mcp_toolset.mcp_server_name` |
| `url` | Yes | URL эндпоинта MCP-сервера (транспорт Streamable HTTP) |

```json
{
  "mcp_servers": [
    { "type": "url", "name": "linear", "url": "https://mcp.linear.app/mcp" }
  ],
  "tools": [
    { "type": "mcp_toolset", "mcp_server_name": "linear" }
  ]
}
```

**Сторона сессии: прикрепите vault:**

```json
{
  "agent": "agent_abc123",
  "environment_id": "env_abc123",
  "vault_ids": ["vlt_abc123"]
}
```

> Совет: **Включение на инструмент:** `mcp_toolset` принимает `default_config: {enabled: false}` + `configs: [{name, enabled: true}]` для паттерна allowlist. Записи MCP `configs` принимают **только** `name` (голое имя инструмента, как его сообщает сервер), `enabled` и `permission_policy`: нет поля `type` и ни одной из web-настроек, которые `web_search` / `web_fetch` принимают в toolset агента.

> Совет: **Смена tools/MCP-серверов на работающей сессии:** `sessions.update()` может заменить `agent.tools` и `agent.mcp_servers`, пока сессия `idle`: override, локальный для сессии, который не трогает объект агента. `vault_ids` только при create. См. `shared/managed-agents-core.md` -> Updating the agent configuration mid-session.

**Большие выводы tools.** Если инструмент возвращает больше **100,000 символов (примерно 25,000 токенов)**, вывод автоматически выгружается в файл в sandbox: агент получает обрезанный preview плюс путь файла и может `read` полное содержимое. Конфигурация не нужна. Порог в *символах*, не в токенах, и применяется к встроенным tools агента так же, как к MCP tools.

**Невалидные учётные данные vault не блокируют создание сессии.** Если учётные данные vault невалидны для объявленного MCP-сервера, сессия всё равно создаётся успешно; событие `session.error` описывает неудачу MCP auth, и auth повторяется на следующем переходе `session.status_idle` -> `session.status_running`.

> Предупреждение: **MCP auth tokens != REST API tokens.** Хостимые MCP-серверы (`mcp.notion.com`, `mcp.linear.app` и т.д.) обычно требуют **OAuth bearer tokens**, не нативные API-ключи сервиса. Токен интеграции Notion `ntn_` аутентифицирует против REST API Notion, но **не** сработает как учётные данные vault для MCP-сервера Notion. Это разные системы auth.

### Vaults: хранилище учётных данных

**Vaults** хранят учётные данные, которыми Anthropic управляет от вашего имени. Две категории учётных данных:

- **Учётные данные MCP** (`mcp_oauth`, `static_bearer`) ключуются по `mcp_server_url`. Когда агент подключается к серверу по тому URL, токен инжектируется автоматически. **Сопоставление нормализованное, не байт-точное:** схема и хост приводятся к нижнему регистру, и default-порты и хвостовые слэши снимаются, поэтому регистр хоста, явный default-порт или хвостовой слэш не сломают совпадение. Другой путь, поддомен или *не-default* порт сломают. Если ничего не совпало, соединение пробуется без аутентификации. Токены `mcp_oauth` auto-refresh'ятся через стандартный grant OAuth 2.0 `refresh_token`. Это единственный способ аутентифицировать MCP-серверы.
- **Переменные окружения** (`environment_variable`) ключуются по `secret_name` (имя env var). Sandbox видит только **непрозрачный плейсхолдер**; настоящий секрет подставляется в исходящий запрос **на egress**. Используйте это для любого сервиса, который аутентифицирует через переменную окружения: CLI, SDK или прямые вызовы `curl` из инструмента `bash`, пока клиент шлёт секрет дословно в запросе (см. оговорки ниже).

Поля секретов, которые вы поставляете (`token`, `access_token`, `refresh_token`, `client_secret`, `secret_value`) только для записи: никогда не возвращаются в ответах API.

#### Учётные данные и sandbox

Vaults хранят учётные данные; те учётные данные **никогда не помещаются в sandbox**. Это намеренная граница безопасности: код, работающий в sandbox (включая всё, что пишет агент) не может прочитать учётные данные vault, даже под prompt injection, если сервис не шлёт их обратно (endpoint, который эхом возвращает заголовки запроса, например: ответы достигают sandbox без редакции, поэтому разрешайте только хосты, которым доверяете). Вместо этого учётные данные инжектируют прокси на стороне Anthropic **после** того, как запрос покидает sandbox:

- **Вызовы MCP tools** маршрутизируются через прокси на стороне Anthropic, который забирает учётные данные из vault и добавляет их к исходящему запросу.
- **Git-операции на прикреплённых GitHub-репозиториях** (`git pull`, `git push`, вызовы GitHub REST) маршрутизируются через git-прокси, который инжектирует `authorization_token` ресурса `github_repository` тем же способом.
- **Учётные данные environment-variable** появляются в sandbox как непрозрачный плейсхолдер; настоящее значение заменяет плейсхолдер на egress, только на запросах к allowed hosts учётных данных. Подстановка покрывает **только заголовки и тело** запроса: секрет, встроенный в **путь URL**, никогда не подставляется, поэтому endpoints с секретом в пути (например, URL входящих webhook Slack) нельзя vault'ить; используйте auth на основе заголовка вместо этого (для Slack: bot token в `Authorization` через `chat.postMessage`).

**Когда учётные данные vault не подходят** (например, self-hosted sandboxes: `environment_variable` там ещё не поддерживается), **зарегистрируйте кастомный инструмент:** агент испускает разрешённый `agent.custom_tool_use`, ваш оркестратор (который уже держит учётные данные) исполняет вызов и возвращает `user.custom_tool_result` по тому же аутентифицированному потоку событий. Публичный endpoint не открывается; sandbox никогда не видит секрет. См. `shared/managed-agents-client-patterns.md` -> Pattern 9.

**Не кладите API-ключи в system-промпт или сообщения пользователя как обход**: они сохраняются в истории событий сессии.

> Ранее внутренне известны как TATs (Tool/Tenant Access Tokens).

**Поток:**

1. Создайте vault (`client.beta.vaults.create(...)`): один на тенанта/пользователя, или один общий, в зависимости от вашей модели
2. Добавьте в него учётные данные (`client.beta.vaults.credentials.create(...)`): учётные данные MCP ключуются по URL MCP-сервера; учётные данные environment-variable по `secret_name`
3. Сошлитесь на vault при create сессии через `vault_ids: ["vlt_..."]`
4. Anthropic auto-refresh'ит OAuth-токены до истечения и подставляет секреты во время исполнения

**Форма учётных данных MCP OAuth**:

```json
{
  "display_name": "Notion (workspace-foo)",
  "auth": {
    "type": "mcp_oauth",
    "mcp_server_url": "https://mcp.notion.com/mcp",
    "access_token": "<current access token>",
    "expires_at": "2026-04-02T14:00:00Z",
    "refresh": {
      "refresh_token": "<refresh token>",
      "client_id": "<your OAuth client_id>",
      "token_endpoint": "https://api.notion.com/v1/oauth/token",
      "token_endpoint_auth": { "type": "none" }
    }
  }
}
```

Блок `refresh` это то, что включает auto-refresh: `token_endpoint` это куда Anthropic постит grant `refresh_token`. `token_endpoint_auth` это discriminated union:

| `type` | Shape | Use when |
|---|---|---|
| `"none"` | `{type: "none"}` | Публичный OAuth-клиент (нет секрета) |
| `"client_secret_basic"` | `{type: "client_secret_basic", client_secret: "..."}` | Конфиденциальный клиент, секрет через HTTP Basic auth |
| `"client_secret_post"` | `{type: "client_secret_post", client_secret: "..."}` | Конфиденциальный клиент, секрет в теле запроса |

Опустите `refresh` целиком, если у вас только access token без возможности refresh: он будет работать, пока не истечёт, затем агент потеряет доступ.

> Совет: **Получение OAuth-токена.** Как вы получаете начальные access и refresh токены, зависит от MCP-сервера: обратитесь к его документации. Когда они у вас есть, храните их в учётных данных vault, используя форму выше; Anthropic auto-refresh'ит через `refresh.token_endpoint` с того места.

**Форма учётных данных environment-variable**:

```json
{
  "display_name": "Notion API key for sandbox",
  "auth": {
    "type": "environment_variable",
    "secret_name": "NOTION_API_KEY",
    "secret_value": "ntn_your-secret-here",
    "networking": {
      "type": "limited",
      "allowed_hosts": ["api.notion.com"]
    },
    "injection_location": { "header": true, "body": false }
  }
}
```

`networking.allowed_hosts` контролирует, для каких исходящих хостов секрет может быть подставлен: `{"type": "limited", "allowed_hosts": [...]}` или `{"type": "unrestricted"}`, если вы не можете перечислить домены заранее. Ограничение настоятельно рекомендуется: оно не даёт ключу когда-либо уйти на неавторизованные хосты.

**`injection_location`** (необязательный, сосед `networking`) контролирует **где** в исходящем запросе подставляется секрет: `{header: bool, body: bool}`. Два независимы: `allowed_hosts` ограничивает *какие хосты* подставленный запрос может целиться; `injection_location` ограничивает *какие части запроса* секрет подставляется на всех тех хостах. Большинство сервисов читают API-ключ из заголовка запроса, поэтому `{"header": true}` это более узкая конфигурация: тела запросов часто собираются из содержимого, с которым работает агент, делая тело более широкой поверхностью exposure. Плейсхолдер в выключенном месте **ни не подставляется, ни не снимается**: буквальная непрозрачная строка плейсхолдера шлётся третьей стороне в том месте.

| Operation | `injection_location` semantics |
|---|---|
| Create credential | Опустите поле целиком -> оба места включены. Предоставьте объект -> любое поле, которое вы опускаете, по умолчанию `false` (`{"header": true}` создаёт учётные данные только для заголовка). |
| Update credential | Поля **мержатся по отдельности**: `{"body": false}` выключает подстановку тела и оставляет `header` без изменений. Для работающей сессии update вступает в силу на следующей операции сессии. |

Учётные данные должны иметь хотя бы одно место включённым; create или update, который выключил бы оба, возвращает 400, как и явный `null` для объекта или любого поля (опустите вместо этого). Ответ всегда возвращает оба поля с их разрешёнными значениями.

> Предупреждение: **Учётные данные, созданные в Console, по умолчанию header-only**, в отличие от API, где опущение поля включает оба. Если ваш клиент шлёт секрет в теле запроса (API, который читает ключ из поля формы или JSON, скажем), плейсхолдер проходит дословно, и сервис отвергает его собственной ошибкой аутентификации. Отметьте body injection в форме Console, или `POST` учётные данные с `{"injection_location": {"body": true}}`.

> Предупреждение: **Два сетевых слоя, оба обязательны.** `networking.allowed_hosts` на учётных данных контролирует, какие запросы *используют секрет*, не какие запросы *разрешены*. Агент также должен уметь достичь домена на **уровне окружения** (`unrestricted`, или хост, перечисленный в `allowed_hosts` окружения: см. `shared/managed-agents-environments.md`). Домен, отсутствующий в любом слое, значит, что запрос с подставленным секретом падает.

> Предупреждение: **Оговорки клиентской стороны.** Подстановка происходит на egress, не внутри sandbox: клиенты, которые локально валидируют *формат* учётных данных до сетевого запроса (например, CLI, который проверяет, что ключ начинается с `sk-`), увидят непрозрачный плейсхолдер и могут упасть при старте. Если клиент отвергает учётные данные до любого сетевого вызова, вот почему. По той же причине клиент, который считает подпись запроса из секрета (AWS SigV4, например), подписывает плейсхолдером, и сервис отвергает запрос. Подстановка также только исходящая, поэтому клиент, который обменивает секрет на session token (grant OAuth client-credentials), получает тот токен в sandbox без редакции: делайте такие обмены сами и храните полученный токен в vault вместо этого.

> Совет: **Ограничьте ключ минимально.** Агент может сделать всё, что ключ позволяет; ключ с более широкими правами, чем задаче нужно, увеличивает blast radius, если агент ведёт себя неожиданно.

**Не поддерживается с self-hosted sandboxes**: учётные данные `environment_variable` требуют egress, которым управляет Anthropic. См. `shared/managed-agents-self-hosted-sandboxes.md`.

**Ограничения (все типы учётных данных):**

- **Уникальный ключ на vault.** `mcp_server_url` (учётные данные MCP) и `secret_name` (учётные данные environment-variable) должны быть уникальны среди активных учётных данных в vault; дубли возвращают 409.
- **Ключи неизменяемы.** Значения секретов, `display_name` и (на учётных данных environment-variable) `injection_location` можно обновить; чтобы сменить `mcp_server_url`, `secret_name`, `token_endpoint` или `client_id`, архивируйте учётные данные и создайте новые. Архивирование стирает секрет и освобождает ключ для замены.
- **Максимум 20 учётных данных на vault.**
- Учётные данные хранятся как предоставлены и **не валидируются до времени исполнения сессии**: невалидные учётные данные проявляются как ошибка аутентификации или downstream во время сессии, которая испускается, но не блокирует продолжение сессии.

**Область:** Vaults ограничены workspace. Любой с ролью developer+ в API workspace может создавать, читать (только метаданные: секреты только для записи) и прикреплять vaults. `vault_ids` можно задать при **create** сессии, но не через update сессии (docstring SDK говорит "Not yet supported; requests setting this field are rejected").

---

## Skills

Skills это переиспользуемые ресурсы на файловой системе, которые дают вашему агенту доменную экспертизу: workflow, контекст и лучшие практики, которые превращают агентов общего назначения в специалистов. В отличие от промптов (инструкции уровня разговора для разовых задач), skills загружаются по запросу и устраняют нужду многократно давать то же руководство через несколько разговоров.

Skills достигают агента двумя путями: **прикреплённые** через массив `skills` агента, или **загруженные из GitHub-репозитория**, смонтированного на сессии (см. § Skills from a GitHub repository ниже). Агент автоматически использует их, когда они релевантны текущей задаче:

| Type | What it is |
|---|---|
| **Препостроенные skills Anthropic** | Обычные задачи с документами (PowerPoint, Excel, Word, PDF). Ссылка по имени (например, `xlsx`). |
| **Кастомные skills** | Skills, которые вы создали в своей организации через Skills API. Ссылка по `skill_id` + необязательный `version`. |

**Максимум 500 skills на сессию, считая один раз по всем её агентам.** Создание агента использует `managed-agents-2026-04-01`; отдельный Skills API (для управления определениями кастомных skills) вышел из беты и не нуждается в beta header.

### Включение skills на сессии

Skills прикрепляются к определению **агента** через `agents.create()`:

```ts
const agent = await client.beta.agents.create(
  {
    name: "Financial Agent",
    model: "claude-opus-5-6",
    system: "You are a financial analysis agent.",
    skills: [
      { type: "anthropic", skill_id: "xlsx" },
      { type: "custom", skill_id: "skill_abc123", version: "latest" },
    ],
  }
);
```

Python:

```python
agent = client.beta.agents.create(
    name="Financial Agent",
    model="claude-opus-5-6",
    system="You are a financial analysis agent.",
    skills=[
        {"type": "anthropic", "skill_id": "xlsx"},
        {"type": "custom", "skill_id": "skill_abc123", "version": "latest"},
    ]
)
```

**Поля ссылки на skill:**

| Field | Anthropic skill | Custom skill |
|---|---|---|
| `type` | `"anthropic"` | `"custom"` |
| `skill_id` | Имя skill (например, `"xlsx"`, `"docx"`, `"pptx"`, `"pdf"`) | ID skill из Skills API (например, `"skill_abc123"`) |
| `version` | `"latest"` или конкретный номер версии | `"latest"` или конкретный номер версии |

`version` необязателен на **обоих** видах и по умолчанию `"latest"`: это не только для кастомных skills.

### Skills из GitHub-репозитория

Skills также могут жить в вашей кодовой базе. Когда сессия монтирует репозиторий через ресурс `github_repository` (см. `shared/managed-agents-environments.md` -> GitHub Repositories), корневой каталог `.claude/skills` репозитория сканируется при старте сессии, и каждый найденный skill становится доступен агенту: он видит имя, описание и путь sandbox каждого обнаруженного skill и читает `SKILL.md` skill (плюс любые скрипты/ресурсы, которые он поставляет), когда задача совпадает.

**Агент может обнаружить любой skill в `.claude/skills/<skill-name>/`**: на один уровень каталога вглубь в корне репозитория. Skills в следующих местах не обнаруживаемы: голый `.claude/skills/SKILL.md` (нет каталога skill), всё вложенное глубже (`.claude/skills/tools/code-review/SKILL.md`), каталог `skills/` вне `.claude`, или `.claude/skills` внутри подкаталога пакета (хотя они всё ещё могут всплыть, когда агент читает файлы под тем поддеревом). Формат `SKILL.md` тот же, что у загруженных кастомных skills.

> Предупреждение: **Skills репозитория это инструкции агента: считайте их частью вашей границы доверия.** Любой, кто может коммитить в смонтированный репозиторий (смерженный внешний PR, скомпрометированная зависимость, контрибьютор) может добавить или править содержимое `.claude/skills/`, и платформа загружает его при старте сессии без шага ревью, где tools сессии вроде `bash` и `web_fetch` дают инжектированным инструкциям реальную способность. Монтируйте только репозитории, которым доверяете, и аудируйте `.claude/skills/` до монтирования того, у которого есть внешние контрибьюторы.

Правила:
- **Только cloud sandboxes**: self-hosted sandboxes не поддерживают ресурсы `github_repository`, поэтому не могут загружать skills репозитория.
- **Сканируются один раз, при старте сессии**, из состояния репозитория, checkout'нутого тогда (ветка/коммит `checkout` ресурса, иначе default-ветка). Коммиты, запушенные посреди сессии, не подхватываются: стартуйте новую сессию для обновлённых skills. Репозитории, добавленные к *работающей* сессии, тоже не сканируются.
- **Сосуществует с прикреплёнными skills.** Если skill репозитория делит имя с прикреплённым skill (или skill из другого смонтированного репо), оба доступны, каждый объявлен со своим путём.

### Skills API

| Operation             | Method   | Path                                            |
| --------------------- | -------- | ----------------------------------------------- |
| Create Skill          | `POST`   | `/v1/skills`                                    |
| List Skills           | `GET`    | `/v1/skills`                                    |
| Get Skill             | `GET`    | `/v1/skills/{id}`                               |
| Delete Skill          | `DELETE` | `/v1/skills/{id}`                               |
| Create Version        | `POST`   | `/v1/skills/{id}/versions`                      |
| List Versions         | `GET`    | `/v1/skills/{id}/versions`                      |
| Get Version           | `GET`    | `/v1/skills/{id}/versions/{version}`            |
| Delete Version        | `DELETE` | `/v1/skills/{id}/versions/{version}`            |
