# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

A minimal static HTML demo of the `@fastnear/api` and `@fastnear/wallet` packages. The mainnet demo card targets two contracts in tandem: **Buy 2.5 🥑** writes to `berryclub.ek.near` (the original 50×50 board; the contract sells 250 🥑 per NEAR, so the 0.01 NEAR deposit buys 2.5), and **Draw Random Green Pixel** writes to `berryfast.near` (the larger collaborative canvas behind `https://berry.fast`, which is also the board rendered in the live preview).

Serves as the primary test fixture for the `@fastnear/wallet` multi-wallet connector's session persistence, sign-in, and transaction flows.

## Running

```bash
cd /Users/mikepurvis/near/js-example-berryclub
npm run serve          # python3 -m http.server 8000 --directory public
# Open http://localhost:8000/index.html
```

Served from `public/` (not the repo root) so paths like `/recipes.json`,
`/agents.js`, `/llms.txt` resolve the same as in production on `js.fastnear.com`
(where `public/` is the site root).

Runtime has **zero npm dependencies** — `@fastnear/*` packages load as IIFE globals from `js.fastnear.com` via `<script>` tags. The only npm content in the repo is the root `package.json`, which holds **dev-only** tooling (Playwright for visual diff, maintenance scripts) plus a few `npm run …` aliases so common chores are discoverable.

## Project Structure

```
public/
  index.html              # Entry point — loads IIFE globals + ES module
  index.js                # App logic: wireUpAppEarly() + wireUpAppLate()
  transactions.html       # Topic page — constructing a transaction (units in, strings out)
  meta-transactions.html  # Topic page — NEP-366 delegate actions and relayers
  gas-keys.html           # Topic page — prepaid gas keys + nonce lanes (protocol 85+, 2.4.0)
  accounts.html           # Topic page — seed phrases, implicit and funded accounts
  intents.html            # Topic page — NEAR Intents swaps (@fastnear/intents)
  x402.html               # Topic page — x402 payments on NEAR (@fastnear/x402)
  post-quantum.html       # Topic page — ML-DSA-65 post-quantum keys
  retries.html            # Topic page — retries + bulk reads (429 resilience)
  page.js                 # Shared chrome for topic pages (theme toggle, code buttons)
  style.css               # Tachyons + custom dark theme
  manifest.json           # Wallet manifest — wallet list, executors, permissions
  assets/                 # Images and icons
scripts/
  sync-agent-artifacts.mjs  # Pulls recipes/llms.txt from fastnear-js-monorepo
  visual-diff/            # Playwright-driven screenshot + computed-style diff
    capture.mjs           # Hero at animation timestamps + style report
    fullpage.mjs          # Top-of-page screenshots
    responsive.mjs        # Hero across viewport widths
    README.md             # Workflow docs
package.json              # Dev-only; runtime still has zero npm deps
```

## Visual diff (dev tooling)

The repo includes a Playwright sandbox for pixel-level regression checks and
for comparing the current page against historical commits. Full workflow is
documented in `scripts/visual-diff/README.md`. Typical invocations:

```bash
npm install              # one-time: installs playwright
npx playwright install chromium   # one-time: downloads the browser
npm run serve            # serves public/ on :8000
npm run visual-diff:hero        # animation-seeked hero frames + style report
npm run visual-diff:fullpage    # top-of-page composite
npm run visual-diff:responsive  # hero at 320/375/414/768/1024/1280/1920
```

When diffing against an old commit, stand it up as a sibling `git worktree` and
serve it on `:8001`; the scripts auto-probe both ports and skip whichever is
unreachable. See the README for the exact incantation.

## How It Works

### JS Loading Order

1. `@fastnear/api` IIFE bundle from unpkg → creates `window.near`
2. `@fastnear/wallet` IIFE bundle from unpkg → creates `window.nearWallet`
3. `<script type="module">` imports `./index.js`, calls `wireUpAppEarly()` immediately, then `wireUpAppLate()` on DOMContentLoaded

### Key Functions (index.js)

- **`wireUpAppEarly()`** — Configures `near` API and calls `nearWallet.restore()` to re-hydrate any previous wallet session. Both `restore()` and `connect()` pass `contractId` and `walletConnect` config so wallets that support sign-in with a contract add/find FunctionCall access keys.
- **`wireUpAppLate()`** — Sets up DOM event handlers (Sign In, Sign Out, Buy Tokens, Draw Pixel), registers `nearWallet.onConnect`/`onDisconnect` listeners, and calls `updateUI()`.

### Session Persistence

`nearWallet.restore()` is non-blocking (fire-and-forget). The UI initially renders as signed-out. When `restore()` completes successfully, it fires `onConnect` listeners, which triggers `updateUI()` to re-render with the account name.

