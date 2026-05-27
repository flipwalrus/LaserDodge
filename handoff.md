# Handoff notes

## Status

Game is playable. Difficulty starts moderately hard and ramps unbounded. Multiple polish passes completed. No specific pending work — next session is open-ended.

## What's in the current build

- `requestAnimationFrame` game loop with `dt` clamped to 0.05s (handles tab-backgrounding without teleporting lasers).
- Player: 30×30 cyan square, 320 px/s, arrows + WASD, diagonals normalized, clamped to play area.
- Play area: left ~35% of canvas, sits below a 60px HUD strip.
- Lasers: spawn from right edge, travel left, removed on exit. Drawn as dart-shaped polygons (pointed at both ends) via a single `Path2D` and one `fill()` call.
- Difficulty curve: `difficulty(t)` returns `spawnInterval`, `speedMin`/`Max`, `maxLasers`. Asymptotic spawn rate, linear-forever speed and count growth (no plateau).
- Score: `floor(elapsed * 10)`. Session-only high score (no `localStorage`).
- Screen shake on collision (`SHAKE_DURATION` = 0.35s, `SHAKE_MAGNITUDE` = 14 px). Decays linearly, applied via `ctx.translate` inside save/restore.
- Start screen: dim overlay + big purple LASER DODGE + controls + "Press any key to start".
- Game-over screen: dim overlay + 80px red GAME OVER + final score (white) + best (gold) + "Press R to restart".
- HUD strip (top 60px): persistent purple "LASER DODGE" centered, score (white) and best (gold) above the play area.
- Purple half-opacity play area outline + horizontal divider line across the full canvas at the top of the play area.
- Starfield: 130 parallax stars, depth-based size/brightness/speed, drift unconditionally (also during start screen and game-over).

## Tunable constants

| Constant          | Current   | Where                                            |
|-------------------|-----------|--------------------------------------------------|
| Canvas size       | 900×560   | `<canvas>` tag in the HTML                       |
| `HUD_HEIGHT`      | 60        | near top of script                               |
| `player.speed`    | 320       | player object                                    |
| `SHAKE_DURATION`  | 0.35s     | game state section                               |
| `SHAKE_MAGNITUDE` | 14 px     | game state section                               |
| `NUM_STARS`       | 130       | starfield section                                |
| `difficulty(t)`   | —         | function — single tuning point for the curve     |

Difficulty curve (`t` in seconds):

```
spawnInterval = 0.1 + 0.45 / (1 + t * 0.04)   // starts 0.55s, asymptote ~0.1s
speedMin      = 260 + t * 5                   // linear, no cap
speedMax      = 380 + t * 9                   // linear, no cap
maxLasers     = 5 + floor(t / 4)              // linear, no cap
```

User's last tuning feedback was "opening too easy, never gets hard enough." The current curve is the response — dense opening, unbounded ramp. Re-tune `difficulty(t)` if they want a different feel.

## Parked / decided against

- **Laser telegraphing.** Built once: a thin yellow horizontal line at the laser's row, pulsing for 0.5s before the laser fired. User said "park it for later, I don't like how it looks." The schedule/fire pipeline worked fine; only the visual needs a redesign. If revisited, try a different idiom — corner indicator, targeting reticle, edge flash — not a flashing horizontal line through the playfield.

## Likely next steps (any of these are fair game when the user picks back up)

- **Laser trails / streaks.** Cheapest path is an asymmetric back-taper in the dart shape: change `bodyR = x + w - taper` to `bodyR = x + w - taper * 4` (or higher) in the laser draw loop. A comment in `index.html` documents this. Zero perf cost. A neon stacked-alpha trail (4–6 alpha-decaying copies behind each laser) is also cheap. `ctx.filter = 'blur(...)'` is expensive — avoid it.
- **Laser types.** The `type` field on each laser is unused. Could add fast pin-shots, slow charge-up heavies, multi-laser volleys, sine-wave paths, etc. Spawn-time decision in `spawnLaser`, behavior dispatch in the laser update loop.
- **Persistent high score** via `localStorage` (currently session-only — resets on page reload).
- **Redesigned telegraphing** (see Parked).
- **Sound effects** via Web Audio API (no asset files needed for simple bleeps/whooshes/impacts).
- **Particle effects** on collision (small expanding shards on death, integrated with the existing shake).

## Things future-Claude should keep in mind

- One feature at a time. Stop and let the user test the feel.
- `update()` is logic, `draw()` is rendering — don't cross them.
- `update()` checks `if (!started || gameOver) return;` **after** ticking shake and stars, on purpose.
- AABB collision is in `collides(a, b)` — use it for any future hitbox checks.
- The user has previously asked feasibility questions before requesting work (e.g., the trail-performance question). Answer those before jumping into code.
