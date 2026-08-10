# Migration Strategy — 500 to 1,000 Applications

---

## Clarify

- Timeline / regulatory freeze windows  
- Current estate (DC ages, mainframe?, COTS vs custom)  
- Success metrics (exit DC date, cost, resilience)  
- Skills & partner model  

---

## Approach phases (say in order)

| Phase | What you do |
|---|---|
| **1. Discovery** | Inventory apps, deps, traffic, databases (ADS / Migration Hub / CMDB / agents) |
| **2. Assessment** | 7 Rs decisioning, TCO, risk, complexity scoring |
| **3. Prioritization** | Business value × ease; dependency waves |
| **4. Landing Zone** | Multi-account, network, IAM, logging before bulk moves |
| **5. Pilot** | 3–5 representative apps; prove patterns + runbooks |
| **6. Migration waves** | Factory: move, cutover, hypercare |
| **7. Validation** | Functional, performance, security, DR tests |
| **8. Optimization** | Rightsize, modernize, shut down old |

> Landing zone **before** mass migration — classic senior point.

---

## 7 Rs

| R | Meaning | Example |
|---|---|---|
| Rehost | Lift-and-shift | MGN to EC2 |
| Replatform | Lift-tinker | EC2→RDS, WAS→Tomcat on ECS |
| Repurchase | Move to SaaS | On-prem CRM → Salesforce |
| Refactor | Re-architect | Monolith → microservices/serverless |
| Retire | Turn off | Duplicate/unused |
| Retain | Stay for now | Mainframe hard dependency |
| Relocate | Hypervisor-level (e.g., VMware Cloud on AWS) | Bulk VM move |

---

## Key services

| Need | Service |
|---|---|
| Server replication / cutover | **Application Migration Service (MGN)** |
| Database migrate / CDC | **DMS** (+ SCT for conversions) |
| File/object sync | **DataSync** |
| Petabyte offline | **Snowball** / Snow family |
| SFTP/legacy transfer | Transfer Family |
| Orchestration visibility | Migration Hub |

**Mechanics detail:** [data-migration-transfer.md](../12-additional-topics/data-migration-transfer.md)

---

## 1,000 apps / 3 years framing

- Year 0–0.5: LZ, factory, pilots, retire easy wins  
- Year 0.5–2: wave industrialize (mostly rehost/replatform)  
- Year 2–3: harden, refactor high-value, exit remaining  

Wave size based on dependency graphs — **don’t migrate an app before its identity/DB dependencies**.

---

## Modernize vs lift-and-shift

| Lift-and-shift | Modernize |
|---|---|
| Faster exit | Better TCO/agility long-term |
| Risk of “expensive DC in cloud” | More delivery risk |
| Good when deadline-hard | Good when product roadmap aligns |

Often: **rehost now, modernize later** for debt-heavy estates — with a funded optimization phase (or bill shock).

---

## Failure modes

- No landing zone / networking ready  
- Underestimated data gravity & cutover  
- Treating COTS like custom refactor  
- No hypercare / rollback plan  
- Ignoring licensing (Windows/Oracle)  

---

## Interview closer

> “Discovery → 7R assessment → landing zone → pilot → waves → optimize. I’d use MGN for servers, DMS for DBs, DataSync/Snow for bulk data. Pace is dependency-driven over three years with measurable exit criteria per wave.”

**Scenario write-up:** [enterprise-scenarios.md](../11-scenario-based/enterprise-scenarios.md)
