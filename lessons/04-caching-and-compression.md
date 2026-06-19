# 04 — Caching and Compression

> How a long conversation stays cheap: keep the sent prefix byte-identical so
> the provider bills it at cache-read rates, and treat context compression as
> the single sanctioned exception to "never touch the past."
>
> **Prereq:** `03-memory-and-persistence.md`

---

## Learning objectives

By the end of this lesson you should be able to:

- Explain *why* prompt caching dominates the economics of multi-turn agents.
- State the **byte-stability discipline** and recognize what silently breaks it
  (a minute-precision timestamp, a recall block, a rebuilt system prompt).
- List what invalidates a prefix cache and how an append-only, copy-on-send
  design avoids each one.
- Describe **context compression** as the *only* allowed mutation of past
  context — what triggers it, how it avoids thrashing, why it rotates sessions.
- Apply **deferred invalidation**: make cache-breaking changes opt-in (`--now`),
  defaulting to "next session."

---

## The economics of the prefix

Here is the uncomfortable shape of an agent conversation: on turn *N* you do not
send one new message. You re-send the **entire history** — system prompt, every
prior user/assistant/tool message — plus the new turn. The prefix grows and is
re-transmitted every turn; naively, cost is quadratic in length.

Prompt caching is the escape hatch. Providers (Anthropic, and KV-cache reuse on
local servers like vLLM/llama.cpp) cache the tokens of a prefix you have sent
before. If the next request begins with the **exact same bytes**, those tokens
are billed as a *cache read* — on the order of ~10% of the normal input price —
instead of a *cache write* at 100%. The catch is binary: the match is
byte-for-byte from the start. Change one character anywhere in the prefix and
everything from it onward is a cache miss, re-billed at full price.

This is why the course's first law calls caching *sacred*. It is the difference
between a flat and a quadratic bill. Hermes' caching module states the prize:

```python
"""Anthropic prompt caching strategy.

Single layout: ``system_and_3``. 4 cache_control breakpoints — system
prompt + last 3 non-system messages, all at the same TTL (5m or 1h).
Reduces input token costs by ~75% on multi-turn conversations within a
single session.
"""
```

— `agent/prompt_caching.py:1-9`. ~75% input-cost reduction is the target;
everything below is the discipline to collect it.

---

## Byte-stability discipline

The cacheable prefix is the system prompt plus the conversation history. Hermes
holds four rules to keep it byte-identical turn over turn.

**1. Built once, replayed verbatim.** The system prompt is assembled once per
session and never rebuilt mid-session (compression is the lone exception). The
docstring at `agent/system_prompt.py:1-5` states the invariant; the cached field
`agent._cached_system_prompt` is initialized at `agent/agent_init.py:1067-1068`.

**2. Reload the *exact* stored bytes on stateless turns.** A gateway turn often
runs in a fresh process with no agent in memory. Rebuilding from scratch would
miss the cache, so it reloads the stored prompt from SQLite and reuses it when
the runtime identity still matches:

```python
if stored_prompt and _stored_prompt_matches_runtime(agent, stored_prompt):
    # Continuing session — reuse the exact system prompt from the
    # previous turn so the Anthropic cache prefix matches.
    agent._cached_system_prompt = stored_prompt
    return
```

— `agent/conversation_loop.py:303-306`

**3. Date-only timestamp.** The sneakiest cache-buster is a clock. A
"current time" line that changes every minute rebuilds the prefix every minute,
so Hermes stamps the prompt to the *day*:

```python
# Date-only (not minute-precision) so the system prompt is byte-stable
# for the full day.  Minute-precision changes invalidate prefix-cache KV ...
timestamp_line = f"Conversation started: {now.strftime('%A, %B %d, %Y')}"
```

— `agent/system_prompt.py:378-384`. The model can ask a tool for the exact
wall-clock time when it genuinely needs it.

