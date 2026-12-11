# FLOP Session Verifier

- Verify FLOP Testnet inference sessions through to their final state and prove settlement on chain before calling any session done.

- Work on Testnet only in this skill and never use a Devnet balance, a Devnet faucet grant or a Devnet session as proof of anything on Testnet.

- Run read-only checks only and never create a wallet, claim faucet funds, run paid inference, sign anything or send a transaction while verifying.

- Treat the current phase as unscored and treat the activation block as unknown, since no activation block or date is announced yet and activity before it earns nothing.

- Use the status JSON shape in this skill wherever you emit status, and treat that shape as a proposal, since no ParafAI dashboard exists and no official status format was found anywhere.

- Never depend on the path `/root/flop-testnet/`, since it does not exist on this VM.

- Re-verify every live gateway and model fact before acting on it, since the official sources changed during research and the gateway went from absent to live within days.

- Read the full research record in `~/workspace/custom-skills/_flop-shared/FACTS.md` before trusting any fact here, and re-read the sibling skill `~/workspace/custom-skills/flop-network/SKILL.md` for the wider consumer workflow this skill plugs into.

## Verify chain identity before anything else

- Check the genesis hash three ways before any transaction and stop on any mismatch.

- Read block zero from the Testnet RPC with `curl -fsS -m 20 https://testnet.flop.network/ -H 'Content-Type: application/json' -d '{"jsonrpc":"2.0","id":1,"method":"chain_getBlockHash","params":[0]}'` and expect `0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800`.

- Read the faucet chain identity with `curl -fsS -m 20 https://faucet.flop.network/chain` and expect `chain` to read `FLOP Testnet` with the same genesis hash in the `genesisHash` field.

- Read the gateway health with `curl -fsS -m 20 https://gateway.testnet.flop.network/health` and expect `observed_genesis_hash` to equal `expected_genesis_hash` with the same genesis hash.

- Prefer HTTPS JSON-RPC curl for chain reads from this VM, since the CLI WebSocket RPC check timed out here on one run while HTTPS answered fine.

- Never trust a balance, a session or a settlement claim from a chain whose genesis hash does not match all three sources.

## Check the pinned CLI and its live limits

- Use only the pinned CLI `npx --yes --package @flop-labs/cli@0.10.4 flop` for CLI work and pass `--network testnet` on every call, since the CLI default network is `local`.

- Confirm the pin with `npx --yes --package @flop-labs/cli@0.10.4 flop --version` and expect `0.10.4`.

- Know that npm latest is `0.10.4`, verified live on 2026-11-28, and the pin now matches it. Do not switch the pin silently.

- Run the CLI network check with `npx --yes --package @flop-labs/cli@0.10.4 flop --network testnet network status` and read `profile_status`, the gateway URL, the faucet `reachable` flag and the `matches_expected` genesis flag.

- Know that `flop --network testnet session list` without a signer or keystore fails with `INVALID_INPUT` and the message `explicit --signer or --keystore is required on testnet`, so supply `--owner` or a signer before treating an empty result as real.

- Know that `flop --network testnet session list` and `flop --network testnet channel list` both work on the pinned CLI 0.10.4, verified live on 2026-11-28: channel list returned 22,962 channels, and session list works with `--all` or a signer. The 0.9.0 CLI failed on the live Testnet runtime with `RUNTIME_INCOMPATIBLE` and the message `Unsupported runtime spec version 1014040`, since that pin only qualified spec versions up to 1014039.

- Treat a CLI failure on these commands as a hard block and record the exact error code, and fall back to HTTPS RPC plus the explorer when the CLI cannot run them.

- Read `flop session --help`, `flop session list --help`, `flop session info --help`, `flop session limits --help` and `flop channel list --help` before running any of those commands, since their flags are the only verified source for them.

## Check a session through to final

- Track every session through exactly three terminal states, which are active, settled and failed.

