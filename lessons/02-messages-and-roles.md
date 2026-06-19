# 02 — Messages, Roles, and the Alternation Invariant

> The data structure of a conversation, and the rules that keep it valid. Get
> these rules wrong and your agent crashes in ways that look random.
>
> **Prereq:** `01-the-agent-loop.md`

---

## Learning objectives

By the end of this lesson you should be able to:

- Describe a conversation as a typed list of messages with four roles, and
  explain why the loop only ever *appends* to it.
- State the role-alternation **invariant** precisely, and explain why
  violating it is the single most common cause of "mysterious" agent failures.
- Recover from a bad model response **without** breaking the invariant — using
  a tool-role error, never a synthetic user message — and add a defensive
  repair pass that runs before every API call.
- Separate **what you store** (a clean persisted transcript) from **what you
  send** (a throwaway copy with ephemeral injections), and explain why that
  split is the enabler for memory and caching.
- Say where the model's reasoning / chain-of-thought lives, and why it is kept
  out of the persisted-but-sent copy when it isn't needed.
- Explain why a handful of tools are intercepted *before* the generic tool
  registry runs.

---

## The principle

In Lesson 1 the loop was a black box that "called the model, ran tools, looped."
This lesson opens the box and looks at the **state** that loop operates on.

That state is almost embarrassingly simple: a conversation is an ordered **list
of messages**. Each message has a `role` and some `content`. The model is
stateless — it remembers nothing between calls — so the *entire* memory of the
agent is this list. Every turn the loop does exactly one structural thing to it:
**append**. User input is appended. The model's reply is appended. Each tool
result is appended. You never reach back and edit history (the one sanctioned
exception, context compression, gets its own lesson).

The catch is that providers do not accept *any* list of messages. They accept
lists that obey an **invariant** — a structural contract. The list must
alternate roles in a specific way, and certain messages must be immediately
followed by certain other messages. A list that violates the contract doesn't
usually error loudly; most providers just return an empty or nonsensical
response, which then trips other recovery paths, and the failure surfaces three
steps away from its cause. That distance is exactly what makes alternation bugs
feel "mysterious." They aren't — they are a broken data structure.

So the mental model for this lesson:

> The conversation is your agent's only memory. It is a list you only append to.
> A small set of rules makes a list *valid*. Defending those rules is not
> optional polish — it is what keeps the agent from silently dying.

---

## The four roles

Every message carries exactly one role. There are four.

| Role | Who produces it | What it means | Key fields |
|------|-----------------|---------------|------------|
| `system` | You (the agent author) | The standing instructions / persona / tools context. Sent once at the top, ideally byte-stable for the whole conversation. | `content` |
| `user` | The human (or upstream caller) | A turn's input. Opens a turn. | `content` |
| `assistant` | The model | The model's reply. May be plain text (a final answer) **or** may carry `tool_calls` (a request to run tools). | `content`, `tool_calls`, plus internal `reasoning` |
| `tool` | Your code | The result of running one tool the assistant asked for. Must reference the call it answers. | `role`, `name`, `tool_call_id`, `content` |

The two non-obvious roles are `assistant`-with-`tool_calls` and `tool`. They
travel as a pair. When the model emits an assistant message containing N tool
calls, the very next thing in the list must be N tool messages — one per
`tool_call_id`. That pairing is the heart of the invariant.

---

## The alternation invariant

State it as three rules:

1. **Pairing.** Every assistant message that has `tool_calls` must be
   immediately followed by exactly one `tool` message per `tool_call_id` it
   contains. A tool result with no matching preceding call is an *orphan*.
2. **No doubled roles.** Never two `user` messages in a row, never two
   `assistant` messages in a row. Roles alternate.
3. **No synthetic user mid-turn.** While the model is mid-turn (it has asked for
   tools and is waiting for results), you do **not** inject a `user` message to
   "tell it something." The slot after `assistant(tool_calls)` belongs to `tool`
   messages. Smuggling a user message in there breaks rule 1 *and* rule 2 at
   once.

