# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the games

No build step. Open any `.html` file directly in a browser:
- `shooter.html` — top-down shooter (the active project)
- `tictactoe.html` — Tic Tac Toe

## Git workflow

**Commit and push after every meaningful unit of work** — a new feature, a bug fix, a tuning pass. Never leave a session without pushing. This keeps GitHub as the source of truth and makes any state restorable.

Commit message prefixes: `feat:`, `fix:`, `refactor:`, `chore:`. Always push in the same step:

```
git add <file>
git commit -m "feat: description"
git push
```

Commit at natural checkpoints, for example:
- After adding a new enemy type or feature
- After fixing a bug
- After any tuning that changes gameplay feel
- Before starting a risky or experimental change
