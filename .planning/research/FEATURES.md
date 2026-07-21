# Feature Research

**Domain:** Distributed event-ticketing / reservation platform (concerts, movies, sports — flash-sale seat booking)
**Researched:** 2026-07-21
**Confidence:** MEDIUM-HIGH (domain is extremely well-documented via public system-design writeups on BookMyShow/Ticketmaster/Eventbrite architecture; feature lists cross-checked across multiple independent sources; engineering-challenge mapping is my own synthesis against the project's stated stack, not sourced from a single authority)

> **Reading note:** This is a project-based learning build, not a commercial product (see PROJECT.md). "User Value" in the tables below should be read as **"credibility as a realistic ticketing platform + pedagogical value for the stated Java/Spring/Kafka/Redis/distributed-systems learning goals"** — not commercial adoption/revenue value. Every feature is scored primarily on whether it exercises a genuine engineering challenge, secondarily on end-user completeness.

## Feature Landscape

### Table Stakes (Users Expect These)

Features any credible ticketing MVP must have — buyer, organizer, admin, and platform concerns combined. Missing these = the product doesn't feel like a real ticketing platform, or the core value ("no seat sold twice") can't actually be demonstrated end-to-end.

| Feature | Why Expected | Complexity | Primary Engineering Challenge | Notes |
|---------|--------------|------------|-------------------------------|-------|
| Event catalog & discovery (browse/search/filter by date, venue, category) | Baseline entry point to any ticketing product — buyers can't book what they can't find | LOW-MEDIUM | **Caching** — read-heavy, low-volatility data; cache-aside pattern in Redis with invalidation on organizer edits | Simple REST + Postgres full-text/filter query is enough; don't over-engineer search (no Elasticsearch needed at this scale) |
| Seat map / seat selection (structured row-section-seat grid, tiered pricing) | Buyers expect to see which specific seats/slots are available and pick one, not just buy a generic "1 ticket" | MEDIUM | **Concurrency (read side)** — many buyers viewing the same seat map simultaneously, availability must reflect near-real-time state without hammering the primary DB | Per PROJECT.md scope: structured grid model, not pixel-accurate SVG/canvas venue art |
| High-concurrency seat/ticket reservation (hold with TTL, zero overselling) | This is the entire reason the domain was chosen — a ticket must never be sold to two buyers under load | HIGH | **Distributed locking + concurrency control** — Redis `SET NX EX` / Redlock for the hold, plus DB-level optimistic locking (version column) or unique constraint as the final consistency backstop | This is the project's Core Value; it should be the first phase and the most heavily tested/load-tested feature |
| Checkout → payment → confirmation flow | Buyers expect a linear flow: select seat → pay → get confirmation | MEDIUM-HIGH | **Distributed transactions (Saga)** — booking, payment (mocked), and notification are separate concerns/services that must reach a consistent end state without 2PC | Failure at the payment step must trigger a compensating action (seat auto-released) — this is the saga's whole point |
| Order confirmation & ticket issuance (booking reference / QR-style code) | Buyers need proof of purchase they can look up later | LOW-MEDIUM | **Eventual consistency** — ticket/booking record should only be finalized after a payment-success event is consumed, not synchronously inline with the payment call | Idempotent event consumption matters here (duplicate delivery must not double-issue) |
| Order history / booking lookup | Buyers expect to see past and upcoming bookings | LOW | Straightforward read model; candidate for a simple CQRS-style read table if booking writes get complex | Low engineering novelty but required for credibility and for the cancellation flow to have something to act on |
| Cancellation & refund flow | Buyers expect to be able to cancel and have the seat/money returned | MEDIUM-HIGH | **Compensating transactions** — reversing a saga that already partially completed; releasing inventory back into the pool and invalidating any cached availability | This is what makes the waitlist feature possible — a cancellation is the event that triggers waitlist resolution |
| Waitlist / notify-me for sold-out events | Buyers expect *some* recourse when an event is sold out rather than a dead end | MEDIUM-HIGH | **Event-driven / async processing** — Kafka consumer reacting to seat-released events, matching against a FIFO (or priority) waitlist, issuing a time-boxed offer before moving to the next person | This is the single best "why Kafka" feature in the whole feature set — cleanly synchronous alternatives don't fit this use case |
| Multi-role auth (buyer / organizer / admin, JWT/OAuth2 + RBAC) | Every other role-specific feature (organizer tools, admin dashboard) is meaningless without it | MEDIUM | **Security / distributed auth** — stateless JWT validated consistently across services, role-based endpoint authorization, refresh-token handling | Foundational — must exist before organizer or admin features can be built; not a novel concurrency problem but a hard prerequisite |
| Organizer event & inventory setup (create event, define seat map, set pricing tiers) | Organizers need a way to get inventory into the system at all — without this there's nothing to sell | MEDIUM | **Transactional consistency at setup time** — defining a seat/tier hierarchy that the reservation engine can rely on being immutable once sales open (a "go live" state transition) | Feeds seat selection and pricing directly; scope discipline needed — don't let this creep into a generic CMS |
| Organizer sales dashboard (units sold, revenue, capacity remaining) | Organizers expect visibility into how their event is selling in something close to real time | MEDIUM | **Aggregation / read-model** — computing near-real-time counts without querying the hot reservation path directly; natural fit for a materialized view updated via consumed events | Can reuse the same event stream that drives fraud/reporting on the admin side |
| Notifications (booking confirmed, cancelled, waitlist offer) — email/SMS or fully mocked | Buyers expect confirmation they didn't just lose money into a void | LOW-MEDIUM | **Async messaging reliability** — Kafka consumer with retry + dead-letter handling, idempotent send (don't double-notify on redelivery) | Mocking the actual email/SMS provider is fine and expected per PROJECT.md — the interesting part is the delivery guarantee, not the provider integration |
| Basic admin fraud/abuse signals (rate limiting per user/IP on reservation attempts, simple anomaly flags) | Admins expect *some* protection against obvious abuse (one bot hammering the reservation endpoint) | MEDIUM | **Rate limiting** — token-bucket or sliding-window counters in Redis; rule-based flags (e.g. N reservation attempts/min from one IP), not ML | Table stakes at "basic" level only — see Anti-Features for why full fraud/ML detection is explicitly out of scope |
| Basic admin/organizer reporting (sales by event, capacity utilization, cancellation rate) | Admins/organizers expect exportable/queryable numbers, not just a live dashboard | LOW-MEDIUM | Same aggregation/read-model pattern as the sales dashboard, generalized across events | Can literally be the same underlying materialized view queried with different filters |

