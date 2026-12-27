# Managed Agents: multiagent-сессии

Агент-координатор может делегировать другим агентам внутри одной сессии. Все агенты **делят контейнер и файловую систему**; каждый работает в собственном **потоке**: изолированный по контексту поток событий с собственной историей разговора, моделью, system-промптом, tools, MCP-серверами и skills (из собственной конфигурации того агента). Потоки постоянны: координатор может отправить follow-up subagent, которого вызывал раньше, и тот subagent сохраняет свои предыдущие ходы.

SDK автоматически ставит beta-заголовок `managed-agents-2026-04-01` на все вызовы `client.beta.{agents,sessions}.*`; для multiagent дополнительный заголовок не нужен.

---

## Когда это использовать: начните с `self`, затем добавьте более дешёвых workers

**Если работа агента делится на независимые куски** (несколько источников для исследования, много файлов или записей для обработки, всё в форме "посмотрите N вещей, затем суммируйте"), или один кусок заполнил бы его контекст чтением, **используйте multiagent-сессию вместо одного длинного однопотокового цикла.** Каждый делегированный кусок работает в собственном потоке со свежим контекстным окном, потоки работают параллельно в том же контейнере, и возвращается только отчёт каждого subagent, поэтому контекст координатора остаётся маленьким. Код оркестрации писать не нужно: координатор автоматически получает tools делегирования и решает, когда их использовать, а ваш клиент по-прежнему создаёт одну сессию и читает один стрим. Дайте каждому такому агенту также dynamic workflows, со строкой в system-промпте, говорящей, когда стартовать workflow run: run лучше roster справляется с работой из многих кусков, например сотен документов; см. § Dynamic workflows ниже.

**Не для одного вопроса за раз.** Агент, который отвечает на вопросы или решает задачи по одному за раз (Q&A по документам, tutoring solver, support-агент), сам вырабатывает каждый ответ: нет roster дополнительных solver, checker, voter или auditor, которые переделывают или оценивают тот же ответ, и нет клиентского второго прохода (цикл перепроверки, другая сессия или другой вызов модели), который его проверяет, голосует по нему или просит другой ответ. Это держится независимо от того, насколько сильно запрос подчёркивает точность; каждый лишний проход умножает стоимость каждого ответа. Проверка в вашем собственном коде, которая не вызывает модель (например подтверждение, что каждая процитированная цитата появляется дословно в источнике), нормальна, как и отправка ответа, который её не проходит, обратно в ту же сессию несколько раз максимум. Для точности дайте агенту документы и tools, которые ему нужны, скажите ему в его system-промпте проверять собственную работу до ответа, и поднимите его effort выше default модели (`model: {"id": ..., "effort": ...}`: `shared/managed-agents-core.md` § Effort on the agent model); на Claude Fable 5.2 и Claude Mythos 5.2 идите выше `high` только там, где измерен выигрыш. Advisor, которого агент консультирует mid-turn (§ Advisor), это отдельный выбор, не лишний проход. Если пользователь явно просит checker, соберите его и скажите, что он добавляет к стоимости каждого ответа. Roster или workflow run для вопроса, чья работа делится на независимые куски: если одному вопросу нужно прочитать много источников или файлов, делегирование того чтения копиям агента всё ещё нормально (шаг 1, но с `workflows: {"type": "disabled"}` и без предложения run шага 1 в system-промпте). Только вопрос, охватывающий сотни документов, оставляет workflows включёнными. Это исключение для одного агента, делегирующего чтение вопроса себе: команда helpers или специалистов, которую просит пользователь, это команда, с workflows включёнными, даже когда она работает с одним предметом за раз.

**Шаг 1: наименьший полезный roster это сам агент.** Добавьте блок `multiagent`, чья единственная запись roster это `{"type": "self"}`. Координатор тогда может отдавать самодостаточные подзадачи копиям себя (та же модель, system-промпт и tools, минус способность делегировать дальше) и комбинировать то, что они сообщают. Workflows остаются включёнными, поэтому его system-промпт также говорит, когда стартовать workflow run (§ Dynamic workflows).

```python
agent = client.beta.agents.create(
    name="Research assistant",
    description="Researches a question end to end. A copy can be spawned to own one well-scoped sub-question.",
    model="claude-opus-5-6",
    system="You are a research assistant. When a request splits into independent sub-questions, delegate each to a copy of yourself, one self-contained task per copy, then verify and combine their reports. When a request needs dozens of sources read, start a workflow run that reads them in parallel and combines the findings.",
    tools=[{"type": "agent_toolset_20260401",
            "default_config": {"permission_policy": {"type": "auto"}},
            "configs": [{"name": n, "enabled": True} for n in ("web_fetch", "web_search")]}],  # research needs the web
    multiagent={"type": "multiagent_20261001",
                "subagents": {"type": "enabled", "predefined_agents": [{"type": "self"}]},
                "workflows": {"type": "enabled"}},
)

session = client.beta.sessions.create(
    agent=agent.id, environment_id=env.id, async_tools={"type": "enabled"},
    budget={"type": "limit", "max_list_cost": {"amount": "2500", "currency": "USD"}},  # $25.00 cap, runs included
)
```

**Шаг 2: перенесите работу с большим чтением на более дешёвую модель.** Делегированная исследовательская работа в основном поиск, чтение и извлечение: много входных токенов, мало сложного рассуждения. Создайте второго агента на меньшей модели текущего поколения (Claude Haiku 5.5, или Claude Sonnet 5.6, когда worker нужно больше суждения) с узким system-промптом и только теми tools, которые ему нужны, и перечислите его рядом с `self`. Запись roster это только ссылка: worker работает на собственных `model`, `system` и `tools`, и его токены биллятся по тарифам его собственной модели. Большая модель тратит токены на планирование, проверку и синтез; малая модель делает основное чтение.

```python
worker = client.beta.agents.create(
    name="Web researcher",
    description="Fast, low-cost, read-only researcher. Give it one well-scoped question; it searches, reads, and reports findings with sources.",
    model="claude-haiku-5-5",
    system="Answer exactly the question you are given. Search and read as much as you need, then report concise findings with a source URL or file path for every claim.",
    tools=[{
        "type": "agent_toolset_20260401",
        "default_config": {"enabled": False, "permission_policy": {"type": "auto"}},
        "configs": [{"name": n, "enabled": True} for n in ("read", "glob", "grep", "web_fetch", "web_search")],
    }],
)

lead = client.beta.agents.create(
    name="Research lead",
    description="Plans and synthesizes research. A copy can be spawned to own one large sub-analysis.",
    model="claude-opus-5-6",
    system="Plan the work. Delegate each independent, reading-heavy question to Web researcher, one self-contained task per spawn, several in parallel. When there are more questions than a few spawns can cover, start a workflow run that gives each to Web researcher. Keep verification and the final synthesis for yourself; spawn a copy of yourself only for a sub-analysis that needs your full capability.",
    tools=[{"type": "agent_toolset_20260401",
            "default_config": {"permission_policy": {"type": "auto"}},
            "configs": [{"name": n, "enabled": True} for n in ("web_fetch", "web_search")]}],  # the lead verifies sources itself
    multiagent={"type": "multiagent_20261001",  # reading goes to the cheaper worker, in threads and in runs
                "subagents": {"type": "enabled", "predefined_agents": [worker.id, {"type": "self"}],
                              "inline_agents": {"type": "disabled"}},
                "workflows": {"type": "enabled", "predefined_agents": [worker.id],
                              "inline_agents": {"type": "disabled"}}},
)
```

**Шаг 3: добавьте выделенных специалистов.** Когда подзадачи требуют разных навыков, дайте каждой собственного агента (собственную модель, узкий system-промпт и только те tools, которые ему нужны) и внесите их в roster по ID рядом с `self`. Здесь lead сам вносит изменение, отправляет тот же brief ревью нескольким read-only потокам reviewer для независимых проходов (один внесённый в roster агент может быть spawned много раз) и отдаёт test writer самодостаточный brief; затем он дедуплицирует находки, проверяет каждую против кода и оставляет исправление и сводку себе.

