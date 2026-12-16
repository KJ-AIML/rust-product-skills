# Profile A: Rust Backend Service (Axum + MCP + Postgres / SQLite)

Use this profile for networked APIs, multi-tenant web backends, background workers, and MCP servers.

## Recommended Stack Additions

- **HTTP / MCP Surfaces (`apps/<prefix>-server`):** `axum`, `tower-http`, `rmcp` (if exposing MCP tools), `tracing` + `tracing-subscriber`.
- **Database (`crates/<prefix>-store`):**
  - Multi-tenant services: **Postgres 15+** (`sqlx` with compile-time checked queries, migrations in `crates/<prefix>-store/migrations/`).
  - Single-node / embedded services: **SQLite** (`sqlx` or `rusqlite`) isolated strictly in `L3 store`.
- **External HTTP (`crates/<prefix>-integrations`):** `reqwest` (only crate allowed to import `reqwest`).

## Multi-Tenant Postgres Rules

Apply these when the service holds data for multiple organizations/tenants:

1. **Private `TenantTx` wrapper:** `TenantTx` wraps a `sqlx::Transaction`, keeps the inner transaction private, and executes `SET LOCAL app.tenant_id = $1` upon creation. No raw pool leaks to handlers or commands.
2. **Tenant identity comes only from auth:** Derive `tenant_id` from verified JWT/session/API token claims in middleware, never from request body or path parameters.
3. **Defense-in-depth schema:** Every tenant table includes `tenant_id`, `ENABLE ROW LEVEL SECURITY`, `FORCE ROW LEVEL SECURITY`, composite foreign keys `(tenant_id, target_id)`, and unique indexes leading with `tenant_id`.
4. **Least-privilege DB roles:** Separate `migration_owner` (DDL), `app_runtime` (DML constrained by RLS), and `app_worker` (outbox/background consumer).
5. **Outbox pattern:** Commands write domain rows and outbox event rows inside the same `TenantTx`. A separate worker drains the outbox and calls `L5 integrations` with no transaction open.

## Engine & Surface Hygiene

- **Thin transport adapters:** Axum routes, MCP tool handlers, and CLI subcommands only deserialize inputs, resolve `AuthContext`, call `Engine::execute`, and map typed errors to HTTP status codes or JSON payloads.
- **Test DB guard:** Integration test helpers must parse `DATABASE_URL` with `PgConnectOptions::from_str` (never substring checks) and refuse to run against non-test databases.
- **CI gates:** Add an `xtask rls` gate that parses SQL migrations and verifies every newly created tenant table enables forced RLS (unless explicitly allowlisted with justification).

## Runtime Patterns (proven in production)

Default to these in the app shell and `L5`; each one came from a real deployment bug or review finding.

| Pattern | Rule |
| :--- | :--- |
| **Secrets as files** | Read secrets (tokens, webhook URLs) from mounted files **on every use**, so a rotation needs no restart. Trim a UTF-8 BOM and trailing `\r\n` (files written on Windows carry both). Never log a value, a URL that embeds one, or the file contents — log only the *kind* of failure. Env vars are for local dev only. |
| **Per-tenant secret isolation** | One secret source per tenant (never shared). Mount each as an *optional* volume: a tenant whose secret has not synced shows as stale; it must not keep the process — and every other tenant — from starting. |
| **Health semantics** | `/healthz` answers 200 whenever the process runs (liveness must not restart a pod because an upstream is down). Report dependent state as fields, e.g. `"store":"ok"\|"unavailable"`, so the deploy step can fail on a broken volume while liveness stays green. Upstream outages show in the UI, never as restarts. |
| **Mock the integration as a service** | Ship the external dependency's fake as its own binary (`apps/<prefix>-mock<name>`) speaking real HTTP, with chaos modes (errors, 401, throttling, slow). Demos and end-to-end tests then exercise the real `L5` client. Allow plain `http` only to loopback, never through a proxy. |
| **Outbound allowlist** | Webhook/egress targets are validated against an allowlist of host suffixes (plus loopback for tests), with redirects disabled — a tampered config cannot turn the service into an SSRF relay or leak a token to another host. |
| **Graceful shutdown** | Handle `SIGTERM`, stop accepting, drain within the orchestrator's grace period, exit 0. Rolling restarts otherwise lose in-flight work. |
| **Single writer** | Embedded SQLite state means exactly one replica: `Recreate` rollouts and a `ReadWriteOncePod` volume. Two pollers would double-post and share one database file. |
| **Exact build identity** | The binary reports its build (OCI `revision` label, version endpoint); deploys use an exact build tag, never `latest`. |
