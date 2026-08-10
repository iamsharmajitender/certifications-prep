# ML Fundamentals

> Domain: **Core ML & AI Knowledge (30%)** — the single biggest slice. Master the vocabulary and the trade-offs; most questions here are conceptual, not mathematical.

## The three learning paradigms

| Paradigm | Data | Goal | Examples |
|---|---|---|---|
| **Supervised** | Labeled `(x, y)` | Learn mapping `x → y` | Classification, regression |
| **Unsupervised** | Unlabeled `x` | Find structure | Clustering, dimensionality reduction, embeddings |
| **Reinforcement** | Reward signal | Learn a policy that maximizes reward | RLHF, game-playing, robotics |

**Self-supervised learning** is the key one for LLMs: labels are generated *from the data itself* (e.g., predict the next token). It powers pretraining of GPT/BERT-style models — no human labels needed for the pretraining phase.

- **Supervised subtypes:** classification (discrete output), regression (continuous output).
- **Semi-supervised:** small labeled set + large unlabeled set.
- **Transfer learning:** reuse a model trained on one task/domain as the starting point for another. Foundation models + fine-tuning is transfer learning at scale.

## Bias–variance tradeoff

Total error ≈ **bias² + variance + irreducible error**.

| | High bias | High variance |
|---|---|---|
| Symptom | **Underfitting** — poor on train *and* test | **Overfitting** — great on train, poor on test |
| Model | Too simple | Too complex / too many parameters |
| Fix | Bigger model, more features, train longer | More data, regularization, simpler model, dropout |

The sweet spot minimizes **generalization error** (error on unseen data), not training error.

## Overfitting & underfitting — the exam's favorite topic

**Overfitting** = model memorizes training data (including noise) and fails to generalize.

Ways to reduce overfitting:

- **More/augmented data**
- **Regularization**: L1 (Lasso → sparsity, feature selection), L2 (Ridge → shrinks weights)
- **Dropout** (randomly zero activations during training)
- **Early stopping** (stop when validation loss rises)
- **Cross-validation** to detect it
- **Simplify** the model (fewer parameters/layers)

**Underfitting** = model too simple to capture the pattern → increase capacity, add features, reduce regularization, train longer.

## Regularization cheat sheet

| Technique | What it does |
|---|---|
| **L1 (Lasso)** | Adds `λ·Σ|w|`; drives some weights to exactly 0 → sparse, feature selection |
| **L2 (Ridge / weight decay)** | Adds `λ·Σw²`; shrinks weights smoothly, discourages large weights |
| **Dropout** | Randomly drops units during training; ensemble-like effect |
| **Early stopping** | Halts training at best validation score |
| **Data augmentation** | Synthetically expands training set |

## Key data splits

- **Training set** — model learns parameters.
- **Validation set** — tune hyperparameters, select models, early stopping. *Never* train on it.
- **Test set** — final, one-time unbiased estimate of generalization. Touch it once.

**Data leakage** = information from outside the training set (or from the target) sneaks in, inflating scores. Classic causes: scaling/imputing *before* splitting, using future data, target leakage. Always fit preprocessing on the *train* split only.

## Core algorithm families (recognize them)

- **Linear/Logistic regression** — linear models; logistic for classification (outputs probability via sigmoid).
- **Decision trees** — interpretable, prone to overfitting.
- **Random forest** — bagging ensemble of trees; reduces variance.
- **Gradient boosting / XGBoost** — sequential ensemble; strong on tabular data. (NVIDIA courses call out XGBoost + cuML/RAPIDS.)
- **k-NN** — instance-based, lazy.
- **k-means** — unsupervised clustering.
- **PCA** — linear dimensionality reduction.
- **SVM** — margin-based classifier.

## Evaluation basics (full detail in Experimentation)

- **Classification:** accuracy, precision, recall, F1, ROC-AUC, confusion matrix.
- **Regression:** MSE, RMSE, MAE, R².
- **Precision vs recall:** precision = of predicted positives, how many correct; recall = of actual positives, how many found. F1 = harmonic mean.
- Use precision/recall/F1 (not accuracy) on **imbalanced** datasets.

## Gradient descent (intuition)

Iteratively move weights opposite the gradient of the loss.

- **Learning rate** controls step size. Too high → diverge/oscillate; too low → slow.
- **Batch GD** (all data), **SGD** (one sample), **mini-batch** (typical for deep learning).
- Advanced optimizers: **Adam**, **AdamW**, **RMSProp** (adaptive learning rates).

## The full ML workflow (end to end)

A typical supervised project moves through these stages — the exam may ask what happens in each:

