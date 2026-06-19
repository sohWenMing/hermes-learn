# 06 — Model Performance: Context Hygiene, the Narrow Waist, and Right-Sizing

> Making the model perform at its peak: keep the context window clean, keep the
> tool surface minimal, and pick the right model for each job.
>
> **Prereq:** `05-self-healing-and-recovery.md`

---

## Learning objectives

By the end of this lesson you should be able to:

- Explain why **what is in the context window** is the single biggest lever on
  response quality — bigger than prompt wording or model choice.
- Use **delegation** as a context-hygiene tool: spawn a focused subagent, get
  back a compact summary, and keep the parent's cached prefix pristine.
- State the **narrow waist** law and the two mechanisms that enforce it
  (membership and visibility), and why every tool is a permanent token tax.
- Recognise the **schema hallucination trap**: a tool description that names a
  tool which might not be present.
- **Right-size** the model per task with one abstract reasoning knob and an
  auxiliary client that routes side-tasks off the main model.
- Understand honestly how "model routing" actually works here — by layer, not
  by a magic per-message router.

---

## The principle: performance = context hygiene + right-sizing + a minimal surface

A language model has no memory beyond the bytes you hand it on each call. Its
answer is a function of exactly three things you control: the **context** (every
message, tool result, and system instruction in the window), the **tool surface**
(the schemas it must consider), and the **model + effort** you spend.

Everything in this lesson follows from one observation: **the model's attention
is finite, and every token competes for it.** A 200-line stack trace that nobody
will read again, a tool the agent will never call, a verbose schema describing a
disabled capability — each one dilutes the signal and degrades *every* response
that follows, not just the next one. Performance engineering for agents is
mostly **subtraction**: keep the window dense with relevant signal, keep the
tool list short, and don't burn a frontier model on a task a cheap one nails.

This also ties directly back to the two foundational laws (see
`lessons/00-overview.md`): a clean context is a **stable, cacheable** context,
and a minimal tool surface is the **narrow waist**.

---

## Context hygiene via delegation

The most powerful context-cleaning move Hermes has is **delegation**. When a
sub-task would otherwise flood the main conversation with exploratory tool
output (reading 40 files to find one function, say), the agent spawns a
**subagent** that does the messy work in its *own* isolated context and returns
only a compact summary. The parent's transcript — and its cached prefix — never
sees the noise.

The child is constructed as a brand-new agent, deliberately stripped of the
parent's baggage (`tools/delegate_tool.py:1210-1240`):

```python
child = AIAgent(
    base_url=effective_base_url,
    model=effective_model,
    provider=effective_provider,
    max_iterations=max_iterations,
    enabled_toolsets=child_toolsets,
    quiet_mode=True,
    ephemeral_system_prompt=child_prompt,   # fresh, focused prompt
    platform="subagent",
    skip_context_files=True,                # no parent context files
    skip_memory=True,                       # no shared memory load
    ...
    iteration_budget=None,                  # fresh budget per subagent
)
```

Note what is *absent*: the parent's transcript is not passed in. The child gets
a freshly built, focused system prompt — "You are a focused subagent working on
a specific delegated task." (`tools/delegate_tool.py:656-677`) — plus the goal
and any explicit context. Clean slate, single objective.

### Roles: leaf vs orchestrator

A subagent has a **role**. The default, `leaf`, is a worker that cannot
re-delegate. An `orchestrator` retains delegation so it can spawn its own
workers — but only when both a kill switch and a depth bound allow it
(`tools/delegate_tool.py:1006-1015`):

```python
child_depth = getattr(parent_agent, "_delegate_depth", 0) + 1
max_spawn = _get_max_spawn_depth()
orchestrator_ok = _get_orchestrator_enabled() and child_depth < max_spawn
effective_role = role if (role == "orchestrator" and orchestrator_ok) else "leaf"
```

This is the **single point** where a role degrades to `leaf`, which keeps the
rule predictable: depth is bounded, so you can't spawn an unbounded tree of
agents that each consume budget and tokens.

Leaf agents are further denied a hard-coded set of tools
(`tools/delegate_tool.py:44-52`):

