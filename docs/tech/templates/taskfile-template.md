# {{TRIGRAM}}-{{NNN}} — {{TICKET_TITLE}}
Agentic implementation plan. Norm: gemini-taskfile.
> Requirement: `requirements/{{feature}}.html` · Spec: `specs/{{feature}}.html` · Rules: RG-{{FUNCTION}}-001, ...

---

## Quality contract / Definition of Done (NON-NEGOTIABLE)

```yaml
quality_contract:
  depth:         "MAX — a small sizing never allows shortcuts"
  spec_first:    "The spec is updated and validated before any code change"
  traceability:  "Every implemented rule has a // SPEC: RG-<FUNCTION>-NNN comment in code and tests"
  architecture:  "docs/tech/architecture-backend.md and architecture-frontend.md are respected"
  no_stub:       "No stub, no TODO on core logic"
  tests:         "mvn verify green (coverage >= 80%), frontend tests green"
  human_in_loop: "Human validation required before starting and after finishing the taskfile"
```

## Task sizing

```yaml
task_sizing:
  XS: "< 5min augmented  / < 30min human"
  S:  "< 10min augmented / < 1h human"
  M:  "< 20min augmented / < 2h human"
  L:  "< 30min augmented / < 4h human (maximum)"
  XL: "MUST be split before execution"
  split_triggers:
    - "More than 3 distinct deliverables"
    - "More than 5 success criteria"
    - "More than 3 modules touched"
```

## Project toolings

```yaml
toolings:
  stack:
    frontend: [Angular 18+, Angular Material, TypeScript]
    backend:  [Java 21, Spring Boot 3.x, Maven multi-module]
    database: [JSON files on disk (Jackson)]
  conventions:
    commit_format:  "Conventional Commits: feat({{TRIGRAM}}-{{NNN}}): ..."
    test_framework: "JUnit 5 / Mockito / AssertJ ; Jest + Playwright"
    coverage_min:   80
```

## Conventions

```yaml
priority_levels: [critical, high, medium, low]
naming_convention:
  phases:  "P{n}        ex: P0, P1"
  tasks:   "P{n}-{seq}  ex: P0-01"
  backlog: "BL-{seq}"
```

---

## Phase 0 - {{PHASE_NAME}}

### P0-01: {{TASK_TITLE}}
```yaml
id: P0-01
title: "{{TASK_TITLE}}"
phase: "Phase 0 - {{PHASE_NAME}}"
priority: critical
status: todo
completion: 0%
last_update: "{{YYYY-MM-DD}}"

spec_rules: [RG-{{FUNCTION}}-001]
modules: [backend-impl]

sizing:
  estimate: S
  human_effort: "~1h"
  augmented_effort: "~5min"

description: |
  [WHAT and WHY.]

dependencies: []

definition_of_ready:
  - "Spec rules listed above are validated"
  - "Dependencies are done"

success_criteria:
  - description: "[Measurable criterion]"
    validated: false

tests:
  - name: "[shouldDoSomething]"
    type: "unit"
    assertion: "[Objectively verifiable condition]"
    validated: false

definition_of_done:
  - "All success_criteria validated"
  - "All tests passed"
  - "// SPEC comments present"
  - "Quality contract respected; reviewed by the human pilot"

files:
  create: []
  modify: []
  reference: []
```

---

## Backlog

### BL-01: {{TITLE}}
```yaml
id: BL-01
title: "{{TITLE}}"
priority: low
status: todo
description: |
  [Deferred idea.]
```

## Status legend

| Status | Meaning |
|--------|---------|
| `todo` | Not started |
| `in_progress` | Being implemented |
| `blocked` | Waiting for input or dependency |
| `done` | Delivered and validated |
