# Доступность платформ

Какие возможности работают на какой платформе провайдера. **Эта таблица единственный источник истины в этом skill**: разделы по возможностям в других местах ссылаются сюда, а не повторяют доступность. Когда пишете код для сторонней платформы (Bedrock, Vertex, Foundry) или Claude Platform on AWS, сначала сверьтесь с этой таблицей; возможность, которая там не поддерживается, означает использовать first-party поверхность Claude API или другой подход.

Колонки: **1P** = first-party Claude API, **P-AWS** = Claude Platform on AWS (управляется Anthropic, паритет в тот же день), **Bedrock** = Amazon Bedrock, **Vertex** = Google Cloud Vertex AI, **Foundry** = Microsoft Foundry. Yes = GA, beta = beta, No = не поддерживается, unconfirmed = не проверялось ни в одну сторону на момент написания.

**Claude Fable 5.2 и Claude Mythos 5.2 на Amazon Bedrock:** Bedrock обслуживает их только на `bedrock-runtime`, поэтому колонка Bedrock не решает, что они поддерживают: страница этого endpoint (`shared/live-sources.md`) перечисляет, чего ему не хватает, кроме того, что automatic caching следует таблице ниже. Документация не перечисляет ни одну из этих моделей на Bedrock для on-demand, background или keep-tail compaction, helper compaction у tool runner, fallback credit, изменений инструментов посередине разговора или классов SDK, которые соединяют browser или computer use с вашим собственным браузером или рабочим столом, поэтому не рассчитывайте на них. Token counting тоже unconfirmed.

**Claude Opus 5.6 и Claude Sonnet 5.6** тоже только на `bedrock-runtime` (если документация не добавит Mantle), поэтому проверяйте страницу этого endpoint и для них. На Foundry Claude Opus 5.6 только Hosted on Anthropic, а у Claude Sonnet 5.6 оба варианта хостинга.

**У Claude Models on Google Cloud (Anthropic managed)** нет колонки: см. раздел после таблицы. Документация называет Claude на Vertex AI «Claude Models on Google Cloud (Google managed)».

