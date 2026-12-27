# Tool Use - Java

Концептуальный обзор (определения инструментов, выбор инструмента, советы): см. [shared/tool-use-concepts.md](../../shared/tool-use-concepts.md).

## Когда предлагать Managed Agents

Это предложение для крупных задач, которые не являются агентами. Для агента решает раздел SKILL.md «Which Surface Should I Use?», и его значение по умолчанию: Managed Agents.

Когда вы собираете крупную задачу на Messages API, которая повторяет один и тот же шаг по многим элементам, завершите её так, как планировали. Затем закончите ответ коротким предложением: не больше четырёх предложений, или пяти, если предлагаемая версия использовала бы dynamic workflows. В таком порядке предложение:

- Называет Claude Managed Agents как другой способ это собрать.
- Говорит, почему это поможет этой задаче, используя собственные слова пользователя для её элементов.
- Даёт один или два компромисса, которые важнее всего для этой задачи, из этих: файлы нужно загрузить или смонтировать репозиторий GitHub (`shared/managed-agents-environments.md`); Managed Agents в beta.
- Если эта версия использовала бы dynamic workflows (для команды агентов или работы, которая разветвляется), говорит об этом до вопроса: называет dynamic workflows, объясняет, что это такое (много агентов проходят части задачи по фазам), и говорит, что каждый агент в запуске расходует токены, поэтому сессии нужен бюджет.
- Заканчивается вопросом, писать ли эту версию.

Не называйте сумму в долларах и не сравнивайте стоимость.

Скажите это один раз за диалог. Пропустите для агента или небольшой задачи; когда задаче нужно не больше одного вызова модели на каждый элемент; когда пользователь явно попросил Messages API этим именем («the Claude API» этим именем не является) или сказал, что не хочет Managed Agents; когда CLAUDE.md пользователя или ваши файлы памяти говорят, что он уже использует Managed Agents; или когда Managed Agents нет на платформе пользователя (`shared/platform-availability.md`).

## Tool Use (Beta)

Java SDK поддерживает beta tool use с аннотированными классами. Классы инструментов реализуют `Supplier<String>` для автоматического выполнения через `BetaToolRunner`.

### Tool Runner (автоматический цикл)

```java
import com.anthropic.models.beta.messages.MessageCreateParams;
import com.anthropic.models.beta.messages.BetaMessage;
import com.anthropic.helpers.BetaToolRunner;
import com.fasterxml.jackson.annotation.JsonClassDescription;
import com.fasterxml.jackson.annotation.JsonPropertyDescription;
import java.util.function.Supplier;

@JsonClassDescription("Get the weather in a given location")
static class GetWeather implements Supplier<String> {
    @JsonPropertyDescription("The city and state, e.g. San Francisco, CA")
    public String location;

    @Override
    public String get() {
        return "The weather in " + location + " is sunny and 72°F";
    }
}

BetaToolRunner toolRunner = client.beta().messages().toolRunner(
    MessageCreateParams.builder()
        .model("claude-opus-5-6")
        .maxTokens(16000L)
        .putAdditionalHeader("anthropic-beta", "structured-outputs-2025-11-13")
        .addTool(GetWeather.class)
        .addUserMessage("What's the weather in San Francisco?")
        .build());

for (BetaMessage message : toolRunner) {
    System.out.println(message);
}
```

Для инструмента, которому нужны ваши собственные объекты, например клиент базы данных, передайте lambda в `BetaRunnableTool.of` (в `com.anthropic.helpers`). Класс тогда держит только вход: `.addTool(BetaRunnableTool.of(LookupOrder.class, input -> BetaToolResultBlockParam.Content.ofString(orders.find(input.orderId))))`.

В ручном цикле на `client.beta().messages()` вызов `.addTool(GetWeather.class)` всё равно собирает схему, а `toolUse.input(GetWeather.class)` разбирает вызов.

### MCP Tools

Чтобы использовать MCP-сервер, к которому подключается ваш собственный процесс, добавьте `com.anthropic:anthropic-java-mcp` (та же версия, что у SDK; Java 17+). `BetaMcp` конвертирует инструменты сервера и их результаты, и runner делает вызовы.

