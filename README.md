# Loti Pet

Your agent phones you on your iPhone when it needs you: an access key, a decision, an approval before something risky, or the next task once the work is done. The call rings like a normal phone call, even on the lock screen. You answer by voice, and your words go straight back to the agent.

## Install in Claude Code

```
/plugin marketplace add tenzo-run/loti-pet-plugin
/plugin install loti-pet@loti-pet
```

The plugin adds the `loti-pet` MCP server (`https://loti.tenzo.run/mcp`) and a skill that tells the agent when a call is worth it and when a quiet notification is enough.

On first use a sign-in page opens: confirm in the Loti Pet app on your iPhone and you are connected.

## Other assistants

Any client that supports remote MCP servers with OAuth can connect to the same address:

```
https://loti.tenzo.run/mcp
```

Claude (web and desktop): Settings → Connectors → Add custom connector. ChatGPT: Settings → Connectors.

## Tools

- `call_user` rings your iPhone. A voice assistant asks the question, or the agent talks to you live.
- `get_call_result`, `say`, `listen`, `hang_up` drive a call in progress.
- `notify_user` sends a notification that needs no answer.
- `cancel_call` cancels a call that is no longer needed.

## Русский

Loti Pet — агент звонит вам на iPhone, когда без вас дальше не продвинуться: нужен доступ, решение или следующая задача. Звонок приходит как обычный, ответ голосом возвращается агенту. Установка в Claude Code — две команды выше, в других ассистентах — адрес `https://loti.tenzo.run/mcp`.

## Privacy

Privacy policy: https://loti.tenzo.run/privacy

## License

MIT
