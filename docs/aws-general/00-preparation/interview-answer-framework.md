# Interview Answer Framework

Use this structure for almost every senior SA question.

## Universal pattern (2–5 minutes per short question; expanded for designs)

```
1. Clarify    → users, scale, latency, RTO/RPO, compliance, budget, skills
2. Options    → 2–3 credible approaches
3. Recommend  → pick one with a crisp "because"
4. Trade-offs → what you give up (cost, complexity, latency, lock-in)
5. Operate    → security, observability, failure modes, cost levers
```

### Example opener script

> “Before I design, I’d like to confirm: expected peak QPS, p99 latency target, RTO/RPO, data residency, compliance scope, and whether the ops team already runs Kubernetes. Assuming X/Y/Z, here are two options…”

---

## NFR checklist (ask early)

| Category | Questions |
|---|---|
| Scale | Concurrent users, peak RPS, data volume growth |
| Latency | p50/p99, sync vs async OK? |
| Availability | SLA %, multi-AZ enough or multi-region? |
| DR | RTO / RPO numbers and last tested DR date |
| Security | Classification, encryption, private-only? |
| Compliance | PCI, SOX, FedRAMP, GDPR residency |
| Cost | CapEx mindset vs TCO; FinOps maturity |
| People | K8s, serverless, DBA skills; on-call model |
| Integration | On-prem, SaaS, event buses already in use |

---

## RTO / RPO language (expect this)

| Strategy | Typical RTO | Typical RPO | Cost |
|---|---|---|---|
| Backup/Restore | Hours–days | Hours | Lowest |
| Pilot Light | Tens of min–hours | Minutes | Low |
| Warm Standby | Minutes | Seconds–minutes | Medium |
| Multi-site Active-Active | Near zero | Near zero / seconds | Highest |

Never propose multi-region active-active for a 50-user internal tool without challenging the requirement.

---

## Trade-off vocabulary interviewers love

- **Blast radius** — account / AZ / region / cell isolation
- **Operational burden** — who pages at 2am?
- **Time-to-value** vs **future flexibility**
- **Consistency model** — strong vs eventual (CAP)
- **Idempotency** — safe retries
- **Thundering herd / hot partition**
- **Data gravity / egress cost**

---

## Over-engineering trap (avoid)

Signs you’re failing the interview:
- Recommending EKS “because it’s industry standard” with no k8s need
- Multi-region for non-critical apps
- Kafka/MSK for a few events/day when SQS/EventBridge suffice
- Custom crypto instead of KMS
- Microservices for a 3-person app with clear bounded context as a monolith

**Recovery line:** “I’d start simpler — modular monolith / ECS — and extract services when team, scale, or release cadence justify it.”

---

## Short-question formula (30–90s)

1. Definition in one sentence
2. When you use it
3. When you don’t
4. One sharp trade-off

Example — PrivateLink:

> “PrivateLink exposes a service via ENIs in the consumer VPC so traffic stays on the AWS backbone with no IGW/NAT required. I use it for shared platform APIs and SaaS consumption across accounts. I don’t use it when VPC peering/TGW already solves private reachability cheaper. Trade-off: interface endpoints cost hourly + per-GB.”

---

## Design-question timebox (45–60 min)

| Minutes | Activity |
|---|---|
| 0–5 | Clarify NFRs; write them on the board |
| 5–15 | High-level boxes (edge → app → data → async) |
| 15–30 | Deep dive one hot path + data model |
| 30–40 | Security, HA/DR, cost |
| 40–50 | Scaling bottlenecks + alternatives |
| 50–60 | Q&A / “what would you change?” |

See architecture files in [01-architecture-design](../01-architecture-design/overview.md).