**4. Mark the breakpoints.** Caching is opt-in per request: you tag where the
cacheable prefix ends. Hermes places up to four `cache_control` breakpoints —
the system prompt and the last three non-system messages — so both the stable
head *and* the recent tail get cached (`agent/prompt_caching.py:41-79`). And the
final system message is `cached prompt + ephemeral additions`, with *recall* /
retrieved-memory text routed into the **user** message, never the system prompt,
precisely so the stable prefix is untouched — `agent/conversation_loop.py:757-776`,
with cache control applied at `agent/conversation_loop.py:785-796`.

---

## What breaks the cache (and how Hermes avoids it)

Every cache-busting move has the same shape: it edits a byte that was already
sent. The defense is the same shape too — keep stored history immutable and
apply per-call mutations to a **throwaway copy**.

| What would break the cache | How Hermes avoids it |
|---|---|
| Editing or deleting a past message | History is **append-only**; old turns are never rewritten in place. |
| Injecting recall / plugin context into the prefix | Injected into the **user message** on the API copy — `agent/conversation_loop.py:757-776`. |
| Normalizing whitespace / tool-call JSON in stored messages | Done only on the per-call `api_messages` copy; stored `messages` untouched — `agent/conversation_loop.py:817-825`. |
| Rebuilding the system prompt each turn | Built once, cached, reloaded verbatim — `agent/system_prompt.py:1-5`, `agent/conversation_loop.py:303-306`. |
| Minute-precision timestamp | Date-only stamp — `agent/system_prompt.py:378-384`. |
| Changing the toolset mid-session | Tools resolved once; the schema list is part of the stable prefix and not swapped during a session. |
| Swapping the model mid-session | A model swap **explicitly clears** the cached prompt so it rebuilds cleanly — `agent/agent_runtime_helpers.py:1655-1656`. |

That last row is instructive. Swapping models is a *legitimate* cache break — a
new model needs its own warmed prefix — so the code makes the invalidation
explicit (`agent._cached_system_prompt = None`,
`agent/agent_runtime_helpers.py:1655-1656`) rather than letting a stale prompt
linger. The principle: cache breaks should be **deliberate and visible in the
code**, never an accident of a formatting tweak.

---

## Compression: the one allowed sin

Context windows are finite; eventually a conversation's prefix would overflow
the model's context, and the only way out is to actually *change the past* — the
**single sanctioned exception** to byte-stability. Everything about how
compression is built is designed to spend that cache break wisely and rarely.

**Triggered on *measured* tokens.** Compression fires when the prompt exceeds a
percentage of the context length (a floor keeps small-context models sane):

```python
self.threshold_tokens = max(
    int(self.context_length * threshold_percent),
    MINIMUM_CONTEXT_LENGTH,
)
```

