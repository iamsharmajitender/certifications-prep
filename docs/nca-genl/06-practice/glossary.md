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

---

## Definitions by domain

### 01 — Core ML & AI

| Concept | Definition |
|---|---|
| **Artificial intelligence (AI)** | Systems that perform tasks that typically require human intelligence (reasoning, perception, language, decision-making). |
| **Machine learning (ML)** | A subset of AI where models learn patterns from data rather than being explicitly programmed for every case. |
| **Deep learning (DL)** | ML using multi-layer (deep) neural networks to learn hierarchical representations. |
| **Supervised learning** | Learning a mapping from inputs to labels using labeled examples `(x, y)`. |
| **Unsupervised learning** | Finding structure in unlabeled data (e.g., clusters, principal components, embeddings). |
| **Reinforcement learning (RL)** | Learning a policy that maximizes cumulative reward through interaction with an environment. |
| **Self-supervised learning** | Labels are derived from the data itself (e.g., next-token prediction); the main pretraining mode for LLMs. |
| **Semi-supervised learning** | Training with a small labeled set plus a large unlabeled set. |
| **Transfer learning** | Reusing a model trained on one task/domain as the starting point for another. |
| **Foundation model** | A large model pretrained on broad data that can be adapted to many downstream tasks. |
| **Classification** | Supervised task with discrete class labels as the output. |
| **Regression** | Supervised task with a continuous numeric target as the output. |
| **Bias (model)** | Error from overly strong assumptions; high bias → underfitting. |
| **Variance (model)** | Sensitivity to training-set noise; high variance → overfitting. |
| **Bias–variance tradeoff** | Balancing underfitting (high bias) and overfitting (high variance) to minimize generalization error. |
| **Overfitting** | Model fits training data (including noise) so well that it fails on unseen data. |
| **Underfitting** | Model is too simple (or under-trained) to capture the true pattern; poor on train and test. |
| **Generalization** | Ability to perform well on data the model has not seen during training. |
| **Regularization** | Techniques that constrain model complexity to reduce overfitting (L1, L2, dropout, early stopping). |
| **L1 regularization (Lasso)** | Penalty `λ·Σ\|w\|` that can drive weights to zero → sparsity / feature selection. |
| **L2 regularization (Ridge / weight decay)** | Penalty `λ·Σw²` that shrinks weights smoothly and discourages large magnitudes. |
| **Dropout** | Randomly zeroing activations during training to reduce co-adaptation and overfitting. |
| **Early stopping** | Halting training when validation performance stops improving (or worsens). |
| **Training set** | Data used to learn model parameters. |
| **Validation set** | Held-out data used to tune hyperparameters and select models; not used for final reporting. |
| **Test set** | Held-out data used once for an unbiased estimate of generalization. |
| **Data leakage** | Information from outside the training distribution (or from the target) contaminates training/validation and inflates scores. |
| **Cross-validation** | Rotating train/validation folds to get a more robust performance estimate. |
| **Gradient descent** | Iteratively updating parameters in the opposite direction of the loss gradient. |
| **Learning rate** | Step size of each optimizer update; too high oscillates/diverges, too low trains slowly. |
| **SGD** | Stochastic gradient descent — updates from one sample (or a mini-batch) at a time. |
| **Mini-batch** | Small subset of training examples used for one weight update. |
| **Parametric model** | Model with a fixed number of parameters independent of dataset size (e.g., linear regression, neural nets). |
| **Non-parametric model** | Model whose complexity grows with data size (e.g., k-NN, many decision trees). |
| **Discriminative model** | Models `P(y\|x)` or a decision boundary (e.g., logistic regression, classifiers). |
| **Generative model** | Models `P(x)` or `P(x,y)` and can sample new data (e.g., GANs, diffusion, LLMs). |
| **Ensemble** | Combining multiple models to improve accuracy or robustness. |
| **Bagging** | Training models on bootstrap samples in parallel to reduce variance (e.g., random forest). |
| **Boosting** | Training models sequentially so each corrects the previous → reduces bias (e.g., XGBoost). |
| **Curse of dimensionality** | As feature count grows, data becomes sparse and distances lose meaning; models overfit more easily. |
| **Feature** | An input variable (or engineered representation of one) used by a model. |
| **Hyperparameter** | A setting chosen before training (learning rate, depth, dropout) and tuned on validation data. |
| **Parameter** | A value learned from data during training (weights, biases). |