| Возможность | 1P | P-AWS | Bedrock | Vertex | Foundry | Заметки |
|---|---|---|---|---|---|---|
| Messages, streaming, tool use | Yes | Yes | Yes | Yes | Yes | Ядро API |
| PDF input | Yes | Yes | Yes | Yes | Yes | |
| Structured outputs / strict tool use | Yes | Yes | Yes | Yes | Yes | Не для моделей Claude Fable или Claude Mythos в организации CMEK (`shared/tool-use-concepts.md`) |
| Adaptive thinking / effort | Yes | Yes | Yes | Yes | Yes | |
| Extended thinking | Yes | Yes | Yes | Yes | Yes | |
| Prompt caching (5m, 1h) | Yes | Yes | Yes | Yes | Yes | |
| Automatic prompt caching | Yes | Yes | Yes | Yes | Yes | На endpoint `bedrock-runtime` у Bedrock верхнеуровневый `cache_control` возвращает 400: используйте явные breakpoints там |
| Token counting | Yes | Yes | Yes | Yes | Yes | |
| Citations | Yes | Yes | Yes | Yes | Yes | |
| Search results content blocks | Yes | Yes | Yes | Yes | Yes | |
| Fine-grained tool streaming | Yes | Yes | Yes | Yes | Yes | Bedrock: документация перечисляет `eager_input_streaming` для всех моделей; более старые развёртывания (Opus 4.5/4.6, Sonnet 4.0/4.5, Haiku 4.5) возвращали 400 на поле |
| Compaction | beta | beta | beta | beta | beta | |
| Context editing | beta | beta | beta | beta | beta | |
| Message threads | beta | beta | No | No | beta | Beta `message-threads-2026-08-12`; server-side `fallbacks` с thread задокументированы только для Claude API |
| Async tools | Yes | Yes | Yes | Yes | Yes | Только custom tools; модели в `shared/async-tools.md` |
| Context windows (1M) | Yes | Yes | Yes | Yes | Yes | |
| `inference_geo` (data residency) | Yes | Yes | No | No | No | |
| **Server-side tools** | | | | | | |
| &nbsp;&nbsp;Web search | Yes | Yes | No | Yes | Yes | Vertex: только базовый `web_search_20250305` (без dynamic filtering `_20260209`). Foundry Hosted on Azure: только базовый `web_search_20250305` |
| &nbsp;&nbsp;Web fetch | Yes | Yes | No | No | Yes | Foundry Hosted on Azure: только базовый `web_fetch_20250910` |
| &nbsp;&nbsp;Code execution | Yes | Yes | No | No | Yes | Foundry: только развёртывания Hosted on Anthropic, Hosted on Azure возвращает 400 |
| &nbsp;&nbsp;Tool search | Yes | Yes | Yes | Yes | Yes | На endpoint `bedrock-runtime` у Bedrock: только InvokeModel API, не Converse |
| &nbsp;&nbsp;Advisor tool | beta | beta | No | No | No | |
| **Client-implemented tools** | | | | | | |
| &nbsp;&nbsp;Bash, text editor, memory | Yes | Yes | Yes | Yes | Yes | |
| &nbsp;&nbsp;Computer use | Yes | Yes | Yes | Yes | Yes | `computer_20251124` и более старые версии: beta на всех пяти платформах. Claude Opus 5.5 принимает только `computer_toolset_20260801` (GA, без beta-заголовка) на Claude API и Google Cloud, и всё ещё принимает `computer_20251124` на Amazon Bedrock (`shared/model-migration.md` -> Migrating to Claude Opus 5.5, breaking change 4). Claude Sonnet 5.5 принимает только toolset на Claude API и Google Cloud, но всё ещё принимает `computer_20251124` на Amazon Bedrock, и отвергает `computer_20250124` везде (`shared/model-migration.md` -> Migrating to Claude Sonnet 5.5, breaking change 4). Используйте toolset на Claude Opus 5.6 и Claude Sonnet 5.6, которые отвергают более ранние инструменты, также на Amazon Bedrock. Claude Fable 5.2 и Claude Mythos 5.2 отвергают `computer_20251124` везде, кроме Amazon Bedrock, и `computer_20250124` везде; они принимают toolset везде, где предлагается computer use |
| **Agentic / orchestration** | | | | | | |
| &nbsp;&nbsp;Agent Skills (Messages API) | Yes | Yes | No | No | Yes | Foundry: только развёртывания Hosted on Anthropic, Hosted on Azure возвращает 400 |
| &nbsp;&nbsp;Programmatic tool calling | Yes | Yes | No | No | Yes | Foundry: только развёртывания Hosted on Anthropic, Hosted on Azure возвращает 400 |
| &nbsp;&nbsp;MCP connector | beta | beta | No | No | beta | |
| &nbsp;&nbsp;Managed Agents | beta | beta | beta | No | No | Bedrock: другой клиент SDK и меньше возможностей (https://platform.claude.com/docs/en/managed-agents/amazon-bedrock.md) |
| &nbsp;&nbsp;Self-hosted sandboxes | beta | beta | No | No | No | P-AWS: worker аутентифицируется через IAM/SigV4 или API key из AWS Console + `AnthropicSelfHostedEnvironmentAccess` (ключи environment из Console там не работают); сессии на self-hosted environments не могут прикреплять memory stores; list endpoint `GET /v1/environments/{id}/work` не поддерживается, остальные work endpoints OK |
| OpenTelemetry tracing - SDK spans | beta | beta | beta | beta | beta | Выпускаются в приложении SDK (`shared/opentelemetry.md`) |
| OpenTelemetry tracing - API spans (destinations) | beta | beta | No | No | No | Destinations добавляются через Admin API или Console (на P-AWS через шлюз Amazon с SigV4 и IAM, или Console); Messages API и Managed Agents (`shared/opentelemetry.md`) |
| **API endpoints** | | | | | | |
| &nbsp;&nbsp;Message Batches | Yes | Yes | No | No | No | |
| &nbsp;&nbsp;Files API | Yes | Yes | No | No | Yes | Foundry: только развёртывания Hosted on Anthropic, Hosted on Azure возвращает 400 |
| &nbsp;&nbsp;Models API | Yes | Yes | No | No | No | |
| **Other** | | | | | | |
| &nbsp;&nbsp;Mid-conversation system messages | Yes | Yes | Yes | Yes | Yes | Claude Opus 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 4.8, Claude Fable 5, Claude Fable 5.1, Claude Fable 5.2, Claude Mythos 5, Claude Mythos 5.1, Claude Mythos 5.2, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5; не Claude Sonnet 5. InvokeModel API у Bedrock принимает их на меньшем числе моделей: нет ARN-versioned моделей и нет более старых моделей Mythos; его Converse API не принимает ни одного |
| &nbsp;&nbsp;Mid-conversation tool changes | beta | beta | beta | beta | beta | Те же модели, что у mid-conversation system messages. By reference: beta `mid-conversation-tool-changes-2026-07-01`. By value или by reference, на Claude API, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed) и Microsoft Foundry: beta `inline-tools-2026-09-15`. Bedrock: не через InvokeModel API, по документации |
| &nbsp;&nbsp;Turn-scoped (`clear_at`) system messages | beta | beta | beta | beta | beta | Те же модели, что у mid-conversation system messages; beta `mid-conversation-system-clear-at-2026-08-21` (на Bedrock/Vertex передавайте значение как beta) |
| &nbsp;&nbsp;Per-message `effort` (system message `output_config`) | beta | beta | beta | beta | beta | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Opus 5, Claude Opus 5.6, Claude Sonnet 5.6, Claude Opus 5.5, Claude Sonnet 5.5 и Claude Haiku 5.5 (только thinking on: 400 при `between_tools` на первой, `disabled` на второй); beta `mid-conversation-output-config-2026-07-01`; на Claude API и Google Cloud открыто любой организации, которая отправляет заголовок. Claude Platform on AWS: не модели Mythos. Claude in Amazon Bedrock: Claude Fable 5.1, Claude Mythos 5.1 и Claude Opus 5.5; через Bedrock InvokeModel API, Claude Opus 5.6, Claude Sonnet 5.6, Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1 и Claude Opus 5.5, со значением в массиве `anthropic_beta` тела запроса. Foundry: все модели выше, с Claude Opus 5.6 и моделями Fable и Mythos только на развёртываниях Hosted on Anthropic |
| &nbsp;&nbsp;`thinking.display: "updates"` | beta | beta | beta | beta | beta | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Sonnet 5.6, Claude Sonnet 5.5 (с adaptive thinking); beta `thinking-display-updates-2026-08-18` (передавайте значение beta по платформе); без неё `"updates"` отвергается как неизвестное значение `display` |
| &nbsp;&nbsp;Thinking block-binding controls | beta | beta | beta | beta | unconfirmed | `thinking.block_binding` + `input_transformations`; beta `thinking-binding-controls-2026-08-01` (то же имя beta на Claude API, Claude Platform on AWS, Bedrock и Vertex: Bedrock: заголовок `anthropic-beta` на Claude in Amazon Bedrock, поле тела `anthropic_beta` на InvokeModel; Vertex: HTTP-заголовок `anthropic-beta`); Foundry unconfirmed; везде, где заголовок отвергается, используйте strip-and-retry; само применение history-editing следует правилу в `shared/model-migration.md` -> Migrating to Claude Fable 5.1 from Claude Fable 5 (на Claude Opus 5.6, Claude Sonnet 5.6, Claude Fable 5.2 и Claude Mythos 5.2 оно применяется для каждого аккаунта) |
| &nbsp;&nbsp;Server-side `fallbacks` | beta | unconfirmed | No | No | No | `"default"` -> beta `server-side-fallback-2026-07-01`; форма массива -> та или beta `server-side-fallback-2026-06-01`. Страница документации не называет Claude Platform on AWS, поэтому используйте middleware SDK там (`shared/model-migration.md`) |
| &nbsp;&nbsp;Fast mode | Yes | No | No | Yes | Yes | Не на Claude Opus 5.6, если страница Fast Mode его не перечисляет. Claude Opus 5.5: $8 / $40, без beta-флага; Foundry: только hosted on Azure, как отдельное развёртывание `claude-opus-5-5-fast`. Claude Opus 5: research preview на first-party API, beta `fast-mode-2026-02-01` в запросах Messages API, $10 / $50. Claude Fable 5.2 и Claude Mythos 5.2: SKILL.md -> Fast Mode. На Vertex только эти две имеют fast mode, плюс Claude Opus 5.6, если страница Fast Mode перечисляет его там |
| &nbsp;&nbsp;Cache diagnostics | Yes | unconfirmed | No | No | unconfirmed | Opt in объектом `diagnostics`; beta-заголовок не нужен. Страница документации не перечисляет Claude Platform on AWS или Foundry, поэтому протестируйте там, прежде чем на это полагаться |
| &nbsp;&nbsp;Task budgets | beta | beta | No | beta | beta | Beta-заголовок `task-budgets-2026-03-13` |

