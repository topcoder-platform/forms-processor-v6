# forms-processor-v6 — Deployment and rollback

## Production promotion

1. Review the code and configuration promoted to master. Record the currently healthy task revision and image digest before promotion. Release approval in CircleCI occurs at approve-prod before deploy-prod.
2. The production workflow builds the candidate and the deployment identity uses repository-bound OIDC. The deployer evaluates the candidate image and promotes the approved digest to ECS. Verify the Forms API migration source pin and the completed migration task before promoting the worker. Rolling back the worker image leaves any successful shared Forms schema migration in place.
3. Follow service events to steady state. Compare the running image digest with the approved candidate, verify the task probe and exercise a representative read or worker outcome.

## Rollback decision and verification

If the rollout fails, inspect ECS deployment events and circuit-breaker status. Confirm which revision is actually serving. If operator action is required, the release owner can restore the last healthy compatible task revision through the approved ECS release process. Recheck task health, digest and the affected business operation.

A task rollback changes executable code. Evaluate schema compatibility, secret versions and external side effects before rolling back a release that has already processed writes or events.

## References and evidence

- [Production workflow](https://github.com/topcoder-platform/forms-processor-v6/blob/6c2a0a23419cf38fe65c96be166516146c82adc2/.circleci/config.yml) · [Production target selection](https://github.com/topcoder-platform/forms-processor-v6/blob/6c2a0a23419cf38fe65c96be166516146c82adc2/deploy/prod.json) · [Production deployment job](https://app.circleci.com/workflow/03da3eef-6f78-4832-848c-759680b29b10/job/45e510de-7817-485a-a1c0-9f9cb96d5516) · [Merged production PR](https://github.com/topcoder-platform/forms-processor-v6/pull/42)
- [deploy/README.md](../deploy/README.md) · [deploy/MIGRATIONS.md](../deploy/MIGRATIONS.md) · [deploy/release.py](../deploy/release.py) · [deploy/MIGRATION.md](../deploy/MIGRATION.md)
- [Production task probe](https://github.com/topcoder-platform/forms-processor-v6/blob/6c2a0a23419cf38fe65c96be166516146c82adc2/deploy/prod-healthcheck.json)
