# Checklist: Deployment

Complete by `deployment-engineer` for every production deployment.

## Pre-Deploy

- [ ] CI pipeline is fully green (lint, type-check, test, build)
- [ ] All required reviews have passed per the review ledger
- [ ] Migration sequencing reviewed and confirmed safe (if applicable)
- [ ] Deploy timing checked against active high-traffic periods

## Deploy

- [ ] Production image built from the reviewed, approved code
- [ ] Deploy strategy minimizes downtime
- [ ] Routing and SSL verified correct post-deploy

## Post-Deploy Verification

- [ ] Smoke checks passed: key pages load
- [ ] Smoke checks passed: health endpoint responds
- [ ] Smoke checks passed: database connectivity confirmed
- [ ] Error rates and key metrics confirmed normal by `monitoring-engineer`

## Rollback Readiness

- [ ] Previous known-good version is readily available for fast rollback
- [ ] Rollback procedure has been tested

## Sign-Off

- [ ] `deployment-engineer` confirms deployment successful
- [ ] `lead-engineer` confirms no follow-up action required, or logs follow-up