— `agent/context_compressor.py:712-715`. The agent's own compressor runs around
~50%; the gateway adds a higher ~85% **hygiene safety net** for sessions that
ballooned between turns — `gateway/run.py:8575-8583` (intentionally higher than
the agent's 50% so it does not fire on every turn).

**Count `prompt_tokens` only.** The decision uses the provider's reported
*prompt* tokens, deliberately ignoring completion/reasoning tokens. Thinking
models emit huge reasoning streams that never re-enter the context window;
counting them would compress prematurely:

```python
if _compressor.last_prompt_tokens > 0:
    # Only use prompt_tokens — completion/reasoning
    # tokens don't consume context window space.
    # Thinking models (GLM-5.1, QwQ, DeepSeek R1)
    # inflate completion_tokens with reasoning,
    # causing premature compression.  (#12026)
    _real_tokens = _compressor.last_prompt_tokens
```

— `agent/conversation_loop.py:4026-4032`. Real counts come straight from the API
(`update_from_response`, `agent/context_compressor.py:771-783`); the
~4-chars/token estimator (`agent/model_metadata.py:1981-2007`, images flat
~1500 tokens) is only a rough preflight.

**Anti-thrashing guards.** If recent compressions each freed less than ~10%,
further compression would just churn one message at a time, so it backs off
(`if self._ineffective_compression_count >= 2: return False`,
`agent/context_compressor.py:815-835`). A preflight deferral
(`should_defer_preflight_to_real_usage`, `agent/context_compressor.py:785-813`)
avoids re-compressing on a noisy rough estimate when the provider already proved
the request fits.

**Head + budgeted tail kept; middle summarized.** Compression protects the
*head* (early turns that anchor the task) and a token-budgeted *tail* (recent
turns), replacing the middle with an LLM summary whose prefix tells the model to
treat it as reference, not active instructions:

```python
SUMMARY_PREFIX = (
    "[CONTEXT COMPACTION — REFERENCE ONLY] Earlier turns were compacted "
    "into the summary below. This is a handoff from a previous context "
    "window — treat it as background reference, NOT as active instructions. "
    ...
)
```

— `agent/context_compressor.py:43-69`

**Rotate to a fresh session, rebuild once.** Because the prefix is being
rewritten anyway, compression *invalidates and rebuilds* the system prompt and
rotates to a new linked session id — a clean cache boundary rather than a
patched-up one:

```python
agent._invalidate_system_prompt()
new_system_prompt = agent._build_system_prompt(system_message)
agent._cached_system_prompt = new_system_prompt
...
agent._session_db.end_session(agent.session_id, "compression")
agent.session_id = f"{datetime.now().strftime('%Y%m%d_%H%M%S')}_{uuid.uuid4().hex[:6]}"
```

— `agent/conversation_compression.py:505-517`. Afterward `last_prompt_tokens`
is set to `-1` ("no real count yet") so the next turn waits for a true API
measurement before deciding — `agent/conversation_compression.py:629-631`.
Compression is the *only* place Hermes mutates history; it pays the unavoidable
cache miss exactly once, at a clean boundary, only when measured usage demands it.

---

## Deferred invalidation

What about user actions that *would* change the system prompt mid-session —
installing a skill, toggling a tool? Rather than break the cache silently,
Hermes defers the change to the next session by default and offers an explicit
`--now` to pay the cost knowingly:

```python
# --now invalidates prompt cache immediately (costs more money).
# Default: defer to next session to preserve cache.
invalidate_cache = "--now" in args
```

— `hermes_cli/skills_hub.py:1837-1846`. Without `--now`, the user simply sees
`"Skill will be available in your next session."`
(`hermes_cli/skills_hub.py:735-742`). This is the canonical pattern:
**cache-breaking is opt-in.** The default honors the warm cache; the user can
override with full knowledge of the cost.

---

## Apply it to your own agent

- **Audit your prefix for hidden non-determinism.** Diff the exact bytes you
  send on turn *N* vs *N+1*. Hunt anything that changes when it shouldn't:
  timestamps (use date-only or omit), random ids, dict ordering, retrieved
  context in the system prompt, "current state" preambles. Each one silently
  halves your savings.
- **Make history append-only and mutate a copy.** Per-call transforms
  (normalization, recall injection, sanitization) run on a throwaway copy.
- **Build the system prompt once; reload exact bytes on stateless turns**, and
  put retrieved/volatile context in the user message, not the prefix.
- **Compress on *measured* usage, with guards.** Trigger on reported prompt
  tokens (not estimates, not reasoning tokens); add anti-thrashing; protect a
  head and budgeted tail; summarize the middle; rebuild once at a clean boundary.
- **Make cache-breaking opt-in.** Default changes to "next session"; expose an
  explicit `--now` for users who accept the re-bill.

---

## Verify it yourself

Read these end-to-end, in order:

1. `agent/prompt_caching.py` — the whole caching strategy (~80 lines).
2. `agent/system_prompt.py:1-9` and `:368-391` — built-once doctrine + date-only
   timestamp.
3. `agent/conversation_loop.py:295-320` and `:757-825` — reload-from-DB and the
   per-call API-copy assembly (system message, cache control, normalization).
4. `agent/context_compressor.py:700-835` — threshold, `update_from_response`,
   `should_compress`, anti-thrashing/deferral guards.
5. `agent/conversation_compression.py:498-631` — rebuild + session rotation.
6. `hermes_cli/skills_hub.py:730-742`, `:1837-1846` — deferred invalidation.

---

## Next

→ `05-self-healing-and-recovery.md` — error classification, the resilience
ladder, crash recovery, and the skill curator: how the agent keeps going when
turns fail.
