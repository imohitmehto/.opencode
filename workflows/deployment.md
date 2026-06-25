# Workflow: Deployment

Defines how an approved change reaches production.

## Entry Criteria

- Change has passed code review in full
- `lead-engineer` has issued approval

## Steps

### 1. Pre-Deploy Checks
**Owner:** `devops-engineer`
- Confirm CI pipeline is green.
- Confirm no pending migration conflicts.

### 2. Migration Sequencing (if applicable)
**Owner:** database specialists, coordinated with `deployment-engineer`
- Confirm the migration is safe relative to both old and new code.

### 3. Build and Package
**Owner:** `docker-engineer` / `devops-engineer`
- Produce the production image.

### 4. Deploy
**Owner:** `deployment-engineer`
- Execute the deploy strategy.
- Configure/verify routing and SSL remain correct.

### 5. Smoke Test
**Owner:** `deployment-engineer`, supported by `qa-engineer`
- Verify key pages load, health endpoint responds, connectivity confirmed.
- Automatic rollback triggers if smoke checks fail.

### 6. Monitoring Confirmation
**Owner:** `monitoring-engineer`
- Confirm error rates and key metrics are normal.

### 7. Checklist Sign-Off
**Owner:** `deployment-engineer`
- Complete deployment checklist.

### 8. Rollback (if needed)
**Owner:** `deployment-engineer`
- Roll back if smoke checks or monitoring reveal a problem.
- Document what triggered the rollback.

## Exit Criteria

- Application is live and serving traffic on the new version
- Smoke checks passed
- Monitoring confirms normal operation
- Deployment checklist signed off

## Notes

- Deploys during active high-traffic periods should be avoided unless urgent.
- A failed smoke check triggers immediate rollback.
