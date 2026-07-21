<!-- GSD:project-start source:PROJECT.md -->

## Project

**TicketRush**

TicketRush is a distributed event-ticketing and reservation platform (concerts, movies, sports fixtures) — the kind of system that has to survive a "tickets go on sale at noon" flash-sale spike without double-selling a single seat. It's being built from scratch as a hands-on learning vehicle for a Java backend developer (~3.8 YOE with Spring Boot/REST/JDBC/MySQL-Postgres/Spring Security) moving toward mid/senior backend and full-stack roles, and it will live in the builder's own GitHub repo as a portfolio piece they can defend in interviews line by line.

**Core Value:** A ticket for a specific seat/slot can never be sold to two different buyers, even under massive concurrent demand at a sale opening — every other feature (catalog, payments, notifications, waitlists) exists in service of that one guarantee.

### Constraints

- **Timeline**: Steady side-project pace, roughly 8-12 hours/week alongside a full-time job, targeting a working core platform in ~3-4 months — phases should be sized for weekend/evening sessions, not marathon sprints
- **Budget**: Azure usage must stay within free tier / student credits — build and validate everything locally via Docker Compose first; real cloud deployment happens late, is tightly scoped, and is torn down when not actively being demoed
- **Repo structure**: Single GitHub monorepo (backend services as a Maven multi-module build, plus a `frontend/` React app) — chosen for simpler Git workflow while learning, and a single link to show on a resume
- **Tech stack**: Java 21+ (LTS, virtual threads available), Spring Boot 3.x ecosystem, PostgreSQL as primary datastore, Kafka for eventing, Redis for caching/locking, React (not Next.js) for the frontend — kept intentionally mainstream/current rather than exotic, since the goal is defensible, in-demand skills
- **Scope discipline**: meaningful microservice boundaries only — avoid splitting into more services than the domain actually justifies just to "practice microservices"

<!-- GSD:project-end -->

<!-- GSD:stack-start source:research/STACK.md -->

## Technology Stack

## Recommended Stack

### Core Framework

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| Java | **21 (LTS)**, target-compatible with 25 | Language/runtime, virtual threads | Java 21 and Java 25 are both LTS releases. Virtual threads (JEP 444) shipped stable in 21. The critical "pinning" bug — a virtual thread getting stuck to its OS carrier thread inside a `synchronized` block — wasn't fixed until JDK 24 (JEP 491). Build on 21 (matches the builder's resume baseline and is still the safe teaching LTS with 3+ more years of support), but write all new concurrency-critical code using `java.util.concurrent.locks.ReentrantLock` instead of `synchronized` so the pinning issue never bites regardless of which JDK 21-23 patch is deployed. If comfortable, run on JDK 25 in Docker — you get the pinning fix for free and no code changes are needed. |
| Spring Boot | **3.5.x** (LTS-ish, current teaching baseline) | Application framework | Spring Boot 4.1.0 is the latest stable release as of mid-2026 (built on Spring Framework 7 / Jakarta EE 11), but 4.x is a young major version with a smaller StackOverflow/tutorial corpus and some third-party library lag (Jakarta EE 11 baseline breaks libraries still on EE 10). Spring Boot 3.5 is the final, most mature 3.x release, has the deepest ecosystem support, and is what most current job postings and interview questions still reference. **Recommendation: build on 3.5.x now; treat a 4.0/4.1 upgrade as a stretch-goal late-phase exercise** once the core system works — that upgrade path itself becomes a good interview story ("migrated from Boot 3 to 4"). |
| PostgreSQL | **17.x** (18.x acceptable if self-hosting in Docker) | Primary datastore | PostgreSQL 18 is current stable (18.4 as of mid-2026), but 17 is the version most managed-cloud offerings (including Azure Database for PostgreSQL Flexible Server) default to and document most thoroughly; 17 already has everything this project needs (`SELECT ... FOR UPDATE SKIP LOCKED`, advisory locks, partial/expression indexes, `SERIALIZABLE` isolation). Don't chase 18 just for freshness — the seat-locking mechanics you need have existed since PG 9.5-11. |
| Apache Kafka | **3.9.x** with **Spring for Apache Kafka 3.3.x** | Event backbone (waitlist, seat-release, analytics) | Kafka 4.0 is fully KRaft (ZooKeeper removed entirely) and is where the ecosystem is heading, but it's genuinely new (client 4.0.0, Spring Kafka 4.0.0-M2/GA only recently stabilized). Kafka 3.9 is the last ZK-compatible-but-KRaft-capable line and is what most tutorials, Testcontainers Kafka images, and Confluent guides still target — safer to learn on. **Run it in KRaft mode even on 3.9** (`docker.io/apache/kafka` image supports KRaft without ZooKeeper) so you're not learning a deprecated topology. |
| Redis | **Redis 7.x/8.x OSS** (self-hosted in Docker) | Cache + distributed lock backing store | Redis Ltd's 2024 license change (RSAL/SSPL, with AGPLv3 re-added in 2025) only matters if you're *redistributing* Redis as embedded software — running it yourself in Docker/Azure is unaffected. Valkey (the Linux Foundation BSD-licensed fork) is the pragmatic default for teams standardizing on AWS ElastiCache, but Azure's managed offering is still branded "Azure Cache for Redis," so staying on Redis proper avoids an unnecessary translation layer for this project's Azure target. Use whichever image is on Docker Hub as `redis:7` for local dev. |

