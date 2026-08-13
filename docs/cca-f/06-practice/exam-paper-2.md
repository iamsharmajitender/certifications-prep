# Exam Paper 2

> **Simulated CCAR-F.** 60 questions · **120 minutes** · 4 scenarios (different mix from Paper 1).  
> No notes. Flag and move on. Answer key at the bottom — **do not peek**.

---

## Scenario A — Developer Productivity Agent (Q1–15)

You build an Agent SDK productivity agent that explores unfamiliar codebases, explains legacy systems, generates boilerplate, and automates chores. It uses Read, Write, Edit, Bash, Grep, Glob plus MCP servers (issue tracker, internal docs).

**1.** Agent must understand a payment flow. Best incremental strategy?  
A. Read all repository files first  
B. Grep for entry points/symbols, then Read to follow imports  
C. Only Glob forever  
D. Batch API the repo

**2.** Edit fails because the same `TODO` string appears 12 times. Fallback?  
A. Keep retrying Edit  
B. Read + Write with full content  
C. Delete the file via escalate  
D. `tool_choice: auto`

**3.** Internal docs MCP is ignored; agent prefers Grep on stale mirrors. First improvement?  
A. Remove Grep globally  
B. Enrich MCP tool descriptions (capabilities/outputs) so they’re preferred when appropriate  
C. Ban MCP  
D. Fine-tune

**4.** Shared company Jira MCP for all engineers:  
A. Each user pastes tokens into CLAUDE.md  
B. Project `.mcp.json` with `${JIRA_TOKEN}`  
C. Only `~/.claude.json` committed to git  
D. SKILL.md hardcodes the token

**5.** Expose a browsable list of service runbooks without N exploratory calls:  
A. MCP resources catalog  
B. 100 few-shots  
C. Computer use  
D. Vision

**6.** Agent has 20 tools and mis-picks constantly. Principle?  
A. Add more tools  
B. Reduce to role-needed ~4–5; split ambiguous tools  
C. Remove descriptions  
D. Always `tool_choice: auto` with all tools

**7.** `analyze_content` vs `analyze_document` nearly identical names/descriptions. Best remediation path?  
A. Keep names; add a keyword proxy  
B. Rename + rewrite descriptions (or split into purpose-specific tools)  
C. Randomize selection  
D. Merge silently without contracts

**8.** Long exploration session starts inventing “typical Spring patterns” not in this repo. Mitigations include:  
A. Scratchpad of real findings + subagents for focused questions  
B. Higher temperature  
C. Delete CLAUDE.md  
D. Only use Batches

**9.** Crash mid-migration across agents. Recovery design?  
A. Start from zero with no state  
B. Agents export state; coordinator loads manifest into prompts on resume  
C. Rely on model memory weights  
D. Disable Task tool

**10.** Context full of verbose discovery. Claude Code affordance?  
A. `/compact`  
B. `--resume` only  
C. `custom_id`  
D. `isError`

**11.** Boilerplate generator skill must ask for entity name when missing args:  
A. `argument-hint`  
B. `stop_reason`  
C. `isRetryable`  
D. paths only

**12.** Finding files named `*Controller.java`:  
A. Grep  
B. Glob  
C. Edit  
D. PostToolUse

**13.** Personal experimental Linear MCP shouldn’t affect teammates:  
A. Add to project `.mcp.json`  
B. User `~/.claude.json`  
C. Force into CLAUDE.md committed  
D. Put in CI only

**14.** Coordinator productivity meta-agent spawns “find tests” and “trace refund deps” subagents. Required allow-list entry?  
A. `"Task"`  
B. `"Batch"`  
C. `"Vision"`  
D. `"FineTune"`

**15.** (Select **two**.) Healthy codebase-exploration habits:  
A. Subagents for narrow questions; main agent keeps the map  
B. Dump full file bodies into every later prompt forever  
C. Persist key findings to scratchpad files  
D. Assume subagents share memory automatically

---

## Scenario B — Structured Data Extraction (Q16–30)

You extract fields from unstructured docs with Claude, validate with schemas, and feed downstream systems. Accuracy and graceful edge cases matter.

**16.** Most reliable way to force schema-shaped output?  
A. “Respond in JSON”  
B. tool_use with JSON schema (+ suitable tool_choice)  
C. Regex after poetry  
D. Embeddings

