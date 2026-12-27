# Подсчёт токенов

Используйте endpoint `count_tokens` (`POST /v1/messages/count_tokens`) для точных
счётчиков токенов против моделей Claude. Счётчики токенов **зависят от модели**: передавайте
тот же model ID, который будете использовать для inference.

**Не используйте `tiktoken`.** Это токенизатор OpenAI. Он недосчитывает токены Claude
примерно на 15-20% на типичном тексте и гораздо сильнее на коде или неанглийском
вводе. Любая оценка из `tiktoken`, `gpt-tokenizer` или подобных неверна для
Claude.

## Подсчитать файл или строку

```python
from anthropic import Anthropic

client = Anthropic()
resp = client.messages.count_tokens(
    model="claude-opus-5-6",
    messages=[{"role": "user", "content": open("CLAUDE.md").read()}],
)
print(resp.input_tokens)
```

TypeScript: `await client.messages.countTokens({model, messages})` ->
`.input_tokens`. Другие SDK: см. `{lang}/claude-api/README.md`.

## CLI

```sh
ant messages count-tokens --model claude-opus-5-6 \
  --message '{role: user, content: "@./CLAUDE.md"}' \
  --transform input_tokens -r
```

## Сравнение файла между двумя версиями

Endpoint без состояния: посчитайте каждую версию отдельно и вычтите:

```python
from anthropic import Anthropic
import subprocess

client = Anthropic()
def count(text: str) -> int:
    return client.messages.count_tokens(
        model="claude-opus-5-6",
        messages=[{"role": "user", "content": text}],
    ).input_tokens

before = subprocess.check_output(["git", "show", "HEAD:CLAUDE.md"], text=True)
after = open("CLAUDE.md").read()
print(count(after) - count(before))
```

Полная документация: см. запись Token Counting в `shared/live-sources.md`.
