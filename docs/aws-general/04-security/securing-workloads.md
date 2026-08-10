# How Would You Secure a Workload?

**Goal:** Layered defense talk track — identity → network → data → app edge → detect/respond.

---

## Interview script (2–3 min)

> “I’d start with **account isolation** and **least privilege identity**, then **network microsegmentation**, then **encryption and secrets**, then **edge protections**, and finally **continuous detection**. Controls are preventive and detective — SCPs and IAM prevent; GuardDuty/Security Hub detect.”

---

## Layered controls

| Layer | Controls |
|---|---|
| **Org / account** | Organizations, Control Tower, **SCPs**, separate Log Archive / Security Tooling |
| **Identity** | IAM Identity Center, MFA, roles not users, permission boundaries, ABAC tags |
| **Network** | Private subnets, SG references, no public DBs, PrivateLink/endpoints, TGW segments |
| **Data** | **KMS** CMKs, encryption by default, S3 Block Public Access, Macie |
| **Secrets** | **Secrets Manager** / SSM Parameter Store (SecureString); rotation |
| **Edge** | **WAF**, **Shield** (Standard/Advanced), CloudFront, tight SG on ALB |
| **Compute posture** | **Inspector**, patched AMIs/images, CIS baselines |
| **Detect** | **GuardDuty**, **Security Hub**, Config rules, CloudTrail org trail |
| **Respond** | EventBridge → ticketing/SOAR; quarantine OU; IR runbooks |

---

## Minimum verbal checklist (don’t forget)

1. CloudTrail (org), Config, GuardDuty on  
2. No long-lived access keys  
3. Encryption at rest + TLS in transit  
4. Public access blocked on data stores  
5. WAF on internet-facing HTTP  
6. Centralized logging immutable  

---

## Shared Responsibility reminder

You secure **in** the cloud (config, identity, data). AWS secures **of** the cloud. Line shifts with managed services (Lambda smaller OS burden than EC2).

**See:** [shared-responsibility-iam-orgs.md](../12-additional-topics/shared-responsibility-iam-orgs.md)

---

## Follow-ups

- How enforce region restrictions? → SCP  
- How stop someone disabling GuardDuty? → SCP + Security tooling account delegated admin  
- PCI card data? → tokenization, reduced PCI scope, dedicated accounts  

**See:** [encryption.md](encryption.md) · [zero-trust.md](zero-trust.md) · [enterprise-banking.md](../01-architecture-design/enterprise-banking.md)
