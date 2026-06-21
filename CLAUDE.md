# CLAUDE.md

This repository contains the `app-theme-switching` coding skill.

## What This Is

A universal coding-agent skill that implements four-theme app appearance switching for an existing app:

- Light
- Dark
- Solar
- Mono

The skill is intended to work from a user's app project directory and can be used by Claude Code, Codex, Kiro, Cursor, or any coding agent that reads `SKILL.md`.

## Skill Structure

- `SKILL.md` — Main skill prompt and implementation workflow.
- `CLAUDE.md` — Development guidance for maintaining this skill.
- `README.md` — Public usage and installation notes.
- `LICENSE` — MIT license.

## Design Goals

- Universal across React Native, React, Next.js, SwiftUI, Flutter, Jetpack Compose, and similar app frameworks.
- Implementation-focused: not just palette advice, but actual provider/state/persistence/UI/theme-token conversion.
- Safe: preserve existing architecture and avoid heavy dependencies.
- Complete: all four themes must include tokens for real layout elements.

## Key Requirements

When maintaining this skill, keep these constraints intact:

1. The skill must not be limited to Light/Dark. Solar and Mono are first-class themes.
2. Mono must be grayscale-only for base UI tokens.
3. Solar must be warm and light, using cream/yellow/amber/brown tones.
4. The skill must require persistence of selected theme.
5. The skill must require conversion of existing hardcoded layout colors to semantic tokens.
6. The skill must remain usable by non-Claude agents; Claude memory usage must be optional.

## Invocation

Expected command name:

```txt
/app-theme-switching
```

Example user request:

```txt
Implement theme switching with styles for Light, Dark, Solar, and Mono themes.
```
