# CLAUDE.md — disaster-survival

## Repository Overview

This is a collection of self-contained, browser-based HTML games and a sports reference website. There are **no build tools, no package managers, no dependencies, and no server required** — every file runs directly in a browser.

## File Map

| File | Title | Type |
|------|-------|------|
| `index.html` | Top 25 NFL Quarterbacks of All Time | Static data website |
| `disaster-survival.html` | Island Disaster Survival | 2D platformer/survival game |
| `fighter.html` | Street Brawl | 2D fighting game |
| `basketball.html` | Hoops 2K | Basketball shot-timing game |
| `hockey.html` | Ice Hockey | Top-down 2-player hockey game |
| `sideswipe.html` | Rocket Sideswipe | Rocket League-inspired 2D car soccer |

## Architecture & Tech Stack

- **Pure vanilla HTML/CSS/JavaScript** — no frameworks, no transpilation
- **Canvas API** — all games render to `<canvas>` elements using `ctx.getContext('2d')`
- **Single-file architecture** — every page embeds its styles in `<style>` and logic in `<script>` tags
- **No external JS dependencies** — Google Fonts is the only external resource (used only in `index.html`)
- **No build step** — open any `.html` file directly in a browser to run it

## Game Architecture Patterns

Each game follows a consistent internal structure:

### State Machine
Games use an integer-based state constant pattern:
```js
const S_MENU = 0, S_PLAYING = 1, S_PAUSED = 2, S_GAME_OVER = 3;
let gs = S_MENU; // global game state
```

### Game Loop
All games use `requestAnimationFrame` with delta-time (`dt`) calculations:
```js
function gameLoop(ts) {
    const dt = Math.min((ts - lastTime) / 1000, 0.05); // cap at 50ms
    lastTime = ts;
    update(dt);
    render();
    requestAnimationFrame(gameLoop);
}
requestAnimationFrame(gameLoop);
```

### Input Handling
Keyboard state is tracked with a simple object map:
```js
const keys = {};
window.addEventListener('keydown', e => { keys[e.code] = true; });
window.addEventListener('keyup',   e => { keys[e.code] = false; });
```
Edge-detection (single-press actions) uses a `wasPressed` boolean pattern:
```js
let keyEWas = false;
// in update:
const ke = keys['KeyE'];
if (ke && !keyEWas) { /* triggered once */ }
keyEWas = ke;
```

### Particle System (`disaster-survival.html`)
A lightweight pooled particle system capped at 600 particles:
```js
function sp(x, y, vx, vy, color, life, size) {
    if (particles.length < 600)
        particles.push({ x, y, vx, vy, color, life, ml: life, size });
}
```

### Physics
- Gravity is applied as a constant additive per-frame: `vy += GRAVITY`
- Terminal velocity is enforced: `if (vy > TERMINAL_VEL) vy = TERMINAL_VEL`
- AABB collision detection via an `ov(a, b)` overlap helper

## Key Constants & Magic Numbers

### `disaster-survival.html`
| Constant | Value | Purpose |
|----------|-------|---------|
| `GRAVITY` | `0.45` | Per-frame vertical acceleration |
| `TERMINAL_VEL` | `11` | Max fall speed (px/frame) |
| `BLOCK_SIZE` | `28` | Grid unit for buildings |
| `PREP_TIME` | `15` | Seconds before disaster starts |
| `DISASTER_TIME` | `50` | Seconds disaster lasts |
| `ISLAND` | `{x:100,y:520,w:1000,h:45}` | Platform rect |

### `fighter.html`
| Constant | Value | Purpose |
|----------|-------|---------|
| `GRAVITY` | `0.7` | |
| `WALK_SPEED` | `4` | |
| `JUMP_FORCE` | `-14` | |
| `MAX_HP` | `100` | Per fighter |
| `ROUNDS_TO_WIN` | `2` | Best-of-3 |

### `basketball.html`
Canvas: `960×640`. Shot spots defined as data objects with `x`, `y`, `pts`, `diff` (difficulty = green-window size).

