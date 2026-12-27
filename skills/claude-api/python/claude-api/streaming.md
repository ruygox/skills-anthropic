# Streaming - Python

## Быстрый старт

```python
with client.messages.stream(
    model="claude-opus-5-6",
    max_tokens=64000,
    messages=[{"role": "user", "content": "Write a story"}]
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
```

### Async

```python
async with async_client.messages.stream(
    model="claude-opus-5-6",
    max_tokens=64000,
    messages=[{"role": "user", "content": "Write a story"}]
) as stream:
    async for text in stream.text_stream:
        print(text, end="", flush=True)
```

### Низкий уровень: `stream=True`

`messages.stream()` (выше) это рекомендуемый помощник: он накапливает состояние и предоставляет `text_stream` / `get_final_message()`. Если нужен только сырой итератор событий и меньшее потребление памяти, передайте `stream=True` в `messages.create()`:

```python
for event in client.messages.create(
    model="claude-opus-5-6",
    max_tokens=64000,
    messages=[{"role": "user", "content": "Write a story"}],
    stream=True,
):
    print(event.type)
```

В этой форме итоговое сообщение за вас не накапливается.

---

## Обработка разных типов содержимого

Claude может вернуть текст, блоки thinking или использование инструментов. Обрабатывайте каждый вид соответственно:

> **Fable / Mythos 5/5.1/5.2 / Opus 4.6+ / Sonnet 4.6+:** используйте `thinking: {type: "adaptive"}`. На Opus 5+ и Sonnet 5+ adaptive также получается, если полностью опустить `thinking` (Claude Opus 5.6, Claude Sonnet 5.6 и Claude Opus 5.5 не принимают другую настройку: и `disabled`, и `budget_tokens` дают 400). На более старых моделях используйте `thinking: {type: "enabled", budget_tokens: N}`. На Claude Opus 5.6 и Claude Sonnet 5.6 сводка приходит только когда заканчивается соответствующий блок thinking.

```python
with client.messages.stream(
    model="claude-opus-5-6",
    max_tokens=64000,
    thinking={"type": "adaptive", "display": "summarized"},  # display opt-in: default is omitted (empty thinking text) on Fable 5/5.1/5.2, Mythos 5/5.1/5.2, Opus 4.7+, and Sonnet 5+
    messages=[{"role": "user", "content": "Analyze this problem"}]
) as stream:
    for event in stream:
        if event.type == "content_block_start":
            if event.content_block.type == "thinking":
                print("\n[Thinking...]")
            elif event.content_block.type == "text":
                print("\n[Response:]")

        elif event.type == "content_block_delta":
            if event.delta.type == "thinking_delta":
                print(event.delta.thinking, end="", flush=True)
            elif event.delta.type == "text_delta":
                print(event.delta.text, end="", flush=True)
```

---

## Streaming с Tool Use

Python tool runner поддерживает streaming: передайте `stream=True` в `client.beta.messages.tool_runner(...)`, и каждая итерация выдаёт поток, который вы потребляете событие за событием, с `get_final_message()` для накопленного сообщения за ход (см. `shared/tool-use-concepts.md` -> Tool Runner vs Manual Loop). Объявляйте инструменты tool runner через `@beta_tool(eager_input_streaming=True)`, чтобы их входы стримились по мере генерации (правило по умолчанию: `shared/tool-use-concepts.md` -> Eager input streaming). Runner никогда не вызывает вашу функцию на входе, который нельзя разобрать; `ValueError` проявляется, пока вы итерируете поток хода, поэтому оберните цикл `for ... in runner` и при сбое перезапустите новый runner из истории, которую вы зеркалите во время итерации, в таком порядке для каждого выданного потока: возьмите `message = stream.get_final_message()`, добавьте его (ход assistant), затем проверьте его `stop_reason`: на всём, кроме `tool_use` или `pause_turn`, остановитесь сразу и никогда не вызывайте `generate_tool_call_response()` для этого хода (он выполняет инструменты), и только для хода, который продолжается, добавьте `runner.generate_tool_call_response()` (соответствующий user-ход `tool_result`), когда он не `None` (у приостановленного хода его нет). Python runner не предоставляет чтения `params`, потреблённый runner нельзя итерировать снова, а история без половины tool-result продолженного хода отклоняется API. Начиная с `anthropic` 1.1.0 runner сам возобновляет `pause_turn` (более ранние выпуски: `tool-use.md` -> Server tools with the tool runner); обрезанный текстовый ответ просто является итоговым сообщением.

Используйте паттерн ручного цикла ниже только когда вы не используете tool runner и вам нужен по-токенный streaming с инструментами. Задайте `eager_input_streaming: True` на каждом пользовательском инструменте. С eager streaming сервер больше не валидирует вход: терпимый парсер Python SDK возвращает частичный объект для обрезанного входа (проверьте `stop_reason == "max_tokens"`) и может вернуть тихо обрезанный объект для некорректного JSON (валидируйте разобранный вход до запуска инструмента); только JSON, который он совсем не может разобрать, бросает `ValueError` **из итератора потока**, поэтому эта защита оборачивает поток, а не чтение итогового сообщения. Валидация схемы это не валидация пути: путь `path`, который выдала модель, является недоверенным выводом, поэтому ограничьте его корнем проекта до записи (`shared/tool-use-concepts.md` -> the text-editor security note):

