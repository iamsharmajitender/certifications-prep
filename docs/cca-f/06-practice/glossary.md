# Glossary

> Acronyms and concepts that show up on CCAR-F.

## Agentic architecture

| Term | Definition |
|---|---|
| Agentic loop | Request → inspect `stop_reason` → maybe run tools → append results → repeat |
| `stop_reason` | API signal: exam loop branches on `"tool_use"` / `"end_turn"`; API also has `max_tokens`, `stop_sequence`, `pause_turn`, `refusal`, `model_context_window_exceeded` |
| Hub-and-spoke | Coordinator mediates all subagent traffic |
| Task tool | SDK mechanism to spawn subagents |
| `allowedTools` | Allow-list of tools an agent may call; must include `Task` for coordinators |
| AgentDefinition | Subagent config: description, system prompt, tool restrictions |
| PostToolUse hook | Runs after a tool; normalize/transform results before the model sees them |
| Tool-call interception | Pre-hook that can block/redirect outbound tool calls |
| Prerequisite gate | Programmatic block until a prior tool succeeded |
| Prompt chaining | Fixed sequential passes (e.g. per-file then integration) |
| Adaptive decomposition | Subtasks generated from intermediate discoveries |
| `fork_session` | Branch a session to explore alternatives from a shared baseline |
| `--resume` | Continue a named prior session |

## Tools & MCP

| Term | Definition |
|---|---|
| MCP | Model Context Protocol — standard for tools/resources into Claude |
| MCP tool | Action the model can invoke |
| MCP resource | Readable catalog/content handle (schemas, issue lists) |
| `isError` | MCP flag marking a tool result as failure |
| `tool_choice` | `auto` / `any` / forced named tool |
| `.mcp.json` | Project-scoped MCP server config |
| `~/.claude.json` | User-scoped MCP / Claude config |
| Grep / Glob / Read / Write / Edit / Bash | Built-in filesystem/shell tools |

## Claude Code

| Term | Definition |
|---|---|
| CLAUDE.md | Instruction/memory file (user / project / directory) |
| `@import` | Include external files from CLAUDE.md |
| `.claude/rules/` | Topic or path-scoped rule files |
| paths frontmatter | YAML globs controlling when a rule loads |
| `.claude/commands/` | Project slash commands |
| SKILL.md | Skill definition + frontmatter |
| `context: fork` | Run skill in isolated sub-agent context |
| Plan mode | Explore/design before editing |
| Explore subagent | Isolates verbose discovery; returns summaries |
| `-p` / `--print` | Non-interactive CLI mode for CI |
| `/memory` | Show loaded memory files |
| `/compact` | Compress conversation context |

## Prompt & structured output

| Term | Definition |
|---|---|
| Few-shot | In-prompt input→output examples |
| tool_use | Model emits a structured tool call (often for schema’d extraction) |
| JSON Schema | Field types/required/enums for structured outputs |
| Message Batches API | Async bulk API (~50% cost, ≤24h, no multi-turn tools) |
| `custom_id` | Correlates batch requests and results |
| Multi-pass review | Separate focused passes (local + integration) |
| Independent review instance | Fresh session without generator’s reasoning |

## Context & reliability

| Term | Definition |
|---|---|
| Case facts block | Persistent structured facts kept outside summaries |
| Lost in the middle | Middle-of-context info under-attended |
| Scratchpad | File persisting key findings across context limits |
| Manifest (crash recovery) | Exported agent state coordinator reloads on resume |
| Stratified sampling | Sample across segments to measure true error rates |
| Claim-source mapping | Structured link from assertion to evidence/URL |
| Coverage annotation | Marks gaps when sources failed or were missing |
| HITL | Human-in-the-loop review / escalation |
