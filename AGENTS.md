# AGENTS.md — Aero Pair Lab

Rules for any coding agent working in this repo. Read `HANDOFF.md` (current status, backlog) and `MAINTENANCE.md` (setup, costs, known issues) before changing anything.

## What this is
- A static site on GitHub Pages: https://rhodesclr.github.io/aero-pair-lab/
  - No backend, database, logins, user data, secrets or AI calls. Keep it that way unless the owner approves.
- The owner is not a programmer. Explain results in plain English and prefer small, low-maintenance changes.
- Tabs:
  - Pair Lab (default): a correlation matrix and IL stats for tokenized stocks plus crypto.
  - `#sim`: the Aero LP Simulator.
  - `#uni`: the Uniswap LP Simulator. It also has a real-position check that reads an LP NFT.

## Map
| File | Role |
|---|---|
| `index.html`, `styles.css` | Markup and styles. Chart.js 4.4.4 (jsdelivr) and lightweight-charts 4.2.3 (unpkg) are loaded from CDNs. |
| `app.js` | Pair Lab: matrix, pair detail, rankings, presets (`PRESETS`), stale-data banner (`showStale`). |
| `sim.js` | Both simulators: history assembly (`loadHistory`, `histStore`), backtest, range optimizer, compare table, real-position card. |
| `live.js` | Browser data layer (`window.Live`). It covers DEX Screener every 60 s (visible tab only), the GeckoTerminal queue (`gtFetch`, about 2.2 s apart, 2 retries), chain RPCs (`rpc`, `poolState`, `blockAt`) and `positionCheck`. |
| `sw.js` | Network-first service worker. **Bump `CACHE` (`pairlab-vNN`) whenever site files change.** |
| `data.json` | Built hourly by CI: `assets`, `pools`, `daily`/`hourly` `{start, end, step, prices{SYM:[...]}}`. USDC has no price row. |
| `hist.json` | Daily on-chain pool history from Aero's LP Sugar contract (`scripts/hist.py`). |
| `scripts/refresh.sh` | Hourly pipeline: `stocks_list*.py` → `crypto_pools.py` → `uni_pools.py`/`uni_enrich.py` → `build.py` → sanity check → `hist.py`. |
| `scripts/build.py` | Prices and pool list → `data.json`. `STOCKS` lists the stock tokens. `GTONLY` and `CGONLY` set special price sources. |
| `scripts/crypto_pools.py` | Crypto asset list `C` (symbol → name, address, CoinGecko id). |
| `scripts/ds.py` | Throttled DEX Screener client with 429 backoff. |
| `scripts/check.py` | Health check. CI runs it before every deploy. |
| `.github/workflows/refresh.yml` | Hourly build+deploy, daily data commit, and `alert` job. |

## Hard rules
1. **Live data and deploys:** every push to `main` redeploys the live site. Get the owner's OK before pushing user-visible changes. For docs-only commits, put `[skip ci]` in the message.
2. **Committed data:** never hand-edit, delete or overwrite `data.json` or `hist.json`. CI owns them. Don't commit a local test copy.
3. **Safety nets — leave these alone unless you're fixing a confirmed bug in them:**
   - the sanity thresholds in `refresh.sh` (assets ≥ 60, pools ≥ 300, stale ≤ 5)
   - the deploy condition, the daily-commit rule (saved data 20+ h old) and the `alert` job in the workflow
   - the throttling in `ds.py` and `live.js`
4. **Costs:** no paid services, API keys, new background jobs or more frequent schedules without approval. The repo must stay **public**, because Actions minutes are free only for public repos.
5. **Blocks:** Base block time changed from 2 s to 0.2 s around 2026-11-05. Never estimate blocks from a fixed block time. Use `block_at` (hist.py) or `blockAt` (live.js).
6. **Untrusted text:** many views build HTML with `innerHTML`, and there's no escape helper. Today's symbols and names come from curated lists, so that's safe. Never put raw API strings (DEX Screener or GeckoTerminal token names or symbols) into `innerHTML` without escaping them first.
7. **Scope:** keep changes small and within the current plain-JS / Python-stdlib architecture. No frameworks, bundlers or npm dependencies.

## How to verify a change
1. Run `python3 scripts/check.py` from the repo root. It needs Node for the JS syntax check and must print `OK`.
2. Serve the site locally with `python3 -m http.server 8765`, then open `/`, `/#sim` and `/#uni`. Check for console errors at desktop width (1600 px) and phone width (390 px).
3. For fresh data locally, download the live `data.json` into a scratch copy of the site. Don't commit it.
4. After pushing, confirm the Actions run succeeded and the live `sw.js` shows the new `CACHE` value.

## Adding things
- **Crypto asset:**
  1. Add it to `C` in `scripts/crypto_pools.py`.
  2. If CoinGecko or Coinbase have too little history, add its main pool to `GTONLY` in `build.py` (see AEROSTRAT).
  3. Add it to a preset in `app.js` and bump `sw.js`.
- **Stock token:** add the symbol to `STOCKS` in `build.py`. The CI log lists `new_eligible_stocks`.
