# AI / GenAI Interview Q&A

**Architecture design companion:** [ai-platform.md](../01-architecture-design/ai-platform.md)

---

## Explain RAG (Retrieval-Augmented Generation)

**Answer:** RAG retrieves relevant documents from a private knowledge base and passes them as context to an LLM so answers are grounded in enterprise data without retraining the foundation model.

Flow: query → embed → vector search ( + filters) → build prompt with chunks → model generate → return answer + citations.

**When:** Policies, knowledge bases, product docs change often. Prefer RAG before fine-tuning for factual enterprise Q&A.

---

## Bedrock vs SageMaker — when?

| Use Bedrock | Use SageMaker |
|---|---|
| Consume FMs via API quickly | Train / host custom models |
| Managed RAG (Knowledge Bases), Agents, Guardrails | Full MLOps, custom containers, specialized classic ML |
| Minimal infra for GenAI apps | Fine-grained training loops, exotic frameworks |
| Enterprise chat/summarize/extract | Domain models (fraud, risk scoring) needing custom training |

Hybrid is common: Bedrock for GenAI UX; SageMaker for proprietary predictive models.

---

## Secure enterprise GenAI platform

Talk track:
1. Multi-account (GenAI account separate)  
2. AI gateway (authZ, quotas, audit)  
3. VPC endpoints to Bedrock  
4. KMS-encrypted corpus + vector store  
5. Guardrails + PII redaction  
6. Logging with retention & redaction  
7. Human review for high-risk tiers  

State Bedrock posture: customer content not used to train base FMs (verify current docs in interview context).

---

## Prevent hallucinations

- Retrieve then generate; **refuse** if retrieval weak  
- “Answer only from context”; ask for citations  
- Lower temperature for factual tasks  
- Tool/SQL execution for numbers instead of freeform math  
- Guardrails + grounded response checks  
- HITL for regulated advice  

---

## Evaluate LLM responses

| Type | How |
|---|---|
| Offline | Golden sets; rubric scoring; Bedrock model evaluation; human eval |
| Online | User feedback, escalation rate, deflection rate |
| Retrieval | Recall@k, MRR separate from generation quality |
| Safety | Jailbreak / toxicity red-team suites |

Never claim “accuracy” without a defined metric.

---

## What is an AI gateway?

Central data-plane/control-plane in front of models:

- AuthN/Z and tenancy  
- Prompt templates / versioning  
- Routing (small vs large model)  
- Rate limits & budgets  
- Observability (tokens, latency)  
- Policy enforcement (guardrails)  

Implement with API Gateway + Lambda/ECS, or service mesh-style sidecar patterns.

---

## Prompt guardrails

**Bedrock Guardrails:** filters for topics, PII deny/redact, content policies, denied words; apply consistently across models.

Also: system prompts, output schemas (JSON mode), allowlisted tools for agents, input size limits.

---

## Protect sensitive data

- Classify data before indexing; exclude secrets  
- Redact PII pre-embed and pre-log  
- Private networking (PrivateLink)  
- Encryption KMS; tight IAM on `bedrock:InvokeModel`  
- No shadow IT keys; centralized gateway  
- Mentions of Macie for discovery in S3 corpora  

---

## Agents

LLM plans tool calls → executes APIs with **scoped IAM** → observes → loops with caps on steps. Secure with tool allowlists, timeouts, human approval for side-effecting actions.

## Cost control

Cache embeddings; route easy queries to cheaper models; batch offline; token budgets per team; monitor.

## Responsible AI

Risk tiers, transparency, human oversight, abuse monitoring, clear user disclosure when interacting with AI.
