# CLAUDE.md Hierarchy & Rules

> Domain: **Claude Code Configuration & Workflows (20%)** · Tasks 3.1, 3.3  
> Theme: **right scope (user vs project vs path) beats a bigger blob of instructions.**

## Configuration hierarchy (Task 3.1)

| Level | Path | Shared via git? |
|---|---|---|
| **User** | `~/.claude/CLAUDE.md` | No — only that developer |
| **Project** | `.claude/CLAUDE.md` or root `CLAUDE.md` | Yes |
| **Directory** | Subdirectory `CLAUDE.md` | Yes (scoped to that tree) |

**Classic bug:** new teammate “doesn’t get” instructions because someone put them in **user-level** memory. Fix: move to **project-level**.

### Modular organization

| Technique | Use |
|---|---|
| **`@import`** | Pull external standards files into CLAUDE.md per package |
| **`.claude/rules/`** | Topic files (`testing.md`, `api-conventions.md`) instead of one monolith |
| **`/memory`** | Verify which memory files are loaded when behavior differs across machines/sessions |

### Skills vs CLAUDE.md

| | CLAUDE.md / rules | Skills / slash commands |
|---|---|---|
| Loading | Often always / path-conditional | **On-demand** invocation |
| Best for | Universal standards | Task-specific workflows |

## Path-specific rules (Task 3.3)

YAML frontmatter with `paths` globs — rules load **only when editing matching files** (saves tokens + relevance).

```yaml
---
paths:
  - "**/*.test.tsx"
  - "**/*.test.ts"
  - "terraform/**/*"
---
# Conventions for matching files only…
```

| Situation | Prefer |
|---|---|
| Tests / configs **spread across** the repo | `.claude/rules/` + globs (`**/*.test.tsx`) |
| Conventions tied to one package tree | Subdirectory CLAUDE.md **or** `paths: ["src/api/**/*"]` |
| Always-on team standards | Project CLAUDE.md |
| Conventions spanning multiple trees (`/rfcs` + `/docs`) | One rules file with multiple globs |

Directory-bound CLAUDE.md **cannot** easily cover colocated tests in every folder — globs can.

### Worked bug: colocated tests

**Stem:** `Button.test.tsx` next to `Button.tsx` everywhere; want one test convention automatically.

| Option | Verdict |
|---|---|
| `.claude/rules/` + `**/*.test.tsx` | **Correct** — automatic by path |
| Giant root CLAUDE.md sections + hope inference | Unreliable |
| Skills only (manual invoke) | Not automatic |
| Subdirectory CLAUDE.md in every folder | Painful; doesn’t scale |

## Worked bugs

| Stem | Fix |
|---|---|
| Hire missing standards | Move `~/` instructions → project CLAUDE.md / rules |
| Monolith CLAUDE.md unmaintainable | Split into `.claude/rules/` (+ `@import`) |
| Terraform conventions pollute app TS edits | Path-scoped rules for `terraform/**/*` |
| Inconsistent memory across laptops | `/memory` to diagnose loaded files |

## Build checklist

1. Project CLAUDE.md with universal standards; confirm a second user clone sees them.
2. Path rule for API paths and another for `**/*.test.*`.
3. Prove rules **don’t** load when editing unrelated files.
4. Split a monolith into topic rules; optional `@import`.
5. Break user-vs-project on purpose; diagnose with `/memory`.

## Exam traps

- Shared slash command living in `~/` (that’s personal).
- Believing root CLAUDE.md headers auto-apply by “inference.”
- Using skills when you needed **path-automatic** rules.
- Directory CLAUDE.md for files scattered across the tree.

## Exam signals

- Team-wide behavior → project scope.  
- Colocated tests → path globs in `.claude/rules/`.  
- Diagnose weird memory → `/memory`.  
- Always-on vs on-demand → CLAUDE.md/rules vs skills.
