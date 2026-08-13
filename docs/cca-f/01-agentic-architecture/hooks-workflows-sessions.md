# Hooks, Workflows & Sessions

> Domain: **Agentic Architecture (27%)** · Tasks 1.4–1.5, 1.7  
> Theme: **prompts are probabilistic; production guarantees are code.**

## Programmatic enforcement vs prompt guidance (Task 1.4)

| Need | Mechanism | Reliability |
|---|---|---|
| Soft preference / tone / style | System prompt, few-shot | Probabilistic (non-zero miss rate) |
| Hard business rule (ID before refund, $ cap, regulated order) | **Prerequisite gates / hooks** | Deterministic |

**Exam mantra:** enhanced prompts, few-shots, and “mandatory” wording all help — and still fail some % of the time. When the scenario involves **money, identity, security, or compliance**, reject prompt-only answers.

### Prerequisite gates

Code that **blocks** a downstream tool until a prior condition is met in-session:

```text
process_refund  blocked until  get_customer returned verified customer_id
```

Even if the model *tries* to call `process_refund` early, the gate refuses and forces the correct path. That is the point of deterministic enforcement.

### Structured handoffs (human escalation)

When escalating mid-process, compile a packet the human can use **without the transcript**:

- Customer ID / identifiers  
- Root cause analysis  
- Amounts / policy cites  
- Recommended action  

Missing “recommended action” leaves the human blind.

### Multi-concern requests

Decompose into distinct items → investigate (often in parallel with shared **case facts**) → synthesize **one** unified resolution. Don’t only handle the first sentence.

## Agent SDK hooks (Task 1.5)

| Hook pattern | Use | Example |
|---|---|---|
| **PostToolUse** | Transform results **before** the model sees them | Unix ts → ISO; status `1/2/3` → enums |
| **Tool-call interception (pre)** | Block / redirect outbound calls | Refund > $500 → block + `escalate_to_human` |

| Choose hooks when… | Choose prompts when… |
|---|---|
| You need a **guarantee** | Approximate compliance is OK |
| Heterogeneous MCP formats confuse reasoning | You want softer style guidance |
| Policy must never be bypassed | You’re still exploring behavior |

## Session state: resume vs fork vs fresh (Task 1.7)

| Mechanism | When |
|---|---|
| `--resume <session-name>` | Prior context still mostly valid; continue a named investigation |
| `fork_session` | Explore divergent approaches from a **shared** analysis baseline |
| **New session + structured summary** | Prior **tool results are stale** (heavy refactors) — more reliable than resuming with junk |

Skills for resumed sessions:

- Tell the agent **which files changed** for targeted re-analysis (don’t force full re-explore).
- Prefer fresh+summary when tool outputs no longer match the codebase.

## Worked bugs

| Stem | Wrong answer | Right answer |
|---|---|---|
| 8–12% skip `get_customer` before refunds | Stronger prompt / more few-shots | Programmatic prerequisite gate |
| Refunds over $500 still execute | “Please don’t” in system prompt | Interception hook + redirect |
| CRM Unix vs ISO dates confuse agent | Ask the user to convert | PostToolUse normalization |
| Resume after huge refactor cites deleted APIs | Keep `--resume` forever | New session + structured current summary |
| Compare two test strategies from one analysis | Two unrelated new chats with no shared baseline | `fork_session` |

## Build checklist

1. Gate: block `process_refund` until verified customer ID exists in session state.
2. Prove the gate: force an early refund tool call — it must fail closed.
3. Interception hook: amount threshold → escalate path.
4. PostToolUse: normalize ≥2 timestamp/status formats from different MCP tools.
5. Multi-concern ticket → decompose → unified reply.
6. Named `--resume`, one `fork_session` branch, and one fresh+summary path after intentional staleness.

## Exam traps

- Prompt-only fixes for financial ordering → always weaker than gates.
- Treating iteration of prompts as “deterministic.”
- Using PostToolUse when you needed to **block** the call (wrong hook phase).
- Blind resume with stale tool results after large code changes.
- Handoff that is only “please help” with no structured case packet.

## Exam signals

- Sample-style “skips verification” → **gate**, not more prompting.
- Heterogeneous MCP payloads → **PostToolUse**.
- Policy ceiling breached → **interception** hook.
- Stale resume → **fresh + summary**.
- Divergent design exploration → **`fork_session`**.
