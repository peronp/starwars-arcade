# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Single-file browser game (`starwars.html`) — a clone of the 1983 Atari Star Wars arcade game. No build step, no dependencies, no package.json.

## Running the game

Start a local HTTP server (required — `file://` won't work due to browser security):

```powershell
# Using Node.js (once it's on PATH)
npx serve -p 3000 .

# Or via the launch config (Claude Code preview panel)
# .claude/launch.json is configured for the preview server
```

Then open `http://localhost:3000/starwars.html`.

The `.claude/launch.json` currently points to `C:\Program Files\nodejs\npx.cmd` with `serve`. Once Node.js is on PATH after a Claude Code restart, update `runtimeExecutable` to just `"npx"`.

## Architecture

Everything lives in `starwars.html` — one `<canvas>` element and one `<script>` block (~600 lines). Sections in order:

- **Constants / colors** — `W`, `H`, `FOV`, `COL_*`, trench dimensions
- **`project(x, y, z, camX, camY)`** — core perspective divide; every 3D-to-screen conversion goes through this
- **`Audio`** — procedural Web Audio API beeps; no audio files
- **`Input`** — mouse position + edge-triggered `fire` flag (reset to `false` at end of each loop tick)
- **`Starfield`** — static array of 220 stars drawn each frame
- **Entity classes** — `Torpedo`, `EnemyLaser`, `Explosion`, `drawTIE()` helper
- **`Phase1`** (IIFE) — TIE fighter dogfight; 15 kills → complete
- **`Phase2`** (IIFE) — Death Star surface scroll; survive `PHASE2_LEN` units → complete
- **`Phase3`** (IIFE) — Trench run; hit exhaust port with torpedo → win
- **Screen drawing functions** — `drawTitle`, `drawTransition`, `drawWin`, `drawGameOver`
- **Main loop** — `requestAnimationFrame` loop switching on `GS.phase` (0=title, 1–3=phases, 4=win, 5=gameover)

## Key patterns

**Phase transitions:** A phase sets `GS.startTransition(msg, nextPhase)` when its completion condition is met. The main loop enters a `GS.transitioning` sub-state, shows a message for ~160 frames, then calls the next phase's `init()`.

**3D rendering:** No canvas transforms — all 3D is pure math via `project()`. Pass `camX`/`camY` to shift the perspective center (used in Phase 3 for lateral player movement).

**Collision detection:** All collisions are screen-space 2D — project both objects, then `dist2D()`. Hit radius scales with `project().scale` so near objects have larger hitboxes.

**Entity pooling:** Arrays hold active entities. `clearActive(arr)` splices out dead ones. Entities set `this.active = false` rather than removing themselves.

**`Input.fire`** is consumed once per frame at the bottom of the main loop. Each phase checks it during `update()`.
