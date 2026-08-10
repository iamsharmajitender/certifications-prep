# Zero Trust Architecture on AWS

---

## One-sentence

**Zero Trust** means never trust by network location alone — continuously authenticate and authorize **identity + device + context**, grant **least privilege**, and microsegment paths so a breached node can’t freely roam.

---

## Pillars on AWS

| Zero Trust idea | AWS approaches |
|---|---|
| Strong identity | IAM Identity Center, MFA, short-lived creds, Cognito for customers |
| Least privilege | Tight IAM, permission boundaries, SCPs, ABAC |
| Microsegmentation | Security Groups per tier, PrivateLink, no flat “corp VLAN” assumption |
| Encrypt everywhere | TLS, mTLS where needed, KMS |
| Continuous verification | Session/policy evaluation, GuardDuty findings → revoke/quarantine |
| Assume breach | Account isolation, immutable logs, detection |

---

## Anti-pattern Zero Trust kills

> “They’re on the VPN / in the VPC so they’re trusted.”

Replace with: identity-aware access to apps (AWS Verified Access / private apps with strong IdP), SG-level app auth, and service-to-service auth (IAM roles, mesh mTLS if used).

---

## Patterns to mention

- **PrivateLink** for service access without broad network adjacency  
- **No standing admin** — JIT elevation via Identity Center / PAM  
- **Resource policies** + IAM conditions (`aws:SourceVpce`, `aws:PrincipalOrgID`)  
- **Verified Access** (if asked about replacing VPN for user-to-app)  

---

## Interview answer (60s)

> “Zero Trust on AWS starts with identity as the primary control plane, not IP ranges. Short-lived roles, MFA, microsegmented Security Groups, private service endpoints, encryption in transit, and continuous detection with GuardDuty. Network location can be a signal but never the only allow rule. Account isolation limits blast radius when — not if — something is compromised.”

**See:** [cross-account-iam.md](cross-account-iam.md) · [privatelink.md](../03-networking/privatelink.md)
