---
name: cardano-devx
description: Enter Cardano DevX money opportunities (bounty program up to $50,000 and hackathon) and build on Cardano with Aiken + Mesh SDK. Use when evaluating or joining a Cardano bounty, hackathon, or grant; when writing a first Cardano smart contract; or when choosing Cardano tooling. Covers the DevX bounty rules (GitHoney, Start Confirmation, KYC), the DevX hackathon format, the eUTXO model, Aiken hello-world flow, and Mesh SDK basics.
---

# Cardano DevX

## When to use
A Cardano bounty, hackathon, or grant is open (or being evaluated as the next money lane), or a task needs a first Cardano smart contract / dApp. Replaces SLAY HACKS as the Cardano focus (dropped 5 Dec 2026).

## Money lanes (verified Dec 2026)

### DevX Bounty Program — up to $50,000 total
- Sponsor IOG Singapore; operators Always True + Delta Lab. Period: **Nov 2026 – Feb 2027**.
- Bounties are posted on **GitHoney**, each tied to a GitHub issue in a Cardano open-source repo, with deliverable, scope, completion criteria, and reward in USD, paid in **ADA or USDCx**.
- Bounty board: https://github.com/orgs/alwaystrueio/projects/3 — Rules: https://alwaystrue.io/terms-bounties
- **Mandatory flow — never skip a step, unpaid work is not paid:**
  1. Read the scope + completion criteria on the GitHub issue.
  2. Register interest through the channel in the listing; confirm willingness to complete KYC.
  3. **Wait for written Start Confirmation from Always True BEFORE starting any paid work.**
  4. Submit the deliverable; independent technical review + authorised merge required.
  5. Complete identity + wallet verification. **Not completed within 30 days of the acceptance notice = reward forfeited.**
- Eligibility: 18+. NOT eligible: Singapore residents/citizens, sanctioned jurisdictions/wallets, staff of IOG / Always True / Delta Lab. Questions: <email>.
- Delta Lab designs bounty briefs and maintains Mesh, Whisky, Vodka — Delta Lab staff cannot receive bounty awards for those tools.

### DevX Hackathon — $20,000 prize pool
- Organisers: Always True + Input Output. Fully online, individual or team.
- **Starts 10 Dec 2026; submission deadline 13 Dec 2026 18:00 UTC (14 Dec 01:00 WIB).**
- Prizes: 1st $10,000, 2nd $6,000, 3rd $4,000; winning team also gets support towards a production-ready product.
- **Limited to 50 participants, every application reviewed.** Prior Cardano experience NOT required, but solid web/smart-contract experience expected. Previous winners of a Cardano-focused hackathon are excluded.
- Tooling: `cardano-init` + `ContractsLibrary`; full project revealed at kickoff. Each team member registers separately; one member does a recorded interview. Registration via Luma (see official page alwaystrue.io).

## The eUTXO model (the one fact that governs everything)
- Cardano is NOT account-based. A smart contract is a **validator**: a pure function `validator(datum, redeemer, context) -> Bool` answering one question — may this transaction proceed?
- A validator cannot send funds, call another contract, read external state, generate randomness, or loop without bound.
- **Datum** = state attached to the UTXO when funds are locked (configuration). **Redeemer** = spender-supplied argument (action/witness). **Context** = the whole transaction (inputs, outputs, minted value, signatories, validity interval).
- All Cardano smart-contract languages compile to **UPLC** bytecode. Language choice = ergonomics, not capability.
- Off-chain code is the lawyer drafting the agreement; the on-chain validator is the judge checking compliance.

