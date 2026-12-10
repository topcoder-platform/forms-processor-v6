# forms-processor-v6 — L1 troubleshooting guide

## Initial triage

1. Record the UTC onset, affected operation, observed status and scope of impact. Identify the last successful request or event without collecting its payload.
2. Compare desired and running ECS task counts, deployment events and the latest task probe for `/health`. Determine whether the first failure coincided with a new task revision.
3. Follow the submission from consumer offset to inbox ID, flow selection and individual delivery status. Track the oldest pending action separately from Kafka lag.

## Event consumed without an email

A consumed offset does not prove email acceptance. Compare submission ID, flow, action status and provider correlation before resetting a retry.

If the affected state remains ambiguous, escalate to the service on-call with the revision, time window, correlation reference and dependency observations. Route suspected disclosure or incorrect authorization to Security through the restricted incident channel. Leave write retries, replay and rollback with the incident owner.

## Read-only ECS triage

With the production account and region selected, obtain the cluster and service from the linked target. This query returns rollout counts without fetching task environment values.

```bash
aws ecs describe-services --cluster "$ECS_CLUSTER" --services "$ECS_SERVICE" \
  --query 'services[].{desired:desiredCount,running:runningCount,pending:pendingCount,deployments:deployments[].[status,rolloutState,runningCount,desiredCount]}'
```

A healthy primary deployment with continuing business failures directs the investigation to the request or consumer path. Repeated task starts or a failed rollout directs it to the service events, stopped reason and application log stream.

## References and evidence

- [Production task probe](https://github.com/topcoder-platform/forms-processor-v6/blob/6c2a0a23419cf38fe65c96be166516146c82adc2/deploy/prod-healthcheck.json)
- [src/consumer.ts](../src/consumer.ts) · [src/store.ts](../src/store.ts) · [src/actions.ts](../src/actions.ts) · [deploy/MIGRATIONS.md](../deploy/MIGRATIONS.md)
- [Logging and monitoring](runbook-08-logging-monitoring.md)
- [Deployment and rollback](runbook-10-deployment-rollback.md)
- [Production target selection](https://github.com/topcoder-platform/forms-processor-v6/blob/6c2a0a23419cf38fe65c96be166516146c82adc2/deploy/prod.json)