### Differentiators (Depth / Learning-Value Add)

Features that go beyond a "checkbox" MVP and specifically deepen the concurrency/distributed-systems/eventing story this project exists to teach. Not required for a credible v1, but each one maps to a specific gap called out in PROJECT.md's builder profile.

| Feature | Value Proposition | Complexity | Primary Engineering Challenge | Notes |
|---------|--------------------|------------|-------------------------------|-------|
| Virtual waiting room / queue-and-throttle for flash-sale traffic (admission control before letting a user reach the seat-selection page) | This is the single most "visceral" demonstration of the project's core value story ("10,000 people hit buy in the same second") — it's what BookMyShow/Ticketmaster actually do in production | HIGH | **Backpressure / admission control** — Redis sorted set (`ZADD` with timestamp score) for fair FIFO ordering, token-bucket-style controlled release rate into the booking flow | Strongly recommend pulling this into an earlier phase rather than deferring — it's a small, well-scoped feature that directly showcases the domain's headline problem beyond what the seat-lock alone demonstrates |
| Visible seat-hold countdown (buyer sees "seat held for 4:32" ticking down) | Removes buyer confusion about *why* checkout has a deadline; also forces you to expose internal TTL state to the client honestly | LOW-MEDIUM | Exposing Redis TTL to the frontend via polling or a lightweight push channel | Cheap to build once the underlying lock exists; good UX payoff for low cost |
| Idempotency keys on payment/booking submission | Prevents duplicate charges/double-booking on client retry or flaky network — a real production concern, not academic | MEDIUM | **Idempotent request handling** — idempotency-key table or Redis dedup set keyed on client-supplied request ID | Directly relevant to the "common production failures" teaching goal called out in PROJECT.md |
| CQRS-style read model for catalog/search vs. the write-heavy booking path | Demonstrates why read and write paths get scaled and modeled differently once one path is contended (booking) and the other is read-heavy (browse) | MEDIUM-HIGH | **CQRS / read-write separation**, cache invalidation strategy | Good "depth" feature if the base flow is solid early and there's runway left in the timeline |
| Kafka Streams-based near-real-time sales analytics feed (rolling counts, sold/remaining gauges) | Goes one step past "consume an event and update a row" into actual stream processing (windowing, aggregation) | HIGH | **Stream processing** (Kafka Streams / ksqlDB-style aggregation) | Optional stretch — only take this on if Kafka fundamentals (producer/consumer, saga choreography) are already solid, since stream processing is a distinct skill on top of basic pub/sub |
| Resilience patterns between booking and payment-mock service (circuit breaker, retry with backoff, timeout budget) | Teaches what happens when a downstream dependency (payment) is slow/flaky — a universal microservices lesson | MEDIUM | **Fault tolerance** (Resilience4j-style circuit breaker/retry) | Pairs naturally with the saga — the saga defines *what* to do on failure, resilience patterns define *how quickly you detect* the failure |
| Scheduled/delayed hold-expiry via event (rather than relying solely on Redis TTL) | Demonstrates a delayed-event pattern (e.g., a "seat-hold-expiring" scheduled message) as an alternative/complement to a simple TTL, useful when the release needs to trigger *other* systems (waitlist, analytics) reliably even if Redis eviction is missed | MEDIUM-HIGH | **Delayed messaging / scheduling patterns** | Only worth the complexity if you want the waitlist trigger to be more robust than "poll Redis expiry" — otherwise TTL + a lightweight reaper job is sufficient |

