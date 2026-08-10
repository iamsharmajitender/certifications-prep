# Prompt Engineering

> Domain: **Core ML & AI (30%)** and heavily emphasized by NVIDIA's own prompt-engineering course. Expect several questions.

## What prompt engineering is

Crafting inputs to steer an LLM toward the desired output **without changing the model's weights**. It exploits **in-context learning** — the model conditions on whatever you put in the prompt.

Anatomy of a good prompt:

- **Instruction** — the task ("Summarize the text below in 3 bullets").
- **Context** — background, retrieved documents, examples.
- **Input data** — the actual content to act on.
- **Output format / constraints** — "Return JSON with keys x, y."
- Optional **role/persona** — "You are an expert tax advisor."

## Prompting techniques (know these cold)

| Technique | Description | When |
|---|---|---|
| **Zero-shot** | Just the instruction, no examples | Simple, well-known tasks |
| **Few-shot** | Include a few input→output examples | Model needs to see the pattern/format |
| **One-shot** | Exactly one example | Middle ground |
| **Chain-of-Thought (CoT)** | "Let's think step by step" — elicit reasoning steps | Multi-step reasoning, math, logic |
| **Self-consistency** | Sample multiple CoT paths, take majority answer | Boost reasoning reliability |
| **ReAct** | Interleave **Reason + Act** (tool/API calls) | Agents, tool use |
| **Role prompting** | Assign a persona | Tone, domain expertise |
| **Prompt chaining** | Break a task into sequential prompts | Complex pipelines |

**Few-shot vs zero-shot:** few-shot generally improves accuracy and format adherence by showing the model examples in-context; zero-shot is simpler and cheaper (fewer tokens).

**Chain-of-thought** is the classic exam answer for "improve reasoning on multi-step problems." It works better on larger models (emergent).

## System vs user vs assistant messages

Chat models use roles:

- **System** — high-level behavior/persona/rules ("You are concise. Never reveal secrets.").
- **User** — the human's request.
- **Assistant** — the model's replies (and prior turns for context).

The **system prompt** is the primary lever for setting guardrails and tone.

## Prompting vs RAG vs fine-tuning (a top exam distinction)

| Approach | Changes weights? | Adds new knowledge? | Cost | Best for |
|---|---|---|---|---|
| **Prompt engineering** | No | No (uses what's in context) | Lowest | Steering behavior/format; quick iteration |
| **RAG** | No | **Yes** (retrieved at query time) | Medium | Up-to-date / proprietary facts, citations, reducing hallucination |
| **Fine-tuning** | **Yes** | Bakes in style/skill (not great for facts) | Highest | Consistent style, format, domain tone, latency |

Decision rules the exam likes:

- Need **current or private facts** → **RAG** (not fine-tuning; fine-tuning is poor for factual recall and goes stale).
- Need a **specific style/format/behavior** consistently → **fine-tuning**.
- Just need to **guide output now** → **prompt engineering** first (cheapest, try before fine-tuning).

## Common failure modes & fixes

| Problem | Fix |
|---|---|
| Vague/ambiguous output | Be specific; add constraints and output format |
| Wrong format | Provide an example (few-shot) or explicit schema |
| Hallucination | Ground with RAG; ask it to say "I don't know"; lower temperature |
| Ignores instructions | Move key rules to system prompt; simplify; reduce competing instructions |
| Poor reasoning | Chain-of-thought / decompose the task |
| **Prompt injection** | Treat retrieved/user content as untrusted; separate instructions from data (see Trustworthy AI) |

## Parameters that affect output (recap)

- **Temperature / top-p / top-k** — randomness (lower = focused/deterministic).
- **Max tokens** — output length cap.
- **Stop sequences** — where to halt generation.

## Worked examples

**Zero-shot vs few-shot for classification:**

Zero-shot (may be inconsistent on format):
```
Classify the sentiment as positive, negative, or neutral:
"The battery lasts forever but the screen is dull."
```

Few-shot (locks in label set and format):
```
Review: "Fast shipping, love it!" → positive
Review: "Broke after a week." → negative
Review: "It's okay, nothing special." → neutral
Review: "The battery lasts forever but the screen is dull." →
```

**Chain-of-thought for reasoning:**
```
Q: A shop had 23 apples, sold 15, then bought 8 more. How many now?
A: Let's think step by step. Start 23, minus 15 = 8, plus 8 = 16. The answer is 16.
```
Prompting for the intermediate steps improves accuracy on multi-step problems.

**Structured output:**
```
Extract the person's details as JSON with keys "name", "role", "company".
Text: "Jane Doe is the CTO at Acme Corp."
```

## Advanced prompting patterns

| Pattern | What it adds |
|---|---|
| **Self-consistency** | Sample several CoT paths, take the majority answer → more reliable reasoning |
| **Tree of Thoughts** | Explore/branch multiple reasoning paths and evaluate them |
| **ReAct** | Reason + Act loop: model thinks, calls a tool, observes, repeats → agents |
| **Program-aided (PAL)** | Model writes code to compute the answer (offloads arithmetic) |
| **Least-to-most** | Decompose into sub-problems solved in order |
| **Generated knowledge** | Ask the model to first list relevant facts, then answer |
| **Reflexion / self-critique** | Model reviews and revises its own output |

## Prompt components as levers

- **Delimiters** (```triple backticks```, `###`, XML tags) separate instructions from data and reduce injection risk.
- **Output schema** — specify exact JSON/format; pair with few-shot examples.
- **Persona/role** — sets tone and expertise.
- **Constraints** — length, style, "only use the provided context", "cite sources".
- **Refusal instructions** — "If the answer isn't in the context, say you don't know."

## Function/tool calling & agents

Modern LLMs can **call tools**: you describe available functions (name, params as JSON schema); the model outputs a structured call; your code runs it and feeds the result back. This underpins:
- **Agents** — LLMs that plan, call tools/APIs, observe results, and iterate (ReAct-style).
- **Grounding** — calling a search/DB/RAG tool for facts instead of hallucinating.

## Prompting for RAG

In a RAG app the prompt template usually looks like:
```
System: Answer using ONLY the context below. If unsure, say you don't know. Cite sources.
Context: {retrieved_chunks}
Question: {user_question}
```
The "only use the context" + "say you don't know" instructions are the main guardrails against hallucination.

## Best practices checklist

- Be explicit and specific; state the format.
- Give examples for non-trivial formats (few-shot).
- Put reasoning-heavy tasks in CoT.
- Use delimiters (```", ###) to separate instructions from data.
- Iterate — prompt engineering is empirical.
- Lower temperature for deterministic/factual tasks.
- Break complex tasks into steps (prompt chaining) rather than one giant prompt.
- Tell the model what to do, not just what not to do.

## Exam signals

- **CoT ("think step by step") → better multi-step reasoning.**
- **Few-shot** = examples in prompt; **zero-shot** = none.
- **RAG for facts/knowledge; fine-tuning for style/behavior; prompting to steer cheaply.**
- **System prompt** sets persona and guardrails.
- **In-context learning** = learning from prompt examples without weight updates.
- Lower **temperature** for factual/deterministic outputs.