```python
DELEGATE_BLOCKED_TOOLS = frozenset([
    "delegate_task",  # no recursive delegation
    "clarify",        # no user interaction
    "memory",         # no writes to shared MEMORY.md
    "send_message",   # no cross-platform side effects
    "execute_code",   # children should reason step-by-step
])
```

### Intersection: no privilege escalation

A child can never gain a tool the parent lacked. When the caller requests
toolsets, they are **intersected** with the parent's
(`tools/delegate_tool.py:1047-1052`):

```python
if toolsets:
    # Intersect with parent — subagent must not gain tools the parent lacks.
    expanded_parent = _expand_parent_toolsets(parent_toolsets)
    child_toolsets = [t for t in toolsets if t in expanded_parent]
    ...
```

So delegation widens *parallelism*, never *authority*.

### Compact return

Finally, what comes back to the parent is small and structured — a JSON object
of results, not a replayed transcript (`tools/delegate_tool.py:2557-2563`):

```python
return json.dumps(
    {
        "results": results,
        "total_duration_seconds": total_duration,
    },
    ensure_ascii=False,
)
```

The parent appends one tidy tool result and keeps going. The 40-file slog
happened somewhere the cached prefix will never have to pay for again.

---

## The narrow waist: every tool is a tax

**Law #2 (from `lessons/00-overview.md`): the core is a narrow waist; capability
lives at the edges.** Every tool you expose ships its full schema on *every* API
call for the life of the conversation. Ten verbose tools the agent never uses
are ten verbose tools the model re-reads every turn — a permanent token tax and
a permanent attention drain. Hermes enforces the waist two ways.

### Mechanism 1 — Membership (one curated bundle)

There is exactly one hand-curated list of core tools, inherited by every
platform's base toolset (`toolsets.py:31-74`):

```python
_HERMES_CORE_TOOLS = [
    # Web
    "web_search", "web_extract",
    # Terminal + process management
    "terminal", "process",
    ...
    # File manipulation
    "read_file", "write_file", "patch", "search_files",
    ...
    # Code execution + delegation
    "execute_code", "delegate_task",
    ...
]
```

Adding a name here is a deliberate act with a high bar — it costs every user on
every call. Most new capability is supposed to arrive as a skill, a plugin, or a
prerequisite-gated tool instead of growing this list.

### Mechanism 2 — Visibility (gate and defer)

Membership decides what *could* appear; visibility decides what *actually*
appears on a given call.

**`check_fn` gating** hides a tool until its prerequisite is configured. The
registry only returns a tool's schema when its `check_fn()` passes
(`tools/registry.py:337-364`):

```python
for name in sorted(tool_names):
    entry = entries_by_name.get(name)
    if not entry:
        continue
    if entry.check_fn:
        if entry.check_fn not in check_results:
            check_results[entry.check_fn] = _check_fn_cached(entry.check_fn)
        if not check_results[entry.check_fn]:
            ...
            continue   # tool omitted from the schema entirely
```

The Home Assistant tools are a clean example — they only appear when a token is
present (`tools/homeassistant_tool.py:344-346`, registered with that gate at
`tools/homeassistant_tool.py:479-485`):

```python
def _check_ha_available() -> bool:
    """Tool is only available when HASS_TOKEN is set."""
    return bool(os.getenv("HASS_TOKEN"))
```

A user without Home Assistant never pays a single token for those four schemas.

**Progressive disclosure** collapses a large, deferrable surface (MCP servers,
plugins) behind a tiny set of bridge tools (`tool_search` / `tool_describe` /
`tool_call`) when it grows past a threshold — but the core bundle is **never**
deferred (`model_tools.py:506-511`):

```python
# Conditionally replace MCP + plugin (non-core) tools with three bridge
# tools (tool_search / tool_describe / tool_call) when the deferrable
# surface exceeds the configured threshold (default 10% of context
# window). Core Hermes tools (toolsets._HERMES_CORE_TOOLS) are NEVER
# deferred. See tools/tool_search.py for full design notes.
```

So you can connect twenty MCP servers without the model paying for twenty
schemas every turn — it searches for the tool it needs, then calls it.

---

## Schemas are a function of the active toolset

