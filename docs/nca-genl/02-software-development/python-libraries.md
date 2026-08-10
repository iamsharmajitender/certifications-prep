# Python Libraries for LLMs

> Domain: **Software Development (24%)**. NVIDIA explicitly lists "Python libraries for LLMs." Know *what each library is for* and the typical workflow — not deep API trivia.

## The ecosystem map

| Library | Role |
|---|---|
| **PyTorch** | Core deep-learning framework (tensors, autograd, GPU). Most LLMs are built/trained in PyTorch. |
| **Hugging Face Transformers** | Load/run/fine-tune pretrained models via a unified API (`AutoModel`, `AutoTokenizer`, `pipeline`). |
| **Hugging Face Datasets / Tokenizers** | Efficient dataset loading and fast tokenization. |
| **Hugging Face PEFT** | Parameter-efficient fine-tuning (LoRA, QLoRA, adapters). |
| **Hugging Face Accelerate / TRL** | Multi-GPU training; TRL for SFT/RLHF/DPO. |
| **LangChain** | Orchestrate LLM workflows: chains, prompts, memory, tools, retrievers. |
| **LangGraph** | Build stateful, graph-based agents/pipelines (branches, loops, state). |
| **LlamaIndex** | Data framework for RAG (ingestion, indexing, retrieval). |
| **NVIDIA NeMo** | End-to-end framework to build, train, customize, and deploy LLMs/speech models. |
| **RAPIDS (cuDF, cuML, cuGraph)** | GPU-accelerated data science: cuDF ≈ pandas, cuML ≈ scikit-learn, cuGraph ≈ NetworkX. |
| **Vector DBs** (FAISS, Milvus, Chroma, Pinecone) | Store & search embeddings for RAG. |
| **NumPy / pandas / scikit-learn / Matplotlib** | Classic data + ML + plotting stack. |

## Hugging Face Transformers — the workhorse

Typical inference pattern:

```python
from transformers import AutoTokenizer, AutoModelForCausalLM

tokenizer = AutoTokenizer.from_pretrained("model-name")
model = AutoModelForCausalLM.from_pretrained("model-name")

inputs = tokenizer("Translate to French: Hello", return_tensors="pt")
outputs = model.generate(**inputs, max_new_tokens=50, temperature=0.7)
print(tokenizer.decode(outputs[0], skip_special_tokens=True))
```

The high-level `pipeline` API wraps this:

```python
from transformers import pipeline
generator = pipeline("text-generation", model="gpt2")
generator("Once upon a time", max_new_tokens=30)
```

Key classes to recognize:

- `AutoTokenizer` — text ↔ token IDs.
- `AutoModelForCausalLM` (generation), `AutoModelForSequenceClassification` (classification), `AutoModelForSeq2SeqLM` (translation/summarization), `AutoModel` (raw embeddings/encoder).
- `Trainer` / `TrainingArguments` — training loop abstraction.
- `model.generate()` — decoding (accepts temperature, top_k, top_p, num_beams, max_new_tokens).

## LangChain / LangGraph — orchestration

**LangChain** composes LLM apps from building blocks:

- **Prompts / PromptTemplates** — parameterized prompts.
- **Chains** — sequence LLM calls and logic.
- **Memory** — carry conversation state across turns.
- **Retrievers + vector stores** — the RAG backbone.
- **Tools / agents** — let the LLM call functions/APIs.
- **Output parsers** — coerce output into structured formats.

