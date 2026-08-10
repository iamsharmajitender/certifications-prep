# Cross-Account IAM

---

## Core patterns

### 1) AssumeRole (most common)

```
Account A (CI/CD or user)  --sts:AssumeRole-->  Role in Account B (workload)
```

Trust policy on B’s role allows A’s principal; conditions recommended.

### 2) Resource-based policies

S3, KMS, Secrets Manager, EventBridge, Lambda, SQS, etc. grant cross-account access **directly on the resource**. Often combined with IAM identity policies.

### 3) AWS Organizations

Same-org shortcuts (`aws:PrincipalOrgID`), SCPs as ceilings, Controll Tower baselines.

---

## Trust policy essentials

| Condition | Why |
|---|---|
| `sts:ExternalId` | Confused deputy protection for third parties |
| `aws:PrincipalOrgID` | Only your org |
| `aws:SourceAccount` / ARN conditions | Tight coupling |
| MFA / `aws:MultiFactorAuthPresent` | Humans |

---

## Permission boundaries & ABAC

- **Permission boundary:** max permissions a developer role can ever grant/have — platform safety  
- **ABAC:** tag-based (`ec2:ResourceTag/Project = ${aws:PrincipalTag/Project}`) for scale  

---

## Pipeline deploy pattern

```
DevTools Account → Assume deploy-role in Workload Account → CloudFormation/Terraform
```

Least privilege deploy roles per environment; separate plan vs apply if mature.

---

## Interview answer (45–60s)

> “Cross-account access should use IAM roles with least privilege trust policies — Prefer AssumeRole over static keys. For data planes I use resource policies with org ID conditions. ExternalId for third-party access avoids confused deputy. SCPs set org-wide ceilings; permission boundaries protect federated builders. Tags enable ABAC at scale.”

**See:** [shared-responsibility-iam-orgs.md](../12-additional-topics/shared-responsibility-iam-orgs.md)
