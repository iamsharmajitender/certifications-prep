# Encryption at Rest and in Transit

---

## At rest

| Service examples | Mechanism |
|---|---|
| S3 | SSE-S3, SSE-KMS, SSE-C; prefer KMS for auditable CMKs |
| EBS / RDS / Aurora / DynamoDB | KMS encryption flags |
| Secrets | Secrets Manager (KMS) |
| Disk on EC2 | Encrypted EBS; never rely on instance store for sensitive |

### KMS concepts to say

- **CMK / key policies** + grants  
- **Envelope encryption** (DEK encrypts data; KMS encrypts DEK)  
- CloudTrail logs key usage (who decrypted what)  
- Separate keys per env/domain for blast radius  

### S3 flavors

| SSE-S3 | SSE-KMS | SSE-C |
|---|---|---|
| Simple, AWS-managed | CMK audit & control | Customer supplies key each request (ops heavy) |

---

## In transit

| Hop | Control |
|---|---|
| User → CloudFront/ALB | TLS 1.2+; ACM certs |
| ALB → app | TLS if needed (often VPC private HTTP + SG — know policy) |
| App → DB | Require SSL in engine parameters |
| App → AWS APIs | HTTPS/TLS; PrivateLink optional |
| Hybrid | IPsec VPN; MACsec on DX where required |

Terminate TLS at edge carefully — understand whether payload is re-encrypted to origin (CloudFront policies).

---

## CloudHSM when?

Regulatory need for **dedicated HSM** / single-tenant; FIPS use cases; custom PKCS#11. Most apps: **KMS** is enough; KMS can use CloudHSM custom key store if required.

---

## Client-side encryption

Encrypt before putting to S3 when providers must not see plaintext — higher app complexity. Use only when threat model demands.

---

## Interview answer (45s)

> “Encrypt at rest with KMS CMKs and envelope encryption for auditability; enforce S3 Block Public Access and TLS-only bucket policies. In transit, TLS to the edge and between sensitive tiers; hybrid via VPN/MACsec. I choose CloudHSM only when compliance demands dedicated HSMs — otherwise KMS.”

**See:** [securing-workloads.md](securing-workloads.md)