```python
reviewer = client.beta.agents.create(
    name="Concurrency reviewer",
    description="Read-only reviewer for race conditions, deadlocks, lost updates, and retry/idempotency bugs. Give it the changed file paths and the invariants that must hold; it reports findings with file:line evidence. Spawn several on the same change for independent reviews.",
    model="claude-sonnet-5-6",
    system="Review only the files you are pointed at. Look for concurrency bugs: unsynchronized shared state, lock ordering, non-atomic read-modify-write, retries without idempotency. Report each finding as file:line, the interleaving that triggers it, and a suggested fix; say plainly if you found none.",
    tools=[{"type": "agent_toolset_20260401", "default_config": {"enabled": False, "permission_policy": {"type": "auto"}},
            "configs": [{"name": n, "enabled": True} for n in ("read", "glob", "grep")]}],
)
test_writer = client.beta.agents.create(
    name="Test writer",
    description="Writes and runs tests. Give it the module path, the behavior to pin down, and the test command; it adds test files, runs them, and reports results with output.",
    model="claude-sonnet-5-6",
    system="Write focused tests for the behavior you are given, run them with the command you are given, and report pass/fail, the relevant output, and the paths of files you added. Do not edit non-test code; if the code under test looks wrong, report that instead.",
    tools=[{"type": "agent_toolset_20260401", "default_config": {"enabled": True, "permission_policy": {"type": "auto"}},
            "configs": [{"name": n, "enabled": False} for n in ("web_fetch", "web_search")]}],
)
lead = client.beta.agents.create(
    name="Engineering lead",
    description="Plans and makes code changes and integrates specialist reports. A copy can be spawned to own one independent change.",
    model="claude-opus-5-6",
    system="Make the change yourself. Then, in parallel, send the changed paths and invariants to three Concurrency reviewers and the module path and test command to Test writer. When the change touches more files than three reviewers can cover, start a workflow run that gives each file to a Concurrency reviewer instead. Merge and de-duplicate the reviewers' findings, check each against the code before acting on it, fix, and have Test writer re-run. Keep design decisions and the final summary for yourself.",
    tools=[{"type": "agent_toolset_20260401",
            "default_config": {"permission_policy": {"type": "auto"}},
            "configs": [{"name": n, "enabled": False} for n in ("web_fetch", "web_search")]}],
    multiagent={"type": "multiagent_20261001",  # only the listed agents, no inline ones
                "subagents": {"type": "enabled", "predefined_agents": [reviewer.id, test_writer.id, {"type": "self"}],
                              "inline_agents": {"type": "disabled"}},
                "workflows": {"type": "enabled", "predefined_agents": [reviewer.id],
                              "inline_agents": {"type": "disabled"}}},
)
```

Та же форма подходит пайплайну разных специалистов: быстрый экстрактор документов (например на Claude Haiku 5.5), который пишет один JSON-файл на каждый входной документ, verifier, который проверяет каждый файл против его источника, и lead, который применяет исправления и пишет финальную таблицу в `/mnt/session/outputs/`. Кладите входные и выходные пути в каждую задачу: потоки делят файловую систему контейнера, не разговор друг друга.

- **Хорошие совпадения:** параллельное исследование по источникам; чтение большого объёма материала без заполнения контекста координатора; специалисты с узкими промптами и наборами tools, а не один агент, несущий каждый инструмент. **Плохое совпадение:** маленькая одношаговая задача: каждое делегирование стоит round-trip и повторного брифинга.
- **Пишите `name` и `description` так, чтобы их читал координатор.** Координатор выбирает, кого spawn, по имени и описанию каждой записи roster (запись `self` перечислена под собственным именем координатора), поэтому скажите, в чём хорош каждый агент и что ему отдавать. Имена должны быть уникальны по roster; не называйте агента `self`.
- **Скажите, как делегировать, в system-промпте координатора**: что отдавать и кому, сколько сразу, что оставить себе, и что слишком мало, чтобы стоило делегировать (образец промпта *Delegating to subagents* в `shared/model-migration.md` это стартовая точка). Subagent не видят разговор координатора, поэтому каждая задача должна нести пути, ограничения и формат отчёта, которые ей нужны. Spawn возвращается сразу; отчёт subagent приходит на более позднем ходе координатора.
- **Списки доменов web-tools слоятся, никогда не расширяются.** Вызовы `web_search` / `web_fetch` агента roster связаны его собственными `allowed_domains` / `blocked_domains`, списками каждого агента, который его вызвал, и текущими списками координатора (allow-lists пересекаются, block-lists объединяются). Держите allow-list каждого агента roster внутри allow-list координатора: непересекающиеся списки оставляют инструмент присутствующим, но каждый вызов падает `url_not_allowed`. См. `shared/managed-agents-tools.md` § Web search & web fetch settings.
- **Dynamic workflows на каждой команде.** Workflows включены по умолчанию на этом типе; оставьте их включёнными и скажите в system-промпте, какие задачи стартуют workflow run, для работы вроде ревью сотен документов, перекрёстной проверки многих источников или повторения того же шага по многим предметам: см. § Dynamic workflows ниже.
- **Лимиты:** до 20 записей roster (не больше одного `self`; каждый внесённый в roster агент может быть spawned много раз), один уровень делегирования (член roster не должен иметь собственный `multiagent`), и не больше 25 дочерних потоков на сессию, включая idle: архивируйте законченные потоки, если длинной сессии нужно больше (см. *Прерывание и архивирование потоков* ниже).

Разделы ниже это справочник по roster, потокам, событиям и обработке на стороне клиента; руководство платформы: `https://platform.claude.com/docs/en/managed-agents/multiagent-orchestration.md`.

---

## Объявите roster на координаторе

`multiagent` это **верхнеуровневое поле** на `agents.create()` / `agents.update()`, **не** запись `tools[]`. Его тип `multiagent_20261001`; `subagents.predefined_agents` перечисляет до 20 записей roster. Dynamic workflows включены, если `workflows` не `{"type": "disabled"}`; пишите `{"type": "enabled"}` и добавьте строку system-промпта, которая говорит, когда стартовать run, если пользователь не сказал не использовать workflows или не попросил держать стоимость агента низкой (§ Dynamic workflows). Roster разрешается из конфигурации координатора, поэтому `sessions.create()` для него ничего не нужно; при включённых workflows дайте сессии бюджет (`shared/managed-agents-core.md` § Session budgets).

```python
orchestrator = client.beta.agents.create(
    name="Engineering lead",
    model="claude-opus-5-6",
    system="You coordinate engineering work. Delegate code review to the reviewer and test writing to the test agent. For a change across many files, start a workflow run that reviews them in parallel.",
    tools=[{"type": "agent_toolset_20260401",
            "default_config": {"permission_policy": {"type": "auto"}},
            "configs": [{"name": n, "enabled": False} for n in ("web_fetch", "web_search")]}],
    multiagent={
        "type": "multiagent_20261001",
        "subagents": {
            "type": "enabled",
            "predefined_agents": [
                reviewer.id,                                            # bare string - latest version
                {"type": "agent", "id": test_writer.id, "version": 4},  # pinned version
                {"type": "self"},                                       # the coordinator itself
            ],
            "inline_agents": {"type": "disabled"},                      # only the listed agents
        },
        "workflows": {"type": "enabled", "predefined_agents": [reviewer.id],
                      "inline_agents": {"type": "disabled"}},           # runs use the reviewer too
    },
)

session = client.beta.sessions.create(
    agent=orchestrator.id, environment_id=env.id, async_tools={"type": "enabled"},
    budget={"type": "limit", "max_list_cost": {"amount": "2500", "currency": "USD"}},
)
```

| Запись roster | Форма | Заметки |
|---|---|---|
| Строковый shorthand | `"agent_abc123"` | Ссылается на последнюю версию сохранённого агента. |
| Ссылка на агента | `{type: "agent", id, version?}` | Опустите `version`, чтобы зафиксировать последнюю на момент сохранения координатора. |
| Self | `{type: "self"}` | Координатор может spawn копии себя. |

Advisor это не запись roster: это член `advisor` (§ Advisor). `subagents.inline_agents` (включены по умолчанию) также позволяет агенту делегировать агентам, которых он определяет сам, которые работают на модели координатора со всеми его tools. Когда roster нужен, чтобы зафиксировать более дешёвых workers или узкие наборы tools, задайте его `{"type": "disabled"}`, чтобы держать агента на перечисленных, и, когда workflows включены, сделайте то же под `workflows`, перечислив тех workers в `workflows.predefined_agents`.

Если сессия создана с `agent_with_overrides` (см. `shared/managed-agents-core.md` -> Override agent configuration for a session), эти overrides применяются к **координатору и его копиям `self`**. Агенты roster, на которых ссылаются по ID, всегда используют собственную конфигурацию на момент создания: overrides к ним не распространяются.

Поток координатора получает tools делегирования для работы с roster: `list_agents` (увидеть roster) и `send_to_agent` (задача или сообщение члену). До **20 уникальных агентов** в roster; координатор может spawn **несколько копий** каждого. **Только один уровень делегирования**, и это enforced, а не тихо сглажено: внесение в roster агента, у которого самого задан `multiagent` (`multiagent_20261001` или более старый `coordinator`), проваливает create или update с ошибкой валидации.

**Пины inference geo должны быть одинаковыми по roster.** Когда агенты фиксируют географию инференса (`model.inference_geo`: см. `shared/managed-agents-core.md` § Pinning inference geography), пин координатора и пин каждого члена roster должны все быть одним и тем же значением или все быть не заданы. Несовпадающий roster это ошибка валидации 400, и когда агент сохраняется, и когда override `model` при create сессии меняет любой из пинов.

**Уход с типа `coordinator`.** Более старый тип `coordinator` (`{"type": "coordinator", "agents": [...]}`) делегирует только агентам, которых перечисляет, и не может стартовать workflow runs. Чтобы увести агента с него, отправьте весь блок в одном `agents.update()`:
- тип `multiagent_20261001`, с записями `agents` как `subagents.predefined_agents` (те же формы), записью advisor как `advisor: {"type": "enabled", "model": ...}`, и `workflows: {"type": "enabled"}`, если пользователь не сказал не использовать workflows или не попросил держать стоимость агента низкой (отправьте строку system-промпта, которая говорит, когда стартовать run, в том же update, и скажите пользователю, как говорит § Dynamic workflows);
- `subagents.inline_agents: {"type": "disabled"}`, чтобы держать его на перечисленных агентах как раньше, и, когда workflows включены, то же под `workflows`, перечислив тех агентов в `workflows.predefined_agents`;
- если advisor был единственной записью, вместо этого `subagents` и `workflows` оба `{"type": "disabled"}`: тот агент делает свою работу сам.

