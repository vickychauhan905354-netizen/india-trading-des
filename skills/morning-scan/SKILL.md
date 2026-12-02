---
name: morning-scan
description: This skill should be used when the user asks for the pre-market or morning market check, e.g. "morning scan karo", "pre-market checklist", "aaj market kaisa khulega", "subah ka scan", "market outlook today". Runs a 4-step global/India checklist, scans the Sensex 30 for the day's best intraday candidates, and checks news exhaustively for every finalist.
---

# Morning Scan (pre-market, ~09:00-09:15 IST)

Run deeply and thoroughly - no shortcuts and no missed news. Reply in the user's language (Hinglish if they write Hinglish). Signal-only: never place orders. Run only when the user asks (or a scheduled task the user created fires); never on your own initiative.

## Step 1 - Pre-market checklist (all 4, every time)

Use WebSearch (mode "standard", switch to "extended" if results are stale) and INDmoney tools:

1. **US markets last close** - NASDAQ and Dow % change. Green/red/flat.
2. **India VIX** - resolve with `lookup_ind_keys(["India VIX"])`, read via `get_indian_stocks_details`. Below 15 = calm, normal sizing. Above 15 = volatile, prefer fewer trades and wider-but-smaller positions. Above 20 = flag "aaj sirf A+ setup".
3. **NSE advances vs declines** - previous session (or live breadth if after 09:15). Ratio > 1.5 bullish, < 0.67 bearish.
4. **GIFT Nifty** - current level vs Nifty previous close → expected gap (points and %).

Produce a one-line **market bias**: Bullish / Bearish / Sideways, with the reason.

## Step 2 - Sensex 30 scan

1. Get the current Sensex 30 constituents (WebSearch "Sensex 30 constituents" - BSE reshuffles them). Fallback list in `references/sensex30.md`.
2. Resolve ind_keys with `lookup_ind_keys` (10 names per call).
3. For each stock: `get_indian_stocks_details` (batches of 10) and `get_indian_stocks_ohlc` (`1day`, `14d`) for previous-day high/low/close and trend; after 09:15 also `5minute`, `1d`.
4. Score each stock (0-10) on: trend alignment with market bias, gap vs previous close, proximity to previous-day high/low (breakout potential), relative volume, clean levels. Keep the **top 5 finalists**.

## Step 3 - News check on every finalist (exhaustive)

For each finalist:
- `get_indian_stocks_details` with `segments: ["news", "analyst"]`
- WebSearch "<company> news today" and "<company> share" - read the actual articles with WebFetch when a headline could move the stock.
- Check for: results date, dividends/splits/record dates, block/bulk deals, SEBI/regulatory news, management changes, order wins, sector news.
- Drop any finalist with results today or unclear event risk.

## Step 4 - Output

```
🌅 MORNING SCAN - <date>
1. NASDAQ ... | Dow ...
2. India VIX ... (<15 calm / >15 volatile)
3. A/D ... : ...
4. GIFT Nifty ... → expected gap ...
BIAS: ...

TOP SETUPS
# | Stock | Direction | Trigger level | SL | Target | News | Score
...

Avoid today: <stocks + reason>
Watch: Sensex AND Nifty 50 key levels (previous-day high/low + OI support/resistance from both option chains)
```

For each setup give a concrete trigger ("15-min candle close above ₹X"), not a vague view. Then offer to run trade-check on any of them with exact quantity (1% risk = ₹1,000).
