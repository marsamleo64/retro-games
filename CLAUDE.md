# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Skeletal, from-scratch implementations of four classic arcade games — Asteroids,
Lunar Lander, Space Invaders, and Snake — written in plain ES5 JavaScript with the
HTML5 Canvas API. Originally teaching material for a Strange Loop 2014 workshop by
Mary Rose Cook. There is **no build step, no package manager, no test suite, and no
runtime dependencies.**

## Running

Each game is a self-contained folder (`asteroids/`, `lunar-lander/`, `snake/`,
`space-invaders/`) holding an `index.html`, a same-named `.js` file, a
`screenshot.png`, and any audio assets. To run a game, open its `index.html` in a
browser. Asteroids and Space Invaders load an `<audio>` element by id, so for sound
to work reliably they should be served over HTTP rather than `file://` — e.g. from
the repo root run `python3 -m http.server` and visit `/asteroids/`.

There are no lint, build, or test commands.

## Shared architecture

All four games are independent files but follow the same pattern. Understanding one
transfers directly to the others; there is no shared/common module — the
infrastructure (game loop, `Keyboarder`, collision helpers) is **copy-pasted into
each file**, so a change to shared behavior must be made in every game separately.

- **IIFE wrapper.** The whole file is `;(function() { ... })()`, keeping everything
  off the global scope. A `window` `load` listener constructs `new Game()`.

- **`Game` object.** Grabs the canvas 2d context from `#screen`, stores `this.size`
  (and usually `this.center`), builds an array `this.bodies` of all entities, and
  starts a `tick()` loop driven by `requestAnimationFrame`. Each tick calls
  `update()` then `draw(screen)`. `draw` clears the canvas with `clearRect` and asks
  every body to redraw. `addBody`/`removeBody` mutate the `bodies` array
  (`removeBody` finds via `indexOf` + `splice`).

- **Bodies are duck-typed.** Every entity (e.g. `Player`, `Bullet`, `Asteroid`,
  `Invader`, `HeadBlock`, `WallBlock`) is a constructor function with a `.prototype`
  defining some of `update()`, `draw(screen)`, and `collision(otherBody)`. All three
  methods are optional — `Game.update`/`draw` and `reportCollisions` guard with
  `body.method !== undefined` before calling. A body holds a back-reference
  `this.game` so it can add/remove bodies.

- **Geometry convention.** Positions are `{ x, y }` points. Box-shaped bodies carry
  `center` + `size` (both `{ x, y }`); vector-shaped bodies (Asteroids) carry
  `center`, `points` (an array of vertices), and `velocity`.

- **`Keyboarder`.** Each game defines its own. It tracks pressed keys in a closure
  via `keydown`/`keyup` listeners and exposes `isDown(keyCode)` plus a `KEYS` map of
  the keycodes that game cares about (arrows, SPACE).

- **Collision detection.** `reportCollisions(bodies)` does an O(n²) pairwise scan,
  collects colliding pairs, then notifies both bodies via their `collision` method.
  There are two `isColliding` implementations:
  - **Axis-aligned bounding box** (Snake, Space Invaders, Lunar Lander) — compares
    `center ± size/2` rectangles.
  - **Line-segment intersection** (Asteroids) — converts each body's `points` to
    line segments and tests every pair via the `geom` helper object
    (`translate`, `rotate`, `vectorTo`, `linesIntersecting`, `rect`).

- **Drawing helpers.** AABB games use a `drawRect(screen, body, color)`; Asteroids
  uses `drawLine` / `drawLinesFromPoints` / `pointsToLines` to render wireframes.

## Conventions

- ES5 only: `var`, function expressions, `.prototype` objects, no classes/modules/
  arrow functions. 2-space indentation, semicolons, leading-semicolon IIFE.
- Inside methods, `this` is captured as `var self = this;` before being used in the
  `tick` closure.
- Note one subtle inconsistency between games: Snake and Lunar Lander call
  `update()` **before** `reportCollisions`, while Asteroids and Space Invaders call
  `reportCollisions` **before** `update()`. Preserve each game's existing order
  unless deliberately changing collision timing.
