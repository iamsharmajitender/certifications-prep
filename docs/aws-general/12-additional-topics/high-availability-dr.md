# High Availability & Disaster Recovery

**Related multi-region design:** [multi-region.md](../01-architecture-design/multi-region.md)

---

## Multi-AZ fault tolerance (default)

- Run compute across ≥2 AZs  
- Multi-AZ DB / Aurora storage spanning 3 AZs  
- ALB across AZs; NAT per AZ  
- Stateless apps; externalize session  

Covers disk/host/AZ failure — **not** full region loss.

---

## DR strategies

| Strategy | RTO | RPO | Cost |
|---|---|---|---|
| Backup & Restore | Hours–days | Hours | $ |
| Pilot Light | Tens of min–hours | Minutes | $$ |
| Warm Standby | Minutes | Seconds–minutes | $$$ |
| Multi-site Active/Active | ≈0–seconds | ≈0–seconds | $$$$ |

Pick from **business** RTO/RPO, not engineering preference.

---

## Zero-downtime deployments

| Pattern | Notes |
|---|---|
| Rolling | Simple; mixed versions briefly |
| Blue/Green | Two environments; instant switch; CodeDeploy |
| Canary | % traffic shift; automatic rollback |

Pair with health checks, DB backward-compatible migrations, feature flags.

---

## Interview reminder

Untested DR is fiction — mention **game days** and restore tests.