## Aiken — first smart contract (method, write your own code)
- Purpose-built language + toolchain (compiler, formatter, test runner, language server in one binary). Syntax like Rust/Elm/Gleam. Recommended for new projects with no Haskell commitment.
- Install (Linux): `curl -sSfL https://install.aiken-lang.org | bash` then `aikup`; or `cargo install aiken`. Verify: `aiken -V`.
- **VERIFIED in VM 6 Dec 2026: Aiken v1.1.24 works.** `aikup` FAILS in this VM (proxy → `client error (Connect)... InvalidContentType`); working path: download the release tarball directly from GitHub (`aiken-x86_64-unknown-linux-musl.tar.gz` v1.1.24) + verify SHA-256. Binary lives at `~/workspace/riset/aiken-hello/aiken-x86_64-unknown-linux-musl/aiken`.
- **VERIFIED vesting + minting policy (8 Dec 2026):** project `~/workspace/riset/aiken_vesting/` — Aiken v1.1.24, Plutus v3, stdlib v4.0.0 only (no vodka dependency). `aiken check` **12 tests pass, 0 errors, 0 warnings**; `aiken build` → `plutus.json`. Full note: `~/workspace/riset/catatan-aiken-vesting-minting-policy.md`.
  - **Vesting** (`validators/vesting.ak`): datum `{ lock_until: Int (POSIX ms), owner, beneficiary }`, redeemer `Claim | Reclaim`. `Claim` = beneficiary signs AND `validity_range |> interval.is_entirely_after(lock_until)`; `Reclaim` = owner signs anytime. Hash `0479a62e…`, 436 bytes. 6 tests incl. exact-deadline boundary (claim AT `lock_until` FAILS — `interval.after(t)` lower bound is inclusive, so `is_entirely_after(after(t), t) == False`).
  - **Minting policy** (`validators/token_policy.ak`): parameterised `(owner, token_name)` — script hash = policy ID; apply params at deploy with `aiken blueprint apply`. `Mint` = owner signs AND exactly 1 unit of `token_name` AND no other token name under this policy in the same tx (`dict.size(assets.tokens(tx.mint, policy_id)) == 1` — blocks the "other-token-name" trap). `Burn` = exactly −1, anyone may burn. Hash `2b44dc60…`, 478 bytes. 6 tests incl. wrong-name and wrong-quantity mint.
  - **Time rule:** validators cannot read "now"; they reason only about `validity_range`. Off-chain must set `validFrom` slightly AFTER the deadline (e.g. `max(unlock + 1s, now + 5s)`), never exactly at it.
  - **Stdlib-only equivalents of vodka helpers:** `key_signed` = `list.has(tx.extra_signatories, key)`; `valid_after` = `validity_range |> interval.is_entirely_after(t)`; mint checks = `assets.tokens` + `assets.quantity_of` + `dict.size`.
  - **TRAP — calling a parameterised validator's handler in tests:** `token_policy(owner, name).mint(...)` FAILS (`unknown variable`). Correct: `token_policy.mint(owner, name, redeemer, policy_id, tx)` — validator params become the handler's FIRST arguments (`{validator}.{handler}` syntax, official docs "Calling handlers").
  - **Not one-shot:** this policy lets the owner mint again in another tx. For a true once-only NFT, parameterise by an `OutputReference` UTXO and require that UTXO to be spent (gift_card pattern). Change `quantity == 1` to `quantity > 0` for an open owner-mint policy.
  - **Still BLOCKED (not done):** on-chain lock/claim/mint on testnet — needs faucet tADA + provider (Blockfrost/Koios) + hackathon network (Preview vs Preprod, announced at kickoff 10 Dec) + bos's wallet/registration decision.
- **stdlib v4.0.0 differs from the online tutorials — use these imports, not the tutorial's:**
  - `aiken/hash` → `aiken/crypto.{Blake2b_224, Hash, VerificationKey}`; `aiken/list` → `aiken/collection/list`; `aiken/transaction` → `cardano/transaction.{OutputReference, Transaction}`.
  - The `spend` handler receives a **`Transaction` directly** (`self.extra_signatories`), not a ScriptContext.
  - Datum/Redeemer types must be **`pub type`** (validator is public).
  - Record update puts the spread **first**: `Transaction { ..transaction.placeholder, extra_signatories: [owner] }`; `transaction.placeholder` needs both `use cardano/transaction.{...}` and `use cardano/transaction`.
- Flow: `aiken new <name>` → write validator in `validators/*.ak` → `aiken check` → `aiken build` → **`plutus.json`** (CIP-0057 blueprint: on-chain code + validator hash + datum/redeemer schema).
- Hello-world pattern (official tutorial): datum holds the owner's verification-key hash; redeemer must be the message `"Hello, World!"` (UTF-8 ByteArray); validator passes only if the message is right AND the tx is signed by the owner (`list.has(self.extra_signatories, datum.owner)`).
- Validators are predicates — test them by feeding datum/redeemer/context and checking the Bool. Common beginner mistakes: wrong datum/redeemer modelling, forgetting the min-ADA per UTxO.
- Testnet: use the **Preview** network + Cardano faucet (free test ADA). Template with Mesh + Next.js + TypeScript: https://github.com/MeshJS/aiken-next-ts-template
- Tutorials: https://aiken-lang.org/example--hello-world/basics ; cardano-cli end-to-end: https://aiken-lang.org/example--hello-world/end-to-end/cardano-cli

