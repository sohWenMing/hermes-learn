# 05 — Self-Healing and Recovery

> Resilience is not "retry the call." It is: **classify** the failure, then climb
> a recovery **ladder** cheapest-first, and scope every recovery to a single turn
> so one hiccup never pins the session forever.
>
> **Prereq:** read `04-caching-and-compression.md` first.

---

## Learning objectives

By the end of this lesson you should be able to:

- Explain why a single retry strategy is wrong for almost every failure, and map
  a failure to a taxonomy that *prescribes* the recovery.
- Recite the resilience ladder — retry → rotate credential → rebuild transport →
  fall back → compress → give up gracefully — and why the rungs are
  cheapest-first.
- Explain why recovery must be **reversible and turn-scoped**.
- Describe how a circuit breaker can *amplify* an outage, and the rule that
  stops it (trip only on a confirmed-empty bucket).
- Explain crash recovery at the edges and how the agent heals its own skills.

---

## The principle: classify, then escalate cheapest-first

A model call fails for a dozen unrelated reasons: your key is out of credits,
the account is rate-limited, the upstream fleet is overloaded, a TCP connection
went stale, the body is malformed, or your context grew past the window. These
are *not the same problem*, and the naive reflex — "wrap it in a retry loop" — is
wrong for almost all of them:

- Retrying a **billing** failure burns latency on a key that will never recover.
- Retrying an **auth** failure hammers a dead token.
- Retrying a **context-overflow** failure re-sends the same too-large payload.
- Retrying an **overloaded** provider with no jitter joins a thundering herd.

Real resilience has two parts. First, **classify**: turn the raw exception into a
structured *reason*. Second, **escalate cheapest-first**: each reason maps onto a
rung of a ladder, and you climb only as far as you must. The cheap fixes (retry
the same call, rotate a key) come before the expensive ones (switch providers,
compress, give up). You never skip to the nuclear option, and you never apply a
cheap fix to a problem that needs an expensive one.

---

## Rung 0: classify the failure

Hermes centralizes classification in one module so the retry loop never
string-matches exceptions inline — `agent/error_classifier.py:1-10`:

```python
"""API error classification for smart failover and recovery.

Provides a structured taxonomy of API errors and a priority-ordered
classification pipeline that determines the correct recovery action
(retry, rotate credential, fallback to another provider, compress
context, or abort).
...
"""
```

The taxonomy is an enum where **each member's comment is its prescribed
recovery** — `agent/error_classifier.py:24-40`:

```python
class FailoverReason(enum.Enum):
    """Why an API call failed — determines recovery strategy."""

    auth = "auth"                        # Transient auth (401/403) — refresh/rotate
    auth_permanent = "auth_permanent"    # Auth failed after refresh — abort
    billing = "billing"                  # 402 or confirmed credit exhaustion — rotate immediately
    rate_limit = "rate_limit"            # 429 or quota-based throttling — backoff then rotate
    overloaded = "overloaded"            # 503/529 — provider overloaded, backoff
    server_error = "server_error"        # 500/502 — internal server error, retry
    timeout = "timeout"                  # Connection/read timeout — rebuild client + retry
```

Read the comments as a routing table:

| Reason | Means | Prescribed recovery |
|--------|-------|---------------------|
| `auth` | transient 401/403 | refresh, then rotate |
| `auth_permanent` | still failing after refresh | abort — retrying is pointless |
| `billing` | 402 / credits exhausted | rotate credential **immediately** |
| `rate_limit` | 429 / quota throttling | backoff, then rotate / fall back |
| `overloaded` | 503/529 capacity | backoff and retry |
| `server_error` | 500/502 | retry |
| `timeout` | connection/read timeout | rebuild transport, then retry |
| `context_overflow` | payload exceeds window | **compress**, not failover |

The same failing call takes different paths by reason alone: a `billing` 402
rotates instantly; a `server_error` 500 just retries; a `context_overflow`
doesn't touch the provider — it shrinks the conversation (lesson 04).

