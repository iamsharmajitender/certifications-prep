# Mock Exam

> **60 questions, 60 minutes.** Simulate the real thing: no notes, timer on, ~1 minute per question. Flag hard ones and move on. Answer key with explanations at the bottom. Question mix matches the blueprint weights (18 Core ML, 14 Software Dev, 13 Experimentation, 9 Data/Viz, 6 Trustworthy AI).

---

### Core ML & AI (Q1–18)

**1.** Which is an example of unsupervised learning?
A) Spam classification  B) House-price regression  C) Customer clustering  D) Next-token prediction with labels

**2.** The bias–variance tradeoff says high variance corresponds to:
A) Underfitting  B) Overfitting  C) High training error  D) Too few parameters

**3.** Dropout reduces overfitting by:
A) Adding layers  B) Randomly deactivating neurons during training  C) Increasing learning rate  D) Removing the test set

**4.** Which is true of self-supervised learning?
A) Requires human labels  B) Generates labels from the data itself  C) Only works for images  D) Is a type of reinforcement learning

**5.** GELU and ReLU are examples of:
A) Loss functions  B) Optimizers  C) Activation functions  D) Tokenizers

**6.** The optimizer most commonly used to train transformers is:
A) Vanilla SGD  B) AdamW  C) k-means  D) PCA

**7.** Cosine similarity between two embeddings measures:
A) Their exact equality  B) Their semantic closeness/direction  C) Their token counts  D) Their file size

**8.** In `softmax(QKᵀ/√dₖ)V`, the division by √dₖ is for:
A) Speed  B) Numerical stability of the scores  C) Regularization  D) Tokenization

**9.** BERT is primarily used for:
A) Text generation  B) Understanding tasks / embeddings  C) Image generation  D) Reinforcement learning

**10.** Which sampling parameter, when lowered, makes output more deterministic?
A) Temperature  B) Max tokens  C) Batch size  D) Context window

**11.** In-context learning refers to:
A) Updating weights during inference  B) Learning a task from examples in the prompt  C) Fine-tuning on new data  D) Retrieval from a database

**12.** Which is the correct order to make a base LLM a helpful assistant?
A) RLHF → SFT → pretraining  B) Pretraining → SFT → RLHF/DPO  C) SFT → pretraining → RAG  D) RAG → SFT → pretraining

**13.** A context window of 8k tokens means:
A) The model has 8k parameters  B) Max combined prompt+output tokens is ~8k  C) It outputs 8k tokens always  D) It supports 8k languages

**14.** Which best reduces hallucination for a factual Q&A bot on private docs?
A) Higher temperature  B) RAG  C) More epochs of pretraining  D) Beam search

**15.** Few-shot prompting means:
A) Training on few samples  B) Including a few examples in the prompt  C) Using a small model  D) Few layers

**16.** Which statement about transformers vs RNNs is correct?
A) RNNs parallelize better  B) Transformers process sequences in parallel and capture long-range dependencies  C) RNNs have attention by default  D) Transformers can't be trained on GPUs

**17.** A foundation model is:
A) A model trained per task from scratch  B) A large pretrained model adaptable to many tasks  C) A database  D) A tokenizer

**18.** Byte-Pair Encoding is a:
A) Loss function  B) Subword tokenization algorithm  C) Optimizer  D) Vector database

### Software Development (Q19–32)

**19.** To fine-tune a large model with minimal trainable parameters, use:
A) Full fine-tuning  B) LoRA (PEFT)  C) Distillation  D) Quantization

**20.** Which pairs library → role correctly?
A) cuML → plotting  B) LangGraph → GPU dataframes  C) Hugging Face Transformers → load/run pretrained models  D) FAISS → training loop

**21.** In RAG, the first offline indexing step after ingestion is typically:
A) Generate answer  B) Chunk the documents  C) Rank results  D) Fine-tune the model

**22.** A vector database primarily enables:
A) SQL joins  B) Fast nearest-neighbor similarity search over embeddings  C) Model training  D) Tokenization