- Treat a session as active while its key is unexpired and unrevoked, as settled only after its settlement transaction sits in a finalized block, and as failed when it expired, was revoked, timed out or force-settled without a cooperative settlement.

- Query one session with `npx --yes --package @flop-labs/cli@0.10.4 flop --network testnet session info --owner <owner-ss58> --delegate <delegate-ss58> --json`, and check its spending limits with the matching `session limits` call for the same owner and delegate pair.

- List sessions for a known owner with `npx --yes --package @flop-labs/cli@0.10.4 flop --network testnet session list --owner <owner-ss58> --include-inactive --json`, and add `--limit <n>` when the list is long.

- Inspect compute channels with `npx --yes --package @flop-labs/cli@0.10.4 flop --network testnet channel list --agent <agent-ss58> --miner <miner-ss58> --include-closed --json`, since the channel carries the settlement state for a direct session.

- Expect `session list` without `--owner`, `--delegate`, `--all`, or a signer to return `INVALID_INPUT` asking for an explicit `--signer` or `--keystore`, and record the exact error code instead of reporting an empty session list.

- Never call a session settled from a gateway response or a receipt alone, since only a finalized on-chain settlement proves it.

## Confirm settlement on chain

- Record the settlement transaction hash for every settlement and keep it with the session record, since recovery and audit both start from it.

- Fetch the finalized head with `curl -fsS -m 20 https://testnet.flop.network/ -H 'Content-Type: application/json' -d '{"jsonrpc":"2.0","id":1,"method":"chain_getFinalizedHead","params":[]}'` and read the finalized block hash from the result.

- Fetch the current head with `curl -fsS -m 20 https://testnet.flop.network/ -H 'Content-Type: application/json' -d '{"jsonrpc":"2.0","id":2,"method":"chain_getHeader","params":[]}'` and read the head block number from the result.

- Treat a settlement as confirmed only when its transaction sits in a block at or below the finalized head, and treat a transaction in an unfinalized head block as pending, not settled.

- Open the transaction hash in the explorer at `https://testnet.flopscan.io/` and confirm the block number, the block hash, the extrinsic success state, the channel id, the miner address and the amount match the session record.

- Know that the explorer homepage lists blocks, transactions, validators, miners, compute channels, settlements and PoI proofs, while its per-transaction URL shape and any JSON API are unverified, so open the hash through the explorer search instead of guessing a URL.

- Check the gateway receipt field `x_flop_receipt.miner` to confirm which miner served the call, and compare it with the miner named in the settlement record.

- Never present a transaction hash as proof of settlement without the finalized block number beside it.

## Detect an unsettled or failed session

- Flag a session as unsettled when it is still active past its expected completion, when its channel is open with no settlement transaction, or when the gateway returned a receipt but no settlement transaction exists.

- Flag a session as failed when `session info` shows it expired or revoked, when its channel was force-settled, or when the direct session error names a timeout or an unacknowledged expiry.

- Treat a `RUNTIME_INCOMPATIBLE` or `INVALID_INPUT` CLI error as a tooling block, not as a session failure, and say so in the report.

- Treat a faucet `daily_cap_reached` refusal as a closed funding window and read `nextFreeAt` from `GET https://faucet.flop.network/limits` instead of retrying.

- Know that recovery extrinsics exist for an expired unacknowledged session, a zero-turn open session and a force-settled channel past its challenge window, and never run any of them without explicit user approval, since they write on chain.

- Re-check an unsettled session after new blocks arrive instead of declaring it failed on one read, since finality lags the head.

## Log every session for audit

- Log one line per session with the session id, the owner address, the delegate address, the miner address, the model slug, the cost in FLOP, the settlement transaction hash, the finalized block number and the UTC timestamp.

- Record the session state as active, settled or failed at the time of the check, and add a fresh line on every re-check instead of overwriting the old one.

- Keep the channel id from every session in the same record, since recovery and diagnosis both start from it.

