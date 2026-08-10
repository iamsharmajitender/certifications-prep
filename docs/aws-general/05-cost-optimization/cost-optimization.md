# Cost Optimization — “Bill Doubled” Playbook

---

## Interview structure (don’t jump to RIs)

```
1. Confirm timing & scope (which account/service/region?)
2. Visibility — Cost Explorer, CUR, Budgets, anomaly detection
3. Find top movers (compute, data transfer, NAT, storage, AI tokens)
4. Quick wins (idle delete, schedules, rightsizing)
5. Structural (SP/RI/Spot/Graviton/architecture)
6. Governance (tags, showback, guardrails)
```

---

## Diagnostic tools

| Tool | Use |
|---|---|
| Cost Explorer | Trends, group by service/account/tag |
| Cost and Usage Report (CUR) | Line-item truth in S3 + Athena |
| Cost Anomaly Detection | Spike alerts |
| Budgets | Threshold actions |
| Compute Optimizer | Rightsizing EC2/ASG/Lambda/EBS |
| Trusted Advisor / Well-Architected | Idle checks / best practices |
| CloudWatch | Correlate usage ≠ spend bugs |

---

## Common doubling culprits

| Culprit | Why |
|---|---|
| Data transfer / NAT Gateway | Cross-AZ, internet egress, endpoint gaps |
| Idle load balancers / unmanaged IPs | Hourly charges accumulate |
| Overprovisioned RDS/Aurora | Multi-AZ + oversized + unused replicas |
| Forgotten environments | Always-on nonprod |
| S3 & snapshots growth | No lifecycle |
| CloudWatch logs retention | Ingest + storage |
| AI/Bedrock tokens | Unbounded prompts |
| Spot interruption replacement storms | Rare but possible |

**Deep list:** [surprise-cost-gotchas.md](../12-additional-topics/surprise-cost-gotchas.md)

---

## Levers (expected list)

| Lever | Notes |
|---|---|
| **Rightsizing** | Compute Optimizer + metrics |
| **Savings Plans / RIs** | Steady baseline only |
| **Spot** | Fault-tolerant / batch / scale tier |
| **Graviton** | Often 20%+ better price/perf |
| **S3 lifecycle / Intelligent-Tiering** | Age data down |
| **CloudFront caching** | Cut origin egress |
| **Scheduling** | Stop nonprod nights/weekends |
| **Architecture** | Gateway endpoints, fewer cross-AZ chats |
| **Serverless where idle** | Don’t pay for idle apps |

---

## Sample 2-minute answer

> “First I’d verify scope with Cost Explorer and CUR — which service and account moved. Typical surprises are NAT/data transfer, idle LBs, oversized DBs, and nonprod left on. Immediate actions: delete idle, schedule nonprod, rightsize with Compute Optimizer. Then buy Savings Plans against a steady baseline, move appropriate workloads to Spot/Graviton, lifecycle S3, and put CloudFront in front of heavy egress. Finally tagging and anomaly budgets so we don’t rediscover this next quarter.”

**See:** [cost-optimization related architecture notes in Netflix design](../01-architecture-design/design-netflix.md)
