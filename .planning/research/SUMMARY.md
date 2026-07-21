# Project Research Summary

**Project:** TicketRush
**Domain:** Distributed event-ticketing / flash-sale seat reservation platform
**Researched:** 2026-07-21
**Confidence:** MEDIUM

## Executive Summary

TicketRush is a distributed seat-reservation platform whose entire reason for existing is one guarantee: a seat can never be sold twice, even when thousands of buyers hit "buy" in the same second. Experts building this class of system (BookMyShow, Ticketmaster, Eventbrite-style architectures) converge on the same layered pattern: a fast, fail-fast Redis distributed lock (Redisson RLock, not hand-rolled SETNX) as the contended hot-path hold, backed by a durable Postgres row (PENDING/HELD status plus held_until TTL plus a UNIQUE(event_id, seat_id) constraint) as the actual source of truth, with a final optimistic-version or pessimistic SELECT FOR UPDATE check at the moment of commit. Redis is a contention-reduction fast path, never the sole correctness guarantee -- that distinction is the single most important architectural lesson this research surfaced.

The recommended approach is Java 21 plus Spring Boot 3.5.x plus PostgreSQL 17 plus Kafka 3.9.x (KRaft) plus Redis 7.x plus React 19/Vite, deployed as roughly 6 meaningfully-scoped microservices (Auth, Catalog, Booking/Reservation, Payment-mock, Notification, Waitlist) behind a Spring Cloud Gateway, orchestrated locally via Docker Compose and demoed on Azure Container Apps (free-tier scoped, torn down between sessions). The booking-to-payment-to-confirmation flow should use saga orchestration (not choreography) for debuggability, while the waitlist flow is genuinely fire-and-forget and suits pure choreography -- using both patterns deliberately, for different flows, is itself a stronger portfolio story than picking one dogmatically. REST is for anything the caller is waiting on synchronously (payment charge, seat-lock decision); Kafka is for genuinely decoupled fan-out (waitlist, notifications, analytics) -- conflating the two is the most common architecture anti-pattern in this domain.

The key risks are all concurrency-correctness risks, not feature-scope risks: lost updates under READ COMMITTED, non-atomic/non-fenced Redis locks that silently double-book after a GC pause or process crash, deadlocks from inconsistent multi-row lock ordering, cache stampede at the exact moment a sale opens, and Kafka at-least-once delivery producing duplicate side effects in non-idempotent consumers. Every one of these has a well-documented, concrete mitigation (fencing tokens, atomic SET-NX-PX locks, deterministic lock ordering, TTL jitter plus single-flight cache locks, event-ID dedupe) and each pitfall maps to a specific phase and a specific verification test (a concurrency load test, a fault-injection test, a query-count assertion). The roadmap should treat "prove the lock is correct under simulated flash-sale load" as a hard gate before layering payment, sagas, or eventing on top, since debugging locking bugs and eventing bugs simultaneously is exactly the trap multiple sources warn against.
## Key Findings

### Recommended Stack

