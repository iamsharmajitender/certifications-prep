# Leadership Principles + STAR Behavioral Prep

AWS interviews weight **Leadership Principles (LPs)** heavily — even for SA roles. Prepare **8–10 versatile STAR stories**.

---

## STAR format

| Letter | Content |
|---|---|
| **S**ituation | Context, stakes, constraints (1–2 sentences) |
| **T**ask | Your responsibility |
| **A**ction | What **you** did (majority of answer) |
| **R**esult | Measurable outcome + learning |

Aim **2–3 minutes** per story. Avoid “we” without your role.

---

## LP → SA interview mapping

| Principle | What they probe |
|---|---|
| Customer Obsession | Prioritize user/business outcomes over tech preference |
| Ownership | End-to-end accountability beyond ticket scope |
| Bias for Action | Move with 70% info; reversible decisions |
| Dive Deep | Metrics, root cause, not hand-wavy architecture |
| Earn Trust | Transparent trade-offs; admit mistakes |
| Think Big | Multi-year platform vision without ignoring today |
| Insist on Highest Standards | Security, reliability bars — not “ship junk” |
| Deliver Results | Deadlines, migration waves, measurable impact |
| Learn & Be Curious | New tech (GenAI) ramped quickly |
| Have Backbone; Disagree & Commit | Disagree with leadership then commit |
| Hire & Develop / Frugality / others | As applicable |

---

## Question bank + story outlines

Adapt these outlines to your real experience (banking / cloud / AI).

### 1) Disagreed with leadership — *Have Backbone; Disagree & Commit*
- **S:** Leadership pushed multi-region for internal app  
- **T:** Advise architecture without career-limiting conflict  
- **A:** Quantified cost/RTO; offered warm-standby alternative; risk register  
- **R:** Accepted single-region multi-AZ; saved $X; documented revisit triggers  

### 2) Influenced without authority — *Earn Trust / Ownership*
- **S:** Two squads blocked on event contract  
- **T:** Unblock delivery without formal report line  
- **A:** Facilitated ADR; prototype on EventBridge; exec one-pager  
- **R:** Contract adopted; on-time launch  

### 3) Handled conflict — *Earn Trust*
- **S:** Security vs delivery conflict on PrivateLink timeline  
- **T:** Reach commit-ready plan  
- **A:** Risk tiers; temp tightly scoped exception with expiry; automation path  
- **R:** Shipped with compensating controls; exception closed in 30 days  

### 4) Failed — *Earn Trust / Learn*
- **S:** Cutover with underestimated DMS lag  
- **T:** Recover + own narrative  
- **A:** Freeze writes; extended sync; blameless RCA; added rehearsal gate  
- **R:** Successful second cutover; new checklist prevented repeats  

### 5) Difficult decision — *Dive Deep / Deliver Results*
- **S:** ECS vs EKS platform bet  
- **T:** Choose knowing 3-year cost of reverse  
- **A:** Skills matrix, TCO, pilot both; decision record  
- **R:** ECS chosen; time-to-first-service cut in half  

### 6) Improved architecture — *Insist on Highest Standards*
- **S:** Intermittent latency at peak  
- **T:** Stabilize  
- **A:** Traced hot partition / cross-AZ chatter; redesigned keys + cache  
- **R:** p99 −40%; incident rate drop  

### 7) Ambiguity — *Bias for Action*
- **S:** Vague “need GenAI” mandate  
- **T:** Create actionable plan  
- **A:** Use-case triage; risk tiers; 2-week spike on Bedrock RAG  
- **R:** Approved pilot with guardrails; avoided unbounded spend  

### 8) Difficult customer — *Customer Obsession*
- **S:** Customer insisted everything on Kubernetes  
- **T:** Guide to fit-for-purpose without alienating  
- **A:** Requirements workshop; showed TCO/skills gap; offered EKS for platform team apps only  
- **R:** Hybrid decision; customer NPS/trust improved  

### 9) Simplified something complex — *Frugality / Dive Deep*
- **S:** 12-step deploy; frequent failures  
- **T:** Simplify  
- **A:** Consolidated pipelines; standardized golden paths  
- **R:** Lead time −60%; change fail rate down  

### 10) Delivered under pressure — *Deliver Results*
- **S:** Regulator deadline / DC exit  
- **T:** Land wave on time  
- **A:** War room; ruthless scope cut; parallel workstreams  
- **R:** Soft deadline hit; hard deadline with buffer  

### 11) Learned tech quickly — *Learn & Be Curious*
- **S:** Bedrock ask with no prior GenAI platform  
- **T:** Credible design in 2 weeks  
- **A:** Built spike; threat model; cost model; brown-bag  
- **R:** Adopted as reference architecture  

---

## Prep checklist

- [ ] 8–10 stories written in STAR bullets  
- [ ] Each maps to ≥2 LPs  
- [ ] Numbers ready (%, $, latency, time)  
- [ ] One genuine failure story polished  
- [ ] Practice aloud; cut rambling Situation  
- [ ] Backup stories for security, cost, migration, GenAI  

---

## Behavioral + technical combo tip

When they ask “Tell me about an architecture you designed,” still use STAR and include **rejected alternatives** and **pillar trade-offs**.
