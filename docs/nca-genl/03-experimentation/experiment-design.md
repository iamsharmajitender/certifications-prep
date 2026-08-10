# Experiment Design

> Domain: **Experimentation (22%)**. This is about doing ML *rigorously*: splits, validation, tuning, and comparison.

## Data splitting

| Split | Purpose |
|---|---|
| **Train** | Fit model parameters |
| **Validation (dev)** | Tune hyperparameters, model selection, early stopping |
| **Test** | Final unbiased performance estimate — use once |

Common ratios: 60/20/20 or 70/15/15. Split **before** any preprocessing that learns from data (scaling, imputation, vocabulary) to avoid **data leakage**.

- **Stratified split** — preserve class proportions (important for imbalanced data).
- **Time-based split** — for time series, train on past, test on future (never shuffle randomly).

## Cross-validation

Better use of limited data than a single split.

- **k-fold CV:** split into k folds; train on k−1, validate on 1; rotate; average the score. Typical k=5 or 10.
- **Stratified k-fold:** keeps class balance per fold.
- **Leave-one-out (LOOCV):** k = n; expensive, low bias/high variance.
- Gives a **more robust estimate** of generalization and its variance.
- Still keep a **held-out test set** for the final check.

## Hyperparameter tuning

| Method | Description |
|---|---|
| **Grid search** | Exhaustively try all combinations. Simple, expensive, curse of dimensionality. |
| **Random search** | Sample random combinations. Often more efficient than grid for the same budget. |
| **Bayesian optimization** | Model the objective, pick promising points (Optuna, Hyperopt). Sample-efficient. |
| **Successive halving / Hyperband** | Allocate more budget to promising configs. |

Tune on **validation** (or CV), never on test. Typical LLM hyperparameters: learning rate, batch size, epochs, warmup steps, LoRA rank/alpha, weight decay, dropout.

## A/B testing (online experimentation)

Compare two variants (A = control, B = treatment) with **live traffic**, randomly assigned.

- Define a **primary metric** and **hypothesis** up front.
- Ensure **randomization** and enough **sample size / statistical power**.
- Check **statistical significance** (p-value, confidence intervals) before concluding.
- Watch for **novelty effects** and **peeking** (stopping early inflates false positives).
- Offline metrics (accuracy) don't always predict online outcomes (engagement) → validate online.

## Reproducibility & experiment tracking

- **Set random seeds**; log data version, code version, hyperparameters, environment.
- **Track experiments** (Weights & Biases, MLflow, TensorBoard): metrics, artifacts, configs.
- **Version data and models** so results can be reproduced and compared.
- **Change one variable at a time** (controlled experiments) to attribute effects.

## Baselines & ablations

- Always establish a **baseline** (simple model / current system) to beat.
- **Ablation study:** remove/alter one component to measure its contribution.
- Compare against the baseline on the **same held-out data** and metric.

## Avoiding common pitfalls

| Pitfall | Consequence | Guard |
|---|---|---|
| **Data leakage** | Overoptimistic scores | Fit preprocessing on train only; split first |
| **Tuning on test** | Overfit to test; invalid estimate | Use validation/CV |
| **Ignoring class imbalance** | Misleading accuracy | Stratify; use F1/PR-AUC |
| **Too-small test set** | Noisy estimate | Adequate size / CV |
| **p-hacking / peeking** | False positives | Pre-register metric; fixed sample size |
| **Train/serve skew** | Prod ≠ eval | Same preprocessing in both |

## Statistical concepts you should recognize

- **Population vs sample** — you estimate population behavior from a sample; bias/variance of that estimate matters.
- **Null vs alternative hypothesis** — A/B testing tests whether the treatment differs from control.
- **p-value** — probability of observing the data (or more extreme) if the null were true. **p < 0.05** is a common significance threshold. A small p-value suggests the effect is unlikely due to chance.
- **Confidence interval** — a range that likely contains the true value (e.g., 95% CI).
- **Type I error (false positive)** — declaring an effect that isn't real. **Type II error (false negative)** — missing a real effect.
- **Statistical power** — probability of detecting a real effect; increases with sample size and effect size.
- **Effect size** — magnitude of the difference (statistical significance ≠ practical significance).
- **Multiple comparisons** — testing many hypotheses inflates false positives (correct with Bonferroni, etc.).

## Cross-validation variants

| Variant | Use |
|---|---|
| **k-fold** | General purpose (k=5 or 10) |
| **Stratified k-fold** | Classification with class imbalance |
| **Leave-one-out (LOOCV)** | Very small datasets; expensive |
| **Group k-fold** | Keep related samples (same user/patient) in one fold to prevent leakage |
| **Time-series split (rolling/expanding window)** | Temporal data; always train on past, validate on future |
| **Nested CV** | Unbiased performance when you also tune hyperparameters (outer loop = eval, inner loop = tuning) |

**Nested CV** matters when you both tune and estimate performance: tuning inside the same CV that reports the score leaks and inflates results.

## Overfitting the validation set

Tuning too aggressively against a single validation set overfits *to it*. Guards: use **CV** (average over folds), keep a truly held-out **test set**, limit the number of tuning rounds, and prefer **nested CV** when reporting.

## Experiment tracking in practice

Log, per run: hyperparameters, code/git commit, dataset version, random seed, environment, metrics over time, and artifacts (model, plots). Tools: **Weights & Biases, MLflow, TensorBoard, Neptune**. Benefits: reproducibility, comparison across runs, and audit trail.

## Designing an LLM experiment (concrete)

Say you're choosing between two prompts or two fine-tunes:

1. **Hypothesis** — "Prompt B improves answer faithfulness over Prompt A."
2. **Fixed eval set** — a representative, held-out set of queries with references or rubrics.
3. **Metric** — faithfulness (LLM-as-judge) + task accuracy; pre-register it.
4. **Control confounders** — same model, temperature, and decoding settings; change one variable.
5. **Repeat** — sampling is stochastic; average over multiple runs/seeds.
6. **Significance** — is the difference beyond noise, or within run-to-run variance?
7. **Online validation** — if offline wins, confirm with an A/B test on real traffic.

## Offline vs online evaluation

- **Offline** — on a fixed dataset (fast, cheap, reproducible, but may not reflect real usage).
- **Online** — live A/B test with real users (reflects true impact but slow, risky, and needs traffic).
Best practice: gate changes with offline metrics, then confirm with a controlled online test.

## Exam signals

- **Validation tunes; test is the final one-time check.** Split before preprocessing to prevent **leakage**.
- **k-fold CV** gives robust estimates on limited data; **stratify** for imbalance; **time-split** for time series.
- **Grid vs random vs Bayesian** search; random often beats grid per unit compute.
- **A/B testing** needs randomization, a predefined metric, and statistical significance.
- Reproducibility = **seeds + tracking + versioning + one variable at a time**; always compare to a **baseline**.
