# Claude API - PHP

> **Примечание:** PHP SDK это официальный SDK Anthropic для PHP. Beta tool runner доступен через `$client->beta->messages->toolRunner()`. Помощники structured output поддерживаются через классы `StructuredOutputModel`. Agent SDK недоступен. Клиенты Bedrock, Vertex AI и Foundry поддерживаются. Как минимум до 1.22.0 у `MantleClient` и `Foundry\Client` нет `->beta`, и они не принимают классы `StructuredOutputModel`, поэтому с ними используйте ручной tool loop и сырую схему.

## Установка

```bash
composer require "anthropic-ai/sdk" "guzzlehttp/guzzle"
```

## Инициализация клиента

```php
use Anthropic\Client;

// Reads ANTHROPIC_API_KEY from the environment, or another configured credential such as an `ant auth login` profile
$client = new Client();
```

Таймауты, повторы, сырые ответы и заголовки, постраничный список: `php/claude-api/client-options.md`.

### Amazon Bedrock

```php
use Anthropic\Bedrock\MantleClient;

// Messages-API Bedrock endpoint. Reads AWS credentials from env, which needs `composer require aws/aws-sdk-php`.
$client = new MantleClient(awsRegion: 'us-east-1');
```

ID моделей на Bedrock получают префикс `anthropic.`, например `model: 'anthropic.claude-opus-5-5'`. Claude Opus 5.6, Claude Sonnet 5.6, Claude Fable 5.2 и Claude Mythos 5.2 на этом клиенте нет (SKILL.md -> Amazon Bedrock).

Для модели старше Claude 4.7 закрепите `anthropic-ai/sdk` на 0.x (`composer require "anthropic-ai/sdk:^0.61"`): 1.0.0 и новее отправляют версию API `2026-10-21`, которую Bedrock принимает только для Claude 4.7 и новее (SKILL.md -> Amazon Bedrock).

### Google Vertex AI

```php
use Anthropic\Vertex;

// Needs `composer require google/auth`. Constructor is private.
$client = Vertex\Client::fromEnvironment(
    region: 'global',
    projectId: 'my-project-id',
);
```

### Microsoft Foundry

```php
use Anthropic\Foundry;

// Constructor is private. baseUrl or resource is required.
// Reads the key from ANTHROPIC_FOUNDRY_API_KEY.
$client = Foundry\Client::fromEnvironment(
    baseUrl: 'https://<resource>.services.ai.azure.com/anthropic/v1',
);
```

---

## Базовый запрос Message

```php
$message = $client->messages->create(
    model: 'claude-opus-5-6',
    maxTokens: 16000,
    messages: [
        ['role' => 'user', 'content' => 'What is the capital of France?'],
    ],
);

// content is an array of polymorphic blocks (TextBlock, ToolUseBlock,
// ThinkingBlock). Accessing ->text on content[0] without checking the block
// type will throw if the first block is not a TextBlock (e.g., when extended
// thinking is enabled and a ThinkingBlock comes first). Always guard:
foreach ($message->content as $block) {
    if ($block->type === 'text') {
        echo $block->text;
    }
}
```

Если нужен только первый текстовый блок:

```php
foreach ($message->content as $block) {
    if ($block->type === 'text') {
        echo $block->text;
        break;
    }
}
```

---

## Extended Thinking

**Adaptive thinking это рекомендуемый режим для моделей Claude 4.6+.** Claude динамически решает, когда и сколько думать.

```php
use Anthropic\Messages\ThinkingBlock;

$message = $client->messages->create(
    model: 'claude-opus-5-6',
    maxTokens: 16000,
    thinking: ['type' => 'adaptive', 'display' => 'summarized'], // display opt-in: default is omitted (empty thinking text) on Fable 5/5.1/5.2, Mythos 5/5.1/5.2, Opus 4.7+, and Sonnet 5+
    messages: [
        ['role' => 'user', 'content' => 'Solve: 27 * 453'],
    ],
);

// ThinkingBlock(s) precede TextBlock in content
foreach ($message->content as $block) {
    if ($block instanceof ThinkingBlock) {
        echo "Thinking:\n{$block->thinking}\n\n";
        // $block->signature is an opaque string - preserve verbatim if
        // passing thinking blocks back in multi-turn conversations
    } elseif ($block->type === 'text') {
        echo "Answer: {$block->text}\n";
    }
}
```

