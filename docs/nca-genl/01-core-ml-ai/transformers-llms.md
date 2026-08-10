# Transformers & LLMs

> Domain: **Core ML & AI (30%)**. This is the conceptual heart of the exam. The transformer, attention, tokenization, and decoding all show up.

## The transformer architecture

Introduced in **"Attention Is All You Need" (Vaswani et al., 2017)**. Replaced recurrence with **self-attention** so sequences process in parallel.

Core components:

1. **Input embeddings** + **positional encoding** (attention itself is order-agnostic, so position must be injected).
2. **Multi-head self-attention** — each token attends to all others.
3. **Feedforward network** (per position).
4. **Residual connections + LayerNorm** around each sub-layer.
5. Stacked into **N identical blocks**.

### Three architectural flavors

| Type | Attention | Good at | Examples |
|---|---|---|---|
| **Encoder-only** | Bidirectional | Understanding: classification, NER, embeddings | **BERT**, RoBERTa |
| **Decoder-only** | Causal (left-to-right) | Generation | **GPT**, Llama, Nemotron, Mistral |
| **Encoder–decoder (seq2seq)** | Both | Translation, summarization | **T5**, BART |

Most modern generative LLMs are **decoder-only**. Encoder models are the go-to for **embeddings / semantic tasks**.

## Attention (self-attention)

Each token is projected into **Query (Q)**, **Key (K)**, **Value (V)** vectors.

```
Attention(Q, K, V) = softmax( (Q·Kᵀ) / √dₖ ) · V
```

- **Score** = how much a token should attend to every other token (Q·K).
- Scaled by `√dₖ` for numerical stability, softmax → weights, weighted sum of V.
- **Multi-head attention:** run attention in parallel subspaces (heads) → capture different relationships.
- **Self-attention** = Q, K, V all come from the same sequence.
- **Causal/masked attention** (decoders): a token can only attend to earlier tokens (prevents "seeing the future").

**Why it matters:** attention captures **long-range dependencies** directly and runs in **parallel** — the reason transformers scale on GPUs where RNNs didn't.

## Tokenization

LLMs don't see words — they see **tokens** (subword units).

- **Subword algorithms:** Byte-Pair Encoding (**BPE**), WordPiece, SentencePiece, Unigram.
- Handles rare/unknown words by splitting into known pieces; balances vocabulary size vs sequence length.
- Rule of thumb: **~1 token ≈ 4 characters ≈ ¾ of a word** in English.
- **Context window** = max tokens the model can attend to at once (prompt + output). Exceeding it truncates.

## Pretraining objectives

| Objective | Used by | Description |
|---|---|---|
| **Causal LM (next-token prediction)** | GPT/decoder | Predict the next token |
| **Masked LM (MLM)** | BERT/encoder | Predict randomly masked tokens (bidirectional) |
| **Seq2seq / span corruption** | T5 | Reconstruct corrupted spans |

All are **self-supervised** — no manual labels.

## From pretraining to a useful assistant

1. **Pretraining** — self-supervised on massive corpora → a *base* model that predicts tokens.
2. **Supervised fine-tuning (SFT) / instruction tuning** — train on (instruction, response) pairs → follows instructions.
3. **Alignment (RLHF / DPO)** — align to human preferences (helpful, harmless, honest).

(Details in [Training & fine-tuning](../03-experimentation/training-finetuning.md).)

## Decoding / sampling strategies

How the model turns probabilities into text:

| Strategy | Behavior |
|---|---|
| **Greedy** | Always pick highest-probability token → deterministic, repetitive |
| **Beam search** | Keep top-k sequences → good for translation, less creative |
| **Temperature** | Scales logits: low (→0) = focused/deterministic; high = diverse/creative |
| **Top-k** | Sample from k most likely tokens |
| **Top-p (nucleus)** | Sample from smallest set whose cumulative prob ≥ p |

Key exam intuition: **temperature ↑ = more randomness/creativity; temperature ↓ = more focused/deterministic.** For factual/deterministic output, lower temperature.

## Scaling laws & emergent abilities

- **Scaling laws:** performance improves predictably with more **parameters, data, and compute**.
- **Emergent abilities:** capabilities (e.g., in-context learning, reasoning) that appear only past a certain scale.
- **In-context learning:** the model learns a task from examples *in the prompt* without weight updates (basis of few-shot prompting).

## Key limitations (tested under Trustworthy AI too)

