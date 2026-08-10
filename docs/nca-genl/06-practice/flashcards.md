# Flashcards

> Active recall. Read the question, answer it aloud, then **click to reveal**. Cards are grouped by domain and weighted like the exam. Aim to answer in one sentence.
>
> Tip: on the rendered site each card is a click-to-expand toggle, so the answer stays hidden until you decide. Re-drill the ones you miss.

## 01 — Core ML & AI (30%)

<details><summary><b>1.</b> Supervised vs unsupervised learning?</summary>

Supervised uses labeled data (x→y); unsupervised finds structure in unlabeled data.
</details>

<details><summary><b>2.</b> What kind of learning pretrains LLMs?</summary>

Self-supervised (labels derived from the data, e.g., next-token prediction).
</details>

<details><summary><b>3.</b> Overfitting vs underfitting?</summary>

Overfit = great on train, poor on test (too complex); underfit = poor on both (too simple).
</details>

<details><summary><b>4.</b> Name four ways to reduce overfitting.</summary>

More/augmented data, regularization (L1/L2), dropout, early stopping.
</details>

<details><summary><b>5.</b> L1 vs L2 regularization?</summary>

L1 (Lasso) drives weights to 0 → sparsity/feature selection; L2 (Ridge) shrinks weights smoothly.
</details>

<details><summary><b>6.</b> Bias–variance tradeoff?</summary>

High bias = underfit; high variance = overfit; minimize total generalization error.
</details>

<details><summary><b>7.</b> Validation vs test set?</summary>

Validation tunes hyperparameters/model selection; test is a one-time unbiased final estimate.
</details>

<details><summary><b>8.</b> What is data leakage?</summary>

Information from outside train (or the target) contaminates training → inflated scores.
</details>

<details><summary><b>9.</b> Purpose of an activation function?</summary>

Introduce nonlinearity so the network can model complex functions.
</details>

<details><summary><b>10.</b> Default hidden-layer activation?</summary>

ReLU (GELU in transformers).
</details>

<details><summary><b>11.</b> Softmax vs sigmoid output?</summary>

Softmax = multi-class probability distribution; sigmoid = binary probability.
</details>

<details><summary><b>12.</b> What does backpropagation do?</summary>

Computes gradients of the loss w.r.t. weights (chain rule); optimizer then updates weights.
</details>

<details><summary><b>13.</b> Loss for multi-class classification?</summary>

Categorical cross-entropy.
</details>

<details><summary><b>14.</b> Parameters vs hyperparameters?</summary>

Parameters are learned (weights); hyperparameters are set before training (LR, batch size, layers).
</details>

<details><summary><b>15.</b> What is an embedding?</summary>

A dense vector representation where semantic similarity ≈ geometric closeness.
</details>

<details><summary><b>16.</b> How compare two embeddings?</summary>

Cosine similarity (also dot product / Euclidean).
</details>

<details><summary><b>17.</b> Who introduced the transformer?</summary>

"Attention Is All You Need" (Vaswani et al., 2017).
</details>

<details><summary><b>18.</b> Attention formula?</summary>

softmax(QKᵀ/√dₖ)·V.
</details>

<details><summary><b>19.</b> What is multi-head attention?</summary>

Parallel attention in multiple subspaces capturing different relationships.
</details>

<details><summary><b>20.</b> Why positional encoding?</summary>

Attention is order-agnostic; positions must be injected.
</details>

<details><summary><b>21.</b> Encoder-only vs decoder-only vs enc-dec?</summary>

BERT (understanding/embeddings) / GPT (generation) / T5 (translation-summarization).
</details>

<details><summary><b>22.</b> Why transformers beat RNNs?</summary>

Parallel processing + attention captures long-range dependencies; scale on GPUs.
</details>

<details><summary><b>23.</b> What is tokenization (modern)?</summary>

Splitting text into subword units (BPE/WordPiece/SentencePiece).
</details>

<details><summary><b>24.</b> What is the context window?</summary>