### Anti-Features (Commonly Requested, Often Problematic)

Features that real ticketing platforms have, or that feel like natural next steps, but that would add scope without exercising the project's actual learning goals — or that the project has explicitly ruled out in PROJECT.md.

| Feature | Why Requested | Why Problematic | Alternative |
|---------|---------------|-----------------|-------------|
| Real payment gateway integration (Stripe/Razorpay live charges) | "Feels more real"; real platforms obviously charge real money | PCI-DSS/compliance overhead, real-money risk, and — critically — real gateways don't let you deterministically inject failures on demand, which is exactly what's needed to *teach* saga compensation | Mock payment service with a configurable failure-injection flag (fail N%, fail on specific card values, simulate timeout) — teaches the same saga/retry logic with full control |
| Dynamic/surge pricing engine (price rises with demand, à la Ticketmaster) | Real platforms use it as an anti-scalping lever and it sounds like an interesting differentiator | Real-world consumer backlash is well documented (e.g., Springsteen 2023 tour pricing controversy; 64% of UK consumers distrust it); more importantly it's a pricing-model problem, orthogonal to the concurrency/distributed-systems goals this project is built around | Static, organizer-defined pricing tiers set at event creation — already the PROJECT.md decision |
| ML-based / heavy fraud detection (device fingerprinting, behavioral scoring, CAPTCHA farms) | Real platforms invest heavily here to fight scalper bots | Fraud modeling and bot-detection ML is a separate discipline; building it "for real" would consume the project's time budget without teaching the target backend/distributed-systems skills | Simple rule-based rate limiting (attempts/IP/user per time window) + basic flags — enough to demonstrate the *concept* of abuse signals without an ML project inside a systems project |
| Secondary marketplace / peer-to-peer ticket resale | Feels like a natural extension (StubHub-style); "why not let people resell") | Introduces an entire second marketplace domain — peer listings, escrow, a second fraud surface, ownership-transfer edge cases — unrelated to the flash-sale concurrency problem that is this project's reason for existing | Skip entirely; a cancelled ticket returns its seat to the organizer's own inventory pool, not to a resale market |
| Native mobile apps (iOS/Android) | Real platforms are mobile-first | Doubles frontend surface area for zero additional backend/distributed-systems learning | React web frontend, responsive layout — already the PROJECT.md decision |
| Recommendation engine / personalization ("events you might like") | Common in consumer ticketing apps to drive engagement | ML/personalization is orthogonal to the concurrency/eventing/saga learning goals; real scope creep risk | Simple category/date/venue filters on the catalog — already the PROJECT.md decision |
| Pixel-accurate interactive venue seat map (canvas/SVG rendering of the actual auditorium) | Looks visually impressive, closer to what real platforms show | Pure frontend-rendering effort with zero backend/concurrency learning value; easy to sink disproportionate time into | Structured seat-grid model (row/section/seat, tier-colored) — already the PROJECT.md decision |
| Multi-currency / multi-region / i18n | Real platforms operate globally | i18n and multi-currency correctness (rounding, FX, locale) is its own deep rabbit hole unrelated to concurrency | Single currency, single region — already the PROJECT.md decision |
| Social features (reviews, sharing, gamification/badges) | Common engagement patterns in consumer apps | Product-engagement surface with no distributed-systems learning value; dilutes the interview narrative ("this is a concurrency project" vs "this is a social app") | Skip entirely |
| Live chat / customer-service ticketing system | Real platforms offer support channels | Entirely orthogonal subsystem (support-ticket workflow, not event-ticket workflow); naming collision with the domain is also confusing | Skip entirely |
| Always-on 24/7 production hosting | "A real product would be always up" | Directly conflicts with the Azure free-tier/credits budget constraint in PROJECT.md | Deploy for scoped demo windows, tear down afterward — already the PROJECT.md decision |

