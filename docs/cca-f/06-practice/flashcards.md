# Flashcards

> Cover the answer, say it aloud, then reveal. Drill weak domains daily.

## Domain 1 — Agentic Architecture

**Q:** What `stop_reason` continues the agentic loop?  
**A:** `"tool_use"`.

**Q:** What `stop_reason` ends the loop?  
**A:** `"end_turn"`.

**Q:** How does the model learn tool outcomes?  
**A:** Tool results are appended to conversation history for the next turn.

**Q:** Name three loop-termination anti-patterns.  
**A:** Parsing NL “done”; iteration caps as primary stop; treating assistant text as completion.

**Q:** Is an iteration cap ever OK?  
**A:** Yes — as a **safety net** against runaway loops, never as the primary stop (use `stop_reason`).

**Q:** Why is `tool_choice: "any"` a bad fix for “agent returns text and stops early”?  
**A:** It can force tools even when the task is done → risk of infinite loop; fix `stop_reason` checks instead.

**Q:** Classic premature-termination bug?  
**A:** Exiting when `content[0].type == "text"` while a sibling `tool_use` block is still present.

**Q:** Do subagents inherit coordinator history?  
**A:** No — context must be passed explicitly in the prompt.

**Q:** What tool spawns subagents, and what must `allowedTools` include?  
**A:** Task; must include `"Task"`.

**Q:** How do you run subagents in parallel?  
**A:** Multiple Task tool calls in a single coordinator response.

**Q:** What’s the default multi-agent topology on this exam?  
**A:** Hub-and-spoke via the coordinator.

**Q:** Subagents succeed but topic coverage is wrong — who’s at fault?  
**A:** Coordinator’s overly narrow task decomposition.

**Q:** Prompt vs hook for “verify customer before refund”?  
**A:** Programmatic prerequisite / hook (deterministic).

**Q:** PostToolUse hook typical use?  
**A:** Normalize heterogeneous tool result formats before the model sees them.

**Q:** When prefer new session + summary over `--resume`?  
**A:** When prior tool results are stale after large code changes.

**Q:** What is `fork_session` for?  
**A:** Independent branches from a shared analysis baseline.

**Q:** Fixed chaining vs adaptive decomposition?  
**A:** Chaining for predictable multi-aspect work; adaptive for open-ended investigation.

**Q:** What belongs in a human handoff packet?  
**A:** Customer ID, root cause, amounts, recommended action (usable without transcript).

## Domain 2 — Tools & MCP

**Q:** Primary mechanism for tool selection?  
**A:** Tool descriptions.

**Q:** Most effective first fix for similar tools with thin descriptions?  
**A:** Expand descriptions (I/O, examples, boundaries).

**Q:** Four error categories to return?  
**A:** transient, validation, business, permission (+ `isRetryable`).

**Q:** Why avoid generic “Operation failed”?  
**A:** Agent can’t choose appropriate recovery.

**Q:** Valid empty result vs access failure?  
**A:** Empty = successful no-match; failure = couldn’t access — treat differently.

**Q:** Why limit tools per agent (~4–5)?  
**A:** Too many tools degrade selection reliability.

**Q:** `tool_choice: "any"` means?  
**A:** Model must call a tool (won’t just chat).

**Q:** Forced tool choice use case?  
**A:** Ensure `extract_metadata` (etc.) runs before enrichment.

**Q:** Project vs user MCP config paths?  
**A:** `.mcp.json` vs `~/.claude.json`.

**Q:** How to keep secrets out of `.mcp.json`?  
**A:** `${ENV_VAR}` expansion.

**Q:** MCP resources vs tools?  
**A:** Resources = content catalogs; tools = actions.

**Q:** Grep vs Glob?  
**A:** Grep searches contents; Glob matches file paths.

**Q:** Edit fails on non-unique text — fallback?  
**A:** Read + Write.

**Q:** Synthesis needs frequent tiny fact-checks?  
**A:** Give scoped `verify_fact`; keep deep search via coordinator.

## Domain 3 — Claude Code

**Q:** Where do shared slash commands live?  
**A:** `.claude/commands/` in the repo.

**Q:** Why doesn’t a new hire see your CLAUDE tips?  
**A:** They’re in `~/.claude/CLAUDE.md` (user-only).