Смена типа заменяет весь блок, поэтому член, которого вы опускаете, берёт свой default; существующие сессии держат старый блок.

На Amazon Bedrock `multiagent` принимает только тип `coordinator` (`{"type": "coordinator", "agents": [...]}`), и модели advisor недоступны. Везде иначе `multiagent_20261001` нужен beta-заголовок `managed-agents-2026-04-01`. Если API отвергает тип, покажите пользователю ошибку и не меняйте beta-заголовки, которые шлёт код.

---

## Dynamic workflows: включены для каждой команды агентов

Включите **dynamic workflows** для каждого агента, который использует других агентов, и для любой работы с многими кусками: ревью сотен документов, перекрёстная проверка многих источников, повторение того же шага по многим предметам. Агент тогда может написать **workflow**, программу, которая запускает многих агентов по фазам и комбинирует то, что они возвращают; сервер исполняет workflow в фоне как **workflow run**, поэтому агент может продолжать работу или закончить свой ход, пока run идёт. Это `multiagent: {"type": "multiagent_20261001", "workflows": {"type": "enabled"}}` на агенте Managed Agents, для которого вы пишете код, не собственные dynamic workflows Claude Code (его инструмент `Workflow`).

**Если пользователь сказал не использовать workflows, или попросил держать стоимость агента низкой** ("keep it cheap"): в запросе или в любой момент, пока вы собираете, оставьте их выключенными, и скажите в закрывающем ответе, что они выключены и как их включить. Пишите `workflows: {"type": "disabled"}`, потому что workflows включены по умолчанию на типе `multiagent_20261001`. Общее описание работы это не такой запрос, и пользователь, который ничего не сказал о dynamic workflows, не сказал нет: для любой команды агентов включите их.

**Что сказать пользователю.** Когда вы включаете dynamic workflows, на новом агенте или на том, который переводите или обновляете, скажите в закрывающем ответе, что они включены, что они делают для этой работы (многие агенты проходят её куски по фазам, в фоне; когда кусков больше, чем roster может выполнить сразу, run заканчивает их без пачекования), что каждый агент в run использует токены, поэтому сессии нужен бюджет, и как их выключить (`workflows: {"type": "disabled"}`).

**Агент может запускать dynamic workflows с roster и advisor или без них.** Workflow run может использовать агентов, которых вы перечисляете в `workflows.predefined_agents`, и определять собственных агентов; он не использует roster.
- **Roster** (`subagents.predefined_agents`, выше): агент отдаёт хорошо scoped задачи более дешёвым workers или специалистам с собственными system-промптами и tools. Каждый агент работает в собственном потоке сессии, который вы можете перечислить и стримить, и у агента также может быть advisor.
- **Dynamic workflows** (`"workflows": {"type": "enabled"}`, включены с roster или без): агент стартует run, когда его system-промпт говорит, что задача этого требует: работа из многих кусков, параллельная работа, или длинная задача, которая должна закончиться раньше. Задачи с большим числом кусков, чем 25 дочерних потоков сессии могут держать сразу, всегда этого требуют: roster пришлось бы выполнять их пачками. Workflow может запускать агентов, перечисленных в `workflows.predefined_agents`, и агентов, которых он определяет (см. "Что получают агенты run" ниже). Вы следуете за run по его фазам и можете читать каждый его поток.
- **Ни того, ни другого:** простые или одношаговые агенты, и агенты, которые отвечают на один вопрос за раз, когда ответ не нуждается в fan-out (тот, что делегирует чтение вопроса копиям себя, получает roster с workflows disabled; команда helpers или специалистов, которую просит пользователь, всё ещё получает workflows). Каждый агент в run использует токены, поэтому задайте бюджет сессии, когда они включены (ниже).

**Чтобы включить,** задайте `multiagent` типу `multiagent_20261001` с включённым `workflows`. Workflows по умолчанию enabled на том типе, но напишите это явно. Чтобы workflow run мог использовать агентов, которых вы уже создали, перечислите их: `workflows: {"type": "enabled", "predefined_agents": [...]}` (до 20, те же формы записей, что у `subagents.predefined_agents`). `workflows.inline_agents` (default `{"type": "enabled"}`), заданный `{"type": "disabled"}`, не даёт workflow определять собственных агентов; список тогда нуждается хотя бы в одном агенте, иначе запрос это 400. `subagents` работает так же: `subagents: {"type": "enabled", "predefined_agents": [...]}` это roster (необязательный, до 20), и `subagents.inline_agents` (default `{"type": "enabled"}`) позволяет агенту также делегировать агентам, которых он определяет сам; заданный `{"type": "disabled"}`, roster нуждается хотя бы в одном агенте, иначе запрос это 400. Для advisor добавьте `advisor: {"type": "enabled", "model": ...}` к тому же блоку. На этом типе advisor это только член `advisor`: никогда запись `{"type": "advisor"}` в `subagents.predefined_agents`. При create член, которого вы опускаете, берёт свой default (`workflows` и `subagents` enabled, `advisor` disabled):

```python
agent = client.beta.agents.create(
    name="Contract Reviewer",
    model="claude-opus-5-6",
    system="You review contracts. When you're asked to review more than a few contracts, start a workflow run that reads them in parallel and combines the findings. Review one or two contracts yourself, without a run.",
    tools=[{"type": "agent_toolset_20260401",
            "default_config": {"permission_policy": {"type": "auto"}},
            "configs": [{"name": n, "enabled": False} for n in ("web_fetch", "web_search")]}],
    multiagent={"type": "multiagent_20261001", "workflows": {"type": "enabled"}},
)
```

В TypeScript:

```typescript
const agent = await client.beta.agents.create({
  name: "Contract Reviewer",
  model: "claude-opus-5-6",
  system: "You review contracts. When you're asked to review more than a few contracts, start a workflow run that reads them in parallel and combines the findings. Review one or two contracts yourself, without a run.",
  tools: [{
    type: "agent_toolset_20260401",
    default_config: { permission_policy: { type: "auto" } },
    configs: [{ name: "web_fetch", enabled: false }, { name: "web_search", enabled: false }],
  }],
  multiagent: { type: "multiagent_20261001", workflows: { type: "enabled" } },
});
```

В файле агента `ant apply` тот же блок `multiagent` идёт в YAML frontmatter.

**Используйте собственные типы SDK.** Релиз SDK, который добавляет dynamic workflows, имеет типы для блока `multiagent_20261001` (`BetaManagedAgentsMultiagent20261001Params` в Python и TypeScript) и для каждого события `workflow_run.*`. На более старом релизе попросите пользователя обновить SDK (Python нуждается в 1.13.0 или новее; проект 0.x обновляется через `python/claude-api/sdk-upgrade.md`); если они откажутся, или ни один релиз ещё не имеет типов, соберите запрос через cURL / `ant` и оставьте заметку обновить. Не кастуйте блок или события и не заглушайте type checker, чтобы более старый SDK их принял.

**При включённых workflows всегда добавляйте строку system-промпта, которая говорит, когда стартовать run.** Вы описываете работу в `user.message`; агент пишет workflow и решает, стартовать ли run, поэтому нет API-вызова, который стартует один. Включение workflows даёт агенту способность стартовать runs, но его также следует подсказать её использовать. Агент contract-review выше использует этот system-промпт:

```text
You review contracts. When you're asked to review more than a few contracts, start a workflow run that reads them in parallel and combines the findings. Review one or two contracts yourself, without a run.
```

Чтобы адаптировать его, назовите виды задач в области агента, которые требуют run, такие как сканирование всего репозитория или проверка многих источников, и маленькие задачи, которые агент должен делать сам. Держите runs на задачах, которым они нужны: никогда "always use a workflow run", потому что каждый агент в run использует токены. Пользователь также может попросить run в `user.message`.

**System-промпт также может формировать, как run делает работу.** Агент пишет workflow из того, что говорит его промпт, поэтому добавляйте строки вроде этих, когда работа этого требует, сформулированные для области агента (чтобы улучшить run, который уже произошёл, сначала следуйте "Прочитайте workflow, прежде чем что-либо менять" ниже):
- **Второй взгляд, когда промах дорог** (пользователь подчёркивает точность или полноту, или работа это ревью, аудит или исследование): "In a run, use one agent per contract. Then have a second agent review every contract, not only the flagged ones, and look for what the first one missed. Anything that fails review is redone and reviewed again." Чтение параллельно и комбинирование даёт скорость и покрытие; ревью каждого предмета это то, что поднимает качество. Это также добавляет примерно ещё одного агента на предмет: скажите об этом в закрывающем ответе. Когда работа с ревью могла бы превысить лимит run в 1,000 (§ Лимиты), пусть каждый агент берёт несколько предметов. Опустите это, когда пользователь хочет работу дешёвой или быстрой. Это про предметы run: это не меняет "Не для одного вопроса за раз" (выше).
- **Когда агент падает:** "One agent failing must not fail the run. List a contract whose agent failed as not covered."
- **Дата и время:** агенты run их не знают. "Take the current time inside the workflow and give the date and time to every agent." Сегодня workflow может читать часы (в UTC; API этого не обещает), поэтому это работает для агента без `bash`.
- **Лимит времени:** "Give the run a one-hour time limit." Время жизни run по умолчанию 24 часа, и агент может задать более короткое (§ Лимиты), поэтому просите лимит в несколько раз длиннее, чем работа должна занять, и меньше 24 часов.

