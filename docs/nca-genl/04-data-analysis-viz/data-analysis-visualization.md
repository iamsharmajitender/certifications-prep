# Data Analysis & Visualization

> Domain: **Data Analysis & Visualization (14%)**. Focus on EDA, the right chart for the data, distributions, and reading results.

## Exploratory Data Analysis (EDA)

The first step before modeling: understand the data's shape, quality, and relationships.

- **Summary statistics** — mean, median, mode, std, min/max, quartiles (`df.describe()`).
- **Distributions** — is data normal, skewed, multimodal? Detect outliers.
- **Missingness** — how much, where, and is it random?
- **Correlations** — relationships between features (correlation matrix / heatmap).
- **Class balance** — for classification targets.
- **Cardinality** — unique values per categorical feature.

Goal: form hypotheses, spot data-quality issues, and guide feature engineering — before touching a model.

## Descriptive statistics you must know

- **Mean** — average (sensitive to outliers).
- **Median** — middle value (robust to outliers).
- **Mode** — most frequent.
- **Variance / standard deviation** — spread.
- **Percentiles / quartiles / IQR** — distribution shape; IQR = Q3−Q1 for outlier detection.
- **Skewness** — asymmetry; **kurtosis** — tailedness.
- **Correlation** (Pearson: linear; Spearman: rank) ∈ [−1, 1]. **Correlation ≠ causation.**

## Choosing the right visualization

| Goal | Chart |
|---|---|
| **Distribution of one variable** | Histogram, density plot, **box plot** |
| **Compare categories** | Bar chart |
| **Relationship between two numerics** | **Scatter plot** |
| **Trend over time** | Line chart |
| **Correlations across features** | Heatmap |
| **Part-to-whole** | Pie/stacked bar (use sparingly) |
| **Distribution + outliers by group** | Box / violin plot |

Exam-style mappings:

- **Histogram** → distribution/frequency of a single variable.
- **Box plot** → median, quartiles, and **outliers**.
- **Scatter plot** → correlation/relationship between two variables.
- **Line chart** → time series/trend.
- **Heatmap** → correlation matrix / 2D density.

## Tools

- **pandas** — dataframes, aggregation, cleaning (`groupby`, `merge`, `describe`).
- **NumPy** — numerical arrays.
- **Matplotlib** — foundational plotting.
- **Seaborn** — statistical plots (built on Matplotlib) — distributions, heatmaps.
- **Plotly** — interactive charts.
- **RAPIDS cuDF** — GPU pandas for large data; **cuGraph** for graph analytics; **NetworkX** for graphs on CPU.

## Reading data honestly

- **Distributions:** normal vs skewed changes which stats (mean vs median) and transforms (log) to use.
- **Outliers:** decide if erroneous (remove) or genuine (keep/model).
- **Correlation vs causation** — a correlation doesn't prove one causes the other; confounders exist.
- **Simpson's paradox** — a trend in aggregate can reverse within subgroups.
- **Misleading visuals** — truncated axes, wrong chart types, cherry-picked ranges.
- **Sampling bias** — is the data representative of the population you'll serve?

## Analysis in the LLM context

- **Analyze prompts/outputs** — token length distributions, latency, cost per request.
- **Evaluate datasets** — class balance, duplication, quality, toxicity/PII rates.
- **Monitor production** — drift in inputs, quality metrics, user feedback distributions.
- **Embedding visualization** — project embeddings (t-SNE/UMAP) to inspect clusters/semantic structure.

## Distribution shapes and what they imply

- **Normal (Gaussian)** — symmetric bell curve; mean ≈ median. Many stats assume it.
- **Right-skewed (positive)** — long right tail (income, response times); **mean > median**. Consider log transform.
- **Left-skewed (negative)** — long left tail; **mean < median**.
- **Bimodal/multimodal** — multiple peaks; may indicate mixed subpopulations.
- **Uniform** — flat; all values equally likely.

The **empirical rule** for normal data: ~68% within 1σ, ~95% within 2σ, ~99.7% within 3σ. This underpins z-score outlier detection.

## Reading a box plot

A box plot encodes five numbers: min, Q1, median, Q3, max, plus outliers.
- **Box** = interquartile range (Q1→Q3), the middle 50%.
- **Line in box** = median.
- **Whiskers** = typically 1.5×IQR beyond the box.
- **Dots beyond whiskers** = outliers.
Great for comparing distributions across groups side by side.

## Correlation deeper

- **Pearson** — measures **linear** correlation; sensitive to outliers.
- **Spearman** — rank correlation; captures **monotonic** (not just linear) relationships; robust to outliers.
- A Pearson correlation near 0 doesn't mean "no relationship" — it means no *linear* one (could be U-shaped).
- **Multicollinearity** — highly correlated features can destabilize linear models; detect via correlation matrix / VIF.

## Choosing a chart by data types

| Data | Recommended chart |
|---|---|
| 1 numeric | Histogram, density, box plot |
| 1 categorical | Bar chart, count plot |
| 2 numeric | Scatter plot |
| Numeric over time | Line chart |
| Numeric by category | Grouped/box/violin plot |
| 2 categorical | Heatmap, stacked bar |
| Many features' correlations | Correlation heatmap |
| High-dim embeddings | t-SNE / UMAP scatter |

## Principles of honest visualization

- Start bar-chart axes at **zero**; truncated axes exaggerate differences.
- Match chart type to the question (don't use pie charts for many categories or trends).
- Label axes/units; avoid chartjunk and misleading color scales.
- Show uncertainty (error bars/CIs) where relevant.
- Beware **overplotting** on large scatter plots (use transparency/sampling/2D density).

## Statistical traps

- **Simpson's paradox** — an aggregate trend reverses within subgroups; always check for confounders.
- **Survivorship bias** — analyzing only "survivors" skews conclusions.
- **Sampling bias** — non-representative data → invalid generalization.
- **Confounding variable** — a hidden variable driving both things you think are related.
- **Cherry-picking / p-hacking** — selectively reporting favorable results.

## EDA workflow (concrete order)

1. Shape & types (`df.info()`, `df.shape`).
2. Summary stats (`df.describe()`).
3. Missingness (`df.isnull().sum()`).
4. Target distribution / class balance.
5. Univariate distributions (histograms, box plots).
6. Bivariate relationships (scatter, correlation heatmap, grouped stats).
7. Outlier & anomaly check.
8. Note hypotheses and data issues for the feature-engineering stage.

## Exam signals

- **Histogram = distribution; box plot = quartiles/outliers; scatter = relationship; line = trend; heatmap = correlations.**
- **Mean vs median** — median is outlier-robust; use it for skewed data.
- **Correlation ≠ causation**; correlation ∈ [−1, 1].
- **EDA precedes modeling**: understand distributions, missingness, balance, correlations.
- **pandas/Matplotlib/Seaborn** on CPU; **cuDF/cuGraph (RAPIDS)** for GPU-accelerated analysis.
