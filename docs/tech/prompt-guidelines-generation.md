# Prompt — Generate project guidelines and architecture rules

Reusable summary of the conversation that produced the generic guidelines, the back/front architecture rules
and the templates. Launch it again (adapting the project values) to bootstrap a new project.

## 1. Request

Create the guidelines and the back-end / front-end architecture rules for the projects I want to implement,
using state-of-the-art practices (Hexagonal Architecture / Ports & Adapters, DDD, Clean Architecture,
Spring Boot reference guide, Angular Style Guide). Ask me the necessary questions before writing.

Everything (guidelines, architecture docs, specs, requirements, taskfiles, code) MUST be written in **English**.

## 2. Technical choices

| Topic | Decision |
|-------|----------|
| Back-end | Java 21, Spring Boot 3.x, Maven multi-module with a parent `pom.xml` |
| Back-end package split | By domain (DDD), not by layer |
| Front-end | Angular 18+, standalone components, Signals, Angular Material |
| Persistence | JSON files on disk, Jackson, one file per collection, atomic write (temp file + rename), per-collection read/write lock |
| JSON directory | Property `app.persistence.base-path`, filled in by the developer; the project folder is used if it exists, created otherwise |
| Back ↔ front | REST/JSON under `/api/v1/...`, generated OpenAPI contract (springdoc), errors as `ProblemDetail` with a message key |
| Security | None for now |
| Back-end tests | JUnit 5 (+ Mockito, AssertJ), minimum 80 % coverage (JaCoCo) |
| Front-end tests | Jest (or Karma/Jasmine) + Playwright e2e |
| i18n | Property `language` (`FRENCH` \| `ENGLISH`) in the back-end, exposed by `GET /api/v1/config`; the front loads `fr.po` or `en.po`. No hard-coded user-facing text |

## 3. Modules

```
commons/                     # Shared DTOs between back-end modules only (NOT used by the front)
backend-api/ backend-impl/
persistence-api/ persistence-impl/
communication-api/ communication-impl/
frontend/                    # Single Angular app, no api/impl split
```

- `*-api`: interfaces and methods exposed to other modules; `*-impl`: implementations.
- A module depends only on `*-api` modules of others (runtime wiring excepted in `communication-impl`).
- The front has no access to `commons`: TypeScript models mirror the back-end DTOs field by field and are linked
  through JSON serialization.

## 4. AI-assisted workflow (human validation mandatory after each step)

1. **Requirements** — HTML files in `openspec/requirements/` (template `docs/tech/templates/requirement-template.html`),
   IDs `REQ-<FEATURE>-NNN`, user stories, Given/When/Then acceptance criteria, open questions.
2. **Specs** — technical & functional HTML files in `openspec/specs/` (template `spec-template.html`), based on
   requirements and prompts. Each rule has a unique code `RG-<FUNCTION>-NNN`, referenced in code and tests by
   `// SPEC: RG-<FUNCTION>-NNN`. Specs evolve with the code and are updated **before** the code.
   Removed rules are marked `Deprecated`, never deleted nor renumbered.
3. **Taskfile** — `openspec/taskfile/<TRIGRAM>-<NNN>.md` following the **gemini-taskfile** norm
   (YAML block per task, DoR / tests / DoD, sizing XS→L, XL must be split, acyclic dependencies).
   Each project has its own unique trigram.
4. **Implementation** — execute the validated taskfile task by task, update statuses, run `mvn verify` and
   `npm test`; if a spec gap appears, stop and update the spec first.

## 5. Deliverables and file organisation

| File | Content |
|------|---------|
| `.junie/guidelines.md` | **Generic** guidelines (reusable across projects), placeholders `<project-name>`, `<project-trigram>`, `<project-package>` |
| `.junie/guidelines-project.md` | **Project-specific** values (name, trigram, root Java package) |
| `docs/tech/architecture-backend.md` | Generic back-end architecture rules |
| `docs/tech/architecture-frontend.md` | Generic front-end architecture rules |
| `docs/tech/templates/` | `requirement-template.html`, `spec-template.html`, `taskfile-template.md` |
| `.junie/AGENTS.md` | Not created yet (planned later) |

Notes:
- Hyphens are illegal in Java packages: they are removed from the root package.
- An existing `openspec/` folder is kept.

## 6. Values for this project (`.junie/guidelines-project.md`)

| Item | Value |
|------|-------|
| Project name | `real-estate-investment-tools` |
| Ticket trigram | `REI` |
| Root Java package | `com.juliandaga.perso.realestateinvestmenttools` |

## 7. Reuse for a new project

1. Copy `.junie/guidelines.md`, `docs/tech/architecture-*.md` and `docs/tech/templates/`.
2. Create `.junie/guidelines-project.md` with the new project name, trigram and root package.
3. Start with step 1 (requirements) of the workflow.
