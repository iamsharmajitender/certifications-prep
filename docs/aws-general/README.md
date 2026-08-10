# AWS Senior Solutions Architect — Interview Study Guide

Comprehensive prep materials for a **Senior Solutions Architect** interview. Focus is on **why**, trade-offs, and business constraints — not memorizing service definitions.

## How interviewers evaluate seniors

| Junior answer | Senior answer |
|---|---|
| "Use S3 because it's durable" | "S3 Standard 30 days → Glacier Deep Archive for compliance; accept 12h retrieval for cost" |
| Lists services | Compares options, rejects alternatives, states blast radius / cost / ops impact |
| Single "best" design | Explicit trade-offs across Well-Architected pillars |

**Prep order (recommended):**

1. [Leadership Principles + STAR](07-leadership/behavioral-star.md)
2. [System design / architecture](01-architecture-design/overview.md)
3. [Service choice trade-offs](02-service-deep-dive/overview.md)
4. [Security](04-security/overview.md) + [Networking](03-networking/overview.md)
5. [Migration](06-migration/migration-strategy.md)
6. [AI / GenAI on AWS](10-ai-genai/genai-questions.md)

Start here: [How to prepare](00-preparation/how-to-prepare.md) · [Answer framework](00-preparation/interview-answer-framework.md)

---

## Contents

### 00 — Preparation
| File | Summary |
|---|---|
| [how-to-prepare.md](00-preparation/how-to-prepare.md) | 2- and 4-week plans, mock checklist |
| [interview-answer-framework.md](00-preparation/interview-answer-framework.md) | Clarify → options → recommend → trade-offs |

### 01 — Architecture design (45–60 min)
| File | Summary |
|---|---|
| [design-netflix.md](01-architecture-design/design-netflix.md) | Streaming platform on AWS |
| [enterprise-banking.md](01-architecture-design/enterprise-banking.md) | Regulated multi-account bank platform |
| [multi-region.md](01-architecture-design/multi-region.md) | Active-Active / Passive, DR patterns |
| [event-driven.md](01-architecture-design/event-driven.md) | EventBridge, SQS, SNS, SF, MSK |
| [ai-platform.md](01-architecture-design/ai-platform.md) | Bedrock / SageMaker enterprise AI |

### 02 — Service deep dive (choose X over Y)
| File | Summary |
|---|---|
| [ecs-vs-eks.md](02-service-deep-dive/ecs-vs-eks.md) | Containers orchestration choice |
| [aurora-vs-rds.md](02-service-deep-dive/aurora-vs-rds.md) | Aurora value vs RDS |
| [lambda-vs-ecs.md](02-service-deep-dive/lambda-vs-ecs.md) | Serverless vs containers |
| [dynamodb-vs-aurora.md](02-service-deep-dive/dynamodb-vs-aurora.md) | NoSQL vs relational |
| [api-gateway-vs-alb.md](02-service-deep-dive/api-gateway-vs-alb.md) | API edge vs LB |
| [eventbridge-vs-sns-vs-sqs.md](02-service-deep-dive/eventbridge-vs-sns-vs-sqs.md) | Messaging primitive choice |

### 03 — Networking
| File | Summary |
|---|---|
| [vpc-fundamentals.md](03-networking/vpc-fundamentals.md) | VPC walkthrough for interviews |
| [security-groups-vs-nacl.md](03-networking/security-groups-vs-nacl.md) | Stateful vs stateless firewalls |
| [privatelink.md](03-networking/privatelink.md) | Private connectivity patterns |
| [transit-gateway.md](03-networking/transit-gateway.md) | Hub-spoke vs peering |
| [direct-connect-vs-vpn.md](03-networking/direct-connect-vs-vpn.md) | Hybrid connectivity trade-offs |
| [hybrid-networking.md](03-networking/hybrid-networking.md) | Large enterprise hybrid |