## Mesh SDK — the TypeScript toolkit
- Free, open-source toolkit for wallets, dApps, payments, exchanges in a few lines of code.
- Adoption (Dec 2026 treasury proposal): 311,234 downloads of the main package Jan–7 Nov 2026 (2.4× YoY); 889 GitHub projects depend on it, including Aiken, the Cardano Foundation developer portal, Intersect's Constitutional Committee toolkit, Masumi, NMKR, Socious, SwapKit.
- 2026 features: full on-chain governance, ADA payments for websites/APIs (x402), new data providers, fast local smart-contract testing with Scalus. Ships tools that teach AI assistants to use Mesh correctly — equip Ninda with those before coding.
- Docs: https://MeshJS.dev/guides/aiken

### Mesh — VERIFIED in VM 7 Dec 2026 (offline practice)
- `@meshsdk/core` **2.0.1** + `@meshsdk/wallet` installed in `/tmp/mesh-lab` (Node v24.22.1). Script `/tmp/mesh-lab/mesh-hello.mjs`.
- `MeshWallet.brew()` → 24-word mnemonic: OK. `new MeshWallet({ networkId: 0, key: { type: "mnemonic", words } })` → `getChangeAddress()` → `addr_test1...`: OK, no network needed.
- **Aiken→Mesh bridge VERIFIED:** our hello-world `plutus.json` (`~/workspace/riset/hello_world/`) loaded → `applyParamsToScript(compiledCode, [])` → `resolvePlutusScriptAddress(script, 0)` → script testnet address `addr_test1wpscvtvh92ve2qg3qyxfe6xpvajav2z4edhpesdch3k52pgwflxk8`: OK. The validator built 6 Dec is ready for on-chain testing via Mesh.
- NOT yet verified (needs network + bos decision): sending a real tx (needs faucet test ADA + Blockfrost/Koios provider), browser-wallet interaction.

### Mesh — core patterns (from official Mesh docs)
- **Provider** = chain read/write bridge: `BlockfrostProvider` (API key; free path via Demeter — console.demeter.run, add a Blockfrost port for the network) or Koios (keyless, tighter rate limits). Used as both `fetcher` and `submitter`.
- **Network ID:** `0` = testnet (Preprod/Preview), `1` = mainnet. Testnet addresses start `addr_test`. **An address from one network is invalid on another.**
- **Preview vs Preprod:** the official Mesh course uses **Preprod**; the DevX hackathon network is unknown until kickoff 10 Dec — check there, never assume. Faucet: https://docs.cardano.org/cardano-testnets/tools/faucet/ (~1,000 tADA per request on Preview).
- **Send lovelace:** `new TxBuilder({ network: "preprod", provider })` → `builder.build(output({ address, value: { lovelace: 1_500_000n } }), { payer: wallet })` → `built.sign()` → `built.submit()` → verify tx hash on preprod.cardanoscan.io (confirmation ~20–60 s). `build()` auto-selects payer UTXOs, computes fees, returns change. 1 ADA = 1,000,000 lovelace.
- **Lock at an Aiken script:** load `plutus.json` → `applyParamsToScript(blueprint.validators[0].compiledCode, [])` → `PlutusScript { code, version: "V3" }` → `resolvePlutusScriptAddress(script, 0)`. Datum MUST match the Aiken Datum type: constructor index = order in Aiken (single-constructor type → `alternative: 0`, `fields: [hash]`). Use `resolvePaymentKeyHash(address)` for the owner hash. Datum inline (`{ type: "inline", data }`) is easier to debug than hash.
- **Redeem:** `spend.plutus({ utxo: scriptUtxo, script, redeemer: { data } })` + `guard.pubKey({ address })` when the validator checks signers. Mesh auto-adds **collateral** (ADA forfeitable if the script fails) — don't set it manually unless needed. Redeemer can be a function of the final tx: `(tx) => mConStr0([tx.self, tx.output("payout")])`.
- **Browser wallet (dApp):** `@meshsdk/react` — `<CardanoWallet />` connect button + `useWallet()` hook. Templates: `npx meshjs my-aiken-app`; Aiken+Next.js template: https://github.com/MeshJS/aiken-next-ts-template (copy `plutus.json` to `src/data/plutus.json`).
- Full study note: `~/workspace/riset/catatan-mesh-sdk-cardano.md` (patterns, checklist, blockers).