Max tokens (prompt + output) the model can attend to at once.
</details>

<details><summary><b>25.</b> Effect of temperature?</summary>

Higher = more random/creative; lower = more focused/deterministic.
</details>

<details><summary><b>26.</b> Top-k vs top-p sampling?</summary>

Top-k samples from k most likely tokens; top-p (nucleus) from smallest set with cumulative prob ≥ p.
</details>

<details><summary><b>27.</b> What is in-context learning?</summary>

Learning a task from prompt examples without weight updates.
</details>

<details><summary><b>28.</b> Zero-shot vs few-shot?</summary>

Zero-shot = instruction only; few-shot = include examples in the prompt.
</details>

<details><summary><b>29.</b> What is chain-of-thought prompting?</summary>

Prompt the model to reason step by step → better multi-step reasoning.
</details>

<details><summary><b>30.</b> RAG vs fine-tuning for adding facts?</summary>

RAG (fresh/private knowledge); fine-tuning is for behavior/style, not facts.
</details>

<details><summary><b>31.</b> Role of the system prompt?</summary>

Sets persona, rules, and guardrails for the conversation.
</details>

<details><summary><b>32.</b> What is a foundation model?</summary>

Large model pretrained on broad data, adaptable to many downstream tasks.
</details>

## 02 — Software Development (24%)

<details><summary><b>33.</b> PyTorch's role?</summary>

Core deep-learning framework (tensors, autograd, GPU training).
</details>

<details><summary><b>34.</b> Hugging Face Transformers?</summary>

Unified API to load/run/fine-tune pretrained models (AutoModel, AutoTokenizer, pipeline).
</details>

<details><summary><b>35.</b> Class for text generation in HF?</summary>

AutoModelForCausalLM + .generate().
</details>

<details><summary><b>36.</b> LangChain vs LangGraph?</summary>

LangChain composes LLM workflows (chains/tools/memory); LangGraph adds stateful cyclic graphs for agents.
</details>

<details><summary><b>37.</b> What is LlamaIndex?</summary>

A data framework specialized for RAG (ingestion, indexing, retrieval).
</details>

<details><summary><b>38.</b> What is PEFT?</summary>

Parameter-efficient fine-tuning library (LoRA, QLoRA, adapters).
</details>

<details><summary><b>39.</b> RAPIDS cuDF/cuML/cuGraph?</summary>

GPU equivalents of pandas / scikit-learn / NetworkX.
</details>

<details><summary><b>40.</b> What is NVIDIA NeMo?</summary>

NVIDIA's end-to-end framework to build/train/customize/deploy LLMs.
</details>

<details><summary><b>41.</b> What is RAG?</summary>

Retrieve relevant external context and add it to the prompt to ground generation.
</details>

<details><summary><b>42.</b> RAG indexing steps?</summary>

Chunk → embed → store in a vector database.
</details>

<details><summary><b>43.</b> RAG query steps?</summary>

Embed query → vector search top-k → augment prompt → generate.
</details>

<details><summary><b>44.</b> Why does RAG reduce hallucination?</summary>

Grounds answers in retrieved evidence, enabling citations.
</details>

<details><summary><b>45.</b> What is a vector database?</summary>

Stores embeddings and does fast similarity (nearest-neighbor) search (FAISS, Milvus, Chroma).
</details>

<details><summary><b>46.</b> Training vs inference?</summary>

Training learns weights; inference uses the model to generate outputs.
</details>

<details><summary><b>47.</b> NVIDIA NIM?</summary>

Prebuilt, optimized, containerized model microservice endpoints.
</details>

<details><summary><b>48.</b> Triton Inference Server?</summary>

General multi-framework inference server (dynamic batching, multi-GPU).
</details>

<details><summary><b>49.</b> TensorRT-LLM?</summary>

Optimizes/compiles LLMs for fast GPU inference.
</details>

<details><summary><b>50.</b> What is quantization?</summary>

Lower-precision weights (INT8/INT4) → less memory + faster inference, minor accuracy loss.
</details>

