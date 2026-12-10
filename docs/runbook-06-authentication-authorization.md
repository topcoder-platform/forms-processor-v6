# forms-processor-v6 — Authentication and authorization

## Trust decision

Broker identity governs consumption. Database access governs the inbox and action ledger. Outbound Bus and AI requests use the configured service authentication.

## Verification

For an authorized sample, compare the source principal, allowed operation and destination identity. Verify that stored event state and downstream credentials belong to the intended environment. Retain the policy revision and outcome. Omit credentials, raw claims and personal identifiers from audit evidence.

## References and evidence

- [src/auth.ts](../src/auth.ts) · [src/msk-iam.ts](../src/msk-iam.ts) · [src/bus.ts](../src/bus.ts)
- [Data flow and classification](runbook-04-data-classification.md)
