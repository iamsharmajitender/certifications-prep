# Context Preservation

> Domain: **Context Management & Reliability (15%)** · Tasks 5.1, 5.4  
> Theme: **what you keep in the window decides whether agents forget money, citations, and code truth.**

## Protect critical facts from summarization (Task 5.1)

Progressive summarization often **destroys** amounts, dates, percentages, and customer-stated expectations.

### Persistent “case facts” block (highest-leverage pattern)

- Extract transactional facts (order IDs, amounts, statuses, dates, promised actions).  
- Include that block in **every** subsequent prompt, **outside** the summarized history.  
- **Never summarize the case-facts block itself.**  
- For multi-issue sessions, keep a structured issue layer per concern.

This is the standard fix when a support agent “forgets” an $84.50 refund promise after a long chat.

## Trim tool results early

Order lookups returning 40+ fields when 5 matter → trim to relevant fields **before** they accumulate in context.

Upstream agents should return **structured** key facts / citations / scores — not verbose reasoning chains — when downstream has a tight budget.

## Lost in the middle

Models attend best to **beginning and end** of long inputs; middle findings get dropped.

Mitigations:

- Put **key findings summary at the beginning**.  
- Organize details with **explicit section headers**.  
- Require subagents to include metadata (dates, locations, method context) for accurate synthesis.

## Always pass needed history

Subsequent API calls must include the conversation turns required for coherence (don’t drop `tool_result` turns the model still needs — agents will re-call tools).

## Large codebase exploration (Task 5.4)

| Symptom | Mitigation |
|---|---|
| Inconsistent answers; “typical patterns” instead of specific classes | Context degradation |
| Verbose discovery filling the window | **Explore / subagents** return summaries; main agent coordinates |
| Need memory across compact boundaries | **Scratchpad files** with key findings |
| Crash / resume | Agents export state; coordinator loads **manifest** into prompts |
| Context full of discovery junk | `/compact` during extended sessions |

Flow: summarize phase N findings → spawn phase N+1 subagents with those summaries injected.

## Worked bugs

| Stem | Fix |
|---|---|
| Refund amount lost after summary | Case-facts block every turn |
| Research drops middle sources | Lead with key summary + headers |
| Agent cites “typical Spring” not this repo | Scratchpad + focused subagents |
| Mid-migration crash | Manifest export/reload |
| Window full of Grep dumps | `/compact` + subagent isolation |

## Build checklist

1. Implement case-facts extraction + persistence across a 10-turn support script.  
2. Trim a fat MCP order payload to return-relevant fields.  
3. Reorder a long aggregate prompt: summary first, sectioned details.  
4. Scratchpad file updated by exploration agent; later questions read it.  
5. Crash recovery: write manifest → reload into coordinator.  
6. Use `/compact` once discovery noise dominates.

## Exam traps

- “Just raise max_tokens / context” as the only fix for forgotten facts.  
- Summarizing the case-facts block.  
- Burying the only critical paragraph in the middle of a huge paste.  
- Full-repo Read instead of Grep→Read (+ scratchpads).  
- Silent drop of tool_result history to “save tokens.”

## Exam signals

- Forgotten amounts/IDs → case facts.  
- Missing middle citations → position + structure.  
- Vague long coding session → scratchpads + subagents + `/compact`.