Java 21 (LTS, virtual threads for the booking service's I/O-bound request path, ReentrantLock not synchronized to avoid the pre-JDK24 pinning bug) plus Spring Boot 3.5.x (mature, deepest ecosystem -- save Boot 4.x as a stretch-goal migration exercise later) plus PostgreSQL 17 (has everything needed: FOR UPDATE, SKIP LOCKED, SERIALIZABLE) plus Kafka 3.9.x in KRaft mode (modern topology, still the safer-to-learn-on line vs bleeding-edge 4.0) plus Redis 7.x via Redisson RLock for locking and Lettuce/Spring Data Redis for plain caching (two distinct jobs, do not conflate the clients). Frontend: React 19 plus Vite (Create React App is dead -- officially deprecated and broken on React 19) plus React Router plus TanStack Query for server-state (seat availability, hold countdowns). Testing must use Testcontainers with real Postgres/Kafka/Redis -- this domain's entire value is concurrency behavior that H2/embedded fakes cannot faithfully reproduce. Infra: Docker Compose locally, Jenkins CI with changeset-gated parallel stages, Azure Container Apps (not Spring Apps -- being retired; not App Service -- always-on billing) with Redis/Kafka self-hosted as containers (no free tier on Azure's managed equivalents).

Core technologies:
- Redisson RLock: fail-fast, watchdog-renewed distributed lock for the seat-hold hot path -- chosen over hand-rolled Lettuce SET NX EX because a hand-rolled lock lacks fencing tokens and safe release, a subtle-bug trap this project specifically exists to avoid.
- PostgreSQL UNIQUE(event_id, seat_id) plus pessimistic SELECT FOR UPDATE at final commit: the real correctness backstop independent of whether Redis lies, expires early, or splits brain.
- Kafka (KRaft) plus Spring Kafka: event backbone strictly for genuinely decoupled flows (waitlist, seat-release broadcast, notifications, analytics) -- not a synchronous RPC replacement.
- Resilience4j: circuit breaker/retry/bulkhead around the mock-payment call, the direct replacement for EOL Hystrix, and the mechanism for proving the saga's compensation path actually fires under injected failure.
- Testcontainers: non-negotiable for testing seat-locking logic against real MVCC/row-locking semantics rather than an in-memory fake.
### Expected Features

Must have (table stakes / v1): multi-role auth (buyer/organizer/admin, JWT plus RBAC); organizer event and inventory setup (event, seat map, pricing tiers); event catalog and discovery; high-concurrency seat reservation with distributed lock (zero overselling -- the Core Value, load-test this hardest); checkout to mock-payment to confirmation saga with compensating release on failure; order history/booking lookup.

Should have (v1.x, add after the core loop is proven under load): cancellation and refund (reverse saga); waitlist/notify-me (primary Kafka/eventing showcase, triggered by cancellation events); notifications (Kafka async, mocked provider); organizer sales dashboard; basic admin fraud/abuse rate-limiting and reporting.

Defer (v2+/stretch, pull forward only if timeline allows): virtual waiting room / queue-and-throttle (highest-value stretch feature -- the most visceral demonstration of the domain's headline scenario, worth pulling into v1.x if time permits); idempotency keys on payment/booking submission (cheap, high-value); CQRS read-model split; Kafka Streams real-time analytics; visible seat-hold countdown timer; resilience patterns as a dedicated feature (vs baked in); scheduled/delayed hold-expiry beyond plain TTL.

Explicitly out of scope (anti-features, already decided in PROJECT.md): real payment gateways, dynamic/surge pricing, ML-based fraud detection, secondary/resale marketplace, native mobile apps, recommendation engines, pixel-accurate venue-map rendering, multi-currency/i18n, social features, live chat support, always-on 24/7 hosting.
### Architecture Approach

Six meaningfully-scoped microservices -- Auth, Catalog, Booking/Reservation (the Core Value), Payment (mock), Notification, Waitlist -- behind a Spring Cloud Gateway, communicating via REST for synchronous request/response and Kafka (with a transactional outbox in Booking Service) for decoupled fan-out. Do not split further (no separate Admin/Search services at this scale) and do not use choreography for the money-path saga -- orchestrate it from within Booking Service, and reserve choreography for the waitlist flow where there is no compensation logic to centralize.

Major components:
1. Booking/Reservation Service -- owns the seat state machine (AVAILABLE to HELD to BOOKED), acquires/releases the Redisson lock, runs the saga orchestrator, is the single hardest and most important component in the system.
2. Catalog Service -- events/venues/seat maps/pricing, read-heavy with Redis cache-aside; the low-stakes place to first learn Redis before using it for locking.
3. Payment Service (mock) -- simulated authorize/capture/refund with injectable failure modes, purpose-built to exercise saga compensation.
4. Waitlist Service -- Kafka consumer plus producer reacting to seat.released, correctly implemented as pure choreography since it is genuinely decoupled.
5. API Gateway -- auth/rate-limiting/routing only, never talks to Kafka directly.

### Critical Pitfalls

1. Lost updates on seat availability under READ COMMITTED -- two concurrent requests both pass a stale availability check and both write. Avoid with SELECT FOR UPDATE at the seat-decrement/commit step (not SERIALIZABLE everywhere), verified by a 100-parallel-threads-for-the-last-seat concurrency test before any other feature is layered on.
2. Naive Redis lock (SETNX plus EXPIRE, or atomic lock with no fencing token) -- a paused/GC-stalled process can resume after its lock silently expired and still write, corrupting state -- the exact bug this project exists to prevent. Always use atomic SET key val NX PX ttl, and add a fencing token checked against the DB version column at write time; never trust the Redis lock alone as correctness.
3. Deadlocks from inconsistent lock ordering across single-seat vs multi-seat/group booking code paths. Establish one global deterministic lock-ordering rule (always sort seat IDs ascending) from day one, enforced via a shared helper, not left to convention.
4. Kafka consumer duplicate-processing under at-least-once delivery -- producer idempotence does not cover consumer-side reprocessing. Every consumer handler must be idempotent by construction (event-ID dedupe table/Redis set) from its first implementation, not retrofitted later.
5. Cache stampede at exact sale-opening moment -- the highest-traffic instant coincides with cache expiry, hammering the DB. Mitigate with TTL jitter, a single-flight recompute lock, and pre-warming caches ahead of known on-sale times -- and load-test this scenario explicitly since it is the literal scenario the domain revolves around.
## Implications for Roadmap

Based on research, suggested phase structure:

### Phase 1: Foundation -- Auth/User Service, API Gateway, Docker Compose skeleton
Rationale: Nothing else can be meaningfully demoed, secured, or role-gated without JWT issuance/validation and a routing entry point; also the lowest-risk service for getting comfortable with the monorepo/Compose setup before tackling concurrency.
Delivers: Working auth (buyer/organizer/admin JWT plus RBAC via Spring Security OAuth2 Resource Server), Spring Cloud Gateway routing, Docker Compose with Postgres/Redis/Kafka wired via spring-boot-docker-compose.
Addresses: Multi-role auth (table stakes, hard prerequisite for everything role-gated).
Avoids: N/A (foundation phase) -- seed correlation-ID/structured-logging conventions here as cross-cutting concerns rather than bolting them on later.

### Phase 2: Catalog Service
Rationale: Read-heavy, no concurrency-control complexity yet; establishes the domain model (event to showtime to seat map to seat) Booking depends on; safe place to learn Redis cache-aside before using Redis for locking.
Delivers: Organizer event/inventory CRUD (event, seat map, pricing tiers), buyer-facing browse/search/filter, Redis cache-aside for hot reads.
Uses: PostgreSQL, Redis (Lettuce/Spring Data Redis, cache-aside), DTO projections (not full entity graphs) for list endpoints.
Avoids: Hibernate N+1 on Event to Seats (use JOIN FETCH / EntityGraph / DTOs, verified by a query-count integration test); cache stampede (TTL jitter plus single-flight lock, load-tested at simulated sale-opening traffic).

### Phase 3: Booking/Reservation Service -- seat locking (Core Value, sub-stage A)
Rationale: This is the single hardest and most novel problem and the entire reason the project exists; must be proven correct in isolation, before payment/sagas/eventing are layered on top, so that locking bugs and eventing bugs are never debugged simultaneously.
Delivers: Seat state machine (AVAILABLE to HELD to BOOKED), Redisson RLock with fencing token, Postgres PENDING reservation row with UNIQUE(event_id, seat_id) plus a Version column, TTL expiry reconciliation job.
Implements: Reservation State Machine with Redis-Backed TTL Hold pattern; deterministic lock-ordering convention for future multi-seat bookings.
Avoids: Lost updates (READ COMMITTED race), naive/non-fenced Redis lock, deadlocks from inconsistent lock ordering, Transactional self-invocation / LazyInitializationException. Required verification: a spike-shaped concurrency load test (N parallel requests on the same seat, exactly one success) and a fault-injection test (artificial pause past lock TTL, confirm the DB write still rejects the stale holder).
### Phase 4: Payment (mock) plus Booking Orchestrator saga (Core Value, sub-stage B)
Rationale: Wire in payment only once locking is proven correct in isolation; this is where the saga pattern and its compensation path become real.
Delivers: Mock payment service with configurable failure injection; Booking Orchestrator driving hold to charge to confirm/compensate as an explicit state machine.
Uses: Resilience4j (circuit breaker/retry around the payment call), Spring's synchronous REST for the payment call itself.
Avoids: Choreography-for-money-path anti-pattern (orchestrate, do not scatter compensation logic across event handlers); saga compensation that itself fails silently -- must include a fault-injection test forcing the compensating call to fail, asserting the system reaches a defined terminal/manual-review state, not silent inconsistency.

### Phase 5: Eventing backbone -- Kafka plus Transactional Outbox, Notification Service
Rationale: Introduce eventing only after the synchronous booking-to-payment path works end-to-end, so eventing complexity does not confound the already-proven locking correctness.
Delivers: Outbox table plus relay in Booking Service; seat.reserved / booking.confirmed / seat.released / booking.cancelled events; first Kafka consumer (Notification Service, simplest possible -- log/email stub).
Implements: Transactional Outbox pattern (avoids the dual-write problem between Postgres commit and Kafka publish).
Avoids: Kafka-as-universal-RPC anti-pattern (REST stays for anything needing an immediate answer); Kafka consumer duplicate-processing (idempotency/dedupe built into the very first consumer, not retrofitted).

### Phase 6: Waitlist Service plus Cancellation and Refund
Rationale: Waitlist's trigger event genuinely is a cancellation/seat-release -- building waitlist before cancellation exists means faking the trigger, weakening the phase's realism; sequence them together.
Delivers: Cancellation/refund as a reverse saga (reuses Booking Orchestrator's compensation machinery); Waitlist Service as a second Kafka consumer reacting to seat.released, correctly implemented as pure choreography (no orchestrator needed -- no compensation logic in this flow).
Addresses: Cancellation and refund, waitlist/notify-me (the primary Kafka showcase feature).
Avoids: Treating waitlist as needing orchestration (it does not -- pure choreography is correct here).
### Phase 7: Organizer/Admin surfaces -- sales dashboard, reporting, basic fraud signals
Rationale: These are read-model/aggregation features layered on top of booking data that already exists by this point; low novelty, but required for credibility.
Delivers: Organizer sales dashboard, admin reporting, basic rate-limiting/abuse-flag rules -- reusing the same materialized-view/event-stream pattern across both.
Addresses: Organizer sales dashboard, admin fraud/abuse signals, basic admin/organizer reporting.

### Phase 8: React frontend (buyer flow, then organizer flow)
Rationale: Catalog/Auth-dependent screens can start in parallel once Phase 2 is done, but seat-select/checkout screens exercising the TTL-hold UX (countdown, "seat no longer available") cannot be meaningfully built until Phase 3 exists.
Delivers: Buyer flow (browse to seat select to checkout, visible hold countdown), organizer flow (event setup, sales dashboard).
Uses: React 19, Vite, React Router, TanStack Query for seat-availability polling/hold-countdown UX.
Avoids: UX pitfalls -- stale cached "available" seat rejected at checkout, silent hold expiry with no visible countdown, no feedback on async booking submission (surface a trackable "processing" state and make submission idempotent).

### Phase 9: Observability, CI/CD, Azure deployment
Rationale: Deploy/ops learning should wrap a working system, not gate building one; intentionally last and tightly scoped per the project's cost constraints. (Correlation-ID/structured-logging conventions should already exist from Phase 1 -- this phase adds tracing/metrics dashboards and the deploy pipeline on top.)
Delivers: Jenkins pipeline with changeset-gated parallel backend/frontend stages; Docker images in Azure Container Registry; Azure Container Apps deployment (scoped demo window, torn down after); secrets via Azure Key Vault plus managed identity.
Avoids: Hardcoded/committed secrets, verbose CI logs leaking credentials, latest image tags in CI, Azure free-tier cost surprises (pre-deploy checklist reviewing every resource's billing tier).
### Phase Ordering Rationale

- The dependency chain is strict and load-bearing: auth to organizer inventory to catalog to seat reservation to payment/saga to eventing to waitlist/cancellation to downstream read-models (dashboards, reporting) to frontend polish to deploy. Skipping ahead (building waitlist before cancellation exists) forces faking trigger events and weakens the phase's realism.
- The single hardest, most novel problem (distributed seat locking) is front-loaded as early as dependencies allow (Phase 3) rather than saved for last after momentum is spent on CRUD scaffolding -- this is the project's whole reason for existing and deserves the fullest attention and time budget.
- Eventing is deliberately deferred until after the synchronous core saga works end-to-end (Phase 5, not folded into Phase 3/4), so that locking bugs and eventing bugs are never debugged simultaneously -- a specific, repeated recommendation across both ARCHITECTURE.md and PITFALLS.md.
- Deploy/ops (Phase 9) is intentionally last: it should wrap a working, demoable system rather than gate the ability to build one, and keeps cost exposure minimal until there is something worth demoing.

### Research Flags

Phases likely needing deeper research during planning (--research-phase):
- Phase 3 (Seat locking core): Concrete fencing-token implementation details against the specific Redisson/Postgres version pairing, and exact Testcontainers wiring for concurrency test harnesses -- worth a focused pass at plan time.
- Phase 4 (Saga/payment): Resilience4j aspect-ordering specifics (Retry then CircuitBreaker then RateLimiter then TimeLimiter then Bulkhead is fixed internally regardless of annotation order) and exact saga terminal-state/manual-reconciliation design.
- Phase 5 (Eventing/outbox): Transactional Outbox relay implementation choice (simple poller vs considering Debezium/CDC) and Spring Kafka 3.3.x-specific consumer configuration for idempotent dedupe.
- Phase 9 (Azure deployment): Azure Container Apps plus Key Vault plus managed-identity wiring is Azure-specific and worth a focused doc-check pass close to implementation time, since STACK.md flags this research run lacked direct official-docs access.

Phases with standard, well-documented patterns (skip research-phase):
- Phase 1 (Auth/Gateway): Spring Security OAuth2 Resource Server plus Spring Cloud Gateway is thoroughly documented, mainstream Spring pattern.
- Phase 2 (Catalog): Standard REST plus Postgres plus Redis cache-aside CRUD; N+1 avoidance via JOIN FETCH/DTOs is well-trodden ground.
- Phase 6 (Waitlist choreography): Straightforward Kafka consumer/producer pattern, no novel design decisions beyond what Phase 5 already establishes.
- Phase 8 (React frontend): Standard React 19 plus Vite plus TanStack Query SPA patterns.
## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | MEDIUM | Cross-checked across 2+ independent sources per claim, including some official docs (PostgreSQL, Redis, Resilience4j, Microsoft Learn); no Context7/official-docs MCP access this run, so exact patch versions should be verified against Maven Central/npm before pinning pom.xml/package.json. |
| Features | MEDIUM-HIGH | Domain is extremely well-documented via public BookMyShow/Ticketmaster/Eventbrite system-design writeups, cross-checked across multiple independent sources; the engineering-challenge-to-feature mapping is original synthesis against this project's stated stack, not sourced from a single authority. |
| Architecture | MEDIUM | Patterns are consistent and well-corroborated across independent system-design sources and mainstream microservices literature (microservices.io, Kai Waehner, Alibaba Cloud); no single primary vendor doc for this exact stack combination, so concrete numbers (TTL minutes, RPS figures) are illustrative industry convention, not measured fact. |
| Pitfalls | MEDIUM | Corroborated across multiple independent authoritative sources (Baeldung, Vlad Mihalcea, Microsoft Learn, Redis official docs, Confluent, PostgreSQL docs); no official vendor docs fetched directly via Context7 this pass, so version-specific API details warrant a quick doc-check at implementation time. |

Overall confidence: MEDIUM

### Gaps to Address

- Exact dependency version pins (Spring Boot 3.5.x patch, Spring Kafka 3.3.x patch, Redisson version, Testcontainers 1.21.x patch) were not verified against Maven Central/npm directly this run -- do a final version check when scaffolding pom.xml/package.json in Phase 1.
- Fencing-token implementation specifics (exact interplay between Redisson's lock token and the Postgres Version column) are described at the pattern level in ARCHITECTURE.md/PITFALLS.md but not with a concrete code recipe -- flag for --research-phase at Phase 3 planning.
- Azure Container Apps plus Key Vault plus managed-identity wiring is described at the "what to use and why" level but not at the "exact Bicep/CLI steps" level -- flag for a focused pass close to Phase 9.
- Saga terminal/manual-reconciliation state design (what "compensation exhausted its retries" actually looks like operationally -- an admin queue, a flag on the booking row, an alert) is identified as a required design decision in PITFALLS.md but not prescribed -- resolve during Phase 4 planning/discussion, not left implicit.
## Sources

### Primary (HIGH confidence)
- None -- no Context7/official-docs MCP tools were available during any of the four research passes; treat this as a gap to close with direct doc-checks before pinning exact versions.

### Secondary (MEDIUM confidence)
- Official project/vendor docs referenced across sources: PostgreSQL official docs (transaction isolation, explicit locking, SKIP LOCKED), Redis official docs (distributed locks, thundering herd), Resilience4j official docs, Spring for Apache Kafka official blog, Microsoft Learn (Saga/Compensating Transaction patterns, Azure Spring Apps retirement, Azure PostgreSQL Flexible Server, Container Apps pricing), Testcontainers official JUnit 5 docs, HeroDevs Spring Boot EOL tracking, Hello Interview / Grokking the System Design Ticketmaster breakdowns.
- Full source lists with URLs and per-claim confidence tags are preserved in each source document: .planning/research/STACK.md, .planning/research/FEATURES.md, .planning/research/ARCHITECTURE.md, .planning/research/PITFALLS.md.

### Tertiary (LOW confidence)
- Individual practitioner blog posts (Vlad Mihalcea, Baeldung community posts, Medium/DEV Community writeups, Redisson vendor blog) -- used to corroborate patterns already backed by official docs or 2+ independent sources; flagged LOW individually in source documents where they stand alone.

---
Research completed: 2026-07-21
Ready for roadmap: yes
