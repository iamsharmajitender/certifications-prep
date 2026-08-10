# Design an AI / GenAI Platform on AWS

**Goal:** Enterprise platform — not a demo chatbot. Cover access control, RAG, guardrails, observability, cost, and Bedrock vs SageMaker.

**Q&A deep dive:** [genai-questions.md](../10-ai-genai/genai-questions.md)

---

## Clarify first

| Question | Why |
|---|---|
| Use cases? | Chat, summarization, agents, image, code — different controls |
| Data classification? | Determines RAG isolation & logging |
| Latency / throughput? | On-demand vs provisioned throughput |
| Custom model training needed? | Bedrock vs SageMaker split |
| Human review? | HITL workflows for regulated answers |
| Residency / “no training on our data”? | Bedrock contractual + architecture claims |

---

## Reference architecture

```
Users / Apps
    │
    ▼
AI Gateway (API GW + Lambda/ECS)  ← authZ, quotas, prompt templates, audit
    │
    ├── Guardrails (Bedrock Guardrails / custom filters)
    │
    ├── RAG path
    │     Knowledge Bases / custom retriever
    │     Vector store (OpenSearch Serverless / Aurora pgvector / other)
    │     Embeddings (Bedrock Titan / cohere)
    │
    ├── Foundation models (Amazon Bedrock Invoke / Converse)
    │
    └── Optional: SageMaker endpoints (custom or fine-tuned models)

Supporting:
  S3 (corpus) · KMS · CloudWatch/X-Ray · Langfuse-style tracing · Step Functions for agents
  Secrets Manager · IAM Identity Center · VPC endpoints (PrivateLink to Bedrock)
```

| Capability | AWS |
|---|---|
| Managed FMs | **Bedrock** |
| Custom train/host | **SageMaker** |
| Managed RAG | Bedrock **Knowledge Bases** |
| Vector | OpenSearch Serverless, Aurora PostgreSQL pgvector, third-party |
| Policy filters | Bedrock **Guardrails** |
| Orchestration | Agents for Bedrock, Step Functions, app code |
| Edge access | API Gateway, WAF, Cognito / JWT |

---

## Bedrock vs SageMaker (one crisp paragraph)

> **Bedrock** when we want API access to FMs (and light customization) with minimal infra — RAG, chat, summarization. **SageMaker** when we own training loops, exotic frameworks, custom serving, or classical ML. Many enterprises use **both**: Bedrock for GenAI UX, SageMaker for proprietary risk models.

---

## Secure enterprise patterns (say these)

1. **Separate Generative AI account** from app accounts (SRA-style); apps call cross-account  
2. **VPC interface endpoints** to Bedrock — no public egress for prompts  
3. **Customer content not used to train** base models (state Bedrock data protection posture)  
4. **Prompt + response logging** to immutable store with redaction (Macie / custom PII filters)  
5. **Guardrails**: topic deny lists, PII redact, grounding checks where available  
6. **Least privilege** model invocation roles per application  
7. **KMS** encrypt corpus + vector store  

---

## RAG design talking points

- Chunking strategy, metadata filters, access-controlled retrieval (doc ACLs)
- Same embedding model for index + query
- Citation / return source chunks to reduce hallucinations
- Evaluate retrieval (recall@k) separately from generation quality

### Prevent hallucinations

- Ground answers in retrieved docs; refuse if low similarity  
- Lower temperature for factual domains  
- Guardrails + “answer only from context” system prompts  
- Human review for high-risk (medical/legal/finance advice)  

---

## Cost controls

- Cache frequent prompts/embeddings (ElastiCache)  
- Smaller models for classification/routing; large models for hard tasks  
- Batch inference for offline  
- Quotas per team at AI gateway  
- Monitor tokens in / tokens out (FinOps dashboards)  

---

## Observability & evaluation

- Trace: prompt version, model ID, latency, token counts, retrieval hits  
- Offline eval sets + human eval (Bedrock model evaluation / Ground Truth)  
- Online: thumbs feedback, jailbreak detection alarms  

---

## 45-min talk track

1. Use cases + risk tiering  
2. Platform gateway + multi-account  
3. RAG pipeline on Knowledge Bases  
4. Guardrails + private networking  
5. Eval + cost + when SageMaker enters  

---

## Follow-ups

- Agent calling internal APIs safely? (tool IAM, allowlists)  
- Prompt injection defenses?  
- Fine-tuning vs RAG for policy documents? (usually RAG first)
