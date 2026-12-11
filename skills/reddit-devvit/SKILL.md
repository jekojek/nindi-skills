---
name: reddit-devvit
description: Port a finished web game to Reddit with Devvit Web, or build a new Reddit game/app. Use when porting a game to Reddit (e.g. make.fun "Best Ported" bounties), building a Reddit game, leaderboard, daily game, mod tool, or community app; or when evaluating the Reddit Developer Fund. Covers Devvit Web (@devvit/web) only — Blocks is dead — the React + Hono + Redis stack, playtest/publish flow, and proven production patterns.
---

# Reddit Devvit — Porting Games to Reddit

## When to use
A game needs to run inside a Reddit post (porting bounty, Developer Fund, community game), or a Reddit app/mod tool is needed. Replaces any Blocks-based knowledge: **Blocks is dead, use `@devvit/web` only.**

## What Devvit is
Reddit's developer platform: apps/games run **inside a Reddit post** (webview/iframe). Reddit hosts everything free — frontend, server, Redis database. Users never leave Reddit. No server cost, no cloud deploy.

## Stack (verified Dec 2026)
- **Devvit Web (`@devvit/web`) ONLY for new apps.** Blocks (`@devvit/public-api`) removed in v0.13.0 (May 2026); support ends 30 Jun 2026.
- Recommended: **React 19 + Tailwind CSS 4 + Hono + Redis + `@devvit/web`**. Official template: `reddit/devvit-template-react` (React + Vite + Hono + TypeScript).
- Game engines proven on Devvit: **Phaser** (2D, Pixelary), **Three.js** (3D), **Unity WebGL** (Blokkit, Avatar Arena). PixiJS 8 + React 19 template also exists.
- App name in `devvit.json`: 3–20 chars, `^[a-z][a-z0-9-]*$`.
- Redis is stored **per installation = per subreddit**. No login to build — server knows post + player.
- A post has two views: **splash/preview** in the feed + **expanded game** on tap.

## Workflow
1. `npm install -g @devvit/cli` — needs **Node.js v22+** (24.18.0+ per current tutorials; VM has v24.22.1 ✓).
2. `devvit init` — browser OAuth; needs a **Reddit account** + accept developer terms at developers.reddit.com.
3. `npm run dev` — playtest; Reddit auto-creates a **private test subreddit**. URL: `reddit.com/r/<app>_dev/?playtest=<app>`.
4. `devvit upload` → `devvit publish` — publish submits to **Reddit review**; after approval, mods can install.
5. **Golden rule:** after every upload, open `developers.reddit.com/apps/<name>` and click **"Update"** under "My Installations", or the test subreddit runs the old version.

## Porting pattern (game already built for the web)
- Keep the game code as-is in the webview (HTML/JS/canvas, or React). Replace storage/score calls with `fetch` to your own `/api/...` routes.
- Server: thin Hono routes (`/api/init`, `/api/score`, `/api/leaderboard`) backed by Redis.
- Leaderboard: Redis sorted set — `redis.zAdd("highscores", { member, score })`, `redis.zRange(..., { by: "rank" })`.
- Splash screen in the feed + game entrypoint opened expanded.
- Effort estimate (estimate, not fact): a finished, tested web game ports in **1–2 focused work days**.

## Proven patterns (from 40+ production apps)
- **Realtime:** HTTP polling every 3s with Redis sorted sets (official Community Chats app), or Devvit Realtime pub/sub (`realtime.send()` / `connectRealtime()`).
- **Scheduler:** CRON only — one-shot jobs don't run in inline mode.
- **Mobile forms:** inline webviews **cannot scroll internally** on the Reddit mobile app — split forms into steps, max 2 fields per step, floating scroll arrows as backup.
- **Events:** one `document.body` listener + `data-action` attributes; never mix direct listeners (silent double-fires). Per-instance locks for rapid clicks.
- **Cache the modlist** in Redis as comma-separated string; don't call `getModerators()` per comment trigger.
- **Fail-open:** if Redis is down, let content through instead of blocking everyone.

## Rules and money
- **Devvit rule:** an app must not link to or promote versions of itself on other platforms.
- **Reddit Developer Fund:** up to **$167,000 per app** based on engagement (usage, retention, community impact) — paid after the app is live and gains traction, not a contest prize.
- Known successes: Hot and Cold (50,000+ players), Pixelary, Blokkit.
- Cost: **$0** (hosting + Redis from Reddit). Only cost is time.

## Risks before committing to a porting bounty
- **Reddit review time is unverified** — publish → review → approval duration is out of our control; dangerous if a bounty requires the game live before a deadline.
- **Read the bounty kit first** — exact "ported" definition, whether live-on-Reddit is required, how it's judged.
- **Needs a Reddit account** + developer-terms acceptance (browser/OAuth step may need the user's laptop).
- Official docs move fast — re-check https://developers.reddit.com/docs at execution time.

## Sources
- Full study note: `~/workspace/riset/catatan-reddit-devvit-porting-game.md`
- https://darelphilipo.github.io/devvit-for-noobs/ (40+ repos analyzed)
- https://translate.truemarch.com/developers/docs/reddit (Kharma → Devvit porting tutorial)
- https://dev.to/daisyauma/build-a-daily-game-for-reddit-with-devvit-react-and-redis-4cki
