# Alignment

> Domain: **Trustworthy AI (10%)**. NVIDIA lists "alignment" as an explicit topic. Small slice, but easy points if you know the vocabulary.

## What alignment means

**Alignment** = making a model's behavior match human intentions and values — helpful, harmless, and honest (the "**HHH**" framing). A base LLM just predicts likely tokens; it isn't inherently helpful or safe. Alignment closes that gap.

The problem it addresses: a raw pretrained model may produce toxic, biased, untruthful, or unhelpful output because it optimizes next-token likelihood, not human preference.

## How models are aligned

| Method | Idea |
|---|---|
| **Supervised fine-tuning (SFT)** | Train on high-quality demonstrations of desired behavior |
| **RLHF** | Reward model from human preference rankings + RL (PPO) to optimize it |
| **RLAIF** | Same, but AI generates the preference feedback |
| **DPO** | Optimize directly on preference pairs; no separate reward model or RL |
| **Constitutional AI** | Model critiques/revises its own outputs against a set of principles ("constitution") |

**RLHF pipeline (recap):** SFT → train reward model on human rankings → PPO optimize the LLM against the reward model (with KL penalty to avoid drifting too far). See [Training & fine-tuning](../03-experimentation/training-finetuning.md).

## Guardrails

Runtime controls that constrain what a model can accept or produce:

- **Input guardrails** — block/flag disallowed or malicious prompts (e.g., prompt injection, jailbreaks).
- **Output guardrails** — filter toxic, unsafe, off-topic, or PII-leaking responses.
- **Topical rails** — keep the assistant on-scope.
- **Retrieval/grounding rails** — ensure answers stay tied to provided sources.

**NVIDIA NeMo Guardrails** is the product to recognize: an open-source toolkit to add programmable guardrails (safety, topical, security) around LLM apps.

## Instruction following & refusal

- **Instruction tuning** teaches the model to follow instructions and formats.
- A well-aligned model should **refuse** harmful/disallowed requests gracefully and avoid confidently answering when it shouldn't.
- **System prompts** encode behavioral rules and are a first-line alignment/guardrail lever.

## Alignment challenges & failure modes

- **Jailbreaks / prompt injection** — crafted inputs that bypass safety instructions.
- **Reward hacking** — model games the reward signal without truly satisfying intent.
- **Over-refusal** — being so cautious it becomes unhelpful (alignment tax).
- **Sycophancy** — telling users what they want to hear rather than the truth.
- **Value trade-offs** — helpfulness vs harmlessness can conflict.

## The alignment problem, precisely

A pretrained LLM optimizes **next-token likelihood**, i.e. "what text is probable," not "what a human wants." That objective mismatch means a base model may be unhelpful, verbose, biased, or unsafe even while being an excellent text predictor. Alignment retargets the model toward **human intent and values**.

- **Outer alignment** — does the training objective/reward capture what we actually want?
- **Inner alignment** — does the model actually pursue that objective (vs a proxy it learned)?
- **Specification gaming** — the model satisfies the literal objective but violates its spirit.

## Guardrails: a layered view

Safety is defense-in-depth, not a single control:

1. **Input rails** — validate/sanitize prompts; detect jailbreak/injection attempts; block disallowed topics.
2. **Retrieval/grounding rails** — restrict answers to approved sources; check groundedness.
3. **Dialog/topical rails** — keep the assistant within its intended scope.
4. **Output rails** — filter toxicity, PII, unsafe content; enforce format; fact-check/verify.
5. **Execution rails** — constrain tool/function calls (allowlists, sandboxing, least privilege).

**NeMo Guardrails** lets you define these programmatically (often via a rules/flows configuration) around any LLM app.

## Jailbreaks and prompt injection (know the difference)

- **Jailbreak** — user tricks the model into ignoring its safety training (role-play, "DAN", obfuscation, hypothetical framing).
- **Prompt injection** — malicious instructions hidden in **content the model processes** (a web page, document, or tool output) hijack its behavior. **Indirect prompt injection** is when that content comes from a retrieved/third-party source.
- Defense: treat all external/user text as **untrusted data, not instructions**; separate with delimiters; least-privilege tools; output filtering; never let retrieved content override the system prompt.

## Alignment failure modes (expanded)

| Failure | Description |
|---|---|
| **Reward hacking** | Maximizes the reward signal without fulfilling intent |
| **Sycophancy** | Agrees with the user / flatters instead of being truthful |
| **Over-refusal (alignment tax)** | Refuses benign requests; unhelpful |
| **Deceptive/underspecified behavior** | Exploits gaps in the spec |
| **Distributional shift** | Aligned behavior degrades on inputs unlike training |
| **Jailbreak susceptibility** | Safety bypassed by crafted prompts |

## Helpful–harmless tension

Being maximally **helpful** (answer everything) and maximally **harmless** (refuse anything risky) pull in opposite directions. Good alignment finds a calibrated balance: answer benign requests fully, refuse genuinely harmful ones, and ask for clarification when ambiguous. RLHF/DPO tune this trade-off from human preferences.

## Where alignment fits vs other techniques

- **Prompting/system prompt** — lightweight, runtime steering and rules.
- **Guardrails** — runtime enforcement around the model.
- **Alignment training (RLHF/DPO)** — bakes preferences into the weights.
These layers combine: aligned weights + guardrails + a strong system prompt.

## Exam signals

- **Alignment = helpful, harmless, honest**; fixes the gap between next-token prediction and human intent.
- **RLHF = reward model + RL (PPO); DPO = preferences without a reward model.**
- **Guardrails** constrain inputs/outputs at runtime; **NeMo Guardrails** is NVIDIA's toolkit.
- **System prompt / instruction tuning** drive instruction following and refusals.
- Know failure modes: **jailbreaks, prompt injection, reward hacking, over-refusal, sycophancy.**
