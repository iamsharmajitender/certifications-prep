# Design Netflix on AWS

**Interview type:** 45–60 min architecture design  
**Goal:** Show CDN-first thinking, multi-AZ scale, catalog vs playback paths, cost control, and DR — with clear service trade-offs.

---

## Clarify first (write on board)

| NFR | Example target |
|---|---|
| Users | Global, tens of millions concurrent streams |
| Latency | Playback start < ~2–3s; catalog p99 < 200ms |
| Availability | 99.99% for playback |
| Content | Petabytes of video objects; immutable assets |
| Personalization | Recommendations near-real-time / batch hybrid |
| Compliance | Geo licensing, DRM, age ratings |

Ask: read-heavy vs write? Live vs VOD? Multi-tenant B2B or consumer?

---

## Reference architecture (talk track)

```
User → Route 53 (latency / geo) → CloudFront (edge cache)
         │                              │
         │                         S3 origin (videos, images)
         ▼
    Regional APIs (API GW / ALB)
         │
    ┌────┴────┬─────────────┐
    ▼         ▼             ▼
  ECS/EKS   ElastiCache   Async (SQS/EventBridge/MSK)
  services    Redis         │
    │                       ▼
    ├─ Aurora (catalog, billing metadata)
    ├─ DynamoDB (sessions, viewing history, ratings)
    └─ OpenSearch (search) / Personalize or custom ML
```

| Layer | Services | Why |
|---|---|---|
| Edge | CloudFront, Shield, WAF, Route 53 | Cache video segments/images; DDoS; geo routing |
| Origin storage | S3 (+ CRR for DR) | Cheapest durable object store for immutable media |
| Control plane APIs | ALB → ECS/EKS or API GW → Lambda for light APIs | Long-lived playback control, A/B, entitlements |
| Metadata | Aurora | Relational catalog, complex queries, transactions |
| Hot user state | DynamoDB (+ DAX optional) | Massive scale key-value: profiles, continue-watching |
| Cache | ElastiCache Redis | Session, entitlement cache, reduce DB load |
| Async | SQS/SNS/EventBridge/MSK | Encoding pipelines, analytics, notifications |
| Encoding | ECS/Batch/EC2 Spot + MediaConvert | CPU-heavy, bursty — Spot friendly |
| Observability | CloudWatch, OpenTelemetry, RUM | p99 playback errors, CDN cache hit ratio |

---

## Trade-off answers (expect these)

### Why CloudFront?

- Puts content at edge PoPs; reduces origin load and egress cost vs direct S3/API
- Signed URLs/cookies for licensed playback
- Integrates with Shield/WAF
- **Accepts:** cache invalidation complexity; origin shield needed for thundering herds

### Why ECS over Lambda for core APIs?

- Long-lived connections, consistent latency, heavier SDKs (DRM), predictable throughput
- Encoding/transcoding jobs exceed Lambda limits / economics
- Lambda still fine for webhooks, light BFF, image resize, event handlers
- **See:** [lambda-vs-ecs.md](../02-service-deep-dive/lambda-vs-ecs.md)

### Why Aurora instead of DynamoDB for catalog?

- Joins, ad-hoc queries, transactions across titles/rights/pricing
- DynamoDB for access-pattern-known, high-QPS entities (watch history)
- Hybrid is the senior answer — not either/or
- **See:** [dynamodb-vs-aurora.md](../02-service-deep-dive/dynamodb-vs-aurora.md)

### How reduce cost?

- CloudFront caching + Origin Shield; S3 Intelligent-Tiering / lifecycle for old encodes
- Spot for encoding fleet; Graviton for APIs
- Rightsizing + Savings Plans for steady API tier
- Cache aggressively (Redis) to cut Aurora IOPS
- Avoid chatty cross-AZ and cross-region transfer
- **See:** [cost-optimization.md](../05-cost-optimization/cost-optimization.md)

---

## Multi-region DR

| Approach | Use when |
|---|---|
| Active-passive (pilot/warm) | Compliance/catalog can tolerate failover minutes |
| Active-active (latency routing) | Global playback control; sticky data carefully designed |

Patterns:
- S3 CRR for media replicas + regional CloudFront origins
- Aurora Global Database for catalog (writer in primary)
- DynamoDB Global Tables for user profile/continue-watching
- Route 53 health checks + failover or latency policies
- Stateless app tier; sticky sessions avoided

**See:** [multi-region.md](multi-region.md)

---

## Security (mention unprompted)

- Signed cookies/URLs; DRM (SPEKE / third-party)
- Private origins (OAC to S3); no public buckets
- WAF on CloudFront; Shield Advanced for DDoS
- KMS for S3/Aurora; Secrets Manager for app secrets
- Least-privilege task roles; VPC private subnets for control plane

---

## 45-min talk track

1. Clarify scale & geo licensing  
2. Draw edge → API → data → async encoding  
3. Deep dive playback URL signing + cache key design  
4. Data store split (Aurora vs DDB) with access patterns  
5. Encoding pipeline with Spot + DLQs  
6. DR + cost + security wrap-up  

---

## Follow-ups to practice

- How design recommendation system? (batch + online features; Personalize or SageMaker)
- Live streaming vs VOD differences?
- Hot title thundering herd on new release?
- Search design (OpenSearch) vs DynamoDB GSIs?
