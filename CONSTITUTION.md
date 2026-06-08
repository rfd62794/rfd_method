# [Project Name] — Constitution

*Established [Date] | These rules apply to every phase, every session, every directive.*

---

## Project Identity

**Name:** [Project name]  
**Stack:** [Primary language, framework, key dependencies]  
**Repository:** [GitHub URL]  
**Purpose:** [One sentence: what this project does]

---

## Global Read-Only Files

These files are never modified by a coding agent without explicit human instruction and a new directive authorizing the change.

```
# Add files here that define the architecture and must not drift
# Examples:
# src/core/schema.py
# CONSTITUTION.md
# docs/adr/*.md
```

Violation of this list means the session stops. The agent reports the transgression. It does not continue.

---

## Branch Strategy

- `main` — stable, never broken, tagged releases only
- `dev` — active development, all agent work happens here
- Feature branches: `feature/[short-name]`

**Never force-push to main without explicit human confirmation.**  
**Device verification required before tagging any release.**

---

## Test Command

```bash
# The single command that runs the full test suite
# Examples:
# uv run pytest
# cargo test
# npm test
```

This command must pass with 0 failures before any phase begins and after any phase completes. The human runs this. Not the agent.

---

## Proof Standard

| Claim | Required proof |
|---|---|
| Tests passing | Raw test output, read by human |
| App works on device | Device screenshot, taken by human |
| Build succeeded | Terminal output of build command |
| Deployment live | URL loaded in browser |
| Module implemented | Human reads the file |

Agent summaries are not proof. Agent summaries are predictions.

---

## ADR Convention

All architectural decisions are recorded in `docs/adr/ADR-NNN.md`.  
ADRs are permanent. They are never reversed without a superseding ADR.  
No architectural decision is made without an ADR.

See `docs/adr/ADR-000-template.md` for format.

---

## State File

`docs/state/current.md` is updated as the final act of every session.  
It contains: current phase, certified floor, what is next.  
It is the first thing read at the start of every session.

---

## Naming Conventions

[Fill in your project's conventions. Examples:]
- Modules: `snake_case`
- Classes: `PascalCase`
- Tests: `test_[thing_being_tested]_[expected_behavior]`
- Directives: `[PROJECT]_Phase[N]_[ShortTitle]_Directive.md`
- ADRs: `ADR-NNN-[short-description].md`

---

## Deferred Items Registry

Items that have been explicitly deferred and must not be implemented until a directive authorizes them:

| Item | Deferred in | Reason |
|---|---|---|
| [Example: feature X] | Phase 1 | [Out of scope, not needed yet] |

---

*This document is owned by the human architect. It is never modified by a coding agent.*
