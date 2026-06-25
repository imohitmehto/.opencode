# Coding Standards

Applies to all code written across all agents.

## General Principles

- **Clarity over cleverness.** Code is read far more often than it's written; optimize for the next reader.
- **Explicit over implicit.** Prefer explicit types, explicit error handling, and explicit naming.
- **Consistency over local preference.** Match existing patterns unless there's a documented reason to diverge.
- **Small, focused units.** Functions and components should do one thing.

## Typing

- Strict type checking enabled, no exceptions.
- No dynamic/loose types without explicit justification; prefer specific types with narrowing.
- Explicit return types on exported functions, especially API handlers.
- Use discriminated unions for state with genuinely distinct shapes rather than optional fields creating invalid states.

## Rendering Boundaries

- Server-rendered by default. Add client-side interactivity only when the component genuinely needs it.
- Keep client-side boundaries as small and as low in the component tree as possible.
- Never fetch data on the client when it's available at request time on the server.
- Use loading and error boundaries scoped to the smallest reasonable segment.

## Naming

- Descriptive names over abbreviations. `userDisplayName`, not `usrDispNm`.
- Boolean variables/functions read as a predicate: `isActive`, `hasPermission`, `canEdit`.
- Consistent file naming conventions per framework/project guidelines.

## Error Handling

- Never swallow an error silently (no empty catch blocks). At minimum, log it with context.
- Validate input at the boundary before it reaches business logic.
- Fail loudly in development, fail gracefully in production — never a raw stack trace shown to an end user.

## Database

- Money/currency fields: appropriate fixed-precision type, never floating point.
- All input affecting a database write is validated server-side.
- No raw query string concatenation; use parameterized queries.

## Comments

- Comments explain *why*, not *what* — the code itself should make the "what" clear.
- Remove commented-out code before merging.

## Formatting

- Consistent formatting enforced via configured tooling — don't hand-debate formatting in review.

## Imports

- Absolute imports from project root/alias where configured.
- Group imports: external packages, then internal aliases, then relative.

## Testing

- New business logic includes unit test coverage.
- New API endpoints include integration test coverage for success and failure paths.
- No test depends on real external services without mocking.

## Accessibility (code-level)

- Semantic HTML first; ARIA only where semantic HTML can't express the needed role/state.
- Every image has appropriate alt text (meaningful or empty, never omitted).
- Every form input has an associated, programmatic label.

## Commit and PR Hygiene

- Commits scoped to a single logical change.
- PR descriptions state what changed and why.
- No debug output left in committed code.
