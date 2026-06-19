# Hermes Agent Loop: Conversation, Recovery, and Skill Learning

This document explains how a user prompt travels through Hermes from the CLI or
Telegram/gateway surfaces into the shared agent loop, how tool calls are
executed, how common failures are healed, and how durable workflow knowledge is
saved as skills.

The central idea:

```text
user message
  -> surface-specific input handling
  -> session + history resolution
  -> AIAgent.run_conversation()
  -> model call
  -> tool calls, tool results, and recovery loops
  -> final answer
  -> session persistence
  -> optional background memory/skill review
```

Hermes does not have a separate hidden workflow engine for normal work. A
workflow is the repeated loop of:

```text
assistant emits tool_calls
  -> Hermes validates and executes them
  -> Hermes appends role="tool" results
  -> model reads those results on the next iteration
  -> model either calls more tools or returns final text
```

## Important Files

- `cli.py`: interactive CLI input, slash commands, local prompt handling.
- `gateway/platforms/base.py`: shared gateway adapter behavior and active-session handling.
- `gateway/platforms/telegram.py`: Telegram transport, formatting, and media handling.
- `gateway/run.py`: gateway message dispatch, sessions, agent construction, agent execution.
- `gateway/session.py`: session keys, session store, transcript load/save.
- `run_agent.py`: `AIAgent` facade and many compatibility wrappers.
- `agent/agent_init.py`: `AIAgent` initialization, runtime/tool setup.
- `agent/turn_context.py`: per-turn setup before the loop.
- `agent/conversation_loop.py`: main model/tool loop.
- `agent/tool_executor.py`: sequential and concurrent tool execution.
- `model_tools.py`: registry-backed tool dispatcher.
- `tools/registry.py`: central tool registry.
- `tools/skills_tool.py`: list/view skills.
- `tools/skill_manager_tool.py`: create/edit/patch/delete skills.
- `agent/background_review.py`: post-turn memory/skill review fork.
- `agent/turn_finalizer.py`: persistence, cleanup, background review trigger.

Line numbers move over time, so treat the references below as anchors to search
near, not permanent API contracts.

## 1. CLI Input: User Types a Prompt

The CLI prompt is built around `prompt_toolkit` in `cli.py`. The input area and
slash-command completer are created around `cli.py:12030`.

The main interactive `process_loop()` waits on `_pending_input`, normalizes
input, detects slash commands, handles dropped files/images, expands pasted
text, and sends ordinary chat text to `self.chat(...)`.

Key locations:

- Input processing loop: `cli.py:12937`
- Slash-command branch: `cli.py:13004`
- Regular chat handoff: `cli.py:13044`
- Main chat method: `cli.py:9976`

For a normal prompt, `HermesCLI.chat()` does this:

1. Registers callbacks for secrets, sudo, approvals, and streaming.
2. Ensures runtime credentials are fresh.
3. Initializes or reuses `self.agent`.
4. Routes image attachments either natively or through vision text enrichment.
5. Expands `@file`, `@diff`, `@folder`, etc. context references.
6. Sanitizes invalid surrogate characters.
7. Appends the user message to `self.conversation_history`.
8. Runs `self.agent.run_conversation(...)` in a background thread.

The key call is near `cli.py:10245`:

```python
result = self.agent.run_conversation(
    user_message=agent_message,
    conversation_history=self.conversation_history[:-1],
    stream_callback=stream_callback,
    task_id=self.session_id,
    persist_user_message=message if _voice_prefix else None,
)
```

### CLI Healing Before the Agent Loop

The CLI already prevents several classes of bad input before the model sees it:

- It strips leaked terminal control sequences from submitted input.
- It recovers from bracketed-paste parser stalls.
- It detects dragged files and converts them into explicit attachment context.
- It expands `@` references with warnings and can block unsafe context expansion.
- It sanitizes invalid Unicode surrogates that would break JSON serialization.
- If a user types while the agent is running, that input goes to an interrupt
  queue rather than racing the idle input queue.