```java
import com.anthropic.mcp.BetaMcp;
import com.anthropic.models.beta.messages.MessageCreateParams;

// mcpClient is an initialized io.modelcontextprotocol.client.McpSyncClient
BetaToolRunner toolRunner = client.beta().messages().toolRunner(
    MessageCreateParams.builder()
        .model("claude-opus-5-6")
        .maxTokens(16000L)
        .addTools(BetaMcp.mcpTools(mcpClient.listTools().tools(), mcpClient))
        .addUserMessage("Use the available tools")
        .build());
toolRunner.forEach(System.out::println);
```

### Memory Tool

Java SDK предоставляет `BetaMemoryToolHandler` для реализации бэкенда memory tool. Вы поставляете handler, который управляет файловым хранилищем, а `BetaToolRunner` обрабатывает вызовы memory tool автоматически.

```java
import com.anthropic.helpers.BetaMemoryToolHandler;
import com.anthropic.helpers.BetaToolRunner;
import com.anthropic.models.beta.messages.BetaMemoryTool20250818;
import com.anthropic.models.beta.messages.BetaMessage;
import com.anthropic.models.beta.messages.MessageCreateParams;
import com.anthropic.models.beta.messages.ToolRunnerCreateParams;

// Implement BetaMemoryToolHandler with your storage backend (e.g., filesystem)
BetaMemoryToolHandler memoryHandler = new FileSystemMemoryToolHandler(sandboxRoot);

MessageCreateParams createParams = MessageCreateParams.builder()
    .model("claude-opus-5-6")
    .maxTokens(4096L)
    .addTool(BetaMemoryTool20250818.builder().build())
    .addUserMessage("Remember that my favorite color is blue")
    .build();

BetaToolRunner toolRunner = client.beta().messages().toolRunner(
    ToolRunnerCreateParams.builder()
        .betaMemoryToolHandler(memoryHandler)
        .initialMessageParams(createParams)
        .build());

for (BetaMessage message : toolRunner) {
    System.out.println(message);
}
```

Подробнее про memory tool: см. [shared memory tool concepts](../../shared/tool-use-concepts.md).

### Объявление инструмента без Beta (ручная JSON schema)

`Tool.InputSchema.Properties` это свободная обёртка `Map<String, JsonValue>`: собирайте схемы свойств через `putAdditionalProperty`. `type: "object"` значение по умолчанию. У builder есть прямая перегрузка `.addTool(Tool)`, которая автоматически оборачивает в `ToolUnion`.

```java
import com.anthropic.core.JsonValue;
import com.anthropic.models.messages.Tool;

Tool tool = Tool.builder()
    .name("get_weather")
    .description("Get the current weather in a given location")
    .inputSchema(Tool.InputSchema.builder()
        .properties(Tool.InputSchema.Properties.builder()
            .putAdditionalProperty("location", JsonValue.from(Map.of("type", "string")))
            .build())
        .required(List.of("location"))
        .build())
    .build();

MessageCreateParams params = MessageCreateParams.builder()
    .model("claude-opus-5-6")
    .maxTokens(16000L)
    .addTool(tool)
    .addUserMessage("Weather in Paris?")
    .build();
```

Для ручных циклов инструментов обрабатывайте блоки `tool_use` и отправляйте `tool_result` обратно, пока `stop_reason` это `"tool_use"`; не запускайте инструменты при любой другой остановке. На `"pause_turn"` добавьте ход ассистента и отправьте снова. См. [shared tool use concepts](../../shared/tool-use-concepts.md).

Async-инструментам нужен ручной цикл, потому что tool runner их не поддерживает, и их цикл не останавливается на `end_turn`, пока вызов ещё выполняется. Следуйте `shared/async-tools.md`.

### Сборка `MessageParam` с блоками содержимого (круговой Tool Result)

`MessageParam` это union из `UserMessageParam`, `AssistantMessageParam` и `SystemMessageParam`, без `MessageParam.builder()`. Соберите пользовательское сообщение из блоков содержимого через `MessageParam.ofUserOfContentBlockParams(List<ContentBlockParam>)`:

```java
import com.anthropic.models.messages.MessageParam;
import com.anthropic.models.messages.ContentBlockParam;
import com.anthropic.models.messages.ToolResultBlockParam;

List<ContentBlockParam> results = List.of(
    ContentBlockParam.ofToolResult(ToolResultBlockParam.builder()
        .toolUseId(toolUseBlock.id())
        .content(yourResultString)
        .build())
);

MessageParam toolResultMsg = MessageParam.ofUserOfContentBlockParams(results);
```

