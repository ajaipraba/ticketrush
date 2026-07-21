# Walking Skeleton — TicketRush

**Phase:** 1
**Generated:** 2026-07-21

## Capability Proven End-to-End

> The smallest user-visible capability that exercises the full stack.

A buyer or organizer can `docker compose up` the whole local stack, sign up and log in through the API Gateway, receive an RS256 JWT carrying their role, and reach a role-protected endpoint that the gateway routes to and a downstream service independently authorizes — all persisted in real Postgres, with every service exposing Swagger and an Actuator health endpoint.

## Architectural Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Build system | Maven multi-module under `backend/` (parent aggregator pom, `packaging=pom`), driven by the Spring-Initializr Maven Wrapper (`mvnw`/`mvnw.cmd`) | D-04/D-05; system `mvn` is not on PATH (RESEARCH Environment Availability) — wrapper removes the install dependency for every future phase. |
| Framework baseline | Java 21 (Temurin 21.0.11), Spring Boot 3.5.16 (final 3.5 OSS patch), Spring Cloud 2025.0.3 | CLAUDE.md-locked stack. EOL note surfaced (RESEARCH Open Question 1) — non-blocking for a portfolio/learning project; recorded so the choice is made with current info. |
| Auth / token model | Self-issued RS256 JWT via `NimbusJwtEncoder`; `auth-service` holds the sole private key and publishes `/.well-known/jwks.json`; every other service validates via `NimbusJwtDecoder`/`ReactiveJwtDecoder` against JWKS only | D-07. No Spring Authorization Server (oversized for a single-frontend project). |
| Password + refresh storage | BCrypt (`BCryptPasswordEncoder`, strength 10) for passwords; refresh tokens stored **hashed** (SHA-256) and rotated with reuse-detection | D-08, D-10, RESEARCH Pitfall 3. |
| RBAC placement | Gateway performs coarse JWT signature/exp/iss validation only; each downstream service independently re-validates and enforces roles via `@PreAuthorize` + `@EnableMethodSecurity` | D-13/D-14 — defense-in-depth; the gateway is never the sole trust boundary. |
| Data layer | PostgreSQL 17 via Spring Data JPA; schema owned by Flyway (`flyway-core` + `flyway-database-postgresql`, both required); admin seeded by a `pgcrypto` SQL migration | D-08/D-09/D-11, RESEARCH Pattern 3 + Pitfall 1. |
| Gateway | Spring Cloud Gateway, WebFlux/reactive, `spring-cloud-starter-gateway-server-webflux` (renamed artifact), static route table in `application.yml` — no service discovery | D-15/D-16, RESEARCH State of the Art. |
| Local orchestration | Single root `compose.yaml` (Postgres, Redis, Kafka in KRaft mode, auth-service, gateway) wired via `spring-boot-docker-compose` marked `developmentOnly` | PLAT-05, CLAUDE.md convention. Redis + Kafka boot healthy but are unused by app code in Phase 1 (reserved for Phase 2+). |
| Directory layout | `backend/{pom.xml, common, auth-service, gateway}` + `frontend/` (empty placeholder) + `compose.yaml` + `LICENSE` (MIT) as siblings under repo root | D-03/D-04/D-06. `frontend/` created as a placeholder now for monorepo consistency (RESEARCH Assumption A2). |
| Repo | New **public** GitHub repo `ticketrush`; existing 5-commit local planning history pushed as-is (not squashed); MIT license | D-01/D-02/D-03. |

## Stack Touched in Phase 1

- [x] Project scaffold (parent pom, three modules, Maven Wrapper, `.gitignore`, MIT license) — Plan 01
- [x] Routing — gateway static route `/api/auth/**` → `auth-service`, and `/api/organizer/**` → `auth-service` — Plan 05
- [x] Database — real write (signup persists a `users` row) AND real read (login loads it), Flyway-managed schema — Plan 02
- [x] Auth interaction — signup + login issuing an RS256 JWT, JWKS validation, refresh rotation, role-protected endpoint — Plans 02/03/04
- [x] Deployment — `docker compose up` brings the full stack up healthy locally (no cloud in Phase 1; Azure deferred to Phase 8) — Plans 01 + 05

## Out of Scope (Deferred to Later Slices)

> Explicit, to prevent later phases re-litigating Phase 1's minimalism.

- Rate limiting / brute-force / credential-stuffing protection on login — deferred to **ADMN-01, Phase 6** (RESEARCH Pitfall 6).
- Role-upgrade / role-change flows (e.g., buyer → organizer) — out of v1 (D-12).
- Public admin self-signup or admin invite endpoints — admin is seed-only (D-11).
- Persisted/rotated signing keypair across restarts — Phase 1 regenerates on boot (acceptable for local dev; RESEARCH Pitfall 5). Revisit if a later phase needs sessions to survive an `auth-service` restart.
- Service discovery (Eureka/Consul) — static routes only (D-15).
- Distributed tracing / centralized log aggregation — deferred to **PLAT-04, Phase 8**.
- CI/CD (Jenkins) and Azure deployment — deferred to **Phase 8** (PLAT-07/PLAT-08).
- `frontend/` implementation — placeholder only; real React app is **Phase 7**.
- Redis-backed locking and Kafka eventing — containers boot healthy but are unused by app code until **Phase 3** (Redis) / **Phase 5** (Kafka).

## Subsequent Slice Plan

Each later phase adds one vertical slice on top of this skeleton without altering its architectural decisions:

- Phase 2: Organizer event/seat-map/pricing CRUD + cached buyer browse (adds `catalog-service` module + gateway route, reuses `common`, JWKS validation, `@PreAuthorize` pattern).
- Phase 3: Seat reservation with zero-oversell under load + admission queue (Core Value — introduces Redisson + Postgres pessimistic locking).
- Phase 4: Checkout, orchestrated payment saga, order issuance.
- Phase 5: Kafka/outbox eventing — cancellation, waitlist, notifications.
- Phase 6: Organizer/admin reporting + Redis rate-limiting (ADMN-01).
- Phase 7: React frontend for buyer + organizer flows.
- Phase 8: Observability, Jenkins CI/CD, scoped Azure deployment.
