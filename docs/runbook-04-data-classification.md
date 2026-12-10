# forms-processor-v6 — Data flow and classification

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