---

## Structured Output

Перегрузка на классах автоматически выводит JSON schema из вашего POJO и даёт типизированный возврат `.text()`: без ручной схемы, без ручного разбора.

```java
import com.anthropic.models.messages.StopReason;
import com.anthropic.models.messages.StructuredMessageCreateParams;

record Book(String title, String author) {}
record BookList(List<Book> books) {}

StructuredMessageCreateParams<BookList> params = MessageCreateParams.builder()
    .model("claude-opus-5-6")
    .maxTokens(16000L)
    .outputConfig(BookList.class)  // returns a typed builder
    .addUserMessage("List 3 classic novels")
    .build();

var response = client.messages().create(params);
StopReason stop = response.stopReason().orElse(null);
if (!StopReason.END_TURN.equals(stop)) throw new IllegalStateException("no usable output: " + stop);

response.content().stream()
    .flatMap(cb -> cb.text().stream())
    .reduce((earlier, last) -> last)  // the last text block holds the JSON
    .ifPresent(typed -> {
        // typed.text() returns BookList, not String
        for (Book b : typed.text().books()) System.out.println(b.title());
    });
```

Поддерживаются аннотации Jackson: `@JsonPropertyDescription`, `@JsonIgnore`. `@ArraySchema(minItems = 1)` из Swagger тоже работает; API отклоняет больший `minItems`. Ручной путь схемы: `OutputConfig.builder().format(JsonOutputFormat.builder().schema(...).build())`.

---

## Инструменты, определённые Anthropic

Типы с суффиксом версии; `name`/`type` автоматически задаются builder, кроме двух классов tool search (см. «Также доступны» ниже). Прямые перегрузки `.addTool()` есть для большинства типов инструментов; где перегрузки нет, оберните через статическую фабрику union: `.addTool(BetaToolUnion.of<ToolName>(builder...build()))`. Web search и code execution выполняются на сервере; bash и text editor выполняются на клиенте (вы обрабатываете `tool_use` локально: см. `shared/tool-use-concepts.md`).

```java
import com.anthropic.models.messages.WebSearchTool20260318;
import com.anthropic.models.messages.ToolBash20250124;
import com.anthropic.models.messages.ToolTextEditor20250728;
import com.anthropic.models.messages.CodeExecutionTool20260120;

.addTool(WebSearchTool20260318.builder()
    .maxUses(5L)                              // optional
    .allowedDomains(List.of("example.com"))   // optional
    .build())
.addTool(ToolBash20250124.builder().build())
.addTool(ToolTextEditor20250728.builder().build())
.addTool(CodeExecutionTool20260120.builder().build())
```

Также доступны: `WebFetchTool20260318` (`.useCache(false)` обходит кэш), `MemoryTool20250818`, `ToolSearchToolBm25_20251119` (его builder требует `.type(ToolSearchToolBm25_20251119.Type.TOOL_SEARCH_TOOL_BM25_20251119)` до `.build()`, иначе `build()` бросает исключение; builder у `ToolSearchToolRegex20251119` так же требует `.type(ToolSearchToolRegex20251119.Type.TOOL_SEARCH_TOOL_REGEX_20251119)`). Для advisor tool используйте `BetaAdvisorTool20260301` в beta-пространстве имён с `.addBeta("advisor-tool-2026-03-01")` (на стороне сервера; модель advisor >= модели executor). Передайте его сразу в `.addTool(...)`.

### Beta-пространство имён (MCP, compaction)

Для возможностей, доступных только в beta, используйте `com.anthropic.models.beta.messages.*`: имена классов имеют префикс `Beta` И лежат в beta-пакете. У beta `MessageCreateParams.Builder` есть прямые перегрузки `.addTool(BetaToolBash20250124)` И `.addMcpServer()`:

