# Design an Event-Driven System

**Goal:** Pick the right messaging primitive, prove you understand delivery semantics, fan-out, ordering, and failure isolation.

**Deep comparison:** [eventbridge-vs-sns-vs-sqs.md](../02-service-deep-dive/eventbridge-vs-sns-vs-sqs.md)

---

## Clarify first

| Question | Implication |
|---|---|
| Throughput? spikes? | SQS/Lambda vs MSK capacity planning |
| Ordering required? | FIFO SQS / Kafka partitions |
| Fan-out to many consumers? | SNS or EventBridge rules |
| Need filter by content? | EventBridge native filters |
| Workflow duration / branching? | Step Functions |
| Replay / audit of events? | EventBridge archive, Kafka log, S3 |
| Exactly-once? | Usually **at-least-once + idempotency** |

---

## Primitive map

| Pattern | Shape | AWS |
|---|---|---|
| Queue | Publisher → Queue → Consumer | **SQS** (+ DLQ) |
| Pub/Sub fan-out | Publisher → many subscribers | **SNS** → SQS/Lambda/HTTP |
| Event bus | Many producers → rules → targets | **EventBridge** |
| Workflow | Orchestrated steps, retries, human | **Step Functions** |
| High-throughput log / replay | Partitioned stream | **MSK (Kafka)** / Kinesis |

### How to say it

> “SQS decouples a producer from one consumer group with buffering. SNS fans out. EventBridge is a bus with SaaS/AWS partners, schema registry, content filters, archive/replay. Kafka when we need long retention, multiple consumer groups replaying, or existing Kafka ecosystem.”

---

## Reference architecture

```
Producers (API, DBs via DMS/CDC, SaaS)
        │
        ▼
   EventBridge bus ── filters ──► Rule A → SQS → Lambda/ECS workers
                   ├─ Rule B → Step Functions (order saga)
                   └─ Rule C → Firehose → S3 (lake)
        │
   optional: SNS topic for simple fan-out notifications
        │
   MSK topic for clickstream / high-volume analytics path
```

---

## Hard requirements — design answers

### Idempotency

- Consumers store processed event IDs (DynamoDB conditional write)
- Outbox pattern for reliable publish after DB commit  
  **See:** [cap-consistency-patterns.md](../12-additional-topics/cap-consistency-patterns.md)

### At-least-once delivery

- Assume duplicates; never assume exactly-once across distributed systems
- SQS visibility timeout ≥ processing time; tune carefully

### Poison messages

- DLQ + alarm + redrive policy; never infinite retry silently

### Ordering

- FIFO SQS: message group IDs (per order/customer)
- Kafka: partition key (per entity)
- Don’t require global ordering unless forced — expensive

### Backpressure

- SQS naturally buffers; autoscale consumers on `ApproximateNumberOfMessages`
- Lambda event source mapping with maximum concurrency

### Choreography vs orchestration

- Choreography: events between services (loose coupling, harder visibility)
- Orchestration: Step Functions (visible state machine, easier audits for banks)

---

## When introduce MSK?

- Multi-subscriber replay over days/weeks  
- Existing Kafka skills / Connectors  
- Extremely high sustained throughput with log semantics  
Otherwise prefer managed Amazon buses/queues first (ops cost).

---

## Security & governance

- Bus policies / resource policies for cross-account producers
- Encrypt SQS/SNS/EB with KMS CMKs
- Schema Registry (EventBridge) to prevent poison contract changes
- PII minimization in event payloads; tokenize sensitive fields

---

## Cost levers

- Filter early (EventBridge) so Lambda never invoked  
- Batch SQS/Lambda  
- Avoid cross-region event chatter  
- MSK storage + broker sizing is a common surprise bill  

---

## 10-minute talk track

1. NFRs: throughput, fan-out, order, replay  
2. Choose bus vs queue vs stream  
3. Draw producer → bus → SQS → worker + DLQ  
4. Idempotency + outbox  
5. Observability: metrics on lag, DLQ depth, failed rules  

---

## Follow-ups

- How ensure payment captured then shipment reserved? (saga / SFN)  
- How schema evolve without breaking consumers?  
- Cross-account events for a platform team?
