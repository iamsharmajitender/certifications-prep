# Neural Networks & Deep Learning

> Domain: **Core ML & AI (30%)**. Know the building blocks and their purpose — the exam tests concepts, not derivations.

## The neuron and the network

A **neuron** computes `y = activation(Σ wᵢxᵢ + b)` — a weighted sum plus bias, passed through a nonlinear activation.

- **Layers:** input → hidden(s) → output. "Deep" = many hidden layers.
- **Weights & biases** are the learned parameters.
- **Width** = neurons per layer; **depth** = number of layers.
- A network with nonlinear activations is a **universal function approximator**.

## Activation functions

| Function | Range | Use / note |
|---|---|---|
| **ReLU** | [0, ∞) | Default for hidden layers; fast, mitigates vanishing gradients. Can "die". |
| **Leaky ReLU / GELU** | ~(−, ∞) | Fix dying ReLU; **GELU** common in transformers |
| **Sigmoid** | (0, 1) | Binary output / gates; saturates → vanishing gradient |
| **Tanh** | (−1, 1) | Zero-centered; still saturates |
| **Softmax** | (0,1), sums to 1 | Multi-class output → probability distribution |

**Why nonlinearity matters:** stacking linear layers without activations collapses to a single linear layer. Nonlinear activations let the network model complex functions.

## Forward pass, loss, backprop

1. **Forward pass:** inputs flow through layers → prediction.
2. **Loss function** measures prediction error.
3. **Backpropagation:** apply the chain rule to compute the gradient of the loss w.r.t. every weight.
4. **Optimizer** updates weights (gradient descent step).

### Common loss functions

| Task | Loss |
|---|---|
| Regression | MSE / MAE |
| Binary classification | Binary cross-entropy |
| Multi-class classification | Categorical cross-entropy |
| Language modeling | Cross-entropy over vocabulary (→ perplexity) |

## Optimizers

- **SGD** (+ momentum) — baseline.
- **Adam / AdamW** — adaptive per-parameter learning rates; **AdamW** (decoupled weight decay) is the de-facto standard for training transformers.
- **Learning-rate schedules:** warmup + cosine/linear decay are standard for LLM training.

## Training problems & fixes

| Problem | Cause | Fix |
|---|---|---|
| **Vanishing gradients** | Deep nets, saturating activations | ReLU/GELU, residual connections, normalization |
| **Exploding gradients** | Large weight updates | Gradient clipping, normalization |
| **Overfitting** | Too much capacity | Dropout, weight decay, early stopping, more data |
| **Slow/unstable training** | Bad LR, unnormalized inputs | LR schedule, batch/layer norm, normalized inputs |

**Normalization:** BatchNorm (CNNs) vs **LayerNorm** (transformers — normalizes across features per token). **Residual/skip connections** (from ResNet) let gradients flow through deep nets and are core to transformers.

## Key architectures (recognize them)

| Architecture | Best for |
|---|---|
| **MLP / feedforward** | Tabular, general |
| **CNN** | Images, spatial data (convolutions, pooling) |
| **RNN / LSTM / GRU** | Sequences (pre-transformer); suffer on long-range dependencies |
| **Transformer** | Sequences via **attention**; foundation of modern LLMs |
| **Autoencoder** | Unsupervised representation / compression |
| **GAN / Diffusion** | Generative images (generator vs discriminator / denoising) |

**Why transformers replaced RNNs:** RNNs process tokens sequentially (slow, weak long-range memory). Transformers process the whole sequence in parallel via self-attention, capturing long-range dependencies and scaling far better on GPUs.

## Embeddings (crucial for LLMs)

An **embedding** is a dense vector representation of a token/word/item in a continuous space where **semantic similarity ≈ geometric closeness**.

- Learned during training; similar meanings → nearby vectors.
- Enable **semantic search**, clustering, and are the interface to **vector databases** for RAG.
- **Cosine similarity** is the usual distance measure between embeddings.
- Contrast with **one-hot encoding** (sparse, no notion of similarity).

## A deeper look at training mechanics

### Epochs, batches, iterations

