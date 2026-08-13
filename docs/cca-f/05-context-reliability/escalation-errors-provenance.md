# Escalation, Errors & Provenance

> Domain: **Context & Reliability (15%)** · Tasks 5.2–5.3, 5.5–5.6  
> Theme: **escalate on the right triggers; propagate rich errors; never silently drop sources.**

## Escalation decision rules (Task 5.2)

| Escalate when | Usually don’t escalate when |
|---|---|
| Customer **explicitly asks for a human** (honor immediately) | Straightforward issue within policy — acknowledge frustration, **offer to resolve**; escalate if they insist again |
| **Policy gap / exception** (e.g. competitor price-match when policy only covers own-site) | Complexity alone without policy issues |
| Cannot make **meaningful progress** | — |

**Unreliable proxies:** sentiment thresholds, uncalibrated self-confidence scores.

**Ambiguous identity:** multiple customer matches → **ask for more identifiers**, don’t heuristic-pick (e.g. highest LTV).

Encode criteria with **few-shot** examples in the system prompt (ties to Domain 4).

### Worked bugs

| Stem | Fix |
|---|---|
| “Get me a human now” but agent keeps troubleshooting | Escalate immediately |
| Escalates easy photo replacements; keeps policy fights | Explicit criteria + few-shot |
| Two profiles match email; picks richer account | Ask for more IDs |
| Sentiment > threshold auto-escalates trivial cases | Don’t use sentiment as complexity |

## Error propagation in multi-agent systems (Task 5.3)

Return to the coordinator:

- Failure type  
- Attempted query  
- Partial results  
- Alternative approaches tried / suggested  

| Anti-pattern | Why |
|---|---|
| Generic `"search unavailable"` after local retries | Hides recovery options |
| Empty success on failure | Coordinator thinks research is complete |
| Kill entire workflow on one subagent failure | Partial progress often salvageable |

Subagents: **local recovery** for transient errors; propagate only unresolvable failures **with** partials.

Synthesis should annotate **coverage gaps** (well-supported vs missing sources).

## Human review & confidence calibration (Task 5.5)

| Practice | Purpose |
|---|---|
| Field-level confidence + thresholds from **labeled validation** | Route scarce reviewer time |
| **Stratified random sampling** of high-confidence outputs | Catch novel error patterns; don’t trust aggregate 97% |
| Accuracy by **document type × field** | Don’t automate until segments are healthy |
| Route low confidence / contradictory sources to humans | Prioritize capacity |

**Trap:** “97% overall” while handwritten invoices are 55% → segment before removing humans.

## Provenance & uncertainty in synthesis (Task 5.6)

| Requirement | Why |
|---|---|
| Structured **claim → source** mappings through the pipeline | Attribution dies in naive summarization |
| Annotate **conflicts** with both values + sources | Don’t arbitrarily pick one statistic |
| Include **publication / collection dates** | Temporal differences ≠ contradictions |
| Separate well-established vs contested sections | Honest reports |
| Render by content type (tables for finance, prose for news) | Don’t flatten everything |

Document analysis should surface conflicts **annotated**; coordinator decides reconciliation before final synthesis.

## Build checklist

1. Escalation few-shots: human-now / policy-gap / easy-resolve-with-empathy.  
2. Multi-match customer → clarification path (no heuristic pick).  
3. Timeout subagent → structured error with partials to coordinator.  
4. Partial research → coverage annotations in final report.  
5. Conflicting % from two papers → both kept + dates + sources.  
6. Stratified sample of “high confidence” extractions; accuracy table by doc type × field.

## Exam traps

- Sentiment / self-confidence as primary escalation.  
- Empty-success on tool failure.  
- Kill-all on one subagent timeout.  
- Automating on aggregate accuracy alone.  
- Picking one conflicting stat silently.  
- Stripping dates so 2019 vs 2024 looks like a contradiction fight.

## Exam signals

- Timeout → structured error context (sample-style).  
- Human request → escalate now.  
- Two papers disagree → annotate both.  
- 97% overall but one segment fails → segment before automate.  
- Multiple profile matches → clarify.