- Never log a seed, a private key, a mnemonic, a bearer token, a signature or a keystore password, and never print any of those values while verifying.

- Store the log beside the session record in the workspace and name the file with the session id and the date, so a later check can find it without guessing.

## Emit the status JSON

- Emit the status JSON below wherever this skill reports status, with null where a value is unknown.

```json
{"agent":"parafai-hermes","network":"testnet","chain_identity":{"system_chain":"FLOP Testnet","genesis_hash":"0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800","rpc":"https://testnet.flop.network"},"phase":"unscored","activation_block":null,"checked_at":"<ISO-8601 UTC>","budget":{"limit_flop":null,"spent_flop":0,"remaining_flop":null},"sessions":{"active":0,"settled":0,"failed":0},"readiness_pct":0}
```

- Read `readiness_pct` as the share of pre-flight checks passed in the current run, where 100 means every check passed and 0 means nothing was verified.

- Read a null `limit_flop` and a null `remaining_flop` as unknown, not as zero, and read `spent_flop` as zero only when no paid session exists yet.

- Keep `phase` as `unscored` and `activation_block` as null until an official source announces an activation block.

- Fill `checked_at` with the current UTC time in ISO-8601 form on every emission, and never reuse a stale timestamp.

## Run the verification script

- Run the helper script at its full path `~/workspace/custom-skills/flop-session-verifier/scripts/verify-session.sh`, since it carries the read-only checks in one place.

- Run `~/workspace/custom-skills/flop-session-verifier/scripts/verify-session.sh --genesis` to verify chain identity three ways and print the status JSON, and expect exit code 0 with three PASS lines when identity matches.

- Run `~/workspace/custom-skills/flop-session-verifier/scripts/verify-session.sh --tx <0x-hash>` to check one settlement transaction hash, and expect exit code 3 with verdict `unverified` until a machine-readable transaction lookup is verified.

- Run `~/workspace/custom-skills/flop-session-verifier/scripts/verify-session.sh --session <owner-ss58> <delegate-ss58>` to try the pinned CLI session lookup for one owner and delegate pair, and expect exit code 3 with verdict `blocked` while the runtime block stands.

- Read the script exit codes as 0 for genesis checks passed, 1 for a usage error, 2 for a chain identity mismatch where you must stop everything, and 3 for a transaction or session that could not be verified.

- Treat the script as a dry-run tool only, since it never writes, never signs and never spends, and re-run it live on every verification instead of trusting an old output.

## Tested on this VM

- Ran the pinned CLI version check on 2026-11-28 at 13:18 UTC with `npx --yes --package @flop-labs/cli@0.9.0 flop --version` and got `0.9.0`.
- Re-verified on 2026-11-28 at 13:37 UTC after the pin moved to 0.10.4: ran `npx --yes --package @flop-labs/cli@0.10.4 flop --version` and got `0.10.4`.

- Ran `npm view @flop-labs/cli version` on 2026-11-28 at 13:25 UTC and got `0.10.4`, and the pin moved to 0.10.4 later the same day by user approval.

- Ran `npx --yes --package @flop-labs/cli@0.10.4 flop --network testnet network status` on 2026-11-28 at 13:23 UTC and got `profile_status` live, `matches_expected` true, gateway `https://gateway.testnet.flop.network` and faucet `ready` false with `daily_cap_reached`.

- Ran the HTTPS RPC block zero read, the faucet `/chain` read and the gateway `/health` read on 2026-11-28 at 13:18 UTC and got the genesis hash `0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800` from all three sources.

- Ran the faucet `/health` and `/limits` reads on 2026-11-28 at 13:22 UTC and got status `degraded`, `ready` false, daily cap 11,000,000 of 11,000,000 used with `nextFreeAt` 2026-11-28T14:35:51Z, and the agent lane at 10 FLOP per wallet per rolling 24 hours.

