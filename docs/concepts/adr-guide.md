# ADR Guide

*A practical guide to Architecture Decision Records in the RFD Method. Template: `docs/adr/ADR-000-template.md`.*

---

## What an ADR Is

An Architecture Decision Record is a permanent record of an architectural decision: what was decided, why it was decided, and what it locks in going forward.

ADRs answer a specific question that gets asked constantly in long-running projects: "Why is it done this way?" An ADR gives a complete, dated, permanent answer to that question. It records the context at the time of the decision — what alternatives were evaluated, what forces were in play, what was explicitly rejected and why. That context disappears fast. Decisions made with clear reasoning in Phase 2 look arbitrary by Phase 10 if the reasoning isn't recorded.

An ADR does not have to be long. It has to be complete. The three required sections — Context, Decision, Consequences — cover what you need to know to understand and respect the decision later.

---

## When to Write One

Write an ADR for any decision that constrains future implementation. If the decision you're making today means that something tomorrow must be done a specific way or cannot be done at all, it is an ADR.

**Decisions that are always ADRs:**

- **Database choice** — SQLite vs PostgreSQL vs Redis. Once the schema and query patterns are built around a database, switching is a major undertaking. Write the ADR.
- **Module boundaries** — Which layer owns which responsibility. If you decide that all DB connections go through a single module, that is an architectural constraint. Everything that violates it is a bug. Write the ADR.
- **API design** — REST vs GraphQL, versioning strategy, authentication mechanism. These constrain clients, integrations, and the agent's choices in every future phase.
- **Concurrency model** — Threading, async, process isolation. Once code is written against one model, changing it is not a local edit.
- **Deployment target** — Local-first vs cloud-hosted vs containerized. Constrains infrastructure choices in every phase that follows.
- **Dependency policy** — If you decide the project has no external network dependencies at runtime, that is an architectural constraint. Any future package that makes network calls violates it. Write the ADR.

**The repeat-decision signal:** If you find yourself making the same architectural decision a second time — in a conversation, in a directive, in a code review — the first time should have been an ADR. Write it now, dated when the original decision was made.

---

## When NOT to Write One

Do not write ADRs for implementation details that do not constrain other parts of the system.

**Not ADRs:**

- Variable names
- Code formatting and style
- The internal algorithm inside a single function (unless it has external contract implications)
- Test helper utilities
- Comment style
- File organization within a module that has already been architecturally decided

The test: if this decision could be changed tomorrow without touching an ADR, it is not an ADR. If changing it would require revisiting an ADR, it is part of that ADR's constraints — not a new ADR.

---

## The Permanence Rule

ADRs are never reversed without a superseding ADR. This is not a guideline — it is the rule that makes ADRs useful.

An ADR that can be quietly ignored is just a document. An ADR that must be explicitly superseded before the architecture can change is a constraint. The permanence rule is what gives ADRs authority.

**Implications:**

- An agent cannot reverse an ADR. Not in code, not in comments, not by writing a new module that contradicts it. If the agent's implementation would violate an ADR, the agent stops and reports. See `AGENTS.md`.
- A directive cannot contradict an ADR without explicitly superseding it. If a directive tells the agent to do something that an ADR prohibits, the directive is wrong. The ADR wins. The agent stops and reports the conflict.
- A new team member cannot override an ADR because they disagree with it. They can propose a superseding ADR, make their argument, and wait for a decision. Until then, the ADR stands.

---

## The Superseding Pattern

When a decision changes, write a new ADR that supersedes the old one. Do not modify the old ADR.

The new ADR's status field looks like:

```
## Status

Accepted — Supersedes ADR-002
```

The old ADR's status field is updated to:

```
## Status

Superseded by ADR-007
```

Both ADRs remain in the repository. The old one is not deleted, moved, or hidden. The full history of the decision — why it was originally made, what changed, and why it changed — is readable in sequence.

The superseding ADR must contain the full context for why the decision changed. "We switched to PostgreSQL" is not sufficient. "We switched to PostgreSQL because the concurrent write load exceeded SQLite's serialization capacity at N concurrent users, and we evaluated the migration cost as acceptable given the deployment timeline" is an ADR.

---

## Numbering

ADRs are numbered sequentially, zero-padded to three digits.

- `ADR-000-template.md` — The format template. Not a real decision.
- `ADR-001-[short-description].md` — The first real architectural decision.
- `ADR-002-[short-description].md` — The second.

The short description in the filename should be a noun phrase that identifies the decision at a glance: `sqlite-wal-concurrency`, `rest-api-versioning`, `local-first-deployment`. Not `database` (too vague). Not `we-chose-sqlite-over-postgres-because-of-local-first-requirements` (too long for a filename).

---

## Should This Be an ADR? — Decision Tree

```
Does this decision constrain how other parts of the system must be built?
├── Yes → Will violating this decision require changing other files?
│         ├── Yes → ADR
│         └── No  → Probably not an ADR (local implementation detail)
└── No  → Is this decision likely to be questioned or re-made later?
          ├── Yes → ADR (record the reasoning, prevent re-litigation)
          └── No  → Not an ADR
```

When uncertain, write the ADR. The cost of an unnecessary ADR is low. The cost of a missing ADR — relitigating a decision that was already made, having an agent violate a constraint that was never written down, or having a new phase break something because the architectural rule was implicit — is high.

---

## Real Examples

**ADR-worthy decisions:**

- "All database connections go through `src/db/manager.py`. Direct `sqlite3.connect()` calls anywhere else are a bug." — Constrains every module that touches the database.
- "The API is versioned at the URL path level (`/api/v1/`). The version is never a header." — Constrains every endpoint, every client, every future version.
- "This project has no runtime network dependencies. All data is local. Any package that makes network calls at runtime is prohibited." — Constrains every future dependency decision.
- "Authentication uses JWTs issued by the service itself. No third-party auth provider." — Constrains auth implementation in every future phase that adds protected routes.
- "The frontend communicates with the backend only through the REST API. No direct database access from frontend code." — Constrains module boundaries for the lifetime of the project.

**Not ADR-worthy:**

- Using `snake_case` for variable names — naming convention, not architecture.
- Choosing `pytest` over `unittest` — tooling choice that can be changed by swapping one for the other without architectural consequence.
- Deciding to put utility functions in `src/utils.py` — file organization within an already-decided module structure.
- Choosing a specific error message format for a single endpoint — implementation detail.
- Using list comprehensions over explicit loops — style.

---

## Common Mistakes

**Writing ADRs after the fact as documentation.** This is fine, and often necessary when ADRs are introduced to an existing project. Date them correctly — use the date the decision was made, not the date the ADR was written. Include a note if the exact context is reconstructed from memory. An after-the-fact ADR is better than no ADR.

**Writing ADRs for decisions that aren't architectural.** An ADR for "we use 4-space indentation" is noise. It dilutes the authority of real ADRs by surrounding them with trivial ones. Reserve ADRs for decisions that actually constrain the architecture.

**Letting agents make architectural decisions without an ADR.** Agents make local decisions constantly — which function to call, how to structure a loop, what to name a variable. Those are fine. But when an agent proposes a new module boundary, a new dependency, or a new data model, that is an architectural decision. It requires an ADR before it gets implemented. If an agent implements something architecturally significant without an ADR, the implementation may be fine — but the decision is unrecorded and unprotected. It can be reversed, contradicted, or forgotten without consequence. Write the ADR.

**Treating ADRs as suggestions.** An ADR with an expiration date based on whether the agent followed it is not an ADR. If the constraint in the ADR is real, enforce it. If the constraint is not worth enforcing, the ADR should not have been written.