### Neural networks & deep learning

| Concept | Definition |
|---|---|
| **Neuron (unit)** | Computes a weighted sum of inputs plus bias, then applies a nonlinear activation: `y = f(Σ wᵢxᵢ + b)`. |
| **Layer** | A group of neurons processing representations at one depth (input, hidden, or output). |
| **Depth / width** | Depth = number of layers; width = neurons per layer. |
| **Activation function** | Nonlinearity applied after a linear transform; enables modeling of complex functions. |
| **ReLU** | Rectified Linear Unit: `max(0, x)`; default hidden activation; can “die” for negative inputs. |
| **GELU** | Smooth ReLU-like activation commonly used in transformers. |
| **Sigmoid** | Squashes to (0, 1); used for binary outputs/gates; saturates → vanishing gradients. |
| **Softmax** | Converts logits into a probability distribution over classes (sums to 1). |
| **Forward pass** | Computing predictions by flowing inputs through the network. |
| **Loss function** | Scalar measure of how wrong predictions are relative to targets. |
| **Backpropagation** | Computing gradients of the loss w.r.t. every weight via the chain rule. |
| **Optimizer** | Algorithm that uses gradients to update weights (SGD, Adam, AdamW). |
| **Adam / AdamW** | Adaptive per-parameter learning-rate optimizers; AdamW decouples weight decay and is standard for transformers. |
| **Vanishing gradients** | Gradients shrink through deep layers so early weights barely update. |
| **Exploding gradients** | Gradients grow so large that updates become unstable. |
| **Batch normalization** | Normalizes activations across a mini-batch (common in CNNs). |
| **Layer normalization** | Normalizes across features for each token/example (standard in transformers). |
| **Residual / skip connection** | Adds a layer’s input to its output so gradients can flow through deep nets. |
| **Embedding** | Dense vector representation of a token/item where semantic similarity ≈ geometric closeness. |
| **Cosine similarity** | Similarity measure based on the angle between two vectors (common for embeddings). |
| **Epoch** | One full pass over the training dataset. |
| **Iteration** | One weight update (typically one mini-batch). |
| **CNN** | Architecture using convolutions/pooling for spatial data (images). |
| **RNN** | Sequential architecture that carries a hidden state over time steps. |
| **LSTM / GRU** | Gated RNN variants that better retain long-term information. |
| **Autoencoder** | Encoder–decoder trained to reconstruct inputs via a bottleneck representation. |
| **GAN** | Generator and discriminator trained adversarially to produce realistic samples. |
| **Diffusion model** | Generative model that learns to reverse a gradual noising process. |
| **Mixed precision** | Training/inference using lower-precision floats (FP16/BF16) for speed and memory. |

### Transformers & LLMs

| Concept | Definition |
|---|---|
| **Transformer** | Sequence model built from self-attention, feedforward layers, residuals, and LayerNorm — no recurrence. |
| **Self-attention** | Mechanism where each token attends to others in the same sequence via Query/Key/Value projections. |
| **Attention (formula)** | `softmax(QKᵀ / √dₖ) V` — similarity-weighted sum of value vectors. |
| **Multi-head attention** | Multiple attention heads in parallel subspaces, then concatenated — captures different relationships. |
| **Positional encoding** | Injected position information so order-agnostic attention knows token order. |
| **Causal (masked) attention** | Decoder attention that only allows attending to earlier tokens (no “seeing the future”). |
| **Encoder-only model** | Bidirectional transformer for understanding tasks (e.g., BERT embeddings, classification). |
| **Decoder-only model** | Causal transformer for generation (e.g., GPT, Llama); the dominant LLM style. |
| **Encoder–decoder (seq2seq)** | Encoder understands input; decoder generates output (e.g., T5, BART for translation/summarization). |
| **Token** | Subword (or character/byte) unit that the model processes as a discrete ID. |
| **Tokenization** | Splitting text into tokens using algorithms like BPE, WordPiece, or SentencePiece. |
| **Context window** | Maximum number of tokens (prompt + output) the model can process at once. |
| **Causal LM / next-token prediction** | Pretraining objective: predict the next token given prior context. |
| **Masked language modeling (MLM)** | Predict randomly masked tokens using bidirectional context (BERT-style). |
| **Pretraining** | Large-scale self-supervised training that produces a base model. |
| **In-context learning** | Performing a task from examples/instructions in the prompt without updating weights. |
| **Emergent abilities** | Capabilities that appear only after models reach sufficient scale. |
| **Scaling laws** | Predictable improvement of performance with more parameters, data, and compute. |
| **Greedy decoding** | Always pick the highest-probability next token. |
| **Beam search** | Keep the top-k partial sequences at each step (good for translation; less creative). |
| **Temperature** | Softmax scaling that controls randomness: low → focused/deterministic; high → diverse/creative. |
| **Top-k sampling** | Sample only from the k most likely next tokens. |
| **Top-p (nucleus) sampling** | Sample from the smallest set of tokens whose cumulative probability ≥ p. |
| **Logits** | Raw pre-softmax scores over the vocabulary for the next token. |
| **Autoregressive generation** | Generating one token at a time, feeding each new token back as input. |
| **Hallucination** | Fluent but factually false or fabricated model output. |
| **Knowledge cutoff** | Date after which the model has no training knowledge of new events. |
| **Mixture of Experts (MoE)** | Architecture that activates only a subset of expert subnetworks per token. |
| **Vision-language model (VLM)** | Multimodal model that accepts images and text. |
| **Lost in the middle** | Tendency for models to under-use information in the middle of long contexts. |