## Feature Dependencies

```
Multi-role auth (buyer/organizer/admin)
    └──required by──> Organizer event & inventory setup
    └──required by──> Organizer sales dashboard
    └──required by──> Admin fraud signals & reporting
    └──required by──> Order history / cancellation (buyer identity)

Organizer event & inventory setup (event, seat map, pricing tiers)
    └──required by──> Event catalog & discovery
                          └──required by──> Seat selection / reservation
                                                └──required by──> Checkout → payment → confirmation (saga)
                                                                      └──required by──> Order confirmation & ticket issuance
                                                                      └──required by──> Order history
                                                                            └──required by──> Cancellation & refund
                                                                                                  └──enhances/triggers──> Waitlist / notify-me

Waitlist / notify-me
    └──requires──> Notifications (Kafka-based)
    └──requires──> Cancellation & refund (source of "seat released" events)

Organizer sales dashboard ──requires──> Checkout → payment → confirmation (data source)
Admin reporting ──requires──> Checkout → payment → confirmation (data source)

Virtual waiting room / queue (differentiator) ──enhances──> Seat selection / reservation
Idempotency keys (differentiator) ──enhances──> Checkout → payment → confirmation
Resilience patterns (differentiator) ──enhances──> Checkout → payment → confirmation

Dynamic/surge pricing (anti-feature) ──conflicts──> Static organizer-defined pricing tiers
Real payment gateway (anti-feature) ──conflicts──> Mock payment service w/ failure injection
```

### Dependency Notes

- **Seat selection requires organizer inventory setup requires multi-role auth:** this is a strict chain — you cannot build the core-value feature (concurrent seat reservation) until there is inventory to reserve, and you cannot let an organizer create inventory until organizer identity/roles exist. This dictates that auth + basic organizer CRUD must be an early phase even though neither is individually interesting.
- **Cancellation & refund enables Waitlist:** the waitlist isn't just "email me when free" in the abstract — its trigger event *is* a cancellation (or an admin-side capacity increase). Building waitlist before cancellation exists means faking the trigger event, which weakens the phase's realism. Sequence cancellation before or alongside waitlist.
- **Checkout/payment saga is the single riskiest dependency for other features:** sales dashboard, admin reporting, order history, and ticket issuance all read from its output state. Get the saga's terminal states (confirmed / failed-and-compensated / cancelled) modeled correctly early, since every downstream feature assumes those states are trustworthy.
- **Virtual waiting room enhances but does not replace the distributed lock:** the queue solves *admission* (protecting the backend from thundering-herd traffic), the Redis lock solves *mutual exclusion* (preventing double-sale). Building the queue without the lock still leaves a race condition; building the lock without the queue still works correctly, just under more backend load. They are complementary, not substitutes — don't skip the lock in favor of "the queue prevents contention."
- **Dynamic pricing conflicts with static pricing tiers:** these are architecturally exclusive at the data-model level (a tier has one price vs. a tier has a price computed from live demand signals). The project has already decided static; don't let a differentiator idea reintroduce this later.

## MVP Definition

### Launch With (v1)

Minimum needed to demonstrate the core value end-to-end and be a credible, defensible portfolio piece.

