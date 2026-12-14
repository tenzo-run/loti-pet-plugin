# Loti Pet

Your agent phones you on your iPhone when it needs you to complete an access step, make a decision, or choose what to do next. The call rings like a normal phone call, even on the lock screen. You answer by voice, and your words go straight back to the agent.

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

Loti Pet — агент звонит вам на iPhone, когда без вас дальше не продвинуться: нужен доступ, решение или следующая задача. Звонок приходит как обычный, ответ голосом возвращается агенту. Не диктуйте пароли, ключи и коды: подтвердите только, что настроили доступ обычным способом. Установка в Claude Code — две команды выше, в других ассистентах — адрес `https://loti.tenzo.run/mcp`.

## Privacy

Calls can be transcribed. Never share passwords, secret keys, or verification codes by voice or in a reply. Complete access steps in the usual sign-in flow or secret manager and tell the agent only when you're done.

Privacy policy: https://loti.tenzo.run/privacy

## License

MIT
