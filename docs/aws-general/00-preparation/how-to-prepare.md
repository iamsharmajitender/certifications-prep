# How to Prepare — Senior AWS Solutions Architect

## Mindset

Interviewers assume you know services. They score **judgment**: constraints → options → recommendation → explicit trade-offs → operability.

Frame every design with the **Well-Architected pillars** and say which pillar you are optimizing and which you are sacrificing. See [well-architected-framework.md](../12-additional-topics/well-architected-framework.md).

---

## Prep order

1. Leadership Principles + 8–10 STAR stories → [behavioral-star.md](../07-leadership/behavioral-star.md)
2. Five cold whiteboards: [3-tier web](../09-whiteboard/design-3tier-web.md), [serverless API](../09-whiteboard/design-serverless-api.md), [data lake](../09-whiteboard/design-data-lake.md), [multi-region](../01-architecture-design/multi-region.md), [hybrid DX/VPN](../03-networking/hybrid-networking.md)
3. Service **choice** sheets (X vs Y) → [02-service-deep-dive](../02-service-deep-dive/overview.md)
4. Security + networking depth → [04-security](../04-security/overview.md) · [03-networking](../03-networking/overview.md)
5. Migration playbook → [migration-strategy.md](../06-migration/migration-strategy.md)
6. GenAI platform patterns → [genai-questions.md](../10-ai-genai/genai-questions.md)

---

## 2-week intensive plan

| Day | Focus |
|---|---|
| 1–2 | STAR stories + LP mapping; practice out loud |
| 3–4 | VPC, TGW, PrivateLink, DX/VPN talk tracks |
| 5–6 | IAM/Orgs/SCP, KMS, workload security script |
| 7–8 | Netflix / banking / multi-region designs |
| 9 | Event-driven + messaging deep dive |
| 10 | Cost bill investigation + migration waves |
| 11 | GenAI RAG / Bedrock platform |
| 12 | Whiteboards: Uber, payments, notifications |
| 13 | Mock: 60-min architecture + 30-min behavioral |
| 14 | Weak spots only; rest voice |

## 4-week plan

- **Week 1:** Prep frameworks + networking + security
- **Week 2:** Architecture designs + service comparisons
- **Week 3:** Migration, cost, observability, DR
- **Week 4:** Whiteboards, GenAI, customer pushback, 3 full mocks

---

## Daily drill (45–60 min)

1. One design cold start (15 min) — clarify NFRs first
2. One X-vs-Y comparison aloud (10 min)
3. One STAR story (10 min)
4. One “customer insists on X” rebuttal (10 min)

---

## Mock interview checklist

- [ ] Asked clarifying questions before drawing
- [ ] Stated RTO/RPO or asked for them
- [ ] Drew multi-AZ (not single AZ) by default
- [ ] Named security controls without prompting
- [ ] Gave a cost lever without being asked
- [ ] Compared at least one rejected alternative
- [ ] Mentions monitoring/alarms/runbooks
- [ ] Admits “I don’t know” then reasoned

---

## Five architectures you should be able to whiteboard cold

1. Multi-AZ three-tier web → [design-3tier-web.md](../09-whiteboard/design-3tier-web.md)
2. Serverless API → [design-serverless-api.md](../09-whiteboard/design-serverless-api.md)
3. Data lake → [design-data-lake.md](../09-whiteboard/design-data-lake.md)
4. Multi-region active-passive with Route53 failover → [multi-region.md](../01-architecture-design/multi-region.md)
5. Hybrid: DX + VPN backup into TGW → [hybrid-networking.md](../03-networking/hybrid-networking.md) · [direct-connect-vs-vpn.md](../03-networking/direct-connect-vs-vpn.md)

See [interview-answer-framework.md](interview-answer-framework.md) for the verbal structure.
