# Managed Agents: environments и ресурсы

## Environments

Создание сессии требует `environment_id`. Environments это **переиспользуемые шаблоны конфигурации** для запуска контейнеров на инфраструктуре Anthropic: вы можете создать разные environments для разных сценариев (например визуализация данных vs веб-разработка, с разными наборами пакетов). Anthropic берёт на себя масштабирование, жизненный цикл контейнера и оркестрацию работы.

### Сеть

| Политика сети | Описание |
| ---------------- | ------------------------------------------------------------- |
| `unrestricted` | Полный исходящий доступ (кроме общего safety blocklist) |
| `limited` | Deny-by-default; opt in через `allowed_hosts` / `allow_package_managers` / `allow_mcp_servers` |

```json
{
  "networking": {
    "type": "limited",
    "allow_package_managers": true,
    "allow_mcp_servers": true,
    "allowed_hosts": ["api.example.com"]
  }
}
```

Все три поля `limited` необязательны. `allow_package_managers` (по умолчанию `false`) разрешает PyPI/npm/etc.; `allow_mcp_servers` (по умолчанию `false`) разрешает настроенные endpoints MCP-серверов агента, не перечисляя их в `allowed_hosts`. В `allowed_hosts` голое имя хоста совпадает точно с этим хостом: `example.com` не совпадает с `www.example.com`. `*.example.com` совпадает с каждым поддоменом `example.com`, но не с самим `example.com`.

**Оговорка MCP:** при сети `limited` либо задайте `allow_mcp_servers: true`, либо добавьте домен каждого MCP-сервера в `allowed_hosts`. Иначе создание сессии для агента, который объявляет эти серверы, не удастся с 400, называющим заблокированные хосты.

**Оговорка пакетов:** при сети `limited` `packages` требует `allow_package_managers: true`; иначе запрос не удастся с 400. Перечисления реестра в `allowed_hosts` недостаточно.

**При сети `limited` `allowed_hosts` также применяется к `web_search` / `web_fetch`**, которые работают на серверах Anthropic. Вызов `web_fetch` для URL на хосте, который `allowed_hosts` не совпадает, возвращает агенту результат-ошибку, а `web_search` опускает результаты с хостов, которые он не совпадает; `allow_package_managers` и `allow_mcp_servers` не добавляют хостов для этих инструментов. Когда `allowed_hosts` не перечисляет хостов, ни один вызов `web_fetch` или `web_search` не возвращает страницу или результат поиска. Хост, который вы добавляете в `allowed_hosts` для этих инструментов, также открыт для песочницы. Сеть `unrestricted` и self-hosted environments эти инструменты не ограничивают. Выключайте их (`enabled: false`), если задаче не нужна сеть; когда нужна, перечислите сайты в `allowed_hosts` и также в `allowed_domains` инструмента (или задайте `blocked_domains`, чтобы закрыть некоторые). `enabled` и два списка доменов идут в запись `configs` инструмента в agent toolset: см. `shared/managed-agents-tools.md` § Agent Toolset и § Web search & web fetch settings.

### Создание environment

SDK автоматически добавляет `managed-agents-2026-04-01`. TypeScript:

```ts
const env = await client.beta.environments.create({
  name: "my_env",
  config: {
    type: "cloud",
    networking: { type: "limited", allow_package_managers: true, allow_mcp_servers: true },
  },
});
```

### Self-hosted sandboxes

Чтобы выполнять инструменты на **вашей собственной инфраструктуре** вместо инфраструктуры Anthropic, задайте `config: {type: "self_hosted"}`: цикл агента остаётся на стороне Anthropic, но `bash` / операции с файлами / код выполняются в контейнере, которым вы управляете через outbound-polling worker. Блок `networking` не применяется (исходящий трафик контролируете вы). Монтирование ресурсов (`file`, `github_repository`) и memory stores ведут себя иначе: см. `shared/managed-agents-self-hosted-sandboxes.md` для worker, учётных данных и сравнения cloud vs self-hosted.

### CRUD environment

| Операция | Метод | Путь | Заметки |
| ---------------- | -------- | ------------------------------------------ | ----- |
| Create | `POST` | `/v1/environments` | |
| List | `GET` | `/v1/environments` | Постранично (`limit`, `page`) |
| Get | `GET` | `/v1/environments/{id}` | |
| Update | `POST` | `/v1/environments/{id}` | Изменения применяются только к **новым** контейнерам; существующие сессии сохраняют исходную конфигурацию |
| Delete | `DELETE` | `/v1/environments/{id}` | Возвращает 204. |
| Archive | `POST` | `/v1/environments/{id}/archive` | Делает его **только для чтения**; существующие сессии продолжаются, новые сессии не могут на него ссылаться. Unarchive нет: терминальное состояние. |

---

## Resources

