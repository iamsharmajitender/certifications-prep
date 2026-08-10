# ECS vs EKS

**Question:** When would you choose each?

---

## One-sentence positions

| Service | Position |
|---|---|
| **ECS** | AWS-native container orchestrator — simplest path to run containers well on AWS |
| **EKS** | Managed Kubernetes control plane — when you need the k8s ecosystem or portability |

Both support **Fargate** (serverless tasks/pods) and **EC2** capacity.

---

## Comparison

| Dimension | ECS | EKS |
|---|---|---|
| Learning curve | Low–medium | High (k8s concepts, YAML, controllers) |
| Ops burden | Lower (AWS opinionated) | Higher (cluster upgrades, addons, networking CNI) |
| Portability | AWS-centric | High (k8s API elsewhere) |
| Ecosystem | AWS integrations first-class | Huge: Helm, operators, service mesh options |
| Multi-tenancy | Good enough with accounts/tasks | Strong patterns (namespaces, NetworkPolicy) |
| Cost | No control plane fee | Control plane ~$/hr per cluster + worker costs |
| Scaling | Service auto scaling, capacity providers | HPA/VPA/Cluster Autoscaler / Karpenter |
| Networking | AWS VPC mode familiar | AWS VPC CNI + optional policies — more knobs |
| Windows / GPU | Supported with caveats | Strong ecosystem for GPUs |
| Compliance storytelling | Simpler surface | More components to secure |

---

## Choose ECS when

- Team is AWS-centric; no existing k8s investment  
- Want fastest path to production containers  
- Mostly AWS services (ALB, IAM roles for tasks, CloudWatch)  
- Avoid paying/managing k8s control plane complexity  
- Fargate fits (stateless APIs, workers)

## Choose EKS when

- Already standardized on Kubernetes (skills, Helm charts, GitOps)  
- Need portability across cloud/on-prem (or customer mandate)  
- Require k8s-specific tooling (certain meshes, operators, CRDs)  
- Complex multi-tenant platform with namespace isolation expectations  
- Hiring market / platform strategy is “Kubernetes everywhere”

## Choose neither first?

- **Lambda** for spiky event-driven small units of work  
- **App Runner** / Elastic Beanstalk for very simple web apps  

---

## Fargate vs EC2 (applies to both)

| | Fargate | EC2 capacity |
|---|---|---|
| Ops | No nodes | Patch, binpack, AMIs |
| Cost | Premium at steady high utilization | Often cheaper at scale |
| Flexibility | Limits on privileges/devices | GPUs, host volumes, daemons |
| Default | New stateless services | Specialized / cost-optimized fleets |

---

## Interview answer (60–90s)

> “I’d default to **ECS with Fargate** for AWS-first product teams — less cognitive load, excellent IAM/ALB integration, no control-plane fee. I’d pick **EKS** if the customer already has a k8s platform, needs multi-cloud portability, or depends on operators you can’t easily replace. Cost isn’t only $/hour — it’s engineer hours for upgrades, networking, and security tooling. Fargate on either side until utilization or GPU needs push to EC2.”

---

## Traps to avoid

- “EKS because Netflix/Uber use k8s” without skill/requirements fit  
- Ignoring control plane + addon cost/ops for many small EKS clusters (prefer shared platform clusters carefully, or ECS)  
- Claiming ECS can’t do advanced networking — it can; EKS flexibility is broader, not magic  

**See also:** [lambda-vs-ecs.md](lambda-vs-ecs.md) · [compute-selection.md](../12-additional-topics/compute-selection.md)
