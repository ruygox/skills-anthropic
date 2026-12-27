# Managed Agents - Rust

> **Биндинги, которых нет здесь:** методы находятся под `client.beta()` и сами добавляют свой beta-заголовок. Типы лежат в модуле своего ресурса, например `anthropic::types::beta::vaults` для `client.beta().vaults()`. Ищите их в `api.md` crate и исходниках, а не угадывайте. Установка и `client`: см. `rust/claude-api/README.md`. Из клиентов облачных платформ эти методы есть только у `platforms::aws` и `platforms::google_cloud`.

> **Агенты постоянные: создайте один раз, ссылайтесь по ID.** **Рекомендуется:** определяйте агентов и окружения как файлы под контролем версий, синхронизируемые через `ant apply` (`shared/anthropic-cli.md`). Если нужно создавать их в коде, делайте это в setup и сохраняйте ID.

## Создать Environment и Agent

У этого агента оба web-инструмента выключены. Включайте их только когда задаче нужен веб (`shared/managed-agents-tools.md` § Agent Toolset). При политике разрешений `auto` вызов может приостановиться для вашего одобрения, на что отвечает цикл в разделе Stream Events.

```rust
use anthropic::types::beta::agents::{
    AgentCreateParams, BetaManagedAgentsAgentToolset20260401Params,
    BetaManagedAgentsAgentToolsetDefaultConfigParams, BetaManagedAgentsPermissionPolicy,
    BetaManagedAgentsWebFetchToolConfigParams, BetaManagedAgentsWebSearchToolConfigParams,
};
use anthropic::types::beta::environments::{
    BetaCloudConfigParams, BetaLimitedNetworkParams, EnvironmentCreateParams,
};

let network = BetaLimitedNetworkParams::new(); // list the hosts the agent needs in .allowed_hosts([...])
let params = EnvironmentCreateParams::new("my-dev-env")
    .config(BetaCloudConfigParams::new().networking(network));
let environment_id = client.beta().environments().create(params).await?.id;

let toolset = BetaManagedAgentsAgentToolset20260401Params::new()
    .default_config(
        BetaManagedAgentsAgentToolsetDefaultConfigParams::new()
            .permission_policy(BetaManagedAgentsPermissionPolicy::auto()),
    )
    .add_config(BetaManagedAgentsWebFetchToolConfigParams::new().enabled(false))
    .add_config(BetaManagedAgentsWebSearchToolConfigParams::new().enabled(false));
let params = AgentCreateParams::builder()
    .name("Coding Assistant")
    .model("claude-opus-5-6")
    .build()
    .system("You are a helpful coding assistant.")
    .add_tool(toolset);
let agent_id = client.beta().agents().create(params).await?.id;
```

---

## Запустить Session

```rust
use anthropic::types::beta::sessions::{
    BetaManagedAgentsBudget, BetaManagedAgentsSessionAsyncToolsParams, SessionCreateParams,
};
use anthropic::types::beta::{BetaCurrency, BetaMonetaryAmount};

// In cents, so $25.00. A budget can't be added after the session is created.
let cap = BetaMonetaryAmount::builder().amount("2500").currency(BetaCurrency::Usd).build();
let params = SessionCreateParams::builder()
    .agent(&agent_id)
    .environment_id(&environment_id)
    .build()
    .async_tools(BetaManagedAgentsSessionAsyncToolsParams::enabled())
    .budget(BetaManagedAgentsBudget::limit(cap));
let session = client.beta().sessions().create(params).await?;
// Replace "default" with your workspace ID if the API key is not in the Default workspace.
println!("Trace: https://platform.claude.com/workspaces/default/agents/sessions/{}", session.id);
```

---

## Stream Events (SSE)

Вы пишете `approve` и `run_custom_tool`, которые принимают имя инструмента и его вход как `serde_json::Value` (`cargo add serde_json`). `approve` спрашивает человека или применяет ваше правило. Когда никто не смотрит за запуском, отклоняйте; никогда не разрешайте каждый приостановленный вызов.