This means many "prompt parsing" problems are healed before `run_conversation()`
starts.

## 2. Telegram/Gateway Input: MessageEvent to Agent

Telegram-specific code lives in `gateway/platforms/telegram.py`. That adapter
handles Bot API details: receiving updates, downloading media, formatting
Markdown/Telegram rich messages, and sending replies.

Once Telegram has a normalized `MessageEvent`, it uses the shared adapter path.
The important convergence point is `BasePlatformAdapter.handle_message()` around
`gateway/platforms/base.py:3926`.

That method:

1. Coerces simple plaintext admin commands when appropriate.
2. Applies Telegram topic recovery if installed.
3. Builds a stable session key with `build_session_key()`.
4. Checks whether the session already has an active agent run.
5. Lets control commands like `/stop`, `/new`, `/approve`, `/deny` bypass the
   active-session guard when necessary.
6. Queues follow-up messages behind a running agent.
7. Starts background processing for an idle session.

The gateway runner then handles the normalized message in `_handle_message()`
around `gateway/run.py:6763`.

The documented pipeline in that method is:

1. Check user authorization.
2. Check slash commands.
3. Check for running agent and interrupts.
4. Get or create session.
5. Build context for agent.
6. Run agent conversation.
7. Return response.

### Session Resolution

Session keys are built by `gateway/session.py:618`. DMs are isolated by chat or
user id. Group/channel sessions include platform, chat type, chat id, thread id,
and optionally participant id depending on config.

`SessionStore.get_or_create_session()` around `gateway/session.py:890` creates
or resumes a session and records it in SQLite. Transcripts are loaded from the
SessionDB via `load_transcript()` around `gateway/session.py:1343`.

### Gateway Agent Construction

The gateway builds or reuses a cached `AIAgent` per session around
`gateway/run.py:14734`. Reuse matters because Hermes wants the same system
prompt and tool schema across turns to preserve upstream prompt-cache hits.

If no valid cached agent exists, it creates one around `gateway/run.py:14803`,
passing platform, user, chat, thread, session id, enabled toolsets, runtime, and
callbacks.

The final gateway-to-agent call is around `gateway/run.py:15312`:

```python
result = agent.run_conversation(_api_run_message, **_conversation_kwargs)
```

### Gateway Healing Before the Agent Loop

The gateway path heals or avoids:

- Stale active-session locks.
- Messages arriving during active runs by queueing or controlled interruption.
- Clarify/approval deadlocks by routing replies directly to waiting resolvers.
- Restart/shutdown-interrupted sessions using `resume_pending` and system notes.
- Telegram topic lane mismatches through topic recovery and bindings.
- Cross-process transcript drift by invalidating cached agents when DB message
  count changes.

## 3. AIAgent Initialization

`AIAgent.__init__` is declared in `run_agent.py:343`, but it delegates setup to
`agent.agent_init.init_agent`.

Important initialization steps:

- Runtime/provider/model resolution.
- Memory provider initialization.
- Tool definitions loaded from the central registry.
- Valid tool names stored for later tool-call validation.
- Skill creation nudge interval configured.
- Session metadata, callbacks, and prompt-cache state initialized.

Tool loading happens around `agent/agent_init.py:956`:

```python
agent.tools = get_tool_definitions(...)
agent.valid_tool_names = {tool["function"]["name"] for tool in agent.tools}
```

The registry itself is in `tools/registry.py`. Tool files register themselves
with `registry.register(...)`. `registry.get_definitions()` returns only tools
whose `check_fn` passes, with a short TTL cache for expensive availability
checks.

## 4. Turn Prologue: Build the Working Context

`AIAgent.run_conversation()` in `run_agent.py` forwards to
`agent/conversation_loop.py:469`.

The first thing `run_conversation()` does is call `build_turn_context()` in
`agent/turn_context.py:64`.

That prologue runs once per user turn. It:

1. Installs safe stdio.
2. Ensures the SessionDB row exists.
3. Sets runtime-main metadata for auxiliary clients.
4. Binds logging/session context.
5. Binds skill-write origin provenance.
6. Restores primary runtime if a prior turn activated fallback.
7. Sanitizes user text.
8. Resets retry counters.
9. Resets turn-local guardrails and file-mutation tracking.
10. Copies prior conversation history into the working `messages` list.
11. Hydrates todo state from history if needed.
12. Updates memory/skill nudge counters.
13. Appends the current user message.
14. Restores or builds the system prompt.
15. Persists the inbound user turn early for crash resilience.
16. Performs preflight context compression if needed.
17. Runs `pre_llm_call` plugin hooks.
18. Prefetches external memory context.

### System Prompt Cache

`_restore_or_build_system_prompt()` is in `agent/conversation_loop.py:254`.

If the session already has a valid stored system prompt, Hermes reuses it
byte-for-byte. If not, it builds a fresh prompt and persists it. This preserves
the "cached prefix" invariant: the system prompt should not be rebuilt every
turn.

Later, before each API call, the loop prepends the cached system prompt around
`agent/conversation_loop.py:757`. Plugin and external-memory context is injected
into the current user message instead of the system prompt so prompt-cache bytes
stay stable.

## 5. Main Conversation Loop

The core loop starts around `agent/conversation_loop.py:563`:

```python
while (api_call_count < agent.max_iterations and agent.iteration_budget.remaining > 0) or agent._budget_grace_call:
    ...
```

Each iteration:

1. Starts a new checkpoint turn.
2. Checks for user interrupt.
3. Consumes iteration budget.
4. Emits step/progress callbacks.
5. Increments skill nudge counters.
6. Drains pending `/steer` messages into recent tool output if possible.
7. Repairs/sanitizes message history before sending to the provider.
8. Builds API messages and kwargs.
9. Runs LLM request middleware and plugin hooks.
10. Calls the provider through interruptible streaming/non-streaming helpers.
11. Normalizes the response.
12. Either executes tool calls or finishes with text.

The actual provider call is built around `agent/conversation_loop.py:969`.
`agent._build_api_kwargs(api_messages)` delegates to
`agent/chat_completion_helpers.py:555`, which builds mode-specific kwargs for:

- OpenAI-compatible chat completions
- OpenAI/Codex Responses API
- Anthropic Messages
- Bedrock Converse

The interruptible non-streaming call is in `agent/chat_completion_helpers.py:125`.
It runs the HTTP request in a worker thread so the main loop can detect user
interrupts and stale connections. Streaming is preferred when possible because
it gives better health/stale-response detection.

## 6. Pre-API Healing

Before sending messages to the provider, Hermes repairs several protocol
hazards:

- Corrupted tool-call arguments are sanitized.
- Malformed role alternation is repaired.
- Strict-provider-incompatible fields are stripped.
- Reasoning fields are copied into provider-specific locations.
- Orphaned tool results or missing tool result stubs are fixed on the API copy.
- Thinking-only assistant turns are dropped from some API payloads when a
  provider cannot replay them.

The role alternation repair is called around `agent/conversation_loop.py:693`.
This matters because providers often return empty or confusing responses if the
history tail is invalid, for example `tool -> user` without an assistant turn
between them.

## 7. API-Level Healing and Retry

The model call lives inside a retry loop starting around
`agent/conversation_loop.py:920`.

Hermes handles many provider/API failures before giving up:

- Empty/malformed responses are retried.
- Rate limits can trigger wait/backoff or provider fallback.
- Credential-pool recovery can rotate keys.
- Auth failures can trigger provider-specific refresh attempts.
- Context-length failures can trigger compression and retry.
- Invalid cached encrypted content can be stripped and retried.
- Provider-specific schema issues can be sanitized and retried.
- Vision unsupported errors can strip images and retry with text.
- Surrogate/encoding errors trigger payload sanitization and retry.

The important distinction: failures before a valid model response are handled by
the API retry/fallback layer. Tool failures after a model response are usually
turned into tool result messages so the model can react.

## 8. Assistant Tool Calls