**17.** Document type unknown among three extractors. Ensure a tool is called:  
A. `tool_choice: "auto"`  
B. `tool_choice: "any"`  
C. No tools  
D. Temperature 2

**18.** Always run `extract_metadata` before line-item enrichment:  
A. Hope the model remembers  
B. Forced tool_choice on `extract_metadata` first turn  
C. `"auto"` forever  
D. Ban enrichment

**19.** Ship-to address often absent. Prevent hallucination:  
A. Required string field  
B. Optional/nullable field  
C. Default to HQ address in schema  
D. Max tokens 5

**20.** Categories evolve; sometimes none fit. Schema pattern?  
A. Closed enum only  
B. Enum including `"other"` + detail string  
C. Free-form only with no schema  
D. Integer codes without docs

**21.** Pydantic fails: line items don’t sum to total. Retry message should include:  
A. “Fix it” only  
B. Original doc + failed JSON + specific validation errors  
C. Empty user message  
D. Unrelated few-shots only

**22.** Required field exists only in an attachment not provided. Retries keep failing. Conclusion?  
A. More retries will eventually invent correctly — good  
B. Retries won’t create missing source info — fetch source or null/escalate  
C. Lower temperature fixes absence  
D. Batch harder

**23.** Overnight extract of 5k statements; morning analysts read results. API choice?  
A. Sync only  
B. Message Batches (latency-tolerant)  
C. Computer use  
D. Fine-tune nightly

**24.** Blocking “approve payment file” gate before wire transfer. API choice?  
A. Batches  
B. Synchronous Messages API  
C. Either identical  
D. Only MCP resources

**25.** Few-shots for extraction help most when docs:  
A. Are identical always  
B. Vary structure (tables vs narrative, cite styles)  
C. Are empty  
D. Are images only (out of scope)

**26.** Model outputs field-level confidence. Use it by:  
A. Blindly trusting all highs  
B. Calibrating thresholds on labeled validation; route lows to humans  
C. Ignoring labels  
D. Averaging into one global mood score only

**27.** Aggregate accuracy 98%, but handwritten invoices are 55%. Before removing humans:  
A. Automate all types  
B. Measure/fix by document type & field; stratified sample highs  
C. Trust the headline metric  
D. Disable sampling

**28.** Self-check design to catch contradictions:  
A. Single stated_total only  
B. `stated_total` + `calculated_total` + conflict flag  
C. Remove totals  
D. Sentiment on the PDF

**29.** Batch supports multi-turn tool calling mid-request?  
A. Yes always  
B. No  
C. Only with Grep  
D. Only if custom_id set

**30.** (Select **two**.) Good schema practices on this exam:  
A. Nullable for possibly-absent facts  
B. Require every imaginable field to force guesses  
C. `"unclear"` for ambiguous cases  
D. Rely on prose JSON without tool_use for guarantees

---

## Scenario C — Support Agent Reliability Deep Dive (Q31–45)

Same support domain as Paper 1 Scenario A, new failure modes emphasizing hooks, context, and errors.

**31.** Prompt says verify identity first; still skipped under load. Exam philosophy?  
A. Prompts are enough if repeated  
B. Non-zero failure rate → programmatic enforcement for critical paths  
C. Temperature 0 guarantees compliance  
D. Few-shot alone is deterministic

**32.** Hook that blocks `process_refund` and triggers `escalate_to_human` is a:  
A. PostToolUse normalizer only  
B. Tool-call interception / pre-hook policy gate  
C. Message Batch  
D. Glob

**33.** Valid search with zero orders vs timeout:  
A. Treat identically as failure  
B. Distinguish empty success from access failure  
C. Always escalate empty  
D. Retry empty 50 times

**34.** Subagent support specialist fails transiently; coordinator should receive:  
A. Silence  
B. Partials + what was tried + error type  
C. Only stack traces in screenshots  
D. Success with lies

**35.** Lost-in-the-middle bites a 30-tool-result transcript. Mitigation?  
A. Put critical case summary at the beginning (and structure sections)  
B. Put critical info only deep in the middle  
C. Strip all structure  
D. Use vision

