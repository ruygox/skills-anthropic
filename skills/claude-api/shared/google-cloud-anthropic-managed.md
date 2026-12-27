# Claude Models on Google Cloud (Anthropic managed)

Claude API **под управлением Anthropic**, доступный через проект Google Cloud: учётные данные Google, контроль доступа Google Cloud IAM и биллинг Google Cloud Marketplace. Тела запросов, стриминг, ответы и заголовки `anthropic-version` / `anthropic-beta` такие же, как у Claude API. URL другой: см. Required configuration. Model ID тоже как у Claude API (`claude-opus-5-6`, `claude-sonnet-5-6`): **без префикса и без разделителя даты `@`**. Доступность по возможностям: см. `shared/platform-availability.md`.

> **Это не то же самое, что Google Vertex AI.** Vertex AI управляет Google, и документация теперь называет Claude там "Claude Models on Google Cloud (Google managed)", частью Agent Platform Google Cloud. У него свои endpoints, формат запросов и набор возможностей, и клиент это `AnthropicVertex`.

---

## На какой платформе пользователь?

| Что проверить | Эта платформа | Vertex AI |
|---|---|---|
| SDK-клиент в коде | Имя содержит `GoogleCloud` (`googlecloud` в Go) | Имя содержит `Vertex` (`vertex` в Go) |
| Хост в URL запросов | `claude.googleapis.com` | Хост, содержащий `aiplatform`, например `aiplatform.googleapis.com` |
| Роли IAM | `roles/claude.admin`, `roles/claude.user`, `roles/claude.viewer` | Собственные роли Google для Vertex AI |

"Claude Models on Google Cloud" без скобок покрывает оба предложения. Если это или просто "Google Cloud" всё, что говорит пользователь, и ничего из этого не решает, спросите, чем они пользуются.

---

## Клиент и установка

Первичная настройка (подписка Marketplace, два сервиса, которые нужно включить, и организация Anthropic) на странице документации в `shared/live-sources.md`. Используйте последний релиз каждого SDK. Новейшие major-версии отправляют версию API `2026-10-21`, которая отвергает некоторые запросы, которые шлёт более старый код: см. `shared/api-version-migration.md`. Эти клиенты в beta.

| Язык | Установка | Клиент |
|---|---|---|
| Python | `pip install -U "anthropic[google_cloud]"` | `from anthropic import AnthropicGoogleCloud` -> `AnthropicGoogleCloud()` |
| TypeScript | `npm install @anthropic-ai/google-cloud-sdk` | `import { AnthropicGoogleCloud } from "@anthropic-ai/google-cloud-sdk"` -> `new AnthropicGoogleCloud()` |
| Go | `go get github.com/anthropics/anthropic-sdk-go/v2`; в проекте, который ещё на голом пути модуля, `go get github.com/anthropics/anthropic-sdk-go` (v1.83.0 или позже). Используйте один путь для каждого импорта: смешение не компилируется | `import "github.com/anthropics/anthropic-sdk-go/v2/googlecloud"` (на голом пути, `import "github.com/anthropics/anthropic-sdk-go/googlecloud"`) -> `googlecloud.NewClient(ctx, googlecloud.ClientConfig{})` (возвращает `*googlecloud.Client` и ошибку) |
| C# | `dotnet add package Anthropic.GoogleCloud` | `using Anthropic.GoogleCloud;` -> `new AnthropicGoogleCloudClient()` |
| Java | `com.anthropic:anthropic-java` плюс `com.anthropic:anthropic-java-google-cloud`, оба на одной последней версии | `AnthropicOkHttpClient.builder().backend(GoogleCloudBackend.fromEnv()).build()` (из `com.anthropic.googlecloud.backends`) |
| PHP | `composer require anthropic-ai/sdk google/auth` | `use Anthropic\GoogleCloud\Client;` -> `new Client()` |
| Ruby | `gem install anthropic googleauth` | `Anthropic::GoogleCloudClient.new` |
| Rust | `cargo add anthropic --features google-cloud` | `anthropic::platforms::google_cloud::Client::from_env()?` |
| CLI `ant` | См. CLI `ant` ниже | Клиент конструировать не нужно |

После конструирования вызывайте клиент так же, как `Anthropic()`: `client.messages.create(...)`, `client.beta.sessions.*` и т.д. Ограничения возможностей в `shared/platform-availability.md`.

---

## Обязательная конфигурация

| Значение | Переменная окружения | Примечания |
|---|---|---|
| Project ID | `ANTHROPIC_GOOGLE_CLOUD_PROJECT`, затем `GOOGLE_CLOUD_PROJECT` | Если ни одна не задана, проект, который сообщает Application Default Credentials, когда тип учётных данных его несёт. |
| Workspace ID | `ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID` | Обязателен, если вы не задали base URL (`ANTHROPIC_GOOGLE_CLOUD_BASE_URL`): без любого из них клиент поднимает ошибку. Маршруты уровня организации (пути, начинающиеся с `/v1/organizations/`) и маршруты user profile (`/v1/user_profiles`) его не требуют. Начинается с `wrkspc_`. В Claude Console, в Settings > Workspaces; разработчик без доступа к Console должен спросить того, у кого он есть. |
| Location | `ANTHROPIC_GOOGLE_CLOUD_LOCATION` | По умолчанию `global`. Оставьте так. |

