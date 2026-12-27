# Admin API (управление организацией)

Читайте этот файл, когда пользователь хочет программно управлять организацией Anthropic: участники и роли, приглашения, workspace и участники workspace, API keys, отчёты rate limit, отчёты usage и cost, service accounts, workload identity federation (WIF) или customer-managed encryption keys (CMEK). Он также покрывает профили пользователей для конечных клиентов, которые это отдельный API (см. Профили пользователей).

Admin API живёт под `https://api.anthropic.com/v1/organizations/*`. Он управляет самой организацией: он не отправляет сообщения. Он доступен в каждом SDK (релизы с **26 августа 2026**) под `client.beta.organization` и в CLI `ant` под `ant beta:organization`. Текущие релизы SDK также имеют endpoints для организаций Claude Enterprise: Claude Enterprise Analytics API (`.analytics`), группы и роли RBAC (`.rbac_groups`, `.rbac_roles`) и лимиты трат (`.spend_limits`). Организации Claude Enterprise вызывают их scoped key, который primary owner создаёт на claude.ai с совпадающими scopes (чтения кастомных ролей используют `read:members`), а не ключом `sk-ant-admin`. Early-access preview позволяет некоторым организациям Console использовать вместо этого их admin credential, чтобы задавать, читать, перечислять и удалять лимиты трат на их организации и workspace. Usage and Cost Analytics API (`.analytics.usage`, `.analytics.cost`), отдельный от Claude Enterprise Analytics API, хотя и делит accessor `.analytics`, обслуживает организации Console и Claude Enterprise одинаково: см. Usage and Cost Analytics ниже. Более старые отчёты usage и cost Admin API (`GET /v1/organizations/usage_report/messages`, `GET /v1/organizations/cost_report`) legacy, но всё ещё поддерживаются, и их **нет** в SDK: вызывайте их сырым HTTP.

## Аутентификация

Два вида credential, оба читаются автоматически default-клиентом SDK и CLI:

| Credential | Переменная окружения | HTTP-заголовок | Покрывает |
| --- | --- | --- | --- |
| Admin API key (`sk-ant-admin...`) или organization-scoped API key, связанный с пользователем или service account | `ANTHROPIC_API_KEY` | `x-api-key` или `authorization: Bearer` | Большинство endpoints |
| OAuth token `org:admin` | `ANTHROPIC_AUTH_TOKEN` | `authorization: Bearer` | Почти все endpoints Admin API организации Console, включая OAuth-only (для organization webhooks см. ниже). Не Activity Feed Compliance API, который принимает Admin API key |

- **Заголовок API key:** API принимает API key в любом заголовке; релизы SDK и CLI, которые отправляют версию API `2026-10-21`, отправляют его как `authorization: Bearer`.
- **OAuth-only endpoints:** service accounts, federation issuers и federation rules отвергают API keys: им нужен OAuth token `org:admin`. То же для запросов, которые создают, меняют или удаляют telemetry destination (`shared/opentelemetry.md`).
- **Ловушка приоритета:** когда заданы обе переменные окружения, SDK и CLI используют API key. При использовании bearer token оставьте `ANTHROPIC_API_KEY` незаданным в той оболочке.
- Admin API keys создают в Claude Console администраторы организации.
- Workspace-scoped API keys не работают на этих endpoints (кроме `GET /v1/organizations/me`), а Admin API key или token только со scope `org:admin` не работает на Messages API.
- На этих endpoints token `org:admin` не ограничен workspace, к которому он привязан, но привязанный к workspace, отличному от Default Workspace, не может использовать endpoints organization webhooks (`/v1/organizations/webhooks`). Используйте Admin API key или token, привязанный к Default Workspace или без workspace (для отсутствия workspace войдите под новым профилем с `--scope "org:admin"` и никаким другим scope, плюс `--base-url https://api.anthropic.com` как ниже).

**Интерактивный OAuth token**: войдите CLI `ant` под выделенным профилем (держит повседневные команды от запуска с повышенным доступом), затем экспортируйте token. Токены короткоживущие; на 401 снова выполните экспорт. Механика профиля и scope (`--admin` против `--scope`, переключение профилей): `shared/anthropic-cli.md`.