### Contract Interactions

- **View calls** (no auth): `near.view({ contractId, methodName, args })` — reads board lines, token balances
- **Transactions** (auth required): `nearWallet.sendTransaction({ receiverId, actions })` — draw pixels, buy tokens

### Topic pages (static explainers)

`transactions.html`, `meta-transactions.html`, `gas-keys.html`, `accounts.html`,
`intents.html`, `x402.html`, `post-quantum.html`, and `retries.html` are
standalone static explainers for humans and AI agents.
They do NOT load `index.js` (the demo-app module); their only script is
`page.js` (`wireUpTopicPage()`: theme toggle sharing the same `theme`
localStorage key as the main page, plus code-card copy/wrap buttons). All
eight pages (plus the home page) share a slim `topic-nav` strip under the
header — mark the current page's link `is-active`/`aria-current="page"` and
add any new page to every page's strip and footer Topics nav. Content stays
verbatim-close to the generated catalog (`recipes.json` quickstarts) so
pages and agent artifacts never drift — when a quickstart changes in the
monorepo, re-sync and update the matching code card. Cloudflare Pages
serves them at clean URLs (`/intents`, `/transactions`, etc., 308 from the
`.html` form).
Each page is advertised to agents via `supportSurface.hostedPages` in the
monorepo's `recipes/source.mjs` (rendered into hosted `llms.txt`).

### Wallet Manifest (`manifest.json`)

Local manifest listing 6 wallets: Intear Wallet, Meteor Wallet, OKX Wallet, NEAR Mobile, Nightly Wallet, and Wallet Connect. MyNearWallet was removed on 2026-09-23 ahead of its 2026-10-31 sunset. Each entry specifies an `executor` URL (JS loaded into a sandboxed `about:srcdoc` iframe by near-connect) and `permissions`.

Four of the six executor URLs point to `https://raw.githubusercontent.com/fastnear/near-connect/refs/heads/main/repository/<wallet>.js` — they track the `main` branch and update automatically when the built files are pushed. Intear (`wallet.intear.tech/near-selector.js`) and Meteor (`raw.githubusercontent.com/Meteor-Wallet/meteor_wallet_sdk/data-storage/...`) host their own executors on infrastructure we don't control; if either host breaks, sign-in via that wallet breaks with no change visible in this repo.

### WalletConnect

WalletConnect requires a `projectId` from [cloud.reown.com](https://cloud.reown.com). The projectId (`4b2c7201ce4c03e0fb59895a2c251110`) is passed via `walletConnect: { projectId }` in both `restore()` and `connect()` calls. Wallets with `permissions.walletConnect: true` in the manifest are filtered out by near-connect when no projectId is configured.

The `walletConnect` option flows: `nearWallet.connect()` → `@fastnear/wallet` `getOrCreateConnector()` → `NearConnector` constructor → `window.selector.walletConnect` in the sandboxed iframe.

### FunctionCall Access Keys

The demo asks the wallet for **one** FCK at sign-in, scoped to the
contract whose action the demo most wants to be silent:

- **Mainnet:** FCK on `berryfast.near` so "Draw Random Green Pixel"
  (zero-deposit `draw`) signs silently. Buy 2.5 🥑 (0.01 NEAR deposit)
  always pops the wallet regardless of FCK — FCKs only sign
  zero-deposit calls — so an FCK on `berryclub.ek.near` would have
  added no value.
- **Testnet:** FCK on `count.mike.testnet` so "Increase the counter"
  signs silently.

The FCK target is determined by `signInFckContractFor(network)` in
`public/index.js` and exposed via `walletOptions.contractId`. How the
key pair is minted and later revoked is executor-specific: Meteor's app
builds the `AddKey` from the login request, and Near Mobile's adapter
sends an explicit `AddKey`; either way the private key lives in the
sandboxed iframe's localStorage (see the `@fastnear/near-connect`
executors).

The wallet also exports `nearWallet.addFunctionCallKey({ contractId, methodNames, ... })`
for cases that need an additional FCK on a
second contract after sign-in. This demo doesn't use it — one FCK is
enough.

### RPC Endpoints

The canonical RPC endpoints are:
- **Mainnet:** `https://rpc.mainnet.fastnear.com`
- **Testnet:** `https://rpc.testnet.fastnear.com`

These are configured in the near-connect executors' shared RPC client (`near-wallets/src/utils/rpc.ts`). Using multiple out-of-sync RPC providers causes "Transaction parent block hash doesn't belong to the current chain" errors — always use a single consistent endpoint.

## Brand wording (December 2026)

