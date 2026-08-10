# Well-Architected Framework (Interview Lens)

Six pillars — use as a **decision system**, not a checklist.

| Pillar | Optimizes | Often trades against |
|---|---|---|
| Operational Excellence | Safe change, runbooks | Ad-hoc speed |
| Security | Blast radius, confidentiality | Agility (if over-gated) |
| Reliability | HA, DR | Cost, complexity |
| Performance Efficiency | Latency, throughput | Cost, simplicity |
| Cost Optimization | Spend efficiency | Peak headroom |
| Sustainability | Resource efficiency | Sometimes raw perf |

---

## How to use in interviews

After proposing a design:

> “This optimizes Reliability and Security for a bank; we accept higher Cost via Multi-AZ Aurora and duplicated observability. If FinOps capped budget, I’d challenge multi-region and keep multi-AZ.”

## Senior differentiator

Name **which pillar you are sacrificing** deliberately. Juniors only list best practices.

## Review habit

WA Tool / Lens (Serverless, SaaS, ML) for structured risk questions — mention if asked how you’d run architecture reviews.
