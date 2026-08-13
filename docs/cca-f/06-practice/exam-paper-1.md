# Exam Paper 1

> **Simulated CCAR-F.** 60 questions · **120 minutes** · 4 scenarios.  
> No notes. Flag hard items and move on. ~2 minutes/question.  
> Blueprint mix target: ~16 Agentic · ~12 Claude Code · ~12 Prompt · ~11 Tools/MCP · ~9 Context.  
> Answer key with explanations at the bottom — **do not peek**.

---

## Scenario A — Customer Support Resolution Agent (Q1–15)

You are building a support agent with the Claude Agent SDK. MCP tools: `get_customer`, `lookup_order`, `process_refund`, `escalate_to_human`. Target: 80%+ first-contact resolution with safe escalation.

**1.** Production shows 12% of refunds skip `get_customer` and use only a stated name. Most effective fix?  
A. System prompt: “Always call get_customer first.”  
B. Programmatic prerequisite blocking `lookup_order`/`process_refund` until verified customer ID.  
C. Few-shot examples of calling get_customer first.  
D. Classifier that disables refund tools on ambiguous names.

**2.** Agent calls `get_customer` for “Where is order #A1882?” Both tools have one-line descriptions. Best first step?  
A. 8 few-shots for order routing.  
B. Expand each tool description with formats, examples, and boundaries vs the other tool.  
C. Keyword router in front of Claude.  
D. Merge into `lookup_entity`.

**3.** Agent escalates photo-backed damage replacements but keeps policy-exception pricing fights. Best calibration fix?  
A. Self-reported confidence threshold.  
B. Explicit escalation criteria + few-shot escalate-vs-resolve examples.  
C. Sentiment auto-escalate.  
D. Separate ML escalator before trying prompt changes.

**4.** Customer: “Stop — get me a human.” Issue looks trivial. Correct behavior?  
A. Finish the refund first.  
B. Escalate immediately.  
C. Offer to continue only.  
D. Wait for anger keywords.

**5.** Which loop design is correct?  
A. Stop when assistant text length > 0.  
B. Continue while `stop_reason == "tool_use"`; stop on `"end_turn"`.  
C. Always run exactly 5 iterations.  
D. Stop when the word “complete” appears.

**6.** Refunds over $500 sometimes still execute despite prompt bans. Most reliable control?  
A. Stronger wording.  
B. Tool-call interception hook blocking >$500 and redirecting to escalate.  
C. Lower temperature.  
D. Remove `process_refund`.

**7.** `lookup_order` returns 50 fields; context bloats. Best practice?  
A. Keep all fields for safety.  
B. Trim to return-relevant fields before appending to history.  
C. `/compact` only, never trim.  
D. Drop all tool results.

**8.** After long chat, promised refund amount is lost in summary. Pattern?  
A. Raise max_tokens.  
B. Persist case-facts (amount, order ID, dates) each turn outside summaries.  
C. Disable summarization forever with no structure.  
D. Batch API.

**9.** Two customers match the email. Agent picks the higher LTV account. Better?  
A. Keep heuristic.  
B. Ask for additional identifiers before acting.  
C. Refund both.  
D. Escalate only if sentiment negative.

**10.** Multi-concern message: wrong charge + late shipment. Best approach?  
A. Only address the first clause.  
B. Decompose, investigate each (parallel OK), synthesize one reply.  
C. Two separate tickets forced on the user.  
D. Refuse multi-concern inputs.

**11.** `process_refund` fails with policy violation. Tool should return:  
A. Empty success.  
B. `isError` + business category + `isRetryable: false` + explanation.  
C. Transient + retry forever.  
D. No metadata.

**12.** Escalating to a human who cannot see the transcript. Include?  
A. Only “please help”.  
B. Customer ID, root cause, amount, recommended action.  
C. Raw 40-turn dump only.  
D. Model weights.

**13.** Order MCP returns Unix times; CRM returns ISO. Agent confuses timelines. Fix?  
A. Ask users to convert dates.  
B. PostToolUse normalization to one format.  
C. Remove date fields.  
D. Fine-tune.

**14.** Competitor price-match request; policy only covers own-site adjustments.  
A. Autonomously match.  
B. Escalate as policy gap.  
C. Ignore.  
D. Sentiment gate.

**15.** (Select **two**.) Reliable identity-before-money controls include:  
A. Prerequisite gates on tools.  
B. Interception hooks on refunds.  
C. Relying only on “be careful” in the system prompt.  
D. Parsing “I verified” in assistant prose.

