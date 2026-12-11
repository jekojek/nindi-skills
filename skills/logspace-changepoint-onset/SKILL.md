# Log-space robust changepoint and onset estimation for noisy vibration series

## When this applies

- A univariate amplitude series (timestamps + positive values) must be
  classified as a sustained rise, a step to a stable plateau, a spike
  that recovers, no change, or insufficient data, with the onset time
  of any change located within a few days.
- The series carries the usual real-world dirt: inactive periods that
  log low floor readings or no readings at all, gaps of days to weeks,
  restart transients (brief rise then decay), recurring operating levels
  that arrive in blocks and can mask or mimic a change, isolated sensor
  glitches, daily/weekly cycles, and heavy-tailed, time-correlated noise.

## Work in log10 amplitude space

- Take log10 of the values first. Multiplicative effects (a 2x step, a
  7x rise, a 0.03 floor against a 1.0 baseline) become additive shifts,
  so one set of thresholds works across baselines from 0.3 to 80.
- Never take the log of a non-positive or non-finite reading: treat it
  as a glitch, not as baseline.

## Separate the inactive floor before anything else

- Sort the log values and take the largest gap. Accept it as the floor
  split only if the gap is at least 0.15, the lower cluster's maximum is
  at most 0.30 in absolute value, and at most 0.45x the upper cluster's
  median. Otherwise there is no floor.
- A tiny (at most 3 readings) interior lower cluster is glitches, not
  floor: reclassify it and do not let it split the series.
- Floor readings are excluded from shape analysis but the active
  readings (including glitches) are what the data-sufficiency rules
  count.

## Remove isolated glitches, keep their timestamps

- A reading is a glitch when it deviates more than 0.8 log from both
  neighbours while the neighbours agree within 0.3 log.
- Glitches count toward the active-reading count and the active span,
  because the sufficiency rules say so. Exclude them from every shape
  statistic.

## Apply the sufficiency rules before shape analysis

- Fewer than 15 active readings, or an active span under 14 days, means
  insufficient data, regardless of shape.
- A confirmed change needs at least 6 readings spanning at least 10 days
  strictly before the true onset, and at least 7 readings spanning at
  least 14 days at or after it. Enforce those gates on every candidate
  split, or a late, thin tail will be mistaken for a change.
- A clear upward departure only at the very end, with 2 to 5 elevated
  readings and under 7 days from the midpoint of the last pre-departure
  and first elevated timestamps, is also insufficient data (rule C).
  Compute both time quantities on the full active timestamps before
  removing glitches. A decaying tail, or a tail that returns to an
  earlier regime, does not trigger rule C.

## Track the upper envelope, not the raw series

- The recurring two operating levels oscillate in blocks and hide
  departures in the raw values. A rolling 75th percentile (window 5) of
  the clean log values flattens the oscillation so a departure shows
  cleanly, while still responding to a real step within a few readings.
- Use the envelope for detection (spike, split, step-vs-rise) and the
  lightly smoothed raw values for onset timing: the envelope's smoothing
  delays a rise's visibility by several readings, so an onset walked
  back on the envelope lands days late.

## Check for a spike before any split

- A spike needs a raw peak more than 0.20 log above both the early and
  late envelope levels, a peak before 80 percent of the series, a late
  level within 0.25 of the early level (it recovered), a run of at
  least 4 highly-elevated envelope readings spanning at least 2 days,
  at least 3 elevated raw readings spanning at least 1.5 days inside
  the run, and at least 5 readings after the run ends.
- Walk back from the run start while the envelope stays above the early
  level plus 0.05; the onset is the midpoint of the readings bracketing
  that point.
- Do not require the recovered level to sit far below the peak: a
  genuine 2x spike recovers to a level only about 0.3 log below its
  peak, and a drop test kills it.

## Find the split by maximising the mean shift

- Scan every valid split (pre and post gates above) and take the one
  maximising mean(envelope after) minus mean(envelope before), computed
  in O(n) with prefix sums. This is the D-scan.
- Gate it with a median-based shift over 0.055 log and a local 8-reading
  shift over 0.04 (or a median shift over 0.15). The mean scan alone
  fires on drift and on the recurring levels.
- The split is a detection point, not the onset: for a rise it lands
  late, near the middle of the climb.

## Walk back to the onset on smoothed raw values

- From the split, step back while the trailing slope stays positive:
  median of the 4 readings before j minus median of the 4 before
  those, computed on a rolling median-3 of the clean log values, over
  0.03. The trailing test has no forward leak, unlike a forward
  window, which leaks the rise several days early.
- Stop only on three consecutive failures and take the first of the
  run as the onset index; a one- or two-reading dip in the early rise
  is noise, and stopping on it strands the onset days late (a
  quadratic rise's dip is two readings wide).
- The onset is the midpoint of the two readings bracketing the onset
  index, which matches how the reference onsets are defined.

## Step versus rise, and the return guard

- On the envelope from the walked-back onset: a step has a flat tail
  (last-quarter median minus previous-quarter median at most 0.05, and
  the end-to-start rise at most 0.15 with a tail trend at most 0.015);
  anything still climbing is a sustained rise. The step's onset is the
  split midpoint; the rise's onset is the walked-back midpoint.
- Guard against a return to an earlier regime: if the post-change level
  matches an earlier sustained 8-reading window (span at least 5 days)
  within 0.05, and that window stood more than 0.12 above the immediate
  pre-change level, it is a return, not a step. The guard must carry
  both conditions: a loose guard (wide tolerance, no pre-level
  condition) misfires on genuine small steps.

## Known limits

- A quadratic (slow-start) rise has near-zero log-slope at its onset,
  so no local slope test can see the first days; the walked-back onset
  can land up to about 10 days late. A parabola fit extrapolated back
  to the baseline was tried and rejected: the fit is ill-conditioned
  and never reaches the baseline. The label stays right; only the
  onset, and therefore one case, is at risk.
- An ultra-slow rise (for example 5x over 2,000 days, log-slope
  0.00035 per day) cannot have its onset located within 4 days by any
  method; it is outside the plausible hidden-case envelope.

## Verification that proved this

- 8/8 public dev cases through the house checker; 38/38 synthetic
  stress cases (rises linear / accelerating / two-stage / slowing,
  steps 1.2x to 25x including ramps of 1, 5 and 15 days, gaps and
  overshoots, spikes 2x to 25x of 3 to 14 days including mostly
  recovered and post-gap, no-change flat / drift 5 and 10 percent /
  transient / floor / recurring / sparse / noisy, insufficient-data
  rules A, B and C including C non-triggers).
- Reference onsets are the midpoint of the two readings bracketing the
  true onset, rounded to 4 decimals.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [make.fun](https://make.fun/) for the bounty rules, the kit and the submit path.
