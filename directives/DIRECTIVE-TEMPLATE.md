# [Project] — Phase [N] Directive: [Short Title]

*[Month Year] | Read fully before executing anything.*

---

> ⛔ **STOP:** Run `[test command]` before touching any file.
> Must report `[X] passing, 0 failing, 0 skipped`.
> If count differs, stop and report — do not proceed.

---

## §0 Context

### What exists
[Describe the current state of the codebase. What is already built and working. What the certified floor is and what it covers.]

### What this phase delivers
[List the concrete deliverables. Be specific. "Add X to Y" not "improve the system."]

### What is NOT in scope
[Name explicitly what this phase does not deliver. Deferred items must be named — otherwise the agent will attempt them.]

---

## §1 Scope

| File | Status | Action |
|---|---|---|
| `path/to/new_file.py` | New | Create |
| `path/to/existing.py` | Modify | Add function X |
| `path/to/config.yaml` | Read-only | Reference only |

**Read-only — do not touch:**
```
list/every/read-only/file.py
here/and/here.py
```

> ⚠️ RULE: If a file is not in the scope table above, do not touch it.
> Report before fixing any bug found in a read-only file.
> Do not silently modify out-of-scope files.

---

## §2 Implementation

### `path/to/new_file.py` — New

[Describe what this file must contain. Include function signatures, class names, expected behavior. Do not write the implementation — describe what it should do.]

```python
# Signatures and interfaces only — not implementation
def function_name(param: str) -> dict:
    """What this function does and what it returns."""
    ...
```

> ⚠️ RULE: [Any critical constraint on this file. E.g., "Must not import any module that triggers a network call."]

### `path/to/existing.py` — Modify

[Describe exactly what changes. What is being added, what is staying the same. If there is a specific location for the change, name it.]

> ⚠️ RULE: [Any constraint. E.g., "Do not refactor existing functions. Only add the new function."]

---

## §3 Test Anchors

| Test | File | Behaviour |
|---|---|---|
| `test_new_function_returns_dict` | `tests/test_new_file.py` | Returns dict with keys `a`, `b` on valid input |
| `test_new_function_raises_on_empty` | `tests/test_new_file.py` | Raises `ValueError` when input is empty string |
| `test_existing_not_broken` | `tests/test_existing.py` | All existing tests still pass |

**Target:** `[X+N] passing, 0 failing, 0 skipped`

> ⚠️ RULE: Mock all external calls. No network in tests. No real API calls during test suite.
> ⚠️ RULE: Never relax an assertion to make a test pass. Fix the code.

---

## §4 Completion Criteria

- [ ] `[test command]` reports `[X+N] passing, 0 failing, 0 skipped` — raw output read by human
- [ ] [Specific behavior verified manually — e.g., "endpoint returns 200 on curl"]
- [ ] No files outside §1 scope table were modified
- [ ] `docs/state/current.md` updated with new certified floor
- [ ] [Any deployment or integration step required]

**The phase is not complete because the agent said so. The phase is complete when this checklist is true and the human has read the raw terminal output.**

---

## §5 Quick Reference

| Key | Value |
|---|---|
| Pre-flight floor | `[X] passing, 0 failing, 0 skipped` |
| Target floor | `[X+N] passing, 0 failing, 0 skipped` |
| Test command | `[e.g., uv run pytest / cargo test]` |
| New files | `[list]` |
| Modified files | `[list]` |
| Read-only files | `[list]` |
| Branch | `dev` |
| Deferred | `[anything explicitly not in scope]` |
