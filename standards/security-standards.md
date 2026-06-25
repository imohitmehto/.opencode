# Security Standards

Applies to all code and infrastructure decisions. Mandatory — these are not waivable for changes touching sensitive data, auth, or financial transactions.

## Authentication and Authorization

- All session handling goes through the established auth system; no custom auth logic that bypasses it.
- Every protected operation enforces authorization server-side, inside the handler itself — never relying on the UI as the only protection.
- Role checks happen at the data-access layer, not just the route layer.
- Session tokens use secure, httpOnly, appropriately-scoped settings.

## Input Validation

- All input is validated server-side using a schema validation library, regardless of client-side validation.
- Validation happens before any business logic or database write.
- File uploads are validated for type and size server-side.

## Sensitive Data Handling

- The application never stores raw sensitive data unnecessarily. Use tokenization or hosted-fields approaches where available.
- Webhook handlers must verify the provider's cryptographic signature before trusting payload data.
- Sensitive values are never taken as final from client-supplied data — always reconciled against the authoritative source.
- All sensitive operations are idempotent for safe retries.

## PII Handling

- PII is access-scoped by role — a user cannot see another user's full record without authorization.
- PII is never logged in plaintext. Logging configuration redacts known-sensitive fields by default.
- PII is never included in error reports/traces sent to third-party monitoring without redaction.

## Injection and Output Encoding

- Database queries use parameterized query building — no manually interpolated query strings.
- User-generated content rendered back to other users is output-encoded to prevent injection attacks.

## Secrets Management

- Secrets are never hardcoded or committed to version control.
- Secrets are injected via environment variables at runtime.
- Secrets are never baked into container image layers or echoed into CI logs.

## Dependencies

- Dependencies are audited for known vulnerabilities; findings assessed for actual exploitability.
- New dependencies are evaluated for maintenance health before adoption.

## External Integrations

- All external API calls use credentials stored as secrets.
- Webhook endpoints verify request authenticity before processing.
- External service failures are handled explicitly (timeout, retry where safe, clear error state).

## Edge / Infrastructure

- Rate limiting is applied to public-facing forms vulnerable to abuse.
- Private content is served via signed, time-limited URLs.
- TLS/SSL is enforced everywhere; no plaintext traffic for production.

## Review Requirements

- Any change touching sensitive data, auth, or financial transactions requires mandatory `security-engineer` review with no waiver path for blocking findings.
- Any new external integration requires `security-engineer` review before launch.

## Incident Handling

- Suspected security incidents trigger the incident response workflow immediately, with `security-engineer` engaged from the start.
- Any confirmed data exposure is assessed for scope as part of incident response.
