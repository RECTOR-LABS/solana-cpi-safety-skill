<!-- Satellite context file — extends the global hub (~/.claude/CLAUDE.md | ~/.pi/agent/AGENTS.md). Host-neutral; project-specific only. Do not duplicate hub standards here. -->

# solana-cpi-safety-skill

> A Claude Code skill that detects and prevents four Solana CPI vulnerability classes: (1) CPI return-data spoofing, (2) arbitrary CPI, (3) stale account after CPI, (4) PDA CPI signing (non-canonical bumps / leaked signer seeds). Covers Anchor and native/Pinocchio patterns. Ships five runnable PoCs (LiteSVM + TypeScript), a `/audit-cpi` command, a `cpi-auditor` agent, and a Rust code rule.

## Crown-Jewel Finding

CPI return-data spoofing — anchored on a real Anchor upstream-fixed finding, **CVSS 7.5**, **1st of 116** across a **14-protocol audit**. (See "Claim accuracy" below — never deviate from these metrics.)

## Toolchain Pins

| Tool | Version |
|------|---------|
| Anchor | 1.0.2 |
| Solana / Agave CLI | 3.x |
| Rust | 1.85+ |
| Node.js | >= 20 |
| @solana/kit | 6.10.0 |
| litesvm (npm) | 1.1.0 |

## litesvm kit-only Warning

The `litesvm` npm package v1.1.0 requires `@solana/kit` (NOT the older `@solana/web3.js`). Do NOT use `@solana/web3.js` in the PoC test harnesses — all transaction construction must use `@solana/kit` 6.10.0 APIs. The Rust `litesvm` crate version is independent; check per-PoC `Cargo.toml`.

## Running the PoCs

Four Anchor PoCs: build the Anchor programs first, then run the TS tests against compiled BPF via LiteSVM. The fifth (`pinocchio-return-data`) is a raw Pinocchio program built with `cargo-build-sbf`, NOT Anchor.

```bash
# return-data spoofing (incl. Variant B deeper-stack trio)
cd poc/return-data-spoofing && anchor build && npm install && npm test

# arbitrary-CPI / account-reload / pda-cpi-signing (same flow)
cd poc/<name> && anchor build && npm install && npm test

# pinocchio-return-data (cargo-build-sbf, NOT anchor)
cd poc/pinocchio-return-data && cargo-build-sbf && npm install && npm test
```

Each scenario: EXPLOIT (lands before fix) → DEFENSE (rejects after fix) → POSITIVE CONTROL (legitimate call succeeds). The return-data PoC adds a second Variant-B trio.

## Pinocchio PoC Toolchain

`poc/pinocchio-return-data/` builds with `cargo-build-sbf` (Agave platform-tools). Two pins (captured in the committed lockfile):

- **rustc / platform-tools:** SBF toolchain ships `rustc 1.84.1` (platform-tools v1.51, `cargo-build-sbf 3.0.13`). pinocchio 0.10.2 (`features = ["cpi"]`) builds on this — do NOT switch the global avm/Solana toolchain to rebuild this PoC.
- **`solana-address = 2.5.0`** (pinned in `Cargo.lock`): pinocchio depends on `solana-address "2.0"`, but 2.6.0+ raised MSRV to `rustc 1.89.0` (newer than the SBF toolchain's 1.84.1) and fail the build. 2.5.0 is the latest 2.x with MSRV 1.81. If you regenerate the lockfile, re-apply: `cargo update -p solana-address --precise 2.5.0`.

Compiled `.so` + keypairs are committed, so CI and `npm test` need no Rust toolchain.

## Publishing the npm Package

`@rector-labs/solana-cpi-safety-skill` powers `npx @rector-labs/solana-cpi-safety-skill`. Scoped package → publish public (RECTOR runs publish, OTP required):

```bash
npm login                      # account rz1989
npm publish --access public    # scoped packages default to private; --access public required
```

Keep `package.json` `version` and `.claude-plugin/plugin.json` `version` in sync. The `files` allowlist ships only the skill bundle (no `poc/`, no `docs/`); run `npm pack --dry-run` to confirm.

The native plugin channel is the `rector-labs` marketplace in **RECTOR-LABS/claude-plugins** (this repo ships only `.claude-plugin/plugin.json`). Install: `/plugin marketplace add RECTOR-LABS/claude-plugins` then `/plugin install solana-cpi-safety@rector-labs`.

## Claim Accuracy — Strict Rules

The upstream finding's metrics are precisely documented. **Never deviate.**

Allowed: "CVSS 7.5" · "1st of 116" · "14-protocol audit" · "Anchor CPI return-data spoofing" · "fixed upstream".

Forbidden — never write: the number one-hundred-twenty-five (in any form) referring to vulnerability count (it is wrong) · CVSS severity above 7.5 for this finding (CVSS ten is wrong) · any paraphrase that inflates the claim.

CI lint greps all Markdown for inflated numbers/severities. Do not commit text matching those patterns.

## Style Rules

- No emojis anywhere (README, skill Markdown, scripts, comments).
- No box-drawing or Unicode line-art glyphs in shell scripts; plain ASCII only (`=`, `-`, `*`, `[OK]`, `[1/2]`).
- No religious wording. ASCII-only installer output.
- Conventional commits: `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`.

## Branch Convention

`feat/<scope>-DD-MM-YYYY` · `fix/<scope>-DD-MM-YYYY` · `docs/<scope>-DD-MM-YYYY`

## Key Files

```
skills/solana-cpi-safety/SKILL.md                     # Routing entry point (read first)
skills/solana-cpi-safety/{cpi-return-data-spoofing,arbitrary-cpi,account-reload,pda-cpi-signing,poc-harness,cpi-checklist}.md
skills/solana-cpi-safety/rules/rust.md                # Rust code rule
agents/cpi-auditor.md · commands/audit-cpi.md
bin/cli.mjs                                           # npx installer (zero-dep)
package.json · .claude-plugin/plugin.json
poc/{return-data-spoofing,pinocchio-return-data,arbitrary-cpi,account-reload,pda-cpi-signing}/
```