Прикрепляйте файлы, репозитории GitHub и memory stores к сессии. Ресурсы разрешаются во время создания сессии, поэтому плохой `file_id` или недостижимый репозиторий проявляется на вызове create, а не посередине прогона. Создание сессии **не** само по себе начинает работу и не выделяет песочницу: без `initial_events` сессия только регистрируется, и песочница поднимается, когда сессия впервые в ней нуждается (см. `shared/managed-agents-core.md` -> Seeding a session with `initial_events`). Макс. **999 файловых ресурсов** на сессию. Поддерживается несколько репозиториев GitHub на сессию. Для ресурсов `type: "memory_store"` (постоянная память между сессиями, макс. 8 на сессию) см. `shared/managed-agents-memory.md`.

### Загрузка файлов (вход: хост -> агент)

Сначала загрузите файл через Files API, затем сошлитесь на него по `file_id` (и необязательно `mount_path`):

```ts
// 1. Upload
const file = await client.beta.files.upload({
  file: fs.createReadStream("data.csv"),
});

// 2. Attach as a session resource
const session = await client.beta.sessions.create({
  agent: agent.id,
  environment_id: envId,
  resources: [
    { type: "file", file_id: file.id, mount_path: "/data.csv" }
  ],
});
```

**`mount_path` файла корнится под `/mnt/session/uploads/`:** `mount_path: "/data.csv"` кладёт файл в `/mnt/session/uploads/data.csv`, а не в `/data.csv`.

`mount_path` необязателен; когда задан, должен быть абсолютным. Без него файл попадает в `/mnt/session/uploads/<file_id>`. Промпт, который указывает агенту на файл, должен использовать полный путь `/mnt/session/uploads/...`. Родительские каталоги создаются автоматически. Рабочий каталог агента по умолчанию `/workspace`. Файлы монтируются только для чтения: агент пишет изменённые версии по новым путям.

### Выходы сессии (выход: агент -> хост)

Агент может писать файлы в `/mnt/session/outputs/` во время сессии. Они автоматически захватываются Files API и могут быть перечислены и скачаны после:

```ts
// After the turn completes, list output files scoped to this session:
for await (const f of client.beta.files.list({
  scope_id: session.id,
  betas: ["managed-agents-2026-04-01"],
})) {
  if (!f.downloadable) continue; // the list also holds the files you mounted
  console.log(f.filename, f.size_bytes);
  const resp = await client.beta.files.download(f.id);
  const text = await resp.text();
}
```

**Требования:**
- У self-hosted sandbox нет `/mnt/session/outputs/`, и его worker не загружает deliverables. Там назовите выходной каталог под рабочим каталогом в system prompt агента (полным путём) и соберите файлы сами.
- Инструмент `write` (или `bash`) должен быть включён, чтобы агент мог создавать выходные файлы.
- `files.list` / `files.download` в области сессии захватывают выходы, записанные в `/mnt/session/outputs/`.
- Параметр фильтра это **`scope_id`** (REST query param `?scope_id=<session_id>`). Фильтрация по `scope_id` требует заголовок `managed-agents-2026-04-01`, который `client.beta.files` не добавляет, поэтому явно передайте `betas: ["managed-agents-2026-04-01"]` (на сыром HTTP отправьте `anthropic-beta: managed-agents-2026-04-01`); вызов list использует пространство имён `beta` files только чтобы передать этот заголовок, а upload и download также работают на `client.files`. Требует `@anthropic-ai/sdk` >= 0.88.0 / `anthropic` (Python) >= 0.92.0: более старые версии не типизируют `scope_id`. В CLI `ant` используйте `ant beta:files list --scope-id <session_id> --beta managed-agents-2026-04-01`.
- Передавайте ID сессии, возвращённый `sessions.create()`, дословно (например `sesn_011CZx...`): API проверяет префикс.
- Есть небольшая задержка индексации (~1-3 с) между `session.status_idle` и появлением выходных файлов в `files.list`. Повторите один или два раза, если пусто.

> **Запасной путь, когда фильтрация `scope_id` недоступна** (старый SDK или endpoint возвращает ошибку): отправьте follow-up `user.message`, прося агента сделать `read` каждого файла под `/mnt/session/outputs/` и вернуть содержимое. Агент стримит тела файлов обратно как текст `agent.message`. Это работает только для текстовых файлов и стоит выходных токенов: используйте, чтобы разблокировать, а не как основной путь.

Это даёт двунаправленный файловый мост: загружаете справочные данные внутрь, скачиваете артефакты агента наружу.

### Репозитории GitHub

Клонирует репозиторий GitHub в контейнер сессии при инициализации, до начала выполнения агента. Агент может читать, править, коммитить и пушить через `bash` (`git`). Поддерживается несколько репозиториев на сессию: добавьте одну запись `resources` на репозиторий. Репозитории кэшируются, поэтому будущие сессии, использующие тот же репозиторий, стартуют быстрее.

Монтирование репозитория также загружает любые skills, хранящиеся в его корневом каталоге `.claude/skills`: обнаружение один раз на сессию, из состояния репозитория, вычекаученного при старте сессии (только cloud sandboxes). См. `shared/managed-agents-tools.md` -> Skills from a GitHub repository.

Репозитории прикрепляются на время жизни сессии: чтобы изменить, какие репозитории смонтированы, создайте новую сессию. Вы **можете** ротировать `authorization_token` репозитория на работающей сессии через `client.beta.sessions.resources.update(resource_id, {session_id, authorization_token})`; `id` ресурса возвращается при создании сессии и через `resources.list()`.

