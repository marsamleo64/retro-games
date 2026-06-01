# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

## What this is

`retro-games` is a collection of four skeletal, browser-based arcade games written
in plain JavaScript: **Asteroids**, **Lunar Lander**, **Space Invaders**, and
**Snake**. They were written by Mary Rose Cook as teaching material for a workshop
at Strange Loop 2014. The code is intentionally small, dependency-free, and
readable — it exists to be understood and demonstrated, not to ship as a product.

Keep that spirit in mind when changing anything: favour clarity over cleverness,
and don't introduce tooling, frameworks, or abstractions that would obscure how
the games work.

## Repository layout

```
retro-games/
├── README.md          # Project blurb + screenshots
├── LICENSE.md          # MIT license
├── .gitignore          # Ignores .DS_Store only
├── asteroids/
│   ├── index.html      # Page that hosts the game
│   ├── asteroids.js    # All game logic
│   ├── shoot.wav       # Firing sound effect
│   └── screenshot.png
├── lunar-lander/
│   ├── index.html
│   ├── lunar-lander.js
│   └── screenshot.png
├── space-invaders/
│   ├── index.html
│   ├── space-invaders.js
│   ├── shoot.mp3       # Firing sound effect
│   └── screenshot.png
└── snake/
    ├── index.html
    └── snake.js
```

Each game is fully self-contained in its own directory: one `index.html` and one
`.js` file (plus an optional sound asset and a screenshot). There is **no shared
code** between games — common patterns are copy-pasted into each file by design.
If you fix a bug in a shared pattern (e.g. `Keyboarder`), check whether the same
fix applies to the other games, but keep the implementations separate.

## Running the games

There is no build step, no package manager, and no dependencies. Each game is
static HTML + JavaScript that runs directly in a browser.

- Simplest: open the relevant `index.html` in a browser (e.g.
  `asteroids/index.html`).
- If a sound asset fails to load over `file://`, serve the directory over HTTP
  instead, e.g. `python3 -m http.server` from the repo root, then visit
  `http://localhost:8000/asteroids/`.

Note: `space-invaders/index.html` references its sound with an absolute path
(`/space-invaders/shoot.mp3`), so that game expects to be served from the repo
root rather than opened as a bare file.

There are **no tests, linters, or CI**. "Verifying a change" means loading the
game in a browser and playing it. Watch the browser console for errors.

## Controls

All games read input via a `Keyboarder` and the arrow keys:

- **Asteroids** — Left/Right rotate, Up thrusts, Space shoots.
- **Lunar Lander** — Left/Right rotate, Up starts the booster, Down stops it.
- **Space Invaders** — Left/Right move, Space shoots.
- **Snake** — Arrow keys steer.

## Shared architecture

Every game follows the same structure. Internalise this — it is the single most
important thing to know when editing any game.

1. **IIFE wrapper.** The whole file is wrapped in
   `;(function() { ... })(this);` so nothing leaks to the global scope. Code runs
   on `window`'s `load` event, which does `new Game()`.

2. **`Game` object.** The constructor grabs the `<canvas id="screen">` 2D context,
   records `this.size` / `this.center`, builds the initial `this.bodies` array,
   and starts the loop:

   ```js
   var tick = function() {
     self.update();
     self.draw(screen);
     requestAnimationFrame(tick);
   };
   ```

3. **`bodies` array + game loop.** Everything in the game — player, enemies,
   bullets, walls, terrain — is a "body" in `this.bodies`. Each tick:
   - `update()` iterates the bodies calling `body.update()` and runs collision
     detection.
   - `draw(screen)` clears the canvas with `clearRect` and calls `body.draw(screen)`
     on each body.
   - `addBody(body)` / `removeBody(body)` push to / splice from the array.

   Some games guard with `if (body.update !== undefined)` / `body.draw !== undefined`
   so a body can opt out of updating or drawing (e.g. static walls).

4. **Body objects.** Each entity is a constructor function with a `.prototype`
   defining `update`, `draw`, and optionally `collision(otherBody)`. Bodies hold a
   reference back to `game` so they can add/remove bodies and read game state.

