# Tool Interfaces

> Domain: **Tool Design & MCP Integration (18%)** · Tasks 2.1–2.3  
> Theme: **descriptions select tools; structured errors recover; scope prevents misuse.**

## Tool descriptions are the primary selection mechanism (Task 2.1)

LLMs choose tools from **descriptions** (plus system prompt). Minimal one-liners cause misrouting between similar tools.

### Write descriptions that include

1. Purpose (what it does / does **not** do)  
2. Input formats & identifier types  
3. Example queries  
4. Edge cases  
5. **Boundaries vs similar tools**

### Fix overlapping tools

| Tactic | Example |
|---|---|
| Rename + rewrite description | `analyze_content` → `extract_web_results` (web-only) |
| Split generic tools | `analyze_document` → `extract_data_points` / `summarize_content` / `verify_claim_against_source` |
| Audit system prompt keywords | Keyword-sensitive instructions (“order”) can override good descriptions |

**Most effective first step** when two tools have thin descriptions: **expand descriptions** — before few-shot routers, keyword proxies, or consolidations.

### Worked bug: wrong tool on order queries

**Stem:** “Where is order #12345?” → `get_customer` instead of `lookup_order`. Both descriptions are one line.

| Option | Verdict |
|---|---|
| Expand descriptions with formats/examples/boundaries | **Best first step** |
| 5–8 few-shots | Helps later; higher token cost; doesn’t fix root signal |
| Keyword router in front of Claude | Over-engineered; bypasses NLU |
| Merge into `lookup_entity` immediately | Valid architecture, heavier than a first step |

## Structured MCP error responses (Task 2.2)

Use MCP **`isError`** plus structured metadata so the agent can recover intelligently.

| Category | Example | Retry? |
|---|---|---|
| **transient** | Timeout, 503 | Yes |
| **validation** | Bad input shape | No (fix input) |
| **business** | Policy violation | No — explain to user |
| **permission** | Unauthorized | No / escalate |

Return: `errorCategory`, `isRetryable`, human-readable description, customer-friendly copy for business errors.

### Error anti-patterns

| Anti-pattern | Effect |
|---|---|
| Generic `"Operation failed"` | Agent can’t choose retry vs explain vs escalate |
| Marking failures as **successful empty** | Silent incomplete work |
| Treating **valid empty** (no matches) as access failure | Wasted retries |
| Hiding details after local retries (`"search unavailable"`) | Coordinator can’t recover smartly |

**Empty success ≠ access failure.** Distinguish them explicitly.

## Tool distribution & `tool_choice` (Task 2.3)

| Principle | Detail |
|---|---|
| Fewer tools | ~**4–5** relevant tools beat 18 sprawling ones |
| Role scoping | Synthesis shouldn’t get the full web-search suite |
| Scoped cross-role tools | Narrow `verify_fact` for the 85% case; deep work still via coordinator |
| Replace overly generic tools | `fetch_url` → `load_document` (validates doc URLs) |

### `tool_choice` options

| Value | Behavior | Use |
|---|---|---|
| `"auto"` | May call a tool **or** reply with text | Normal chatty agents |
| `"any"` | **Must** call a tool (any allowed) | Force structure when chatting is wrong |
| Forced `{"type":"tool","name":"..."}` | Must call that tool | `extract_metadata` before enrichment |

**Trap:** using `"any"` to “fix” loop completion → can infinite-loop (see Domain 1). Here `"any"` is for **forcing tool use when you need a tool**, not for stop detection.

### Worked bug: synthesis latency

Synthesis returns to coordinator for simple date/name checks (85%).  
**Best:** scoped `verify_fact` on synthesis; keep complex investigation on the search agent via coordinator.  
**Avoid:** giving synthesis all web tools; batching all verifications only at the end when steps depend on earlier facts; speculative caches.

## Build checklist

1. Two overlapping tools with **rich** differentiating descriptions; A/B ambiguous prompts.
2. Structured errors for transient vs business; confirm retry behavior differs.
3. Empty-result success path vs timeout failure path.
4. Subagent with 4–5 tools only; attempt to over-scope and observe misuse.
5. Forced `extract_metadata` then enrichment on a follow-up turn.
6. `tool_choice: "any"` on an extraction step where free text is unacceptable.

## Exam traps

- Jumping to routers/classifiers before fixing descriptions.
- Uniform error strings.
- 18 tools on one agent “for flexibility.”
- Consolidating tools as the *first* step when descriptions are the actual defect.
- Confusing `"auto"` / `"any"` / forced.

## Exam signals

- Misrouting + thin descriptions → expand descriptions first.  
- Policy errors retried forever → `isRetryable: false`.  
- Synthesis round-trips for trivia → scoped `verify_fact`.  
- Need guaranteed tool call → `"any"` or forced name.
