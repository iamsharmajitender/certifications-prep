# Customer-Facing Scenario Answers

Framework for every pushback:

```
Clarify real requirement → Options with trade-offs → Recommendation → Revisit triggers
```

Tone: partner, not gatekeeper. Never mock the customer’s request.

---

## 1) Customer insists on Kubernetes. Agree?

**Clarify:** Portability need? Existing charts/skills? Multi-cloud mandate? Timeline?

| Option | When |
|---|---|
| EKS | Real k8s estate / skills / operators required |
| ECS | AWS-first, speed, lower ops |
| Neither | Lambda/App Runner may fit |

**Recommend:** Don’t agree by default. “If you need Kubernetes ecosystem or already run it, EKS. If the goal is containers quickly on AWS, ECS/Fargate often delivers sooner with less toil.”

**Revisit:** Hiring k8s platform team; multi-cloud date set.

---

## 2) Multi-region for a small internal app?

**Clarify:** RTO/RPO? Region outage tolerance? Users geo-distributed? Budget?

**Recommend:** Usually **no**. Multi-AZ + backups (+ maybe pilot light) suffices. Multi-region doubles cost/complexity for little benefit.

**Agree if:** Hard regulatory HA, brand-critical, or real geo latency with data design readiness.

---

## 3) Customer refuses to modernize (lift only forever)

**Clarify:** Exit deadline? Skills? Pain today (scale, deploy, cost)?

**Approach:**
1. Respect deadline — **rehost** can be correct wave-1  
2. Show “DC-in-cloud” cost projections after 12 months  
3. Propose **funded optimization backlog** (RDS, containers, events) tied to KPIs  
4. Start with 1–2 high-pain apps as showcase  

Never force refactor into critical path of DC exit without capacity.

---

## 4) CEO wants GenAI immediately

**Clarify:** Which workflow? What decision is aided? Risk if wrong answer?

**Response script:**
> “We can start in two weeks — but with a narrow pilot, measured success, and guardrails. Unscoped GenAI becomes a cost and compliance problem. I’ll bring three use-case candidates ranked by value × risk, a Bedrock RAG spike plan, and a security checklist.”

Ship: pilot ≠ production for high-risk advice domains.

---

## 5) More pushback scenarios

### “We must avoid cloud lock-in”
- Acknowledge; ask which portability matters (k8s, SQL, open formats)  
- Prefer open engines (Postgres), containers, IaC  
- Remind lock-in exists on-prem too; optimize for exit cost of *data*  

### “Everything must be air-gapped / no SaaS”
- Hybrid patterns; Outposts / on-prem connectors if real  
- PrivateLink endpoints; VPC-only  

### “Lift every COTS as-is including Oracle RAS nightmare”
- License assessment early; consider Repurchase; bring partner specialized SKUs  

### “Security team blocks all change”
- Risk tiers; compensating controls; time-boxed exceptions; automate evidence  

### Over-engineering from enthusiastic architect
- Bring back NFRs; “what’s the cheapest design that meets RTO X?”  

---

## Senior phrase bank

- “Help me understand the outcome you’re optimizing for…”  
- “Here are two options and what each optimizes…”  
- “I’d recommend X because… We should revisit if Y happens…”  
- “I’ll disagree and commit if you still want Z after seeing the numbers.”
