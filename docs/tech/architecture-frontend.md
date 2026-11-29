# Frontend Architecture Rules

Stack: Angular 18+ (standalone components, Signals, new control flow `@if/@for`), Angular Material, TypeScript strict,
Jest (or Karma/Jasmine) for unit tests, Playwright for e2e. Inspired by the official Angular Style Guide.

## Structure
The front-end is a single Angular application in `frontend/` (no api/impl split). It has **no access to `commons`**:
front models are TypeScript interfaces mirroring the back-end DTOs field by field (same names, same JSON shape),
so they are linked through JSON serialization.

```
frontend/src/
├── app/
│   ├── core/            # singletons: http interceptors, i18n service, config service, error handling
│   ├── shared/          # reusable dumb components, pipes (translate), directives
│   ├── features/
│   │   └── <feature>/   # one folder per domain (same names as back-end domains)
│   │       ├── models/      # <entity>.model.ts – mirrors back-end DTOs
│   │       ├── services/    # <feature>.service.ts – API calls
│   │       ├── components/  # presentational components
│   │       ├── pages/       # routed container components
│   │       └── <feature>.routes.ts  # lazy-loaded routes
│   ├── app.config.ts
│   └── app.routes.ts
└── assets/i18n/
    ├── en.po
    └── fr.po
```

## Naming
- Angular Style Guide file naming: kebab-case with type suffix: `loan-simulator.component.ts`, `loan.service.ts`,
  `loan.model.ts`, `amount.pipe.ts`. Classes in PascalCase (`LoanService`), variables/functions in camelCase.
- Code fully in English.

## Models (DTO mirroring)
- Every back-end DTO consumed by the front has a TypeScript `interface` with identical property names and types
  (`BigDecimal` → `number`, `LocalDate` → ISO `string`, `UUID` → `string`, enums → string union types).
- When a back-end DTO changes, the matching front model MUST be changed in the same taskfile.

## Service layer
- All API calls live in services (`providedIn: 'root'`), never in components.
- Use `HttpClient` with typed responses; base URL `/api/v1` from environment config.
- Handle loading and error states consistently (Signals `loading`, `error`) ; errors are handled centrally by an
  HTTP interceptor that displays the translated message key from the back-end `ProblemDetail` (Material snackbar).

## Components
- Standalone components, `ChangeDetectionStrategy.OnPush`, `inject()` for DI.
- Small, single-responsibility components; container (page) vs presentational components.
- Inputs/outputs via `input()` / `output()`; state via Signals; RxJS only for async streams.
- Component-specific styles in the same folder as the component (SCSS).
- UI built with Angular Material components only; theme defined once in `styles.scss`.
- Reactive (typed) forms for any form.
- Every implemented spec rule carries a `// SPEC: RG-<FUNCTION>-NNN` comment.

## Internationalisation (i18n)
- **No hard-coded user-facing text** in templates or TypeScript: everything goes through translation keys.
- Dictionaries: `assets/i18n/en.po` and `assets/i18n/fr.po` (gettext format, `msgid` = key, `msgstr` = text):
  ```
  msgid "loan.simulator.title"
  msgstr "Loan simulator"
  ```
- Keys are dot-separated, lower-case: `<feature>.<component>.<label>`; error keys start with `error.`.
- At startup (`APP_INITIALIZER` / `provideAppInitializer`), the `ConfigService` calls `GET /api/v1/config`, reads
  `language` (`FRENCH` → `fr.po`, `ENGLISH` → `en.po`), and the `I18nService` loads and parses the dictionary.
- Translation in templates via the `translate` pipe: `{{ 'loan.simulator.title' | translate }}`.
- Every key MUST exist in both dictionaries; a unit test checks that both files have the same keys.
- A missing key displays the key itself and logs a warning.

## Testing
- Component tests focus on user interactions; use `data-testid` attributes for selectors.
- Test services only if they contain logic; use `HttpTestingController` for HTTP.
- e2e scenarios with Playwright cover the acceptance criteria of the requirements.
- Tests covering a spec rule carry the `// SPEC: RG-...` comment.

## Refactoring
- When refactoring, update the unit tests and add tests for new code.
- Never leave tests broken.
