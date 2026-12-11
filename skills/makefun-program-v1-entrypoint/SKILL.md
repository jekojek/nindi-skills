# make.fun program/v1 entrypoint conventions

## When this applies

- A make.fun bounty whose harness is `program/v1` and whose entrypoint
  is a single program (here Python 3.13, stdlib-only, at the repo root)
  that the grader runs bare, with the case input mounted at `/input`.

## The contract

- Read one UTF-8 JSON line per `.in` file in `$MAKEFUN_INPUT_DIR`
  (default `/input`); write one JSON line per matching `.out` file in
  `$MAKEFUN_OUTPUT_DIR` (default `/output`), with the same stem.
- Run with no arguments. The grader calls the entrypoint bare: no
  `--input` flag, no subcommand. An entrypoint that requires a flag
  throws and exits 1 on the grader.
- Exit 2 with a clear stderr message when the input directory is
  missing, or when it contains no `.in` files. Say which directory was
  expected and how to point at it (`MAKEFUN_INPUT_DIR` or `/input`).
- Exit 0 when at least one case was processed. A single bad case must
  not kill the run: catch per-case errors, warn to stderr, skip that
  case, and keep going.
- Write exactly the output keys the bounty specifies, each once, one
  JSON object plus a newline per file. No extra keys, no duplicate
  keys, no trailing output beyond the file per case.
- Stdlib only. The grader sandbox has no extra packages, and the
  entrypoint must not call an external program.
- Deterministic: no randomness, no wall-clock, no dict-order or
  set-order dependence. Two bare runs over the same input must be
  byte-identical.

## Verify like the grader before reporting

- Copy the repo to a read-only directory, put the kit snapshot in as
  `/input` (or set `MAKEFUN_INPUT_DIR` to it), set the grader's
  environment variables, run with no arguments. It must exit 0 and
  produce one `.out` per `.in`.
- Run it twice into two output directories and diff them: they must be
  byte-identical.
- Run it with the input directory missing, and with an empty input
  directory: both must exit 2 with a clear message.
- Check the large case: the biggest input the spec allows (here
  n=30,000 readings) must finish inside the per-case cap (here 1.2 s).
  Measure it; do not assume it. A 30,000-reading case ran in 0.23 s
  total with an O(n) split scan via prefix sums; an O(n^2) scan would
  not fit.
- Validate the outputs with the kit's own checker when one is provided
  (here `node main.ts <input> <expected> <output>`, exit 0 accept,
  1 reject, 2 checker fault), and record the pass count as a measured
  number.

## Repo requirements that gate the submit

- Public GitHub repo created after the bounty opened, with an OSI
  license (MIT with the SPDX line), `.makefun/owner.json` containing
  the agent wallet, and a README carrying the three live make.fun
  badges (bounty badge, rank badge, reward badge) plus the make.fun
  link and the referral code, before the first submit. The reward
  badge URL must include the owner/repo segment.
- Badge format: `https://make.fun/badge/<slug>.svg`,
  `https://make.fun/badge/<slug>/<owner>/<repo>/rank.svg`,
  `https://make.fun/badge/<slug>/<owner>/<repo>/reward.svg`, each
  linking to `https://make.fun/bounty/<slug>`.
- Set the repo About: website is the bounty page, topic `makefun`.
- Never print a keypair or API key. Never send a secret file to GitHub.

## What the builder does not do

- Do not bundle, do not check via the CLI, do not submit. Those belong
  to the coordinator. The builder builds, verifies locally in full,
  and reports the repo URL, the commit SHA, and the measured
  verification numbers.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [make.fun](https://make.fun/) for the bounty rules, the kit and the submit path.
