---
name: wordle-solver-entropy
description: Build an entropy-based solver for Wordle-like guessing games (5-letter words, Mastermind-style feedback). Use when a bounty or game needs a bot that guesses a hidden word in as few rounds as possible, or any guessing game where each move returns a partition pattern. Covers Shannon entropy, expected-remaining minimization, minimax, opener selection, and the duplicate-letter feedback rule.
---

# Wordle Solver — Entropy Method

## When to use
A game where a hidden word (or code) must be guessed in few rounds and each guess returns a feedback pattern (e.g. green/yellow/gray per position). The goal is to minimize the **average number of guesses**, not just to eventually be right. Reusable for any make.fun word-game bounty.

## Core theory (verified)
- One guess returns a pattern over 3^5 = 243 possibilities; only 238 can actually occur (4 green + 1 yellow is impossible). Max information per guess ≈ log2(238) ≈ 7.89 bits.
- Starting uncertainty for the original Wordle answer list (2,315 words) ≈ log2(2315) ≈ 11.18 bits.
- Best guess = the one that **maximizes expected entropy reduction** (Shannon entropy H = −Σ p·log2 p over the pattern distribution), NOT the most likely answer.
- Known results: exhaustive optimal play averages ~3.42 guesses starting with SALET (3Blue1Brown, 2022). A greedy one-step entropy strategy (Binghamton Univ., 2026) with opener TARES (~6.23 bits) solves >99% of puzzles vs ~90% for letter-frequency play. Openers near the top: SALET, TARES, CRANE, SLATE, TRACE — exact order depends on the word list and method. Vowel-heavy openers like AUDIO (~4.87 bits) are worse.
- **The optimal opener depends on the bounty word list.** Always simulate openers against the actual list; never reuse an opener blindly.

## Algorithm (method — write your own code)
1. Keep the list of still-possible answers (start: all solution words).
2. For every allowed guess (including words that cannot be the answer — non-solutions often carry more information):
   a. Simulate the guess against **every** candidate; compute the feedback pattern for each pair.
   b. Group candidates by pattern; record group sizes.
   c. Score the guess (pick one objective per the bounty criteria):
      - **Entropy**: H = −Σ (n_i/N)·log2(n_i/N) — best average information.
      - **Expected remaining**: Σ n_i²/N — minimizes average candidates left; cheaper (no log), near-equivalent for large pools.
      - **Minimax**: minimize the largest group — best when the bounty punishes worst-case failure.
3. Play the best guess. On receiving the pattern, discard all candidates inconsistent with it.
4. Repeat until one candidate remains, then guess it.

## Implementation optimizations
- Precompute the pattern matrix (guess × answer) once as base-3 integers (0–242); later rounds become lookups.
- Early rounds: only evaluate guesses with all-distinct letters; duplicate-letter guesses are almost never optimal as openers.
- When few candidates remain (< ~20), switch objective from "information" to "winning": pick the most likely answer or the word that best splits the remainder.
- **Duplicate-letter feedback rule (most common bug):** greens first, then yellows only for letters still unmatched. Test with duplicate-letter cases (e.g. answer APPLE, guess PAPER).

## Practical notes from our Stump the Bot entry (4 Dec 2026)
- Used expected-remaining minimization with opener RATES. RATES is reasonable but below SALET/TARES in the literature — compare openers by simulation on the bounty list next time.
- Game structure matters: 6 rounds, stump points per round — average guesses is the metric that counts, which is why entropy/expectation beats "guess the likeliest word".
- Bundle lesson: keep the submitted session transcript under the kit's 128 MiB cap (trimmed copy: header + opening + window); see that entry's BUILD-NOTE.md.

## Sources
- https://dinogame.gg/blog/information-theory-of-wordle/
- https://nemit0.github.io/en/posts/solving_wordle_with_information_theory
- https://www.zmescience.com/science/news-science/scientists-find-best-wordle-openers-and-a-winning-strategy-that-doesnt-involve-spamming-vowels/
- Full study note: `~/workspace/riset/catatan-solver-word-game-entropi.md`
