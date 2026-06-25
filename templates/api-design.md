# API Design: <Endpoint / Action Name>

**Author:** `backend-engineer`
**Type:** Server Action / Route Handler
**Related Architecture Doc:** <link/reference>

## Purpose

What this endpoint/action does, in one or two sentences.

## Type Justification

Why this is a server action vs. route handler, per standards.

## Auth Requirement

- **Who can call this:** public / authenticated / specific role(s)
- **Enforcement location:** confirmed server-side, inside the action/handler itself

## Request

- Method (if Route Handler):
- Path (if Route Handler):
- Query params (if Route Handler):
- Body/input shape:

## Validation Rules

| Field | Type | Required | Validation Rule |
|-------|------|----------|------------------|
| | | | |

## Response

**Success:**
```
<shape>
```

**Error cases:**

| Condition | Status Code / Result Shape | Message |
|-----------|----------------------------|---------|
| | | |

## Idempotency

Is this operation retryable? If so, how is idempotency guaranteed?

## Rate Limiting

Is this endpoint rate-limited? What threshold and why?

## Side Effects

What else happens when this is called (cache invalidation, notification, webhook, etc.)?

## Versioning (if public/partner-facing)

Version identifier and backward-compatibility notes.
