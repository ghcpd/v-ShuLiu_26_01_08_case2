# Team Reminder Service — Roadmap

**Status:** Living plan for the next phase (stable, incremental improvements for a small contributor team)

---

## Background & why a roadmap is needed ✅

The repository is an actively used internal service that grew organically from a simple script. The snapshot shows a working FastAPI app with in-memory repositories, duplicated logic, inconsistent error/response shapes, minimal health checks, and TODOs for a scheduler and persistence. With a small contributor pool and limited resources, a focused roadmap will:

- Reduce accidental breakage by prioritizing stability and consistency.
- Provide clear, parallelizable milestones so contributors can work independently without blocking each other.
- Make the project maintainable and safer to evolve (e.g., add DB, scheduling, channels) without a large up-front redesign.

---

## Phases & milestones (3 phases, focused and incremental) 🛠️

### Phase 1 — Stability & codebase hygiene (Immediate, low effort)
Goals:
- Introduce baseline quality controls (tests, simple CI, linting/formatting).
- Standardize API behavior (use `response_model` and `ErrorResponse` consistently; consistent status codes).
- Strengthen health checks to include DB/queue readiness stubs.
- Add lightweight contributor docs (CONTRIBUTING.md, developer setup, and small ADRs for important decisions).

Why first: gives safety net for future changes and reduces friction for contributors.

Suggested deliverables:
- Minimal test suite covering critical endpoints and repo behavior.
- GitHub Actions workflow: test + lint on PRs.
- Lint config (black, ruff/mypy or similar) and pre-commit hooks.
- Small PRs to normalize error responses and remove local duplications.

Success criteria:
- Tests run on PRs and key endpoints have coverage.
- No un-reviewed direct changes to error shapes.

---

### Phase 2 — Reliable scheduling & delivery (Medium effort)
Goals:
- Introduce a pluggable scheduling / background worker (e.g., simple APScheduler for cron-like behavior or a light task queue like RQ/Redis-backed job runner), and a `Repository` abstraction so persistence can be swapped.
- Implement idempotent send flows, retry policy, and standardized delivery result models.
- Replace in-memory store with a basic DB adapter (SQLite for quick wins; allow Postgres later) behind an interface.
- Add simple metrics and logs for sends (counts, success/failures) and a basic dashboard/health endpoints.

Why second: dependencies on stable API and repo abstractions; this phase materially improves correctness and reliability for active users.

Suggested deliverables:
- `repositories` interface + SQLite migration and adapter.
- Background worker process and example task that executes scheduled reminders.
- Delivery adapter pattern for notification channels (email adapter first) with retry/backoff.
- Health endpoint includes DB and worker status.

Success criteria:
- Scheduled reminders are executed by a worker in a reproducible way.
- Delivery attempts are recorded and observable.

---

### Phase 3 — Incremental advanced capabilities (Lower priority, as resources permit)
Goals:
- Add richer channels and templating (Slack, templated email), configuration per-team, and basic multi-tenancy support if needed.
- Improve observability (metrics exporter, alert rules), and implement SLAs or SLO targets for critical flows.
- Consider message delivery via external SaaS providers when it reduces ops burden.

Why third: higher maintenance surface and design decisions required (templating, tenancy); wait until the system is stable and well-tested.

Suggested deliverables:
- Channel adapters and templates.
- Optional multi-tenancy scoped by `team_id` where justified.
- Monitoring (Prometheus, logs) and playbook for common incidents.

Success criteria:
- New channels are behind feature flags/config and have end-to-end tests.

---

## Collaboration & parallel work strategy 🤝

- Ownership lanes: split work into API/contract, storage, scheduler/worker, and delivery/channel adapters.
  - API/contract: standardize response models, endpoints, and docs (Phase 1). Small PRs here unlock many others.
  - Storage: implement repository interface and DB adapter (Phase 1 → Phase 2). This is a well-contained area where one contributor can focus.
  - Scheduler/Worker: build and test background execution (Phase 2). Depends on stable repo interface.
  - Delivery adapters: can be developed independently (Phase 2/3) against adapter interface stubs.

- Parallelism: while Phase 1 tests/CI are rolled out, contributors can implement adapter interfaces and small DB migrations in parallel; real scheduling work should wait for the repository abstraction to land.

- Communication: use small ADRs for decisions (DB choice, scheduler technology, multi-tenancy). Link issues to milestones so contributors can pick low-risk tasks.

---

## Key uncertainties & decision points ⚠️

- Persistence choice: SQLite (easy for small deployments) vs. Postgres (better for scale and migrations). Recommendation: start with SQLite + clear path to Postgres.
- Scheduling model: embedded scheduler (APScheduler) vs. external queue system (Redis/RQ or Celery). Recommendation: start with a simple worker + queue and keep scheduling pluggable.
- Multi-tenancy: whether to add `team_id` and enforce tenancy boundaries now (adds complexity). Recommendation: defer until there is clear user need.
- External providers: whether to rely on third-party notification providers (e.g., SendGrid, Twilio) vs. in-house adapters. Using providers can reduce ops cost but introduces vendor lock-in.

Document these uncertainties as short ADRs and set criteria for decisions (usage, cost, complexity thresholds).

---

## Out of scope / Not now ❌

- Full multi-tenant billing, complex role-based access, or a heavy web UI — these significantly increase maintenance and are not needed for the current internal use case.
- Support for every possible channel (e.g., advanced SMS routing, enterprise chat integrations) immediately — add channels via adapters after Phase 2.
- Large architectural rewrites (rewrite in another framework) — unnecessary now and risky with a small team.

Justification: prioritize pragmatic, incremental improvements that reduce risk and make contributions safe and easy.

---

## Quick first tasks (good first issues) 🟢

1. Add basic unit tests for `users` endpoints and `InMemoryUserRepository` and add GitHub Actions to run tests.
2. Normalize error responses to `ErrorResponse` shape and add a small test verifying consistent status codes across endpoints.
3. Add a `Repository` interface for reminders and a small SQLite adapter (migration: create reminders table).

---

> This is a living document — keep it short, actionable, and review every 4–6 weeks when usage or team constraints change.

---

*Prepared to help convert any section into issues, PR templates, or ADRs — say which part you'd like next.*