---

## Scenario B — Code Generation with Claude Code (Q16–30)

Your team uses Claude Code for generation, refactors, debugging, and docs. You configure CLAUDE.md, slash commands, skills, and plan mode.

**16.** Shared `/review` checklist for everyone who clones the repo belongs in:  
A. `~/.claude/commands/`  
B. `.claude/commands/`  
C. CLAUDE.md as a heading only  
D. Imaginary `.claude/config.json` commands array

**17.** Monolith → microservices across dozens of files with boundary decisions. Start with:  
A. Direct execution discovering boundaries as you go.  
B. Plan mode to explore and design first.  
C. Direct with a 20-page predetermined design never revisited.  
D. Direct until pain, then maybe plan.

**18.** Tests are colocated (`Foo.test.tsx` next to `Foo.tsx`) and must share conventions. Most maintainable?  
A. One huge root CLAUDE.md section and hope inference works.  
B. `.claude/rules/` with globs like `**/*.test.tsx`.  
C. Skills only (manual invoke).  
D. Subdirectory CLAUDE.md in every folder by hand.

**19.** New hire lacks team standards that live in your home directory. Root cause?  
A. Pearson VUE  
B. User-level `~/.claude/CLAUDE.md` is not shared via git  
C. Missing Batch API  
D. `tool_choice`

**20.** Verbose architecture brainstorm should not pollute main context. Skill frontmatter?  
A. `context: fork`  
B. `isError: true`  
C. `stop_reason: end_turn`  
D. `paths: ["**"]` only

**21.** Restrict a codegen skill to file edits (no shell). Use:  
A. `allowed-tools` in skill frontmatter  
B. Temperature 0 only  
C. `/memory`  
D. Message Batches

**22.** Single known null-check bug with a clear stack trace. Prefer:  
A. Plan mode for three days  
B. Direct execution  
C. Batch overnight  
D. Independent review only, no fix

**23.** Claude inconsistently transforms feature flags. Best clarification?  
A. Longer adjectives  
B. 2–3 concrete before/after examples  
C. Remove all examples  
D. Sentiment

**24.** Explore a huge unfamiliar module without exhausting main context:  
A. Read every file in the root agent  
B. Explore/subagent returning summaries  
C. Disable Read  
D. Only Glob forever

**25.** Split monolithic CLAUDE.md into testing, API, deploy topics:  
A. Delete all guidance  
B. `.claude/rules/` topic files (+ optional `@import`)  
C. Put everything in Bash  
D. User-only copy-paste

**26.** Confirm which memory files loaded when behavior differs by machine:  
A. `/compact`  
B. `/memory`  
C. `--print`  
D. `custom_id`

**27.** Personal variant of a team skill without affecting others:  
A. Overwrite project skill name in repo  
B. `~/.claude/skills/` with a **different** name  
C. Edit teammates’ machines  
D. Put secrets in CLAUDE.md

**28.** After planning a library migration, implementation should:  
A. Stay in endless plan mode  
B. Execute the chosen plan (direct), optionally keeping plan artifacts  
C. Switch to Batches for each edit  
D. Discard the plan always

**29.** Find all callers of `authorizePayment` across the repo:  
A. Glob `**/*`  
B. Grep for the symbol  
C. Edit  
D. escalate_to_human

**30.** (Select **two**.) Good plan-mode triggers include:  
A. Choosing between integration approaches with infra impact  
B. Adding one date validation in a known function  
C. Migrating a library touching 45+ files  
D. Renaming a local variable in one file

---

## Scenario C — Multi-Agent Research System (Q31–45)

Coordinator delegates to web search, document analysis, synthesis, and report agents via the Agent SDK.

**31.** Topic “AI impact on creative industries” yields only visual-arts coverage. Logs show subtasks: digital art, graphic design, photography. Root cause?  
A. Synthesis can’t spot gaps  
B. Coordinator decomposition too narrow  
C. Web agent queries solely at fault  
D. Doc agent filters music on purpose (unstated)

**32.** Web subagent times out. Best error back to coordinator?  
A. Empty success  
B. Structured failure type, query, partials, alternatives  
C. Kill entire pipeline always  
D. Generic “unavailable” after hiding details

