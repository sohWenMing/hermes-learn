# Lesson 03 — Memory and Persistence

> How an agent remembers: three distinct memory layers, and the cache-safe
> trick that lets it recall long-term facts every turn *without* re-billing the
> whole conversation.
>
> **Prereq:** `02-messages-and-roles.md` (you need the store-vs-send distinction
> and the cached-system-prompt-vs-volatile-tail picture).

---

## Learning objectives

By the end you should be able to:

- Name the **three** memory layers and say where each lives and how long it survives.
- Explain why session state belongs in a **real database from day one**, with
  lineage and soft-deletes — not a JSON file.
- Reproduce this lesson's key trick: long-term **recall** is appended to the
  *user* message on the API copy, never the system prompt; stable facts live in
  the system prompt but only as a **frozen snapshot** taken at session start.
- Justify defining memory as an **ABC/contract** (recall-before-turn,
  persist-after-turn, off the hot path) before writing any backend.
- Describe how **context files** (`AGENTS.md` / `CLAUDE.md`) load once into the
  system prompt.

---

## The principle: "memory" is three layers, not one

The word "memory" smuggles three different things into one bucket. Conflating
them is the root cause of most agent-memory bugs. Separate them by *where they
live* and *how long they survive*:

| Layer | What it is | Where it lives | Lifetime |
|-------|-----------|----------------|----------|
| **Working** | The live `messages` list passed to the model this turn | Process RAM | Dies with the process |
| **Short-term / session** | The full transcript of one conversation | SQLite (on disk) | Until deleted; resumable across restarts |
| **Long-term** | Facts & skills that span *all* conversations | `MEMORY.md`/`USER.md`, pluggable backends, skills | Effectively permanent |

