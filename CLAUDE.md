# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Asteroids-style arcade game on a pure HTML5 canvas. No dependencies, no bundler, no build step, no tests, no linter. The README and code comments are in Spanish; keep that convention.

## Running

Open `index.html` directly in a browser, or serve locally:

```bash
npx serve .   # then visit http://localhost:3000
```

## Architecture

All game logic lives in `game.js` (loaded by `index.html`, which only provides the `<canvas id="canvas">` element and styling).

- **Fixed logical canvas** of `W=800` × `H=600`; the world is toroidal — positions wrap using the `wrap()` helper.
- **Input**: `keys` holds held-key state by `e.code`; `justPressed` + `pressed(code)` give edge-triggered presses (consumed once).
- **Entities** are classes (`Bullet`, `Asteroid`, `Ship`, `Particle`), each with its own `update(dt)` / `draw()`. Asteroid size (1=small, 2=medium, 3=large) indexes the parallel arrays `RADII`, `SPEEDS`, `POINTS`; destroyed asteroids split into pieces one size smaller.
- **Global state**: module-level `ship`, `bullets`, `asteroids`, `particles`, `score`, `lives`, `level`, and `state` (`'playing' | 'dead' | 'gameover'`, with `deadTimer` driving respawn).
- **Flow**: `initGame()` → `spawnAsteroids()`; clearing all asteroids calls `nextLevel()` (more asteroids each level); `killShip()` handles life loss and respawn invincibility.
- **Main loop**: `loop(ts)` via `requestAnimationFrame` computes `dt` in seconds and calls `update(dt)` (movement, collisions, state transitions) then `draw()` (entities, `drawHUD()`, `drawOverlay()` for game-over/messages). All motion should be scaled by `dt`.
