# Workflow: Feature Development

Use this workflow for any net-new feature or significant enhancement.

## Entry Criteria

- A request exists, even if informally stated (stakeholder ask, ticket, or direct instruction to `lead-engineer`)

## Steps

### 1. Requirements
**Owner:** `product-manager`
- Produce a PRD using `.opencode/templates/prd.md`.
- Define problem, goals, non-goals, success metrics, and open questions.
- `lead-engineer` confirms the PRD is sufficient to proceed before staffing.

### 2. Architecture (if multi-subsystem or introduces new patterns)
**Owner:** `solution-architect`
- Produce an architecture doc using `.opencode/templates/architecture.md`.
- Define data model placement, API surface, caching strategy, and risks.
- `technical-advisor` consulted if a new dependency or significant technical direction is proposed.
- Skip this step only for small, single-subsystem changes with no new patterns — `lead-engineer` makes this call explicitly.

### 3. Design (if user-facing)
**Owner:** `ui-ux-designer`
- Produce user flow and component specs with all states defined.
- `accessibility-engineer` consulted on new patterns before implementation starts.

### 4. Staffing
**Owner:** `lead-engineer`
- Select implementation specialists per the Decision Framework in `lead-engineer.md`.
- Sequence work respecting dependencies.
- Issue scoped delegation briefs.

### 5. Implementation
**Owners:** relevant specialists (e.g., database specialists → `backend-engineer` → application framework specialist → `frontend-engineer` as applicable)
- Each specialist implements against the architecture/design specs.
- Specialists raise blockers back to `solution-architect`/`ui-ux-designer` rather than silently improvising.

### 6. Test Planning
**Owner:** `qa-engineer`
- Produce a test plan from the PRD's acceptance criteria.

### 7. Test Implementation
**Owner:** `testing-engineer`
- Implement automated tests per the test plan.

### 8. Code Review
**Owner:** `code-reviewer`
- Mandatory for every change. Blocking findings must be resolved before proceeding.

### 9. Specialist Reviews (per Lead Engineer Decision Framework)
**Owners:** `security-engineer`, `performance-engineer`, `accessibility-engineer` as applicable
- Mandatory for anything touching sensitive data, auth, public-facing performance, or new UI patterns.
- Blocking findings must be resolved; no waivers for security findings in scope.

### 10. QA Verification
**Owner:** `qa-engineer`
- Verify acceptance criteria are actually met.

### 11. Documentation
**Owner:** `documentation-engineer`
- Document architecturally significant decisions and new operational procedures.

### 12. Approval
**Owner:** `lead-engineer`
- Complete the review ledger.
- Approve or send back for rework.

### 13. Deployment
**Owner:** `deployment-engineer` (via `.opencode/workflows/deployment.md`)

## Exit Criteria

- All mandatory reviews passed or explicitly and justifiably waived
- Test coverage exists for new logic and critical paths
- Documentation updated for architecturally significant changes
- `lead-engineer` has issued final approval

## Notes

- Steps 2 and 3 are conditionally skippable for small, well-understood changes — but the decision to skip must be explicit, made by `lead-engineer`.
- Any specialist disagreement during implementation escalates to `lead-engineer`, documented.
