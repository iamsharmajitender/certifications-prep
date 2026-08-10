# Retrieval-Augmented Generation (RAG)

> Domain: **Software Development (24%)**. NVIDIA calls RAG out explicitly in the recommended materials ("What Is Retrieval-Augmented Generation?"). Expect multiple questions.

## What RAG is and why it exists

**RAG** augments an LLM's prompt with **relevant information retrieved from an external knowledge source** at query time.

It solves core LLM limitations:

- **Knowledge cutoff** — inject up-to-date info the model was never trained on.
- **Private/proprietary data** — the model never saw your internal docs.
- **Hallucination** — grounding answers in retrieved evidence reduces fabrication.
- **Attribution** — you can cite the source documents.
- **Cost** — cheaper and faster than retraining/fine-tuning to add knowledge.

**RAG vs fine-tuning (classic exam question):** use **RAG to add/refresh knowledge**; use **fine-tuning to change style/behavior/format**. RAG data updates instantly (just change the index); fine-tuned knowledge goes stale and is expensive to update.

## The RAG pipeline

### Indexing (offline)

1. **Ingest** documents (PDFs, wikis, DBs).
2. **Chunk** into passages (balance: too big = noisy/expensive; too small = loses context; often use overlap).
3. **Embed** each chunk with an **embedding model** → vectors.
4. **Store** vectors + metadata in a **vector database**.

### Retrieval + generation (online, per query)

5. **Embed the user query** with the same embedding model.
6. **Search** the vector DB for the top-k most similar chunks (usually **cosine similarity** / nearest neighbor).
7. **Augment** the prompt: `system + retrieved context + user question`.
8. **Generate** the grounded answer (ideally with citations).

```
Query ─► embed ─► vector search (top-k) ─► build prompt with context ─► LLM ─► grounded answer
                        ▲
        (offline) docs ─► chunk ─► embed ─► vector DB
```

## Embeddings & vector search

- **Embedding model** maps text → dense vector so semantically similar text is close.
- **Similarity metrics:** cosine similarity (most common), dot product, Euclidean.
- **ANN (approximate nearest neighbor)** algorithms (HNSW, IVF) make search fast at scale.
- **Vector databases:** FAISS (library), Milvus, Chroma, Pinecone, Weaviate, pgvector.

## Improving RAG quality

| Lever | Effect |
|---|---|
| **Chunk size & overlap** | Balance context vs precision |
| **Better embedding model** | More relevant retrieval |
| **Top-k tuning** | Too few = missing info; too many = noise + cost |
| **Re-ranking** | Re-score retrieved chunks with a cross-encoder for precision |
| **Hybrid search** | Combine keyword (BM25) + semantic (vector) |
| **Metadata filtering** | Restrict by source/date/permissions |
| **Query rewriting / HyDE** | Reformulate query for better recall |

**Common failure modes:** retrieving irrelevant chunks (bad embeddings/chunking), context window overflow (too many chunks), the model ignoring context, or answering from parametric memory instead of the retrieved evidence.

## RAG vs long context vs fine-tuning

| Approach | Adds fresh knowledge | Cost to update | Best when |
|---|---|---|---|
| **RAG** | Yes | Cheap (re-index) | Large/changing/private corpora, need citations |
| **Long context** (stuff docs in prompt) | Yes | Per-query token cost | Small, few documents |
| **Fine-tuning** | Bakes in (poorly for facts) | Expensive retrain | Style, tone, format, latency |

## Chunking strategies in depth

Chunking is the most impactful and most underrated RAG lever.

| Strategy | Description | When |
|---|---|---|
| **Fixed-size** | N tokens/characters per chunk | Simple baseline |
| **Fixed-size + overlap** | Chunks share boundary tokens (e.g., 10–20%) | Avoids splitting ideas across boundaries |
| **Sentence/paragraph** | Split on natural boundaries | Preserves meaning |
| **Recursive** | Split by structure (headings → paragraphs → sentences) | Structured docs |
| **Semantic** | Group by embedding similarity | Highest quality, more compute |
| **Document-aware** | Respect tables, code blocks, sections | Mixed-content docs |

Trade-off: **large chunks** give more context but dilute relevance and cost more tokens; **small chunks** are precise but can lose surrounding meaning. Overlap mitigates boundary loss.

## Similarity metrics (know the difference)

- **Cosine similarity** — angle between vectors; ignores magnitude. Most common for text embeddings.
- **Dot product** — cosine × magnitudes; used when magnitude carries meaning.
- **Euclidean (L2) distance** — straight-line distance; smaller = closer.

For normalized embeddings, cosine and dot product rank identically.

## Advanced RAG architecture

```
                 ┌─ query rewriting / expansion
User query ──────┤
                 └─ hybrid search (BM25 keyword + vector) ─► candidates
                                                              │
                                       re-ranking (cross-encoder) ─► top-k
                                                              │
                            prompt assembly (context + question + citations)
                                                              │
                                                          LLM ─► grounded answer ─► (optional) verify/critique
```

- **Hybrid search** — combine sparse (keyword/BM25) + dense (vector) retrieval; catches both exact terms and semantics.
- **Re-ranking** — a cross-encoder re-scores the query against each candidate for higher precision than the initial vector search.
- **Query transformation** — rewrite, expand, or generate a hypothetical answer (**HyDE**) to improve recall.
- **Multi-query** — issue several query variants and merge results.
- **Agentic RAG** — an agent decides *whether* and *what* to retrieve, possibly iterating.

## Embedding models

- Turn text into fixed-length vectors; **bi-encoders** (e.g., sentence-transformers, NeMo Retriever, `e5`, `bge`) embed query and docs independently → fast.
- **Cross-encoders** jointly encode query+doc → more accurate but slow; used for **re-ranking**, not first-pass retrieval.
- Choose an embedding model matched to your domain and language; the **same model** must embed both documents and queries.

## Evaluating RAG (the "RAG triad")

1. **Context relevance** — are the retrieved chunks relevant to the query? (retrieval quality)
2. **Faithfulness / groundedness** — is the answer supported by the retrieved context (no hallucination)?
3. **Answer relevance** — does the answer actually address the question?

Tools like Ragas and LLM-as-judge automate these. Retrieval metrics also include **recall@k**, **precision@k**, and **MRR/NDCG**.

## When RAG underperforms — debugging checklist

| Symptom | Likely cause | Fix |
|---|---|---|
| Answer ignores context | Prompt weak / model over-relies on parametric memory | Strengthen "use only context" instruction |
| Retrieved chunks irrelevant | Bad embeddings / chunking / no re-ranking | Better embedder, tune chunking, add re-ranker |
| Missing info | Top-k too low / recall poor | Increase k, hybrid search, query expansion |
| Too much noise / cost | Top-k too high | Lower k, re-rank, tighter chunks |
| Answer contradicts sources | No faithfulness check | Add citations + verification step |

## NVIDIA angle

NVIDIA promotes RAG via **NIM microservices**, **NeMo Retriever** (embedding + reranking), and blueprints. You don't need product depth, but recognize that NVIDIA offers optimized embedding/retrieval/inference microservices for enterprise RAG.

## Exam signals

- **RAG = retrieve relevant external context → add to prompt → generate grounded answer.**
- RAG **reduces hallucination**, handles **knowledge cutoff** and **private data**, enables **citations**.
- **Use RAG for knowledge, fine-tuning for behavior/style.**
- Pipeline order: **chunk → embed → store; query → embed → search top-k → augment → generate.**
- Same embedding model must be used for documents and queries; **cosine similarity** compares them.
- Vector DB stores embeddings; ANN makes search scale.
