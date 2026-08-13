# Structured Output, Retries & Batch

> Domain: **Prompt Engineering (20%)** · Tasks 4.3–4.6  
> Theme: **schemas for syntax; validation loops for semantics; match API to latency.**

## Guaranteed structure: `tool_use` + JSON schema (Task 4.3)

Most reliable path to schema-compliant output (eliminates JSON **syntax** errors).

| Still possible after strict schemas | Mitigation |
|---|---|
| **Semantic** errors (line items don’t sum) | Validation + retry-with-error-feedback; dual fields (`calculated_total` vs `stated_total`) |
| Fabricated values for missing data | Make fields **optional/nullable**; enums include `"unclear"` / `"other"` + detail |

### `tool_choice` for extraction

| Setting | When |
|---|---|
| `"any"` | Must call a tool when multiple schemas exist / type unknown |
| Forced named tool | Always `extract_metadata` before enrichment |
| `"auto"` | May return chatty text instead of structure — risky for pipelines |

Include **format normalization rules** in the prompt alongside the schema (dates, currencies).

## Validation → retry → feedback loops (Task 4.4)

1. Validate (Pydantic / business rules).  
2. On failure, follow-up with: **original doc + failed extraction + specific errors**.  
3. Know retry limits: **absent information won’t appear** via retry; format/structure errors will.

Add `detected_pattern` (or similar) on findings so you can analyze which constructs cause dismissals / FPs.

Self-correction design: `conflict_detected` booleans, dual totals, etc.

## Message Batches API (Task 4.5)

| Property | Detail |
|---|---|
| Cost | ~**50% savings** |
| Latency | Up to **24 hours**; **no** latency SLA |
| Tool calling | **No multi-turn tool use** inside a batch request |
| Correlation | `custom_id` maps request ↔ response |
| Good for | Overnight reports, weekly audits, nightly test gen |
| Bad for | **Blocking** pre-merge checks |

Failure handling: resubmit **only failed** docs (by `custom_id`), maybe chunk oversize ones. Refine prompts on a **sample** before large batches.

SLA math: if batch can take 24h and you need ~30h wall-clock SLA, submit on a cadence that leaves margin (e.g. periodic windows).

### Worked evaluation

Manager wants batch for (1) blocking pre-merge and (2) overnight debt report.  
**Answer:** batch **only** the debt report; keep sync for pre-merge.  
Polling “it’s often faster” is not an SLA.

## Multi-instance & multi-pass review (Task 4.6)

| Problem | Fix |
|---|---|
| Same session that generated code reviews itself | **Second independent** Claude instance (no generator reasoning) |
| 14-file PR: uneven depth, contradictions | **Per-file local passes** + separate **cross-file integration** pass |
| Attention dilution | Don’t rely on “bigger context window” alone |
| Calibrated routing | Verification pass with confidence **alongside** findings (routing aid — not sole support escalation proxy) |

Majority-vote across three full-PR passes can **suppress** intermittent true bugs — usually the wrong fix. Forcing authors to split PRs shifts burden without fixing the reviewer.

## Build checklist

1. Extraction tool + JSON schema; pull fields from `tool_use` input.  
2. Optional/nullable + `"other"`/`"unclear"`; prove absent fields → null, not invention.  
3. Semantic fail → retry with doc + failed JSON + errors.  
4. Know when retry is hopeless (info not in source).  
5. Batch  N docs; fail some; resubmit by `custom_id` with chunking.  
6. Independent reviewer session; multi-pass local+integration on a multi-file PR.

## Exam traps

- “Please return JSON” as the reliability answer.  
- Required fields that force hallucination.  
- Batch for merge gates.  
- Assuming batch supports mid-request tool loops.  
- Bigger context / majority vote as the multi-file review fix.  
- Same-session self-review.

## Exam signals

- Flaky JSON → tool_use schema.  
- Invented PO numbers → nullable.  
- Pre-merge vs overnight → sync vs batch.  
- Uneven 14-file review → split passes.  
- Generator misses its own bugs → independent instance.
