# TicketRush

## What This Is

TicketRush is a distributed event-ticketing and reservation platform (concerts, movies, sports fixtures) — the kind of system that has to survive a "tickets go on sale at noon" flash-sale spike without double-selling a single seat. It's being built from scratch as a hands-on learning vehicle for a Java backend developer (~3.8 YOE with Spring Boot/REST/JDBC/MySQL-Postgres/Spring Security) moving toward mid/senior backend and full-stack roles, and it will live in the builder's own GitHub repo as a portfolio piece they can defend in interviews line by line.

## Core Value

A ticket for a specific seat/slot can never be sold to two different buyers, even under massive concurrent demand at a sale opening — every other feature (catalog, payments, notifications, waitlists) exists in service of that one guarantee.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Event catalog & discovery (browse events, venues, showtimes/seat maps)
- [ ] High-concurrency seat/ticket reservation with zero overselling under load
- [ ] Booking → payment → confirmation flow with saga-based failure compensation (payment fails → seat auto-released)
- [ ] Waitlist / notify-me for sold-out events, resolved asynchronously via events
- [ ] Multi-role auth: buyer, event organizer, admin (JWT/OAuth2 + RBAC)
- [ ] Organizer-side event & inventory management (create events, seat maps, pricing tiers)
- [ ] Order history, ticket/booking lookup, cancellation & refund flow
- [ ] Admin dashboard: sales metrics, capacity, fraud/abuse signals (basic)
- [ ] React frontend covering buyer flow (browse → seat select → checkout) and organizer flow (event setup, sales dashboard)
- [ ] Observability: structured logging, metrics, health checks, distributed tracing across services
- [ ] Containerized local dev (Docker Compose) and CI/CD pipeline (Jenkins) to a real Azure environment, scoped to free-tier/credits

### Out of Scope

- Real payment processing (Stripe/Razorpay live charges) — a mock/simulated payment service is enough to teach saga/failure-handling patterns without real money or compliance overhead
- Native mobile apps — React web frontend only; mobile responsiveness is enough
- Recommendation engine / ML-based personalization — interesting but orthogonal to the core concurrency/distributed-systems learning goals
- Multi-currency / multi-region — one currency, one region is enough to teach the hard problems without i18n sprawl
- Seat-level venue map rendering as a pixel-accurate interactive graphic — a structured seat-grid model (row/section/seat, tiered pricing) is enough; skip canvas/SVG venue-map artistry
- Long-running always-on Azure hosting — deploy for demo/screenshots and short windows scoped to free tier/credits, not 24/7 production hosting (cost constraint, see Constraints)

## Context

**Builder profile:** ~3.8 years professional Java experience — Spring Boot, Spring MVC, REST APIs, JDBC/Hibernate basics, MySQL/PostgreSQL, Spring Security with JWT/OAuth2, Maven, third-party integrations (payment/document/e-sign APIs), some AWS (S3, IAM) and "basic" Azure exposure, JUnit/Mockito at a basic level, microservices experience but no message queue/event-streaming background, no Docker/Kubernetes/CI-CD depth, no personal/open-source portfolio project yet.

**Why this domain was chosen over generic e-commerce/order-inventory:** ticket flash-sales concentrate the exact hard problems the builder wants (race conditions on a shared resource, distributed locking, saga-based rollback, event-driven waitlists) into a single, viscerally understandable scenario that's easy to explain in an interview ("prevent double-selling the same seat when 10,000 people hit buy in the same second"), rather than spreading concurrency concerns thinly across a broad catalog/cart/shipping domain.

**Explicit anti-goal:** technologies must not be added for resume-keyword coverage. Every technology in this project is required to solve a real problem this domain actually has (see Key Decisions for the mapping).

**Learning approach:** this is project-based learning, not code generation. Boilerplate/scaffolding can be automated, but core business logic, concurrency-critical code, and architectural decisions should be implemented (or at least attempted first) by the builder, with the assistant teaching the "what problem / why this approach / how it works internally / alternatives & tradeoffs / common production failures / interview questions" for each significant concept as it comes up — not just handing over finished code.

**Prior art referenced:** the builder's resume (`Jayaprabagaran_Aruna.pdf`, kept in this directory) shows two real work projects (a seller-facing eCommerce insurance SaaS platform, and a hospital management system) that already cover CRUD, REST, RBAC, and basic microservices — this project must go meaningfully beyond that baseline, specifically into concurrency/threading, event streaming (Kafka), distributed transactions (Saga), caching (Redis), containerization/CI-CD, and cloud deployment, which are the gaps visible in the resume today.

## Constraints

- **Timeline**: Steady side-project pace, roughly 8-12 hours/week alongside a full-time job, targeting a working core platform in ~3-4 months — phases should be sized for weekend/evening sessions, not marathon sprints
- **Budget**: Azure usage must stay within free tier / student credits — build and validate everything locally via Docker Compose first; real cloud deployment happens late, is tightly scoped, and is torn down when not actively being demoed
- **Repo structure**: Single GitHub monorepo (backend services as a Maven multi-module build, plus a `frontend/` React app) — chosen for simpler Git workflow while learning, and a single link to show on a resume
- **Tech stack**: Java 21+ (LTS, virtual threads available), Spring Boot 3.x ecosystem, PostgreSQL as primary datastore, Kafka for eventing, Redis for caching/locking, React (not Next.js) for the frontend — kept intentionally mainstream/current rather than exotic, since the goal is defensible, in-demand skills
- **Scope discipline**: meaningful microservice boundaries only — avoid splitting into more services than the domain actually justifies just to "practice microservices"

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Domain: event ticketing platform (not generic e-commerce/order-inventory, not ride-dispatch) | Concentrates race-condition/inventory-locking/saga/waitlist problems into one interview-friendly scenario; ride-dispatch was judged too large in scope for the available time budget | — Pending |
| Java 21+ with virtual threads considered per-service, not blanket-applied | Virtual threads solve real problems for I/O-bound, high-fan-out services (e.g. booking/reservation under load) — must be justified per service, not applied everywhere just to "use" the feature | — Pending |
| Kafka reserved for genuinely asynchronous, decoupled flows (waitlist notify, seat-release events, analytics) — REST/sync calls for request/response flows (auth, catalog reads, checkout confirmation) | Avoids the common mistake of over-using Kafka for things that are really synchronous request/response, which the research phase will validate against real-world pitfalls | — Pending |
| Saga pattern (likely choreography via Kafka events, orchestration considered as alternative) for booking → payment → confirmation | Distributed transaction across booking + payment + notification services needs explicit compensating-action design rather than a 2PC-style illusion of atomicity | — Pending |
| Redis used for both caching (event/catalog reads) and distributed locking (seat reservation under contention) | Two distinct, genuine problems (read latency, and mutual exclusion across service instances) rather than caching for its own sake | — Pending |
| Mock/simulated payment service instead of real Stripe/Razorpay integration | Teaches failure-handling, retries, and saga compensation without real-money/compliance overhead | — Pending |
| Azure deployment scoped to free tier/credits, not always-on | Cost control — the learning goal (Azure Container Apps/Registry, Azure Postgres, Key Vault, deployment mechanics) doesn't require 24/7 uptime | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-07-21 after initialization*
