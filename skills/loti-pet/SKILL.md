---
name: loti-pet
description: Phone the user on their iPhone via the loti-pet MCP tools when you are blocked on them (access, login, API token, permission, decision), when a milestone is done and you need the next task, or when something important needs their attention. Use notify_user for FYI updates.
---

# Calling the user with loti-pet

The `loti-pet` MCP server rings the user's iPhone like a normal phone call. Two modes:

- `mode="agent"` (default): a voice assistant reads them your question, talks it through and returns
  their answer to you as the tool result.
- `mode="direct"`: **you** talk to the user yourself, live, turn by turn (`say` / `listen` / `hang_up`).
  Use it for a real conversation: several questions that depend on each other, planning the next task together.

## When to call (`call_user`)

Call when you cannot make good progress without the human:

- you need **access**: a login, an API key/token, an SSH key, an invite, a permission, a payment;
- you need a **decision**: choose between options, approve something risky, irreversible, costly or public;
- you **finished** a milestone or the whole task and need to know what to do next;
- something **important** happened that they must know now (prod is down, data loss risk, a blocker).

Do **not** call for things you can reasonably decide yourself, and never call in a loop. If they did not
answer, don't redial immediately.

For FYI updates that need no answer (progress, background job finished), use `notify_user` instead.

## How to call

```
call_user(
  reason="Need Stripe live API key",              # <= 80 chars, shown on the call screen
  message="Project kainar: checkout is done and tested in test mode. To go live I need the Stripe live secret key (sk_live_…). Options: 1) you dictate it now, 2) you put it in 1Password item 'Stripe kainar' and I read it from there (recommended). Also: should I deploy to production right after?",
  agent_name="Claude Code · kainar"                # agent + project
)
```

- `message` is everything the voice assistant knows: project, what you did, what exactly you need,
  options with your recommendation, the answer format you expect. Batch related questions into one call.
- Prefer asking the user to put secrets somewhere you can read them over dictating long tokens by voice.
- `urgency="high"` only for real emergencies.

## Handling the result

The tool blocks up to `wait_seconds` (default 45, max 50) and returns `{call_id, status, summary, user_instructions, transcript, replied_text}`.

- `completed` → act on `summary` and **follow `user_instructions`** (they often contain new tasks). Check the
  `transcript` if the summary is empty or ambiguous.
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
r = call_user(reason="Deploy question", mode="direct", agent_name="Claude Code · kainar",
              first_message="Hi, it's Claude from kainar. The build is ready. Deploy to production now?")
# r.status "active", r.live = {status:"replied", user_said:"yes, but after six"}
r = say(call_id, "Got it, I'll deploy at six and message you when it's done. Anything else?")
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
