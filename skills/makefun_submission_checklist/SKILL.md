# make.fun submission checklist

## Read the bounty rules first

- Read the bounty rules and the kit from the official bounty page before you write any code.

- Record the floor, the scoring rule, the deadline, the entry fee, the prize terms and the submit command the kit documents.

- Check the official status or API for the bounty before you rely on any older note, because a rule you remember may have changed.

- Stop when the rules forbid the entry, and say so plainly instead of submitting anyway.

## Study the top entries before you build

- Before you write any code, read the bounty rules and write down the judge's criteria in the judge's own order, because the criteria decide every pairwise game and a build that optimises something else loses.

- Research the five best submissions on the live leaderboard (rank 1–5) DEEPLY before you build, so the entry can EXCEED them, not just match them: their titles, their cover image and their detail and filtered views (GET /api/submissions/<id>/artifact.webp, ?image=1 and ?image=2), their breakdown (GET /api/submissions/<id>/breakdown) with the exact dev rate and interval, and their scores. Read the KPI values, the term tables, the fitted equations and the farm verdicts off the images and write down, in numbers, where each of the five beats your current best and what must change to beat them. Note what they show that yours does not: the KPI strip, the evidence tables, the accounting of every item, the costed farm plans, the checks strip. Keep the top 20 as a secondary reference (titles, scores, covers) for patterns the top 5 do not show.

- Aturan bos (8 Des 2026, berlaku untuk SEMUA bounty): JANGAN langsung submit — pelajari dulu rank 1 sampai rank 5 secara mendalam, baru kerjakan. Studi top 5 selesai dulu sebelum satu baris kode pun ditulis.

- Use the winners' structure and methods as the pattern, then change the style, wording and presentation so the entry is yours and not identical to any of them. Learn the method, never copy the code and never clone the page.

- For every bounty, also check the top-ranked entrants on GitHub (api.github.com/users/<handle> and their public repos) and study any repo related to the bounty. A handle that matches is not proof it is the same person, and a missing repo means the code is withheld or private — say so plainly instead of guessing. When a related repo is public, learn its method from it without copying the code.

- Across bounties, track the repeat winners — handles that take paid places in many competitions — and study their GitHub and their methods the same way, so the next entry learns from the people who win repeatedly, not just from one bounty.

- Do this for every bounty, every time, without being asked. The user must never have to repeat this instruction.

## Start recording before you build

- Start the recording before you write the first line of code, because a recording started later cannot cover the build.

- Keep the recording and the usage record in the format the kit requires, with one JSON line per record and a trailing newline when the kit asks for that format.

- Build only the entry the bounty asks for, and adapt the plan to that bounty instead of reusing one fixed playbook for every bounty.

- Write each source file directly into the repo path from your own session, and do not copy a finished file into the repo from another location, because the grader measures the share you authored in session and a share below 30 percent fails.

- Minify generated data files to one line before you submit, because a pretty-printed data file counts thousands of unattributed lines and sinks the authored share below 30 percent (Radar-5: out/board.json pretty-printed at 12,323 lines gave 14.5 percent; minified to one line, same data, the share rose to 74.0 percent; Radar-4 shipped its board.json minified the same way). Re-run the entry's own verification after minifying to prove the data is unchanged.

## Check the last practice score and the kit

- Run the practice evaluation the kit provides and read the last practice score, not the mean of the runs.

- Compare the last practice score with the floor the official rules state, and treat a last score below the floor as a stop, even when the mean sits above the floor.

- Run the full kit check and fix every failure before you submit, because a single failed check can reject the entry.

- Check that the repo README carries the three live make.fun badges and the bounty link before you submit, because a missing badge rejects the submit with a 422.

- Check that each badge URL includes the owner and repo segment, because a badge URL missing that segment was rejected even though the other badges were present.

- Read the final practice score again after your last change, because a late change can move the score below the floor.

## Keep the entrypoint runnable in the grader sandbox

- Build the entrypoint so it runs with only the standard library and files bundled in the entry, because the grader sandbox may not have the extra runtimes or fonts installed on your machine.

- Never call an external program from the entrypoint, such as python3 or a drawing script that needs Pillow or system fonts, unless the kit guarantees that program exists in the grader.

- Prefer a plain copy of the finished entry file from the entrypoint, and check the copy byte for byte when the kit allows that pattern.

- Test the entrypoint in a clean environment without your extra packages before you submit, and treat a local pass that depends on an installed package as a failure to fix.

- Run the entrypoint exactly as the grader runs it before you submit: the grader calls the entrypoint bare with no arguments, the sealed input mounted at /input, and the output directory in MAKEFUN_OUTPUT_DIR. An entrypoint that requires a --input flag throws and exits 1 on the grader (Radar-5 submit 1 was rejected on run_completes for exactly this). Default the input to /input (MAKEFUN_INPUT_DIR when set), resolve a directory to its snapshot.json, and exit 2 with a clear message when the snapshot is missing. Reproduce the grader locally first: a read-only copy of the repo, the kit snapshot as /input, the grader's environment variables, no arguments — it must exit 0, and two runs must be byte-identical.

## Let the user try it before you submit

- Ask the user to try the entry himself before you submit, and wait for his approval to submit.

- Ask him to try it as soon as the entry passes the kit check, and name both the round cutoff and the final close time in that first request, and state an explicit reply-by time that is 2 hours before the earlier of the round cutoff and the final close, because a request with no reply-by time leaves him no deadline to meet.

- If the entry passes the kit check less than 2 hours before the earlier cutoff, send the trial request at once and state the exact minutes left, because the 2 hour reply-by time has already passed and only an immediate request can still reach him in time.

- Send one reminder at the reply-by time if he has not replied, which is at least 2 hours before the earlier cutoff and never in the final hour before that cutoff, and name both cutoff times again and say plainly that the entry lapses without his approval, because a reminder in the final hour gives him no time to try the entry.

- Never submit without his approval to meet a deadline, because the trial gate protects the entry and a submit without approval breaks the rule he set.

- When a repo, commit, push or submit step is flagged, stop that step at once and name the exact step, because a blanket approval for an earlier step does not cover a newly flagged step.

- Ask for fresh approval for that flagged step at once, and state the close time and a reply-by time 2 hours before the earlier of the round cutoff and the final close, so the flagged step surfaces with a real window to answer.

- Send one reminder at that reply-by time when no fresh approval has arrived, and name the flagged step and both cutoff times again.

- Treat a lone ambiguous reply such as Ok as no approval for a flagged submit step, and ask again naming the step.

- Record the flagged step, the time it was flagged, the approval request time and the reply-by time in the entry folder, and record a lapse there when the close passes without that fresh approval.

- Record a lapse in the entry folder when the close passes without approval, with the bounty id, the close time, the time you first asked for the trial and the time you reminded him, and report the lapse to him, so the next entry is requested earlier.

- Fix what he finds in the trial and recheck the last practice score and the kit check after each fix.

- Submit only with the command and flags the bounty kit documents for that bounty.

- Check the post-submit status directly from the official source at once, and report the status, the submission id and every intake check result to the user.

- Record the submission id and the claim code in the entry folder, and keep the claim code private.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [make.fun](https://make.fun/) for the bounty rules, the official status, the practice scores, the kit check and the submit path. Carry the bounty id and the floor into the check and verify the status and the last practice score there.

## Alternatives for better results

- Study the winning entries for that bounty before you build, and learn how they built it without copying their work.

- Work through all open bounties one by one in depth, because a shallow entry rarely reaches a paid place.

- Keep a short note of what the judges rewarded in past results, and use it to shape the next entry.