---

## The ladder

```text
Rung 1  retry the same call        (jittered exponential backoff)
Rung 2  rotate credential          (key pool: ok / exhausted / dead + cooldowns)
Rung 3  rebuild the transport once (stale TCP connection)
Rung 4  fall back to another model (turn-scoped — restored next turn)
Rung 5  compress                   (only when reason is context_overflow)
Rung 6  give up gracefully         (buffer diagnostics; one tool-less summary)
```

### Rung 1 — retry with *jittered* backoff

Fixed exponential backoff has its own failure mode: many sessions hitting one
rate-limited provider back off by the same amount and retry in lockstep — a
thundering herd. Jitter fixes it — `agent/retry_utils.py:19-40`:

```python
def jittered_backoff(attempt, *, base_delay=5.0, max_delay=120.0, jitter_ratio=0.5):
    """Compute a jittered exponential backoff delay.
    ...
    The jitter decorrelates concurrent retries so multiple sessions
    hitting the same provider don't all retry at the same instant.
    """
```

The loop uses it directly (`agent/conversation_loop.py:1356-1358`), and the wait
stays **interrupt-aware**: instead of one blocking `sleep`, it sleeps in
0.2-second slices and checks the interrupt flag each slice
(`agent/conversation_loop.py:1361-1375`), so a new user message during a 2-minute
backoff is honored in a fraction of a second. Resilience must never cost
responsiveness.

### Rung 2 — rotate the credential

If retrying the *same* key won't help, swap in a different one. The credential
pool has an explicit three-state lifecycle — `agent/credential_pool.py:55-63`:

```python
STATUS_OK = "ok"
STATUS_EXHAUSTED = "exhausted"
# Terminal failure — the credential will never recover on its own.  Used for
# upstream-permanent OAuth states like ``token_invalidated`` / ``token_revoked``
# ...  ``DEAD`` entries are excluded from rotation unconditionally ...
STATUS_DEAD = "dead"
```

`ok` keys rotate in; `exhausted` keys sit in a **cooldown** and become eligible
when the timer expires; `dead` keys are permanently excluded. Cooldowns are
reason-specific — `agent/credential_pool.py:111-113`:

```python
EXHAUSTED_TTL_401_SECONDS = 5 * 60           # 5 minutes
EXHAUSTED_TTL_429_SECONDS = 60 * 60          # 1 hour
EXHAUSTED_TTL_DEFAULT_SECONDS = 60 * 60      # 1 hour
```

Rotation is `mark_exhausted_and_rotate` (`agent/credential_pool.py:1382-1426`),
driven by `recover_with_credential_pool` (`agent/agent_runtime_helpers.py:584-794`),
which carries two hard-won rules: **two-strike 429 logic**
(`agent/agent_runtime_helpers.py:671-716`) retries the same key on the first
rate-limit and only rotates on the second consecutive failure; and a
**cross-provider guard** (`agent/agent_runtime_helpers.py:618-647`) refuses to
mutate the pool when a fallback provider is active, since the pool belongs to the
primary.

### Rung 3 — rebuild the transport once

If retries are exhausted and the error looks like a *transport* problem, rebuild
the HTTP client once before giving up on the primary —
`agent/conversation_loop.py:3315-3325`:

```python
if retry_count >= max_retries:
    # Before falling back, try rebuilding the primary
    # client once for transient transport errors (stale
    # connection pool, TCP reset).  Only attempted once
    # per API call block.
    if not _retry.primary_recovery_attempted and agent._try_recover_primary_transport(
        api_error, retry_count=retry_count, max_retries=max_retries,
    ):
        _retry.primary_recovery_attempted = True
        retry_count = 0
        continue
```

The implementation (`agent/agent_runtime_helpers.py:798-826`) **skips aggregator
providers** (OpenRouter, Nous): they manage their own pools and server-side
retries, so a rebuilt client on our end won't help.

### Rung 4 — fall back to another provider (turn-scoped)

