# Glossary & Acronyms

> Fast lookup for terms and acronyms that appear across the exam. If a term links to a section, that's where it's explained in depth.

## Acronyms

| Acronym | Expansion | One-liner |
|---|---|---|
| **AI** | Artificial Intelligence | Machines performing tasks that need human-like intelligence |
| **ML** | Machine Learning | Learning patterns from data |
| **DL** | Deep Learning | ML with deep neural networks |
| **LLM** | Large Language Model | Transformer trained on massive text |
| **NLP** | Natural Language Processing | Computers processing human language |
| **GenAI** | Generative AI | Models that generate new content |
| **NN** | Neural Network | Layers of interconnected neurons |
| **CNN** | Convolutional Neural Network | Vision/spatial architecture |
| **RNN** | Recurrent Neural Network | Sequential architecture (pre-transformer) |
| **LSTM** | Long Short-Term Memory | Gated RNN for longer memory |
| **GAN** | Generative Adversarial Network | Generator vs discriminator |
| **VAE** | Variational Autoencoder | Probabilistic generative autoencoder |
| **BERT** | Bidirectional Encoder Representations from Transformers | Encoder model for understanding |
| **GPT** | Generative Pre-trained Transformer | Decoder model for generation |
| **MoE** | Mixture of Experts | Sparse model, subset of experts per token |
| **VLM** | Vision-Language Model | Multimodal (image + text) |
| **BPE** | Byte-Pair Encoding | Subword tokenization |
| **RAG** | Retrieval-Augmented Generation | Retrieve context, then generate |
| **SFT** | Supervised Fine-Tuning | Fine-tune on labeled demonstrations |
| **PEFT** | Parameter-Efficient Fine-Tuning | Train few added params |
| **LoRA** | Low-Rank Adaptation | Low-rank adapters, base frozen |
| **QLoRA** | Quantized LoRA | LoRA on a 4-bit base |
| **RLHF** | Reinforcement Learning from Human Feedback | SFT + reward model + PPO |
| **RLAIF** | RL from AI Feedback | AI generates preferences |
| **DPO** | Direct Preference Optimization | Align from preferences, no reward model/RL |
| **PPO** | Proximal Policy Optimization | RL algorithm used in RLHF |
| **KL** | Kullback–Leibler (divergence) | Measures distribution difference; RLHF penalty |
| **CoT** | Chain-of-Thought | Step-by-step reasoning prompt |
| **ICL** | In-Context Learning | Learn from prompt examples, no weight update |
| **TTFT** | Time To First Token | Latency to first output token |
| **TPOT** | Time Per Output Token | Inter-token latency |
| **KV cache** | Key-Value cache | Cached attention state for fast decoding |
| **PTQ / QAT** | Post-Training / Quantization-Aware Training | Two ways to quantize |
| **EDA** | Exploratory Data Analysis | Understand data before modeling |
| **PCA** | Principal Component Analysis | Linear dimensionality reduction |
| **TF-IDF** | Term Frequency–Inverse Document Frequency | Classic text weighting |
| **SMOTE** | Synthetic Minority Over-sampling Technique | Balance imbalanced classes |
| **CV** | Cross-Validation | Rotate folds for robust estimates |
| **AUC / ROC** | Area Under Curve / Receiver Operating Characteristic | Ranking quality across thresholds |
| **MSE/MAE/RMSE** | Mean Squared/Absolute Error, Root MSE | Regression metrics |
| **BLEU / ROUGE** | Translation / summarization overlap metrics | Reference-based text metrics |
| **MMLU** | Massive Multitask Language Understanding | Knowledge benchmark |
| **ANN** | Approximate Nearest Neighbor | Fast vector search |
| **HNSW / IVF** | Hierarchical Navigable Small World / Inverted File | ANN index algorithms |
| **NIM** | NVIDIA Inference Microservices | Packaged model endpoints |
| **NeMo** | NVIDIA framework | Build/train/deploy generative AI |
| **TensorRT-LLM** | NVIDIA LLM inference optimizer | Fast GPU inference |
| **RAPIDS** | NVIDIA GPU data-science suite | cuDF/cuML/cuGraph |
| **CUDA** | Compute Unified Device Architecture | NVIDIA GPU programming platform |
| **FSDP / ZeRO** | Fully Sharded Data Parallel / Zero Redundancy Optimizer | Shard training across GPUs |
| **PII** | Personally Identifiable Information | Sensitive personal data |
| **HHH** | Helpful, Harmless, Honest | Alignment goal framing |

## Key terms

- **Foundation model** — large model pretrained on broad data, adaptable to many tasks.
- **Self-supervised learning** — labels derived from the data itself (next-token prediction).
- **Transfer learning** — reuse a pretrained model on a new task.
- **Embedding** — dense vector capturing semantic meaning; compared via cosine similarity. See [Neural networks](../01-core-ml-ai/neural-networks.md).
- **Attention** — mechanism weighting how much each token attends to others: `softmax(QKᵀ/√d)V`. See [Transformers](../01-core-ml-ai/transformers-llms.md).
- **Token / tokenization** — subword unit; text split into tokens (BPE/WordPiece).
- **Context window** — max tokens (prompt + output) processed at once.
- **Temperature** — randomness of sampling; low = deterministic, high = creative.
- **Top-k / Top-p** — sampling from most-likely tokens / smallest cumulative-probability set.
- **Hallucination** — fluent but false model output.
- **Prompt engineering** — steering output via inputs without changing weights.
- **Fine-tuning** — updating model weights on task data (changes behavior/style).
- **Quantization** — lower-precision weights → less memory/faster inference.
- **Distillation** — small student model mimics a large teacher.
- **Vector database** — stores embeddings for similarity search (FAISS, Milvus, Chroma).
- **Overfitting / underfitting** — memorizing noise / too simple to learn the pattern.
- **Regularization** — techniques (L1/L2, dropout) to reduce overfitting.
- **Bias–variance tradeoff** — balance between underfitting and overfitting.
- **Data leakage** — outside/target info contaminating training → inflated scores.
- **Precision / recall / F1** — classification metrics; F1 balances the first two.
- **Perplexity** — language-modeling quality (lower = better).
- **Guardrails** — runtime input/output safety controls (NeMo Guardrails).
- **Alignment** — making models helpful, harmless, honest.
- **Prompt injection** — malicious input overriding instructions.
- **Model card** — documentation of a model's use, metrics, and limits.
- **Agent** — LLM that plans, calls tools, observes, and iterates.
- **Grounding** — tying answers to retrieved/verifiable sources.
