# Pitfalls Research

**Domain:** Distributed event-ticketing / high-concurrency seat reservation platform (TicketRush)
**Researched:** 2026-07-21
**Confidence:** MEDIUM (web-corroborated across multiple independent authoritative sources — Baeldung, Vlad Mihalcea, Microsoft Learn, Redis official docs, Confluent, PostgreSQL docs, Resilience4j maintainers, and practitioner postmortems; no official vendor docs were fetched directly via Context7 in this pass, so treat version-specific API details as needing a quick doc-check at implementation time)

## Critical Pitfalls

### Pitfall 1: Lost updates on seat availability under READ COMMITTED

**What goes wrong:**
Two concurrent requests both read "1 seat left," both pass the availability check, and both decrement/insert a booking — the seat gets sold twice. The database itself never errors; the application logic just silently oversells.

**Why it happens:**
PostgreSQL's default isolation level is READ COMMITTED, which permits the classic check-then-act race: read → decide → write, with no automatic protection between the read and the write of a *different* transaction touching the same row in between. Developers assume "the database has ACID transactions" is enough, without realizing isolation level governs exactly this class of bug.

**How to avoid:**
For the seat-hold/decrement step specifically, use `SELECT ... FOR UPDATE` (pessimistic row lock) so a second transaction blocks until the first commits or rolls back — this is cheaper and simpler than raising the whole transaction to SERIALIZABLE. Reserve SERIALIZABLE + retry-on-`40001` for cases with multi-row invariants that a single row lock can't cover (e.g. checking an aggregate "seats remaining" counter derived from several rows). Pair this with an application-level optimistic `@Version` check for the read-heavy availability *display* path (browsing), and only take the pessimistic lock at the moment of committing a hold — do not hold row locks across a whole user-facing HTTP request.

**Warning signs:**
Load-testing shows sold-ticket count exceeding seat capacity; manual concurrent-curl tests (10 parallel requests for the last seat) succeed more than once; no explicit lock or version check anywhere on the seat-decrement code path.

**Phase to address:**
The seat/booking reservation phase (core booking service) — this is the single most important guarantee in the whole project and should be proven with a concurrency test (e.g. 100 parallel threads booking the last seat, asserting exactly one success) before any other feature is layered on top.

---

### Pitfall 2: Deadlocks from inconsistent lock ordering across booking code paths

**What goes wrong:**
Two different code paths lock the same two rows (e.g. event row and seat row, or two seats in a multi-seat booking) in opposite order. Under load, transaction A holds lock on row 1 waiting for row 2 while transaction B holds row 2 waiting for row 1 — a deadlock, which Postgres detects and kills one transaction, surfacing as a random-looking failed booking under load.

**Why it happens:**
Different features are built at different times (single-seat booking, then multi-seat/group booking, then admin seat-block) and each locks rows in whatever order felt natural in that code path, without a project-wide convention.

**How to avoid:**
Establish one global rule from day one: always acquire locks in a fixed, deterministic order (e.g. always by ascending seat ID, or always "event row, then seat rows sorted by ID"). Document this rule once and enforce it in code review / a helper method that sorts seat IDs before locking, rather than trusting every future call site to remember. Where feasible, prefer optimistic concurrency (version-based retry) over multi-row pessimistic locks for the multi-seat booking case specifically, since it avoids the ordering problem entirely.

**Warning signs:**
Intermittent `deadlock detected` errors in Postgres logs that only appear under concurrent load testing, never in single-user manual testing; failures cluster on multi-seat bookings rather than single-seat ones.

**Phase to address:**
Booking/reservation phase, specifically when multi-seat/group booking is introduced — write this as an explicit design decision (locking order convention) documented in that phase's plan, not discovered via a production-like load test after the fact.

---

### Pitfall 3: Hibernate N+1 queries on Event → Seats → Bookings relationships

**What goes wrong:**
An endpoint that lists events, then for each event touches its seats or its bookings (even just to compute a count), fires one query to fetch the events and then one additional query per event — 1 query becomes 1+N queries. On an event catalog page this can turn a fast endpoint into one that scales linearly (badly) with catalog size, and it gets much worse combined with pagination + lazy collections touched during JSON serialization.