### Concurrency & Locking (the core learning problem)

| Layer | Technology | When to Use | Why |
|-------|------------|-------------|-----|
| Application/JVM | **Virtual threads** (`spring.threads.virtual.enabled=true`) | The booking/reservation service's HTTP-handling and I/O-bound request path (calls to DB, Redis, Kafka) | This workload is exactly what virtual threads are for: high fan-out, I/O-bound, short-lived request handling during a flash-sale spike. Don't apply it to CPU-bound batch/reporting services — there's no benefit and it adds a debugging surface for no reason. Justify per-service, per your own PROJECT.md constraint. |
| Cache/lock layer | **Redisson** `RLock` (distributed lock), not raw Lettuce SET NX | First line of defense for "hold this seat for user X while they check out" | Lettuce is a low-level Redis client with **no built-in distributed lock** — you'd have to hand-roll `SET key val NX EX` plus safe-release-by-token yourself, which is exactly the kind of subtly-wrong code (lost locks on failover, no fencing token, releasing someone else's lock) that causes real production incidents. Redisson's `RLock` gives you a watchdog that auto-renews the lease while your process is alive, plus `MultiLock`/`FairLock` if you ever need to hold multiple seats atomically. Use Lettuce (via Spring Data Redis default) for everything that's just caching (catalog reads, session data) — don't add Redisson's heavier client for that. |
| Database (final commit) | **`SELECT ... FOR UPDATE`** (pessimistic) via `@Lock(LockModeType.PESSIMISTIC_WRITE)` | The instant you're about to flip a seat's status to SOLD/committing the booking row | This is your **ground-truth safety net** — Redis can fail, expire early, or split-brain; a DB-level pessimistic lock plus a `UNIQUE` constraint on `(event_id, seat_id)` is what actually makes double-selling structurally impossible, independent of the cache layer. |
| Database (browse/availability) | **Optimistic locking** (`@Version` column) | Read-then-maybe-write flows: showing seat map state, updating pricing tiers, non-contended organizer edits | Optimistic locking assumes conflicts are rare and only checks at commit (cheap, no blocking) — right for the 99% of reads that never contend for the *same* seat at the *same* millisecond. Reserve pessimistic locking (which blocks other transactions) for the narrow hot path where contention is guaranteed (seat finalize), not everywhere. |
| Database (bulk-assign) | `SELECT ... FOR UPDATE **SKIP LOCKED**` | "Give me any available seat in this price tier" flows, or a worker pool draining a queue table | Lets N concurrent transactions each grab a different unlocked row instead of queuing behind each other — turns what would be an accidental serialization point back into a parallel operation. This is the single most useful, least-known PostgreSQL feature for this domain. |

### Distributed Transactions (Booking → Payment → Confirmation)