```python
import json
from pathlib import Path

ROOT = Path.cwd().resolve()

tools = [
    {
        "name": "write_file",
        "description": "Write text to a file at the given path",
        "eager_input_streaming": True,  # stream large inputs as generated
        "input_schema": {
            "type": "object",
            "properties": {
                "path": {"type": "string"},
                "contents": {"type": "string"},
            },
            "required": ["path", "contents"],
        },
    }
]

messages = [{"role": "user", "content": task}]
json_retries = 0

while True:
    try:
        with client.messages.stream(
            model="claude-opus-5-6",
            max_tokens=64000,
            tools=tools,
            messages=messages,
        ) as stream:
            for event in stream:
                if event.type == "text":
                    print(event.text, end="", flush=True)
                elif event.type == "input_json":
                    # Tool input fragment - arrives immediately with eager streaming
                    print(event.partial_json, end="", flush=True)
            response = stream.get_final_message()
        json_retries = 0  # the cap is on consecutive failures of one turn
    except ValueError:
        # JSON the SDK could not parse at all. It raised before the tool_use
        # block completed, so there is no tool_use_id to answer; re-issue the
        # turn (bounded). API errors are not ValueError and propagate.
        json_retries += 1
        if json_retries > 2:
            raise
        continue

    # Server-side tool hit its iteration limit: append the turn and re-send
    if response.stop_reason == "pause_turn":
        messages.append({"role": "assistant", "content": response.content})
        continue

    if response.stop_reason == "schema_enforcement_failed":
        raise RuntimeError("output never matched the schema")

    tool_uses = [b for b in response.content if b.type == "tool_use"]
    if response.stop_reason in ("end_turn", "refusal") or not tool_uses:
        # end_turn, a text-only answer, or a refusal (which can cut a
        # tool_use off mid-input): nothing to run
        break
    if response.stop_reason == "max_tokens":
        # A truncated tool input parses as a valid partial object; don't run it.
        raise RuntimeError("tool input truncated; retry with a higher max_tokens")
    if response.stop_reason != "tool_use":
        raise RuntimeError(f"stopped early: {response.stop_reason}")

    # The SDK's tolerant parser can return a silently truncated or mistyped
    # input (for example at an unescaped inner quote), so validate first.
    tool_results = []
    for block in tool_uses:
        args = block.input
        if not (isinstance(args, dict) and isinstance(args.get("path"), str)
                and isinstance(args.get("contents"), str)):
            tool_results.append({"type": "tool_result", "tool_use_id": block.id, "is_error": True,
                                 "content": json.dumps({"INVALID_JSON": json.dumps(args)})})
            continue
        # `path` is untrusted model output: resolve it and reject anything that
        # escapes the project root (`..`, absolute paths, symlinks) before the
        # write - schema validation alone does not check this.
        target = (ROOT / args["path"]).resolve()
        if not target.is_relative_to(ROOT):
            tool_results.append({"type": "tool_result", "tool_use_id": block.id, "is_error": True,
                                 "content": "path escapes the project root"})
            continue
        tool_results.append({"type": "tool_result", "tool_use_id": block.id,
                             "content": run_tool(block.name, {**args, "path": str(target)})})
    messages.append({"role": "assistant", "content": response.content})
    messages.append({"role": "user", "content": tool_results})
```

---

## Получение итогового сообщения

```python
with client.messages.stream(
    model="claude-opus-5-6",
    max_tokens=64000,
    messages=[{"role": "user", "content": "Hello"}]
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)

    # Get full message after streaming
    final_message = stream.get_final_message()
    print(f"\n\nTokens used: {final_message.usage.output_tokens}")
```

SDK собирает текст, входы инструментов и usage, поэтому не собирайте их из событий сами.

---

## Обработка ошибок в потоках

```python
try:
    with client.messages.stream(
        model="claude-opus-5-6",
        max_tokens=64000,
        messages=[{"role": "user", "content": "Write a story"}]
    ) as stream:
        for text in stream.text_stream:
            print(text, end="", flush=True)
except anthropic.APIConnectionError:
    print("\nConnection lost. Please retry.")
except anthropic.RateLimitError:
    print("\nRate limited. Please wait and retry.")
except anthropic.APIStatusError as e:
    print(f"\nAPI error: {e.status_code}")
```

---

## Типы событий потока

| Тип события            | Описание                 | Когда срабатывает                     |
| --------------------- | --------------------------- | --------------------------------- |
| `message_start`       | Содержит метаданные сообщения   | Один раз в начале             |
| `content_block_start` | Начало нового блока содержимого | Когда начинается блок text/tool_use |
| `content_block_delta` | Инкрементальное обновление содержимого  | Для каждого токена/фрагмента              |
| `content_block_stop`  | Блок содержимого завершён      | Когда блок заканчивается             |
| `message_delta`       | Обновления на уровне сообщения       | Содержит `stop_reason`, usage     |
| `message_stop`        | Сообщение завершено            | Один раз в конце                   |

## Лучшие практики

1. **Всегда сбрасывайте вывод** - используйте `flush=True`, чтобы показывать токены сразу
2. **Обрабатывайте частичные ответы** - если поток прерван, содержимое может быть неполным
3. **Отслеживайте использование токенов** - событие `message_delta` содержит информацию об использовании
4. **Используйте таймауты** - задайте подходящие таймауты для вашего приложения
5. **По умолчанию используйте streaming** - вызывайте `.get_final_message()`, чтобы получить полный ответ даже при streaming: это даёт защиту от таймаута без необходимости обрабатывать отдельные события
6. **Большой `max_tokens` без streaming бросает `ValueError`** - SDK отказывается от не-streaming запросов, которые по его оценке превысят ~10 минут (простаивающие соединения отваливаются). Передайте `stream=True` / используйте `messages.stream()`, или явно переопределите `timeout`, чтобы отключить эту защиту.
