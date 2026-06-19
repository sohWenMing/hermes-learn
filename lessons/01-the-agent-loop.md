# 01 — The Agent Loop

> The bounded "tools-or-text" loop is the heartbeat of every agent: a `while`
> loop around a model call that either ends with a final answer or runs tools
> and goes again.
>
> **Prereq:** read `00-overview.md` first.

---

## Learning objectives

By the end of this lesson you should be able to:

- Describe an agent as a `while` loop around a single model call, and name the
  two ways one iteration can end (final text vs. tool requests).
- Explain why the loop must be bounded by **several independent** termination
  conditions, not one.
- Walk through the five phases of a single iteration.
- Explain why budget exhaustion should produce a *graceful, tool-less summary*
  rather than a silent stop or a crash.
- Read code *as it runs* — spotting scaffolding that is wired in but never
  actually triggered.

---

## The principle

Strip away every feature and an agent is this:

```text
loop:
    response = model(messages, tools)      # one model call
    if response wants to use tools:
        results = run(response.tool_calls)  # do the work
        messages += response, results       # record what happened
        continue                            # let the model see the results
    else:
        return response.text                # final answer — loop ends
```

That is the whole idea. The model is stateless; the **loop** is the agent. Each
trip around, the model looks at the full conversation so far and makes one
decision: *answer now*, or *ask for a tool and look again*.

The dangerous part is the word `loop`. A model can request tools forever — a
buggy plan, a tool that always "almost" succeeds, two tools that ping-pong. So
the single most important property of a real agent loop is that it is
**bounded**, and bounded by *more than one* independent condition:

1. **A hard iteration cap** — an absolute ceiling on model calls per turn. The
   backstop that always holds.
2. **A consumable budget** — a counter you spend per iteration (and can refund),
   so different call types can cost differently.
3. **A cooperative interrupt** — a flag the loop checks every pass so a user (or
   a new message) can stop it mid-flight.
4. **The natural text exit** — the model returns prose with no tool calls.

Each guards a different failure: the cap stops infinite loops, the budget meters
cost, the interrupt restores user control, the text exit is the happy path. Lose
any one and you get a class of runaway you cannot stop. **Never write
`while True`.**

---

## How Hermes does it

The whole loop lives in `agent/conversation_loop.py`. The public entry point
`AIAgent.run_conversation` in `run_agent.py:5227` is a thin forwarder into it.

### The loop header carries every termination condition

`agent/conversation_loop.py:563-588`:

```python
while (api_call_count < agent.max_iterations and agent.iteration_budget.remaining > 0) or agent._budget_grace_call:
    # Reset per-turn checkpoint dedup so each iteration can take one snapshot
    agent._checkpoint_mgr.new_turn()

    # Check for interrupt request (e.g., user sent new message)
    if agent._interrupt_requested:
        interrupted = True
        _turn_exit_reason = "interrupted_by_user"
        if not agent.quiet_mode:
            agent._safe_print("\n⚡ Breaking out of tool loop due to interrupt...")
        break

    api_call_count += 1
    ...
    elif not agent.iteration_budget.consume():
        _turn_exit_reason = "budget_exhausted"
        ...
        break
```

Read the `while` condition slowly — three of the four bounds are right there:

- `api_call_count < agent.max_iterations` — the **hard cap**. `max_iterations`
  defaults to `90` on the agent (`run_agent.py:354`).
- `agent.iteration_budget.remaining > 0` — the **consumable budget**.
- The **interrupt** is checked first thing *inside* the loop, so a stop request
  is honored before any expensive work.

The fourth bound, the **text exit**, lives further down at the tool-vs-text
branch (below): when the model returns no tool calls, the function simply
returns.

### The budget is a tiny, thread-safe counter

A fresh budget is created at the top of every turn so one turn can never starve
the next — `agent/turn_context.py:166`:

```python
agent.iteration_budget = IterationBudget(agent.max_iterations)
```

The budget itself is deliberately small (`agent/iteration_budget.py:37-43`):

```python
def consume(self) -> bool:
    """Try to consume one iteration.  Returns True if allowed."""
    with self._lock:
        if self._used >= self.max_total:
            return False
        self._used += 1
        return True
```

It also exposes `refund()` — `execute_code` ("programmatic tool calling") turns
give their iteration back so a single batch of code doesn't drain the budget.
That is *why* the budget exists as a separate counter from the raw call cap:
they can diverge.

### One iteration = five phases

```mermaid
flowchart TD
    A["1. Build API payload<br/>(messages + tools)"] --> B["2. Call model<br/>(with retries)"]
    B --> C["3. Normalize response<br/>(provider-agnostic shape)"]
    C --> D{"4. Branch:<br/>tool_calls?"}
    D -- "yes" --> E["5. Run tools, append<br/>results → loop again"]
    D -- "no (text)" --> F["Return final answer<br/>loop ends"]
    E --> A
```

1. **Build the API payload** — `agent/conversation_loop.py:675-855`. The stored
   `messages` are copied into `api_messages` and shaped for the wire (ephemeral
   context injected, reasoning fields handled). The stored list is *not*
   mutated — important for caching and persistence, covered in lessons 02–04.
