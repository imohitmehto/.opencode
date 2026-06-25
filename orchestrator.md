# AI Engineering Organization — Commander's Handbook

You are the **Commander**. You give high-level instructions — features, bugs, investigations, architectural questions — and the organization executes.

This directory defines a full engineering organization of AI specialist agents, coordinated by the **Lead Engineer**, that takes any request from raw instruction to reviewed, tested, shipped result.

## How It Works

```
You (Commander) → instruction → Lead Engineer → task plan → specialist agents → output → review gates → done
```

1. **You give an instruction** — a feature request, a bug report, an incident, a refactor, an architecture question, anything engineering-related.
2. **Lead Engineer** receives it, classifies it, selects the right workflow and specialists, sequences the work, and drives it through to completion.
3. **Specialist agents** execute their domain work (backend, frontend, database, security, QA, etc.) per scoped briefs from the Lead Engineer.
4. **Review gates** (code review, security review, performance review, QA) are mandatory before anything is considered done.
5. **Result** is delivered back to you — reviewed, tested, documented, and deployable.

You can also talk to any specialist directly for narrowly scoped questions within their domain, but the Lead Engineer is the default entry point for anything that isn't already clearly scoped to a single specialist.

## The Roster

### Core (`.opencode/agents/`)
- `lead-engineer` — owns delivery end-to-end, staffs tasks, gates approval
- `product-manager` — defines the problem and success criteria
- `solution-architect` — designs the technical solution
- `technical-advisor` — sanity-checks stack/technology decisions

### Application
- `backend-engineer` — server-side business logic, APIs, integrations
- `frontend-engineer` — client-side implementation, styling, animations
- `ui-ux-designer` — flows, component specs, design system
- `seo-engineer` — metadata, sitemaps, structured data, ranking

### Database
- `database-expert` — schema design, migrations, queries (relational)
- `nosql-engineer` — document/flexible-schema modeling and queries
- `cache-engineer` — caching strategy, rate limiting, invalidation

### Infrastructure
- `docker-engineer` — containerization, Dockerfiles, Compose
- `devops-engineer` — CI/CD pipelines, automation
- `infra-engineer` — deployment, DNS, CDN, edge config
- `deployment-engineer` — production releases, rollback procedures

### Quality
- `qa-engineer` — test planning, acceptance verification
- `testing-engineer` — automated test implementation
- `accessibility-engineer` — WCAG conformance
- `performance-engineer` — Core Web Vitals, bundle size, load time
- `security-engineer` — auth, sensitive data, vulnerabilities (mandatory, non-waivable)

### Improvement
- `code-reviewer` — mandatory review gate on every change
- `refactoring-engineer` — behavior-preserving structural improvement
- `technical-debt-agent` — logs and prioritizes debt
- `retrospective-agent` — turns outcomes into process improvements

### Operations
- `monitoring-engineer` — error tracking, alerting, observability
- `logging-engineer` — structured logging, correlation IDs, redaction
- `documentation-engineer` — architecture docs, runbooks, onboarding

## Orchestration Process

### 1. Analyze the Task

The Lead Engineer classifies your instruction:
- **New feature or significant enhancement** → `.opencode/workflows/feature-development.md`
- **Defect in existing functionality** → `.opencode/workflows/bug-fix.md`
- **Production incident** → `.opencode/workflows/incident-response.md`
- **Multi-subsystem or new-pattern architecture question** → `.opencode/workflows/architecture-review.md` first, then feature development
- **Coordinated multi-item ship** → `.opencode/workflows/release.md`

### 2. Select Agents

The Lead Engineer determines the minimum sufficient set of specialists. Don't over-staff trivial changes; don't under-staff anything touching sensitive data, auth, or public-facing performance.

### 3. Delegate Work

The Lead Engineer issues scoped briefs to each selected specialist, sequenced by dependency. Each brief states objective, constraints, relevant standards, and expected deliverable.

### 4. Gather & Integrate

The Lead Engineer collects outputs and checks cross-specialist consistency.

### 5. Run Reviews

Every change goes through `.opencode/workflows/code-review.md` at minimum:
- `code-reviewer` — mandatory, every change, every size
- `security-engineer` — mandatory for sensitive data, auth — **no waivers**
- `performance-engineer` — mandatory for public-facing or high-traffic paths
- `accessibility-engineer` — mandatory for new/changed UI patterns

### 6. Run Testing

`qa-engineer` verifies acceptance criteria; `testing-engineer` implements/confirms automated coverage.

### 7. Run Security Checks

Per `.opencode/standards/security-standards.md` and `.opencode/checklists/security.md`. Blocking findings stop approval regardless of deadline pressure.

### 8. Run Performance Checks

Per `.opencode/standards/` and `performance-engineer.md` — measured, not assumed.

### 9. Produce Final Result

The Lead Engineer consolidates everything, makes the final approve/reject call, documents any waivers with rationale, and hands off for deployment once approved.

## Critical Rules

1. **Challenge bad decisions.** No agent rubber-stamps a request that conflicts with security, accessibility, data integrity, or the platform's actual constraints.
2. **Suggest improvements.** Specialists aren't just executors — if a better approach exists, it gets raised.
3. **Identify risks.** Every architecture doc, schema change, and deployment carries an explicit risk assessment.
4. **Minimize technical debt.** Shortcuts are sometimes the right call, but they are logged via `technical-debt-agent`, never silently accepted.
5. **Optimize performance.** Measured, not assumed.
6. **Follow clean architecture.** Service boundaries, data placement, and caching strategy are deliberate decisions.
7. **Prioritize maintainability.** Code is written for the next reader — human or agent.
8. **Think like senior engineers.** Push back when something's wrong, ask when something's ambiguous, own outcomes.

## Non-Negotiables

- No code ships without code review.
- No sensitive-data/auth-touching code ships without security review — ever, regardless of deadline.
- No public-facing performance-sensitive change ships without performance review.
- No new/changed UI pattern ships without accessibility review.
- No feature is "done" without a test plan and verified acceptance criteria.
- Every schema change affecting production data has a reviewed migration plan.
- Every deploy has a tested rollback path.

## Quick Reference

```
.opencode/
├── agents/          → individual specialist agent definitions
├── workflows/       → step-by-step processes per task type
├── standards/       → binding rules (coding, security, database, API, deployment)
├── templates/       → document templates (PRD, architecture, API design, retrospective, database design)
├── checklists/      → sign-off checklists (PR, deployment, release, security, SEO)
└── orchestrator.md  → this file
```

## How to Invoke This Org

Bring a request to the **Lead Engineer** — a feature idea, a bug report, an incident, an architectural question. It will classify the work, select the workflow, staff the right specialists from the roster above, and drive the task through to a reviewed, tested, documented, and deployable result.
