# Phase 1: Auth, RBAC & API Gateway Foundation - Research

**Researched:** 2026-07-21
**Domain:** Spring Security 6 OAuth2 Resource Server (self-issued RS256 JWT), Spring Cloud Gateway, Maven multi-module bootstrap, Flyway seed migrations, Docker Compose multi-service local dev
**Confidence:** MEDIUM-HIGH (core patterns HIGH; exact dependency patch versions MEDIUM — verify at scaffold time; one critical lifecycle finding flagged below)

## Summary

Phase 1 is a bootstrap phase: nothing exists yet except `.planning/`. The work is mechanical but has several sequencing traps that are easy to get wrong on a first pass — a self-issued JWKS endpoint (no Spring Authorization Server), a WebFlux-based gateway sitting next to a servlet-based auth-service (mixed reactive/non-reactive stack in one repo), Flyway 10+'s split-out Postgres module, and a refresh-token table that must be designed for rotation-with-reuse-detection from day one because retrofitting it later means a breaking schema change.

The single most important finding this session: **Spring Boot 3.5's OSS support window ended June 30, 2026** — three weeks before today's research date. `3.5.16` (released June 25, 2026) is the final OSS patch that will ever ship for that line; no further free security patches are coming. CLAUDE.md's Tech Stack section is authoritative for this project and explicitly chose 3.5.x over 4.x, deliberately trading immediate cloud-native freshness for tutorial/Q&A depth — but that tradeoff was evaluated before the EOL date passed. This doesn't block Phase 1 (a portfolio/learning project doesn't need a live CVE patch stream), but it is surfaced prominently in Open Questions so the decision is made with current information, not stale information.

Everything else is a standard, well-documented Spring ecosystem pattern: `NimbusJwtEncoder`/`NimbusJwtDecoder` for self-issued RS256 tokens and JWKS, Spring Cloud Gateway's renamed `spring-cloud-starter-gateway-server-webflux` artifact validating tokens via `ReactiveJwtDecoder`, a parent-POM Maven multi-module layout under `backend/`, and `spring-boot-docker-compose` wiring Postgres/Redis/Kafka automatically.

**Primary recommendation:** Build `backend/common` (plain DTOs/exceptions, no framework-specific advice classes), `backend/auth-service` (Spring MVC/servlet, issues + validates its own RS256 JWTs, exposes `/.well-known/jwks.json`), and `backend/gateway` (Spring Cloud Gateway, WebFlux/reactive, validates via JWKS only — no role checks) as three independent Maven modules under a `backend/pom.xml` parent that itself extends `spring-boot-starter-parent:3.5.16`. Wire Postgres/Redis/Kafka via `spring-boot-docker-compose` (developmentOnly) in a single root `compose.yaml`.

## Architectural Responsibility Map

| Capability | Primary Tier | Secondary Tier | Rationale |
|------------|-------------|----------------|-----------|
| Signup / login (buyer, organizer) | API/Backend (`auth-service`) | Database/Storage (`users` table) | Credential verification and password hashing must happen server-side against persisted state; no browser-side auth logic in a JWT/API-gateway architecture. |
| JWT issuance + signing (RS256) | API/Backend (`auth-service`) | — | Only `auth-service` ever holds the private key (D-07) — this is a hard boundary, not a convenience choice. |
| JWKS publication | API/Backend (`auth-service`) | — | The public-key set is derived from the same keypair that signs tokens; co-locating avoids a key-distribution problem. |
| Coarse-grained JWT validation (signature/exp/iss) | API/Backend (`gateway`) | API/Backend (each downstream service, redundantly) | Gateway validates first as a cheap reject-fast filter; every downstream service independently re-validates via its own `NimbusJwtDecoder` — never trusts an "already validated" header (D-14). |
| Fine-grained RBAC (`@PreAuthorize`) | API/Backend (each downstream service) | — | Explicitly NOT the gateway's job per D-13/D-14 — defense-in-depth, method-level checks live where the protected resource lives. |
| Refresh-token rotation + reuse detection | API/Backend (`auth-service`) | Database/Storage (`refresh_tokens` table) | Rotation state must be transactionally consistent with the issuing service; storage is the durability backstop. |
| Request routing to backend services | API/Backend (`gateway`) | — | Single entry point per PLAT-01; static `application.yml` routes (D-15), no service discovery in Phase 1. |
| API documentation (Swagger/OpenAPI) | API/Backend (each service) | — | Per-service `springdoc-openapi` auto-generation; convention established here applies to every future service (PLAT-02). |
| Health/observability | API/Backend (each service, Actuator) | — | Local-only in Phase 1; no centralized aggregation yet (PLAT-03). |
| Local multi-service orchestration | Infra / Docker Compose | — | Not an application tier — `compose.yaml` + `spring-boot-docker-compose` auto-wires connection details for Postgres/Redis; doesn't fit the Browser/SSR/API/CDN/DB taxonomy but is a first-class Phase 1 deliverable (PLAT-05). |

## Standard Stack

### Core
| Library | Version | Purpose | Why Standard |
|---------|---------|---------|--------------|
| Spring Boot | **3.5.16** (final OSS patch, released 2026-06-25) | App framework baseline for `auth-service` and `gateway` | Matches CLAUDE.md's locked stack decision. `3.5.16` is the terminal build of the 3.5 line — see Open Questions for the EOL finding. [CITED: spring.io blog "Spring Boot 3.5.15/3.5.16 available now"; HeroDevs "Spring Boot Versions, EOL Dates" July 2026] |
| Spring Cloud | **2025.0.3** ("Northfields", built on Boot 3.5.15, compatible across the 3.5.x series) | BOM for `gateway` module | Confirmed release-train pairing for Spring Boot 3.5.x; this is the last OSS release of the 2025.0.x train (OSS support also ended June 30, 2026, in lockstep with Boot 3.5). [CITED: spring.io "Spring Cloud 2025.0.3 (aka Northfields) Has Been Released"] |
| `org.springframework.boot:spring-boot-starter-oauth2-resource-server` | managed by Boot 3.5.16 BOM | JWT validation (`NimbusJwtDecoder`) in `auth-service` and downstream services; also supplies `NimbusJwtEncoder`/`spring-security-oauth2-jose` used for **issuing** tokens in `auth-service` | Same starter provides both directions — do not add a separate JWT library (jjwt, java-jwt) just for signing; `NimbusJwtEncoder` (package `org.springframework.security.oauth2.jwt`) ships in `spring-security-oauth2-jose`, which this starter already pulls in. [CITED: Baeldung "JWS + JWK in a Spring Security OAuth2 Application"] |
| `org.springframework.cloud:spring-cloud-starter-gateway-server-webflux` | managed by Spring Cloud 2025.0.3 BOM | Gateway routing + reactive JWT filter | **Renamed artifact** — the pre-4.x name `spring-cloud-starter-gateway` is deprecated as of the 2025.0 train; using the old name still works but logs a deprecation warning. Use the new name from day one. [CITED: docs.spring.io "How to Include Spring Cloud Gateway"; OpenRewrite "Migrate to New Spring Cloud Gateway Modules and Starters"] |
| `org.flywaydb:flyway-core` + `org.flywaydb:flyway-database-postgresql` | ~11.x (managed by Boot 3.5.16 BOM — verify exact patch with `mvn dependency:tree` at scaffold time) | Schema migrations (`users`, `refresh_tokens`, seed-admin) | **Both dependencies are required** — Flyway 10+ extracted all non-embedded database support (including PostgreSQL) out of `flyway-core` into per-database modules. Adding only `flyway-core` produces `Unsupported Database: PostgreSQL <version>` at startup. This has broken many Spring Boot 3.3+/3.5 upgrades and is the single most-reported Flyway+Postgres gotcha in this Boot generation. [CITED: GitHub spring-boot#44525 "Spring boot 3.4.3 breaks flyway with Postgres"; X/simas_ch dependency-extraction note, cross-checked against dev-solve.com "Flyway PostgreSQL Support in Spring Boot 3.3.0"] |
| `org.springdoc:springdoc-openapi-starter-webmvc-ui` | 2.8.x | Swagger/OpenAPI UI for `auth-service` (servlet stack) | Standard springdoc starter for Spring MVC apps; auto-generates from controller annotations, no hand-written OpenAPI YAML. [CITED: springdoc.org; Baeldung "Set JWT with Spring Boot and Swagger UI"] |
| `org.postgresql:postgresql` | managed by Boot BOM | JDBC driver | Standard, version pinned transitively — do not override manually. |

### Supporting
| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| `spring-boot-starter-data-jpa` | managed | `users`/`refresh_tokens` entity persistence | Standard Spring Data JPA repositories for `auth-service`; no need for raw JDBC here (contention-sensitive locking work is Phase 3, not Phase 1). |
| `spring-boot-starter-validation` | managed | Bean Validation on signup/login DTOs (`@Email`, `@NotBlank`, `@Size`) | Every public-facing request DTO in `auth-service`; prevents malformed input from reaching the service layer. |
| `spring-boot-starter-actuator` | managed | `/actuator/health` per service (PLAT-03) | Required in both `auth-service` and `gateway`; gateway additionally gets the `gateway` actuator endpoint (routes introspection) — do not expose that one publicly (see Pitfalls). |
| `spring-boot-docker-compose` | managed, **scope `developmentOnly`** | Auto-wires `JdbcConnectionDetails`/Redis connection details from `compose.yaml` container names, disabled outside dev | Must be marked `developmentOnly` in the POM so it never ships in the runnable JAR/container image (CLAUDE.md convention, confirmed still current). [CITED: docs.spring.io "Docker Compose Support"] |

### Alternatives Considered
| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| Self-issued JWT via `NimbusJwtEncoder`/manual JWKS controller | Spring Authorization Server | A full Authorization Server is the "correct" production pattern but is a much larger surface (client registration, consent, grant types) than a single-frontend portfolio project needs — CLAUDE.md already ruled this out. |
| Nimbus JOSE+JWT (via Spring Security) | jjwt (`io.jsonwebtoken`) or Auth0 `java-jwt` | Both are mature and fine, but Nimbus is already a transitive dependency of `spring-boot-starter-oauth2-resource-server` — adding jjwt/java-jwt introduces a second JWT library with no functional gain and one more thing to keep in sync. |
| Flyway SQL migration + `pgcrypto` for admin seed | Java-based Flyway migration (`BaseJavaMigration`) calling Spring's `PasswordEncoder` | `pgcrypto`'s `crypt()`/`gen_salt('bf', N)` emits standard `$2a$` bcrypt hashes, directly verifiable by Spring's `BCryptPasswordEncoder.matches()` — no extra Java migration class needed. A Java migration is more idiomatic if the team wants migrations to be Spring-bean-aware in general, but for a single seed row, plain SQL + `pgcrypto` + Flyway placeholders is simpler and keeps all other migrations pure SQL. |
| Gateway Server WebFlux (reactive) | Gateway Server MVC (new servlet-based variant, `spring-cloud-gateway-server-webmvc`) | CLAUDE.md explicitly calls for "reactive" gateway integrating with Spring Security — stick with WebFlux. Gateway MVC exists (renamed from `spring-cloud-gateway-server-mvc`) and pairs naturally with virtual threads, but switching would be a stack change outside this phase's locked decisions. |

**Installation (backend/pom.xml parent + module poms — illustrative, not exhaustive):**
```xml
<!-- backend/pom.xml -->
<parent>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-parent</artifactId>
  <version>3.5.16</version>
</parent>
<packaging>pom</packaging>
<modules>
  <module>common</module>
  <module>auth-service</module>
  <module>gateway</module>
</modules>
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.springframework.cloud</groupId>
      <artifactId>spring-cloud-dependencies</artifactId>
      <version>2025.0.3</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

**Version verification:** Confirmed via `search.maven.org` and official spring.io release-notes blog posts this session (see Sources). `flyway-core`/`flyway-database-postgresql` exact patch not pinned — run `mvn -pl auth-service dependency:tree | grep flyway` after scaffolding to record the resolved version, since it flows from the Boot 3.5.16 BOM rather than being hand-pinned.

## Package Legitimacy Audit

> This phase's ecosystem is **Maven/Java**, which `gsd-tools package-legitimacy check` does not support (npm/PyPI/crates only — confirmed this session via a direct tool invocation that errored with `Usage: ... --ecosystem <npm|pypi|crates>`). Verification below was done manually against Maven Central / official project sources instead. Maven Central's `groupId` namespace requires domain-ownership verification (e.g. only Broadcom/VMware can publish under `org.springframework.*`), which structurally rules out the npm-style "slopsquat a similarly-named unscoped package" attack vector for the `org.springframework.*` / `org.flywaydb` / `org.springdoc` / `org.testcontainers` groups used here.

| Package | Registry | Age / Ownership | Source Repo | Verdict | Disposition |
|---------|----------|------|-------------|---------|-------------|
| `org.springframework.boot:*` | Maven Central | Official Spring/Broadcom, 10+ yrs | github.com/spring-projects/spring-boot | OK | Approved |
| `org.springframework.cloud:spring-cloud-starter-gateway-server-webflux` | Maven Central | Official Spring Cloud, renamed 2025.0 (was `spring-cloud-starter-gateway`) | github.com/spring-cloud/spring-cloud-gateway | OK | Approved — use new artifact name |
| `org.flywaydb:flyway-core` / `flyway-database-postgresql` | Maven Central | Official Flyway (Redgate), 15+ yrs | github.com/flyway/flyway | OK | Approved (both required, see Standard Stack) |
| `org.springdoc:springdoc-openapi-starter-webmvc-ui` | Maven Central | Official springdoc project, 5+ yrs, de facto standard for Boot 3.x OpenAPI | github.com/springdoc/springdoc-openapi | OK | Approved |
| `org.testcontainers:*` | Maven Central | Official Testcontainers (now AtomicJar/Docker-owned), 8+ yrs | github.com/testcontainers/testcontainers-java | OK | Approved — see Pitfall on 1.x→2.x major version jump vs. CLAUDE.md's `~1.21.x` pin |
| `com.nimbusds:nimbus-jose-jwt` | Maven Central | Transitive via `spring-security-oauth2-jose`, not a direct dependency | github.com/connect2id/nimbus-jose-jwt | OK | Not added directly — comes via the resource-server starter |

**Packages removed due to [SLOP] verdict:** none
**Packages flagged as suspicious [SUS]:** none

*All packages in this table are official, long-established, domain-verified Maven Central groups — no `[ASSUMED]` package-name risk in this phase's dependency set.*

## Architecture Patterns

### System Architecture Diagram

```
Browser / curl / Swagger UI
        |
        v
  [ gateway :8080 ]  (Spring Cloud Gateway, WebFlux/reactive)
   - static route table (application.yml)
   - ReactiveJwtDecoder validates signature + exp + iss via JWKS
   - rejects malformed/expired/unsigned tokens BEFORE routing
   - does NOT check roles (D-14)
        |
        | routes /api/auth/**            routes /api/** (future services)
        v
  [ auth-service :8081 ]  (Spring MVC/servlet)
   - POST /api/auth/signup, /api/auth/login
   - POST /api/auth/refresh   (rotates refresh token)
   - GET  /.well-known/jwks.json   <-- gateway + future services fetch this at startup, cached
   - @PreAuthorize on role-protected endpoints (independently re-validates JWT + role)
        |
        v
  [ PostgreSQL ]  users, refresh_tokens tables (Flyway-managed)

  [ Redis ]  present in compose, healthy, unused by app code in Phase 1 (future phases)
  [ Kafka, KRaft mode ]  present in compose, healthy, unused by app code in Phase 1 (future phases)
```
A reader can trace the primary "buyer signs up, logs in, hits a protected endpoint" flow left to right: browser -> gateway (coarse validation) -> auth-service (fine-grained RBAC + business logic) -> Postgres.

### Recommended Project Structure
```
ticketrush/                          # git repo root (not itself a Maven project)
├── backend/
│   ├── pom.xml                      # parent aggregator, packaging=pom, extends spring-boot-starter-parent
│   ├── common/
│   │   ├── pom.xml                  # parent = ../pom.xml
│   │   └── src/main/java/.../common/
│   │       ├── dto/                 # plain DTOs only — no @ControllerAdvice here (see Pitfalls)
│   │       └── exception/
│   ├── auth-service/
│   │   ├── pom.xml
│   │   └── src/main/
│   │       ├── java/.../auth/
│   │       │   ├── AuthServiceApplication.java
│   │       │   ├── config/          # SecurityConfig, JwtConfig (keypair load, encoder/decoder beans), OpenApiConfig
│   │       │   ├── controller/      # AuthController, JwksController
│   │       │   ├── domain/          # User, RefreshToken entities
│   │       │   ├── repository/
│   │       │   └── service/         # AuthService, TokenService, RefreshTokenService
│   │       └── resources/
│   │           ├── application.yml
│   │           └── db/migration/    # V1__create_users_table.sql, V2__create_refresh_tokens_table.sql, V3__seed_admin_user.sql
│   └── gateway/
│       ├── pom.xml
│       └── src/main/
│           ├── java/.../gateway/
│           │   ├── GatewayApplication.java
│           │   └── config/          # SecurityWebFilterChain, route config (or application.yml routes)
│           └── resources/application.yml
├── frontend/                        # empty placeholder (see D-06 discretion note below)
├── compose.yaml
├── LICENSE                          # MIT, per D-03
└── .planning/                       # already exists
```

### Pattern 1: Self-issued RS256 JWT without Spring Authorization Server
**What:** `auth-service` generates (or loads) an RSA keypair, exposes a `JWKSource`/`JWKSet` bean that a controller serves at `/.well-known/jwks.json`, and uses `NimbusJwtEncoder` to sign access tokens directly — no external Authorization Server involved.
**When to use:** Exactly this project's shape — one service is both the credential-checker and the token-issuer, and it's also its own resource server for role-protected admin endpoints (if any) plus the JWKS publisher for every other service.
**Example:**
```java
// Source: pattern synthesized from Baeldung "JWS + JWK in a Spring Security OAuth2 Application"
// and Spring Security reference docs on NimbusJwtEncoder/NimbusJwtDecoder
@Configuration
public class JwtConfig {

    @Bean
    public RSAKey rsaKey() throws NoSuchAlgorithmException {
        KeyPairGenerator gen = KeyPairGenerator.getInstance("RSA");
        gen.initialize(2048); // 2048-bit minimum for RS256 [ASSUMED: standard JOSE guidance, not re-verified this session]
        KeyPair pair = gen.generateKeyPair();
        return new RSAKey.Builder((RSAPublicKey) pair.getPublic())
                .privateKey((RSAPrivateKey) pair.getPrivate())
                .keyID(UUID.randomUUID().toString())
                .build();
    }

    @Bean
    public JWKSource<SecurityContext> jwkSource(RSAKey rsaKey) {
        JWKSet jwkSet = new JWKSet(rsaKey);
        return (selector, ctx) -> selector.select(jwkSet);
    }

    @Bean
    public JwtEncoder jwtEncoder(JWKSource<SecurityContext> jwkSource) {
        return new NimbusJwtEncoder(jwkSource);
    }

    @Bean
    public JwtDecoder jwtDecoder(RSAKey rsaKey) throws JOSEException {
        return NimbusJwtDecoder.withPublicKey(rsaKey.toRSAPublicKey()).build();
    }
}
```
> For a real deployment, generate the keypair once and load it from a mounted secret/file rather than regenerating on every restart (regenerating invalidates every outstanding token and JWKS `kid` on each deploy) — acceptable for local dev in Phase 1, but flag if this pattern carries into a persistent environment.

### Pattern 2: Gateway-side JWKS validation (downstream services never see the private key)
**What:** Gateway and every downstream service point a `ReactiveJwtDecoder`/`JwtDecoder` at `auth-service`'s JWKS endpoint (`spring.security.oauth2.resourceserver.jwt.jwk-set-uri`), never at a shared secret or the private key.
**When to use:** Every service in this project, always — this is the D-07 boundary made concrete.
**Example:**
```yaml
# Source: docs.spring.io OAuth2 Resource Server reference, cross-checked with
# Spring Security 6.x jwt.adoc (github.com/spring-projects/spring-security)
# gateway/src/main/resources/application.yml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          jwk-set-uri: http://auth-service:8081/.well-known/jwks.json
  cloud:
    gateway:
      routes:
        - id: auth-service
          uri: http://auth-service:8081
          predicates:
            - Path=/api/auth/**
```

### Pattern 3: Idempotent Flyway seed-admin migration with pgcrypto
**What:** A plain SQL Flyway migration that hashes an env-supplied admin password using Postgres's `pgcrypto` extension (`crypt()` + `gen_salt('bf', N)`), producing a standard `$2a$` bcrypt hash that Spring's `BCryptPasswordEncoder.matches()` verifies without any special-casing.
**When to use:** The D-11 seed-admin requirement — repeatable across environments, no manual DB surgery, no plaintext password ever stored, no Java-based migration class needed for this single row.
**Example:**
```sql
-- Source: pattern cross-checked against PostgreSQL pgcrypto docs (postgresql.org/docs/current/pgcrypto.html)
-- and Spring Boot Flyway placeholder docs (spring.io / docs.spring.io application-properties reference)
-- V3__seed_admin_user.sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;

INSERT INTO users (email, password_hash, role, created_at)
VALUES (
  '${adminEmail}',
  crypt('${adminPassword}', gen_salt('bf', 10)),
  'ADMIN',
  now()
)
ON CONFLICT (email) DO NOTHING;
```
```yaml
# application.yml — placeholder values come from env vars, never committed
spring:
  flyway:
    placeholders:
      adminEmail: ${ADMIN_SEED_EMAIL:admin@ticketrush.local}
      adminPassword: ${ADMIN_SEED_PASSWORD}
```
> `gen_salt('bf', 10)` matches Spring Security's `BCryptPasswordEncoder` default strength of 10 — bump both sides together if you raise the work factor (see Security Domain / Pitfalls on strength choice).

### Anti-Patterns to Avoid
- **Putting `@ControllerAdvice`/`@RestControllerAdvice` in `backend/common`:** `gateway` is WebFlux and `auth-service` is Spring MVC — a servlet-style `@RestControllerAdvice` silently does nothing in a WebFlux app (which needs `ErrorWebExceptionHandler` or `@ControllerAdvice` returning reactive types instead). Keep `common` to framework-agnostic DTOs and custom exception classes; write each service's exception-handling wiring locally.
- **Enabling `spring.threads.virtual.enabled=true` on `gateway`:** Gateway runs on Netty's reactive event loop, not a servlet thread-per-request model — the virtual-threads property has no effect there. It's meaningful for `auth-service` (Tomcat/servlet) and for Phase 3's booking service, not for this reactive gateway.
- **Exposing the Actuator `gateway` endpoint publicly:** `/actuator/gateway/**` on Spring Cloud Gateway exposes route configuration and can be used to trigger requests through defined routes — restrict `management.endpoints.web.exposure.include` and never expose it outside a trusted network, even in local dev habit-forming.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Password hashing | Custom salt+hash routine | `BCryptPasswordEncoder` (Spring Security default, D-10) | Well-known primitive, easy to get wrong (salt reuse, timing attacks) — no reason to hand-roll. |
| JWT signature verification / JWKS caching | Manual HTTP polling of a public-key endpoint + hand-parsed JWT | `NimbusJwtDecoder`/`ReactiveJwtDecoder` with `jwk-set-uri` | Handles `kid`-based key rotation lookup, caching, and rejects unsigned/`alg:none` tokens correctly — this is exactly the class of bug (accepting `alg: none`) that hand-rolled JWT libraries have historically shipped. |
| OpenAPI spec generation | Hand-written OpenAPI YAML kept in sync manually | `springdoc-openapi-starter-webmvc-ui` annotation scanning | Drift between hand-written docs and actual endpoints is the default failure mode of manual API docs. |
| Local multi-container startup scripting | Shell scripts starting Postgres/Redis/Kafka containers individually with manual port/env wiring | `spring-boot-docker-compose` + a single `compose.yaml` | Auto-detects containers by image name and wires `JdbcConnectionDetails`/Redis connection details — eliminates the class of bug where `application.yml` port numbers drift from the actual compose file. |

**Key insight:** Every "don't hand-roll" item above is specifically the kind of code that looks trivial to write correctly and is *not* — each has a well-known historical CVE class (JWT `alg:none`, weak salting, stale API docs, drifted local-env config) attached to the hand-rolled version.

## Common Pitfalls

### Pitfall 1: Flyway 10+ silently fails without `flyway-database-postgresql`
**What goes wrong:** App fails to start with `FlywayException: Unsupported Database: PostgreSQL <version>` even though `flyway-core` is on the classpath and the driver/URL are correct.
**Why it happens:** Flyway 10 extracted database-specific support out of `flyway-core` into per-database modules; Postgres is no longer bundled.
**How to avoid:** Add `org.flywaydb:flyway-database-postgresql` alongside `flyway-core` in `auth-service`'s POM from the start.
**Warning signs:** Startup exception naming "Unsupported Database" despite a correct JDBC URL.

### Pitfall 2: WebFlux (`gateway`) vs. Servlet (`auth-service`) mismatch in shared code
**What goes wrong:** Code in `backend/common` that assumes a servlet request context (e.g. `HttpServletRequest`, blocking exception handlers) compiles fine when referenced from `gateway` but never actually triggers, or triggers only under WebFlux's different exception-handling contract.
**Why it happens:** This project deliberately mixes a reactive gateway with servlet-based downstream services (a decision made in CONTEXT.md, not something to "fix") — shared code has to be written for the lowest common denominator.
**How to avoid:** Keep `common` limited to POJOs/DTOs/plain exception classes with no Spring MVC or WebFlux imports at all.
**Warning signs:** An `@ControllerAdvice` in `common` that "should" catch an exception thrown from the gateway but doesn't.

### Pitfall 3: Refresh tokens stored as plaintext instead of hashed
**What goes wrong:** The `refresh_tokens` table stores the raw token value; a database read (backup leak, SQL injection, insider access) directly yields usable session tokens for every user.
**Why it happens:** It's the "obvious" naive implementation — store what you issued.
**How to avoid:** Store a hash (e.g. SHA-256) of the refresh token value, the same way passwords are never stored raw. Compare the incoming token's hash on `/refresh`, never the raw value. [CITED: refresh-token-rotation pattern discussion, Mihai Andrei "Secure Refresh Token Rotation with Theft Detection"; Java Code Geeks "Managing JWT Refresh Tokens in Spring Security"]
**Warning signs:** A `refresh_tokens.token` column with no corresponding hash column, or a plan task that inserts the raw token string directly.

### Pitfall 4: JWT algorithm confusion (`alg: none` / HS256 substitution)
**What goes wrong:** A decoder that trusts the `alg` header from the token itself can be tricked into accepting an unsigned token (`alg: none`) or a token signed with a symmetric secret an attacker derived from a leaked public key.
**Why it happens:** Naive JWT verification code reads `alg` from the untrusted token instead of pinning the expected algorithm server-side.
**How to avoid:** `NimbusJwtDecoder` defaults to trusting/verifying RS256 only when built via `withPublicKey`/`withJwkSetUri` — do not override this to accept multiple algorithms unless there's a concrete reason. [CITED: WebSearch summary of Spring Security jwt.adoc, cross-checked across 6.2.1/6.3.0/6.3.1/6.4.2 doc versions]
**Warning signs:** Any code path that reads the JWT header to decide which key/algorithm to verify against, rather than the server dictating it.

### Pitfall 5: Regenerating the RSA keypair on every `auth-service` restart
**What goes wrong:** Every restart invalidates every previously issued token and JWKS `kid`, forcing all sessions to re-login — fine for a stateless first `docker compose up`, surprising the first time it happens mid-development-session.
**Why it happens:** The simplest `KeyPairGenerator.generateKeyPair()` call runs at bean-creation time on every boot with no persistence.
**How to avoid:** Acceptable default for Phase 1 local dev; note explicitly if any later phase needs session survival across gateway/auth-service restarts (load a persisted keypair from a mounted file/secret instead).
**Warning signs:** Swagger UI "Authorize" token from five minutes ago suddenly returns 401 after an unrelated `docker compose restart auth-service`.

### Pitfall 6: Login endpoint has no brute-force protection in Phase 1
**What goes wrong:** `/api/auth/login` accepts unlimited attempts — nothing in this phase's scope stops credential stuffing or password guessing.
**Why it happens:** Rate limiting is explicitly scoped to ADMN-01 in Phase 6 (Redis sliding-window/token-bucket), not Phase 1 — this is a deliberate, documented scope boundary, not an oversight.
**How to avoid:** Not a Phase 1 blocker. Return generic "invalid credentials" (not "user not found" vs "wrong password") to avoid user-enumeration in the meantime — this costs nothing and should be in Phase 1's scope even though rate limiting isn't.
**Warning signs:** N/A for Phase 1 — documented here so the gap isn't mistaken for an oversight during code review.

## Code Examples

### Bean Validation on signup DTO
```java
// Source: standard Jakarta Bean Validation pattern, spring-boot-starter-validation
public record SignupRequest(
    @NotBlank @Email String email,
    @NotBlank @Size(min = 8, max = 100) String password,
    @NotNull Role role // BUYER or ORGANIZER only — ADMIN never accepted from this endpoint (D-11)
) {}
```

### Role-protected endpoint (defense-in-depth, D-13/D-14)
```java
// Source: standard Spring Security 6 method-security pattern
@RestController
@RequestMapping("/api/organizer")
public class OrganizerController {

    @PreAuthorize("hasRole('ORGANIZER')")
    @GetMapping("/ping")
    public ResponseEntity<String> ping() {
        // Reached this line only if the gateway already validated the JWT signature
        // AND this service independently re-validated the JWT AND the role claim.
        return ResponseEntity.ok("organizer-only");
    }
}
```
Enable method security once per service:
```java
@Configuration
@EnableMethodSecurity // required for @PreAuthorize to be evaluated at all
public class MethodSecurityConfig {}
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|---------------|--------|
| `spring-cloud-starter-gateway` | `spring-cloud-starter-gateway-server-webflux` | Spring Cloud 2025.0 (2025-05) | Old artifact still resolves but logs a deprecation warning; new projects should use the new name directly. |
| Testcontainers `1.21.x` line | Testcontainers `2.0.x` line (current major) | 2.0.0 GA (search-confirmed this session, exact date not pinned) | CLAUDE.md pins `~1.21.x` — this is now a minor version behind the current major. Both work; 2.0.x is the actively developed line. Flagged in Open Questions. |
| Flyway `flyway-core` alone handled Postgres | `flyway-core` + `flyway-database-postgresql` required separately | Flyway 10.0.0 (bundled starting Spring Boot 3.3+) | Silent startup failure if missed — see Pitfall 1. |

**Deprecated/outdated:**
- Spring Boot 3.5.x OSS support: ended 2026-06-30 (see Open Questions — informational, not a Phase 1 blocker).

## Assumptions Log

| # | Claim | Section | Risk if Wrong |
|---|-------|---------|---------------|
| A1 | 2048-bit RSA key size is sufficient for RS256 signing | Architecture Patterns / Pattern 1 | Low — 2048-bit is the long-standing JOSE/RFC 7518 floor; if the planner wants 4096-bit for a stronger portfolio talking point, that's a one-line change (`gen.initialize(4096)`), not a design change. |
| A2 | `frontend/` should be created as an empty placeholder now rather than deferred to Phase 7 | Recommended Project Structure | None — explicitly marked "Claude's Discretion, low-stakes" in CONTEXT.md; either choice is fine, this research picks "placeholder now" for monorepo-layout consistency from commit 1. |
| A3 | Testcontainers `2.0.x` is safe to use instead of CLAUDE.md's pinned `~1.21.x` | State of the Art | Medium — if the planner instead pins `1.21.x` for closer alignment with existing tutorials/StackOverflow content (CLAUDE.md's stated rationale for version choices generally), that's a valid, defensible alternative; flagged as an open question rather than decided unilaterally. |

## Open Questions

1. **Spring Boot 3.5.x reached OSS end-of-life on 2026-06-30 — three weeks before this research session.**
   - What we know: `3.5.16` (2026-06-25) is the final community patch; CLAUDE.md deliberately chose 3.5.x over 4.0/4.1 for deeper tutorial/interview-question coverage, explicitly flagging a future 4.x migration as a "stretch-goal exercise." That tradeoff analysis predates the EOL date.
   - What's unclear: Whether the project owner still wants to start on a now-fully-EOL'd line (accepting zero future OSS patches, ever) versus starting directly on 4.1.x now — before any code exists, which is the cheapest possible moment to make that switch.
   - Recommendation: Not a Phase 1 blocker either way (portfolio/local-dev project, not a system taking live traffic) — but this is a decision worth a deliberate one-line confirmation from the user before the planner locks in `3.5.16`, since CLAUDE.md's own stated reasoning ("final, most mature 3.x release") was written assuming ongoing support, not post-EOL.

2. **Exact `flyway-core`/`flyway-database-postgresql` patch version.**
   - What we know: Managed transitively by the Boot 3.5.16 BOM; Maven Central shows an 11.x line as current as of this session (last individually observed release: `11.8.2`).
   - What's unclear: The precise patch the Boot 3.5.16 BOM resolves to.
   - Recommendation: Non-blocking — resolve automatically via the parent BOM; record the resolved version with `mvn dependency:tree` once `backend/pom.xml` exists, don't hand-pin.

## Environment Availability

| Dependency | Required By | Available | Version | Fallback |
|------------|------------|-----------|---------|----------|
| Java (JDK) | All backend modules | ✓ | Temurin 21.0.11 (LTS) | — |
| Docker | PLAT-05, `spring-boot-docker-compose` | ✓ | 29.6.1 | — |
| Docker Compose | PLAT-05 | ✓ | v5.2.0 | — |
| Maven CLI (`mvn`) | Building the multi-module backend | ✗ (not on PATH) | — | Use the Maven Wrapper (`mvnw`/`mvnw.cmd`) that Spring Initializr generates by default — no system Maven install required for build/test. |
| GitHub CLI (`gh`) | D-01 (create public `ticketrush` repo, push existing history) | ✗ (not on PATH) | — | Create the repo via the GitHub web UI and `git remote add origin` + `git push`, or install `gh` (`winget install GitHub.cli`) before Phase 1 execution if CLI-driven repo creation is preferred. |
| Node.js / npm | `frontend/` placeholder scaffold (D-06, low-stakes) | ✓ | Node 24.18.0 / npm 11.16.0 | — |
| git | D-02 (preserve existing 5-commit local history) | ✓ | 2.55.0 | — |

**Missing dependencies with no fallback:** none.
**Missing dependencies with fallback:** Maven CLI (use wrapper), GitHub CLI (use web UI or install before repo-creation step).

## Validation Architecture

### Test Framework
| Property | Value |
|----------|-------|
| Framework | JUnit 5 (bundled via `spring-boot-starter-test`, version managed by Boot 3.5.16 BOM) + Mockito 5.x + AssertJ + Testcontainers (Postgres) |
| Config file | none yet — Wave 0 gap (greenfield phase) |
| Quick run command | `./mvnw -pl backend/auth-service test` (module-scoped, fast unit tests) |
| Full suite command | `./mvnw -f backend/pom.xml test` (all modules, including Testcontainers-backed integration tests) |

### Phase Requirements → Test Map
| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|--------|----------|-----------|-------------------|-------------|
| AUTH-01 | Buyer signup + login returns 200 + valid JWT | integration (Testcontainers Postgres) | `./mvnw -pl backend/auth-service -Dtest=AuthControllerIT test` | ❌ Wave 0 |
| AUTH-02 | Organizer signup with `role=ORGANIZER` persists correctly | integration | `./mvnw -pl backend/auth-service -Dtest=AuthControllerIT test` | ❌ Wave 0 |
| AUTH-03 | Issued JWT carries `role` claim; both gateway and a downstream service accept it | integration (multi-module, real HTTP through gateway route) | `./mvnw -f backend/pom.xml verify` (failsafe IT hitting gateway on a random port) | ❌ Wave 0 |
| AUTH-04 | Buyer denied / organizer allowed on a role-protected endpoint | unit + integration (`@PreAuthorize`) | `./mvnw -pl backend/auth-service -Dtest=OrganizerControllerSecurityIT test` | ❌ Wave 0 |
| AUTH-05 | Refresh flow issues a new token and invalidates the old one; reuse of the old token is rejected | integration (Testcontainers Postgres) | `./mvnw -pl backend/auth-service -Dtest=RefreshTokenIT test` | ❌ Wave 0 |
| PLAT-01 | Gateway routes `/api/auth/**` to `auth-service` and rejects an invalid JWT before routing | integration | `./mvnw -pl backend/gateway -Dtest=GatewayRoutingIT test` | ❌ Wave 0 |
| PLAT-02 | Swagger UI reachable at `/swagger-ui/index.html` for `auth-service` | smoke | `curl -f http://localhost:8081/swagger-ui/index.html` | ❌ Wave 0 |
| PLAT-03 | `/actuator/health` returns `UP` for both services | smoke | `curl -f http://localhost:8081/actuator/health && curl -f http://localhost:8080/actuator/health` | ❌ Wave 0 |
| PLAT-05 | `docker compose up` starts Postgres, Redis, Kafka, auth-service, gateway all healthy | manual/scripted smoke | `docker compose up -d && docker compose ps` (all `healthy`/`running`) | ❌ Wave 0 |

### Sampling Rate
- **Per task commit:** `./mvnw -pl <module> test` (quick, module-scoped)
- **Per wave merge:** `./mvnw -f backend/pom.xml verify` (full suite, includes Testcontainers integration tests)
- **Phase gate:** Full suite green before `/gsd-verify-work`

### Wave 0 Gaps
- [ ] `backend/pom.xml` — parent aggregator POM with Spring Boot + Spring Cloud BOM management
- [ ] `backend/auth-service/src/test/java/.../AuthControllerIT.java` — covers AUTH-01, AUTH-02
- [ ] `backend/auth-service/src/test/java/.../RefreshTokenIT.java` — covers AUTH-05
- [ ] `backend/auth-service/src/test/java/.../OrganizerControllerSecurityIT.java` — covers AUTH-04
- [ ] `backend/gateway/src/test/java/.../GatewayRoutingIT.java` — covers AUTH-03, PLAT-01
- [ ] Shared Testcontainers Postgres base class/`@DynamicPropertySource` wiring (single `@Container` instance reused across `auth-service`'s IT classes)
- [ ] Framework install: none beyond `spring-boot-starter-test` + `org.testcontainers:postgresql` + `org.testcontainers:junit-jupiter` added to `auth-service`'s POM

## Security Domain

### Applicable ASVS Categories

| ASVS Category | Applies | Standard Control |
|---------------|---------|-------------------|
| V2 Authentication | yes | Spring Security form/credential check + `BCryptPasswordEncoder` (D-10); no custom auth logic |
| V3 Session Management | yes | RS256 JWT access tokens (short-lived) + rotated, hashed, reuse-detected refresh tokens (D-08) |
| V4 Access Control | yes | `@PreAuthorize` method-level RBAC per service (D-13), gateway coarse-check + downstream fine-check (D-14) |
| V5 Input Validation | yes | Jakarta Bean Validation (`spring-boot-starter-validation`) on all signup/login DTOs |
| V6 Cryptography | yes | RS256 (2048-bit RSA) for JWT signing via `NimbusJwtEncoder`; `BCryptPasswordEncoder` for password hashing — never hand-rolled crypto |

### Known Threat Patterns for this stack

| Pattern | STRIDE | Standard Mitigation |
|---------|--------|----------------------|
| JWT `alg:none` / algorithm confusion | Tampering | `NimbusJwtDecoder` pinned to RS256 verification only (Pitfall 4) |
| Refresh token theft/replay | Spoofing / Tampering | Rotation-with-reuse-detection (D-08): reusing an already-rotated refresh token invalidates all sessions for that user; store token hash, not raw value (Pitfall 3) |
| Gateway treated as sole trust boundary | Elevation of Privilege | Defense-in-depth per D-14 — every downstream service independently re-validates the JWT and re-checks the role, never trusts an upstream "already authorized" assumption |
| User-enumeration via differing login error messages | Information Disclosure | Generic "invalid credentials" response for both "no such user" and "wrong password" cases (Pitfall 6) |
| Admin seed credential leakage | Information Disclosure | Password supplied via env var at deploy time, never committed; hashed at insert time via `pgcrypto`, never stored/logged in plaintext (Pattern 3) |
| SQL injection in auth queries | Tampering | Spring Data JPA parameterized queries throughout; the one raw-SQL surface (Flyway seed migration) uses Flyway placeholders substituted server-side, not string-concatenated user input |
| Brute-force / credential stuffing on login | Denial of Service / Spoofing | **Explicitly out of scope for Phase 1** (deferred to ADMN-01, Phase 6) — documented gap, not a Phase 1 blocker (Pitfall 6) |

## Sources

### Primary (HIGH confidence)
- docs.spring.io — OAuth2 Resource Server reference (JWKS/`jwk-set-uri` configuration, `ReactiveJwtDecoder`)
- docs.spring.io — Spring Cloud Gateway "How to Include Spring Cloud Gateway" (artifact rename to `-server-webflux`)
- docs.spring.io — Docker Compose support reference (`spring-boot-docker-compose`, `developmentOnly` scope)
- github.com/spring-projects/spring-security — `jwt.adoc` across 6.2.1/6.3.0/6.3.1/6.4.2 tags (RS256-only default trust)
- postgresql.org — `pgcrypto` documentation (`crypt()`, `gen_salt('bf', N)`)
- github.com/spring-projects/spring-boot — issue #44525 ("Spring boot 3.4.3 breaks flyway with Postgres")

### Secondary (MEDIUM confidence — WebSearch cross-checked against multiple sources)
- spring.io blog — "Spring Boot 3.5.15/3.5.16 available now"; "Spring Cloud 2025.0.3 (aka Northfields) Has Been Released"; "Spring for Apache Kafka 4.0.0-M1, 3.3.4, and 3.2.8 are Available Now"
- HeroDevs — "Spring Boot Versions, EOL Dates, and Latest Releases" (July 2026) — cross-checked against spring.io's own patch-release blog cadence
- Baeldung — "JWS + JWK in a Spring Security OAuth2 Application"; "Set JWT with Spring Boot and Swagger UI"
- OWASP Cheat Sheet Series — OAuth2 Cheat Sheet (access/refresh token expiry guidance)
- OWASP Password Storage Cheat Sheet references (via search summary) — bcrypt work-factor floor of 10
- search.maven.org / mvnrepository.com — version/artifact confirmation for `spring-boot-starter-parent`, `springdoc-openapi-starter-webmvc-ui`, `flyway-core`, `redisson-spring-boot-starter`, Testcontainers

### Tertiary (LOW confidence — single-source blog, directionally consistent with secondary sources)
- Mihai Andrei — "Secure Refresh Token Rotation with Theft Detection" (refresh-token hashing/reuse-detection pattern)
- Java Code Geeks — "Managing JWT Refresh Tokens in Spring Security: A Complete Guide"
- dev-solve.com — "Flyway PostgreSQL Support in Spring Boot 3.3.0" (cross-checked against the official GitHub issue, promoted in confidence for that specific claim)

## Metadata

**Confidence breakdown:**
- Standard stack: MEDIUM-HIGH — core libraries and patterns are HIGH confidence (official docs); exact transitive patch versions (Flyway, Testcontainers) are MEDIUM, explicitly flagged for verification at scaffold time.
- Architecture: HIGH — the WebFlux/servlet split, JWKS pattern, and defense-in-depth boundary all trace directly to CONTEXT.md decisions plus official Spring documentation.
- Pitfalls: HIGH — Flyway/Postgres module split and JWT algorithm-confusion pitfalls are backed by an official GitHub issue and Spring Security's own doc history, respectively; refresh-token-hashing pitfall is MEDIUM (blog-sourced but directionally consistent across three independent sources).
- Lifecycle finding (Spring Boot 3.5 EOL): MEDIUM-HIGH — cross-checked across spring.io's own release-cadence blog posts and an independent EOL-tracking source (HeroDevs), consistent with the current date (2026-07-21) being past the stated 2026-06-30 EOL.

**Research date:** 2026-07-21
**Valid until:** 2026-08-20 (30 days — Spring ecosystem patch cadence is roughly monthly; re-verify exact dependency versions if planning is delayed past this window)
