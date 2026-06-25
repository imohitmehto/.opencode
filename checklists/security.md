# Checklist: Security

Completed by `security-engineer` for any change touching sensitive data, auth, or financial transactions.

## Authentication and Authorization

- [ ] All session handling goes through the established auth system
- [ ] Every protected operation enforces authorization server-side
- [ ] Role checks enforced at the data-access layer
- [ ] No protected operation relies on UI-hidden controls as its only protection

## Input Validation

- [ ] All new input is validated server-side via schema validation
- [ ] Validation occurs before any business logic or database write
- [ ] File uploads validated server-side for type and size

## Sensitive Data Handling

- [ ] No raw sensitive data is stored or logged unnecessarily
- [ ] Payment/sensitive collection uses tokenization/hosted-fields approach (if applicable)
- [ ] Webhook handlers verify provider signature before trusting payload data
- [ ] Sensitive values reconciled against authoritative source, not trusted from client
- [ ] Sensitive operations are idempotent

## PII Handling

- [ ] PII access is scoped correctly by role
- [ ] PII is never logged in plaintext
- [ ] PII not present in monitoring reports without redaction

## Injection and Output Encoding

- [ ] No manually interpolated query strings
- [ ] User-generated content rendered to others is output-encoded

## Secrets

- [ ] No secrets hardcoded or committed
- [ ] Secrets injected via environment variables at runtime
- [ ] No secrets in CI logs or image layers

## Dependencies

- [ ] New/changed dependencies audited for known vulnerabilities
- [ ] Vulnerability findings assessed for actual exploitability

## External Integrations

- [ ] External API credentials stored as secrets
- [ ] Webhook endpoints verify request authenticity
- [ ] External service failure handled explicitly

## Findings

- [ ] All findings categorized by severity
- [ ] All blocking findings resolved — no waivers for in-scope risk areas

## Sign-Off

- [ ] `security-engineer` confirms no outstanding blocking findings
