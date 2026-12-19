# Agent playbook

Engineering skills and global instructions for AI coding agents (Claude Code, Codex, Cursor and
others that read `SKILL.md` files). They set house rules for backends, frontends, databases,
security, privacy-law compliance, tests, code comments, project records and the steps from a
finished change to a merged one. For developers who want their agents to follow one consistent set of conventions across
projects.

## Quick start

Install skills with the [`skills`](https://github.com/vercel-labs/skills) CLI. Pass `-g` (`--global`) to install user-wide for every project; omit `-g` to install only into the current project.

```bash
# Preview available skills without installing
bunx skills add BonfireTrunk/agent-playbook --list

# Interactive global install (choose which skills and agents)
bunx skills add BonfireTrunk/agent-playbook -g

# Install all skills globally for specific agents without prompts
bunx skills add BonfireTrunk/agent-playbook -g -s '*' -a claude-code -a codex -a antigravity -y

# Install all skills globally for all supported agents without prompts
bunx skills add BonfireTrunk/agent-playbook -g --all

# Install one skill for one agent without prompts
bunx skills add BonfireTrunk/agent-playbook -g -s writing-tests -a claude-code -y
```

### Managing installed skills

```bash
# List globally installed skills and check for upstream updates
bunx skills list -g
bunx skills check

# Update only skills from this repo (leaves third-party skills alone)
bunx skills update -g --source BonfireTrunk/agent-playbook

# Update and also install any new skills added to this repo
bunx skills update -g --source BonfireTrunk/agent-playbook --discover

# Update specific skills by name
bunx skills update -g writing-tests building-backends

# Remove all skills installed from this repo
bunx skills remove -g BonfireTrunk/agent-playbook
```

### How agents discover installed skills

`bunx skills add ... -g` writes canonical copies to `~/.agents/skills/<name>/` and links them into agents that use their own global directory (for example `~/.claude/skills/` for Claude Code and `~/.gemini/config/skills/` for the Antigravity App). Codex, Antigravity CLI, Cursor, Gemini CLI and OpenCode read `~/.agents/skills/` directly.

At session start, agents read only each skill's `name` and `description` from `SKILL.md` frontmatter. The full `SKILL.md` and its `references/` files load on demand when a task matches.

## Skills

| Skill | What it covers |
|---|---|
| `auditing-privacy-compliance` | What a product must let its customers do under the GDPR, UK GDPR, US state laws, CCPA, HIPAA, GLBA, COPPA, India's DPDP Act and the EU AI Act: capability checklist, law comparison, research method, gap-analysis report |
| `building-backends` | Backend rules in any language: layers, one owner per rule, validation, typed errors and error codes, auth, bitmask permissions, response shapes, public API versioning, package layout, jobs, dead code |
| `building-elysia-servers` | JavaScript backends on Bun with Elysia: routes, services, TypeBox, auth guards, logging, config, Redis or Valkey, BullMQ, payments |
| `building-frontends` | Vue, Nuxt, React and Next.js on Bun with Vite and Tailwind CSS v4: components, state, API client, auth, forms, accessibility, naming |
| `delegating-to-codex` | Handing implementation or review work to the OpenAI Codex CLI, only when the user asks for it |
| `maintaining-project-records` | Project memory in the repo: handoff, todo, questions, requirements documents with a feature index, README, parallel agent sessions |
| `preparing-changes-for-merge` | From finished change to merge: checking the branch against the skills, fresh-context review, answering findings, commit and PR text |
| `securing-applications` | Password hashing, injection, authorization, CSRF, CORS, XSS, secrets, security logging, rate limits, uploads, error responses |
| `writing-code-comments` | Whether a comment is needed, where it goes and how to word it |
| `writing-database-code` | PostgreSQL and Drizzle: schema, status columns, unique indexes, idempotent writes, transactions, migrations, mappers |
| `writing-go-code` | Go: errors, context, concurrency, slog, testing, layout, cobra, net/http, pgx and sqlc, GoReleaser |
| `writing-java-code` | Java backends: JDK features, Gradle with Kotlin DSL, multi-module layout, jOOQ, Jackson, logging, JUnit and Testcontainers |
| `writing-tests` | Test scope and levels, fixtures, fakes, injected clocks, timeouts, concurrency tests, guard scripts, reading results |

Each skill is a folder under `.agents/skills/` with a `SKILL.md` that the agent loads first and a
`references/` folder it opens only for the step at hand.

## Global instructions

`bunx skills` installs skills only, not `AGENTS.md` or `instructions/`.

`.agents/AGENTS.md` holds the defaults that apply to every project: working style, how to ask
and report, safety, git, dependencies and helper agents. `.agents/instructions/` holds the parts
read on demand (environment, git, product). Skills link to them by their installed path under
`~/.agents/`, so link (or copy) them there from a clone:

```bash
git clone https://github.com/BonfireTrunk/agent-playbook.git
mkdir -p ~/.agents

# Option A: symlink (stays current when you `git pull` the clone)
ln -s "$PWD/agent-playbook/.agents/AGENTS.md" ~/.agents/AGENTS.md
ln -s "$PWD/agent-playbook/.agents/instructions" ~/.agents/instructions

# Option B: copy (independent snapshot; re-copy after pulling updates)
cp "$PWD/agent-playbook/.agents/AGENTS.md" ~/.agents/AGENTS.md
cp -r "$PWD/agent-playbook/.agents/instructions" ~/.agents/
```

Most agents do not read `~/.agents/AGENTS.md` automatically, so point each agent you use at it:

| Agent | Global instructions file | How to wire it |
|---|---|---|
| Claude Code | `~/.claude/CLAUDE.md` | Add a line containing `@~/.agents/AGENTS.md` |
| Codex | `~/.codex/AGENTS.md` | `ln -s ~/.agents/AGENTS.md ~/.codex/AGENTS.md` |
| Antigravity (App and CLI) | `~/.gemini/AGENTS.md` | `ln -s ~/.agents/AGENTS.md ~/.gemini/AGENTS.md` (put Antigravity-only notes in `~/.gemini/config/GEMINI.md`) |
| Gemini CLI | `~/.gemini/GEMINI.md` | `ln -s ~/.agents/AGENTS.md ~/.gemini/GEMINI.md` (or add `@~/.agents/AGENTS.md`) |
| OpenCode | `~/.config/opencode/AGENTS.md` | `ln -s ~/.agents/AGENTS.md ~/.config/opencode/AGENTS.md` |

## Project `AGENTS.md`

Every project keeps its own rules in the repo; they override global defaults where they conflict.

```text
<repo-root>/
  AGENTS.md              thin entry point (read order and import only; no rules here)
  .agents/
    AGENTS.md            project conventions, hard rules, commands and review checklist
```

Create a thin root `AGENTS.md` that points any agent at `.agents/AGENTS.md`:

```markdown
Open `.agents/AGENTS.md` first.

@.agents/AGENTS.md
```

- The plain sentence works across all agents; `@.agents/AGENTS.md` is Claude Code's import syntax (keep it when Claude Code is used).
- Do not place a `CLAUDE.md` beside the root `AGENTS.md`. Claude Code reads a root `AGENTS.md` only when no `CLAUDE.md` exists in the working directory or above.
- Put project-specific rules, build/test commands, host ports and review checklists in `.agents/AGENTS.md`, and keep global rules in `~/.agents/AGENTS.md` instead of repeating them.
- For the full project-memory layout (`handoff.md`, `todo.md`, `questions.md`, requirements documents), see the `maintaining-project-records` skill.

## Layout

```text
.agents/
  AGENTS.md          global defaults for every project
  instructions/      environment, git and product rules, read on demand
  skills/<name>/     SKILL.md plus references/
  todo.md            open work on this repo
```

## Contributing

### Adding a skill

1. Create `.agents/skills/<skill-name>/SKILL.md` with YAML frontmatter naming the skill and when to activate it:

   ```yaml
   ---
   name: my-skill
   description: "What this skill sets rules for. Use when <triggers>."
   ---
   ```

2. Keep `SKILL.md` concise so it loads cleanly; put deeper topic guides in `.agents/skills/<skill-name>/references/<topic>.md` and point to each from `SKILL.md` so agents open them only when needed.
3. Add a row for the new skill in the `Skills` table in this README.

### Adding or changing rules

- Always-on global defaults go in `.agents/AGENTS.md`; on-demand global guides go in `.agents/instructions/`.
- Each rule has one owner: a rule that two skills need lives in one of them, and the other links to it.

### Branch workflow and publishing

Work on a branch off `main` and squash-merge it. Before opening a PR, check that every skill still loads and the diff is clean:

```bash
bunx skills add . --list
git diff --check main...HEAD
```

The `preparing-changes-for-merge` skill describes the review and the commit and PR text. Once merged to `main` on GitHub, anyone can install new or updated skills directly with `bunx skills add BonfireTrunk/agent-playbook -g` or `bunx skills update -g --source BonfireTrunk/agent-playbook --discover`.

## Licence

[Mozilla Public License 2.0](LICENSE).