**Скажите пользователю, на чём вы собрали.** В закрывающем ответе скажите, что агент собран на Claude Managed Agents, и, если вы включили dynamic workflows, скажите это. Если вы выбрали Managed Agents, потому что проект уже его использует, или потому что CLAUDE.md пользователя или ваши файлы памяти говорят, что они его используют, скажите это одним предложением.

**Что получают агенты run.** Каждый поток run выполняет агента, перечисленного в `workflows.predefined_agents`, или агента, которого определяет workflow. Перечисленный агент работает со своей собственной конфигурацией, как агент roster, когда координатор ему делегирует. Агент, которого определяет workflow, получает system-промпт от workflow и работает на модели агента сессии. Он получает `tools`, `mcp_servers` и skills агента сессии (все из них сегодня; API этого не обещает), и его tools сохраняют свои политики прав. Без списка workflow определяет каждого агента, которого запускает. Сервер создаёт потоки сессии для run по мере того, как workflow в них нуждается (§ Слежение за run ниже).

**Правила:**
- **Updating:** `agents.update()`, который шлёт тип `multiagent_20261001` агенту, у которого он уже есть, мержится в сохранённый блок, уровень за уровнем. Каждому объекту, который вы шлёте, нужен его `type`. Ключ, который вы опускаете, сохраняет сохранённое значение. Ключ, который вы шлёте как `null`, возвращается к своему default, как и каждый ключ внутри него. Список `predefined_agents`, который вы шлёте, заменяет сохранённый список. Член, которого вы шлёте с `type`, иным, чем сохранённый (`disabled` в `enabled`, скажем), заменяется целиком, поэтому шлите его `inline_agents` и `predefined_agents` вместе с ним. Update, который опускает `multiagent`, сохраняет всё. Update, который меняет тип, заменяет весь блок (§ Объявите roster на координаторе).
- **Выключение:** отправьте `workflows: {"type": "disabled"}` в `agents.update()`; оно остаётся выключенным, пока update снова не включит. Не шлите `workflows: null`: `null` возвращает член к его default, и default для `workflows` это enabled.
- **Существующие сессии** копируют настройку, когда сессия создаётся; последующая смена агента их не меняет.
- **Агент с заданным `multiagent` (любого типа) не может быть внесён в roster** другим агентом, или перечислен в `workflows.predefined_agents` другого агента.
- **Агент с кастомным инструментом с именем `ant__...` принимает только update, который шлёт `tools` без имени `ant__`**: переименуйте или снимите инструмент в update, который включает workflows. Новая сессия, чей агент (после любых overrides), или агент в её roster или в `workflows.predefined_agents`, имеет такой инструмент, отвергается с 400; существующие сессии продолжаются.
- **Бюджет:** задайте бюджет сессии, когда создаёте сессию, чтобы ограничить её расход, включая runs: вы не можете добавить его существующей сессии (`shared/managed-agents-core.md` § Session budgets). Runs паузят, когда сессия достигает бюджета, и runs, которые бюджет паузнул, возобновляются, когда вы поднимаете или снимаете его. Сумма в центах: `max_list_cost.amount` `"25000"` это $250.00, не $25,000.

**Слежение за run.** Вы следите за run через его события; вы не видите сам workflow или вызовы агента, которые стартуют и управляют runs. Эти события появляются на стриме основного потока, и listing событий сессии тоже их возвращает. У них нет webhooks.

| Событие | Выделяющееся в payload |
|---|---|
| `workflow_run.created` | `workflow_run_id` (начинается с `wrun_`), `name` run (написанное моделью, или назначенное сервером) и `description` (`null`, когда workflow его не даёт), `phases` (объявленные фазы workflow, каждая с `id`, `name` и `description`); следом идёт status-событие |
| `workflow_run.status_running` | `workflow_run_id`: run выполняется; отправляется, когда run начинает исполняться, что может быть через какое-то время после `created`, и снова при каждом resume после паузы на бюджете (resume после interrupt может его не отправить; run, который idle с самого начала, может сначала получить `workflow_run.status_idle`) |
| `workflow_run.status_idle` | `workflow_run_id`: run был паузнут, например на бюджете сессии (имя состояния `idle`); событие не говорит почему, и пауза после interrupt может его не отправить |
| `workflow_run.status_ended` | `workflow_run_id`, `result` (union по `type`: `{"type": "completed"}`, `{"type": "error", "error": {"type": ..., "message": ...}}`, или `{"type": "stopped"}`): всегда последнее status-событие run |
| `workflow_run.error` | `workflow_run_id` (`null`, когда run не создавался), `error` (`type` и `message`, те же поля, что у `result.error`): сообщает ошибку run, или старт, который сервер отверг. Старт на лимите открытых runs (10 по умолчанию) отвергается с `error.type` `max_workflow_runs_error`, который появляется только на этом событии, с `workflow_run_id` `null`. Run, который заканчивается с `result.type: "error"`, сначала шлёт это событие, с той же ошибкой, а затем `workflow_run.status_ended`; продолжайте отслеживать run, пока не придёт `status_ended` |
| `workflow_run.phase_started` | `workflow_run_id`, `workflow_run_phase_id` (сегодня всегда `id` фазы в `phases`; у события нет имени, поэтому ищите его там, и откатывайтесь к id) |
| `workflow_run.phase_ended` | `workflow_run_id`, `workflow_run_phase_id`, `phase_started_id` |

- **Сначала смотрите на `result.type`:** `result.type` это `completed`, когда workflow закончился (не знак, что работа прошла), `stopped`, когда агент остановил run или сессия была архивирована (событие не говорит, что именно), и `error`, когда run не смог закончить. Набор значений `result.type` может расти, поэтому считайте неизвестное как run, который закончился иначе. Только результат `error` имеет `result.error`, с `type` и `message` (короткое предложение, написанное сервером, без содержимого run, безопасное для логирования); у `status_ended` нет верхнеуровневого поля `error`. `result.error.type` это `timeout_error`, когда прошло время жизни run, `program_error`, когда workflow упал (его код упал, он позволил сбою на одном из своих потоков (или при создании одного) закончить run, или он нарушил правило для workflows, которое не лимит), `thread_limit_error`, когда run превысил лимит потоков (§ Лимиты), и `unknown_error`, когда сервер не смог продолжить run, run превысил один из дальнейших лимитов сервера на workflow, или сессия terminated на неустранимой ошибке; он может получить новые значения, поэтому считайте неузнанное как generic-сбой (`result.type` всё ещё `"error"`). Сбой чего-то, от чего зависит сессия (модель, MCP-сервер, учётные данные), приходит как `session.error` на стриме падающего потока и сам по себе run не заканчивает; но если он заставляет один из потоков run упасть, и workflow позволяет тому закончить run, run заканчивается с `program_error`, поэтому `program_error` не говорит, упал ли собственный код workflow или зависимость.
- **Фазы:** `phases` перечисляет фазы, которые объявляет workflow, и может быть пустым. Сегодня в списке все фазы run, и они выполняются по одной, в порядке списка, каждая не больше одного раза, но API этого не обещает, поэтому сопоставляйте конец фазы с её стартом по `phase_started_id`, не по позиции, и принимайте больше одной открытой фазы, стартовавшую фазу, которой нет в списке, и перечисленные фазы, которые никогда не стартуют, даже в run, который завершается (для тех ничего не отправляется). Что обещано: каждая фаза, которая стартует, также заканчивается, и фаза, всё ещё открытая, когда run заканчивается, получает свой `phase_ended` до `workflow_run.status_ended` run (после архивации сессии ни то, ни другое не приходит на стрим: перечислите события сессии, чтобы их прочитать). Различайте фазы по `id`, не по `name`: имена не гарантированно уникальны. События фаз говорят, какая фаза открыта, не закончилась ли её работа; событие конца run говорит, как run закончился.
- **Конец run достигает агента вне стрима.** После `workflow_run.status_ended` сервер шлёт агенту *ending notice*, и агент берёт ход по нему; то уведомление не событие ни на одном стриме, поэтому не ждите `agent.thread_message_received` от run.
- **Потоки run:** сервер создаёт потоки сессии для run по мере того, как workflow в них нуждается; вы можете перечислить, прочитать и стримить каждый как любой дочерний поток (§ Потоки), но не можете отправить ему вход или прервать его по ID (чтобы остановить потоки run, попросите агента остановить run: § Прерывание при открытых runs). Его `type` это обычный `session_thread`. Он несёт `workflow_run_id` run, как и `session.thread_created`, который его объявляет, поэтому вы можете сгруппировать потоки run. На каждом другом потоке, и на `session.thread_created`, который его объявляет, `workflow_run_id` это `null`. Для агента, перечисленного в `workflows.predefined_agents`, его `agent` это snapshot того агента, как на потоке агента roster, поэтому только `workflow_run_id` отличает его от делегированного потока. Для агента, которого определяет workflow (inline agent), его `agent` имеет `type: "inline"` и показывает `name`, `description` и `system`, которые дал ему workflow; его остальные поля это то, с чем тот агент работает (см. "Что получают агенты run" выше); у него нет `id`, `version` или `multiagent`. Ни одно событие не записывает результат потока в workflow; его `session.thread_status_terminated` на основном стриме говорит вам, что поток закончен (не вернул ли он результат; поток run со статусом `idle` всё ещё может продолжаться). Его lifecycle-события (`session.thread_created` и события `session.thread_status_*`, но не message-события) кросс-постятся на основной поток, и его thread webhooks отправляются, как для любого дочернего потока, поэтому отличайте status-события потока run от status-событий основного потока по `session_thread_id`, но потоки run не считаются к лимиту 25 дочерних потоков. Сервер архивирует каждый поток не позже конца его run, и может архивировать его, как только он вернёт результат или run с ним закончит; если поток всё ещё работает или ждёт вашего клиента, когда сервер его архивирует (в конце run или раньше), сервер сначала его останавливает, и вызов из того потока, который всё ещё ждёт вас, аннулирован (§ Пока run открыт). Архивный поток имеет статус `terminated`; архивировать потоки run самим не нужно, и пока его run открыт, вы не можете (400 с `error.details.error_code: "workflow_run_open"`, если сервер уже не архивировал поток).
- **Ни один эндпоинт не перечисляет runs.** После reconnect перечислите события сессии с `types[]`, заданным `workflow_run.created` и `workflow_run.status_ended`, чтобы найти открытые; добавьте `workflow_run.status_running` и `workflow_run.status_idle`, чтобы увидеть, какие idle (новейшее status-событие открытого run, когда оно у него есть, говорит running или idle; `status_running` не значит, что поток в работе, и run, паузнутый после interrupt, может всё ещё показываться как running).

