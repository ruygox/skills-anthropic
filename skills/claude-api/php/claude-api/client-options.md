# Client Options - PHP

## Таймауты и повторы

У `new Client()` нет аргументов `timeout:` или `maxRetries:`: оба задаются в `requestOptions:`. SDK не применяет `'timeout'`, поэтому эта опция сама по себе ничего не меняет. Настоящий таймаут задаётся на HTTP-клиенте:

```php
use Anthropic\Client;
use GuzzleHttp\Client as GuzzleClient;

$client = new Client(requestOptions: [
    'transporter' => new GuzzleClient(['timeout' => 5.0]),  // seconds
    'maxRetries' => 2,  // the default
]);
```

`requestOptions:` также работает на отдельный запрос, на `create()` и других методах. Попытка с истёкшим таймаутом повторяется, поэтому реальное время может достичь таймаута, умноженного на (`maxRetries` + 1), плюс backoff. Затем вызов бросает `Anthropic\Core\Exceptions\APIConnectionException`. На `createStream()` таймаут ограничивает только ожидание начала ответа. Чтобы задать его там на отдельный запрос, используйте `'streamingTransporter' => new GuzzleClient(['timeout' => 5.0, 'stream' => true])`: `'transporter'` игнорируется, а без `'stream' => true` ничего не приходит, пока не придёт весь ответ, и таймаут ограничивает весь поток. Чтобы ограничить зависание посередине потока, также задайте `'read_timeout'` на клиенте Guzzle; эта ошибка приходит от HTTP-клиента, а не от SDK.

## Заголовки запросов

Для ключа, который не привязан к одному workspace, передавайте `workspaceID:` на каждом вызове `create()`, или задайте заголовок для всего клиента через middleware. Заголовок middleware также доходит до tool runner и методов Managed Agents, а `workspaceID:` на вызове всё равно побеждает его. Не используйте для этого `extraHeaders` клиента: tool runner и методы Managed Agents отправляют свои `extraHeaders`, которые заменяют клиентские.

```php
use Psr\Http\Message\RequestInterface;
use Psr\Http\Message\ResponseInterface;

$workspaceMiddleware = function (RequestInterface $request, callable $next): ResponseInterface {
    if (!$request->hasHeader('anthropic-workspace-id')) {
        $request = $request->withHeader('anthropic-workspace-id', 'wrkspc_...');
    }

    return $next($request);
};

$client = new Client(requestOptions: ['middleware' => [$workspaceMiddleware]]);
```

## Сырые ответы и заголовки

`->raw` возвращает HTTP-ответ. Его методы принимают один массив обычных camelCase-ключей, а не именованные аргументы, и `parse()` даёт обычный результат:

```php
$response = $client->messages->raw->create([
    'model' => 'claude-opus-5-6',
    'maxTokens' => 1024,
    'messages' => [['role' => 'user', 'content' => 'Hello']],
]);

echo $response->getHeaderLine('anthropic-ratelimit-requests-remaining'), "\n";
echo $response->getHeaderLine('anthropic-ratelimit-tokens-reset'), "\n";
$message = $response->parse();
```

`$client->beta->messages->raw` работает так же, с ключом `'betas'`. Метода `withRawResponse()` нет. При ошибке читайте заголовки из `$e->response` исключения.

## Постраничный список

Вызов списка возвращает страницу, и `foreach` по странице выдаёт страницы, а не элементы. Используйте `pagingEachItem()`, чтобы получить все элементы, или `getItems()` только для текущей страницы:

```php
foreach ($client->models->list()->pagingEachItem() as $model) {
    echo $model->id, "\n";
}
```

`$client->models->retrieve($id)` получает одну модель; её `maxInputTokens` это окно контекста.
