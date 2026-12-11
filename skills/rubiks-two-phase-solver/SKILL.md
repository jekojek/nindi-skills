# Rubik's cube two-phase solver (Kociemba)

## When to use it

- A task asks for a program that solves scrambled 3x3x3 cubes as short as possible
  in the half-turn metric (U, U2, U' each count 1), from 54-letter facelet strings
  in Kociemba order (faces U, R, F, D, L, B).
- The known-best public method is Herbert Kociemba's two-phase algorithm (1992).
  Learn the method from public sources (kociemba.org and the published method),
  study the structure of an existing implementation if one is at hand, but write
  the code yourself — never copy code from any implementation.

## The method

- **Phase 1** drives the cube into subgroup G1 with all 18 face turns: G1 means
  all edge orientations 0, all corner orientations 0, and the four UD-slice edges
  in the middle layer.
- **Phase 2** finishes inside G1 with the 10 moves that preserve it: U, U2, U',
  R2, F2, D, D2, D', L2, B2.
- Both phases are IDA* searches guided by pruning tables built at run time by
  BFS, so the entry ships no tables. Phase 1 needs no more than 12 moves to
  reach G1; cap the total solution length (22 is a safe cap for 16–18-move
  scrambles).

## Coordinates (standard Kociemba)

- twist 2187 (corner orientations), flip 2048 (edge orientations),
  slice C(12,4) = 495 (which four edge slots hold the UD-slice edges),
  frtobr 11880, cp6 P(8,6) = 20160, ep6 P(8,6) = 20160, sp 24 (UD-slice
  permutation), urtoul 1320, ubtodf 1320, parity 2.
- Move tables are built by decode → apply a face turn → encode. Pruning tables
  by queue BFS: P1F (flip, slice), P1T (twist, slice), P2E (ep6, sp, parity),
  P2C (cp6, sp, parity).

## Derive the six face turns from 3D geometry, then verify against the kit

- Axes x = +R, y = +U, z = +F. Each face turn rotates one layer 90 degrees
  clockwise as seen from outside that face; track orientations through each
  piece's marked sticker. Corner twist sign follows corner handedness
  (qx * qy * qz).
- Verify the derived moves against the kit's cube generator: random move
  sequences applied through your moves must give facelet strings identical to
  the kit's Cube (3000/3000 sequences is a good bar). A wrong move table shows
  up as a mismatch here, not in the solver.

## Traps found the hard way

- **The solved slice value is 494, not 0.** In combinadic numbering the
  combination of middle slots {8, 9, 10, 11} encodes to 494, so the P1F/P1T
  BFS roots at slice index 494. Rooting at 0 silently makes the tables
  useless and the solver can only solve trivial cubes.
- **Opposite face is (f + 3) % 6, NOT f ^ 3.** In face order U, R, F, D, L,
  B (0–5) the opposite pairs are (U,D), (R,L), (F,B). `f ^ 3` gives
  [3,2,1,0,7,6]: wrong for R/F (it swaps them) and out of range for L/B
  (7, 6). The wrong rule forbids F→R although F and R do not commute
  (scramble `R F` has shortest solution `F' R'`), and lets commuting pairs
  through, wasting nodes. The allowedAfter rule: forbid the same face, and
  forbid the lower-numbered face following its opposite higher-numbered
  face — only one order of a commuting opposite pair is tried.
- **Build each coordinate's move table from its own decode.** The ubtodf
  table must be built from the ubtodf-decoded state, not by reusing another
  coordinate's decode (that bug gave a wrong table that still passed casual
  checks).
- **Pruning table max depths to expect:** P1F 9, P1T 9, P2E 12, P2C 14. If a
  BFS leaves unreached entries, a table is wrong.

## Speed: keep phase 1 light, recover phase-2 coordinates by replay

- Phase 1 only needs flip, twist and slice (3 table lookups per node). When a
  phase-1 prefix reaches G1, recover the phase-2 coordinates (cp6, urtoul,
  ubtodf, frtobr, parity) by replaying the <=12-move prefix on the initial
  cube. This is about 4.5x faster than tracking all eight coordinates in
  phase 1 and gives byte-identical results.
- Budget by **node count**, never the clock: two runs must write byte-identical
  output. A fixed nodes-per-cube budget makes the run deterministic. Expect
  roughly 20M nodes per second on a cloud VM; size the budget so the whole set
  finishes well inside the wall-clock limit even on a slower grader.
- When an incumbent solution already exists (e.g. from another axis), skip
  stage 1 entirely and bound stage 2 by bestLen - 1: stage 1's loose bound
  cannot improve the incumbent, and phase 2 must not search past a total
  that cannot beat it. Clamp the endpoint bound too
  (`min(maxTotal, bestLen - 1)`), so endpoints with no improving solution
  are marked done instead of retried.

## Three axes beat one

- G1 depends on which pair of faces is "vertical", and a different vertical
  pair finds different (often shorter) solutions for the same cube.
- **Relabel the facelet string**, do not rotate the cubie state: permute
  sticker positions by a cube rotation AND rename the letters by the same
  rotation, so the standard solver targets a different G1 axis. A whole-cube
  rotation applied as a cubie transform is invalid — cubie state is
  rotation-invariant, so it produces a parity-invalid state.
- Run the same solver on the UD, RL and FB relabellings and keep the shortest
  answer, mapping its moves back by the inverse rotation. On the
  rubiks-cube-solver-01-run-20261129 practice set this cut the average length
  from 19.5 to 18.6 (at 40M nodes per axis) and from 19.5 to 19.1 at a
  13M-node cap, worth about +50k and +23k score respectively against a
  single-axis solver.
- Compute the relabelling from 3D geometry: each facelet's position is its
  face normal plus row offset along the face's "up" and column offset along
  its "right"; the rotation maps (position, normal) pairs. Verify:
  relabelling the solved string gives the solved string, every relabelled
  string parses, and every mapped-back solution solves the original cube
  through the kit's Cube.

## Score shape (make.fun rubiks-cube-solver-01)

- Score per cube = 200 + 800 * min(1, par/moves)^2, par = scramble length - 2
  (14–16 for 16–18-move scrambles); unsolved = 0. Total = 1000 * mean over
  10 cubes, max 1,000,000. A prize needs a score strictly above the house
  baseline (make.fun's own two-phase 1.0.0).
- Measured on the practice set: house baseline 564,967 (avg 21.8 moves);
  single-axis solver at completion ~662k (avg 19.5); three-axis at 15M
  nodes/axis 684,838 (avg 19.1, ~22 s a set).
- The single-axis two-phase ceiling is about 19.5 average: the optimal
  16–18-move solutions pass through G1 only late (phase-1 depth > 12), so
  two-phase cannot reach them. Longer node budgets flatten out fast
  (2M → 20.2, 6M → 20.0, 20M → 19.6, 100M → 19.5 average).

## Entry constraints to honour

- Repo at most 1 MiB; standard library only; no network; no external programs.
- The entrypoint runs bare (`node main.ts`, input default `/input`,
  `MAKEFUN_INPUT_DIR` / `MAKEFUN_OUTPUT_DIR` overrides) and exits 2 with a
  clear message when the input snapshot is missing.
- An invalid facelet string gets an empty solution for that instance, never a
  failed run.
- A fallback small budget (e.g. 500,000 nodes) covers the case where the main
  budget finds nothing.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

## Websites

- [kociemba.org](https://kociemba.org/) for the published two-phase method.
- [make.fun](https://make.fun/) for the bounty rules, the official status, the practice scores, the kit check and the submit path.
