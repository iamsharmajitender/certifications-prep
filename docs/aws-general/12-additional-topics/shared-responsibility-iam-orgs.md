# Shared Responsibility, Organizations & Landing Zone Basics

**App-level bank design:** [enterprise-banking.md](../01-architecture-design/enterprise-banking.md)

---

## Shared Responsibility

| | AWS | Customer |
|---|---|---|
| Always | Facilities, hardware, global backbone | Data classification, identity, encryption choices |
| EC2-heavy | Hypervisor | Guest OS patch, SG, app |
| Lambda | Runtime hosts | Code, IAM, configs |
| RDS | Engine host patching (managed) | Schema, users, encryption settings, network |

Line moves toward AWS as services become more managed.

---

## Organizations & SCPs

- Hierarchy: Root → OUs → Accounts  
- **SCP = permission ceiling** (cannot grant)  
- Consolidated billing  

## Control Tower / Landing Zone

Automated multi-account baseline: logging, auditing, identity, guardrails, Account Factory.  
Use when > few accounts. Customize with AFT/CfCT.

## Interview Q: Why multi-account?

Blast radius, different security postures, billing clarity, simpler SCP targeting, blast-radius of credentials.