**Why it happens:**
`FetchType.LAZY` associations are correctly deferred, but the moment code (or a Jackson serializer) touches `.getSeats()` in a loop, each access re-triggers a query. Switching to `FetchType.EAGER` is a common "fix" that actually makes things worse — it always loads the association even when not needed, and multiple eager collections on one entity produce a cartesian-product result set.

**How to avoid:**
Never default to EAGER as a fix for N+1. Use `JOIN FETCH` / `@EntityGraph` for endpoints with a known, fixed access pattern (e.g. "get event with its seat map"); use `@BatchSize` where a join-fetch would cause row duplication across multiple lazy collections; and use DTO/projection queries (not full entity graphs) for read-heavy list endpoints like the catalog browse page, since the catalog page never needs the full Booking history per seat.

**Warning signs:**
Enable Hibernate SQL logging (`show-sql` + `format_sql`, or a tool like `p6spy`/`datasource-proxy`) during manual testing of any list endpoint and count queries — if a list of N events produces roughly N+1 or more queries, this pitfall is present. Also watch for slow catalog-browse response times that scale with the number of events, not the number of seats requested.

**Phase to address:**
Event catalog & discovery phase (for read-path N+1) and booking history/order-lookup phase (for the Booking→Seat/Event join direction) — verify with a query-count assertion in an integration test, not just manual eyeballing.

---

### Pitfall 4: `@Transactional` self-invocation and `LazyInitializationException` from transaction-boundary misunderstanding

**What goes wrong:**
A method annotated `@Transactional` is called from another method in the *same* class/bean — Spring's proxy-based AOP never intercepts the call, so no transaction actually starts, silently. Separately, a lazy-loaded association (e.g. `booking.getSeat()`) gets accessed in the controller layer or during JSON serialization, after the transaction (and Hibernate session) has already closed, throwing `LazyInitializationException` at runtime, often only under specific request shapes that happen to touch an association the happy path didn't.

**Why it happens:**
Both stem from not understanding that Spring's declarative transactions are AOP proxies wrapping the bean from the outside — internal self-calls bypass the proxy entirely, and a transaction's lifetime is tied to the *service method* call, not to "however long the entity object exists in memory."

**How to avoid:**
Keep `@Transactional` boundaries on public service-layer methods only, and never call one `@Transactional` method from another method in the same class expecting the annotation to take effect (refactor into a separate bean/service if genuinely needed). Fetch everything the presentation layer needs (via `JOIN FETCH`/`@EntityGraph`/DTOs) *inside* the transactional service method, and pass fully-populated DTOs (not raw lazy entities) out to the controller/serialization layer. Do not swallow exceptions inside a `@Transactional` method without rethrowing — the transaction can still commit even though the code believes it failed.

**Warning signs:**
`LazyInitializationException` appearing only for specific fields/requests in integration or manual testing (not everywhere, which makes it easy to miss); a "transactional" write not actually rolling back on a forced exception during a manual test.

**Phase to address:**
Early in the booking/reservation phase (where transaction boundaries first become non-trivial, e.g. hold seat + create booking + publish event as one unit), and revisited in the order-history/lookup phase (where DTO projection avoids the lazy-loading trap entirely).

---

### Pitfall 5: Kafka consumer duplicate-processing under at-least-once delivery

**What goes wrong:**
The same booking/payment/seat-release event gets processed twice by a consumer — because a producer retried after an ack timeout, a consumer crashed after processing but before committing its offset, or a consumer-group rebalance reassigned an in-flight batch to a second instance while the first was still finishing. If the handler isn't idempotent (e.g. "release this seat back to inventory" run twice, or "send confirmation email" sent twice), this corrupts state or produces visibly duplicate side effects.

**Why it happens:**
Kafka's delivery guarantee is at-least-once, not exactly-once, at the consumer/business-logic level — `enable.idempotence=true` on the producer only prevents broker-level duplicate writes from producer retries, it does nothing for consumer-side reprocessing. Developers coming from request/response backgrounds assume "the message was consumed" implies "processed exactly once."

**How to avoid:**
Design every Kafka consumer handler to be idempotent by construction: track a unique event ID (already present in the event payload, e.g. booking ID + step name) in a dedupe table or a Redis SET-with-TTL, and check-and-skip before applying side effects. Additionally keep `max.poll.interval.ms` comfortably above the real worst-case handler processing time so slow processing doesn't itself trigger a rebalance mid-batch.