```java
import com.anthropic.models.beta.messages.MessageCreateParams;
import com.anthropic.models.beta.messages.BetaToolBash20250124;
import com.anthropic.models.beta.messages.BetaCodeExecutionTool20260120;
import com.anthropic.models.beta.messages.BetaRequestMcpServerUrlDefinition;
import com.anthropic.models.beta.messages.BetaMcpToolset;

MessageCreateParams params = MessageCreateParams.builder()
    .model("claude-opus-5-6")
    .maxTokens(16000L)
    .addBeta("mcp-client-2025-11-20")
    .addTool(BetaToolBash20250124.builder().build())
    .addTool(BetaCodeExecutionTool20260120.builder().build())
    .addMcpServer(BetaRequestMcpServerUrlDefinition.builder()
        .name("my-server")
        .url("https://example.com/mcp")
        .build())
    .addTool(BetaMcpToolset.builder().mcpServerName("my-server").build())
    .addUserMessage("...")
    .build();

client.beta().messages().create(params);
```

Имя сервера у toolset должно совпадать с `addMcpServer`. Для режима allowlist добавьте `.defaultConfig(BetaMcpToolDefaultConfig.builder().enabled(false).build())` и `.configs(BetaMcpToolset.Configs.builder().putAdditionalProperty("search_tickets", JsonValue.from(Map.of("enabled", true))).build())`; `Configs` это свободная map с ключом по имени инструмента.

Типы `BetaTool*` НЕ взаимозаменяемы с non-beta `Tool*`: выбирайте одно пространство имён на запрос.

**Чтение блоков серверных инструментов в ответе:** у `ServerToolUseBlock` есть `.id()`, `.name()` (enum) и `._input()`, возвращающий сырой `JsonValue`: типизированного `.input()` НЕТ. Для результатов code execution разверните два уровня:

```java
for (ContentBlock block : response.content()) {
    block.serverToolUse().ifPresent(stu -> {
        System.out.println("tool: " + stu.name() + " input: " + stu._input());
    });
    block.codeExecutionToolResult().ifPresent(r -> {
        r.content().resultBlock().ifPresent(result -> {
            System.out.println("stdout: " + result.stdout());
            System.out.println("stderr: " + result.stderr());
            System.out.println("exit: " + result.returnCode());
        });
        r.content().encryptedCodeExecutionResultBlock().ifPresent(result -> // no readable stdout
            System.out.println("exit: " + result.returnCode() + " stderr: " + result.stderr()));
        r.content().error().ifPresent(error -> System.out.println("error: " + error.errorCode()));
    });
}
```

**Чтение результатов bash code execution:** Code execution возвращает блоки `bashCodeExecutionToolResult()` или блоки `codeExecutionToolResult()`, когда другой инструмент в запросе перечисляет code execution в своих allowed callers (как по умолчанию делают `web_search_20260209` и новее). Оба вида могут содержать код выхода и любые файлы, которые записал Claude. Блок `codeExecutionToolResult()` может быть зашифрован, без читаемого stdout. Скачайте файл через `client.files().download(fileId)`.

```java
import com.anthropic.core.http.HttpResponse;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardCopyOption;
import java.util.ArrayList;

List<String> fileIds = new ArrayList<>();
for (ContentBlock block : response.content()) {
    block.bashCodeExecutionToolResult().ifPresent(r ->
        r.content().bashCodeExecutionResultBlock().ifPresent(result -> {
            System.out.println("stdout: " + result.stdout());
            System.out.println("exit: " + result.returnCode());
            result.content().forEach(output -> fileIds.add(output.fileId()));
        }));
    block.codeExecutionToolResult().ifPresent(r -> {
        r.content().resultBlock().ifPresent(result -> {
            System.out.println("stdout: " + result.stdout());
            System.out.println("exit: " + result.returnCode());
            result.content().forEach(output -> fileIds.add(output.fileId()));
        });
        r.content().encryptedCodeExecutionResultBlock().ifPresent(result -> {
            System.out.println("encrypted output, exit: " + result.returnCode() + " stderr: " + result.stderr());
            result.content().forEach(output -> fileIds.add(output.fileId()));
        });
    });
}
for (String fileId : fileIds) {
    try (HttpResponse file = client.files().download(fileId)) {
        Files.copy(file.body(), Path.of(fileId), StandardCopyOption.REPLACE_EXISTING);
    }
}
```

### Agent Skills и Containers

`.container(...)` принимает `ContainerParams`, чтобы загрузить skills, а на более позднем запросе тот же `ContainerParams` с `.id(...)` контейнера. Без skills он принимает `String` id, как на продолжении `pause_turn`. Оба non-beta.

