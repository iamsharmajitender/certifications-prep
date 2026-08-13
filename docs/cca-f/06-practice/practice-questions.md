# Practice Questions (by domain)

> ~40 drills. Answers + short explanations at the bottom. Do these before the full papers.

---

## Domain 1 — Agentic (Q1–10)

**1.** Your loop sometimes stops while Claude still emitted `tool_use` blocks because you exit when assistant text is non-empty. What’s wrong?  
A) Text always means completion  
B) Assistant text can accompany `tool_use`; terminate only on `stop_reason == "end_turn"`  
C) You must ignore `stop_reason`  
D) You should parse “DONE” in the text  

**2.** Coordinator cannot spawn research subagents. Logs show Task calls rejected. Likely cause?  
A) Missing `"Task"` in coordinator `allowedTools`  
B) Subagents need `stop_reason`  
C) MCP `isError` not set  
D) Plan mode disabled  

**3.** Synthesis subagent writes a report with no URLs though search already ran. Most likely cause?  
A) Batch API used  
B) Search findings not copied into the synthesis prompt  
C) `tool_choice: any`  
D) `/compact` ran  

**4.** You need two test strategies explored from the same codebase analysis baseline. Best session tool?  
A) `--resume` only  
B) `fork_session`  
C) Message Batches  
D) `context: fork` on CLAUDE.md  

**5.** Refunds sometimes run before identity verification. Most effective fix?  
A) Few-shot “always verify first”  
B) Stronger system prompt wording  
C) Programmatic gate blocking refund until verified customer ID  
D) Sentiment-based block  

**6.** PostToolUse hooks are ideal to:  
A) Train the model  
B) Normalize timestamps/status codes before the model reads them  
C) Replace MCP entirely  
D) Set `tool_choice`  

**7.** Parallel subagent latency win comes from:  
A) Sequential Tasks across turns  
B) Multiple Task calls in one coordinator response  
C) Larger max_tokens  
D) Disabling tools  

**8.** Open-ended “add tests to legacy app” — best decomposition style?  
A) Always run fixed 10-step script  
B) Adaptive: map structure → prioritize → adjust as deps appear  
C) One giant prompt only  
D) Batch API only  

**9.** After a major refactor, resumed session cites deleted functions. Best approach?  
A) Keep resuming forever  
B) New session with structured summary of current state  
C) Raise temperature  
D) Remove CLAUDE.md  

**10.** Multi-concern ticket (billing + shipping). Best pattern?  
A) Handle only the first sentence  
B) Decompose items, investigate (parallel OK), synthesize one resolution  
C) Escalate immediately always  
D) One tool call max  

---

## Domain 2 — Tools & MCP (Q11–18)

**11.** `get_customer` and `lookup_order` are confused. Descriptions are one line each. First step?  
A) Build a keyword router  
B) Expand descriptions with formats, examples, boundaries  
C) Merge tools immediately  
D) Disable one tool randomly  

**12.** Policy violation errors should typically set:  
A) `isRetryable: true`  
B) `isRetryable: false` + clear explanation  
C) Empty success  
D) No `isError`  

**13.** Synthesis agent given 18 tools including full web search starts searching instead of writing. Fix?  
A) Add more tools  
B) Scope tools to role; optional narrow `verify_fact`  
C) Remove coordinator  
D) Use only Bash  

**14.** You must extract metadata before enrichment every time. Configure:  
A) `tool_choice: "auto"`  
B) Forced `tool_choice` for `extract_metadata`  
C) No tools  
D) Temperature 2  

**15.** Shared GitHub MCP for the team — where?  
A) `~/.claude.json` only  
B) `.mcp.json` with `${GITHUB_TOKEN}`  
C) Inside SKILL.md only  
D) `/memory`  

**16.** Expose DB schema list so the agent doesn’t probe blindly. Prefer:  
A) MCP resource catalog  
B) 50 few-shots  
C) Fine-tuning  
D) Computer use  

**17.** Find all `**/*.stories.tsx` files:  
A) Grep  
B) Glob  
C) Edit  
D) Message Batches  

**18.** Edit fails — multiple identical button labels. Fallback?  
A) Grep only  
B) Read + Write  
C) Escalate to human always  
D) `tool_choice: any`  

---

## Domain 3 — Claude Code (Q19–26)

**19.** Team-wide `/security-review` command belongs in:  
A) `~/.claude/commands/`  
B) `.claude/commands/`  
C) Root `package.json`  
D) Pearson VUE  

**20.** Terraform conventions should load only when editing `terraform/**`. Best:  
A) User CLAUDE.md essay  
B) `.claude/rules/` with paths glob  
C) Random skill  
D) Batch API  

**21.** Brainstorm skill floods main chat with alternatives. Frontmatter fix?  
A) `context: fork`  
B) `stop_reason: end_turn`  
C) `isError: true`  
D) `--resume`  

**22.** Migrate auth library across 40 files with two viable approaches. Start with:  
A) Direct execution  
B) Plan mode  
C) Batches only  
D) Disable MCP  

**23.** CI: `claude "review PR"` hangs. Fix:  
A) `CLAUDE_HEADLESS=true`  
B) `claude -p "review PR"`  
C) `--batch`  
D) stdin from `/dev/null` only  

