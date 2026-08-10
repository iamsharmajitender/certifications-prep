# Quick Reference (Cram Sheet)

> One-page recall for the day before the exam. If you can explain every line, you're ready.

## Exam facts

- 50–60 MCQ · 60 min (~1 min/Q) · online proctored · associate level · $125 · valid 2 years.
- Weights: **Core ML 30% · Software Dev 24% · Experimentation 22% · Data/Viz 14% · Trustworthy AI 10%.**
- Strategy: answer everything (no guess penalty), flag & return, spend time proportional to weights.

## Core ML & AI (30%)

- **Supervised** (labeled) · **Unsupervised** (structure) · **Self-supervised** (labels from data → LLM pretraining) · **RL** (reward).
- **Overfit** = good train/bad test → more data, regularization, dropout, early stopping. **Underfit** = bad both → bigger model.
- **L1** → sparsity/feature selection · **L2** → weight shrinkage · **Dropout** → random deactivation.
- **Validation** tunes; **test** = final one-time. **Leakage** = train sees outside info → split before preprocessing.
- **ReLU/GELU** hidden · **Softmax** multi-class · **Sigmoid** binary. **Backprop** = gradients; optimizer (**AdamW**) updates.
- Loss: cross-entropy (classification/LM), MSE (regression).
- **Embedding** = dense semantic vector; compare with **cosine similarity**.
- **Transformer** = self-attention + positional encoding + FFN + residual/LayerNorm. **Attention = softmax(QKᵀ/√d)V**; multi-head.
- **Encoder (BERT)** = understand/embed · **Decoder (GPT)** = generate · **Enc-Dec (T5)** = translate/summarize.
- Transformers > RNNs: **parallel + long-range + GPU-scalable.**
- **Tokenization** = subword (BPE/WordPiece). **Context window** = max prompt+output tokens.
- **Temperature** ↑ random / ↓ deterministic. **Top-k** / **Top-p (nucleus)** sampling. **Greedy/beam** deterministic.
- **In-context learning** = learn from prompt examples, no weight change.

## Prompt engineering

- **Zero-shot** (instruction only) · **few-shot** (examples) · **CoT** ("think step by step" → reasoning) · **ReAct** (reason+act/tools).
- **System prompt** = persona + guardrails.
- **Prompting** (steer) → **RAG** (knowledge) → **fine-tune** (behavior/style). Try cheap first.

## Software Development (24%)

- **PyTorch** train · **HF Transformers** load/run/fine-tune (`AutoModelForCausalLM`, `.generate()`).
- **LangChain** orchestrate · **LangGraph** stateful agents · **LlamaIndex** RAG data · **PEFT** LoRA/QLoRA.
- **RAPIDS**: cuDF≈pandas, cuML≈sklearn, cuGraph≈NetworkX (GPU). **NeMo** = NVIDIA LLM framework.
- **RAG**: chunk→embed→store; query→embed→search top-k→augment→generate. Same embedder for docs & query; cosine sim.
- RAG → fresh/private facts + citations + less hallucination. Fine-tune → behavior, not facts.
- Inference stack: **Triton** (general server) · **TensorRT-LLM** (LLM optimize) · **NIM** (microservice endpoint) · NGC (catalog).
- Optimize: **quantization** (INT8/INT4 → less memory/faster) · **distillation** (student mimics teacher) · **KV cache** · **batching**.
- Metrics: **latency (TTFT)**, **throughput**, **cost**, **GPU memory**. **Tensor/model parallelism** if model > 1 GPU.

## Experimentation (22%)

- Splits: train/val/test. **k-fold CV** robust estimate; **stratified** for imbalance; **time-split** for series.
- Tuning: **grid / random / Bayesian**; tune on validation, never test.
- **A/B test**: randomize + primary metric + significance.
- Reproducibility: seeds + tracking + versioning + one variable at a time; always beat a **baseline**.
- Ladder: prompt → RAG → **PEFT (LoRA/QLoRA)** → full fine-tune → pretrain.
- **RLHF** = SFT + reward model + PPO. **DPO** = preferences, no reward model/RL.
- Metrics: **accuracy misleads on imbalance** → precision/recall/F1. Precision=FP cost, recall=FN cost, F1=balance.
- **Perplexity** ↓ better (LM quality). **BLEU** translation · **ROUGE** summarization. Open-ended → human/LLM-judge/benchmarks.
- RAG eval → **faithfulness/groundedness**. Watch **catastrophic forgetting**, **overfitting**.

## Data Analysis & Visualization (14%)

- **Normalize** min-max [0,1] · **standardize** z-score (mean0/std1). Fit on **train only**.
- **One-hot** nominal · **label/ordinal** ordered. Impute missing (mean/median/mode). **SMOTE** for imbalance.
- Classic NLP: tokenize, stop-words, stemming/lemmatization. LLMs → subword tokens.
- **EDA** first: distributions, missingness, correlations, balance. **Median** robust to outliers. **Correlation ≠ causation** ([-1,1]).
- Charts: **histogram** distribution · **box** quartiles/outliers · **scatter** relationship · **line** trend · **heatmap** correlation.
- **PCA** = dimensionality reduction. Tools: pandas/NumPy/Matplotlib/Seaborn; **cuDF/cuGraph** GPU.

## Trustworthy AI (10%)

- **Alignment** = helpful, harmless, honest. Via SFT / RLHF / DPO / Constitutional AI.
- **Guardrails** (NeMo Guardrails) filter inputs/outputs at runtime.
- **Hallucination** = confident falsehood → mitigate with **RAG + citations + lower temp + human review**.
- **Bias** from **training data** → representative data + fairness eval + transparency.
- **Prompt injection** → treat user/retrieved text as untrusted; separate data vs instructions.
- Pillars: **fairness · privacy · safety/security · transparency/explainability · accountability.**
- **Model cards / datasheets / human-in-the-loop** = transparency & accountability. **Data poisoning** = corrupted training data.

## 20 highest-yield facts

1. LLM pretraining = **self-supervised** next-token prediction.
2. Overfit → more data + regularization + dropout + early stopping.
3. **L1 sparsity, L2 shrinkage.**
4. Tune on **validation**, test once.
5. Attention = **softmax(QKᵀ/√d)V**; enables parallel + long-range.
6. **Decoder=generate, Encoder=embed, Enc-Dec=translate.**
7. **Temperature ↓ = deterministic/factual.**
8. **CoT** improves reasoning.
9. **RAG = knowledge; fine-tune = behavior.**
10. RAG pipeline: chunk→embed→store→retrieve→augment→generate; **cosine similarity**.
11. **LoRA/QLoRA** = fine-tune big models on little GPU.
12. **RLHF = SFT+reward model+PPO; DPO** skips reward model.
13. **Quantization** = less memory/faster, minor accuracy loss.
14. **Triton/TensorRT-LLM/NIM** roles.
15. **Accuracy misleads on imbalance → F1.**
16. **Perplexity ↓ better; BLEU translation; ROUGE summarization.**
17. **Standardize=z-score, normalize=min-max; fit on train.**
18. **Histogram/box/scatter/line/heatmap** mappings.
19. **Hallucination → RAG grounding.**
20. **Prompt injection → untrusted input; guardrails.**
