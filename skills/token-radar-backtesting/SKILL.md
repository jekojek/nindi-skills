---
name: token-radar-backtesting
description: Backtest a token radar / token screener honestly before trusting its scores — walk-forward validation, lookahead checks, overfitting control, and radar-specific metrics (precision@k, hit rate). Use when scoring, tuning, or judging any token radar, screener, or pick list; before submitting a radar entry; or when a backtest looks suspiciously good. Covers the method and the free data sources (GeckoTerminal OHLCV, DEX Screener, Birdeye).
---

# Token Radar Backtesting

## When to use
Before trusting, tuning, or submitting any token radar/screener score. A radar without a backtest is a guess. Use this whenever a score, weight change, or pick list needs proof.

## The core rule
**A score is only believed if it beats random on data it never saw.** Everything below serves that rule.

## 1. Walk-forward (never tune on the same data you judge on)
- Split history into consecutive windows: **optimise weights on a training window (e.g. 180 days), test on the next unseen window (e.g. 60 days), step forward, repeat.**
- The number that matters is the **chained out-of-sample result** across test folds.
- Cheap variant: **holdout** — cut off the newest 20–30% of data BEFORE building, don't peek; test once at the end. If the metric collapses there, the in-sample result was mostly fit.
- Retention = holdout metric ÷ in-sample metric. Low retention = overfit.
- Honest verdicts: robust / inconclusive / likely overfit. "Inconclusive" is not a pass.

## 2. Lookahead bias — the most common, most dangerous flaw
Lookahead = a decision at bar i uses data from **after** bar i closed. It hides in:
- Signals using the **still-forming candle's** close.
- Centered windows or statistics computed over the **whole** series (e.g. percentile normalisation using future data).
- Shifting a series backwards (`np.roll(close, -1)` and friends).

Fixes:
- Signals only from **closed candles**; fills at the next candle's price or later.
- **Lookahead test:** re-run the decision with data cut at the decision bar; if the decision changes, there is lookahead.
- For a radar: a token's score on day D may only use data **≤ D** (daily snapshots of price/volume/holders).

## 3. Overfitting — the more variants tried, the luckier the best looks
- Running 35 variants of one idea on one window and picking the best = part of its goodness is luck.
- **Deflated Sharpe ratio** (Bailey & López de Prado): probability the Sharpe beats what the best of N useless variants would reach by luck. **≥ 0.95 ok; < 0.95 caution; < 0.5 likely overfit.**
- **Count and report how many variants were tried** on overlapping data — that number is part of the report.
- Signs a backtest is lying: a small parameter change makes results jump/collapse; wins on one coin or one year only; a handful of trades drive most profit; you lost count of variants tried; great before fees, flat after fees.
- **Always charge real costs:** fees + slippage (+ funding for perps). A 1.6 profit factor can become 1.0–1.1 after costs.

## 4. Regime coverage — one bull run is not proof
- Data must cover **at least one sustained uptrend, one downtrend, and one sideways stretch**. A strategy tested only on a rising market mostly measures that rise.
- Match timeframe to the idea; watch for gaps and bad prints (one bad wick can trigger an impossible stop/fill).

## 5. Radar-specific metrics and protocol (adaptation, not a quote)
A radar is a **ranking**, not a trading strategy — no entries/exits. Use:
- **Precision@k** — of the top-k picks on day D, how many rose ≥ X% within horizon H days (e.g. top-10, X = +20%, H = 7 days).
- **Hit rate** — share of picks whose direction was right.
- **Median return of top-k vs median of the universe** — does the ranking beat random?
- **Spearman rank correlation** between score and forward return.

Protocol (write it down BEFORE running, don't change mid-way):
1. One score, one horizon H, one definition of "up" (X%), one token universe — written first.
2. Each day D: score from data ≤ D only (daily snapshots).
3. Evaluate return D → D+H from close prices (never intraday).
4. Walk-forward: train weights on W1, test on W2; shift, 3 folds.
5. Report precision@10 + median return per fold + random baseline. If precision@10 ≤ random baseline → change weights, don't add features.

Radar-specific traps:
- **Survivorship bias:** dead/rugged tokens vanish from APIs — the backtest universe looks better than reality. Record vanished tokens; don't silently drop them.
- **New tokens have no history:** restrict the universe to tokens aged ≥ H + W days, or report them separately.
- **Paid boost:** trending is partly paid boost — don't use trending as a feature without a penalty.
- **One bull week is not enough** — need windows across regimes.

## 6. Free data for radar backtests (verified Dec 2026)
- **GeckoTerminal OHLCV (keyless, free):** `GET https://api.geckoterminal.com/api/v2/networks/{network}/pools/{pool_address}/ohlcv/{timeframe}` — `day`/`hour`/`minute`, max **1,000 candles per call**, paginate backwards with `before_timestamp`, rows `[timestamp, open, high, low, close, volume]`. Token-OHLCV endpoint uses the most liquid pool. Keyless rate limit **~10–30 calls/min** (sources differ — read the current number from official docs; responses cached 1 min). Free-tier history depth is bounded — **persist everything pulled**.
- **DEX Screener (keyless, 300 req/min):** daily price/volume/pool snapshots — for scoring, not long history. Note: the `/tokens/v1/...` endpoint that looks right returns only 1 pool without error; use `/token-pairs/v1/{chain}/{token}`.
- **Birdeye (free 30k CU, 1 req/s):** deepest holder/security data.
- Pull OHLCV daily per pool once, save locally (JSON), backtest from the file — never call the API inside a tuning loop (saves quota + reproducible).

## Sources
- Full study note: `~/workspace/riset/catatan-backtesting-token-radar.md`
- https://optalgo.com/en/guides/backtest-overfitting
- https://www.spera.bot/blog/how-to-backtest-a-crypto-trading-strategy
- https://donperro.io/blog/backtesting-crypto-bot-2026-vectorbt-walk-forward-overfitting
- https://pruviq.com/blog/why-backtesting-alone-isnt-enough/
- Related: `~/workspace/custom-skills/token-radar-screening/SKILL.md`
