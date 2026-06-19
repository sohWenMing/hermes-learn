# Building Self-Healing AI Agents — A Ground-Up Course

> Master reference document. Read this first.
>
> This folder is a self-study course that teaches the **principles** of building
> production-grade AI agents — agents that have memory and persistence, that
> recover from failures on their own, and that make their underlying models
> perform at their peak. We use the **hermes-agent** codebase (this repository)
> as the worked, real-world reference. Every principle is anchored to exact
> source code you can open and verify.

---

## What we are trying to achieve

The learner's goal (stated up front, so any future agent picking up this work
knows the destination):

> "Teach me how the Hermes agent works from the ground up. I want to learn the
> principles of building my own AI-powered, self-healing agents that have memory
> and persistence, that can self-recover, and that make models perform at their
> optimum — not just how to *use* Hermes, but the underlying principles."

So this is **not** product documentation for Hermes. Hermes is the cadaver on
the dissection table. The deliverable is a transferable mental model: the
reader should be able to walk away and build their *own* agent applying these
principles in any language or stack.

Each lesson therefore follows the same shape:

1. **The principle** — the transferable idea, stated independently of Hermes.
2. **How Hermes does it** — grounded in real code (`path/file.py:line` refs).
3. **Apply it to your own agent** — concrete takeaways you can implement.

---

## The two foundational laws

Almost every design decision in this codebase descends from two laws. Hold them
in your head through every lesson; most "why is it built this weird way?"
questions resolve back to one of these.

1. **Per-conversation prompt caching is sacred.**
   A long conversation re-sends a huge, nearly-identical prefix on every turn.
   Keep that prefix *byte-identical* and the provider bills it at ~10% (a cache
   read) instead of 100% (a cache write). Break it — by editing past messages,
   rebuilding the system prompt, or swapping tools mid-conversation — and you
   re-bill the entire history. This single fact shapes how memory, tools, and
   recovery are designed. (Lessons 3 & 4.)

2. **The core is a narrow waist; capability lives at the edges.**
   Every tool you define is sent to the model on *every* API call. Tools are a
   permanent token tax. So the bar for a "core tool" is brutally high; most
   capability arrives as skills, plugins, or prerequisite-gated tools instead.
   (Lesson 6.)

---

## Curriculum

Work through these in order. Each is a standalone file you can return to.

| # | Lesson | What it teaches |
|---|--------|-----------------|
| 00 | `00-overview.md` (this file) | The goal, the two laws, how to use this course |
| 01 | `01-the-agent-loop.md` | The bounded tools-or-text loop; termination conditions; budgets & interrupts |
| 02 | `02-messages-and-roles.md` | The four roles; the alternation invariant; store-vs-send; where reasoning lives |
| 03 | `03-memory-and-persistence.md` | Three memory layers; SQLite session store; pluggable memory; cache-safe recall |
| 04 | `04-caching-and-compression.md` | Why caching is sacred; byte-stability; context compression; deferred invalidation |
| 05 | `05-self-healing-and-recovery.md` | Error classification; the resilience ladder; crash recovery; the skill curator |
| 06 | `06-model-performance.md` | The narrow waist; delegation & context hygiene; reasoning knobs; schema hygiene |
| 07 | `07-build-your-own-capstone.md` | The meta-principles checklist + a minimal reference implementation sketch |

---

## How to use this course

- **Reading to learn:** go 01 → 07. Each lesson is ~15-30 minutes and ends with
  takeaways for your own agent.
- **Verifying claims:** every code reference is `repo-relative-path:line-range`.
  Open the file at that range. If line numbers have drifted (the codebase moves
  fast), search for the quoted function/symbol name — the citations name the
  symbol, not just the line, for exactly this reason.
- **Going deeper on one path:** each lesson has a "Verify it yourself" section
  pointing at the primary files to read end-to-end.

---

## Conventions

- Code references look like `agent/conversation_loop.py:563-588` and are
  relative to the repository root (`hermes-agent/`).
- Quoted code blocks are excerpts from the real source at authoring time. They
  illustrate the point; the file is the source of truth.
- "The model" means the LLM. "The agent" means the loop + tools + state around
  it. "A turn" means one user message and all the model/tool iterations spent
  answering it.

---

## For future agents picking up this work

If you are an AI agent asked to extend, correct, or continue this course:

- **Objective:** teach transferable *principles* of agent design, using this
  repo as the reference. Keep the principle-first, code-grounded structure.
- **Accuracy over completeness:** before adding or editing a citation, open the
  cited file and confirm the symbol/line. Do not invent code. If a line range
  has moved, update it and keep citing the symbol name.
- **Do not modify repository source code** to serve these lessons. The lessons
  describe the code; they never change it. Only write inside `lessons/`.
- **Respect the two laws** in any examples you add — never suggest a pattern
  that would break prompt caching mid-conversation or bloat the core tool
  schema, except where the lesson explicitly explains the sanctioned exception
  (context compression).
- **Keep lessons self-contained** so the learner can open any one cold, but
  cross-link related lessons.

---

## Status

| File | Status | Approx. length |
|------|--------|----------------|
| 00-overview.md | done | — |
| 01-the-agent-loop.md | done | 270 lines |
| 02-messages-and-roles.md | done | 446 lines |
| 03-memory-and-persistence.md | done | 290 lines |
| 04-caching-and-compression.md | done | 282 lines |
| 05-self-healing-and-recovery.md | done | 478 lines |
| 06-model-performance.md | done | 433 lines |
| 07-build-your-own-capstone.md | done | 426 lines |

_Source of the research behind these lessons: a deep read of `agent/conversation_loop.py`,
`run_agent.py`, `hermes_state.py`, `agent/memory_*.py`, `agent/error_classifier.py`,
`agent/context_compressor.py`, `tools/delegate_tool.py`, `model_tools.py`, `toolsets.py`,
and related modules._