**Когда работа закончена.** Пока run выполняется, сессия остаётся `running` (нет `session.status_idle`, кроме одного с `requires_action`, когда ни один поток не работает и один ждёт вашего клиента), но паузнутый run не держит сессию `running`, поэтому idle break gate в `shared/managed-agents-client-patterns.md` Pattern 5 всё ещё может сработать при открытых паузнутых runs, и idle `retries_exhausted` (агент сдался на ошибке) может прийти до или после того, как он прочитал уведомление run, и сам idle не говорит, что именно: не считайте его done; если сессия снова уходит в `running` сама, агент берёт свой ход по уведомлению, поэтому ждите следующего idle; иначе считайте это павшим ходом агента: отправьте `user.message`, чтобы агент продолжил, или прочитайте результат каждого run из его `workflow_run.status_ended`. После `workflow_run.status_ended` каждого run агент берёт ход по ending notice run (уведомление не событие, но события хода есть; run, законченный архивацией или terminate сессии, не получает ни уведомления, ни хода: вместо этого следует `session.status_terminated`). Сессия не испускает `session.status_idle` с `stop_reason` `end_turn`, пока агент не прочитал уведомление, поэтому работа закончена на первом таком idle без открытого run. Idle `requires_action`, `budget_reached` или `retries_exhausted` ничего не говорят об уведомлении, и idle, который вызывает ваш собственный запрос (interrupt, например), не считается: если run закончился с последнего idle, который считался, ждите следующего; после interrupt считайте только idle, который приходит после вашего следующего `user.message` или `user.define_outcome`; иначе обращайтесь с ним как с любым другим idle. Агент может стартовать ещё один run в своём ходе, поэтому проверьте снова. При заданном outcome ни одна оценка не стартует, пока run выполняется; ход агента по ending notice run может одну стартовать. Run, который паузнул ваш interrupt, всё ещё открыт, поэтому работа не закончена, пока он паузнут. Run, который заканчивается, пока сессия паузит на своём бюджете, получает ход агента только после того, как вы поднимете или снимете бюджет.

**Цикл, который следит за runs.** Откройте стрим, затем отправьте сообщение (`task`: текст запроса). Отслеживайте каждый run от `workflow_run.created` до `workflow_run.status_ended`; `workflow_run.error` это не конец run. Ответьте на вызов кастомного инструмента, чей `evaluated_permission` это `allow`, когда он приходит (для любого другого значения: `shared/managed-agents-tools.md` § Custom Tools); если сервер отвергает ответ (400), залогируйте это и продолжайте. Цикл ниже не отвечает на вызовы, которые паузят на подтверждение (`always_ask`, или `auto` без определения), поэтому паузнутый вызов ждёт бесконечно: добавьте ветку, которая отвечает на каждый `agent.tool_use`, `agent.mcp_tool_use` или `agent.custom_tool_use`, чей `evaluated_permission` это `ask` (§ Права tools и кастомные tools из потоков subagent показывает ответ; deny, когда unattended), и никогда ту, которая разрешает каждый вызов, что превратило бы `always_ask` в always allow. Остановитесь на idle с `end_turn`, когда нет открытого run, или когда сессия terminated. Цикл продолжает ждать на каждом другом idle, поэтому обрабатывайте `budget_reached` и `retries_exhausted` в собственном коде (см. "Когда работа закончена").

```python
open_runs: set[str] = set()
with client.beta.sessions.events.stream(session.id) as stream:
    client.beta.sessions.events.send(
        session.id,
        events=[{"type": "user.message", "content": [{"type": "text", "text": task}]}],
    )
    for event in stream:
        match event.type:
            case "workflow_run.created":
                open_runs.add(event.workflow_run_id)
            case "workflow_run.status_ended":
                open_runs.discard(event.workflow_run_id)
                print(f"Run {event.workflow_run_id} ended: {event.result.type}")
            case "agent.custom_tool_use" if event.evaluated_permission == "allow":
                # you write call_tool(): run the tool and return its result as text
                result = call_tool(event.name, event.input)
                try:
                    client.beta.sessions.events.send(
                        session.id,
                        events=[{
                            "type": "user.custom_tool_result",
                            "custom_tool_use_id": event.id,
                            "content": [{"type": "text", "text": result}],
                        }],
                    )
                except anthropic.BadRequestError as error:
                    # The server can refuse an answer that comes after it archived the call's thread.
                    print(f"Answer to {event.name} refused: {error.message}")
            case "session.status_idle":
                if not open_runs and event.stop_reason.type == "end_turn":
                    break
                # Any other idle: still waiting. Handle budget_reached and retries_exhausted here.
            case "session.status_terminated":
                break
```

```typescript
const openRuns = new Set<string>();
const stream = await client.beta.sessions.events.stream(session.id);
await client.beta.sessions.events.send(session.id, {
  events: [{ type: "user.message", content: [{ type: "text", text: task }] }],
});
loop: for await (const event of stream) {
  switch (event.type) {
    case "workflow_run.created":
      openRuns.add(event.workflow_run_id);
      break;
    case "workflow_run.status_ended":
      openRuns.delete(event.workflow_run_id);
      console.log(`Run ${event.workflow_run_id} ended: ${event.result.type}`);
      break;
    case "agent.custom_tool_use": {
      if (event.evaluated_permission !== "allow") break;
      // you write callTool(): run the tool and return its result as text
      const result = await callTool(event.name, event.input);
      try {
        await client.beta.sessions.events.send(session.id, {
          events: [{
            type: "user.custom_tool_result",
            custom_tool_use_id: event.id,
            content: [{ type: "text", text: result }],
          }],
        });
      } catch (error) {
        if (!(error instanceof Anthropic.BadRequestError)) throw error;
        // The server can refuse an answer that comes after it archived the call's thread.
        console.log(`Answer to ${event.name} refused: ${error.message}`);
      }
      break;
    }
    case "session.status_idle":
      if (openRuns.size === 0 && event.stop_reason.type === "end_turn") break loop;
      // Any other idle: still waiting. Handle budget_reached and retries_exhausted here.
      break;
    case "session.status_terminated":
      break loop;
  }
}
```

**Чтение workflow, который написал агент.** API не возвращает workflow ни на каком стриме или эндпоинте. Что вы можете прочитать, это имена и описания run и его фаз (`workflow_run.created`) и то, что workflow дал каждому из своих потоков (для агента, которого определил workflow, `system` на `agent` потока; и его первый вход, `agent.thread_message_received` на собственном стриме того потока). Чтобы прочитать сам workflow, спросите агента. Это платный ход в сессии пользователя: скажите это пользователю и сначала получите их одобрение, если одобрение, которое они уже дали, его не покрывает. Затем, когда работа закончена (выше), отправьте этот `user.message` сами (не встраивайте его в их код, если они не просят):

```text
Print the workflow that you started the run with, word for word, in one code block. Do not start another run.
```

Агент пишет его заново из собственного контекста, поэтому это копия агента, не запись: скажите это пользователю, и сверьте имена фаз в нём против `workflow_run.created` того run (который обрезает имена до 64 символов). После `agent.thread_context_compacted` на основном потоке он может больше не иметь workflow. Никогда не заставляйте агента выполнить работу снова, чтобы его получить: у нового run новый workflow. Если вы не можете получить workflow (например: пользователь отказался, ещё нет run, run всё ещё открыт, сессия архивирована, у агента его больше нет, или имена не совпадают), скажите это и работайте от событий и потоков.

