# MyProject — Phase 1 Directive: Core Data Layer

*June 2026 | Read fully before executing anything.*

---

> ⛔ **STOP:** This is a new repository. No existing test floor.
> Run `uv run pytest` and confirm it exits with no tests collected.
> Report the output before writing any code.

---

## §0 Context

### What exists
Empty repository. `pyproject.toml` and `.env.example` are present. No source files, no tests. This is Phase 1.

### What this phase delivers
- `src/db/manager.py` — SQLite connection manager with WAL mode and busy_timeout
- `src/db/schema.py` — Schema initialization (creates all tables)
- `tests/test_db_manager.py` — 8 tests covering connection, WAL mode, and basic CRUD
- `docs/state/current.md` — Updated with Phase 1 certified floor

### What is NOT in scope
- API layer (Phase 2)
- Authentication (Phase 3)
- Any external API calls
- Any CLI tooling

---

## §1 Scope

| File | Status | Action |
|---|---|---|
| `src/db/manager.py` | New | Create |
| `src/db/schema.py` | New | Create |
| `src/__init__.py` | New | Create (empty) |
| `src/db/__init__.py` | New | Create (empty) |
| `tests/__init__.py` | New | Create (empty) |
| `tests/test_db_manager.py` | New | Create |
| `docs/state/current.md` | New | Create |
| `pyproject.toml` | Read-only | Reference for dependencies only |
| `.env.example` | Read-only | Do not touch |

**Read-only — do not touch:**
```
pyproject.toml
.env.example
CONSTITUTION.md
README.md
```

> ⚠️ RULE: If a file is not in the scope table above, do not touch it.
> Report before fixing any bug found in a read-only file.

---

## §2 Implementation

### `src/db/manager.py` — New

SQLite connection manager. Single shared connection, WAL mode, 5000ms busy_timeout.

```python
DB_PATH: Path  # resolved relative to project root, configurable via env
_conn: sqlite3.Connection | None  # module-level singleton

def get_connection() -> sqlite3.Connection:
    """Return shared connection. Initialize if not open."""

def exec(sql: str, params: tuple = (), commit: bool = False) -> sqlite3.Cursor:
    """Execute SQL with optional commit. Returns cursor."""

def close() -> None:
    """Close the shared connection."""
```

> ⚠️ RULE: WAL mode and busy_timeout must be set on every new connection via PRAGMA.
> Do not create connections outside this module.

### `src/db/schema.py` — New

Schema initialization. Idempotent — safe to run on an existing database.

```python
def initialize_schema() -> None:
    """Create all tables if they don't exist. Idempotent."""
```

Include at minimum: a `migrations` table tracking schema version. No application tables yet — those come in later phases.

> ⚠️ RULE: All CREATE statements must use `CREATE TABLE IF NOT EXISTS`.

---

## §3 Test Anchors

| Test | File | Behaviour |
|---|---|---|
| `test_connection_opens` | `tests/test_db_manager.py` | `get_connection()` returns a `sqlite3.Connection` |
| `test_wal_mode_set` | `tests/test_db_manager.py` | `PRAGMA journal_mode` returns `wal` |
| `test_busy_timeout_set` | `tests/test_db_manager.py` | `PRAGMA busy_timeout` returns `5000` |
| `test_exec_insert_and_select` | `tests/test_db_manager.py` | Insert a row, select it back, values match |
| `test_exec_with_commit` | `tests/test_db_manager.py` | Committed row persists after new connection |
| `test_schema_initializes` | `tests/test_db_manager.py` | `initialize_schema()` runs without error |
| `test_schema_idempotent` | `tests/test_db_manager.py` | Calling `initialize_schema()` twice does not raise |
| `test_migrations_table_exists` | `tests/test_db_manager.py` | `migrations` table present after `initialize_schema()` |

**Target:** `8 passing, 0 failing, 0 skipped`

> ⚠️ RULE: Tests use a temp directory for the DB path. No shared state between tests.
> ⚠️ RULE: No network calls in any test. No external API calls.

---

## §4 Completion Criteria

- [ ] `uv run pytest` reports `8 passing, 0 failing, 0 skipped` — raw output read by human
- [ ] WAL mode confirmed: `PRAGMA journal_mode;` returns `wal` in manual check
- [ ] `src/db/manager.py` read by human — connection singleton, WAL, busy_timeout all present
- [ ] No files outside §1 scope table were modified
- [ ] `docs/state/current.md` updated with `certified_floor: '8/0/0'`

**The phase is not complete because the agent said so. The phase is complete when this checklist is true.**

---

## §5 Quick Reference

| Key | Value |
|---|---|
| Pre-flight floor | `0 passing, 0 failing, 0 skipped` (new repo) |
| Target floor | `8 passing, 0 failing, 0 skipped` |
| Test command | `uv run pytest` |
| New files | `src/db/manager.py`, `src/db/schema.py`, `tests/test_db_manager.py` |
| Read-only files | `pyproject.toml`, `.env.example`, `CONSTITUTION.md`, `README.md` |
| Branch | `dev` |
| Deferred | API layer, auth, CLI, application tables |
