# performance-skills

Agent-loadable skill files distilled from each article on [performance.dev](https://performance.dev).

This repo is a [Claude Code plugin marketplace](https://docs.claude.com/en/docs/claude-code/plugins) — install the `perf` plugin from inside Claude Code to get every published skill at once.

## Install

```bash
# In Claude Code
/plugin marketplace add brotzky/performance-skills
/plugin install perf@skills
```

After install, Claude Code auto-loads each skill in this plugin when the task matches its description.

## Browse

- Catalogue + alternative install instructions (Codex, Cursor, manual curl): [performance.dev/skills](https://performance.dev/skills)
- Raw `.md` for any article: `https://performance.dev/<slug>.md`
- LLM-friendly index: [performance.dev/llms.txt](https://performance.dev/llms.txt)

## Canonical source

This repo is auto-synced from the canonical content store on performance.dev. Don't open PRs against the skill files here — edit the source article in the performance.dev admin and regenerate the skill; the updated `SKILL.md` lands here automatically.
