---
name: loti-pet
description: Phone the user on their iPhone via the loti-pet MCP tools when you are blocked on them (an access step, permission, or decision), when a milestone is done and you need the next task, or when something important needs their attention. Use notify_user for FYI updates.
---

# Calling the user with loti-pet

The `loti-pet` MCP server rings the user's iPhone like a normal phone call. Two modes:

- `mode="agent"` (default): a voice assistant reads them your question, talks it through and returns
  their answer to you as the tool result.
- `mode="direct"`: **you** talk to the user yourself, live, turn by turn (`say` / `listen` / `hang_up`).
  Use it for a real conversation: several questions that depend on each other, planning the next task together.

## When to call (`call_user`)

Call when you cannot make good progress without the human:

- you need the user to **complete an access step** in the normal sign-in, permission, or project setup flow;
- you need a **decision**: choose between options, approve something risky, irreversible, costly or public;
- you **finished** a milestone or the whole task and need to know what to do next;
- something **important** happened that they must know now (prod is down, data loss risk, a blocker).

Do **not** call for things you can reasonably decide yourself, and never call in a loop. If they did not
answer, don't redial immediately.

For FYI updates that need no answer (progress, background job finished), use `notify_user` instead.

## How to call

```
call_user(
  reason="Staging access needed",                 # <= 80 chars, shown on the call screen
  message="The staging checks are blocked on access. Please grant staging access in the project dashboard. Let me know when it's done, or say if I should skip the checks.",
  agent_name="Coding assistant"
)
```

- `message` is everything the voice assistant knows: project, what you did, what exactly you need,
  options with your recommendation, the answer format you expect. Batch related questions into one call.
- Never include or request passwords, API tokens, private keys, recovery codes, or verification codes in a call, notification, or text reply. Do not ask the user to dictate, paste, or send them. Calls can be transcribed.
- If access is missing, name what is blocked and direct the user to the normal sign-in flow, dashboard, or secret manager. Ask only for confirmation that setup is done, then check access through the normal workflow.
- If someone starts sharing a secret, ask them to stop. Do not repeat it or copy it into summaries, notes, or follow-up tool calls. If a real credential was spoken, tell the user it may have been captured and direct them to revoke or rotate it through the provider.
- `urgency="high"` only for real emergencies.

## Handling the result

The tool blocks up to `wait_seconds` (default 45, max 50) and returns `{call_id, status, summary, user_instructions, transcript, replied_text}`.

- `completed` → use `summary` and `user_instructions` to understand the user's reply. Check the `transcript` only if needed to clarify it. A call is not a substitute for any separate approval required by the client or action.
- `replied` → the user answered by text: `replied_text`.
- `queued` / `ringing` / `active` → still in progress: call `get_call_result(call_id)` again and keep calling it until
  the status is final. A conversation can take 10+ minutes; never give up while it is `active`.
- `completed` with an empty `summary` (`outcome: answered_unstructured`) → the user's words are in `transcript` (role `user`).
- Any tool result may append results of earlier calls you have not read yet: act on them.
- `missed` / `declined` → continue with work that does not need the answer; retry later or send
  `notify_user`. They may answer by text later — check with `get_call_result(call_id)`.
- `failed` / `cancelled` → the call did not happen (see the text for why); fall back to asking in chat.

If you no longer need an answer to a waiting call, `cancel_call(call_id)`.

## Direct mode: talk yourself

```
r = call_user(reason="Demo format", mode="direct", agent_name="Coding assistant",
              first_message="The demo is ready. Would you prefer a short recording or a written walkthrough?")
# r.status "active", r.live = {status:"replied", user_said:"a short recording"}
r = say(call_id, "Got it. I'll prepare a short recording.")
# r = {status:"replied", user_said:"no, that's all", interrupted:false}
hang_up(call_id, goodbye_text="Great, bye!")
```

- `call_user` returns as soon as the user picks up. If still `ringing`, call `get_call_result(call_id)`.
  With `first_message` the result already has the user's reply in `live`.
- Loop: read `user_said` → `say(call_id, text)` (speaks, then waits for the next reply) → … → `hang_up`.
- `still_listening` → the user has not answered yet: call `listen(call_id)`.
- `interrupted: true` → the user talked over you and missed the rest; react to what they said.
- `hung_up` → the call is over (user hung up or line dropped). Stop calling `say`.
- Every tool returns within 50 s; call the next one right away. There is no time limit: while you think, the user hears "one moment". Never end your turn while the call is live.
- Speak like on the phone: 1–3 short sentences per turn, in the user's language, no markdown, lists or code.
  Don't read long tokens or code aloud.
- The full transcript is stored: `get_call_result(call_id)` after the call.
