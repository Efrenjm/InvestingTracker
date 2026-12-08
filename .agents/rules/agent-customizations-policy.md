---
trigger: model_decision
description: Policy for creating, organizing, or updating agent rules, skills, AGENTS.md files, or other customizations in this monorepo without duplicating content across sub-repositories.
---

# Rule: Agent Customizations Policy (Rules, Skills, and `AGENTS.md`)

Follow these conventions whenever creating, moving, or updating any agent customization (`AGENTS.md`, `.agents/rules/`, `.agents/skills/`, or JSON configs) in this monorepo.

## 1. Language

- Write all agent customizations, file names, frontmatter descriptions, and supporting documentation in **English**.

## 2. Single Source of Truth (No Duplication Across Sub-Repos)

`backend/` and `frontend/` are independent Git repositories nested inside the `InvestingTracker/` monorepo. Antigravity walks upward from the current working directory to the nearest `.git` directory, so each sub-repo must own its own customizations while the monorepo root exposes them conditionally.

### Rules (`.agents/rules/`)
- **Sub-repo-specific rules** (only apply to `backend/` or `frontend/`):
  1. Place the **source of truth** inside the sub-repo: `<subrepo>/.agents/rules/<rule-name>.md`.
     - Use `trigger: always_on` (or `trigger: model_decision` for situational rules).
     - Do **not** prefix globs with `backend/` or `frontend/` inside the sub-repo, because standalone sessions have `<subrepo>/` as their root.
  2. Expose it at the monorepo root via a **thin wrapper** in `.agents/rules/<subrepo>-<rule-name>.md`:
     ```markdown
     ---
     trigger: glob
     glob: "<subrepo>/**"
     description: Short English description of the rule
     ---

     @[<subrepo>-<rule-name>](../../<subrepo>/.agents/rules/<rule-name>.md)
     ```
  3. **Never** duplicate rule content between the root and sub-repos.
- **Monorepo-wide rules** (apply across both `backend/` and `frontend/`):
  - Place directly in `.agents/rules/<rule-name>.md` at the monorepo root.
  - Prefer `trigger: model_decision` or `trigger: glob` over `always_on` to keep initial session context lean.

### Skills (`.agents/skills/`)
- **Sub-repo-specific skills**:
  1. Place the skill inside `<subrepo>/.agents/skills/<skill-name>/SKILL.md`.
  2. Register `<subrepo>/.agents/skills` in the monorepo root [skills.json](../skills.json) under `"entries"` (if not already registered) so it is discovered both standalone and from the monorepo root.
- **Monorepo-wide skills**:
  - Place directly in `.agents/skills/<skill-name>/SKILL.md`.
- **When to choose a Skill over a Rule**:
  - Prefer a **Skill** (progressive disclosure: only `name` + `description` load initially) for multi-step workflows, runbooks, checklists, or bulky reference guides (`references/`).

### `AGENTS.md` Files
- Keep the root [AGENTS.md](../../AGENTS.md) minimal: only monorepo overview, folder map, and truly cross-cutting conventions.
- Detailed stack instructions, commands, and architecture rules belong in scoped rules or sub-repo `AGENTS.md` files, not in the root `AGENTS.md`.