The fallback **chain** is built once at init (`agent/agent_init.py:931-944`).
Activation swaps the client, model, and provider in-place so the loop continues —
`try_activate_fallback` (`agent/chat_completion_helpers.py:1045-1051`). For
rate-limit/billing the loop fails over **eagerly** rather than burning the retry
budget, because the primary won't recover in time —
`agent/conversation_loop.py:2760-2789`:

```python
is_rate_limited = classified.reason in {FailoverReason.rate_limit, FailoverReason.billing}
if is_rate_limited and agent._fallback_index < len(agent._fallback_chain):
    # Don't eagerly fallback if credential pool rotation may still recover. ...
    pool_may_recover = _ra()._pool_may_recover_from_rate_limit(...)
    if not pool_may_recover:
        ...
        if agent._try_activate_fallback(reason=classified.reason):
            retry_count = 0
            continue
```

Even the eager path checks `pool_may_recover` first — rung 2 (rotate a key) is
cheaper than rung 4 (switch providers), so it's tried before giving up on the
primary.

### Rungs 5 & 6

Rung 5, **compress**, applies only to `context_overflow`: shrink the
conversation and retry instead of failing over (lesson 04). Rung 6, **give up
gracefully**, is below.

---

## Recovery must be reversible and turn-scoped

Fallback is *sticky*: a single transient 429 at 9am flips the session onto the
backup, and without intervention every turn runs on the backup for the rest of
the day — a silent, expensive degradation. Hermes makes fallback turn-scoped by
restoring the primary at the top of every turn — `agent/turn_context.py:112-113`:

```python
# Restore the primary runtime if the previous turn activated fallback.
agent._restore_primary_runtime()
```

The restore is guarded, not blind — `agent/agent_runtime_helpers.py:976-999`:

```python
def restore_primary_runtime(agent) -> bool:
    """Restore the primary runtime at the start of a new turn.
    ... Without restoration, one transient failure pins the session
    to the fallback provider for every subsequent turn. ...
    """
    if not agent._fallback_activated:
        agent._fallback_index = 0
        return False

    if getattr(agent, "_rate_limited_until", 0) > time.monotonic():
        return False  # primary still in rate-limit cooldown, stay on fallback
```

If the primary is still inside a known cooldown, restoration is skipped and the
session *stays* on fallback this turn — restoring it just to fail again is worse.
The gateway caches agents across messages, so this runs there too. The principle:
**a recovery you can't undo isn't a recovery, it's a new default.**

---

## Don't amplify the outage

A breaker that trips on the wrong signal makes outages worse — it blocks healthy
traffic over an ambiguous error. Nous Portal multiplexes many models behind one
key, so a 429 is ambiguous: it can mean *your account's bucket is exhausted* (a
real, minutes-long limit) **or** *one upstream model is briefly out of capacity*
(transient). Tripping a cross-session breaker on the second case blocks **all**
Nous models for every session — turning a blip on one model into a self-inflicted
outage on all of them.

The rule: trip only on a **confirmed-empty bucket**, proven by headers —
`agent/nous_rate_guard.py:192-244`:

```python
def is_genuine_nous_rate_limit(*, headers=None, last_known_state=None) -> bool:
    """Decide whether a 429 from Nous Portal is a real account rate limit. ..."""
    # Signal 1: current 429 response headers.
    state = _parse_buckets_from_headers(headers)
    if _has_exhausted_bucket(state):
        return True
    # Signal 2: last-known-good state from a recent successful response.
    if last_known_state is not None and _has_exhausted_bucket_in_object(last_known_state):
        return True
    return False
```

