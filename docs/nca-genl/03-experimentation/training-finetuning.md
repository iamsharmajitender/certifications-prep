# Training & Fine-Tuning

> Domain: **Experimentation (22%)** (overlaps Core ML). Know the customization ladder: prompting → RAG → PEFT → full fine-tuning → pretraining, and where RLHF fits.

## The LLM lifecycle

```
Pretraining ─► Supervised Fine-Tuning (SFT) ─► Alignment (RLHF / DPO) ─► Deployment
 (self-sup.)      (instruction tuning)          (human preferences)
```

1. **Pretraining** — self-supervised next-token prediction on huge corpora → *base* model. Extremely expensive; done once.
2. **Supervised fine-tuning (SFT) / instruction tuning** — train on curated `(instruction, response)` pairs so the model follows instructions.
3. **Alignment** — RLHF or DPO to match human preferences (helpful/harmless/honest).

## Customization ladder (cheapest → most expensive)

| Method | Changes weights? | Data need | Cost | Use when |
|---|---|---|---|---|
| **Prompt engineering** | No | None | $ | Steer behavior/format quickly |
| **RAG** | No | Documents | $$ | Add fresh/private knowledge |
| **PEFT (LoRA/QLoRA)** | Few weights | Modest labeled set | $$ | Adapt style/task cheaply |
| **Full fine-tuning** | All weights | Large labeled set | $$$ | Deep task/domain adaptation |
| **Pretraining** | All weights | Massive corpus | $$$$ | Build a new base model |

Exam rule of thumb: **try prompting/RAG before fine-tuning**; fine-tune for **behavior/style**, use RAG for **knowledge**.

## Fine-tuning types

- **Full fine-tuning** — update all parameters. Best adaptation, but expensive (memory = full model + optimizer states) and risks **catastrophic forgetting**.
- **Instruction tuning** — SFT specifically on instruction-following data.
- **Domain adaptation** — continue training on domain text (legal, medical).

## PEFT — Parameter-Efficient Fine-Tuning (key topic)

Fine-tune only a **small number of added/selected parameters**, freezing the base model.

| Method | Idea |
|---|---|
| **LoRA** (Low-Rank Adaptation) | Inject small low-rank matrices into weight layers; train only those. Base weights frozen. |
| **QLoRA** | LoRA on top of a **quantized** (e.g., 4-bit) base model → fine-tune huge models on a single GPU. |
| **Adapters** | Small trainable modules between layers. |
| **Prefix / P-tuning / prompt tuning** | Learn soft prompt vectors, weights frozen. |

**Why PEFT wins:** drastically less memory/compute, tiny checkpoints (swap adapters per task), avoids catastrophic forgetting, comparable quality to full fine-tuning for many tasks. **LoRA/QLoRA are the exam's go-to answers** for "fine-tune a large model with limited GPU resources."

## Alignment: RLHF and alternatives

**RLHF (Reinforcement Learning from Human Feedback)** — 3 stages:

1. **SFT** — supervised fine-tune on demonstrations.
2. **Reward model** — humans rank multiple responses; train a model to predict preference scores.
3. **RL optimization (PPO)** — fine-tune the LLM to maximize the reward model's score (with a KL penalty to stay near the SFT model).

Result: models that are more helpful, harmless, and aligned with human intent (e.g., InstructGPT/ChatGPT).

**DPO (Direct Preference Optimization)** — aligns directly on preference pairs **without** training a separate reward model or running RL. Simpler and more stable than RLHF; increasingly common. **RLAIF** replaces human feedback with AI feedback.

## Training practicalities

- **Learning rate** is the most sensitive hyperparameter; use **warmup + decay**.
- **Batch size**, **epochs** (too many → overfitting), **gradient accumulation** (simulate large batches), **gradient checkpointing** (trade compute for memory).
- **Mixed precision (FP16/BF16)** and **quantization** cut memory.
- **Overfitting** shows as rising validation loss → early stopping.
- **Catastrophic forgetting** — fine-tuning erodes prior abilities; mitigate with PEFT, lower LR, mixing in general data.

## Data for fine-tuning

- Quality > quantity; clean, deduplicated, representative, well-formatted `(prompt, completion)` pairs.
- Balanced coverage of desired behaviors; hold out a validation/eval set.
- Poor/biased fine-tune data degrades the model and can introduce bias.