Tool-call processing starts around `agent/conversation_loop.py:3711`.

When the model returns tool calls, Hermes:

1. Auto-repairs close-but-wrong tool names if possible.
2. Rejects unknown tool names with tool-result errors.
3. Validates tool-call arguments as JSON.
4. Retries malformed JSON output up to 3 times.
5. If JSON stays malformed, appends recovery tool results so the model can fix
   itself on the next iteration.
6. Caps repeated delegate calls.
7. Deduplicates identical tool calls.
8. Appends the assistant tool-call message.
9. Executes the tools.
10. Appends tool result messages.
11. Loops back to the model.

Unknown tool healing is around `agent/conversation_loop.py:3720`. Invalid JSON
healing is around `agent/conversation_loop.py:3795`.

## 9. Tool Execution

`agent/tool_executor.py` owns sequential and concurrent tool execution.

`run_agent.py` exposes `_execute_tool_calls()`, which chooses sequential or
concurrent execution based on whether the batch looks independent.

The executor does this before running a tool:

- Parses JSON arguments.
- Applies tool-request middleware.
- Handles the `tool_search` bridge by unwrapping the underlying tool.
- Checks plugin pre-tool-call blocks.
- Checks tool guardrails.
- Creates checkpoints before file writes or destructive terminal commands.
- Emits progress callbacks.
- Sets activity heartbeats for long-running tools.

Some tools are agent-loop tools because they need direct agent state:

- `todo`
- `memory`
- `session_search`
- `delegate_task`
- `clarify`
- `read_terminal`

Those are dispatched inline in `agent/agent_runtime_helpers.py:1713` or the
sequential executor path.

Most regular tools go through `model_tools.handle_function_call()` around
`model_tools.py:877`, then `registry.dispatch()` around `tools/registry.py:390`.

### Tool Failure Healing

The registry catches tool exceptions and returns JSON errors instead of throwing
through the loop:

```python
return json.dumps({"error": sanitized})
```

See `tools/registry.py:390`.

`model_tools.handle_function_call()` also catches exceptions and sanitizes error
text at `model_tools.py:1199`.

This is the main reason Hermes can recover from failed tool calls: the failed
tool becomes another `role="tool"` result in the conversation. The model reads
that result on the next loop iteration and can adjust.

Examples:

- A terminal command fails: the model sees stderr/exit code and tries another
  command.
- `patch` cannot find `old_string`: the model sees the fuzzy-match hint and can
  re-read the file or patch with better context.
- A missing tool is called: Hermes returns a tool error listing available tools.
- A guardrail blocks a tool: Hermes returns a synthetic blocked result.

Tool results are appended back to `messages` in both paths:

- concurrent path around `agent/tool_executor.py:739`
- sequential path around `agent/tool_executor.py:1376`

## 10. Post-Tool Empty Response Healing

After a tool batch, the next model call is expected to process the tool output.
Some models instead return an empty assistant message.

Hermes handles that around `agent/conversation_loop.py:4128`:

1. It detects recent tool output.
2. It appends an assistant `"(empty)"` recovery marker.
3. It appends a synthetic user nudge telling the model to process the tool
   results and continue.
4. It retries the loop.

Thinking-only responses get a different recovery path around
`agent/conversation_loop.py:4195`: Hermes can append the reasoning-bearing
assistant message and continue so the model can produce visible text.

Truly empty responses retry up to 3 times around `agent/conversation_loop.py:4229`.
After that, Hermes may switch to a fallback provider around
`agent/conversation_loop.py:4258`.

## 11. Final Response

If the assistant returns visible text and no tool calls, Hermes treats the turn
as complete.

The tail of the turn is delegated to `agent/turn_finalizer.py:30`.

Finalization does this:

1. If iteration budget is exhausted, asks the model for a summary without tools.
2. Saves trajectory if configured.
3. Cleans task resources.
4. Drops private empty-response scaffolding.
5. Persists session messages to JSON/SQLite.
6. Logs turn-exit diagnostics.
7. Adds file-mutation warning footers if needed.
8. Explains abnormal endings when the final response is empty/fragmentary.
9. Applies response-transform hooks.
10. Clears interrupt and streaming state.
11. Syncs external memory providers.
12. Optionally starts background memory/skill review.