**Поля:**

| Поле | Обязательно | Заметки |
|---|---|---|
| `type` | Yes | `"github_repository"` |
| `url` | Yes | URL репозитория GitHub |
| `authorization_token` | Yes | GitHub Personal Access Token с доступом к репозиторию. **Никогда не эхоится в ответах API.** |
| `mount_path` | No | Путь, куда будет клонирован репозиторий. По умолчанию `/workspace/<repo-name>`. |
| `checkout` | No | `{type: "branch", name: "..."}` или `{type: "commit", sha: "..."}`. По умолчанию default branch репозитория. |

**Уровни разрешений токена** (fine-grained PAT):
- `Contents: Read`: только clone
- `Contents: Read and write`: пушить изменения и создавать pull requests

**Как работает аутентификация:** `authorization_token` никогда не помещается внутрь контейнера. `git pull` / `git push` и вызовы GitHub REST к прикреплённому репозиторию маршрутизируются через git proxy на стороне Anthropic, который подставляет токен после того, как запрос покидает песочницу. Код, работающий в контейнере, включая всё, что пишет агент, не может его прочитать или выгрузить.

> Важно: **Чтобы генерировать pull requests** вам также нужен доступ к GitHub **MCP server**: ресурс `github_repository` даёт только доступ к файловой системе + git. См. `shared/managed-agents-tools.md` -> MCP Servers. Рабочий процесс PR: править файлы в смонтированном репозитории -> пушить ветку через `bash` (аутентификация через git proxy с `authorization_token`) -> создать PR через инструмент MCP `create_pull_request` (аутентификация через vault).

**TypeScript:**

```ts
// 1. Create the agent - declare GitHub MCP (no auth here)
const agent = await client.beta.agents.create(
  {
    name: 'GitHub Agent',
    model: 'claude-opus-5-6',
    mcp_servers: [
      { type: 'url', name: 'github', url: 'https://api.githubcopilot.com/mcp/' },
    ],
    tools: [
      {
        type: 'agent_toolset_20260401',
        default_config: { enabled: true, permission_policy: { type: 'auto' } },
        configs: [
          { name: 'web_fetch', enabled: false },
          { name: 'web_search', enabled: false },
        ],
      },
      { type: 'mcp_toolset', mcp_server_name: 'github' },
    ],
  },
);

// 2. Start a session - attach vault for MCP auth + mount the repo
const session = await client.beta.sessions.create({
  agent: agent.id,
  environment_id: envId,
  vault_ids: [vaultId],  // vault contains the GitHub MCP OAuth credential
  resources: [
    {
      type: 'github_repository',
      url: 'https://github.com/owner/repo',
      authorization_token: process.env.GITHUB_TOKEN,  // repo clone token (!= MCP auth)
      checkout: { type: 'branch', name: 'main' },
    },
  ],
});
```

**Python:**

```python
import os

agent = client.beta.agents.create(
    name="GitHub Agent",
    model="claude-opus-5-6",
    mcp_servers=[{
        "type": "url",
        "name": "github",
        "url": "https://api.githubcopilot.com/mcp/",
    }],
    tools=[
        {
            "type": "agent_toolset_20260401",
            "default_config": {"enabled": True, "permission_policy": {"type": "auto"}},
            "configs": [
                {"name": "web_fetch", "enabled": False},
                {"name": "web_search", "enabled": False},
            ],
        },
        {"type": "mcp_toolset", "mcp_server_name": "github"},
    ],
)

session = client.beta.sessions.create(
    agent=agent.id,
    environment_id=env_id,
    vault_ids=[vault_id],  # vault contains the GitHub MCP OAuth credential
    resources=[{
        "type": "github_repository",
        "url": "https://github.com/owner/repo",
        "authorization_token": os.environ["GITHUB_TOKEN"],  # repo clone token (!= MCP auth)
        "checkout": {"type": "branch", "name": "main"},
    }],
)
```

---

## Files API

Загружайте и управляйте файлами для использования как ресурсы сессии, и скачивайте файлы, которые агент записал в `/mnt/session/outputs/`.

| Операция | Метод | Путь | SDK |
| ---------------- | -------- | ------------------------------------- | --- |
| Upload | `POST` | `/v1/files` | `client.beta.files.upload({ file })` |
| List | `GET` | `/v1/files?scope_id=...` | `client.beta.files.list({ scope_id, betas: ["managed-agents-2026-04-01"] })` |
| Get Metadata | `GET` | `/v1/files/{id}` | `client.beta.files.retrieveMetadata(id)` |
| Download | `GET` | `/v1/files/{id}/content` | `client.beta.files.download(id)` -> `Response` |
| Delete | `DELETE` | `/v1/files/{id}` | `client.beta.files.delete(id)` |

Фильтр `scope_id` на List ограничивает результаты файлами, записанными в `/mnt/session/outputs/` этой сессией. Без фильтра вы получаете все файлы, загруженные в ваш аккаунт.