**36.** Customer frustrated but issue is standard replacement within policy. Best first move?  
A. Immediate escalate always  
B. Acknowledge frustration and offer to resolve; escalate if they insist on human again  
C. Ignore emotion and policy  
D. Sentiment auto-escalate only

**37.** System prompt keyword “order” accidentally biases every tool toward `lookup_order`. Action?  
A. Ignore  
B. Audit/reword system prompt; keep strong tool descriptions  
C. Delete lookup_order  
D. Add 18 more tools

**38.** Why not use self-reported confidence as the main escalation router?  
A. It’s perfectly calibrated  
B. Models are often confidently wrong on hard cases  
C. Forbidden by MCP  
D. Requires Batches

**39.** Normalizing CRM status codes `1/2/3` → enums belongs in:  
A. User manual only  
B. PostToolUse hook  
C. Pearson policy  
D. Fine-tuning

**40.** Multi-turn API calls drop prior tool_result turns to “save tokens,” then agent repeats tools. Lesson?  
A. Always drop history  
B. Preserve necessary history for coherence  
C. History never matters  
D. Only keep system prompt

**41.** Refund tool returns uniform “Operation failed” for timeout vs policy. Problem?  
A. None  
B. Agent can’t choose retry vs explain vs escalate  
C. JSON Schema forbids detail  
D. Hooks can’t read errors

**42.** Prefer community GitHub MCP over writing your own when:  
A. You need a unique internal workflow  
B. Integration is standard and community server exists  
C. Always write custom  
D. MCP isn’t allowed on exam topics

**43.** Giving synthesis-like responder access to `process_refund` + search + CRM + bash:  
A. Best practice  
B. Over-scoping → misuse risk; split roles/tools  
C. Required for stop_reason  
D. Needed for `/memory`

**44.** Structured handoff missing recommended action. Risk?  
A. None  
B. Human lacks decision support without transcript  
C. Improves privacy always  
D. Required by Batches

**45.** (Select **two**.) Appropriate escalation triggers:  
A. Explicit customer request for human  
B. Policy silent/ambiguous on the ask  
C. Any message containing a question mark  
D. Mildly negative sentiment alone

---

## Scenario D — Multi-Agent + Claude Code Hybrid (Q46–60)

A platform team uses multi-agent research for RFC drafting and Claude Code in CI to review the resulting docs/PRs.

**46.** Coordinator prompt should emphasize:  
A. Brittle 40-step scripts only  
B. Research goals and quality criteria (adaptive subagents)  
C. No quality bar  
D. Hiding Task tool

**47.** Pass web + doc outputs into synthesis using:  
A. Telepathy  
B. Structured bundles separating content from metadata (URLs, pages, dates)  
C. Unstructured concatenated spam only  
D. User CLAUDE.md alone

**48.** Independent Claude CI review of agent-generated RFC should:  
A. Reuse generator session context  
B. Run separate instance/session without generator reasoning  
C. Share scratchpad of rationalizations only  
D. Disable JSON output

**49.** CI non-interactive invocation:  
A. `claude -p "…"`  
B. `claude --batch`  
C. `CLAUDE_HEADLESS`  
D. Interactive default in Jenkins

**50.** Path rules for `**/*.md` RFCs in `/rfcs` and `/docs`:  
A. Impossible  
B. `.claude/rules/` globs covering both trees  
C. Only one subdirectory CLAUDE.md can ever apply  
D. Skills replace rules always

**51.** Plan mode before restructuring the research agents’ repo modules (many approaches):  
A. Inappropriate  
B. Appropriate  
C. Forbidden in CI  
D. Same as Batches

**52.** Few-shot examples for CI review of agent PRs should include:  
A. Only style nits  
B. Security/bug examples vs acceptable patterns to cut FPs  
C. Unrelated invoices  
D. Billing FAQs

**53.** Coverage annotations in synthesis output help when:  
A. All sources succeeded  
B. Some sources failed/unavailable — show well-supported vs gaps  
C. Never  
D. Only with vision

**54.** Temporal stats conflict (2019 vs 2024 studies). Require subagents to:  
A. Strip dates  
B. Include publication/collection dates in structured outputs  
C. Prefer older always  
D. Hide conflicts

