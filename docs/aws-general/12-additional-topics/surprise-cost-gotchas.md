# Surprise Cost Gotchas

Complements [cost-optimization.md](../05-cost-optimization/cost-optimization.md).

| Gotcha | Why it bites |
|---|---|
| **NAT Gateway** hours + per-GB | Each AZ NAT; heavy S3 without gateway endpoint |
| **Cross-AZ data transfer** | Chatty microservices / LB nodes |
| **Cross-region transfer** | CRR, multi-region apps, Global Tables + app chatter |
| **Idle Application Load Balancers** | Hourly even with no traffic |
| **Public IPv4** | Per-address charges |
| **Unused EBS / old snapshots** | Orphan volumes after EC2 terminate |
| **CloudWatch Logs** long retention + high ingest | Especially container debug logs |
| **Interface VPC endpoints** everywhere | Hourly × AZ × account sprawl |
| **Aurora I/O / storage** growth | No lifecycle mindset |
| **Idle Classic / unused EIPs** | Small but accumulates |
| **Bedrock / AI tokens** | Unbounded prompts in prod |
| **MSK broker + storage** | Oversized clusters |

## Quick mitigations

Gateway endpoints for S3/DynamoDB · consolidate endpoints · delete idle LBs · lifecycle policies · schedule nonprod · anomaly detection budgets.