- **Hallucination** — fluent but false output.
- **Knowledge cutoff** — no knowledge of events after training (→ motivates RAG).
- **Context window limits** — finite input.
- **Sensitivity to prompt phrasing.**
- **Bias** inherited from training data.

## Walking through a transformer block (step by step)

For each token, one transformer block does:

1. **LayerNorm** the input (pre-norm is standard in modern LLMs).
2. **Multi-head self-attention** — mix information across tokens.
3. **Residual add** — add attention output back to the input.
4. **LayerNorm** again.
5. **Feedforward network (FFN/MLP)** — two linear layers with a nonlinearity (usually GELU), applied per token; this is where much of the model's "knowledge" capacity lives. Typically expands to 4× the hidden size then projects back.
6. **Residual add** again.

Stack N of these (GPT-3 has 96), add an output projection to vocabulary logits, and you have the model.

### Why multi-head?

A single attention head can only focus on one type of relationship at a time. With, say, 12 heads, one head might track subject–verb agreement, another coreference ("it" → which noun), another positional patterns. Their outputs are concatenated and projected. **More heads = more relationship types captured in parallel.**

### Q, K, V intuition

Think of it as a soft dictionary lookup:
- **Query** — "what am I looking for?"
- **Key** — "what do I offer?" (per token)
- **Value** — "here's my actual content."
A token's new representation is a **weighted average of all Values**, weighted by how well its Query matches each Key.

## Parameters, FLOPs, and model size

- **Parameters** = the learned weights (7B, 70B, 405B...). Roughly, more parameters = more capacity.
- **Memory to load** ≈ params × bytes-per-param. FP16 ≈ 2 bytes → a 7B model ≈ ~14 GB just for weights (before KV cache/activations). This is why **quantization** matters for deployment.
- **Context length** costs grow with attention: naive self-attention is **O(n²)** in sequence length, which is why long context is expensive and motivates optimizations (FlashAttention, sparse/sliding-window attention).

## Prompt → tokens → logits → text (the generation loop)

1. Text is **tokenized** into IDs.
2. IDs → **embeddings** + positional info.
3. Forward pass → **logits** (a score per vocabulary token) for the next position.
4. Logits → probabilities via **softmax** (scaled by temperature).
5. A decoding strategy **picks the next token**.
6. Append it and **repeat** (autoregressive) until an end token or length limit.

This autoregressive loop is why generation is sequential and why the **KV cache** (storing past keys/values) speeds it up.

## Context window management

- **Prompt + generated output** must fit in the context window.
- Strategies when content is too long: **truncation**, **summarization**, **chunking**, or **RAG** (retrieve only what's relevant).
- **"Lost in the middle"** — models often attend better to the beginning and end of long contexts than the middle; put critical instructions there.

## Multimodal & other model types (recognize)

- **Multimodal LLMs (VLMs)** — accept images + text (e.g., GPT-4V, LLaVA); a vision encoder maps images into the token space.
- **Mixture of Experts (MoE)** — only a subset of "expert" subnetworks activate per token → more parameters at similar compute (e.g., Mixtral).
- **Embedding models** — encoder models specialized to output a single vector per input for search/RAG.

## Common misconceptions to avoid

- LLMs don't "look up" facts — they generate statistically likely tokens (hence **hallucination**).
- Bigger context ≠ bigger memory of training data; context is transient per request.
- Fine-tuning is **not** the right tool to add fresh facts — that's RAG.

## NVIDIA-relevant model/tooling names

- **Nemotron** — NVIDIA's LLM family.
- **NeMo** — NVIDIA framework for building/training/customizing LLMs.
- **Megatron** — large-scale transformer training (model/tensor parallelism).
- **BERT / GPT / T5 / Llama** — canonical architectures you should recognize.
- **NeMo Retriever** — NVIDIA embedding + reranking microservices for RAG.

## Exam signals

- Transformer = **self-attention + positional encoding + feedforward + residual/LayerNorm**, stacked.
- **Attention = softmax(QKᵀ/√d)V**; multi-head captures multiple relationships; causal mask for generation.
- **Decoder-only → generation (GPT); encoder-only → understanding/embeddings (BERT); encoder-decoder → translation/summarization (T5).**
- **Tokenization = subword (BPE/WordPiece)**; know context window.
- **Temperature/top-k/top-p** control randomness; low temp = deterministic/factual.
- LLM pretraining is **self-supervised next-token (or masked) prediction**.
