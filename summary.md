# `doc/` Summary & Action Plan

_A crosscheck of everything in the `doc/` folder — the PDFs and the trade data — plus the plan of what to build next. Written 2026-07-16._

---

## 1. What's in `doc/`

| File | Type | What it is |
|---|---|---|
| `Polymarket-History-2026-07-15.csv` | Data | The real wallet trade export (355 rows: 223 Buys, 122 Redeems, 3 Withdraws, 3 Deposits, 1 Sell, 2 Taker Rebates). **All analysis below is derived from this.** |
| `Branch_…_ML_for_Polymarket_Strategy.pdf` (128 pp) | Plan | The master engineering plan — rebuild accounting → execution → ML model, in strict order. |
| `Branch_…_Strategy_2.pdf` | Diagnosis | The diagnosis + the **quarter-hour discovery** (measurement/execution/calibration fixes). |
| `Branch_…_Strategy_3.pdf` | Spec | Superset of #2 **plus** the concrete Live Contract-Time Filter spec (Python + React) and the 6 root-cause hypotheses. |
| `Best Free Data Sources….pdf` | Data-source guide | Ranked free feeds to add beyond Binance. |
| `ilovepdf_merged (21).pdf` | Essays | Merge of the Binance-overreliance / data-source essays. |

---

## 2. The headline finding — the quarter-hour effect (VERIFIED)

The single strongest, most robust pattern in the data is **not the clock hour — it is which quarter-hour the contract STARTS on**. This was independently re-checked against the raw CSV (`redeem − buy` per quarter):

| Contract start (UTC) | Doc's Actual P/L | CSV re-check | Win rate | Daily consistency |
|---|---|---|---|---|
| **:00** | −$1,482.85 | −$1,583 | 41.1% | Negative all 3 days |
| **:15** | −$612.20 | −$642 | 50.0% | Negative 2 of 3 |
| **:30** | **+$2,091.01** | **+$2,181** | **75.0%** | **Positive all 3 days** |
| **:45** | +$315.24 | +$274 | 55.8% | Mixed |

Supporting facts:
- **Both sides lose at :00** — UP 29 trades 41.4% −$871; DOWN 27 trades 40.7% −$612. Not a directional bias.
- All non-`:00` contracts = **+$1,794**; the `:00` contracts alone = **−$1,483**.
- **Transition recognized immediately:** :00 = 32.0%, :15 = 39.3%, **:30 = 69.2%**, :45 = 23.5%.
- **Persists for fast entries** (within first 15s): :00 −$1,266, :15 −$920, **:30 +$1,358**, :45 +$95 → so it is **not** just slow FOK retries.
- **:30 did NOT win by paying less** — effective all-in entry: :00 53.36¢, :15 54.21¢, **:30 55.05¢ (highest!)**, :45 53.39¢.

➡️ This points to a **systematic bot problem tied to the contract rollover / update cycle**, not a market effect. Clock-hour effects (07:00 UTC worst at −$591) are far weaker (only 6–12 trades each) and mostly vanish once the bad `:00`/`:15` contracts are removed.

---

## 3. What the PDFs say is wrong with the bot

Ranked by the docs' own emphasis:

1. **Feature-window phase error (most likely root cause of the quarter-hour effect).** Features likely use *calendar buckets* (`resample("1h")`, `resample("30min")`, "current-hour return") instead of true trailing windows. At `:00` those buckets have just reset (empty/stale); by `:30` they're full and stable. **Fix:** true rolling windows (last 30s/1m/3m/5m/15m/30m/60m) holding the same history regardless of the clock.
2. **Contract-rollover race condition.** ~8–9 events fire at each boundary (old contract closes, new token IDs, new strike, Chainlink update, book resync, candle boundary). Bot enters ~4–10s in, sometimes on stale state. **Fix:** an event-based `CONTRACT_READY` barrier (not a fixed wait).
3. **Directional-state inertia.** Bot repeated its own prior side **78.4%** of the time; the market only repeated **49.3%**. Gets "stuck" on a side and even holds an open position after its own probability flips. **Fix:** reset contract-specific state each window; drop `previous_side`-type features; add fast/slow models with change-point (CUSUM) authority transfer.
4. **Accounting ≠ wallet truth.** Believed **+$901.50** vs actual **+$337.79**; a recent 25-trade window believed **+$24.71** but was actually **−$96.21**. At least one "phantom" trade with no real fill. Profit factor only **~1.035**; edge **< 1 pp** over break-even (55.1% actual vs ~54.3% needed).
5. **FOK retry logic.** Chasing a failed FOK to a later price lost ~$159; clean first-fills made ~$62. **Fix:** one bounded FAK, no chasing.
6. **Edge on the wrong price.** Uses displayed best ask, not all-in executable VWAP. **Fix:** `edge = q − p_allin − uncertainty`; don't require prob > 55%.
7. **Binance overreliance.** Add Coinbase + one non-Binance perp (Bybit) as independent confirmation, plus exact Chainlink round data for settlement.

### Key stats (from the CSV, per the docs)
- 214 July trades: **118 W / 96 L = 55.1%** win rate. Avg winner **$80.80**, avg loser **$95.98** → break-even ≈ 54.3%.
- Direction: **DOWN** 112 trades 56.25% **+$496.57**; **UP** 102 trades 53.92% **−$176.72**.

