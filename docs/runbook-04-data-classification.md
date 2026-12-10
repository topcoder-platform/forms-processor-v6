# forms-processor-v6 — Data flow and classification

## Personally identifiable information (PII)

**Submission processing.** The worker receives submission ID, optional member ID and typed answers through Kafka and saves a durable inbox record. The Let’s Talk flow can process the submitter’s first and last name, work email, company and free-text message. [contracts.ts](../src/contracts.ts) · [lets-talk.ts](../src/lets-talk.ts) · [store.ts](../src/store.ts)

**Downstream use.** When AI classification is enabled, the processor sends the submitter’s name, work email, company, optional member ID and message to the AI workflow. Submitter replies and support forwards use separate field mappings. Restrict inbox and replay access, and keep answers and recipient addresses out of ordinary retry logs. [lets-talk.ts](../src/lets-talk.ts) · [classify.ts](../src/classify.ts)

## Data in motion

Validate the Forms event and save its identity in the durable inbox. Select enabled flows and record their delivery state independently. Where configured, classify the submission before selecting reply, forward or no action. Use delivery records to distinguish an outstanding action from an event already consumed.

| Boundary | Data or operation | Handling |
| --- | --- | --- |
| Business data | Submitter addresses, free text, classifications and delivery records | Restricted personal correspondence. |
| Durable Forms inbox and delivery rows | Submission identity, selected flow, attempt and result | Keep the delivery history with the submission and restrict replay authority. |
| AI workflow and mail dispatch | Selected form content or recipient fields according to enabled flow | Verify approved destinations and field mappings before enabling a form action. |
| Diagnostic record | Time, operation, status and redacted correlation reference | Internal operational data. Restrict access to any identifier that can be joined back to a person. |
| Authentication boundary | Credentials, tokens and signed capabilities used by this workload | Restricted. Keep values out of URLs shared for support, exports and scan evidence. |

## Persistence and disclosure

Broker identity governs consumption. Database access governs the inbox and action ledger. Outbound Bus and AI requests use the configured service authentication.

Use the classifications above as engineering handling guidance. The data owner supplies the applicable retention period and deletion schedule for each production store and export.

## References and evidence

- [src/store.ts](../src/store.ts) · [src/consumer.ts](../src/consumer.ts) · [src/actions.ts](../src/actions.ts) · [deploy/MIGRATIONS.md](../deploy/MIGRATIONS.md)
- [Architecture diagram](runbook-02-architecture.md)
- [Backup, recovery and disaster recovery](runbook-11-backup-recovery-dr.md)
