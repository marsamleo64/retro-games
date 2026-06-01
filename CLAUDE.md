# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Skeletal versions of four arcade games — Asteroids, Lunar Lander, Space Invaders, and Snake — written in vanilla JavaScript for a workshop (Strange Loop 2014). The emphasis is on small, readable, dependency-free implementations rather than completeness or polish.

## Running

There is no build, package manager, test suite, or lint step. Each game is a static page: open `<game>/index.html` in a browser (e.g. `asteroids/index.html`). Because the HTML loads its script with a relative `<script src="...js">`, opening the file directly via `file://` works for all games. The two games with sound (`asteroids`, `space-invaders`) load audio files (`shoot.wav` / `shoot.mp3`), which some browsers block over `file://` — serve the directory over HTTP if sound matters (e.g. `python3 -m http.server` from the repo root, then visit `/asteroids/`).

## Architecture

Each game is a single self-contained `<game>/<game>.js` wrapped in an IIFE (`;(function() { ... })();`), plus an `index.html` that supplies a `<canvas id="screen">`. There is no shared/common module — the four files independently re-implement the same patterns, so a change to one (e.g. the collision engine) does not propagate to the others. When fixing a bug or changing a convention, expect to apply the same edit in up to four places. Git history shows the project is maintained by sweeping a single convention across all four games at once (e.g. "Call space invaders canvas 'screen'", "Change all colliding() fns to isColliding()").

The shared mental model, present in every game:

- **`Game` constructor** grabs the canvas 2d context via `document.getElementById("screen")`, stores `this.size` (and usually `this.center`), builds an initial `this.bodies` array, and starts a `requestAnimationFrame` loop. The loop calls `self.update()` then `self.draw(screen)` each tick.
- **`this.bodies`** is a flat array of every game object (player, walls, asteroids, invaders, bullets, food, etc.). `Game.prototype.update` iterates bodies calling each one's `update()`, and runs collision detection; `Game.prototype.draw` clears the canvas and calls each body's `draw(screen)`. Bodies are added/removed with `addBody` / `removeBody` (the latter splices by `indexOf`).
- **Body objects** are plain constructor-function "classes" with a prototype. The informal interface a body may implement: `update()`, `draw(screen)`, and `collision(otherBody)`. All are optional — most games guard calls with `if (body.update !== undefined)` so a body (e.g. a static wall) can omit any of them. A body that participates in collisions exposes `center` ({x, y}) and `size` ({x, y}) defining an axis-aligned bounding box.
- **`isColliding(b1, b2)`** is AABB overlap on `center`/`size`. It returns `false` when bodies merely share an edge (touching is not colliding) and when `b1 === b2`. **`reportCollisions(bodies)`** does the O(n²) pair scan and invokes `collision()` on both members of each overlapping pair. Each body's `collision` decides its own fate (typically `this.game.removeBody(this)` or a `this.die()` / `this.eat()`).
- **`Keyboarder`** tracks held keys via `keydown`/`keyup` listeners on `window`, exposing `isDown(keyCode)` and a `KEYS` map of the codes that game needs. Each game re-declares its own `Keyboarder` with only the keys it uses (numeric keyCodes: LEFT 37, UP 38, RIGHT 39, DOWN 40, SPACE 32).
- **Drawing** is a local `drawRect(screen, body[, color])` helper in the block-based games (Snake, Space Invaders, Lunar Lander), drawing a filled rect from `center`/`size`.

### Per-game notes

- **Snake** (`snake/`): grid-based on a `BLOCK_SIZE` of 10. Body segment objects (`HeadBlock`, `BodyBlock`, `WallBlock`, `FoodBlock`) all snap to that grid. Walls are modelled as four large rectangles (top/right/bottom/left), not many small blocks. The snake grows by appending a `BodyBlock` and shifting each segment to the previous segment's position on each move.
- **Space Invaders** (`space-invaders/`): `Invader`, `Player`, `Bullet`. Invaders patrol via a `patrolX` counter and fire randomly only if no other invader is directly below (`Game.invadersBelow`). Bullets self-remove when they leave the screen rect.
- **Asteroids** (`asteroids/`): the outlier — uses **vector/polygon** rendering instead of rects. Bodies carry a `points` array (a polygon), drawn with `drawLinesFromPoints` / `pointsToLines`. A `geom` namespace provides vector math (`translate`, `rotate`, `rotate` about a center, `vectorTo`, `rect`), and `moveBody` translates both `center` and all `points`. Includes screen-wrap logic (`wrapIfOffScreen`).
- **Lunar Lander** (`lunar-lander/`): `Player` plus a mountain terrain built by `createMountains`; gravity/thrust physics on the lander.

## Conventions

- Vanilla ES5-style JavaScript: `var`, constructor functions with `.prototype = { ... }`, `var self = this` to capture context for the animation-frame closure. No ES modules, no classes, no third-party libraries, no transpilation. Match this style rather than introducing modern syntax.
- The canvas element id is the literal string `"screen"` in every game, and games look it up with that literal (not a passed-in id).
- Positions are center-based `{x, y}` points and `{x, y}` sizes throughout; the top-left for drawing is derived as `center - size/2`.
- Keep additions self-contained within the one game's IIFE; do not introduce a shared library across games unless explicitly asked — the deliberate design is four independent files.
