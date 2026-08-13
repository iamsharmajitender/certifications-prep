# How to Prepare

> Goal: build **judgment about tradeoffs**, not memorization of API trivia. The exam is scenario-based — every question asks “what is the *most effective* / *most reliable* next step?”

## Who this exam is for

Solution architects who design production Claude apps with:

- Claude Agent SDK (loops, subagents, hooks)
- Claude Code (CLAUDE.md, skills, plan mode, CI)
- MCP tools/resources
- Structured prompting and extraction

Typical bar: **6+ months** hands-on with Claude APIs + Agent SDK + Claude Code + MCP.

## 2-week intensive plan

| Days | Focus | Output |
|---|---|---|
| 1–2 | Domain 1 (27%) — loops, multi-agent, hooks | Build a mini agent with tools + hook gate |
| 3 | Domain 2 (18%) — tool descriptions, MCP errors, Grep/Glob | Rewrite 4 overlapping tools; add structured errors |
| 4–5 | Domain 3 (20%) — CLAUDE.md, rules, skills, CI | Project `.claude/` setup + `-p` CI script |
| 6–7 | Domain 4 (20%) — few-shot, schemas, batch | Extraction pipeline with retry + batch vs sync decision |
| 8 | Domain 5 (15%) — context, escalation, provenance | Case-facts layer + escalation few-shots |
| 9 | Flashcards + domain practice questions | Score ≥80% on drills |
| 10 | **Exam paper 1** (timed 120 min) | Review every miss against notes |
| 11 | Weak-domain deep dive | Re-read only failing domains |
| 12 | **Exam paper 2** (timed 120 min) | Aim ≥85% before scheduling |

## Official hands-on exercises (do these)

From the Exam Guide — each maps to domains:

1. **Multi-tool agent + escalation** — agentic loop, structured errors, PostToolUse / call-interception hooks, multi-concern decomposition.
2. **Claude Code team workflow** — project CLAUDE.md, path-scoped `.claude/rules/`, forked skill, `.mcp.json` + `~/.claude.json`, plan vs direct.
3. **Structured extraction pipeline** — tool_use schemas, nullable fields, validation-retry, Message Batches + `custom_id`, confidence routing.
4. **Multi-agent research** — Task tool, explicit context pass, parallel Tasks, claim-source mappings, structured error propagation, conflict annotation.

## Exam format tips

- **4 scenarios × ~15 items** (mix of single- and multi-response). Read the scenario stem carefully — later questions reuse the same production context.
- Prefer answers that fix the **root cause** with the **least over-engineering** unless the stem demands deterministic compliance.
- When money/identity/policy is on the line → **hooks / programmatic gates**, not prompts.
- When tool routing is wrong → fix **descriptions** first.
- When coverage is missing in multi-agent → blame **coordinator decomposition**, not synthesis.
- No penalty for guessing — answer everything; flag and return.

## Out of scope (do not study these for this exam)

Fine-tuning / training Claude · API auth/billing · hosting MCP infrastructure · Constitutional AI / RLHF internals · embeddings / vector DBs · computer use · vision · streaming/SSE · rate limits / pricing math · OAuth details · cloud provider configs · token counting algorithms · prompt caching internals (beyond “it exists”).

## Registration & retakes (quick)

- Register via Anthropic Partner Academy → schedule with Pearson VUE.
- Cancel/reschedule **≥24h** before appointment or forfeit fee.
- Retake waits: **14 → 30 → 90** days; max **4** attempts / rolling 12 months per exam.
- Credential lasts **12 months**; on-time renewal is a free non-proctored assessment.

## Exam signals checklist

Before you sit, you should be able to explain *why* each of these is preferred:

- [ ] `stop_reason == "tool_use"` continues the loop; `"end_turn"` stops — never parse prose for termination
- [ ] Caps = safety net only; `tool_choice: "any"` is not a premature-exit fix (can infinite-loop)
- [ ] Subagents get context **only** via their prompt (no inheritance)
- [ ] Coordinator must include `"Task"` in `allowedTools`
- [ ] Parallelism = multiple Task calls in **one** coordinator response
- [ ] Coverage holes with healthy subagents → coordinator **decomposition**, not synthesis
- [ ] Hooks/gates = deterministic; prompts = probabilistic (money/identity → code)
- [ ] Project vs user scope for CLAUDE.md / commands / skills / MCP
- [ ] Path-scoped rules beat subdirectory CLAUDE.md for spread-out files (e.g. `**/*.test.tsx`)
- [ ] Thin similar tools → expand **descriptions** first
- [ ] `tool_choice`: `"auto"` | `"any"` | forced named tool
- [ ] Batch API: 50% cheaper, ≤24h, no multi-turn tools, use `custom_id` — not for pre-merge
- [ ] Independent review instance > same-session self-review
- [ ] Case-facts block never summarized; lost-in-the-middle → summary first + headers
- [ ] Escalate on human ask / policy gap / no progress — not sentiment/confidence proxies

Each domain note ends with **Exam traps**, **worked bugs**, and a **build checklist** — use those before Paper 1/2.