Here is a subtle, expensive trap. A tool's static schema description may
reference *another* tool by name ("for simple retrieval, prefer `web_search`").
That advice is correct only when `web_search` is actually present. If the web
toolset is disabled or its API key is missing, the model reads about a tool that
doesn't exist on this call — and it will confidently **hallucinate a call to it**.

The fix is to treat schemas as a function of the *active* toolset, not the
static source. After filtering, Hermes records exactly which tools survived
`check_fn` (`model_tools.py:413-420`):

```python
# Ask the registry for schemas (only returns tools whose check_fn passes)
filtered_tools = registry.get_definitions(tools_to_include, quiet=quiet_mode)

# The set of tool names that actually passed check_fn filtering.
# Use this (not tools_to_include) for any downstream schema that references
# other tools by name — otherwise the model sees tools mentioned in
# descriptions that don't actually exist, and hallucinates calls to them.
available_tool_names = {t["function"]["name"] for t in filtered_tools}
```

Then it dynamically rewrites descriptions to match reality — stripping the
`web_search` cross-reference out of `browser_navigate` when web tools are absent
(`model_tools.py:464-482`):

```python
if "browser_navigate" in available_tool_names:
    web_tools_available = {"web_search", "web_extract"} & available_tool_names
    if not web_tools_available:
        for i, td in enumerate(filtered_tools):
            if td.get("function", {}).get("name") == "browser_navigate":
                desc = td["function"].get("description", "")
                desc = desc.replace(
                    " For simple information retrieval, prefer web_search or web_extract (faster, cheaper).",
                    "",
                )
                ...
```

The same idea rebuilds the `execute_code` schema so it only advertises sandbox
tools that are genuinely available (`model_tools.py:422-433`). The rule for your
own agent: **never let a tool description name a tool that might be absent.** If
you must cross-reference, do it dynamically against the active set.

---

## Right-size the model per task

Not every token deserves a frontier model. Hermes exposes **one abstract knob**
for reasoning effort and translates it per provider at the boundary, and it
routes cheap side-tasks to a separate auxiliary client so the main model isn't
burdened.

### One knob, parsed once

The knob is a small enumeration (`hermes_constants.py:411-426`):

```python
VALID_REASONING_EFFORTS = ("minimal", "low", "medium", "high", "xhigh")

def parse_reasoning_effort(effort: str) -> dict | None:
    ...
    if effort == "none":
        return {"enabled": False}
    if effort in VALID_REASONING_EFFORTS:
        return {"enabled": True, "effort": effort}
    return None
```

It is loaded from config at startup (`cli.py:3430-3436`) and stored on the agent
as `reasoning_config` (`agent/agent_init.py:487-489`). From that point on it is
a single abstract value — the rest of the system never hard-codes a
provider-specific reasoning parameter.

### Translated per provider at the boundary

Each provider adapter translates that one config dict into its own dialect:

- **Anthropic** maps it to adaptive thinking + an effort level on newer models,
  or manual `budget_tokens` on older ones
  (`agent/anthropic_adapter.py:2418-2463`).
- **OpenRouter** forwards it as `extra_body.reasoning` (with a special case that
  routes effort onto `verbosity` for reasoning-mandatory Anthropic models)
  (`plugins/model-providers/openrouter/__init__.py:104-160`).
- **Codex** clamps it onto `reasoning.effort`, collapsing `minimal → low`
  (`agent/transports/codex.py:117-128`).

There's also a "fast mode" lever that picks the right priority/speed override
per provider family (`hermes_cli/models.py:2049-2064`): `service_tier: priority`
for OpenAI, `speed: fast` for Anthropic. One concept, provider-specific wire
format.

### The auxiliary client: get side-tasks off the main model

Background work — generating a session title, summarising for compression,
analysing an image, the skill curator's review pass — should not run on (or
distract) the user's main chat model. The **auxiliary client** routes these.

The default resolution prefers the user's *own* main provider+model, then falls
back down a chain (`agent/auxiliary_client.py:3222-3238`):

```python
def _resolve_auto(main_runtime=None, task=None):
    """Full auto-detection chain.

    Priority:
      1. User's main provider + main model, regardless of provider type.
         ... keeps behavior predictable — no surprise switches ...
      2. OpenRouter → Nous → custom → Codex → API-key providers (fallback
         chain, only used when the main provider has no working client).
    """
```