The background review trigger is around `agent/turn_finalizer.py:375`.

## 12. Skill Discovery and Invocation

Hermes uses progressive disclosure for skills.

The skill index is compact:

- `skills_list` shows names and descriptions.
- `skill_view` loads full content and linked files only when needed.

See `tools/skills_tool.py:687` and `tools/skills_tool.py:862`.

There is also a slash-command path. `agent/skill_commands.py` is shared between
CLI and gateway.

When a user types `/some-skill do this`, Hermes does not mutate the system
prompt. It builds a user-message payload containing:

- an activation note
- the full skill content
- the skill directory
- resolved skill config values
- setup notes
- supporting file hints
- the user instruction

This happens in `_build_skill_message()` around `agent/skill_commands.py:245`.

CLI detects skill slash commands around `cli.py:7744` and queues the expanded
message as pending input. Gateway detects them around `gateway/run.py:7834` and
rewrites `event.text` to the expanded skill message before falling through to
normal agent processing.

This design preserves prompt caching because skill content enters as the current
user turn, not as a rebuilt system prompt.

## 13. Skill Creation and Updates

Skills are written with the `skill_manage` tool in
`tools/skill_manager_tool.py`.

Supported actions:

- `create`
- `patch`
- `edit`
- `delete`
- `write_file`
- `remove_file`

The schema description tells the model when to use it:

- Create when a complex task succeeded, errors were overcome, a corrected
  approach worked, a non-trivial workflow was discovered, or the user asks to
  remember a procedure.
- Update when instructions are stale/wrong, OS-specific failures are discovered,
  steps or pitfalls are missing, or a used skill had issues.
- Prefer `patch` for targeted fixes and `edit` only for major rewrites.
- Confirm before creating/deleting in foreground interactions.

See the schema text around `tools/skill_manager_tool.py:1100`.

### Create Path

`_create_skill()` around `tools/skill_manager_tool.py:559`:

1. Validates the skill name.
2. Validates category.
3. Validates frontmatter.
4. Validates content size.
5. Checks for name collisions.
6. Creates the skill directory.
7. Atomically writes `SKILL.md`.
8. Runs a security scan.
9. Rolls back if the scan blocks it.
10. Returns JSON with path and hints.

### Patch Path

`_patch_skill()` around `tools/skill_manager_tool.py:671`:

1. Finds the target skill.
2. Resolves `SKILL.md` or a support file.
3. Uses the fuzzy matching engine for find/replace.
4. Returns file previews and hints when matching fails.
5. Validates resulting size.
6. Validates frontmatter if patching `SKILL.md`.
7. Writes atomically and security-scans.

### Write Gate

`_apply_skill_write_gate()` around `tools/skill_manager_tool.py:941` can stage
skill writes for approval instead of applying them immediately. Approved writes
are replayed through `apply_skill_pending()`.

### Cache and Telemetry After Successful Writes

On success, `skill_manage()` clears the skills system-prompt cache so future
skill indexes see changes. It also updates skill usage/provenance telemetry
around `tools/skill_manager_tool.py:1067`.

Foreground user-directed creates are not automatically marked agent-created.
Background self-improvement creates are marked agent-created via provenance.

## 14. Automatic Background Skill Learning

Skill creation/update can happen in two ways:

1. Foreground: the main agent decides to call `skill_manage` during the user
   turn, usually after asking/confirming when appropriate.
2. Background: after a successful final answer, Hermes forks a quiet review
   agent to inspect the completed transcript and update memory/skills.

The background review prompt is in `agent/background_review.py`. Its skill
review instructions explicitly look for:

- user corrections to style, format, workflow, or approach
- non-trivial techniques, fixes, workarounds, or debugging paths
- loaded skills that were wrong, missing steps, or outdated
- opportunities to update existing umbrella skills before creating new ones