- [ ] Multi-role auth (buyer/organizer/admin, JWT + RBAC) — foundational; nothing else can be role-gated without it
- [ ] Organizer event & inventory setup (event, seat map, pricing tiers) — no bookable inventory otherwise
- [ ] Event catalog & discovery — buyers need to find what organizers created
- [ ] High-concurrency seat reservation with distributed lock (zero overselling) — the Core Value; this is the phase to load-test hardest
- [ ] Checkout → payment (mock) → confirmation saga with compensating release on failure — completes the primary transaction and demonstrates the saga pattern
- [ ] Order history / booking lookup — needed to verify what was actually booked, and a prerequisite for cancellation

### Add After Validation (v1.x)

Add once the core reservation → payment → confirmation loop is proven correct under concurrent load.

- [ ] Cancellation & refund (compensating saga) — add once the forward saga is solid; reuses the same saga machinery in reverse
- [ ] Waitlist / notify-me — add once cancellation exists to produce real trigger events; this is the primary Kafka/eventing showcase feature
- [ ] Notifications (Kafka async, mocked provider) — needed to make waitlist and cancellation observable/complete
- [ ] Organizer sales dashboard — straightforward once booking data exists
- [ ] Basic admin fraud/abuse signals + reporting — rate limiting is cheap to add once the reservation endpoint exists and is being hit at volume

### Future Consideration (v2+ / stretch, time-permitting)

Defer until the v1/v1.x flow is fully working and load-tested; pull forward only if the timeline (8-12 hrs/week, ~3-4 months) has slack.

- [ ] Virtual waiting room / queue-and-throttle — highest-value stretch feature; consider pulling this into v1.x if time allows, since it's the most visceral demonstration of the domain's headline scenario
- [ ] Idempotency keys on payment/booking submission — cheap, high-value; also a good v1.x candidate if time allows
- [ ] CQRS read model split for catalog vs. booking
- [ ] Kafka Streams real-time analytics aggregation
- [ ] Circuit breaker / resilience patterns between booking and payment-mock service
- [ ] Scheduled/delayed hold-expiry event pattern (beyond plain Redis TTL)

## Feature Prioritization Matrix

"User Value" below = combined product-completeness + learning-value score per this project's actual goals (see reading note at top).

| Feature | User/Learning Value | Implementation Cost | Priority |
|---------|----------------------|----------------------|----------|
| High-concurrency seat reservation (distributed lock) | HIGH | HIGH | P1 |
| Checkout → payment → confirmation saga | HIGH | HIGH | P1 |
| Multi-role auth (RBAC) | HIGH | MEDIUM | P1 |
| Organizer event & inventory setup | HIGH | MEDIUM | P1 |
| Event catalog & discovery | MEDIUM | LOW | P1 |
| Order history | MEDIUM | LOW | P1 |
| Cancellation & refund (compensating saga) | HIGH | MEDIUM-HIGH | P1 |
| Waitlist / notify-me (event-driven) | HIGH | MEDIUM-HIGH | P1 |
| Notifications (Kafka async) | MEDIUM | LOW-MEDIUM | P2 |
| Organizer sales dashboard | MEDIUM | MEDIUM | P2 |
| Admin fraud signals & reporting (basic) | MEDIUM | MEDIUM | P2 |
| Virtual waiting room / queue-and-throttle | HIGH (pedagogically) | HIGH | P2 |
| Idempotency keys | MEDIUM-HIGH | LOW-MEDIUM | P2 |
| Visible seat-hold countdown | LOW-MEDIUM | LOW | P3 |
| CQRS read model split | MEDIUM | MEDIUM-HIGH | P3 |
| Resilience patterns (circuit breaker/retry) | MEDIUM | MEDIUM | P3 |
| Kafka Streams real-time analytics | LOW-MEDIUM | HIGH | P3 |
| Scheduled/delayed hold-expiry pattern | LOW | MEDIUM-HIGH | P3 |

**Priority key:**
- P1: Must have — core value and its direct prerequisites
- P2: Should have — completes the credible v1.x feature set and adds strong learning-goal coverage
- P3: Nice to have — stretch/depth features, pull forward only if timeline allows

## Competitor Feature Analysis

