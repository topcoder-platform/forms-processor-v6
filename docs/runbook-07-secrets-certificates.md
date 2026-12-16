# forms-processor-v6 — Secrets and certificate management

The migration task receives the Forms migration credential separately from the processor runtime. Kafka IAM and outbound service tokens govern independent integrations. Confirm the pinned migration revision when changing database trust.

## Rotation and verification

ECS resolves configured Parameter Store or Secrets Manager references using the execution role at task launch. The task role governs AWS requests made by application code. Review the binding and custodian of each value before rotation. A replacement task resolves launch-time secret bindings. Stage compatible key or CA overlap where the protocol supports it, deploy through the normal workflow, verify the affected dependency and only then retire the old version.

For TLS, identify the termination point for each affected connection. Record the certificate identifier, expiry, issuer or CA version and renewal owner. Validate a fresh handshake after rotation. Keep private keys, parameter values and connection strings in their managed stores.

Attach the approved rotation record, UTC change time and post-change verification to the restricted audit case. The rotation interval and next due date require the custodian’s current record.

## References and evidence

- [deploy/README.md](../deploy/README.md) · [deploy/MIGRATIONS.md](../deploy/MIGRATIONS.md) · [deploy/release.py](../deploy/release.py) · [deploy/MIGRATION.md](../deploy/MIGRATION.md)
- [src/auth.ts](../src/auth.ts)
- [Production target selection](https://github.com/topcoder-platform/forms-processor-v6/blob/6c2a0a23419cf38fe65c96be166516146c82adc2/deploy/prod.json)
- [Restricted infrastructure evidence](https://github.com/topcoder-platform/v6-services-iac/blob/dee28e8a34b08f5c049c863f49560f96f01b7ae7/services/forms-processor-v6/deploy/prod-baseline.json)
