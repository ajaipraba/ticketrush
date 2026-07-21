# Roadmap: TicketRush

## Overview

TicketRush is built as eight phases that move from a secured, routable foundation, through a read-only event catalog, into the project's Core Value — a distributed seat-reservation system proven correct under real concurrent load — then out through payment-saga checkout, event-driven cancellation/waitlist/notifications, organizer/admin reporting, a full React frontend, and finally observability/CI-CD/Azure deployment. Each phase is a demoable, end-to-end vertical slice (MVP mode). The hardest and most novel problem — seat locking — is front-loaded as early as its dependencies (auth, catalog) allow and is given its own dedicated, uncompressed phase; deploy/ops work is deliberately last so it wraps a working system rather than gating the ability to build one.

## Phases

**Phase Numbering:**

- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

- [ ] **Phase 1: Auth, RBAC & API Gateway Foundation** - JWT auth, RBAC, gateway routing, and a one-command Docker Compose dev environment. (5 plans, 4 waves)
- [ ] **Phase 2: Event Catalog & Organizer Inventory** - Organizer event/seat-map/pricing CRUD and cached buyer-facing browse/search.
- [ ] **Phase 3: Seat Reservation & Admission Queue (Core Value)** - Zero-oversell seat holds proven under real concurrent load, plus fair admission queueing.
- [ ] **Phase 4: Checkout, Payment Saga & Order Issuance** - Mock payment, orchestrated saga with compensation, idempotent booking, order history.
- [ ] **Phase 5: Cancellation, Waitlist & Event-Driven Notifications** - Kafka/outbox eventing backbone driving cancellation, waitlist offers, and idempotent notifications.
- [ ] **Phase 6: Organizer & Admin Reporting** - Event-fed sales/capacity views, abuse rate-limiting, platform-wide admin reporting.
- [ ] **Phase 7: React Frontend — Buyer & Organizer Flows** - Full browser-based buyer and organizer flows with live-feeling state.
- [ ] **Phase 8: Observability, CI/CD & Azure Deployment** - Distributed tracing, Jenkins pipeline, scoped free-tier Azure deployment.

## Phase Details

### Phase 1: Auth, RBAC & API Gateway Foundation

**Goal**: Buyers, organizers, and admins can securely sign up, log in, and have every request routed and role-checked through a single gateway, on top of a one-command local dev environment.
**Mode:** mvp
**Depends on**: Nothing (first phase)
**Requirements**: AUTH-01, AUTH-02, AUTH-03, AUTH-04, AUTH-05, PLAT-01, PLAT-02, PLAT-03, PLAT-05
**Success Criteria** (what must be TRUE):

  1. Buyer can sign up and log in with email/password; organizer can sign up and log in with an organizer role.
  2. Issued JWTs carry role claims (buyer/organizer/admin) validated consistently by both the API Gateway and a downstream service.
  3. A role-protected endpoint correctly allows/denies access per role (buyer vs organizer vs admin), and a refresh-token flow keeps a session alive without re-entering credentials.
  4. API Gateway routes authenticated requests to backend services; every service exposes Swagger/OpenAPI docs and a Spring Boot Actuator health endpoint (the convention established here is applied to every service added in later phases).
  5. The full local stack (Postgres, Redis, Kafka, auth-service, gateway) starts with a single `docker compose up`.

**Plans**: 5 plans (Walking Skeleton — MVP vertical slices, 4 waves)
**Wave 1**

- [ ] 01-01-PLAN.md — Repo bootstrap, monorepo scaffold & one-command Docker Compose stack (Wave 1) [PLAT-02, PLAT-03, PLAT-05]

**Wave 2** *(blocked on Wave 1 completion)*

- [ ] 01-02-PLAN.md — Buyer & organizer signup/login with RS256 JWT + JWKS (Wave 2) [AUTH-01, AUTH-02, AUTH-03]

**Wave 3** *(blocked on Wave 2 completion)*

- [ ] 01-03-PLAN.md — Refresh-token rotation with reuse detection (Wave 3) [AUTH-05]
- [ ] 01-04-PLAN.md — RBAC defense-in-depth: role-protected endpoint via @PreAuthorize (Wave 3) [AUTH-04]

**Wave 4** *(blocked on Wave 3 completion)*

- [ ] 01-05-PLAN.md — API Gateway routing + JWKS validation + full-stack one-command up (Wave 4) [PLAT-01, PLAT-05, AUTH-03]

### Phase 2: Event Catalog & Organizer Inventory