**Warning signs:**
Duplicate confirmation emails/notifications in manual testing; a seat's Redis hold count or DB row being decremented/released more than once for a single logical booking event; metrics showing consumer group rebalances correlating with processing spikes.

**Phase to address:**
Kafka/eventing phase (waitlist notify, seat-release events, saga event handlers) — every consumer built in this phase should have an idempotency check built in from the first implementation, not retrofitted after a duplicate-processing bug is found.

---

### Pitfall 6: Using Kafka for flows that should be synchronous REST

**What goes wrong:**
A flow that the caller genuinely needs an immediate answer for (checkout confirmation, "is this seat still available," auth) gets implemented as publish-event-then-wait-on-a-reply-topic, requiring manual correlation-ID plumbing, adding latency, and adding a whole new failure mode (what happens if the reply never arrives?) for zero decoupling benefit, since the caller is blocked waiting anyway.

**Why it happens:**
Once Kafka is in the stack, it's tempting to route everything through it "for consistency" or because the "event-driven" pattern feels more sophisticated, without asking whether the specific flow actually benefits from decoupling.

**How to avoid:**
Apply this rule from the project's own architecture decision (already captured in PROJECT.md): synchronous request/response flows (auth, catalog reads, checkout confirmation, "can I book this seat right now") use REST; Kafka is reserved for flows that are genuinely fire-and-forget or multi-consumer (waitlist notify, seat-released broadcast to interested watchers, analytics). When in doubt, ask "does the producer need to wait for a response before it can tell the user anything useful?" — if yes, it's REST.

**Warning signs:**
A REST endpoint's implementation internally publishes an event and then polls/waits on another topic or a database flag before responding — that's a sign a synchronous call was forced through Kafka.

**Phase to address:**
Architecture/service-boundary decisions made early (event-driven waitlist phase and saga/booking-orchestration phase) — this should be a one-line rule applied consistently, not re-litigated per feature.

---

### Pitfall 7: Saga compensating transactions that themselves fail, leaving inconsistent state

**What goes wrong:**
The booking→payment→confirmation saga's compensation step (e.g. "release the seat hold" or "refund the payment") fails when triggered — the network call errors, the downstream service is down, etc. Without a plan for this, the system is left in a state where a seat is neither properly booked nor properly released, or a customer is charged with no confirmed booking.

**Why it happens:**
Saga design effort typically focuses on the happy path and the "primary" failure path (step 2 fails, so compensate step 1), and treats the compensation itself as guaranteed to succeed — but a compensating action is just another distributed call with the same failure modes as the original action.

**How to avoid:**
Treat every compensating action as needing its own retry-with-backoff, and define an explicit terminal state for "compensation exhausted its retries" — e.g. flag the booking for manual/admin reconciliation rather than silently giving up. Make compensations idempotent (running "release seat hold" twice must be safe) since retries themselves can duplicate. Also design step ordering carefully: never fire a compensation for a step that hasn't been confirmed to have actually run (e.g. don't "release the seat hold" if the hold step itself is still in flight/unknown status) — track step status explicitly rather than inferring it.

**Warning signs:**
No dead-letter or alerting path exists for "compensation failed N times"; compensating logic doesn't check whether the step it's undoing actually completed before undoing it; manual chaos-testing (kill the payment service mid-saga) leaves a booking stuck in an ambiguous status with no automated recovery.

**Phase to address:**
Saga/booking-orchestration phase — should explicitly include a "compensation failure" test case (not just the "forward step failure" case) and a defined terminal/manual-intervention state as part of the phase's success criteria.

---

### Pitfall 8: Naive Redis distributed lock (SETNX + separate EXPIRE, no fencing token)

**What goes wrong:**
Two separate flaws compound here. First, implementing the lock as two separate commands (`SETNX` then `EXPIRE`) is not atomic — if the process crashes between the two calls, the lock never expires and blocks all future bookings for that seat/key indefinitely. Second, even with an atomic `SET key value NX PX ttl`, a process that pauses past the TTL (GC pause, slow network) can have the lock silently expire and be re-acquired by a different instance; when the original process resumes, it may still believe it holds the lock and write to the seat/booking anyway, corrupting state — the exact double-booking bug the lock was meant to prevent.

**Why it happens:**
`SETNX` + `EXPIRE` is the version everyone learns first because it's the intuitive/naive tutorial pattern; the pause/expiry edge case is genuinely subtle and doesn't show up in normal manual testing, only under real production timing pressure or explicit fault injection.

