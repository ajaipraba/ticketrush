# Requirements: TicketRush

**Defined:** 2026-07-21
**Core Value:** A ticket for a specific seat/slot can never be sold to two different buyers, even under massive concurrent demand at a sale opening.

## v1 Requirements

Requirements for initial release. Each maps to roadmap phases.

### Authentication (AUTH)

- [ ] **AUTH-01**: Buyer can sign up and log in with email/password
- [ ] **AUTH-02**: Organizer can sign up and log in with an organizer role
- [ ] **AUTH-03**: JWT access tokens carry role claims (buyer/organizer/admin) validated consistently across all services
- [ ] **AUTH-04**: Protected endpoints enforce role-based authorization (RBAC) — buyer, organizer, admin
- [ ] **AUTH-05**: Session persists across refresh via refresh-token flow

### Catalog & Discovery (CATALOG)

- [ ] **CATALOG-01**: Buyer can browse/search/filter published events by date, venue, category
- [ ] **CATALOG-02**: Buyer can view an event's detail page including seat map/sections and pricing tiers
- [ ] **CATALOG-03**: Catalog reads are served from a Redis cache-aside layer, invalidated on organizer edits
- [ ] **CATALOG-04**: Only events in a "published/live" state are visible to buyers

### Organizer Inventory (INV)