```bash
ant profile list   # note the active profile, marked *
ant auth login --profile admin --scope "org:admin" --base-url https://api.anthropic.com
ant profile set base_url https://api.anthropic.com --profile admin   # an existing profile keeps the base URL of its first login
unset ANTHROPIC_BASE_URL   # otherwise a proxy or gateway named there gets the admin token
export ANTHROPIC_AUTH_TOKEN=$(ant auth print-credentials --profile admin --access-token)
# When done: unset ANTHROPIC_AUTH_TOKEN, then ant profile activate <the profile marked before the login, or another if none or admin was marked>; with no other profile, env -u ANTHROPIC_BASE_URL ant auth logout --all (removes every profile and credential)
# Then set ANTHROPIC_BASE_URL again if it was set, or close this shell: until then its calls skip that proxy or gateway
```

**Автоматизированные нагрузки (CI)**: не входите интерактивно. Создайте правило federation с `oauth_scope: org:admin`, направленное на service account, чей `organization_role` это `admin` (это одно правило должен создать человек в Claude Console), затем направьте клиент на него переменными federation и сконструируйте его без аргументов: SDK/CLI выполняет обмен token автоматически и обновляет до истечения:

```bash
export ANTHROPIC_FEDERATION_RULE_ID=fdrl_...       # the org:admin rule
export ANTHROPIC_ORGANIZATION_ID=<org-uuid>
export ANTHROPIC_SERVICE_ACCOUNT_ID=svac_...       # optional: the rule's target service account
export ANTHROPIC_IDENTITY_TOKEN_FILE=/path/to/jwt  # or ANTHROPIC_IDENTITY_TOKEN
```

По умолчанию JWT с claim `jti` (у токенов GitHub Actions он есть) принимается один раз, поэтому записывайте свежий в файл перед каждым новым процессом и каждым refresh. Для нескольких команд `ant` используйте вместо этого профиль federation: он сохраняет access token между ними.

**curl** также нужен заголовок `anthropic-version` на каждом запросе (например `2026-10-21`).

## Поля, удалённые в версии API `2026-10-21`

На версии API `2026-10-21`, которую релизы SDK и CLI под `shared/api-version-migration.md` -> Set the version отправляют по умолчанию, ответы ниже больше не включают старое поле, и никакая ошибка об этом не говорит. Читайте вместо этого новое поле.

| Endpoints | Старое поле | Новое поле |
| --- | --- | --- |
| Группы RBAC: create, list, retrieve, update | `roles` | `role_ids` |
| Участники групп RBAC: list, add, remove | `group_id` | `rbac_group_id` |
| Роли RBAC: list, retrieve | `name` | `display_name` |
| Rate limits организации и workspace: list и установка лимитов workspace | `group_type` | `group.type` |
| API keys: list, retrieve, update | `workspace_id` | `scope` (другие значения, ниже) |
| Отчёты usage и cost на пользователя Claude Enterprise Analytics | `actor.email` | `actor.email_address` |
| Сводки активности Claude Enterprise Analytics | `summaries` | `data` |

На `2023-06-01` `workspace_id` API key это `null` и для ключа в Default Workspace, и для ключа на все workspace. На `2026-10-21` `scope.workspace_id` это реальный ID workspace ключа, включая Default Workspace, а ключ на все workspace имеет `scope: {"type": "organization"}` без `workspace_id`. Query-параметр `group_type` и фильтр `workspace_id` списка API keys не изменились. Чтобы мигрировать существующий код, следуйте изменению 4 в `shared/api-version-migration.md`.

## Покрытие endpoints

Accessor SDK показан в написании Python; соглашения имён: таблица по языкам ниже.

| Ресурс | REST-путь | Accessor SDK (`client.beta.organization` +) | CLI (`ant beta:organization` +) |
| --- | --- | --- | --- |
| Информация об организации | `GET /v1/organizations/me` | `.retrieve()` | `retrieve` |
| Участники | `/v1/organizations/users` | `.users`: `list`, `update`, `remove` | `:users list\|update\|remove` |
| Приглашения | `/v1/organizations/invites` | `.invites`: `create`, `list`, `delete` | `:invites create\|list\|delete` |
| Workspaces | `/v1/organizations/workspaces` | `.workspaces`: `create`, `retrieve`, `list`, `update`, `archive` | `:workspaces create\|list\|update\|archive` |
| Участники workspace | `/v1/organizations/workspaces/{id}/members` | `.workspaces.members`: `add`, `list`, `update`, `remove` | `:workspaces:members add\|list\|update\|remove` |
| API keys | `/v1/organizations/api_keys` | `.api_keys`: `list`, `update` | `:api-keys list\|update` |
| Rate limits организации | `GET /v1/organizations/rate_limits` | `.rate_limits.list(model=..., group_type=...)` | `:rate-limits list` |
| Rate limits workspace | `GET /v1/organizations/workspaces/{id}/rate_limits` | `.workspaces.rate_limits.list(workspace_id)` | `:workspaces:rate-limits list` |
| Service accounts (*) | `/v1/organizations/service_accounts` | `.service_accounts`: `create`, `list`, `archive` | `:service-accounts create\|list\|archive` |
| Federation issuers (*) | `/v1/organizations/federation_issuers` | `.federation.issuers`: `create`, `list`, `archive` | `:federation:issuers create\|list\|archive` |
| Federation rules (*) | `/v1/organizations/federation_rules` | `.federation.rules`: `create`, `list`, `archive` | `:federation:rules create\|list\|archive` |
| Внешние ключи CMEK | `/v1/organizations/external_keys` | `.external_keys`: `create`, `validate` | - |
| Usage and cost analytics (beta) | `/v1/organizations/analytics/usage`, `/v1/organizations/analytics/cost` | `.analytics.usage`: `list`; `.analytics.cost`: `list` | `:analytics:usage list`, `:analytics:cost list` |

