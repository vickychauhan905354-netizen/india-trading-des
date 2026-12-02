---
name: gap-up-hunter
description: This skill should be used when the user wants gap-up trades in the morning or wants the market scanned during the day for a good intraday setup, e.g. "gap up wala trade dhundo", "gap up stocks", "market scan karte raho", "koi achha trade mila?", "intraday scan", "abhi kya chal raha hai", "live setup batao". Finds opening gap-up/gap-down candidates after 09:15 and, on later runs, scans for fresh intraday breakouts, returning only high-quality signals.
---

# Gap-Up Hunter & Intraday Scanner

Two modes, picked by the current IST time. Reply in the user's language (Hinglish if they write Hinglish). Signal-only - never place orders. Quality over quantity: "aaj koi A-grade setup nahi hai" is a valid, good answer.

Before scanning, ask (or read from today's journal) how many trades and how much loss the user has today. If the daily max loss (₹2,000) or 3 trades is reached, say so and do not hunt for new trades.

## Mode A - Gap-up hunt (09:15-10:00 IST)

1. Pull movers: `get_indian_stocks_movers` with `top-gainers` (limit 50) and `most-active` (limit 50). For gap-down shorts also `top-losers`.
2. Filter candidates:
   - Gap ≥ 1.5% vs previous close (open vs prev close from `get_indian_stocks_ohlc` `1day` / `14d`).
   - Liquid: traded value high (appears in most-active) - skip illiquid small caps.
   - NOT in or within 1% of upper circuit.
   - F&O stock or large/mid cap preferred.
3. For each candidate, `get_indian_stocks_ohlc` (`5minute`, `1d`) and classify:
   - **Gap & Go** - first 15-min candle closes near its high, holds above the opening range, volume strong → long on break of the 15-min high (ORB). SL below the 15-min low.
   - **Gap fill / fade** - opens up but first candles are red, loses VWAP → avoid long; possible short only if market bias is bearish.
   - **Gap above previous-day high with news** - strongest; check the news is real (step 4).
4. News check on every shortlisted stock: `get_indian_stocks_details` with `["news"]` + WebSearch "<company> share news today". Know WHY it gapped. No clear reason → lower grade.
5. Grade A / B / C. Show only A and B.

## Mode B - Intraday scan (10:00-14:30 IST)

Run whenever the user asks (or a scheduled task they created fires). Each run:
1. Market context: Sensex and Nifty `5minute` / `1d` - trend vs opening range and VWAP.
2. Pull `top-gainers`, `top-losers`, `most-active`, `52-week-high` (limit 30 each). Plus the morning-scan finalists if mentioned in the conversation.
3. Look for these setups on 5-min / 15-min candles:
   - Opening-range breakout with volume (range = first 30 min).
   - VWAP pullback in a trending stock (touch VWAP, bullish candle, continue).
   - Fresh 52-week high breakout holding above the level.
   - Range breakdown for shorts when market bias is bearish.
4. Reject: extended moves (> 2.5R from a logical SL already), choppy candles, stocks against the market trend, any stock with event risk.
5. After 14:30 - no new setups. Only remind about exiting MIS by 15:15.

## Output (both modes)

```
⏰ <time IST> | Mode: Gap-up / Intraday | Market: <bias>
GRADE | Stock | Setup | Entry trigger | SL | Target (2R) | Qty @ ₹1,000 risk | Why (news/volume)
```

Quantity = floor(1000 / |entry - SL|), rounded down; check MIS exposure fits (see trade-check skill rules). If nothing qualifies, say so in one line and mention what to watch next.

## Repeating through the day
The plugin cannot run on its own. To scan repeatedly, suggest (once) that the user set up a scheduled task, e.g. every hour from 10:00 to 14:00 IST on weekdays, that runs this skill. Do not create it without their yes.
