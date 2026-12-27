# Content Blocks and HTTP Details - C#

Каждый пример ниже это полный `Program.cs`, кроме фрагмента результата поиска.

## Vision

`Content` принимает `List<ContentBlockParam>`; голый `[...]` там даёт ошибку CS9174. `Source` изображения это `Base64ImageSource`, `UrlImageSource` или `FileImageSource` (id Files API).

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using Anthropic;
using Anthropic.Models.Messages;

AnthropicClient client = new();

string imageData = Convert.ToBase64String(File.ReadAllBytes("chart.png"));

var response = await client.Messages.Create(new MessageCreateParams
{
    Model = "claude-opus-5-6",
    MaxTokens = 1024,
    Messages =
    [
        new UserMessageParam
        {
            Content = new List<ContentBlockParam>
            {
                new ImageBlockParam { Source = new Base64ImageSource { Data = imageData, MediaType = MediaType.ImagePng } },
                new ImageBlockParam { Source = new UrlImageSource { Url = "https://example.com/chart.jpg" } },
                new TextBlockParam { Text = "What is in these images?" },
            },
        },
    ],
});

foreach (var text in response.Content.Select(b => b.Value).OfType<TextBlock>())
{
    Console.WriteLine(text.Text);
}
```

## Citations

Включайте цитаты на документ через `Citations = new CitationsConfigParam { Enabled = true }`. `TextBlock.Citations` равен null, когда блок ничего не цитирует. Каждый элемент это union `TextCitation`: делайте switch по `.Value` или вызывайте `TryPickCitationCharLocation`, `TryPickCitationPageLocation`, `TryPickCitationContentBlockLocation`, `TryPickCitationsSearchResultLocation` или `TryPickCitationsWebSearchResultLocation`. У последних двух `Citations` во множественном числе.

```csharp
using System;
using System.Collections.Generic;
using Anthropic;
using Anthropic.Models.Messages;

AnthropicClient client = new();

var response = await client.Messages.Create(new MessageCreateParams
{
    Model = "claude-opus-5-6",
    MaxTokens = 1024,
    Messages =
    [
        new UserMessageParam
        {
            Content = new List<ContentBlockParam>
            {
                new DocumentBlockParam
                {
                    Source = new PlainTextSource("The grass is green. The sky is blue."),
                    Title = "My Document",
                    Citations = new CitationsConfigParam { Enabled = true },
                },
                new TextBlockParam { Text = "What color is the grass?" },
            },
        },
    ],
});

foreach (var block in response.Content)
{
    if (!block.TryPickText(out var text)) continue;
    Console.WriteLine(text.Text);

    foreach (var citation in text.Citations ?? [])
    {
        switch (citation.Value)
        {
            case CitationCharLocation c:       // plain text documents
                Console.WriteLine($"{c.CitedText} (chars {c.StartCharIndex}-{c.EndCharIndex})");
                break;
            case CitationPageLocation p:       // PDFs
                Console.WriteLine($"{p.CitedText} (pages {p.StartPageNumber}-{p.EndPageNumber})");
                break;
            case CitationContentBlockLocation b:   // custom content documents
                Console.WriteLine($"{b.CitedText} (blocks {b.StartBlockIndex}-{b.EndBlockIndex})");
                break;
            case CitationsSearchResultLocation s:  // search_result blocks
                Console.WriteLine($"{s.CitedText} ({s.Source})");
                break;
        }
    }
}
```

Результат поиска кладётся в тот же `List<ContentBlockParam>`:

```csharp
new SearchResultBlockParam
{
    Source = "https://docs.example.com/api",
    Title = "API Reference",
    Content = [new() { Text = "Rate limit: 1000 requests per hour." }],
    Citations = new() { Enabled = true },
},
```

## Системные сообщения в середине диалога

Добавьте `SystemMessageParam` в `Messages` сразу после user-сообщения, как последний элемент или перед ходом assistant, и оставьте `System` как было. Beta-путь использует `BetaSystemMessageParam`.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using Anthropic;
using Anthropic.Models.Messages;

AnthropicClient client = new();

List<MessageParam> messages = [new UserMessageParam { Content = "Review process() in utils.py." }];
var first = await client.Messages.Create(new MessageCreateParams
{
    Model = "claude-opus-5-6", MaxTokens = 1024, System = "You are a code reviewer.", Messages = messages,
});

messages.Add(new AssistantMessageParam { Content = first.Content.Select(b => new ContentBlockParam(b.Json)).ToList() });
messages.Add(new UserMessageParam { Content = "Now review the calling code." });
messages.Add(new SystemMessageParam { Content = "From now on, include type annotations." });

var second = await client.Messages.Create(new MessageCreateParams
{
    Model = "claude-opus-5-6", MaxTokens = 1024, System = "You are a code reviewer.", Messages = messages,
});
Console.WriteLine(second.ID);
```

## Заголовки запросов

`ClientOptions.ExtraHeaders` отправляет заголовок на каждом запросе, а `WithOptions` делает то же на копии клиента. `new AnthropicClient { ExtraHeaders = ... }` не компилируется. С API-ключом установка `ANTHROPIC_WORKSPACE_ID` не отправляет заголовок.

```csharp
using System;
using System.Collections.Generic;
using Anthropic;
using Anthropic.Core;
using Anthropic.Models.Messages;

// Every request from this client:
AnthropicClient client = new(new ClientOptions
{
    ExtraHeaders = new Dictionary<string, string> { ["anthropic-workspace-id"] = "wrkspc_..." },
});

// A copy with other headers; the original client is unchanged:
var otherWorkspace = client.WithOptions(options => options with
{
    ExtraHeaders = new Dictionary<string, string> { ["anthropic-workspace-id"] = "wrkspc_other" },
});

var message = await otherWorkspace.Messages.Create(new MessageCreateParams
{
    Model = "claude-opus-5-6",
    MaxTokens = 1024,
    Messages = [new UserMessageParam { Content = "Hello" }],
});
Console.WriteLine(message.ID);
```

## Заголовки ответов

Поставьте `WithRawResponse` после клиента, чтобы получить HTTP-ответ, затем `Deserialize()` для обычного объекта. Заголовки rate limit называются `anthropic-ratelimit-*`, а request id находится в `RequestID`.

```csharp
using System;
using Anthropic;
using Anthropic.Models.Messages;

AnthropicClient client = new();

using var response = await client.WithRawResponse.Messages.Create(new MessageCreateParams
{
    Model = "claude-opus-5-6",
    MaxTokens = 1024,
    Messages = [new UserMessageParam { Content = "Hello" }],
});

if (response.TryGetHeaderValues("anthropic-ratelimit-requests-remaining", out var values))
{
    Console.WriteLine(string.Join(", ", values));
}
Console.WriteLine(response.RequestID);

Message message = await response.Deserialize();
Console.WriteLine(message.ID);
```
