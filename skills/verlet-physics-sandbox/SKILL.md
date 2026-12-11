# Verlet physics sandbox (2D, points + breakable constraints)

Build a 2D physics sandbox game with a custom verlet engine — no physics
library. Points carry position + previous position (velocity is implicit);
constraints are sticks between points with a rest length, stiffness and a
break strain. Each substep: integrate (gravity, forces), relax constraints
(~10 iterations), then collide once. Collisions inside the relaxation loop
inject velocity 10x per frame and explode stacked bodies.

## Rumus inti (Jakobsen, "Advanced Character Physics", GDC 2001)

Source: https://web.mat.upc.edu/toni.susin/files/AdvancedCharacterPhysics.pdf
(read 8 Dec 2026; method used in Hitman: Codename 47).

- **Verlet:** `x' = 2x − x* + a·Δt²`, where `x*` is the previous position.
  Velocity is implicit (`v ≈ x − x*`), which is why position and velocity
  cannot desync the way explicit Euler can. Drag variant:
  `x' = 1.99x − 0.99x* + a·Δt²`.
- **Stick (relaxation):** `delta = x2−x1; d = |delta|; diff = (d−rest)/d;`
  `x1 += delta·0.5·diff; x2 −= delta·0.5·diff` — mass-weighted by invMass
  when masses differ; `invmass = 0` pins a particle. Iterate N times per
  substep; stopping early only makes motion sloppier, never explosive.
  Jakobsen used 1–10 iterations in Hitman.
- **Rigid body (2D):** 4 corner particles + 6 constraints (4 edges +
  2 diagonals). No centre point — it acts as a pendulum and tears a
  stacked tower apart.
- **Collision:** projection, not penalty springs. A penetrating point is
  pushed out minimally, perpendicular to the surface; the velocity
  correction happens automatically through `x*` (restitution 0).
- **Friction (§7):** reduce tangential velocity in proportion to the
  penetration depth `dp`, by modifying `x*`; never reverse direction.
- **Bomb (§7):** push each particle away from the centre by an amount
  inversely proportional to the SQUARE of the distance. Shifting `x`
  without `px` injects velocity — that is the explosion.
- **sqrt optimisation (§4, not yet measured in our lab):** replace the
  square root with `delta *= rest²/(delta·delta + rest²) − 0.5` — one
  division per constraint, zero square roots.

## Parameter yang terbukti stabil (lab headless, 8 Des 2026)

Verified in `~/workspace/riset/verlet-lab/` (Node v24.22.1, `node test.mjs`,
18/18 checks pass). Full write-up:
`~/workspace/riset/catatan-mesin-fisika-verlet-2d.md`.

- `dt = 1/120 s` (~120 Hz substeps), **10 relaxation iterations**,
  contact slop **0.5 px**, damping **0.999**/substep, friction `mu = 1.0`,
  gravity **980 px/s²**. ~0.05 ms/substep for a 5-box scene.
- **Stack (5 boxes, 52 px, offsets 0/+3/−2/+4/−3 px), 5 s:** max drift
  **0.00 px**, max tilt **0.27°**, 0/30 sticks broken.
- **Bridge (200 px span, 10 sticks, 5% slack, rest 21 px, breakStrain
  0.10) + 1 box:** sag **29.8 px**, box rests level (0.8°), 0/10 broken,
  max strain 0.006. Empty bridge sags 28.7 px on its own weight.
  Slack 10% → 42.4 px sag; 15% → 51.6 px.
- **Overload:** 3 normal boxes do NOT break the bridge (max strain 0.014)
  — with full relaxation, static load leaves almost no strain; strain
  measures TRANSIENT motion, not sustained load. 3 HEAVY boxes
  (invMass 0.25 = 4× mass) break 2/10 sticks within 2 s and fall into
  the pit. So `breakStrain` is a shock/overload detector, not a static
  load limiter.
- **Bomb:** power 160,000 (radius 200 px) breaks all 6 sticks of a crate
  and scatters corners up to 387 px; power 40,000–120,000 breaks only 4/6.
  First-substep strains: 6.43 / 1.89 / 1.89 (limit 0.05).

## Jebakan dari lab (perhalusan aturan di atas)

- **Measure strain BEFORE the relaxation loop, never inside it.**
  Gauss-Seidel contaminates later constraints' readings (measured −0.095
  for a stick that was really at 20.0 px vs rest 21 px).
- **Breakage is tensile-only.** `|strain|` breaks a slack chain on
  compression (measured −0.129 → 5/10 sticks of an EMPTY bridge broke).
  Compression = slack/buckling, not breaking.
- **Exclude broken constraints from max-strain reporting** — a broken
  stick keeps its last strain frozen (0.169 forever) and pollutes the max.
- **Radial push on a segment endpoint shoves stacked boxes sideways.**
  First lab version: drift 213.52 px, tilt 134.89° (total collapse).
  Fixed by the vertical-only corner-on-edge rule (already in this skill).
- **Refinement of the "collision inside the relaxation loop" rule:**
  in the lab engine the loop does NOT explode the stack (drift 0.00 px
  with or without the loop, even without the velocity fix). What actually
  explodes things is the MISSING VELOCITY CORRECTION combined with a
  large constraint-vs-collision fight: a point tethered by a stick to an
  anchor below the ground (6 px fight) vibrates at **5.50 px/substep**
  (≈660 px/s) without the fix vs **0.00** with it. In our stack the fight
  is only ~0.07 px/substep (corners rest exactly ON the edge line), so
  the injection is too small to accumulate. Keep collisions OUT of the
  loop anyway (10× collision cost, no benefit) — but the real cure is
  the velocity correction after every positional push.

