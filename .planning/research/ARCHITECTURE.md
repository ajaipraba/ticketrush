# Architecture Research

**Domain:** Distributed event-ticketing / flash-sale seat reservation platform
**Researched:** 2026-07-21
**Confidence:** MEDIUM — patterns are consistent and well-corroborated across independent system-design sources (Hello Interview, Grokking the System Design, ad-hoc engineering blogs) and mainstream microservices literature (microservices.io, Kai Waehner, Alibaba Cloud); no single source is a primary vendor doc for this exact stack, so treat concrete numbers (TTL minutes, RPS figures) as illustrative industry convention, not measured fact.

## Standard Architecture

### System Overview

```
┌───────────────────────────────────────────────────────────────────────────┐
│                              CLIENTS                                       │
│         React web app (buyer flow)   │   React web app (organizer flow)    │
└───────────────────────────┬─────────────────────────────┬────────────────┘
                             │ REST (HTTPS/JSON)           │
┌────────────────────────────▼─────────────────────────────▼───────────────┐
│                          API GATEWAY (Spring Cloud Gateway)                │
│  - JWT/OAuth2 validation & propagation   - Rate limiting / virtual queue   │
│  - Request routing to services           - Response aggregation (light)   │
└───┬───────────┬───────────────┬───────────────┬───────────────┬──────────┘
    │ REST       │ REST          │ REST           │ REST           │ REST
┌───▼─────┐ ┌────▼──────┐ ┌──────▼───────┐ ┌───────▼───────┐ ┌─────▼──────┐
│  Auth/  │ │  Catalog   │ │  Booking /   │ │   Payment     │ │Notification│
│  User   │ │ (events,   │ │ Reservation  │ │  (mock/sim)   │ │  Service   │
│ Service │ │ venues,    │ │  Service     │ │   Service     │ │            │
│         │ │ seat maps) │ │ (Core Value) │ │               │ │            │
└───┬─────┘ └────┬───────┘ └──────┬───────┘ └───────┬───────┘ └─────┬──────┘
    │             │                │ pub/sub events   │ pub/sub events│
    │             │        ┌────────▼──────────────────▼───────────────▼───┐
    │             │        │              KAFKA (event backbone)            │
    │             │        │  seat.reserved / booking.confirmed / booking.  │
    │             │        │  cancelled / payment.failed / waitlist.notify  │
    │             │        └────────┬──────────────────┬───────────────┬───┘
    │             │                 │                  │               │
┌───▼─────┐ ┌────▼───────┐ ┌────────▼───────┐  ┌───────▼────────┐ ┌───▼────┐
│ Postgres│ │ Postgres   │ │  Postgres +     │  │  Postgres       │ │ Waitlist│
│ (users) │ │ (catalog,  │ │  Redis (locks,  │  │  (mock ledger)  │ │ Service │
│         │ │ read cache)│ │  cache, TTL     │  │                 │ │(async,  │
│         │ │            │ │  holds)         │  │                 │ │ Kafka-  │
│         │ │            │ │                 │  │                 │ │ driven) │
└─────────┘ └────────────┘ └────────────────┘  └─────────────────┘ └────────┘
```

Redis sits beside Catalog (read-through cache for hot event/seat-map reads) and beside Booking/Reservation (distributed lock + TTL hold state) — two distinct jobs on one technology, not a single blurred purpose.

### Component Responsibilities