### 04 — Security
| File | Summary |
|---|---|
| [securing-workloads.md](04-security/securing-workloads.md) | Defense-in-depth talk track |
| [zero-trust.md](04-security/zero-trust.md) | Zero Trust on AWS |
| [cross-account-iam.md](04-security/cross-account-iam.md) | Cross-account patterns |
| [encryption.md](04-security/encryption.md) | At rest / in transit |

### 05 — Cost
| File | Summary |
|---|---|
| [cost-optimization.md](05-cost-optimization/cost-optimization.md) | Bill doubled — investigation + fix |

### 06 — Migration
| File | Summary |
|---|---|
| [migration-strategy.md](06-migration/migration-strategy.md) | 500–1000 app migrations, 7 Rs |

### 07 — Leadership (behavioral)
| File | Summary |
|---|---|
| [behavioral-star.md](07-leadership/behavioral-star.md) | LP mapping + STAR story templates |

### 08 — Customer-facing
| File | Summary |
|---|---|
| [customer-scenarios.md](08-customer-facing/customer-scenarios.md) | Pushback, over-buy, GenAI urgency |

### 09 — Whiteboard designs
| File | Summary |
|---|---|
| [design-3tier-web.md](09-whiteboard/design-3tier-web.md) | Multi-AZ 3-tier web (cold starter) |
| [design-serverless-api.md](09-whiteboard/design-serverless-api.md) | API GW → Lambda → DynamoDB |
| [design-data-lake.md](09-whiteboard/design-data-lake.md) | S3 + Glue + Lake Formation |
| [design-uber.md](09-whiteboard/design-uber.md) | Ride matching / geo |
| [design-whatsapp.md](09-whiteboard/design-whatsapp.md) | Messaging at scale |
| [design-slack.md](09-whiteboard/design-slack.md) | Collab / search / presence |
| [design-airbnb.md](09-whiteboard/design-airbnb.md) | Marketplace / inventory |
| [design-iot.md](09-whiteboard/design-iot.md) | Device fleets |
| [design-payment.md](09-whiteboard/design-payment.md) | Payments / PCI / ledger |
| [design-global-notification.md](09-whiteboard/design-global-notification.md) | Millions of notifications/day |

### 10 — AI / GenAI
| File | Summary |
|---|---|
| [genai-questions.md](10-ai-genai/genai-questions.md) | RAG, Bedrock, guardrails, eval |

### 11 — Scenario-based (background fit)
| File | Summary |
|---|---|
| [enterprise-scenarios.md](11-scenario-based/enterprise-scenarios.md) | Bank LZ, 3-year migration, AI platform, latency debug |

### 12 — Additional topics (from common 2025–26 interview lists)
| File | Summary |
|---|---|
| [well-architected-framework.md](12-additional-topics/well-architected-framework.md) | Pillars as decision lens |
| [high-availability-dr.md](12-additional-topics/high-availability-dr.md) | HA + DR strategies |
| [observability.md](12-additional-topics/observability.md) | Metrics, traces, SLOs |
| [storage-selection.md](12-additional-topics/storage-selection.md) | S3 / EBS / EFS / FSx |
| [compute-selection.md](12-additional-topics/compute-selection.md) | Quick compute decision tree |
| [load-balancing.md](12-additional-topics/load-balancing.md) | ALB / NLB / GWLB |
| [shared-responsibility-iam-orgs.md](12-additional-topics/shared-responsibility-iam-orgs.md) | Shared model + Orgs basics |
| [cap-consistency-patterns.md](12-additional-topics/cap-consistency-patterns.md) | CAP, sagas, outbox |
| [data-migration-transfer.md](12-additional-topics/data-migration-transfer.md) | Transfer mechanics |
| [surprise-cost-gotchas.md](12-additional-topics/surprise-cost-gotchas.md) | Hidden bill drivers |

---

## Golden rules for the interview

1. **Clarify NFRs first** — RTO/RPO, users, latency, compliance, budget, team skills.
2. **Always present 2–3 options**, then recommend one.
3. **Name the trade-off** you are consciously accepting.
4. **Map to business impact** — risk, time-to-market, TCO, operability.
5. **Don't over-engineer** small/internal apps (multi-region is expensive).
