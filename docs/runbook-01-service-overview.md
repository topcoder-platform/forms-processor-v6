# forms-processor-v6 — Service overview

Routes stored form submissions to retried downstream actions, including email and optional AI classification. A durable inbox decouples consumption from delivery.

CircleCI promotes an image digest to ECS. The production manifest identifies the service, task family and container-to-image mapping.

Reviewed against [`develop@baf441c1`](https://github.com/topcoder-platform/forms-processor-v6/tree/baf441c1ff264e7efcc9f7e41a3365428694c2dc) and [`master@6c2a0a23`](https://github.com/topcoder-platform/forms-processor-v6/tree/6c2a0a23419cf38fe65c96be166516146c82adc2) on 10 December 2026. The release job identifies the artifact deployed for a particular run.

## Runbook

- [Architecture diagram](runbook-02-architecture.md)
- [Service flow](runbook-03-service-flow.md)
- [Data flow and classification](runbook-04-data-classification.md)
- [API and Swagger reference](runbook-05-api-reference.md)
- [Authentication and authorization](runbook-06-authentication-authorization.md)
- [Secrets and certificate management](runbook-07-secrets-certificates.md)
- [Logging and monitoring](runbook-08-logging-monitoring.md)
- [L1 troubleshooting guide](runbook-09-l1-troubleshooting.md)
- [Deployment and rollback](runbook-10-deployment-rollback.md)
- [Backup, recovery and disaster recovery](runbook-11-backup-recovery-dr.md)
- [Vulnerability and patch management](runbook-12-vulnerability-patch-management.md)
- [Known risks and security exceptions](runbook-13-risks-exceptions.md)

## References and evidence

- [README.md](../README.md) · [.nvmrc](../.nvmrc)
- [Production workflow](https://github.com/topcoder-platform/forms-processor-v6/blob/6c2a0a23419cf38fe65c96be166516146c82adc2/.circleci/config.yml) · [Production target selection](https://github.com/topcoder-platform/forms-processor-v6/blob/6c2a0a23419cf38fe65c96be166516146c82adc2/deploy/prod.json) · [Production deployment job](https://app.circleci.com/workflow/03da3eef-6f78-4832-848c-759680b29b10/job/45e510de-7817-485a-a1c0-9f9cb96d5516) · [Merged production PR](https://github.com/topcoder-platform/forms-processor-v6/pull/42)