## How LoRA actually works (intuition + a little math)

A weight update `ΔW` during fine-tuning is often **low-rank** — it can be approximated by the product of two much smaller matrices:

```
ΔW ≈ B · A      where A is (r × d), B is (d × r), and r ≪ d
```

Instead of updating the full `d × d` weight matrix `W`, LoRA freezes `W` and learns only the small `A` and `B` (rank `r`). The effective weight at inference is `W + (α/r)·BA`.

- **r (rank)** — capacity of the adapter (typical 8–64). Higher r = more capacity, more parameters.
- **α (alpha)** — scaling factor for the update.
- **Trainable params** drop by orders of magnitude (often <1%), so memory for optimizer states plummets.
- Adapters are **tiny** (a few MB) → store many task-specific adapters and swap them onto one base model.

**QLoRA** goes further: load the base model in **4-bit** (NF4) quantization and train LoRA adapters on top, so a 65B model can be fine-tuned on a single GPU.

## PEFT method comparison

| Method | What's trained | Notes |
|---|---|---|
| **LoRA** | Low-rank adapters in attention/FFN | Most popular; base frozen |
| **QLoRA** | LoRA on 4-bit quantized base | Fits huge models on one GPU |
| **Adapters** | Small bottleneck layers inserted between layers | Original PEFT approach |
| **Prefix tuning** | Trainable vectors prepended to keys/values | Weights frozen |
| **Prompt tuning / P-tuning** | Learned soft-prompt embeddings | Fewest params |
| **BitFit** | Only bias terms | Extremely lightweight |

## RLHF in detail

**Stage 1 — SFT:** fine-tune the base model on human-written demonstrations of good responses.

**Stage 2 — Reward model (RM):** collect outputs for the same prompt, have humans **rank** them, and train a model to predict a scalar "human preference" score. It learns *relative* quality, not absolute correctness.

**Stage 3 — RL optimization (PPO):** treat the LLM as a policy; generate responses, score them with the RM, and update the policy to increase reward. A **KL-divergence penalty** keeps the policy from drifting too far from the SFT model (prevents reward hacking and gibberish).

Result: models that are more helpful and aligned (InstructGPT → ChatGPT lineage).

## Alignment alternatives to RLHF

- **DPO (Direct Preference Optimization)** — reframes alignment as a simple classification loss on preferred vs rejected pairs; **no reward model, no RL**. Simpler, more stable, widely adopted.
- **RLAIF** — AI generates preference labels instead of humans (scales feedback).
- **Constitutional AI** — model critiques and revises its own outputs against written principles.
- **ORPO / KTO / IPO** — newer preference-optimization variants (recognize as "RLHF alternatives").

## Data quality for fine-tuning (deeper)

- **Format consistency** — uniform prompt/response templates; match the model's chat template.
- **Diversity & coverage** — represent the full range of desired behaviors and edge cases.
- **Deduplication & decontamination** — remove duplicates and any test/eval examples.
- **Labeling quality** — noisy labels teach noise; use clear guidelines and review.
- **Quantity vs quality** — a few thousand high-quality examples often beat huge noisy sets for SFT.
- **Balance** — avoid over-representing one behavior/format.

## Compute & memory levers when training

| Lever | Effect |
|---|---|
| **Mixed precision (FP16/BF16)** | ~2× less memory, faster |
| **Gradient accumulation** | Simulate large batch with small memory |
| **Gradient checkpointing** | Recompute activations to save memory (costs compute) |
| **PEFT (LoRA/QLoRA)** | Drastically fewer trainable params |
| **ZeRO / FSDP** | Shard optimizer/gradients/params across GPUs |
| **Flash attention** | Faster, memory-efficient attention |

## Exam signals

- Lifecycle: **pretraining (self-supervised) → SFT/instruction tuning → RLHF/DPO alignment.**
- **LoRA/QLoRA** = parameter-efficient fine-tuning for limited GPU/memory; base weights frozen.
- **RLHF = SFT + reward model + PPO**; **DPO** aligns from preferences without a reward model/RL.
- **RAG for knowledge, fine-tuning for behavior**; prefer prompting/RAG before fine-tuning.
- Watch for **catastrophic forgetting** and **overfitting** when fine-tuning.
