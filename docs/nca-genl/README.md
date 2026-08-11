# NCA-GENL — Generative AI with LLMs (Associate) Study Guide

Exam-focused study material for the **NVIDIA-Certified Associate: Generative AI LLMs (NCA-GENL)** exam. Built for someone who is comfortable with the concepts and wants to **pass efficiently** — dense notes, the "why", flashcards, and practice questions, grounded in the official exam blueprint.

> Official exam page: <https://www.nvidia.com/en-us/learn/certification/generative-ai-llm-associate/>

## Exam at a glance

| Attribute | Detail |
|---|---|
| Level | Associate (entry-level) |
| Questions | 50–60 multiple-choice |
| Duration | 60 minutes (~1 min/question) |
| Delivery | Online, remotely proctored |
| Price | $125 USD |
| Prerequisite | Basic understanding of generative AI and LLMs |
| Validity | 2 years |

## Blueprint weights (what to prioritize)

The exam is weighted by domain. **Spend your time proportionally.**

| Weight | Domain | Section |
|---|---|---|
| **30%** | Core Machine Learning and AI Knowledge | [01 — Core ML & AI](01-core-ml-ai/ml-fundamentals.md) |
| **24%** | Software Development | [02 — Software Development](02-software-development/python-libraries.md) |
| **22%** | Experimentation | [03 — Experimentation](03-experimentation/experiment-design.md) |
| **14%** | Data Analysis and Visualization | [04 — Data Analysis & Viz](04-data-analysis-viz/data-preprocessing.md) |
| **10%** | Trustworthy AI | [05 — Trustworthy AI](05-trustworthy-ai/alignment.md) |

Topics NVIDIA lists explicitly: ML & neural-network fundamentals · prompt engineering · alignment · data analysis & visualization · experimentation · data preprocessing & feature engineering · experiment design · software development · Python libraries for LLMs · LLM integration & deployment.

## How to use this guide

1. **Read the domain notes** in weight order (start at 30%, end at 10%).
2. **Drill [flashcards](06-practice/flashcards.md)** for recall — active recall beats re-reading.
3. **Do [practice questions](06-practice/practice-questions.md)** per domain, then the [mock exam](06-practice/mock-exam.md) under timed conditions.
4. **Skim the [quick reference](06-practice/quick-reference.md)** the day before the exam.

Each note page ends with **"Exam signals"** — the specific things the question writers tend to test.

## Contents

### 01 — Core Machine Learning & AI Knowledge (30%)
| File | Summary |
|---|---|
| [ml-fundamentals.md](01-core-ml-ai/ml-fundamentals.md) | Supervised/unsupervised, bias-variance, over/underfitting, regularization |
| [neural-networks.md](01-core-ml-ai/neural-networks.md) | Neurons, activations, backprop, loss, optimizers, embeddings |
| [transformers-llms.md](01-core-ml-ai/transformers-llms.md) | Attention, transformer architecture, tokenization, decoding, LLM families |
| [prompt-engineering.md](01-core-ml-ai/prompt-engineering.md) | Zero/few-shot, CoT, RAG vs prompting, prompt patterns |

### 02 — Software Development (24%)
| File | Summary |
|---|---|
| [python-libraries.md](02-software-development/python-libraries.md) | PyTorch, Hugging Face, LangChain/LangGraph, NeMo, RAPIDS |
| [rag.md](02-software-development/rag.md) | Retrieval-augmented generation, embeddings, vector DBs |
| [llm-integration-deployment.md](02-software-development/llm-integration-deployment.md) | Inference, NIM/Triton, TensorRT-LLM, quantization, serving |

### 03 — Experimentation (22%)
| File | Summary |
|---|---|
| [experiment-design.md](03-experimentation/experiment-design.md) | Splits, cross-validation, A/B testing, hyperparameter search |
| [training-finetuning.md](03-experimentation/training-finetuning.md) | Pretraining, fine-tuning, PEFT/LoRA, RLHF, instruction tuning |
| [evaluation-metrics.md](03-experimentation/evaluation-metrics.md) | Accuracy/F1, perplexity, BLEU/ROUGE, LLM-as-judge |

### 04 — Data Analysis & Visualization (14%)
| File | Summary |
|---|---|
| [data-preprocessing.md](04-data-analysis-viz/data-preprocessing.md) | Cleaning, tokenization, feature engineering, scaling, splits |
| [data-analysis-visualization.md](04-data-analysis-viz/data-analysis-visualization.md) | EDA, pandas/cuDF, plotting, distributions, leakage |

### 05 — Trustworthy AI (10%)
| File | Summary |
|---|---|
| [alignment.md](05-trustworthy-ai/alignment.md) | RLHF, guardrails, instruction following, refusal |
| [trustworthy-ai.md](05-trustworthy-ai/trustworthy-ai.md) | Bias, hallucination, privacy, security, explainability |

### 06 — Practice
| File | Summary |
|---|---|
| [flashcards.md](06-practice/flashcards.md) | ~120 Q→A recall cards by domain |
| [practice-questions.md](06-practice/practice-questions.md) | ~60 MCQs with explanations |
| [mock-exam.md](06-practice/mock-exam.md) | 60-question timed mock + answer key |
| [quick-reference.md](06-practice/quick-reference.md) | One-page cram sheet |
| [glossary.md](06-practice/glossary.md) | Acronyms + definitions for every major exam concept (by domain) |

---

*Unofficial study material. Always cross-check against the current official NVIDIA exam page and study guide, since NVIDIA updates the blueprint periodically.*
