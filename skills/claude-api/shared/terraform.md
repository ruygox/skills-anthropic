# Terraform Provider

В проекте, который ещё не использует Terraform, `ant apply` рекомендуемый способ управлять ресурсами Managed Agents (`shared/anthropic-cli.md`).

Провайдер в beta, поэтому ожидайте breaking changes. Для настройки и поведения каждого ресурса начните с [документации Terraform provider](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform.md) и следуйте её ссылкам. Аргументы берите со страницы каждого ресурса на [Terraform Registry](https://registry.terraform.io/providers/anthropics/anthropic/latest/docs) или в `docs/resources/` в [репозитории провайдера](https://github.com/anthropics/terraform-provider-anthropic), где также есть рабочие конфигурации в `examples/`. Не копируйте тела API-запросов, потому что формы могут отличаться: записи `tools` агента ключеваны по типу, как в `{ agent_toolset_20260401 = {} }`.

## Блок provider

```hcl
terraform {
  required_providers {
    anthropic = {
      source  = "anthropics/anthropic"
      version = "~> 0.3.0" # replace with the newest minor version on the Registry
    }
  }
}

variable "organization_id" {
  type = string
}

provider "anthropic" {
  organization_id = var.organization_id
}
```

- Официален только `anthropics/anthropic`. Провайдер работает с учётными данными пользователя, поэтому не принимайте похожий. Каждый модуль, который использует провайдер, повторяет эту запись `required_providers` (без `version`, который принадлежит корню), иначе `terraform init` пытается `hashicorp/anthropic` и останавливается.
- Используйте Terraform 1.11 или позже, которого требуют write-only secrets, и коммитьте `.terraform.lock.hcl`.
- На Claude API `organization_id` обязателен, и задаёт его только блок provider, поэтому передавайте его через объявленную переменную (`TF_VAR_organization_id`). ID это UUID на странице Organization settings Claude Console, который также показывает `ant auth status` после входа. `workspace_id` необязателен и не выбирает workspace: это делают учётные данные, и провайдер останавливается, если они расходятся. Исключение, с провайдера 0.2.0: API key (не Admin API key), не привязанный к workspace, который действует в том одном, который называет `workspace_id`.
- Для Claude Platform on AWS задайте `platform = "aws"`, `aws_region`, `aws_account_id` и `workspace_id`. Для Claude Models on Google Cloud (Anthropic managed) задайте `platform = "google_cloud"`, `google_cloud_project` и `workspace_id`. На обеих платформах `organization_id` и `profile` отвергаются, провайдер использует облачные учётные данные вместо тех, что ниже, и доступно меньше ресурсов: см. документацию Terraform provider.
- Для [Claude Managed Agents on Amazon Bedrock](https://platform.claude.com/docs/en/managed-agents/amazon-bedrock.md) задайте `platform = "bedrock"`, `aws_region` и `aws_account_id`, не указывайте `organization_id` и используйте только типы Amazon Bedrock, перечисленные ниже. Снимите `AWS_BEARER_TOKEN_BEDROCK`, иначе провайдер остановится. Запускайте Terraform от IAM role, не от IAM user. Модель агента это ID inference profile, например `us.anthropic.claude-sonnet-5-5`. Чтобы агент использовал memory store, добавьте `{ memory_toolset_20261030 = {} }` в его `tools`.

## Учётные данные на Claude API

- **В пайплайне** используйте профиль Workload Identity Federation, выбранный через `ANTHROPIC_PROFILE`. Не используйте вместо него переменные федерации (`ANTHROPIC_FEDERATION_RULE_ID` и остальные): они падают там, где API принимает identity token только один раз, как на GitHub Actions по умолчанию, потому что `terraform apply` подключается дважды, а профиль сохраняет access token для второго соединения.
- **За терминалом** пусть пользователь войдёт через `ant auth login` (`shared/anthropic-cli.md`).
- **Используйте API key** только если ни то, ни другое не работает. Держите ключи и токены вне блока provider: сохранённый plan их хранил бы.
- **Экспортированный `ANTHROPIC_API_KEY` или `ANTHROPIC_AUTH_TOKEN`** молча побеждает каждый профиль, если блок не задаёт `profile`. Полный порядок поиска: [документация Terraform provider](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform/behavior#credential-lookup-order).
- **Ресурсы организации** требуют учётных данных уровня организации, таких как `ant auth login --profile admin --scope org:admin --base-url https://api.anthropic.com`, которые работают только для admin организации и также делают `admin` активным профилем, поэтому сначала запишите тот, который `ant profile list` помечает `*`. Существующий профиль сохраняет base URL первого входа, поэтому после этого также выполните `ant profile set base_url https://api.anthropic.com --profile admin`. Если `ANTHROPIC_BASE_URL` называет прокси или шлюз, начинайте каждую команду Terraform с `env -u ANTHROPIC_BASE_URL`, иначе провайдер может отправить admin-токен туда. Блок, который его использует, не может задать `workspace_id`, кроме исключения API key выше. Профиль входа или федерации без `org:admin` не видит ресурсы service account или federation, поэтому plan, apply или destroy, который до них доходит, останавливается с ошибкой и оставляет их в state. Ошибка не значит, что их нет, поэтому не очищайте её через `terraform state rm`. Дайте блоку provider, который ими управляет, учётные данные с `org:admin` и снова сделайте plan: если какие-то действительно пропали, plan предложит их создать. В пайплайне используйте правило федерации со scope `org:admin`, которое может создать только Claude Console, нацеленное на service account, у которого `organization_role` равен `admin`. Из типов организаций, перечисленных ниже, Admin API key покрывает только workspaces, участников workspace и внешние ключи.
- **Ресурсы Managed Agents** требуют учётных данных, которые действуют в одном workspace: обычный `ant auth login`, профиль федерации со scope `workspace:developer`, API key, привязанный к workspace, или непривязанный с заданным `workspace_id`. После admin-входа выполните `ant profile activate <profile>` с профилем, который вы записали, или с другим входом workspace, если ни один или `admin` не был помечен. Если входа workspace нет, выполните `ant auth login --profile default`.
- **Для обоих видов в одной конфигурации,** когда workspace уже существует, добавьте второй блок provider с `alias = "admin"`, `organization_id` и `profile`, который называет профиль уровня организации (`admin` после входа выше), и задайте `provider = anthropic.admin` на каждом ресурсе и data source организации. За терминалом блок без alias использует активный профиль, поэтому это должен быть вход workspace.

## Пример: агент и его environment

Где API принимает `{"type": "auto"}`, провайдер принимает `{ auto = {} }`. Записи `configs` toolset ключеваны по имени инструмента. При `auto` вызов может приостановиться, пока ваш клиент его не одобрит или не отклонит (`shared/managed-agents-client-patterns.md` Pattern 4).

```hcl
resource "anthropic_beta_environment" "dev" {
  name   = "my-dev-env"
  config = { cloud = { networking = { limited = {} } } } # add allowed_hosts, allow_package_managers or allow_mcp_servers only if the job needs them
}

resource "anthropic_beta_agent" "assistant" {
  name  = "Coding Assistant"
  model = { id = "claude-opus-5-6" }
  tools = [{
    agent_toolset_20260401 = {
      default_config = { permission_policy = { auto = {} } }
      configs = [
        { web_fetch = { enabled = false } },
        { web_search = { enabled = false } },
      ]
    }
  }]
}

output "agent_id" { value = anthropic_beta_agent.assistant.id }
output "environment_id" { value = anthropic_beta_environment.dev.id }
```

## Ресурсы

| Вид | Типы (остальное и data sources перечисляет Registry) |
| --- | --- |
| Managed Agents | `anthropic_beta_agent`, `anthropic_beta_environment`, `anthropic_beta_vault`, `anthropic_beta_vault_credential`, `anthropic_beta_memory_store`, `anthropic_beta_memory`, `anthropic_beta_deployment`, `anthropic_skill` |
| Managed Agents on Amazon Bedrock | `anthropic_beta_bedrock_agent`, `anthropic_beta_bedrock_memory_store`, `anthropic_beta_bedrock_memory` |
| Организация | `anthropic_workspace`, `anthropic_workspace_member`, `anthropic_service_account`, `anthropic_workspace_service_account`, `anthropic_federation_issuer`, `anthropic_federation_rule`, `anthropic_federation_rule_workspace`, `anthropic_external_key` |

- Terraform не создаёт сессии. Их запускает приложение, или deployment по своему расписанию, поэтому выводите ID, которые нужны сессии.
- Один `terraform apply` не может и создать workspace, и управлять ресурсами Managed Agents в нём, потому что провайдер входит до plan, и учётные данные решают workspace. Разделите их на две конфигурации. Запускайте вторую с учётными данными для нового workspace и задайте `workspace_id` в её блоке provider, чтобы провайдер остановился, если учётные данные действуют где-то ещё. Эти учётные данные могут прийти из `ant auth login --profile <new name> --workspace-id <id>` или из правила федерации, которое первая конфигурация создаёт для этого workspace. С правилом первая конфигурация также должна добавить service account правила в workspace через `anthropic_workspace_service_account`.
- Сначала покажите пользователю plan. Запускайте `terraform apply` или `terraform destroy`, или выключайте защиту, только когда они согласятся.
- [`deletion_protection`](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform/behavior#deletion-protection) включён по умолчанию, но не у каждого типа. Уничтожение или замена защищённого ресурса падает, пока отдельный apply не выключит защиту. Уничтожение skill удаляет каждую версию. Уничтожение workspace архивирует его навсегда и завершает его API keys. Для других типов см. эту страницу и Registry.
- State хранит system prompts, содержимое памяти и inline-файлы skill открытым текстом, поэтому храните его в зашифрованном backend с контролем доступа. Секреты идут в write-only аргументы, чьи имена заканчиваются на `_wo`. Подавайте их из переменных, объявленных с `ephemeral = true`, задайте соответствующий `_wo_version` и меняйте его, чтобы отправить новое значение.