> **Fable / Mythos 5/5.1/5.2, Opus 4.6+ и Sonnet 4.6+:** используйте adaptive thinking (выше). `['type' => 'enabled', 'budgetTokens' => N]` убран на Fable / Mythos 5/5.1/5.2, Opus 4.7+ и Sonnet 5+ (400, если отправлен); устарел на Opus 4.6 и Sonnet 4.6.
> **Claude Opus 5.6, Claude Sonnet 5.6, Claude Opus 5.5:** thinking всегда включён: опустите `thinking:` (или отправьте `['type' => 'adaptive']`, что эквивалентно); `['type' => 'disabled']` возвращает 400 на любом effort, как и thinking budget. Управляйте глубиной через effort в `outputConfig:`: на этих моделях значение по умолчанию `medium`, тогда как Claude Opus 5 по умолчанию использует `high`.
> **Claude Opus 5:** thinking включён по умолчанию: если опустить `thinking:`, запускается adaptive (`['type' => 'adaptive']` эквивалентен), в отличие от Opus 4.8/4.7, где опускание означало отсутствие thinking. `['type' => 'disabled']` принимается только при effort `high` или ниже; сочетание с `xhigh`/`max` возвращает 400.
> **Более старые модели:** используйте `thinking: ['type' => 'enabled', 'budgetTokens' => N]` (бюджет должен быть < `maxTokens`, минимум 1024).

Для проверки также работает `$block->type === 'thinking'`; `instanceof` сужает тип для PHPStan.

---

## Prompt Caching

`system:` принимает массив текстовых блоков; задайте `cacheControl` на последнем блоке. Синтаксис формы массива (ключи camelCase) идиоматичен. Паттерны размещения и чеклист аудита тихих инвалидаторов: см. `shared/prompt-caching.md`.

```php
$message = $client->messages->create(
    model: 'claude-opus-5-6',
    maxTokens: 16000,
    system: [
        ['type' => 'text', 'text' => $longSystemPrompt, 'cacheControl' => ['type' => 'ephemeral']],
    ],
    messages: [['role' => 'user', 'content' => 'Summarize the key points']],
);
```

Для TTL 1 час: `'cacheControl' => ['type' => 'ephemeral', 'ttl' => '1h']`. Также есть верхнеуровневый `cacheControl:` на `messages->create(...)`, который автоматически ставится на последний кэшируемый блок.

Проверяйте попадания через `$message->usage->cacheCreationInputTokens` / `$message->usage->cacheReadInputTokens`.

---

## Stop Details

Когда `stopReason` равен `'refusal'`, ответ включает структурированный `stopDetails`:

```php
if ($message->stopReason === 'refusal' && $message->stopDetails !== null) {
    echo "Category: " . $message->stopDetails->category . "\n";     // e.g. "cyber", "bio", "reasoning_extraction", "frontier_llm", or null - see docs for the full set
    echo "Explanation: " . $message->stopDetails->explanation . "\n";
}
```

**Refusal fallbacks (Claude Fable 5.2): по умолчанию включайте явно.** Fallbacks являются opt-in: без них отказанный запрос просто останавливается. Новый код `claude-fable-5-2` должен по умолчанию включать серверный параметр `fallbacks` (beta-заголовок `server-side-fallback-2026-07-01`, fallback-модель `claude-opus-4-8`, на вызове beta messages). Передайте `fallbacks: [['model' => 'claude-opus-4-8']], betas: ['server-side-fallback-2026-07-01']` в `$client->beta->messages->create()`. Для провайдеров без серверной поддержки SDK сам повторяет вызовы `->beta->messages`: дайте клиенту `requestOptions: ['middleware' => [new RefusalFallbackMiddleware([['model' => 'claude-opus-4-8']])]]`, используя ID модели этого провайдера, и передайте один `new BetaFallbackState()` на диалог как `requestOptions: ['fallbackState' => $state]` (оба в `Anthropic\Lib\Middleware`; на `MantleClient` и `Foundry\Client` напишите повтор сами). Полная семантика в `shared/model-migration.md` -> Migrating to Claude Fable 5.1 -> `refusal` stop reason.

---

## Тип ошибки

`APIStatusException` предоставляет свойство `->type` для программной классификации ошибок:

```php
try {
    $client->messages->create(...);
} catch (\Anthropic\Core\Exceptions\APIStatusException $e) {
    echo $e->type?->value;  // "rate_limit_error", "overloaded_error", etc.
}
```
