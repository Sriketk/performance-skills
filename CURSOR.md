# Using performance-skills in Cursor

This repo includes a committed Cursor project rule at `.cursor/rules/perf-guidelines.mdc` — open this folder in Cursor and the rule is active automatically, no setup needed.

## Use in your own project

Copy the rule into any project to make the same skills available there:

```bash
mkdir -p .cursor/rules
curl -fsSL https://raw.githubusercontent.com/brotzky/performance-skills/main/.cursor/rules/perf-guidelines.mdc \
  > .cursor/rules/perf-guidelines.mdc
```

Cursor reads `.cursor/rules/*.mdc` per project — once the file lives in your repo, Cursor's chat picks it up when the description matches the work. Attach it explicitly with `@perf-guidelines` if you want it active for a specific prompt.

## How this relates to Claude Code

Every skill is exposed three ways, all auto-synced from the canonical D1 store on performance.dev:

1. **Claude Code plugin** (recommended for Claude Code users) — installs every skill at once:
   ```bash
   /plugin marketplace add brotzky/performance-skills
   /plugin install perf@skills
   ```

2. **Single skill** — each `perf/skills/<name>/SKILL.md` in this repo, also at `https://performance.dev/<article-slug>.md`. Drop one into `~/.claude/skills/<name>/SKILL.md` to install just that one.

3. **Cursor project rule** — this file (`.cursor/rules/perf-guidelines.mdc`), same content as the SKILL.md files concatenated, formatted as a Cursor rule.

The browsable catalogue with install commands for each surface lives at https://performance.dev/skills.
