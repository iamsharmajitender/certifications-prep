# Aurora vs RDS

**Question:** Why Aurora? When stay on RDS?

---

## One-sentence

**RDS** = managed traditional engines (MySQL, PostgreSQL, MariaDB, Oracle, SQL Server).  
**Aurora** = AWS-built MySQL/PostgreSQL-compatible engine with a **distributed storage layer**, built for cloud HA and throughput.

---

## Storage architecture (say this — interview gold)

Classic RDS: compute + storage more tightly coupled (EBS-backed).  
Aurora: **compute detached from storage**. Storage is a distributed volume replicated **6 ways across 3 AZs**. Quorum-based writes; surviving AZ loss without restoring from backup in many cases.

Implications:
- Faster crash recovery  
- Storage auto-grows (billing for used space)  
- Replicas share same storage (cheap/fast replica creation vs binlog replicas)

---

## Comparison

| Dimension | RDS | Aurora |
|---|---|---|
| Compatibility | Broad engines incl. Oracle/SQL Server | MySQL & PostgreSQL compatible only |
| Performance | Good (tune instance/IOPS) | Often higher throughput (AWS claims ~5× MySQL / ~3× PG) |
| Replicas | Async read replicas (binlog/WAL) | Up to 15 Aurora Replicas sharing storage |
| Failover | Multi-AZ standby (engine dependent) | Typically faster failover to replica |
| Storage | Provisioned sizing mindset (varies) | Auto-scaling distributed storage |
| Global | Read replicas cross-region | **Aurora Global Database** first-class |
| Serverless | Limited (Aurora Serverless is the story) | **Aurora Serverless v2** strong fit for variable load |
| Price | Often lower for small steady DBs | Premium — pay for value (HA/perf) |
| Features | Engine-native (e.g., Oracle options) | Aurora-specific: backtrack (MySQL), cloning, parallel query (use cases) |

---

## Why Aurora? (structured answer)

1. **HA storage design** — 6 copies / 3 AZs  
2. **Replica scale-out** for read-heavy apps without full storage copy cost semantics  
3. **Faster failover** vs many classic Multi-AZ setups  
4. **Global Database** for low-lag cross-region readers + promote  
5. **Cloning / Backtrack** accelerate ops and recovery use cases  
6. **Serverless v2** for spiky enterprise workloads

## When stay on RDS?

- Need **Oracle / SQL Server** (license-included or BYOL stories)  
- Small DB where Aurora cost doesn’t pay back  
- Feature must be 100% engine-vanilla and team rejects Aurora differences  
- Simple Multi-AZ Postgres is enough and FinOps pressure is high  

---

## Multi-AZ vs Read replicas (don’t confuse)

| | Purpose |
|---|---|
| Multi-AZ / Aurora HA | **Durability & failover** — not “extra read capacity” by default |
| Read replicas / Aurora Replicas | **Read scaling** |

Senior answer uses both patterns correctly.

---

## Pricing traps

- Aurora storage + I/O (depending on config) can surprise  
- Unused always-on clusters → Serverless v2 or stop nonprod  
- Global Database and many replicas amplify cost  

---

## Interview answer (60s)

> “For production MySQL/Postgres I’d usually choose **Aurora** because of the separated storage architecture — six-way replication across three AZs, fast replica scaling, and Global Database for DR. I’d choose **RDS** for Oracle/SQL Server, or small databases where Aurora’s premium isn’t justified. I’d still design Multi-AZ mindset, put apps on readers for read scale, and use Serverless v2 when load is bursty.”

**See also:** [dynamodb-vs-aurora.md](dynamodb-vs-aurora.md) · [multi-region.md](../01-architecture-design/multi-region.md)
