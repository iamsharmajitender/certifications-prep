# Storage Selection

---

## S3 storage class decision tree

| Pattern | Class |
|---|---|
| Hot frequent | Standard |
| Unknown / mixed | Intelligent-Tiering |
| Infrequent ~30d+ | Standard-IA |
| Noncritical single-AZ OK | One Zone-IA |
| Archive ms retrieve | Glacier Instant Retrieval |
| Archive hours OK | Glacier Flexible Retrieval |
| Compliance deep archive | Glacier Deep Archive |

Also: versioning, **Object Lock** (WORM) for ransomware/compliance, Block Public Access always.

### CRR vs SRR

| CRR | SRR |
|---|---|
| DR / geo / residency copies | Same-region aggregation, log sync |

---

## Block / file

| Service | Use |
|---|---|
| **EBS** | Disk for single instance / DB volume (gp3 default) |
| **EFS** | Shared NFS multi-AZ for many instances |
| **FSx** | Windows, Lustre HPC, NetApp ONTAP, OpenZFS |

---

## Interview answer

Match **access frequency, shared mount need, and performance** — don’t put shared content on EBS or big videos on EBS when S3+CDN fits.