**Прочитайте workflow, прежде чем что-либо менять**, когда вы помогаете пользователю улучшить качество, стоимость или скорость run, который уже произошёл. Это держится, даже когда тайминги событий, кажется, показывают причину, или изменение, которое вы имеете в виду, в собственном коде пользователя: тайминги показывают, когда выполнялась каждая фаза и поток, не чего workflow заставил их ждать. Если сообщение пользователя даёт точную правку (строку, которую добавить, настройку, которую сменить), сделайте её, скажите, что вы не читали workflow, и предложите его прочитать. Если нет, сначала прочитайте то, что не стоит платного хода: фазы run (`workflow_run.created`) и, для каждого его потока, его первый вход и, для агента, которого определил workflow, его `system` (выше). Они показывают, как работа была разделена и что каждому потоку сказали сначала, поэтому не говорите пользователю, что события этого показать не могут. Если вы не можете достичь событий сессии отсюда, скажите пользователю, что это можно прочитать без платного хода, и как. Затем, прежде чем править агента или код пользователя, прочитайте workflow, который использовал тот run. Если одобрение, которое пользователь уже дал, не покрывает платный ход, который стоит чтение workflow, сначала скажите пользователю, что вы его не читали, и спросите, читать ли: скажите, что это платный ход, и что то, что агент печатает, это его собственная копия, не запись. Ничего не правьте, пока они не ответят. Если пользователь отказывается, или вы не можете получить workflow (случаи выше; если run всё ещё открыт, сначала дождитесь его конца, но не ждите, если он паузнут, его состояние неясно, или он может идти часами), сделайте изменение и скажите в ответе, что это вывод из событий и потоков run, не из его workflow. Предложите прочитать workflow тоже, без просьбы, после первого run, который следует за изменением system-промпта агента, когда ни один поток не создаётся, пока фаза открыта, и когда результаты отличаются от run к run. Иначе он вам не нужен: не чтобы следить за run, и не чтобы сообщить его результат или стоимость.

Чтобы применить изменение к существующему агенту пользователя, обновите того агента (`agents.update()`): update, который меняет агента, делает новую версию под тем же ID, новые сессии, которые не фиксируют версию, её используют, и уже созданные сессии держат версию, с которой стартовали (`shared/managed-agents-core.md` § Versioning). Версию, зафиксированную в коде пользователя, тоже нужно сменить на новую версию, и агент, перечисленный в `subagents.predefined_agents` или `workflows.predefined_agents` другого агента, остаётся на перечисленной версии, пока update агента, который его перечисляет, не отправит список снова, назвав новую версию или никакой версии.

В workflow ищите: фазу, которая зависит от списка, который может быть пустым; как промпты, которые он пишет для своих агентов, определяют слова вроде "passed" или "confirmed"; значения, которые одна фаза возвращает и ни одна более поздняя фаза не использует и не проверяет; и агентов, которые должны судить независимо, чьи промпты не удерживают их от файлов друг друга (потоки run делят контейнер и файлы сессии). Если правило должно достичь каждого агента, пусть system-промпт говорит "state this to every agent word for word", затем ищите в workflow слова правила.

**Прерывание при открытых runs.** `user.interrupt` без `session_thread_id`, или называющий основной поток, останавливает ход агента. Он не заканчивает ни один run; ни одно событие, которое вы шлёте, не заканчивает run, и interrupt, называющий один из потоков run, ничего не останавливает. Runs сессии могут паузнуть или продолжать выполняться, и их события могут не показать, что именно. Время жизни паузнутого run может продолжать идти, поэтому run может закончиться с `timeout_error`.
- **Ожидающие вызовы tools:** после interrupt вызов инструмента потока run может всё ещё ждать вашего клиента. Ответьте на каждый. Чтобы отменить вызов, который просит подтверждения, deny его. Чтобы отменить разрешённый вызов кастомного инструмента, отправьте результат с `is_error`, заданным `true`, и текстом в `content`, который говорит почему. Пока сессия `idle` с `requires_action`, `user.message` возвращает 400, поэтому сначала ответьте на вызовы (с async tools обычно принимается: `shared/managed-agents-async-tools.md`).
- **Чтобы остановить runs,** отправьте `user.message`, просящий агента остановить свои runs. Остановленный run заканчивается с `result.type: "stopped"`. Пока сессия `idle` с `budget_reached`, `user.message` возвращает 400, пока вы не поднимете или не снимете бюджет.
- **Чтобы продолжить,** отправьте `user.message`, просящий агента продолжить свои runs. После interrupt runs могут ждать это сообщение. Если сессия `idle` с `budget_reached`, сначала поднимите или снимите бюджет.
- **Результаты run:** run, который заканчивается после interrupt, всё ещё шлёт `workflow_run.status_ended`. Ход агента по его ending notice может не прийти: отправьте `user.message`, или прочитайте `result` сами.

**Пока run открыт:**
- **Статус сессии:** выполняющийся run держит сессию `running`, даже пока ни один из её потоков не в работе, и не приходит `session.status_idle`, кроме одного с `requires_action` (ни один поток не работает, один ждёт вашего клиента); после окончания run она обычно остаётся `running` на ходе агента по уведомлению (idle `requires_action` или `retries_exhausted` может прийти первым, и interrupt или бюджет может удержать уведомление). Idle run не держит сессию `running`, поэтому при всех открытых runs idle сессия может сообщить `idle`: на бюджете (`budget_reached`) или после interrupt.
- **Archive и delete** могут закончить работу run, который всё ещё открыт. Пока run открыт, сервер может отвергнуть любое из двух с 400 (его `error.details.error_code` может быть `"workflow_run_open"`), какой бы статус ни сообщала сессия, или может принять его и закончить run. Поэтому не шлите ни то, ни другое, пока вам всё ещё нужна работа run. Чтобы архивировать или удалить, сначала попросите агента остановить свои runs, или дождитесь `workflow_run.status_ended` каждого run (паузнутый run может не закончиться сам: § Прерывание при открытых runs); затем отправьте запрос, когда сессия `idle`. Принятый archive заканчивает каждый ещё открытый run с `result.type: "stopped"`; после archive `workflow_run.status_ended` run, и `phase_ended` всё ещё открытой фазы, не приходят на стрим: перечислите события сессии, чтобы их прочитать. После принятого delete никакое событие `workflow_run` не сообщает конец runs сессии.
- **Обновление `agent` сессии** (`sessions.update()`) возвращает 400 с `workflow_run_open`, пока любой run открыт, паузнут или нет; interrupt это не снимает (он не заканчивает ни один run), поэтому попросите агента остановить свои runs, или дождитесь `workflow_run.status_ended` каждого run (паузнутый run может не закончиться сам).
- **Вызовы tools из потоков run** (кастомный инструмент, подтверждение инструмента, или sandbox-инструмент на self-hosted sandbox) появляются на стриме основного потока. Отвечайте только с `tool_use_id` или `custom_tool_use_id`. `session_thread_id` события называет поток run. Пока остальные потоки run в работе, сессия остаётся `running` и не шлёт `session.status_idle`, поэтому не ждите idle `requires_action`: действуйте на само событие tool-use (`agent.tool_use`, `agent.mcp_tool_use` или `agent.custom_tool_use`) по мере его прихода. Когда run заканчивает с потоком или заканчивается, вызов из того потока, который всё ещё ждёт вас, аннулирован: сервер не пишет для него результат и может отвергнуть более поздний результат инструмента с 400. Подтверждение инструмента, которое приходит слишком поздно, возвращает 200, что не значит, что инструмент выполнился. После interrupt вызов может всё ещё ждать вас (§ Прерывание при открытых runs).
- **Бюджет:** запросы модели run считаются к usage и бюджету сессии; события run не несут цифр usage, но каждый поток run сообщает собственный `usage`. На бюджете каждый открытый run паузит и остаётся открытым, и каждый, кто ещё не idle, получает `workflow_run.status_idle` (run, который in-flight запрос модели стартует во время паузы, может получить `workflow_run.status_idle` как первое status-событие, без `status_running` перед ним; run может паузнуть и возобновиться больше одного раза, его события `status_running` и `workflow_run.status_idle` чередуются). Поднимите или снимите бюджет, чтобы возобновить runs, которые паузнул бюджет (не рассчитывайте, что это возобновит run, который паузнул ваш interrupt; для тех отправьте `user.message`, просящий агента возобновить); каждый затем получает `workflow_run.status_running`, даже тот, у которого не было потока в работе, и сессия снова сообщает `running`, если вызов не ждёт вашего клиента. Если сессия сообщает `budget_reached` и ничего паузнутого на бюджете всё ещё не ждёт (ни run, ни поток, ни непрочитанное ending notice; уведомление, которое держит ваш interrupt, не считается), update ничего не стартует: сессия шлёт новый `session.status_idle` без `budget_reached`. `workflow_run.status_idle` не говорит, почему run idle (бюджет, или ваш interrupt): чтобы сказать, паузнул ли его бюджет, проверьте `stop_reason` сессии на `budget_reached`; пока он вместо этого сообщает `requires_action`, ищите `session.thread_status_idle` с `stop_reason` `budget_reached` от одного из потоков сессии, или сравните `usage.list_cost` сессии с её бюджетом. Run, который заканчивается, пока паузнут, получает `status_ended` без `status_running` перед ним, поэтому считайте его конец также концом паузы. Interrupt во время паузы не заканчивает ни один run: runs уже паузнуты, поэтому второй `workflow_run.status_idle` не следует. Пауза может не остановить истечение времени жизни run, поэтому run, который остаётся паузнутым, может закончиться с `timeout_error`.