**Q:** Best way to apply test conventions to colocated tests everywhere?  
**A:** `.claude/rules/` with `paths: ["**/*.test.tsx"]` (etc.).

**Q:** What does `context: fork` do on a skill?  
**A:** Runs in isolated sub-agent context; protects main conversation.

**Q:** Plan mode vs direct for microservice split?  
**A:** Plan mode.

**Q:** Plan mode vs direct for one validation check?  
**A:** Direct execution.

**Q:** CI hang waiting for input — fix?  
**A:** `claude -p "…"`.

**Q:** Structured CI output flags?  
**A:** `--output-format json` and `--json-schema`.

**Q:** Why not review in the same session that wrote the code?  
**A:** Retained generation reasoning → weaker critique; use independent instance.

**Q:** Command to see loaded memory files?  
**A:** `/memory`.

**Q:** Three skill frontmatter fields to know?  
**A:** `context: fork`, `allowed-tools`, `argument-hint`.

**Q:** Best way to clarify flaky transforms?  
**A:** 2–3 concrete input/output examples.

## Domain 4 — Prompt & Structured Output

**Q:** Why “be conservative” fails for review precision?  
**A:** Too vague; need explicit categorical criteria.

**Q:** Best technique for consistent actionable review format?  
**A:** Few-shot examples of the desired shape.

**Q:** Most reliable structured JSON approach?  
**A:** `tool_use` with JSON schema.

**Q:** Strict schema still allows what error class?  
**A:** Semantic errors (wrong values / bad sums).

**Q:** Prevent fabricating missing fields?  
**A:** Optional/nullable fields; `"unclear"` enums.

**Q:** Retry payload should include?  
**A:** Document + failed extraction + specific validation errors.

**Q:** When are retries useless?  
**A:** When the info isn’t in the provided source.

**Q:** Message Batches cost/latency tradeoff?  
**A:** ~50% cheaper; up to 24h; no latency SLA.

**Q:** Batch for pre-merge checks?  
**A:** No — use synchronous API.

**Q:** Does batch support multi-turn tool calling?  
**A:** No.

**Q:** Correlate batch results?  
**A:** `custom_id`.

**Q:** Fix uneven 14-file PR review?  
**A:** Per-file passes + separate integration pass.

## Domain 5 — Context & Reliability

**Q:** What is a case-facts block?  
**A:** Persistent structured IDs/amounts/dates kept outside summaries.

**Q:** Lost-in-the-middle mitigation?  
**A:** Key summary first + clear section headers.

**Q:** Customer demands a human?  
**A:** Escalate immediately.

**Q:** Policy silent on competitor price-match?  
**A:** Escalate (policy gap).

**Q:** Multiple customer matches?  
**A:** Ask for more identifiers — don’t heuristic pick.

**Q:** Best timeout error to coordinator?  
**A:** Structured: type, query, partials, alternatives.

**Q:** Catch errors in “97% accurate” extractions?  
**A:** Stratified sampling + accuracy by doc type/field.

**Q:** Conflicting stats from good sources?  
**A:** Annotate both with attribution (+ dates); don’t pick one silently.

**Q:** Scratchpad purpose?  
**A:** Persist key findings across context boundaries.

**Q:** `/compact` when?  
**A:** Extended sessions filling up with verbose discovery.

**Q:** Should the case-facts block be summarized with history?  
**A:** No — keep it intact every turn, outside summarized history.

**Q:** Prompt says verify-before-refund but 8% still skip — exam answer class?  
**A:** Programmatic prerequisite gate (prompts have non-zero failure rate).

**Q:** High-FP review category destroying trust in good findings?  
**A:** Temporarily disable that category while you improve its criteria/few-shots.

**Q:** Why hub-and-spoke over subagent mesh?  
**A:** Single place for observability, consistent errors, controlled information flow.

**Q:** `pause_turn` stop_reason (production)?  
**A:** Long-running turn paused — return the response in a follow-up to continue (Messages API).

**Q:** First fix when community MCP exists for standard Jira?  
**A:** Prefer community server; custom only for team-specific workflows.

**Q:** Independent issues vs interacting bugs — how to iterate with Claude Code?  
**A:** Sequential for independent; one detailed message when fixes interact.
