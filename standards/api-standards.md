# API Standards

Applies to all API endpoints and server-side actions.

## When to Use What

- **Server-rendered data fetch:** read-only data needed for initial render, not user-mutated. No client round-trip needed.
- **Server action:** mutations triggered from within the app (form submissions, admin edits). Co-located with the calling component where reasonable.
- **Route handler:** endpoints that must be callable from outside the app — webhooks, partner/public API consumers, anything needing a stable external URL contract.

Don't default to route handlers for internal mutations just because it's a familiar pattern.

## Request Validation

- Every handler validates its input against a schema before any business logic runs.
- Validation errors return a clear, structured error response.

## Response Shape

- Route handlers return consistent JSON shapes: clear distinction between success payloads and error payloads.
- Server actions return typed results distinguishing success from validation/business-rule failure.

## Status Codes (Route Handlers)

- `200`/`201` for success.
- `400` for validation failure.
- `401` for missing/invalid authentication.
- `403` for authenticated but unauthorized.
- `404` for resource not found.
- `409` for conflict (e.g., duplicate submission).
- `429` for rate-limited requests.
- `500` reserved for genuine unexpected server errors.

## Authentication and Authorization

- Every protected handler checks the session and role server-side before processing.
- Public endpoints are explicitly and deliberately public.

## Idempotency

- Any endpoint that could reasonably be retried (especially webhooks) is idempotent.

## Versioning (Public/Partner API surfaces)

- Any API surface consumed by external partners is versioned explicitly.
- Breaking changes require a new version.

## Rate Limiting

- Public-facing endpoints vulnerable to abuse have rate limiting applied.

## Error Messages

- Error messages are informative enough to act on without leaking internal implementation detail.
- Validation error messages are field-specific where possible.

## Documentation

- Any API surface intended for use beyond the immediate caller is documented.
