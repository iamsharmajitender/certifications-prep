# Multi-Agent Orchestration

> Domain: **Agentic Architecture (27%)** · Tasks 1.2–1.3, 1.6  
> Core pattern: **hub-and-spoke** coordinator + specialized subagents with **isolated** context.

## Hub-and-spoke (default architecture)

```
                    ┌─────────────┐
                    │ Coordinator │  ← decompose, route, aggregate, errors, refine
                    └──────┬──────┘
           ┌───────────────┼───────────────┐
           ▼               ▼               ▼
      Web search      Doc analysis      Synthesis
      (isolated)      (isolated)        (isolated)
```

| Rule | Detail |
|---|---|
| All inter-agent communication | Through the **coordinator** (observability + consistent errors + controlled info flow) |
| Subagent context | **Isolated** — does **not** inherit parent history automatically |
| Spawning mechanism | **Task** tool; coordinator `allowedTools` **must include `"Task"`** |
| Parallelism | Emit **multiple Task tool calls in one coordinator response** |
| Context to subagents | Put prior findings **in the subagent prompt** (explicit) |
| AgentDefinition | Per-subagent description, system prompt, and **tool restrictions** |

### Why hub-and-spoke (not mesh)

Mesh (subagents calling each other) loses a single place for error policy, logging, and “what does the user ultimately get?” The exam wants the coordinator as the **only** router.

## Coordinator responsibilities

1. Analyze query complexity → **dynamically** select which subagents (not always the full pipeline).
2. Decompose into **non-overlapping** scopes (subtopics / source types) to cut duplication.
3. Aggregate results; run **iterative refinement** if synthesis has gaps (re-delegate targeted searches → re-synthesize).
4. Own error handling, partial-result decisions, and escalation.

**Coordinator prompts:** state **research goals + quality criteria**, not brittle 40-step scripts — so subagents can adapt.

## Context passing (Task 1.3) — the #1 multi-agent bug

| Do | Don’t |
|---|---|
| Paste complete prior findings into the next subagent’s prompt | Assume shared memory between invocations |
| Use **structured** payloads: content + metadata (URLs, page #, dates, method notes) | Dump only unstructured prose |
| Pass web + doc outputs into synthesis explicitly | Expect synthesis to “remember” sibling agents |
| Separate content from attribution metadata | Flatten everything so provenance dies |

### Parallel spawn

```text
# One coordinator turn → multiple Task tool_use blocks
Task(web_search, prompt=...)
Task(doc_analysis, prompt=...)
# Then later: Task(synthesis, prompt=web_findings + doc_findings + criteria)
```

Sequential Task-across-turns is correct but slower; latency stems often want the **one-response parallel** pattern.

## Task decomposition strategies (Task 1.6)

| Pattern | When | Example |
|---|---|---|
| **Fixed sequential (prompt chaining)** | Predictable multi-aspect work | Per-file review → then cross-file integration pass |
| **Dynamic adaptive** | Open-ended investigation | Map codebase → discover hotspots → plan adapts as deps appear |
| **Narrow-but-complete scopes** | Broad research topics | Partition music / film / writing — not three flavors of “visual art” |

### Classic failure: overly narrow coordinator decomposition

**Stem:** every subagent succeeds; final report covers only visual arts for “creative industries.” Logs show subtasks: digital art, graphic design, photography.

**Root cause:** coordinator decomposition — **not** synthesis gap-detection, weak search queries, or doc filters.

**Fix:** broaden / re-partition at the coordinator; optionally add a refinement loop that checks coverage against the original topic.

### Attention dilution (chaining wins)

Large multi-file reviews in one pass → uneven depth + contradictory findings.  
**Fix:** local per-file passes + separate integration pass (prompt chaining), not “bigger context window” or majority-vote of full-PR runs.

## Fork-based exploration

- `fork_session`: branch from a shared analysis baseline to compare approaches (two testing strategies, two refactor plans).
- Each fork is independent — doesn’t pollute the sibling branch.

## Worked bugs

| Symptom | Wrong blame | Right fix |
|---|---|---|
| Synthesis has no URLs | “Synthesis prompt weak” | Pass search findings **into** synthesis prompt |
| Always runs all 4 agents | “Need more tools” | Dynamic selection by complexity |
| Same blog scraped twice | “Web agent buggy” | Partition scopes in coordinator assignments |
| Can’t spawn subagents | MCP misconfig | Add `"Task"` to coordinator `allowedTools` |

## Build checklist

1. Coordinator with `allowedTools` including `"Task"`.
2. ≥2 subagents with scoped tools via AgentDefinition.
3. Explicit structured context into synthesis (claims + sources + dates).
4. Parallel Task emission in one turn; measure latency vs sequential.
5. Simulate timeout → structured error to coordinator → partial report with **coverage gaps**.
6. Conflicting stats → both values preserved with attribution (don’t silently pick one).

## Exam traps

- Blaming synthesis/search when logs show narrow subtasks → **decomposition**.
- Assuming subagents inherit parent chat → **false**.
- “Give synthesis all web tools” for latency → over-scope; prefer scoped `verify_fact` (Domain 2).
- Always full pipeline → ignore dynamic routing.
- One giant review pass for 14 files → ignore chaining / multi-pass.

## Exam signals

- “Subagent doesn’t know what search found” → missing **explicit prompt context**.
- “Latency from sequential Tasks” → parallel Task calls in **one** turn.
- Coverage gaps with healthy subagents → **decomposition** fault.
- Large PR inconsistency → **per-file + integration** chaining.
