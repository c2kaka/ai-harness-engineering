# Architecture

## Purpose

Briefly explain what the system does, who or what interacts with it, and the main outcome it produces.

## Bird's-Eye View

Describe the system in one short flow:

1. Where input enters
2. How it is normalized, routed, or modeled
3. Where core decisions happen
4. How results leave the system

Add a small diagram only if the flow is otherwise hard to follow.

## Code Map

List only the directories, packages, or modules that shape the architecture.

| Path | Role | Notes |
| --- | --- | --- |
| `src/...` |  |  |

## Runtime And Data Flow

Explain the main runtime path. If there are several, split by flow:

- Request handling
- Background work
- CLI execution
- Build or codegen pipeline

## Boundaries

Call out the important seams explicitly.

- Entry points:
- API boundaries:
- Infrastructure adapters:
- Internal-only modules:

## Architectural Invariants

State the rules that should remain true even as the code changes.

- Only `...` knows about `...`
- `...` depends on `...`, never the reverse
- Changes to `...` should not require touching `...`
- Persistent state is owned by `...`
- Framework-specific types stop at `...`

Include deliberate absences when useful.

## Cross-Cutting Concerns

Document only the concerns that influence many modules:

- Configuration
- Persistence
- Caching
- Auth or permissions
- Observability
- Async jobs
- Code generation
- Migrations

## How To Change The System

Give short guidance for common modifications.

- To add a new feature:
- To add a new external integration:
- To change storage or schema behavior:
- To debug production behavior:

## Related Documents

Link to deeper sources of truth:

- `README.md`
- `docs/...`
- runbooks
- design docs
