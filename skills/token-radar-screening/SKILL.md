---
name: token-radar-screening
description: Screen many tokens fast for a token radar (make.fun token-radar bounties) using free on-chain data APIs. Use when building or iterating a token radar, ranking new pairs, or shortlisting tokens for deeper tokenomics analysis. Covers DEX Screener's free API (correct endpoints + rate limits), Birdeye/GeckoTerminal/DEXTools roles, screening metrics, paid-boost distortion, and a scoring framework with backtesting.
---

# Token Radar Screening

## When to use
A token radar must rank many newly launched tokens (e.g. make.fun token-radar bounties). This skill screens **broad and fast**; use the `tokenomist-*` skills afterwards to deep-dive one token (overview, unlocks, emissions, fundraising, allocation).

## Core rule
**Never trust a trending list as-is.** Trending on most screeners is partly shaped by paid placement. A good radar scores from raw on-chain data, and treats "currently boosted" as a feature with a penalty — not a recommendation.

## Free data sources (verified Dec 2026)

| Tool | Best for | Free API | Notes |
|---|---|---|---|
| **DEX Screener** | Finding new pairs, multi-chain | **Yes, keyless.** Pair/search 300 req/min; profile/boost 60 req/min | Every pool with ≥1 tx is indexed automatically |
| **GeckoTerminal** | Widest chain coverage | **Yes, keyless** (paid from $35/mo) | 224 chains; only verified tokens in trending cards |
| **Birdeye** | Holders, security, wallet PnL (Solana-first) | **Limited free: 30,000 compute units, 1 req/sec**; paid from $39/mo | Deepest holder + security data |
| **DEXTools** | Token safety score (DEXTScore 0–99) | Free tier; API from $9 | Score from 4 parts: information, holders, pool, transactions |
| **DefiLlama** | TVL, fees, DEX volume | Free | 400+ chains; free listing via GitHub |
| **Bubblemaps** | Are top holders linked to each other? | Check access when used | Mandatory complement: a holder map, not just a concentration number |

## DEX Screener endpoints — use exactly these
Verified against the live API (Pipeworx, 8 Sep 2026). Two obvious-looking routes are wrong:
- Single pair: `/latest/dex/pairs/{chain}/{pair}`
- **All pairs for a token: `/token-pairs/v1/{chain}/{token}`** — NOT `/tokens/v1/{chain}/{token}`. The wrong one returns HTTP 200 with a SINGLE pool (WETH: 1 vs 30) — 97% of data lost silently.
- Search pairs: `/latest/dex/search?q=`
- Newest token profiles: `/token-profiles/latest/v1` (bare array)
- Currently boosted tokens: `/token-boosts/latest/v1` (bare array)
- "Not indexed" is signalled by **HTTP 200 + empty list** (`[]`) — handle as "no data yet", not as a fetch failure.

## Screening metrics (priority order)
1. **Liquidity vs market cap** — thin liquidity + large market cap = easily manipulated. Compare liquidity across the token's pairs; the biggest pair is the price reference.
2. **24h volume + tx counts (5m / 1h / 6h / 24h)** — volume up but tx count flat = a few big wallets, not adoption.
3. **Holder concentration** — % of supply held by the top 10 holders (Birdeye), then **confirm holder linkage on Bubblemaps** (10 wallets can be one person).
4. **Mint & freeze authority (Solana)** — still active = dev can mint new tokens / freeze; check Birdeye security summary or a Solana token scanner.
5. **Pair age + early tx pattern** — a minutes-old pair with exploding volume = pump pattern; compare against healthy pairs of the same age.
6. **DEXTScore** — 0–99 from information + holders + pool + transactions; use as an initial filter, not a verdict.
7. **Paid-boost flag** — DEX Screener Boost $99–$3,999, Token Info $299; DEXTools NITRO $199–$3,999; GeckoTerminal Fast Pass $199. Penalise, don't disqualify.

## Scoring framework (method — write your own code)
1. Take candidates from DEX Screener new-pairs + GeckoTerminal — NOT from paid trending.
2. For each candidate pull: liquidity, 24h volume, tx counts per window, pair age, holder count + concentration (Birdeye only for candidates that pass the first filter — free tier is 1 req/sec).
3. Normalise each metric to the same scale (percentile within that day's batch — never absolute thresholds, the market changes daily).
4. Final score = weighted combination; apply **explicit penalties** for: active mint/freeze authority, extreme holder concentration, very low liquidity, and "currently boosted" status.
5. **Backtest everything:** store raw metrics + score + date per token, then check whether high-scored tokens actually performed better 7/30 days later. Without backtesting, a radar is a guess.
6. Respect rate limits: DEX Screener 300 req/min is generous for a daily batch; Birdeye free needs request queuing.

## Practical notes from our entries
- Radar-7 (token-radar-01) fell to rank 789 on 5 Dec 2026 (dev rate 0.94372). Before Radar-9 is submitted when quota opens, apply this framework to its candidate list: DEX Screener filter → Birdeye holder check → boost penalty. Measure whether Radar-9 ranks better than Radar-7.
- This is a research/radar tool, NOT buying advice. Never present a radar score as a guarantee that a price will rise.

## Sources
- Full study note: `~/workspace/riset/catatan-screening-token-radar.md`
- https://flexe.io/blog/dex-screener-tools/
- https://www.pipeworx.io/docs/reference/dexscreener/
