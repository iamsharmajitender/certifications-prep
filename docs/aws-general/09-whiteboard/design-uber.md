# Whiteboard: Design Uber (Ride-Sharing)

---

## Clarify

- Cities count, peak RPS, matching SLA (seconds)  
- Payment, chat, ETA, surge pricing in scope?  
- Driver location update frequency  

### Back-of-envelope (example)

- 100k concurrent trips; location updates every 3–5s → high write/ingest  
- Matching is hot path — geo index, not full table scan  

---

## High-level

```mermaid
flowchart LR
  RiderApp --> APIGW
  DriverApp --> APIGW
  APIGW --> LocIngest
  APIGW --> TripAPI
  LocIngest --> LocStore
  TripAPI --> Match
  Match --> LocStore
  TripAPI --> TripDB
  TripAPI --> Payments
  TripAPI --> Notify
```

| Domain | AWS building blocks |
|---|---|
| Edge | API GW / ALB + Cognito / custom JWT |
| Location ingest | APIGW → Kinesis/MSK or IoT Core → workers |
| Geo index | Redis / OpenSearch / DynamoDB geo patterns / QuadTree service on ECS |
| Trip state | DynamoDB (high write) or Aurora for relational billing pieces |
| Matching | ECS workers / Lambda with careful latency |
| Payments | Private integration; idempotent charges |
| Notify | SNS / push providers |
| Maps ETA | External provider + cache |

---

## Bottlenecks

- Hot city partitions in location store  
- Matching thundering herd at rush hour  
- Payment double-charge → idempotency keys  
- Fan-out notifications  

## Trade-offs

| Choice | Trade-off |
|---|---|
| DynamoDB for trips | Scale vs complex analytics (export lake) |
| Kafka for locations | Ops vs throughput/replay |
| Regional cells | Isolation vs cross-city trips |

## Follow-ups

- Surge pricing design? Fraud? Driver incentives? Multi-region?
