# forms-processor-v6 — Logging and monitoring

The production task checks `/health` every 30 seconds with a 5-second timeout, 3 retries and a 60-second startup period.

Follow the submission from consumer offset to inbox ID, flow selection and individual delivery status. Track the oldest pending action separately from Kafka lag.

## Locating and preserving evidence

In ECS, select the running revision and its application container. Resolve the log driver and destination from that revision. For awslogs, use the configured CloudWatch log group and the affected task’s stream. Compare UTC events with task replacement and the start of the release.

Capture a narrow UTC interval, revision, status trend and redacted event reference. Confirm alarm routing, thresholds and log retention against the active production configuration when supplying audit evidence.

## Production observation

At 05:43 UTC on 10 December 2026, the active application task definition specified the awslogs driver. The CloudWatch log group for the active application revision had a 30-day retention setting. The setting describes this log group. Downstream exports and archived copies have independent retention.

## References and evidence

- [Production task probe](https://github.com/topcoder-platform/forms-processor-v6/blob/6c2a0a23419cf38fe65c96be166516146c82adc2/deploy/prod-healthcheck.json)
- [src/consumer.ts](../src/consumer.ts) · [src/store.ts](../src/store.ts)
- [Production target selection](https://github.com/topcoder-platform/forms-processor-v6/blob/6c2a0a23419cf38fe65c96be166516146c82adc2/deploy/prod.json)
- [Restricted CloudWatch log groups](https://us-east-1.console.aws.amazon.com/cloudwatch/home?region=us-east-1#logsV2:log-groups)