Why so strict? Because the providers enforce a strict alternation themselves and
respond to violations by returning empty content — which, in an agent loop,
looks like "the model said nothing," triggers an empty-response retry, and
cascades. Hermes states this contract explicitly in the repair routine that
guards it:

```python
def repair_message_sequence(agent, messages: List[Dict]) -> int:
    """Collapse malformed role-alternation left in the live history.

    Providers (OpenAI, OpenRouter, Anthropic) expect strict alternation:
    after the system message, user/tool alternates with assistant, with
    no two consecutive user messages and no tool-result that doesn't
    follow an assistant-with-tool_calls. Violations cause silent empty
    responses on most providers, which triggers the empty-retry loop.
    """
```

`agent/agent_runtime_helpers.py:347-376`

---

## How Hermes does it

### 1. The tool-result shape

A tool result is not just a string — it is a message that *points back* at the
call it answers, via `tool_call_id`. Hermes builds it in one place so every code
path produces the same valid shape:

```python
def make_tool_result_message(name: str, content: Any, tool_call_id: str) -> dict:
    ...
    wrapped = _maybe_wrap_untrusted(name, content)
    return {
        "role": "tool",
        "name": name,
        "tool_name": name,
        "content": wrapped,
        "tool_call_id": tool_call_id,
    }
```

`agent/tool_dispatch_helpers.py:320-343`

The `tool_call_id` is what satisfies rule 1's pairing. The `name` is required by
the wire format; the extra `tool_name` field is internal (written to the session
DB). Note also that high-risk tool output gets wrapped in untrusted-data
delimiters — a separate concern (prompt-injection defense), but a good reminder
that the tool-result builder is a single chokepoint worth owning.

### 2. A defensive repair pass before every API call

History can get wedged into an invalid tail by things outside the tidy
append-loop: a session resumed from disk, a multi-message replay from a gateway
queue, `conversation_history` handed in by a host. So Hermes does not *trust*
that the list is valid — it **repairs** it immediately before each call:

```python
# Defensive: repair malformed role-alternation before API call.
# Catches cases where the history got wedged into a
# ``tool → user`` or ``user → user`` tail ...
from agent.agent_runtime_helpers import repair_message_sequence_with_cursor
repaired_seq = repair_message_sequence_with_cursor(agent, messages)
```

`agent/conversation_loop.py:693-710`

The repair itself is conservative and *lossless where it can be*:

- **Drop orphan tool messages** whose `tool_call_id` matches no preceding
  assistant `tool_calls` (rule 1).
- **Merge consecutive user messages** with a newline so no user input is lost
  (rule 2).
- **Deliberately does NOT rewind** a valid `assistant(tool_calls) → tool* →
  user` tail — that is the legitimate "previous turn finished, user jumped in"
  shape, and clobbering it would destroy real history.

```python
known_tool_ids: set = set()
filtered: List[Dict] = []
for msg in messages:
    role = msg.get("role")
    if role == "assistant":
        known_tool_ids = set()
        for tc in (msg.get("tool_calls") or []):
            ...
            known_tool_ids.add(tc_id)
        filtered.append(msg)
    elif role == "tool":
        tc_id = msg.get("tool_call_id")
        if tc_id and tc_id in known_tool_ids:
            filtered.append(msg)
        else:
            repairs += 1          # orphan tool result → dropped
    else:
        if role == "user":
            known_tool_ids = set()
        filtered.append(msg)
```

`agent/agent_runtime_helpers.py:382-443`

The principle: **don't assume your history is valid — make it valid, defensively,
right before you depend on it.**

### 3. Recovery that preserves the invariant

What happens when the *model itself* produces something broken — e.g. tool-call
arguments that aren't valid JSON? The tempting fix is to append a `user` message:
"that wasn't valid JSON, try again." That would violate the invariant (a user
message in the tool-result slot). Hermes refuses to do that. After exhausting
plain retries, it answers each broken call with a **tool-role** error:

