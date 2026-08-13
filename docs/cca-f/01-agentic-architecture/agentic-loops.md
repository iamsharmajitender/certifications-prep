# Agentic Loops

> Domain: **Agentic Architecture & Orchestration (27%)** · Task 1.1  
> Highest-weight domain. The agentic loop is **deterministic control flow in your code** — not a prompt trick, not a chatbot turn, not “retry until it feels done.”

Grounded in the official Exam Guide (CCAR-F v1.0) and the [Messages API](https://docs.anthropic.com/en/api/messages) `stop_reason` contract.

## What an agentic loop is

Four steps, repeated until completion:

1. **Send a request** to Claude (Messages API) with conversation history — system prompt, prior turns, and any prior **tool results**.
2. **Inspect `stop_reason`** — the authoritative signal for what happens next.
3. If **`"tool_use"`** → execute the requested tool(s), **append** tool results to history, send again.
4. If **`"end_turn"`** → stop; present the final response to the user.

Step 3 is where production loops break: if tool results are **not** appended, the model never sees what happened and cannot reason about the next action.

| Concept | Exam truth |
|---|---|
| **Who decides the next tool?** | The **model** (model-driven), not a fixed decision tree |
| **How does the model “see” tool output?** | Tool results are **appended to conversation history** |
| **Primary stop signal** | `stop_reason == "end_turn"` |
| **Continue (tools) signal** | `stop_reason == "tool_use"` |
| **Only reliable loop control** | `stop_reason` — not NL parsing, text checks, or caps-as-primary |

## Exam-relevant `stop_reason` values

The Exam Guide keys the two values a **basic** loop branches on:

| Value | Loop action |
|---|---|
| `"tool_use"` | Continue — run tools, append results, call again |
| `"end_turn"` | Terminate — return final assistant content |

### Production values (know for real systems; rarely the exam’s main distractors)

Per the current Messages API, responses may also return:

| Value | Meaning | Typical handling |
|---|---|---|
| `"max_tokens"` | Hit `max_tokens` / model max | Treat as truncated; maybe continue or fail soft |
| `"stop_sequence"` | Hit a custom `stop_sequences` match | Stop (or handle per your design) |
| `"pause_turn"` | Long-running turn paused (e.g. server tools) | Return the response in a follow-up to continue |
| `"refusal"` | Policy/refusal path | Do **not** treat as normal completion with tools |
| `"model_context_window_exceeded"` | Context window filled | Handle like truncation / compact / restart with summary |

**Practical rule:** anything other than `"end_turn"` means “not finished in the normal sense — check why,” not “assume `tool_use`.”

## Model-driven vs preconfigured trees

| Style | When |
|---|---|
| **Model-driven** (Claude picks tools from context + descriptions) | Default for support, research, exploratory coding — flexes to unplanned edge cases |
| **Preconfigured trees / fixed sequences** | Only when business logic needs **deterministic** ordering (ID before refund, security checks) → enforce with **hooks / gates** (Task 1.4), not prose |

## The three anti-patterns (spot these in stems)

| Anti-pattern | Why it’s wrong | What it actually “fixes” |
|---|---|---|
| **Parse NL** (“I’m done” / “task complete”) | Ambiguous — model may say finished analyzing *file 1* while more work remains | Nothing reliably |
| **Iteration cap as primary stop** | Cuts useful work short *or* wastes iterations | Runaway loops only — OK as a **safety net**, never primary |
| **Check for assistant text** (`content[0].type == "text"`) | Text often accompanies `tool_use` (“I’ll look that up…”) | Causes **premature termination** |

### Extra distractor: force `tool_choice: "any"` to “prevent text”

Wrong fix for premature stops. Forcing a tool even when the agent is genuinely done can create an **infinite loop**. Let the model signal completion via `stop_reason`.

### Premature exit vs runaway loop (different bugs, different fixes)

| Symptom | Wrong “fix” | Right fix |
|---|---|---|
| Stops mid-task on complex queries | Raise iteration cap to 15 | Check `stop_reason`, not content type / NL |
| Agent never stops / burns tokens | Hope `stop_reason` alone with no bound | Keep `stop_reason` primary; add a **high** safety cap + warn/log |

## Worked bug: premature termination

**Broken:** loop exits when `response.content[0].type == "text"`.

**What happens:** Claude returns text *and* a `tool_use` block (“Let me look up your order” + `lookup_order`). Code sees text at `[0]`, returns early, user gets an incomplete answer.

**Fixed:**

```text
while iterations < MAX_SAFE:          # safety net only
  response = client.messages.create(..., tools=tools, messages=messages)
  if response.stop_reason == "tool_use":
      messages.append(assistant_turn(response))
      messages.append(tool_results_turn(run_tools(response)))
      continue
  if response.stop_reason == "end_turn":
      return final_text(response)
  # else: handle max_tokens / refusal / pause_turn / …
```

## Correct control-flow sketch

```text
while True:
  response = client.messages.create(..., tools=tools, messages=messages)
  if response.stop_reason == "tool_use":
      results = run_tools(response.content)   # execute each tool_use block
      messages.append(assistant_turn)
      messages.append(tool_result_turn)       # critical: feed results back
      continue
  if response.stop_reason == "end_turn":
      break
```

## Build checklist (hands-on)

Matches the Exam Guide’s “build a multi-tool agent” intent:

1. Register **≥2 tools** with clear `input_schema` / descriptions (forces model-driven selection).
2. Loop on `messages.create` → branch only on `stop_reason`.
3. On `tool_use`: extract blocks → execute → append **assistant** turn + **user** `tool_result` turn.
4. On `end_turn`: return final text.
5. Prompt that needs **sequential** tools (search then calculate) — confirm ≥2 tool iterations.
6. Add `MAX_ITERATIONS` (e.g. 20) as a **fallback** with a warning log — it should almost never fire.

## Exam signals

- Stem: incomplete answers when Claude “explains then calls a tool” → replace text/type checks with `stop_reason`.
- Distractor: “raise the iteration cap so complex tasks finish” → wrong for **premature** exits; caps don’t fix bad completion detection.
- Distractor: `tool_choice: "any"` so it “never returns text” → can infinite-loop; not a completion signal.
- Distractor: parse “I have finished” → always wrong as primary control.
- “Skips verification before refund” → that’s **gates/hooks** (1.4/1.5), not loop `stop_reason` trivia — but same theme: **code** for guarantees, prompts for soft guidance.

## Optional external practice

Third-party walkthroughs (e.g. [Claude Certification Guide — 1.1 Agentic Loops](https://claudecertificationguide.com/learn/1-agentic-architecture/1-1-agentic-loops)) can be useful for drills — study them **on their site**. This repo does **not** mirror their curriculum verbatim; keep Anthropic’s Exam Guide + API docs as the source of truth.