### `hockey.html`
Canvas: `900×560`. Win condition: first to 7 goals. Physics uses friction coefficients (`FRICTION=0.985`, `PUCK_FRICTION=0.993`).

### `sideswipe.html`
Canvas: `1000×560`. Timer-based match (5 minutes).

## Disaster System (`disaster-survival.html`)

10 disasters indexed 0–9, selected randomly (never repeating back-to-back):

| Index | Name | Key mechanic |
|-------|------|-------------|
| 0 | Sandstorm | Lateral wind force; blocks turn sandy and detach |
| 1 | Fire | Spreads block-to-block; chip damage on contact; shelter irrelevant |
| 2 | Flash Flood | Rising water level; drowning chip damage; climb to survive |
| 3 | Acid Rain | Chip damage unless sheltered under a block; melts top-layer blocks |
| 4 | Tornado | Moving vortex; pulls player and blocks; flung blocks deal head damage |
| 5 | Thunderstorm | Warning zones then instant-kill lightning strikes |
| 6 | Volcanic Eruption | Lava projectiles from off-screen volcano; ignites blocks |
| 7 | Avalanche | Rolling snowballs from one side of island |
| 8 | Meteor Shower | Warning circles then impact explosions; near-instant kill radius |
| 9 | Tsunami | Up to 5 waves of varying height; instant kill on contact |

## Building Generation (`disaster-survival.html`)

Buildings are defined as grid strings (`'#'` = block, `'.'` = empty) with the `mkB()` helper. The grid rows are ordered top-to-bottom in the string but rendered bottom-to-top. 6 templates (`BTMPL`) exist; 2–4 are placed per round (scaling with `round`). Buildings are detected to have a side door if `ry=0` (ground row) has no block at `rx=0`.

## Controls Reference

### Island Disaster Survival
`Arrow Keys / WASD` — Move | `Space / Up / W` — Jump | `E / Shift` — Grab block | `1` — Toggle balloon | `2` — Apple heal (15% HP, 7s cooldown) | `P / Esc` — Pause

### Street Brawl
`A/D` — Move | `W` — Jump | `J` — Punch | `K` — Kick | `L` — Block | `S+J` — Uppercut | `S+K` — Sweep | `Space` — Super move

### Hoops 2K
`A/D / Arrow Keys` — Change shot spot | `Space` (hold/release) — Shot timing

### Ice Hockey
`WASD` — Move | `Space` — Speed boost

### Rocket Sideswipe
`A/D` — Drive | `W` — Jump (double-tap for double jump) | `Shift` — Boost | `S` — Air roll | `R` — Restart

## Development Conventions

### Code Style
- **Minified/terse JS is intentional** — game logic uses short variable names and dense expressions for compactness; do not expand or refactor for readability unless the user asks
- **No semicolons omitted** — all statements are terminated
- **CSS is embedded** in `<style>` blocks; no external stylesheets
- **No modules** — everything is global; avoid introducing `import`/`export`

### Adding a New Game
1. Create a new self-contained `.html` file at the repo root
2. Follow the state-machine + `requestAnimationFrame` loop pattern
3. Embed all CSS in `<style>` and all JS in `<script>`
4. Use `canvas.getContext('2d')` for rendering
5. Link to it from `index.html` if appropriate

### Modifying Existing Games
- Read the full file before making changes — logic is heavily interdependent
- Constants are defined at the top of each `<script>` block; tune values there
- The `update(dt)` / `render()` split is the canonical separation of concerns
- Do not introduce external libraries — keep files zero-dependency

### Testing
- Open the file in a browser — no build step needed
- Use browser DevTools console for debugging
- There are no automated tests

## Git History Summary

| Commit | Description |
|--------|-------------|
| `736017d` | Add pause, remove blizzard, fix block physics |
| `e14ed79` | Add Island Disaster Survival game |
| `cf02666` | Add 2D fighting game (Street Brawl) |
| `1bd0882` | Add basketball shooting game (Hoops 2K) |
| `faf62ca` | Add ice hockey browser game |
| `fe9aa50` | Add Rocket League Sideswipe game |
| `5628b3b` | Add NFL Top 25 QBs website |