## Ecosystem context (don't misread the map)
- Project Catalyst paused/rebooted mid-2025; proposals capped at ₳100,000 — too small for SDK maintenance, which is why Mesh went the treasury-withdrawal route (₳600,000 requested for 2026).
- DevX research mapped 269 projects in 12 categories; scoring weights: 2025 developer survey 60%, inter-project links 30%, GitHub stars 10%.
- **Dijkstra hard fork targeted mainnet Q1 2027**; `cardano-js-sdk` is planned for deprecation at the Dijkstra boundary — do not build on it.
- "Cardano Bounties" (gimbalabs) is still a waitlist, not operational.

## Hackathon DevX 10–13 Des 2026 — kriteria juri & strategi (dipelajari 9 Des 2026)

- **Jadwal:** Hacking 10 Des 12:00 UTC → 13 Des 18:00 UTC; Business Phase 14–15 Des (pitch profitabilitas); pemenang dihubungi ≤20 Des 18:00 UTC; verifikasi + klaim ≤28 Des 12:00 UTC.
- **Hadiah:** $10.000 / $6.000 / $4.000 (bayar ADA/stablecoin pilihan IOG) + bounty $5.000 Cardano Foundation untuk tim terpilih menuju produksi.
- **5 kriteria juri (hanya fungsionalitas BARU yang dinilai):** (1) Technical execution, (2) Innovation + real-world applicability, (3) Completion, (4) Security, (5) Tools — `cardano-init` + `ContractsLibrary` dipakai dengan benar.
- **Syarat repo yang menggugurkan:** publik sejak awal, dibuat SETELAH 12:00 UTC 10 Des; commit pertama HARUS hasil generate `cardano-init` (v0.6.1 terverifikasi di npm); `just build` + `just test` lolos; validator deploy ke **preprod**, alamat script + policy ID di README; frontend jalan di preprod satu perintah + `.env.example` + terima provider key dari yang menjalankan (Blockfrost/Koios). Final form: URL repo + SHA commit final — hanya commit itu yang dinilai.
- **Kickoff form 10 Des 12:00–23:59 UTC** (nama tim, nama+email tiap anggota, URL repo). Jangan tulis kode sebelum 12:00 UTC — proyek yang dimulai sebelum lomba tidak diterima.
- **Strategi dari posisi kita:** proyek paling realistis = token vesting / launch + escrow pembayaran (validator vesting sudah teruji 8 Des: 12 test lolos — pola boleh dipakai ulang, kode harus ditulis baru di repo lomba). Hindari DEX/AMM dan lending (terlalu kompleks untuk 78 jam + paling gampang gagal Security/Completion).
- **Blocker jam pertama kickoff:** faucet tADA + provider key Blockfrost/Koios untuk deploy preprod; `cardano-init` belum pernah dicoba — kalau scaffold gagal >2 jam, potong scope ke validator + CLI Mesh.
- **TERHALANG keputusan bos:** pendaftaran Luma kabarnya ditutup 9 Des — kalau belum daftar kemungkinan sudah tidak bisa ikut; KYC + dompet Cardano + waktu 3 hari penuh butuh bos. Jalur cadangan: bounty DevX $50.000 sampai Feb 2027 (wajib Start Confirmation tertulis).
- Catatan lengkap: `~/workspace/riset/catatan-cardano-devx-hackathon-strategi.md`

## Practical checklist before entering
- [ ] Bounty: read the GitHub issue, register interest, WAIT for Start Confirmation.
- [ ] Hackathon: decide + register before kickoff (50 seats, reviewed); one member must do the recorded interview.
- [ ] KYC + a Cardano wallet for payout (ADA/USDCx) — needs the user's identity/wallet decision.
- [x] Practice first: Aiken hello-world builds + tests pass locally — DONE 6 Dec 2026 in VM (see note above).
- [x] Vesting + minting policy practice: 12 tests pass, both validators build — DONE 8 Dec 2026 in VM (`~/workspace/riset/aiken_vesting/`, note above). Still to do: real testnet lock/claim/mint (faucet + provider + hackathon network at kickoff 10 Dec).
- [x] Mesh practice: wallet brew + testnet address + script address from our plutus.json — DONE 7 Dec 2026 offline in VM (see Mesh section). Still to do: real testnet tx (faucet + provider) and lock/redeem end-to-end.
- [ ] Never start paid bounty work without Start Confirmation; never share identity documents publicly.

## Sources
- Full study note: `~/workspace/riset/catatan-cardano-devx-bounty-hackathon.md`
- https://forum.cardano.org/t/cardano-weekly-opportunities-participation-8-november-30-2026/158608
- https://alwaystrue.io/terms-bounties
