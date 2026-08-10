# Data Migration & Transfer Mechanics

**Full migration program:** [migration-strategy.md](../06-migration/migration-strategy.md)

---

## Pick transport by size & pipe

| Situation | Tool |
|---|---|
| Online filesystem/object sync | **DataSync** |
| DB full + CDC | **DMS** |
| Server lift | **MGN** |
| Huge offline / limited bandwidth | **Snowball** |
| Accelerate global uploads to S3 | **S3 Transfer Acceleration** |
| SFTP ecosystems | Transfer Family |

Rough rule: if network copy time exceeds business window → Snow or parallel pipes.

---

## DMS notes

- Full load + CDC for low downtime  
- Watch LOBs, unsupported types — **SCT** for engine conversion  
- Validate with row counts / checksums  

## DataSync notes

- Agent vs agentless patterns  
- Bandwidth throttling windows  
- Metadata preservation options  

## Interview tip

Always mention **cutover plan**, **rollback**, and **rehearsal** — tools alone don’t migrate.
