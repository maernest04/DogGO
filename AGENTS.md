# DogGO agent guide

## Working agreements

- **Never run Git commands in the terminal.** You may provide commands for the user to run.
- State assumptions before implementing. If the request has materially different
  interpretations, explain the tradeoffs, recommend the simplest option and ask
  for clarification before making the affected change.
- For multi-step work, give a brief plan and a verification check for each step.
  Respect planning-only requests.
- Keep changes focused on the request. Match local conventions, avoid duplication
  and speculative abstractions, and remove only unused code your edits introduced.
  Mention unrelated findings separately.
- Reproduce bugs with a failing test first. Cover invalid inputs and important
  failure paths. For refactors, compare test results before and after.
- Report what changed, which checks ran and what remains unverified. Distinguish
  mock-mode results from live integration tests.

## Project map

DogGO monitors scheduled jobs at doggo.ink. Clients push heartbeats. If a job
misses its deadline, DogGO alerts the owner. The original WatchEmGo name
remains in the Go module and service names.

| Location | Responsibility |
| --- | --- |
| [backend_go/main.go](backend_go/main.go) | Go 1.27 HTTP API (`watchemgo`), ServeMux routes, OAuth via Goth, recovery and startup migrations |
| [backend_go/handlers](backend_go/handlers) | Heartbeat intake, monitor management and integrations |
| [backend_go/cmd/stalechecker](backend_go/cmd/stalechecker) | Detect overdue monitors and enqueue alerts |
| [backend_go/cmd/alertworker](backend_go/cmd/alertworker) | Deliver queued email, Discord and Slack notifications |
| [backend_go/db](backend_go/db) | Shared PostgreSQL database, migrations, queries and generated sqlc code |
| [frontend/src](frontend/src) | React dashboard, public pages and API client |
| [nginx](nginx) | OpenResty reverse proxy, frontend delivery and Redis-backed heartbeat rate limiting |

For CLI work, read the [CLI architecture and phase checks](docs/architecture/cli.md).
Check the implementation before describing proposed commands or routes as available.

## Local setup and verification

Use [docs/development.md](docs/development.md) for setup, commands and CI gates.
Run its [verification checklist](docs/development.md#verification-checklist)
after code changes. Run backend checks from `backend_go/` and frontend checks
from `frontend/`. Report any check that could not run and why.

- Use the repository-root [.env.example](.env.example) as the template for
  local `.env`. Keep secrets out of source, output and logs. Never hardcode
  fallback credentials. Check `SESSION_SECRET`, `POSTGRES_PASSWORD`, the API's
  `RECOVERY_MIN_GAP` and nginx's `REDIS_URL` and `RATE_LIMIT` when debugging startup.
- **Database tests truncate tables.** Only set `DATABASE_URL` for tests to an
  isolated throwaway database. Use `-p 1` for the database suite. Without a URL,
  database tests can skip. A configured but unreachable database must fail.
- Run one API instance per database. Recovery holds a PostgreSQL advisory lock
  on a dedicated connection. A second instance fails with `recovery.ErrAnotherOwner`.

## Project conventions

- Use [the glossary](GLOSSARY.md) and check [architecture decisions](docs/adr/)
  before changing domain behavior. PostgreSQL owns the
  [liveness calculations](docs/adr/0001-liveness-rules-in-postgres.md).
- Edit migrations and SQL queries at their source. Run `sqlc generate` from
  `backend_go/` for query changes. Never hand-edit `backend_go/db/sqlc/`.
- Derive the owner from the authenticated request and enforce ownership in SQL.
  Keep browser CSRF checks and per-monitor heartbeat credentials separate.
- Keep [production nginx](nginx/nginx.conf) and [local nginx](nginx/nginx.local.conf)
  in sync. Check [Compose](docker-compose.yml) and the
  [deployment workflow](.github/workflows/utilities.yml) together when changing
  containers, environment variables or deployment.

## Shared references

Read the relevant project notes directly when working in these areas.

- [Architecture](.claude/rules/architecture.md) and [API design](docs/api-design.md)
  cover routing, authentication, data flow, integrations and deployment.
- [Known pitfalls](.claude/rules/gotchas.md) covers migrations, transactions,
  sessions, frontend rendering, nginx and CI.
- [Review process](.claude/rules/review-process.md) describes the interactive
  architecture, code quality, testing and performance review workflow.
- [Documentation rules](.claude/rules/documentation.md) identify which references
  to update when behavior, schema, architecture or build steps change. Keep
  shared details in those references and both root guides concise.
