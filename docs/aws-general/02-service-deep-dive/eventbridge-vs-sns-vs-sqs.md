# EventBridge vs SNS vs SQS

**Very common interview cluster.** Explain shapes of messaging — not just logos.

---

## Three shapes

| Pattern | Shape | AWS service |
|---|---|---|
| **Point-to-point queue** | Publisher → **Queue** → Consumer (buffer) | **SQS** |
| **Pub/Sub fan-out** | Publisher → **Topic** → many subscribers | **SNS** |
| **Event bus** | Many producers → **Bus + rules** → many targets | **EventBridge** |

```
SQS:   Prod ──► [Queue] ──► Worker(s)  (+ DLQ)

SNS:   Prod ──► (Topic) ├──► SQS
                        ├──► Lambda
                        └──► HTTPS / email / SMS

EB:    Prod(s) ──► {Bus} ─ rules/filters ─┬─► SQS
                                          ├─► Lambda
                                          ├─► Step Functions
                                          └─► SaaS / partner APIs
```

---

## Comparison

| Capability | SQS | SNS | EventBridge |
|---|---|---|---|
| Buffering | Yes (core) | No (push) | Indirect via targets |
| Fan-out | Via multiple consumers competing | Native | Native via rules |
| Filter | Consumer-side mostly | Message attributes / filter policies | **Rich content filtering** |
| Ordering | FIFO queues | FIFO topics | Limited (not Kafka) |
| Delivery | Pull | Push | Push to targets |
| Replay | Redrive; not full log replay | No | **Archive & replay** |
| Schema | App-level | App-level | **Schema Registry** |
| SaaS / AWS partners | No | Limited | Strong (many partners) |
| Cross-account | Policies | Policies | First-class buses/policies |
| Use for SMS/email | No | Yes | Not primary |
| Workflow coupling | With workers | Notify | Often with Step Functions |

---

## When to use which

### SQS
- Decouple producers from consumers; smooth spikes  
- Work queues, classical workers on ECS/Lambda  
- Need DLQ + retry semantics  

### SNS
- Simple fan-out of the **same** notification to many endpoints  
- Mobile push / SMS / email alerts  
- Fan-out to **multiple SQS queues** (classic reliable pub/sub)

### EventBridge
- Organization **event backbone** (many sources, typed events)  
- Content-based routing (only `detail.amount > 1000`)  
- Integrate AWS services + SaaS  
- Archive/replay for audit and recovery  
- Default bus for AWS events (EC2 state, etc.)  

---

## Combining (the senior answer)

**SNS → SQS** (fan-out with durable per-consumer buffering)  
**EventBridge → SQS → Lambda/ECS** (filtered routing + buffered processing)  
**EventBridge → Step Functions** (orchestrate saga on event)  

Don’t replace Kafka with EventBridge if you need long retention multi-consumer replay at massive stream volume — discuss **MSK**. See [event-driven.md](../01-architecture-design/event-driven.md).

---

## Delivery semantics checklist

- Prefer **at-least-once** + **idempotent consumers**  
- Always design **DLQ** + alarms  
- FIFO only when required (throughput limits differ)  
- Keep payloads small; store blobs in S3, pass references  

---

## Interview answer (60–90s)

> “SQS is a durable queue — producer/consumer decoupling and backpressure. SNS is pub/sub fan-out for notifications and multi-subscriber delivery, often into SQS. EventBridge is an event bus with rules, content filters, schemas, archive/replay, and broad AWS/SaaS integrations — the enterprise event backbone. I typically emit domain events to EventBridge, route with rules into SQS for workers, and use SNS when I need SMS/email/mobile or simple fan-out.”

---

## Rapid fire

| Scenario | Pick |
|---|---|
| Image upload → one processor pool | SQS |
| Order placed → email + analytics + loyalty | SNS→SQS or EventBridge rules |
| React to `GuardDuty Finding` | EventBridge |
| Need replay last 7 days of domain events | EventBridge archive or Kafka |
| Bank payment state machine | EventBridge → Step Functions |
