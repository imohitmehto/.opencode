# Checklist: Pull Request

Complete before requesting review from `code-reviewer`.

## Correctness

- [ ] Implementation matches the task's stated requirements/acceptance criteria
- [ ] Edge cases relevant to the change have been considered
- [ ] Errors are handled explicitly; nothing is silently swallowed

## Standards

- [ ] Adheres to `.opencode/standards/coding-standards.md`
- [ ] Money/currency fields use appropriate precision type (if applicable)
- [ ] No loose/any types without explicit justification (if applicable)
- [ ] Server/client rendering boundaries are minimal (if applicable)

## Security (self-check before formal review)

- [ ] No secrets hardcoded or logged
- [ ] Server-side validation exists for all new input
- [ ] Server-side authorization check exists for any protected operation
- [ ] No sensitive data stored or logged unnecessarily

## Testing

- [ ] New business logic has unit test coverage
- [ ] New API endpoints have integration test coverage for success and failure paths
- [ ] Tests pass locally

## Database (if applicable)

- [ ] Migration reviewed in generated SQL form
- [ ] No N+1 query patterns introduced
- [ ] Indexes exist for new frequent query patterns

## Cleanliness

- [ ] No commented-out dead code
- [ ] No debug output left in committed code
- [ ] No unrelated changes bundled into this PR

## Routing Flags (for reviewer awareness)

- [ ] This change touches sensitive data/auth → flag for mandatory `security-engineer` review
- [ ] This change touches a public-facing or high-traffic path → flag for `performance-engineer` review
- [ ] This change introduces or modifies a UI pattern → flag for `accessibility-engineer` review

## Documentation

- [ ] Architecturally significant decisions are documented (if applicable)
- [ ] Any new operational procedure has a runbook entry (if applicable)