```rust
use anthropic::types::beta::sessions::events::{
    BetaManagedAgentsAgentEvaluatedPermission as Permission,
    BetaManagedAgentsAgentMessageContentBlock as Block, BetaManagedAgentsEventParams as UserEvent,
    BetaManagedAgentsStreamSessionEvents as Event,
    BetaManagedAgentsUserToolConfirmationResult as Decision, EventSendParams,
};

let events = client.beta().sessions().events();
let send = |event: UserEvent| {
    events.send(EventSendParams::builder().session_id(&session.id).events([event]).build())
};
let confirm = |id: &str, allowed: bool| {
    let decision = if allowed { Decision::Allow } else { Decision::Deny };
    send(UserEvent::user_tool_confirmation(id, decision))
};
let run = |id: &str, name: &str, input: &serde_json::Value| {
    let output: String = run_custom_tool(name, input);
    send(UserEvent::user_custom_tool_result(id, output))
};
// Custom tool calls that you allowed. Each runs once the server echoes your confirmation.
let mut approved = std::collections::HashMap::new();
// Custom tool calls that have a result. The server's result can arrive before the call itself.
let mut closed = std::collections::HashSet::new();

// Open the stream first: it delivers only later events.
let mut stream = events.stream(&session.id).await?;
send(UserEvent::user_message("Write a script that prints the first 20 primes")).await?;

while let Some(event) = stream.try_next().await? {
    match event {
        Event::AgentMessage(message) => {
            for block in message.content {
                if let Block::Text(block) = block {
                    println!("{}", block.text);
                }
            }
        }
        Event::AgentToolUse(call) if call.evaluated_permission == Some(Permission::Ask) => {
            confirm(&call.id, approve(&call.name, &call.input)).await?;
        }
        Event::AgentMcpToolUse(call) if call.evaluated_permission == Some(Permission::Ask) => {
            let name = format!("{}/{}", call.mcp_server_name, call.name);
            confirm(&call.id, approve(&name, &call.input)).await?;
        }
        Event::AgentCustomToolUse(call) if closed.contains(&call.id) => {}
        Event::AgentCustomToolUse(call) => match &call.evaluated_permission {
            Some(Permission::Allow) => {
                run(&call.id, &call.name, &call.input).await?;
            }
            Some(Permission::Ask) => {
                let allowed = approve(&call.name, &call.input);
                confirm(&call.id, allowed).await?;
                if allowed {
                    approved.insert(call.id.clone(), call);
                }
            }
            Some(Permission::Deny) => {} // the server answers it
            other => {
                let problem = format!("Not running {}: its permission is {other:?}", call.id);
                return Err(anthropic::Error::other(problem)); // the session stays open
            }
        },
        Event::UserToolConfirmation(echo) => {
            if let (Some(call), Decision::Allow) = (approved.remove(&echo.tool_use_id), echo.result) {
                run(&call.id, &call.name, &call.input).await?;
            }
        }
        Event::UserCustomToolResult(result) => {
            approved.remove(&result.custom_tool_use_id); // already has a result, so don't run it
            closed.insert(result.custom_tool_use_id);
        }
        // Keep reading: if the session gives up, an idle or terminated event follows.
        Event::SessionError(event) => eprintln!("Session error: {:?}", event.error),
        Event::SessionStatusIdle(idle) => {
            if let Some(details) = &idle.stop_details {
                eprintln!("Stopped early: {}", details.kind()); // such as a refusal
            }
            if idle.stop_reason.kind() != "requires_action" {
                println!("Stopped: {}", idle.stop_reason.kind());
                break;
            }
        }
        Event::SessionStatusTerminated(_) => break,
        _ => {}
    }
}
```

Этот цикл отвечает на один вызов за раз. Перенесите медленные инструменты и одобрения в `tokio::spawn` (`spawn_blocking` для блокирующего кода), чтобы цикл продолжал читать, и следуйте правилам клиента в `shared/managed-agents-async-tools.md`.

Поток может закончиться, или `try_next()` может упасть до конца хода. Откройте его снова, прочитайте историю через `events.list(&session.id).auto_pager()` и пропустите ID событий, которые вы уже обработали (`shared/managed-agents-client-patterns.md` -> Lossless stream reconnect).

---

## Webhooks

`client.beta().webhooks().verify(&body, &headers)?` проверяет подпись и метку времени доставки и возвращает разобранное событие. Передавайте сырое тело запроса. `Client::from_env()` читает секрет из `ANTHROPIC_WEBHOOK_SIGNING_KEY`. Типы событий и повторные доставки: см. `shared/managed-agents-webhooks.md`.