## Claude Models on Google Cloud (Anthropic managed)

Этой платформой управляет Anthropic. Колонка **Vertex** и каждое «Google Cloud» в Заметках означают Vertex AI от Google, не эту платформу. Читайте доступность из колонки **1P**, кроме возможностей ниже. Настройка клиента: `shared/google-cloud-anthropic-managed.md`.

Прежде чем полагаться на возможность, помеченную unconfirmed, проверьте её страницу в `shared/live-sources.md`. Если там нет страницы или страница не называет эту платформу, скажите пользователю, что это unconfirmed, и протестируйте, прежде чем на это полагаться.

| Возможность | Статус здесь |
|---|---|
| OpenTelemetry tracing - API spans (destinations) | Только если страница API tracing в `shared/live-sources.md` называет эту платформу (`shared/opentelemetry.md`) |
| Fast mode | Yes на Claude Opus 5.5: задайте `speed: "fast"` на обычном запросе Messages, без beta-флага `fast-mode-2026-02-01`. В Managed Agents здесь только Claude Opus 5.5 его имеет. У Claude Opus 5 он есть только на Claude API (Messages и Managed Agents), не здесь. Claude Fable 5.2 и Claude Mythos 5.2 имеют его в запросах Messages API. Другие модели unconfirmed; Claude Opus 4.6 с `speed: "fast"` возвращает здесь 400 |
| Thinking block-binding controls | unconfirmed |
| Per-message `effort` (system message `output_config`) | beta на Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.6, Claude Sonnet 5.5 и Claude Haiku 5.5 |
| Managed Agents webhooks | unconfirmed |
| MCP tunnels | No |
| Computer use | Yes; какие версии инструментов он принимает, unconfirmed, кроме того, что Claude Fable 5.2 и Claude Mythos 5.2 отвергают `computer_20251124` здесь, как они делают везде, кроме Amazon Bedrock. Claude Opus 5.6 и Claude Sonnet 5.6 его тоже отвергают: используйте `computer_toolset_20260801` |
| Self-hosted sandboxes | beta; пишите свой worker против endpoints Environments Work, потому что `ant beta:worker` и помощники SDK worker не поддерживаются. Он аутентифицируется учётными данными Google Cloud, не environment key, и его сессии не могут использовать memory stores |
| Server-side `fallbacks` | beta, включая форму `"default"` на Claude Sonnet 5.5. Если API отвергает поле, уберите его и используйте `BetaRefusalFallbackMiddleware` SDK (`shared/model-migration.md`) |
| Fine-grained tool streaming | Yes: если `eager_input_streaming` возвращает 400, оставьте его выключенным |
| `inference_geo` (data residency) | Yes: `"global"` по умолчанию; для inference только в US задайте `"us"` на каждом запросе (цена 1.1x). Настройки geo workspace только для чтения |
| User profiles | Yes для create, retrieve, list и update; документация не перечисляет delete на этой платформе. Используйте последний клиент SDK или вызывайте base URL уровня организации (см. страницу этой платформы в `shared/live-sources.md`). Более старые клиенты не работают: Python до 2.3.0, TypeScript `@anthropic-ai/google-cloud-sdk` до 1.1.1, Java до 3.3.0, C# `Anthropic.GoogleCloud` до 1.0.1 и PHP до 1.3.0 отправляют эти вызовы на URL workspace, Go до 2.3.0 имеет только `client.Beta.UserProfiles`, а Ruby до 2.3.0 бросает `NotImplementedError` |
