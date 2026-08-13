# Skills, Plan Mode & CI/CD

> Domain: **Claude Code (20%)** · Tasks 3.2, 3.4–3.6  
> Theme: **isolate noisy work; plan when architecture is unclear; `-p` for CI.**

## Slash commands & skills (Task 3.2)

| Artifact | Project (shared) | User (personal) |
|---|---|---|
| Slash commands | `.claude/commands/` | `~/.claude/commands/` |
| Skills | `.claude/skills/*/SKILL.md` | `~/.claude/skills/` (**different names** so you don’t shadow teammates) |

### Skill frontmatter (know cold)

| Field | Purpose |
|---|---|
| `context: fork` | Run in **isolated sub-agent** — verbose/exploratory output doesn’t pollute main chat |
| `allowed-tools` | Restrict tools during the skill (e.g. write-only; block destructive Bash) |
| `argument-hint` | Prompt user for required args when invoked bare |

Choose **skills** for on-demand workflows; **CLAUDE.md** for always-loaded standards.

### Worked bugs

| Stem | Fix |
|---|---|
| Shared `/review` for whole team | `.claude/commands/` in repo — **not** `~/` |
| Brainstorm floods main context | `context: fork` |
| Skill can `rm -rf` via Bash | Restrict `allowed-tools` |
| `/gen-entity` with no name | `argument-hint` |

## Plan mode vs direct execution (Task 3.4)

| Use **plan mode** when | Use **direct execution** when |
|---|---|
| Large-scale / multi-file changes | Single well-scoped fix |
| Multiple valid approaches | Clear stack-trace bug in one function |
| Architectural decisions (microservices split, library migration across 45 files) | Add one validation check |
| Need safe exploration before commits | Scope and approach already known |

Patterns:

- Plan for investigation → then execute the chosen plan.  
- **Explore subagent** for verbose discovery; return summaries to protect main context.  
- Don’t start direct and “maybe plan later” when complexity is **already stated**.

## Iterative refinement (Task 3.5)

| Technique | When |
|---|---|
| **2–3 concrete I/O examples** | Prose descriptions yield inconsistent transforms |
| **Test-driven iteration** | Write tests first; share failures to guide fixes |
| **Interview pattern** | Unfamiliar domain — Claude asks questions before coding |
| **Single message with all interacting issues** | Fixes interact |
| **Sequential fixes** | Issues are independent |

## Claude Code in CI/CD (Task 3.6)

| Flag / practice | Why |
|---|---|
| `-p` / `--print` | Non-interactive: run prompt → stdout → exit (fixes CI hangs) |
| `--output-format json` + `--json-schema` | Machine-parseable findings → inline PR comments |
| Project **CLAUDE.md** | Supplies standards/fixtures/review criteria to CI Claude |
| **Independent review session** | Same session that wrote the code is worse at reviewing it |
| Prior findings in context | Re-review: report only **new / still open** issues |
| Existing tests in context | Avoid duplicate generated tests |

**Not real (common distractors):** `CLAUDE_HEADLESS=true`, `--batch` flag for Claude Code CLI, “stdin from `/dev/null` only” as the documented fix.

### Worked bugs

| Stem | Fix |
|---|---|
| CI hangs waiting for input | `claude -p "..."` |
| Duplicate nits on re-review | Include prior findings; delta only |
| Generated tests redo existing cases | Provide existing tests + fixture standards in CLAUDE.md |
| Generator session self-reviews and misses design bugs | Fresh independent instance |

## Build checklist

1. Project slash command in `.mcp`-adjacent `.claude/commands/`; clone on second machine — it appears.
2. Skill with `context: fork` + tight `allowed-tools` + `argument-hint`.
3. Plan mode on a multi-approach migration; direct on a one-line validation.
4. Explore subagent for a noisy discovery phase.
5. CI script: `-p`, JSON schema output, CLAUDE.md standards.
6. Second-session review vs same-session self-review — note quality difference.

## Exam traps

- Personal `~/` path for “team” commands.
- Direct execution for monolith→microservices.
- Plan mode for a trivial null check.
- Fake env vars / flags for headless CI.
- Same-session self-review as “good enough.”

## Exam signals

- CI hang → `-p`.  
- Architecture / 40+ files / many approaches → plan mode.  
- Verbose skill → `context: fork`.  
- Overnight debt vs pre-merge → Domain 4 batch decision; CI review still needs sync + `-p`.
