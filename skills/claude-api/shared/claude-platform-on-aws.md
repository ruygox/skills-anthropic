# Claude Platform on AWS

Доступ к Claude Developer Platform **под управлением Anthropic** через инфраструктуру AWS: аутентификация SigV4, контроль доступа AWS IAM и биллинг AWS Marketplace. Поскольку платформой управляет Anthropic, **поверхность API совпадает с first-party с паритетом в тот же день**: исключения по возможностям см. в `shared/platform-availability.md` (единственный источник истины; не полагайтесь на встроенный список исключений здесь). Model ID это голые first-party строки (`claude-opus-5-6`, `claude-sonnet-5-6`): **без префикса провайдера**.

> **Это не то же самое, что Amazon Bedrock.** Bedrock управляется партнёром (AWS запускает сервис; графики релизов различаются, подмножество возможностей, model ID с префиксом `anthropic.`). Claude Platform on AWS и Bedrock сосуществуют; выбирайте по тому, нужны ли AWS-нативные IAM/биллинг с полным паритетом API Anthropic (эта страница) или собственная экосистема Bedrock.

---

## Клиент и установка

| Язык | Установка | Клиент |
|---|---|---|
| Python | `pip install -U "anthropic[aws]"` | `from anthropic import AnthropicAWS` -> `AnthropicAWS()` |
| TypeScript | `npm install @anthropic-ai/aws-sdk` | `import AnthropicAws from "@anthropic-ai/aws-sdk"` -> `new AnthropicAws()` |
| Go | `go get github.com/anthropics/anthropic-sdk-go/v2` | `import anthropicaws "github.com/anthropics/anthropic-sdk-go/v2/aws"` -> `anthropicaws.NewClient(ctx, anthropicaws.ClientConfig{})` |
| C# | `dotnet add package Anthropic.Aws` | `new AnthropicAwsClient()` |
| Java | `com.anthropic:anthropic-java-aws`, рядом с `anthropic-java` той же версии | `import com.anthropic.aws.backends.AwsBackend;` -> `AnthropicOkHttpClient.builder().backend(AwsBackend.fromEnv()).build()` |
| Ruby | `gem install anthropic aws-sdk-core` | `Anthropic::AWSClient.new(aws_region: "...", workspace_id: "...")`, или `Anthropic::AWSClient.new` с двумя значениями ниже в окружении. `AWS` заглавными: `AwsClient` это `NameError` |
| PHP | `composer require anthropic-ai/sdk aws/aws-sdk-php` | `new Anthropic\Aws\Client(awsRegion: '...', workspaceId: '...')`, или `new Anthropic\Aws\Client()` с двумя значениями ниже в окружении |
| Rust | `cargo add anthropic --features aws` | `anthropic::platforms::aws::Client::from_env()?` |
| CLI `ant` | См. `shared/anthropic-cli.md` -> Install and auth | Клиент конструировать не нужно: при двух значениях ниже команды `ant`, кроме `ant beta:worker`, идут на Claude Platform on AWS. Отсутствующий workspace ID не бросает исключение, поэтому подтвердите через `ant auth status` |

После конструирования **используйте клиент точно так же, как `Anthropic()`**: `client.messages.create(...)`, `client.beta.sessions.*` и т.д., с голыми model ID.

```python
from anthropic import AnthropicAWS

client = AnthropicAWS()  # region + workspace_id from env; see below
client.messages.create(
    model="claude-opus-5-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello"}],
)
```

---

## Обязательная конфигурация

Два значения должны быть доступны (аргументы конструктора или окружение): **для обоих нет запасного умолчания**:

| Значение | Переменная окружения | Примечания |
|---|---|---|
| AWS region | `AWS_REGION` | Обязателен. В отличие от `AnthropicBedrock`, нет запасного `us-east-1`. |
| Workspace ID | `ANTHROPIC_AWS_WORKSPACE_ID` | Обязателен. Направляет запросы в ваш workspace Claude. |

Шаблон endpoint: `https://aws-external-anthropic.{region}.api.aws/v1/...`. Запросы подписываются SigV4 с именем сервиса `aws-external-anthropic`.

## Аутентификация

Клиент разрешает учётные данные AWS по стандартной цепочке приоритета: явные аргументы конструктора -> окружение (`AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`/`AWS_SESSION_TOKEN`) -> общий профиль -> assumed role / instance metadata.

**Краткоживущие API keys** также поддерживаются для случаев, где SigV4 непрактичен (например браузер, простые скрипты). Выпустите один пакетом token-generator для языка; передайте его как `api_key` на клиенте. Время жизни это **меньшее из** запрошенной длительности, истечения нижележащих учётных данных и **12 часов**. Имена пакетов и детали IAM: получите страницу Claude Platform on AWS из `shared/live-sources.md`.

---

## Что сказать пользователям

- Считайте это first-party: каждый раздел этого skill применяется без изменений. **Не** применяйте маску доступности возможностей Bedrock. Только три отличия Managed Agents: (1) сессия может работать автономно (без пользовательских событий) не больше **6 часов**, после чего нужна повторная аутентификация: отправьте любое событие роли user, чтобы продолжить; (2) сессии на **self-hosted** environments **не могут прикреплять memory stores** (отвергается при создании сессии): облачные environments прикрепляют их как обычно; (3) self-hosted workers аутентифицируются через IAM/SigV4 или API key AWS Console плюс managed policy `AnthropicSelfHostedEnvironmentAccess`: ключи environment, сгенерированные в Console, не работают против AWS endpoint.
- Model ID голые (`claude-opus-5-6`). **Не** добавляйте префикс `anthropic.`.
- Отсутствующий регион или `workspace_id` бросает исключение при конструировании клиента (запрос не отправляется). **403** значит, что запрос дошёл до сервера: проверьте **неверный** `workspace_id` или отсутствующее IAM action у principal. См. справочник IAM actions в `shared/live-sources.md`.
