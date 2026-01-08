# Team Reminder Service — Roadmap (short-term)

## Background — why a roadmap now

The repository snapshot shows a small, active Python backend with core modules in `app/` (notably `main.py`, `services.py`, `models.py`) and API endpoints under `api/` (`users.py`, `notifications.py`). There is a README and `requirements.txt`, but no visible test suite, CI configuration, or CONTRIBUTING guidance. The codebase appears functional and used in production but has grown organically (ad‑hoc endpoints, broad API surface, limited observability).

A concise roadmap is needed to:
- Reduce bus‑factor and make contribution onboarding predictable
- Improve reliability of scheduled delivery (current users depend on reminders)
- Create a prioritised, low‑risk path for incremental improvements that small teams can complete in parallel

---

## Guiding principles
- Small, verifiable increments (fast PRs: ~1–3 days)
- Prioritise reliability and observability before adding new channels/features
- Keep public API stable; prefer backward‑compatible changes and migration guides
- Treat the roadmap as living — milestones may be split into small issues

---

## Phases & milestones (3 phases)

### Phase 1 — Stabilize & contributor experience (0–4 weeks) ✅
Goal: make the codebase safe to change and easy for new contributors.
- Deliverables
  - Minimal CI: run lint, type check (optional), and unit tests on PRs
  - Baseline test coverage for core logic (scheduling, delivery path) — add smoke tests for `app/services.py` and `api/notifications.py`
  - Add `CONTRIBUTING.md`, PR template, and small `README` section: how to run locally
  - Lightweight healthcheck and a reproducible dev environment (instructions in `README.md`)
- Acceptance criteria
  - CI passes on PRs; at least 3 core unit tests added and passing
  - New contributor can run service and tests locally in <30 minutes
- Effort: small — suitable for 1–2 contributors working in parallel
- Why first: reduces risk for all subsequent work and unlocks safe refactors

### Phase 2 — Reliability, scheduling and delivery guarantees (4–10 weeks) 🔧
Goal: ensure reminders are executed reliably and failures are observable and recoverable.
- Deliverables
  - Durable job model (persisted state, idempotency tokens) and simple retry/dead‑letter strategy
  - Improve scheduler (clear separation between API that creates jobs — `api/users.py`/`services.py` — and worker that executes them)
  - Basic observability: structured logs, metrics (counters for deliveries, failures), and health endpoints
  - End‑to‑end tests that simulate delivery + retry
- Acceptance criteria
  - Jobs survive service restarts (smoke test)
  - Retries and a dead‑letter path demonstrable in test/CI
  - Key metrics emitted (delivery_success, delivery_failure, jobs_scheduled)
- Effort: medium; may require infra work or a small migration

### Phase 3 — Extensibility & developer productivity (6–12 weeks, iterate)
Goal: make it easy to add channels, rules, and integrations while keeping maintenance cost low.
- Deliverables
  - Pluggable notification channel interface + 1–2 production channels implemented as examples (e.g., email + webhook)
  - Configurable delivery policies (per‑team throttling / backoff) and feature flags for gradual rollout
  - Developer UX: example integration, API changelog, and lightweight governance for accepted PRs
- Acceptance criteria
  - New channel can be added by implementing a single interface and covered by tests
  - No customer‑visible regressions for existing channels
- Effort: medium→large, but can be staged and incrementally merged

---

## Collaboration & parallel work strategy ✅
- Independent tracks (can run concurrently):
  1. Docs & contributor experience — (low risk) small PRs: `CONTRIBUTING.md`, `README` updates, dev env
  2. Tests & CI — (low/medium risk) adds confidence for other changes
  3. Scheduler & reliability — (medium risk) core architecture changes, needs sequencing after Phase 1
  4. Channels & integrations — (low risk) add as pluggable modules once interfaces are defined
- Suggested ownership by contributor skill:
  - New contributors: pick up Docs, small tests, and linters
  - Intermediate contributors: add unit/integration tests, small refactors in `app/services.py`
  - Senior contributors: design durable job model, review scheduler changes, and own migrations
- How this reduces blocking
  - Phase 1 (CI/tests/docs) removes merge risk so teams can work in parallel on Phase 2/3
  - Define a stable interface (`NotificationSender` contract) early so channel work can proceed without touching scheduler internals

---

## Key uncertainties & decision points ⚠️
- Multi‑tenancy: required now or later? (Decision affects auth model, DB schema, rate limits)
- Storage backend: current snapshot does not show a heavy persistence layer — consider whether to keep SQLite/simple DB vs migrate to Postgres
- Scheduler model: in‑process cron vs external queue (RQ/Celery/Cloud tasks) — choose based on expected scale and ops burden
- SLOs / delivery guarantees: how many retries / acceptable latency — affects design of retry/backoff and alerting

Recommendations: postpone multi‑tenancy and backend migrations until after Phase 2 unless users explicitly need them.

---

## Not now / Out of scope (intentional)
- Full multi‑tenant rewrite — high cost and wide schema impact
- Building a first‑class UI or mobile clients — not necessary for backend reliability work
- Machine‑learned scheduling / smart prioritization — research‑heavy and low ROI for current maintainers
- Re‑architecting to event sourcing or CQRS unless explicit scaling needs arise

Rationale: these items are high effort, high risk or low immediate user value given a small maintainer team.

---

## First 6 actionable items (starter PRs — good first issues)
1. Add CI workflow (GitHub Actions): lint + run tests (small) — touches repo root and `requirements.txt`
2. Add `CONTRIBUTING.md` + PR template (small) — documents how to run locally (`app/main.py`) and test
3. Add 3 smoke unit tests: scheduler enqueues, delivery path (`api/notifications.py`) and a failure/retry case (small→medium)
4. Add healthcheck endpoint and basic structured logging (small)
5. Define `NotificationSender` interface + one example implementation (email/webhook) (medium)
6. Add metrics emitters for delivery success/failure and document them (small)

---

## PR checklist (required for Phase 1→2)
- [ ] Tests added/updated (unit or integration)
- [ ] CI passes on feature branch
- [ ] CHANGELOG or release note for user‑visible changes
- [ ] Backwards‑compatibility note if API changes
- [ ] One maintainer approves for architecture or DB changes

---

## Estimated timeline (conservative, small team)
- Phase 1: 0–4 weeks
- Phase 2: 4–10 weeks
- Phase 3: 10–22 weeks (iterative)

---

## Closing notes — how this helps the project now
- Focuses immediate effort on safety (tests + CI) so contributors can work in parallel
- Prioritises reliability for current users while leaving room to add channels and integrations
- Keeps scope constrained so a small team can show measurable progress each sprint

---

> If you want, I can: (a) open a minimal PR that adds `CONTRIBUTING.md` + PR template, (b) draft the GitHub Actions CI workflow, or (c) create the first three starter issues and suggested labels.