**55.** After code changes mid-session, tell resumed Claude Code:  
A. Nothing — it knows  
B. Which files changed for targeted re-analysis  
C. To ignore the working tree  
D. To only use Batches

**56.** Choosing resume vs fresh summary after stale tool outputs:  
A. Always resume  
B. Fresh session + structured summary more reliable when results stale  
C. Always fork into 12 branches  
D. Delete .git

**57.** Prompt chaining for RFC review:  
A. One pass over 30 files always best  
B. Per-section/local passes then integration pass for cross-links  
C. Majority of five identical full dumps  
D. No structure

**58.** `tool_choice` forced extraction in a sync pre-merge doc check is:  
A. Incompatible with sync API  
B. Fine — sync supports tool use loops; Batches do not multi-turn tools  
C. Only for Grep  
D. Illegal

**59.** Team disables a noisy “comment accuracy” CI category temporarily because FPs destroy trust. Aligns with?  
A. Bad practice  
B. Exam guidance: disable high-FP categories while improving them  
C. Retake policy  
D. Out-of-scope fine-tuning

**60.** (Select **two**.) Out-of-scope for CCAR-F (should not drive answers):  
A. Hosting/k8s networking for MCP servers  
B. stop_reason agentic loop control  
C. RLHF training internals of Claude  
D. CLAUDE.md project hierarchy

---

## Answer key — Paper 2

| # | Ans | Brief why |
|---|---|---|
| 1 | B | Grep→Read incremental |
| 2 | B | Edit uniqueness fallback |
| 3 | B | Description quality drives preference |
| 4 | B | Project MCP + env expansion |
| 5 | A | Resources = catalogs |
| 6 | B | Least privilege / fewer tools |
| 7 | B | Disambiguate interfaces |
| 8 | A | Scratchpad + focused subagents |
| 9 | B | Manifest crash recovery |
| 10 | A | /compact |
| 11 | A | argument-hint |
| 12 | B | Glob paths |
| 13 | B | User MCP scope |
| 14 | A | Task required |
| 15 | A,C | Delegate + persist findings |
| 16 | B | tool_use schema |
| 17 | B | any ⇒ must call tool |
| 18 | B | Forced first tool |
| 19 | B | Nullable anti-hallucination |
| 20 | B | other+detail extensibility |
| 21 | B | Error-feedback retry |
| 22 | B | Absent info ≠ format error |
| 23 | B | Overnight ⇒ batch OK |
| 24 | B | Blocking ⇒ sync |
| 25 | B | Varied structures |
| 26 | B | Calibrate + route |
| 27 | B | Segment before automate |
| 28 | B | Dual totals / conflict |
| 29 | B | No multi-turn tools in batch |
| 30 | A,C | Nullable + unclear |
| 31 | B | Prompts probabilistic |
| 32 | B | Interception hook |
| 33 | B | Empty ≠ failure |
| 34 | B | Structured propagation |
| 35 | A | Position + structure |
| 36 | B | Offer resolve; honor repeat ask |
| 37 | B | Prompt keywords can bias tools |
| 38 | B | Confidence miscalibration |
| 39 | B | PostToolUse |
| 40 | B | Keep needed turns |
| 41 | B | Structured errors enable recovery |
| 42 | B | Prefer community for standards |
| 43 | B | Don’t over-scope tools |
| 44 | B | Handoff completeness |
| 45 | A,B | Human ask + policy gap |
| 46 | B | Goals/criteria > brittle scripts |
| 47 | B | Structured context pass |
| 48 | B | Independent review |
| 49 | A | -p |
| 50 | B | Cross-tree globs |
| 51 | B | Plan for multi-approach redesign |
| 52 | B | FP-reducing few-shots |
| 53 | B | Coverage gaps honesty |
| 54 | B | Dates for temporal sense |
| 55 | B | Targeted re-analysis |
| 56 | B | Fresh+summary if stale |
| 57 | B | Chained multi-pass |
| 58 | B | Sync tools OK; batch limit |
| 59 | B | Trust vs FP categories |
| 60 | A,C | Infra + RLHF internals out of scope |

**Scoring guide:** multi-select all-or-nothing. Compare Paper 1 vs 2 weak domains; restudy those notes and flashcards before booking.