**How to avoid:**
Always use the atomic single-command form (`SET key uniqueValue NX PX ttl`), never two separate commands. For this domain specifically, add a fencing token: have the seat-hold operation return a monotonically increasing token on lock acquisition, and have the actual database write (the resource being protected) check-and-reject stale tokens — e.g. compare against a version column on the seat row, which the project is already likely to have via optimistic locking. This means the Redis lock is a fast-path optimization to reduce contention, while the database's own version check is the actual correctness guarantee — never trust the Redis lock alone as the sole source of correctness.

**Warning signs:**
Load test with an injected artificial pause (e.g. `Thread.sleep` inside the critical section during a test) longer than the lock TTL, and confirm the system still doesn't double-book — if it does, fencing is missing. Also, seats that get permanently "stuck" as held/unavailable indefinitely on a service crash indicates the non-atomic SETNX+EXPIRE version is in use.

**Phase to address:**
Redis distributed locking phase (seat-hold-under-contention) — the fencing-token design should be decided and tested (via deliberate fault injection) in this phase, not discovered as a production incident later.

---

### Pitfall 9: Cache stampede on hot event pages at sale-opening time

**What goes wrong:**
The exact moment a popular event's catalog/availability cache entry expires or gets invalidated is also the moment of highest read traffic (everyone refreshing right at "tickets go on sale at noon"). Every concurrent request misses the cache simultaneously and hits the database at once, saturating the connection pool and potentially taking down the whole read path right when it matters most.

**Why it happens:**
Naive caching (fixed TTL, lazy population on miss) works fine at normal traffic and only breaks precisely under the flash-sale spike this project is designed to survive — it's easy to miss in casual testing because reproducing the "everyone hits it at once" condition requires deliberate load testing.

**How to avoid:**
Jitter/randomize TTLs so hot keys don't all expire in exact sync; use a single-flight lock (a short-lived Redis lock keyed on the cache key) so only one request recomputes a missing value while concurrent requests wait or serve a slightly-stale copy; and — since sale-opening times are known in advance for this domain — pre-warm the cache for a specific event just before its scheduled on-sale time instead of relying on lazy population under load.

**Warning signs:**
Load-testing a simulated "sale opens" spike shows a burst of identical DB queries at the moment of cache expiry, and DB connection-pool exhaustion/timeouts cluster right at that instant.

**Phase to address:**
Redis caching phase (event/catalog reads) — specifically test the "cache just expired, 10k concurrent requests arrive" scenario as part of that phase's verification, since this is the single scenario the domain literally revolves around ("tickets go on sale at noon").

---

### Pitfall 10: Load-testing only the happy path, missing the real flash-sale traffic shape

**What goes wrong:**
The system is load-tested with evenly-paced synthetic requests and passes, but the real failure mode of ticket flash sales — a massive simultaneous spike at exactly the on-sale second, plus bursty/bot-like retry behavior from frustrated users hammering refresh — is never actually exercised, so overselling or outages only surface once real users hit it.

**Why it happens:**
It's much easier to write a load test that ramps traffic gradually than to simulate a genuine "everyone clicks buy in the same second" thundering-herd spike, so teams settle for the easier (and less representative) test and call it done.

**How to avoid:**
Design at least one load test scenario that specifically models the domain's actual worst case: N concurrent requests all arriving within the same second or two, targeting the same handful of hot seats/events, including a realistic share of "refresh and retry" behavior from users who got a slow response. This should be a required verification step for the booking/reservation phase, not an optional stretch goal.

**Warning signs:**
Existing load tests use a steady ramp-up/ramp-down profile rather than an instantaneous spike; load tests never target the *same* seat/event concurrently (they spread load across many different seats, which never exercises the actual contention path).

**Phase to address:**
Booking/reservation phase (initial verification) and again at the final integration/hardening phase before any demo — this is the core value proposition of the whole project ("never double-sell a seat under massive concurrent demand") and deserves its own explicit spike-shaped test, distinct from generic performance testing.