**Goal**: Organizers can build out an event's inventory (venue, seat map, pricing) and publish it; buyers can browse, search, and inspect published events entirely from cached reads.
**Mode:** mvp
**Depends on**: Phase 1
**Requirements**: CATALOG-01, CATALOG-02, CATALOG-03, CATALOG-04, INV-01, INV-02, INV-03, INV-04
**Success Criteria** (what must be TRUE):

  1. Organizer can create an event with venue/date/description, define a seat map (sections/rows/seats) and pricing tiers, and manage only their own events (not other organizers').
  2. Organizer can publish a draft event ("go live"), after which its seat/tier structure becomes immutable.
  3. Buyer can browse/search/filter published events by date, venue, category, and view an event's seat map and pricing tiers; only published events are visible to buyers.
  4. Catalog reads are served from a Redis cache-aside layer that is invalidated on organizer edits (verified by cache-hit/query-count behavior, not just manual inspection — this phase is also the deliberately low-stakes place to prove out the cache-stampede mitigation, per PITFALLS.md Pitfall 9, before Redis is reused for locking in Phase 3).

**Plans**: TBD

### Phase 3: Seat Reservation & Admission Queue (Core Value)

**Goal**: A specific seat can never be held or sold to two buyers at once, even when hundreds of buyers race for it in the same instant, and high-demand events admit buyers through a fair queue instead of overwhelming the reservation path directly.
**Mode:** mvp
**Depends on**: Phase 2
**Requirements**: RESV-01, RESV-02, RESV-03, RESV-04, RESV-05, QUEUE-01, QUEUE-02, QUEUE-03
**Success Criteria** (what must be TRUE):

  1. Buyer can select a specific available seat and receive a time-boxed hold, with a visible countdown showing how long the hold is valid.
  2. Under a ~500-concurrent-request load test firing at the same seat, exactly one request wins the hold and every other request is rejected immediately — zero overselling, proven by an automated concurrency test, not manual single-user testing.
  3. The hold is enforced by a Redisson distributed lock carrying a fencing token, backstopped by a Postgres UNIQUE(event_id, seat_id) constraint plus version check at commit; a fault-injection test that pauses a holder past the lock TTL confirms the stale holder's write is still rejected at the database.
  4. An expired, unconfirmed hold automatically releases the seat back to the available pool with no manual/cron intervention required.
  5. For a high-demand event, buyers are placed into a fair FIFO admission queue before reaching seat selection, admitted at a controlled rate, and can see their approximate queue position.

**Plans**: TBD
**Research flag**: yes — fencing-token implementation specifics against the Redisson/Postgres version-column pairing, and Testcontainers wiring for the concurrency-load-test harness, need a focused research pass before/during planning (PITFALLS.md Pitfalls 1, 2, 8, 10; this is the project's Core Value and its hardest, most novel phase — do not compress it into a broader phase or dilute its plan budget).

### Phase 4: Checkout, Payment Saga & Order Issuance

**Goal**: A held seat converts into a confirmed, durable booking through an orchestrated saga that pays (mock), issues a booking reference, and compensates cleanly — including its own compensation failures — when payment doesn't succeed.
**Mode:** mvp
**Depends on**: Phase 3
**Requirements**: CHKO-01, CHKO-02, CHKO-03, CHKO-04, CHKO-05, ORD-01, ORD-02, ORD-03, PLAT-06
**Success Criteria** (what must be TRUE):

  1. Buyer can submit payment (mock payment service) for a held seat and receive a booking confirmation with a unique booking reference.
  2. Booking → payment → confirmation is coordinated as an orchestrated saga; injecting a configured payment failure (fail/timeout) triggers a compensating seat release, and a forced compensation failure is verified to reach a defined terminal/manual-review state rather than silent inconsistency.
  3. A retried or duplicate payment/booking submission does not double-charge or double-book (idempotency verified under a repeat-request test).
  4. A confirmed booking reaches a durable terminal state (confirmed / failed-and-compensated) that order history can trust, and a ticket record is finalized only once even if the payment-success event is delivered twice.
  5. Buyer can view their own order history (past and upcoming bookings); JUnit/Mockito unit tests and Testcontainers integration tests exist and pass for booking, payment-saga, and reservation-locking logic.

**Plans**: TBD
**Research flag**: yes — Resilience4j aspect-ordering specifics around the payment-call resilience policies, and the exact "compensation exhausted its retries" terminal/manual-reconciliation design, need to be resolved during planning (PITFALLS.md Pitfall 7; ARCHITECTURE.md Suggested Build Order step 4).

### Phase 5: Cancellation, Waitlist & Event-Driven Notifications

**Goal**: The project's first Kafka/outbox eventing backbone goes live, carrying a cancelled booking's seat-release through to waitlist resolution and buyer notifications — all decoupled, all idempotent.
**Mode:** mvp
**Depends on**: Phase 4
**Requirements**: CANC-01, CANC-02, CANC-03, WAIT-01, WAIT-02, WAIT-03, NOTF-01, NOTF-02, NOTF-03
**Success Criteria** (what must be TRUE):

  1. Buyer can cancel a confirmed booking within an organizer-defined cancellation window; cancellation runs as a compensating saga that (mock) refunds the payment and returns the seat to the available pool.
  2. The seat-release from a cancellation is published as a durable event via a transactional outbox and is the actual trigger for waitlist resolution (not a faked/synthetic trigger).
  3. Buyer can join a waitlist for a sold-out event, receives a time-boxed offer when a seat is released, and an unclaimed offer automatically passes to the next person in line.
  4. Buyer receives a (mocked) notification on booking confirmation, cancellation, and waitlist offer; redelivered Kafka events do not produce duplicate notifications, and failed deliveries are retried with backoff then routed to a dead-letter path.

**Plans**: TBD
**Research flag**: yes — transactional outbox relay implementation choice (polling publisher vs CDC) and Spring Kafka 3.3.x-specific idempotent-consumer/dedupe configuration need a focused pass at plan time (PITFALLS.md Pitfall 5; ARCHITECTURE.md Pattern 3).

### Phase 6: Organizer & Admin Reporting

**Goal**: Organizers and admins can see how their events/platform are performing from aggregated, event-fed data, and abusive reservation behavior is rate-limited and flagged.
**Mode:** mvp
**Depends on**: Phase 5
**Requirements**: ORGD-01, ORGD-02, ORGD-03, ADMN-01, ADMN-02, ADMN-03
**Success Criteria** (what must be TRUE):

  1. Organizer can see near-real-time units sold, revenue, and remaining capacity for their own events, computed from a materialized/aggregated view fed by booking events rather than the live reservation path.
  2. Organizer can retrieve a sales and cancellation-rate report for their events; admin can retrieve platform-wide sales/capacity reporting across all organizers.
  3. Reservation attempts are rate-limited per user/IP via a Redis sliding-window/token-bucket rule, and admin can retrieve simple rule-based abuse flags (e.g. excessive attempts from one source).

**Plans**: TBD

### Phase 7: React Frontend — Buyer & Organizer Flows

**Goal**: Every backend capability built so far is reachable and usable end-to-end from a browser, for both a buyer and an organizer, with live-feeling state.
**Mode:** mvp
**Depends on**: Phase 6
**Requirements**: FE-01, FE-02, FE-03, FE-04
**Success Criteria** (what must be TRUE):

  1. Buyer can complete the full flow in the browser: browse → event detail/seat map → hold seat (visible countdown) → checkout → confirmation → order history → cancel.
  2. Organizer can complete the full flow in the browser: event/seat-map/pricing setup → publish → sales dashboard.
  3. Seat availability, hold countdown, and queue position update in the UI without a manual page refresh.
  4. Frontend uses React Router for navigation and talks to every backend capability exclusively through the API Gateway.

**Plans**: TBD
**UI hint**: yes

### Phase 8: Observability, CI/CD & Azure Deployment

**Goal**: The whole system is traceable end-to-end, builds and tests itself on every change, and can be deployed to and torn down from a real (free-tier) Azure environment.
**Mode:** mvp
**Depends on**: Phase 7
**Requirements**: PLAT-04, PLAT-07, PLAT-08
**Success Criteria** (what must be TRUE):

  1. A single buyer request can be traced end-to-end across the gateway and downstream services (e.g. gateway → auth → catalog/booking → payment) via a shared correlation/trace ID visible in centralized logs/tracing output.
  2. A Jenkins pipeline builds, tests, and packages the monorepo (backend modules + frontend) on each change, with changeset-gated parallel stages.
  3. The platform deploys to Azure (Container Apps, Azure Database for PostgreSQL, Container Registry, Key Vault + managed identity for secrets), is demoable, and is torn down afterward without exceeding free-tier/credit limits.

**Plans**: TBD
**Research flag**: yes — exact Azure Container Apps + Key Vault + managed-identity wiring (Bicep/CLI steps) needs a focused doc-check pass close to implementation (STACK.md Azure section; SUMMARY.md Gaps to Address).

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Auth, RBAC & API Gateway Foundation | 0/5 | Not started | - |
| 2. Event Catalog & Organizer Inventory | 0/TBD | Not started | - |
| 3. Seat Reservation & Admission Queue (Core Value) | 0/TBD | Not started | - |
| 4. Checkout, Payment Saga & Order Issuance | 0/TBD | Not started | - |
| 5. Cancellation, Waitlist & Event-Driven Notifications | 0/TBD | Not started | - |
| 6. Organizer & Admin Reporting | 0/TBD | Not started | - |
| 7. React Frontend — Buyer & Organizer Flows | 0/TBD | Not started | - |
| 8. Observability, CI/CD & Azure Deployment | 0/TBD | Not started | - |