## Engine shape

- `Point`: x, y, px, py, radius, invMass, group, flags (`ghost`,
  `beamCollide`, `collideRadius`, `crateCorner`, `isTopCorner`,
  `isBottomCorner`, `isWheel`).
- `Constraint`: a, b, rest, material, group, `isCrateEdge`, strain,
  overFrames (breaks after 2 frames past `breakStrain`).
- `World.step(dt)`: substeps at ~120 Hz; per substep integrate → solve →
  `collideGround` → `collideCircles` → `collideBeams` → ground friction →
  breakage → world bounds.
- Ground is a list of segments (yards, pit floor, pit walls). Beams are
  constraints; a circle point collides with a segment as a capsule of
  `point.radius + beamRadius` (beamRadius 5 = half the drawn width).

## The three collision rules that matter

1. **A positional push must not invent velocity, and must not preserve
   velocity into the surface either.** After pushing a point out, remove
   the component of its velocity that drives it into the other body and
   keep the rest (tangential slide). Pure px-shift (move px with x)
   preserves falling speed, so a ball tunnels through a deck and a wheel
   bounces forever; no shift injects velocity and stacked crates launch.
2. **Contact slop (Box2D's trick): ignore the first 0.5 px of overlap.**
   Without it, resting contacts creep apart a fraction of a pixel every
   substep and a tower collapses within seconds.
3. **Swept collision for thin segments.** Catch anything within
   `radius + moved + 1`, and push back to the side the point came from
   (previous position; if that sits on the segment, use the velocity
   direction; if barely moving, default up). A fast small point otherwise
   tunnels through a beam or the ground in one substep. The side logic has
   a trap: a point that spawns exactly on a segment gets nudged below it
   on the first substep and then stays below forever — the velocity
   fallback is what fixes it.

## Stacking crates (the hard part)

A crate is 4 corner points (radius 6, `collideRadius` 1, `beamCollide`
true, `crateCorner` true) + 6 edge/diagonal sticks. There is deliberately
**no centre point**: a centre point acts as a pendulum inside the box and
tears a stacked tower apart within seconds (proven: mini boxes without a
centre are stable; with a centre at radius 18 or 25 the tower collapses).

Support comes from two contacts, both vertical-only:

- **Bottom corner on a top face** (`collideBeams`, crate edges only):
  the edge must be strictly horizontal (`|dx| > 2|dy|` — a 52x52 diagonal
  passes a `|dx| > |dy|` test when the box is a hair wider than tall, and
  a corner resting on a diagonal's endpoint gets shoved sideways every
  pass), the corner must be a bottom corner, and it may sit up to the
  catch radius below the edge midpoint (it spawns exactly on the edge).
  Top corners never collide with a crate edge, or the lower box gets
  lifted.
- **Bottom corner on a top corner** (`collideCircles`, vertical only):
  two crate corners mostly above one another (`|dy| > |dx|`, `d < 12`)
  are pushed apart straight up/down. Never push coincident corners along
  the line between them — the direction is numerical noise and the whole
  stack spreads sideways. Which corner goes up cannot be read off y
  (a falling corner is a tenth of a pixel below the one under it and would
  be pushed down instead); use `isBottomCorner`/`isTopCorner` flags.

The pyramid geometry puts an upper corner mid-span on the lower box's top
edge, not on its corners, so the edge contact does the work; the corner
contact covers the aligned case. A hand-stacked tower (boxes offset a few
px) stands; a 3-2-1 pyramid stands 10 s with all 36 sticks intact.

## Rolling over joints (the cart problem)

A wheel (or ball) rolling along the ground or a deck gets pinned on every
sharp endpoint it grazes: the swept push holds it at exactly one radius
from the corner and the drive can never move it. Fixes, in the order they
were needed:

- Deck top flush or just below the ground: the deck beam is drawn 10 px
  wide, so its centreline must sit 5 px below the ground (deck at 770
  for ground at 760) or the wheel hits a 5 px curb.
- Pit walls start 5 px below the ground (765, not 760) so their top
  corner is not at ground level.
- `collideGround` and `collideBeams` skip a collision whose closest point
  is a segment endpoint and which sits above that endpoint (rolling off an
  edge / over a joint). Crate edges are exempt from the beam skip, or the
  stack drops.
- Beam friction (5% tangential damping per substep, which stops a resting
  crate sliding off) must exempt wheels (`isWheel`), or it glues the cart
  to the deck the moment it gets on the bridge.
- The cart's front wheel touches the knockdown tower at centre x=1193, so
  the bridge goal must sit short of that (1150, not 1200).

## What to verify (headless, Node + CDP)

- Tower 10 s: X/Y within a few px of spawn, all sticks intact.
- Cart: reaches the goal (~12 s), bridge sticks intact; without a bridge
  the cart falls in the pit (proves the bridge matters).
- Ball dropped on a crate rests on it; crate dropped on the bridge deck
  rests on the deck; bomb (`world.explode`) breaks all 6 sticks of a
  crate and scatters it.
- Browser (CDP): 0 console errors; beam drag adds a stick; ball drop adds
  a point; cart drives in the scene; screenshots are real renders.
- Renderer must fit the stage (parent element), not `window.innerWidth`:
  at 1280x800 the 248 px sidebar otherwise pushes the right yard (target
  tower, finish flag) off the screenshot.
- Scenes must not put a prop in the cart's path: a leaning tower at 240
  (or a wheel dropped at 180,500) lets the cart's wheel perch on its
  corner and the cart never moves.

## Orientation (user rule)

Left yard is the build yard, pit in the middle, target tower + finish
flag on the RIGHT. Verify left/right before finishing — a swapped game
has been shipped before.