---

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|-----------------|------------------|
| Skip fencing tokens, rely on Redis lock TTL alone | Simpler locking code, faster to ship | Silent double-booking under process pauses/GC stalls, exactly the bug this project exists to prevent | Never for the seat-hold path; acceptable only for non-critical locks (e.g. a cache-rebuild single-flight lock where a rare duplicate rebuild is harmless) |
| Use `FetchType.EAGER` to silence a `LazyInitializationException` instead of fixing the query pattern | Immediate fix, no thinking about fetch strategy | Reintroduces N+1/cartesian-product performance problems that get worse as catalog grows | Never — use `JOIN FETCH`/DTOs instead, even under time pressure |
| Route a synchronous flow through Kafka "to be consistent with the rest of the architecture" | Feels architecturally uniform | Added latency, correlation-ID plumbing, and a whole new set of failure modes for zero decoupling benefit | Never for flows the caller needs an immediate answer to |
| Skip idempotency checks on Kafka consumers early on ("we'll add it later") | Faster initial consumer implementation | Duplicate side effects (double seat release, duplicate emails) discovered only under real rebalance/retry conditions, hard to reproduce and debug retroactively | Acceptable only for a genuinely non-side-effecting consumer (e.g. a pure logging/metrics sink); never for anything that mutates booking/seat/payment state |
| Spin up a fresh Testcontainers instance per test class instead of sharing across the suite | Simpler test isolation reasoning | Slow, flaky CI, exhausted Docker-host resources as test count grows | Acceptable for a very small test suite early in the project; must be revisited once the suite grows past a handful of integration tests |
| Store DB/Kafka credentials in Jenkins job config or a `.env` committed early "just for local dev" | Fast to get pipeline running | Leaks into git history, hard to rotate, becomes the pattern that's still there when the project needs to look portfolio-clean | Acceptable for a throwaway local-only Docker Compose file explicitly gitignored from day one; never for anything committed or used in the Azure deploy path |

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|-------------|-----------------|-------------------|
| Kafka producer/consumer | Assuming `enable.idempotence=true` covers consumer-side duplicates too | Idempotent producer only prevents broker-level dup writes on retry; consumers must independently dedupe by event ID |
| Redis (locking) | Treating the lock itself as the correctness guarantee | Use the lock as a contention-reduction fast path; enforce actual correctness via a version/fencing check on the underlying DB row |
| Resilience4j | Reordering `@CircuitBreaker`/`@Retry`/`@Bulkhead` annotations expecting it to change execution order | Aspect order is fixed internally (Retry → CircuitBreaker → RateLimiter → TimeLimiter → Bulkhead) regardless of annotation order; consult docs, don't guess from annotation placement |
| Azure Key Vault | Fetching secrets once at build time and baking them into a Docker image layer | Fetch secrets at deploy/runtime via managed identity or the Key Vault plugin, never bake into image layers |
| Testcontainers + CI | Using `:latest` image tags for Postgres/Kafka/Redis containers | Pin exact versions (e.g. `postgres:16-alpine`) so CI runs are reproducible and don't silently break on upstream image changes |

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|-----------------|
| Lazy-loaded Hibernate collections touched in a loop over a list endpoint | Response time scales linearly with catalog size; SQL log shows 1+N queries | `JOIN FETCH`/`@EntityGraph`/DTO projections for known access patterns | Noticeable once catalog exceeds roughly a few dozen events; severe at hundreds |
| Fixed-TTL cache with no jitter on hot event pages | DB connection pool exhaustion spikes exactly at cache-expiry moments | TTL jitter + single-flight lock + pre-warming for scheduled sale times | Breaks specifically at the "everyone refreshes at sale opening" moment — the exact scenario this project targets |
| Pessimistic row locks held across a whole HTTP request/service call (rather than a tight DB transaction) | Increasing request latency and lock-wait timeouts under concurrent load on the same seat/event | Keep the lock's critical section to the minimal DB write, never span an external call (payment, Kafka publish) while holding a row lock | Breaks as soon as concurrent demand on the same seat exceeds a handful of simultaneous requests |
| Synchronized blocks inside code paths reachable by many virtual threads | Thread-pool/carrier-thread exhaustion under load despite using virtual threads, no apparent throughput gain from the virtual-thread migration | Replace `synchronized` with `ReentrantLock`; verify with `-Djdk.tracePinnedThreads=short` during load tests | Appears under exactly the high-fan-out concurrent load the booking service is meant to survive |