Working memory is what Lesson 01 looped over and Lesson 02 kept role-aligned.
This lesson covers the two *durable* layers below it — and, crucially, how the
long-term layer gets *back into* working memory each turn without breaking the
prompt cache (Law #1 from `00-overview.md`).

The mental model: **working memory is volatile RAM, the session store is the
disk, and long-term memory is the filing cabinet you pull a few relevant folders
from before each turn.**

---

## Short-term: a database, not a JSON file

The naïve version of session persistence is "dump the messages list to
`session.json` on exit." It works until the first time you want to: resume after
a crash mid-turn, search across sessions, split one conversation into two during
compression, or *undo* a destructive edit. A flat file gives you none of those
cheaply.

Hermes uses SQLite from the start. The design rationale is stated at the top of
the store:

```python
# hermes_state.py:1-15
"""
SQLite State Store for Hermes Agent.
...
Key design decisions:
- WAL mode for concurrent readers + one writer (gateway multi-platform)
- FTS5 virtual table for fast text search across all session messages
- Compression-triggered session splitting via parent_session_id chains
...
"""
```

Two schema details carry almost all the principle. First, **sessions form a
lineage** — each row can point at a parent (`hermes_state.py:514-549`):

```sql
CREATE TABLE IF NOT EXISTS sessions (
    id TEXT PRIMARY KEY,
    source TEXT NOT NULL,
    ...
    system_prompt TEXT,
    parent_session_id TEXT,
    ...
    FOREIGN KEY (parent_session_id) REFERENCES sessions(id)
);
```

`parent_session_id` is what lets context compression (Lesson 04) split a long
conversation into a fresh child session while keeping the chain walkable. Note
also `system_prompt` is stored *per session* — the snapshot idea shows up again
below.

Second, **messages are soft-deleted, never hard-deleted**
(`hermes_state.py:551-570`):

```sql
CREATE TABLE IF NOT EXISTS messages (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    session_id TEXT NOT NULL REFERENCES sessions(id),
    role TEXT NOT NULL,
    content TEXT,
    ...
    active INTEGER NOT NULL DEFAULT 1
);
```

`active INTEGER NOT NULL DEFAULT 1` is the whole undo story. A "deleted" or
rewound message just flips `active = 0`; the row stays. Compression, rewind, and
edits become reversible because the bytes were never thrown away. New messages
land via `append_message` (`hermes_state.py:2365`).

Search comes for free: an FTS5 virtual table is kept in sync by insert/delete/
update triggers (`hermes_state.py:601-624`), and `search_messages`
(`hermes_state.py:3255`) reads that index — full-text recall across every
session you've ever had, because the data was in a real database from day one.

**Resume** is then "read the rows back and reattach." The CLI pulls the
transcript, re-opens the row, **invalidates the cached system prompt**, and tells
memory providers the session rotated (`hermes_cli/cli_commands_mixin.py:727-765`):

```python
restored = self._session_db.get_messages_as_conversation(target_id)
restored = [m for m in (restored or []) if m.get("role") != "session_meta"]
self.conversation_history = restored
...
self._session_db.reopen_session(target_id)
...
if hasattr(self.agent, "_invalidate_system_prompt"):
    self.agent._invalidate_system_prompt()
```

The system prompt is invalidated *here*, on resume, on purpose — a new session
boundary is the *only* sanctioned time to rebuild it (see the next section for
why mid-session you must never do this).

---

## Long-term recall without breaking the cache

This is the key lesson. You have facts the agent should know on every turn
(what the user prefers, things learned last week). The tempting place to put
them is the system prompt — it's "background knowledge," right? **Do not.** The
system prompt is the cached prefix (Law #1). Anything that changes there
re-bills the entire history. And recall *is* dynamic: it depends on what the
user just asked.

The resolution is a **split by stability**:

- **Volatile recall** (query-dependent, changes every turn) → appended to the
  current **user message**, on the API copy only.
- **Stable facts** (`MEMORY.md` / `USER.md`) → *are* allowed in the system
  prompt, but only as a **frozen snapshot** captured at session start.

### Volatile recall rides on the user message

Before the API call, recalled context is wrapped in a fenced block carrying an
explicit system note (`agent/memory_manager.py:296-310`):

```python
def build_memory_context_block(raw_context: str) -> str:
    """Wrap prefetched memory in a fenced block with system note."""
    ...
    return (
        "<memory-context>\n"
        "[System note: The following is recalled memory context, "
        "NOT new user input. Treat as authoritative reference data — "
        "this is the agent's persistent memory and should inform all responses.]\n\n"
        f"{clean}\n"
        "</memory-context>"
    )
```

The fence and the "NOT new user input" note matter: the text is physically part
of the user turn, so the model must be told it is reference data, not something
the human typed.

Where it gets attached is the cache-critical part. The conversation loop builds
a **copy** of each message for the API, and only the *current* user turn gets the
recall appended (`agent/conversation_loop.py:716-732`):

```python
# Inject ephemeral context into the current turn's user message.
# ... Both are API-call-time only — the original message in `messages` is
# never mutated, so nothing leaks into session persistence.
if idx == current_turn_user_idx and msg.get("role") == "user":
    _injections = []
    if _ext_prefetch_cache:
        _fenced = build_memory_context_block(_ext_prefetch_cache)
        if _fenced:
            _injections.append(_fenced)
    ...
    if _injections:
        _base = api_msg.get("content", "")
        if isinstance(_base, str):
            api_msg["content"] = _base + "\n\n" + "\n\n".join(_injections)
```

Two invariants fall out of this, both spelled out a few lines down
(`agent/conversation_loop.py:757-771`): the original message in `messages` is
never mutated (so nothing recall-related is persisted to the DB), and the system
prompt is **built once per session and replayed verbatim** so the cached prefix
stays byte-stable. Recall lives at the *tail* (new tokens, cheap), never in the
*prefix* (cached tokens, expensive to invalidate).

### Stable facts ride on a frozen system-prompt snapshot

The built-in curated memory (`MEMORY.md` / `USER.md`) *is* stable enough to live
in the system prompt — but only as a snapshot frozen at session start
(`tools/memory_tool.py:11-14`):

```python
# Both are injected into the system prompt as a frozen snapshot at session start.
# Mid-session writes update files on disk immediately (durable) but do NOT change
# the system prompt -- this preserves the prefix cache for the entire session.
# The snapshot refreshes on the next session start.
```

So when the agent calls the `memory` tool mid-conversation, the file on disk
changes *now* (durable), but the live prompt the model sees does **not** change
until the next session. You get durability without cache invalidation. The
snapshot refreshes naturally at the next session boundary — exactly where resume
already invalidates the prompt.

---

## Pluggable memory: contract before implementation

Notice the lesson described *behavior* — recall before a turn, persist after a
turn — before naming any storage engine. That ordering is the design rule:
**define the contract first, then write backends against it.** Hermes encodes
the contract as an ABC (`agent/memory_provider.py:42-151`): `name`,
`is_available`, `initialize`, `system_prompt_block`, `prefetch`,
`queue_prefetch`, `sync_turn`, `get_tool_schemas`, `handle_tool_call`,
`shutdown`.

The single most important method pair is the **static-vs-recall split**
(`agent/memory_provider.py:84-105`):

```python
def system_prompt_block(self) -> str:
    """... This is for STATIC provider info (instructions, status). Prefetched
    recall context is injected separately via prefetch()."""
    return ""

def prefetch(self, query: str, *, session_id: str = "") -> str:
    """Recall relevant context for the upcoming turn.
    Called before each API call. ..."""
    return ""
```

The ABC *bakes the cache rule into its shape*: static stuff goes to the (cached)
system prompt; query-dependent recall comes back from `prefetch` and is routed
to the user message. A backend physically cannot put dynamic recall in the
prefix because the only method that feeds the prefix is the static one.

The orchestrator allows the built-in plus **at most one** external provider at a
time (`agent/memory_manager.py:334-356`) — memory is a single coherent voice,
not a committee.

**Off the hot path.** Recall and persistence must not block the user's turn.
Per turn, prefetch happens up front (`agent/turn_context.py:361-376`:
`on_turn_start` then `prefetch_all`), and *after* the turn the manager fires
`sync_all` + `queue_prefetch_all` (`run_agent.py:3043-3092`) — warming next
turn's recall while persisting this one. Both run on a background worker
(`agent/memory_manager.py:575`):

```python
def _submit_background(self, fn) -> None:
    """Run ``fn`` on the manager's background worker. ..."""
    executor = self._get_sync_executor()
    if executor is None:
        # Executor unavailable — run inline rather than drop the work.
        try:
            fn()
        ...
```

A single worker serializes writes (turn N lands before turn N+1) and, if the
executor is gone, falls back to inline so a write is *slow* but never *lost*.
The built-in providers under `plugins/memory/` (honcho, hindsight, mem0,
supermemory, byterover, holographic, openviking, retaindb) each implement this
same ABC. (The built-in curated memory in `tools/memory_tool.py` is *not* a
`MemoryProvider` — it's a separate `MemoryStore` behind the `memory` tool.)

---

## Context files

There's one more thing that loads into the system prompt: project context files.
On startup Hermes discovers them in priority order — first found wins
(`agent/prompt_builder.py:1709-1720`): `.hermes.md`/`HERMES.md` > `AGENTS.md` >
`CLAUDE.md` > `.cursorrules`, loaded by `_load_agents_md`
(`agent/prompt_builder.py:1638-1654`). They're loaded **once** into the system
prompt's context tier and gated by `skip_context_files`
(`agent/system_prompt.py:342-351`):

```python
if not agent.skip_context_files:
    context_files_prompt = _r.build_context_files_prompt(
        cwd=resolve_context_cwd(), skip_soul=_soul_loaded,
        context_length=_ctx_len)
    if context_files_prompt:
        context_parts.append(context_files_prompt)
```

Same rule as `MEMORY.md`: stable, loaded once, part of the cached prefix — never
re-read mid-session.

---

## Apply it to your own agent

- **Classify every piece of state as stable-prefix or volatile-suffix.** For
  each thing the agent should "know," ask: does it change within a session? If
  yes → it belongs at the *tail* (the user message / volatile tier). If no → it
  may live in the cached system prompt, but capture it as a **snapshot** at
  session start.
- **Use a real database on day one.** SQLite is enough. You will want resume,
  cross-session search, lineage, and undo sooner than you think — retrofitting
  them onto a JSON file is painful.
- **Soft-delete, don't hard-delete.** An `active` flag makes rewind, edit, and
  compression reversible at near-zero cost. Give sessions a **parent pointer** so
  compression can split a conversation without losing the thread.
- **Define the memory contract before any backend.** An ABC with a
  static-vs-recall split *and* a recall-before / persist-after lifecycle forces
  every future provider to be cache-safe and off the hot path by construction.
- **Persist on a background worker, with an inline fallback** — never block the
  user's turn, never silently drop a write.

---

## Verify it yourself

Read these end-to-end, in order:

1. `hermes_state.py:1-15` then the schema at `hermes_state.py:514-624` — WAL,
   lineage, soft-delete, and FTS5 in one place.
2. `agent/memory_provider.py:42-151` — the contract; focus on the
   `system_prompt_block` vs `prefetch` split at `:84-105`.
3. `agent/memory_manager.py:296-310` (fenced block), `:334-356` (one external
   provider), `:575` (background worker).
4. `agent/conversation_loop.py:716-732` and `:757-771` — recall on the user
   message; the system-prompt byte-stability invariant.
5. `tools/memory_tool.py:11-14` — the frozen-snapshot rule for `MEMORY.md`.

Then trace one turn: `agent/turn_context.py:361-376` (prefetch in) →
`agent/conversation_loop.py:716-732` (inject) → `run_agent.py:3043-3092`
(sync + warm next turn).

---

## Next

→ `04-caching-and-compression.md` — why the prefix cache is sacred in the first
place, how byte-stability is enforced, and the *one* sanctioned exception
(context compression) that is allowed to rewrite history.
