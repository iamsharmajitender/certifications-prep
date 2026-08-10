# Whiteboard: Data Lake on AWS

Cold starter: land raw data in S3, catalog with Glue, govern with Lake Formation, query with Athena / Redshift.

---

## Clarify

- Sources (batch DB dumps, CDC, SaaS, logs, IoT)? Volume / growth  
- Consumers (analysts, ML, apps)? Latency (hours vs minutes vs near-real-time)  
- Governance: PII, column/row security, audit  
- Formats today vs target (CSV → Parquet)?  

---

## High-level

```
Sources → Ingest (DMS / Kinesis Firehose / S3 put / Transfer)
       → S3 raw (bronze) → Glue ETL → S3 curated (silver/gold)  [Parquet/Iceberg]
       → Glue Data Catalog + Lake Formation permissions
       → Athena / Redshift Spectrum / EMR / SageMaker
```

| Layer | Building blocks |
|---|---|
| Landing | S3 (versioning, Object Lock if compliance), prefixes by source/date |
| Ingest | DMS (CDC), Kinesis Data Firehose, Glue crawlers, AppFlow |
| Transform | Glue jobs / Spark; optional dbt on Redshift |
| Catalog | Glue Catalog; schema evolution strategy |
| Govern | Lake Formation LF-TBAC / named resources; IAM; KMS CMKs |
| Serve | Athena, Redshift, QuickSight, EMR, Bedrock Knowledge Bases |

---

## Defaults to say out loud

1. **Medallion layout**: raw → cleaned → business aggregates; never overwrite raw  
2. Columnar + partitioned (date, tenant) — cost and scan reduction  
3. Separate **accounts** or buckets for prod analytics vs producers when regulated  
4. Encryption CMK + bucket policies; block public access  
5. Cost: Athena bytes scanned, Glue DPU-hours, S3 storage tiers + lifecycle  

## Trade-offs

| Choice | Trade-off |
|---|---|
| Athena vs Redshift | Serverless ad-hoc vs concurrent BI / complex warehouse |
| Iceberg/Hudi vs plain Parquet | ACID/time-travel vs simpler ops |
| Lake Formation vs pure IAM | Fine-grained share vs operational complexity |
| Batch DMS vs streaming | Simplicity vs fresher data |

## Follow-ups

- Cross-account data sharing? GDPR deletes (Object Lock vs soft-delete tables)? Streaming lakehouse (MSK → Flink → Iceberg)?

**Related:** [data-migration-transfer.md](../12-additional-topics/data-migration-transfer.md) · [storage-selection.md](../12-additional-topics/storage-selection.md) · [ai-platform.md](../01-architecture-design/ai-platform.md)
