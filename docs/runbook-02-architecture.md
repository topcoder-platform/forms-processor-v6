# forms-processor-v6 — Architecture diagram

Routes stored form submissions to retried downstream actions, including email and optional AI classification. A durable inbox decouples consumption from delivery.

```mermaid
flowchart LR
    inputNode["Kafka form.submitted"] -.->|"consume"| serviceNode["forms-processor-v6 on ECS"]
    serviceNode -->|"store inbox and delivery state"| dep0["Forms PostgreSQL"]
    serviceNode -.->|"publish email requests"| dep1["Bus API"]
    serviceNode -->|"classify enabled submissions"| dep2["AI API"]
```

CircleCI promotes an image digest to ECS. The production manifest identifies the service, task family and container-to-image mapping.

## References and evidence

- [src/consumer.ts](../src/consumer.ts) · [src/store.ts](../src/store.ts) · [src/actions.ts](../src/actions.ts) · [deploy/MIGRATIONS.md](../deploy/MIGRATIONS.md)
- [Production target selection](https://github.com/topcoder-platform/forms-processor-v6/blob/6c2a0a23419cf38fe65c96be166516146c82adc2/deploy/prod.json)
- [Restricted infrastructure evidence](https://github.com/topcoder-platform/v6-services-iac/blob/dee28e8a34b08f5c049c863f49560f96f01b7ae7/services/forms-processor-v6/deploy/prod-baseline.json)