Every side-task funnels through one central entry point, `call_llm`
(`agent/auxiliary_client.py:5168-5208`), which resolves provider+model+auth via
per-task config (`agent/auxiliary_client.py:4795-4868`). That means a user can
pin, say, vision to a cheap multimodal model and title-generation to a tiny fast
model in `config.yaml` under `auxiliary.<task>`, completely independent of their
chat model — and the main conversation pays nothing extra for that work.

### An honest note on "model routing"

You may see `smart_model_routing` listed as a config section in `AGENTS.md`.
**There is no magic per-message model router** — no key, loader, or module that
inspects each message and picks a model. Don't build a mental model around one.

What actually exists is routing **by layer**:

1. A **stable session model** chosen once for the conversation (changing it
   mid-conversation would break the cached prefix — Law #1).
2. **Overrides** for specific layers: the auxiliary client for side-tasks,
   delegation for spawning a child on a different provider/model.
3. **OpenRouter provider preferences** (`providers_allowed`, `provider_sort`,
   `min_coding_score`, etc.) that influence *which backend serves a given model*
   — not which model is chosen.

That layered design is honest and cache-safe. "Routing" is a composition of
stable defaults plus scoped overrides, not a runtime oracle.

---

## Apply it to your own agent

- **Budget the context window like money.** Before appending anything to the
  transcript, ask "will the model need this on a later turn?" If not, summarise
  it or push it into a subagent.
- **Add a delegation primitive early.** Even a minimal "spawn a fresh agent with
  this goal, return only its summary" massively cleans up the main context. Bind
  it: a depth limit, an intersection rule (children never exceed the parent's
  tools), and a compact return shape.
- **Curate one core tool list.** Treat additions as expensive. Gate optional
  tools behind a `check_fn` so a missing prerequisite means zero token cost, not
  a broken tool.
- **Defer the long tail.** If you wire in many external tools (MCP/plugins),
  hide them behind a search/describe/call trio past a threshold; never defer the
  handful of fundamental tools.
- **Make schemas a function of the active set.** Never let a description mention
  a tool that might be filtered out. Rewrite cross-references dynamically.
- **Expose one reasoning knob, translate at the edge.** Keep the abstract level
  (`low/medium/high`) in your core; let each provider adapter convert it.
- **Route side-tasks off the main model.** A separate auxiliary path for titles,
  summaries, and vision keeps the main model focused and cheaper.
- **Don't promise a magic router.** Route by stable defaults + scoped overrides;
  keep the session model stable to protect the cache.

---

## Verify it yourself

Open these end-to-end to confirm the mechanisms:

- **Delegation:** `tools/delegate_tool.py` — child construction
  (`:1210-1240`), blocked tools (`:44-52`), role/depth gating (`:1006-1015`),
  toolset intersection (`:1047-1052`), compact return (`:2557-2563`).
- **Narrow waist:** `toolsets.py:31-74` (`_HERMES_CORE_TOOLS`);
  `tools/registry.py:337-364` (`get_definitions` `check_fn` gating);
  `tools/homeassistant_tool.py:344-346` (an example gate);
  `model_tools.py:506-511` (progressive disclosure, core never deferred).
- **Schema hygiene:** `model_tools.py:413-420` (`available_tool_names`),
  `:464-482` (strip `browser_navigate` cross-ref), `:422-433` (rebuild
  `execute_code`).
- **Right-sizing:** `hermes_constants.py:411-426` (`parse_reasoning_effort`);
  `cli.py:3430-3436` and `agent/agent_init.py:487-489` (load + store);
  `agent/anthropic_adapter.py:2418-2463`,
  `plugins/model-providers/openrouter/__init__.py:104-160`,
  `agent/transports/codex.py:117-128` (per-provider translation);
  `hermes_cli/models.py:2049-2064` (fast mode);
  `agent/auxiliary_client.py:3222-3238` (`_resolve_auto`), `:5168-5208`
  (`call_llm`), `:4795-4868` (per-task resolution).

---

## Next

→ `07-build-your-own-capstone.md` — pull every principle together into a
meta-principles checklist and a minimal reference implementation sketch.