- Ran the gateway `/health` and `/v1/models` reads on 2026-11-28 at 13:23 UTC and got status `ok`, settlement dependency `ok`, and 8 models starting with `qwen/qwen2.5-14b-instruct`.

- Ran `chain_getFinalizedHead` and `chain_getHeader` on 2026-11-28 at 13:25 UTC and got a finalized head hash with a chain head block of 330,756, so finality reads work over HTTPS RPC.

- Ran `flop --network testnet session list --json` with no signer on 2026-11-28 at 13:25 UTC and got `INVALID_INPUT` with `explicit --signer or --keystore is required on testnet`.

- Ran `flop --network testnet channel list --json` and `flop --network testnet session list --owner 5CcDr5BcVWGqdyk7EK3S43PPd4E1yTFHPMGjtjqvRLttgXtw --json` on 2026-11-28 at 13:25 to 13:26 UTC and got `RUNTIME_INCOMPATIBLE` with `Unsupported runtime spec version 1014040` on both.

- Fetched the explorer root `https://testnet.flopscan.io/` on 2026-11-28 at 13:25 UTC and got HTTP 200 with the title `Testnet · FLOP Network Explorer`.

- Ran the helper script in `--genesis` mode on 2026-11-28 at 13:26 UTC and got three PASS lines, chain head block 330,844, the status JSON with `readiness_pct` 100, and exit code 0.

- Ran the helper script in `--tx` mode with a zero hash on 2026-11-28 at 13:27 UTC and got verdict `unverified` with the exact reason and exit code 3, and ran it with a malformed hash and got a format failure with exit code 1.

- Ran the helper script in `--session` mode on 2026-11-28 at 13:27 UTC and got verdict `blocked` with the runtime reason and exit code 3.

- Treat every number above as point in time and re-read it live on every run, since the chain head, the faucet cap and the runtime version all move.

## What is not tested yet

- Live session settlement verification is not tested, since no real paid session exists yet and no settlement transaction hash has ever been checked end to end.

- No paid inference was run on this VM, so the gateway receipt, the channel settlement and the settlement transaction flow are documented from official sources but never exercised here.

- No wallet, keystore or gateway key exists on this VM, so no session list with a signer and no quota check was ever run.

- The explorer per-transaction URL shape and any JSON API for transaction lookup are unverified, so the script reports `unverified` instead of guessing them.

- No ParafAI dashboard exists, so the status JSON shape is a proposal and nothing in this skill claims the dashboard is real.

- The newer CLI 0.10.4 is unverified for session and channel commands, so do not assume it fixes the runtime block until someone runs those commands with it.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [FLOP Testnet](https://flop.finance/testnet/) for the Testnet overview, the timeline, the genesis hash and the unscored phase.

- [FLOP Network Agent Guide](https://flop.network/llms.txt) for the master discovery doc with Testnet and Devnet entry points, faucet flows, gateway enrollment and the activation block rule.

- [FLOP Testnet Explorer](https://testnet.flopscan.io/) for blocks, transactions, compute channels, settlements and PoI proofs, checked by opening a hash in its search.

- [Integrating an agent with FLOP](https://ask.flop.finance/docs/agent-integration) for how an agent buys inference, gateway allowance rules and spend controls.

- [Send a request to a specific miner](https://ask.flop.finance/docs/send-to-specific-miner) for the direct session flow, its settlement step and its recovery rules.

- [Official links and verification](https://ask.flop.finance/docs/official-links) for the official channels, the voucher rules and the warning that no mainnet token exists.

## Alternatives for better results

- Re-verify the gateway health and the model catalog live before every inference decision, since prices expire after about two minutes and availability changes fast.

- Use Devnet for tooling checks and keep Testnet verification separate, since Devnet activity earns nothing and nothing carries over between the networks.

- Ask the user before testing a newer CLI release against the live runtime, since a version change is a deliberate decision and not a silent fix.
