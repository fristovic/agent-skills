# Agent Skills

A collection of agent skills for onboarding, codebase comprehension, and engineering workflows. Skills are plain markdown that any AI agent (Claude, Cursor, Codex, Hermes, or any agent that loads skills) can use.

## Skills

### [Sift](skills/sift/SKILL.md)

Progressive codebase comprehension: understand an unfamiliar project the way you sift gravel. Extract the biggest chunks first, present them, then break open only what the human wants, level by level, until the picture bottoms out at functions and objects. Every level is verified by the human before descending. Produces a living, click-to-expand HTML map of the project.

- **Trigger:** "Walk me through this codebase", "explain this project", onboarding a new engineer
- **Use case:** Onboarding, codebase orientation, building a visual project map
- **Includes:** SKILL.md + an interactive HTML template (`skills/sift/templates/sift-template.html`)

## Usage

Point your agent at the skill folder, or install it as a skill source:

```bash
# Hermes
hermes skills tap add fristovic/agent-skills
hermes skills install sift
```

Or copy the skill folder into your agent's skills directory. Each skill is self-contained (SKILL.md plus any supporting templates/scripts it references).

## Layout

```
skills/
└── <skill-name>/
    ├── SKILL.md
    └── templates|scripts|references/   (supporting files)
```

## Contributing

Open a PR with a new skill folder following the layout above. Skills must be self-contained, trigger-first in their description, and carry no environment-specific commands.

## License

MIT
