# Data Preprocessing & Feature Engineering

> Domain: **Data Analysis & Visualization (14%)**. NVIDIA lists "data preprocessing and feature engineering." Good data beats clever models — a recurring theme.

## Why preprocessing matters

**"Garbage in, garbage out."** Model quality is capped by data quality. Most real-world ML/LLM effort is data work: cleaning, transforming, and structuring inputs.

## Data cleaning

| Issue | Handling |
|---|---|
| **Missing values** | Drop rows/cols, or **impute** (mean/median/mode, forward-fill, model-based) |
| **Duplicates** | Deduplicate (critical for LLM training corpora) |
| **Outliers** | Detect (z-score, IQR); cap/clip, transform, or remove if erroneous |
| **Inconsistent formats** | Normalize dates, units, casing, encodings |
| **Noise / irrelevant data** | Filter; for text: strip boilerplate, HTML, PII |

**Impute on training statistics only**, then apply to validation/test — computing them on the full dataset causes **leakage**.

## Feature scaling / normalization

Many algorithms (and gradient descent) are sensitive to feature scale.

| Method | Formula | Result |
|---|---|---|
| **Normalization (Min-Max)** | (x−min)/(max−min) | Range [0, 1] |
| **Standardization (Z-score)** | (x−μ)/σ | Mean 0, std 1 |
| **Robust scaling** | uses median/IQR | Outlier-resistant |

Fit the scaler on **train**, transform all splits with it. Tree-based models (XGBoost, random forest) don't require scaling; linear models, SVMs, and neural nets do.

## Encoding categorical variables

- **One-hot encoding** — a binary column per category (no ordinal assumption; can explode dimensionality).
- **Label/ordinal encoding** — integer per category (implies order — only for ordinal data).
- **Target/mean encoding** — encode by target statistics (risk of leakage; use CV).
- **Embeddings** — learned dense vectors for high-cardinality/text categories.

## Feature engineering

Creating better inputs from raw data:

- **Derived features** — ratios, differences, aggregations, date parts (day-of-week).
- **Binning/discretization** — continuous → buckets.
- **Interaction features** — combine variables.
- **Dimensionality reduction** — **PCA**, t-SNE/UMAP (viz), feature selection.
- **Feature selection** — remove redundant/irrelevant features (L1, importance, correlation).

Good features often matter more than model choice for tabular data.

## Text preprocessing for NLP/LLMs

- **Cleaning** — lowercasing (sometimes), removing HTML/URLs/PII, unicode normalization, deduplication.
- **Classic NLP** — tokenization, **stop-word removal**, **stemming/lemmatization** (reduce to root forms), n-grams.
- **Modern LLMs** — **subword tokenization (BPE/WordPiece)**; much of the classic cleaning (stemming/stop-words) is skipped since transformers handle raw-ish text.
- **Representations** — Bag-of-Words / TF-IDF (classic) vs **embeddings** (modern, semantic).
- **Data quality for pretraining** — dedup, quality filtering, toxicity/PII filtering, dedup near-duplicates.

## Handling imbalanced data

- **Resampling** — oversample minority (**SMOTE**), undersample majority.
- **Class weights** — penalize minority errors more.
- **Right metrics** — F1/PR-AUC, not accuracy.

## GPU-accelerated preprocessing (NVIDIA angle)

**RAPIDS cuDF** provides pandas-like data manipulation **on the GPU**; **cuML** for GPU ML; **Dask cuDF** for larger-than-memory / multi-GPU. Apache Arrow is the in-memory columnar format underneath. Framing: preprocess massive datasets far faster on GPUs.

## Missing data in depth

- **Types:** MCAR (missing completely at random), MAR (missing at random given other features), MNAR (missing not at random — the missingness itself carries information).
- **Deletion:** listwise (drop rows) or drop columns with too many missing values — simple but loses data.
- **Imputation:** mean/median (numeric), mode (categorical), forward/backward fill (time series), KNN or model-based imputation.
- **Missingness indicator:** add a binary "was_missing" feature — sometimes the fact that a value is missing is predictive.
- Always compute imputation statistics on **train only**.

