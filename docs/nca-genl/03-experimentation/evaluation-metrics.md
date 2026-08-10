# Evaluation & Metrics

> Domain: **Experimentation (22%)**. Know which metric fits which task — a frequent question type.

## Classification metrics

Built on the **confusion matrix** (TP, FP, TN, FN):

| Metric | Formula | Meaning |
|---|---|---|
| **Accuracy** | (TP+TN)/all | Overall correctness. **Misleading on imbalanced data.** |
| **Precision** | TP/(TP+FP) | Of predicted positives, how many are correct. Cost of **false positives**. |
| **Recall (sensitivity)** | TP/(TP+FN) | Of actual positives, how many found. Cost of **false negatives**. |
| **F1** | 2·P·R/(P+R) | Harmonic mean of precision & recall. Good for imbalance. |
| **ROC-AUC** | area under TPR-vs-FPR | Ranking quality across thresholds. |
| **PR-AUC** | area under precision-recall | Better than ROC-AUC for heavy imbalance. |

**Precision vs recall trade-off:**

- Optimize **recall** when missing positives is costly (cancer screening, fraud, safety).
- Optimize **precision** when false alarms are costly (spam filter marking real mail as spam).
- **F1** balances both.

## Regression metrics

| Metric | Note |
|---|---|
| **MSE** | Mean squared error; penalizes large errors heavily |
| **RMSE** | √MSE; same units as target |
| **MAE** | Mean absolute error; robust to outliers |
| **R²** | Proportion of variance explained (1 = perfect) |

## Language model & generation metrics

| Metric | Measures | Used for |
|---|---|---|
| **Perplexity** | How well a model predicts text (lower = better) | Language modeling quality |
| **BLEU** | n-gram precision vs references | Machine translation |
| **ROUGE** | n-gram/overlap recall vs references (ROUGE-N, ROUGE-L) | Summarization |
| **METEOR** | Synonyms/stemming-aware overlap | Translation |
| **BERTScore** | Semantic similarity via embeddings | Semantic-aware text eval |
| **Exact match / F1** | Token overlap with answer | QA |

**Perplexity** = exponentiated average cross-entropy; intuitively how "surprised" the model is. Lower is better. It measures fluency/modeling, **not** factual correctness.

BLEU/ROUGE rely on **reference texts** and reward n-gram overlap — they miss semantics and struggle to judge open-ended generation.

## Evaluating generative LLMs (hard problem)

Open-ended output has no single correct answer, so:

- **Human evaluation** — gold standard but slow/expensive; rate helpfulness, correctness, harmlessness.
- **LLM-as-a-judge** — use a strong LLM to score/compare outputs (scalable, but has biases: position, verbosity, self-preference).
- **Benchmarks** — MMLU (knowledge), HellaSwag, TruthfulQA (truthfulness), GSM8K (math), HumanEval (code), HELM/MT-Bench.
- **Task-specific metrics** — ROUGE for summaries, exact-match/F1 for QA, pass@k for code.
- **RAG-specific** — faithfulness/groundedness (is the answer supported by retrieved context?), context relevance, answer relevance.

## Quality dimensions to reason about

- **Correctness / factuality** (hallucination rate).
- **Relevance** to the query.
- **Coherence / fluency.**
- **Safety / toxicity / bias.**
- **Faithfulness** to provided sources (RAG).
- **Latency / cost** (operational).

## Worked confusion-matrix example

A model screens 1,000 emails; 100 are actually spam. It flags 90 emails as spam; 80 of those are truly spam.

- **TP = 80** (flagged spam, actually spam)
- **FP = 10** (flagged spam, actually not)
- **FN = 20** (missed spam)
- **TN = 890** (correctly not-spam)

Then:
- **Accuracy** = (80+890)/1000 = **97%** — looks great, but…
- **Precision** = 80/90 = **88.9%** — of flagged, how many were real spam.
- **Recall** = 80/100 = **80%** — of real spam, how many caught.
- **F1** = 2·(0.889·0.80)/(0.889+0.80) = **84.2%**.

Notice accuracy is inflated by the large TN count — on imbalanced data it hides the 20 missed spams. Precision/recall/F1 tell the real story.

## Threshold and the precision–recall trade-off

Classifiers output a probability; a **threshold** (default 0.5) converts it to a label.
- **Lower the threshold** → more positives → **recall ↑, precision ↓**.
- **Raise the threshold** → fewer positives → **precision ↑, recall ↓**.
- **ROC curve** plots TPR vs FPR across thresholds; **AUC** summarizes it (0.5 = random, 1.0 = perfect).
- **PR curve** plots precision vs recall; preferred for heavy class imbalance.

## Regression metric nuances

- **MSE** penalizes large errors quadratically → sensitive to outliers.
- **MAE** treats all errors linearly → robust to outliers.
- **RMSE** is in the target's units (interpretable).
- **R²** can be negative if the model is worse than predicting the mean.
- **MAPE** — percentage error, but blows up near zero values.

## LLM benchmark cheat sheet

| Benchmark | Tests |
|---|---|
| **MMLU** | Broad knowledge across 57 subjects |
| **HellaSwag** | Commonsense reasoning |
| **TruthfulQA** | Truthfulness / resisting false beliefs |
| **GSM8K** | Grade-school math (reasoning) |
| **HumanEval** | Code generation (pass@k) |
| **MT-Bench / Chatbot Arena** | Multi-turn chat quality (LLM-judge / human votes) |
| **HELM** | Holistic multi-metric evaluation |
| **ARC** | Science reasoning |

**pass@k** (code) = probability at least one of k sampled solutions passes the tests.

## LLM-as-a-judge: benefits and biases

- **Benefits** — scalable, cheap, correlates reasonably with humans for many tasks.
- **Biases to know:** **position bias** (favoring the first/second answer), **verbosity bias** (favoring longer answers), **self-enhancement bias** (favoring its own outputs), and sensitivity to formatting. Mitigate by randomizing order, using rubrics, and averaging.

## Evaluation pitfalls

- **Benchmark contamination** — test data leaked into training inflates scores.
- **Overfitting to a benchmark** — optimizing for a metric stops reflecting real quality (Goodhart's law).
- **Single-metric tunnel vision** — balance quality, safety, latency, and cost.
- **No confidence intervals** — report variance, not just point estimates.

## Choosing the right metric (decision guide)

| Situation | Metric |
|---|---|
| Imbalanced classification | F1, PR-AUC, recall (not accuracy) |
| Balanced classification | Accuracy, ROC-AUC |
| Regression | RMSE / MAE / R² |
| Translation | BLEU |
| Summarization | ROUGE |
| Language modeling | Perplexity |
| Open-ended generation | Human eval / LLM-as-judge / benchmarks |
| RAG | Faithfulness + relevance |

## Exam signals

- **Accuracy misleads on imbalanced data → use precision/recall/F1.**
- **Precision = FP cost; recall = FN cost; F1 = balance.**
- **Perplexity (lower better)** = language-model quality, not factuality.
- **BLEU → translation; ROUGE → summarization**; both need references and miss semantics.
- Open-ended generation → **human eval / LLM-as-judge / benchmarks**.
- RAG evaluation centers on **faithfulness/groundedness**.
