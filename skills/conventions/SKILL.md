---
name: conventions
description: Hubble team Spring Boot conventions and mandatory rules. Auto-loads when working with Spring Boot, Java, or Gradle code in the Hubble project. The architecture is fixed (Spring Modulith modular monolith under com.hubble, layered inside each module), so it never asks for an architecture style. Enforces Gradle Kotlin DSL, Java 25, No-Lombok, constructor injection, QueryDSL (OpenFeign), Flyway, Problem Details errors, TDD, and human-only git commits.
---

<!-- Modified by Hubble team, 2026-12-16 (forked from piomin/claude-ai-spring-boot, Apache-2.0) -->

# Hubble Spring Boot Conventions

These conventions apply to ALL code generated or reviewed in the Hubble project. Follow them strictly.

## When to Use
- Generating or reviewing any Spring Boot, Java or Gradle code in the project (the rules below always apply)
- Adding a module, an entity, a repository, a query or an endpoint
- Not for how to implement a feature (`spring-boot`, `jpa-patterns`) or what to flag in a review (`code-quality`)

## Architecture (fixed, never ask)

Hubble is a **Spring Boot modular monolith built with Spring Modulith**. The architecture is already decided: do not run an architecture dialog, do not ask for a style, and do not generate hexagonal, CQRS or Event Sourcing packages unless the user explicitly asks to change the architecture.

The project's `CLAUDE.md` records it as:

    ## Architecture
    style: layered-crud
    structure: spring-modulith
    modules: common, messenger, issue, doc, booking
    transport: in-process

`style: layered-crud` means every other skill treats each module as layered CRUD.

**Modules.** Every direct sub-package of `com.hubble` is an application module:

| Module | Package | Role |
|--------|---------|------|
| common | `com.hubble.common` | shared kernel: configuration, errors, base types, `JPAQueryFactory` |
| messenger | `com.hubble.messenger` | business module |
| issue | `com.hubble.issue` | business module |
| doc | `com.hubble.doc` | business module |
| booking | `com.hubble.booking` | business module |

A new module is a new direct sub-package of `com.hubble`; add it to the `modules:` line in `CLAUDE.md`.

**Inside a module: layered.** Controller → Service → Repository. Types in the module's top-level package are its public API; everything in sub-packages (for example `com.hubble.issue.internal`) is internal to the module.

**Between modules:**
- Use only another module's public API (types in its top-level package), never its internal packages, entities or repositories
- Prefer events for cross-module side effects: publish with `ApplicationEventPublisher`, listen with `@ApplicationModuleListener`; events are Java records in the publishing module's top-level package
- No cyclic dependencies between modules
- Every module may depend on `common`; `common` depends on no business module
- No JPA relationships (`@ManyToOne`, `@OneToMany`, ...) across modules: reference another module's aggregate by its id only

**Modularity tests (mandatory):**
- `ModularityTests` in `com.hubble` runs `ApplicationModules.of(HubbleApplication.class).verify()`; it must stay green
- Module integration tests use `@ApplicationModuleTest`; event flows are tested with `Scenario`

Do not use Kafka or a separate event store. The `event-driven` skill applies only when the user asks for it.

## Mandatory Rules

