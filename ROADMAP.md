# Team Reminder Service — Roadmap

> Concise, high-level roadmap focused on making collaboration and future development structured and sustainable.

## Background — why a roadmap now ✅

- The repository shows evidence of organic growth: multiple endpoints and models were added over time, some logic is duplicated (e.g., scheduling logic in routes and services) and a number of TODOs indicate unfinished integrations (database, scheduler).  
- The service is in active use by a small internal team but lacks engineering hygiene that helps safe collaboration: no test suite / CI, inconsistent API responses and error shapes, in-memory data stores, and minimal health/observability.  
- Given limited contributors and time, a short, practical roadmap will reduce bus-factor risk and make incremental improvements that unblock parallel work.

---

## Phases & milestones (3 phases) 🎯

### Phase 1 — Stabilize & align (short, foundational)
**Goals:**
- Establish lightweight engineering hygiene and contributor onboarding.
- Standardize API contracts and error handling.
- Add baseline CI and automated checks.

**Concrete deliverables:**
- `CONTRIBUTING.md`, issue/PR templates, and a short contribution checklist. 🔧
- Basic test suite (unit tests for user and reminder endpoints and core services). ✅
- CI pipeline that runs tests, lint, and type checks (example: GitHub Actions). ✅
- Standardize response shapes (use `response_model` consistently) and make error handling uniform (use `ErrorResponse` model across endpoints). ✍️
- Extend health check to verify critical dependencies (DB/queue placeholders). ❤️

**Acceptance criteria:** CI passes on PRs, tests cover critical paths, and a documented contribution process exists.

---

### Phase 2 — Reliable scheduling & persistence (medium)
**Goals:**
- Replace in-memory storage with a pluggable persistence layer and introduce reliable scheduling for reminders.
- Keep implementation choices pragmatic for a small team (prefer minimal ops options for development).

**Concrete deliverables:**
- Repository abstraction (interface) and one production-backed implementation (initially SQLite for local/dev + Postgres as a target for production). 🗄️
- Migration tooling (Alembic or similar). 🔁
- Scheduler/worker integration for scheduled sends (start with APScheduler or a minimal worker + queue; optional: Celery/Redis if complexity justified). ⏱️
- Idempotency, retry policy, and end-to-end tests for scheduling/worker behavior. 🔁

**Acceptance criteria:** reminders persist across restarts, scheduled sends trigger a worker job deterministically, and there are tests validating core scheduling flows.

**Sequencing note:** Phase 1 outcomes (tests, API contracts) are prerequisites for safe migration in Phase 2.

---

### Phase 3 — Delivery, observability, and safe extensibility (longer)
**Goals:**
- Make delivery extensible and observable so contributors can add channels and operators can monitor production behavior.

**Concrete deliverables:**
- Provider/plugin interface for notification channels and two initial providers (e.g., SMTP/email and Slack). 🔌
- Structured logging, metrics (Prometheus-friendly metrics endpoint), and basic alerting guidance. 📊
- Simple auth model (API keys or service accounts) and basic rate-limiting policy. 🔒
- Documentation for adding new providers and operational runbook notes (how to troubleshoot failed deliveries). 📚

**Acceptance criteria:** at least two providers implemented via plugin interface, production metrics accessible, and documented runbook for common failure modes.

---

## Collaboration & parallel work strategy 🤝

- **Split work by layer:**
  - API & contracts (small tasks: standardize response models, add pagination).  
  - Tests & CI (set up test infra, coverage targets).  
  - Persistence & migrations (define repo interface, add DB adapter).  
  - Scheduler & worker (implement job queue and worker tests).  
  - Providers & observability (implement provider interface + metrics/logging).

- **Parallelism:** Phase 1 is lightweight and unlocks parallel work. For Phase 2 and 3, keep clear interface contracts (e.g., repository interface and provider interface) so that developers can implement adapters in parallel without blocking others.

- **PR strategy:** prefer small, incremental PRs that add tests and documentation. Each subsystem change should include unit tests plus a small integration test where possible.

---

## Key uncertainties & decision points ⚠️

- **Storage choice:** SQLite is convenient for dev/test; Postgres is recommended for production. Decide early whether to support both and how to migrate data.
- **Scheduler model:** APScheduler (embedded) vs external worker/queue (e.g., Celery/RQ). Trade-offs: complexity vs operational robustness.
- **Auth & tenancy:** whether to support multi-tenancy or per-team isolation — this has major design implications and should be deferred until usage patterns demand it.
- **Provider integrations:** whether to use managed delivery providers (SendGrid, Slack API) or self-hosted (SMTP) — affects costs and operational load.

---

## Out of scope / Not now ❌

- Full multi-tenant architecture and complex RBAC (deliberately out — large design cost and time). 
- Building a full web frontend or dashboard — focus is backend stability and APIs first. 
- Adding many channel types at once (e.g., SMS via paid providers) — add 1–2 channels with well-documented extension points. 
- Large-scale auto-scaling or HA clusters — support small/medium usage first and revisit after metrics indicate need.

---

## Short-term action items (first 2–4 weeks) — quick wins ✅

- Add `CONTRIBUTING.md`, simple issue and PR templates. 
- Add a minimal test suite (create/list users and reminders; scheduling + send immediate). 
- Add GitHub Actions to run tests and linters on PRs. 
- Standardize error responses and add one integration test for the scheduler stub.

---

## Closing notes

This roadmap is a living plan. Start small (Phase 1), use interface-driven design, and make decisions explicit in issues so contributors can pick scoped tasks. With the foundation in place (tests, CI, contracts), the team can iterate on scheduling, persistence, and then build observability and provider support safely and in parallel.
