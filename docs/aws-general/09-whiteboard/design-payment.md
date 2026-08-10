# Whiteboard: Design a Payment Platform

---

## Clarify

- Card present/not; PSP vs issuer; PCI scope  
- Throughput TPS; idempotency; multi-currency  
- Ledger requirements (double-entry)?  

---

## Principles

1. **Idempotency keys** on charge APIs  
2. **Minimize PCI scope** — tokenize; use hosted fields / Stripe-like patterns  
3. **Immutable ledger** append-only  
4. **Exactly-once money movement** via careful state machines (at-least-once + ledger uniqueness)  
5. **Reconciliation** jobs against bank files  

---

## Architecture

```
Merchant API → API GW (mTLS) → Payment Orchestrator (ECS)
        → Token service (PrivateLink)
        → Ledger service (Aurora)  [double-entry entries]
        → Connector workers (SQS) → banks/PSP
        → Fraud service (sync + async)
        → Notifications / webhooks (signed)
```

| Concern | Approach |
|---|---|
| HA | Multi-AZ; often warm multi-region for critical; cell design |
| Consistency | Ledger unique constraints; saga with compensations |
| Security | Dedicated PCI account, HSM/KMS, WAF, no PAN in logs |
| Audit | CloudTrail + app audit immutable S3 Object Lock |

---

## State machine (payment)

`created → authorized → captured → settled` (+ `void/refund` branches)

Step Functions optional for visibility in regulated orgs.

## Follow-ups

- Chargebacks? Partial capture? Crypto? Real-time payments rails?

**Related:** [enterprise-banking.md](../01-architecture-design/enterprise-banking.md)
