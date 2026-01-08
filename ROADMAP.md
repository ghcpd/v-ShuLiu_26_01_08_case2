# Team Reminder Service - Roadmap

**Last Updated:** January 2026  
**Status:** Living document – subject to change based on feedback and prioritization

---

## Background and Why a Roadmap is Needed Now

The Team Reminder Service started as a simple script and has grown organically as multiple contributors added endpoints, data models, and experimental features. The service is now in active use by a small team, but the codebase exhibits signs of unstructured growth:

- **Inconsistent error handling** – Mix of `HTTPException`, plain dictionaries, and structured `ErrorResponse` models across endpoints
- **Duplicated logic** – Similar notification-sending logic appears both in services and routes
- **Incomplete implementations** – Task queue integration, real scheduler, and multiple notification channels are marked as TODOs
- **In-memory storage** – Currently relies on in-memory repositories with comments acknowledging the need for a real database
- **Ad-hoc API design** – Response models are inconsistently applied; some endpoints bypass them intentionally
- **Minimal observability** – Health check is bare-bones; no logging, monitoring, or configuration management

**Why this matters:**
Without structure, the team risks continued inconsistencies, conflicting contributions, difficulty onboarding new contributors, and inability to scale reliably. A roadmap provides clarity on *what* to fix and *why*, and enables the small contributor pool to work in parallel without stepping on each other's toes.

---

## Roadmap: Three Phases

### Phase 1: Foundation & Stability (Weeks 1–4)
**Goal:** Establish consistent patterns and lay groundwork for future development.

**Key Activities:**
1. **Standardize API Contract**
   - Audit all endpoints for response model consistency
   - Apply `response_model` and standardized `ErrorResponse` to all endpoints
   - Document and enforce consistent HTTP status codes (e.g., 400 for bad request, 404 for not found, 500 for server errors)
   - Add request/response validation using Pydantic schemas

2. **Consolidate Business Logic**
   - Move duplicated reminder-sending logic from routes into the services layer
   - Create clear separation: routes handle HTTP concerns, services handle business logic, repositories handle data access
   - Add docstrings and type hints to improve clarity

3. **Upgrade Storage Layer**
   - Replace in-memory repositories with a simple persistent layer (SQLite for simplicity, or PostgreSQL if scalability is a concern)
   - Define a clear repository interface to allow future database switches without rewriting routes
   - Add basic schema migrations or initialization script

4. **Improve Health Checks**
   - Extend health check endpoint to verify database connectivity and basic service readiness
   - Prepare for adding queue/dependency checks in future phases

**Parallel Work Opportunities:**
- One contributor can work on API standardization (routes + models) while another works on database integration and repository refactoring
- Health check improvements can be done independently

**Deliverables:**
- Consistent, validated API surface
- Clear service/repository layer separation
- Persistent data storage
- Enhanced health check

---

### Phase 2: Operational Maturity (Weeks 5–8)
**Goal:** Add observability, configuration, and the ability to scale reminder delivery.

