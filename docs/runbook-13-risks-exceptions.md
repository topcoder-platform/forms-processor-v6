# forms-processor-v6 — Known risks and security exceptions

## Operational risk

A consumed offset does not prove email acceptance. Compare submission ID, flow, action status and provider correlation before resetting a retry.

## Exception status

Formal acceptance requires the restricted Security exception register. No approval identifier, expiry or residual-risk sign-off for this scenario was established by this source review.

## Accountability

The service owner tracks mitigation and closure evidence. Security maintains any formal acceptance, affected environment and artifact, compensating control, review date and expiry. Confirm current status in that register for the audit period.

## References and evidence

- [src/consumer.ts](../src/consumer.ts) · [src/store.ts](../src/store.ts)
- [README.md](../README.md)
- [Vulnerability and patch management](runbook-12-vulnerability-patch-management.md)
