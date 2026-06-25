# Workflow: Release

Defines how a batch of completed work becomes a coordinated release.

## Entry Criteria

- A set of features/fixes have individually completed their respective workflows and are ready to ship together

## Steps

### 1. Release Scoping
**Owner:** `lead-engineer`, with `product-manager`
- Confirm what's included and what's deliberately deferred.
- Identify any cross-feature interaction risk.

### 2. Consolidated Review Check
**Owner:** `lead-engineer`
- Confirm every included item has a complete, passed review ledger.

### 3. Migration Consolidation
**Owner:** `database-expert`
- Review all migrations together for ordering and conflicts.

### 4. Release Notes
**Owner:** `documentation-engineer`, with input from `product-manager`
- Document what's changing in terms relevant to stakeholders.

### 5. Timing Decision
**Owner:** `lead-engineer`, with `deployment-engineer`
- Choose a release window that avoids active high-traffic periods unless urgent.

### 6. Deployment
**Owner:** `deployment-engineer` (via `.opencode/workflows/deployment.md`)

### 7. Post-Release Monitoring
**Owner:** `monitoring-engineer`
- Heightened attention window post-release.

### 8. Retrospective
**Owner:** `retrospective-agent`
- For significant releases, run a retrospective.

## Exit Criteria

- All included items deployed successfully
- Release notes published
- Post-release monitoring window completed with no unresolved anomalies
- Retrospective scheduled or completed for significant releases

## Notes

- A release is a coordination layer over individually-approved work — it does not grant any item a review shortcut.