(*) Только OAuth: нужен bearer token `org:admin`, не API key.

Присоединение внешнего ключа CMEK к workspace это обновление workspace: `client.beta.organization.workspaces.update("<workspace-id>", external_key_id="ekey_...")`.

## Именование по языкам и пагинация

| Язык | Стиль accessor (пример list members) | Поведение list |
| --- | --- | --- |
| Python | `client.beta.organization.users.list(limit=10)` | Итератор автозагружает следующие страницы; `limit` = размер страницы, не итог |
| TypeScript | `client.beta.organization.users.list({ limit: 10 })`: camelCase sub-resources: `apiKeys`, `rateLimits`, `serviceAccounts`, `externalKeys` | `for await` автопагинирует |
| C# | `client.Beta.Organization.Users.List(new() { Limit = 10 })` | `await foreach (var u in page.Paginate())` автопагинирует |
| Go | `client.Beta.Organization.Users.ListAutoPaging(ctx, params)`; org info это `Organization.Get(ctx)` | `.Next()` / `.Current()` автопагинирует |
| Java | `client.beta().organization().users().list(params)` с параметрами builder (`UserListParams.builder().limit(10).build()`) | `.autoPager()` автопагинирует |
| PHP | `$client->beta->organization->users->list(limit: 10)` | `->pagingEachItem()` автопагинирует (0.55.0+); `->getItems()` это одна страница |
| Ruby | `client.beta.organization.users.list(limit: 10)` | `.auto_paging_each` автопагинирует; `.data` это одна страница |
| Rust | `client.beta().organization().users().list(UserListParams::new().limit(10))`, после `cargo add anthropic --features admin` | `.auto_pager()` автопагинирует; `.await` возвращает одну страницу |
| CLI | `ant beta:organization:users list --limit 10` | На списках members, invite, workspace, workspace-member и API-key `--limit` ограничивает результаты (в отличие от большинства list-команд `ant`, где `--limit` задаёт размер страницы, а `--max-items` ограничивает: см. `shared/anthropic-cli.md`) |
| curl | `GET /v1/organizations/users?limit=10` | Одна страница на запрос; cursor-пагинация по справочнику Admin API |

Списки rate-limit (`rate_limits`, `workspaces.rate_limits`) также поддерживают пагинацию с запуска: пагинируйте их как другие list endpoints, а не предполагайте один ответ.

Типы параметров Go следуют паттерну `anthropic.BetaOrganizationUserListParams` (с `anthropic.Int(10)` для `Limit`); параметры Java используют builders из `com.anthropic.models.beta.organization.*` (например `UserListParams.builder().limit(10).build()`). Циклы пагинации Go и Java:

```go
users := client.Beta.Organization.Users.ListAutoPaging(ctx, anthropic.BetaOrganizationUserListParams{Limit: anthropic.Int(10)})
for users.Next() {
	user := users.Current() // ...
}
if err := users.Err(); err != nil { /* handle */ }
```

```java
for (var user : client.beta().organization().users().list(params).autoPager()) { /* ... */ }
```

## Примеры

Типичные операции (написание Python; отображайте на другие языки таблицей выше: каждая операция следует той же форме на каждом языке):