**Key Activities:**
1. **Logging and Observability**
   - Add structured logging (e.g., using `loguru` or Python's `logging` module) to key functions
   - Log incoming requests, outgoing notifications, and errors with request IDs for tracing
   - Define log levels and format for easier debugging

2. **Configuration Management**
   - Externalize configuration (database URL, notification API keys, log level, port, etc.) to environment variables or a config file
   - Ensure secrets are not hardcoded
   - Document required environment variables

3. **Async Task Queue for Notifications**
   - Integrate a simple task queue (e.g., Celery with Redis, or RQ) to decouple reminder sending from request/response cycle
   - Update services to enqueue send jobs rather than execute synchronously
   - Add monitoring to track queued, failed, and completed tasks

4. **Basic Authentication & Authorization**
   - Add API key or JWT-based authentication to protect endpoints
   - Ensure users can only list/manage their own reminders (no cross-user data leakage)
   - Document the authentication model

**Parallel Work Opportunities:**
- Logging/config can be done in parallel with async queue integration
- Authentication can be layered in once the API contract is stable

**Deliverables:**
- Structured logging and tracing capability
- Externalized, secure configuration
- Asynchronous notification delivery
- Basic user isolation/authorization

---

### Phase 3: Advanced Capabilities & Reliability (Weeks 9+)
**Goal:** Introduce richer notification channels, scheduling, and reliability features.

**Key Activities:**
1. **Notification Channel Implementations**
   - Complete email integration (with templates if needed)
   - Implement Slack notifications (with proper message formatting)
   - Complete SMS integration (or document why it's not feasible)
   - Add extensible "channel provider" interface for future integrations

2. **Robust Scheduling & Reminders**
   - Integrate a real scheduler (e.g., APScheduler or Celery Beat) to trigger reminders at specified times
   - Support recurring reminders (daily, weekly, etc.) with proper timezone handling
   - Add reminder creation/edit/cancel workflow
   - Track reminder execution history and outcomes

3. **Reliability & Resilience**
   - Add retry logic with exponential backoff for failed notification sends
   - Implement idempotency for notification delivery (prevent duplicate sends)
   - Add circuit breaker or fallback logic for external notification services
   - Comprehensive error tracking (e.g., integrate with Sentry if appropriate)

4. **Advanced Querying & Filtering**
   - Add pagination, filtering, and sorting to list endpoints (users, reminders)
   - Support searching reminders by title or owner
   - Add query parameters for date range filtering, status filtering, etc.

5. **Monitoring & Alerting**
   - Set up basic metrics (notification send success rate, queue depth, API latency)
   - Define SLOs (e.g., 99% of reminders sent within 5 minutes of scheduled time)
   - Prepare alerting rules for failures

**Parallel Work Opportunities:**
- Different contributors can own different notification channels (minimal dependencies)
- Scheduling integration can proceed in parallel with channel implementations
- Monitoring/metrics can be added incrementally as features stabilize

**Deliverables:**
- Multiple working notification channels
- Reliable, recurring reminder scheduling
- Automatic retry and resilience
- Operational metrics and monitoring

---

## Collaboration and Parallel Work Strategy

### Recommended Team Structure & Focus Areas

For a small contributor pool, we recommend:

- **Infrastructure / Storage Owner**: Takes Phase 1 (database, repositories, health checks). Unblocks all other work.
- **API Owner**: Takes Phase 1 (endpoint standardization). Works closely with Infrastructure owner; can validate changes once schema is finalized.
- **Services Owner**: Takes Phase 1–2 (business logic, services layer, async queue). Builds on the storage and API layers.
- **Operations Owner**: Takes Phase 2–3 (logging, config, monitoring, reliability features). Can start logging in Phase 1 and build from there.

### How to Avoid Blocking Each Other

1. **Phase 1 is Sequenced** – Database work should complete first; API standardization and service consolidation follow
2. **Phase 2 is Mostly Parallel** – Logging/config/queue work has minimal cross-dependencies
3. **Phase 3 is Fully Parallel** – Different notification channels, scheduling, and monitoring can be worked on independently
4. **Use Feature Branches** – Each contributor works on a branch and submits a pull request with clear scope
5. **Define Interfaces Early** – The repository interface (Phase 1) is the contract; services can be built against it in parallel

### Communication Protocol

- **Phase 1 Sync**: Daily or every-other-day sync on database schema and repository interface
- **Phase 2 Sync**: Weekly sync to discuss queue design and auth model
- **Phase 3 Sync**: Bi-weekly sync to coordinate notification channel APIs and monitoring setup

---

## Key Uncertainties, Dependencies, and Decision Points

Before committing to the full roadmap, the team should clarify:

### 1. **Data Persistence & Scale**
   - **Decision**: Should we use SQLite for simplicity or PostgreSQL for better concurrency/scale?
   - **Impact**: Affects database layer design, migration strategy, and testing approach
   - **Recommendation**: Start with SQLite; migrate to PostgreSQL only if load testing shows bottlenecks or if multi-instance deployment is required

### 2. **Reminder Execution Guarantee**
   - **Decision**: Do reminders need to be delivered *exactly once*, *at least once*, or *best effort*?
   - **Impact**: Affects queue design, idempotency requirements, and storage strategy for execution history
   - **Recommendation**: Aim for *at least once*; add deduplication in notification layer to prevent obvious duplicates

### 3. **Multi-Tenancy**
   - **Decision**: Is the service single-tenant (one team) or should it support multiple teams/organizations?
   - **Impact**: Affects data model (tenant_id field), isolation requirements, and billing/quota logic
   - **Recommendation**: Keep single-tenant for now (add team_id to users if needed, but treat as implicit). Revisit if business demand arises

### 4. **Authentication Model**
   - **Decision**: API keys, JWT tokens, or basic auth? Should users authenticate directly or only admins?
   - **Impact**: Affects token storage, refresh logic, and API design
   - **Recommendation**: Use API keys (simpler for a service API); document rotation strategy

### 5. **Notification Provider Integration**
   - **Decision**: Use managed services (SendGrid, Twilio, Slack API) or in-house sending?
   - **Impact**: Affects cost, reliability, and feature set
   - **Recommendation**: Use managed services (easier to operate); abstract provider behind channel interface for flexibility

### 6. **Timezone Handling**
   - **Decision**: Should reminders respect user timezones or always use UTC?
   - **Impact**: Affects data model (add user timezone field) and scheduling logic
   - **Recommendation**: Require user to specify timezone; store as part of user profile; use pytz for timezone-aware scheduling

---

## Out of Scope / "Not Now" – and Why

The following are explicitly **not** part of this roadmap:

### 1. **Web/Mobile Frontend**
   - **Why**: The service is used programmatically or by small team of internal users. Frontend can be built separately; API is the contract
   - **When to revisit**: Once API is stable and there's clear demand for UI

### 2. **Multi-Tenancy / SaaS Scaling**
   - **Why**: No clear business demand; adds significant complexity to data model, billing, and access control
   - **When to revisit**: If service needs to be offered to multiple external teams

### 3. **Advanced Scheduling (e.g., Cron, Complex Rules)**
   - **Why**: Current frequency model (once, daily, weekly) covers 80% of use cases; complex scheduling is high maintenance
   - **When to revisit**: If users request custom scheduling; can be added as a Phase 4 feature

### 4. **Full Audit Logging / Compliance (SOC2, GDPR)**
   - **Why**: Limited resources and unclear regulatory demand; basic logging sufficient for now
   - **When to revisit**: If legal/compliance requirements emerge

### 5. **Porting to Async Framework (e.g., async/await throughout)**
   - **Why**: Current sync code with async endpoints works; full async rewrite is high-effort with limited benefit
   - **When to revisit**: If benchmarks show bottlenecks in the sync layer

### 6. **Containerization / Kubernetes Deployment**
   - **Why**: Out of scope for application-level roadmap; can be handled separately by ops/infra
   - **When to revisit**: If scaling beyond single-instance deployment is needed

### 7. **Graphql API**
   - **Why**: REST API is simpler and sufficient; GraphQL adds complexity without clear benefit for a small team
   - **When to revisit**: If complex querying needs emerge

---

## Success Metrics & Review Points

- **End of Phase 1**: API is consistent and validates correctly; data persists across restarts; health check is informative
- **End of Phase 2**: All notifications are sent asynchronously; logs are structured and searchable; users cannot access each other's data
- **End of Phase 3**: At least 2 notification channels fully working; reminders fire at scheduled times; team can observe system health

Review the roadmap **monthly** (or after each phase completes) to:
- Reassess priorities based on real-world usage and feedback
- Identify blockers or dependencies that need attention
- Adjust timeline if contributors become unavailable
- Celebrate wins and iterate

---

## How to Use This Roadmap

1. **Assign Owners**: Each phase (or sub-task) should have a clear owner
2. **Break Into Tickets**: Convert activities into GitHub Issues or your project tracking tool, with Phase/Priority labels
3. **Stay Flexible**: If new urgent issues arise, reassess and communicate changes
4. **Communicate Progress**: Share weekly status updates in team channels
5. **Iterate Roadmap**: Treat this as a living document; update after team feedback and as circumstances change

