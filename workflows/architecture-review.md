# Workflow: Architecture Review

Defines how significant technical/architectural decisions get vetted before committing to them.

## Entry Criteria

- A proposed change is multi-subsystem, introduces a new technical pattern, introduces a new dependency, or `lead-engineer` flags it as architecturally significant

## Steps

### 1. Proposal
**Owner:** `solution-architect`
- Produce an architecture doc using `.opencode/templates/architecture.md`: context, decision, data model, API surface, caching strategy, risks, alternatives.

### 2. Technology Sanity Check (if new dependency/pattern involved)
**Owner:** `technical-advisor`
- Evaluate against existing stack capability, maintenance burden, and operational scale.
- Issue adopt / reject / adopt-with-conditions recommendation.

### 3. Cross-Specialist Input
**Owners:** relevant specialists based on what the architecture touches
- Each reviews within their domain and flags concerns before implementation begins.

### 4. Risk Register Finalization
**Owner:** `solution-architect`
- Incorporate cross-specialist input into finalized risk register.

### 5. Decision
**Owner:** `lead-engineer`, informed by `solution-architect` and `technical-advisor`
- Approve, reject, or send back for revision.
- Document decision and reasoning, including any dissent.

### 6. Staffing Handoff
**Owner:** `lead-engineer`
- Once approved, hand off to `.opencode/workflows/feature-development.md`.

## Exit Criteria

- Architecture doc finalized with risks documented
- Technology decisions have a clear recommendation on record
- `lead-engineer` has issued a documented decision

## Notes

- This workflow exists to catch expensive mistakes before implementation starts, not to add ceremony to every change.