| Pattern | Recommendation | Why |
|---------|-----------------|-----|
| Saga coordination style | **Orchestration** (a dedicated `BookingOrchestrator`/saga-state-machine service issuing commands and reacting to Kafka events), not pure choreography | Choreography (every service reacts to events with no coordinator) stays maximally decoupled but makes the saga's current state and failure debugging genuinely hard to reason about with only 3-4 steps and a learning-project observability budget. Orchestration gives you one place to look at "where is this booking in its lifecycle," is far easier to unit-test, and is the more commonly *asked-about* pattern in interviews because it maps directly to a state machine. Choreography is worth demonstrating too (e.g., for the waitlist/notify-me flow, which is genuinely fire-and-forget and doesn't need a coordinator) — using both, deliberately, for different flows is a stronger portfolio story than picking one dogmatically. |
| Compensation | Every saga step must have an explicit, **idempotent** compensating action (e.g., `ReleaseSeatCommand` undoes `HoldSeatCommand`) | Sagas don't get atomicity for free like a DB transaction — if you don't design the undo path as carefully as the do path, a mid-saga crash leaves seats stuck in limbo. Idempotency matters because Kafka's at-least-once delivery means compensations can be triggered more than once. |
| Sync vs async boundary | REST/sync for **request/response** flows (login, catalog browse, "is this seat still available right now"); Kafka for **genuinely decoupled** flows (waitlist notify, seat-release broadcast, analytics/audit trail) | Matches your own PROJECT.md decision. Putting checkout confirmation over Kafka just to "use Kafka more" would force you to build client-side polling/websockets to fake a synchronous UX — a classic over-engineering trap this research explicitly flags as a pitfall. |

### Resilience & API Layer

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| Resilience4j | **2.2.x+** (`resilience4j-spring-boot3` starter) | Circuit breaker, retry, bulkhead, rate limiter around calls to payment service / other microservices | The direct, actively-maintained replacement for Netflix Hystrix (long EOL). Annotation-driven (`@CircuitBreaker`, `@Retry`, `@Bulkhead`), composes independently, and exposes state via Actuator — genuinely useful here because the mock payment service is exactly where you'll want to *simulate* failures and prove your saga's compensation path actually fires. |
| Spring Security 6 + OAuth2 Resource Server | Bundled with Boot 3.5 | JWT auth, buyer/organizer/admin RBAC | Use Spring Security's built-in **OAuth2 Resource Server** support (`NimbusJwtDecoder`, `issuer-uri`/JWKS-based validation) rather than hand-rolling JWT parsing — it correctly handles signature verification, `exp`/`nbf`/`iss`/`aud` claim checks, and key rotation via JWKS caching, all of which are easy to get subtly wrong by hand (accepting `alg: none`, skipping audience checks). Map `scope`/`scp` claims to `SCOPE_*` authorities via `JwtAuthenticationConverter` for method-level `@PreAuthorize` RBAC (buyer/organizer/admin). You don't need a full Spring Authorization Server deployment for a single-frontend project — issue tokens from your own auth service (or Keycloak in Docker if you want a realistic external IdP to practice against) rather than building an OAuth2 *provider* from scratch, which is a different, much larger problem than this project needs. |
| API Gateway | **Spring Cloud Gateway** | Single entry point routing to booking/catalog/auth/payment services, centralizing rate-limiting and auth-token validation | The Spring-native, in-ecosystem choice — reactive, integrates with Spring Security and service discovery, and keeps everything in one language/framework you're already learning. Azure API Management is a legitimate managed alternative but is aimed at multi-team API productization (developer portal, ARM-level lifecycle management) that this single-developer project doesn't need, and it adds an Azure-specific skill that's less portable than "I built a Spring Cloud Gateway." |

### Frontend

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| React | **19.x** | Buyer + organizer web UI | Current stable, and what "React (not Next.js)" in your constraints implies — a client-rendered SPA, not a full-stack meta-framework. |
| Vite | **6.x/7.x** (latest) | Build tool/dev server | Create React App is **officially deprecated** (Feb 2025) and breaks on React 19 due to dependency mismatches — do not start a new project with it. Vite is the React-docs-recommended replacement: near-instant dev server start (Vite: <1s vs CRA: 30s-2min on a medium project) because it serves native ES modules and only processes what's actually requested. |
| React Router | 6.x/7.x | Client-side routing (buyer flow, organizer dashboard, admin) | Standard for SPA routing; no reason to reach for a meta-framework's file-based routing here. |
| State/data-fetching | TanStack Query (React Query) + light client state (Zustand or plain Context) | Server-state caching (catalog, seat availability polling), not a heavy global-state library | This app's real state complexity is server state (seat availability, hold countdown timers) — TanStack Query's polling/invalidation model maps directly onto "is this seat still held" without hand-rolling `useEffect` polling loops. |

### Testing