```python
# Organization info
org = client.beta.organization.retrieve()

# List members (iterator auto-fetches more pages; limit = page size)
for user in client.beta.organization.users.list(limit=10):
    print(f"{user.id}: {user.email} ({user.role})")

# Change a member's role / remove a member
client.beta.organization.users.update("user_...", role="developer")
client.beta.organization.users.remove("user_...")

# Invite someone
client.beta.organization.invites.create(email="user@example.com", role="developer")

# Create a workspace and add a member to it
ws = client.beta.organization.workspaces.create(name="Production")
client.beta.organization.workspaces.members.add(
    ws.id, user_id="user_...", workspace_role="workspace_developer"
)

# Deactivate / rename an API key
client.beta.organization.api_keys.update("apikey_...", status="inactive", name="New Key Name")

# Rate limit reports (optional filters: model=..., group_type=...)
client.beta.organization.rate_limits.list(model="claude-opus-5-6")
client.beta.organization.workspaces.rate_limits.list("wrkspc_...")

# Service accounts + WIF (org:admin OAuth token required)
sa = client.beta.organization.service_accounts.create(name="inference-worker", organization_role="developer")
issuer = client.beta.organization.federation.issuers.create(
    name="github-actions",
    issuer_url="https://token.actions.githubusercontent.com",
    jwks={"type": "discovery"},
)
client.beta.organization.federation.rules.create(
    name="gha-deploy",
    issuer_id=issuer.id,
    # Match claims, not subject_prefix: GitHub writes the subject (sub) in several formats. Values are strings, so
    # quote the IDs (gh api repos/OWNER/REPO --jq '.id, .owner.id'). Keep event_name: outsiders can start some other
    # events on main. Any job started by a push to main matches, so protect main.
    match={"audience": "https://api.anthropic.com",  # the workflow must request this audience
           "claims": {"repository_id": "<repo-id>", "repository_owner_id": "<owner-id>",
                      "ref": "refs/heads/main", "event_name": "push"}},
    target={"type": "service_account", "service_account_id": sa.id},
    workspace_id="wrkspc_...",
    oauth_scope="workspace:developer",
    token_lifetime_seconds=600,
)
# Token exchange needs the service account in the rule's workspace. It is already in the Default Workspace: skip this there
client.beta.organization.service_accounts.workspaces.add(
    sa.id, workspace_id="wrkspc_...", workspace_role="workspace_developer"
)

# CMEK: register, validate, then attach an external key to a workspace
# (on Claude Platform on AWS the client differs and there is no validate step: see Platform Restrictions)
key = client.beta.organization.external_keys.create(
    display_name="prod-key", geo="us",
    provider_config={"type": "aws", "kms_arn": "arn:aws:kms:..."},
)
client.beta.organization.external_keys.validate(key.id)
client.beta.organization.workspaces.update("wrkspc_...", external_key_id=key.id)
```

## Usage and Cost Analytics (beta)

`GET /v1/organizations/analytics/usage` (счётчики токенов и запросов) и `GET /v1/organizations/analytics/cost` (USD) сообщают историю организации по измерениям вроде `model`, `workspace_id`, `api_key_id`, `service_tier`, `product` и `actor`. curl нужен `anthropic-beta: analytics-usage-cost-2026-08-24` на каждом запросе и `--globoff` для `[]` в именах параметров; SDK и `ant` отправляют заголовок и загружают следующие страницы за вас: в PHP через `pagingEachItem()` и в Ruby через `auto_paging_each`. Полные параметры и таблицы миграции со старых отчётов: страница usage and cost analytics под Живой документацией ниже. Перед первым запросом:

- **Диапазон:** `starting_at` обязателен, не раньше 2026-01-01 и в пределах последних 456 дней; запрос покрывает не больше 31 дня (24 часа с бакетами `1m`), поэтому более длинные диапазоны делите. Оба конца округляются вниз до границы UTC-бакета или до часа без ширины бакета, поэтому чтобы сравнить два чтения, поставьте оба конца на границу, которую ни одно чтение не сдвигает, например UTC midnight, когда одно чтение использует бакеты `1d`.
- **Строки, не бакеты:** у `time_bucket_width` (`1m`, `1h`, `1d`) нет default, и его задание требует `ending_at`; без него каждая комбинация значений `group_by[]` это одна строка на весь диапазон. Строки ранжируются по `order_by`, самые большие первыми; с шириной бакета `order_by=time` даёт временной ряд, новейший бакет первым (`order=asc` для самого старого первым), и у пустых бакетов нет строки.
- **Пагинация:** `limit` считает строки (по умолчанию 20, максимум 1,000); лишние строки, которые добавляет разбиение `/cost` по `cost_type` или `token_type`, в него не засчитываются. С curl повторяйте запрос с теми же параметрами и `page=<next_page>`, пока `has_more` истинно. HTTP 410, из curl или итератора SDK, означает, что курсор истёк, когда данные обновились: начните снова с первой страницы.
- **Группировка:** до пяти измерений `group_by[]`; измерение, по которому вы не группируете, это `null`. `/cost` может также делить по `cost_type` и `token_type` (не считаются в пятёрке); группировка `description` legacy cost report исчезла. Каждый фильтр работает на обоих endpoints.
- **Пустой результат не всегда нулевые траты:** `data` пуст, с `data_refreshed_at: null`, когда данные ещё не поступили ни для какой части диапазона. Неизвестный ID или опечатка в значении `models[]` ничего не совпадает вместо ошибки, как и фильтр по `api_key_id`, `workspace_id` или `service_tier` на Claude Enterprise.
- **Свежесть:** данные обычно поступают в пределах 4 часов и могут занять до 24 часов. `data_refreshed_at` каждого ответа отмечает, где заканчиваются полные данные; для стабильных результатов задайте `ending_at` на или до того, который вы уже видели. Закрытые месяцы всё ещё могут пересматриваться; для сумм к оплате используйте счёт.
- **Поля cost:** `amount` это стоимость после скидок и до кредитов, а `list_amount` список-цена, оба десятичные строки в центах. Запросы под обязательством Priority Tier появляются на `/usage` (`service_tier: "priority"`), но добавляют нулевую стоимость токенов на `/cost`; плата за обязательство в этих данных отсутствует.
- **Учётные данные:** организации Console используют Admin API key или OAuth token `org:admin`; организации Claude Enterprise ключ `read:analytics`. На Claude Platform on AWS IAM-действия `ListAccountUsage` и `ListAccountCost` авторизуют вызовы, и каждый запрос покрывает только workspace в регионе своего endpoint. На Claude Models on Google Cloud (Anthropic managed) используйте organization-level base URL с правами `usageAnalytics.list` (`/usage`) и `costAnalytics.list` (`/cost`).
- **Legacy-отчёты Admin API:** `GET /v1/organizations/usage_report/messages` и `GET /v1/organizations/cost_report` не имеют нижней границы даты: используйте их для дат до 2026-01-01 или дальше 456 дней назад. У организаций Console есть оба, у Claude Models on Google Cloud (Anthropic managed) только usage report, у Claude Platform on AWS ни того, ни другого. Их `limit` считает бакеты (по умолчанию 7, 24 или 60, максимум 31, 168 или 1,440 для `1d`, `1h` или `1m`), поэтому следуйте `next_page`, пока `has_more` истинно. Пагинация может идти быстрее, но повторный polling должен оставаться примерно раз в минуту. Для токенов сегодняшнего дня используйте `usage_report/messages` с `bucket_width=1h` или `1m`: он отстаёт примерно на 30 минут, и бакет появляется только после того, как он закончится (с `1d` он останавливается на последнем UTC midnight). `cost_report` ежедневный, останавливается на последнем UTC midnight и, в отличие от `usage_report/messages`, опускает затраты Priority Tier. Поэтому сегодняшние доллары приходят только из `/analytics/cost`, вплоть до его `data_refreshed_at`.
- **Legacy-отчёты Claude Enterprise:** `usage_report`, `cost_report`, `user_usage_report` и `user_cost_report` под `/v1/organizations/analytics/` тоже legacy. Они делят с новыми endpoints самую раннюю дату, lookback 456 дней и задержку данных 4-24 часа, поэтому не помогают с чтениями того же дня или до 2026.

## Роли организации

| Роль | Права |
| --- | --- |
| `user` | Playground |
| `claude_code_user` | Playground + Claude Code |
| `developer` | Playground + управление API keys |
| `billing` | Playground + управление биллингом |
| `admin` | Всё вышеперечисленное + управление пользователями |

Эти роли применяются к организациям Claude Console. У организаций Claude Enterprise другой набор ролей, и API может назначать там только `user` и `managed`. Роли workspace: `workspace_user`, `workspace_developer`, `workspace_admin` и `workspace_billing`.

## Ограничения платформ