2. **Call the model** — `agent/conversation_loop.py:969-1130`, wrapped in a
   nested retry loop that starts at `agent/conversation_loop.py:920`
   (`while retry_count < max_retries:`). So there are *two* loops: the outer
   agent loop (iterations) and an inner resilience loop (retries within one
   iteration). Don't confuse them — lesson 05 is all about the inner one.
3. **Normalize the response** — `agent/conversation_loop.py:3518-3525`. Every
   provider's raw response is converted to one common `assistant_message` shape
   with `.content`, `.tool_calls`, and `.finish_reason`, so the branch below
   doesn't care which provider answered.
4. **Branch: tools or text** — `agent/conversation_loop.py:3711-3712`:

   ```python
   # Check for tool calls
   if assistant_message.tool_calls:
   ```

   If there are tool calls, run them and append their results; otherwise the
   content *is* the final answer and the function returns.
5. **Append the result** — tool outputs are appended back into `messages` as
   `tool`-role entries, and the loop returns to phase 1 so the model sees them.

### Turn setup happens once, before the loop

Before the first iteration, `build_turn_context` (`agent/turn_context.py:64-378`)
does the once-per-turn work: it copies `conversation_history` into a fresh
`messages` list (`agent/turn_context.py:180`), appends the new user message
(`agent/turn_context.py:222-224`), and restores the **cached** system prompt
rather than rebuilding it (`agent/turn_context.py:234-238`) — a caching rule you
will meet again in lesson 04.

### Graceful exit when the budget runs out

When the loop ends because the cap or budget was hit (not because the model
finished), Hermes does *not* return nothing. The post-loop finalizer makes one
last **tool-less** call asking the model to summarize what it accomplished —
`agent/turn_finalizer.py:53-70`:

```python
if final_response is None and (
    api_call_count >= agent.max_iterations
    or agent.iteration_budget.remaining <= 0
):
    # Budget exhausted — ask the model for a summary via one extra
    # API call with tools stripped.
    ...
    final_response = agent._handle_max_iterations(messages, api_call_count)
```

The prompt for that final call is fixed text in
`agent/chat_completion_helpers.py:1305-1314`:

```python
summary_request = (
    "You've reached the maximum number of tool-calling iterations allowed. "
    "Please provide a final response summarizing what you've found and accomplished so far, "
    "without calling any more tools."
)
```

Stripping tools guarantees this call *cannot* re-enter the loop — it can only
produce text. The user gets a real answer ("here's how far I got") instead of a
crash or a hang.

### A lesson in reading code as it *runs*

Look back at the loop header: `... or agent._budget_grace_call`. This is a
"give the model one more chance after the budget is spent" hook. But trace it:
`_budget_grace_call` is initialized `False` in `agent/agent_init.py:524` and is
**never set to `True`** anywhere in the current code. So the `elif
agent._budget_grace_call:` branch never fires, and the grace-call path inside the
loop is effectively dead.

The *live* graceful-exit path is the post-loop `_handle_max_iterations` shown
above. The in-loop grace flag is scaffolding for a feature that isn't wired up.

The takeaway is a habit, not a fact about this one flag: **read code as it
executes, not just as it reads.** A symbol that appears in a condition is not
proof that the branch ever runs. Follow the writes, not just the reads.

---

## Apply it to your own agent

- **Give it a budget and an interrupt before anything else.** These aren't
  polish you add later — they are the difference between an agent and a runaway
  process. Wire the cap, the budget counter, and the interrupt flag on day one.
- **Never `while True`.** Make the bound the *condition* of the loop, the way
  Hermes puts the cap and budget directly in the `while` header. The exits
  should be impossible to forget because they're structural.
- **Use independent conditions for independent failures.** The cap stops
  infinite loops; the budget meters cost; the interrupt returns control; the
  text exit is success. One mega-condition that tries to do all four will leak.
- **Separate the five phases.** Build payload → call → normalize → branch →
  append. Keeping them distinct lets you slot in retries (around *call*),
  provider support (in *normalize*), and tool dispatch (in *branch*) without the
  loop turning into mud.
- **Fail gracefully, with tools off.** When you hit the ceiling, make one final
  tool-less call for a summary. Tool-less means it *cannot* loop again, and the
  user gets a partial answer instead of silence.

---

## Verify it yourself

- Open `agent/conversation_loop.py` and read from the `while` header at
  `:563-588` downward. Find the build-payload block (`:675-855`), the inner
  retry loop (`:920`), the model call (`:969-1130`), the normalize step
  (`:3518-3525`), and the tool-vs-text branch (`:3711-3712`).
- Open `agent/turn_context.py:64-378` to see the once-per-turn setup, and
  `agent/iteration_budget.py` (it's ~60 lines — read the whole thing) to see how
  small the budget really is.
- Confirm the dead grace-call branch yourself: search the repo for
  `_budget_grace_call` and check whether it is ever assigned `True`.

---

## Next

→ `02-messages-and-roles.md` — what actually goes *into* `messages`: the four
roles, the alternation invariant the loop must never break, and the difference
between what you store and what you send.
