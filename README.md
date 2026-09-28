# skills

Personal agent skills by [Don Ayers](https://github.com/DonAyers). Installable with the
[`skills` CLI](https://github.com/vercel-labs/skills) (skills.sh).

## Install

```bash
# Install everything to your current agent setup
npx skills add DonAyers/skills

# Or pick specific skills
npx skills add DonAyers/skills --skill project-continuity

# List what's available first
npx skills add DonAyers/skills --list
```

Works with Claude Code, OpenCode, Codex, Cursor, Copilot, and [many more](https://github.com/vercel-labs/skills#supported-agents).

## Skills

| Skill | What it does |
|-------|--------------|
| [`project-continuity`](skills/project-continuity/SKILL.md) | Keeps durable ROADMAP / CURRENT / NEXT / GOTCHAS / NICE docs so a project can be resumed with a single "continue" after a lost session or exhausted tokens. |

## Layout

Skills live under `skills/<name>/`, each with a `SKILL.md` carrying `name` and
`description` frontmatter, plus optional `references/`, `scripts/`, and `assets/`.

```
skills/
└── project-continuity/
    ├── SKILL.md
    └── references/
        └── file-templates.md
```

## License

MIT — see [LICENSE](LICENSE).
