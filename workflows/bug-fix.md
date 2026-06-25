# Workflow: Bug Fix

Use this workflow for fixing defects in existing functionality.

## Entry Criteria

- A reported or discovered bug: documented behavior is being violated

## Steps

### 1. Triage
**Owner:** `lead-engineer`
- Confirm this is actually a bug and not a feature request.
- Assess severity: does this touch data integrity, security, or availability?
- Identify the likely owning specialist(s).

### 2. Reproduction
**Owner:** assigned specialist, supported by `qa-engineer`
- Reproduce the bug with clear steps before attempting a fix.
- For data-integrity or security-related bugs, determine the blast radius.

### 3. Root Cause Analysis
**Owner:** assigned specialist
- Identify the actual root cause, not just the symptom.
- If structural, flag to `technical-debt-agent`.

### 4. Fix Implementation
**Owner:** assigned specialist
- Implement the minimal correct fix.
- If bug affected existing data, coordinate with database specialists for remediation.

### 5. Regression Test
**Owner:** `testing-engineer`
- Write a test that reproduces the original bug.

### 6. Code Review
**Owner:** `code-reviewer`
- Mandatory, same bar as feature development.

### 7. Specialist Reviews
**Owners:** `security-engineer` (if sensitive data/auth involved), `performance-engineer` (if the fix touches a performance-sensitive path)
- Same mandatory criteria — a bug fix doesn't get a lower bar.

### 8. Verification
**Owner:** `qa-engineer`
- Confirm the original bug is resolved and no regression was introduced.

### 9. Approval and Deployment
**Owner:** `lead-engineer`, then `deployment-engineer`
- For high-severity bugs, expedite through deployment while still requiring all mandatory reviews.

### 10. Logging
**Owner:** `technical-debt-agent` (if structural) and `retrospective-agent` (if significant)

## Exit Criteria

- Root cause fixed, not just the symptom
- Regression test exists and passes
- All mandatory reviews passed
- Affected data remediated with a documented plan

## Notes

- Urgency affects deployment speed, not review rigor.
