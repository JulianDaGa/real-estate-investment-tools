# Project Guidelines

All code, comments, documentation, specs, requirements and taskfiles MUST be written in **English**.
User-facing text is never hard-coded: it always comes from the `fr.po` / `en.po` dictionaries.

## 1. Project identity

| Item | Value |
|------|-------|
| Project name | <project-name> Get value from guidelines-project.md |
| Ticket trigram | <project-trigram> Get value from guidelines-project.md (each project has its own unique trigram; tickets are `XXX-001`, `XXX-002`, ...) |
| Root Java package | <project-package> Get value from guidelines-project.md (hyphens are illegal in Java package names, so they are removed)|
| Back-end | Java 21, Spring Boot 3.x, Maven multi-module |
| Front-end | Angular 18+ (standalone components, Signals), Angular Material |
| Persistence | JSON files on disk (Jackson) |

## 2. Repository layout

```
<project-name>/
├── pom.xml                      # Maven parent (packaging pom)
├── commons/                     # Shared DTOs between back-end modules (NOT used by the front)
├── backend-api/                 # Business service interfaces (domain ports)
├── backend-impl/                # Business service implementations (domain logic)
├── persistence-api/             # Repository interfaces for JSON persistence
├── persistence-impl/            # JSON file repositories (Jackson)
├── communication-api/           # REST contracts (controller interfaces, OpenAPI annotations)
├── communication-impl/          # REST controllers, Spring Boot application, configuration
├── frontend/                    # Angular application (single module, no api/impl split)
├── openspec/requirements/       # Step 1 – HTML requirement documents
├── openspec/specs/              # Step 2 – HTML technical & functional specifications
├── openspec/taskfile/           # Step 3 – Taskfiles (<TRIGRAM>-<NNN>.md)
└── docs/tech/                   # Architecture rules and templates
```

Detailed rules:
- Back-end: [`docs/tech/architecture-backend.md`](../docs/tech/architecture-backend.md)
- Front-end: [`docs/tech/architecture-frontend.md`](../docs/tech/architecture-frontend.md)
- Templates: [`docs/tech/templates/`](../docs/tech/templates)

## 3. AI-assisted development workflow (MANDATORY)

Every change follows the 4 steps below, in order. **A human validation is mandatory at the end of each step**
before the agent may start the next one. An agent never skips a step and never modifies code without an
up-to-date spec and a validated taskfile.

```
Need ──► 1. Requirements ──► 2. Specs ──► 3. Taskfile ──► 4. Implementation
              (HTML)          (HTML)        (.md)            (code + tests)
            human ✔         human ✔       human ✔           human ✔ (review)
```

### Step 1 — Requirements (`openspec/requirements/`)
- Goal: describe **what** the user needs, from a business point of view (no technical solution).
- Output: one HTML file per feature: `openspec/requirements/<feature-kebab-case>.html`, built from
  `docs/tech/templates/requirement-template.html`, plus an entry in `requirements/index.html`.
- Content: context, actors, user stories, acceptance criteria (Given/When/Then), out of scope, open questions.
- Each requirement has an ID `REQ-<FEATURE>-NNN`.
- The agent asks questions instead of guessing; open questions stay visible in the document.

### Step 2 — Technical & functional specifications (`openspec/specs/`)
- Goal: describe **how** each feature works, based on the requirements and on the prompts.
- Output: one HTML file per feature: `openspec/specs/<feature-kebab-case>.html`, built from
  `docs/tech/templates/spec-template.html`, plus an entry in `specs/index.html`.
- Every rule has a unique, never-reused code: **`RG-<FUNCTION>-NNN`** (e.g. `RG-LOAN-001`).
  `<FUNCTION>` is an upper-case short name of the feature; `NNN` is a 3-digit sequence.
- Each rule references the requirement(s) it satisfies (`REQ-...`).
- **Specs evolve with the code**: a new need first updates the spec, then the code. A rule that is removed
  is marked `Deprecated` (never deleted nor renumbered) and its code references are removed.
- Every rule is referenced in the code by a comment, in the Java and TypeScript files that implement it:
  ```java
  // SPEC: RG-LOAN-001
  ```
  Tests covering a rule carry the same comment.

### Step 3 — Taskfile (`openspec/taskfile/`)
- Goal: describe the code modifications to perform.
- Output: `taskfile/<TRIGRAM>-<NNN>.md` (e.g. `openspec/taskfile/XXX-001.md`), the name is the evolution ticket number.
- Format: **gemini-taskfile** norm (YAML block per task, DoR / tests / DoD, sizing XS→L, XL must be split,
  acyclic dependencies). Template: `docs/tech/templates/taskfile-template.md`.
- Each task lists the `RG-...` rules it implements and the files to create/modify.

### Step 4 — Implementation
- The agent executes the validated taskfile task by task, in dependency order.
- It updates task `status`, `completion`, `validated` flags in the taskfile as it progresses.
- It respects the architecture rules, adds `// SPEC: RG-...` comments, writes tests, and runs the build
  (`mvn verify` and `npm test` in `frontend/`) before declaring a task `done`.
- If the code reveals a gap in the spec, the agent stops, updates the spec (step 2) and asks for validation.

## 4. Cross-cutting rules

- English everywhere in the code (identifiers, comments, logs, commit messages, docs).
- i18n: the property `language` (`FRENCH` | `ENGLISH`) in the back-end configuration selects `fr.po` or `en.po`;
  the front-end reads it via `GET /api/v1/config` (see front-end architecture).
- JSON storage directory: property `app.persistence.base-path`, filled in by the developer.
- No secrets in the repository.
- Tests: JUnit 5 back-end, minimum **80 %** coverage (JaCoCo); front-end unit tests + Playwright e2e.
- Commits: Conventional Commits, referencing the ticket: `feat(XXX-001): add loan simulator`.
- Agents must not commit unless explicitly asked.

## 5. How to build and test

```bash
mvn clean verify                 # back-end build, tests, coverage check
cd frontend && npm ci && npm test   # front-end unit tests
cd frontend && npx playwright test  # front-end e2e tests
```
