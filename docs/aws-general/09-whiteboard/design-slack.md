# Whiteboard: Design Slack

---

## Clarify

- Seats, message retention, search SLA, integrations  
- Threads, reactions, DMs, Huddles (AV out of scope?)  

---

## Domains

| Domain | Notes |
|---|---|
| Channels / membership | Aurora or DynamoDB; authZ every read |
| Message write path | Append-only store; WS fan-out to connected clients |
| Search | OpenSearch async index |
| Files | S3 + virus scan + CloudFront |
| Notifications | Preferences service; quiet hours; SQS/SNS |
| Presence / typing | Redis |
| Apps / webhooks | EventBridge-like delivery with retries + signing |

---

## Path

```
Client WS → Gateway → Message Service → durable log/DB
                                  ├→ fanout to connected
                                  ├→ indexer queue
                                  └→ notification queue
```

## Hard parts

- AuthZ at channel level at high QPS (cache membership)  
- Search freshness vs cost  
- Fan-out to thousands in a channel (use consistent hashing / topic shards)  

## AWS map

ALB/API GW (HTTP) + ECS WS tier, DynamoDB/Aurora, OpenSearch, ElastiCache, S3, SQS, EventBridge for integrations.

## Follow-ups

- Compliance export / eDiscovery? Multi-workspace isolation?