```python
# Instead of returning partial, inject tool error results so the model can recover.
# Using tool results (not user messages) preserves role alternation.
...
# Append the assistant message with its (broken) tool_calls
recovery_assistant = agent._build_assistant_message(assistant_message, finish_reason)
messages.append(recovery_assistant)

# Respond with tool error results for each tool call
for tc in assistant_message.tool_calls:
    if tc.function.name in invalid_names:
        ...
        tool_result = (
            f"Error: Invalid JSON arguments. {err}. "
            f"For tools with no required parameters, use an empty object: {{}}. "
            f"Please retry with valid JSON."
        )
    else:
        tool_result = "Skipped: other tool call in this response had invalid JSON."
    messages.append({
        "role": "tool",
        "name": tc.function.name,
        "tool_call_id": tc.id,
        "content": tool_result,
    })
```

`agent/conversation_loop.py:3855-3883`

Notice the structure is kept whole: the (broken) assistant message *with its
tool_calls* is appended, then one tool message per `tool_call_id` — even for the
calls that were merely "skipped." The model receives a perfectly valid sequence
that happens to say "your JSON was wrong," and can self-correct on the next turn.
This is recovery **inside** the rules, not around them.

### 4. Store-vs-send: a clean transcript and a throwaway copy

This is the most leverage-bearing idea in the lesson. The list you **persist**
(`messages`) is kept clean and canonical. The list you **send** to the API is a
*per-call copy* into which ephemeral context is injected and from which
unneeded fields are stripped. The persisted list is never mutated by send-time
concerns:

```python
api_messages = []
for idx, msg in enumerate(messages):
    api_msg = msg.copy()

    # Inject ephemeral context into the current turn's user message.
    # Sources: memory manager prefetch + plugin pre_llm_call hooks ...
    # Both are API-call-time only — the original message in `messages`
    # is never mutated, so nothing leaks into session persistence.
    if idx == current_turn_user_idx and msg.get("role") == "user":
        ...
        api_msg["content"] = _base + "\n\n" + "\n\n".join(_injections)
```

`agent/conversation_loop.py:716-732`

Why this split matters so much:

- **Memory** (Lesson 3) can prefetch relevant recall and graft it onto the
  *sent* user message, without polluting the stored transcript with content the
  user never typed.
- **Caching** (Lesson 4) depends on the stored prefix staying byte-stable. If
  ephemeral injections were written back into `messages`, the cached prefix
  would change every turn and you'd re-bill the whole history.

The rule to carry forward: **what you store and what you send are two different
objects.** Build the send copy fresh each call; treat the stored list as
canonical and immutable (append-only).

### 5. Where reasoning lives

Modern models emit a chain-of-thought / reasoning stream alongside the answer.
Hermes stores it on the assistant message in a dedicated field — not mixed into
`content`:

```python
msg = {
    "role": "assistant",
    "content": _san_content,
    "reasoning": reasoning_text,
    "finish_reason": finish_reason,
}
```

`agent/chat_completion_helpers.py:885-890`

Keeping reasoning in its own field means two things. First, the visible
`content` stays clean (you can render the answer without scraping out `<think>`
blocks). Second, the send-copy step can decide *per call* whether to forward the
reasoning to the API at all — and by default it strips the storage field after
copying what the API needs:

```python
# Remove 'reasoning' field - it's for trajectory storage only
# We've copied it to 'reasoning_content' for the API above
if "reasoning" in api_msg:
    api_msg.pop("reasoning")
```

`agent/conversation_loop.py:738-741`

(Inline `<think>...</think>` blocks the model emits in `content` are likewise
extracted into the reasoning field and stripped from the final answer — see the
no-tool-call branch below.) The principle: **reasoning is first-class data, but
it is separate data.** Give it its own field so you can store it, render it, or
drop it independently of the answer.

### 6. The final-answer path

When an assistant message comes back with **no** tool calls, the turn is over.
The loop strips any think blocks, records the text as the final response, and
breaks out:

```python
else:
    # No tool calls - this is the final response
    final_response = assistant_message.content or ""
    ...
```

`agent/conversation_loop.py:4065`

This is the structural counterpart to Lesson 1's "tools-or-text" branch: text
ends the turn; tool calls continue it. Both branches only ever *append* the
assistant message — neither rewrites history.

