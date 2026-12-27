# Tool Use - Python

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

## Tool Runner (рекомендуется вместо ручного цикла)

**Beta:** tool runner в Python SDK в beta.

Используйте декоратор `@beta_tool`, чтобы определять инструменты как типизированные функции, затем передавайте их в `client.beta.messages.tool_runner()`:

```python
import anthropic
from anthropic import beta_tool

client = anthropic.Anthropic()

@beta_tool
def get_weather(location: str, unit: str = "celsius") -> str:
    """Get current weather for a location.

    Args:
        location: City and state, e.g., San Francisco, CA.
        unit: Temperature unit, either "celsius" or "fahrenheit".
    """
    # Your implementation here
    return f"72°F and sunny in {location}"

# The tool runner handles the agentic loop automatically
runner = client.beta.messages.tool_runner(
    model="claude-opus-5-6",
    max_tokens=16000,
    tools=[get_weather],
    messages=[{"role": "user", "content": "What's the weather in Paris?"}],
)

# Each iteration yields a BetaMessage; iteration stops when Claude is done
for message in runner:
    print(message)
```

Для async-использования применяйте `@beta_async_tool` с функциями `async def`. Это `asyncio` Python, а не async-инструменты API (`shared/async-tools.md`), которые tool runner не поддерживает.

**В runner шлюзы одобрения живут внутри инструмента.** Для человеческого одобрения используйте ручной цикл ниже. `runner.append_messages()` и `runner.set_messages_params()` меняют то, что отправится дальше, но runner всё равно вызывает функцию, поэтому ни один из них вызов не останавливает. Выход из цикла через `break` останавливает его, но вызов остаётся pending: повторная итерация или `until_done()` его запустит, поэтому вызовите `runner.close()` перед выходом (`await` на async runner; `anthropic` 1.14.0 и новее). Сначала проверьте в самой функции:

```python
@beta_tool
def send_email(to: str, body: str) -> str:
    """Send an email."""
    if not user_approved(to, body):  # show the person everything that will be sent
        return "user declined"
    deliver(to, body)
    return "sent"
```

Вызов `generate_tool_call_response()` и затем `append_messages()` с его результатом запускает функцию дважды.

**Ключевые преимущества tool runner:**

- Нет ручного цикла: SDK вызывает инструменты и передаёт результаты обратно
- Типобезопасные входы инструментов через декораторы
- Схемы инструментов генерируются автоматически из сигнатур функций
- Итерация останавливается автоматически, когда у Claude больше нет вызовов инструментов

Чтобы сменить инструменты посередине запуска, вызовите `runner.add_tools(fn)` или `runner.remove_tools(fn)`, и runner запишет блоки `tool_addition` и `tool_removal`. Создайте его с `betas=["inline-tools-2026-09-15"]` (модели и платформы: `shared/tool-use-concepts.md`).

### Серверные инструменты с tool runner

Список `tools` у runner принимает сырые определения серверных инструментов (`web_search_20260318`, `web_fetch_20260318`, code execution) рядом с декорированными инструментами: передайте литеральный dict инструмента. Серверные инструменты выполняются на серверах Anthropic, поэтому реализовывать функцию не нужно.

**`pause_turn`:** длинный ход серверного инструмента может остановиться с `stop_reason: "pause_turn"`. С `anthropic` 1.1.0 runner сам отправляет приостановленный ход обратно, чтобы сервер его продолжил; каждый resume считается в `max_iterations`, поэтому запуск с лимитом всё ещё может закончиться paused: проверьте `stop_reason` на сообщении, которое вернул `runner.until_done()` (или на последнем, которое дал цикл). Более ранние релизы заканчивают цикл на приостановленном ходе и возвращают его как финальное сообщение без ошибки; обновите SDK или используйте ручной цикл ниже, который явно обрабатывает `pause_turn`.

---

## Хелперы конвертации MCP Tool