## Security Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| Hardcoding DB/Kafka/payment-mock credentials in Jenkinsfile, docker-compose, or committed env files | Credential leak via git history, especially risky for a public portfolio repo | All secrets in Azure Key Vault, fetched via managed identity/short-lived token at deploy or runtime; scan repo history before making it public |
| Printing resolved secret values in CI logs (debug mode, verbose scripts) | Secret exposure even with masking, since masking only catches exact known strings, not re-encoded/transformed values | Never enable verbose/debug script output around secret-handling steps; treat any log line with a credential-shaped value as an incident |
| Long-lived cloud access keys stored in Jenkins credentials store indefinitely | Standing risk if Jenkins itself (a self-hosted, learning-project CI server) is compromised | Prefer short-lived/managed-identity auth to Azure over static long-lived keys wherever the Jenkins-Azure integration supports it |
| Trusting client-supplied seat/event IDs without server-side ownership/availability re-validation at each saga step | A crafted request could attempt to confirm a booking for a seat it never actually held | Re-validate hold ownership (and the fencing token / version) at every step of the saga, not just at the initial reservation |

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---------|-------------|-------------------|
| Seat shown as "available" in a stale cached catalog view, then rejected at checkout | Frustrating bait-and-switch right at the moment of highest excitement (the flash sale) | Make the catalog/browse view clearly "last known state, confirm at checkout"; keep the seat-hold TTL and any front-end polling tight enough that staleness windows are short and visible |
| No feedback while a booking intent is queued/processing asynchronously (Kafka-backed confirmation) | User doesn't know if their click "worked," may double-click and create duplicate booking attempts | Return an immediate "processing" acknowledgment with a trackable status the frontend can poll, and make the booking-intent submission itself idempotent (dedupe key from the client) |
| Seat hold silently expires with no visible countdown | User fills out payment details, submits, and is rejected with no warning why | Surface the hold's remaining TTL in the UI (visible countdown) so users understand the time pressure instead of hitting an unexplained failure |

## "Looks Done But Isn't" Checklist

- [ ] **Seat reservation under concurrency:** Often missing an actual concurrent-load test — verify with a test that fires N parallel requests at the same seat/event and asserts exactly one succeeds, not just manual single-user testing.
- [ ] **Kafka consumers:** Often missing idempotency handling — verify by manually replaying the same event twice (or forcing a rebalance mid-processing) and confirming no duplicate side effect occurs.
- [ ] **Saga compensation:** Often missing a tested "compensation itself fails" path — verify by deliberately making a compensating call fail in a test and confirming the system reaches a defined terminal/alertable state, not silent inconsistency.
- [ ] **Redis distributed lock:** Often missing fencing-token verification — verify by injecting an artificial delay past the lock TTL in a test and confirming the underlying DB write still rejects the stale holder.
- [ ] **Hibernate list endpoints:** Often missing a query-count assertion — verify by counting SQL statements in an integration test for any endpoint returning a collection with associations.
- [ ] **CI/CD secrets:** Often missing rotation/Key-Vault-first setup — verify no secret value appears in any Jenkinsfile, docker-compose file, or committed `.env`, and that CI logs never print a resolved secret.
- [ ] **Cache on hot event pages:** Often missing stampede protection — verify by load-testing a cache-cold-start scenario at simulated sale-opening traffic, not just steady-state cache-hit performance.

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---------|----------------|------------------|
| Lost update / oversold seat discovered post-hoc | MEDIUM | Add `SELECT ... FOR UPDATE` (or raise to SERIALIZABLE with retry) at the specific decrement path; write a regression concurrency test before considering it fixed |
| Deadlocks under load from inconsistent lock ordering | MEDIUM | Introduce a single lock-ordering helper (e.g. always sort seat IDs before locking) and refactor all lock-acquiring call sites to go through it |
| N+1 discovered in a shipped list endpoint | LOW | Add `JOIN FETCH`/`@EntityGraph` or convert to a DTO projection query for that specific endpoint; add a query-count integration test to prevent regression |
| Non-idempotent Kafka consumer causing duplicate side effects in production/demo data | MEDIUM | Add an event-ID dedupe table/Redis SET check to the consumer; may require a one-time manual data cleanup pass for already-duplicated records |
| Redis lock without fencing causing a corrupted seat state | HIGH | Requires both a code fix (add fencing token / version check on the guarded write) and a manual data-consistency audit of existing bookings to find and repair any double-booked seats |
| Secrets found hardcoded/committed to the repo | HIGH | Rotate every exposed credential immediately, purge from git history (e.g. `git filter-repo`) before making the repo public, migrate to Key Vault |

