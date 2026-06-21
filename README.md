# App Theme Switching Skill

A universal coding-agent skill for implementing app-wide theme switching with four complete themes:

- **Light** — clean default light UI.
- **Dark** — low-glare dark UI.
- **Solar** — warm light yellow/cream/amber UI.
- **Mono** — grayscale-only UI.

The skill is designed to be usable with Claude Code, Codex, Kiro, Cursor, and other coding agents that can read a skill-style instruction file.

## What It Does

When invoked from an app project, the skill instructs the agent to:

1. Analyze the existing framework and styling architecture.
2. Create complete theme tokens for Light, Dark, Solar, and Mono.
3. Add a global theme provider or equivalent app-wide mechanism.
4. Add a user-facing theme selector.
5. Persist the selected theme between launches/reloads.
6. Convert main layout elements and common components to semantic theme styles.
7. Validate contrast, readability, and build/type/lint checks where available.

## Recommended Installation

### Claude Code

Clone this folder into Claude skills:

```bash
mkdir -p ~/.claude/skills && git clone <YOUR_REPO_URL> ~/.claude/skills/app-theme-switching
```

Then invoke from an app project:

```txt
/app-theme-switching
```

### Codex / Kiro / Other Agents

Copy or symlink this folder into the agent's reusable prompts/skills/instructions directory, or paste `SKILL.md` into the agent as a reusable project instruction.

The skill is intentionally framework-neutral and does not depend on Claude-only APIs.

## Skill Files

- `SKILL.md` — main implementation workflow.
- `CLAUDE.md` — notes for maintaining the skill itself.
- `README.md` — this file.
- `LICENSE` — MIT license.

## Notes

The skill does not merely suggest palettes. It requires actual implementation: tokens, provider/state, persistence, selector UI, and conversion of app layout styles.
