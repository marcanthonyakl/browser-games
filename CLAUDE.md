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

## shooter.html architecture

Single self-contained file (~570 lines). No dependencies. All game logic runs in one `<script>` block organized by section headers (`// ===== SECTION =====`).

### State machine

```
ST.MENU → ST.PLAY → ST.LEVEL_WIN → ST.PLAY (next level)
                  ↘ ST.GAME_OVER  → ST.MENU
```

Global `gst` holds the current state. `drawMenu`, `drawLevelWin`, `drawGameOver`, and the play branch in `loop()` each handle their own rendering.

### Game loop

`requestAnimationFrame` loop with capped delta-time (`dt = min(elapsed, 0.05)`). Each frame the loop calls update functions then draw functions in this order:

```
processSpawnQ → updatePlayer → updateBullets → updateEnemies → runCollision → updateParts
drawBg → drawEnemies → drawParts → drawPlayer → drawBullets → drawHurtOverlay → drawHUD
```

Screen shake is applied by wrapping the world draw calls in `ctx.save(); ctx.translate(shakeX, shakeY); ... ctx.restore()`. HUD and overlays are drawn outside that transform so they don't shake.

### Key data structures

| Variable | What it holds |
|---|---|
| `P` | Player singleton — position, velocity, angle, hp, timers |
| `bullets[]` | Active bullets `{x,y,vx,vy,life,angle}` |
| `enemies[]` | Active enemies, each spread from `ET[typeName]` + runtime fields |
| `parts[]` | Particles with type `'spark'`, `'muzzle'`, or `'ring'` |
| `spawnQ[]` | Pending enemy spawns `{delay, k}` — processed by `processSpawnQ` |

### Enemy lifecycle

`spawnWave(cfg)` shuffles the requested enemy mix into `spawnQ` with 100ms staggered delays. `processSpawnQ(dt)` drains the queue by advancing `spawnT2` and pushing to `enemies[]`. Enemies are marked `e.dead = true` by `runCollision`; `updateEnemies` splices them out at the top of the next frame. Wave-complete fires when `spawnQ.length === 0 && enemies.length === 0`.

### Adding a new enemy type

1. Add an entry to `ET` (name, col, r, spd, hp, score, dmg).
2. Add a draw branch in `drawEnemy` using `ctx.save/restore` and shape primitives.
3. Reference the key in a wave config inside `LEVELS` or `getLevelDef`.

### Tuning difficulty

- Enemy stats: `ET` object at the top of the script.
- Hand-crafted levels 1–4: `LEVELS` array.
- Procedural levels 5+: `getLevelDef` scale formula.
- Player stats: `PLAYER_SPD`, `PLAYER_HP`, `SHOOT_CD`, `HURT_I` constants.

### Colors

All colors are centralized in `PAL`. Use existing entries before adding new ones.
