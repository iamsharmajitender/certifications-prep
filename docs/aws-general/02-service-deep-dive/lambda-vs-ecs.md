# Lambda vs ECS

**Question:** When functions vs containers?

---

## Decision summary

| Choose | When |
|---|---|
| **Lambda** | Event-driven, spiky, short units of work, minimal ops |
| **ECS** (often Fargate) | Long-running services, steady traffic, custom runtimes/sidecars, fewer constraints |

---

## Comparison

| Dimension | Lambda | ECS |
|---|---|---|
| Mental model | Function / event handler | Long-lived service or job |
| Scaling | Per-request automatic | Service auto scaling / tasks |
| Max runtime | 15 minutes | Unlimited |
| Cold starts | Yes (mitigate with provisioned concurrency / SnapStart) | Warm tasks; scale-from-zero lag different shape |
| Packaging | Zip/container image (limits apply) | Container image native |
| Networking | VPC adds ENI cold-start cost historically; still design carefully | Natural VPC citizens |
| Cost model | Per invocation + GB-s (great for idle) | Per vCPU/RAM-hour (great for steady high util) |
| Stateful protocols | Awkward (use API GW WS, or don’t) | Fine (HTTP servers, workers) |
| Ops | Near zero servers | Task defs, deploys, capacity |
| GPUs / special devices | No | Possible (EC2 capacity) |
| Compliance surface | Smaller patch surface | Larger (base images) |

---

## Cold starts

Causes: new execution environment, large package, JVM, VPC init.  
Mitigations: smaller deps, faster runtimes, **provisioned concurrency**, **SnapStart** (Java), keep logic out of VPC when possible, ARM (Graviton) where supported.

## Execution time & long jobs

> “If work may exceed 15 minutes or is a permanent worker loop, I won’t force Lambda — use ECS/Batch/Step Functions with activities, or chunk into multiple Lambda steps.”

Step Functions + Lambda is a valid “long workflow” pattern without a always-on ECS service.

---

## Cost intuition

- **Low traffic / spiky:** Lambda usually wins  
- **High sustained RPS with warm compute:** ECS/Fargate or even EC2 often cheaper  
- Don’t forget: API Gateway + Lambda costs at very high RPS vs ALB + ECS  

**See:** [api-gateway-vs-alb.md](api-gateway-vs-alb.md)

---

## Good hybrid

- ECS for core API  
- Lambda for async offload (image process, webhooks, S3 events)  
- EventBridge/SQS between them  

---

## Interview answer (60s)

> “Lambda for asynchronous, bursty, short-lived work with minimal operations — with eyes open to cold starts and the 15-minute limit. ECS when I need a steady HTTP service, custom process model, sidecars, or long-running workers. I compare cost at expected utilization: idle-heavy favors Lambda; hot steady APIs often favor Fargate behind an ALB. Provisioned concurrency is a cost knob when p99 latency is contractual.”

**See also:** [ecs-vs-eks.md](ecs-vs-eks.md) · [compute-selection.md](../12-additional-topics/compute-selection.md)
