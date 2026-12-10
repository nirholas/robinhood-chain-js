# AGENTS.md

Operating notes for AI coding agents working in this repository. Everything here comes from the files in the tree, so trust it over guesses and update it when the facts change.

## What this repository is

hood-js is a promise-first JavaScript and TypeScript wrapper for Robinhood Chain (chain ID 4663), published on npm as `hood-js`. It is a thin facade over the `hoodchain` SDK (repo `robinhood-chain-sdk`, a regular dependency); `viem` is a peer dependency.

- Docs site: https://nirholas.github.io/robinhood-chain-js/ (static files in `docs/`, GitHub Pages from `main` and `/docs`)
- License: proprietary, see `LICENSE`

## Layout

- `src/index.ts`: the default `hood` object (`price`, `prices`, `portfolio`, `coins`, `launches`, `quote`, `swap`, `config`, `testnet`, `mainnet`) plus the `HoodError` export.
- `src/state.ts`: module state behind `hood.config`, `hood.testnet` and `hood.mainnet`, and the cached read client.
- `src/tokens.ts`: symbol, `USDG`, `WETH`, `ETH` and address resolution. `src/coins.ts`: trending memecoins from GeckoTerminal's public API. `src/errors.ts`: `HoodError` and its stable codes.
- `tests/unit/`: offline tests (validation, error mapping, token resolution). `tests/live/`: public mainnet RPC and GeckoTerminal reads, plus a testnet swap that needs `ROBINHOOD_CHAIN_PRIVATE_KEY`.
- `examples/`, `quickstart.mjs`: scripts that import the built package. `scripts/size.mjs`: gzip budget check (15 kB). `docs/`: the site.
- `plugins/hood-js/`, `.claude-plugin/`: Claude Code plugin packaging.

## Commands

| Task | Command |
|---|---|
| install | `npm install` |
| build (tsup, then postbuild) | `npm run build` |
| unit tests | `npm test` |
| live tests | `npm run test:live` |
| typecheck | `npm run typecheck` |
| bundle size budget | `npm run size` |

Node must satisfy `^22.20.0 || >=24.5.0` (`engines`).

## Rules

- Every failure must surface as a `HoodError` with a stable `code`; never leak a raw viem error. Validate arguments before any network call (`BAD_INPUT`).
- Buying a Stock Token must keep throwing `NEEDS_ELIGIBILITY` until `acknowledgeEligibility` is set; do not change that default.
- Keys come from environment variables; never commit them.
- Keep `README.md` (API table and error table) accurate in the same commit as any behavior change.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/robinhood-chain-js/issues
- Security issues: private report at https://github.com/nirholas/robinhood-chain-js/security/advisories/new