## Pitfall-to-Phase Mapping

| Pitfall | Prevention Phase | Verification |
|---------|-------------------|----------------|
| Lost updates / oversold seats (READ COMMITTED race) | Booking/reservation phase | Concurrency test: N parallel requests for the last seat, assert exactly one success |
| Deadlocks from inconsistent lock ordering | Booking/reservation phase (multi-seat booking) | Load test targeting multi-seat bookings on overlapping seats, watch Postgres logs for deadlock errors |
| Hibernate N+1 on Event/Seat/Booking | Event catalog phase + order-history phase | SQL query-count assertion in integration tests on list endpoints |
| `@Transactional` self-invocation / LazyInitializationException | Booking/reservation phase (early) | Integration test exercising the full service-to-controller path, not just service-layer unit tests |
| Kafka consumer duplicate processing | Kafka/eventing phase (waitlist, seat-release events) | Test: replay the same event twice / force a rebalance mid-batch, assert no duplicate side effect |
| Kafka misused for synchronous flows | Architecture decisions (saga + eventing phases) | Design review checklist: does the caller need to wait for a response? If yes, it must be REST |
| Saga compensation failure leaving inconsistent state | Saga/booking-orchestration phase | Fault-injection test: force the compensating call to fail, assert system reaches a defined terminal/manual-review state |
| Naive Redis lock without fencing | Redis distributed locking phase | Fault-injection test: inject a delay past lock TTL, assert the guarded DB write still rejects the stale holder |
| Cache stampede on hot event pages | Redis caching phase | Load test: simulate cache-cold-start at "sale opening" traffic levels, confirm DB isn't overwhelmed |
| Happy-path-only load testing | Booking/reservation phase (final verification) + pre-demo hardening | Dedicated spike-shaped load test targeting the same seat/event concurrently, not spread across many seats |
| Resilience4j misconfiguration | Whichever phase introduces service-to-service resilience (payment/saga integration) | Manual chaos test: kill a downstream dependency, confirm circuit opens/closes as configured and fallback fires |
| Testcontainers flakiness/resource leaks | Testing infrastructure setup (early, once integration tests begin) | CI run stability over repeated runs; explicit container lifecycle management reviewed in code review |
| Azure free-tier cost surprises | Deployment/Azure phase | Pre-deploy checklist reviewing every provisioned resource's billing tier and idle-cost behavior before first deploy |
| CI/CD secrets mismanagement | CI/CD pipeline setup phase | Repo secret-scan (e.g. gitleaks) run in CI itself before every merge |

## Sources

