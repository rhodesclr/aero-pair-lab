# Handoff — Aero Pair Lab (for Google Antigravity)

Written 2026-12-18 by the previous agent (Perplexity Computer). `AGENTS.md` has the always-on rules. `MAINTENANCE.md` has the setup, costs and routine tasks. This file covers where things stand and what's left.

## Owner
- The owner (GitHub `rhodesclr`) is not a programmer. They want a dependable app that doesn't need constant AI upkeep.
- Explain findings in plain English. Inspect first, propose a short plan, and wait for approval before changing code or deploying.
- Preserve existing features, look and saved data unless they approve a change.

## Current status (checked 2026-12-18)
- **Hourly job:** the last 30 runs all succeeded.
- **Alerts:** no open "Hourly data refresh is failing" issue.
- **Daily data commits:** happening (bot commits "Daily data refresh YYYY-MM-DD"). An occasional skipped day is normal, because the 20-hour rule drifts with GitHub's late cron starts.
- **Data:** `data.json` has 73 assets and about 560 pools. `hist.json` has 56 days with no gaps, starting 2026-10-24.
- **Health check:** `python3 scripts/check.py` prints OK.

## History (what was built, newest first)
| Date | Change |
|---|---|
| 2026-11-14 | Reliability pass (commit 02241a4; restore tag `pre-maintenance-2026-11-14`). See details below. |
| 2026-11-09 | Added AEROSTRAT (price from its legacy AEROSTRAT/AERO pool via GeckoTerminal, `GTONLY` in build.py) and taller matrix headers. |
| 2026-11-09 | Simulator upgrades: real pool OHLCV, per-bar volume, wicks, daily on-chain AERO emissions and liquidity (`hist.json`), re-centering costs, real-position check, stale-data banner and alert job, mobile compare cards. |
| 2026-11-09 | Fixed block lookups after Base's 2 s → 0.2 s block change. |
| earlier | Added tBTC. Added DEX Screener throttling (`ds.py`) after 429s broke the hourly job. |

The Nov 14 reliability pass made these changes:
- Fixed the daily data commit. It never ran, which would have let GitHub pause the schedule after 60 days and left gaps in `hist.json`.
- GeckoTerminal network failures are now retried (rate-limit replies lack CORS headers).
- DEX Screener polling now pauses in hidden tabs. Measured: 42 → 0 requests per 130 s while hidden.
- Added `scripts/check.py` before deploys.

## Known issues and backlog (none urgent; get approval first)
| Item | Status | Notes |
|---|---|---|
| 4 px sideways overflow on `#sim` at 390 px width | Confirmed, pre-existing | Caused by the compare `<table>` (about 661 px wide) inside the simulator view. It needs a scroll container or must be hidden on phones (the mobile cards already exist). |
| Hourly correlation understates thin tokens (AEROSTRAT/AERO: 0.10 hourly vs about 0.69 daily over 30 days) | Confirmed | Hours with no trades are forward-filled flat. Offered the owner a daily-returns option for thin tokens; not approved yet. |
| Uniswap fee backtest overstates (real position #6382976: actual $36.48 vs simulated $53.53) | Confirmed | There's no daily liquidity history for Uniswap pools (`hist.py` only covers Aero and legacy Aerodrome on Base). Aero is close (tBTC #1597909: within 2%). |
| Chart libraries come from CDNs and aren't cached offline | Optional | Self-host them or let `sw.js` cache them. |
| Workflow permissions are set at workflow level | Optional, low risk | Could be scoped per job. |
| GeckoTerminal free API rejects old pages (HTTP 401) about 6 months back for some pools | Handled | `gt_ohlcv` keeps the rows it got. The simulator falls back to USD feeds. |
| Run cancelled on 2026-11-11 | Unexplained, one-off | Logs expired. |

## Facts worth knowing
- **Aero:** the Aerodrome + Velodrome merger, launched 2026-10-22.
  - New AERO token `0x3f5bF3EdAc59d650D8fDf9657a71F2f904A3a4Ee`. Its pools are mapped to the `AERO` asset (`0x9401…8631`) through `EXTRA` in crypto_pools.py and hist.py.
  - Old pools are labelled "Old Aerodrome" (`venue: 'legacy'`) and are hidden unless you tick "Include old Aerodrome pools".
- **Sugar contract:** Aero's LP Sugar contract addresses are in `live.js` (`SUGARS`). No history exists before 2026-10-24.
- **Public RPCs:**
  - publicnode limits `eth_getLogs` to 50k blocks and needs a token for deep archive reads.
  - `mainnet.base.org` and drpc serve archive `eth_call`.
- **Slipstream pools:** the `ticks()` call returns 10 words with fee growth at offset 3. Uniswap v3 returns 8 words with offset 2.
- **CI timing:** cron is set for :07 UTC, but GitHub usually starts it 30–50 min late. Runs take about 8 min (max seen 23). Timeout is 40 min.
- **Pausing:** don't let the repo go 60 days without commits. The daily data commit handles that.

## Restoring an earlier version
`git revert <commit>` and push (the push redeploys). Or restore files from the tag `pre-maintenance-2026-11-14`. Never restore old `data.json` or `hist.json` over newer ones.