### 7. Agent-level interception before the registry

Most tools are looked up in a generic registry and dispatched uniformly. But a
few are intercepted *first*, by name, inside the executor — before the generic
`handle_function_call` ever runs:

```python
elif function_name == "todo":
    ...
elif function_name == "session_search":
    ...
elif function_name == "memory":
    ...
elif function_name == "clarify":
    ...
elif function_name == "read_terminal":
    ...
elif function_name == "delegate_task":
    ...
else:
    function_result = _ra().handle_function_call(   # generic registry path
        function_name, function_args, effective_task_id,
        tool_call_id=tool_call.id, ...
    )
```

`agent/tool_executor.py:964-1254`

Why special-case these? Because they need **direct access to agent state** that
a stateless registry handler doesn't have: `todo` writes to the agent's
`_todo_store`, `memory` to `_memory_store` (and notifies the external memory
manager), `session_search` needs the session DB, `clarify` needs the live
callback to the human, `delegate_task` spawns a subagent. The executor comments
this explicitly:

```python
# The agent-runtime tools above (todo, session_search, memory,
# context-engine, memory-manager, clarify, delegate_task) are
# dispatched inline — they never reach handle_function_call ...
```

`agent/tool_executor.py:1288-1293`

The transferable point isn't the specific tool list — it's the architecture:
**most tools are pure functions dispatched generically; the few that mutate the
agent's own state are intercepted up front.** Both paths still produce the same
valid `tool`-role result and append it, so the invariant holds regardless of
which branch ran.

---

## Apply it to your own agent

You don't need Hermes' size to use any of this. Four concrete moves:

1. **Defend alternation with a sanitizer.** Write one function that takes a
   message list and returns a valid one: drop orphan tool results, merge
   doubled user messages, never leave an `assistant(tool_calls)` without its
   matching tool messages. Call it *before every API request*, not just once at
   load. Cheap insurance against the #1 crash class.

2. **Separate stored from sent.** Keep one canonical, append-only list. Build a
   fresh copy for each API call and do all injection/stripping on the copy.
   Never write send-time context back into the canonical list. This is what
   later makes memory and caching possible instead of painful.

3. **Recover with tool-role errors, never synthetic user messages.** When a
   tool call is malformed or a tool throws, append the assistant message with
   its tool_calls and then one `tool` message per `tool_call_id` carrying the
   error text. The model self-corrects, and your sequence stays valid.

4. **Give reasoning its own field.** Store chain-of-thought on the assistant
   message in a dedicated key, separate from `content`. Decide per call whether
   to forward it. Don't smear it into the answer text.

A useful litmus test: *at every point in your loop, could you hand `messages`
straight to the provider and have it accept the list?* If the answer is "only
sometimes," you have an invariant to defend.

---

## Verify it yourself

Open these in order and trace one turn end to end:

- `agent/tool_dispatch_helpers.py:320-343` — the canonical tool-result shape
  (`make_tool_result_message`). Confirm `role`, `name`, `tool_call_id`.
- `agent/agent_runtime_helpers.py:347-443` — `repair_message_sequence`: the
  invariant stated in the docstring, then the orphan-drop / user-merge logic.
- `agent/conversation_loop.py:693-710` — where that repair is invoked before
  each API call.
- `agent/conversation_loop.py:716-741` — store-vs-send: ephemeral injection on
  the API copy only, then reasoning stripped from the copy.
- `agent/chat_completion_helpers.py:885-890` — reasoning stored on the
  assistant message in its own field.
- `agent/conversation_loop.py:3855-3883` — invalid-JSON recovery via tool-role
  error results (note the comment: "Using tool results (not user messages)
  preserves role alternation").
- `agent/tool_executor.py:964-1254` — agent-level interception, then the
  generic registry fallthrough; comment at `:1288-1293` explains why.

---

## Next

Now that you can keep a conversation valid and have separated *stored* from
*sent*, the next question is: where does the stored transcript actually live,
how does it survive across sessions, and how do we recall the right past context
without breaking the cache? → **`03-memory-and-persistence.md`**