### Prompt engineering

| Concept | Definition |
|---|---|
| **Prompt engineering** | Crafting inputs to steer LLM output without changing model weights. |
| **Zero-shot prompting** | Giving only the instruction, with no examples. |
| **One-shot prompting** | Providing exactly one input→output example. |
| **Few-shot prompting** | Providing several examples in the prompt so the model mirrors the pattern/format. |
| **Chain-of-Thought (CoT)** | Eliciting step-by-step reasoning (e.g., “think step by step”) for multi-step problems. |
| **Self-consistency** | Sampling multiple CoT paths and taking the majority answer. |
| **ReAct** | Interleaving reasoning with tool/API actions (Reason + Act) for agents. |
| **Role / persona prompting** | Assigning a persona to set tone, expertise, or behavior. |
| **Prompt chaining** | Breaking a complex task into a sequence of prompts. |
| **System prompt** | High-level instructions defining persona, rules, and guardrails for a chat model. |
| **User / assistant messages** | Human requests and model replies in a multi-turn chat transcript. |
| **In-context learning (ICL)** | Learning a task from prompt content alone, with no weight updates. |
| **Prompt injection** | Malicious input that tries to override system/developer instructions. |
| **Tool / function calling** | Model emits a structured call; host code runs the tool and returns results. |
| **Agent** | LLM that plans, calls tools, observes results, and iterates toward a goal. |
| **Grounding** | Tying answers to retrieved or otherwise verifiable sources. |

### 02 — Software development

| Concept | Definition |
|---|---|
| **PyTorch** | Deep-learning framework providing tensors, autograd, and GPU training/inference. |
| **Hugging Face Transformers** | Library to load, run, and fine-tune pretrained models via a unified API. |
| **LangChain** | Framework for composing LLM apps (prompts, chains, memory, tools, retrievers). |
| **LangGraph** | Graph-based orchestration for stateful, cyclic agent workflows. |
| **LlamaIndex** | Data framework focused on ingestion, indexing, and retrieval for RAG. |
| **NVIDIA NeMo** | End-to-end NVIDIA toolkit to build, train, customize, and deploy generative AI. |
| **RAPIDS** | NVIDIA GPU data-science suite (cuDF ≈ pandas, cuML ≈ sklearn, cuGraph ≈ NetworkX). |
| **RAG (Retrieval-Augmented Generation)** | Retrieve relevant external documents at query time and include them in the prompt before generating. |
| **Chunking** | Splitting documents into passages sized for embedding and retrieval. |
| **Vector database** | Store of embeddings enabling similarity / nearest-neighbor search (FAISS, Milvus, Chroma, etc.). |
| **Embedding model** | Model that maps text (or other modalities) into dense vectors for search/clustering. |
| **Approximate nearest neighbor (ANN)** | Fast approximate vector search (e.g., HNSW, IVF) at large scale. |
| **Reranking** | Second-stage scoring of retrieved candidates to improve relevance. |
| **Inference** | Running a trained model to produce outputs (latency- and cost-sensitive). |
| **Serving / API endpoint** | Exposing a model so clients send prompts and receive completions (REST/gRPC). |
| **Streaming** | Returning tokens as they are generated to reduce perceived latency. |
| **Batching** | Processing multiple requests together on the GPU to raise throughput. |
| **NVIDIA NIM** | Packaged, optimized inference microservices with a standard API. |
| **Triton Inference Server** | Multi-framework model server with dynamic batching and multi-GPU serving. |
| **TensorRT-LLM** | NVIDIA stack for compiling/optimizing LLMs for fast GPU inference. |
| **Quantization** | Representing weights/activations in lower precision (e.g., INT8/INT4) to cut memory and speed inference. |
| **PTQ** | Post-training quantization — quantize after training without retraining. |
| **QAT** | Quantization-aware training — simulate quantization during training for better accuracy. |
| **Distillation** | Training a smaller student model to mimic a larger teacher. |
| **Pruning** | Removing low-importance weights or structures to shrink a model. |
| **KV cache** | Cached key/value tensors from prior tokens so decoding does not recompute them. |
| **TTFT** | Time to first token — latency until the first output token appears. |
| **Throughput** | Tokens or requests processed per unit time. |
| **Data parallelism** | Replicate the model; split the data batch across GPUs. |
| **Tensor / model parallelism** | Split a single model’s tensors/layers across GPUs when it does not fit on one. |
| **Pipeline parallelism** | Split consecutive layers into stages across GPUs. |