1. **Problem framing** — is it classification, regression, ranking, generation? What's the target and the success metric?
2. **Data collection** — gather representative, sufficient data.
3. **EDA & cleaning** — understand distributions, fix missing/duplicate/outlier values.
4. **Feature engineering** — transform raw data into informative inputs.
5. **Split** — train / validation / test (before any fitting).
6. **Model selection** — pick candidate algorithms.
7. **Training** — fit parameters on the training set.
8. **Validation & tuning** — tune hyperparameters, compare models.
9. **Evaluation** — final estimate on the untouched test set.
10. **Deployment & monitoring** — serve, watch for drift/degradation, retrain.

This loop is iterative: findings at any stage send you back upstream.

## Worked example: overfitting vs underfitting

Imagine fitting a curve to noisy data points:

- A **straight line** (degree-1 polynomial) can't follow the curve → **underfitting** (high bias). Training error high, test error high.
- A **degree-15 polynomial** wiggles through every point including noise → **overfitting** (high variance). Training error ~0, test error high.
- A **degree-3 polynomial** captures the trend without chasing noise → **good fit**. Training and test errors both low and close.

The gap between training and validation error is the tell: **small gap, both high = underfit; large gap = overfit; small gap, both low = good.**

## Parametric vs non-parametric models

- **Parametric** — fixed number of parameters regardless of data size (linear/logistic regression, neural nets). Faster, needs assumptions.
- **Non-parametric** — complexity grows with data (k-NN, decision trees, kernel SVM). Flexible, can need more data and memory.

## Discriminative vs generative models

- **Discriminative** — model `P(y|x)` (the decision boundary): logistic regression, most classifiers, BERT for classification.
- **Generative** — model the data distribution `P(x)` or `P(x,y)` and can *generate* new samples: naive Bayes, GANs, diffusion models, and **LLMs** (which model `P(next token | context)`).

This is why LLMs are called **generative** AI: they learn a distribution over sequences and sample from it.

## Algorithm deep-dive (recognize strengths/weaknesses)

| Algorithm | Type | Strengths | Weaknesses |
|---|---|---|---|
| **Linear regression** | Regression | Simple, interpretable | Assumes linearity |
| **Logistic regression** | Classification | Probabilistic, fast, interpretable | Linear boundary only |
| **Decision tree** | Both | Interpretable, no scaling needed | Overfits easily |
| **Random forest** | Both | Robust, reduces variance (bagging) | Less interpretable, slower |
| **Gradient boosting / XGBoost** | Both | State-of-the-art on tabular data | Tuning-sensitive, sequential |
| **k-NN** | Both | No training, simple | Slow at inference, curse of dimensionality |
| **SVM** | Both | Effective in high dimensions | Scales poorly to huge datasets |
| **k-means** | Clustering | Fast, simple | Must pick k, assumes spherical clusters |
| **PCA** | Dim. reduction | Removes redundancy, denoises | Linear only, less interpretable |
| **Naive Bayes** | Classification | Fast, works with little data | Assumes feature independence |

**Ensembles** combine models to beat any single one:
- **Bagging** (e.g., random forest) — train models on bootstrap samples in parallel → reduces **variance**.
- **Boosting** (e.g., XGBoost, AdaBoost) — train models sequentially, each fixing the previous one's errors → reduces **bias**.
- **Stacking** — a meta-model learns to combine base models' predictions.

## Curse of dimensionality

As the number of features grows, data becomes sparse and distances lose meaning. Effects: models overfit, distance-based methods (k-NN) degrade, more data is needed. Mitigate with **dimensionality reduction (PCA)** and **feature selection**.

## Confusion matrix & metric derivation (preview)

For binary classification, every prediction is TP, FP, TN, or FN:

|  | Predicted + | Predicted − |
|---|---|---|
| **Actual +** | TP | FN |
| **Actual −** | FP | TN |

- **Accuracy** = (TP+TN)/total
- **Precision** = TP/(TP+FP) — trustworthiness of positive predictions
- **Recall** = TP/(TP+FN) — coverage of actual positives

Full treatment in [Evaluation metrics](../03-experimentation/evaluation-metrics.md).

## Exam signals

- Given symptoms ("high train accuracy, low test accuracy") → name **overfitting** and pick the mitigation.
- Distinguish **supervised vs unsupervised vs self-supervised**; know LLM pretraining is self-supervised.
- Know **L1 → sparsity/feature selection**, **L2 → weight shrinkage**.
- Know the **role of validation vs test** set and what **data leakage** is.
- Pick **precision/recall/F1 over accuracy** for imbalanced data.
- **Transfer learning / fine-tuning** = reuse pretrained model; efficient with less data/compute.
