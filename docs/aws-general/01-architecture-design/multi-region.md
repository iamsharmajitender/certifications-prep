# Design a Multi-Region Application

**Goal:** Show you know **when** multi-region is justified, the four DR patterns, data replication choices, and failover mechanics — not just “add another region.”

**Related:** [high-availability-dr.md](../12-additional-topics/high-availability-dr.md)

---

## Clarify first

| Question | Why it matters |
|---|---|
| RTO / RPO numbers? | Drives pilot vs warm vs active-active |
| Hard residency (data must stay in country)? | May forbid active-active or replication |
| Traffic geographic split? | Latency routing vs failover only |
| Stateful writes — single writer OK? | Aurora Global vs conflict resolution |
| Budget / team maturity? | Multi-region ≈ 2× infra + complexity |

**Senior move:** Push back if RTO is “minutes” but budget assumes backup-only.

---

## Active-Passive vs Active-Active

| Mode | Behavior | Pros | Cons |
|---|---|---|---|
| **Active-Passive** | One region serves traffic; standby scaled down/up | Simpler consistency; lower idle cost (pilot/warm) | Failover time; capacity risk on DR |
| **Active-Active** | Both regions serve | Lowest RTO; geo latency | Conflict resolution; sticky data; cost |

### Active-Passive subtypes

| Pattern | Idle capacity | RTO | RPO |
|---|---|---|---|
| Backup/Restore | None | High | High |
| Pilot Light | Core data + minimal | Medium | Low–Med |
| Warm Standby | Scaled-down full stack | Low | Low |

---

## Traffic routing — Route 53

| Policy | Use |
|---|---|
| Failover | Active-passive with health checks |
| Latency | Active-active nearest region |
| Geolocation / Geoproximity | Licensing, residency, soft sticky |
| Weighted | Canaries / gradual shift |

Always mention: **health checks** on regional endpoints; DNS TTL trade-off (low TTL = faster failover + more DNS load).

For apps with sticky sessions: prefer **externalized state** (DynamoDB/Redis) so DNS flip is safe.

---

## Data layer choices

| Data need | Service pattern |
|---|---|
| Relational, single writer preferred | **Aurora Global Database** (primary writer + read replicas in secondary; promote on failover) |
| Key-value active-active | **DynamoDB Global Tables** (last-writer-wins unless app designs better) |
| Objects / media | **S3 CRR** (+ RTC if needed) |
| Cache | Regional Redis; don’t actively replicate session cache unless required |
| Events | Region-local buses; bridge via EventBridge cross-region or dual publish |

### Consistency traps (say out loud)

- Aurora Global: secondary is **read-only** until promote; replication lag exists
- Global Tables: **eventual**; design idempotent writes and conflict strategy
- S3 CRR: async; delete markers & versioning must be understood
- “Multi-region Redis active-active” is rarely free — prefer regional + sticky routing or DynamoDB

---

## Reference architectures

### Warm standby (common senior default for enterprise)

```
Primary Region                     DR Region
─────────────                     ─────────
Route53 Failover (primary)  →     Route53 Failover (secondary)
ALB + ECS (100%)                  ALB + ECS (scaled ~10–50%)
Aurora Global writer              Aurora Global reader → promote
S3 + CRR ─────────────────────→   S3 replica
DynamoDB GT (if needed) ←──────→  DynamoDB GT
```

### Active-active (latency)

```
Users → Route53 latency
        ├─ Region A APIs + local reads
        └─ Region B APIs + local reads
Writes: pinned to primary Aurora OR cell-based shards OR DynamoDB GT for user partitions
```

---

## When NOT to go multi-region

- Internal tool, low criticality, RTO hours OK  
- Team cannot run game-day failover  
- Data has hard single-region residency  
- Cost sensitivity exceeds risk of regional event  

Prefer **multi-AZ** first (covers most failures). Multi-region addresses **region-level** disasters and geo latency.

---

## Interview talk track (10–12 min)

1. Capture RTO/RPO  
2. Recommend pattern with cost  
3. Draw traffic (Route 53) + app statelessness  
4. Pick data replication tech per store  
5. Failover runbook: DNS, promote DB, scale out, validate  
6. Game days / Chaos — “untested DR doesn’t count”

---

## Follow-ups

- How handle in-flight writes during failover?  
- Sticky websocket users?  
- Regulatory: primary EU, analytics US?  
- Cost of Aurora Global vs snapshot restore?