| Component | Responsibility | Typical Implementation |
|-----------|----------------|------------------------|
| API Gateway | Single entry point: authn/authz enforcement, rate limiting, virtual-queue admission during flash sales, routing to services, TLS termination | Spring Cloud Gateway; JWT filter; Redis-backed token bucket / sliding window rate limiter |
| Auth/User Service | Identity, JWT/OAuth2 issuance, RBAC (buyer/organizer/admin), user profile | Spring Security + Spring Authorization Server or JJWT-based issuer; Postgres for users/roles |
| Catalog Service | Events, venues, showtimes, seat maps, pricing tiers; organizer CRUD for events/inventory | Spring Boot REST; Postgres as source of truth; Redis cache for hot reads (read:write ratio is heavily read-skewed) |
| Booking/Reservation Service | **The Core Value.** Owns seat-state machine (available → held → booked), acquires/releases distributed locks, enforces one-seat-one-buyer, emits saga events, orchestrates the booking→payment→confirmation flow | Spring Boot; Postgres (seat/booking rows, optimistic version column); Redis (Redisson distributed lock with TTL) |
| Payment Service | Simulated payment authorization/capture/refund with deliberate configurable failure modes (to exercise saga compensation) | Spring Boot REST; Postgres ledger; no real PSP integration (explicitly out of scope) |
| Notification Service | Consumes async events (booking confirmed, seat released, waitlist slot opened) and delivers email/in-app notices | Kafka consumer; templated notification sender (log/email stub) |
| Waitlist Service | Registers interest for sold-out events; consumes `seat.released`/`booking.cancelled` events; offers seat to next-in-line with its own short TTL hold | Kafka consumer + producer; Postgres for waitlist entries |
| Admin/Reporting | Sales metrics, capacity, basic fraud/abuse signals | Reads from Postgres (read replicas or materialized views) + Kafka event stream for near-real-time metrics; can be a thin module inside Catalog/Booking rather than its own service until proven necessary |

**Boundary judgment call (meaningful-services-only constraint):** 6 services is the right count for this domain — Auth, Catalog, Booking/Reservation, Payment, Notification, Waitlist. Do **not** split Notification and Waitlist further, and do **not** carve out a separate "Admin Service" or "Search Service" at MVP scale — those are read-side concerns that can live as endpoints on Catalog/Booking until there's a real reason (independent scaling, independent team, independent deploy cadence) to split them out. Ticketmaster-scale case studies mention a dedicated Search service, but that's justified by their read:write ratio (~100:1) and multi-region scale — at this project's scale, Catalog's cached reads suffice.

## Recommended Project Structure

```
ticketrush/                         # Maven multi-module monorepo
├── services/
│   ├── auth-service/               # User identity, JWT/OAuth2, RBAC
│   ├── catalog-service/            # Events, venues, seat maps, pricing
│   ├── booking-service/            # Reservation state machine, saga orchestrator, Redis locks
│   ├── payment-service/            # Simulated payment authorize/capture/refund
│   ├── notification-service/       # Kafka consumer → email/in-app notices
│   └── waitlist-service/           # Sold-out interest queue, async offer flow
├── gateway/
│   └── api-gateway/                # Spring Cloud Gateway, JWT filter, rate limiting
├── common/
│   ├── common-events/              # Shared Kafka event schemas (Avro/JSON + versioning)
│   ├── common-web/                 # Shared exception handling, correlation-id filter
│   └── common-security/            # Shared JWT validation utilities
├── infra/
│   └── docker-compose.yml          # Postgres (per-service DBs or schemas), Redis, Kafka, Zookeeper/KRaft
├── frontend/
│   └── (React app: buyer + organizer flows)
└── pom.xml                         # Parent POM
```

### Structure Rationale

