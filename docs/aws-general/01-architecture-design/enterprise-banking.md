# Design an Enterprise Banking Application on AWS

**Interview type:** Security- and governance-heavy architecture (45–60 min)  
**Goal:** Multi-account landing zone, strong isolation, encryption, network centralization, detect/respond — not just an app diagram.

---

## Clarify first

| Topic | Ask |
|---|---|
| Regulators | PCI-DSS, SOC2, ISO27001, local banking regs, data residency |
| Workloads | Core banking, digital channels, payments, analytics, GenAI? |
| Connectivity | On-prem core / mainframe? Latency to data centers? |
| Identity | Workforce IdP (Okta/Azure AD), customers (Cognito / partner) |
| Ops model | Central platform team vs federated squads |

---

## Multi-account strategy (say this early)

**Accounts isolate blast radius.** Typical OU layout:

```
Root
├── Security OU          → Log Archive, Security Tooling, Audit
├── Infrastructure OU    → Network Hub, Shared Services, CI/CD
├── Sandbox OU
├── Workloads OU
│     ├── Prod / NonProd
│     └── by domain (Payments, Channels, Risk)
└── Suspended / Quarantine
```

| Control | Service |
|---|---|
| Account vending + baselines | Control Tower (+ AFT / CfCT) |
| Preventive guardrails | SCPs (deny leave org, deny disable CloudTrail, region deny) |
| Detective | Config, Security Hub, GuardDuty, Inspector |
| Identity | IAM Identity Center (SSO), permission sets, ABAC tags |
| Network hub | Transit Gateway / Cloud WAN + inspection VPC |
| Private service access | PrivateLink / VPC endpoints |
| Secrets / keys | Secrets Manager, KMS CMKs (per-account or central with grants) |
| Audit | CloudTrail org trail → Log Archive (Object Lock) |

---

## Application architecture (digital banking channel example)

```
Internet → CloudFront/WAF/Shield → ALB (public DMZ account or ingress)
         → App mesh / ECS-EKS in private subnets (Workload account)
         → Aurora (Multi-AZ) / DynamoDB
         → On-prem core via DX + TGW (no direct internet DB paths)
```

Patterns:
- **Cell / bounded context** accounts for payments vs CRM
- **No long-lived credentials** — IRSA / task roles
- **Double encryption** for card data if PCI in scope (application + KMS)
- **Immutable audit** — CloudTrail + application event ledger

---

## Networking story

1. Ingress only via controlled edge (WAF, Shield)
2. East-west via TGW with **segmented route tables** (prod ≠ sandbox)
3. **Inspection VPC** with Network Firewall / GWLB appliances (optional but common in banks)
4. **PrivateLink** for shared platform APIs (token service, KYC)
5. **Direct Connect** primary + Site-to-Site VPN backup
6. Central egress (NAT / proxy) with logging — deny app accounts open egress via SCP where possible

**See:** [transit-gateway.md](../03-networking/transit-gateway.md) · [hybrid-networking.md](../03-networking/hybrid-networking.md)

---

## Security controls checklist (verbal “layers”)

| Layer | Controls |
|---|---|
| Org | SCPs, Control Tower, CloudTrail org trail |
| Identity | SSO, MFA, least privilege, permission boundaries |
| Network | Private subnets, SG microsegmentation, PrivateLink, no public RDS |
| Data | KMS CMKs, Secrets Manager, Macie, tokenization for PAN |
| App | WAF, Shield, Parameter Store/Secrets, signed JWTs |
| Detect | GuardDuty, Security Hub, Inspector, Config rules |
| Respond | EventBridge → SecOps runbooks; quarantine OU |

**Full script:** [securing-workloads.md](../04-security/securing-workloads.md)

---

## Compliance talking points

- Evidence automation: Config conformance packs, Security Hub standards
- Separation of duties: Security Tooling account vs workload deploy roles
- Change management: IaC only (CodePipeline / Terraform), SCPs block console risk paths
- Data residency: region SCPs; S3 RCPs / bucket policies

---

## Common follow-ups

**“Why not one big account?”**  
Blast radius, blast billing, different trust boundaries, easier SCPs, clearer ownership.

**“How do apps get secrets?”**  
Task/instance role → Secrets Manager; rotation; no secrets in images/env in plaintext.

**“How cross-account deploy?”**  
Pipeline account assumes deploy role in workload account with ExternalId / MFA-ish conditions; least privilege.

**See:** [cross-account-iam.md](../04-security/cross-account-iam.md)

---

## Cost note (banks still care)

- Centralize NAT carefully (or PrivateLink to cut NAT)
- Separate nonprod scaling policies
- Savings Plans for steady cores; Spot only where risk-accepted (never for payments latency path without design)

---

## 45-min talk track

1. Compliance & blast radius → multi-account  
2. Landing zone controls (CT, SCP, logging)  
3. Network hub + hybrid to core banking  
4. One channel app deep dive (ECS + Aurora)  
5. Encryption, audit, detect/respond  
6. DR region strategy (often warm standby for critical)
