# forms-processor-v6 — Service flow

## Processing sequence

1. Validate the Forms event and save its identity in the durable inbox. Select enabled flows and record their delivery state independently.
2. Where configured, classify the submission before selecting reply, forward or no action. Use delivery records to distinguish an outstanding action from an event already consumed.

## Failure at the boundary

A consumed offset does not prove email acceptance. Compare submission ID, flow, action status and provider correlation before resetting a retry.

Follow the submission from consumer offset to inbox ID, flow selection and individual delivery status. Track the oldest pending action separately from Kafka lag.

## References and evidence

- [src/consumer.ts](../src/consumer.ts) · [src/store.ts](../src/store.ts) · [src/actions.ts](../src/actions.ts) · [deploy/MIGRATIONS.md](../deploy/MIGRATIONS.md)
- [L1 troubleshooting guide](runbook-09-l1-troubleshooting.md)
