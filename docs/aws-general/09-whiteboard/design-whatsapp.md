# Whiteboard: Design WhatsApp

---

## Clarify

- 1:1 vs groups size limits; media; multi-device  
- E2E encryption required? (Signal-protocol style)  
- Delivery receipts, presence, last seen  

---

## High-level

| Layer | Design |
|---|---|
| Connections | Mobile → regional edge (NLB/ALB) → connection gateways (ECS) sticky by user |
| Message fan-out | For 1:1 write inbox; for large groups consider fan-out-on-write vs read |
| Storage | Messages: Cassandra-like / DynamoDB; media: S3 + CDN |
| Presence | Redis ephemeral with TTLs |
| Push | SNS / APNs / FCM when offline |
| Sync | Per-device queues; cursor-based catch-up |

```
Sender → Conn Gateway → Msg Service → (store) → recipient inbox queues
                                  └→ media service → S3
```

---

## E2E encryption note

Server stores ciphertext; key exchange client-side. Server still does routing, spam, metadata — discuss **metadata privacy** honestly.

---

## Scale issues

- Large groups fan-out cost  
- Media amplification (dedupe hashes)  
- Multi-device message replay  
- Hot celebrities / broadcast lists  

## AWS map

API edge, ECS gateways, DynamoDB, ElastiCache, S3, CloudFront, SQS for offline drain, Kinesis for analytics pipeline.

## Follow-ups

- Message ordering? Exactly-once? Search? Disappearing messages?