- **Claude Platform on AWS:** работают только endpoints workspace, внешних ключей CMEK, telemetry destination и usage and cost analytics. Запросы идут через шлюз Amazon, подписанные AWS-учётными данными пользователя (`shared/claude-platform-on-aws.md`; для destinations: `shared/opentelemetry.md`); Admin API keys и OAuth-токены там не работают. Endpoint validate внешнего ключа нет: ключ проверяется, когда его присоединяют к workspace. Ключи также можно зарегистрировать и присоединить в Claude Console. Участники, участники workspace, приглашения, API keys, отчёты rate-limit и legacy-отчёты usage и cost недоступны.
- **Claude Models on Google Cloud (Anthropic managed):** большинство этих endpoints не предлагается, и Admin API keys там не работают. Endpoints usage and cost analytics и legacy usage report (`GET /v1/organizations/usage_report/messages`) идут через organization-level base URL (страница документации этой платформы в `shared/live-sources.md`) с учётными данными Google Cloud и `roles/claude.admin`, единственной предопределённой ролью, которая выдаёт их права. Legacy cost report нет. Регистрируйте, проверяйте и присоединяйте ключи CMEK в Claude Console и управляйте workspace там же.
- **Claude Enterprise (организации claude.ai):** участники и приглашения, usage and cost analytics плюс endpoints только для Enterprise (группы и участники групп, чтение и запись; чтения кастомных ролей; лимиты трат; Claude Enterprise Analytics API), все вызываются scoped-ключом claude.ai, описанным в начале этого файла. Текущие релизы SDK имеют их под `client.beta.organization`.

## Профили пользователей (атрибуция конечного клиента)

Чтобы пометить вызовы в существующем проекте, прочитайте `shared/user-profiles.md` и следуйте ему вместо этого раздела.

На Claude API endpoints `/v1/user_profiles` принимают Developer API key или token со scope `workspace:developer`, от человека или service account с ролью developer или выше, не Admin API key. Если код обслуживает конечных клиентов (платформа, шлюз или перепроданный доступ к API), зарегистрируйте каждого один раз и атрибутируйте его запросы, чтобы enforcement-действие по безопасности могло применяться к тому клиенту, а не ко всей организации. `POST /v1/user_profiles` возвращает ID `uprof_`: храните его на записи клиента, потому что вызов не идемпотентен. Отправляйте ID как заголовок `anthropic-user-profile-id` на каждом запросе того клиента (на Amazon Bedrock вместо этого как верхнеуровневое поле тела `user_profile_id`, и только на моделях и endpoints, которые его принимают: иначе он может вернуть 400); у SDK и CLI есть аргумент `user_profile_id` для этого, в регистре каждого SDK. Компания, которая ваш клиент, получает один профиль, не по одному на каждого человека там. Задайте `access_type: "passthrough"` для клиента, который покупает у вас доступ к API; опустите его (по умолчанию `application`) для клиента, который пользуется вашим продуктом. Запросы без профиля не атрибутируются ни одному клиенту.

У Amazon Bedrock, Vertex AI и Microsoft Foundry этих endpoints нет. Создайте профили в организации Claude API (для Bedrock и Vertex AI также подходит одна на Claude Platform on AWS). Прежде чем отправлять ID, свяжите свой AWS-аккаунт, проект Google Cloud или организацию, которая держит ресурс Foundry, с ней (на Foundry только deployments, хостящиеся на Anthropic). На Bedrock и Vertex AI успешный ответ не подтверждает, что ID соответствует профилю. Шаги и какие модели и endpoints Bedrock принимают ID: `https://platform.claude.com/docs/en/manage-claude/user-profiles/platforms.md`.

```python
profile = client.user_profiles.create(  # TypeScript: client.userProfiles.create
    name="Example Corp",
    access_type="passthrough",
    external_user_details={"reference_id": "cust-123"},
)
message = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    messages=[{"role": "user", "content": "Hello"}],
    user_profile_id=profile.id,
)
```

Полное руководство: `https://platform.claude.com/docs/en/manage-claude/user-profiles/attribute-requests.md`

---

## Живая документация

| Тема | URL |
| --- | --- |
| Руководство Admin API | `https://platform.claude.com/docs/en/manage-claude/admin-api.md` |
| Справочник Admin API | `https://platform.claude.com/docs/en/api/admin.md` |
| Workspaces | `https://platform.claude.com/docs/en/manage-claude/workspaces.md` |
| API rate limits | `https://platform.claude.com/docs/en/manage-claude/rate-limits-api.md` |
| WIF admin | `https://platform.claude.com/docs/en/manage-claude/wif-admin-api.md` |
| Usage and cost analytics | `https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api.md` |
| Legacy-отчёты usage и cost (только curl) | `https://platform.claude.com/docs/en/manage-claude/usage-cost-api.md` |