**Beta.** Конвертируйте инструменты, промпты и ресурсы [MCP (Model Context Protocol)](https://modelcontextprotocol.io/) в типы Anthropic API для использования с tool runner. Нужен `pip install anthropic[mcp]` (Python 3.10+).

> **Примечание:** Claude API также поддерживает параметр `mcp_servers`, который позволяет Claude напрямую подключаться к удалённым MCP-серверам. Используйте эти хелперы, когда нужны локальные MCP-серверы, промпты, ресурсы или больший контроль над MCP-соединением.

### MCP Tools с Tool Runner

```python
from anthropic import AsyncAnthropic
from anthropic.lib.tools.mcp import async_mcp_tool
from mcp import ClientSession
from mcp.client.stdio import stdio_client, StdioServerParameters

client = AsyncAnthropic()

async with stdio_client(StdioServerParameters(command="mcp-server")) as (read, write):
    async with ClientSession(read, write) as mcp_client:
        await mcp_client.initialize()

        tools_result = await mcp_client.list_tools()
        # tool_runner is sync - returns the runner, not a coroutine
        runner = client.beta.messages.tool_runner(
            model="claude-opus-5-6",
            max_tokens=16000,
            messages=[{"role": "user", "content": "Use the available tools"}],
            tools=[async_mcp_tool(t, mcp_client) for t in tools_result.tools],
        )
        async for message in runner:
            print(message)
```

С sync-клиентом используйте `mcp_tool` вместо `async_mcp_tool` и запускайте runner через `await anyio.to_thread.run_sync(runner.until_done)`. Вне worker thread AnyIO каждый вызов инструмента возвращает ошибку Claude.

### MCP Prompts

```python
from anthropic.lib.tools.mcp import mcp_message

prompt = await mcp_client.get_prompt(name="my-prompt")
response = await client.beta.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    messages=[mcp_message(m) for m in prompt.messages],
)
```

### MCP Resources как Content

```python
from anthropic.lib.tools.mcp import mcp_resource_to_content

resource = await mcp_client.read_resource(uri="file:///path/to/doc.txt")
response = await client.beta.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    messages=[{
        "role": "user",
        "content": [
            mcp_resource_to_content(resource),
            {"type": "text", "text": "Summarize this document"},
        ],
    }],
)
```

### Загрузить MCP Resources как файлы

`client.files` нужен SDK 0.124.0 или новее.

```python
from anthropic.lib.tools.mcp import mcp_resource_to_file

resource = await mcp_client.read_resource(uri="file:///path/to/data.json")
uploaded = await client.files.upload(file=mcp_resource_to_file(resource))
```

Функции конвертации бросают `UnsupportedMCPValueError`, если значение MCP нельзя конвертировать (например, неподдерживаемые типы содержимого вроде audio, неподдерживаемые MIME types).

---

## Ручной агентный цикл

Для одобрения с человеком в контуре, пользовательского логирования или условного выполнения используйте ручной цикл. Если остаётесь на runner, положите проверку одобрения внутрь функции инструмента и верните результат "user declined" (см. «В runner шлюзы одобрения живут внутри инструмента» выше). Для всего остального предпочитайте tool runner и опускайтесь к ручному циклу только когда нужен контроль, которого runner не даёт (например, пользовательский transport, формы запроса, которые SDK не умеет собрать, или отказ от beta-зависимости: runner в beta).

Async-инструментам нужен ручной цикл, потому что tool runner их не поддерживает. Начните с цикла в `shared/async-tools.md`, а не с цикла ниже.

`@beta_tool` работает и в ручном цикле, поэтому схемы и проверки входа писать вручную не нужно. Передайте декорированные функции как `tools` в `client.beta.messages.create()` (`anthropic` 1.5.0 и новее) и запустите одну через `get_weather.call(block.input)`, который бросает `ValueError` на невалидном входе.

Если ручной цикл всё же нужен:

```python
import anthropic

client = anthropic.Anthropic()
tools = [...]  # Your tool definitions
messages = [{"role": "user", "content": user_input}]

# Agentic loop: keep going until Claude stops calling tools
while True:
    response = client.messages.create(
        model="claude-opus-5-6",
        max_tokens=16000,
        tools=tools,
        messages=messages
    )

    # Run tools only on tool_use: any other stop can cut a tool call off
    if response.stop_reason not in ("tool_use", "pause_turn"):
        break

    # Server-side tool hit iteration limit; append the paused turn and re-send to continue
    # (once a response has a `container`, send its ID on every later request)
    if response.stop_reason == "pause_turn":
        messages.append({"role": "assistant", "content": response.content})
        continue

    # Extract tool use blocks from the response
    tool_use_blocks = [b for b in response.content if b.type == "tool_use"]

    # Rare: a tool_use stop with no tool call. Don't send an empty user message.
    if not tool_use_blocks:
        break

    # Append assistant's response (including tool_use blocks)
    messages.append({"role": "assistant", "content": response.content})

    # Execute each tool and collect results
    tool_results = []
    for tool in tool_use_blocks:
        result = execute_tool(tool.name, tool.input)  # Your implementation
        tool_results.append({
            "type": "tool_result",
            "tool_use_id": tool.id,  # Must match the tool_use block's id
            "content": result
        })

    # Append tool results as a user message
    messages.append({"role": "user", "content": tool_results})

# Final response text
final_text = "".join(b.text for b in response.content if b.type == "text")
```

---

## Обработка результатов инструментов

```python
response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    tools=tools,
    messages=[{"role": "user", "content": "What's the weather in Paris?"}]
)

for block in response.content:
    if block.type == "tool_use" and response.stop_reason == "tool_use":
        tool_name = block.name
        tool_input = block.input
        tool_use_id = block.id

        result = execute_tool(tool_name, tool_input)

        followup = client.messages.create(
            model="claude-opus-5-6",
            max_tokens=16000,
            tools=tools,
            messages=[
                {"role": "user", "content": "What's the weather in Paris?"},
                {"role": "assistant", "content": response.content},
                {
                    "role": "user",
                    "content": [{
                        "type": "tool_result",
                        "tool_use_id": tool_use_id,
                        "content": result
                    }]
                }
            ]
        )
```

---

## Несколько вызовов инструментов

```python
tool_results = []

for block in response.content:
    if block.type == "tool_use" and response.stop_reason == "tool_use":
        result = execute_tool(block.name, block.input)
        tool_results.append({
            "type": "tool_result",
            "tool_use_id": block.id,
            "content": result
        })

# Send all results back at once
if tool_results:
    followup = client.messages.create(
        model="claude-opus-5-6",
        max_tokens=16000,
        tools=tools,
        messages=[
            *previous_messages,
            {"role": "assistant", "content": response.content},
            {"role": "user", "content": tool_results}
        ]
    )
```

---

## Обработка ошибок в результатах инструментов

```python
tool_result = {
    "type": "tool_result",
    "tool_use_id": tool_use_id,
    "content": "Error: Location 'xyz' not found. Please provide a valid city name.",
    "is_error": True
}
```

---

## Tool Choice

`tool_choice` по умолчанию `{"type": "auto"}`. Принудительный вызов (`{"type": "any"}` или `{"type": "tool", "name": ...}`) возвращает 400 на Claude Opus 5.6, Claude Sonnet 5.6, Claude Opus 5.5, Claude Sonnet 5.5, Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1 и Claude Mythos 5.1; Claude Opus 5, Claude Sonnet 5 и более старые модели его принимают. Направляйте промптом и проверяйте схему через `strict: true`:

```python
response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    tools=[{**tool, "strict": True} for tool in tools],  # schemas must set additionalProperties: false
    messages=[{"role": "user", "content": "What's the weather in Paris? Use the get_weather tool."}]
)
# auto does not guarantee a call - run one only if stop_reason is "tool_use", and re-prompt if none came back
```

---

## Code Execution

### Базовое использование

```python
import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    messages=[{
        "role": "user",
        "content": "Calculate the mean and standard deviation of [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]"
    }],
    tools=[{
        "type": "code_execution_20260120",
        "name": "code_execution"
    }]
)

for block in response.content:
    if block.type == "text":
        print(block.text)
    elif block.type in ("bash_code_execution_tool_result", "code_execution_tool_result"):
        # Errors and encrypted results have no stdout
        print(f"stdout: {getattr(block.content, 'stdout', None)}")
```

### Загрузить файлы для анализа

`client.files` нужен SDK 0.124.0 или новее.

```python
# 1. Upload a file
uploaded = client.files.upload(file=open("sales_data.csv", "rb"))

# 2. Pass to code execution via container_upload block
response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    messages=[{
        "role": "user",
        "content": [
            {"type": "text", "text": "Analyze this sales data. Show trends and create a visualization."},
            {"type": "container_upload", "file_id": uploaded.id}
        ]
    }],
    tools=[{"type": "code_execution_20260120", "name": "code_execution"}]
)
```

### Получить сгенерированные файлы

```python
import os

OUTPUT_DIR = "./claude_outputs"
os.makedirs(OUTPUT_DIR, exist_ok=True)

for block in response.content:
    if block.type in ("bash_code_execution_tool_result", "code_execution_tool_result"):
        result = block.content
        if not result.type.endswith("_error"):
            for file_ref in result.content:
                if file_ref.file_id:
                    metadata = client.files.retrieve_metadata(file_ref.file_id)
                    file_content = client.files.download(file_ref.file_id)
                    # Use basename to prevent path traversal; validate result
                    safe_name = os.path.basename(metadata.filename)
                    if not safe_name or safe_name in (".", ".."):
                        print(f"Skipping invalid filename: {metadata.filename}")
                        continue
                    output_path = os.path.join(OUTPUT_DIR, safe_name)
                    file_content.write_to_file(output_path)
                    print(f"Saved: {output_path}")
```

### Повторное использование Container

```python
# First request: set up environment
response1 = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    messages=[{"role": "user", "content": "Create data.json with sample data"}],
    tools=[{"type": "code_execution_20260120", "name": "code_execution"}]
)

# Get container ID from response
container_id = response1.container.id

# Second request: reuse the same container
response2 = client.messages.create(
    container=container_id,
    model="claude-opus-5-6",
    max_tokens=16000,
    messages=[{"role": "user", "content": "Read data.json and display as a formatted table"}],
    tools=[{"type": "code_execution_20260120", "name": "code_execution"}]
)
```

### Структура ответа

```python
for block in response.content:
    if block.type == "text":
        print(block.text)  # Claude's explanation
    elif block.type == "server_tool_use":
        print(f"Running: {block.name} - {block.input}")  # What Claude is doing
    elif block.type in ("bash_code_execution_tool_result", "code_execution_tool_result"):
        result = block.content
        if result.type == "encrypted_code_execution_result":
            print(f"Encrypted output, exit code {result.return_code}: {result.stderr}")  # no readable stdout
        elif not result.type.endswith("_error"):
            if result.return_code == 0:
                print(f"Output: {result.stdout}")
            else:
                print(f"Error: {result.stderr}")
        else:
            print(f"Tool error: {result.error_code}")
    elif block.type == "text_editor_code_execution_tool_result":
        print(f"File operation: {block.content}")
```

---

## Memory Tool

### Базовое использование

```python
import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    messages=[{"role": "user", "content": "Remember that my preferred language is Python."}],
    tools=[{"type": "memory_20250818", "name": "memory"}],
)
```

### SDK Memory Helper

`BetaLocalFilesystemMemoryTool` реализует каждую команду memory на локальном диске и отклоняет пути вне своей директории, поэтому обработчики писать самим не нужно. Каждому пользователю дайте собственный `base_path`.

```python
from anthropic.tools.memory import BetaLocalFilesystemMemoryTool

memory = BetaLocalFilesystemMemoryTool(base_path="./memory")

# Use with tool runner
runner = client.beta.messages.tool_runner(
    model="claude-opus-5-6",
    max_tokens=16000,
    tools=[memory],
    messages=[{"role": "user", "content": "Remember my preferences"}],
)

for message in runner:
    print(message)
```

С `AsyncAnthropic` используйте `BetaAsyncLocalFilesystemMemoryTool`. Для другого хранилища, например базы данных, наследуйте `BetaAbstractMemoryTool` из того же модуля и реализуйте `view`, `create`, `str_replace`, `insert`, `delete` и `rename`.

Полные примеры реализации:

- `https://github.com/anthropics/anthropic-sdk-python/blob/main/examples/memory/basic.py`

---

## Structured Outputs

### JSON Outputs (Pydantic, рекомендуется)

```python
from pydantic import BaseModel
from typing import List
import anthropic

class ContactInfo(BaseModel):
    name: str
    email: str
    plan: str
    interests: List[str]
    demo_requested: bool

client = anthropic.Anthropic()

response = client.messages.parse(
    model="claude-opus-5-6",
    max_tokens=16000,
    messages=[{
        "role": "user",
        "content": "Extract: Jane Doe (jane@co.com) wants Enterprise, interested in API and SDKs, wants a demo."
    }],
    output_format=ContactInfo,
)

# parse() raises pydantic.ValidationError on cut-off JSON, but not on an empty reply
if response.stop_reason != "end_turn":
    raise RuntimeError(f"no usable output: {response.stop_reason}")

# response.parsed_output is a validated ContactInfo instance
contact = response.parsed_output
print(contact.name)           # "Jane Doe"
print(contact.interests)      # ["API", "SDKs"]
```

### Сырая схема

```python
response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    messages=[{
        "role": "user",
        "content": "Extract info: John Smith (john@example.com) wants the Enterprise plan."
    }],
    output_config={
        "format": {
            "type": "json_schema",
            "schema": {
                "type": "object",
                "properties": {
                    "name": {"type": "string"},
                    "email": {"type": "string"},
                    "plan": {"type": "string"},
                    "demo_requested": {"type": "boolean"}
                },
                "required": ["name", "email", "plan", "demo_requested"],
                "additionalProperties": False
            }
        }
    }
)

import json
if response.stop_reason != "end_turn":  # e.g. max_tokens, schema_enforcement_failed
    raise RuntimeError(f"no usable output: {response.stop_reason}")
# The last text block holds the JSON
text = next(b.text for b in reversed(response.content) if b.type == "text")
data = json.loads(text)
```

### Strict Tool Use

Запускайте вызовы только когда `stop_reason` это `tool_use` (`shared/tool-use-concepts.md` -> When output doesn't match the schema).

```python
response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    messages=[{"role": "user", "content": "Book a flight to Tokyo for 2 passengers on March 15"}],
    tools=[{
        "name": "book_flight",
        "description": "Book a flight to a destination",
        "strict": True,
        "input_schema": {
            "type": "object",
            "properties": {
                "destination": {"type": "string"},
                "date": {"type": "string", "format": "date"},
                "passengers": {"type": "integer", "enum": [1, 2, 3, 4, 5, 6, 7, 8]}
            },
            "required": ["destination", "date", "passengers"],
            "additionalProperties": False
        }
    }]
)
```

### Использование обоих вместе

```python
response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    messages=[{"role": "user", "content": "Plan a trip to Paris next month"}],
    output_config={
        "format": {
            "type": "json_schema",
            "schema": {
                "type": "object",
                "properties": {
                    "summary": {"type": "string"},
                    "next_steps": {"type": "array", "items": {"type": "string"}}
                },
                "required": ["summary", "next_steps"],
                "additionalProperties": False
            }
        }
    },
    tools=[{
        "name": "search_flights",
        "description": "Search for available flights",
        "strict": True,
        "input_schema": {
            "type": "object",
            "properties": {
                "destination": {"type": "string"},
                "date": {"type": "string", "format": "date"}
            },
            "required": ["destination", "date"],
            "additionalProperties": False
        }
    }]
)
```
