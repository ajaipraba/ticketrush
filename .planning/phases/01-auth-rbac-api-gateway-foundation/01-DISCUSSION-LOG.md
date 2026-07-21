# Phase 1: Auth, RBAC & API Gateway Foundation - Discussion Log

> **Audit trail only.** Do not use as input to planning, research, or execution agents.
> Decisions are captured in CONTEXT.md — this log preserves the alternatives considered.

**Date:** 2026-07-21
**Phase:** 1-Auth, RBAC & API Gateway Foundation
**Areas discussed:** Repo & monorepo bootstrap, Auth service internals, RBAC & admin provisioning, Gateway responsibilities

---

## Repo & Monorepo Bootstrap

| Option | Description | Selected |
|--------|-------------|----------|
| ticketrush, public | Public repo — portfolio piece for interviewers | ✓ |
| ticketrush, private (public later) | Keep private until demo-ready | |
| Different name | Custom name | |

**User's choice:** ticketrush, public

| Option | Description | Selected |
|--------|-------------|----------|
| backend/ + frontend/ split | Root has backend/ (Maven parent + modules) and frontend/ as siblings | ✓ |
| Flat root modules + frontend/ | Parent pom at repo root directly | |

**User's choice:** backend/ + frontend/ split

| Option | Description | Selected |
|--------|-------------|----------|
| Create common module now | Shared 'common' module alongside auth-service/gateway in Phase 1 | ✓ |
| Defer until actually needed | Only auth-service + gateway now, add common in Phase 2 if needed | |

**User's choice:** Create common module now

| Option | Description | Selected |
|--------|-------------|----------|
| Push existing history as-is | Push all 5 planning commits unchanged | ✓ |
| Squash into one initial commit | Combine into a single commit before pushing | |

**User's choice:** Push existing history as-is

| Option | Description | Selected |
|--------|-------------|----------|
| MIT license | Standard permissive license | ✓ |
| No license file | Skip it | |

**User's choice:** MIT license

---

## Auth Service Internals

| Option | Description | Selected |
|--------|-------------|----------|
| RS256 with JWKS endpoint | Asymmetric keypair; auth-service signs, others validate via JWKS | ✓ |
| HS256 shared secret | Symmetric secret shared across services | |

**User's choice:** RS256 with JWKS endpoint

| Option | Description | Selected |
|--------|-------------|----------|
| Postgres, rotating | Refresh tokens in DB, rotated on each use | ✓ |
| Stateless (JWT refresh token, no storage) | Signed JWT refresh token, no DB lookup | |

**User's choice:** Postgres, rotating

| Option | Description | Selected |
|--------|-------------|----------|
| Single users table + role enum | One users table with role column | ✓ |
| Users table + separate role/profile tables | Base table + organizer_profile/admin_profile | |

**User's choice:** Single users table + role enum

| Option | Description | Selected |
|--------|-------------|----------|
| BCrypt (Spring Security default) | Standard default PasswordEncoder | ✓ |
| Argon2 | Stronger modern KDF, more setup | |

**User's choice:** BCrypt (Spring Security default)

---

## RBAC & Admin Provisioning

| Option | Description | Selected |
|--------|-------------|----------|
| Seed script / DB migration | Flyway migration inserts admin user on first startup | ✓ |
| Manual promotion via direct DB update | Sign up as buyer, flip role column manually | |
| Admin-only invite endpoint | Protected endpoint creates admin accounts | |

**User's choice:** Seed script / DB migration

| Option | Description | Selected |
|--------|-------------|----------|
| Exactly one role, fixed at signup | Buyer stays buyer, organizer stays organizer | ✓ |
| Role can be upgraded later | e.g. buyer becomes organizer later | |

**User's choice:** Exactly one role, fixed at signup

| Option | Description | Selected |
|--------|-------------|----------|
| Method-level @PreAuthorize | Spring Security method security on controller/service methods | ✓ |
| URL-pattern based (SecurityFilterChain rules) | Centralized route-based role checks | |
| Both | URL rules + method-level checks | |

**User's choice:** Method-level @PreAuthorize

---

## Gateway Responsibilities

| Option | Description | Selected |
|--------|-------------|----------|
| Gateway validates JWT signature/claims, service enforces roles | Defense-in-depth — gateway checks token validity, service checks roles independently | ✓ |
| Gateway does full auth incl. role checks | Gateway enforces per-route role rules itself | |

**User's choice:** Gateway validates JWT signature/claims, service enforces roles

| Option | Description | Selected |
|--------|-------------|----------|
| Static route config in gateway's application.yml | Hardcoded routes, simple and explicit | ✓ |
| Service discovery (Eureka/Consul) | Dynamic route discovery, added infra | |

**User's choice:** Static route config in gateway's application.yml

| Option | Description | Selected |
|--------|-------------|----------|
| Separate gateway module | backend/gateway/ as its own Spring Boot app | ✓ |
| Combine gateway + auth into one service | Single module doing both | |

**User's choice:** Separate gateway module

---

## Claude's Discretion

- Whether `frontend/` is scaffolded as an empty placeholder now or created fresh in Phase 7.
- Exact Flyway migration tooling/versioning setup for the seed-admin migration and core auth tables.
- Precise JWT/refresh-token expiry durations — standard defaults unless research surfaces a reason to deviate.

## Deferred Ideas

None — discussion stayed within Phase 1 scope. Role-upgrade flows and admin self-service invite endpoints were surfaced as options but not chosen; neither was pulled out as a separate backlog item since neither is an active ask.
