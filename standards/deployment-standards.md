# Deployment Standards

Applies to how the application gets built, packaged, and deployed to production.

## CI/CD

- Every change runs through lint, type-check, test, and build stages in CI before eligible to deploy.
- All quality gates are blocking — a red CI run cannot be merged or deployed.
- Secrets used in CI are stored as CI secrets, never hardcoded or logged.

## Containerization

- Production images are built via multi-stage Dockerfiles, with build-time dependencies excluded.
- Base images are pinned to specific versions, never `latest`.
- No secrets are baked into any image layer.

## Deployment Strategy

- Deploys minimize downtime — prefer a strategy that briefly runs old and new versions together.
- Every deploy runs automated smoke checks immediately after cutover.
- A failed smoke check triggers automatic rollback.

## Migrations in Deployment

- Database migrations are sequenced explicitly relative to the application code cutover.
- A migration must be safe to run with both old and new application code briefly live simultaneously.

## Rollback

- Rollback means reverting to the previous known-good version quickly.
- Rollback procedures are documented and periodically tested.

## TLS/SSL

- All production traffic is served over HTTPS; certificate auto-renewal is verified functioning.

## Timing

- Deploys avoid active high-traffic periods unless urgent.
- Release timing decisions are made explicitly.

## Monitoring Post-Deploy

- Error rates and key metrics are checked post-deploy, not just the smoke test result.

## Environment Parity

- Local development and CI environments are kept as close to production configuration as practical.