## Encoding categorical variables — expanded

| Method | Best for | Risk |
|---|---|---|
| **One-hot** | Low-cardinality nominal | Dimensionality explosion at high cardinality |
| **Label/ordinal** | Truly ordered categories | Implies false order if nominal |
| **Target/mean encoding** | High-cardinality | **Leakage** — must use CV/smoothing |
| **Frequency/count encoding** | High-cardinality | Collisions between equally frequent categories |
| **Hashing** | Very high cardinality | Hash collisions |
| **Embeddings** | Text / high-cardinality in deep models | Needs training |

## Feature scaling — when it matters

| Needs scaling | Doesn't need scaling |
|---|---|
| Linear/logistic regression | Decision trees |
| SVM, k-NN | Random forest |
| Neural networks | Gradient boosting (XGBoost) |
| PCA, k-means | Naive Bayes |

Distance- and gradient-based methods are scale-sensitive; tree-based splits are not.

## The NLP text pipeline (classic → modern)

**Classic pipeline:** raw text → normalize (lowercase, strip punctuation/HTML) → tokenize → remove stop words → stem/lemmatize → vectorize (Bag-of-Words / TF-IDF) → model.

- **Stemming** — crude chopping to a root ("running"→"run", "studies"→"studi"). Fast, can be wrong.
- **Lemmatization** — dictionary-based reduction to a valid base form ("better"→"good"). Slower, accurate.
- **Stop words** — very common words ("the", "is") often removed in classic NLP.
- **n-grams** — sequences of n tokens capture local word order.
- **TF-IDF** — weights terms by how frequent in a document but rare across the corpus → highlights distinctive words.

**Modern LLM pipeline:** raw text → **subword tokenization (BPE/WordPiece)** → model. Transformers handle raw-ish text, so stemming/stop-word removal are usually **skipped** — they'd destroy information the model uses.

## Data quality for LLM training corpora

Large-scale pretraining/fine-tuning data needs:
- **Deduplication** (exact + near-duplicate) — duplicates cause memorization and waste compute.
- **Quality filtering** — remove boilerplate, spam, gibberish, low-quality text.
- **Toxicity/PII filtering** — strip harmful content and personal data.
- **Decontamination** — remove evaluation/benchmark data to avoid inflated scores.
- **Language/domain filtering** — keep target languages/domains.

Data quality is one of the biggest drivers of final model quality.

## Handling outliers

- **Detect:** z-score (>3σ), IQR rule (outside Q1−1.5·IQR or Q3+1.5·IQR), visualization (box plots).
- **Treat:** remove (if clearly erroneous), cap/winsorize, transform (log), or keep and use robust methods.
- Don't blindly delete — genuine extreme values can be the most important signal (fraud, failures).

## Feature engineering examples

- **Datetime** → day-of-week, month, is_weekend, hour, time-since-event.
- **Text** → length, keyword flags, sentiment score, embeddings.
- **Numeric** → ratios, log transforms (for skew), binning, polynomial/interaction terms.
- **Aggregations** → per-group mean/count (with care to avoid leakage).

## The golden rule: fit on train only

Any transformation that **learns from data** (scaler, imputer, encoder stats, vocabulary, PCA) must be **fit on the training split** and merely **applied** to validation/test. Doing otherwise leaks information and inflates scores.

## Exam signals

- **Normalization = [0,1] (min-max); standardization = mean 0/std 1 (z-score).** Fit on train only.
- **One-hot for nominal; label/ordinal only for ordered categories.**
- **Impute missing values; dedup; handle outliers.** Garbage in → garbage out.
- **Stemming/lemmatization/stop-words** are classic NLP; LLMs use **subword tokenization** instead.
- Imbalance → **resampling/SMOTE/class weights + F1**.
- **RAPIDS cuDF/cuML** = GPU-accelerated preprocessing/ML.
