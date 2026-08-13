# Quick Reference (Cram Sheet)

> Day-before sheet. If you can explain every line, you’re ready.

## Exam facts

- **60** items · **120** min · **4 of 6** scenarios · pass **720**/1000 · $125 · valid **12 months**
- Weights: **Agentic 27% · Claude Code 20% · Prompt/Structured 20% · Tools/MCP 18% · Context 15%**

## Agentic (27%)

- Loop: `tool_use` → run tools → append results → repeat; `end_turn` → stop. **Never** parse prose / text / arbitrary caps as primary stop. Caps = safety net only. Don’t fix premature exits with `tool_choice: "any"` (can infinite-loop).
- Hub-and-spoke: coordinator owns routing, errors, aggregation. Subagents = **isolated** context.
- Spawn via **Task**; `allowedTools` must include `"Task"`. Parallel = **multiple Tasks in one response**.
- Pass findings **in the prompt**. Structured content + metadata (URL, date, page).
- Narrow coordinator decomposition → coverage holes (blame coordinator, not synthesis).
- Critical sequences → **programmatic gates/hooks**; prompts are probabilistic.
- PostToolUse = normalize results; pre-hooks = block policy (refund > $500).
- `--resume` if context fresh; **new session + summary** if tool results stale; `fork_session` for divergent branches.

## Tools & MCP (18%)

- Descriptions drive selection — include I/O, examples, edges, **vs similar tools**. Fix thin descriptions **first**.
- Errors: `isError` + `errorCategory` (transient/validation/business/permission) + `isRetryable`. Empty success ≠ failure.
- ~4–5 scoped tools/agent. Scoped `verify_fact` for synthesis; don’t dump full search tools.
- `tool_choice`: `auto` | `any` (must tool) | forced `{type:tool,name}`.
- Project MCP: `.mcp.json` + `${TOKEN}`; personal: `~/.claude.json`. Resources = catalogs; tools = actions.
- Grep=content · Glob=paths · Edit=unique patch · else Read+Write. Explore: Grep→Read, don’t slurp repo.

## Claude Code (20%)

- Hierarchy: `~/` user (not shared) → project `.claude/CLAUDE.md` → directory. Diagnose with `/memory`.
- Team slash cmds: `.claude/commands/`. Skills: `.claude/skills/` + `context:fork`, `allowed-tools`, `argument-hint`.
- Path rules: `.claude/rules/` + YAML `paths` globs (best for `**/*.test.tsx` everywhere).
- **Plan mode** = architecture / multi-file / many approaches. **Direct** = clear single-file fix.
- Refine: I/O examples · tests-first · interview pattern · batch interacting issues.
- CI: `claude -p "..."` · `--output-format json` + `--json-schema` · independent review session · CLAUDE.md for standards.

## Prompt & structured (20%)

- Explicit categorical criteria ≫ “be conservative”. Disable high-FP categories to restore trust.
- Few-shot (2–4) for format, ambiguity, FP reduction, extraction variety, escalation.
- Structure: **tool_use + JSON schema**; nullable/optional to avoid fabrication; `"unclear"`/`"other"+detail`.
- Retry with doc + failed output + **specific** errors; don’t retry absent info.
- Batches: **50% cheaper**, ≤24h, no multi-turn tools, `custom_id`. Overnight OK; **not** pre-merge.
- Reviews: independent instance; per-file + cross-file integration passes (not bigger window / majority vote).

## Context & reliability (15%)

- Persist **case facts** (IDs, amounts, dates) outside summaries — **never summarize that block**. Trim fat tool payloads.
- Lost-in-the-middle → put key summary **first** + section headers.
- Escalate: human request, policy gaps, no progress — **not** sentiment/confidence proxies. Multi-match → ask IDs.
- Errors to coordinator: type, query, partials, alternatives. Local retry transient; annotate coverage gaps.
- Scratchpads · subagent summaries · manifests for crash recovery · `/compact`.
- Provenance: claim↔source maps; annotate conflicts; keep dates; segment accuracy before automating.

## Decision cheat sheet

| Symptom | First fix |
|---|---|
| Skips verify-before-refund | Programmatic prerequisite |
| Wrong similar tool | Expand descriptions |
| Bad escalation mix | Criteria + few-shot |
| Teammate missing instructions | Move to project scope |
| Big redesign | Plan mode |
| JSON flaky | tool_use schema |
| CI hangs | `-p` |
| Batch for merge gate | Keep sync API |
| Subagent “doesn’t know” prior work | Put it in prompt |
| Healthy agents, missing topics | Coordinator decomposition |
