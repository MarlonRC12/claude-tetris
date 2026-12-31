# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running

Vanilla JS + Canvas Tetris. No dependencies, `package.json`, build, linter or tests; verify changes by playing in a browser.

```bash
open index.html                # or serve statically:
python3 -m http.server 8000
node --check game.js           # syntax check only
```

## Architecture

All logic is in `game.js`, a classic script (no modules) loaded at the end of `index.html`, using global mutable state (`board`, `current`, `next`, `score`, `paused`, `gameOver`, …) that `init()` resets for both first load and restart.

- **Color index is the piece identity.** `PIECES[i]` matrices are filled with the value `i`, which also indexes `COLORS`. `board` cells store that same value (`0` = empty). Adding a piece means updating `PIECES`, `COLORS` and `COLORS_LIGHT`; `randomPiece()` picks normal pieces from indices `1..RAYO-1`. Index 8 is the "Tuerca" (3×3 with an empty center), index 9 the "Más" (3×3 plus sign). Index 10 (`RAYO`) is the 1×1 powerup: drawn via `drawRayo`, picked with `RAYO_CHANCE`, never stored in `board`. Index 11 (`BOMBA`) is queued by `clearLines()` via `bombPending` every `BOMBA_LINES` lines. Indices `>= RAYO` are powerups (area in `powerupArea`); a new normal piece must take an index below `RAYO` (renumber the powerups).
- **All movement is validated through `collide(shape, x, y)`** before mutating `current`: gravity, keyboard moves, wall kicks (`tryRotate`), ghost piece (`ghostY`) and game-over detection (`spawn`).
- **Piece lifecycle:** `lockPiece()` → `merge()` → `clearLines()` (score, level, `dropInterval`), or `firePowerup()` for powerups → `spawn()` → `endGame()` if the new piece already collides.
- **Two paths advance the game:** the `requestAnimationFrame` `loop()` (gravity + `draw()`) and the `keydown` handler. Pause and game over work by cancelling `animId`.
- **HUD is updated manually** via `updateHUD()`; any new score-changing path must end up calling it.

## Coupled values

- `<canvas id="board">` size in `index.html` must equal `COLS × BLOCK` by `ROWS × BLOCK`.
- `drawNext()` assumes a 4×4 grid of 30px cells (`#next-canvas` is 120×120).
- The controls list in `index.html` and the table in `README.md` mirror the `keydown` handler.

## Conventions

User-facing text and `README.md` are in Spanish (HUD labels such as SCORE/NEXT are in English). The README also documents scoring, speed formula and tunable constants; keep it in sync.
