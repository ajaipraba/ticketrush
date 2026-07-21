---
phase: 1
slug: auth-rbac-api-gateway-foundation
# status lifecycle: draft (seeded by plan-phase) → validated (set by validate-phase §6)
# audit-milestone §5.5 distinguishes NOT-VALIDATED (draft) from PARTIAL (validated + nyquist_compliant: false) (#2117)
status: draft
nyquist_compliant: false
wave_0_complete: false
created: 2026-07-21
---

# Phase 1 — Validation Strategy

> Per-phase validation contract for feedback sampling during execution.

---

## Test Infrastructure

| Property | Value |
|----------|-------|
| **Framework** | JUnit 5 (bundled via `spring-boot-starter-test`, version managed by Boot 3.5.16 BOM) + Mockito 5.x + AssertJ + Testcontainers (Postgres) |
| **Config file** | none yet — Wave 0 gap (greenfield phase) |
| **Quick run command** | `./mvnw -pl backend/auth-service test` (module-scoped, fast unit tests) |
| **Full suite command** | `./mvnw -f backend/pom.xml verify` (all modules, including Testcontainers-backed integration tests) |
| **Estimated runtime** | ~90-180 seconds (Testcontainers Postgres startup dominates) |

---

## Sampling Rate

- **After every task commit:** Run `./mvnw -pl <module> test`
- **After every plan wave:** Run `./mvnw -f backend/pom.xml verify`
- **Before `/gsd-verify-work`:** Full suite must be green
- **Max feedback latency:** 180 seconds

---

## Per-Task Verification Map

*Task ID / Plan / Wave columns to be filled by the planner as it maps requirements to concrete tasks. Requirement-to-test mapping below is derived from research.*

| Task ID | Plan | Wave | Requirement | Threat Ref | Secure Behavior | Test Type | Automated Command | File Exists | Status |
|---------|------|------|-------------|------------|-----------------|-----------|-------------------|-------------|--------|
| TBD | TBD | TBD | AUTH-01 | V2 Authentication | Buyer signup + login returns 200 + valid JWT | integration (Testcontainers Postgres) | `./mvnw -pl backend/auth-service -Dtest=AuthControllerIT test` | ❌ W0 | ⬜ pending |
| TBD | TBD | TBD | AUTH-02 | V2 Authentication | Organizer signup with `role=ORGANIZER` persists correctly | integration | `./mvnw -pl backend/auth-service -Dtest=AuthControllerIT test` | ❌ W0 | ⬜ pending |
| TBD | TBD | TBD | AUTH-03 | V4 Access Control | Issued JWT carries `role` claim; both gateway and a downstream service accept it | integration (multi-module, real HTTP through gateway route) | `./mvnw -f backend/pom.xml verify` | ❌ W0 | ⬜ pending |
| TBD | TBD | TBD | AUTH-04 | V4 Access Control | Buyer denied / organizer allowed on a role-protected endpoint | unit + integration (`@PreAuthorize`) | `./mvnw -pl backend/auth-service -Dtest=OrganizerControllerSecurityIT test` | ❌ W0 | ⬜ pending |
| TBD | TBD | TBD | AUTH-05 | V3 Session Management | Refresh flow issues a new token and invalidates the old one; reuse of the old token is rejected | integration (Testcontainers Postgres) | `./mvnw -pl backend/auth-service -Dtest=RefreshTokenIT test` | ❌ W0 | ⬜ pending |
| TBD | TBD | TBD | PLAT-01 | V4 Access Control | Gateway routes `/api/auth/**` to `auth-service` and rejects an invalid JWT before routing | integration | `./mvnw -pl backend/gateway -Dtest=GatewayRoutingIT test` | ❌ W0 | ⬜ pending |
| TBD | TBD | TBD | PLAT-02 | — | Swagger UI reachable at `/swagger-ui/index.html` for `auth-service` | smoke | `curl -f http://localhost:8081/swagger-ui/index.html` | ❌ W0 | ⬜ pending |
| TBD | TBD | TBD | PLAT-03 | — | `/actuator/health` returns `UP` for both services | smoke | `curl -f http://localhost:8081/actuator/health && curl -f http://localhost:8080/actuator/health` | ❌ W0 | ⬜ pending |
| TBD | TBD | TBD | PLAT-05 | — | `docker compose up` starts Postgres, Redis, Kafka, auth-service, gateway all healthy | manual/scripted smoke | `docker compose up -d && docker compose ps` (all `healthy`/`running`) | ❌ W0 | ⬜ pending |

*Status: ⬜ pending · ✅ green · ❌ red · ⚠️ flaky*

---

## Wave 0 Requirements

- [ ] `backend/pom.xml` — parent aggregator POM with Spring Boot + Spring Cloud BOM management
- [ ] `backend/auth-service/src/test/java/.../AuthControllerIT.java` — covers AUTH-01, AUTH-02
- [ ] `backend/auth-service/src/test/java/.../RefreshTokenIT.java` — covers AUTH-05
- [ ] `backend/auth-service/src/test/java/.../OrganizerControllerSecurityIT.java` — covers AUTH-04
- [ ] `backend/gateway/src/test/java/.../GatewayRoutingIT.java` — covers AUTH-03, PLAT-01
- [ ] Shared Testcontainers Postgres base class/`@DynamicPropertySource` wiring (single `@Container` instance reused across `auth-service`'s IT classes)
- [ ] Framework install: `spring-boot-starter-test` + `org.testcontainers:postgresql` + `org.testcontainers:junit-jupiter` added to `auth-service`'s POM

---

## Manual-Only Verifications

| Behavior | Requirement | Why Manual | Test Instructions |
|----------|-------------|------------|-------------------|
| Full local stack boots healthy | PLAT-05 | Docker Compose orchestration across 5 containers is impractical to assert purely via Testcontainers-in-Maven; verified as a manual/scripted smoke check | Run `docker compose up -d`, then `docker compose ps` and confirm Postgres/Redis/Kafka/auth-service/gateway all report `healthy`/`running` |

---

## Validation Sign-Off

- [ ] All tasks have `<automated>` verify or Wave 0 dependencies
- [ ] Sampling continuity: no 3 consecutive tasks without automated verify
- [ ] Wave 0 covers all MISSING references
- [ ] No watch-mode flags
- [ ] Feedback latency < 180s
- [ ] `nyquist_compliant: true` set in frontmatter

**Approval:** pending