### 03 — Experimentation

| Concept | Definition |
|---|---|
| **Experiment design** | Planning splits, metrics, baselines, and controls so results are valid and comparable. |
| **Hold-out split** | Partitioning data into train/validation/test sets. |
| **k-fold cross-validation** | Rotating k folds so each fold is validation once; averages performance. |
| **Stratified split / CV** | Preserving class proportions in each fold/split (important for imbalance). |
| **Hyperparameter tuning** | Searching settings (LR, depth, etc.) using the validation set — never the test set. |
| **Grid search** | Exhaustively trying a predefined grid of hyperparameter combinations. |
| **Random search** | Sampling hyperparameter combinations randomly (often more efficient than grid). |
| **Bayesian optimization** | Model-guided search that picks promising hyperparameters based on past trials. |
| **A/B testing** | Online experiment comparing variants with randomization and a primary success metric. |
| **Baseline** | Simple reference system every new approach must beat. |
| **Ablation** | Removing or swapping one component to measure its contribution. |
| **Reproducibility** | Ability to re-run an experiment and obtain the same (or statistically similar) result. |
| **Pretraining** | Training a base model from scratch (or nearly) on massive unlabeled data. |
| **Fine-tuning** | Continuing training on task-specific data, updating some or all weights. |
| **Full fine-tuning** | Updating all model parameters on the new task. |
| **Instruction tuning (SFT)** | Supervised fine-tuning on (instruction, response) pairs so the model follows instructions. |
| **Domain adaptation** | Further training on domain-specific text (legal, medical, etc.). |
| **PEFT** | Parameter-efficient fine-tuning — train a small set of added/selected parameters; freeze the base. |
| **LoRA** | Injects trainable low-rank matrices into layers while freezing base weights. |
| **QLoRA** | LoRA applied to a quantized (e.g., 4-bit) base model for low-GPU-memory fine-tuning. |
| **Catastrophic forgetting** | Fine-tuning erodes previously learned capabilities. |
| **RLHF** | Alignment via SFT → reward model from human rankings → RL (usually PPO) against that reward. |
| **Reward model** | Model trained to score responses according to human preference rankings. |
| **DPO** | Aligns directly on preference pairs without a separate reward model or RL loop. |
| **RLAIF** | Like RLHF, but preference labels come from an AI rather than humans. |
| **Accuracy** | Fraction of correct predictions; misleading on imbalanced classes. |
| **Precision** | Of predicted positives, the fraction that are truly positive (`TP/(TP+FP)`). |
| **Recall (sensitivity)** | Of actual positives, the fraction found (`TP/(TP+FN)`). |
| **F1 score** | Harmonic mean of precision and recall; preferred under class imbalance. |
| **ROC-AUC** | Area under the TPR-vs-FPR curve; measures ranking quality across thresholds. |
| **Confusion matrix** | Table of TP, FP, TN, FN counts for classification. |
| **MSE / RMSE / MAE** | Regression error metrics (squared, root-squared, absolute). |
| **Perplexity** | Exponentiated average cross-entropy; lower means better language-modeling fit (not factuality). |
| **BLEU** | n-gram precision against references; classic machine-translation metric. |
| **ROUGE** | Overlap/recall-oriented metrics vs references; common for summarization. |
| **LLM-as-a-judge** | Using a strong LLM to score or compare open-ended outputs. |
| **Faithfulness / groundedness** | Whether a generated answer is supported by the provided/retrieved context (RAG eval). |

