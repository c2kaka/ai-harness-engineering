---
name: retrofitting-agents-md
description: Use when an existing repository needs a concise AGENTS.md and the codebase already has history, docs, scripts, or conventions that agents must discover and map instead of inventing.
---

# Retrofitting AGENTS.md For Existing Repos

## Overview

Use this skill when the repository is not greenfield and you need to generate an `AGENTS.md` instruction file from what already exists.

Core principle: `AGENTS.md` is a map, not an encyclopedia. It should help an agent find the real sources of truth in the repo, not duplicate every rule inline.

## When to Use

- The repo has code, docs, scripts, or CI history, but no usable `AGENTS.md`
- The current instruction file is too long, stale, or mixes policy with deep reference material
- Agents need a fast repo map: quick start, important directories, docs index, workflows, and guardrails
- You are onboarding an inherited or legacy project and need to capture working agreements without rewriting the whole documentation system

Do not use this skill for a brand-new scaffold with no meaningful repo history yet. In that case, start with a lightweight bootstrap instruction file instead.

## Output Standard

The generated `AGENTS.md` should usually stay around 80-150 lines and include only high-signal guidance:

| Section | Include |
| --- | --- |
| Repo summary | What this repo is for and which surfaces it contains |
| Quick start | The minimum commands needed to install, test, and validate |
| Working agreement | Safety, testing, branch/worktree, release, scratch-space rules |
| Directory layout | Short map of top-level folders |
| Repo surfaces | Which subsystems may be affected by changes |
| Task-specific guidance | Only the conventions that repeatedly affect agent decisions |
| Reference pointers | Links to deeper docs instead of copying them inline |

## Process

1. Read the repo before writing anything: root docs, templates, package/build files, CI config, and the main source tree.
2. Identify stable facts the agent will need often:
   - what the product/repo does
   - how to run tests and validation
   - where architecture, plans, specs, and design docs live
   - what must never be changed casually
3. Separate map content from reference content:
   - keep the navigation layer in `AGENTS.md`
   - move deep explanations to `docs/`, `README`, runbooks, or reference files
4. Prefer repo-specific constraints over generic agent advice.
5. End with links or paths to the deeper sources of truth.

## Writing Rules

- Describe the current repo, not an imagined ideal repo.
- Prefer concrete paths, commands, and ownership boundaries.
- Keep instructions durable. Avoid transient issue numbers, one-off incidents, or temporary branch names.
- If a convention is enforced mechanically elsewhere, mention the rule briefly and point to the enforcement surface.
- If documentation is missing, say what is unknown instead of making it up.

## Template

Start from [template.md](template.md) and adapt only the sections supported by repository evidence.

## Common Mistakes

| Mistake | Better approach |
| --- | --- |
| Turning `AGENTS.md` into a full handbook | Keep it short and point to deeper docs |
| Copying the README verbatim | Extract only agent-relevant operating guidance |
| Inventing conventions from thin air | Only document conventions supported by repo evidence |
| Listing every directory | Include only directories that change agent behavior |
| Writing generic safety advice | Capture repo-specific footguns and validation commands |

## Red Flags

- The file cannot be skimmed in under two minutes
- Most lines are generic and could apply to any repo
- It repeats long design or architecture documents inline
- It does not tell the agent where deeper facts live
- It describes how the repo should work instead of how it currently works
