# LaserDodge

A 2D laser-dodging arcade game. The player on the left side of the screen dodges lasers coming from the right, with full 2D movement (arrows + WASD).

## Tech stack

- Single `index.html` file. No build tools, no dependencies, no frameworks.
- Vanilla JavaScript. Canvas API for all rendering.
- Open `index.html` directly in any modern browser to play.

## File layout

- `index.html` — the entire game (HTML + CSS + JS in one file)
- `handoff.md` — snapshot of current state, parked features, and likely next steps
- `assets/` — pre-existing folder, currently unused by the game

## Code structure

The game lives inside a single IIFE in `<script>`. Organized into clearly labeled sections, top to bottom:

1. Setup (canvas, ctx)
2. `HUD_HEIGHT` + `playArea`
3. Player object
4. Lasers array + `spawnLaser`
5. Starfield (stars array + `updateStars` / `drawStars`)
6. `difficulty(t)` function — single source of truth for the difficulty curve
7. Input (keys map + keydown/keyup listeners)
8. Game state (`started`, `gameOver`, `elapsed`, `spawnTimer`, `score`, `highScore`, `shakeTime`)
9. `resetGame`
10. `collides` (AABB)
11. `update(dt)` — logic only
12. `draw()` — rendering only
13. Game loop (`requestAnimationFrame` + `dt` clamp)

## Architecture invariants

- **Movement is framerate-independent.** All motion uses `dt` (delta seconds since last frame). Never use frame-based math.
- **`update()` mutates state. `draw()` renders state.** Don't blur these.
- **Game state machine:** `!started` (start screen) → playing → `gameOver` (overlay) → playing (via R to restart).
- **Each laser carries a `type: 'standard'` field.** Future variants slot in without changing loops.
- **Tuning lives in named constants** near the top of their section, or inside `difficulty(t)`.
- **Stars and shake update unconditionally** (outside the `!started || gameOver` gate). This is intentional — keeps the start screen and game-over screen feeling alive, and lets the impact shake play out under the GAME OVER text.

## Working style

The project owner is fairly new to game dev. Defaults that have worked well:

- **Build incrementally — one feature at a time.** Stop after each meaningful change so they can test the feel before moving on.
- Don't pile multiple unrelated features into one round. If they ask for several, do them sequentially.
- Explain code structure briefly in chat as you build. Keep code comments minimal — explanation goes in chat, not in the file.
- Prefer single-place tuning constants over scattered magic numbers.
- When asked "is X feasible / will it hurt performance," answer the question first, then act.

## Naming

- Browser tab `<title>`: `LaserDodge`.
- On-screen game title: `LASER DODGE` (with space, all caps — looks better as a title).
- Folder name is whatever the user picks on this machine.