- **Epoch** — one full pass over the training set.
- **Batch (mini-batch)** — subset of samples processed before one weight update.
- **Iteration** — one weight update. `iterations per epoch = dataset size / batch size`.

Larger batches → smoother, more stable gradients but more memory and sometimes worse generalization. Smaller batches → noisier gradients that can act as a regularizer.

### Learning-rate schedules

Constant LR is rarely optimal. Common schedules:
- **Warmup** — start small and ramp up (stabilizes early training, essential for transformers).
- **Step decay** — drop LR by a factor at milestones.
- **Cosine annealing** — smooth decay following a cosine curve.
- **Linear decay** — decrease linearly to zero.

Transformers almost always use **warmup + cosine/linear decay**.

### Weight initialization

Bad initialization causes vanishing/exploding activations. Standard schemes:
- **Xavier/Glorot** — for tanh/sigmoid.
- **He/Kaiming** — for ReLU.
Never initialize all weights to the same value (symmetry breaks learning).

## CNNs in a bit more depth

Convolutional Neural Networks exploit spatial structure:
- **Convolution layer** — a small learnable filter slides over the input detecting local patterns (edges → textures → objects).
- **Pooling** (max/average) — downsamples, adds translation invariance, reduces compute.
- **Parameter sharing** — the same filter is reused across the image → far fewer parameters than a dense layer.
Used in vision, and conceptually relevant because some multimodal models use CNN-style vision encoders.

## RNNs, LSTMs, and why they faded

- **RNN** — processes a sequence one step at a time, carrying a hidden state. Suffers **vanishing gradients** over long sequences → forgets distant context.
- **LSTM / GRU** — add gating (input/forget/output gates) to preserve long-term memory better.
- **Limitations** — inherently **sequential** (can't parallelize across time), still struggle with very long dependencies.

Transformers replaced them by removing recurrence entirely: **attention** relates any two positions directly and processes all positions **in parallel**, which is why they scale on GPUs.

## Generative architectures

| Model | Mechanism | Use |
|---|---|---|
| **Autoencoder** | Encode → bottleneck → decode; minimize reconstruction error | Compression, denoising, anomaly detection |
| **VAE** | Probabilistic autoencoder over a latent distribution | Generative sampling |
| **GAN** | Generator vs discriminator trained adversarially | Realistic image generation |
| **Diffusion** | Learn to reverse a gradual noising process | State-of-the-art image/video generation (Stable Diffusion) |

GANs: the **generator** tries to fool the **discriminator**, which tries to tell real from fake — they improve together until fakes are realistic.

## Loss landscape & generalization intuition

Training navigates a high-dimensional **loss surface**. Key ideas:
- **Local minima / saddle points** — deep nets have many; SGD noise helps escape poor ones.
- **Flat vs sharp minima** — flatter minima tend to **generalize** better.
- **Regularization + SGD noise** push toward solutions that generalize rather than memorize.

## Hyperparameters vs parameters

- **Parameters** — learned (weights, biases).
- **Hyperparameters** — set before training (learning rate, batch size, number of layers, hidden size, dropout rate, epochs). Tuned on the validation set.

**Common neural-net hyperparameters to recognize:** learning rate (most important), batch size, number of layers/hidden units, activation function, dropout rate, weight decay, number of epochs, optimizer choice, LR schedule.

## GPUs & why NVIDIA cares

Deep learning is massively parallel matrix math → **GPUs** (and libraries like CUDA, cuDNN, TensorRT) accelerate training and inference by orders of magnitude vs CPUs. Mixed precision (FP16/BF16) speeds training and reduces memory.

## Exam signals

- **ReLU** is the default hidden activation; **softmax** for multi-class output; **sigmoid** for binary.
- **Backprop computes gradients; optimizer updates weights.**
- Match **loss to task** (cross-entropy for classification/LM, MSE for regression).
- **Embeddings** capture semantic similarity; cosine similarity compares them; they feed vector search/RAG.
- Transformers beat RNNs via **parallelism + attention + long-range dependencies**.
- Distinguish **parameters (learned)** from **hyperparameters (set/tuned)**.