**33.** Synthesis waits on coordinator for simple date checks (85% of needs). Best latency fix?  
A. Give synthesis all web tools  
B. Scoped `verify_fact` for simple checks; deep work still via coordinator  
C. Batch all verifications only at the very end always  
D. Speculative cache everything

**34.** Synthesis lacks URLs that search already found. Fix?  
A. Hope for memory  
B. Pass complete findings (structured) into synthesis prompt  
C. Fine-tune  
D. `tool_choice: auto` only

**35.** Coordinator `allowedTools` omits Task. Effect?  
A. Faster research  
B. Cannot spawn subagents  
C. Automatic MCP install  
D. Plan mode on

**36.** Run search + doc analysis concurrently:  
A. Task calls on separate turns only  
B. Multiple Task tool calls in one coordinator response  
C. One shared subagent thread only  
D. Bash `sleep`

**37.** Two papers disagree on a market %. Report should:  
A. Pick higher number  
B. Keep both with source attribution (+ dates when relevant)  
C. Drop quantitative claims  
D. Average silently

**38.** Why route all subagent traffic through the coordinator?  
A. Fashion  
B. Observability, consistent errors, controlled info flow  
C. Required by JSON Schema  
D. Batches mandate it

**39.** Downstream context budget is tight. Upstream agents should return:  
A. Full chain-of-thought dumps  
B. Structured key facts, citations, relevance scores  
C. Screenshots only  
D. Nothing

**40.** Iterative refinement when synthesis has gaps:  
A. Ship gaps quietly  
B. Coordinator re-delegates targeted queries, then re-synthesizes  
C. Delete synthesis agent  
D. Only add few-shots to users

**41.** Preserve provenance through summarization:  
A. Free-text only  
B. Claim–source mappings carried into synthesis  
C. Strip URLs to save tokens always  
D. Rely on lost-in-the-middle

**42.** Subagent recovers from one transient HTTP 503 locally. It should:  
A. Always bubble to coordinator first  
B. Retry locally; propagate only if still failing, with context  
C. Mark success empty  
D. Crash coordinator

**43.** Parallel agents duplicated the same blog. Prevention?  
A. Partition scopes (subtopics/source types) in coordinator assignments  
B. Ban web search  
C. Higher temperature  
D. User CLAUDE.md

**44.** Put key multi-source findings in a long aggregate prompt:  
A. Bury summary in the middle only  
B. Lead with key findings summary + section headers  
C. Random order  
D. Omit headers

**45.** (Select **two**.) Subagent context truths:  
A. Isolated by default  
B. Automatically inherits full coordinator transcript  
C. Needs explicit prompt-provided findings  
D. Shares memory with sibling agents automatically

---

## Scenario D — Claude Code for CI (Q46–60)

You integrate Claude Code into CI for PR review, test generation, and feedback. You also extract structured findings for bots.

**46.** Job hangs on `claude "Analyze this PR for security issues"`. Fix?  
A. `CLAUDE_HEADLESS=true`  
B. `claude -p "Analyze this PR for security issues"`  
C. `--batch`  
D. Only `< /dev/null`

**47.** Manager wants Message Batches for (1) blocking pre-merge checks and (2) overnight debt reports. Evaluate:  
A. Batch both  
B. Batch debt reports only; keep sync for pre-merge  
C. Sync both forever for ordering myths  
D. Batch pre-merge only

**48.** 14-file PR review is uneven and contradictory. Restructure:  
A. Bigger context window alone  
B. Per-file local passes + cross-file integration pass  
C. Majority vote of three full-PR runs only  
D. Ban PRs >3 files

**49.** Need machine-parseable review findings for inline comments:  
A. Hope prose parses  
B. `--output-format json` with `--json-schema`  
C. Screenshots  
D. `/memory`

**50.** Same CI session that generated code also reviews it and misses bugs. Better?  
A. Add “be critical” to same session  
B. Independent review instance without generator reasoning  
C. Disable CLAUDE.md  
D. Only use Batches

**51.** Re-review leaves duplicate nits after authors fixed half. Instruct Claude to:  
A. Repeat all historical findings  
B. Include prior findings; report new/still-open only  
C. Ignore the diff  
D. Review random files

**52.** Test generation invents scenarios already covered. Improve by:  
A. Hiding existing tests  
B. Providing existing tests in context + standards in CLAUDE.md  
C. Raising temperature  
D. Removing fixtures docs

**53.** “Be conservative” still yields style-noise FPs. Better prompt change?  
A. Longer conservatism sermon  
B. Explicit categorical criteria (report X, skip Y) with examples  
C. Confidence-only filter  
D. Sentiment