- Race conditions/locking: [Vlad Mihalcea — Fix optimistic locking race conditions with pessimistic locking](https://vladmihalcea.com/how-to-fix-optimistic-locking-race-conditions-with-pessimistic-locking/), [Baeldung — Optimistic Locking in JPA](https://www.baeldung.com/jpa-optimistic-locking), [Adam Djellouli — Handling the Double-Booking Problem in Databases](https://adamdjellouli.com/articles/databases_notes/07_concurrency_control/04_double_booking_problem)
- Deadlocks: [Medium (womenintechnology) — Building a Seat Reservation System: Deadlock Avoidance and Transaction Isolation Levels](https://medium.com/womenintechnology/building-a-seat-reservation-system-deadlock-avoidance-and-transaction-isolation-levels-cad7186eb589)
- N+1 / Hibernate: [Vlad Mihalcea — N+1 query problem with JPA and Hibernate](https://vladmihalcea.com/n-plus-1-query-problem/), [Baeldung — N+1 Problem in Hibernate and Spring Data JPA](https://www.baeldung.com/spring-hibernate-n1-problem)
- `@Transactional`/lazy loading: [DEV Community — Why @Transactional "Doesn't Work" in Spring: 7 Proxy Gotchas](https://dev.to/thellu/why-transactional-doesnt-work-in-spring-7-proxy-gotchas-and-fixes-1l2b), [Baeldung — Hibernate enable_lazy_load_no_trans](https://www.baeldung.com/hibernate-lazy-loading-workaround)
- Isolation levels: [PostgreSQL official docs — Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html), [CockroachLabs — No Dirty Reads: SQL isolation levels explained](https://www.cockroachlabs.com/blog/sql-isolation-levels-explained/)
- Kafka duplicates/idempotency: [Confluent — Idempotent Reader pattern](https://developer.confluent.io/patterns/event-processing/idempotent-reader/), [Conduktor — Build Idempotent Kafka Consumers](https://www.conduktor.io/blog/building-idempotent-consumers), [Apache Kafka wiki — Idempotent Producer](https://cwiki.apache.org/confluence/display/KAFKA/Idempotent+Producer)
- Kafka vs REST: [Confluent — HTTP and REST APIs with Apache Kafka](https://www.confluent.io/blog/http-and-rest-api-use-cases-and-architecture-with-apache-kafka/), [Kai Waehner — Request-Response with REST/HTTP vs Data Streaming with Apache Kafka](https://www.kai-waehner.de/blog/2022/08/12/request-response-with-rest-http-vs-data-streaming-with-apache-kafka/)
- Saga pattern: [Microsoft Learn — Saga Design Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/saga), [Microsoft Learn — Compensating Transaction Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/compensating-transaction), [microservices.io — Saga Pattern](https://microservices.io/patterns/data/saga.html), [TheCodeForge — Saga Pattern Explained: Production Pitfalls](https://thecodeforge.io/system-design/saga-pattern/)
- Redis locking/fencing: [Redis official docs — Distributed Locks with Redis](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/), [Leapcell — 10 Hidden Pitfalls of Using Redis Distributed Locks](https://leapcell.io/blog/implementing-distributed-locks-with-redis-delving-into-setnx-redlock-and-their-controversies), [Redis — Redis lock: fast distributed locking explained](https://redis.io/glossary/redis-lock/)
- Cache stampede: [Redis official blog — How to tame the thundering herd problem](https://redis.io/blog/how-to-tame-the-thundering-herd-problem/), [antirez — Cache Stampede Prevention](https://redis.antirez.com/fundamental/cache-stampede-prevention.html)
- Resilience4j: [Resilience4j official docs — Getting Started](https://resilience4j.readme.io/docs/getting-started), [GitHub — resilience4j/resilience4j](https://github.com/resilience4j/resilience4j)
- Testcontainers: [Medium — Why Testcontainers Might Be Slowing Down Your CI/CD](https://medium.com/@himanshu675/why-testcontainers-might-be-slowing-down-your-ci-cd-and-how-to-fix-it-for-kafka-redis-and-85e8b887be44), [Baeldung — Optimizing Spring Integration Tests at Scale](https://www.baeldung.com/spring-integration-test-optimize)
- Azure cost/cold starts: [CloudOptimo — Busting Azure Free Tier Myths](https://www.cloudoptimo.com/blog/busting-azure-free-tier-myths-avoid-the-hidden-costs/), [Microsoft Azure — Container Apps pricing](https://azure.microsoft.com/en-us/pricing/details/container-apps/)
- Azure Key Vault/CI secrets: [Medium — Integrating Jenkins with Azure Key Vault](https://medium.com/@bhuvandgrt/integrating-jenkins-with-azure-key-vault-for-secure-credential-management-in-ci-cd-pipelines-a384e361d4dd), [Akeyless — Hidden Risks of Secrets Mismanagement in CI/CD Pipelines](https://www.akeyless.io/blog/the-hidden-risks-of-secrets-management-in-ci-cd-pipelines/)
- Java virtual threads: [Shubham Raizada — Java Virtual Threads: The Pinning Problem, the Deadlock, and the Fix in Java 24](https://shbhmrzd.github.io/java/concurrency/virtual-threads/2026/04/25/java-virtual-threads-pinning-and-the-deadlock-problem.html), [Sohamkamani — What are Virtual Threads? (And How to Use Them in Spring Boot)](https://www.sohamkamani.com/java/virtual-threads-spring-boot/)
- Flash-sale/ticketing system design and postmortems: [Hello Interview — Design a Ticket Booking Site Like Ticketmaster](https://www.hellointerview.com/learn/system-design/problem-breakdowns/ticketmaster), [Ajit Singh — Flash Sale System Design: Architecture, Scale, and Oversell](https://singhajit.com/flash-sale-system-design/), [Ajit Singh — How Ticket Booking Systems Handle 50,000 People Fighting for One Seat](https://singhajit.com/ticket-booking-system-design/)

---
*Pitfalls research for: distributed event-ticketing / high-concurrency-inventory platform (TicketRush)*
*Researched: 2026-07-21*