**Лимиты** (заданные сервером, не конфигурируемые): 64 потока в работе сразу в одном run сегодня (run не создаёт больше, пока один не закончится; API этого числа не обещает); 1,000 потоков за жизнь run (run, который превышает лимит сервера, заканчивается с `result.error.type: "thread_limit_error"`; число потоков run всё ещё может превысить 1,000, поэтому не считайте 1,000 жёстким потолком); время жизни run 24 часа по умолчанию, которое пауза может не остановить от истечения (агент может дать run более короткое время жизни; ваш код не может его задать; run, который его переживает, заканчивается с `result.error.type: "timeout_error"`); 10 runs, открытых сразу, на сессию по умолчанию, считая idle runs (старт на лимите отвергается: вызов инструмента агента получает ошибку, run не создаётся, и `workflow_run.error` с `workflow_run_id: null` и `error.type: "max_workflow_runs_error"` это сообщает; нет лимита на runs за жизнь сессии). Имена run и фаз обрезаются до 64 символов, описания до 256. Сервер также ограничивает workflows другими способами. Workflow, который сервер отвергает при старте, получает `workflow_run.error` и никакого run. После старта превышение одного из этих других лимитов заканчивает run с `result.error.type: "unknown_error"`, и workflow, который нарушает правило для workflows, которое не лимит, заканчивает его с `result.error.type: "program_error"`, каждый после `workflow_run.error`.

---

## Потоки

Поток событий уровня сессии это **основной поток**: он показывает трейс координатора плюс сжатый вид активности subagent (переходы статуса потока и сообщения между потоками, не каждый вызов инструмента subagent). Загляните в конкретного subagent через per-thread эндпоинты:

| Операция | HTTP | SDK (`client.beta.sessions.threads.*`) |
|---|---|---|
| List threads | `GET /v1/sessions/{sid}/threads` | `.list(session_id)` |
| Retrieve one | `GET /v1/sessions/{sid}/threads/{tid}` | `.retrieve(thread_id, session_id=...)` |
| Archive | `POST /v1/sessions/{sid}/threads/{tid}/archive` | `.archive(thread_id, session_id=...)` |
| List thread events | `GET /v1/sessions/{sid}/threads/{tid}/events` | `.events.list(thread_id, session_id=...)` |
| Stream thread events | `GET /v1/sessions/{sid}/threads/{tid}/stream` | `.events.stream(thread_id, session_id=...)` |

Каждый `SessionThread` несёт `id`, `status` (`running` | `idle` | `rescheduling` | `terminated`), `agent` (разрешённый snapshot конфигурации агента: `id`, `name`, `model`, `system`, `tools`, `skills`, `mcp_servers`, `version`; кроме потоков advisor, чей `agent` это двухполевая форма advisor `{"type": "advisor", "model": ...}` (см. § Advisor), и потоков агентов, которых определяет workflow или координатор, чей `agent` имеет форму `inline`: конфигурация агента сессии без `id`, `version` или `multiagent`, и со своими `name`, `description` и `system`), `parent_thread_id` (null для основного потока, который включён в список), `workflow_run_id` (null кроме потоков workflow run: см. § Dynamic workflows), `archived_at`, и необязательные `stats`/`usage`. Цифры per-thread `usage.list_cost` **не** суммируются к итогу сессии: цифра сессии дополнительно включает время работы сессии, и каждая цифра округляется независимо; авторитетна `usage.list_cost` уровня сессии. **Статус сессии агрегирует статусы потоков**: если любой поток `running`, `session.status` это `running`. Максимум **25 дочерних потоков** на сессию, включая idle, пока не архивированы (потоки advisor освобождены: см. § Advisor; так же потоки workflow run: см. § Dynamic workflows). При drain per-thread стрима останавливайтесь на `session.thread_status_idle` (и проверяйте его `stop_reason`, как вы бы делали для idle уровня сессии).

**Бюджет сессии это один общий потолок по всем потокам**: нет per-thread потолков. Потребление каждого потока тарифицируется по его собственной обслуживающей модели, и потоки паузят независимо (`stop_reason: budget_reached`) по мере достижения общего потолка; один поток может паузнуть, пока другой заканчивает свой in-flight запрос. Поток, ждущий `requires_action`, перевешивает потолок на уровне сессии. См. `shared/managed-agents-core.md` § Session budgets.

---

## Multiagent-события (на стриме сессии)

| Событие | Выделяющееся в payload | Значение |
|---|---|---|
| `session.thread_created` | `session_thread_id`, `agent_name` | Создан новый поток. Несёт `workflow_run_id`: id run для потока workflow run, `null` иначе (§ Dynamic workflows). |
| `session.thread_status_running` | `session_thread_id`, `agent_name` | Поток начал активность. |
| `session.thread_status_idle` | `session_thread_id`, `agent_name`, **`stop_reason`** | Поток ждёт входа, или паузнут на общем бюджете сессии (`stop_reason: budget_reached`). Осмотрите `stop_reason` (та же форма, что у `session.status_idle.stop_reason`). |
| `session.thread_status_rescheduled` | `session_thread_id`, `agent_name` | Поток rescheduling после retryable-ошибки. |
| `session.thread_status_terminated` | `session_thread_id`, `agent_name` | Поток terminated, например потому что был архивирован или встретил неустранимую ошибку, или потому что это был поток консультации advisor, чья консультация закончилась (см. § Advisor). |
| `agent.thread_message_sent` | `to_session_thread_id`, `to_agent_name`, `content` | *Этот* поток отправил сообщение другому потоку. На основном стриме: координатор отправил задачу или follow-up агенту. |
| `agent.thread_message_received` | `from_session_thread_id`, `from_agent_name`, `content` | Сообщение пришло на *этот* поток от другого. На основном стриме: агент отправил отчёт или вопрос координатору. |

> **Направление относительно потока, чей стрим несёт событие**, не относительно координатора. Одна и та же делегированная задача это `agent.thread_message_sent` на основном стриме и `agent.thread_message_received` на собственном стриме ребёнка. Читать `_received` как "subagent закончил" неверно, как только вы читаете дочерний стрим.

---

## Предпросмотр текста subagent

Стрим каждого потока принимает тот же параметр `event_deltas[]`, что и стрим уровня сессии, поэтому вы можете смотреть текст subagent по мере генерации моделью:

```
GET /v1/sessions/{sid}/threads/{tid}/stream?event_deltas%5B%5D=agent.message
```

**Предпросмотры scoped к потоку.** Предпросмотры ребёнка доставляются только на стрим того ребёнка и никогда не кросс-постятся на стрим уровня сессии, чьи предпросмотры остаются scoped к основному потоку. Поэтому смотреть subagent live значит открыть стрим его потока: стрим сессии этого не покажет, что бы вы ни передали.

> Предупреждение: **Предпросматривается только обычный текст assistant.** *Ответ subagent своему координатору* едет на `agent.thread_message_sent` и никогда не предпросматривается. Worker, который ничего не делает, кроме отчёта обратно, поэтому не стримит никаких deltas, даже при корректном opt-in на правильном потоке. Чтобы получить live-предпросмотр от subagent, его промпт должен заставить его сначала написать ответ как обычное сообщение assistant в собственном потоке, и только затем отчитаться координатору. Запускайте один accumulator на соединение, и выходите из цикла чтения на `session.thread_status_idle`. Opt-in, accumulate и детали сверки: `shared/managed-agents-events.md` -> Live previews.

---

## Advisor

Член `advisor` блока `multiagent`, `{"type": "enabled", "model": "<model id>"}`, даёт **основному потоку** сессии advisor: модель, которую он может консультировать mid-turn за стратегическим руководством (планирование подхода, выход из тупика, ревью работы перед завершением). У него ровно два поля: `type` и `model`, и он работает с roster или без; он никогда не запись в `subagents.predefined_agents` или `workflows.predefined_agents`. Advisor также доступен как серверный tool на Messages API (`advisor_20260301`: см. `shared/tool-use-concepts.md` -> Advisor); поверхность Managed Agents отличается по конфигурации и доставке: у члена **нет полей `max_uses`, `max_tokens` или `caching`**, и совет приходит через события потока, а не блоки `advisor_tool_result`.

```python
agent = client.beta.agents.create(
    name="Backend engineer",
    model="claude-sonnet-5-6",
    system="You implement backend features end to end.",
    multiagent={
        "type": "multiagent_20261001",
        "advisor": {"type": "enabled", "model": "claude-opus-5-6"},
        # subagents and workflows are on by default; this agent does the work itself
        "subagents": {"type": "disabled"},
        "workflows": {"type": "disabled"},
    },
)
```

(Claude Opus 5.6 это default-выбор advisor. Это redacted advisor: агент читает его совет на стороне сервера, но клиент видит `[{"type": "redacted"}]`; см. *Plaintext vs redacted delivery* ниже. Для совета, читаемого клиентом, plaintext advisor такой как `claude-opus-4-8` валиден только когда собственная модель агента `claude-opus-4-8` или ниже: агенты на Claude Opus 5 и новее, Claude Sonnet 5.5 и новее, Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1 или Claude Mythos 5.1 могут pairing только с redacted advisors, поэтому совет, читаемый клиентом, для них недоступен (таблица pairing: `shared/tool-use-concepts.md`). Агент на Claude Fable 5.2 или Claude Mythos 5.2 принимает только `claude-fable-5-2` или `claude-mythos-5-2` как своего advisor, поэтому задайте `model` advisor одним из них, когда переводите агента на те модели.)

