# Trustworthy AI

> Domain: **Trustworthy AI (10%)**. NVIDIA links a "Trustworthy AI" page in the exam materials. Know the pillars, the risks, and mitigations.

## NVIDIA's Trustworthy AI pillars

NVIDIA frames Trustworthy AI around principles such as:

- **Privacy** — protect data and comply with regulations.
- **Safety & security** — resist misuse, attacks, and harmful outputs.
- **Transparency** — make behavior understandable and documented.
- **Nondiscrimination / fairness** — avoid unfair bias.
- **Accountability** — humans remain responsible; enable oversight.

You don't need exact wording, but recognize these themes: **fairness, privacy, safety/security, transparency/explainability, accountability.**

## Key risks of generative AI

| Risk | What it is | Mitigation |
|---|---|---|
| **Hallucination** | Fluent but false/fabricated content | RAG grounding, citations, lower temperature, "say I don't know", human review |
| **Bias** | Unfair patterns from training data | Diverse/curated data, bias testing, debiasing, evaluation across groups |
| **Toxicity** | Harmful/offensive output | Content filters, guardrails, RLHF |
| **Privacy leakage** | Exposing PII / memorized training data | PII scrubbing, data governance, output filters |
| **Prompt injection / jailbreaks** | Malicious input overrides instructions | Input validation, separate instructions from data, guardrails |
| **Data poisoning** | Malicious training data corrupts model | Data provenance, filtering, validation |
| **Misinformation / misuse** | Deepfakes, spam, fraud at scale | Watermarking, usage policies, monitoring |
| **IP / copyright** | Reproducing copyrighted/training data | Licensing, filtering, provenance |

## Hallucination (the flagship GenAI risk)

- **Cause:** LLMs generate statistically likely text, not verified facts; they have no built-in truth check and a fixed knowledge cutoff.
- **Mitigations:** **RAG** (ground in retrieved sources), require citations, lower temperature, prompt the model to admit uncertainty, and use **human-in-the-loop** review for high-stakes outputs.
- RAG is the exam's default answer for **reducing hallucination / adding current facts**.

## Bias & fairness

- Bias enters via **training data** (historical/societal), sampling, labeling, and objectives.
- **Types:** selection bias, representation bias, measurement bias, confirmation bias.
- **Mitigation:** representative data, fairness metrics across demographic groups, debiasing techniques, diverse evaluation, transparency/documentation (model cards, datasheets).

## Security for LLM applications

- **Prompt injection** — treat all user/retrieved content as untrusted; never let it override system instructions; delimit data vs instructions.
- **Data leakage / PII** — filter inputs and outputs; least-privilege access to tools/data.
- **Model/output abuse** — rate limiting, monitoring, guardrails.
- **Supply chain** — verify model/data provenance (poisoning, backdoors).

## Explainability & transparency

- **Explainability** — techniques (SHAP, LIME, attention/feature attribution) help understand *why* a model produced an output; harder for giant LLMs.
- **Transparency artifacts** — **model cards** (model purpose, limits, metrics) and **datasheets** (dataset provenance, composition).
- **Human oversight / human-in-the-loop** — keep people accountable for consequential decisions.

## Governance & responsible deployment

- **Data governance** — consent, provenance, retention, compliance (GDPR, etc.).
- **Monitoring** — track drift, quality, safety incidents, and abuse in production.
- **Guardrails** (NeMo Guardrails) — enforce safety/topical/security constraints at runtime.
- **Regulation awareness** — e.g., risk-based frameworks like the EU AI Act (recognize the concept, not the details).

## Types of bias (recognize the source)

| Bias | Where it enters |
|---|---|
| **Historical/societal bias** | Real-world inequities reflected in training text |
| **Selection/sampling bias** | Training data not representative of the target population |
| **Representation bias** | Some groups under-represented in data |
| **Measurement bias** | Labels/features measured differently across groups |
| **Aggregation bias** | One model applied to groups needing different treatment |
| **Confirmation/annotator bias** | Human labelers' subjective judgments |
| **Deployment bias** | Used in a context different from what it was built for |

## Fairness notions (they can conflict)

- **Demographic parity** — outcomes independent of the protected attribute.
- **Equal opportunity** — equal true-positive rates across groups.
- **Equalized odds** — equal TPR and FPR across groups.
- **Individual fairness** — similar individuals get similar outcomes.

Mathematically you often **can't satisfy all** simultaneously — fairness requires choosing which definition matters for the context.

## Privacy risks & protections

- **Risks:** training-data **memorization** (regurgitating PII/secrets), **membership inference** (was this record in training?), leaking sensitive input data to third-party APIs.
- **Protections:** PII scrubbing/redaction, **differential privacy** (adds noise so individuals can't be identified), **federated learning** (train on-device without centralizing data), data minimization, access controls, on-prem/self-hosting for sensitive data, and compliance (GDPR, HIPAA, CCPA).

## Security threats specific to LLM apps (OWASP-style)

| Threat | Description | Mitigation |
|---|---|---|
| **Prompt injection** | Malicious input overrides instructions | Treat input as untrusted; delimit; guardrails |
| **Insecure output handling** | LLM output used unsafely (e.g., executed) | Validate/sanitize outputs; sandbox |
| **Training data poisoning** | Corrupt data implants backdoors/bias | Provenance, filtering, validation |
| **Sensitive info disclosure** | Model leaks PII/secrets | Output filtering, data governance |
| **Excessive agency** | Over-privileged tool access | Least privilege, human approval for actions |
| **Model DoS / cost abuse** | Expensive queries drain resources | Rate limits, quotas, input size caps |
| **Supply-chain risk** | Compromised models/datasets/plugins | Verify sources, scan dependencies |

## Explainability techniques

- **SHAP / LIME** — attribute a prediction to input features (feature importance).
- **Attention visualization** — inspect what tokens the model attended to (indicative, not a full explanation).
- **Saliency / integrated gradients** — gradient-based attributions.
- LLMs are largely **black boxes**; explainability is genuinely hard, which raises accountability stakes for high-risk uses.

## Transparency & accountability artifacts

- **Model cards** — intended use, performance, limitations, ethical considerations.
- **Datasheets for datasets** — provenance, composition, collection process, biases.
- **System/factsheets & audit logs** — traceability of decisions.
- **Human-in-the-loop / human oversight** — a person reviews or approves consequential outputs.

## Governance & regulation (awareness level)

- **Risk-based regulation** — e.g., the **EU AI Act** classifies systems by risk (unacceptable/high/limited/minimal) with obligations scaling by risk.
- **NIST AI Risk Management Framework** — voluntary guidance (Govern, Map, Measure, Manage).
- **Responsible AI programs** — internal review boards, impact assessments, monitoring, incident response.
- **Watermarking / provenance (e.g., C2PA)** — mark AI-generated content to combat deepfakes/misinformation.

## Environmental & societal considerations

- **Compute/energy cost** — training/serving large models has a carbon footprint; efficiency (quantization, smaller models, better hardware) helps.
- **Labor & societal impact** — automation effects, content-moderation labor, misuse potential.

## Exam signals

- **Hallucination** = confident but false output; **RAG + grounding + human review** mitigate it.
- **Bias** originates in **training data**; mitigate with representative data + fairness evaluation + transparency.
- **Prompt injection** — treat user/retrieved text as untrusted; use guardrails and separation of data/instructions.
- Trustworthy AI pillars: **fairness, privacy, safety/security, transparency/explainability, accountability.**
- **Model cards / datasheets / human-in-the-loop** support transparency and accountability.
