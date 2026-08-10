# Whiteboard: Global Notification Service

**Scale cue:** millions to billions of messages/day, multi-channel.

---

## Clarify

- Channels: email, SMS, push, in-app, WhatsApp  
- Latency SLA (otp vs marketing)  
- Preference / quiet hours / locale templates  
- Deduping & rate limits per user  

---

## Architecture

```
Producers → API / EventBridge
          → Validation & Preference Service
          → Router
               ├─ high-pri OTP queue (SQS FIFO per user/phone)
               ├─ email queue → SES
               ├─ SMS queue → SNS / Pinpoint / provider
               └─ push queue → Pinpoint / SNS platform apps
          → Delivery receipts → status store (DynamoDB)
          → Analytics Firehose → S3
```

| Component | Why |
|---|---|
| EventBridge | Multi-producer enterprise bus |
| SQS | Buffer + DLQ per channel |
| SES / Pinpoint / SNS | Channel delivery |
| DynamoDB | Preferences, delivery status, idempotency |
| Templates | S3 + versioned templates; localization |

---

## Hard requirements

- **Idempotency** so retries don’t triple-SMS  
- **Per-user rate limits** (token bucket in Redis)  
- **Priority lanes** — OTP never stuck behind marketing blast  
- **Provider failover** for SMS  
- **Suppressions** (bounces, unsubscribes)  

## Cost

SMS dominates; batch marketing carefully; prefer push/email when possible.

## Follow-ups

- Global sending domains / IP reputation?  
- Render PII safely in templates?  

**Related:** [event-driven.md](../01-architecture-design/event-driven.md)
