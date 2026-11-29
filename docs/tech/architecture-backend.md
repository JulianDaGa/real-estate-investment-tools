# Backend Architecture Rules

Stack: Java 21, Spring Boot 3.x, Maven multi-module, Jackson, JUnit 5, Mockito, AssertJ, JaCoCo.
Inspired by Hexagonal Architecture (Ports & Adapters), DDD, Clean Architecture and the Spring Boot reference guide.

## Modules

| Module | Content | May depend on |
|--------|---------|---------------|
| `commons` | Shared DTOs (Java `record`s), shared enums, shared exceptions. No logic, no Spring. | nothing |
| `backend-api` | Business service interfaces (inbound ports) | `commons` |
| `backend-impl` | Business service implementations, domain model, business rules | `backend-api`, `persistence-api`, `commons` |
| `persistence-api` | Repository interfaces (outbound ports) | `commons` |
| `persistence-impl` | JSON file repositories (Jackson) | `persistence-api`, `commons` |
| `communication-api` | REST contract interfaces (paths, OpenAPI annotations), request/response DTOs if not in commons | `commons` |
| `communication-impl` | `@RestController`s, `@SpringBootApplication`, configuration, exception handlers | `communication-api`, `backend-api`, `commons` (+ `*-impl` at **runtime** scope only for wiring) |

- A module only depends on **`*-api`** modules of other packages, never on another `*-impl` (except runtime wiring in `communication-impl`).
- No dependency cycles. Dependency versions are managed in the parent `pom.xml` (`dependencyManagement`, Spring Boot BOM).
- Architecture rules are enforced by **ArchUnit** tests in `communication-impl` (module/layer dependencies, naming).

## Packages
- Root package: `<project-package>`.
- Sub-package per module then per domain (DDD, split by domain, not by layer), e.g.
  `...<project-package>.backend.api.loan`, `...backend.impl.loan`, `...persistence.impl.property`.
- Interfaces in `*-api` have no suffix (`LoanService`, `PropertyRepository`); implementations are suffixed
  `Impl` or by technology (`LoanServiceImpl`, `JsonPropertyRepository`).

## Coding practices
- Code fully in English. Follow Google Java Style (4-space indentation accepted), max 120 chars per line.
- Single responsibility per function and per class; split a function doing more than one thing.
- Methods for Repository/Service/Controller use the action words `find`, `save`, `delete` (not `create`, `remove`).
- Constructor injection only (no field `@Autowired`), dependencies are `private final`.
- Prefer immutability: DTOs are `record`s, no setters by default.
- Use `Optional` as return type for "may not exist" lookups, never return `null` collections.
- Use `BigDecimal` for money and rates, never `double`.
- No business logic in controllers or repositories: it lives in `backend-impl`.
- Every implemented spec rule carries a `// SPEC: RG-<FUNCTION>-NNN` comment on the method/block implementing it.
- Logging with SLF4J; never log personal or financial data in clear text.

## Persistence (JSON files)
- Base directory given by the property `app.persistence.base-path` (filled in by the developer, default `../database`).
  Effective directory: `<base-path>/<app.name>` with `app.name=<project-name>`.
- At startup the directory is used if it exists, otherwise it is created (`Files.createDirectories`).
- One file per collection (aggregate root): `<collection>.json` containing a JSON array.
- Writes are **atomic**: write to `<collection>.json.tmp` then `Files.move(..., ATOMIC_MOVE, REPLACE_EXISTING)`.
- Concurrent access is protected with a per-collection `ReentrantReadWriteLock`.
- Each entity has a technical id (`UUID`). A `schemaVersion` field allows future migrations.
- Jackson `ObjectMapper` is configured once (JavaTimeModule, ISO dates, pretty print, `FAIL_ON_UNKNOWN_PROPERTIES=false`).
- Persistence entities are internal to `persistence-impl`; they are mapped to/from `commons` DTOs.

## Communication (REST)
- URLs: `/api/v1/<entity>` (plural nouns, kebab-case), e.g. `/api/v1/properties`.
- JSON only; HTTP verbs used as per REST semantics (GET, POST, PUT, DELETE).
- Contract documented with springdoc-openapi (OpenAPI 3); the contract is the reference for front-end models.
- Avoid `ResponseEntity` unless status/headers must be customised.
- Errors returned as RFC 7807 `ProblemDetail` through a single `@RestControllerAdvice`, with a message key
  (e.g. `error.loan.invalid-rate`) that the front translates through the `.po` dictionaries.
- Input validation with Jakarta Bean Validation (`@Valid`).
- `GET /api/v1/config` exposes the `language` property (`FRENCH` | `ENGLISH`).
- No authentication for now.

## Configuration
- `application.yml` in `communication-impl`; properties bound with `@ConfigurationProperties` records:
  ```yaml
  app:
    name: <project-name>
    language: FRENCH          # FRENCH | ENGLISH
    persistence:
      base-path: ../database
  ```

## Refactoring
- When refactoring code, you **MUST** update the existing JUnit tests so that they pass and reflect the changes.
- If the refactoring introduces new behaviour, you **MUST** add tests and update the spec first.

## JUnit tests — what to test
- Minimum **80 %** line coverage, enforced by JaCoCo in `mvn verify`.
- Never implement a Service without a JUnit test.
- Complex business rules: pure unit tests with Mockito.
- Simple rules: integration tests with `@SpringBootTest` using a temporary directory (`@TempDir`) as JSON base path.
- JSON repositories are tested against a `@TempDir` (read/write, atomic write, directory creation).
- Controllers tested with `@WebMvcTest` only when there is something interesting (validation, error mapping).

## JUnit tests — implementation
- Naming: `<ClassName>Test.java` (unit), `<ClassName>IT.java` (integration).
- Method names use `should` / `shouldNot`, e.g. `shouldFindPropertyById`.
- Use `given / when / then` structure with a blank line between sections; assertions with AssertJ.
- Tests covering a spec rule carry the `// SPEC: RG-...` comment.
- Test data never depends on the developer's real database directory.
