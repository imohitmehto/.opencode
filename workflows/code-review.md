# Workflow: Code Review

Defines how every code change gets reviewed before merge, regardless of size or urgency.

## Entry Criteria

- A code change exists, ready for review

## Steps

### 1. Self-Check
**Owner:** implementing specialist
- Before requesting review, confirm against `.opencode/checklists/pull-request.md`.

### 2. Primary Review
**Owner:** `code-reviewer`
- Review for correctness, readability, standards adherence, error handling.
- Separate findings into blocking and suggestion.
- Flag if the change should route to other specialists.

### 3. Specialist Routing
**Owner:** `lead-engineer`, informed by `code-reviewer`'s routing flags
- Route to `security-engineer` if sensitive data/auth involved.
- Route to `performance-engineer` if public-facing or high-traffic path.
- Route to `accessibility-engineer` if new or modified UI patterns.

### 4. Resolution
**Owner:** implementing specialist
- Address all blocking findings.
- Re-submit if blocking findings required non-trivial changes.

### 5. Re-Review (if needed)
**Owner:** `code-reviewer` and any specialist whose blocking findings were addressed
- Confirm blocking findings are actually resolved.

### 6. Approval
**Owner:** `code-reviewer` issues approval; `lead-engineer` confirms all required specialist reviews have also passed.

## Exit Criteria

- No outstanding blocking findings from `code-reviewer` or any routed specialist review
- `lead-engineer` has confirmed the full review ledger is complete

## Notes

- Size or urgency does not exempt from this workflow.
- Findings are communicated specifically.
