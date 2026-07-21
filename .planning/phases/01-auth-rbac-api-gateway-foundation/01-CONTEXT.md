# Phase 1: Auth, RBAC & API Gateway Foundation - Context

**Gathered:** 2026-07-21
**Status:** Ready for planning

<domain>
## Phase Boundary

Buyers and organizers can sign up and log in with email/password; issued JWTs carry role claims (buyer/organizer/admin) validated consistently by both the API Gateway and a downstream auth-service; a role-protected endpoint correctly allows/denies per role; a refresh-token flow keeps sessions alive; the API Gateway routes authenticated requests to backend services; every service exposes Swagger/OpenAPI docs and an Actuator health endpoint; the full local stack (Postgres, Redis, Kafka, auth-service, gateway) starts with a single `docker compose up`.

This is also the project's bootstrap phase: no GitHub repo, no Maven modules, and no code exist yet — only planning docs (`.planning/`) and a local-only git history (5 commits) on this machine.

</domain>

<decisions>
## Implementation Decisions

### Repo & Monorepo Bootstrap
- **D-01:** Create a new GitHub repository named `ticketrush`, public visibility, from the start (this is a portfolio piece meant to be shown to interviewers).
- **D-02:** Push the existing local git history (5 planning-only commits) to the new remote as-is — do not squash. Preserves the real "init → research → requirements → roadmap" timeline.
- **D-03:** Add an MIT license file at repo root.
- **D-04:** Monorepo layout: `backend/` (Maven multi-module — parent pom + one module per service) and `frontend/` (React/Vite app) as sibling top-level folders.
- **D-05:** Create a shared `backend/common/` Maven module in Phase 1 (even though only `auth-service` needs it right now) for shared DTOs/exception handling — establishes the pattern before more services are added in Phase 2+.
- **D-06:** Phase 1 creates exactly two service modules under `backend/`: `auth-service` and `gateway`, plus the `common` module and the root parent pom. `frontend/` folder can be created as an empty placeholder or deferred to Phase 7 at Claude's discretion (not discussed in detail — low stakes).

### Auth Service Internals
- **D-07:** JWT signing uses RS256 with an asymmetric keypair. `auth-service` holds the private key and signs tokens; it exposes a JWKS endpoint. The gateway and any downstream service validate tokens via `NimbusJwtDecoder` against the JWKS — no service other than auth-service ever sees the private key.
- **D-08:** Refresh tokens are stored in Postgres and rotated on each use (old token invalidated when a new one is issued) — enables session revocation and reuse/theft detection.
- **D-09:** User/role schema is a single `users` table with a `role` enum column (`BUYER` / `ORGANIZER` / `ADMIN`) — one user has exactly one role, no separate role-specific profile tables in Phase 1.
- **D-10:** Password hashing uses BCrypt (Spring Security's default `PasswordEncoder`) — no need for Argon2 at this stage.

### RBAC & Admin Provisioning
- **D-11:** There is no public "sign up as admin" flow. The first admin account is created via a seed script / Flyway migration that inserts one admin user with an env-configurable password on first startup — repeatable across environments, no manual DB surgery needed.
- **D-12:** A user's role is fixed at signup for the lifetime of the account in v1 — no role-upgrade flow (e.g., buyer becoming an organizer later) is in scope. If this is wanted later, it's a new capability for a future phase.
- **D-13:** RBAC is enforced via Spring Security method-level `@PreAuthorize` annotations (e.g., `@PreAuthorize("hasRole('ORGANIZER')")`) on controller/service methods in each downstream service — not centralized URL-pattern matching in the `SecurityFilterChain`.

### Gateway Responsibilities
- **D-14:** The gateway validates JWT signature and claims (via JWKS, rejecting malformed/expired/unsigned tokens) before routing a request through. It does **not** enforce fine-grained role checks itself — each downstream service independently re-checks roles via its own `@PreAuthorize` rules. This is deliberate defense-in-depth: a service must never trust an unchecked "already authorized" header from the gateway alone.
- **D-15:** Gateway routing uses static route configuration in `application.yml` (e.g., `/api/auth/** → auth-service:8081`) — no service discovery (Eureka/Consul) in Phase 1. Routes are added manually as new services come online in later phases.
- **D-16:** The gateway is its own separate Spring Boot module (`backend/gateway`) — never combined with `auth-service`.

### Claude's Discretion
- Whether `frontend/` is scaffolded as an empty placeholder now or created fresh in Phase 7 (D-06) — low-stakes, not worth a dedicated question.
- Exact Flyway migration tooling/versioning setup for the seed-admin migration (D-11) and for the `users`/refresh-token tables (D-08, D-09) — implementation detail for planning/research, not a vision decision.
- Precise JWT/refresh-token expiry durations (access token minutes, refresh token days) — standard defaults unless research surfaces a reason to deviate.

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Project-level
- `.planning/PROJECT.md` — Core value, constraints (timeline, budget, repo structure, tech stack, scope discipline), builder profile, key decisions table
- `.planning/REQUIREMENTS.md` — AUTH-01 through AUTH-05, PLAT-01, PLAT-02, PLAT-03, PLAT-05 (this phase's requirement IDs), out-of-scope list
- `.planning/ROADMAP.md` §Phase 1 — Goal, mode, dependencies, success criteria for this phase
- `.planning/STATE.md` — Current project state, accumulated decisions, blockers/concerns log

### Tech stack guidance relevant to this phase
- CLAUDE.md (project root) — Recommended Stack tables for Spring Security 6 + OAuth2 Resource Server (JWKS/`NimbusJwtDecoder` pattern, `JwtAuthenticationConverter` for `SCOPE_*`/role mapping), Spring Cloud Gateway rationale, Docker Compose (`spring-boot-docker-compose`, mark `developmentOnly`), Testcontainers requirement for integration tests, "What NOT to Use" table (no Hystrix, no `synchronized` in virtual-thread code)

No other external specs/ADRs exist yet — this is the project's first phase.

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- None — no code exists yet. This phase creates the first services from scratch.

### Established Patterns
- None yet. This phase's conventions (Maven module layout, `common` module shape, Spring Security JWKS setup, Docker Compose service naming) become the baseline every later phase follows.

### Integration Points
- N/A for this phase — it establishes the integration points (gateway routing table, JWKS endpoint, shared `common` DTOs/exceptions) that Phase 2+ services will plug into.

</code_context>

<specifics>
## Specific Ideas

- Repo must be public on GitHub under the name `ticketrush`, with existing local commit history preserved and pushed as-is, plus an MIT license.
- JWKS-based RS256 signing specifically requested over a shared-secret approach, matching the OAuth2 Resource Server pattern already documented in the project's tech stack doc.
- Defense-in-depth requirement: the gateway must not be the only place that checks roles — downstream services must independently re-verify via `@PreAuthorize`, even though the gateway already validates the token.

</specifics>

<deferred>
## Deferred Ideas

None — discussion stayed within Phase 1 scope. (Role-upgrade flows and admin self-service invite endpoints were considered and explicitly deferred — see D-12 and the "Admin-only invite endpoint" option not chosen for D-11 — but weren't pulled out as separate backlog items since neither is an active ask.)

</deferred>

---

*Phase: 1-Auth, RBAC & API Gateway Foundation*
*Context gathered: 2026-07-21*
