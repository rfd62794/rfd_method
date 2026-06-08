# ADR-001: SQLite WAL Mode with busy_timeout as the Concurrency Model

## Status

Accepted

## Context

The application has two processes that write to the same SQLite database: the main service and the MCP server that serves tool calls to AI agents. When both are active simultaneously — the main service executing a scheduled task and the MCP server handling an incoming tool call — they race for the write lock.

SQLite's default behavior on a locked database is to immediately raise `OperationalError: database is locked`. This produces cascading errors in the message queue and requires manual service restart to recover.

Three alternatives were evaluated:

1. **WAL mode + busy_timeout** — Enable Write-Ahead Logging so readers don't block writers, and set a 5-second wait before raising on lock contention. SQLite handles serialization automatically.
2. **Single-writer queue** — Route all writes through a dedicated thread/process. Eliminates contention but adds significant complexity and a new failure mode (queue corruption).
3. **PostgreSQL** — Full concurrent database. Eliminates SQLite limitations entirely but adds an external dependency, deployment complexity, and infrastructure cost inconsistent with the project's local-first design principle.

## Decision

Use SQLite with WAL mode and `PRAGMA busy_timeout = 5000` on every new connection.

WAL mode allows concurrent readers while writes serialize via the lock. Since write operations in this system are short (milliseconds), a 5-second wait eliminates the race condition in all normal operating conditions without requiring any application-level coordination logic.

All database connections are opened through a single module (`src/db/manager.py`). The WAL mode and busy_timeout pragmas are set on connection initialization. No code outside this module opens a raw `sqlite3.connect()`.

## Consequences

**What this locks in:**
- All connections go through `src/db/manager.py`. Direct `sqlite3.connect()` calls anywhere else in the codebase are a bug.
- `busy_timeout = 5000` is the standard. Any future module that needs a different timeout must have an ADR explaining why.
- PostgreSQL migration, if ever needed, requires superseding this ADR.

**What this defers:**
- Testing the 5-second timeout under actual concurrent write load. Accepted: the timeout value is conservative and the write operations are known to be short.

**What this eliminates:**
- Single-writer queue architecture. Added complexity without sufficient benefit at current scale.
- PostgreSQL. External dependency not warranted by current requirements.

---

*ADR-001 is permanent. The SQLite + WAL + busy_timeout decision is locked until superseded.*
