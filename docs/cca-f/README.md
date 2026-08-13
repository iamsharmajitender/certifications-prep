# CCA-F — Claude Certified Architect – Foundations Study Guide

Exam-focused study material for the **Claude Certified Architect – Foundations** exam (**CCAR-F**). Built for practitioners who design production Claude systems and want to **pass efficiently** — dense notes, decision rules, flashcards, and two full practice exams grounded in the official Exam Guide (v1.0, July 2026).

> Source: [Claude Certified Architect – Foundations Exam Guide](instructor_6nizmqk8tpzpfjvt6qmmav7rh_public_1783542750_Claude+Certified+Architect+–+Foundations+Exam+Guide.pdf) (Exam code: **CCAR-F**)

## Exam at a glance

| Attribute | Detail |
|---|---|
| Credential | Claude Certified Architect – Foundations |
| Exam code | CCAR-F |
| Questions | **60** (multiple-choice / multiple-response; each item states how many to select) |
| Structure | **4 scenarios** drawn at random from a bank of **6** |
| Duration | **120 minutes** (~2 min/question) |
| Delivery | Proctored (online and/or test center via Pearson VUE) |
| Passing score | Scaled **720** / 100–1,000 |
| Fee | $125 USD |
| Validity | **12 months** (free on-time renewal assessment) |
| Typical experience | 6+ months building with Claude API, Agent SDK, Claude Code, MCP |

## Blueprint weights (what to prioritize)

Spend study time proportional to weight.

| Weight | Domain | Section |
|---|---|---|
| **27%** | Agentic Architecture & Orchestration | [01 — Agentic Architecture](01-agentic-architecture/agentic-loops.md) |
| **20%** | Claude Code Configuration & Workflows | [03 — Claude Code](03-claude-code/claude-md-hierarchy.md) |
| **20%** | Prompt Engineering & Structured Output | [04 — Prompt Engineering](04-prompt-engineering/criteria-and-few-shot.md) |
| **18%** | Tool Design & MCP Integration | [02 — Tools & MCP](02-tool-design-mcp/tool-interfaces.md) |
| **15%** | Context Management & Reliability | [05 — Context & Reliability](05-context-reliability/context-preservation.md) |

## The six exam scenarios

You will see **4 of these 6** on exam day:

| # | Scenario | Primary domains |
|---|---|---|
| 1 | Customer Support Resolution Agent | Agentic, Tools/MCP, Context |
| 2 | Code Generation with Claude Code | Claude Code, Context |
| 3 | Multi-Agent Research System | Agentic, Tools/MCP, Context |
| 4 | Developer Productivity with Claude | Tools/MCP, Claude Code, Agentic |
| 5 | Claude Code for Continuous Integration | Claude Code, Prompt Engineering |
| 6 | Structured Data Extraction | Prompt Engineering, Context |

## How to use this guide

1. **Read domain notes** in weight order (27% → 20% → 20% → 18% → 15%).
2. **Drill [flashcards](06-practice/flashcards.md)** for active recall.
3. **Do [practice questions](06-practice/practice-questions.md)** by domain, then both full papers under timed conditions.
4. **Skim the [quick reference](06-practice/quick-reference.md)** the day before.

Each note page ends with **"Exam signals"** — patterns question writers repeatedly test.

### High-leverage decision rules (memorize these)

| Situation | Prefer | Avoid |
|---|---|---|
| Critical ordering (ID before refund) | **Programmatic gate / hook** | Prompt-only “always do X first” |
| Bad tool selection among similar tools | **Richer tool descriptions** | Keyword routers / consolidating as first step |
| Escalation miscalibration | **Explicit criteria + few-shot** | Self-reported confidence / sentiment |
| Shared team config | **Project-scoped** (`.claude/`, `.mcp.json`) | User-only `~/` paths |
| Complex multi-file / architecture | **Plan mode** | Jumping straight to direct execution |
| Guaranteed structured JSON | **`tool_use` + JSON schema** | “Please return JSON” prose |
| Blocking CI vs overnight jobs | Sync API vs **Message Batches** | Batch for pre-merge waits |
| Subagent needs prior findings | **Pass them in the prompt** | Assuming context inheritance |

## Contents

### 00 — Preparation
| File | Summary |
|---|---|
| [how-to-prepare.md](00-preparation/how-to-prepare.md) | Study plan, hands-on exercises, exam-day tips, out-of-scope list |

### 01 — Agentic Architecture & Orchestration (27%)
| File | Summary |
|---|---|
| [agentic-loops.md](01-agentic-architecture/agentic-loops.md) | `stop_reason`, tool-result append, anti-patterns |
| [multi-agent-orchestration.md](01-agentic-architecture/multi-agent-orchestration.md) | Hub-and-spoke, Task tool, parallel spawn, decomposition |
| [hooks-workflows-sessions.md](01-agentic-architecture/hooks-workflows-sessions.md) | Hooks, prerequisites, handoffs, resume/fork |

### 02 — Tool Design & MCP Integration (18%)
| File | Summary |
|---|---|
| [tool-interfaces.md](02-tool-design-mcp/tool-interfaces.md) | Descriptions, errors, `tool_choice`, scoping tools |
| [mcp-and-builtin-tools.md](02-tool-design-mcp/mcp-and-builtin-tools.md) | MCP servers/resources, Grep/Glob/Read/Write/Edit |

### 03 — Claude Code Configuration & Workflows (20%)
| File | Summary |
|---|---|
| [claude-md-hierarchy.md](03-claude-code/claude-md-hierarchy.md) | CLAUDE.md levels, `@import`, `.claude/rules/` |
| [skills-commands-plan-cicd.md](03-claude-code/skills-commands-plan-cicd.md) | Slash commands, skills, plan mode, CI `-p` |

### 04 — Prompt Engineering & Structured Output (20%)
| File | Summary |
|---|---|
| [criteria-and-few-shot.md](04-prompt-engineering/criteria-and-few-shot.md) | Explicit criteria, few-shot, false positives |
| [structured-output-and-batch.md](04-prompt-engineering/structured-output-and-batch.md) | Schemas, retries, batches, multi-pass review |

### 05 — Context Management & Reliability (15%)
| File | Summary |
|---|---|
| [context-preservation.md](05-context-reliability/context-preservation.md) | Case facts, lost-in-the-middle, trimming |
| [escalation-errors-provenance.md](05-context-reliability/escalation-errors-provenance.md) | Escalation, error propagation, provenance, human review |

### 06 — Practice
| File | Summary |
|---|---|
| [flashcards.md](06-practice/flashcards.md) | ~100 Q→A recall cards by domain |
| [practice-questions.md](06-practice/practice-questions.md) | Domain drills with explanations |
| [exam-paper-1.md](06-practice/exam-paper-1.md) | Full 60-question timed paper A + answer key |
| [exam-paper-2.md](06-practice/exam-paper-2.md) | Full 60-question timed paper B + answer key |
| [quick-reference.md](06-practice/quick-reference.md) | One-page cram sheet |
| [glossary.md](06-practice/glossary.md) | Terms & acronyms by domain |

---

*Unofficial study material derived from the published Exam Guide and Anthropic public docs (e.g. Messages API). Always cross-check against the current Anthropic Partner Academy exam page — blueprints can change.*

*Third-party curricula (e.g. claudecertificationguide.com) are useful for extra drills on their sites; this repo does **not** mirror them. Each domain note here includes worked bugs, exam traps, and build checklists written for this guide.*