**LangGraph** adds **stateful, cyclic graphs** — better for agents that loop, branch, and maintain state (vs LangChain's mostly linear chains). NVIDIA's RAD-LLM course highlights LangChain + LangGraph for "orchestrating data pipelines and environment-enabled agents."

## PyTorch essentials

- **Tensors** — n-dimensional arrays on CPU/GPU (`.to("cuda")`).
- **autograd** — automatic differentiation for backprop.
- **`nn.Module`** — base class for models.
- **Optimizers** (`torch.optim.AdamW`), **loss functions** (`nn.CrossEntropyLoss`).
- Training loop: forward → loss → `loss.backward()` → `optimizer.step()` → `optimizer.zero_grad()`.
- **Mixed precision** (`torch.cuda.amp`) for speed/memory.

## RAPIDS — GPU data science (NVIDIA-specific)

Drop-in, GPU-accelerated equivalents of the PyData stack:

| CPU library | RAPIDS GPU equivalent |
|---|---|
| pandas | **cuDF** |
| scikit-learn | **cuML** |
| NetworkX | **cuGraph** |
| NumPy | CuPy |

Used with **Dask** for multi-GPU scaling and **XGBoost** for GPU-accelerated gradient boosting. Exam framing: RAPIDS lets you do data prep, feature engineering, and classic ML **on the GPU** for massive speedups.

## A complete fine-tuning sketch (Hugging Face + PEFT)

You don't need to memorize APIs, but recognize the shape of a LoRA fine-tune:

```python
from transformers import AutoModelForCausalLM, AutoTokenizer, TrainingArguments, Trainer
from peft import LoraConfig, get_peft_model

model = AutoModelForCausalLM.from_pretrained("base-model")
tokenizer = AutoTokenizer.from_pretrained("base-model")

lora = LoraConfig(r=8, lora_alpha=16, target_modules=["q_proj", "v_proj"],
                  lora_dropout=0.05, task_type="CAUSAL_LM")
model = get_peft_model(model, lora)          # freezes base, adds small adapters
model.print_trainable_parameters()            # e.g. 0.1% of params trainable

args = TrainingArguments(output_dir="out", per_device_train_batch_size=4,
                         learning_rate=2e-4, num_train_epochs=3, fp16=True)
Trainer(model=model, args=args, train_dataset=ds, tokenizer=tokenizer).train()
```

Key takeaways: `get_peft_model` freezes the base and trains tiny adapters; `fp16` uses mixed precision; only a fraction of parameters are updated.

## A minimal RAG sketch (LangChain-style)

```python
from langchain_community.vectorstores import FAISS
from langchain_huggingface import HuggingFaceEmbeddings

emb = HuggingFaceEmbeddings(model_name="sentence-transformers/all-MiniLM-L6-v2")
store = FAISS.from_texts(chunks, emb)          # index chunks
retriever = store.as_retriever(search_kwargs={"k": 4})

docs = retriever.invoke(user_question)         # top-4 relevant chunks
context = "\n\n".join(d.page_content for d in docs)
prompt = f"Use the context to answer.\nContext:\n{context}\n\nQ: {user_question}"
answer = llm.invoke(prompt)
```

Same embedding model indexes documents and encodes the query; retrieve top-k; stuff into the prompt.

## Classic data/ML stack (still tested)

| Library | Role |
|---|---|
| **NumPy** | N-dimensional arrays, vectorized math |
| **pandas** | DataFrames: load/clean/aggregate tabular data |
| **scikit-learn** | Classic ML: models, preprocessing, metrics, `train_test_split`, pipelines |
| **Matplotlib / Seaborn** | Plotting and statistical visualization |
| **SentencePiece / tokenizers** | Subword tokenization |

`scikit-learn` patterns worth recognizing: `train_test_split`, `StandardScaler`, `fit`/`transform`/`predict`, `Pipeline`, `cross_val_score`, `GridSearchCV`.

## Choosing the right tool (decision guide)

| Need | Reach for |
|---|---|
| Load/run a pretrained model | Hugging Face Transformers |
| Custom training loop / research | PyTorch |
| Efficiently fine-tune a big model | PEFT (LoRA/QLoRA) + Transformers/TRL |
| RLHF/DPO/SFT training | TRL |
| Build a RAG/chatbot pipeline | LangChain / LlamaIndex |
| Stateful multi-step agent | LangGraph |
| GPU-accelerate pandas/sklearn | RAPIDS (cuDF/cuML) |
| Store & search embeddings | FAISS / Milvus / Chroma |
| NVIDIA end-to-end build+deploy | NeMo + NIM/Triton/TensorRT-LLM |

## NVIDIA NeMo

Framework for **building, training, fine-tuning, and deploying** generative AI (LLMs, speech, multimodal). Supports large-scale training (Megatron), PEFT, and integrates with NVIDIA inference stack (NIM/Triton/TensorRT-LLM). Recognize it as NVIDIA's end-to-end LLM development framework.

**NeMo Guardrails** (related but distinct) is the toolkit for adding programmable safety/topical/security rails around an LLM app — see [Alignment](../05-trustworthy-ai/alignment.md).

## Exam signals

- **PyTorch = training framework; Hugging Face Transformers = load/run/fine-tune pretrained models.**
- `AutoModelForCausalLM` + `AutoTokenizer` + `.generate()` is the standard generation pattern.
- **LangChain orchestrates LLM workflows; LangGraph adds stateful/graph agents; LlamaIndex specializes in RAG data.**
- **PEFT/LoRA** = parameter-efficient fine-tuning library.
- **RAPIDS = GPU pandas/sklearn (cuDF/cuML/cuGraph)**; NeMo = NVIDIA's LLM framework.
- Vector DBs (FAISS/Milvus/Chroma) store embeddings for retrieval.