**Правила:**
- **Зарезервированное имя.** Включённый advisor резервирует имя `anthropic.advisor`: listing агента, буквально названного `anthropic.advisor`, тогда это 400.
- **Pairing валидируется при сохранении агента:** модель advisor должна встретить минимальную планку capability, и собственная модель агента не должна быть способнее своего advisor (равные могут pairing). Невалидный pairing -> 400. Валидные пары зеркалят таблицу executor<->advisor серверного advisor tool Messages (`shared/tool-use-concepts.md`).
- **Только основной поток его консультирует.** Advisor это не агент roster: невидим для инструмента `list_agents` координатора, недостижим через `send_to_agent`, и агенты roster не могут его консультировать.

**Как работают консультации.** Каждая консультация выполняется как поток, spawned платформой, с именем `anthropic.advisor`, который сам себя terminate, когда закончен; совет доставляется основному потоку как событие `agent.thread_message_received`. Типичный порядок событий (зарезервированное имя едет на `agent_name` lifecycle-событий и на `from_agent_name` доставки):

1. `session.thread_created`
2. `session.thread_status_running`
3. `agent.thread_message_received`: совет
4. `session.thread_status_idle` (`stop_reason: end_turn`)
5. `session.thread_status_terminated`

Ни `agent.tool_use`, ни `agent.thread_message_sent` для консультации не испускаются, и **доставка совета не гарантирована предшествовать idle/terminated событиям потока advisor**: не считайте их "совет уже доставлен."

**Plaintext vs redacted delivery.** Может ли ваш клиент прочитать совет, это политика модели advisor, зеркалящая варианты результата серверного advisor tool Messages: модели, которые там возвращают plaintext, доставляют читаемый текстовый контент здесь; модели, которые возвращают redacted-результаты, доставляют `[{"type": "redacted"}]` как содержимое сообщения на каждой клиентской поверхности, пока агент всё ещё читает полный совет на стороне сервера. Thinking advisor никогда не всплывает. Клиенты не могут сами слать блоки `redacted`: событие, содержащее один, это 400.

**Сбой и прерывание.** Павшая консультация, или брошенная через `user.interrupt`, несущий `session_thread_id` потока advisor, никогда не проваливает ход агента: агент продолжает после generic-уведомления. `user.interrupt` уровня сессии во время консультации останавливает всю сессию как обычно (каждый поток, включая основной), terminate поток advisor без доставки совета.

**Потоки, биллинг, кэширование.** Потоки advisor **освобождены от лимита 25 дочерних потоков**. Они появляются в списке потоков сессии с `agent`, заданным `{"type": "advisor", "model": ...}` (модель, которую вы сконфигурировали), и `parent_thread_id`, заданным основному потоку. Консультации биллятся по тарифам модели advisor; их токены появляются в usage потока advisor и в итогах сессии. Prompt caching на стороне advisor автоматический: настраивать нечего.

**Снятие advisor:** на агенте, у которого уже тип `multiagent_20261001`, обновите его с `multiagent: {"type": "multiagent_20261001", "advisor": {"type": "disabled"}}`; update, который опускает `advisor`, сохраняет advisor. На агенте, всё ещё на более старом типе `coordinator`, отправьте его блок `multiagent` снова, всё ещё того типа, без записи advisor в его списке `agents`, или `"multiagent": null`, если advisor был его единственной записью; чтобы вместо этого перевести его на более новый тип, см. § Объявите roster на координаторе -> Уход с типа `coordinator`. Не шлите блок `multiagent_20261001` выше такому агенту: смена типа заменяет весь блок, поэтому его список `agents` отбрасывается, и `subagents` и `workflows` берут свои default, которые включены.

---

## Права tools и кастомные tools из потоков subagent

Когда subagent нуждается в вашем клиенте (вызов инструмента, который паузнул на одобрение: `always_ask`, или `auto` без определения, или результат кастомного инструмента), запрос **кросс-постится на основной поток** с `session_thread_id`, идентифицирующим исходный поток, поэтому вам нужно смотреть только стрим сессии. Отвечайте через `user.tool_confirmation` (`tool_use_id`) или `user.custom_tool_result` (`custom_tool_use_id`); сервер маршрутизирует по тому id, поэтому вы не шлёте `session_thread_id` обратно. С async tools отвечайте на каждый вызов на его собственном событии, не из idle (`shared/managed-agents-async-tools.md`).

```python
# in the stream loop, for each tool-use event
# confirmed: the set of IDs you have already confirmed in this session
if event.evaluated_permission == "ask" and event.id not in confirmed:
    confirmation = {
        "type": "user.tool_confirmation",
        "tool_use_id": event.id,
        # you write approve(): ask a person or apply your own rule; deny when unattended
        "result": "allow" if approve(event) else "deny",
    }
    client.beta.sessions.events.send(session.id, events=[confirmation])
    confirmed.add(event.id)
```

Отправляйте `user.custom_tool_result` тем же способом, когда `shared/managed-agents-tools.md` § Custom Tools говорит запустить вызов. Потоки workflow run тоже кросс-постят свои вызовы; отвечайте на них, когда приходит каждое событие, не дожидаясь idle `requires_action` (§ Dynamic workflows -> Пока run открыт).

**`auto` в multiagent-сессиях.** Только то, что вы шлёте на основном потоке, считается вашим намерением под `auto`: текст ваших событий `user.message` и описание в событии `user.define_outcome`. Ничто в потоке subagent таковым не является (ваш клиент не постит сообщения туда, и сообщения координатора subagent не считаются). Сервер всё ещё может читать другой текст в сессии, и он может повлиять на решение, даже в сторону разрешения вызова. Вызов, который сервер отвергает под `auto`, **не** кросс-постится: его событие и ошибочный результат инструмента появляются только на собственном стриме потока subagent, и subagent продолжает работать.

---

## Прерывание и архивирование потоков

- **`user.interrupt` без `session_thread_id` прерывает каждый неархивный поток в сессии, включая основной**: это не остановка только основного (при включённых dynamic workflows § Dynamic workflows -> Прерывание при открытых runs говорит, что он делает с открытыми runs и их потоками; interrupt, называющий основной поток, делает то же). Передайте `session_thread_id`, чтобы целиться в один поток.
- **Против дочернего потока, заблокированного на `requires_action`** (для потока workflow run см. § Dynamic workflows -> Прерывание при открытых runs), interrupt закрывает каждый ожидающий вызов инструмента *ошибочным* результатом инструмента (`"Tool execution was interrupted before completion. Please retry."`) и напрямую ре-испускает `session.thread_status_idle` с `stop_reason: end_turn`: модель не сэмплируется. Против потока idle с `end_turn` или `budget_reached` interrupt это no-op; назвать terminated-поток это 400. Ещё одно исключение: сессия на self-hosted окружении, чей worker провалил claimed work item (например ошибка mount memory-store), сидит `idle`, и `user.interrupt` снова ставит ту работу в очередь, чтобы следующий claim worker повторил (`shared/managed-agents-self-hosted-sandboxes.md` § Memory stores -> Troubleshooting).
- **Archive требует, чтобы поток был idle, и `requires_action` считается idle**: поток, стоящий на ожидающем вызове инструмента, можно архивировать напрямую. Только *running* поток сначала должен быть прерван. Поток workflow run это исключение: его нельзя архивировать, пока его run открыт.

---

## Подводные камни

- **Не кладите roster на `sessions.create()` или в `tools[]`.** `multiagent` это верхнеуровневое поле агента; обновите координатор, затем стартуйте сессию, которая на него ссылается.
- **Не предполагайте общий контекст.** Потоки делят файловую систему, но не историю разговора и не tools. Если координатору нужно, чтобы subagent действовал на чём-то, он должен сказать это в делегированном сообщении (или записать на диск).
- **Глубина > 1 это ошибка валидации.** Внесение в roster агента, у которого самого задан `multiagent` (любого типа, даже с workflows disabled), проваливает create или update: делегирует только координатор сессии.
- **Знайте, что включено по умолчанию.** На типе `multiagent_20261001` `workflows` включены по умолчанию: когда вы создаёте агента или переключаете его на этот тип без `workflows` или с `workflows: null`, и когда update шлёт `workflows: null`. Всё равно напишите это явно. Когда пользователь сказал не использовать workflows или попросил держать стоимость агента низкой, задайте `workflows: {"type": "disabled"}`; последующие updates, которые опускают `workflows`, держат их выключенными. `subagents` тоже включены по умолчанию, с включённым `inline_agents`, поэтому агент может делегировать агентам, которых определяет сам; чтобы держать roster и это остановить, задайте `subagents.inline_agents` в `{"type": "disabled"}` (`subagents: {"type": "disabled"}` также выключает roster), и, когда workflows включены, сделайте то же под `workflows`, перечислив workers в `workflows.predefined_agents` (§ Объявите roster на координаторе).
- **Не включайте dynamic workflows без строки system-промпта, говорящей, когда стартовать run, и не делайте ту строку безусловной.** Настройка даёт агенту способность; строка говорит ему, когда её использовать. Держите runs на задачах, которым они нужны, потому что каждый агент в run использует токены. Оставьте workflows выключенными для простых агентов.

Для привязок по языкам кроме Python получите `https://platform.claude.com/docs/en/managed-agents/multiagent-orchestration.md` (см. `shared/live-sources.md`).
