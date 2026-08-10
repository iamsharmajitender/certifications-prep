# Whiteboard: Serverless API

Cold starter: API Gateway → Lambda → DynamoDB (+ EventBridge for async).

---

## Clarify

- Public vs private API; auth (Cognito / IAM / JWT)  
- RPS / burstiness; p99 latency SLA  
- Sync vs async work; payload size  
- Multi-tenant? Quotas? Idempotency?  

### Back-of-envelope (example)

- Spiky 0 → 2k RPS: Lambda + DynamoDB on-demand fits  
- Long jobs (>15s / heavy CPU): offload to SQS → ECS/Batch  

---

## High-level

```
Clients → API Gateway (HTTP API or REST)
            → Lambda (VPC only if needed)
            → DynamoDB (single-table or clear PKs)
            → EventBridge / SQS for side effects
            → S3 for large objects (presigned URLs)
```

| Concern | Approach |
|---|---|
| Auth | Cognito JWT authorizer or IAM for service-to-service |
| Validation | API GW models / Lambda early reject |
| Idempotency | Client key → DynamoDB conditional write |
| Cold start | Provisioned concurrency only on hot paths |
| Observability | Structured logs, X-Ray, CW alarms on errors/throttles |

---

## Defaults to say out loud

1. Prefer **HTTP API** unless you need REST-only features (API keys usage plans, request validators depth)  
2. Keep Lambda **out of VPC** unless it must reach private RDS/ES — otherwise ENI cold start tax  
3. DynamoDB: design access patterns first; GSIs carefully  
4. Async: API returns 202 + correlation id; process via EventBridge/SQS  
5. Least privilege IAM per function; encrypt with CMK if regulated  

## Trade-offs

| Choice | Trade-off |
|---|---|
| DynamoDB vs Aurora Serverless | Scale/ops vs relational queries / joins |
| Lambda vs ECS | Cost at spike vs steady high RPS / long tasks |
| Sync EventBridge vs SQS | Filtering/fan-out vs buffering/backpressure |

## Follow-ups

- Multi-region active-active (Global Tables)? WAF? Canary deploys (Lambda aliases)? Cost of provisioned concurrency?

**Related:** [api-gateway-vs-alb.md](../02-service-deep-dive/api-gateway-vs-alb.md) · [lambda-vs-ecs.md](../02-service-deep-dive/lambda-vs-ecs.md) · [dynamodb-vs-aurora.md](../02-service-deep-dive/dynamodb-vs-aurora.md) · [event-driven.md](../01-architecture-design/event-driven.md)
