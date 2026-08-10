# DynamoDB vs Aurora

**Question:** When NoSQL vs relational on AWS?

---

## One-sentence

**DynamoDB** — managed key-value/document store for known access patterns at massive scale.  
**Aurora** — relational SQL for joins, ad-hoc query, strong relational integrity.

---

## Comparison

| Dimension | DynamoDB | Aurora |
|---|---|---|
| Access patterns | Must be designed up front (PK/SK, GSIs) | Flexible SQL |
| Scale | Virtually unlimited with correct keys | Vertical + read replicas; practical ceilings |
| Latency | Single-digit ms at scale | Low ms but more variable under load |
| Joins | Application-side / denormalize | Native |
| Transactions | Limited ACID (TransactWrite items) | Full SQL transactions |
| Consistency | Eventually by default; strong get optional | Strong (single primary) |
| Schema | Flexible attributes | Relational schema + migrations |
| Ops | Serverless options (on-demand) | Instances or Serverless v2 |
| Analytics | Poor fit alone — export to lake/warehouse | Better for OLTP reporting; still not a warehouse |
| Multi-region | Global Tables | Global Database (writer primary) |

---

## Choose DynamoDB when

- Hot key-value workloads (sessions, user profile, feature flags, shopping cart)  
- Extreme scale / unpredictable spikes (on-demand)  
- Access patterns are clear and stable  
- Serverless-first architecture with Lambda  

## Choose Aurora when

- Complex relationships, reporting-style queries in app path  
- Need joins, rich constraints, stored procedures (careful), mature SQL ecosystem  
- Transaction boundaries across many entities  
- Team is relational-strong; timeline forbids single-table redesign  

## Hybrid (senior answer)

> “Catalog and billing relationships in Aurora; high-scale user activity / sessions / notifications state in DynamoDB. Sync via streams/events if needed.”

---

## Design traps

| Trap | Fix |
|---|---|
| DynamoDB with no access pattern analysis | Model PK/SK first; write sample queries |
| Hot partition (one PK) | Shard keys; write sharding |
| “We’ll just scan” | Scans don’t scale — redesign |
| Aurora as analytics warehouse | Use Redshift/Athena on exported data |
| Forcing microservices each with Aurora | Cost/ops explosion — shared DB only with clear governance or rethink |

---

## Consistency talking point

- DynamoDB strongly consistent reads cost more and still aren’t multi-region strong the same way  
- Global Tables = **last-writer-wins** unless app versioning  
- Aurora Global secondary = read lag; promote for writer failover  

**See:** [cap-consistency-patterns.md](../12-additional-topics/cap-consistency-patterns.md)

---

## Interview answer (60–90s)

> “I’d pick the store from **access patterns**. If the app is key lookups and well-known queries at huge scale, DynamoDB with single-table or carefully designed tables. If the domain is relational with joins and multi-row transactions — Aurora. Many large systems are hybrid. I never put DynamoDB in without working through partition keys and failure modes like hot keys.”

**See also:** [aurora-vs-rds.md](aurora-vs-rds.md)