If neither signal proves the bucket empty (`remaining == 0` with reset ≥ 60s),
the 429 is treated as transient: fail the single request, let the loop or a model
switch proceed, and **do not** write the breaker file. Combined with jitter
(which decorrelates retries so you don't *create* a herd), the system avoids
amplifying the very outages it reacts to.

---

## Graceful degradation

Giving up *well* means the user gets a real answer, not silence or a stack trace.
On budget/iteration exhaustion the finalizer makes one last **tool-less** call
asking the model to summarize — `agent/turn_finalizer.py:53-70`:

```python
if final_response is None and (
    api_call_count >= agent.max_iterations
    or agent.iteration_budget.remaining <= 0
):
    # Budget exhausted — ask the model for a summary via one extra
    # API call with tools stripped.
    final_response = agent._handle_max_iterations(messages, api_call_count)
```

The prompt is fixed text (`agent/chat_completion_helpers.py:1305-1314`). Stripping
tools guarantees the call *cannot* loop again — it can only produce prose.
Diagnostics gathered during recovery are buffered and surfaced only on terminal
failure, so a transient hiccup that recovered never spams the user.

---

## Crash recovery at the edges

Everything above recovers within a *running* process — but the process itself can
die (gateway restart, crash, deploy). The principle: **checkpoint at the edges,
atomically, and re-adopt on restart.**

Background terminal processes are checkpointed atomically —
`tools/process_registry.py:1415-1444`:

```python
def _write_checkpoint(self):
    """Write running process metadata to checkpoint file atomically."""
    ...
    # Atomic write to avoid corruption on crash
    from utils import atomic_json_write
    atomic_json_write(CHECKPOINT_PATH, entries)
```

The write is atomic (write-temp-then-rename) precisely because the thing it
guards against is a crash *mid-write*. On startup the gateway re-adopts them
(`gateway/run.py:5161-5168`) and re-attaches completion watchers, draining the
recovered batch with an ownership-transfer trick so a concurrently-appended
watcher isn't dropped (`gateway/run.py:5461-5474`).

Before any *file-mutating* tool runs (`write_file`, `patch`, destructive
`terminal`), the executor takes a git-shadow checkpoint —
`agent/tool_executor.py:392-414`:

```python
# ── Checkpoint preflight (only for tools that will execute) ──
if block_result is None:
    if function_name in {"write_file", "patch"} and agent._checkpoint_mgr.enabled:
        try:
            file_path = function_args.get("path", "")
            if file_path:
                work_dir = agent._checkpoint_mgr.get_working_dir_for_path(file_path)
                agent._checkpoint_mgr.ensure_checkpoint(work_dir, f"before {function_name}")
        except Exception:
            pass
```

Two choices matter. **Checkpointing is non-fatal**: `ensure_checkpoint` *never
raises* — every error is swallowed and logged (`tools/checkpoint_manager.py:627-659`).
Safety machinery that can itself break the task is worse than none. And **even the
undo is reversible**: `restore` snapshots before reverting, so you can undo the
undo (`tools/checkpoint_manager.py:765-798`).

---

## Healing its own capabilities: the Curator

The agent can write skills for itself, and those accumulate cruft. The **Curator**
is a background loop that prunes stale agent-created skills. Its invariants are
the whole lesson — `agent/curator.py:15-19`:

```python
Strict invariants:
  - Only touches agent-created skills (see tools/skill_usage.is_agent_created)
  - Never auto-deletes — only archives. Archive is recoverable.
  - Pinned skills bypass all auto-transitions
  - Uses the auxiliary client; never touches the main session's prompt cache
```

Three principles that generalize:

1. **Reversible, never destructive.** The worst it can do is *archive*, which is
   a directory move, not a delete — `tools/skill_usage.py:672-710` renames the
   skill dir into `.archive/`. Bundled and hub-installed skills are off-limits.
2. **Deterministic transitions.** Skills move `active → stale → archived` purely
   by inactivity timestamps, and a skill used again is *reactivated* —
   `agent/curator.py:276-329`. **Pinned skills are skipped entirely.**
3. **Cache-safe by construction.** It runs on the **auxiliary client**, never the
   main session, so background work can't mutate the live prompt prefix. (Law #1
   from lesson 00: caching is sacred — even self-maintenance respects it.)

---

## Interrupts & reversibility

