# CAP, Consistency & Integration Patterns

Senior differentiator questions from 2025–26 interview lists.

---

## CAP (practical AWS)

Distributed systems trade **Consistency** vs **Availability** under Partition.  
You always have partitions eventually — design for them.

| System | Typical leaning |
|---|---|
| DynamoDB default | AP — eventual; optional strong get on one region |
| DynamoDB Global Tables | Eventual; LWW conflicts |
| Aurora primary | Strong consistent reads on writer; replicas lag |
| S3 | Strong consistency for read-after-write (current S3 model — state accurately) |

---

## Saga vs 2PC

| 2PC | Saga |
|---|---|
| Distributed lock / coordinator | Sequence local tx + compensations |
| Rare across microservices | Common with Step Functions / choreography |
| Hard at scale | Accepts temporary inconsistency |

---

## Outbox pattern

1. Write business row + outbox event in **same DB transaction**  
2. Publisher relays outbox to EventBridge/SNS/Kafka  
3. Consumers idempotent  

Prevents “DB committed but event lost.”

## Idempotency

Conditional writes; idempotency keys for payments; dedupe stores with TTL.

**See:** [event-driven.md](../01-architecture-design/event-driven.md)