- **services/**: each service is an independently deployable Maven module with its own `Application` class, own Postgres schema (database-per-service, even if colocated in one Postgres instance during local dev) — this is what makes the saga/compensation and Kafka boundaries real rather than simulated.
- **common-events/**: shared event contracts (e.g. `SeatReserved`, `PaymentFailed`, `BookingConfirmed`) live in one module so producers and consumers can't silently drift — version these from day one since event schema evolution is a real production pitfall.
- **gateway/**: kept separate from `services/` since it's infrastructure/routing, not a business capability, and typically has a different deploy/scaling profile (thin, stateless, high fan-out).

## Architectural Patterns

### Pattern 1: Reservation State Machine with Redis-Backed TTL Hold

**What:** Seat/ticket has an explicit lifecycle: `AVAILABLE → HELD (TTL) → BOOKED` (or back to `AVAILABLE` on expiry/cancellation). The hold is represented both as a Redis key with TTL (the fast, contended path) and a Postgres row with a `PENDING` status + `held_until` timestamp (the durable source of truth).
**When to use:** Any resource with (a) high read concurrency to check availability, (b) short exclusive-hold semantics during checkout, (c) need for automatic cleanup without a polling cron.
**Trade-offs:** Adds Redis as a hard dependency on the critical path (must be HA in production); requires careful handling of the "lock acquired but app crashed before DB write" case (mitigated by short TTL + reconciliation).

**Example:**
```java
// Booking Service — seat hold via Redisson
RLock lock = redissonClient.getLock("seat-lock:" + eventId + ":" + seatId);
boolean acquired = lock.tryLock(0, 300, TimeUnit.SECONDS); // fail fast, 5-min TTL
if (!acquired) {
    throw new SeatUnavailableException(seatId);
}
try {
    Reservation r = reservationRepo.save(new Reservation(seatId, userId, PENDING, now().plusMinutes(5)));
    kafkaTemplate.send("seat.reserved", new SeatReservedEvent(r.getId(), seatId, userId));
} finally {
    // lock is released either by explicit unlock on success/failure path,
    // or naturally expires via Redisson's leaseTime if the process dies
}
```

### Pattern 2: Orchestrated Saga for Booking → Payment → Confirmation

**What:** A single **Booking Orchestrator** (inside the Booking/Reservation service) drives the multi-step transaction explicitly: hold seat → call Payment (sync or via request/reply over Kafka) → on success, confirm booking + emit `booking.confirmed`; on failure, run compensating action (release seat, emit `seat.released`).
**When to use:** Core money-path transactions with a small, well-known number of steps where you need explicit visibility into "which step failed" and centralized compensation logic — exactly this project's booking flow.
**Trade-offs:** Orchestrator becomes a hotspot / single point of logic (acceptable here — it's still horizontally scalable, it's not a SPOF, just a concentration of responsibility); simpler to debug and test than pure choreography for a 3-4 step flow; less "elegant" architecturally than choreography but far more defensible in an interview ("I chose orchestration because the saga has a small number of steps and I needed explicit compensation logic, not a network of implicit event listeners").

**Example (orchestration, not pure choreography):**
```java
// Booking Orchestrator (inside Booking Service)
public void confirmBooking(BookingId id) {
    try {
        PaymentResult result = paymentClient.charge(id, amount); // sync REST call
        if (result.isSuccess()) {
            bookingRepo.markConfirmed(id);
            kafkaTemplate.send("booking.confirmed", new BookingConfirmedEvent(id));
        } else {
            compensateReleaseSeat(id);
        }
    } catch (PaymentServiceException e) {
        compensateReleaseSeat(id); // seat release + booking.cancelled event
    }
}
```

### Pattern 3: Transactional Outbox for Reliable Kafka Publishing

**What:** Instead of writing to Postgres and publishing to Kafka as two separate operations (the classic dual-write problem — commit succeeds but publish fails, or vice versa), write the event into an `outbox` table in the *same* local transaction as the business write; a relay process (Debezium CDC, or a simple polling publisher) reads the outbox and publishes to Kafka, then marks it sent.
**When to use:** Any service-boundary event that must not be silently lost — `booking.confirmed`, `seat.released`, `payment.failed` all qualify, since a lost event here means a stuck reservation or an unresolved compensation.
**Trade-offs:** Adds an outbox table + relay process per service (more moving parts) but is the only way to guarantee at-least-once event delivery without a distributed transaction coordinator. For a learning project, a simple scheduled poller is enough — Debezium/CDC is the production-grade version worth knowing about but likely overkill for this scope; call it out as a stretch/optional deep-dive.

## Data Flow

### Core Booking Saga (the load-bearing flow)

```
[Buyer clicks "Reserve Seat"]
    ↓ REST (via API Gateway)
[Booking Service]
    1. Redisson tryLock(seat-lock:{eventId}:{seatId}, TTL=5min)  ── fails fast if held
    2. INSERT reservation (status=PENDING, held_until=now+5m) into Postgres
    3. Outbox write: seat.reserved event (same local tx)
    ↓ (outbox relay publishes)
[Kafka: seat.reserved] → Notification Service (optional "seat held" UX ping), Analytics
    ↓
[Buyer submits payment details]
    ↓ REST (synchronous — buyer is waiting for a result, needs immediate feedback)
[Booking Orchestrator] → [Payment Service] (REST call: charge)
    ↓
    ├─ SUCCESS → UPDATE reservation status=BOOKED (optimistic version check)
    │            → Outbox write: booking.confirmed
    │            → Kafka: booking.confirmed → Notification Service (send e-ticket email),
    │                                          Admin/analytics consumer
    │            → Redisson lock released explicitly
    │
    └─ FAILURE or TTL expiry (background reconciler / Redis key expiry listener)
                 → UPDATE reservation status=CANCELLED
                 → Outbox write: seat.released
                 → Kafka: seat.released → Waitlist Service (offer to next in line),
                                           Catalog cache invalidation
                 → Redisson lock released (or already auto-expired)
```

**Why REST for the payment call and Kafka for everything downstream:** the buyer is on a live checkout screen waiting for "did my card work" — that's a genuine synchronous request/response need (low latency, immediate answer required, one caller one callee). Everything *after* the outcome is known (notify, update waitlist, feed analytics) is fan-out to services that don't block the buyer and don't need to know about each other — that's exactly what Kafka is for. This is the single clearest REST-vs-Kafka decision boundary in the whole system, and it doubles as the interview answer to "why did you use both."

### Key Data Flows

1. **Catalog read path (cache-aside):** Buyer browses events → Catalog Service checks Redis cache → on miss, reads Postgres, populates cache with short TTL (seconds-to-minutes for seat-map availability counts, longer for static venue/event metadata) → returns to Gateway → client.
2. **Waitlist resolution (pure choreography — correctly so):** `seat.released` event → Waitlist Service picks next entry → creates its own short-TTL hold + emits `waitlist.offer.sent` → Notification Service emails the buyer → buyer either completes booking (re-enters the main saga) or offer expires → `waitlist.offer.expired` → next entry is tried. This is genuinely decentralized, no orchestrator needed, because there's no compensation logic — just a chain of independent reactions.

## Seat-Locking Mechanism — Concrete Recommendation

This is the project's Core Value, so the comparison must be specific, not generic.

| Approach | Mechanism | Behavior under 10K concurrent buyers for 1 seat | Verdict for this project |
|---|---|---|---|
| **DB pessimistic locking** (`SELECT ... FOR UPDATE`) | Row lock held for transaction duration | 9,999 requests block on the DB connection pool waiting for the lock; connection pool exhausts fast (Postgres default ~100 connections); holding a lock across "user is filling out a payment form" is catastrophic — locks would need to span minutes, not milliseconds | **Reject** for the hold step. Still fine as a *last-line* safeguard at the final commit (short-lived, milliseconds) but never as the primary hold mechanism — this is the single most common wrong-first-instinct in this domain and worth explicitly calling out as an anti-pattern. |
| **Optimistic locking** (version column, retry on conflict) | No lock; write includes `WHERE version = X`; conflict → retry or fail | Under true flash-sale contention (thousands racing the same row at the same millisecond), nearly all but one attempt conflict and retry, producing a retry storm that wastes CPU/DB round-trips quadratically as failed attempts pile up | **Reject** as the primary hold mechanism for the *same seat, same instant* case; **keep** as the final safety-net check when converting a hold to a confirmed booking (defends against the rare race where two processes both believe they hold a valid lock — e.g., after a lock TTL edge case). |
| **Redis distributed lock (Redisson)** `SET NX EX` / `RLock.tryLock` | Atomic single-key acquire, sub-millisecond, auto-expiring TTL, no polling required | 9,999 requests get an immediate "seat unavailable" response (fail-fast, good UX) instead of blocking; one request proceeds to create the durable PENDING reservation | **This is the recommended primary mechanism.** It is the consensus pattern across every ticketing system-design writeup found in research, and it is exactly what the project's own decision to use "Redis for distributed locking" already committed to — this research confirms that instinct was correct. |
| **Queue-based serialization** (all reservation attempts for an event funneled through a single ordered queue/partition) | A Kafka partition-per-event (or per hot-seat) forces strict ordering; a consumer processes reservation attempts one at a time | Removes contention entirely (no races because there's no concurrency at the point of decision) but adds latency and complexity, and doesn't map cleanly onto "buyer is waiting synchronously for seat availability, not submitting to a queue and polling" | **Not recommended as primary mechanism for seat-level locking** in this project — it fits better for the *virtual waiting room* (admission control, see below), not for the seat-decision itself, where buyers expect an instant yes/no. |
| **Reservation-with-TTL** (the pattern, not a distinct lock tech) | This is the *design pattern* that Redis lock + Postgres PENDING-status + `held_until` timestamp together implement | — | **This is the design pattern to build**, implemented using Redis for the lock/TTL and Postgres for the durable state — not a competing alternative to the Redis-lock row above, but the composition of it. |

**Concrete recommendation for TicketRush specifically:**
1. Primary hold: **Redisson distributed lock**, `tryLock(waitTime=0, leaseTime=5min)` — fail-fast (no blocking wait) because a buyer who can't get the seat should see "unavailable" in milliseconds, not queue.
2. Durable mirror: Postgres `reservation` row with `status=PENDING`, `held_until`, and an integer `version` column.
3. Final commit safety net: when converting PENDING → BOOKED after payment success, do the UPDATE with an optimistic `WHERE version = :expectedVersion` check — this catches the theoretical edge case where the Redis lock TTL fired early/late relative to the DB state (network partition, GC pause, clock drift). This is the "belt and suspenders" detail that shows production maturity in an interview.
4. Expiry: rely on Redis TTL for lock release (no cron); run a lightweight reconciliation job (or a Redis keyspace-notification listener) that flips any Postgres reservation still `PENDING` past `held_until` back to `CANCELLED` and emits `seat.released` — this covers the case where the app crashed between "TTL fired" and "DB updated."
5. Virtual waiting room / admission control at the Gateway is a **separate, complementary** concern from seat-locking — it controls *how many buyers reach the booking endpoint per second* (protects the DB/Redis from a stampede), while the Redis lock controls *who wins a specific contested seat*. Build the lock first; the waiting room is worth adding once the lock mechanism is proven, and can be deferred to a later phase without weakening the Core Value guarantee.

## Scaling Considerations

| Scale | Architecture Adjustments |
|-------|--------------------------|
| Local dev / demo (single Docker Compose host, low concurrent users) | Everything as described above already works; single Postgres instance with one schema per service is fine; single-node Redis; single-broker Kafka (KRaft mode, no Zookeeper needed) |
| Portfolio-demo flash-sale simulation (hundreds to low-thousands of simulated concurrent requests via a load-test tool) | This is the realistic ceiling for this project — the interesting engineering is proving the *lock correctness* under this load (e.g., JMeter/Gatling hitting one seat with 500-1000 concurrent threads), not raw infra scale. Redis single instance is fine; connection pool sizing on Postgres and Kafka consumer concurrency become the visible bottlenecks worth tuning and explaining. |
| Hypothetical "real Ticketmaster scale" (100K+ RPS, multi-region) | Out of scope for this project by design (see PROJECT.md constraints), but worth knowing for interview framing: Redis Cluster/Sentinel for HA, read replicas + CDN caching for catalog, Kafka partitioning by event ID for parallelism, virtual waiting room becomes mandatory rather than optional, multi-region active-active with regional seat sharding. |

### Scaling Priorities

1. **First bottleneck (will actually show up in this project's demo/load-test):** Postgres connection pool + row contention on the seat/reservation table during the load test — mitigated by the Redis-lock-first design (DB only sees the one winning writer's traffic, not all 500-1000 contenders).
2. **Second bottleneck:** Kafka consumer lag on Notification/Waitlist if a demo generates a burst of `booking.confirmed`/`seat.released` events faster than consumers process them — mitigated by keeping consumers cheap (fire-and-forget email stub) and using consumer groups with enough partitions to parallelize.

## Anti-Patterns

### Anti-Pattern 1: Using DB Row-Level Locks as the Primary Seat Hold

**What people do:** Reach for `SELECT ... FOR UPDATE` because it's the familiar, already-known-tool (JDBC/Hibernate) way to prevent two writers touching the same row.
**Why it's wrong:** The lock must be held for the *entire buyer checkout duration* (filling payment form = seconds to minutes), not the duration of a single fast transaction. That ties up a DB connection per contending buyer and creates exactly the connection-pool exhaustion and poor fail-slow UX the research consistently flags.
**Do this instead:** Redis distributed lock with TTL for the hold; DB row lock (if used at all) only for the final, millisecond-duration commit step.

### Anti-Pattern 2: Kafka as a Universal RPC Replacement

**What people do:** Once Kafka is in the stack, route *everything* through it, including "does this seat exist" reads or "charge this card and tell me now" calls, because "microservices should use events."
**Why it's wrong:** Request/reply-over-Kafka adds correlation-ID plumbing, timeout handling, and consumer-group complexity for interactions that are fundamentally synchronous — the buyer is on a live screen waiting for one specific answer from one specific service. This is explicitly the mistake the project's own Key Decisions table already flags as a risk to avoid.
**Do this instead:** REST for anything where a specific caller needs a specific, timely answer to proceed (catalog reads, seat-lock decision, payment charge, auth checks); Kafka for anything that's genuinely a broadcast/fan-out/decoupled reaction (confirmations, waitlist, notifications, analytics).

### Anti-Pattern 3: Choreography for the Money-Path Saga

**What people do:** Build the booking→payment→confirmation flow as a chain of "service A publishes event, service B reacts and publishes its own event, service C reacts..." because choreography is touted as more "decoupled" and more "microservices-native."
**Why it's wrong:** With only 2-3 steps and a hard requirement for compensation on failure, pure choreography scatters the "what happens if payment fails" logic across multiple services' event handlers, making the failure path hard to trace, test, and reason about — exactly the kind of implicit coupling-via-events that's a known saga anti-pattern for short, well-defined transactions.
**Do this instead:** Orchestrate the core saga from the Booking service (it already owns the state machine); reserve choreography for the genuinely decoupled reactions downstream of a known outcome (waitlist, notifications).

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|---------------------|-------|
| Mock Payment Service | Internal REST call (synchronous) from Booking Orchestrator | Deliberately simulated, not a real PSP — build in configurable failure modes (timeout, decline, success) specifically to exercise the saga's compensation path, which is the actual learning goal here |
| (Future/optional) Email provider | Kafka consumer in Notification Service → outbound REST/SMTP call | Keep this at the edge; a failure here should never roll back a confirmed booking — notification failures are best-effort, not saga steps |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| API Gateway ↔ all services | REST (synchronous) | Gateway never talks to Kafka directly; it's a routing/auth/rate-limit layer only |
| Booking Service ↔ Payment Service | REST (synchronous) | Buyer is waiting live; needs an immediate success/fail/timeout answer |
| Booking Service → Kafka (outbox) | Async publish (via outbox relay) | `seat.reserved`, `booking.confirmed`, `seat.released`, `booking.cancelled` |
| Kafka → Notification Service | Async consume | Fire-and-forget; failures here are logged, retried, never block the saga |
| Kafka → Waitlist Service | Async consume + produce | Reacts to `seat.released`; produces its own `waitlist.offer.sent` / `waitlist.offer.expired` |
| Booking Service ↔ Redis | Direct client (Redisson) | Distributed lock + TTL hold state; not exposed as a service boundary, it's an infra dependency |
| Catalog Service ↔ Redis | Direct client (cache-aside) | Separate purpose from Booking's Redis usage — same technology, two genuinely different jobs |

## Suggested Build Order

Given the dependency graph, build in this order — each step is a defensible, demoable increment and unlocks the next:

1. **Auth/User Service + API Gateway skeleton** — nothing else can be meaningfully demoed or secured without JWT issuance/validation and a routing entry point; also the lowest-risk service to get comfortable with the monorepo/Docker Compose setup before tackling harder concurrency problems.
2. **Catalog Service (events, venues, seat maps, pricing)** — read-heavy, no concurrency-control complexity yet; establishes the domain model (event → showtime → seat map → seat) that Booking depends on; add Redis cache-aside here first (lower-stakes way to learn Redis before using it for locking).
3. **Booking/Reservation Service — the Core Value, built in two sub-stages:**
   a. Seat state machine + Redis distributed lock (Redisson) + Postgres PENDING reservation + TTL expiry reconciliation, proven correct under concurrent load-test *before* touching payment at all (this isolates and de-risks the hardest problem first, with the fewest moving parts).
   b. Wire in the Booking Orchestrator's payment step once locking is proven.
4. **Payment Service (mock)** — needed as soon as 3b starts; keep it deliberately simple with injectable failure modes so the saga's compensation path can be exercised and demonstrated.
5. **Kafka backbone + Transactional Outbox in Booking Service** — introduce eventing once the synchronous booking→payment path works end-to-end; this is the natural point to add `seat.reserved`/`booking.confirmed`/`seat.released` events without having eventing complexity confound the locking-correctness work in step 3.
6. **Notification Service** — first Kafka *consumer*; simplest possible consumer (log/email stub) to prove the async pipe works before building anything more complex on top of it.
7. **Waitlist Service** — second Kafka consumer, reacting to `seat.released`; naturally depends on the event backbone from step 5 and demonstrates pure choreography correctly scoped to a genuinely decoupled concern.
8. **Admin/reporting surface + observability (tracing, metrics, structured logs)** — layer in once the core flow is stable; retrofitting tracing after the fact is a good, realistic exercise but observability instrumentation (correlation IDs, structured logging) should ideally be seeded from step 1 as a cross-cutting concern, not bolted on at the very end.
9. **React frontend (buyer flow, then organizer flow)** — can start in parallel once Catalog + Auth exist (step 2), but the seat-select/checkout screens that exercise the TTL hold UX (countdown timer, "seat no longer available" handling) can't be meaningfully built until step 3 is done.
10. **Containerized CI/CD + Azure deployment** — last, and intentionally so — this is deploy/ops learning that should wrap a working system, not gate building one; scoped tightly per the project's cost constraints.

**Why this order, explicitly:** it front-loads the single hardest, most novel problem (distributed seat locking, the project's whole reason for existing) as early as dependencies allow (step 3a), rather than saving it for last after momentum/time is spent on CRUD scaffolding — and it defers the Kafka/eventing layer until *after* the synchronous core saga works, so that eventing bugs and locking bugs are never debugged simultaneously.

## Sources

- [Understanding the Saga Pattern in Microservices — Medium](https://vipulkumarsviit.medium.com/understanding-the-saga-pattern-in-microservices-105d021ccc28)
- [Microservices.io — Pattern: Saga](https://microservices.io/patterns/data/saga.html)
- [Saga Orchestration vs Choreography — Temporal](https://temporal.io/blog/to-choreograph-or-orchestrate-your-saga-that-is-the-question)
- [Choreography vs. Orchestration in Microservices — Medium (Ultimate Systems Design)](https://medium.com/ultimate-systems-design-and-building/choreography-vs-orchestration-in-microservices-which-saga-strategy-should-you-choose-be0bb700a1d2)
- [Design a Ticket Booking Site Like Ticketmaster — Hello Interview](https://www.hellointerview.com/learn/system-design/answer-keys/ticketmaster)
- [Ticketmaster System Design: Building a platform that survives million-user stampedes — Grokking the System Design](https://grokkingthesystemdesign.com/guides/ticketmaster-system-design/)
- [How Ticket Booking Systems Handle 50,000 People Fighting for One Seat — Ajit Singh](https://singhajit.com/ticket-booking-system-design/)
- [Avoiding Double Booking with Redis — Medium](https://cgorale111.medium.com/avoiding-double-booking-with-redis-aca66fefcce3)
- [Distributed Locking: Preventing Race Conditions Across Microservices — DEV Community](https://dev.to/young_gao/distributed-locking-preventing-race-conditions-across-services-2e35)
- [Implementation Principles and Best Practices of Distributed Lock — Alibaba Cloud Community](https://www.alibabacloud.com/blog/implementation-principles-and-best-practices-of-distributed-lock_600811)
- [How the Ticketmaster Queue Works — Ticketmaster Blog](https://blog.ticketmaster.com/how-ticketmaster-queue-works/)
- [When to use Request-Response with Apache Kafka? — Kai Waehner](https://www.kai-waehner.de/blog/2022/06/03/apache-kafka-request-response-vs-cqrs-event-sourcing/)
- [API Gateway Design: Auth, Rate Limiting, Routing, and BFF Patterns — CalibreOS](https://www.calibreos.com/learn/hld-api-gateway)
- [Outbox Pattern for Reliable Event Publishing — Conduktor](https://www.conduktor.io/glossary/outbox-pattern-for-reliable-event-publishing)
- [Transactional Outbox Pattern: Never Lose an Event Again — Ajit Singh](https://singhajit.com/transactional-outbox-pattern/)
- [PostgreSQL Docs — Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
- [SELECT FOR UPDATE - Reduce Contention and Avoid Deadlocks — Stormatics](https://stormatics.tech/blogs/select-for-update-in-postgresql)

---
*Architecture research for: Distributed event-ticketing / flash-sale seat reservation platform (TicketRush)*
*Researched: 2026-07-21*