After the acquisition the brand is spelled **FastNEAR**, matching fastnear.com and docs.fastnear.com. Write it that way in page titles, meta descriptions, headings, nav labels, prose and `index.js` copy. Identifiers keep their own casing: exported names such as `createFastNearWalletSigner` and the `FastNear*Response` types are `@fastnear/*` public API, and lowercase `fastnear` domains, URLs and storage keys stay lowercase. When renaming, use a case-sensitive, whole-word replace only. The synced agent artifacts (`public/llms*.txt`, `public/recipes.json`, `public/generated/**`, `public/agents.js`) are fixed in the monorepo and re-synced, never edited here.

FastNEAR is a SVRN company (NASDAQ: SVRN). Every page's `footer-shell` ends with `© {year} FastNEAR, a SVRN company. All rights reserved.`, with "a SVRN company" linking to `https://svrn.net`, which is the same wording as docs.fastnear.com. The year in the markup is only a no-JS fallback: the inline script after it fills the current year. Never hardcode a year as the only value. A new page copies the whole footer, script included.

## Dependencies

All `@fastnear/*` packages version in lockstep (currently `2.5.0`; the 2.0.0
major made borsh `deserialize` return u64/u128 as decimal strings — "wide
integers are strings" across the whole surface). Bump flow
in the monorepo: set the root `package.json` version, then `yarn constraints
--fix` propagates it to every workspace (`yarn.config.cjs`); commit the bump
to main as the release commit and tag it.

- **`@fastnear/api`** — NEAR blockchain API, loaded as IIFE global (`window.near`)
- **`@fastnear/wallet`** — Multi-wallet connector, loaded as IIFE global (`window.nearWallet`); wraps `@fastnear/near-connect`
- **Gas keys** (2.4.0, protocol 85, NEP-611) — prepaid-gas access keys: `near.actions.addFullAccessGasKey` / `addLimitedAccessGasKey` / `transferToGasKey` / `withdrawFromGasKey`, `near.queryGasKeyNonces`, `near.gasKeyInfoFromPermission`, and `sendTx({ nonceIndex, nonceMode })` (TransactionV1). Signing *with* a gas key is local-only; adding, funding and draining one through a wallet works with `@fastnear/wallet` 2.5.0+ and a near-connect 0.14.1+ wallet flagged `features.gasKeys` (Meteor, verified 2026-09-24). `gas-keys.html` documents them and mirrors the `gasKeys` block of `recipes.json`
- **`@fastnear/intents`** (referenced by the intents topic page, not loaded by the demo) — NEAR Intents: 1Click swaps, NEP-413 intent signing, verifier helpers; IIFE global `window.nearIntents` via `/intents.js`
- **`@fastnear/x402`**, **`@fastnear/ml-dsa-65`** — opt-in packages referenced by their topic pages

`public/_redirects` maps hosted aliases (`/near.js`, `/wallet.js`, `/intents.js`,
`/x402.js`, …) to unpkg package paths — new packages get a redirect block there.

Loaded via bare unpkg URLs (no pinned version), e.g. `https://unpkg.com/@fastnear/wallet/dist/umd/browser.global.js` (the `umd` directory in the published package holds an IIFE-format bundle — directory naming is legacy, format is IIFE per `tsup.config.ts`). These resolve to `latest` on npm. To cache-bust after publishing, hard-refresh the page (`Cmd+Shift+R`) and verify the version at `https://unpkg.com/@fastnear/wallet/package.json`.

## Related Repositories

- **fastnear-js-monorepo** (`/Users/mikepurvis/near/fastnear-js-monorepo`) — Source of `@fastnear/api`, `@fastnear/wallet` packages. Key file: `packages/wallet/src/connector.ts` (`getOrCreateConnector()` wires options including `walletConnect` through to `NearConnector`).
- **near-connect** (`/Users/mikepurvis/near/fn/near-connect`) — Source of `@fastnear/near-connect`. Contains wallet executors (`near-wallets/src/`), the `NearConnector` class (`src/NearConnector.ts`), popup UI (`src/popups/`), and built executor bundles (`repository/*.js`). After modifying executor source, rebuild with `cd near-wallets && yarn build:meteor` (or `build:wallets` for all), then push `repository/` to `main`.

## Debugging Tips

- Wallet executors run inside sandboxed `about:srcdoc` iframes — their localStorage is isolated from the parent page. Use DevTools → Application → Frames to inspect.
- `near-connect` popup height is controlled in `src/popups/styles.ts` (`max-height` on `.modal-content`) and `src/popups/IframeWalletPopup.ts` (iframe `height`).
- unpkg CDN caches aggressively; `raw.githubusercontent.com` caches ~5 minutes. Both can cause stale code after publishing.
