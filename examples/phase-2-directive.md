# MyProject — Phase 2 Directive: API Layer

*June 2026 | Read fully before executing anything.*

---

> ⛔ **STOP:** Run `uv run pytest` before touching any file.
> Must report `8 passing, 0 failing, 0 skipped`.
> If count differs, stop and report — do not proceed.

---

## §0 Context

### What exists

Phase 1 is certified complete. The data layer is fully tested and working.

**Certified floor from Phase 1:** `8 passing, 0 failing, 0 skipped`

What Phase 1 built and verified:
- `src/db/manager.py` — SQLite connection manager, WAL mode, 5000ms busy_timeout, module-level singleton
- `src/db/schema.py` — Idempotent schema initialization, `migrations` table
- `tests/test_db_manager.py` — 8 tests covering connection, WAL mode, busy_timeout, CRUD, schema idempotency, and migrations table

All 8 tests were read by a human from raw `uv run pytest` terminal output before Phase 2 was authorized.

### What this phase delivers

- `src/api/router.py` — FastAPI router that mounts all API endpoints
- `src/api/handlers.py` — Request handler functions called by the router
- `tests/test_api.py` — 6 tests covering the API layer using TestClient
- `docs/state/current.md` — Updated with Phase 2 certified floor

### What is NOT in scope

- Authentication and authorization (Phase 3)
- Rate limiting (Phase 3)
- Any changes to the database layer (`src/db/manager.py`, `src/db/schema.py`)
- Any CLI tooling
- Any background tasks or scheduled jobs
- Application-level tables beyond `migrations` — those come in Phase 3 when the domain model is finalized

**Deferred items carried forward from Phase 1:**
- Application tables (deferred in Phase 1 — still deferred)
- CLI tooling (deferred in Phase 1 — still deferred)

---

## §1 Scope

| File | Status | Action |
|---|---|---|
| `src/api/__init__.py` | New | Create (empty) |
| `src/api/router.py` | New | Create |
| `src/api/handlers.py` | New | Create |
| `tests/test_api.py` | New | Create |
| `docs/state/current.md` | Modify | Update with Phase 2 certified floor |
| `src/db/manager.py` | Read-only | Do not touch |
| `src/db/schema.py` | Read-only | Do not touch |
| `tests/test_db_manager.py` | Read-only | Do not touch |
| `pyproject.toml` | Read-only | Reference for dependencies only |
| `.env.example` | Read-only | Do not touch |
| `CONSTITUTION.md` | Read-only | Do not touch |
| `README.md` | Read-only | Do not touch |

**Read-only — do not touch under any circumstances:**
```
src/db/manager.py
src/db/schema.py
tests/test_db_manager.py
pyproject.toml
.env.example
CONSTITUTION.md
README.md
```

> ⚠️ RULE: If a file is not in the scope table above, do not touch it.
> Report before fixing any bug found in a read-only file. Do not silently modify out-of-scope files.

---

## §2 Implementation

### `src/api/router.py` — New

FastAPI `APIRouter` that registers all API endpoints. This module owns the routing layer only — no business logic lives here. All handler calls delegate to `src/api/handlers.py`.

Endpoints to register:

```
GET  /health          → handlers.health_check()
GET  /schema/status   → handlers.schema_status()
```

The router is mounted into the main application in `src/main.py` (existing file, not touched in this phase). The router prefix is `/api/v1`.

> ⚠️ RULE: No business logic in the router. Router functions call handlers and return their results. Nothing else.
> ⚠️ RULE: Do not modify `src/main.py` — it is not in scope. The router must be structured so it can be imported and mounted externally.

### `src/api/handlers.py` — New

Handler functions that implement the business logic for each endpoint. Handlers call `src/db/manager.py` and `src/db/schema.py` as needed. Handlers do not open raw database connections — they use `get_connection()` from the manager module.

Functions to implement:

```
def health_check() -> dict:
    """Return {"status": "ok", "db": "connected"} if DB connection succeeds.
    Return {"status": "error", "db": "disconnected"} if it fails.
    Never raise — always return a dict."""

def schema_status() -> dict:
    """Return {"migrations_table": True} if the migrations table exists.
    Return {"migrations_table": False} if it does not.
    Never raise — always return a dict."""
```

> ⚠️ RULE: Handlers must never raise unhandled exceptions. Catch at the boundary and return a structured error dict.
> ⚠️ RULE: Do not import anything outside the standard library and the existing `src/db` modules. No new dependencies in this phase.

---

## §3 Test Anchors

| Test | File | Behaviour |
|---|---|---|
| `test_health_returns_ok` | `tests/test_api.py` | GET `/api/v1/health` returns 200 and `{"status": "ok", "db": "connected"}` |
| `test_health_db_field_present` | `tests/test_api.py` | Response JSON contains `"db"` key |
| `test_schema_status_returns_200` | `tests/test_api.py` | GET `/api/v1/schema/status` returns 200 |
| `test_schema_status_migrations_true` | `tests/test_api.py` | Response contains `{"migrations_table": True}` after schema init |
| `test_health_bad_db_returns_error` | `tests/test_api.py` | When DB path is invalid, health returns `{"status": "error", "db": "disconnected"}` — no unhandled exception |
| `test_router_prefix_correct` | `tests/test_api.py` | Endpoints are not reachable at `/health` — only at `/api/v1/health` |

**Target:** `14 passing, 0 failing, 0 skipped`

> ⚠️ RULE: Tests use FastAPI's `TestClient` with a temporary DB path. No shared state between tests.
> ⚠️ RULE: No network calls in any test. No real external API calls.
> ⚠️ RULE: The 8 Phase 1 tests must still pass. Do not modify `tests/test_db_manager.py`. If any Phase 1 test fails after your changes, stop and report — do not fix it by relaxing the assertion.

---

## §4 Completion Criteria

- [ ] `uv run pytest` reports `14 passing, 0 failing, 0 skipped` — raw output read by human
- [ ] GET `/api/v1/health` returns 200 in manual curl test
- [ ] GET `/api/v1/schema/status` returns 200 in manual curl test
- [ ] `src/api/handlers.py` read by human — no unhandled exceptions, no raw DB connections
- [ ] No files outside §1 scope table were modified — git diff shows 0 modifications to read-only files
- [ ] `docs/state/current.md` updated with `certified_floor: '14/0/0'`

**The phase is not complete because the agent said so. The phase is complete when this checklist is true and the human has read the raw terminal output.**

---

## §5 Quick Reference

| Key | Value |
|---|---|
| Pre-flight floor | `8 passing, 0 failing, 0 skipped` |
| Target floor | `14 passing, 0 failing, 0 skipped` |
| Test command | `uv run pytest` |
| New files | `src/api/__init__.py`, `src/api/router.py`, `src/api/handlers.py`, `tests/test_api.py` |
| Modified files | `docs/state/current.md` |
| Read-only files | `src/db/manager.py`, `src/db/schema.py`, `tests/test_db_manager.py`, `pyproject.toml`, `.env.example`, `CONSTITUTION.md`, `README.md` |
| Branch | `dev` |
| Deferred | Auth, rate limiting, application tables, CLI tooling, background tasks |