Значение, переданное конструктору, побеждает окружение: `project` и `workspace_id` в Python и Ruby, `project` и `workspaceId` в TypeScript и PHP, `Project` и `WorkspaceID` в Go, `.project()` и `.workspaceId()` на `GoogleCloudBackend.builder().fromEnv()` в Java, `Project` и `WorkspaceId` на `GoogleCloudClientOptions` в C#, `.project()` и `.workspace_id()` на `google_cloud::ClientBuilder::from_env()` в Rust.

**Никогда не пишите endpoint вручную в коде SDK**: клиент собирает его из этих значений. Для сырого HTTP возьмите URL со страницы документации в `shared/live-sources.md`, отправьте `Authorization: Bearer <Google access token>` и не отправляйте ни `x-api-key`, ни `anthropic-workspace-id` (workspace ID в URL).

## CLI `ant`

Используйте последний `ant` (1.43.0 или позже, и для `ant apply` версию из `shared/anthropic-cli.md`): версии до 1.39.0 игнорируют эти настройки и могут отправлять запросы на Claude API. Задайте project и workspace ID как выше, или передайте `--google-cloud-project` и `--google-cloud-workspace-id`, и войдите через `gcloud auth application-default login`; `ant auth login` не применяется. Задание project, workspace ID или location, переменной или флагом, заставляет `ant` использовать эту платформу; один `GOOGLE_CLOUD_PROJECT` нет.

Снимите `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, `ANTHROPIC_PROFILE` и переменные Workload Identity Federation Anthropic (`ANTHROPIC_FEDERATION_RULE_ID`, `ANTHROPIC_ORGANIZATION_ID`, `ANTHROPIC_SERVICE_ACCOUNT_ID`, `ANTHROPIC_IDENTITY_TOKEN`, `ANTHROPIC_IDENTITY_TOKEN_FILE`) и не указывайте `--profile`, `--api-key-stdin` и `--auth-token-stdin`, поскольку каждый из них старше этих настроек. Также снимите `ANTHROPIC_WORKSPACE_ID` и не указывайте `--workspace-id`, которые отправляют заголовок, который эта платформа отвергает. Затем подтвердите через `ant auth status`, что активные учётные данные это `Google Cloud`. `--base-url` и `ANTHROPIC_BASE_URL` не используются (`--google-cloud-base-url` или `ANTHROPIC_GOOGLE_CLOUD_BASE_URL` переопределяет URL и получает токен Google, поэтому снимите оставшийся), и `ant beta:worker` не поддерживается.

## Аутентификация

Клиенты SDK получают access token Google из Application Default Credentials: `gcloud auth application-default login` для локальной разработки, прикреплённый service account на Google Cloud, или `GOOGLE_APPLICATION_CREDENTIALS` для файла ключа. Workload Identity Federation Google и impersonation service account тоже работают через Application Default Credentials. Идентичность, которая делает вызовы, нуждается в `roles/claude.user` на проекте.

**Здесь нет API keys.** Клиенты SDK игнорируют `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN` и `ANTHROPIC_BASE_URL`, и Claude Console не может создать ключи для этой организации.

---

## Что сказать пользователям

- Считайте это Claude API: разделы этого skill про Claude API применяются, кроме случаев, где этот файл или `shared/platform-availability.md` говорит иное. **Не** применяйте ограничения возможностей Vertex AI и не используйте `AnthropicVertex`.
- Настройка создаёт новую организацию Anthropic, отдельную от любой, которая уже есть у компании. Workspaces и настройки Console не переносятся, а files, skills, batches и ресурсы Managed Agents остаются в старой организации. Соглашение Zero Data Retention тоже не переносится, и beta, ограниченная выбранными организациями, нуждается в том же доступе на новой.
- Managed Agents здесь работает через клиент выше. Доступ проверяется при создании сессии или deployment, а не пока они выполняются, поэтому отзыв доступа идентичности ни то, ни другое не останавливает. Чтобы остановить работающую сессию, отправьте ей событие `user.interrupt` само по себе; когда она `idle`, её можно архивировать или удалить. Чтобы остановить deployment, поставьте на паузу или архивируйте: он не перепроверяет доступ создателя на каждом запланированном запуске. MCP tunnels недоступны. Для self-hosted workers, которых вы пишете сами здесь, см. `shared/managed-agents-self-hosted-sandboxes.md` -> What changes vs `cloud`; шаги этого файла для ключей environment и готовых workers здесь не применяются.
- Большая часть Admin API здесь не предлагается (`shared/admin-api.md` -> Platform Restrictions). Из предопределённых ролей только `roles/claude.admin` может открыть Claude Console, которую достигают из консоли Google Cloud. Когда задачу можно сделать либо в Console, либо через API или `ant`, используйте API или `ant`.
- У этого skill нет цен за токен для этой платформы, и применяются ли first-party цены из SKILL.md, неизвестно. US-only inference (`inference_geo: "us"`) имеет тот же множитель 1.1x, что и на Claude API.
- **403** может прийти от Google: проверьте, что `claude.googleapis.com` включён на проекте и что вызывающий имеет `roles/claude.user` или `roles/claude.admin` (маршруты уровня организации требуют `roles/claude.admin`). Если оба в порядке, см. `shared/error-codes.md` -> 403 Forbidden. 404 `not_found_error` для модели значит, что у организации нет к ней доступа, поэтому используйте другую модель.
- Переход с Vertex AI: сделайте первичную настройку и выдайте `roles/claude.user`, затем замените клиент, задайте project и workspace ID и замените `@` перед датой в более старых model ID на дефис. У региональных и multi-region endpoints Vertex AI здесь нет соответствия (location остаётся `global`), поэтому сначала проверьте требования к расположению данных. Для US-only inference задайте `inference_geo: "us"` на каждом запросе.