**24.** Re-review after new commits duplicates old comments. Improve by:  
A) Ignoring prior findings  
B) Including prior findings; report only new/still-open  
C) Higher temperature  
D) Removing CLAUDE.md  

**25.** Personal experimental MCP server:  
A) Commit to `.mcp.json` for everyone  
B) `~/.claude.json`  
C) Pearson  
D) `tool_choice`  

**26.** Clarify a CSV→JSON transform Claude keeps mangling:  
A) Longer vague prose  
B) 2–3 concrete I/O examples  
C) Remove schema  
D) Sentiment analysis  

---

## Domain 4 — Prompt / Structured (Q27–34)

**27.** Review bot flags style nits and misses auth bugs; devs ignore it. Best first move?  
A) “Be more confident”  
B) Explicit categories: report security/bugs; skip minor style; maybe disable noisy categories  
C) Triple the few-shots of style nits  
D) Batch API  

**28.** Need schema-valid invoice JSON every time:  
A) “Return JSON please”  
B) tool_use + JSON schema (+ appropriate tool_choice)  
C) Regex on prose  
D) Computer use  

**29.** Model invents `po_number` when absent. Schema change?  
A) Make it required  
B) Optional/nullable  
C) Enum of random POs  
D) Increase max_tokens  

**30.** Validation fails because totals don’t match. Next request should include:  
A) Only “try again”  
B) Doc + failed extract + specific errors  
C) Empty prompt  
D) Fine-tune  

**31.** Overnight debt report + blocking pre-merge security check. Batches?  
A) Both  
B) Debt report only; sync for pre-merge  
C) Neither  
D) Pre-merge only  

**32.** Batch item fails context length. Recover?  
A) Rerun entire batch always  
B) Resubmit failed `custom_id`s, possibly chunked  
C) Delete custom_id  
D) Use sentiment  

**33.** Generator session asked to self-review misses design flaws. Better:  
A) Same session + “think harder”  
B) Independent Claude instance without generator context  
C) Disable tools  
D) `/compact` only  

**34.** 12-file PR review is shallow/contradictory. Restructure:  
A) One bigger context call  
B) Per-file local + cross-file integration passes  
C) Require majority of 5 identical full passes only  
D) Ask authors to never exceed 2 files  

---

## Domain 5 — Context / Reliability (Q35–40)

**35.** After summarization, agent forgets the $84.50 refund promise. Fix pattern?  
A) Higher temperature  
B) Persistent case-facts block each turn  
C) Remove tools  
D) Batch API  

**36.** Long research prompt buries critical middle sources. Mitigation?  
A) Put key findings summary at the start + headers  
B) Delete beginnings  
C) Only use batch  
D) Force `tool_choice: auto`  

**37.** User: “I want a person now.” Agent keeps troubleshooting. Correct?  
A) Continue until solved  
B) Escalate immediately  
C) Wait for negative sentiment score  
D) Ask them to rephrase  

**38.** Web subagent times out. Best return to coordinator?  
A) Empty success  
B) Structured error + partials + alternatives  
C) Crash whole job always  
D) `"search unavailable"` only  

**39.** Two reputable papers disagree on a percentage. Synthesis should:  
A) Pick the first  
B) Annotate both with sources (and dates)  
C) Drop both  
D) Average silently  

**40.** Overall extraction accuracy 97%, but shipping labels are 60%. Before full automation:  
A) Automate everything  
B) Segment by doc type/field; fix weak segments; stratified sample highs  
C) Trust aggregate only  
D) Remove confidence scores  

---

## Answer key

| # | Ans | Why |
|---|---|---|
| 1 | B | `stop_reason` is authoritative |
| 2 | A | Task must be allowed |
| 3 | B | No automatic inheritance |
| 4 | B | Divergent branches |
| 5 | C | Deterministic compliance |
| 6 | B | Normalize before model |
| 7 | B | One-response parallel Tasks |
| 8 | B | Open-ended → adaptive |
| 9 | B | Stale tool results |
| 10 | B | Decompose + synthesize |
| 11 | B | Descriptions first |
| 12 | B | Non-retryable business |
| 13 | B | Least privilege tools |
| 14 | B | Forced first tool |
| 15 | B | Project MCP + env |
| 16 | A | Resources = catalogs |
| 17 | B | Path patterns |
| 18 | B | Unique match fallback |
| 19 | B | Project commands |
| 20 | B | Path-scoped rules |
| 21 | A | Isolate verbose skill |
| 22 | B | Architectural plan mode |
| 23 | B | `-p` non-interactive |
| 24 | B | Delta re-review |
| 25 | B | User MCP scope |
| 26 | B | Concrete I/O |
| 27 | B | Explicit criteria |
| 28 | B | tool_use schema |
| 29 | B | Nullable prevents fab |
| 30 | B | Error-feedback retry |
| 31 | B | Latency fit |
| 32 | B | custom_id partial retry |
| 33 | B | Independent review |
| 34 | B | Attention dilution fix |
| 35 | B | Case facts |
| 36 | A | Position effects |
| 37 | B | Honor human request |
| 38 | B | Recoverable context |
| 39 | B | Provenance |
| 40 | B | Segment before automate |
