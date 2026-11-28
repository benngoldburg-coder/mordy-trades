# mordy-trades — closed 2026-11-28

Final paper equity **$100,050.75** from $100,000 — **+0.05%** across its whole life.
Flat, no open positions or orders at closure.

## Trading record

192 orders, all filled, across **16 trading days** between 2026-07-13 and
**2026-08-24**. It placed no orders at all in the three months before closure.

## Why it stopped

Two faults, both silent, neither a market condition.

**1. A scanner rewrite on 2026-08-25 broke it the same day.** The new EARLY
bucket divided a PARTIAL day's volume by a FULL one — the daily bar at 11am
holds three hours of trading and was being compared against yesterday's
complete session and a 20-day average of complete sessions. Demanding 2.5x from
that arithmetic is near-impossible before the close, so a scanner built to catch
moves EARLY could only ever fire late. Six consecutive sessions with zero orders
while every log line read SUCCESS and the Discord report said "no setups
triggered" — indistinguishable from a quiet market. Fixed 2026-09-02 by dividing
everything volume-derived by market pace; it still never resumed trading.

**2. alpaca-py's exchange enum.** Alpaca listed the Texas Stock Exchange and 14
assets returned `exchange="TXSE"`, which the installed enum rejects — raising
for the ENTIRE asset list rather than those rows. `get_active_tickers()` calls
it, so the scanner throws outright. This is the same fault that stopped
momentum-bot's November rebalance, where it was fixed by parsing /v2/assets as
raw JSON. It was never fixed here.

## The lesson worth keeping

Both failures reported success. The container was healthy, the cron fired, the
logs were clean, and the daily report said there was nothing to trade. Nothing
in the stack could tell "no signal today" apart from "the signal is broken",
and nobody noticed for three months.

Monitor what a bot DOES, not whether it is running.

## Preserved here

- `alpaca_orders.json` — all 192 filled orders
- `portfolio_history.json` — 6 months of the equity curve
