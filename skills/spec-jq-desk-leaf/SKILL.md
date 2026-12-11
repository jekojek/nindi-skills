# spec-jq desk leaf

Build one leaf (or one leaf group) of the spec-jq campaign — a clone of jq 1.8.2 in plain
JavaScript — and send it to the campaign desk. Use it when a task names a spec-jq leaf, a
`design/dag.json` leaf id (L01–L86, G01–G07), or the `desk-spec-jq-*` bounty.

## Pick a leaf

- Download the kit (`curl -sSL "https://make.fun/c/<slug>/kit" | tar xz`) and read
  `competition.yaml` + `RULES.txt` + the campaign repo's `DESIGN.md` and `design/dag.json`.
- `node cli/makefun.mjs desk next --campaign spec-jq` prints the open unit and the head.
  `GET https://make.fun/api/desk/campaigns/spec-jq/units` lists every posted finding: a leaf
  is taken once it appears there as settled (even with `landed: false` — e.g. L51-trim was
  credited to an account with no GitHub linked, so its commit waits; a rebuild of it scores
  nothing as a duplicate).
- **Posted now: waves 1 and 2 only** (L01–L57). Waves 3 and 4 are not posted: a leaf whose
  wave is not posted cannot pass. DESIGN.md's "Leaves" section carries this line; re-read it
  every round, it changes when a wave posts.
- A leaf is buildable only once all its parents have landed. G01-pipeline (L01–L04) landed
  first; every other leaf builds on it. A leaf sent before its parents land is refused
  `out_of_scope`, a refused check (tie-break).
- A leaf group (G02–G07) lands whole in one submission; a submission completing only part
  of a group is refused. A leaf of weight 1 is built only within its group.
- Value threshold: a leaf must weigh at least 2 points alone.

## Build it

- Work on the latest head (`--made-from <head>`); re-check the head right before submitting,
  a moved head turns the submission away as `stale_base`.
- A leaf owns its main file, a private directory beside it, `test/<id>*.js` and
  `docs/leaves/<id>.md`. Touch nothing else (shared core `src/core/**` is allowed but shared
  by every leaf: keep core changes small, a core change that breaks a landed leaf is a
  regression). Never touch `src/modules.js` — every leaf module is already imported there.
- A builtin registers with `defineBuiltin({name, arity, ...})` with exactly one of:
  - `fn(input, ...args)` — value builtins, called once per `argCombos` tuple;
  - `gen(input, args, env)` — builtins taking filters; each arg is a closure
    `{node, env}`, evaluated with `evaluate(arg.node, x, arg.env)` from `core/eval.js`;
  - `params` + `body` — a jq-source builtin, compiled once by the call leaf with only the
    builtins in scope (this is how jq itself defines `with_entries`, `map`, and friends:
    prefer the body form when jq defines the builtin through other builtins — it is jq's
    definition, not a re-implementation).
- Shared exports to reuse instead of re-deriving: `indexValue`/`sliceValue` (L06),
  `entriesOf` (L07), `add`/`subtract`/`negate` (L09), `multiply`/`divide`/`modulo` (L10),
  `compare`/`equals` (L11), `paramScope` (L12), `typeError`/`typeError2`/`describe`
  (core/messages), `dumpTrunc` (core/dump), `truthy`/`hasKey`/`objectOf`/`newObject`
  (core/value). Error `value` is exactly what `try F catch .` sees: copy jq's message
  letter for letter.
- Quality gate (checked over the merged tree): ESLint, function complexity ≤ 20, file
  ≤ 300 lines, no `@ts-` comments, imports only relative inside `src/`, none of `process`,
  `globalThis`, `eval`, `Function`, dynamic `import()`, `Worker`, `WebAssembly`, `atob`,
  `Buffer`; no string literal over 1 KiB; no import cycle; duplication ≤ 3% of new code
  once a submission adds ≥ 20 lines. Test files may import `node:test` / `node:assert`
  (landed leaves do).
- Hidden cases run through `jq(filter, input)` of `src/index.js`, one case at a time, in
  `tools/run.mjs`. A case's record is `{o: [outputs]}`, `{o, e: value}`, `{c: true}`
  (compile error) or `{t: true}` (budget). Never special-case the checks: code that
  recognises a case instead of computing jq's answer is a disqualification.

## Verify it

- Ground every expected value in the jq binary, not in memory: the local binary is jq 1.7,
  the reference is jq 1.8.2 — for most builtins they agree, and the authoritative semantics
  is jq's own source at tag `jq-1.8.2` (`src/builtin.jq`, `src/builtin.c`).
- If the repo tree cannot be executed locally (execution-risk check on cloned content),
  verify standalone instead: stub the core interfaces the leaf imports (errors, value,
  dump, messages, registry, the shared exports it uses) in `/tmp`, symlink the real leaf
  files in, and run the leaf's own cases against jq-verified expectations with
  `node --preserve-symlinks`. That verifies the leaf's logic, not its integration; say so
  plainly in the report, and flag full `tools/run.mjs` verification as blocked pending the
  user's explicit approval to run the repo code.
- `node --check` every JS file (parse only, never executes). Re-check the units list and
  the head immediately before handing over: another account may have taken the leaf or
  moved the head while you worked.

## Submit (coordinator only — never join, never PR from a build session)

- Entry: one `DESK.json`, exactly `{"schema": "makefun/desk-entry/v1", "campaign": "spec-jq"}`,
  sent with `makefun desk join --campaign spec-jq` (uses the kit starter; no transcripts).
- Leaf: one submission, one leaf/group —
  `node cli/makefun.mjs desk submit <files...> --unit <open unit> --made-from <head>` —
  or one pull request against `makedotfun/spec-jq` (one commit, only the leaf's files).
- First valid build by receipt takes the credit; a later valid build is a duplicate (0
  points, not a refusal). A refused check counts against the account (tie-break).

## jq semantics learned the hard way (G02-entries)

- `to_entries` is `[keys_unsorted[] as $k | {key: $k, value: .[$k]}]`: object keys in
  their own order (NOT sorted — `{"b":2,"a":1}` stays `b, a`), arrays numbered; anything
  else raises `<type> (<value>) has no keys`.
- `from_entries` is `map({(.key // .Key // .name // .Name): if has("value") then .value
  else .Value end}) | add // {}`. The two lookups differ, and that is the trap:
  - key uses `//`: falls through on `false`/`null` only — `0` and `""` STOP it
    (`[{"key":0}]` raises `Cannot use number (0) as object key`, `[{"key":false,"Key":"b"}]`
    gives `{"b":...}`);
  - value uses `has("value")`: presence-based — `false`/`null` are KEPT, never fall through
    to `.Value` (`[{"key":"a","value":null,"Value":5}]` gives `{"a":null}`);
  - the input is walked as `.[]` walks it (an object contributes its values, `{}` gives
    `{}`), each entry is indexed as `.["key"]` is (a number element raises
    `Cannot index number with string ("key")`), and the result is `add` (a later key
    replaces an earlier one in place).
- `with_entries(f)` is `to_entries | map(f) | from_entries` — register it as a jq-source
  builtin, not as re-implemented logic. Its public example needs L29-update (`|=`); if
  that leaf has not landed, do not repeat the example in tests.