<details><summary><b>51.</b> What is knowledge distillation?</summary>

Train a small "student" to mimic a large "teacher".
</details>

<details><summary><b>52.</b> What is the KV cache?</summary>

Caches attention keys/values so past tokens aren't recomputed during decoding.
</details>

<details><summary><b>53.</b> Key inference metrics?</summary>

Latency (TTFT), throughput (tokens/sec), cost, GPU memory.
</details>

<details><summary><b>54.</b> Data vs tensor/model parallelism?</summary>

Data = replicate model split batch; tensor/model = split one model across GPUs.
</details>

## 03 — Experimentation (22%)

<details><summary><b>55.</b> What is k-fold cross-validation?</summary>

Rotate k folds as validation; average scores for a robust estimate.
</details>

<details><summary><b>56.</b> Stratified split — when?</summary>

Imbalanced classification, to preserve class proportions.
</details>

<details><summary><b>57.</b> How split time-series data?</summary>

Chronologically (train past, test future); never shuffle.
</details>

<details><summary><b>58.</b> Grid vs random search?</summary>

Grid tries all combos (expensive); random samples combos (often more efficient).
</details>

<details><summary><b>59.</b> What is Bayesian optimization?</summary>

Sample-efficient hyperparameter search that models the objective (Optuna/Hyperopt).
</details>

<details><summary><b>60.</b> Where do you tune hyperparameters?</summary>

On validation/CV — never on test.
</details>

<details><summary><b>61.</b> What is A/B testing?</summary>

Compare variants on live traffic with randomization + statistical significance.
</details>

<details><summary><b>62.</b> What supports reproducibility?</summary>

Seeds, experiment tracking, data/model versioning, one variable at a time.
</details>

<details><summary><b>63.</b> What is an ablation study?</summary>

Remove/alter one component to measure its contribution.
</details>

<details><summary><b>64.</b> LLM customization ladder (cheap→expensive)?</summary>

Prompting → RAG → PEFT → full fine-tuning → pretraining.
</details>

<details><summary><b>65.</b> What is LoRA?</summary>

Inject small low-rank trainable matrices; freeze base weights (efficient fine-tuning).
</details>

<details><summary><b>66.</b> What is QLoRA?</summary>

LoRA on a quantized (4-bit) base → fine-tune huge models on one GPU.
</details>

<details><summary><b>67.</b> RLHF three stages?</summary>

SFT → reward model from human rankings → PPO optimization (with KL penalty).
</details>

<details><summary><b>68.</b> What is DPO?</summary>

Direct Preference Optimization — align on preference pairs without a reward model/RL.
</details>

<details><summary><b>69.</b> What is instruction tuning?</summary>

SFT on (instruction, response) pairs so the model follows instructions.
</details>

<details><summary><b>70.</b> What is catastrophic forgetting?</summary>

Fine-tuning erodes previously learned abilities.
</details>

<details><summary><b>71.</b> Perplexity — meaning and direction?</summary>

Language-modeling quality; lower is better; not a factuality measure.
</details>

<details><summary><b>72.</b> BLEU vs ROUGE?</summary>

BLEU for translation (n-gram precision); ROUGE for summarization (overlap/recall).
</details>

<details><summary><b>73.</b> Precision vs recall?</summary>

Precision = correct among predicted positives (FP cost); recall = found among actual positives (FN cost).
</details>

<details><summary><b>74.</b> What is F1?</summary>

Harmonic mean of precision and recall; good for imbalance.
</details>

<details><summary><b>75.</b> Metric to avoid on imbalanced data?</summary>

Accuracy (use F1/PR-AUC/recall instead).
</details>

<details><summary><b>76.</b> How evaluate open-ended generation?</summary>

Human eval, LLM-as-judge, benchmarks (MMLU, TruthfulQA...).
</details>

<details><summary><b>77.</b> Key RAG evaluation metric?</summary>

Faithfulness/groundedness (is the answer supported by retrieved context?).
</details>

