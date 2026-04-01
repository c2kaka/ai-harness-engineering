---
name: retrofitting-architecture-md
description: Use when an existing repository needs an ARCHITECTURE.md and the codebase already has modules, runtime flows, boundaries, or invariants that must be discovered from code and docs instead of invented.
---

# Retrofitting ARCHITECTURE.md For Existing Repos

## Overview

Use this skill when a project already exists and you need to write `ARCHITECTURE.md` from repository evidence.

Core principle: architecture docs are a stable map of the system's shape, boundaries, and invariants. They should explain how the codebase is organized and why it is split that way, not narrate every implementation detail.

## When to Use

- The repo has meaningful code, but no architecture document or only stale notes
- New contributors can find files but cannot explain the system's main flows or ownership boundaries
- Important invariants live only in maintainers' heads
- You need a durable overview before refactors, onboarding, or agent-driven changes

Do not use this skill for a tiny scaffold with one obvious module, or when a project is still so fluid that any architecture writeup would be fiction.

## Output Standard

The generated `ARCHITECTURE.md` should usually stay within 120-250 lines and answer these questions quickly:

| Section | What it should clarify |
| --- | --- |
| Purpose | What the system does and which problem it solves |
| Bird's-eye view | The highest-level pipeline, layers, or request/data flow |
| Code map | Which top-level directories or packages matter and why |
| Boundaries | Which modules are API boundaries, adapters, entry points, or infrastructure seams |
| Invariants | What must stay true, including deliberate absences |
| Cross-cutting concerns | Config, persistence, background jobs, caching, auth, observability, codegen, etc. |
| Change guide | Where to start when modifying common kinds of behavior |

If the repository is complex, prefer links to deeper docs over embedding long subsystem essays inline.

## Writing Heuristics From Good Architecture Docs

- Start from the outside in: system purpose first, internal crates/modules second.
- Prefer "what depends on what, and why" over file-by-file paraphrase.
- Call out architectural invariants explicitly.
  These are the most valuable lines in the document.
- Document important things that are absent on purpose.
  Example: "Only the server layer knows about HTTP."
- Separate stable concepts from replaceable mechanics.
- Use repository vocabulary, not invented framework jargon.
- Write for readers who need to build a mental model fast.

## Process

1. Read evidence before drafting:
   - root `README`
   - package/workspace manifests
   - top-level source directories
   - docs for deployment, design, or internals
   - tests that reveal system seams
2. Identify the smallest useful system model:
   - main runtime(s)
   - request/event/data flow
   - primary state stores
   - external integrations
3. Build a code map:
   - top-level packages/directories
   - entry points
   - modules that form boundaries
   - modules that should stay internal
4. Extract invariants:
   - ownership rules
   - layering rules
   - serialization or IO boundaries
   - sync vs async rules
   - state and caching assumptions
   - "this layer must not know about X" constraints
5. Write the doc around stable ideas, then link to volatile details elsewhere.

## Recommended Structure

Start from [template.md](template.md) and keep only sections supported by repo evidence.

## Writing Rules

- Describe the architecture that exists today, not the one you wish existed.
- Prefer one short paragraph per section before adding bullets.
- Name entry points and boundaries concretely with repo paths.
- When a section feels like API reference or runbook material, link out instead of expanding.
- If you are unsure, label uncertainty instead of filling gaps with plausible guesses.
- Avoid org-chart prose like "module A handles business logic" unless you also explain its boundary and dependencies.

## Signals Worth Capturing

| Signal | Why it matters |
| --- | --- |
| A module is the only place that touches the network, DB, or filesystem | Clear boundary for future changes |
| A subsystem exposes plain data structures and hides framework details | Useful API boundary |
| A change in one area should not invalidate another | Strong invariant |
| Generated code, migrations, or schemas shape the codebase | Cross-cutting concern |
| There is a standard path for adding a feature | Valuable maintenance guidance |

## Common Mistakes

| Mistake | Better approach |
| --- | --- |
| Dumping a directory tree | Explain the role and dependency shape of important areas |
| Rewriting the README | Focus on internals and change-oriented understanding |
| Explaining every class or function | Stay at the module, flow, and invariant level |
| Inventing layered architecture that the code does not follow | Document the real seams, even if messy |
| Hiding uncertainty | Mark unknowns and point to the files that need confirmation |

## Red Flags

- The document reads like generated source summaries
- A reader still cannot answer "where does a request start and end?"
- Boundaries are implied but never named
- There are no invariants, only component descriptions
- Every section could apply to any project using the same framework

## Template Notes

Use the template as a drafting aid, not a checklist to fill mechanically. Delete sections that are unsupported or irrelevant.
