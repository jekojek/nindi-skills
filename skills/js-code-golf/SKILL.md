---
name: js-code-golf
description: Shrink JavaScript to the fewest bytes for size-scored bounties (make.fun token-radar, Vibration Trend, any byte-counted entry) without changing behavior. Use when an entry is scored by code size, when a practice score is limited by bytes, or when minifying a submission. Covers the verified workflow (readable first, hand-golf, esbuild --minify, re-test), the technique catalog (numbers, conditionals, strings, arrays, functions, destructuring traps), and the rules that must never be broken (determinism, no eval, keep a readable source for review).
---

# JS Code Golf — smallest correct code wins

## When to use
An entry is scored by **byte size** (token-radar-01, Vibration Trend Classification, any make.fun bounty where size is the metric), or a submission needs to fit a byte budget. Do NOT use these techniques in normal code — they trade readability for bytes, and only make sense where bytes are the score.

## Verified workflow (VM, 7 Dec 2026)

1. **Write the correct, readable version first.** Test it.
2. **Hand-golf** (helpers, ternaries, arrays, `1eN`, `|0`) — see catalog below.
3. **`esbuild --minify`** as the final pass; measure with `wc -c`.
4. **Re-test the minified output against the readable version** on identical cases. The minifier is safe; hand-golf is not.
5. Keep BOTH files: readable source (for Ninda review) + minified (for submit). Never submit code you cannot explain line by line.

Verified numbers on a mini token-radar scorer: naive 602 B → esbuild-only 266 B (−56%) → hand-golf + esbuild **116 B (−81%)**. Lab: `/tmp/golf-lab/` (esbuild 0.28.2 installed locally there).

## Technique catalog

### Numbers
- `Math.floor(x)` → `x|0` (only |x| < 2^31); `Math.ceil(x)` → `-~x`; `x+1` → `-~x`; `x-1` → `~-x`.
- `100000` → `1e5`; `1000000` → `1e6`; `0.5` → `.5`; `true`/`false` → `!0`/`!1`.
- `parseInt(x)` → `+x` when the format is safe.

### Conditionals & control
- `if(a)b()` → `a&&b()`; `if(a)b();else c()` → `a?b():c()`; chained ternaries replace if/else-if.
- `for(i=0;i<n;i++)` → `for(i=n;i--;)` when reverse order is fine; `while` often beats `for` when init already exists.
- `switch` almost always loses to an object lookup `{a:1,b:2}[k]` or chained ternaries.

### Strings & arrays
- `''+x` / `x+''` to stringify; `` `${a}${b}` `` vs concat — measure per case.
- `.join('')` on a mapped array often beats a string-building loop.
- `s.split('')` → `[...s]`; regex literal `/.../` beats `new RegExp`.
- Repeated strings → `.repeat()`; tables → formulas; constants → expressions.

### Functions & arguments
- Arrow functions always: `x=>...` with implicit return (no `{}`).
- One-letter positional args in alphabetical order (`a,b,c,d,e`).
- Argument-presence check: `1 in arguments` instead of `arguments.length>1`.
- Unused parameters double as free local variables: `f=(a,b=a*2)=>...`.
- IIFE `(a=>...)(x)` for one-shot scope.

### Objects & properties
- A property accessed 2+ times → store in a 1-letter variable first.
- Long built-in method names (`.charCodeAt`, `.toLowerCase`) cannot be renamed by a minifier — extract them into a helper once: `c=s=>s.charCodeAt(i)`.
- `o['k']` → `o.k` when the key is a valid identifier.

### The destructuring trap (caught by testing, 7 Dec 2026)
- Object destructuring with renames (`{liquidity:l}`) is EXPENSIVE. Array destructuring `[l,m,v,h]` is cheap.
- **Shape your own data as arrays** when you control the input format (token-radar internal representation). A wrong destructure fails silently — `undefined` everywhere, wrong score, no error.

## Rules that must never be broken
- **Never copy someone else's golfed code** into an entry. Learn the method, write your own. (Bos's rule: never copy code.)
- **Never sacrifice determinism for bytes.** No unseeded `Math.random`, no `Date.now`, no execution-order-dependent behavior — make.fun judges in a closed sandbox with no manual input; a non-deterministic entry fails validity checks.
- **Never use `eval`, `Function`, or `with`** to save bytes — likely rejected by the sandbox/judge and impossible to review.
- Check the bounty kit first: some kits restrict what the entry may do. The kit wins over any golf trick.
- Minifier as baseline: write clean → minify → read the minified output → improve the source. Don't start by writing tangled code.

## Sources
- Full study note: `~/workspace/riset/catatan-code-golf-js-bounty-ukuran.md`
- https://gist.githubusercontent.com/gingerchew/994cdb4f35ff0e2def308a6f49235695/raw/81d9033700a730efceb7e17abf29a6364430b48a/tips-for-golfing-in-javascript.md (140byt.es technique catalog)
- https://samthor.au/2022/code-golf-csv/ (minifier as baseline; helpers for long method names)
- https://getbutterfly.com/code-golfing-tips-tricks-how-to-minify-your-javascript-code/
- https://remmie.nl/codegolf.html