5. **Collision system.** `reportCollisions(bodies)` does an O(n²) pairwise check
   with `isColliding(b1, b2)`, collects colliding pairs, then calls
   `collision(other)` on each body in a pair **if that method is defined**. Bodies
   decide for themselves what to do on collision (and usually type-check the other
   body with `instanceof`).

6. **`Keyboarder`.** A small helper that tracks key state via `keydown`/`keyup`
   listeners on `window`, exposes `isDown(keyCode)`, and defines a `KEYS` map of
   the key codes the game cares about. Reproduced (not shared) in every game.

7. **Geometry / drawing helpers.** Free functions near the bottom of each file:
   `drawLine`, `drawRect`, etc., plus (in the vector games) a `geom` object with
   `translate`, `rotate`, `linesIntersecting`, and friends.

### Two collision models

The games split into two families based on how shapes are represented:

- **Vector / line-based** — *Asteroids* and *Lunar Lander*. Bodies are sets of
  points/lines. Movement translates and rotates those points with `geom`.
  Collision uses line-segment intersection (`geom.linesIntersecting`).
- **Axis-aligned box** — *Space Invaders* and *Snake*. Bodies have a `center` and
  a `size`; collision is an AABB overlap test in `isColliding`. (Note: the AABB
  `isColliding` treats merely-touching edges as *not* colliding — see commit
  history.)

Coordinate convention throughout: a point/vector is `{ x, y }`, a body's position
is its `center`, the canvas is 310×310, and y increases downward (standard canvas).

## Per-game notes

- **Asteroids** (`asteroids/asteroids.js`) — Vector graphics. Asteroids are
  jagged polygons (`asteroidPoints`) that split into two smaller ones when shot
  until radius ≤ 10. The ship wraps around screen edges (`wrapIfOffScreen`).
  Shooting is rate-limited to once per 500ms and plays `shoot.wav`.
- **Lunar Lander** (`lunar-lander/lunar-lander.js`) — Vector graphics. Gravity
  pulls the lander down; Up applies thrust along the ship's facing angle. Terrain
  is procedurally generated as `MountainLine`s with occasional flat
  `LandingPadLine`s. A safe landing requires touching a landing pad while roughly
  upright (`isAtRightAngleForLanding`); hitting anything else removes the player.
- **Space Invaders** (`space-invaders/space-invaders.js`) — Box collision. 24
  invaders patrol side-to-side and randomly fire (only the front invader in a
  column, via `invadersBelow`). Player and bullets are boxes; bullets self-remove
  when off-screen. Plays `shoot.mp3`.
- **Snake** (`snake/snake.js`) — Box collision on a `BLOCK_SIZE` (10px) grid. The
  snake is a `HeadBlock` plus a trailing list of `BodyBlock`s; eating a `FoodBlock`
  grows the snake and spawns new food on a free square. Hitting a wall or its own
  body calls `die()`. The head moves on a fixed 100ms timer, decoupled from the
  render loop.

## Conventions to follow

- **Vanilla ES5-style JavaScript.** The code uses `var`, function expressions,
  constructor functions with `.prototype`, and the `var self = this;` closure
  idiom. Match this — do not introduce `let`/`const`, arrow functions, classes,
  ES modules, or a build step unless explicitly asked.
- **No dependencies.** No npm, no bundler, no framework. Keep it that way.
- **Two-space indentation**, semicolons, double-quoted strings in most places.
- **Self-contained files.** Don't factor shared code into a common module; the
  duplication across games is intentional for teaching.
- **Canvas id is always `"screen"`** and referenced as a literal string in every
  game (see commit `c9f7bb9`).
- **Collision helpers are always named `isColliding`** (see commit `0bd157e`) and
  the per-tick driver `reportCollisions`.
- Keep changes minimal and readable; this is example code meant to be read.

## Git workflow

- Active development branch for this work: `claude/claude-md-docs-e79X1`.
- Commit messages in this repo are short, imperative, and describe the change
  (e.g. "Model walls as four pieces, not lots of blocks"). Match that style.
- Only open a pull request when explicitly asked.

## License

MIT (see `LICENSE.md`).