**23.** TensorRT-LLM's role is to:
A) Store embeddings  B) Optimize/compile LLMs for fast GPU inference  C) Label data  D) Visualize metrics

**24.** Quantizing a model to INT8 mainly:
A) Improves accuracy significantly  B) Reduces memory and speeds inference with minor accuracy loss  C) Adds parameters  D) Removes the tokenizer

**25.** Which metric captures time-to-first-token responsiveness?
A) Throughput  B) TTFT latency  C) R²  D) BLEU

**26.** NVIDIA NeMo is best described as:
A) A vector DB  B) An end-to-end framework to build/train/customize/deploy LLMs  C) A plotting library  D) A dataset

**27.** Continuous (in-flight) batching improves:
A) Accuracy  B) GPU throughput for concurrent requests  C) Tokenization  D) Bias

**28.** LangChain "memory" is used to:
A) Store GPU memory  B) Persist conversation state across turns  C) Cache embeddings only  D) Quantize the model

**29.** Which is a valid reason to self-host an LLM instead of a managed API?
A) Guaranteed lower quality  B) Data privacy and cost control at scale  C) No GPUs needed  D) Automatic fine-tuning

**30.** cuDF is to pandas as cuML is to:
A) Matplotlib  B) scikit-learn  C) NetworkX  D) PyTorch

**31.** Which component provides a standardized, containerized model endpoint?
A) NIM  B) cuGraph  C) SMOTE  D) ROUGE

**32.** Speculative decoding speeds generation by:
A) Skipping tokens  B) Using a small model to draft tokens that a large model verifies  C) Lowering temperature  D) Removing the KV cache

### Experimentation (Q33–45)

**33.** Stratified k-fold is especially useful for:
A) Time series  B) Imbalanced classification  C) Regression only  D) Unsupervised learning

**34.** The correct place to tune hyperparameters is:
A) Test set  B) Validation set / CV  C) Training loss only  D) Production traffic

**35.** RLHF's reward model is trained on:
A) Raw text  B) Human preference rankings of outputs  C) Images  D) Embeddings

**36.** DPO removes the need for:
A) Any data  B) A separate reward model and RL loop  C) A base model  D) Tokenization

**37.** Perplexity of 15 vs 30 — which model is better at language modeling?
A) 30  B) 15  C) Equal  D) Can't tell

**38.** For evaluating machine translation, use:
A) ROUGE  B) BLEU  C) RMSE  D) Silhouette score

**39.** A spam filter must avoid flagging legitimate email. Optimize for:
A) Recall  B) Precision  C) Support  D) MSE

**40.** F1 score is the:
A) Arithmetic mean of precision and recall  B) Harmonic mean of precision and recall  C) Product of TP and TN  D) Area under ROC

**41.** Which prevents train/serve skew?
A) Different preprocessing in training and serving  B) Identical preprocessing in both  C) Tuning on test  D) Removing validation

**42.** QLoRA's key idea is:
A) Full-precision full fine-tuning  B) LoRA on a quantized base model  C) Distillation  D) Pruning

**43.** An ablation study is used to:
A) Increase data  B) Measure the contribution of a component by removing it  C) Deploy models  D) Encrypt data

**44.** Random search vs grid search:
A) Grid is always better  B) Random often finds good configs with less compute  C) Random ignores hyperparameters  D) They are identical

**45.** Rising validation loss while training loss keeps dropping indicates:
A) Underfitting  B) Overfitting → consider early stopping  C) Data leakage  D) Good generalization

### Data Analysis & Visualization (Q46–54)

**46.** Min-max normalization scales values to:
A) Mean 0/std 1  B) [0, 1]  C) [-1, 1] always  D) Integers

**47.** A histogram is best for showing:
A) Correlation between two variables  B) The distribution of one variable  C) A time trend  D) Part-to-whole

**48.** To visualize a correlation matrix, use a:
A) Pie chart  B) Heatmap  C) Line chart  D) Box plot

**49.** Imputing missing numeric values commonly uses the:
A) Maximum  B) Median or mean  C) Random string  D) Row index