The review fork is created in `_run_review_in_thread()` around
`agent/background_review.py:428`.

Important invariants:

- It inherits the parent runtime and cached system prompt.
- It runs quietly after the user-facing turn.
- It disables compression.
- It skips external memory-provider side effects.
- It whitelists only memory and skill tools.
- It calls `review_agent.run_conversation(...)` with the transcript plus a
  review prompt.

The whitelist and review call are around `agent/background_review.py:560`.

If the review agent calls `skill_manage(action="create")`, then
`tools.skill_provenance.is_background_review()` lets `skill_manage()` mark that
skill as agent-created. Later curator/usage systems can treat that differently
from manually created or hub-installed skills.

## 15. Later Interactions Updating a Skill

A later interaction can update a skill through the same mechanisms:

1. User invokes a skill with `/skill-name`.
2. The skill content is embedded into the current user turn.
3. The model follows the skill.
4. A tool failure, user correction, or missing step reveals a flaw.
5. The model can call `skill_manage(action="patch", ...)` during the foreground
   turn, or the background review fork can patch it after the final answer.
6. The patch updates `SKILL.md` or a support file.
7. Future `skill_view()` or slash invocations load the updated content.

Because skill updates go through `skill_manage`, they get the same validation,
approval gate, security scan, prompt-cache invalidation, and telemetry.

## 16. Recovery Summary by Layer

### Surface Layer

- CLI strips terminal escape leaks and recovers paste issues.
- CLI expands `@` context and rejects unsafe expansion.
- CLI separates idle input from interrupt input.
- Gateway queues follow-ups behind active runs.
- Gateway routes `/stop`, `/approve`, `/deny`, and clarify responses around
  active-session locks.
- Gateway resumes or resets interrupted sessions with explicit system notes.

### Turn Prologue

- Sanitizes user text.
- Restores stable system prompt from DB.
- Persists the user message early.
- Compresses context before hitting provider limits.
- Injects ephemeral context into the user message, not system prompt.

### Pre-API Payload

- Repairs message alternation.
- Sanitizes corrupted tool-call arguments.
- Strips strict-provider-incompatible fields.
- Converts messages for active provider mode.
- Applies prompt cache controls where supported.

### API Request

- Runs interruptible/stale-detecting model calls.
- Retries malformed or empty provider responses.
- Handles rate limits, auth refresh, credential rotation, and fallback providers.
- Compresses and retries on context-length errors.
- Sanitizes Unicode/encoding issues and retries.

### Tool-Call Validation

- Repairs close tool names.
- Rejects invalid tool names with tool-result errors.
- Retries invalid JSON tool arguments.
- Injects recovery tool results when tool args stay malformed.
- Deduplicates/caps tool calls.

### Tool Execution

- Applies middleware and plugin blocks.
- Applies guardrails.
- Checkpoints before risky writes/commands.
- Catches exceptions and returns sanitized JSON errors.
- Appends every result as a tool message so the model can react.
- Adds file-mutation verification if writes failed.

### Post-Tool Continuation

- Nudges models that return empty after tool results.
- Prefills thinking-only responses to let models finish visible text.
- Retries empty responses and can activate fallback.

### Finalization

- Summarizes if iteration budget is exhausted.
- Persists cleaned transcript.
- Explains abnormal empty/partial endings.
- Triggers background memory/skill review after successful turns.

## Mental Model

Think of Hermes as a durable state machine around an LLM:

```text
state = session transcript + stable system prompt + enabled tools + memory/skills

while budget remains:
    send state to model
    if model returns tool calls:
        validate calls
        execute tools
        append results or errors to state
        continue
    if model returns usable text:
        persist state
        optionally review for memory/skill updates
        return text
    if model/provider/tool output is malformed:
        repair, retry, or append recoverable error state
```

The recovery philosophy is consistent: preserve protocol validity, convert
failures into structured messages the model can learn from, and avoid mutating
the stable cached prompt unless a session boundary or explicit invalidation
requires it.