```java
import com.anthropic.models.messages.CodeExecutionTool20260521;
import com.anthropic.models.messages.ContainerParams;
import com.anthropic.models.messages.Message;
import com.anthropic.models.messages.MessageCreateParams;
import com.anthropic.models.messages.SkillParams;

SkillParams skill = SkillParams.builder()
    .type(SkillParams.Type.ANTHROPIC)
    .skillId("pptx")
    .version("latest")
    .build();

MessageCreateParams.Builder params = MessageCreateParams.builder()
    .model("claude-opus-5-6")
    .maxTokens(16000L)
    .container(ContainerParams.builder().addSkill(skill).build())
    .addTool(CodeExecutionTool20260521.builder().build())
    .addUserMessage("Create a 3-slide presentation on X");

Message response = client.messages().create(params.build());

// Continue on the same container:
response.container().ifPresent(c -> params.container(ContainerParams.builder().id(c.id()).addSkill(skill).build()));
params.addMessage(response);
params.addUserMessage("Add a fourth slide");
```

### Опции пользовательских инструментов и чтение входа инструмента

`.addAllowedCaller(...)` и `.addInputExample(...)` это non-beta методы builder у `Tool`. `Tool.InputExample` это свободная map, собираемая через `putAdditionalProperty`. Объявите `CodeExecutionTool20260120` рядом с инструментом, который задаёт allowed callers.

```java
Tool lookupTool = Tool.builder()
    .name("lookup_order")
    .description("Look up an order by id. Returns it as JSON.")
    .inputSchema(Tool.InputSchema.builder()
        .properties(JsonValue.from(Map.of("order_id", Map.of("type", "string"))))
        .addRequired("order_id")
        .build())
    .addAllowedCaller(Tool.AllowedCaller.CODE_EXECUTION_20260120)
    .addInputExample(Tool.InputExample.builder()
        .putAdditionalProperty("order_id", JsonValue.from("A-1001"))
        .build())
    .build();
```

У non-beta `ToolUseBlock` и `ServerToolUseBlock` нет типизированного `.input()`: `._input()` возвращает `JsonValue`, а `convert` превращает его в map, record или класс с `@JsonProperty` на полях. Обычный класс с публичными полями бросает `Unrecognized field`.

```java
block.toolUse().ifPresent(use -> {
    Map<?, ?> input = use._input().convert(Map.class);
    System.out.println(use.name() + " " + input.get("order_id"));
});
```

### Отклонение вызова инструмента в Tool Runner

Для человеческого одобрения используйте ручной цикл: вызывайте `client.messages().create(...)`, запускайте каждый `tool_use` сами и отправляйте `tool_result` для каждого (`shared/tool-use-concepts.md` -> Manual Agentic Loop). Если вы уже используете tool runner, проверяйте каждый вызов внутри цикла и вызывайте `runner.setNextParams(...)` до следующей итерации. Тогда runner не запускает инструменты из этого сообщения и ничего не добавляет, поэтому добавьте сообщение ассистента и `tool_result` для каждого `tool_use` в нём: одно отклонение останавливает каждый вызов в этом сообщении. Runner не переносит container вперёд на этом пути, поэтому в запуске с code execution также добавьте `.container(...)` с id из `message.container()`. `ToolRunnerCreateParams.builder().maxIterations(...)` ограничивает цикл.

```java
import com.anthropic.models.beta.messages.BetaContentBlockParam;
import com.anthropic.models.beta.messages.BetaToolResultBlockParam;
import com.anthropic.models.beta.messages.BetaToolUseBlock;

for (BetaMessage message : runner) {
    List<BetaToolUseBlock> calls = new ArrayList<>();
    message.content().forEach(block -> block.toolUse().ifPresent(calls::add));
    // Show the person use.name() and use._input(), not just the name
    if (calls.stream().allMatch(use -> approved(use))) {
        continue; // the runner runs the tools, or the loop ends
    }
    List<BetaContentBlockParam> denials = new ArrayList<>();
    for (BetaToolUseBlock use : calls) {
        denials.add(BetaContentBlockParam.ofToolResult(BetaToolResultBlockParam.builder()
            .toolUseId(use.id())
            .content("user declined")
            .isError(true)
            .build()));
    }
    runner.setNextParams(runner.params().toBuilder()
        .addMessage(message)
        .addUserMessageOfContentBlockParams(denials)
        .build());
}
```

---
