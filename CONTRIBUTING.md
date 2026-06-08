# Contributing to RFD Method

RFD Method is an open-source methodology. Contributions are welcome. This file defines what that means in practice.

---

## What Contributions Are Welcome

- **New examples** — Additional Phase 1 directives in other languages, frameworks, or project types (Rust/cargo test, Node/Jest, Go/testing, mobile, etc.). Examples are the highest-value contribution: they show the methodology in context, not in the abstract.
- **New concept docs** — Standalone explanations of specific patterns: the deferred items registry, state file maintenance, multi-agent coordination, content repo adaptations, etc.
- **Corrections to existing templates** — Typos, unclear phrasing, broken formatting. Open an issue first if the correction changes meaning.
- **Translations** — Translations of the core templates into other languages. Keep the structure identical; only translate prose.

---

## What Contributions Are Not Welcome

- **Code, scripts, or tooling** — This is a Markdown methodology repo. There is no implementation layer and there will not be one here. CLIs, validators, generators, and automation belong in separate projects.
- **Breaking changes to existing template structure** — The §0–§5 directive structure, the ADR format, the CONSTITUTION template, and the state file format are stable. Changes that break existing users' setups will not be merged.
- **Opinionated process changes without prior discussion** — If you think a core concept is wrong, open an issue and make the argument. Do not open a PR that rewrites the methodology without a prior discussion.
- **Additions that remove or weaken the verification layer** — The stop rule, proof standard, and read-only file concept are non-negotiable. Any PR that softens these — makes them optional, hedges them, or removes them — will be closed.

---

## How to Propose a Change

1. Open an issue using the [Directive Request](.github/ISSUE_TEMPLATE/directive-request.md) template, or a plain issue if that template doesn't fit.
2. Describe what is missing and why it matters. Specific is better than general.
3. Wait for a response before writing anything. This avoids wasted effort on changes that won't be merged.

For corrections (typos, formatting), you may skip the issue and go straight to a PR. For anything that changes meaning or adds content, discuss first.

---

## How to Submit

1. Fork the repository.
2. Create a branch: `feature/[short-name]` (e.g., `feature/rust-phase-1-example`, `feature/stop-rules-concept-doc`).
3. Make your changes. Each PR should be a single coherent addition — one example, one concept doc, one correction.
4. Open a PR against `main` with a clear description of what you added and why.

---

## The Review Standard

Changes must be coherent with the existing methodology. Read `README.md` and `CONSTITUTION.md` before writing anything. The existing examples set the bar for tone, specificity, and completeness.

Specifically:
- New examples must be complete and usable — not skeletons. If you are writing a Phase 1 directive example, it must be as complete as `examples/phase-1-directive.md`.
- New concept docs must be self-contained. Someone should be able to read only that file and understand the concept without cross-referencing three other documents.
- All content must be internally consistent with the existing methodology. If your contribution requires explaining why a concept in `README.md` is wrong, open an issue instead.

The verification-first philosophy is not up for debate in a PR. If you disagree with it, the issue tracker is the right place for that conversation.

---

## AI-Generated Contributions

Welcome, with the same standard as everything else. The human contributor is responsible for the content — not the model. If the content is wrong, the contributor is wrong. Mention the model used in the PR description.

---

*The methodology is the contribution. The templates are the delivery mechanism.*