- **Gradle Kotlin DSL** for the build: dependencies go in `backend/build.gradle.kts`; run builds from `backend/` with the wrapper (`./gradlew test`, `./gradlew build`); never Maven, `pom.xml` or `mvn`
- **Group ID**: `com.hubble`; **artifact / root project name**: `hubble`; **base package**: `com.hubble`
- **Java 25** toolchain; use modern Java (records, sealed types, pattern matching, `switch` expressions)
- **No Lombok** — write explicit constructors, getters, setters; use `LoggerFactory.getLogger()` for loggers
- **Constructor injection** — never `@Autowired`, not on fields, setters or in test classes; test classes take their beans as constructor parameters (JUnit 5 + Spring resolve them)
- **QueryDSL** from the OpenFeign fork only: `io.github.openfeign.querydsl:querydsl-jpa` and `querydsl-apt` (classifier `jakarta`), both at the version pinned in `build.gradle.kts`; never `com.querydsl`. One `JPAQueryFactory` bean lives in `common`. Use Spring Data derived queries for simple lookups and QueryDSL for dynamic or complex queries, in a `<Entity>RepositoryCustom` interface with a `<Entity>RepositoryCustomImpl` next to the repository. Generated Q-classes are build output; never commit or edit them
- **RestClient** over RestTemplate/WebClient for blocking HTTP calls
- **RestTestClient** with `@AutoConfigureRestTestClient` for integration tests
- **Testcontainers** with `@ServiceConnection` (not `@DynamicPropertySource`), using the same PostgreSQL image as `compose.yaml` (`postgres:18`)
- **Jakarta Persistence** (not `javax.persistence`)
- **Jackson 3** (`tools.jackson`): inject `JsonMapper`, not `ObjectMapper`; `@JacksonComponent` replaces `@JsonComponent`; only `com.fasterxml.jackson.annotation` keeps its old package
- **Boot 4 starters**: `spring-boot-starter-webmvc` (not `-web`), `spring-boot-starter-aspectj` (not `-aop`), test starters `spring-boot-starter-<technology>-test`
- **Java records** for DTOs: `<Resource>Response`, `<Resource>CreateRequest`, `<Resource>UpdateRequest`; controllers never expose entities
- **Docker Compose** for local dependencies (`backend/compose.yaml`)
- **TDD** — write a failing test first (red), then the least code that makes it pass (green), then refactor with the tests green; no production code without a test that needed it
- **Tests** — always write both positive and negative test cases
- **Git** — never run `git commit`, `git push`, `git merge` or `git rebase`; a human does that. When work is done, list the changed files and suggest a commit message instead
- Update `README.md` every sprint

## Code Quality Standards

- Use latest Spring Boot 4.x and Java 25
- `@Transactional(readOnly = true)` at service class level, `@Transactional` on mutating methods
- `@Valid @RequestBody` on all POST/PUT endpoints
- `@RestControllerAdvice` for global exception handling (in `common`)
- Return `ResponseEntity` with proper status codes (201 Created, 204 No Content)
- `@ConfigurationProperties` for type-safe config (no raw `@Value` for groups)
- `@HttpExchange` interfaces for declarative HTTP clients
- Virtual threads enabled by default (`spring.threads.virtual.enabled: true`)
- Problem Details enabled (`spring.mvc.problemdetails.enabled: true`); every error, including the catch-all 500, is RFC 9457 Problem Details, and the catch-all never returns the exception message
- List endpoints return `PagedModel`; never `Page`/`PageImpl`
- Optimistic locking with `@Version`; a lost update returns 409
- Graceful shutdown configured (`server.shutdown: graceful`)
- Actuator probes: permit `/actuator/health/**` (not only `/actuator/health`), so the `liveness`/`readiness` probes work behind security

## REST API Built for a UI (OpenAPI Contract)

Not applied in Hubble for now. The API contract with the React frontend is decided in a later step. Use a rule from the `spring-boot` skill, `references/ui-contract.md`, only when the user asks for it.

## Relational Database Schema (Flyway)

Hubble uses PostgreSQL with Flyway:

- Flyway owns the schema (`src/main/resources/db/migration`); Hibernate only validates it (`spring.jpa.hibernate.ddl-auto: validate`). Never use `update`/`create` outside tests
- Dependencies: `spring-boot-starter-flyway` plus `flyway-database-postgresql`
- `application.yaml`: `ddl-auto: validate`, `open-in-view: false`, and the database in the readiness probe (`management.endpoint.health.group.readiness.include: readinessState,db`). Flyway defaults need no `spring.flyway.*` keys
- IDs are standard identity columns mapped with `GenerationType.IDENTITY`: `GENERATED BY DEFAULT AS IDENTITY`; not `SERIAL`/`BIGSERIAL`
- Never edit an applied migration; every change is one new file `V<n>__<description>.sql`
- Every entity change ships with its migration in the same commit
- A new `NOT NULL` column gets a `DEFAULT` or a backfill, so existing rows keep working
- Name constraints and indexes explicitly (`pk_`, `uk_`, `ck_`, `fk_`, `ix_`); index every foreign key column; a unique constraint the API reports as a 409 conflict is referenced by name from the exception handler
- Column `DEFAULT`s match entity defaults; validation rules get a matching DB `CHECK`
- Tables are owned by one module; a module never reads or writes another module's tables directly
- Integration tests use Testcontainers with the production database and assert that all migrations were applied

Details and examples: `spring-boot` skill, `references/data.md` (Database Migrations).
