# Enterprise Scenario Pack

Scenarios tailored to senior / banking / cloud strategy / AI backgrounds.

---

## 1) Secure multi-account AWS for a regulated bank

**Structure:** OUs → Control Tower → network hub → identity → detect/respond → workload pattern.

Key points:
- Security / Log Archive / Network / DevTools / Workload OUs  
- SCPs: region lock, deny CloudTrail disable, deny public S3  
- TGW + inspection + DX hybrid to core  
- PrivateLink for shared services  
- Security Hub + GuardDuty delegated admin  
- Immutable Object Lock logs  

**What they look for:** Blast radius language, evidence automation, hybrid reality — not only app diagram.

**See:** [enterprise-banking.md](../01-architecture-design/enterprise-banking.md)

---

## 2) Migrate 1,000 applications over three years

Year-based factory model; 7 Rs; landing zone first; waves by dependency; MGN/DMS; optimization funding; success metrics (apps exited, $/app, incidents).

**See:** [migration-strategy.md](../06-migration/migration-strategy.md)

---

## 3) Enterprise AI platform (Bedrock) with governance

Gateway + Knowledge Bases + Guardrails + multi-account + observability (tokens, prompt versions) + eval harness + cost quotas + risk tiers.

**See:** [ai-platform.md](../01-architecture-design/ai-platform.md) · [genai-questions.md](../10-ai-genai/genai-questions.md)

---

## 4) High-throughput event-driven notification platform

EventBridge → preference/rate-limit → priority SQS lanes → SES/SNS/Pinpoint → status DynamoDB → DLQs → analytics. Idempotency & OTP priority mandatory.

**See:** [design-global-notification.md](../09-whiteboard/design-global-notification.md)

---

## 5) Microservices vs modular monolith (large enterprise)

| Modular monolith | Microservices |
|---|---|
| Faster early delivery; simpler transactions | Independent scale/deploy; team autonomy |
| Risk of ball-of-mud without boundaries | Distributed complexity, latency, ops tax |
| Great when domain unstable | Great when bounded contexts & platform mature |

**Senior recommendation:** Start modular monolith with clear modules + published events; extract services when team topology, scale, or release cadence demand. Avoid microservice fashion for a 5-person team.

---

## 6) Intermittent latency under peak — investigate & redesign

### Investigate (Dive Deep)

1. Define symptom: p99 which endpoint? correlation with time/AZ?  
2. Dashboards: APIGW/ALB 5XXs, target response, saturation  
3. Traces (X-Ray/OTel): find slow dependency  
4. DB: locks, CPU, buffer, **hot partitions** (DynamoDB), slow queries  
5. Cache hit ratio; connection pool exhaustion  
6. Cross-AZ chatter / NAT / DNS timeouts  
7. GC / cold starts if Lambda  

### Common redesigns

| Finding | Fix |
|---|---|
| Hot DynamoDB keys | Write sharding; better PK |
| DB CPU | Cache; read replicas; query fix |
| Cross-AZ overhead | Locality; fewer chatty calls |
| Pool exhaustion | Size pools; queue requests |
| Synchronous fan-out | Async events |
| Thundering herd | Cache + jitter + Origin Shield |

Close with: load test, SLOs, autoscaling policies, game days.

**See:** [observability.md](../12-additional-topics/observability.md)