---

## 4. Data-source guidance (from "Best Free Data Sources")

Ranked free stack to reduce Binance overreliance:
1. **Polymarket CLOB** (WS book + own fills) — build first; needed to measure executable edge.
2. **Chainlink BTC/USD** rounds via free Polygon RPC (Alchemy/Infura) — settlement truth. _(Note: public Polygon mainnet RPC is deprecated 2026-07-31 → use Alchemy.)_
3. **Binance spot** (control anchor) + **Binance USD-M perp** (strongest free leverage/liquidation signal).
4. **Coinbase BTC-USD** level2 — best non-Binance USD spot check.
5. Then **OKX** spot/swap, **Bybit** perp, **Kraken** BTC/USD + USDT/USD.
- **Roles:** early detection → perps (Binance/Bybit/OKX); confirmation → Coinbase/Kraken; settlement → Chainlink + Polymarket strike; execution → Polymarket CLOB + own fills.
- **Avoid for live signals:** daily ETF flows, generic news sentiment, slow on-chain metrics, CoinGecko/CMC (aggregator lag), QuickNode "free" (trial only).

---

## 5. Plan — what to do next

The docs are emphatic: **fix measurement → execution → model, in that order**, versioning every change as an isolated "challenger" so you can attribute gains/losses. Restricting to `:30`-only is a crutch on 3 days of correlated data, not the real fix.

### ✅ DONE — Live Contract-Time Filter (loss-control / research switch)
Built 2026-07-16. Lets you stop trading `:00`/`:15` immediately while investigating.
- **Settings → Strategy → Live Contract-Time Filter:** master ON/OFF + four checkboxes (`:00 :15 :30 :45`). Default **OFF** (nothing changes until switched on).
- Enforced in the **order backend** (`live_entry_allowed()` guard right before the live BUY is sent — not just a hidden button), keyed to the **official UTC contract-start minute** derived from `endDate − 15m`, and **classified by contract, not order time**.
- **Never blocks** paper/shadow trades, settlements, redemptions, position management, or auto-withdrawals. Only live *entries*.
- Blocked entries log `LIVE ENTRY BLOCKED … start_minute_00_disabled`. Dashboard shows an `⧗ :30 :45` badge of the active marks.
- Config: `config.json → live_minute_filter: { enabled, allowed_minutes }`; persists across restarts.
- ⚠️ **Caveat the docs stress:** the filter alone is **not a cure** and can make inertia worse if done naively — keep the model/shadow decisions and market-state updates running on skipped contracts ("skip the execution, not the observation"). Treat it as temporary loss-control while the real fixes below are built.

### ⏭️ NEXT — the real fixes (in order)
1. **Audit the feature pipeline** for the calendar-bucket phase error. Grep the bot for: `resample`, `rolling`, `shift`, `ffill`, `hour`, `minute`, `% 30`, `% 15`, `previous_side`, `last_signal`, `already_traded`, `strike`, `market_start`, `is_final`, `candle_closed`. Confirm whether `:00`/`:15` really run on reset/empty buckets. **(Recommended first — tells us if the quarter-hour penalty is the feature bug before building more.)**
2. **Replace calendar-bucket features with true trailing windows** (same history length regardless of clock).
3. **Add a `CONTRACT_READY` barrier** — no live order until new market/token IDs, official start, strike, reference timestamp, books, and features are all confirmed for the new contract.
4. **Reset contract-specific state each window** (signal, side, entry-attempt/failed-FOK state, strike, already-traded, token IDs) but KEEP rolling market data (returns, volatility, order flow, change-point prob). Never let the previous *executed* trade stand in for the previous contract.
5. **Wallet-truth ledger** — `cash_movements / orders / fills / positions / settlements`; realized P/L from actual USDC debited; three outcome labels (local / official / wallet). Create a trade only after a nonzero fill.
6. **One bounded FAK** execution (no chasing) + **all-in edge** formula.
7. **Recalibrate** probabilities (official outcomes, chronological fit, separate UP/DOWN and early/late buckets).
8. **Multi-source** confirmation (Coinbase + Bybit perp + exact Chainlink rounds), one layer at a time, measured by an ablation ladder.

### Discriminating experiment (from the docs)
Run in parallel on identical market snapshots: **A** control, **B** readiness-barrier only, **C** contract state-reset only, **D** barrier + reset.
- B fixes `:00`/`:15` → rollover/sync race.
- C fixes them → state carryover.
- Only D works → interaction of stale data + stale state.
- None works but rolling-window rewrite does → feature-bucket phase error.
- All technical fixes fail and `:30` stays best → genuine market structure (then the filter is the right permanent tool).

---

## 6. Bottom line
- The quarter-hour finding is **real in your data** and now **actionable via the Live Contract-Time Filter** (default off).
- But per the docs, the durable fix is the **rolling-window + contract-readiness + state-reset** work so all four marks trade cleanly — the filter is a stopgap, not the cure.
- Everything downstream (better ML, sizing, multi-source) is **not trustworthy until accounting and replay are wallet-accurate** — that's the docs' non-negotiable ordering.