| Technology | Version | Purpose | When to Use |
|------------|---------|---------|-------------|
| JUnit 5 | 5.x (bundled with Boot 3.5's `spring-boot-starter-test`) | Test framework | Default; JUnit 6 exists for the virtual-thread era (requires Java 17+) but Boot 3.5's starter still targets JUnit 5 — don't fight the starter's pinned version. |
| Mockito | 5.x | Mocking collaborators in unit tests | `@ExtendWith(MockitoExtension.class)`, strict stubbing is the 5.x default (fails a test if a stub is set up but never invoked) — good discipline, don't disable it. |
| Testcontainers | ~1.21.x | Real Postgres/Kafka/Redis in integration tests instead of H2/embedded fakes | This project's entire value proposition is concurrency behavior that an in-memory H2 database *cannot* faithfully reproduce (real MVCC, real row locking semantics). Use a static `@Container` Postgres 17 + Kafka + Redis, wired via `@DynamicPropertySource`, shared across the test class for speed. This is non-negotiable for testing the seat-locking logic honestly. |
| AssertJ | latest | Fluent assertions | Pairs naturally with the above; more readable than raw JUnit assertions for the compound conditions this domain has (seat status transitions, saga state). |

### Infrastructure & DevOps

| Tool | Purpose | Notes |
|------|---------|-------|
| Docker Compose | Local dev environment: Postgres, Kafka (KRaft), Redis, and each Spring Boot service | Use Spring Boot's built-in `spring-boot-docker-compose` support (mark the dependency `developmentOnly` so it never ships in the container image) — it auto-detects the Postgres/Redis containers by image name and wires `JdbcConnectionDetails`/`RedisConnectionDetails` automatically, eliminating manual `application.yml` port/URL juggling. Check the `compose.yaml` into the repo so any collaborator (or a future-you, or an interviewer) can `docker compose up` and get the whole system running. |
| Jenkins | CI/CD for the monorepo (Maven multi-module backend + `frontend/` React app) | Use `when { changeset "..." }` conditions per stage so a frontend-only commit doesn't rebuild every backend module and vice versa. Structure: a top-level `Jenkinsfile` with parallel stages (`backend-build`, `frontend-build`) gated by changeset, then a shared `docker-build-and-push` stage that only fires on `main`/release branches, then a scoped-and-torn-down Azure deploy stage. Keep this pipeline honest about being a *learning* CI/CD setup, not a from-scratch reimplementation of a build-affected-projects tool (Nx/Turborepo-style) — that's out of scope for the value this project is teaching. |
| Azure Container Apps | Hosting for the Spring Boot microservices | **Not Azure App Service, and not Azure Spring Apps.** Container Apps' Consumption plan includes a genuinely free monthly allowance (180,000 vCPU-seconds / 360,000 GiB-seconds / 2M requests, shared per subscription) and scales to zero when idle — exactly matching your "demo/screenshots, not 24/7" constraint. Azure Spring Apps is being retired (all plans sunset by March 2028, closed to new Enterprise customers since March 2025) — Microsoft's own guidance now points new workloads at Container Apps/AKS, so don't invest learning time in a service on its way out. |
| Azure Database for PostgreSQL Flexible Server | Managed Postgres for the (short, scoped) cloud deployment window | Azure's free account tier includes 750 hours/month of Burstable B1MS (enough for continuous single-instance use) plus 32GB storage, free for 12 months — fits your budget constraint directly. Run Postgres in Docker for all local dev; only spin up the managed instance for the demo window. |
| Azure Container Registry | Storing built Docker images for deploy | Standard pairing with Container Apps; use the Basic SKU (cheapest) — you don't need geo-replication or Premium features for a single-region demo deployment. |
| Azure Key Vault | Secrets (DB credentials, JWT signing keys, mock-payment config) | No free tier, but pay-per-operation pricing is negligible at this project's scale. Use **Spring Cloud Azure**'s Key Vault `PropertySource` integration so secrets are injected as normal Spring properties rather than hand-rolling an Azure SDK call — and use a **managed identity** for the Container App to authenticate to Key Vault instead of a stored credential, which is the pattern Azure itself documents and a good "did it right" interview detail. |
| Redis / Kafka in the cloud deployment | Self-hosted as containers (in Compose locally, and as sidecar/companion Container Apps in Azure), **not** Azure Cache for Redis or a managed Kafka (Event Hubs/Confluent Cloud) | Azure Cache for Redis has no free tier (cheapest Basic C0 is roughly $11-16/month, and it doesn't stop billing when idle) — for a project explicitly scoped to free-tier/teardown-when-not-demoing, paying for an always-billing managed cache works against your own budget constraint. Running Redis and a single-broker KRaft Kafka as plain containers alongside your Container Apps costs nothing beyond the compute you're already provisioning, and is authentic to what you'd actually do in a resource-constrained real startup. |

## Alternatives Considered

| Category | Recommended | Alternative | Why Not (for this project) |
|----------|-------------|-------------|-----------------------------|
| Distributed lock client | Redisson `RLock` | Hand-rolled Lettuce `SET NX EX` | Lettuce gives you the primitive, not the safety (no watchdog lease renewal, no fencing token, easy to release someone else's lock) — reinventing this is a well-known way to introduce a subtle production bug, not a valuable learning exercise. |
| Saga coordination | Orchestration | Pure choreography everywhere | Debuggability collapses with only Kafka logs to reconstruct "where is booking #123 right now" across 3+ services — fine for the waitlist flow, painful as the *only* pattern for the money-path booking saga. |
| Spring Boot major version | 3.5.x | 4.0/4.1 | 4.x requires Jakarta EE 11 baseline, which lags in third-party library support and has a thinner tutorial/StackOverflow corpus as of mid-2026 — save the 4.x migration as a deliberate later exercise, not the starting point. |
| Kafka version | 3.9.x (KRaft mode) | 4.0.x | 4.0 fully removes ZooKeeper and is the future, but its Spring Kafka integration (4.0.0-M2/GA) is newer and thinner on community troubleshooting content; 3.9 already supports KRaft, so you get the modern topology without the bleeding edge. |
| Frontend build tool | Vite | Create React App | Officially deprecated, incompatible with React 19 out of the box — a dead end for a new 2026 project. |
| Azure Java hosting | Container Apps | Azure Spring Apps | Being retired industry-wide (sunset by March 2028, no new Enterprise customers since March 2025); Microsoft itself redirects new workloads to Container Apps/AKS. |
| Azure Java hosting | Container Apps | Azure App Service | App Service's free tier is heavily throttled and, more importantly, always-on billing works against the "scoped demo window" cost constraint; Container Apps' consumption plan scales to zero and has a genuinely free monthly allowance. |
| Managed cache/queue | Self-hosted containers | Azure Cache for Redis / Azure Event Hubs | No meaningful free tier on either, and both bill while idle — directly conflicts with the project's explicit free-tier/teardown budget constraint. Fine to demonstrate awareness of them (mention in ARCHITECTURE.md as "what you'd use at real scale"), but don't actually provision them for this project. |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| `synchronized` blocks in virtual-thread-executed code on JDK 21-23 | Causes carrier-thread "pinning," which under a flash-sale spike can silently exhaust the platform-thread pool backing your virtual threads and defeat the entire point of using them | `java.util.concurrent.locks.ReentrantLock`, or upgrade to JDK 24+ where JEP 491 fixes this |
| Netflix Hystrix | Long EOL, no longer maintained, Spring Cloud Netflix stack is legacy | Resilience4j |
| Create React App | Officially deprecated, broken by React 19 | Vite |
| Raw JDBC/manual `SET NX` Redis locking for seat holds | Easy to get wrong in ways that only surface under real concurrency (exactly the failure mode this project is meant to prevent) | Redisson `RLock` |
| Trusting Redis alone as the source of truth for "is this seat sold" | Redis can expire a hold early, split-brain, or simply be down; a lock is a *hint*, not a guarantee | Postgres `UNIQUE(event_id, seat_id)` constraint + pessimistic lock at commit as the real safety net |
| 2PC / XA distributed transactions across services | Doesn't scale, creates tight coupling and availability coupling between booking/payment/notification services — the opposite of what microservice boundaries are for | Saga pattern with explicit compensating actions |
| Kafka for synchronous request/response (e.g., "is checkout confirmed yet?" waiting on a reply topic) | Forces you to build polling/websocket machinery to fake synchronous UX, and is the single most common Kafka-overuse mistake in real systems | Plain REST for anything the user is waiting on a response for in the same interaction |
| Azure Spring Apps for new deployments | Service-wide retirement announced; Microsoft directs new workloads elsewhere | Azure Container Apps |
| Azure Cache for Redis / Event Hubs for this project's budget | No free tier, bills while idle, conflicts with stated cost constraint | Redis/Kafka as plain containers in Compose and in the Container Apps environment |

## Stack Patterns by Variant

- Java 21, Spring Boot 3.5.x, Kafka 3.9.x/Spring Kafka 3.3.x, Redis 7.x
- Because: deepest tutorial/StackOverflow/interview-question overlap, and the concurrency/locking/saga lessons transfer identically to any of these versions — the version numbers aren't where the learning value is.
- Java 25, Spring Boot 4.0/4.1, Kafka 4.0.x/Spring Kafka 4.0.x
- Because: a documented "we upgraded across a major version" migration is itself a strong interview story, but attempting it as the *starting* stack risks losing time to library-compatibility friction that has nothing to do with this project's core learning goals.
- Tear down the Container Apps environment and managed Postgres between demo sessions rather than downgrading the architecture; keep everything running in Docker Compose as the primary dev/demo mode and treat the live Azure deployment as an occasional, short-lived proof-of-deployment exercise.
- Because: this preserves the "I deployed this to a real cloud" portfolio claim without paying for always-on infrastructure you don't need for a side project.

## Version Compatibility

| Package A | Compatible With | Notes |
|-----------|------------------|-------|
| Spring Boot 3.5.x | Spring Framework 6.2.x, Java 17-24 | Java 24+ recommended by Spring for best virtual-thread behavior; Java 21 fully supported. |
| Spring Boot 4.0/4.1 | Spring Framework 7, Jakarta EE 11, Java 17+ (verify current floor before adopting) | Raises baselines across the board (Gradle 9 support added, Servlet container versions bumped) — don't mix Boot 4 with Jakarta EE 10-era third-party libraries without checking compatibility first. |
| Spring Kafka 3.3.x | Kafka client 3.8.1 (compile) / tested against 3.9.0 | Safe pairing for this project. |
| Spring Kafka 4.0.0-M2/GA | Kafka client 4.0.0, KRaft-only (no ZooKeeper support at all) | Only adopt alongside Kafka 4.x brokers. |
| Testcontainers ~1.21.x | JUnit 5, Postgres/Kafka/Redis Docker images | Use `@DynamicPropertySource`, not hardcoded ports, so container port remapping doesn't break tests. |
| Redisson (current) | Redis 6.x-8.x, Spring Boot 3.x | Add as a standalone client alongside (not replacing) Spring Data Redis/Lettuce — use Redisson specifically for the `RLock` API, Lettuce/Spring Data Redis for plain caching. |
| React 19 | Vite 6.x/7.x, React Router 6/7, TanStack Query 5.x | Do not pair React 19 with Create React App — it will fail on dependency resolution. |

## Sources

- [Java Code Geeks — Virtual Threads Two Years In: pinning fixes in JDK 25](https://www.javacodegeeks.com/2026/05/virtual-threads-two-years-in-production-war-stories-the-pinning-edge-cases-and-what-jdk-25-fixed.html) — MEDIUM (cross-checked with BSWEN and JavaPro articles on JEP 491/JDK 24 pinning fix)
- [Spring Boot 4.0 Release Notes (GitHub wiki)](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Release-Notes) — MEDIUM (official project wiki)
- [HeroDevs — Spring Boot Versions, EOL Dates, and Latest Releases (July 2026)](https://www.herodevs.com/blog-posts/spring-boot-versions-eol-dates-and-latest-releases-april-2026) — MEDIUM (cross-checked: Boot 4.1.0 latest, 3.5 OSS EOL June 30 2026)
- [PostgreSQL: PostgreSQL 18 Released!](https://www.postgresql.org/about/news/postgresql-18-released-3142/) — MEDIUM (official postgresql.org)
- [Cybertec — SKIP LOCKED: One of my favorite PostgreSQL 9.5 features](https://www.cybertec-postgresql.com/en/skip-locked-one-of-my-favorite-9-5-features/) — MEDIUM
- [Stormatics — Ensuring Safe Data Modifications in PostgreSQL with SELECT FOR UPDATE](https://stormatics.tech/blogs/ensuring-safe-data-modifications-in-postgresql-with-select-for-update) — MEDIUM
- [Spring for Apache Kafka 4.0.0-M2, and 3.3.5 available now](https://spring.io/blog/2025/04/23/spring-kafka-4-0-0-M2-and-3-3-5-available-now/) — MEDIUM (official spring.io blog)
- [Apache Kafka 4.0: KRaft, New Features, and Migration](https://github.com/AutoMQ/automq/wiki/Apache-Kafka-4.0:-KRaft,-New-Features,-and-Migration) — MEDIUM
- [Redisson — Lettuce Replacement / Feature Comparison: Redisson vs Lettuce](https://redisson.pro/blog/feature-comparison-redisson-vs-lettuce.html) — LOW (vendor blog, directionally consistent with Redis official distributed-locks docs)
- [Redis — Distributed Locks with Redis (official docs)](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/) — MEDIUM (official Redis docs)
- [DEV Community — Redis vs Valkey in 2026: What the License Fork Actually Changed](https://dev.to/synsun/redis-vs-valkey-in-2026-what-the-license-fork-actually-changed-1kni) — LOW (independent blog, cross-checked against redis.io's own "What is Valkey?" post)
- [Redis — What is Valkey? A comparison with Redis](https://redis.io/blog/what-is-valkey/) — MEDIUM (official Redis blog)
- [Resilience4j — Getting Started (official)](https://resilience4j.readme.io/docs/getting-started-3) — MEDIUM (official docs)
- [JOptimize — Spring Security OAuth2 Resource Server: JWT Validation Done Right (2026)](https://joptimize.io/blog/spring-security-oauth2-resource-server-guide-2026) — LOW (blog; cross-checked against Baeldung's OAuth2 Resource Server guide for the same NimbusJwtDecoder/JWKS pattern)
- [Socket.dev — Create React App Officially Deprecated Amid React 19 Compatibility Issues](https://socket.dev/blog/create-react-app-officially-deprecated) — MEDIUM (widely corroborated across multiple 2025/2026 sources in this search)
- [Testcontainers for Java — JUnit 5 integration (official)](https://java.testcontainers.org/test_framework_integration/junit_5/) — MEDIUM (official docs)
- [Mahdi Tilab — Effortless Local Development with Spring Boot Docker Compose Support](https://mtilab.medium.com/effortless-local-development-with-spring-boot-docker-compose-support-c3f348075794) — LOW (blog, but describes documented Spring Boot feature)
- [Microsoft Learn — Azure Spring Apps Retirement Announcement](https://learn.microsoft.com/en-us/azure/spring-apps/basic-standard/retirement-announcement) — MEDIUM (official Microsoft docs)
- [HexMaster — Azure Container Apps Pricing Comparison](https://hexmaster.nl/posts/azure-container-apps-pricing-comparison/) — LOW (independent blog; free-allowance figures cross-checked against Azure's own pricing page)
- [Microsoft Learn — Quickstart: Create an Azure Database for PostgreSQL Flexible Server (free account)](https://learn.microsoft.com/en-us/azure/postgresql/configure-maintain/how-to-deploy-on-azure-free-account) — MEDIUM (official Microsoft docs)
- [cloudpricecheck.com — Azure Cache for Redis: 82 Tiers From $11.39/mo](https://cloudpricecheck.com/azure/cache-for-redis-pricing) — LOW (third-party pricing aggregator; cross-checked against Azure's own Cache for Redis pricing page)
- [Vinsguru — Choreography Saga Pattern With Spring Boot](https://blog.vinsguru.com/choreography-saga-pattern-with-spring-boot/) and [Orchestration Saga Pattern With Spring Boot](https://blog.vinsguru.com/orchestration-saga-pattern-with-spring-boot/) — LOW (blog pair, same author, consistent with broader saga-pattern literature)
- [Hello Interview — Design a Ticket Booking Site Like Ticketmaster](https://www.hellointerview.com/learn/system-design/problem-breakdowns/ticketmaster) — MEDIUM (widely-used system-design interview reference, corroborated by multiple independent Ticketmaster-system-design writeups in this search)
- [Medium — 1 Million Users. 1 Seat. Same Millisecond. How Ticketmaster Actually Locks Your Seat](https://medium.com/@sauravsinha_85458/1-million-users-1-seat-same-millisecond-how-ticketmaster-actually-locks-your-seat-ee25ebe32beb) — LOW (blog, directionally consistent with the seat-hold TTL pattern described across multiple other sources)

<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->

## Conventions

Conventions not yet established. Will populate as patterns emerge during development.
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->

## Architecture

Architecture not yet mapped. Follow existing patterns found in the codebase.
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->

## Project Skills

No project skills found. Add skills to any of: `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, `.github/skills/`, or `.codex/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->

## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:

- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->

<!-- GSD:profile-start -->

## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