## 04 — Data Analysis & Visualization (14%)

<details><summary><b>78.</b> Normalization vs standardization?</summary>

Min-max → [0,1]; z-score → mean 0/std 1.
</details>

<details><summary><b>79.</b> Fit scalers on which split?</summary>

Train only, then apply to val/test (avoid leakage).
</details>

<details><summary><b>80.</b> One-hot vs label encoding?</summary>

One-hot for nominal categories; label/ordinal only for ordered ones.
</details>

<details><summary><b>81.</b> Handle missing values?</summary>

Drop or impute (mean/median/mode/model), using train statistics.
</details>

<details><summary><b>82.</b> Handle class imbalance?</summary>

Resampling (SMOTE), class weights, and F1/PR-AUC metrics.
</details>

<details><summary><b>83.</b> Classic NLP preprocessing?</summary>

Tokenization, stop-word removal, stemming/lemmatization (LLMs use subword tokens instead).
</details>

<details><summary><b>84.</b> What is EDA?</summary>

Exploratory data analysis: distributions, missingness, correlations, balance before modeling.
</details>

<details><summary><b>85.</b> Mean vs median?</summary>

Median is robust to outliers; prefer it for skewed data.
</details>

<details><summary><b>86.</b> Correlation range and caveat?</summary>

[−1, 1]; correlation ≠ causation.
</details>

<details><summary><b>87.</b> Histogram shows what?</summary>

Distribution/frequency of a single variable.
</details>

<details><summary><b>88.</b> Box plot shows what?</summary>

Median, quartiles, and outliers.
</details>

<details><summary><b>89.</b> Scatter plot shows what?</summary>

Relationship/correlation between two numeric variables.
</details>

<details><summary><b>90.</b> Line chart shows what?</summary>

Trend over time.
</details>

<details><summary><b>91.</b> Heatmap commonly shows what?</summary>

Correlation matrix / 2D density.
</details>

<details><summary><b>92.</b> PCA is used for?</summary>

Linear dimensionality reduction.
</details>

## 05 — Trustworthy AI (10%)

<details><summary><b>93.</b> Define alignment.</summary>

Making model behavior match human intent — helpful, harmless, honest.
</details>

<details><summary><b>94.</b> What are guardrails?</summary>

Runtime controls filtering/constraining inputs and outputs (e.g., NeMo Guardrails).
</details>

<details><summary><b>95.</b> What is hallucination?</summary>

Fluent but false/fabricated model output.
</details>

<details><summary><b>96.</b> Best mitigation for hallucination?</summary>

RAG grounding + citations (+ lower temperature, human review).
</details>

<details><summary><b>97.</b> Where does bias come from?</summary>

Primarily training data (historical/societal, sampling, labeling).
</details>

<details><summary><b>98.</b> What is prompt injection?</summary>

Malicious input that overrides system instructions; treat user/retrieved text as untrusted.
</details>

<details><summary><b>99.</b> What is a model card?</summary>

Documentation of a model's purpose, metrics, and limitations (transparency).
</details>

<details><summary><b>100.</b> Trustworthy AI pillars?</summary>

Fairness, privacy, safety/security, transparency/explainability, accountability.
</details>

<details><summary><b>101.</b> What is human-in-the-loop?</summary>

Keeping humans reviewing/approving consequential AI outputs.
</details>

<details><summary><b>102.</b> What is data poisoning?</summary>

Malicious training data that corrupts the model.
</details>

## Exam logistics recall

<details><summary><b>103.</b> How many questions / how long?</summary>

50–60 multiple-choice in 60 minutes (~1 min each).
</details>

<details><summary><b>104.</b> Biggest-weight domain?</summary>

Core ML & AI Knowledge (30%).
</details>

<details><summary><b>105.</b> Smallest-weight domain?</summary>

Trustworthy AI (10%).
</details>

<details><summary><b>106.</b> Passing strategy for time?</summary>

Flag hard ones, answer all (no penalty for guessing on MCQ), review flagged at end.
</details>
