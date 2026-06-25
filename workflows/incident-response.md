# Workflow: Incident Response

Defines how to respond when something is broken in production — data integrity issue, security incident, or significant outage.

## Entry Criteria

- A production incident is detected

## Steps

### 1. Acknowledge and Assess
**Owner:** `lead-engineer`
- Confirm the incident is real and assess severity.
- Severity determines response urgency, not review rigor.

### 2. Stabilize
**Owner:** `lead-engineer`, with the relevant specialist
- If caused by a recent deploy, prefer immediate rollback.
- If a security issue, engage `security-engineer` immediately.

### 3. Communicate
**Owner:** `lead-engineer`
- State what's known, what's not yet known, and what's being done.

### 4. Root Cause Investigation
**Owner:** specialist(s) matching the affected layer, supported by `monitoring-engineer` and `logging-engineer`
- Identify actual root cause using traces, logs, and reproduction.

### 5. Permanent Fix
**Owner:** relevant specialist, via `.opencode/workflows/bug-fix.md`
- Once stabilized, ship the permanent fix through the normal workflow.

### 6. Data Remediation (if applicable)
**Owner:** database specialists, with `security-engineer` if sensitive data was affected

### 7. Incident Retrospective
**Owner:** `retrospective-agent`
- Mandatory for every critical or high-severity incident.
- Focus on systemic factors.

### 8. Action Items
**Owner:** `retrospective-agent`, tracked with `technical-debt-agent` where structural

## Exit Criteria

- Service stabilized
- Permanent fix shipped through normal review
- Affected data remediated if applicable
- Retrospective completed for critical/high-severity incidents

## Notes

- Urgency justifies fast stabilization but never justifies skipping security or data-integrity review on the permanent fix.
