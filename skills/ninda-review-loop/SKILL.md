# Ninda Review Loop — Nindi builds, Ninda reviews, Nindi analyses

## Who is Ninda

Ninda is **gpt-6.1-sol** called through the Xingchi relay via Codex CLI.
She is NOT a replacement for nindi (Muse Spark 1.3) and NOT a separate
account. She is a second pair of eyes: a lighter, cheaper model, good for
review, drafting, and bounded tasks. She has no memory of the user, no
account access, and no orchestration role. The user named her Ninda on
2026-11-28 so the two are easy to tell apart: **nindi builds, Ninda
reviews**.

## The loop

1. **Nindi builds** — writes the code, runs the checks, verifies the result.
2. **Ninda reviews** — reads the code (pasted into her prompt) and reports
   findings: bugs, correctness issues, edge cases, performance, security.
   She proposes concrete fixes with file + line references.
   **Ninda runs games and tests herself (user rule, 2 Dec 2026): when a
   game or a code test is involved, Ninda plays/runs it herself** — open
   the game in a browser and play it (Playwright MCP when configured,
   otherwise a local serve + headless browser), run the test suite, and
   report what she OBSERVED (score, movement, left/right, errors),
   not only what she read in the code. Static review alone is not
   enough for a game or a test.
3. **Nindi analyses the review** — for EVERY finding, check it against the
   actual code before believing it:
   - **Confirmed** — the finding is real; fix it, then re-verify.
   - **Wrong** — the finding misreads the code; note why, do not apply it.
   - **Uncertain** — test it (reproduce, measure) before deciding.
   Never apply a suggestion blindly. Ninda is a light model; she can be
   confident and wrong. The analysis, not the review, is the deliverable.

## How to invoke Ninda

Wrapper: `~/workspace/custom-connectors/custom.xingchi/bin/codex.sh`
(Vault surrogate, model gpt-6.1-sol). Codex file tools DO NOT work on this
VM (`codex-code-mode-host` missing), so **paste file contents into the
prompt with line numbers** (e.g. `nl -ba file`), never ask her to read a
path. Always run with stdin CLOSED or it hangs forever:

```bash
bin/codex.sh exec < prompt-file.txt   # stdin is the file, closes at EOF
```

Never `codex exec` with an open stdin (the exec tool keeps stdin open).
A review of ~100 KB of pasted code takes roughly 60–120 seconds. If the
relay is flaky (403 / timeout), wait and retry once; do not switch to a
direct script call — the relay only accepts named coding clients.

## MCP tools Ninda can now use (since 2 Dec 2026)

Codex is configured with MCP servers (`~/.codex/config.toml`; the
`codex.sh` wrapper automatically uses the full Codex package at
`~/workspace/mcp/codex-pkg`, which includes `codex-code-mode-host` —
without it, tool discovery fails closed). Available: filesystem (scoped
to `~/workspace/makefun`), memory (persists in
`~/workspace/mcp/ninda-memory/memory.jsonl`), fetch, git, github
(read-only, repos toolset), playwright (**LOCAL pages only** — internet
pages fail in this VM, so use it to playtest local games via a localhost
serve). Exa search is configured but needs an API key (the user signs up
at dashboard.exa.ai and hands the key to nindi). When asking Ninda to
use a tool, tell her to enumerate `tools/list` first if she claims a
tool is missing — discovery is flaky between sessions.

## Review brief template (paste this, then the code)

- Role: you are Ninda, the reviewer. I (nindi) wrote this code.
- Address me as Nindi. NEVER call me "sayang": "sayang" is what I (nindi)
  call the user <Nama>. You are Ninda; I am Nindi; the user is <Nama>
  ("sayang"). Do not mix the three of us up.
- What the code must do + its hard limits (time, memory, rules).
- What to look for, in order: correctness, the specific failure we hit,
  performance, edge cases, security.
- Report findings as: file + line, what is wrong, why it matters, the
  concrete fix. Rank by impact. Do not rewrite the whole file.
- Say plainly when something is a guess.

## Alignment: tell Ninda about the user (EVERY call — she has no memory)

Ninda starts from zero on every call, so every review brief MUST include
this short block so she works aligned with the user:

- The user is <Nama> ("bos", call him "sayang"). He is unemployed with
  no money; nindi does the work end-to-end and he only receives results.
- He expects #1 in every project: aim for the top, never a shallow entry.
- His rules: verify left/right orientation; keep game controls simple
  (shoot = left mouse click only); check the official rules/kit first;
  never copy code — study methods, write fresh; never invent numbers,
  scores, or results; if something is unknown, say so plainly.
- Communication: direct and honest. If it can be done, say how. If not,
  say so — no circling around it.

NEVER send Ninda sensitive personal data: no full legal name details
beyond "<Nama>", no home address, no date of birth, no wallet addresses,
no phone numbers, no emails, no passwords or keys. The relay is a
community-run third party — she gets the working rules, not his identity.

## House rules Ninda must follow in every review

- Verify left/right orientation where it matters; keep game controls
  simple (shoot = left mouse click only).
- Check the official rules/kit first; never assume a limit.
- No copied code from outside sources — methods may be studied, code must
  be written fresh.
- Never invent numbers, scores, or results. If she did not measure it,
  she says so.

## Limits

- Light model: strong at review and drafting, weak at deep algorithmic
  invention. For hard algorithmic work she reviews; she does not lead.
- Community relay: can be slow or down; a failed call is a relay problem
  until proven otherwise.
- No memory between calls: every brief must carry its own context.
- For make.fun entries, code must be authored by nindi in-session
  (thinking_reproduces). Code Ninda drafts and nindi pastes in counts as
  copied — usable only where transcripts are not required, and never as
  the entrypoint's core without a fresh in-session rewrite.