**50.** Which encoding wrongly implies order if used on nominal categories?
A) One-hot  B) Label/ordinal encoding  C) Embeddings  D) None

**51.** In text preprocessing, lemmatization:
A) Splits into subwords  B) Reduces words to their base/dictionary form  C) Scales features  D) Adds noise

**52.** The IQR (interquartile range) is used to:
A) Train models  B) Detect outliers / measure spread  C) Encode categories  D) Tokenize

**53.** Which tool provides GPU-accelerated dataframe operations?
A) Seaborn  B) cuDF  C) Matplotlib  D) NLTK

**54.** A scatter plot showing points rising together suggests:
A) Negative correlation  B) Positive correlation  C) No relationship  D) Causation proven

### Trustworthy AI (Q55–60)

**55.** Guardrails in an LLM app are used to:
A) Speed up training  B) Constrain/filter inputs and outputs at runtime  C) Reduce parameters  D) Tokenize input

**56.** The best mitigation for prompt injection is to:
A) Trust all user input  B) Separate instructions from untrusted data and validate inputs  C) Increase temperature  D) Remove the system prompt

**57.** Which artifact documents a model's intended use and limitations?
A) Vector index  B) Model card  C) Confusion matrix  D) Tokenizer config

**58.** Human-in-the-loop is important for:
A) Faster GPUs  B) Oversight/approval of high-stakes AI decisions  C) Lower latency  D) Smaller models

**59.** Data poisoning refers to:
A) Overfitting  B) Malicious/corrupted training data compromising the model  C) High temperature  D) Quantization loss

**60.** The pillars of Trustworthy AI include all EXCEPT:
A) Fairness  B) Privacy  C) Maximizing token throughput at all costs  D) Transparency/accountability

---

## Answer key

| # | Ans | # | Ans | # | Ans | # | Ans |
|---|---|---|---|---|---|---|---|
| 1 | C | 16 | B | 31 | A | 46 | B |
| 2 | B | 17 | B | 32 | B | 47 | B |
| 3 | B | 18 | B | 33 | B | 48 | B |
| 4 | B | 19 | B | 34 | B | 49 | B |
| 5 | C | 20 | C | 35 | B | 50 | B |
| 6 | B | 21 | B | 36 | B | 51 | B |
| 7 | B | 22 | B | 37 | B | 52 | B |
| 8 | B | 23 | B | 38 | B | 53 | B |
| 9 | B | 24 | B | 39 | B | 54 | B |
| 10 | A | 25 | B | 40 | B | 55 | B |
| 11 | B | 26 | B | 41 | B | 56 | B |
| 12 | B | 27 | B | 42 | B | 57 | B |
| 13 | B | 28 | B | 43 | B | 58 | B |
| 14 | B | 29 | B | 44 | B | 59 | B |
| 15 | B | 30 | B | 45 | B | 60 | C |

### Brief explanations for the trickier ones

- **Q1 C** — clustering has no labels (unsupervised). Spam/price/next-token are supervised or self-supervised.
- **Q8 B** — scaling by √dₖ keeps dot-product magnitudes stable before softmax.
- **Q10 A** — lowering **temperature** makes output more deterministic.
- **Q12 B** — pretraining → SFT → RLHF/DPO is the standard alignment pipeline.
- **Q32 B** — speculative decoding drafts with a small model, verifies with the large one.
- **Q37 B** — lower perplexity is better.
- **Q39 B** — false positives (flagging real mail) are the costly error → precision.
- **Q45 B** — diverging train/val loss is the classic overfitting signature.
- **Q50 B** — label/ordinal encoding implies an order that nominal categories don't have.
- **Q60 C** — throughput-at-all-costs is an operational goal, not a Trustworthy AI pillar.

### Scoring

- **~46+/60 (≈77%)** — comfortably in passing territory for an associate exam; polish weak spots.
- **38–45** — borderline; re-drill the domains where you clustered misses.
- **< 38** — go back to the domain notes before re-attempting.

> Note: the passing score isn't published precisely by NVIDIA and varies; treat ~70%+ as a safe target.