### 04 — Data analysis & visualization

| Concept | Definition |
|---|---|
| **Exploratory data analysis (EDA)** | Inspecting distributions, missingness, outliers, and relationships before modeling. |
| **Data cleaning** | Fixing or removing missing, duplicate, inconsistent, or erroneous values. |
| **Imputation** | Filling missing values (mean/median/mode or model-based estimates). |
| **Normalization (min–max)** | Rescaling features to a fixed range, typically [0, 1]. |
| **Standardization (z-score)** | Centering to mean 0 and scaling to std 1. |
| **One-hot encoding** | Representing nominal categories as binary indicator columns. |
| **Label / ordinal encoding** | Mapping categories to integers (appropriate when order exists). |
| **Feature engineering** | Creating informative inputs from raw data (transforms, aggregates, interactions). |
| **Feature selection** | Choosing a subset of useful features; dropping noisy or redundant ones. |
| **Stop words** | Common words often removed in classic NLP pipelines. |
| **Stemming / lemmatization** | Reducing words to stems or dictionary lemmas (classic NLP; usually skipped for LLMs). |
| **SMOTE** | Synthesizing minority-class examples to mitigate class imbalance. |
| **Outlier** | An extreme value that may distort training or metrics. |
| **Correlation** | Association between variables in [−1, 1]; does not imply causation. |
| **Histogram** | Chart of value frequencies / distribution shape. |
| **Box plot** | Chart showing median, quartiles, and potential outliers. |
| **Scatter plot** | Chart of relationship between two continuous variables. |
| **Heatmap** | Color-coded matrix often used for correlations. |
| **PCA** | Linear dimensionality reduction that projects data onto principal components of variance. |
| **Class imbalance** | Large disparity in class frequencies; accuracy becomes a poor metric. |
| **Fit on train only** | Fit scalers/imputers/encoders on training data alone, then transform validation/test — prevents leakage. |

### 05 — Trustworthy AI

| Concept | Definition |
|---|---|
| **Alignment** | Making model behavior match human intentions and values — typically helpful, harmless, and honest (HHH). |
| **Guardrails** | Runtime filters/policies on inputs and outputs that constrain allowed behavior. |
| **Instruction following** | Ability to obey user/system instructions and formats reliably. |
| **Refusal** | Declining harmful or disallowed requests (and admitting uncertainty when appropriate). |
| **Jailbreak** | Adversarial prompting that tries to bypass safety/alignment constraints. |
| **Reward hacking** | Optimizing the reward signal without truly satisfying the intended goal. |
| **Over-refusal** | Being so cautious that the model becomes unhelpfully restrictive. |
| **Sycophancy** | Agreeing with the user rather than providing truthful or accurate answers. |
| **Constitutional AI** | Alignment via self-critique/revision against a written set of principles. |
| **Bias (fairness)** | Systematic unfair treatment or skewed outcomes across groups, often from training data. |
| **Fairness** | Designing and evaluating systems so outcomes are equitable across relevant groups. |
| **Toxicity** | Harmful, offensive, or abusive generated content. |
| **Privacy** | Protecting personal/sensitive data from exposure in training or outputs. |
| **PII** | Personally identifiable information (names, IDs, contact data, etc.). |
| **Data poisoning** | Injecting malicious or corrupted data into training to degrade or backdoor a model. |
| **Explainability** | Techniques that help humans understand why a model produced an output (e.g., SHAP, LIME). |
| **Transparency** | Clear documentation of purpose, limits, data, and metrics (e.g., model cards). |
| **Model card** | Document describing a model’s intended use, performance, and limitations. |
| **Datasheet** | Document describing a dataset’s provenance, composition, and collection process. |
| **Accountability** | Keeping humans responsible for consequential decisions and enabling oversight. |
| **Human-in-the-loop** | Requiring human review or approval for high-stakes model outputs. |
| **Safety & security** | Protecting systems against misuse, attacks, and harmful outputs. |

---

*Cross-check definitions against the domain notes for worked examples and exam signals.*