| Feature | BookMyShow / Ticketmaster (real-world pattern) | Eventbrite (organizer-centric pattern) | Our Approach |
|---------|--------------------------------------------------|------------------------------------------|--------------|
| Seat concurrency control | Redis-based distributed locking with sub-millisecond acquisition + TTL auto-expiry, backstopped by DB constraints | Less relevant (general-admission ticketing, not seat-level) | Redis `SET NX EX` hold + Postgres optimistic-locking backstop — matches the BookMyShow/Ticketmaster pattern since seat-level contention is the actual point of this project |
| Traffic surge handling | Virtual waiting room (Redis sorted-set queue + token-bucket admission) in front of the booking flow | Not a major concern at Eventbrite's typical scale | Recommended as a v1.x/differentiator feature — directly modeled on the real-world pattern |
| Payment → booking consistency | Saga-style coordination across inventory, payment, confirmation, notification services (no central 2PC coordinator) | Simpler — direct payment processor integration, less emphasis on distributed rollback | Choreography-based saga via Kafka events, mock payment service — matches the flash-sale platforms' pattern, appropriately simplified since payment is mocked |
| Organizer tooling | Secondary to consumer-facing scale concerns | Primary strength — rich event creation, multiple ticket types/tiers, real-time sales dashboards, exportable reports | Adopt Eventbrite's organizer-dashboard shape (event setup, tiers, live sales counts, exportable-style reports) scaled down to what a solo learning project needs |
| Anti-scalping/fraud | Bot detection, verified-fan presales, (controversial) dynamic pricing | Minimal — Eventbrite's fraud surface is smaller | Basic rate-limiting + rule-based flags only; explicitly skip dynamic pricing and ML fraud detection (see Anti-Features) |
| Waitlist for sold-out inventory | Present in various forms (notify-me, resale marketplace as an unofficial waitlist) | Present as a direct "waiting list" feature per ticket type | Direct event-driven notify-me — no resale marketplace, matches Eventbrite's cleaner "waitlist" framing rather than a StubHub-style resale market |

## Sources

- [Inside BookMyShow's Architecture: How It Prevents Double Booking During Flash Sales](https://medium.com/@mamidipaka2003/inside-bookmyshows-architecture-how-it-prevents-double-booking-during-flash-sales-%EF%B8%8F-7895eeff2716) — Redis distributed locking, virtual queue pattern (WebSearch/MEDIUM confidence)
- [BookMyShow Seat Selection Architecture: Distributed Locks, Payment Sagas & Zero Double-Booking at Scale](https://developersvoice.com/blog/practical-design/scalable-net-ticketing-architecture-distributed-locks/) — saga pattern across inventory/payment/confirmation services (WebSearch/MEDIUM confidence)
- [How Ticket Booking Systems Handle 50,000 People Fighting for One Seat](https://singhajit.com/ticket-booking-system-design/) — hold/TTL/confirm pattern (WebSearch/MEDIUM confidence)
- [Design a Ticket Booking Site Like Ticketmaster — Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/ticketmaster) — general system-design breakdown (WebSearch/MEDIUM confidence)
- [How to Build a Scalable Ticketing System like BookMyShow — Stackademic](https://blog.stackademic.com/dhurandhar-2-sold-1-09-000-tickets-in-one-hour-heres-the-system-that-made-it-possible-389497e58a5c) — real-world flash-sale throughput case (WebSearch/MEDIUM confidence)
- [Anti Scalping for Event Management — Ticket Fairy](https://blog.ticketfairy.com/2025/01/20/anti-scalping-for-event-management-why-these-measures-are-essential-a-complete-guide/) — anti-scalping/dynamic-pricing controversy grounding for anti-features section (WebSearch/MEDIUM confidence)
- [Ticket Scalping: Profit for Some, a Problem for Others — Sumsub](https://sumsub.com/blog/ticket-scalping/) — fraud/dynamic-pricing backlash context (WebSearch/MEDIUM confidence)
- [Eventbrite Organizer Features](https://www.eventbrite.com/organizer/features/event-management-software/) — organizer dashboard, reporting, pricing-tier feature shape (WebSearch/MEDIUM confidence)
- Domain knowledge cross-check: general ticketing-platform pattern knowledge (Ticketmaster/StubHub/Eventbrite feature norms), synthesized against PROJECT.md's explicit stack/scope decisions (HIGH confidence for feature-landscape categorization, since these are well-established, non-controversial industry patterns)

---
*Feature research for: Distributed event-ticketing / reservation platform*
*Researched: 2026-07-21*