A user must always be able to stop the agent, and the stop must reach everything
the agent spawned. `interrupt` sets a flag and fans the signal out —
`run_agent.py:2333-2397`:

```python
def interrupt(self, message: str = None) -> None:
    ...
    self._interrupt_requested = True
    if self._execution_thread_id is not None:
        _set_interrupt(True, self._execution_thread_id)  # signal in-flight tools
    ...
    # Propagate interrupt to any running child agents (subagent delegation)
    for child in children_copy:
        child.interrupt(message)
```

It propagates along three axes:

- **To tool workers** — per-thread signaling (`tools/interrupt.py`) so a terminal
  command hung on I/O notices instead of running to its own timeout.
- **To child subagents** — each child's `interrupt()` is called; the delegation
  batch polls with `wait()` and a short timeout instead of blocking on
  `as_completed()`, so a stuck child can't pin the parent
  (`tools/delegate_tool.py:2359-2405`).
- **To the loop itself** — checked at the top of every iteration
  (`agent/conversation_loop.py:567-573`).

The throughline of the whole lesson: **the worst destructive action is always
reversible.** Skills are archived, not deleted. Rollbacks snapshot before
reverting. Fallback is restored next turn. Interrupts stop work without losing
it. Build that property in from the start and recovery is always a step you can
take, never a cliff you fall off.

---

## Apply it to your own agent

- [ ] **Classify, don't pattern-match inline.** One function turns an exception
      into a structured reason; the loop dispatches on it. Add the taxonomy
      before retries.
- [ ] **Build the ladder, cheapest-first.** retry → rotate → rebuild → fall back
      → compress → graceful give-up. Climb only as far as you must.
- [ ] **Jitter every backoff**, and make it **interrupt-aware** (sleep in slices,
      check the stop flag).
- [ ] **Give credentials a lifecycle:** ok / exhausted (reason-specific
      cooldowns) / dead. Don't treat a revoked token like a tired one.
- [ ] **Scope fallback to the turn:** restore the primary at the top of every
      turn, guarded by a cooldown check so you don't flap.
- [ ] **Trip breakers only on proof** (rate-limit headers confirming an empty
      bucket), never on an ambiguous upstream 429.
- [ ] **Degrade gracefully:** one tool-less summary call on exhaustion; buffer
      diagnostics, surface only on terminal failure.
- [ ] **Checkpoint at the edges, atomically**, and re-adopt on restart. Make
      checkpointing non-fatal — it must never break the task.
- [ ] **Keep every destructive action reversible:** archive not delete, snapshot
      before rollback, propagate interrupts to children and workers.

---

## Verify it yourself

- `agent/error_classifier.py` — read the `FailoverReason` enum; every comment is
  a prescribed recovery.
- `agent/retry_utils.py` (~50 lines) — trace `jittered_backoff` into the
  interrupt-aware sleep at `agent/conversation_loop.py:1361-1375`.
- `agent/agent_runtime_helpers.py` — `recover_with_credential_pool` (`:584-794`),
  `try_recover_primary_transport` (`:798-826`), `restore_primary_runtime`
  (`:976-999`). The two-strike 429 logic and cross-provider guard are the subtle
  parts.
- `agent/nous_rate_guard.py:192-244` — what "confirmed-empty bucket" means in
  code.
- `tools/checkpoint_manager.py` — `ensure_checkpoint` (`:627-659`) and `restore`
  (`:765-798`): checkpointing never raises, and the undo is reversible.
- `agent/curator.py:15-19` and `:276-329` with `tools/skill_usage.py:672-710` —
  "archive, never delete" enforced in three places.
- Interrupt propagation: `run_agent.py:2333-2397`,
  `tools/delegate_tool.py:2359-2405`, `agent/conversation_loop.py:567-573`.

---

## Next

→ `06-model-performance.md` — the narrow waist: why every tool is a permanent
token tax, how delegation and context hygiene keep the model sharp, and the
reasoning and schema knobs that make the underlying model perform at its peak.