- [ ] **INV-01**: Organizer can create an event with venue, date, and description
- [ ] **INV-02**: Organizer can define a seat map (sections/rows/seats) and pricing tiers for an event
- [ ] **INV-03**: Organizer can transition an event from draft to published ("go live"), after which the seat/tier structure is immutable
- [ ] **INV-04**: Organizer can view/edit their own events only (not other organizers')

### Seat Reservation — Core Value (RESV)

- [ ] **RESV-01**: Buyer can select a specific available seat and place a time-boxed hold on it
- [ ] **RESV-02**: Exactly one buyer wins a hold when many buyers request the same seat concurrently — zero overselling, verified under a ~500-concurrent-request load test on a single seat
- [ ] **RESV-03**: A held seat is enforced via a Redis distributed lock (fast path) backstopped by a Postgres-level constraint/version check (correctness guarantee)
- [ ] **RESV-04**: Buyer sees a visible countdown for how long their hold is valid before it's released
- [ ] **RESV-05**: An expired, unconfirmed hold automatically releases the seat back to the available pool

### Admission Control / Virtual Waiting Room (QUEUE)

- [ ] **QUEUE-01**: High-demand events place buyers into a fair (FIFO) admission queue before they can reach seat selection
- [ ] **QUEUE-02**: Buyers are admitted from the queue at a controlled rate rather than all at once
- [ ] **QUEUE-03**: Buyer can see their approximate queue position/wait

### Checkout & Payment Saga (CHKO)

- [ ] **CHKO-01**: Buyer can submit payment (mocked payment service) for a held seat
- [ ] **CHKO-02**: The mock payment service supports configurable failure injection (fail N%, fail specific inputs, simulate timeout) for testing saga compensation
- [ ] **CHKO-03**: Booking → payment → confirmation is coordinated as a saga; a payment failure triggers compensating release of the held seat
- [ ] **CHKO-04**: Payment/booking submission is idempotent — a retried or duplicate request does not double-charge or double-book
- [ ] **CHKO-05**: A confirmed booking reaches a durable terminal state (confirmed / failed-and-compensated) that downstream features can trust

### Orders & Ticket Issuance (ORD)

- [ ] **ORD-01**: Buyer receives a booking confirmation with a unique booking reference after successful payment
- [ ] **ORD-02**: Buyer can view their own order history (past and upcoming bookings)
- [ ] **ORD-03**: Ticket/booking record is finalized only after a payment-success event is consumed, and duplicate event delivery does not double-issue a ticket

### Cancellation & Refund (CANC)

- [ ] **CANC-01**: Buyer can cancel a confirmed booking within an organizer-defined cancellation window
- [ ] **CANC-02**: Cancellation runs as a compensating saga — payment is (mock) refunded and the seat is returned to the available pool
- [ ] **CANC-03**: A cancelled booking's seat-release is the trigger event for waitlist resolution

### Waitlist (WAIT)

- [ ] **WAIT-01**: Buyer can join a waitlist for a sold-out event
- [ ] **WAIT-02**: A seat-released event (from cancellation) triggers a time-boxed offer to the next waitlisted buyer via Kafka
- [ ] **WAIT-03**: An unclaimed waitlist offer expires and passes to the next person in line

### Notifications (NOTF)

- [ ] **NOTF-01**: Buyer receives a (mocked) notification on booking confirmation, cancellation, and waitlist offer
- [ ] **NOTF-02**: Notification delivery is idempotent — redelivered Kafka events do not send duplicate notifications
- [ ] **NOTF-03**: Failed notification delivery is retried with backoff and routed to a dead-letter path after exhausting retries

### Organizer Dashboard (ORGD)

- [ ] **ORGD-01**: Organizer can view near-real-time units sold, revenue, and remaining capacity for their own events
- [ ] **ORGD-02**: Dashboard reads from a materialized/aggregated view fed by booking events, not the live reservation path
- [ ] **ORGD-03**: Organizer can view a basic report of sales and cancellation rate for their events

### Admin (ADMN)

- [ ] **ADMN-01**: Reservation attempts are rate-limited per user/IP (sliding window or token bucket in Redis)
- [ ] **ADMN-02**: Admin can view simple rule-based abuse flags (e.g. excessive reservation attempts from one source)
- [ ] **ADMN-03**: Admin can view platform-wide sales/capacity reporting across all organizers

### Platform & Operations (PLAT)

- [ ] **PLAT-01**: An API Gateway routes and authenticates requests to backend services
- [ ] **PLAT-02**: Every service exposes Swagger/OpenAPI documentation
- [ ] **PLAT-03**: Every service exposes structured logs and Spring Boot Actuator health/metrics endpoints
- [ ] **PLAT-04**: Requests are traceable across service boundaries (distributed tracing)
- [ ] **PLAT-05**: All services run locally via Docker Compose (Postgres, Kafka, Redis, and app services)
- [ ] **PLAT-06**: Unit tests (JUnit 5/Mockito) and integration tests (Testcontainers) exist for booking, payment-saga, and reservation-locking logic at minimum
- [ ] **PLAT-07**: A Jenkins pipeline builds, tests, and packages the monorepo (backend + frontend) on each change
- [ ] **PLAT-08**: The platform can be deployed to Azure (Container Apps, Azure Database for PostgreSQL, Azure Container Registry, Key Vault for secrets), scoped to free-tier/credit limits and torn down when not in active use

### Frontend (FE)

- [ ] **FE-01**: React app implements the full buyer flow: browse → event detail/seat map → hold → checkout → confirmation → order history → cancel
- [ ] **FE-02**: React app implements the organizer flow: event/seat-map/pricing setup → publish → sales dashboard
- [ ] **FE-03**: Frontend uses React Router for navigation and React Hooks for state/data management, integrating with the backend via the API Gateway
- [ ] **FE-04**: Frontend reflects real-time-ish state (seat availability, hold countdown, queue position) without requiring a manual page refresh

## v2 Requirements

Deferred to future release. Tracked but not in current roadmap.

### Advanced Read/Stream Processing (ADVRD)

- **ADVRD-01**: Dedicated CQRS read-model split for catalog/search vs. the write-heavy booking path (beyond the v1 materialized-view approach)
- **ADVRD-02**: Kafka Streams-based real-time sales analytics (rolling counts, sold/remaining gauges) beyond simple event-consumed aggregation

### Reliability Depth (RELDP)

- **RELDP-01**: Scheduled/delayed hold-expiry event pattern as a complement to Redis TTL (for systems where TTL eviction alone isn't reliable enough)

## Out of Scope

Explicitly excluded. Documented to prevent scope creep.

| Feature | Reason |
|---------|--------|
| Real payment gateway integration (Stripe/Razorpay live charges) | Compliance/real-money overhead; a mock payment service with failure injection teaches the same saga/retry logic with full control over failure scenarios |
| Dynamic/surge pricing engine | Real-world consumer backlash is well documented; architecturally conflicts with the chosen static organizer-defined pricing tiers; orthogonal to the concurrency/distributed-systems learning goals |
| ML-based/heavy fraud detection (device fingerprinting, behavioral scoring, CAPTCHA) | Separate discipline (ML/fraud modeling) that would consume timeline without teaching backend/distributed-systems skills; simple rule-based rate limiting covers the concept |
| Secondary/peer-to-peer ticket resale marketplace | Introduces an entire second marketplace domain (escrow, ownership transfer, new fraud surface) unrelated to the flash-sale concurrency problem |
| Native mobile apps (iOS/Android) | Doubles frontend surface area for zero additional backend/distributed-systems learning value |
| Recommendation engine / personalization | ML/personalization is orthogonal to the concurrency/eventing/saga learning goals |
| Pixel-accurate interactive venue seat map (canvas/SVG rendering) | Pure frontend-rendering effort with no backend/concurrency learning value; a structured seat-grid model is sufficient |
| Multi-currency / multi-region / i18n | Its own deep rabbit hole (rounding, FX, locale) unrelated to concurrency, the actual point of this project |
| Social features (reviews, sharing, gamification) | No distributed-systems learning value; dilutes the interview narrative |
| Live chat / customer-service ticketing system | Entirely orthogonal subsystem to the event-ticket workflow |
| Always-on 24/7 production hosting | Conflicts with the Azure free-tier/credits budget constraint; deploy for scoped demo windows instead |

## Traceability

Populated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| AUTH-01 | Phase 1 | Pending |
| AUTH-02 | Phase 1 | Pending |
| AUTH-03 | Phase 1 | Pending |
| AUTH-04 | Phase 1 | Pending |
| AUTH-05 | Phase 1 | Pending |
| CATALOG-01 | Phase 2 | Pending |
| CATALOG-02 | Phase 2 | Pending |
| CATALOG-03 | Phase 2 | Pending |
| CATALOG-04 | Phase 2 | Pending |
| INV-01 | Phase 2 | Pending |
| INV-02 | Phase 2 | Pending |
| INV-03 | Phase 2 | Pending |
| INV-04 | Phase 2 | Pending |
| RESV-01 | Phase 3 | Pending |
| RESV-02 | Phase 3 | Pending |
| RESV-03 | Phase 3 | Pending |
| RESV-04 | Phase 3 | Pending |
| RESV-05 | Phase 3 | Pending |
| QUEUE-01 | Phase 3 | Pending |
| QUEUE-02 | Phase 3 | Pending |
| QUEUE-03 | Phase 3 | Pending |
| CHKO-01 | Phase 4 | Pending |
| CHKO-02 | Phase 4 | Pending |
| CHKO-03 | Phase 4 | Pending |
| CHKO-04 | Phase 4 | Pending |
| CHKO-05 | Phase 4 | Pending |
| ORD-01 | Phase 4 | Pending |
| ORD-02 | Phase 4 | Pending |
| ORD-03 | Phase 4 | Pending |
| CANC-01 | Phase 5 | Pending |
| CANC-02 | Phase 5 | Pending |
| CANC-03 | Phase 5 | Pending |
| WAIT-01 | Phase 5 | Pending |
| WAIT-02 | Phase 5 | Pending |
| WAIT-03 | Phase 5 | Pending |
| NOTF-01 | Phase 5 | Pending |
| NOTF-02 | Phase 5 | Pending |
| NOTF-03 | Phase 5 | Pending |
| ORGD-01 | Phase 6 | Pending |
| ORGD-02 | Phase 6 | Pending |
| ORGD-03 | Phase 6 | Pending |
| ADMN-01 | Phase 6 | Pending |
| ADMN-02 | Phase 6 | Pending |
| ADMN-03 | Phase 6 | Pending |
| PLAT-01 | Phase 1 | Pending |
| PLAT-02 | Phase 1 | Pending |
| PLAT-03 | Phase 1 | Pending |
| PLAT-04 | Phase 8 | Pending |
| PLAT-05 | Phase 1 | Pending |
| PLAT-06 | Phase 4 | Pending |
| PLAT-07 | Phase 8 | Pending |
| PLAT-08 | Phase 8 | Pending |
| FE-01 | Phase 7 | Pending |
| FE-02 | Phase 7 | Pending |
| FE-03 | Phase 7 | Pending |
| FE-04 | Phase 7 | Pending |

**Coverage:**
- v1 requirements: 56 total (full enumeration of REQ-IDs above; corrected from the initial ~54 estimate)
- Mapped to phases: 56/56 ✓
- Unmapped: 0

---
*Requirements defined: 2026-07-21*
*Last updated: 2026-07-21 after roadmap creation (ROADMAP.md, 8 phases, 100% v1 coverage)*