**54.** Few-shot review examples should demonstrate:  
A. Only perfect code  
B. Desired format + ambiguous borderline cases  
C. Unrelated poems  
D. API billing

**55.** Strict tool_use schema stops JSON parse errors but totals still wrong. Next?  
A. Nothing — schema guarantees semantics  
B. Semantic validation + retry with specific errors  
C. Delete schema  
D. Fine-tune on wrong totals

**56.** Batch of 100 docs; 7 fail length limits. Action?  
A. Resubmit all 100  
B. Resubmit failed `custom_id`s with chunking  
C. Drop custom_id  
D. Switch to computer use

**57.** Why is Batch wrong for merge gates?  
A. 50% more expensive  
B. Up to 24h / no latency SLA; blocks developers  
C. Cannot use custom_id  
D. Forbids JSON

**58.** Field missing in many PDFs; model invents values because field is required. Fix schema:  
A. Keep required  
B. Optional/nullable (+ unclear enum as needed)  
C. Require two copies  
D. Max length 1

**59.** Path-scoped CI review rules for `**/terraform/**/*.tf`:  
A. User CLAUDE only  
B. `.claude/rules/` with matching paths frontmatter  
C. Skills without paths  
D. Glob tool replacement for rules

**60.** (Select **two**.) True about Message Batches:  
A. ~50% cost savings  
B. Supports multi-turn tool calling inside one request  
C. Use `custom_id` to correlate results  
D. Guaranteed sub-second SLA

---

## Answer key — Paper 1

| # | Ans | Brief why |
|---|---|---|
| 1 | B | Deterministic gate for money/identity |
| 2 | B | Descriptions are primary selection signal |
| 3 | B | Criteria + few-shot; not confidence/sentiment |
| 4 | B | Honor explicit human request |
| 5 | B | stop_reason control flow |
| 6 | B | Hook = guarantee |
| 7 | B | Trim before context accumulate |
| 8 | B | Case facts block |
| 9 | B | Clarify multi-match |
| 10 | B | Decompose + unify |
| 11 | B | Business non-retryable structured error |
| 12 | B | Structured handoff |
| 13 | B | PostToolUse normalize |
| 14 | B | Policy gap → escalate |
| 15 | A,B | Gates/hooks not prose |
| 16 | B | Project commands |
| 17 | B | Plan for architecture |
| 18 | B | Glob path rules |
| 19 | B | User scope not shared |
| 20 | A | Fork isolates verbosity |
| 21 | A | allowed-tools |
| 22 | B | Direct for narrow fix |
| 23 | B | Concrete I/O |
| 24 | B | Explore/subagent summaries |
| 25 | B | Modular rules |
| 26 | B | /memory diagnose |
| 27 | B | Personal different name |
| 28 | B | Plan then execute |
| 29 | B | Grep content |
| 30 | A,C | Complex/multi-approach |
| 31 | B | Coordinator decomposition |
| 32 | B | Structured error context |
| 33 | B | Scoped verify_fact |
| 34 | B | Explicit context pass |
| 35 | B | Need Task allow |
| 36 | B | Parallel Tasks one turn |
| 37 | B | Annotate conflicts |
| 38 | B | Hub-and-spoke benefits |
| 39 | B | Compact structured upstream |
| 40 | B | Iterative re-delegate |
| 41 | B | Claim-source maps |
| 42 | B | Local then propagate |
| 43 | A | Partition scopes |
| 44 | B | Fight lost-in-middle |
| 45 | A,C | Isolation + explicit pass |
| 46 | B | -p non-interactive |
| 47 | B | Batch only latency-tolerant |
| 48 | B | Multi-pass review |
| 49 | B | JSON schema CLI |
| 50 | B | Independent reviewer |
| 51 | B | Delta re-review |
| 52 | B | Existing tests in context |
| 53 | B | Explicit criteria |
| 54 | B | Format + ambiguity |
| 55 | B | Semantic retry loop |
| 56 | B | Partial custom_id retry |
| 57 | B | No SLA / long window |
| 58 | B | Nullable stops fabrication |
| 59 | B | Path-scoped rules |
| 60 | A,C | Cost + custom_id; no multi-turn tools/SLA |

**Scoring guide:** treat each multi-select as all-or-nothing. Aim ≥80% (48/60) before scheduling; review every miss against domain notes.
