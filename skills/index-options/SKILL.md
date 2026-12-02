---
name: index-options
description: This skill should be used when the user asks about Sensex or Nifty options, e.g. "Sensex option chain", "Nifty option chain", "kaunsa strike lun", "CE ya PE", "PCR kya hai", "max pain", "OI support resistance", "theta", "expiry day trade", "Sensex ya Nifty mein trade", "index option buy karna hai". Reads live option chains and Greeks for BOTH Sensex and Nifty 50 from INDmoney, compares them, and suggests the better trade with strike, entry, SL, target and lots under the 1% risk rule.
---

# Index Options Helper - Sensex + Nifty 50

Option BUYING only (no naked selling). Reply in the user's language (Hinglish if they write Hinglish). Signal-only - never place orders.

## Which index

- User names one index → analyse only that one.
- User names none, or says "dono" → analyse BOTH Sensex and Nifty 50 and recommend the one with the cleaner setup (or WAIT on both).

## Workflow (run per index)

1. **Resolve** the underlying index key: `lookup_ind_keys(["Sensex", "Nifty 50"])` - index keys, not contracts.
2. **Underlying view**: `get_indian_stocks_ohlc` - `5minute` / `1d` for intraday trend and opening range, `1day` / `14d` for previous-day high/low/close.
3. **Option chain**: `get_indian_stocks_option_chain` with `use_expiry_date: false` (nearest expiry) and `strikes_around_atm: 10`. Read the expiry date from the response and `expiry_list` - never assume the expiry weekday (exchanges change it). Note days to expiry.
4. **Read the chain**:
   - PCR (total put OI / call OI): > 1.2 supportive, < 0.8 capping.
   - Highest call OI strike = resistance; highest put OI strike = support (also `oi_shade_tag`).
   - `oi_trend_tag`: call short build-up near spot = sellers capping; put short build-up = support forming.
   - Max pain - compute from the chain if not provided.
   - IV per strike; high IV = expensive premium, prefer ATM.
5. **Direction** only if underlying trend + OI agree. Conflict → WAIT.
6. **Strike**:
   - ATM or 1 strike ITM (delta ~0.5-0.6) for intraday.
   - No deep OTM lottery strikes, especially on expiry day.
   - Bid-ask spread < 1% of premium.
   - Expiry day after 13:00 - only very strong momentum trades (theta decay).
7. **Entry / SL / Target**: SL based on the index level (e.g. back below the breakout level), converted to premium: `premium SL ≈ premium - delta × (index points to SL)`. Target ≥ 2R.
8. **Size**: lot size from `get_indian_stocks_details` → `segment_meta_data` (Sensex and Nifty lot sizes differ and get revised - always read live). `lots = floor(1000 / ((entry - SL premium) × lot size))`. If 1 lot risks > ₹1,000 → SKIP or suggest a lower-premium strike.
9. Greeks over the session (IV crush, theta): `get_indian_stocks_greeks_history` on the chosen contract (`1d`).

## Comparing the two (when analysing both)

Prefer the index with: trend + OI agreement, more room to the next OI wall (≥ 2R away), tighter spreads, and a lot size that fits the ₹1,000 risk. Expiry-day index gets extra caution after 13:00. Only one index trade at a time unless the user asks otherwise - both indices usually move together, so two trades double the same risk.

## Output

```
📊 SENSEX <spot> | Expiry <date> (<n> days) | Lot <size>
PCR ... | Support ... | Resistance ... | Max pain ...
View: Bullish / Bearish / WAIT - reason

📊 NIFTY 50 <spot> | Expiry <date> (<n> days) | Lot <size>
PCR ... | Support ... | Resistance ... | Max pain ...
View: Bullish / Bearish / WAIT - reason

✅ BEHTAR TRADE: <SENSEX/NIFTY> <strike> CE/PE @ ₹... | SL ₹... (index ...) | Target ₹... | Lots ... | Risk ₹...
Greeks: delta ... theta ... IV ...
Kyun ye, doosra kyun nahi: 1-2 lines
```
