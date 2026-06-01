# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Skeletal, "teaching" implementations of four classic arcade games — **Asteroids**, **Lunar Lander**, **Space Invaders**, and **Snake** — in plain client-side JavaScript. Originally written by Mary Rose Cook as practice material for a Strange Loop 2014 workshop. The code values clarity over completeness: each game is intentionally minimal so it can be read top-to-bottom.

## Running

There is no build step, package manager, test suite, or linter. Each game is a static page. Open the relevant `index.html` directly in a browser, e.g. `asteroids/index.html`. Audio (`shoot.wav`, `shoot.mp3`) and other assets load via relative paths, so if a browser blocks `file://` access, serve the directory over HTTP instead — `python3 -m http.server` from the repo root, then visit `/asteroids/` etc.

## Architecture

Each game lives in its own directory (`asteroids/`, `lunar-lander/`, `snake/`, `space-invaders/`) and is fully self-contained: one `index.html`, one same-named `.js` file, a `screenshot.png`, and any audio. The games share **no code** — patterns are duplicated across files by design. When changing a shared convention, apply it consistently across all four games (recent commits do exactly this: renaming `colliding()` → `isColliding()` everywhere, standardizing the canvas id to `"screen"`, etc.).

Every game file follows the same skeleton:

- The whole game is wrapped in an IIFE (`;(function() { ... })()`) so nothing leaks to the global scope.
- A `Game` constructor grabs the canvas via `document.getElementById("screen").getContext('2d')`, computes `this.size` (and usually `this.center`) from the canvas dimensions, builds `this.bodies`, and starts a `requestAnimationFrame` loop. The loop's `tick` calls `self.update()` then `self.draw(screen)` every frame.
- **Bodies array model.** `this.bodies` holds every game entity. Each frame, `Game.update()` iterates the array calling `update()` on each body, and `Game.draw()` calls `draw(screen)` on each. `Game.update` also runs `reportCollisions(this.bodies)`. Bodies are added/removed dynamically with `addBody`/`removeBody` (the latter splices by `indexOf`).
- **Body objects** are constructor + prototype pairs (`Asteroid`, `Player`, `Bullet`, `Invader`, `HeadBlock`, etc.). A body typically owns `game`, `center`, `size` or geometry (`points`/`lines`), `velocity`, and implements some of `update()`, `draw(screen)`, and `collision(otherBody)`.
- **Collision system.** `reportCollisions(bodies)` checks every unordered pair with `isColliding`, collects the colliding pairs, then calls `collision(other)` on each member of each pair (guarded by `!== undefined`, since `collision` is optional). A body reacts to collisions by type-checking the other body with `instanceof` (e.g. an `Asteroid` only splits when hit by a `Player` or `Bullet`). `isColliding(a, b)` always returns `false` for `a === b`.
- **Input.** A `Keyboarder` helper (re-defined in each game) tracks key state via `keydown`/`keyup` listeners and exposes `isDown(keyCode)` plus a `KEYS` map of the arrow/space keycodes that game uses.
- Each file ends with `window.addEventListener('load', function() { new Game(); })`.

### Two collision/geometry styles

The games split into two families based on how bodies are represented:

- **Polygon / line games** (`asteroids`, `lunar-lander`): bodies are sets of points or `Line` objects. A local `geom` object provides `translate`, `rotate`, `linesIntersecting` (segment-intersection test), and (Asteroids) `rect`/`vectorTo`. Collision means any edge of one body intersects any edge of the other. Movement rotates/translates every point. Note the two `geom` objects differ in detail — Asteroids represents a line as a two-element array `[p1, p2]`, Lunar Lander as an object `{ p1, p2 }` — so don't copy one into the other verbatim.
- **Axis-aligned box games** (`snake`, `space-invaders`): bodies have `center` + `size`, drawn with `fillRect` via a `drawRect` helper. `isColliding` is the standard AABB overlap test (with the "edges merely touching does not count as a collision" tweak from the latest commit). Snake additionally keys its world to a `BLOCK_SIZE` grid.

## Conventions

- ES5 throughout: `var`, constructor functions with `.prototype`, `requestAnimationFrame`. Keep new code in the same style rather than introducing `class`, `let`/`const`, or modules.
- Two-space indentation; the `screen` parameter is the 2D canvas context, passed into every `draw`.
- The canvas element's id is the literal string `"screen"` in every game (see commit history — this was deliberately standardized; keep it).
- Collision predicates are named `isColliding`; the per-pair dispatcher is `reportCollisions`.
- `collision`, `update`, and `draw` are all optional on a body — call sites guard with `!== undefined` where a game mixes bodies that don't all implement them (Space Invaders, Snake, Lunar Lander do; Asteroids assumes all bodies implement `update`/`draw`).

## License

MIT (`LICENSE.md`), © 2013–2014 Mary Rose Cook and contributors.
