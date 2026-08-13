# MCP & Built-in Tools

> Domain: **Tool Design & MCP Integration (18%)** · Tasks 2.4–2.5  
> Theme: **right scope for servers; resources vs tools; pick the right built-in.**

## MCP server configuration (Task 2.4)

| Scope | Location | Use |
|---|---|---|
| **Project** | `.mcp.json` in repo | Shared team tooling (version-controlled) |
| **User** | `~/.claude.json` | Personal / experimental servers |

| Practice | Detail |
|---|---|
| Secrets | `${ENV_VAR}` expansion in `.mcp.json` — never commit tokens |
| Discovery | Tools from **all** configured servers available **together** at connect time |
| Prefer community | Standard SaaS (Jira, GitHub, …) → community MCP; custom only for team-specific workflows |
| Adoption | Enrich MCP **descriptions** so agents don’t prefer weaker built-ins (e.g. Grep on stale mirrors) |

### MCP resources vs tools

| | Tools | Resources |
|---|---|---|
| Role | **Actions** (query/mutate) | **Content catalogs** (schemas, issue lists, doc trees, runbooks) |
| Why resources | — | Cut exploratory tool thrash; agent can see what’s available |

## Built-in tools (Task 2.5)

| Tool | Use for |
|---|---|
| **Grep** | Search **file contents** (symbols, errors, imports, callers) |
| **Glob** | Find **paths** by pattern (`**/*.test.tsx`, `*Controller.java`) |
| **Read** | Load full file contents |
| **Write** | Write full file |
| **Edit** | Targeted patch via **unique** `old_string` match |
| **Bash** | Shell commands |

### Edit failure fallback

If Edit fails because the match isn’t unique → **Read + Write** for a reliable full-file rewrite.

### Incremental codebase understanding (exam favorite)

1. **Grep** for entry points / symbols  
2. **Read** to follow imports and trace flows  
3. Avoid reading the entire repo upfront  

Tracing wrappers: list exported names → Grep each name across the codebase.

## Worked bugs

| Stem | Fix |
|---|---|
| Teammates lack shared GitHub MCP | Project `.mcp.json` + `${GITHUB_TOKEN}` |
| Personal Linear experiment leaked to team | Move to `~/.claude.json` |
| Agent ignores internal-docs MCP, Greps outdated copies | Improve MCP tool descriptions |
| Need service runbook index without N probes | Expose as **MCP resource** |
| Edit can’t unique-match duplicate button labels | Read + Write |
| “Find all storybook files” | Glob, not Grep |

## Build checklist

1. Project `.mcp.json` with env expansion; user server in `~/.claude.json`; confirm both visible.
2. Add an MCP **resource** catalog (e.g. schema list).
3. Rewrite one MCP tool description until it wins over Grep on a fair prompt.
4. Trace a function: Grep → Read chain (no full-repo slurp).
5. Force Edit non-uniqueness → fall back to Read + Write.
6. Prefer a community server for a standard integration; note when you’d go custom.

## Exam traps

- Putting team MCP only in `~/` and wondering why CI/new hires miss it.
- Committing secrets in `.mcp.json`.
- Using Grep for filename patterns (that’s Glob).
- Retrying Edit forever on non-unique anchors.
- Building custom MCP for vanilla Jira when a community server exists.

## Exam signals

- Team-shared MCP → `.mcp.json` + env expansion.  
- Personal experiment → `~/.claude.json`.  
- Callers of `foo()` → Grep; `**/*.stories.tsx` → Glob.  
- Agent ignores MCP → description quality.  
- Schema/runbook visibility → resources.
